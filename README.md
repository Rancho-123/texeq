<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>

<h1 align="center">TeXEq 3.1.0</h1>

<p align="center">
  <strong>A next-generation MathType / AxMath-style equation engine for Microsoft Word &amp; PowerPoint on macOS and Windows.</strong><br>
  <em>Write on Mac. Continue on Windows. Keep every equation editable.</em>
</p>

<p align="center">
  <a href="https://texeq.aiyance.wang/en.html"><img src="docs/badges/version-3.1.0.svg" alt="version 3.1.0"></a>
  <img src="docs/badges/platforms.svg" alt="macOS & Windows">
  <img src="docs/badges/notarized.svg" alt="Apple notarized">
  <img src="docs/badges/office.svg" alt="Office 2019 / 2021 / 365">
  <img src="docs/badges/engine.svg" alt="KaTeX engine">
  <img src="docs/badges/trial.svg" alt="15-day free trial">
  <img src="docs/badges/edu.svg" alt="edu free 3 years">
</p>

<p align="center">
  <a href="https://texeq.aiyance.wang/en.html"><b>Website</b></a> ·
  <a href="https://texeq.aiyance.wang/en.html#download">Download</a> ·
  <a href="https://texeq.aiyance.wang/en.html#pricing">Pricing &amp; Edu Free</a> ·
  <a href="docs/INSTALL.md">Install Guide</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/Rancho-123/texeq/issues">Issues</a>
</p>

<p align="center">
  <a href="https://texeq.aiyance.wang/en.html"><img src="docs/social-preview.png" alt="TeXEq — modern equation engine for Word & PowerPoint on macOS and Windows" width="840"></a>
</p>

TeXEq is a lightweight, native equation editor built for **Microsoft Word and PowerPoint on both macOS and Windows**. Designed for researchers, educators, and students, it combines live LaTeX editing, one-click AI Markdown-to-Word conversion, MathType / AxMath legacy equation takeover, built-in Cloud OCR, and true vector output in one seamless workflow.

**No Windows VM. No multi-gigabyte TeX distribution. Install and start writing.**

## Highlights in v3.1

### 1. Native Cross-Platform: macOS & Windows

- Dedicated **TeXEq** Ribbon tab in both Microsoft Word and PowerPoint on **macOS (Apple silicon, Apple Developer ID notarized)** and **Windows 10 / 11 (Universal x64 / ARM64 / x86)**.
- Seamless round-trip collaboration: create equations on Mac, open and double-click edit them on Windows (and vice versa) with zero garbled symbols.

### 2. One-Click AI Derivations to Word

- Paste Markdown / LaTeX output directly from ChatGPT, Claude, Gemini, or DeepSeek and convert formulas cleanly into native, editable Word equations in one click.

### 3. MathType & AxMath Legacy Equation Takeover

- Double-click compatible legacy MathType / AxMath OLE equation objects in existing `.docx` and `.pptx` documents.
- TeXEq extracts the embedded TeX / LaTeX source, opens it in the live editor, and replaces it in place while preserving position, size, rotation, and z-order as closely as possible.
- If a legacy object is image-only and cannot be converted, the original object is left untouched.

### 4. Built-in Screenshot Cloud OCR

- Capture equations from PDFs, papers, textbooks, or slides and convert them straight to clean LaTeX.
- Official Cloud OCR works out of the box with no API key setup required (top-up packs never expire; optional custom OCR provider is also supported).

### 5. True SVG Vector Equations & Unified Word Numbering

- **PowerPoint**: inserts real SVG vector graphics that stay razor-sharp at any zoom level on projectors and in print, with double-click editing that preserves LaTeX source.
- **Word**: supports **Inline**, **Display**, and **Numbered** equations with unified auto-numbering, cross-references, font-size sync, and baseline alignment.

### 6. Live LaTeX Editor & Offline 689-Entry Dictionary

