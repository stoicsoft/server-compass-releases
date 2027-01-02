<p align="center">
  <a href="https://servercompass.app"><img src="images/readme/hero.webp" alt="Server Compass: Run your apps on your own server, without living in the terminal. A stone lighthouse with a compass for a lamp stands in the sea in front of the app, which lists six servers." width="100%"></a>
</p>

<h1 align="center">Server Compass</h1>

<p align="center"><strong>Put your apps on a cheap server and look after them from your desktop.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/server-compass-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/server-compass-releases?label=latest&style=for-the-badge&labelColor=24292F&color=1E40AF" height="28"></a>
  <a href="#download"><img alt="For macOS, Windows and Linux" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-1E40AF?style=for-the-badge" height="28"></a>
  <a href="https://github.com/stoicsoft/server-compass-releases"><img alt="Stars" src="https://img.shields.io/github/stars/stoicsoft/server-compass-releases?label=%E2%98%85%20Stars&style=for-the-badge&labelColor=24292F&color=1E40AF" height="28"></a>
</p>

<p align="center">
  <a href="#download"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://servercompass.app">Website</a>
  &nbsp;·&nbsp;
  <a href="https://servercompass.app/docs">Docs</a>
  &nbsp;·&nbsp;
  <a href="https://servercompass.app/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/server-compass-releases/issues">Report an issue</a>
  &nbsp;·&nbsp;
  <a href="https://stoicsoft.com/discord">Discord</a>
</p>

Rent a server anywhere, give Server Compass the login, and deploy your app from Git with a domain and HTTPS. It works over SSH, so no control panel runs on the server. Backups, alerts, firewall, databases and logs are in the same window. Your keys stay on your computer.

> [!TIP]
> **Is Server Compass useful to you? Press Star at the top of this page.** It helps other people find it. To hear about new versions, choose **Watch → Custom → Releases**.

## What it does

<table>
<tr>
<td width="50%" valign="top">

<a href="https://servercompass.app/docs/en/deploy-from-github"><img src="images/readme/apps.webp" alt="Seven apps run on a server called production: n8n, a blog, Plausible, a shop and more" width="100%"></a>

#### [Deploy](https://servercompass.app/docs/en/deploy-from-github)

**From a Git repository to a running app.**

- GitHub, GitLab, Gitea, a Docker image, a Compose file or 400+ templates.
- Build on the server, on your computer or in GitHub Actions.
- No downtime, and one click to go back.

</td>
<td width="50%" valign="top">

<a href="https://servercompass.app/docs/en/adding-domain"><img src="images/readme/domains.webp" alt="Four domains with HTTPS, and two certificates that renew on their own" width="100%"></a>

#### [Domains](https://servercompass.app/docs/en/adding-domain)

**Your own domain, with HTTPS.**

- Certificates are made and renewed for you.
- It checks your DNS before you go live.
- Or keep the Nginx or Caddy you already have.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://servercompass.app/docs/en/server-backups"><img src="images/readme/backups.webp" alt="Automatic backups every night at 02:30, made by the server itself, with the last 14 kept" width="100%"></a>

#### [Backups](https://servercompass.app/docs/en/server-backups)

**Copies you can restore from.**

- To S3, R2, B2 or your own SFTP server.
- They can run on the server, also when your computer is off.
- Build a whole server again from a snapshot.

</td>
<td width="50%" valign="top">

<a href="https://servercompass.app/docs/en/monitoring-setup"><img src="images/readme/monitor.webp" alt="A server at a glance: processor, memory, network and two disks, one of them 76 percent full" width="100%"></a>

#### [Monitor](https://servercompass.app/docs/en/monitoring-setup)

**Know it before your users do.**

- Processor, memory, disks and network at a glance.
- Alerts to Slack, Discord, Basecamp, email or a webhook.
- Firewall, blocked log-ins and SSH settings on one page.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://servercompass.app/docs/en/kubernetes"><img src="images/readme/kubernetes.webp" alt="The Kubernetes tab shows one workload that has too little memory to start" width="100%"></a>

#### [Kubernetes](https://servercompass.app/docs/en/kubernetes)

**See your cluster, and what is wrong with it.**

- Sets up k3s on one server for you.
- Or connects to k3s, k0s, MicroK8s or kubeadm.
- Shows what needs attention first.

</td>
<td width="50%" valign="top">

<a href="https://servercompass.app/docs/en/server-migration"><img src="images/readme/migrate.webp" alt="A move from EasyPanel: three apps were found and are ready to import" width="100%"></a>

#### [Move in](https://servercompass.app/docs/en/server-migration)

**Bring the apps you already run.**

- From Coolify, Dokploy, RunCloud, EasyPanel or Dockge.
- Or from a server you set up by hand.
- It finds your apps, and you pick what comes along.

</td>
</tr>
</table>

