
System design is often taught as a catalogue of components: load balancers, caches, message queues. Memorizing the catalogue, is not the same as understanding it. The deeper question is always _what breaks when a system grows_, and how each concept answers a specific failure that appears at scale.

This article surveys **_28 foundational concepts_**, framing each around the problem it exists to solve, the mechanism by which it solves it, and the trade-off it introduces in return. Nothing in distributed systems is free; every technique that buys performance, availability, or scale charges for it somewhere else.

The progression: it follows a single request from the moment it leaves a client, through the layers that route and serve it, down to the storage that persists it and the mechanisms that keep the system consistent under load. The central thesis is that most outages are caused not by missing a clever technique but by skipping a basic one. Understanding **_when_** a concept applies matters more than knowing **_that_** it exists.

## Part I — Sending the Request

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*81vpN01Ursnzk5IJ)

## 1. Client-Server Architecture

A **client** is whatever issues a request — a browser, a mobile application, or another service. A **server** is the always-on machine that answers it. The client asks; the server performs the work and responds. This request-response cycle is the basic concept from which almost every networked system is built.

Its defining characteristic is **asymmetry of responsibility**: the client initiates and waits, while the server must be continuously available, handle many clients at once, and protect shared resources from their conflicting demands. Most performance and reliability problems live in this asymmetry, as the server struggles to stay responsive while the number of clients, the size of the data, and the complexity of the work all grow independently.

> The first refinement it forces: **how does a client locate a server at all?**

## 2. IP Addresses

Every device reachable on a network has an **IP address**, a numerical identifier that functions much like a postal address. A client requires the server’s address to send anything to it. There are two coexisting schemes: **IPv4**, with its familiar dotted-quad form such as `93.184.216.34`, offering roughly 4.3 billion addresses; and **IPv6**, introduced precisely because the IPv4 space has been exhausted, offering an effectively unlimited supply.

Raw addresses are impractical as a foundation for human-facing systems: people cannot memorize them, relocating a service changes its address and breaks any client that memorized the old one, and a service is rarely a single machine but a fleet behind a load balancer whose advertised address is no one server’s address at all. Applications must therefore never couple directly to IP addresses. An indirection layer is required — a stable, human-friendly name that can be repointed as infrastructure changes underneath it. That layer is DNS.

## 3. DNS

The **Domain Name System (DNS)** maps human-readable names such as `example.com` to IP addresses. It is, in effect, the distributed directory service of the internet — and critically, it is _distributed_ and _hierarchical_, not a single lookup table. Resolution proceeds through a chain of authorities, each responsible for a portion of the namespace.

The sequence below shows what actually happens when a name is resolved for the first time:

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/0*j32xsfUvQtLA7f3Q)

A **recursive resolver** (usually run by an ISP or public provider) does the legwork on the client’s behalf: it asks a **root server** where the `.com` zone lives, asks the resulting **TLD server** where `example.com` lives, and finally asks the domain's **authoritative server** for the address. The answer returns with a **time-to-live (TTL)**, and every resolver along the path caches it until that TTL expires — which is why the second lookup of the same name is near-instant.

This caching is also DNS’s most common operational surprise. When a record changes, resolvers worldwide keep serving the old answer until their cached TTLs lapse. The result is **propagation delay**: a service works for some users and fails for others because they are talking to resolvers holding different generations of the record. The practical advice is to lower a record’s TTL _before_ a planned change.

## 4. Reverse Proxy

A **reverse proxy** sits in front of one or more servers and intercepts incoming requests before they reach the application. It accepts the connection on the servers’ behalf, then forwards each request to an appropriate backend according to its configuration.

Exposing application servers directly to the public internet enlarges the attack surface, advertises their real addresses, and scatters cross-cutting responsibilities across every server. A reverse proxy consolidates those responsibilities into a single, hardened entry point, typically handling:

