# FDD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Versão | 1.0 |
| Responsável técnico | Larissa (Tech Lead), que abre o doc de design e revisa com Bruno e Diego ([09:50] Larissa) |
| Proposta de origem | [RFC](RFC.md) |
| Decisões | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) a [ADR-008](adrs/ADR-008-filtro-de-status-na-insercao.md) |
| Produto | [PRD](PRD.md) |

Este documento diz **como construir**. O porquê de cada decisão está no ADR citado, e as questões ainda abertas estão no RFC (Q1 a Q14). Quando um detalhe não tem fonte na reunião nem no código, ele aparece como **Proposta, validar com &lt;papel&gt;**.

## 1. Contexto e motivação técnica

- A mudança de status do pedido é feita por `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), numa transação Prisma que valida a transição, mexe no estoque, atualiza `orders` e grava `order_status_history`.
- O projeto não tem fila, cliente HTTP nem processo em segundo plano: o `package.json` só tem scripts da API, e o `docker-compose.yml` sobe só o MySQL.
- A feature acrescenta um caminho de saída sem colocar HTTP dentro dessa transação ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)), com um worker próprio ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md)).
- O problema de negócio está no [PRD](PRD.md) e a proposta no [RFC](RFC.md).

**Restrições** (decididas na reunião):

- Sem infraestrutura nova: a outbox fica no MySQL existente ([09:07] Diego).
- Mesmo banco e mesma stack da API, mas em outro processo ([09:11] Diego).
- Um único worker, para manter a ordem por pedido ([09:12] Diego).
- URL de webhook só https ([09:23] Sofia) e payload de até 64KB ([09:24] Larissa).
- Nenhuma biblioteca nova: Pino, AppError e o middleware de erro existentes ([09:29] Bruno).

**Suposições** (Proposta, validar com Diego):

- O volume de mudanças de status cabe num worker único lendo lotes de 10 linhas a cada 2 segundos.
- O endpoint do cliente aceita `POST` com JSON e responde com status 2xx quando recebe o evento.

## 2. Objetivos técnicos

| # | Objetivo | Origem |
| --- | --- | --- |
| OT-01 | Nenhuma mudança de status sem evento, e nenhum evento de uma mudança que sofreu rollback | [ADR-001](adrs/ADR-001-outbox-no-mysql.md); [09:40] Bruno |
| OT-02 | A mudança de status não espera nem depende do endpoint do cliente | [ADR-001](adrs/ADR-001-outbox-no-mysql.md); [09:04] Bruno |
| OT-03 | Entrega abaixo de 10 s quando o cliente responde normalmente | [09:02] Marcos; [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| OT-04 | Todo evento termina entregue ou na DLQ; nada fica pendente para sempre | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md); [09:15] Diego |
| OT-05 | Toda requisição de saída é assinada e identificável (`X-Signature`, `X-Event-Id`, `X-Webhook-Id`) | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md); [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md); [09:44] Diego; [09:44] Sofia |
| OT-06 | Nenhum payload acima de 64KB é enviado | [09:24] Larissa |
| OT-07 | Código no padrão do projeto, sem dependência nova | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md); [09:30] Larissa |

## 3. Escopo e exclusões

**Este desenho implementa:**

- módulo `src/modules/webhooks`;
- quatro tabelas novas: configuração, outbox, dead letter e histórico de entregas;
- a chamada em `changeStatus`;
- o processo `src/worker.ts`;
- os endpoints da seção 6.

**Exclusões técnicas**, além do que o [PRD](PRD.md) lista como fora de escopo de produto:

| Exclusão | Origem |
| --- | --- |
| Vários workers, particionamento por `order_id` e lock pessimista | [09:13] Diego |
| Rotina de arquivamento de linhas entregues | [09:08] Diego |
| Rate limiting de saída | [09:39] Larissa; RFC Q1 |
| Recebimento de webhooks enviados pelo cliente | [09:02] Marcos |
| Restringir o CRUD de configuração a roles específicas | [09:37] Sofia |

## 4. Modelo de dados

A outbox, a DLQ e os campos de configuração têm fonte na reunião. Os campos de controle (tentativas, próxima tentativa, histórico de entregas) são **Proposta, validar com Diego**. Os nomes seguem o padrão de `prisma/schema.prisma`: tabelas em snake_case via `@@map`, colunas em camelCase e ids `@default(uuid()) @db.Char(36)` ([09:51] Larissa).

**Granularidade da outbox: uma linha por par evento/webhook.** O mesmo `eventId` se repete nas linhas de um evento, porque ele é “único por evento” ([09:25] Diego); cada linha tem um único `webhookId`, que vai no `X-Webhook-Id` ([09:44] Sofia); e retry e DLQ passam a valer por destino. Proposta, validar com Diego e Bruno (RFC Q7).

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  FAILED
  DELIVERED
}

model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  events                  Json
  secret                  String    @db.VarChar(255)
  previousSecret          String?   @db.VarChar(255)
  previousSecretExpiresAt DateTime?
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer   Customer          @relation(fields: [customerId], references: [id])
  deliveries WebhookDelivery[]

  @@index([customerId])
  @@map("webhooks")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  eventId       String              @db.Char(36)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)
  payload       String              @db.MediumText
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  lastError     String?             @db.VarChar(500)
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  @@index([status])
  @@index([createdAt])
  @@index([nextAttemptAt])
  @@map("webhook_outbox")
}

model WebhookDeadLetter {
  id         String    @id @default(uuid()) @db.Char(36)
  eventId    String    @db.Char(36)
  webhookId  String    @db.Char(36)
  orderId    String    @db.Char(36)
  payload    String    @db.MediumText
  reason     String    @db.VarChar(500)
  attempts   Int
  failedAt   DateTime  @default(now())
  replayedAt DateTime?

  @@index([failedAt])
  @@map("webhook_dead_letter")
}

model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  webhookId      String   @db.Char(36)
  eventId        String   @db.Char(36)
  attempt        Int
  success        Boolean
  payload        String   @db.MediumText
  responseStatus Int?
  responseBody   String?  @db.Text
  durationMs     Int
  errorCode      String?  @db.VarChar(64)
  createdAt      DateTime @default(now())

  webhook Webhook @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId, createdAt])
  @@map("webhook_deliveries")
}
```

