I want to start with something almost embarrassingly simple.

Imagine you write a to-do list app. You, one laptop, one file on your hard drive. When someone opens the app, it reads the file. When they add a task, it writes to the file. Done.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*sQ54DiG5q7T87qhyvznMcg.png)

This is a system. A real one. It has inputs, a process, and an output. It stores state (your tasks). It responds to requests. If you were the only user on earth, this design would be completely fine. You would never need to read another article like this one.

But you’re not the only user. And that’s where the interesting problems start.

Almost every concept in system design, from load balancers to distributed databases to message queues, exists because of one unavoidable truth: ==**reality doesn’t cooperate**====.==

Machines fail. Networks go down. Users multiply. Data grows faster than you expect. The gap between “it works on my laptop” and “it works for a million people” is not just a bigger version of the same problem. It’s a completely different set of problems.

This post is about learning to see those problems before they happen. Essentially, a dump of how i approach designing complex systems. About developing an intuition from first principles for why systems are designed the way they are, rather than memorizing patterns. Let’s build that intuition from scratch.

## The very first thing: what even is a “system”?

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*eTHq6bUmV0ArCqVDNZCOiQ.png)

When engineers say “system,” they usually mean a collection of components that work together to do something. Your to-do app is a system. Gmail is a system. Your home’s electrical wiring is a system.

What makes something a system worth “designing” is that it has at least these three things:

**State -** something it needs to remember. For your to-do app, that’s your tasks. For Gmail, that’s your emails. State is the hard part. Anything that just computes and throws away the result (like a calculator) is almost trivially easy to scale. State sticks around, and that creates problems.

**Requests -** something that asks it to do work. A user clicking a button. An API call. A cron job that runs at midnight. These arrive unpredictably, in bursts, from multiple places at once.

**Constraints -** limited time, limited money, limited reliability of the underlying hardware. Every design decision is really a decision about which constraint you’re willing to sacrifice and which one you’re protecting.

The reason system design is hard is not the technology. The technology is actually pretty well understood at this point. The hard part is reasoning clearly about constraints and trade-offs under uncertainty.

## The first real problem: more users than you expected

Back to your to-do app. It works great on your laptop. Now imagine 1,000 people are using it.

Your laptop is one machine. One processor, one disk, one network card. It can handle some number of requests per second before it starts to slow down and eventually fall over.

Now for those who wonder why, the reason is simpler than it sounds. Every request asks your machine to do real physical work. The processor has to run instructions. The disk has to spin and find data. The network card has to send and receive bytes. Each of these components can only do so much per second, not because of bad software, but because of physics. A processor has a fixed number of cores doing a fixed number of operations per clock cycle. A disk has a mechanical arm that moves to find data, and that arm can only move so fast. A network card has a maximum bandwidth, a ceiling on how many bytes it can push through the wire per second. When requests arrive slowly, the machine handles them comfortably. When they arrive faster than the machine can process them, work starts piling up, waiting its turn. The pile grows. Responses get slower. Eventually, the pile is so large that the machine is spending more time managing the backlog than actually doing work, and the whole thing grinds to a halt. Anyways, this number, the maximum throughput of your system, is called **capacity**. Capacity is the amount of work your system can handle in a given period before something bad happens.

_Now, What is throughput?_ Throughput is simply how much work gets done per unit of time. If your server can handle 500 requests per second, that’s its throughput. Think of a highway: the throughput is how many cars pass a certain point per hour. Widen the highway, you get more throughput.

When you hit capacity, the machine doesn’t immediately give up. The operating system holds incoming requests in a small waiting area while the server catches up. But that waiting area has limits too. Once it’s full, new requests start getting turned away entirely. This is queuing.

Queuing means: “I can’t handle this right now, so I’ll wait.”

_What is a queue?_ A queue is a line. First in, first out. Like a supermarket checkout. Your server is the cashier. When requests come in faster than the cashier can process them, the line grows. If the line grows without bound, people waiting at the back start experiencing huge delays, and eventually the system falls apart.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*6s0HTDfm3cvPI741h1d3Rg.png)

When requests pile up too fast, users experience **latency**. Latency is the time between “I asked for something” and “I got it back.” The reason latency matters so much is that humans have very little tolerance for waiting. Research by Google found that users start abandoning pages that take longer than 3 seconds to load (and, nowadays, probably less than that). That’s not a lot of time.

