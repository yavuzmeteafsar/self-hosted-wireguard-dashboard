<p align="center">
  <img src="server/web/icons/logo.svg" width="96" alt="Server-VPN logo">
</p>

<h1 align="center">Self-Hosted WireGuard VPN & Monitoring Dashboard</h1>

<p align="center">
  A step-by-step guide to running your own WireGuard VPN on Oracle Cloud's Always Free tier,<br>
  with a small dashboard and a Chrome extension to keep an eye on it.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/WireGuard-UDP%20443-0F5E66" alt="WireGuard on UDP 443">
  <img src="https://img.shields.io/badge/Docker-Compose-0F5E66" alt="Docker Compose">
  <img src="https://img.shields.io/badge/Oracle%20Cloud-Always%20Free-555" alt="Oracle Cloud Always Free">
  <img src="https://img.shields.io/badge/Chrome-Manifest%20V3-555" alt="Chrome extension, Manifest V3">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/yavuzmeteafsar/self-hosted-wireguard-dashboard?color=555" alt="MIT license"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/cover-dark.png">
    <img src="docs/cover-light.png" width="100%" alt="The web dashboard and the Chrome extension popup">
  </picture>
</p>

<p align="center"><a href="README.tr.md">🇹🇷 Türkçe</a></p>

## What you'll build

- A personal **WireGuard VPN** for your laptop, phone and tablet, reachable even from campus and office networks that block the default WireGuard port.
- A **monitoring dashboard** that shows server health, which devices are online and how much of Oracle's free outbound traffic you have used.
- A **Chrome extension** that shows the same data in a toolbar popup.

Everything runs in Docker on one ARM VM and stays inside Oracle's Always Free limits.

