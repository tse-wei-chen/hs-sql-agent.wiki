# 📦 NuGet Package (Embed HsSqlAgent in Your Existing .NET API)

> Developer guide: use this package when you want to embed hs-sql-agent into an existing ASP.NET Core app.

Already have an ASP.NET Core API? Install `HsSqlAgent.Server` via NuGet and embed the full MCP SQL Agent with Admin UI — no container required. The Admin UI SPA is embedded directly in the DLL.

NuGet package page: [HsSqlAgent.Server](https://www.nuget.org/packages/HsSqlAgent.Server)

## Install

```bash
dotnet add package HsSqlAgent.Server
```

## Register

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHsSqlAgent(options =>
{
    options.AdminConnectionString = "Data Source=hsagent.db";
    options.HmacSecretKey = builder.Configuration["HMAC_KEY"]!;     // 32+ bytes
    options.JwtSecretKey = builder.Configuration["JWT_KEY"]!;       // 32+ bytes
});

var app = builder.Build();

// API-only mode (MCP + Admin API, no UI)
app.UseHsSqlAgent();

// Or full mode with built-in Admin UI
// app.UseHsSqlAgent().ServeAdminUi();

app.Run();
```

## Modes

| Mode | Code | Admin UI | MCP | Admin API |
|------|------|----------|-----|-----------|
| API-only | `app.UseHsSqlAgent()` | ❌ | ✅ | ✅ |
| Full | `app.UseHsSqlAgent().ServeAdminUi()` | ✅ | ✅ | ✅ |

## Configuration

| Environment Variable | Default | Description |
|---------------------|---------|-------------|
| `AppConnectionString` | `Data Source=hsagent.db` | SQLite connection string for the admin database |
| `McpKeySettings__HmacSecretKey` | — | HMAC key for MCP access key signing (min 32 bytes) |
| `JwtSettings__SecretKey` | — | JWT signing key (min 32 bytes) |
| `JwtSettings__Issuer` | `HS-Agent` | JWT issuer claim |
| `JwtSettings__Audience` | `HS-Agent-Users` | JWT audience claim |
| `JwtSettings__AccessTokenExpirationMinutes` | `1` | Access token lifetime |
| `JwtSettings__RefreshTokenExpirationDays` | `30` | Refresh token lifetime |
| `RateLimiting__PermitLimit` | `0` | Max requests per window (0 = disabled) |
| `RateLimiting__WindowSeconds` | `0` | Rate limit window duration |
| `RateLimiting__QueueLimit` | `0` | Max queued requests |

## Client Configuration

```json
{
  "mcpServers": {
    "hs-sql-agent": {
      "url": "http://localhost:8000/mcp",
      "headers": {
         "X-MCP-Server-Key": "<YOUR_MCP_KEY>"
      }
    }
  }
}
```

## Project Structure

```
HsSqlAgent.Server/
├── Attributes/          # Custom authorization attributes
├── Background/          # Background services (audit, key last-used)
├── Controllers/         # Admin API controllers
├── Extensions/          # DI registration (AddHsSqlAgent, UseHsSqlAgent)
├── Middleware/          # MCP auth, stringified array fix, exception handler
├── Models/              # Options and DTOs
├── Tools/               # MCP tools (SqlAgentTool, CustomToolProxy)
└── HsSqlAgent.Server.csproj
```

See also: [[API Reference|API-Reference]], [[Configuration|Configuration]]
