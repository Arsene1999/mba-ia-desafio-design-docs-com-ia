---
prompt: rfc
versao: 2.3.0
data: 2026-12-13
---
**Fonte da reunião:** leia na íntegra o resumo @docs/prompts/first_interactions/transcricao-resumo.md. Só leia o `TRANSCRICAO.md` se o resumo não existir; nesse caso, avise no início da resposta que usou a transcrição. Nos dois casos, as citações usam o `[hh:mm] Nome` original da fala.

**Formato das citações:** cada fala é citada como `[hh:mm] Nome`, um colchete por falante: sem intervalos (`[hh:mm–hh:mm]`), sem dois nomes num colchete (`[hh:mm] A, B`) e sem timestamp sem nome. O resumo agrupa falas próximas: desfaça o agrupamento e cite a fala exata de cada pessoa, conferindo no `TRANSCRICAO.md` sempre que o resumo agrupar.

**Origens:** toda origem é uma fala (`[hh:mm] Nome`) ou um caminho de código. Uma lacuna, ponto que ninguém levantou mas que surge do cruzamento de duas decisões, cita as duas falas que a produzem ("Lacuna entre `[hh:mm] Nome` e `[hh:mm] Nome`"); "lacuna do diagnóstico" sozinha não é origem. Se o FDD já existir, cada mitigação e cada questão em aberto que ele responde como "(proposto)" cita o ID do FDD, e nenhuma mitigação manda "definir no FDD" o que o FDD já define.

**ADRs (pré-requisito):** procure os ADRs em `docs/adrs/`, nos arquivos `ADR-NNN-*.md`. Eles são a base do RFC: cada decisão do RFC vem de um ADR.

- **Se existirem:** leia **todos** na íntegra e siga para a fase 1 deste prompt.
- **Se não existir nenhum:** não escreva o RFC. Execute antes o prompt de ADRs @docs/prompts/adrs/adrs.md, respeitando as fases e paradas dele (incluindo a minha aprovação entre elas). Avise no início da resposta que os ADRs não existiam e que você está gerando-os por esse prompt. Só volte para a fase 1 deste prompt depois que os ADRs estiverem escritos em `docs/adrs/`.

Leia também:

- o resultado da fase 1 dos ADRs, @docs/prompts/adrs/fase-1-decisoes.md, com as listas de descartados, adiados e lacunas (se não existir, use as seções "Alternativas Consideradas" e "Questões em aberto" dos próprios ADRs);
- o diagnóstico @docs/prompts/first_interactions/diagnostico-exploratorio.md;
- o código que os ADRs e o diagnóstico citam, para confirmar cada referência antes de usá-la.

Você vai produzir `docs/RFC.md`, a proposta técnica da feature discutida na reunião, no formato de um documento submetido à equipe para revisão.

O RFC trabalha em nível de **arquitetura**. Ele responde "o que propomos e por quê", com as alternativas que foram para a mesa e as questões em aberto. O "como construir" (esquemas de dados, contratos de API, matriz de erros, código) fica no FDD. Os ADRs já registram cada decisão em detalhe; o RFC consolida e linka, sem copiar.

**Tudo o que é específico da feature vem das fontes acima:** nome da feature, participantes e papéis, decisões, valores, alternativas, prazos e riscos. Este prompt não traz nenhum desses conteúdos. Não complete lacunas com conhecimento geral sobre o tema.

**Restrição absoluta:** não crie nem altere código da aplicação, esquema do banco, testes nem arquivos de configuração. Escreva apenas em `docs/RFC.md` e em `docs/prompts/rfc/fase-1-insumos.md`. Só escreva em `docs/adrs/` e em `docs/prompts/adrs/` no caso acima, quando os ADRs não existirem e você estiver executando o prompt de ADRs. ADRs que já existem nunca são alterados por este prompt.

Trabalhe em **duas fases** e **pare entre elas** para eu revisar.

---

## Fase 1: levantar os insumos (escreva só o arquivo da fase 1, não o RFC)

Grave em `docs/prompts/rfc/fase-1-insumos.md`, sobrescrevendo a versão anterior se existir. O arquivo começa com um cabeçalho que traz a versão deste prompt (campo `versao`), a data e a fonte usada (resumo ou transcrição). Depois vêm cinco listas:

1. **Metadados candidatos:**
   - o nome da feature;
   - os participantes da reunião, com o papel de cada um, que serão os revisores;
   - quem ficou responsável pelo documento de design, se alguém foi designado (com `[hh:mm] Nome`), que será o autor;
   - a data da reunião, se constar.
   O que não constar nas fontes fica marcado como "não consta na reunião".
