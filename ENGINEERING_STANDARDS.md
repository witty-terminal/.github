# Witty Engineering Standards (`ENGINEERING_STANDARDS.md`)

**Status:** Active Organization Standard
**Applies To:** All repositories in [`witty-terminal`](https://github.com/witty-terminal)
(`witty`, `homebrew-tap`, `aur-package`, `benchmarks`, `.github`).

---

## 1. Compiler, Backend, and Dependency Pinning

1. **Unpatched Upstream V and Pinned Reproducibility:**
   - `witty` builds against an unpatched upstream `vlang/v` compiler (`master >= 93c1c9df6b` /
     `0.5.3+`) with zero global compiler patches.
   - CI and reproducible releases use the pinned upstream `vlang/v` commit, `vlang/vc` bootstrap
     snapshot, and `vlang/ui` revision recorded in `.github/scripts/install-v.sh` and
     `.github/scripts/install-ui.sh`.
   - Source packaging (`aur-package/witty/PKGBUILD`, `homebrew-tap`) reproduces those exact pinned
     revisions (or a compatible unpatched upstream V release) and verifies single-source `VERSION`
     and `v.mod` lockstep via `tools/build version`.
2. **FastC vs C Backend Policy:**
   - FastC supports fast incremental local development (`make fastc` on macOS and default debug
     builds on Linux and macOS).
   - Release builds use `WITTY_BACKEND=c` (`make release`, `-Doptimize=ReleaseFast -Dstrip=true`)
     for deterministic, portable C-backend optimization across platforms.
   - `libwitty-vt`, `make check`, build generators, and `ci-test.sh` always run with `-b c`.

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
2. **Punctuation:** Do not use em-dashes or en-dashes in documentation, comments, or commit
   messages.
3. **Formatting:** Follow `.editorconfig` (UTF-8, LF, tabs for `.v` and `Makefile`, 2 spaces for
   `.yml`, `.yaml`, `.json`, `.rb`, and max 100 columns for Markdown).
4. **Linting:** MegaLinter runs with `APPLY_FIXES: none` across Markdown, YAML, JSON, Actions,
   ShellCheck, secret scanning, and link checking.
