# Architectural Decision Records

Decisões arquiteturais do Sistema de Webhooks de Notificação de Pedidos, uma por arquivo, no formato `ADR-NNN-titulo-em-kebab-case.md`. Cada ADR traz Status, Contexto, Decisão, Alternativas consideradas e Consequências, com a origem de cada afirmação na transcrição ou no código.

A proposta que reúne essas decisões está no [RFC](../RFC.md), e a rastreabilidade de cada item, no [Tracker](../TRACKER.md).

| ADR | Decisão | Status |
| --- | --- | --- |
| [ADR-001](ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL | Aceito |
| [ADR-002](ADR-002-worker-separado-em-polling.md) | Worker em processo separado, lendo a outbox por polling | Aceito |
| [ADR-003](ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff e DLQ em tabela separada | Aceito, com uma questão em aberto sobre a contagem das tentativas |
| [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) | Assinatura HMAC-SHA256 com secret por endpoint e rotação | Aceito |
| [ADR-005](ADR-005-at-least-once-com-x-event-id.md) | Garantia at-least-once com `X-Event-Id` | Aceito |
| [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto | Aceito |
| [ADR-007](ADR-007-payload-snapshot-na-insercao.md) | Payload do evento gravado como snapshot na inserção | Aceito |
| [ADR-008](ADR-008-filtro-de-status-na-insercao.md) | Filtro de status aplicado na inserção da outbox | Aceito |
