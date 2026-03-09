# Write Tests

IntegratoR includes a `TestKit` package with custom Result assertions, fakes, and builders to reduce test boilerplate. Tests use xUnit v3, FluentAssertions, and NSubstitute.

## Assert on Results

The TestKit extends FluentAssertions with `Result`-aware assertions:

```csharp
using IntegratoR.TestKit.Assertions;

// Assert success
result.Should().BeSuccessful();

// Assert failure
result.Should().BeFailed();

// Assert a specific error code
result.Should().HaveErrorCode("ODATA.NOT_FOUND");

// Assert a specific error type
result.Should().HaveErrorType(ErrorType.Validation);

// Assert success with a specific value (generic Result<T> only)
result.Should().HaveValue(expectedEntity);
```

These assertions produce clear failure messages. For example, `BeSuccessful()` on a failed result shows: `"Expected result to be successful, but it failed with: <error messages>"`.

## Use Fakes

### FakeCacheService

An in-memory `ICacheService` implementation for testing caching behaviour:

```csharp
var cache = new FakeCacheService();

// Act: run code that caches data
await handler.Handle(query, cancellationToken);

// Assert: verify something was cached
cache.Contains("DimensionOrders:[ps,Default account]").Should().BeTrue();
cache.Count.Should().Be(1);

// Reset between tests
cache.Clear();
```

### FakeHttpMessageHandler

A mock HTTP handler for testing OData client behaviour without hitting D365:

```csharp
var handler = new FakeHttpMessageHandler(
    new HttpResponseMessage(HttpStatusCode.OK)
    {
        Content = new StringContent("{\"value\": []}")
    });

var httpClient = new HttpClient(handler);
```

## Build Test Entities

The `TestEntityBuilder` creates `TestEntity` instances with sensible defaults:

```csharp
TestEntity entity = new TestEntityBuilder()
    .Default()
    .WithName("Custom Name")
    .WithPartitionKey("partition-1")
    .Build();
```

`Default()` populates all properties with reasonable values. Override only what matters for your test.

## Test Entities

The TestKit provides three entity types for different scenarios:

| Entity | Purpose |
|--------|---------|
| `TestEntity` | Standard entity with `Id`, `PartitionKey`, `Name`, `Description` |
| `TestEntityWithODataAttributes` | Entity with `ODataFieldAttribute` annotations for serialization tests |
| `TestSingleKeyEntity` | Entity with a single key (not composite) for simple key tests |

Use `TestEntityWithODataAttributes` when testing that `ODataService<T>` correctly strips fields on create or update. Use `TestSingleKeyEntity` to verify key handling works for entities that don't use D365-style composite keys.

## Project Structure

Test projects mirror the source project structure:

```
tests/
  IntegratoR.Abstractions.Tests/
  IntegratoR.Application.Tests/
  IntegratoR.OData.Tests/
  IntegratoR.OData.FO.Tests/
  IntegratoR.Hosting.Tests/
  IntegratoR.TestKit/            # Shared test infrastructure
```

Reference `IntegratoR.TestKit` from any test project to use assertions, fakes, and builders.

## Run Tests

```bash
dotnet test                                    # All tests
dotnet test tests/IntegratoR.OData.Tests       # One project
dotnet test --filter "FullyQualifiedName~ClassName.MethodName"  # Single test
```

## See Also

- [Handle Errors](Handle-Errors) for the `IntegrationError` and `ErrorType` types used in assertions
- [Define Entities](Define-Entities) for `ODataFieldAttribute` tested via `TestEntityWithODataAttributes`
