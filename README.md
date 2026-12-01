<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="docs/showcase/sigma-x-app.png" alt="TeXEq SigmaX" width="84">
</p>

<h1 align="center">TeXEq 3.1.0 (SigmaX)</h1>

<p align="center">
  <strong>Equations in Office, solved for good.</strong><br>
  <em>A modern equation engine rebuilt from the ground up for research papers and lecture slides — on macOS and Windows.</em>
</p>

<p align="center">
  <a href="https://github.com/Rancho-123/texeq/releases/tag/v3.1.0"><img src="docs/badges/version-3.1.0.svg" alt="version 3.1.0"></a>
  <img src="docs/badges/platforms.svg" alt="macOS & Windows">
  <img src="docs/badges/notarized.svg" alt="Apple notarized">
  <img src="docs/badges/office.svg" alt="Office 2019 / 2021 / 365">
  <img src="docs/badges/engine.svg" alt="KaTeX engine">
  <img src="docs/badges/trial.svg" alt="15-day free trial">
  <img src="docs/badges/edu.svg" alt="edu free 3 years">
</p>

<p align="center">
  <a href="https://texeq.aiyance.wang/en.html"><b>Official Website</b></a> ·
  <a href="https://github.com/Rancho-123/texeq/releases/latest"><b>Download v3.1.0</b></a> ·
  <a href="https://texeq.aiyance.wang/en.html#pricing">Pricing &amp; Free .edu Grant</a> ·
  <a href="docs/INSTALL.md">Install Guide</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/Rancho-123/texeq/issues">Issues</a>
</p>

<p align="center">
  <a href="https://texeq.aiyance.wang/en.html"><img src="docs/showcase/hero-live.png" alt="TeXEq 3.1.0 — Equations in Office, solved for good" width="880"></a>
</p>

Convert AI derivations into Word in one click, scale equations synchronously with body text, take over legacy MathType / AxMath objects, capture formulas with built-in Cloud OCR, and round-trip seamlessly across **macOS** and **Windows**.

**No Windows VM. No multi-gigabyte TeX distribution. Install and start writing.**

---

## Six Architectural Upgrades — Giving Time Back to Science

### 01 · AI to Word — *AI derivations, straight into Word.*
> `Headings` · `Inline Math` · `Display Math`

Copy Markdown and LaTeX from **ChatGPT, Claude, Gemini, or DeepSeek** and convert headings, bold text, inline math, and display equations into native editable Word content in one click.

### 02 · Typography Sync — *Scale the text. Equations follow.*
> `Baseline Lock` · `Auto-Numbering` · `Cross-Refs`

Change paragraph font size in Word's **Home** tab and every equation scales proportionally on the exact mathematical baseline. Supports chapter-aware auto-numbering, cross-references, and batch resizing across PowerPoint slides.

### 03 · Dual Editor — *Fast in LaTeX. Fast by click.*
> `Symbol Palette` · `Two-Way Sync` · `Autocomplete`

Click symbol palettes and formula templates on the left, preview centered math in real time, and edit syntax-highlighted LaTeX source with smart command autocomplete below — powered by the built-in KaTeX engine and an offline **689-entry symbol dictionary**.

### 04 · Cloud OCR — *Snip any formula. Edit in seconds.*
> `Screen Snip` · `Clipboard OCR` · `Private API`

Capture nested integrals, matrices, and multi-line derivations from PDFs or lecture slides directly into clean LaTeX. Includes zero-setup **Official Cloud OCR** (empty snips automatically refund credits; top-up packs never expire) plus custom private API support.

### 05 · Legacy Takeover — *Legacy equations, upgraded in place.*
> `MathType` · `AxMath` · `In-Place Upgrade`

Never retype old MathType or AxMath objects in existing papers and course decks. Double-click directly in Word or PowerPoint to extract the embedded TeX / LaTeX source and upgrade in place while preserving position, size, rotation, and z-order. (Image-only objects that lack source are left safely untouched.)

### 06 · Cross-Platform — *Start on Mac. Finish on Windows.*
> `macOS` · `Windows` · `Zero Broken Fonts`

Pass the exact same `.docx` or `.pptx` file between macOS and Windows and double-click to keep editing — while advisors and collaborators without TeXEq still see crisp, print-grade vector equations with zero broken fonts.

---

## Interface & Visual Showcase (Official Website 1:1 Previews)

| 01 · AI to Word | 02 · Typography Sync |
| :---: | :---: |
| ![AI derivations straight into Word](docs/showcase/cap-01-ai-to-word.png) | ![Scale text and equations follow synchronously](docs/showcase/cap-02-font-sync.png) |
| One-click Markdown & LaTeX conversion from DeepSeek / ChatGPT into Word | Proportional scaling with exact mathematical baseline lock |

