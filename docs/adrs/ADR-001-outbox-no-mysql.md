# ADR-001 — Padrão Outbox no MySQL

## Status

Aceita. Decidida na reunião técnica registrada em `TRANSCRICAO.md` ([09:06] Diego, [09:08] Larissa).

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram para ser notificados quando o status dos pedidos deles muda ([09:00] Marcos). Hoje eles consultam `GET /orders` repetidamente, o que deixa a integração lenta e cara ([09:00] Marcos).

A mudança de status já é uma transação pesada: atualiza `orders`, insere em `order_status_history` e decrementa `stock_quantity` dos produtos do pedido ([09:04] Bruno, confirmado em `src/modules/orders/order.service.ts`, método `changeStatus`). Se o disparo do webhook fosse síncrono dentro dessa transação, um cliente lento travaria a mudança de status de outros pedidos, e uma falha do cliente levantaria a dúvida sobre dar rollback na mudança de status — o que não faz sentido ([09:04] Bruno).

Era preciso um mecanismo que garantisse: se a transação principal fez commit, o evento foi registrado; se ela deu rollback, o evento some junto ([09:06] Diego).

## Decisão

Adotar o padrão **Outbox no MySQL existente**:

- Na mesma transação SQL que atualiza o pedido e insere o histórico de status, inserir também uma linha na tabela `webhook_outbox` com o evento (decisão registrada em [09:06] Diego e [09:40]–[09:41] Bruno).
- Um worker separado lê essa tabela e dispara as chamadas HTTP ([09:06] Diego).
- A tabela tem índice no campo de status e em `created_at`; o worker lê só os pendentes, em batch pequeno, processa e marca como entregue ([09:08] Diego).
- O evento guarda o **payload já renderizado (snapshot) no momento da inserção**, e não apenas o `order_id`: se o pedido mudar depois, o evento continua refletindo o estado de quando o status mudou ([09:51]–[09:52] Larissa, Diego, Bruno).
- O identificador do evento na outbox é UUID, seguindo o padrão do restante do projeto, em que tudo é UUID ([09:51] Larissa, Diego; confirmado em `prisma/schema.prisma`, onde todos os modelos usam `@id @default(uuid())`).
- O arquivamento das linhas entregues (mencionado como "depois de 30 dias ou assim") ficou **fora do escopo desta feature** ([09:08] Diego).

## Alternativas Consideradas

- **Disparo síncrono dentro do `OrderService.changeStatus`**: descartada — um cliente lento travaria mudanças de status de outros pedidos e a falha do cliente não pode provocar rollback da mudança de status ([09:04] Bruno, [09:05]–[09:06] Diego).
- **Redis Streams (ou outra fila externa)**: descartada — exigiria subir mais infraestrutura (Redis Cluster) para um time pequeno; foi considerada overengineering, e o outbox no MySQL existente resolve ([09:07] Diego, Larissa).

## Consequências

### Positivas

- **Atomicidade garantida pelo banco**: é impossível o status mudar sem o evento ser registrado, e impossível o evento existir sem a mudança de status ([09:06] Diego, [09:40]–[09:41] Bruno).
- **Nenhuma infraestrutura nova**: reusa o MySQL e o Prisma já em produção; nada a provisionar, monitorar ou pagar a mais ([09:07] Diego).
- **Rastreabilidade**: a tabela de outbox é, por si só, um registro auditável de tudo o que foi (ou não foi) disparado.
- **Snapshot no evento**: o payload enviado corresponde exatamente ao estado do pedido no momento da transição ([09:52] Larissa).

### Negativas

- **Acoplamento ao banco relacional como fila**: a tabela cresce com o volume de eventos e precisa de arquivamento futuro; sem ele, leituras e manutenção degradam com o tempo ([09:08] Diego — arquivamento adiado).
- **Polling em vez de notificação push**: há latência mínima de leitura (ver ADR-002) e leituras periódicas mesmo sem eventos pendentes.
- **Sem ordering global**: a ordem só é garantida por `order_id` enquanto houver um único worker (ver ADR-002 e [09:12]–[09:13] Diego).

## Referências

- `TRANSCRICAO.md`: [09:04] Bruno, [09:06] Diego, [09:07] Diego, [09:08] Diego, [09:40]–[09:41] Bruno, [09:51]–[09:52] Larissa/Diego/Bruno.
- `src/modules/orders/order.service.ts` — `changeStatus` (transação atual a ser estendida).
- `prisma/schema.prisma` — modelos `Order` e `OrderStatusHistory`; padrão de IDs UUID.
