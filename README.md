# Homelab

A hands-on infrastructure platform for enterprise IT, system administration, networking and cybersecurity projects. Built on a dedicated Dell OptiPlex 7070 Micro running Proxmox VE, the lab is designed to grow into a multi-node environment.

This repository documents the shared infrastructure: hardware, virtualization, host configuration, security hardening, networking, monitoring, dashboards, maintenance and disaster recovery. Individual projects use this environment but are documented in their own repositories.

## Current infrastructure

| Component | Specification |
| --- | --- |
| Server | Dell OptiPlex 7070 Micro |
| Processor | Intel Core i7-9700T, 8 logical CPUs |
| Memory | 16 GB DDR4 (15.40 GiB visible to host) |
| Storage | Samsung 512 GB NVMe SSD |
| SSD health | 92% at initial hardware check |
| Hypervisor | Proxmox VE 9.3.1 at installation |
| Storage layout | ext4 and LVM-thin |
| Firmware | UEFI with Secure Boot enabled at installation |
| Management | Web interface over HTTPS, wired server connection |
| Deployment | One standalone node |

## Architecture

```mermaid
flowchart TD
    R["Home router / LAN"] -->|Wi-Fi| L["Management laptop"]
    R -->|Ethernet| P["Dell OptiPlex - Proxmox VE"]
    L -. "HTTPS management" .-> P
    P -.-> F["Lab firewall and isolated networks - planned"]
    F -.-> W["Project workloads - planned"]
```

The management connection has been verified. The host firewall is active. The separate lab firewall, isolated networks and workloads are planned, not yet deployed.

## Infrastructure roadmap

| Phase | Status |
| --- | --- |
| Hardware selection, diagnostics and BIOS configuration | Complete |
| Proxmox installation and remote access | Complete |
| Host verification, updates and security hardening | Initial review complete, deferred items recorded |
| Network architecture and isolation | Next |
| Infrastructure monitoring and dashboard customization | Planned |
| Backup, recovery and ongoing maintenance | Host backup deferred, recovery testing planned |
| Additional nodes and clustering | Planned |

## Documentation

Follow the numbered folders in order: [01 - Hardware and Planning](01%20-%20Hardware%20and%20Planning/), [02 - Proxmox Installation](02%20-%20Proxmox%20Installation/), then [03 - Proxmox Configuration and Hardening](03%20-%20Proxmox%20Configuration%20and%20Hardening/).

- [Activity Log](LOG.md) - chronological record of configurations, tests and troubleshooting
- [Hardware Selection and Validation](01%20-%20Hardware%20and%20Planning/HardwareAndPlanning.md)
- [BIOS Configuration](01%20-%20Hardware%20and%20Planning/BIOS-Configuration.md)
- [Proxmox Installation Media](02%20-%20Proxmox%20Installation/Installation-Media.md)
- [Proxmox Installation Configuration](02%20-%20Proxmox%20Installation/Installation-Configuration.md)
- [Management Network Troubleshooting](02%20-%20Proxmox%20Installation/Network-Troubleshooting.md)
- [Phase 1 Checkpoint](02%20-%20Proxmox%20Installation/Phase-1-Checkpoint.md)
- [Host System Baseline](03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Baseline.md)
- [Storage Verification](03%20-%20Proxmox%20Configuration%20and%20Hardening/Storage-Verification.md)
- [Network Verification](03%20-%20Proxmox%20Configuration%20and%20Hardening/Network-Verification.md)
- [Package Repository Configuration](03%20-%20Proxmox%20Configuration%20and%20Hardening/Package-Repository-Configuration.md)
- [System Updates](03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Updates.md)
- [CPU Vulnerability Remediation](03%20-%20Proxmox%20Configuration%20and%20Hardening/CPU-Vulnerability-Remediation.md)
- [Time Synchronization](03%20-%20Proxmox%20Configuration%20and%20Hardening/Time-Synchronization.md)
- [Access Control and MFA](03%20-%20Proxmox%20Configuration%20and%20Hardening/Access-Control-and-MFA.md)
- [Management TLS and WebAuthn](03%20-%20Proxmox%20Configuration%20and%20Hardening/Management-TLS-and-WebAuthn.md)
- [SSH Hardening](03%20-%20Proxmox%20Configuration%20and%20Hardening/SSH-Hardening.md)
- [Host Firewall Configuration and Testing](03%20-%20Proxmox%20Configuration%20and%20Hardening/Host-Firewall.md)
- [Router Exposure Assessment](03%20-%20Proxmox%20Configuration%20and%20Hardening/Router-Exposure-Assessment.md)
- [Infrastructure Notifications](03%20-%20Proxmox%20Configuration%20and%20Hardening/Infrastructure-Notifications.md)
- [Final Host Security Review](03%20-%20Proxmox%20Configuration%20and%20Hardening/Final-Host-Security-Review.md)