So, you have more users than your laptop can handle. What do you do?

## Two paths: scale up, or scale out

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*NsvaeG5o0BvV2Qaqdsc0lg.png)

**Vertical scaling** means making your one machine bigger. More CPUs, more RAM, a faster disk. If your laptop can’t handle the load, buy a bigger server.

This is the easiest solution, and you should always consider it first. The code doesn’t change. No new complexity. You just pay more for better hardware.

But vertical scaling has a ceiling. The biggest server money can buy is still finite. At some point, you genuinely cannot buy your way out of the problem with a single machine. This ceiling exists partly because of the physics of heat dissipation (more power in a single chip means more heat, and heat is hard to remove), and partly because a single machine is a single point of failure.

_What is a single point of failure (spof)?_ A single point of failure is any component in your system whose failure would bring down the entire system. If your whole app runs on one server and that server catches fire (this has happened), your app is down. There’s no backup, no fallback, nothing. Zero availability until the hardware is fixed.

**Horizontal scaling** means running multiple machines and distributing the work across them. Instead of one big server, you have ten smaller servers. Each one handles a fraction of the load.

This solves the ceiling problem. You can keep adding machines, at least in theory. And it solves the single point of failure problem, because if one machine dies, the others keep working.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*JdHIsCMTklNXVLNW9ROPvQ.png)

But horizontal scaling introduces a new class of problems. Problems that are, frankly, much harder than the ones it solves.

## The network enters the picture

When you have one machine, the components talk to each other through memory. Memory access takes nanoseconds. There is almost zero chance that a memory read will fail in the middle. Memory doesn’t randomly drop your request and pretend it never happened.

When you have multiple machines, the components have to talk to each other over a **network**. And the network is a completely different beast.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*MqcEJkSz3ykeSvo6w_nbNA.png)

Networks are slow compared to memory. A network hop within the same datacenter might take around 0.5 milliseconds. That sounds tiny. But a memory access takes around 100 nanoseconds. So a network round-trip is about 5,000 times slower than a memory access.

_What is a network hop?_ A network hop is one leg of a journey a data packet takes as it moves from one machine to another. Each time a packet passes through a routing device (like a switch or a router), that’s a hop. More hops mean more latency.

Networks also fail. A cable gets cut. A switch overheats. A network partition happens, where two groups of machines can’t talk to each other even though both groups are still running fine internally.

_What is a network partition?_ Imagine your ten servers are split into two groups by a network failure. The servers in group A can talk to each other but not to group B, and vice versa. Neither group has crashed. They’re both healthy. But they can’t communicate. This is a partition. It’s one of the most interesting failure modes in distributed systems because it doesn’t look like a failure from the outside — the machines are running — but the system is broken in a subtle way.

And networks are unpredictable. A request might succeed in 2ms, or it might take 200ms for no obvious reason, or it might time out entirely. You genuinely cannot know in advance.

This is the fundamental challenge of distributed systems.

But, hold on, **What is a distributed system?** A distributed system is any system that runs across multiple computers connected by a network. Your ten-server setup is a distributed system. The internet itself is a distributed system. Distributed systems allow scale and redundancy that a single machine can’t provide, but they trade that benefit for the complexity that comes with unreliable networks. Anyways, the moment you go from one machine to many, you have introduced an unreliable communication channel that is orders of magnitude slower and far less predictable than what you had before.

The computer scientist Leslie Lamport has a quote that I keep coming back to: “A distributed system is one in which the failure of a computer you didn’t even know existed can render your own computer unusable.” This sounds extreme. It’s not. It’s just the reality.

## The problem of state, again

Okay. So you have multiple servers. A user makes a request, and it goes to one of your servers. Great.

But here’s the problem. If that request needs to read or write state, and your state is on one specific server, then every request from that user has to go to that specific server. If it goes to a different server, that server won’t have the right data.

This is called **stickiness** or **session affinity**. And it’s a nightmare for horizontal scaling, because you lose one of the main benefits: the ability to send any request to any server.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*ahDp7XH-SO3UhDjH04gFog.png)

The cleaner solution is to make your servers **stateless**.

_What does stateless mean?_ A stateless server doesn’t remember anything about previous requests. Every request contains all the information needed to handle it. The server processes the request, returns a response, and forgets everything. Like a calculator that doesn’t care who pressed the buttons last time.