Along the way you will set up cloud firewall rules, automatic HTTPS without buying a domain, a reverse proxy, and containers that read WireGuard's state without access to the Docker socket.

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
  1. [Oracle Cloud VM](#1-oracle-cloud-vm)
  2. [Firewall](#2-firewall)
  3. [wg-easy](#3-wg-easy)
  4. [Monitoring API, dashboard and Caddy](#4-monitoring-api-dashboard-and-caddy)
  5. [Clients](#5-clients)
  6. [Chrome extension](#6-chrome-extension)
  7. [Optional: Oracle Cloud cost card](#7-optional-oracle-cloud-cost-card)
- [Updating and maintenance](#updating-and-maintenance)
- [Troubleshooting](#troubleshooting)
- [API](#api)
- [Design decisions](#design-decisions)
- [Known limitations](#known-limitations)
- [Repository layout](#repository-layout)
- [License](#license)

## Features

- **WireGuard VPN** managed with [wg-easy](https://github.com/wg-easy/wg-easy), listening on **UDP 443** so it passes most institutional firewalls that block the default 51820 port.
- **Automatic HTTPS** via Caddy and Let's Encrypt, using a free [nip.io](https://nip.io) hostname (no domain purchase needed).
- **wg-easy admin panel behind HTTPS only**: its port is not exposed to the internet.
- **Monitoring API** (`GET /api/status`, Bearer token) reporting:
  - per-device handshake time, online state and RX/TX bytes (`wg show wg0 dump`)
  - CPU, RAM, disk and uptime (`psutil`)
  - estimated monthly outbound traffic against Oracle's 10 TB Always Free limit
  - optionally, this month's Oracle Cloud cost (see [step 7](#7-optional-oracle-cloud-cost-card))
- **Web dashboard**, installable as a PWA, with light and dark themes that follow your system.
- **Chrome extension popup** that uses the same API and only asks for access to the dashboard address you enter.
- **Friendly device names and order** from a single `devices.json` file.
- **Least-privilege container design**: the API has no access to the Docker socket.

## Screenshots

**Web dashboard**, light and dark:

<p align="center">
  <img src="docs/screenshots/web-light.png" width="49%" alt="Web dashboard in light mode">
  <img src="docs/screenshots/web-dark.png" width="49%" alt="Web dashboard in dark mode">
</p>

**Chrome extension popup**, light and dark:

<p align="center">
  <img src="docs/screenshots/popup-light.png" width="40%" alt="Extension popup in light mode">
  <img src="docs/screenshots/popup-dark.png" width="40%" alt="Extension popup in dark mode">
</p>

The screenshots use sample data.

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        D[Laptop / Phone / Tablet<br/>WireGuard app]
        B[Browser / Chrome extension]
    end

    subgraph VM["Oracle Cloud VM (Ubuntu 24.04, VM.Standard.A1.Flex)"]
        direction LR
        C[Caddy<br/>:80 / :443 TCP]
        subgraph NS["shared network namespace"]
            W[wg-easy<br/>wg0, UDP 443<br/>admin UI :51821]
            A[wg-dashboard<br/>Flask + gunicorn :8080]
        end
    end

    D -- "UDP 443 (WireGuard)" --> W
    W -- NAT --> I((Internet))
    B -- "HTTPS 443" --> C
    C -- "vpn.example.com" --> A
    C -- "admin.vpn.example.com" --> W
```

| Container | Image | Role |
|---|---|---|
| `wg-easy` | `ghcr.io/wg-easy/wg-easy` | WireGuard server and peer/QR management UI |
| `wg-dashboard` | built from `server/api` | Monitoring API and static web dashboard |
| `wg-dashboard-caddy` | `caddy:2-alpine` | TLS termination and reverse proxy |

`wg-dashboard` uses `network_mode: "container:wg-easy"`, so it shares the WireGuard container's network namespace. That lets it run `wg show wg0 dump` directly without mounting `/var/run/docker.sock`, and it is reachable by Caddy at `wg-easy:8080`.

## Prerequisites

- An **Oracle Cloud account**. Sign-up asks for a payment card to verify your identity.
- An **SSH client** and basic comfort with a Linux terminal.
- The **WireGuard app** on each device you want to connect (macOS, Windows, Linux, iOS, Android).
- **Google Chrome**, only if you want the extension.

> [!TIP]
> Oracle may reclaim Always Free compute instances it considers idle. Upgrading the account to **Pay As You Go** removes that risk, and resources within the Always Free limits still cost nothing. If you upgrade, set a small budget alert (for example €1) in the OCI Console so you hear about any charge right away. The dashboard's [cost card](#7-optional-oracle-cloud-cost-card) shows the same figure.

## Setup

### 1. Oracle Cloud VM

1. Create an instance:
   - Shape: `VM.Standard.A1.Flex` (Ampere ARM), 2 OCPU / 12 GB RAM was used here
   - Image: Ubuntu 24.04
   - Download the generated SSH key pair
2. Make sure the instance has a public IPv4 address.
3. Connect: `ssh -i <private-key> ubuntu@<PUBLIC_IP>`
4. Install Docker Engine and the Compose plugin following the [official guide](https://docs.docker.com/engine/install/ubuntu/), and add your user to the `docker` group.

### 2. Firewall

Traffic is filtered at two layers on OCI.

**OCI (cloud level)**

| Where | Direction | Protocol / Port | Source | Purpose |
|---|---|---|---|---|
| Default Security List (subnet) | Ingress | TCP 22 | 0.0.0.0/0 | SSH (OCI default) |
| Default Security List (subnet) | Ingress | ICMP 3, 4 | 0.0.0.0/0 | Path MTU discovery (OCI default) |
| Network Security Group (VM) | Ingress | **UDP 443** | 0.0.0.0/0 | WireGuard |
| Network Security Group (VM) | Ingress | **TCP 80** | 0.0.0.0/0 | Let's Encrypt HTTP challenge, HTTP→HTTPS redirect |
| Network Security Group (VM) | Ingress | **TCP 443** | 0.0.0.0/0 | Dashboard and admin UI via Caddy |
| Network Security Group (VM) | Egress | All | 0.0.0.0/0 | Outbound traffic |

Only the three NSG ingress rules were added; the rest are OCI defaults.

**VM (host level)**

No host firewall rules were added and `ufw` is not installed. Oracle's Ubuntu image ships an `iptables` `INPUT` chain that accepts SSH and rejects everything else. Ports published by Docker still work, because Docker DNATs them in the `nat` table and the packets traverse the `FORWARD` chain (`DOCKER` / `DOCKER-USER`), not `INPUT`.

> [!NOTE]
> If you run a service directly on the host (not in Docker), you will need to open its port in `iptables` as well.

### 3. wg-easy

Generate a bcrypt hash for the admin password as described in the [wg-easy documentation](https://github.com/wg-easy/wg-easy), then:

```bash
mkdir -p ~/wg-dashboard
cp server/wg-easy.env.example ~/wg-dashboard/wg-easy.env
nano ~/wg-dashboard/wg-easy.env
```

Set `WG_HOST` to the VM's public IP and `PASSWORD_HASH` to your hash. Then start the container:

```bash
docker run -d \
  --name=wg-easy \
  --env-file ~/wg-dashboard/wg-easy.env \
  -v ~/.wg-easy:/etc/wireguard \
  -p 443:443/udp \
  --cap-add=NET_ADMIN \
  --cap-add=SYS_MODULE \
  --sysctl="net.ipv4.conf.all.src_valid_mark=1" \
  --sysctl="net.ipv4.ip_forward=1" \
  --restart unless-stopped \
  ghcr.io/wg-easy/wg-easy
```

Only UDP 443 is published. The admin UI (port 51821) is intentionally **not** exposed; it is reached through Caddy in the next step.

> [!WARNING]
> This setup uses wg-easy's `WG_HOST` / `WG_PORT` / `PASSWORD_HASH` environment variables. Newer major versions of wg-easy may configure these differently; check the release notes before upgrading.

### 4. Monitoring API, dashboard and Caddy

Copy the `server/` directory to `~/wg-dashboard` on the VM, then:

```bash
cd ~/wg-dashboard
cp .env.example .env
cp devices.example.json devices.json
cp Caddyfile.example Caddyfile
```

- `.env`: set `DASHBOARD_TOKEN`, e.g. `openssl rand -hex 24`.
- `devices.json`: map each device's WireGuard address (as shown in wg-easy) to a friendly name. The dashboard lists devices in the order they appear in this file.
- `Caddyfile`: replace `vpn.example.com` with your hostname. Without a domain, use nip.io: an IP of `203.0.113.10` becomes `203-0-113-10.nip.io` and `admin.203-0-113-10.nip.io`.

Start the stack and attach wg-easy to the Compose network so Caddy can resolve it by name:

```bash
docker compose up -d --build
docker network connect wg-dashboard_default wg-easy
```

Check it:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://<your-hostname>
curl -s -H "Authorization: Bearer <DASHBOARD_TOKEN>" https://<your-hostname>/api/status
```

The first should return `308` (redirect to HTTPS); the second should return JSON.

### 5. Clients

Open the admin UI at `https://admin.<your-hostname>`, create one peer per device and import it in the official WireGuard app (config file on desktop, QR code on iOS / Android).

### 6. Chrome extension

1. Open `chrome://extensions` and enable **Developer mode**.
2. Click **Load unpacked** and select the `extension/` folder.
3. Open the popup, click the gear icon and enter:
   - **Dashboard URL**: `https://<your-hostname>`
   - **Token**: your `DASHBOARD_TOKEN`
4. Approve the permission prompt. The extension only requests access to the origin you enter (`optional_host_permissions`), not to all sites.

The URL and token are stored in `chrome.storage.local`.

### 7. Optional: Oracle Cloud cost card

The dashboard can show this month's Oracle Cloud cost via the OCI Usage API. It authenticates with Instance Principals, so no API keys are stored on the server. Disabled by default.

1. Get your instance OCID on the VM: `curl -s -H "Authorization: Bearer Oracle" http://169.254.169.254/opc/v2/instance/id`
2. OCI Console → Identity & Security → Domains → Default → Dynamic groups: create `wg-dashboard-dg` with the rule `instance.id = '<your-instance-ocid>'`
3. In the root compartment, create a policy: `Allow dynamic-group wg-dashboard-dg to read usage-report in tenancy`
4. Set `COST_ENABLED=true` in `server/.env` and rebuild: `docker compose up -d --build wg-dashboard`

The card shows **No charges** while the month's cost is zero and **Charges detected** otherwise. Cost data is cached for 6 hours, and Oracle's billing data can lag by up to 24 hours.

## Updating and maintenance

**Dashboard (web files).** `server/web` is mounted read-only into the container, so copying new files is enough; no restart is needed:

```bash
scp -i <private-key> -r server/web/* ubuntu@<PUBLIC_IP>:~/wg-dashboard/web/
```

Reload the page with a hard refresh (Cmd+Shift+R / Ctrl+Shift+R) if the browser keeps showing old icons.

**API.** After changing `server/api`, rebuild the container: `docker compose up -d --build wg-dashboard`.

**Chrome extension.** Pull the changes, then click the reload button on the extension's card in `chrome://extensions`.

**Server.** `unattended-upgrades` installs security patches; run `sudo apt update && sudo apt upgrade -y` periodically and reboot for kernel updates. All containers use `restart: unless-stopped` and come back automatically.

**wg-easy.** Docker images are not covered by `apt`; update wg-easy deliberately and read its release notes first.

## Troubleshooting

<details>
<summary><b>The dashboard returns 502 after updating or recreating wg-easy</b></summary>

`docker network connect` attaches the existing wg-easy container to the Compose network. A new container (for example after `docker rm` and `docker run` during an upgrade) is not attached, so Caddy can no longer reach it. Run the command again:

```bash
docker network connect wg-dashboard_default wg-easy
```

</details>

<details>
<summary><b>The HTTPS certificate is never issued</b></summary>

Let's Encrypt validates the hostname over plain HTTP, so **TCP 80** must be open in the Network Security Group along with TCP 443. Check Caddy's log for the exact error:

```bash
docker logs wg-dashboard-caddy
```

</details>

<details>
<summary><b>Every device shows as offline, or the dashboard shows a <code>wg show</code> error</b></summary>

The API reads WireGuard's state from inside wg-easy's network namespace. Check that `wg-dashboard` still has `network_mode: "container:wg-easy"` and the `NET_ADMIN` capability in `docker-compose.yml`, and that wg-easy is running. A device only counts as online if its last handshake was less than 3 minutes ago, so a phone with the tunnel idle may show as offline for a moment.

</details>

<details>
<summary><b>Why not read host network counters from <code>/proc/net/dev</code>?</b></summary>

That file shows the network namespace of the process that reads it, not the host's. Bind-mounting it into a container shows the container's own interfaces. This is why the dashboard uses `wg show` inside the shared namespace instead.

</details>

<details>
<summary><b>The extension says the dashboard URL is invalid or permission was denied</b></summary>

The URL must start with `https://`, and the permission prompt Chrome shows after **Save** must be approved. You can open the settings again with the gear icon.

</details>

<details>
<summary><b>The VPN connects at home but not on a campus or office network</b></summary>

UDP 443 gets through most port-based firewalls, but networks that use deep packet inspection can still recognise and block WireGuard. See [Known limitations](#known-limitations).

</details>

## API

`GET /api/status` with header `Authorization: Bearer <token>`:

```json
{
  "peers": [
    {
      "name": "Laptop",
      "allowed_ips": "10.8.0.2/32",
      "endpoint": "198.51.100.7:51234",
      "latest_handshake": 1761400000,
      "connected": true,
      "rx_bytes": 123456,
      "tx_bytes": 654321,
      "public_key": "..."
    }
  ],
  "system": {
    "cpu_percent": 3.1, "memory_percent": 6.0, "disk_percent": 11.0,
    "uptime_seconds": 2419200
  },
  "egress": { "used_bytes": 8900000000, "limit_bytes": 10995116277760, "percent": 0.08, "month": "2026-10" },
  "cost": { "amount": 0.0, "currency": "EUR", "month": "2026-10", "updated_at": 1761400000 },
  "wg_error": null,
  "egress_error": null,
  "cost_error": null,
  "generated_at": 1761400000
}
```

A peer counts as connected if its last handshake was less than 3 minutes ago. `cost` is `null` unless the [cost card](#7-optional-oracle-cloud-cost-card) is enabled.

## Design decisions

- **WireGuard instead of a SOCKS5 proxy.** iOS has no reliable system-wide SOCKS5 support, while WireGuard has native clients on every platform.
- **UDP 443 instead of 51820.** Many campus and corporate networks only allow well-known ports.
- **No Docker socket in the API container.** Mounting `/var/run/docker.sock` would effectively give the API root on the host. Sharing wg-easy's network namespace (plus `NET_ADMIN`) is enough to read `wg show`.
- **Admin UI behind Caddy.** Port 51821 was removed from the public internet and is only reachable over HTTPS.
- **Constant-time token comparison** (`hmac.compare_digest`) to avoid timing side channels.
- **Instance Principals for the cost card.** The VM proves its identity to OCI directly, so no API key has to live on the server.

## Known limitations

- Egress is estimated from the sum of WireGuard `tx_bytes`, so it ignores non-VPN traffic. WireGuard counters reset when the container restarts, which makes the monthly figure undercount after a reboot.
- Networks using deep packet inspection can still block WireGuard even on UDP 443. Tunnelling it over TLS (e.g. wstunnel) would be the next step.
- The SSH rule is open to `0.0.0.0/0` (key-based auth only). Restricting it to known IPs would be stricter.
- The web dashboard and the extension popup are separate files. A visual change has to be made in both.

## Repository layout

```
extension/                 Manifest V3 Chrome extension (popup)
server/
├── docker-compose.yml     wg-dashboard + Caddy
├── Caddyfile.example      reverse proxy config (copy to Caddyfile)
├── .env.example           DASHBOARD_TOKEN, COST_ENABLED
├── devices.example.json   WireGuard IP → device name map (also sets the order)
├── wg-easy.env.example    environment for the wg-easy container
├── api/                   Flask API (app.py, Dockerfile, requirements.txt)
└── web/                   dashboard (index.html, PWA manifest, icons)
docs/                      README images
```

## License

[MIT](LICENSE) © 2026 Yavuz Mete Afşar
