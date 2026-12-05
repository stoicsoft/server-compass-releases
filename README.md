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

## Screenshots

<p align="center"><img src="images/screenshots/01-apps-tab.jpg" alt="Server Compass Apps tab for a server named homelab-01, with a warning about one service running outside Server Compass, a list of system services and three running app cards" width="100%"></p>
<p align="center"><sub><b>Apps on a server.</b> Each server opens to tabs for its apps, networking, domains, cron jobs, files, terminal, monitoring and security, and the Apps tab flags anything running outside Server Compass so you can mark it as known.</sub></p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/02-stack-wizard-templates.jpg" alt="Create Your App dialog with Templates selected as the source, 421 templates available, search filtered to the Webtop template" width="380"><br><sub><b>Stack Wizard.</b> Pick a source on the left (a template, a Git repository, an upload or a registry image) and search more than 400 templates by category.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/03-add-domain-nginx.jpg" alt="Add Domain dialog routing with nginx: an inventory note that nginx serves ports 80 and 443, a domain name field, an application port and a Let's Encrypt via Certbot option" width="380"><br><sub><b>Domains on your own proxy.</b> When nginx already serves ports 80 and 443, Server Compass adds one route beside your existing sites and can request a Let's Encrypt certificate through Certbot.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/04-offload-app.jpg" alt="Offload umami dialog showing 693 MB to free, the two container images that are removed, and the Compose file, data volume and domain that are kept" width="380"><br><sub><b>Offload an app.</b> See how much disk space an app's containers and images take before you remove them; its data, settings and domains stay on the server for a one-click reinstall.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/05-command-snippets.jpg" alt="Snippets page with a grid of saved shell commands such as Check memory usage and Check disk usage, with category filters" width="380"><br><sub><b>Command snippets.</b> Save the shell commands you keep retyping, sort them by category, and run them on any server.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/06-server-overview-disks.jpg" alt="Server Overview tab with CPU, memory, network and disk cards above a Disks and Storage list of three disks, their partitions and how full each one is" width="380"><br><sub><b>Server overview.</b> CPU, memory, network and disk use at a glance, with every disk and partition, how full it is, and a Mount button for a disk that is not mounted yet.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/07-alert-rule.jpg" alt="Create Alert Rule dialog with metric, operator, threshold, severity, duration and cooldown fields, opened over a server's Monitor tab" width="380"><br><sub><b>Alert rules.</b> Choose a metric, a threshold, a severity and a cooldown, and get notified when the alert fires and when it resolves.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/08-kubernetes-tab.jpg" alt="Kubernetes tab for a k3s server with node, pod, CPU and memory request cards, a Needs attention banner for a pending pod, and a table of workloads" width="380"><br><sub><b>Kubernetes tab.</b> On a server running k3s, k0s, MicroK8s or kubeadm, see workloads, pods and resource requests, find what needs attention, and restart, scale or roll back without kubectl.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/09-device-sync.jpg" alt="Device Sync settings with the status of a sync space called Home office and the Synced data panel: Servers and domains, Apps, Cloudflare, Portable settings, and Credentials and secrets turned off for this device" width="380"><br><sub><b>Device Sync.</b> Choose what your computers share, from servers and apps to Cloudflare tunnels; credentials and secrets stay off until you turn them on for a device.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/10-migrate-from-easypanel.jpg" alt="Migrate to ServerCompass wizard at step 3 of 6, listing three EasyPanel projects found on the server and ready to import" width="380"><br><sub><b>Migration.</b> The migration wizard scans a server run by another panel such as EasyPanel, lists the apps it found, and moves them over step by step.</sub></td>
    <td></td>
  </tr>
</table>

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
