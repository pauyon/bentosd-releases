# BentoSD — Releases

Public download host for **BentoSD**, a desktop app (Tauri) that copies
camera-card contents and auto-sorts files into folder structures you already
work in.

This repository contains **no source code** — only the published installer
binaries, attached to [GitHub Releases](../../releases). The application source
lives in a separate, private repository. Splitting it this way keeps the source
private while letting anyone download the builds: private-repo release assets
can't be fetched anonymously, so the binaries are published here instead.

## Downloads

Grab the latest build from the [**Releases**](../../releases/latest) page, or
via the [BentoSD website](https://bentosd.app), which resolves the newest
release automatically.

| Platform | Artifact | Notes |
| --- | --- | --- |
| Windows | `BentoSD_<version>_x64-setup.exe` | NSIS installer (x64) |
| Windows | `BentoSD_<version>_x64_en-US.msi` | MSI, for IT deployment (if built) |
| macOS | `BentoSD_<version>_aarch64.dmg` | Apple Silicon |
| macOS | `BentoSD_<version>_aarch64.app.tar.gz` | Tauri updater artifact |

## Publishing a release

From the private source repo, after building the Tauri bundles:

```bash
gh release create v1.4.0 --repo pauyon/bentosd-releases \
    ./src-tauri/target/release/bundle/nsis/BentoSD_1.4.0_x64-setup.exe \
    ./src-tauri/target/release/bundle/dmg/BentoSD_1.4.0_aarch64.dmg
```

…or drag the installers onto the release page in the browser — GitHub's release
editor is a drag-and-drop upload zone. The website picks up the new version
within ~10 minutes (its API result is cached), with no rebuild required.

## License

The published binaries are distributed under BentoSD's license. See the app's
About screen for details.
