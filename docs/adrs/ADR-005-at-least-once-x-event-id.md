# ADR-005 — Garantia at-least-once com `X-Event-Id`

## Status

Aceita. Decidida na reunião técnica registrada em `TRANSCRICAO.md` ([09:24]–[09:26] Diego, Sofia, Marcos).

## Contexto

Com entrega assíncrona e retries (ADR-001, ADR-003), existe uma janela em que o cliente recebe o evento, processa, mas a nossa confirmação se perde (timeout, falha de rede após o processamento). Nesse caso o worker tentaria de novo e o cliente receberia o mesmo evento duas vezes. A reunião precisava definir a semântica de entrega e como o cliente distingue duplicatas.

## Decisão

- Garantia **at-least-once**: o cliente pode receber o mesmo evento mais de uma vez e precisa estar preparado para isso ([09:24] Diego).
- Cada evento carrega um **`event_id` no header `X-Event-Id`**, um UUID gerado quando o evento entra na outbox. É único por evento ([09:25] Diego).
- A **deduplicação é responsabilidade do cliente**, pelo `event_id` do lado dele ([09:25] Diego, Sofia).
- A semântica deve ser **documentada com destaque no portal do desenvolvedor** para os clientes ([09:26] Marcos).

## Alternativas Consideradas

- **Exactly-once**: descartada — exigiria coordenação dos dois lados e ficaria muito mais complexa; at-least-once com `event_id` resolve 99% dos casos ([09:25] Diego).
- **Sem identificador de evento (cliente deduz duplicata pelo conteúdo)**: descartada implicitamente — sem um id estável, o cliente não teria como distinguir com segurança um reenvio de uma segunda transição legítima para o mesmo status.

## Consequências

### Positivas

- **Sem perda de eventos por ambiguidade de confirmação**: na dúvida, reenviamos; nenhum evento some por falha de rede após o processamento no cliente ([09:24] Diego).
- **Padrão de mercado**: é o mesmo modelo do Stripe e do GitHub, então clientes B2B já conhecem o contrato ([09:25] Diego).
- **Implementação simples do nosso lado**: basta gerar o UUID na inserção na outbox e repeti-lo em todos os retries do mesmo evento ([09:25] Diego).

### Negativas

- **Responsabilidade transferida ao cliente**: se o cliente não deduplicar, pode processar o mesmo evento duas vezes (por exemplo, dar baixa ou notificar duas vezes) ([09:25] Sofia).
- **Contrato precisa ser comunicado**: a obrigação de deduplicação só funciona se estiver documentada com destaque no portal do desenvolvedor ([09:26] Marcos).
- **O `event_id` não resolve ordering**: duplicatas e ordem são problemas distintos; a ordem é tratada em ADR-002 ([09:12] Diego).

## Referências

- `TRANSCRICAO.md`: [09:24] Diego, [09:25] Diego/Sofia, [09:26] Marcos.
- `docs/FDD.md` — "Contratos públicos": o header `X-Event-Id` em todas as entregas e o campo `event_id` no payload.
