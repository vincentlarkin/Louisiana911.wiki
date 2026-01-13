# Self-hosting (NAS / Docker)

This project can be self-hosted on a NAS using Docker. Recommended setup:

- **collector** container: scrapes Caddo911 and writes to SQLite DB
- **web** container: serves the dashboard/API (Gunicorn) and reads the same DB

## Docker (recommended)

### 1) Clone + configure

- Clone the repo on your NAS
- Edit `docker-compose.yml` and change:
  - `CADDO911_AUTH_USER`
  - `CADDO911_AUTH_PASS`

These credentials protect the UI + API.

### 2) Start

```bash
docker compose up -d --build
```

Open:
- `http://<NAS-IP>:3911`

### Data persistence

The SQLite DB is stored in the Docker volume `caddo911-data` at:
- `/data/caddo911.db`

## Serving via Nginx (example: `vincentlarkin.com/caddo911/`)

Yes — run the Docker containers on the NAS, and use Nginx as the public HTTPS front-end.

Key points:
- Nginx should terminate TLS (HTTPS)
- Nginx should reverse-proxy the subpath `/caddo911/` to the app
- The proxy must **strip** the `/caddo911/` prefix when forwarding to the container

Example Nginx snippet:

```nginx
location = /caddo911 { return 301 /caddo911/; }
location /caddo911/ {
  proxy_pass http://127.0.0.1:3911/;
  proxy_http_version 1.1;
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto $scheme;
  proxy_redirect off;
}
```

If you're using a NAS reverse-proxy UI (Synology/QNAP), configure:
- **Source**: `/caddo911/`
- **Destination**: `http://<host>:3911/`

## Security notes (important)

- **Do not expose the app port directly to the public internet**.
  - Prefer: Nginx + HTTPS + auth
  - Or: VPN (WireGuard/Tailscale)
- **Auth options** (configured via environment variables):
  - Basic Auth: `CADDO911_AUTH_USER` / `CADDO911_AUTH_PASS`
  - Token: `CADDO911_AUTH_TOKEN` (send `X-Auth-Token` header)
- `POST /api/refresh` is **disabled by default**.
  - Enable only if needed: `CADDO911_ENABLE_REFRESH_ENDPOINT=1`

## Hardening (what the compose file does)

The provided `docker-compose.yml` uses common hardening defaults:
- runs as non-root
- read-only filesystem + tmpfs
- drops Linux capabilities
- `no-new-privileges`
