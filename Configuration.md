# Configuration

Most SQLite/local-disk installs can use the Compose defaults. Copy
`.env.example` only when you need an override. The complete reference is the
[0.13.0 example file](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/.env.example).

## Common settings

| Variable              | Default                                | Notes                                             |
| --------------------- | -------------------------------------- | ------------------------------------------------- |
| `PRINTSTASH_VERSION`  | `latest`                               | Pin a published image tag for deliberate upgrades |
| `VAULT_DB_URL`        | `sqlite:////data/db/printstash.sqlite` | PostgreSQL is optional                            |
| `VAULT_DATA_DIR`      | `/data/files`                          | Local managed Artifact root                       |
| `VAULT_THUMB_DIR`     | `/data/thumbs`                         | Local managed thumbnail root                      |
| `VAULT_MAX_UPLOAD_MB` | `512`                                  | Per-file upload limit                             |
| `VAULT_BACKUP_DIR`    | `/data/backups`                        | Local backup archive root                         |
| `PUID` / `PGID`       | `10001`                                | Positive numeric owner for bind-mounted data      |

The development Compose stack can generate and persist a JWT secret on first
boot. The production Compose file requires an operator-supplied
`VAULT_JWT_SECRET`.

## Storage providers in 0.13

New deployments should select and save a provider in Setup or Settings. For an
environment-only deployment, use scalar provider fields:

```dotenv
VAULT_STORAGE_PROVIDER=nextcloud
VAULT_STORAGE_ROOT=vault-data
VAULT_WEBDAV_ENDPOINT_URL=https://cloud.example.com
VAULT_WEBDAV_USERNAME=printstash
VAULT_WEBDAV_PASSWORD=replace-me
```

Available presets are:

- stable: local filesystem and generic/native S3
- beta: Cloudflare R2, Backblaze B2, Wasabi, self-hosted S3, Nextcloud,
  generic WebDAV, and SFTP

Support maturity is not the same as the measured safety tier. At startup,
PrintStash probes the configured provider and reports **Verified**,
**Guarded**, or **Unguarded** in Settings and detailed health. Unguarded
storage refuses startup unless `VAULT_STORAGE_ALLOW_UNVERIFIED=true` explicitly
acknowledges the risk. Guarded permanent deletion requires a one-shot
confirmation and scheduled storage purge remains disabled.

SFTP accepts exactly one authentication mode: password, or a mounted private-key
path with an optional passphrase. A pinned host key is required for new or
updated SFTP configurations.

The checked-in Compose files do not automatically forward
`VAULT_STORAGE_PROVIDER`, `VAULT_STORAGE_ROOT`, `VAULT_WEBDAV_*`,
`VAULT_SFTP_*`, or `VAULT_STORAGE_ALLOW_UNVERIFIED` from `.env`. Add the fields
explicitly under the API service's `environment` in a Compose override when
using environment-only setup. Providers saved through Setup or Settings do not
need that override. The older JSON `VAULT_STORAGE_PROVIDER_CONFIG` and
`VAULT_STORAGE_PROVIDER_SECRETS` inputs are deprecated compatibility paths.

PrintStash never creates an S3 bucket or changes its lifecycle policy. Provision
the bucket outside the app and grant data-plane access plus read-only
bucket/versioning/lifecycle inspection.

Legacy `VAULT_STORAGE_BACKEND` and `VAULT_S3_*` values remain accepted for
upgrades. Keep them unchanged for the first 0.13 boot; switching to a typed
provider is optional after compatibility is proven.

See [storage providers](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/storage-providers.md)
and [known limitations](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/known-limitations.md).
