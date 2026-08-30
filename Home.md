# PrintStash Wiki

PrintStash is a local-first, self-hosted workspace for 3D print Models,
Artifacts, G-code Revisions, printers, material state, and print history. This
wiki covers installation, operations, user workflows, API entry points, and
development.

## Release status

The latest tagged release is **0.12.1**. The `0.13.0` branch is the upcoming
minor release and is not yet shipped or tagged.

Upcoming 0.13.0 highlights:

- runtime-probed Verified, Guarded, and Unguarded storage safety tiers
- typed setup for S3-compatible, Nextcloud/WebDAV, and SFTP storage
- paired, named, revocable browsers for authenticated Printables and
  MakerWorld capture without sharing marketplace cookies
- Model Source snapshots, per-user provider connections, and portable
  provenance
- evidence-labelled Bambu LAN job history and best-effort artifact recovery
- GitHub-flavoured Markdown tables and safer 3MF/STL preview handling
- safer bind-mounted data ownership and fail-closed storage recovery

Read the [unreleased 0.13.0 changelog](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/CHANGELOG.md#unreleased)
and [upgrade notes](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/UPGRADE.md#0130-notes)
before testing the branch.

## Start here

- [Installation](Installation) — Docker setup, first launch, images, upgrades
- [User guide](User-guide) — library, capture, storage, and printer workflows
- [Configuration](Configuration) — deployment and storage configuration
- [API](API) — API discovery and important 0.13 endpoints
- [Development](Development) — local setup and current verification lanes
- [Architecture](Architecture) — runtime composition and repository layout

## Canonical project docs

- [Storage providers](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/storage-providers.md)
- [Capture and Model Sources](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/vault-maintenance-and-capture.md)
- [Printer provider support](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/provider-support.md)
- [Known limitations](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/known-limitations.md)
- [Roadmap](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/roadmap.md)
- [Disaster recovery](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/disaster-recovery.md)
- [Release validation](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/release-validation.md)
- [Upgrade guide](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/UPGRADE.md)
