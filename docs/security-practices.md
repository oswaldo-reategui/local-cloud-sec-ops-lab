# Security Practices Applied in the Lab

The environment is designed to resemble a small self-hosted cloud with realistic security measures.  
This document summarises the main controls and hardening steps.

## System Hardening
- Regular OS updates and package upgrades
- UFW to restrict inbound traffic to SSH, HTTP(S) and service-specific ports
- Fail2ban for SSH and basic web access protection
- Non-root service accounts and strict ownership of data folders

## Docker & Service Isolation
- Services separated into dedicated containers (DB, cache, reverse proxy, media, downloads)
- Named volumes for persistent data
- Containers run with limited capabilities unless required (e.g., Gluetun’s NET_ADMIN)
- Avoid direct exposure of internal service ports

## Network & Egress Controls
- VPN egress enforcement for Aria2 via Gluetun
- Reverse proxy (Caddy) terminating TLS for Nextcloud
- Hardened SMB configuration:
  - Minimum SMB2 protocol
  - Mandatory SMB signing
  - Encryption enabled
  - Restricted user access, no guest access

## TLS & Certificate Management
- HTTPS enforced through:
  - Caddy with local certificates  
  - Cloudflare Tunnel or Tailscale certificates for remote access
- HSTS enabled for long-term HTTPS protection
- Trusted proxies configured in Nextcloud (strict list)

## Data Protection
- Nextcloud user data stored on a dedicated host path and mounted into the container (`/mnt/nextcloud_data`), so it persists independently of container lifecycle.
- File system permissions on the data directory are restricted:
  - owner: `www-data` (uid 33)
  - directories: `750`
  - files: `640`
  This limits host-level access to the Nextcloud service account and root.
- Separate volumes used for application config and database (`nextcloud_config`, `nextcloud_db`) to simplify backup and restore.
- Backups planned for both database and user data.
- No credentials, API keys or secrets are stored in this repository; only configuration templates with placeholders.

## Access Control & Exposure
- Public services exposed **only** through Cloudflare Tunnel or Tailscale
- Local management addresses kept separate from public hostnames
- Cron jobs authenticated through secret keys (not stored in repo)

These practices aim to simulate a controlled, secure operations environment suitable for training in cloud administration, incident response and secure service deployment.