- **TLS termination** — decrypting HTTPS once at the edge so backends can speak plain HTTP internally, centralizing certificate management.
- **Request routing** — directing `/api` to one service and `/static` to another based on path, host, or header.
- **Caching** — serving repeated requests for the same content without troubling the backend at all.
- **Security filtering** — acting as a web application firewall and absorbing a degree of malicious traffic before it reaches the application.
- **Load balancing** — distributing requests across backends, the subject of a later section.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*OPGlDPgiC_eBwoFU)

It is worth distinguishing this from a **forward proxy**, which sits in front of _clients_ and represents them outward (as a corporate egress proxy does). A reverse proxy represents the _servers_ — the direction it faces is what “reverse” denotes. NGINX, HAProxy, and Envoy are widely deployed examples.

## 5. Latency

**Latency** is the time elapsed between issuing a request and receiving the response. It is distinct from **throughput**, which measures how much work a system completes per unit time; a system can have high throughput and high latency simultaneously, like a freight train that carries enormous cargo but takes a long while to arrive.

A substantial and frequently underestimated component of latency is physical distance. Signals in fibre travel at roughly two-thirds the speed of light, imposing a floor of several milliseconds per thousand kilometres — before any processing, queuing, or congestion. A request that crosses an ocean and back pays this tax on every round trip, and protocols requiring multiple round trips (a TLS handshake) multiply it. Crucially, this cannot be reduced by writing faster code, because it is bounded by physics rather than computation. The only remedies move the work closer to the user:

- **Geographic distribution** — deploying servers in multiple regions so users connect to a nearby one.
- **Edge caching and CDNs** — serving content from points of presence near the user, covered in a later section.
- **Reducing round trips** — batching requests, reusing connections, and minimizing chatty protocols.

When users far from a data center report sluggishness, the cause is frequently distance rather than inefficient queries — something query tuning will never fix.

## 6. HTTP and HTTPS

**HTTP (HyperText Transfer Protocol)** is the application-layer protocol governing client-server communication on the web. It is a stateless request-response protocol: a request carries a **method** (such as `GET` or `POST`), a path, a set of **headers**, and an optional **body**; the response carries a **status code**, headers, and content. Statelessness — the property that the server retains no memory of prior requests — is what allows requests to be freely distributed across a fleet of interchangeable servers, and it is foundational to horizontal scaling.

The protocol has changed over time to reduce latency: **HTTP/1.1** is largely sequential per connection; **HTTP/2** multiplexes many concurrent requests over one connection; **HTTP/3** moves transport from TCP to QUIC to cut connection-setup time further.

Plain HTTP sends all data as readable text, which is fine for public information but unsafe for anything sensitive, because anyone in the middle can see or modify it. **HTTPS** wraps the exchange in **TLS (Transport Layer Security)**, providing encryption, integrity (no silent tampering), and authentication (the client can verify it is talking to the genuine server). For any service handling credentials or personal data, encryption is a default requirement.

## 7. APIs

An **Application Programming Interface (API)** is the contract that allows one piece of software to use another without knowing its internals. In a networked context, it defines how a client may request work from a server: the available operations, the shape of their inputs, and the shape of their outputs. The client submits a structured request; the server’s API processes it — potentially consulting databases or other services — and returns a structured response, commonly in **JSON**.

The central value of an API is **abstraction**, best understood as a _promise_: a given input shape produces a defined output shape, irrespective of how the work is performed behind the contract. This decoupling lets the two sides exist independently — a server can rewrite its implementation or change its database, and as long as the contract holds, no client need change. Most integration pain arises when that promise is broken: undocumented behaviours, fields that change meaning, inconsistent errors.

The two dominant web styles are REST and GraphQL.

## 8. REST

**REST (Representational State Transfer)** is the most widely adopted API style. It is an architectural approach rather than a strict standard, organized around a few principles:

- it is **resource-oriented**, modelling the domain as addressable nouns (`/orders`, `/users/42`);
- it is **stateless**, requiring each request to carry everything needed to process it;
- and it maps operations onto the standard HTTP verbs.

GET    /orders/42     # read order 42  
POST   /orders        # create a new order  
PATCH  /orders/42     # partially update order 42  
DELETE /orders/42     # delete order 42

This convention is **uniform** (a developer can largely guess how a new REST API behaves), **cacheable** (safe `GET` requests can be cached at multiple layers), and composes naturally with the HTTP ecosystem of status codes, headers, proxies, and caches.

[

## Choosing the better status code for your API

### The status code is the first thing a machine reads in your response, and it is the part it trusts the most.

medium.com



](https://medium.com/@akovtun/choosing-the-better-status-code-for-your-api-f7811c12b271?source=post_page-----35af0377520f---------------------------------------)

REST’s principal weakness is one of _granularity_. Because each endpoint returns a fixed representation, clients frequently receive more than they need (**over-fetching**) or must call several endpoints to assemble one view (**under-fetching**). Rendering a single screen might require fetching a user, then their profile, then their recent orders — three round trips, each carrying fields the screen discards. This friction motivated the next concept.

## 9. GraphQL

**GraphQL** is a query language for APIs that inverts control over response shape: rather than the server dictating fixed representations, the client specifies exactly which fields it requires, and the server returns precisely that — no more, no less — typically through a single endpoint.

query {  
  user(id: 42) {  
    name  
    orders(last: 3) { total }   # exactly the fields the screen needs  
  }  
}

The over-fetching and under-fetching of REST largely disappear: the three round trips of the previous section collapse into one request returning one tailored payload. GraphQL also exposes a strongly typed **schema**, which enables powerful tooling and self-documentation.

These gains are not free. **Caching becomes harder**, because REST’s per-URL caching does not apply when every query is potentially unique, pushing caching into the application layer. **Server complexity rises**, since resolving arbitrary queries efficiently — without reintroducing the N+1 problem described later — requires batching and data-loader patterns. And **cost control is harder**, because a client can request a deeply nested, expensive query, so servers must impose depth limits and cost analysis. GraphQL is most justified when clients are diverse — multiple frontends, third-party consumers, fast-moving mobile apps. When clients are uniform and stable, REST’s simplicity usually wins. The governing principle is fitness for purpose, not novelty.

## Part II — Storing the Data

## 10. Databases

A **database** stores, retrieves, and protects data while guaranteeing properties an application could not easily provide for itself: durability (data survives crashes), consistency (data obeys its rules), concurrency control (many clients read and write without corrupting one another’s work), and efficient querying over large volumes.

It is also the component most resistant to later change: a stateless service can be rewritten in an afternoon because it holds nothing, but a database _is_ the accumulated state of the business, and migrating it under live traffic means moving the ground while standing on it. This is why database choices deserve more deliberation than almost any other early decision — beginning with the data model itself.

## 11. SQL vs NoSQL

**SQL** databases (PostgreSQL, MySQL) store data in tables with a strict, predefined **schema** and relate those tables through keys. Their defining guarantee is the set of **ACID** properties:

- **Atomicity** — a transaction either completes entirely or has no effect at all; there is no partial state.
- **Consistency** — every transaction moves the database from one valid state to another, never violating its declared rules.
- **Isolation** — concurrent transactions do not observe one another’s intermediate, uncommitted state.
- **Durability** — once a transaction is committed, it survives crashes and power loss.

These guarantees make relational databases the natural choice wherever correctness and relationships are paramount — financial ledgers, inventory, anything where a lost or duplicated record is a serious failure.

**NoSQL** is a general name for databases that drop some relational rules to become more scalable, flexible, or optimized for specific access patterns:

- **Key-value stores** (Redis, DynamoDB) — a simple dictionary, extremely fast for direct lookups.
- **Document stores** (MongoDB) — schema-flexible JSON-like documents, well suited to data that varies in shape.
- **Wide-column stores** (Cassandra) — optimized for very high write throughput across a cluster.
- **Graph databases** (Neo4j) — first-class relationships, ideal for social graphs and recommendation traversal.

A common starting point is a relational database, because most data is naturally relational and takes advantage of joins, constraints, and transactions that many NoSQL systems give up. NoSQL makes sense when there is a clear, proven need, such as very high write rates, highly variable document structures, or graph queries that would be prohibitively expensive as repeated SQL joins. In practice, teams often use both: a relational database for core transactional records, plus a key-value store for caching or for a denormalized read model. The decision is not about loyalty to a camp; it is about choosing the data store that matches your access patterns.

## Part III — Scaling the System

As load grows, a single server eventually becomes insufficient. There are only two fundamental directions in which to grow, and the remainder of this part concerns the machinery that the second direction makes necessary.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/0*7iVXsvIkvD8PEr93)

