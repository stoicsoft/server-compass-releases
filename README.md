<p align="center">
  <a href="https://servercompass.app"><img src="images/banner.png" alt="Server Compass: Take a server from empty to serving, then keep it that way." width="100%"></a>
</p>

<h1 align="center">Server Compass</h1>

<p align="center"><strong>Take a server from empty to serving, then keep it that way.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/server-compass-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/server-compass-releases?label=latest&color=2F6B4F"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-2F6B4F">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/server-compass-releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://servercompass.app">Website</a>
  &nbsp;·&nbsp;
  <a href="https://servercompass.app/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/server-compass-releases/issues">Report an issue</a>
</p>

---

Server Compass is a desktop app for developers who run their own VPS. It connects to your servers over SSH and keeps every app, domain, secret and alert in one window on your computer. You deploy from a Git repository, a Docker image or one of 400+ templates, put it behind a domain with SSL, and then monitor, secure and back up the server from the same place.

- **No control panel on your server.** The server runs Docker, a proxy and your apps. The monitoring agent, the Auto Deploy service and the client portal are opt-in.
- **Your keys stay on your computer.** SSH keys, environment files and history are stored locally, and the .env Vault is encrypted with AES-256-GCM.
- **Free for one server.** Pro is a one-time license, not a subscription.

## Download

