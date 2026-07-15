# Getting Started

A consolidated walkthrough for installing and setting up any (or all) of the Transitio packages.

---

## 1. Pick your packages

Each package is independent — install only what you need.

```bash
dotnet add package Transitio.Mapper
dotnet add package Transitio.Dependency
dotnet add package Transitio.Validation
dotnet add package Transitio.Mediator
```

| Package | Use it for |
|---|---|
| **Transitio.Mapper** | Object-to-object mapping |
| **Transitio.Dependency** | Wiring Transitio.Mapper into `Microsoft.Extensions.DependencyInjection` |
| **Transitio.Validation** | Fluent object validation |
| **Transitio.Mediator** | In-process request/response, notifications, pipeline behaviors |

**Requirements:** .NET 8.0 or later (net8.0, net10.0) for all packages.

---

## 2. Mapping objects (Transitio.Mapper)

```csharp
using Transitio.Mapper;

var config = new TransitioMapperConfiguration(cfg =>
{
    cfg.CreateMap<User, UserDto>();
});

IMapper mapper = config.BuildMapper();
var dto = mapper.Map<UserDto>(user);
```

→ Full details: [[Transitio.Mapper]]

---

## 3. Wiring mapping into DI (Transitio.Dependency)

```csharp
services.AddTransitio(cfg =>
{
    cfg.CreateMap<User, UserDto>();
});
```

Then inject `IMapper` wherever you need it.

→ Full details: [[Transitio.Dependency]]

---

## 4. Validating objects (Transitio.Validation)

```csharp
public class UserValidator : AbstractValidator<User>
{
    public UserValidator()
    {
        RuleFor(u => u.Name).NotEmpty();
    }
}

var result = new UserValidator().Validate(user);
```

→ Full details: [[Transitio.Validation]]

---

## 5. Request/response and notifications (Transitio.Mediator)

```csharp
services.AddTransitioMediator(typeof(Program).Assembly);

var user = await mediator.Send(new GetUserQuery { UserId = 42 });
```

→ Full details: [[Transitio.Mediator]]

---

## Next Steps

- Browse the individual package pages for full API reference
- Check the [[Roadmap]] for what's planned next
- See [[FAQ]] for common questions
- Want to contribute? See [[Contributing]]
