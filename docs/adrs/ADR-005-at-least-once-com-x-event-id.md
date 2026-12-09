# ADR-005: Garantia at-least-once com `X-Event-Id`

- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Sofia (Segurança), Marcos (PM), Bruno (Pedidos)
- **Relacionados:** [RFC](../RFC.md), [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-e-dlq.md)

## Status

Aceito

## Contexto

Com outbox e retentativas ([ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-e-dlq.md)), um mesmo evento pode ser enviado mais de uma vez: “Pode acontecer de o cliente receber o mesmo evento duas vezes.” ([09:24] Diego). O cliente precisa de um jeito de reconhecer a repetição: “E como ele diferencia?” ([09:25] Bruno)

## Decisão

“At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão.” ([09:26] Larissa)

1. A plataforma garante entrega at-least-once ([09:24] Diego).
2. Cada evento recebe um UUID “gerado quando o evento entra na outbox. É único por evento.” ([09:25] Diego)
3. O UUID vai no header `X-Event-Id` ([09:25] Diego; [09:44] Diego).
4. O cliente deduplica pelo event_id do lado dele ([09:25] Diego).
5. O PM documenta esse comportamento “bem destacado no portal de desenvolvedor pros clientes” ([09:26] Marcos).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Exactly-once | “exigiria coordenação dos dois lados e fica muito mais complexo” ([09:25] Diego) |

## Consequências

### Positivas

- Segue o padrão de mercado: “Stripe faz assim, GitHub faz assim.” ([09:25] Diego)
- A plataforma pode reenviar sem medo depois de timeout ou falha, porque a duplicata é identificável ([09:25] Diego).

### Negativas

- “Isso joga responsabilidade pro cliente.” ([09:25] Sofia). O cliente precisa guardar os event_id já processados.
- Depende de documentação clara no portal de desenvolvedor ([09:26] Marcos).

### Trade-off

A complexidade da deduplicação passa para o cliente, em troca de um envio simples e de nenhuma coordenação entre as duas partes.
