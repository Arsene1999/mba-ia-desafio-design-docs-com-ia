# Fase 1: insumos para o RFC

> Prompt: [`rfc.md`](./rfc.md), versão 2.1.0.
> Data: 2026-12-13.
> Fonte da reunião: resumo `docs/prompts/first_interactions/transcricao-resumo.md`, sem fallback para a transcrição.
> ADRs: 8 lidos em `docs/adrs/` (já existiam, nenhum foi gerado). Também foram lidos a `fase-1-decisoes.md` dos ADRs e o diagnóstico exploratório.

## 1. Metadados candidatos

| Campo | Valor | Origem |
|---|---|---|
| Nome da feature | Sistema de Webhooks de Notificação de Pedidos | Cabeçalho do resumo (título da reunião) |
| Autor | Larissa (Tech Lead), que disse que vai abrir o doc de design da feature | [09:50] Larissa |
| Data da reunião | Não consta na reunião (só "quinta-feira às 09:00") | Cabeçalho do resumo |
| Revisores | Larissa (Tech Lead, conduziu a reunião); Marcos (Product Manager); Bruno (Engenheiro Pleno, time de Pedidos); Diego (Engenheiro Sênior, time de Plataforma); Sofia (Engenheira de Segurança) | Cabeçalho do resumo |

## 2. Mapa decisão → ADR

