# ADR-006 — Reuso dos padrões existentes do projeto

## Status

Aceita. Decidida na reunião técnica registrada em `TRANSCRICAO.md` ([09:27]–[09:30] Bruno, Diego, Larissa).

## Contexto

O OMS já tem padrões consolidados: cada domínio é um módulo com controller, service, repository, routes e schemas; erros usam `AppError` e classes específicas; logs usam Pino; autenticação usa JWT com `requireRole`; validações usam Zod. A reunião decidiu que o módulo de webhooks segue esses padrões em vez de introduzir novas bibliotecas ou convenções — "reuso máximo do que já existe" ([09:30] Larissa).

## Decisão

O módulo de webhooks é construído como um módulo igual aos outros, em `src/modules/webhooks/` (a criar), com controller, service, repository, routes e schemas ([09:27] Bruno), e:

- **Erros**: novas classes seguem `AppError` e as classes específicas existentes (`InsufficientStockError`, `InvalidStatusTransitionError`), com códigos no padrão existente — prefixo `WEBHOOK_` para tudo do módulo, por exemplo `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno, [09:29] Larissa).
- **Logger**: Pino, já usado no projeto inteiro; nada de novo ([09:29] Bruno).
- **Middleware de erro centralizado**: já trata `AppError`, Zod e Prisma; os erros do módulo passam por ele sem nenhuma mudança ([09:29] Bruno).
- **Validação**: schemas Zod, no mesmo padrão dos demais módulos ([09:23] Sofia, para a validação de `https`; [09:27] Bruno).
- **Autenticação/autorização**: endpoints autenticados normalmente; o endpoint de replay de DLQ exige role `ADMIN`, reaproveitando o `requireRole` existente ([09:35]–[09:36] Sofia, Larissa).
- **Worker**: a lógica de processamento fica dentro do módulo, por exemplo em `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts` (a criar), com a entry-point separada `src/worker.ts` (ver ADR-002) ([09:28] Bruno).
- **Banco**: o worker abre sua própria instância de `PrismaClient` no mesmo banco (ver ADR-002) ([09:30] Bruno).

## Alternativas Consideradas

- **Introduzir uma biblioteca/framework de filas ou um novo padrão de erros para o módulo**: descartada implicitamente — a reunião optou pelo reuso máximo; nada no código ou na transcrição justifica uma exceção ([09:30] Larissa).
- **Criar um serviço de webhooks fora do monolito (serviço separado)**: não discutida na reunião e descartada por coerência com a decisão: o módulo vive no mesmo projeto, no mesmo padrão dos demais módulos ([09:27] Bruno).

## Consequências

### Positivas

- **Curva de aprendizado zero para o time**: quem conhece `src/modules/orders/` conhece a estrutura de `src/modules/webhooks/` ([09:27] Bruno).
- **Comportamento de erro consistente**: clientes da API recebem o mesmo envelope de erro (`{ error: { code, message, details } }`) dos demais módulos, tratado pelo mesmo middleware ([09:29] Bruno; `src/middlewares/error.middleware.ts`).
- **Menos código novo para revisar**: a revisão de segurança da Sofia pode se concentrar em HMAC e geração de secret, e não em plumbing ([09:46] Sofia).

### Negativas

- **Herda as limitações dos padrões atuais**: por exemplo, o envelope de erro e a paginação existentes passam a valer para webhooks, mesmo que um formato diferente fosse mais conveniente — a consistência foi priorizada.
- **Acoplamento ao monolito**: o módulo nasce dentro da mesma aplicação; uma futura extração para serviço próprio exigiria desacoplamento.

## Referências (arquivos reais do código-base)

- `src/modules/orders/order.controller.ts`, `src/modules/orders/order.service.ts`, `src/modules/orders/order.repository.ts`, `src/modules/orders/order.routes.ts`, `src/modules/orders/order.schemas.ts` — o módulo a ser espelhado pela nova pasta `src/modules/webhooks/` (a criar).
- `src/shared/errors/app-error.ts` — classe base `AppError`.
- `src/shared/errors/http-errors.ts` — `InsufficientStockError` (`INSUFFICIENT_STOCK`) e `InvalidStatusTransitionError` (`INVALID_STATUS_TRANSITION`), modelos das novas classes `WEBHOOK_*`.
- `src/shared/errors/index.ts` — barrel de exportação dos erros.
- `src/middlewares/error.middleware.ts` — tratamento centralizado de `AppError`, `ZodError` e erros Prisma.
- `src/middlewares/auth.middleware.ts` — `authenticate` e `requireRole`.
- `src/middlewares/validate.middleware.ts` — validação de `body`/`query`/`params` com Zod.
- `src/shared/logger/index.ts` — logger Pino (com redação de `*.password`, `*.token`, `*.passwordHash`).
- `src/shared/http/response.ts` — `paginated()` / `PaginatedResponse`, padrão de listagem a seguir.
- `src/app.ts` — `buildApp` / `buildControllers`; o novo módulo é plugado em `src/routes/index.ts` como os demais.
- `src/config/database.ts` — `createPrismaClient()`.
- `TRANSCRICAO.md`: [09:27]–[09:30] Bruno/Diego/Larissa, [09:35]–[09:36] Sofia/Larissa.
