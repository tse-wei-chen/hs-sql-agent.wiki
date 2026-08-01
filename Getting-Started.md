# 🚀 Getting Started

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) & [Docker Compose](https://docs.docker.com/compose/install/)

## Quick Start (Docker Compose)

The easiest way to run hs-sql-agent is using Docker Compose. This ensures your configuration is saved and your data persists across restarts.

### 1. Clone the Repository

```bash
git clone https://github.com/tse-wei-chen/hs-sql-agent.git
cd hs-sql-agent
```

### 2. Setup Configuration

Copy the example environment file:

```bash
cp .env.example .env
```

Edit the `.env` file to set your secret keys:

```env
HMAC_KEY=YourMcpHmacSecretKeyHere-AtLeast32Bytes!
JWT_KEY=YourSuperSecretKeyHere-AtLeast32Bytes!
```

> [!IMPORTANT]
> Never use example keys in production. Replace `HMAC_KEY` and `JWT_KEY` with unique, 32+ byte strings.

### 3. Launch the Application

```bash
docker compose up -d
```

### 4. Access the Service

- **Admin Panel:** `http://localhost:8080`
- **MCP Endpoint:** `http://localhost:8080/mcp`

## First-time Setup in Admin Panel

1. Open `http://localhost:8080` in your browser.
2. Create the first admin account and sign in.
3. Navigate to **DB Management** and add your database connection.
4. Go to **MCP Keys** and click **Issue Key**.
5. Associate the key with your database connection.
6. Copy the **Key Value** (only shown once) — you'll need it for client configuration.

The [[Admin Panel|Admin-Panel]] links to screenshots and task-specific guides for each management area.

## Client Configuration

Add the following to your MCP client configuration:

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

Works with **Claude Desktop**, **VS Code (Cline/Roo)**, and **Cursor**.

## Next Steps

- Use the [[Admin Panel|Admin-Panel]] to choose an administration task.
- Read [[Security Governance|Security-Governance]] before changing SQL or key limits.
- Use [[Troubleshooting|Troubleshooting]] when startup or runtime behavior is unexpected.
- Plan multi-replica storage with [[Distributed Deployment|Distributed-Deployment]].
