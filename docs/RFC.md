# RFC-001: Sistema de Webhooks de Notificação de Pedidos

## 1. Metadados

| Campo | Valor |
|---|---|
| **Autor** | Larissa (Tech Lead), responsável por abrir o doc de design da feature ([09:50] Larissa) |
| **Status** | Em revisão |
| **Data** | 2026-12-13 (reunião de origem: não consta na reunião; quinta-feira, 09:00) |
| **Revisores** | Larissa (Tech Lead); Marcos (Product Manager); Bruno (Engenheiro Pleno, time de Pedidos); Diego (Engenheiro Sênior, time de Plataforma); Sofia (Engenheira de Segurança) |

## 2. Resumo executivo (TL;DR)

Hoje, clientes B2B fazem polling em `GET /orders` para saber quando o status de um pedido muda. Propomos **webhooks de saída**:

- a mudança de status grava o evento numa **outbox no MySQL**, na mesma transação;
- um **worker separado**, em polling de 2s, envia o evento ao cliente com **assinatura HMAC-SHA256**;
- falhas seguem um **retry** escalonado até cerca de 15h e depois caem numa **DLQ**.

A garantia é **at-least-once**, e o cliente deduplica pelo `X-Event-Id`. O principal trade-off é a simplicidade operacional (nenhuma infraestrutura nova, um worker só) em troca de entrega com até 2s de atraso, ordem garantida só por pedido e responsabilidade de deduplicação no cliente.

## 3. Contexto e problema

**Quem pediu:** três clientes B2B pediram formalmente para ser notificados em tempo real quando o status dos seus pedidos muda. Hoje eles fazem polling, o que deixa a integração lenta e cara. Um deles sinalizou que pode migrar para o concorrente se a entrega atrasar ([09:00] Marcos).

**Requisitos ditos na reunião:**
- para esses clientes, "abaixo de 10 segundos já é tempo real" ([09:02] Marcos);
- o fluxo é só de saída ([09:03] Sofia).

**O que o código faz hoje:**
- O status só muda em `OrderService.changeStatus` (`src/modules/orders/order.service.ts:126`), dentro de uma `$transaction` (`order.service.ts:131`). A transação atualiza o pedido e grava o histórico (`order.service.ts:158-159`).
- A reunião disse que essa transação decrementa estoque em toda mudança ([09:04] Bruno). Na verdade, o código só debita estoque em `PENDING → PAID` e só devolve no cancelamento (`src/modules/orders/order.status.ts:29`, `:33`).
- O projeto não tem fila, worker nem cliente HTTP de saída.

**O problema:** notificar sistemas externos sem que a disponibilidade deles afete a mudança de status e sem perder eventos, num time pequeno e sem infraestrutura nova ([09:07] Diego).

## 4. Proposta técnica

```mermaid
flowchart LR
  A[PATCH /orders/:id/status] --> B[changeStatus<br/>$transaction]
  B -->|mesma transação| C[(webhook_outbox<br/>MySQL)]
  W[Worker separado<br/>polling 2s] -->|lê pendentes| C
  W -->|POST assinado HMAC| K[Endpoint do cliente]
  W -->|esgotou retries| D[(webhook_dead_letter)]
  D -->|replay manual ADMIN| C
```

