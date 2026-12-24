# NextOps Turbine — Docker Run SOP

**Document type:** Standard Operating Procedure  
**Purpose:** Build, start, verify, stop, troubleshoot, and safely maintain the NextOps Turbine Docker Compose application.

---

## 1. Scope and architecture

This SOP applies to the repository root containing `docker-compose.yml`.

The stack contains:

1. **Frontend:** React/Vite application served by Nginx.
2. **Backend:** FastAPI application served by Uvicorn.
3. **Database:** PostgreSQL 16.

Request flow:

```text
User browser
  |
  | port 8080
  v
Nginx frontend container (port 80)
  |
  | /api/ requests -> backend:8000
  v
FastAPI backend container (port 8000)
  |
  | database connection -> db:5432
  v
PostgreSQL container (port 5432)
```

Only the frontend is published to the host as port `8080`. `backend` and `db` are internal Compose services.

## 2. Important rules before starting

- Run Docker commands from the **repository root**, where `docker-compose.yml` exists.
- Do not run commands from `nextops-dashboard`, `nextops-query-service`, or `nextops-database` unless a step explicitly says so.
- Never commit `.env` or share its password.
- Do not use `docker compose down -v` as a routine stop command. It deletes the named database volume.
- PostgreSQL initialization SQL scripts normally run only when the database volume is first created/initialized.
- A new Codespace has its own Docker environment and named volumes. The old Codespace's database volume does not automatically appear in the new one.

## 3. One-time setup in a fresh Codespace

### Step 1 — Open the repository

Open the `nextops-turbine` GitHub repository in Codespaces.

Open the integrated terminal.

**Check the current directory:**

```bash
pwd
ls -la
```

You should be in the repository root. The listing should include:

```text
docker-compose.yml
nextops-dashboard/
nextops-query-service/
nextops-database/
.gitignore
README.md
```

If `docker-compose.yml` is missing, stop here. You are either in the wrong directory or the file has not been committed/pulled into this Codespace.

### Step 2 — Check Docker availability

```bash
docker --version
docker compose version
```

These commands confirm that the Docker CLI and Compose plugin are available. If either command fails, resolve the Codespace/Docker environment issue before continuing.

### Step 3 — Create `.env`

If the repository contains `.env.example`, run:

```bash
cp .env.example .env
```

Open the local environment file:

```bash
nano .env
```

Set values in this format:

```dotenv
POSTGRES_DB=nextops
POSTGRES_USER=nextops_user
POSTGRES_PASSWORD=REPLACE_WITH_A_STRONG_UNIQUE_PASSWORD
```

Replace the placeholder with a strong, unique password. Do not include quotes unless your configuration specifically requires them. Save in nano with `Ctrl+O`, Enter, then exit with `Ctrl+X`.

**Why this step is required:** Compose substitutes `${POSTGRES_DB}`, `${POSTGRES_USER}`, and `${POSTGRES_PASSWORD}` from the environment file. The database and backend need consistent connection settings.

**Security check:**

```bash
git status --short
```

`.env` must not appear as an untracked/staged file. If it does, stop and fix `.gitignore` before staging or committing anything.

### Step 4 — Validate Compose configuration

```bash
docker compose config -q
```

**Purpose:** Checks YAML structure and variable interpolation.

**Expected result:** No error output and exit code `0`.

This check does not build images, start containers, or test database connectivity.

## 4. Build and start the application

### Step 5 — Build images

```bash
docker compose build
```

**Purpose:** Builds the frontend and backend images according to their Dockerfiles.

The database service uses the `postgres:16-alpine` image and may be pulled when the stack starts.

If you need a clean rebuild without cached build layers:

```bash
docker compose build --no-cache
```

Use `--no-cache` only when necessary; it takes longer.

### Step 6 — Start services in the background

```bash
docker compose up -d
```

**Purpose:** Creates the Compose network and containers, starts services, and returns control of the terminal.

