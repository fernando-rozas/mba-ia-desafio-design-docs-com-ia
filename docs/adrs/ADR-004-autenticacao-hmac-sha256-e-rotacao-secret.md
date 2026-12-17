# ADR-004: Autenticação de Webhooks com HMAC-SHA256, Secret por Endpoint e Rotação com Grace Period de 24h

- **Status:** Aceita
- **Data:** 2026-12-17
- **Decisores:** Sofia (Engenheira de Segurança), Larissa (Tech Lead), Diego (Engenheiro Sênior de Plataforma), Bruno (Engenheiro Pleno de Pedidos), Marcos (PM)
- **Origem na reunião:** `[09:19] Sofia` – `[09:23] Sofia`, `[09:44] Diego` – `[09:45] Diego`, `[09:46] Sofia`

## Contexto

Os webhooks trafegam dados comerciais sensíveis de pedidos (identificadores, status, cliente e valor total) para endpoints HTTP expostos fora da infraestrutura do OMS. Os clientes B2B precisam garantir duas propriedades de segurança ao receber uma requisição: **autenticidade** (confirmar que a chamada partiu realmente do OMS) e **integridade** (garantir que o payload não foi adulterado em trânsito). Além disso, já houve incidente real em que um cliente vazou uma secret em logs de sua própria aplicação (`[09:22] Diego`), o que torna obrigatório suportar rotação segura de credenciais sem downtime na integração.

## Decisão

Adotaremos **assinatura criptográfica HMAC-SHA256** sobre o corpo da requisição, utilizando uma **secret exclusiva por endpoint de webhook**, com suporte a **rotação via API e grace period de 24 horas**.

1. **Algoritmo e header de assinatura:** Cada requisição outbound será assinada com **HMAC-SHA256** sobre o corpo serializado (JSON) do request e enviada no header `X-Signature` (`[09:20] Sofia`, `[09:22] Sofia`, `[09:44] Diego`).
2. **Isolamento de credencial por endpoint:** Cada registro de webhook possui sua própria `secret`, gerada criptograficamente pelo servidor no momento do cadastro (`POST /api/v1/webhooks`) e retornada ao cliente na criação (`[09:21] Sofia`, `[09:31] Marcos`). Não existe secret global da plataforma.
3. **Rotação sem downtime (grace period de 24h):** Será disponibilizado um endpoint dedicado para o cliente solicitar a rotação da secret (`POST /api/v1/webhooks/:id/rotate-secret`). Ao rotacionar, uma nova secret é gerada e a secret anterior permanece válida em paralelo por **24 horas**, permitindo que o cliente migre seus servidores consumidores sem quebra; após 24 horas, a secret antiga expira definitivamente (`[09:21] Sofia`, `[09:22] Sofia`).
4. **Cabeçalhos complementares e transporte seguro:** Em conjunto com `X-Signature`, o worker envia `X-Timestamp` (permitindo ao cliente detectar *replay attacks*) e `X-Webhook-Id` (identificando qual cadastro originou a entrega) (`[09:44] Diego`, `[09:44] Sofia`). O cadastro exige URL com **HTTPS obrigatório** (validado no schema Zod, conforme `[09:23] Sofia`).
5. **Revisão de segurança obrigatória:** A implementação de geração de secrets e cálculo de HMAC passará por revisão dedicada da engenharia de segurança (mínimo de 2 dias úteis reservados antes do deploy, conforme `[09:46] Sofia`).

## Alternativas Consideradas

### 1. Secret global compartilhada pela plataforma
- **Descrição:** Utilizar uma única chave HMAC do OMS para assinar os webhooks enviados a todos os clientes.
- **Motivo do descarte:** Raio de impacto inaceitável — o vazamento da chave por um único cliente (evento já ocorrido no passado em logs de cliente, `[09:22] Diego`) comprometeria simultaneamente a autenticidade de todos os demais clientes da plataforma (`[09:21] Sofia`).

### 2. Rotação imediata de secret sem período de transição
- **Descrição:** Substituir imediatamente a secret no banco de dados ao rotacionar, invalidando a anterior no mesmo instante.
- **Motivo do descarte:** Quebraria a integração do cliente durante a janela de atualização da credencial em seus sistemas consumidores e para eventos já em voo na outbox, gerando falhas artificiais de verificação de assinatura (`[09:21] Sofia`).

## Consequências

### Positivas
- **Padrão amplamente suportado:** HMAC-SHA256 é padrão de mercado, com suporte nativo em praticamente todas as linguagens e bibliotecas usadas por clientes B2B (`[09:20] Sofia`).
- **Contenção de vazamentos:** O comprometimento da secret de um endpoint afeta apenas aquele cadastro específico, podendo ser mitigado via rotação imediata pelo próprio fluxo da API.
- **Rotação *zero-downtime*:** O grace period de 24 horas permite migração coordenada no lado do cliente sem perda de notificações.
- **Proteção contra adulteração e replay:** A combinação de HTTPS, `X-Signature` (HMAC-SHA256) e `X-Timestamp` oferece proteção completa em trânsito.

### Negativas e Trade-offs
- **Complexidade adicional na assinatura durante a janela de rotação:** Enquanto o grace period de 24h estiver ativo, o modelo de dados precisa manter `secret`, `previousSecret` e `previousSecretExpiresAt`, e o cabeçalho `X-Signature` precisa comportar a assinatura com ambas as chaves (ou o consumidor validar múltiplas assinaturas no header).
- **Cuidado extra com exposição da secret:** A secret precisa ser exibida apenas no retorno da criação/rotação e obrigatoriamente mascarada nos logs do Pino (`src/shared/logger/index.ts`), além de exigir armazenamento seguro no banco de dados.
- **Dependência de revisão de segurança:** Adiciona 2 dias úteis obrigatórios de validação por segurança no cronograma antes da entrada em produção (`[09:46] Sofia`).
