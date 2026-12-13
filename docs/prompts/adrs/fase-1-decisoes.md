# Fase 1: decisões identificadas para os ADRs

> Prompt: [`adrs.md`](./adrs.md), fase 1 executada na versão 1.1.0 e gravada no formato da 1.2.0.
> Data: 2026-12-13.
> Fonte: resumo `docs/prompts/first_interactions/transcricao-resumo.md`, sem fallback para a transcrição. Linhas de código conferidas uma a uma.

## Decisões obrigatórias

| # | Decisão (1 frase) | Quem decidiu / momento | Alternativas mencionadas ou descartadas | Ganchos no código | Vira ADR? |
|---|---|---|---|---|---|
| 1 | Evento gravado em `webhook_outbox` no MySQL existente, na mesma transação do `changeStatus`. Falha na gravação gera rollback. | [09:06] Diego, [09:08] Larissa, [09:40] Bruno, [09:41] Diego, [09:48] Larissa | Síncrono ([09:04] Bruno, [09:06] Diego); Redis Streams/Cluster ([09:07] Larissa, Diego); injetar repository ([09:41] Diego) | `order.service.ts:24`, `:126`, `:131`, `:158`, `:159`; `order.status.ts:29`, `:33` | Sim, ADR-001 |
| 2 | Retry 5× em 1m/5m/30m/2h/12h, depois `webhook_dead_letter` (payload, motivo, timestamp), com replay manual por ADMIN | [09:17] Larissa, [09:17–09:18] Larissa, Diego, [09:19] Larissa, [09:36] Larissa | Retry indefinido ([09:15] Diego); 3 tentativas ([09:16] Bruno → Diego); "failed" na outbox ([09:17] Larissa) | `auth.middleware.ts:49`; `user.routes.ts:15` | Sim, ADR-004 |
| 3 | HMAC-SHA256 do corpo em `X-Signature`; secret por endpoint, gerada pela plataforma; rotação com 24h de carência | [09:22] Sofia, [09:21] Sofia, [09:31] Marcos | Secret global ([09:21] Sofia) | `logger/index.ts:4-11` (sem `*.secret`) | Sim, ADR-006 |
| 4 | Entrega at-least-once com `X-Event-Id` (UUID gerado na inserção na outbox) e deduplicação no cliente | [09:24–09:25] Diego, [09:26] Larissa | Exactly-once ([09:25] Diego) | `schema.prisma:26`; `package.json:32` | Sim, ADR-005 |
| 5 | Worker em processo separado (`src/worker.ts`, `npm run worker`), polling de 2s, `PrismaClient` próprio | [09:10] Larissa, [09:11] Diego, Larissa, [09:29–09:30] Diego, Bruno | Trigger ([09:09] Bruno → Diego); worker na API ([09:11] Diego) | `server.ts:1-27`; `database.ts:4`; `package.json:10-21` | Sim, ADR-002 |
| 6 | Reuso dos padrões: módulo `src/modules/webhooks`, `AppError`, `WEBHOOK_*`, `requireRole`, `validate`/Zod, Pino, `errorMiddleware` | [09:29] Larissa, [09:30] Larissa | Nenhuma discutida | `app-error.ts:3`; `http-errors.ts:27-55`; `error.middleware.ts:14`; `validate.middleware.ts:11`; `auth.middleware.ts:49`; `logger/index.ts:13`, `:20`; `app.ts:26`, `:73`; `tests/setup.ts:9-15` | Sim, ADR-008 |

## Decisões secundárias candidatas

| Candidata | Origem | Recomendação |
|---|---|---|
| Single-worker e ordem só por `order_id` | [09:12] Diego, [09:13] Larissa, [09:14] Marcos | ✅ ADR-003. Limitação explícita, e a tensão principal com o retry. |
| Contrato do evento: payload snapshot, campos e headers | [09:43–09:45] Diego, Sofia; [09:52] Larissa, Diego, Bruno | ✅ ADR-007. Contrato público com os clientes, com alternativa real descartada. |
| Timeout de 10s | [09:42] Sofia, Diego | ❌ Parâmetro dentro do ADR-004 |
| Rotação de secret | [09:21–09:22] Sofia | ❌ Parte do ADR-006 |
| Filtro de status na inserção | [09:34] Bruno, Diego | ❌ Detalhe do ADR-001 |
| `customer_id` fora do JWT | [09:32] Larissa | ❌ Decisão de API, vai para o RFC/FDD |
| 64KB / https | [09:23–09:24] Sofia, Larissa | ❌ Requisito não funcional, nas palavras da Larissa |