| Decisão (1 frase) | ADR |
|---|---|
| O evento é gravado numa outbox no MySQL existente, na mesma transação da mudança de status, e uma falha na gravação reverte a mudança | [ADR-001](../../adrs/ADR-001-outbox-no-mysql.md) |
| Um worker em processo separado lê a outbox por polling a cada 2s | [ADR-002](../../adrs/ADR-002-worker-separado-em-polling.md) |
| Roda um único worker, e a ordem é garantida só por pedido, sem ordem global | [ADR-003](../../adrs/ADR-003-worker-unico-e-ordem-por-pedido.md) |
| Retry em 5 tentativas (1m/5m/30m/2h/12h) e timeout de 10s; depois, DLQ em tabela separada com replay manual por ADMIN | [ADR-004](../../adrs/ADR-004-retry-com-backoff-e-dlq.md) |
| Entrega at-least-once, com `X-Event-Id` para o cliente deduplicar | [ADR-005](../../adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Assinatura HMAC-SHA256 do corpo, secret por endpoint e rotação com 24h de carência | [ADR-006](../../adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md) |
| Payload enxuto, gravado como snapshot na inserção, com headers padronizados | [ADR-007](../../adrs/ADR-007-contrato-do-evento-payload-e-headers.md) |
| Módulo novo seguindo os padrões existentes (erros, logs, validação, autorização) | [ADR-008](../../adrs/ADR-008-reuso-dos-padroes-do-projeto.md) |

**Fora dos ADRs (entram no RFC só como limite de escopo, com timestamp):**
- o `customer_id` vem no body ou no path, nunca do JWT ([09:32] Larissa);
- o CRUD de configuração aceita qualquer usuário autenticado ([09:37] Sofia).

## 3. Alternativas candidatas (descartadas na reunião)

| # | Alternativa | Levantou / descartou | Motivo dito | Trade-off | ADR | Recomendo? |
|---|---|---|---|---|---|---|
| A | Disparo HTTP síncrono no service de pedidos | [09:03] Larissa / [09:04] Bruno, [09:06] Diego | A transação já é pesada; um cliente lento travaria outros pedidos; não dá para desfazer a mudança de status | Ganharíamos latência mínima e nenhum componente novo, mas a disponibilidade da mudança de status ficaria presa à de cada cliente | ADR-001 | ✅ |
| B | Redis Streams / Redis Cluster | [09:07] Larissa / [09:07] Diego | Infraestrutura nova; "overengineering" para um time pequeno | Ganharíamos um mecanismo de fila dedicado, sem polling no banco, mas com mais infraestrutura e operação, e sem atomicidade com a transação do MySQL | ADR-001 | ✅ |
| C | Trigger do banco para acionar o envio | [09:09] Bruno / [09:09] Diego | O MySQL não tem `NOTIFY/LISTEN`; uma trigger não notifica processo externo | Ganharíamos reação imediata ao evento, mas o MySQL não oferece o mecanismo | ADR-002 | ✅ |
| D | Exactly-once | [09:25] Sofia (crítica ao at-least-once) / [09:25] Diego | Exigiria coordenação dos dois lados e seria muito mais complexo | Ganharíamos clientes sem lógica de deduplicação, mas com uma complexidade de coordenação que o padrão de mercado evita | ADR-005 | ✅ |
| E | Secret global da plataforma | Sofia / [09:21] Sofia | "Se vaza uma, vaza tudo" | Ganharíamos gestão simples de uma secret só, mas um vazamento comprometeria todos os clientes | ADR-006 | ✅ |
| F | Worker no mesmo processo da API | [09:11] Diego | Se a API reinicia, o worker para | Um processo a menos × entrega acoplada aos deploys da API | ADR-002 | — |
| G | DLQ como status "failed" na própria outbox | [09:17–09:18] Larissa, Diego | Tabela separada deixa a outbox mais limpa e serve de evidência | Uma tabela a menos × leitura da outbox poluída | ADR-004 | — |
| H | Retry indefinido / 3 tentativas | [09:15], [09:16] Bruno / Diego | Evento pendurado para sempre / cobertura curta demais | São parâmetros da política, não a forma da solução | ADR-004 | — |
| I | Renderizar o payload no envio | [09:51–09:52] Bruno / Larissa | O evento deve refletir o estado do momento da mudança | Outbox menor × evento possivelmente divergente do momento | ADR-007 | — |

**Recomendação:** A a E. Cada uma muda a forma da solução e cobre um eixo diferente: acoplamento, infraestrutura, acionamento, garantia e segurança. As alternativas F a I ficam só nos ADRs.

## 4. Questões em aberto candidatas

### Adiados pela reunião

| # | Questão | Origem | Quem decide | ADR afetado |
|---|---|---|---|---|
| Q1 | Rate limiting de saída: "observar e decidir depois" | [09:38–09:39] Diego, Larissa | Diego, Larissa | ADR-002 |
| Q2 | Escala para mais de um worker (partição por pedido ou lock) | [09:13] Diego | Diego | ADR-003 |
| Q3 | Endurecer o CRUD de configuração por role | [09:37] Sofia | Sofia, Larissa | ADR-008 |
| Q4 | Email ao cliente em falhas repetidas (próxima fase) | [09:37] Larissa | Marcos, Larissa | ADR-004 |

### Ambiguidades da fala

| # | Questão | Origem | Quem decide | ADR afetado |
|---|---|---|---|---|
| Q5 | O `customer_id` vai no body ou no path? | [09:32] Larissa | Larissa, Bruno | ADR-008 |
| Q6 | "5 tentativas" com 5 intervalos: são 5 ou 6 chamadas? | [09:17] Diego, Larissa | Diego | ADR-004 |
| Q7 | Assinar "o corpo" deixa o `X-Timestamp` fora da assinatura, e a proteção contra replay citada não se sustenta | [09:22] Sofia, [09:44] Diego | Sofia | ADR-006, ADR-007 |

### Lacunas do diagnóstico

| # | Questão | Quem decide | ADR afetado |
|---|---|---|---|
| Q8 | Retry × ordem: um evento em backoff bloqueia os seguintes do mesmo pedido? | Diego, Larissa | ADR-003, ADR-004 |
| Q9 | A outbox tem uma linha por evento ou por (evento × webhook)? Isso define o `X-Event-Id` e o status de entrega | Diego, Bruno | ADR-001, ADR-005 |
| Q10 | Isolamento por cliente: nenhum usuário está ligado a um cliente, e o CRUD está aberto | Sofia, Marcos | ADR-006, ADR-008 |
| Q11 | Rotação de secret em envio de saída exige mandar duas assinaturas durante as 24h; o formato não foi definido | Sofia | ADR-006 |

**Recomendação para o RFC (8):** Q1, Q2, Q5, Q6 e Q7 vêm da reunião; Q8, Q9 e Q10 são lacunas do diagnóstico. Q3, Q4 e Q11 ficam só nos ADRs.

## 5. Riscos candidatos

| # | Risco | Origem | ADR |
|---|---|---|---|
| R1 | Um evento em backoff de até 12h trava a entrega do mesmo pedido, ou quebra a ordem | Tensão registrada no ADR-003 e no ADR-004 | ADR-003, ADR-004 |
| R2 | Conflito de prazo: "fim do trimestre" × "fim de novembro" × três sprints mais pelo menos dois dias de revisão de segurança | [09:00] Marcos, [09:45] Marcos, [09:46–09:47] Larissa, Sofia | — |
| R3 | O replay da DLQ exige ADMIN, mas qualquer pessoa cria um usuário ADMIN pelo registro público | `src/modules/auth/auth.routes.ts:10`, `src/modules/auth/auth.schemas.ts:7` | ADR-004 |
| R4 | Um usuário de um cliente vê ou altera webhooks, secrets e entregas de outro | Lacuna do diagnóstico; [09:37] Sofia | ADR-006, ADR-008 |
| R5 | O timestamp fora da assinatura permite reenviar um request capturado | Lacuna do diagnóstico; [09:44] Diego | ADR-006 |
| R6 | Uma falha na gravação da outbox (inclusive o limite de 64KB, se checado ali) bloqueia a mudança de status | Tensão registrada no ADR-001 e no ADR-007 | ADR-001, ADR-007 |
| R7 | Duas instâncias do worker (deploy duplo) quebram a premissa de worker único | Lacuna do diagnóstico | ADR-003 |
| R8 | As tabelas de outbox e de DLQ crescem sem limite, porque o arquivamento ficou fora do escopo | [09:08] Diego | ADR-001 |

**Riscos obrigatórios:** R1 (tensão entre decisões) e R2 (prazo). **Recomendação para o RFC:** R1 a R6, cobrindo técnica, segurança e prazo.

## Contradição a registrar

A reunião diz que o estoque é decrementado em toda mudança de status ([09:04] Bruno). O código só debita em `PENDING → PAID` e só devolve no cancelamento (`src/modules/orders/order.status.ts:29`, `:33`), como o ADR-001 já registra. No RFC, isso entra no Contexto.
