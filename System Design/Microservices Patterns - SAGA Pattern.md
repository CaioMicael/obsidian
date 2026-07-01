
## Why Distributed Transactions Are Hard

In a monolith, you get ACID for free. One database. One transaction. If anything fails, the whole thing rolls back. Clean. Simple.

Microservices shatter this guarantee. When placing an order, you need to coordinate across an **Order Service**, an **Inventory Service**, a **Payment Service**, and a **Shipping Service** — each owning its own database. There is no global transaction manager that spans all four. If Payment succeeds but Inventory fails, you have charged the customer for something you cannot fulfill. If Shipping is booked but Payment never went through, you have shipped for free.

This is the **distributed transaction problem** — and it is one of the most painful realities of microservices architecture.

The traditional answer to this was **Two-Phase Commit (2PC)**: a coordinator asks all participants to “prepare” and, only when all confirm readiness, tells them all to “commit.” But 2PC has serious problems in practice: it blocks resources during the prepare phase, it requires all services to be available simultaneously, and a single coordinator failure can leave the entire system in a stuck state. It is also deeply at odds with the independence and autonomy that microservices promise.

The **Saga Pattern** is the modern answer.

## What Is the Saga Pattern?

A Saga is a sequence of **local transactions**. Each step in the saga executes a local transaction on a single service’s database. Instead of one big atomic operation, you break the business transaction into smaller steps that can each succeed or fail independently.

The critical addition is the concept of **compensating transactions**. Every step in a saga must have a corresponding compensating action — a way to undo what it did if something later in the sequence fails. If step 4 fails, the saga runs compensating transactions for steps 3, 2, and 1 in reverse order, returning the system to a consistent state.

This is not a true rollback in the database sense — you cannot un-charge a credit card by reverting a row. Instead, you issue a refund. The compensation is a new, forward-moving operation that logically cancels the previous one. This is a subtle but important distinction.

There are two primary ways to implement sagas: **Choreography** and **Orchestration**. They are fundamentally different in how services are coordinated, and choosing between them is one of the most consequential architectural decisions you will make.

## Choreography-Based Sagas

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*ofCd6xRY4rEC-3dcbDt8Og.png)

In choreography, there is **no central controller**. Services communicate exclusively through events. Each service knows what events it should listen to, performs its local transaction, and publishes a new event that the next service in the chain picks up.

The happy path for an e-commerce order looks like this:

1. The **Order Service** creates a pending order and publishes `ORDER_CREATED`
2. The **Inventory Service** listens for `ORDER_CREATED`, reserves the stock, and publishes `INVENTORY_RESERVED`
3. The **Payment Service** listens for `INVENTORY_RESERVED`, charges the customer, and publishes `PAYMENT_PROCESSED`
4. The **Shipping Service** listens for `PAYMENT_PROCESSED`, schedules a delivery, and publishes `SHIPMENT_SCHEDULED`
5. The **Order Service** listens for `SHIPMENT_SCHEDULED` and marks the order as confirmed

Each service is decoupled. None of them know about each other — they only know about the events they consume and produce. This is beautifully aligned with microservices autonomy.

### What Happens When Choreography Fails?

Now suppose payment is declined. The Payment Service cannot process the transaction, so instead of publishing `PAYMENT_PROCESSED`, it publishes `PAYMENT_FAILED`. The Inventory Service must be listening for this event, and when it arrives, it releases the reserved stock. The Order Service marks the order as cancelled.

Every service must handle both the success event and the failure event of the previous step — and must publish its own failure event if something goes wrong. The more services you have, the more failure paths you need to model.

### Strengths of Choreography

- **Loose coupling** — services don’t know about each other, only about events
- **High availability** — no single coordinator to fail
- **Natural fit for event-driven systems** — if you are already using Kafka or RabbitMQ, this integrates cleanly
- **Easy to add new participants** — a new service can subscribe to existing events without modifying anything else

### Weaknesses of Choreography

- **Distributed logic** — the overall business workflow is spread across many services. To understand what “place an order” does end-to-end, you have to read every service’s event handlers
- **Hard to debug** — tracing a failed saga means correlating log entries across multiple services using a correlation ID
- **Risk of cyclic dependencies** — as the system grows, event chains can become tangled
- **Difficult to test** — integration testing requires standing up the entire event infrastructure

## Orchestration-Based Sagas

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*s_n-em8zAfoQZRO3LRzY8g.png)

