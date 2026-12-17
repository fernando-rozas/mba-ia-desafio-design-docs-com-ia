# RFC-001: Sistema de Webhooks Outbound de Notificação de Pedidos

## 1. Metadados

| Campo | Valor |
| --- | --- |
| **ID** | RFC-001 |
| **Título** | Sistema de Webhooks Outbound de Notificação de Pedidos |
| **Autor** | Larissa (Tech Lead) |
| **Status** | Em Revisão (Alinhado em reunião técnica; pendente revisão final de engenharia e segurança pré-codificação) |
| **Data** | 2026-12-17 |
| **Revisores** | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno — Pedidos), Diego (Engenheiro Sênior — Plataforma), Sofia (Engenheira de Segurança) |
| **Documentos Relacionados** | [PRD](./PRD.md) · [FDD](./FDD.md) · [ADRs](./adrs/README.md) · [Tracker](./TRACKER.md) |

---

## 2. Resumo Executivo (TL;DR)

Esta RFC propõe adicionar ao Order Management System (OMS) um **sistema de webhooks outbound** para notificar clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) em menos de 10 segundos sempre que o status de um pedido mudar.

A arquitetura escolhida combina **Transactional Outbox no MySQL existente** (eliminando *dual write* sem subir infraestrutura nova como Redis), um **worker em processo Node.js separado fazendo polling a cada 2 segundos**, **retry com backoff exponencial em 5 tentativas (~15h de janela) com Dead Letter Queue em tabela dedicada** e **autenticação HMAC-SHA256 com secret única por endpoint e rotação com grace period de 24 horas**. A semântica de entrega é **at-least-once** com deduplicação no cliente via `X-Event-Id`, reutilizando integralmente os padrões atuais do repositório (módulo em `src/modules/webhooks/`, `AppError` com prefixo `WEBHOOK_`, Zod, Pino e middlewares de autenticação/RBAC). O esforço estimado é de **3 sprints**, incluindo 2 dias úteis de revisão de segurança pré-deploy.

---

## 3. Contexto e Problema

O OMS atual (`order-management-api`) gerencia usuários, clientes, produtos e pedidos com máquina de estados controlada (`src/modules/orders/order.status.ts`), controle transacional de estoque e histórico de status (`src/modules/orders/order.service.ts`), mas **não possui nenhum mecanismo de eventos, filas ou notificações externas**.

Três clientes B2B — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — solicitaram formalmente notificações em tempo real (definido como latência inferior a **10 segundos**) quando o status de seus pedidos mudar. Hoje, eles dependem de polling recorrente em `GET /api/v1/orders`, o que torna a integração lenta e custosa. A Atlas Comercial sinalizou risco de migração para concorrente caso a capacidade não seja entregue até o fim do trimestre (fim de novembro).

O desafio arquitetural consiste em introduzir entrega assíncrona confiável, segura e auditável sem:
1. Acoplar chamadas HTTP externas ao caminho crítico transacional de mudança de status de pedidos;
2. Sobrecarregar um time pequeno com nova infraestrutura de mensageria;
3. Quebrar as convenções existentes da codebase.

---

## 4. Proposta Técnica (Visão Geral)

A solução é estritamente **outbound** (do OMS para endpoints HTTPS cadastrados pelos clientes) e divide-se em quatro pilares arquiteturais — os detalhes de schema, contratos HTTP, payloads e fluxos de código ficam especificados no [FDD](./FDD.md).

```mermaid
flowchart LR
  API["API OMS (src/server.ts)<br/>OrderService.changeStatus"] -->|Mesma transação SQL| DB[("MySQL<br/>orders + order_status_history<br/>+ webhook_outbox")]
  Worker["Webhook Worker (src/worker.ts)<br/>Polling 2s · Single-worker"] -->|Lê pendentes em batch| DB
  Worker -->|HTTP POST HTTPS · 10s timeout<br/>HMAC-SHA256 + X-Event-Id| Client["Endpoint do Cliente B2B"]
  Worker -->|Após 5 falhas: 1m/5m/30m/2h/12h| DLQ[("MySQL<br/>webhook_dead_letter")]
  Admin["Admin (role ADMIN)"] -->|Replay manual auditado| API
  API -->|Recoloca pendente| DB
```

### 4.1 Publicação Transacional (Outbox no MySQL)
Durante a transação Prisma de `OrderService.changeStatus`, uma função desacoplada (`publishWebhookEvent(tx, order, fromStatus, toStatus)`) consulta os webhooks ativos do cliente inscritos no novo status e persiste um **snapshot enxuto do payload** (sem lista de `items`, teto rígido de 64 KB) na tabela `webhook_outbox` com chave UUID. Se nenhum webhook assinar aquele status, nenhuma linha é gravada; se a gravação falhar, a transação sofre rollback integral ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md), [ADR-007](./adrs/ADR-007-payload-enxuto-em-snapshot-e-filtragem-na-insercao.md)).

