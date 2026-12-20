<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg">
    <img src="docs/readme/banner-light.svg" width="100%" alt="Remote VibeCoder — Keep coding with Claude Code from your phone">
  </picture>
</p>

<p align="center">
  <img alt="Mobile PWA" src="https://img.shields.io/badge/Mobile-PWA-f59e0b?style=for-the-badge&labelColor=1a1a1a">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-LTS-339933?style=for-the-badge&logo=node.js&logoColor=white&labelColor=1a1a1a">
  <img alt="React + TypeScript" src="https://img.shields.io/badge/React_18-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white&labelColor=1a1a1a">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-Ready-d97706?style=for-the-badge&labelColor=1a1a1a">
</p>

<h3 align="center">
  Keep coding with Claude Code from your phone.<br>
  Close the tab, never lose your session.
</h3>

<p align="center">
  <a href="#start-in-30-seconds"><b>Quick Start</b></a> ·
  <a href="#what-you-can-do"><b>What you can do</b></a> ·
  <a href="#how-it-works"><b>How it works</b></a> ·
  <a href="#faq"><b>FAQ</b></a> ·
  <a href="#for-developers"><b>Developers</b></a>
</p>

---

## Start in 30 seconds

On your Linux VPS (Oracle Cloud Always Free ARM, GCP, or any Ubuntu/Debian box):

```bash
git clone https://github.com/GabryXnLab/Remote-VibeCoder.git ~/claude-mobile
cd ~/claude-mobile
bash setup.sh
```

`setup.sh` handles everything in one shot — swap, kernel tuning, Node.js LTS via `nvm`, `pnpm`, Claude Code, `uv`, Nginx + Certbot TLS, `systemd`, and cron maintenance jobs.

Then:

1. Open **`https://your-domain.com`** on your phone.
2. Log in with the password you set during setup.
3. Add it to your **Home Screen** so it launches like a native full-screen app.

---

## What you can do

- **🧵 Persistent sessions** — Every session runs inside a named tmux session (`claude-{reponame}`). Closing the tab or locking your phone only detaches the view — Claude Code and your shell keep running in the background.
- **🔄 Seamless auto-reconnect** — Exponential backoff WebSocket reconnection recovers cleanly from elevator drops, tunnel switches, and Wi-Fi ↔ 4G handoffs.
- **📱 Mobile-first touch UI** — `100dvh` viewport layout with a dedicated shortcut toolbar sitting right above the iOS/Android virtual keyboard.
- **🐙 Full GitHub integration** — Browse, clone, pull, commit, and push your repositories right from the UI using a per-user credential helper (`~/bin/git-askpass-claude.sh`).
- **📲 Installable as a PWA** — Manifest, adaptive SVG/PNG icons, and standalone full-screen mode with dark status bar theming.
- **🪶 Runs on Free-Tier VPSs** — Auto-detects RAM and selects the `Ampere A1` (1 GB) or `standard` (4 GB+) resource profile, configuring 2 GB swap and tuned `sysctl` parameters automatically.
- **🛠️ Automated maintenance** — Installs cron jobs for daily `config.json` backups, 5-minute health checks with auto-restart, and 6-hour cleanup of stale sessions and temp credentials.
- **🔒 Secure by default** — PBKDF2-SHA512 password hashing (100k iterations), `httpOnly` session cookie, localhost-only Express backend behind Nginx TLS (or Cloudflare Tunnel).

---

## How it works

```mermaid
flowchart LR
    Phone["Phone Browser / PWA"] -->|HTTPS / WSS| Proxy["Nginx (TLS) or Cloudflare Tunnel"]
    Proxy -->|localhost:3000| Express["Node.js Express + WebSocket"]
    Express --> REST["REST API<br/>(auth, repos, sessions)"]
    Express --> PTY["node-pty"]
    PTY --> Tmux["tmux<br/>(claude-{reponame})"]
    Tmux --> CLI["Claude Code / Shell"]
```

Closing your browser tab terminates only the `tmux attach` bridge inside `node-pty`. The underlying `tmux` session keeps running so you can re-attach hours later with full scrollback and context intact.

---

## FAQ

<details>
<summary><b>What happens if I lose signal?</b></summary>
<br>
Nothing breaks. Your command keeps running inside <code>tmux</code> on the server. When signal returns, the browser automatically reconnects via WebSocket with exponential backoff and re-attaches to the live session.
</details>

<details>
<summary><b>Do I need a paid VPS?</b></summary>
<br>
No. Remote VibeCoder runs comfortably on an Oracle Cloud Infrastructure (OCI) ARM Ampere VM (Always Free tier) or a small 1 GB RAM instance. <code>setup.sh</code> auto-detects available RAM and applies the <code>Ampere A1</code> profile with 2 GB swap and memory tuning.
</details>

