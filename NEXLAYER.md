# Nexlayer — MovieShowsDB

<!-- nexlayer:meta version=1 analyzed=2026-06-25T16:45:46Z repo=https://github.com/KatieHarris2397/MovieShowsDB branch=main -->

> **For AI agents (Claude Code, Cursor, Gemini CLI, Copilot):**
> This file is the **project context** for this Nexlayer deployment — tech stack, env vars, secrets, live URL.
> For full platform detail (nexlayer.yaml schema, Dockerfile rules, CI/CD, task recipes) read **`nexlayer.skills`** in this repo.
>
> **Critical rules (full detail in `nexlayer.skills`):**
> - Inter-pod refs: `${podName:port}` only — never `localhost` or bare hostnames
> - Docker Hub images: prefix with `mirror.gcr.io/library/` — bare tags fail on the cluster
> - Secrets: set in the Nexlayer dashboard — never commit to `nexlayer.yaml` or Dockerfile
>
> **This file:** `agent-managed` sections update automatically. `user-editable` sections (Local Development Setup, Nexlayer Deployment Plan, Build Notes) are yours — preserved across re-analysis.

## Project Summary
<!-- nexlayer:section agent-managed=project_summary -->
A Flask-based movie and show discovery application that integrates with The Movie Database (TMDB) API to provide search, comparison, and user-driven favorites/watchlists.
<!-- nexlayer:end -->

## Technology Stack
<!-- nexlayer:section agent-managed=tech_stack -->
| Name | Kind | Version | Detected From |
|------|------|---------|---------------|
| Python | language | 3.x | requirements.txt |
| Flask | framework | 3.1.3 | requirements.txt |
| PostgreSQL | database | latest | README.md, requirements.txt |
| Gunicorn | infra | 25.3.0 | requirements.txt, Procfile |
| SQLAlchemy | tool | 2.0.48 | requirements.txt |
<!-- nexlayer:end -->

## Repository Structure
<!-- nexlayer:section agent-managed=structure_map -->
- app.py — Main Flask application entry point
- routes/ — Application route handlers
- templates/ — Jinja2 HTML templates
- static/ — CSS and Javascript assets
- app_config.py — Application configuration settings
- schema.sql — Database initialization schema
<!-- nexlayer:end -->

## External Services Required
<!-- nexlayer:section agent-managed=external_deps -->
Services that must be configured separately (not deployed by Nexlayer):

- TMDB API (The Movie Database)
<!-- nexlayer:end -->

## Local Development Setup
<!-- nexlayer:section user-editable=local_setup -->
### Prerequisites

- Python 3.x
- PostgreSQL

### Environment variables

Copy `.env.example` to `.env.local` and fill in:

```
DATABASE_URL=postgresql://user:pass@localhost:5432/moviedb
FLASK_APP=app.py
FLASK_ENV=development
TMDB_API_KEY=your_api_key
```

### Steps

1. `python3 -m venv venv` — Create virtual environment
2. `source venv/bin/activate` — Activate virtual environment
3. `pip install -r requirements.txt` — Install Python dependencies
4. `python init_db.py` — Initialize the database schema
5. `flask run` — Start development server on http://localhost:5000

<!-- nexlayer:end -->

## Nexlayer Setup
<!-- nexlayer:section agent-managed=nexlayer_setup -->
### Pod Environment Variables

| Pod | Variable | Value | Kind |
|-----|----------|-------|------|
| `web` | `DATABASE_URL` | `"postgresql://movies_user:movies_pass@postgres.pod:5432/movieshowsdb"` | plain |
| `web` | `TMDB_API_KEY` | _(set via Nexlayer dashboard)_ | secret |
| `web` | `FLASK_APP` | `"app.py"` | plain |
| `web` | `PYTHONUNBUFFERED` | `"1"` | plain |
| `postgres` | `POSTGRES_USER` | `movies_user` | plain |
| `postgres` | `POSTGRES_PASSWORD` | _(set via Nexlayer dashboard)_ | secret |
| `postgres` | `POSTGRES_DB` | `movieshowsdb` | plain |
| `movieshowsdb-postgres-data` | `size` | `10Gi` | plain |
| `movieshowsdb-postgres-data` | `mountPath` | `/var/lib/postgresql` | plain |