2. **Mapa decisão → ADR:** cada decisão que entra na proposta, em uma frase, com o ADR de origem (arquivo e link relativo a `docs/`). Se alguma decisão da proposta não tiver ADR, sinalize. Ela só entra no RFC com origem `[hh:mm] Nome`.
3. **Alternativas candidatas:** alternativas **discutidas e descartadas na reunião**, com quem levantou, quem descartou, o motivo dito e o trade-off em uma frase ("ganharíamos X, mas perderíamos Y"). Recomende **de 3 a 5** para o RFC, priorizando as de maior peso arquitetural, ou seja, as que mudariam a forma da solução, e não um parâmetro dela. Itens apenas adiados não são alternativas descartadas.
4. **Questões em aberto candidatas**, separadas em três grupos:
   - **adiados pela reunião:** pontos que a reunião levantou e deixou explicitamente para depois, com timestamp;
   - **ambiguidades da fala:** pontos em que a reunião foi vaga ou contraditória, com timestamp;
   - **lacunas do diagnóstico** que afetam a arquitetura, marcadas como tal.
   Para cada uma, diga quem precisa decidir e qual ADR ela afeta. Recomende **de 4 a 8**, com pelo menos 2 que tenham timestamp da reunião.
5. **Riscos candidatos:** riscos técnicos, de segurança e de prazo, com a origem (`[hh:mm] Nome`, `arquivo:linha` ou "lacuna do diagnóstico") e o ADR relacionado. Inclua obrigatoriamente:
   - toda tensão entre decisões que os ADRs registram nas suas Consequências ou Questões em aberto;
   - todo conflito entre o prazo pedido e a estimativa feita na reunião, se houver.

Na resposta, mostre o mesmo conteúdo do arquivo e o caminho dele. Depois pare e espere a minha aprovação.

---

## Fase 2: escrever o RFC (só depois da minha aprovação da fase 1)

Crie `docs/RFC.md`, substituindo o conteúdo provisório. Siga **exatamente** esta estrutura, em português: são 8 seções, nesta ordem e com estes títulos, sem seções a mais nem a menos.

1. **Metadados:** autor, status, data e revisores. Use os participantes da reunião como revisores.
2. **Resumo executivo (TL;DR):** a proposta em poucas linhas.
3. **Contexto e problema.**
4. **Proposta técnica:** visão geral da solução, sem descer ao detalhe de implementação do FDD.
5. **Alternativas consideradas:** pelo menos 2 alternativas reais discutidas e descartadas na reunião, cada uma com o trade-off que levou ao descarte.
6. **Questões em aberto:** pelo menos 2 pontos levantados na reunião e não decididos ou adiados.
7. **Impacto e riscos.**
8. **Decisões relacionadas:** links para os ADRs correspondentes.

Template:

```markdown
# RFC-001: <nome da feature>

## 1. Metadados

| Campo | Valor |
|---|---|
| **Autor** | <responsável pelo documento de design designado na reunião, com `[hh:mm] Nome`; se ninguém foi designado, "a definir"> |
| **Status** | Em revisão |
| **Data** | <data da geração> (reunião de origem: <data, se constar na reunião>) |
| **Revisores** | <participantes da reunião, com o papel de cada um> |

## 2. Resumo executivo (TL;DR)
<3 a 5 linhas: problema, abordagem proposta, garantias oferecidas e principal trade-off.>

## 3. Contexto e problema
<Por que agora, quem pediu, como funciona hoje, as restrições ditas na reunião e o ponto do código que a feature toca. Cite a reunião e o código.>

## 4. Proposta técnica
<Visão geral da solução em blocos: os componentes envolvidos, como se relacionam, e quais garantias e limites a proposta oferece. Cada bloco em uma ou duas frases, com link para o ADR que o decide. Um diagrama Mermaid simples de fluxo é bem-vindo.>

## 5. Alternativas consideradas
### RFC-ALT-01: <alternativa>
- **Proposta:** ... (quem levantou, `[hh:mm] Nome`)
- **Por que foi descartada:** ... (`[hh:mm] Nome`)
- **Trade-off:** <o que ganharíamos e o que perderíamos>
- **ADR:** <link>

## 6. Questões em aberto
| ID | Questão | Origem | Quem decide | ADR afetado |
|---|---|---|---|---|
| RFC-QA-01 | ... | `[hh:mm] Nome` ou lacuna do diagnóstico | ... | <link> |

## 7. Impacto e riscos
### Impacto
<No sistema existente (módulos e arquivos tocados, em nível de componente), na operação, nos consumidores da feature e no prazo.>
### Riscos
| ID | Risco | Probabilidade | Impacto | Mitigação proposta | Origem |
|---|---|---|---|---|---|
| RFC-RISK-01 | ... | Alta/Média/Baixa | Alto/Médio/Baixo | ... | ... |

## 8. Decisões relacionadas
| ADR | Decisão em uma frase |
|---|---|
| [ADR-NNN](./adrs/ADR-NNN-...md) | ... |
```

