# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Responsável de produto | Marcos (Product Manager), que listou os requisitos na reunião ([09:31] Larissa) |
| Status | Rascunho para revisão |
| Origem | Reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário) |
| Documentos | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

## 1. Resumo e contexto

O OMS vai avisar os clientes B2B, por webhook, sempre que o status de um pedido deles mudar. Hoje esses clientes descobrem mudanças consultando a API repetidamente.

- O pedido formal veio de três clientes B2B: Atlas Comercial, MaxDistribuição e Nova Cargo ([09:00] Marcos).
- A feature é só de saída, da plataforma para o cliente: “Eles querem receber, não mandar.” ([09:02] Marcos)
- A proposta técnica está no [RFC](RFC.md) e o desenho de implementação no [FDD](FDD.md).

## 2. Problema e motivação

| # | Problema | Origem |
| --- | --- | --- |
| PROB-01 | Os clientes ficam “batendo no GET /orders de tempos em tempos”, o que deixa a integração “lenta e cara pra eles” | [09:00] Marcos |
| PROB-02 | Sem a feature, a Atlas sinalizou que pode “migrar pro nosso concorrente” | [09:00] Marcos |
| PROB-03 | O OMS não tem nenhum mecanismo de notificação para fora: não há fila, eventos nem cliente HTTP no projeto | `package.json`; `docker-compose.yml` |

## 3. Público-alvo e cenários de uso

**Público-alvo**

| # | Quem | Como usa | Origem |
| --- | --- | --- | --- |
| PUB-01 | Clientes B2B com sistemas integrados ao OMS | Recebem os eventos no endpoint deles | [09:00] Marcos |
| PUB-02 | Usuários do OMS que representam o cliente | Cadastram e mantêm os webhooks pela API, autenticados com JWT | [09:32] Marcos |
| PUB-03 | Administradores (role ADMIN) | Reprocessam eventos que falharam de vez | [09:36] Sofia |

**Cenários de uso**

| # | Cenário | Origem |
| --- | --- | --- |
| CEN-01 | O cliente só quer saber quando o pedido “vira SHIPPED e DELIVERED” e recebe apenas esses eventos | [09:33] Marcos |
| CEN-02 | O endpoint do cliente fica fora do ar numa manutenção planejada de duas horas; os eventos chegam quando ele volta | [09:16] Diego |
| CEN-03 | O cliente tem vários cadastros e precisa saber qual deles recebeu o envio | [09:44] Sofia |
| CEN-04 | O cliente vaza a secret num log e troca por uma nova sem parar a integração | [09:22] Diego; [09:21] Sofia |
| CEN-05 | O cliente quer os itens do pedido e consulta `GET /orders/:id` depois de receber o evento | [09:43] Diego |
| CEN-06 | O cliente consulta o histórico dos envios que recebeu: sucesso ou falha, payload, resposta e tempo | [09:34] Marcos |
| CEN-07 | Um evento esgota as tentativas e um ADMIN o reprocessa manualmente | [09:18] Diego |

## 4. Objetivos e métricas de sucesso

| # | Objetivo | Métrica | Meta | Origem |
| --- | --- | --- | --- | --- |
| OBJ-01 | Notificar em “tempo real” na percepção do cliente | Tempo entre a mudança de status e a entrega no endpoint do cliente | **Abaixo de 10 segundos.** O percentual de eventos que precisa cumprir a meta é Proposta, validar com Marcos | [09:02] Marcos |
| OBJ-02 | Entregar a tempo de reter a Atlas | Sprints até a entrega, com a revisão de segurança incluída | **3 sprints** | [09:47] Larissa |
| OBJ-03 | Atender os clientes que pediram a feature | Clientes solicitantes recebendo eventos em produção | **3 de 3** (Atlas Comercial, MaxDistribuição, Nova Cargo). Proposta, validar com Marcos | [09:00] Marcos |
| OBJ-04 | Tirar os clientes do polling | Chamadas desses clientes a `GET /orders`, medidas no log `http_request` (`src/middlewares/request-logger.middleware.ts`) | Queda em relação ao período antes da feature; o percentual é Proposta, validar com Marcos | [09:00] Marcos |
| OBJ-05 | Nenhum evento perdido sem registro | Eventos que terminam entregues ou na DLQ | **100%**. A reunião definiu o destino da falha permanente, mas não uma meta; o número é Proposta, validar com Diego | [09:15] Diego; [09:18] Diego |

