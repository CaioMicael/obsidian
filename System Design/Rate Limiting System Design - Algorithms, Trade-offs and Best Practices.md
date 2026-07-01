
Your pager goes off at 2:00 AM in the morning indicating 1 million API calls per second. Next, you log in and figure out the root cause with one eye half closed.

You can read the free version of the article [here.](https://animeshgaitonde.medium.com/rate-limiting-system-design-algorithms-trade-offs-and-best-practices-c6019cb2dd85?sk=3257688a9f3bfbf2707339876417f087)

You conclude that it’s due to a bad actor trying to DDOS your system. You realise that millions of API invocations have spiked the database load and sent huge traffic to the dependencies. In a few minutes, your application crashes.

You then blacklist the bad actor, ensure the system is up, running, and stable. By the time it’s morning, you regret — “**Not Implementing Rate Limiting**” in your system.

Whether it’s a bad actor or a poorly designed client, rate limiting safeguards your system resources and ensures fair resource usage. It’s a fundamental building block of a reliable and secure system.

While it may look simple on the surface, the key challenge is to select the appropriate rate limiting algorithm and make the right design trade-offs.

In this article, we will go over a real-world system and understand how different rate limiting algorithms apply to different business use cases. We will also see the different implementations and best practices that you can use while designing a rate limiting system.

With that, let’s first introduce the real-world system and its functionalities.

## Banking system

Let’s assume we have a banking system that supports:

- User logins and profile management.
- Several types of transactions such as ATM, NetBanking, POS (Point of Sale).
- User activities such as viewing mini statement, downloading transaction history, etc.

A microservices-based architecture would be the right fit for a scalable banking system that can handle millions of daily transactions.

==The diagram below== shows the data and functionality segregation across different microservices.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/1*kNj0_xillXe0KpQWYgwflw.png)

**Banking System Architecture**

The architecture also includes few infrastructure components such as logs for auditing and operations.

We will now understand the significance of rate limiting algorithms in the context of this system.

## Token Bucket Algorithm

Before diving into the algorithm, let’s go over the challenges involved in building transaction APIs.

### Challenges

The traffic for transaction APIs varies throughout the day. The transaction volume is very low (< **10 transactions/minute**) at night while relatively steady (~ **100 transactions/sec**) during the day.

Transactions can spike (~ **1000 transactions/sec**) during sale days on e-commerce websites or holidays due to high user activity.

Since banking systems are critical, it’s essential to protect them from bad actors and fraudulent users.

While the system should handle the transaction spike, it must safeguard against abnormal traffic.

Let’s understand the Token bucket algorithm and how we can apply it here.

### Algorithm

The algorithm works by assigning a bucket of tokens to a resource. Every resource access deducts tokens. If the tokens are exhausted, access to the resource is restricted.

The bucket is replenished with tokens at a uniform rate. Resource access is successful as long as there are tokens available.

The diagram below illustrates how this algorithm works.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*_F4O8n_iYDlw_Cs2rSVjSQ.png)

**Token Bucket Algorithm**

### Application

If the maximum traffic is 1000 transactions/sec, we will define 1000 tokens for the transaction API. If the traffic exceeds this number, additional transactions will be declined.

The tokens are refreshed regularly at 1000 tokens/sec. So, if all the tokens are consumed, the bucket will get replenished after 1 sec.

Here are some benefits of this algorithm:

- It is simple to implement and understand.
- It allows the system to absorb traffic spikes.
- It prevents bad actors from abusing the system.

