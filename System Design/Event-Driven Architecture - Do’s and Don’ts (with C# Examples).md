
vent-driven architecture (EDA) is one of those patterns that looks deceptively simple on a whiteboard but reveals its complexity in production. This tutorial walks you through the core patterns — pub/sub and the event bus — with real C# code, and covers the mistakes that trip up most mid-level engineers making the jump to EDA.

## What is event-driven architecture?

In a traditional request/response model, Service A calls Service B directly and waits for a response. In EDA, Service A publishes an event (“something happened”) and moves on. Any number of subscribers can react to that event independently, without A knowing or caring who they are.

This decoupling is the whole point — and the source of most of EDA’s gotchas.

## Core pattern 1: Pub/Sub

The publish/subscribe pattern has three roles:

- **Publisher** — emits an event when something meaningful happens
- **Event bus / broker** — routes events to the right subscribers
- **Subscriber** — reacts to events it cares about

Let’s build a simple in-process pub/sub system in C# before moving to a real broker.

## Step 1: Define your events

Events should be named in the past tense — they represent something that _already happened_.

// Events are plain records — immutable, serializable, self-describing  
public record OrderPlaced(    Guid OrderId,  
    Guid CustomerId,  
    decimal TotalAmount,  
    DateTime PlacedAt);

public record PaymentProcessed(  
    Guid OrderId,  
    Guid PaymentId,  
    decimal Amount,  
    DateTime ProcessedAt  
);

**Do:** Use past-tense names (`OrderPlaced`, not `PlaceOrder`). Events describe facts, not commands.

**Don’t:** Put business logic inside event classes. They are data containers only.

## Step 2: Build a simple in-process event bus

public interface IEventBus  
{  
    void Subscribe<TEvent>(Func<TEvent, Task> handler);  
    Task PublishAsync<TEvent>(TEvent @event);  
}

public class InMemoryEventBus : IEventBus  
{  
    private readonly Dictionary<Type, List<Func<object, Task>>> _handlers = new();    public void Subscribe<TEvent>(Func<TEvent, Task> handler)  
    {  
        var eventType = typeof(TEvent);        if (!_handlers.ContainsKey(eventType))  
            _handlers[eventType] = new List<Func<object, Task>>();        // Wrap the typed handler to fit our object-keyed dictionary  
        _handlers[eventType].Add(e => handler((TEvent)e));  
    }    public async Task PublishAsync<TEvent>(TEvent @event)  
    {  
        var eventType = typeof(TEvent);        if (!_handlers.TryGetValue(eventType, out var handlers))  
            return; // No subscribers — that's fine, not an error        // Run all handlers; collect exceptions rather than failing fast  
        var tasks = handlers.Select(h => h(@event!));  
        await Task.WhenAll(tasks);  
    }  
}

**Do:** Let publishing succeed even when there are zero subscribers. Missing subscribers should not crash the publisher.

**Don’t:** Use `Task.WhenAll` blindly in production without wrapping handlers in try/catch — one failing subscriber will surface as an exception to the publisher.

## Step 3: Wire up publishers and subscribers

// Publisher — the order service  
public class OrderService  
{  
    private readonly IEventBus _eventBus;

    public OrderService(IEventBus eventBus)  
    {  
        _eventBus = eventBus;  
    }    public async Task PlaceOrderAsync(Guid customerId, decimal total)  
    {  
        var orderId = Guid.NewGuid();        // ... persist the order to the database first ...        // Publish AFTER the database write succeeds  
        await _eventBus.PublishAsync(new OrderPlaced(  
            OrderId: orderId,  
            CustomerId: customerId,  
            TotalAmount: total,  
            PlacedAt: DateTime.UtcNow  
        ));  
    }  
}// Subscriber 1 — sends a confirmation email  
public class EmailNotificationHandler  
{  
    public async Task HandleAsync(OrderPlaced @event)  
    {  
        Console.WriteLine($"Sending confirmation email for order {@event.OrderId}");  
        await Task.Delay(50); // Simulate async email send  
    }  
}// Subscriber 2 — updates inventory  
public class InventoryHandler  
{  
    public async Task HandleAsync(OrderPlaced @event)  
    {  
        Console.WriteLine($"Reserving inventory for order {@event.OrderId}");  
        await Task.Delay(30);  
    }  
}// Registration (e.g. in Program.cs or a composition root)  
var bus = new InMemoryEventBus();  
var emailHandler = new EmailNotificationHandler();  
var inventoryHandler = new InventoryHandler();bus.Subscribe<OrderPlaced>(emailHandler.HandleAsync);  
bus.Subscribe<OrderPlaced>(inventoryHandler.HandleAsync);var orderService = new OrderService(bus);  
await orderService.PlaceOrderAsync(Guid.NewGuid(), 149.99m);

**Do:** Publish events _after_ the state change is persisted. If you publish before saving and the save fails, subscribers react to a lie.

**Don’t:** Subscribe the same handler twice. There is no built-in deduplication in this naive bus.

## Core pattern 2: The event bus with DI (production-ready approach)

The inline lambda registrations above don’t scale. In a real ASP.NET Core app, use an interface-based handler pattern with dependency injection.

## Step 1: Define a handler interface

public interface IEventHandler<TEvent>  
{  
    Task HandleAsync(TEvent @event, CancellationToken cancellationToken = default);  
}

## Step 2: Implement handlers as injected services

public class SendOrderConfirmationEmail : IEventHandler<OrderPlaced>  
{  
    private readonly IEmailService _emailService;  
    private readonly ILogger<SendOrderConfirmationEmail> _logger;

    public SendOrderConfirmationEmail(IEmailService emailService,  
        ILogger<SendOrderConfirmationEmail> logger)  
    {  
        _emailService = emailService;  
        _logger = logger;  
    }    public async Task HandleAsync(OrderPlaced @event, CancellationToken cancellationToken = default)  
    {  
        try  
        {  
            await _emailService.SendAsync(@event.CustomerId, @event.OrderId, cancellationToken);  
        }  
        catch (Exception ex)  
        {  
            // Log and swallow — don't let email failure affect other handlers  
            _logger.LogError(ex, "Failed to send confirmation for order {OrderId}", @event.OrderId);  
        }  
    }  
}

**Do:** Handle exceptions _inside_ the handler. A subscriber failure should not cascade to other subscribers or to the publisher.

**Don’t:** Throw unhandled exceptions out of a subscriber and expect the bus to deal with them.

## Step 3: Build a DI-aware event bus

public class EventBus : IEventBus  
{  
    private readonly IServiceProvider _serviceProvider;

    public EventBus(IServiceProvider serviceProvider)  
    {  
        _serviceProvider = serviceProvider;  
    }    public async Task PublishAsync<TEvent>(TEvent @event, CancellationToken cancellationToken = default)  
    {  
        // Resolve all registered handlers for this event type  
        using var scope = _serviceProvider.CreateScope();  
        var handlers = scope.ServiceProvider  
            .GetServices<IEventHandler<TEvent>>();        var tasks = handlers.Select(h => h.HandleAsync(@event, cancellationToken));  
        await Task.WhenAll(tasks);  
    }  
}

## Step 4: Register everything in Program.cs

builder.Services.AddScoped<IEventBus, EventBus>();

// Register all handlers — you can automate this with reflection  
builder.Services.AddScoped<IEventHandler<OrderPlaced>, SendOrderConfirmationEmail>();  
builder.Services.AddScoped<IEventHandler<OrderPlaced>, ReserveInventoryHandler>();  
builder.Services.AddScoped<IEventHandler<PaymentProcessed>, FulfillOrderHandler>();

## The critical dos and don’ts

## Do: Keep events small and focused

// Good — lean event, just the facts  
public record OrderPlaced(Guid OrderId, Guid CustomerId, decimal TotalAmount, DateTime PlacedAt);

// Bad — event as a dumping ground  
public record OrderPlaced(  
    Guid OrderId,  
    string CustomerEmail,     // Subscriber's concern, not publisher's  
    string ShippingAddress,   // Fetch this yourself if you need it  
    List<OrderLineItem> Lines, // Exposes internal domain model  
    decimal TotalAmount,  
    DateTime PlacedAt,  
    string PromoCode          // Leaks business detail  
);

Subscribers that need extra data should fetch it themselves using the IDs in the event. This is the “thin event / fat handler” principle.

## Don’t: Use events as commands

// Bad — this is a command disguised as an event  
public record SendWelcomeEmail(Guid CustomerId); // Imperative, not past tense

// Good — this is a true event  
public record CustomerRegistered(Guid CustomerId, DateTime RegisteredAt);

Commands say “do this.” Events say “this happened.” The distinction matters because events can have multiple subscribers; commands are addressed to one recipient.

## Do: Version your events from day one

When you add a field to `OrderPlaced`, existing subscribers deserializing old event payloads will break. Plan for this early.

// V1  
public record OrderPlaced(Guid OrderId, Guid CustomerId, decimal TotalAmount, DateTime PlacedAt);

// V2 — new optional field with a default so V1 consumers don't break  
public record OrderPlaced(  
    Guid OrderId,  
    Guid CustomerId,  
    decimal TotalAmount,  
    DateTime PlacedAt,  
    string? CurrencyCode = "INR"  // Optional with default — backwards compatible  
);

**Never** remove or rename fields in an existing event type. Add new event types instead (e.g. `OrderPlacedV2`) and publish both during a transition period.

## Don’t: Put long-running work inside a synchronous handler

// Bad — blocks the event bus while generating a 10-page PDF report  
public async Task HandleAsync(OrderPlaced @event, CancellationToken ct)  
{  
    var pdf = await _reportService.GenerateFullOrderReportAsync(@event.OrderId); // 3 seconds  
    await _storageService.SaveAsync(pdf);  
}

// Good — offload to a background queue  
public async Task HandleAsync(OrderPlaced @event, CancellationToken ct)  
{  
    await _backgroundQueue.EnqueueAsync(new GenerateOrderReportJob(@event.OrderId));  
}

## Do: Make handlers idempotent

In distributed EDA with a real message broker (RabbitMQ, Kafka, Azure Service Bus), events _will_ be delivered more than once. Design handlers to tolerate duplicate delivery.

public class ReserveInventoryHandler : IEventHandler<OrderPlaced>  
{  
    private readonly IInventoryRepository _inventory;

    public async Task HandleAsync(OrderPlaced @event, CancellationToken ct)  
    {  
        // Idempotency check — if already reserved for this order, skip  
        var alreadyReserved = await _inventory.IsReservedForOrderAsync(@event.OrderId, ct);  
        if (alreadyReserved)  
        {  
            return; // Safe to ignore duplicate  
        }        await _inventory.ReserveAsync(@event.OrderId, ct);  
    }  
}

## Don’t: Create event chains without thinking

It’s tempting to let events trigger more events in a daisy chain:

OrderPlaced → PaymentInitiated → PaymentProcessed → InventoryReserved → ShipmentScheduled

Each step is fine in isolation, but the chain becomes a distributed transaction in disguise. If `InventoryReserved` fails, what happens to the already-processed payment? You now need compensating events (saga pattern) — which is a separate and significant complexity investment.

**Do:** Model long workflows as explicit sagas or process managers from the start if they span multiple steps and must be consistent.

## Quick reference: dos and don’ts at a glance

Do Don’t Event naming Past tense (`OrderPlaced`) Imperative (`PlaceOrder`) Event size Carry only IDs and key facts Embed full domain objects Publishing After the state is persisted Before the database write Handler errors Catch and log inside the handler Let exceptions escape to the bus Duplicate delivery Write idempotent handlers Assume events arrive exactly once Long-running work Enqueue to a background job Block the handler synchronously Schema changes Add optional fields / new event types Remove or rename existing fields Commands vs events Keep them separate Use events to drive single-recipient commands

## What’s next

This tutorial covered in-process pub/sub and a DI-aware event bus — the foundation. Once you’re comfortable here, the natural next steps are:

- **Adding a real message broker** (RabbitMQ with MassTransit, or Azure Service Bus) to get durability, cross-service delivery, and dead letter queues
- **Implementing the outbox pattern** to guarantee that events are published if and only if the database transaction commits
- **The saga/choreography pattern** for long-running, multi-step workflows that need to handle failures gracefully

Each of those builds directly on what you’ve learned here.