# NuGet Package

`HsSqlAgent.Server` embeds the MCP server, Admin API, and optional Admin UI into an existing ASP.NET Core application.

Package: [HsSqlAgent.Server](https://www.nuget.org/packages/HsSqlAgent.Server)

## Install

```bash
dotnet add package HsSqlAgent.Server
```

## Single-instance registration

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHsSqlAgent(options =>
{
    options.AdminDatabaseProvider = "Sqlite";
    options.AdminConnectionString = "Data Source=hsagent.db";

    options.HmacSecretKey = builder.Configuration["HMAC_KEY"]!;
    options.JwtSecretKey = builder.Configuration["JWT_KEY"]!;

    options.RateLimiterProvider = "Memory";
    options.SecurityPolicySyncProvider = "Memory";
    options.SqlConcurrencyProvider = "Memory";
});

var app = builder.Build();

app.UseExceptionHandler();
app.UseHsSqlAgent().ServeAdminUi();

await app.RunAsync();
```

Both secrets must be at least 32 UTF-8 bytes.

## Distributed registration

```csharp
var redis = builder.Configuration.GetConnectionString("Redis")!;

builder.Services.AddHsSqlAgent(options =>
{
    options.AdminDatabaseProvider = "Postgres";
    options.AdminConnectionString =
        builder.Configuration.GetConnectionString("AdminDatabase")!;

    options.HmacSecretKey = builder.Configuration["HMAC_KEY"]!;
    options.JwtSecretKey = builder.Configuration["JWT_KEY"]!;

    options.CacheProvider = "Redis";
    options.CacheConnectionString = redis;
    options.CacheKeyPrefix = "hsqlagent:cache:";

    options.RateLimiterProvider = "Redis";
    options.RateLimiterConnectionString = redis;
    options.RateLimiterFailureMode = "FailClosed";

    options.SecurityPolicySyncProvider = "Redis";
    options.SecurityPolicySyncConnectionString = redis;
    options.SecurityPolicySyncRefreshIntervalSeconds = 30;

    options.SqlConcurrencyProvider = "Redis";
    options.SqlConcurrencyConnectionString = redis;
    options.SqlConcurrencyFailureMode = "FailClosed";
    options.SqlConcurrencyLeaseSeconds = 30;
});
```

Use identical secrets, Redis namespaces, and SQL concurrency key on every replica.

## Important options

| Property | Default | Purpose |
| --- | --- | --- |
| `AdminDatabaseProvider` | `Sqlite` | `Sqlite` or `Postgres` |
| `AdminConnectionString` | `Data Source=hsagent.db` | Shared Admin/Auth database |
| `CacheProvider` | `Memory` | `Memory` or `Redis` |
| `CacheKeyPrefix` | `hsqlagent:cache:` | Redis cache namespace |
| `RateLimiterProvider` | `Memory` | IP and MCP-key limiter provider |
| `RateLimiterFailureMode` | `FailClosed` | Redis limiter failure behavior |
| `RateLimiterKeyPrefix` | `hsqlagent:ratelimit:` | Shared counter namespace |
| `SecurityPolicySyncProvider` | `Memory` | Local/no-op publish or Redis snapshot/pub-sub |
| `SecurityPolicySyncRefreshIntervalSeconds` | `30` | Admin DB recovery polling interval |
| `SqlConcurrencyProvider` | `Memory` | Per-process or Redis cluster-wide lease |
| `SqlConcurrencyFailureMode` | `FailClosed` | Redis lease failure behavior |
| `SqlConcurrencyKey` | `hsqlagent:sql-concurrency` | Shared Redis sorted-set key |
| `SqlConcurrencyLeaseSeconds` | `30` | Renewable lease TTL, minimum 2 |

Global IP limit values remain:

- `RateLimitPermitLimit`
- `RateLimitWindowSeconds`
- `RateLimitQueueLimit` (keep `0`; distributed queuing is not implemented)

Per-MCP-key limits and `MaxConcurrentSql` are managed through the runtime security policy.

## Middleware modes

| Registration | Admin UI | MCP | Admin API |
| --- | --- | --- | --- |
| `app.UseHsSqlAgent()` | No | Yes | Yes |
| `app.UseHsSqlAgent().ServeAdminUi()` | Yes | Yes | Yes |

## Database migrations

`UseHsSqlAgent()` applies pending Auth migrations followed by Admin migrations.

- SQLite uses the existing migration chains.
- PostgreSQL uses provider-specific baseline migrations included with the server.
- PostgreSQL histories are `__AuthMigrationsHistory` and `__AdminMigrationsHistory`.

Provider selection does not copy data between SQLite and PostgreSQL. See [[Distributed Deployment|Distributed-Deployment]].

## Client configuration

```json
{
  "mcpServers": {
    "hs-sql-agent": {
      "url": "https://your-host.example/mcp",
      "headers": {
        "X-MCP-Server-Key": "<YOUR_MCP_KEY>"
      }
    }
  }
}
```

See [[Configuration|Configuration]], [[Architecture|Architecture]], and [[MCP Tools Reference|MCP-Tools-Reference]].
