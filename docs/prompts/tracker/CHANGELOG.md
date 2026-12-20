# Changelog: prompt do Tracker

Histórico de versões do prompt [`tracker.md`](./tracker.md), que gera o `docs/TRACKER.md`.

O prompt segue versionamento semântico:

- **MAJOR:** muda a estrutura do entregável (fases, template, seções obrigatórias).
- **MINOR:** acrescenta ou altera regras e checagens sem mudar a estrutura.
- **PATCH:** ajustes de redação, exemplos e correções pontuais.

Ao alterar o prompt, suba o campo `versao` no cabeçalho de `tracker.md` e registre a mudança aqui, a mais recente no topo.

## [1.2.0] - 2026-12-20

### Adicionado

- **Coerência com o documento:** a checagem cruzada entre Tracker e documentos achou linhas em que o Tracker tinha timestamps e o documento citava "lacuna do diagnóstico" ou "tensão entre ADRs". O Tracker tinha resolvido a origem sozinho, e o leitor do documento não via de onde o item vinha. A Localização passa a ser igual à origem explícita do documento, e a autochecagem conta as divergências.
- **Tipo `Validação`:** para as linhas da estratégia de testes do PRD, que passaram a ter ID (`PRD-VAL-NN`).

## [1.1.0] - 2026-12-20

### Alterado

- **Tipos:** a lista fechada ganha `Contexto` (motivação, problema e código atual) e `Observabilidade` (métricas, logs e tracing). Na 1.0.0, esses itens tinham de ser encaixados em `Objetivo`, `Restrição`, `Integração` ou `Requisito Não Funcional`, o que distorcia a classificação.
- **Regra explícita:** todo item marcado "(proposto)" recebe o Tipo `Proposta`, qualquer que seja a natureza dele.

## [1.0.0] - 2026-12-20

### Adicionado

- **Fontes:** o resumo da reunião (com fallback para a transcrição), os ADRs, o RFC, o FDD, o PRD, os insumos de fase 1 de cada um, o enunciado e o código.
- **Exceção de verificação:** todo `[hh:mm] Nome` do Tracker é conferido no `TRANSCRICAO.md` por busca da linha, sem ler o arquivo inteiro. É a única leitura da transcrição fora do fallback, porque o Tracker existe para provar origem.
- **Pré-requisitos:** sem ADRs, RFC, FDD ou PRD, o prompt roda antes o prompt correspondente, com as paradas de cada um.
- **Duas fases** com parada para revisão:
  - fase 1, em `docs/prompts/tracker/fase-1-inventario.md`, com cinco listas: itens identificáveis por documento, origem de cada item (seguindo a cadeia entre documentos até a fala ou o código), itens "(proposto)" e sua motivação, problemas encontrados e projeção dos critérios;
  - fase 2, com a escrita do `docs/TRACKER.md`: cobertura por documento e uma única tabela nas colunas obrigatórias.
- **Regras de formato:**
  - Fonte só `TRANSCRICAO` ou `CODIGO`;
  - timestamps sempre `[hh:mm] Nome`, sem intervalos nem dois nomes no mesmo colchete, porque o critério de aceite exige esse formato;
  - caminhos de código sem número de linha;
  - uma linha e uma fonte por item, escolhida pelo que sustenta o conteúdo.
- **Lista fechada de Tipos** e **IDs derivados** para itens que os documentos não numeram (`ADR-NNN-ALT-NN`, `RFC-PROP-NN`, `FDD-RES-NN` etc.).
- **Itens "(proposto)":** entram com o Tipo `Proposta`, apontando para a fala ou o código que motivou a lacuna. Sem nem isso, ficam fora e são relatados.
- **Restrição:** o Tracker não altera os outros documentos; itens sem origem são relatados para correção.
- **Critérios do desafio embutidos, com folga:** cobertura ≥ 95% (enunciado: 80%), ≥ 70% de linhas `TRANSCRICAO` e ≥ 10 linhas `CODIGO` (enunciado: 5), sem trocar fonte para bater percentual.
- **Autochecagem final** com números calculados sobre o arquivo, não estimados.
- **Prompt independente da reunião:** nenhum conteúdo da reunião está escrito no prompt.