## Project portfolio

Each project will have its own repository containing objectives, deployment details, practical exercises, testing results and lessons learned. Links will be added as projects are started.

| Planned project | Focus |
| --- | --- |
| IT Service Desk Lab | Ticketing, incident management, escalation and troubleshooting |
| Active Directory Lab | Domain services, identity management and Group Policy |
| Home SOC Lab | SIEM, detection engineering and incident investigation |
| Vulnerability Management Lab | Scanning, remediation and patch validation |
| Penetration Testing Lab | Authorized, isolated security testing and remediation |
| Self-Hosted Services Lab | Application deployment, access controls and service validation |

The shared platform configuration and maintenance stay here, while project-specific work belongs in the corresponding project repository.

## Latest milestone - Initial host hardening complete

Proxmox was installed on the dedicated SSD after verifying the ISO checksum and booting the installer in UEFI mode. The management address was configured outside the router's DHCP pool. An initial connectivity failure was resolved by connecting Ethernet, followed by successful ICMP, TCP port 8006 and authenticated web access tests.

The initial dashboard recorded one online node, 15.40 GiB of host-visible memory, 441.83 GiB of aggregate configured storage and no virtual machines or containers.

Host verification and hardening: CPU topology and storage configuration verified. Initial networking verification also passed. The enterprise repository authorization errors have been resolved and package index refresh now passes. System updates completed and the host rebooted into kernel 7.0.14-33-pve with Secure Boot enabled. Gather Data Sampling (CVE-2022-40982) was subsequently mitigated through a targeted kernel boot parameter, preserving AVX/AVX2 and Secure Boot. Chrony time synchronization verified. Group-based RBAC configured, an unauthorized account-deletion attempt denied with HTTP 403, and TOTP login tested on all three accounts. Recovery keys enrolled for root and the named administrator. Local hostname resolution and trusted HTTPS verified. WebAuthn enrollment deferred after client-side troubleshooting, but TOTP remains operational. Dedicated passphrase-protected Ed25519 SSH access established, and fresh key-only login and password-only rejection was verified. Host firewall enabled with incoming DROP and informational logging. TCP 8006 and 22 remained reachable, while TCP 9999 was dropped and recorded. Read-only router and IPv6 review found no visible manual forwarding rules, DMZ disabled, UPnP enabled and only a link-local IPv6 address on the management bridge. External reachability and dedicated management isolation remain unverified. Authenticated Gmail SMTP test delivery succeeded and the default matcher was updated to route supported events to Gmail. Real backup event delivery remains to be tested. Final host review passed, including a new libunbound8 security update, effective SSH settings, firewall status and TCP service checks. Host configuration backup was deferred by choice and is not complete. Next: network architecture and isolation.

## Documentation principles

Record actual configurations and validation results, explain technical decisions and alternatives, preserve troubleshooting evidence, include only screenshots that add useful configuration or validation evidence, place them and their captions beside the relevant steps, and omit redundant captures, and redact credentials and identifying network details from public documentation.
