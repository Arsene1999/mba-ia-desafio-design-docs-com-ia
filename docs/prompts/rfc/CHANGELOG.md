# Changelog: prompt do RFC

Histórico de versões do prompt [`rfc.md`](./rfc.md), que gera o `docs/RFC.md`.

O prompt segue versionamento semântico:

- **MAJOR:** muda a estrutura do entregável (fases, template, seções obrigatórias).
- **MINOR:** acrescenta ou altera regras e checagens sem mudar a estrutura.
- **PATCH:** ajustes de redação, exemplos e correções pontuais.

Ao alterar o prompt, suba o campo `versao` no cabeçalho de `rfc.md` e registre a mudança aqui, a mais recente no topo.

## [2.3.0] - 2026-12-20

### Adicionado

- **Origens:** "lacuna do diagnóstico" deixa de ser aceita como origem; uma lacuna cita as duas falas que a produzem. Com o FDD pronto, mitigações e questões citam as propostas dele: duas mitigações ainda mandavam "definir no FDD" o que o FDD já propunha.

## [2.2.0] - 2026-12-20

### Adicionado

- **Formato das citações:** um colchete `[hh:mm] Nome` por falante, sem intervalos, sem dois nomes num colchete e sem timestamp sem nome. A revisão crítica do pacote achou 91 citações imprecisas no PRD, no RFC, no FDD e nos ADRs herdadas dos agrupamentos do resumo da reunião, a mesma origem do timestamp inexistente que o Tracker detectou. Sem o formato exato, uma citação não pode ser conferida contra a transcrição.

## [2.1.0] - 2026-12-13

### Alterado

- O prompt fica independente do conteúdo da reunião. Saíram todas as referências diretas ao resumo e à transcrição:
  - nomes de participantes, autor e timestamps fixos;
  - nome da feature e tecnologias;
  - valores (intervalos, tentativas, prazos);
  - exemplos de alternativas, questões em aberto, riscos e contradições.
- No lugar dos exemplos entram critérios genéricos. Alternativas de peso arquitetural são as que mudam a forma da solução. Os riscos obrigatórios são as tensões registradas nos ADRs e o conflito de prazo, se houver.
- A fase 1 ganha uma lista de **metadados candidatos**: nome da feature, participantes e papéis, autor e data, extraídos das fontes. O que não constar fica como "a definir" ou "não consta na reunião".
- Regra explícita: tudo o que é específico da feature vem das fontes, sem completar lacunas com conhecimento geral.
- Os caminhos de código fixos viraram categorias genéricas (código da aplicação, esquema do banco, testes e configuração).

## [2.0.0] - 2026-12-13

### Alterado

- **Estrutura do RFC:** passa a ter exatamente as 8 seções do enunciado, numeradas e nesta ordem:
  1. Metadados
  2. Resumo executivo (TL;DR)
  3. Contexto e problema
  4. Proposta técnica
  5. Alternativas consideradas
  6. Questões em aberto
  7. Impacto e riscos
  8. Decisões relacionadas
- Saiu a seção "Próximos passos". As subseções da Proposta técnica viraram uma visão geral única.
- O mapa decisão → ADR sai dos metadados e passa a ser a seção 8.
- **Fonte dos ADRs:** o prompt procura os `ADR-NNN-*.md` em `docs/adrs/`. Se não houver nenhum, executa antes o prompt `docs/prompts/adrs/adrs.md`, com as fases e paradas dele, e avisa que fez isso. Só nesse caso pode escrever em `docs/adrs/`.
- Sem a `fase-1-decisoes.md` dos ADRs, usa as seções de alternativas e questões em aberto dos próprios ADRs.
- A autochecagem verifica a ordem das seções e informa se os ADRs foram lidos ou gerados.

## [1.0.0] - 2026-12-13

### Adicionado

- Fontes: o resumo da reunião (com fallback para a transcrição), os ADRs de `docs/adrs/`, a fase 1 dos ADRs e o diagnóstico exploratório.
- Duas fases com parada para revisão:
  - levantamento dos insumos em `docs/prompts/rfc/fase-1-insumos.md`: mapa decisão → ADR, alternativas, questões em aberto e riscos;
  - escrita do `docs/RFC.md`.
- Template com metadados (autor, status, data, revisores), TL;DR, contexto, proposta técnica, alternativas, questões em aberto, impacto e riscos, decisões relacionadas e próximos passos.
- Limites de nível: de 2 a 4 páginas, sem detalhe do FDD, sem duplicar os ADRs, com links para todos eles.
- Critérios do desafio embutidos:
  - de 3 a 5 alternativas descartadas na reunião, cada uma com o trade-off;
  - de 4 a 8 questões em aberto, com pelo menos 2 da reunião;
  - riscos com probabilidade, impacto e mitigação.
- IDs estáveis `RFC-ALT-NN`, `RFC-QA-NN` e `RFC-RISK-NN` para o Tracker.
- Autochecagem final contra os critérios de aceite do RFC, informando a versão do prompt usada.
