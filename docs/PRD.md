# PRD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Versão | 1.0 |
| Responsável de produto | Marcos (Product Manager), que listou os requisitos na reunião ([09:31] Larissa) |
| Status | Rascunho para revisão |
| Origem | Reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário) |
| Documentos | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

## 1. Resumo e contexto

O OMS vai avisar os clientes B2B, por webhook, sempre que o status de um pedido deles mudar. Hoje esses clientes descobrem mudanças consultando a API repetidamente.

- O pedido formal veio de três clientes B2B: Atlas Comercial, MaxDistribuição e Nova Cargo ([09:00] Marcos).
- A feature é só de saída, da plataforma para o cliente: “Eles querem receber, não mandar.” ([09:02] Marcos)
- **Onde será implantada:** no sistema existente, o OMS em Node.js com MySQL (`package.json`, `prisma/schema.prisma`). Entra como um módulo novo da API ([09:27] Bruno) e um processo worker separado ([09:11] Diego), sem infraestrutura nova ([09:07] Diego).
- A proposta técnica está no [RFC](RFC.md) e o desenho de implementação no [FDD](FDD.md).

## 2. Problema e motivação

A reunião não priorizou os problemas: a coluna Prioridade é Proposta, validar com Marcos.

| # | Problema | Impacto | Prioridade | Origem |
| --- | --- | --- | --- | --- |
| PROB-01 | Os clientes ficam “batendo no GET /orders de tempos em tempos” para saber se algo mudou | A integração fica “lenta e cara pra eles” | Alta | [09:00] Marcos |
| PROB-02 | Sem a feature, a Atlas sinalizou que pode “migrar pro nosso concorrente” | Perda de um cliente B2B | Alta | [09:00] Marcos |
| PROB-03 | O OMS não tem nenhum mecanismo de notificação para fora: não há fila, eventos nem cliente HTTP no projeto | A feature precisa criar o caminho de saída do zero | Média | `package.json`; `docker-compose.yml` |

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

