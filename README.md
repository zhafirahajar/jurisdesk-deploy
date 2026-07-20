# jurisdesk-deploy

Docker Compose setup for the JurisDesk backend and frontend.

## Layout

This repo expects `jurisdesk-backend/` and `jurisdesk-frontend/` checked out
as sibling folders next to this one:

```
some-parent-folder/
  jurisdesk-deploy/       <- this repo
  jurisdesk-backend/
  jurisdesk-frontend/
```

Postgres runs as its own container in this stack, dedicated to jurisdesk and
isolated from any other project's Postgres (e.g. pilarix-deploy's).

## Usage

```bash
cp .env.example .env   # then edit secrets
docker compose up -d --build
```

To seed the first admin user (once, after the backend is up):

```bash
docker compose exec backend npx prisma db seed
```

## Services

- **postgres** — `postgres:15`, dedicated to jurisdesk, data persisted in the
  `postgres_data` volume.
- **backend** — builds from `../jurisdesk-backend`, waits for postgres to be
  healthy, runs `prisma migrate deploy` then starts the NestJS app on
  `${BACKEND_PORT:-3000}`.
- **frontend** — builds from `../jurisdesk-frontend` (Vite + Nginx), served on
  `${FRONTEND_PORT:-8080}`.
- **cloudflared** — Cloudflare Tunnel connector, exposes `frontend`/`backend`
  publicly under `karsawira.com` without opening any router ports.

## Public access via Cloudflare Tunnel

karsawira.com's DNS must already be on Cloudflare (it is, since
cloudflare-pilardwijaya already tunnels another project on this domain).

1. Go to **Cloudflare Zero Trust dashboard** → **Networks → Tunnels** →
   **Create a tunnel** → name it e.g. `jurisdesk`.
2. On the "Install connector" step, copy the tunnel token (a long string
   after `--token` in the sample `cloudflared` command). Put it in `.env` as
   `CLOUDFLARE_TUNNEL_TOKEN`.
3. Still in the dashboard, add two **Public Hostnames** to this tunnel. Both
   must be **single-level** subdomains of `karsawira.com` — Cloudflare's free
   Universal SSL cert covers `karsawira.com` and `*.karsawira.com` only, not a
   second-level subdomain like `api.jurisdesk.karsawira.com` (that hostname
   will show "not covered by a certificate" and fail with
   `ERR_SSL_VERSION_OR_CIPHER_MISMATCH`):
   | Subdomain | Domain | Path | Service | Type |
   |---|---|---|---|---|
   | `jurisdesk` | `karsawira.com` | — | `http://jurisdesk-frontend:80` | HTTP |
   | `jurisdesk-api` | `karsawira.com` | — | `http://jurisdesk-backend:3000` | HTTP |

   Cloudflare creates the DNS records automatically. The `jurisdesk-frontend`
   / `jurisdesk-backend` hostnames resolve because `cloudflared` shares the
   `jurisdesk-net` docker network with them — no host ports involved.
4. Confirm `.env` has:
   ```
   CORS_ORIGIN=https://jurisdesk.karsawira.com
   VITE_API_URL=https://jurisdesk-api.karsawira.com
   ```
5. `docker compose up -d --build` (rebuilds the frontend with the new
   `VITE_API_URL` baked in, and starts `cloudflared`).

Once live, `https://jurisdesk.karsawira.com` and
`https://jurisdesk-api.karsawira.com` should both resolve through the tunnel.
`BACKEND_PORT` / `FRONTEND_PORT` still work for LAN-only access via the NAS
IP if needed for debugging.