### 4.2 Despacho Desacoplado (Worker Separado)
Um processo Node.js independente (`src/worker.ts`, iniciado via `npm run worker`), com sua própria instância de `PrismaClient`, executa polling a cada **2 segundos** buscando lotes pequenos ordenados por `created_at`. Em topologia inicial **single-worker**, isso garante latência bem abaixo dos 10 segundos exigidos e ordenação implícita por `order_id` ([ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)).

### 4.3 Confiabilidade, Retry, DLQ e Semântica de Entrega
Cada tentativa HTTP respeita **timeout de 10 segundos**. Em caso de erro ou timeout, aplica-se **backoff exponencial em 5 tentativas** (`1m → 5m → 30m → 2h → 12h`, janela total de ~15h). Esgotadas as tentativas, o evento é persistido em tabela separada `webhook_dead_letter` (DLQ) para diagnóstico e **replay manual via endpoint restrito a `ADMIN`** com log de auditoria ([ADR-003](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)). A entrega segue garantia **at-least-once**, com `X-Event-Id` (UUID) para deduplicação no lado do cliente ([ADR-005](./adrs/ADR-005-garantia-at-least-once-e-idempotencia.md)).

### 4.4 Segurança e Reuso de Padrões
Todos os endpoints cadastrados exigem **HTTPS** (validado via Zod). Os disparos são assinados com **HMAC-SHA256** (`X-Signature`) usando uma **secret exclusiva por endpoint**, com suporte a **rotação via API mantendo a secret antiga válida por 24 horas** em paralelo, além dos headers `X-Timestamp` e `X-Webhook-Id` ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md)). Todo o módulo nasce em `src/modules/webhooks/`, reaproveitando `AppError` (códigos `WEBHOOK_*`), `errorMiddleware`, `authenticate`, `requireRole`, `validate` e Pino ([ADR-006](./adrs/ADR-006-reuso-de-padroes-existentes-do-projeto.md)).

### 4.5 Gestão via API (Sem Painel Visual nesta Fase)
Os clientes (via usuários autenticados no OMS com JWT) gerenciam seus webhooks por endpoints REST de CRUD (`POST`, `GET`, `PATCH`, `DELETE`), rotação de secret e consulta ao histórico das últimas 100 entregas (`GET /api/v1/webhooks/:id/deliveries`). Não há dashboard visual nesta fase — apenas API e documentação no portal de desenvolvedor.

---

## 5. Alternativas Consideradas

| Alternativa | Descrição | Trade-off e Motivo do Descarte |
| --- | --- | --- |
| **1. Disparo HTTP síncrono em `OrderService.changeStatus`** | Chamar o endpoint HTTP do cliente diretamente durante a transação de mudança de status do pedido. | Acoplaria latência e disponibilidade de sistemas externos à transação já pesada de pedidos/estoque; cliente lento travaria o OMS e cliente offline forçaria rollback indevido ou perda silenciosa da notificação (`[09:04] Bruno`, `[09:06] Diego`). |
| **2. Fila externa com Redis Streams / Redis Cluster** | Introduzir Redis como broker dedicado para desacoplar publicação e consumo de eventos. | Exigiria subir e operar nova infraestrutura em um time pequeno (*overengineering* para o estágio atual) sem resolver nativamente o problema de escrita dual com o MySQL (`[09:07] Larissa`, `[09:07] Diego`). |
| **3. Triggers de banco de dados no MySQL** | Acionar notificações de forma reativa via triggers SQL na `webhook_outbox`. | MySQL não oferece `LISTEN/NOTIFY` nativo; triggers só rodam SQL interno e improvisar notificação externa (arquivo/HTTP) seria frágil, enquanto polling de 2s atende facilmente ao SLA de < 10s (`[09:09] Bruno`, `[09:09] Diego`). |
| **4. Garantia `exactly-once` de entrega** | Coordenar protocolo entre OMS e consumidores para evitar qualquer entrega duplicada. | Complexidade operacional e de coordenação desproporcional entre sistemas heterogêneos; `at-least-once` com `X-Event-Id` é padrão de mercado (Stripe, GitHub) (`[09:25] Diego`). |
| **5. Retry indefinido ou limite de apenas 3 tentativas** | Retentar para sempre até sucesso, ou encerrar em 3 tentativas (~30 min). | Retry indefinido acumula eventos "zumbis" de clientes inativos; 3 tentativas não cobrem janelas reais de manutenção de ~2h já enfrentadas por clientes (`[09:15] Diego`, `[09:16] Bruno`, `[09:16] Diego`). |
| **6. Manter falhas na própria outbox (`failed`) em vez de tabela DLQ** | Evitar tabela separada marcando falhas definitivas na `webhook_outbox`. | Mistura eventos ativos e mortos, polui a leitura da outbox e piora o isolamento de evidências para debug e replay (`[09:17] Larissa`, `[09:18] Diego`). |

