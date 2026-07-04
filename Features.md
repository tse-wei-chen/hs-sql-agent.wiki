# Features

## What Can hs-sql-agent Do?

hs-sql-agent turns natural language into database queries. Connect your database, give an AI agent access, and ask questions in plain English — the agent explores your schema, writes SQL, and returns results.

## Core Capabilities

### Chat with Your Database
- Ask questions like _"Show me last month's top 10 customers by revenue"_ — the AI agent figures out the SQL
- The agent can explore your schema (tables, columns, types) to understand your data structure
- Results come back as formatted data, not raw SQL dumps

### Safe Data Modification
- INSERT, UPDATE, DELETE operations go through a **human approval step** — the server dry-runs the change, shows you what rows would be affected, and only commits after you explicitly approve
- The AI agent **cannot** modify data without you saying yes
- SELECT queries are always read-only and don't need approval

### Connect Any Database
| Database | Support |
|----------|---------|
| SQLite | Full |
| PostgreSQL | Full |
| MySQL | Full |
| SQL Server | Full |
| Oracle | Full |
| Firebird | Full |

### Set Up in Minutes
- Install the NuGet package into any ASP.NET Core project
- Or run the pre-built Docker image
- Point it at your database, generate an API key, and connect your AI client

## Admin Panel

A built-in web dashboard for managing everything:

- **Dashboard** — See what's happening at a glance
- **API Keys** — Issue and revoke access keys with granular permissions
- **Database Connections** — Add and test database connections
- **Table Whitelist** — Control which tables each key can access
- **Semantic Layer** — Give tables and columns human-readable names and descriptions so the AI agent understands your domain
- **Custom SQL Tools** — Pre-define parameterized queries as reusable tools for the AI agent
- **Audit Logs** — See every query executed, by whom, and when
- **Rate Limiting** — Protect your database from runaway AI loops

## MCP Tools Available to AI Agents

| Tool | What It Does |
|------|-------------|
| `execute_query_sql` | Run any SELECT query — the AI agent writes the SQL, you get the results |
| `execute_dml_sql` | Run INSERT/UPDATE/DELETE — with human approval required before any data changes |
| `get_columns` | Check what columns a table has |
| `get_tables` | List all tables in the database |
| `get_schemas` | List all schemas |
| `update_semantic_layer` | Update table/column descriptions so the AI agent understands your data better |

Custom tools you define in the Admin Panel appear automatically as additional MCP tools.

## Security & Governance

- **Parsed and rebuilt SQL** — AI-written SQL is parsed into structured definitions, validated, and rebuilt through the server's SQL builder before execution
- **Table-level access control** — restrict which tables each API key can access
- **Encrypted connection strings** — database credentials are encrypted at rest
- **Full audit trail** — every query is logged with timestamp, key used, and SQL executed
- **Rate limiting** — per-IP throttling to prevent abuse
- **JWT-based admin auth** — secure admin panel access
