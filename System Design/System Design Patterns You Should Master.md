## _A deep-dive into the five patterns that separate senior engineers from everyone else._

I remember the first time someone asked me to design a system that could handle millions of users. I knew the individual concepts — databases, APIs, caching — but had no idea how they fit together into something real. These five patterns are what I wish I had understood back then. Not as interview prep, but as actual mental models for making engineering decisions. This is my attempt to explain them the way I would have wanted them explained to me. — it’s because understanding them on paper is very different from understanding **when to use them, why they exist, and what problems they actually solve.**

This blog covers five patterns that form the backbone of modern distributed systems:

1. Microservices vs Monolith
2. Database Per Service Architecture
3. Circuit Breaker
4. Event Sourcing
5. CQRS (Command Query Responsibility Segregation)

Let’s go deep on each one.

## Pattern 1: Microservices vs Monolith

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*i4YXK9xuHlMn-yk4sLxdBw.png)

## What is a Monolith?

## What is a Monolith?

A monolith is a single deployable unit where all your business logic — authentication, orders, payments, notifications — lives in one codebase and gets deployed together as one application. Every team pushes to the same repository. Every release ships the whole thing.

Companies like Netflix, Uber, and Amazon all started this way. And there’s nothing wrong with it — for a while.

**The real-world analogy:** A monolith is like a food court inside one massive mall. Every restaurant is under the same roof, shares the same air conditioning, and if the mall closes, everyone’s out of business. Efficient when you’re small. A nightmare when you try to expand.

## Why teams start with monoliths

When you’re a startup with 5 engineers trying to ship fast:

- One codebase means no distributed system complexity
- Local development is simple — `npm start` and you're running everything
- Deployments are straightforward
- Debugging is easy because everything is in one process
- You can move incredibly fast

**The trap:** As your team grows from 5 to 50 engineers, the monolith becomes a bottleneck. Every deploy requires testing the entire system. One bug in the payments module can bring down authentication. Scaling becomes all-or-nothing — you can’t just add capacity to the orders service, you have to clone the whole application.

The monolith’s death spiral looks like this: deployments become scary → teams add more tests → test suites take 2 hours → nobody deploys frequently → bugs pile up → production is always broken → engineers are miserable.

## What are Microservices?

In a microservices architecture, each business domain becomes its own independently deployable service with its own codebase, its own database, and its own deployment pipeline. The User service, Orders service, Payments service, and Notifications service are completely separate applications.

They communicate with each other via APIs (synchronous) or events (asynchronous).

**The real-world analogy:** Microservices are like independent food stalls in a street market. Each stall has its own kitchen, its own staff, its own inventory. If the ramen stall has a fire, the sushi stall keeps serving. Each stall can expand their kitchen independently without touching anyone else.

## The microservices trade-offs

**What you gain:**

- Independent deployments — the Payments team can deploy 20 times a day without coordinating with the Orders team
- Independent scaling — if your Recommendations service needs 10x the compute, scale only that
- Fault isolation — a bug in Notifications doesn’t crash your checkout flow
- Technology freedom — use Postgres for Users, MongoDB for Products, Redis for Sessions
- Organizational alignment — each team owns a service end-to-end

**What you lose:**

- Simplicity — distributed systems are fundamentally harder to debug
- Consistency — maintaining data consistency across services requires patterns like Sagas
- Operational overhead — you now manage N services, N databases, service discovery, distributed tracing
- Network latency — every service call now crosses a network boundary

The joke goes: _“Microservices let you move fast… until you have to debug a request that touched 12 services.”_

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*ZFlzRu9YGdtEEH_BjdqNKQ.png)

## The decision framework

Factor Choose Monolith Choose Microservices Team size Under 15 engineers 15+ with clear domain ownership Scaling needs Uniform across all features Different features scale differently Deploy frequency Weekly or monthly Multiple times a day per team Fault isolation needs Low High Operational maturity Low/medium High (you need DevOps, observability) Development stage Early product/MVP Established product with known domains

**The pragmatic take:** Start with a monolith. Extract microservices when you have a specific, painful reason to. “Microservices are best practice” is not a reason. “Our checkout team can’t deploy without breaking the auth team’s work and we’ve been at this for six months” is a reason.

## Pattern 2: Database Per Service Architecture

