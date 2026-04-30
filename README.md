# VIGIL Desktop Releases

Public release artifacts for [VIGIL Desktop](https://vigil.costrinity.xyz/download). Source code lives in [COSTRINITY/costrinity-api](https://github.com/COSTRINITY/costrinity-api/tree/main/vigil-desktop).

## What you'll find here

Tagged releases with installer binaries + minisign signatures:

```
v0.0.1/
├── VIGIL_0.0.1_x64-setup.exe        Windows installer (NSIS, recommended)
├── VIGIL_0.0.1_x64-setup.exe.sig    minisign signature for auto-update
├── VIGIL_0.0.1_x64_en-US.msi        Windows MSI installer (managed deploys)
├── VIGIL_0.0.1_x64_en-US.msi.sig    minisign signature
├── vigil_0.0.1_amd64.AppImage       Linux AppImage (Phase 2 — TBD)
└── vigil_0.0.1_amd64.AppImage.tar.gz.sig  minisign signature for auto-update
```

## Verifying signatures

Each `.sig` file is a [minisign](https://jedisct1.github.io/minisign/) signature over the matching binary, signed with the Tauri update-signing keypair. Public key fingerprint: `1949789339E0AF94`.

The auto-update flow inside the desktop app verifies these signatures automatically against the pubkey baked into the binary. For manual verification:

```bash
minisign -V -P 'RWSUr+A5k3hJGU+VC78BbJueN6YAfgQDKrX4imql0QSwVclpm7op0jmg' \
  -m VIGIL_0.0.1_x64-setup.exe \
  -x VIGIL_0.0.1_x64-setup.exe.sig
```

## Why a separate repo

This repo only holds release artifacts (`.exe`, `.msi`, `.AppImage`, `.sig`). The main app source lives in `costrinity-api`. Splitting them keeps the source repo lightweight (no committed binaries) and makes it possible to publish releases independently of source-code visibility decisions.

## How updates work

1. Each running install polls https://vigil.costrinity.xyz/updates/latest.json on launch + every 6h.
2. The manifest lists the latest version + signed asset URLs.
3. Tauri's updater plugin downloads the asset, verifies the signature, replaces the binary, and restarts.

The update channel itself is hosted at `vigil.costrinity.xyz/updates/latest.json` — it's just a JSON file in the costrinity-api repo at `vigil/public/updates/latest.json`, served from Vercel. This repo only hosts the binaries the manifest links to.
