# Homelab

A dedicated Proxmox infrastructure lab for hands-on enterprise IT, networking and cybersecurity. This repository covers the shared platform, while individual projects will have their own repositories.

**New to Proxmox?** Start with the [Quick Start Guide](Quick%20Start/README.md) for the essential setup steps and optional hardening. The numbered folders contain the detailed build notes.

## Current infrastructure

| Component | Specification |
| --- | --- |
| Host | Dell OptiPlex 7070 Micro |
| CPU | Intel Core i7-9700T, 8 cores / 8 threads |
| RAM | 16 GB DDR4 (15.40 GiB visible) |
| Storage | Samsung 512 GB NVMe, ext4 and LVM-thin |
| Hypervisor | Proxmox VE 9.3.1 |
| Management | Wired server, HTTPS GUI and key-based SSH |
| Deployment | One standalone node, no guests deployed yet |

```mermaid
flowchart TD
    R["Household router / LAN"] -->|Wi-Fi| L["Management laptop"]
    R -->|Ethernet| P["Proxmox host / vmbr0"]
    L -. "HTTPS and SSH" .-> P
    P -.-> F["Lab firewall and isolated networks - planned"]
    F -.-> W["Project workloads - planned"]
```

## Current milestone

Initial host hardening and verification are complete. Key results:

- Secure Boot enabled, system updated and GDS (CVE-2022-40982) mitigation verified.
- Group-based permissions, TOTP for three accounts and trusted HTTPS established.
- SSH key-only login verified, with password-only access rejected.
- Host firewall enabled, management ports reachable and unapproved traffic dropped and logged.
- Gmail SMTP test notification received and event matcher configured.

**Next:** network architecture and isolation. Host configuration backup and WebAuthn are deferred. Actual backup-event notifications, external reachability checks and dedicated management isolation remain outstanding. See the [final security review](03%20-%20Proxmox%20Configuration%20and%20Hardening/Final-Host-Security-Review.md).

## Documentation

Read the numbered folders in order or use the [activity log](Logs%20and%20Notes/LOG.md) for a concise timeline. See [Notes](Logs%20and%20Notes/Notes.md) for deferred tasks, future plans and maintenance reminders.

### [01 - Hardware and Planning](01%20-%20Hardware%20and%20Planning/)

- [Hardware Selection and Validation](01%20-%20Hardware%20and%20Planning/HardwareAndPlanning.md)
- [BIOS Configuration](01%20-%20Hardware%20and%20Planning/BIOS-Configuration.md)

### [02 - Proxmox Installation](02%20-%20Proxmox%20Installation/)

- [Proxmox Installation Media](02%20-%20Proxmox%20Installation/Installation-Media.md)
- [Proxmox Installation Configuration](02%20-%20Proxmox%20Installation/Installation-Configuration.md)
- [Management Network Troubleshooting](02%20-%20Proxmox%20Installation/Network-Troubleshooting.md)
- [Phase 1 Checkpoint](02%20-%20Proxmox%20Installation/Phase-1-Checkpoint.md)

### [03 - Proxmox Configuration and Hardening](03%20-%20Proxmox%20Configuration%20and%20Hardening/)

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

## Planned projects

Separate repositories will document the network security lab (pfSense and IDS/IPS), Home SOC Lab, Active Directory, IT Service Desk, vulnerability management, authorized penetration testing and self-hosted services. These projects are not deployed yet.

## Documentation principles

Record what was done, why it was chosen, how to reproduce it and how the result was verified. Keep command explanations and meaningful troubleshooting. Include only useful screenshots beside the relevant steps, redact sensitive information and distinguish planned work from completed work.
