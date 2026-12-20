# ADR-004: Retry com backoff (1m/5m/30m/2h/12h) e DLQ em tabela separada

- **Status:** Aceito
- **Data:** não consta na reunião (reunião de quinta-feira, 09:00)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (Produto), Sofia (Segurança)
- **Relacionados:** [ADR-002](./ADR-002-worker-separado-em-polling.md), [ADR-003](./ADR-003-worker-unico-e-ordem-por-pedido.md), [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-008](./ADR-008-reuso-dos-padroes-do-projeto.md)

## Contexto

Endpoints de clientes ficam indisponíveis. Diego lembrou de um cliente que ficou duas horas fora por manutenção planejada ([09:16] Diego). Sem um teto de tentativas, um evento ficaria "pendurado pra sempre se o cliente sumiu" ([09:15] Diego).

Hoje o projeto não tem nenhum agendamento ou reprocessamento assíncrono. O controle de acesso por papel existe em `requireRole` (`src/middlewares/auth.middleware.ts:49`), usado hoje só em `GET /users/:id` (`src/modules/users/user.routes.ts:15`).

## Decisão

1. **Retry com backoff:** o intervalo cresce a cada tentativa ([09:15] Diego). São **5 tentativas**, com a progressão **1 minuto, 5 minutos, 30 minutos, 2 horas, 12 horas**, num total de "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego). Larissa: "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h." ([09:17] Larissa).
2. **Timeout de 10 segundos** por chamada HTTP. Um cliente que não responde nesse prazo conta como falha e vai para retry ([09:42] Sofia, [09:42] Diego).
3. **DLQ em tabela separada**, `webhook_dead_letter`, e não um status "failed" na própria outbox. Ela guarda o payload, o motivo da falha e o timestamp ([09:17] Larissa, [09:18] Diego).
4. **Replay manual** via `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego, [09:35] Diego).
5. O replay exige **role ADMIN**, reaproveitando o `requireRole` existente ([09:36] Larissa), e **registra quem fez o replay** para auditoria ([09:36] Sofia).

## Alternativas Consideradas

### Retry indefinido
- **Descartada**: o evento ficaria pendurado para sempre se o cliente sumir ([09:15] Diego).

### 3 tentativas
- Proposta por Bruno e **descartada**: "3 é pouco", cobre cerca de 30 minutos, e já houve indisponibilidade de 2 horas ([09:16] Bruno, [09:16] Diego).

### DLQ como status "failed" na própria outbox
- **Descartada**: a tabela separada deixa "mais limpa a leitura da outbox principal" e serve de evidência para debug e reprocessamento ([09:17] Larissa, [09:18] Diego).

## Consequências

### Positivas
- Cobre indisponibilidades de várias horas, inclusive a de 2h já vista.
- A DLQ preserva a evidência da falha e permite reprocessar sem perder o evento.
- O replay é restrito e auditável.

### Negativas
- Um evento pode chegar até cerca de 15 horas depois da mudança de status.
- O replay é manual: alguém precisa notar o evento na DLQ e agir.
- **Tensão com a ordem por pedido** ([ADR-003](./ADR-003-worker-unico-e-ordem-por-pedido.md)): enquanto um evento espera horas em backoff, os eventos seguintes do mesmo pedido ou esperam (bloqueando o cliente) ou passam na frente (quebrando a ordem).

### Trade-off
Aceitamos uma latência de entrega de até cerca de 15 horas no pior caso, e o trabalho manual de replay, em troca de tolerar indisponibilidades longas dos clientes sem perder eventos.

## Questões em aberto

- **Contagem:** "5 tentativas" com 5 intervalos significa 1 envio inicial mais 5 retries (6 chamadas) ou 5 chamadas no total?
- **Nome × valores:** o backoff foi chamado de "exponencial" ([09:15] Diego), mas os intervalos foram fixados à mão. Haverá jitter?
- **Janela:** Diego falou em cobrir "até 12 ou 24 horas" ([09:15] Diego) e depois em "quase 15 horas" ([09:17] Diego). Vale a progressão fechada em [09:17] Larissa.
- **O que conta como falha:** só 2xx é sucesso? Redirects 3xx são seguidos? Erros 4xx como 404 ou 410 vão direto para a DLQ ou passam pelos retries?
- **Replay:** mantém o mesmo `event_id` (relevante para a deduplicação do [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md))? Zera o contador de tentativas? Falta um endpoint para **listar** a DLQ, sem o qual ninguém sabe qual `:id` reprocessar.
- **Auditoria:** o registro de quem fez o replay vai para o log Pino ou para uma tabela? O projeto hoje não tem tabela de auditoria.
- **Escalada de privilégio:** `POST /auth/register` é público (`src/modules/auth/auth.routes.ts:10`) e aceita `role: 'ADMIN'` (`src/modules/auth/auth.schemas.ts:7`). Enquanto isso existir, exigir ADMIN no replay não protege nada.
- **Retry × ordem:** a interação com a ordem por pedido está em [ADR-003](./ADR-003-worker-unico-e-ordem-por-pedido.md).

**Encaminhamento no FDD:** o [FDD](../FDD.md) propõe respostas, marcadas "(proposto)" e pendentes de validação, para: contagem e jitter (seção 7), o que conta como falha (FDD-CONTRATO-10), replay e listagem da DLQ (FDD-FLUXO-04, FDD-CONTRATO-08 e 09) e auditoria (`replayed_by_id` e log `webhook_dead_letter_replayed`). Segue aberta: a escalada de privilégio, pré-requisito do deploy (seção 10).

## Referências

- Reunião: [09:15] Diego; [09:16] Bruno, [09:16] Diego; [09:17] Diego, [09:17] Marcos, [09:17] Larissa; [09:17] Larissa, [09:18] Diego; [09:18] Diego; [09:19] Larissa; [09:35] Diego; [09:35] Larissa, [09:36] Sofia; [09:42] Sofia, [09:42] Diego; [09:48] Larissa.
- Código: `src/middlewares/auth.middleware.ts:49`; `src/modules/users/user.routes.ts:15`; `src/modules/auth/auth.routes.ts:10`; `src/modules/auth/auth.schemas.ts:7`.
