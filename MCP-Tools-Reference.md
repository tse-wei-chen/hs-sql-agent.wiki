# 📘 MCP Tools Reference

> Developer guide: this page documents the MCP tools exposed to clients and how they behave.

## Overview

hs-sql-agent exposes MCP tools that AI agents can discover and invoke. Tools are dynamically filtered per session based on the API key's allowed tools configuration.

## Data Query (DQL) Tools

### `execute_query_sql`

Execute a SELECT SQL statement. The server parses the SQL into a `QueryDefinition`, validates it, applies table whitelist checks, then executes it through the configured SQL strategy.

- **Read-only**: ✅ True
- **Parameters**:

| Parameter | Type   | Description                                                    |
| --------- | ------ | -------------------------------------------------------------- |
| `sql`     | string | A single SELECT SQL statement to parse, validate, and execute  |

- **Supported SQL constructs**: `JOIN` (LEFT/RIGHT/INNER/CROSS/FULL/NATURAL), `WHERE` (with nested AND/OR), `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`/`OFFSET`, `DISTINCT`, CTEs (`WITH`/`WITH RECURSIVE`), subqueries, `UNION`/`INTERSECT`/`EXCEPT`, window functions (`OVER PARTITION BY`), scalar/aggregate functions, `CASE WHEN`, arithmetic expressions

### `get_columns`

Get column names and data types for a specific table.

- **Read-only**: ✅ True
- **Parameters**:

| Parameter   | Type   | Description                     |
| ----------- | ------ | ------------------------------- |
| `tableName` | string | Name of the table               |
| `schema`    | string | Schema name (optional)          |

- **Response**: Returns column metadata including:
  - Column name
  - Data type
  - Is nullable
  - Semantic descriptions (if defined in Semantic Layer)

### `get_tables`

Get all tables in the database (respects table whitelist if configured).

- **Read-only**: ✅ True
- **Parameters**:

| Parameter | Type   | Description                     |
| --------- | ------ | ------------------------------- |
| `schema`  | string | Schema name (optional)          |

- **Response**: Returns table list including:
  - Table name
  - Schema
  - Semantic descriptions (if defined in Semantic Layer)

### `get_schemas`

Get schemas in the database.

- **Read-only**: ✅ True
- **Parameters**: None

## Data Manipulation (DML) Tools

### `execute_dml_sql`

Execute one INSERT, UPDATE, or DELETE SQL using **MCP Elicitation** for real human-in-the-loop approval.

- **Read-only**: ❌ False
- **Safety Protocol**:

1. **Dry-run**: The server executes the DML inside an uncommitted transaction, then rolls back
2. **Elicit**: The server calls `ElicitAsync()` — the MCP client shows an interactive prompt to the **human user** showing how many rows would be affected
3. **User decides**: The user presses **Accept** to commit or **Decline** to cancel
4. **Execute**: The server commits or rolls back accordingly

> ⚠️ **The AI agent cannot auto-confirm DML.** The tool handler blocks on `ElicitAsync()` and only resumes when the user responds through the client UI. If the client does not support Elicitation (`ClientCapabilities.Elicitation == null`), the tool returns an error.

![Example DML approval prompt](assets/dml-approval-prompt.png)

- **Parameters**:

| Parameter | Type   | Description                                                    |
| --------- | ------ | -------------------------------------------------------------- |
| `sql`     | string | A single INSERT, UPDATE, or DELETE SQL statement               |

- **Supported DML**: `INSERT INTO table (columns) VALUES (...)`, `UPDATE table SET col = val [...] WHERE ...`, `DELETE FROM table WHERE ...`

## Custom Tools Strategy

> **Use Custom Tools for any query that is predictable, repetitive, or domain-specific.** The more complex the query, the more you benefit from Custom Tools over generic `execute_query_sql`.

### Why Custom Tools?

