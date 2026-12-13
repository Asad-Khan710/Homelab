# Homelab Activity Log

**Last updated:** December 12, 2026

A concise timeline of completed work. Detailed commands, decisions, results and evidence are in the linked guides.

## December 9 - Hardware and firmware

Dell diagnostics passed and SSD health was 92% at initial check. Reviewed BIOS virtualization, security, storage and remote power settings. Investigated Windows startup recovery after firmware changes, with the cause unconfirmed. Proxmox installation was planned instead of repairing Windows.

[Hardware](../01%20-%20Hardware%20and%20Planning/HardwareAndPlanning.md) | [BIOS](../01%20-%20Hardware%20and%20Planning/BIOS-Configuration.md)

## December 10 - Installation and connectivity

Verified the Proxmox ISO SHA-256, wrote the installer in Rufus DD mode and booted with UEFI Secure Boot. Installed on the dedicated NVMe using ext4/LVM-thin and a static management address outside the router DHCP pool. Resolved failed ICMP/TCP tests by connecting the Ethernet cable. First remote web login succeeded.

[Installation media](../02%20-%20Proxmox%20Installation/Installation-Media.md) | [Configuration](../02%20-%20Proxmox%20Installation/Installation-Configuration.md) | [Troubleshooting](../02%20-%20Proxmox%20Installation/Network-Troubleshooting.md) | [Checkpoint](../02%20-%20Proxmox%20Installation/Phase-1-Checkpoint.md)

## December 11 - Host, storage and network baseline

Verified CPU topology, RAM, actual LVM allocations, bridge membership, static addressing, gateway, external IPv4 and hostname resolution. No configuration changes were needed during these checks.

[System](../03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Baseline.md) | [Storage](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Storage-Verification.md) | [Network](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Network-Verification.md)

## December 11 - Updates and CPU security

Resolved HTTP 401 errors by disabling subscription-only repositories and adding the official no-subscription source. Upgraded 43 packages and installed one signed kernel without removals. Rebooted into 7.0.14-33-pve. Investigated GDS and added gather_data_sampling=force, then confirmed microcode mitigation with AVX/AVX2 and Secure Boot retained.

[Repositories](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Package-Repository-Configuration.md) | [Updates](../03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Updates.md) | [GDS](../03%20-%20Proxmox%20Configuration%20and%20Hardening/CPU-Vulnerability-Remediation.md)

## December 11 - Time, access and trusted HTTPS

Verified Chrony synchronization. Created administrator and auditor groups, corrected the administrator role and confirmed an unauthorized operation returned HTTP 403. Enrolled TOTP and recovery keys for privileged accounts. Established hostname resolution and trusted HTTPS using the existing public CA certificate. WebAuthn enrollment was unsuccessful and deferred.

[Time](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Time-Synchronization.md) | [RBAC and MFA](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Access-Control-and-MFA.md) | [TLS and WebAuthn](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Management-TLS-and-WebAuthn.md)

## December 11 - SSH

Resolved a missing Windows .ssh directory, generated a dedicated Ed25519 key pair and authorized the public key. Retrieved the server host fingerprint and established key-based login. Configured a dedicated drop-in and verified fresh key-only access and password-only rejection.

[SSH](../03%20-%20Proxmox%20Configuration%20and%20Hardening/SSH-Hardening.md)

## December 12 - Firewall and router review

Enabled the host firewall with default DROP input and informational logging. TCP 22 and 8006 remained reachable, while TCP 9999 was dropped and logged. Router review found no visible forwarding rules, DMZ off, UPnP on and only link-local IPv6 on the host. No router settings changed. External reachability is unverified.

[Firewall](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Host-Firewall.md) | [Router review](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Router-Exposure-Assessment.md)

## December 12 - Notifications and final review

Default Sendmail test email did not arrive. Configured Gmail SMTP over TLS and received a test message, then saved the default matcher. Updated libunbound8 and rechecked system health, effective SSH settings, firewall and listening services. TCP 111 was unreachable from the laptop and TCP 3128 was reachable. TOTP worked for all three accounts as reported. Backup prerequisites were checked, but archive creation was deferred.

[Notifications](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Infrastructure-Notifications.md) | [Final review](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Final-Host-Security-Review.md)

## Next

Start network architecture and isolation. Host backup, WebAuthn, actual event notification testing and independent external reachability verification remain outstanding. See the final review for limitations and [Notes](Notes.md) for the running checklist.
