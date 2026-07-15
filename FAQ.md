# FAQ

Common questions across the Transitio package family. For package-specific questions, check the FAQ section on each package's own page: [[Transitio.Mapper]] · [[Transitio.Dependency]] · [[Transitio.Validation]] · [[Transitio.Mediator]].

---

### What frameworks are supported?

All four packages target **.NET 8.0 and .NET 10.0** (net9.0 is computed-compatible).

### Do I need to install all four packages?

No. Each package is independent:

- **Transitio.Mapper** — standalone, no dependency on the others
- **Transitio.Dependency** — depends on Transitio.Mapper (pulled in automatically) and `Microsoft.Extensions.DependencyInjection`
- **Transitio.Validation** — standalone, only depends on `Microsoft.Extensions.DependencyInjection.Abstractions`
- **Transitio.Mediator** — standalone, only depends on `Microsoft.Extensions.DependencyInjection.Abstractions`

Install only what you need.

### What license are these under?

All packages are licensed under the **MIT License** as of version 1.1.0. Versions prior to 1.1.0 were released under a custom proprietary license — if you're on an older version, upgrading is recommended.

### Are older versions (1.0.x) still supported?

No — versions 1.0.0 through 1.0.4 (and similar early releases) are marked **deprecated** on NuGet. Upgrade to 1.1.0 or later for MIT licensing and the latest features.

### Where do I report bugs or request features?

Open an issue on the [GitHub repo](https://github.com/Transitio/Transitio/issues). Feedback directly shapes what ships next.

### How do I get started quickly?

See [[Getting-Started]] for a consolidated install and setup walkthrough across all four packages.

### What's planned for future releases?

See [[Roadmap]] for what's being considered next across the family.

### How can I contribute?

See [[Contributing]] for issue guidelines, PR process, and coding conventions.
