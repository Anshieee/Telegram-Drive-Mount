# Installation guide — Telegram Drive (Virtual Cloud Drive)

[English](INSTALL.en.md) · [Tiếng Việt](INSTALL.md)

This guide covers installation for **every environment**: Windows, Linux (Ubuntu/Debian/CentOS), VPS/cPanel, and Docker. Each environment has a **one-command quick install** and a manual option.

> Repo: https://github.com/ptadigi/Telegram-Drive-Mount
> Download the latest release: https://github.com/ptadigi/Telegram-Drive-Mount/releases/latest

---

## 0. Two ways to run it

| Mode | Used for | What runs |
|--------|----------|---------|
| **Server** | An always-on VPS/machine that stores the Telegram session + cache and serves the PWA | The full `td-agent` |
| **Desktop client** | A personal Windows machine, mounts the `T:` drive | The desktop app (`TelegramDriveSetup.exe`), connected to the server by URL + pairing code |

You can run **only the server** (using the web PWA), or add the **desktop** app to get a virtual drive on your computer.

**Before installing you need:** a Telegram `api_id` and `api_hash` — get them free at https://my.telegram.org → *API development tools*.

---

## 1. Windows — quick 1-click install

### Option A — One PowerShell command (recommended)
Open **PowerShell (Run as Administrator)** and paste:

```powershell
irm https://raw.githubusercontent.com/ptadigi/Telegram-Drive-Mount/main/deploy/install.ps1 | iex
```

This downloads `TelegramDriveSetup.exe`, verifies its SHA256, then runs the installer (which bundles **WinFsp**, the PWA interface, and the system tray icon).

