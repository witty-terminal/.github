<div align="center">
  <h1>Witty Terminal</h1>
  <p>
    <strong>A fast, feature-rich, cross-platform terminal emulator written in V.</strong>
  </p>
  <p>
    A translated fork of <a href="https://ghostty.org/">Ghostty</a> written in
    <a href="https://vlang.io"><strong>V</strong></a>, targeting native GPU rendering
    (<strong>Metal</strong> on macOS, <strong>OpenGL 4.3</strong> on Linux and Windows),
    SIMD-accelerated VT parsing, drop-in Ghostty configuration compatibility, and
    cross-platform distribution.
  </p>
  <p>
    <a href="https://github.com/witty-terminal/witty/actions/workflows/ci.yml">
      <img src="https://img.shields.io/github/actions/workflow/status/witty-terminal/witty/ci.yml?branch=master&style=flat&logo=github&label=witty" alt="witty CI">
    </a>
    <a href="https://github.com/witty-terminal/homebrew-tap/actions/workflows/ci.yml">
      <img src="https://img.shields.io/github/actions/workflow/status/witty-terminal/homebrew-tap/ci.yml?branch=main&style=flat&logo=github&label=homebrew-tap" alt="homebrew-tap CI">
    </a>
    <a href="https://github.com/witty-terminal/aur-package/actions/workflows/ci.yml">
      <img src="https://img.shields.io/github/actions/workflow/status/witty-terminal/aur-package/ci.yml?branch=main&style=flat&logo=github&label=aur-package" alt="aur-package CI">
    </a>
    <a href="https://github.com/witty-terminal/.github/actions/workflows/ci.yml">
      <img src="https://img.shields.io/github/actions/workflow/status/witty-terminal/.github/ci.yml?branch=main&style=flat&logo=github&label=.github" alt=".github CI">
    </a>
  </p>
  <p>
    <a href="https://github.com/witty-terminal/witty/releases/latest">
      <img src="https://img.shields.io/github/v/release/witty-terminal/witty?include_prereleases&style=flat&color=6546EF&label=Release" alt="Latest Release">
    </a>
    <img src="https://img.shields.io/badge/macOS-Metal%20%28arm64%29-3B5373?style=flat" alt="macOS Metal arm64">
    <img src="https://img.shields.io/badge/Linux-OpenGL%204.3-F97316?style=flat" alt="Linux OpenGL 4.3">
    <img src="https://img.shields.io/badge/Windows-OpenGL%204.3-0EA5E9?style=flat" alt="Windows OpenGL 4.3">
    <img src="https://img.shields.io/badge/License-MIT-34D399?style=flat" alt="MIT License">
  </p>
  <p>
    <a href="https://witty-terminal.github.io/witty/"><strong>Website</strong></a> ·
    <a href="https://github.com/witty-terminal/witty"><strong>witty</strong></a> ·
    <a href="https://github.com/witty-terminal/homebrew-tap"><strong>homebrew-tap</strong></a> ·
    <a href="https://github.com/witty-terminal/aur-package"><strong>aur-package</strong></a> ·
    <a href="https://github.com/witty-terminal/benchmarks"><strong>benchmarks</strong></a> ·
    <a href="../ENGINEERING_STANDARDS.md"><strong>Standards</strong></a> ·
    <a href="../CONTRIBUTING.md"><strong>Contributing</strong></a> ·
    <a href="../SECURITY.md"><strong>Security</strong></a>
  </p>
</div>

---

## Install

- **Homebrew (macOS Apple Silicon and Linux x86_64):**
  ```sh
  brew tap witty-terminal/tap
  brew install witty
  ```
- **Arch Linux AUR (`witty-bin` prebuilt or `witty` source build):**
  ```sh
  yay -S witty-bin
  ```
- **GitHub Releases:** Download prebuilt archives from
  [`witty-terminal/witty/releases`](https://github.com/witty-terminal/witty/releases).

## Core Architecture

- **VT Core and Protocols:** DEC ANSI parser state machine, UTF-8 decoder, scrollback page list,
  hyperlinks, semantic prompts, OSC 52 clipboard, Kitty keyboard protocol, and Kitty graphics
  protocol including animations and Unicode placeholders.
- **SIMD Acceleration:** Native Highway and `simdutf` bridge accelerating UTF-8 decoding,
  escape sequence scanning, and Base64 decoding on native targets.
- **GPU Renderers:** Metal backend on macOS (with Display P3, triple-buffered swap chain, and
  precompiled `witty.metallib`) and OpenGL 4.3 backend on Linux and Windows with custom GLSL
  shaders via `glslang` and `spirv-cross`.
- **Font Discovery and Shaping:** FreeType + Fontconfig on Linux, CoreText on macOS, and HarfBuzz
  text shaping.
- **Configuration and CLI:** Ghostty-compatible config (`$XDG_CONFIG_HOME/witty/config.witty`
  and themes), `+validate-config`, `+list-themes`, `+list-fonts`, `+list-keybinds`, `+show-face`,
  and shell integration for Bash, Zsh, Fish, Elvish, and Nushell.

## Ecosystem Repositories

| Repository | Purpose | Status |
|---|---|---|
| [`witty-terminal/witty`](https://github.com/witty-terminal/witty) | Core terminal emulator, `libwitty-vt`, and build driver in V | Active |
| [`witty-terminal/homebrew-tap`](https://github.com/witty-terminal/homebrew-tap) | Official Homebrew tap (`Formula/witty.rb`) and release verification | Active |
| [`witty-terminal/aur-package`](https://github.com/witty-terminal/aur-package) | Arch Linux AUR definitions (`witty-bin` and `witty`) | Active |
| [`witty-terminal/benchmarks`](https://github.com/witty-terminal/benchmarks) | Reproducible multi-OS terminal benchmark suite | Active |
| [`witty-terminal/.github`](https://github.com/witty-terminal/.github) | Organization profile, engineering standards, governance, and templates | Active |

## Governance and Community

- **Standards and Governance:** [Engineering Standards](../ENGINEERING_STANDARDS.md) ·
  [Governance](../GOVERNANCE.md) · [Contributing](../CONTRIBUTING.md)
- **Community and Security:** [Security Policy](../SECURITY.md) ·
  [Code of Conduct](../CODE_OF_CONDUCT.md) · [Support](../SUPPORT.md)
