---
name: cove-downloader-authoring
description: >-
  Autonomous workflow and C# SDK reference for creating, testing, and packaging
  Cove downloader extensions (IDownloaderProvider) in kari-downloads. Activate
  this skill whenever the user asks to create, modify, debug, or package a
  downloader for a website or media host for their Cove server.
---

# Cove Downloader Authoring Skill

Use this skill to autonomously design, scaffold, implement, test, and package a Cove downloader extension (`IDownloaderProvider`) in `/Users/kari/dev/kari-downloads`.

For full C# contract signatures (`Cove.Plugins` / `Cove.Sdk` `v1.7.0`) and real-world patterns from `https://github.com/yourcove/communitydownloaders`, read [references/downloader-contracts.md](references/downloader-contracts.md).

**Every video downloader meets the Cove media output spec** (`MEDIA-OUTPUT-SPEC.md` in kari-downloads): its result is returned through `MediaFinalizer.CompleteVideoAsync`, which remuxes the download in `host.TempDirectory` to faststart MP4 with H.264/HEVC (`hvc1`) video and AAC audio before Cove imports it. It is lossless (video is never re-encoded) and never fails a download. `DownloaderConformanceTests` fails the build when a video result skips it. See [Media Output Spec](#media-output-spec-video-downloaders) below.

---

## Autonomous 6-Step Workflow

### Step 1: Target Site Reconnaissance

Before writing code, inspect how the target site serves media:
1. **URL Anatomy**: Identify canonical item URLs (e.g., `https://site.com/watch/123`, `https://site.com/gallery/abc`) and supported domains/subdomains.
2. **Media Delivery Mechanism** (pick one of the 4 Cove downloader archetypes):
   - **Archetype A — Direct / HTML-Embedded Media Stream**: The page HTML (`og:video`, `<video src>`, `<audio src>`, JSON-LD `contentUrl`, or inline JSON state) exposes a direct `.mp4`, `.m4a`, `.mp3`, `.jpg`, `.epub`, or `.pdf` URL. Use `DownloaderUtilities.DownloadToTempFileParallelAsync` when the CDN supports HTTP Range requests (`206 Partial Content`) — especially CDNs with per-connection nginx `limit_rate` throttling and per-request burst windows (e.g., AhaCDN `speed=`/`buffer=` redirect URLs on `*.ahcdn.com`, which throttle single streams to ~260 KB/s but give every 2 MB Range request a full unthrottled burst). `DownloadToTempFileParallelAsync` automatically falls back to single-stream download when `206` is unsupported or the file fits in one chunk. Use `DownloaderUtilities.DownloadToTempFileAsync` only when parallel ranges are known to be rejected.
   - **Archetype B — Wrapper / Link Diversion (`Divert = true`)**: The URL is a wrapper post (like a Reddit post or aggregator link) that points to an external media host (e.g., RedGifs, Imgur, or a `yt-dlp`-supported site). Return `new DownloaderUrlMatch(DownloaderId, externalUrl, Label: ..., SourceUrl: originalPostUrl, Divert: true)` from `MatchAsync` / `MatchAllAsync` so Cove's `DownloaderService` diverts to the target host's downloader while preserving `SourceUrl`.
   - **Archetype C — Multi-Image Gallery ZIP (`DownloaderEntity.Gallery`)**: The page contains a gallery of images. Download the images and pack them into a `.zip` in `host.TempDirectory` using `DownloaderUtilities.CreateGalleryZipAsync`, returning `InlineGalleryMetadata` (`ScrapedGalleryDto`).
   - **Archetype D — HLS / Adaptive Stream (`HlsDownloadHelper` / `ffmpeg`)**: Prefer `HlsDownloadHelper.DownloadHlsAsync` (shared concurrent segment worker pool with redirect tracking, direct-MP4 sniffing, and automatic FFmpeg fallback for encrypted/fMP4/byterange streams; set `maxConcurrency: 6..8` for fast 2-second CDN segments). Always inspect the live media playlist (not just the master playlist) during recon so you discover third-party segment CDN hosts (e.g. `*.ahcdn.com`) and add them to `permissions.network` and `permissions.downloaderRuntime`. Declare `yt-dlp` or `ffmpeg` in `extension.json` `externalDependencies`, support `request.QualityId` and `request.MaxHeight`, and resolve FFmpeg with `FfmpegLocator.Resolve(_configuration, ExtensionId)` (Cove's bundled copy), never a bare `ffmpeg` on PATH.
   - **CDN Rate-Limit & Redirect Recon (Mandatory for Video)**: Always run `curl.exe -sI` on the resolved media URL and a `Range: bytes=0-1048575` probe during Step 1. Check `Location` headers for redirect CDN domains (`*.ahcdn.com`, etc.) and per-connection throttle parameters (`speed=`, `limit_rate`, `buffer=`), and check for `HTTP/1.1 206 Partial Content` + `Content-Range` to decide between `DownloadToTempFileParallelAsync` (2 MB chunks × 8 workers) and single-stream download.
   - Whatever the archetype, a **video** result still goes through `MediaFinalizer.CompleteVideoAsync` (Step 3). Note in your recon whether the site serves faststart MP4; many direct-MP4 hosts (e.g. justthegays.com) put the `moov` index at the end.
3. **Inline Metadata**: Identify where `Title`, `Details`, `Date` (`yyyy-MM-dd`), `StudioName`, `PerformerNames`, and `TagNames` can be extracted during download so `DownloaderResult` can populate `InlineVideoMetadata` / `InlineGalleryMetadata` / `InlineImageMetadata`. **Watch out for site-logo `<h1>` tags**: many tube sites put the site tagline in `<header><h1>...</h1></header>` and the real video title in `<main><h1>...</h1></main>` or `<title>`. Never rely blindly on `DownloaderUtilities.ExtractHtmlTitle` without verifying against multiple live pages (both recent and older items).

### Step 2: Scaffold the Extension

Run the repository scaffolding script from `/Users/kari/dev/kari-downloads`:

```bash
node scripts/new-extension.mjs \
  --kind downloader \
  --name <SiteName>Downloader \
  --domain <example.com> \
  --entity <Video|Image|Gallery|Audio|Text> \
  --title "<Site Name> Downloader"
```

This creates:
- `extensions/<SiteName>Downloader/extension.json` (for `--entity Video`: the optional `ffmpeg` external dependency and `ffmpegPath` setting)
- `extensions/<SiteName>Downloader/<SiteName>Downloader.csproj` (with `DownloaderUtilities.cs` linked; for `--entity Video` also `FfmpegLocator.cs`, `MediaOutputSpec.cs` and `MediaFinalizer.cs`)
- `extensions/<SiteName>Downloader/<SiteName>DownloaderExtension.cs` (for `--entity Video`: `IConfiguration` captured and the result returned through `MediaFinalizer.CompleteVideoAsync`; other entities: a `// media-spec: not video` marker)
- Entry in `extensions/catalog.json` and `MultiExtensionTemplate.slnx`
- Offline xUnit test file in `tests/KariDownloads.Tests/<SiteName>DownloaderTests.cs`

### Step 3: Implement `IDownloaderProvider`

Edit `extensions/<SiteName>Downloader/<SiteName>DownloaderExtension.cs`:
- Inherit from `CoveExtensionBase, IDownloaderProvider`.
- **Never** redeclare `Id`, `Name`, `Version`, `Description`, `Author`, `Url`, `Categories`, `MinCoveVersion`, or `Dependencies` in C# — `CoveExtensionBase` reads them from `extension.json`.
- Capture `IServiceProvider` in `InitializeAsync(IServiceProvider services, CancellationToken ct = default)`.
- Capture `IConfiguration`: `_configuration = context.Configuration;` in `ConfigureServices`, and `_configuration ??= services.GetService<IConfiguration>();` in `InitializeAsync`. `FfmpegLocator` reads the `ffmpegPath` setting from it.
- If site login credentials may be configured in Cove (`v1.7.0+`), resolve `IDownloaderSiteLoginProvider` via `_services?.GetService<IDownloaderSiteLoginProvider>()?.FindForUrl(url)`.
- In `GetDownloaders()`, return one `DownloaderDescriptor` per entity type (`Video`, `Image`, `Gallery`, `Audio`, `Text`) with accurate `SupportedUrlPatterns` and `DownloaderCapabilities` (`InlineMetadata`, `MultiQuality`, `ResumeSupported`).
- In `MatchAsync` / `MatchAllAsync`:
  - Return `null` (or `[]`) immediately for unsupported hosts/paths.
  - Populate `QualityOptions` (`DownloaderQualityOption` with `Id`, `Label`, `Width`, `Height`) if `MultiQuality` is supported.
- In `DownloadAsync(DownloaderRequest request, IDownloaderHost host, CancellationToken ct)`:
  - Report progress on a **`0.0` to `100.0`** scale via `host.ReportProgress(percent, message)`.
  - Write the downloaded file into `host.TempDirectory` (or use `DownloaderUtilities.DownloadToTempFileAsync` / `CreateGalleryZipAsync`).
  - **Video results**: return them through the media spec step, passing `requestUrl: request.Url` so `KariDownloadsBridge` indexes inline metadata under both the raw submitted URL (e.g., apex or query-string URL) and the canonical URL, and do **not** report 100 % yourself first (it reports "Completed download." after the step):
    ```csharp
    return await MediaFinalizer.CompleteVideoAsync(new DownloaderResult(
        LocalPath: fileNameOrFullPath,
        OriginalFilename: sanitizedOriginalName,
        InlineVideoMetadata: ...), host, FfmpegLocator.Resolve(_configuration, ExtensionId), ct, requestUrl: request.Url);
    ```
    `LocalPath` and `OriginalFilename` come back updated if the extension changed (e.g. `.ts` to `.mp4`).
  - **Gallery / image / audio / text results**: return `new DownloaderResult(...)` directly, with `// media-spec: not video (<kind> result, MediaFinalizer applies to video only)` on the line above. Such a result must not carry `InlineVideoMetadata`.

### Step 4: Configure `extension.json`

Verify `extensions/<SiteName>Downloader/extension.json`:
- Include all required domains (including CDN domains used for media streams) in `permissions.network` and `permissions.downloaderRuntime`.
- If the extension uses settings, use **only** `{ "name": "...", "type": "STRING|NUMBER|BOOLEAN", "displayName": "...", "description": "..." }` (never legacy `key`, `label`, `defaultValue`, or `scope`).
- If the extension uses `externalDependencies`, use `required` (boolean) and `configurationKeys` (string array), never legacy `optional` or `settingsKey`.
- Video downloaders declare FFmpeg as optional: `{ "id": "ffmpeg", "name": "FFmpeg", "required": false, "configurationKeys": ["ffmpegPath"], ... }` plus an `ffmpegPath` `STRING` setting (the scaffolder adds both).

### Step 5: Write Offline Fixture Tests

In `tests/KariDownloads.Tests/<SiteName>DownloaderTests.cs`:
- Use `FakeDownloaderHost` (`MapHtml`, `MapJson`, `MapBytes`) to test:
  1. `MatchAsync` positive match (and `QualityOptions` / `Divert` if applicable) + negative match for unrelated URLs.
  2. `DownloadAsync` end-to-end file creation in `host.TempDirectory`, `OriginalFilename` sanitization, progress reporting, and `Inline*Metadata` fields.
- Fixture bytes that are not a real video pass through the media spec step unchanged, so existing fixtures keep working. To exercise the step with a real file, generate one with FFmpeg in the test and mark it `[RequiresFfmpegFact("libx264")]` (see `JustTheGaysCom_DownloadWithIndexAtEnd_IsFaststartedBeforeHandoff`); such tests run when `KARI_TEST_FFMPEG` points at an `ffmpeg.exe` and are skipped otherwise.

### Step 6: Validate, Test & Package

Run the full verification pipeline:

```bash
npm run verify
```

Confirm that:
1. `node scripts/validate-extension-repo.mjs` passes.
2. `dotnet test MultiExtensionTemplate.slnx -c Release` passes all xUnit tests, including `DownloaderConformanceTests` (every video result goes through `MediaFinalizer.CompleteVideoAsync`). Set `KARI_TEST_FFMPEG` to Cove's `ffmpeg.exe` to also run the real-FFmpeg media spec tests.
3. `node scripts/package-extension.mjs` produces `artifacts/packages/<id>-<version>.zip` with `extension.json` at the root and zero leaked host assemblies.

### Media Output Spec (video downloaders)

| Property | Target | When a download does not match |
|---|---|---|
| Container | MP4 (`.mp4`/`.m4v`) | Remux TS / MKV / MOV / WebM / FLV to MP4 (stream copy) |
| Index (`moov`) | Before the media data (faststart) | Remux |
| Video | H.264 8-bit 4:2:0, or HEVC 8/10-bit 4:2:0 tagged `hvc1` | `hev1` retagged `hvc1`; anything else left unchanged with a warning (Cove transcodes it for playback) |
| Audio | AAC, or none | Non-AAC tracks converted to AAC; AAC copied |
| Integrity | More than one keyframe in the first 60 s | Warning only |

The remux goes to a temp file, is verified (MP4, index first, same video codec and audio track count, duration within max(1 s, 1 %)), and only then replaces the download. Without FFmpeg, or on any failure, the file is kept as downloaded and the reason is reported in the job progress. The rules match cove-apple-playback's `MediaClassifier`, so a conformant file needs no further work there.

### Release & Rolling Distribution
When a tagged release is pushed (`*/v*`), `.github/workflows/build.yml` builds and packages the extension, publishing:
- Versioned release asset: `https://github.com/<owner>/<repo>/releases/download/<tagPrefix>v<version>/<id>-<version>.zip`
- Rolling static release asset: `https://github.com/<owner>/<repo>/releases/download/latest/<id>-latest.zip` (in a rolling `latest` release with `--latest=false`)
- Repo manifest feed update: `https://github.com/<owner>/<repo>/releases/download/latest/latest-manifest.json`

Cove's `POST /api/extensions/install-from-url` accepts single-extension ZIP archives without saving remote URLs. Using rolling `latest` URLs and `latest-manifest.json` gives users and in-app updaters permanent, stable endpoints for automated installations and upgrades.