- Built-in KaTeX rendering engine — instant preview for fractions, integrals, matrices, piecewise functions, multi-line alignments, and colored equations.
- **689 searchable entries in 29 categories** available completely offline.
- Local editing and rendering keep unpublished manuscripts and teaching materials private.

## Screenshots

| PowerPoint | Word |
| --- | --- |
| ![TeXEq tab in PowerPoint with an SVG equation](docs/powerpoint.png) | ![TeXEq tab in Word with inline, display and numbered equations](docs/word.png) |
| True SVG vector equations, double-click to edit | Inline, display & numbered equations with baseline sync |

| Live Editor | Cloud OCR & Symbol Dictionary |
| --- | --- |
| ![TeXEq editor with live preview and LaTeX source](docs/editor.png) | ![Built-in Cloud OCR formula recognition](docs/ocr.png) |
| Live preview + LaTeX source side-by-side | Screenshot-to-LaTeX OCR & 689-entry offline dictionary |

## Compatibility

| Component | macOS | Windows |
| --- | --- | --- |
| OS | macOS 15 (Sequoia) or later | Windows 10 / 11 |
| Architecture | Apple silicon (arm64) | Universal (`x64` / `ARM64` / `x86`) |
| Office | Microsoft Word & PowerPoint 2019 / 2021 / 365 (desktop) | Microsoft Word & PowerPoint 2019 / 2021 / 365 (desktop) |
| Signing | **Apple Developer ID signed & notarized `.pkg`** | Universal `.exe` installer |
| Equation Engine | Built-in KaTeX (no TeX distribution needed) | Built-in KaTeX (no TeX distribution needed) |

## Download & Install

- **macOS (Apple silicon, notarized)**: [TeXEq-3.1.0-SigmaX.pkg](https://texeq.aiyance.wang/api/download/TeXEq-3.1.0-SigmaX.pkg)
- **Windows (Universal x64 / ARM64 / x86)**: [TeXEq-3.1.0-Windows-Universal.exe](https://texeq.aiyance.wang/api/download/TeXEq-3.1.0-Windows-Universal.exe)

Full installation, SHA-256 verification, and troubleshooting guide: [docs/INSTALL.md](docs/INSTALL.md).

## Trial, Pricing & Free Academic License

- **15-Day Full-Feature Free Trial**: download and start immediately — no account or sign-up required.
- **Standard Perpetual License — \$3.99 USD / ¥25 CNY (one-time, no subscription)**:
  - Activates up to **2 devices** (works across **both macOS and Windows**, with self-service device transfer).
  - Perpetual use + 5 years of updates.
- **Free 3-Year Academic / Edu License (\$0 / ¥0)**:
  - Students, faculty, and researchers with a valid `.edu`, `.edu.cn`, `.ac.cn`, `.ac.uk`, or other institutional email can claim a **free 3-year license** directly on the [official website](https://texeq.aiyance.wang/en.html#pricing).
- **Cloud OCR Top-Up Packs**: optional, never-expiring credit packs available on demand.

## About This Repository

This repository is the **public distribution, documentation, and issue tracker** for TeXEq.

- **TeXEq is closed-source commercial software**; source code is not published here.
- License terms: [LICENSE.md](LICENSE.md) and [Official Legal / EULA](https://texeq.aiyance.wang/legal.html).
- Bug reports & feature requests: open an [Issue](https://github.com/Rancho-123/texeq/issues) or use the in-app feedback entry.

## Links

- Website (EN): <https://texeq.aiyance.wang/en.html>
- Website (中文): <https://texeq.aiyance.wang>
- Changelog: [CHANGELOG.md](CHANGELOG.md)
- FAQ: <https://texeq.aiyance.wang/faq-en.html>
- Legal & Privacy: <https://texeq.aiyance.wang/legal.html>
- Contact: <rancholab@126.com>

---

*TeXEq is an independent product and is not affiliated with or endorsed by MathType or AxMath.*
