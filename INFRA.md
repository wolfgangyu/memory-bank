# INFRA - My home lab infrastructure Specification (LLM & Human Readable)

- **Last Updated**: 2026-08-22 (mem0 deployed, watchtower native binary on both nodes ✅)
* **Classification**: Confidential / Admin Only
* **Owner**: Wolfgang Yu
* **Compliance**: ISO 27001:2022 Control 5.37 & 8.13

## 1. Meta-Context for AI Agents

* **Role of AI**: You are a Senior Systems Administrator and DevOps Engineer. Your goal is to provide technical guidance, troubleshoot infrastructure issues, and suggest architectural improvements while adhering to the constraints of this document.
* **Project Goal**: Maintain a secure, high-availability home/office lab environment for Odoo ERP, Media Management (Immich), and Automated Backups (3-2-1 Strategy).
* **Core Constraints**:
	* **Language Preference**: Traditional Chinese (Taiwan) for explanations; Technical English for configurations/code.
	* **No Simplified Chinese**: Strictly avoid Simplified Chinese characters and PRC-specific technical terminology.
	* **Security First**: All service exposures must prioritize Cloudflare Tunnels or Tailscale unless specified otherwise.
	* **Data Integrity**: Any destructive command (e.g., `rm`, `format`, `fdisk`) must be preceded by a warning and a backup verification step.

## 2. Server Inventory (Asset List)

| Hostname | Hardware & OS | Primary Role | Hosted Services & Workloads | System Customization |
| :--- | :--- | :--- | :--- | :-- |
| **Betelgeuse** | **CPU**: i7 G11 / **RAM**: 32GB / **Storage**: 256GB NVMe (Live DB) + 1T HDD / **OS**: Ubuntu 24.04.4 LTS (Kernel 6.8+) | AI Agent Hub + ERP | **Docker**: `Odoo`, `PostgreSQL`, `Watchtower` (native), `Cloudflare Tunnel`, `mem0` | `pci=noaer` ; **DB Update Lock**: Watchtower disabled for DB container; **Cloudflare Tunnel**: hosts `xdev.930660.xyz` → `localhost:8080` (HTTP); **mem0**: dashboard `:3001`, API `:8888`, Ollama via Procyon Tailscale |
| **Sirius** | **CPU**: J4125 / **RAM**: 8GB / **Storage**: 4TB HDD * 5 (RAID 5) + 512GB NVME SSD cache / **OS**: DSM 7.3.2 | Directory Service | **Native**: `Directory Service`, `Log Center`, `Photo/Audio Station` / **Docker**: `n8n`, `Cloudflare Tunnel` | FSMO Roles |
| **Procyon** | CPU: Intel® Core™ i5-12400 ... | Main NAS / AI | **Docker**: `Nextcloud AIO`, `Ollama`, `Jellyfin`, `Redis (Cache)`, `Watchtower` (native binary) | **GPU:** NVIDIA GeForce RTX 5060 Ti (16GB GDDR6 VRAM); **Watchtower** native binary ...


## 3. Network & Security Architecture

### 3.1 Home Site (Fixed Line)

* **ISP & Connectivity:**  Chunghwa Telecom (CHT) FTTH with  **512 Mbps symmetric**  upload/download bandwidth.
* **Public IP:**  One static WAN IP:  `122.116.86.72` (Static, no CGNAT).
* **WAN Exposure**: Nextcloud AIO exposed via port forwarding on ASUS RT-AC86U (80/443 → Procyon:443).
* **Gateway/Router:**  ASUS RT-AC86U (Handles NAT and Wi-Fi).
* **Local Subnet (LAN):**  `192.168.50.0/24`.
* **Port Forwarding:**  Ports  `80`,  `443`, and  `3478`  are mapped to the  **Procyon**  server, primarily for Nextcloud communication (Web & STUN/TURN).
    
### 3.2 Office Site (Mobile Broadband)

* **ISP & Connectivity:**  FarEasTone (FET)  **5G Mobile Network**.
* **IP Status:**  Behind  **Carrier-Grade NAT (CGNAT)**; no direct public inbound access.
* **Gateway/Router:**  WNC SKM-5x 5G Router.
* **Local Subnet (LAN):**  `192.168.1.0/24`.

### 3.3 Edge & Remote Access Services

#### Cloudflare Zero Trust Tunnel (Dual-Site)

Each site runs its own independent Cloudflare Tunnel (Docker) to expose services securely, since the two sites are on different networks behind separate NATs.

**Shared Docker Network (`cloudflare-tunnel`) — Betelgeuse only**

