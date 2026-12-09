# ADR-001: Padrão Outbox no MySQL

- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Relacionados:** [RFC](../RFC.md), [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-007](ADR-007-payload-snapshot-na-insercao.md), [ADR-008](ADR-008-filtro-de-status-na-insercao.md)

## Status

Aceito

## Contexto

Três clientes B2B pediram para ser notificados quando o status dos seus pedidos muda ([09:00] Marcos). A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que já roda dentro de `this.prisma.$transaction`: valida a transição, debita ou repõe estoque, atualiza `orders` e grava `order_status_history`.

Duas restrições saíram da reunião:

- A chamada HTTP ao cliente não pode ficar dentro dessa transação. Ela “já é pesada” ([09:04] Bruno) e, com o HTTP no meio, “qualquer cliente lento vai travar mudança de status pra outros pedidos” ([09:04] Bruno). Também não dá para desfazer a mudança de status porque o cliente está fora do ar ([09:04] Bruno).
- Não pode existir mudança de status sem evento: “Não pode ter caso de status mudar e evento não sair.” ([09:40] Bruno)

O time é pequeno ([09:07] Diego) e o único serviço de infraestrutura do projeto é o MySQL (`docker-compose.yml` sobe só `mysql:8.0`).

## Decisão

“Tá decidido então: outbox em MySQL.” ([09:08] Larissa)

1. Dentro da transação de `changeStatus`, além de atualizar `orders` e `order_status_history`, inserir uma linha na tabela `webhook_outbox` com o evento ([09:06] Diego; [09:40] Bruno).
2. Se a inserção na outbox falhar, a transação inteira faz rollback ([09:40] Bruno).
3. A inserção é feita por uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o client da transação corrente, chamada pelo `order.service` ([09:41] Bruno).
4. O envio HTTP fica com um worker separado que lê a outbox ([09:06] Diego), conforme o [ADR-002](ADR-002-worker-separado-em-polling.md).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Disparo HTTP síncrono no service de orders | “Síncrono não rola.” ([09:04] Bruno). Cliente lento trava a mudança de status de outros pedidos e cliente fora do ar obrigaria rollback da mudança ([09:04] Bruno). “Síncrono está fora de questão.” ([09:06] Diego) |
| Redis Streams ou similar | “a gente acabaria precisando subir mais infra” ([09:07] Larissa). “Subir Redis Cluster pra isso é overengineering.” ([09:07] Diego) |
| Injetar o repository de webhook no `OrderService` | Preferiu-se uma “função pura recebendo o tx. Não precisa injetar repository inteiro.” ([09:41] Diego) |

## Consequências

### Positivas

- Atomicidade entre status e evento: “se a transação principal commitou, o evento foi registrado, e se ela deu rollback, o evento some junto” ([09:06] Diego).
- Nenhuma infraestrutura nova: “Outbox no MySQL existente resolve.” ([09:07] Diego)
- A mudança de status deixa de depender da disponibilidade e da velocidade do cliente ([09:04] Bruno).
- O `OrderService` ganha só uma chamada de função; o construtor (`OrderRepository`, `PrismaClient`) não muda ([09:41] Diego; `src/modules/orders/order.service.ts`).

### Negativas

- A transação de `changeStatus` ganha mais uma escrita, e uma falha nessa escrita passa a impedir a mudança de status ([09:40] Bruno).
- A entrega deixa de ser imediata: depende do ciclo de leitura do worker ([ADR-002](ADR-002-worker-separado-em-polling.md)).
- A tabela cresce com o tempo; arquivar as linhas entregues ficou “fora do escopo dessa feature” ([09:08] Diego).

### Trade-off

Troca-se uma escrita a mais na transação de status e a entrega não imediata por consistência garantida entre mudança de status e evento, sem subir infraestrutura nova.
