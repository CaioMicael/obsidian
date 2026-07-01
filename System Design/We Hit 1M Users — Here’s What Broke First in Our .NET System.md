
## Introduction

Reaching one million users sounds like a success story. From the outside, it looks like growth, traction, and validation. From the engineering side, it feels different. It feels like dashboards turning red, database CPU rising, queues growing, logs becoming noisy, and small design decisions becoming production incidents.

Our .NET system did not fail all at once. It failed in layers. The API did not suddenly go down because of one big bug. Instead, the first problems appeared in places we had ignored when traffic was smaller. Queries that were “fast enough” became slow. Background jobs that worked fine with thousands of users became dangerous. Cache keys that looked simple started causing stale data. Logging became expensive. Authentication calls increased. Deployment became stressful.

This is one of the biggest lessons of scaling: systems usually break at the boundaries between assumptions and reality. At 10,000 users, many assumptions are invisible. At 100,000 users, they become warnings. At one million users, they become production problems.

Our application was built with ASP.NET Core, Entity Framework Core, SQL Server, Redis, background workers, and several external integrations. The architecture started as a clean monolith and slowly evolved into a modular system. We had good practices in place, but we also had shortcuts. Some shortcuts were harmless early on. Later, they became bottlenecks.

This article shares what broke first, why it broke, and how we fixed it. The goal is not to claim that every .NET system will fail in the same way. Every product has different traffic patterns and business rules. But many scaling problems are common: database pressure, inefficient queries, missing caching strategy, thread pool starvation, slow external dependencies, background job overload, logging cost, and weak observability.

If you are building a growing ASP.NET Core system, these lessons can help you prepare before the traffic arrives.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*dpww0q7V8ScJZEs0pHociA.png)

## 1. The Database Became the First Real Bottleneck

The first thing that broke was not ASP.NET Core. It was not Kestrel. It was not the load balancer. It was the database.

At lower traffic, our database looked healthy. Queries returned fast enough. Entity Framework Core made development productive. Our indexes were acceptable. We had a few slow queries, but they did not look dangerous. Then traffic grew, and the same database patterns became expensive.

The main issue was read pressure. Most users were not writing data. They were browsing dashboards, viewing profiles, loading product lists, checking notifications, and refreshing pages. These reads looked harmless individually, but together they created heavy load.

The first symptom was increased response time. Endpoints that usually responded in 100 milliseconds started taking 500 milliseconds, then one second, then more. SQL Server CPU increased. Connection pool usage increased. Some requests started timing out during peak hours.

When we investigated, we found several problems. Some endpoints loaded too much data. Some queries used `Include` chains that produced large joins. Some list endpoints did not use proper pagination. Some read-only queries were tracking entities unnecessarily. A few frequently used filters were missing indexes.

The painful part was that none of these issues looked terrible in isolation. The system did not have one obviously broken query. It had many slightly inefficient queries. At one million users, small inefficiencies became expensive.

The first fix was query hygiene. We added `AsNoTracking()` to read-only queries. We replaced heavy entity loading with projection DTOs. We added pagination. We reviewed indexes based on real query plans. We removed unnecessary `Include` calls and loaded only what each endpoint needed.

The second fix was separating hot reads from normal reads. Some endpoints were requested constantly. We cached them or moved them to optimized read models. This reduced direct database pressure.

The third fix was monitoring. We started tracking slow queries, database CPU, connection pool pressure, and endpoint-to-query relationships. Before this, we only knew the API was slow. After monitoring, we knew why.

The database did not fail because SQL Server was bad. It failed because our access patterns were not ready for the scale.

## Example Code

// Before: heavy query with tracking and unnecessary entity loading  
public async Task<List<Order>> GetRecentOrdersAsync(Guid customerId)  
{  
    return await _dbContext.Orders  
        .Include(x => x.Items)  
        .Include(x => x.Payment)  
        .Where(x => x.CustomerId == customerId)  
        .OrderByDescending(x => x.CreatedAt)  
        .ToListAsync();  
}  
  
