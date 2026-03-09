# Work with Dimensions

D365 F&O financial dimensions are encoded as delimited strings like `"BU01--CC002"`. The `FinancialDimensionBuilder` constructs these strings in the correct segment order.

## Build a Dimension String

```csharp
var format = new DimensionFormat
{
    Delimiter = "-",
    Segments = new List<string> { "BusinessUnit", "Department", "CostCenter" }
};

var builder = new FinancialDimensionBuilder();
string displayValue = builder
    .Initialize(format)
    .Add("CostCenter", "CC002")
    .Add("BusinessUnit", "BU01")
    .Build();

// Result: "BU01--CC002"
```

The order you call `Add()` does not matter. The builder sorts values into the segment order defined by the `DimensionFormat`. The missing `Department` segment produces an empty placeholder between the delimiters.

## How It Works

The `DimensionFormat` defines two things:

- **`Delimiter`** - The character(s) separating dimension values (typically `"-"`)
- **`Segments`** - The ordered list of dimension names as configured in D365 F&O

When you call `Build()`, the builder iterates through segments in order. For each segment, it outputs either the value you added or an empty string. The result is joined with the delimiter.

| Segment | Value | Output part |
|---------|-------|-------------|
| BusinessUnit | `"BU01"` | `BU01` |
| Department | *(not added)* | *(empty)* |
| CostCenter | `"CC002"` | `CC002` |

Joined with `"-"`: `"BU01--CC002"`.

This format is required by D365 F&O -- you cannot skip segments or change their order. The double delimiter `--` tells F&O that the middle segment is intentionally blank.

## Get the Dimension Format from D365

The segment order and delimiter are configured in D365 F&O. Use the `GetDimensionOrdersQuery` to retrieve them:

```csharp
// injected via constructor: IMediator mediator

Result<DimensionFormat> result = await mediator.Send(
    new GetDimensionOrdersQuery("Default account", DimensionHierarchyType.Focus),
    cancellationToken).ConfigureAwait(false);

if (result.IsSuccess)
{
    DimensionFormat format = result.Value;
    // Use format with FinancialDimensionBuilder
}
```

The first parameter is the dimension format name (matching the setup in D365 F&O), and the second is a `DimensionHierarchyType` enum value. This query implements `ICacheableQuery` with a 15-minute cache duration, so repeated calls return cached results.

## Reuse the Builder

Call `Clear()` or `Initialize()` with a new format to reset the builder:

```csharp
builder.Clear();

// Or reinitialize with the same or different format
string anotherValue = builder
    .Initialize(format)
    .Add("Department", "SALES")
    .Build();
// Result: "-SALES-"
```

## Configure FOSettings

The `FOSettings` section tells the framework which dimension format to use:

```json
{
  "FOSettings": {
    "DimensionFormatName": "Default account"
  }
}
```

## See Also

- [Define Entities](Define-Entities) for dimension-related entity fields like `DefaultDimensionDisplayValue`
- [Run Queries](Run-Queries) for cacheable queries
