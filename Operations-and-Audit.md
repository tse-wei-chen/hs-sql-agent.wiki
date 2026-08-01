# Operations and Audit

Use the operational pages to check key health, inspect recent activity, investigate failures, and update runtime safeguards.

## Dashboard

The dashboard summarizes total, active, and revoked keys together with recent audit outcomes. Security signals and quick actions provide a starting point for routine checks.

[![Admin Panel operational overview](assets/overview.jpeg)](assets/overview.jpeg)

## Audit explorer

Audit events cover MCP execution and administration changes. Filters can narrow results by action, keyword, date, outcome, actor, database, MCP key, or tool.

An event may include request and session identity, duration, returned or affected rows, approval status, error category, and a normalized query or DML definition.

[![Audit log explorer](assets/audit.jpeg)](assets/audit.jpeg)

Use audit data to answer three questions:

1. What operation ran?
2. Which identity and database were involved?
3. Was it allowed, declined, rejected by policy, or failed during execution?

## Security policy

Runtime query limits, SQL timeout, DML safeguards, default key quotas, and SQL concurrency are edited under **Runtime > Security Policy**. The Admin database stores the authoritative values.

See [[Security Governance|Security-Governance]] for defaults and enforcement order. For multi-replica propagation, see [[Distributed Deployment|Distributed-Deployment]].
