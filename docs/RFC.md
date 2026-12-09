# RFC — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Autoria | Larissa (Tech Lead), responsável por abrir o doc de design da feature ([09:50] Larissa) |
| Status | Em revisão |
| Data | Reunião de origem: quinta-feira, 09:00. A transcrição não registra a data do calendário |
| Revisores | Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança). Bruno e Diego revisam o design com Larissa antes do código ([09:50] Larissa); Sofia revisa a segurança antes do deploy ([09:46] Sofia) |
| Documentos | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

## 1. Resumo (TL;DR)

Propomos notificar os clientes B2B por webhooks de saída sempre que o status de um pedido muda. O evento é gravado numa outbox no MySQL na mesma transação da mudança de status. Um worker em processo separado lê essa outbox por polling, assina cada envio com HMAC-SHA256 e entrega com garantia at-least-once, com retry por backoff e DLQ. A proposta não exige infraestrutura nova e reusa os padrões do projeto. Ficam em aberto 14 questões; as que mais pesam no desenho são a granularidade da outbox (Q7), o tratamento de eventos presos em processamento (Q9) e a mecânica de rotação da secret (Q5).

## 2. Contexto e problema

- Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser notificados quando o status dos seus pedidos muda ([09:00] Marcos).
- Hoje eles consultam `GET /orders` periodicamente, o que deixa a integração “lenta e cara pra eles” ([09:00] Marcos). A rota existe em `src/modules/orders/order.routes.ts`.
- Para eles, “qualquer coisa abaixo de 10 segundos já é "tempo real"” ([09:02] Marcos).
- O fluxo é só de saída: “Eles querem receber, não mandar.” ([09:02] Marcos)
- A Atlas sinalizou que pode migrar para um concorrente se a entrega atrasar ([09:00] Marcos).
- O OMS não tem mecanismo de saída: o `package.json` não tem fila, cliente HTTP nem barramento de eventos, e o `docker-compose.yml` sobe só o MySQL.
- A mudança de status (`OrderService.changeStatus` em `src/modules/orders/order.service.ts`) já é uma transação “pesada” ([09:04] Bruno) que atualiza o pedido, grava o histórico e mexe no estoque. Uma chamada HTTP ali dentro travaria a mudança de status de outros pedidos ([09:04] Bruno).

## 3. Proposta técnica

```mermaid
flowchart LR
    A["PATCH /orders/:id/status"] --> B["OrderService.changeStatus<br/>(transação)"]
    B -- "mesma transação" --> C[("webhook_outbox")]
    W["Worker<br/>src/worker.ts"] -- "polling" --> C
    W -- "POST assinado" --> E["Endpoint do cliente"]
    W -- "falha permanente" --> D[("webhook_dead_letter")]
    ADM["ADMIN: replay"] --> D
    D -. "recoloca como pendente" .-> C
```

| Parte | O que propomos | Decisão |
| --- | --- | --- |
| Registro do evento | `changeStatus` chama `publishWebhookEvent(tx, …)` e grava o evento na outbox dentro da mesma transação; falha na outbox desfaz a mudança de status | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) ([09:08] Larissa; [09:40] Bruno) |
| Conteúdo do evento | Payload montado e congelado no momento da mudança | [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md) ([09:52] Larissa) |
| Filtro | Só entra na outbox o status que algum webhook do customer quer receber | [ADR-008](adrs/ADR-008-filtro-de-status-na-insercao.md) ([09:34] Bruno) |
| Leitura e envio | Worker único, em processo próprio, lendo a outbox por polling | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) ([09:09] Diego) |
| Autenticidade | HMAC-SHA256 do corpo com secret por endpoint, rotacionável | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) ([09:22] Sofia) |
| Garantia de entrega | At-least-once; o cliente deduplica por `X-Event-Id` | [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) ([09:26] Larissa) |
| Falhas | Retry com backoff, teto de tentativas e DLQ em tabela separada com replay manual | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) ([09:17] Larissa) |
| Código | Módulo `src/modules/webhooks` nos padrões do projeto (AppError, Pino, Zod, `requireRole`, UUID) | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) ([09:30] Larissa) |

A API pública da feature cobre:

- cadastro de webhook com url e lista de status, com secret gerada pela plataforma ([09:31] Marcos);
- edição, remoção e listagem dos webhooks de um customer ([09:33] Bruno);
- rotação de secret ([09:21] Sofia);
- histórico de entregas por webhook ([09:34] Marcos);
- replay administrativo da DLQ ([09:18] Diego).

