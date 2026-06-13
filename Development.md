# Development

## Prerequisites

- Python 3.11+
- `uv`
- Node.js 24+
- `pnpm`
- Docker and Docker Compose for full-stack local runs

## Backend

```bash
cd backend
uv sync --extra dev

VAULT_DB_URL=sqlite:///./dev.sqlite \
VAULT_DATA_DIR=./_data/files \
VAULT_THUMB_DIR=./_data/thumbs \
uv run uvicorn app.main:app --reload
```

## Frontend

```bash
cd frontend
pnpm install
pnpm dev
```

## Backend Checks

```bash
cd backend
uv run pytest tests -v
uv run ruff check app/ tests/
uv run ruff format app/ tests/
```

## Frontend Checks

```bash
cd frontend
pnpm typecheck
pnpm lint
pnpm build
pnpm test:e2e
```

## Docker

```bash
docker compose up -d --build
```

