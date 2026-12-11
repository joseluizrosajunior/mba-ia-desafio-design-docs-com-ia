# Da Reunião ao Documento: Design Docs Gerados por IA — Processo de Produção

## Sobre o desafio

A tarefa era transformar a transcrição de uma reunião técnica de ~55 minutos (`TRANSCRICAO.md`) — 5 participantes discutindo um Sistema de Webhooks de Notificação de Pedidos para um OMS em produção — em um pacote completo de design docs, usando IA como ferramenta principal de produção. A entrega é puramente documental: nada em `src/`, `prisma/`, `tests/` ou configurações foi alterado. O código serviu apenas como contexto e referência para ancorar as decisões.

O pacote produzido é: PRD, RFC, FDD, 6 ADRs, Tracker de rastreabilidade e este README. A regra dura do trabalho foi: **toda informação precisa ser rastreável à transcrição ou ao código** — o que não tinha origem identificável foi removido ou marcado explicitamente como proposta de desenho (é o caso, por exemplo, do caminho do endpoint de rotação de secret e da ferramenta de métricas, que a reunião não definiu).

Repositório base do desafio: https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia

## Ferramentas de IA utilizadas

- **Muse (Spark), como subagente de implementação** — ferramenta principal de produção: leu a transcrição integralmente, mapeou o código-base, gerou os documentos e fez a auto-revisão final contra os critérios de aceite. O trabalho foi feito localmente, sem fork e sem push.
- **Leitura direta dos arquivos do repositório** — em vez de pedir à IA um resumo genérico do código, cada padrão citado nos documentos foi verificado no arquivo real (ex.: `src/modules/orders/order.service.ts`, `src/shared/errors/http-errors.ts`, `prisma/schema.prisma`, `package.json`).

Nenhuma outra ferramenta de IA (ChatGPT, Cursor, Copilot, Gemini) foi usada nesta produção. A escolha foi deliberada: um único modelo com acesso direto aos arquivos, para que cada afirmação sobre o código pudesse ser conferida no arquivo correspondente.

## Workflow adotado

A ordem seguiu a sugerida no enunciado, com o Tracker sendo alimentado ao longo do caminho e fechado no fim:

1. **Contextualização** — leitura integral da `TRANSCRICAO.md` (09:00–09:53) e exploração do código: estrutura de módulos (`src/modules/`), `OrderService.changeStatus`, máquina de estados (`order.status.ts`), erros (`src/shared/errors/`), middlewares, logger Pino, `prisma/schema.prisma` e `tests/orders.test.ts`.
2. **Extração dirigida** — antes de escrever qualquer documento, extração das decisões fechadas, dos requisitos, das alternativas descartadas e dos itens fora de escopo/adíados, cada um com timestamp e falante (ver o prompt 1 abaixo). Essa lista virou o esqueleto de tudo.
3. **ADRs primeiro** — as 6 decisões principais viraram ADRs, porque elas são o esqueleto do "como implementar".
4. **RFC** — consolidação da proposta técnica em cima das decisões, concisa (2 a 4 páginas), com alternativas e questões em aberto.
5. **FDD** — especificação de implementação: fluxos, contratos, matriz de erros, resiliência, observabilidade e a seção de integração com o sistema existente (com caminhos de arquivo reais).
6. **PRD** — por último entre os grandes documentos, como consolidação em altura de produto.
7. **Tracker** — varredura final dos documentos prontos, linha por linha, conferindo timestamp e falante de cada item de transcrição e a existência de cada caminho de código.
8. **README do processo** — documentado por último, com o processo já completo.
9. **Auto-revisão** — checklist item por item dos critérios de aceite (ver "Iterações e ajustes").

## Prompts customizados

### Prompt 1 — Extração dirigida da transcrição

Usado antes de qualquer documento, para separar o que foi decidido do que foi descartado:

```text
Leia TRANSCRICAO.md integralmente. Extraia, sem resumir demais:
1. cada decisão FECHADA, com o timestamp [hh:mm] e o nome de quem a
   enunciou;
2. cada requisito funcional explícito, com timestamp e falante;
3. cada alternativa DISCUTIDA E DESCARTADA, com o motivo do descarte;
4. cada item DESCARTADO ou ADIADO para fases futuras (fora de escopo);
5. cada questão DEIXADA EM ABERTO.
Regras: não invente nada que não esteja na transcrição; se um detalhe
(número, prazo, nome) não foi dito, marque como "não informado" em vez
de preencher. Devolva em listas separadas por categoria, com citações.
```

### Prompt 2 — Verificação do Tracker contra transcrição e código

Usado na revisão final, para caçar alucinações:

