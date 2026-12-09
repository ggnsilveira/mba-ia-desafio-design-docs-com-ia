# ADR-002: Worker em processo separado, lendo a outbox por polling

- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM)
- **Relacionados:** [RFC](../RFC.md), [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-e-dlq.md)

## Status

Aceito

## Contexto

A outbox do [ADR-001](ADR-001-outbox-no-mysql.md) precisa de um leitor que dispare as chamadas HTTP. Para os clientes, “qualquer coisa abaixo de 10 segundos já é "tempo real"” ([09:02] Marcos).

Hoje o projeto tem um único entry point, `src/server.ts`, que sobe a API Express e encerra com `prisma.$disconnect()` em SIGINT/SIGTERM. O `PrismaClient` é criado uma vez por processo em `src/config/database.ts`. O `package.json` não tem script de worker.

## Decisão

1. O worker lê a outbox por polling: “A cada 2 segundos, busca os eventos pendentes mais antigos, processa, marca.” ([09:09] Diego). Larissa registrou como decisão: “Worker em polling, 2s.” ([09:10] Larissa)
2. O worker roda “como processo separado, não dentro da mesma instância da API” ([09:11] Diego).
3. Ganha entry point próprio, no molde de `src/server.ts`: “criar um src/worker.ts e um script "npm run worker"” ([09:11] Larissa). A lógica de processamento fica dentro do módulo `src/modules/webhooks/` ([09:28] Bruno).
4. Mesmo banco e mesma stack ([09:11] Diego), com `PrismaClient` próprio: “Mesmo banco, mesma DATABASE_URL, mas instância nova porque é outro processo Node.” ([09:30] Bruno)
5. Um único worker. Ele processa em ordem de `created_at` da outbox, com “ordering implícita por order_id” ([09:12] Diego).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Trigger do banco para ser mais reativo ([09:09] Bruno) | “MySQL não tem listener nativo tipo o NOTIFY/LISTEN do Postgres.” A trigger “só executa SQL” e avisar o worker exigiria improviso ([09:09] Diego) |
| Worker dentro do processo da API | “Senão se a API reinicia, perde o worker.” ([09:11] Diego) |
| Reusar a instância de `PrismaClient` da API ([09:29] Diego) | “PrismaClient é por processo.” ([09:30] Bruno) |
| Vários workers em paralelo | Adiado. Perde a garantia de ordem; particionar por `order_id` ou usar lock pessimista “é problema do futuro, não agora” ([09:13] Diego) |

## Consequências

### Positivas

- Atende a meta de latência: “Polling de 2 segundos atende o requisito de "abaixo de 10 segundos" tranquilo.” ([09:09] Diego)
- Reinício ou deploy da API não interrompe as entregas ([09:11] Diego).
- Nada de infraestrutura nova: mesmo banco e mesma stack ([09:11] Diego).

### Negativas

- Ordem garantida só por `order_id` e só enquanto houver um único worker. É “limitação conhecida” ([09:13] Larissa). Os clientes não pediram ordem global ([09:14] Marcos).
- Um único worker processa todos os clientes em sequência; o efeito de um cliente lento sobre os demais está nos riscos do [RFC](../RFC.md).
- Mais um processo para publicar e operar (`npm run worker`, [09:11] Larissa).

### Trade-off

Aceita-se a espera do ciclo de polling (“Aceitamos.”, [09:10] Larissa) e o limite de vazão de um worker só, em troca de simplicidade, ordem por pedido e nenhuma infraestrutura nova.
