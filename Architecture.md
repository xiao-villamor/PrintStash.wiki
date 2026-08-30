# Architecture

PrintStash is a FastAPI backend, a React/Vite frontend, a browser extension, and
explicit storage/printer/provider seams. SQLite and local files remain the
default; Postgres and remote storage are optional.

```text
Browser UI / extension / scripts / OrcaSlicer
                    |
                    v
              FastAPI API
                    |
        +-----------+------------+
        |                        |
 domain/services          provider adapters
        |                printers / capture / storage
        |                        |
        +-----------+------------+
                    |
       SQLite + local files (default)
       Postgres + remote storage (optional)
```

The supported topology is one API process per vault. Startup claims a vault lock
and fails fast if another API process is already active. Process-local
scheduling, rate limits, sessions, and background registries are not a
horizontal-scaling contract.

## Repository layout

```text
backend/
  app/
    api/v1/       routers
    core/         configuration, auth, HTTP, logging
    db/           models, migrations, scopes, sessions
    services/     domain workflows and provider composition
    schemas/      public request/response contracts
  packages/
    printstash-core/  reusable archive, G-code, mesh, import, and network logic
frontend/
  src/            application UI
  packages/       shared frontend domain and UI packages
browser-extension/
docs/
```

## Storage boundary in 0.13

Storage providers implement one backend contract. Runtime probes measure
conditional creation, replacement identity, and deletion identity, producing a
Verified, Guarded, or Unguarded tier. Durable publication intents and
provider-bound ownership make interrupted writes and restores fail closed.

Local and generic/native S3 are stable. The R2, B2, Wasabi, self-hosted S3,
Nextcloud/WebDAV, and SFTP presets are beta. The measured tier is independent of
that support label.

PrintStash owns data-plane objects, not provider control planes: it never creates
S3 buckets or changes lifecycle policies. Remote publication uses provider-safe
create-only behavior where available; WebDAV uses atomic `MOVE` with
`Overwrite: F`, and SFTP requires exclusive create plus pinned host keys.

## Capture boundary in 0.13

Pending Imports own capture state and managed staging until normal ingestion
atomically takes ownership. Browser pairings are named, scoped, revocable
credentials. Provider connections are per user and encrypted at rest. The
extension transfers only user-selected bytes and bounded source records; source
cookies and raw pages stay in the browser.

## Printer providers

- Moonraker/Klipper: stable
- Bambu LAN: beta, including Vault sends and evidence-labelled external-job
  history with best-effort cached artifact recovery
- PrusaLink, OctoPrint, and native Elegoo Centauri paths: beta
- Elegoo Neptune 4 family: Moonraker transport through a dedicated preset

Capability details and hardware-validation gaps live in the canonical
[provider support](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/provider-support.md)
document.
