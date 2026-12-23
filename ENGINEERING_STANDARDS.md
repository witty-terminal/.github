# Witty Engineering Standards (`ENGINEERING_STANDARDS.md`)

**Status:** Active Organization Standard
**Applies To:** All repositories in [`witty-terminal`](https://github.com/witty-terminal)
(`witty`, `homebrew-tap`, `aur-package`, `benchmarks`, `.github`).

---

## 1. Compiler, Backend, and Dependency Pinning

1. **Pinned V and UI Revisions:**
   - `witty` builds against the pinned V compiler commit, `vlang/vc` bootstrap snapshot, and
     `vlang/ui` revision recorded in `.github/scripts/install-v.sh` and
     `.github/scripts/install-ui.sh`, patched by `.github/scripts/patch-v.sh`.
   - Source packaging (`aur-package/witty/PKGBUILD`) must match those exact pinned commits rather
     than building against an unpinned rolling `vlang` package.
2. **FastC vs C Backend Policy:**
   - FastC supports fast incremental local development (`make fastc`) on supported platforms.
   - Production Linux release builds set `WITTY_BACKEND=c` with `-Doptimize=ReleaseFast` and
     `-Dstrip=true` because FastC currently panics on terminal input under optimized Linux builds.
   - Tests, generators, and `make check` always run with `-b c`.

## 2. CI/CD Pinning and Security

1. **Action Pinning:**
   - Pin all third-party GitHub Actions in `.github/workflows/*.yml` to full 40-character commit
     SHAs with a trailing version comment (for example,
     `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7`).
2. **Least Privilege and Concurrency:**
   - Set workflow-level `permissions: contents: read` and `persist-credentials: false` on
     `actions/checkout` unless a job explicitly requires write access.
   - Use `concurrency` groups that cancel superseded pull request runs without cancelling default
     branch builds.
3. **Supply-Chain Verification:**
   - Release artifacts must publish `SHA256SUMS` and cryptographic verification metadata
     (Sigstore `.sigstore.json` bundles and SLSA build provenance) alongside tarballs/zips.
   - Packaging repositories (`homebrew-tap`, `aur-package`) verify releases via
     `scripts/verify-release.sh`, failing closed whenever signatures exist or
     `REQUIRE_SIGNATURES=1`.

## 3. Testing, Benchmarks, and Workstation Safety

1. **Offload Heavy Builds to CI:**
   - Run full multi-OS builds, benchmarks, and `ci-test.sh` runs on GitHub Actions CI rather than
     overloading developer workstations.
   - Local heavy V invocations, when unavoidable, must be serialized with `VJOBS=1` under a single
     lock and memory cap (never embed workstation-specific `systemd-run` or `flock` commands inside
     CI scripts or workflows).
2. **Reproducible Benchmarks Only:**
   - Never invent, extrapolate, or hardcode benchmark numbers.
   - Keep Linux and macOS measurements separated per platform, preserve raw sample data, and
     document runner conditions and caveats.

## 4. Style and Documentation Rules

1. **Language:** All commits, pull requests, issues, code comments, and documentation must be
   written in clear, concise English.
2. **Punctuation:** Do not use em-dashes in documentation, comments, or commit messages.
3. **Formatting:** Follow `.editorconfig` (UTF-8, LF, tabs for `.v` and `Makefile`, 2 spaces for
   `.yml`, `.yaml`, `.json`, `.rb`, and max 100 columns for Markdown).
4. **Linting:** MegaLinter runs with `APPLY_FIXES: none` across Markdown, YAML, JSON, Actions,
   ShellCheck, secret scanning, and link checking.
