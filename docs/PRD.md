# PRD — Sistema de Webhooks de Notificação de Pedidos

## Resumo e contexto da feature

O OMS (Order Management System) não tem nenhum mecanismo de notificação externa. Três clientes B2B — Atlas Comercial, MaxDistribuição e Nova Cargo — pediram formalmente para ser notificados quando o status dos pedidos deles muda ([09:00] Marcos). Hoje eles consultam `GET /orders` repetidamente para detectar mudanças.

Esta feature cria um sistema de **webhooks outbound**: quando o status de um pedido muda, o OMS dispara uma notificação HTTP para a URL cadastrada pelo cliente, com o evento assinado e rastreável. A decisão técnica foi tomada na reunião registrada em `TRANSCRICAO.md` (quinta-feira, 09:00, ~55 minutos, 5 participantes) e está formalizada nos ADRs em `docs/adrs/`, na proposta técnica (`docs/RFC.md`) e na especificação de implementação (`docs/FDD.md`).

## Problema e motivação

- **Integração lenta e cara para o cliente**: o polling de `GET /orders` obriga o cliente a ficar consultando para ver se algo mudou ([09:00] Marcos).
- **Risco comercial concreto**: a Atlas sugeriu que, se não entregarmos até o fim do trimestre, pode migrar para o concorrente ([09:00] Marcos).
- **Sem notificação em tempo real**: não existe hoje nenhum canal push do OMS para fora; o cliente só descobre a mudança quando consulta ([09:00] Marcos).
- **Restrição técnica**: a mudança de status é uma transação pesada e não pode ganhar uma chamada HTTP síncrona (ver RFC/ADRs) — a solução precisa ser assíncrona sem perder a atomicidade.

## Público-alvo e cenários de uso

### Público-alvo

- **Clientes B2B integrados**: Atlas Comercial, MaxDistribuição e Nova Cargo — os três que fizeram o pedido formal ([09:00] Marcos). São eles que cadastram URLs, validam assinaturas HMAC e deduplicam eventos.
- **Operadores internos**: usuários autenticados do OMS que cadastram e gerenciam webhooks via API.
- **Administradores internos** (role `ADMIN`): únicos que podem reprocessar eventos da DLQ ([09:35]–[09:36] Sofia, Larissa).

### Cenários de uso

1. **Atlas quer saber quando um pedido é enviado**: cadastra um webhook ouvindo apenas `SHIPPED` e `DELIVERED`; quando o pedido vira `SHIPPED`, recebe o evento em segundos e atualiza o sistema dela, sem polling ([09:33] Marcos).
2. **Cliente fora do ar durante manutenção**: o OMS tenta entregar, falha, e retenta com backoff ao longo de ~15 horas; se o cliente voltar nesse período, recebe o evento sem intervenção nossa ([09:16]–[09:17] Diego).
3. **Evento perdido após 5 tentativas**: o evento vai para a DLQ; um admin reprocessa manualmente e o cliente recebe a notificação ([09:18] Diego, [09:35] Diego).
4. **Secret vazada no cliente**: o cliente pede uma nova secret pela API e migra os sistemas dele em até 24 horas, sem downtime de entrega ([09:21] Sofia).
5. **Cliente investiga uma entrega**: consulta o histórico das últimas 100 entregas daquele webhook, com sucesso/falha, payload, resposta e tempo de resposta ([09:34] Marcos).

## Objetivos e métricas de sucesso

| # | Objetivo | Métrica | Meta |
| --- | --- | --- | --- |
| O1 | Notificar em "tempo real" na definição dos clientes | Tempo entre o commit da mudança de status e a primeira tentativa de entrega | **≤ 10 segundos** ([09:02] Marcos) |
| O2 | Eliminar o polling dos 3 clientes solicitantes | Clientes B2B com webhook ativo em produção | **3 de 3** — Atlas Comercial, MaxDistribuição e Nova Cargo ([09:00] Marcos) |
| O3 | Não perder nenhuma notificação por falha da transação | Mudanças de status com webhook inscrito que geram evento na outbox | **100%**, pela atomicidade transacional ([09:06] Diego, [09:40] Bruno) |
| O4 | Entregar até o fim do trimestre, conforme exigência da Atlas | Prazo de entrega | **Fim do trimestre** ([09:00] Marcos); estimativa do time: 3 sprints ([09:46] Larissa) |

