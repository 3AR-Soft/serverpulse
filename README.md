<p align="center">
  <a href="https://3ar-soft.com/server-pulse/">
    <img src="assets/serverpulse-horizontal.png" alt="ServerPulse by 3AR Soft" width="380" />
  </a>
</p>

<h3 align="center">GPU-Accelerated Native Rust + GPUI SSH Client, Dual-Pane SFTP Manager, Agentless Server Monitor &amp; Android Companion</h3>

<p align="center">
  <em>~16 MB native binary · Zero Electron · Local-first AES-256 vault · One-time lifetime license ($0 / $5 / $20)</em>
</p>

<p align="center">
  <a href="https://3ar-soft.com/server-pulse/"><img src="https://img.shields.io/badge/Website-3ar--soft.com-10b981?style=flat-square" alt="Website" /></a>
  <img src="https://img.shields.io/badge/Engine-Rust%20%2B%20GPUI-dea584?style=flat-square&logo=rust&logoColor=white" alt="Rust + GPUI" />
  <img src="https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux%20%7C%20Android-38bdf8?style=flat-square" alt="Platforms" />
  <a href="https://github.com/3AR-Soft/homebrew-tap"><img src="https://img.shields.io/badge/Homebrew-3ar--soft%2Ftap-fbb040?style=flat-square&logo=homebrew&logoColor=white" alt="Homebrew Tap" /></a>
  <a href="https://github.com/3AR-Soft/scoop-bucket"><img src="https://img.shields.io/badge/Scoop-3ar%2Fserverpulse-4b5563?style=flat-square" alt="Scoop Bucket" /></a>
  <a href="https://play.google.com/store/apps/details?id=com.soft3ar.serverpulse.mobile"><img src="https://img.shields.io/badge/Google%20Play-Android%208--16-34a853?style=flat-square&logo=googleplay&logoColor=white" alt="Google Play" /></a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#installation">Install</a> ·
  <a href="#pricing">Pricing</a> ·
  <a href="#comparison-guides">Comparisons</a> ·
  <a href="https://github.com/3AR-Soft/serverpulse/issues/new/choose">Report a Bug / Request a Feature</a>
</p>

<p align="center">
  <a href="https://3ar-soft.com/server-pulse/">
    <img src="assets/serverpulse-demo.gif" alt="ServerPulse Demo — Native Rust + GPUI SSH Splits, Live Monitoring, Dual-Pane SFTP, Docker & Android" width="900" />
  </a>
</p>

---

## Why ServerPulse?

Most modern SSH clients force an uncomfortable trade-off: heavy Electron memory overhead, mandatory vendor clouds, or perpetual monthly subscriptions. **ServerPulse** takes a different engineering path:

- **Native Rust + GPUI Performance (~16 MB, Zero Electron):** Hardware-accelerated UI rendering, instant cold startup, and a tiny memory footprint across macOS, Windows, and Linux.
- **Full Infrastructure Cockpit in One Window:** Multi-pane SSH/Telnet splits, Jump Host bastion chains, agentless server & uptime telemetry, dual-pane SFTP/FTP/FTPS, Docker control, embedded IronRDP/VNC, Web GUI tabs, and a PIN-protected LAN Web PWA (`:8787`).
- **Local-First Zero-Knowledge Vault:** Keys and credentials stay encrypted locally with **AES-256-CBC (PBKDF2)**. Sync across desktop and Android using *your own* Google Drive, iCloud Drive, Dropbox, OneDrive, WebDAV, Git repository, local folder, or direct encrypted LAN QR transfer — no vendor cloud account required.
- **Pay Once, Own Forever:** Start free forever (up to 5 hosts), evaluate everything with a 14-day Pro Trial (no credit card), or unlock lifetime access with a one-time license (**$5** Android Pro / **$20** Pro Bundle).

---

## Features

