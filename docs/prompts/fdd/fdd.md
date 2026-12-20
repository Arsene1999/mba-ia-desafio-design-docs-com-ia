---
prompt: fdd
versao: 1.3.0
data: 2026-12-13
---
**Fonte da reunião:** leia na íntegra o resumo @docs/prompts/first_interactions/transcricao-resumo.md. Só leia o `TRANSCRICAO.md` se o resumo não existir; nesse caso, avise no início da resposta que usou a transcrição. Nos dois casos, as citações usam o `[hh:mm] Nome` original da fala.

**Formato das citações:** cada fala é citada como `[hh:mm] Nome`, um colchete por falante: sem intervalos (`[hh:mm–hh:mm]`), sem dois nomes num colchete (`[hh:mm] A, B`) e sem timestamp sem nome. O resumo agrupa falas próximas: desfaça o agrupamento e cite a fala exata de cada pessoa, conferindo no `TRANSCRICAO.md` sempre que o resumo agrupar.

**Origens dos riscos e das propostas:** cada risco tem origem primária (fala ou código); o ID do RFC entra só como referência cruzada. Mitigação que não foi dita na reunião é marcada "(proposto)". A seção 1 só nomeia os pontos de integração; o detalhe por arquivo fica só na seção 10.

**Pré-requisitos:** o FDD se constrói em cima das decisões já formalizadas. Verifique, nesta ordem:

1. **ADRs:** procure os ADRs em `docs/adrs/`, nos arquivos `ADR-NNN-*.md`.
   - Se existirem, leia **todos** na íntegra.
   - Se não existir nenhum, não escreva o FDD. Execute antes o prompt @docs/prompts/adrs/adrs.md, respeitando as fases e paradas dele, e avise no início da resposta.
2. **RFC:** leia `docs/RFC.md`.
   - Se ele ainda for um placeholder ou não existir, não escreva o FDD. Execute antes o prompt @docs/prompts/rfc/rfc.md, respeitando as fases e paradas dele, e avise no início da resposta.
   - Leia também `docs/prompts/rfc/fase-1-insumos.md`, se existir.

Só siga para a fase 1 deste prompt quando ADRs e RFC estiverem escritos.

Leia também:

- o diagnóstico @docs/prompts/first_interactions/diagnostico-exploratorio.md;
- **o código** da aplicação, o esquema do banco, os testes e o `package.json`. O FDD cita arquivos reais com linha, então abra cada arquivo antes de citá-lo;
- o enunciado do desafio em @README.md, na parte dos requisitos e critérios de aceite do FDD.

Você vai produzir `docs/FDD.md`, o desenho técnico da feature discutida na reunião. É o documento mais técnico do pacote e precisa ser **acionável**: um desenvolvedor deve conseguir pegar o FDD e começar a codar sem voltar à reunião.

O FDD responde "como construir". As decisões ("o quê" e "por quê") já estão nos ADRs e no RFC: o FDD as aplica e linka, sem rediscutir.

**Tudo o que é específico da feature vem das fontes acima:** nome da feature, decisões, valores, endpoints, campos, códigos de erro e prazos. Este prompt não traz nenhum desses conteúdos. Não complete lacunas com conhecimento geral sobre o tema.

**Restrição absoluta:** não crie nem altere código da aplicação, esquema do banco, testes nem arquivos de configuração. O FDD descreve as mudanças, não as aplica. Escreva apenas em `docs/FDD.md` e em `docs/prompts/fdd/fase-1-insumos.md`. Só escreva em `docs/adrs/`, `docs/RFC.md`, `docs/prompts/adrs/` ou `docs/prompts/rfc/` nos casos de pré-requisito acima. ADRs e RFC que já existem nunca são alterados por este prompt.

Trabalhe em **duas fases** e **pare entre elas** para eu revisar.

---

## Fase 1: levantar os insumos (escreva só o arquivo da fase 1, não o FDD)

