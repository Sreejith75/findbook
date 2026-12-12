# FindBook

FindBook is an early-stage .NET 10 project built on **Clean Architecture** and **Domain-Driven Design**, orchestrated with **.NET Aspire**.

> Work in progress: the solution structure, infrastructure and test setup are in place, and the book domain is being built on top of them.

## Solution structure

| Project | Responsibility |
|:--|:--|
| `FindBook.Core` | Domain model: aggregates, value objects, domain events, specifications |
| `FindBook.UseCases` | Application layer: commands, queries and handlers |
| `FindBook.Infrastructure` | EF Core persistence, repositories, email and other external services |
| `FindBook.Web` | API endpoints |
| `FindBook.AspireHost` | .NET Aspire host that runs the app and its dependencies |
| `FindBook.ServiceDefaults` | Shared Aspire defaults: health checks, telemetry, resilience |

Tests live in `tests/`: unit, integration (with Testcontainers), functional and Aspire tests.

## Run it

```bash
dotnet run --project src/FindBook.AspireHost
```

## Run the tests

```bash
dotnet test
```

See `PARALLEL_TEST_EXECUTION.md` and `TESTCONTAINERS_IMPLEMENTATION.md` for test setup details.

## Credits

Scaffolded from Steve Smith's [Clean Architecture template](https://github.com/ardalis/CleanArchitecture) (MIT licensed, see `LICENSE`).