| Capability | Highlights | Desktop | Android |
| :--- | :--- | :---: | :---: |
| **Native Engine** | Rust + GPUI (~16 MB binary, zero Electron) on desktop; native Android 8.0–16 app | ✅ | ✅ |
| **SSH & Telnet Terminals** | Hardware-accelerated multi-pane tmux-style splits, multi-hop Jump Host (bastion) chains, modern Ed25519 keys, OpenSSH `~/.ssh/config` & PuTTY import | ✅ | ✅ |
| **Safe Mode & Snippets** | Interactive confirmation guard preventing accidental destructive commands on production servers, plus reusable command snippets | ✅ | ✅ |
| **Agentless Server Monitoring** | Live CPU, RAM, Disk, Load, and listening ports directly over SSH — zero server-side daemons or agents to install | ✅ | ✅ |
| **Uptime Probes & Telegram Alerts** | Active TCP, UDP, HTTP, and ICMP uptime monitoring with instant Telegram Bot outage & recovery notifications | ✅ | ✅ |
| **Dual-Pane File Manager** | Midnight Commander-style side-by-side SFTP, FTP, and FTPS file manager with inline view/edit, transfers, and `chmod` | ✅ | ✅ |
| **Docker Container Control** | Inspect containers, view live logs, start/stop/restart stacks, and monitor container health directly over SSH | ✅ | ✅ |
| **Embedded IronRDP & VNC** | Native Rust IronRDP and VNC remote desktop sessions right alongside terminal panes | ✅ | ✅ |
| **Web GUI Workspaces** | Pin Proxmox, Portainer, Grafana, or router admin interfaces inside dedicated workspace tabs | ✅ | — |
| **LAN Web PWA (`:8787`)** | Built-in PIN-protected local status dashboard with QR pairing for Smart TVs, wallboards, and tablets | ✅ Host | ✅ Viewer |
| **Local AES-256-CBC Vault & Sync** | Zero-knowledge local encryption + optional own-cloud sync (Google Drive, iCloud, Dropbox, OneDrive, WebDAV, Git) & encrypted LAN QR sync | ✅ | ✅ |

---

## Screenshots

<table>
  <tr>
    <td width="50%">
      <strong>Live Agentless Server &amp; Uptime Wall</strong><br />
      <img src="assets/01-status.png" alt="ServerPulse Agentless Server Status and Telemetry Wall" />
    </td>
    <td width="50%">
      <strong>GPU-Accelerated Multi-Pane SSH Splits</strong><br />
      <img src="assets/03-terminal-split.png" alt="ServerPulse Multi-Pane SSH Terminal Splits" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <strong>Dual-Pane SFTP / FTP / FTPS File Manager</strong><br />
      <img src="assets/05-sftp-mc.png" alt="ServerPulse Dual-Pane SFTP File Manager" />
    </td>
    <td width="50%">
      <strong>Live Docker Container Control &amp; Logs</strong><br />
      <img src="assets/06-docker.png" alt="ServerPulse Docker Container Management" />
    </td>
  </tr>
</table>

---

## Installation

### macOS (Apple Silicon & Intel)

