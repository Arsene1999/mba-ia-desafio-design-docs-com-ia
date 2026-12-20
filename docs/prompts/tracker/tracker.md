---
prompt: tracker
versao: 1.2.0
data: 2026-12-20
---
**Fonte da reunião:** leia na íntegra o resumo @docs/prompts/first_interactions/transcricao-resumo.md. Só leia o `TRANSCRICAO.md` inteiro se o resumo não existir; nesse caso, avise no início da resposta que usou a transcrição.

**Exceção de verificação:** o Tracker existe para provar origem. Por isso, **todo** `[hh:mm] Nome` que entrar no Tracker é conferido no `TRANSCRICAO.md`, a fonte da verdade, por busca da linha `[hh:mm] Nome:` (com `grep` ou equivalente), sem precisar ler o arquivo inteiro. Timestamp que não existir lá com aquele falante não entra.

**Pré-requisitos:** o Tracker varre os documentos prontos. Verifique, nesta ordem:

1. **ADRs** em `docs/adrs/ADR-NNN-*.md`. Se não existir nenhum, execute antes @docs/prompts/adrs/adrs.md.
2. **RFC** em `docs/RFC.md`. Se for placeholder ou não existir, execute antes @docs/prompts/rfc/rfc.md.
3. **FDD** em `docs/FDD.md`. Se for placeholder ou não existir, execute antes @docs/prompts/fdd/fdd.md.
4. **PRD** em `docs/PRD.md`. Se for placeholder ou não existir, execute antes @docs/prompts/prd/prd.md.

Em cada caso, respeite as fases e paradas do prompt chamado e avise no início da resposta. Só siga para a fase 1 deste prompt quando os quatro estiverem escritos. Leia **todos** na íntegra.

Leia também:

- os insumos de fase 1 das pastas `docs/prompts/adrs/`, `docs/prompts/rfc/`, `docs/prompts/fdd/` e `docs/prompts/prd/`, se existirem;
- o enunciado do desafio em @README.md, na parte do requisito e dos critérios de aceite do Tracker;
- **o código:** abra cada arquivo antes de usá-lo como origem e confirme que o caminho existe.

Você vai produzir `docs/TRACKER.md`, a tabela de rastreabilidade do pacote. Ela liga cada item registrado nos documentos à sua origem na reunião ou no código, e é a defesa do pacote contra conteúdo inventado.

**O Tracker não cria conteúdo:** ele só registra o que já está nos documentos e prova de onde veio. Tudo o que é específico da feature (IDs, itens, timestamps, falantes, caminhos) vem dos documentos e das fontes. Este prompt não traz nenhum desses conteúdos. Não complete lacunas com conhecimento geral.

**Restrição absoluta:** não crie nem altere código da aplicação, esquema do banco, testes nem arquivos de configuração. Escreva apenas em `docs/TRACKER.md` e em `docs/prompts/tracker/fase-1-inventario.md`. ADRs, RFC, FDD e PRD que já existem **nunca** são alterados por este prompt: um item sem origem é relatado para correção, não consertado aqui. Só escreva nos outros documentos nos casos de pré-requisito acima.

Trabalhe em **duas fases** e **pare entre elas** para eu revisar.

---

## Regras de formato (valem para as duas fases)

- **Tabela obrigatória**, com exatamente estas colunas, nesta ordem:

  `| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |`

