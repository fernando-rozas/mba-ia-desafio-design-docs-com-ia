# ADR-002: Worker em Processo Separado com Polling de 2 Segundos

- **Status:** Aceita
- **Data:** 2026-12-17
- **Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior de Plataforma), Bruno (Engenheiro Pleno de Pedidos), Marcos (PM)
- **Origem na reunião:** `[09:08] Larissa` – `[09:14] Marcos`, `[09:28] Diego` – `[09:30] Bruno`

## Contexto

Uma vez que os eventos de mudança de status são gravados na tabela `webhook_outbox` no MySQL ([ADR-001](./ADR-001-outbox-no-mysql.md)), é necessário um mecanismo de consumo e disparo das requisições HTTP para os clientes. Os clientes B2B definiram como "tempo real" qualquer latência inferior a 10 segundos (`[09:02] Marcos`). Além disso, o MySQL 8.0 não possui um mecanismo nativo de pub/sub como o `LISTEN/NOTIFY` do PostgreSQL, e a API principal (`src/server.ts`) pode sofrer reinícios ou deploys independentes do processamento assíncrono.

## Decisão

Implementaremos um **worker dedicado executando em processo Node.js separado**, operando em **loop de polling a cada 2 segundos** sobre a tabela `webhook_outbox`.

1. **Entry-point e script dedicados:** Seguindo o padrão de `src/server.ts` e `package.json`, será criado o ponto de entrada `src/worker.ts` (com lógica de processamento encapsulada em `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts`) e um script dedicado `npm run worker` no `package.json`.
2. **Conexão isolada ao mesmo banco:** O worker conectará ao mesmo MySQL usando a mesma variável `DATABASE_URL` (`src/config/env.ts`), porém instanciando seu próprio `PrismaClient` via `createPrismaClient()` (`src/config/database.ts`), já que o cliente Prisma tem ciclo de vida por processo.
3. **Polling em batches pequenos:** A cada 2 segundos, o worker consulta os eventos pendentes mais antigos ordenados por `created_at` (utilizando os índices em `status` e `created_at`), processa o lote e atualiza o status de entrega.
4. **Topologia inicial single-worker:** Nesta fase rodará uma única instância do worker. Essa configuração oferece **ordenação implícita por `order_id`** (pela ordem de `created_at`), documentada como limitação conhecida: não há garantia de ordenação global, e a ordenação por pedido depende do modo single-worker.

## Alternativas Consideradas

### 1. Executar o loop do worker dentro do processo da API (`src/server.ts`)
- **Descrição:** Iniciar o polling de webhooks no mesmo processo Express que atende às requisições REST.
- **Motivo do descarte:** Acopla o ciclo de vida do worker ao servidor HTTP. Se a API reiniciar, cair ou escalar múltiplas réplicas, o processamento de webhooks é interrompido ou duplicado de forma descontrolada (`[09:11] Diego`).

### 2. Triggers de banco de dados no MySQL para disparo reativo
- **Descrição:** Usar triggers SQL na tabela `webhook_outbox` para notificar um processo externo imediatamente após cada `INSERT`.
- **Motivo do descarte:** O MySQL não dispõe de listener nativo como o `NOTIFY/LISTEN` do PostgreSQL; triggers executam apenas SQL interno. Notificar um processo externo exigiria soluções improvisadas e frágeis (como escrever em arquivo ou chamar endpoints a partir do banco), enquanto o polling de 2 segundos atende confortavelmente ao SLA de < 10 segundos (`[09:09] Bruno`, `[09:09] Diego`, `[09:10] Marcos`).

### 3. Múltiplos workers em paralelo com particionamento por `order_id` ou lock pessimista
- **Descrição:** Já nascer com pool horizontal de workers usando particionamento por pedido ou travamento pessimista de linhas.
- **Motivo do descarte:** Complexidade desnecessária para a demanda inicial de três clientes B2B; foi explicitamente postergada para quando o volume exigir escala horizontal (`[09:12] Diego`, `[09:13] Bruno`, `[09:13] Diego`).

## Consequências

### Positivas
- **Isolamento de falhas e deploys:** Reinícios ou picos de tráfego na API HTTP (`src/server.ts`) não interrompem o despacho de webhooks, e vice-versa.
- **SLA atendido com simplicidade:** Intervalo de 2 segundos garante latência muito abaixo do teto de 10 segundos pedido pelos clientes, sem componentes adicionais.
- **Ordenação natural por pedido no MVP:** O modo single-worker processando por `created_at` preserva a sequência de transições (ex.: `PAID` → `PROCESSING` → `SHIPPED`) para um mesmo pedido sem lógica complexa de coordenação.
- **Reuso da stack:** Mesmo runtime Node.js >= 20, mesma codebase TypeScript, mesmo Prisma e mesmo Pino logger.

### Negativas e Trade-offs
- **Latência mínima de até 2 segundos:** No pior caso, um evento aguarda quase 2 segundos até o próximo ciclo de polling (trade-off aceito em `[09:10] Larissa`).
- **Teto de vazão em single-worker:** Como roda em instância única, há limite natural de throughput e ponto único de falha temporário se o processo do worker cair (mitigado por restart gerenciado e persistência na outbox).
- **Sem garantia de ordering global:** Caso o time escale para múltiplos workers no futuro, a ordenação por `order_id` exigirá particionamento ou lock pessimista (`[09:13] Diego`, `[09:13] Larissa`).