| Concern | `execute_query_sql` (Raw SQL) | Custom Tool |
|---|---|---|
| **LLM thinking tokens** | Medium — LLM must write the full SQL including tables, columns, conditions each time | Minimal — LLM passes only a few variable parameters (`{{param}}`) |
| **Parameter passing** | Raw SQL string | Structured — LLM sends only the handful of `{{param}}` values |
| **Hallucination risk** | Medium — LLM can invent column names or wrong SQL syntax | Lower — SQL is pre-defined by admin, LLM only fills values |
| **Query complexity** | Full SQL supported (joins, CTEs, window functions, etc.) | Unlimited — supports any SQL the admin can write |
| **Token usage per call** | Moderate (full SQL statement) | Small (only parameter values) |
| **Determinism** | Depends on LLM SQL-writing ability | Fully deterministic — SQL is fixed, only params vary |

### When to use each approach

| Scenario | Recommended Tool |
|---|---|
| **Exploratory/ad-hoc queries** — "Show me the users who signed up last month" | `execute_query_sql` (flexible) |
| **One-off schema discovery** — "What tables exist?" | `get_tables` / `get_columns` / `get_schemas` |
| **Repetitive business queries** — "Calculate churn rate for Q1 2026" | **Custom Tool** (e.g., `calculate_churn_rate`) |
| **Complex joins with fixed structure** — "Get order details with customer info for order X" | **Custom Tool** (SQL is fixed, just pass order ID) |
| **Domain metrics** — "What's the current inventory value for warehouse Y?" | **Custom Tool** |
| **Uncertain/unpredictable queries** — "I need to explore the data, not sure what I'm looking for" | `execute_query_sql` |

### How to create an effective Custom Tool

1. **Identify the query pattern** — What SQL do you find yourself running repeatedly?
2. **Generalize with parameters** — Use `{{parameterName}}` for the parts that change
3. **Test in Admin Panel** — Verify the tool works with sample inputs
4. **Name it descriptively** — The AI agent will see the tool name and description, so make them clear (e.g., `calculate_churn_rate`)
5. **Document parameters well** — Good descriptions help the LLM understand what to pass

### Example

A custom tool `get_customer_orders` with:
- **SQL**: `SELECT * FROM orders WHERE customer_id = {{customerId}} AND status = {{status}} ORDER BY created_at DESC LIMIT {{limit}}`
- **Parameters**: `customerId` (number), `status` (string), `limit` (number)
- **AI invocation**: LLM passes `{ customerId: 42, status: "shipped", limit: 10 }` — no SQL knowledge needed

### Summary

- ✅ **Use Custom Tools** for any query you can predict in advance
- ✅ **Use `execute_query_sql`** for exploration and unpredictable analysis
- ✅ Custom Tools = fewer tokens, less hallucination, more precise results

## Custom Tool Technical Details

Custom tools are defined in the Admin Panel and automatically exposed as MCP tools. They support:

- **Parameterized queries** with `{{parameterName}}` syntax
- **Query (SELECT)** or **DML (INSERT/UPDATE/DELETE)** operations
- **Dynamic parameter injection** — AI passes context-aware arguments

Each custom tool appears as a separate MCP function with its own schema based on the defined parameters.

## Tool Execution Flow

```
AI Agent → Tool Discovery (list tools)
  → Select Tool → Invoke with parameters
    → [Auth] Validate API key permissions
    → [Parse] SQL tokenizer + parser → QueryDefinition / DmlDefinition
    → [Validate] DefinitionValidator + table whitelist checks
    → [Build] (SELECT) Convert to SqlKata Query object
         OR  (DML)  Dry-run inside uncommitted transaction
    → [Compile] Dialect-specific SQL generation
    → [Execute] (SELECT) Run against target database
         OR  (DML)  ElicitAsync() → user approves → commit
    → [Audit] Log execution details
    → Return result to AI Agent
```

## Future Tools

| Tool                    | Status | Description                                   |
| ----------------------- | ------ | --------------------------------------------- |
| `save_query`            | 🔜     | Save query for AI agent                       |
| `update_semantic_layer` | 🔜     | Let AI agent update/enrich the Semantic Layer  |
