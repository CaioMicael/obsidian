## A **Job Scheduler** is a fundamental pattern in modern **distributed architecture**. It allows us to process predictable, heavy-lifting work — defined as a **task** — **asynchronously**, keeping it separate from direct client requests. This is essential for long-running processes like bulk data computations, report generation, or complex database operations. The result is typically communicated back to the client via an API poll or a database update. In this system design deep-dive, we’ll explore how to architect a **scalable** and **resilient** Job Scheduler, dissecting the common concerns and design trade-offs involved in building a robust solution.

## Our Requirements

Let us look at some of our requirements. We’ll keep ourselves focussed with typical usecases only. It allows us to pay attention to our design and finish within reasonable time.

### Functional Requirements

- User should be able to execute a job immediately or on a recurring basis.
- User can check the status of the job.

### Non-functional Requirements

- System is highly available (99.99% SLA)
- Job submission is consistent — a client can expect read-after-write consistency.
- System is Fault-tolerant (Failed jobs are retried and then added to a DLQ if applicable)
- Assuming job executes reasonably fast, the job processing should be low latency ≤5s.
- System is scalable to execute 15000 jobs/second.

### Non-critical requirements for our design (Not doing it)

- Rate limiting on the job submission
- Authentication and authorization of the job clients
- Job cancellation

## Our Approach

A system design problem requires a methodical approach. We will start from the **usage point of view** (the APIs) and then move all the way to the **challenges** expressed in our non-functional requirements (scalability, consistency). This allows us to start simple and build a robust architecture step-by-step.

## Step 1: Building the Job Scheduler APIs

We will keep the APIs simple and resource-oriented. We need two primary APIs to satisfy the functional requirements (Job Submission and Status Tracking).

## 1. Job Submission: `POST /api/v1/jobs`

This API accepts the request and immediately places the job into the system for later execution. The request must support both scheduled and immediate jobs.

POST /api/v1/jobs  
{  
   "taskId" : "task123", // The predefined logic/code to execute  
   "schedule" : "0 9 * * *"  // Optional: CRON expression. If omitted, the job runs immediately.  
   "parameters" {  
     [  
       "param1": "value1"  
     ]  
    }     
}

**Response (Acknowledging Acceptance):**

Considering this is an asynchronous process that hands off work to a background queue, the API returns `**202 Accepted**` instead of `201 Created`. This tells the client that the request was successful but the processing is not yet complete. The response body is minimal.

202 Accepted  
{  
  "id" : "job1234"  
}

## 2. Status Check: `GET /api/v1/jobs/{jobId}`

This API allows the client to retrieve the full, current state of the submitted job.

GET /api/v1/jobs/job1234  
{  
  "id" : "job1234",  
  "status" : "PENDING", // PENDING, RUNNING, COMPLETE, FAILED  
  "createdAt" : "2025-12-05T10:00:00Z",  
  "createdBy": "user_abc",  
  "startedAt": "...", // Time execution began  
  "finishedAt": "...", // Time execution completed  
  "retriesAttempted": 0,  
  "finalResult" : { ... }, // Output data from the task (if status=COMPLETE)  
  "errorMessage" : "...", // Detailed error (if status=FAILED)  
}

## Consideration for API Design

### HTTP Status Code: `201` vs. `202`

As noted, for asynchronous processing where the job is executed _after_ the API call concludes, returning `**202 Accepted**` is the standard. A `201 Created` is reserved for resources that are immediately ready for use upon response.

## Step 2: Identifying our core entities

A core entity is typically a construct that we are going to deal with in API and likely represent as a schema in database. IMHO, an entity is an equivalent of a REST resource (considering we are using RESTful APIs). The Core entities for consideration are:

Task - This is a predefined set of tasks. (TaskId(PK), TaskClass)   
Job - Maintains a list of jobs  
User - User submitting the job

I strongly recommend avoiding detailed schema definitions at this stage. It will inevitably lead to discussions around fields and indexes, which will prevent you from moving forward with the high-level design. Save the details for later so you can at least present a complete architectural picture first.

## Step 3: High-Level Design (HLD)

A methodical approach requires us to start simple and ensure the solution meets our core functional requirements: submitting a job, running it immediately or on a schedule, and checking the status.

We will utilize the separation of our core entities: the **Job** table (Definition) and the **JobExecution** table (Instance). To keep our initial design simple, we will attempt to rely on the **Worker** to handle the scheduling logic, eliminating the need for a dedicated Scheduler service.

### The Flow

1. The user submits a job via the API.
2. The API will do a DB transaction to add an entry to Job table and then looking at the cron job or none, a matching entry into JobExecution table in PENDING state.
3. When a worker polls for new PENDING job, it will read the job, updates the status as RUNNING and also insert a new row in the JobExecution table with the next job in the same transaction.
4. Worker updates the database when the job is done or has failed.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*wrnwmZpm-4y1Sa5qYPNckw.png)

