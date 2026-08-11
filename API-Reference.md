# API Reference

The REST API powers the Admin Panel. Routes are prefixed with `/api`; except for first-run and authentication operations, requests require `Authorization: Bearer <access-token>` and the matching role permission.

## Authentication

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/Auth/first-run` | Check whether first-run registration is available |
| `POST` | `/api/Auth/sign-up` | Create the initial/admin account when allowed |
| `POST` | `/api/Auth/sign-in` | Obtain access and refresh tokens |
| `POST` | `/api/Auth/refresh-token` | Refresh the authentication session |
| `POST` | `/api/Auth/sign-out` | Revoke the current session |

The frontend refreshes permission-driven navigation and controls immediately when sign-in, sign-out, or token refresh changes the stored session.

## Runtime security policy

### Read policy

```http
GET /api/runtime/security
Authorization: Bearer <token>
```

Requires `/runtime/security.view`.

### Update policy

```http
PUT /api/runtime/security
Authorization: Bearer <token>
Content-Type: application/json

{
  "queryMaxRows": 1000,
  "queryTimeoutSeconds": 30,
  "requireWhereForUpdate": true,
  "requireWhereForDelete": true,
  "allowFullTableUpdate": false,
  "allowFullTableDelete": false,
  "dmlMaxAffectedRows": 100,
  "keyPermitLimit": 120,
  "keyWindowSeconds": 60,
  "maxConcurrentSql": 16
}
```

Requires `/runtime/security.edit`. The response includes `updatedAt` and `updatedBy`. Invalid values return HTTP 400; see [[Security Governance|Security-Governance]] for supported ranges.

## MCP key lifecycle

### List keys

```http
GET /api/runtime/mcp-keys
Authorization: Bearer <token>
```

Each item includes active/expired status, an expiring-within-seven-days flag, database and tool restrictions, rate-limit mode, configured overrides, and effective request/window values.

### Issue key

```http
POST /api/runtime/mcp-keys
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "analytics-agent",
  "expiresAt": "2026-12-31T23:59:59Z",
  "allowedTools": "execute_query_sql,get_tables,get_columns",
  "corsAllowedOrigins": "https://agent.example.com",
  "dbManagementId": 1,
  "tableWhitelist": "public.orders,public.customers",
  "rateLimitMode": "Custom",
  "permitLimitOverride": 60,
  "windowSecondsOverride": 60
}
```

The response contains `plaintextKey` once. It cannot be retrieved later. `rateLimitMode` accepts `Inherit`, `Custom`, or `Unlimited`; override values are required only for `Custom`.

### Edit key

```http
PUT /api/runtime/mcp-keys/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "analytics-agent-readonly",
  "expiresAt": null,
  "allowedTools": "execute_query_sql,get_tables,get_columns",
  "corsAllowedOrigins": null,
  "dbManagementId": 1,
  "tableWhitelist": "public.orders",
  "rateLimitMode": "Inherit",
  "permitLimitOverride": null,
  "windowSecondsOverride": null
}
```

The authorization cache for the changed key is invalidated after persistence.

### Duplicate key

```http
POST /api/runtime/mcp-keys/{id}/clone
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "analytics-agent-copy",
  "expiresAt": null
}
```

The new key copies database, tools, tables, CORS, and rate-limit restrictions and returns a new one-time `plaintextKey`.

### Rotate key

```http
POST /api/runtime/mcp-keys/{id}/rotate
Authorization: Bearer <token>
Content-Type: application/json

{
  "gracePeriodMinutes": 15,
  "expiresAt": "2027-01-31T23:59:59Z"
}
```

`gracePeriodMinutes` must be between 0 and 1,440. Zero revokes the old key immediately; a positive value shortens its expiry to the grace-period end. The response contains the replacement secret once.

### Revoke key

```http
POST /api/runtime/mcp-keys/{id}/revoke
Authorization: Bearer <token>
```

### Test a key database connection

```http
POST /api/runtime/mcp-keys/test-db-connection
Authorization: Bearer <token>
Content-Type: application/json
```

The request can reference an existing DB Management entry or provide a new connection definition. Access is allowed to users with MCP-key create or DB-management create/edit permission.

## Audit API

### Query events

```http
GET /api/runtime/audit?page=1&pageSize=20&action=mcp.query.executed&result=success&accessKeyId=1&toolName=execute_query_sql
Authorization: Bearer <token>
```

Supported query parameters:

| Parameter | Description |
| --- | --- |
| `page`, `pageSize` | Pagination |
| `action` | Exact/selected event action |
| `keyword` | Search relevant event text |
| `from`, `to` | Date/time range |
| `result` | For example `success`, `failed`, or `cancelled` |
| `actor` | Administrator or key actor |
| `dbManagementId` | User database definition |
| `accessKeyId` | MCP key |
| `toolName` | Built-in or custom MCP tool |

The response contains `items`, `page`, `pageSize`, and `totalCount`. Events may include request/session IDs, database, tool, operation, duration, row counts, approval status, error category, and normalized SQL definition.

### Daily summary

```http
GET /api/runtime/audit/daily-summary?days=7
Authorization: Bearer <token>
```

Returns daily success and failure counts.

## Other Admin APIs

| Controller route | Operations |
| --- | --- |
| `/api/DbManagement` | Create, list, read, update, delete, and browse schemas/tables/columns |
| `/api/DbSemantic` | Read, create/update, and delete semantic metadata |
| `/api/CustomSqlTool` | SQL-template CRUD, Draft testing, publish/disable, revisions, rollback, and impact analysis |
| `/api/Member` | Create/list members, assign roles, and delete members |
| `/api/Role` | CRUD roles and list permission/action templates |
| `/api/Credential/status` | Inspect credential status |

## MCP protocol endpoint

```http
POST /mcp
Content-Type: application/json
X-MCP-Server-Key: <mcp-key>

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "execute_query_sql",
    "arguments": {
      "sql": "SELECT id, name FROM users LIMIT 10"
    }
  }
}
```

Available tools are filtered using the authenticated key's tool allowlist.

## Common status codes

| Status | Meaning |
| ---: | --- |
| 200 | Successful request |
| 204 | Successful request without response body |
| 400 | Invalid body, range, or operation state |
| 401 | Missing or invalid authentication |
| 403 | Authenticated but missing permission |
| 404 | Resource not found |
| 429 | IP or MCP-key request quota exhausted; inspect `Retry-After` |
| 503 | A `FailClosed` distributed limiter cannot reach Redis |

See [[Admin Panel|Admin-Panel]] and [[Security Governance|Security-Governance]] for user-facing workflows.
