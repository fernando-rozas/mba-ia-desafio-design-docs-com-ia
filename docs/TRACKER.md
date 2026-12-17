# Tracker de Rastreabilidade — Sistema de Webhooks de Notificação de Pedidos

Este documento mapeia os requisitos, decisões arquiteturais, alternativas descartadas, questões em aberto, contratos, restrições, riscos e pontos de integração registrados no pacote de design docs (`docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md` e `docs/adrs/ADR-*.md`) para a sua origem verificável na transcrição da reunião ([TRANSCRICAO.md](../TRANSCRICAO.md)) ou no código-fonte existente do repositório.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001-DEC | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Adotar padrão Transactional Outbox no MySQL existente dentro da mesma transação de mudança de status | TRANSCRICAO | [09:06] Diego |
| ADR-001-UUID | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Usar UUID como chave primária da tabela `webhook_outbox` seguindo o padrão do projeto | TRANSCRICAO | [09:51] Larissa |
| ADR-001-IDX | docs/adrs/ADR-001-outbox-no-mysql.md | Requisito Não Funcional | Indexar `webhook_outbox` por `status` e `created_at` com leitura em batch pequeno | TRANSCRICAO | [09:08] Diego |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Descartar disparo HTTP síncrono em `OrderService.changeStatus` por risco de travamento e rollback indevido | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Descartar Redis Streams / Redis Cluster por ser overengineering para time pequeno | TRANSCRICAO | [09:07] Diego |
| ADR-001-COD | docs/adrs/ADR-001-outbox-no-mysql.md | Integração de Código | Transação atual de mudança de status com atualização de pedido, histórico e estoque | CODIGO | src/modules/orders/order.service.ts |
| ADR-002-DEC | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Executar worker em processo Node.js separado (`src/worker.ts` / `npm run worker`) com polling de 2 segundos | TRANSCRICAO | [09:11] Larissa |
| ADR-002-PROC | docs/adrs/ADR-002-worker-separado-em-polling.md | Restrição | Isolar o worker fora do processo da API para não perder processamento em reinícios da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-PRISMA | docs/adrs/ADR-002-worker-separado-em-polling.md | Integração de Código | Instanciar `PrismaClient` próprio no processo worker conectado à mesma `DATABASE_URL` | CODIGO | src/config/database.ts |
| ADR-002-ORD | docs/adrs/ADR-002-worker-separado-em-polling.md | Trade-off | Topologia single-worker com ordering implícita por `order_id`, sem garantia de ordering global | TRANSCRICAO | [09:13] Larissa |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa Descartada | Descartar triggers do MySQL por ausência de `LISTEN/NOTIFY` nativo para notificar processo externo | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa Descartada | Postergar múltiplos workers com particionamento por `order_id` ou lock pessimista para o futuro | TRANSCRICAO | [09:13] Diego |
| ADR-003-DEC | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão | Política de 5 tentativas de retry com backoff exponencial `1m / 5m / 30m / 2h / 12h` (~15h) | TRANSCRICAO | [09:17] Larissa |
| ADR-003-DLQ | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão | Persistir falhas permanentes em tabela separada `webhook_dead_letter` com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| ADR-003-REPLAY | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão | Replay manual de DLQ via `POST /admin/webhooks/dead-letter/:id/replay` restrito a role `ADMIN` e auditado | TRANSCRICAO | [09:36] Sofia |
| ADR-003-TIMEOUT | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Requisito Não Funcional | Timeout de 10 segundos para chamadas HTTP outbound do worker antes de acionar retry | TRANSCRICAO | [09:42] Diego |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Alternativa Descartada | Descartar retry indefinido para evitar eventos pendurados permanentemente | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Alternativa Descartada | Descartar limite de 3 tentativas por não cobrir manutenções planejadas de 2 horas de clientes | TRANSCRICAO | [09:16] Diego |
| ADR-004-DEC | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md | Decisão | Assinar corpo do webhook com HMAC-SHA256 no header `X-Signature` usando secret única por endpoint | TRANSCRICAO | [09:22] Sofia |
| ADR-004-ROT | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md | Decisão | Permitir rotação de secret mantendo a anterior válida em paralelo por grace period de 24 horas | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md | Alternativa Descartada | Descartar secret global compartilhada da plataforma pelo alto raio de impacto em vazamentos | TRANSCRICAO | [09:21] Sofia |
| ADR-004-SEC | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md | Restrição | Reservar no mínimo 2 dias úteis de revisão de segurança sobre HMAC e geração de secret antes do deploy | TRANSCRICAO | [09:46] Sofia |
| ADR-005-DEC | docs/adrs/ADR-005-garantia-at-least-once-e-idempotencia.md | Decisão | Garantir entrega `at-least-once` com UUID único no header `X-Event-Id` para deduplicação no cliente | TRANSCRICAO | [09:26] Larissa |
| ADR-005-ALT-01 | docs/adrs/ADR-005-garantia-at-least-once-e-idempotencia.md | Alternativa Descartada | Descartar `exactly-once` pela complexidade de coordenação bilateral entre produtor e clientes | TRANSCRICAO | [09:25] Diego |
| ADR-005-COD | docs/adrs/ADR-005-garantia-at-least-once-e-idempotencia.md | Integração de Código | Reaproveitar dependência `uuid` já instalada para geração de `event_id` | CODIGO | package.json |
| ADR-006-DEC | docs/adrs/ADR-006-reuso-de-padroes-existentes-do-projeto.md | Decisão | Reuso máximo da arquitetura de módulos (`src/modules/webhooks`), `AppError`, Pino, Zod e middlewares existentes | TRANSCRICAO | [09:30] Larissa |
| ADR-006-ERR | docs/adrs/ADR-006-reuso-de-padroes-existentes-do-projeto.md | Decisão | Adotar prefixo `WEBHOOK_` em todos os códigos de erro de domínio do módulo | TRANSCRICAO | [09:29] Larissa |
| ADR-006-TX | docs/adrs/ADR-006-reuso-de-padroes-existentes-do-projeto.md | Decisão | Desacoplar publicação via função `publishWebhookEvent(tx, order, fromStatus, toStatus)` em vez de injetar repository inteiro | TRANSCRICAO | [09:41] Bruno |
| ADR-006-COD-01 | docs/adrs/ADR-006-reuso-de-padroes-existentes-do-projeto.md | Integração de Código | Classe base `AppError` e hierarquia de erros HTTP existentes reutilizadas pelo módulo de webhooks | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-COD-02 | docs/adrs/ADR-006-reuso-de-padroes-existentes-do-projeto.md | Integração de Código | Tratamento centralizado de `AppError`, `ZodError` e erros Prisma pelo middleware global | CODIGO | src/middlewares/error.middleware.ts |
| ADR-007-FILTRO | docs/adrs/ADR-007-payload-enxuto-em-snapshot-e-filtragem-na-insercao.md | Decisão | Filtrar webhooks assinantes por status no momento da inserção na outbox para economizar registros | TRANSCRICAO | [09:34] Bruno |
| ADR-007-SNAP | docs/adrs/ADR-007-payload-enxuto-em-snapshot-e-filtragem-na-insercao.md | Decisão | Persistir payload já renderizado em snapshot na inserção para preservar o estado da transição | TRANSCRICAO | [09:52] Larissa |
| ADR-007-ENXUTO | docs/adrs/ADR-007-payload-enxuto-em-snapshot-e-filtragem-na-insercao.md | Decisão | Manter payload enxuto sem lista de `items` (cliente consulta `GET /orders/:id` se precisar) | TRANSCRICAO | [09:43] Diego |
| RFC-CTX-01 | docs/RFC.md | Contexto | Demanda formal de 3 clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) com risco de churn da Atlas | TRANSCRICAO | [09:00] Marcos |
| RFC-PROP-01 | docs/RFC.md | Proposta | Arquitetura outbound combinando Outbox no MySQL, worker separado 2s, retry/DLQ e HMAC-SHA256 | TRANSCRICAO | [09:48] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Disparo síncrono no service de pedidos descartado por acoplar I/O externo à transação crítica | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Redis Streams descartado por exigir nova infraestrutura para time pequeno | TRANSCRICAO | [09:07] Larissa |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Triggers do MySQL descartadas por ausência de notificação nativa a processo externo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa Descartada | Semântica `exactly-once` descartada em favor de `at-least-once` com `X-Event-Id` | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa Descartada | Retry indefinido ou 3 tentativas descartados em favor de 5 tentativas (~15h) | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa Descartada | Marcar falha permanente apenas na própria outbox descartado em favor de tabela DLQ dedicada | TRANSCRICAO | [09:18] Diego |
| RFC-OPEN-01 | docs/RFC.md | Questão em Aberto | Rate limiting de saída por cliente: observar comportamento em produção antes de decidir implementar | TRANSCRICAO | [09:39] Diego |
| RFC-OPEN-02 | docs/RFC.md | Questão em Aberto | Política de arquivamento/expurgo da `webhook_outbox` após 30 dias ficou fora do escopo inicial | TRANSCRICAO | [09:08] Diego |
| RFC-OPEN-03 | docs/RFC.md | Questão em Aberto | Estratégia futura de escala horizontal multi-worker (particionamento por `order_id` ou lock pessimista) | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-04 | docs/RFC.md | Questão em Aberto | Endurecimento futuro de RBAC no CRUD de webhooks (inicialmente qualquer role autenticada) | TRANSCRICAO | [09:37] Sofia |
| RFC-OPEN-05 | docs/RFC.md | Questão em Aberto | Notificação proativa por e-mail em falhas recorrentes adiada para próxima fase | TRANSCRICAO | [09:37] Larissa |
| FDD-MODEL-01 | docs/FDD.md | Modelo de Dados | Tabela `webhooks` armazenando `url`, `secret`, `customer_id`, `events` e estado `active` com IDs UUID | TRANSCRICAO | [09:21] Bruno |
| FDD-MODEL-02 | docs/FDD.md | Modelo de Dados | Convenção de chaves UUID `@db.Char(36)`, `@@map` e enum `OrderStatus` no schema Prisma | CODIGO | prisma/schema.prisma |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Inserção atômica na `webhook_outbox` dentro da transação de `OrderService.changeStatus` com rollback em falha | TRANSCRICAO | [09:40] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Polling do worker em loop a cada 2s lendo pendentes mais antigos em batch pequeno | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Backoff exponencial em 5 tentativas (`1m/5m/30m/2h/12h`) e movimentação para `webhook_dead_letter` | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | Replay manual de DLQ recolocando evento na outbox como pendente com log de auditoria do `ADMIN` | TRANSCRICAO | [09:36] Sofia |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato Público | `POST /api/v1/webhooks` recebe `customerId`, `url` HTTPS e lista de status; gera e devolve secret na criação | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato Público | `GET /api/v1/webhooks` lista webhooks de um `customerId` com paginação no padrão `PaginatedResponse` | CODIGO | src/shared/http/response.ts |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato Público | `PATCH /api/v1/webhooks/:id` e `DELETE /api/v1/webhooks/:id` para edição e remoção autenticada | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato Público | `POST /api/v1/webhooks/:id/rotate-secret` rotaciona secret mantendo a antiga válida por 24h | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato Público | `GET /api/v1/webhooks/:id/deliveries` exibe últimos 100 envios (status, payload, response, tempo) | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato Público | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` exige role `ADMIN` via `requireRole` | TRANSCRICAO | [09:36] Larissa |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato Público | Headers outbound `X-Event-Id`, `X-Signature`, `X-Timestamp`, `Content-Type: application/json` e `X-Webhook-Id` | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato Público | Inclusão do header `X-Webhook-Id` para identificar qual cadastro disparou a notificação | TRANSCRICAO | [09:44] Sofia |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato Público | Payload JSON com `event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents` | TRANSCRICAO | [09:43] Diego |
| FDD-ERR-01 | docs/FDD.md | Erro | Códigos no padrão `WEBHOOK_*` (`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) estendendo `AppError` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Erro | Erro explícito `WEBHOOK_PAYLOAD_TOO_LARGE` quando payload ultrapassa 64 KB (sem truncar) | TRANSCRICAO | [09:24] Diego |
| FDD-ERR-03 | docs/FDD.md | Integração de Código | Subclasses HTTP (`BadRequestError`, `ConflictError`, `UnprocessableEntityError`) e padrão de `InvalidStatusTransitionError` | CODIGO | src/shared/errors/http-errors.ts |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Reuso do logger estruturado Pino e ampliação da redação de campos sensíveis (`redactPaths`) para secrets | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Propagação de `X-Request-Id` / `requestId` já fornecida pelo middleware de log de requisições | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | Proteção contra vazamento de secret em logs motivada por incidente prévio com cliente | TRANSCRICAO | [09:22] Diego |
| FDD-INT-01 | docs/FDD.md | Integração de Código | Wiring de `WebhookController` em `buildControllers` e montagem da API sob prefixo `/api/v1` | CODIGO | src/app.ts |
| FDD-INT-02 | docs/FDD.md | Integração de Código | Registro das rotas de webhooks e admin em `buildApiRouter` | CODIGO | src/routes/index.ts |
| FDD-INT-03 | docs/FDD.md | Integração de Código | Reuso de `authenticate` e `requireRole('ADMIN')` para proteção de CRUD e replay DLQ | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-04 | docs/FDD.md | Integração de Código | Reuso do middleware `validate` com schemas Zod (incluindo obrigatoriedade de URL HTTPS) | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração de Código | Padrão de bootstrap e graceful shutdown (`SIGINT`/`SIGTERM` + `prisma.$disconnect`) replicado em `src/worker.ts` | CODIGO | src/server.ts |
| FDD-INT-06 | docs/FDD.md | Integração de Código | Validação de variáveis de ambiente com Zod em `envSchema` para parâmetros do worker | CODIGO | src/config/env.ts |
| FDD-INT-07 | docs/FDD.md | Integração de Código | Reuso da máquina de estados `OrderStatus` para validar lista de eventos assinados | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-08 | docs/FDD.md | Integração de Código | Referência de uso de `requireRole('ADMIN')` em rota administrativa existente | CODIGO | src/modules/users/user.routes.ts |
| FDD-INT-09 | docs/FDD.md | Integração de Código | Padrão de testes de integração com Vitest + Supertest para validar transições de status e transações | CODIGO | tests/orders.test.ts |
| PRD-OBJ-01 | docs/PRD.md | Objetivo / Métrica | Entregar notificações em "tempo real" com latência inferior a 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo / Métrica | Atender os 3 clientes B2B demandantes dentro do prazo de 3 sprints / antes do fim de novembro | TRANSCRICAO | [09:46] Larissa |
| PRD-OBJ-03 | docs/PRD.md | Objetivo / Métrica | Reduzir polling excessivo em `GET /orders` realizado pelos clientes integrados | TRANSCRICAO | [09:00] Marcos |
| PRD-ESC-01 | docs/PRD.md | Fora de Escopo | Inbound webhooks descartados — escopo estritamente outbound | TRANSCRICAO | [09:03] Sofia |
| PRD-ESC-02 | docs/PRD.md | Fora de Escopo | Notificação por e-mail como fallback em falhas seguidas adiada para próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-ESC-03 | docs/PRD.md | Fora de Escopo | Dashboard visual / painel frontend fora de escopo (projeto separado de frontend) | TRANSCRICAO | [09:40] Larissa |
| PRD-ESC-04 | docs/PRD.md | Fora de Escopo | Rate limiting de saída fora do escopo inicial (observar em produção) | TRANSCRICAO | [09:39] Larissa |
| PRD-ESC-05 | docs/PRD.md | Fora de Escopo | Arquivamento de linhas entregues da outbox após 30 dias fora do escopo desta feature | TRANSCRICAO | [09:08] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastro autenticado de webhook (`POST`) com `customerId` no body/path, URL HTTPS, lista de status e retorno de secret gerada | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Listagem de webhooks cadastrados de um `customerId` (`GET`) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Edição de configuração de webhook (`PATCH`) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Remoção de webhook cadastrado (`DELETE`) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Rotação de secret via API com grace period paralelo de 24 horas | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtragem por lista de status na inserção da outbox | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Publicação transacional na outbox com snapshot enxuto do payload na mudança de status | TRANSCRICAO | [09:52] Diego |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Entrega outbound via worker separado assinada com HMAC-SHA256 e headers padronizados | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Retry automático (5 tentativas: 1m/5m/30m/2h/12h) com timeout 10s e persistência em DLQ | TRANSCRICAO | [09:17] Diego |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Consulta ao histórico dos últimos 100 envios de um webhook (`GET /webhooks/:id/deliveries`) | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Replay manual de DLQ (`POST /admin/webhooks/dead-letter/:id/replay`) restrito a `ADMIN` e auditado | TRANSCRICAO | [09:36] Sofia |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | URL de webhook obrigatoriamente HTTPS validada no schema Zod | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Limite máximo de 64 KB para payload de webhook, gerando erro caso ultrapasse | TRANSCRICAO | [09:24] Larissa |
| PRD-DEP-01 | docs/PRD.md | Dependência | Documentação no portal de desenvolvedor sobre API, HMAC e deduplicação por `X-Event-Id` | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-02 | docs/PRD.md | Dependência | Prazo comercial da Atlas Comercial para fim de novembro alinhado com estimativa de 3 sprints | TRANSCRICAO | [09:45] Marcos |
| PRD-RISK-01 | docs/PRD.md | Risco | Risco de clientes não tratarem duplicidades em entrega `at-least-once` | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-02 | docs/PRD.md | Risco | Risco de rajadas de eventos sobrecarregarem endpoint de cliente sem rate limiting de saída | TRANSCRICAO | [09:38] Diego |