> As metas acima usam apenas números presentes na transcrição. Não há meta de disponibilidade (ex.: 99,9%) porque a reunião não definiu nenhuma.

## Escopo

### Incluso

- Cadastro, edição, remoção e listagem de webhooks por customer, com filtro por status de pedido.
- Publicação de eventos na outbox dentro da transação de mudança de status.
- Worker em processo separado (polling de 2s) com retry (5 tentativas, backoff 1m/5m/30m/2h/12h) e DLQ com replay manual por admin.
- Assinatura HMAC-SHA256 com secret por endpoint, rotação com grace period de 24h, TLS obrigatório, limite de payload de 64 KB.
- Histórico das últimas 100 entregas por webhook.
- Payload enxuto e headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`.
- Documentação do contrato no portal do desenvolvedor (responsabilidade do Marcos, [09:26] e [09:40]).

### Fora de escopo

- **Notificação por e-mail quando o webhook falha repetidamente**: descartado para esta fase; "talvez próxima fase, depois que a gente medir o impacto" ([09:37] Larissa, Marcos).
- **Dashboard visual para o cliente acompanhar webhooks**: só endpoints; painel é projeto separado do time de frontend ([09:39]–[09:40] Marcos, Larissa).
- **Rate limiting de envio por cliente**: não faz parte do escopo; observar e decidir depois se virar problema ([09:38]–[09:39] Diego, Larissa).
- **Arquivamento de eventos entregues** ("depois de 30 dias ou assim"): fora do escopo desta feature ([09:08] Diego).
- **Garantia de ordering global / múltiplos workers em paralelo**: garantia apenas por `order_id` com worker único ([09:12]–[09:13] Diego).
- **Garantia exactly-once**: descartada; a semântica é at-least-once ([09:25] Diego).

## Requisitos funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| RF-01 | Cadastrar webhook via `POST`: informar `url`, `customerId` e lista de status a ouvir; a secret é gerada pelo sistema e devolvida na criação | [09:31] Marcos |
| RF-02 | Editar webhook via `PATCH` (URL, status ouvidos, estado ativo) | [09:33] Bruno |
| RF-03 | Remover webhook via `DELETE` | [09:33] Bruno |
| RF-04 | Listar os webhooks de um customer via `GET` | [09:33] Bruno |
| RF-05 | Filtrar por status na inserção da outbox: se nenhum webhook do customer quiser aquele status, nenhum evento é inserido | [09:33]–[09:34] Bruno, Diego |
| RF-06 | Publicar o evento na outbox dentro da mesma transação da mudança de status; se a inserção falhar, rollback (status não muda) | [09:06] Diego; [09:40]–[09:41] Bruno |
| RF-07 | Consultar o histórico das últimas 100 entregas de um webhook (`GET /webhooks/:id/deliveries`), com sucesso/falha, payload, response e tempo de resposta | [09:34] Marcos |
| RF-08 | Reprocessar manualmente um evento da DLQ via `POST /admin/webhooks/dead-letter/:id/replay`, apenas com role `ADMIN` e com registro de quem executou | [09:18] Diego; [09:35]–[09:36] Diego, Sofia |
| RF-09 | Rotacionar a secret do endpoint via API, com a secret antiga válida por 24 horas em paralelo (grace period) | [09:21] Sofia |
| RF-10 | Enviar o evento com payload JSON enxuto (`event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents`, sem itens) e headers `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id` | [09:43] Diego; [09:44] Diego; [09:45] Sofia |

## Requisitos não funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| RNF-01 | Primeira tentativa de entrega em até 10 segundos após a mudança de status | [09:02] Marcos |
| RNF-02 | Polling do worker a cada 2 segundos | [09:09] Diego |
| RNF-03 | Timeout de 10 segundos por tentativa de entrega; acima disso, tratar como falha e retentar | [09:42] Diego |
| RNF-04 | Retry de 5 tentativas com backoff 1m/5m/30m/2h/12h (~15h de janela) | [09:15]–[09:17] Diego |
| RNF-05 | Payload de no máximo 64 KB; acima disso, erro (sem truncamento) | [09:23]–[09:24] Sofia, Diego |
| RNF-06 | URL do webhook obrigatoriamente `https`; `http` é recusado na validação | [09:23] Sofia |
| RNF-07 | Semântica at-least-once; deduplicação pelo cliente via `X-Event-Id` | [09:24]–[09:25] Diego |
| RNF-08 | Ordering garantido por `order_id` enquanto houver um único worker; sem garantia de ordering global | [09:12]–[09:13] Diego; [09:14] Marcos |
| RNF-09 | Worker em processo separado da API | [09:11] Diego |
| RNF-10 | Reuso dos padrões existentes: `AppError`, Pino, error middleware, módulo em `src/modules/webhooks`, prefixo `WEBHOOK_` nos códigos de erro | [09:27]–[09:30] Bruno, Diego, Larissa |

## Decisões e trade-offs principais

| Decisão | Trade-off aceito | ADR |
| --- | --- | --- |
| Outbox no MySQL, sem fila externa | Simplicidade e atomicidade em troca de polling e de uma tabela que cresce até o arquivamento futuro | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| Worker separado em polling de 2s | Latência mínima de até 2s em troca de simplicidade e isolamento de falhas | [ADR-002](./adrs/ADR-002-worker-processo-separado-polling.md) |
| Retry 5x + DLQ, sem retry infinito | Eventos podem exigir replay manual em troca de nunca ficarem pendurados para sempre | [ADR-003](./adrs/ADR-003-retry-backoff-e-dlq.md) |
| HMAC-SHA256, secret por endpoint | Gestão de secrets mais complexa em troca de blast radius contido por cliente | [ADR-004](./adrs/ADR-004-hmac-sha256-secret-por-endpoint.md) |
| At-least-once com `X-Event-Id` | Responsabilidade de deduplicação transferida ao cliente em troca de simplicidade (sem exactly-once) | [ADR-005](./adrs/ADR-005-at-least-once-x-event-id.md) |
| Reuso máximo dos padrões do projeto | Consistência com o código existente em troca de herdar suas limitações | [ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes.md) |

## Dependências

- **MySQL + Prisma existentes**: a feature não cria infraestrutura nova; depende do banco atual e do padrão de modelos em `prisma/schema.prisma` ([09:07] Diego).
- **Portal do desenvolvedor**: Marcos documenta o contrato (HMAC, `X-Event-Id`, at-least-once) para os clientes integrarem ([09:26] Marcos, [09:40] Marcos).
- **Revisão de segurança da Sofia**: mínimo de dois dias úteis para revisar HMAC e geração de secret antes do deploy ([09:46] Sofia).
- **Implementação no lado do cliente**: os clientes precisam verificar a assinatura HMAC e deduplicar por `event_id` — sem isso, duplicatas podem ser processadas duas vezes ([09:25] Diego, Sofia).
- **Comunicação de prazo**: Marcos confirma o prazo com a Atlas ([09:47] Marcos).

## Riscos e mitigação

| # | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| R1 | Atraso na entrega e perda da Atlas para o concorrente | Alta — a Atlas já condicionou a permanência à entrega até o fim do trimestre | Alto — perda de um dos 3 clientes B2B solicitantes | Estimativa de 3 sprints com revisão de segurança incluída; Marcos confirma o prazo com a Atlas ([09:00] Marcos, [09:46]–[09:47] Larissa, Marcos) |
| R2 | Secret de webhook vazada (precedente: cliente vazou secret em log de aplicação dele) | Média — já aconteceu antes | Alto — se fosse secret global, comprometeria todos os clientes | Secret única por endpoint (blast radius contido) + rotação com grace period de 24h ([09:21]–[09:22] Sofia, Diego) |
| R3 | Cliente processa o mesmo evento duas vezes por não deduplicar | Média — depende de implementação no lado do cliente | Médio — efeitos duplicados no sistema do cliente | `X-Event-Id` único por evento + documentação com destaque no portal do desenvolvedor ([09:25]–[09:26] Diego, Sofia, Marcos) |
| R4 | Cliente fora do ar por mais de ~15h e evento cai na DLQ sem ninguém perceber | Baixa — exigiria indisponibilidade superior à janela de retry | Médio — notificação atrasada até o replay manual | DLQ em tabela separada com motivo e payload + histórico de entregas para investigação + replay manual por admin ([09:18] Diego, [09:34] Marcos) |
| R5 | Cliente lento degrada a entrega ou trava a mudança de status | Baixa — mitigado pelo desenho assíncrono | Alto — se ocorresse, afetaria o caminho crítico de pedidos | Disparo assíncrono via outbox (nada de HTTP síncrono na transação) + timeout de 10s por tentativa ([09:04] Bruno, [09:42] Diego) |

> Probabilidade e impacto são avaliações qualitativas (Alta/Média/Baixa) baseadas na transcrição — a reunião não atribuiu percentuais a nenhum risco.

## Critérios de aceitação

1. Os 3 clientes (Atlas Comercial, MaxDistribuição e Nova Cargo) conseguem cadastrar webhooks e receber notificações de mudança de status ([09:00] Marcos, [09:31] Marcos).
2. A primeira tentativa de entrega ocorre em até 10 segundos após a mudança de status (O1).
3. Nenhuma mudança de status ocorre sem o evento correspondente na outbox, e nenhum evento existe sem a mudança de status (O3).
4. Um cliente fora do ar por 2 horas (manutenção planejada) recebe o evento dentro da janela de retry, sem intervenção manual ([09:16] Diego).
5. Após 5 tentativas sem sucesso, o evento está na DLQ e pode ser reprocessado por um admin ([09:18] Diego, [09:35] Diego).
6. O cliente consegue validar a origem e a integridade do payload com HMAC-SHA256 e a secret do endpoint ([09:20] Sofia).
7. A secret antiga continua válida por 24h após a rotação ([09:21] Sofia).
8. O histórico de entregas mostra as últimas 100 entregas com sucesso/falha, payload, response e tempo de resposta ([09:34] Marcos).
9. A revisão de segurança da Sofia foi feita antes do deploy ([09:46] Sofia, [09:49] Sofia).

## Estratégia de testes e validação

- **Testes ponta a ponta** da integração no `OrderService` e do fluxo completo, previstos na estimativa de 3 sprints ([09:46] Larissa). O padrão a seguir é o de `tests/orders.test.ts` (Vitest + Supertest, app de teste, usuário autenticado, envelope de erro `{ error: { code } }`).
- **Atomicidade**: teste de que a falha na inserção da outbox dá rollback na mudança de status — o caso "status mudou e evento não saiu" não pode existir ([09:40]–[09:41] Bruno).
- **Filtro por status**: teste de que um status não subscrito não gera evento ([09:34] Bruno, Diego).
- **Retry/DLQ**: teste da progressão 1m/5m/30m/2h/12h e da ida para a DLQ após a 5ª tentativa ([09:17]–[09:18] Diego).
- **Replay**: teste de que apenas role `ADMIN` consegue reprocessar e de que o replay é registrado ([09:35]–[09:36] Sofia).
- **Segurança**: validação de HMAC-SHA256, recusa de URL `http`, limite de 64 KB e rotação com grace period de 24h ([09:20]–[09:24] Sofia, Diego) — com revisão dedicada da Sofia antes do deploy ([09:46] Sofia).
- **Validação com os clientes**: Marcos atualiza os clientes e confirma o prazo com a Atlas ([09:47]–[09:49] Marcos).