- **ID:** único em toda a tabela. Use o ID que o documento já dá ao item (`PRD-FR-NN`, `RFC-ALT-NN`, `FDD-CONTRATO-NN`, `ADR-NNN` etc.). Para itens que o documento não numera, use os IDs derivados da tabela abaixo, sempre na ordem em que o item aparece no documento.
- **Documento:** caminho do arquivo a partir da raiz (`docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md`, `docs/adrs/ADR-NNN-titulo.md`).
- **Tipo:** um destes valores: `Requisito Funcional`, `Requisito Não Funcional`, `Objetivo`, `Decisão`, `Alternativa Descartada`, `Fora de Escopo`, `Restrição`, `Trade-off`, `Questão em Aberto`, `Risco`, `Dependência`, `Contrato`, `Erro`, `Fluxo`, `Integração`, `Critério de Aceite`, `Contradição`, `Contexto`, `Observabilidade`, `Validação`, `Proposta`. Use `Contexto` para motivação, problema e descrição do código atual; `Observabilidade` para métricas, logs e tracing; `Proposta` para todo item marcado "(proposto)", qualquer que seja a natureza dele.
- **Coerência com o documento:** quando a linha do item no documento cita uma origem explícita (fala ou caminho de código), a Localização usa exatamente essa origem. Se divergirem, corrija o documento ou a linha antes de seguir: o Tracker não pode "consertar" sozinho uma origem que o documento não mostra. Quando o documento cita só um ADR ou um ID (critérios de aceite, objetivos derivados), a Localização é a fala que sustenta aquele ADR ou requisito.
- **Conteúdo (resumo):** uma linha, no máximo 15 palavras, fiel ao documento. Itens marcados "(proposto)" no documento terminam com "(proposto)".
- **Fonte:** só `TRANSCRICAO` ou `CODIGO`, em maiúsculas, sem outro valor.
- **Localização:**
  - para `TRANSCRICAO`: `[hh:mm] Nome`, exatamente como a linha existe no `TRANSCRICAO.md`. **Nunca** use intervalo (`[hh:mm–hh:mm]`) nem dois nomes no mesmo colchete: desdobre em `[hh:mm] Nome1; [hh:mm] Nome2`. No máximo 3 citações por célula, as mais diretas;
  - para `CODIGO`: o caminho real do arquivo a partir da raiz (`src/...`, `prisma/...`, `tests/...`, `package.json`), sem número de linha. No máximo 2 caminhos por célula.
- **Uma linha por item, uma fonte por linha.** Quando o item tem origem na reunião e no código, escolha a fonte que **sustenta o conteúdo**: decisões, requisitos e itens descartados vêm da reunião; descrições do que o código faz hoje, integrações e contradições com o código vêm do código.

**IDs derivados** (só para itens que o documento não numera):

| Documento | Item | ID derivado |
|---|---|---|
| ADR | A decisão do ADR | `ADR-NNN` |
| ADR | Cada alternativa considerada | `ADR-NNN-ALT-NN` |
| ADR | O trade-off | `ADR-NNN-TO` |
| ADR | Cada referência ao código existente no Contexto | `ADR-NNN-COD-NN` |
| ADR | Cada questão em aberto que cite a reunião ou o código | `ADR-NNN-QA-NN` |
| RFC | Cada bloco da proposta técnica | `RFC-PROP-NN` |
| RFC | Cada item de contexto (motivação, restrição, situação do código) | `RFC-CTX-NN` |
| FDD | Cada linha de escopo | `FDD-ESC-NN` |
| FDD | Cada tabela do modelo de dados | `FDD-DADOS-NN` |
| FDD | Cada parâmetro de resiliência | `FDD-RES-NN` |
| FDD | Cada métrica, evento de log ou regra de tracing | `FDD-OBS-NN` |
| FDD | Cada linha de dependências | `FDD-DEP-NN` |
| Qualquer | Cada contradição reunião × código registrada | `<DOC>-CONTRA-NN` |

---

## Fase 1: inventário (escreva só o arquivo da fase 1, não o Tracker)

Grave em `docs/prompts/tracker/fase-1-inventario.md`, sobrescrevendo a versão anterior se existir. O arquivo começa com um cabeçalho que traz a versão deste prompt (campo `versao`), a data, a fonte usada (resumo ou transcrição) e se os quatro documentos foram lidos ou gerados. Depois vêm cinco listas:

1. **Itens identificáveis por documento:** para cada documento (cada ADR, RFC, FDD e PRD), a contagem de itens identificáveis e a lista de IDs, nativos e derivados. Item identificável é toda linha de tabela com ID, todo item de lista numerado ou com ID, e todo item que a tabela de IDs derivados cobre. Prosa de transição, metadados e links não contam.
2. **Origem de cada item:** para cada ID, a fonte proposta (`TRANSCRICAO` ou `CODIGO`) e a localização. Quando o documento cita só outro documento (por exemplo, um item do PRD que aponta para um risco do RFC, ou um objetivo do FDD que aponta para um ADR), **siga a cadeia** até a fala ou o arquivo de código e registre a origem final.
3. **Itens "(proposto)":** para cada um, a fala ou o arquivo de código que **motiva** a proposta (a lacuna, a questão em aberto ou a ambiguidade), que vira a localização dele com o Tipo `Proposta`. Se nem isso existir, o item vai para a lista 4.
4. **Problemas encontrados:**
   - itens sem nenhuma origem identificável (ID, documento, trecho) e a correção sugerida no documento de origem;
   - timestamps citados nos documentos que **não existem** no `TRANSCRICAO.md` com aquele falante;
   - caminhos de código citados que **não existem** no repositório;
   - divergências do mesmo item entre documentos (valores ou decisões diferentes).
