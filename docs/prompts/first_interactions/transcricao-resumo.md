# Resumo técnico da transcrição

> Fonte: `TRANSCRICAO.md`. Reunião técnica "Sistema de Webhooks de Notificação de Pedidos", quinta-feira às 09:00, cerca de 55 minutos, call remota (Meet).
> Participantes: **Larissa** (Tech Lead, conduzindo), **Marcos** (Product Manager), **Bruno** (Engenheiro Pleno, time de Pedidos), **Diego** (Engenheiro Sênior, time de Plataforma), **Sofia** (Engenheira de Segurança).
> Gerado pelo prompt `docs/prompts/first_interactions/explorer.md` (item 5). A transcrição original continua sendo a fonte da verdade.

---

## 1. Transcrição filtrada

### Contexto e motivação

- **[09:00] Marcos:** pedido formal de três clientes B2B: Atlas Comercial, MaxDistribuição e Nova Cargo. Eles querem ser notificados em tempo real quando o status dos seus pedidos muda. Hoje fazem polling em `GET /orders`, o que deixa a integração lenta e cara. A Atlas sugeriu que pode migrar para o concorrente se a entrega não sair "até fim do trimestre".
- **[09:01–09:02] Bruno, Marcos:** para os clientes, "qualquer coisa abaixo de 10 segundos já é tempo real".
- **[09:02–09:03] Sofia, Marcos:** o fluxo é só de saída, da plataforma para os clientes. Sofia: "é outbound webhook".

### Síncrono × assíncrono: padrão Outbox

- **[09:03] Larissa:** a questão é disparar sincronamente no service de orders ou usar fila/outbox.
- **[09:04] Bruno:** síncrono não serve. A transação de mudança de status "já é pesada": atualiza `orders`, insere em `order_status_history` e decrementa `stock_quantity` dos produtos do pedido. Uma chamada HTTP no meio faria qualquer cliente lento travar as mudanças de status de outros pedidos. Se o cliente estiver fora do ar, não dá para fazer rollback da mudança de status.
- **[09:06] Diego:** "Síncrono está fora de questão". O que se quer é um padrão outbox, não uma "fila".
- **[09:06] Diego:** dentro da mesma transação SQL que atualiza `orders` e `order_status_history`, insere-se uma linha numa tabela "tipo `webhook_outbox`" com o evento. Um worker separado lê a tabela e dispara o HTTP. Se a transação commitou, o evento foi registrado; se deu rollback, o evento some junto.
- **[09:07] Larissa:** a alternativa seria Redis Streams "ou alguma coisa parecida", mas exigiria subir mais infra.
- **[09:07] Diego:** o time é pequeno, e "subir Redis Cluster pra isso é overengineering". Outbox no MySQL existente resolve.
- **[09:07–09:08] Bruno, Diego:** sobre performance, a tabela tem índice no campo de status (pendente, processando, falhou, entregue) e em `created_at`. O worker lê só os pendentes "em batch pequeno", processa e marca como entregue. Arquivar linhas entregues "depois de 30 dias ou assim" fica fora do escopo da feature.
- **[09:08] Larissa:** "Tá decidido então: outbox em MySQL."

### Worker: polling e processo separado

- **[09:09] Diego:** polling em loop: "A cada 2 segundos, busca os eventos pendentes mais antigos, processa, marca."
- **[09:09] Bruno, Diego:** Bruno sugeriu usar trigger do banco. Diego descartou: o MySQL não tem listener nativo como o `NOTIFY/LISTEN` do Postgres, e uma trigger só executa SQL, sem notificar processo externo. Polling de 2 segundos atende o requisito de "abaixo de 10 segundos".
- **[09:10] Marcos:** "2 segundos serve".
- **[09:10] Larissa:** "Worker em polling, 2s. A latência mínima vai ser 2 segundos no pior caso. Aceitamos."
- **[09:11] Diego:** o worker roda como processo separado, não dentro da instância da API, "senão se a API reinicia, perde o worker".
- **[09:11] Larissa:** criar uma entry point nova, `src/worker.ts`, como o `src/server.ts` existente, e um script `npm run worker`.
- **[09:11] Bruno, Diego:** mesmo banco, mesmo Prisma client, "mesma stack. Só não pode ser o mesmo processo".

