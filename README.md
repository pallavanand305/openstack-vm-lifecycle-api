# OpenStack VM Lifecycle API

A FastAPI service that exposes REST endpoints for managing OpenStack VM lifecycle operations.

## What it does

- Provides VM lifecycle endpoints under `/vms`:
  - list VMs (pagination/filter)
  - create/provision a VM
  - get VM details
  - delete/terminate a VM
  - perform lifecycle actions (start/stop/reboot/pause/unpause/suspend/resume/shelve/unshelve, resize with flavor)
  - fetch console URL (e.g., noVNC/SPICE/etc.)
- Includes health router and centralized exception handlers for VM/OpenStack errors.
- Uses a service layer (`VMService`) via FastAPI dependency injection.

## Tech stack

- Python
- FastAPI
- OpenStack SDK (`openstacksdk`)
- Pydantic / pydantic-settings
- Docker / Docker Compose
- Pytest / Ruff (configured)

## Project layout

- `app/main.py` – FastAPI app setup, middleware, exception handlers, routers
- `app/routers/` – API routes (`vms.py`, `health.py`)
- `app/services/` – VM service logic
- `app/schemas/` – request/response models
- `app/config.py` – settings loader
- `tests/` – tests

## Setup

### Prerequisites

- Python 3.12+ (based on project config/tooling)
- Access to an OpenStack environment and credentials

### Install

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

For development/test tools:

```bash
pip install -r requirements-dev.txt
```

### Configure

```bash
copy .env.example .env
```

Set OpenStack and app settings required by `app.config.get_settings()`.

## Run

```bash
uvicorn app.main:app --reload
```

Or with Docker Compose:

```bash
docker compose up --build
```

API docs (when running): `http://localhost:8000/docs`

## Usage example

List VMs:

```bash
curl http://localhost:8000/api/v1/vms
```

Request a VM action (example):

```bash
curl -X POST http://localhost:8000/api/v1/vms/<vm-id>/action ^
  -H "Content-Type: application/json" ^
  -d "{\"action\":\"reboot\",\"hard\":false}"
```

## Tests

```bash
pytest
```
