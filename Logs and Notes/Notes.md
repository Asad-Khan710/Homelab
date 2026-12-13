# Notes - Deferred Tasks and Future Work

**Last updated:** December 12, 2026

A running checklist for anything I need to return to later. Completed work belongs in [LOG.md](LOG.md), while this file tracks unfinished tasks and maintenance. Check an item off only after verifying the result.

## 1. Deferred host configuration

- [ ] **Encrypted host configuration backup - high priority.** Prerequisites passed, but no archive was created. Back up the Proxmox configuration database, relevant Linux settings and keys, encrypt the archive, copy it to independent storage, verify integrity and test restoration. Complete this before relying on important workloads. Never upload credentials or the actual archive to GitHub. [Final security review](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Final-Host-Security-Review.md)
- [ ] **WebAuthn / passkeys.** Enrollment was unsuccessful and Windows Hello was unavailable. Revisit with a compatible authenticator, correct HTTPS origin and RP ID. Keep working TOTP and recovery access. Do not disconnect organizational accounts or clear the TPM just to fix enrollment. [TLS and WebAuthn](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Management-TLS-and-WebAuthn.md)
- [ ] **Recovery access test.** Recovery keys exist for root and the named administrator, but recovery login has not been tested. Verify securely with a working alternate session and replace any consumed codes. Confirm SSH key recovery and physical console access. [RBAC and MFA](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Access-Control-and-MFA.md)
- [ ] **Actual infrastructure notification.** Gmail SMTP test delivery passed and the matcher was saved. After deploying a guest, run a normal backup with the appropriate notification mode and confirm the event reaches the inbox. [Notifications](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Infrastructure-Notifications.md)

## 2. Networking and isolation - next phase

- [ ] Inspect the existing Proxmox bridges and interfaces. Preserve the working management bridge and investigate the unused nic1 configuration stanza before removing or repurposing it.
- [ ] Plan non-overlapping subnets and internal virtual bridges for trusted systems, DMZ and isolated security testing. Document addresses, routing, NAT, DHCP and DNS.
- [ ] Deploy the lab firewall (planned pfSense) and configure least-privilege inter-network rules. Explicitly block unintended access to the household LAN, including from lab networks through the firewall WAN.
- [ ] Verify network isolation, permitted connectivity and management access before deploying intentionally vulnerable systems. Keep a recovery path.
- [ ] Establish a dedicated management network and restrict Proxmox management ports to authorized sources. Account for the laptop's dynamic DHCP address.
- [ ] Revisit public exposure verification. No manual forwarding rules were visible, DMZ was disabled and only link-local IPv6 was observed on the host. UPnP remained enabled and active mappings, router IPv6 filtering and external reachability were not independently verified. Inspect only authorized systems and do not modify the shared router without permission.
- [ ] Review rpcbind dependencies and UDP 111 reachability. TCP 111 was unreachable from the laptop, while TCP 3128 (SPICE) was reachable. Retain services until their dependencies and required access are understood.
- [ ] Consider centralized internal DNS instead of relying on individual hosts-file entries when more systems are deployed.

References: [Network verification](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Network-Verification.md) | [Host firewall](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Host-Firewall.md) | [Router exposure](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Router-Exposure-Assessment.md)

## 3. Monitoring and future infrastructure

- [ ] Deploy Uptime Kuma for availability monitoring and an independent monitoring or heartbeat mechanism that can detect a complete host outage.
- [ ] Explore Prometheus and Grafana for resource metrics and dashboards.
- [ ] Add phone notifications using ntfy or an equivalent service. Test delivery and authentication.
- [ ] Plan centralized log collection, security event detection and alert routing. Wazuh and Snort or Suricata are candidates for separate security projects.
- [ ] Configure appropriate notification filters as the lab grows to avoid alert fatigue.
- [ ] Verify storage content types, monitor LVM-thin data and metadata utilization and plan independent guest backup storage.
- [ ] Test Wake on LAN when useful. Device passthrough and additional nodes or clustering are future learning goals, not completed configurations.
- [ ] Review RAM and storage needs before adding resource-heavy workloads. Upgrade only when needed.

## 4. Ongoing maintenance

- [ ] Establish a regular update and maintenance routine. Review APT changes before applying, reboot when required and verify the running kernel and service status.
- [ ] Recheck Secure Boot, CPU mitigation, time synchronization, SSH and firewall settings after significant updates or configuration changes.
- [ ] Review storage health, available space and backups. Periodically test restoration and notification delivery.
- [ ] Review account permissions, recovery factors, SSH keys, certificate validity and alert credentials. Rotate or revoke compromised credentials and keep all secrets outside the public repository.

These are recurring responsibilities. Record dates and results in the relevant guides or activity log rather than treating a single check as permanent completion.

## 5. Separate project repositories

Planned projects include the network security lab, Home SOC Lab, Active Directory, IT Service Desk, vulnerability management, authorized penetration testing and self-hosted services. The Homelab repository documents shared infrastructure. Keep project-specific exercises, findings and screenshots in the corresponding repositories.

## Next session

Start **04 - Network Architecture and Isolation** with a read-only review of Node > System > Network. Do not change the household router or the existing management bridge unnecessarily. No lab guests have been deployed at this checkpoint.

See the [main README](../README.md) or [Quick Start Guide](../Quick%20Start/README.md) for the existing setup.