<details>
<summary><b>How is access secured?</b></summary>
<br>
Your password is salted and hashed with PBKDF2-SHA512 (100,000 iterations) and never stored in plaintext. Authentication uses an <code>httpOnly</code> session cookie, Express listens strictly on <code>localhost:3000</code>, and traffic is encrypted end-to-end with Nginx + Certbot TLS or Cloudflare Tunnel. Credentials live outside the repo in <code>~/.claude-mobile/config.json</code> (<code>chmod 600</code>).
</details>

<details>
<summary><b>Nginx or Cloudflare Tunnel?</b></summary>
<br>
<code>setup.sh</code> configures <b>Nginx + Certbot</b> by default, which is fast and requires no external proxy account. If your server is behind NAT or you prefer not to open ports 80/443, use the provided <code>config/cloudflared.yml</code> template instead.
</details>

<details>
<summary><b>What happens on first run?</b></summary>
<br>
After logging in and opening a terminal in the browser, type <code>claude</code> and complete the OAuth flow to link your Anthropic account. You only need to do this once per VM.
</details>

---

## For developers

<details>
<summary><b>Repository structure</b></summary>
<br>

```text
├── setup.sh              # One-shot installer (swap, deps, Nginx + Certbot, systemd, cron)
├── client-src/           # React 18 + TypeScript + Vite PWA frontend (builds to dist/)
├── server/
│   ├── index.js          # Express + WebSocket server (localhost:3000)
│   ├── config.js         # Config loader (~/.claude-mobile/config.json)
│   ├── pty.js            # node-pty ↔ tmux ↔ WebSocket bridge
│   ├── resource-governor.js
│   ├── lib/
│   └── routes/
│       ├── ai.js         # AI proxy routes
│       ├── auth.js       # Authentication endpoints
│       ├── repos.js      # GitHub & local repo management (clone, pull, commit, push)
│       ├── sessions.js   # tmux session lifecycle
│       └── uploads.js    # File upload handling
├── gitengine/            # Python git engine (managed via uv)
├── config/
│   ├── claude-mobile.service.tmpl  # systemd unit template
│   ├── cloudflared.yml             # Cloudflare Tunnel template
│   ├── nginx.conf.tmpl             # Nginx TLS + WebSocket template
│   └── profiles/                   # Resource profiles (Ampere A1, standard)
└── docs/
    ├── config.example.json
    └── VM_MAINTENANCE_AND_SECURITY.md
```

</details>

<details>
<summary><b>Manual setup (step-by-step)</b></summary>
<br>

### 1. Swap
```bash
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 2. Dependencies
```bash
sudo apt-get install -y git tmux curl build-essential nginx certbot python3-certbot-nginx
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
npm install -g pnpm @anthropic-ai/claude-code
```

### 3. App
```bash
git clone https://github.com/GabryXnLab/Remote-VibeCoder.git ~/claude-mobile
cd ~/claude-mobile/server && pnpm install
cd ~/claude-mobile/client-src && pnpm install && pnpm run build
```

### 4. Config
```bash
mkdir -p ~/.claude-mobile && chmod 700 ~/.claude-mobile
# Create ~/.claude-mobile/config.json using docs/config.example.json as schema.
chmod 600 ~/.claude-mobile/config.json
```

### 5. Service
```bash
sudo cp ~/claude-mobile/config/claude-mobile.service /etc/systemd/system/claude-mobile@$USER.service
sudo systemctl daemon-reload && sudo systemctl enable --now claude-mobile@$USER
```

</details>

<details>
<summary><b>Verification & logs</b></summary>
<br>

```bash
curl http://localhost:3000/api/health
# → {"ok":true, "uptime":...}

curl http://localhost:3000/api/auth/me
# → {"authenticated":false}

tmux ls
# → shows active claude-* sessions

sudo systemctl status claude-mobile@$USER
sudo journalctl -u claude-mobile@$USER -f
```

</details>

<details>
<summary><b>Critical operational notes</b></summary>
<br>

- **node-pty / systemd**: requires `build-essential` for native compilation. Do **not** add `PrivateDevices=true` to the systemd unit — it blocks `/dev/ptmx`.
- **Cloudflare Tunnel**: do **not** add `disableChunkedEncoding` to `cloudflared.yml` — it breaks WebSocket upgrades.
- **Config security**: `~/.claude-mobile/config.json` contains your hashed password, session secret, and GitHub PAT. It lives outside the repository — never share it, commit it, or make it world-readable (`chmod 600 ~/.claude-mobile/config.json`). See `docs/config.example.json` for the schema.
- **Git credentials**: `setup.sh` installs `~/bin/git-askpass-claude.sh` so git operations authenticate with your PAT without storing tokens in `.git/config` or remote URLs.

</details>

---

<p align="center">
  <sub>Built for coding on the go · <a href="https://github.com/GabryXnLab/Remote-VibeCoder">Remote VibeCoder</a></sub>
</p>
