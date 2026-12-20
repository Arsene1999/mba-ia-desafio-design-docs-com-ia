# Fase 1: insumos para o FDD

> Prompt: [`fdd.md`](./fdd.md), versão 1.0.0. Reaproveitado sem mudança na geração com a 1.1.0, cuja fase 1 é idêntica.
> Data: 2026-12-13.
> Fonte da reunião: resumo `docs/prompts/first_interactions/transcricao-resumo.md`, sem fallback para a transcrição.
> Pré-requisitos: 8 ADRs lidos em `docs/adrs/` e `docs/RFC.md` lido. Os dois já existiam; nada foi gerado.
> Também lidos: `docs/prompts/rfc/fase-1-insumos.md`, o diagnóstico, o `README.md` (requisito 3) e o código, com cada linha conferida.

---

## 1. Pontos de integração com o código

| # | Arquivo | Hoje (conferido) | Mudança | ADR |
|---|---|---|---|---|
| I1 | `src/modules/orders/order.service.ts:126-178` | `changeStatus` roda numa `$transaction` (`:131`) e chama `order.update` (`:158`) e `orderStatusHistory.create` (`:159-167`) | **Estender.** Chamar `publishWebhookEvent(tx, order, from, to)` depois do insert no histórico e antes de reler o pedido (`:169`) | 001 |
| I2 | `src/modules/orders/order.service.ts:24` | `type TxClient = Prisma.TransactionClient` (local, não exportado) | **Reaproveitar o tipo.** O módulo de webhooks usa `Prisma.TransactionClient` diretamente, sem import cruzado | 001 |
| I3 | `src/app.ts:26-52`, `:67` | `buildControllers` liga repositório → serviço → controller à mão; o router é montado em `/api/v1` | **Estender.** Instanciar `WebhookRepository`, `WebhookService` e `WebhookController`, e passar o publisher ao `OrderService` (`:43`) | 008 |
| I4 | `src/routes/index.ts:13-19`, `:24-28` | O tipo `Controllers` e `router.use` por módulo | **Estender.** Adicionar `webhooks` em `Controllers` e montar `/webhooks` e `/admin/webhooks` | 008 |
| I5 | `src/shared/errors/http-errors.ts:3-60`, `src/shared/errors/index.ts` | `AppError` e subclasses. `BadRequestError`, `ConflictError` e `UnprocessableEntityError` aceitam código; `NotFoundError` (`:27`) e `ValidationError` (`:9`) **fixam** o código | **Criar ao lado.** `src/modules/webhooks/webhook.errors.ts`, com subclasses para os 404 com código `WEBHOOK_*`; reaproveitar as classes que aceitam código | 008 |
| I6 | `src/middlewares/auth.middleware.ts:27`, `:49` | `authenticate` e `requireRole(...roles)`; o `AuthUser` tem `id`, `email` e `role` | **Reaproveitar sem mudar.** `authenticate` em todas as rotas; `requireRole('ADMIN')` nas rotas admin | 004, 008 |
| I7 | `src/middlewares/validate.middleware.ts:11` | Faz o parse Zod de body, query e params; um erro vira `ValidationError` (`VALIDATION_ERROR`) | **Reaproveitar sem mudar.** Os schemas ficam em `webhook.schemas.ts` | 008 |
| I8 | `src/middlewares/error.middleware.ts:14-62` | Trata `AppError`, `ZodError`, P2002 e P2025, e loga o resto com `requestId` | **Reaproveitar sem mudar** na API. O worker **não** passa por ele | 008 |
| I9 | `src/shared/logger/index.ts:4-11`, `:13`, `:20` | `redactPaths` sem secret; `service: 'order-management-api'` fixo | **Estender.** Acrescentar caminhos de secret e assinatura aos `redactPaths`; o worker usa `logger.child({ service: 'webhook-worker' })` | 006, 008 |
| I10 | `src/server.ts:6-27` | Bootstrap mais shutdown em SIGINT/SIGTERM com `prisma.$disconnect()` | **Criar ao lado.** `src/worker.ts` no mesmo molde | 002 |
| I11 | `src/config/database.ts:4-10` | `createPrismaClient()` e o singleton `prisma` | **Reaproveitar.** O worker chama `createPrismaClient()` e tem a própria instância | 002 |
| I12 | `src/config/env.ts:3-10` | Schema Zod do env, sem variável de webhook | **Estender** com as variáveis novas (ver a seção 6) | 002, 004, 006 |
| I13 | `prisma/schema.prisma:40-53`, `:74-97` | `Customer` e `Order`; PKs `String @id @default(uuid()) @db.Char(36)`; sem tabela de eventos | **Estender.** Quatro modelos novos, a relação em `Customer` e uma migração nova em `prisma/migrations/` | 001, 004 |
| I14 | `tests/setup.ts:8-16` | `deleteMany` numa lista fixa de tabelas | **Estender.** Limpar as tabelas novas **antes** de `order` e `customer` | 008 |
| I15 | `package.json:10-21` | Scripts `dev`, `build`, `start` etc., sem worker | **Estender** com `worker` e `dev:worker` | 002 |
| I16 | `src/shared/http/response.ts:22` | `paginated(data, page, pageSize, total)`, que devolve `{ data, pagination }` | **Reaproveitar** nas listagens | 008 |
| I17 | `src/middlewares/request-logger.middleware.ts:6-8` | Gera e propaga `X-Request-Id` | **Reaproveitar** para correlação na API | — |

