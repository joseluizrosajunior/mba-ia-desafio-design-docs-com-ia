# ADR-004 — Autenticação HMAC-SHA256 com secret por endpoint

## Status

Aceita. Decidida na reunião técnica registrada em `TRANSCRICAO.md` ([09:20]–[09:22] Sofia, Diego, Bruno).

## Contexto

Os webhooks expõem eventos com dados de pedidos para endpoints fora da nossa infraestrutura. O cliente precisa conseguir validar que a requisição veio realmente da gente e que ninguém adulterou o payload no meio do caminho ([09:19] Sofia).

A reunião também registrou um precedente: já houve cliente que vazou uma secret em log de aplicação dele ([09:22] Diego). O desenho precisava limitar o blast radius de um vazamento.

## Decisão

- Assinar o payload com **HMAC-SHA256** sobre o corpo do request, enviando a assinatura no header `X-Signature` ([09:20] Sofia).
- **Uma secret única por endpoint de webhook** (por cadastro), e não uma secret global da plataforma: se vazar uma, não vazam todas ([09:21] Sofia).
- A tabela de configuração do webhook armazena `url` + `secret` + `customer_id` + estado ativo ([09:21] Bruno, Sofia).
- **Rotação de secret via API**, com **grace period de 24 horas**: quando o cliente pede uma nova secret, a antiga continua válida por 24 horas em paralelo, para ele ter tempo de migrar os sistemas dele; depois disso, a antiga morre ([09:21] Sofia).
- **TLS obrigatório**: a URL do webhook tem que ser `https`; `http` é recusado com erro de validação no schema Zod ([09:23] Sofia).
- **Limite de tamanho de payload de 64 KB**: se o evento ultrapassar, a entrega falha com erro (não há truncamento) ([09:23]–[09:24] Sofia, Diego).

## Alternativas Consideradas

- **Secret global única para toda a plataforma**: descartada — o vazamento de uma secret comprometeria todos os clientes ([09:21] Sofia).
- **Outro algoritmo de HMAC**: descartada implicitamente — HMAC-SHA256 é o padrão de mercado e todo cliente sério tem biblioteca para ele ([09:20] Sofia).
- **Truncar payloads acima do limite**: descartada — se um evento chegou a esse tamanho, há algo errado; a decisão foi falhar com erro em vez de truncar ([09:23] Sofia, [09:24] Diego).
- **Aceitar URL `http`**: descartada — TLS é obrigatório e a validação barra o cadastro ([09:23] Sofia).

## Consequências

### Positivas

- **Autenticidade e integridade verificáveis pelo cliente**: qualquer um com a secret valida origem e integridade do payload com bibliotecas padrão ([09:20] Sofia).
- **Blast radius contido**: cada endpoint tem sua secret; um vazamento afeta só aquele cadastro ([09:21] Sofia).
- **Rotação sem downtime**: o grace period de 24 horas permite migrar os sistemas do cliente sem janela de falha ([09:21] Sofia).
- **Transporte íntegro por construção**: sem `https`, o cadastro nem é aceito ([09:23] Sofia).

### Negativas

- **Gestão de secrets no nosso lado**: precisamos armazenar as secrets, devolvê-las apenas na criação e suportar duas secrets ativas por endpoint durante a rotação — complexidade que uma secret global não teria.
- **Responsabilidade compartilhada**: a segurança depende também de o cliente guardar a secret; o precedente de vazamento em log do cliente mostra que o risco existe do lado dele ([09:22] Diego).
- **Revisão de segurança obrigatória**: a implementação de HMAC e geração de secret deve passar por revisão da Sofia (mínimo de dois dias úteis) antes do deploy ([09:46] Sofia).

## Referências

- `TRANSCRICAO.md`: [09:19]–[09:22] Sofia/Diego/Bruno, [09:23] Sofia, [09:24] Diego, [09:46] Sofia.
- `src/modules/orders/order.schemas.ts` — padrão de schemas Zod a seguir na validação da URL (`https`) e dos campos do cadastro.
- `src/shared/logger/index.ts` — o logger Pino já redige `*.password`, `*.token` e `*.passwordHash`; as secrets de webhook **não devem** aparecer em logs (ver FDD, "Observabilidade").