### Ordenação

- **[09:12] Larissa:** se o pedido X passa por PAID, PROCESSING e SHIPPED em sequência rápida, o cliente recebe na ordem certa?
- **[09:12] Diego:** com um único worker, o processamento segue a ordem de `created_at` da outbox. Com vários workers em paralelo "no futuro", a garantia se perde. "Por enquanto, single-worker e ordering implícita por order_id."
- **[09:13] Diego:** para escalar, dá para particionar por `order_id` ou usar lock pessimista, mas "isso é problema do futuro, não agora".
- **[09:13] Larissa:** fica documentado como limitação conhecida. Não há garantia de ordem global, só por `order_id` e enquanto houver um único worker.
- **[09:14] Marcos:** os clientes nunca pediram ordem global.

### Retry e DLQ

- **[09:15] Diego:** "Backoff exponencial". O intervalo aumenta a cada tentativa e, depois de um teto, a falha é considerada permanente e o evento vai para a DLQ.
- **[09:15] Diego:** sugere 5 tentativas. Retry indefinido foi descartado porque o evento ficaria "pendurado pra sempre se o cliente sumiu". "Cinco já dá pra cobrir uma janela de até 12 ou 24 horas."
- **[09:16] Bruno, Diego:** Bruno sugeriu 3 tentativas. Diego: "3 é pouco", seriam três tentativas em 30 minutos, e já houve cliente com indisponibilidade de duas horas por manutenção planejada.
- **[09:17] Diego:** progressão de "1 minuto, 5 minutos, 30 minutos, 2 horas, 12 horas". "Total de quase 15 horas entre primeira falha e última tentativa."
- **[09:17] Marcos:** 15 horas fora do ar já é problema sério do cliente; "acho aceitável".
- **[09:17] Larissa:** "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h."
- **[09:17–09:18] Larissa, Diego:** a DLQ é uma tabela separada, `webhook_dead_letter`, e não um "failed" na própria outbox. Ela guarda o payload, o motivo da falha e o timestamp. Diego: deixa "mais limpa a leitura da outbox principal" e serve de evidência para debug e reprocessamento.
- **[09:18] Diego:** o reprocessamento é manual, via endpoint admin "tipo um `POST /admin/webhooks/dead-letter/:id/replay`", que "recoloca na outbox como pendente".
- **[09:19] Larissa:** "Endpoint admin pra replay manual de DLQ."

### Segurança

- **[09:19] Sofia:** os eventos expõem dados de pedidos a um endpoint fora da infra. O cliente precisa validar a origem e a integridade do payload.
- **[09:20] Sofia:** HMAC. O payload é assinado com uma secret compartilhada com o cliente, e a assinatura vai num header "tipo `X-Signature`". O algoritmo é SHA-256: "HMAC-SHA256 é o padrão de mercado".
- **[09:21] Sofia:** cada endpoint de webhook do cliente tem uma secret única, não uma secret global da plataforma: "se vaza uma, vaza tudo".
- **[09:21] Bruno, Sofia:** a tabela de configuração de webhook armazena url, secret, `customer_id` e estado ativo.
- **[09:21] Sofia:** a secret é rotacionável, e o cliente pede uma nova pela API. "Quando ele rotaciona, a antiga fica válida por 24 horas em paralelo". Depois disso, a antiga morre.
- **[09:22] Diego:** já houve cliente que vazou secret em log de aplicação.
- **[09:22] Sofia:** "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h."
- **[09:23] Sofia:** TLS obrigatório. A URL do webhook tem que ser https; URL http é recusada com erro de validação. "Isso na verdade nem é decisão arquitetural, é só uma validação no schema Zod."
- **[09:23] Sofia:** limite de tamanho de payload. Entre truncar e dar erro, ela prefere erro: "Se chegou nesse tamanho, tem algo errado." O exemplo citado foi um evento de 500KB.
- **[09:24] Diego:** "64KB já é um teto generoso."
- **[09:24] Larissa:** "64KB de limite, erro caso ultrapasse". É "só requisito não funcional", não uma decisão arquitetural separada.