The above is the representation of what we discussed above. Here in the design, I would like to highlight selection of the PostgreSQL as our database. Based on our requirements related to consistency and transactions across different ables, it seems like a very natural fit. We can also create necessary indexes for efficient searches. In our case, the Job table needs a primary key on jobId for simple searches. JobExcecution table requires a primary key on the id, a BTREE index on jobId , a BTREE index on startTime and status combined (assuming that a worker is polling for all PENDING jobs since some time)

## Design Deep-Dive

Of course you can immediately spot some issues in this design but let us run it against our non-functional requirements and do a deep dive into some of the red flags.

## High-availability

We are adding redundancy at every layer including LB, API Gateway, services and databases. We have also added 2 replicas to our primary database that allows us to failover to another replica if the master goes down for some reason. We also manage a cluster of workers that poll the database for new work. We need to make sure that workers are available to execute the job. Our worker node clusters send heartbeats to a cluster managing service that can start new worker nodes to resume or share the workload as needed. This service can be made highly available and an active node may be selected using leader election.

We will update our design with this information

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*CdMN4biUIGObAM_8To_O9Q.png)

## Job submission is consistent

The Job service writes to the primary database, and job status is always read from the primary. This ensures read-after-write consistency. Replicas maintain job state so one can be promoted if the primary fails. It’s possible to serve reads from replicas if replication lag is sufficiently small, but we won’t explore that optimization here.

Note that reading from the primary means read traffic doesn’t scale horizontally. For a job scheduler where status checks are relatively infrequent compared to job submission and execution volume, this is an acceptable trade-off.

## System is Fault-tolerant (Failed jobs are retried and then added to a DLQ if applicable)

Fault tolerance requires handling two distinct failure modes: worker crashes and job execution failures.

### **Handling Worker Crashes**

A worker picks up a job, sets its status to RUNNING, and updates it upon completion. But what happens if the worker crashes mid-execution? The job is stuck in RUNNING with no active worker.

A few approaches come to mind, each with limitations:

_Long-held transactions:_ Keep the transaction open while processing; a crash rolls back the status. However, this doesn’t scale — databases have limited concurrent transactions, and long-held locks degrade performance.

_Track worker ID in the job record:_ When a worker starts, it searches for jobs assigned to dead workers. This is expensive — every worker needs to know about inactive nodes and query against them.

Both approaches fight against the fundamental problem: the database isn’t designed for distributed work coordination.

**Why Polling from the Database Doesn’t Scale**

When workers poll the database for PENDING jobs, they issue similar queries simultaneously. To prevent two workers from picking the same job, each must use SELECT FOR UPDATE, locking rows during selection. This creates contention and becomes a bottleneck as worker count increases.

**Solution: Message Queue**

A message queue solves both problems:

1. _Work distribution:_ Workers pull messages independently. A message is invisible to other workers until the visibility timeout expires or the worker deletes it. No contention, no locking.
2. _Crash recovery:_ If a worker crashes, it never extends the visibility timeout or deletes the message. The message reappears automatically and another worker picks it up.

The trade-off is at-least-once delivery — a job may execute more than once if a worker crashes after completing the job but before deleting the message. This means jobs should be idempotent (safe to run multiple times) or include deduplication logic.

**Handling Job Failures**

When a job fails due to transient errors (network timeout, temporary unavailability), the worker can retry with exponential backoff. After a configured number of retries (e.g., 3 attempts), the job is moved to a Dead Letter Queue (DLQ) for manual inspection or alerting.

For permanent failures (invalid input, missing resources), immediate placement in the DLQ avoids wasting retry attempts.

This calls for a new component in our design. Following is the new proposed design

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*IgsJkBD2oDHeK4i9Gqer2A.png)

**Introducing CDC and Message Queue**

This calls for new components in our design. We want job submission to be consistent and durable, so the database must be the source of truth. However, workers need an efficient way to pick up jobs without polling the database directly.

One option is dual-write: the Job service writes to both the database and a message queue. This is problematic — if the database write succeeds but the queue write fails, the job is recorded but never executed. The reverse scenario (queue succeeds, database fails) means a job executes but has no record. Either inconsistency is unacceptable.

Instead, we introduce Change Data Capture (CDC). The Job service writes only to the database. CDC monitors the Postgres write-ahead log and publishes JobExecution changes to a message queue. Workers consume from the queue, execute jobs, and write status updates back to the database.

This approach:

- Guarantees consistency — if it’s in the database, it will reach the queue
- Decouples workers from the database for job pickup
- Leverages the queue’s visibility timeout for crash recovery

