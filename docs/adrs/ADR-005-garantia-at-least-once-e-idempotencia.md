# ADR-005: Garantia de Entrega At-Least-Once com Idempotência via `X-Event-Id`

- **Status:** Aceita
- **Data:** 2026-12-17
- **Decisores:** Diego (Engenheiro Sênior de Plataforma), Larissa (Tech Lead), Sofia (Engenheira de Segurança), Bruno (Engenheiro Pleno de Pedidos), Marcos (PM)
- **Origem na reunião:** `[09:24] Diego` – `[09:26] Larissa`, `[09:44] Diego`

## Contexto

Em sistemas distribuídos com entregas HTTP assíncronas e retentativas automáticas ([ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md)), falhas de rede após o cliente processar uma requisição — como um timeout de resposta de 10 segundos (`[09:42] Diego`) ou uma queda do worker antes de persistir o status `DELIVERED` — podem provocar o reenvio de um evento que o servidor do cliente já recebeu. O time precisa definir formalmente a semântica de entrega do sistema de webhooks e como clientes devem lidar com duplicidades.

## Decisão

O sistema de webhooks garantirá entrega **at-least-once** (pelo menos uma vez), fornecendo um identificador único e imutável por evento no header **`X-Event-Id`** (e no corpo JSON como `event_id`) para permitir deduplicação idempotente no lado do cliente.

1. **Geração na criação da outbox:** Quando o evento é inserido na `webhook_outbox`, um **UUID v4** único (`event_id`) é gerado (reaproveitando o pacote `uuid` já listado em `package.json`) e persistido no registro da outbox (`[09:25] Diego`, `[09:51] Larissa`).
2. **Estabilidade entre retries e replays:** Em todas as tentativas subsequentes de retry ou replay manual da DLQ, o mesmo `X-Event-Id` é preservado no header HTTP e no campo `event_id` do payload (`[09:25] Diego`, `[09:44] Diego`).
3. **Responsabilidade documentada para o cliente:** A deduplicação por `X-Event-Id` é de responsabilidade do consumidor, e essa exigência será destacada na documentação do portal de desenvolvedor entregue pelo PM aos clientes (`[09:25] Sofia`, `[09:26] Marcos`).

## Alternativas Consideradas

### 1. Garantia de entrega `exactly-once`
- **Descrição:** Coordenar protocolo de confirmação distribuída entre o OMS e cada cliente B2B para assegurar que nenhum evento seja processado mais de uma vez.
- **Motivo do descarte:** Exigiria coordenação complexa nos dois lados (OMS e sistemas heterogêneos de clientes externos), introduzindo forte acoplamento e alto custo de engenharia, quando `at-least-once` com `X-Event-Id` é o padrão consolidado de mercado (adotado por Stripe e GitHub) e resolve a imensa maioria dos casos (`[09:25] Diego`).

### 2. Garantia `at-most-once` (fire-and-forget sem retry)
- **Descrição:** Disparar cada evento no máximo uma vez, aceitando perdas em caso de falha de rede ou indisponibilidade do cliente.
- **Motivo do descarte:** Incompatível com a expectativa de confiabilidade dos clientes B2B e com a política de retries + DLQ definida na reunião (`[09:00] Marcos`, `[09:15] Diego`).

## Consequências

### Positivas
- **Zero perda silenciosa de eventos:** Combinado ao Transactional Outbox ([ADR-001](./ADR-001-outbox-no-mysql.md)) e à política de retry + DLQ ([ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md)), todo evento de mudança de status é entregue ao menos uma vez ou preservado na DLQ.
- **Alinhamento ao padrão de mercado:** Segue o modelo consolidado de provedores de webhooks (como Stripe e GitHub), reduzindo surpresas na integração de clientes B2B (`[09:25] Diego`).
- **Baixa complexidade no produtor:** O OMS não precisa manter protocolos de confirmação distribuída com endpoints externos.

### Negativas e Trade-offs
- **Transferência de responsabilidade ao cliente:** O cliente precisa implementar armazenamento/verificação de `X-Event-Id` para tornar seu handler idempotente (`[09:25] Sofia`).
- **Risco de efeito colateral duplicado em clientes mal implementados:** Se um cliente não deduplicar `X-Event-Id`, retries após timeout podem provocar processamento duplicado no sistema consumidor — mitigado por documentação destacada no portal de desenvolvedor (`[09:26] Marcos`).
