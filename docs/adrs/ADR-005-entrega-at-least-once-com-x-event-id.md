# ADR-005: Entrega at-least-once com `X-Event-Id` para deduplicação no cliente

- **Status:** Aceito
- **Data:** não consta na reunião (reunião de quinta-feira, 09:00)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Sofia (Segurança), Marcos (Produto)
- **Relacionados:** [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-004](./ADR-004-retry-com-backoff-e-dlq.md), [ADR-007](./ADR-007-contrato-do-evento-payload-e-headers.md)

## Contexto

A combinação de outbox ([ADR-001](./ADR-001-outbox-no-mysql.md)) com retry ([ADR-004](./ADR-004-retry-com-backoff-e-dlq.md)) permite que o mesmo evento seja enviado mais de uma vez. Por exemplo, o cliente pode receber e processar o evento mas responder depois do timeout de 10s ([09:42] Diego). A plataforma precisa dizer ao cliente qual garantia de entrega ela oferece.

## Decisão

1. A plataforma garante **at-least-once**: o cliente pode receber o mesmo evento mais de uma vez ([09:24] Diego).
2. Cada evento carrega o header **`X-Event-Id`** com um **UUID gerado quando o evento entra na outbox**, único por evento ([09:25] Diego).
3. A **deduplicação é responsabilidade do cliente**, pelo `event_id` ([09:25] Diego). Larissa: "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão." ([09:26] Larissa).
4. O comportamento será documentado em destaque no portal de desenvolvedor ([09:26] Marcos).

O projeto já tem a dependência `uuid` (`package.json:32`) e usa UUID em todas as PKs (`prisma/schema.prisma:26`).

## Alternativas Consideradas

### Exactly-once
- **Descartada**: exigiria coordenação dos dois lados e seria muito mais complexo ([09:25] Diego). At-least-once é o padrão de mercado ("Stripe faz assim, GitHub faz assim", [09:25] Diego).

## Consequências

### Positivas
- O worker pode reenviar com segurança em qualquer falha ou dúvida, o que simplifica o retry.
- O modelo segue o padrão de mercado, que os clientes integradores já conhecem.

### Negativas
- Joga responsabilidade para o cliente ([09:25] Sofia): integrações que não deduplicam vão processar eventos repetidos.
- Depende de documentação clara no portal.

### Trade-off
Aceitamos que o cliente precise deduplicar eventos em troca de um mecanismo de entrega simples, sem coordenação entre plataforma e cliente.

## Questões em aberto

- **Vários endpoints:** se o cliente tem mais de um webhook, o `X-Event-Id` é o mesmo em todos os envios do mesmo evento? Depende da granularidade da outbox ([ADR-001](./ADR-001-outbox-no-mysql.md)).
- **Replay da DLQ:** o replay mantém o mesmo `event_id`? Precisaria manter para a deduplicação funcionar ([ADR-004](./ADR-004-retry-com-backoff-e-dlq.md)).

**Encaminhamento no FDD:** o [FDD](../FDD.md) propõe respostas, marcadas "(proposto)" e pendentes de validação, para: vários endpoints (`event_id` por evento × endpoint, FDD-FLUXO-01, passo 3) e replay (mesmo `event_id`, FDD-FLUXO-04).

## Referências

- Reunião: [09:24] Diego; [09:25] Diego, [09:25] Sofia; [09:26] Marcos, [09:26] Larissa; [09:42] Diego; [09:48] Larissa.
- Código: `package.json:32` (`uuid`); `prisma/schema.prisma:26`.