// After: read-only projection with pagination  
public async Task<List<OrderSummaryDto>> GetRecentOrdersAsync(  
    Guid customerId,  
    int page,  
    int pageSize,  
    CancellationToken cancellationToken)  
{  
    return await _dbContext.Orders  
        .AsNoTracking()  
        .Where(x => x.CustomerId == customerId)  
        .OrderByDescending(x => x.CreatedAt)  
        .Skip((page - 1) * pageSize)  
        .Take(pageSize)  
        .Select(x => new OrderSummaryDto  
        {  
            Id = x.Id,  
            CreatedAt = x.CreatedAt,  
            TotalAmount = x.TotalAmount,  
            Status = x.Status  
        })  
        .ToListAsync(cancellationToken);  
}  
public class OrderSummaryDto  
{  
    public Guid Id { get; set; }  
    public DateTime CreatedAt { get; set; }  
    public decimal TotalAmount { get; set; }  
    public string Status { get; set; } = string.Empty;  
}

This change reduced memory usage, database work, and response time for one of our high-traffic endpoints.

## 2. Missing Pagination Started Hurting Everything

One of the simplest mistakes became one of the most expensive: some endpoints returned too much data.

In the early version of the system, list endpoints were designed for convenience. A customer might have 20 orders. A user might have 30 notifications. An admin screen might show a few hundred records. Returning all rows felt harmless. It made frontend development easier and reduced initial API complexity.

At one million users, this assumption failed.

Some users had thousands of records. Some admin queries returned huge datasets. Some mobile clients refreshed full lists repeatedly. A few endpoints sent large JSON responses that increased memory usage, database load, network bandwidth, and serialization time.

The problem was not only database performance. Large responses affected the whole request pipeline. ASP.NET Core had to allocate more memory. JSON serialization became slower. Clients took longer to parse responses. Mobile users on slow networks had a worse experience. Logs and tracing also became heavier because request duration increased.

The fix was straightforward but required discipline: every list endpoint needed pagination.

We introduced default page sizes and maximum page sizes. Clients could request a page size, but only up to a safe limit. ==For normal list endpoints, we used page-based pagination. For high-volume feeds and event streams, we moved toward cursor-based pagination.==

Page-based pagination is easy to understand. Clients request page 1, page 2, and so on. But for large datasets, `Skip` can become expensive because the database may still scan many rows. Cursor-based pagination is often better for large ordered data. Instead of page number, the client sends the last seen item ID or timestamp.

We also changed API contracts. Instead of returning only arrays, list endpoints returned metadata such as `hasNextPage`, `pageSize`, and sometimes `nextCursor`. This helped clients load data incrementally.

Another important change was frontend behavior. Some screens loaded everything because the API allowed it. Once we added pagination, frontend teams had to implement infinite scroll, “load more” buttons, and better filtering.

The lesson was simple: unlimited endpoints are production risks. Every list endpoint should have limits from day one, even if the dataset is small today.

## Example Code

[ApiController]  
[Route("api/notifications")]  
public class NotificationsController : ControllerBase  
{  
    private readonly AppDbContext _dbContext;  
  
    public NotificationsController(AppDbContext dbContext)  
    {  
        _dbContext = dbContext;  
    }  
    [HttpGet]  
    public async Task<IActionResult> GetNotifications(        int page = 1,  
        int pageSize = 20,  
        CancellationToken cancellationToken = default)  
    {  
        page = Math.Max(page, 1);  
        pageSize = Math.Clamp(pageSize, 1, 100);  
        var userId = User.FindFirst("sub")?.Value;  
        var query = _dbContext.Notifications  
            .AsNoTracking()  
            .Where(x => x.UserId == userId)  
            .OrderByDescending(x => x.CreatedAt);  
        var items = await query  
            .Skip((page - 1) * pageSize)  
            .Take(pageSize + 1)  
            .Select(x => new NotificationDto  
            {  
                Id = x.Id,  
                Title = x.Title,  
                CreatedAt = x.CreatedAt,  
                IsRead = x.IsRead  
            })  
            .ToListAsync(cancellationToken);  
        var hasNextPage = items.Count > pageSize;  
        return Ok(new  
        {  
            Page = page,  
            PageSize = pageSize,  
            HasNextPage = hasNextPage,  
            Items = items.Take(pageSize)  
        });  
    }  
}  
public class NotificationDto  
{  
    public Guid Id { get; set; }  
    public string Title { get; set; } = string.Empty;  
    public DateTime CreatedAt { get; set; }  
    public bool IsRead { get; set; }  
}