## 5. Escopo

### 5.1 Incluso

- Notificação de mudança de status de pedido para endpoints cadastrados pelo cliente (RF-07 a RF-09).
- Gestão de webhooks pela API: cadastro, edição, remoção, listagem e rotação de secret (RF-01 a RF-06 e RF-10).
- Histórico de entregas por webhook (RF-11).
- Retentativa automática, separação de falhas permanentes e reprocessamento manual por ADMIN (RF-12 a RF-15).

### 5.2 Fora de escopo

| # | Item | Situação | Origem |
| --- | --- | --- | --- |
| FORA-01 | Aviso por email quando o webhook do cliente falha | Adiado: “Talvez próxima fase, depois que a gente medir o impacto.” | [09:37] Larissa |
| FORA-02 | Dashboard visual para o cliente ver seus webhooks | Descartado nesta fase: “Painel é projeto separado do time de frontend.” | [09:40] Larissa |
| FORA-03 | Rate limiting de envio por cliente | Em aberto: “observar e decidir depois” (RFC Q1) | [09:39] Larissa |
| FORA-04 | Arquivamento de eventos entregues | “fora do escopo dessa feature” | [09:08] Diego |
| FORA-05 | Garantia de ordem global entre pedidos e processamento com vários workers | Limitação conhecida; escalar “é problema do futuro” | [09:13] Diego; [09:13] Larissa |
| FORA-06 | Webhooks enviados pelo cliente para a plataforma | Só saída: “Eles querem receber, não mandar.” | [09:02] Marcos |
| FORA-07 | Entrega exactly-once | Descartada: “muito mais complexo” | [09:25] Diego |
| FORA-08 | Restringir o cadastro de webhooks a roles específicas | Adiado: “Mais pra frente a gente pode endurecer.” | [09:37] Sofia |

## 6. Requisitos funcionais

