# PRD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Dono de produto** | Marcos (Product Manager) ([09:00] Marcos) |
| **Status** | Em revisão |
| **Data** | 2026-12-20 |
| **Stakeholders** | Larissa (Tech Lead); Marcos (Product Manager); Bruno (Engenheiro Pleno, Pedidos); Diego (Engenheiro Sênior, Plataforma); Sofia (Engenheira de Segurança) |
| **Documentos relacionados** | [RFC](./RFC.md), [FDD](./FDD.md), [ADR-001](./adrs/ADR-001-outbox-no-mysql.md), [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md), [ADR-003](./adrs/ADR-003-worker-unico-e-ordem-por-pedido.md), [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md), [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md), [ADR-007](./adrs/ADR-007-contrato-do-evento-payload-e-headers.md), [ADR-008](./adrs/ADR-008-reuso-dos-padroes-do-projeto.md) |

> Itens marcados "(proposto)" não foram decididos na reunião e precisam de validação.

## 1. Resumo e contexto da feature

A plataforma passa a avisar os clientes B2B, por webhook de saída, quando o status de um pedido deles muda ([09:00] Marcos, [09:03] Sofia). Três clientes pediram a notificação formalmente ([09:00] Marcos). O cliente escolhe os status que quer receber, valida a origem de cada aviso e consulta o histórico de entregas. Eventos não entregues ficam guardados para reprocessamento.

## 2. Problema e motivação

- **Situação atual:** os clientes fazem polling em `GET /orders` para descobrir mudanças de status ([09:00] Marcos).
- **Dor:** a integração fica "lenta e cara" para o cliente ([09:00] Marcos).
- **Expectativa:** para esses clientes, "qualquer coisa abaixo de 10 segundos já é tempo real" ([09:02] Marcos).
- **Impacto de não fazer:** a Atlas sinalizou que pode migrar para o concorrente se a entrega não sair até o fim do trimestre ([09:00] Marcos).

## 3. Público-alvo e cenários de uso

| Público | Necessidade | Cenário de uso | Origem |
|---|---|---|---|
| Clientes B2B integradores | Saber da mudança de status sem polling | Recebem o aviso só dos status que escolheram | [09:00], [09:33] Marcos |
| Desenvolvedores dos clientes | Confiar no aviso e tratar repetições | Validam a assinatura, deduplicam pelo id do evento e identificam qual cadastro recebeu | [09:19] Sofia, [09:25] Diego, [09:45] Sofia |
| Usuários autenticados da plataforma | Configurar webhooks pela API | Mantêm webhooks, rotacionam a secret e consultam entregas | [09:32] Marcos, [09:33] Bruno, [09:34] Marcos |
| Administradores (ADMIN) | Recuperar eventos não entregues | Reprocessam um evento da DLQ, com registro de quem fez | [09:18] Diego, [09:36] Larissa, Sofia |
| Segurança | Aprovar assinatura e secrets antes do deploy | Revisa o código de HMAC e de geração de secret | [09:46] Sofia |
| Produto (portal de desenvolvedor) | Orientar a integração dos clientes | Documenta a integração e a deduplicação em destaque | [09:26], [09:40] Marcos |

## 4. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta | Origem |
|---|---|---|---|---|
| PRD-OBJ-01 | Entrega em "tempo real" | Da mudança de status à resposta 2xx, nos logs de entrega | **< 10 s** sem retry | [09:02] Marcos; polling de 2 s em [09:10] Larissa |
| PRD-OBJ-02 | Nenhum evento perdido | Mudanças de status com webhook interessado sem evento registrado | **0** | [09:40] Bruno |
| PRD-OBJ-03 | Tolerar o cliente fora do ar | Janela coberta pelas tentativas antes da DLQ | **≈ 15 h** | [09:17] Diego, Larissa |
| PRD-OBJ-04 | Adoção pelos clientes que pediram | Solicitantes com webhook ativo recebendo entregas | **3 de 3** (proposto) | Número em [09:00] Marcos |
| PRD-OBJ-05 | Entrega no prazo estimado | Sprints até o deploy, com revisão de segurança concluída | **3 sprints**, revisão de **≥ 2 dias úteis** | [09:47] Larissa, [09:46] Sofia |
| PRD-OBJ-06 | Menos polling dos clientes | Chamadas a `GET /orders` dos integrados, antes e depois | Redução sobre a linha de base (proposto) | Motivação em [09:00] Marcos |

## 5. Escopo