This endpoint protects the system with default and maximum page sizes.

## 3. Caching Helped, Then Created New Problems

After the database became overloaded, caching looked like the obvious solution. We added Redis caching to frequently requested endpoints. At first, the improvement was dramatic. Database load dropped. Response times improved. Expensive queries were executed less often.

But caching introduced new problems.

The first problem was cache invalidation. Some data changed more often than we expected. Users reported seeing old values. Admins updated content, but clients still saw cached responses. In some cases, cached data was acceptable for a few minutes. In other cases, stale data created confusion.

The second problem was inconsistent cache keys. Different parts of the code built keys differently. One service used `product:{id}`. Another used `products:{id}`. Some keys included tenant ID. Some forgot it. In a multi-tenant system, forgetting tenant ID in a cache key is dangerous because it can expose incorrect data.

The third problem was cache stampede. When a popular cache key expired, many requests tried to reload the same data at the same time. Instead of protecting the database, the cache created sudden spikes.

The fourth problem was over-caching. Some developers started caching data without clear rules. This made the system harder to reason about. We needed a strategy, not random cache usage.

We fixed this by defining cache categories. Static reference data could live longer. User-specific data had shorter expiration. Highly sensitive or rapidly changing data was not cached. Expensive read models used Redis with controlled invalidation. Local memory cache was used only for very short-lived hot data.

We also created a central cache key builder. This reduced key mistakes and made tenant-aware caching easier. We added cache metrics: hit rate, miss rate, Redis latency, and key expiration behavior.

For cache stampede, we used locking and short local memory caching in front of Redis for some hot keys. We also added random jitter to expiration times so many keys would not expire at the same moment.

Caching did not remove complexity. It moved complexity. Used carefully, it saved us. Used carelessly, it created bugs.

## Example Code

public static class CacheKeys  
{  
    public static string Product(Guid tenantId, Guid productId)  
    {  
        return $"tenant:{tenantId}:product:{productId}";  
    }  
  
    public static string ProductList(Guid tenantId, string category, int page, int pageSize)  
    {  
        return $"tenant:{tenantId}:products:{category}:page:{page}:size:{pageSize}";  
    }  
}  
public class ProductCacheService  
{  
    private readonly IDistributedCache _cache;  
    private readonly AppDbContext _dbContext;  
    public ProductCacheService(IDistributedCache cache, AppDbContext dbContext)  
    {  
        _cache = cache;  
        _dbContext = dbContext;  
    }  
    public async Task<ProductDto?> GetProductAsync(Guid tenantId, Guid productId)  
    {  
        var cacheKey = CacheKeys.Product(tenantId, productId);  
        var cached = await _cache.GetStringAsync(cacheKey);  
        if (!string.IsNullOrWhiteSpace(cached))  
        {  
            return JsonSerializer.Deserialize<ProductDto>(cached);  
        }  
        var product = await _dbContext.Products  
            .AsNoTracking()  
            .Where(x => x.TenantId == tenantId && x.Id == productId)  
            .Select(x => new ProductDto(x.Id, x.Name, x.Price))  
            .FirstOrDefaultAsync();  
        if (product != null)  
        {  
            await _cache.SetStringAsync(  
                cacheKey,  
                JsonSerializer.Serialize(product),  
                new DistributedCacheEntryOptions  
                {  
                    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10)  
                });  
        }  
        return product;  
    }  
}  
public record ProductDto(Guid Id, string Name, decimal Price);

A central key builder reduced cache bugs and made tenant isolation safer.

## 4. Background Jobs Became a Hidden Bottleneck

