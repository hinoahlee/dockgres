# 🐘 dockgres

One self-hosted Postgres in Docker, shared by all your apps.
Each app gets its **own database + owner role**, and consumes a single `DATABASE_URL`.

- 🧩 **Image:** `pgvector/pgvector:0.8.1-pg17` (Postgres 17 + `vector`)
- 🌐 **Locale:** `C.UTF-8`
- 🔒 **Port:** `127.0.0.1:5432` only

```
┌──────────── host / VPS ────────────┐
│                                    │
│  app (pnpm dev) ──► localhost:5432 │
│                         │          │
│  app container ──► postgres:5432   │
│   (shared-pg network)   │          │
│                         ▼          │
│              ┌──────────────────┐  │
│              │ postgres         │  │
│              │  ├─ db: app_a    │  │
│              │  ├─ db: app_b    │  │
│              │  └─ db: …        │  │
│              └──────────────────┘  │
└────────────────────────────────────┘
```

## 📋 Requirements

- Docker + Docker Compose
- bash + `openssl` (Windows: WSL or Git Bash)

## 🚀 Quickstart

```bash
cp .env.example .env              # then set a strong POSTGRES_PASSWORD
docker compose up -d
./scripts/add-app.sh myapp
```

Copy the printed `DATABASE_URL` into your app's `.env`. Done.

## ➕ Add an app

```bash
./scripts/add-app.sh myapp
```

Creates a database + owner user with a random password, enables `vector`, and writes `apps/myapp.env`:

```
DATABASE_URL=postgres://myapp:<generated>@localhost:5432/myapp
DATABASE_URL_INTERNAL=postgres://myapp:<generated>@postgres:5432/myapp
```

| Variable                | Use it when the app runs…                    |
| ----------------------- | -------------------------------------------- |
| `DATABASE_URL`          | on the host (e.g. `pnpm dev`)                |
| `DATABASE_URL_INTERNAL` | in a container on the `shared-pg` network    |

💡 `apps/*.env` is gitignored and `chmod 600`.

## ➖ Remove an app

```bash
./scripts/remove-app.sh myapp
```

⚠️ Drops the database, the user, and `apps/myapp.env`. **Irreversible.** Open connections to the database are terminated first — stop the app beforehand.

## ☁️ Deploy to a VPS

```bash
git clone <this-repo> dockgres
cd dockgres
cp .env.example .env              # set a strong POSTGRES_PASSWORD
docker compose up -d
./scripts/add-app.sh <app>
```

Then join each app to the shared network in **its own** `docker-compose.yml`:

```yaml
services:
  api:
    environment:
      DATABASE_URL: ${DATABASE_URL}   # use the DATABASE_URL_INTERNAL value
    networks:
      - shared-pg

networks:
  shared-pg:
    external: true
```

The app reaches the database at `postgres:5432` via Docker DNS.

⚠️ Bumping the image tag doesn't upgrade installed extensions. Run per database:

```sql
ALTER EXTENSION vector UPDATE;
```

## 🔒 Security

- ✅ Port bound to `127.0.0.1` — never exposed publicly.
- ✅ One owner role per app — a leaked credential can't read other apps.
- ✅ `.env` (superuser) and `apps/*.env` (per-app) are gitignored.

## 🚫 Not included

| Missing          | Why / what to do                                                                 |
| ---------------- | -------------------------------------------------------------------------------- |
| Backups          | Cron `pg_dump` per database → ship offsite (S3, B2). Outgrown it? Try Supabase / Neon / RDS. |
| Other extensions | Only `vector` ships. Build a custom image `FROM pgvector/pgvector:0.8.1-pg17`.   |
| TLS              | Traffic stays on localhost or a private Docker network.                          |
| PgBouncer        | Not needed at small scale.                                                       |