<!-- release:download -->
**Latest: [v1.48.1](https://github.com/stoicsoft/server-compass-releases/releases/tag/v1.48.1)**, released December 4, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`Server-Compass-1-48-1-mac-arm64.dmg`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.48.1/Server-Compass-1-48-1-mac-arm64.dmg) | 180 MB |
| macOS, Intel | [`Server-Compass-1-48-1-mac-x64.dmg`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.48.1/Server-Compass-1-48-1-mac-x64.dmg) | 187 MB |
| Windows installer | [`Server-Compass-1-48-1-windows-setup.exe`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.48.1/Server-Compass-1-48-1-windows-setup.exe) | 158 MB |
| Windows, portable | [`Server-Compass-1-48-1-windows.exe`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.48.1/Server-Compass-1-48-1-windows.exe) | 158 MB |
| Linux, AppImage | [`Server-Compass-1-48-1-linux.AppImage`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.48.1/Server-Compass-1-48-1-linux.AppImage) | 176 MB |
| Linux, Debian and Ubuntu (.deb) | [`Server-Compass-1-48-1-linux-amd64.deb`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.48.1/Server-Compass-1-48-1-linux-amd64.deb) | 132 MB |
<!-- /release:download -->

On a Mac, pick the `.dmg` for your chip (Apple silicon for M-series Macs). On Windows, use the `-setup.exe` installer: the portable `.exe` is not in the update feed, so you download each new version yourself. On Linux, use the `.deb` on Debian or Ubuntu and the AppImage elsewhere.
Older versions are on the [Releases](https://github.com/stoicsoft/server-compass-releases/releases) page.

<!-- release:notes -->
## What's new in 1.48.1

- **Security works where sudo asks for a password.** The Security page asks for the sudo password once and can remember it on this computer, encrypted and never synced. It works with classic sudo and with sudo-rs.
- **Fail2Ban settings.** Configure email alerts, logging, the ban action, incremental bans, per-jail limits and custom jails, and ban or unban addresses. Changes are checked, verified after the restart, and rolled back if Fail2Ban does not come back.
- **SSH best practices and keys.** A checklist of 15 SSH server practices, each with its current and recommended value, presets and undo. Generating a key never silently overwrites an existing one, and Install on a server adds a public key to any saved server.
- **App ports and the firewall.** On a server with UFW active, Server Compass can open the ports an app publishes when it is deployed and close them when the app is deleted. Check access tells you whether the container, the app, UFW or an outside firewall is the reason a port cannot be reached.
- **One MCP name for every agent.** AI agents now reach Server Compass through the bundled StoicSoft MCP gateway as `stoicsoft_servercompass`. Existing `servercompass` and `sc` entries in your agents' settings move on their own, each file backed up first.
- **Two more templates:** Pascal Editor and Homelable.

[Full release notes](https://github.com/stoicsoft/server-compass-releases/releases/tag/v1.48.1)
<!-- /release:notes -->

## Features

### Deploy

- **Stack Wizard.** Deploy from GitHub, GitLab, Gitea, Forgejo, any public Git URL, a Docker image or a compose file, or pick from 400+ one-click templates. Static and PHP sites need no Git at all.
- **Build where you want.** Build on the VPS, in GitHub Actions, on your own computer, or pull from a registry. Redeploys are zero-downtime, and Auto Deploy ships every push to your branch while your laptop sleeps.
- **Domains and SSL.** Route a domain through Traefik with a Let's Encrypt certificate, or through the Nginx or Caddy you already run. DNS is checked before you go live, and Cloudflare Tunnel publishes an app without opening a port.
- **Rollback and drift protection.** Roll back to any earlier deployment. If someone edited the server by hand, the redeploy stops and shows you the diff.

### Operate

- **Apps.** Start, stop and restart containers, read their logs, set CPU and memory limits, and offload a rarely used app to free disk space, then reinstall it at the exact versions it ran.
- **Terminal, files, cron and databases.** A full SSH terminal per server with snippets and session replay, a file browser and editor, readable cron jobs with run history, and a database browser for PostgreSQL, MySQL, MongoDB and Redis.
- **Monitoring and alerts.** Alert rules on CPU, memory, disk and load, sent to Slack, Discord, email or your own webhook, with metric history kept on the server.
- **Backups and snapshots.** Scheduled server backups to your own S3-compatible storage, plus snapshots you can restore or rebuild a whole server from.
- **Kubernetes.** A Kubernetes tab for servers running k3s, k0s, MicroK8s or kubeadm, and a guided single-node k3s install.

### Secure

- **Security tab.** An audit score with recommendations, UFW firewall rules, Fail2Ban brute-force protection, SSH hardening with backups you can restore, and a sudo user instead of root.

### Work with others

- **AI Access (MCP).** Let Claude Code, Codex, Cursor and other AI tools manage your servers through a local endpoint. Each token carries access levels (Read, Operate, Deploy, Danger), can be limited to chosen servers, and every call is logged.
- **Team workspaces.** Share a server or a single app without sharing its password, with roles, expiring access and live shared terminals. The workspace lives encrypted in storage you own: Cloudflare R2, AWS S3 or MinIO.
- **Device Sync and Remote Control.** Keep your computers in step, and control Server Compass from your phone over your Wi-Fi, a Cloudflare Tunnel or Tailscale while server keys stay on the desktop.
- **Migration.** Bring apps over from Coolify, Dokploy, RunCloud, EasyPanel, Dockge or a hand-built VPS.

## Updates

Server Compass updates itself with [electron-updater](https://www.electron.build/docs/features/auto-update). Each release carries three update files, `latest-mac.yml`, `latest-windows.yml` and `latest-linux.yml`, which list the files for that platform with their size and SHA-512 hash; the app checks the hash before it installs an update. `latest-mac.yml` lists the macOS `.zip` and `.dmg` files, `latest-windows.yml` the `-setup.exe` installer, and `latest-linux.yml` the AppImage and `.deb`. The `.blockmap` files attached next to the macOS and Windows builds let the updater download only the parts that changed. Only published releases are served as updates, drafts are not.

## System requirements

**Desktop app**

| Platform | Requirement |
|---|---|
| macOS | macOS 13 Ventura or later, Apple silicon or Intel. Older Macs are not offered updates. |
| Windows | Windows 10 or 11, 64-bit |
| Linux | Ubuntu 20.04 or later, Debian 11 or later |

**Servers it manages:** any Linux VPS you can reach over SSH. For a new server, Ubuntu 22.04 or 24.04 with at least 2 GB of RAM and a public IPv4 address is recommended. You can sign in as a sudo user; root is not required. Server Compass installs Docker for you.

## Pricing

| | Free | Pro |
|---|---|---|
| Price | $0, no time limit | One-time: $29 for 1 device, $59 for 3, $89 for 5 |
| Servers | 1 | Unlimited |
| Active deployments | 1 | Unlimited |
| Domains | 1 | Unlimited |
| Cron jobs | 5 | Unlimited |
| Saved command logs | 20 | Unlimited |
| Database provisioning | No | Yes |

Both plans include full terminal access. Every Pro license includes 12 months of updates; when that window ends, the version you have keeps working. There is a 7-day money-back guarantee, and a StoicSoft bundle key activates Pro too. See [servercompass.app/pricing](https://servercompass.app/pricing).

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/server-compass-releases/issues)
- **Feedback:** [feedback.stoicsoft.com](https://feedback.stoicsoft.com)
- **Documentation:** [servercompass.app/docs](https://servercompass.app/docs)
- **Community:** [Discord](https://discord.gg/666g8mBu5d)

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