At smaller scale, background jobs felt invisible. They sent emails, generated reports, synced data, and processed events. They ran quietly, and we rarely thought about them.

At one million users, background jobs became one of the first hidden bottlenecks.

The problem started with volume. More users meant more emails, more notifications, more audit logs, more reports, more webhooks, and more data sync operations. Jobs that used to finish quickly started piling up. Queue length increased. Some jobs retried repeatedly. Failed jobs became harder to investigate.

The second problem was uncontrolled concurrency. Some workers processed too many jobs at the same time. This overloaded the database and external services. For example, sending many emails in parallel triggered provider limits. Processing too many report jobs increased CPU and memory usage.

The third problem was job design. Some jobs were too large. A single job might process thousands of records. If it failed at the end, it retried from the beginning. This wasted time and created duplicate work.

The fourth problem was idempotency. Some jobs were not safe to retry. A retry could send duplicate emails or call an external API twice. This was dangerous in production.

We fixed background processing in several steps. First, we separated critical and non-critical queues. Payment-related jobs had higher priority than analytics jobs. Reports no longer competed with emails. Second, we limited concurrency per job type. Third, we broke large jobs into smaller chunks. Fourth, we made retry behavior explicit.

We also added idempotency checks. Before sending an email, the job checked whether that email had already been sent. Before processing an event, the consumer checked whether the message ID had already been handled.

Monitoring was also critical. We created dashboards for queue length, processing time, retry count, failed jobs, and worker health. Before this, we only noticed background issues when users complained. After monitoring, we could react earlier.

The lesson was clear: background does not mean unimportant. Background jobs are production workflows. They need the same engineering care as APIs.

## Example Code

public class EmailJob  
{  
    private readonly AppDbContext _dbContext;  
    private readonly IEmailService _emailService;  
    private readonly ILogger<EmailJob> _logger;  
  
    public EmailJob(        AppDbContext dbContext,  
        IEmailService emailService,  
        ILogger<EmailJob> logger)  
    {  
        _dbContext = dbContext;  
        _emailService = emailService;  
        _logger = logger;  
    }  
    public async Task SendEmailAsync(Guid emailId)  
    {  
        var email = await _dbContext.PendingEmails.FindAsync(emailId);  
        if (email == null)  
        {  
            _logger.LogWarning("Email job skipped. Email {EmailId} not found", emailId);  
            return;  
        }  
        if (email.Status == EmailStatus.Sent)  
        {  
            _logger.LogInformation("Email {EmailId} already sent", emailId);  
            return;  
        }  
        try  
        {  
            await _emailService.SendAsync(email.To, email.Subject, email.Body);  
            email.Status = EmailStatus.Sent;  
            email.SentAt = DateTime.UtcNow;  
        }  
        catch (Exception ex)  
        {  
            email.RetryCount++;  
            email.LastError = ex.Message;  
            _logger.LogError(ex, "Email {EmailId} failed", emailId);  
            throw;  
        }  
        finally  
        {  
            await _dbContext.SaveChangesAsync();  
        }  
    }  
}  
public enum EmailStatus  
{  
    Pending,  
    Sent,  
    Failed  
}

This job is safer because it checks state before sending and records retry information.

## 5. External Services Slowed Down the Whole System

Another thing that broke early was our dependency on external services. We used external providers for email, payment, analytics, address validation, and file storage. These services were reliable most of the time, but at scale, “most of the time” was not enough.

The first issue was latency. Some external calls took longer during peak hours. If an API endpoint waited for those calls directly, response times increased. Users did not care that the delay came from another provider. To them, our application was slow.

The second issue was failure propagation. If an external service had a temporary outage, our endpoints started failing. This was bad design. A non-critical analytics call should not make a user-facing request fail.

The third issue was retry storms. When an external provider became slow, our system retried. But many requests retried at the same time. This increased load on both our system and the provider. Retrying without backoff made the problem worse.

The fourth issue was missing timeouts. Some HTTP clients waited too long. Long waits consumed resources and reduced throughput. In high-traffic systems, every slow dependency can become a thread pool and connection pool problem.

