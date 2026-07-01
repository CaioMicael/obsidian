
[Event-driven architectures](https://www.educative.io/courses/grokking-the-product-architecture-interview/event-driven-architecture-protocols?utm_campaign=persona_system_design_q1_26&utm_source=medium&utm_medium=text&utm_content=sage_jan_19_2026&eid=5082902844932096) often reveal their weaknesses only at scale. Consider a social newsfeed handling millions of writes per day: a user creates a post, a producer emits an event, and downstream consumers fan out to update followers’ timelines. The system feels fast and nicely decoupled, and from a [System Design](https://www.educative.io/courses/grokking-the-system-design-interview?utm_campaign=persona_system_design_q1_26&utm_source=medium&utm_medium=text&utm_content=sage_jan_19_2026&eid=5082902844932096) perspective, we have optimized heavily for throughput while quietly assuming ideal delivery behavior.

As traffic grows, however, unexpected behaviors emerge. Users begin seeing the same post twice in their feeds. Like counts become inconsistent and inaccurate. The system, built on standard asynchronous patterns, contains a fundamental flaw. It assumes every event arrives exactly once, but distributed systems rarely provide that guarantee. The fanout-on-write feed, while efficient for throughput, amplifies these errors across thousands of feeds per second.

The consumers process messages without additional safeguards. They accept whatever the queue delivers, with no schema checks or sanity validation. The architecture assumed an idealized flow where messages move cleanly from producer to consumer.

However, network blips and broker retries were silently duplicating traffic. This manifested as duplicate feed rows, engagement counters drifting by 5–10%, and support tickets reporting “ghost” content. We had to admit that our stateless workers needed to become smarter about the state of the events they were consuming.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*4xDQkkf7y-u9cUq7U6d9PQ.png)

Duplicate events cause repeated posts and counter drift in followers’ feeds

With the architecture’s vulnerabilities now visible, we needed to understand exactly how these duplicate events were corrupting our data at the application level.

## How duplicated events polluted our feeds

The root cause was the “at-least-once” delivery guarantee from our message broker. This guarantee ensures no data is lost, but it can create duplicate messages as a side effect. Ideally, a consumer processes an event and acknowledges it. In reality, networks fail. Consider a standard PostCreated workflow.

The FeedWriter service picks up the event, writes the post to the database, and prepares to send an acknowledgment (ACK) back to the broker. A network timeout may occur, and the broker may never receive the ACK. The broker then assumes the worker failed, waits for a visibility timeout, and redelivers the same message to a new worker.

> **Attention:** Relying on default broker settings often masks retry loops until high load triggers a cascade of duplicates.

The second worker has no way of knowing the job is already done. It dutifully inserts the same post into the user’s feed. Because the database uses auto-incrementing primary keys, this is accepted as a valid new row, creating a “ghost” duplicate. The problem is worse with aggregations.

If a LikeAdded event is duplicated, a single user action increments the counter twice. Since we relied on a materialized counter column (e.g., posts.like_count) rather than a raw count query, we observed artificially inflated engagement metrics, resulting in skewed analytics.

We had to fix the ingestion logic instead of treating the symptoms. The data corruption was a predictable outcome of retry policies meeting non-idempotent writers. To understand the magnitude of the operational and financial drag caused by this issue, we calculated the daily cost of non-idempotent writers:

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*262xjcFmxAmzZIIuwUrU5A.png)

Understanding the problem was only the start. We now had to architect a solution that would make our services resilient to duplicate event delivery.

## Designing idempotent feed writer services

To fix this, we changed how we consumed data instead of blaming the network. We adopted [idempotency](https://www.educative.io/interview-prep/api-design/the-role-of-idempotency-in-api-design?utm_campaign=persona_system_design_q1_26&utm_source=medium&utm_medium=text&utm_content=sage_jan_19_2026&eid=5082902844932096) , which is the property where f(f(x))=f(x)f(f(x)) = f(x)f(f(x))=f(x).

Executing the same event multiple times must yield the same result. We implemented three specific patterns to harden our writers against duplicate execution.

1. **Deterministic keys:** We stopped generating random IDs on the write path. We derived keys from the data itself, e.g., a hash of userId + postId or a producer-assigned userActionId, so all retries of the same logical action generate the same primary key. If a duplicate event tried to insert a record, it generated the same primary key, causing the database to safely reject it.
2. **Atomic state changes:** We redesigned stateful operations, such as UpdateLikeCount, to be atomic. Instead of reading a value, adding one in memory, and writing it back, we utilized atomic increment commands provided by our database. Atomic increments are combined with deduplication, so the increment only happens on the first observation of an action. This prevented race conditions during rapid retries.
3. **Upsert logic:** When stitching new posts into personalized timelines, we used commands that insert a row or update it if it already exists. This ensured that a replayed event effectively “overwrote” the existing state with identical data rather than creating a duplicate entry.

This architectural shift necessitated a reevaluation of our database schema. We moved away from surrogate keys unrelated to business logic. By enforcing uniqueness at the database level, we created a hard stop for duplicates that managed to slip past the application layer.

> **Note:** Deterministic keys are your first line of defense; they push deduplication down to the storage engine’s unique constraints.

Relying solely on the database for deduplication is costly at scale. Rejecting duplicate inserts via database exceptions consumes unnecessary IOPS. We needed a lightweight pre-filter to drop duplicates before they reached persistent storage.

The diagram below summarizes our event-driven architecture and identifies the sources of inconsistencies.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*HhrLm4EKyfSDJ5kUKqETdA.png)