| Elemento | Origem |
| --- | --- |
| `webhook_outbox` gravada com o evento | [09:06] Diego |
| Estados `PENDING`, `PROCESSING`, `FAILED`, `DELIVERED` (“pendente, processando, falhou, entregue”) | [09:08] Diego. Usar `FAILED` como falha temporária, à espera de retry, é Proposta, validar com Diego (RFC Q14) |
| Índices em `status` e `createdAt` | [09:08] Diego |
| Índice em `nextAttemptAt`, campos `attempts` e `lastError` | Proposta, validar com Diego |
| `eventId` UUID gerado na entrada da outbox | [09:25] Diego |
| `payload` guardado pronto (snapshot) | [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md); [09:52] Larissa |
| `payload` como texto, guardando a string exata que é assinada, para a retentativa reenviar os mesmos bytes; `MediumText` porque `TEXT` no MySQL vai só até 65.535 bytes, e assim um evento acima do limite ainda é gravado e recusado no envio (seção 5.2) | Proposta, validar com Diego (RFC Q8) |
| `webhooks` com url, secret, customer_id e estado ativo | [09:21] Bruno; [09:21] Sofia |
| `events` com a lista de status escolhidos | [09:31] Marcos; [09:33] Marcos |
| `previousSecret` e `previousSecretExpiresAt` para as 24 h de convivência | [09:21] Sofia; o uso no envio depende da RFC Q5. Proposta, validar com Sofia |
| `webhook_dead_letter` com payload, motivo (`reason`) e timestamp (`failedAt`) | [09:18] Diego |
| `replayedAt` para impedir replay duplicado | Proposta, validar com Diego |
| `webhook_deliveries` com sucesso/falha, payload, response e tempo de resposta | [09:34] Marcos; tabela própria é Proposta, validar com Diego |
| `outbox` e `dead_letter` sem FK para `webhooks`, para sobreviverem à remoção do webhook | Proposta, validar com Bruno |

A forma de guardar `secret` (texto puro ou cifrada) está em aberto na RFC Q11. O `Customer` ganha a relação inversa `webhooks Webhook[]`.

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox

```mermaid
sequenceDiagram
    participant C as OrderController
    participant S as OrderService.changeStatus
    participant P as publishWebhookEvent
    participant DB as MySQL (tx)
    C->>S: changeStatus(id, input, userId)
    S->>DB: findUnique / estoque / order.update / orderStatusHistory.create
    S->>P: publishWebhookEvent(tx, order, from, to)
    P->>DB: webhooks ativos do customer
    alt nenhum webhook quer o status "to"
        P-->>S: retorna sem inserir
    else há webhooks interessados
        P->>DB: createMany em webhook_outbox (um por webhook, mesmo eventId)
    end
    S->>DB: relê o pedido
    DB-->>C: commit (ou rollback de tudo)
```

1. `changeStatus` segue como hoje até `tx.orderStatusHistory.create` (`src/modules/orders/order.service.ts`).
2. Em seguida chama `publishWebhookEvent(tx, order, from, to)` ([09:41] Bruno), com o mesmo `tx`.
3. A função busca os webhooks ativos do `order.customerId` e fica só com os que têm `to` em `events` ([ADR-008](adrs/ADR-008-filtro-de-status-na-insercao.md)). Sem nenhum, retorna sem inserir ([09:34] Bruno).
4. Gera um `eventId` com `uuidv4()`, o mesmo import já usado em `src/middlewares/request-logger.middleware.ts`.
5. Monta o payload da seção 6.8 e o serializa uma vez ([ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md)).
6. Insere uma linha `PENDING` por webhook, com `attempts = 0` e `nextAttemptAt = now()`.
7. Qualquer exceção sobe e desfaz a transação inteira, inclusive a mudança de status ([09:40] Bruno).

```ts
export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: Order,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void> {
  const webhooks = await tx.webhook.findMany({
    where: { customerId: order.customerId, active: true },
  });
  const targets = webhooks.filter((w) => (w.events as OrderStatus[]).includes(toStatus));
  if (targets.length === 0) return;

  const eventId = uuidv4();
  const payload = JSON.stringify(buildOrderStatusChangedPayload(eventId, order, fromStatus, toStatus));
  await tx.webhookOutbox.createMany({
    data: targets.map((w) => ({ eventId, webhookId: w.id, orderId: order.id, payload })),
  });
}
```

Local do arquivo: `src/modules/webhooks/webhook.publisher.ts`. Proposta, validar com Bruno.

### 5.2 Processamento pelo worker

```mermaid
stateDiagram-v2
    [*] --> PENDING: publishWebhookEvent
    PENDING --> PROCESSING: worker pega o lote
    FAILED --> PROCESSING: nextAttemptAt chegou
    PROCESSING --> DELIVERED: resposta 2xx
    PROCESSING --> FAILED: falha com tentativas restantes
    PROCESSING --> DeadLetter: falha sem tentativas restantes
    PROCESSING --> DeadLetter: payload acima de 64KB ou webhook inativo
    DeadLetter --> PENDING: replay por ADMIN
```

1. `src/worker.ts` sobe como `src/server.ts`: carrega `env`, usa o `prisma` de `src/config/database.ts` (uma instância nova, por ser outro processo; [09:30] Bruno) e registra o shutdown em SIGINT/SIGTERM.
2. A cada 2 segundos ([09:09] Diego) o worker busca as linhas com `status IN (PENDING, FAILED)` e `nextAttemptAt <= now()`, ordenadas por `createdAt` ([09:12] Diego).
   - Tamanho do lote: 10 linhas, “batch pequeno” ([09:08] Diego). O número é Proposta, validar com Diego.
3. As linhas são processadas uma a uma, em ordem. Como há um único worker ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md)), não há lock entre workers. Cada linha segue estes passos:
   1. Marcar `PROCESSING`.
   2. Carregar o webhook. Se ele não existir ou estiver inativo, mover para a DLQ com motivo `WEBHOOK_INACTIVE`. Proposta, validar com Bruno.
   3. Se `Buffer.byteLength(payload) > 65536`, mover para a DLQ com motivo `WEBHOOK_PAYLOAD_TOO_LARGE`, sem enviar ([09:23] Sofia; [09:24] Larissa). Checar no envio, e contar 64KB como 65.536 bytes, é Proposta, validar com Larissa e Sofia (RFC Q8).
   4. Assinar o payload ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md); detalhe na seção 6.8) e enviar o `POST` com timeout de 10 s ([09:42] Diego).
   5. Gravar uma linha em `webhook_deliveries` com resultado, status HTTP, corpo da resposta e `durationMs`.
   6. Resposta 2xx: marcar `DELIVERED`. Considerar só 2xx como sucesso é Proposta, validar com Diego.
   7. Qualquer outra resposta, erro de rede ou timeout segue o fluxo 5.3.
