# PRD — Product Requirements Document: Sistema de Webhooks de Notificação de Pedidos

- **Produto:** Order Management System (OMS)
- **Feature:** Sistema de Webhooks Outbound de Notificação de Pedidos
- **Product Manager:** Marcos
- **Tech Lead:** Larissa
- **Stakeholders:** Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança)
- **Data:** 2026-12-17
- **Prazo-alvo:** 3 sprints (entrega antes do fim de novembro / fim do trimestre)
- **Documentos Relacionados:** [RFC-001](./RFC.md) · [FDD](./FDD.md) · [ADRs](./adrs/README.md) · [Tracker](./TRACKER.md)

---

## 1. Resumo e Contexto da Feature

O Order Management System (OMS) opera hoje com gestão completa de usuários, clientes, produtos e pedidos — incluindo máquina de estados (`PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`), controle transacional de estoque e histórico de auditoria —, mas **não possui nenhum mecanismo proativo de notificação externa** quando o status de um pedido muda.

A feature de **Sistema de Webhooks de Notificação de Pedidos** introduz notificações **outbound** automáticas (do OMS para endpoints HTTPS dos clientes B2B), permitindo que integrações externas reajam em menos de 10 segundos a mudanças de status de pedidos sem precisar consultar repetidamente a API de pedidos.

---

## 2. Problema e Motivação

Na última semana, três clientes B2B estratégicos — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — formalizaram a demanda por notificações em tempo real das mudanças de status de seus pedidos (`[09:00] Marcos`).

- **Dor atual dos clientes:** Hoje eles executam polling periódico no endpoint `GET /api/v1/orders` para descobrir se houve alguma alteração de status, o que torna suas integrações lentas, custosas e dependentes de atualizações manuais/recorrentes (`[09:00] Marcos`, `[09:02] Marcos`).
- **Risco comercial imediato:** A **Atlas Comercial** sinalizou que, caso a capacidade não seja entregue até o fim do trimestre (fim de novembro), poderá migrar para um concorrente (`[09:00] Marcos`, `[09:45] Marcos`).
- **Oportunidade técnica e de produto:** Entregar um mecanismo confiável, seguro e padronizado via API (com assinatura HMAC, retentativas automáticas, histórico de entregas e replay administrativo) posiciona o OMS no padrão de integrações B2B de mercado, sem exigir construção imediata de interface gráfica.

---

## 3. Público-Alvo e Cenários de Uso

### Personas e Atores
1. **Clientes B2B Integradores (ex.: times técnicos da Atlas Comercial, MaxDistribuição e Nova Cargo):** Recebem eventos de mudança de status via endpoint HTTPS próprio, validam autenticidade via HMAC-SHA256 e deduplicam eventos via `X-Event-Id`.
2. **Usuários Operadores / Representantes de Cliente no OMS (`OPERATOR` ou `ADMIN` autenticado via JWT):** Cadastram, listam, editam, removem webhooks, rotacionam secrets e consultam o histórico de entregas diretamente pela API do OMS (`[09:32] Marcos`, `[09:32] Larissa`, `[09:37] Sofia`).
3. **Administradores de Plataforma (`ADMIN` no OMS):** Operam a recuperação de falhas permanentes executando replay manual auditado de eventos que caíram na Dead Letter Queue (`[09:36] Sofia`).

### Cenários de Uso Principais
- **Cenário 1 — Integração de status específicos:** A Nova Cargo cadastra um webhook HTTPS para o seu `customerId` escolhendo ouvir apenas `SHIPPED` e `DELIVERED`. Quando um pedido muda para `PAID`, nenhuma notificação desnecessária é disparada; quando muda para `SHIPPED`, recebe a notificação em menos de 10 segundos com payload enxuto e, se desejar ver os itens, consulta `GET /api/v1/orders/:id`.
- **Cenário 2 — Recuperação após manutenção do cliente:** A MaxDistribuição entra em manutenção planejada de 2 horas. As notificações geradas nesse período falham inicialmente, mas são retentadas automaticamente em backoff exponencial ao longo de ~15 horas e entregues assim que o endpoint volta ao ar.
- **Cenário 3 — Diagnóstico e reprocessamento após falha prolongada:** Um endpoint fica fora do ar por mais de 15 horas. O cliente consulta os últimos 100 envios no histórico de entregas para diagnosticar a falha; após corrigir seu servidor, solicita ao time interno (com role `ADMIN`) o replay manual do evento armazenado na DLQ.
- **Cenário 4 — Rotação segura após suspeita de vazamento:** Um cliente expõe acidentalmente sua secret em logs internos e solicita rotação via API. Uma nova secret é emitida imediatamente enquanto a antiga permanece válida por 24 horas em paralelo, permitindo atualização sem interrupção.