We fixed this by classifying external calls. Critical calls stayed in the request path only when necessary. Non-critical calls moved to background jobs or queues. Every HTTP client got a timeout. Retries used exponential backoff. Some dependencies got circuit breakers. When a dependency was down, the system failed gracefully instead of waiting forever.

We also introduced fallback behavior. If the recommendation service failed, the API returned popular items. If analytics failed, the request still succeeded and analytics was retried later. If email failed, the user registration still completed and the email job retried in the background.

Another important fix was using typed HttpClient through `IHttpClientFactory`. Before that, some services created HttpClient incorrectly or had inconsistent timeout settings.

External services are part of your system, even if you do not control them. At one million users, every dependency must have timeouts, retries, fallbacks, and monitoring.

## Example Code

builder.Services.AddHttpClient<PaymentProviderClient>(client =>  
{  
    client.BaseAddress = new Uri("https://payments.example.com");  
    client.Timeout = TimeSpan.FromSeconds(3);  
});  
  
public class PaymentProviderClient  
{  
    private readonly HttpClient _httpClient;  
    private readonly ILogger<PaymentProviderClient> _logger;  
    public PaymentProviderClient(HttpClient httpClient, ILogger<PaymentProviderClient> logger)  
    {  
        _httpClient = httpClient;  
        _logger = logger;  
    }  
    public async Task<PaymentResult> ChargeAsync(        PaymentRequest request,  
        CancellationToken cancellationToken)  
    {  
        try  
        {  
            var response = await _httpClient.PostAsJsonAsync(  
                "/api/charge",  
                request,  
                cancellationToken);  
            response.EnsureSuccessStatusCode();  
            var result = await response.Content  
                .ReadFromJsonAsync<PaymentResult>(cancellationToken);  
            return result!;  
        }  
        catch (TaskCanceledException ex)  
        {  
            _logger.LogError(ex, "Payment provider timeout");  
            throw;  
        }  
    }  
}  
public record PaymentRequest(Guid OrderId, decimal Amount);  
public record PaymentResult(string Status, string ProviderReference);

This example uses a typed HttpClient with a timeout. In production, retries and circuit breakers can be added around this client.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*d2q6zxPH080WCBZ3Hmx7ow.png)

## 6. Logging Became Expensive and Noisy

Logging is essential in production. But at one million users, logging became a performance and cost problem.

When traffic was smaller, we logged many things. Request details, response summaries, business events, debug information, external service calls, and background job steps. These logs helped us troubleshoot early issues. But as traffic grew, log volume exploded.

The first problem was cost. Log storage and ingestion became expensive. We were paying to store logs that nobody read. Some logs were useful. Many were noise.

The second problem was performance. Logging large objects and too many messages increased CPU usage and I/O pressure. In some hot paths, logs were created even when the log level was not needed. Serialization of log data became surprisingly expensive.

The third problem was signal-to-noise ratio. During incidents, we had too much data but not enough clarity. Important errors were buried inside thousands of low-value informational messages.

The fourth problem was sensitive data. As the system grew, the risk of logging tokens, emails, personal data, or request bodies increased. This became a security and compliance concern.

We fixed logging by introducing logging standards. Hot paths used structured logs with small payloads. Debug logs were disabled in production. Sensitive headers and fields were redacted. Request bodies were not logged by default. We added correlation IDs to connect logs across services.

We also moved from “log everything” to “log useful events.” For example, instead of logging every successful request in detail, we used metrics for request counts and durations. Logs were reserved for important business events, warnings, errors, and unusual behavior.

Sampling helped for high-volume logs. We did not need every repeated low-value event. Metrics and traces gave us better visibility with less noise.

The biggest lesson was that logs are not free. They consume money, storage, attention, and sometimes performance. Good logging is intentional.

## Example Code

public class CorrelationIdMiddleware  
{  
    private readonly RequestDelegate _next;  
  
