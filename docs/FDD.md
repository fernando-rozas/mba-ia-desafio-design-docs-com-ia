# FDD — Feature Design Document: Sistema de Webhooks de Notificação de Pedidos

- **Feature:** Sistema de Webhooks Outbound de Notificação de Pedidos
- **Versão:** 1.0
- **Data:** 2026-12-17
- **Responsáveis Técnicos:** Larissa (Tech Lead), Bruno (Engenheiro Pleno — Pedidos), Diego (Engenheiro Sênior — Plataforma), Sofia (Engenheira de Segurança)
- **Documentos Relacionados:** [RFC-001](./RFC.md) · [PRD](./PRD.md) · [ADRs](./adrs/README.md) · [Tracker](./TRACKER.md)

---

## 1. Contexto e Motivação Técnica

O `order-management-api` (Node.js >= 20, TypeScript, Express 4, Prisma 5.22, MySQL 8.0) implementa um ciclo de vida completo de pedidos com máquina de estados (`src/modules/orders/order.status.ts`), controle transacional de estoque e registro de auditoria (`order_status_history`), mas não possui mecanismo de publicação assíncrona de eventos para sistemas externos.

Atualmente, clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) realizam polling em `GET /api/v1/orders` para detectar transições de status (`[09:00] Marcos`). Este FDD especifica, em nível pronto para codificação, como implementar o módulo `src/modules/webhooks/` e o processo worker `src/worker.ts`, consolidando as decisões registradas em [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) a [ADR-007](./adrs/ADR-007-payload-enxuto-em-snapshot-e-filtragem-na-insercao.md).

---

## 2. Objetivos Técnicos

1. **Atomicidade transacional:** Garantir que toda mudança de status bem-sucedida em `OrderService.changeStatus` persista os eventos elegíveis na `webhook_outbox` dentro da mesma transação SQL no MySQL, com rollback conjunto em caso de erro ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)).
2. **Despacho assíncrono isolado:** Executar o consumo da outbox e o envio HTTP em processo Node.js separado (`src/worker.ts`, script `npm run worker`) com polling a cada **2 segundos**, atendendo ao SLA de latência **< 10 segundos** ([ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)).
3. **Resiliência controlada:** Aplicar timeout de **10 segundos** por tentativa, **5 tentativas de retry** com backoff exponencial (`1m`, `5m`, `30m`, `2h`, `12h`) e persistência de falhas definitivas na tabela `webhook_dead_letter` com replay manual restrito a `ADMIN` ([ADR-003](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)).
4. **Segurança e integridade:** Validar URLs HTTPS via Zod, assinar requisições com **HMAC-SHA256** (`X-Signature`) usando secret exclusiva por endpoint, suportar rotação com **grace period de 24 horas** e limitar payload a **64 KB** ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md)).
5. **Semântica at-least-once e snapshot enxuto:** Enviar `X-Event-Id` (UUID) para deduplicação no consumidor, gravar snapshot imutável sem `items` e filtrar assinantes por `OrderStatus` no momento da inserção ([ADR-005](./adrs/ADR-005-garantia-at-least-once-e-idempotencia.md), [ADR-007](./adrs/ADR-007-payload-enxuto-em-snapshot-e-filtragem-na-insercao.md)).
6. **Aderência total à codebase:** Reaproveitar `AppError` (códigos `WEBHOOK_*`), `errorMiddleware`, `authenticate`, `requireRole`, `validate`, `paginated`, `Pino` e estrutura de módulos em `src/modules/webhooks/` ([ADR-006](./adrs/ADR-006-reuso-de-padroes-existentes-do-projeto.md)).

---

## 3. Escopo e Exclusões

### Incluído na implementação
- Novas tabelas no MySQL via Prisma migration: `webhooks`, `webhook_outbox`, `webhook_deliveries` e `webhook_dead_letter` (todas com IDs UUID `@db.Char(36)`).
- Novo módulo `src/modules/webhooks/` (`webhook.routes.ts`, `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.schemas.ts`, `webhook.errors.ts`, `webhook.publisher.ts`, `webhook.signer.ts`, `webhook.processor.ts`).
- Novo entry-point `src/worker.ts` e script `npm run worker` em `package.json`.
- Extensão de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) para invocar `publishWebhookEvent(tx, order, fromStatus, toStatus)`.
- Endpoints REST sob `/api/v1/webhooks` (CRUD, rotação de secret, histórico das últimas 100 entregas) e `/api/v1/admin/webhooks/dead-letter/:id/replay` (RBAC `ADMIN` + log de auditoria).
- Testes automatizados de unidade e integração (Vitest + Supertest) seguindo `tests/orders.test.ts`.

### Explicitamente excluído desta fase
- **Inbound webhooks** (recebimento de eventos dos clientes) (`[09:02] Marcos`, `[09:03] Sofia`).
- **Notificações por e-mail** em caso de falhas consecutivas (`[09:37] Larissa`).
- **Dashboard visual / frontend** para gerenciamento de webhooks (`[09:40] Larissa`).
- **Rate limiting de saída por cliente** (ponto em aberto para observação futura, `[09:39] Diego`).
- **Arquivamento/expurgo automático** de linhas entregues após 30 dias (`[09:08] Diego`).
- **Escala multi-worker e garantia de ordering global** (`[09:13] Diego`, `[09:13] Larissa`).
- **Envio de `items` do pedido** no payload do webhook (`[09:43] Diego`).
- **Endurecimento de RBAC por cliente no CRUD** (inicialmente qualquer usuário autenticado, `[09:37] Sofia`).

---

## 4. Modelo de Dados (Prisma / MySQL)

Seguindo as convenções de `prisma/schema.prisma` (UUID em `@db.Char(36)`, `@@map` em snake_case, timestamps `createdAt`/`updatedAt` e enum `OrderStatus` existente):

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  DELIVERED
  FAILED
}

enum WebhookDeliveryOutcome {
  SUCCESS
  FAILURE
}

