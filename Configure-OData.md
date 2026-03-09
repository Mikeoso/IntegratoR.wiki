# Configure OData

The OData layer handles HTTP communication with D365 F&O, including authentication, timeouts, retries, and circuit breaking. All settings live in the `ODataSettings` configuration section.

## Minimal Configuration

```json
{
  "ODataSettings": {
    "Url": "https://your-environment.operations.dynamics.com/data",
    "ClientId": "<app-registration-id>",
    "ClientSecret": "<client-secret>",
    "TenantId": "<azure-ad-tenant-id>",
    "Resource": "https://your-environment.operations.dynamics.com"
  }
}
```

This is enough to authenticate and send requests. The framework uses OAuth 2.0 client credentials via MSAL, acquires tokens automatically, and caches them with a 5-minute proactive refresh buffer.

## Full Settings Reference

| Setting | Type | Default | Purpose |
|---------|------|---------|---------|
| `Url` | string | `""` | Base URL of the D365 F&O OData endpoint |
| `Timeout` | double | `120` | HTTP request timeout in seconds |
| `AuthMode` | enum | - | Authentication mode |
| `DefaultHeaders` | dictionary | `{}` | Additional HTTP headers sent with every request |
| `ClientId` | string | `""` | Azure AD app registration client ID |
| `ClientSecret` | string | `""` | Azure AD app registration secret |
| `TenantId` | string | `""` | Azure AD tenant ID |
| `Resource` | string | `""` | D365 F&O resource URI (usually same as environment URL without `/data`) |
| `SubscriptionKey` | string | `""` | API gateway subscription key |
| `SubscriptionHeaderKey` | string | `"Ocp-Apim-Subscription-Key"` | Header name for subscription key |
| `EnableRetries` | bool | `true` | Enable automatic retries for transient failures |
| `RetryCount` | int | `3` | Number of retry attempts |
| `UseCircuitBreaker` | bool | `true` | Enable circuit breaker pattern |
| `CircuitBreakerThreshold` | int | `5` | Consecutive failures before circuit opens |
| `CircuitBreakerDurationSeconds` | int | `30` | Seconds the circuit stays open |
| `MetadataFilePath` | string? | `null` | Path to local `metadata.xml` file |

Most deployments only need `Url`, the OAuth settings, and `MetadataFilePath`. The retry and circuit breaker defaults are tuned for production use -- adjust `RetryCount` and `Timeout` if your D365 environment is particularly slow or rate-limited.

Store secrets (`ClientId`, `ClientSecret`, `TenantId`) in Azure Key Vault or app settings, not in source control.

## Retry Policy

When `EnableRetries` is `true`, the framework retries on these conditions:

- HTTP status 408 (Request Timeout)
- HTTP status 429 (Too Many Requests)
- HTTP status 5xx (Server Errors)
- `TaskCanceledException` (timeout)

Retries use exponential backoff with jitter: each attempt waits `2^attempt` seconds plus a random jitter of up to 25% of the base delay.

## Circuit Breaker

When `UseCircuitBreaker` is `true`, the circuit breaker opens after `CircuitBreakerThreshold` consecutive transient failures. While open, all requests fail immediately without hitting D365. After `CircuitBreakerDurationSeconds`, the circuit transitions to half-open and allows one test request through.

This prevents your integration from overwhelming a struggling D365 environment with retries.

## Local Metadata

D365 F&O metadata can cause DTD parsing issues. For production, download `metadata.xml` from your environment and reference it locally:

```json
{
  "ODataSettings": {
    "MetadataFilePath": "metadata.xml"
  }
}
```

Benefits: faster startup (no metadata download), offline development, and traceable metadata changes via version control.

## Programmatic Overrides

Override settings at registration time using the builder:

```csharp
services.AddIntegratoR(configuration, builder =>
{
    builder.ConfigureOData(settings =>
    {
        settings.Timeout = 180;
        settings.RetryCount = 5;
        settings.UseCircuitBreaker = false;
    });
});
```

`PostConfigure` delegates run after configuration binding, so they override values from `appsettings.json`.

## See Also

- [Getting Started](Getting-Started) for initial setup
- [Handle Errors](Handle-Errors) for handling failures when retries are exhausted
