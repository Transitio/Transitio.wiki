# Transitio.Validation

A lightweight, fluent object-validation library for .NET.

[![NuGet](https://img.shields.io/nuget/v/Transitio.Validation)](https://www.nuget.org/packages/Transitio.Validation)

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Features](#features)
- [Dependencies](#dependencies)
- [Documentation](#documentation)
- [License](#license)
- [FAQ](#faq)

---

## Installation

```bash
dotnet add package Transitio.Validation
```

**Requirements:** .NET 8.0 or later (net8.0, net10.0).

---

## Quick Start

```csharp
public class UserValidator : AbstractValidator<User>
{
    public UserValidator()
    {
        RuleFor(u => u.Name).NotEmpty();
        RuleFor(u => u.Age).GreaterThan(0);
    }
}

var validator = new UserValidator();
ValidationResult result = validator.Validate(user);

if (!result.IsValid)
{
    foreach (var error in result.Errors)
        Console.WriteLine(error.ErrorMessage);
}
```

Using dependency injection? Register with `services.AddTransitioValidation(...)` to enable assembly scanning for validators.

---

## Features

- 🧩 Fluent rule definitions via `AbstractValidator<T>` and `RuleFor(...)`
- 📋 Built-in rule set for common validation scenarios (e.g. not-empty, range checks)
- 📦 `ValidationResult` with detailed error messages
- 💉 Dependency injection registration via `AddTransitioValidation`
- 🎯 Supports .NET 8 & .NET 10

---

## Dependencies

This package brings in:
- `Microsoft.Extensions.DependencyInjection.Abstractions` (>= 8.0.0)

It's fully standalone — no dependency on Transitio.Mapper or the other Transitio packages.

---

## Documentation

- [Object Validation](https://github.com/Transitio/Transitio/tree/main/docs/validation.md) — `AbstractValidator<T>`, `RuleFor`, built-in rules, `AddTransitioValidation`

See the [Changelog](https://github.com/Transitio/Transitio/blob/main/CHANGELOG.md) for full release history.

---

## License

Licensed under the [MIT License](https://github.com/Transitio/Transitio/blob/main/LICENSE.txt).

---

## FAQ

**Does this depend on Transitio.Mapper?**
No — Transitio.Validation is fully standalone and can be used independently of the rest of the Transitio family.

**What frameworks are supported?**
net8.0 and net10.0 (net9.0 is computed-compatible).

**Where do I report bugs or request features?**
Open an issue on the [GitHub repo](https://github.com/Transitio/Transitio/issues).

---

*Part of the Transitio family — lightweight, dependency-light .NET libraries: [[Transitio.Mapper]] · [[Transitio.Dependency]] · [[Transitio.Validation]] · [[Transitio.Mediator]].*