Grave em `docs/prompts/fdd/fase-1-insumos.md`, sobrescrevendo a versão anterior se existir. O arquivo começa com um cabeçalho que traz a versão deste prompt (campo `versao`), a data, a fonte usada (resumo ou transcrição) e se ADRs e RFC foram lidos ou gerados. Depois vêm sete listas:

1. **Pontos de integração com o código:** cada arquivo real que a feature toca ou reaproveita, com `arquivo:linha` conferido no código, o que existe ali hoje e o que muda (estender, reaproveitar sem mudar, ou criar ao lado). Inclua o ponto onde o evento nasce, os padrões de erro, validação, autorização e log, o entry point atual, o cliente de banco, o esquema e o setup de testes. Recomende **pelo menos 6**.
2. **Endpoints:** cada endpoint HTTP que a reunião pediu, com método, rota, papel exigido e a origem (`[hh:mm] Nome`). Inclua o request que a plataforma envia ao cliente como contrato de saída. Se um endpoint for necessário mas não tiver sido citado na reunião, sinalize como **"proposto (lacuna)"**, com a lacuna que o motiva.
3. **Catálogo de erros:** cada erro que a feature pode devolver, com código no prefixo definido na reunião e no enunciado, status HTTP, quando ocorre e qual classe de erro existente será reaproveitada ou estendida (confirme no código quais classes aceitam código customizado). Separe os códigos citados na reunião dos que você está propondo.
4. **Fluxos:** os fluxos que o enunciado exige no FDD e os que os ADRs definem. Para cada um: passos, componentes envolvidos e transições de estado.
5. **Modelo de dados:** as tabelas e campos necessários, derivados dos ADRs e da reunião, com o padrão de chave e tipos do esquema atual. Marque cada campo como **"citado na reunião"** ou **"proposto"**.
6. **Pontos não decididos que o FDD precisa resolver para ser acionável:** para cada questão em aberto do RFC e cada lacuna do diagnóstico que bloqueia a implementação, proponha um **padrão (default)** com justificativa, o ID da questão no RFC e quem precisa validar. Esses defaults entram no FDD marcados como propostos, nunca como decididos.
7. **Observabilidade existente:** o que o código já oferece para métricas, logs e rastreamento (confirme no código: logger, request id, correlação), e o que falta.

Na resposta, mostre o mesmo conteúdo do arquivo e o caminho dele. Depois pare e espere a minha aprovação.

---

## Fase 2: escrever o FDD (só depois da minha aprovação da fase 1)

### Regras de densidade e concisão (obrigatórias, valem para todo o documento)

- **Teto global:** o `docs/FDD.md` final tem entre **2.200 e 3.200 palavras**, contadas com `wc -w` sobre o arquivo inteiro (blocos Mermaid e JSON incluídos). Se passar do teto, corte prosa antes de cortar tabelas, IDs ou referências `arquivo:linha`.
- **Zero prosa redundante:** prefira tabelas, listas de 1 linha (máx. **20 palavras por item**) e diagramas Mermaid. Qualquer parágrafo narrativo tem no máximo **3 linhas**.
- **Linke, não reexplique:** quando uma decisão, valor ou arquitetura já estiver em `docs/RFC.md` ou em `docs/adrs/ADR-NNN-*.md`, cite só o valor ou a regra em 1 linha, com o link (`[ADR-NNN](./adrs/ADR-NNN-titulo.md)`). Nunca reescreva o racional.
- **Uma regra, um lugar:** cada regra ou valor aparece por extenso em **uma** seção só; as outras seções referenciam pelo ID (`FDD-FLUXO-NN`, `FDD-ERR-NN` etc.). Ex.: o cronograma de retry fica na seção 7; os fluxos e os critérios citam a seção.
- **Sem texto de livro:** nada de explicação genérica sobre os padrões adotados. Cada linha serve a quem vai implementar.

### Estrutura