---

## 4. Objetivos e Métricas de Sucesso

| Objetivo | Métrica | Meta Quantitativa | Origem / Alinhamento |
| --- | --- | --- | --- |
| **O1 — Entregar notificações em "tempo real"** | Latência entre commit da mudança de status do pedido e primeira tentativa de entrega HTTP | **< 10 segundos** em condições normais (com polling interno de 2 segundos) | `[09:02] Marcos`, `[09:09] Diego`, `[09:10] Larissa` |
| **O2 — Reter e atender clientes B2B demandantes no prazo** | Percentual dos clientes demandantes (Atlas Comercial, MaxDistribuição e Nova Cargo) habilitados para receber webhooks no prazo acordado | **100% (3 de 3 clientes)** aptos a integrar dentro do prazo de **3 sprints** (antes do fim de novembro), eliminando o risco de churn da Atlas Comercial | `[09:00] Marcos`, `[09:45] Marcos`, `[09:46] Larissa` |
| **O3 — Reduzir carga de polling na API de pedidos** | Volume de requisições de polling ao `GET /api/v1/orders` realizadas pelos clientes migrados | **Redução mensurável** de chamadas de polling após ativação dos webhooks pelos 3 clientes B2B | `[09:00] Marcos` |
| **O4 — Garantir confiabilidade sem perda silenciosa** | Taxa de eventos perdidos silenciosamente e janela de resiliência automática | **0% de perda silenciosa** (todo evento é entregue ou persistido em DLQ para replay) e **5 tentativas de retry cobrindo ~15 horas** (1m/5m/30m/2h/12h) | `[09:17] Diego`, `[09:18] Diego`, `[09:40] Bruno` |
| **O5 — Assegurar conformidade de segurança** | Conformidade de transporte, assinatura, auditoria e aprovação pré-deploy | **100%** dos webhooks sobre HTTPS com HMAC-SHA256, **100%** dos replays de DLQ auditados por `ADMIN` e aprovação na revisão de segurança de **2 dias úteis** | `[09:20] Sofia`, `[09:23] Sofia`, `[09:36] Sofia`, `[09:46] Sofia` |

---

## 5. Escopo

### Dentro do Escopo (Fase 1 — MVP)
- Webhooks exclusivamente **outbound** (OMS → endpoint HTTPS do cliente) disparados em mudanças de status de pedidos (`[09:02] Marcos`, `[09:03] Sofia`).
- Gestão completa via API REST autenticada por JWT: cadastro, listagem por `customerId`, edição, remoção, rotação de secret (grace period de 24h) e consulta ao histórico dos últimos 100 envios (`[09:31] Marcos` – `[09:34] Marcos`).
- Filtragem de eventos por lista de `OrderStatus` desejada por endpoint (`[09:33] Marcos`).
- Entrega assíncrona confiável via Transactional Outbox no MySQL e worker separado em polling de 2s, com garantia `at-least-once` e `X-Event-Id` (`[09:08] Larissa`, `[09:10] Larissa`, `[09:26] Larissa`).
- Segurança com HTTPS obrigatório, HMAC-SHA256 com secret única por endpoint, headers `X-Signature`, `X-Timestamp`, `X-Webhook-Id`, `X-Event-Id` e teto de 64 KB por payload (`[09:22] Sofia` – `[09:24] Larissa`, `[09:44] Diego` – `[09:45] Diego`).
- Retry automático com backoff exponencial (5 tentativas: 1m, 5m, 30m, 2h, 12h), timeout HTTP de 10s, DLQ em tabela separada e endpoint administrativo de replay manual auditado restrito a `ADMIN` (`[09:17] Larissa`, `[09:18] Diego`, `[09:36] Larissa`, `[09:42] Diego`).
- Documentação no portal de desenvolvedor explicando integração via API, verificação HMAC e idempotência por `X-Event-Id` (`[09:26] Marcos`, `[09:40] Marcos`).

