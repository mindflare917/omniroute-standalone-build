# omniroute-standalone-build

A small, reproducible CI build project that compiles a standalone
(Next.js `output: "standalone"`) bundle of the public, MIT-licensed
[OmniRoute](https://github.com/cheaper-inference/OmniRoute) project for
self-hosting on a modest Linux x64 machine.

OmniRoute's production build is memory-hungry (it needs well over 8 GB of
RAM), so this repository builds it once in GitHub Actions instead of on the
target host, and publishes the resulting tarball as a GitHub Release asset
with SHA-256 checksums.

## What it builds

- **Upstream:** `cheaper-inference/OmniRoute`
- **Pinned commit:** `deb776625545467521ed5ecb708fd220a91d2d69` (v3.8.56)
- **License:** MIT (see the `LICENSE` file included in the bundle; all
  OmniRoute code remains copyright its original authors)
- **Target:** Linux x64, Node.js 24
- **Bundler:** webpack (`OMNIROUTE_USE_TURBOPACK=0`), upstream's own
  `npm run build`, unmodified upstream source

No upstream source is vendored or patched here. The workflow checks out the
pinned upstream commit, verifies `HEAD` matches the pin, installs
dependencies from the upstream lockfile with `npm ci`, runs the upstream
build, completes the standalone bundle using upstream's own assembly
helpers, runs native-module and boot smoke checks, and packs the result.

## Provenance and verification

Each release contains:

- `omniroute-standalone-deb77662-linux-x64-node24.tar.gz` (or split parts
  if it ever exceeds the release-asset size limit)
- `SHA256SUMS`
- `BUILD_INFO.txt` — upstream commit, version, Node/npm versions, bundler,
  build date, and smoke-check results
- build logs

Verify a download with `sha256sum -c SHA256SUMS`. The bundle also carries
upstream's `BUILD_SHA` sentinel and `LICENSE`.

## Using the bundle

```bash
tar -xzf omniroute-standalone-deb77662-linux-x64-node24.tar.gz
cd standalone
DATA_DIR=/path/to/your/data PORT=20128 node dev/run-standalone.mjs
```

Configuration, data directory, and credentials are entirely the operator's
concern at runtime — this repository and its releases contain no secrets,
no environment files, and no deployment configuration. See the upstream
project's documentation for runtime configuration.

## Notes

- This is an unofficial build. OmniRoute is developed by its upstream
  authors; report application issues upstream.
- Builds run on standard GitHub-hosted runners, triggered by pushes to
  `main` or manually via `workflow_dispatch`.
