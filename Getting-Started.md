# Getting Started

This guide walks you through adding IntegratoR to an Azure Functions project and sending your first command to D365 Finance & Operations.

> **Prerequisites:**
> - .NET 10 SDK
> - An Azure Functions project (isolated worker model)
> - A D365 F&O environment with an Azure AD app registration that has OData access

## Install the Package

Add the `IntegratoR.Hosting` NuGet package to your Azure Functions project. It pulls in all framework layers as transitive dependencies:

```bash
dotnet add package IntegratoR.Hosting
```

## Configure Services

In your `Program.cs`, register IntegratoR with a single call:

```csharp
using System.Reflection;

var host = new HostBuilder()
    .ConfigureFunctionsWebApplication()
    .ConfigureServices((context, services) =>
    {
        services.AddIntegratoR(context.Configuration, builder =>
        {
            // Register your project's MediatR handlers and validators
            builder.AddConsumerHandlers(Assembly.GetExecutingAssembly());
        });
    })
    .Build();

host.Run();
```

`AddIntegratoR` registers the full pipeline: MediatR behaviours (logging, validation, caching), the OData HTTP client with Polly resilience policies, OAuth authentication, and all built-in D365 F&O handlers.

If you need to override settings programmatically:

```csharp
services.AddIntegratoR(context.Configuration, builder =>
{
    builder.AddConsumerHandlers(Assembly.GetExecutingAssembly());
    builder.ConfigureOData(o => o.Timeout = 180);
    builder.ConfigureFO(fo => fo.DimensionFormatName = "Default account");
});
```

## Add Configuration

Add an `ODataSettings` section to your `local.settings.json` (or app settings in Azure):

```json
{
  "ODataSettings": {
    "Url": "https://your-environment.operations.dynamics.com/data",
    "ClientId": "<your-app-id>",
    "ClientSecret": "<your-client-secret>",
    "TenantId": "<your-tenant-id>",
    "Resource": "https://your-environment.operations.dynamics.com"
  }
}
```

The framework reads `ODataSettings` and `FOSettings` sections automatically. See [Configure OData](Configure-OData) for the full settings reference.

## Send Your First Command

Inject `IMediator` into your Azure Function and send a command to create a journal header:

```csharp
// injected via constructor: IMediator mediator

var header = new LedgerJournalHeader
{
    DataAreaId = "ps",
    JournalName = "GenJrn",
    Description = "Integration test journal"
};

Result<LedgerJournalHeader> result = await mediator.Send(
    new CreateCommand<LedgerJournalHeader>(header),
    cancellationToken).ConfigureAwait(false);

if (result.IsSuccess)
{
    // JournalBatchNumber is server-generated and now populated
    string batchNumber = result.Value.JournalBatchNumber!;
}
else
{
    IntegrationError? error = result.GetError();
    logger.LogWarning("Create failed: {Code} - {Message}", error?.Code, error?.Message);
}
```

Every operation returns a `Result<T>` from FluentResults. You never need `try/catch` for business logic errors.

## What Just Happened

When you called `mediator.Send(...)`, the request passed through the MediatR pipeline in this order:

1. **LoggingBehaviour** logged the request type and measured execution time
2. **ValidationBehaviour** checked for any registered `FluentValidation` validators
3. **CachingBehaviour** checked the cache (skipped for commands)
4. **CreateCommandHandler** called `ODataService<T>.AddAsync`, which sent an HTTP POST to D365 F&O

The `ODataAuthenticationHandler` automatically acquired an OAuth token and injected it as a Bearer header. If the request failed transiently, Polly retried it with exponential backoff.

## When Things Go Wrong

**"No service for type IService<LedgerJournalHeader>"** - You forgot to call `AddIntegratoR()` or `AddODataClient()` in your DI setup.

**Result fails with a Validation error** - Check that the entity's required fields are populated. `LedgerJournalHeader` requires `DataAreaId`, `JournalName`, and `Description`.

**401 Unauthorized** - Verify your `ClientId`, `ClientSecret`, and `TenantId` in `ODataSettings`. Ensure the app registration has the right API permissions in Azure AD.

## See Also

- [Define Entities](Define-Entities) to create your own entity classes
- [Send Commands](Send-Commands) for update, delete, and batch operations
- [Handle Errors](Handle-Errors) for the full error handling guide
