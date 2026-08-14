# Access Management

Use access management to decide who can administer hs-sql-agent and what each MCP client may reach.

## MCP keys

Each MCP key selects one user database and can restrict:

- expiry;
- allowed MCP and custom tools;
- table access;
- CORS origins;
- inherited, custom, or unlimited authenticated-key request quotas.

The plaintext key is shown once. Save it immediately; only its prefix and secure hash are retained.

[![MCP key management screen](assets/mcp-key.png)](assets/mcp-key.png)

[![MCP key issue screen](assets/issued-key.png)](assets/issued-key.png)
### Key actions

| Action | Use it when |
| --- | --- |
| Edit | Restrictions or metadata must change without replacing the secret |
| Duplicate | A new independent key should start with the same restrictions |
| Rotate | A replacement secret is needed for the same client or workload |
| Revoke | Access must stop immediately |

Rotation can keep the old key valid for a grace period of up to 1,440 minutes. Only active, unexpired keys can be rotated.

Revocation, expiry, database/CORS/whitelist changes, and tool permission changes are enforced on subsequent requests without waiting for the old validation-cache entry to expire. Published Custom Tools also recheck the current allowlist when an existing MCP session invokes them.

The key list shows its effective active, expired, or revoked state; database/provider; expiration; allowed tools; and effective request-quota mode. Keys expiring within seven days are highlighted in the Admin Panel.

### Request quota modes

| Mode | Behavior |
| --- | --- |
| `Inherit` | Use the default quota from the runtime security policy |
| `Custom` | Use this key's request count and window |
| `Unlimited` | Disable only this key's authenticated request quota |

`Unlimited` does not bypass IP throttling, SQL concurrency, row limits, timeouts, DML safeguards, table restrictions, or tool permissions.

## Roles and permissions

Roles grant actions such as `view`, `create`, `edit`, `delete`, and `revoke` for Admin routes. Grant only the actions required for the member's job; backend authorization remains authoritative even when a control is hidden in the UI.

[![Role and permission management screen](assets/role-mgm.jpeg)](assets/role-mgm.jpeg)

Role changes are fail-safe:

- an operation cannot leave the system with zero active SuperUsers;
- an unknown role ID rejects the whole account update instead of partially applying it;
- deleting a role reports dependent accounts and requires explicit handling;
- changing role permissions or membership invalidates affected users' existing authorization.

## Users

Create a member account, assign one or more roles, and revise those assignments when responsibilities change. Email is a case-insensitive unique sign-in identity; username is a display name and does not have to be unique. Permission-driven navigation updates after sign-in, sign-out, and token refresh.

Accounts can be Active, Disabled, Locked, or Pending Password Change. Disabling or deleting an account, changing its roles, resetting its password, or signing it out everywhere invalidates existing access and refresh tokens without waiting for their normal expiry. The user list supports server-side search, pagination, status/role filtering, and shows creation, last-login, and session state.

[![User management screen](assets/user-mgm.jpeg)](assets/user-mgm.jpeg)

## Account and sessions

The Account page lets a signed-in user change username, email, or password. A password change requires the current password and signs out active sessions. Users can review session creation time, last activity, IP address, and user agent, then revoke one session or every other session. Administrators can sign out all sessions for a selected account.

Refresh tokens rotate after use and are one-time-use. Reusing an old refresh token can revoke its token family and creates a security event.

Forgot Password returns the same public response whether an account exists or not. Its reset token is random, expiring, one-time-use, and only stored as a hash. Delivery uses SMTP when configured; a successful reset invalidates existing sessions. See [[Configuration|Configuration#password-reset-and-smtp]].

## OIDC and MFA

OIDC SSO supports claim mapping, external-role mapping, verified-email enforcement, and optional automatic account provisioning while retaining a local break-glass administrator. Active Directory deployments should normally use an OIDC-capable identity provider; direct LDAP binding is not included.

Local MFA uses standard six-digit, 30-second TOTP. Enrollment displays a QR code generated locally in the browser, plus a manual setup key. MFA is enabled only after the first authenticator code is verified. Ten one-time recovery codes are shown once and stored as hashes. Privileged roles can require MFA enrollment, and sign-in uses a short-lived challenge before the normal application session is issued.

See [[Security Governance|Security-Governance]] for server-enforced SQL policy and [[API Reference|API-Reference]] for access-management endpoints.
