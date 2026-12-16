# codex-android-16k

Public CI builder that produces **Android 15–17 (4KB & 16KB page-size) compatible**, fully static `ET_EXEC` `aarch64-unknown-linux-musl` builds of upstream [`openai/codex`](https://github.com/openai/codex) (Apache-2.0).

## Why this build exists

Official `openai/codex` Linux musl releases are compiled on 4KB-page CI hosts with `tikv-jemallocator` locked to `LG_PAGE=12` (4KB), which crashes with `<jemalloc>: Unsupported system page size` (SIGABRT) on Android 15–17 16KB-page kernels. In addition, non-root Android untrusted apps enforce SELinux `neverallow` on `link(2)` (`EACCES`) and lack standard `/etc/passwd` / `/bin/sh` paths under musl.

This repository applies minimal, auditable Apache-2.0 patches and builds verified static binaries on GitHub Actions `ubuntu-24.04-arm`:

- **16KB & 4KB page-size compatibility**: `JEMALLOC_SYS_WITH_LG_PAGE=14`, `JEMALLOC_SYS_WITH_MALLOC_CONF=narenas_ratio:0.25`, and `-Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384` (all `PT_LOAD` aligned `>= 0x4000` and congruent mod `16384`).
- **Pure static `ET_EXEC`**: `-C target-feature=+crt-static -C relocation-model=static -C link-arg=-static -C link-arg=-Wl,--no-dynamic-linker` (verified `0 PT_INTERP`, `0 DT_NEEDED`, `0 RWE`).
- **Android seccomp safety**: `AWS_LC_SYS_NO_JITTER_ENTROPY=1`.
- **Minimal Android patches (`patches/codex/`)**:
  1. `0001-android-selinux-persist-noclobber-fallback.patch` — falls back from `link(2)` (`persist_noclobber`) to `rename(2)` (`persist`) only when `PermissionDenied` (`EACCES`) is returned on Android SELinux.
  2. `0002-android-musl-shell-detect-fallback.patch` — falls back `$SHELL` → `pw_shell` → `PATH` (`bash`/`sh`) → `/bin/sh` → `/system/bin/sh`.

## Release Artifacts

Each GitHub Release (`rust-vX.Y.Z`) ships:

- `codex-aarch64-unknown-linux-musl.zst` — `zstd -19` compressed full `codex` binary (supports both `codex app-server` and interactive `codex` CLI/TUI, with built-in `arg0` `apply_patch`).
- `codex-aarch64-unknown-linux-musl.zst.sha256` & `codex-aarch64-unknown-linux-musl.sha256` — dual SHA-256 digests (compressed + uncompressed).
- `SHA256SUMS` — checksums for all release files.
- `manifest.json` — machine-readable metadata (`tag`, `codex_version`, `upstream_commit`, sizes, SHA-256 hashes).
- `LICENSE`, `NOTICE`, `MODIFICATIONS.txt`, `THIRD_PARTY_LICENSES.txt` — full Apache-2.0 compliance bundle.

## Triggering a Build

1. Open **Actions → Build Codex Binary (Android 16KB aarch64-musl) → Run workflow**.
2. Set `codex_tag` to `latest` (automatically resolves the latest stable `rust-v*` release of `openai/codex`) or a specific tag such as `rust-v0.178.0`.
3. Keep `publish_release: true` to automatically create/update a GitHub Release when all ELF/16KB/license gates pass.

The workflow also checks daily for new stable `openai/codex` releases and skips immediately (in ~5 seconds) if a matching Release has already been published.

## License & Attribution

This repository's scripts and patches are licensed under the **Apache License 2.0** ([LICENSE](LICENSE)).
Upstream `openai/codex` is copyright OpenAI and licensed under the **Apache License 2.0**; upstream `LICENSE`, `NOTICE`, modification notices (`MODIFICATIONS.txt`), and third-party crate inventories (`THIRD_PARTY_LICENSES.txt`) are bundled in every release in compliance with Apache-2.0 §4.
