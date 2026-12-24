# NextOps Turbine

A containerized application stack for the NextOps Turbine project. Docker Compose runs the frontend, FastAPI backend, and PostgreSQL database as separate services.

## Architecture

```text
Browser
   |
   | http://localhost:8080
   v
Frontend (Nginx + React/Vite) :80
   |
   | /api/* reverse proxy
   v
Backend (FastAPI + Uvicorn) :8000
   |
   | PostgreSQL connection over Docker network
   v
Database (PostgreSQL 16) :5432
```

### Services

| Service | Technology | Purpose |
|---|---|---|
| `frontend` | React, TypeScript, Vite, Nginx | Serves the web UI and proxies `/api/` requests |
| `backend` | FastAPI, Uvicorn, asyncpg | Provides API endpoints and database access |
| `db` | PostgreSQL 16 Alpine | Stores application data |

The frontend is published on host port `8080`. The backend and database are not published directly to the host; they communicate over the Compose network.

## Repository structure

```text
nextops-turbine/
├── .env                    # Local secrets; do not commit
├── .env.example            # Safe environment-variable template
├── .gitignore
├── README.md
├── docker-compose.yml
├── nextops-dashboard/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── ...                 # React/Vite application
├── nextops-query-service/
│   ├── Dockerfile
│   ├── config.py
│   ├── requirements.txt
│   └── ...                 # FastAPI application
└── nextops-database/
    ├── 01-extensions.sql
    ├── 02-telemetry.sql
    └── ...                 # Database initialization scripts
```

## Prerequisites

- Docker Engine with the Compose plugin, or GitHub Codespaces with Docker support.
- Git.
- A terminal opened at the repository root (the folder containing `docker-compose.yml`).

Check Docker:

```bash
docker --version
docker compose version
```

## First-time setup

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd nextops-turbine
```

In GitHub Codespaces, open the repository and make sure the terminal is at `/workspaces/nextops-turbine` (or the equivalent repository root).

### 2. Create the environment file

```bash
cp .env.example .env
```

Edit `.env` and set your own strong database password:

```dotenv
POSTGRES_DB=nextops
POSTGRES_USER=nextops_user
POSTGRES_PASSWORD=REPLACE_WITH_A_STRONG_UNIQUE_PASSWORD
```

Do not commit `.env`, paste its password into chat, or place real credentials in source code. The `.env.example` file contains placeholders only.

### 3. Validate Compose configuration

```bash
docker compose config -q
```

No output and exit code `0` means Compose parsed and validated the configuration successfully. This does not prove that images build or that the application is healthy.

### 4. Build images

```bash
docker compose build
```

To rebuild without using cached build layers:

```bash
docker compose build --no-cache
```

### 5. Start the application

```bash
docker compose up -d
```

### 6. Verify containers

```bash
docker compose ps
```

The database should become healthy. The backend waits for the database health check before starting. Check logs if a service is not running:

```bash
docker compose logs --tail=100 db
docker compose logs --tail=100 backend
docker compose logs --tail=100 frontend
```

### 7. Open the application

Open the **Ports** tab in Codespaces and open/forward port `8080`. In a local Docker environment, visit:

```text
http://localhost:8080
```

Check the health endpoint through Nginx:

```bash
curl -i http://localhost:8080/api/health
```

The expected response, if the backend exposes `/health` and is running correctly, is HTTP success with a JSON body similar to:

```json
{"status":"OK"}
```

## Configuration notes

### Frontend API URL

The frontend image is built with:

```text
VITE_API_BASE_URL=/api
```

Vite environment variables are embedded at build time. If this value changes, rebuild the frontend image:

```bash
docker compose build frontend
docker compose up -d frontend
```

### Nginx reverse proxy

The Nginx configuration proxies requests under `/api/` to the Compose service hostname `backend` on port `8000`.

The trailing slash in:

```nginx
proxy_pass http://backend:8000/;
```

means Nginx removes the matching `/api/` prefix when forwarding the request. Therefore `/api/health` is forwarded to backend `/health`.

### Database initialization

The SQL files mounted into `/docker-entrypoint-initdb.d/` are executed by the official PostgreSQL image only when the data directory is first initialized (normally when the named volume is empty). They are not automatically re-run on every restart.

### Persistent data

PostgreSQL data is stored in the named Docker volume `postgres_data`.

- `docker compose down` stops and removes containers and the Compose network, but normally preserves the named volume.
- `docker compose down -v` also deletes the named volume and its database data. Use it only when you intentionally want a full database reset.
- A Docker volume belongs to the Docker environment where it was created. It does not automatically move to a newly created Codespace.

For data that must survive Codespace deletion/recreation, use a managed/external database or implement a verified backup-and-restore process.

## Common commands

| Task | Command |
|---|---|
| Start stack | `docker compose up -d` |
| Stop stack, keep database volume | `docker compose down` |
| List services | `docker compose ps` |
| Follow all logs | `docker compose logs -f` |
| Exit live logs | `Ctrl+C` |
| Last 50 log lines | `docker compose logs --tail=50` |
| Backend logs | `docker compose logs -f backend` |
| Database logs | `docker compose logs -f db` |
| Rebuild all images | `docker compose build` |
| Rebuild and recreate | `docker compose up -d --build` |
| Validate Compose | `docker compose config -q` |
| Show networks | `docker network ls` |
| Show volumes | `docker volume ls` |

## Troubleshooting

### `no configuration file provided`

You are probably not in the directory containing `docker-compose.yml`.

```bash
pwd
ls -la
```

Change to the repository root, then retry.

### Missing environment variables or invalid Compose config

Confirm `.env` exists and has the three required variables. Do not print or share the password.

```bash
ls -la .env
docker compose config -q
```

### Backend cannot connect to PostgreSQL

Check service status and logs:

```bash
docker compose ps
docker compose logs --tail=100 db
docker compose logs --tail=100 backend
```

Inside Compose, the database hostname is `db`, not `localhost`. The backend connection uses port `5432` and the database/user/password from the environment.

### Port 8080 is already in use

Find and stop the process/container using the port, or change the host side of the port mapping in `docker-compose.yml`. For example, `8081:80` publishes the frontend on host port `8081`; then open port 8081.

### Frontend shows API/network errors after a configuration change

Rebuild the frontend because `VITE_API_BASE_URL` is a build-time setting:

```bash
docker compose build frontend
docker compose up -d frontend
```

### Database schema changes do not appear

The initialization scripts run only for a fresh database volume. For an existing database, apply a reviewed migration or SQL change deliberately. Do not delete the volume unless losing its data is acceptable.

## Security checklist

- Keep `.env` out of Git.
- Commit `.env.example` only with placeholder values.
- Use a unique, strong database password.
- Do not hardcode credentials in Python, Dockerfiles, Compose files, or README examples.
- Do not publish PostgreSQL or backend ports unless there is a clear requirement and appropriate access control.
- Rotate any credential that was previously committed or exposed.
- Back up important database data before destructive maintenance.

## Development workflow

After changing application code or Docker configuration:

```bash
docker compose config -q
docker compose build
docker compose up -d
docker compose ps
docker compose logs --tail=100
```

Before committing:

```bash
git diff --check
git status
```

Stage only intended source/configuration files. Never stage `.env`.

## License

Add the project's license information here if/when a license is selected.