model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  secret                  String    @db.VarChar(255)
  previousSecret          String?   @db.VarChar(255)
  previousSecretExpiresAt DateTime?
  events                  Json      // Array de OrderStatus assinados, ex: ["SHIPPED", "DELIVERED"]
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer   Customer            @relation(fields: [customerId], references: [id], onDelete: Cascade)
  outbox     WebhookOutbox[]
  deliveries WebhookDelivery[]
  deadLetter WebhookDeadLetter[]

  @@index([customerId, active])
  @@map("webhooks")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36) // Usado como X-Event-Id
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)
  eventType     String              @default("order.status_changed") @db.VarChar(64)
  payload       Json                // Snapshot imutável renderizado na inserção (<= 64KB)
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  lastError     String?             @db.Text
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt
  deliveredAt   DateTime?

  webhook    Webhook           @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  deliveries WebhookDelivery[]

  @@index([status, nextAttemptAt, createdAt])
  @@index([status, createdAt])
  @@index([orderId])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id                 String                 @id @default(uuid()) @db.Char(36)
  webhookId          String                 @db.Char(36)
  outboxId           String                 @db.Char(36)
  attemptNumber      Int
  outcome            WebhookDeliveryOutcome
  requestPayload     Json
  responseStatusCode Int?
  responseBody       String?                @db.Text
  errorCode          String?                @db.VarChar(64)
  errorMessage       String?                @db.Text
  durationMs         Int
  createdAt          DateTime               @default(now())

  webhook Webhook       @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  outbox  WebhookOutbox @relation(fields: [outboxId], references: [id], onDelete: Cascade)

  @@index([webhookId, createdAt])
  @@index([outboxId])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id               String    @id @default(uuid()) @db.Char(36)
  originalEventId  String    @db.Char(36)
  webhookId        String    @db.Char(36)
  orderId          String    @db.Char(36)
  eventType        String    @db.VarChar(64)
  payload          Json
  failureReason    String    @db.Text
  attemptsMade     Int
  failedAt         DateTime  @default(now())
  replayedAt       DateTime?
  replayedByUserId String?   @db.Char(36)

  webhook Webhook @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId, failedAt])
  @@index([originalEventId])
  @@map("webhook_dead_letter")
}
```

> **Nota sobre indexação (`[09:08] Diego`):** Os índices em `(status, createdAt)` e `(status, nextAttemptAt, createdAt)` garantem leitura rápida em batches pequenos sem varredura completa da `webhook_outbox`. O campo `WebhookOutbox.id` (UUID v4) atua diretamente como `event_id` / `X-Event-Id` (`[09:25] Diego`, `[09:51] Larissa`).

---

## 5. Fluxos Detalhados

### 5.1 Fluxo 1 — Criação do Evento na Outbox (Transacional)

Acionado exclusivamente dentro da transação de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`):

```mermaid
sequenceDiagram
  autonumber
  participant C as Client/Operator
  participant OC as OrderController
  participant OS as OrderService.changeStatus
  participant WP as publishWebhookEvent(tx)
  participant DB as MySQL (Prisma tx)

  C->>OC: PATCH /api/v1/orders/:id/status
  OC->>OS: changeStatus(id, input, userId)
  OS->>DB: BEGIN TRANSACTION
  OS->>DB: Valida transição + debita/repõe estoque
  OS->>DB: UPDATE orders (status = to)
  OS->>DB: INSERT order_status_history
  OS->>WP: publishWebhookEvent(tx, order, from, to)
  WP->>DB: SELECT webhooks WHERE customerId = order.customerId AND active = true
  alt Nenhum webhook assina toStatus
    WP-->>OS: retorna 0 eventos inseridos (economiza linha)
  else >= 1 webhook assina toStatus
    WP->>WP: Gera event_id (UUID v4) + monta snapshot JSON enxuto (sem items)
    WP->>WP: Valida Buffer.byteLength(json, 'utf8') <= 65536 (64KB)
    alt Payload > 64KB
      WP-->>OS: throw WebhookPayloadTooLargeError (WEBHOOK_PAYLOAD_TOO_LARGE)
      OS->>DB: ROLLBACK
    else Payload <= 64KB
      WP->>DB: INSERT webhook_outbox (status = PENDING, attempts = 0, nextAttemptAt = NOW())
      WP-->>OS: retorna IDs criados
    end
  end
  OS->>DB: COMMIT
  OS-->>OC: OrderWithRelations
  OC-->>C: 200 OK
```

**Regras de implementação de `publishWebhookEvent(tx, order, fromStatus, toStatus)`:**
1. Recebe `tx: Prisma.TransactionClient` e o objeto `order` já carregado na transação (`id`, `orderNumber`, `customerId`, `totalCents`, `subtotalCents`, `discountCents`).
2. Consulta webhooks ativos do `order.customerId` via `tx.webhook.findMany({ where: { customerId: order.customerId, active: true } })`.
3. Filtra em memória os registros cujo array `events` contém `toStatus` (`[09:33] Marcos`, `[09:34] Bruno`). Se a lista filtrada estiver vazia, retorna imediatamente sem inserir nada na `webhook_outbox`.
4. Para cada webhook correspondente, gera `eventId = uuidv4()` e constrói o snapshot JSON com `timestamp = new Date().toISOString()`.
5. Verifica o tamanho em bytes UTF-8 do JSON serializado: se ultrapassar `65536` bytes (64 KB), lança `WebhookPayloadTooLargeError` (`WEBHOOK_PAYLOAD_TOO_LARGE`), abortando a operação sem truncar (`[09:23] Sofia`, `[09:24] Diego`).
6. Insere o registro em `tx.webhookOutbox.create(...)` com `id: eventId`, `status: 'PENDING'`, `attempts: 0`, `nextAttemptAt: new Date()`. Se o insert falhar, a exceção propaga e o Prisma faz rollback de toda a mudança de status (`[09:40] Bruno`, `[09:41] Diego`).

