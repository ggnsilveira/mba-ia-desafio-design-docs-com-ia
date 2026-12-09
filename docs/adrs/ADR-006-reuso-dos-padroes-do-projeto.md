# ADR-006: Reuso dos padrões existentes do projeto

- **Data da decisão:** reunião técnica de quinta-feira, 09:00 (a transcrição não registra a data do calendário)
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança), Marcos (PM)
- **Relacionados:** [RFC](../RFC.md), [ADR-002](ADR-002-worker-separado-em-polling.md), [ADR-003](ADR-003-retry-com-backoff-e-dlq.md)

## Status

Aceito

## Contexto

A codebase já tem padrões claros ([09:27] Bruno):

| Padrão | Onde está |
| --- | --- |
| Um módulo por domínio, com controller, service, repository, routes e schemas ([09:27] Bruno) | `src/modules/customers/`, `src/modules/orders/` e demais |
| Erros como subclasses de `AppError`, com `statusCode` e `errorCode` ([09:28] Bruno) | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` (ex.: `InvalidStatusTransitionError`, `InsufficientStockError`) |
| Middleware de erro centralizado que “já trata AppError, Zod e Prisma” ([09:29] Bruno) | `src/middlewares/error.middleware.ts` |
| Validação com schemas Zod | `src/middlewares/validate.middleware.ts`, `src/modules/orders/order.schemas.ts` |
| Logger Pino, “já tá no projeto inteiro” ([09:29] Bruno) | `src/shared/logger/index.ts` |
| Autenticação JWT e `requireRole` | `src/middlewares/auth.middleware.ts`; uso atual de `requireRole('ADMIN')` em `src/modules/users/user.routes.ts` |
| Ids UUID ([09:51] Larissa) | `prisma/schema.prisma` (`@default(uuid()) @db.Char(36)`) |

## Decisão

“Decisão: reuso máximo do que já existe. AppError, Pino, error middleware, padrão de módulos, padrão de schemas Zod, padrão de códigos de erro. Webhook fica como módulo igual aos outros.” ([09:30] Larissa)

1. Módulo novo em `src/modules/webhooks` “com toda a estrutura” ([09:27] Bruno).
2. Erros do módulo como subclasses de `AppError`, com “Prefixo WEBHOOK_ pra tudo do módulo.” ([09:29] Larissa)
3. Logger Pino existente: “Não vamos botar nada novo.” ([09:29] Bruno)
4. Middleware de erro centralizado sem alteração para os erros do módulo: “Vai pegar nossos erros sem precisar mudar nada.” ([09:29] Bruno). A proposta de tratar o P2003 do Prisma, que aparece ao apagar um customer com webhook, é um ajuste à parte descrito no [FDD](../FDD.md#11-integração-com-o-sistema-existente).
5. Autorização: o CRUD de configuração de webhook aceita qualquer role autenticada ([09:36] Marcos; [09:37] Sofia), e o replay da DLQ exige ADMIN com o `requireRole` que já existe ([09:36] Larissa).
6. Ids em UUID: “UUID, segue o padrão do resto do projeto. Tudo é uuid.” ([09:51] Larissa)

## Alternativas consideradas

| Alternativa | Por que foi descartada |
| --- | --- |
| Trazer bibliotecas ou estruturas próprias para o módulo (outro logger, outro formato de erro) | “Não vamos botar nada novo.” ([09:29] Bruno) |
| Id auto incremental na outbox ([09:51] Diego) | Fugiria do padrão: “Tudo é uuid.” ([09:51] Larissa) |
| Restringir o CRUD de configuração a roles específicas já nesta fase | Adiado: “Mais pra frente a gente pode endurecer.” ([09:37] Sofia) |

## Consequências

### Positivas

- O middleware de erro já serializa qualquer `AppError` como `{ error: { code, message, details } }` com o status da classe (`src/middlewares/error.middleware.ts`), então as respostas de erro do módulo seguem o formato das demais.
- Quem já conhece os módulos de pedidos e clientes encontra a mesma estrutura em `src/modules/webhooks`.
- Nenhuma dependência nova para logs, erros ou validação.

### Negativas

- `NotFoundError` e `ValidationError` têm código fixo (`NOT_FOUND`, `VALIDATION_ERROR`) em `src/shared/errors/http-errors.ts`. Para cumprir o prefixo `WEBHOOK_`, o módulo precisa de classes próprias derivadas de `AppError` ou das classes que aceitam código (`BadRequestError`, `ConflictError`, `UnprocessableEntityError`).
- O `validate()` transforma toda falha de Zod em `VALIDATION_ERROR` (`src/middlewares/validate.middleware.ts`). Por isso a recusa de URL sem https, que Sofia chamou de “erro de validação” ([09:23] Sofia), precisa ser checada fora do `validate()` para responder `WEBHOOK_INVALID_URL`, código citado por Bruno ([09:28] Bruno).
- O worker não é uma aplicação Express, então o middleware de erro (um `ErrorRequestHandler` em `src/middlewares/error.middleware.ts`) não o cobre: falhas do worker são registradas direto com o logger.
- O `redact` do logger cobre `authorization`, `cookie`, `password`, `passwordHash`, `token` e `accessToken` (`src/shared/logger/index.ts`), mas não secret nem assinatura.
- Com o CRUD aberto a qualquer role autenticada e sem vínculo entre `User` e `Customer` em `prisma/schema.prisma`, qualquer usuário autenticado pode gerir webhooks de qualquer customer; é a questão Q12 do [RFC](../RFC.md).

### Trade-off

Consistência e menos código novo, ao custo de herdar as limitações atuais: códigos de erro fixos em algumas classes, `redact` incompleto para o novo domínio e autorização só por role.