Contratos, payloads e códigos de erro estão no [FDD](FDD.md#6-contratos-públicos).

| # | Requisito | Origem |
| --- | --- | --- |
| RF-01 | Cadastrar um webhook para um customer, informando a URL e a lista de status que quer receber | [09:31] Marcos |
| RF-02 | A secret do webhook é gerada pela plataforma e devolvida na criação | [09:31] Marcos |
| RF-03 | Editar um webhook | [09:33] Bruno |
| RF-04 | Remover um webhook | [09:33] Bruno |
| RF-05 | Listar os webhooks de um customer | [09:33] Bruno |
| RF-06 | Cada webhook escolhe os status que quer receber; status fora da lista não gera envio | [09:33] Bruno; [09:34] Bruno |
| RF-07 | Ao mudar o status de um pedido, enviar o evento `order.status_changed` com dados do pedido e status de origem e destino, sem os itens | [09:43] Diego |
| RF-08 | Cada envio identifica o evento (`X-Event-Id`) e o cadastro de destino (`X-Webhook-Id`) | [09:25] Diego; [09:44] Sofia |
| RF-09 | Cada envio é assinado para o cliente validar origem e integridade | [09:19] Sofia; [09:20] Sofia |
| RF-10 | O cliente pede nova secret pela API, e a antiga continua válida por 24 horas | [09:21] Sofia |
| RF-11 | O cliente consulta o histórico de entregas de um webhook: sucesso ou falha, payload, resposta e tempo de resposta | [09:34] Marcos |
| RF-12 | Envio que falha é repetido automaticamente, com intervalos crescentes | [09:15] Diego; [09:17] Larissa |
| RF-13 | Evento que esgota as tentativas fica guardado com payload, motivo e horário da falha | [09:18] Diego |
| RF-14 | Um ADMIN pode reprocessar manualmente um evento guardado como falha | [09:18] Diego; [09:36] Larissa |
| RF-15 | Todo reprocessamento registra quem o executou | [09:36] Sofia |

## 7. Requisitos não funcionais

| # | Requisito | Origem | Detalhe |
| --- | --- | --- | --- |
| RNF-01 | Entrega abaixo de 10 segundos após a mudança de status | [09:02] Marcos | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| RNF-02 | A mudança de status do pedido não depende da disponibilidade nem da velocidade do cliente | [09:04] Bruno | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| RNF-03 | Não pode haver mudança de status sem evento | [09:40] Bruno | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| RNF-04 | Entrega pelo menos uma vez; o cliente pode receber o mesmo evento mais de uma vez e deduplica pelo identificador | [09:24] Diego; [09:25] Diego | [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) |
| RNF-05 | Assinatura HMAC-SHA256 com secret única por endpoint | [09:22] Sofia | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| RNF-06 | URL do webhook obrigatoriamente https; http é recusado com erro de validação | [09:23] Sofia | [FDD](FDD.md#71-erros-da-api-http) |
| RNF-07 | Payload de até 64KB; acima disso, erro em vez de envio | [09:24] Larissa | [FDD](FDD.md#52-processamento-pelo-worker) |
| RNF-08 | O endpoint do cliente tem 10 segundos para responder; depois disso conta como falha | [09:42] Diego | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| RNF-09 | Novas tentativas por quase 15 horas entre a primeira falha e a última tentativa; depois disso, a falha é considerada permanente | [09:17] Diego; [09:17] Marcos | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| RNF-10 | Ordem de entrega garantida só por pedido, enquanto houver um único worker | [09:13] Larissa | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| RNF-11 | Reprocessamento exige role ADMIN; o cadastro de webhooks aceita qualquer usuário autenticado | [09:36] Larissa; [09:37] Sofia | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |

## 8. Decisões e trade-offs principais

O raciocínio completo de cada decisão está no ADR.

| # | Decisão | Trade-off visível para o produto | ADR |
| --- | --- | --- | --- |
| DEC-01 | Evento gravado junto com a mudança de status, no banco atual | Nenhum evento perdido, mas a entrega não é instantânea | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) ([09:08] Larissa) |
| DEC-02 | Envio feito por um processo separado, que verifica novos eventos a cada 2 segundos | Atende a meta de 10 s sem infraestrutura nova; ordem só por pedido | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) ([09:09] Diego) |
| DEC-03 | 5 tentativas com intervalos crescentes e fila de falhas | Cobre indisponibilidades de horas; um evento pode chegar até cerca de 15 h depois | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) ([09:17] Larissa) |
| DEC-04 | Assinatura por endpoint com rotação | Segurança e raio de dano limitado; o cliente precisa implementar a verificação | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) ([09:22] Sofia) |
| DEC-05 | Entrega pelo menos uma vez | Envio simples; o cliente precisa deduplicar | [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) ([09:26] Larissa) |
| DEC-06 | Reuso dos padrões do projeto | Menos código novo; autorização por enquanto só por role | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) ([09:30] Larissa) |
| DEC-07 | O evento descreve o pedido no momento da mudança | Fidelidade ao momento; o cliente consulta a API para o estado atual | [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md) ([09:52] Larissa) |
| DEC-08 | O filtro de status é aplicado quando o evento nasce | Menos eventos guardados; mudar o filtro só vale daí em diante | [ADR-008](adrs/ADR-008-filtro-de-status-na-insercao.md) ([09:34] Bruno) |

## 9. Dependências

| # | Dependência | Origem |
| --- | --- | --- |
| DEP-01 | Portal de desenvolvedor com a documentação de integração, assinatura e deduplicação, escrito pelo PM | [09:26] Marcos; [09:40] Marcos |
| DEP-02 | Revisão de segurança da Sofia, com pelo menos dois dias úteis antes do deploy | [09:46] Sofia |
| DEP-03 | Sessão de revisão do design com Bruno e Diego antes de começar o código | [09:50] Larissa |
| DEP-04 | Clientes implementam a verificação da assinatura e a deduplicação por `X-Event-Id` | [09:20] Sofia; [09:25] Diego |
| DEP-05 | Confirmação do prazo com a Atlas | [09:47] Marcos |
| DEP-06 | MySQL já existente, sem infraestrutura nova | [09:07] Diego; `docker-compose.yml` |

## 10. Riscos e mitigação