If your servers are stateless, any request can go to any server, and you get full flexibility in how you distribute the load.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*Xsq3-LInqXRzRny0n2LZOg.png)

But your application still needs state. You can’t just not have user data. Where does it go?

It goes to a shared place that all your servers can access: the **database**.

## The database: the most important and most misunderstood component

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*QrABMAAVmpmgxjXaDbCEBA.png)

The database is where your state lives. All your servers are stateless; they read from and write to the database to do their work.

This is a good design. But it creates a new bottleneck. Now instead of one server being overloaded, you have one database being hit by ten servers at once.

Databases are good at handling many requests. That’s their whole job. But they have limits too, and the limits look different depending on what you’re asking the database to do.

There are two types of operations in a database:

**Reads**: “Give me the user with ID 12345.” The database finds the data and returns it.

**Writes**: “Update the email address for user 12345.” The database finds the record and changes it.

In most applications, reads massively outnumber writes. Think about Twitter: millions of people reading tweets for every person writing a new one. This asymmetry matters a lot for design.

Reads are relatively easy to scale. You can have multiple copies of the database and direct read requests to any of them.

Writes are hard to scale. When someone writes data, you need all copies of the database to agree on what the correct data is. Getting multiple machines to agree on something is one of the core hard problems in distributed systems.

_What is a replica?_ A replica is a copy of a database. You might have one main database (called the primary or leader) that handles all writes, and several replicas (called secondaries or followers) that handle reads. The replicas get updated whenever the primary receives a write. This is called **replication**.

_What is replication lag?_ When a write happens on the primary, it takes a small amount of time for that write to propagate to the replicas. During that window, a user who reads from a replica might see slightly old data. This delay is called replication lag. Usually it’s milliseconds. In overloaded systems or across geographic regions, it can be seconds. Whether this matters depends entirely on what your application does. A social media feed can tolerate showing a post that’s a few seconds delayed. A bank balance probably cannot.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*n4dy-6eP6F0ko7nQWN1c8Q.png)

This brings us to one of the most important trade-offs in all of system design.

## Consistency vs. Availability: the trade-off that underlies almost everything

Imagine you’re running a bank. A customer has $100. They withdraw $80 from an ATM in New York at exactly the same moment their spouse withdraws $80 from an ATM in London.

Your database is distributed across both locations. The network between them just went down.

What do you do?

Option A: Reject one of the withdrawals. Tell one of them “sorry, can’t process this right now.” The account never goes negative. Your data stays correct. But your service is down from the user’s perspective.

Option B: Allow both withdrawals. Both people get their money. Your service stays up. But now the account is at -$60. Your data is wrong.

There is no Option C where both transactions succeed AND the account balance is correct AND the service stays up. That option doesn’t exist. The network is down. You are forced to choose.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*O0hFRbCjz_3YzzCjt0BvtA.png)

This is the heart of the **CAP theorem**, one of the most important results in distributed systems, proved by computer scientist Eric Brewer in 2000 (and formally proved by Gilbert and Lynch in 2002).

_What is the CAP theorem?_ CAP stands for Consistency, Availability, and Partition tolerance.

- **Consistency** means that every read from your system returns the most recent write, or an error. Every user sees the same data. No stale reads, no contradictions.
- **Availability** means that every request gets a response (not an error). The system is always up and responding, even if the response might be slightly stale.
- **Partition tolerance** means the system keeps working even when parts of the network fail and machines can’t communicate.

The CAP theorem says: in a distributed system, you can only guarantee two of these three at the same time.

And here’s the thing about partition tolerance: you don’t really get to choose whether to have it. Networks partition. It’s not a matter of if, it’s when. So in practice, every distributed system must be partition tolerant, which means you’re really choosing between Consistency and Availability when a partition happens.

Most real systems don’t make a binary choice. They slide on a spectrum, choosing consistency for some operations and availability for others. Your bank’s balance calculation needs consistency. Your social media feed can tolerate slight inconsistency.

This spectrum is sometimes called **eventual consistency**.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*e1wdx4mBqdwOj9fXCadujg.png)

