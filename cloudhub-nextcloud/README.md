# Cloudhub - Nextcloud stack

This folder contains a Docker Compose template for running Nextcloud behind
Caddy with MariaDB and Redis.

The goal of this node is to provide a private cloud storage and collaboration
platform with:

- separate database and cache containers  
- dedicated data volume for user files  
- HTTPS termination and HSTS via Caddy  
- compatibility with reverse-proxy setups such as Cloudflare Tunnel or Tailscale

All passwords and hostnames in `docker-compose.nextcloud.yml.example`
and `Caddyfile.example` are placeholders and must be replaced with strong,
environment-specific values.