---

## 6. Questões em Aberto

Os pontos abaixo foram explicitamente levantados durante a reunião técnica e mantidos em aberto ou adiados para decisões futuras após validação em produção:

1. **Rate limiting de saída por cliente (`[09:38] Diego` – `[09:39] Larissa`):** Caso um cliente tenha picos (ex.: 50 mudanças de status em 1 minuto), o worker atual enviará todas conforme o polling sem cadenciamento por endpoint. Decidiu-se **observar em produção e decidir depois** se há necessidade de controle de taxa por destino.
2. **Política de arquivamento e retenção da `webhook_outbox` (`[09:08] Diego`):** Embora tenha sido mencionada a ideia de arquivar linhas entregues após ~30 dias, essa rotina ficou fora do escopo inicial. Resta definir o mecanismo de expurgo/arquivamento antes que o crescimento da tabela afete o banco.
3. **Estratégia futura de escala horizontal do worker e ordering (`[09:12] Diego` – `[09:13] Larissa`):** A topologia single-worker atende à carga inicial, mas quando houver necessidade de múltiplos workers em paralelo será preciso decidir entre particionamento por `order_id` ou lock pessimista para preservar ordenação por pedido.
4. **Endurecimento de RBAC e isolamento de escopo no CRUD de webhooks (`[09:36] Marcos` – `[09:37] Sofia`):** Inicialmente qualquer usuário autenticado (`OPERATOR` ou `ADMIN`) pode gerenciar webhooks passando `customerId`. Em uma segunda etapa, segurança e produto precisam definir como restringir operadores apenas aos clientes sob sua responsabilidade.
5. **Notificação proativa por e-mail em falhas recorrentes (`[09:37] Marcos` – `[09:38] Marcos`):** O alerta por e-mail para o cliente (ex.: após 3 falhas consecutivas) foi adiado para a próxima fase, condicionada à observação do impacto real da feature em produção.

---

## 7. Impacto e Riscos

### Impactos Principais
- **Banco de dados (MySQL / Prisma):** Novas tabelas (`webhooks`, `webhook_outbox`, `webhook_deliveries`, `webhook_dead_letter`) e índices dedicados em `prisma/schema.prisma`, além de escrita adicional dentro da transação de `OrderService.changeStatus`.
- **Operação e Deploy:** Introdução de um segundo processo Node.js (`npm run worker` executando `src/worker.ts`) com monitoramento, restart automático e conexão própria ao MySQL.
- **Documentação para Clientes:** Necessidade de atualizar o portal de desenvolvedor com instruções de verificação HMAC-SHA256, deduplicação por `X-Event-Id`, consulta sob demanda em `GET /api/v1/orders/:id` e uso da API de CRUD/rotação (`[09:26] Marcos`, `[09:40] Marcos`).

### Riscos Principais e Mitigações
- **Crescimento descontrolado da tabela `webhook_outbox` sem expurgo automático:** Mitigado inicialmente por filtragem na inserção, índices em `(status, created_at)` e leitura em batches pequenos; requer agendamento de rotina de arquivamento no roadmap pós-MVP.
- **Vazamento de secret de webhook em logs internos ou do cliente:** Mitigado por secret exclusiva por endpoint, redação de campos sensíveis no Pino (`src/shared/logger/index.ts`), rotação com grace period de 24h e revisão obrigatória de segurança (2 dias úteis com Sofia antes do deploy).
- **Clientes não implementarem idempotência via `X-Event-Id`:** Mitigado com destaque explícito no portal de desenvolvedor e testes assistidos com os três clientes B2B iniciais.
- **Indisponibilidade do processo single-worker paralisar entregas:** Mitigado pelo desacoplamento via outbox (nenhum evento se perde enquanto o worker reinicia) e monitoramento de lag da fila de pendentes.

---

## 8. Decisões Relacionadas

Todas as decisões arquiteturais que fundamentam esta RFC estão formalizadas nos ADRs abaixo:

- [ADR-001: Adoção do Padrão Transactional Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](./adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue em Tabela Separada](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)
- [ADR-004: Autenticação de Webhooks com HMAC-SHA256, Secret por Endpoint e Rotação com Grace Period de 24h](./adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md)
- [ADR-005: Garantia de Entrega At-Least-Once com Idempotência via `X-Event-Id`](./adrs/ADR-005-garantia-at-least-once-e-idempotencia.md)
- [ADR-006: Reuso dos Padrões Arquiteturais, de Erros, Validação e Logging Existentes](./adrs/ADR-006-reuso-de-padroes-existentes-do-projeto.md)
- [ADR-007: Payload Enxuto em Snapshot e Filtragem por Status na Inserção da Outbox](./adrs/ADR-007-payload-enxuto-em-snapshot-e-filtragem-na-insercao.md)
