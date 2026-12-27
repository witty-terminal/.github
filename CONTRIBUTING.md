# Contributing to Witty Terminal

Thank you for contributing to the `witty-terminal` ecosystem.

## Workflow

1. Check the [Witty Roadmap](https://github.com/orgs/witty-terminal/projects/1) before opening
   large pull requests so work is coordinated and duplicate effort is avoided.
2. Fork the target repository and create a topic branch from its default branch (`master` on
   `witty-terminal/witty`, `main` on ecosystem repositories).
3. Keep pull requests focused, in English, and free of unrelated formatting changes.
4. Preserve original author attribution on commits.

## Verification

- **Core repository (`witty-terminal/witty`):**
  - Run `make check` for source verification.
  - Run `bash .github/scripts/ci-test.sh` to execute the test suite.
  - Follow `.github/scripts/install-v.sh` and `.github/scripts/install-ui.sh` for pinned V and
    `vlang/ui` revisions, and run `make patch-v` before building locally.
- **Packaging repositories (`homebrew-tap`, `aur-package`):**
  - Update release checksums only from verified release outputs (`scripts/verify-release.sh`).
  - Keep `.SRCINFO` synchronized with `makepkg --printsrcinfo` in `aur-package`.
- **Benchmarks (`benchmarks`):**
  - Never invent or hardcode benchmark metrics; all published numbers must come from recorded CI
    or reproducible host runs.