Crie `docs/FDD.md`, substituindo o conteúdo provisório. Siga **exatamente** esta estrutura, em português: um bloco de metadados sem número e 12 seções, nesta ordem e com estes títulos, sem seções a mais nem a menos.

1. **Contexto e motivação técnica**
2. **Objetivos técnicos**
3. **Escopo e exclusões**
4. **Fluxos detalhados:** todos os fluxos que o enunciado exige.
5. **Contratos públicos:** endpoints HTTP com payloads de exemplo, headers, status codes e semântica.
6. **Matriz de erros:** códigos no prefixo exigido pelo enunciado.
7. **Estratégias de resiliência:** timeouts, retries, backoff e fallback.
8. **Observabilidade:** métricas, logs e tracing.
9. **Dependências e compatibilidade**
10. **Integração com o sistema existente:** seção obrigatória do desafio.
11. **Critérios de aceite técnicos**
12. **Riscos e mitigação**

### Template (os limites de formato entre `< >` são obrigatórios)

````markdown
# FDD: <nome da feature>

| Campo | Valor |
|---|---|
| **Autor** | <o mesmo do RFC> |
| **Status** | Em revisão |
| **Data** | <data da geração> |
| **Documentos relacionados** | [RFC](./RFC.md), <links para os ADRs> |

> <1 linha: itens marcados "(proposto)" foram completados para tornar o FDD acionável e precisam de validação.>

## 1. Contexto e motivação técnica
<Máx. 2 parágrafos curtos, até 120 palavras no total: o problema técnico, com link para o RFC, e as divergências entre reunião e código.>

**Pontos de integração:**
- `<arquivo:linha>`: <o que existe hoje, 1 linha>

## 2. Objetivos técnicos
| ID | Objetivo | Meta verificável | Origem |
|---|---|---|---|
| FDD-OBJ-01 | ... | <número ou condição testável> | `[hh:mm] Nome` ou [ADR-NNN](./adrs/...) |

## 3. Escopo e exclusões
| Item | Dentro / Fora | Origem |
|---|---|---|
| ... | Dentro | ... |
| ... | Fora (descartado / adiado) | `[hh:mm] Nome` |

## 4. Fluxos detalhados
### FDD-FLUXO-01: <nome do fluxo>
```mermaid
<diagrama de sequência ou de estados>
```
1. <passo em 1 linha, sem sub-parágrafos>
2. <falha: o que acontece, em 1 linha>

## 5. Contratos públicos
**Formato padrão de erro (vale para todos os endpoints):**
```json
{ "error": { "code": "<PREFIXO>_...", "message": "...", "details": [] } }
```

### FDD-CONTRATO-01: <MÉTODO> <rota>
- **Papel:** ... · **Origem:** `[hh:mm] Nome` ou "(proposto)" · **Semântica:** <1 linha: efeito, idempotência>
- **Request:**
```json
{ }
```
- **Response <2xx>:**
```json
{ }
```
| Status | Código de erro | Quando ocorre |
|---|---|---|
| 4xx | <PREFIXO>_... | <1 linha> |

### FDD-CONTRATO-NN: Envio ao cliente (saída)
<Tabela de headers (Header | Valor | Origem) + 1 exemplo JSON do corpo + tabela de respostas esperadas.>

### Modelo de dados
#### <nome_da_tabela>
| Coluna | Tipo | Restrições | Origem |
|---|---|---|---|
| ... | ... | <PK, FK, índice, nulo, default> | R (reunião) / P (proposto) |

## 6. Matriz de erros
| ID | Código | HTTP | Quando ocorre | Classe de erro | Origem |
|---|---|---|---|---|---|
| FDD-ERR-01 | <PREFIXO>_... | 4xx ou "— (worker)" | <1 linha> | <classe existente ou subclasse nova> | `[hh:mm] Nome` ou (proposto) |

## 7. Estratégias de resiliência
| Parâmetro | Valor | Fonte / ADR |
|---|---|---|
| ... | ... | [ADR-NNN](./adrs/...) ou (proposto) |

