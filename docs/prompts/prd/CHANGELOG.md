# Changelog: prompt do PRD

Histórico de versões do prompt [`prd.md`](./prd.md), que gera o `docs/PRD.md`.

O prompt segue versionamento semântico:

- **MAJOR:** muda a estrutura do entregável (fases, template, seções obrigatórias).
- **MINOR:** acrescenta ou altera regras e checagens sem mudar a estrutura.
- **PATCH:** ajustes de redação, exemplos e correções pontuais.

Ao alterar o prompt, suba o campo `versao` no cabeçalho de `prd.md` e registre a mudança aqui, a mais recente no topo.

## [1.2.0] - 2026-12-20

### Alterado

- **Estratégia de testes com IDs:** as linhas ganham `PRD-VAL-NN`, para o Tracker rastreá-las. Sem ID, a seção ficava fora da cobertura do Tracker.

## [1.1.0] - 2026-12-20

Revisão crítica do `docs/PRD.md` gerado na 1.0.0, que tinha passado na autochecagem mas tinha problemas de profundidade.

### Alterado

- **Contagem de palavras:** passa a excluir os delimitadores de tabela. O `wc -w` puro contava cerca de 600 pipes como palavras, e o corte para caber no teto removeu conteúdo real, como uma mitigação.
- **Riscos:** cada linha traz mitigação acionável e origem primária (reunião ou código). A regra "reaproveitar por ID, sem reescrever" gerava linhas vazias, como "Ver RFC-RISK-02" na mitigação e um ID de documento como origem.
- **Estratégia de testes:** de bullets para tabela com o que cada validação prova, quando e quem; todo objetivo é validado por pelo menos uma linha.

### Adicionado

- **Citações:** um colchete por falante, sem intervalos nem timestamp sem nome. O PRD herdava os agrupamentos do resumo (`[hh:mm–hh:mm] A, B`), a mesma origem do timestamp inexistente achado pelo Tracker.
- **Comportamento, não mecanismo:** objetivos e requisitos não funcionais descrevem o que se observa, não o worker, o intervalo de leitura ou o processo.
- **Autochecagem:** três itens novos para essas regras.

## [1.0.0] - 2026-12-20

### Adicionado

- **Fontes:** o resumo da reunião (com fallback para a transcrição), os ADRs, o RFC, o FDD, os insumos de fase 1 dos três, o diagnóstico e o enunciado em `README.md`. O código só é lido para confirmar referências.
- **Pré-requisitos:** sem ADRs, RFC ou FDD, o prompt roda antes o prompt correspondente, com as paradas de cada um.
- **Duas fases** com parada para revisão:
  - fase 1, em `docs/prompts/prd/fase-1-insumos.md`, com nove listas: metadados, problema, públicos e cenários, objetivos e métricas, requisitos funcionais, requisitos não funcionais, escopo (descartado × adiado), dependências e riscos, e contradições;
  - fase 2, com a escrita do `docs/PRD.md`.
- **Estrutura fixa:** metadados e as 12 seções do enunciado, nesta ordem:
  1. Resumo e contexto da feature
  2. Problema e motivação
  3. Público-alvo e cenários de uso
  4. Objetivos e métricas de sucesso
  5. Escopo (Incluso e Fora de escopo)
  6. Requisitos funcionais
  7. Requisitos não funcionais
  8. Decisões e trade-offs principais
  9. Dependências
  10. Riscos e mitigação
  11. Critérios de aceitação
  12. Estratégia de testes e validação
- **Densidade:** teto de 1.500 a 2.500 palavras, contado com `wc -w`, limites por seção e linguagem de produto, sem tabelas, rotas, códigos de erro nem classes.
- **Critérios do desafio embutidos, com folga:**
  - de 10 a 16 requisitos funcionais, todos com timestamp da reunião (o enunciado exige 8);
  - pelo menos 1 meta quantitativa citada na reunião;
  - pelo menos 3 itens fora de escopo, 2 deles descartados ou adiados na reunião;
  - pelo menos 3 riscos com probabilidade, impacto e mitigação (o enunciado exige 2).
- **Separação entre decidido e proposto:** metas sem número na reunião ficam "(proposto)"; os defaults "(proposto)" do FDD não viram requisito funcional.
- **Reuso por ID:** riscos do RFC e do FDD e critérios técnicos do FDD são citados por ID, sem reescrita.
- **IDs estáveis para o Tracker:** `PRD-OBJ`, `PRD-OOS`, `PRD-FR`, `PRD-NFR`, `PRD-DEC`, `PRD-DEP`, `PRD-RISK` e `PRD-CA`.
- **Prompt independente da reunião:** nenhum conteúdo da reunião está escrito no prompt; tudo vem das fontes.
- **Autochecagem final** contra os critérios de aceite do PRD, informando a versão do prompt e a contagem de palavras.
