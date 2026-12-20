# Changelog: prompt do FDD

Histórico de versões do prompt [`fdd.md`](./fdd.md), que gera o `docs/FDD.md`.

O prompt segue versionamento semântico:

- **MAJOR:** muda a estrutura do entregável (fases, template, seções obrigatórias).
- **MINOR:** acrescenta ou altera regras e checagens sem mudar a estrutura.
- **PATCH:** ajustes de redação, exemplos e correções pontuais.

Ao alterar o prompt, suba o campo `versao` no cabeçalho de `fdd.md` e registre a mudança aqui, a mais recente no topo.

## [1.3.0] - 2026-12-20

### Adicionado

- **Origens dos riscos:** cinco riscos tinham só o ID do RFC como origem e um citava "lacuna do diagnóstico"; mitigações que eram propostas não tinham a marca. A seção 1 repetia a lista de integração da seção 10 e passou a só nomear os pontos.

## [1.2.0] - 2026-12-20

### Adicionado

- **Formato das citações:** um colchete `[hh:mm] Nome` por falante, sem intervalos, sem dois nomes num colchete e sem timestamp sem nome. A revisão crítica do pacote achou 91 citações imprecisas no PRD, no RFC, no FDD e nos ADRs herdadas dos agrupamentos do resumo da reunião, a mesma origem do timestamp inexistente que o Tracker detectou. Sem o formato exato, uma citação não pode ser conferida contra a transcrição.

## [1.1.0] - 2026-12-13

### Adicionado

- **Regras de densidade e concisão**, no início da fase 2. Motivo: o FDD gerado na 1.0.0 tinha cerca de 6.700 palavras.
  - Teto global de 2.200 a 3.200 palavras, contado com `wc -w` sobre o arquivo inteiro.
  - Itens de lista com no máximo 20 palavras e parágrafos com no máximo 3 linhas.
  - "Linke, não reexplique": o que já está no RFC ou nos ADRs aparece em 1 linha, com link.
  - "Uma regra, um lugar": cada valor aparece por extenso em uma só seção; as outras citam o ID.
- **Tabela de limites por seção:**
  - Contexto: até 120 palavras, mais a lista de pontos de integração;
  - Fluxos: Mermaid mais passos de 1 linha;
  - Resiliência: tabela de parâmetros mais até 4 bullets;
  - seções 9 a 12: só tabelas ou listas, com 5 a 8 bullets.
- **Autochecagem:** passa a informar a contagem de palavras, verificar os limites por seção e listar o que foi cortado para caber no teto.

### Alterado

- **Contratos públicos:** JSON só no request e na resposta 2xx. Os erros viram a tabela `Status | Código de erro | Quando ocorre`, e há um único exemplo global do formato de erro.
- **Modelo de dados:** uma tabela compacta por tabela do banco (`Coluna | Tipo | Restrições | Origem`), sem DDL nem schema Prisma por extenso.
- **Seções 3, 9, 10 e 11:** passam a ter modelo em tabela.
- **Regra "Profundidade sem enchimento"** (que permitia FDD longo): substituída pelas regras de densidade.

### Corrigido

- **Template quebrado:** o bloco JSON interno fechava o bloco `markdown` externo. O template agora usa uma cerca de 4 crases.
- **Resto da formatação:** removidos o `&lt;`/`&gt;` escapado, a tabela de Responses que estava em uma linha só e o fechamento ``` sobrando no fim do arquivo.

## [1.0.0] - 2026-12-13

### Adicionado

- **Fontes:** o resumo da reunião (com fallback para a transcrição), os ADRs, o RFC e os insumos do RFC, o diagnóstico, o código e o enunciado em `README.md`.
- **Pré-requisitos:** sem ADRs, o prompt roda antes `adrs.md`; sem RFC, roda antes `rfc.md`, com as paradas de cada um.
- **Duas fases** com parada para revisão:
  - fase 1, em `docs/prompts/fdd/fase-1-insumos.md`, com sete listas: pontos de integração com `arquivo:linha`, endpoints, catálogo de erros, fluxos, modelo de dados, defaults para os pontos não decididos e observabilidade existente;
  - fase 2, com a escrita do `docs/FDD.md`.
- **Estrutura fixa:** metadados e 12 seções, nesta ordem:
  1. Contexto e motivação técnica
  2. Objetivos técnicos
  3. Escopo e exclusões
  4. Fluxos detalhados
  5. Contratos públicos (com o modelo de dados)
  6. Matriz de erros
  7. Estratégias de resiliência
  8. Observabilidade
  9. Dependências e compatibilidade
  10. Integração com o sistema existente
  11. Critérios de aceite técnicos
  12. Riscos e mitigação
- **Separação entre decidido e proposto:** os defaults que o FDD precisa para ser acionável aparecem marcados "(proposto)" e ligados a uma `RFC-QA-NN` ou a uma lacuna.
- **Critérios do desafio embutidos:**
  - pelo menos 4 endpoints com request, response e status codes, mais o contrato de saída;
  - erros só com o prefixo exigido, cada um ligado a uma classe de erro existente;
  - métricas, logs e tracing;
  - pelo menos 6 caminhos reais na integração (o enunciado exige 4).
- **IDs estáveis para o Tracker:** `FDD-OBJ`, `FDD-FLUXO`, `FDD-CONTRATO`, `FDD-ERR`, `FDD-INT`, `FDD-CA` e `FDD-RISK`.
- **Prompt independente da reunião:** nenhum conteúdo da reunião está escrito no prompt; tudo vem das fontes.
- **Autochecagem final** contra os critérios de aceite do FDD, informando a versão do prompt usada.