4. Ao iniciar, o worker devolve a `PENDING` as linhas que ficaram em `PROCESSING` por uma queda anterior. O reenvio é coberto pelo at-least-once ([ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md)). Proposta, validar com Diego (RFC Q9).

```ts
while (running) {
  const due = await outbox.findDue(BATCH_SIZE);
  for (const item of due) {
    await processor.process(item);
  }
  await sleep(POLL_INTERVAL_MS);
}
```

Local da lógica: `src/modules/webhooks/webhook.worker.ts`, um dos dois nomes citados em [09:28] Bruno. Proposta, validar com Bruno.

### 5.3 Retry

1. Na falha: `attempts = attempts + 1`, `lastError` recebe o código da seção 7.2 e a linha volta para `FAILED`, com `nextAttemptAt = now() + RETRY_DELAYS[attempts - 1]`.
2. Quando não há mais intervalo a aplicar, a linha vai para a DLQ (fluxo 5.4) com motivo `WEBHOOK_MAX_ATTEMPTS_EXCEEDED`.
3. Os intervalos são os do [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) ([09:17] Larissa) e ficam numa constante do módulo:

| Falha nº | Próximo envio depois de |
| --- | --- |
| 1 | 1 minuto |
| 2 | 5 minutos |
| 3 | 30 minutos |
| 4 | 2 horas |
| 5 | 12 horas |

A tabela segue a leitura que usa os 5 intervalos. Se a RFC Q2 decidir que o envio inicial conta entre as “5 tentativas” ([09:17] Larissa), basta tirar de `RETRY_DELAYS` o último intervalo, o de 12 horas.

### 5.4 DLQ e replay

**Ida para a DLQ.** Numa transação só, o worker:

1. insere em `webhook_dead_letter` o `eventId`, `webhookId`, `orderId`, `payload`, `reason`, `attempts` e `failedAt`;
2. remove a linha da outbox, que assim fica “Mais limpa” ([09:18] Diego). Remover, em vez de marcar, é Proposta, validar com Diego.

**Replay**, em `POST /api/v1/admin/webhooks/dead-letter/:id/replay` ([09:18] Diego):

1. `requireRole('ADMIN')` barra quem não for ADMIN ([09:36] Larissa).
2. Se `replayedAt` já estiver preenchido, responde 409 `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`. Proposta, validar com Diego.
3. Numa transação, insere uma nova linha `PENDING` na outbox com o mesmo `eventId`, `webhookId`, `orderId` e `payload`, com `attempts = 0`, e preenche `replayedAt`. Manter o `eventId` deixa o cliente deduplicar se já tiver recebido o evento; zerar `attempts` dá ao evento o ciclo completo de retry. As duas escolhas são Proposta, validar com Diego.
4. Registra o log `webhook_dead_letter_replayed` com o `userId` do ADMIN ([09:36] Sofia).

## 6. Contratos públicos

Os endpoints ficam sob `/api/v1` (`src/app.ts`) e exigem `Authorization: Bearer <jwt>` (`authenticate` em `src/middlewares/auth.middleware.ts`). Corpos de entrada e de resposta da API usam camelCase, como o resto da API. Os erros seguem o formato do middleware central: `{ "error": { "code", "message", "details?" } }` (`src/middlewares/error.middleware.ts`).

Só dois caminhos foram ditos na reunião: `GET /webhooks/:id/deliveries` ([09:34] Marcos) e `POST /admin/webhooks/dead-letter/:id/replay` ([09:18] Diego). O `customer_id` vai “no body ou no path” e “Não vem do JWT” ([09:32] Larissa): no cadastro ele vai no body, e na listagem vai no path. Os outros caminhos, essa distribuição entre body e path e a paginação são Proposta, validar com Bruno (RFC Q3) e com Marcos (RFC Q4).

| # | Método e caminho | Role | Origem |
| --- | --- | --- | --- |
| 6.1 | `POST /api/v1/webhooks` | qualquer autenticada | [09:31] Marcos |
| 6.2 | `GET /api/v1/customers/:customerId/webhooks` | qualquer autenticada | [09:33] Bruno; [09:32] Larissa |
| 6.3 | `PATCH /api/v1/webhooks/:id` | qualquer autenticada | [09:33] Bruno |
| 6.4 | `DELETE /api/v1/webhooks/:id` | qualquer autenticada | [09:33] Bruno |
| 6.5 | `POST /api/v1/webhooks/:id/rotate-secret` | qualquer autenticada | [09:21] Sofia |
| 6.6 | `GET /api/v1/webhooks/:id/deliveries` | qualquer autenticada | [09:34] Marcos |
| 6.7 | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` | ADMIN | [09:18] Diego; [09:36] Sofia |
| 6.8 | Envio do worker para o cliente | n/a | [09:43] Diego; [09:44] Diego; [09:44] Sofia |

### 6.1 Cadastrar webhook

Request:

```http
POST /api/v1/webhooks
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "customerId": "6f1c2a0e-3b7d-4c55-9a1e-2d8f0b4c7e19",
  "url": "https://erp.cliente.com.br/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created`:

```json
{
  "id": "0b8e5d2c-41a7-4f0e-8c3a-7d9b1e6f2a54",
  "customerId": "6f1c2a0e-3b7d-4c55-9a1e-2d8f0b4c7e19",
  "url": "https://erp.cliente.com.br/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "3f9a6c1d8e2b7f4a0c5d9e1b6a8f2c7d4e0b9a3c6f1d8e5b2a7c4f9e0d3b6a1c",
  "createdAt": "2026-11-05T12:00:00.000Z",
  "updatedAt": "2026-11-05T12:00:00.000Z"
}
```

Semântica:

- A secret é gerada pela plataforma e devolvida na criação ([09:31] Marcos).
- A secret não aparece em nenhuma outra resposta. Proposta, validar com Sofia (RFC Q11).
- Gerar a secret com `crypto.randomBytes(32).toString('hex')` é Proposta, validar com Sofia.
- `events` é uma lista não vazia de valores de `OrderStatus` sem `PENDING`, que nunca dispara. Proposta, validar com Marcos (RFC Q13).

Status codes:

| Status | Código | Quando |
| --- | --- | --- |
| 201 | n/a | Webhook criado |
| 400 | `VALIDATION_ERROR` | Body fora do schema Zod |
| 400 | `WEBHOOK_INVALID_URL` | URL que não é https |
| 401 | `UNAUTHORIZED` | Sem JWT ou JWT inválido |
| 404 | `WEBHOOK_CUSTOMER_NOT_FOUND` | Customer inexistente |

### 6.2 Listar webhooks de um customer

Request:

```http
GET /api/v1/customers/6f1c2a0e-3b7d-4c55-9a1e-2d8f0b4c7e19/webhooks?page=1&pageSize=20
Authorization: Bearer <jwt>
```

Response `200 OK`, no formato de `paginated()` (`src/shared/http/response.ts`), sem `secret`:

```json
{
  "data": [
    {
      "id": "0b8e5d2c-41a7-4f0e-8c3a-7d9b1e6f2a54",
      "customerId": "6f1c2a0e-3b7d-4c55-9a1e-2d8f0b4c7e19",
      "url": "https://erp.cliente.com.br/webhooks/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-11-05T12:00:00.000Z",
      "updatedAt": "2026-11-05T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

Status codes: `200`; `400 VALIDATION_ERROR` (`customerId` do path não é UUID); `401 UNAUTHORIZED`; `404 WEBHOOK_CUSTOMER_NOT_FOUND`.

### 6.3 Editar webhook

Request (todos os campos opcionais):

```http
PATCH /api/v1/webhooks/0b8e5d2c-41a7-4f0e-8c3a-7d9b1e6f2a54
Authorization: Bearer <jwt>
Content-Type: application/json

