# CLAUDE.md — Stremio Addon Stack Context

## Project Overview

Self-hosted Stremio addon stack deployed with Docker Compose. Provides torrent search via Zilean (DMM hashes) + Jackett (tracker indexer) with Real-Debrid integration for instant cached streaming.

## Infrastructure

- **Server**: Any VPS or dedicated server with Linux (Ubuntu 22.04+ recommended)
- **Minimum specs**: 4 vCores, 4 GB RAM, 50 GB SSD
- **Domain**: Your domain with DNS pointing to the server (DNS only, no Cloudflare proxy)
- **Project dir**: wherever you cloned this repo

## Architecture

```
Stremio Client
    |
Caddy (:80/:443, auto HTTPS via Let's Encrypt)
    |-- comet.yourdomain.com --> Comet (:8000)
    |       |-- Zilean (:8181) --> Zilean PostgreSQL (:5432)
    |       |-- Jackett (:9117) <-- FlareSolverr (:8191)
    |       |-- StremThru (:8080) --> Real-Debrid
    |       '-- Comet PostgreSQL (:5432)
    '-- jackett.yourdomain.com --> Jackett (:9117) [basicauth protected]

MediaFlow (:8888) -- internal only, no public access
```

## Services (9 containers)

| Service | Image | Port | Purpose |
|---|---|---|---|
| comet | g0ldyy/comet:latest | 8000 | Main addon — search + streaming |
| comet-postgres | postgres:16-alpine | 5432 | Comet cache DB |
| stremthru | muniftanjim/stremthru:0.103.2 | 8080 | Local gateway to debrid services |
| zilean | ipromknight/zilean:latest | 8181 | DMM hash indexer with IMDB matching |
| zilean-postgres | postgres:16-alpine | 5432 | Zilean torrents DB |
| jackett | linuxserver/jackett:latest | 9117 | Tracker indexer |
| flaresolverr | ghcr.io/flaresolverr/flaresolverr:latest | 8191 | Cloudflare bypass for protected trackers |
| mediaflow | mhdzumair/mediaflow-proxy:latest | 8888 | Stream proxy (internal, not exposed publicly) |
| caddy | caddy:2-alpine | 80/443 | Reverse proxy with automatic HTTPS |

## Key Files

- `docker-compose.yml` — all services, env vars (contains `CHANGE_ME_*` placeholders)
- `Caddyfile` — reverse proxy config with basicauth
- `README.md` — setup and usage documentation

## Comet Environment Variables (validated against source code)

All env vars are defined in Comet's source (`/app/comet/core/models.py`, class `AppSettings`). Key ones in use:

```
FASTAPI_HOST, FASTAPI_PORT, FASTAPI_WORKERS
DATABASE_TYPE ("postgresql"), DATABASE_URL ("user:pass@host:port/db")
SCRAPE_ZILEAN ("true"), ZILEAN_URL
SCRAPE_JACKETT ("true"), JACKETT_URL, JACKETT_API_KEY
PROXY_DEBRID_STREAM ("true"), PROXY_DEBRID_STREAM_PASSWORD
PROXY_DEBRID_STREAM_DEBRID_DEFAULT_SERVICE ("realdebrid")
PROXY_DEBRID_STREAM_DEBRID_DEFAULT_APIKEY ("" — empty, no fallback)
STREMTHRU_URL ("http://stremthru:8080" — internal Docker network)
BACKGROUND_SCRAPER_ENABLED ("true"), BACKGROUND_SCRAPER_CONCURRENT_WORKERS
BACKGROUND_SCRAPER_INTERVAL, BACKGROUND_SCRAPER_MAX_MOVIES_PER_RUN
BACKGROUND_SCRAPER_MAX_SERIES_PER_RUN
ADDON_NAME
```

### Variables that DO NOT exist in Comet (do not use):
- `MEDIAFLOW_PROXY_URL` — not a real variable
- `DEBRID_STREAM_PROXY_URL` — not a real variable
- `CACHE_TTL` — not a real variable
- `ZILEAN_TAKE_FIRST` — not a real variable
- `SCRAPE_ZILEAN` accepts: `true`, `false`, `"both"`, `"live"`, `"background"`

### Comet database config:
- `DATABASE_TYPE: "postgresql"` — accepts: postgresql, postgres, pgsql, psql, sqlite
- `DATABASE_URL` format: `username:password@hostname:port/database`
- Previous SQLite setup caused "database is locked" errors with multiple workers

## Zilean Configuration

Connection string format:
```
Host=zilean-postgres;Port=5432;Database=zilean;Username=zilean;Password=XXX;Timeout=30;Command Timeout=3600;Keepalive=30
```

- `Command Timeout=3600` — needed for long DMM indexing operations
- DMM sync runs every hour at XX:00 UTC
- First indexing: downloads IMDB basics (~1.3M entries), then DMM hashlists, then fuzzy matches torrents to IMDB
- Full indexing takes 1-2 hours
- DMM hashlists are downloaded from debridmediamanager.com (not GitHub directly)

## Security

