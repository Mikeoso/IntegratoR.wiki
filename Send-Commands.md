# Send Commands

Commands create, update, and delete records in D365 F&O via OData. The framework provides generic commands that work with any entity, so you rarely need custom handlers.

## Create a Record

```csharp
// injected via constructor: IMediator mediator

var header = new LedgerJournalHeader
{
    DataAreaId = "ps",
    JournalName = "GenJrn",
    Description = "Monthly accruals"
};

Result<LedgerJournalHeader> result = await mediator.Send(
    new CreateCommand<LedgerJournalHeader>(header),
    cancellationToken).ConfigureAwait(false);
```

The `CreateCommand<T>` sends a POST to the OData endpoint. Fields marked `[ODataField(IgnoreOnCreate = true)]` are automatically excluded from the payload. On success, `result.Value` contains the entity as returned by D365, including server-generated values like `JournalBatchNumber`.

## Update a Record

```csharp
header.Description = "Updated description";

Result<LedgerJournalHeader> result = await mediator.Send(
    new UpdateCommand<LedgerJournalHeader>(header),
    cancellationToken).ConfigureAwait(false);
```

The `UpdateCommand<T>` sends a PATCH request. Fields marked `[ODataField(IgnoreOnUpdate = true)]` are excluded. The entity must have its composite key populated so the framework can build the OData key segment.

## Delete a Record

```csharp
Result<LedgerJournalHeader> result = await mediator.Send(
    new DeleteCommand<LedgerJournalHeader>(header),
    cancellationToken).ConfigureAwait(false);
```

The `DeleteCommand<T>` sends a DELETE request using the entity's composite key.

## Batch Operations

For bulk operations, use batch commands. These process multiple entities in a single logical operation:

```csharp
var lines = new List<LedgerJournalLine>
{
    new() { DataAreaId = "ps", JournalBatchNumber = "000123", DebitAmount = 1000m, CreditAmount = 0m },
    new() { DataAreaId = "ps", JournalBatchNumber = "000123", DebitAmount = 0m, CreditAmount = 1000m }
};

Result result = await mediator.Send(
    new CreateBatchCommand<LedgerJournalLine>(lines),
    cancellationToken).ConfigureAwait(false);
```

Batch commands return a non-generic `Result` (no value on success). Available batch commands:

| Command | HTTP Method | Use case |
|---------|-------------|----------|
| `CreateBatchCommand<T>` | POST (per entity) | Insert multiple records |
| `UpdateBatchCommand<T>` | PATCH (per entity) | Update multiple records |
| `DeleteBatchCommand<T>` | DELETE (per entity) | Delete multiple records |

Each entity in the batch is processed individually. If one fails, the result captures the error but prior operations are not rolled back.

## How Commands Flow Through the Pipeline

Every command passes through the MediatR pipeline in this order:

1. **LoggingBehaviour** - Logs the command type and measures duration
2. **ValidationBehaviour** - Runs any registered `FluentValidation` validators; returns a `Validation` error if validation fails
3. **Handler** - Calls `ODataService<T>` to execute the OData operation

The caching behaviour only applies to queries, not commands.

## Custom Commands

When you need logic beyond what the generic handlers provide (e.g., logging entity-specific context, setting defaults, or chaining operations), create a custom command. The F&O layer includes entity-specific commands as examples:

```csharp
var command = new CreateLedgerJournalHeaderCommand<LedgerJournalHeader>(header);
Result<LedgerJournalHeader> result = await mediator.Send(command, cancellationToken)
    .ConfigureAwait(false);
```

These inherit from the generic commands but route to dedicated handlers that add entity-specific logging. For most use cases, the generic `CreateCommand<T>` is sufficient.

You can create your own custom commands by implementing `ICommand<TResponse>`:

```csharp
public record PostJournalCommand(string DataAreaId, string JournalBatchNumber)
    : ICommand<Result>;
```

Then write a handler that implements `IRequestHandler<PostJournalCommand, Result>`.

## See Also

- [Define Entities](Define-Entities) to understand `ODataFieldAttribute` and composite keys
- [Handle Errors](Handle-Errors) to process command results
- [Run Queries](Run-Queries) to retrieve records after creating them