    public CorrelationIdMiddleware(RequestDelegate next)  
    {  
        _next = next;  
    }  
    public async Task InvokeAsync(HttpContext context, ILogger<CorrelationIdMiddleware> logger)  
    {  
        const string headerName = "X-Correlation-Id";  
        var correlationId = context.Request.Headers.TryGetValue(headerName, out var value)  
            ? value.ToString()  
            : Guid.NewGuid().ToString();  
        context.Response.Headers[headerName] = correlationId;  
        using (logger.BeginScope(new Dictionary<string, object>  
        {  
            ["CorrelationId"] = correlationId  
        }))  
        {  
            await _next(context);  
        }  
    }  
}  
public static class LoggingExtensions  
{  
    public static string RedactEmail(string email)  
    {  
        var parts = email.Split('@');  
        if (parts.Length != 2) return "redacted";  
        return $"{parts[0][0]}***@{parts[1]}";  
    }  
}

Correlation IDs made debugging easier, while redaction reduced the risk of exposing sensitive data in logs.

## 7. Authentication and Authorization Became Hot Paths

Authentication and authorization worked well when traffic was moderate. At one million users, they became hot paths.

Every protected request needed authentication. Every important operation needed authorization. This meant token validation, claims transformation, permission checks, role checks, tenant validation, and sometimes database lookups happened constantly.

The first problem was expensive permission checks. Some endpoints checked permissions by querying the database on every request. This was correct but slow. As traffic grew, these repeated checks increased database load.

The second problem was large claims. Some tokens and cookies carried too much information. This increased request size and made authentication heavier. Large cookies were especially painful because browsers sent them with every request.

The third problem was stale permissions. Caching permissions improved performance, but then permission changes did not apply immediately. We needed a balance between speed and correctness.

The fourth problem was inconsistent authorization logic. Some checks lived in controllers. Some lived in services. Some lived in filters. This made security harder to review.

We fixed this by centralizing authorization policies. Common rules moved into ASP.NET Core authorization handlers. Permission lookups were cached with short expiration. Tenant-level access checks became reusable. Tokens were reduced to essential claims only.

For high-risk operations, we still checked the database. For low-risk repeated checks, short-lived cache was acceptable. We also introduced permission versioning. If a user’s permissions changed, the permission version changed, and cached permission data could be invalidated.

Another important improvement was separating authentication from authorization. JWT validation identified the user. Authorization handlers decided what the user could do. This made the system clearer.

Authentication and authorization are not just security features. At scale, they are performance-sensitive parts of the request pipeline.

## Example Code

public class PermissionRequirement : IAuthorizationRequirement  
{  
    public string Permission { get; }  
  
    public PermissionRequirement(string permission)  
    {  
        Permission = permission;  
    }  
}  
public class PermissionHandler : AuthorizationHandler<PermissionRequirement>  
{  
    private readonly IPermissionService _permissionService;  
    public PermissionHandler(IPermissionService permissionService)  
    {  
        _permissionService = permissionService;  
    }  
    protected override async Task HandleRequirementAsync(        AuthorizationHandlerContext context,  
        PermissionRequirement requirement)  
    {  
        var userId = context.User.FindFirst("sub")?.Value;  
        if (string.IsNullOrWhiteSpace(userId))  
        {  
            return;  
        }  
        var hasPermission = await _permissionService.HasPermissionAsync(  
            userId,  
            requirement.Permission);  
        if (hasPermission)  
        {  
            context.Succeed(requirement);  
        }  
    }  
}  
builder.Services.AddAuthorization(options =>  
{  
    options.AddPolicy("orders:read", policy =>  
        policy.Requirements.Add(new PermissionRequirement("orders:read")));  
});  
builder.Services.AddSingleton<IAuthorizationHandler, PermissionHandler>();

Centralized authorization policies made permission checks easier to maintain and optimize.

## 8. Deployments Became Riskier Than Code Changes

At one million users, deployment became a production problem by itself.

When traffic was smaller, deployment was simple. Build the application, deploy it, restart services, and check logs. If something went wrong, only a small number of users were affected. At larger scale, even a short bad deployment could impact thousands of active users.

