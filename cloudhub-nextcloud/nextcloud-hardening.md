# Nextcloud hardening notes

This file summarises the main hardening steps applied to the Cloudhub node.

- Host firewall with UFW:
  - Allow only SSH, HTTP/HTTPS and required internal ports.
- Fail2ban configured to protect SSH and web access.
- Nextcloud data volume mounted under `/mnt/nextcloud_data` with:
  - owner `www-data` (uid 33)
  - directories 750, files 640.
- `occ` configuration:
  - `trusted_domains` set to the public hostname and local management hostname.
  - `trusted_proxies` set to Caddy / Cloudflare / Tailscale addresses.
  - `overwritehost` and `overwriteprotocol` used when running behind HTTPS
    reverse proxy or Cloudflare Tunnel.
- All external access over HTTPS only:
  - Valid TLS certificates for the public hostname.
  - HSTS enabled via Caddy.

These notes are intentionally high-level; concrete values depend on each
environment.
