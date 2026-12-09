# ADR-007: Payload do evento gravado como snapshot na inserção

- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Relacionados:** [RFC](../RFC.md), [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-e-dlq.md)

## Status

Aceito

## Contexto

O payload leva dados do pedido, como `order_number`, `from_status`, `to_status` e `total_cents` ([09:43] Diego). Entre a inserção na outbox e a última tentativa podem se passar quase 15 horas ([09:17] Diego), e o pedido pode mudar nesse meio-tempo. A pergunta foi: “o evento da outbox guarda o payload renderizado já, ou guarda só order_id e renderiza na hora do envio?” ([09:51] Bruno)

## Decisão

O payload é renderizado no momento da inserção na outbox e guardado pronto: “Eu prefiro renderizado já, na hora da inserção.” ([09:52] Larissa); “Concordo, snapshot na inserção.” ([09:52] Diego); “Beleza, snapshot. Decidido.” ([09:52] Bruno)

## Alternativas consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Guardar só `order_id` e renderizar na hora do envio ([09:51] Bruno) | Se o pedido muda depois, o evento deixaria de refletir o momento da mudança: “Senão tem caso esquisito.” ([09:52] Larissa) |

## Consequências

### Positivas

- “Se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou.” ([09:52] Larissa)
- Retentativas e replay mandam o mesmo conteúdo da primeira tentativa, porque o payload já está gravado.

### Negativas

- O payload passa a ser montado dentro da transação de `changeStatus` ([ADR-001](ADR-001-outbox-no-mysql.md)).
- Cada linha da outbox guarda o payload inteiro. Onde aplicar o limite de 64KB ([09:24] Larissa) é a questão Q8 do [RFC](../RFC.md).

### Trade-off

Mais dados por linha e trabalho dentro da transação de status, em troca de eventos que descrevem fielmente o momento da mudança.
