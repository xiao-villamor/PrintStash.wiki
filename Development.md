# Development

## Prerequisites

- Python 3.11+
- `uv`
- Node.js 24+
- `pnpm`
- Docker and Docker Compose for full-stack and provider checks

## Backend

```bash
cd backend
uv sync --extra dev
uv run uvicorn app.main:app --reload
```

The test layout mirrors `app/` and the directory defines the tier:
`unit/`, `integration/`, `contract/`, `e2e/`, and repo-level invariant
checks.

```bash
cd backend
./scripts/test.sh fast -q
./scripts/test.sh full -q
uv run ruff check app/ tests/
uv run pyright
```

## Frontend

```bash
cd frontend
pnpm install
pnpm dev
```

The 0.13 toolchain uses oxfmt, oxlint, and the TypeScript 7 native compiler.

```bash
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
```

Use `pnpm test:e2e` for mock-API Playwright and `pnpm test:e2e:real` for
headline flows against the real backend.

## Browser extension

```bash
cd browser-extension
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

Pairing, provider extraction, or browser-transfer changes also need the
installed-browser smoke and the real-backend capture boundary where applicable.

## Full stack

```bash
docker compose -f docker-compose.light.yml up
```

Port 3000 serves the prebuilt image. Run the Vite development server on a spare
port to see `frontend/src` edits with HMR.

Every production change must include tests. New features also require one
headline end-to-end test. See
[CONTRIBUTING.md](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/CONTRIBUTING.md)
and the repository test READMEs for the complete policy.
