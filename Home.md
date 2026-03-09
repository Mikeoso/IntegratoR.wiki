# IntegratoR

IntegratoR is a .NET framework for building integrations with Microsoft Dynamics 365 Finance & Operations via OData. It runs on Azure Functions and handles authentication, serialization, resilience, and error handling so you can focus on business logic.

## Quick Start

Register all framework services with a single call:

```csharp
services.AddIntegratoR(configuration);
```

This registers the CQRS pipeline, OData client, authentication, Polly resilience policies, and D365 F&O handlers. See [Getting Started](Getting-Started) for the full setup walkthrough.

## Guides

| Guide | What you will learn |
|-------|-------------------|
| [Getting Started](Getting-Started) | Install packages, configure services, send your first command |
| [Define Entities](Define-Entities) | Create entity classes that map to D365 data entities |
| [Send Commands](Send-Commands) | Create, update, and delete records via MediatR commands |
| [Run Queries](Run-Queries) | Retrieve records by key or filter, with optional caching |
| [Handle Errors](Handle-Errors) | Use `Result<T>` and pattern matching instead of exceptions |
| [Configure OData](Configure-OData) | Set up authentication, timeouts, retry and circuit breaker policies |
| [Work with Dimensions](Work-with-Dimensions) | Build D365 financial dimension strings |
| [Write Tests](Write-Tests) | Use TestKit assertions, fakes, and builders |

Start with [Getting Started](Getting-Started), then follow the guides in table order -- each builds on concepts from earlier pages.

## See Also

- [CLAUDE.md](https://github.com/Mikeoso/IntegratoR/blob/main/CLAUDE.md) for architecture overview and CLI commands
