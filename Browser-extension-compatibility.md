# Browser Extension Compatibility

Use the popup's **Version** value as the extension release identifier. Capture
schema and adapter numbers are internal compatibility contracts; they are not
release versions and should not be used to choose an extension build.

The safest rule is to install the extension from the same PrintStash tag or
development branch as the server. Patch releases in a compatible row can be
mixed unless that release's upgrade notes say otherwise.

## Extension and server matrix

| Extension build | PrintStash server | Status | Authentication | Available capture path |
| --- | --- | --- | --- | --- |
| **0.11.1 Quick Capture** | **0.11.1–0.12.1** | Supported | Username and named API key | Sends the current page URL and title to Pending Imports. |
| **0.11.1 Quick Capture** | **0.13.x** | Legacy-compatible | Existing named API-key setup | URL/title capture remains available, but browser pairing, authenticated marketplace selection, and rich file transfer require the Model Importer. |
| **0.12.1 Model Importer development build from the `0.13.0` branch** | **Unreleased `0.13.0` branch** | Preview; supported together for 0.13 testing | One-time pairing code recommended; legacy named API-key configuration is accepted for migration | Paired browser devices, schema-v2 capture, durable upload slots, Printables file selection, MakerWorld package selection, and guided manual transfer. |
| **0.12.1 Model Importer development build from the `0.13.0` branch** | **0.12.1 or earlier** | Not compatible | — | The tagged server does not provide the pairing and durable capture-upload APIs used by this build. Use Quick Capture 0.11.1 instead. |

The Model Importer is currently an unreleased development build. Its package
still reports `0.12.1` while the `0.13.0` branch is under development, so use
the branch label as part of its identity until 0.13.0 is tagged.

## Browser matrix

All current extension builds use Manifest V3.

| Browser family | Support | Build / verification |
| --- | --- | --- |
| **Google Chrome / Chromium** | Supported | Chrome MV3 is built on every extension test run and installed into a real Chrome instance in CI for a loaded-popup smoke test. |
| **Microsoft Edge** | Supported | Edge MV3 is built and checked by the extension unit and manifest suite. It shares the Chromium extension API surface. |
| **Mozilla Firefox** | Supported | Firefox MV3 is built and its manifest/data-collection contract is checked. Local installation uses the generated XPI or `about:debugging`. |
| **Other Chromium browsers** | Best effort | The Chrome MV3 unpacked build may work, but Brave, Vivaldi, Opera, and other Chromium variants are not separate CI targets. |
| **Safari** | Not supported | No Safari Web Extension build or signing workflow is provided. |

Use a current Manifest V3-capable browser. PrintStash does not currently pin a
minimum browser version; the CI-built targets and the release notes are the
compatibility authority.

## Upgrade guidance

1. Keep Quick Capture 0.11.1 when the server is on a tagged 0.11.x or 0.12.x
   release.
2. When testing the unreleased 0.13.0 branch, build both the server and Model
   Importer from that branch.
3. After upgrading a server to 0.13.x, an existing Quick Capture installation
   can continue its limited URL/title workflow. Install the matching Model
   Importer release to use pairing and rich marketplace capture.
4. If the popup version is stale, rebuild the extension, reload the exact
   unpacked output directory, then close and reopen the popup.

See the
[capture and Model Source guide](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/docs/vault-maintenance-and-capture.md)
and the
[extension README](https://github.com/xiao-villamor/PrintStash/blob/0.13.0/browser-extension/README.md)
for setup, privacy boundaries, and provider-specific behavior.
