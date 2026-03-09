# Run Queries

Queries retrieve records from D365 F&O without modifying them. The framework provides two generic query types and an optional caching layer.

## Get a Record by Key

```csharp
// injected via constructor: IMediator mediator

Result<LedgerJournalHeader> result = await mediator.Send(
    new GetByKeyQuery<LedgerJournalHeader>(["ps", "000123"]),
    cancellationToken).ConfigureAwait(false);
```

The composite key array must match the order defined in `GetCompositeKey()`. For `LedgerJournalHeader`, that is `[DataAreaId, JournalBatchNumber]`.

## Filter Records

```csharp
Result<IEnumerable<LedgerJournalHeader>> result = await mediator.Send(
    new GetByFilterQuery<LedgerJournalHeader>(
        h => h.DataAreaId == "ps" && h.JournalName == "GenJrn"),
    cancellationToken).ConfigureAwait(false);

if (result.IsSuccess)
{
    foreach (LedgerJournalHeader header in result.Value)
    {
        // Process each matching journal
    }
}
```

The filter expression is translated to an OData `$filter` query parameter. Standard comparison operators and logical operators work. Complex LINQ expressions may not translate cleanly to OData -- stick to simple property comparisons.

## Cache Query Results

For data that changes infrequently (configuration, dimension formats, reference data), implement `ICacheableQuery<TResponse>` to cache results automatically:

```csharp
public record GetDimensionOrdersQuery(string DataAreaId, string FormatName)
    : ICacheableQuery<Result<DimensionFormat>>
{
    public string CacheKey => GenerateCacheKey();
    public TimeSpan? CacheDuration => TimeSpan.FromMinutes(30);

    public object[] GetCacheKeyValues() => [DataAreaId, FormatName];

    public string GenerateCacheKey()
        => $"DimensionOrders:[{string.Join(",", GetCacheKeyValues())}]";
}
```

The `CachingBehaviour` in the MediatR pipeline intercepts any query implementing `ICacheableQuery`:

1. Checks the cache for an entry matching `CacheKey`
2. If found, returns the cached response without calling the handler
3. If not found, calls the handler and caches a successful response for `CacheDuration`

Set `CacheDuration` to `null` to bypass caching for a specific query instance (useful when you need fresh data).

| Property | Purpose |
|----------|---------|
| `CacheKey` | Unique identifier for the cached entry (typically delegates to `GenerateCacheKey()`) |
| `CacheDuration` | How long to cache the response; `null` skips caching |
| `GetCacheKeyValues()` | The values that make this query unique (used to generate the key) |

Include every property that affects the result in `GetCacheKeyValues()`. If two queries with different filters produce the same cache key, one will return the other's stale result.

## How Queries Flow Through the Pipeline

1. **LoggingBehaviour** - Logs the query type and measures duration
2. **ValidationBehaviour** - Validates the query (e.g., composite key is not empty)
3. **CachingBehaviour** - Returns cached data if available (only for `ICacheableQuery`)
4. **Handler** - Calls `ODataService<T>` to fetch data from D365 F&O

## See Also

- [Define Entities](Define-Entities) for composite key structure
- [Handle Errors](Handle-Errors) to process query results
- [Configure OData](Configure-OData) for timeout and retry settings