In orchestration, a **dedicated service** — the Saga Orchestrator — is responsible for the entire workflow. It sends commands to each participant service and waits for replies. It is the only entity that knows the full sequence of steps. Participant services have no knowledge of the saga or of each other — they simply respond to commands.

This is a command-driven model. The orchestrator tells each service what to do (rather than services reacting to events). Replies come back as responses or as reply events.

The orchestrator is implemented as a **state machine**. At any given moment, it knows:

- Which step the saga is currently on
- What the result of each completed step was
- Which compensating transactions need to be run if something goes wrong

A common implementation is to persist this state machine to a database, making the saga resumable after a crash. Frameworks like **Axon**, **Temporal**, **Conductor**, or **AWS Step Functions** provide this infrastructure.

### Strengths of Orchestration

- **Centralized visibility** — the entire business workflow is in one place, easy to read and reason about
- **Explicit state management** — you can query the orchestrator to know exactly where any saga is in its lifecycle
- **Easier debugging** — one place to look for what happened
- **Fine-grained timeout and retry control** — the orchestrator can enforce timeouts per step and retry with backoff
- **Simpler participant services** — participants just respond to commands; they don’t need to know the workflow

### Weaknesses of Orchestration

- **The orchestrator becomes a God object** — if not carefully designed, it can accumulate business logic and become a bottleneck
- **Tighter coupling to the orchestrator** — participant services become coupled to the orchestrator’s command protocol
- **Single point of failure** — the orchestrator must be highly available, which adds operational complexity
- **More infrastructure** — you need to deploy, scale, and monitor the orchestrator service

## Compensating Transactions — Undoing What Was Done

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*TtsoMyGgaKF-prNgItb2aA.png)

Compensating transactions are the heart of the Saga pattern, and they are worth understanding precisely.

A compensating transaction is **not** a database rollback. When a database transaction rolls back, it is as if it never happened — the state is restored atomically by the storage engine. A compensating transaction is a **new operation** that is the logical inverse of the one it undoes. It leaves a trace. It shows up in audit logs. It may trigger its own side effects.

This distinction has real consequences:

**Example:** The Inventory Service reserved 10 units of a product. The compensating transaction releases those 10 units back to available stock. This runs after the reservation was committed. Another service may have read the inventory between the reservation and the release — they will have seen a lower stock count during that window. This is the **intermediate inconsistency** that sagas deliberately accept.

There are three types of transactions in a saga:

**Compensatable transactions** — steps that can be undone via compensation. All steps prior to the point of failure must have a compensation defined.

**Pivot transactions** — the “point of no return.” Once this transaction commits, the saga proceeds to completion. If it fails, we compensate everything before it. Steps after a pivot are retriable.

**Retriable transactions** — steps after the pivot that are guaranteed to eventually succeed. For example, once payment is processed, scheduling a delivery should always succeed eventually (with enough retries). These steps do not need a compensation because the saga will keep retrying them.

## Saga Failure Modes and State Machine

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*mJBmQUOTwIR683MkcDrKkA.png)

A saga at any point in time exists in a well-defined state. This state machine makes the saga durable: if the orchestrator crashes and restarts, it reads the last persisted state and resumes from there. This is why storing saga state in a database is not optional — it is what gives you reliability.

The most dangerous state is **STUCK**. This happens when the compensation itself fails — for example, the Inventory Service is down when the saga tries to release stock. This cannot be resolved automatically. Your system must:

1. Send this failure to a **dead-letter queue (DLQ)** for investigation
2. Alert an on-call engineer
3. Provide tooling to manually replay or force-complete individual steps

Building good tooling around stuck sagas is often an afterthought — and it is the thing that kills you at 2am.

## Idempotency — The Non-Negotiable Requirement

Sagas retry failed steps. The message broker may deliver a message more than once. The network may time out and the caller retries. This means every saga step must be **idempotent** — processing the same command or event twice must produce the same result as processing it once.

The standard implementation is an **idempotency key**. When the Payment Service receives a “charge $50 for order #1234” command, it first checks its database for whether it has already processed this command (keyed on the order ID and command type). If it has, it returns the cached result without processing again.

BEFORE processing: check idempotency_log WHERE saga_id = ? AND step = ?  
IF found: return cached result  
IF not found: process transaction, then INSERT into idempotency_log

Without idempotency, a retry storm can result in a customer being charged multiple times, inventory being reserved twice, or shipments being scheduled in duplicate. This is not a theoretical concern — it is a production incident waiting to happen.

## Choreography vs Orchestration — Head to Head

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/1*0v0aJFybkyFMmldek7aJBA.png)

