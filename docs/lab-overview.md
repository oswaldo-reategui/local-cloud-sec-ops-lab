# Local Cloud & Secure Operations Lab - Overview

This lab demonstrates a practical self-hosted cloud environment built on Linux and containerized services.  
Its purpose is to practise secure deployment, service orchestration, network control and data protection using low-cost hardware (Raspberry Pi) and standard open-source tools.

## Objectives
- Deploy production-like services using Docker and Docker Compose  
- Apply security controls such as VPN-egress enforcement, TLS, SMB hardening and firewall rules  
- Manage data volumes, backups and storage permissions  
- Expose selected services securely via HTTPS tunnels  
- Practise troubleshooting, monitoring and incident response scenarios

## Main Nodes
- **Mediahub**: VPN-protected download and media management node  
- **Cloudhub**: Nextcloud collaboration stack with database, cache and reverse proxy  
- **Socialhub**: Automation/management node for experimental web apps and API testing

See `network-architecture.md` for component relationships and `security-practices.md` for applied controls.