The first issue was startup time. Some application instances took too long to become healthy. During deployment, traffic shifted to fewer instances, increasing load on the remaining ones. If new instances were not ready quickly, response times increased.

The second issue was database migrations. Some migrations locked tables or took longer than expected. A migration that was safe with small data became dangerous with large tables. Adding a column, changing an index, or updating many rows could block production traffic.

The third issue was backward compatibility. During rolling deployments, old and new versions of the application ran at the same time. If the new version expected a database change that the old version did not understand, errors happened.

The fourth issue was configuration changes. Feature flags, connection strings, queue names, and external service settings became just as risky as code.

We fixed deployment risk by improving release strategy. We moved toward zero-downtime deployments. Health checks became more accurate. Readiness checks verified that the app was ready to receive traffic. We separated schema migrations from application deployments when needed.

Database migrations became safer. Instead of destructive changes, we used expand-and-contract patterns. First, add new columns or tables. Then deploy code that uses them. Later, remove old columns after old code is gone. Large data backfills moved to background jobs.

Feature flags helped us release code without enabling features immediately. If something failed, we could turn off a feature without rolling back the whole deployment.

The lesson was that deployment is part of system design. At scale, how you release code matters as much as the code itself.

## Example Code

builder.Services.AddHealthChecks()  
    .AddSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")!)  
    .AddRedis(builder.Configuration.GetConnectionString("Redis")!);  
  
app.MapHealthChecks("/health/live", new HealthCheckOptions  
{  
    Predicate = _ => false  
});  
app.MapHealthChecks("/health/ready", new HealthCheckOptions  
{  
    Predicate = check => true  
});  
public class FeatureOptions  
{  
    public bool UseNewCheckoutFlow { get; set; }  
}  
builder.Services.Configure<FeatureOptions>(  
    builder.Configuration.GetSection("Features"));

Liveness and readiness checks helped deployment systems route traffic only to healthy and ready instances.

## 9. Observability Was Not Good Enough

Before one million users, our observability was acceptable. We had logs. We had some metrics. We had dashboards. But when production problems became more complex, acceptable was not enough.

The main issue was that we could see symptoms but not causes. We knew response time increased. But we did not always know whether the problem was the database, Redis, an external service, thread pool starvation, a specific endpoint, or background job load.

Another issue was missing correlation between systems. An API request might publish a message, trigger a worker, call an external provider, and update the database. Without distributed tracing or correlation IDs, following that flow was difficult.

We also lacked business metrics. Technical metrics told us CPU and memory. But they did not tell us how many orders were stuck, how many emails were delayed, how many payments were retrying, or how many users were affected.

At scale, observability had to become a product feature for engineers.

We improved observability in three layers: logs, metrics, and traces. Logs became structured and included correlation IDs. Metrics tracked request duration, error rates, queue length, cache hit rate, database timings, and external dependency latency. Traces showed request paths across services and background workers.

We also created alert rules based on user impact, not only infrastructure. For example, queue length alone was not always a problem. But queue length plus old message age meant users were waiting. Failed login spikes, payment failure increases, and high 429 rates became important signals.

Dashboards were organized by user journey. Instead of only showing server metrics, we had dashboards for registration, checkout, payment, notifications, and reporting.

Observability changed how we handled incidents. Instead of guessing, we could follow the evidence. This reduced time to detect and time to recover.

The biggest lesson was that you cannot scale what you cannot see.

## Example Code

public class DependencyTimingMiddleware  
{  
    private readonly RequestDelegate _next;  
    private readonly ILogger<DependencyTimingMiddleware> _logger;  
  
    public DependencyTimingMiddleware(        RequestDelegate next,  
        ILogger<DependencyTimingMiddleware> logger)  
    {  
        _next = next;  
        _logger = logger;  
    }  
    public async Task InvokeAsync(HttpContext context)  
    {  
        var stopwatch = Stopwatch.StartNew();  
        try  
        {  
            await _next(context);  
        }  
        finally  
        {  
            stopwatch.Stop();  
            _logger.LogInformation(  
                "HTTP {Method} {Path} responded {StatusCode} in {ElapsedMs} ms",  
                context.Request.Method,  
                context.Request.Path,  
                context.Response.StatusCode,  
                stopwatch.ElapsedMilliseconds);  
        }  
    }  
}