_What is eventual consistency?_ Eventual consistency means that if you stop writing to a distributed system and wait long enough, all the replicas will converge to the same value. They won’t agree immediately. But eventually they will. During the window where they disagree, different users might see different data. For many applications, this is completely fine. Your Twitter likes counter might be off by a few for a second. Nobody is harmed. For a financial transaction, it’s not fine.

## The cache: making things fast by lying a little

Even with a well-tuned database, reads can be slow. Every read requires going to disk (or across the network to another machine), finding the data, and returning it. If the same data is read thousands of times per second, you’re doing the same work thousands of times.

A **cache** fixes this by keeping frequently read data in memory, close to where it’s needed.

_What is a cache?_ A cache is a temporary storage layer that holds copies of data for fast access. When a request comes in, you check the cache first. If the data is there (a **cache hit**), return it immediately, no database trip needed. If it’s not there (a **cache miss**), go to the database, get it, store it in the cache for next time, and return it.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*CQVCnfm4sCmXgc8Ca9nJIA.png)

Memory is much faster than disk. Reading from memory takes nanoseconds. Reading from a spinning disk takes milliseconds. That’s a difference of four to five orders of magnitude. For frequently accessed data, a cache can reduce your database load by 90% or more.

_What is a cache hit?_ A cache hit is when the data you’re looking for is already in the cache. You save the database trip entirely.

_What is a cache miss?_ A cache miss is when the data isn’t in the cache, so you have to go to the database. Cache misses are inevitable. They happen when data is accessed for the first time, or after data has been evicted from the cache to make room for other data, or after the cache has been cleared.

Caches sound like magic. They’re not, because of one problem: **cache invalidation**.

_What is cache invalidation?_ If the underlying data changes in the database, the cache still has the old version. Anyone who reads from the cache now gets stale data. Cache invalidation is the problem of figuring out when to update or remove data from the cache so that it stays in sync with the database.

Phil Karlton (a programmer at Netscape in the 90s) famously said: “There are only two hard things in computer science: cache invalidation and naming things.” It’s become a cliche, but it’s also true. Cache invalidation is genuinely hard because you need to know when to invalidate, and in a distributed system with multiple caches and multiple writers, “when” is not obvious at all.

There are several strategies:

**TTL (time-to-live)**: Every cached item has an expiration time. After the time passes, the item is evicted. Next time it’s requested, it gets fetched fresh from the database. Simple. But your data might be stale right up until the TTL expires.

**Write-through**: When a write happens to the database, you also update the cache at the same time. The cache always has fresh data. But writes are slower because they have to update two places.

**Cache-aside**: The application code handles cache explicitly. On a miss, the app fetches from the database and populates the cache. On a write, the app updates the database and invalidates (deletes) the relevant cache entries. The next read will be a miss, which is fine because it’ll fetch the latest data from the database.

Which strategy you use depends on how much staleness you can tolerate and how write-heavy your workload is.

## Load balancing

You have multiple servers. Requests come in. Which server handles each request?

This is what a **load balancer** does. It sits in front of your servers and distributes incoming requests across them.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*lp5auo9e5iGw2UKGW0O-PQ.png)

_What is a load balancer?_ A load balancer is a component that receives incoming requests and forwards them to one of many backend servers. It also monitors the health of those servers and stops sending traffic to any that are down.

The simplest load balancing strategy is **round-robin**: server 1 gets request 1, server 2 gets request 2, server 3 gets request 3, then back to server 1. Equal distribution.

But round-robin is naive. Some requests take a millisecond. Some take a minute (maybe you’re generating a report). With round-robin, a slow request on server 1 doesn’t stop new requests from being sent to server 1. Server 1 might be drowning while servers 2 and 3 are idle.

Smarter strategies look at server load. **Least connections** sends each new request to whichever server has the fewest active connections. That’s a better proxy for “which server has capacity right now.”

There’s also **weighted round-robin**, where some servers get more traffic than others based on their capacity. Useful when your servers aren’t all identical.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*27vfuQYlak3IEymaGpqSrA.png)

Load balancers also handle **health checks**. Every few seconds, the load balancer pings each server. If a server doesn’t respond, the load balancer stops sending it traffic. This is basic resilience: when a server dies, traffic automatically flows to the healthy ones without any human intervention.

## The database doesn’t scale like servers do

Here’s something that trips people up. Adding more servers to your application tier is relatively easy. But adding more databases doesn’t work the same way, because of the write problem.

