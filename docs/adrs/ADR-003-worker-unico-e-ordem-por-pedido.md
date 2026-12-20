# ADR-003: Worker único e ordem garantida apenas por `order_id`

- **Status:** Aceito
- **Data:** não consta na reunião (reunião de quinta-feira, 09:00)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Marcos (Produto)
- **Relacionados:** [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-separado-em-polling.md), [ADR-004](./ADR-004-retry-com-backoff-e-dlq.md)

## Contexto

Um pedido pode passar por PAID, PROCESSING e SHIPPED em sequência rápida, e o cliente precisa receber os eventos na ordem certa ([09:12] Larissa). A máquina de estados do pedido é linear até os estados terminais (`src/modules/orders/order.status.ts:4-9`), então a ordem dos eventos de um mesmo pedido tem significado para o cliente.

## Decisão

1. Roda **um único worker** ([ADR-002](./ADR-002-worker-separado-em-polling.md)). Ele processa a outbox na ordem de `created_at` ([09:12] Diego).
2. A ordem é garantida **por `order_id`, e só enquanto houver um único worker**. Não há garantia de ordem global ([09:12] Diego: "single-worker e ordering implícita por order_id"; [09:13] Larissa).
3. Isso fica documentado como **limitação conhecida** ([09:13] Larissa). Os clientes nunca pediram ordem global ([09:14] Marcos).

## Alternativas Consideradas

### Vários workers em paralelo, com partição por `order_id` ou lock pessimista
- **Adiada**: "isso é problema do futuro, não agora" ([09:13] Diego). Fica como caminho de escala, não como decisão atual.

### Garantia de ordem global
- **Descartada**: os clientes nunca pediram ([09:14] Marcos).

## Consequências

### Positivas
- Ordem por pedido sem mecanismo extra de coordenação.
- Implementação simples do loop de polling.

### Negativas
- A vazão fica limitada a um worker.
- Escalar horizontalmente quebra a garantia de ordem até que se implemente particionamento ou lock.
- **Tensão com o retry** ([ADR-004](./ADR-004-retry-com-backoff-e-dlq.md)): se o evento PAID de um pedido entra em backoff de até 12h, o evento SHIPPED do mesmo pedido fica esperando ou sai antes? Esperar trava a entrega para aquele cliente. Seguir quebra a ordem por `order_id`. A reunião não resolveu isso.

### Trade-off
Aceitamos um teto de vazão (um worker) e uma ordem garantida só por pedido em troca de simplicidade e de não precisar de coordenação entre workers agora.

## Questões em aberto

- **Retry × ordem:** o que acontece com eventos posteriores do mesmo `order_id` enquanto um evento anterior está em retry ou na DLQ ([ADR-004](./ADR-004-retry-com-backoff-e-dlq.md))?
- **Desempate:** com PK UUID ([09:51] Larissa), dois eventos com o mesmo `created_at` não têm critério de desempate. O campo `createdAt` existente usa `DateTime @default(now())` (`prisma/schema.prisma:84`), e a precisão da coluna nova não foi definida.
- **Como impedir dois workers:** dois deploys ou réplicas rodando ao mesmo tempo quebram a premissa. O mecanismo (por exemplo `GET_LOCK` no MySQL ou `SELECT … FOR UPDATE SKIP LOCKED`) não foi discutido.

**Encaminhamento no FDD:** o [FDD](../FDD.md) propõe respostas, marcadas "(proposto)" e pendentes de validação, para: retry × ordem (FDD-FLUXO-02, passo 3), desempate (coluna `seq`, seção 5) e instância única (`GET_LOCK`, seção 7).

## Referências

- Reunião: [09:12] Larissa, [09:12] Diego; [09:13] Diego, [09:13] Larissa; [09:14] Marcos.
- Código: `src/modules/orders/order.status.ts:4-9`; `prisma/schema.prisma:84`.