| 03 · Dual Editor | 04 · Cloud OCR |
| :---: | :---: |
| ![Live two-way LaTeX editor and symbol palette](docs/showcase/cap-03-dual-editor.png) | ![Built-in Cloud OCR formula capture](docs/showcase/cap-04-cloud-ocr.png) |
| Symbol palette + centered live preview + syntax-highlighted LaTeX | Snip nested integrals & matrices from PDFs straight into LaTeX |

| 05 · Legacy Takeover | 06 · Cross-Platform (Mac ↔ Windows) |
| :---: | :---: |
| ![Double-click legacy MathType and AxMath takeover](docs/showcase/cap-05-legacy-takeover.png) | ![Seamless macOS and Windows round-trip editing](docs/showcase/cap-06-cross-platform.png) |
| Double-click old MathType / AxMath OLE objects to upgrade in place | Write on Mac, open & double-click edit seamlessly on Windows |

---

## Compatibility

| Component | macOS | Windows |
| --- | --- | --- |
| Operating System | macOS 15 (Sequoia) or later | Windows 10 / 11 |
| Architecture | Apple silicon (`arm64`) | Universal (`x64` / `ARM64` / `x86`) |
| Office | Microsoft Word & PowerPoint 2019 / 2021 / 365 (desktop) | Microsoft Word & PowerPoint 2019 / 2021 / 365 (desktop) |
| Signing | **Apple Developer ID signed & notarized `.pkg`** | Universal `.exe` installer |
| Equation Engine | Built-in KaTeX (offline, no TeX distribution needed) | Built-in KaTeX (offline, no TeX distribution needed) |

## Download & Install (v3.1.0)

- **GitHub Releases**: [v3.1.0 Release Page](https://github.com/Rancho-123/texeq/releases/tag/v3.1.0)
- **macOS (Apple Notarized)**: [TeXEq-3.1.0-SigmaX.pkg](https://github.com/Rancho-123/texeq/releases/download/v3.1.0/TeXEq-3.1.0-SigmaX.pkg) · [Official Mirror](https://texeq.aiyance.wang/api/download/TeXEq-3.1.0-SigmaX.pkg)
- **Windows (Universal x64 / ARM64 / x86)**: [TeXEq-3.1.0-Windows-Universal.exe](https://github.com/Rancho-123/texeq/releases/download/v3.1.0/TeXEq-3.1.0-Windows-Universal.exe) · [Official Mirror](https://texeq.aiyance.wang/api/download/TeXEq-3.1.0-Windows-Universal.exe)

Full installation steps, SHA-256 verification, and troubleshooting: [docs/INSTALL.md](docs/INSTALL.md).

## Trial, Buyout & Free 3-Year Academic Grant

- **15-Day Full-Feature Free Trial**: download and start immediately — no account or sign-up required.
- **Standard Perpetual License — \$3.99 USD / ¥25 CNY (one-time, no subscription)**:
  - Activates up to **2 devices** (universal across **macOS and Windows**, with self-service device transfer).
  - Perpetual use + 5 years of updates.
- **Free 3-Year Academic / Edu License (\$0 / ¥0)**:
  - Students, faculty, and researchers with a valid `.edu`, `.edu.cn`, `.ac.cn`, `.ac.uk`, or institutional email can claim a **free 3-year license** directly at [texeq.aiyance.wang/en.html#pricing](https://texeq.aiyance.wang/en.html#pricing).
- **Official Cloud OCR Packs**: optional, never-expiring credit packs available on demand.

## About This Repository

This repository is the **public release, documentation, and issue tracker** for TeXEq.

- **TeXEq is closed-source commercial software**; source code is not published here.
- License terms: [LICENSE.md](LICENSE.md) and [Official Legal / EULA](https://texeq.aiyance.wang/legal.html).
- Feedback & bug reports: open an [Issue](https://github.com/Rancho-123/texeq/issues) or email <rancholab@126.com>.

## Links

- Official Website (EN): <https://texeq.aiyance.wang/en.html>
- Official Website (中文): <https://texeq.aiyance.wang>
- Releases: <https://github.com/Rancho-123/texeq/releases/latest>
- FAQ: <https://texeq.aiyance.wang/faq-en.html>
- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Legal & Privacy: <https://texeq.aiyance.wang/legal.html>

---

*TeXEq is an independent product and is not affiliated with or endorsed by MathType or AxMath.*