## The core rule

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*yKnTGpYYqkkqksQxhqd4gg.png)

In microservices, each service must own its data exclusively. No sharing databases. No cross-service joins. This is non-negotiable if you want the independence that microservices promise.

**The real-world analogy:** Three restaurants in the same building sharing one kitchen. If the kitchen has a health inspection failure, all three restaurants close. If one restaurant needs to restructure their kitchen to add a new menu, they have to negotiate with the other two. Database per service means each restaurant has its own kitchen — isolated, independently manageable, and free to optimize however they need.

## Why shared databases are poison

**Schema coupling:** If the Orders service needs to add a column to the users table, they have to coordinate with the User team, get approval, test the migration, and deploy it together. What started as “independent services” are permanently entangled at the database level.

**Performance coupling:** One service running a long `SELECT * FROM orders JOIN users JOIN products WHERE...` query starts consuming connection pool resources, and suddenly every other service is waiting for database connections.

**Deployment coupling:** You can’t change the User service’s database schema without potentially breaking the Orders service, which also reads from that schema. Independent deployments become impossible.

**Technology lock-in:** Maybe your Orders service would benefit enormously from MongoDB’s document model because orders are naturally hierarchical. Maybe your Notifications service just needs Redis. With a shared relational database, you’re stuck with whatever everyone agreed on at the beginning.

## The hidden superpower: Polyglot Persistence

When each service owns its database, each service can pick the right technology for its specific needs:

- **User service** → PostgreSQL (ACID guarantees for sensitive user data)
- **Product catalog** → Elasticsearch (full-text search, faceted filtering)
- **Shopping cart** → Redis (blazing fast, TTL-based session data)
- **Order history** → MongoDB (flexible document model for varied order structures)
- **Analytics** → Redshift or BigQuery (columnar storage for aggregations)

This isn’t just flexibility — it’s using the right tool for the job instead of forcing everything into one system that’s mediocre at everything.

## Solving the cross-service data problem

The trade-off you must handle: joining data across services is no longer a simple SQL join.

**API Composition:** The Orders service calls the User service’s API to fetch user names, then merges results in memory before returning to the client. Works for simple cases, but adds latency and couples service availability.

**Read Models / Projections:** Maintain a denormalized read-optimized view that spans multiple service domains, updated asynchronously via events. This is the CQRS pattern covered later.

**Event-driven synchronization:** The User service publishes a `UserNameUpdated` event. The Orders service subscribes and updates its local copy of the user's name. Both services have their own data, it's just kept in sync via events.

**The Saga pattern:** For multi-step transactions across services (like “charge payment, reduce inventory, create order” — where all three must succeed or all must roll back), use Sagas with compensating transactions rather than distributed two-phase commit.

## What about transactions?

Single-database transactions are simple: `BEGIN, do three things, COMMIT`. Cross-service transactions are hard. This is the biggest criticism of database-per-service architecture, and it's a valid one.

The answer is to design your services so that each individual operation is atomic within one service, and use eventual consistency between services. This requires rethinking some business processes, but it’s the correct trade-off for independently scalable systems.

## Pattern 3: Circuit Breaker

## The problem: cascade failures

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*lTfNkzkaCt3caCZvMJ232Q.png)

In a distributed system, services call other services. When one service starts failing or responding slowly, something terrible can happen: cascade failure.

Here’s the sequence of doom, without a circuit breaker:

1. Payment service starts timing out (maybe a database issue)
2. Orders service calls Payment service — the call hangs for 30 seconds waiting for a timeout
3. Meanwhile, more requests hit Orders service. All of them are also hanging, waiting for Payment
4. Orders service’s thread pool is now completely exhausted with hanging requests
5. API Gateway calls Orders service — no threads available, so it hangs too
6. Gateway’s thread pool exhausts
7. Your entire system is down because of one slow database query in Payments

The core issue: **the failure of one service consumes resources in the calling service, which consumes resources in its callers, propagating until the entire system collapses.**

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*LzyGg95YGrbsGMqtkM5eDA.png)

**The real-world analogy:** The circuit breaker in your home’s electrical panel. When there’s a short circuit, the breaker trips and cuts power to that circuit — instead of letting the entire house catch fire. You lose power to one room, not everything.

## The three states of a Circuit Breaker