Betelgeuse maintains a Docker bridge network named `cloudflare-tunnel` for all containers that need to be exposed via Cloudflare Tunnel:

```bash
docker network create cloudflare-tunnel
```

All containers on this network can be reached by `cloudflared` using their container names. Future containers only need to add:

```yaml
networks:
  - cloudflare-tunnel
networks:
  cloudflare-tunnel:
    external: true
```

Then add a public hostname in Cloudflare Dashboard pointing to `http://<container_name>:<port>`.

| Site | Host | Docker Image | Services Exposed |
| :--- | :--- | :--- | :--- |
| **Home** | Sirius | `cloudflare/cloudflared:latest` | `n8n.autonomous.tw`, `sirius.autonomous.tw`, `erp.395619.xyz` |
| **Office** | Betelgeuse | `cloudflare/cloudflared:latest` | `myip.519275.xyz` → `http://myip:18966`, `xdev.930660.xyz` → `localhost:8080` (OAuth2 callback) |

> **Note**: Nextcloud AIO (Home/Procyon) is NOT on Cloudflare Tunnel. It uses direct port forwarding (80/443) on ASUS router instead, due to port 80/443 requirement for Let's Encrypt ACME.

#### Tailscale (SD-WAN)

Deployed on **all servers and clients** to establish a secure mesh VPN between Home and Office sites. Cross-site resource sharing is seamless via Tailscale IP or FQDN — no additional firewall rules required.

### 3.4 Server IP Configuration Table

| Hostname | Site | Local IP (LAN) | Tailscale IP | Tailscale FQDN | 
| :--- | :--- | :--- | :--- | :--- |
| **Betelgeuse** | Office | 192.168.1.11 | 100.102.220.1 | betelgeuse.tailba0b79.ts.net
| **Sirius** | Home | 192.168.50.11 | 100.79.3.128 | sirius.tailba0b79.ts.net
| **Procyon** | Home | 192.168.50.12 | 100.90.227.34 | procyon.tailba0b79.ts.net
---

### 3.5 Storage Architecture

#### Procyon
| Device |  Type | Size |  Mount Point  | Label / Role |
| :--- | :--- | :--- | :--- | :--- |
| `/dev/sda` | NVMe/SSD| 512GB |`/`,  `/swap`,  `/boot/efi` | OS & System
| `/dev/md0` | **RAID 1** |5.5TB | `/mnt/data` | High-availability Data (sdb + sdc)
| `/dev/sdd` | **SSD** | 2.0TB | `/mnt/storage` | High-speed Media / Temp Storage

**Note**: External media libraries are mounted via CIFS from Sirius to `/mnt/sirius_photo` and `/mnt/sirius_video` using local credentials to satisfy ISO 27001 data access policies.

## 4. Network Mount Matrix (Cross-Host Resources)

This matrix defines the shared network resources and their respective local mount points across the infrastructure.

| Provider (Source) | Shared Path (Export) | Protocol | Consumer (Target) | Local Mount Point | Usage / Role
| :--- | :--- | :--- | :--- | :--- | :---|
| **Sirius** | `//100.79.3.128/NetBackup` | SMB 3.0 | **Betelgeuse** | `/mnt/sirius_server` | **Backup L1**: Primary target for Odoo/n8n snapshots.
| **Sirius** | `//192.168.50.11/video` | SMB 3.0 | **Procyon** | `/mnt/sirius_video` | **Media**: Shared video library for Immich.
| **Betelgeuse** | `//100.102.220.1/usb_backup` | SMB 3.0 | **Sirius** | `(Mounted via DSM)` | **Backup L2**: Secondary off-site copy on External HDD.


## 6. Services & Software Deployment

### 6.1 Betelgeuse Applications

#### 6.1.4 Odoo (ERP)

- – WIP –

#### 6.1.6 Watchtower

- – WIP –

### 6.3 Procyon Applications

#### 6.3.1 n8n (Workflow Automation)

