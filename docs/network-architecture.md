# Network Architecture

This document summarises how the lab’s nodes and services interact.  
It focuses on functional relationships rather than implementation details.

## High-Level Layout

               ┌──────────────────────────-─┐
               │        Router / LAN        │
               │ (DHCP, local DNS, firewall)│
               └───────────┬────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        v                  v                  v
┌────────────-────┐   ┌────────────────┐   ┌───────────────────┐
│  Mediahub       │   │   Cloudhub     │   │   Socialhub       │
│ (Docker stack   │   │ Nextcloud +    │   │ Web apps + aaPanel│
│  via VPN egress)│   │ MariaDB/Redis  │   │ via HTTPS tunnel  │
└───────┬─────────┘   └───────┬────────┘   └────────┬──────────┘
        │                     │                     │
        │ SMB & HTTP(S)       │ HTTPS, TLS, DB      │ Cloudflare Tunnel
        │                     │                     │
        v                     v                     v
Shared Media Storage        User Data Storage       External Access Point

## Communication Notes
- **Mediahub**
  - Aria2 outbound traffic is routed through a VPN container (Gluetun).
  - Plex and Filebrowser share the same media directory.
  - SMB is exported with encryption and signing.

- **Cloudhub**
  - Nextcloud communicates internally with MariaDB and Redis.
  - Caddy handles HTTPS termination and HSTS.
  - Can operate behind Cloudflare Tunnel or Tailscale.

- **Socialhub**
  - Managed through aaPanel.
  - Exposed only via Cloudflare Tunnel for controlled HTTPS access.
  - Runs scheduled jobs for API / automation workflows.

## Purpose
The network structure separates concerns:
- **Mediahub** handles downloads and media;  
- **Cloudhub** handles personal cloud and sensitive data;  
- **Socialhub** experiments with public-facing workflows through a secure tunnel.

This supports practising segmentation, access controls, and secure service exposure.
