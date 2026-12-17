# ADR-001: Adoção do Padrão Transactional Outbox no MySQL

- **Status:** Aceita
- **Data:** 2026-12-17
- **Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior de Plataforma), Bruno (Engenheiro Pleno de Pedidos), Marcos (PM), Sofia (Engenheira de Segurança)
- **Origem na reunião:** `[09:03] Larissa` – `[09:08] Larissa`, `[09:40] Bruno` – `[09:41] Diego`, `[09:51] Diego` – `[09:51] Larissa`

## Contexto

O Order Management System (OMS) precisa notificar clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) quando o status de um pedido é alterado (`OrderService.changeStatus` em `src/modules/orders/order.service.ts`). Hoje, essa operação já executa uma transação MySQL (`prisma.$transaction`) que atualiza a tabela `orders`, registra a auditoria em `order_status_history` e debita ou repõe `stock_quantity` na tabela `products` (`prisma/schema.prisma`).

É indispensável garantir consistência entre a mudança de status do pedido e a geração da notificação de webhook: não pode ocorrer um cenário em que o status do pedido seja alterado sem que o evento seja enfileirado, nem o inverso (notificação disparada após rollback da transação). Ao mesmo tempo, o time de engenharia é pequeno e já opera sobre uma stack enxuta (Node.js, TypeScript, Prisma e MySQL 8.0), sem infraestrutura dedicada de mensageria ou broker de eventos.

## Decisão

Adotaremos o padrão **Transactional Outbox** utilizando o banco **MySQL** já existente na aplicação, gerenciado via **Prisma** (`prisma/schema.prisma`).

1. Será criada uma tabela `webhook_outbox` no mesmo banco MySQL do OMS, com chaves primárias em **UUID** (`@db.Char(36)`), seguindo a convenção de todas as entidades existentes no schema (`users`, `customers`, `products`, `orders`, `order_items`, `order_status_history`).
2. Dentro da mesma transação SQL em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), após atualizar `orders` e inserir em `order_status_history`, o serviço registrará os eventos correspondentes na tabela `webhook_outbox`.
3. Caso a inserção na `webhook_outbox` falhe, toda a transação sofrerá rollback automático; caso a mudança de status falhe (ex.: `InsufficientStockError` ou `InvalidStatusTransitionError`), nenhum evento é persistido.
4. A tabela contará com índices em `status` (`PENDING`, `PROCESSING`, `DELIVERED`, `FAILED`) e `created_at` para permitir leituras rápidas em batches pequenos pelo worker separado (ver [ADR-002](./ADR-002-worker-separado-em-polling.md)).
5. O arquivamento/expurgo de linhas entregues (ex.: após 30 dias) fica explicitamente fora do escopo desta entrega inicial.

## Alternativas Consideradas

### 1. Disparo HTTP síncrono dentro do `OrderService.changeStatus`
- **Descrição:** Realizar a chamada HTTP POST para o endpoint do cliente diretamente no fluxo síncrono de alteração de status do pedido.
- **Motivo do descarte:** A transação de mudança de status já realiza múltiplas escritas críticas (pedido, histórico e estoque). Adicionar I/O de rede externo acoplaria a latência e a disponibilidade do cliente ao núcleo do OMS: um cliente lento travaria mudanças de status e um cliente indisponível criaria o dilema insolúvel de fazer rollback ou ignorar silenciosamente a notificação (`[09:04] Bruno`, `[09:06] Diego`).

### 2. Broker de mensageria externo (Redis Streams / Redis Cluster)
- **Descrição:** Publicar eventos de mudança de status em um Redis Streams ou infraestrutura equivalente de fila distribuída.
- **Motivo do descarte:** Exigiria provisionar, configurar e operar uma nova peça de infraestrutura (Redis Cluster) por um time pequeno, configurando *overengineering* para o volume atual, além de ainda exigir solução para o problema de escrita dual (*dual write*) entre MySQL e o broker externo (`[09:07] Larissa`, `[09:07] Diego`).

## Consequências

### Positivas
- **Consistência transacional forte:** Atomicidade garantida pelo próprio banco MySQL — zero risco de *dual write* entre mudança de status e publicação de evento.
- **Zero infraestrutura adicional:** Reaproveita o MySQL 8.0 (`docker-compose.yml`), o Prisma (`prisma/schema.prisma`) e a operação existente.
- **Isolamento do fluxo crítico:** Falhas ou lentidão dos servidores dos clientes não degradam a latência nem a disponibilidade de `PATCH /api/v1/orders/:id/status`.
- **Padronização de identificadores:** Uso de UUID mantém consistência com o restante do modelo de dados em `prisma/schema.prisma`.

### Negativas e Trade-offs
- **Carga adicional no MySQL:** A tabela `webhook_outbox` gera escritas extras dentro da transação de pedidos e leituras periódicas de polling pelo worker, exigindo indexação adequada em `status` e `created_at`.
- **Crescimento contínuo da tabela no curto prazo:** Como o arquivamento/expurgo de registros entregues (sugestão de 30 dias) ficou fora do escopo inicial (`[09:08] Diego`), o volume de linhas crescerá até que uma rotina de retenção seja implementada.
- **Acoplamento de schema no mesmo banco:** O módulo de webhooks compartilha o mesmo banco de dados e migrations do OMS.
