# User Guide

## A short first run

1. Start Docker Compose and complete first-run setup.
2. Upload a mesh and a G-code file into a Collection.
3. Open the Model to inspect Artifacts, Metadata, Revisions, viewers, print
   history, and Source information.
4. Add a Moonraker printer or open provider diagnostics to inspect its declared
   capabilities.
5. Run a Quick Vault audit and create a verified backup.

## Main workflows

| Area        | Current behavior                                                                                                                                              |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Library     | Browse, search, filter, sort, star, save views, bulk edit, and organize Models into nested Collections and tags.                                              |
| Ingestion   | Upload STL, 3MF, OBJ, STEP/STP, G-code, safe archives, URLs, configured folders, or OrcaSlicer output.                                                        |
| Preview     | Inspect mesh and G-code views. Embedded 3MF PNG previews take precedence; component/build transforms are preserved; dense STL fallbacks stay bounded.         |
| Revisions   | Label, compare, recommend, and track outcomes for multiple G-code Revisions.                                                                                  |
| Documents   | Attach Markdown, PDFs, images, and other Collection files. Markdown preview supports GitHub-flavoured pipe tables within the existing sanitisation boundary.  |
| Printers    | Moonraker is stable. Bambu LAN, PrusaLink, OctoPrint, and supported Elegoo paths remain beta with capability-driven UI states.                                |
| Fleet       | Queue single or multi-copy work, check material/nozzle compatibility, route by eligible printer, and use priorities, drains, maintenance, and operator gates. |
| Maintenance | Run read-only Quick/Full audits, use narrow repairs, manage trash, and create/verify/restore backups.                                                         |

## Pending Imports and browser capture

The browser extension pairs with a five-minute one-time code from **Settings →
Imports**. Pairings are named and revocable; PrintStash stores only a hash of the
browser credential. New installations should not create an API key for the
extension.

Before installing or upgrading it, check the
[browser extension compatibility matrix](Browser-extension-compatibility) for
the supported extension/server and browser combinations.

- Printables: the signed-in extension can offer file selection and transfer;
  server resolution remains limited to supported public endpoints.
- MakerWorld: the signed-in browser selects and transfers a package.
- Thingiverse: extension or manual file selection; the server does not acquire
  its ZIP automatically.
- MyMiniFactory: per-user OAuth for supported metadata and files.
- Cults: per-user metadata connection only; no automatic file acquisition.

Marketplace cookies, session headers, raw HTML, and signed download URLs are not
sent to or retained by PrintStash. Every capture enters Pending Imports for
review. Complete, partial, and failed outcomes remain explicit, and only failed
or partial work is retried.

Imported Models can expose a **Source** tab with bounded snapshots, provider and
item identity, confirmed/inferred fields, and explicit user overrides. Portable
library archives can include an optional provenance sidecar without breaking
older archives.

## Storage safety

Settings reports both provider support maturity and the runtime-measured
Verified/Guarded/Unguarded tier. A weaker tier changes destructive behavior:
Guarded permanent deletion needs explicit confirmation and scheduled physical
purge is skipped. PrintStash preserves bytes when it cannot prove ownership or
replacement identity.

Follow [storage-provider setup](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/storage-providers.md),
[capture and provenance](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/vault-maintenance-and-capture.md),
and [provider support](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/provider-support.md)
for the precise boundaries.
