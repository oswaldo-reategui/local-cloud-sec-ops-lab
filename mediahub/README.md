# Mediahub - VPN-protected media & download node

This directory contains a template Docker Compose stack for a media and download
server that runs:

- Gluetun - VPN container providing egress control  
- Aria2 + AriaNG - download client and web UI  
- Filebrowser - web file manager for Downloads and Media  
- Plex - optional media server  

Key ideas:

- All outbound traffic from Aria2 goes through Gluetun.  
- Filebrowser and Plex mount the same `Media` directory that is also exported
  via a hardened SMB share (`smb.conf.example`).  
- No real credentials are present; all secrets must be set to strong values
  before deployment.