If you add a second database and both databases accept writes, they might get different data. User A’s write might go to database 1. User B’s conflicting write might go to database 2. Now the databases disagree. Which one is right?

Getting multiple databases to agree on every write is possible, but it requires coordination. Every write has to be confirmed by a majority of the databases before it’s considered committed. This is called **consensus**, and there are well-known algorithms for it (Paxos, Raft). But consensus is slow, because it requires multiple round trips over the network before a write can complete.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*U5O-qy_XI9Gw4TS_Xeb45g.png)

_What is consensus?_ Consensus is when a group of machines has to agree on a value. In distributed databases, consensus ensures that a write is durable (won’t be lost) and correct (all nodes agree it happened) before you tell the client “your write succeeded.” The price is latency: you’re waiting for multiple machines to confirm before responding.

For most applications, the solution to database scaling is more nuanced than just “add more databases”:

**Read replicas**: One primary handles writes. Multiple replicas handle reads. Works well when reads dominate, which they usually do.

**Sharding**: Split your data across multiple databases based on some key. All users with IDs 1–1000000 go to database 1. Users with IDs 1000001–2000000 go to database 2. Now writes are distributed too. But cross-shard queries (give me all users who meet some condition that spans shards) become very expensive.

_What is sharding?_ Sharding is horizontally partitioning your data. Instead of one database with all your data, you have multiple databases (shards), each holding a subset. The key you use to decide which shard a record goes to is called the **shard key**. Choosing a good shard key is important: if you choose poorly, some shards get much more traffic than others (called a **hot shard**), and you haven’t actually solved the problem.

## Message queues: decoupling for reliability

So far, the systems we’ve described are mostly synchronous. A user makes a request. The server handles it. The server responds. The user waits for the whole thing to finish.

But some work takes a long time, and you don’t want the user to wait. Some work doesn’t need to happen immediately. Some work needs to happen even if the server that received the request crashes.

This is where **message queues** come in.

_What is a message queue?_ A message queue is a buffer that stores messages (work to be done) between the component that creates the work and the component that does the work. The producer puts a message into the queue. The consumer reads from the queue and does the work. The producer and consumer don’t need to be running at the same time. The producer doesn’t need to wait for the work to finish.

Think of it like a restaurant. The waiter (producer) takes your order and puts a ticket on the kitchen pass. The cook (consumer) picks up the ticket and makes the food. The waiter doesn’t stand next to the cook watching every dish get made. They go take more orders.

This decoupling has several benefits:

**Resilience**: If a consumer crashes, the message stays in the queue. When a new consumer comes up, it picks up the message and processes it. Nothing is lost.

**Load smoothing**: If you get a sudden burst of requests (say, a spike after a product launch), the queue absorbs the burst. The consumers process at their own pace. The work will take longer to complete, but nothing crashes from sudden overload.

**Retry logic**: If a consumer fails to process a message, the message goes back into the queue and can be retried. You get automatic retry behavior without having to build it yourself.

**Async user experience**: The user doesn’t wait for the slow work. You tell them “we received your request, we’ll email you when it’s done.” Users are surprisingly okay with this if you set expectations correctly.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*uYOI5ZMP7xkPMlVoBvFh8A.png)

Examples of work that belongs in a queue: sending emails, processing images, generating reports, making external API calls, updating search indexes.

## The network, again, but worse

Let’s talk about distributed systems failures more concretely. When you make a network call in a distributed system, there are actually four different things that can happen, not two.

1. The request is sent, the server receives it, processes it, and the response comes back successfully.
2. The request is sent but never arrives (packet loss, cable cut).
3. The request arrives, the server processes it, but the response never comes back (server crash after processing, network drop on the return path).
4. The request arrives, the server starts processing it, but takes so long that you give up waiting (**timeout**).

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*LF2LRK8494lhC5Hxu1RC5Q.png)

The deeply tricky case is number 3. The server processed your request. The work happened. But you never got confirmation. So you don’t know whether it happened or not. From your perspective, the operation is in an unknown state.

_What is a timeout?_ A timeout is when you decide to stop waiting for a response after a certain amount of time. Timeouts are necessary because without them, you might wait forever. But they create a dilemma: when your request times out, you don’t know whether the server received and processed it, or whether it never arrived. Acting on either assumption can be wrong.

