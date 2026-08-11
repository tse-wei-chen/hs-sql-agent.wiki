# Operations and Audit

Use the operational pages to check key health, inspect recent activity, investigate failures, and update runtime safeguards.

## Dashboard

The dashboard summarizes total, active, expiring, expired, and revoked keys together with recent audit outcomes. Security signals and quick actions provide a starting point for routine checks.

[![Admin Panel operational overview](assets/overview.jpeg)](assets/overview.jpeg)

## Audit explorer

Audit events cover MCP execution and administration changes. Filters can narrow results by action, keyword, date, outcome, actor, database, MCP key, or tool.

An event may include request and session identity, duration, returned or affected rows, approval status, error category, and a normalized query or DML definition.

[![Audit log explorer](assets/audit.jpeg)](assets/audit.jpeg)

Use audit data to answer three questions:

1. What operation ran?
2. Which identity and database were involved?
3. Was it allowed, declined, rejected by policy, or failed during execution?

Audit events are durably persisted before an operation reports success and have stable event IDs for retry safety. If database persistence still fails after retry, the server synchronously appends a redacted event to the durable JSONL fallback configured by `AuditFallbackPath` instead of silently dropping it.

The current filtered result can be exported as CSV or JSON under a separate export permission. Retention supports estimate/dry-run and scheduled archive or deletion; the retention action is itself audited. A zero-day retention period disables automatic retention processing.

## Health and execution metrics

Scheduled database probes are separate from the manual Test Connection action. Each database shows its latest success, latency, consecutive failures, and current health state; probes can be disabled or assigned a different interval.

Runtime metrics include query/DML count, success rate, p50/p95 processing latency, slow queries, and rejection counts for IP, per-key, and SQL-concurrency layers. Views can be filtered by database, tool, key, and time. Per-key activity reports audited MCP tool operations and actual HTTP limiter attempts/rejections; it is not LLM token usage, model quota, or Agent cost.

Prometheus metrics use a separate listener, port `9000` by default. OTLP export is optional. The Prometheus port may remain internal for a colocated scraper or be published when an external Prometheus server must reach it.

## Alerts and external delivery

Database probe failures and other operational events can be delivered to a webhook. The optional SIEM webhook adds signed delivery. Both paths track retry, deduplication, dead-letter state, and delivery status instead of using fire-and-forget delivery.

## Security policy

Runtime query limits, SQL timeout, DML safeguards, default key quotas, and SQL concurrency are edited under **Runtime > Security Policy**. The Admin database stores the authoritative values.

See [[Security Governance|Security-Governance]] for defaults and enforcement order. For multi-replica propagation, see [[Distributed Deployment|Distributed-Deployment]].
