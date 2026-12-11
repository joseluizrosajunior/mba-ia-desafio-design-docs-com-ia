# ADR-002 — Worker em processo separado, em polling de 2 segundos

## Status

Aceita. Decidida na reunião técnica registrada em `TRANSCRICAO.md` ([09:09] Diego, [09:10]–[09:11] Larissa).

## Contexto

Com o padrão outbox (ADR-001), algum processo precisa ler a tabela `webhook_outbox` e disparar os HTTPs. A reunião precisava definir onde esse processo vive e como ele fica sabendo que há eventos novos.

O requisito de latência vindo dos clientes é claro: qualquer coisa abaixo de 10 segundos já é "tempo real" para eles ([09:02] Marcos). O mecanismo de leitura precisa atender a esse teto com folga, sem depender de recursos que o MySQL não oferece.

## Decisão

- O worker roda como **processo separado**, e não dentro da mesma instância da API: se a API reinicia, o worker não é perdido junto ([09:11] Diego).
- Nova entry-point no projeto, no mesmo espírito de `src/server.ts`: criar `src/worker.ts` e o script `npm run worker` ([09:11] Larissa). (Ambos são arquivos/scripts **a criar**; hoje o repositório só tem `src/server.ts` e os scripts de `package.json` não incluem `worker`.)
- O worker usa o **mesmo banco e a mesma stack** (mesma `DATABASE_URL`), mas com uma **instância própria de `PrismaClient`**, porque `PrismaClient` é por processo ([09:11] Bruno, [09:30] Bruno).
- Leitura por **polling em loop: a cada 2 segundos**, buscando os eventos pendentes mais antigos, processando e marcando como entregues ([09:09] Diego).
- A latência decorrente do polling foi aceita explicitamente: no pior caso, um evento aguarda até 2 segundos antes da primeira tentativa, dentro do teto de 10 segundos ([09:10] Larissa, Marcos).

## Alternativas Consideradas

- **Worker dentro do processo da API**: descartada — um restart da API interromperia o processamento de webhooks ([09:11] Diego).
- **Trigger de banco para notificar o worker**: descartada — o MySQL não tem listener nativo como o `NOTIFY`/`LISTEN` do Postgres; uma trigger só executa SQL e não notifica processo externo; improvisar (escrever em arquivo, bater num endpoint) foi considerado esquisito ([09:09] Diego).
- **Escalar para múltiplos workers em paralelo desde já**: adiada — com um único worker, o processamento em ordem de `created_at` da outbox garante a ordem por pedido; múltiplos workers em paralelo perderiam essa garantia. Particionamento por `order_id` ou lock pessimista foram citados como caminhos futuros, não desta fase ([09:12]–[09:13] Diego).

## Consequências

### Positivas

- **Isolamento de falhas**: API e worker reiniciam e escalam de forma independente; uma pane num não derruba o outro ([09:11] Diego).
- **Simplicidade operacional**: polling de 2 segundos é trivial de implementar, testar e depurar; atende o requisito de latência com folga de 5x ([09:09]–[09:10] Diego, Larissa).
- **Ordering por pedido preservada**: com worker único e leitura por `created_at`, o cliente recebe as transições de um mesmo pedido na ordem certa ([09:12] Diego).

### Negativas

- **Latência mínima de até 2 segundos** por evento, mesmo com o sistema ocioso ([09:10] Larissa).
- **Leituras vazias**: o worker consulta o banco a cada 2 segundos mesmo sem eventos pendentes — custo aceito como desprezível frente à simplicidade ([09:09] Diego).
- **Sem garantia de ordering global**: a garantia vale por `order_id` e enquanto houver um único worker; os clientes nunca pediram ordering global ([09:13] Larissa, [09:14] Marcos).
- **Escala futura exige retrabalho**: particionar por `order_id` ou usar lock pessimista ficou como problema do futuro ([09:13] Diego).

## Referências

- `TRANSCRICAO.md`: [09:02] Marcos, [09:09] Diego, [09:10] Larissa/Marcos, [09:11] Diego/Larissa/Bruno, [09:12]–[09:13] Diego, [09:30] Bruno.
- `src/server.ts` — entry-point existente que serve de modelo para o novo `src/worker.ts` (a criar).
- `src/config/database.ts` — `createPrismaClient()`; o worker cria a sua própria instância.
- `package.json` — scripts atuais (`dev`, `start`, `test`); o script `worker` é a criar.