- Caddy handles all HTTPS (Let's Encrypt).
- Caddy Basic Auth protects Comet's `/configure*`, `/{b64config}/configure` (including subpaths), `/admin*`, `/docs*`, `/openapi.json`, `/redoc*`, and `/swagger*` routes. The encoded-config route is matched separately with `^/[^/]+/configure(?:/.*)?$`.
- Jackett is protected with Basic Auth on all routes.
- Comet's native `CONFIGURE_PAGE_PASSWORD` is optional and unset by default. Enabling it adds `/s/<token>` to newly generated manifest URLs; existing Stremio addons must be reinstalled to adopt those URLs. Keep Caddy Basic Auth enabled either way.
- MediaFlow is only accessible within the Docker network (no Caddyfile entry).
- StremThru is only accessible within the Docker network; port 8080 is not published.
- Comet sends debrid requests to the local StremThru instance instead of a public endpoint.
- `PROXY_DEBRID_STREAM_DEBRID_DEFAULT_APIKEY` is empty — users must provide their own RD key.
- Admin dashboard password regenerates on each restart (check logs or set `ADMIN_DASHBOARD_PASSWORD`).
- Headers: `-Server`, `X-Content-Type-Options nosniff`, `X-Frame-Options DENY`, `Referrer-Policy no-referrer`.

## Docker Operations

### Safe operations:
```bash
sudo docker compose restart <service>    # Restart without recreating
sudo docker compose logs -f <service>    # Follow logs
sudo docker compose ps                   # Check status
```

### Apply config changes to a single service:
```bash
sudo docker compose up -d --no-deps <service>   # Only recreates that service
```

### Update Caddy safely on an existing installation:

- Back up `Caddyfile`, `docker-compose.yml`, and `.env` privately first. Preserve existing domains, Basic Auth hashes, credentials, and `.env`; do not rerun `setup.sh` or copy `.env.example` over `.env`.
- Merge only the required matcher changes into a customized `Caddyfile`.
- Validate, then recreate Caddy so its file bind mount is refreshed:
  ```bash
  sudo docker compose config -q
  sudo docker compose run --rm --no-deps --entrypoint caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
  sudo docker compose up -d --no-deps --force-recreate caddy
  ```
- A plain `docker compose restart caddy` may retain a stale file bind mount. Verify Caddy and Comet status and confirm the protected docs route returns `401` without credentials.

### Update images:
```bash
sudo docker compose pull
sudo docker compose up -d
sudo docker image prune -f
```

### DANGEROUS — avoid unless necessary:
```bash
sudo docker compose up -d <service>      # WITHOUT --no-deps: may recreate dependencies!
sudo docker compose down -v              # Destroys ALL volumes including databases
```

## Lessons Learned

1. **Comet scrapers require explicit activation**: Setting `ZILEAN_URL` alone is NOT enough. Must also set `SCRAPE_ZILEAN: "true"`. Same for Jackett.

2. **`docker compose up -d <service>` recreates dependencies**: If the compose file changed, Docker may recreate dependent services too. Always use `--no-deps` to avoid this.

3. **`docker compose restart` does NOT apply compose file changes**: It only restarts the existing container. Use `up -d --no-deps` to apply new env vars.

4. **SQLite + multiple workers = "database is locked"**: Comet with SQLite and FASTAPI_WORKERS>1 causes locking errors. Solution: use PostgreSQL.

5. **Zilean DMM rate limiting**: The DMM hashlists server (debridmediamanager.com) rate limits by IP. Retrying every hour makes it worse. Solution: disable scraping temporarily (`Zilean__Dmm__EnableScraping: "false"`), wait hours, then re-enable.

6. **FlareSolverr limitations**: Cannot bypass all Cloudflare challenges. Some tracker pages may fail. This is expected.

7. **Comet "Scraping in progress" message**: Normal for first-time searches. Background Scraper pre-caches popular content. Subsequent searches are instant (cached in PostgreSQL).

8. **Comet's PROXY_DEBRID_STREAM vs MediaFlow**: The built-in proxy (`PROXY_DEBRID_STREAM: "true"`) is preferred for single-addon setups. MediaFlow is only needed for multi-addon or advanced HLS/DASH proxying.

9. **Alpine containers use BusyBox**: grep doesn't support `--include`. Use `grep -rn "pattern" /path/ -l` instead.

10. **PostgreSQL healthcheck timing**: First initialization can take >2 minutes on slow disk. Use `start_period: 60s` and `retries: 30` in healthcheck to avoid false unhealthy status.

11. **Comet debrid requests use StremThru**: Keep `STREMTHRU_URL=http://stremthru:8080` and the local StremThru service enabled. No public StremThru domain, TLS certificate, or host port is required.

## Useful Commands

```bash
# Check Zilean indexing progress
sudo docker compose exec zilean-postgres psql -U zilean -c "SELECT COUNT(*) FROM \"Torrents\";"

# Check Comet startup config
sudo docker compose logs comet | grep -E "Database|Zilean|Jackett|Debrid Stream Proxy"

# Disk usage
df -h /
sudo docker system df

# Test stream search (replace BASE64_CONFIG with your encoded config)
curl -s "https://YOUR_COMET_DOMAIN/BASE64_CONFIG/stream/movie/tt0499549.json" | python3 -m json.tool

# Health checks
curl -s https://YOUR_COMET_DOMAIN/health
sudo docker compose exec -T comet python -c "import urllib.request; print(urllib.request.urlopen('http://stremthru:8080/v0/health', timeout=5).read().decode())"
```
