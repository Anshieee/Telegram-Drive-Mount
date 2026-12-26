<div align="center">

# ☁️ Telegram Drive — Virtual Cloud Drive

**A personal, open-source cloud drive that uses Telegram as hidden storage behind the scenes.**

A Google Drive-like interface, a virtual `T:` drive mounted on your computer, and safe share links — all self-hosted on your own VPS, with your data belonging to you.

[![Release](https://img.shields.io/github/v/release/ptadigi/Telegram-Drive-Mount?label=release)](https://github.com/ptadigi/Telegram-Drive-Mount/releases/latest)
[![License](https://img.shields.io/github/license/ptadigi/Telegram-Drive-Mount)](LICENSE)
![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20Docker-blue)

[English](README.en.md) · [Tiếng Việt](README.md)

[Install](#-quick-install-1-click) · [Features](#-features) · [Screenshots](#-screenshots) · [Documentation](#-documentation) · [Contributing](CONTRIBUTING.md)

<br/>

<img src="web-pwa/public/og-image.png" alt="Telegram Drive — Virtual Cloud Drive" width="720" />

<br/><br/>

<img src="docs/screenshots/sync-triangle.png" alt="Three-way sync: Web/PWA · T: drive · Telegram" width="640" />

<sub><b>Three-way sync</b> — upload anywhere and it appears in the other two places: Web/PWA · T: drive · Telegram</sub>

</div>

```text
Web/PWA (VI/EN)  ─▶  td-agent (Go)  ─▶  Telegram (storage)
                     │
                  Mount T:  +  Share links  +  Multi-device
```

> **Telegram is the storage, not the interface.** You work with it like a cloud drive; Telegram stays completely hidden behind the scenes.

---

## ⚡ Quick install (1-click)

You need first: a Telegram `api_id` and `api_hash` (free at [my.telegram.org](https://my.telegram.org) → *API development tools*).

### 🪟 Windows (personal computer — mounts the T: drive)
```powershell
irm https://raw.githubusercontent.com/ptadigi/Telegram-Drive-Mount/main/deploy/install.ps1 | iex
```
This downloads `TelegramDriveSetup.exe`, verifies its checksum, and installs it together with WinFsp, the interface, and the tray icon. Or download it manually from [Releases](https://github.com/ptadigi/Telegram-Drive-Mount/releases/latest).

### 🐧 Linux / VPS (server — Ubuntu, Debian, CentOS, cPanel…)
```bash
curl -fsSL https://raw.githubusercontent.com/ptadigi/Telegram-Drive-Mount/main/deploy/install.sh | sudo bash
```
Downloads the binary, installs the `td-agent` systemd service, asks for configuration, and enables it to run in the background. When it finishes, open `http://<your-vps-ip>:8750`.

### 🐳 Docker (any platform with Docker)
```bash
curl -fsSL https://raw.githubusercontent.com/ptadigi/Telegram-Drive-Mount/main/deploy/install-docker.sh | bash
```

📖 Detailed guides for each environment (Windows / Linux / cPanel/aaPanel/1Panel / Docker / domain + HTTPS): **[docs/INSTALL.en.md](docs/INSTALL.en.md)** ([tiếng Việt](docs/INSTALL.md))

---

## ✨ Features

**Storage & Drive**
- Telegram as object storage; SQLite metadata, separating the UX from Telegram's limits.
- Folder tree, rename/move/delete (trash), starring, search.
- Telegram sign-in by QR code or phone number (2FA supported).

**Strong uploads**
- Multi-threaded queue; resumable chunked uploads (tus protocol) for large files, beyond reverse proxy limits.
- Drag and drop folders with tens of thousands of files without freezing the browser (streamed in batches).
- Web Share Target: share files from your phone straight into the PWA.

**In-browser file viewing**
- Images (zoom/pan), video & audio (streaming + seeking), PDF, text, and **docx** (rendered content).
- Colour thumbnails by file type (images, video, PDF).

**Virtual drive mount**
- WinFsp (Windows) / FUSE (Linux/macOS), the `T:` "Telegram Drive" volume.

**Multi-device**
- One server holds the session and data; other machines run the `--remote` thin client mounting over HTTPS, paired with a pairing code.

**Share links**
- Public / password / expiry / download limit / revocation.
- Share page with inline preview (image/video/pdf/docx) plus download.

**Security**
- PWA accounts (bcrypt), hashed session tokens, per-user data separation, optional Basic Auth.
- Telegram session encrypted locally with AES-256 — never sent anywhere.

---

## 📸 Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/dashboard.png" alt="Dashboard"/><br/><sub>Dashboard — file/folder/size statistics</sub></td>
    <td width="50%"><img src="docs/screenshots/drive.png" alt="Drive"/><br/><sub>Drive — file grid, colour icons by type</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/share.png" alt="Share"/><br/><sub>Safe share links (password/expiry/limit)</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/mobile.png" alt="Mobile" width="240"/><br/><sub>Phone interface (PWA, bottom nav)</sub></td>
  </tr>
</table>

---

## 🚀 Getting started after install

1. Open the interface (Windows: right-click the tray icon → *Open interface*; Linux: `http://<ip>:8750`).
2. Create the admin account, sign in to Telegram (QR or phone number).
3. Upload files, create folders, share links.
4. (Optional) Install the desktop app on your personal computer → connect it to the server with the URL + pairing code → you get the `T:` drive.

Setting up a domain + HTTPS for production: see [docs/INSTALL.en.md §5](docs/INSTALL.en.md).

---

## 🏗️ Architecture (summary)

| Component | Role |
|------------|------|
| `agent-go/` | Go backend: API, Telegram sync, VFS/mount, tray, SQLite, cache |
| `web-pwa/` | React + Vite + TypeScript PWA (Vietnamese/English UI) |
| `deploy/` | docker-compose, systemd, 1-click install scripts |
| `installer/` | Inno Setup packaging for the Windows installer |

Details: **[docs/system-architecture.md](docs/system-architecture.md)** (Vietnamese).

---

## 🛠️ Developing from source

Requirements: **Go 1.25+**, **Node.js 20+**.

```bash
# Backend
cd agent-go
$env:TD_AGENT_CONFIG = 'config.local.json'   # PowerShell; bash: export TD_AGENT_CONFIG=...
go run ./cmd/agent
# Health: curl http://127.0.0.1:8750/health

# Frontend (another terminal)
cd web-pwa
npm install
npm run dev -- --host 0.0.0.0   # open http://<lan-ip>:5173
```

`config.local.json` holds your Telegram `api_id`/`api_hash` — **do not commit it**. Building with mount + tray: `go build -tags "fuse tray" ./cmd/agent`.

Code conventions & contributing: **[docs/code-standards.md](docs/code-standards.md)** (Vietnamese) · **[CONTRIBUTING.md](CONTRIBUTING.md)**.

---

## 📚 Documentation

| Document | Contents |
|----------|----------|
| [docs/INSTALL.en.md](docs/INSTALL.en.md) | Installation for every environment + 1-click |
| [docs/API.md](docs/API.md) | REST API + cURL + N8N guide (Vietnamese) |
| [docs/project-overview-pdr.md](docs/project-overview-pdr.md) | Product overview & PDR (Vietnamese) |
| [docs/system-architecture.md](docs/system-architecture.md) | System architecture (Vietnamese) |
| [docs/codebase-summary.md](docs/codebase-summary.md) | Codebase overview (Vietnamese) |
| [docs/code-standards.md](docs/code-standards.md) | Coding conventions (Vietnamese) |
| [docs/DEPLOY.md](docs/DEPLOY.md) | VPS deployment, reverse proxy, cache, backup (Vietnamese) |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Real-world troubleshooting (Vietnamese) |
| [docs/CODE_SIGNING.md](docs/CODE_SIGNING.md) | Code signing & checksum verification (Vietnamese) |
| [CHANGELOG.md](CHANGELOG.md) | Version history |

---

## 🔒 Verifying downloads

Every release includes `SHA256SUMS.txt`:

```powershell
# Windows
certutil -hashfile TelegramDriveSetup.exe SHA256
```
```bash
# Linux
sha256sum td-agent-linux-amd64
```
Compare with the matching line in `SHA256SUMS.txt`. The current build is self-signed, so Windows SmartScreen may say "Unknown publisher" → *More info → Run anyway*. See [docs/CODE_SIGNING.md](docs/CODE_SIGNING.md) (Vietnamese).

---

## 🤝 Contributing & License

Issues and Pull Requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Released under the [LICENSE](LICENSE).

> ⚠️ This project uses Telegram as personal storage; please comply with Telegram's Terms of Service and the laws where you use it.

<div align="center">

Made with ☁️ by the community · **Innonet Agency**

</div>
