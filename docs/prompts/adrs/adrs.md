---
prompt: adrs
versao: 1.5.0
data: 2026-12-13
---
**Fonte da reunião:** leia na íntegra o resumo @docs/prompts/first_interactions/transcricao-resumo.md. Só leia o `TRANSCRICAO.md` se o resumo não existir; nesse caso, avise no início da resposta que usou a transcrição. Nos dois casos, as citações usam o `[hh:mm] Nome` original da fala.

**Formato das citações:** cada fala é citada como `[hh:mm] Nome`, um colchete por falante: sem intervalos (`[hh:mm–hh:mm]`), sem dois nomes num colchete (`[hh:mm] A, B`) e sem timestamp sem nome. O resumo agrupa falas próximas: desfaça o agrupamento e cite a fala exata de cada pessoa, conferindo no `TRANSCRICAO.md` sempre que o resumo agrupar.

**Encaminhamento:** se o `docs/FDD.md` já existir, feche a seção "Questões em aberto" de cada ADR com uma linha "Encaminhamento no FDD": quais questões o FDD responde como "(proposto)", com o ID ou a seção, e quais seguem abertas. Não copie a resposta para o ADR.

Leia também:

- o diagnóstico @docs/prompts/first_interactions/diagnostico-exploratorio.md;
- o código que o diagnóstico referencia, para confirmar cada `arquivo:linha` antes de citar;
- o enunciado do desafio em @README.md, na parte dos requisitos e critérios de aceite dos ADRs.

Você vai produzir os ADRs da feature discutida na reunião. Eles são o primeiro documento do pacote: RFC, FDD, PRD e Tracker serão construídos em cima deles.

**Tudo o que é específico da feature vem das fontes acima:** nome da feature, participantes, decisões, valores, alternativas e lacunas. Este prompt não traz nenhum desses conteúdos. Não complete lacunas com conhecimento geral sobre o tema.

**Restrição absoluta:** não crie nem altere código da aplicação, esquema do banco, testes nem arquivos de configuração. Escreva apenas em `docs/adrs/` (os ADRs) e em `docs/prompts/adrs/fase-1-decisoes.md` (o resultado da fase 1).

Trabalhe em **duas fases** e **pare entre elas** para eu revisar.

---

## Fase 1: identificar as decisões (escreva só o arquivo da fase 1, nenhum ADR ainda)

Varra o resumo da reunião e grave o resultado em `docs/prompts/adrs/fase-1-decisoes.md`, sobrescrevendo a versão anterior se existir. O arquivo começa com um cabeçalho que traz a versão deste prompt (campo `versao`), a data e a fonte usada (resumo ou transcrição). Depois do cabeçalho vem uma tabela com cada decisão arquitetural **fechada** na reunião, com estas colunas:

| # | Decisão (1 frase) | Quem decidiu / momento (`[hh:mm] Nome`) | Alternativas mencionadas ou descartadas | Ganchos no código (arquivo:linha) | Vira ADR? |

Regras da fase 1:

- **Decisões obrigatórias:** se o enunciado listar decisões que os ADRs precisam cobrir, todas entram na tabela. Confirme cada uma com o trecho da reunião que a fecha. Se alguma não tiver trecho que a feche, sinalize em vez de inventar a origem. Se o enunciado não listar nenhuma, escolha as decisões de maior peso arquitetural, ou seja, as que mudam a forma da solução, e não um parâmetro dela.
- **Decisões secundárias:** liste as decisões fechadas que não são obrigatórias e são candidatas a ADR extra. Recomende só as que tenham alternativa real descartada na reunião, ou que criem tensão com outra decisão, até chegar ao limite de ADRs do enunciado. Justifique a escolha. As demais viram detalhe dentro de outro ADR ou ficam para o FDD; diga qual.
- Separe numa segunda lista o que foi **descartado** ou **adiado para o futuro**, com timestamp. Esses itens só podem aparecer nos ADRs como "Alternativas Consideradas" ou como limite de escopo, nunca como decisão.
- Separe numa terceira lista as **lacunas** do diagnóstico que afetam cada decisão. Elas não foram decididas, então não as resolva: vão para "Questões em aberto" do ADR correspondente.
- Registre as **contradições entre a reunião e o código**: o que foi dito, o que o código faz e onde (`arquivo:linha`).
- Termine o arquivo com a **lista dos ADRs a criar** na fase 2: número, título e nome do arquivo (`ADR-NNN-titulo-em-kebab-case.md`), na ordem de dependência.
- Na resposta, mostre o mesmo conteúdo do arquivo e o caminho dele. Depois pare e espere a minha aprovação.