Choreography lets services react to events independently, enabling loose coupling but making flows harder to trace and control.

Orchestration centralizes workflow logic in a coordinator, improving visibility and control at the cost of tighter coupling.

## Semantic Lock — An Often-Overlooked Saga Problem

There is a subtle but important problem called the **semantic lock** (or “lack of isolation”) problem.

In a traditional ACID transaction, **isolation** means your transaction cannot see the intermediate state of another concurrent transaction. With sagas, this guarantee does not exist. Because each step commits independently, another saga or external read can observe the in-between state of a running saga.

Consider two sagas running concurrently:

- Saga A has reserved inventory for order #1001 and is waiting for payment
- Saga B tries to check available inventory for order #1002 — it sees the reduced stock count from Saga A’s reservation

If Saga A’s payment then fails and it compensates (releases the reservation), Saga B may have already made decisions based on the lower count. This is called a **dirty read** at the saga level.

There are countermeasures:

**Semantic locks** — mark records with a “locked” or “pending” flag while a saga is processing them. Other sagas that encounter a locked record must either wait or fail-fast. The lock is cleared when the saga completes or compensates.

**Pessimistic views** — always report the most conservative version of state. An inventory check during a saga returns `available - all_pending_reservations`, even if those reservations might be released.

**Re-read before commit** — at the pivot step, re-read the state to ensure nothing has changed. If the data has been modified since the saga started, abort and restart.

_Semantic locks ensure correctness by marking entities with an in-progress state, preventing conflicting operations during a saga._

_Pessimistic view ensures safety by treating all in-progress operations as already successful, avoiding over-commitment of resources._

_Re-read before commit ensures correctness by validating the latest state before the pivot step — the irreversible point in a saga — preventing inconsistent commits due to stale data._

None of these are perfect. The Saga pattern trades **isolation** for availability and scalability. You must explicitly design for this tradeoff in every step.

## Implementing Sagas — Practical Patterns

### Using an Event Store with Choreography

For choreography-based sagas, the recommended infrastructure is an **event log** (such as Kafka with compacted topics). Each domain event is published to a topic. Services subscribe to relevant topics. The key disciplines are:

**Transactional outbox pattern** — when a service needs to publish an event as part of its local transaction, it writes the event to an `outbox` table in the same database transaction as its business data update. A separate relay process reads from the outbox and publishes to Kafka. This guarantees that the event is published if and only if the local transaction succeeded.

Without the outbox pattern, you have a gap: the local database commit succeeds but the Kafka publish fails. The saga gets stuck silently with no event published.

**Correlation ID** — every saga instance gets a unique ID that flows through every event and command in the chain. Every service stamps this ID on its outgoing events. This is your lifeline for tracing a saga end-to-end in your observability stack.

### Using a Saga Orchestrator with a State Machine Framework

For orchestration, popular frameworks include:

**Temporal** — a durable execution platform. You write your saga as a regular function with `await` calls. Temporal persists every step's state and replays the function from the beginning using the recorded history when the worker restarts. You get fault tolerance without writing any state management code.

**Axon Framework** — a Java framework designed explicitly for sagas. Saga classes annotate methods with `@SagaEventHandler` and `@StartSaga`/`@EndSaga`. The framework handles state persistence, event routing, and compensation.

**AWS Step Functions** — a managed service for long-running workflows. You define states and transitions in a JSON state machine. Step Functions handles retries, timeouts, and parallel execution. Works well for AWS-native architectures.

## Real-World Example — E-commerce Order Flow End to End

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*EggMCxuYpMfd-aKi4Fzzog.png)

This diagram shows a production-realistic order saga with all three transaction types clearly separated. Let’s walk through the failure scenarios:

**Scenario 1: Reserve Stocks fails (Step 1)** The orchestrator receives `RESERVE_STOCK_FAILED`. It triggers `releaseStock()` on the Inventory Service (C1), then reject the order . One compensations, clean rollback.

**Scenario 2: Payment fails (Step 2)** The orchestrator receives `PAYMENT_DECLINED`. It triggers `releaseStock()` on the Inventory Service (C1), then marks the order as `CANCELLED`. Two compensations, clean rollback.

**Scenario 3: Fraud check fails (Step 3)** The fraud check is the pivot. If it fails, the orchestrator triggers `issueRefund()` (C2) and `releaseStock()` (C1) in reverse order. The customer gets a refund. If it passes — even if Step 4 then fails — we do not refund. We keep retrying Step 4.