Install via the official [3AR-Soft Homebrew Tap](https://github.com/3AR-Soft/homebrew-tap):

```bash
brew install --cask 3ar-soft/tap/serverpulse
```

*(On Homebrew 7+, run `brew trust 3ar-soft/tap` once if prompted. Direct Apple Silicon and Intel `.dmg` installers are also available on the [downloads page](https://3ar-soft.com/server-pulse/#platforms).)*

### Windows (x64 & ARM64)

**Scoop (Portable — official [3AR-Soft Scoop Bucket](https://github.com/3AR-Soft/scoop-bucket)):**

```powershell
scoop bucket add 3ar https://github.com/3AR-Soft/scoop-bucket
scoop install 3ar/serverpulse
```

**WinGet (Installer):**

```powershell
winget install 3arSoft.ServerPulse
```

> **Note:** The official WinGet manifest (`3arSoft.ServerPulse`) is currently in Microsoft review at [microsoft/winget-pkgs#518254](https://github.com/microsoft/winget-pkgs/pull/518254). Until merged, install via Scoop above or download the signed Windows x64/ARM64 Setup `.exe` or Portable `.zip` directly from [3ar-soft.com/server-pulse/#platforms](https://3ar-soft.com/server-pulse/#platforms).

### Linux (`.deb` & `.rpm`)

**Debian / Ubuntu (`.deb`):**

```bash
curl -fsSL https://sp.3ar-soft.com/download/linux-deb -o /tmp/serverpulse.deb && sudo apt install -y /tmp/serverpulse.deb
```

**Fedora / RHEL / Rocky (`.rpm`):**

```bash
sudo dnf install -y https://sp.3ar-soft.com/download/linux-rpm
```

### Android (Android 8.0 – 16)

- **Google Play Store:** [Download ServerPulse: SSH & Monitor](https://play.google.com/store/apps/details?id=com.soft3ar.serverpulse.mobile)
- **Direct Universal APK:** [`sp.3ar-soft.com/download/android`](https://sp.3ar-soft.com/download/android)

---

## Pricing

Simple, transparent, **one-time lifetime licensing** — zero recurring subscriptions and zero vendor cloud lock-in:

| Plan | Price | What's Included |
| :--- | :--- | :--- |
| **Free Tier** | **$0 forever** | Up to **5 hosts** & **5 snippets** across desktop & Android — core SSH, SFTP, and monitoring with zero time limit |
| **14-Day Pro Trial** | **$0** | Full Pro feature access for 14 days — no account and no credit card required |
| **Android Pro** | **$5 one-time** | Lifetime license for **1 Android device** — unlimited hosts, SFTP/FTP/FTPS, Docker control, native IronRDP/VNC, telemetry, encrypted cloud & QR sync |
| **Pro Bundle** | **$20 one-time** | Lifetime license for **2 Desktops (macOS / Windows / Linux) + 3 Android devices**, lifetime updates, signed Ed25519 `.splic` key with offline grace |

All purchases include a **14-day money-back guarantee**. See full details at [3ar-soft.com/server-pulse/#pricing](https://3ar-soft.com/server-pulse/#pricing).

---

## Comparison Guides

Looking to migrate from another SSH client or terminal workbench? Read our technical comparisons:

- [**ServerPulse vs Termius**](https://3ar-soft.com/server-pulse/vs-termius.html) — $20 one-time lifetime Pro Bundle vs recurring subscription, native Rust + GPUI speed vs Electron, built-in server monitoring, and own-cloud sync.
- [**MobaXterm Alternative for macOS, Linux & Windows**](https://3ar-soft.com/server-pulse/vs-mobaxterm.html) — Native cross-platform SSH, SFTP/FTP/FTPS, embedded IronRDP/VNC, Docker, and monitoring without Windows lock-in.
- [**Tabby Terminal Alternative**](https://3ar-soft.com/server-pulse/vs-tabby.html) — ~16 MB native Rust + GPUI binary vs Electron RAM usage, plus built-in server monitoring, dual-pane SFTP, IronRDP/VNC, and Android companion.
- [**Modern PuTTY Alternative**](https://3ar-soft.com/server-pulse/vs-putty.html) — One-click PuTTY session import, split GPU SSH terminals, dual-pane SFTP, AES-256 vault, live monitoring, and Android sync.
- [**JuiceSSH Alternative for Android**](https://3ar-soft.com/server-pulse/juicessh-alternative.html) — Actively maintained Android 8–16 SSH client with modern Ed25519 keys, SFTP/FTP/FTPS, Docker control, IronRDP/VNC, and $5 lifetime Android Pro.
- [**Native Rust + GPUI SSH Client (No Electron)**](https://3ar-soft.com/server-pulse/rust-ssh-client.html) — Architecture overview of ServerPulse's GPU-accelerated native Rust + GPUI stack.

---

## Issues, Feedback & Support

> **About this repository:** This is the official public **showcase, documentation hub, and issue tracker** for ServerPulse. ServerPulse is proprietary commercial software maintained privately by [3AR Soft](https://3ar-soft.com/); no proprietary application source code is hosted here.

- **Found a bug?** [Open a Bug Report](https://github.com/3AR-Soft/serverpulse/issues/new?template=bug_report.yml)
- **Have a feature idea?** [Submit a Feature Request](https://github.com/3AR-Soft/serverpulse/issues/new?template=feature_request.yml)
- **Security vulnerability?** Please follow [SECURITY.md](SECURITY.md) and email [support@3ar-soft.com](mailto:support@3ar-soft.com) privately instead of opening a public issue.
- **Licensing & direct support:** [support@3ar-soft.com](mailto:support@3ar-soft.com)
- **Legal & Policies:** [Privacy Policy](https://3ar-soft.com/server-pulse/privacy.html) · [Terms of Service](https://3ar-soft.com/server-pulse/terms.html) · [Refund Policy](https://3ar-soft.com/server-pulse/refund.html)
