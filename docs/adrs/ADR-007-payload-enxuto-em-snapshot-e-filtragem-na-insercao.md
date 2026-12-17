# ADR-007: Payload Enxuto em Snapshot e Filtragem por Status na Inserção da Outbox

- **Status:** Aceita
- **Data:** 2026-12-17
- **Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior de Plataforma), Bruno (Engenheiro Pleno de Pedidos), Marcos (PM), Sofia (Engenheira de Segurança)
- **Origem na reunião:** `[09:23] Sofia` – `[09:24] Larissa`, `[09:33] Marcos` – `[09:34] Diego`, `[09:43] Marcos` – `[09:44] Bruno`, `[09:51] Bruno` – `[09:52] Bruno`

## Contexto

Cada alteração de status de um pedido (`OrderService.changeStatus` em `src/modules/orders/order.service.ts`) precisa gerar notificações apenas para os webhooks interessados e conter informações úteis sem inflar a tabela `webhook_outbox` nem as requisições HTTP. Em pedidos B2B, a relação `items` (`OrderItem[]` em `prisma/schema.prisma`) pode ser extensa, e o estado de um pedido pode mudar múltiplas vezes em sequência rápida antes de o worker processar a primeira notificação.

## Decisão

Adotaremos três regras combinadas para a materialização de eventos na `webhook_outbox`:

1. **Filtragem por status na inserção da outbox:** Ao executar `publishWebhookEvent(tx, order, fromStatus, toStatus)`, o sistema consulta apenas os webhooks ativos do `order.customerId` inscritos no `toStatus` (ex.: `SHIPPED`, `DELIVERED`). Se nenhum webhook do cliente estiver inscrito naquele status, **nenhuma linha é inserida na `webhook_outbox`** (`[09:33] Marcos`, `[09:34] Bruno`, `[09:34] Diego`).
2. **Payload enxuto sem `items`:** O JSON enviado conterá apenas os dados essenciais da transição: `event_id`, `event_type` (`"order.status_changed"`), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido como `total_cents`. A lista de `items` **não é incluída**; caso o cliente precise dos itens detalhados, deve consultar `GET /api/v1/orders/:id` (`[09:43] Diego`, `[09:44] Bruno`). Além disso, há limite rígido de **64 KB** por payload, gerando erro (sem truncar) caso excedido (`[09:23] Sofia`, `[09:24] Diego`, `[09:24] Larissa`).
3. **Snapshot renderizado na inserção:** O payload JSON já é construído e persistido pronto na coluna de payload da `webhook_outbox` no momento da inserção transacional, em vez de ser montado tardiamente pelo worker. Isso garante que o evento reflita fielmente o estado exato do pedido no instante da transição (`[09:51] Bruno`, `[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`).

## Alternativas Consideradas

### 1. Inserir todos os eventos na outbox e filtrar apenas no momento do envio pelo worker
- **Descrição:** Registrar um evento na `webhook_outbox` para toda mudança de status e deixar o worker verificar se há webhooks interessados.
- **Motivo do descarte:** Gera linhas desnecessárias na tabela `webhook_outbox`, aumentando escrita transacional, consumo de disco e carga de polling do worker para eventos que não interessam a nenhum cliente (`[09:34] Diego`, `[09:34] Bruno`).

### 2. Incluir a lista completa de `items` no payload do webhook
- **Descrição:** Serializar todos os `OrderItem` dentro do JSON enviado ao cliente.
- **Motivo do descarte:** Infla o tamanho do payload (aproximando-o do teto de 64 KB) e aumenta consumo de banda e armazenamento na outbox/histórico; o cliente já dispõe de `GET /api/v1/orders/:id` para buscar os detalhes completos quando necessário (`[09:43] Diego`, `[09:44] Bruno`).

### 3. Guardar apenas `order_id` na outbox e renderizar o payload na hora do envio (lazy)
- **Descrição:** Persistir somente a referência do pedido na `webhook_outbox` e consultar o banco no worker para montar o JSON na hora do disparo HTTP.
- **Motivo do descarte:** Se o pedido sofrer novas alterações antes de o worker ler o evento (ou durante retries de até ~15 horas), o payload refletiria um estado posterior e inconsistente com o momento em que a transição ocorreu (`[09:51] Bruno`, `[09:52] Larissa`).

## Consequências

### Positivas
- **Fidelidade histórica do evento:** O snapshot imutável preserva o estado exato do pedido na transição, mesmo sob retries horas depois ou transições rápidas consecutivas.
- **Outbox enxuta e menor latência:** Filtrar na inserção evita gravação e leitura de eventos sem assinantes; omitir `items` mantém payloads pequenos e muito abaixo do limite de 64 KB.
- **Worker desacoplado de consultas ao domínio de pedidos:** O worker não precisa fazer joins em `orders` ou `order_items` para disparar a requisição HTTP.

### Negativas e Trade-offs
- **Consulta adicional dentro da transação de `changeStatus`:** A transação de mudança de status precisa consultar os webhooks ativos do `customerId` antes de inserir na outbox (mitigável por índice em `customer_id` + `active`).
- **Chamada extra pelo cliente quando precisar dos itens:** Clientes que necessitam dos `OrderItem` após receber o webhook precisarão fazer um `GET /api/v1/orders/:id` sob demanda (`[09:43] Diego`).
- **Mudança de configuração posterior não retroage:** Alterar filtros de status ou desativar um webhook não altera snapshots já gravados na outbox (embora o worker deva checar se o webhook continua ativo antes de disparar).
