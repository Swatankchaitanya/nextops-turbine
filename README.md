# NextOps Turbine – Industrial Telemetry Monitoring Platform

A containerized industrial telemetry monitoring platform built with **React, TypeScript, FastAPI, PostgreSQL, and Docker Compose**.

NextOps Turbine provides a dashboard-oriented foundation for monitoring industrial devices, viewing telemetry trends, tracking alarms, and analyzing plant subsystem performance.

---

## 1. Project Overview

NextOps Turbine is a multi-service application designed around an industrial telemetry monitoring use case.

The project consists of three primary services:

- **Frontend:** React and TypeScript dashboard served through Nginx.
- **Backend:** FastAPI-based REST API using Python and asyncpg.
- **Database:** PostgreSQL for storing telemetry and alarm information.

Docker Compose orchestrates all services and provides internal networking, persistent database storage, and service health checks.

## 2. Architecture

```text
                  USER / BROWSER
                        |
                        |
                  Port 8080
                        |
                        v
             FRONTEND - NGINX + REACT
                        |
                  /api/* requests
                        |
                        v
                BACKEND - FASTAPI
                   Port 8000
                        |
                        |
                    asyncpg
                        |
                        v
                POSTGRESQL DATABASE
                     Port 5432
                        |
                        v
                  PERSISTENT VOLUME
                   postgres_data
```

### Request Flow

1. User opens the frontend through the Codespaces forwarded port.
2. Nginx serves the React application.
3. API requests under `/api/` are forwarded to the backend.
4. FastAPI processes the requests.
5. The backend communicates with PostgreSQL using asyncpg.
6. Database results are returned through the API to the frontend.

**Important:** PostgreSQL and FastAPI communicate using Docker's internal network. The database does not need to expose port 5432 publicly for this architecture.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Programming Language | TypeScript |
| Frontend Build Tool | Vite |
| Web Server | Nginx |
| Backend Framework | FastAPI |
| Backend Language | Python 3.12 |
| ASGI Server | Uvicorn |
| Database Driver | asyncpg |
| Database | PostgreSQL 16 |
| Containerization | Docker |
| Container Orchestration | Docker Compose |
| Development Environment | GitHub Codespaces |

## 4. Project Structure

```text
nextops-turbine/
│
├── nextops-dashboard/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── config/
│   │
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── ...
│
├── nextops-query-service/
│   ├── main.py
│   ├── database.py
│   ├── config.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── nextops-database/
│   ├── 01-extensions.sql
│   ├── 02-telemetry.sql
│   └── README.md
│
├── docker-compose.yml
├── .env
├── .env.example
├── .gitignore
└── README.md
```

## 5. Prerequisites

Install or access the following:

- Docker Engine
- Docker Compose plugin
- Git
- GitHub Codespaces or a Linux environment with Docker support

Verify Docker installation:

```bash
docker --version
docker compose version
```

## 6. Environment Configuration

Create a `.env` file in the project root directory.

Example structure:

```env
POSTGRES_DB=nextops
POSTGRES_USER=nextops_user
POSTGRES_PASSWORD=replace_with_a_strong_password
```

The values above are examples. Use your own development credentials.

The backend database connection is constructed by Docker Compose using these environment variables:

```text
postgresql://POSTGRES_USER:POSTGRES_PASSWORD@db:5432/POSTGRES_DB
```

Here:

- `db` is the PostgreSQL service name inside the Docker network.
- `5432` is the PostgreSQL container port.
- `nextops` is the example database name.

### Security Guidelines

- Never commit `.env` to Git.
- Never hardcode database credentials in application source code.
- Keep `.env` in `.gitignore`.
- Commit `.env.example` only with placeholder values.
- Rotate credentials if real secrets are exposed.
- Use a secrets manager for production deployments.

Verify that `.env` is ignored:

```bash
git check-ignore -v .env
```

## 7. Docker Setup and Execution

Run all commands from the project root directory.

