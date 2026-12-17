# ADR-006: Reuso dos Padrões Arquiteturais, de Erros, Validação e Logging Existentes

- **Status:** Aceita
- **Data:** 2026-12-17
- **Decisores:** Bruno (Engenheiro Pleno de Pedidos), Larissa (Tech Lead), Diego (Engenheiro Sênior de Plataforma), Sofia (Engenheira de Segurança)
- **Origem na reunião:** `[09:27] Larissa` – `[09:30] Larissa`, `[09:36] Larissa`, `[09:41] Bruno` – `[09:41] Diego`, `[09:51] Larissa`

## Contexto

A codebase do OMS possui convenções consistentes e bem estabelecidas em TypeScript + Express + Prisma:
- Estrutura modular por domínio em `src/modules/<domínio>/` contendo `*.controller.ts`, `*.service.ts`, `*.repository.ts`, `*.routes.ts` e `*.schemas.ts` (observada em `users`, `customers`, `products` e `orders`), com wiring centralizado em `src/app.ts` (`buildControllers`) e `src/routes/index.ts` (`buildApiRouter`).
- Hierarquia de erros baseada em `AppError` (`src/shared/errors/app-error.ts`) e subclasses específicas em `src/shared/errors/http-errors.ts` (como `InsufficientStockError` com código `INSUFFICIENT_STOCK` e `InvalidStatusTransitionError` com código `INVALID_STATUS_TRANSITION`), tratadas centralmente pelo `errorMiddleware` em `src/middlewares/error.middleware.ts`.
- Validação declarativa via Zod e middleware `validate` (`src/middlewares/validate.middleware.ts`), autenticação/autorização via `authenticate` e `requireRole` (`src/middlewares/auth.middleware.ts`), paginação padronizada via `paginated()` (`src/shared/http/response.ts`) e logging estruturado com Pino em `src/shared/logger/index.ts`.

Introduzir uma arquitetura paralela, nova biblioteca de log ou novo esquema de erros para webhooks aumentaria a carga cognitiva de manutenção para um time pequeno.

## Decisão

O módulo de webhooks será construído com **reuso máximo dos padrões e componentes já existentes** no repositório:

1. **Módulo padrão em `src/modules/webhooks/`:** Seguir exatamente a estrutura de `controller`, `service`, `repository`, `routes` e `schemas`, somada ao arquivo de processamento do worker (`webhook.worker.ts` ou `webhook.processor.ts`) consumido pelo novo entry-point `src/worker.ts` (`[09:27] Bruno`, `[09:28] Bruno`).
2. **Hierarquia de erros e prefixo `WEBHOOK_`:** Todas as exceções de domínio do módulo estenderão `AppError` (ou suas subclasses HTTP em `src/shared/errors/http-errors.ts`) e adotarão obrigatoriamente o prefixo **`WEBHOOK_`** nos códigos de erro (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`), garantindo tratamento automático pelo `errorMiddleware` em `src/middlewares/error.middleware.ts` sem alterar o contrato de erro da API (`[09:28] Bruno`, `[09:29] Larissa`, `[09:29] Bruno`).
3. **Logging estruturado com Pino:** Reutilizar `logger` / `createLogger()` de `src/shared/logger/index.ts` tanto na API quanto no worker, sem adicionar novas bibliotecas de log (`[09:29] Bruno`), estendendo os caminhos de redação (`redactPaths`) para ocultar secrets de webhook.
4. **Middlewares existentes:** Reutilizar `authenticate` e `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`) para proteger CRUD (qualquer role autenticada nesta fase) e replay de DLQ (exclusivo `ADMIN`), além de `validate` (`src/middlewares/validate.middleware.ts`) com schemas Zod — incluindo validação de URL HTTPS (`[09:23] Sofia`, `[09:36] Larissa`, `[09:37] Sofia`).
5. **Desacoplamento na integração com `OrderService`:** Em vez de injetar todo o `WebhookRepository` em `OrderService` (`src/modules/orders/order.service.ts`), expor uma função dedicada `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o `Prisma.TransactionClient` (`tx`) da transação em andamento (`[09:41] Bruno`, `[09:41] Diego`).
6. **Identificadores UUID:** Manter UUID (`@default(uuid()) @db.Char(36)`) como chave primária em todas as novas tabelas em `prisma/schema.prisma` (`[09:51] Larissa`).

## Alternativas Consideradas

### 1. Injetar `WebhookRepository` diretamente no construtor de `OrderService`
- **Descrição:** Passar uma instância completa de `WebhookRepository` para `OrderService` (`src/modules/orders/order.service.ts`), acoplando o serviço de pedidos à interface completa de persistência de webhooks.
- **Motivo do descarte:** Aumenta o acoplamento entre os módulos `orders` e `webhooks` e dificulta testes isolados de `OrderService`. Uma função focada `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe apenas o `tx` mantém a fronteira limpa (`[09:41] Bruno`, `[09:41] Diego`).

### 2. Criar um serviço ou pacote separado com stack/erros/logger próprios para Webhooks
- **Descrição:** Desenvolver o subsistema de webhooks fora do padrão de módulos do OMS, com tratamento de erros ou logger dedicado.
- **Motivo do descarte:** Desperdiça a infraestrutura já testada do projeto (`AppError`, `errorMiddleware`, `Pino`, `Zod`, `requireRole`) e eleva o custo de manutenção e onboarding para um time pequeno (`[09:29] Bruno`, `[09:30] Larissa`).

## Consequências

### Positivas
- **Consistência de código e DX:** Qualquer engenheiro familiarizado com `src/modules/orders/` ou `src/modules/customers/` consegue manter `src/modules/webhooks/` imediatamente.
- **Integração transparente com `errorMiddleware`:** Erros `WEBHOOK_*`, falhas de validação Zod e erros Prisma (`P2002`, `P2025`) já são formatados no envelope padrão `{ error: { code, message, details } }` (`src/middlewares/error.middleware.ts`).
- **Baixo acoplamento entre `orders` e `webhooks`:** A assinatura `publishWebhookEvent(tx, order, fromStatus, toStatus)` isola a responsabilidade de montar snapshot, filtrar status e inserir na outbox.
- **Aceleração de entrega dentro das 3 sprints:** Evita retrabalho de infraestrutura transversal (`[09:46] Larissa`).

### Negativas e Trade-offs
- **Dependência de convenções do monólito:** O módulo de webhooks e o worker ficam vinculados às versões de Prisma, Zod, Express e Pino definidas em `package.json`.
- **Evolução futura de RBAC exige revisão de middleware:** Como o CRUD reaproveita apenas `authenticate` (qualquer role autenticada) nesta fase (`[09:37] Sofia`), restrições por escopo de cliente precisarão de middleware/política adicional em fases futuras.