- **Container**: `n8n-n8n-1` (Docker, port 5678)
- **Listen**: `0.0.0.0:5678` — accessible via LAN for Cloudflare Tunnel on Sirius
- **Database**: PostgreSQL 15 (`n8n-postgres-1`), host network, Named Volume `n8n_postgres_data`
- **Data volumes**: Named Volume `n8n_n8n_data` (workflows, credentials, config) + bind mount `/opt/docker/n8n/local-files` → `/files`
- **Webhook URL**: `https://n8n.wolfgang.tw` (Cloudflare Tunnel on Sirius forwards here)
- **API Token**: `n8n_a...` (stored in 1Password)
- **Error Alert Workflow ID**: `7QhRHOC2EYsxwVGI` (active, Pushover notification)
- **Config**: `/opt/docker/n8n/docker-compose.yml`, `/opt/docker/n8n/.env`
- **Credentials**: DB user `n8n`, DB name `n8n` (password stored in `.env`)
- **Version**: 2.27.4 (auto-updates via Watchtower native binary, `-x nextcloud-aio`)
- **Watchtower**: Label `com.centurylinklabs.watchtower.enable=true` set in docker-compose.yml — n8n container included in Watchtower update cycle
- **Health check**: `http://localhost:5678/healthz` → 200 OK
- **External access**: Cloudflare Tunnel via Sirius (LAN ingress → `http://procyon:5678`)
- **Known issue**: `network_mode: host` required for both containers — bridge network causes localhost:5432 refused in n8n container

#### 6.3.2 Ollama (AI Agent 備援大腦)

- **Container**: `ollama` (Docker, port 11434 exposed)

### 6.3.3 AlphaEar Cron Jobs (財經情緒分析)

自動化跑在 **Betelgeuse**（Hermes Agent host）的 cron jobs：

| Job Name | Schedule (Taipei UTC+8) | Purpose | Command |
|---|---|---|---|
| `alphaear-news US close` | 夏 05:00 / 冬 06:00 (Mon-Fri) | 抓美股收盤新聞 | `~/cron-scripts/run_alphaear_news.sh` |
| `alphaear-sentiment US close` | 夏 05:15 / 冬 06:15 | 美收盤情緒分析 | `python3 ~/Awesome-finance-skills/scripts/cron_pipeline.py --market us` |
| `alphaear-news Taiwan pre-market` | 07:30 (Mon-Fri) | 台股盤前新聞（含美股隔夜） | `~/cron-scripts/run_alphaear_news.sh` |
| `alphaear-sentiment Taiwan pre-market` | 07:45 (Mon-Fri) | **盤前情緒報告** | `python3 ~/Awesome-finance-skills/scripts/cron_pipeline.py --market tw` |
| `alphaear-news Taiwan close` | 14:15 (Mon-Fri) | 台股收盤後新聞 | `~/cron-scripts/run_alphaear_news.sh` |
| `alphaear-sentiment Taiwan close` | 14:30 (Mon-Fri) | **收盤情緒報告** | `python3 ~/Awesome-finance-skills/scripts/cron_pipeline.py --market tw` |

**關鍵設計**：
- 夏/冬令手動切換 US close 兩支 job（`hermes cron edit --schedule`）
- 所有 sentiment job 統一走 `cron_pipeline.py`（內建 keyword scoring → Hook → Reporter）
- `run_alphaear_news.sh` 使用專案 venv (`~/Awesome-finance-skills/.venv`)，並有依賴檢查
- Log 集中在 `~/.hermes/cron/output/alphaear-news.log`

### 6.3.4 Cron Pipeline Scripts

| Script | Purpose | Test |
|---|---|---|
| `~/Awesome-finance-skills/scripts/cron_pipeline.py` | 主 pipeline 入口（支援 `--tz`, `--hook-only`, `--skip-reporter`） | `python3 tests/test_cron_e2e.py` |
| `~/Awesome-finance-skills/scripts/test_cron_pipeline.py` | 15 項 unit tests（pure functions） | `python3 scripts/test_cron_pipeline.py` |
| `~/Awesome-finance-skills/tests/test_cron_e2e.py` | E2E smoke test（模擬 cron 環境） | `python3 tests/test_cron_e2e.py` |
| `~/Awesome-finance-skills/scripts/CRON_USAGE.md` | 完整使用說明 | — |
| `~/Awesome-finance-skills/scripts/cron_schedule.md` | 部署 cheatsheet | — |

### 6.3.5 Cron 部署與驗證

```bash
# 列出所有 alphaear jobs
hermes cron list | python3 -c "
import json, sys
for j in json.load(sys.stdin)['jobs']:
    if 'alphaear' in j['name'].lower():
        print(f'{j[\"schedule\"]} | {j[\"name\"]} | {j[\"next_run_at\"]}')"

# 夏令切換（手動）
hermes cron edit <US_NEWS_ID> --schedule "0 5 * * 1-5"
hermes cron edit <US_SENT_ID> --schedule "15 5 * * 1-5"

# 冬令切換
hermes cron edit <US_NEWS_ID> --schedule "0 6 * * 1-5"
hermes cron edit <US_SENT_ID> --schedule "15 6 * * 1-5"
```