## 12. Vertical Scaling

**Vertical scaling** (scaling _up_) means increasing the capacity of an existing machine — more CPU cores, more memory, faster storage.

Its great virtue is simplicity. The application need not change; the architecture is undisturbed; there is no new coordination to reason about. For many systems, scaling up is the correct first response and buys substantial runway at minimal engineering cost.

Its limitations are equally clear. There is a **hardware ceiling** beyond which no larger single machine exists. Cost scales **non-linearly** — top-end hardware commands a steep premium per unit of capacity. And, most importantly, a single machine remains a **single point of failure**: however powerful, when it fails the entire system fails with it. These limits eventually force the second direction.

## 13. Horizontal Scaling

**Horizontal scaling** (scaling _out_) means adding more machines and distributing the load across them. In principle it removes the ceiling entirely — capacity grows by adding commodity nodes — and it improves availability, since the failure of one node need not take down the system.

The benefits come bundled with a fundamental increase in complexity, and recognizing this matters more than the definition itself. The moment there is more than one server, a cluster of new problems appears at once: requests must be _directed_ to a server (load balancing); servers must not rely on local memory for anything that must outlive a single request (state must be externalized); and any data shared across them must be kept coherent (replication, and the consistency trade-offs of the CAP theorem). The stateless design encouraged by HTTP is what makes horizontal scaling tractable: if any server can handle any request, the system can grow and shrink freely. The next several sections are the toolkit that horizontal scaling demands.

## 14. Load Balancers

A **load balancer** sits between clients and a fleet of servers, distributing incoming requests across them and routing traffic away from any server that has become unhealthy. It is the component that answers the question horizontal scaling raised: _which server handles this request?_

Its first job is distribution, governed by an algorithm:

- **Round Robin** — assign requests in rotation. Simple and fair, but blind to how much work each request represents.
- **Least Connections** — send each new request to the server with the fewest active connections. More responsive under uneven load.
- **IP Hashing** — hash the client’s address to choose a server, so a given client consistently lands on the same one. This provides **session affinity** (or “stickiness”).

Its second, equally important job is **health checking**. The balancer continuously checks each backend and withholds traffic from any that fails, which is what allows a single server to crash without users noticing. This is the mechanism that turns horizontal scaling’s _potential_ for availability into actual availability.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/0*PI7MxkTTkyAIJsKS)

**Session affinity** requires a caution. If application servers keep session state in local process memory and rely on stickiness to route a user back to “their” server, then any event that breaks the mapping — a deploy, a scale-down, a server failure — routes users to servers that do not recognize them, logging them out or losing their progress. The robust remedy is to _externalize_ session state into a shared store rather than depend on routing to save it. Stickiness should be an optimization, never a correctness requirement.

## 15. Database Indexing

An **index** is an auxiliary data structure that lets a database locate rows matching a condition without examining every row. It is like using a book’s index to find a topic instead of reading the whole book.

Most indexes are **B-tree** structures, which keep data sorted and balanced so that a lookup, insertion, or deletion touches only a logarithmic number of nodes.

