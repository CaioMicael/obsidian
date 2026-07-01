# Arquitetura Orientada a Eventos (EDA)

Numa arquitetura request-response tradicional, serviços chamam uns aos outros diretamente. Se o Payment Service cai, o checkout inteiro falha. Se você precisa adicionar um novo serviço (ex: detecção de fraude), precisa **modificar serviços existentes**.

A **Event-Driven Architecture (EDA)** resolve isso desacoplando serviços através de eventos: serviços publicam *o que aconteceu*, e outros serviços reagem.

---

## O problema: acoplamento forte em microsserviços

Na arquitetura síncrona tradicional:

1. **Acoplamento forte:** o Order Service precisa conhecer todos os serviços downstream
2. **Ponto único de falha:** se o Payment Service cai, o checkout falha
3. **Difícil de escalar:** todos os serviços precisam escalar juntos
4. **Difícil de estender:** adicionar fraude exige modificar o Order Service
5. **Bloqueio síncrono:** o Order Service espera todos responderem

---

## O que é EDA?

Padrão de design onde serviços comunicam **produzindo e consumindo eventos**, em vez de chamarem uns aos outros diretamente:

1. **Publicam eventos** quando algo acontece (`OrderCreated`, `PaymentProcessed`)
2. **Assinam (subscribe)** eventos que lhes interessam
3. **Reagem** independentemente — cada serviço decide o que fazer

### Conceitos-chave

| Conceito | Descrição |
|---|---|
| **Event** | Registro do que aconteceu (imutável, com timestamp) |
| **Event Producer** | Serviço que publica eventos (ex: Order Service publica `OrderCreatedEvent`) |
| **Event Consumer** | Serviço que assina e processa eventos (ex: Notification Service) |
| **Event Bus / Message Broker** | Infra que roteia eventos (Kafka, RabbitMQ, AWS EventBridge) |

Um evento típico:

```json
{
  "event_id": "evt_123",
  "event_type": "OrderCreatedEvent",
  "order_id": "order_456",
  "user_id": "user_789",
  "total_amount": 99.99,
  "timestamp": "2024-01-15T10:30:00Z",
  "version": "1.0"
}
```

---

## Síncrono vs Event-Driven

| | Request-Response (síncrono) | Event-Driven (assíncrono) |
|---|---|---|
| Order Service espera todos os serviços (lento) | Order Service responde imediatamente (rápido) |
| Se qualquer serviço cai, o fluxo todo falha | Serviços processam independentemente (resiliente) |
| Acoplamento forte (conhece todos) | Acoplamento fraco (não conhece os consumers) |

---

## Padrões de EDA

### Pattern 1: Pub/Sub (Publish-Subscribe)

Múltiplos consumers assinam o mesmo tópico de eventos. Cada um processa o evento independentemente.

```
                   ┌──> Inventory Service
OrderCreated ──────┼──> Payment Service
   (tópico)        ├──> Notification Service
                   └──> Analytics Service
```

Casos de uso: processamento de pedidos, atividade de usuário (analytics + recomendações + notificações), eventos de sistema (deploy → monitoring + logging + alerting).

### Pattern 2: Event Sourcing

Armazena **todos os eventos como fonte da verdade**. O estado é reconstruído reproduzindo (replay) os eventos. Aprofundado em [[16 - Event Sourcing e CQRS]].

### Pattern 3: CQRS

Separa o modelo de **escrita (commands)** do de **leitura (queries)**. Commands produzem eventos; queries consomem eventos. Aprofundado em [[16 - Event Sourcing e CQRS]].

---

## Saga: transações distribuídas

No checkout de e-commerce, múltiplos serviços participam (inventário, pagamento, warehouse, notificação). Como garantir consistência sem 2-phase commit?

A **Saga** quebra a transação de negócio numa sequência de **transações locais**, cada uma no banco de um serviço, e dá a cada passo uma **transação compensatória** (que avança para frente desfazendo logicamente o passo — um estorno, não um rollback de banco). A versão event-driven (acima é a **choreography**, sem coordenador):

1. Order Service publica `OrderCreatedEvent`
2. Inventory Service consome → reserva → publica `InventoryReservedEvent`
3. Order Service consome → publica `ProcessPaymentEvent`
4. Payment Service consome → processa → publica `PaymentProcessedEvent`
5. Order Service consome → publica `FulfillOrderEvent`
6. Warehouse consome → cria pick list → publica `OrderFulfilledEvent`
7. Notification consome → envia email de confirmação

Se uma etapa falha, eventos compensatórios desfazem as anteriores em ordem reversa. Resiliente: se a notificação falha, o pedido ainda é processado.

A alternativa à choreography é a **orchestration**: um serviço dedicado (state machine persistida) comanda cada passo e centraliza a visibilidade. A Saga troca **isolamento** por disponibilidade — exige idempotência, semantic locks e bom tooling para sagas travadas (STUCK).

> **Aprofundamento completo** (choreography vs orchestration, pivot/forward vs backward recovery, transactional outbox, nested sagas, backpressure, Saga vs Process Manager, frameworks): [[19 - Saga Pattern]].

---

## Event Store

Mesmo usando Kafka, vale armazenar eventos num banco para queryabilidade e recuperação:

```sql
CREATE TABLE event_store (
    event_id      VARCHAR(50) PRIMARY KEY,
    event_type    VARCHAR(50) NOT NULL,
    aggregate_id  VARCHAR(50) NOT NULL,   -- ex: order_id
    event_data    JSONB NOT NULL,
    timestamp     TIMESTAMP NOT NULL,
    kafka_offset  BIGINT,
    INDEX idx_aggregate_id (aggregate_id),
    INDEX idx_event_type (event_type)
);
```

