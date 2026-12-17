# Design Docs com IA — Sistema de Webhooks de Notificação de Pedidos (OMS)

## 1. Sobre o Desafio

Este repositório contém a entrega do desafio **"Da Reunião ao Documento: Design Docs Gerados por IA"**, baseado no repositório original [`devfullcycle/mba-ia-desafio-design-docs-com-ia`](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia). O objetivo foi transformar a transcrição bruta de uma reunião técnica de ~55 minutos ([TRANSCRICAO.md](./TRANSCRICAO.md)) — somada à leitura direta da codebase existente do Order Management System (`src/`, `prisma/`, `tests/`) — em um pacote completo, coerente e acionável de documentação técnica para a construção do **Sistema de Webhooks Outbound de Notificação de Pedidos**.

A entrega é estritamente documental (nenhum arquivo de código da aplicação, schema Prisma, testes ou configuração foi alterado) e exige rastreabilidade rigorosa: cada requisito, decisão arquitetural, alternativa descartada, questão em aberto, contrato e ponto de integração está vinculado a uma fala específica da transcrição ou a um arquivo real do repositório, sem invenção de escopo.

---

## 2. Ferramentas de IA Utilizadas

- **Google Antigravity (modelo Gemini 4 Neon — agente de engenharia com acesso ao workspace):** Utilizado como ferramenta principal de leitura da codebase (`src/`, `prisma/schema.prisma`, `package.json`, `tests/`), extração estruturada da transcrição (`TRANSCRICAO.md`), redação iterativa dos documentos em Markdown (ADRs, RFC, FDD, PRD e Tracker) e execução de scripts automatizados de auditoria de consistência (validação de timestamps, caminhos reais de arquivos e checklist de critérios de aceite).
- **Revisão humana dirigida (papel de maestro):** Definição da fronteira entre documentos (evitando duplicação entre RFC, ADRs, FDD e PRD), desenho dos prompts dirigidos para separar o que entra do que foi descartado/adiado, validação crítica de detalhes técnicos (como prefixo `/api/v1`, comportamento da assinatura HMAC durante o grace period de 24h e `WEBHOOK_*`) e auditoria final contra os critérios do desafio.

---

## 3. Workflow Adotado

O trabalho foi organizado em **6 etapas sequenciais** com **4 ciclos principais de revisão e refinamento**, seguindo o princípio de construir primeiro o esqueleto das decisões para só depois consolidar arquitetura, especificação de código, produto e rastreabilidade:

1. **Exploração conjunta de código + transcrição:** Leitura integral de `TRANSCRICAO.md`, `prisma/schema.prisma`, `src/modules/orders/*`, `src/shared/*`, `src/middlewares/*`, `src/app.ts`, `src/routes/index.ts`, `src/server.ts`, `src/config/*` e `tests/orders.test.ts` antes de redigir qualquer documento, gerando um inventário de decisões fechadas, itens descartados, questões em aberto e ganchos reais no código.
2. **ADRs primeiro (`docs/adrs/ADR-001` a `ADR-007`):** Formalização isolada das 6 decisões centrais da reunião (Outbox no MySQL, Worker separado em polling 2s, Retry com backoff e DLQ, HMAC-SHA256 com rotação 24h, At-least-once com `X-Event-Id`, Reuso de padrões existentes) + 1 ADR dedicado à materialização do payload em snapshot enxuto e filtragem na inserção.
3. **RFC (`docs/RFC.md`):** Consolidação concisa (nível arquitetural) com foco na abordagem proposta, nas 6 alternativas descartadas com seus trade-offs, nas 5 questões deixadas em aberto e nos links para todos os ADRs, mantendo deliberadamente o detalhe de implementação fora do RFC.
4. **FDD (`docs/FDD.md`):** Especificação profunda voltada ao time de engenharia, detalhando schema Prisma, 4 fluxos com diagramas Mermaid, 7 endpoints REST + contrato outbound, matriz de erros `WEBHOOK_*`, resiliência, observabilidade (métricas, logs e tracing) e integração explícita com 10 grupos de arquivos reais da codebase.
5. **PRD (`docs/PRD.md`):** Consolidação em nível de produto e negócio (dor dos 3 clientes B2B, metas quantitativas, 11 requisitos funcionais, 8 itens explicitamente fora de escopo, riscos com probabilidade/impacto/mitigação e estratégia de testes).
6. **Tracker (`docs/TRACKER.md`) e Auditoria Automatizada:** Mapeamento cruzado de 101 itens (82 de `TRANSCRICAO` e 19 de `CODIGO`, cobrindo PRD, RFC, FDD e todos os 7 ADRs) para seus timestamps `[hh:mm] Nome` ou caminhos de arquivos reais, seguido de validação automática de integridade contra `TRANSCRICAO.md` e o sistema de arquivos.

