# Diagnóstico técnico: OMS × webhooks de notificação de pedidos

> Resultado da análise exploratória pedida em [`explorer.md`](./explorer.md).
> Fontes: `TRANSCRICAO.md` (lida inteira) e todo o código em `src/`, `prisma/` e `tests/`.

**Resumo:** a base atual tem bons padrões para reaproveitar: módulos, erros, logs, validação e uma transação única na mudança de status. Mas não tem nenhuma infraestrutura assíncrona: nada de fila, worker, cliente HTTP ou eventos. O que mais preocupa é a segurança. O `/auth/register` é público e aceita `role: ADMIN`, nenhum usuário está ligado a um cliente, e a regra de retry contradiz a garantia de ordem.

---

## 1. Mapeamento do código atual

### Stack

| Camada | Tecnologia |
|---|---|
| Runtime | Node ≥ 20, TypeScript 5.6, ESM (`"type": "module"`) |
| HTTP | Express 4.21, rotas em `/api/v1` |
| Banco / ORM | MySQL 8.0 (docker-compose), Prisma 5.22 |
| Validação | Zod 3.23 (entrada das rotas e também `env.ts`) |
| Autenticação | `jsonwebtoken` (HS256) + `bcrypt` |
| Logs | Pino 9 (+ `pino-pretty` em dev) |
| Testes | Vitest + Supertest, contra MySQL real, em fork único e sem paralelismo |

### Arquitetura

É um monólito modular em camadas, `routes → controller → service → repository`. As dependências são ligadas à mão em `src/app.ts:26` (`buildControllers`), sem container de injeção.

```
src/
├── server.ts            # único entry point (API) + desligamento gracioso
├── app.ts               # liga as dependências e os middlewares
├── config/              # env.ts (Zod) e database.ts (PrismaClient singleton)
├── middlewares/         # auth, error, request-logger, validate
├── modules/{auth,users,customers,products,orders}/
│     *.controller / *.service / *.repository / *.routes / *.schemas
├── routes/index.ts      # monta o router da API
└── shared/              # errors/, http/response.ts (paginação), logger/
```

### Modelo de dados

Em `prisma/schema.prisma`: `users` (roles ADMIN/OPERATOR), `customers`, `products`, `orders`, `order_items`, `order_status_history` e `order_number_sequence`. As PKs são UUID `CHAR(36)`. Não existe tabela de eventos, de jobs nem de auditoria.

### Ciclo de vida de um pedido

- **Criação:** `POST /orders` chama `OrderService.create` (`src/modules/orders/order.service.ts:50`).
  - Tudo roda numa única `$transaction`: valida o cliente e os produtos ativos, calcula os totais no servidor e reserva o `orderNumber` via `order_number_sequence`.
  - O pedido é criado em `PENDING`, com uma linha de histórico `fromStatus: null`.
- **Mudança de status:** `PATCH /orders/:id/status` chama `OrderService.changeStatus` (`order.service.ts:126`). É o único ponto onde o status muda. Dentro da `$transaction`:
  1. lê o pedido com os itens, sem `SELECT … FOR UPDATE`;
  2. valida a transição em `canTransition` (`order.status.ts`);
  3. debita estoque só em `PENDING → PAID` e devolve estoque em `PAID|PROCESSING → CANCELLED`;
  4. faz `order.update` (linha 158) e `orderStatusHistory.create` (linha 159);
  5. relê o pedido completo e retorna.
- **Máquina de estados:** `PENDING → PAID|CANCELLED`, `PAID → PROCESSING|CANCELLED`, `PROCESSING → SHIPPED|CANCELLED`, `SHIPPED → DELIVERED`. `DELIVERED` e `CANCELLED` são terminais.
- **Exclusão:** `DELETE /orders/:id` faz exclusão física (hard delete), só em `PENDING` ou `CANCELLED`, com cascade nos itens e no histórico.

> Correção à fala do Bruno: o estoque **não** é decrementado em toda mudança de status, só em `PENDING → PAID`. A transação é mais leve do que foi descrito.

---

## 2. Padrões existentes