### Incluso
- Notificação filtrada por webhook (PRD-FR-01, PRD-FR-07).
- Configuração pela API e histórico de entregas (PRD-FR-02 a PRD-FR-06, PRD-FR-08, PRD-FR-09).
- Evento assinado, identificável e enxuto (PRD-FR-10 a PRD-FR-13).
- Retry, DLQ e replay auditado (PRD-FR-14 a PRD-FR-16).
- Documentação no portal de desenvolvedor ([09:26], [09:40] Marcos).

### Fora de escopo
| ID | Item | Situação | Motivo | Origem |
|---|---|---|---|---|
| PRD-OOS-01 | Email ao cliente quando o webhook falha | Adiado (próxima fase) | Medir o impacto primeiro | [09:37] Larissa, [09:38] Marcos |
| PRD-OOS-02 | Rate limiting de saída | Adiado ("observar e decidir depois") | Só se virar problema | [09:38–09:39] Diego, Larissa |
| PRD-OOS-03 | Dashboard visual para o cliente | Descartado nesta feature | "Só endpoints"; projeto separado do frontend | [09:39–09:40] Marcos, Larissa |
| PRD-OOS-04 | Arquivamento de entregas antigas | Fora do escopo | Não faz parte da feature | [09:08] Diego |
| PRD-OOS-05 | Vários workers em paralelo | Adiado | "Problema do futuro" | [09:13] Diego |
| PRD-OOS-06 | Entrega exactly-once | Descartado | Exigiria coordenação dos dois lados | [09:25] Diego |
| PRD-OOS-07 | Restringir a configuração por role | Adiado | "Mais pra frente a gente pode endurecer" | [09:36–09:37] Marcos, Sofia |

## 6. Requisitos funcionais