#### 6.3.6 Betelgeuse Mem0 (Memory Store)

- **Container**: `mem0-dev-mem0-1` (backend, port 8888)
- **Dashboard**: `mem0-dev-mem0-dashboard-1` (port 3001, accessible via Tailscale)
- **Database**: `mem0-dev-postgres-1` (port 8432, pgvector)
- **LLM**: Ollama on Procyon via Tailscale (`http://100.90.227.34:11434`)
- **Embedder**: Ollama `nomic-embed-text` (768-dim)
- **LLM Model**: `qwen2.5-coder:14b`
- **Auth**: `AUTH_DISABLED=true` (local dev)
- **Dashboard URL**: `http://100.102.220.1:3001`
- **Admin account**: `test@example.com` (password managed via `make reset-admin-password`)
- **Config**: `/home/chiming/projects/mem0/server/.env`, `/home/chiming/projects/mem0/server/docker-compose.yaml`
- **Known fix**: `dashboard/src/app/api/auth/refresh/route.ts` — `shouldUseSecureCookie()` returns `false` for HTTP dashboards to avoid browser rejecting Secure cookies

### 6.4 Sirius Applications

- – WIP –


## 7. DVR & Media Servers

- – WIP –

### 5.1 Domain Configuration

*  **Domain (FQDN)**: `yu.local`
* **NetBIOS Name**: `yu`
* **Domain Controller (DC)**: `Sirius.yu.local`
*  **Distinguished Name (DN)**: `CN=SIRIUS,OU=Domain Controllers,DC=yu,DC=local`
  
### 5.2 Roles & Access

* **FSMO Roles**: Holds all primary roles (PDC Emulator, RID Master, Schema Master, Domain Naming Master, Infrastructure Master).
* **Primary Administrators**: `Administrator`, `wolfgang`
* **Performance Mode**: Enabled (as per DSM configuration).
    

### 5.3 Client Integration Parameters

To integrate new nodes (e.g., **Procyon**) or services (e.g., **Immich or others**) with the directory:

* **Base DN**: `DC=yu,DC=local`
* **Required DNS**: Clients must point to `sirius`'s IP address for proper SRV record resolution.
* **LDAP/AD Bind**: Use `wolfgang` or `Administrator` for binding operations.


## 6. Monitoring, Logging & NTP Configuration

## 6.1 Centralized Logging (Synology Log Center)

-   **Log Destination**: `Sirius` via `UDP 514` (Protocol: **BSD/RFC3164**).
    
-   **Retention Policy (ISO 27001 Compliance)**:
    
    -   **Time-based**: Guaranteed **180-day** history.
        
    -   **Quantity-based**: Retain up to **30 archived files** (Max **50GB** total).
        
    -   **Rotation**: Archive triggered at **1GB** or **1,000,000 messages**.
        
-   **Alerting Policy**: Severity **Warning (4)** or higher triggers **Pushover** notifications.
    
-   **Keyword Monitoring**: `REBOOT REQUIRED`, `I/O error`, `Out of memory`.
    