Contratos, fluxos, erros e observabilidade ficam no [FDD](FDD.md). O que está fora do escopo fica no [PRD](PRD.md).

## 4. Alternativas consideradas

O raciocínio completo de cada descarte está no ADR indicado.

| # | Alternativa | Trade-off que levou ao descarte | Registro |
| --- | --- | --- | --- |
| ALT-01 | Disparo HTTP síncrono no service de orders | Cliente lento trava a mudança de status de outros pedidos; cliente fora do ar obrigaria rollback da mudança ([09:04] Bruno) | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| ALT-02 | Redis Streams ou similar | Exige subir infraestrutura nova ([09:07] Larissa); “overengineering” para um time pequeno ([09:07] Diego) | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| ALT-03 | Trigger no banco para notificar o worker | MySQL não tem NOTIFY/LISTEN; trigger não avisa processo externo ([09:09] Diego) | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| ALT-04 | Worker dentro do processo da API | Reinício da API derruba o worker ([09:11] Diego) | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| ALT-05 | Exactly-once | Exige coordenação dos dois lados e é muito mais complexo ([09:25] Diego) | [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) |
| ALT-06 | Retry indefinido | Evento pendurado para sempre se o cliente some ([09:15] Diego) | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| ALT-07 | 3 tentativas | “3 é pouco.” Com três, “a gente retentaria três vezes em 30 minutos e mataria” ([09:16] Diego), sem cobrir uma manutenção de duas horas ([09:16] Diego) | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| ALT-08 | Falha permanente como status na própria outbox | Tabela separada mantém a outbox limpa e serve de evidência ([09:18] Diego) | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| ALT-09 | Secret global da plataforma | “Senão se vaza uma, vaza tudo.” ([09:21] Sofia) | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| ALT-10 | Renderizar o payload na hora do envio | O evento deixaria de refletir o pedido no momento da mudança ([09:52] Larissa) | [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md) |
| ALT-11 | Filtrar status na hora de mandar | Filtrar na inserção “Economiza linha na tabela.” ([09:34] Bruno) | [ADR-008](adrs/ADR-008-filtro-de-status-na-insercao.md) |

## 5. Questões em aberto

| # | Questão | Origem | Quem decide |
| --- | --- | --- | --- |
| Q1 | Rate limiting de envio por cliente ([09:38] Diego). Ficou como “observar e decidir depois” ([09:39] Larissa) | [09:38] Diego; [09:39] Larissa | Diego, Larissa |
| Q2 | As “5 tentativas” ([09:17] Larissa) incluem o envio inicial? Com 5 intervalos (1m/5m/30m/2h/12h) e “quase 15 horas entre primeira falha e última tentativa” ([09:17] Diego), a conta só fecha se o envio inicial não for contado | [09:17] Larissa; [09:17] Diego | Diego, Larissa |
| Q3 | O `customer_id` vai no body ou no path? Só ficou decidido que “Não vem do JWT”. O FDD propõe body no cadastro e path na listagem | [09:32] Larissa | Bruno, Larissa |
| Q4 | O histórico de entregas mostra sempre os “últimos 100 webhooks” ou é paginado? | [09:34] Marcos | Marcos |
| Q5 | Como a secret antiga continua “válida por 24 horas em paralelo” num envio que parte da plataforma: duas assinaturas, ou assinatura com a antiga até a troca? | [09:21] Sofia | Sofia |
| Q6 | Prazo do cliente: “até fim do trimestre” ([09:00] Marcos) ou “fim de novembro” ([09:45] Marcos)? A estimativa é de três sprints ([09:47] Larissa) | [09:00] Marcos; [09:45] Marcos; [09:47] Larissa | Marcos, Larissa |
| Q7 | Granularidade da outbox: uma linha por evento ou por par evento/webhook? O filtro é por webhook ([09:33] Bruno), o header traz `X-Webhook-Id` ([09:44] Sofia) e o event_id é “único por evento” ([09:25] Diego) | [09:33] Bruno; [09:44] Sofia; [09:25] Diego | Diego, Bruno |
| Q8 | Onde aplicar o limite de 64KB e o que fazer com o evento que estoura. Se for na inserção, dentro da transação, derrubaria a mudança de status | [09:24] Larissa; [09:40] Bruno | Larissa, Sofia |
| Q9 | O que acontece com eventos em “processando” se o worker cair no meio do envio | [09:08] Diego | Diego |
| Q10 | Um evento em espera de retry pode ser ultrapassado pelo evento seguinte do mesmo pedido? Isso afeta a “ordering implícita por order_id” | [09:12] Diego; [09:15] Diego | Diego |
| Q11 | O que entra no HMAC além do corpo (por exemplo `X-Timestamp`), a codificação do `X-Signature` e como guardar a secret de forma recuperável | [09:22] Sofia; [09:44] Diego | Sofia |
| Q12 | Escopo de acesso: `User` não tem vínculo com `Customer` (`prisma/schema.prisma`) e o CRUD aceita qualquer role autenticada, então qualquer usuário gere webhooks de qualquer customer | [09:32] Marcos; [09:37] Sofia | Sofia |
| Q13 | O evento cobre a criação do pedido? PENDING só é gravado em `create`, fora de `changeStatus` (`src/modules/orders/order.service.ts`), e nenhuma transição leva a PENDING (`src/modules/orders/order.status.ts`) | [09:33] Marcos | Marcos, Bruno |
| Q14 | O que significa o estado “falhou” da outbox ([09:08] Diego)? A falha permanente vai para a DLQ ([09:15] Diego), mas não foi dito se “falhou” é a espera do próximo retry ou outra coisa. O FDD propõe a primeira leitura | [09:08] Diego; [09:15] Diego | Diego |