### Fora de Escopo (Descartado ou Adiado na Reunião)
1. **Inbound webhooks (clientes enviando eventos para o OMS):** Explicitamente descartado do escopo — clientes querem apenas receber notificações (`[09:02] Marcos`, `[09:03] Sofia`).
2. **Notificação por e-mail como fallback em falhas recorrentes (ex.: após 3 falhas seguidas):** Explicitamente adiado para a próxima fase, após medição de impacto em produção (`[09:37] Marcos`, `[09:37] Larissa`, `[09:38] Marcos`).
3. **Dashboard visual / painel frontend para o cliente gerenciar webhooks:** Explicitamente fora de escopo — projeto separado do time de frontend; nesta fase a gestão é exclusivamente via endpoints REST (`[09:39] Marcos`, `[09:40] Larissa`).
4. **Rate limiting de saída por cliente:** Não entra nesta fase; ficou registrado como item para observar em produção e decidir posteriormente (`[09:38] Diego`, `[09:39] Larissa`, `[09:39] Diego`).
5. **Arquivamento/expurgo automático de eventos entregues na outbox (ex.: após 30 dias):** Explicitamente marcado como fora do escopo desta feature (`[09:08] Diego`).
6. **Escala horizontal multi-worker e garantia de ordenação global:** Adiado para evolução futura caso o volume exija (`[09:12] Diego`, `[09:13] Diego`, `[09:13] Larissa`).
7. **Endurecimento de permissões (RBAC por cliente) no CRUD de webhooks:** Inicialmente qualquer usuário autenticado pode operar o CRUD; endurecimento adiado para fase posterior (`[09:36] Marcos`, `[09:37] Sofia`).
8. **Inclusão da lista de `items` do pedido no payload:** Descartada para manter payload enxuto; clientes consultam `GET /api/v1/orders/:id` se precisarem dos detalhes (`[09:43] Diego`, `[09:44] Bruno`).

---

## 6. Requisitos Funcionais

