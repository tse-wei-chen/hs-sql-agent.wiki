# 🛠️ MCP Tools

`hs-sql-agent` exposes multiple tools to the AI via the Model Context Protocol. You can strictly control which API key has access to which tools.

## Data Query (DQL) - Read Only

These tools are considered safe and read-only.

| Tool | Description |
| :--- | :--- |
| `execute_query_safe` | Execute a complex query (supports joins, where conditions, grouping, ordering, CTEs). Parameters include `tableName`, `selectColumns`, `whereConditions`, `joins`, etc. |
| `get_columns` | Get column names and data types for a specific table. Extremely useful for schema discovery. |
| `get_schemas` | Get a list of schemas in the connected database. |
| `get_tables` | Get a list of tables in the connected database. |

## Data Manipulation (DML) - Modifies Data

These tools modify data and come with built-in safety mechanisms.

| Tool | Description |
| :--- | :--- |
| `execute_dml_safe` | Execute INSERT, UPDATE, or DELETE statements. It features a **two-step confirmation process**. A dry-run generates a `ConfirmToken`, which must be provided in a subsequent call to actually commit the changes. |

## Custom Tools
In addition to the built-in tools above, any **Custom SQL Tools** defined in the Admin Panel will be dynamically injected and made available to the AI agent based on the API key used.
