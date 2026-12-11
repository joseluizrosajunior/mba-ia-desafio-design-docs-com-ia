# FDD — Feature Design Document: Sistema de Webhooks de Notificação de Pedidos

## Contexto e motivação técnica

O OMS é uma API Node.js + TypeScript (Express, Prisma, MySQL) sem nenhum mecanismo de notificação externa, eventos, filas ou webhooks. Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) consultam `GET /orders` repetidamente para detectar mudanças de status, o que deixa a integração lenta e cara para eles ([09:00] Marcos).

A mudança de status é transacional e pesada: `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) atualiza `orders`, insere em `order_status_history` e ajusta `stock_quantity` dentro de um único `prisma.$transaction`. Qualquer solução de notificação precisa preservar a atomicidade dessa transação e não pode introduzir chamadas HTTP síncronas nela ([09:04] Bruno, [09:40]–[09:41] Bruno).

As decisões arquiteturais estão formalizadas nos ADRs: outbox no MySQL ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)), worker separado em polling ([ADR-002](./adrs/ADR-002-worker-processo-separado-polling.md)), retry com DLQ ([ADR-003](./adrs/ADR-003-retry-backoff-e-dlq.md)), HMAC-SHA256 ([ADR-004](./adrs/ADR-004-hmac-sha256-secret-por-endpoint.md)), at-least-once ([ADR-005](./adrs/ADR-005-at-least-once-x-event-id.md)) e reuso dos padrões do projeto ([ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes.md)).

## Objetivos técnicos

1. Notificar clientes B2B quando o status de um pedido muda, com a primeira tentativa de entrega em até 10 segundos após o commit da mudança de status ([09:02] Marcos).
2. Garantir atomicidade: nenhuma mudança de status sem evento registrado, nenhum evento sem mudança de status ([09:06] Diego).
3. Isolar a entrega da transação principal: um cliente lento ou fora do ar nunca trava nem reverte uma mudança de status ([09:04] Bruno).
4. Entregar com semântica at-least-once e deduplicação pelo cliente via `X-Event-Id` ([09:24]–[09:25] Diego).
5. Seguir integralmente os padrões do código existente (módulo, erros, logs, validação, autenticação) — nada de novas bibliotecas ou convenções ([09:30] Larissa).

## Escopo e exclusões

### Incluso

- CRUD de configuração de webhooks (criar, editar, remover, listar por customer), com filtro por status.
- Publicação de eventos na outbox dentro da transação de `changeStatus`.
- Worker em processo separado (polling de 2s), com retry, backoff e DLQ.
- Assinatura HMAC-SHA256, secret por endpoint, rotação com grace period de 24h, TLS obrigatório.
- Histórico de entregas (últimas 100) e replay manual de DLQ por admin.
- Payload JSON enxuto e headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`.

### Excluído (explicitamente descartado ou adiado na reunião)

- **Notificação por e-mail** quando o webhook falha repetidamente — fora de escopo desta fase, talvez na próxima ([09:37] Larissa, Marcos).
- **Dashboard visual** para o cliente acompanhar webhooks — só endpoints; painel é projeto separado do time de frontend ([09:39]–[09:40] Marcos, Larissa).
- **Rate limiting de envio** — observar e decidir depois se virar problema ([09:38]–[09:39] Diego, Larissa).
- **Arquivamento de eventos entregues** (mencionado como "depois de 30 dias ou assim") — fora do escopo desta feature ([09:08] Diego).
- **Ordering global e múltiplos workers** — garantia apenas por `order_id` com worker único ([09:12]–[09:13] Diego).
- **Garantia exactly-once** — descartada por complexidade ([09:25] Diego).

## Modelagem de dados (novo, em `prisma/schema.prisma`)

Os modelos abaixo **não existem hoje** — são a criar, seguindo o padrão dos modelos existentes em `prisma/schema.prisma` (IDs UUID com `@default(uuid())`, `@map` com nome da tabela em snake_case, índices explícitos):