| ID | Requisito Funcional | Origem |
| --- | --- | --- |
| **PRD-FR-01** | **Cadastro de webhook:** Permitir cadastrar um endpoint de webhook autenticado via JWT informando `customerId`, `url` (HTTPS obrigatório) e lista de status (`OrderStatus`) a monitorar; a `secret` única é gerada pelo OMS e devolvida na resposta de criação. | `[09:21] Bruno`, `[09:23] Sofia`, `[09:31] Marcos`, `[09:32] Larissa` |
| **PRD-FR-02** | **Listagem de webhooks por cliente:** Permitir listar os webhooks cadastrados de um `customerId` via endpoint GET autenticado, sem expor as secrets cadastradas. | `[09:33] Bruno` |
| **PRD-FR-03** | **Edição de webhook:** Permitir editar parcialmente a URL (HTTPS), a lista de status assinados e o estado ativo/inativo de um webhook via endpoint PATCH autenticado. | `[09:21] Bruno`, `[09:33] Bruno` |
| **PRD-FR-04** | **Remoção de webhook:** Permitir remover um webhook cadastrado via endpoint DELETE autenticado. | `[09:33] Bruno` |
| **PRD-FR-05** | **Rotação de secret com período de transição:** Disponibilizar endpoint para o cliente solicitar nova secret, mantendo a secret antiga válida em paralelo durante um grace period de **24 horas** e invalidando-a automaticamente após esse prazo. | `[09:21] Sofia`, `[09:22] Sofia` |
| **PRD-FR-06** | **Filtragem por status na publicação:** Avaliar na hora da mudança de status quais webhooks ativos do cliente assinam o novo status (`toStatus`), gravando evento na outbox somente quando houver assinante interessado. | `[09:33] Marcos`, `[09:34] Bruno`, `[09:34] Diego` |
| **PRD-FR-07** | **Publicação transacional com snapshot enxuto:** Registrar atomicamente o evento na outbox na mesma transação da mudança de status do pedido, com snapshot imutável do payload contendo `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents` (sem `items`). | `[09:06] Diego`, `[09:40] Bruno`, `[09:43] Diego`, `[09:52] Larissa` |
| **PRD-FR-08** | **Entrega outbound assinada:** Disparar HTTP POST assíncrono via worker separado incluindo assinatura HMAC-SHA256 (`X-Signature`) e headers `X-Event-Id`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`. | `[09:11] Diego`, `[09:20] Sofia`, `[09:44] Diego`, `[09:44] Sofia` |
| **PRD-FR-09** | **Retry automático e Dead Letter Queue:** Reenviar automaticamente entregas falhas (status não-2xx, erro de rede ou timeout de 10s) em até **5 tentativas** com backoff `1m / 5m / 30m / 2h / 12h`; após esgotamento, persistir o evento em tabela separada de DLQ com payload, motivo da falha e timestamp. | `[09:15] Diego`, `[09:17] Diego`, `[09:18] Diego`, `[09:42] Diego` |
| **PRD-FR-10** | **Histórico de entregas:** Disponibilizar consulta (`GET /api/v1/webhooks/:id/deliveries`) retornando até os **últimos 100 envios** de um webhook, com indicação de sucesso/falha, payload, resposta e tempo de resposta. | `[09:34] Marcos` |
| **PRD-FR-11** | **Replay manual de DLQ restrito a ADMIN e auditado:** Disponibilizar endpoint (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`) exclusivo para usuários com role `ADMIN`, recolocando o evento na outbox como pendente e registrando em log quem realizou o replay para auditoria. | `[09:18] Diego`, `[09:35] Diego`, `[09:36] Sofia`, `[09:36] Larissa` |

---

## 7. Requisitos Não Funcionais

- **Latência de entrega:** < 10 segundos para entregas em condições normais (atendida por polling de 2 segundos) (`[09:02] Marcos`, `[09:09] Diego`).
- **Timeout por chamada HTTP:** 10 segundos máximos por tentativa outbound (`[09:42] Diego`).
- **Tamanho máximo do payload:** 64 KB; exceder esse teto gera erro explícito (sem truncamento) (`[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa`).
- **Segurança de transporte e credenciais:** TLS/HTTPS obrigatório em todas as URLs cadastradas; secret única por endpoint; assinatura HMAC-SHA256; rotação com grace period de 24h; aprovação obrigatória em revisão de segurança de 2 dias úteis (`[09:20] Sofia` – `[09:23] Sofia`, `[09:46] Sofia`).
- **Consistência e confiabilidade:** Atomicidade entre mudança de status e enfileiramento; entrega `at-least-once` com idempotência baseada em `X-Event-Id` (`[09:06] Diego`, `[09:24] Diego`, `[09:40] Bruno`).
- **Isolamento operacional:** Worker executado em processo separado da API HTTP para impedir que reinícios da API interrompam entregas (`[09:11] Diego`).
- **Ordenação (limitação conhecida):** Ordering implícita por `order_id` preservada enquanto operar em single-worker; sem garantia de ordering global (`[09:12] Diego`, `[09:13] Larissa`).
- **Padronização de código e logs:** Reuso de `AppError` (códigos `WEBHOOK_*`), Pino, Zod, Prisma com UUID e middlewares existentes (`[09:28] Bruno` – `[09:30] Larissa`, `[09:51] Larissa`).

---

## 8. Decisões e Trade-offs Principais

As decisões técnicas detalhadas estão registradas na [RFC-001](./RFC.md) e nos [ADRs](./adrs/README.md). Do ponto de vista de produto e entrega, os principais trade-offs acordados são:

1. **Outbox no MySQL + polling de 2s vs. broker dedicado (Redis Streams):** Aceitamos latência mínima de até 2s e ausência de escala multi-worker inicial para entregar no prazo de 3 sprints com time pequeno e zero infraestrutura extra ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md), [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)).
2. **At-least-once (`X-Event-Id`) vs. exactly-once:** Transferimos a responsabilidade de deduplicação para o integrador do cliente — padrão de mercado — em troca de confiabilidade e viabilidade dentro do prazo, mitigando com documentação destacada no portal de desenvolvedor ([ADR-005](./adrs/ADR-005-garantia-at-least-once-e-idempotencia.md)).
3. **API-first sem dashboard visual nem alertas por e-mail:** Priorizamos a infraestrutura central de entrega, segurança e histórico via API para cumprir o prazo da Atlas Comercial (fim de novembro), postergando interface gráfica e fallback por e-mail (`[09:37] Larissa`, `[09:40] Larissa`, `[09:45] Marcos`).
4. **Payload enxuto sem `items`:** Mantemos as notificações leves e consistentes em snapshot; clientes que precisarem dos itens detalhados fazem uma chamada adicional a `GET /api/v1/orders/:id` ([ADR-007](./adrs/ADR-007-payload-enxuto-em-snapshot-e-filtragem-na-insercao.md)).

---

## 9. Dependências