### Garantia de entrega

- **[09:24] Diego:** "a gente vai garantir at-least-once". O cliente pode receber o mesmo evento duas vezes.
- **[09:25] Diego:** o header `X-Event-Id` leva um UUID gerado quando o evento entra na outbox, único por evento. O cliente deduplica pelo `event_id` do lado dele.
- **[09:25] Sofia, Diego:** Sofia: "Isso joga responsabilidade pro cliente." Diego: é o padrão de mercado ("Stripe faz assim, GitHub faz assim"). Exactly-once exigiria coordenação dos dois lados e seria muito mais complexo.
- **[09:26] Marcos:** vai documentar isso em destaque no portal de desenvolvedor.
- **[09:26] Larissa:** "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão."

### Estrutura do código e padrões existentes

- **[09:27] Bruno:** cada domínio é um módulo em `src/modules` com controller, service, repository, routes e schemas. Proposta: `src/modules/webhooks` com a mesma estrutura.
- **[09:28] Bruno:** `src/worker.ts` como entry separada. A lógica de processamento fica no módulo, "tipo `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts`".
- **[09:28] Bruno:** seguir o padrão de erros existente (classe `AppError` e subclasses como `InsufficientStockError` e `InvalidStatusTransitionError`, com códigos como `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION`). Para webhook, códigos como `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` "etc.".
- **[09:29] Larissa:** "Prefixo WEBHOOK_ pra tudo do módulo."
- **[09:29] Bruno:** o logger é o Pino, já usado no projeto inteiro: "Não vamos botar nada novo." O middleware de erro centralizado já trata `AppError`, Zod e Prisma e "vai pegar nossos erros sem precisar mudar nada".
- **[09:29–09:30] Diego, Bruno:** o worker usa um `PrismaClient` separado, porque o PrismaClient é por processo. Mesmo banco, mesma `DATABASE_URL`, instância nova.
- **[09:30] Larissa:** "Decisão: reuso máximo do que já existe. AppError, Pino, error middleware, padrão de módulos, padrão de schemas Zod, padrão de códigos de erro. Webhook fica como módulo igual aos outros."

### API de configuração e requisitos funcionais

- **[09:31] Marcos:** o cliente cadastra webhook via `POST`. Campos: `url` e a lista de status que quer receber. A secret é gerada pela plataforma e devolvida na criação. Marcos propôs o `customer_id` "implícito do JWT".
- **[09:32] Bruno:** o JWT atual é do usuário operador, não do cliente.
- **[09:32] Marcos:** o cadastro é feito pela API direto, autenticado com o JWT do sistema. "A gente tem usuários que representam o cliente."
- **[09:32] Larissa:** "é endpoint autenticado normal, e o customer_id é passado no body ou no path. Não vem do JWT."
- **[09:33] Bruno:** `PATCH` para editar, `DELETE` para remover, `GET` para listar os webhooks de um customer. Cada endpoint escolhe quais eventos recebe.
- **[09:33] Marcos:** o filtro de eventos é uma lista de status (ex.: "só quero saber quando vira SHIPPED e DELIVERED"), aplicado "na hora de inserir na outbox".
- **[09:34] Diego, Bruno:** o filtro é aplicado na inserção da outbox, não no envio. "Se nenhum webhook do customer quer aquele status, nem insere." Diego concordou.
- **[09:34] Marcos:** histórico de entregas: "os últimos 100 webhooks que vocês mandaram pra mim, sucesso/falha, payload, response, tempo de resposta". Endpoint `GET /webhooks/:id/deliveries`.
- **[09:35] Larissa, Diego:** o endpoint de replay da DLQ é `POST /admin/webhooks/dead-letter/:id/replay`.
- **[09:35–09:36] Larissa, Sofia:** o replay exige role ADMIN do JWT: "Mexer em fila de entrega de notificação não é coisa de operador." O endpoint admin tem que logar quem fez o replay, para auditoria.
- **[09:36] Larissa:** "Decidido, role ADMIN obrigatório no replay e a gente reaproveita o requireRole que já existe."
- **[09:36–09:37] Marcos, Sofia:** o resto do CRUD de configuração aceita qualquer role autenticada "por enquanto". "Mais pra frente a gente pode endurecer."