**CLOSED (normal operation)**

The circuit breaker is in the happy path. All requests flow through to the downstream service. The breaker is monitoring failure rates in the background — tracking how many requests fail, how many time out, what the error rate is over a rolling time window.

**OPEN (circuit tripped)**

The failure threshold was exceeded. Maybe you configured it as “5 failures in any 10-second window” or “error rate above 50% in the last 60 seconds.” The breaker trips.

Now here’s the key behavior: the breaker stops forwarding requests to the downstream service entirely. Instead, it immediately returns a predefined response — either an error, a cached previous response, or a fallback value — without ever touching the downstream service. No timeouts. No waiting. Fail fast.

This prevents the cascade. Your thread pool stays healthy. Other services stay up.

**HALF-OPEN (testing recovery)**

After a configured timeout period (say, 30 seconds), the breaker moves to Half-Open state and allows exactly one probe request through to the real service.

If the probe succeeds → the service has recovered → circuit resets to CLOSED. If the probe fails → service is still down → circuit goes back to OPEN for another timeout period.

## Graceful degradation: the Netflix approach

Netflix built the Hystrix library specifically to implement this pattern across their microservices. Every service-to-service call was wrapped in a Hystrix command with a circuit breaker and a fallback.

When the Recommendations service degraded? Instead of the homepage failing, it showed a static “Popular Movies” list. When the Reviews service was down? The movie detail page simply hid the reviews section. When Ratings were unavailable? Show the movie without a rating.

**Partial functionality is almost always better than a total outage.** Circuit breakers are what make graceful degradation possible.

## Configuring your thresholds

Getting the thresholds right requires understanding your traffic patterns:

- **Too sensitive:** The breaker trips on normal traffic spikes, causing self-inflicted outages
- **Too lenient:** The breaker doesn’t trip fast enough and cascade failures still happen

Common starting points:

- Error rate threshold: 50% failure rate in a 10-second rolling window
- Minimum request volume: at least 20 requests in the window (to avoid tripping on 1/2 failures)
- Open duration: 5–30 seconds before attempting Half-Open
- Half-Open probe count: 1–5 requests before deciding to reset

Modern implementations include **Resilience4j** (Java), **Polly** (.NET), **go-breaker** (Go), and **pybreaker** (Python). If you’re on Kubernetes, service meshes like Istio provide circuit breaking at the infrastructure level.

## Pattern 4: Event Sourcing

## The traditional approach and its problem

In traditional CRUD systems, you store the current state of entities. A user has a balance of $70. An order is in “Shipped” status. A product has 45 units of inventory.

When something changes, you overwrite: `UPDATE accounts SET balance = 70 WHERE id = 1`.

The previous balance of $150 is gone. The $80 withdrawal happened? Gone. The $50 deposit? Gone. You have the current state and no history.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*ABvkEvE_gmtM4EQHSaSw4A.png)

For many applications, this is fine. But when you need to answer “what happened and why?” — for auditing, debugging, compliance, or business intelligence — you’re in trouble.

## What Event Sourcing is

Instead of storing the current state, you store the sequence of events that led to that state. The current state is derived by replaying the events.

For a bank account:

Event 1: AccountOpened    { initial_balance: $100, timestamp: 09:00 }  
Event 2: MoneyDeposited   { amount: $50, timestamp: 10:15 }  
Event 3: MoneyWithdrawn   { amount: $80, timestamp: 11:30 }

Current balance = $100 + $50 — $80 = $70

The event log is **append-only and immutable**. You never delete or modify events. You only ever add new events.

**The real-world analogy:** Your bank account statement. The bank doesn’t just store your current balance — they store every transaction ever made. Your balance is derived from that transaction history. Git is also event sourcing — every commit is an event, your working directory is the current state derived from replaying all commits.

## The four superpowers of Event Sourcing

**1. Time travel (temporal queries)**

Want to know the exact state of your system at 2:47am last Tuesday? Replay all events up to that timestamp. This is extraordinarily valuable for debugging production incidents.

_“Why did the customer’s order end up in a broken state?”_ — Replay the events around that order. See exactly what happened and in what sequence.

**2. Free audit logs**

