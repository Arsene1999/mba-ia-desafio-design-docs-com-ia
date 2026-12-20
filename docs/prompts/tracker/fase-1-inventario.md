# Fase 1: inventário para o Tracker

> Prompt: [`tracker.md`](./tracker.md), versão 1.1.0 (inventário feito na 1.0.0 e reclassificado com os Tipos novos da 1.1.0).
> Data: 2026-12-20.
> Fonte da reunião: resumo `docs/prompts/first_interactions/transcricao-resumo.md`, sem fallback. Todos os `[hh:mm] Nome` foram conferidos no `TRANSCRICAO.md` por busca da linha `[hh:mm] Nome:`.
> Pré-requisitos: 8 ADRs, `docs/RFC.md`, `docs/FDD.md` e `docs/PRD.md` lidos na íntegra. Nada foi gerado.
> Também lidos: os insumos de fase 1 de ADRs, RFC, FDD e PRD, e o `README.md` (requisito 5 e critérios do Tracker).

---

## 1. Itens identificáveis por documento

| Documento | Itens | IDs nativos e derivados |
|---|---|---|
| `docs/PRD.md` | 74 | PRD-OBJ-01, PRD-OBJ-02, PRD-OBJ-03, PRD-OBJ-04, PRD-OBJ-05, PRD-OBJ-06, PRD-OOS-01, PRD-OOS-02, PRD-OOS-03, PRD-OOS-04, PRD-OOS-05, PRD-OOS-06, PRD-OOS-07, PRD-FR-01, PRD-FR-02, PRD-FR-03, PRD-FR-04, PRD-FR-05, PRD-FR-06, PRD-FR-07, PRD-FR-08, PRD-FR-09, PRD-FR-10, PRD-FR-11, PRD-FR-12, PRD-FR-13, PRD-FR-14, PRD-FR-15, PRD-FR-16, PRD-NFR-01, PRD-NFR-02, PRD-NFR-03, PRD-NFR-04, PRD-NFR-05, PRD-NFR-06, PRD-NFR-07, PRD-NFR-08, PRD-NFR-09, PRD-NFR-10, PRD-NFR-11, PRD-DEC-01, PRD-DEC-02, PRD-DEC-03, PRD-DEC-04, PRD-DEC-05, PRD-DEC-06, PRD-DEC-07, PRD-DEP-01, PRD-DEP-02, PRD-DEP-03, PRD-DEP-04, PRD-DEP-05, PRD-DEP-06, PRD-DEP-07, PRD-DEP-08, PRD-RISK-01, PRD-RISK-02, PRD-RISK-03, PRD-RISK-04, PRD-RISK-05, PRD-RISK-06, PRD-RISK-07, PRD-CA-01, PRD-CA-02, PRD-CA-03, PRD-CA-04, PRD-CA-05, PRD-CA-06, PRD-CA-07, PRD-CA-08, PRD-CA-09, PRD-CA-10, PRD-CA-11, PRD-CA-12 |
| `docs/RFC.md` | 38 | RFC-CTX-01, RFC-CTX-02, RFC-CTX-03, RFC-CTX-04, RFC-CTX-05, RFC-CTX-06, RFC-CONTRA-01, RFC-PROP-01, RFC-PROP-02, RFC-PROP-03, RFC-PROP-04, RFC-PROP-05, RFC-PROP-06, RFC-PROP-07, RFC-PROP-08, RFC-PROP-09, RFC-PROP-10, RFC-PROP-11, RFC-PROP-12, RFC-ALT-01, RFC-ALT-02, RFC-ALT-03, RFC-ALT-04, RFC-ALT-05, RFC-QA-01, RFC-QA-02, RFC-QA-03, RFC-QA-04, RFC-QA-05, RFC-QA-06, RFC-QA-07, RFC-QA-08, RFC-RISK-01, RFC-RISK-02, RFC-RISK-03, RFC-RISK-04, RFC-RISK-05, RFC-RISK-06 |
| `docs/adrs/ADR-001-outbox-no-mysql.md` | 13 | ADR-001, ADR-001-COD-01, ADR-001-COD-02, ADR-001-COD-03, ADR-001-CONTRA-01, ADR-001-ALT-01, ADR-001-ALT-02, ADR-001-ALT-03, ADR-001-ALT-04, ADR-001-TO, ADR-001-QA-01, ADR-001-QA-02, ADR-001-QA-03 |
| `docs/adrs/ADR-002-worker-separado-em-polling.md` | 9 | ADR-002, ADR-002-COD-01, ADR-002-COD-02, ADR-002-COD-03, ADR-002-ALT-01, ADR-002-ALT-02, ADR-002-TO, ADR-002-QA-01, ADR-002-QA-02 |
| `docs/adrs/ADR-003-worker-unico-e-ordem-por-pedido.md` | 6 | ADR-003, ADR-003-COD-01, ADR-003-ALT-01, ADR-003-ALT-02, ADR-003-TO, ADR-003-QA-01 |
| `docs/adrs/ADR-004-retry-com-backoff-e-dlq.md` | 10 | ADR-004, ADR-004-COD-01, ADR-004-COD-02, ADR-004-ALT-01, ADR-004-ALT-02, ADR-004-ALT-03, ADR-004-TO, ADR-004-QA-01, ADR-004-QA-02, ADR-004-QA-03 |
| `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | 4 | ADR-005, ADR-005-COD-01, ADR-005-ALT-01, ADR-005-TO |
| `docs/adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md` | 7 | ADR-006, ADR-006-COD-01, ADR-006-ALT-01, ADR-006-TO, ADR-006-QA-01, ADR-006-QA-02, ADR-006-QA-03 |
| `docs/adrs/ADR-007-contrato-do-evento-payload-e-headers.md` | 8 | ADR-007, ADR-007-COD-01, ADR-007-ALT-01, ADR-007-ALT-02, ADR-007-ALT-03, ADR-007-TO, ADR-007-QA-01, ADR-007-QA-02 |
| `docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md` | 16 | ADR-008, ADR-008-COD-01, ADR-008-COD-02, ADR-008-COD-03, ADR-008-COD-04, ADR-008-COD-05, ADR-008-COD-06, ADR-008-COD-07, ADR-008-COD-08, ADR-008-COD-09, ADR-008-ALT-01, ADR-008-TO, ADR-008-QA-01, ADR-008-QA-02, ADR-008-QA-03, ADR-008-QA-04 |
| `docs/FDD.md` | 102 | FDD-CONTRA-01, FDD-CONTRA-02, FDD-OBJ-01, FDD-OBJ-02, FDD-OBJ-03, FDD-OBJ-04, FDD-OBJ-05, FDD-OBJ-06, FDD-OBJ-07, FDD-ESC-01, FDD-ESC-02, FDD-ESC-03, FDD-ESC-04, FDD-ESC-05, FDD-ESC-06, FDD-FLUXO-01, FDD-FLUXO-02, FDD-FLUXO-03, FDD-FLUXO-04, FDD-CONTRATO-01, FDD-CONTRATO-02, FDD-CONTRATO-03, FDD-CONTRATO-04, FDD-CONTRATO-05, FDD-CONTRATO-06, FDD-CONTRATO-07, FDD-CONTRATO-08, FDD-CONTRATO-09, FDD-CONTRATO-10, FDD-DADOS-01, FDD-DADOS-02, FDD-DADOS-03, FDD-DADOS-04, FDD-ERR-01, FDD-ERR-02, FDD-ERR-03, FDD-ERR-04, FDD-ERR-05, FDD-ERR-06, FDD-ERR-07, FDD-ERR-08, FDD-ERR-09, FDD-ERR-10, FDD-ERR-11, FDD-RES-01, FDD-RES-02, FDD-RES-03, FDD-RES-04, FDD-RES-05, FDD-RES-06, FDD-RES-07, FDD-RES-08, FDD-OBS-01, FDD-OBS-02, FDD-OBS-03, FDD-OBS-04, FDD-OBS-05, FDD-OBS-06, FDD-OBS-07, FDD-OBS-08, FDD-OBS-09, FDD-OBS-10, FDD-DEP-01, FDD-DEP-02, FDD-DEP-03, FDD-DEP-04, FDD-DEP-05, FDD-DEP-06, FDD-INT-01, FDD-INT-02, FDD-INT-03, FDD-INT-04, FDD-INT-05, FDD-INT-06, FDD-INT-07, FDD-INT-08, FDD-INT-09, FDD-INT-10, FDD-INT-11, FDD-INT-12, FDD-INT-13, FDD-INT-14, FDD-CA-01, FDD-CA-02, FDD-CA-03, FDD-CA-04, FDD-CA-05, FDD-CA-06, FDD-CA-07, FDD-CA-08, FDD-CA-09, FDD-CA-10, FDD-CA-11, FDD-CA-12, FDD-RISK-01, FDD-RISK-02, FDD-RISK-03, FDD-RISK-04, FDD-RISK-05, FDD-RISK-06, FDD-RISK-07, FDD-RISK-08 |
| **Total** | **287** | |

Critério de contagem: toda linha de tabela com ID, todo item com ID nos títulos e os itens cobertos pela tabela de IDs derivados do prompt. No RFC, as seções 7 (Impacto, em prosa) e 8 (links para ADRs) não contam. No FDD, os 4 bullets de resiliência e a linha de redact dos logs não contam.

---

## 2. Origem de cada item

Quando o documento cita só outro documento, a origem abaixo é a final, seguindo a cadeia até a fala ou o código. Intervalos e colchetes com dois nomes foram desdobrados em `[hh:mm] Nome` individuais.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Entrega ao cliente em menos de 10 s, sem retry | TRANSCRICAO | [09:02] Marcos; [09:10] Larissa |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Zero mudanças de status sem evento registrado | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Tentativas cobrem cerca de 15 h de cliente fora do ar | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| PRD-OBJ-04 | docs/PRD.md | Proposta | 3 de 3 clientes solicitantes integrados (proposto) | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-05 | docs/PRD.md | Objetivo | Entrega em 3 sprints com revisão de segurança de 2 dias úteis | TRANSCRICAO | [09:47] Larissa; [09:46] Sofia |
| PRD-OBJ-06 | docs/PRD.md | Proposta | Redução do polling dos clientes sobre linha de base (proposto) | TRANSCRICAO | [09:00] Marcos |
| PRD-OOS-01 | docs/PRD.md | Fora de Escopo | Email ao cliente em falha de webhook, adiado para próxima fase | TRANSCRICAO | [09:37] Larissa; [09:38] Marcos |
| PRD-OOS-02 | docs/PRD.md | Fora de Escopo | Rate limiting de saída, adiado para observação | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| PRD-OOS-03 | docs/PRD.md | Fora de Escopo | Dashboard visual para o cliente, descartado nesta feature | TRANSCRICAO | [09:39] Marcos; [09:40] Larissa |
| PRD-OOS-04 | docs/PRD.md | Fora de Escopo | Arquivamento de entregas antigas, fora do escopo | TRANSCRICAO | [09:08] Diego |
| PRD-OOS-05 | docs/PRD.md | Fora de Escopo | Vários workers em paralelo, adiado | TRANSCRICAO | [09:13] Diego |
| PRD-OOS-06 | docs/PRD.md | Fora de Escopo | Entrega exactly-once, descartada | TRANSCRICAO | [09:25] Diego |
| PRD-OOS-07 | docs/PRD.md | Fora de Escopo | Restringir a configuração por role, adiado | TRANSCRICAO | [09:37] Sofia |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Notificar o cliente quando o status de um pedido dele muda | TRANSCRICAO | [09:00] Marcos; [09:02] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com URL e lista de status | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos; [09:21] Sofia |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Editar um webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Remover um webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Listar os webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Webhook recebe só os status escolhidos; sem interessado, nada é enviado | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno; [09:34] Diego |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Rotacionar a secret pela API, com a anterior válida por 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Consultar as últimas 100 entregas de um webhook | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Cada envio assinado com HMAC-SHA256 | TRANSCRICAO | [09:20] Sofia; [09:22] Sofia |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Id único do evento, igual nos reenvios, para deduplicação | TRANSCRICAO | [09:25] Diego; [09:26] Larissa |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Cada envio informa qual webhook o recebeu | TRANSCRICAO | [09:44] Sofia; [09:45] Diego |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Evento com retrato enxuto do pedido no momento, sem itens | TRANSCRICAO | [09:43] Diego; [09:52] Larissa |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Retry em 5 tentativas: 1m, 5m, 30m, 2h, 12h | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| PRD-FR-15 | docs/PRD.md | Requisito Funcional | Eventos esgotados vão para DLQ com payload, motivo e horário | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| PRD-FR-16 | docs/PRD.md | Requisito Funcional | ADMIN reprocessa evento da DLQ, com registro de quem fez | TRANSCRICAO | [09:18] Diego; [09:36] Larissa; [09:36] Sofia |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Leitura dos eventos pendentes a cada 2 s | TRANSCRICAO | [09:10] Larissa; [09:10] Marcos |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Mudança de status e registro do evento são atômicos | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Garantia de entrega at-least-once | TRANSCRICAO | [09:24] Diego; [09:26] Larissa |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Ordem garantida só por pedido, sem ordem global | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 s por chamada conta como falha | TRANSCRICAO | [09:42] Sofia; [09:42] Diego |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Envio em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | URL do webhook só https | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Uma secret por webhook, nunca global | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Replay só ADMIN; configuração aberta a autenticados por enquanto | TRANSCRICAO | [09:36] Larissa; [09:37] Sofia |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Payload até 64 KB; acima, erro em vez de truncar | TRANSCRICAO | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| PRD-NFR-11 | docs/PRD.md | Restrição | Sem infraestrutura nova, reaproveitando padrões do projeto | TRANSCRICAO | [09:07] Diego; [09:30] Larissa |
| PRD-DEC-01 | docs/PRD.md | Decisão | Evento registrado junto com a mudança de status | TRANSCRICAO | [09:06] Diego; [09:08] Larissa |
| PRD-DEC-02 | docs/PRD.md | Decisão | Envio por worker separado, a cada 2 s | TRANSCRICAO | [09:10] Larissa; [09:11] Diego |
| PRD-DEC-03 | docs/PRD.md | Decisão | Worker único, ordem só por pedido | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| PRD-DEC-04 | docs/PRD.md | Decisão | Retry de cerca de 15 h e DLQ com replay manual | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| PRD-DEC-05 | docs/PRD.md | Decisão | At-least-once com id do evento | TRANSCRICAO | [09:26] Larissa |
| PRD-DEC-06 | docs/PRD.md | Decisão | HMAC com secret por webhook e rotação | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-07 | docs/PRD.md | Decisão | Evento enxuto, retrato do momento da mudança | TRANSCRICAO | [09:43] Diego; [09:52] Larissa |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança de 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia; [09:49] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Portal de desenvolvedor com at-least-once em destaque | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Confirmação do prazo com o cliente solicitante | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Mudança no fluxo de status do time de Pedidos | TRANSCRICAO | [09:40] Bruno |
| PRD-DEP-05 | docs/PRD.md | Dependência | Novo processo de envio a operar | TRANSCRICAO | [09:11] Diego; [09:11] Larissa |
| PRD-DEP-06 | docs/PRD.md | Dependência | Corrigir o registro público que aceita o papel ADMIN | CODIGO | src/modules/auth/auth.schemas.ts; src/modules/auth/auth.routes.ts |
| PRD-DEP-07 | docs/PRD.md | Proposta | Listagem da DLQ para o ADMIN achar o evento (proposto) | TRANSCRICAO | [09:35] Diego |
| PRD-DEP-08 | docs/PRD.md | Dependência | Cliente expõe https, valida assinatura e deduplica | TRANSCRICAO | [09:23] Sofia; [09:25] Diego |
| PRD-RISK-01 | docs/PRD.md | Risco | Perda do cliente para o concorrente por atraso | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | docs/PRD.md | Risco | Prazo pedido incompatível com a estimativa | TRANSCRICAO | [09:45] Marcos; [09:47] Larissa |
| PRD-RISK-03 | docs/PRD.md | Risco | Cliente que não deduplica processa o aviso duas vezes | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-04 | docs/PRD.md | Risco | Eventos parados na DLQ sem aviso, com email adiado | TRANSCRICAO | [09:18] Diego; [09:37] Larissa |
| PRD-RISK-05 | docs/PRD.md | Risco | Evento em retry atrasa os seguintes do mesmo pedido | TRANSCRICAO | [09:12] Diego; [09:17] Diego |
| PRD-RISK-06 | docs/PRD.md | Risco | Qualquer pessoa obtém o papel ADMIN | CODIGO | src/modules/auth/auth.schemas.ts; src/modules/auth/auth.routes.ts |
| PRD-RISK-07 | docs/PRD.md | Risco | Um cliente vê ou altera webhooks de outro | TRANSCRICAO | [09:37] Sofia; [09:32] Marcos |
| PRD-CA-01 | docs/PRD.md | Critério de Aceite | Aviso chega em menos de 10 s ao webhook interessado | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-02 | docs/PRD.md | Critério de Aceite | Sem webhook interessado, nada é enviado | TRANSCRICAO | [09:34] Bruno |
| PRD-CA-03 | docs/PRD.md | Critério de Aceite | Cadastro com URL https devolve a secret | TRANSCRICAO | [09:31] Marcos; [09:23] Sofia |
| PRD-CA-04 | docs/PRD.md | Critério de Aceite | Edição e remoção valem para os próximos eventos | TRANSCRICAO | [09:33] Bruno |
| PRD-CA-05 | docs/PRD.md | Critério de Aceite | Secret anterior continua válida por 24 h após rotação | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-06 | docs/PRD.md | Critério de Aceite | Histórico mostra até 100 tentativas | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-07 | docs/PRD.md | Critério de Aceite | HMAC recalculado pelo cliente confere com a assinatura | TRANSCRICAO | [09:20] Sofia |
| PRD-CA-08 | docs/PRD.md | Critério de Aceite | Reenvio chega com o mesmo id do evento | TRANSCRICAO | [09:25] Diego |
| PRD-CA-09 | docs/PRD.md | Critério de Aceite | Aviso mostra o webhook de destino e o pedido sem itens | TRANSCRICAO | [09:44] Sofia; [09:43] Diego |
| PRD-CA-10 | docs/PRD.md | Critério de Aceite | Tentativas esgotadas levam o evento à DLQ com motivo | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| PRD-CA-11 | docs/PRD.md | Critério de Aceite | Replay por ADMIN registra o autor; outro papel é recusado | TRANSCRICAO | [09:36] Larissa; [09:36] Sofia |
| PRD-CA-12 | docs/PRD.md | Critério de Aceite | Falha ao registrar o evento impede a mudança de status | TRANSCRICAO | [09:40] Bruno |
| RFC-CTX-01 | docs/RFC.md | Contexto | Clientes B2B pedem notificação em vez de polling | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-02 | docs/RFC.md | Requisito Não Funcional | Abaixo de 10 s já é tempo real para os clientes | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-03 | docs/RFC.md | Restrição | Fluxo só de saída | TRANSCRICAO | [09:03] Sofia |
| RFC-CTX-04 | docs/RFC.md | Contexto | Status muda só em changeStatus, dentro de transação | CODIGO | src/modules/orders/order.service.ts |
| RFC-CTX-05 | docs/RFC.md | Restrição | Projeto sem fila, worker nem cliente HTTP de saída | CODIGO | package.json |
| RFC-CTX-06 | docs/RFC.md | Contexto | Notificar sem infraestrutura nova, com time pequeno | TRANSCRICAO | [09:07] Diego |
| RFC-CONTRA-01 | docs/RFC.md | Contradição | Estoque só é debitado em PENDING → PAID, não em toda mudança | CODIGO | src/modules/orders/order.status.ts |
| RFC-PROP-01 | docs/RFC.md | Decisão | Outbox na mesma transação; falha na gravação reverte o status | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| RFC-PROP-02 | docs/RFC.md | Decisão | Snapshot enxuto do pedido, sem itens, com headers padronizados | TRANSCRICAO | [09:43] Diego; [09:44] Diego |
| RFC-PROP-03 | docs/RFC.md | Decisão | Worker próprio em polling de 2 s, um único worker | TRANSCRICAO | [09:09] Diego; [09:12] Diego |
| RFC-PROP-04 | docs/RFC.md | Decisão | Timeout de 10 s, retry 1m a 12h, DLQ e replay ADMIN | TRANSCRICAO | [09:17] Larissa; [09:42] Diego; [09:36] Larissa |
| RFC-PROP-05 | docs/RFC.md | Decisão | HMAC-SHA256, secret por endpoint, rotação de 24 h e https | TRANSCRICAO | [09:22] Sofia; [09:23] Sofia |
| RFC-PROP-06 | docs/RFC.md | Decisão | At-least-once com deduplicação pelo X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| RFC-PROP-07 | docs/RFC.md | Decisão | Módulo novo reaproveitando os padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| RFC-PROP-08 | docs/RFC.md | Decisão | CRUD de webhooks aberto a qualquer autenticado por enquanto | TRANSCRICAO | [09:37] Sofia |
| RFC-PROP-09 | docs/RFC.md | Decisão | customer_id informado na requisição, não no JWT | TRANSCRICAO | [09:32] Larissa |
| RFC-PROP-10 | docs/RFC.md | Restrição | Latência mínima de 2 s aceita | TRANSCRICAO | [09:10] Larissa |
| RFC-PROP-11 | docs/RFC.md | Restrição | Sem garantia de ordem global | TRANSCRICAO | [09:13] Larissa |
| RFC-PROP-12 | docs/RFC.md | Fora de Escopo | Email, dashboard e arquivamento fora desta fase | TRANSCRICAO | [09:37] Larissa; [09:40] Larissa; [09:08] Diego |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Disparo HTTP síncrono dentro do changeStatus | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Redis Streams ou Redis Cluster como fila | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Trigger do banco para acionar o envio | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa Descartada | Entrega exactly-once | TRANSCRICAO | [09:25] Sofia; [09:25] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa Descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| RFC-QA-01 | docs/RFC.md | Questão em Aberto | Rate limiting de saída: qual sinal dispara a decisão | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| RFC-QA-02 | docs/RFC.md | Questão em Aberto | Escalar para mais de um worker, adiado | TRANSCRICAO | [09:13] Diego |
| RFC-QA-03 | docs/RFC.md | Questão em Aberto | customer_id no body ou no path | TRANSCRICAO | [09:32] Larissa |
| RFC-QA-04 | docs/RFC.md | Questão em Aberto | 5 tentativas com 5 intervalos: 5 ou 6 chamadas | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| RFC-QA-05 | docs/RFC.md | Questão em Aberto | X-Timestamp fora da assinatura e proteção contra replay | TRANSCRICAO | [09:22] Sofia; [09:44] Diego |
| RFC-QA-06 | docs/RFC.md | Questão em Aberto | Evento em retry bloqueia os seguintes do mesmo pedido? | TRANSCRICAO | [09:12] Diego; [09:17] Diego |
| RFC-QA-07 | docs/RFC.md | Questão em Aberto | Outbox com linha por evento ou por evento × webhook | TRANSCRICAO | [09:25] Diego; [09:33] Bruno |
| RFC-QA-08 | docs/RFC.md | Questão em Aberto | Como isolar os webhooks de cada cliente | TRANSCRICAO | [09:32] Marcos |
| RFC-RISK-01 | docs/RFC.md | Risco | Backoff de até 12 h trava ou quebra a ordem do pedido | TRANSCRICAO | [09:13] Larissa; [09:17] Diego |
| RFC-RISK-02 | docs/RFC.md | Risco | Prazo pedido inconsistente com três sprints e revisão | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos; [09:47] Larissa |
| RFC-RISK-03 | docs/RFC.md | Risco | Registro público aceita role ADMIN, anulando a restrição do replay | CODIGO | src/modules/auth/auth.routes.ts; src/modules/auth/auth.schemas.ts |
| RFC-RISK-04 | docs/RFC.md | Risco | Usuário de um cliente acessa webhooks de outro | TRANSCRICAO | [09:37] Sofia |
| RFC-RISK-05 | docs/RFC.md | Risco | Timestamp não assinado permite reenviar request capturado | TRANSCRICAO | [09:44] Diego |
| RFC-RISK-06 | docs/RFC.md | Risco | Falha na gravação da outbox impede a mudança de status | TRANSCRICAO | [09:24] Larissa; [09:40] Bruno |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL, na mesma transação do changeStatus | TRANSCRICAO | [09:06] Diego; [09:08] Larissa; [09:41] Diego |
| ADR-001-COD-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | changeStatus roda em $transaction e recebe tx | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-COD-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | Transição validada por canTransition, com regras de estoque | CODIGO | src/modules/orders/order.status.ts |
| ADR-001-COD-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | Esquema atual sem tabela de eventos | CODIGO | prisma/schema.prisma |
| ADR-001-CONTRA-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Contradição | Estoque só debitado em PENDING → PAID e devolvido no cancelamento | CODIGO | src/modules/orders/order.status.ts |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Disparo HTTP síncrono no changeStatus | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Redis Streams ou Redis Cluster | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| ADR-001-ALT-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Injetar o repository de webhooks no OrderService | TRANSCRICAO | [09:41] Diego |
| ADR-001-ALT-04 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Aplicar o filtro de status no envio | TRANSCRICAO | [09:34] Bruno; [09:34] Diego |
| ADR-001-TO | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Acoplar status à gravação do evento para nunca perder eventos | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| ADR-001-QA-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Questão em Aberto | Tabela do histórico de entregas não modelada | TRANSCRICAO | [09:34] Marcos |
| ADR-001-QA-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Questão em Aberto | Onde aplicar o limite de 64 KB | TRANSCRICAO | [09:24] Larissa |
| ADR-001-QA-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Questão em Aberto | changeStatus lê o pedido sem SELECT FOR UPDATE | CODIGO | src/modules/orders/order.service.ts |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker em processo separado, polling de 2 s | TRANSCRICAO | [09:09] Diego; [09:10] Larissa; [09:11] Diego |
| ADR-002-COD-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Contexto | server.ts é o único entry point, com shutdown gracioso | CODIGO | src/server.ts |
| ADR-002-COD-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Contexto | PrismaClient criado por createPrismaClient | CODIGO | src/config/database.ts |
| ADR-002-COD-03 | docs/adrs/ADR-002-worker-separado-em-polling.md | Contexto | Scripts sem nenhum processo além da API | CODIGO | package.json |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa Descartada | Trigger do banco para acionar o envio | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| ADR-002-ALT-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa Descartada | Worker dentro do processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-TO | docs/adrs/ADR-002-worker-separado-em-polling.md | Trade-off | Até 2 s e polling no banco para evitar mensageria | TRANSCRICAO | [09:10] Larissa; [09:07] Diego |
| ADR-002-QA-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Questão em Aberto | Tamanho do lote não quantificado | TRANSCRICAO | [09:08] Diego |
| ADR-002-QA-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Questão em Aberto | Intervalo, lote e timeout como variáveis de ambiente | CODIGO | src/config/env.ts |
| ADR-003 | docs/adrs/ADR-003-worker-unico-e-ordem-por-pedido.md | Decisão | Worker único e ordem garantida só por order_id | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| ADR-003-COD-01 | docs/adrs/ADR-003-worker-unico-e-ordem-por-pedido.md | Contexto | Máquina de estados linear até os terminais | CODIGO | src/modules/orders/order.status.ts |
| ADR-003-ALT-01 | docs/adrs/ADR-003-worker-unico-e-ordem-por-pedido.md | Alternativa Descartada | Vários workers com partição ou lock, adiado | TRANSCRICAO | [09:13] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-worker-unico-e-ordem-por-pedido.md | Alternativa Descartada | Garantia de ordem global | TRANSCRICAO | [09:14] Marcos |
| ADR-003-TO | docs/adrs/ADR-003-worker-unico-e-ordem-por-pedido.md | Trade-off | Teto de vazão de um worker em troca de simplicidade | TRANSCRICAO | [09:12] Diego; [09:13] Diego |
| ADR-003-QA-01 | docs/adrs/ADR-003-worker-unico-e-ordem-por-pedido.md | Questão em Aberto | Desempate de created_at com PK UUID | TRANSCRICAO | [09:51] Larissa |
| ADR-004 | docs/adrs/ADR-004-retry-com-backoff-e-dlq.md | Decisão | Retry 5 tentativas 1m/5m/30m/2h/12h, DLQ e replay ADMIN | TRANSCRICAO | [09:17] Larissa; [09:18] Diego; [09:36] Larissa |
| ADR-004-COD-01 | docs/adrs/ADR-004-retry-com-backoff-e-dlq.md | Contexto | requireRole existente para controle por papel | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-004-COD-02 | docs/adrs/ADR-004-retry-com-backoff-e-dlq.md | Contexto | requireRole usado hoje só em GET /users/:id | CODIGO | src/modules/users/user.routes.ts |
| ADR-004-ALT-01 | docs/adrs/ADR-004-retry-com-backoff-e-dlq.md | Alternativa Descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| ADR-004-ALT-02 | docs/adrs/ADR-004-retry-com-backoff-e-dlq.md | Alternativa Descartada | Apenas 3 tentativas | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-004-ALT-03 | docs/adrs/ADR-004-retry-com-backoff-e-dlq.md | Alternativa Descartada | DLQ como status failed na própria outbox | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-004-TO | docs/adrs/ADR-004-retry-com-backoff-e-dlq.md | Trade-off | Até cerca de 15 h e replay manual para tolerar indisponibilidade | TRANSCRICAO | [09:17] Diego; [09:17] Marcos |
| ADR-004-QA-01 | docs/adrs/ADR-004-retry-com-backoff-e-dlq.md | Questão em Aberto | Backoff chamado de exponencial, com valores fixos | TRANSCRICAO | [09:15] Diego; [09:17] Diego |
| ADR-004-QA-02 | docs/adrs/ADR-004-retry-com-backoff-e-dlq.md | Questão em Aberto | Janela de 12 ou 24 h contra quase 15 h | TRANSCRICAO | [09:15] Diego; [09:17] Diego |
| ADR-004-QA-03 | docs/adrs/ADR-004-retry-com-backoff-e-dlq.md | Questão em Aberto | Registro público aceita role ADMIN | CODIGO | src/modules/auth/auth.schemas.ts; src/modules/auth/auth.routes.ts |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | At-least-once com X-Event-Id e deduplicação no cliente | TRANSCRICAO | [09:24] Diego; [09:25] Diego; [09:26] Larissa |
| ADR-005-COD-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Contexto | Dependência uuid já existe no projeto | CODIGO | package.json |
| ADR-005-ALT-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Alternativa Descartada | Entrega exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-005-TO | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Trade-off | Cliente deduplica em troca de entrega simples | TRANSCRICAO | [09:25] Sofia; [09:25] Diego |
| ADR-006 | docs/adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 do corpo, secret por endpoint, rotação de 24 h | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia; [09:22] Sofia |
| ADR-006-COD-01 | docs/adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md | Contexto | Logger mascara senhas e tokens, mas não secrets | CODIGO | src/shared/logger/index.ts |
| ADR-006-ALT-01 | docs/adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md | Alternativa Descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-006-TO | docs/adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Gerir secret por endpoint para isolar vazamentos | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| ADR-006-QA-01 | docs/adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md | Questão em Aberto | X-Timestamp fora da assinatura | TRANSCRICAO | [09:44] Diego |
| ADR-006-QA-02 | docs/adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md | Questão em Aberto | redactPaths não cobrem campos de secret | CODIGO | src/shared/logger/index.ts |
| ADR-006-QA-03 | docs/adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md | Questão em Aberto | Nenhum usuário ligado a um cliente | CODIGO | prisma/schema.prisma |
| ADR-007 | docs/adrs/ADR-007-contrato-do-evento-payload-e-headers.md | Decisão | Payload enxuto em snapshot e headers padronizados | TRANSCRICAO | [09:43] Diego; [09:44] Diego; [09:52] Larissa |
| ADR-007-COD-01 | docs/adrs/ADR-007-contrato-do-evento-payload-e-headers.md | Contexto | Order tem orderNumber, customerId e totalCents | CODIGO | prisma/schema.prisma |
| ADR-007-ALT-01 | docs/adrs/ADR-007-contrato-do-evento-payload-e-headers.md | Alternativa Descartada | Guardar só order_id e renderizar no envio | TRANSCRICAO | [09:52] Larissa |
| ADR-007-ALT-02 | docs/adrs/ADR-007-contrato-do-evento-payload-e-headers.md | Alternativa Descartada | Incluir os itens do pedido no payload | TRANSCRICAO | [09:43] Diego |
| ADR-007-ALT-03 | docs/adrs/ADR-007-contrato-do-evento-payload-e-headers.md | Alternativa Descartada | Truncar payloads acima do limite | TRANSCRICAO | [09:23] Sofia |
| ADR-007-TO | docs/adrs/ADR-007-contrato-do-evento-payload-e-headers.md | Trade-off | Snapshot por evento e consulta extra por contrato estável | TRANSCRICAO | [09:44] Bruno; [09:52] Diego |
| ADR-007-QA-01 | docs/adrs/ADR-007-contrato-do-evento-payload-e-headers.md | Questão em Aberto | Lista de campos básicos do pedido não fechada | TRANSCRICAO | [09:43] Diego |
| ADR-007-QA-02 | docs/adrs/ADR-007-contrato-do-evento-payload-e-headers.md | Questão em Aberto | timestamp do payload: do evento ou do envio | TRANSCRICAO | [09:44] Diego |
| ADR-008 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo dos padrões existentes no módulo de webhooks | TRANSCRICAO | [09:30] Larissa; [09:29] Larissa; [09:27] Bruno |
| ADR-008-COD-01 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Contexto | Dependências ligadas à mão em buildControllers | CODIGO | src/app.ts |
| ADR-008-COD-02 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Contexto | Rotas montadas em buildApiRouter | CODIGO | src/routes/index.ts |
| ADR-008-COD-03 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Contexto | AppError com statusCode e errorCode | CODIGO | src/shared/errors/app-error.ts |
| ADR-008-COD-04 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Contexto | Subclasses de erro, algumas com código customizado | CODIGO | src/shared/errors/http-errors.ts |
| ADR-008-COD-05 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Contexto | errorMiddleware trata AppError, Zod e Prisma | CODIGO | src/middlewares/error.middleware.ts |
| ADR-008-COD-06 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Contexto | validate com Zod para body, query e params | CODIGO | src/middlewares/validate.middleware.ts |
| ADR-008-COD-07 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Contexto | authenticate e requireRole | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-008-COD-08 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Contexto | Logger Pino via createLogger | CODIGO | src/shared/logger/index.ts |
| ADR-008-COD-09 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Contexto | Paginação com paginated() | CODIGO | src/shared/http/response.ts |
| ADR-008-ALT-01 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Alternativa Descartada | Estrutura, logger e erros próprios do módulo | TRANSCRICAO | [09:29] Bruno |
| ADR-008-TO | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Trade-off | Adaptar padrões HTTP ao worker por consistência | TRANSCRICAO | [09:30] Larissa |
| ADR-008-QA-01 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Questão em Aberto | redactPaths não cobrem secrets | CODIGO | src/shared/logger/index.ts |
| ADR-008-QA-02 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Questão em Aberto | Faltam scripts worker e dev:worker | CODIGO | package.json |
| ADR-008-QA-03 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Questão em Aberto | Setup de testes limpa lista fixa de tabelas | CODIGO | tests/setup.ts |
| ADR-008-QA-04 | docs/adrs/ADR-008-reuso-dos-padroes-do-projeto.md | Questão em Aberto | Isolamento por cliente e customer_id no body ou path | TRANSCRICAO | [09:32] Larissa |
| FDD-CONTRA-01 | docs/FDD.md | Contradição | Estoque só debitado em PENDING → PAID | CODIGO | src/modules/orders/order.status.ts |
| FDD-CONTRA-02 | docs/FDD.md | Contradição | Erro do Zod sempre vira VALIDATION_ERROR | CODIGO | src/shared/errors/http-errors.ts |
| FDD-OBJ-01 | docs/FDD.md | Objetivo | Entrega em até 2 s mais o envio após o commit | TRANSCRICAO | [09:09] Diego; [09:10] Larissa |
| FDD-OBJ-02 | docs/FDD.md | Objetivo | Commit grava a outbox; rollback não grava | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| FDD-OBJ-03 | docs/FDD.md | Objetivo | Mesmo pedido e endpoint entregues na ordem de criação | TRANSCRICAO | [09:12] Diego |
| FDD-OBJ-04 | docs/FDD.md | Objetivo | Retry conforme a seção 7 e DLQ ao esgotar | TRANSCRICAO | [09:17] Larissa |
| FDD-OBJ-05 | docs/FDD.md | Objetivo | 100% dos envios com X-Signature válido | TRANSCRICAO | [09:20] Sofia |
| FDD-OBJ-06 | docs/FDD.md | Objetivo | X-Event-Id estável entre retries e replay | TRANSCRICAO | [09:25] Diego |
| FDD-OBJ-07 | docs/FDD.md | Objetivo | Replay só por ADMIN, registrando quem e quando | TRANSCRICAO | [09:36] Larissa; [09:36] Sofia |
| FDD-ESC-01 | docs/FDD.md | Decisão | Módulo webhooks, publishWebhookEvent e src/worker.ts | TRANSCRICAO | [09:27] Bruno; [09:41] Bruno; [09:11] Larissa |
| FDD-ESC-02 | docs/FDD.md | Proposta | Só order.status_changed; criar pedido não emite evento (proposto) | TRANSCRICAO | [09:43] Diego |
| FDD-ESC-03 | docs/FDD.md | Fora de Escopo | Email de falha fora, próxima fase | TRANSCRICAO | [09:37] Larissa |
| FDD-ESC-04 | docs/FDD.md | Fora de Escopo | Rate limiting de saída fora | TRANSCRICAO | [09:39] Diego |
| FDD-ESC-05 | docs/FDD.md | Fora de Escopo | Dashboard e arquivamento fora | TRANSCRICAO | [09:40] Larissa; [09:08] Diego |
| FDD-ESC-06 | docs/FDD.md | Fora de Escopo | Vários workers, CRUD por role e isolamento adiados | TRANSCRICAO | [09:13] Diego; [09:37] Sofia |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Criação do evento na outbox dentro da transação | TRANSCRICAO | [09:41] Bruno; [09:34] Bruno; [09:40] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Worker lê lotes a cada 2 s e envia assinado | TRANSCRICAO | [09:09] Diego; [09:08] Diego |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Retry com estados PENDING, PROCESSING, FAILED, DELIVERED | TRANSCRICAO | [09:08] Diego; [09:17] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | DLQ e replay com o mesmo event_id | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /webhooks cria o webhook e devolve a secret | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /webhooks?customerId= lista sem a secret | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Proposta | GET /webhooks/:id no padrão dos outros módulos (proposto) | CODIGO | src/modules/orders/order.routes.ts |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | PATCH /webhooks/:id altera filtro para eventos futuros | TRANSCRICAO | [09:33] Bruno; [09:34] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | DELETE /webhooks/:id remove o webhook | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | POST /webhooks/:id/rotate-secret com carência de 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | GET /webhooks/:id/deliveries com até 100 por página | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay só ADMIN | TRANSCRICAO | [09:35] Diego; [09:36] Larissa |
| FDD-CONTRATO-09 | docs/FDD.md | Proposta | GET /admin/webhooks/dead-letter para achar o id (proposto) | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-10 | docs/FDD.md | Contrato | Envio ao cliente: headers X-* e corpo em snake_case | TRANSCRICAO | [09:43] Diego; [09:44] Diego; [09:44] Sofia |
| FDD-DADOS-01 | docs/FDD.md | Contrato | Tabela webhook_endpoints: url, secret, customer_id, events, active | TRANSCRICAO | [09:21] Bruno; [09:21] Sofia; [09:33] Bruno |
| FDD-DADOS-02 | docs/FDD.md | Contrato | Tabela webhook_outbox com id UUID e payload snapshot | TRANSCRICAO | [09:06] Diego; [09:51] Larissa; [09:52] Diego |
| FDD-DADOS-03 | docs/FDD.md | Contrato | Tabela webhook_dead_letter com payload, motivo e auditoria | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| FDD-DADOS-04 | docs/FDD.md | Proposta | Tabela webhook_deliveries para o histórico (proposto) | TRANSCRICAO | [09:34] Marcos |
| FDD-ERR-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND: webhook inexistente | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL: host privado ou loopback | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-03 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED: secret indecifrável no worker | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-04 | docs/FDD.md | Proposta | WEBHOOK_CUSTOMER_NOT_FOUND (proposto) | TRANSCRICAO | [09:32] Larissa |
| FDD-ERR-05 | docs/FDD.md | Proposta | WEBHOOK_INVALID_EVENT_FILTER para events duplicados (proposto) | TRANSCRICAO | [09:33] Marcos |
| FDD-ERR-06 | docs/FDD.md | Proposta | WEBHOOK_DEAD_LETTER_NOT_FOUND (proposto) | TRANSCRICAO | [09:35] Diego |
| FDD-ERR-07 | docs/FDD.md | Proposta | WEBHOOK_ALREADY_REPLAYED para replay repetido (proposto) | TRANSCRICAO | [09:18] Diego |
| FDD-ERR-08 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE acima de 64 KB (tratamento proposto) | TRANSCRICAO | [09:24] Larissa |
| FDD-ERR-09 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT sem resposta em 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-ERR-10 | docs/FDD.md | Proposta | WEBHOOK_DELIVERY_HTTP_ERROR para resposta não-2xx (proposto) | TRANSCRICAO | [09:15] Diego |
| FDD-ERR-11 | docs/FDD.md | Proposta | WEBHOOK_DELIVERY_NETWORK_ERROR para DNS, conexão ou TLS (proposto) | TRANSCRICAO | [09:15] Diego |
| FDD-RES-01 | docs/FDD.md | Requisito Não Funcional | Polling a cada 2000 ms | TRANSCRICAO | [09:09] Diego |
| FDD-RES-02 | docs/FDD.md | Proposta | Lote de 10 eventos (proposto) | TRANSCRICAO | [09:08] Diego |
| FDD-RES-03 | docs/FDD.md | Requisito Não Funcional | Timeout HTTP de 10 s | TRANSCRICAO | [09:42] Sofia |
| FDD-RES-04 | docs/FDD.md | Proposta | 1 envio mais 5 retries (proposto) | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-05 | docs/FDD.md | Requisito Não Funcional | Backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-RES-06 | docs/FDD.md | Proposta | Lease de 60 s em PROCESSING (proposto) | TRANSCRICAO | [09:08] Diego |
| FDD-RES-07 | docs/FDD.md | Proposta | Worker único garantido por GET_LOCK (proposto) | TRANSCRICAO | [09:12] Diego |
| FDD-RES-08 | docs/FDD.md | Requisito Não Funcional | Payload máximo de 64 KB | TRANSCRICAO | [09:24] Diego |
| FDD-OBS-01 | docs/FDD.md | Proposta | Contadores de entregas com sucesso e falha (proposto) | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-02 | docs/FDD.md | Proposta | Contador de eventos enviados à DLQ (proposto) | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-03 | docs/FDD.md | Proposta | Gauge da idade do pendente mais antigo (proposto) | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-04 | docs/FDD.md | Proposta | Gauge de itens abertos na DLQ (proposto) | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-05 | docs/FDD.md | Proposta | Log de entrega com eventId, webhookId e attempt (proposto) | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-06 | docs/FDD.md | Proposta | Log de erro ao mandar evento à DLQ (proposto) | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-07 | docs/FDD.md | Observabilidade | Log de replay com quem o fez | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-08 | docs/FDD.md | Proposta | Correlação por identificadores, sem tracing distribuído (proposto) | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-09 | docs/FDD.md | Proposta | X-Request-Id da mudança gravado na outbox (proposto) | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-10 | docs/FDD.md | Observabilidade | event_id liga outbox, entregas, DLQ, logs e X-Event-Id | TRANSCRICAO | [09:25] Diego |
| FDD-DEP-01 | docs/FDD.md | Restrição | Nenhuma biblioteca nova | TRANSCRICAO | [09:29] Bruno |
| FDD-DEP-02 | docs/FDD.md | Dependência | Migração Prisma com 4 tabelas e 1 enum | CODIGO | prisma/schema.prisma |
| FDD-DEP-03 | docs/FDD.md | Dependência | Variáveis de ambiente de polling, lote e timeout | CODIGO | src/config/env.ts |
| FDD-DEP-04 | docs/FDD.md | Proposta | WEBHOOK_SECRET_ENCRYPTION_KEY para cifrar a secret (proposto) | TRANSCRICAO | [09:21] Sofia |
| FDD-DEP-05 | docs/FDD.md | Restrição | Contrato de PATCH /orders/:id/status inalterado | TRANSCRICAO | [09:40] Bruno |
| FDD-DEP-06 | docs/FDD.md | Dependência | Processo novo com npm run worker | TRANSCRICAO | [09:11] Larissa |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus chama publishWebhookEvent dentro da transação | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Proposta | Controller de pedidos repassa o request id (proposto) | CODIGO | src/modules/orders/order.controller.ts |
| FDD-INT-03 | docs/FDD.md | Integração | Reusar BadRequestError e ConflictError; subclasses 404 novas | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INT-04 | docs/FDD.md | Integração | requireRole('ADMIN') nas rotas admin | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração | validate reaproveitado com webhook.schemas.ts | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | errorMiddleware sem mudança; worker com try/catch próprio | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-07 | docs/FDD.md | Integração | buildControllers instancia o módulo de webhooks | CODIGO | src/app.ts |
| FDD-INT-08 | docs/FDD.md | Integração | Router monta /webhooks e /admin/webhooks | CODIGO | src/routes/index.ts |
| FDD-INT-09 | docs/FDD.md | Integração | src/worker.ts no molde do server.ts | CODIGO | src/server.ts |
| FDD-INT-10 | docs/FDD.md | Integração | Worker com Prisma próprio e variáveis novas | CODIGO | src/config/database.ts; src/config/env.ts |
| FDD-INT-11 | docs/FDD.md | Integração | Redact de secret e logger filho para o worker | CODIGO | src/shared/logger/index.ts |
| FDD-INT-12 | docs/FDD.md | Integração | Quatro modelos novos no esquema Prisma | CODIGO | prisma/schema.prisma |
| FDD-INT-13 | docs/FDD.md | Integração | Setup de testes limpa as tabelas novas | CODIGO | tests/setup.ts |
| FDD-INT-14 | docs/FDD.md | Integração | Scripts worker e dev:worker | CODIGO | package.json |
| FDD-CA-01 | docs/FDD.md | Critério de Aceite | Uma linha PENDING por endpoint interessado; nenhuma sem interessado | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-02 | docs/FDD.md | Critério de Aceite | Falha no publisher mantém status e histórico | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-03 | docs/FDD.md | Critério de Aceite | Receptor recebe em até 2 s mais o envio | TRANSCRICAO | [09:10] Larissa |
| FDD-CA-04 | docs/FDD.md | Critério de Aceite | X-Signature igual a HMAC-SHA256 da secret sobre o corpo | TRANSCRICAO | [09:22] Sofia |
| FDD-CA-05 | docs/FDD.md | Critério de Aceite | X-Event-Id igual em retries e replay | TRANSCRICAO | [09:25] Diego |
| FDD-CA-06 | docs/FDD.md | Critério de Aceite | Cronograma de retry seguido e DLQ ao esgotar | TRANSCRICAO | [09:17] Larissa |
| FDD-CA-07 | docs/FDD.md | Critério de Aceite | Evento posterior espera o anterior FAILED do mesmo pedido | TRANSCRICAO | [09:12] Diego |
| FDD-CA-08 | docs/FDD.md | Critério de Aceite | Replay recusado para OPERATOR e auditado para ADMIN | TRANSCRICAO | [09:36] Larissa |
| FDD-CA-09 | docs/FDD.md | Critério de Aceite | URL http recusada; host loopback recusado | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-10 | docs/FDD.md | Critério de Aceite | Secret nunca aparece em GET nem em log | TRANSCRICAO | [09:22] Diego |
| FDD-CA-11 | docs/FDD.md | Critério de Aceite | Payload acima de 64 KB vai para DLQ e status muda | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-12 | docs/FDD.md | Critério de Aceite | Segundo worker sem lock encerra sem processar | TRANSCRICAO | [09:12] Diego |
| FDD-RISK-01 | docs/FDD.md | Risco | Retry longo trava o pedido | TRANSCRICAO | [09:13] Larissa; [09:17] Diego |
| FDD-RISK-02 | docs/FDD.md | Risco | Prazo curto | TRANSCRICAO | [09:45] Marcos; [09:47] Larissa |
| FDD-RISK-03 | docs/FDD.md | Risco | Escalada para ADMIN pelo registro público | CODIGO | src/modules/auth/auth.schemas.ts |
| FDD-RISK-04 | docs/FDD.md | Risco | Cliente vê webhooks de outro | TRANSCRICAO | [09:37] Sofia |
| FDD-RISK-05 | docs/FDD.md | Risco | Timestamp não assinado | TRANSCRICAO | [09:44] Diego |
| FDD-RISK-06 | docs/FDD.md | Proposta | Perda da chave de cifra das secrets (proposto) | TRANSCRICAO | [09:21] Sofia |
| FDD-RISK-07 | docs/FDD.md | Risco | DNS rebinding contorna a exigência de https | TRANSCRICAO | [09:23] Sofia |
| FDD-RISK-08 | docs/FDD.md | Risco | Tabelas crescem sem limite | TRANSCRICAO | [09:08] Diego |

---

## 3. Itens "(proposto)"

Entram com o Tipo `Proposta`. A localização é a fala ou o arquivo que motiva a proposta.

| ID | Proposta | Motivação (localização) |
|---|---|---|
| PRD-OBJ-04 | 3 de 3 clientes solicitantes integrados (proposto) | [09:00] Marcos |
| PRD-OBJ-06 | Redução do polling dos clientes sobre linha de base (proposto) | [09:00] Marcos |
| PRD-DEP-07 | Listagem da DLQ para o ADMIN achar o evento (proposto) | [09:35] Diego |
| FDD-ESC-02 | Só order.status_changed; criar pedido não emite evento (proposto) | [09:43] Diego |
| FDD-CONTRATO-03 | GET /webhooks/:id no padrão dos outros módulos (proposto) | src/modules/orders/order.routes.ts |
| FDD-CONTRATO-09 | GET /admin/webhooks/dead-letter para achar o id (proposto) | [09:35] Diego |
| FDD-DADOS-04 | Tabela webhook_deliveries para o histórico (proposto) | [09:34] Marcos |
| FDD-ERR-04 | WEBHOOK_CUSTOMER_NOT_FOUND (proposto) | [09:32] Larissa |
| FDD-ERR-05 | WEBHOOK_INVALID_EVENT_FILTER para events duplicados (proposto) | [09:33] Marcos |
| FDD-ERR-06 | WEBHOOK_DEAD_LETTER_NOT_FOUND (proposto) | [09:35] Diego |
| FDD-ERR-07 | WEBHOOK_ALREADY_REPLAYED para replay repetido (proposto) | [09:18] Diego |
| FDD-ERR-10 | WEBHOOK_DELIVERY_HTTP_ERROR para resposta não-2xx (proposto) | [09:15] Diego |
| FDD-ERR-11 | WEBHOOK_DELIVERY_NETWORK_ERROR para DNS, conexão ou TLS (proposto) | [09:15] Diego |
| FDD-RES-02 | Lote de 10 eventos (proposto) | [09:08] Diego |
| FDD-RES-04 | 1 envio mais 5 retries (proposto) | [09:17] Larissa |
| FDD-RES-06 | Lease de 60 s em PROCESSING (proposto) | [09:08] Diego |
| FDD-RES-07 | Worker único garantido por GET_LOCK (proposto) | [09:12] Diego |
| FDD-OBS-01 | Contadores de entregas com sucesso e falha (proposto) | src/shared/logger/index.ts |
| FDD-OBS-02 | Contador de eventos enviados à DLQ (proposto) | src/shared/logger/index.ts |
| FDD-OBS-03 | Gauge da idade do pendente mais antigo (proposto) | src/shared/logger/index.ts |
| FDD-OBS-04 | Gauge de itens abertos na DLQ (proposto) | src/shared/logger/index.ts |
| FDD-OBS-05 | Log de entrega com eventId, webhookId e attempt (proposto) | src/shared/logger/index.ts |
| FDD-OBS-06 | Log de erro ao mandar evento à DLQ (proposto) | src/shared/logger/index.ts |
| FDD-OBS-08 | Correlação por identificadores, sem tracing distribuído (proposto) | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-09 | X-Request-Id da mudança gravado na outbox (proposto) | src/middlewares/request-logger.middleware.ts |
| FDD-DEP-04 | WEBHOOK_SECRET_ENCRYPTION_KEY para cifrar a secret (proposto) | [09:21] Sofia |
| FDD-INT-02 | Controller de pedidos repassa o request id (proposto) | src/modules/orders/order.controller.ts |
| FDD-RISK-06 | Perda da chave de cifra das secrets (proposto) | [09:21] Sofia |

Dois itens têm só o tratamento proposto e mantêm o Tipo original, com a nota no resumo: FDD-ERR-08 (código citado na reunião, tratamento na DLQ proposto) e FDD-CA-11 (critério que testa esse tratamento).

---

## 4. Problemas encontrados (todos corrigidos após a revisão)

| Problema | Onde | Correção aplicada |
|---|---|---|
| `[09:45] Sofia` não existe no `TRANSCRICAO.md`; a fala do `X-Webhook-Id` é de 09:44. O erro veio do resumo, que agrupa `[09:44–09:45] Sofia, Diego` | `docs/PRD.md` (seção 3); `docs/FDD.md` (FDD-CONTRATO-10) | Trocado por `[09:44] Sofia` nos dois |
| FDD-RISK-06 com origem "Este FDD", sem fonte | `docs/FDD.md` (seção 12) | Marcado "(proposto)" e ligado à cifra da secret (seção 9); entra como `Proposta` motivada por `[09:21] Sofia` |
| Métricas, eventos de log e `request_id` sem marca de proposta e sem origem na reunião (FDD-OBS-01 a 06 e 09) | `docs/FDD.md` (seção 8) | Marcados "(proposto)"; entram como `Proposta`, apontando para o código em que se apoiam |
| Lista de Tipos sem "Contexto" e "Observabilidade" | `docs/prompts/tracker/tracker.md` | Prompt na 1.1.0 com os dois Tipos; contexto do RFC, `ADR-NNN-COD-NN`, FDD-OBS-07 e 10 reclassificados |

**Caminhos de código:** todos existem, exceto os arquivos **a criar** que o FDD e os ADRs propõem (`src/worker.ts`, `src/modules/webhooks/webhook.errors.ts`, `src/modules/webhooks/webhook.worker.ts`), que não entram como origem.

**Divergências que permanecem (não são erro):**
- **64 KB:** a reunião e o PRD (PRD-NFR-10) dizem "erro em vez de truncar"; o FDD propõe mandar à DLQ sem reverter o status (FDD-FLUXO-01, FDD-CA-11), marcado como proposto. O RFC trata como risco em aberto (RFC-RISK-06).
- **RFC-RISK-01:** a mitigação diz "fechar RFC-QA-06 antes do FDD", mas o FDD só propõe um default (FDD-FLUXO-02). A questão continua aberta.

**FDD-RISK-07** (DNS rebinding): a origem no FDD é "lacuna do diagnóstico"; no Tracker aponta para a regra de https que a lacuna questiona (`[09:23] Sofia`).

---

## 5. Projeção dos critérios

| Critério | Meta do enunciado | Meta do prompt | Projeção |
|---|---|---|---|
| Cobertura | ≥ 80% | ≥ 95% | **287/287 = 100.0%** |
| Linhas com Fonte = TRANSCRICAO | ≥ 70% | ≥ 70% | **223/287 = 77.7%** |
| Linhas com Fonte = CODIGO | ≥ 5 | ≥ 10 | **64** |

Cobertura de 100% em todos os documentos. Nenhuma fonte foi trocada para bater percentual.
