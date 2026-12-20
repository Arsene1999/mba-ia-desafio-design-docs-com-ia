# FDD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Autor** | Larissa (Tech Lead) ([09:50] Larissa) |
| **Status** | Em revisão |
| **Data** | 2026-12-13 |
| **Documentos relacionados** | [RFC](./RFC.md), [ADR-001](./adrs/ADR-001-outbox-no-mysql.md), [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md), [ADR-003](./adrs/ADR-003-worker-unico-e-ordem-por-pedido.md), [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md), [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md), [ADR-007](./adrs/ADR-007-contrato-do-evento-payload-e-headers.md), [ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md) |

> Itens **(proposto)** completam o FDD para torná-lo acionável e citam a questão do RFC ou a lacuna; precisam de validação.

## 1. Contexto e motivação técnica

Este FDD implementa o [RFC](./RFC.md): a mudança de status grava o evento numa outbox, na mesma transação, e um worker separado o entrega ao cliente com assinatura.

Há duas divergências entre a reunião e o código:
- **Estoque:** só é debitado em `PENDING → PAID` (`order.status.ts:29`), não em toda mudança ([09:04] Bruno).
- **URL http:** erro do Zod sempre vira `VALIDATION_ERROR` (`http-errors.ts:9`).

**Pontos de integração:** `changeStatus` (`src/modules/orders/order.service.ts`), as classes de erro, o `requireRole` e o entry point `src/server.ts`. O detalhe por arquivo está na seção 10.

## 2. Objetivos técnicos

