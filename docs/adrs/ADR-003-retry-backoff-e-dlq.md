# ADR-003 — Retry com backoff exponencial e Dead Letter Queue (DLQ)

## Status

Aceita. Decidida na reunião técnica registrada em `TRANSCRICAO.md` ([09:15]–[09:18] Diego, Larissa).

## Contexto

O cliente pode estar fora do ar quando o worker tenta entregar um evento. A reunião precisava definir o que acontece nesse caso: quantas vezes tentar de novo, com que intervalos, e quando desistir — sem deixar o evento pendurado para sempre e sem matar a entrega cedo demais.

O precedente citado na reunião: já houve cliente com indisponibilidade de duas horas em manutenção planejada ([09:16] Diego).

## Decisão

- **Backoff exponencial** entre as tentativas ([09:15] Diego).
- **5 tentativas** no total ([09:15] Diego, [09:16] Larissa).
- Progressão dos intervalos: **1 minuto, 5 minutos, 30 minutos, 2 horas, 12 horas** — quase 15 horas entre a primeira falha e a última tentativa ([09:17] Diego, Marcos).
- Após a 5ª tentativa sem sucesso, a falha é considerada **permanente** e o evento vai para uma **Dead Letter Queue em tabela separada**, `webhook_dead_letter`, com payload, motivo da falha e timestamp — o que deixa a leitura da outbox principal limpa e serve como evidência para debug e reprocessamento ([09:18] Diego).
- Reprocessamento **manual, via endpoint admin**: `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego, [09:35] Diego). O replay exige role `ADMIN` e deve registrar quem o executou, para auditoria ([09:35]–[09:36] Sofia, Larissa).

## Alternativas Consideradas

- **Retry indefinido com backoff**: descartada — um evento ficaria pendurado para sempre se o cliente sumisse ([09:15] Diego).
- **Apenas 3 tentativas**: descartada — 3 tentativas em cerca de 30 minutos matariam a entrega durante uma indisponibilidade de 2 horas, como a de manutenção planejada já observada ([09:16] Diego).
- **Marcar como `failed` na própria tabela outbox, em vez de tabela separada de DLQ**: descartada em favor da tabela separada, que mantém a outbox principal limpa e concentra a evidência de falhas ([09:17]–[09:18] Larissa, Diego).

## Consequências

### Positivas

- **Cobertura de janelas reais de indisponibilidade**: 5 tentativas ao longo de ~15 horas cobrem manutenções planejadas de 2 horas com folga ([09:16]–[09:17] Diego).
- **Falha permanente é explícita, não silenciosa**: eventos que esgotaram as tentativas ficam visíveis na DLQ, com motivo e payload, em vez de desaparecerem ([09:18] Diego).
- **Reprocessamento controlado**: o replay manual por admin evita reenvios automáticos descontrolados e deixa trilha de auditoria de quem reprocessou ([09:36] Sofia).

### Negativas

- **Latência de entrega em cenários de falha**: um cliente fora do ar por muitas horas só recebe o evento até ~15 horas depois da mudança de status — aceito na reunião ("se um cliente meu cair por 15 horas, ele já tá com problema sério dele", [09:17] Marcos).
- **Intervenção manual necessária**: eventos na DLQ não se recuperam sozinhos; alguém precisa perceber e executar o replay ([09:18] Diego).
- **Sem notificação automática de falha**: avisar o cliente por e-mail quando o webhook dele falha repetidamente ficou fora de escopo desta fase ([09:37] Larissa, Marcos) — ver PRD, "Fora de escopo".

## Referências

- `TRANSCRICAO.md`: [09:15] Diego, [09:16] Diego, [09:17] Diego/Marcos, [09:18] Diego, [09:35] Diego, [09:36] Sofia/Larissa, [09:37] Larissa/Marcos.
- `src/middlewares/auth.middleware.ts` — `requireRole`, a ser usado no endpoint de replay (role `ADMIN`).
- `prisma/schema.prisma` — padrão de modelos e índices a seguir nas novas tabelas `webhook_outbox` e `webhook_dead_letter` (a criar).
