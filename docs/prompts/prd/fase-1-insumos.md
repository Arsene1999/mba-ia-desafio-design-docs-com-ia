# Fase 1: insumos para o PRD

> Prompt: [`prd.md`](./prd.md), versão 1.0.0.
> Data: 2026-12-20.
> Fonte da reunião: resumo `docs/prompts/first_interactions/transcricao-resumo.md`, sem fallback para a transcrição.
> Pré-requisitos: 8 ADRs lidos em `docs/adrs/`, `docs/RFC.md` lido e `docs/FDD.md` lido (versão da cópia de trabalho, ainda não commitada). Nada foi gerado.
> Também lidos: `docs/prompts/adrs/fase-1-decisoes.md`, `docs/prompts/rfc/fase-1-insumos.md`, `docs/prompts/fdd/fase-1-insumos.md`, o diagnóstico e o `README.md` (requisito 1 e critérios do PRD).

---

## 1. Metadados candidatos

| Campo | Valor | Origem |
|---|---|---|
| Nome da feature | Sistema de Webhooks de Notificação de Pedidos | Cabeçalho do resumo; RFC |
| Dono de produto | Marcos (Product Manager), que trouxe o pedido dos clientes | [09:00] Marcos |
| Stakeholders | Larissa (Tech Lead); Marcos (Product Manager); Bruno (Engenheiro Pleno, time de Pedidos); Diego (Engenheiro Sênior, time de Plataforma); Sofia (Engenheira de Segurança) | Cabeçalho do resumo; mesmos revisores do RFC |
| Data da reunião | Não consta na reunião (só "quinta-feira às 09:00") | Cabeçalho do resumo |
| Prazo pedido | "Até fim do trimestre" e depois "fim de novembro", pelo cliente Atlas; estimativa do time: três sprints com revisão de segurança | [09:00] Marcos, [09:45] Marcos, [09:47] Larissa |

---

## 2. Problema e motivação

| Item | Conteúdo | Origem |
|---|---|---|
| Quem pediu | Três clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo), em pedido formal | [09:00] Marcos |
| Como resolvem hoje | Polling em `GET /orders` para descobrir mudanças de status | [09:00] Marcos |
| Custo disso | A integração fica "lenta e cara" | [09:00] Marcos |
| Se nada for feito | A Atlas sinalizou que pode migrar para o concorrente se a entrega não sair até o fim do trimestre | [09:00] Marcos |
| O que o cliente considera "tempo real" | "Qualquer coisa abaixo de 10 segundos" | [09:01–09:02] Bruno, Marcos |
| Natureza do fluxo | Só de saída, da plataforma para o cliente ("outbound webhook") | [09:02–09:03] Sofia, Marcos |

---

## 3. Públicos e cenários

| Público | Necessidade | Cenários de uso | Origem |
|---|---|---|---|
| Clientes B2B integradores | Saber da mudança de status sem fazer polling | Receber o aviso ao mudar o status; escolher quais status receber | [09:00], [09:33] Marcos |
| Desenvolvedores dos clientes | Validar a origem do evento e tratar repetições | Validar a assinatura; deduplicar pelo id do evento; distinguir qual cadastro recebeu; consultar detalhes do pedido à parte | [09:19] Sofia, [09:25] Diego, [09:45] Sofia, [09:43] Diego |
| Usuários autenticados da plataforma ("usuários que representam o cliente") | Configurar os webhooks pela API | Cadastrar, editar, remover e listar webhooks; rotacionar a secret; consultar o histórico de entregas | [09:32] Marcos, [09:33] Bruno, [09:21] Sofia, [09:34] Marcos |
| Administradores (role ADMIN) | Recuperar eventos que esgotaram as tentativas | Reprocessar um evento da DLQ, com registro de quem fez | [09:18] Diego, [09:36] Larissa, Sofia |
| Segurança | Garantir que segredos e assinaturas sejam seguros antes do deploy | Revisar o código de HMAC e de geração de secret | [09:46] Sofia |
| Produto / portal de desenvolvedor | Explicar a integração aos clientes | Documentar a integração via API e o at-least-once em destaque | [09:26] Marcos, [09:40] Marcos |

Não há outros públicos citados. O time de frontend aparece só como dono de um projeto separado (dashboard), fora do escopo ([09:40] Larissa).

---