Regras da fase 2:

- **Estrutura:** os 8 títulos de seção (`## 1.` a `## 8.`) aparecem exatamente nessa ordem. Não acrescente seções como "Próximos passos" ou "Referências". Dentro das seções, subtítulos só onde o template mostra.
- **Metadados:** use os metadados aprovados na fase 1. Os revisores são todos os participantes da reunião, com o papel de cada um. Não invente autor nem data: o que não constar fica como "a definir" ou "não consta na reunião".
- **Concisão:** de 2 a 4 páginas. Sem esquemas de dados, campos de payload completos, rotas detalhadas, códigos de erro nem trechos de código. Isso é do FDD. Os valores que definem a arquitetura (intervalos, limites, quantidades fechadas na reunião) podem aparecer em uma linha, com link para o ADR.
- **Não duplique os ADRs:** cada decisão aparece em uma frase com link. O detalhamento fica no ADR.
- **Alternativas:** de 3 a 5, todas **discutidas e descartadas na reunião**, cada uma com o trade-off explícito que levou ao descarte. Nada de alternativa "plausível" que não foi discutida.
- **Questões em aberto:** de 4 a 8, com pelo menos 2 **levantadas na reunião e adiadas ou não decididas** (com timestamp). As lacunas do diagnóstico podem entrar marcadas como "lacuna do diagnóstico". Não proponha a resposta como se estivesse decidida; no máximo, indique uma opção a avaliar.
- **Descartado × adiado:** item descartado só aparece em Alternativas. Item adiado aparece em Questões em aberto ou como limite declarado na Proposta técnica, nunca como parte da proposta.
- **Riscos:** pelo menos 3, cobrindo técnica, segurança e prazo. Probabilidade e impacto qualitativos, com mitigação. Inclua as tensões entre decisões e o conflito de prazo levantados na fase 1.
- **Links:** use links relativos a partir de `docs/` (formato `[ADR-NNN](./adrs/ADR-NNN-titulo.md)`). Referencie **todos** os ADRs do pacote, no mínimo 2. Confirme que cada arquivo linkado existe.
- **Rastreabilidade:** toda afirmação de Contexto, Proposta, Alternativas, Questões e Riscos tem origem: `[hh:mm] Nome`, `arquivo:linha` ou link de ADR. Sem origem, remova. Não invente requisitos, números nem restrições.
- **IDs estáveis:** use `RFC-ALT-NN`, `RFC-QA-NN` e `RFC-RISK-NN`. O Tracker vai referenciar esses IDs.
- **Contradições:** quando a reunião divergir do código, siga o que o código faz e registre a divergência, como os ADRs fazem.

## Autochecagem final (mostre o resultado)

Ao terminar, me devolva:

1. O caminho do arquivo criado, a versão deste prompt usada (campo `versao`) e uma estimativa de páginas.

2. Uma checagem item a item:

   -`docs/RFC.md` existe e está em Markdown

   -Contém as 8 seções obrigatórias, nesta ordem e sem seções extras: metadados (autor, status, data, revisores), resumo executivo, contexto e problema, proposta técnica, alternativas consideradas, questões em aberto, impacto e riscos, decisões relacionadas

   -Os ADRs foram lidos de `docs/adrs/` (diga quantos) ou gerados pelo prompt de ADRs porque não existiam (diga qual dos dois casos ocorreu)

   -"Alternativas consideradas" lista pelo menos 2 alternativas descartadas na reunião, cada uma com o trade-off do descarte (diga quais e os timestamps)

   -"Questões em aberto" lista pelo menos 2 pontos adiados ou não decididos na reunião (diga quais e os timestamps)

   -Referencia com link pelo menos 2 ADRs do pacote (diga quantos e confirme que os links resolvem)

   -Nenhum detalhe de implementação do nível do FDD (esquemas, rotas completas, códigos de erro, código)

   -Nenhum item descartado ou adiado aparece como parte da proposta

3. Toda afirmação que você não conseguiu rastrear e por isso removeu.