Cada requisito traz descrição, fluxo principal, fluxos alternativos e exceções, erros previstos e prioridade. Os fluxos ficam no nível de produto: contratos, payloads e códigos de erro estão no [FDD](FDD.md#6-contratos-públicos). A reunião não priorizou os requisitos, então a prioridade de cada um é Proposta, validar com Marcos.

#### RF-01 Cadastrar webhook

Cadastrar um webhook para um customer, informando a URL e a lista de status que quer receber ([09:31] Marcos).

**Fluxo principal**
- Um usuário do OMS que representa o cliente, autenticado com o JWT do sistema, informa o customer, a URL e os status ([09:32] Marcos).
- A plataforma grava o webhook ativo e devolve o cadastro com a secret gerada (RF-02).

**Fluxos alternativos e exceções**
- O customer vem na requisição, e não do JWT ([09:32] Larissa).

**Erros previstos**
- URL que não é https é recusada com erro de validação ([09:23] Sofia).
- Customer inexistente ou lista de status vazia são recusados. Proposta, validar com Bruno.

**Prioridade:** alta

#### RF-02 Secret gerada pela plataforma

A secret do webhook é gerada pela plataforma e devolvida na criação ([09:31] Marcos).

**Fluxo principal**
- No cadastro, a plataforma gera uma secret única para aquele webhook ([09:21] Sofia) e a devolve na resposta.

**Fluxos alternativos e exceções**
- Depois da criação, a secret só volta a aparecer na rotação (RF-10). Proposta, validar com Sofia (RFC Q11).

**Erros previstos**
- O cliente não informa secret, então não há erro de secret ausente.

**Prioridade:** alta

#### RF-03 Editar webhook

Editar um webhook ([09:33] Bruno).

**Fluxo principal**
- O usuário altera a URL, os status ou o estado ativo de um webhook existente. Os campos editáveis são Proposta, validar com Bruno.

**Fluxos alternativos e exceções**
- A nova lista de status só vale para mudanças de status posteriores, porque o filtro é aplicado quando o evento nasce ([09:34] Bruno).

**Erros previstos**
- Webhook inexistente.
- URL que não é https ([09:23] Sofia).

**Prioridade:** média

#### RF-04 Remover webhook

Remover um webhook ([09:33] Bruno).

**Fluxo principal**
- O usuário remove o webhook, que deixa de receber eventos novos.

**Fluxos alternativos e exceções**
- Eventos dele que ainda aguardavam envio não são enviados e vão para a fila de falhas. Proposta, validar com Bruno.

**Erros previstos**
- Webhook inexistente.

**Prioridade:** média

#### RF-05 Listar webhooks de um customer

Listar os webhooks de um customer ([09:33] Bruno).

**Fluxo principal**
- O usuário informa o customer e recebe a lista de webhooks dele, sem a secret. Ocultar a secret é Proposta, validar com Sofia (RFC Q11).

**Fluxos alternativos e exceções**
- Customer sem webhooks recebe lista vazia.

**Erros previstos**
- Identificador de customer inválido.

**Prioridade:** média

#### RF-06 Filtro de status por webhook

Cada webhook escolhe os status que quer receber; status fora da lista não gera envio ([09:33] Bruno; [09:34] Bruno).

**Fluxo principal**
- Ao mudar o status de um pedido, a plataforma seleciona só os webhooks do customer que escolheram aquele status ([09:33] Marcos).

**Fluxos alternativos e exceções**
- Se nenhum webhook do customer quer aquele status, nenhum evento é gerado ([09:34] Bruno).

**Erros previstos**
- PENDING não pode ser escolhido, porque nenhuma mudança de status leva a ele. Proposta, validar com Marcos (RFC Q13).

**Prioridade:** alta

#### RF-07 Evento de mudança de status

Ao mudar o status de um pedido, enviar o evento `order.status_changed` com dados do pedido e status de origem e destino, sem os itens ([09:43] Diego).

**Fluxo principal**
- O evento é registrado junto com a mudança de status ([09:06] Diego) e enviado ao endpoint de cada webhook interessado.
- O conteúdo descreve o pedido no momento da mudança ([09:52] Larissa).

**Fluxos alternativos e exceções**
- O cliente que quer os itens consulta `GET /orders/:id` depois ([09:43] Diego).

**Erros previstos**
- Evento acima de 64KB não é enviado ([09:24] Larissa).

**Prioridade:** alta

#### RF-08 Identificação do evento e do destino

Cada envio identifica o evento (`X-Event-Id`) e o cadastro de destino (`X-Webhook-Id`) ([09:25] Diego; [09:44] Sofia).

**Fluxo principal**
- Todo envio leva os dois identificadores.

**Fluxos alternativos e exceções**
- Reenvios do mesmo evento repetem o mesmo identificador, para o cliente deduplicar ([09:25] Diego).

**Erros previstos**
- Nenhum erro próprio.

**Prioridade:** alta

#### RF-09 Assinatura do envio

Cada envio é assinado para o cliente validar origem e integridade ([09:19] Sofia; [09:20] Sofia).

**Fluxo principal**
- A plataforma assina o corpo com a secret do webhook ([09:22] Sofia), e o cliente verifica a assinatura do lado dele ([09:20] Sofia).

**Fluxos alternativos e exceções**
- Durante uma rotação, a secret antiga segue válida por 24 h (RF-10). Como isso aparece na assinatura está em aberto (RFC Q5).

**Erros previstos**
- Assinatura que não confere indica adulteração ou origem falsa, e o cliente descarta a requisição. A orientação no portal é Proposta, validar com Sofia.

**Prioridade:** alta

#### RF-10 Rotação de secret

O cliente pede nova secret pela API, e a antiga continua válida por 24 horas ([09:21] Sofia).

**Fluxo principal**
- O cliente pede a rotação e recebe a secret nova; a antiga vale em paralelo por 24 horas e depois deixa de valer ([09:21] Sofia).

**Fluxos alternativos e exceções**
- Uma segunda rotação dentro das 24 horas derruba a secret mais antiga na hora. Proposta, validar com Sofia (detalhe no [FDD](FDD.md#65-rotacionar-secret)).

**Erros previstos**
- Webhook inexistente.

**Prioridade:** alta

#### RF-11 Histórico de entregas

O cliente consulta o histórico de entregas de um webhook: sucesso ou falha, payload, resposta e tempo de resposta ([09:34] Marcos).

**Fluxo principal**
- O cliente consulta os envios de um webhook, do mais recente para o mais antigo.

**Fluxos alternativos e exceções**
- Se a consulta mostra sempre os “últimos 100 webhooks” ([09:34] Marcos) ou é paginada está em aberto (RFC Q4).

**Erros previstos**
- Webhook inexistente.

**Prioridade:** média

#### RF-12 Retentativa automática

Envio que falha é repetido automaticamente, com intervalos crescentes ([09:15] Diego; [09:17] Larissa).

**Fluxo principal**
- Envio com erro, ou sem resposta em 10 segundos ([09:42] Diego), é repetido depois de 1 min, 5 min, 30 min, 2 h e 12 h ([09:17] Larissa).

**Fluxos alternativos e exceções**
- Por isso o cliente pode receber o mesmo evento mais de uma vez ([09:24] Diego).

**Erros previstos**
- Nenhum erro para o usuário; cada falha fica no histórico (RF-11).

**Prioridade:** alta

#### RF-13 Guarda das falhas permanentes

Evento que esgota as tentativas fica guardado com payload, motivo e horário da falha ([09:18] Diego).

**Fluxo principal**
- Esgotadas as tentativas, o evento sai da fila de envio e fica guardado numa fila de falhas ([09:18] Diego).

**Fluxos alternativos e exceções**
- Evento acima de 64KB ou de webhook removido vai direto para a fila de falhas, sem envio. Proposta, validar com Diego (RFC Q8).

**Erros previstos**
- Nenhum erro para o usuário.

**Prioridade:** alta

#### RF-14 Reprocessamento manual

Um ADMIN pode reprocessar manualmente um evento guardado como falha ([09:18] Diego; [09:36] Larissa).

**Fluxo principal**
- O ADMIN pede o reprocessamento, e o evento volta para a fila de envio como pendente ([09:18] Diego).

**Fluxos alternativos e exceções**
- Um evento já reprocessado não é reprocessado de novo. Proposta, validar com Diego.

**Erros previstos**
- Usuário sem role ADMIN é recusado ([09:36] Sofia).
- Evento inexistente na fila de falhas.

**Prioridade:** alta

#### RF-15 Registro de quem reprocessou

Todo reprocessamento registra quem o executou ([09:36] Sofia).

**Fluxo principal**
- Cada reprocessamento grava no log o usuário que o pediu, para auditoria ([09:36] Sofia).

**Fluxos alternativos e exceções**
- Nenhum.

**Erros previstos**
- Nenhum erro próprio.

**Prioridade:** alta

## 7. Requisitos não funcionais

Cada requisito aponta o ADR ou a seção do FDD que o detalha.

**Performance**
- **RNF-01** Entrega abaixo de 10 segundos após a mudança de status ([09:02] Marcos; [ADR-002](adrs/ADR-002-worker-separado-em-polling.md)).
- **RNF-08** O endpoint do cliente tem 10 segundos para responder; depois disso conta como falha ([09:42] Diego; [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md)).

**Disponibilidade**
- **RNF-02** A mudança de status do pedido não depende da disponibilidade nem da velocidade do cliente ([09:04] Bruno; [ADR-001](adrs/ADR-001-outbox-no-mysql.md)).
- **RNF-12** Com o worker parado, os eventos continuam registrados e são enviados quando ele volta ([09:06] Diego; [ADR-002](adrs/ADR-002-worker-separado-em-polling.md)). A meta de 99,9% do tempo com o worker no ar, por mês, é Proposta, validar com Diego: a reunião não definiu meta de disponibilidade.

**Segurança e autorização**
- **RNF-05** Assinatura HMAC-SHA256 com secret única por endpoint ([09:22] Sofia; [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)).
- **RNF-06** URL do webhook obrigatoriamente https; http é recusado com erro de validação ([09:23] Sofia; [FDD](FDD.md#71-erros-da-api-http)).
- **RNF-11** Reprocessamento exige role ADMIN; o cadastro de webhooks aceita qualquer usuário autenticado ([09:36] Larissa; [09:37] Sofia; [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)).

**Confiabilidade e integridade de dados**
- **RNF-03** Não pode haver mudança de status sem evento ([09:40] Bruno; [ADR-001](adrs/ADR-001-outbox-no-mysql.md)).
- **RNF-04** Entrega pelo menos uma vez; o cliente pode receber o mesmo evento mais de uma vez e deduplica pelo identificador ([09:24] Diego; [09:25] Diego; [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md)).
- **RNF-09** Novas tentativas por quase 15 horas entre a primeira falha e a última tentativa; depois disso, a falha é considerada permanente ([09:17] Diego; [09:17] Marcos; [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md)).
- **RNF-10** Ordem de entrega garantida só por pedido, enquanto houver um único worker ([09:13] Larissa; [ADR-002](adrs/ADR-002-worker-separado-em-polling.md)).

**Limites**
- **RNF-07** Payload de até 64KB; acima disso, erro em vez de envio ([09:24] Larissa; [FDD](FDD.md#52-processamento-pelo-worker)).

**Observabilidade**
- **RNF-13** Todo envio fica registrado no histórico de entregas (RF-11) e nos logs estruturados do Pino já usado no projeto ([09:29] Bruno; [FDD](FDD.md#9-observabilidade)).

## 8. Arquitetura e abordagem

A visão de arquitetura está no [RFC](RFC.md#3-proposta-técnica). Aqui fica o resumo para produto.

**Abordagem**
- O evento é gravado numa tabela de saída (outbox) no MySQL existente, na mesma transação da mudança de status, e um worker em processo separado faz o envio ([09:06] Diego; [09:11] Diego).

**Componentes**
- Módulo de webhooks na API, com cadastro, histórico e reprocessamento ([09:27] Bruno).
- Worker com entry point próprio, `src/worker.ts`, a criar ([09:11] Larissa).
- Tabelas novas no MySQL: outbox ([09:06] Diego), fila de falhas ([09:18] Diego) e configuração de webhooks ([09:21] Bruno).

**Integrações**
- Serviço de pedidos: a mudança de status registra o evento ([09:40] Bruno; `src/modules/orders/order.service.ts`).
- Endpoints https dos clientes, que recebem um POST com JSON ([09:23] Sofia; [09:44] Diego).
- Portal de desenvolvedor, com a documentação de integração (DEP-01).

## 9. Decisões e trade-offs principais

O raciocínio completo de cada decisão está no ADR.

| # | Decisão | Justificativa | Trade-off visível para o produto | ADR |
| --- | --- | --- | --- | --- |
| DEC-01 | Evento gravado junto com a mudança de status, no banco atual | Se a mudança de status foi salva, o evento também foi | Nenhum evento perdido, mas a entrega não é instantânea | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) ([09:08] Larissa) |
| DEC-02 | Envio feito por um processo separado, que verifica novos eventos a cada 2 segundos | Reiniciar a API não para o envio, e 2 segundos cabem na meta de 10 | Atende a meta de 10 s sem infraestrutura nova; ordem só por pedido | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) ([09:09] Diego) |
| DEC-03 | 5 tentativas com intervalos crescentes e fila de falhas | Cobre indisponibilidades comuns sem deixar evento pendurado para sempre | Cobre indisponibilidades de horas; um evento pode chegar até cerca de 15 h depois | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) ([09:17] Larissa) |
| DEC-04 | Assinatura por endpoint com rotação | O cliente confirma origem e integridade, e o vazamento de uma secret não expõe as outras | Segurança e raio de dano limitado; o cliente precisa implementar a verificação | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) ([09:22] Sofia) |
| DEC-05 | Entrega pelo menos uma vez | Entrega exatamente uma vez exigiria coordenação dos dois lados | Envio simples; o cliente precisa deduplicar | [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) ([09:26] Larissa) |
| DEC-06 | Reuso dos padrões do projeto | O projeto já tem padrão de módulos, erros, logs e autorização | Menos código novo; autorização por enquanto só por role | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) ([09:30] Larissa) |
| DEC-07 | O evento descreve o pedido no momento da mudança | O evento reflete o estado de quando o status mudou | Fidelidade ao momento; o cliente consulta a API para o estado atual | [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md) ([09:52] Larissa) |
| DEC-08 | O filtro de status é aplicado quando o evento nasce | Evita guardar eventos que ninguém vai receber | Menos eventos guardados; mudar o filtro só vale daí em diante | [ADR-008](adrs/ADR-008-filtro-de-status-na-insercao.md) ([09:34] Bruno) |

## 10. Dependências

| # | Tipo | Dependência | Origem |
| --- | --- | --- | --- |
| DEP-01 | Organizacional | Portal de desenvolvedor com a documentação de integração, assinatura e deduplicação, escrito pelo PM | [09:26] Marcos; [09:40] Marcos |
| DEP-02 | Organizacional | Revisão de segurança da Sofia, com pelo menos dois dias úteis antes do deploy | [09:46] Sofia |
| DEP-03 | Organizacional | Sessão de revisão do design com Bruno e Diego antes de começar o código | [09:50] Larissa |
| DEP-04 | Externa | Clientes implementam a verificação da assinatura e a deduplicação por `X-Event-Id` | [09:20] Sofia; [09:25] Diego |
| DEP-05 | Externa | Confirmação do prazo com a Atlas | [09:47] Marcos |
| DEP-06 | Técnica | MySQL já existente, sem infraestrutura nova | [09:07] Diego; `docker-compose.yml` |

## 11. Riscos e mitigação

Probabilidade e impacto são estimativas da redação, e os planos de contingência sem fonte são Proposta; validar com Marcos e Larissa. O risco de um cliente lento atrasar os demais e estourar a meta de 10 s (OBJ-01) é de arquitetura e está no [RFC](RFC.md#6-impacto-e-riscos) (R1). Os riscos de implementação estão no [FDD](FDD.md#13-riscos-e-mitigação).

#### RISCO-01 Perder a Atlas se a entrega atrasar

- **Origem:** [09:00] Marcos; [09:45] Marcos
- **Probabilidade:** média
- **Impacto:** alto. O prazo foi citado como “fim do trimestre” ([09:00] Marcos) e como “fim de novembro” ([09:45] Marcos).
- **Mitigação:**
  - Estimativa de três sprints com a revisão de segurança incluída ([09:47] Larissa).
  - Confirmar o prazo com a Atlas ([09:47] Marcos) e fechar a RFC Q6.
- **Plano de contingência:** combinar com a Atlas uma entrega em duas partes, primeiro cadastro, envio assinado e retentativa (RF-01, RF-02, RF-06 a RF-09, RF-12 e RF-13), depois o restante. Proposta, validar com Marcos.

#### RISCO-02 Cliente não deduplica e processa o mesmo evento duas vezes

- **Origem:** [09:25] Sofia
- **Probabilidade:** média
- **Impacto:** médio
- **Mitigação:**
  - `X-Event-Id` em todo envio ([09:25] Diego).
  - Documentação “bem destacado no portal” ([09:26] Marcos).
- **Plano de contingência:** o suporte usa o histórico de entregas (RF-11) para mostrar ao cliente quais envios repetiram o mesmo evento. Proposta, validar com Marcos.

#### RISCO-03 Cliente fora do ar por mais de cerca de 15 horas deixa de receber eventos automaticamente

- **Origem:** [09:17] Marcos
- **Probabilidade:** baixa
- **Impacto:** médio, aceito pelo PM na reunião ([09:17] Marcos)
- **Mitigação:**
  - Janela de quase 15 horas de novas tentativas (RNF-09).
  - Aviso por email avaliado na próxima fase (FORA-01).
- **Plano de contingência:** um ADMIN reprocessa os eventos do cliente que ficaram na fila de falhas (RF-14).

#### RISCO-04 Vazamento da secret pelo cliente

- **Origem:** [09:22] Diego
- **Probabilidade:** média
- **Impacto:** alto
- **Mitigação:**
  - Secret por endpoint, que limita o dano a um webhook ([09:21] Sofia).
  - Revisão de segurança antes do deploy (DEP-02).
- **Plano de contingência:** o cliente rotaciona a secret pela API (RF-10); se a secret vazada ainda estiver nas 24 horas de convivência, uma segunda rotação a derruba. Proposta, validar com Sofia.

#### RISCO-05 Usuário autenticado altera webhooks de um customer que não representa

- **Origem:** `prisma/schema.prisma`; [09:37] Sofia
- **Probabilidade:** média
- **Impacto:** alto
- **Mitigação:**
  - Definir o escopo de acesso (RFC Q12).
  - Endurecer as permissões, como já previsto para depois (FORA-08).
- **Plano de contingência:** desativar o webhook afetado (RF-03) e conferir o cadastro com o cliente. Proposta, validar com Sofia.

## 12. Critérios de aceitação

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

## 13. Estratégia de testes e validação

**Tipos de teste obrigatórios**

| # | Tipo | Como | Origem |
| --- | --- | --- | --- |
| TST-01 | Testes de integração da API | Mesmo padrão de `tests/orders.test.ts` (supertest contra o app), com usuários OPERATOR e ADMIN criados por `bootstrapAuthenticatedUser` (`tests/helpers/factories.ts`) | `tests/orders.test.ts`; `tests/helpers/factories.ts` |
| TST-02 | Testes ponta a ponta, incluindo a integração no `order.service` | Mudança de status real, depois evento, depois entrega num endpoint de teste | [09:46] Larissa; o endpoint de teste é Proposta, validar com Larissa |
| TST-03 | Revisão de segurança | Sofia revisa “HMAC e geração de secret” antes do deploy | [09:46] Sofia |

**Estratégia de validação**

| # | Etapa | Como | Origem |
| --- | --- | --- | --- |
| TST-04 | Revisão do design | Larissa, Bruno e Diego antes de codar | [09:50] Larissa |
| TST-05 | Validação da meta de latência | Acompanhar a métrica de latência do [FDD](FDD.md#9-observabilidade) depois da entrada em produção | [09:02] Marcos; Proposta, validar com Diego |
| TST-06 | Validação com os clientes solicitantes | Cada cliente confirma o recebimento e a verificação da assinatura no próprio ambiente | [09:00] Marcos; Proposta, validar com Marcos |
