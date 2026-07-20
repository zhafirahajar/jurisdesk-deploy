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
