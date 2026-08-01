# hs-sql-agent

> Connect MCP-compatible AI clients to relational databases with server-enforced access, SQL safeguards, human-approved DML, and an operational Admin Panel.

hs-sql-agent supports SQLite, PostgreSQL, MySQL, SQL Server, Oracle, and Firebird as user databases.

## What it provides

- schema discovery and governed SQL queries;
- human MCP Elicitation before DML is committed;
- database-, table-, and tool-scoped MCP keys;
- parameterized custom SQL tools;
- runtime row, timeout, DML, quota, and concurrency safeguards;
- structured audit history;
- SQLite/Memory single-instance and PostgreSQL/Redis distributed deployment options.

## Start here

| Goal | Read |
| --- | --- |
| Run the server and connect an MCP client | [[Getting Started|Getting-Started]] |
| Configure databases, keys, users, or audit | [[Admin Panel|Admin-Panel]] |
| Understand SQL and access safeguards | [[Security Governance|Security-Governance]] |
| Resolve a runtime problem | [[Troubleshooting|Troubleshooting]] |
| Deploy to production | [[Deployment|Deployment]] |
| Embed the server in a .NET application | [[NuGet Package|NuGet-Package]] |

## Technical references

- [[Configuration|Configuration]] — settings and providers
- [[MCP Tools Reference|MCP-Tools-Reference]] — tool contracts and behavior
- [[API Reference|API-Reference]] — Admin REST endpoints
- [[Architecture|Architecture]] — components and request flow
- [[Development|Development]] — local development and tests
