# Sateb Plugin — Stremio Addon Stack

Self-hosted Stremio addon stack with Real-Debrid, deployed with Docker Compose on any VPS or dedicated server.

## Architecture

```
Stremio --> Caddy (HTTPS) --> Comet --> Zilean (DMM hashes)
                                    --> Jackett (trackers)
                                    --> StremThru (local) --> Real-Debrid
```

## Services

| Service | Description |
|---|---|
| **Comet** | Main addon — search and streaming |
| **Comet PostgreSQL** | Comet cache database |
| **StremThru** | Local gateway between Comet and debrid services |
| **Zilean** | DMM hash indexer with IMDB matching |
| **Zilean PostgreSQL** | Indexed torrents database |
| **Jackett** | Tracker indexer |
| **FlareSolverr** | Cloudflare bypass for protected trackers |
| **MediaFlow Proxy** | Streaming proxy (internal only) |
| **Caddy** | Reverse proxy with automatic HTTPS (Let's Encrypt) |

## Requirements

- A VPS or server with Linux (Ubuntu 22.04+ recommended)
- Minimum 4 vCores, 4 GB RAM, 50 GB SSD
- Docker and Docker Compose installed
- A domain with two DNS A records pointing to the server IP (no Cloudflare proxy)

## Quick Start (3 steps)

### 1. Clone and run setup

```bash
git clone https://github.com/alexruperez/sateb-plugin.git
cd sateb-plugin
./setup.sh
```

The setup script will ask you for:
- Your two domains (e.g. `comet.yourdomain.com` and `jackett.yourdomain.com`)
- An admin password for the web panels
- Your timezone

It will automatically generate service credentials, configure the Caddyfile, and create your `.env` file with mode `0600`. Caddy Basic Auth protects Comet's configuration, administration and API-documentation routes, plus the Jackett panel.

### 2. Start the stack

```bash
sudo docker compose up -d
```

The first startup takes 1-2 hours while Zilean indexes DMM hashes and IMDB data. You can monitor progress with:

```bash
sudo docker compose logs -f zilean
```

### 3. Get the Jackett API key

Once the stack is running:

1. Open `https://your-jackett-domain` in your browser (use the admin credentials from setup)
2. Copy the API key shown at the top of the Jackett page
3. Paste it in your `.env` file:
   ```
   JACKETT_API_KEY=your_key_here
   ```
4. Apply the change:
   ```bash
   sudo docker compose up -d --no-deps comet
   ```

That's it! Go to `https://your-comet-domain/configure` to set up Stremio.

## Stremio Configuration

1. Open `https://your-comet-domain/configure` (requires the Caddy Basic Auth credentials created at setup)
2. Configure resolutions, languages, and your Real-Debrid API key
3. Click **Install**

For torrent mode (without Real-Debrid): install the addon a second time without an API key and with "Enable Torrent Mode" enabled.

### Comet routes protected by Caddy

Caddy Basic Auth protects these Comet routes, including their matching path variants:

- `/configure*`
- `/{b64config}/configure` and its subpaths (the encoded-config route)
- `/admin*`
- `/docs*`
- `/openapi.json`
- `/redoc*`
- `/swagger*`

This protection is enforced at the reverse proxy and remains in place independently of Cloudflare.

### Optional native Comet authentication

`CONFIGURE_PAGE_PASSWORD` is optional and unset by default. If enabled in the existing `.env`, Comet adds an `/s/<token>` prefix to newly generated manifest URLs. This is an additional check, not a replacement for Caddy Basic Auth. Existing Stremio installations may keep using their old URLs, so reinstall each affected addon from the configuration page after enabling the native password.

### Update an existing installation without resetting it

Do **not** rerun `setup.sh` on a deployed stack: it can regenerate credentials and overwrite local configuration. Keep the existing domains, Caddy Basic Auth hashes, Compose credentials and `.env` values.

1. Back up `Caddyfile`, `docker-compose.yml` and `.env` to a private location; preserve `.env` permissions (normally `0600`). Never commit `.env`.
2. Update the repository, then merge the Caddy matcher changes into the existing `Caddyfile` if it contains custom domains or credentials. Do not replace `.env` with `.env.example` and do not regenerate existing credentials.
3. Validate before applying:
   ```bash
   sudo docker compose config -q
   sudo docker compose run --rm --no-deps --entrypoint caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
   ```
4. Recreate only Caddy so Docker refreshes the bind mount and Caddy reads the updated file:
   ```bash
   sudo docker compose up -d --no-deps --force-recreate caddy
   ```
   A plain `docker compose restart caddy` may leave a file bind mount attached to its previous inode.
5. Confirm Caddy and Comet are running, then check an unauthenticated request to `https://your-comet-domain/openapi.json` returns `401`.

If you intentionally add or change `CONFIGURE_PAGE_PASSWORD`, also recreate Comet with `sudo docker compose up -d --no-deps comet` and reinstall the affected Stremio addons to adopt their new manifest URLs.

## Common Operations

### Update all images

```bash
sudo docker compose pull
sudo docker compose up -d
sudo docker image prune -f
```

### Restart a single service

```bash
sudo docker compose restart comet
```

### Apply .env changes to a service

```bash
sudo docker compose up -d --no-deps comet
```

### View logs

```bash
sudo docker compose logs -f comet
sudo docker compose logs -f stremthru
sudo docker compose logs --tail 20 zilean
```

### Check status

```bash
sudo docker compose ps
curl -s https://YOUR_COMET_DOMAIN/health
```

### Monitor Zilean indexing

```bash
sudo docker compose exec zilean-postgres psql -U zilean -c "SELECT COUNT(*) FROM \"Torrents\";"
```

## Manual Setup (without setup.sh)

If you prefer to configure everything manually:

1. Copy `.env.example` to `.env`
2. Generate passwords with `openssl rand -hex 16` and fill them in
3. Generate a bcrypt hash: `docker run --rm caddy:2-alpine caddy hash-password --plaintext 'your_password'`
4. Edit `Caddyfile`: replace `comet.example.com` / `jackett.example.com` with your domains, and add the bcrypt hash to the basicauth blocks
5. Run `sudo docker compose up -d`

## Security Notes

- Caddy manages HTTPS automatically via Let's Encrypt
- `/configure`, `/{config}/configure`, `/admin`, `/docs`, `/openapi.json`, `/redoc` and `/swagger` on Comet are protected with Caddy basicauth. Comet's optional native `CONFIGURE_PAGE_PASSWORD` adds a second check when explicitly enabled.
- Enabling Comet's native password also adds `/s/<token>` to newly generated Stremio manifest URLs. On an existing installation, reinstall the add-on from `/configure` after enabling it; otherwise previously installed manifest URLs may stop working.
- Jackett is protected with global basicauth
- MediaFlow is only accessible inside the Docker network
- StremThru is only accessible inside the Docker network; it does not publish ports or require a domain/TLS
- Comet uses the local `http://stremthru:8080` endpoint instead of depending on a public StremThru instance
- `PROXY_DEBRID_STREAM_DEBRID_DEFAULT_APIKEY` is empty — each user provides their own Real-Debrid key
- Comet's admin dashboard password regenerates on each restart (check logs or set `ADMIN_DASHBOARD_PASSWORD` in `.env`)

## Security Acknowledgments

Thanks to **FB Ari Suryo DP – [djava.cc](https://djava.cc)** for responsibly reporting an authentication bypass in the Caddy configuration protecting the Comet configuration interface.

## Important Notes

- **Background Scraper** pre-caches popular content every hour for instant searches
- **Zilean** re-indexes DMM hashes automatically every hour
- **FlareSolverr** cannot bypass all Cloudflare challenges — some trackers may fail
- First search may show "Scraping in progress" — this is normal, subsequent searches are instant
- `docker compose up -d <service>` without `--no-deps` may recreate dependencies — always use `--no-deps`
- `docker compose restart` does NOT apply .env/compose changes — use `up -d --no-deps` instead

## Troubleshooting

### Containers won't start

```bash
sudo docker compose ps       # Check which services are unhealthy
sudo docker compose logs <service>  # Read the error logs
```

### Zilean stuck or rate-limited

The DMM server rate-limits by IP. If Zilean keeps failing:

```bash
# Temporarily disable DMM scraping
sudo docker compose exec zilean sh -c 'export Zilean__Dmm__EnableScraping=false'
sudo docker compose restart zilean

# Wait a few hours, then re-enable
sudo docker compose restart zilean
```

### No search results in Stremio

1. Check that Zilean has finished indexing (see "Monitor Zilean indexing" above)
2. Verify the Jackett API key is set in `.env`
3. Check Comet logs: `sudo docker compose logs comet | grep -E "Zilean|Jackett"`

### SSL certificate issues

Make sure your domains point to the server IP with DNS only (no Cloudflare proxy). Caddy needs direct access to issue Let's Encrypt certificates.