Probabilidade e impacto são estimativas da redação. Proposta, validar com Marcos e Larissa. O risco de um cliente lento atrasar os demais e estourar a meta de 10 s (OBJ-01) é de arquitetura e está no [RFC](RFC.md#6-impacto-e-riscos) (R1). Os riscos de implementação estão no [FDD](FDD.md#13-riscos-e-mitigação).

| # | Risco | Probabilidade | Impacto | Mitigação | Origem |
| --- | --- | --- | --- | --- | --- |
| RISCO-01 | Perder a Atlas se a entrega atrasar; o prazo foi citado como “fim do trimestre” ([09:00] Marcos) e como “fim de novembro” ([09:45] Marcos) | Média | Alto | Estimativa de três sprints ([09:47] Larissa); confirmar o prazo com a Atlas ([09:47] Marcos); RFC Q6 | [09:00] Marcos; [09:45] Marcos |
| RISCO-02 | Cliente não deduplica e processa o mesmo evento duas vezes | Média | Médio | `X-Event-Id` e documentação “bem destacado no portal” ([09:26] Marcos) | [09:25] Sofia |
| RISCO-03 | Cliente fora do ar por mais de cerca de 15 horas deixa de receber eventos automaticamente | Baixa | Médio | Reprocessamento manual por ADMIN (RF-14); aviso por email avaliado na próxima fase (FORA-01) | [09:17] Marcos |
| RISCO-04 | Vazamento da secret pelo cliente | Média | Alto | Secret por endpoint e rotação com 24 h de convivência (RF-10); revisão de segurança (DEP-02) | [09:22] Diego |
| RISCO-05 | Usuário autenticado altera webhooks de um customer que não representa | Média | Alto | RFC Q12; endurecimento de permissões já previsto para depois (FORA-08) | `prisma/schema.prisma`; [09:37] Sofia |

## 11. Critérios de aceitação

Os critérios técnicos detalhados estão no [FDD](FDD.md#12-critérios-de-aceite-técnicos).

| # | Critério | Origem |
| --- | --- | --- |
| CA-01 | Um webhook https cadastrado para SHIPPED recebe o evento assinado em menos de 10 s quando um pedido do customer vira SHIPPED | [09:31] Marcos; [09:02] Marcos; [09:22] Sofia |
| CA-02 | Um webhook que não escolheu o status não recebe nada quando o pedido entra nele | [09:34] Bruno |
| CA-03 | Cadastro com URL `http://` é recusado | [09:23] Sofia |
| CA-04 | Um endpoint que volta depois de uma indisponibilidade de duas horas recebe os eventos do período | [09:16] Diego |
| CA-05 | Um evento que esgota as tentativas pode ser reprocessado por um ADMIN e não por um operador, e o reprocessamento registra quem o fez | [09:18] Diego; [09:36] Sofia |
| CA-06 | Depois da rotação, a secret nova é devolvida e a antiga continua válida por 24 horas | [09:21] Sofia |
| CA-07 | O histórico de entregas mostra sucesso ou falha, payload, resposta e tempo de resposta | [09:34] Marcos |
| CA-08 | Um evento reenviado chega com o mesmo `X-Event-Id` | [09:25] Diego |
| CA-09 | O evento não traz os itens do pedido | [09:43] Diego |
| CA-10 | A mudança de status do pedido funciona normalmente com o endpoint do cliente fora do ar | [09:04] Bruno |

## 12. Estratégia de testes e validação

| # | Etapa | Como | Origem |
| --- | --- | --- | --- |
| TST-01 | Testes de integração da API | Mesmo padrão de `tests/orders.test.ts` (supertest contra o app), com usuários OPERATOR e ADMIN criados por `bootstrapAuthenticatedUser` (`tests/helpers/factories.ts`) | `tests/orders.test.ts`; `tests/helpers/factories.ts` |
| TST-02 | Testes ponta a ponta, incluindo a integração no `order.service` | Mudança de status real → evento → entrega num endpoint de teste | [09:46] Larissa; o endpoint de teste é Proposta, validar com Larissa |
| TST-03 | Revisão de segurança | Sofia revisa “HMAC e geração de secret” antes do deploy | [09:46] Sofia |
| TST-04 | Revisão do design | Larissa, Bruno e Diego antes de codar | [09:50] Larissa |
| TST-05 | Validação da meta de latência | Acompanhar a métrica de latência do [FDD](FDD.md#9-observabilidade) depois da entrada em produção | [09:02] Marcos; Proposta, validar com Diego |
| TST-06 | Validação com os clientes solicitantes | Cada cliente confirma o recebimento e a verificação da assinatura no próprio ambiente | [09:00] Marcos; Proposta, validar com Marcos |