- `WebhookEndpoint`: `id` (UUID), `customerId` (UUID, FK para `Customer`), `url` (string, só `https`), `secret` (string, gerada pelo sistema), `previousSecret` (string, anulável — a secret antiga durante o grace period de 24h), `previousSecretExpiresAt` (DateTime, anulável), `subscribedStatuses` (lista dos status de `OrderStatus` que o endpoint quer ouvir), `active` (boolean), `createdAt`, `updatedAt`.
- `WebhookOutbox`: `id` (UUID, ver [09:51] Larissa), `eventId` (UUID — o mesmo valor enviado no header `X-Event-Id`), `webhookEndpointId` (UUID), `orderId` (UUID), `payload` (JSON — snapshot renderizado na inserção, ver [09:51]–[09:52]), `status` (vocabulário da transcrição: `pendente`, `processando`, `falhou`, `entregue` — [09:08] Diego; a nomeação exata do enum segue a convenção de `OrderStatus` em `prisma/schema.prisma`), `attemptCount` (int), `nextAttemptAt` (DateTime, anulável), `createdAt`, `updatedAt`. Índices em `status` e `created_at`, conforme [09:08] Diego.
- `WebhookDeadLetter`: `id` (UUID), `eventId` (UUID), `webhookEndpointId` (UUID), `payload` (JSON), `failureReason` (string), `failedAt` (DateTime) — [09:18] Diego.
- `WebhookDelivery`: `id` (UUID), `webhookEndpointId` (UUID), `eventId` (UUID), `status` (sucesso/falha), `httpStatus` (int, anulável), `responseBody` (texto, anulável), `durationMs` (int), `attemptedAt` (DateTime) — campos necessários ao histórico de entregas de [09:34] Marcos (sucesso/falha, payload, response, tempo de resposta).

## Fluxos detalhados

### Fluxo 1 — Criação do evento na outbox

1. O operador chama `PATCH /api/v1/orders/:id/status` com `{ "toStatus": "SHIPPED" }` (rota existente em `src/modules/orders/order.routes.ts`).
2. `OrderService.changeStatus` abre `prisma.$transaction` e: valida a transição com `canTransition` (`src/modules/orders/order.status.ts`); ajusta o estoque se aplicável; atualiza `orders`; insere em `order_status_history` (comportamento atual, inalterado).
3. **Novo passo, dentro da mesma transação**: o service chama `publishWebhookEvent(tx, order, fromStatus, toStatus)` ([09:41] Bruno), que recebe o `tx` client da transação atual. A função:
   - busca os `WebhookEndpoint`s ativos daquele `customerId` cuja `subscribedStatuses` inclui `toStatus`;
   - se nenhum endpoint quiser aquele status, **nada é inserido** ([09:34] Bruno, Diego);
   - para cada endpoint interessado, gera um `eventId` (UUID), renderiza o **snapshot do payload** naquele instante ([09:52] Larissa) e insere uma linha em `webhook_outbox` com status `pendente`.
4. Se a inserção na outbox falhar, a transação dá **rollback**: o status não muda e o evento não sai ([09:40]–[09:41] Bruno). Não existe o caso "status mudou e evento não saiu".
5. Commit: o pedido está com o novo status, o histórico registrado e o evento na outbox — atomicamente.

### Fluxo 2 — Processamento pelo worker

1. O worker (`src/worker.ts`, processo separado — ADR-002) roda um loop de polling a cada 2 segundos ([09:09] Diego).
2. A cada ciclo, busca os eventos `pendente` mais antigos, em batch pequeno, ordenados por `created_at` ([09:08] Diego, [09:12] Diego). A leitura usa os índices de `status` e `created_at`.
3. Para cada evento, marca como `processando` (para não ser pego de novo no próximo ciclo), monta o POST para a `url` do endpoint e assina o corpo com HMAC-SHA256 usando a secret daquele endpoint, enviando `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id` ([09:20] Sofia, [09:44]–[09:45] Diego, Sofia).
4. Faz a chamada com **timeout de 10 segundos** ([09:42] Diego).
5. Registra a tentativa em `WebhookDelivery` (sucesso/falha, HTTP status, response, tempo de resposta — [09:34] Marcos).
6. Se a resposta for 2xx: marca o evento como `entregue`.
7. Se houver timeout, erro de rede ou resposta não-2xx: trata como falha e segue o Fluxo 3. (A transcrição discute "cliente offline" ([09:14]–[09:15] Diego) e timeout como falha ([09:42] Diego); a distinção entre 4xx e 5xx **não foi discutida** na reunião, por isso o FDD adota o tratamento uniforme: qualquer não-2xx é falha e entra no retry. Se a revisão quiser tratar 4xx como falha permanente, é uma decisão a registrar em ADR.)

