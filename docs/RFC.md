# RFC — Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Autora | Larissa (Tech Lead) |
| Status | Em revisão |
| Data | Reunião técnica — quinta-feira, 09:00 (`TRANSCRICAO.md`) |
| Revisores | Marcos (Product Manager), Bruno (Engenheiro Pleno, time de Pedidos), Diego (Engenheiro Sênior, time de Plataforma), Sofia (Engenheira de Segurança) |
| Documentos relacionados | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md), [ADR-002](./adrs/ADR-002-worker-processo-separado-polling.md), [ADR-003](./adrs/ADR-003-retry-backoff-e-dlq.md), [ADR-004](./adrs/ADR-004-hmac-sha256-secret-por-endpoint.md), [ADR-005](./adrs/ADR-005-at-least-once-x-event-id.md), [ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes.md) |
| Especificação de implementação | [FDD](./FDD.md) |
| Requisitos de produto | [PRD](./PRD.md) |

> Nota sobre a data: a transcrição registra apenas "quinta-feira, 09:00" e duração de ~55 minutos, sem data de calendário. Nenhuma data foi inventada neste documento.

## TL;DR

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) querem ser notificados quando o status dos pedidos deles muda, em vez de consultar `GET /orders` repetidamente. Propomos webhooks **outbound** com padrão **outbox no MySQL**: a mudança de status insere o evento na tabela `webhook_outbox` dentro da mesma transação que atualiza o pedido; um **worker em processo separado, em polling de 2 segundos**, dispara os HTTPs. Entrega **at-least-once** com `X-Event-Id` para deduplicação no cliente, retry com backoff exponencial (5 tentativas: 1m/5m/30m/2h/12h) e DLQ em tabela separada com replay manual por admin. Autenticação por **HMAC-SHA256 com secret por endpoint**, rotação com grace period de 24h e TLS obrigatório. Estimativa: **3 sprints**, incluindo revisão de segurança. O detalhamento de implementação está no FDD; este RFC propõe e abre para revisão.

## Contexto e problema

Hoje os três clientes ficam batendo no `GET /orders` de tempos em tempos para ver se algo mudou, o que deixa a integração lenta e cara para eles ([09:00] Marcos). A Atlas chegou a sugerir que, se não entregarmos até o fim do trimestre, pode migrar para o concorrente ([09:00] Marcos).

O OMS não tem nenhum mecanismo de notificação externa, eventos, filas ou webhooks. A mudança de status é uma transação pesada — atualiza `orders`, insere em `order_status_history` e decrementa `stock_quantity` ([09:04] Bruno) — e qualquer solução precisa preservar a atomicidade dessa transação: não pode existir mudança de status sem evento, nem evento sem mudança de status ([09:06] Diego, [09:40]–[09:41] Bruno).

Para os clientes, "tempo real" significa qualquer coisa abaixo de 10 segundos ([09:02] Marcos). Os webhooks são apenas de saída: os clientes querem receber, não enviar ([09:02]–[09:03] Marcos, Sofia).

## Proposta técnica

Visão geral da solução (o detalhe de implementação está no FDD):