### Fora de escopo e pontos para observar

- **[09:37] Marcos, Larissa:** Marcos sugeriu avisar o cliente por email quando o webhook falhar, por exemplo após 3 falhas seguidas. Larissa: "Não. Email tá fora de escopo dessa fase. Talvez próxima fase, depois que a gente medir o impacto." **[09:38] Marcos:** anotado como "futuro".
- **[09:38–09:39] Diego, Larissa:** rate limiting de envio, por exemplo 50 pedidos mudando de status em um minuto viram 50 chamadas. Diego acha que não entra no escopo: "A gente observa e implementa se virar problema", mas deve ser registrado como ponto em aberto. Larissa: "observar e decidir depois".
- **[09:39–09:40] Marcos, Larissa:** dashboard visual para o cliente: "Não, agora não. Só endpoints. Painel é projeto separado do time de frontend."
- **[09:40] Marcos:** vai documentar no portal como integrar via API.

### Integração com `changeStatus`

- **[09:40] Bruno:** a alteração crítica é no service de orders, no método `changeStatus`. A transação faz update na order, insere no history e atualiza estoque. A inserção na `webhook_outbox` entra na mesma transação. Se a inserção falhar, há rollback: "Não pode ter caso de status mudar e evento não sair."
- **[09:41] Diego:** "Essencial. Se ficar fora da transação, perde a garantia toda."
- **[09:41] Bruno:** proposta de uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o tx client da transação atual e é chamada pelo `order.service`.
- **[09:41] Diego:** "função pura recebendo o tx. Não precisa injetar repository inteiro."

### Timeout, payload e headers

- **[09:42] Sofia, Diego:** o timeout da chamada HTTP do worker é 10 segundos. Um cliente que não responde em 10s é tratado como falha e marcado para retry.
- **[09:43] Diego:** o payload é JSON com `event_id`, `event_type` ("tipo `order.status_changed`"), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e "os campos básicos da order tipo `total_cents`". Não envia os items, para não inflar; quem quiser detalhes consulta `GET /orders/:id`.
- **[09:44] Bruno:** "mantém payload enxuto".
- **[09:44] Diego:** headers: `X-Event-Id` com o UUID, `X-Signature` com o HMAC, `X-Timestamp` "com o timestamp do envio (pra cliente conseguir detectar replay attack se quiser)" e `Content-Type: application/json`.
- **[09:44–09:45] Sofia, Diego:** acrescentar `X-Webhook-Id` com o id do endpoint de webhook, para que o cliente que tem vários cadastros saiba qual recebeu aquele envio. Diego concordou.

### Prazo

- **[09:45] Marcos:** "A Atlas quer pra fim de novembro."
- **[09:46] Larissa:** estimativa:
  - modelagem de outbox e DLQ: 1 sprint;
  - worker e retry: 1 sprint;
  - CRUD de configuração e deliveries: meio sprint;
  - integração no `order.service` e testes ponta a ponta: mais meio;
  - HMAC, schemas e validações: "mais um pouco".

  Total: "três sprints incluindo revisão da Sofia".
- **[09:46] Sofia:** reservar "pelo menos dois dias úteis" para a revisão do código de segurança antes do deploy. "HMAC e geração de secret eu quero olhar com calma."
- **[09:47] Larissa:** "Três sprints com a revisão da Sofia incluída no fim." **[09:47] Marcos:** vai confirmar o prazo com a Atlas.