The `-d` option means detached mode.

The backend is configured to wait until the database health check reports healthy before starting. The frontend depends on the backend service startup, but this does not by itself guarantee that every API endpoint is healthy.

### Step 7 — Check service status

```bash
docker compose ps
```

Review the status of `db`, `backend`, and `frontend`.

- `Up` means the container is running.
- `healthy` is shown for the database when its configured health check passes.
- `Exited` or repeated restarts means you must inspect logs.

### Step 8 — Inspect logs

```bash
docker compose logs --tail=50
```

This prints the latest 50 log lines from the services.

To continuously follow logs:

```bash
docker compose logs -f
```

To stop following logs, press **Ctrl+C**. This stops the log-follow command; it does not stop the containers.

For an individual service:

```bash
docker compose logs --tail=100 db
docker compose logs --tail=100 backend
docker compose logs --tail=100 frontend
```

## 5. Open the application in Codespaces

### Step 9 — Open port 8080

1. In Codespaces, open the **Ports** tab in the lower panel.
2. Find port `8080`.
3. If it is not listed, use **Add Port** and enter `8080`.
4. Open the forwarded/local address shown for port `8080`.

The frontend container listens on port `80`; Compose maps host/Codespaces port `8080` to container port `80`.

## 6. Application health verification

### Step 10 — Test the health endpoint

Run in the Codespaces terminal:

```bash
curl -i http://localhost:8080/api/health
```

Nginx receives `/api/health` and proxies it to the backend service.

The configured Nginx `proxy_pass http://backend:8000/;` has a trailing slash, so it strips the `/api/` prefix. The backend receives `/health`.

**Expected response:** HTTP success and a JSON body similar to:

```json
{"status":"OK"}
```

If the endpoint does not return success, follow the troubleshooting section. Do not assume the UI is healthy just because the containers are running.

## 7. Routine operation

### Start the stack

```bash
docker compose up -d
```

### View status

```bash
docker compose ps
```

### View recent logs

```bash
docker compose logs --tail=50
```

### Follow live logs

```bash
docker compose logs -f
```

Exit live logs with `Ctrl+C`.

### Stop the stack safely

```bash
docker compose down
```

This removes the containers and Compose network but preserves the named `postgres_data` volume by default.

### Start again after stopping

```bash
docker compose up -d
```

The existing database volume is reused.

## 8. Applying code or configuration changes

After changing frontend/backend code, Dockerfiles, Nginx config, or Compose config:

### Step 1 — Validate Compose

```bash
docker compose config -q
```

### Step 2 — Rebuild and recreate

```bash
docker compose up -d --build
```

This rebuilds services where needed and recreates containers.

For a frontend-only build-time environment change:

```bash
docker compose build frontend
docker compose up -d frontend
```

`VITE_API_BASE_URL` is a Vite build-time variable. Changing it requires rebuilding the frontend image; changing a running container environment alone will not rewrite the already-built frontend bundle.

### Step 3 — Verify

```bash
docker compose ps
docker compose logs --tail=100
curl -i http://localhost:8080/api/health
```

## 9. Database behavior and data safety

### Persistent volume

The Compose file stores PostgreSQL data in the named volume:

```text
postgres_data
```

This volume survives a normal:

```bash
docker compose down
```

It is not automatically synchronized to GitHub or transferred to another Codespace.

### Database initialization scripts

Files mounted into:

```text
/docker-entrypoint-initdb.d/
```

are processed by the official PostgreSQL image when the database data directory is initialized for the first time. If the named volume already contains a database, editing an initialization SQL file and restarting the container does not automatically rerun that script.

For an existing database, use a deliberate migration or manually reviewed SQL operation.

### Destructive reset — WARNING

The following command deletes the Compose named volume and its database contents:

```bash
docker compose down -v
```

Only run it if you intentionally want to destroy the local database and recreate it from initialization scripts. Back up required data first.

