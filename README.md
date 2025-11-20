# Local Cloud and Secure Operations Lab

**Author:** Oswaldo Reategui Garcia  
**Year:** 2025  

This repository documents a self-hosted cloud and security operations lab built on Linux servers and Raspberry Pi devices.  
The goal is to practise secure deployment, service orchestration, network control and data protection using realistic but fully controlled infrastructure.

> All configuration files in this repository are templates with placeholder values.  
> Real passwords, VPN accounts, tunnel IDs, certificates and keys are never committed.

## 1. Objectives

The lab is designed to explore:

- Running production-like services with Docker and Docker Compose  
- Applying network and egress controls (VPN containers, reverse proxies)  
- Hardening file services and storage (SMB, file permissions, encryption)  
- Exposing services securely over HTTPS using tunnels  
- Implementing basic monitoring, backup and incident response practices  

For a narrative overview, see `docs/lab-overview.md`.

## 2. Lab components

The environment is split into three main nodes.

### Mediahub

VPN-protected media and download node:

- Docker stack with Gluetun, Aria2, AriaNG, Filebrowser and Plex  
- Aria2 outbound traffic routed through a VPN container  
- Shared Media directory mounted by Filebrowser, Plex and an SMB share  
- Hardened Samba configuration with restricted access and encryption  

Files:  
- `mediahub/docker-compose.mediahub.yml.example`  
- `mediahub/filebrowser.settings.json.example`  
- `mediahub/smb.conf.example`  
- `mediahub/README.md`

### Cloudhub (Nextcloud)

Private file sync and collaboration stack:

- Nextcloud (Apache) with MariaDB and Redis  
- Caddy reverse proxy for HTTPS and HSTS  
- Compatible with Cloudflare Tunnel or Tailscale based access  
- Dedicated data volume on the host with restricted permissions  

Files:  
- `cloudhub-nextcloud/docker-compose.nextcloud.yml.example`  
- `cloudhub-nextcloud/Caddyfile.example`  
- `cloudhub-nextcloud/nextcloud-hardening.md`  
- `cloudhub-nextcloud/README.md`

### Socialhub (Automation node)

Experimental automation and publishing node:

- aaPanel managing NGINX, PHP and database services  
- Applications such as Stackposts and a WhatsApp or API backend  
- Exposed only through a secure HTTPS tunnel (for example Cloudflare Tunnel)  
- Cron based background jobs for scheduled tasks  

Files:  
- `socialhub-aapanel/architecture.md`

The high level network layout is described in `docs/network-architecture.md`.

## 3. Repository structure

```text
local-cloud-sec-ops-lab/
├─ mediahub/
│  ├─ docker-compose.mediahub.yml.example
│  ├─ filebrowser.settings.json.example
│  ├─ smb.conf.example
│  └─ README.md
│
├─ cloudhub-nextcloud/
│  ├─ docker-compose.nextcloud.yml.example
│  ├─ Caddyfile.example
│  ├─ nextcloud-hardening.md
│  └─ README.md
│
├─ socialhub-aapanel/
│  └─ architecture.md
│
├─ docs/
│  ├─ lab-overview.md
│  ├─ network-architecture.md
│  └─ security-practices.md
│
├─ .gitignore
└─ README.md  (this file)
````

Each `*.example` file is a template that must be customised with environment specific values before deployment.

## 4. Data and configuration handling

The lab follows these principles:

* Use Docker volumes and host paths for persistent data instead of writing inside ephemeral container layers.
* Store Nextcloud user data on a dedicated host path mounted into the container (for example `/mnt/nextcloud_data`) so it persists independently of container lifecycle.
* Restrict file system permissions on sensitive directories. For Nextcloud this means:

  * owner: `www-data` (uid 33)
  * directories: `750`
  * files: `640`
    which limits host level access to the Nextcloud service account and root.
* Use separate volumes for application configuration and databases (for example `nextcloud_config`, `nextcloud_db`) to simplify backup and restore.
* Plan backups for both application data and databases.
* Never store real credentials, API keys or secrets in the repository. Only placeholder values are used.

Additional security practices are summarised in `docs/security-practices.md`.

## 5. How to use these templates

1. Choose the node or nodes you want to replicate (`mediahub`, `cloudhub-nextcloud`, `socialhub-aapanel`).

2. Copy the corresponding `*.example` files to real configuration files, such as:

   ```bash
   cp mediahub/docker-compose.mediahub.yml.example mediahub/docker-compose.yml
   cp cloudhub-nextcloud/docker-compose.nextcloud.yml.example cloudhub-nextcloud/docker-compose.yml
   cp cloudhub-nextcloud/Caddyfile.example cloudhub-nextcloud/Caddyfile
   ```

3. Replace all placeholder values with your own:

   * VPN credentials
   * Database passwords and usernames
   * RPC secrets
   * Domain names and hostnames
   * Paths and volume locations

4. Review and adjust:

   * Firewall rules on the host
   * Exposed ports and reverse proxy configuration
   * File system permissions and user accounts

5. Deploy using Docker Compose from within each node directory, for example:

   ```bash
   docker compose up -d
   ```

These configurations are intended as a learning aid and starting point, not as a ready made production deployment.

## 6. License

MIT © 2025 Oswaldo Reategui Garcia