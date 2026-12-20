# ADR-008: Reuso dos padrões existentes do projeto no módulo de webhooks

- **Status:** Aceito
- **Data:** não consta na reunião (reunião de quinta-feira, 09:00)
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma)
- **Relacionados:** [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-separado-em-polling.md), [ADR-004](./ADR-004-retry-com-backoff-e-dlq.md), [ADR-006](./ADR-006-hmac-sha256-com-secret-por-endpoint.md)

## Contexto

O projeto é um monólito modular em camadas, `routes → controller → service → repository`. Cada domínio fica em `src/modules/<dominio>` com controller, service, repository, routes e schemas ([09:27] Bruno), como em `src/modules/orders/`. As dependências são ligadas à mão em `buildControllers` (`src/app.ts:26`) e as rotas são montadas em `buildApiRouter` (`src/routes/index.ts:21`).

Os padrões transversais já existentes são:

- **Erros:** `AppError(message, statusCode, errorCode, details)` (`src/shared/errors/app-error.ts:3`) e subclasses em `src/shared/errors/http-errors.ts`. `ConflictError` (`:33`) e `UnprocessableEntityError` (`:39`) aceitam código customizado. `InvalidStatusTransitionError` (`:45`) e `InsufficientStockError` (`:55`) fixam `INVALID_STATUS_TRANSITION` e `INSUFFICIENT_STOCK`.
- **Tratamento centralizado:** `errorMiddleware` (`src/middlewares/error.middleware.ts:14`), registrado em `src/app.ts:73`, trata `AppError`, `ZodError` e erros conhecidos do Prisma.
- **Validação:** `validate({ body, query, params })` com Zod (`src/middlewares/validate.middleware.ts:11`).
- **Autorização:** `authenticate` (`src/middlewares/auth.middleware.ts:27`) e `requireRole(...)` (`auth.middleware.ts:49`).
- **Logs:** Pino via `createLogger()` (`src/shared/logger/index.ts:13`).
- **Paginação:** `paginated()` (`src/shared/http/response.ts:22`).

## Decisão

Larissa: "Decisão: reuso máximo do que já existe. AppError, Pino, error middleware, padrão de módulos, padrão de schemas Zod, padrão de códigos de erro. Webhook fica como módulo igual aos outros." ([09:30] Larissa).

1. **Módulo** `src/modules/webhooks` com a mesma estrutura dos demais ([09:27] Bruno). A lógica do worker fica no módulo, em `webhook.worker.ts` ou `webhook.processor.ts`, e o entry point em `src/worker.ts` ([09:28] Bruno; ver [ADR-002](./ADR-002-worker-separado-em-polling.md)).
2. **Erros** derivados de `AppError`, com códigos de prefixo **`WEBHOOK_`**, por exemplo `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno; [09:29] Larissa: "Prefixo WEBHOOK_ pra tudo do módulo.").
3. **`errorMiddleware`** sem alteração: "vai pegar nossos erros sem precisar mudar nada" ([09:29] Bruno).
4. **Logger Pino**, sem biblioteca nova ([09:29] Bruno).
5. **Schemas Zod** com o `validate` existente ([09:30] Larissa), inclusive a regra de URL `https` ([09:23] Sofia).
6. **`requireRole('ADMIN')`** no endpoint de replay da DLQ ([09:36] Larissa; ver [ADR-004](./ADR-004-retry-com-backoff-e-dlq.md)). O restante do CRUD aceita qualquer usuário autenticado "por enquanto" ([09:37] Sofia).

## Alternativas Consideradas

### Estrutura, logger ou tratamento de erros próprios para o módulo de webhooks (não discutida na reunião)
- Daria liberdade ao módulo, mas criaria um segundo padrão para o mesmo projeto. A reunião não discutiu essa opção. A decisão foi direto pelo reuso ([09:29] Bruno: "Não vamos botar nada novo.").

## Consequências

### Positivas
- Curva de aprendizado baixa: o módulo é igual aos demais.
- O formato de erro da API fica consistente, com o mesmo `errorMiddleware`.
- Nenhuma dependência nova.

### Negativas
- Os padrões atuais foram feitos para HTTP. O worker não passa pelo `errorMiddleware` e precisa de tratamento de erro próprio ([ADR-002](./ADR-002-worker-separado-em-polling.md)).
- O logger tem `service: 'order-management-api'` fixo (`src/shared/logger/index.ts:20`). O worker precisa de outro nome ou de um logger filho.
- `NotFoundError` fixa o código `NOT_FOUND` (`http-errors.ts:27-31`), então `WEBHOOK_NOT_FOUND` exige uma subclasse nova de `AppError` ou o uso direto dele.

### Trade-off
Aceitamos adaptar padrões pensados para HTTP (erros, logger) ao worker em troca de consistência com o restante do projeto e de nenhuma dependência nova.

## Questões em aberto

- **Logs de secret:** os `redactPaths` (`src/shared/logger/index.ts:4-11`) não cobrem campos de secret ([ADR-006](./ADR-006-hmac-sha256-com-secret-por-endpoint.md)).
- **Scripts:** faltam `worker` e `dev:worker` no `package.json` (`package.json:10-21`).
- **Testes:** `tests/setup.ts:9-15` limpa as tabelas numa lista fixa. As tabelas novas precisam entrar nessa lista.
- **Isolamento por cliente:** com o CRUD aberto a qualquer usuário autenticado e sem vínculo entre `User` e `Customer` (`prisma/schema.prisma:25-38`), um usuário pode ver ou alterar webhooks de outro cliente. O `customer_id` vai "no body ou no path" ([09:32] Larissa), e a escolha não foi feita.

**Encaminhamento no FDD:** o [FDD](../FDD.md) propõe respostas, marcadas "(proposto)" e pendentes de validação, para: logs de secret (FDD-INT-11), scripts (FDD-INT-14) e testes (FDD-INT-13). Segue aberto: isolamento por cliente (RFC-QA-08).

## Referências

- Reunião: [09:23] Sofia; [09:27] Bruno; [09:28] Bruno; [09:29] Larissa, [09:29] Bruno; [09:29] Diego, [09:30] Bruno; [09:30] Larissa; [09:32] Larissa; [09:36] Larissa; [09:37] Sofia; [09:48] Larissa.
- Código: `src/app.ts:26`, `:73`; `src/routes/index.ts:21`; `src/shared/errors/app-error.ts:3`; `src/shared/errors/http-errors.ts:27`, `:33`, `:39`, `:45`, `:55`; `src/middlewares/error.middleware.ts:14`; `src/middlewares/validate.middleware.ts:11`; `src/middlewares/auth.middleware.ts:27`, `:49`; `src/shared/logger/index.ts:4-11`, `:13`, `:20`; `src/shared/http/response.ts:22`; `tests/setup.ts:9-15`; `package.json:10-21`.