The difference is categorical, not incremental: an unindexed query must perform a **full table scan**, examining every row in time proportional to the table’s size; the same query against an indexed column descends the tree directly to the matching rows. On a large table this is the difference between seconds and milliseconds.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*LusSm4O1MLjA1xOU)

Indexes are not free, and the cost is the reason one does not simply index everything:

- **Writes slow down.** Every `INSERT`, `UPDATE`, and `DELETE` must also update each affected index, so write-heavy tables pay a tax for every index they carry.
- **Storage grows.** Each index is an additional structure persisted on disk.

The discipline is to index the columns actually used to filter and join — primary keys, foreign keys, and frequent `WHERE` clauses — and no more.

A foreign key left unindexed is a classic mistake: it performs acceptably on small data and slows down as the table grows. Before assuming application code is the bottleneck, inspect the query plan with a tool such as `EXPLAIN ANALYZE`, which reveals whether the database is scanning or seeking.

## 16. The N+1 Query Problem

The **N+1 query problem** is the single most common performance defect in data-driven applications, and it hides well. It appears when code fetches a collection with one query and then, while iterating, issues an additional query per element — turning what should be a constant number of queries into one proportional to the size of the collection.

# N+1: one query for the orders, then one more per order to load its user  
orders = Order.all  
orders.each { |o| puts o.user.name }   # 1 + N queries  
  
# Resolved: eager-load the association up front in a single additional query  
orders = Order.includes(:user)  
orders.each { |o| puts o.user.name }   # 2 queries total, regardless of N

The treachery is that the defect is nearly invisible during development. Against a handful of records the extra queries are imperceptible; against production volumes the same code produces hundreds of queries and a page that loaded in milliseconds takes seconds.

The fix — **eager loading** the associations a code path will need — is simple once the problem is _seen_, which is the difficulty. This is why detection tools exist and why query-count assertions in tests are a worthwhile guardrail. It is the good illustration of the article’s thesis: _a boring oversight rather than a missing innovation._

## 17. Caching

**Caching** stores the results of expensive operations in fast storage so repeated requests can be served without redoing the work.

It is based on two observed facts: requests are not evenly spread out (a small part of the data receives most of the traffic), and reading from memory is much faster than reading from disk or calculating the result again.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/0*EnzRdGpol0EFlVdO)

The most common strategy is the **cache-aside** pattern, in which the application mediates between cache and database:

def fetch_user(id)  
  cached = cache.get("user:#{id}")  
  return JSON.parse(cached) if cached             # cache hit — fast path  
  user = User.find(id)                            # cache miss — consult the source  
  cache.set("user:#{id}", user.to_json, ex: 300)  # populate with a 5-minute TTL  
  user  
end

A **time-to-live (TTL)** bounds how long an entry may live before it is refetched from the source of truth (usually implemented using Redis and Memcached).

Caching creates a basic trade-off: every cached value is a second copy, while the original source of truth is stored somewhere else. The hard part is keeping both copies in sync, which is why **_cache invalidation_** is known as one of the most difficult problems in computing.

If you cache aggressively and update the cache later, users may see stale data. But if you cache too little, you lose much of the performance benefit.

Another common problem is the **_thundering herd_**: when a popular cache entry expires, many requests can miss at the same time and hit the database all at once. This can be reduced with techniques like different TTL values and request coalescing.

Use caching and expiration as thoughtful design choices, not as automatic defaults.

## 18. Replication

**Replication** maintains multiple copies of a database across separate servers. The most common arrangement is **primary-replica** (also called leader-follower): a single primary accepts all writes, and one or more read replicas receive a continuous stream of those changes and serve read queries.

This buys two distinct benefits worth separating. The first is **read scalability**: because most workloads read more than they write, spreading reads across replicas relieves the primary and multiplies read capacity.