### Resumo de fechamento (confirmado por todos)

- **[09:48] Larissa:** "Padrão outbox no MySQL, transação atômica com mudança de status. Worker separado em polling de 2 segundos. Retry com backoff exponencial 1m/5m/30m/2h/12h, total 5 tentativas, depois DLQ persistida em tabela separada. HMAC-SHA256 sobre payload, secret por endpoint, rotação com grace period de 24h. Idempotência por X-Event-Id, garantia at-least-once. Padrões do projeto reaproveitados: AppError, Pino, error middleware, módulo em src/modules/webhooks, prefixo WEBHOOK_ nos códigos de erro. Endpoints CRUD de configuração autenticados normal, endpoint de replay de DLQ exige role ADMIN. Email como fallback fica pra próxima fase. Rate limiting de saída a gente observa. Dashboard visual fora de escopo. Prazo três sprints."
- **[09:49] Diego, Bruno, Sofia:** confirmaram ("Tá fechado", "Pra mim ok", "Ok"). Sofia: "não esqueçam de me agendar pra revisão de segurança antes de subir."
- **[09:50] Larissa:** vai abrir o doc de design da feature e marcar uma sessão de revisão com Bruno e Diego antes de começar a codar.

### Decisões após a saída de Marcos e Sofia

- **[09:51] Diego, Larissa:** o id da outbox será UUID, não auto incremental: "segue o padrão do resto do projeto. Tudo é uuid."
- **[09:51–09:52] Bruno, Larissa, Diego:** a outbox guarda o payload já renderizado na inserção, e não só o `order_id` para renderizar no envio. Larissa: "Se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou." Diego: "snapshot na inserção". **[09:52] Bruno:** "Beleza, snapshot. Decidido."

---

## 2. Índice

### Decisões fechadas