| ID | Requisito | Prioridade | Origem | Detalhe técnico |
|---|---|---|---|---|
| PRD-FR-01 | O sistema notifica o cliente quando o status de um pedido dele muda | Must | [09:00], [09:02] Marcos | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md), FDD-FLUXO-01 |
| PRD-FR-02 | O usuário cadastra um webhook com URL e a lista de status que quer receber | Must | [09:31] Marcos | FDD-CONTRATO-01 |
| PRD-FR-03 | A plataforma gera a secret do webhook e a devolve na criação | Must | [09:31] Marcos, [09:21] Sofia | [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md) |
| PRD-FR-04 | O usuário edita um webhook | Must | [09:33] Bruno | FDD-CONTRATO-04 |
| PRD-FR-05 | O usuário remove um webhook | Must | [09:33] Bruno | FDD-CONTRATO-05 |
| PRD-FR-06 | O usuário lista os webhooks de um cliente | Must | [09:33] Bruno | FDD-CONTRATO-02 |
| PRD-FR-07 | Cada webhook recebe só os status escolhidos; sem interessado, nada é enviado | Must | [09:33] Marcos, [09:34] Bruno, Diego | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| PRD-FR-08 | O usuário rotaciona a secret pela API, e a anterior vale por mais 24 h | Must | [09:21] Sofia | [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md), FDD-CONTRATO-06 |
| PRD-FR-09 | O usuário consulta as últimas 100 entregas de um webhook: sucesso ou falha, payload, resposta e tempo | Must | [09:34] Marcos | FDD-CONTRATO-07 |
| PRD-FR-10 | Cada envio é assinado com HMAC-SHA256 para o cliente validar origem e integridade | Must | [09:19–09:22] Sofia | [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md) |
| PRD-FR-11 | Cada evento tem um id único, igual em todos os reenvios, para deduplicação | Must | [09:25] Diego, [09:26] Larissa | [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| PRD-FR-12 | Cada envio informa qual webhook o recebeu | Should | [09:44–09:45] Sofia, Diego | [ADR-007](./adrs/ADR-007-contrato-do-evento-payload-e-headers.md) |
| PRD-FR-13 | O evento traz um retrato enxuto do pedido no momento da mudança, sem os itens | Must | [09:43] Diego, [09:52] Larissa | [ADR-007](./adrs/ADR-007-contrato-do-evento-payload-e-headers.md), FDD-CONTRATO-10 |
| PRD-FR-14 | Entregas com falha são retentadas em 5 tentativas: 1m, 5m, 30m, 2h, 12h | Must | [09:17] Diego, Larissa | [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md), FDD-FLUXO-03 |
| PRD-FR-15 | Eventos que esgotam as tentativas ficam numa DLQ com payload, motivo e horário | Must | [09:17–09:18] Larissa, Diego | [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md), FDD-FLUXO-04 |
| PRD-FR-16 | Um ADMIN reprocessa um evento da DLQ, e fica registrado quem fez | Must | [09:18] Diego, [09:35–09:36] Larissa, Sofia | FDD-CONTRATO-08 |

## 7. Requisitos não funcionais

| ID | Categoria | Requisito | Meta | Origem |
|---|---|---|---|---|
| PRD-NFR-01 | Desempenho | Intervalo de leitura dos eventos pendentes | 2 s | [09:10] Larissa, Marcos |
| PRD-NFR-02 | Confiabilidade | Mudança de status e registro do evento acontecem juntos ou não acontecem | Atômico | [09:40] Bruno, [09:41] Diego |
| PRD-NFR-03 | Confiabilidade | Garantia de entrega at-least-once | — | [09:24] Diego, [09:26] Larissa |
| PRD-NFR-04 | Confiabilidade | Ordem garantida só por pedido, com um único worker | Sem ordem global | [09:12] Diego, [09:13] Larissa |
| PRD-NFR-05 | Confiabilidade | Tempo máximo de resposta do cliente; acima disso, conta como falha | 10 s | [09:42] Sofia, Diego |
| PRD-NFR-06 | Confiabilidade | O envio não depende do processo da API | Processo separado | [09:11] Diego |
| PRD-NFR-07 | Segurança | URL do webhook só https | — | [09:23] Sofia |
| PRD-NFR-08 | Segurança | Uma secret por webhook, nunca global | — | [09:21] Sofia |
| PRD-NFR-09 | Segurança | Replay da DLQ só por ADMIN; configuração aberta a autenticados "por enquanto" | — | [09:36] Larissa, [09:37] Sofia |
| PRD-NFR-10 | Capacidade | Evento acima do limite gera erro em vez de ser truncado | 64 KB | [09:23] Sofia, [09:24] Diego, Larissa |
| PRD-NFR-11 | Operação | Sem infraestrutura nova, reaproveitando os padrões do projeto | — | [09:07] Diego, [09:30] Larissa |

## 8. Decisões e trade-offs principais

| ID | Decisão | Ganho para o produto | Custo aceito | ADR |
|---|---|---|---|---|
| PRD-DEC-01 | Evento registrado junto com a mudança de status | Nenhum aviso se perde | Falha no registro impede a mudança | [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) |
| PRD-DEC-02 | Envio por worker separado, a cada 2 s | Entrega isolada da API, sem infra nova | Até 2 s de espera | [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) |
| PRD-DEC-03 | Um único worker, ordem só por pedido | Simplicidade | Sem ordem global; vazão limitada | [ADR-003](./adrs/ADR-003-worker-unico-e-ordem-por-pedido.md) |
| PRD-DEC-04 | Retry de ≈ 15 h e DLQ com replay manual | Cobre indisponibilidades longas | Aviso pode chegar horas depois | [ADR-004](./adrs/ADR-004-retry-com-backoff-e-dlq.md) |
| PRD-DEC-05 | At-least-once com id do evento | Entrega simples e robusta | O cliente deduplica | [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| PRD-DEC-06 | HMAC com secret por webhook e rotação | Vazamento afeta um só webhook | Gestão de secrets por cliente | [ADR-006](./adrs/ADR-006-hmac-sha256-com-secret-por-endpoint.md) |
| PRD-DEC-07 | Evento enxuto, retrato do momento | Contrato estável e fiel ao momento | Itens exigem consulta extra | [ADR-007](./adrs/ADR-007-contrato-do-evento-payload-e-headers.md) |

## 9. Dependências

| ID | Dependência | Tipo | Impacto se faltar | Origem |
|---|---|---|---|---|
| PRD-DEP-01 | Revisão de segurança (HMAC e secret), ≥ 2 dias úteis, agendada antes do deploy | Interna | Sem deploy | [09:46], [09:49] Sofia |
| PRD-DEP-02 | Portal de desenvolvedor com at-least-once em destaque | Interna | Clientes integram errado | [09:26], [09:40] Marcos |
| PRD-DEP-03 | Confirmação do prazo com a Atlas | Interna | Meta de prazo indefinida | [09:47] Marcos |
| PRD-DEP-04 | Mudança no fluxo de status do time de Pedidos | Interna | Nenhum evento nasce | [09:40] Bruno; FDD-INT-01 |
| PRD-DEP-05 | Novo processo de envio para operar | Interna | Nenhum aviso sai | [09:11] Diego, Larissa |
| PRD-DEP-06 | Corrigir o registro público que aceita o papel ADMIN | Interna | A restrição do replay não protege | `src/modules/auth/auth.schemas.ts:7`; RFC-RISK-03 |
| PRD-DEP-07 | Listagem da DLQ para o ADMIN achar o evento | Interna | Replay inviável na prática | FDD-CONTRATO-09 (proposto) |
| PRD-DEP-08 | Cliente expõe endpoint https, valida a assinatura e deduplica | Externa | Avisos rejeitados ou duplicados | [09:23] Sofia, [09:25] Diego |

## 10. Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação | Origem |
|---|---|---|---|---|---|
| PRD-RISK-01 | Perder a Atlas para o concorrente por atraso | Média | Alto | Confirmar a data (PRD-DEP-03) | [09:00] Marcos |
| PRD-RISK-02 | Prazo pedido incompatível com a estimativa | Alta | Alto | Ver RFC-RISK-02 | RFC-RISK-02 |
| PRD-RISK-03 | Cliente que não deduplica processa o mesmo aviso duas vezes | Média | Médio | Destaque no portal (PRD-DEP-02) | [09:25] Sofia; ADR-005 |
| PRD-RISK-04 | Eventos parados na DLQ sem ninguém perceber (email adiado) | Média | Médio | Alertas de DLQ do FDD (seção 8) | ADR-004; [09:37] Larissa |
| PRD-RISK-05 | Evento em retry atrasa os seguintes do mesmo pedido | Média | Alto | Ver RFC-RISK-01 | RFC-RISK-01 |
| PRD-RISK-06 | Qualquer pessoa obtém o papel ADMIN | Alta | Alto | PRD-DEP-06 antes do deploy | RFC-RISK-03 |
| PRD-RISK-07 | Um cliente vê ou altera webhooks de outro | Alta | Alto | Não expor a configuração a clientes antes de RFC-QA-08 | RFC-RISK-04 |

## 11. Critérios de aceitação

| ID | Critério (Dado / Quando / Então) | Cobre | Verificação técnica |
|---|---|---|---|
| PRD-CA-01 | Dado um webhook que quer o status novo, quando o pedido muda, então o cliente recebe o aviso em menos de 10 s | PRD-FR-01, PRD-OBJ-01 | FDD-CA-03 |
| PRD-CA-02 | Dado nenhum webhook interessado no status, quando o pedido muda, então nada é enviado | PRD-FR-07 | FDD-CA-01 |
| PRD-CA-03 | Dado um cadastro com URL https e status escolhidos, quando criado, então a resposta traz a secret | PRD-FR-02, PRD-FR-03 | FDD-CA-09, FDD-CA-10 |
| PRD-CA-04 | Dado um webhook, quando editado ou removido, então a mudança vale para os próximos eventos; a listagem o mostra | PRD-FR-04 a PRD-FR-06 | FDD-CONTRATO-02, 04, 05 |
| PRD-CA-05 | Dada uma rotação, quando o cliente valida com a secret anterior dentro de 24 h, então a validação passa | PRD-FR-08 | FDD-CONTRATO-06 |
| PRD-CA-06 | Dado um webhook com entregas, quando consultado o histórico, então mostra até 100 tentativas | PRD-FR-09 | FDD-CONTRATO-07 |
| PRD-CA-07 | Dado um aviso recebido, quando o cliente recalcula o HMAC com sua secret, então a assinatura confere | PRD-FR-10 | FDD-CA-04 |
| PRD-CA-08 | Dado um reenvio do mesmo evento, quando chega ao cliente, então o id do evento é o mesmo | PRD-FR-11 | FDD-CA-05 |
| PRD-CA-09 | Dado um aviso, quando o cliente o lê, então vê o webhook de destino e o retrato do pedido, sem itens | PRD-FR-12, PRD-FR-13 | FDD-CONTRATO-10 |
| PRD-CA-10 | Dado um cliente fora do ar, quando as tentativas se esgotam, então o evento vai para a DLQ com o motivo | PRD-FR-14, PRD-FR-15 | FDD-CA-06 |
| PRD-CA-11 | Dado um evento na DLQ, quando um ADMIN o reprocessa, então ele é reenviado e o autor registrado; outro papel é recusado | PRD-FR-16 | FDD-CA-08 |
| PRD-CA-12 | Dada uma falha ao registrar o evento, quando o status muda, então a mudança não é efetivada | PRD-NFR-02, PRD-OBJ-02 | FDD-CA-02 |

## 12. Estratégia de testes e validação

- **Testes automatizados:** FDD-CA-01 a FDD-CA-12 ([FDD](./FDD.md), seção 11).
- **Ponta a ponta:** testes de ponta a ponta previstos na estimativa ([09:46] Larissa).
- **Revisão de segurança:** PRD-DEP-01 ([09:46] Sofia).
- **Revisão do design:** sessão com Bruno e Diego antes de começar a codar ([09:50] Larissa).
- **Validação com os clientes:** acompanhar a integração dos três solicitantes, para PRD-OBJ-04 (proposto).
- **Métricas:** logs e alertas do FDD (seção 8), para PRD-OBJ-01 a PRD-OBJ-03.
- **Linha de base:** medir o polling antes do lançamento, para PRD-OBJ-06 (proposto).
