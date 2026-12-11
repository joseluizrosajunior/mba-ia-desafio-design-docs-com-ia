# Tracker de Rastreabilidade

Cada item registrado nos documentos deste pacote tem uma linha nesta tabela, com a origem na transcrição da reunião (`TRANSCRICAO.md`, no formato `[hh:mm] Nome`) ou no código existente (`CODIGO`, com o caminho real do arquivo).

- **Cobertura**: 83 linhas, sendo 69 com Fonte `TRANSCRICAO` (83%) e 14 com Fonte `CODIGO`.
- **Convenção**: arquivos e endpoints marcados como "a criar" nos documentos (ex.: `src/modules/webhooks/`, `src/worker.ts`, `POST /api/v1/webhooks/:id/rotate-secret`) são propostas de desenho — não aparecem aqui como `CODIGO`, porque não existem no repositório. Só há linhas `CODIGO` para arquivos que existem de fato.
- **Timestamps**: todos conferidos contra `TRANSCRICAO.md`, com o falante correto em cada linha.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Contexto | Três clientes B2B (Atlas, MaxDistribuição, Nova Cargo) pediram notificação de mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | docs/PRD.md | Risco | Atlas pode migrar para o concorrente se não entregarmos até o fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Latência abaixo de 10 segundos já é "tempo real" para os clientes | TRANSCRICAO | [09:02] Marcos |
| PRD-PRAZO-01 | docs/PRD.md | Prazo | Estimativa de 3 sprints incluindo revisão de segurança | TRANSCRICAO | [09:46] Larissa |
| PRD-PRAZO-02 | docs/PRD.md | Dependência | Sofia reserva no mínimo 2 dias úteis para revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-RF-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook (POST): url, customerId, lista de status; secret gerada e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-RF-02 | docs/PRD.md | Requisito Funcional | Editar webhook via PATCH | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-03 | docs/PRD.md | Requisito Funcional | Remover webhook via DELETE | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-04 | docs/PRD.md | Requisito Funcional | Listar os webhooks de um customer via GET | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-05 | docs/PRD.md | Requisito Funcional | Filtrar por status na inserção da outbox; sem webhook interessado, nada é inserido | TRANSCRICAO | [09:34] Bruno |
| PRD-RF-06 | docs/PRD.md | Requisito Funcional | Evento na outbox dentro da mesma transação da mudança de status; falha dá rollback | TRANSCRICAO | [09:40] Bruno |
| PRD-RF-07 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas (sucesso/falha, payload, response, tempo de resposta) | TRANSCRICAO | [09:34] Marcos |
| PRD-RF-08 | docs/PRD.md | Requisito Funcional | Replay manual de DLQ por admin, com registro de quem executou | TRANSCRICAO | [09:35] Diego; [09:36] Sofia |
| PRD-RF-09 | docs/PRD.md | Requisito Funcional | Rotação de secret via API, com grace period de 24h para a antiga | TRANSCRICAO | [09:21] Sofia |
| PRD-RF-10 | docs/PRD.md | Requisito Funcional | Payload enxuto + headers X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id | TRANSCRICAO | [09:44] Diego |
| PRD-RNF-01 | docs/PRD.md | Requisito Não Funcional | Primeira tentativa de entrega em até 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-RNF-02 | docs/PRD.md | Requisito Não Funcional | Polling do worker a cada 2 segundos | TRANSCRICAO | [09:09] Diego |
| PRD-RNF-03 | docs/PRD.md | Requisito Não Funcional | Timeout de 10s por tentativa; acima disso, falha e retry | TRANSCRICAO | [09:42] Diego |
| PRD-RNF-04 | docs/PRD.md | Requisito Não Funcional | Retry de 5 tentativas, backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| PRD-RNF-05 | docs/PRD.md | Requisito Não Funcional | Payload máximo de 64 KB; acima disso, erro sem truncamento | TRANSCRICAO | [09:24] Diego |
| PRD-RNF-06 | docs/PRD.md | Requisito Não Funcional | URL do webhook obrigatoriamente https; http recusado na validação | TRANSCRICAO | [09:23] Sofia |
| PRD-RNF-07 | docs/PRD.md | Requisito Não Funcional | Semântica at-least-once; dedup pelo cliente via X-Event-Id | TRANSCRICAO | [09:25] Diego |
| PRD-RNF-08 | docs/PRD.md | Requisito Não Funcional | Ordering por order_id com worker único; sem ordering global | TRANSCRICAO | [09:12] Diego |
| PRD-RNF-09 | docs/PRD.md | Requisito Não Funcional | Worker em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-RNF-10 | docs/PRD.md | Requisito Não Funcional | Reuso dos padrões: AppError, Pino, error middleware, prefixo WEBHOOK_ | TRANSCRICAO | [09:30] Larissa |
| PRD-FORA-01 | docs/PRD.md | Fora de escopo | E-mail de aviso quando o webhook falha repetidamente — fora desta fase | TRANSCRICAO | [09:37] Larissa |
| PRD-FORA-02 | docs/PRD.md | Fora de escopo | Dashboard visual para o cliente — projeto separado do time de frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-FORA-03 | docs/PRD.md | Fora de escopo | Rate limiting de envio — observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| PRD-FORA-04 | docs/PRD.md | Fora de escopo | Arquivamento de eventos entregues após ~30 dias — fora desta feature | TRANSCRICAO | [09:08] Diego |
| PRD-FORA-05 | docs/PRD.md | Fora de escopo | Garantia exactly-once — descartada por complexidade | TRANSCRICAO | [09:25] Diego |
| PRD-RISCO-01 | docs/PRD.md | Risco | Perda da Atlas para o concorrente por atraso | TRANSCRICAO | [09:00] Marcos |
| PRD-RISCO-02 | docs/PRD.md | Risco | Secret vazada em log de aplicação do cliente (precedente real) | TRANSCRICAO | [09:22] Diego |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Disparo síncrono no changeStatus — cliente lento travaria outros pedidos | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams / Redis Cluster — overengineering para time pequeno | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger de banco para acordar o worker — MySQL não tem NOTIFY/LISTEN | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Retry indefinido — evento ficaria pendurado para sempre | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | Apenas 3 tentativas — pouco para indisponibilidade de 2h | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa descartada | Secret global da plataforma — vazamento comprometeria todos | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-07 | docs/RFC.md | Alternativa descartada | Exactly-once — exigiria coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| RFC-ABERTA-01 | docs/RFC.md | Questão em aberto | Rate limiting de saída — observar e decidir depois | TRANSCRICAO | [09:38] Diego |
| RFC-ABERTA-02 | docs/RFC.md | Questão em aberto | Escala para múltiplos workers e ordering (partição por order_id ou lock) | TRANSCRICAO | [09:13] Diego |
| RFC-ABERTA-03 | docs/RFC.md | Questão em aberto | Arquivamento de eventos entregues — critério e mecanismo indefinidos | TRANSCRICAO | [09:08] Diego |
| RFC-ABERTA-04 | docs/RFC.md | Questão em aberto | Endurecimento de papéis no CRUD de webhooks — por enquanto qualquer role autenticada | TRANSCRICAO | [09:37] Sofia |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Criação do evento na outbox dentro da transação de changeStatus | TRANSCRICAO | [09:40] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Worker em polling de 2s, eventos pendentes mais antigos primeiro | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Retry com backoff 1m/5m/30m/2h/12h, 5 tentativas | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | DLQ em tabela separada com payload, motivo da falha e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | Payload snapshot renderizado na inserção, não na hora do envio | TRANSCRICAO | [09:52] Larissa |
| FDD-FLUXO-06 | docs/FDD.md | Decisão | IDs da outbox em UUID, seguindo o padrão do projeto | TRANSCRICAO | [09:51] Larissa |
| FDD-ENDPOINT-01 | docs/FDD.md | Contrato | POST de cadastro de webhook; secret devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| FDD-ENDPOINT-02 | docs/FDD.md | Contrato | GET para listar webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| FDD-ENDPOINT-03 | docs/FDD.md | Contrato | PATCH para editar e DELETE para remover webhook | TRANSCRICAO | [09:33] Bruno |
| FDD-ENDPOINT-04 | docs/FDD.md | Contrato | GET /webhooks/:id/deliveries — últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-ENDPOINT-05 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay — replay manual de DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-ENDPOINT-06 | docs/FDD.md | Contrato | Endpoint para o cliente pedir nova secret (rotação) | TRANSCRICAO | [09:21] Sofia |
| FDD-ERRO-01 | docs/FDD.md | Padrão | Códigos de erro do módulo com prefixo WEBHOOK_ | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-02 | docs/FDD.md | Padrão | Exemplos: WEBHOOK_NOT_FOUND, WEBHOOK_INVALID_URL, WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de 10s tratado como falha e marcado para retry | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Limite de 64 KB: erro se ultrapassar, sem truncar | TRANSCRICAO | [09:24] Diego |
| FDD-SEG-01 | docs/FDD.md | Segurança | HMAC-SHA256 sobre o corpo, assinatura no header X-Signature | TRANSCRICAO | [09:20] Sofia |
| FDD-SEG-02 | docs/FDD.md | Segurança | TLS obrigatório; http recusado com erro de validação no schema Zod | TRANSCRICAO | [09:23] Sofia |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logger Pino já usado no projeto inteiro; nada de novo | TRANSCRICAO | [09:29] Bruno |
| FDD-INT-01 | docs/FDD.md | Integração | Função publishWebhookEvent(tx, order, fromStatus, toStatus) recebendo o tx da transação | TRANSCRICAO | [09:41] Bruno |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Padrão Outbox no MySQL | TRANSCRICAO | [09:06] Diego |
| ADR-002 | docs/adrs/ADR-002-worker-processo-separado-polling.md | Decisão | Worker em processo separado, em polling de 2 segundos | TRANSCRICAO | [09:09] Diego |
| ADR-003 | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Decisão | Retry com backoff exponencial e DLQ | TRANSCRICAO | [09:17] Diego |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Decisão | HMAC-SHA256 com secret por endpoint | TRANSCRICAO | [09:21] Sofia |
| ADR-005 | docs/adrs/ADR-005-at-least-once-x-event-id.md | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:25] Diego |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | Reuso dos padrões existentes do projeto | TRANSCRICAO | [09:30] Larissa |
| COD-01 | docs/FDD.md | Código existente | changeStatus transacional: update de orders, insert em history, ajuste de estoque | CODIGO | src/modules/orders/order.service.ts |
| COD-02 | docs/FDD.md | Código existente | Máquina de estados: transições válidas, canTransition, débito/reposição de estoque | CODIGO | src/modules/orders/order.status.ts |
| COD-03 | docs/FDD.md | Código existente | Modelos Order/OrderStatusHistory e enum OrderStatus; padrão de IDs UUID | CODIGO | prisma/schema.prisma |
| COD-04 | docs/FDD.md | Código existente | Classe base AppError (statusCode, errorCode, details) | CODIGO | src/shared/errors/app-error.ts |
| COD-05 | docs/FDD.md | Código existente | Classes InsufficientStockError (INSUFFICIENT_STOCK) e InvalidStatusTransitionError | CODIGO | src/shared/errors/http-errors.ts |
| COD-06 | docs/FDD.md | Código existente | Error middleware centralizado: AppError, ZodError, Prisma; envelope { error: { code, message } } | CODIGO | src/middlewares/error.middleware.ts |
| COD-07 | docs/FDD.md | Código existente | authenticate (Bearer JWT) e requireRole (ADMIN/OPERATOR) | CODIGO | src/middlewares/auth.middleware.ts |
| COD-08 | docs/FDD.md | Código existente | Logger Pino com redação de *.password, *.token, *.passwordHash | CODIGO | src/shared/logger/index.ts |
| COD-09 | docs/FDD.md | Código existente | Montagem das rotas sob /api/v1 (orders, customers, products, users, auth) | CODIGO | src/routes/index.ts |
| COD-10 | docs/FDD.md | Código existente | Schemas Zod por módulo; z.nativeEnum(OrderStatus); paginação page/pageSize | CODIGO | src/modules/orders/order.schemas.ts |
| COD-11 | docs/FDD.md | Código existente | Resposta paginada padrão: paginated() / PaginatedResponse | CODIGO | src/shared/http/response.ts |
| COD-12 | docs/FDD.md | Código existente | Entry-point do servidor (modelo para o futuro src/worker.ts); shutdown SIGINT/SIGTERM | CODIGO | src/server.ts |
| COD-13 | docs/FDD.md | Código existente | Middleware validate: valida body/query/params com Zod | CODIGO | src/middlewares/validate.middleware.ts |
| COD-14 | docs/PRD.md | Código existente | Padrão de testes: Vitest + Supertest, app de teste, usuário autenticado | CODIGO | tests/orders.test.ts |