**Recomendação:** todos os 17 entram no FDD. O enunciado pede no mínimo 4 e o prompt, 6.

**Bloqueio de segurança que o FDD precisa citar (não é integração):** `POST /auth/register` aceita `role: 'ADMIN'` (`src/modules/auth/auth.schemas.ts:7`, `src/modules/auth/auth.routes.ts:10`). Isso entra como RFC-RISK-03.

---

## 2. Endpoints

Todas as rotas ficam sob `/api/v1` (`src/app.ts:67`) e exigem `authenticate`.

| # | Método e rota | Papel | O que faz | Origem |
|---|---|---|---|---|
| E1 | `POST /api/v1/webhooks` | qualquer autenticado | Cadastra o webhook com `url` e lista de status; devolve a secret **só aqui** | [09:31] Marcos; papel em [09:37] Sofia |
| E2 | `GET /api/v1/webhooks?customerId=` | qualquer autenticado | Lista os webhooks de um customer | [09:33] Bruno. A rota e o filtro por query são **proposto (RFC-QA-03)** |
| E3 | `GET /api/v1/webhooks/:id` | qualquer autenticado | Detalhe de um webhook, sem a secret | **proposto (lacuna):** padrão dos outros módulos (`order.routes.ts:17`) |
| E4 | `PATCH /api/v1/webhooks/:id` | qualquer autenticado | Edita a url, a lista de status e o estado ativo | [09:33] Bruno |
| E5 | `DELETE /api/v1/webhooks/:id` | qualquer autenticado | Remove o webhook | [09:33] Bruno |
| E6 | `POST /api/v1/webhooks/:id/rotate-secret` | qualquer autenticado | Gera uma secret nova; a antiga vale por mais 24h | Rotação "pela API" em [09:21] Sofia. A rota é **proposto** |
| E7 | `GET /api/v1/webhooks/:id/deliveries` | qualquer autenticado | Últimas 100 entregas: sucesso ou falha, payload, response, tempo de resposta | [09:34] Marcos |
| E8 | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` | **ADMIN** | Recoloca o evento da DLQ como pendente na outbox e audita quem fez | [09:18] Diego, [09:35] Diego, [09:36] Larissa, Sofia |
| E9 | `GET /api/v1/admin/webhooks/dead-letter` | **ADMIN** | Lista a DLQ para descobrir o `:id` do replay | **proposto (lacuna):** "sem listagem ninguém sabe qual `:id` reprocessar" (diagnóstico) |
| S1 | `POST <url do cliente>` (saída) | — | Envia o evento: payload em snapshot mais os headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type` | [09:43–09:45] Diego, Sofia |

**Convenção de nomes:**
- os endpoints da API usam camelCase, como os schemas atuais (`order.schemas.ts:11-16`);
- o payload de saída usa snake_case, como foi ditado na reunião ([09:43] Diego);
- a diferença fica registrada no FDD.

---

## 3. Catálogo de erros

**Códigos citados na reunião** ([09:28] Bruno; prefixo em [09:29] Larissa):

| Código | HTTP | Quando | Classe |
|---|---|---|---|
| `WEBHOOK_NOT_FOUND` | 404 | O `:id` do webhook não existe | **Subclasse nova** `WebhookNotFoundError extends AppError`, porque `NotFoundError` fixa `NOT_FOUND` (`http-errors.ts:27-31`) |
| `WEBHOOK_INVALID_URL` | 400 | A URL aponta para um host proibido (localhost, IP privado, link-local). Ver nota | `BadRequestError(msg, 'WEBHOOK_INVALID_URL')` (`http-errors.ts:3`) |
| `WEBHOOK_SECRET_REQUIRED` | 422 | O worker tenta assinar sem secret disponível (inconsistência de dados). Ver nota | `UnprocessableEntityError(msg, 'WEBHOOK_SECRET_REQUIRED')`, mas registrado como falha de entrega, não como resposta HTTP |