## 4. Objetivos e métricas candidatas

**Números e condições ditos na reunião ligados a resultado de produto:**

| # | Valor dito | Origem |
|---|---|---|
| N1 | "Qualquer coisa abaixo de 10 segundos já é tempo real" | [09:02] Marcos |
| N2 | Polling de 2 segundos; "latência mínima vai ser 2 segundos no pior caso. Aceitamos" | [09:10] Larissa, Marcos |
| N3 | "Não pode ter caso de status mudar e evento não sair" | [09:40] Bruno |
| N4 | Retry cobre "quase 15 horas entre primeira falha e última tentativa"; já houve indisponibilidade de 2 horas | [09:17] Diego, [09:16] Diego |
| N5 | Três clientes pediram a feature | [09:00] Marcos |
| N6 | Histórico das "últimas 100" entregas | [09:34] Marcos |
| N7 | Prazo: três sprints, com pelo menos dois dias úteis de revisão de segurança | [09:47] Larissa, [09:46] Sofia |

**Objetivos propostos:**

| ID | Objetivo | Métrica (o que medir e como) | Meta | Origem da meta | Quem valida |
|---|---|---|---|---|---|
| O1 | Entrega em "tempo real" para o cliente | Tempo entre a mudança de status e a resposta 2xx do cliente, medido nos logs de entrega | **< 10 s** no caso normal (sem retry) | **Reunião:** [09:02] Marcos; polling de 2s em [09:10] | Marcos |
| O2 | Nenhum evento perdido | Mudanças de status com webhook interessado × eventos gravados | **0** mudanças sem evento | **Reunião:** [09:40] Bruno; [ADR-001](../../adrs/ADR-001-outbox-no-mysql.md) | Diego |
| O3 | Tolerar indisponibilidade do cliente | Janela coberta pelas tentativas antes da DLQ | **≈ 15 h** (1m/5m/30m/2h/12h) | **Reunião:** [09:17] Diego, Larissa; [ADR-004](../../adrs/ADR-004-retry-com-backoff-e-dlq.md) | Diego |
| O4 | Adoção pelos clientes que pediram | Clientes que pediram com webhook ativo e recebendo entregas | **3 de 3** clientes | Número da reunião ([09:00] Marcos); a meta de adoção é **(proposto)** | Marcos |
| O5 | Entrega dentro do prazo combinado | Sprints até o deploy, com a revisão de segurança feita | **3 sprints**, revisão de **≥ 2 dias úteis** antes do deploy | **Reunião:** [09:47] Larissa, [09:46] Sofia | Larissa, Marcos |
| O6 | Reduzir o polling dos clientes | Chamadas de polling em `GET /orders` dos clientes integrados | Meta **(proposto)**: a reunião não deu número; precisa de linha de base | (proposto), motivado por [09:00] Marcos ("lenta e cara") | Marcos |

**Recomendação:** O1 é o objetivo com meta quantitativa citada na reunião (critério do enunciado). O2, O3 e O5 também têm origem direta. O4 e O6 entram marcados "(proposto)".

---

## 5. Requisitos funcionais candidatos

**Discutidos na reunião (entram no PRD):**

