# Configuration

hs-sql-agent reads `appsettings.json` and ASP.NET Core environment variables. Environment variables have the highest priority; use a double underscore (`__`) for nested keys.

## Required Secrets

| Docker `.env` variable | ASP.NET Core key | Description |
| --- | --- | --- |
| `HMAC_KEY` | `McpKeySettings__HmacSecretKey` | MCP access-key signing secret, minimum 32 UTF-8 bytes |
| `JWT_KEY` | `JwtSettings__SecretKey` | JWT signing secret, minimum 32 UTF-8 bytes |

The application refuses to start when either secret is too short. Never deploy the example values.

## Admin Database

| Docker `.env` variable | Default | Description |
| --- | --- | --- |
| `ADMIN_DATABASE_PROVIDER` | `Sqlite` | `Sqlite` or `Postgres` |
| `ADMIN_DATABASE_CONNECTION_STRING` | `Data Source=/app/data/hsqlagent.db` | Admin/Auth database connection string |

Equivalent application settings:

```json
"AdminDatabase": {
  "Provider": "Sqlite",
  "ConnectionString": "Data Source=hsqlagent.db"
}
```

SQLite is the single-instance default. PostgreSQL is recommended when multiple application replicas need shared users, roles, MCP keys, database definitions, policy, and audit state. See [[Distributed Deployment|Distributed-Deployment]] for migration details.

The legacy `AppConnectionString` key remains a fallback for existing installations, but new configurations should use `AdminDatabase`.

## Cache

| ASP.NET Core key | Default | Description |
| --- | --- | --- |
| `CacheConfig__Provider` | `Memory` | `Memory` or `Redis` |
| `CacheConfig__ConnectionString` | empty | Required when the cache provider is Redis |
| `CacheConfig__KeyPrefix` | `hsqlagent:cache:` | Redis cache namespace |

The cache provider is independent from the request limiter and SQL concurrency providers. Selecting Redis cache does not automatically make rate limiting distributed.

## Request Rate Limiting

The global IP policy runs before MCP authentication. After authentication, each MCP key has its own partition and can inherit the security policy, use custom limits, or be unlimited.

### Limit values

| Docker `.env` variable | Default | Description |
| --- | --- | --- |
| `RATE_LIMITING_PERMIT_LIMIT` | `0` | Global IP permits per window; `0` disables the IP limit |
| `RATE_LIMITING_WINDOW_SECONDS` | `0` | Global IP window; `0` disables the IP limit |
| `RATE_LIMITING_QUEUE_LIMIT` | `0` | Reserved; distributed queuing is not implemented and this should remain `0` |

Per-key defaults (`KeyPermitLimit` and `KeyWindowSeconds`) are managed under the runtime security policy in the Admin Panel.

### Provider

| Docker `.env` variable | Default | Description |
| --- | --- | --- |
| `RATE_LIMITER_PROVIDER` | `Memory` | `Memory` or `Redis` |
| `RATE_LIMITER_CONNECTION_STRING` | empty | Required for Redis |
| `RATE_LIMITER_FAILURE_MODE` | `FailClosed` | `FailClosed` returns 503 when Redis is unavailable; `FailOpen` allows the request |
| `RATE_LIMITER_KEY_PREFIX` | `hsqlagent:ratelimit:` | Redis key namespace; must match on every replica |

The Redis provider uses an atomic Lua operation for increment, expiry, and remaining TTL. IP and MCP-key limits share this provider.

## Security Policy Synchronization

| Docker `.env` variable | Default | Description |
| --- | --- | --- |
| `SECURITY_POLICY_SYNC_PROVIDER` | `Memory` | `Memory` or `Redis` |
| `SECURITY_POLICY_SYNC_CONNECTION_STRING` | empty | Required for Redis |
| `SECURITY_POLICY_SYNC_KEY_PREFIX` | `hsqlagent:security-policy:` | Redis snapshot/channel namespace |
| `SECURITY_POLICY_SYNC_REFRESH_INTERVAL_SECONDS` | `30` | Shared Admin DB polling interval and missed-notification fallback |

Redis mode stores the latest policy snapshot and publishes changes to all replicas. Database polling remains enabled as a recovery path. The refresh interval must be greater than zero.

## SQL Concurrency

`MaxConcurrentSql` is configured in the Admin Panel security policy. Its scope depends on the provider:

- `Memory`: maximum per application instance.
- `Redis`: maximum across the whole cluster.

| Docker `.env` variable | Default | Description |
| --- | --- | --- |
| `SQL_CONCURRENCY_PROVIDER` | `Memory` | `Memory` or `Redis` |
| `SQL_CONCURRENCY_CONNECTION_STRING` | empty | Required for Redis |
| `SQL_CONCURRENCY_FAILURE_MODE` | `FailClosed` | Reject or bypass when Redis is unavailable |
| `SQL_CONCURRENCY_KEY` | `hsqlagent:sql-concurrency` | Shared Redis sorted-set key |
| `SQL_CONCURRENCY_LEASE_SECONDS` | `30` | Lease TTL; minimum 2 seconds |