### 5.2 Fluxo 2 — Processamento pelo Worker (Polling 2s)

O processo `src/worker.ts` instancia um `PrismaClient` próprio via `createPrismaClient()` (`src/config/database.ts`) e executa o loop de polling a cada **2.000 ms** (`POLL_INTERVAL_MS`, padrão `2000`):

```mermaid
flowchart TD
  Start["Tick a cada 2s (single-worker)"] --> Query["SELECT batch (ex: take = 20)<br/>WHERE status = PENDING AND nextAttemptAt <= NOW()<br/>ORDER BY createdAt ASC"]
  Query --> Empty{"Batch vazio?"}
  Empty -->|Sim| Sleep["Aguarda 2s (ou encerra se shuttingDown)"]
  Empty -->|Não| Loop["Para cada evento do batch (em ordem de createdAt)"]
  Loop --> MarkProc["UPDATE webhook_outbox SET status = PROCESSING"]
  MarkProc --> CheckActive{"Webhook ativo e com secret?"}
  CheckActive -->|Inativo/removido| FailPermanent["Move para DLQ (WEBHOOK_INACTIVE)"]
  CheckActive -->|Ativo| Sign["Serializa snapshot + gera HMAC-SHA256<br/>(inclui previousSecret se dentro de 24h)"]
  Sign --> Send["HTTP POST (fetch + AbortController 10s)<br/>Headers: X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id"]
  Send --> CheckResp{"Status HTTP 2xx?"}
  CheckResp -->|Sim| Delivered["INSERT webhook_deliveries (SUCCESS)<br/>UPDATE webhook_outbox SET status = DELIVERED, deliveredAt = NOW()"]
  CheckResp -->|Não / Timeout 10s / Erro de rede| RecordFail["INSERT webhook_deliveries (FAILURE)"]
  RecordFail --> CheckRetry{"attempts < 5?"}
  CheckRetry -->|Sim| Backoff["attempts += 1<br/>nextAttemptAt = NOW() + BACKOFF[attempts-1]<br/>UPDATE status = PENDING"]
  CheckRetry -->|Não| MoveDLQ["Transação:<br/>INSERT webhook_dead_letter (payload, motivo, timestamp)<br/>UPDATE webhook_outbox SET status = FAILED"]
  Delivered --> Next["Próximo evento do batch"]
  Backoff --> Next
  MoveDLQ --> Next
  FailPermanent --> Next
```

**Observação sobre ordering (`[09:12] Diego`, `[09:13] Larissa`):** Como o worker roda em instância única e consome ordenado por `createdAt ASC`, eventos sequenciais de um mesmo pedido (ex.: `PAID` → `PROCESSING` → `SHIPPED`) são despachados em ordem. Caso haja falha em um evento e ele entre em backoff (`nextAttemptAt` futuro), eventos posteriores do mesmo pedido não ficam bloqueados indefinidamente, pois não há garantia de ordering global.

### 5.3 Fluxo 3 — Retry, Backoff Exponencial e Movimentação para DLQ

Tabela de progressão definida em `[09:17] Diego` e `[09:17] Larissa`:

| Tentativa | Tipo | Delay antes do disparo | Tempo acumulado aproximado desde a falha inicial | Ação em caso de nova falha |
| --- | --- | --- | --- | --- |
| **0 (Inicial)** | Envio inicial | Imediato (próximo tick <= 2s) | 0 min | Agenda Retry 1 (`+1m`), `attempts = 1` |
| **1** | Retry 1 | **1 minuto** (60s) | 1 min | Agenda Retry 2 (`+5m`), `attempts = 2` |
| **2** | Retry 2 | **5 minutos** (300s) | 6 min | Agenda Retry 3 (`+30m`), `attempts = 3` |
| **3** | Retry 3 | **30 minutos** (1.800s) | 36 min | Agenda Retry 4 (`+2h`), `attempts = 4` |
| **4** | Retry 4 | **2 horas** (7.200s) | 2h 36min | Agenda Retry 5 (`+12h`), `attempts = 5` |
| **5** | Retry 5 (última) | **12 horas** (43.200s) | **14h 36min (~15h)** | Move para `webhook_dead_letter`, `status = FAILED` |

### 5.4 Fluxo 4 — Replay Manual de DLQ (`ADMIN`)

1. Usuário autenticado com JWT contendo `role: 'ADMIN'` envia `POST /api/v1/admin/webhooks/dead-letter/:id/replay`.
2. Middlewares `authenticate` e `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`) validam o token e a permissão; qualquer `OPERATOR` recebe `403 FORBIDDEN`.
3. O `WebhookService.replayDeadLetter(deadLetterId, adminUser)` abre uma transação Prisma:
   - Busca o registro em `webhook_dead_letter` (se não existir → `404 WEBHOOK_DLQ_NOT_FOUND`).
   - Verifica se o registro já foi reprocessado (`replayedAt !== null` → `409 WEBHOOK_DLQ_ALREADY_REPLAYED`).
   - Verifica se o webhook de destino ainda existe e está `active: true` (se inativo → `409 WEBHOOK_INACTIVE`).
   - Re-insere/atualiza o evento na `webhook_outbox` preservando o **mesmo `originalEventId` (`X-Event-Id`)** e o mesmo snapshot de `payload`, com `status = PENDING`, `attempts = 0` e `nextAttemptAt = NOW()` (garantindo idempotência no cliente conforme [ADR-005](./adrs/ADR-005-garantia-at-least-once-e-idempotencia.md)).
   - Atualiza `webhook_dead_letter` preenchendo `replayedAt = NOW()` e `replayedByUserId = adminUser.id`.
4. Registra log estruturado de auditoria no Pino contendo `action: 'webhook_dlq_replay'`, `adminUserId`, `adminEmail`, `deadLetterId`, `eventId`, `webhookId` e `requestId` (`[09:36] Sofia`).

---

## 6. Contratos Públicos