| # | Decisão | Origem |
|---|---|---|
| D1 | Envio assíncrono; síncrono descartado | [09:04] Bruno, [09:06] Diego |
| D2 | Padrão outbox no MySQL existente, gravado na mesma transação da mudança de status | [09:06] Diego, [09:08] Larissa, [09:48] Larissa |
| D3 | Inserção na outbox dentro da transação de `changeStatus`; falha na inserção gera rollback | [09:40] Bruno, [09:41] Diego |
| D4 | Função `publishWebhookEvent(tx, order, fromStatus, toStatus)` recebendo o tx, sem injetar repository | [09:41] Bruno, Diego |
| D5 | Worker em polling a cada 2 segundos | [09:09] Diego, [09:10] Larissa |
| D6 | Worker em processo separado: `src/worker.ts`, script `npm run worker`, mesmo banco e `PrismaClient` próprio | [09:11] Diego, Larissa; [09:30] Bruno |
| D7 | Um único worker; ordem garantida só por `order_id`, sem ordem global (limitação conhecida) | [09:12] Diego, [09:13] Larissa |
| D8 | Retry: 5 tentativas, backoff 1m/5m/30m/2h/12h | [09:17] Diego, Larissa |
| D9 | DLQ em tabela separada `webhook_dead_letter` (payload, motivo da falha, timestamp) | [09:18] Diego, [09:48] Larissa |
| D10 | Replay manual da DLQ via `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento como pendente | [09:18] Diego, [09:35] Diego |
| D11 | Replay exige role ADMIN, reaproveitando `requireRole`, e registra quem fez o replay | [09:36] Sofia, Larissa |
| D12 | HMAC-SHA256 sobre o corpo do request, assinatura em `X-Signature` | [09:20] Sofia, [09:22] Sofia |
| D13 | Secret única por endpoint de webhook, gerada pela plataforma e devolvida na criação | [09:21] Sofia, [09:31] Marcos |
| D14 | Rotação de secret via API, com a antiga válida por 24h em paralelo | [09:21] Sofia, [09:22] Sofia |
| D15 | Entrega at-least-once; deduplicação pelo cliente via `X-Event-Id` (UUID gerado na inserção na outbox) | [09:24–09:25] Diego, [09:26] Larissa |
| D16 | Reuso dos padrões: módulo `src/modules/webhooks`, `AppError`, Pino, error middleware, schemas Zod, códigos de erro com prefixo `WEBHOOK_` | [09:27–09:29] Bruno, [09:29] Larissa, [09:30] Larissa |
| D17 | Filtro de status aplicado na inserção da outbox; sem webhook interessado, nada é inserido | [09:33] Marcos, [09:34] Bruno, Diego |
| D18 | `customer_id` informado no body ou no path, não vem do JWT | [09:32] Larissa |
| D19 | Id da outbox em UUID | [09:51] Larissa |
| D20 | Payload renderizado (snapshot) na inserção da outbox | [09:52] Larissa, Diego, Bruno |

### Requisitos funcionais

| # | Requisito | Origem |
|---|---|---|
| RF1 | Notificar o cliente quando o status de um pedido dele muda (webhook de saída) | [09:00] Marcos, [09:02] Marcos |
| RF2 | Cadastrar webhook (`POST`) com `url` e lista de status; secret gerada e devolvida na criação | [09:31] Marcos |
| RF3 | Editar (`PATCH`), remover (`DELETE`) e listar (`GET`) webhooks de um customer | [09:33] Bruno |
| RF4 | Filtro de eventos por lista de status, por endpoint | [09:33] Bruno, Marcos |
| RF5 | Rotacionar a secret via API | [09:21] Sofia |
| RF6 | Histórico de entregas em `GET /webhooks/:id/deliveries` (últimos 100: sucesso/falha, payload, response, tempo de resposta) | [09:34] Marcos |
| RF7 | Replay manual de evento da DLQ por ADMIN | [09:18] Diego, [09:36] Larissa |
| RF8 | Registro de auditoria de quem fez o replay | [09:36] Sofia |
| RF9 | Payload JSON: `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos como `total_cents`, sem items | [09:43] Diego |
| RF10 | Headers `X-Event-Id`, `X-Signature`, `X-Timestamp` (hora do envio), `X-Webhook-Id` e `Content-Type: application/json` | [09:44] Diego, [09:44–09:45] Sofia, Diego |

### Requisitos não funcionais e restrições

| # | Item | Origem |
|---|---|---|
| RNF1 | Latência abaixo de 10 segundos ("tempo real" para os clientes); pior caso de 2s pelo polling aceito | [09:02] Marcos, [09:10] Larissa |
| RNF2 | URL do webhook obrigatoriamente https; http é recusado com erro de validação no schema Zod | [09:23] Sofia |
| RNF3 | Payload limitado a 64KB; acima disso, erro em vez de truncar | [09:23] Sofia, [09:24] Diego, Larissa |
| RNF4 | Timeout de 10 segundos na chamada HTTP; estouro conta como falha e vai para retry | [09:42] Diego |
| RNF5 | Índices da outbox em status (pendente, processando, falhou, entregue) e `created_at`; leitura dos pendentes "em batch pequeno" | [09:08] Diego |
| RNF6 | Não adicionar infraestrutura nova: sem Redis, mesmo MySQL e mesma stack | [09:07] Diego, [09:11] Diego |
| RNF7 | CRUD de configuração liberado para qualquer role autenticada "por enquanto" | [09:37] Sofia |
| R1 | Prazo: três sprints, com a revisão de segurança da Sofia incluída no fim | [09:46–09:47] Larissa |
| R2 | Pelo menos dois dias úteis de revisão de segurança (HMAC e geração de secret) antes do deploy | [09:46] Sofia, [09:49] Sofia |
| R3 | Data pedida pelo cliente: Atlas citou "fim do trimestre" e depois "fim de novembro" | [09:00] Marcos, [09:45] Marcos |

### Descartado ou adiado (com motivo)

