---
prompt: prd
versao: 1.2.0
data: 2026-12-20
---
**Fonte da reunião:** leia na íntegra o resumo @docs/prompts/first_interactions/transcricao-resumo.md. Só leia o `TRANSCRICAO.md` se o resumo não existir; nesse caso, avise no início da resposta que usou a transcrição. Nos dois casos, as citações usam o `[hh:mm] Nome` original da fala.

**Pré-requisitos:** o PRD é o último dos grandes documentos e consolida o que já foi decidido e desenhado. Verifique, nesta ordem:

1. **ADRs:** procure os ADRs em `docs/adrs/`, nos arquivos `ADR-NNN-*.md`.
   - Se existirem, leia **todos** na íntegra.
   - Se não existir nenhum, não escreva o PRD. Execute antes o prompt @docs/prompts/adrs/adrs.md, respeitando as fases e paradas dele, e avise no início da resposta.
2. **RFC:** leia `docs/RFC.md`.
   - Se ele ainda for um placeholder ou não existir, não escreva o PRD. Execute antes o prompt @docs/prompts/rfc/rfc.md, respeitando as fases e paradas dele, e avise no início da resposta.
3. **FDD:** leia `docs/FDD.md`.
   - Se ele ainda for um placeholder ou não existir, não escreva o PRD. Execute antes o prompt @docs/prompts/fdd/fdd.md, respeitando as fases e paradas dele, e avise no início da resposta.

Só siga para a fase 1 deste prompt quando ADRs, RFC e FDD estiverem escritos.

Leia também:

- os insumos das fases anteriores, se existirem: `docs/prompts/adrs/fase-1-decisoes.md`, `docs/prompts/rfc/fase-1-insumos.md` e `docs/prompts/fdd/fase-1-insumos.md`;
- o diagnóstico @docs/prompts/first_interactions/diagnostico-exploratorio.md;
- o enunciado do desafio em @README.md, na parte dos requisitos e critérios de aceite do PRD;
- o código, só para confirmar as poucas referências que o PRD fizer a ele (abra o arquivo antes de citá-lo).

Você vai produzir `docs/PRD.md`, o documento de produto da feature discutida na reunião.

O PRD trabalha em nível de **produto e negócio**. Ele responde "por que e o quê": o problema, quem é afetado, o que a feature entrega, como o sucesso será medido e o que fica de fora. O "como" já está no RFC (arquitetura), nos ADRs (decisões) e no FDD (implementação): o PRD cita o resultado em linguagem de produto e linka, sem reexplicar.

**Tudo o que é específico da feature vem das fontes acima:** nome da feature, públicos, clientes, requisitos, números, metas, prazos e riscos. Este prompt não traz nenhum desses conteúdos. Não complete lacunas com conhecimento geral sobre o tema, nem com o que "costuma" existir num produto parecido.

**Restrição absoluta:** não crie nem altere código da aplicação, esquema do banco, testes nem arquivos de configuração. Escreva apenas em `docs/PRD.md` e em `docs/prompts/prd/fase-1-insumos.md`. Só escreva em `docs/adrs/`, `docs/RFC.md`, `docs/FDD.md` ou em `docs/prompts/` das outras pastas nos casos de pré-requisito acima. ADRs, RFC e FDD que já existem nunca são alterados por este prompt; se encontrar divergência entre eles, relate na autochecagem.

Trabalhe em **duas fases** e **pare entre elas** para eu revisar.

---

## Fase 1: levantar os insumos (escreva só o arquivo da fase 1, não o PRD)

Grave em `docs/prompts/prd/fase-1-insumos.md`, sobrescrevendo a versão anterior se existir. O arquivo começa com um cabeçalho que traz a versão deste prompt (campo `versao`), a data, a fonte usada (resumo ou transcrição) e se ADRs, RFC e FDD foram lidos ou gerados. Depois vêm nove listas:

1. **Metadados candidatos:** nome da feature, dono de produto e demais participantes com papel (com `[hh:mm] Nome`), data da reunião e prazo pedido. Use os mesmos do RFC quando coincidirem. O que não constar fica "não consta na reunião".
2. **Problema e motivação:** quem pediu a feature, como o problema é resolvido hoje, o custo disso e o que acontece se nada for feito, cada item com `[hh:mm] Nome`.
3. **Públicos e cenários:** cada público afetado (externo e interno) citado na reunião, o que ele precisa e os cenários de uso em que aparece, com origem. Não crie personas que a reunião não menciona.
4. **Objetivos e métricas candidatas:** todo número ou condição verificável que a reunião ligou a um resultado de produto (tempo, volume, prazo, taxa, quantidade), dito exatamente como foi falado, com `[hh:mm] Nome`. Para cada um, proponha a métrica (o que medir e como) e a meta. Se a reunião não deu número para um objetivo, marque a meta como **"(proposto)"**, com a referência (ADR, `FDD-OBJ-NN` ou lacuna) que a sustenta, e diga quem precisa validar. Recomende pelo menos 1 objetivo com meta quantitativa **citada na reunião**.
5. **Requisitos funcionais candidatos:** cada capacidade que a reunião pediu, em linguagem de produto ("o cliente consegue…", "o sistema notifica…"), com `[hh:mm] Nome`, o ADR e o ID do FDD que a detalham. Recomende **de 10 a 16**. Separe numa sublista os comportamentos que existem no FDD só como **"(proposto)"**: eles **não** viram requisito funcional do PRD.
6. **Requisitos não funcionais candidatos:** desempenho, confiabilidade, segurança, operação, compatibilidade e prazo, cada um com origem e, quando houver, o valor dito na reunião.
7. **Escopo:**
   - **dentro:** o que a feature entrega nesta fase;
   - **fora:** cada item marcado como **descartado** (não será feito) ou **adiado** (fica para depois), com quem decidiu, o motivo e `[hh:mm] Nome`. Recomende pelo menos 3. Lacunas do diagnóstico não são "fora de escopo": são riscos ou questões em aberto.
8. **Dependências e riscos:**
   - dependências internas (times, revisões, documentação para clientes, mudanças no sistema existente) e externas (o que o consumidor da feature precisa fazer), com origem;
   - riscos de produto e negócio (adoção, prazo, perda de cliente, segurança percebida), com origem, mais os riscos do RFC (`RFC-RISK-NN`) e do FDD (`FDD-RISK-NN`) que afetam o produto, citados por ID.
9. **Contradições e divergências:** pontos em que a reunião diverge do código, ou em que RFC, ADRs e FDD divergem entre si, que o PRD precisa respeitar ou registrar.

Na resposta, mostre o mesmo conteúdo do arquivo e o caminho dele. Depois pare e espere a minha aprovação.

---

## Fase 2: escrever o PRD (só depois da minha aprovação da fase 1)

### Regras de densidade e concisão (obrigatórias, valem para todo o documento)

- **Teto global:** o `docs/PRD.md` final tem entre **1.500 e 2.500 palavras**, contadas sem os delimitadores de tabela: `sed 's/|/ /g' docs/PRD.md | grep -vE '^[ :-]*$' | wc -w`. O `wc -w` puro conta cada `|` como palavra e infla a contagem em centenas. Se passar do teto, corte prosa antes de cortar tabelas, IDs, origens ou mitigações.
- **Prefira tabelas e listas:** itens de lista com no máximo **25 palavras**; parágrafos narrativos com no máximo **4 linhas**.
- **Comportamento, não mecanismo:** objetivos e requisitos não funcionais descrevem o que o público ou a operação observa (tempo, ordem, perda, disponibilidade), nunca o mecanismo que o produz (processo, intervalo de leitura, quantidade de workers, tabela). O mecanismo fica no ADR.
- **Linguagem de produto:** sem nomes de tabela, colunas, rotas, códigos de erro, nomes de classe ou trechos de código. Termos técnicos só quando forem o próprio requisito (por exemplo, um tipo de garantia ou de autenticação decidido na reunião), em uma linha, com link para o ADR.
- **Linke, não reexplique:** decisão, arquitetura ou contrato que já está no RFC, nos ADRs ou no FDD aparece em 1 linha, com link. O racional fica no ADR.
- **Uma regra, um lugar:** cada valor aparece por extenso em uma seção só; as outras citam o ID (`PRD-FR-NN`, `PRD-NFR-NN` etc.).

### Estrutura

Crie `docs/PRD.md`, substituindo o conteúdo provisório. Siga **exatamente** esta estrutura, em português: um bloco de metadados sem número e 12 seções, nesta ordem e com estes títulos, sem seções a mais nem a menos.

1. **Resumo e contexto da feature**
2. **Problema e motivação**
3. **Público-alvo e cenários de uso**
4. **Objetivos e métricas de sucesso**
5. **Escopo** (com as subseções "Incluso" e "Fora de escopo")
6. **Requisitos funcionais**
7. **Requisitos não funcionais**
8. **Decisões e trade-offs principais**
9. **Dependências**
10. **Riscos e mitigação**
11. **Critérios de aceitação**
12. **Estratégia de testes e validação**

### Template (os limites entre `< >` são obrigatórios)

````markdown
# PRD: <nome da feature>

| Campo | Valor |
|---|---|
| **Dono de produto** | <quem representa produto na reunião, com `[hh:mm] Nome`; se ninguém, "a definir"> |
| **Status** | Em revisão |
| **Data** | <data da geração> |
| **Stakeholders** | <participantes da reunião, com o papel de cada um> |
| **Documentos relacionados** | [RFC](./RFC.md), [FDD](./FDD.md), <links para os ADRs> |