This is sometimes called the **two generals problem** (a classic thought experiment in computer science). Two army generals are trying to coordinate an attack by sending messengers through enemy territory. The messenger might be captured. Neither general can know if the other received their message. So neither can know whether to attack simultaneously. The problem has no perfect solution, and neither does the distributed systems equivalent.

In practice, engineers handle this with **idempotency**.

_What is idempotency?_ An operation is idempotent if doing it multiple times has the same effect as doing it once. Adding 1 to a number is not idempotent (doing it twice gives a different result than doing it once). Setting a number to 5 is idempotent (doing it a hundred times, you still end up with 5).

If your operations are idempotent, you can safely retry them without worrying about double-processing. The user clicks “pay” and you’re not sure if the payment went through, so you try again. If the first payment was processed and you retry, you need to make sure the customer doesn’t get charged twice. Banks handle this with idempotency keys: a unique ID attached to each payment attempt. If you see the same ID twice, you return the same response as before without actually charging again.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*CHNwZVlHWLp-aCZIyjNHlA.png)

## Putting it all together

At this point you might feel like system design is an endless list of problems with no clean solutions. That’s partly true. Every solution introduces new trade-offs.

But there’s a pattern underneath all of it.

The pattern is: **every bottleneck in a system is either a compute problem, a storage problem, or a network problem**. And the solution to each is different.

**Compute problems** (too much processing to do) are solved by adding more processing capacity: more servers, better algorithms, pushing work to clients (where possible), or deferring work with queues.

**Storage problems** (too much data or too many reads/writes) are solved by caching (for reads), read replicas (for read scale), sharding (for write scale), or rethinking your data model entirely.

**Network problems** (too much data moving, too slowly, across too many hops) are solved by moving data closer to users (CDNs and edge caching), by reducing the size of data you transfer (compression), or by reducing the number of round trips (batching requests, denormalizing data so one query gets everything you need).

_What is a CDN?_ A CDN (Content Delivery Network) is a geographically distributed network of servers that caches static content (images, videos, scripts, stylesheets) closer to users. Instead of a user in Tokyo fetching an image from a server in Virginia, they fetch it from a CDN node in Singapore. Fewer kilometers for the data to travel. Faster response.

_What is denormalization?_ In a normalized database, data is stored without redundancy. User information is in one table, order information is in another, and you join them together when you need both. In a denormalized database, you intentionally store redundant data to make reads faster. Instead of two tables you join, you have one table with all the fields already combined. You trade extra storage and more complex writes for simpler, faster reads.

When you look at any large system — Twitter, Uber, Netflix, Stripe — you’re looking at a collection of decisions along these axes, each one a response to a specific bottleneck that was hit at a specific scale. The design isn’t the result of someone sitting down and reasoning from first principles in one go. It’s the result of years of responding to real problems.

## What “from first principles” actually means in practice

There’s a temptation in system design interviews and blog posts to treat systems as puzzles with correct answers. Design a URL shortener. Design Twitter. Here are the components you need.

That’s not design thinking. That’s pattern matching.

Real design thinking starts with questions:

- What are we actually trying to achieve? (What are the requirements, and which of them matter most?)
- What could go wrong? (Where are the failure modes? What happens when a component fails?)
- What are we optimizing for? (Latency? Throughput? Consistency? Cost? All four? You can’t have all four.)
- What scale are we actually at? (Designing a system for a million users when you have a hundred is premature optimization. Build the simplest thing that works, then scale what actually becomes a bottleneck.)

The first principles of system design are not “use a cache” or “use a message queue.” Those are tools. The first principles are the underlying constraints they’re responding to:

Memory is faster than disk. Local is faster than network. Simple is more reliable than complex. Everything fails. Consistency and availability don’t come free when the network is unreliable.

Once you internalize these, you can look at any system and understand its design choices without being told. You see a cache and think: they had a slow database read that was happening repeatedly, and they could tolerate slight staleness. You see a message queue and think: they had a burst-prone workload and needed to decouple the request from the processing.

This is the shift from “I memorized the patterns” to “I understand why those patterns exist.”

## A small example: let’s design a URL shortener

Take a URL shortener. You give it a long URL; it gives you a short code. When someone visits the short code, they get redirected to the long URL.

Start with requirements. The core requirements are: create a short URL, redirect from short to long URL. What else matters?

