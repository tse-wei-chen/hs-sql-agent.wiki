# 🏗️ Architecture

> Developer guide: this page explains how the backend is structured and how requests move through the system.

## High-Level Overview

```mermaid
flowchart TB
    Client["Client (AI Agent)
    Claude Desktop / VS Code / Cursor"]

    subgraph Server["hs-sql-agent (MCP Server)"]
        subgraph ToolBox["ToolBox (Entrypoint)"]
            REST["REST API
            (Auth, Admin)"]
            MCP["MCP Tools
            SqlAgentTool
            CustomToolProxy"]
        end
    end

    subgraph AdminService["Admin.Service (EF Core)"]
        direction TB
        Auth["Auth (JWT)"]
        Keys["Keys Management"]
        Audit["Audit Logging"]
        DBMgmt["DB Management"]
        Semantic["Semantic Layer"]
        Whitelist["Table Whitelist"]
        Custom["Custom Tools"]
    end

    subgraph SqlAgentService["SqlAgent.Service (SQL Strategies)"]
        direction TB
        Parser["SQL Parser
        SqlTokenizer → SqlParser
        SqlDefinitionParser"]
        Validator["DefinitionValidator
        + table whitelist"]
        Strategies["SqliteStrategy
        PostgresStrategy
        MySqlStrategy
        MsSqlServerStrategy
        OracleStrategy
        FirebirdStrategy"]
        Kata["SqlKata.QueryBuilder
        (submodule)
        SQL compilation +
        parameterization"]
        Parser --> Validator
        Validator --> Strategies
        Strategies --> Kata
    end

    AppDB[("App SQLite
    (keys, audit, config)")]
    UserDB[("Your Database
    (PG / MySQL / MSSQL /
    Oracle / FireBird /
    SQLite)")]

    Client -->|MCP Protocol / REST| ToolBox
    REST --> AdminService
    MCP --> AdminService
    MCP --> SqlAgentService
    AdminService --> AppDB
    SqlAgentService --> UserDB

    linkStyle 0 stroke-width:2px
```

## Technology Stack

### Backend

| Component             | Technology                        |
| --------------------- | --------------------------------- |
| Runtime               | .NET 10.0                         |
| Web Framework         | ASP.NET Core                      |
| MCP Protocol          | ModelContextProtocol.AspNetCore   |
| ORM                   | EF Core 10.0 (SQLite)             |
| SQL Parser            | Custom recursive-descent parser   |
| Query Builder         | SqlKata (forked submodule)        |
| Auth                  | JWT Bearer + BCrypt               |
| Validation            | FluentValidation                  |
| Encryption            | AesGcm                            |
| Testing               | xUnit v3 + Testcontainers         |

### Frontend

| Component    | Technology        |
| ------------ | ----------------- |
| Framework    | Nuxt 4 (SPA mode) |
| UI           | Vue 3 + shadcn-vue|
| Styling      | Tailwind CSS 4    |
| Forms        | VeeValidate       |
| Icons        | Lucide            |
| Code Editor  | CodeMirror        |
| Flow Charts  | Vue Flow          |
| Charts       | Unovis            |
| HTTP Client  | Xior              |
| Testing      | Vitest + happy-dom|

### Storage

| Data                  | Storage      |
| --------------------- | ------------ |
| App Database          | SQLite       |
| User Databases        | Any supported|
| Volume Mount          | `./data/`    |

## Project Structure

```
hs-sql-agent/
├── backend/
│   └── src/
│       ├── Common/                 # Shared interfaces & services
│       ├── Infrastructure/         # Placeholder (currently empty/unused)
│       ├── Modules/
│       │   ├── Admin.Service/      # Admin panel: EF context, auth,
│       │   │                       #   key mgmt, audit, semantic layer
│       │   ├── SqlAgent.Service/   # SQL parser, validation, strategies
│       │   │   ├── SqlParsing/     # SqlTokenizer, SqlParser,
│       │   │   │                   #   SqlDefinitionParser, FunctionTemplateEngine
│       │   │   ├── Strategies/     # 6 DB-specific strategies
│       │   │   └── Validation/     # DefinitionValidator
│       │   └── SqlKata.Service/    # Forked SqlKata QueryBuilder
│       ├── ToolBox/                # Entrypoint: Program.cs, Controllers,
│       │                          #   Middleware, MCP Tools, wwwroot
│       └── UnitTest/
│           ├── Admin.Test/         # Unit tests (Moq)
│           └── SqlAgent.Test/      # Integration tests (Testcontainers)
├── frontend/
│   ├── app/                        # Nuxt source dir (srcDir)
│   │   ├── pages/                  # Route pages
│   │   ├── components/             # Vue components
│   │   ├── api/                    # API client modules
│   │   └── ...
│   ├── nuxt.config.ts
│   └── package.json
├── docker-compose.yml
├── Dockerfile
└── hs-sql-agent.wiki/              # This wiki (git submodule)
```

## Request Flow

### MCP Request Flow

```
Client → /mcp
  → Rate Limiter (IP-based, global)
  → McpAccessKeyAuthMiddleware (validate X-MCP-Server-Key)
  → McpStringifiedArrayMiddleware (handle array format)
  → MCP Server (dynamic tool injection per session)
    → Execute tool (SqlAgent or CustomTool)
      → Audit logging (background)
      → Update key last-used timestamp (background)
```

### REST API Flow

```
Client → /api/*
  → CORS (dev only)
  → JWT Authentication
  → Authorization (access token claim)
  → Controller
    → Admin Service
      → EF Core / SQLite
```

## Key Design Decisions

- **Server-side SQL parsing** — LLM sends raw SQL, parsed by a built-in recursive-descent parser (`SqlTokenizer` + `SqlParser`) into structured `QueryDefinition`/`DmlDefinition` objects, reducing LLM structural errors
- **SqlKata for SQL compilation** — the structured definitions are compiled into dialect-specific SQL through the SQL builder, keeping the database-facing query generation in server code
- **MCP Elicitation for DML safety** — `execute_dml_sql` uses `McpServer.ElicitAsync()` to present an interactive prompt to the human user after dry-run. The AI agent cannot auto-confirm. Falls back to an error if the client lacks elicitation support.
- **Dynamic tool injection** — each MCP session gets a filtered tool list based on key permissions + custom tools
- **AesGcm encryption** — database connection strings are encrypted at rest
- **Background services** — audit logs and key last-used timestamps are written asynchronously to avoid blocking MCP requests
- **SPA frontend** — Nuxt 4 with SSR disabled, served as static files from the backend
