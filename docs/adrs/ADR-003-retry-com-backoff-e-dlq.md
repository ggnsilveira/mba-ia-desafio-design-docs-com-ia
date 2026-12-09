# ADR-003: Retry com backoff e DLQ em tabela separada

- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM), Sofia (Segurança)
- **Relacionados:** [RFC](../RFC.md), [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md), [ADR-007](ADR-007-payload-snapshot-na-insercao.md)

## Status

Aceito (com uma questão em aberto sobre a contagem das tentativas)

## Contexto

“Se o cliente tá offline, o que a gente faz?” ([09:14] Larissa). Indisponibilidades longas acontecem: “Já tinha cliente nosso com indisponibilidade de duas horas em manutenção planejada.” ([09:16] Diego)

A outbox tem os estados “pendente, processando, falhou, entregue” ([09:08] Diego).

## Decisão

1. Backoff com teto: “Tenta de novo depois de algum tempo, vai aumentando o intervalo, e depois de um teto de tentativas considera falha permanente e move pra DLQ.” ([09:15] Diego)
2. “Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h.” ([09:17] Larissa). Segundo Diego, isso dá “quase 15 horas entre primeira falha e última tentativa” ([09:17] Diego). Se o envio inicial entra ou não nas 5 tentativas não foi dito; é a questão Q2 do [RFC](../RFC.md).
3. Cliente que não responde em 10 segundos conta como falha: “Cliente lento que não responde em 10s a gente trata como falha e marca pra retry.” ([09:42] Diego)
4. A falha permanente sai da outbox e vai para a DLQ ([09:15] Diego). A reunião não definiu o que o estado “falhou” da outbox ([09:08] Diego) significa. Usá-lo como falha temporária, à espera da próxima tentativa, é Proposta, validar com Diego (RFC Q14).
5. A DLQ é uma tabela separada: “uma tabela webhook_dead_letter separada, com a payload, motivo da falha e timestamp” ([09:18] Diego), confirmado no resumo final ([09:48] Larissa).
6. O reprocessamento é manual, por endpoint administrativo: “Tipo um POST /admin/webhooks/dead-letter/:id/replay. Recoloca na outbox como pendente.” ([09:18] Diego). O endpoint exige role ADMIN ([ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md)) e “tem que logar quem fez o replay, pra auditoria” ([09:36] Sofia), com o logger Pino do projeto.

## Alternativas consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Retry indefinido com backoff | “traz o problema de evento ficar pendurado pra sempre se o cliente sumiu” ([09:15] Diego) |
| 3 tentativas, “Mais agressivo.” ([09:16] Bruno) | “3 é pouco.” Com uma indisponibilidade de manhã, “a gente retentaria três vezes em 30 minutos e mataria” ([09:16] Diego) |
| Marcar “failed” na própria outbox ([09:17] Larissa) | Tabela separada deixa “Mais limpa a leitura da outbox principal, e fica como evidence pra debug e reprocessamento.” ([09:18] Diego) |

## Consequências

### Positivas

- Cobre indisponibilidades de horas, como a manutenção de duas horas citada ([09:16] Diego).
- Nenhum evento fica pendurado para sempre ([09:15] Diego).
- A DLQ guarda payload, motivo e horário para depuração e reprocessamento ([09:18] Diego).

### Negativas

- Um evento pode levar perto de 15 horas até a última tentativa. O PM aceitou: “Se um cliente meu cair por 15 horas, ele já tá com problema sério dele. Acho aceitável.” ([09:17] Marcos)
- Tirar um evento da DLQ depende de ação manual de um ADMIN ([09:18] Diego; [09:36] Sofia).
- O cliente não é avisado proativamente quando seu webhook falha: “Email tá fora de escopo dessa fase.” ([09:37] Larissa)
- Um evento em espera de retry pode ser ultrapassado por um evento posterior do mesmo pedido; é a questão Q10 do [RFC](../RFC.md).

### Trade-off

Janela longa de retentativa, com entrega atrasada em até cerca de 15 horas, em troca de não perder eventos em indisponibilidades comuns e de não deixar eventos pendurados indefinidamente.