| Item | Situação | Motivo | Origem |
|---|---|---|---|
| Disparo síncrono no service de orders | Descartado | Transação já pesada; cliente lento travaria outros pedidos; não dá para fazer rollback da mudança de status | [09:04] Bruno, [09:06] Diego |
| Redis Streams / Redis Cluster | Descartado | Exige mais infra; overengineering para um time pequeno | [09:07] Larissa, Diego |
| Trigger do banco para acionar o worker | Descartado | MySQL não tem `NOTIFY/LISTEN`; trigger não notifica processo externo | [09:09] Diego |
| Worker dentro do processo da API | Descartado | Se a API reinicia, o worker para junto | [09:11] Diego |
| Vários workers em paralelo (partição por `order_id` ou lock pessimista) | Adiado | "Problema do futuro" | [09:12–09:13] Diego |
| Ordem global de eventos | Descartado | Clientes nunca pediram | [09:13] Larissa, [09:14] Marcos |
| Retry indefinido | Descartado | Evento ficaria pendurado para sempre se o cliente sumir | [09:15] Diego |
| 3 tentativas | Descartado | Cobertura curta demais (cerca de 30 min); já houve indisponibilidade de 2h | [09:16] Diego |
| DLQ como status "failed" na própria outbox | Descartado | Tabela separada deixa a leitura da outbox mais limpa e serve de evidência | [09:17–09:18] Larissa, Diego |
| Secret global da plataforma | Descartado | Se uma vazar, vazam todas | [09:21] Sofia |
| Truncar payload acima do limite | Descartado | Payload grande indica erro | [09:23] Sofia |
| Exactly-once | Descartado | Exigiria coordenação dos dois lados; muito mais complexo | [09:25] Diego |
| `customer_id` vindo do JWT | Descartado | O JWT é do usuário operador, não do cliente | [09:32] Bruno, Larissa |
| Filtro de status aplicado no envio | Descartado | Filtrar na inserção economiza linhas | [09:34] Bruno |
| Injetar o repository de webhook no `OrderService` | Descartado | Basta uma função que recebe o tx | [09:41] Diego |
| Items do pedido no payload | Descartado | Não inflar o payload; o cliente consulta `GET /orders/:id` | [09:43] Diego |
| Id auto incremental na outbox | Descartado | O projeto usa UUID em tudo | [09:51] Larissa |
| Renderizar o payload só no envio | Descartado | O evento deve refletir o estado no momento da mudança | [09:52] Larissa |
| Arquivamento de linhas entregues (cerca de 30 dias) | Fora do escopo | Não faz parte da feature | [09:08] Diego |
| Email ao cliente quando o webhook falha | Adiado para a próxima fase | Medir o impacto primeiro | [09:37] Larissa, [09:38] Marcos |
| Rate limiting de saída | Observar e decidir depois | Implementar só se virar problema | [09:39] Diego, Larissa |
| Dashboard visual para o cliente | Fora do escopo | Projeto separado do time de frontend | [09:40] Larissa |
| Restringir o CRUD de configuração por role | Adiado | "Mais pra frente a gente pode endurecer" | [09:37] Sofia |

### Perguntas sem resposta ou ambiguidades na fala

| Ponto | Origem |
|---|---|
| Rate limiting de saída: registrado como ponto em aberto | [09:39] Diego, Larissa |
| `customer_id` "no body ou no path": a escolha não foi feita | [09:32] Larissa |
| "Backoff exponencial", mas com intervalos fixos 1m/5m/30m/2h/12h | [09:15] Diego, [09:17] Diego |
| "5 tentativas" com 5 intervalos: não está claro se o envio inicial conta como tentativa | [09:17] Diego, Larissa |
| "Cinco já dá pra cobrir uma janela de até 12 ou 24 horas" contra "quase 15 horas" | [09:15] Diego, [09:17] Diego |
| HMAC "sobre o corpo do request" e "sobre payload"; `X-Timestamp` fica fora da assinatura pelo que foi dito | [09:22] Sofia, [09:44] Diego, [09:48] Larissa |
| Prazo: "fim do trimestre" e "fim de novembro" contra a estimativa de três sprints | [09:00] Marcos, [09:45] Marcos, [09:47] Larissa |
| "Campos básicos da order tipo `total_cents`": a lista completa não foi fechada | [09:43] Diego |
| "Usuários que representam o cliente": não foi dito como isso existe no sistema | [09:32] Marcos |
| "Batch pequeno": o tamanho não foi definido | [09:08] Diego |
| A fala diz que a transação de status "decrementa stock_quantity" em toda mudança; isso deve ser checado no código | [09:04] Bruno |