### Fluxo 3 — Retry com backoff exponencial

1. Na falha, incrementa `attemptCount` e agenda a próxima tentativa conforme a progressão **1 minuto, 5 minutos, 30 minutos, 2 horas, 12 horas** ([09:17] Diego), gravando `nextAttemptAt`.
2. O worker só busca eventos `pendente` cujo `nextAttemptAt` já passou.
3. Após a **5ª tentativa** sem sucesso, o evento é considerado falha permanente ([09:15] Diego) e segue o Fluxo 4.
4. O `eventId` (`X-Event-Id`) é o mesmo em todas as tentativas do mesmo evento, para o cliente deduplicar ([09:25] Diego).

### Fluxo 4 — Dead Letter Queue e replay

1. O evento esgotado é movido para `webhook_dead_letter`, com payload, motivo da falha e timestamp ([09:18] Diego), e removido da outbox principal (a leitura da outbox fica limpa).
2. Um admin lista/consulta a DLQ e executa o replay via `POST /api/v1/admin/webhooks/dead-letter/:id/replay` ([09:18] Diego).
3. O replay recoloca o evento na outbox como `pendente`, com o mesmo `eventId`, para o worker tentar de novo — um novo ciclo de tentativas (decisão de desenho deste FDD; a transcrição só define que o replay "recoloca na outbox como pendente", [09:18] Diego).
4. O endpoint exige role `ADMIN` (`requireRole` em `src/middlewares/auth.middleware.ts`) e registra quem executou o replay, para auditoria ([09:35]–[09:36] Sofia, Larissa).

## Contratos públicos

Base: `/api/v1` (prefixo montado em `src/app.ts`). Autenticação: `Authorization: Bearer <JWT>` em todos os endpoints, via `authenticate` (`src/middlewares/auth.middleware.ts`). Validação de `body`/`query`/`params` com Zod via `validate` (`src/middlewares/validate.middleware.ts`), no mesmo padrão de `src/modules/orders/order.routes.ts`. Erros seguem o envelope de `src/middlewares/error.middleware.ts`: `{ "error": { "code", "message", "details"? } }`.

> Sobre os caminhos: a transcrição nomeia as operações e, em dois casos, o caminho (`/webhooks/:id/deliveries` e `/admin/webhooks/dead-letter/:id/replay`). Os demais caminhos abaixo são propostas seguindo o padrão de rotas existente (`src/routes/index.ts` monta `/orders`, `/customers`, `/products` sob `/api/v1`); o prefixo `/api/v1` vem de `src/app.ts`. A única exceção é o endpoint de rotação de secret, cujo caminho é proposta deste FDD — a transcrição só exige que exista um endpoint para o cliente pedir nova secret ([09:21] Sofia).

### 1. Criar webhook — `POST /api/v1/webhooks`

Cria um cadastro de webhook. A secret é gerada pelo sistema e devolvida **apenas na criação** ([09:31] Marcos). O `customerId` é passado no body, não vem do JWT ([09:32] Larissa).

Request:

```json
{
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://atlas.example.com/webhooks/orders",
  "subscribedStatuses": ["SHIPPED", "DELIVERED"]
}
```

Response — `201 Created`:

```json
{
  "id": "9b2f1a10-7c4d-4a1e-9f3a-1d2c3b4a5e6f",
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://atlas.example.com/webhooks/orders",
  "subscribedStatuses": ["SHIPPED", "DELIVERED"],
  "secret": "<secret-gerada-devolvida-somente-na-criacao>",
  "active": true,
  "createdAt": "2026-11-02T10:00:00.000Z",
  "updatedAt": "2026-11-02T10:00:00.000Z"
}
```

Erros: `400 VALIDATION_ERROR` / `WEBHOOK_INVALID_URL` (URL sem `https`, [09:23] Sofia), `404 NOT_FOUND` (customer inexistente, padrão de `OrderService.create`).

### 2. Listar webhooks de um customer — `GET /api/v1/webhooks?customerId={uuid}`

Lista os webhooks de um customer ([09:33] Bruno). O filtro por query segue o padrão de `listOrdersQuerySchema` (`src/modules/orders/order.schemas.ts`) e a resposta paginada segue `paginated()` (`src/shared/http/response.ts`).

Response — `200 OK`:

```json
{
  "data": [
    {
      "id": "9b2f1a10-7c4d-4a1e-9f3a-1d2c3b4a5e6f",
      "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://atlas.example.com/webhooks/orders",
      "subscribedStatuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-11-02T10:00:00.000Z",
      "updatedAt": "2026-11-02T10:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

A secret **nunca** é devolvida em listagem (só na criação).

### 3. Editar webhook — `PATCH /api/v1/webhooks/:id`

Edita URL, lista de status e/ou estado ativo ([09:33] Bruno).

Request:

```json
{
  "url": "https://atlas.example.com/webhooks/orders-v2",
  "subscribedStatuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

Response — `200 OK`: o webhook atualizado (mesmo formato do item 2, sem secret). Erros: `404 WEBHOOK_NOT_FOUND`, `400 WEBHOOK_INVALID_URL`.

### 4. Remover webhook — `DELETE /api/v1/webhooks/:id`

Remove o cadastro ([09:33] Bruno). Response — `204 No Content` (mesmo padrão de `OrderController.delete` em `src/modules/orders/order.controller.ts`). Erros: `404 WEBHOOK_NOT_FOUND`.

### 5. Histórico de entregas — `GET /api/v1/webhooks/:id/deliveries`

Retorna as últimas 100 entregas daquele webhook, com sucesso/falha, payload, response e tempo de resposta ([09:34] Marcos).

Response — `200 OK`:

```json
{
  "data": [
    {
      "id": "c41a2e90-1b2c-4d3e-8f4a-5e6f7a8b9c0d",
      "eventId": "7e8f9a0b-1c2d-4e3f-8a5b-6c7d8e9f0a1b",
      "status": "delivered",
      "httpStatus": 200,
      "responseBody": "{\"ok\":true}",
      "durationMs": 184,
      "attemptedAt": "2026-11-02T10:00:04.184Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

Erros: `404 WEBHOOK_NOT_FOUND`.

### 6. Rotacionar secret — `POST /api/v1/webhooks/:id/rotate-secret` (proposta deste FDD)

Endpoint para o cliente pedir nova secret ([09:21] Sofia). A secret antiga fica válida por 24 horas em paralelo (grace period); depois disso, morre ([09:21] Sofia).

Response — `200 OK`:

```json
{
  "id": "9b2f1a10-7c4d-4a1e-9f3a-1d2c3b4a5e6f",
  "secret": "<nova-secret-devolvida-somente-nesta-resposta>",
  "previousSecretExpiresAt": "2026-11-03T10:00:00.000Z"
}
```

Erros: `404 WEBHOOK_NOT_FOUND`.

### 7. Replay de DLQ — `POST /api/v1/admin/webhooks/dead-letter/:id/replay`

Recoloca um evento da DLQ na outbox como pendente ([09:18] Diego). Exige role `ADMIN` e registra quem executou, para auditoria ([09:35]–[09:36] Sofia, Larissa).

Response — `200 OK`:

```json
{
  "id": "d51b3c20-2d3e-4f4a-9a5b-6d7e8f9a0b1c",
  "eventId": "7e8f9a0b-1c2d-4e3f-8a5b-6c7d8e9f0a1b",
  "status": "pendente",
  "attemptCount": 0,
  "replayedBy": "a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
  "replayedAt": "2026-11-02T15:30:00.000Z"
}
```

Erros: `403 FORBIDDEN` (role diferente de `ADMIN`, via `requireRole`), `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`.

### Entrega ao cliente (outbound — o POST que o worker faz)

Não é um endpoint nosso; é o contrato de envio. Payload JSON enxuto, sem itens ([09:43] Diego):

```json
{
  "event_id": "7e8f9a0b-1c2d-4e3f-8a5b-6c7d8e9f0a1b",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-02T10:00:02.000Z",
  "order_id": "11111111-2222-3333-4444-555555555555",
  "order_number": "ORD-000123",
  "from_status": "SHIPPED",
  "to_status": "DELIVERED",
  "customer_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "total_cents": 16500
}
```

Headers enviados:

```http
POST /webhooks/orders HTTP/1.1
Host: atlas.example.com
Content-Type: application/json
X-Event-Id: 7e8f9a0b-1c2d-4e3f-8a5b-6c7d8e9f0a1b
X-Signature: sha256=<hmac-sha256-do-corpo-com-a-secret-do-endpoint>
X-Timestamp: 2026-11-02T10:00:02.000Z
X-Webhook-Id: 9b2f1a10-7c4d-4a1e-9f3a-1d2c3b4a5e6f
```

Os campos do payload vêm de [09:43] Diego (`event_id`, `event_type`, `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents`); os headers, de [09:44] Diego e [09:45] Sofia. Se o cliente quiser detalhes do pedido, ele consulta `GET /orders/:id` depois ([09:43] Diego).

## Matriz de erros

Códigos com prefixo `WEBHOOK_`, seguindo o padrão de `InsufficientStockError` (`INSUFFICIENT_STOCK`) e `InvalidStatusTransitionError` (`INVALID_STATUS_TRANSITION`) em `src/shared/errors/http-errors.ts`. Os três primeiros códigos foram nomeados literalmente na reunião ([09:28] Bruno); os demais seguem o mesmo padrão e estão marcados como derivados.

| Código | HTTP | Quando ocorre | Origem |
| --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente (GET/PATCH/DELETE, deliveries, rotate) | [09:28] Bruno |
| `WEBHOOK_INVALID_URL` | 400 | URL cadastrada sem `https` ou mal formada | [09:28] Bruno; [09:23] Sofia |
| `WEBHOOK_SECRET_REQUIRED` | 400 | Operação exige secret e ela não foi informada/está ausente | [09:28] Bruno |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Item de DLQ inexistente no replay | Derivado do padrão |
| `WEBHOOK_INVALID_EVENT_FILTER` | 400 | `subscribedStatuses` com status fora do enum `OrderStatus` | Derivado do padrão Zod (`z.nativeEnum(OrderStatus)`) |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Payload do evento acima de 64 KB | [09:23]–[09:24] Sofia, Diego (limite de 64 KB) |
| `WEBHOOK_DELIVERY_FAILED` | — | Falha de entrega registrada em `WebhookDelivery` (não é erro da API; alimenta retry/DLQ) | [09:14]–[09:15] Diego |

Erros genéricos existentes continuam valendo sem prefixo: `UNAUTHORIZED` (401, sem Bearer), `FORBIDDEN` (403, replay sem role `ADMIN`), `VALIDATION_ERROR` (400, Zod) e `INTERNAL_SERVER_ERROR` (500) — todos já tratados em `src/middlewares/error.middleware.ts`.

## Estratégias de resiliência

- **Timeout de 10 segundos** por tentativa de entrega; cliente lento que não responde em 10s é tratado como falha e vai para retry ([09:42] Diego).
- **Retry com backoff exponencial**: 5 tentativas em 1m/5m/30m/2h/12h; depois, DLQ ([09:15]–[09:18] Diego).
- **Isolamento por endpoint**: a falha de um cliente não afeta a entrega para os outros — cada evento na outbox pertence a um endpoint, e o worker processa evento a evento (derivado do modelo por endpoint de [09:21] Bruno/Sofia).
- **Payload snapshot**: o evento reflete o estado do pedido no momento da transição, mesmo que o pedido mude depois ([09:51]–[09:52] Larissa).
- **Limite de payload de 64 KB**: evento acima do teto falha com erro, sem truncamento ([09:23]–[09:24] Sofia, Diego).
- **Sem single point of failure na publicação**: a outbox vive na mesma transação do pedido; não há outro componente entre a mudança de status e o registro do evento ([09:06] Diego).
- **Fallbacks fora de escopo**: não há fallback por e-mail nesta fase ([09:37] Larissa) nem rate limiting de saída ([09:38]–[09:39] Diego) — ambos adiados explicitamente; o FDD não os especifica.

## Observabilidade

### Logs

- Logger **Pino**, já usado no projeto inteiro (`src/shared/logger/index.ts`), sem nenhuma biblioteca nova ([09:29] Bruno).
- O worker registra, por tentativa: `eventId`, `webhookId`, `orderId`, `attempt`, `httpStatus`, `durationMs` e o resultado (`delivered` / `failed` / `dead_letter`). O campo `durationMs` segue o padrão do `requestLogger` (`src/middlewares/request-logger.middleware.ts`, que já loga `durationMs` por request HTTP).
- **Secrets nunca aparecem em logs**: o logger já redige `*.password`, `*.token` e `*.passwordHash` (`src/shared/logger/index.ts`); a secret do webhook e o valor de `X-Signature` entram na mesma regra de redação. O replay de DLQ registra quem executou (`replayedBy`), para auditoria ([09:36] Sofia).

### Métricas

A transcrição não define ferramenta de métricas, e o repositório não tem nenhuma dependência de métricas (`package.json` lista apenas `pino` para observabilidade). O FDD especifica **o que medir**, deixando a escolha da ferramenta para a implementação, sem inventar um fornecedor:

- `webhook_delivery_attempts_total` (por endpoint e resultado) — base: tentativas registradas em `WebhookDelivery` ([09:34] Marcos).
- `webhook_delivery_duration_ms` (tempo de resposta por entrega) — base: `durationMs` do histórico de entregas ([09:34] Marcos).
- `webhook_outbox_pending` (eventos pendentes) e `webhook_outbox_oldest_pending_age_seconds` — base: leitura por `status` e `created_at` ([09:08] Diego).
- `webhook_dead_letter_total` (eventos em DLQ) — base: tabela `webhook_dead_letter` ([09:18] Diego).
- `webhook_retry_total` por tentativa (1ª a 5ª) — base: progressão de backoff ([09:17] Diego).
- Latência fim a fim: do commit da mudança de status à primeira tentativa — o teto é 10 segundos ([09:02] Marcos), com polling de 2 segundos ([09:09] Diego).

### Tracing / correlação

- Não há ferramenta de tracing distribuído no repositório hoje; o FDD não inventa uma. A correlação é feita com identificadores já existentes no contrato: `X-Event-Id` (único por evento, [09:25] Diego) presente no log do worker, no registro de `WebhookDelivery` e no header enviado ao cliente; e `X-Request-Id`, já gerado pelo `requestLogger` (`src/middlewares/request-logger.middleware.ts`) para as chamadas da API.
- Com `eventId` + `webhookId` + `orderId` é possível reconstruir o caminho completo de um evento: `changeStatus` → outbox → tentativas do worker → DLQ/replay.

## Dependências e compatibilidade

- **MySQL + Prisma**: as novas tabelas seguem `prisma/schema.prisma`; o worker usa a mesma `DATABASE_URL` (`src/config/env.ts`, `src/config/database.ts`).
- **Sem dependências novas de infraestrutura**: nada de Redis, fila externa ou serviço novo ([09:07] Diego).
- **Compatibilidade com a API existente**: nenhum endpoint atual muda de contrato; `PATCH /orders/:id/status` ganha apenas o passo interno de publicação na outbox. O envelope de erro e a autenticação JWT permanecem os mesmos.
- **Portal do desenvolvedor**: Marcos documenta o contrato (at-least-once, deduplicação por `X-Event-Id`, HMAC) para os clientes ([09:26] Marcos, [09:40] Marcos).
- **Revisão de segurança**: Sofia reserva no mínimo dois dias úteis para revisar HMAC e geração de secret antes do deploy ([09:46] Sofia).

## Critérios de aceite técnicos

1. `PATCH /orders/:id/status` com sucesso insere os eventos na outbox **na mesma transação**; se a inserção falhar, o status não muda (rollback) ([09:40]–[09:41] Bruno).
2. Evento só é inserido para endpoints ativos que subscreveram o `toStatus`; se nenhum quiser, nada é inserido ([09:34] Bruno, Diego).
3. Primeira tentativa de entrega em até 10 segundos após o commit, com polling de 2 segundos ([09:02] Marcos, [09:09] Diego).
4. Retry 1m/5m/30m/2h/12h (5 tentativas) e, após a 5ª falha, evento na DLQ ([09:17]–[09:18] Diego).
5. Replay de DLQ funciona apenas para `ADMIN` e registra quem executou ([09:35]–[09:36] Sofia).
6. Assinatura HMAC-SHA256 verificável pelo cliente; URL `http` é recusada no cadastro ([09:20] Sofia, [09:23] Sofia).
7. Rotação de secret: a antiga continua válida por 24h; depois, morre ([09:21] Sofia).
8. Duplicata: o mesmo `eventId` em todos os retries do mesmo evento ([09:25] Diego).
9. Payload sem itens e com os campos de [09:43] Diego; headers de [09:44]–[09:45] Diego/Sofia.
10. Histórico de entregas retorna as últimas 100, com sucesso/falha, payload, response e tempo de resposta ([09:34] Marcos).
11. Todos os erros do módulo usam o prefixo `WEBHOOK_` e passam pelo error middleware existente, sem mudança nele ([09:28]–[09:29] Bruno).

## Riscos e mitigação

| Risco | Mitigação |
| --- | --- |
| Cliente fora do ar por horas; evento só entregue até ~15h depois | Backoff até 12h cobre manutenções de 2h; DLQ + replay manual recuperam o resto ([09:16]–[09:18] Diego) |
| Secret vazada (precedente em log de cliente, [09:22] Diego) | Secret por endpoint + rotação com grace period de 24h ([09:21] Sofia) |
| Cliente processa duplicata duas vezes (at-least-once) | `X-Event-Id` para dedup + documentação com destaque no portal ([09:25]–[09:26] Diego, Marcos) |
| Eventos acumulam na DLQ sem ninguém perceber | Histórico de entregas expõe falhas ([09:34] Marcos); replay manual por admin ([09:18] Diego). (Não há alerta automático especificado na reunião — ver "Questões em aberto" do RFC.) |
| Worker parado e eventos acumulando na outbox | Processo separado da API ([09:11] Diego); métrica de eventos pendentes e idade do mais antigo (ver "Observabilidade") |

## Integração com o sistema existente

Esta seção nomeia arquivos reais do código-base e como o módulo se integra a cada um. Arquivos marcados como **a criar** não existem hoje — são a contrapartida nova do módulo.

1. **`src/modules/orders/order.service.ts`** — ponto de integração crítico. Em `changeStatus`, dentro do `prisma.$transaction` existente (que já atualiza `orders`, insere em `order_status_history` e ajusta o estoque), o service passa a chamar `publishWebhookEvent(tx, order, fromStatus, toStatus)` ([09:40]–[09:41] Bruno). A função recebe o `tx` client da transação atual — não se injeta um repository inteiro ([09:41] Bruno). Nenhum outro método de `OrderService` muda.
2. **`src/modules/orders/order.status.ts`** — `OrderStatus` (enum Prisma: `PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`), `canTransition` e as transições válidas continuam sendo a fonte da verdade sobre quais mudanças de status existem; a lista de status subscrita por cada webhook (`subscribedStatuses`) usa esse mesmo enum, e o filtro na inserção da outbox compara o `toStatus` com ele ([09:33]–[09:34] Marcos, Bruno).
3. **`prisma/schema.prisma`** — ganha os modelos `WebhookEndpoint`, `WebhookOutbox`, `WebhookDeadLetter` e `WebhookDelivery` (ver "Modelagem de dados"), seguindo o padrão dos modelos existentes: IDs UUID com `@default(uuid())`, `@map` com o nome da tabela e índices explícitos (a outbox tem índice em status e `created_at`, conforme [09:08] Diego).
4. **`src/modules/orders/order.schemas.ts`** — padrão de schemas Zod a ser seguido pelos novos schemas do módulo (`createWebhookSchema`, `updateWebhookSchema`, `listWebhooksQuerySchema`), incluindo `z.nativeEnum(OrderStatus)` para o filtro de status e a validação de URL `https` ([09:23] Sofia).
5. **`src/modules/orders/order.routes.ts` + `src/routes/index.ts` + `src/app.ts`** — o novo router (`src/modules/webhooks/webhook.routes.ts`, a criar) é montado em `buildApiRouter` como `/webhooks`, sob o prefixo `/api/v1` de `src/app.ts`, com `authenticate` e `validate` aplicados como nas rotas de pedidos; o router de admin (`/admin/webhooks/...`) usa `requireRole('ADMIN')`.
6. **`src/shared/errors/http-errors.ts` + `src/shared/errors/app-error.ts` + `src/shared/errors/index.ts`** — as novas classes de erro do módulo estendem `AppError` (ex.: `WebhookNotFoundError` com `WEBHOOK_NOT_FOUND`), no modelo de `InsufficientStockError` e `InvalidStatusTransitionError`, e são exportadas pelo barrel `index.ts` ([09:28] Bruno).
7. **`src/middlewares/error.middleware.ts`** — não muda: já trata `AppError`, `ZodError` e erros Prisma e formata o envelope `{ error: { code, message, details } }` ([09:29] Bruno). Os erros `WEBHOOK_*` passam por ele automaticamente.
8. **`src/middlewares/auth.middleware.ts`** — `authenticate` protege todos os endpoints de webhook; `requireRole('ADMIN')` protege o replay de DLQ ([09:35]–[09:36] Sofia, Larissa). O `customerId` do cadastro vem do body/path, não do JWT ([09:32] Larissa).
9. **`src/shared/logger/index.ts` + `src/middlewares/request-logger.middleware.ts`** — logs do worker usam o Pino existente (com redação de secrets) e o padrão de `durationMs`/`requestId` do request-logger; `X-Event-Id` é o identificador de correlação do worker ([09:29] Bruno).
10. **`src/server.ts` + `src/config/database.ts` + `src/config/env.ts`** — `src/server.ts` é o modelo da nova entry-point `src/worker.ts` (a criar), com seu próprio `PrismaClient` criado por `createPrismaClient()` e as mesmas variáveis de ambiente validadas por `env.ts` (o script `npm run worker` é a criar em `package.json`, que hoje não o tem) ([09:11] Larissa, [09:30] Bruno).
11. **`src/shared/http/response.ts`** — `paginated()` / `PaginatedResponse` são o padrão de resposta das listagens (webhooks por customer e histórico de entregas), como em `OrderService.list`.
12. **`tests/orders.test.ts`** — padrão de testes a seguir (Vitest + Supertest, `getTestApp`, `bootstrapAuthenticatedUser`, envelope de erro `{ error: { code } }`): os novos testes cobrem a inserção atômica na outbox, o filtro por status, o retry/DLQ e o replay com role `ADMIN`. A transcrição prevê "testes ponta a ponta" na estimativa de 3 sprints ([09:46] Larissa).