Compliance teams pay serious money for audit trail features. With event sourcing, the audit log IS your database. Every change is recorded automatically with the actor, timestamp, and the before/after state. GDPR, SOC2, HIPAA compliance becomes dramatically simpler.

**3. Multiple projections from the same events**

The same stream of `OrderPlaced`, `OrderShipped`, `OrderReturned` events can power:

- A customer-facing “Your order history” page
- A business “Daily revenue by region” dashboard
- A finance “Monthly refund rate” report
- A warehouse “Items shipped today” view

Each is a different _projection_ of the same underlying event stream, optimized for different query patterns. Add a new business requirement? Build a new projection without touching the event log.

**4. Debugging and testing become much easier**

Found a bug that caused incorrect behavior? Take the production events that triggered it and replay them in your local development environment. You have an exact reproduction of the production scenario. Fix the bug, rebuild the projection, verify it’s correct.

## The challenges

**Eventual consistency:** The current state view (projection) is updated asynchronously. There may be a brief window where a read returns stale data after a write.

**Schema evolution:** Events are immutable, but your understanding of them evolves. What happens when `MoneyDeposited` needs to add a `currency` field? You need strategies for upcasting old events to new schemas.

**Replay performance:** If your event store has 10 million events and you need the current state, replaying all of them is slow. The solution is **snapshots** — periodically snapshot the current state so you only replay from the last snapshot forward.

**Querying is harder:** You can’t just `SELECT * FROM orders WHERE status = 'shipped'` — there's no status column, only events. This is where projections come in, and why Event Sourcing pairs naturally with CQRS.

**Tooling:** EventStoreDB, Axon Framework (Java), Marten (C# on Postgres), or homegrown solutions. The ecosystem is maturing but smaller than traditional ORMs.

## When to use Event Sourcing

Use it when you have strong requirements for: audit trails, temporal queries, complex business domains with intricate state machines, or when you need multiple different read models from the same data. Don’t use it as a default — the complexity cost is real.

## Pattern 5: CQRS — Command Query Responsibility Segregation

## The core observation

In almost every system, **reads vastly outnumber writes**. Twitter gets hundreds of millions of timeline reads per second, but far fewer new tweets. Your e-commerce store has thousands of product page views for every purchase. A social media feed is read 100 times for every 1 new post.

If you use the same data model for reading and writing, you’re optimizing for neither. Writes need normalization, consistency, and business rule enforcement. Reads need denormalization, speed, and simplicity.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*cg0W-39TkaEpA68c1PnTxA.png)

**CQRS splits them entirely.**

## The two sides

**The Command Side (Write)**

A “command” is an intent to change state: `PlaceOrder`, `UpdateShippingAddress`, `CancelSubscription`.

Commands go through:

1. **Command handler** — validates the command, checks authorization, enforces business rules
2. **Domain model** — applies business logic, enforces invariants
3. **Write store** — a normalized, ACID-compliant database optimized for transactional integrity (typically Postgres)
4. **Event emission** — publishes domain events to an event bus for the query side to consume

**The Query Side (Read)**

A “query” is a request for data: `GetOrderHistory`, `GetProductRecommendations`, `GetDashboardMetrics`.

Queries go through:

1. **Query handler** — receives the query, fetches from the read store
2. **Read store** — a denormalized, pre-computed store optimized for the specific query shape (Redis, Elasticsearch, DynamoDB, MongoDB)
3. **Returns instantly** — no joins, no business logic, just fetch and return

The read store is kept up to date by listening to events from the write side.

## A concrete e-commerce example

**Write side — PlaceOrder command:**

PlaceOrder {  
  userId: "user_123",  
  items: [{ productId: "prod_456", quantity: 2 }],  
  shippingAddress: "123 Main St"  
}

The command handler validates inventory, applies coupons, charges the payment, and writes to a normalized Postgres schema across `orders`, `order_items`, and `payments` tables. It then publishes an `OrderPlaced` event.

**Read side — customer order history:**

An event handler listens to `OrderPlaced`, `OrderShipped`, `OrderDelivered` events and maintains a denormalized MongoDB document per customer:

{  
  "customerId": "user_123",  
  "orders": [  
    {  
      "orderId": "ord_789",  
      "status": "Delivered",  
      "items": [  
        { "name": "Wireless Headphones", "image": "https://...", "price": "$99" }  
      ],  
      "total": "$198",  
      "placedAt": "2024-01-15",  
      "deliveredAt": "2024-01-18"  
    }  
  ]  
}

