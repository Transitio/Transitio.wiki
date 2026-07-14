# Transitio.Mediator

A lightweight mediator pattern implementation for .NET — request/response dispatch, pub/sub notifications, pipeline behaviors, and assembly-scanning DI registration.

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Request/Response](#requestresponse)
- [Notifications (Pub/Sub)](#notifications-pubsub)
- [Pipeline Behaviors](#pipeline-behaviors)
- [DI Registration](#di-registration)
- [FAQ](#faq)

---

## Installation

```bash
dotnet add package Transitio.Mediator
```

Or via the Package Manager Console:

```powershell
Install-Package Transitio.Mediator
```

**Requirements:** .NET 6.0 or later.

---

## Quick Start

**1. Register the mediator in `Program.cs`:**

```csharp
services.AddTransitioMediator(typeof(Program).Assembly);
```

This scans the given assembly and automatically registers all request handlers, notification handlers, and pipeline behaviors it finds.

**2. Define a request:**

```csharp
public class GetUserQuery : IRequest<UserDto>
{
    public int UserId { get; set; }
}
```

**3. Define a handler:**

```csharp
public class GetUserHandler : IRequestHandler<GetUserQuery, UserDto>
{
    public async Task<UserDto> Handle(GetUserQuery request, CancellationToken cancellationToken)
    {
        // your logic here
        return new UserDto { Id = request.UserId, Name = "Sample" };
    }
}
```

**4. Dispatch it:**

```csharp
var user = await mediator.Send(new GetUserQuery { UserId = 42 });
```

---

## Request/Response

Requests implement `IRequest<TResponse>` for a typed response, or `IRequest` for no return value.

```csharp
// With a response
public class CreateOrderCommand : IRequest<int>
{
    public string ProductName { get; set; }
}

// Without a response
public class DeleteOrderCommand : IRequest
{
    public int OrderId { get; set; }
}
```

Each request type must have exactly one matching handler.

---

## Notifications (Pub/Sub)

Notifications implement `INotification` and can have **zero or more** handlers, all of which run when the notification is published.

```csharp
public class OrderCreatedNotification : INotification
{
    public int OrderId { get; set; }
}

public class SendConfirmationEmailHandler : INotificationHandler<OrderCreatedNotification>
{
    public Task Handle(OrderCreatedNotification notification, CancellationToken cancellationToken)
    {
        // send email
        return Task.CompletedTask;
    }
}

public class UpdateInventoryHandler : INotificationHandler<OrderCreatedNotification>
{
    public Task Handle(OrderCreatedNotification notification, CancellationToken cancellationToken)
    {
        // update stock
        return Task.CompletedTask;
    }
}
```

Publish it:

```csharp
await mediator.Publish(new OrderCreatedNotification { OrderId = 101 });
```

Both handlers above will run.

---

## Pipeline Behaviors

Behaviors wrap around request handling — useful for logging, validation, caching, or timing.

```csharp
public class LoggingBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
{
    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        Console.WriteLine($"Handling {typeof(TRequest).Name}");
        var response = await next();
        Console.WriteLine($"Handled {typeof(TRequest).Name}");
        return response;
    }
}
```

Behaviors are registered automatically during assembly scanning and run in registration order, wrapping the final handler call.

---

## DI Registration

`AddTransitioMediator` accepts one or more assemblies to scan:

```csharp
// Single assembly
services.AddTransitioMediator(typeof(Program).Assembly);

// Multiple assemblies
services.AddTransitioMediator(
    typeof(Program).Assembly,
    typeof(SomeOtherProject.Marker).Assembly
);
```

It registers:
- All `IRequestHandler<,>` and `IRequestHandler<>` implementations
- All `INotificationHandler<>` implementations
- All `IPipelineBehavior<,>` implementations
- The `IMediator` service itself

---

## FAQ

**Does it support streaming requests?**
Not in Phase 1. Being considered for a future release based on feedback.

**Can I use it alongside other DI containers?**
Currently targets `Microsoft.Extensions.DependencyInjection`. Other container support may be added later if there's demand.

**Where do I report bugs or request features?**
Open an issue on the [GitHub repo](https://github.com/MigrateIQ) — feedback directly shapes what ships next.

---

*Part of the Transitio family — lightweight, dependency-light .NET libraries: Mapper · Dependency · Validation · Mediator.*