5. **Projeção dos critérios:**
   - cobertura: itens que terão linha ÷ itens identificáveis (meta do enunciado: ≥ 80%; meta deste prompt: ≥ 95%);
   - percentual de linhas com Fonte = `TRANSCRICAO` (meta do enunciado: ≥ 70%);
   - número de linhas com Fonte = `CODIGO` (meta do enunciado: ≥ 5; meta deste prompt: ≥ 10).
   Se alguma projeção ficar abaixo da meta do enunciado, diga quais itens resolveriam isso. Nunca troque a fonte de um item só para bater o percentual.

Na resposta, mostre o resumo do arquivo (contagens, problemas e projeção) e o caminho dele. Depois pare e espere a minha aprovação.

---

## Fase 2: escrever o Tracker (só depois da minha aprovação da fase 1)

Crie `docs/TRACKER.md`, substituindo o conteúdo provisório, com esta estrutura:

````markdown
# Tracker de Rastreabilidade

<2 linhas, no máximo: o que a tabela liga e como ler. Diga que os timestamps foram conferidos no `TRANSCRICAO.md` e os caminhos no repositório.>

## Cobertura

| Documento | Itens identificáveis | Itens no Tracker | Cobertura |
|---|---|---|---|
| docs/PRD.md | ... | ... | ...% |
| ... | | | |
| **Total** | ... | ... | ...% |

<1 linha: percentual de linhas TRANSCRICAO e número de linhas CODIGO.>

## Tabela de rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ... | ... | ... | ... | TRANSCRICAO | [hh:mm] Nome |
| ... | ... | ... | ... | CODIGO | src/... |
````

Regras da fase 2:

- **Uma única tabela de rastreabilidade**, nas colunas obrigatórias, sem colunas extras e sem quebrar em várias tabelas. As linhas seguem a ordem: PRD, RFC, ADRs (em ordem numérica) e FDD; dentro de cada documento, a ordem em que os itens aparecem.
- **Só itens aprovados na fase 1.** Itens da lista 4 (sem origem) não entram; ficam relatados na autochecagem.
- **Sem itens inventados:** toda linha corresponde a um item que existe no documento indicado, com o mesmo ID e o mesmo sentido.
- **Timestamps:** todos no formato `[hh:mm] Nome`, todos conferidos no `TRANSCRICAO.md`. Nenhum intervalo e nenhum colchete com dois nomes.
- **Caminhos:** todos reais, conferidos no repositório.
- **Cobertura:** no mínimo 80% dos itens identificáveis de cada documento e do total; busque 95% ou mais.
- **Equilíbrio de fontes:** no mínimo 70% das linhas com `TRANSCRICAO` e no mínimo 5 com `CODIGO`, refletindo a origem real de cada item.
- **Sem seções além das do template.**

## Autochecagem final (mostre o resultado)

Ao terminar, me devolva:

1. O caminho do arquivo criado, a versão deste prompt usada (campo `versao`), se os quatro documentos foram lidos ou gerados, e o número total de linhas da tabela.

2. Uma checagem item a item, contra os critérios de aceite do Tracker no enunciado e as regras deste prompt, com os números calculados por script ou contagem sobre o arquivo (não estimados):

   - [ ] `docs/TRACKER.md` existe e a tabela tem exatamente as colunas `ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização`

   - [ ] Toda linha cuja origem o documento cita explicitamente tem a mesma Localização do documento (diga quantas linhas conferiu e quantas divergências corrigiu)

   - [ ] Pelo menos 80% dos itens identificáveis têm linha (diga o total e o percentual por documento)

   - [ ] Pelo menos 70% das linhas têm Fonte = `TRANSCRICAO` com `[hh:mm] Nome` válido (diga o percentual)

   - [ ] Todos os timestamps existem no `TRANSCRICAO.md` com o falante indicado (diga quantos foram conferidos e quantos falharam)

   - [ ] Pelo menos 5 linhas têm Fonte = `CODIGO` com caminho real (diga quantas e confirme que todos os caminhos existem)

   - [ ] IDs únicos, Fonte só `TRANSCRICAO` ou `CODIGO`, nenhum intervalo de timestamp

3. Os itens que ficaram de fora por falta de origem, com a correção sugerida em cada documento, e as divergências entre documentos encontradas.
