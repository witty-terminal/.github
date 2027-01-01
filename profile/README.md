<div align="center">
  <h1>Witty Terminal</h1>
  <p>
    <strong>Built for humans and AI agents.</strong>
  </p>
  <p>
    An independent, native, cross-platform terminal emulator and embeddable engine written in
    <a href="https://vlang.io"><strong>V</strong></a>. GPU-accelerated daily driver on the desktop
    (<strong>Metal</strong> on macOS, <strong>OpenGL 4.3</strong> on Linux and Windows, plus
    native Wayland <code>wl_shm</code>), and a first-class headless runtime for autonomous agents
    with <code>--headless</code>, <code>--agent</code>, structured screen diffs, and opt-in local MCP.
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
    <a href="https://github.com/witty-terminal/benchmarks/actions/workflows/ci.yml">
      <img src="https://img.shields.io/github/actions/workflow/status/witty-terminal/benchmarks/ci.yml?branch=main&style=flat&logo=github&label=benchmarks" alt="benchmarks CI">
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
    <a href="https://witty-terminal.github.io/"><strong>Website</strong></a> ·
    <a href="https://github.com/witty-terminal/witty/blob/master/ROADMAP.md"><strong>Roadmap</strong></a> ·
    <a href="https://github.com/orgs/witty-terminal/projects/1"><strong>Project Board</strong></a> ·
    <a href="https://github.com/witty-terminal/witty"><strong>witty</strong></a> ·
    <a href="https://github.com/witty-terminal/homebrew-tap"><strong>homebrew-tap</strong></a> ·
    <a href="https://github.com/witty-terminal/aur-package"><strong>aur-package</strong></a> ·
    <a href="https://github.com/witty-terminal/scoop-bucket"><strong>scoop-bucket</strong></a> ·
    <a href="https://github.com/witty-terminal/benchmarks"><strong>benchmarks</strong></a> ·
    <a href="../ENGINEERING_STANDARDS.md"><strong>Standards</strong></a> ·
    <a href="../CONTRIBUTING.md"><strong>Contributing</strong></a> ·
    <a href="../SECURITY.md"><strong>Security</strong></a>
  </p>
</div>

---

## Install

- **Homebrew (macOS Apple Silicon and Linux x86_64/arm64):**
  ```sh
  brew tap witty-terminal/tap
  brew install witty
  ```
- **Arch Linux AUR (`witty-bin` prebuilt or `witty` source build):**
  ```sh
  yay -S witty-bin
  ```
- **Windows (WinGet):**
  ```sh
  winget install WittyTerminal.Witty
  ```
- **Windows (Scoop):**
  ```sh
  scoop bucket add witty https://github.com/witty-terminal/scoop-bucket
  scoop install witty
  ```
