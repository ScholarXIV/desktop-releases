<div align="center">

# ScholarXIV Desktop

**The AI-powered academic research platform, now as a native desktop app.**

Discover, analyze, and chat with research papers — offline-aware, with native downloads and a distraction-free window.

[![Website](https://img.shields.io/badge/website-scholarxiv.com-2ea043?style=flat-square)](https://scholarxiv.com)
[![Latest release](https://img.shields.io/github/v/release/ScholarXIV/desktop-releases?style=flat-square&label=latest&color=2ea043)](https://github.com/ScholarXIV/desktop-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ScholarXIV/desktop-releases/total?style=flat-square&color=2ea043)](https://github.com/ScholarXIV/desktop-releases/releases)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-2ea043?style=flat-square)](#-download)

</div>

<table>
  <tr>
    <td width="50%"><img src="assets/desktop-light.png" alt="ScholarXIV Desktop — light theme" /></td>
    <td width="50%"><img src="assets/desktop-dark.png" alt="ScholarXIV Desktop — dark theme" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Light</b></sub></td>
    <td align="center"><sub><b>Dark</b></sub></td>
  </tr>
</table>

> This repository hosts the **public beta installers** and their **SHA-256 checksums**. The desktop app is a lightweight native shell around [scholarxiv.com](https://scholarxiv.com) — no separate account or setup required.

---

## ⬇️ Download

Grab the latest installer for your platform from the [**Releases**](https://github.com/ScholarXIV/desktop-releases/releases/latest) page.

| Platform    | File                                         | Notes                                  |
| ----------- | -------------------------------------------- | -------------------------------------- |
| **Windows** | `ScholarXIV Setup <version>.exe`             | Choose your install location           |
| **macOS**   | `ScholarXIV-<version>-arm64.dmg` (Apple Silicon) · `ScholarXIV-<version>.dmg` (Intel) | Pick the build for your chip |
| **Linux**   | `ScholarXIV-<version>.AppImage` · `scholarxiv-desktop_<version>_amd64.deb` | AppImage runs anywhere; `.deb` for Debian/Ubuntu |

Every release also ships a `SHA256SUMS` file so you can [verify your download](#-verify-your-download).

---

## ✨ Highlights

- **🔎 Smart search & filters** — find and refine relevant papers fast.
- **💬 Context-aware chat** — ask an AI about a paper, or compare several at once.
- **📚 Offline library** — saved papers stay available when you're off the grid.
- **⬇️ Native downloads** — PDFs go straight to your Downloads folder and reveal on completion.
- **🔗 Smart links** — external links open in your system browser; the app stays focused.
- **🪟 Remembers its place** — window size, position, and maximized state persist across restarts.
- **🔐 Real OAuth** — sign in with Google, GitHub, X, or Hugging Face right inside the window.

---

## 🚀 Installation

Because these beta builds are **not yet code-signed**, each OS shows a one-time warning on first launch. Here's how to get past it safely.

<details>
<summary><b>🪟 Windows</b></summary>

<br>

1. Run `ScholarXIV Setup <version>.exe`.
2. SmartScreen may say *"Windows protected your PC."* Click **More info → Run anyway**.
3. Follow the installer and pick your install location.

</details>

<details>
<summary><b>🍎 macOS</b></summary>

<br>

1. Open the `.dmg` and drag **ScholarXIV** into **Applications**.
2. Gatekeeper may say the app *"can't be opened because Apple cannot check it for malware."*
3. **Right-click** the app in Finder → **Open → Open**.

Or clear the quarantine flag from Terminal:

```sh
xattr -cr /Applications/ScholarXIV.app
```

</details>

<details>
<summary><b>🐧 Linux</b></summary>

<br>

**AppImage** — make it executable and run:

```sh
chmod +x ScholarXIV-*.AppImage
./ScholarXIV-*.AppImage
```

**Debian / Ubuntu (`.deb`):**

```sh
sudo apt install ./scholarxiv-desktop_*_amd64.deb
```

</details>

---

## 🔒 Verify your download

Each release includes SHA-256 checksums so you can confirm your installer wasn't corrupted or tampered with.

```sh
# macOS / Linux
shasum -a 256 -c SHA256SUMS

# Windows (PowerShell) — compare against the value in SHA256SUMS
Get-FileHash ".\ScholarXIV Setup <version>.exe" -Algorithm SHA256
```

---

## ❓ FAQ

**Is my data safe?**
The desktop app is a thin, secure shell that loads [scholarxiv.com](https://scholarxiv.com). It bundles no server and no copy of your data — your session simply lives in a native window.

**Why the "unrecognized app" warning?**
These beta builds aren't code-signed yet. Code signing and notarization are on the roadmap; until then, the steps above are safe to follow.

**Where do downloaded papers go?**
Straight to your system **Downloads** folder (duplicates get a ` (1)` suffix), and the folder is revealed when the download finishes.

**Found a bug or have a request?**
Please [open an issue](https://github.com/ScholarXIV/desktop-releases/issues) — feedback shapes the next release.

---

<div align="center">

Made with care by the **ScholarXIV** team · [scholarxiv.com](https://scholarxiv.com)

</div>
