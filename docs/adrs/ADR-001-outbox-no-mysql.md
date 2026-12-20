# ADR-001: Padrão Outbox no MySQL, na mesma transação do `changeStatus`

- **Status:** Aceito
- **Data:** não consta na reunião (reunião de quinta-feira, 09:00)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Relacionados:** [ADR-002](./ADR-002-worker-separado-em-polling.md), [ADR-003](./ADR-003-worker-unico-e-ordem-por-pedido.md), [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-007](./ADR-007-contrato-do-evento-payload-e-headers.md), [ADR-008](./ADR-008-reuso-dos-padroes-do-projeto.md)

## Contexto

Três clientes B2B querem ser notificados quando o status dos seus pedidos muda. Hoje eles fazem polling em `GET /orders` ([09:00] Marcos). O fluxo é só de saída ([09:03] Sofia), e "qualquer coisa abaixo de 10 segundos já é tempo real" ([09:02] Marcos).

O único ponto em que o status muda é `OrderService.changeStatus` (`src/modules/orders/order.service.ts:126`). Ele roda dentro de `this.prisma.$transaction` (`order.service.ts:131`) e recebe um `tx` do tipo `TxClient` (`order.service.ts:24`, `type TxClient = Prisma.TransactionClient`). Dentro da transação, ele:

- valida a transição com `canTransition` (`src/modules/orders/order.status.ts:12`);
- ajusta estoque se for o caso (`order.service.ts:151-156`);
- atualiza o pedido (`order.service.ts:158`);
- grava `order_status_history` (`order.service.ts:159`).

Bruno argumentou que um disparo HTTP síncrono nessa transação faria um cliente lento travar as mudanças de status de outros pedidos, e que não dá para fazer rollback da mudança se o cliente estiver fora do ar ([09:04] Bruno).

**Divergência fala × código:** Bruno disse que a transação "decrementa `stock_quantity`" em toda mudança ([09:04] Bruno). No código, o estoque só é debitado em `PENDING → PAID` (`shouldDebitStock`, `order.status.ts:29`) e só é devolvido em `PAID|PROCESSING → CANCELLED` (`shouldReplenishStock`, `order.status.ts:33`). Nas demais transições a transação faz apenas o update e o insert no histórico.

Hoje não há fila, broker nem Redis no projeto. Também não existe nenhuma tabela de eventos (`prisma/schema.prisma`).

## Decisão

1. Cada mudança de status com webhook interessado grava uma linha na tabela `webhook_outbox` do **MySQL existente**, dentro da **mesma `$transaction`** de `changeStatus` que atualiza `orders` e `order_status_history` ([09:06] Diego, [09:08] Larissa: "Tá decidido então: outbox em MySQL.").
2. Se a inserção na outbox falhar, a transação inteira sofre rollback: "Não pode ter caso de status mudar e evento não sair" ([09:40] Bruno). Diego: "Se ficar fora da transação, perde a garantia toda" ([09:41] Diego).
3. A inserção é feita por uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`. Ela recebe o `tx` da transação corrente e é chamada pelo `order.service`, sem injetar um repository inteiro ([09:41] Bruno, [09:41] Diego).
4. O filtro de status de cada webhook é aplicado **na inserção**: "Se nenhum webhook do customer quer aquele status, nem insere" ([09:34] Bruno, [09:34] Diego).
5. O id da linha é UUID, seguindo o padrão do projeto ([09:51] Larissa). As PKs atuais são `String @id @default(uuid()) @db.Char(36)` (`schema.prisma:26`, `:75`).
6. A tabela tem índices no status (pendente, processando, falhou, entregue) e em `created_at` ([09:08] Diego).
7. O envio HTTP fica a cargo de um worker separado ([ADR-002](./ADR-002-worker-separado-em-polling.md)).

## Alternativas Consideradas

### Disparo HTTP síncrono no `changeStatus`
- **Descartada.** Prende a transação ao tempo de resposta do cliente e não permite desfazer a mudança de status se a entrega falhar ([09:04] Bruno). Diego: "Síncrono está fora de questão" ([09:06] Diego).

### Redis Streams / Redis Cluster
- **Descartada.** Exige subir infraestrutura nova ([09:07] Larissa). Para um time pequeno, "subir Redis Cluster pra isso é overengineering" ([09:07] Diego).

### Injetar o repository de webhooks no `OrderService`
- **Descartada** em favor de uma "função pura recebendo o tx" ([09:41] Diego).

### Aplicar o filtro de status no envio
- **Descartada.** Filtrar na inserção evita gravar linhas que ninguém vai consumir ([09:34] Bruno, [09:34] Diego).

## Consequências

### Positivas
- Atomicidade: se a transação commitou, o evento existe; se fez rollback, o evento some junto ([09:06] Diego).
- Não há infraestrutura nova: mesmo MySQL e mesmo Prisma.
- A mudança em `changeStatus` é pequena, porque o `tx` e o tipo `TxClient` já existem.

### Negativas
- A transação de mudança de status ganha mais uma escrita e passa a depender da tabela de outbox.
- Uma falha na inserção (inclusive de validação) bloqueia a mudança de status.
- A tabela cresce sem limite, já que o arquivamento ficou fora do escopo ([09:08] Diego).

### Trade-off
Aceitamos acoplar a mudança de status à gravação do evento (qualquer falha na outbox reverte o status) em troca da garantia de que nenhum evento se perde e de não subir infraestrutura nova.

## Questões em aberto

- **Granularidade da linha:** uma linha por evento ou por (evento × webhook) quando o cliente tem vários endpoints? Isso define o esquema da outbox, o status "entregue" e o `X-Event-Id` ([ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md)).
- **Histórico de entregas:** a tabela que sustenta `GET /webhooks/:id/deliveries` ([09:34] Marcos) não foi modelada.
- **Limite de 64KB:** se for checado dentro da transação ([09:24] Larissa), um payload grande reverte a mudança de status. Onde ele é aplicado? Ver [ADR-007](./ADR-007-contrato-do-evento-payload-e-headers.md).
- **Concorrência:** `changeStatus` lê o pedido sem `SELECT … FOR UPDATE` (`order.service.ts:132`). Dois PATCHes simultâneos podem gerar eventos com o mesmo `from_status`.
- **Hard delete:** `DELETE /orders/:id` remove o pedido fisicamente. Falta definir se a outbox tem FK para o pedido e o que acontece com eventos pendentes.
- **Retenção:** como limpar as linhas entregues, dado que o arquivamento ficou fora do escopo.

**Encaminhamento no FDD:** o [FDD](../FDD.md) propõe respostas, marcadas "(proposto)" e pendentes de validação, para: granularidade da linha (FDD-FLUXO-01, passo 3), histórico de entregas (tabela `webhook_deliveries`, seção 5), limite de 64KB (FDD-FLUXO-01, passo 4) e hard delete (`order_id` sem FK na outbox). Seguem abertas: concorrência e retenção.

## Referências

- Reunião: [09:03] Larissa; [09:04] Bruno; [09:06] Diego; [09:07] Larissa, [09:07] Diego; [09:08] Diego, [09:08] Larissa; [09:34] Bruno, [09:34] Diego; [09:40] Bruno; [09:41] Bruno, [09:41] Diego; [09:48] Larissa; [09:51] Larissa.
- Código: `src/modules/orders/order.service.ts:24`, `:126`, `:131`, `:151-159`; `src/modules/orders/order.status.ts:12`, `:29`, `:33`; `prisma/schema.prisma:26`, `:75`.