- **Origem do evento:** ao mudar o status, a mesma transação grava o evento na outbox, só para os webhooks interessados naquele status. Se a gravação falhar, a mudança de status é revertida ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)).
- **Conteúdo:** o evento é um snapshot enxuto do pedido no momento da mudança, sem os itens, com headers padronizados de id, assinatura, timestamp e webhook ([ADR-007](./adrs/ADR-007-contrato-do-evento-payload-e-headers.md)).
- **Envio:** um worker em processo próprio, no mesmo banco e na mesma stack, lê a outbox a cada 2s e faz o POST ([ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)). Roda **um único worker**, o que garante a ordem por pedido ([ADR-003](./adrs/ADR-003-worker-unico-e-ordem-por-pedido.md)).
- **Falhas:** o timeout é de 10s e o retry segue 1m/5m/30m/2h/12h. Esgotadas as tentativas, o evento vai para uma DLQ em tabela própria, com replay manual restrito a ADMIN e auditado ([ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md)).
- **Autenticidade:** HMAC-SHA256 com uma secret por endpoint, gerada pela plataforma, e rotação com 24h de carência. A URL do webhook tem que ser https ([ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md)).
- **Garantia:** at-least-once. O cliente deduplica pelo `X-Event-Id` ([ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).
- **Encaixe no código:** módulo novo nos moldes dos existentes, reaproveitando erros, logs, validação e autorização ([ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md)).
- **Configuração:**
  - CRUD de webhooks aberto a qualquer usuário autenticado "por enquanto" ([09:37] Sofia);
  - o `customer_id` é informado na requisição, não vem do JWT ([09:32] Larissa).

**Garantias e limites:**
- latência mínima de 2s ([09:10] Larissa);
- sem ordem global ([09:13] Larissa);
- fora do escopo desta fase: email de falha, dashboard e arquivamento das tabelas ([09:37] Larissa, [09:40] Larissa; [09:08] Diego).

## 5. Alternativas consideradas

### RFC-ALT-01: Disparo HTTP síncrono dentro do `changeStatus`
- **Proposta:** posta em discussão por Larissa ([09:03] Larissa).
- **Por que foi descartada:** a transação de status já é pesada. Um cliente lento travaria as mudanças de outros pedidos, e um cliente fora do ar não permite desfazer a mudança ([09:04] Bruno). "Síncrono está fora de questão" ([09:06] Diego).
- **Trade-off:** ganharíamos a menor latência possível sem nenhum componente novo, mas a disponibilidade da mudança de status ficaria presa à de cada cliente.
- **ADR:** [ADR-001](./adrs/ADR-001-outbox-no-mysql.md)

### RFC-ALT-02: Redis Streams / Redis Cluster como fila
- **Proposta:** citada por Larissa como alternativa à outbox ([09:07] Larissa).
- **Por que foi descartada:** exige subir infraestrutura nova, e para um time pequeno "é overengineering" ([09:07] Diego).
- **Trade-off:** ganharíamos um mecanismo de fila dedicado, sem polling no banco, mas teríamos mais infraestrutura para operar e perderíamos a atomicidade com a transação do MySQL.
- **ADR:** [ADR-001](./adrs/ADR-001-outbox-no-mysql.md)

### RFC-ALT-03: Trigger do banco para acionar o envio
- **Proposta:** sugerida por Bruno ([09:09] Bruno).
- **Por que foi descartada:** o MySQL não tem listener nativo como o `NOTIFY/LISTEN` do Postgres, e uma trigger só executa SQL, sem notificar processo externo ([09:09] Diego).
- **Trade-off:** ganharíamos reação imediata ao evento, sem o atraso do polling, mas o banco adotado não oferece o mecanismo.
- **ADR:** [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)

### RFC-ALT-04: Entrega exactly-once
- **Proposta:** surgiu da objeção da Sofia de que o at-least-once "joga responsabilidade pro cliente" ([09:25] Sofia).
- **Por que foi descartada:** exigiria coordenação dos dois lados e seria muito mais complexo. O at-least-once é o padrão de mercado ([09:25] Diego).
- **Trade-off:** ganharíamos clientes livres de deduplicação, mas com uma complexidade de coordenação desproporcional.
- **ADR:** [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)

### RFC-ALT-05: Secret global da plataforma
- **Proposta:** contraposta por Sofia à secret por endpoint ([09:21] Sofia).
- **Por que foi descartada:** "se vaza uma, vaza tudo" ([09:21] Sofia). Já houve cliente que vazou secret em log ([09:22] Diego).
- **Trade-off:** ganharíamos uma gestão simples, com uma secret só, mas um único vazamento comprometeria todos os clientes.
- **ADR:** [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md)

## 6. Questões em aberto

| ID | Questão | Origem | Quem decide | ADR afetado |
|---|---|---|---|---|
| RFC-QA-01 | Rate limiting de saída: a reunião decidiu "observar e decidir depois". Qual sinal dispara a decisão? | [09:38] Diego, [09:39] Larissa | Diego, Larissa | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |
| RFC-QA-02 | Escalar para mais de um worker (partição por pedido ou lock) foi adiado como "problema do futuro" | [09:13] Diego | Diego | [ADR-003](./adrs/ADR-003-worker-unico-e-ordem-por-pedido.md) |
| RFC-QA-03 | O `customer_id` vai no body ou no path? | [09:32] Larissa | Larissa, Bruno | [ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md) |
| RFC-QA-04 | "5 tentativas" com 5 intervalos: são 5 ou 6 chamadas? | [09:17] Diego, [09:17] Larissa | Diego | [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md) |
| RFC-QA-05 | Assinar só o corpo deixa o `X-Timestamp` fora da assinatura. A proteção contra replay citada exige incluí-lo? | [09:22] Sofia, [09:44] Diego | Sofia | [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md) |
| RFC-QA-06 | Um evento em retry bloqueia os eventos seguintes do mesmo pedido, ou eles passam na frente? | Lacuna entre [09:12] Diego e [09:17] Diego | Diego, Larissa | [ADR-003](./adrs/ADR-003-worker-unico-e-ordem-por-pedido.md), [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md) |
| RFC-QA-07 | A outbox tem uma linha por evento ou por evento × webhook? Isso define o `X-Event-Id` e o status de entrega | Lacuna entre [09:25] Diego e [09:33] Bruno | Diego, Bruno | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md), [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| RFC-QA-08 | Como isolar os webhooks de cada cliente, se nenhum usuário está ligado a um cliente? Opção a avaliar: vincular usuário a cliente | [09:32] Marcos; `prisma/schema.prisma` | Sofia, Marcos | [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md), [ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md) |

O [FDD](./FDD.md) propõe defaults, marcados "(proposto)", para RFC-QA-02, 03, 04, 06 e 07. Eles valem até a decisão de quem consta em "Quem decide", na sessão de revisão do design ([09:50] Larissa).

## 7. Impacto e riscos

### Impacto

- **Sistema existente:**
  - `changeStatus` ganha uma escrita na mesma transação (`order.service.ts:131`);
  - surge um módulo novo de webhooks, um segundo entry point ao lado de `src/server.ts` e tabelas novas no esquema Prisma;
  - `tests/setup.ts` passa a limpar as tabelas novas.
- **Operação:** um processo a mais para rodar e monitorar (o worker), e tabelas que crescem sem arquivamento nesta fase ([09:08] Diego).
- **Clientes:**
  - precisam validar o HMAC e deduplicar pelo `X-Event-Id`, o que vai em destaque no portal de desenvolvedor ([09:26] Marcos);
  - recebem até 2s depois da mudança no caso normal, ou até cerca de 15h depois quando há retry.
- **Prazo:** três sprints, incluindo a revisão de segurança ([09:46] Larissa, [09:47] Larissa).

### Riscos

| ID | Risco | Probabilidade | Impacto | Mitigação proposta | Origem |
|---|---|---|---|---|---|
| RFC-RISK-01 | Um evento em backoff de até 12h trava a entrega dos eventos seguintes do mesmo pedido, ou quebra a ordem por pedido | Média | Alto | O FDD propõe bloquear só os eventos seguintes do mesmo pedido e endpoint (FDD-FLUXO-02, proposto); validar na revisão do design e publicar o comportamento no portal | Lacuna entre [09:13] Larissa e [09:17] Diego ([ADR-003](./adrs/ADR-003-worker-unico-e-ordem-por-pedido.md) × [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md)) |
| RFC-RISK-02 | Prazo inconsistente: "fim do trimestre" × "fim de novembro" × três sprints mais pelo menos dois dias de revisão de segurança | Alta | Alto | Marcos confirma a data com o cliente ([09:47] Marcos); a revisão da Sofia é reservada no cronograma desde o início | [09:00] Marcos, [09:45] Marcos; [09:46] Sofia; [09:47] Larissa |
| RFC-RISK-03 | O replay da DLQ exige ADMIN, mas o registro público aceita `role: ADMIN`, então qualquer pessoa obtém o papel | Alta | Alto | Restringir a escolha de role no registro antes do deploy; levar o ponto à revisão de segurança | `src/modules/auth/auth.routes.ts:10`, `src/modules/auth/auth.schemas.ts:7` |
| RFC-RISK-04 | Um usuário de um cliente lista ou altera webhooks, secrets e entregas de outro cliente | Alta | Alto | Fechar RFC-QA-08 antes de expor o CRUD aos clientes | [09:32] Marcos, [09:37] Sofia; `prisma/schema.prisma` |
| RFC-RISK-05 | Um request capturado é reenviado com outro timestamp, porque o timestamp não é assinado | Média | Médio | Fechar RFC-QA-05 na revisão de segurança | [09:22] Sofia, [09:44] Diego |
| RFC-RISK-06 | Uma falha na gravação da outbox (por exemplo, o limite de 64KB checado na inserção) impede a mudança de status | Baixa | Alto | O FDD propõe checar o limite sem reverter o status, mandando o evento à DLQ (FDD-FLUXO-01, proposto); validar na revisão do design e testar o rollback de ponta a ponta | Lacuna entre [09:24] Larissa e [09:40] Bruno ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md) × [ADR-007](./adrs/ADR-007-contrato-do-evento-payload-e-headers.md)) |

## 8. Decisões relacionadas

| ADR | Decisão em uma frase |
|---|---|
| [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) | Outbox no MySQL, gravada na mesma transação do `changeStatus` |
| [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) | Worker em processo separado, com polling a cada 2s |
| [ADR-003](./adrs/ADR-003-worker-unico-e-ordem-por-pedido.md) | Worker único; ordem garantida só por pedido |
| [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md) | Retry 1m/5m/30m/2h/12h, DLQ em tabela própria e replay por ADMIN |
| [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | Entrega at-least-once com `X-Event-Id` para deduplicação |
| [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256, secret por endpoint e rotação com 24h de carência |
| [ADR-007](./adrs/ADR-007-contrato-do-evento-payload-e-headers.md) | Payload enxuto em snapshot e headers padronizados |
| [ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md) | Módulo de webhooks seguindo os padrões existentes do projeto |