### Secrets Required

Set these in the Nexlayer dashboard before deploying:

- `TMDB_API_KEY` (`web` pod)
- `POSTGRES_PASSWORD` (`postgres` pod)

### nexlayer.yaml

```yaml
application:
  name: movieshowsdb
  pods:
    - name: web
      image: "registry.nexlayer.io/user_01kna6j8vrcfj9q0wjtq5qsq3n/movieshowsdb:19effabf23f"
      path: /
      servicePorts:
        - 8000
      vars:
        DATABASE_URL: "postgresql://movies_user:movies_pass@postgres.pod:5432/movieshowsdb"
        TMDB_API_KEY: "your_api_key_here"
        FLASK_APP: "app.py"
        PYTHONUNBUFFERED: "1"
    - name: postgres
      image: mirror.gcr.io/library/postgres:16-alpine
      servicePorts:
        - 5432
      vars:
        POSTGRES_USER: movies_user
        POSTGRES_PASSWORD: movies_pass
        POSTGRES_DB: movieshowsdb
      volumes:
        - name: movieshowsdb-postgres-data
          size: 10Gi
          mountPath: /var/lib/postgresql
```

<!-- nexlayer:end -->

## Nexlayer Deployment Plan
<!-- nexlayer:section user-editable=deployment_plan -->
### Pod Topology

| Pod | Image | Port | Role |
|-----|-------|------|------|
| web | mirror.gcr.io/library/python:3.11-slim | 8000 | web |
| db | mirror.gcr.io/library/postgres:16-alpine | 5432 | database |

### Deployment notes

- The Flask app connects to the database via db.pod:5432
- Database initialization (schema.sql) must be run during deployment or via init_db.py in a migration job
- The web pod uses Gunicorn for production as indicated by the Procfile

<!-- nexlayer:end -->

## Build Notes
<!-- nexlayer:section user-editable=build_notes -->
<!-- Add notes for future builds here — preserved across re-analysis -->
<!-- nexlayer:end -->

## Nexlayer Configuration
<!-- nexlayer:section agent-managed=nexlayer_config -->
**Last deployed:** 2026-06-25T16:53:20Z  
**Live URL:** https://kitbear-studio-movieshowsdb.cloud.nexlayer.ai  
**Runtime:** python · **Port:** 8000  
**Deploy branch:** main  

```yaml
application:
  name: movieshowsdb
  pods:
    - name: web
      image: "registry.nexlayer.io/user_01kna6j8vrcfj9q0wjtq5qsq3n/movieshowsdb:19effabf23f"
      path: /
      servicePorts:
        - 8000
      vars:
        DATABASE_URL: "postgresql://movies_user:movies_pass@postgres.pod:5432/movieshowsdb"
        TMDB_API_KEY: "your_api_key_here"
        FLASK_APP: "app.py"
        PYTHONUNBUFFERED: "1"
    - name: postgres
      image: mirror.gcr.io/library/postgres:16-alpine
      servicePorts:
        - 5432
      vars:
        POSTGRES_USER: movies_user
        POSTGRES_PASSWORD: movies_pass
        POSTGRES_DB: movieshowsdb
      volumes:
        - name: movieshowsdb-postgres-data
          size: 10Gi
          mountPath: /var/lib/postgresql
```
<!-- nexlayer:end -->

## Build History
<!-- nexlayer:section agent-managed=build_history -->
| Date | Status | Notes |
|------|--------|-------|
| 2026-06-25T16:45:46Z | analyzed | initial repo analysis |
| 2026-06-25T16:53:20Z | success | deployed https://kitbear-studio-movieshowsdb.cloud.nexlayer.ai |
<!-- nexlayer:end -->