- **Internas de Engenharia:**
  - Aplicação de nova migration no MySQL via Prisma (`prisma/schema.prisma`).
  - Integração transacional em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`).
  - Disponibilização de ambiente/orquestração para executar o processo separado `npm run worker` (`src/worker.ts`) com acesso à mesma `DATABASE_URL` (`[09:11] Diego`, `[09:30] Bruno`).
- **Segurança:**
  - Reserva obrigatória de **pelo menos 2 dias úteis** para revisão do código de HMAC e geração de secret por Sofia antes do deploy em produção (`[09:46] Sofia`, `[09:49] Sofia`).
- **Produto e Clientes:**
  - Publicação de documentação no portal de desenvolvedor por Marcos cobrindo autenticação API, verificação de assinatura HMAC-SHA256, cabeçalhos enviados, política de retry e obrigatoriedade de deduplicação por `X-Event-Id` (`[09:26] Marcos`, `[09:40] Marcos`).
  - Confirmação do cronograma de 3 sprints com Atlas Comercial, MaxDistribuição e Nova Cargo (`[09:47] Marcos`, `[09:49] Marcos`).

---

## 10. Riscos e Mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| **Atraso na entrega ultrapassar o prazo de fim de novembro / fim do trimestre e causar churn da Atlas Comercial** (`[09:00] Marcos`, `[09:45] Marcos`) | Média | Alto | Escopo enxuto (sem dashboard visual, sem e-mail, sem Redis), reuso máximo dos padrões do repositório (`[09:30] Larissa`) e quebra clara em 3 sprints incluindo os 2 dias úteis de revisão da Sofia (`[09:46] Larissa`). |
| **Vazamento de secret de webhook (em logs do cliente ou do OMS)** (`[09:22] Diego`) | Média | Alto | Secret exclusiva por endpoint (isolando raio de impacto), redação de segredos no Pino, rotação via API com grace period de 24h e revisão obrigatória de segurança pela Sofia (`[09:21] Sofia`, `[09:46] Sofia`). |
| **Clientes não tratarem duplicidade de eventos (`at-least-once`)** (`[09:25] Sofia`) | Média | Médio | Envio explícito de `X-Event-Id` (UUID imutável entre retries/replays) e destaque proeminente no portal de desenvolvedor preparado pelo PM (`[09:25] Diego`, `[09:26] Marcos`). |
| **Crescimento contínuo da tabela `webhook_outbox` sem expurgo automático nesta fase** (`[09:08] Diego`) | Alta (médio prazo) | Médio | Filtragem por status na inserção, índices em `status` e `created_at`, payloads enxutos sem `items` e priorização da rotina de arquivamento pós-30 dias no ciclo seguinte. |
| **Sobrecarga no endpoint de um cliente durante rajadas de pedidos (ausência de rate limiting de saída)** (`[09:38] Diego`) | Baixa | Médio | Timeout de 10s por tentativa, retry com backoff exponencial de ~15h e monitoramento da taxa de erro por cliente para decidir ativação de rate limiting caso o problema se manifeste em produção (`[09:39] Diego`). |

---

## 11. Critérios de Aceitação

1. **Cadastro e ciclo de vida via API:** Usuários autenticados conseguem criar (recebendo secret única), listar, editar, desativar e remover webhooks por `customerId`, com rejeição automática de URLs não-HTTPS.
2. **Notificação em tempo real filtrada:** Mudar o status de um pedido dispara notificação em **menos de 10 segundos** exclusivamente para webhooks ativos inscritos naquele `toStatus`, com payload enxuto (sem `items`) e headers `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id`.
3. **Verificação de segurança e rotação:** Clientes conseguem validar a assinatura HMAC-SHA256 com a secret do endpoint; após rotacionar a secret, tanto a antiga quanto a nova funcionam em paralelo por **24 horas**, deixando a antiga inválida após esse período.
4. **Resiliência e recuperação:** Indisponibilidade ou lentidão (> 10s) de um endpoint aciona até 5 retentativas (`1m / 5m / 30m / 2h / 12h`); após esgotamento, o evento aparece na DLQ e pode ser reprocessado apenas por um `ADMIN`, gerando registro de auditoria.
5. **Visibilidade para o cliente:** `GET /api/v1/webhooks/:id/deliveries` exibe os últimos 100 envios com resultado, payload, resposta e tempo de resposta.
6. **Aprovação de segurança e documentação:** Revisão de segurança de 2 dias úteis concluída por Sofia e documentação de integração (HMAC + `X-Event-Id`) publicada no portal de desenvolvedor por Marcos.

---

## 12. Estratégia de Testes e Validação

1. **Testes Unitários (Vitest):**
   - Validação dos schemas Zod (rejeição de HTTP, lista de eventos vazia/inválida, UUIDs inválidos).
   - Geração de secret, cálculo de HMAC-SHA256 e assinatura dual durante o grace period de 24h (e expiração após 24h).
   - Cálculo de progressão do backoff (`1m`, `5m`, `30m`, `2h`, `12h`), validação do limite de 64 KB (`WEBHOOK_PAYLOAD_TOO_LARGE`) e montagem de snapshot sem `items`.
2. **Testes de Integração API + Banco (Vitest + Supertest + MySQL, seguindo `tests/orders.test.ts`):**
   - CRUD completo de `/api/v1/webhooks`, rotação de secret e consulta aos últimos 100 envios em `/deliveries`.
   - Atomicidade transacional: validar que `PATCH /api/v1/orders/:id/status` insere na `webhook_outbox` apenas para status assinados e faz rollback completo (status + estoque + outbox) quando ocorre erro na publicação.
   - Controle de acesso RBAC: garantir `403` para `OPERATOR` e `200` + log de auditoria para `ADMIN` em `POST /api/v1/admin/webhooks/dead-letter/:id/replay`.
3. **Testes Ponta a Ponta do Worker (com servidor HTTP mockado):**
   - Cenário de sucesso (`200 OK` em < 10s), validando headers, assinatura HMAC e registro em `webhook_deliveries`.
   - Cenários de falha (HTTP `500` e timeout > 10s), verificando agenda das 5 tentativas de retry, preservação do mesmo `X-Event-Id`, movimentação para `webhook_dead_letter` e entrega após replay manual.
4. **Validação de Segurança e Piloto com Clientes:**
   - Revisão dedicada de segurança (2 dias úteis com Sofia) sobre geração de secret, HMAC e ausência de segredos em logs (`[09:46] Sofia`).
   - Homologação assistida em staging com **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** validando verificação HMAC e deduplicação via `X-Event-Id` antes do rollout em produção.
