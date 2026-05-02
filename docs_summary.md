# Ghost — Documentation Summary

Source: context7 (`/tryghost/docs`, `/websites/ghost`) — fetched 2026-04-29, updated 2026-04-29

---

## Overview

Ghost is an open-source publishing platform for independent publications, memberships, subscriptions, and newsletters. As of Ghost 6.0, the recommended self-hosting method is Docker Compose.

---

## Installation Methods

### 1. Docker (Recommended for self-hosting — Ghost 6.0+)

The official Docker tooling orchestrates multiple services via Docker Compose:

| Service | Purpose |
|---------|---------|
| `ghost` | Core application |
| `caddy` | Reverse proxy / webserver (TLS termination) |
| `mysql` | Primary database |
| `activitypub` | Social Web / ActivityPub (optional, via profile) |
| `tinybird` | Web analytics (optional, via profile) |

**Quick start:**
```bash
# Pull latest images
docker compose pull

# Start Ghost + Caddy
docker compose up -d --force-recreate ghost caddy
```

### 2. Source Install

Requires Node.js and pnpm (via Corepack):
```bash
# Enable pnpm (run once)
corepack enable pnpm

# Install deps, init DB, set up git hooks, init submodules
pnpm run setup
```

### 3. Ghost-CLI (traditional)

```bash
ghost install --url https://mysite.com --db mysql --dbhost localhost --dbuser ghost --dbname ghost_dev
```

---

## Default Ports

| Service | Port |
|---------|------|
| Ghost app | **2368** |
| MySQL | 3306 |
| Caddy (HTTP) | 80 |
| Caddy (HTTPS) | 443 |
| ActivityPub | 8080 (internal) |

---

## Required Environment Variables

Ghost supports overriding any config value via environment variables. Nested keys use `__` (double underscore) as a separator.

### Core

| Variable | Description | Example |
|----------|-------------|---------|
| `url` | Public URL of the site | `https://mysite.com` |
| `database__client` | DB driver | `mysql` |
| `database__connection__host` | DB hostname | `127.0.0.1` or `mysql` (Docker) |
| `database__connection__port` | DB port | `3306` |
| `database__connection__user` | DB user | `ghost` |
| `database__connection__password` | DB password | *(set securely)* |
| `database__connection__database` | DB name | `ghost_prod` |

### Mail (optional but recommended)

| Variable | Description |
|----------|-------------|
| `mail__transport` | `SMTP` |
| `mail__service` | e.g. `Mailgun`, `Sendgrid` |

### Optional profiles (Docker `.env`)

| Variable | Values |
|----------|--------|
| `COMPOSE_PROFILES` | `analytics`, `activitypub`, or both |
| `ACTIVITYPUB_TARGET` | `activitypub:8080` |

### Headless / API usage

| Variable | Description |
|----------|-------------|
| `GHOST_API_URL` | Ghost instance URL |
| `GHOST_CONTENT_API_KEY` | Content API key |

---

## Database Setup

Ghost requires **MySQL** in production (SQLite is used for development/testing).

**JSON config (`config.production.json`):**
```json
{
  "database": {
    "client": "mysql",
    "connection": {
      "host": "127.0.0.1",
      "port": 3306,
      "user": "your_database_user",
      "password": "your_database_password",
      "database": "your_database_name"
    }
  }
}
```

**Via environment variable overrides:**
```bash
database__connection__host=mysql \
database__connection__user=ghost \
database__connection__password=secret \
database__connection__database=ghost_prod \
node index.js
```

---

## Notable Prerequisites

- **Docker & Docker Compose** (v2) — required for the recommended install path
- **Node.js** — required for source install; check `.nvmrc` or `package.json` for the pinned version
- **pnpm** (via Corepack) — package manager for source installs
- **MySQL 8+** — required for production; Ghost does not support PostgreSQL
- **Caddy** — bundled in Docker Compose; handles TLS automatically via Let's Encrypt
- A public domain with DNS pointing to the host is needed for TLS and ActivityPub to work correctly

---

## Configuration Override Priority

1. Environment variables (highest priority)
2. `config.{NODE_ENV}.json`
3. Default values

```bash
# Example: full env-var-only startup
url=https://mysite.com \
database__connection__host=mysql \
logging__transports='["stdout"]' \
node index.js
```