## 6. Impacto e riscos

**Impacto no sistema e no time**

- `OrderService.changeStatus` ganha a chamada a `publishWebhookEvent` dentro da transação ([09:41] Bruno; `src/modules/orders/order.service.ts`).
- Novo módulo `src/modules/webhooks` ([09:27] Bruno) e novas tabelas no MySQL: outbox ([09:06] Diego), dead letter ([09:18] Diego) e configuração de webhooks ([09:21] Bruno).
- Novo processo para publicar e operar: `src/worker.ts` com `npm run worker` ([09:11] Larissa).
- Os clientes precisam verificar a assinatura ([09:20] Sofia) e deduplicar eventos ([09:25] Diego). O PM documenta isso no portal de desenvolvedor ([09:26] Marcos; [09:40] Marcos).
- Estimativa: três sprints com a revisão de segurança incluída no fim ([09:47] Larissa), e pelo menos dois dias úteis de revisão ([09:46] Sofia).

**Riscos**

Aqui ficam os riscos que nascem das decisões de arquitetura. Os riscos de produto (prazo da Atlas, cliente que não deduplica, indisponibilidade acima de 15 h, vazamento de secret e acesso a webhooks de outro customer) estão no [PRD](PRD.md#10-riscos-e-mitigação), e os de implementação no [FDD](FDD.md#13-riscos-e-mitigação).

| # | Risco | Origem | Mitigação |
| --- | --- | --- | --- |
| R1 | Um cliente lento consome até 10 s de timeout por envio ([09:42] Diego), e o worker único processa em sequência ([09:12] Diego). Isso pode atrasar eventos de outros clientes além da meta de 10 s ([09:02] Marcos) | Tensão entre as decisões; não discutida na reunião | Proposta, validar com Diego: medir a latência entre a mudança de status e a entrega (ver observabilidade no [FDD](FDD.md)) e reabrir a decisão de múltiplos workers, adiada em [09:13] Diego, se a meta for violada |
| R2 | Perda de ordem se a operação escalar para vários workers | [09:12] Diego | Worker único e limitação documentada ([09:13] Larissa); particionar por `order_id` ou lock pessimista no futuro ([09:13] Diego) |

## 7. Decisões relacionadas

- [ADR-001 — Padrão Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker em processo separado, lendo a outbox por polling](adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003 — Retry com backoff e DLQ em tabela separada](adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004 — Assinatura HMAC-SHA256 com secret por endpoint e rotação](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005 — Garantia at-least-once com X-Event-Id](adrs/ADR-005-at-least-once-com-x-event-id.md)
- [ADR-006 — Reuso dos padrões existentes do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007 — Payload do evento gravado como snapshot na inserção](adrs/ADR-007-payload-snapshot-na-insercao.md)
- [ADR-008 — Filtro de status aplicado na inserção da outbox](adrs/ADR-008-filtro-de-status-na-insercao.md)
