# Transitio.Assertions

A lightweight, fluent assertion library for tests. Call `.Should()` on any value to start an assertion chain that reads like a sentence and fails with a clear, readable message.

[![NuGet](https://img.shields.io/nuget/v/Transitio.Assertions)](https://www.nuget.org/packages/Transitio.Assertions)

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Objects — Equality, Nullability, Type](#objects--equality-nullability-type)
- [Booleans](#booleans)
- [Strings](#strings)
- [Numbers](#numbers)
- [Dates, Durations and Other Comparables](#dates-durations-and-other-comparables)
- [Collections](#collections)
- [Exceptions](#exceptions)
- [Dependencies](#dependencies)
- [Documentation](#documentation)
- [License](#license)
- [FAQ](#faq)

---

## Installation

```bash
dotnet add package Transitio.Assertions
```

**Requirements:** .NET 8.0 or later (net8.0, net10.0).

It is standalone and dependency-free — it throws its own `AssertionException`, so it works under xUnit, NUnit, or MSTest without referencing any of them.

---

## Quick Start

```csharp
using Transitio.Assertions;

result.Should().Be(expected);
name.Should().NotBeNull().And.StartWith("Tra");
```

Every assertion returns an `AndConstraint<T>`, so you can chain with `.And`, and every method takes an optional `because` reason (with `string.Format` args) that is appended to the failure message:

```csharp
order.Total.Should().BeGreaterThan(0, "an order always has a positive total");
// AssertionException: Expected value to be greater than 0 because an order always has a positive total, but found ...
```

---

## Objects — Equality, Nullability, Type

```csharp
customer.Should().NotBeNull();
result.Should().Be(expected).And.NotBe(other);

response.Should().BeOfType<OkResult>();          // exact type
handler.Should().BeAssignableTo<IHandler>();     // implements / derives
cached.Should().BeSameAs(original);              // reference identity
```

`Be`/`NotBe` use the default equality (`object.Equals`), so records and structs compare by value.

---

## Booleans

```csharp
isActive.Should().BeTrue();
hasErrors.Should().BeFalse("the payload was valid");
```

---

## Strings

```csharp
slug.Should().Be("order-123").And.HaveLength(9);
message.Should().Contain("saved").And.StartWith("Order").And.EndWith("saved");
name.Should().NotBeNullOrWhiteSpace();
id.Should().Match("order-*");    // '*' = any run of characters, '?' = a single character
```

---

## Numbers

Numeric types (`int`, `uint`, `long`, `ulong`, `short`, `ushort`, `byte`, `sbyte`, `double`, `float`, `decimal`) get ordering, range, sign and tolerance assertions.

```csharp
age.Should().BeGreaterThan(0).And.BeLessThanOrEqualTo(120);
total.Should().BeInRange(1m, 100m);
balance.Should().BePositive();
delta.Should().BeNegative();
```

Never compare floating-point values with `Be` — use `BeApproximately` with a tolerance:

```csharp
(0.1 + 0.2).Should().BeApproximately(0.3, 1e-9);
average.Should().BeApproximately(4.2, 0.05);
```

---

## Dates, Durations and Other Comparables

`DateTime`, `DateTimeOffset`, `TimeSpan`, `char`, and any other `struct` that is `IComparable<T>` get the ordering and range assertions (sign and tolerance checks are numeric-only).

```csharp
createdAt.Should().BeGreaterThan(new DateTime(2026, 1, 1));
window.Should().BeInRange(TimeSpan.Zero, TimeSpan.FromHours(1));
grade.Should().BeGreaterThanOrEqualTo('B');
```

---

## Collections

The sequence is enumerated once, so lazy queries and single-pass iterators are safe to assert on.

```csharp
orders.Should().NotBeEmpty().And.HaveCount(3);
names.Should().Contain("Ada").And.Contain(n => n.StartsWith("Al"));
ages.Should().OnlyContain(a => a >= 0);
result.Should().ContainSingle();
result.Should().BeEquivalentTo(new[] { 3, 2, 1 });  // same elements, any order
```

---

## Exceptions

```csharp
Action act = () => service.Withdraw(-1);
act.Should().Throw<ArgumentException>()
    .WithMessage("*amount*")
    .Which.ParamName.Should().Be("amount");

act.Should().Throw<InvalidOperationException>()
    .WithInnerException<TimeoutException>();

Action ok = () => service.Ping();
ok.Should().NotThrow();
```

Async delegates are supported too:

```csharp
Func<Task> act = () => service.SaveAsync(null);
await act.Should().ThrowAsync<ArgumentNullException>();

Func<Task> ok = () => service.SaveAsync(entity);
await ok.Should().NotThrowAsync();
```

`Throw`/`ThrowAsync` return an `ExceptionAssertions<T>` whose `.Which` exposes the captured exception for further assertions.

---

## Dependencies

None. Transitio.Assertions is fully standalone — no dependency on Transitio.Mapper or the other Transitio packages, and no dependency on any test framework.

---

## Documentation

- [Assertions](https://github.com/Transitio/Transitio/blob/main/docs/assertions.md) — full reference (source for this page)
- [Getting Started](https://github.com/Transitio/Transitio/blob/main/docs/getting-started.md)

See the [Changelog](https://github.com/Transitio/Transitio/blob/main/CHANGELOG.md) for full release history.

---

## License

Licensed under the [MIT License](https://github.com/Transitio/Transitio/blob/main/LICENSE.txt).

---

## FAQ

**Does this depend on xUnit, NUnit, or MSTest?**
No — it throws its own `AssertionException` and works under any of them without referencing them.

**Does this depend on Transitio.Mapper?**
No — Transitio.Assertions is fully standalone.

**How do I compare floating-point numbers?**
Never use `Be` for `double`/`float` comparisons — use `BeApproximately` with an explicit tolerance instead.

**What frameworks are supported?**
net8.0 and net10.0 (net9.0 is computed-compatible).

**Where do I report bugs or request features?**
Open an issue on the [GitHub repo](https://github.com/Transitio/Transitio/issues).

---

*Part of the Transitio family — lightweight, dependency-light .NET libraries: [[Transitio.Mapper]] · [[Transitio.Dependency]] · [[Transitio.Validation]] · [[Transitio.Mediator]] · [[Transitio.Assertions]].*