Redis leases renew while SQL is executing and expire automatically if an instance terminates unexpectedly.

## Runtime Security Policy

Query limits, SQL timeout, DML safeguards, default MCP-key quota, and `MaxConcurrentSql` are stored in the Admin database and edited under **Runtime > Security Policy**. They are not static environment variables. In distributed mode, `SecurityPolicySync` propagates these values across replicas.

See [[Security Governance|Security-Governance]] for defaults, valid ranges, and enforcement behavior.

## JWT Settings

| Docker `.env` variable | Default | Description |
| --- | --- | --- |
| `JWT_ISS` | `HS-Agent` | JWT issuer |
| `JWT_AUD` | `HS-Agent-Users` | JWT audience |
| `JWT_ACCESS_TOKEN_EXPIRATION_MINUTES` | `10` in `.env.example` | Access token lifetime |
| `JWT_REFRESH_TOKEN_EXPIRATION_DAYS` | `1` in `.env.example` | Refresh token lifetime |

## Authentication protection

| Docker `.env` variable | Default | Description |
| --- | ---: | --- |
| `AUTH_LOCKOUT_THRESHOLD` | `5` | Failed sign-ins before temporary lockout; values below `1` are treated as `1` |
| `AUTH_LOCKOUT_MINUTES` | `15` | Lockout duration |

## Password reset and SMTP

`PASSWORD_RESET_BASE_URL` must be the externally reachable frontend reset page. The server appends the one-time token as `?token=...`. Email delivery is disabled when `SMTP_HOST` or `SMTP_FROM` is empty; the public Forgot Password response remains intentionally unchanged to prevent account enumeration.

| Docker `.env` variable | Default | Description |
| --- | --- | --- |
| `PASSWORD_RESET_BASE_URL` | `http://localhost:3000/reset-password` | Public reset-page URL |
| `PASSWORD_RESET_EXPIRATION_MINUTES` | `30` | One-time reset-token lifetime |
| `SMTP_HOST` | empty | SMTP server; empty disables delivery |
| `SMTP_PORT` | `587` | SMTP port |
| `SMTP_ENABLE_SSL` | `true` | Enable STARTTLS/TLS negotiation |
| `SMTP_USERNAME` | empty | SMTP username; optional for an authorized unauthenticated relay |
| `SMTP_PASSWORD` | empty | SMTP password |
| `SMTP_FROM` | empty | Sender address authorized by the SMTP provider |

For local testing, use a mail-capture server such as Mailpit on port 1025 with SSL disabled. The current implementation sends password-reset mail only; email verification, invitations, and email OTP MFA are not implemented.

## OIDC and MFA

The `EnterpriseIdentity` section configures OIDC and local TOTP policy. Important settings include `OidcEnabled`, `Authority`, `ClientId`, `ClientSecret`, claim names, role mappings, `AutoProvision`, `RequireMfaForRoles`, `TotpIssuer`, and `DataProtectionKeyPath`.

Persist the Data Protection key directory across restarts. TOTP secrets are protected with ASP.NET Core Data Protection; losing or replacing its keys can make enrolled secrets unreadable. Keep `RequireHttpsMetadata=true` in production.

## Telemetry

| Docker `.env` variable | Default | Description |
| --- | --- | --- |
| `PROMETHEUS_ENABLED` | `true` | Enable the separate Prometheus listener |
| `PROMETHEUS_HOST` | `0.0.0.0` in Compose | Listener host |
| `PROMETHEUS_PORT` | `9000` | Listener port |
| `OTLP_ENDPOINT` | empty | Optional OTLP collector endpoint |
| `OTEL_SERVICE_NAME` | `hs-sql-agent` | OpenTelemetry service name |

Prometheus is not served under the Admin/API port. See [[Deployment|Deployment#prometheus-networking]] for exposure choices.

## Global User-Database Fallback

This database is queried by MCP tools and is separate from the Admin database:

```json
"SqlConfig": {
  "Provider": "Postgres",
  "ConnectionString": "Host=localhost;Port=5432;Database=mydb;Username=myuser;Password=mypassword"
}
```

Environment overrides are `SqlConfig__Provider` and `SqlConfig__ConnectionString`. A database selected for an MCP key in the Admin Panel takes precedence.

## Example file

Use [`backend/src/ToolBox/appsettings.Example.json`](https://github.com/tse-wei-chen/hs-sql-agent/blob/main/backend/src/ToolBox/appsettings.Example.json) as the complete settings example. Copy it to `appsettings.json` for local development and never commit real secrets.