The second is **availability**: if the primary fails, a replica can be promoted in its place, so the loss of one machine need not be the loss of the database.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*4xhL16tC4nCLBVlt)

The defining trade-off is **replication lag**. Because changes propagate asynchronously, a replica may trail the primary by milliseconds or, under stress, seconds.

This produces a counterintuitive bug: a user writes a value, an immediately following read hits a lagging replica, and the user is told their own change did not happen.

The standard fix is **read-your-writes** routing — sending reads that must reflect a just-completed write back to the primary, while letting reads that tolerate slight staleness use replicas. Replication trades a little consistency for a great deal of scale and resilience.

## 19. Sharding

When a dataset grows too large for any single machine to hold or serve, **sharding** partitions it across multiple databases, each holding a disjoint subset of the rows. A **shard key** — for example, a user identifier — determines which shard a given row belongs to. Because the split is by rows, sharding is also termed **horizontal partitioning**.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/0*NuIjeKNiWHo0H4G-)

Sharding removes the final ceiling on data size, but it is a profound architectural commitment whose costs surface quickly.

**Cross-shard queries and joins** are expensive, because data that belongs together may land on different shards, turning a simple operation into a distributed one. **Rebalancing is hard**, since moving rows between shards without downtime as data grows unevenly is a genuine project. And **a poor shard key creates hotspots** — sharding by sign-up date when recent users are the most active sends most work to one shard, defeating the purpose. The sequencing advice: shard only after indexing, caching, and replication are fully exhausted. Many systems apply it prematurely and inherit its complexity without needing its scale.

## 20. Vertical Partitioning

Where sharding partitions by rows, **vertical partitioning** partitions by _columns_. A wide table that has accumulated many fields over its lifetime — profile data, login history, billing details — is divided into several narrower, purpose-focused tables.

The benefit follows from how databases read from disk: a query needing only a few fields no longer drags the entire wide row, including discarded columns, into memory. Narrower rows mean more fit per page and in cache, reducing I/O, and hot and cold columns can be stored differently. The technique is most valuable for the broad, general-purpose tables that accumulate fields indefinitely in long-lived applications.

## 21. Denormalization

**Normalization** is the relational practice of reducing duplicate data by splitting it into related tables, so each fact is stored only once. This helps keep data consistent and makes updates easier, but it can make reads slower, because building a full result often requires **joins**, which become more expensive as tables grow.

**Denormalization** does the opposite on purpose. It adds some controlled duplication so the system can avoid **joins** on important read paths.

-- Normalized: every order-history read joins orders to users  
SELECT o.id, o.total, u.name  
FROM orders o JOIN users u ON u.id = o.user_id;  
  
-- Denormalized: user_name is copied onto orders, so no join is required  
SELECT id, total, user_name FROM orders;

This trade-off needs to be understood clearly: reads usually become faster and simpler, but writes become slower and more risky, because the same value may need to be updated in several places, and missing one update can create inconsistency.

Denormalization should not be the default choice. It is a targeted technique for read paths that are proven to be performance-sensitive. In that sense, it is similar to caching inside the database: you accept more storage use and more complex updates to get faster reads.

## Part IV — Keeping a Distributed System Honest

Once data and computation are spread across many machines, a new category of problem appears — one that does not exist on a single server. These final concepts concern correctness and protection in the face of an unreliable network.

## 22. CAP Theorem

The **CAP theorem** formalizes a hard limit on distributed data systems. It states that in the presence of a network **partition** — a break in communication between nodes — a system can keep either **consistency** (every read sees the most recent write) or **availability** (every request receives a response), but not both at once.