| Tema | Situação atual |
|---|---|
| **Eventos assíncronos** | Não existem. Nenhum EventEmitter, hook, outbox ou `setInterval`. |
| **Fila / mensageria** | Não existe. Também não há Redis nem broker no docker-compose. |
| **Integrações HTTP de saída** | Não existem. Não há axios nem got. O Node 20 já traz `fetch` e `AbortSignal.timeout()`, suficientes para o timeout de 10s. |
| **Workers / processos** | Só existe `server.ts`. O `server.ts` já tem um padrão de desligamento (SIGINT/SIGTERM + `prisma.$disconnect`) que dá para copiar. |
| **Autenticação** | JWT com `{sub, email, role}`. `authenticate` e `requireRole(...)` estão em `auth.middleware.ts`. O `requireRole` só é usado hoje em `GET /users/:id`. **Nenhum usuário está ligado a um `Customer`.** |
| **Logs** | Pino com `redact` (authorization, cookie, password, token) e `service: 'order-management-api'` fixo no código. O request logger gera e propaga o `X-Request-Id`. |
| **Erros** | `AppError(statusCode, errorCode, details)` mais subclasses (`ConflictError`, `InvalidStatusTransitionError`…). O `errorMiddleware` trata AppError, ZodError e Prisma P2002/P2025. |
| **Validação** | Middleware `validate({body, query, params})` com Zod. Os erros saem como `VALIDATION_ERROR`. |
| **Paginação** | `shared/http/response.ts` (`paginated`), útil para a listagem de entregas. |
| **Auditoria** | Não existe. A única trilha é o `changedById` no histórico de status. |
| **Testes** | `tests/setup.ts` limpa as tabelas à mão, numa lista fixa. Toda tabela nova precisa entrar nessa lista. |

---

## 3. Transcrição × código

### O que dá para reaproveitar como está

- A `$transaction` de `changeStatus` já existe e recebe `tx`. Inserir o `publishWebhookEvent(tx, …)` antes do `return` encaixa direto, e o tipo `TxClient` já está declarado.
- O padrão de módulo serve para `src/modules/webhooks/`.
- Para os erros `WEBHOOK_*`, `AppError`, `NotFoundError`, `ConflictError` e `UnprocessableEntityError` já aceitam código customizado.
- O `requireRole('ADMIN')` serve para o endpoint de replay.
- O `validate` com Zod resolve a URL `https`: `z.string().url().startsWith('https://')`.
- `createPrismaClient()` e `env.ts` podem ser importados pelo `worker.ts`.
- O `uuid` já é dependência, e o `node:crypto` nativo resolve o HMAC-SHA256 e a geração de secrets (`randomBytes`).
- `paginated()` serve para `GET /webhooks/:id/deliveries`.

### O que precisa ser ajustado

- **Logger:** o `service` está fixo como `order-management-api`. O worker precisa de outro nome, ou de um logger filho. Também falta `*.secret` nos `redactPaths`.
- **`errorMiddleware`:** só serve para HTTP. O worker precisa de um tratamento de erro próprio, por evento, que nunca derrube o loop.
- **`package.json`:** faltam os scripts `worker` e `dev:worker`. O `build` já compila `src/` inteiro.
- **`tests/setup.ts`:** precisa limpar as tabelas novas.

### O que precisa ser construído do zero

- Os modelos Prisma e a migração: configuração do webhook, `webhook_outbox` e `webhook_dead_letter`. Também uma tabela de entregas, que **nem foi citada na reunião** (ver a seção 4).
- O entry point `src/worker.ts` e o processador: polling, lote, backoff, timeout, transição para a DLQ.
- A assinatura HMAC, a geração e rotação de secrets com período de carência (grace period).
- O CRUD de webhooks, o endpoint de entregas, o endpoint de replay da DLQ e o log de auditoria do replay.
- O vínculo entre usuário e cliente, se for exigido isolamento por cliente.

---

## 4. Lacunas e pontos cegos

### Críticos: travam a implementação ou criam risco

1. **Escalada de privilégio já existente.** `POST /auth/register` é público e aceita `role: 'ADMIN'` (`auth.schemas.ts`). A regra "replay só para ADMIN" não protege nada enquanto isso existir.
2. **Sem isolamento por cliente.** "Usuários que representam o cliente" não existem no modelo: `User` não tem `customerId`. Com "CRUD liberado para qualquer usuário autenticado", o usuário da Atlas pode listar ou alterar os webhooks da MaxDistribuição e ler os payloads e respostas das entregas dela.
3. **Retry contradiz a ordem.**
   - Se o evento `PAID` do pedido X entra em backoff de 12h, o evento `SHIPPED` do mesmo pedido espera ou é enviado antes? Se espera, um cliente fora do ar trava a fila. Se não espera, a ordem por `order_id` deixa de valer.
   - Além disso, a ordenação por `created_at` com PK UUID não tem critério de desempate (DATETIME(3), empate no mesmo milissegundo). A pergunta do Diego sobre auto-increment fazia sentido.