**Nota sobre o `WEBHOOK_INVALID_URL`:** a regra "https obrigatório" foi decidida como validação no schema Zod ([09:23] Sofia). Só que o `validate` converte qualquer erro Zod em `VALIDATION_ERROR` (`validate.middleware.ts`, `ValidationError` em `http-errors.ts:9-13`). Proposta: http é recusado com `VALIDATION_ERROR`, como decidido, e o `WEBHOOK_INVALID_URL` fica para a checagem de host no service (lacuna SSRF).

**Nota sobre o `WEBHOOK_SECRET_REQUIRED`:** a secret é gerada pela plataforma ([09:31] Marcos), então o cliente nunca envia uma. O código foi citado sem cenário definido. Proposta: usar o código só para a falha interna descrita acima.

**Códigos propostos:**

| Código | HTTP | Quando | Classe |
|---|---|---|---|
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | O `customerId` do cadastro não existe | Subclasse nova de `AppError` |
| `WEBHOOK_INVALID_EVENT_FILTER` | 400 | A lista de status está vazia ou tem duplicados | `BadRequestError` |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | O `:id` da DLQ não existe | Subclasse nova de `AppError` |
| `WEBHOOK_ALREADY_REPLAYED` | 409 | O item da DLQ já foi reprocessado | `ConflictError(msg, 'WEBHOOK_ALREADY_REPLAYED')` |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | — (motivo de DLQ) | O payload passa de 64KB (limite em [09:24] Larissa) | Motivo gravado na DLQ (ver D8) |

**Falhas do worker** (viram motivo da entrega ou da DLQ, não resposta HTTP; todas propostas): `WEBHOOK_DELIVERY_TIMEOUT` (estouro de 10s, [09:42]), `WEBHOOK_DELIVERY_HTTP_ERROR` (resposta não-2xx) e `WEBHOOK_DELIVERY_NETWORK_ERROR` (DNS, conexão recusada, TLS).

---

## 4. Fluxos

| # | Fluxo | Exigido por | Passos principais | Estados |
|---|---|---|---|---|
| F1 | Criação do evento na outbox | Enunciado | `changeStatus` → `publishWebhookEvent(tx, …)` → busca os webhooks ativos do customer cujo filtro contém `to` → uma linha por webhook com o payload em snapshot → commit ou rollback conjunto | — → `PENDING` |
| F2 | Processamento pelo worker | Enunciado | A cada 2s, reivindica um lote de `PENDING` com `next_attempt_at <= now()` → `PROCESSING` → assina e envia → registra a entrega → `DELIVERED` ou agenda retry | `PENDING` → `PROCESSING` → `DELIVERED` |
| F3 | Retry | Enunciado | Uma falha (timeout, não-2xx ou rede) incrementa `attempts` e calcula `next_attempt_at` por 1m/5m/30m/2h/12h | `PROCESSING` → `FAILED` (aguardando retry) → `PENDING` |
| F4 | DLQ e replay | Enunciado | Esgotados os retries, a linha vai para `webhook_dead_letter` e sai da outbox; o replay ADMIN recria a linha `PENDING` com o mesmo `event_id` e audita | `FAILED` → DLQ → `PENDING` |
| F5 | Rotação de secret | ADR-006 | Gera uma secret nova; a anterior vale por 24h; durante a carência o envio leva duas assinaturas | — |

Os estados `PENDING`, `PROCESSING`, `FAILED` e `DELIVERED` vêm de "pendente, processando, falhou, entregue" ([09:08] Diego).

---

## 5. Modelo de dados

Padrão do esquema: `String @id @default(uuid()) @db.Char(36)`, datas `DateTime`, `@@map` em snake_case plural (`schema.prisma:26`, `:37`, `:96`).

**`webhook_endpoints`** (configuração)
- **Citados na reunião:** `id` (UUID); `customer_id` (FK para `customers`, [09:21]); `url` ([09:21]); `secret` ([09:21]); `events` (lista de status, [09:33]); `active` ([09:21]).
- **Propostos:** `previous_secret` e `previous_secret_expires_at` (rotação, F5); `created_at` e `updated_at`.