{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": false }
```

Response `200 OK`, sem `secret`:

```json
{
  "id": "0b8e5d2c-41a7-4f0e-8c3a-7d9b1e6f2a54",
  "customerId": "6f1c2a0e-3b7d-4c55-9a1e-2d8f0b4c7e19",
  "url": "https://erp.cliente.com.br/webhooks/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": false,
  "createdAt": "2026-11-05T12:00:00.000Z",
  "updatedAt": "2026-11-05T15:30:00.000Z"
}
```

Semântica: a alteração vale para eventos inseridos depois dela ([ADR-008](adrs/ADR-008-filtro-de-status-na-insercao.md)). Com `active: false`, o webhook para de receber eventos novos, e os já enfileirados vão para a DLQ com motivo `WEBHOOK_INACTIVE`. Proposta, validar com Bruno.

Status codes: `200`; `400 VALIDATION_ERROR`; `400 WEBHOOK_INVALID_URL`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

### 6.4 Remover webhook

Request:

```http
DELETE /api/v1/webhooks/0b8e5d2c-41a7-4f0e-8c3a-7d9b1e6f2a54
Authorization: Bearer <jwt>
```

Response `204 No Content`, sem corpo.

Semântica: remoção física, como o `DELETE` dos outros módulos. O histórico de entregas é removido em cascata, e os eventos pendentes vão para a DLQ com motivo `WEBHOOK_INACTIVE` quando o worker os encontrar. Proposta, validar com Bruno.

Status codes: `204`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

### 6.5 Rotacionar secret

Request:

```http
POST /api/v1/webhooks/0b8e5d2c-41a7-4f0e-8c3a-7d9b1e6f2a54/rotate-secret
Authorization: Bearer <jwt>
```

Response `200 OK`:

```json
{
  "id": "0b8e5d2c-41a7-4f0e-8c3a-7d9b1e6f2a54",
  "secret": "9c2e7a4f1b8d3e6a0f5c2b9d7e4a1f8c3b6e0d9a2f7c4b1e8d5a3f0c6b9e2d7a",
  "previousSecretExpiresAt": "2026-11-06T12:00:00.000Z"
}
```

Semântica:

- A secret atual vira `previousSecret`, que segue válida por 24 horas ([09:21] Sofia).
- Como ela é usada na assinatura durante esse período depende da RFC Q5.
- Numa segunda rotação dentro das 24 h, a secret em uso vira a anterior, com 24 h novas, e a mais antiga deixa de valer na hora. Assim só duas secrets valem ao mesmo tempo, e quem rotaciona de novo por causa de um vazamento ([09:22] Diego) derruba logo a secret vazada. Proposta, validar com Sofia.

Status codes: `200`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

### 6.6 Histórico de entregas

Request:

```http
GET /api/v1/webhooks/0b8e5d2c-41a7-4f0e-8c3a-7d9b1e6f2a54/deliveries?page=1&pageSize=100
Authorization: Bearer <jwt>
```

Response `200 OK`, da mais recente para a mais antiga:

```json
{
  "data": [
    {
      "id": "c4a1e7b2-9d3f-4e8a-b6c0-1f5d2a7e9b30",
      "eventId": "a7d3f1c9-2e6b-4a8d-9f0c-5b1e7d3a6c28",
      "attempt": 1,
      "success": true,
      "payload": "{\"event_id\":\"a7d3f1c9-2e6b-4a8d-9f0c-5b1e7d3a6c28\",\"event_type\":\"order.status_changed\",\"...\":\"...\"}",
      "responseStatus": 200,
      "responseBody": "{\"received\":true}",
      "durationMs": 184,
      "errorCode": null,
      "createdAt": "2026-11-05T12:00:03.120Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```

Semântica:

- Cada entrega mostra sucesso ou falha, payload, response e tempo de resposta ([09:34] Marcos).
- A paginação segue o padrão do projeto, com `pageSize` máximo de 100 como em `listOrdersQuerySchema` (`src/modules/orders/order.schemas.ts`). Isso cobre a visão dos “últimos 100 webhooks” ([09:34] Marcos) sem fixar um limite. Proposta, validar com Marcos (RFC Q4).
- Limitar o tamanho de `responseBody` guardado é Proposta, validar com Diego.

Status codes: `200`; `400 VALIDATION_ERROR`; `401 UNAUTHORIZED`; `404 WEBHOOK_NOT_FOUND`.

### 6.7 Replay de item da DLQ

Request:

```http
POST /api/v1/admin/webhooks/dead-letter/5e9b2d7a-1c4f-4a3e-8b6d-0f7c2e9a4d15/replay
Authorization: Bearer <jwt de ADMIN>
```

Response `202 Accepted`:

```json
{
  "deadLetterId": "5e9b2d7a-1c4f-4a3e-8b6d-0f7c2e9a4d15",
  "outboxId": "e2c8a5f1-7b3d-4f9e-a0c6-4d1b8e5a2f73",
  "eventId": "a7d3f1c9-2e6b-4a8d-9f0c-5b1e7d3a6c28",
  "status": "PENDING"
}
```

Semântica: o item volta para a outbox como pendente ([09:18] Diego), conforme o fluxo 5.4. O `202` indica que o envio acontece depois, no worker. Proposta, validar com Diego.

Status codes: `202`; `401 UNAUTHORIZED`; `403 FORBIDDEN` (role diferente de ADMIN, via `requireRole`); `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`; `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.

### 6.8 Envio para o endpoint do cliente

```http
POST https://erp.cliente.com.br/webhooks/pedidos
Content-Type: application/json
X-Event-Id: a7d3f1c9-2e6b-4a8d-9f0c-5b1e7d3a6c28
X-Webhook-Id: 0b8e5d2c-41a7-4f0e-8c3a-7d9b1e6f2a54
X-Timestamp: 2026-11-05T12:00:03.000Z
X-Signature: 5d41c0e8b7a2f9d3c6e1b4a8f0d7c2e5b9a3f6d1c8e4b7a0f2d5c9e3b6a1f8d4

{
  "event_id": "a7d3f1c9-2e6b-4a8d-9f0c-5b1e7d3a6c28",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-05T12:00:01.000Z",
  "order_id": "9d4b7e2a-6c1f-4a8e-b3d0-7f2e5a9c1b46",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c2a0e-3b7d-4c55-9a1e-2d8f0b4c7e19",
  "total_cents": 18000
}
```

| Elemento | Regra | Origem |
| --- | --- | --- |
| Corpo | JSON com `event_id`, `event_type` (“order.status_changed”), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido como `total_cents` | [09:43] Diego |
| Itens do pedido | Não vão no corpo; o cliente consulta `GET /orders/:id` | [09:43] Diego |
| Outros “campos básicos” ([09:43] Diego) além de `total_cents` | Nenhum até a validação | Proposta, validar com Diego e Marcos |
| `timestamp` do corpo | Momento da mudança de status, gravado no snapshot | Proposta, validar com Diego |
| `X-Event-Id` | UUID do evento | [09:25] Diego |
| `X-Webhook-Id` | Id do webhook cadastrado | [09:44] Sofia |
| `X-Timestamp` | Momento do envio | [09:44] Diego |
| `X-Signature` | HMAC-SHA256 do corpo exato enviado, com a secret do webhook | [09:22] Sofia |
| Codificação de `X-Signature` | Hex minúsculo, sem prefixo; se `X-Timestamp` entra na assinatura depende da RFC Q11 | Proposta, validar com Sofia |
| Timeout | 10 s | [09:42] Diego |
| Sucesso | Qualquer 2xx | Proposta, validar com Diego |

Verificação do lado do cliente, para o portal de desenvolvedor ([09:26] Marcos):

```ts
const expected = createHmac('sha256', secret).update(rawBody).digest('hex');
const valid =
  expected.length === signatureHeader.length &&
  timingSafeEqual(Buffer.from(expected), Buffer.from(signatureHeader));
```

## 7. Matriz de erros

### 7.1 Erros da API (HTTP)

Os códigos do módulo usam o prefixo `WEBHOOK_` ([09:29] Larissa). Erros de formato que já passam pelo `validate()` e erros de autenticação continuam com os códigos compartilhados do projeto, porque vêm de middlewares que o módulo reusa sem alterar ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)).

| Código | HTTP | Classe (em `src/shared/errors/http-errors.ts`) | Quando | Origem |
| --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | `WebhookNotFoundError extends AppError` | Webhook do `:id` não existe | [09:28] Bruno |
| `WEBHOOK_INVALID_URL` | 400 | `WebhookInvalidUrlError extends BadRequestError` | URL sem `https://`; checado no service, fora do `validate()` | [09:23] Sofia; [09:28] Bruno |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | `WebhookCustomerNotFoundError extends AppError` | `customerId` inexistente no cadastro ou na listagem | Proposta, validar com Bruno |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `WebhookDeadLetterNotFoundError extends AppError` | Item da DLQ inexistente | Proposta, validar com Diego |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | `ConflictError` com código próprio | Replay de item já reprocessado | Proposta, validar com Diego |
| `VALIDATION_ERROR` | 400 | `ValidationError` (existente) | Body, query ou params fora do schema Zod | `src/middlewares/validate.middleware.ts` |
| `UNAUTHORIZED` | 401 | `UnauthorizedError` (existente) | Sem JWT ou JWT inválido | `src/middlewares/auth.middleware.ts` |
| `FORBIDDEN` | 403 | `ForbiddenError` (existente) | Replay sem role ADMIN | `src/middlewares/auth.middleware.ts`; [09:36] Larissa |

`WEBHOOK_SECRET_REQUIRED`, citado como exemplo em [09:28] Bruno, não é usado: a secret é sempre gerada pela plataforma ([09:31] Marcos).

### 7.2 Erros do worker (motivo em `lastError`, `errorCode` e `reason`)

Estes códigos não viram resposta HTTP. Eles ficam gravados na outbox, no histórico de entregas e na DLQ, e aparecem nos logs.

| Código | Quando | Efeito | Origem |
| --- | --- | --- | --- |
| `WEBHOOK_DELIVERY_TIMEOUT` | Cliente não responde em 10 s | Retry | [09:42] Diego |
| `WEBHOOK_DELIVERY_FAILED` | Resposta fora de 2xx ou erro de rede | Retry | Proposta, validar com Diego |
| `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` | Acabaram as tentativas | DLQ | [09:15] Diego (“falha permanente”); nome é Proposta |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | Payload acima de 64KB | DLQ, sem envio | [09:24] Larissa; destino é Proposta (RFC Q8) |
| `WEBHOOK_INACTIVE` | Webhook removido ou inativo com evento pendente | DLQ, sem envio | Proposta, validar com Bruno |

## 8. Estratégias de resiliência

| Tema | Como | Origem |
| --- | --- | --- |
| Timeout | 10 s por envio, com `AbortSignal` no `fetch` nativo do Node (o projeto exige Node >= 20 em `package.json`) | [09:42] Diego; o cliente HTTP é Proposta, validar com Diego |
| Retry e backoff | Seção 5.3 | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md); [09:17] Larissa |
| Fallback | DLQ com replay manual por ADMIN; não há aviso por email nesta fase | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md); [09:37] Larissa |
| Duplicidade | Reenvio seguro: o cliente deduplica por `X-Event-Id` | [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md); [09:25] Diego |
| Queda do worker no meio do envio | Linhas `PROCESSING` voltam a `PENDING` na inicialização | Proposta, validar com Diego (RFC Q9) |
| Falha ao gravar na outbox | Rollback da mudança de status | [09:40] Bruno |
| Banco indisponível no ciclo do worker | Loga o erro e tenta de novo no próximo ciclo, sem derrubar o processo | Proposta, validar com Diego |
| Desligamento | Em SIGINT/SIGTERM, para de buscar lotes, termina o envio em curso e chama `prisma.$disconnect()`, como em `src/server.ts` | Proposta, validar com Diego |
| API reiniciando | Não afeta o worker, que é outro processo | [09:11] Diego |
| Ordem por pedido | Garantida só com worker único; o efeito do retry na ordem está na RFC Q10 | [09:13] Larissa |

**Parâmetros e valores default.** Ficam como constantes do módulo de webhooks, sem variável de ambiente nova (seção 11).

| Parâmetro | Default | Origem |
| --- | --- | --- |
| `POLL_INTERVAL_MS` | 2000 | [09:09] Diego |
| `BATCH_SIZE` | 10 | “batch pequeno” ([09:08] Diego); o número é Proposta, validar com Diego |
| `DELIVERY_TIMEOUT_MS` | 10000 | [09:42] Diego |
| `RETRY_DELAYS` | 1 min, 5 min, 30 min, 2 h, 12 h | [09:17] Larissa |
| `MAX_PAYLOAD_BYTES` | 65536 | [09:24] Larissa; contar 64KB como 65.536 bytes é Proposta, validar com Larissa |
| `SECRET_GRACE_PERIOD_MS` | 86400000 (24 h) | [09:21] Sofia |

Os nomes das constantes são Proposta, validar com Bruno.

**Invariantes**

- Se a mudança de status foi salva, o evento também foi; se ela sofreu rollback, o evento também sumiu ([09:06] Diego).
- Um evento tem o mesmo `eventId` em todos os envios e reenvios ([09:25] Diego).
- O payload gravado não muda depois da inserção ([09:52] Larissa).
- Todo evento termina entregue ou na DLQ, e nunca fica pendente para sempre ([09:15] Diego).
- Um webhook tem no máximo duas secrets válidas ao mesmo tempo. Proposta, validar com Sofia (seção 6.5).

## 9. Observabilidade

**Logs** (Pino existente, `src/shared/logger/index.ts`; [09:29] Bruno). Os eventos seguem o padrão snake_case de `src/server.ts` (`server_started`). Os nomes abaixo são Proposta, validar com Diego, exceto o log de replay, exigido em [09:36] Sofia.

| Evento | Campos |
| --- | --- |
| `webhook_worker_started` / `webhook_worker_stopped` | `pollIntervalMs`, `batchSize` |
| `webhook_event_enqueued` | `eventId`, `orderId`, `toStatus`, `webhookCount` |
| `webhook_delivery_succeeded` | `eventId`, `webhookId`, `attempt`, `responseStatus`, `durationMs` |
| `webhook_delivery_failed` | `eventId`, `webhookId`, `attempt`, `errorCode`, `responseStatus`, `durationMs`, `nextAttemptAt` |
| `webhook_moved_to_dead_letter` | `eventId`, `webhookId`, `reason`, `attempts` |
| `webhook_dead_letter_replayed` | `deadLetterId`, `eventId`, `userId` |
| `webhook_worker_cycle_failed` | `err` |

- O worker usa `logger.child({ component: 'webhook-worker' })` para separar seus logs dos da API, que têm o mesmo `service` em `base`. Proposta, validar com Diego.
- Acrescentar `*.secret`, `*.previousSecret` e `req.headers["x-signature"]` aos `redactPaths` de `src/shared/logger/index.ts`, que hoje não cobrem secret nem assinatura. Proposta, validar com Sofia.

**Métricas.** A reunião não tratou de métricas e o projeto não tem biblioteca para isso. As métricas abaixo saem das tabelas e dos logs acima, sem dependência nova. Tudo é Proposta, validar com Diego.

| Métrica | Fonte | Para quê |
| --- | --- | --- |
| Latência de entrega (mudança de status → 2xx) | `webhook_deliveries.createdAt` menos `webhook_outbox.createdAt` | Acompanhar a meta de 10 s ([09:02] Marcos) e o risco R1 da RFC |
| Eventos pendentes e idade do mais antigo | `webhook_outbox` com `status IN (PENDING, FAILED)` | Detectar worker parado ou lento |
| Taxa de sucesso por webhook | `webhook_deliveries.success` | Identificar cliente com problema |
| Tamanho da DLQ | `webhook_dead_letter` com `replayedAt IS NULL` | Fila de trabalho manual |

As métricas por `webhookId` têm cardinalidade igual ao número de webhooks cadastrados, que é baixa enquanto os clientes forem poucos.

**Tracing.** O projeto também não tem biblioteca de tracing. A correlação é feita pelo `eventId`, presente em todos os logs do evento e no `X-Event-Id`, de modo que o cliente e o suporte falam do mesmo identificador; o `orderId` liga o evento ao pedido. Proposta, validar com Diego.

Spans previstos para quando houver biblioteca de tracing, também Proposta, validar com Diego:

| Span | Onde | Atributos |
| --- | --- | --- |
| `webhook.publish` | Dentro da transação de `changeStatus` | `eventId`, `orderId`, `toStatus`, `webhookCount` |
| `webhook.worker.cycle` | Um ciclo de polling | `batchSize`, linhas lidas |
| `webhook.deliver` | Um envio HTTP | `eventId`, `webhookId`, `attempt`, `responseStatus` |

A amostragem é de 100% dos envios: cada span corresponde a uma mudança de status de pedido, e não a tráfego de alto volume.

**Dashboards e alertas.** Painel interno de operação, que não é o painel do cliente fora de escopo no PRD (FORA-02). Tudo é Proposta, validar com Diego.

| Item | Condição |
| --- | --- |
| Painel | As quatro métricas acima, por webhook e no total |
| Alerta de latência | Evento `PENDING` há mais de 10 s, a meta do [PRD](PRD.md) (OBJ-01) |
| Alerta de worker parado | Nenhum ciclo do worker no último minuto |
| Alerta de DLQ | Item novo em `webhook_dead_letter` |

## 10. Dependências e compatibilidade

| Componente | Versão mínima | Observações | Origem |
| --- | --- | --- | --- |
| Node.js | 20 | `fetch` nativo com `AbortSignal` para o envio e `node:crypto` para o HMAC | `package.json` |
| MySQL | 8.0 | Mesmo banco e mesma `DATABASE_URL` da API ([09:30] Bruno) | `docker-compose.yml`; [09:30] Bruno |
| Prisma e `@prisma/client` | 5.22.0 | Nova migração, só aditiva: quatro tabelas e a relação inversa em `Customer` | `package.json`; `prisma/migrations/` |
| Pino | 9.5.0 | Logger existente, sem biblioteca nova ([09:29] Bruno) | `package.json`; [09:29] Bruno |
| Zod | 3.23.8 | Schemas das rotas do módulo | `package.json` |
| Express | 4.21.1 | Rotas do módulo no router existente | `package.json` |
| `uuid` | 11.0.3 | Já usado no request logger | `package.json` |
| Arquivo `.env` | n/a | O worker sobe com o mesmo `.env` da API, porque `env.ts` exige `JWT_SECRET` | `src/config/env.ts` |
| Scripts | n/a | `"worker": "tsx --env-file=.env src/worker.ts"` e `"start:worker": "node --env-file=.env dist/worker.js"`, no molde de `dev` e `start` | [09:11] Larissa; nomes exatos são Proposta, validar com Larissa |
| Revisão de segurança | n/a | Pelo menos dois dias úteis antes do deploy | [09:46] Sofia |

**Garantias de compatibilidade**

- Nenhuma rota ou resposta existente muda; `PATCH /orders/:id/status` responde igual (`src/modules/orders/order.controller.ts`).
- A migração só acrescenta tabelas e não altera colunas existentes (`prisma/migrations/`).
- As rotas novas seguem o prefixo `/api/v1` da API (`src/app.ts`).
- Para os clientes: endpoint https ([09:23] Sofia), verificação do HMAC ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)) e deduplicação por `X-Event-Id` ([ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md)), documentados no portal ([09:26] Marcos).