4. **Desdobramento por endpoint.** Um cliente com dois webhooks gera uma linha de outbox por evento ou uma por (evento × webhook)? O `X-Event-Id` é o mesmo nos dois? O status "entregue" fica em qual granularidade? Isso define o esquema inteiro.
5. **A tabela de entregas não foi modelada.** O `GET /webhooks/:id/deliveries` pede status, payload, resposta e tempo de resposta por tentativa, mas só se falou de outbox e DLQ. Faltam o limite de tamanho do corpo de resposta salvo e a retenção.
6. **O HMAC não cobre o timestamp.** A decisão foi assinar só o corpo, e o `X-Timestamp` vai solto. Assim a proteção contra replay não funciona, porque um atacante reenvia com outro timestamp. O padrão de mercado assina `timestamp + "." + body`. Também ficaram indefinidos:
   - a codificação da assinatura (hex ou base64, com ou sem prefixo `sha256=`);
   - a janela de tolerância do timestamp.
7. **Rotação de secret em webhook de saída.** "A antiga continua válida por 24h" só faz sentido se nós **enviarmos duas assinaturas** nesse período, por exemplo `X-Signature: v1=…,v1=…`. Nada disso foi definido. Também faltam:
   - quem pode rotacionar;
   - se a secret aparece uma única vez;
   - **como é guardada**: ela precisa ser recuperável para assinar, então não dá para usar hash. Vai ser cifrada em repouso? Com qual chave e qual variável de ambiente?
8. **SSRF.** Exigir `https` não basta. Falta bloquear localhost, IPs privados, `169.254.169.254` e DNS rebinding, e definir a política de redirects (seguir ou não).
9. **O limite de 64KB dentro da transação.** Se a validação de tamanho falhar dentro do `changeStatus`, a mudança de status sofre rollback. É isso mesmo que se quer? Onde o limite é checado: na inserção ou no envio?

### Importantes: comportamento indefinido

- **Número de tentativas:** "5 tentativas" com 5 intervalos (1m/5m/30m/2h/12h) dá 1 envio inicial + 5 retries, ou seja, 6 chamadas? Ou são 5 no total? Também não se falou de jitter. E chamar de "backoff exponencial" é impreciso, porque os intervalos foram fixados à mão.
- **O que conta como falha:** só 2xx é sucesso? 3xx segue o redirect? 4xx como 410 ou 404 vira falha permanente imediata, ou também passa pelos retries?
- **Recuperação de travamento:** um evento que fica em `PROCESSING` quando o worker cai precisa de um lease ou timeout de reivindicação. Não foi definido.
- **Garantia de worker único:** como impedir dois workers em paralelo (dois deploys, réplicas)? Opções: lock no MySQL (`GET_LOCK`) ou `SELECT … FOR UPDATE SKIP LOCKED` via `$queryRaw`. Também falta o tamanho do lote ("batch pequeno").
- **Concorrência já existente:** `changeStatus` não trava a linha do pedido. Dois PATCHes simultâneos podem ler o mesmo `from` e gerar eventos inconsistentes.
- **Payload:**
  - padrão de nomes: snake_case no payload, enquanto a API responde em camelCase;
  - `timestamp` é a hora em que o evento ocorreu ou a hora do envio?
  - falta um campo de versão (`api_version`);
  - a lista completa de `event_type` não foi fechada;
  - a criação do pedido (`null → PENDING`) gera evento? E a exclusão física?
- **Filtro de status:** lista vazia significa "todos" ou "nenhum"? E se o cliente alterar o filtro, o que acontece com os eventos que já estão na outbox?
- **Ciclo de vida do webhook:** o que acontece com os eventos pendentes se o webhook for excluído ou desativado? Ele é desativado sozinho depois de N falhas? A FK da outbox para o pedido sobrevive ao hard delete?
- **Replay da DLQ:** mantém o mesmo `event_id`? Deveria, por causa da deduplicação. Zera as tentativas? Também falta um `GET` para listar a DLQ, porque sem ele ninguém sabe qual `:id` reprocessar. E a auditoria vai para o Pino ou para uma tabela?
- **Rota de cadastro:** o `customer_id` vai "no body ou no path" e isso não foi fechado.
- **Operação:**
  - limpeza das tabelas, já que o arquivamento ficou fora do escopo e as tabelas só crescem;
  - métricas e alertas da fila (atraso, tamanho da DLQ);
  - desligamento gracioso do worker no meio de um envio;
  - variáveis de ambiente novas (intervalo, lote, timeout, chave de cifra).
- **Prazo:** "até o fim do trimestre" contra "fim de novembro", com 3 sprints e mais 2 dias de revisão da Sofia. O prazo não foi conciliado.

---

## Próximos passos sugeridos

Antes de abrir o FDD/RFC (hoje `docs/` só tem placeholders), vale fechar com o time os itens críticos 1–4 e 6–7. Eles mudam o esquema do banco e o contrato com os clientes. O resto pode entrar no documento como decisão padrão proposta.