| ID | Objetivo | Meta verificável | Origem |
|---|---|---|---|
| FDD-OBJ-01 | Quase tempo real | ≤ 2s + envio após o commit | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |
| FDD-OBJ-02 | Atomicidade | Commit grava a linha na outbox; rollback não grava | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| FDD-OBJ-03 | Ordem por pedido | Mesmo pedido e endpoint entregues na ordem de criação | [ADR-003](./adrs/ADR-003-worker-unico-e-ordem-por-pedido.md) |
| FDD-OBJ-04 | Retry e DLQ | Seção 7; esgotado, vai para a DLQ | [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md) |
| FDD-OBJ-05 | Autenticidade | 100% dos envios com `X-Signature` válido | [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md) |
| FDD-OBJ-06 | Deduplicação | `X-Event-Id` estável entre retries e replay | [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| FDD-OBJ-07 | Replay auditado | Só ADMIN; registra quem e quando | [09:36] Larissa, [09:36] Sofia |

## 3. Escopo e exclusões

| Item | Dentro / Fora | Origem |
|---|---|---|
| Módulo `src/modules/webhooks`, `publishWebhookEvent`, `src/worker.ts` | Dentro | [09:27] Bruno, [09:41] Bruno, [09:11] Larissa |
| Só `order.status_changed`; criar pedido não emite evento | Dentro (proposto) | [09:43] Diego |
| Email de falha | Fora (próxima fase) | [09:37] Larissa |
| Rate limiting de saída | Fora (RFC-QA-01) | [09:39] Diego |
| Dashboard; arquivamento | Fora | [09:40] Larissa; [09:08] Diego |
| Vários workers; CRUD por role; isolamento por cliente | Fora (adiados, RFC-QA-08) | [09:13] Diego; [09:37] Sofia |

## 4. Fluxos detalhados

### FDD-FLUXO-01: Criação do evento na outbox

```mermaid
sequenceDiagram
  OrderService->>MySQL: update order + history (tx)
  OrderService->>Publisher: publishWebhookEvent(tx, order, from, to)
  Publisher->>MySQL: endpoints ativos que querem "to"
  Publisher->>MySQL: insert outbox PENDING por endpoint
  MySQL-->>OrderService: COMMIT ou ROLLBACK conjunto
```

1. Chamada entre `order.service.ts:167` e `:169` ([09:41] Bruno).
2. Sem endpoint interessado, nada é inserido ([09:34] Bruno).
3. Uma linha por evento × endpoint, `event_id` próprio, payload em snapshot (proposto, RFC-QA-07).
4. Payload > 64KB vai para a DLQ sem rollback (proposto, RFC-RISK-06).
5. **Falha:** outro erro de banco reverte o status ([09:40] Bruno).

### FDD-FLUXO-02: Processamento pelo worker

```mermaid
sequenceDiagram
  Worker->>MySQL: GET_LOCK
  loop a cada 2s
    Worker->>MySQL: claim lote → PROCESSING
    Worker->>Cliente: POST assinado
    Worker->>MySQL: DELIVERED ou FLUXO-03 + webhook_deliveries
  end
```

1. Sem o lock, loga e encerra (proposto, RFC-QA-02).
2. Elegível: `PENDING`/`FAILED` vencido, ou `PROCESSING` com lease expirado.
3. Pula a linha se houver `seq` anterior do mesmo pedido e endpoint não entregue (proposto, RFC-QA-06).
4. Lote por `seq`, processado em sequência.
5. **Falha:** erro numa linha é logado; o loop continua.

### FDD-FLUXO-03: Retry

```mermaid
stateDiagram-v2
  [*] --> PENDING
  PENDING --> PROCESSING
  PROCESSING --> DELIVERED: 2xx
  PROCESSING --> FAILED: falha e attempts < 6
  FAILED --> PROCESSING: next_attempt_at
  PROCESSING --> DLQ: attempts = 6
  DLQ --> PENDING: replay
```

1. A falha incrementa `attempts` e grava `last_error` (`WEBHOOK_DELIVERY_*`).
2. `next_attempt_at` segue a seção 7; o status vira `FAILED`.
3. **Falha final:** na 6ª tentativa, vai para o FLUXO-04.

### FDD-FLUXO-04: DLQ e replay

```mermaid
sequenceDiagram
  Worker->>MySQL: tx insert dead_letter + delete outbox
  Admin->>API: POST replay
  API->>MySQL: tx insert outbox PENDING + replayed_at/by
```

1. A DLQ grava payload, motivo e timestamp ([09:18] Diego); os eventos seguintes do pedido são liberados.
2. O replay mantém o `event_id` e zera `attempts` (proposto).
3. **Falha:** replay repetido devolve 409 (proposto).

## 5. Contratos públicos

Tudo sob `/api/v1` (`app.ts:67`), com JWT (`auth.middleware.ts:27`) e camelCase. O CRUD vale para qualquer usuário autenticado ([09:37] Sofia). As listas usam `paginated()` (`response.ts:22`).

**Formato de erro** (`error.middleware.ts:14-22`):
```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

### FDD-CONTRATO-01: POST /webhooks
- **Papel:** autenticado · **Origem:** [09:31] Marcos · **Semântica:** cria; a secret é devolvida só aqui (proposto).
- **Request:** `customerId` no body (proposto, RFC-QA-03), `url` https ([09:23] Sofia).
```json
{ "customerId": "7b0e…", "url": "https://hooks.cliente.example/orders", "events": ["SHIPPED", "DELIVERED"] }
```
- **Response 201:**
```json
{ "id": "c1d2…", "customerId": "7b0e…", "events": ["SHIPPED", "DELIVERED"], "active": true, "secret": "9f2c…" }
```
| Status | Código de erro | Quando ocorre |
|---|---|---|
| 400 | `VALIDATION_ERROR` | URL http ou `events` vazio |
| 400 | `WEBHOOK_INVALID_URL` | Host privado ou loopback |
| 404 | `WEBHOOK_CUSTOMER_NOT_FOUND` | Customer inexistente |

### FDD-CONTRATO-02: GET /webhooks?customerId=
- **Papel:** autenticado · **Origem:** [09:33] Bruno; query (proposto) · **Semântica:** lista sem a secret.
- **Request:** `GET /api/v1/webhooks?customerId=7b0e…`
- **Response 200:**
```json
{ "data": [{ "id": "c1d2…", "url": "https://…", "events": ["SHIPPED"], "active": true }], "pagination": { "page": 1, "total": 1 } }
```
| Status | Código de erro | Quando ocorre |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `customerId` inválido |

### FDD-CONTRATO-03: GET /webhooks/:id
- **Papel:** autenticado · **Origem:** (proposto), padrão `order.routes.ts:17` · **Semântica:** detalhe sem a secret.
- **Request:** `GET /api/v1/webhooks/c1d2…`
- **Response 200:**
```json
{ "id": "c1d2…", "url": "https://…", "events": ["SHIPPED"], "active": true, "previousSecretExpiresAt": null }
```
| Status | Código de erro | Quando ocorre |
|---|---|---|
| 404 | `WEBHOOK_NOT_FOUND` | Id inexistente |

### FDD-CONTRATO-04: PATCH /webhooks/:id
- **Papel:** autenticado · **Origem:** [09:33] Bruno · **Semântica:** parcial; o filtro vale para eventos futuros ([09:34] Bruno).
- **Request:**
```json
{ "events": ["PAID", "SHIPPED"], "active": false }
```
- **Response 200:** corpo do CONTRATO-03, atualizado.

| Status | Código de erro | Quando ocorre |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Corpo inválido |
| 404 | `WEBHOOK_NOT_FOUND` | Id inexistente |

### FDD-CONTRATO-05: DELETE /webhooks/:id
- **Papel:** autenticado · **Origem:** [09:33] Bruno · **Semântica:** cascata em outbox e entregas; a DLQ é preservada (proposto).
- **Request:** `DELETE /api/v1/webhooks/c1d2…` · **Response 204:** sem corpo.

| Status | Código de erro | Quando ocorre |
|---|---|---|
| 404 | `WEBHOOK_NOT_FOUND` | Id inexistente |

### FDD-CONTRATO-06: POST /webhooks/:id/rotate-secret
- **Papel:** autenticado · **Origem:** [09:21] Sofia; rota (proposto) · **Semântica:** nova secret; a anterior vale por 24h.
- **Request:** sem corpo.
- **Response 200:**
```json
{ "id": "c1d2…", "secret": "4ab1…", "previousSecretExpiresAt": "2026-12-14T12:00:00Z" }
```
| Status | Código de erro | Quando ocorre |
|---|---|---|
| 404 | `WEBHOOK_NOT_FOUND` | Id inexistente |

### FDD-CONTRATO-07: GET /webhooks/:id/deliveries
- **Papel:** autenticado · **Origem:** [09:34] Marcos · **Semântica:** tentativas mais recentes primeiro, máx. 100 por página.
- **Request:** `GET /api/v1/webhooks/c1d2…/deliveries?pageSize=100`
- **Response 200:**
```json
{ "data": [{ "eventId": "3f6c…", "attempt": 1, "success": false, "httpStatus": 503, "durationMs": 812 }], "pagination": { "page": 1, "total": 1 } }
```
| Status | Código de erro | Quando ocorre |
|---|---|---|
| 404 | `WEBHOOK_NOT_FOUND` | Webhook inexistente |

### FDD-CONTRATO-08: POST /admin/webhooks/dead-letter/:id/replay
- **Papel:** **ADMIN** · **Origem:** [09:35] Diego, [09:36] Larissa · **Semântica:** reenfileira com o mesmo `event_id` e audita.
- **Request:** sem corpo.
- **Response 202** (proposto):
```json
{ "deadLetterId": "a9e8…", "eventId": "3f6c…", "replayedById": "u-123…" }
```
| Status | Código de erro | Quando ocorre |
|---|---|---|
| 403 | `FORBIDDEN` | Não é ADMIN |
| 404 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | Id inexistente |
| 409 | `WEBHOOK_ALREADY_REPLAYED` | Já reprocessado |

### FDD-CONTRATO-09: GET /admin/webhooks/dead-letter
- **Papel:** **ADMIN** · **Origem:** (proposto), para achar o `:id` do replay · **Semântica:** lista paginada.
- **Request:** `GET /api/v1/admin/webhooks/dead-letter?webhookId=c1d2…`
- **Response 200:**
```json
{ "data": [{ "id": "a9e8…", "reason": "WEBHOOK_DELIVERY_TIMEOUT", "attempts": 6 }], "pagination": { "page": 1, "total": 1 } }
```
| Status | Código de erro | Quando ocorre |
|---|---|---|
| 403 | `FORBIDDEN` | Não é ADMIN |

### FDD-CONTRATO-10: Envio ao cliente (saída)

| Header | Valor | Origem |
|---|---|---|
| `Content-Type` | `application/json` | [09:44] Diego |
| `X-Event-Id` | UUID do evento | [09:25] Diego |
| `X-Signature` | `sha256=<hex>`; na rotação, duas assinaturas separadas por vírgula | [09:22] Sofia; formato (proposto) |
| `X-Timestamp` | Momento do envio, ISO 8601 | [09:44] Diego |
| `X-Webhook-Id` | id do endpoint | [09:44] Sofia |

Corpo em snake_case, como na reunião ([09:43] Diego), sem os itens do pedido:
```json
{ "event_id": "3f6c…", "event_type": "order.status_changed", "timestamp": "2026-12-13T12:00:00Z", "order_id": "5d4c…", "order_number": "ORD-000123", "from_status": "PROCESSING", "to_status": "SHIPPED", "customer_id": "7b0e…", "total_cents": 15990 }
```
Só 2xx em até 10s conta como sucesso. Qualquer outra resposta, inclusive 3xx (sem seguir redirect), entra no FLUXO-03 (proposto).

### Modelo de dados

PKs `Char(36)` uuid (`schema.prisma:26`). Origem: R = reunião; P = proposto.

#### webhook_endpoints
| Coluna | Tipo | Restrições | Origem |
|---|---|---|---|
| `id`, `customer_id` | Char(36) | PK; FK cascade | R [09:21] Bruno |
| `url` | VarChar(2048) | https | R [09:21] Bruno, [09:23] Sofia |
| `secret_encrypted` | VarChar(512) | AES-256-GCM | R; cifra P |
| `previous_secret_encrypted`, `previous_secret_expires_at` | VarChar(512), DateTime(3) | nulos | P |
| `events`, `active` | Json, Boolean | ≥ 1 status; default true | R [09:33] Marcos |

#### webhook_outbox
| Coluna | Tipo | Restrições | Origem |
|---|---|---|---|
| `id`, `event_id` | Char(36) | PK; unique | R [09:51] Larissa, [09:25] Diego |
| `seq` | BigInt | unique, autoincrement | P |
| `webhook_id`, `order_id` | Char(36) | FK cascade; sem FK | P |
| `payload`, `status` | Json, Enum (4 estados) | snapshot; índice | R [09:52] Larissa, [09:08] Diego |
| `attempts`, `next_attempt_at`, `locked_at`, `last_error`, `request_id` | Int, DateTime(3), DateTime(3)?, VarChar(500)?, VarChar(64)? | índice `(status, next_attempt_at, seq)` | P |
| `created_at` | DateTime(3) | índice | R [09:08] Diego |

#### webhook_dead_letter
| Coluna | Tipo | Restrições | Origem |
|---|---|---|---|
| `id`, `event_id`, `order_id`, `webhook_id` | Char(36) | PK; —; —; FK set null | P |
| `payload`, `reason`, `failed_at` | Json, VarChar(500), DateTime(3) | — | R [09:18] Diego |
| `attempts`, `replayed_at`, `replayed_by_id` | Int, DateTime(3)?, Char(36)? | FK `users` | P ([09:36] Sofia) |

#### webhook_deliveries
| Coluna | Tipo | Restrições | Origem |
|---|---|---|---|
| `id`, `webhook_id`, `event_id` | Char(36) | PK; FK cascade | P |
| `success`, `duration_ms`, `request_payload`, `response_body` | Boolean, Int, Json, VarChar(4096)? | body truncado | R [09:34] Marcos |
| `attempt`, `http_status`, `error_code`, `created_at` | Int, Int?, VarChar(64)?, DateTime(3) | índice `(webhook_id, created_at)` | P |

## 6. Matriz de erros

| ID | Código | HTTP | Quando ocorre | Classe de erro | Origem |
|---|---|---|---|---|---|
| FDD-ERR-01 | `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente | `WebhookNotFoundError` (nova; `NotFoundError` fixa o código) | [09:28] Bruno |
| FDD-ERR-02 | `WEBHOOK_INVALID_URL` | 400 | Host privado, loopback ou link-local | `BadRequestError` (`http-errors.ts:3`) | [09:28] Bruno; regra (proposto) |
| FDD-ERR-03 | `WEBHOOK_SECRET_REQUIRED` | worker | Secret indecifrável; vai direto para a DLQ | `last_error` | [09:28] Bruno; cenário (proposto) |
| FDD-ERR-04 | `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | Customer inexistente | Subclasse de `AppError` | (proposto) |
| FDD-ERR-05 | `WEBHOOK_INVALID_EVENT_FILTER` | 400 | `events` duplicados | `BadRequestError` | (proposto) |
| FDD-ERR-06 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Item da DLQ inexistente | Subclasse de `AppError` | (proposto) |
| FDD-ERR-07 | `WEBHOOK_ALREADY_REPLAYED` | 409 | Replay repetido | `ConflictError` (`http-errors.ts:33`) | (proposto) |
| FDD-ERR-08 | `WEBHOOK_PAYLOAD_TOO_LARGE` | DLQ | Payload > 64KB | `reason` da DLQ | [09:24] Larissa; tratamento (proposto) |
| FDD-ERR-09 | `WEBHOOK_DELIVERY_TIMEOUT` | worker | Sem resposta em 10s | `last_error` → retry | [09:42] Diego |
| FDD-ERR-10 | `WEBHOOK_DELIVERY_HTTP_ERROR` | worker | Resposta não-2xx | `last_error` → retry | (proposto) |
| FDD-ERR-11 | `WEBHOOK_DELIVERY_NETWORK_ERROR` | worker | DNS, conexão ou TLS | `last_error` → retry | (proposto) |

As subclasses novas ficam em `src/modules/webhooks/webhook.errors.ts`.

## 7. Estratégias de resiliência

| Parâmetro | Valor | Fonte / ADR |
|---|---|---|
| Polling | 2000 ms | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |
| Lote | 10 | (proposto) |
| Timeout HTTP | 10 s, `redirect: 'manual'` | [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md) |
| Tentativas | 1 envio + 5 retries | (proposto, RFC-QA-04) |
| Backoff | 1m / 5m / 30m / 2h / 12h, sem jitter | [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md) |
| Lease `PROCESSING` | 60 s | (proposto) |
| Worker único | `GET_LOCK('webhook-worker', 0)` | (proposto, RFC-QA-02) |
| Payload máximo | 64 KB | [ADR-007](./adrs/ADR-007-contrato-do-evento-payload-e-headers.md) |

- **Fallback:** DLQ e replay manual; o email de falha está fora do escopo ([09:37] Larissa).
- **Recuperação:** `PROCESSING` com lease vencido volta a ser elegível.
- **Graceful shutdown:** para de reivindicar, termina o lote, libera o lock e faz `$disconnect()`.
- **Isolamento:** `try/catch` por linha; o loop nunca cai.

## 8. Observabilidade

Há Pino (`logger/index.ts:13`) e `X-Request-Id` (`request-logger.middleware.ts:6-8`). Não há biblioteca de métricas nem de tracing, e nenhuma é adicionada.

### Métricas
Todas (proposto): emitidas como eventos de log, mais o snapshot `webhook_worker_stats` a cada 60s.

| Métrica | Tipo | Alerta sugerido |
|---|---|---|
| `webhook_delivery_succeeded` / `_failed` | contador (`webhookId`, `errorCode`) | falha > 20% em 15 min |
| `webhook_dead_lettered` | contador (`reason`) | cada ocorrência |
| `webhook_outbox_oldest_pending_age_seconds` | gauge | > 60 s |
| `webhook_dead_letter_open` | gauge | > 0 por 24 h |

### Logs
| Evento | Nível | Campos |
|---|---|---|
| `webhook_delivery_succeeded` / `_failed` (proposto) | info / warn | `eventId`, `webhookId`, `orderId`, `attempt` |
| `webhook_dead_lettered` (proposto) | error | `eventId`, `reason` |
| `webhook_dead_letter_replayed` | info | `replayedById` ([09:36] Sofia) |

Nunca logar a secret nem a assinatura: acrescentar `*.secret*` e `*.signature` aos `redactPaths` (`logger/index.ts:4-11`).

### Tracing
- Correlação por identificadores, sem tracing distribuído (proposto).
- O `X-Request-Id` da mudança de status é gravado em `webhook_outbox.request_id` (proposto).
- O `event_id` liga outbox, entregas, DLQ, logs e o `X-Event-Id` enviado.

## 9. Dependências e compatibilidade

| Item | Tipo | Detalhe | Origem |
|---|---|---|---|
| Nenhuma lib nova | lib | `fetch`, `node:crypto`, `node:dns`; Node ≥ 20 (`package.json:7-9`) | [09:29] Bruno |
| Migração Prisma | banco | 4 tabelas e 1 enum | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| `WEBHOOK_POLL_INTERVAL_MS`, `_BATCH_SIZE`, `_HTTP_TIMEOUT_MS` | env | valores da seção 7 | Seção 7 |
| `WEBHOOK_SECRET_ENCRYPTION_KEY` | env | obrigatória, 64 hex | (proposto) |
| `PATCH /orders/:id/status` | API | contrato inalterado | [09:40] Bruno |
| `npm run worker` | runtime | processo novo | [09:11] Larissa |

## 10. Integração com o sistema existente

| ID | Arquivo | Hoje | Mudança | ADR |
|---|---|---|---|---|
| FDD-INT-01 | `src/modules/orders/order.service.ts:126-178` | `changeStatus` em `$transaction` | Chamar `publishWebhookEvent(tx, …)` após `:167`; aceitar `requestId?` | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| FDD-INT-02 | `src/modules/orders/order.controller.ts` | Repassa `id`, `body`, `user.id` | Repassar `req.id` (proposto) | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| FDD-INT-03 | `src/shared/errors/http-errors.ts:3-60` | `NotFoundError` (`:27`) fixa o código | Reusar `BadRequestError`/`ConflictError`; subclasses 404 novas | [ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md) |
| FDD-INT-04 | `src/middlewares/auth.middleware.ts:27,49` | `authenticate`, `requireRole` | `requireRole('ADMIN')` nas rotas admin | [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md) |
| FDD-INT-05 | `src/middlewares/validate.middleware.ts:11` | Zod → `VALIDATION_ERROR` | Reusar com `webhook.schemas.ts` | [ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md) |
| FDD-INT-06 | `src/middlewares/error.middleware.ts:14-65` | Trata `AppError`, Zod e Prisma | Sem mudança; o worker tem `try/catch` próprio | [ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md) |
| FDD-INT-07 | `src/app.ts:26-52` | `buildControllers` | Instanciar o repositório, serviço e controller de webhooks | [ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md) |
| FDD-INT-08 | `src/routes/index.ts:13-28` | `router.use` por módulo | Montar `/webhooks` e `/admin/webhooks` | [ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md) |
| FDD-INT-09 | `src/server.ts:6-27` | Bootstrap e shutdown | Criar `src/worker.ts` no mesmo molde | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |
| FDD-INT-10 | `src/config/database.ts:4`, `src/config/env.ts:3-10` | `createPrismaClient`, schema de env | Worker com Prisma próprio; 4 variáveis novas | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |
| FDD-INT-11 | `src/shared/logger/index.ts:4-11,20` | Sem redact de secret; `service` fixo | Estender o redact; o worker usa `logger.child` | [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md) |
| FDD-INT-12 | `prisma/schema.prisma:40-53` | Sem tabela de eventos | Os 4 modelos da seção 5 | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| FDD-INT-13 | `tests/setup.ts:8-16` | `deleteMany` fixo | Limpar as tabelas novas antes de `customer` | [ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md) |
| FDD-INT-14 | `package.json:10-21` | Sem worker | Scripts `worker` e `dev:worker` | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |

**Pré-requisito:** `src/modules/auth/auth.schemas.ts:7` aceita `role: 'ADMIN'` no registro público (RFC-RISK-03).

## 11. Critérios de aceite técnicos

| ID | Critério (testável) | Como verificar | Cobre |
|---|---|---|---|
| FDD-CA-01 | 1 linha `PENDING` por endpoint interessado; nenhuma sem interessado | Integração (Vitest + MySQL) | OBJ-02 |
| FDD-CA-02 | Falha forçada no publisher mantém status e histórico | Integração com mock | OBJ-02 |
| FDD-CA-03 | Receptor com 200 recebe em ≤ 2s + envio | Servidor local | OBJ-01 |
| FDD-CA-04 | `X-Signature` = HMAC-SHA256(secret, corpo) | Unitário | OBJ-05 |
| FDD-CA-05 | `X-Event-Id` igual em retries e replay | Integração | OBJ-06 |
| FDD-CA-06 | Cronograma da seção 7 seguido; 6ª falha vai para a DLQ | Unitário, relógio fixo | OBJ-04 |
| FDD-CA-07 | Evento B espera o A `FAILED` do mesmo pedido | Integração | OBJ-03 |
| FDD-CA-08 | Replay: 403 para OPERATOR; `replayed_by_id` para ADMIN | Supertest | OBJ-07 |
| FDD-CA-09 | `http://` → `VALIDATION_ERROR`; `127.0.0.1` → `WEBHOOK_INVALID_URL` | Integração | CONTRATO-01 |
| FDD-CA-10 | Secret só em CONTRATO-01/06, nunca em GET ou log | Integração + log | OBJ-05 |
| FDD-CA-11 | Payload > 64KB vai para a DLQ e o status muda | Integração | FLUXO-01 |
| FDD-CA-12 | 2º worker sem lock encerra sem reivindicar | 2 processos | OBJ-03 |

## 12. Riscos e mitigação

| ID | Risco | Prob. | Impacto | Mitigação | Origem |
|---|---|---|---|---|---|
| FDD-RISK-01 | Retry longo trava o pedido | Média | Alto | Bloqueio só por pedido × endpoint; alerta de idade (proposto; RFC-RISK-01) | [09:13] Larissa, [09:17] Diego |
| FDD-RISK-02 | Prazo curto | Alta | Alto | Priorizar FLUXO-01 a 04 e CONTRATO-01, 07, 08 (proposto; RFC-RISK-02) | [09:45] Marcos, [09:47] Larissa |
| FDD-RISK-03 | Escalada para ADMIN | Alta | Alto | Corrigir `auth.schemas.ts:7` antes do deploy (RFC-RISK-03) | `src/modules/auth/auth.schemas.ts` |
| FDD-RISK-04 | Cliente vê webhooks de outro | Alta | Alto | Não expor o CRUD a clientes até RFC-QA-08 (RFC-RISK-04) | [09:37] Sofia; `prisma/schema.prisma` |
| FDD-RISK-05 | Timestamp não assinado | Média | Médio | Signer isolado; ajuste se a Sofia aprovar (proposto; RFC-RISK-05) | [09:22] Sofia, [09:44] Diego |
| FDD-RISK-06 | Perda da chave de cifra | Baixa | Alto | Chave em cofre, com backup | (proposto): cifra da secret, seção 9 |
| FDD-RISK-07 | DNS rebinding | Média | Médio | Revalidar o IP no envio (proposto) | (proposto): o https exigido em [09:23] Sofia não cobre SSRF |
| FDD-RISK-08 | Tabelas sem limite | Alta | Médio | Gauges; arquivamento futuro | [09:08] Diego |
