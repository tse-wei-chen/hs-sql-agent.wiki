# Admin Panel

Open `http://localhost:8080` to manage user databases, MCP access, runtime safeguards, and audit history.

## First-time setup

1. Create the first administrator and sign in.
2. Register a user database and test the connection.
3. Issue an MCP key for that database.
4. Copy the one-time key value into the MCP client.

## Choose a task

| Goal | Guide |
| --- | --- |
| Issue, rotate, restrict, or revoke an MCP key | [[Access Management|Access-Management]] |
| Create users and assign role permissions | [[Access Management|Access-Management]] |
| Register a user database | [[Databases and Custom Tools|Databases-and-Custom-Tools]] |
| Define parameterized custom SQL tools | [[Databases and Custom Tools|Databases-and-Custom-Tools]] |
| Check runtime health or investigate an event | [[Operations and Audit|Operations-and-Audit]] |
| Configure query, DML, quota, or concurrency safeguards | [[Security Governance|Security-Governance]] |

The Admin Panel controls application state; it does not replace the human approval prompt used by DML tools. An AI client cannot use Admin permissions to bypass MCP Elicitation.

## Related references

- [[API Reference|API-Reference]]
- [[MCP Tools Reference|MCP-Tools-Reference]]
- [[Configuration|Configuration]]
