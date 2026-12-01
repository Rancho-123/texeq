# Installation Guide (macOS & Windows)

TeXEq runs as a native desktop app plus Microsoft Office add-ins. No Homebrew, Python, or TeX distribution is required.

## 1. System Requirements

| Item | macOS | Windows |
| --- | --- | --- |
| OS | macOS 15 (Sequoia) or later | Windows 10 / 11 |
| Architecture | Apple silicon (M1 / M2 / M3 / M4+) | Universal (`x64` / `ARM64` / `x86`) |
| Office | Microsoft Word & PowerPoint 2019 / 2021 / 365 (desktop) | Microsoft Word & PowerPoint 2019 / 2021 / 365 (desktop) |
| Internet | Not required for local editing/rendering; needed for activation, Cloud OCR, and updates | Same |

---

## 2. Download & Verify (v3.1.0)

Download from the official website (<https://texeq.aiyance.wang>):

- **macOS (Apple Notarized)**: `TeXEq-3.1.0-SigmaX.pkg`
  - SHA-256: `22eed8e3a8d0f1bf892f73844dd74f2baa3a69833ee4187c92d530865aae222a`
- **Windows (Universal)**: `TeXEq-3.1.0-Windows-Universal.exe`
  - SHA-256: `50df8d5f06c5547faac4ab382c60bbd8164a2b5ef1baa1d7decf90eef3b09014`

Verify on macOS:
```bash
shasum -a 256 ~/Downloads/TeXEq-3.1.0-SigmaX.pkg
```

Verify on Windows (PowerShell):
```powershell
Get-FileHash "$env:USERPROFILE\Downloads\TeXEq-3.1.0-Windows-Universal.exe" -Algorithm SHA256
```

---

## 3. Install on macOS

1. Double-click `TeXEq-3.1.0-SigmaX.pkg` and complete the installer (the package is signed with Apple Developer ID and notarized by Apple).
2. Quit and reopen Microsoft Word and PowerPoint so the **TeXEq** Ribbon tab loads.
3. Grant **Accessibility** permission on first run so double-click editing responds inside Office:
   - Open **System Settings → Privacy & Security → Accessibility**
   - Enable **TeXEq** (or click **+** to add `/Applications/TeXEq.app`)
   - Reopen Word / PowerPoint.

---

## 4. Install on Windows

1. Close Microsoft Word and PowerPoint.
2. Run `TeXEq-3.1.0-Windows-Universal.exe` and follow the setup wizard.
3. Reopen Word or PowerPoint — the **TeXEq** tab appears in the Ribbon.

---

## 5. Trial, Buyout & Free 3-Year Academic License

- First launch automatically starts a **15-day full-feature free trial** (no account required).
- After the trial, you can activate with a one-time Standard License (2 devices across Mac & Windows) or a **free 3-year academic license** (`.edu` / `.edu.cn` / `.ac.cn` / `.ac.uk`) from <https://texeq.aiyance.wang/#pricing>.
- Existing equations remain visible, printable, and presentable even without an active license.

---

## 6. Troubleshooting

| Symptom | What to try |
| --- | --- |
| No TeXEq tab in Office | Ensure you are using the desktop Office apps, quit all Word/PowerPoint processes, and reopen. Check **Templates and Add-ins** / **COM Add-ins**. |
| macOS double-click does nothing | Verify **System Settings → Privacy & Security → Accessibility → TeXEq** is enabled, then restart Office. |
| Legacy equation won't convert | Only legacy MathType / AxMath objects that preserve extractable TeX/LaTeX source can be converted; pure bitmap images remain untouched. |

Need help? Open an [Issue](https://github.com/Rancho-123/texeq/issues) or email <rancholab@126.com>.
