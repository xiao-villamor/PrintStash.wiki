# API

The API is rooted at `/api/v1`. Most endpoints require a bearer token or an
authenticated session. Use the generated OpenAPI document as the complete
contract; this page only highlights common and new 0.13 seams.

The default Compose topology keeps port 8000 internal and proxies application
traffic through <http://localhost:3000/api/v1>. Expose API docs only through a
deliberate localhost-only override.

## Common endpoints

| Method | Path                                | Purpose                                                                |
| ------ | ----------------------------------- | ---------------------------------------------------------------------- |
| `GET`  | `/api/v1/health`                    | Minimal liveness response                                              |
| `GET`  | `/api/v1/health/details`            | Authenticated database, storage, backup, job, and provider diagnostics |
| `GET`  | `/api/v1/models`                    | Browse accessible Models                                               |
| `POST` | `/api/v1/ingest/orca`               | Upload OrcaSlicer output                                               |
| `GET`  | `/api/v1/files/{id}/download`       | Download an Artifact                                                   |
| `GET`  | `/api/v1/printers/{id}/diagnostics` | Inspect provider capabilities and connectivity                         |
| `POST` | `/api/v1/backups`                   | Create a full backup                                                   |

## Storage in 0.13

| Method | Path                        | Purpose                                                                            |
| ------ | --------------------------- | ---------------------------------------------------------------------------------- |
| `GET`  | `/api/v1/storage/providers` | Public provider catalogue without credentials                                      |
| `GET`  | `/api/v1/config`            | Superuser configuration with secrets masked and measured storage tier/capabilities |
| `PUT`  | `/api/v1/config`            | Update runtime configuration; storage-provider changes require restart             |

Secret fields are write-only. Provider support maturity and the runtime
Verified/Guarded/Unguarded tier are separate fields.

## Browser capture and provider connections

| Method | Path                                                   | Purpose                                              |
| ------ | ------------------------------------------------------ | ---------------------------------------------------- |
| `POST` | `/api/v1/browser-pairings`                             | Create a short-lived pairing code                    |
| `POST` | `/api/v1/browser-pairings/claim`                       | Exchange a code for a browser credential             |
| `GET`  | `/api/v1/provider-connections`                         | List the current user's capture-provider connections |
| `POST` | `/api/v1/provider-connections/myminifactory/authorize` | Start per-user OAuth                                 |
| `POST` | `/api/v1/provider-connections/cults/connect`           | Validate and save a per-user metadata connection     |
| `POST` | `/api/v1/inbox/capture-upload-slots`                   | Reserve managed browser-transfer staging             |
| `PUT`  | `/api/v1/inbox/capture-upload-slots/{slot_id}`         | Stream one selected file                             |
| `POST` | `/api/v1/inbox/{id}/capture-upload-finalize`           | Finalize a browser capture                           |
| `POST` | `/api/v1/inbox/{id}/import`                            | Ingest a reviewed Pending Import                     |

Browser credentials authorize the narrow import boundary, not general account
API access. Stable error codes avoid returning upstream URLs, payloads, or
credentials.

## Upload example

```bash
curl -F 'file=@my_print.gcode' \
  -F 'model_name=Desk Bracket' \
  -H 'Authorization: Bearer YOUR_TOKEN' \
  http://localhost:3000/api/v1/ingest/orca
```