---

## 3. O que foi removido

A transcrição tem 151 falas e 4 marcações de evento (entradas, saídas e fim da call). O resumo remove 33 falas e as 4 marcações e representa as outras 118 falas, algumas fundidas em intervalos. Das removidas, 25 não têm conteúdo técnico nem de produto. As outras 8 são perguntas cujo conteúdo ficou registrado na resposta.

| Timestamp | Fala removida | Motivo |
|---|---|---|
| [09:00] Larissa | Abertura; Diego vai atrasar | Logística da reunião |
| [09:04] Larissa | "Concordo. Pensei a mesma coisa." | Confirmação sem conteúdo; a decisão foi fechada em [09:06] |
| [09:05] *evento*, Diego, Larissa | Entrada de Diego, desculpas, recapitulação | Logística; a recapitulação repete [09:03–09:04] |
| [09:06] Bruno | "Pra quem não tá familiarizado, explica rápido?" | Pedido de explicação; o conteúdo está na resposta de Diego |
| [09:13] Bruno | "E se algum dia a gente quiser escalar?" | Pergunta fundida com a resposta [09:13] Diego |
| [09:14] Larissa | "Beleza. Vamos pra retry…" | Transição de pauta |
| [09:15] Bruno | "Quantas tentativas?" | Pergunta fundida com a resposta |
| [09:16] Larissa | "Cinco fica bom. Qual a progressão…" | Confirmação reafirmada em [09:17] |
| [09:18] Bruno | "Faz sentido. E quem reprocessa?" | Pergunta fundida com a resposta |
| [09:20] Bruno | "HMAC com qual algoritmo?" | Pergunta fundida com a resposta |
| [09:22] Larissa | "Mais alguma coisa de segurança?" | Transição de pauta |
| [09:25] Bruno | "E como ele diferencia?" | Pergunta fundida com a resposta |
| [09:27] Larissa | Tempo de reunião; transição de pauta | Logística |
| [09:28] Diego (×2) | "Faz. E o worker fica onde?", "Beleza." | Pergunta e confirmação sem conteúdo |
| [09:31] Larissa | "Agora o dump rápido dos requisitos…" | Transição de pauta |
| [09:35] Larissa | "Anotado. Esse endpoint admin…" | Transição; o endpoint está em [09:35] Diego |
| [09:39] Larissa | "Boa pergunta. Faz parte do escopo?" | Pergunta fundida com a resposta |
| [09:42] Larissa, Sofia | "Tá fluindo bem…", "Bom." | Transição e confirmação |
| [09:43] Marcos | "E qual o formato do payload?" | Pergunta fundida com a resposta |
| [09:44] Marcos | "Os headers que vão no request?" | Pergunta fundida com a resposta |
| [09:45] Larissa | "Tá fechando bem. Marcos, sobre prazo?" | Transição de pauta |
| [09:47] Larissa | "Resumo rápido pra todo mundo confirmar…" | Anúncio do resumo de [09:48] |
| [09:49] Marcos | "Eu atualizo os clientes hoje à tarde." | Comunicação com clientes, sem conteúdo técnico |
| [09:50] *eventos*, Diego, Larissa | Saídas de Marcos e Sofia; "posso só te falar…", "Pode." | Logística |
| [09:51] Diego | "Beleza, só queria confirmar." | Confirmação sem conteúdo |
| [09:53] Larissa, Diego, Bruno, *evento* | Encerramento | Logística |