**Scenario 4: Shipping fails (Step 4)** Step 4 is retriable. The orchestrator retries with exponential backoff. If the Shipping Service has an outage, the saga waits and retries. A human-readable “scheduling delivery” state is shown to the customer. Importantly, no compensation is triggered — we have committed.

## Anti-Patterns to Avoid

### 1. Shared Database Between Saga Steps

If two saga steps read/write the same database table directly, you lose the data sovereignty that makes microservices meaningful. A saga step should interact with its own service’s database only. Cross-service data access must go through the service’s API.

### 2. Long-Running Sagas Without Timeouts

Every step in a saga should have a timeout. If the Payment Service does not respond within 10 seconds, the orchestrator should either retry or fail the step. Sagas that wait indefinitely for a response will accumulate in your system and consume resources.

### 3. Sagas That Are Too Fine-Grained

Not every operation needs to be a saga. If you are creating a saga for a simple read-modify-write within a single service, you are adding unnecessary complexity. Sagas are for **cross-service business transactions**. Within a single service, use a local database transaction.

### 4. Missing Observability

A saga that fails silently is a nightmare. Every saga must emit events at each state transition. Your monitoring system must track:

- Active sagas by state
- Stuck sagas count
- Average saga duration
- Compensation rate (high rate = systemic problem)

### 5. Using Sagas for Everything

Sagas accept eventual consistency. If your business requirement is true atomicity (all-or-nothing, visible to no one until complete), sagas cannot give you that. Some use cases — financial double-entry bookkeeping, for instance — genuinely require stronger guarantees. In those cases, design around co-location (same database, same service) rather than forcing sagas.

## Observability — Monitoring Your Sagas in Production

Every saga must be observable. This is not optional; it is what tells you when something is wrong before your customers call you.

**Structured logging** — log every state transition with the saga ID, step name, outcome, and timestamp. Use a structured format (JSON) so your log aggregator can query by saga ID.

**Distributed tracing** — use OpenTelemetry to create a span for each saga step. A single trace should show the entire saga timeline: when each step started, how long it took, and whether it succeeded or triggered compensation.

**Metrics to track:**

- `saga_started_total` — counter of sagas initiated
- `saga_completed_total` — counter of successful sagas
- `saga_compensated_total` — counter of sagas that triggered compensation
- `saga_stuck_total` — gauge of sagas in STUCK state (alert on this immediately)
- `saga_step_duration_seconds` — histogram per step name
- `saga_total_duration_seconds` — histogram of end-to-end saga duration

**Dead-letter queue monitoring** — when a compensation fails, the event goes to a DLQ. Monitor your DLQ depth. Non-zero DLQ depth means data inconsistency is accumulating.

## Saga vs. 2PC — A Final Comparison

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*Lb8uTsXhPX2ul37QoJtiWA.png)

The table above illustrates why 2PC fell out of favour in distributed systems. It was designed for co-located databases where locks are cheap and network failures are rare. In a cloud-native world with independent services, polyglot persistence, and the expectation of partial failures, 2PC is a liability. The Saga pattern accepts that consistency will be eventual, and designs the system explicitly around that reality.

## When Should You Use the Saga Pattern?

Use sagas when:

- Your business transaction must span **two or more microservices** that each own their own database
- The operation is **long-running** — lasting more than a few milliseconds — where holding database locks would cause contention
- You can define a meaningful **compensating action** for each step
- Your business domain can tolerate **eventual consistency** — a brief window where the system is in an intermediate state

Do not use sagas when:

- All the data lives in a **single service’s database** — use a local transaction instead
- You need **strict isolation** — no other transaction can see intermediate state until yours commits
- The compensation is impossible or unclear — if you cannot undo a step, you need a different design (or to accept the step is always safe to proceed)
- The workflow has fewer than two services — you are adding complexity for no benefit

## Saga vs. Process Manager — A Distinction That Matters

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*Xz3FBKLId-7dL6Gz7IOD_g.png)

These two terms are frequently used interchangeably — even in respected engineering literature — which causes real confusion when teams try to implement them.

A **Saga** is a domain participant. It owns data, it writes to a database, and it knows what things _mean_ in business terms. An Order Saga knows that an order exists, what state it is in, and what “cancel” means. When a step fails, the saga can issue compensations because it has the context to understand what needs to be undone.

A **Process Manager** is a pure routing mechanism. It listens for events, makes decisions about what to do next, and routes commands to other services. It owns no domain data, persists no business records, and cannot compensate anything. It simply knows: “when event A arrives, send command B to service C.”

