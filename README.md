# Da Reunião ao Documento: design docs gerados com IA

> Enunciado original do desafio: [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Uma empresa que opera um Order Management System (OMS) em Node.js, TypeScript, Express, Prisma e MySQL decidiu, numa reunião de cerca de 55 minutos, construir um **Sistema de Webhooks de Notificação de Pedidos**: avisar clientes B2B quando o status de um pedido muda, em vez de deixá-los fazendo polling. Da reunião só ficou a transcrição (`TRANSCRICAO.md`). A tarefa foi transformar essa transcrição, junto com o código existente, num pacote de design docs acionável: PRD, RFC, FDD, ADRs e um Tracker de rastreabilidade.

A regra central é que nada pode ser inventado: toda decisão, requisito ou restrição precisa apontar para uma fala da reunião (`[hh:mm] Nome`) ou para um arquivo do código. Por isso, o trabalho foi menos "pedir documentos à IA" e mais desenhar prompts que obrigam a IA a separar o que foi decidido, o que foi descartado ou adiado e o que ela está propondo para preencher lacunas, e a provar a origem de cada item.

## Ferramentas de IA utilizadas

- **Claude Code (CLI, modelos Claude da Anthropic):** a ferramenta única de produção. Leu o código e a transcrição, executou os prompts de cada documento em duas fases, conferiu referências `arquivo:linha` abrindo os arquivos e rodou scripts de validação (timestamps contra a transcrição, caminhos de código, contagem de palavras e de critérios do Tracker).
- **Memória persistente do Claude Code:** guardou as convenções que eu defini ao longo do trabalho (onde ficam os prompts, versionamento, prompts sem conteúdo da reunião), para que valessem em todas as sessões.

## Workflow adotado

**Ordem de produção** (a sugerida pelo enunciado):

1. **Exploração inicial:** diagnóstico técnico do código × reunião e um **resumo filtrado da transcrição** ([`explorer.md`](docs/prompts/first_interactions/explorer.md)).
2. **ADRs:** as 8 decisões, antes de tudo, porque são o esqueleto do resto.
3. **RFC:** a proposta de arquitetura em cima dos ADRs, com as alternativas descartadas e as questões em aberto.
4. **FDD:** o desenho de implementação em cima de ADRs e RFC.
5. **PRD:** por último entre os grandes documentos, como consolidação em linguagem de produto.
6. **Tracker:** varrendo os documentos prontos.
7. **README** (este arquivo).

**Como organizei a interação com a IA:**

- **Um prompt por documento**, em `docs/prompts/<documento>/`, cada um com campo `versao` e um `CHANGELOG.md` em versionamento semântico (MAJOR = estrutura, MINOR = regras, PATCH = redação).
- **Duas fases com parada para revisão.** Na fase 1, a IA grava os insumos num arquivo (`fase-1-*.md`): decisões, alternativas, questões, pontos de integração com `arquivo:linha`, defaults propostos. Eu reviso e aprovo. Só então, na fase 2, ela escreve o documento.
- **Resumo da reunião como fonte.** A transcrição tem 151 falas; o resumo mantém as 118 com conteúdo técnico ou de produto, cada linha com o timestamp original, e registra o que foi removido e por quê. Os prompts leem o resumo e só caem na transcrição se ele não existir. O Tracker é a exceção: confere cada timestamp na transcrição original.
- **Prompts independentes da reunião.** Nenhum prompt cita nomes, valores ou exemplos da reunião; todos extraem isso das fontes. Assim, servem para outra reunião e outro código.
- **Decidido × proposto.** Onde a reunião deixou lacunas (por exemplo, quantas chamadas são "5 tentativas"), o FDD propõe um default marcado "(proposto)", ligado à questão em aberto do RFC que o motiva. O PRD não transforma proposta em requisito.
- **Autochecagem no fim de cada prompt**, item a item contra os critérios de aceite do enunciado, com números calculados (palavras, itens, percentuais), não estimados.

## Prompts customizados

Os prompts completos estão em [`docs/prompts/`](docs/prompts/). Abaixo, três trechos representativos, condensados para caber aqui (o texto integral está nos links).

### 1. Exploração inicial e resumo da transcrição ([`explorer.md`](docs/prompts/first_interactions/explorer.md))

O primeiro prompt já separa o que entra do que não entra, e cria a fonte filtrada que todos os outros usam.

```markdown
Não crie nem edite nenhum arquivo, com uma única exceção: o resumo da transcrição pedido
no item 5. Nunca altere `src/`, `prisma/`, `tests/` nem os arquivos de configuração.
Faça uma análise exploratória e me devolva um diagnóstico técnico cobrindo 4 pontos:

1. Mapeamento do Código Atual: stack, arquitetura, estrutura de pastas, banco de dados e
   como o ciclo de vida de um Pedido funciona hoje (onde ele é criado e onde seu status muda).
2. Padrões Existentes: eventos assíncronos, filas, HTTP clients, autenticação, logs e erros.
3. Cruzamento Transcrição x Código: o que já temos pronto e o que precisa ser construído.
4. Lacunas e Pontos Cegos: o que ficou vago, ambíguo ou sem definição técnica suficiente.
5. Resumo técnico da transcrição.

Regras do resumo:
- Remova cumprimentos, agenda, piadas, confirmações vazias e repetições. Uma confirmação
  só fica se for ela que fecha uma decisão.
- Mantenha decisões e quem as fechou, requisitos, números exatamente como foram ditos,
  restrições, ideias descartadas ou adiadas com o motivo e perguntas sem resposta.
- Toda linha começa com o timestamp e o falante originais, no formato [hh:mm] Nome.
  Não invente, não interprete e não complete o que ficou vago.
```

### 2. Regras de densidade do FDD ([`fdd.md`](docs/prompts/fdd/fdd.md), v1.3.0)

Escritas depois que a primeira versão do FDD saiu com cerca de 6.700 palavras.

```markdown
### Regras de densidade e concisão (obrigatórias, valem para todo o documento)

- Teto global: o docs/FDD.md final tem entre 2.200 e 3.200 palavras, contadas com
  `wc -w` sobre o arquivo inteiro. Se passar do teto, corte prosa antes de cortar
  tabelas, IDs ou referências arquivo:linha.
- Zero prosa redundante: prefira tabelas, listas de 1 linha (máx. 20 palavras por item)
  e diagramas Mermaid. Qualquer parágrafo narrativo tem no máximo 3 linhas.
- Linke, não reexplique: quando uma decisão já estiver no RFC ou num ADR, cite só o valor
  ou a regra em 1 linha, com o link. Nunca reescreva o racional.
- Uma regra, um lugar: cada regra ou valor aparece por extenso em uma seção só; as outras
  referenciam pelo ID (FDD-FLUXO-NN, FDD-ERR-NN etc.).

### Regras de conteúdo (trecho)

- Decidido × proposto: o que veio da reunião ou dos ADRs é escrito como decidido, com
  origem. O que você completou para tornar o FDD acionável é marcado como "(proposto)",
  com a questão do RFC (RFC-QA-NN) ou a lacuna que motiva.
- Contradições: quando a reunião divergir do código, siga o que o código faz e registre
  a divergência em 1 linha.
```

### 3. Regras de formato do Tracker ([`tracker.md`](docs/prompts/tracker/tracker.md), v1.2.0)

O Tracker é a defesa contra alucinação, então o prompt obriga a provar cada origem.

```markdown
Exceção de verificação: todo [hh:mm] Nome que entrar no Tracker é conferido no
TRANSCRICAO.md, a fonte da verdade, por busca da linha "[hh:mm] Nome:". Timestamp que
não existir lá com aquele falante não entra.

O Tracker não cria conteúdo: ele só registra o que já está nos documentos e prova de onde
veio. ADRs, RFC, FDD e PRD nunca são alterados por este prompt: um item sem origem é
relatado para correção, não consertado aqui.

- Fonte: só TRANSCRICAO ou CODIGO.
- Localização: para TRANSCRICAO, [hh:mm] Nome exatamente como a linha existe no
  TRANSCRICAO.md. Nunca use intervalo nem dois nomes no mesmo colchete: desdobre em
  "[hh:mm] Nome1; [hh:mm] Nome2". Para CODIGO, o caminho real do arquivo.
- Quando o documento cita só outro documento, siga a cadeia até a fala ou o arquivo de
  código e registre a origem final.
- Nunca troque a fonte de um item só para bater o percentual.
```

## Iterações e ajustes

Foram **22 versões de prompt em 5 prompts** (ADRs 7, RFC 5, FDD 4, PRD 3, Tracker 3), em 11 iterações: 8 durante a produção e 3 ciclos de revisão crítica do pacote inteiro depois da checklist. Os momentos principais:

1. **Transcrição inteira em todo prompt → resumo rastreável.** Reler as 151 falas a cada documento trazia ruído e confirmações vazias. Criei o resumo filtrado, com o timestamp original em cada linha e a lista do que foi removido, e os prompts de ADRs (v1.1.0) em diante passaram a usá-lo.
2. **Prompts com conteúdo da reunião.** O prompt do RFC trazia nomes, valores e exemplos concretos da reunião, o que induzia a IA a repetir o exemplo em vez de ler a fonte. Na v2.1.0 do RFC e na v1.3.0 dos ADRs, troquei tudo por critérios genéricos e uma lista de "metadados candidatos" extraídos na fase 1.
3. **RFC fora da estrutura pedida.** A primeira versão tinha uma seção "Próximos passos" e o mapa de ADRs nos metadados. A v2.0.0 fixou exatamente as 8 seções do enunciado, na ordem.
4. **FDD inchado.** A v1.0.0 gerou um FDD de cerca de 6.700 palavras, com JSON para cada status de erro e DDL por extenso. A v1.1.0 impôs teto de palavras, limites por seção e a regra "uma regra, um lugar". O template também tinha um bloco JSON que fechava o bloco Markdown externo; passou a usar uma cerca de 4 crases. O FDD final tem cerca de 3.100 palavras.
5. **Diagnóstico errado sobre o código.** O diagnóstico inicial dizia que `NotFoundError` aceita código customizado. A fase 1 do FDD, que exige abrir cada arquivo antes de citá-lo, mostrou que ele fixa `NOT_FOUND` (`src/shared/errors/http-errors.ts`). O FDD passou a prever uma subclasse `WebhookNotFoundError`.
6. **Timestamp inexistente herdado do resumo.** A validação do Tracker contra a transcrição achou `[09:45] Sofia` no PRD e no FDD. A fala do `X-Webhook-Id` é de 09:44; o erro veio do resumo, que agrupava `[09:44–09:45] Sofia, Diego`. Corrigi os dois documentos e o Tracker passou a proibir intervalos e colchetes com dois nomes.
7. **Propostas disfarçadas de decisão.** O Tracker também achou métricas e logs no FDD sem origem na reunião e sem a marca "(proposto)", e um risco com origem "Este FDD". Marquei os itens como propostos, liguei cada um à fala ou ao código que o motiva, e o prompt do Tracker (v1.1.0) ganhou os Tipos `Contexto` e `Observabilidade`.
8. **PRD acima do teto.** A primeira escrita saiu com 2.616 palavras, acima do teto de 2.500. Cortei prosa e uma mitigação sem origem ("priorizar o fluxo principal"), mantendo as tabelas e os IDs.

Depois da checklist, que passou inteira, fiz três ciclos de revisão crítica em todos os arquivos, porque o PRD tinha sido gerado uma única vez:

9. **Ciclo 1: citações e riscos rasos.** Achei 91 citações imprecisas no PRD, no RFC, no FDD e nos ADRs: intervalos (`[hh:mm–hh:mm]`), dois nomes num colchete e timestamps sem nome, herdados dos agrupamentos do resumo. Era o mesmo padrão que tinha gerado o timestamp inexistente da iteração 6. Normalizei todas para um `[hh:mm] Nome` por falante e pus a regra nos prompts. No PRD, quatro riscos tinham "Ver RFC-RISK-NN" como mitigação, efeito da regra "reaproveitar por ID, sem reescrever". Os requisitos não funcionais descreviam o mecanismo (worker, intervalo de leitura) em vez do que o cliente observa. A contagem `wc -w` incluía cerca de 600 pipes de tabela, e foi essa métrica inflada que forçou o corte da iteração 8.
10. **Ciclo 2: documentos desatualizados entre si.** O RFC mandava "definir no FDD" coisas que o FDD já propunha, e os ADRs listavam como abertas questões que o FDD já respondia. Várias origens eram "lacuna do diagnóstico", que não é a transcrição nem o código. Atualizei as mitigações do RFC, fechei cada ADR com uma linha de encaminhamento para as propostas do FDD e troquei as lacunas pelas duas falas que as produzem.
11. **Ciclo 3: Tracker × documentos.** Uma checagem cruzada mostrou linhas em que o Tracker citava timestamps e o documento citava outra coisa: o Tracker tinha resolvido a origem sozinho. Alinhei as duas pontas, dei IDs (`PRD-VAL-NN`) à estratégia de testes do PRD para ela entrar na cobertura e pus a regra de coerência no prompt do Tracker (v1.2.0).

## Como navegar a entrega

**Ordem sugerida de leitura:**

1. [`docs/PRD.md`](docs/PRD.md): por que e o quê (problema, público, objetivos, escopo, requisitos).
2. [`docs/RFC.md`](docs/RFC.md): a proposta de arquitetura, as alternativas descartadas e as questões em aberto.
3. [`docs/adrs/`](docs/adrs/): uma decisão por arquivo, de [ADR-001](docs/adrs/ADR-001-outbox-no-mysql.md) a [ADR-008](docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md).
4. [`docs/FDD.md`](docs/FDD.md): como construir (fluxos, contratos, erros `WEBHOOK_*`, resiliência, observabilidade e integração com o código).
5. [`docs/TRACKER.md`](docs/TRACKER.md): a origem de cada item dos documentos acima.

**Estrutura:**

```
.
├── README.md                         este arquivo (processo)
├── TRANSCRICAO.md                    transcrição original (não alterada)
└── docs/
    ├── PRD.md
    ├── RFC.md
    ├── FDD.md
    ├── TRACKER.md                    294 itens, cobertura de 100%
    ├── adrs/
    │   ├── ADR-001-outbox-no-mysql.md
    │   ├── ADR-002-worker-separado-em-polling.md
    │   ├── ADR-003-worker-unico-e-ordem-por-pedido.md
    │   ├── ADR-004-retry-com-backoff-e-dlq.md
    │   ├── ADR-005-entrega-at-least-once-com-x-event-id.md
    │   ├── ADR-006-hmac-sha256-com-secret-por-endpoint.md
    │   ├── ADR-007-contrato-do-evento-payload-e-headers.md
    │   └── ADR-008-reuso-dos-padroes-do-projeto.md
    └── prompts/                      como cada documento foi gerado
        ├── first_interactions/       explorer.md, diagnóstico e resumo da transcrição
        ├── adrs/                     adrs.md, fase-1-decisoes.md, CHANGELOG.md
        ├── rfc/                      rfc.md, fase-1-insumos.md, CHANGELOG.md
        ├── fdd/                      fdd.md, fase-1-insumos.md, CHANGELOG.md
        ├── prd/                      prd.md, fase-1-insumos.md, CHANGELOG.md
        └── tracker/                  tracker.md, fase-1-inventario.md, CHANGELOG.md
```

O código da aplicação (`src/`, `prisma/`, `tests/`) e as configurações não foram alterados: serviram só de contexto e referência.