Todos os endpoints REST são montados sob o prefixo `/api/v1` definido em `src/app.ts` e exigem header `Authorization: Bearer <jwt>` (`src/middlewares/auth.middleware.ts`).

### 6.1 `POST /api/v1/webhooks` — Cadastrar Webhook

- **Autenticação / RBAC:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`) (`[09:36] Marcos`, `[09:37] Sofia`).
- **Semântica:** Cria uma configuração de webhook outbound para o `customerId` informado, valida URL HTTPS e eventos, gera secret aleatória de 32 bytes (hex/base64url com prefixo `whsec_`, validada na revisão de segurança da Sofia) e retorna a secret **somente nesta resposta**.

**Request Headers:**
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "customerId": "7a1d2c3e-4b5a-4f6e-8c9d-0e1f2a3b4c5d",
  "url": "https://api.atlascomercial.com.br/webhooks/oms",
  "events": ["PAID", "PROCESSING", "SHIPPED", "DELIVERED", "CANCELLED"]
}
```

**Response `201 Created`:**
```json
{
  "id": "b8c4e7f1-2d9a-4e3b-9a1c-5f6e7d8c9b0a",
  "customerId": "7a1d2c3e-4b5a-4f6e-8c9d-0e1f2a3b4c5d",
  "url": "https://api.atlascomercial.com.br/webhooks/oms",
  "secret": "whsec_9f8e7d6c5b4a3f2e1d0c9b8a7f6e5d4c3b2a1f0e9d8c7b6a5f4e3d2c1b0a9f8e",
  "events": ["PAID", "PROCESSING", "SHIPPED", "DELIVERED", "CANCELLED"],
  "active": true,
  "createdAt": "2026-12-17T12:00:00.000Z",
  "updatedAt": "2026-12-17T12:00:00.000Z"
}
```

**Status Codes:** `201 Created`, `400 Bad Request` (`WEBHOOK_INVALID_URL`, `WEBHOOK_INVALID_EVENTS`, `VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_CUSTOMER_NOT_FOUND`).

---

### 6.2 `GET /api/v1/webhooks` — Listar Webhooks de um Cliente

