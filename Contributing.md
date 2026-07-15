# Contributing

Thanks for considering a contribution to Transitio! This page covers how to report issues, submit changes, and what to expect from the review process.

---

## Reporting Issues

- Search [existing issues](https://github.com/Transitio/Transitio/issues) first to avoid duplicates
- Include the package name and version (e.g. `Transitio.Mediator 1.1.0`)
- For bugs, include a minimal repro — a small code snippet is usually enough
- For feature requests, describe the use case, not just the desired API — it helps evaluate fit across the whole family

## Submitting Changes

1. Fork the repo and create a branch off `main`
2. Make your changes, keeping each package's scope isolated — avoid cross-package dependencies unless the change is specifically about integration (e.g. Transitio.Dependency)
3. Add or update tests covering the change
4. Update relevant docs under `/docs` if behavior or public API changed
5. Open a pull request against `main` with a clear description of what changed and why

## Coding Conventions

- Match existing code style within the package you're editing
- Public API changes should include XML doc comments
- Keep dependencies minimal — this is a core design principle across the family (Mapper, Validation, and Mediator are intentionally lightweight)
- Breaking changes should be called out explicitly in the PR description

## Package Scope

Each package has a specific, narrow purpose. When contributing, keep changes scoped to that purpose:

| Package | Scope |
|---|---|
| Transitio.Mapper | Object-to-object mapping only |
| Transitio.Dependency | DI integration for Transitio.Mapper only |
| Transitio.Validation | Fluent object validation only |
| Transitio.Mediator | In-process mediator (request/response, notifications, pipeline behaviors) only |

If a change doesn't fit cleanly into one of these, it's worth opening an issue to discuss scope before submitting a PR.

## Release Process

Releases follow semantic versioning. See the [Changelog](https://github.com/Transitio/Transitio/blob/main/CHANGELOG.md) for version history and what changed in each release.

## Questions

Not sure where to start? Open a [GitHub Discussion](https://github.com/Transitio/Transitio/discussions) or comment on an existing issue — happy to point you in the right direction.
