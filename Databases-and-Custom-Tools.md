# Databases and Custom Tools

This area controls which user databases MCP keys can reach and which administrator-defined operations AI clients may invoke.

## Database connections

DB Management supports SQLite, PostgreSQL, MySQL, SQL Server, Oracle, and Firebird.

1. Name the connection and select its SQL provider.
2. Enter the provider-specific connection values.
3. Test connectivity.
4. Save the definition and assign it to an MCP key.

Credentials are encrypted at rest. These user-database connections are separate from the internal Admin/Auth database.

Editing a connection with an empty password preserves the stored credential. Deletion is dependency-aware: active MCP keys and Draft or Published Custom Tool revisions must be handled first, while revoked or expired historical keys do not permanently block deletion. A key whose database has already disappeared is shown with its missing connection ID instead of a blank label.

[![Database management screen](assets/db-mgm.jpeg)](assets/db-mgm.jpeg)

## Custom SQL tools

Use a custom tool when an operation should have an administrator-controlled structure instead of accepting arbitrary SQL from the AI client.

The editor accepts SQL text directly. Administrators do not build or store a JSON query definition, AST document, or Visual SQL Builder model. Use `{{parameterName}}` placeholders for caller-supplied values, for example:

```sql
SELECT order_id, customer_id, order_date
FROM orders
WHERE customer_id = {{customerId}}
ORDER BY order_date DESC
LIMIT {{limit}}
```

1. Give the tool a clear name and description.
2. Select query or DML behavior and bind one database.
3. Declare typed parameters and write the SQL template.
4. Save and test the Draft against its bound database.
5. Publish an immutable revision.
6. Allow the Published tool on keys bound to the same database.

[![Custom SQL tool editor](assets/custom-tool.png)](assets/custom-tool.png)

Drafts are not exposed to MCP keys or clients. Publishing atomically activates a validated snapshot; disabling removes it from new MCP sessions. Each publish records an immutable revision, author, timestamp, and change data. Rollback creates another revision instead of rewriting history. Impact analysis reports affected active keys and breaking changes to name, type, database, or parameter schema.

At runtime, the server converts declared parameter values to typed SQL literals, renders the template, and only then tokenizes/parses the resulting SQL into the same structured AST used by built-in tools. The stored source of truth remains SQL text. Parameters cannot inject identifiers or arbitrary SQL fragments. Custom query tools inherit table, row, timeout, and concurrency enforcement. Custom DML tools also use the server's DML policy and human MCP Elicitation flow.

Admin test execution accepts only a saved Draft ID and loads its SQL, type, and bound database on the server. Query tests may execute; DML tests always stop after the rollback-only dry run and never commit.

## Semantic layer

Add display names, descriptions, and synonyms when database names alone do not convey business meaning. Relationships include direction, cardinality, and join keys. Metrics are schema/table-scoped discovery metadata and are marked non-executable.

The metadata is merged into the existing `get_schemas` → `get_tables` → `get_columns` flow. Relationships or metrics outside the key's table whitelist are not disclosed, and the Agent does not need a separate semantic-model discovery tool.

See [[MCP Tools Reference|MCP-Tools-Reference]] for runtime behavior and [[Security Governance|Security-Governance]] for enforcement rules.
