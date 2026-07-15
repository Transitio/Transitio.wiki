# Transitio.Mapper

A lightweight, high-performance object mapping framework for .NET, with support for profiles, nested mapping, and dependency injection.

[![NuGet](https://img.shields.io/nuget/v/Transitio.Mapper)](https://www.nuget.org/packages/Transitio.Mapper)

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Features](#features)
- [Documentation](#documentation)
- [License](#license)
- [FAQ](#faq)

---

## Installation

```bash
dotnet add package Transitio.Mapper
```

**Requirements:** .NET 8.0 or later (net8.0, net10.0). No external dependencies.

---

## Quick Start

```csharp
using Transitio.Mapper;

public class User { public string Name { get; set; } = ""; public int Age { get; set; } }
public class UserDto { public string Name { get; set; } = ""; public int Age { get; set; } }

var config = new TransitioMapperConfiguration(cfg =>
{
    cfg.CreateMap<User, UserDto>();
});

IMapper mapper = config.BuildMapper();

var dto = mapper.Map<UserDto>(new User { Name = "Hitesh", Age = 30 });
// dto.Name == "Hitesh", dto.Age == 30
```

---

## Features

- ⚡ Expression-based, high-performance mapping
- 🧩 Profiles for modular configuration
- 🔗 Nested object mapping (including nested collection properties)
- 📦 Collection mapping (List → List, IEnumerable → array, IEnumerable → interface)
- 🧵 Thread-safe — a single mapper instance can be shared as a singleton
- 🔧 Custom member mapping (`ForMember(...).MapFrom(...)`), Ignore (`ForMember(...).Ignore()`), Conditional mapping (`ForMember(...).Condition(...)`), Reverse mapping (`ReverseMap()`)
- 🔁 Full object transformation with `ConvertUsing(...)` (type / instance / delegate) and context-aware mapping via `IMappingContext`
- 🧬 Inheritance & reuse with `Include` / `IncludeBase`
- 🧪 Null-value handling (`SetIgnoreNullValues(true)`) and configuration validation (`AssertConfigurationIsValid()`)
- 📦 Dependency injection: assembly scanning, configurable lifetimes (scoped converters), fail-fast validation, keyed mappers
- 🎯 Supports .NET 8 & .NET 10

---

## Documentation

- [Getting Started](https://github.com/Transitio/Transitio/tree/main/docs/getting-started.md) — install, first map, mapping rules
- [Core Mapping Features](https://github.com/Transitio/Transitio/tree/main/docs/mapping-features.md) — `ForMember`, `Ignore`, `Condition`, `ReverseMap`, nested & collection mapping, null handling, validation
- [Full Object Transformation](https://github.com/Transitio/Transitio/tree/main/docs/converters.md) — `ConvertUsing` (type / instance / delegate) and `IMappingContext`
- [Inheritance & Reusability](https://github.com/Transitio/Transitio/tree/main/docs/inheritance.md) — `Include` / `IncludeBase`
- [Dependency Injection](https://github.com/Transitio/Transitio/tree/main/docs/dependency-injection.md) — `AddTransitio`, assembly scanning, lifetimes, validation, keyed mappers
- A runnable end-to-end demo lives in [`samples/BasicSample`](https://github.com/Transitio/Transitio/tree/main/samples/BasicSample)

See the [Changelog](https://github.com/Transitio/Transitio/blob/main/CHANGELOG.md) for full release history.

---

## License

Licensed under the [MIT License](https://github.com/Transitio/Transitio/blob/main/LICENSE.txt).

> Note: versions prior to 1.1.0 were released under a custom proprietary license. As of 1.1.0, the package is MIT licensed.

---

## FAQ

**What frameworks are supported?**
net8.0 and net10.0 (net9.0 is computed-compatible). No external package dependencies.

**Is the mapper thread-safe?**
Yes — a single configured mapper instance can be safely shared as a singleton.

**Where do I report bugs or request features?**
Open an issue on the [GitHub repo](https://github.com/Transitio/Transitio/issues).

**Older versions (1.0.x) — should I upgrade?**
Yes — versions 1.0.0 through 1.0.4 are marked deprecated on NuGet as no longer maintained. Upgrade to 1.1.0 or later.

---

*Part of the Transitio family — lightweight, dependency-light .NET libraries: [[Transitio.Mapper]] · [[Transitio.Dependency]] · [[Transitio.Validation]] · [[Transitio.Mediator]].*
