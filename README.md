# Sateb Plugin — Stremio Addon Stack

Self-hosted Stremio addon stack with Real-Debrid, deployed with Docker Compose on any VPS or dedicated server.

## Architecture

```
Stremio --> Caddy (HTTPS) --> Comet --> Zilean (DMM hashes)
                                    --> Jackett (trackers)
                                    --> Real-Debrid (cache/streaming)
```

## Services

| Service | Internal Port | Description |
|---|---|---|
| **Comet** | 8000 | Main addon — search and streaming |
| **Comet PostgreSQL** | 5432 | Comet cache database |
| **Zilean** | 8181 | DMM hash indexer with IMDB matching |
| **Zilean PostgreSQL** | 5432 | Indexed torrents database |
| **Jackett** | 9117 | Tracker indexer |
| **FlareSolverr** | 8191 | Cloudflare bypass for protected trackers |
| **MediaFlow Proxy** | 8888 | Streaming proxy (internal, no public access) |
| **Caddy** | 80/443 | Reverse proxy with automatic HTTPS (Let's Encrypt) |

## Requirements

- A VPS or server running Linux (Ubuntu 22.04+ recommended)
- Minimum 4 vCores / 4 GB RAM / 50 GB SSD
- Docker + Docker Compose installed
- A domain with DNS pointing to the server (DNS only, no Cloudflare proxy)

## Initial Setup

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/sateb-plugin.git
cd sateb-plugin
```

### 2. Generate passwords

Generate random passwords for the services. You can use:

```bash
openssl rand -hex 16
```

### 3. Configure docker-compose.yml

Replace all `CHANGE_ME_*` values in `docker-compose.yml`:

| Variable | Where it appears | Description |
|---|---|---|
| `CHANGE_ME_COMET_DB_PASSWORD` | comet + comet-postgres | PostgreSQL password for Comet |
| `CHANGE_ME_ZILEAN_DB_PASSWORD` | zilean + zilean-postgres | PostgreSQL password for Zilean |
| `CHANGE_ME_JACKETT_API_KEY` | comet | Jackett API key (obtained from the Jackett panel) |
| `CHANGE_ME_PROXY_PASSWORD` | comet | Debrid stream proxy password |
| `CHANGE_ME_MEDIAFLOW_PASSWORD` | mediaflow | MediaFlow API password |

**Important**: Each database password must match between the service that uses it and the corresponding PostgreSQL container.

### 4. Configure Caddyfile

1. Replace `comet.example.com` and `jackett.example.com` with your actual domains
2. Generate bcrypt hashes for basicauth:

```bash
docker run --rm caddy:2-alpine caddy hash-password --plaintext 'your_password'
```

3. Uncomment and configure the basicauth lines in the `Caddyfile`

### 5. Start everything

```bash
sudo docker compose up -d

# Wait for Zilean to index (~1-2 hours the first time)
sudo docker compose logs -f zilean
```

## Common Operations

### Update images

```bash
sudo docker compose pull
sudo docker compose up -d
sudo docker image prune -f
```

### Restart a service without touching the others

```bash
sudo docker compose restart comet
```

### Apply docker-compose.yml changes to a service

```bash
sudo docker compose up -d --no-deps <service>
```

### View logs

```bash
sudo docker compose logs -f comet
sudo docker compose logs --tail 20 zilean
```

### Check status

```bash
sudo docker compose ps
curl -s https://YOUR_DOMAIN/health
```

### Monitor Zilean indexing

```bash
sudo docker compose exec zilean-postgres psql -U zilean -c "SELECT COUNT(*) FROM \"Torrents\";"
```

### Disk usage

```bash
df -h /
sudo docker system df
```

## Stremio Configuration

1. Go to `https://YOUR_COMET_DOMAIN/configure` (requires basicauth if configured)
2. Set up resolutions, languages, Real-Debrid API key
3. Click **Install**

For torrent mode (without debrid): install the addon a second time without an API key and with "Enable Torrent Mode" enabled.

## Security

- **This repo should be private** if it contains real passwords
- Caddy manages HTTPS automatically via Let's Encrypt
- `/configure` and `/admin` on Comet protected with basicauth
- Jackett protected with global basicauth
- MediaFlow only accessible internally (no Caddyfile entry)
- `PROXY_DEBRID_STREAM_DEBRID_DEFAULT_APIKEY` is empty — each user provides their own API key

## Important Notes

- **Background Scraper** enabled: pre-caches popular content every hour for instant searches
- **Zilean** re-indexes DMM hashes automatically every hour
- **FlareSolverr** required for Cloudflare-protected trackers (may fail with some)
- PostgreSQL and Jackett volumes regenerate on their own, no backup needed
- Comet's admin password regenerates on each restart (check logs or set with `ADMIN_DASHBOARD_PASSWORD`)
- First Zilean indexing downloads IMDB basics (~1.3M entries) + DMM hashlists — takes 1-2 hours
- `docker compose up -d <service>` without `--no-deps` may recreate dependencies — always use `--no-deps`
- `docker compose restart` does NOT apply compose file changes — use `up -d --no-deps` for that