| # | Requisito (linguagem de produto) | Prioridade sugerida | Origem | ADR / FDD |
|---|---|---|---|---|
| F1 | O sistema notifica o cliente quando o status de um pedido dele muda | Must | [09:00], [09:02] Marcos | ADR-001; FDD-FLUXO-01 |
| F2 | O usuário cadastra um webhook com URL e a lista de status que quer receber | Must | [09:31] Marcos | FDD-CONTRATO-01 |
| F3 | A plataforma gera a secret do webhook e a devolve na criação | Must | [09:31] Marcos, [09:21] Sofia | ADR-006; FDD-CONTRATO-01 |
| F4 | O usuário edita um webhook (URL, status, ativo) | Must | [09:33] Bruno | FDD-CONTRATO-04 |
| F5 | O usuário remove um webhook | Must | [09:33] Bruno | FDD-CONTRATO-05 |
| F6 | O usuário lista os webhooks de um cliente | Must | [09:33] Bruno | FDD-CONTRATO-02 |
| F7 | Cada webhook só recebe os status que escolheu; sem interessado, nada é enviado | Must | [09:33] Marcos, [09:34] Bruno, Diego | ADR-001; FDD-FLUXO-01 |
| F8 | O usuário rotaciona a secret pela API; a anterior continua válida por 24h | Must | [09:21] Sofia | ADR-006; FDD-CONTRATO-06 |
| F9 | O usuário consulta as últimas 100 entregas de um webhook (sucesso/falha, payload, resposta, tempo de resposta) | Must | [09:34] Marcos | FDD-CONTRATO-07 |
| F10 | Cada envio é assinado (HMAC-SHA256) para o cliente validar origem e integridade | Must | [09:19–09:22] Sofia | ADR-006; FDD-CONTRATO-10 |
| F11 | Cada evento tem um identificador único, estável entre reenvios, para o cliente deduplicar | Must | [09:25] Diego, [09:26] Larissa | ADR-005; FDD-CONTRATO-10 |
| F12 | Cada envio identifica qual webhook o recebeu | Should | [09:44–09:45] Sofia, Diego | ADR-007; FDD-CONTRATO-10 |
| F13 | O evento traz um retrato enxuto do pedido no momento da mudança (status anterior e novo, número, cliente, total), sem os itens | Must | [09:43] Diego, [09:52] Larissa | ADR-007; FDD-CONTRATO-10 |
| F14 | Falhas de entrega são retentadas automaticamente em 5 tentativas (1m/5m/30m/2h/12h) | Must | [09:17] Diego, Larissa | ADR-004; FDD-FLUXO-03 |
| F15 | Eventos que esgotam as tentativas são guardados numa DLQ com payload, motivo e horário | Must | [09:17–09:18] Larissa, Diego | ADR-004; FDD-FLUXO-04 |
| F16 | Um ADMIN reprocessa manualmente um evento da DLQ, e fica registrado quem fez | Must | [09:18] Diego, [09:35–09:36] Larissa, Sofia | ADR-004; FDD-CONTRATO-08 |

**Recomendação:** os 16. Todos têm timestamp da reunião; o mínimo do enunciado é 8.

**Só "(proposto)" no FDD (não viram requisito funcional):**

| Comportamento | Onde está no FDD | Tratamento no PRD |
|---|---|---|
| Detalhe de um webhook (`GET /webhooks/:id`) | FDD-CONTRATO-03 | Fica no FDD |
| Listagem da DLQ para achar o evento a reprocessar | FDD-CONTRATO-09 | Dependência do F16, citando o ID do FDD |
| `customerId` no body e filtro por query | FDD-CONTRATO-01/02 (RFC-QA-03) | Fica no FDD |
| A secret aparece **só** na criação e na rotação | FDD-CONTRATO-01 | Fica no FDD (a reunião só disse "devolvida na criação") |
| 1 envio + 5 retries (6 chamadas) | Seção 7 do FDD (RFC-QA-04) | O PRD usa "5 tentativas", como dito |
| Evento em retry segura os seguintes do mesmo pedido e endpoint | FDD-FLUXO-02 (RFC-QA-06) | Risco, via RFC-RISK-01 / FDD-RISK-01 |
| Payload acima de 64KB vai direto para a DLQ sem reverter o status | FDD-FLUXO-01 (RFC-RISK-06) | O PRD fica no "erro em vez de truncar" decidido e cita o risco |
| Bloqueio de hosts privados (SSRF), 3xx = falha, cifra da secret | FDD-ERR-02, FDD-CONTRATO-10, seção 9 | Ficam no FDD |
| Só `order.status_changed`; criar pedido não gera evento | Seção 3 do FDD | Fica no FDD |
| Exclusão em cascata preservando a DLQ | FDD-CONTRATO-05 | Fica no FDD |

---

## 6. Requisitos não funcionais candidatos

