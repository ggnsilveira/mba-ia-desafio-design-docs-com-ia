# Tracker de rastreabilidade

Mapeia cada item dos documentos à sua origem na transcrição (`TRANSCRICAO.md`) ou no código. A tabela foi gerada a partir do inventário de trabalho da Fase 1, e não de memória: cada linha aponta para um trecho literal já conferido. As linhas acrescentadas nas revisões seguintes passaram pela mesma conferência de fala, falante e caminho.

**Convenções**

- Os IDs seguem `DOCUMENTO-TIPO-NN`. Quando o documento tem um identificador próprio, o sufixo é o mesmo: `PRD-FR-01` é o `RF-01` do PRD, `RFC-ALT-01` é o `ALT-01` do RFC, `RFC-QA-01` é a `Q1`, `RFC-RISCO-01` é o `R1`, `FDD-CA-01` é o `CA-01` do FDD.
- Um item com mais de uma fala de origem aparece com a fala principal; as demais estão citadas no próprio documento.
- Itens que o documento marca como "Proposta, validar com…" não têm origem na reunião nem no código. Eles não entram na tabela principal e estão listados na seção [Itens sem fonte direta](#itens-sem-fonte-direta).

**Resumo**

| Indicador | Valor |
| --- | --- |
| Linhas na tabela principal | 417 |
| Fonte `TRANSCRICAO` | 341 (82%) |
| Fonte `CODIGO` | 76 (18%) |
| Itens sem fonte direta (propostas) | 69 |
| Itens identificáveis com linha no tracker | 417 de 486 (86%) |

## Tabela de rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-META-01 | `docs/PRD.md` | Contexto | Marcos (PM) é o responsável pelos requisitos de produto | TRANSCRICAO | [09:31] Larissa |
| PRD-CTX-01 | `docs/PRD.md` | Contexto | Três clientes B2B pediram notificação de mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | `docs/PRD.md` | Restrição | Feature só de saída, da plataforma para o cliente | TRANSCRICAO | [09:02] Marcos |
| PRD-CTX-03 | `docs/PRD.md` | Contexto | Implantação no OMS existente: módulo novo na API e worker separado | TRANSCRICAO | [09:27] Bruno |
| PRD-PROB-01 | `docs/PRD.md` | Problema | Polling em GET /orders deixa a integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-02 | `docs/PRD.md` | Problema | Risco de a Atlas migrar para o concorrente | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-03 | `docs/PRD.md` | Problema | OMS não tem fila, eventos nem cliente HTTP | CODIGO | `package.json` |
| PRD-PUB-01 | `docs/PRD.md` | Público-alvo | Clientes B2B integrados recebem os eventos | TRANSCRICAO | [09:00] Marcos |
| PRD-PUB-02 | `docs/PRD.md` | Público-alvo | Usuários do OMS que representam o cliente cadastram webhooks via API com JWT | TRANSCRICAO | [09:32] Marcos |
| PRD-PUB-03 | `docs/PRD.md` | Público-alvo | ADMIN reprocessa eventos com falha permanente | TRANSCRICAO | [09:36] Sofia |
| PRD-CEN-01 | `docs/PRD.md` | Cenário | Cliente recebe só SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | `docs/PRD.md` | Cenário | Endpoint em manutenção de duas horas recebe depois | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-03 | `docs/PRD.md` | Cenário | Cliente com vários cadastros identifica o destino | TRANSCRICAO | [09:44] Sofia |
| PRD-CEN-04 | `docs/PRD.md` | Cenário | Cliente vaza secret e rotaciona sem parar | TRANSCRICAO | [09:22] Diego |
| PRD-CEN-05 | `docs/PRD.md` | Cenário | Cliente consulta GET /orders/:id para ver itens | TRANSCRICAO | [09:43] Diego |
| PRD-CEN-06 | `docs/PRD.md` | Cenário | Cliente consulta histórico de envios | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-07 | `docs/PRD.md` | Cenário | ADMIN reprocessa evento que esgotou tentativas | TRANSCRICAO | [09:18] Diego |
| PRD-OBJ-01 | `docs/PRD.md` | Objetivo / métrica | Entrega abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | `docs/PRD.md` | Objetivo / métrica | Entrega em 3 sprints com revisão de segurança | TRANSCRICAO | [09:47] Larissa |
| PRD-OBJ-03 | `docs/PRD.md` | Objetivo / métrica | Os 3 clientes solicitantes recebendo eventos | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-04 | `docs/PRD.md` | Objetivo / métrica | Reduzir o polling em GET /orders | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-04-MED | `docs/PRD.md` | Objetivo / métrica | Medição pelo log http_request do request logger | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| PRD-OBJ-05 | `docs/PRD.md` | Objetivo / métrica | Eventos terminam entregues ou na DLQ | TRANSCRICAO | [09:15] Diego |
| PRD-FORA-01 | `docs/PRD.md` | Fora de escopo | Aviso por email adiado para próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-FORA-02 | `docs/PRD.md` | Fora de escopo | Dashboard visual é projeto do time de frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-FORA-03 | `docs/PRD.md` | Fora de escopo | Rate limiting de saída fica em aberto | TRANSCRICAO | [09:39] Larissa |
| PRD-FORA-04 | `docs/PRD.md` | Fora de escopo | Arquivamento de eventos entregues | TRANSCRICAO | [09:08] Diego |
| PRD-FORA-05 | `docs/PRD.md` | Fora de escopo | Ordem global e vários workers | TRANSCRICAO | [09:13] Diego |
| PRD-FORA-06 | `docs/PRD.md` | Fora de escopo | Webhooks do cliente para a plataforma | TRANSCRICAO | [09:02] Marcos |
| PRD-FORA-07 | `docs/PRD.md` | Fora de escopo | Entrega exactly-once | TRANSCRICAO | [09:25] Diego |
| PRD-FORA-08 | `docs/PRD.md` | Fora de escopo | Endurecer roles do cadastro de webhooks | TRANSCRICAO | [09:37] Sofia |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook com URL e lista de status para um customer | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Listar webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Filtro de status por webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Evento order.status_changed com dados do pedido, sem itens | TRANSCRICAO | [09:43] Diego |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Envio identifica evento (X-Event-Id) e cadastro (X-Webhook-Id) | TRANSCRICAO | [09:25] Diego |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Envio assinado para validar origem e integridade | TRANSCRICAO | [09:19] Sofia |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Rotação de secret com 24 h de convivência | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Histórico de entregas com sucesso, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Retentativa automática com intervalos crescentes | TRANSCRICAO | [09:15] Diego |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | Falha permanente guardada com payload, motivo e horário | TRANSCRICAO | [09:18] Diego |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Reprocessamento manual por ADMIN | TRANSCRICAO | [09:18] Diego |
| PRD-FR-15 | `docs/PRD.md` | Requisito Funcional | Reprocessamento registra quem executou | TRANSCRICAO | [09:36] Sofia |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Entrega abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Mudança de status não depende do cliente | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Nenhuma mudança de status sem evento | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | At-least-once com deduplicação pelo cliente | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | HMAC-SHA256 com secret por endpoint | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | URL https obrigatória | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | Payload de até 64KB | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | Cliente tem 10 s para responder | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | Novas tentativas por quase 15 h após a primeira falha | TRANSCRICAO | [09:17] Diego |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Ordem só por pedido com worker único | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | Replay exige ADMIN; cadastro aceita qualquer autenticado | TRANSCRICAO | [09:36] Larissa |
| PRD-NFR-12 | `docs/PRD.md` | Requisito Não Funcional | Com o worker parado, os eventos seguem registrados e saem quando ele volta | TRANSCRICAO | [09:06] Diego |
| PRD-NFR-13 | `docs/PRD.md` | Requisito Não Funcional | Envios registrados no histórico e nos logs do Pino | TRANSCRICAO | [09:29] Bruno |
| PRD-ARQ-01 | `docs/PRD.md` | Arquitetura | Outbox no MySQL na transação e worker em processo separado | TRANSCRICAO | [09:06] Diego |
| PRD-ARQ-02 | `docs/PRD.md` | Arquitetura | Módulo de webhooks na API | TRANSCRICAO | [09:27] Bruno |
| PRD-ARQ-03 | `docs/PRD.md` | Arquitetura | Worker com entry point src/worker.ts | TRANSCRICAO | [09:11] Larissa |
| PRD-ARQ-04 | `docs/PRD.md` | Arquitetura | Tabelas de outbox, fila de falhas e configuração | TRANSCRICAO | [09:18] Diego |
| PRD-ARQ-05 | `docs/PRD.md` | Integração | Mudança de status em OrderService registra o evento | CODIGO | `src/modules/orders/order.service.ts` |
| PRD-ARQ-06 | `docs/PRD.md` | Integração | Endpoints https dos clientes recebem POST com JSON | TRANSCRICAO | [09:44] Diego |
| PRD-DEC-01 | `docs/PRD.md` | Decisão | Outbox no banco atual | TRANSCRICAO | [09:08] Larissa |
| PRD-DEC-02 | `docs/PRD.md` | Decisão | Worker separado com polling de 2 s | TRANSCRICAO | [09:09] Diego |
| PRD-DEC-03 | `docs/PRD.md` | Decisão | 5 tentativas com backoff e DLQ | TRANSCRICAO | [09:17] Larissa |
| PRD-DEC-04 | `docs/PRD.md` | Decisão | Assinatura por endpoint com rotação | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-05 | `docs/PRD.md` | Decisão | Entrega at-least-once | TRANSCRICAO | [09:26] Larissa |
| PRD-DEC-06 | `docs/PRD.md` | Decisão | Reuso dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-07 | `docs/PRD.md` | Decisão | Payload como snapshot do momento | TRANSCRICAO | [09:52] Larissa |
| PRD-DEC-08 | `docs/PRD.md` | Decisão | Filtro de status na criação do evento | TRANSCRICAO | [09:34] Bruno |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Portal de desenvolvedor escrito pelo PM | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Revisão de segurança de pelo menos 2 dias úteis | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Revisão do design com Bruno e Diego | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Clientes verificam assinatura | TRANSCRICAO | [09:20] Sofia |
| PRD-DEP-05 | `docs/PRD.md` | Dependência | Confirmação de prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-06 | `docs/PRD.md` | Dependência | MySQL existente, sem infra nova | TRANSCRICAO | [09:07] Diego |
| PRD-RISCO-01 | `docs/PRD.md` | Risco | Perda da Atlas por atraso; prazo ambíguo | TRANSCRICAO | [09:00] Marcos |
| PRD-RISCO-02 | `docs/PRD.md` | Risco | Cliente não deduplica eventos | TRANSCRICAO | [09:25] Sofia |
| PRD-RISCO-03 | `docs/PRD.md` | Risco | Indisponibilidade acima de 15 h | TRANSCRICAO | [09:17] Marcos |
| PRD-RISCO-04 | `docs/PRD.md` | Risco | Vazamento de secret pelo cliente | TRANSCRICAO | [09:22] Diego |
| PRD-RISCO-05 | `docs/PRD.md` | Risco | User sem vínculo com Customer permite gerir webhooks alheios | CODIGO | `prisma/schema.prisma` |
| PRD-CA-01 | `docs/PRD.md` | Critério de aceite | Webhook https para SHIPPED recebe evento assinado em menos de 10 s | TRANSCRICAO | [09:31] Marcos |
| PRD-CA-02 | `docs/PRD.md` | Critério de aceite | Status fora do filtro não gera envio | TRANSCRICAO | [09:34] Bruno |
| PRD-CA-03 | `docs/PRD.md` | Critério de aceite | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-04 | `docs/PRD.md` | Critério de aceite | Endpoint que volta após 2 h recebe os eventos | TRANSCRICAO | [09:16] Diego |
| PRD-CA-05 | `docs/PRD.md` | Critério de aceite | Reprocessamento só por ADMIN e registrado | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-06 | `docs/PRD.md` | Critério de aceite | Rotação mantém secret antiga por 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-07 | `docs/PRD.md` | Critério de aceite | Histórico mostra sucesso, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-08 | `docs/PRD.md` | Critério de aceite | Reenvio leva o mesmo X-Event-Id | TRANSCRICAO | [09:25] Diego |
| PRD-CA-09 | `docs/PRD.md` | Critério de aceite | Evento sem itens do pedido | TRANSCRICAO | [09:43] Diego |
| PRD-CA-10 | `docs/PRD.md` | Critério de aceite | Mudança de status funciona com cliente fora do ar | TRANSCRICAO | [09:04] Bruno |
| PRD-TST-01 | `docs/PRD.md` | Teste | Testes de integração com supertest como tests/orders.test.ts | CODIGO | `tests/orders.test.ts` |
| PRD-TST-01-AUX | `docs/PRD.md` | Teste | Usuários OPERATOR e ADMIN via bootstrapAuthenticatedUser | CODIGO | `tests/helpers/factories.ts` |
| PRD-TST-02 | `docs/PRD.md` | Teste | Testes ponta a ponta incluindo order.service | TRANSCRICAO | [09:46] Larissa |
| PRD-TST-03 | `docs/PRD.md` | Teste | Revisão de segurança de HMAC e geração de secret | TRANSCRICAO | [09:46] Sofia |
| PRD-TST-04 | `docs/PRD.md` | Teste | Revisão do design antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-TST-05 | `docs/PRD.md` | Teste | Acompanhar a meta de latência | TRANSCRICAO | [09:02] Marcos |
| PRD-TST-06 | `docs/PRD.md` | Teste | Validação com os clientes solicitantes | TRANSCRICAO | [09:00] Marcos |
| RFC-META-01 | `docs/RFC.md` | Contexto | Bruno e Diego revisam o design com Larissa | TRANSCRICAO | [09:50] Larissa |
| RFC-META-02 | `docs/RFC.md` | Restrição | Sofia revisa a segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| RFC-CTX-01 | `docs/RFC.md` | Contexto | Três clientes B2B pediram a feature | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-02 | `docs/RFC.md` | Problema | Polling em GET /orders lento e caro | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-03 | `docs/RFC.md` | Contexto | Rota GET /orders existe hoje | CODIGO | `src/modules/orders/order.routes.ts` |
| RFC-CTX-04 | `docs/RFC.md` | Requisito Não Funcional | Abaixo de 10 s é tempo real | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-05 | `docs/RFC.md` | Restrição | Só saída | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-06 | `docs/RFC.md` | Risco | Atlas pode migrar | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-07 | `docs/RFC.md` | Contexto | OMS sem mecanismo de saída | CODIGO | `package.json` |
| RFC-CTX-08 | `docs/RFC.md` | Restrição | Transação de changeStatus já é pesada | TRANSCRICAO | [09:04] Bruno |
| RFC-CTX-09 | `docs/RFC.md` | Restrição | HTTP na transação travaria outros pedidos | TRANSCRICAO | [09:04] Bruno |
| RFC-PROP-01 | `docs/RFC.md` | Decisão | Evento gravado na outbox na transação de changeStatus | TRANSCRICAO | [09:40] Bruno |
| RFC-PROP-02 | `docs/RFC.md` | Decisão | Payload congelado no momento da mudança | TRANSCRICAO | [09:52] Larissa |
| RFC-PROP-03 | `docs/RFC.md` | Decisão | Filtro de status na inserção | TRANSCRICAO | [09:34] Bruno |
| RFC-PROP-04 | `docs/RFC.md` | Decisão | Worker único em processo próprio com polling | TRANSCRICAO | [09:09] Diego |
| RFC-PROP-05 | `docs/RFC.md` | Decisão | HMAC-SHA256 com secret por endpoint | TRANSCRICAO | [09:22] Sofia |
| RFC-PROP-06 | `docs/RFC.md` | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| RFC-PROP-07 | `docs/RFC.md` | Decisão | Retry com backoff e DLQ | TRANSCRICAO | [09:17] Larissa |
| RFC-PROP-08 | `docs/RFC.md` | Decisão | Módulo nos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| RFC-PROP-09 | `docs/RFC.md` | Requisito Funcional | Cadastro de webhook com secret gerada | TRANSCRICAO | [09:31] Marcos |
| RFC-PROP-10 | `docs/RFC.md` | Requisito Funcional | Edição, remoção e listagem | TRANSCRICAO | [09:33] Bruno |
| RFC-PROP-11 | `docs/RFC.md` | Requisito Funcional | Rotação de secret | TRANSCRICAO | [09:21] Sofia |
| RFC-PROP-12 | `docs/RFC.md` | Requisito Funcional | Histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| RFC-PROP-13 | `docs/RFC.md` | Requisito Funcional | Replay administrativo da DLQ | TRANSCRICAO | [09:18] Diego |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa descartada | Disparo HTTP síncrono | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa descartada | Redis Streams | TRANSCRICAO | [09:07] Larissa |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa descartada | Trigger no banco | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa descartada | Worker no processo da API | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-07 | `docs/RFC.md` | Alternativa descartada | 3 tentativas | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-08 | `docs/RFC.md` | Alternativa descartada | Falha permanente como status na outbox | TRANSCRICAO | [09:18] Diego |
| RFC-ALT-09 | `docs/RFC.md` | Alternativa descartada | Secret global | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-10 | `docs/RFC.md` | Alternativa descartada | Renderizar payload no envio | TRANSCRICAO | [09:52] Larissa |
| RFC-ALT-11 | `docs/RFC.md` | Alternativa descartada | Filtrar status no envio | TRANSCRICAO | [09:34] Bruno |
| RFC-QA-01 | `docs/RFC.md` | Questão em aberto | Rate limiting de envio | TRANSCRICAO | [09:38] Diego |
| RFC-QA-02 | `docs/RFC.md` | Questão em aberto | Contagem das 5 tentativas | TRANSCRICAO | [09:17] Larissa |
| RFC-QA-03 | `docs/RFC.md` | Questão em aberto | customer_id no body ou no path | TRANSCRICAO | [09:32] Larissa |
| RFC-QA-04 | `docs/RFC.md` | Questão em aberto | Últimos 100 ou paginação | TRANSCRICAO | [09:34] Marcos |
| RFC-QA-05 | `docs/RFC.md` | Questão em aberto | Mecânica do grace period de 24 h | TRANSCRICAO | [09:21] Sofia |
| RFC-QA-06 | `docs/RFC.md` | Questão em aberto | Prazo: fim do trimestre ou fim de novembro | TRANSCRICAO | [09:00] Marcos |
| RFC-QA-07 | `docs/RFC.md` | Questão em aberto | Granularidade da outbox | TRANSCRICAO | [09:33] Bruno |
| RFC-QA-08 | `docs/RFC.md` | Questão em aberto | Onde aplicar o limite de 64KB | TRANSCRICAO | [09:24] Larissa |
| RFC-QA-09 | `docs/RFC.md` | Questão em aberto | Eventos presos em processando | TRANSCRICAO | [09:08] Diego |
| RFC-QA-10 | `docs/RFC.md` | Questão em aberto | Ordem por pedido com retry | TRANSCRICAO | [09:12] Diego |
| RFC-QA-11 | `docs/RFC.md` | Questão em aberto | Conteúdo da assinatura e guarda da secret | TRANSCRICAO | [09:22] Sofia |
| RFC-QA-12 | `docs/RFC.md` | Questão em aberto | Escopo de acesso por customer | TRANSCRICAO | [09:32] Marcos |
| RFC-QA-13 | `docs/RFC.md` | Questão em aberto | Evento na criação do pedido (PENDING) | TRANSCRICAO | [09:33] Marcos |
| RFC-QA-14 | `docs/RFC.md` | Questão em aberto | Significado do estado falhou da outbox | TRANSCRICAO | [09:08] Diego |
| RFC-IMP-01 | `docs/RFC.md` | Impacto | changeStatus chama publishWebhookEvent | TRANSCRICAO | [09:41] Bruno |
| RFC-IMP-02 | `docs/RFC.md` | Impacto | Novo módulo src/modules/webhooks | TRANSCRICAO | [09:27] Bruno |
| RFC-IMP-03 | `docs/RFC.md` | Impacto | Novo processo src/worker.ts | TRANSCRICAO | [09:11] Larissa |
| RFC-IMP-04 | `docs/RFC.md` | Impacto | Clientes verificam assinatura e deduplicam; portal | TRANSCRICAO | [09:26] Marcos |
| RFC-IMP-05 | `docs/RFC.md` | Impacto | Três sprints com revisão de segurança | TRANSCRICAO | [09:47] Larissa |
| RFC-RISCO-01 | `docs/RFC.md` | Risco | Cliente lento atrasa os demais | TRANSCRICAO | [09:42] Diego |
| RFC-RISCO-02 | `docs/RFC.md` | Risco | Perda de ordem com vários workers | TRANSCRICAO | [09:12] Diego |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox no MySQL | TRANSCRICAO | [09:08] Larissa |
| ADR-001-CTX-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | changeStatus roda em this.prisma.$transaction | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-001-CTX-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Transação de status já é pesada | TRANSCRICAO | [09:04] Bruno |
| ADR-001-CTX-03 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Contexto | Único serviço de infra é o MySQL | CODIGO | `docker-compose.yml` |
| ADR-001-RES-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Restrição | Não pode haver mudança de status sem evento | TRANSCRICAO | [09:40] Bruno |
| ADR-001-DEC-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Inserir em webhook_outbox na mesma transação | TRANSCRICAO | [09:06] Diego |
| ADR-001-DEC-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | publishWebhookEvent recebe o tx | TRANSCRICAO | [09:41] Bruno |
| ADR-001-ALT-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Disparo síncrono | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Redis Streams | TRANSCRICAO | [09:07] Larissa |
| ADR-001-ALT-03 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa descartada | Injetar repository no OrderService | TRANSCRICAO | [09:41] Diego |
| ADR-001-CONS-01 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Consequência | Atomicidade entre status e evento | TRANSCRICAO | [09:06] Diego |
| ADR-001-CONS-02 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Consequência | Arquivamento fora do escopo | TRANSCRICAO | [09:08] Diego |
| ADR-002 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker separado em polling | TRANSCRICAO | [09:09] Diego |
| ADR-002-CTX-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | Entry point único src/server.ts | CODIGO | `src/server.ts` |
| ADR-002-CTX-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | PrismaClient criado por processo | CODIGO | `src/config/database.ts` |
| ADR-002-CTX-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | package.json sem script de worker | CODIGO | `package.json` |
| ADR-002-DEC-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Larissa registra worker em polling de 2 s | TRANSCRICAO | [09:10] Larissa |
| ADR-002-DEC-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Processo separado da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-DEC-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | src/worker.ts e npm run worker | TRANSCRICAO | [09:11] Larissa |
| ADR-002-DEC-04 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Lógica dentro do módulo webhooks | TRANSCRICAO | [09:28] Bruno |
| ADR-002-DEC-05 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | PrismaClient próprio, mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| ADR-002-DEC-06 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker único, ordem por order_id | TRANSCRICAO | [09:12] Diego |
| ADR-002-ALT-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa descartada | Trigger no banco | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa descartada | Worker no processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa descartada | Reusar PrismaClient da API | TRANSCRICAO | [09:30] Bruno |
| ADR-002-ALT-04 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Alternativa descartada | Vários workers (adiado) | TRANSCRICAO | [09:13] Diego |
| ADR-002-CONS-01 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Consequência | Polling de 2 s atende abaixo de 10 s | TRANSCRICAO | [09:09] Diego |
| ADR-002-CONS-02 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Consequência | Ordem só por order_id com worker único | TRANSCRICAO | [09:13] Larissa |
| ADR-002-CONS-03 | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Contexto | Clientes não pediram ordem global | TRANSCRICAO | [09:14] Marcos |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | 5 tentativas, backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| ADR-003-CTX-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Contexto | Pergunta sobre cliente offline | TRANSCRICAO | [09:14] Larissa |
| ADR-003-CTX-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Contexto | Cliente já teve 2 h de manutenção | TRANSCRICAO | [09:16] Diego |
| ADR-003-DEC-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Backoff com teto e DLQ | TRANSCRICAO | [09:15] Diego |
| ADR-003-DEC-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Detalhe | Quase 15 h entre primeira falha e última tentativa | TRANSCRICAO | [09:17] Diego |
| ADR-003-DEC-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Timeout de 10 s conta como falha | TRANSCRICAO | [09:42] Diego |
| ADR-003-DEC-04 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Falha permanente sai da outbox para a DLQ | TRANSCRICAO | [09:15] Diego |
| ADR-003-DEC-05 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | DLQ em tabela webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-06 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Replay manual por endpoint admin | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-07 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Requisito Não Funcional | Replay registra quem executou | TRANSCRICAO | [09:36] Sofia |
| ADR-003-ALT-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa descartada | 3 tentativas | TRANSCRICAO | [09:16] Diego |
| ADR-003-ALT-03 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Alternativa descartada | Marcar failed na outbox | TRANSCRICAO | [09:17] Larissa |
| ADR-003-CONS-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Trade-off | Até 15 h de atraso aceito pelo PM | TRANSCRICAO | [09:17] Marcos |
| ADR-003-CONS-02 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Consequência | Sem aviso proativo ao cliente | TRANSCRICAO | [09:37] Larissa |
| ADR-004 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | HMAC-SHA256, secret por endpoint, rotação 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-CTX-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Contexto | Webhooks só de saída | TRANSCRICAO | [09:02] Marcos |
| ADR-004-CTX-02 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Requisito Não Funcional | Cliente valida origem e integridade | TRANSCRICAO | [09:19] Sofia |
| ADR-004-CTX-03 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Contexto | Cliente já vazou secret em log | TRANSCRICAO | [09:22] Diego |
| ADR-004-DEC-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Assinatura no header X-Signature | TRANSCRICAO | [09:20] Sofia |
| ADR-004-DEC-02 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Algoritmo SHA-256 | TRANSCRICAO | [09:20] Sofia |
| ADR-004-DEC-03 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Secret por endpoint | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-04 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | Configuração guarda url, secret, customer_id e ativo | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-05 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Requisito Funcional | Secret gerada pela plataforma | TRANSCRICAO | [09:31] Marcos |
| ADR-004-DEC-06 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Requisito Funcional | Rotação com antiga válida por 24 h | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEC-07 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Restrição | Revisão de segurança de 2 dias úteis | TRANSCRICAO | [09:46] Sofia |
| ADR-004-ALT-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Alternativa descartada | Secret global | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-02 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Alternativa descartada | Secret sem rotação (plausível) | TRANSCRICAO | [09:22] Diego |
| ADR-004-CONS-01 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Consequência | Padrão de mercado com biblioteca | TRANSCRICAO | [09:20] Sofia |
| ADR-004-CONS-02 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Trade-off | Cliente precisa verificar | TRANSCRICAO | [09:20] Sofia |
| ADR-005 | `docs/adrs/ADR-005-at-least-once-com-x-event-id.md` | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-005-CTX-01 | `docs/adrs/ADR-005-at-least-once-com-x-event-id.md` | Contexto | Mesmo evento pode chegar duas vezes | TRANSCRICAO | [09:24] Diego |
| ADR-005-CTX-02 | `docs/adrs/ADR-005-at-least-once-com-x-event-id.md` | Contexto | Como o cliente diferencia | TRANSCRICAO | [09:25] Bruno |
| ADR-005-DEC-01 | `docs/adrs/ADR-005-at-least-once-com-x-event-id.md` | Decisão | UUID gerado na entrada da outbox, único por evento | TRANSCRICAO | [09:25] Diego |
| ADR-005-DEC-02 | `docs/adrs/ADR-005-at-least-once-com-x-event-id.md` | Restrição | Cliente deduplica pelo event_id | TRANSCRICAO | [09:25] Diego |
| ADR-005-DEC-03 | `docs/adrs/ADR-005-at-least-once-com-x-event-id.md` | Dependência | PM documenta no portal | TRANSCRICAO | [09:26] Marcos |
| ADR-005-ALT-01 | `docs/adrs/ADR-005-at-least-once-com-x-event-id.md` | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-005-CONS-01 | `docs/adrs/ADR-005-at-least-once-com-x-event-id.md` | Consequência | Padrão de mercado (Stripe, GitHub) | TRANSCRICAO | [09:25] Diego |
| ADR-005-CONS-02 | `docs/adrs/ADR-005-at-least-once-com-x-event-id.md` | Trade-off | Responsabilidade vai para o cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso máximo do que já existe | TRANSCRICAO | [09:30] Larissa |
| ADR-006-CTX-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Módulos com controller, service, repository, routes, schemas | CODIGO | `src/modules/customers/` |
| ADR-006-CTX-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | AppError com statusCode e errorCode | CODIGO | `src/shared/errors/app-error.ts` |
| ADR-006-CTX-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Classes de erro específicas | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-CTX-04 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Middleware de erro centralizado | CODIGO | `src/middlewares/error.middleware.ts` |
| ADR-006-CTX-05 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Validação Zod via validate() | CODIGO | `src/middlewares/validate.middleware.ts` |
| ADR-006-CTX-06 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Logger Pino | CODIGO | `src/shared/logger/index.ts` |
| ADR-006-CTX-07 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | authenticate e requireRole | CODIGO | `src/middlewares/auth.middleware.ts` |
| ADR-006-CTX-08 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Uso atual de requireRole('ADMIN') | CODIGO | `src/modules/users/user.routes.ts` |
| ADR-006-CTX-09 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Contexto | Ids UUID Char(36) | CODIGO | `prisma/schema.prisma` |
| ADR-006-DEC-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Módulo src/modules/webhooks | TRANSCRICAO | [09:27] Bruno |
| ADR-006-DEC-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Prefixo WEBHOOK_ | TRANSCRICAO | [09:29] Larissa |
| ADR-006-DEC-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Logger Pino sem novidade | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DEC-04 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Middleware de erro sem alteração | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DEC-05 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | CRUD com qualquer role autenticada | TRANSCRICAO | [09:36] Marcos |
| ADR-006-DEC-06 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Replay com requireRole ADMIN | TRANSCRICAO | [09:36] Larissa |
| ADR-006-DEC-07 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Ids UUID | TRANSCRICAO | [09:51] Larissa |
| ADR-006-ALT-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa descartada | Bibliotecas próprias no módulo | TRANSCRICAO | [09:29] Bruno |
| ADR-006-ALT-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa descartada | Id auto incremental | TRANSCRICAO | [09:51] Diego |
| ADR-006-ALT-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Alternativa descartada | Restringir CRUD por role (adiado) | TRANSCRICAO | [09:37] Sofia |
| ADR-006-CONS-01 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Consequência | NotFoundError e ValidationError têm código fixo | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-CONS-02 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Consequência | validate() devolve VALIDATION_ERROR; https checado fora | CODIGO | `src/middlewares/validate.middleware.ts` |
| ADR-006-CONS-03 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Consequência | Middleware de erro não cobre o worker | CODIGO | `src/middlewares/error.middleware.ts` |
| ADR-006-CONS-04 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Consequência | redact não cobre secret nem assinatura | CODIGO | `src/shared/logger/index.ts` |
| ADR-006-CONS-05 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Consequência | User sem vínculo com Customer | CODIGO | `prisma/schema.prisma` |
| ADR-007 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Decisão | Payload renderizado na inserção | TRANSCRICAO | [09:52] Larissa |
| ADR-007-CTX-01 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Contexto | Campos do payload vêm do pedido | TRANSCRICAO | [09:43] Diego |
| ADR-007-CTX-02 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Contexto | Pergunta sobre renderizar já ou no envio | TRANSCRICAO | [09:51] Bruno |
| ADR-007-DEC-01 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Decisão | Diego concorda com snapshot | TRANSCRICAO | [09:52] Diego |
| ADR-007-DEC-02 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Decisão | Bruno fecha snapshot | TRANSCRICAO | [09:52] Bruno |
| ADR-007-ALT-01 | `docs/adrs/ADR-007-payload-snapshot-na-insercao.md` | Alternativa descartada | Renderizar no envio | TRANSCRICAO | [09:52] Larissa |
| ADR-008 | `docs/adrs/ADR-008-filtro-de-status-na-insercao.md` | Decisão | Filtro na inserção da outbox | TRANSCRICAO | [09:34] Bruno |
| ADR-008-CTX-01 | `docs/adrs/ADR-008-filtro-de-status-na-insercao.md` | Contexto | Lista de status por webhook | TRANSCRICAO | [09:33] Marcos |
| ADR-008-CTX-02 | `docs/adrs/ADR-008-filtro-de-status-na-insercao.md` | Contexto | Enum OrderStatus | CODIGO | `prisma/schema.prisma` |
| ADR-008-DEC-01 | `docs/adrs/ADR-008-filtro-de-status-na-insercao.md` | Decisão | Diego concorda | TRANSCRICAO | [09:34] Diego |
| ADR-008-ALT-01 | `docs/adrs/ADR-008-filtro-de-status-na-insercao.md` | Alternativa descartada | Filtrar no envio | TRANSCRICAO | [09:34] Diego |
| ADR-008-CONS-01 | `docs/adrs/ADR-008-filtro-de-status-na-insercao.md` | Consequência | PENDING só é gravado na criação | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-008-CONS-02 | `docs/adrs/ADR-008-filtro-de-status-na-insercao.md` | Consequência | Nenhuma transição leva a PENDING | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-CTX-01 | `docs/FDD.md` | Contexto | changeStatus em transação Prisma | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-CTX-02 | `docs/FDD.md` | Contexto | Projeto sem fila nem processo em segundo plano | CODIGO | `package.json` |
| FDD-RESTR-01 | `docs/FDD.md` | Restrição | Sem infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| FDD-RESTR-02 | `docs/FDD.md` | Restrição | Mesmo banco e mesma stack, em outro processo | TRANSCRICAO | [09:11] Diego |
| FDD-RESTR-03 | `docs/FDD.md` | Restrição | Um único worker | TRANSCRICAO | [09:12] Diego |
| FDD-RESTR-04 | `docs/FDD.md` | Restrição | URL só https | TRANSCRICAO | [09:23] Sofia |
| FDD-RESTR-05 | `docs/FDD.md` | Restrição | Nenhuma biblioteca nova | TRANSCRICAO | [09:29] Bruno |
| FDD-OT-01 | `docs/FDD.md` | Objetivo técnico | Nenhuma mudança sem evento | TRANSCRICAO | [09:40] Bruno |
| FDD-OT-02 | `docs/FDD.md` | Objetivo técnico | Status não depende do cliente | TRANSCRICAO | [09:04] Bruno |
| FDD-OT-03 | `docs/FDD.md` | Objetivo técnico | Entrega abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OT-04 | `docs/FDD.md` | Objetivo técnico | Todo evento entregue ou na DLQ | TRANSCRICAO | [09:15] Diego |
| FDD-OT-05 | `docs/FDD.md` | Objetivo técnico | Requisição assinada e identificável | TRANSCRICAO | [09:44] Diego |
| FDD-OT-06 | `docs/FDD.md` | Objetivo técnico | Nenhum payload acima de 64KB | TRANSCRICAO | [09:24] Larissa |
| FDD-OT-07 | `docs/FDD.md` | Objetivo técnico | Padrões do projeto sem dependência nova | TRANSCRICAO | [09:30] Larissa |
| FDD-ESC-01 | `docs/FDD.md` | Fora de escopo | Vários workers e particionamento | TRANSCRICAO | [09:13] Diego |
| FDD-ESC-02 | `docs/FDD.md` | Fora de escopo | Arquivamento | TRANSCRICAO | [09:08] Diego |
| FDD-ESC-03 | `docs/FDD.md` | Fora de escopo | Rate limiting | TRANSCRICAO | [09:39] Larissa |
| FDD-ESC-04 | `docs/FDD.md` | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| FDD-ESC-05 | `docs/FDD.md` | Fora de escopo | Restringir CRUD por role | TRANSCRICAO | [09:37] Sofia |
| FDD-MOD-01 | `docs/FDD.md` | Modelo de dados | Tabela webhook_outbox | TRANSCRICAO | [09:06] Diego |
| FDD-MOD-02 | `docs/FDD.md` | Modelo de dados | Estados PENDING, PROCESSING, FAILED, DELIVERED | TRANSCRICAO | [09:08] Diego |
| FDD-MOD-03 | `docs/FDD.md` | Modelo de dados | Índices em status e createdAt | TRANSCRICAO | [09:08] Diego |
| FDD-MOD-04 | `docs/FDD.md` | Modelo de dados | eventId UUID na entrada da outbox | TRANSCRICAO | [09:25] Diego |
| FDD-MOD-05 | `docs/FDD.md` | Modelo de dados | Payload guardado pronto | TRANSCRICAO | [09:52] Larissa |
| FDD-MOD-06 | `docs/FDD.md` | Modelo de dados | Tabela webhooks com url, secret, customer_id, ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-MOD-07 | `docs/FDD.md` | Modelo de dados | events com lista de status | TRANSCRICAO | [09:31] Marcos |
| FDD-MOD-08 | `docs/FDD.md` | Modelo de dados | Secret anterior para as 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-MOD-09 | `docs/FDD.md` | Modelo de dados | webhook_dead_letter com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-MOD-10 | `docs/FDD.md` | Modelo de dados | Histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-MOD-11 | `docs/FDD.md` | Modelo de dados | Ids UUID | TRANSCRICAO | [09:51] Larissa |
| FDD-MOD-12 | `docs/FDD.md` | Modelo de dados | Convenção de nomes do schema | CODIGO | `prisma/schema.prisma` |
| FDD-FLUXO-01 | `docs/FDD.md` | Fluxo | changeStatus chama publishWebhookEvent com o tx | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-01-FILTRO | `docs/FDD.md` | Fluxo | Sem webhook interessado, não insere | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-01-ROLLBACK | `docs/FDD.md` | Fluxo | Exceção desfaz a transação inteira | TRANSCRICAO | [09:40] Bruno |
| FDD-FLUXO-01-UUID | `docs/FDD.md` | Integração | uuidv4 já usado no request logger | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-FLUXO-02 | `docs/FDD.md` | Fluxo | Polling a cada 2 s | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-02-ORDEM | `docs/FDD.md` | Fluxo | Ordem por createdAt | TRANSCRICAO | [09:12] Diego |
| FDD-FLUXO-02-PRISMA | `docs/FDD.md` | Fluxo | Worker com instância própria de Prisma | TRANSCRICAO | [09:30] Bruno |
| FDD-FLUXO-02-64KB | `docs/FDD.md` | Fluxo | Payload acima de 64KB não é enviado | TRANSCRICAO | [09:23] Sofia |
| FDD-FLUXO-02-TIMEOUT | `docs/FDD.md` | Fluxo | POST com timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-FLUXO-02-NOME | `docs/FDD.md` | Fluxo | Lógica em webhook.worker.ts | TRANSCRICAO | [09:28] Bruno |
| FDD-FLUXO-03 | `docs/FDD.md` | Fluxo | Retry com os intervalos do ADR-003 | TRANSCRICAO | [09:17] Larissa |
| FDD-FLUXO-04 | `docs/FDD.md` | Fluxo | DLQ deixa a outbox mais limpa | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-04-REPLAY | `docs/FDD.md` | Fluxo | Replay por endpoint admin | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-04-ADMIN | `docs/FDD.md` | Fluxo | requireRole ADMIN no replay | TRANSCRICAO | [09:36] Larissa |
| FDD-FLUXO-04-LOG | `docs/FDD.md` | Fluxo | Log do replay com userId | TRANSCRICAO | [09:36] Sofia |
| FDD-CONTRATO-BASE | `docs/FDD.md` | Contrato | Rotas sob /api/v1 | CODIGO | `src/app.ts` |
| FDD-CONTRATO-AUTH | `docs/FDD.md` | Contrato | authenticate com Bearer JWT | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-CONTRATO-ERRO | `docs/FDD.md` | Contrato | Formato de erro do middleware central | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | POST /api/v1/webhooks | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-01-SECRET | `docs/FDD.md` | Contrato | Secret devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | GET /api/v1/customers/:customerId/webhooks | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-02-PAG | `docs/FDD.md` | Contrato | Formato paginated() | CODIGO | `src/shared/http/response.ts` |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | PATCH /api/v1/webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | DELETE /api/v1/webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | POST /api/v1/webhooks/:id/rotate-secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | GET /api/v1/webhooks/:id/deliveries | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-06-PAGESIZE | `docs/FDD.md` | Contrato | pageSize máximo de 100 como em listOrdersQuerySchema | CODIGO | `src/modules/orders/order.schemas.ts` |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | POST /api/v1/admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Corpo do envio com event_id, event_type, timestamp e dados do pedido | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-08-ITENS | `docs/FDD.md` | Contrato | Itens do pedido não vão no corpo | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-08-HEADERS | `docs/FDD.md` | Contrato | X-Event-Id, X-Signature, X-Timestamp, Content-Type | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-08-WEBHOOKID | `docs/FDD.md` | Contrato | X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| FDD-CONTRATO-08-EVENTID | `docs/FDD.md` | Contrato | X-Event-Id com UUID | TRANSCRICAO | [09:25] Diego |
| FDD-CONTRATO-08-HMAC | `docs/FDD.md` | Contrato | X-Signature HMAC-SHA256 do corpo | TRANSCRICAO | [09:22] Sofia |
| FDD-CONTRATO-08-PORTAL | `docs/FDD.md` | Dependência | Verificação documentada no portal | TRANSCRICAO | [09:26] Marcos |
| FDD-ERRO-01 | `docs/FDD.md` | Erro | WEBHOOK_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | `docs/FDD.md` | Erro | WEBHOOK_INVALID_URL | TRANSCRICAO | [09:23] Sofia |
| FDD-ERRO-PREFIXO | `docs/FDD.md` | Restrição | Prefixo WEBHOOK_ em todo o módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-07 | `docs/FDD.md` | Erro | VALIDATION_ERROR do validate() | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-ERRO-08 | `docs/FDD.md` | Erro | UNAUTHORIZED e FORBIDDEN do auth middleware | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-ERRO-NAOUSADO | `docs/FDD.md` | Restrição | WEBHOOK_SECRET_REQUIRED não usado | TRANSCRICAO | [09:31] Marcos |
| FDD-ERRO-W01 | `docs/FDD.md` | Erro | WEBHOOK_DELIVERY_TIMEOUT | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-W03 | `docs/FDD.md` | Erro | WEBHOOK_MAX_ATTEMPTS_EXCEEDED | TRANSCRICAO | [09:15] Diego |
| FDD-ERRO-W04 | `docs/FDD.md` | Erro | WEBHOOK_PAYLOAD_TOO_LARGE | TRANSCRICAO | [09:24] Larissa |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | Timeout de 10 s por envio | TRANSCRICAO | [09:42] Diego |
| FDD-RES-01-NODE | `docs/FDD.md` | Dependência | Node >= 20 exigido no package.json | CODIGO | `package.json` |
| FDD-RES-02 | `docs/FDD.md` | Resiliência | Retry e backoff | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | `docs/FDD.md` | Resiliência | Fallback na DLQ, sem email | TRANSCRICAO | [09:37] Larissa |
| FDD-RES-04 | `docs/FDD.md` | Resiliência | Reenvio seguro com dedup | TRANSCRICAO | [09:25] Diego |
| FDD-RES-05 | `docs/FDD.md` | Resiliência | Falha na outbox faz rollback | TRANSCRICAO | [09:40] Bruno |
| FDD-RES-06 | `docs/FDD.md` | Resiliência | Shutdown como src/server.ts | CODIGO | `src/server.ts` |
| FDD-RES-07 | `docs/FDD.md` | Resiliência | API reiniciando não afeta worker | TRANSCRICAO | [09:11] Diego |
| FDD-RES-08 | `docs/FDD.md` | Resiliência | Ordem por pedido só com worker único | TRANSCRICAO | [09:13] Larissa |
| FDD-PARAM-01 | `docs/FDD.md` | Configuração | Polling de 2000 ms | TRANSCRICAO | [09:09] Diego |
| FDD-PARAM-02 | `docs/FDD.md` | Configuração | Timeout de 10000 ms por envio | TRANSCRICAO | [09:42] Diego |
| FDD-PARAM-03 | `docs/FDD.md` | Configuração | Intervalos de retry 1 min a 12 h | TRANSCRICAO | [09:17] Larissa |
| FDD-PARAM-04 | `docs/FDD.md` | Configuração | Limite de payload de 64KB | TRANSCRICAO | [09:24] Larissa |
| FDD-PARAM-05 | `docs/FDD.md` | Configuração | Convivência de secrets por 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-INV-01 | `docs/FDD.md` | Invariante | Status salvo implica evento salvo, e rollback desfaz os dois | TRANSCRICAO | [09:06] Diego |
| FDD-INV-02 | `docs/FDD.md` | Invariante | Mesmo eventId em todos os envios e reenvios | TRANSCRICAO | [09:25] Diego |
| FDD-INV-03 | `docs/FDD.md` | Invariante | Payload não muda depois da inserção | TRANSCRICAO | [09:52] Larissa |
| FDD-INV-04 | `docs/FDD.md` | Invariante | Todo evento termina entregue ou na DLQ | TRANSCRICAO | [09:15] Diego |
| FDD-OBS-01 | `docs/FDD.md` | Observabilidade | Logs com Pino existente | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | `docs/FDD.md` | Observabilidade | Log de replay exigido | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-03 | `docs/FDD.md` | Observabilidade | Eventos de log em snake_case | CODIGO | `src/server.ts` |
| FDD-OBS-04 | `docs/FDD.md` | Observabilidade | redactPaths atuais sem secret | CODIGO | `src/shared/logger/index.ts` |
| FDD-OBS-05 | `docs/FDD.md` | Observabilidade | Métrica de latência contra a meta de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | Mesmo MySQL e DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| FDD-DEP-01-ENV | `docs/FDD.md` | Dependência | DATABASE_URL validada em env.ts | CODIGO | `src/config/env.ts` |
| FDD-DEP-02 | `docs/FDD.md` | Dependência | Nova migração aditiva | CODIGO | `prisma/migrations/` |
| FDD-DEP-03 | `docs/FDD.md` | Dependência | Nenhuma biblioteca nova | TRANSCRICAO | [09:29] Bruno |
| FDD-DEP-04 | `docs/FDD.md` | Dependência | Scripts do worker | TRANSCRICAO | [09:11] Larissa |
| FDD-DEP-05 | `docs/FDD.md` | Dependência | Rotas existentes inalteradas | CODIGO | `src/modules/orders/order.controller.ts` |
| FDD-DEP-06 | `docs/FDD.md` | Dependência | Clientes: https, HMAC, dedup, portal | TRANSCRICAO | [09:26] Marcos |
| FDD-DEP-07 | `docs/FDD.md` | Dependência | Revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-08 | `docs/FDD.md` | Dependência | MySQL 8.0 | CODIGO | `docker-compose.yml` |
| FDD-DEP-09 | `docs/FDD.md` | Dependência | Versões mínimas de Prisma, Pino, Zod, Express e uuid | CODIGO | `package.json` |
| FDD-DEP-10 | `docs/FDD.md` | Compatibilidade | Rotas novas sob o prefixo /api/v1 | CODIGO | `src/app.ts` |
| FDD-INT-01 | `docs/FDD.md` | Integração | changeStatus chama publishWebhookEvent após orderStatusHistory.create | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-01-T | `docs/FDD.md` | Decisão | Alteração crítica no changeStatus | TRANSCRICAO | [09:40] Bruno |
| FDD-INT-02 | `docs/FDD.md` | Integração | Mapa de transições sem PENDING | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | AppError como base | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-INT-04 | `docs/FDD.md` | Integração | Novas classes em http-errors.ts | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração | Export no barrel | CODIGO | `src/shared/errors/index.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | Middleware de erro sem alteração para os novos AppError | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-06-P2003 | `docs/FDD.md` | Integração | P2003 cai no 500; DELETE de customer com webhook responde 500 | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-06-FK | `docs/FDD.md` | Integração | FK de orders para customers com ON DELETE RESTRICT | CODIGO | `prisma/migrations/20260519182739_init/migration.sql` |
| FDD-INT-06-CUSTOMER | `docs/FDD.md` | Integração | Delete de customer não checa dependências | CODIGO | `src/modules/customers/customer.service.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração | validate() nas rotas | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração | authenticate e requireRole | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração | Montagem em routes/index.ts | CODIGO | `src/routes/index.ts` |
| FDD-INT-10 | `docs/FDD.md` | Integração | buildControllers em app.ts | CODIGO | `src/app.ts` |
| FDD-INT-11 | `docs/FDD.md` | Integração | paginated() | CODIGO | `src/shared/http/response.ts` |
| FDD-INT-12 | `docs/FDD.md` | Integração | Logger reusado | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-13 | `docs/FDD.md` | Integração | server.ts como modelo do worker | CODIGO | `src/server.ts` |
| FDD-INT-14 | `docs/FDD.md` | Integração | database.ts no worker | CODIGO | `src/config/database.ts` |
| FDD-INT-15 | `docs/FDD.md` | Integração | env.ts exige JWT_SECRET também no worker | CODIGO | `src/config/env.ts` |
| FDD-INT-16 | `docs/FDD.md` | Integração | Novos modelos no schema | CODIGO | `prisma/schema.prisma` |
| FDD-INT-17 | `docs/FDD.md` | Integração | Scripts do worker no package.json | CODIGO | `package.json` |
| FDD-INT-18 | `docs/FDD.md` | Integração | Limpeza das tabelas novas nos testes | CODIGO | `tests/setup.ts` |
| FDD-INT-19 | `docs/FDD.md` | Integração | bootstrapAuthenticatedUser nos testes | CODIGO | `tests/helpers/factories.ts` |
| FDD-INT-20 | `docs/FDD.md` | Integração | user.routes.ts como exemplo de requireRole | CODIGO | `src/modules/users/user.routes.ts` |
| FDD-INT-MOD | `docs/FDD.md` | Decisão | Arquivos novos no padrão do módulo de pedidos | TRANSCRICAO | [09:27] Bruno |
| FDD-CA-01 | `docs/FDD.md` | Critério de aceite | Outbox na mesma transação, rollback em falha | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-02 | `docs/FDD.md` | Critério de aceite | Sem webhook interessado, nada na outbox | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-03 | `docs/FDD.md` | Critério de aceite | Worker separado continua com API reiniciando | TRANSCRICAO | [09:11] Diego |
| FDD-CA-04 | `docs/FDD.md` | Critério de aceite | Entrega abaixo de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-05 | `docs/FDD.md` | Critério de aceite | Headers e assinatura conferem | TRANSCRICAO | [09:44] Diego |
| FDD-CA-06 | `docs/FDD.md` | Critério de aceite | Timeout de 10 s gera retry | TRANSCRICAO | [09:42] Diego |
| FDD-CA-07 | `docs/FDD.md` | Critério de aceite | Tentativas esgotadas vão para a DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-CA-08 | `docs/FDD.md` | Critério de aceite | Replay só ADMIN e com log | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-09 | `docs/FDD.md` | Critério de aceite | URL http responde WEBHOOK_INVALID_URL | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-10 | `docs/FDD.md` | Critério de aceite | Payload acima de 64KB não é enviado | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-11 | `docs/FDD.md` | Critério de aceite | Secret só na criação e rotação; anterior expira em 24 h | TRANSCRICAO | [09:31] Marcos |
| FDD-CA-12 | `docs/FDD.md` | Critério de aceite | Corpo sem itens | TRANSCRICAO | [09:43] Diego |
| FDD-CA-13 | `docs/FDD.md` | Critério de aceite | Reenvio com mesmo X-Event-Id | TRANSCRICAO | [09:25] Diego |
| FDD-CA-14 | `docs/FDD.md` | Critério de aceite | Payload não muda após alteração do pedido | TRANSCRICAO | [09:52] Larissa |
| FDD-CA-15 | `docs/FDD.md` | Critério de aceite | Histórico com sucesso, payload, response e tempo | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-16 | `docs/FDD.md` | Critério de aceite | Erros WEBHOOK_ sem alterar o middleware | TRANSCRICAO | [09:29] Bruno |
| FDD-RISCO-01 | `docs/FDD.md` | Risco | Transação de changeStatus mais lenta | TRANSCRICAO | [09:04] Bruno |
| FDD-RISCO-03 | `docs/FDD.md` | Risco | Secret ou assinatura em log | CODIGO | `src/shared/logger/index.ts` |
| FDD-RISCO-04 | `docs/FDD.md` | Risco | Outbox crescendo sem arquivamento | TRANSCRICAO | [09:08] Diego |
| FDD-RISCO-06 | `docs/FDD.md` | Risco | Webhook com PENDING nunca recebe | CODIGO | `src/modules/orders/order.status.ts` |

## Itens sem fonte direta

Propostas da redação para lacunas que a reunião não fechou. Cada uma está marcada no documento e precisa da validação indicada antes da implementação.

| ID | Documento | Conteúdo (resumo) | Validar com | Relacionado |
| --- | --- | --- | --- | --- |
| PROP-PRD-01 | `docs/PRD.md` | Percentual de eventos que precisa cumprir os 10 s | Marcos | OBJ-01 |
| PROP-PRD-02 | `docs/PRD.md` | Meta de 3 de 3 clientes integrados | Marcos | OBJ-03 |
| PROP-PRD-03 | `docs/PRD.md` | Percentual de queda do polling | Marcos | OBJ-04 |
| PROP-PRD-04 | `docs/PRD.md` | Probabilidade e impacto dos riscos | Marcos, Larissa | Riscos |
| PROP-PRD-05 | `docs/PRD.md` | Endpoint de teste para o ponta a ponta | Larissa | TST-02 |
| PROP-PRD-06 | `docs/PRD.md` | Acompanhar a métrica de latência em produção | Diego | TST-05 |
| PROP-PRD-07 | `docs/PRD.md` | Validação com os clientes no ambiente deles | Marcos | TST-06 |
| PROP-PRD-08 | `docs/PRD.md` | Meta de 100% dos eventos entregues ou na DLQ | Diego | OBJ-05 |
| PROP-PRD-09 | `docs/PRD.md` | Prioridade dos problemas e dos requisitos funcionais | Marcos | PROB e RF |
| PROP-PRD-10 | `docs/PRD.md` | Customer inexistente recusado, campos editáveis e pendentes do webhook removido | Bruno | RF-01, RF-03, RF-04 |
| PROP-PRD-11 | `docs/PRD.md` | Secret oculta fora da criação, descarte pelo cliente e segunda rotação | Sofia | RF-02, RF-05, RF-09, RF-10 |
| PROP-PRD-12 | `docs/PRD.md` | Envio direto para a fila de falhas e reprocessamento único | Diego | RF-13, RF-14 |
| PROP-PRD-13 | `docs/PRD.md` | PENDING não pode ser escolhido no filtro | Marcos | RF-06 |
| PROP-PRD-14 | `docs/PRD.md` | Meta de 99,9% do tempo com o worker no ar | Diego | RNF-12 |
| PROP-PRD-15 | `docs/PRD.md` | Planos de contingência dos riscos de produto | Marcos, Sofia | Riscos |
| PROP-ADR-01 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Estado FAILED como falha temporária, à espera de retry | Diego | RFC Q14 |
| PROP-RFC-01 | `docs/RFC.md` | Mitigação do R1: medir latência e reabrir vários workers | Diego | R1 |
| PROP-FDD-01 | `docs/FDD.md` | Uma linha de outbox por par evento/webhook | Diego, Bruno | RFC Q7 |
| PROP-FDD-02 | `docs/FDD.md` | Campos attempts, nextAttemptAt, lastError e índice em nextAttemptAt | Diego | Inventário L13 |
| PROP-FDD-03 | `docs/FDD.md` | Payload como string exata em MediumText | Diego | RFC Q8 |
| PROP-FDD-04 | `docs/FDD.md` | replayedAt para impedir replay duplicado | Diego | Inventário L9 |
| PROP-FDD-05 | `docs/FDD.md` | Tabela própria para o histórico de entregas | Diego | Inventário L19 |
| PROP-FDD-06 | `docs/FDD.md` | Outbox e DLQ sem FK para webhooks | Bruno | Inventário L10 |
| PROP-FDD-07 | `docs/FDD.md` | Local de publishWebhookEvent em webhook.publisher.ts | Bruno | n/a |
| PROP-FDD-08 | `docs/FDD.md` | Lote de 10 linhas por ciclo | Diego | Inventário L13 |
| PROP-FDD-09 | `docs/FDD.md` | Webhook inativo ou removido leva o evento à DLQ | Bruno | Inventário L20 |
| PROP-FDD-10 | `docs/FDD.md` | Limite de 64KB checado no envio, 65.536 bytes | Larissa, Sofia | RFC Q8 |
| PROP-FDD-11 | `docs/FDD.md` | Só 2xx conta como sucesso | Diego | Inventário L2 |
| PROP-FDD-12 | `docs/FDD.md` | PROCESSING volta a PENDING na inicialização | Diego | RFC Q9 |
| PROP-FDD-13 | `docs/FDD.md` | Nome webhook.worker.ts | Bruno | Inventário L18 |
| PROP-FDD-14 | `docs/FDD.md` | Remover a linha da outbox ao ir para a DLQ | Diego | n/a |
| PROP-FDD-15 | `docs/FDD.md` | 409 em replay repetido | Diego | Inventário L9 |
| PROP-FDD-16 | `docs/FDD.md` | Replay mantém eventId e zera attempts | Diego | Inventário L9 |
| PROP-FDD-17 | `docs/FDD.md` | Caminhos dos endpoints não ditos, customerId no body do cadastro e no path da listagem | Bruno | RFC Q3 |
| PROP-FDD-18 | `docs/FDD.md` | Paginação com pageSize máximo de 100 no histórico | Marcos | RFC Q4 |
| PROP-FDD-19 | `docs/FDD.md` | Secret só na criação e na rotação | Sofia | RFC Q11 |
| PROP-FDD-20 | `docs/FDD.md` | Geração da secret com crypto.randomBytes(32) | Sofia | RFC Q11 |
| PROP-FDD-21 | `docs/FDD.md` | events sem PENDING | Marcos | RFC Q13 |
| PROP-FDD-22 | `docs/FDD.md` | active false leva pendentes à DLQ | Bruno | Inventário L20 |
| PROP-FDD-23 | `docs/FDD.md` | DELETE físico com histórico em cascata | Bruno | Inventário L10 |
| PROP-FDD-24 | `docs/FDD.md` | Segunda rotação nas 24 h derruba a secret mais antiga | Sofia | RFC Q5 |
| PROP-FDD-25 | `docs/FDD.md` | Limite de tamanho do responseBody | Diego | n/a |
| PROP-FDD-26 | `docs/FDD.md` | Replay responde 202 | Diego | n/a |
| PROP-FDD-27 | `docs/FDD.md` | Nenhum campo básico além de total_cents | Diego, Marcos | Inventário L11 |
| PROP-FDD-28 | `docs/FDD.md` | timestamp do corpo = momento da mudança | Diego | n/a |
| PROP-FDD-29 | `docs/FDD.md` | X-Signature em hex minúsculo, sem prefixo | Sofia | RFC Q11 |
| PROP-FDD-30 | `docs/FDD.md` | Códigos WEBHOOK_CUSTOMER_NOT_FOUND e WEBHOOK_DEAD_LETTER_* | Bruno, Diego | n/a |
| PROP-FDD-31 | `docs/FDD.md` | Códigos WEBHOOK_DELIVERY_FAILED e WEBHOOK_INACTIVE | Diego, Bruno | n/a |
| PROP-FDD-32 | `docs/FDD.md` | fetch nativo com AbortSignal | Diego | n/a |
| PROP-FDD-33 | `docs/FDD.md` | Banco indisponível no ciclo: loga e segue | Diego | n/a |
| PROP-FDD-34 | `docs/FDD.md` | Desligamento gracioso do worker | Diego | n/a |
| PROP-FDD-35 | `docs/FDD.md` | Nomes dos eventos de log | Diego | n/a |
| PROP-FDD-36 | `docs/FDD.md` | Logger filho com component webhook-worker | Diego | n/a |
| PROP-FDD-37 | `docs/FDD.md` | Novos caminhos no redact | Sofia | Inventário L17 |
| PROP-FDD-38 | `docs/FDD.md` | Métricas a partir das tabelas e logs | Diego | Inventário L12 |
| PROP-FDD-39 | `docs/FDD.md` | Tracing por eventId e orderId | Diego | Inventário L12 |
| PROP-FDD-40 | `docs/FDD.md` | Nomes dos scripts worker e start:worker | Larissa | n/a |
| PROP-FDD-41 | `docs/FDD.md` | Classes Webhook*Error em http-errors.ts | Bruno | n/a |
| PROP-FDD-42 | `docs/FDD.md` | Mitigação da transação mais lenta | Bruno | n/a |
| PROP-FDD-43 | `docs/FDD.md` | Probabilidade e impacto dos riscos de implementação | Larissa | n/a |
| PROP-FDD-44 | `docs/FDD.md` | Tratar P2003 como 409 no error middleware | Bruno | Integração |
| PROP-FDD-45 | `docs/FDD.md` | Campos previousSecret e previousSecretExpiresAt para a convivência de 24 h | Sofia | RFC Q5 |
| PROP-FDD-46 | `docs/FDD.md` | Nome do código WEBHOOK_MAX_ATTEMPTS_EXCEEDED | Diego | n/a |
| PROP-FDD-47 | `docs/FDD.md` | Payload acima de 64KB vai para a DLQ, sem envio | Larissa, Sofia | RFC Q8 |
| PROP-FDD-48 | `docs/FDD.md` | Suposições de volume e de resposta 2xx do cliente | Diego | Seção 1 |
| PROP-FDD-49 | `docs/FDD.md` | Nomes das constantes de configuração | Bruno | Seção 8 |
| PROP-FDD-50 | `docs/FDD.md` | Spans de tracing e amostragem de 100% | Diego | Seção 9 |
| PROP-FDD-51 | `docs/FDD.md` | Painel interno de operação e alertas | Diego | Seção 9 |
| PROP-FDD-52 | `docs/FDD.md` | Mitigações e planos de contingência dos riscos de implementação | Larissa, Bruno, Diego, Sofia | Seção 13 |