**`webhook_outbox`**
- **Citados na reunião:** `id` (UUID, [09:51]); `event_id` (UUID do `X-Event-Id`, [09:25]); `payload` (JSON em snapshot, [09:52]); `status` ([09:08]); `created_at` ([09:08]).
- **Propostos:**
  - `webhook_id` (FK, uma linha por evento × webhook, D3);
  - `order_id` (sem FK, D10);
  - `attempts`, `next_attempt_at`, `locked_at` e `last_error`;
  - `created_at` como `DATETIME(3)` mais a coluna `seq BIGINT AUTO_INCREMENT UNIQUE` para desempate (D5).
- **Índices:** `status` e `created_at` são citados ([09:08]); o índice composto `(status, next_attempt_at, seq)` e o índice `(order_id, webhook_id)` são propostos.

**`webhook_dead_letter`**
- **Citados na reunião:** `payload`, motivo da falha e timestamp ([09:18]).
- **Propostos:**
  - `id`, `event_id`, `webhook_id`, `order_id` e `attempts`;
  - `replayed_at` e `replayed_by_id` (auditoria, [09:36] Sofia).

**`webhook_deliveries`** (tabela não citada na reunião; o endpoint E7 depende dela; lacuna 5 do diagnóstico)
- **Derivados de [09:34] Marcos:** sucesso ou falha, payload, response e tempo de resposta.
- **Propostos:**
  - `id`, `webhook_id`, `event_id`, `attempt` e `http_status`;
  - `response_body` truncado em 4KB;
  - `created_at`.

---

## 6. Pontos não decididos: valores padrão propostos

| # | Ponto | Valor padrão proposto | Justificativa | Ref. | Quem valida |
|---|---|---|---|---|---|
| D1 | `customer_id` no body ou no path | `customerId` no **body** do `POST`; filtro por **query** no `GET` | As rotas seguem o recurso `webhooks`, como os outros módulos, sem aninhar em `customers` | RFC-QA-03 | Larissa, Bruno |
| D2 | "5 tentativas" | 1 envio imediato mais **5 retries** (6 chamadas) | Os 5 intervalos somam 876 min ≈ 14,6h, o que bate com "quase 15 horas" ([09:17] Diego) | RFC-QA-04 | Diego |
| D3 | Granularidade da outbox | **Uma linha por evento × webhook**, cada linha com `event_id` próprio | Permite retry, status e DLQ independentes por endpoint; o cliente deduplica por endpoint | RFC-QA-07 | Diego, Bruno |
| D4 | Retry × ordem | Antes de enviar, o worker **pula** uma linha se houver linha anterior (`seq` menor) do mesmo `order_id` e `webhook_id` ainda não entregue nem na DLQ | Mantém a ordem por pedido decidida no ADR-003. O bloqueio fica restrito ao par pedido × endpoint | RFC-QA-06 | Diego, Larissa |
| D5 | Desempate de `created_at` com PK UUID | Coluna `seq` auto-incremento (não é PK) como critério de ordem | Preserva a PK UUID decidida em [09:51] | Lacuna (diagnóstico) | Diego |
| D6 | Timestamp fora do HMAC | **Seguir o ADR-006:** assinar só o corpo. A função de assinatura fica isolada para incluir `X-Timestamp` se a Sofia pedir na revisão | Não contradiz a decisão; deixa a correção barata | RFC-QA-05 | Sofia |
| D7 | Formato da assinatura e da rotação | `X-Signature: sha256=<hex>`. Durante a carência de 24h: `sha256=<nova>,sha256=<antiga>` | Permite ao cliente validar com qualquer das duas secrets | Lacuna (diagnóstico) | Sofia |
| D8 | Limite de 64KB | Checar em `publishWebhookEvent`. Se passar do limite, a linha vai **direto para a DLQ** com o motivo `WEBHOOK_PAYLOAD_TOO_LARGE`, na mesma transação, **sem** reverter a mudança de status | "Erro em vez de truncar" ([09:23] Sofia) sem bloquear o pedido (RFC-RISK-06) | RFC-RISK-06 | Sofia, Larissa |
| D9 | O que conta como sucesso | Só 2xx. Redirects **não** são seguidos (3xx = falha). Toda falha entra no retry | Simples, e evita SSRF por redirect | Lacuna (diagnóstico) | Diego, Sofia |
| D10 | Hard delete do pedido | A outbox guarda `order_id` **sem FK**. O snapshot basta para enviar | O pedido pode ser apagado (`DELETE /orders/:id`) sem perder evento já gerado | Lacuna (diagnóstico) | Bruno |
| D11 | Exclusão do webhook | `DELETE` apaga o endpoint; outbox e entregas em cascata; a DLQ mantém as linhas com `webhook_id` nulo | Bruno pediu remover ([09:33]); a DLQ preserva a evidência ([09:18]) | Lacuna (diagnóstico) | Bruno |
| D12 | Filtro vazio | Proibido (`min(1)` no Zod) | Evita a ambiguidade "todos × nenhum" | Lacuna (diagnóstico) | Marcos |
| D13 | Replay | Mesmo `event_id`, `attempts = 0`, `next_attempt_at = now()`, mais `replayed_at` e `replayed_by_id` na DLQ e um log de auditoria | A deduplicação no cliente continua funcionando (ADR-005) | ADR-004 | Larissa, Sofia |
| D14 | Travamento em `PROCESSING` | Reivindicar só linhas com `locked_at` nulo ou mais antigo que 60s | 60s > timeout de 10s × margem | Lacuna (diagnóstico) | Diego |
| D15 | Garantir um único worker | `SELECT GET_LOCK('webhook-worker', 0)` no início; sem o lock, o processo sai com log | Protege a premissa do ADR-003 contra deploy duplicado | Lacuna; RFC-QA-02 | Diego |
| D16 | Tamanho do lote | 10 | "Batch pequeno" ([09:08] Diego) | Lacuna | Diego |
| D17 | Guarda da secret | Cifrada em repouso com AES-256-GCM (`node:crypto`), chave em `WEBHOOK_SECRET_ENCRYPTION_KEY` | Precisa ser recuperável para assinar, então não pode ser hash | Lacuna (diagnóstico) | Sofia |
| D18 | Variáveis de ambiente | `WEBHOOK_POLL_INTERVAL_MS=2000`, `WEBHOOK_BATCH_SIZE=10`, `WEBHOOK_HTTP_TIMEOUT_MS=10000`, `WEBHOOK_SECRET_ENCRYPTION_KEY` | Valores dos ADRs, configuráveis no `env.ts` | ADR-002, 004, 006 | Diego |
| D19 | Tipos de evento | Só `order.status_changed`. A criação do pedido não gera evento, porque o gancho fica só em `changeStatus` | [09:40] Bruno, [09:43] Diego | — | Marcos |
| D20 | `timestamp` do payload | Momento da mudança de status. O `X-Timestamp` é o momento do envio ([09:44]) | Consistente com o snapshot ([09:52]) | Lacuna | Diego |
| D21 | Isolamento por cliente | **Fica como decidido** (CRUD aberto, [09:37]) e é registrado como risco | Mudar `User` está fora do que a reunião decidiu | RFC-QA-08 | Sofia, Marcos |