> <1 linha: itens marcados "(proposto)" não foram decididos na reunião e precisam de validação.>

## 1. Resumo e contexto da feature
<Máx. 2 parágrafos curtos, até 120 palavras: o que é a feature, para quem e por que agora, com origem.>

## 2. Problema e motivação
- **Situação atual:** <1 linha, com origem>
- **Dor:** <1 linha, com origem>
- **Impacto de não fazer:** <1 linha, com origem>

## 3. Público-alvo e cenários de uso
| Público | Necessidade | Cenário de uso | Origem |
|---|---|---|---|

## 4. Objetivos e métricas de sucesso
| ID | Objetivo | Métrica | Meta | Origem |
|---|---|---|---|---|
| PRD-OBJ-01 | ... | <o que medir e como> | <número ou condição; "(proposto)" se não veio da reunião> | `[hh:mm] Nome` |

## 5. Escopo
### Incluso
- <capacidade, 1 linha, com o ID do requisito>
### Fora de escopo
| ID | Item | Situação | Motivo | Origem |
|---|---|---|---|---|
| PRD-OOS-01 | ... | Descartado / Adiado | <1 linha> | `[hh:mm] Nome` |

## 6. Requisitos funcionais
| ID | Requisito | Prioridade | Origem | Detalhe técnico |
|---|---|---|---|---|
| PRD-FR-01 | <"O sistema deve…" / "O cliente consegue…"> | <Must / Should, conforme a ênfase da reunião> | `[hh:mm] Nome` | [ADR-NNN](./adrs/...) ou `FDD-...-NN` |

## 7. Requisitos não funcionais
| ID | Categoria | Requisito | Meta | Origem |
|---|---|---|---|---|
| PRD-NFR-01 | <desempenho, confiabilidade, segurança, operação, prazo> | ... | ... | `[hh:mm] Nome` ou [ADR-NNN](./adrs/...) |

## 8. Decisões e trade-offs principais
| ID | Decisão | Ganho para o produto | Custo aceito | ADR |
|---|---|---|---|---|
| PRD-DEC-01 | <1 linha> | <1 linha> | <1 linha> | [ADR-NNN](./adrs/...) |

## 9. Dependências
| ID | Dependência | Tipo (interna / externa) | Impacto se faltar | Origem |
|---|---|---|---|---|

## 10. Riscos e mitigação
| ID | Risco | Probabilidade | Impacto | Mitigação | Origem |
|---|---|---|---|---|---|
| PRD-RISK-01 | ... | Alta/Média/Baixa | Alto/Médio/Baixo | <ação concreta em 1 linha; o ID do RFC ou do FDD vai entre parênteses> | `[hh:mm] Nome` ou caminho de código |

## 11. Critérios de aceitação
| ID | Critério (Dado / Quando / Então) | Cobre | Verificação técnica |
|---|---|---|---|
| PRD-CA-01 | <comportamento observável pelo público> | PRD-FR-NN | `FDD-CA-NN` |

## 12. Estratégia de testes e validação
| ID | Validação | O que prova | Quando | Responsável | Origem |
|---|---|---|---|---|---|
| PRD-VAL-01 | <testes automatizados (`FDD-CA-NN`), revisões exigidas na reunião, validação com o público, acompanhamento das métricas> | <IDs `PRD-FR`, `PRD-CA` ou `PRD-OBJ`> | <momento> | <papel ou pessoa da reunião> | `[hh:mm] Nome` ou "(proposto)" |
````

### Limites por seção

| Seção | Limite |
|---|---|
| 1. Resumo | Até 120 palavras. |
| 2. Problema | De 3 a 5 bullets. |
| 3, 4, 6 a 12 | Só tabelas, 1 linha por item. |
| 5. Escopo | "Incluso" em lista de 1 linha por item; "Fora de escopo" em tabela. |
| 12. Testes | De 5 a 8 linhas; todo objetivo da seção 4 é validado por pelo menos uma. |

### Regras de conteúdo