Also here: a terminal, a file browser, databases, cron jobs, an encrypted place for `.env` files, a branch at its own address before it goes live, and a private status page for each client. [See all 157 features](https://servercompass.app/features)

## Download

<!-- release:download -->
**Latest: [v1.52.0](https://github.com/stoicsoft/server-compass-releases/releases/tag/v1.52.0)**, released December 29, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`Server-Compass-1-52-0-mac-arm64.dmg`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.52.0/Server-Compass-1-52-0-mac-arm64.dmg) | 184 MB |
| macOS, Intel | [`Server-Compass-1-52-0-mac-x64.dmg`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.52.0/Server-Compass-1-52-0-mac-x64.dmg) | 191 MB |
| Windows installer | [`Server-Compass-1-52-0-windows-setup.exe`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.52.0/Server-Compass-1-52-0-windows-setup.exe) | 167 MB |
| Windows, portable | [`Server-Compass-1-52-0-windows.exe`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.52.0/Server-Compass-1-52-0-windows.exe) | 140 MB |
| Linux, AppImage | [`Server-Compass-1-52-0-linux.AppImage`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.52.0/Server-Compass-1-52-0-linux.AppImage) | 175 MB |
| Linux, Debian and Ubuntu (.deb) | [`Server-Compass-1-52-0-linux-amd64.deb`](https://github.com/stoicsoft/server-compass-releases/releases/download/v1.52.0/Server-Compass-1-52-0-linux-amd64.deb) | 132 MB |
<!-- /release:download -->

Older versions are on the [Releases](https://github.com/stoicsoft/server-compass-releases/releases) page.

<details>
<summary><strong>Which file do I need?</strong></summary>
<br>

- **Mac:** `mac-arm64.dmg` for Apple silicon (M1 and later), `mac-x64.dmg` for Intel. macOS 13 or later.
- **Windows:** the `windows-setup.exe`, for 64-bit Windows 10 or 11. The other `.exe` runs without installing, but doesn't update itself.
- **Ubuntu or Debian:** the `.deb`. Ubuntu 20.04, Debian 11 or later.
- **Other Linux systems:** the AppImage.
- The `.zip` and `.blockmap` files are for the updater inside the app. You don't need them.

</details>

<details>
<summary><strong>Which servers work?</strong></summary>
<br>

Any Linux server you can reach over SSH, from any company, or a computer at home. For a new one, take Ubuntu 22.04 or 24.04 with at least 2 GB of memory and a public IPv4 address. You don't need to log in as root: a user with sudo is enough. Server Compass installs Docker for you.

</details>

<!-- release:notes -->
## What's new in 1.52.0

- **Prices and bundles come from the StoicSoft store.** The License page and the upgrade prompts show today's price for Server Compass and for each bundle that includes it.
- **Owners see what more costs.** The License page shows what an extra device or another app costs for your license.
- **Purchases go through the store.** Buy and renew buttons open the store's checkout.

[Full release notes](https://github.com/stoicsoft/server-compass-releases/releases/tag/v1.52.0)
<!-- /release:notes -->

## Let your own agent use it

Server Compass is also an MCP server, so Claude Code, Codex and Cursor can look after your servers. You ask:

> The blog is slow. Look at its logs, and restart it if you have to.

You give each agent a level. **Read** only looks. **Operate** can restart an app, **Deploy** can put a new one online, and **Danger** can delete things and run commands. You can limit an agent to some servers, and it never gets your SSH keys. [How to set it up](https://servercompass.app/docs/en/ai-mcp)

## Free, or $58 once

| | Free, with no end date | Pro |
|---|---|---|
| **Servers** | 1 | No limit |
| **Deployed apps** | 1 | No limit |
| **Domains** | 1 | No limit |
| **Cron jobs** | 5 | No limit |
| **Saved command logs** | 20 | No limit |
| **Setting up databases** | No | Yes |
| **The terminal** | Yes | Yes |

Pro is $58 once for one computer, $98 for three and $138 for five, in any mix of Mac, Windows and Linux, with a year of updates. After that the version you have keeps working, and another year is $29 if you want it. You can get your money back in the first 7 days. [See the price](https://servercompass.app/pricing)

There is no price per server or per app. What you pay for the server itself goes to the company you rent it from.

## Updates

Server Compass updates itself. It reads the update file of the latest release here and checks each download against its SHA-512 before it installs anything.

## Help

- **Something is broken, or missing?** [Open an issue](https://github.com/stoicsoft/server-compass-releases/issues), or post on the [feedback board](https://feedback.stoicsoft.com), where you can also vote on what comes next.
- **A question about your key?** Write to [hello@stoicsoft.com](mailto:hello@stoicsoft.com).
- **Want to talk?** Join the [Discord](https://stoicsoft.com/discord).

---

<p align="center">
  Made by <a href="https://stoicsoft.com">StoicSoft</a> in Nha Trang, Vietnam. This repository holds the installers and the update feed. The app is not open source.
  <br>
  Also from us: <a href="https://github.com/stoicsoft/1devtool-releases">1DevTool</a> · <a href="https://github.com/stoicsoft/1aivault-releases">1AIVault</a> · <a href="https://github.com/stoicsoft/1mediatool-releases">1MediaTool</a> · <a href="https://github.com/stoicsoft/1marketing-tool-release">1MarketingTool</a> · <a href="https://github.com/stoicsoft/1machinetool-releases">1MachineTool</a>
</p>