![](https://miro.medium.com/v2/0*VSq-FUjnlG1EBBN4)

The reasoning is intuitive.  
Suppose two nodes can no longer talk and a write arrives at one. The system must either _reject_ the request to avoid serving possibly-stale data, sacrificing availability for consistency (a **CP** system), or _accept and answer_, risking that the other side serves stale data until the partition heals, sacrificing consistency for availability (an **AP** system). Because partitions are not optional — networks fail — every distributed system has effectively already made this choice, whether its designers articulated it or not.

**AP** systems typically embrace **eventual consistency**: a write is acknowledged immediately, then propagated asynchronously until all replicas match. The window of disagreement is usually short but real, and a user acting on data read during it can produce a duplicate or a conflict.

This is why **CAP** is not just a theory topic. It explains why a feature that works correctly on one machine can start behaving differently when the data is spread across multiple machines, and it leads directly to the next issue.

## 23. Blob Storage

Relational and most NoSQL databases are poorly suited to large binary objects — images, video, audio, documents. Storing such files in a database bloats backups, slows queries, complicates replication, and wastes an expensive transactional system on data that needs none of its guarantees.

**Blob storage** (binary large object storage) exists for exactly this. Services such as Amazon S3 store files as objects within **buckets**, each addressable by a unique URL, with durability achieved through transparent replication across facilities and a pay-as-you-use cost model.

The correct pattern is a division of labour: the file lives in blob storage, while the database stores only metadata and the object’s URL. This keeps the database small and fast, lets the blob store do what it is optimized for, and — paired with a **CDN** — lets the file be delivered from near the user. Storing file contents in a database column for apparent convenience is a common anti-pattern that grows more painful with every backup cycle.

## 24. CDN

A **Content Delivery Network (CDN)** is a globally distributed network of **edge servers** that cache content close to users. When a user requests a cached asset, it is served from the nearest edge location rather than from the distant origin server, which sharply reduces the round-trip latency described in Part I.

A **CDN** is the latency principle applied systematically to deliverable content. It is most effective for **static assets** — images, scripts, stylesheets, fonts, video segments — identical for all users and changing infrequently, though modern CDNs increasingly cache dynamic content and run logic at the edge too. Beyond latency, a CDN absorbs traffic that would otherwise hit the origin, providing load relief and protection against spikes and certain attacks. Deploying one is usually a configuration change, not a code change — a rare case where a large performance gain costs very little.

## 25. WebSockets

Plain HTTP is fundamentally **request-response and client-initiated**: the server cannot speak until spoken to. For document retrieval and form submission this is perfectly adequate, but it is a poor fit for **real-time** applications — live chat, collaborative editing, trading dashboards, multiplayer games — in which the server needs to push information to the client the instant it changes.

The naive workaround is **polling**: the client repeatedly asks _“is there anything new?”_ But this approach is expensive.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*n17qn5OJtJFQVzpr)

As the diagram shows, polling generates a stream of mostly empty exchanges, each carrying full HTTP overhead, wasting bandwidth while still delivering updates only as often as the client asks.

**WebSockets** replace this with a single, persistent, **bidirectional** connection: after a handshake (which begins as an ordinary HTTP request and is upgraded), the connection stays open and either party may send a message at any moment with minimal overhead.

The trade-off is operational: persistent connections consume server resources for their entire lifetime and complicate horizontal scaling, since the many open connections must be coordinated across a fleet, typically via a shared backplane.

## 26. Webhooks

WebSockets solve real-time delivery to a connected client; **webhooks** solve the analogous problem _between servers_. The naive approach to learning of events in an external system is to poll its API on a schedule — which, exactly as with client polling, is wasteful and introduces delay.

A webhook inverts the direction: the consumer registers a URL with the provider once, and then the provider sends an HTTP request to that URL the moment a relevant event occurs.

# The endpoint receives events as they happen, rather than polling for them  
post "/webhooks/payments" do  
  verify_signature!(request)                       # confirm it genuinely came from the provider  
  event = JSON.parse(request.body.read)  
  PaymentProcessor.handle(event) if event["type"] == "payment.succeeded"  
  status 200                                        # acknowledge receipt  
end

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*VGw2iHhEDGS9vivz)

Payment processors, version-control systems, and messaging gateways all operate this way. Two cautions are essential.

