# ✨ Features

`hs-sql-agent` is designed to be fast, versatile, and highly secure.

## 🚀 High-Speed & Universal Access

- **Instant Interaction**: Optimized C# (.NET 10) backend ensures ultra-low latency for schema discovery and query execution. AI agents get immediate feedback.
- **Universal Database Support**: One agent for all your data silos. Native support for:
  - `Sqlite`
  - `Postgres`
  - `Mysql`
  - `SqlServer`
  - `Oracle`
  - `FireBird`
- **Structured Querying**: Powered by [SqlKata](https://sqlkata.com) for reliable, parameterized, and safe SQL construction.

## 🛡️ Enterprise-Grade Governance

- **Built-in Admin Web UI**: Manage your SQL Agent visually through a premium Nuxt 4 frontend. No more manual JSON configuration file editing.
- **Granular Security Control**:
  - **Key-Level Mapping**: Assign specific database connections to individual API keys.
  - **Lifecycle Management**: Effortlessly issue, list, or revoke access keys in real-time.
- **Guardrails & Safety**:
  - **Global Rate Limiting**: Prevent your database from being overwhelmed by AI loops, retry storms, or excessive traffic.
  - **Comprehensive Audit Logs**: Track every single query with daily summaries and detailed execution history.
- **Customization**:
  - **Custom SQL Tools**: Define domain-specific SQL queries (e.g., `calculate_user_churn`) and DML statements to be exposed to the AI agent as pre-packaged tools.