The algorithm is implemented by many open-source libraries. If you use Java, [Bucket4j](https://bucket4j.com/8.17.0/toc.html) is a popular library that implements several variations of the algorithm.

Here’s how we define a bucket and initialize it with tokens in Bucket4J:

**RateLimiter**

We can then integrate the RateLimiter in the APIs as shown in the below code:

**Transaction API with RateLimiter**

The algorithm is useful for use cases that show a sudden traffic surge. It allows a surge in traffic, ensuring the system scales up to a limit without breaking down.

> **Food for thought:** How would you decide the token limit of a real-world API or a resource? _🤔_

While the algorithm allows a traffic surge, the application would generate a proportionate traffic spike to its dependencies. For example: a 10x spike in the API requests would result in ten-fold increase in log volume. This would create pressure on the log storage system such as ElasticSearch.

Do you think the same algorithm can be used to tackle additional pressure on log storage? 🤔

Take a moment to think before reading the next algorithm.

## Leaky Bucket Algorithm

### Challenge

Many systems are not built to handle sudden traffic spike. For instance, a relational database like PostgreSQL or MySQL can support 10K read/writes per second on given hardware.

If there’s a sudden spike of 100K reads/second, such databases can slow down and impact the functioning of the overall system’s functioning.

Such systems need a steady inflow of requests to function smoothly.

Let’s now look at the Leaky bucket algorithm that’s designed to tackle such use cases.

### Algorithm

Imagine a bucket with a hole at the bottom. If you pour water into this bucket, the outflow would remain the same regardless of the inflow. If the inflow is high, the bucket would become full and eventually overflow.

For software resources that require a steady rate of access, a bucket is equivalent to a fixed buffer or a queue. The components pull from the buffer at a steady rate and then access the resource. If the buffer or queue becomes full, the additional requests are rejected.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*1rM1pXCEkSQ1p-_WxJwSaQ.png)

**Leaky Bucket Algorithm**

We will now apply this concept to our original problem of reducing pressure on log storage in Payment systems.

### Application

A 10x spike in API calls would multiple the log lines tenfold. If a log storage system is already working at maximum capacity, the 10x increase would:

- Increase the CPU utilization resulting in slow processing.
- Spike the memory usage increasing the chances of failure.
- Lead to data loss and compromise the system’s auditability.

To prevent this, we can introduce the following components in the architecture:

1. **Queue** - A fixed size buffer to store the log messages. Upstream applications would dump the log messages in it.
2. **Consumers** - Fixed number of tasks that will pull messages at a uniform rate, resulting in a steady TPS to the log storage system.
3. **Rate limiter** - It would add messages to the queue only if the queue size is below a threshold else it would reject the messages.

The diagram below shows the Leaky bucket algorithm in action:

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1250/1*VuhzDruNtIVHVynCWvL2hQ.png)

**Leaky Bucket Algorithm**

As a practice, real-world systems don’t reject all the log messages. They prioritize ERROR/WARN logs over INFO/DEBUG logs. This minimizes the data loss of critical messages.

Here’s a simple code example to understand the working of leaky bucket algorithm.

**Message Producer**

**Message Consumer**

While Leaky bucket is appropriate for use cases that require steady request or inflow rate, it’s not suitable for applications like restricting the number of password changes to a fixed number per month.

We will now understand how fixed window algorithm solves such use cases.

## Fixed Window Algorithm

### Challenge

Following are some common banking use cases:

- Number of user logins shouldn’t exceed 20 on a given day.
- No additional fee if the count of ATM transactions is less than 10 every month.
- Users shouldn’t change their permanent address more than once in a month.

A common pattern in these use cases is to have a resource access limit on a specific window i.e., hour, day, month, or year. Let’s understand how the algorithm functions.

### Algorithm

The Fixed window algorithm divides time into windows of equal duration. It tracks the count of resource accesses within the same window.

The following diagram illustrates how the algorithm works.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*PVoVJuK_XfHgCwt7d3u9oA.png)

**Working of Fixed Window Algorithm**

If the count exceeds a limit, the additional requests are rate limited for that duration. If those requests are retried in the next window, they would succeed if the count is below the limit.

### Application

The algorithm is suitable for solving banking use cases like restricting the number of user logins, address updates, and ATM transactions.

Many open source libraries such as Upstash RateLimit or Uppnrise Distributed RateLimiter implement this algorithm.

Here’s a Python code snippet to understand the algorithm:

**Fixed Window Rate Limiter**

The algorithm ensures that new requests are not starved by the old ones if there was a previous spike. Since it only stores the counts, it consumes less memory.

However, it gives poor results when the requests are clustered around the window boundaries.

For example: The app may only allow 10 transactions in a day. The user can perform 10 transactions between **23:30** and **23:59** on the previous day and 10 more on the next day between **00:01** and **00:30** . So, the user has effectively done 20 transactions in 2 minutes.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*vd_QfUj7B2jPv9vkcfVRjA.png)

**How Fixed Window Algorithm fails at boundaries**

We will now see how we can rate limit the requests effectively at the window boundaries using the Sliding Window Log algorithm.

