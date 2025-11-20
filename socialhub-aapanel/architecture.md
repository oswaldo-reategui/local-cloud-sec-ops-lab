# Socialhub - Automation node (aaPanel + Stackposts)

This node is an experiment in running a small automation and social publishing
platform on a separate server.

Key elements:

- Ubuntu server managed via **aaPanel** (web hosting control panel)  
- Services:
  - NGINX
  - PHP-FPM
  - MySQL or MariaDB
  - Node.js runtime for a WhatsApp server component
- Applications:
  - Stackposts as the main automation platform
  - Custom WhatsApp / API server for message delivery
- Background jobs:
  - Cron-based tasks to trigger Stackposts publishing and streaming jobs.
- Exposure:
  - Sites published via Cloudflare Tunnel, with DNS records
    (`socialhub.example.com`, `api.example.com`) pointing to the tunnel.

This folder does not include installation commands or real credentials; it is
meant to document the architecture and design decisions of the node.