- **Autenticação / RBAC:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`).
- **Semântica:** Lista os webhooks cadastrados usando o formato `PaginatedResponse<T>` de `src/shared/http/response.ts`. **Nunca expõe `secret` nem `previousSecret`**.
- **Query Params:** `customerId` (UUID, opcional ou obrigatório conforme filtro), `active` (boolean, opcional), `page` (default `1`), `pageSize` (default `20`, max `100`).

**Request:**
```http
GET /api/v1/webhooks?customerId=7a1d2c3e-4b5a-4f6e-8c9d-0e1f2a3b4c5d&page=1&pageSize=20
Authorization: Bearer <jwt_token>
```

**Response `200 OK`:**
```json
{
  "data": [
    {
      "id": "b8c4e7f1-2d9a-4e3b-9a1c-5f6e7d8c9b0a",
      "customerId": "7a1d2c3e-4b5a-4f6e-8c9d-0e1f2a3b4c5d",
      "url": "https://api.atlascomercial.com.br/webhooks/oms",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "secretRotationActive": false,
      "createdAt": "2026-12-17T12:00:00.000Z",
      "updatedAt": "2026-12-17T12:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

**Status Codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`.

---

### 6.3 `PATCH /api/v1/webhooks/:id` — Editar Webhook

- **Autenticação / RBAC:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`).
- **Semântica:** Atualiza parcialmente `url` (validada para HTTPS), `events` (ao menos 1 `OrderStatus` válido) e/ou `active` (`boolean`). Não altera `secret`.

**Request Body:**
```json
{
  "url": "https://api.atlascomercial.com.br/v2/webhooks/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response `200 OK`:**
```json
{
  "id": "b8c4e7f1-2d9a-4e3b-9a1c-5f6e7d8c9b0a",
  "customerId": "7a1d2c3e-4b5a-4f6e-8c9d-0e1f2a3b4c5d",
  "url": "https://api.atlascomercial.com.br/v2/webhooks/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secretRotationActive": false,
  "createdAt": "2026-12-17T12:00:00.000Z",
  "updatedAt": "2026-12-17T12:15:00.000Z"
}
```

**Status Codes:** `200 OK`, `400 Bad Request` (`WEBHOOK_INVALID_URL`, `WEBHOOK_INVALID_EVENTS`, `VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 6.4 `DELETE /api/v1/webhooks/:id` — Remover Webhook

- **Autenticação / RBAC:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`).
- **Semântica:** Remove o registro de webhook pelo ID (UUID). Retorna corpo vazio conforme padrão de `DELETE /api/v1/orders/:id` (`src/modules/orders/order.controller.ts`).

**Request:**
```http
DELETE /api/v1/webhooks/b8c4e7f1-2d9a-4e3b-9a1c-5f6e7d8c9b0a
Authorization: Bearer <jwt_token>
```

**Response:** `204 No Content` (corpo vazio).

**Status Codes:** `204 No Content`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 6.5 `POST /api/v1/webhooks/:id/rotate-secret` — Rotacionar Secret (Grace Period 24h)

- **Autenticação / RBAC:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`).
- **Semântica:** Move a `secret` atual para `previousSecret`, define `previousSecretExpiresAt = NOW() + 24 horas`, gera nova `secret` criptograficamente segura e retorna a nova secret com a data de expiração da anterior (`[09:21] Sofia`, `[09:22] Sofia`).

**Request:**
```http
POST /api/v1/webhooks/b8c4e7f1-2d9a-4e3b-9a1c-5f6e7d8c9b0a/rotate-secret
Authorization: Bearer <jwt_token>
```

**Response `200 OK`:**
```json
{
  "id": "b8c4e7f1-2d9a-4e3b-9a1c-5f6e7d8c9b0a",
  "secret": "whsec_1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b",
  "previousSecretExpiresAt": "2026-12-18T12:30:00.000Z",
  "rotatedAt": "2026-12-17T12:30:00.000Z"
}
```

**Status Codes:** `200 OK`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`), `409 Conflict` (`WEBHOOK_INACTIVE`).

---

### 6.6 `GET /api/v1/webhooks/:id/deliveries` — Histórico de Entregas

- **Autenticação / RBAC:** Qualquer usuário autenticado (`ADMIN` ou `OPERATOR`).
- **Semântica:** Retorna os registros de tentativa de entrega ordenados do mais recente para o mais antigo, limitado aos **últimos 100 envios** (`take <= 100`), contendo status sucesso/falha, payload enviado, status/corpo de resposta e tempo de resposta em milissegundos (`[09:34] Marcos`).

**Request:**
```http
GET /api/v1/webhooks/b8c4e7f1-2d9a-4e3b-9a1c-5f6e7d8c9b0a/deliveries?limit=100
Authorization: Bearer <jwt_token>
```

**Response `200 OK`:**
```json
{
  "data": [
    {
      "id": "d4e5f6a7-8b9c-4d0e-a1b2-c3d4e5f6a7b8",
      "eventId": "f1e2d3c4-b5a6-4789-8012-3456789abcde",
      "attemptNumber": 1,
      "outcome": "SUCCESS",
      "payload": {
        "event_id": "f1e2d3c4-b5a6-4789-8012-3456789abcde",
        "event_type": "order.status_changed",
        "timestamp": "2026-12-17T12:05:00.123Z",
        "order_id": "2c3d4e5f-6a7b-4890-9123-456789abcdef",
        "order_number": "ORD-000042",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "7a1d2c3e-4b5a-4f6e-8c9d-0e1f2a3b4c5d",
        "total_cents": 149000
      },
      "responseStatusCode": 200,
      "responseBody": "{\"received\":true}",
      "durationMs": 184,
      "createdAt": "2026-12-17T12:05:01.410Z"
    }
  ],
  "total": 1
}
```

**Status Codes:** `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

---

### 6.7 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — Replay Manual de DLQ

- **Autenticação / RBAC:** Exclusivo para usuários com role **`ADMIN`** via `requireRole('ADMIN')` (`[09:36] Sofia`, `[09:36] Larissa`).
- **Semântica:** Recoloca o evento da tabela `webhook_dead_letter` na `webhook_outbox` com status `PENDING` (preservando o `event_id` original) e registra log de auditoria com o identificador do administrador (`[09:18] Diego`, `[09:36] Sofia`).

**Request:**
```http
POST /api/v1/admin/webhooks/dead-letter/9a8b7c6d-5e4f-4321-9876-543210fedcba/replay
Authorization: Bearer <admin_jwt_token>
```

**Response `200 OK`:**
```json
{
  "deadLetterId": "9a8b7c6d-5e4f-4321-9876-543210fedcba",
  "eventId": "f1e2d3c4-b5a6-4789-8012-3456789abcde",
  "webhookId": "b8c4e7f1-2d9a-4e3b-9a1c-5f6e7d8c9b0a",
  "status": "PENDING",
  "replayedBy": "11111111-2222-4333-8444-555555555555",
  "replayedAt": "2026-12-17T14:00:00.000Z"
}
```

**Status Codes:** `200 OK`, `401 Unauthorized`, `403 Forbidden` (`FORBIDDEN`), `404 Not Found` (`WEBHOOK_DLQ_NOT_FOUND`), `409 Conflict` (`WEBHOOK_DLQ_ALREADY_REPLAYED`, `WEBHOOK_INACTIVE`).

---

### 6.8 Contrato Outbound (OMS Worker → Endpoint do Cliente)

**Método e destino:** `POST <webhook.url>` (HTTPS obrigatório, timeout 10s).

**Headers enviados (`[09:44] Diego`, `[09:44] Sofia`):**

| Header | Exemplo | Descrição |
| --- | --- | --- |
| `Content-Type` | `application/json` | Formato do corpo da requisição |
| `X-Event-Id` | `f1e2d3c4-b5a6-4789-8012-3456789abcde` | UUID único do evento; constante entre retries e replays para deduplicação no cliente |
| `X-Webhook-Id` | `b8c4e7f1-2d9a-4e3b-9a1c-5f6e7d8c9b0a` | UUID do cadastro de webhook que originou o disparo |
| `X-Timestamp` | `2026-12-17T12:05:01.200Z` | Timestamp ISO 8601 do momento do envio (permite mitigação de replay attack no cliente) |
| `X-Signature` | `sha256=<hex_atual>` *(ou `sha256=<hex_atual>,sha256=<hex_anterior>` durante grace period de 24h)* | Assinatura `HMAC-SHA256(secret, rawBody)` sobre o corpo JSON serializado |

> **Nota sobre assinatura em rotação (`[09:21] Sofia`, `[09:46] Sofia`):** Durante o grace period de 24h (`previousSecretExpiresAt > now`), o `webhook.signer.ts` gera assinaturas com `secret` e `previousSecret` separadas por vírgula no header `X-Signature`, permitindo validação transparente tanto por clientes ainda na chave antiga quanto pelos já migrados para a nova. O formato exato do header será validado na revisão de segurança de 2 dias úteis da Sofia.

**Payload JSON (Snapshot enxuto, sem `items`, máximo 64 KB — `[09:43] Diego`, `[09:52] Larissa`):**
```json
{
  "event_id": "f1e2d3c4-b5a6-4789-8012-3456789abcde",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-17T12:05:00.123Z",
  "order_id": "2c3d4e5f-6a7b-4890-9123-456789abcdef",
  "order_number": "ORD-000042",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "7a1d2c3e-4b5a-4f6e-8c9d-0e1f2a3b4c5d",
  "total_cents": 149000
}
```

**Critério de sucesso:** Resposta HTTP com status `2xx` (`200`–`299`) recebida dentro de 10 segundos. Qualquer status `3xx`/`4xx`/`5xx`, erro de conexão/DNS/TLS ou timeout aciona a política de retry.

---

## 7. Matriz de Erros Previstos (`WEBHOOK_*`)

Todas as exceções estendem `AppError` (`src/shared/errors/app-error.ts`) ou subclasses de `src/shared/errors/http-errors.ts` e seguem o prefixo obrigatório `WEBHOOK_` (`[09:28] Bruno`, `[09:29] Larissa`):

| Código (`errorCode`) | HTTP Status | Classe Base | Cenário de Ocorrência | Tratamento / Ação Esperada |
| --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | `404` | `AppError` | ID de webhook inexistente em `PATCH`, `DELETE`, `rotate-secret` ou `deliveries` | Retornado pelo `errorMiddleware` no envelope padrão `{ error: { code, message } }` |
| `WEBHOOK_INVALID_URL` | `400` | `BadRequestError` | URL malformada ou utilizando esquema `http://` em vez de `https://` (`[09:23] Sofia`) | Rejeitado na validação Zod / domínio com indicação do campo `url` |
| `WEBHOOK_INVALID_EVENTS` | `400` | `BadRequestError` | Array `events` vazio ou contendo valor fora de `OrderStatus` | Rejeitado no cadastro/edição exigindo ao menos 1 status válido |
| `WEBHOOK_SECRET_REQUIRED` | `400` / `500` | `AppError` | Tentativa de assinar ou operar webhook sem secret válida configurada (`[09:28] Bruno`) | Impede disparo sem assinatura HMAC e registra erro estruturado no Pino |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | `404` | `AppError` | `customerId` informado no `POST /api/v1/webhooks` não existe em `customers` | Rejeita cadastro para evitar webhooks órfãos |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | `422` | `UnprocessableEntityError` | Snapshot JSON serializado excede 64 KB (`65536` bytes) (`[09:23] Sofia`, `[09:24] Diego`) | Falha explícita sem truncar payload; gera rollback da publicação |
| `WEBHOOK_DLQ_NOT_FOUND` | `404` | `AppError` | ID informado no replay manual não existe em `webhook_dead_letter` | Retorna `404` ao administrador |
| `WEBHOOK_DLQ_ALREADY_REPLAYED` | `409` | `ConflictError` | Evento da DLQ já foi reprocessado anteriormente | Evita re-enfileiramento acidental duplicado |
| `WEBHOOK_INACTIVE` | `409` | `ConflictError` | Tentativa de rotacionar secret ou dar replay em DLQ cujo webhook está `active: false` | Bloqueia operação até que o webhook seja reativado |
| `WEBHOOK_DELIVERY_TIMEOUT` | *(worker)* | Interno / Registro | Endpoint externo não respondeu dentro do timeout de 10 segundos (`[09:42] Diego`) | Persiste em `webhook_deliveries` e agenda próximo retry (ou DLQ após 5 tentativas) |
| `WEBHOOK_DELIVERY_FAILED` | *(worker)* | Interno / Registro | Endpoint externo retornou status não-2xx ou erro de rede/TLS | Persiste em `webhook_deliveries` (status + snippet de resposta) e agenda retry/DLQ |

---

## 8. Estratégias de Resiliência

1. **Timeout estrito por disparo (10s):** Cada chamada `fetch()` no worker usa `AbortController` com `setTimeout(..., 10_000)` (`[09:42] Diego`).
2. **Retry com backoff exponencial fixo:** Vetor `[60_000, 300_000, 1_800_000, 7_200_000, 43_200_000]` ms (`1m`, `5m`, `30m`, `2h`, `12h`), totalizando 5 retries em ~15h (`[09:17] Diego`).
3. **Isolamento via DLQ:** Após a 5ª falha de retry, o evento é movido transacionalmente para `webhook_dead_letter`, preservando payload, motivo e timestamp sem poluir o polling da outbox (`[09:18] Diego`).
4. **Recuperação de eventos presos em `PROCESSING`:** Em caso de crash abrupto do processo worker enquanto um registro estava em `PROCESSING`, na inicialização do worker (ou via critério de staleness > 60s), registros `PROCESSING` antigos são devolvidos a `PENDING` para respeitar `at-least-once`.
5. **Graceful shutdown no `src/worker.ts`:** Espelhando `src/server.ts`, escutar `SIGINT` e `SIGTERM`, interromper o agendamento de novos ticks, aguardar a conclusão do evento em andamento e executar `await prisma.$disconnect()` antes de `process.exit(0)`.
6. **Limitação de resposta armazenada:** Truncar `responseBody` salvo em `webhook_deliveries` (ex.: primeiros 2 KB) para evitar que um endpoint externo malcomportado infle o MySQL ao retornar páginas HTML extensas.

---

## 9. Observabilidade (Métricas, Logs e Tracing)

### 9.1 Logs Estruturados (Pino)
Reaproveita `createLogger()` / `logger` de `src/shared/logger/index.ts` com `service: 'order-management-worker'` (no worker) e `service: 'order-management-api'` (na API):
- **Redação obrigatória de segredos:** Adicionar `'*.secret'`, `'*.previousSecret'`, `'req.headers["x-signature"]'` ao array `redactPaths` em `src/shared/logger/index.ts` para impedir vazamento de secrets em logs (lição citada em `[09:22] Diego`).
- **Eventos de log padronizados:**
  - `webhook_event_enqueued` (`orderId`, `webhookId`, `eventId`, `fromStatus`, `toStatus`)
  - `webhook_delivery_succeeded` (`eventId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `durationMs`)
  - `webhook_delivery_failed` (`eventId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `errorCode`, `durationMs`, `nextAttemptAt`)
  - `webhook_moved_to_dlq` (`eventId`, `webhookId`, `orderId`, `deadLetterId`, `failureReason`)
  - `webhook_dlq_replay` *(auditoria — `[09:36] Sofia`)* (`adminUserId`, `adminEmail`, `deadLetterId`, `eventId`, `webhookId`, `requestId`)
  - `webhook_secret_rotated` (`webhookId`, `userId`, `previousSecretExpiresAt`, `requestId`)

### 9.2 Métricas
Expor e/ou emitir métricas estruturadas (via logs métricos / instrumentação pronta para Prometheus/OpenTelemetry):
- `webhook_outbox_pending_count` (gauge): total de eventos pendentes na `webhook_outbox`.
- `webhook_outbox_lag_seconds` (gauge/histogram): idade do evento pendente mais antigo (monitoramento direto do SLA de < 10s).
- `webhook_delivery_total` (counter, labels: `outcome=success|failure`, `status_class=2xx|4xx|5xx|timeout|network`): taxa de sucesso/falha por tentativa.
- `webhook_delivery_duration_ms` (histogram): latência das chamadas HTTP outbound (monitoramento próximo ao timeout de 10s).
- `webhook_retry_total` (counter, label: `attempt=1..5`): volume de retentativas por estágio de backoff.
- `webhook_dlq_total` (counter / gauge): volume de eventos movidos para `webhook_dead_letter` e pendentes de replay.

### 9.3 Tracing e Correlação
- **Correlação ponta a ponta:** Propagar `requestId` (gerado por `src/middlewares/request-logger.middleware.ts`) nos logs de criação/mudança de status e replay administrativo, e vincular todo o ciclo de vida assíncrono pelos identificadores imutáveis `eventId` (`X-Event-Id`), `orderId` e `webhookId`.
- **Spans recomendados (OpenTelemetry-ready):**
  1. `orders.changeStatus` → span filho `webhooks.publishEvent` (latência de consulta de assinantes + insert na outbox);
  2. `webhooks.worker.pollBatch` → span filho `webhooks.worker.deliver` por evento (assinatura HMAC + HTTP POST externo + persistência do resultado).

---

## 10. Integração com o Sistema Existente

Esta seção mapeia os pontos exatos de integração com os arquivos reais do repositório base:

1. **`prisma/schema.prisma`**
   - Adicionar os enums `WebhookOutboxStatus` e `WebhookDeliveryOutcome` e os modelos `Webhook`, `WebhookOutbox`, `WebhookDelivery` e `WebhookDeadLetter` usando `@id @default(uuid()) @db.Char(36)` (padrão já adotado em `User`, `Customer`, `Product`, `Order`, `OrderItem` e `OrderStatusHistory`).
   - Adicionar a relação inversa `webhooks Webhook[]` no model `Customer` (linhas 40–54).

2. **`src/modules/orders/order.service.ts`**
   - No método `changeStatus(id, input, userId)` (linhas 126–179), dentro do bloco `this.prisma.$transaction(async (tx) => { ... })`, logo após `await tx.orderStatusHistory.create(...)` (linhas 159–167) e antes do retorno, invocar `await publishWebhookEvent(tx, order, from, to)` (`[09:40] Bruno`, `[09:41] Bruno`, `[09:41] Diego`).
   - Não injetar `WebhookRepository` no construtor de `OrderService`: a função dedicada recebe o `TxClient` (`Prisma.TransactionClient`, já tipado na linha 24) garantindo rollback atômico caso a inserção na outbox falhe.

3. **`src/modules/orders/order.status.ts`**
   - Reutilizar a definição de transições e o enum `OrderStatus` do Prisma (`PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`) como fonte única de verdade para o schema Zod de validação do array `events` em `src/modules/webhooks/webhook.schemas.ts`.

4. **`src/app.ts` e `src/routes/index.ts`**
   - Em `src/app.ts` (`buildControllers`, linhas 26–53): instanciar `WebhookRepository`, `WebhookService` e `WebhookController` recebendo `prisma`, seguindo exatamente o padrão de `OrderController` / `CustomerController`.
   - Em `src/routes/index.ts` (`Controllers` e `buildApiRouter`, linhas 13–31): registrar `webhooks: WebhookController` e montar as rotas `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))` e `router.use('/admin/webhooks', buildAdminWebhookRouter(controllers.webhooks))` sob `/api/v1`.

5. **`src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` e `src/shared/errors/index.ts`**
   - Criar classes de erro de domínio em `src/modules/webhooks/webhook.errors.ts` (ou exportadas via `src/shared/errors/index.ts`) estendendo `AppError` / `BadRequestError` / `ConflictError` / `UnprocessableEntityError` com prefixo `WEBHOOK_` — espelhando `InvalidStatusTransitionError` e `InsufficientStockError` (`src/shared/errors/http-errors.ts`, linhas 45–63).

6. **`src/middlewares/error.middleware.ts`**
   - Nenhuma alteração estrutural necessária (`[09:29] Bruno`): qualquer erro `WEBHOOK_*` que estenda `AppError`, bem como falhas de validação Zod (`VALIDATION_ERROR`) e erros Prisma (`P2002`, `P2025`), será automaticamente serializado no formato `{ error: { code, message, details } }` pelas linhas 14–55.

7. **`src/middlewares/auth.middleware.ts` e `src/middlewares/validate.middleware.ts`**
   - Nas rotas CRUD e histórico (`/api/v1/webhooks/*`): aplicar `authenticate` e `validate({ params, query, body })` igual a `src/modules/orders/order.routes.ts`.
   - Na rota administrativa (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`): aplicar `authenticate` seguido de `requireRole('ADMIN')`, espelhando `src/modules/users/user.routes.ts` (linhas 12–18) (`[09:36] Larissa`).

8. **`src/shared/logger/index.ts`**
   - Reaproveitar `createLogger()` e `logger` tanto na API quanto no worker (`[09:29] Bruno`), adicionando os caminhos de segredos de webhook em `redactPaths` (linhas 4–11) para mascaramento automático como `[REDACTED]`.

9. **`src/shared/http/response.ts`**
   - Reaproveitar `paginated(items, page, pageSize, total)` e `PaginatedResponse<T>` no endpoint `GET /api/v1/webhooks` para manter consistência com `OrderService.list`.

10. **`src/server.ts`, `src/config/database.ts`, `src/config/env.ts` e `package.json`**
    - Espelhar o padrão de bootstrap e graceful shutdown (`SIGINT`/`SIGTERM` + `prisma.$disconnect()`) de `src/server.ts` no novo arquivo `src/worker.ts`.
    - Usar `createPrismaClient()` de `src/config/database.ts` no processo worker (`[09:30] Bruno`).
    - Adicionar variáveis opcionais com defaults seguros em `src/config/env.ts` (ex.: `WEBHOOK_POLL_INTERVAL_MS` default `2000`, `WEBHOOK_HTTP_TIMEOUT_MS` default `10000`, `WEBHOOK_BATCH_SIZE` default `20`).
    - Adicionar scripts `"worker:dev": "tsx watch --env-file=.env src/worker.ts"` e `"worker": "node --env-file=.env dist/worker.js"` em `package.json` (`[09:11] Larissa`).

---

## 11. Dependências e Compatibilidade

- **Runtime e APIs nativas:** Node.js `>= 20` (`package.json`) já provê `fetch()` nativo (Undici), `AbortController` e `node:crypto` (`createHmac('sha256', ...)`, `randomBytes(32)`, `timingSafeEqual`) — **zero novas dependências npm obrigatórias**.
- **Pacotes já presentes em `package.json`:** `@prisma/client` `5.22.0`, `zod` `3.23.8`, `pino` `9.5.0`, `uuid` `11.0.3`, `express` `4.21.1`, `vitest` `2.1.4`, `supertest` `7.0.0`.
- **Compatibilidade retroativa:**
  - Todos os endpoints existentes (`/api/v1/auth`, `/users`, `/customers`, `/products`, `/orders`) mantêm exatamente o mesmo contrato HTTP.
  - Clientes sem webhooks cadastrados não sofrem impacto funcional em `PATCH /api/v1/orders/:id/status` (a consulta por webhooks ativos retorna lista vazia e nenhuma linha é gravada na outbox).
  - A migration Prisma é estritamente aditiva (novas tabelas e relação inversa), sem alterar colunas existentes.

---

## 12. Critérios de Aceite Técnicos

- [ ] Mudança de status em `OrderService.changeStatus` grava evento na `webhook_outbox` dentro da mesma transação SQL; em caso de falha na inserção da outbox, a mudança de status e o ajuste de estoque sofrem rollback.
- [ ] Nenhum evento é inserido na `webhook_outbox` quando o cliente não possui webhook ativo inscrito no `toStatus`.
- [ ] O payload gravado é um snapshot imutável sem `items`, respeitando o limite de 64 KB (lançando `WEBHOOK_PAYLOAD_TOO_LARGE` se exceder).
- [ ] O worker roda em processo separado (`npm run worker`), com `PrismaClient` próprio e polling a cada 2 segundos, entregando eventos normais em menos de 10 segundos.
- [ ] Todas as requisições outbound enviam `Content-Type: application/json`, `X-Event-Id`, `X-Signature` (HMAC-SHA256), `X-Timestamp` e `X-Webhook-Id` exclusivamente para URLs `https://`.
- [ ] Rotação de secret mantém a secret antiga válida por exatamente 24 horas em paralelo e expira automaticamente após esse período.
- [ ] Falhas HTTP não-2xx ou timeouts de 10s acionam exatamente 5 retries com backoff `1m / 5m / 30m / 2h / 12h` e, após esgotamento, persistem o registro em `webhook_dead_letter`.
- [ ] `GET /api/v1/webhooks/:id/deliveries` retorna até os últimos 100 envios com status, payload, resposta e `durationMs`, sem expor secrets.
- [ ] `POST /api/v1/admin/webhooks/dead-letter/:id/replay` bloqueia usuários `OPERATOR` com `403`, permite `ADMIN`, recoloca o evento como `PENDING` mantendo `X-Event-Id` e registra log de auditoria com `adminUserId`.
- [ ] Todos os erros de domínio utilizam códigos `WEBHOOK_*` via `AppError`, nenhuma secret aparece nos logs Pino e a implementação foi aprovada na revisão de segurança de 2 dias úteis da Sofia.

---

## 13. Riscos e Mitigação

| Risco | Impacto | Mitigação Técnica |
| --- | --- | --- |
| **Aumento de latência na transação de `changeStatus`** | Médio — consulta extra na tabela `webhooks` e insert na `webhook_outbox` dentro da transação de pedidos | Índice composto `(customer_id, active)` em `webhooks`; filtragem na inserção evita escritas desnecessárias; payload enxuto sem join de `items` |
| **Crescimento ilimitado de `webhook_outbox` e `webhook_deliveries`** | Alto no médio prazo — degradação de disco e índices no MySQL sem expurgo automático nesta fase | Índices dedicados em `(status, next_attempt_at, created_at)` e `(webhook_id, created_at)`; truncamento de `responseBody`; agendar job de arquivamento pós-30 dias na fase seguinte (`[09:08] Diego`) |
| **Worker travado em endpoints lentos bloqueando o batch** | Médio — aumento do lag acima de 10s no modo single-worker | Timeout rígido de 10s via `AbortController` (`[09:42] Diego`); lotes pequenos e alertas sobre `webhook_outbox_lag_seconds` |
| **Falha criptográfica na geração de secret ou validação HMAC** | Crítico — comprometimento de autenticidade dos webhooks | Uso exclusivo de `node:crypto` (`randomBytes`, `createHmac('sha256')`), redação no Pino e revisão obrigatória de 2 dias úteis pela Sofia antes do deploy (`[09:46] Sofia`) |
| **Rajada de eventos de um cliente sobrecarregar seu endpoint** | Médio — falhas temporárias em cascata gerando retries | Sem rate limiting nesta fase por decisão explícita (`[09:39] Diego`); monitorar taxa de erro por `webhookId` via métricas para acionar fase futura caso necessário |