## Sliding Window Log Algorithm

### Challenge

The banking system may impose restrictions on features like capping the number of withdrawals in a 24-hour interval. In such cases, the user cannot game the system like the example in the previous section.

This improves the system accuracy and also reduces fraudulent activities. We will now see how the algorithm works.

### Algorithm

We define a window of fixed duration and then slide it along the time axis. When a new request arrives, we slide the window to the right by removing the old requests that lie beyond the interval. If the number of requests in the window exceeds a threshold, we reject any new requests.

The diagram below shows the working of this algorithm.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*3lGp0HxhA87ApNoTLy6MPg.png)

**Sliding Window Log Algorithm**

### Application

The algorithm is used wherever 100% accuracy is required. For eg: Restricting the number of user withdrawals in a 24 hour moving window.

The below Python code example illustrates how the Sliding window log algorithm works.

**Sliding Window Log Algorithm Implementation**

Since this algorithm is accurate, does it not make sense to substitute all other previous algos with this? Think for a moment before you read further. 🤔

While the algorithm is accurate, it still consumes memory. This becomes critical at scale when you process millions of users and billions of transactions.

If a user performs 10 transactions on average, then 320 bytes (32 bytes for each timestamp) would be required. With 10 million daily users, this becomes **3.20 GB** (320 * 10 * 10⁶). This is a significant memory consumption and may often result in out-of-memory errors if not handled carefully.

We will now understand how the Sliding Window Counter algorithm solves this problem.

## Sliding Window Counter Algorithm

### Challenge

Since the Sliding Window Log Algorithm is not memory optimised, it doesn’t scale well with user or traffic growth. We need an algorithm that balances accuracy with the memory consumption.

### Algorithm

The Sliding Window Counter Algorithm introduces the following:

1. **Two fixed windows** - Similar to Fixed Window Algorithm, it divides the time into windows of fixed duration and tracks the count for each window. For computation, it considers the current and the previous window.
2. **Weighted sum calculation** - It approximates the total count by adding the count of the current window to a fraction of requests from the previous window.

It uses the following formula for computing effective count:

> Effective count = Previous Window Count * (1 — (time elapsed in current window)/Window Size) + Current Window Count

The two diagrams below show how the Sliding window counter calculates the requests for rate limiting.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*JpZhUxezxMg_IyYiJ6sm6g.png)

**Request is not rate limited since it’s under the threshold**

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*d1yyO-CLAM8CNuf7Z6fRDQ.png)

**New request is rate limited since the effective count exceeds the threshold**

Unlike the Sliding window log, the algorithm is memory-efficient since it doesn’t track every request. Further, it is less accurate than the Sliding Window Log but provides better fairness than the Fixed Window.

### Application

As seen in the previous section, using the Sliding Window Log resulted in **320 MB** of memory. For such use cases, we can apply Sliding Window Counter to optimize the memory usage.

Let’s revisit the calculation with this algorithm.

We will need 2 windows of 32 bytes each, so 64 bytes for each user.

If there are 10 million users, ==then total consumption will be== ==**640 MB**== (64 * 10 * 10⁶). This is a **5x** improvement in the memory utilization.

The below code example shows the implementation of Sliding window counter algorithm:

**Sliding Window Counter**

Now that we have learned all the rate limiting algorithms, let’s now dive into the various implementations and their respective challenges.

## Implementations

### In-memory implementation

We embed a rate limiting library in the application that manages data in-memory.

It has the following benefits:

- **Simplicity** - It’s easy to implement, manage and operate.
- **Performance** - It is fast because data is accessed from memory without any network call.

However, it introduces the following challenges:

- **Data loss** - If the application crashes or restarts, the in-memory data is lost. This can compromise the accuracy of the library.
- **Scaling limitations** - It’s suitable only for a single node/server applications. With additional nodes, the in-memory state fails to provide accurate and consistent results.

While this implementation is highly performant, it’s not appropriate for distributed systems with multiple servers.

We will now see how sharing the state across applications can help.

### Cache implementation

For distributed applications, we can move the state to an external storage such as a Redis cache. The rate limiting library would use Redis APIs to fetch the data and perform limit checks.

This implementation overcomes the challenges of in-memory implementation through:

- **Shared state** - The cache serves as a single source of truth for all the nodes/servers thereby ensuring accuracy.
- **Data loss prevention** - Application crashes don’t result in data loss since the state is stored in Redis.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*l6eULa7rnjQjYRTBCooXMg.png)

**Using Redis as the data storage layer**

> **Food for thought**: What would happen if Redis crashes? How would we recover the data? _🤔_

However, the implementation results in following challenges:

- **Race condition** - The applications need to fetch the data, perform the check and then update it. Since it’s a multi-step operation, this can result in race conditions between two or more applications. We can tackle this through Lua scripts which can embed multiple Redis commands and guarantee atomicity. You can go through Stripe’s concurrent [rate limiter](https://gist.github.com/ptarjan/e38f45f2dfe601419ca3af937fff574d#file-concurrent_requests_limiter-lua) that uses Lua script for atomicity.
- **Maintenance overhead** - We need to manage an additional Redis cache component in the infrastructure. So, we need to manage upgrades, patching, and integration libraries. This can be overcome if you use a serverless solution from a cloud provider.

Now that you understand different implementations, let’s go over some best practices.

## Best practices

### Use standard HTTP headers

It’s important to inform the clients about the maximum requests, quota reset time and remaining requests in a window. The server can pass the following HTTP headers in the response:

- `X-RateLimit-Limit`: Maximum number of requests allowed in the window.
- `X-RateLimit-Remaining`: Count of requests left in the current window.
- `X-RateLimit-Reset`: Time (in UTC epoch seconds) when the quota resets.
- `HTTP Response Code`: 429

Clients can then use this information to show an appropriate response to the users.

If you use ChatGPT’s free plan, you might be familiar with the error window below that shows a limit breach.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*H_UCpKd_ii0gOEbw_GPjoQ.png)

**How ChatGPT shows error message after rate limiting**

### Use right rate limiting algorithm

Analyze the traffic pattern and then apply the correct rate limiting algorithm. As we learned in this article, there’s no universal, one-size-fits-all algorithm that serves all functionalities.

The below table shows the different traffic patterns and the corresponding rate limiting algorithms.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*Co8QYaPDeIA4Er7w5cl4jw.png)

**Traffic pattern and the corresponding rate limiting algorithm**

### Graceful failure handling

If a rate limiter like Redis becomes unavailable, applications must handle the failure gracefully through:

- **Fail open** - Allow all the traffic without rate limiting. This approach prioritizes uptime over strict rate limiting.
- **Fail closed** - Block all the traffic. This results in application unavailability but prevents any bad actors from abusing the system.

To handle Redis unavailability, applications can also use in-memory rate limiting as a fallback option instead of failing open or failing close directly.

This would ensure high availability but compromise rate limiting accuracy.

### Client side throttling

Besides implementing server-side rate limiting, imposing client-side limits helps prevent redundant calls and reduces the pressure on downstream dependencies.

Let’s say you are using a cloud service like Lambda/Functions and can run 800 concurrent executions. If you invoke more than 800 executions, the cloud service would throttle and return a 429 error.

To prevent this, the clients can keep track of the concurrent execution count. If the count exceeds a limit, new invocations can be skipped.

Similarly, clients can retry using exponential backoff with jitter to avoid retry storms and use circuit breaker pattern if the dependency consistently fails.

## Conclusion

Rate limiting is a foundational mechanism to build reliable and secure distributed systems. As we learned, each algorithm targets specific traffic patterns and comes with its own trade-offs.

While some algorithms favour simplicity, others prefer accuracy and a few offer flexibility under bursty traffic. The right choice depends on how well the algorithm aligns with your system’s traffic, performance and tolerance for inaccuracy.

Besides choosing the right algorithm, identifying the right placement — in-memory or distributed implementation — is equally important. Modern systems would choose a distributed rate limiter by default. However, if you are validating an idea by building an MVP, in-memory implementation would be the right way.

Many companies don’t treat rate limiting as static constraints but as controls that evolve with the different traffic patterns and system behaviour.

Instead of pre-defining a fixed rate, the rate adapts based on the traffic and is often predicted by ML systems. Adaptive rate limiting systems operate at scale and strike the right balance between accuracy, performance and flexibility.

When is adaptive rate limiting a better choice than static rate limiting? 🤔 Leave your thoughts in the comments below.