---

## Fase 2: escrever os ADRs (só depois da minha aprovação da fase 1)

Crie **um arquivo por ADR** em `docs/adrs/`, exatamente os listados no fim de `docs/prompts/adrs/fase-1-decisoes.md` com os ajustes que eu pedir na revisão. Use a quantidade de arquivos que o enunciado pede e o nome `ADR-NNN-titulo-em-kebab-case.md`. Numere na ordem de dependência: a decisão da qual as outras dependem vem primeiro. Não junte vários ADRs num arquivo só e não deixe nenhum ADR apenas na resposta.

Use este template (variante MADR), em português:

```markdown
# ADR-NNN: <Título da decisão>

- **Status:** Aceito
- **Data:** <data da reunião, se constar na reunião; senão "não consta na reunião">
- **Decisores:** <participantes que fecharam a decisão>
- **Relacionados:** <links para outros ADRs do pacote>

## Contexto
<O problema e as forças em jogo. Cite a reunião (`[hh:mm] Nome`) e o código atual (`arquivo:linha`).>

## Decisão
<O que foi decidido, de forma afirmativa e verificável: valores concretos exatamente como ditos na reunião.>

## Alternativas Consideradas
### <Alternativa A>
- Descrição, por que foi descartada, quem levantou (`[hh:mm] Nome`).
<Pelo menos 1 alternativa real. Prefira as discutidas na reunião; se usar uma apenas plausível, marque como "(não discutida na reunião)".>

## Consequências
### Positivas
### Negativas
### Trade-off
<Uma frase explícita do tipo "aceitamos X em troca de Y".>

## Questões em aberto
<Lacunas não resolvidas na reunião que afetam esta decisão. Não invente a resposta.>

## Referências
<Trechos da reunião (`[hh:mm] Nome`) e arquivos/módulos/classes do código.>
```

Regras da fase 2:

- **Rastreabilidade:** toda afirmação de Contexto, Decisão e Alternativas precisa ter origem identificável, seja um timestamp da reunião ou um `arquivo:linha` do código. Se não tiver origem, remova ou mova para "Questões em aberto". Não invente requisitos, números ou restrições.
- **Código:** todo ADR cuja decisão toca o código existente cita os arquivos, módulos e classes reais envolvidos, com linha. Isso vale em especial para a decisão que altera o fluxo atual e para a que reaproveita padrões do projeto, se houver. Confirme cada linha no código antes de citar.
- **Contradições:** quando a reunião divergir do código, registre o que o código faz de fato e cite a fala divergente.
- **Tensões entre decisões:** quando uma decisão limitar ou conflitar com outra, registre a tensão nas Consequências e nas Questões em aberto dos ADRs afetados, com link entre eles.
- Cada ADR deve tratar de **uma** decisão. Não repita o detalhamento de outro ADR; linke-o.
- Seja conciso: de 1 a 2 páginas por ADR. Nada de texto genérico de livro sobre o padrão.

## Autochecagem final (mostre o resultado)

Ao terminar, me devolva:

1. A lista dos arquivos criados e a versão deste prompt usada na geração (campo `versao` do cabeçalho).
2. Uma checagem item a item, contra os critérios de aceite dos ADRs no enunciado:
   - [ ] Quantidade de arquivos dentro do limite do enunciado, no formato `ADR-NNN-titulo-em-kebab-case.md`

   - [ ] Todos têm Status, Contexto, Decisão, Alternativas Consideradas e Consequências

   - [ ] Cobrem o mínimo de decisões obrigatórias que o enunciado exige (diga quais foram cobertas e quais não)

   - [ ] Pelo menos 1 ADR referencia arquivos, módulos ou classes do código (diga quais)

   - [ ] Nenhum item descartado ou adiado aparece como decisão
3. Toda afirmação que você não conseguiu rastrear e por isso removeu.