## 11. Integração com o sistema existente

| Arquivo | Hoje | Como o módulo de webhooks se integra |
| --- | --- | --- |
| `src/modules/orders/order.service.ts` | `changeStatus` roda em `this.prisma.$transaction`; depois de validar a transição e mexer no estoque, faz `tx.order.update` e `tx.orderStatusHistory.create`, e relê o pedido | Logo após `tx.orderStatusHistory.create`, chama `publishWebhookEvent(tx, order, from, to)` com o mesmo `tx` (tipo `TxClient` já declarado no arquivo). O `order` lido no início da transação já tem `orderNumber`, `customerId` e `totalCents`. O construtor e o método `create` não mudam ([09:40] Bruno; [09:41] Bruno) |
| `src/modules/orders/order.status.ts` | Mapa de transições; nenhuma transição leva a PENDING | Sem alteração. Justifica recusar PENDING em `events` (RFC Q13) |
| `src/shared/errors/app-error.ts` | `AppError(message, statusCode, errorCode, details)` | Base das classes `Webhook*Error` da seção 7.1 ([09:28] Bruno) |
| `src/shared/errors/http-errors.ts` e `src/shared/errors/index.ts` | Classes HTTP e específicas (`InvalidStatusTransitionError`, `InsufficientStockError`) e o barrel de exportação | As novas classes `Webhook*Error` entram em `http-errors.ts` e são exportadas em `index.ts`, como as específicas de hoje. Proposta, validar com Bruno |
| `src/middlewares/error.middleware.ts` | Serializa `AppError`, `ZodError` e os erros Prisma P2002 (409) e P2025 (404); o P2003, de chave estrangeira, cai no 500 | Os novos erros são `AppError` e não exigem mudança ([09:29] Bruno). A FK de `webhooks` para `customers` faz `DELETE /customers/:id` de um customer com webhook responder 500, como já acontece hoje com customer que tem pedido: a FK de `orders` é `ON DELETE RESTRICT` (`prisma/migrations/20260519182739_init/migration.sql`) e `src/modules/customers/customer.service.ts` apaga sem checar dependências. Tratar P2003 como 409, no padrão do P2002, é Proposta, validar com Bruno |
| `src/middlewares/validate.middleware.ts` | `validate({ body, query, params })` com Zod | Usado nas rotas do módulo com os schemas de `webhook.schemas.ts`. A checagem de https fica fora dele ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)) |
| `src/middlewares/auth.middleware.ts` | `authenticate` e `requireRole` | `authenticate` no router de webhooks; `authenticate` + `requireRole('ADMIN')` no router de admin ([09:36] Larissa), como em `src/modules/users/user.routes.ts` |
| `src/routes/index.ts` | `Controllers` e `buildApiRouter` montam os módulos | Ganha `webhooks` em `Controllers` e monta `router.use('/webhooks', …)`, `router.use('/admin/webhooks', …)` e `router.use('/customers/:customerId/webhooks', …)`. Este último é um router do módulo de webhooks criado com `Router({ mergeParams: true })`, para ler o `customerId` do path, e serve só a listagem da seção 6.2. O router de customers não muda |
| `src/app.ts` | `buildControllers` instancia repository → service → controller | Instancia `WebhookRepository`, `WebhookService` e `WebhookController` do mesmo jeito |
| `src/shared/http/response.ts` | `paginated()` | Usado na listagem de webhooks e no histórico de entregas |
| `src/shared/logger/index.ts` | Logger Pino com `redact` | Reusado pela API e pelo worker; ganha os caminhos de redact da seção 9 |
| `src/server.ts` | Entry point da API com shutdown gracioso | Modelo de `src/worker.ts` ([09:11] Larissa) |
| `src/config/database.ts` | Cria o `PrismaClient` do processo | Importado pelo worker, que ganha sua própria instância ([09:30] Bruno) |
| `src/config/env.ts` | Valida as variáveis com Zod e encerra o processo se faltar alguma | Nenhuma variável nova. O worker carrega `env.ts` ao importar o logger e o `database.ts`, então precisa de `DATABASE_URL` e também de `JWT_SECRET`, mesmo sem usar JWT |
| `prisma/schema.prisma` | Modelos e enums atuais | Recebe os modelos da seção 4 e `webhooks Webhook[]` em `Customer` |
| `package.json` | Scripts só da API | Recebe os scripts do worker (seção 10) |
| `tests/setup.ts` | Limpa as tabelas antes de cada teste | Passa a limpar também as quatro tabelas novas |
| `tests/helpers/factories.ts` | `bootstrapAuthenticatedUser(role)` cria usuário e token | Usado nos testes do CRUD (OPERATOR) e do replay (ADMIN e OPERATOR) |