When you load the “My Orders” page, it’s a single document read — no joins, no complex SQL, no waiting. It’s pre-computed and ready.

## The analogy that makes it click

**The real-world analogy:** Think of a restaurant. The _kitchen system_ (command side) handles all the complexity of cooking — inventory, recipes, timing, allergen checks. The _menu board_ (query side) is a simple, optimized display of what’s available and what it costs. Nobody asks the kitchen database to generate a beautifully formatted menu. They have a completely separate system for that, updated whenever the kitchen system changes.

## Independent scaling

With CQRS, your read infrastructure and write infrastructure can scale completely independently:

- Read traffic spiking due to a marketing campaign? Scale the read store horizontally. Your write store is unaffected.
- Writes need more transactional throughput? Add write replicas. Your read models are unaffected.
- Read queries are slow and complex? Rebuild the read model entirely with a different technology without touching the write side.

## The trade-off: eventual consistency

The read side is updated asynchronously via events. There’s a window — typically milliseconds to seconds — where the read store is behind the write store. After a customer places an order, there might be a brief moment before their “My Orders” page shows the new order.

For most features, this is completely acceptable. For cases where you need immediate read-your-own-write consistency, you can either read directly from the write store for that specific query, or use optimistic UI techniques to show the user their change immediately while the event propagates.

## CQRS + Event Sourcing: the power combo

These two patterns are designed to work together. Event Sourcing gives you an immutable, append-only event log as your source of truth. CQRS uses those events to build multiple optimized read models (projections) tailored to specific query needs.

Want a “Revenue by product category, last 30 days” dashboard? Build a projection that aggregates `OrderPlaced` events. Want "Customer lifetime value"? Build another projection from the same events. Want "Inventory levels"? Another projection. The same events, infinitely many possible views.

This combination is at the heart of architectures like Domain-Driven Design (DDD) and is used extensively in financial systems, healthcare, and any domain where audit trails and complex business rules matter.

## How These Five Patterns Connect

These aren’t five independent choices — they form a coherent architecture stack:

1. **Microservices** breaks your system into independently deployable domains
2. **Database Per Service** ensures those domains are truly independent at the data layer, with freedom to choose the right storage technology
3. **Circuit Breakers** wrap every service-to-service call so one degraded service can’t cascade into a total outage
4. **Event Sourcing** stores state as an immutable sequence of events, giving you audit trails, time travel, and the source of truth for projections
5. **CQRS** uses those events to build optimized read models, solving the cross-service query problem and enabling independent read/write scaling

Together they produce a system that is: independently scalable, fault-tolerant, auditable, and optimized for both read and write patterns.

## Quick Reference: When to Reach for Each Pattern

Pattern Use when Avoid when **Microservices** Large teams, independent scaling needs, clear domain boundaries Small team, early product, no operational maturity **DB per service** You’re already doing microservices You’re in a monolith (shared DB is fine there) **Circuit breaker** Any service-to-service synchronous call Internal in-process calls **Event sourcing** Audit requirements, temporal queries, complex state machines Simple CRUD apps, no audit/replay needs **CQRS** Read/write ratio heavily skewed, different scaling needs, complex queries Simple apps where one model works fine

## Final Thoughts

The engineers who master these patterns aren’t just memorizing them for interviews. They understand the _problem each pattern solves_, the _trade-offs it introduces_, and the _conditions under which each trade-off is worth making_.

A microservices architecture with circuit breakers, database-per-service, event sourcing, and CQRS is a powerful combination — but it’s also enormously complex. Netflix, Amazon, and Uber can justify that complexity because they have massive scale, large engineering organizations, and real problems that require these solutions.

Your startup with 8 engineers shipping an MVP does not. Start simple. Add complexity when you have the specific pain that a pattern solves. That judgment — knowing _when_ to apply a pattern, not just _how_ — is what separates senior engineers from everyone else.

_If even one of these patterns made something click that was previously fuzzy — that’s the goal. These aren’t concepts to memorize. They’re tools. And knowing when NOT to use a tool is just as important as knowing how it works._

_Note: Research and structure for this article was AI-assisted. All explanations, analogies, and opinions are my own._