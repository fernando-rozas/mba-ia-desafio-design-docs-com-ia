# ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue em Tabela Separada

- **Status:** Aceita
- **Data:** 2026-12-17
- **Decisores:** Larissa (Tech Lead), Diego (Engenheiro Sênior de Plataforma), Bruno (Engenheiro Pleno de Pedidos), Marcos (PM), Sofia (Engenheira de Segurança)
- **Origem na reunião:** `[09:14] Larissa` – `[09:19] Larissa`, `[09:35] Larissa` – `[09:36] Larissa`, `[09:42] Sofia` – `[09:42] Diego`

## Contexto

Os endpoints HTTP de webhook pertencem à infraestrutura externa dos clientes B2B e estão sujeitos a indisponibilidades temporárias, manutenções planejadas (já houve casos de clientes com janelas de manutenção de ~2 horas) e lentidão de resposta (`[09:16] Diego`). O sistema precisa absorver falhas transitórias sem perder eventos, mas também evitar que endpoints permanentemente fora do ar acumulem trabalho infinito e degradem a fila principal (`webhook_outbox`). Além disso, quando uma falha se torna permanente, o time precisa de evidências para diagnóstico e um meio controlado de reprocessamento.

## Decisão

Adotaremos uma política de **5 tentativas de retry com backoff exponencial**, **timeout HTTP de 10 segundos por tentativa** e uma **Dead Letter Queue (DLQ) persistida em tabela separada (`webhook_dead_letter`)** com **replay manual restrito a administradores**.

1. **Timeout HTTP:** Cada disparo outbound terá timeout máximo de **10 segundos**. Ausência de resposta dentro desse limite, falha de rede ou status HTTP não-2xx é tratada como falha elegível a retry (`[09:42] Diego`).
2. **Tentativas e progressão de backoff:** Após a primeira falha, o worker executará até **5 tentativas de retry** com os intervalos fixos: **1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas** — cobrindo uma janela total de aproximadamente **15 horas** (14h36m) entre a primeira falha e a última tentativa (`[09:17] Diego`, `[09:17] Larissa`).
3. **DLQ em tabela separada:** Esgotadas as 5 tentativas sem sucesso, o evento é marcado como falha permanente e copiado/movido para uma tabela dedicada `webhook_dead_letter`, registrando o payload, o motivo da última falha e o timestamp (`[09:18] Diego`).
4. **Replay manual autenticado e auditado:** O reprocessamento de eventos na DLQ será feito manualmente via endpoint administrativo `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, recolocando o evento na `webhook_outbox` com status pendente (`[09:18] Diego`, `[09:35] Diego`). O endpoint exigirá autenticação JWT e role `ADMIN` via middleware `requireRole('ADMIN')` (`src/middlewares/auth.middleware.ts`), registrando em log estruturado quem executou o replay para fins de auditoria (`[09:36] Sofia`, `[09:36] Larissa`).

## Alternativas Consideradas

### 1. Retry indefinido com backoff
- **Descrição:** Continuar retentando o envio indefinidamente até que o cliente volte a responder.
- **Motivo do descarte:** Se um cliente desativar seu endpoint ou abandonar a integração, eventos ficam pendurados para sempre, consumindo recursos do worker e poluindo indefinidamente a outbox (`[09:15] Diego`).

### 2. Limite mais agressivo de 3 tentativas
- **Descrição:** Realizar apenas 3 tentativas em uma janela curta de cerca de 30 minutos antes de descartar para a DLQ.
- **Motivo do descarte:** Insuficiente para cenários reais já observados na base de clientes, como janelas de manutenção planejada de 2 horas pela manhã, o que geraria falsos permanentes e sobrecarga operacional de replay manual (`[09:16] Bruno`, `[09:16] Diego`).

### 3. Manter eventos falhos na própria `webhook_outbox` com status `failed`
- **Descrição:** Não criar tabela separada de DLQ, apenas sinalizar o registro como `failed` na tabela `webhook_outbox`.
- **Motivo do descarte:** Mistura fila ativa com eventos mortos, suja a leitura da outbox principal e dificulta manter um repositório isolado de evidências (payload, motivo da falha e timestamp) voltado a debug e reprocessamento (`[09:17] Larissa`, `[09:18] Diego`).

## Consequências

### Positivas
- **Resiliência a janelas reais de manutenção:** Cobertura de ~15 horas absorve indisponibilidades temporárias e manutenções planejadas sem intervenção manual.
- **Outbox principal limpa e rápida:** Mover falhas definitivas para `webhook_dead_letter` mantém a tabela `webhook_outbox` enxuta para o polling do worker.
- **Auditabilidade e recuperação segura:** Evidências completas da falha permanecem preservadas na DLQ, e o replay é controlado por RBAC (`ADMIN`) com registro de quem o acionou.
- **Proteção contra clientes lentos:** O timeout de 10 segundos impede que uma conexão travada bloqueie indefinidamente o loop do worker.

### Negativas e Trade-offs
- **Intervenção operacional necessária após 15 horas:** Eventos que entram na DLQ dependem de ação manual de um `ADMIN` para serem reprocessados (não há notificação automática por e-mail nesta fase — adiada conforme `[09:37] Larissa`).
- **Atraso crescente em falhas intermitentes:** Se o cliente voltar ao ar logo após a 4ª tentativa, pode levar até 12 horas para a 5ª tentativa automática ocorrer (ou depender de replay manual).
- **Tabela adicional para gerenciar:** Introduz mais um modelo no schema Prisma (`webhook_dead_letter`) e endpoints administrativos dedicados.
