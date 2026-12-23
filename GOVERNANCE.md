# Governance

The `witty-terminal` organization maintains the Witty terminal emulator and its official
distribution and benchmark repositories.

- **Changes:** All changes go through pull requests with required CI checks passing before merge.
  Direct pushes to protected default branches (`master` on `witty`, `main` on ecosystem repos)
  are avoided.
- **Authorship:** Commits and pull requests preserve contributor authorship.
- **Releases:** Releases follow semantic versioning (`X.Y.Z` or `vX.Y.Z`), built from tagged
  commits with reproducible compiler and dependency pins.
- **Packaging:** Downstream packaging repositories (`homebrew-tap`, `aur-package`) verify release
  checksums and attestations through `scripts/verify-release.sh` before updating manifests.