- **Fallback:** <1 linha>
- **Recuperação de travamento:** <1 linha>
- **Graceful shutdown:** <1 linha>
- <no máximo 4 bullets no total>

## 8. Observabilidade
### Métricas
| Métrica | Tipo | Labels | Alerta sugerido |
|---|---|---|---|
### Logs
| Evento | Nível | Campos |
|---|---|---|
<+ 1 linha com o que nunca pode ser logado.>
### Tracing
<Máx. 4 bullets: como correlacionar mudança de status, evento, tentativas e entrega a partir do que o código já oferece.>

## 9. Dependências e compatibilidade
| Item | Tipo (lib, runtime, migração, env, API) | Detalhe | Origem |
|---|---|---|---|

## 10. Integração com o sistema existente
| ID | Arquivo (`caminho:linha`) | Hoje | Mudança (estender / reaproveitar / criar ao lado) | ADR |
|---|---|---|---|---|
| FDD-INT-01 | ... | <1 linha> | <1 linha> | [ADR-NNN](./adrs/...) |

## 11. Critérios de aceite técnicos
| ID | Critério (testável) | Como verificar | Cobre |
|---|---|---|---|
| FDD-CA-01 | ... | <integração, unitário, inspeção> | FDD-OBJ-01 |

## 12. Riscos e mitigação
| ID | Risco | Prob. | Impacto | Mitigação | Origem |
|---|---|---|---|---|---|
| FDD-RISK-01 | ... | Alta/Média/Baixa | Alto/Médio/Baixo | <1 linha> | <RFC-RISK-NN, ADR, `arquivo:linha` ou lacuna> |
````

### Limites por seção

| Seção | Limite |
|---|---|
| 1. Contexto | Máx. 2 parágrafos curtos (até 120 palavras) + lista de pontos de integração (`arquivo:linha`, 1 linha cada). |
| 3. Escopo | Só tabela. |
| 4. Fluxos | Diagrama Mermaid + passos numerados de 1 linha cada; sem sub-parágrafos. |
| 5. Contratos | JSON só para o Request e para a resposta 2xx de cada endpoint; os erros vão na tabela `Status \| Código de erro \| Quando ocorre`, sem JSON por status. Um único exemplo global do formato de erro. |
| 5. Modelo de dados | Uma tabela compacta por tabela do banco (`Coluna \| Tipo \| Restrições \| Origem`). Sem DDL SQL nem schema Prisma por extenso. |
| 7. Resiliência | Tabela `Parâmetro \| Valor \| Fonte/ADR` + no máximo 4 bullets curtos (fallback, recuperação, graceful shutdown). |
| 9, 10, 11, 12 | Estritamente tabelas ou listas objetivas. Em listas, de 5 a 8 bullets curtos por seção. Em tabelas, 1 linha por item. |

### Regras de conteúdo

