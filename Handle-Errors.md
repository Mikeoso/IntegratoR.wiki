# Handle Errors

IntegratoR uses FluentResults `Result<T>` for all return values. You never throw exceptions for business logic errors -- the result tells you what happened.

## Check a Result

```csharp
Result<LedgerJournalHeader> result = await mediator.Send(
    new CreateCommand<LedgerJournalHeader>(header),
    cancellationToken).ConfigureAwait(false);

if (result.IsSuccess)
{
    LedgerJournalHeader created = result.Value;
    logger.LogInformation("Created journal {BatchNumber}", created.JournalBatchNumber);
}
else
{
    IntegrationError? error = result.GetError();
    logger.LogWarning("Failed: [{Code}] {Message}", error?.Code, error?.Message);
}
```

`GetError()` is an extension method that returns the first `IntegrationError` from the result, or `null` if none exists. Use this consistently instead of manually searching `result.Errors`.

## Pattern Match with Match()

For a more functional style, use the `Match` extension methods:

```csharp
string message = result.Match(
    onSuccess: header => $"Created {header.JournalBatchNumber}",
    onFailure: error => $"Failed: {error.Code} - {error.Message}");
```

The non-generic overload works with `Result` (no value):

```csharp
string message = batchResult.Match(
    onSuccess: () => "Batch complete",
    onFailure: error => $"Batch failed: {error.Message}");
```

`Match` is exhaustive -- you must handle both cases. If the result has no `IntegrationError`, a fallback error with code `"Unknown"` is provided.

## IntegrationError

Every framework error is an `IntegrationError` with three properties:

```csharp
public class IntegrationError : FluentResults.Error
{
    public string Code { get; }        // Machine-readable code, e.g., "ODATA.CREATE_FAILED"
    public ErrorType Type { get; }     // Category for HTTP status mapping
    public Exception? Exception { get; } // Original exception, if any
}
```

## Error Types

The `ErrorType` enum categorises errors for HTTP status code mapping and log level selection:

| ErrorType | Meaning | Typical HTTP status |
|-----------|---------|-------------------|
| `Failure` | General failure (default) | 500 |
| `Validation` | Input validation failed | 400 |
| `NotFound` | Entity not found by key | 404 |
| `Conflict` | Duplicate or concurrency conflict | 409 |

Use the error type to decide how to respond in your Azure Function:

```csharp
return error?.Type switch
{
    ErrorType.Validation => new BadRequestObjectResult(error.Message),
    ErrorType.NotFound => new NotFoundResult(),
    ErrorType.Conflict => new ConflictObjectResult(error.Message),
    _ => new StatusCodeResult(500)
};
```

## Creating Errors

When building custom handlers, return errors using `Result.Fail()`:

```csharp
return Result.Fail(new IntegrationError(
    code: "JOURNAL.ALREADY_POSTED",
    message: "Cannot modify a posted journal",
    type: ErrorType.Conflict));
```

## When Exceptions Still Happen

The `Result` pattern covers business logic errors. True infrastructure exceptions (network timeouts, null references) still throw. The `LoggingBehaviour` catches unhandled exceptions in the pipeline, logs them as errors, and re-throws. Polly retry policies handle transient HTTP failures before they become exceptions.

## See Also

- [Send Commands](Send-Commands) for command result handling
- [Run Queries](Run-Queries) for query result handling
- [Configure OData](Configure-OData) for retry policies that prevent transient errors