**First**, because the endpoint is publicly reachable and trusted to act on what it receives, incoming requests must be **authenticated** — typically by verifying a cryptographic signature the provider includes.

**Second**, a provider that does not receive a timely `200` assumes delivery failed and **retries**. The same event therefore may — and in practice will — arrive more than once. A handler unprepared for duplicates is a hidden defect, which leads to the final and most important concept.

## 27. Idempotency

In distributed systems, duplicate operations are not rare exceptions; they are expected. A user may click submit twice, a mobile client may retry because of an unstable connection, a webhook provider may send the same event again if it does not receive confirmation, and a load balancer may resend a request that seemed to time out.

**Idempotency** is the property that performing an operation more than once has the same effect as performing it exactly once. Reads are naturally idempotent; the danger lies in state-changing operations — above all those involving money.

The standard implementation is an **idempotency key**: the client attaches a unique identifier to the operation, and the server records which keys it has already processed, short-circuiting any repeat.

def charge(idempotency_key:, amount:)  
  return if Payment.exists?(idempotency_key: idempotency_key)  # already done — ignore the duplicate  
  
  Payment.create!(idempotency_key: idempotency_key, amount: amount)  
  gateway.charge(amount)  
end

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*CTn3f-kM2G_H51I0)

The mechanism is simple; the discipline is applying it everywhere state can change under retry. Its absence is the difference between a retried payment being safely ignored and a customer being charged twice — a failure both serious and entirely preventable. Any state-changing operation that can be triggered more than once should be idempotent by design, not patched after the first production duplicate.

## 28. Rate Limiting

**Rate limiting** caps how many requests a given client may make within a time window — say, one hundred per minute — and rejects the excess, conventionally with the HTTP status `429 Too Many Requests`.

Its purpose is protective: to shield a system from being overwhelmed, whether by a client stuck in a retry loop, an abusive automated agent, a denial-of-service attempt, or one tenant consuming resources that belong to everyone.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*vSEMWj9GuIbKrFNs)

Several algorithms implement it, trading precision against simplicity:

- **Fixed Window** — count requests per fixed interval and reset at each boundary. Simple, but permits a burst of up to twice the limit straddling a boundary.
- **Sliding Window** — track requests over a rolling interval, smoothing out the boundary bursts of the fixed window at the cost of more bookkeeping.
- **Token Bucket** — tokens are added to a bucket at a steady rate; each request consumes one; an empty bucket means rejection. This permits short bursts up to the bucket’s capacity while enforcing a steady average rate, which is why it is so widely used.

Rate limiting reflects a core idea in system design. It does not make a system faster or stronger, but it stops one badly behaving actor — often your own buggy code — from turning normal load into downtime.

## How the Concepts Fit Together

The diagram below traces one request through most of the layers discussed, from the client at the top to the data stores at the bottom:

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/0*xsF96xCElk8oHjf5)

> A request must first **reach the right server** — resolved by DNS, screened by a reverse proxy, distributed by a load balancer.
> 
> It must then be **served efficiently** — answered from a cache where possible, accelerated by indexes, with static assets delivered from a CDN.
> 
> The data behind it must be **stored appropriately** — relational or non-relational by access pattern, replicated for read scale, sharded only when size demands it.
> 
> The system must **remain correct across machines** — accepting the consistency trade-offs the CAP theorem imposes, making state-changing operations idempotent, and rate-limiting what it exposes.
> 
> And where interaction must be live, it must support **real-time communication** through WebSockets and webhooks.

Each concept is a different answer to one recurring question: **what breaks when this system grows larger?**

No single concept here is difficult in isolation. The true skill is diagnostic: identifying which concept a given problem actually calls for, and resisting a complex mechanism before a simpler one has been exhausted. Sharding before indexing, GraphQL before a clear need, a message-driven rewrite before profiling — these are how complexity is acquired without buying scale.