---

## 4. Prompts Customizados

Abaixo estão exemplos dos prompts dirigidos elaborados durante a produção para evitar respostas genéricas e alucinações:

### Prompt 1 — Extração Estruturada e Filtragem de Escopo (Transcrição + Codebase)

```text
Leia integralmente TRANSCRICAO.md e os arquivos de infraestrutura e pedidos do repositório
(prisma/schema.prisma, src/app.ts, src/routes/index.ts, src/modules/orders/order.service.ts,
src/shared/errors/*, src/middlewares/* e src/shared/logger/index.ts).

Antes de gerar qualquer documento, construa um inventário estruturado separando:
1. Decisões arquiteturais FECHADAS (com timestamp e falante exatos no formato [hh:mm] Nome).
2. Alternativas discutidas e DESCARTADAS (com o trade-off mencionado na reunião).
3. Itens explicitamente FORA DE ESCOPO ou ADIADOS para fases futuras (ex.: e-mail, dashboard,
   inbound, rate limiting, arquivamento 30 dias, escala multi-worker).
4. Questões deixadas EM ABERTO.
5. Ganchos reais no código-fonte (caminho exato do arquivo, classe/método e como será reutilizado).

Regra estrita: NÃO invente requisitos, métricas numéricas ou decisões que não tenham origem
identificável na transcrição ou no código.
```

### Prompt 2 — Especificação do FDD com Contratos Reais e Integração na Codebase

```text
Com base nos ADRs já aprovados (ADR-001 a ADR-007), no RFC-001 e no código-fonte do OMS,
redija docs/FDD.md em nível pronto para um engenheiro iniciar a implementação.

Restrições obrigatórias:
- Respeite o prefixo real /api/v1 definido em src/app.ts e o envelope de paginação/erro de
  src/shared/http/response.ts e src/middlewares/error.middleware.ts.
- Documente todos os endpoints discutidos (CRUD, rotate-secret, deliveries com limite de 100,
  replay de DLQ restrito a ADMIN) com exemplos completos de request, response, headers e status codes,
  além do contrato HTTP outbound (X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id).
- Monte a matriz de erros exclusivamente com prefixo WEBHOOK_ estendendo AppError.
- Na seção "Integração com o sistema existente", cite caminhos reais do repositório e descreva
  exatamente onde publishWebhookEvent(tx, order, fromStatus, toStatus) entra em OrderService.changeStatus.
- Inclua observabilidade cobrindo métricas, logs Pino (com redação de secrets) e tracing/correlação.
- NÃO inclua itens fora de escopo como requisitos (e-mail, dashboard visual, rate limiting, items no payload).
```

### Prompt 3 — Auditoria de Rastreabilidade e Anti-Alucinação (Tracker)

```text
Varra docs/PRD.md, docs/RFC.md, docs/FDD.md e docs/adrs/ADR-*.md e construa docs/TRACKER.md
no formato de tabela:
| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |

Regras de verificação:
- Todo item com Fonte = TRANSCRICAO deve apontar para um timestamp [hh:mm] Nome que exista
  literalmente em TRANSCRICAO.md e cujo conteúdo corresponda à fala daquele timestamp.
- Todo item com Fonte = CODIGO deve apontar para um caminho de arquivo real existente no repo.
- Se algum item presente nos documentos não possuir origem verificável na transcrição nem no código,
  sinalize imediatamente para remoção ou ajuste antes de finalizar o tracker.
```

---

## 5. Iterações e Ajustes

O pacote final foi construído ao longo de **4 iterações principais** (inventário e ADRs → RFC e fronteira de documentos → FDD e PRD → Tracker e auditoria automatizada). Os principais ajustes críticos feitos durante o processo foram:

1. **Alinhamento de rotas ao prefixo real `/api/v1` e ao papel do JWT:** Na transcrição, os participantes se referem coloquialmente a `GET /orders`, `GET /webhooks/:id/deliveries` e `POST /admin/webhooks/dead-letter/:id/replay`, e inicialmente Marcos chegou a sugerir extrair `customer_id` do JWT (`[09:31] Marcos`). Ao cruzar com `src/app.ts`, `src/middlewares/auth.middleware.ts` e a correção feita por Bruno e Larissa em `[09:32]`, ajustamos todos os contratos no FDD e PRD para usar o prefixo real `/api/v1/...`, deixar explícito que o JWT identifica usuários internos (`ADMIN`/`OPERATOR`) e exigir `customerId` via body/query.
2. **Separação rigorosa de fronteiras entre RFC, ADRs e FDD (eliminação de sobreposição):** Na primeira estruturação dos ADRs, detalhes de snapshot de payload e filtragem de status estavam misturados ao `ADR-001` (Outbox no MySQL), e havia risco de o RFC repetir o schema Prisma e exemplos de JSON do FDD. Refatoramos a divisão extraindo o `ADR-007` dedicado a payload enxuto/snapshot/filtragem, mantendo o `docs/RFC.md` conciso em nível arquitetural (~3 páginas) e concentrando modelos Prisma, payloads e matriz `WEBHOOK_*` no `docs/FDD.md`.
3. **Detalhamento técnico da assinatura HMAC durante a janela de rotação de 24h:** A transcrição definiu o requisito de manter a secret antiga válida em paralelo por 24 horas após rotação (`[09:21] Sofia`), sem especificar a sintaxe do header `X-Signature` nesse período. No FDD e no ADR-004, especificamos o padrão de múltiplas assinaturas separadas por vírgula (`sha256=<atual>,sha256=<anterior>`) durante o grace period e explicitamos a dependência da validação dessa convenção nos 2 dias úteis de revisão de segurança da Sofia (`[09:46] Sofia`), mantendo transparência sem inventar decisões fechadas.
4. **Auditoria automatizada de timestamps, caminhos reais e redação de logs:** Na iteração final, um script de verificação cruzou cada `[hh:mm] Nome` do `docs/TRACKER.md` com `TRANSCRICAO.md`, validou que 100% dos caminhos de código citados existem no repositório e confirmou que `src/`, `prisma/`, `tests/` e `TRANSCRICAO.md` permaneceram intactos via `git status`. Também reforçamos em `FDD.md` a extensão de `redactPaths` em `src/shared/logger/index.ts` para mascarar secrets de webhook, conectando diretamente o incidente citado em `[09:22] Diego` ao mecanismo de redação já existente no código.

---

## 6. Como Navegar a Entrega

Ordem sugerida de leitura para revisores técnicos, PM e engenharia:

1. **[docs/PRD.md](./docs/PRD.md)** — Visão de produto e negócio: problema dos 3 clientes B2B, métricas quantitativas, escopo, exclusões explícitas, 11 requisitos funcionais, riscos e estratégia de testes.
2. **[docs/RFC.md](./docs/RFC.md)** — Proposta arquitetural concisa: abordagem geral, alternativas descartadas com trade-offs, questões em aberto e links para os ADRs.
3. **[docs/adrs/README.md](./docs/adrs/README.md)** — Índice dos 7 Architecture Decision Records:
   - [ADR-001: Outbox no MySQL](./docs/adrs/ADR-001-outbox-no-mysql.md)
   - [ADR-002: Worker Separado em Polling](./docs/adrs/ADR-002-worker-separado-em-polling.md)
   - [ADR-003: Retry com Backoff Exponencial e DLQ](./docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)
   - [ADR-004: Autenticação HMAC-SHA256 e Rotação de Secret](./docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md)
   - [ADR-005: Garantia At-Least-Once e Idempotência](./docs/adrs/ADR-005-garantia-at-least-once-e-idempotencia.md)
   - [ADR-006: Reuso de Padrões Existentes do Projeto](./docs/adrs/ADR-006-reuso-de-padroes-existentes-do-projeto.md)
   - [ADR-007: Payload Enxuto em Snapshot e Filtragem na Inserção](./docs/adrs/ADR-007-payload-enxuto-em-snapshot-e-filtragem-na-insercao.md)
4. **[docs/FDD.md](./docs/FDD.md)** — Especificação acionável para implementação: schema Prisma, fluxos detalhados, 7 endpoints REST + contrato outbound, matriz `WEBHOOK_*`, resiliência, observabilidade e integração com arquivos reais da codebase.
5. **[docs/TRACKER.md](./docs/TRACKER.md)** — Matriz de rastreabilidade cruzando cada item dos documentos à sua origem exata em [TRANSCRICAO.md](./TRANSCRICAO.md) ou no código-fonte.
