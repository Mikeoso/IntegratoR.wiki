# Define Entities

Every D365 F&O data entity you want to work with needs a corresponding C# class. This guide shows how to create one.

## A Minimal Entity

Here is a journal header entity stripped to the essentials:

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Text.Json.Serialization;
using IntegratoR.Abstractions.Domain.Entities;

namespace MyProject.Domain.Entities;

[Table("LedgerJournalHeaders")]
public class LedgerJournalHeader : BaseEntity<string>
{
    [Key]
    [JsonPropertyName("dataAreaId")]
    public required string DataAreaId { get; set; }

    [Key]
    [JsonPropertyName("JournalBatchNumber")]
    [ODataField(IgnoreOnCreate = true)]
    public string? JournalBatchNumber { get; set; }

    [JsonPropertyName("JournalName")]
    public required string JournalName { get; set; }

    [JsonPropertyName("Description")]
    public required string Description { get; set; }

    public override object[] GetCompositeKey()
    {
        return [DataAreaId, JournalBatchNumber ?? "null"];
    }
}
```

Three things make this work:

1. **`[Table("LedgerJournalHeaders")]`** maps the class to the OData entity set name in D365 F&O
2. **`BaseEntity<TKey>`** provides the `IEntity` and `IContext` contracts the framework needs
3. **`GetCompositeKey()`** returns the fields that uniquely identify a record (D365 F&O uses composite keys)

## Composite Keys

D365 F&O entities almost always have composite keys. A journal header is identified by `DataAreaId` + `JournalBatchNumber`. A journal line adds `LineNumber` as a third key component.

Mark each key property with `[Key]` and return them from `GetCompositeKey()` in the same order:

```csharp
public override object[] GetCompositeKey()
{
    return [DataAreaId, JournalBatchNumber ?? "null", LineNumber];
}
```

The framework uses this array for OData key lookups (`GetByKeyQuery`) and structured logging.

## Control Serialization with ODataFieldAttribute

D365 F&O entities often have server-generated or read-only fields. The `ODataFieldAttribute` tells the framework which fields to exclude from create (POST) or update (PATCH) payloads:

```csharp
[ODataField(IgnoreOnCreate = true)]
public string? JournalBatchNumber { get; set; }  // Server generates this

[ODataField(IgnoreOnUpdate = true)]
public string CustomerAccount { get; set; }      // Can't change after creation

[ODataField(IgnoreOnCreate = true, IgnoreOnUpdate = true)]
public decimal JournalTotalDebit { get; set; }   // Fully read-only
```

| Flag | Effect | Typical use |
|------|--------|-------------|
| `IgnoreOnCreate = true` | Excluded from POST payloads | Number-sequence fields, computed totals, server defaults |
| `IgnoreOnUpdate = true` | Excluded from PATCH payloads | Primary key parts, immutable business keys |

The `ODataService<T>` reads these attributes via reflection and builds the payload automatically. You populate the full entity in your code; the framework strips the right fields at serialization time.

### Common Pitfall

If you set a field marked `IgnoreOnCreate = true` before sending a `CreateCommand`, the value is silently dropped. The record is created successfully, but with the server's default value instead of yours. Always check the attribute before assuming your value will be sent.

## Built-In Entities

The `IntegratoR.OData.FO` package includes ready-made entities for ledger journals:

- **`LedgerJournalHeader`** - Journal batch header with `DataAreaId`, `JournalBatchNumber`, `JournalName`, `Description`, `IntegrationKey`, posting status, and totals
- **`LedgerJournalLine`** - Journal line with account fields, amounts, dimensions, tax, and payment fields

`LedgerJournalLine` has many fields marked `[ODataField(IgnoreOnCreate = true)]` including `AccountDisplayValue`, `LineNumber`, `CurrencyCode`, `AccountType`, `TransDate`, and others. Only `DataAreaId`, `JournalBatchNumber`, `DebitAmount`, and `CreditAmount` are sent on create by default.

## JSON Property Names

Use `[JsonPropertyName("...")]` to match the exact OData property name from D365 F&O. The D365 metadata uses PascalCase for most fields but lowercase for `dataAreaId`:

```csharp
[JsonPropertyName("dataAreaId")]     // lowercase 'd' - this is how D365 exposes it
public required string DataAreaId { get; set; }

[JsonPropertyName("JournalName")]    // PascalCase for business fields
public required string JournalName { get; set; }
```

## See Also

- [Send Commands](Send-Commands) to create, update, and delete entities
- [Run Queries](Run-Queries) to retrieve entities by key or filter
- [Work with Dimensions](Work-with-Dimensions) for financial dimension string formatting
