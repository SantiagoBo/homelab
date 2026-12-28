# Homelab

Personal use server made to learn systems administration, Linux, networking and 
infrastructure, documented as it would be in a real work environment.
I also use it to store and manage my personal services (files and photos).

> **Status:** rebuilding from scratch (December 2026).

## Hardware

| Component | Detail |
|---|---|
| Device | GMKtec NucBox K8 Plus (mini PC) |
| CPU | AMD Ryzen 7 8845HS |
| GPU | AMD Radeon 780M (integrated) |
| RAM | 32 GB DDR5 |
| Disk | SSD NVMe 2 TB |
| Backup | External SSD 1 TB |
| Network | Wi-Fi (wired connection planned) |

## OS

- **Debian 13** headless.
- Administered remotely via terminal.

## Remote access

- **SSH** from my laptop. Key authenticated.
- Connected via **Tailscale**. No open ports on the router.
- See: [architecture decisions](docs/decisions/).

## Services

| Service | Function | Status |
|---|---|---|
| OpenSSH | Remote administration | Active |
| Tailscale | Remote access | Active |
| Docker + Compose | Run services in containers | Planned |
| Nextcloud | Files | Planned |
| Immich | Photos | Planned |

## Roadmap

- [x] Reinstall Debian without DE
- [x] SSH access via Tailscale
- [ ] Automatic security upgrades
- [ ] Docker and Docker Compose
- [ ] Nextcloud and Immich
- [ ] Backup routine (server → external SSD, monthly)
- [ ] Windows Server Lab / Active Directory (VM)
- [ ] GLPI (helpdesk) integrated with Active Directory
- [ ] Networking Lab with MikroTik RB2011 (RouterOS)

## Documentation

| Document | Content |
|---|---|
| [Architecture](docs/architecture.md) | Network, hardware and how everything is connected |
| [Decisions](docs/decisions/) | Why I chose each tool (ADRs) |
| [Runbooks](docs/runbooks/) | Step-by-step procedures |
| [Changelog](CHANGELOG.md) | Dated record of changes |