The trade-off is approximately 100ms of added latency between job submission and worker pickup — well within our ≤5s requirement.

Note: CDC captures only new JobExecution inserts (PENDING status). Status updates from workers go directly to the database and are not re-queued, avoiding feedback loops.

## Assuming job executes reasonably fast, the job processing should be low latency ≤5s.

This should be satisfied with our design above. We now only write to the job table with a primary key. That write should be fairly fast and with our end to end flow, we should be well with the latency requirement. We can easily scale to 15k/sec writes with a simple Job table. Partitioning the Job table based on jobType will help with both reads and writes. We can probably think about sharding if the our requirement goes beyond that but that shouldn’t be necessary at this point of time. We will need to have enough workers to poll from the message queue. To parallelize our reads, we can have cluster of workers based on a group of job types. This will also require matching message queues.

The total end-to-end latency is the sum of: **Fast API write + CDC lag (approx 100 ms) + MQ travel time + Worker pickup time.** Since the database write is fast and the queue operations are low-latency, the total time from submission to worker start is guaranteed to be well within the 5s target, primarily bottlenecked only by the initial database insert latency.

## System is scalable to execute 15000 jobs/second

If the system needs to process 15000 jobs/second and each job takes an average 1 min to complete, we need to have concurrent capacity of running those jobs. Theoretically, 15000*60 worker nodes to process jobs any given second but if our framework is efficiently and scalable, we can add more nodes as required. Getting these many nodes is very expensive so we should containerize our worker nodes. As we proposed above to have message queue per a group of jobs, if we keep long-running jobs as a separate queue, we can work on the shorter jobs much more efficiently.

## Idempotency

We have two different places where we need to work about idempotency: Job submission using API and reading/writing to/from message queue. For API level, the client can provide an idempotency key that could be a hash of the arguments to avoid duplication. The server can use an auxiliary **Idempotency Key Store (Redis)** to store key for a min to avoid any duplicate requests due to retries from the client. For message queue, the idempotency may be achieved by using database primary key that will reject any duplicates.

## Writing Cron-job task from worker

I had proposed that when a worker picks up the job, it will look at the cron schedule (if it exists) and add a new entry in the JobExecution table with the future schedule. This adds an overhead of database lookup to find the schedule but that may be avoided by denormalizing the table and also storing it. However, it does add a write to the table in the same transaction that updates the status of the fetched job. The downside of this approach is that it may submit a job for future and it may conflict with another running job that hasn’t finished. We can handle it by checking if there is another job running prior to starting a future run of that job. While it is possible to have a dedicated service that reads from job table and adds to JobExecution, we’d also need to worry about high availability of that service and the polling of that should avoid any misses for the next job schedule so it can be avoided. However, if we design a HA scheduler service, we can offload the job scheduling part to the service and a worker can simply poll for a job, execute and update the status. To design the HA scheduler service, we introduce another table called **JobSchedule** that has the jobId and nexRuntime with a BTREE index. Note that creating an index on the schedule doesn’t help in anyway so we are going to create an index on nextRuntime. The API can insert into both Job and JobSchedule table returning the jobId for tracking. For an immediate job, the API can insert directly into JobExecution table thus making it available to CDC. The Scheduler can poll the Jobschedule table and add the next runtime of the job to the JobExecution table allowing CDC to write it to the message queue.

> In the final design, to ensure high write throughput (15k/s), the Job Service performs a minimal write only to the **Job table**. The subsequent decision of inserting into JobSchedule(for recurring jobs) or JobExecution (for immediate jobs) is delegated to an **asynchronous worker that consumes the CDC stream**, eliminating the API’s high-latency transactional burden.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*EoUWKjxl7u7QhWNoVVNLRA.png)

## Summary: From Simple to Scalable

This design journey followed a systematic, two-phase approach:

1. **Phase 1: Functional Baseline (The Simple Solution):** We began with a basic, synchronous design where workers polled the database. This proved that the core functional requirements were met, but it immediately exposed critical bottlenecks in scalability and fault tolerance.
2. **Phase 2: Architectural Evolution (The Optimal Solution):** By strictly adhering to the non-functional requirements (NFRs), we identified the necessary trade-offs and introduced specialized components:

Our final architecture is a highly decoupled, durable, and scalable solution designed to meet the strict demands of **15,000 job submissions per second** while maintaining strict **Fault Tolerance** and **Read-After-Write Consistency** via the database-centric approach.

Ultimately, system design is about choosing the right compromises. Our main trade-off was accepting a small amount of **asynchronous latency** (the CDC lag) in exchange for massive gains in **write scalability** and **high availability**.

Thank you for exploring this design deep-dive. I welcome your thoughts and alternative approaches in the comments below.