---

## 7. Observabilidade existente

| Item | Existe hoje? | Onde |
|---|---|---|
| Log estruturado | Sim, Pino com timestamp ISO e `redact` | `src/shared/logger/index.ts:13-30` |
| Request id | Sim: lê ou gera `X-Request-Id`, devolve no header e loga | `src/middlewares/request-logger.middleware.ts:6-24` |
| Log de erro não tratado | Sim, com `requestId` | `src/middlewares/error.middleware.ts:57-60` |
| Métricas | **Não**: nenhuma biblioteca no `package.json` | — |
| Tracing distribuído | **Não**: nenhuma biblioteca, nem OpenTelemetry | — |

**O que falta, a propor no FDD sem infraestrutura nova:**
- **Métricas:** eventos de log com contadores, por exemplo `webhook_delivery_succeeded`, `webhook_delivery_failed` e `webhook_dead_lettered`. O worker loga um `webhook_worker_stats` periódico com o tamanho da outbox pendente, o tamanho da DLQ e o atraso do evento mais antigo, lidos por SQL.
- **Tracing:** correlação por `event_id` em todas as linhas de log e tabelas. A outbox ganha a coluna `request_id` (proposto) com o `X-Request-Id` da requisição que mudou o status. Para isso, `changeStatus` precisa receber o `requestId`, uma mudança de assinatura em `order.service.ts:126` e em `order.controller.ts`.

---

## Contradições a registrar no FDD

- **Estoque.** Reunião: a transação "decrementa stock_quantity" em toda mudança ([09:04] Bruno). Código: só debita em `PENDING → PAID` e só devolve no cancelamento (`order.status.ts:29`, `:33`).
- **https × código de erro.** Reunião: http recusado "no schema Zod" ([09:23] Sofia) e um código `WEBHOOK_INVALID_URL` ([09:28] Bruno). Código: um erro Zod sempre vira `VALIDATION_ERROR` (`validate.middleware.ts`, `http-errors.ts:9-13`). Ver a nota da seção 3.