The practical difference: if the thing you are building needs to cancel, refund, or reverse operations — it is a saga. If it is purely sequencing a set of fire-and-forget operations with no undo — it is a process manager.

In an e-commerce system: the **Order Placement workflow** is a saga (it can cancel the order, refund payment, release inventory). The **Post-Purchase Communication workflow** — send a confirmation email, update the CRM, trigger a review request after 7 days — is a process manager. There is nothing to compensate if a welcome email was sent.

Getting this wrong leads to over-engineering: teams implement compensating transactions for operations that are either not reversible or simply do not need to be.

## Forward Recovery vs. Backward Recovery

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*Pf4t1aVvaRQSRIiNp37z9Q.png)

When a saga step fails, you have a fundamental choice to make: go backward or go forward. Most engineers default to “compensate and roll back” — but that is wrong for a large class of failures.

**Backward recovery** compensates all previously completed steps and terminates the saga in a failed state. This is correct when the failure is _final and intentional_ — a declined payment, a fraud flag, an item that is genuinely out of stock. There is no value in waiting; the business outcome cannot happen.

**Forward recovery** retries the failed step until it succeeds. This is correct when the failure is _transient_ — the target service has a brief outage, a network partition resolves, a rate limit clears. You already passed the point of no return (the pivot). The payment was charged. You cannot refund it just because the Email Service was down for 30 seconds.

The decision tree for a saga failure is:

1. Is this step after the pivot? → Must use forward recovery. Compensating would undo a committed financial or legal action.
2. Is the failure transient (network, timeout, 503)? → Retry with exponential backoff and jitter.
3. Is the failure permanent (business rule violation, 4xx, validation error)? → Compensate backward.
4. Is the step a side effect that cannot be undone (email sent, webhook fired, audit log written)? → Forward recovery only. Design these as retriable-idempotent.

The interaction between forward recovery and idempotency is tight. If the Email Service times out and you cannot tell whether the email was sent before the timeout, you must retry — and the Email Service must detect the duplicate and suppress the second send. Without idempotency keys, forward recovery turns into duplicate email storms.

## Nested Sagas and Sub-Sagas

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*lGgdEH2dlIu3X4ayUixXnw.png)

As systems scale, sagas need to compose. A parent saga can spawn multiple child sagas — either sequentially or in parallel — and wait for their results before proceeding.

The canonical example is a **marketplace order**: a single cart may contain items from three different vendors. The parent saga needs all three vendors to confirm before it charges the customer. Each vendor fulfillment is itself a saga with its own steps and compensations.

The key rules for nested sagas:

**A parent saga cannot commit until all child sagas report.** If Vendor B fails, the parent must compensate the already-successful Vendor A and Vendor C child sagas — even though those child sagas themselves succeeded internally.

**Child saga compensations are triggered by the parent, not automatically.** When the parent decides to roll back, it sends a compensation command to each child saga. Each child then runs its own compensations in reverse. The parent waits for all children to confirm compensation before marking itself as COMPENSATED.

**Child saga failures bubble up as a result, not a side effect.** A child saga should never directly trigger parent-level decisions. It reports success or failure; the parent decides what to do next. This keeps the saga hierarchy clean and avoids tight coupling between levels.

**Partial fulfillment is a valid alternative to full rollback.** In the vendor example, a business might choose to proceed with Vendors A and C and simply remove Vendor B’s items from the cart. This is a valid design decision — it changes the parent saga’s pivot logic, but it eliminates the need to compensate successful children. Model this explicitly as a separate state in your parent saga’s state machine.

Frameworks like Temporal handle nested sagas elegantly through child workflows. Axon uses `sagaEventHandler` chaining with explicit parent-child correlation IDs.

## Lost Update and Dirty Write Anomalies

The article covered **semantic locks** and the lack of isolation in sagas. Two related anomalies deserve explicit attention because they manifest differently and require different countermeasures.

### Lost Update

A lost update occurs when two concurrent sagas read the same data, both modify it based on their read, and one overwrites the other’s changes — with neither knowing the other existed.

**Example:**

- The current warehouse stock for Product X is 10 units
- Saga A reads: 10 units. Plans to reserve 6.
- Saga B reads: 10 units (before Saga A commits). Plans to reserve 8.
- Saga A writes: stock = 4 (10–6). Succeeds.
- Saga B writes: stock = 2 (10–8). Succeeds.
- Reality: 14 units were reserved but only 10 existed.

