# 🖥️ Admin Panel

The built-in Admin Panel allows you to monitor operations and manage access without touching a single configuration file. It is built using Nuxt 4, providing a premium, modern experience.

## Dashboard & Auditing
- **Real-time Monitoring**: The operational dashboard allows you to monitor API keys and audit events in real-time.
- **Audit Logs**: Every query executed by an AI agent is logged with metadata. You can view execution history and daily summaries to understand what the AI is doing.

## MCP Key Management
- **Issue Keys**: Generate new access keys for your AI clients instantly.
- **Revoke Access**: Compromised or unneeded keys can be revoked in real-time.
- **Per-Key Connections**: Override global database connection settings for specific keys, allowing you to route different agents to different databases (e.g., a reporting agent to a read-replica, and an admin agent to the primary db).
- **Tool Permissions**: Manage the specific set of allowed MCP tools for each API key.

## Custom Low-Code Tools
Instead of giving the AI raw SQL access to everything, you can define **Custom SQL Tools**. 
- Expose domain-specific operations (e.g., `calculate_churn_rate`, `get_active_users`) to the AI agent as pre-defined functions.
- Prevents the AI from needing to understand complex schemas or write long, error-prone SQL.