Arquivos novos em `src/modules/webhooks/`, no padrão do módulo de pedidos ([09:27] Bruno):

- `webhook.routes.ts`
- `webhook.controller.ts`
- `webhook.service.ts`
- `webhook.repository.ts`
- `webhook.schemas.ts`
- `webhook.publisher.ts`
- `webhook.worker.ts`

Também é novo `src/worker.ts`.

## 12. Critérios de aceite técnicos

| # | Critério | Origem |
| --- | --- | --- |
| CA-01 | Mudança de status com webhook interessado grava a linha na outbox na mesma transação; se a inserção falhar, o status e o histórico ficam como antes | [09:40] Bruno |
| CA-02 | Mudança de status sem webhook interessado não grava nada na outbox | [09:34] Bruno |
| CA-03 | O worker roda com `npm run worker` em processo separado e continua entregando quando a API reinicia | [09:11] Diego; [09:11] Larissa |
| CA-04 | Com o cliente respondendo normalmente, a entrega acontece em menos de 10 s após a mudança de status | [09:02] Marcos |
| CA-05 | O envio leva `Content-Type`, `X-Event-Id`, `X-Webhook-Id`, `X-Timestamp` e `X-Signature`, e a assinatura confere com HMAC-SHA256 do corpo usando a secret do webhook | [09:44] Diego; [09:44] Sofia; [09:22] Sofia |
| CA-06 | Cliente que não responde em 10 s gera falha e novo envio agendado pelos intervalos do ADR-003 | [09:42] Diego |
| CA-07 | Esgotadas as tentativas, o evento aparece em `webhook_dead_letter` com payload, motivo e horário, e sai da outbox (remover a linha em vez de marcá-la é Proposta, seção 5.4) | [09:18] Diego |
| CA-08 | O replay devolve o evento à outbox como pendente; OPERATOR recebe 403, e o log registra o `userId` do ADMIN | [09:18] Diego; [09:36] Sofia |
| CA-09 | Cadastro ou edição com URL `http://` responde 400 `WEBHOOK_INVALID_URL` | [09:23] Sofia; [09:28] Bruno |
| CA-10 | Payload acima de 64KB não é enviado e vai para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE` (o destino é Proposta, RFC Q8) | [09:24] Larissa |
| CA-11 | A secret é devolvida só na criação e na rotação (não mostrá-la em outras respostas é Proposta, RFC Q11); depois da rotação, a anterior expira em 24 h | [09:31] Marcos; [09:21] Sofia |
| CA-12 | O corpo enviado não contém itens do pedido | [09:43] Diego |
| CA-13 | Reenvios do mesmo evento levam o mesmo `X-Event-Id` | [09:25] Diego |
| CA-14 | Alterar o pedido depois da mudança de status não altera o payload já enfileirado | [09:52] Larissa |
| CA-15 | O histórico de entregas mostra sucesso ou falha, payload, response e tempo de resposta | [09:34] Marcos |
| CA-16 | Todos os erros novos do módulo usam prefixo `WEBHOOK_` e passam pelo middleware de erro sem alterá-lo. O tratamento do P2003 (seção 11) é uma mudança à parte, que não depende deles | [09:29] Larissa; [09:29] Bruno |

## 13. Riscos e mitigação

Os riscos de produto estão no [PRD](PRD.md#11-riscos-e-mitigação) e os de arquitetura no [RFC](RFC.md#6-impacto-e-riscos). O R1 do RFC, cliente lento atrasando os demais, é acompanhado pela métrica de latência da seção 9. Aqui ficam só os riscos de implementação. Probabilidade e impacto são estimativas da redação, e as mitigações e planos de contingência sem fonte são Proposta; validar com Larissa.

#### Transação de `changeStatus` mais lenta

- **Origem:** [09:04] Bruno
- **Probabilidade:** média
- **Impacto:** médio. A transação, que “já é pesada” ([09:04] Bruno), ganha a busca de webhooks e a inserção na outbox.
- **Mitigação:**
  - Índice em `webhooks.customerId`.
  - Uma única consulta e um único `createMany` por mudança de status. Proposta, validar com Bruno.
- **Plano de contingência:** medir o tempo de `PATCH /orders/:id/status` antes e depois da feature e, se piorar, revisar os índices com Bruno. Proposta, validar com Bruno.

#### Linhas presas em `PROCESSING` depois de queda do worker

- **Origem:** Proposta, validar com Diego (RFC Q9)
- **Probabilidade:** baixa
- **Impacto:** alto
- **Mitigação:**
  - Recolocar as linhas `PROCESSING` como `PENDING` na inicialização do worker.
- **Plano de contingência:** o alerta de worker parado (seção 9) avisa a operação, que reinicia o processo. Proposta, validar com Diego.

#### Secret ou assinatura aparecendo em log

- **Origem:** `src/shared/logger/index.ts`
- **Probabilidade:** média
- **Impacto:** alto
- **Mitigação:**
  - Novos caminhos no `redact` do logger (seção 9). Proposta, validar com Sofia.
  - Revisão de segurança antes do deploy ([09:46] Sofia).
- **Plano de contingência:** rotacionar a secret exposta (seção 6.5) e avisar o cliente. Proposta, validar com Sofia.

#### Outbox crescendo sem arquivamento

- **Origem:** [09:08] Diego
- **Probabilidade:** alta
- **Impacto:** baixo
- **Mitigação:**
  - Índices em `status` e `createdAt` ([09:08] Diego).
  - O arquivamento fica para depois, fora desta feature ([09:08] Diego).
- **Plano de contingência:** se a leitura da outbox ficar lenta antes de existir o arquivamento, reabrir com Diego a decisão de arquivar, hoje fora desta feature. Proposta, validar com Diego.

#### Webhook cadastrado com PENDING nunca recebe nada

- **Origem:** `src/modules/orders/order.status.ts`; RFC Q13
- **Probabilidade:** baixa
- **Impacto:** baixo
- **Mitigação:**
  - O schema recusa PENDING em `events`.
- **Plano de contingência:** se a RFC Q13 decidir que a criação do pedido gera evento, publicar também em `create`. Proposta, validar com Marcos.
