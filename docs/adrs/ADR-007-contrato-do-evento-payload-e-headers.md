# ADR-007: Contrato do evento: payload enxuto em snapshot e headers padronizados

- **Status:** Aceito
- **Data:** não consta na reunião (reunião de quinta-feira, 09:00)
- **Decisores:** Diego (Plataforma), Bruno (Pedidos), Sofia (Segurança), Larissa (Tech Lead)
- **Relacionados:** [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](./ADR-006-hmac-sha256-com-secret-por-endpoint.md)

## Contexto

O formato do request enviado ao cliente é o contrato público da feature: os clientes vão programar contra ele. O pedido tem campos como `orderNumber`, `customerId` e `totalCents` (`prisma/schema.prisma:76-81`), além dos itens em `order_items`.

Entre a mudança de status e o envio, que pode levar horas por causa do retry ([ADR-004](./ADR-004-retry-com-backoff-e-dlq.md)), o pedido pode mudar de novo.

## Decisão

1. **Payload JSON** com `event_id`, `event_type` ("tipo `order.status_changed`"), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e os campos básicos do pedido, "tipo `total_cents`" ([09:43] Diego).
2. **Sem os itens do pedido**, para não inflar. Quem quiser detalhes consulta `GET /orders/:id` ([09:43] Diego; [09:44] Bruno: "mantém payload enxuto").
3. O payload é **renderizado na inserção na outbox (snapshot)**, e não reconstruído no envio. Larissa: "Se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou." ([09:51] Bruno, [09:52] Larissa, [09:52] Diego).
4. **Headers:**
   - `X-Event-Id`: o UUID do evento ([ADR-005](./ADR-005-entrega-at-least-once-com-x-event-id.md));
   - `X-Signature`: o HMAC ([ADR-006](./ADR-006-hmac-sha256-com-secret-por-endpoint.md));
   - `X-Timestamp`: o momento do envio;
   - `X-Webhook-Id`: o id do endpoint, para clientes com vários cadastros ([09:44] Sofia, [09:45] Diego);
   - `Content-Type: application/json` ([09:44] Diego).
5. **Limite de 64KB** no payload. Acima disso, gera erro em vez de truncar ([09:23] Sofia, [09:24] Diego, [09:24] Larissa). Larissa classificou como requisito não funcional.

## Alternativas Consideradas

### Guardar só o `order_id` e renderizar o payload no envio
- **Descartada**: o evento deixaria de refletir o estado do momento da mudança ([09:52] Larissa). Diego: "snapshot na inserção".

### Incluir os itens do pedido no payload
- **Descartada**: inflaria o payload. O cliente busca os detalhes em `GET /orders/:id` ([09:43] Diego).

### Truncar payloads acima do limite
- **Descartada**: "Se chegou nesse tamanho, tem algo errado" ([09:23] Sofia).

## Consequências

### Positivas
- O evento é fiel ao momento da mudança, mesmo se for entregue horas depois.
- O payload pequeno reduz o custo de envio e de armazenamento na outbox.
- `X-Webhook-Id` permite ao cliente distinguir endpoints.

### Negativas
- A outbox armazena o payload completo de cada evento, o que aumenta o tamanho da tabela ([ADR-001](./ADR-001-outbox-no-mysql.md)).
- O cliente precisa de uma chamada extra a `GET /orders/:id` para obter itens.
- Mudar o formato depois afeta todos os integradores.

### Trade-off
Aceitamos armazenar um snapshot do payload por evento e exigir uma consulta extra para detalhes em troca de um contrato estável, enxuto e fiel ao momento da mudança.

## Questões em aberto

- **Campos básicos:** a lista completa de "campos básicos da order" não foi fechada ([09:43] Diego).
- **Convenção de nomes:** o payload usa snake_case, mas a API responde em camelCase. Qual vale?
- **`timestamp`:** o do payload é o momento do evento ou do envio? O `X-Timestamp` é explicitamente o do envio ([09:44] Diego).
- **Versionamento:** não há campo de versão do contrato (por exemplo `api_version`).
- **Tipos de evento:** a lista de `event_type` não foi fechada. A criação do pedido (`null → PENDING`) e a exclusão física geram evento?
- **Onde aplicar os 64KB:** na inserção (dentro da transação, revertendo a mudança de status, ver [ADR-001](./ADR-001-outbox-no-mysql.md)) ou no envio?
- **Assinatura do timestamp:** a cobertura do `X-Timestamp` pela assinatura está em [ADR-006](./ADR-006-hmac-sha256-com-secret-por-endpoint.md).
- **Filtro vazio:** uma lista de status vazia significa "todos" ou "nenhum"?

**Encaminhamento no FDD:** o [FDD](../FDD.md) propõe respostas, marcadas "(proposto)" e pendentes de validação, para: convenção de nomes e headers (FDD-CONTRATO-10), tipos de evento (seção 3), limite de 64KB (FDD-FLUXO-01, passo 4) e filtro vazio (recusado em FDD-CONTRATO-01). Seguem abertas: campos básicos, semântica do `timestamp` e versionamento.

## Referências

- Reunião: [09:23] Sofia; [09:24] Diego, [09:24] Larissa; [09:43] Diego; [09:44] Bruno, [09:44] Diego; [09:44] Sofia, [09:45] Diego; [09:51] Bruno, [09:52] Larissa, [09:52] Diego.
- Código: `prisma/schema.prisma:74-93` (modelo `Order`).