| # | Categoria | Requisito | Valor | Origem |
|---|---|---|---|---|
| NF1 | Desempenho | Entrega percebida como tempo real | < 10 s | [09:02] Marcos |
| NF2 | Desempenho | Polling do worker; pior caso de latência aceito | 2 s | [09:10] Larissa |
| NF3 | Confiabilidade | Mudança de status e registro do evento são atômicos | — | [09:40] Bruno, [09:41] Diego |
| NF4 | Confiabilidade | Garantia de entrega at-least-once | — | [09:24] Diego, [09:26] Larissa |
| NF5 | Confiabilidade | Ordem garantida só por pedido, enquanto houver um worker; sem ordem global | — | [09:12] Diego, [09:13] Larissa |
| NF6 | Confiabilidade | Timeout por chamada; estouro conta como falha | 10 s | [09:42] Sofia, Diego |
| NF7 | Confiabilidade | O envio roda em processo separado da API | — | [09:11] Diego |
| NF8 | Segurança | URL do webhook obrigatoriamente https | — | [09:23] Sofia |
| NF9 | Segurança | Secret única por webhook | — | [09:21] Sofia |
| NF10 | Segurança | Reprocessamento da DLQ só por ADMIN | — | [09:36] Larissa |
| NF11 | Segurança | Configuração aberta a qualquer usuário autenticado "por enquanto" | — | [09:37] Sofia |
| NF12 | Capacidade | Payload limitado; acima, erro em vez de truncar | 64 KB | [09:23] Sofia, [09:24] Diego, Larissa |
| NF13 | Operação | Sem infraestrutura nova: mesmo MySQL e mesma stack | — | [09:07] Diego, [09:11] Bruno, Diego |
| NF14 | Operação | Reuso dos padrões existentes (erros, logs, validação, módulos) | — | [09:30] Larissa |
| NF15 | Prazo | Três sprints, com revisão de segurança de ≥ 2 dias úteis antes do deploy | 3 sprints; 2 dias | [09:46] Sofia, [09:47] Larissa |

---

## 7. Escopo

**Dentro (nesta fase):** F1 a F16; documentação da integração no portal de desenvolvedor ([09:26], [09:40] Marcos).

**Fora:**

| # | Item | Situação | Quem decidiu | Motivo | Origem |
|---|---|---|---|---|---|
| X1 | Email ao cliente quando o webhook falha | **Adiado** (próxima fase) | Larissa | Medir o impacto primeiro | [09:37] Larissa, [09:38] Marcos |
| X2 | Rate limiting de saída | **Adiado** ("observar e decidir depois") | Diego, Larissa | Implementar só se virar problema | [09:38–09:39] Diego, Larissa |
| X3 | Dashboard visual para o cliente | **Descartado** nesta feature | Larissa | "Só endpoints"; projeto separado do time de frontend | [09:39–09:40] Marcos, Larissa |
| X4 | Arquivamento de entregas antigas (~30 dias) | **Fora do escopo** | Diego | Não faz parte da feature | [09:08] Diego |
| X5 | Vários workers em paralelo | **Adiado** | Diego | "Problema do futuro" | [09:13] Diego |
| X6 | Ordem global de eventos | **Descartado** | Larissa, Marcos | Clientes nunca pediram | [09:13] Larissa, [09:14] Marcos |
| X7 | Entrega exactly-once | **Descartado** | Diego | Coordenação dos dois lados, muito mais complexo | [09:25] Diego |
| X8 | Itens do pedido no evento | **Descartado** | Diego, Bruno | Não inflar; o cliente consulta o pedido | [09:43] Diego, [09:44] Bruno |
| X9 | Restringir a configuração por role | **Adiado** | Sofia, Marcos | "Mais pra frente a gente pode endurecer" | [09:36–09:37] Marcos, Sofia |

**Recomendação para o PRD:** X1, X2, X3, X4, X5, X7 e X9 (7 itens, todos da reunião). X6 e X8 podem ficar só no RFC e nos ADRs. As lacunas do diagnóstico (isolamento por cliente, SSRF, timestamp fora da assinatura) **não** entram em "fora de escopo": vão para riscos.

---

## 8. Dependências e riscos

**Dependências:**

