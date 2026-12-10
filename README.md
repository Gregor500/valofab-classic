# Valofab Classic

The original Valofab editor, published as a compiled static application.

- [Open Classic](https://gregor500.github.io/valofab-classic/)
- [Retrieve locally saved Classic work](https://gregor500.github.io/valofab-classic/recovery.html)
- [Open Valofab Studio](https://gregor500.github.io/valofab-studio/)

This release preserves the original application at source revision `9e3c74085817d3db7f39ca7f6e58b936cfe630d8`. The original source repository remains private. Studio has its own release and deployment.

## Release contents

`classic-dist.zip` contains the complete web build with relative asset URLs (`base: "./"`), both editor and recovery entry points, native geometry runtimes, workers, fonts, and native-runtime license notices. Its root is the web root; it does not contain an enclosing `dist` directory.

`release.json` records the archive filename in `archive`, its SHA-256 in `sha256`, and the original commit in `sourceRevision`.

The archive's `build-receipt.json` records `sourceRevision`, `base`, and a `files` array. Every entry contains `path`, byte `size`, and `sha256`. Every compiled file appears exactly once; the receipt excludes itself.

## Deployment verification

The Pages workflow checks the archive digest, expected source revision and relative base, safe archive paths, complete file inventory, every file's size and digest, both HTML entry points, and the native-runtime license assets before publishing. Archive symlinks, duplicate paths, unlisted files, and missing files fail deployment.

After publication, it verifies the served receipt, both HTML pages, their representative JavaScript/CSS assets, and every native WASM file against the same receipt. Only the verified compiled web directory is uploaded to Pages.

This is ordinary static hosting. The optional time-limited Cloudflare pilot wrapper is not part of this deployment.

## Locally saved work

Classic stores work in this browser profile at this site's origin. Its job databases are separate from Studio's. Work saved on another hostname, localhost, or a previous temporary link must be downloaded there and opened here; the recovery page can retrieve only work available at its own origin.

Native-runtime notices are included in the published `native-kernel/` and `native-kernel/analytic/` directories.
