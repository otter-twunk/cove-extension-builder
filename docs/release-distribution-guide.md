# Static Rolling Releases & Extension Manifest Feeds Guide (Gitea-First)

This guide describes the standard distribution pattern for Cove extension repositories hosted on **Gitea** (`https://gitea.tail971353.ts.net`) with GitHub as a read-only push mirror. Every repository publishes **static rolling-release URLs** and a **repo-wide `latest-manifest.json` feed** alongside normal versioned Gitea Releases.

---

## 1. Architectural Motivation

### Cove Host Installation Semantics
Cove installs extensions via the endpoint:
```http
POST /api/extensions/install-from-url
Content-Type: application/json

{
  "url": "https://gitea.tail971353.ts.net/<owner>/<repo>/releases/download/latest/<extensionId>-latest.zip",
  "trustUnverified": true
}
```

During installation:
1. Cove streams and extracts the `.zip` archive into memory.
2. It verifies that exactly **one** `extension.json` manifest is located at the archive root.
3. It validates manifest schemas, security permissions, compatibility constraints (`minCoveVersion`), and dependencies.
4. It copies assets to the local extensions directory and registers the extension in `extension_installations`.

### The Problem: Remote Update Tracking
- Cove does **not** persist the origin URL inside `extension.json` or track remote download sources.
- Cove does **not** natively poll upstream repositories for newer tags or versions.
- Replacing Cove's official registry configuration (`ExtensionRegistryBaseUrl`) breaks official community catalog integrations.

### The Solution: Gitea Static Rolling Releases + Manifest Feed
By configuring `.gitea/workflows/` to run `scripts/publish-gitea-release.mjs` (zero-dependency Node 22 native `fetch` against the Gitea REST API), every extension repository provides two stable, tailnet-private endpoints:

1. **Per-Extension Static Rolling ZIP** (+ `.sha256`):
   `https://gitea.tail971353.ts.net/<owner>/<repo>/releases/download/latest/<extensionId>-latest.zip`
2. **Repo-Wide Static Manifest Feed**:
   `https://gitea.tail971353.ts.net/<owner>/<repo>/releases/download/latest/latest-manifest.json`

Both **in-app `ExtensionUpdater` (`karinauts.tools.extension-updater` v0.2.0+)** and the **scheduled host updater (`scripts/Update-CoveExtensions.ps1`)** consume these exact same Gitea feeds.

---

## 2. Manifest Schema (`schemaVersion: 1`)

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-11-22T15:00:00.000Z",
  "extensions": {
    "my-extension-id": {
      "id": "my-extension-id",
      "name": "My Extension",
      "version": "1.0.0",
      "description": "Extension description from extension.json",
      "minCoveVersion": "1.8.0",
      "categories": ["tools", "ui"],
      "tag": "v1.0.0",
      "sha256": "<64-char-lowercase-hex>",
      "downloadUrl": "https://gitea.tail971353.ts.net/gitea-admin/my-repo/releases/download/latest/my-extension-id-latest.zip",
      "versionedUrl": "https://gitea.tail971353.ts.net/gitea-admin/my-repo/releases/download/v1.0.0/my-extension-id-1.0.0.zip",
      "updatedAt": "2026-11-22T15:00:00.000Z"
    }
  }
}
```

---

## 3. Gitea Actions Release Workflow Standard

### Runner Requirements (`node:22-bookworm`)
- **Do NOT use `softprops/action-gh-release` or `gh release`**: they target GitHub's API and fail on Gitea Actions.
- **Do NOT assume `zip` or `sudo` exist** in the `ubuntu-latest` (`node:22-bookworm`) runner container. Package archives deterministically with Python's built-in `zipfile` module.
- **Do NOT keep `.github/workflows/`** in Gitea-origin repositories mirrored to GitHub, so GitHub remains a passive read-only mirror.
- **Always enforce the host-assembly leak guard** before packaging: fail if `Cove.(Core|Plugins|Sdk).*`, `Npgsql.*`, `Pgvector.*`, or `Microsoft.EntityFrameworkCore.*` appear in the published output directory.
- **Use `PUBLIC_SERVER_URL: https://gitea.tail971353.ts.net`** for manifest URLs (even when `gitea.api_url` resolves over an internal Docker hostname like `http://gitea:3000/api/v1`).

### Publishing Step
Every plugin repository includes `scripts/publish-gitea-release.mjs` and invokes it from `.gitea/workflows/build.yml` (or `release-extension.yml`):

```yaml
      - name: Publish to Gitea Releases & rolling latest feed
        env:
          GITEA_TOKEN: ${{ secrets.RELEASE_TOKEN || gitea.token }}
          GITEA_API_URL: ${{ gitea.api_url }}
          GITEA_REPOSITORY: ${{ gitea.repository }}
          TARGET_COMMITISH: ${{ gitea.sha }}
          PUBLIC_SERVER_URL: https://gitea.tail971353.ts.net
        run: |
          node scripts/publish-gitea-release.mjs \
            --zip "<extension-id>-<version>.zip" \
            --manifest "artifacts/extension/extension.json" \
            --tag "<tag>"
```

The publisher automatically:
1. Computes SHA256 and uploads `<id>-<version>.zip` + `<id>-<version>.zip.sha256` to the versioned release.
2. Ensures the rolling `latest` prerelease exists (`prerelease: true`, so it never masks real releases).
3. Merges the extension entry into `latest-manifest.json` and atomically replaces `<id>-latest.zip`, `<id>-latest.zip.sha256`, and `latest-manifest.json`.

---

## 4. End-to-End Release & Local Cache Sync Checklist

Because in-app `ExtensionUpdater` defaults to the local package cache (`C:\Users\harls\Server\cove-data\extension-packages`) rather than polling Gitea directly on every check, a complete release has four steps:

1. **Bump & Verify**: Increment `version` in `extensions/<Name>/extension.json` (at least a patch bump `0.0.1`) and run `npm run verify`.
2. **Commit, Tag & Push**: Commit to `main`, create `<tagPrefix>v<version>` (matching `extensions/catalog.json`), and push both `HEAD` and the tag to `origin`.
3. **Monitor Gitea Actions**: Confirm `Build and Release Extensions` succeeds and updates both the versioned release and rolling `latest`:
   ```powershell
   gt run list -R gitea-admin/kari-downloads --no-input
   ```
   *(Manual `workflow_dispatch` on `build.yml` is only needed when republishing rolling `latest` without pushing a new tag.)*
4. **Sync the Local Cove Package Cache**: Pull the newly published `latest` assets into `C:\Users\harls\Server\cove-data\extension-packages`:
   ```powershell
   & 'C:\Users\harls\Server\cove-stack\scripts\Sync-ExtensionPackages.ps1' -SourceId 'kari-downloads-gitea'
   ```
   After sync completes, click **Check All / Refresh** in Cove's **Extension Updater** to install the new version immediately.