- **Estrutura:** o bloco de metadados e os 12 títulos de seção (`## 1.` a `## 12.`) aparecem exatamente nessa ordem. Não acrescente seções. O modelo de dados fica dentro de Contratos públicos.
- **Acionável:** nomes de tabela, colunas, tipos, rotas, headers, status codes, códigos de erro, nomes de arquivo novos e valores de configuração aparecem explícitos. Um desenvolvedor não deve precisar adivinhar. Concisão nunca justifica omitir esses nomes.
- **Decidido × proposto:** o que veio da reunião ou dos ADRs é escrito como decidido, com origem. O que você completou para tornar o FDD acionável é marcado como **"(proposto)"**, com a questão do RFC (`RFC-QA-NN`) ou a lacuna que motiva. Nunca apresente um default proposto como decisão da reunião.
- **Não rediscuta decisões:** cada escolha arquitetural aparece aplicada, com link para o ADR. Alternativas e trade-offs ficam no ADR e no RFC.
- **Fluxos:** cubra todos os fluxos exigidos pelo enunciado, cada um com diagrama Mermaid e o comportamento em falha. Mostre as transições de estado do evento.
- **Contratos:** cubra **todos** os endpoints da fase 1, no mínimo 4, cada um com request e response 2xx de exemplo em JSON, tabela de status codes e semântica. Inclua o contrato de saída (o request que a plataforma envia ao cliente). Os exemplos seguem as convenções de nome e formato do código atual; quando a reunião definir outro formato para o payload de saída, siga a reunião e registre a diferença em 1 linha.
- **Erros:** todos os códigos usam o prefixo exigido pelo enunciado. Cada código indica a classe de erro existente que será usada ou estendida, conferida no código. Inclua as falhas do worker que não viram resposta HTTP (rede, timeout, não-2xx) e o tratamento de cada uma.
- **Observabilidade:** cite métricas, logs **e** tracing, partindo do que o código já oferece. Se não houver ferramenta de tracing no projeto, diga isso e proponha correlação com os identificadores disponíveis, sem inventar infraestrutura.
- **Integração com o sistema existente:** pelo menos 6 caminhos de arquivo reais, todos conferidos no código e com linha, cada um com "hoje" e "mudança". O enunciado exige no mínimo 4.
- **Critérios de aceite:** testáveis e ligados a objetivos ou contratos. Inclua os critérios que provam as garantias dos ADRs (atomicidade, ordem, retry, assinatura, deduplicação).
- **Riscos:** reaproveite os riscos do RFC por ID (`RFC-RISK-NN`), sem reescrevê-los, e acrescente os de implementação.
- **Links:** use links relativos a partir de `docs/` (`./RFC.md`, `./adrs/ADR-NNN-titulo.md`). Confirme que cada arquivo linkado existe.
- **Rastreabilidade:** toda afirmação tem origem: `[hh:mm] Nome`, `arquivo:linha`, link de ADR ou do RFC, ou a marca "(proposto)". Sem origem, remova.
- **IDs estáveis:** use `FDD-OBJ-NN`, `FDD-FLUXO-NN`, `FDD-CONTRATO-NN`, `FDD-ERR-NN`, `FDD-INT-NN`, `FDD-CA-NN` e `FDD-RISK-NN`. O Tracker vai referenciar esses IDs.
- **Contradições:** quando a reunião divergir do código, siga o que o código faz e registre a divergência em 1 linha.

## Autochecagem final (mostre o resultado)

Ao terminar, me devolva:

1. O caminho do arquivo criado, a versão deste prompt usada (campo `versao`), se ADRs e RFC foram lidos ou gerados, e a **contagem de palavras** (`wc -w docs/FDD.md`).

2. Uma checagem item a item, contra os critérios de aceite do FDD no enunciado e as regras de densidade:

   - [ ] `docs/FDD.md` existe e está em Markdown

   - [ ] Contém todas as seções obrigatórias, na ordem do template e sem seções extras (liste-as)

   - [ ] "Contratos públicos" tem pelo menos 4 endpoints HTTP com request e response de exemplo e status codes (diga quantos e quais)

   - [ ] A matriz de erros usa só códigos com o prefixo exigido (diga quantos códigos e quantos são propostos)

   - [ ] "Integração com o sistema existente" referencia pelo menos 4 caminhos de arquivo reais (diga quantos e confirme que todos existem)

   - [ ] "Observabilidade" cita métricas, logs e tracing

   - [ ] Os fluxos exigidos pelo enunciado estão todos cobertos (diga quais)

   - [ ] Todo default proposto está marcado como "(proposto)" e ligado a uma questão do RFC ou lacuna

   - [ ] Contagem entre 2.200 e 3.200 palavras (diga o número)

   - [ ] Limites por seção respeitados (Contexto ≤ 120 palavras; sem JSON de erro por status; sem DDL; seções 9 a 12 só em tabelas ou listas)

3. Toda afirmação que você não conseguiu rastrear e por isso removeu, e o que foi cortado para caber no teto de palavras.