```text
Para cada linha do docs/TRACKER.md, verifique:
1. se o timestamp [hh:mm] existe em TRANSCRICAO.md E o falante é o mesmo
   daquela linha da transcrição;
2. se a linha tem Fonte=CODIGO, se o caminho do arquivo existe no
   repositório e se o conteúdo citado (classe, função, padrão) está
   de fato naquele arquivo.
Liste todas as divergências com o valor errado e o valor correto.
Não corrija nada sem mostrar a divergência primeiro.
```

## Iterações e ajustes

Foram **3 ciclos principais** de geração → revisão crítica → correção, além de ajustes pontuais durante a escrita:

1. **E-mail de aviso tratado como requisito (corrigido).** Na primeira versão do PRD, a notificação por e-mail quando o webhook falha 3 vezes seguidas apareceu entre os requisitos funcionais. Na revisão contra a transcrição, ficou claro que a Larissa descartou isso explicitamente para esta fase ([09:37] Larissa: "Email tá fora de escopo dessa fase"). O item foi removido dos requisitos e movido para "Fora de escopo" no PRD e no FDD, com linha correspondente no Tracker (PRD-FORA-01).
2. **`src/worker.ts` e `npm run worker` descritos como existentes (corrigido).** A primeira versão do FDD citava `src/worker.ts` e o script `worker` como se já existissem no repositório. A verificação no código mostrou que só existe `src/server.ts` e que o `package.json` não tem script `worker`. Todos os arquivos novos passaram a ser marcados explicitamente como "a criar" no FDD e nos ADRs, e o Tracker só tem linhas `CODIGO` para arquivos que existem de fato.
3. **RFC duplicando o detalhamento do FDD (corrigido).** A primeira versão do RFC trazia payloads e endpoints com o mesmo nível de detalhe do FDD. O documento foi enxugado para a altura de proposta (visão geral, alternativas, questões em aberto), e o detalhamento de contratos ficou só no FDD, conforme a fronteira definida no enunciado.
4. **Ferramenta de observabilidade inventada (corrigido).** O primeiro rascunho da seção de observabilidade do FDD nomeava ferramentas de métricas e tracing. A checagem do `package.json` mostrou que o repositório só tem `pino` para observabilidade. A seção foi reescrita: especifica *o que medir* (métricas derivadas dos campos do histórico de entregas) e a correlação via `X-Event-Id` e `X-Request-Id`, sem inventar um fornecedor, e deixa explícito que a escolha da ferramenta fica para a implementação.
5. **Timestamps do Tracker conferidos um a um (ajuste).** Na revisão, algumas linhas tinham o falante errado (ex.: o `customer_id` passado no body/path, e não no JWT, é decisão da Larissa em [09:32], não do Marcos em [09:31]). Todas as 69 linhas com Fonte `TRANSCRICAO` foram rechecadas contra a transcrição antes de fechar.

## Como navegar a entrega

Ordem sugerida de leitura:

1. **`docs/PRD.md`** — por que a feature existe, para quem, o que entra e o que não entra.
2. **`docs/RFC.md`** — a proposta técnica em 2 a 4 páginas: o que propomos, as alternativas descartadas e o que ficou em aberto.
3. **`docs/adrs/ADR-001-...` a `ADR-006-...`** — uma decisão por arquivo: outbox no MySQL, worker em polling, retry + DLQ, HMAC-SHA256, at-least-once e reuso dos padrões do projeto.
4. **`docs/FDD.md`** — como implementar: fluxos, contratos HTTP, matriz de erros, resiliência, observabilidade e integração com o código existente.
5. **`docs/TRACKER.md`** — a prova de origem de cada item: 83 linhas ligando documentos à transcrição (`[hh:mm] Nome`) ou ao código (caminho real do arquivo).
6. **`TRANSCRICAO.md`** — a fonte primária de tudo (não alterada).

### Arquivos entregues

```text
README.md                              (este arquivo — processo de produção)
TRANSCRICAO.md                         (não alterada)
docs/
├── PRD.md
├── RFC.md
├── FDD.md
├── TRACKER.md
└── adrs/
    ├── ADR-001-outbox-no-mysql.md
    ├── ADR-002-worker-processo-separado-polling.md
    ├── ADR-003-retry-backoff-e-dlq.md
    ├── ADR-004-hmac-sha256-secret-por-endpoint.md
    ├── ADR-005-at-least-once-x-event-id.md
    └── ADR-006-reuso-dos-padroes-existentes.md
```

Nada em `src/`, `prisma/`, `tests/` ou nas configurações foi modificado. Nenhum fork foi criado e nada foi enviado à plataforma Full Cycle — o trabalho está preparado localmente para revisão.
