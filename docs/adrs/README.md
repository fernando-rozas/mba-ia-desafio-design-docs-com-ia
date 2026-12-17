# Architectural Decision Records (ADRs)

Este diretório reúne as decisões arquiteturais fechadas durante a reunião técnica do **Sistema de Webhooks de Notificação de Pedidos**, todas rastreáveis à transcrição ([TRANSCRICAO.md](../../TRANSCRICAO.md)) e à codebase existente.

| ADR | Título | Status |
| --- | --- | --- |
| [ADR-001](./ADR-001-outbox-no-mysql.md) | Adoção do Padrão Transactional Outbox no MySQL | Aceita |
| [ADR-002](./ADR-002-worker-separado-em-polling.md) | Worker em Processo Separado com Polling de 2 Segundos | Aceita |
| [ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md) | Política de Retry com Backoff Exponencial e Dead Letter Queue em Tabela Separada | Aceita |
| [ADR-004](./ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md) | Autenticação de Webhooks com HMAC-SHA256, Secret por Endpoint e Rotação com Grace Period de 24h | Aceita |
| [ADR-005](./ADR-005-garantia-at-least-once-e-idempotencia.md) | Garantia de Entrega At-Least-Once com Idempotência via `X-Event-Id` | Aceita |
| [ADR-006](./ADR-006-reuso-de-padroes-existentes-do-projeto.md) | Reuso dos Padrões Arquiteturais, de Erros, Validação e Logging Existentes | Aceita |
| [ADR-007](./ADR-007-payload-enxuto-em-snapshot-e-filtragem-na-insercao.md) | Payload Enxuto em Snapshot e Filtragem por Status na Inserção da Outbox | Aceita |