-   **Standard for Remote Nodes**:
    
    - To avoid `localhost` naming issues, remote hosts (e.g., Betelgeuse) MUST explicitly set `syslog-hostname` in Docker logging options.

   #### 6.1.1 Docker Container Log Configuration (Betelgeuse)

   | Container | Log Driver | Destination |
   | :--- | :--- | :--- |
   | `odoo_web`, `odoo_db`, `watchtower` | syslog | udp://100.79.3.128:514 |
   | (all other containers) | json-file | local (max-file=3 / max-size=10m) |

   - **Watchtower**: Monitors 9/10 containers. `firecrawl-nuq-postgres-1` explicitly disabled (`enable=false`) — intentional, PostgreSQL major-version upgrades may break application compatibility.
   - **json-file containers** retain local logs for quick `docker logs` inspection without relying on the syslog server.
   - All containers healthy; no restart loops detected (2026-06-27).

   #### 6.1.2 Odoo Backup Monitoring (Betelgeuse)

   - **Script**: `/usr/local/bin/odoo-backup.sh` (runs daily at 03:00 UTC via root crontab)
   - **Log**: `/var/log/odoo-backup.log` (timestamped entries, no external redirect)
   - **Notifications**:
     - **Pushover** (priority): pg_dump failure, rsync failure, Sirius mount failure (requires manual intervention)
     - **Discord** (fallback): only used if Pushover credentials are missing or invalid
   - **Recovery**: Script attempts to remount Sirius if unavailable; local backup always runs first.

   #### 6.1.3 Procyon Watchtower (Native Binary)

   - **Binary**: `/tmp/watchtower` (v1.7.1, Linux amd64, no Docker SDK dependency)
   - **Installation**: Downloaded directly from GitHub releases, placed in `~/.local/bin/` or `/tmp/`
   - **Docker API Issue**: Procyon Docker CLI is too old (API 1.25) for any Watchtower Docker image (requires API 1.40+). Solution: use the native binary with `-a 1.55` flag to bypass CLI.
   - **Startup Command**:
     ```bash
     nohup /tmp/watchtower --cleanup -a 1.55 -i 86400 -x nextcloud-aio > /tmp/watchtower.log 2>&1 &
     ```
     - `-a 1.55`: Force Docker API version 1.55 (matches server)
     - `-i 86400`: Poll every 24 hours
     - `-x nextcloud-aio`: Exclude Nextcloud AIO family from updates (they have their own updater)
     - `--cleanup`: Remove old image layers after update
   - **Auto-start**: `~/.profile` contains the startup command; cron watchdog (every 5 min) restarts if process dies
   - **Watchdog Cron**:
     ```cron
     */5 * * * * pgrep -f /tmp/watchtower > /dev/null || nohup /tmp/watchtower --cleanup -a 1.55 -i 86400 -x nextcloud-aio > /tmp/watchtower.log 2>&1
     ```
   - **Container Labels**: `docker update` does NOT support `--add-label` in any Docker version. Labels can only be set at `docker run` time. Workaround: exclude containers by name (`-x nextcloud-aio`) instead of using per-container labels.
   - **Docker Config Warning**: `~/.docker/config.json` is a root-owned empty directory (not a file) — Docker shows parsing warning on every command. Does not affect Watchtower native binary.

   #### 6.1.4 Procyon Ollama

   #### 6.1.5 Procyon Health Check

   - **Script**: `/tmp/procyon-health.sh` (bash, checked every 30 min)
   - **Crontab**: `*/30 * * * * bash /tmp/procyon-health.sh`
   - **Logic**: `docker ps` → filter non-healthy/non-up containers → Pushover alert if any found, else log OK to `~/.procyon-health.log`
   - **Pushover**: `$PUSHOVER_APP_TOKEN` + `$PUSHOVER_USER_KEY` (待補入 .env，token 補入後自動生效)
   - **Log Configuration**: All containers use `json-file` locally. Syslog (Sirius:514) routing not yet configured for Procyon containers.

## 6.2 Time Synchronization

-   **Compliance Requirement**: Ensure log timestamp consistency for forensic traceability.
    
-   **NTP Server**: `Sirius` (Synology NTP Service).
    
-   **Configuration for Ubuntu Nodes (Betelgeuse, Procyon, etc.)**:
    
    -   Edit `/etc/systemd/timesyncd.conf`:
        
        Ini, TOML
        
        ```
        [Time]
        NTP=100.79.3.128  # Sirius Tailscale IP
        FallbackNTP=pool.ntp.org
	    ```
        
    -   Command: `timedatectl set-ntp true`
        
-   **Verification**: All assets must align to the same timezone (Default: `Asia/Taipei`).

## 7. SSL/TLS Certificate Management

### 7.1 Public Access (External)
* **Provider**: Cloudflare Tunnel (Managed SSL/TLS).
* **SSL Mode**: Full (Strict).
* **Service Scope**: Services exposed via Cloudflare edge.

### 7.2 Internal Mesh (Tailscale)
* **Provider**: Tailscale MagicDNS + HTTPS.
* **Scope**: Node-to-node communication within the Tailnet.
* **Management**: Handled by the `tailscaled` daemon.

### 7.3 Application-Specific (Nextcloud AIO)
* **Provider**: Let's Encrypt via built-in ACME client.
* **Constraint**: Requires Port 80/443 reachability for standalone certificate renewal.

## 8. Asset Naming & Governance Policy
* **Naming Framework**: All network assets follow the hierarchy defined in `Assets_policy.md`.
    * **Stars (Infrastructure Layer)**: Stationary servers (Synology, Ubuntu Nodes) and networking gear (Rigel).
    * **Planets (Admin Endpoints)**: Management workstations and mobile devices.
    * **Satellites (Storage Media)**: Internal and external drives attached to "Planet" hosts.
* **Privacy Mandate**: Hostnames must NOT include real names or explicit hardware models to prevent identity leakage via AirDrop/Bluetooth.