**Por quê?** Query por `order_id` (Kafka não suporta query por chave), replay para recuperar estado, audit trail completo, base para event sourcing.

---

## Trade-offs

| Prós | Contras |
|---|---|
| Acoplamento fraco | Mais partes móveis (broker, schemas) |
| Escalabilidade independente | Eventual consistency |
| Resiliência (uma falha não derruba o resto) | Debugging distribuído mais difícil |
| Flexibilidade (fácil adicionar consumers) | Testes mais complexos |
| Não-bloqueante | Ordenação de mensagens é desafiadora |
| Audit trail via event sourcing | Exige idempotência (processamento duplicado) |

---

## Quando usar (e não usar)

**Use quando:** múltiplos consumers reagem ao mesmo evento, processamento assíncrono é aceitável, alta throughput (milhões de eventos), acoplamento fraco importa, event sourcing é necessário.

**Não use quando:** resposta síncrona é necessária (usuário espera o resultado), strong consistency é obrigatória, CRUD simples (overkill), baixo volume.

---

## Boas práticas

1. **Consumers idempotentes** — lide com eventos duplicados graciosamente (veja [[08 - CAP Theorem e Sistemas Distribuídos]])
2. **Versione eventos** — suporte evolução de schema, mantenha retrocompatibilidade
3. **Armazene eventos** — Event Store para queryabilidade e recuperação
4. **Monitore** — rastreie lag, erros, throughput
5. **Circuit breakers** — previna falhas em cascata (veja [[17 - Padrões de Resiliência]])
6. **Dead letter queues** — trate eventos que falharam

> **Lembre:** EDA troca consistência imediata por escalabilidade e flexibilidade. Escolha-a quando precisar escalar, desacoplar serviços e processar eventos de forma assíncrona — não como default para tudo.

---

## Do's & Don'ts na prática (pub/sub + event bus)

Os padrões-base do EDA são pub/sub e o event bus. Um pub/sub in-process em C# tem três papéis: **Publisher** (emite quando algo acontece), **Event bus/broker** (roteia), **Subscriber** (reage). Em produção (ASP.NET Core), o event bus resolve `IEventHandler<TEvent>` via DI. As armadilhas que derrubam quem migra para EDA:

| Tema | ✅ Do | ❌ Don't |
|---|---|---|
| **Nome do evento** | Passado (`OrderPlaced`) — descreve um fato | Imperativo (`PlaceOrder`) — isso é comando |
| **Comando vs evento** | Comando = "faça isto" (1 destinatário); evento = "isto aconteceu" (N subscribers) | Usar evento para dirigir um comando de destinatário único |
| **Tamanho do evento** | *Thin event / fat handler*: só IDs e fatos-chave; o subscriber busca o resto | Despejar objeto de domínio inteiro (vaza detalhe, acopla) |
| **Momento de publicar** | Publicar **depois** de persistir o estado | Publicar antes do write no banco (subscribers reagem a uma mentira se o save falha) |
| **Erros no handler** | Capturar e logar **dentro** do handler (falha de um não cascateia) | Deixar exceção escapar para o bus (`Task.WhenAll` sem try/catch surge no publisher) |
| **Entrega duplicada** | Handlers **idempotentes** — o broker entregará mais de uma vez | Assumir entrega *exactly-once* |
| **Trabalho longo** | Enfileirar para background job | Bloquear o handler síncrono gerando PDF de 10 páginas |
| **Schema** | Versionar desde o dia 1 — campo novo **opcional com default** ou novo tipo (`OrderPlacedV2`) | Remover/renomear campos de um evento existente |

**Publicação sem subscriber não é erro** — deixe o publish ter sucesso mesmo com zero subscribers.

### Não crie cadeias de eventos sem pensar

É tentador encadear: `OrderPlaced → PaymentInitiated → PaymentProcessed → InventoryReserved → ShipmentScheduled`. Cada passo é ok isolado, mas a cadeia vira uma **transação distribuída disfarçada**: se `InventoryReserved` falha, o que acontece com o pagamento já processado? Você precisa de eventos compensatórios — ou seja, uma **Saga** explícita ([[19 - Saga Pattern]]). Modele workflows longos como sagas/process managers **desde o início**.

> Próximos passos naturais a partir do pub/sub in-process: **message broker real** (RabbitMQ/MassTransit, Azure Service Bus) para durabilidade e DLQ; **outbox pattern** para publicar sse-e-somente-se a transação commitar; **saga/choreography** para workflows longos. Broker: veja o trade-off em [[23 - Kafka vs RabbitMQ]]; idempotência de handlers em [[24 - Idempotência e Deduplicação]].

---

## Fontes

- *"Event-Driven Architecture — Building Loosely Coupled Distributed Systems"*
- *"Architecture Patterns That Actually Scale in 2025: The Only Three You Truly Need"*
- *"Microservices Patterns — SAGA Pattern"*
- *"Event-Driven Architecture: Do's and Don'ts (with C# Examples)"*

---

## Ver também

- [[19 - Saga Pattern]]
- [[07 - Filas de Mensagens]]
- [[16 - Event Sourcing e CQRS]]
- [[17 - Padrões de Resiliência]]
- [[10 - Microsserviços vs Monolito]]
- [[14 - Trade-offs de Design]]
- [[23 - Kafka vs RabbitMQ]]
- [[24 - Idempotência e Deduplicação]]
