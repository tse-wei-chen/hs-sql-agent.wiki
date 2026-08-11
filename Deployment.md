# Deployment

Use the supplied Docker image and Compose file for a standalone service. See [[Distributed Deployment|Distributed-Deployment]] when multiple replicas must share enforcement state.

## Single-instance deployment

Prerequisites are Docker and Docker Compose.

```bash
git clone https://github.com/tse-wei-chen/hs-sql-agent.git
cd hs-sql-agent
cp .env.example .env
```

Replace `HMAC_KEY` and `JWT_KEY` with unique secrets of at least 32 UTF-8 bytes, then start the service:

```bash
docker compose up -d
docker compose logs -f
```

- Admin Panel: `http://localhost:8080`
- MCP endpoint: `http://localhost:8080/mcp`
- REST API: `http://localhost:8080/api/*`

The default topology uses SQLite and in-process Memory providers. See [[Getting Started|Getting-Started]] for first-time Admin and client setup.

## Prometheus networking

Prometheus metrics use a separate listener on port `9000` by default. The supplied Compose file exposes this port only to the container network, which is sufficient when the scraper runs on that network. To allow a Prometheus server outside Docker to connect, explicitly publish it:

```yaml
ports:
  - "8080:8080"
  - "9000:9000"
```

Do not publish the metrics listener to an untrusted network without an appropriate firewall, private network, or authenticated reverse proxy.

## Persistence and backup

Compose mounts `./data` at `/app/data`; the default Admin/Auth database is `./data/hsqlagent.db` on the host. Back it up before upgrades or provider migration.

User-database backups are independent from the internal Admin/Auth database.

## Reverse proxy

Terminate TLS at the ingress and forward requests to port 8080. Preserve the original host, protocol, and client address.

```nginx
location / {
    proxy_pass http://hs-sql-agent:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

The IP limiter reads `HttpContext.Connection.RemoteIpAddress`. Configure ASP.NET Core Forwarded Headers with explicit trusted proxies; never trust forwarded headers from arbitrary clients.

## Updating

1. Back up the Admin/Auth database.
2. Review configuration and migration changes.
3. Keep the previous image tag available.
4. Pull and restart:

```bash
docker compose pull
docker compose up -d
docker compose logs -f
```

Application rollback can reuse an earlier image. Database rollback requires a separate migration plan.

## Production checklist

- Store secrets outside source control.
- Enable TLS and restrict database/Redis network access.
- Configure persistence, backups, monitoring, and recovery tests.
- Pin a release tag instead of `latest`.
- Monitor HTTP 429/503, migration failures, Redis errors, and SQL lease-renewal failures.
- Review operational activity under [[Operations and Audit|Operations-and-Audit]].

The image is published as `ghcr.io/tse-wei-chen/hs-sql-agent:<version>`.
