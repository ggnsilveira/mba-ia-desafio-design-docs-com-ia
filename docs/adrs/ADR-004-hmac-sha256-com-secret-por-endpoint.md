# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint e rotação

- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário)
- **Decisores:** Sofia (Segurança), Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma), Marcos (PM)
- **Relacionados:** [RFC](../RFC.md), [ADR-005](ADR-005-at-least-once-com-x-event-id.md)

## Status

Aceito

## Contexto

Os webhooks só saem da plataforma para o cliente: “Eles querem receber, não mandar.” ([09:02] Marcos). Esses eventos levam dados de pedidos para fora da infraestrutura, então “O cliente tem que conseguir validar que a requisição veio realmente da gente, e que ninguém adulterou o payload no meio.” ([09:19] Sofia)

Vazamento de secret já aconteceu: “A gente já teve cliente que vazou secret em log de aplicação dele uma vez.” ([09:22] Diego)

## Decisão

“Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h.” ([09:22] Sofia)

1. O corpo do request é assinado com HMAC-SHA256 e a assinatura vai no header `X-Signature` ([09:20] Sofia; [09:44] Diego).
2. Cada endpoint de webhook tem secret própria: “Não é uma secret global da nossa plataforma.” ([09:21] Sofia). Ela fica na configuração do webhook junto de url, customer_id e estado ativo. A pergunta é de Bruno ([09:21] Bruno), e a confirmação, “Sim.”, é de Sofia ([09:21] Sofia).
3. A secret é gerada pela plataforma e devolvida na criação do webhook ([09:31] Marcos).
4. A secret é rotacionável pela API. “Quando ele rotaciona, a antiga fica válida por 24 horas em paralelo, pra ele ter tempo de migrar os sistemas dele. Depois disso, a antiga morre.” ([09:21] Sofia). Como a secret antiga continua “válida” num envio que parte da plataforma é a questão Q5 do [RFC](../RFC.md).
5. Antes do deploy, Sofia revisa o código de segurança por pelo menos dois dias úteis, com atenção a “HMAC e geração de secret” ([09:46] Sofia).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Secret global da plataforma | “Senão se vaza uma, vaza tudo.” ([09:21] Sofia) |
| Secret fixa, sem rotação (alternativa plausível, não proposta na reunião) | O histórico de vazamento em log de cliente ([09:22] Diego) motivou a rotação ([09:21] Sofia) |

## Consequências

### Positivas

- O cliente confirma origem e integridade de cada requisição ([09:19] Sofia).
- Padrão de mercado: “todo cliente sério tem biblioteca pra isso” ([09:20] Sofia).
- Um vazamento compromete só um endpoint ([09:21] Sofia).
- O cliente troca a secret sem parar a integração, graças às 24 horas de convivência ([09:21] Sofia).

### Negativas

- O cliente precisa implementar a verificação: “Cliente verifica do lado dele.” ([09:20] Sofia)
- Para assinar, a plataforma precisa ler a secret em claro; como guardá-la é a questão Q11 do [RFC](../RFC.md).
- Durante 24 horas após cada rotação existem duas secrets vivas para o mesmo endpoint ([09:21] Sofia).
- O cronograma reserva pelo menos dois dias úteis para a revisão de segurança ([09:46] Sofia).

### Trade-off

Mais trabalho para o cliente (verificar assinatura) e para a plataforma (gerar, guardar e rotacionar secrets por endpoint) em troca de autenticidade e integridade verificáveis e de um raio de dano limitado a um endpoint em caso de vazamento.