### Step 1: Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd nextops-turbine
```

### Step 2: Configure Environment Variables

Create and configure the root `.env` file.

Make sure the database name, username, and password are correctly configured.

### Step 3: Validate Docker Compose Configuration

```bash
docker compose config
```

This command validates the Compose YAML and resolves environment variables.

### Step 4: Build Docker Images

```bash
docker compose build
```

To perform a clean build without cached layers:

```bash
docker compose build --no-cache
```

This builds the frontend and backend images. PostgreSQL uses its official image.

### Step 5: Start All Services

```bash
docker compose up -d
```

The `-d` option starts containers in detached mode.

Docker Compose starts the PostgreSQL service first and waits for its health check before starting the backend.

### Step 6: Verify Container Status

```bash
docker compose ps
```

Expected services:

| Service | Expected State |
|---|---|
| db | Up (healthy) |
| backend | Up |
| frontend | Up |

### Step 7: Check Application Logs

```bash
docker compose logs --tail=50
```

To follow logs continuously:

```bash
docker compose logs -f
```

Press `Ctrl+C` to exit live log viewing. This does not stop the containers.

### Step 8: Test Backend Health Through Nginx

```bash
curl -i http://localhost:8080/api/health
```

Expected response:

```json
{
  "status": "OK"
}
```

The request travels through the frontend Nginx reverse proxy to the FastAPI backend.

### Step 9: Access the Frontend

In GitHub Codespaces:

1. Open the **Ports** tab.
2. Find port `8080`.
3. Select **Open in Browser**.
4. The NextOps dashboard should load.

If running outside Codespaces, open:

```text
http://localhost:8080
```

## 8. Docker Compose Services

The project currently defines three services.

### Frontend

- Built using Node.js 20 Alpine.
- Uses a multi-stage Docker build.
- React production files are served through Nginx.
- Container port: `80`.
- Host port: `8080`.
- API base URL: `/api`.

### Backend

- Built using Python 3.12 Slim.
- Uses FastAPI and Uvicorn.
- Uses asyncpg for PostgreSQL communication.
- Container port: `8000`.
- Receives `DATABASE_URL` through environment variables.
- Accessible internally through the Docker network.

### Database

- Image: `postgres:16-alpine`.
- Container port: `5432`.
- Database initialization scripts are mounted from `nextops-database/`.
- Uses the named Docker volume `postgres_data`.
- Includes a PostgreSQL health check using `pg_isready`.

## 9. Backend API Endpoints

The FastAPI application currently provides the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Root application status |
| GET | `/health` | Health check |
| GET | `/dashboard/summary` | Dashboard summary |
| GET | `/devices` | Retrieve devices |
| GET | `/devices/{device_id}/latest` | Latest device telemetry |
| GET | `/devices/{device_id}/trends` | Historical device trends |
| GET | `/devices/top-anomalous` | Top anomalous devices |
| GET | `/dashboard/throughput` | Throughput summary |
| GET | `/dashboard/regions` | Regional summary |
| GET | `/alarms` | Retrieve alarms |

The application also exposes corresponding `/api/v1/...` routes.

### API Documentation

FastAPI provides interactive API documentation:

```text
http://localhost:8000/docs
```

The backend port is currently internal to the Compose network. To access this URL directly from your host, you would need to publish port 8000 in Compose. Alternatively, access the backend through the Nginx proxy.

## 10. Database Initialization

Database initialization scripts:

```text
nextops-database/
├── 01-extensions.sql
└── 02-telemetry.sql
```

### 01-extensions.sql

Enables the PostgreSQL `pgcrypto` extension.

### 02-telemetry.sql

Creates the telemetry and alarms tables along with relevant indexes.

**Important:** PostgreSQL initialization scripts execute automatically only when the database data directory is first initialized.

Because the project uses a persistent volume, restarting containers will not automatically rerun these scripts.

For existing databases, use appropriate SQL migrations or execute database changes manually.

The initialization scripts create the schema; sample telemetry records are not automatically guaranteed.

## 11. Common Docker Commands

| Task | Command |
|---|---|
| Start services | `docker compose up -d` |
| Stop services | `docker compose stop` |
| View containers | `docker compose ps` |
| View logs | `docker compose logs --tail=50` |
| Follow logs | `docker compose logs -f` |
| Restart services | `docker compose restart` |
| Restart backend | `docker compose restart backend` |
| Build images | `docker compose build` |
| Rebuild and start | `docker compose up -d --build` |
| Stop and remove containers | `docker compose down` |
| List images | `docker compose images` |

### Database Persistence Warning

The following command removes the Compose project containers and networks:

```bash
docker compose down
```

The named database volume is retained by default.

**Warning:** The following command also removes Compose-managed named volumes:

```bash
docker compose down -v
```

This can permanently delete the local PostgreSQL data. Do not run it unless you intentionally want to reset the database.

## 12. Troubleshooting

### Backend Cannot Connect to Database

Check:

```bash
docker compose logs backend
docker compose logs db
```

Verify:

- Database container is healthy.
- Database hostname is `db`, not `localhost`.
- Credentials match the `.env` file.
- Database name and username are correct.

### Nginx Returns 502 Bad Gateway

Check:

```bash
docker compose ps
docker compose logs backend
docker compose logs frontend
```

Verify that the backend is running and listening on `0.0.0.0:8000`.

### Health Endpoint Returns 404

Verify:

- Nginx contains the `/api/` proxy location.
- FastAPI exposes `/health`.
- The `proxy_pass` path mapping is correct.

### Frontend Shows an Old API URL

Vite environment variables are embedded during the frontend build.

Rebuild the frontend:

```bash
docker compose build --no-cache frontend
docker compose up -d frontend
```

### Database Schema Does Not Update

PostgreSQL initialization scripts do not rerun when an existing data volume is reused.

Use a migration or carefully apply the required SQL changes.

## 13. Current Scope and Limitations

The current local Docker Compose deployment includes:

- React dashboard.
- FastAPI telemetry query service.
- PostgreSQL database.
- Nginx reverse proxy.
- Docker Compose networking.
- Persistent database volume.
- Database health checks.

The frontend's Industrial Copilot configuration currently points to an external AI API endpoint (`ai.nextops.live`). A separate local Copilot service is not included in the three-service Compose deployment.

Therefore, Copilot functionality depends on the external endpoint being available and correctly configured.

This Compose setup is intended for local development and learning. Production deployment would require additional security, secrets management, monitoring, backups, access controls, and deployment configuration.

## 14. Future Improvements

Potential future enhancements:

- Add database seed data for demonstration.
- Implement database migrations.
- Add automated backend and frontend tests.
- Add CI/CD using GitHub Actions.
- Add container vulnerability scanning.
- Add centralized application logging.
- Add monitoring and metrics.
- Add production secrets management.
- Add a dedicated Copilot service to local orchestration.
- Deploy to Azure using Terraform and a suitable container hosting platform.

## 15. Project Status

The Docker Compose deployment has been successfully started and the health/API test has been confirmed by the project operator.

Verified startup milestones:

- PostgreSQL container became healthy.
- FastAPI backend container started.
- React/Nginx frontend container started.
- API health endpoint test completed successfully.

---

**Project:** NextOps Turbine  
**Architecture:** React + FastAPI + PostgreSQL  
**Deployment:** Docker Compose  
**Development Environment:** GitHub Codespaces