- **MCP Registry:** `io.github.witty-terminal/witty-mcp` (`.mcpb` bundles attached to each release).
- **GitHub Releases:** Download prebuilt archives from
  [`witty-terminal/witty/releases`](https://github.com/witty-terminal/witty/releases).

## Built for Humans and AI Agents

### For humans
- **Native Desktop Rendering:** Metal backend on macOS arm64 (Display P3, triple-buffered swap
  chain, precompiled `witty.metallib`), OpenGL 4.3 on Linux and Windows with custom GLSL shaders
  via `glslang` and `spirv-cross`, and a native Wayland `wl_shm` software window backend
  (`apprt/sw_wayland`).
- **Fast VT Core and Protocols:** DEC ANSI parser state machine, UTF-8 decoder, scrollback page
  list, hyperlinks, semantic prompts, OSC 52 clipboard, Kitty keyboard protocol, and Kitty graphics
  protocol with animations and Unicode placeholders.
- **SIMD Acceleration:** Native Highway and `simdutf` bridge accelerating UTF-8 decoding,
  escape sequence scanning, and Base64 decoding on native targets.
- **Fonts, Config, and CLI:** FreeType + Fontconfig on Linux, CoreText on macOS, HarfBuzz text
  shaping, Ghostty-compatible config (`$XDG_CONFIG_HOME/witty/config.witty` and themes),
  `+validate-config`, `+list-themes`, `+list-fonts`, `+list-keybinds`, `+show-face`, and shell
  integration for Bash, Zsh, Fish, Elvish, and Nushell.
- **FastC Incremental Builds:** Native incremental compilation for quick local iteration alongside
  signed multi-platform releases.

### For AI agents and automation
- **Headless and Machine-Readable Modes:** Run with `--headless` (no display server or GPU
  window required) and `--agent` (structured JSON output with quiet logging).
- **Session and Screen API:** Manage local headless sessions via `witty session` (`create`,
  `wait`, `inspect`, `events`, `screenshot`, `close`) and read plain text, JSON snapshots, or
  incremental diffs via `witty screen`.
- **Opt-In Local MCP Server:** Connect coding agents directly over stdio with `witty mcp
  [--session=<id>] [--allow-input]`. PTY input stays disabled unless `--allow-input` is passed.
- **Display-Free Screenshots:** Render PNG captures without a desktop session using
  `witty screenshot --output=<path.png> [--session=<id>]` or `--renderer=software`.
- **Embeddable Engine (`libwitty-vt`):** C ABI (`witty/vt.h`) shipped as a shared library on
  macOS, Linux, and Windows, plus a standalone WASM module.

## Measured Highlights

Reproducible measurements from
[`witty-terminal/benchmarks`](https://github.com/witty-terminal/benchmarks)
([`BENCHMARKS.md`](https://github.com/witty-terminal/benchmarks/blob/main/BENCHMARKS.md),
[CI run `51494123650`](https://github.com/witty-terminal/benchmarks/actions/runs/51494123650))
evaluating `witty-terminal/witty@master` (`1882343`) against Ghostty 1.4.0, Kitty (0.45.0 on
Linux, 0.51.1 on macOS), and Alacritty 0.16.1 (Linux):

| Platform & Scope | Metric | Witty | Ghostty | Kitty | Alacritty |
|---|---|---:|---:|---:|---:|
| **Linux** (`ubuntu-26.04`, Xvfb + `llvmpipe`) | Warm startup p50 (ms, n=10) | **88.124** | 293.464 | 596.170 | **54.632** |
| **Linux** (`ubuntu-26.04`, Xvfb + `llvmpipe`) | Cold startup p50 (ms) | 634.544 | 975.669 | 880.331 | **94.389** |
| **Linux** (`ubuntu-26.04`, Xvfb + `llvmpipe`) | Post-100k RSS / delta (MiB) | **240.484** (+30.301) | 272.520 (+15.961) | 566.062 (+374.137) | 423.527 (+289.430) |
| **Linux** (`ubuntu-26.04`, Xvfb + `llvmpipe`) | Live-PTY `dense_ascii` (MiB/s) | 33.561 | **115.388** | 39.243 | 51.482 |
| **Linux** (`ubuntu-26.04`) | Installed prefix size (MiB) | 28.47 | 33.77 | 33.06 | **8.40** |
| **macOS** (`macos-15`, `arm64`) | Installed `.app` bundle size (MiB) | **33.92** | 64.18 | 245.26 | n/a |
| **macOS** (`macos-15`, `arm64`) | `witty-bench` `terminal-stream:dense_ascii` | **164.329 MiB/s** | n/a | n/a | n/a |

- **Linux scope note:** Live-PTY and startup tests on `ubuntu-26.04` run under Xvfb with Mesa
  `llvmpipe` software OpenGL; GPU rasterization figures are software-emulated and are never
  averaged with macOS. Internal `witty-bench` `terminal-stream:dense_ascii` on Linux reached
  `376.018 MiB/s` (`53.189 ms` p50).
- **macOS scope note:** Headless `macos-15` CI runners lack WindowServer/NSGL, so live GUI startup,
  PTY throughput, and memory runs were skipped (`witty` and `ghostty` timed out at 30.0s, `kitty`
  failed NSGL pixel format init, and `alacritty` cask is disabled on Homebrew). Artifact sizes and
  `witty-bench` microbenchmarks (`terminal-stream:dense_ascii` `164.329 MiB/s`,
  `terminal-parser:dense_ascii` `47.661 MiB/s`, `terminal-stream:sgr_color_flood` `34.203 MiB/s`,
  `codepoint-width:simd` `66.420 MiB/s`) ran directly on `macos-15`.

## Ecosystem Repositories

| Repository | Purpose | Status |
|---|---|---|
| [`witty-terminal/witty`](https://github.com/witty-terminal/witty) | Core terminal emulator, `libwitty-vt`, and build driver in V | Active |
| [`witty-terminal/homebrew-tap`](https://github.com/witty-terminal/homebrew-tap) | Official Homebrew tap (`Formula/witty.rb`) and release verification | Active |
| [`witty-terminal/aur-package`](https://github.com/witty-terminal/aur-package) | Arch Linux AUR definitions (`witty-bin` and `witty`) | Active |
| [`witty-terminal/scoop-bucket`](https://github.com/witty-terminal/scoop-bucket) | Official Windows Scoop bucket (`bucket/witty.json`, currently `0.0.16`) | Active |
| [`witty-terminal/benchmarks`](https://github.com/witty-terminal/benchmarks) | Reproducible multi-OS terminal benchmark suite | Active |
| [`witty-terminal/website`](https://github.com/witty-terminal/website) | Official Astro website and documentation source (`witty-terminal.github.io`) | Active |
| [`witty-terminal/witty-terminal.github.io`](https://github.com/witty-terminal/witty-terminal.github.io) | GitHub Pages root portal deployment (`https://witty-terminal.github.io/`) | Active |
| [`witty-terminal/.github`](https://github.com/witty-terminal/.github) | Organization profile, engineering standards, governance, and templates | Active |

## Governance and Community

- **Roadmap:** Read the public [ROADMAP.md](https://github.com/witty-terminal/witty/blob/master/ROADMAP.md)
  or track live status on the [Witty Roadmap project board](https://github.com/orgs/witty-terminal/projects/1).
- **Standards and Governance:** [Engineering Standards](../ENGINEERING_STANDARDS.md) ·
  [Governance](../GOVERNANCE.md) · [Contributing](../CONTRIBUTING.md)
- **Community and Security:** [Security Policy](../SECURITY.md) ·
  [Code of Conduct](../CODE_OF_CONDUCT.md) · [Support](../SUPPORT.md)
- **License and Attribution:** MIT License. Independent V project (includes early MIT-licensed
  origins from [Ghostty](https://ghostty.org/)).
