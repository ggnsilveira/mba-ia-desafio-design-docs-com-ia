# ADR-008: Filtro de status aplicado na inserção da outbox

- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário)
- **Decisores:** Bruno (Pedidos), Diego (Plataforma), Marcos (PM)
- **Relacionados:** [RFC](../RFC.md), [ADR-001](ADR-001-outbox-no-mysql.md)

## Status

Aceito

## Contexto

Cada webhook escolhe os status que quer receber: “Filtro de eventos é uma lista dos status que o webhook quer ouvir. Tipo "só quero saber quando vira SHIPPED e DELIVERED"” ([09:33] Marcos). Os status possíveis são os do enum `OrderStatus` em `prisma/schema.prisma` (PENDING, PAID, PROCESSING, SHIPPED, DELIVERED, CANCELLED).

A dúvida foi onde aplicar o filtro: “Filtra na inserção do outbox ou na hora de mandar?” ([09:34] Diego)

## Decisão

“Na inserção. Se nenhum webhook do customer quer aquele status, nem insere. Economiza linha na tabela.” ([09:34] Bruno); “Concordo.” ([09:34] Diego)

## Alternativas consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Filtrar na hora de mandar, no worker ([09:34] Diego) | Inseriria linhas que nenhum webhook quer; filtrar na inserção “Economiza linha na tabela.” ([09:34] Bruno) |

## Consequências

### Positivas

- A outbox só recebe eventos com pelo menos um destino interessado ([09:34] Bruno).
- O worker não precisa avaliar filtros.

### Negativas

- A leitura dos webhooks do customer acontece dentro da transação de `changeStatus` ([ADR-001](ADR-001-outbox-no-mysql.md)).
- Uma mudança no filtro só vale para eventos inseridos depois dela.
- Se a outbox terá uma linha por evento ou uma por par evento/webhook é a questão Q7 do [RFC](../RFC.md).
- PENDING só é gravado na criação do pedido, fora de `changeStatus` (`src/modules/orders/order.service.ts`), e nenhuma transição leva a PENDING (`src/modules/orders/order.status.ts`). Um filtro com PENDING nunca dispara; é a questão Q13 do [RFC](../RFC.md).

### Trade-off

Uma consulta a mais na transação de status, em troca de uma outbox menor e de um worker mais simples.