The countermeasure is **optimistic locking**. The inventory row carries a version number. Each saga reads the version alongside the stock count. When writing, the update includes a `WHERE version = ?` clause. If the version has changed since the read (another saga updated it), the write fails and the saga retries from the read. Only one saga can win; the other replays cleanly.

### Dirty Write

A dirty write is rarer but more severe. It occurs when two sagas overwrite each other’s _uncommitted_ intermediate state.

**Example:**

- Saga A reserves Product X for order #1001 and sets `reserved_by = "order-1001"` on the inventory row
- Saga B reserves the same Product X for order #1002 before Saga A’s overall saga completes, overwriting `reserved_by = "order-1002"`
- Saga A’s compensation now cannot find its reservation to release — the data was overwritten

The countermeasure is the **semantic lock** covered earlier: mark records with a status (LOCKED, IN_PROGRESS) that prevents other sagas from selecting them until the lock is released. Combined with a timeout on the lock (to handle STUCK sagas that never release), this prevents dirty writes entirely.

Both anomalies stem from the same root: sagas do not have isolation, so you must build it explicitly at the application layer wherever it matters to your business.

## Backpressure in Choreography-Based Sagas

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*xQYGyTuxaafexotl5Mv-AA.png)

Backpressure is the hidden failure mode of choreography-based sagas, and it typically does not appear in design reviews — it appears at 3am during a flash sale.

In choreography, every service publishes events as fast as it can complete its local transaction. There is no coordinator to pace this. When a downstream consumer is slower than the upstream producer — because it has a slow database query, an external API call, or simply lower capacity — events pile up in the broker.

The dangerous part: **the system appears healthy from the producer’s perspective**. Orders are being placed successfully. Events are being published successfully. But the downstream services — Inventory, Payment, Shipping — are processing a backlog that is hours or days old. Customers are seeing their orders in “processing” indefinitely.

Kafka’s consumer lag metric is your early warning. If `max consumer lag` on the `order-events` topic is growing rather than staying flat, you have a backpressure problem.

**The four mitigations:**

**Scale consumers** — add more replicas of the slow service and add more Kafka partitions to the topic. More consumers can process in parallel. This is the first and usually the easiest fix.

**Rate-limit producers** — the Order Service can throttle its own event output. When the Kafka consumer lag for the next topic exceeds a threshold, the Order Service starts rejecting new orders with a “503 Service Temporarily Unavailable” rather than letting the backlog grow without bound. This is backpressure propagated backward: the system tells users to wait rather than silently queueing their work.

**Consumer circuit breaker** — the Inventory Service detects it is falling behind and deliberately slows its acknowledgement rate, signalling to Kafka to reduce how fast it delivers the next batch. This creates breathing room for the consumer to drain the backlog.

**Priority queues** — for systems with tiered customers (premium vs standard), route events to separate Kafka topics. The premium topic is consumed first; the standard topic waits. This does not reduce total load but ensures your highest-value customers are not impacted.

A final note: this problem does not exist in orchestration in the same way. The orchestrator sends a command to the Inventory Service and waits for a reply before issuing the next command. The pacing is natural — the system cannot process Order N+1 until Order N’s inventory step completes. This is one of the underappreciated operational advantages of orchestration at scale.

## Summary

The Saga pattern is one of the fundamental building blocks of well-designed microservices architecture. It acknowledges a hard truth: in a distributed system, you cannot have both availability and strong consistency across service boundaries. Instead of pretending otherwise with a fragile coordinator like 2PC, sagas embrace eventual consistency by designing every business transaction as a recoverable sequence of local steps.

The key disciplines are:

**Compensate everything compensatable.** Every step that can fail must have a well-tested compensating transaction. The failure path is as important as the happy path — test it just as rigorously.

**Idempotency is not optional.** Messages will be delivered more than once. Steps will be retried. Every participant must handle duplicates gracefully.

**Make state observable.** You cannot manage what you cannot see. Instrument every saga with structured logs, traces, and metrics. Alert immediately on stuck sagas.

**Choose the right style for your context.** Choreography works beautifully for simple, event-driven flows. Orchestration shines when workflows are complex, long-running, or require fine-grained control. Many real systems use both — choreography for domain events, orchestration for business process sagas.

The Saga pattern will not make distributed transactions easy. Nothing will. But it will make them **honest** — explicit about their failure modes, explicit about their consistency model, and explicit about what it costs to achieve resilience across service boundaries.