### Option B — Download the installer manually
1. Go to [Releases](https://github.com/ptadigi/Telegram-Drive-Mount/releases/latest).
2. Download `TelegramDriveSetup.exe`.
3. (Optional) Verify the checksum:
   ```powershell
   certutil -hashfile TelegramDriveSetup.exe SHA256
   ```
   Compare with the matching line in `SHA256SUMS.txt`.
4. Run the file and follow the installer.

### After installing
- The app runs in the **system tray**. Right-click the icon → **Open interface**.
- The virtual drive mounts at **`T:` (Telegram Drive)**.
- On first open, choose
  - **Run a local server** (this machine stores everything itself), or
  - **Connect to an existing server** → enter the server URL (e.g. `https://drive.yourdomain.com`) + paste the **pairing code** created from the PWA.

> SmartScreen may show "Unknown publisher" (self-signed build). Click *More info → Run anyway*. See [CODE_SIGNING.md](CODE_SIGNING.md) (Vietnamese).

---

## 2. Linux (VPS / Ubuntu / Debian / CentOS) — quick 1-click install

### Option A — One command (binary + systemd)
```bash
curl -fsSL https://raw.githubusercontent.com/ptadigi/Telegram-Drive-Mount/main/deploy/install.sh | sudo bash
```

The script will:
- Download the latest Linux agent to `/usr/local/bin/td-agent`.
- Install (best-effort) `ffmpeg` + `poppler-utils` for video/PDF thumbnails.
- Ask for `api_id`, `api_hash`, and the Basic Auth password (can be skipped and filled in later).
- Generate the session encryption key (`TD_AGENT_SESSION_KEY`), create the `td-agent` service, and enable it in the background.

Non-interactive install (CI/script):
```bash
TD_API_ID=12345 TD_API_HASH=abcd... TD_ADMIN_PASSWORD=secret \
  bash -c "curl -fsSL https://raw.githubusercontent.com/ptadigi/Telegram-Drive-Mount/main/deploy/install.sh | sudo -E bash"
```

When it finishes: open `http://<your-vps-ip>:8750`, create the admin account, and sign in to Telegram.

Admin commands:
```bash
systemctl status td-agent
journalctl -u td-agent -f
systemctl restart td-agent
```

### Option B — Build manually from source
Requires Go 1.23+.
```bash
git clone https://github.com/ptadigi/Telegram-Drive-Mount.git
cd Telegram-Drive-Mount/agent-go
CGO_ENABLED=0 go build -o td-agent ./cmd/agent
sudo install -m 0755 td-agent /usr/local/bin/td-agent
sudo useradd --system --home /var/lib/td-agent --shell /usr/sbin/nologin td-agent
sudo install -d -o td-agent -g td-agent /var/lib/td-agent
sudo install -d /etc/td-agent
sudo cp ../deploy/config/config.example.json /etc/td-agent/config.json
sudo nano /etc/td-agent/config.json     # fill in api_id, api_hash, password
sudo cp ../deploy/td-agent.service /etc/systemd/system/td-agent.service
sudo systemctl daemon-reload
sudo systemctl enable --now td-agent
```

---

## 3. Docker (any OS with Docker) — quick 1-click install

```bash
curl -fsSL https://raw.githubusercontent.com/ptadigi/Telegram-Drive-Mount/main/deploy/install-docker.sh | bash
```

The script clones the source, asks for configuration, then runs `docker compose up -d`. By default:
- Agent: `http://<ip>:8750`
- PWA: `http://<ip>:5173`

Manually:
```bash
git clone https://github.com/ptadigi/Telegram-Drive-Mount.git
cd Telegram-Drive-Mount
cp deploy/config/config.example.json deploy/config/config.json
nano deploy/config/config.json          # fill in api_id, api_hash, password
docker compose -f deploy/docker-compose.yml up -d
docker compose -f deploy/docker-compose.yml logs -f
```

---

## 4. cPanel / aaPanel / Plesk / 1Panel

These panels are usually a **VPS with full root access** and a reverse proxy (OpenResty/Nginx/Apache) in front. The approach:

1. **Install the agent** with [Option A in section 2](#2-linux-vps--ubuntu--debian--centos--quick-1-click-install) (SSH into the VPS, run one command). The agent listens on `127.0.0.1:8750`.
   - If the panel has Docker, use [section 3](#3-docker-any-os-with-docker--quick-1-click-install).
2. **Point your domain/subdomain** at the VPS (A record).
3. **Create a reverse proxy** from `https://drive.yourdomain.com` → `http://127.0.0.1:8750`.

> ⚠️ **Required for large uploads.** The default reverse proxy in 1Panel/aaPanel limits `client_max_body_size` to `50m`, so uploads over 50MB will hang. Add this to the site's server block:
> ```nginx
> client_max_body_size 0;          # 0 = unlimited (or set 5g)
> proxy_request_buffering off;     # stream straight through, do not buffer the whole file
> proxy_read_timeout 3600s;
> proxy_send_timeout 3600s;
> ```
> then run `nginx -s reload`. If you use the Cloudflare proxy (orange cloud): the Free plan hard-blocks requests over 100MB — turn the proxy off (DNS-only) for this subdomain if you need uploads over 100MB.

> If you only have **shared cPanel hosting** (no root, no systemd/Docker), you **cannot** install the agent there. Use a small VPS for the agent and let cPanel only point the domain.

---

## 5. Domain + HTTPS (recommended for production)

**Nginx:**
```nginx
server {
  listen 443 ssl;
  server_name drive.yourdomain.com;
  ssl_certificate     /etc/letsencrypt/live/drive.yourdomain.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/drive.yourdomain.com/privkey.pem;

  client_max_body_size 0;
  proxy_request_buffering off;
  proxy_read_timeout 3600s;

  location / {
    proxy_pass http://127.0.0.1:8750;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto https;
  }
  location /v1/events {           # realtime SSE — no buffering
    proxy_pass http://127.0.0.1:8750;
    proxy_buffering off;
    proxy_cache off;
  }
}
```

**Caddy (handles HTTPS itself):**
```caddy
drive.yourdomain.com {
  reverse_proxy 127.0.0.1:8750
}
```

---

## 6. Configuration (`config.json`)

```json
{
  "host": "0.0.0.0",
  "port": 8750,
  "data_dir": "/var/lib/td-agent",
  "telegram": { "api_id": 0, "api_hash": "" },
  "auth": { "mode": "basic", "username": "admin", "password": "change-this-password" },
  "cache": { "mode": "smart", "max_bytes": 10737418240 }
}
```

| Field | Meaning |
|--------|---------|
| `telegram.api_id` / `api_hash` | From my.telegram.org. Required to sign in to Telegram. |
| `auth.mode` | `open` (PWA account only) or `basic` (adds an HTTP Basic Auth layer). |
| `cache.mode` | `smart` (LRU, recommended) / `cloud_only` (delete after sync) / `mirror` (keep everything). |
| `cache.max_bytes` | Maximum local cache size in bytes. 10 GiB in the example above. |

**Useful environment variables:** `TD_AGENT_CONFIG` (config path), `TD_AGENT_DATA_DIR`, `TD_AGENT_PORT`, `TD_AGENT_SESSION_KEY` (AES-256 key encrypting the session at rest — the installer/script generates it).

---

## 7. Video & PDF thumbnails (optional)

Images always get thumbnails. For **video/PDF** thumbnails, the machine running the agent needs:
```bash
# Debian/Ubuntu
sudo apt-get install -y ffmpeg poppler-utils
```
Without them nothing breaks — files still upload normally, they just show an icon instead of a preview image.

---

## 8. Uninstalling

**Windows:** Settings → Apps → *Telegram Drive* → Uninstall (or run `unins000.exe` in the install folder).

**Linux:**
```bash
sudo systemctl disable --now td-agent
sudo rm /etc/systemd/system/td-agent.service /usr/local/bin/td-agent
sudo rm -rf /etc/td-agent /var/lib/td-agent      # DELETES data/cache too
sudo userdel td-agent
```

**Docker:**
```bash
docker compose -f deploy/docker-compose.yml down -v
```

---

Hit an error? See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) (Vietnamese; collected from real incidents: large uploads, SSE behind proxies, mounting, thumbnails, sharing…).
