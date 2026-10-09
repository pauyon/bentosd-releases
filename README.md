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
via the [BentoSD website](https://bentosd.web.app), which resolves the newest
release automatically.

| Platform | Artifact | Notes |
| --- | --- | --- |
| Windows | `BentoSD-Setup.exe` | NSIS installer — stable name, always the latest |
| Windows | `BentoSD-Portable.exe` | Single .exe, no install |
| Windows | `BentoSD_<version>_x64-setup.exe` | Same installer, version-stamped |
| Windows | `BentoSD_<version>_x64_en-US.msi` | MSI, for IT deployment (if built) |
| macOS | `BentoSD.dmg` | Universal — stable name, always the latest |
| macOS | `BentoSD_<version>_universal.dmg` | Same disk image, version-stamped |
| macOS | `BentoSD_universal.app.tar.gz` | Tauri updater artifact |

The stable-named files have permanent URLs, e.g.
`../../releases/latest/download/BentoSD.dmg`.

Since **v2.4.2** the macOS disk image is **universal** — one file that runs on
both Intel and Apple Silicon. Releases up to v2.4.0 shipped
`BentoSD_<version>_aarch64.dmg`, which is Apple Silicon only.

### Opening the app on macOS

The build is signed but not notarized with a paid Apple certificate, so macOS
asks once: open **System Settings → Privacy & Security**, find the message
about BentoSD, and click **Open Anyway**. On older macOS versions, right-click
the app in Finder and choose **Open**.

Builds before v2.4.2 reported as *"damaged and can't be opened"* because the
bundle's signature didn't seal its resources. If a previously downloaded copy
still does this, clear the quarantine flag:

```sh
xattr -cr /Applications/BentoSD.app
```

## Publishing a release

From the private source repo, after building the Tauri bundles:

```bash
gh release create v2.4.2 --repo pauyon/bentosd-releases \
    ./src-tauri/target/release/bundle/nsis/BentoSD_2.4.2_x64-setup.exe \
    ./src-tauri/target/universal-apple-darwin/release/bundle/dmg/BentoSD_2.4.2_universal.dmg
```

…or drag the installers onto the release page in the browser — GitHub's release
editor is a drag-and-drop upload zone. The website picks up the new version
within ~10 minutes (its API result is cached), with no rebuild required.

## License

The published binaries are distributed under BentoSD's license. See the app's
About screen for details.