Event-driven architecture showing risk of data inconsistency from multiple consumers processing the same event

While database constraints provided a safety net at the storage layer, we needed an additional mechanism to filter duplicates before they consumed valuable processing resources.

## Using event IDs and a dedupe store

While database constraints handled the storage layer, we needed a gatekeeper to protect expensive compute logic further upstream. We assigned a globally unique eventId (UUID) to every message at the producer level. This ID accompanied the payload throughout the entire pipeline. We selected [Redis](https://redis.io/) as our deduplication store due to its sub-millisecond latency. The core logic relies on checking this ID before any processing begins.

- **The Redis gatekeeper:** Upon receiving an event, the consumer attempts to set a key in Redis using the eventId. We specifically use the SET NX command, which only sets the key if it does not already exist. If Redis returns false, we know the event is a duplicate or is currently being processed by another thread. We immediately discard it, saving CPU cycles and database I/O. If Redis returns true, the consumer proceeds with the business logic. This effectively ensures that only one consumer instance processes a given event ID at a time.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*HGQPS7ZCANWqG57GR264OA.png)

Incoming events are deduplicated using Redis before processing

> **Practical tip:** Always set a Time-To-Live (TTL) on your deduplication keys to prevent memory leaks from millions of old event IDs.

- **Filtering at the edge:** By filtering at the edge of the service, we prevent the “thundering herd” of retries from ever reaching our core domain logic. This mechanism is crucial for high-throughput systems, such as [Apache Kafka](https://kafka.apache.org/) consumers. It ensures that even if the broker resends a large batch of mostly duplicate messages, the consumers can reject the vast majority in milliseconds using the unique eventId. We configured the TTL to slightly exceed the maximum retry window of our broker. This covers the most common failure scenarios where retries happen within minutes of the original event.

This dual-layer approach combines fast filtering in Redis with hard constraints in the database to provide a robust safety net. Now, we needed to prove it worked under pressure.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*Y0jRsQwY-dYNuyaAPpLMDA.png)

An idempotent event processing pipeline using a deduplication store

With our dual-layer deduplication strategy in place, the critical question remained: would it actually hold up under real-world conditions?

## Auditing idempotency with event replays

You only gain confidence in idempotency once you have validated it under failure conditions. We validated our new architecture by replaying massive volumes of historical production logs into a staging environment. We took a full day of raw event data, which included millions of actions, and sent it to the new consumers.

We intentionally injected duplicates and shuffled the order to simulate severe network partitions. This stress test was designed to mimic the worst possible day in production. Crucially, we mocked out downstream side effects (such as push notifications) to ensure we didn’t spam users during the replay.

We monitored the final state of the timeline databases, comparing row counts and checksums between the source and target databases. The before-and-after snapshots matched perfectly. Even when we replayed the stream three times in a row, the LikeCount remained accurate, and the feeds contained exactly one instance of every post. This audit process proved our system had become resilient to distributed delivery failures.

> **Attention:** Testing with “happy path” data won’t reveal concurrency bugs; you must artificially induce chaos in your test environment.

We utilized open-source tools, such as [Debezium,](https://debezium.io/) to capture change data for verification. This final validation cleared the deployment changes. We could safely retry large batch jobs without risking data corruption.

## Conclusion

Implementing idempotency transformed our newsfeed from a fragile, duplication-prone pipeline into a system that we could retry aggressively without corrupting state. By layering deterministic client-side keys, a lightweight Redis gatekeeper, and hard database constraints, we eliminated duplicate feed entries and inflated counters, even in the face of network failures.

When retrofitting an existing system, start by assigning stable, unique IDs at the producer. Once each user action has a stable, end-to-end traceable ID, deduplication stores and chaos testing become safe to introduce. Assumptions about perfect delivery are not a strategy. A system only earns the label “idempotent” if replaying a large batch of historical logs produces the same final state.