This middleware is simple, but structured request timing logs helped us connect slow endpoints to real production behavior.

## 10. The Architecture Needed Boundaries Before More Servers

When systems slow down, the first instinct is often to add more servers. Scaling horizontally helps, but it does not fix unclear architecture.

At one million users, we discovered that some modules were too tightly coupled. Orders knew too much about payments. Notifications depended on user internals. Reporting queried operational tables directly. Admin features reused customer-facing services in unsafe ways.

Adding more servers did not solve these problems. It sometimes made them worse because more application instances created more database connections, more cache traffic, and more background workers.

The real fix was boundaries.

We moved toward a modular architecture. Each business area owned its logic. Orders, payments, notifications, catalog, and reporting became clearer modules. We reduced direct cross-module database access. We introduced contracts between modules. Some communication became event-based.

This did not mean immediately moving to microservices. In fact, we avoided splitting too early. A distributed system with unclear boundaries would have been worse. First, we cleaned the monolith. Then we identified which modules truly needed independent scaling.

Reporting was one of the first areas we separated logically because it had different read patterns and heavy queries. Notifications also became more independent because it was naturally asynchronous. Core transactional flows stayed closer together until we understood the boundaries better.

We also improved ownership. Each module had clearer responsibilities, tests, and dashboards. This made incidents easier to assign and fix.

The lesson was important: scaling is not only infrastructure. It is also design. If every module depends on every other module, the system cannot scale cleanly.

Before adding microservices, add boundaries. Before adding servers, remove unnecessary coupling. Before adding complexity, understand the domain.

## Example Code

// Instead of letting modules access each other's internals directly,  
// expose clear contracts.  
  
public interface INotificationModule  
{  
    Task SendOrderConfirmationAsync(        Guid customerId,  
        Guid orderId,  
        CancellationToken cancellationToken);  
}  
public class NotificationModule : INotificationModule  
{  
    private readonly IEmailService _emailService;  
    private readonly IUserReadService _userReadService;  
    public NotificationModule(        IEmailService emailService,  
        IUserReadService userReadService)  
    {  
        _emailService = emailService;  
        _userReadService = userReadService;  
    }  
    public async Task SendOrderConfirmationAsync(        Guid customerId,  
        Guid orderId,  
        CancellationToken cancellationToken)  
    {  
        var user = await _userReadService.GetUserAsync(customerId, cancellationToken);  
        if (user == null)  
        {  
            return;  
        }  
        await _emailService.SendAsync(  
            user.Email,  
            "Order Confirmation",  
            $"Your order {orderId} has been received.");  
    }  
}

Clear module contracts reduced coupling and prepared the system for future service extraction.

## Conclusion

Hitting one million users did not break our .NET system in one dramatic moment. It revealed the weak points that were already there.

The database became the first major bottleneck. Missing pagination created large and expensive responses. Caching improved performance but introduced invalidation and consistency problems. Background jobs became hidden production workflows. External services needed timeouts and resilience. Logging became expensive. Authentication and authorization became hot paths. Deployments became riskier. Observability needed to improve. Architecture needed clearer boundaries.

The biggest lesson is that scale does not create every problem. Scale exposes problems.

ASP.NET Core and .NET are fully capable of handling large systems. But the framework cannot save you from inefficient queries, unclear boundaries, unsafe retries, missing monitoring, or poor deployment practices.

If your system is growing, prepare early. Add pagination before you need it. Measure database queries before they hurt. Cache intentionally. Design background jobs like production workflows. Add timeouts. Structure logs. Monitor business metrics. Use feature flags. Define module boundaries.

Scaling is not one big rewrite. It is a series of practical engineering decisions made before the system is under pressure.

One million users taught us that reliable systems are built through discipline, measurement, and clear ownership.