- **Estrutura:** o bloco de metadados e os 12 títulos (`## 1.` a `## 12.`) aparecem exatamente nessa ordem, sem seções extras. Subtítulos só onde o template mostra.
- **Metadados:** use os aprovados na fase 1. Não invente dono, data nem stakeholders.
- **Objetivos:** pelo menos 1 objetivo com métrica e meta **quantitativa citada na reunião**. Metas que você completou ficam marcadas "(proposto)", com a referência que as sustenta. Nunca apresente uma meta proposta como dita na reunião.
- **Requisitos funcionais:** de 10 a 16, **todos discutidos na reunião**, cada um com `[hh:mm] Nome`. O mínimo do enunciado é 8. Comportamentos que só existem no FDD como "(proposto)" não entram aqui; se forem relevantes para o produto, entram como dependência ou risco, citando o ID do FDD.
- **Requisitos não funcionais:** cada valor numérico é exatamente o dito na reunião ou o registrado num ADR. Sem números de mercado.
- **Fora de escopo:** pelo menos 3 itens, com pelo menos 2 **explicitamente descartados ou adiados na reunião**, cada um com timestamp e a situação (descartado ou adiado). Item fora de escopo nunca aparece como requisito, objetivo ou critério de aceitação.
- **Decisões e trade-offs:** só as decisões que mudam o que o público recebe ou precisa fazer. Uma linha por decisão, com link para o ADR, sem reescrever o racional.
- **Riscos:** pelo menos 3, cada um com probabilidade, impacto e mitigação. O mínimo do enunciado é 2. Inclua os riscos de produto e de prazo da fase 1 e os do RFC e do FDD que afetam o produto. Cada linha traz o risco em termos de produto, uma **mitigação acionável própria** e a origem primária (reunião ou código); o ID do RFC ou do FDD entra só como referência cruzada. "Ver RFC-RISK-NN" não é mitigação, e um ID de documento não é origem.
- **Critérios de aceitação:** observáveis pelo público (o que ele vê ou recebe), cada um ligado a um `PRD-FR-NN` e, quando houver, ao `FDD-CA-NN` que o verifica tecnicamente. Todo requisito funcional "Must" tem pelo menos um critério.
- **Testes e validação:** reaproveite os critérios técnicos do FDD por ID e as revisões e validações citadas na reunião. Não invente programa piloto, beta ou pesquisa com usuário que a reunião não mencionou; se propuser, marque "(proposto)".
- **Consistência:** nada no PRD contradiz RFC, ADRs ou FDD. Quando a reunião divergir do código, siga o código, como os outros documentos fazem, e registre a divergência em 1 linha.
- **Links:** relativos a partir de `docs/` (`./RFC.md`, `./FDD.md`, `./adrs/ADR-NNN-titulo.md`). Confirme que cada arquivo linkado existe.
- **Citações:** cada fala é citada no formato `[hh:mm] Nome`, um colchete por falante: sem intervalos (`[hh:mm–hh:mm]`), sem dois nomes num colchete (`[hh:mm] A, B`) e sem timestamp sem nome. Agrupamentos do resumo da reunião são desfeitos na fala exata de cada pessoa.
- **Rastreabilidade:** toda linha de tabela tem origem: `[hh:mm] Nome`, `arquivo:linha`, link de ADR, ID do RFC ou do FDD, ou a marca "(proposto)". Sem origem, remova.
- **IDs estáveis:** use `PRD-OBJ-NN`, `PRD-OOS-NN`, `PRD-FR-NN`, `PRD-NFR-NN`, `PRD-DEC-NN`, `PRD-DEP-NN`, `PRD-RISK-NN`, `PRD-CA-NN` e `PRD-VAL-NN`. O Tracker vai referenciar esses IDs.

## Autochecagem final (mostre o resultado)

Ao terminar, me devolva:

1. O caminho do arquivo criado, a versão deste prompt usada (campo `versao`), se ADRs, RFC e FDD foram lidos ou gerados, e a **contagem de palavras** (comando da regra de teto).

2. Uma checagem item a item, contra os critérios de aceite do PRD no enunciado e as regras deste prompt:

   - [ ] `docs/PRD.md` existe e está em Markdown

   - [ ] Contém as 12 seções obrigatórias, na ordem do template e sem seções extras (liste-as)

   - [ ] Identifica pelo menos 8 requisitos funcionais discutidos na reunião (diga quantos e confirme que todos têm timestamp)

   - [ ] Inclui pelo menos 1 objetivo com métrica e meta quantitativa (diga qual, o número e o timestamp)

   - [ ] "Fora de escopo" lista pelo menos 2 itens descartados ou adiados na reunião (diga quais, a situação e os timestamps)

   - [ ] "Riscos" inclui pelo menos 2 riscos com probabilidade, impacto e mitigação (diga quantos)

   - [ ] Nenhum item fora de escopo e nenhum default "(proposto)" do FDD aparece como requisito funcional

   - [ ] Nenhum detalhe de implementação (tabelas, rotas, códigos de erro, classes, código)

   - [ ] Contagem entre 1.500 e 2.500 palavras, sem os delimitadores de tabela (diga o número)

   - [ ] Toda citação é `[hh:mm] Nome` de um único falante, sem intervalos (diga quantas verificou)

   - [ ] Toda mitigação é uma ação, e toda origem de risco é reunião ou código

   - [ ] Objetivos e requisitos não funcionais descrevem comportamento, não mecanismo

3. Toda afirmação que você não conseguiu rastrear e por isso removeu, o que foi cortado para caber no teto e as divergências encontradas entre RFC, ADRs e FDD.
