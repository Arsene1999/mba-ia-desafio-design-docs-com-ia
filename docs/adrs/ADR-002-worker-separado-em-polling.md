# ADR-002: Worker em processo separado, com polling de 2 segundos

- **Status:** Aceito
- **Data:** não consta na reunião (reunião de quinta-feira, 09:00)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (Produto)
- **Relacionados:** [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-003](./ADR-003-worker-unico-e-ordem-por-pedido.md), [ADR-004](./ADR-004-retry-com-backoff-e-dlq.md), [ADR-008](./ADR-008-reuso-dos-padroes-do-projeto.md)

## Contexto

Os eventos gravados na `webhook_outbox` ([ADR-001](./ADR-001-outbox-no-mysql.md)) precisam ser lidos e enviados por HTTP. A latência aceitável para os clientes é menor que 10 segundos ([09:02] Marcos).

Hoje o projeto tem um único entry point, `src/server.ts`. Ele sobe a API e tem um desligamento gracioso por SIGINT/SIGTERM com `prisma.$disconnect()` (`src/server.ts:13-21`). O `PrismaClient` é criado por `createPrismaClient()` (`src/config/database.ts:4`). Os scripts do `package.json` (`package.json:10-21`) não têm nenhum processo além da API.

## Decisão

1. O worker faz **polling em loop a cada 2 segundos**: busca os eventos pendentes mais antigos, processa e marca ([09:09] Diego). Larissa: "Worker em polling, 2s. A latência mínima vai ser 2 segundos no pior caso. Aceitamos." ([09:10] Larissa). Marcos: "2 segundos serve" ([09:10] Marcos).
2. A leitura é dos pendentes "em batch pequeno" ([09:08] Diego).
3. O worker roda em **processo separado** da API ([09:11] Diego), com entry point próprio `src/worker.ts` (análogo a `src/server.ts`) e script `npm run worker` ([09:11] Larissa).
4. Usa o mesmo banco, a mesma `DATABASE_URL` e a mesma stack, mas uma **instância própria de `PrismaClient`**, porque o client é por processo ([09:11] Bruno, [09:11] Diego; [09:29] Diego, [09:30] Bruno).
5. A lógica de processamento fica dentro do módulo, "tipo `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts`" ([09:28] Bruno). Ver [ADR-008](./ADR-008-reuso-dos-padroes-do-projeto.md).

## Alternativas Consideradas

### Trigger do banco para acionar o envio
- Levantada por Bruno e **descartada** por Diego. O MySQL não tem listener nativo como o `NOTIFY/LISTEN` do Postgres, e uma trigger só executa SQL, sem notificar processo externo ([09:09] Bruno, [09:09] Diego).

### Worker dentro do processo da API
- **Descartada**: "senão se a API reinicia, perde o worker" ([09:11] Diego).

## Consequências

### Positivas
- O ciclo de vida da entrega fica independente de deploys e reinícios da API.
- O padrão de bootstrap e shutdown de `src/server.ts` e o `createPrismaClient()` podem ser reaproveitados.
- O polling de 2s fica bem abaixo do teto de 10s.

### Negativas
- Mais um processo para operar e monitorar.
- O polling consulta o banco a cada 2s mesmo sem eventos.
- O `errorMiddleware` só existe no pipeline HTTP. O worker precisa de tratamento de erro próprio, por evento, que não derrube o loop.

### Trade-off
Aceitamos até 2s de latência e consultas periódicas ao MySQL em troca de não depender de infraestrutura de mensageria e de isolar o envio do processo da API.

## Questões em aberto

- **Tamanho do lote:** "batch pequeno" não foi quantificado ([09:08] Diego).
- **Travamento:** como recuperar eventos que ficam em `processando` quando o worker cai? Não há lease nem timeout de reivindicação definidos.
- **Desligamento:** como desligar o worker de forma graciosa no meio de um envio HTTP?
- **Configuração:** intervalo, lote e timeout viram variáveis de ambiente? `src/config/env.ts` hoje não tem nenhuma delas.
- **Worker único:** como garantir uma só instância está em [ADR-003](./ADR-003-worker-unico-e-ordem-por-pedido.md).

**Encaminhamento no FDD:** o [FDD](../FDD.md) propõe respostas, marcadas "(proposto)" e pendentes de validação, para: tamanho do lote, lease de `processando` e desligamento gracioso (seção 7) e variáveis de ambiente (seção 9).

## Referências

- Reunião: [09:02] Marcos; [09:08] Diego; [09:09] Bruno, [09:09] Diego; [09:10] Marcos, [09:10] Larissa; [09:11] Diego, [09:11] Larissa, [09:11] Bruno; [09:28] Bruno; [09:29] Diego, [09:30] Bruno.
- Código: `src/server.ts:1-27`; `src/config/database.ts:4`, `:10`; `src/config/env.ts:27`; `package.json:10-21`.
