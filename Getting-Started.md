# 🚀 Getting Started

The easiest way to run **hs-sql-agent** is using Docker Compose. This ensures your configuration is saved and your data persists across restarts via SQLite.

## 1. Setup Configuration

Copy the example environment file:

```bash
cp .env.example .env
```

Edit the `.env` file to set your secret keys. 

> [!CAUTION]
> **Security Note:** Never use example keys in production. Replace `HMAC_KEY` and `JWT_KEY` with unique, 32+ byte strings.

```env
HMAC_KEY=YourMcpHmacSecretKeyHere-AtLeast32Bytes!
JWT_KEY=YourSuperSecretKeyHere-AtLeast32Bytes!
JWT_ISS=HS-Agent
JWT_AUD=HS-Agent-Users
JWT_ACCESS_TOKEN_EXPIRATION_MINUTES=1
JWT_REFRESH_TOKEN_EXPIRATION_DAYS=30
RATE_LIMITING_PERMIT_LIMIT=0
RATE_LIMITING_WINDOW_SECONDS=0
RATE_LIMITING_QUEUE_LIMIT=0
```

## 2. Launch the Application

```bash
docker-compose up -d
```

## 3. Access the Service

- **Admin Panel:** `http://localhost:8080`
- **MCP Endpoint:** `http://localhost:8080/mcp`

## 4. First-time Setup

1. Start the services and open the Admin Panel (`http://localhost:8080`).
2. Create the first admin account and sign in.
3. Go to **MCP Keys** and click `Issue Key`.
4. Copy the **Key Value** (this is only shown once!) and add it to your client config.

## 5. Client Configuration

Add the following to your MCP client configuration (e.g., `claude_desktop_config.json` for Claude Desktop, or your config in Cline/Roo/Cursor):

```json
{
  "mcpServers": {
    "hs-sql-agent": {
      "url": "http://localhost:8080/mcp",
      "headers": {
        "X-MCP-Server-Key": "<YOUR_MCP_KEY>"
      }
    }
  }
}
```