1. **Cadastro**: o cliente cadastra webhooks via API autenticada, informando URL e a lista de status que quer ouvir; a secret é gerada por nós e devolvida na criação. O `customer_id` é passado no body ou no path, não vem do JWT ([09:31]–[09:33] Marcos, Bruno, Larissa).
2. **Publicação**: no `changeStatus` do `OrderService`, a função `publishWebhookEvent(tx, order, fromStatus, toStatus)` insere o evento na outbox **dentro da mesma transação** — filtrando pelos status que cada webhook quer ouvir; se nenhum webhook quiser aquele status, nada é inserido ([09:33]–[09:34] Bruno, Diego; [09:40]–[09:41] Bruno). O payload é um snapshot renderizado na inserção ([09:51]–[09:52] Larissa).
3. **Entrega**: o worker (processo separado, polling de 2s) lê os pendentes mais antigos, assina o payload com HMAC-SHA256 e faz o POST com timeout de 10 segundos ([09:09] Diego, [09:20] Sofia, [09:42] Diego).
4. **Falhas**: retry com backoff 1m/5m/30m/2h/12h (5 tentativas); esgotadas, o evento vai para a DLQ e pode ser reprocessado manualmente por um admin ([09:15]–[09:18] Diego, [09:35]–[09:36] Diego, Sofia).
5. **Contrato com o cliente**: payload JSON enxuto (`event_id`, `event_type: "order.status_changed"`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents` — sem itens), headers `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id` ([09:43]–[09:45] Diego, Sofia).
6. **Padrões**: o módulo segue o padrão dos demais módulos do projeto (`src/modules/webhooks/` com controller, service, repository, routes e schemas), reusa `AppError`, Pino e o error middleware centralizado (ver ADR-006).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| **Disparo síncrono no `changeStatus`** | Um cliente lento travaria a mudança de status de outros pedidos; a falha do cliente não pode provocar rollback da mudança de status ([09:04] Bruno, [09:06] Diego). |
| **Redis Streams / Redis Cluster como fila** | Exigiria subir mais infraestrutura para um time pequeno; considerado overengineering — o outbox no MySQL existente resolve ([09:07] Diego). |
| **Trigger de banco para acordar o worker** | O MySQL não tem listener nativo como o `NOTIFY`/`LISTEN` do Postgres; trigger só executa SQL e não notifica processo externo ([09:09] Diego). |
| **Retry indefinido com backoff** | O evento ficaria pendurado para sempre se o cliente sumisse ([09:15] Diego). |
| **Apenas 3 tentativas** | Pouco: 3 tentativas em ~30 minutos matariam a entrega durante uma indisponibilidade de 2 horas, como a de manutenção planejada já observada ([09:16] Diego). |
| **Secret global da plataforma** | Se vazasse uma, vazava tudo; cada endpoint tem secret própria ([09:21] Sofia). |
| **Garantia exactly-once** | Exigiria coordenação dos dois lados e ficaria muito mais complexa; at-least-once com `X-Event-Id` resolve 99% dos casos ([09:25] Diego). |

## Questões em aberto

1. **Rate limiting de envio por cliente**: se um cliente tiver 50 pedidos mudando de status em um minuto, bombardeamos ele com 50 chamadas? Decisão adiada: observar e implementar se virar problema ([09:38]–[09:39] Diego, Larissa).
2. **Escala para múltiplos workers e ordering**: hoje há garantia de ordem por `order_id` com worker único; escalar para workers em paralelo perde a garantia. Particionamento por `order_id` ou lock pessimista foram citados como caminhos futuros, não decididos ([09:12]–[09:13] Diego).
3. **Arquivamento de eventos entregues**: mencionado como "depois de 30 dias ou assim", explicitamente fora do escopo desta feature; o critério e o mecanismo ficam para depois ([09:08] Diego).
4. **Endurecimento de papéis no CRUD de webhooks**: por enquanto qualquer role autenticada pode gerenciar webhooks; endurecer ficou para mais pra frente ([09:36]–[09:37] Sofia, Marcos).

## Impacto e riscos

- **Impacto no cliente**: Atlas, MaxDistribuição e Nova Cargo deixam de fazer polling e passam a receber notificações em até 10 segundos; a Atlas condicionou a permanência à entrega até o fim do trimestre ([09:00] Marcos).
- **Impacto no sistema**: uma nova tabela transacional no caminho crítico de `changeStatus` (inserção na outbox dentro da transação) e um novo processo (worker) para operar. A transação fica ligeiramente mais pesada, mas sem chamadas HTTP síncronas ([09:04] Bruno, [09:06] Diego).
- **Risco — secret vazada no cliente**: precedente real de vazamento em log de aplicação de cliente ([09:22] Diego). Mitigado por secret por endpoint e rotação com grace period de 24h (ADR-004).
- **Risco — duplicatas processadas duas vezes pelo cliente**: inerente ao at-least-once; mitigado pela documentação com destaque no portal do desenvolvedor ([09:25]–[09:26] Diego, Sofia, Marcos).
- **Risco — prazo**: estimativa de 3 sprints incluindo a revisão de segurança da Sofia (mínimo de dois dias úteis antes do deploy) ([09:46] Larissa, Sofia).

## Decisões relacionadas

- [ADR-001 — Padrão Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker em processo separado, em polling de 2 segundos](./adrs/ADR-002-worker-processo-separado-polling.md)
- [ADR-003 — Retry com backoff exponencial e DLQ](./adrs/ADR-003-retry-backoff-e-dlq.md)
- [ADR-004 — Autenticação HMAC-SHA256 com secret por endpoint](./adrs/ADR-004-hmac-sha256-secret-por-endpoint.md)
- [ADR-005 — Garantia at-least-once com `X-Event-Id`](./adrs/ADR-005-at-least-once-x-event-id.md)
- [ADR-006 — Reuso dos padrões existentes do projeto](./adrs/ADR-006-reuso-dos-padroes-existentes.md)
