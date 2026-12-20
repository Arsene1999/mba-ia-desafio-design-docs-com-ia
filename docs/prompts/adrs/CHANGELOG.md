# Changelog: prompt de ADRs

Histórico de versões do prompt [`adrs.md`](./adrs.md), que gera os ADRs deste diretório.

O prompt segue versionamento semântico:

- **MAJOR:** muda a estrutura do entregável (fases, template, seções obrigatórias).
- **MINOR:** acrescenta ou altera regras e checagens sem mudar a estrutura.
- **PATCH:** ajustes de redação, exemplos e correções pontuais.

Ao alterar o prompt, suba o campo `versao` no cabeçalho de `adrs.md` e registre a mudança aqui, a mais recente no topo.

## [1.5.0] - 2026-12-20

### Adicionado

- **Encaminhamento no FDD:** com o FDD pronto, as questões em aberto dos ADRs pareciam todas sem resposta, embora o FDD propusesse defaults para a maioria. Cada ADR passa a fechar a seção com uma linha que aponta as propostas do FDD e o que segue aberto.

## [1.4.0] - 2026-12-20

### Adicionado

- **Formato das citações:** um colchete `[hh:mm] Nome` por falante, sem intervalos, sem dois nomes num colchete e sem timestamp sem nome. A revisão crítica do pacote achou 91 citações imprecisas no PRD, no RFC, no FDD e nos ADRs herdadas dos agrupamentos do resumo da reunião, a mesma origem do timestamp inexistente que o Tracker detectou. Sem o formato exato, uma citação não pode ser conferida contra a transcrição.

## [1.3.0] - 2026-12-13

### Alterado

- O prompt fica independente do conteúdo da reunião. Saíram:
  - o nome da feature e os caminhos de código fixos;
  - a lista das 6 decisões obrigatórias escrita no prompt;
  - os exemplos de decisões secundárias, de classes do código, da contradição e da tensão entre decisões;
  - o exemplo de nome de arquivo.
- **Decisões obrigatórias:** passam a ser lidas do enunciado em `README.md`. Se o enunciado não listar nenhuma, valem as de maior peso arquitetural.
- **Quantidade de ADRs** e **critérios da autochecagem:** também passam a vir do enunciado.
- **Decisões secundárias:** viram ADR só com alternativa real descartada ou tensão com outra decisão.
- **Fase 1:** ganha a lista de contradições entre a reunião e o código.
- **Regra de código:** passa a valer para todo ADR que toca o código existente, sem citar classes de exemplo.
- **Regra nova:** tudo o que é específico da feature vem das fontes, sem completar lacunas com conhecimento geral.

## [1.2.0] - 2026-12-13

### Alterado

- A fase 1 passa a gravar o resultado em `docs/prompts/adrs/fase-1-decisoes.md`, com cabeçalho de versão, data e fonte, e termina com a lista dos ADRs a criar. A parada para revisão continua.
- A fase 2 cria um arquivo por ADR em `docs/adrs/`, exatamente os listados na fase 1 (com os ajustes da revisão), sem juntar ADRs nem deixá-los só na resposta.
- A restrição de escrita passa a incluir o arquivo da fase 1.

## [1.1.0] - 2026-12-13

### Alterado

- A fonte da reunião passa a ser o resumo `docs/prompts/first_interactions/transcricao-resumo.md`. O `TRANSCRICAO.md` só é lido se o resumo não existir, e a IA avisa quando isso acontecer.
- Referências a "transcrição" no corpo do prompt trocadas por "reunião", valendo para qualquer das duas fontes. As citações continuam no formato `[hh:mm] Nome`.

## [1.0.1] - 2026-12-13

### Corrigido

- Caminho do diagnóstico exploratório atualizado para `docs/prompts/first_interactions/diagnostico-exploratorio.md`, depois que a pasta foi movida.

## [1.0.0] - 2026-12-13

### Adicionado

- Duas fases com parada para revisão: identificação das decisões (sem escrever arquivos) e escrita dos ADRs.
- Template MADR com Status, Contexto, Decisão, Alternativas Consideradas, Consequências (positivas, negativas e trade-off), Questões em aberto e Referências.
- Regras de rastreabilidade: toda afirmação aponta para `[hh:mm] Nome` da transcrição ou `arquivo:linha` do código.
- Separação entre decisões fechadas, itens descartados ou adiados e lacunas do diagnóstico.
- Autochecagem final contra os critérios de aceite, informando a versão do prompt usada.