## 10. Troubleshooting runbook

### Issue A — `no configuration file provided`

**Likely cause:** The terminal is not in the repository root or `docker-compose.yml` is absent.

Run:

```bash
pwd
ls -la
```

Change directory to the folder containing `docker-compose.yml`, then retry.

### Issue B — `.env` missing / variable warnings

Run:

```bash
ls -la .env .env.example
```

If `.env` is missing and `.env.example` exists:

```bash
cp .env.example .env
nano .env
```

Set all three variables, save, and validate:

```bash
docker compose config -q
```

Do not paste the password into logs, screenshots, or chat.

### Issue C — Database is unhealthy

Run:

```bash
docker compose ps
docker compose logs --tail=100 db
```

Check:
- `.env` has database name, username, and password.
- The database container can start.
- The volume is not in an unexpected/corrupt state.
- No conflicting database process or configuration is interfering.

Do not delete the volume as the first troubleshooting step.

### Issue D — Backend cannot connect to database

Run:

```bash
docker compose logs --tail=100 backend
docker compose logs --tail=100 db
```

Check:
- The Compose database hostname used by the backend is `db`, not `localhost`.
- Database port inside the Compose network is `5432`.
- Database name, username, and password match the values used by the `db` service.
- The database health check succeeds before backend startup.

Inside a container, `localhost` means that same container, not the separate PostgreSQL container.

### Issue E — Frontend loads but API calls fail

Run:

```bash
docker compose logs --tail=100 frontend
docker compose logs --tail=100 backend
curl -i http://localhost:8080/api/health
```

Check:
- Nginx has a `location /api/` proxy rule.
- The upstream hostname is `backend` and port is `8000`.
- Backend is running and exposes the expected `/health` route.
- Frontend was rebuilt after changes to `VITE_API_BASE_URL`.

### Issue F — Port 8080 is already allocated

Check running containers:

```bash
docker ps
```

If another process/container uses host port `8080`, stop the conflicting process if appropriate, or change the Compose mapping from:

```yaml
ports:
  - "8080:80"
```

to another available host port, for example:

```yaml
ports:
  - "8081:80"
```

Then recreate the frontend:

```bash
docker compose up -d
```

Open the new host/Codespaces port.

### Issue G — Container exits or keeps restarting

Run:

```bash
docker compose ps
docker compose logs --tail=150 <service-name>
```

Replace `<service-name>` with `frontend`, `backend`, or `db`. Resolve the first meaningful startup error in the logs, then rebuild/recreate only if the fix requires it.

### Issue H — SQL initialization changes are not applied

This is expected when the named database volume already contains initialized data. Apply a migration to the existing database, or intentionally reset the volume only when its data can be discarded.

## 11. Git and repository hygiene

Before committing:

```bash
git status
git diff --check
```

Stage only intended files. Example:

```bash
git add README.md docker-compose.yml .env.example \
  nextops-dashboard/Dockerfile \
  nextops-dashboard/nginx.conf \
  nextops-query-service/config.py
```

Check the staging area:

```bash
git status
```

Confirm `.env` is not staged.

Commit and push only after reviewing the changes:

```bash
git commit -m "docs: update Docker setup and run SOP"
git push origin main
```

## 12. Fresh Codespace repeatable checklist

For each new Codespace:

```bash
# 1. Go to repository root
pwd
ls -la

# 2. Create local environment file (first time in this Codespace)
cp .env.example .env
nano .env

# 3. Validate configuration
docker compose config -q

# 4. Build and start
docker compose up -d --build

# 5. Verify
docker compose ps
docker compose logs --tail=50
curl -i http://localhost:8080/api/health
```

Then open port `8080` in the Codespaces Ports tab.

**Remember:** GitHub stores the tracked source/configuration files. The database volume is local to the Docker environment. Use a managed database or a tested backup/restore process if data must persist beyond the life of a Codespace.

---

**End of SOP**