How many URLs will be created? Let’s say 1 million new URLs per day. How long do we store them? Let’s say indefinitely. How many redirects per day? Redirects will be much higher than creations. Maybe 100:1 ratio. So 100 million redirects per day, roughly 1,150 per second on average, with peaks probably 10x that.

Now think about the data. Each URL mapping is tiny. A short code (7 characters, maybe) and the long URL (a few hundred bytes at most). 1 million URLs per day, running for 10 years, is 3.65 billion URLs. At a few hundred bytes each, that’s a few hundred gigabytes of raw data. Easily fits in a single database today. Storage is not the problem.

The problem is reads. 1,150 redirects per second on average, 10,000+ at peak. Every redirect is a database read. Can a single database handle 10,000 reads per second? Yes, actually. Modern databases can handle much more than that for simple key lookups. But we’re not building for today. We’re thinking about what breaks as we grow.

**Observation 1**: Reads dominate (100:1 reads to writes). So the first thing we should add is a cache. The most popular short URLs get cached in memory. The cache hit rate for popular URLs will be very high, which dramatically reduces database load.

**Observation 2**: Redirects need to be fast. Users are in the middle of doing something. A slow redirect is a bad experience. Since we’re caching, most popular redirects will be milliseconds. Good.

**Observation 3**: Short code generation needs to be unique. If two writes happen at the same time and they both generate the same code, one of them will fail. This is a concurrency problem.

_What is a concurrency problem?_ A concurrency problem is when two or more operations happen simultaneously and interfere with each other in a way that produces an incorrect result. Classic example: two threads both read a counter (value: 5), both add 1, both write back (value: 6). But the correct answer is 7. This is called a **race condition**.

For short code generation, you can handle this by generating a random code and checking if it already exists in the database before writing. If it does, generate another. For very large systems, a dedicated ID generation service (that hands out guaranteed-unique IDs) is cleaner.

**Observation 4**: What if the database is down? All redirects fail. That’s bad for a service that’s supposed to “just work.” You’d want at minimum a read replica to handle redirects even if the primary is down.

**Observation 5**: How do you handle a viral link? If a tweet with a short URL suddenly gets retweeted by someone with 10 million followers, you might get 500,000 redirects in 5 minutes. That’s a sudden spike. Your cache should handle most of it (the URL will be in cache after the first few hits). But what if the URL isn’t cached yet? The first wave of requests all miss the cache and all hit the database simultaneously. This is the **thundering herd** problem.

_What is the thundering herd problem?_ When a cache entry expires (or is empty), many requests arrive at the same time for the same data. They all miss the cache and all stampede to the database simultaneously, potentially overwhelming it. Solutions include cache locking (only one request populates the cache, others wait) or slightly randomizing TTLs so not all entries expire at exactly the same moment.

The URL shortener example is “simple” but notice how many real distributed systems problems come up: caching, consistency, concurrency, spike handling, availability. Every system you design, no matter how simple it sounds, will have versions of these problems.

## Where to go from here

The goal of this article was not to give you a complete list of system design patterns. There are plenty of books for that.

The goal was to show you that every pattern exists for a reason. Not as an arbitrary rule, but as a response to a concrete physical constraint: memory is faster than disk, networks are slow and unreliable, everything fails, you can’t have consistency and availability for free when partitions happen.

When you internalize those constraints, you start to see systems differently. You don’t ask “which pattern should I use?” You ask “what is the bottleneck?” and the right approach usually becomes obvious.

A few things worth doing from here:

Read about real outages. AWS, Cloudflare, Stripe, and others publish detailed post-mortems when their systems fail. These are the most educational documents in the field, because they show real systems failing in unexpected ways, and how engineers thought about the failure. The AWS post-mortem from the 2011 US-EAST-1 outage is a masterpiece of systems thinking, even today.

Build something and hit its limits. If you’ve never had a database fall over under load, if you’ve never had a race condition bite you in production, the concepts stay abstract. The fastest way to internalize these ideas is to build a small project, take it to some load, and watch it break.

Learn to ask “what happens when this breaks?” for every component in every system you build. The habit of asking that question, before the system is in production, is what separates experienced engineers from beginners. Not the knowledge of Kafka or DynamoDB or Kubernetes. The habit of thinking about failure.

System design is not a collection of patterns. It’s a way of thinking. Once you see it that way, the whole field opens up!