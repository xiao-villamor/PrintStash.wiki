# Installation

## Requirements

- Docker
- Docker Compose

Prebuilt images support `linux/amd64` and `linux/arm64`. SQLite and local
disk are the default and best-tested deployment path.

## Docker Compose

The default Compose file pulls published images; it does not build from source.
No `.env` file is required for a first launch.

```bash
git clone https://github.com/xiao-villamor/PrintStash.git
cd PrintStash
docker compose up -d
```

Open the web UI at <http://localhost:3000>. The proxied health endpoint is
<http://localhost:3000/api/v1/health>. The API is internal to the Compose
network by default, so Swagger/ReDoc are not exposed on host port 8000 unless
you add an explicit localhost-only override.

On first launch, retrieve the one-process setup token from the API log and enter
it in the setup wizard:

```bash
docker compose logs api | grep 'setup token'
```

There is no default username or password. If `VAULT_SETUP_TOKEN` is unset, a
restart invalidates the generated token.

## Image choices and version pins

- `docker-compose.yml`: full API image, including browser-assisted imports and
  STEP support
- `docker-compose.light.yml`: smaller API image without browser automation or
  STEP tessellation; STL/OBJ/3MF thumbnails remain supported
- `docker-compose.prod.yml`: hardened topology that requires an operator-set
  `VAULT_JWT_SECRET`

Set `PRINTSTASH_VERSION` in `.env` to pin a tagged image. The latest tagged
release remains `0.12.1`; do not pin `0.13.0` until its tag and images exist.

Contributors who need local source builds should layer
`docker-compose.build.yml` over the normal Compose file.

## Bind-mounted data

Named volumes work without extra setup. For host bind mounts, set positive
numeric `PUID` and `PGID` values to the host owner of the data directories:

```bash
PUID=1000 PGID=1000 docker compose up -d
```

The default container identity is `10001:10001`. On restart, the 0.13
entrypoint repairs managed directory ownership for a changed valid identity and
rejects invalid or root IDs before migrations.

## Upgrading to 0.13.0

Back up the database, secrets key, and storage bytes as one rollback set. Keep
the exact local mounts or S3 bucket, endpoint, credentials, and historical
`vault-data` namespace for the first 0.13 boot. Do not replace missing storage
with an empty location.

PrintStash 0.13 binds storage roots to durable installation identities and can
enter read-only recovery when a mount, marker, namespace, or provider identity
does not match. Existing eligible markerless local roots and validated legacy
backups require explicit administrator enrollment/adoption.

Read the complete [0.13.0 upgrade notes](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/UPGRADE.md#0130-notes)
and [disaster-recovery guide](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/disaster-recovery.md)
before upgrading.