## Descartado ou adiado

| Item | Situação | Origem |
|---|---|---|
| Disparo síncrono | Descartado | [09:04] Bruno, [09:06] Diego |
| Redis Streams / Cluster | Descartado | [09:07] Larissa, Diego |
| Trigger do banco | Descartado | [09:09] Diego |
| Worker no processo da API | Descartado | [09:11] Diego |
| Vários workers (partição / lock) | Adiado | [09:12–09:13] Diego |
| Ordem global | Descartado | [09:13] Larissa, [09:14] Marcos |
| Retry indefinido / 3 tentativas | Descartado | [09:15], [09:16] Diego |
| DLQ como "failed" na outbox | Descartado | [09:17] Larissa, Diego |
| Secret global | Descartado | [09:21] Sofia |
| Truncar payload | Descartado | [09:23] Sofia |
| Exactly-once | Descartado | [09:25] Diego |
| Filtro no envio | Descartado | [09:34] Bruno |
| Injetar repository no `OrderService` | Descartado | [09:41] Diego |
| Items no payload / renderizar no envio | Descartado | [09:43] Diego, [09:52] Larissa |
| Id auto-incremental | Descartado | [09:51] Larissa |
| Arquivamento após ~30 dias | Fora do escopo | [09:08] Diego |
| Email de falha | Próxima fase | [09:37] Larissa |
| Rate limiting de saída | Observar | [09:39] Diego, Larissa |
| Dashboard | Fora do escopo | [09:40] Larissa |
| Restringir CRUD por role | Adiado | [09:37] Sofia |

## Lacunas do diagnóstico por ADR

| ADR | Lacunas |
|---|---|
| 001 | Granularidade evento × webhook; tabela de entregas; 64KB dentro da transação; `changeStatus` sem `FOR UPDATE`; hard delete × FK; retenção |
| 002 | Lease de `processando`; tamanho do lote; shutdown no meio do envio; env vars; erro fora do `errorMiddleware` |
| 003 | Retry × ordem; desempate de `created_at` com UUID; garantir worker único |
| 004 | 5 ou 6 chamadas; "exponencial" com valores fixos; jitter; o que é falha; replay e `event_id`; `GET` da DLQ; auditoria; `/auth/register` aceita ADMIN |
| 005 | `X-Event-Id` entre endpoints; replay preserva o id |
| 006 | Timestamp fora da assinatura; codificação; tolerância; dupla assinatura na rotação; cifra em repouso; quem rotaciona; SSRF; isolamento por cliente |
| 007 | Campos básicos; snake × camel; `timestamp` do evento ou do envio; versão; `event_type`; criação/exclusão; 64KB; filtro vazio |
| 008 | `redactPaths`; logger do worker; scripts; `tests/setup.ts`; isolamento por cliente |

**Contradição registrada:** a reunião diz que o estoque é decrementado em toda mudança ([09:04] Bruno). O código só debita em `PENDING → PAID` e só devolve em `PAID|PROCESSING → CANCELLED` (`order.status.ts:29`, `:33`).

## ADRs a criar na fase 2

| # | Título | Arquivo |
|---|---|---|
| 001 | Padrão Outbox no MySQL | `ADR-001-outbox-no-mysql.md` |
| 002 | Worker separado em polling de 2s | `ADR-002-worker-separado-em-polling.md` |
| 003 | Worker único e ordem por pedido | `ADR-003-worker-unico-e-ordem-por-pedido.md` |
| 004 | Retry com backoff e DLQ | `ADR-004-retry-com-backoff-e-dlq.md` |
| 005 | Entrega at-least-once com `X-Event-Id` | `ADR-005-entrega-at-least-once-com-x-event-id.md` |
| 006 | HMAC-SHA256 com secret por endpoint | `ADR-006-hmac-sha256-com-secret-por-endpoint.md` |
| 007 | Contrato do evento: payload e headers | `ADR-007-contrato-do-evento-payload-e-headers.md` |
| 008 | Reuso dos padrões do projeto | `ADR-008-reuso-dos-padroes-do-projeto.md` |