| # | Dependência | Tipo | Impacto se faltar | Origem |
|---|---|---|---|---|
| P1 | Revisão de segurança da Sofia (HMAC e secret), ≥ 2 dias úteis, agendada antes do deploy | Interna | Sem deploy | [09:46] Sofia, [09:49] Sofia |
| P2 | Documentação no portal de desenvolvedor (integração, at-least-once, deduplicação) | Interna | Clientes integram errado | [09:26], [09:40] Marcos |
| P3 | Confirmação do prazo com a Atlas | Interna | Prazo indefinido | [09:47] Marcos |
| P4 | Alteração no fluxo de mudança de status do time de Pedidos | Interna | Nenhum evento nasce | [09:40] Bruno; FDD-INT-01 |
| P5 | Um novo processo (worker) para operar | Interna | Nenhum envio sai | [09:11] Diego, Larissa; ADR-002 |
| P6 | Sessão de revisão do design com Bruno e Diego antes de codar | Interna | Início da implementação | [09:50] Larissa |
| P7 | Corrigir o registro público que aceita role ADMIN, antes do deploy | Interna | A restrição do replay não protege nada | `src/modules/auth/auth.schemas.ts:7`; RFC-RISK-03; FDD-RISK-03 |
| P8 | Cliente expõe endpoint https, valida a assinatura e deduplica pelo id do evento | Externa | Eventos rejeitados ou processados em duplicidade | [09:23] Sofia, [09:25] Diego |
| P9 | Listagem da DLQ para achar o evento a reprocessar | Interna | O ADMIN não sabe o que reprocessar | FDD-CONTRATO-09 (proposto) |

**Riscos de produto e negócio:**

| # | Risco | Origem |
|---|---|---|
| K1 | Perda da Atlas para o concorrente se a entrega atrasar | [09:00] Marcos |
| K2 | Conflito de prazo ("fim do trimestre" × "fim de novembro" × três sprints + revisão) | RFC-RISK-02; FDD-RISK-02 |
| K3 | Clientes que não deduplicam processam o mesmo evento duas vezes | [09:25] Sofia; ADR-005 |
| K4 | Cliente vaza a secret em log | [09:22] Diego |
| K5 | Eventos ficam presos na DLQ porque o replay é manual e o aviso por email foi adiado | ADR-004; [09:37] Larissa |
| K6 | Picos de mudanças de status viram rajadas de chamadas ao cliente, sem rate limiting | [09:38] Diego |

**Riscos do RFC e do FDD que afetam o produto (citar por ID):** RFC-RISK-01 (retry trava ou quebra a ordem do pedido), RFC-RISK-03 (qualquer um vira ADMIN), RFC-RISK-04 (um cliente vê webhooks de outro), RFC-RISK-05 (timestamp não assinado), RFC-RISK-06 (falha na gravação do evento impede a mudança de status), FDD-RISK-08 (tabelas sem limite).

**Recomendação para o PRD:** K1, K2, K3, K5, mais RFC-RISK-01, RFC-RISK-03 e RFC-RISK-04 (7 riscos).

---

## 9. Contradições e divergências

**Reunião × código:**
- **Estoque:** a reunião diz que a transação de status decrementa estoque em toda mudança ([09:04] Bruno); o código só debita em `PENDING → PAID` (`src/modules/orders/order.status.ts:29`). Não afeta o PRD; já está registrada no RFC e no ADR-001.
- **https × código de erro:** http é recusado no schema ([09:23] Sofia), e o erro Zod vira sempre `VALIDATION_ERROR` (`src/shared/errors/http-errors.ts:9`). Detalhe de implementação, fica no FDD.

**Ambiguidades da reunião que o PRD precisa respeitar:**
- **"5 tentativas":** o PRD usa a fala literal; a contagem de 6 chamadas é proposta do FDD (RFC-QA-04).
- **"Latência mínima de 2 segundos no pior caso"** ([09:10] Larissa): a frase mistura "mínima" e "pior caso". O PRD usa a meta de produto (< 10 s, [09:02]) e os 2 s só como o intervalo de polling.
- **Janela de retry:** "até 12 ou 24 horas" ([09:15]) × "quase 15 horas" ([09:17]). Vale a progressão fechada em [09:17].
- **Prazo:** "fim do trimestre" × "fim de novembro"; vai como risco (K2).

**Entre documentos:**
- **64KB:** a reunião decidiu "erro caso ultrapasse" ([09:24] Larissa). O FDD propõe mandar o evento para a DLQ sem reverter o status (FDD-FLUXO-01, proposto). Não é contradição, porque o FDD marca como proposto, mas o PRD precisa dizer só o decidido.
- **Diagnóstico desatualizado:** o diagnóstico diz que `NotFoundError` aceita código customizado; o código fixa `NOT_FOUND` (`src/shared/errors/http-errors.ts:29`). O ADR-008 e o FDD já tratam certo. Não afeta o PRD.
- Não encontrei contradição entre RFC, ADRs e FDD nos pontos que o PRD usa.
