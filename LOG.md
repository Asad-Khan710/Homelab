# Homelab Activity Log

A chronological record of the work I have completed while building my cybersecurity and enterprise IT homelab. This log records actual configurations, tests, results and troubleshooting. Detailed procedures and screenshots are linked under each phase.

**Last updated:** December 12, 2026

## Initial hardware setup - December 2026

- Acquired a Dell OptiPlex 7070 Micro as a dedicated homelab server with an Intel Core i7, 16 GB DDR4 RAM and a 512 GB SSD.
- Checked SSD health using CrystalDiskInfo - **92% health**.
- Ran Dell's built-in hardware diagnostics - all tests passed.
- Selected Proxmox VE as the bare-metal hypervisor and planned wired Ethernet management from my ASUS laptop.
- Created the GitHub repository to document the build, configurations, troubleshooting and future labs.

**Documentation:** [Hardware Selection and Validation](01%20-%20Hardware%20and%20Planning/HardwareAndPlanning.md)

## December 9, 2026 - BIOS configuration and troubleshooting

- Entered the Dell BIOS using F2 and reviewed virtualization, security, power, storage and networking settings.
- Confirmed Intel VT-x and VT-d were enabled for hardware-assisted virtualization and potential device passthrough.
- Configured/reviewed Block Sleep (enabled), Wake on LAN (LAN Only), Deep Sleep Control (disabled) and AC Recovery (Last Power State).
- Reviewed security settings: Intel SGX disabled, TPM 2.0 enabled and Secure Boot enabled.
- Changed the integrated NIC from Enabled w/PXE to Enabled, leaving the UEFI Network Stack enabled.
- Recorded SATA Operation set to AHCI.
- Captured BIOS photographs documenting the selected settings.
- Encountered Windows automatic recovery after restarting the Dell. Windows reported that it could not repair the device.
- Investigated a possible AHCI storage-controller/driver mismatch.
- Documented the recovery screen and decided to proceed with the planned Proxmox installation after confirming that no existing data needs to be retained.

**Documentation:** [BIOS Configuration and Evidence](01%20-%20Hardware%20and%20Planning/BIOS-Configuration.md)

## December 10, 2026 - Proxmox installation media

- Downloaded the Proxmox VE 9.3-1 ISO on my ASUS laptop.
- Calculated the ISO's SHA-256 hash using PowerShell's `Get-FileHash` command - matched the published reference checksum.
- Prepared a 16 GB Imation USB flash drive using Rufus 4.16.2245.
- Selected the Proxmox ISO in Rufus, where the displayed settings were GPT and UEFI (non-CSM).
- Rufus detected the ISOHybrid image and automatically enforced DD image writing mode.
- Completed USB imaging - Rufus displayed a green READY status and the PVE volume label with multiple partitions.
- Captured four screenshots covering checksum verification, Rufus configuration, DD mode and completed imaging.
- Uploaded the screenshots to GitHub and embedded them in the installation-media documentation.

**Documentation:** [Proxmox Installation Media](02%20-%20Proxmox%20Installation/Installation-Media.md) · [Screenshots](02%20-%20Proxmox%20Installation/screenshots/README.md)

## December 10, 2026 - Physical hardware documentation

- Photographed the front and rear panels of the Dell OptiPlex 7070 Micro.
- Documented the available USB, Ethernet, DisplayPort and power connections.
- Uploaded and embedded the front and rear hardware photographs in the hardware documentation.

**Documentation:** [Hardware Selection and Validation](01%20-%20Hardware%20and%20Planning/HardwareAndPlanning.md)

## December 10, 2026 - UEFI boot validation

- Confirmed the BIOS detected the installation USB as UEFI: Imation Classic PMAP.
- Verified Dell BIOS revision 1.35.0, UEFI boot mode and Secure Boot enabled.
- Selected the USB from the F12 one-time boot menu.
- Successfully reached the Proxmox VE 9.3 installer menu - boot validation passed.

**Documentation:** [Proxmox Installation Media](02%20-%20Proxmox%20Installation/Installation-Media.md)

## December 10, 2026 - Installer hardware detection

- Loaded the graphical Proxmox installer.
- Confirmed the internal Samsung MZALQ512HBLU-00BL2 NVMe SSD was detected as `/dev/nvme0n1` with 476.94 GiB capacity.

## December 10, 2026 - Proxmox installation configuration

- Selected ext4 with LVM storage on the internal Samsung NVMe SSD.
- Set disk size to 476 GB, swap to 8 GB, maxroot to 96 GB and minfree to 16 GB, and left maxvz automatic.
- Selected local region, time zone and U.S. English.
- Created a dedicated homelab email address for administrative notifications.
- Entered the administrator credentials in the installer.
- Selected the wired Intel network interface and numbered hostname `pve01`.
- Selected a static management IP outside the reported DHCP pool, with the router as gateway and DNS.
- Reviewed the final installation summary and enabled automatic reboot.
- Prepared public screenshots with identifying details redacted.

**Documentation:** [Proxmox Installation Configuration](02%20-%20Proxmox%20Installation/Installation-Configuration.md)

## December 10, 2026 - Proxmox installation and first boot

- Installed Proxmox VE on the Samsung NVMe SSD and reached the node console login prompt.
- Confirmed the console displayed the HTTPS management endpoint.
- Uploaded and embedded ten installation photographs covering firmware, storage, system and network settings.
- Planned router-side DHCP exclusion/reservation verification before remote management testing.

**Documentation:** [Proxmox Installation Configuration](02%20-%20Proxmox%20Installation/Installation-Configuration.md)

## December 10, 2026 - Router DHCP verification

- Reviewed the router's DHCP configuration and confirmed the /24 subnet and three-day lease.
- Verified the static Proxmox management address is outside the dynamic DHCP allocation pool.
- Retained the existing DHCP settings to avoid disrupting other devices.

**Documentation:** [Proxmox Installation Configuration](02%20-%20Proxmox%20Installation/Installation-Configuration.md)

## December 10, 2026 - Management connectivity troubleshooting

- Reviewed the router DHCP lease table without collecting household device identifiers and retained the existing DHCP pool and static address.
- Tested connectivity from the management laptop - ICMP destination host unreachable and TCP port 8006 failed.
- Identified that the server's Ethernet cable was disconnected.
- Connected the Dell to the router LAN and repeated the connectivity tests.
- Received successful ICMP replies with 3–6 ms observed latency and confirmed TCP port 8006 was reachable.
- Resolved the connectivity issue without changing the IP configuration or firewall.

**Documentation:** [Management Network Troubleshooting](02%20-%20Proxmox%20Installation/Network-Troubleshooting.md)

## December 10, 2026 - First remote management login

- Accessed the Proxmox web interface from the ASUS laptop over HTTPS.
- Successfully authenticated using Linux PAM and the initial root account.
- Confirmed the node was online and Proxmox VE 9.3.1 displayed both local and local-lvm storage.
- Observed a failed package database update task that still needed investigation.

**Documentation:** [Proxmox Installation Configuration](02%20-%20Proxmox%20Installation/Installation-Configuration.md)

## December 10, 2026 - Installation baseline and phase checkpoint

- Verified the Datacenter Summary - one standalone node online, eight logical CPUs and 15.40 GiB host-visible RAM.
- Recorded 1.77 GiB memory usage and 4.22 GiB used of 441.83 GiB aggregate configured storage.
- Confirmed zero virtual machines and zero LXC containers.
- Confirmed no paid subscription is assigned, and package database update failure remains open.
- Completed installation and remote management access and scheduled further verification and hardening as the next phase.
- Uploaded and embedded the final login, dashboard and Datacenter Summary screenshots.

**Documentation:** [Installation baseline and handoff](02%20-%20Proxmox%20Installation/Phase-1-Checkpoint.md)

## December 11, 2026 - Host system baseline

- Verified the node Summary after startup: Intel Core i7-9700T, eight logical CPUs, kernel 7.0.14-30-pve and EFI Secure Boot.
- Recorded host-visible RAM, root filesystem capacity, swap and initial utilization.
- Observed an enabled enterprise repository and missing subscription warning, and the failed update task still requires investigation.
- Started Phase 2 without changing system configuration.

**Documentation:** [Host System Baseline](03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Baseline.md)

## December 11, 2026 - CPU and storage verification

- Ran `lscpu` - confirmed eight physical cores, eight logical CPUs, VT-x and EPT support and recorded a CPU security finding for remediation.
- Ran `lsblk` - confirmed the NVMe partition layout, 96 GiB root LV, 8 GiB swap and approximately 347.9 GiB thin-pool data.
- Ran `vgs` - verified 16 GiB unallocated VG capacity.
- Ran `lvs` - confirmed active thin pool with 0.00% data and 0.49% metadata utilization.
- Ran `pvesm status` - confirmed both local and local-lvm active, with no storage changes needed.
- Documented command meanings, output fields, alternatives, observed values and storage architecture.
- Uploaded and embedded six node, CPU and storage verification screenshots.

**Documentation:** [System Baseline](03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Baseline.md) · [Storage Verification](03%20-%20Proxmox%20Configuration%20and%20Hardening/Storage-Verification.md)

## December 11, 2026 - Network interface verification

- Ran `ip -br addr` to inspect interface states and addresses.
- Confirmed the wired interface and management bridge are up, wireless is down, and the configured static IPv4 address is assigned to the bridge.
- Confirmed bridge membership and forwarding using `bridge link`.
- Compared persistent settings with live configuration using `cat /etc/network/interfaces` and `ip route`.
- Verified the router DNS and search suffix using `cat /etc/resolv.conf`.
- Tested gateway reachability with `ping -c 4` to the router - 0% loss, 1.347 ms average.
- Tested external IPv4 reachability with `ping -c 4 1.1.1.1` - 0% loss, 17.193 ms average.
- Resolved the Proxmox download hostname using `getent hosts download.proxmox.com` - IPv6 address returned.
- Completed initial network verification without configuration changes, while repository-specific access remains unverified.
- Uploaded and embedded eight redacted network verification command screenshots.

**Documentation:** [Network Verification](03%20-%20Proxmox%20Configuration%20and%20Hardening/Network-Verification.md)

## December 11, 2026 - Package repository troubleshooting and remediation

- Inspected the original failed task: `apt-get update` received an interrupt, although the source of the interrupt was not established.
- Repeated `apt-get update` in the shell: Debian repositories responded, while PVE Enterprise and Ceph Tentacle Enterprise returned HTTP 401 Unauthorized.
- Verified both enterprise sources were enabled without an active subscription.
- Used the Proxmox repository GUI to disable both enterprise entries and add the official PVE no-subscription repository and retained the Debian sources.
- Repeated `apt-get update` - Debian indexes current, PVE index retrieved, 484 kB fetched, no authorization or signature errors displayed.
- Recorded repository choices, authentication behavior, GUI changes and before/after test results. Package upgrades have not yet been performed.
- Uploaded and embedded five repository troubleshooting screenshots.

**Documentation:** [Package Repository Configuration](03%20-%20Proxmox%20Configuration%20and%20Hardening/Package-Repository-Configuration.md)

## December 11, 2026 - System upgrade planning

- Ran `apt-get -s dist-upgrade` to simulate the proposed changes before modifying packages.
- APT proposed 43 upgrades, one newly installed signed Proxmox kernel, zero removals and zero packages not upgraded.
- The visible output includes Debian security updates. Full command completion and actual upgrade remain to be validated.

**Documentation:** [System Updates](03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Updates.md)

## December 11, 2026 - System upgrade and reboot validation

- Confirmed the real `apt-get dist-upgrade` transaction matched the simulation: 43 upgrades, one new kernel, no removals.
- Completed the upgrade with exit status 0. Package audit and dependency checks passed, and no upgradable packages were listed.
- Investigated skipped ESP synchronization. The EFI boot entry confirmed Proxmox first with signed shim. No bootloader repair performed.
- Rebooted into kernel 7.0.14-33-pve with Secure Boot enabled, remote access restored and zero failed systemd units listed.
- Rechecked CPU mitigation status: the unresolved finding remains, and microcode assessment is next.
- Uploaded and embedded ten system update and reboot validation screenshots.

**Documentation:** [System Updates](03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Updates.md)

## December 11, 2026 - CPU vulnerability remediation

- Investigated the persistent Gather Data Sampling (GDS / CVE-2022-40982) finding after package updates.
- Verified the installed Intel microcode package matched the APT candidate and the loaded revision was 0x104, with no visible mitigation-disabling boot parameter.
- Checked running kernel configuration and boot messages and found that GDS mitigation was not enabled by default.
- Added `gather_data_sampling=force` to GRUB kernel parameters and regenerated the boot configuration.
- Rebooted and verified the parameter was active, GDS reported Mitigation: Microcode, AVX/AVX2 remained available and Secure Boot remained enabled.
- Recorded before/after evidence, command explanations, decision rationale and rollback procedure.
- Uploaded and embedded six CPU remediation screenshots.

**Documentation:** [CPU Vulnerability Remediation](03%20-%20Proxmox%20Configuration%20and%20Hardening/CPU-Vulnerability-Remediation.md)

## December 11, 2026 - Time synchronization verification

- Ran `timedatectl`, `chronyc tracking` and `chronyc sources -v`.
- Confirmed correct local time zone, UTC hardware clock, synchronized system clock and active NTP service.
- Chrony reported stratum 2, normal leap status, four reachable sources and approximately 76.19 microseconds fast relative to NTP time.
- Retained the existing configuration because no change was needed. Uploaded and embedded redacted evidence.

**Documentation:** [Time Synchronization](03%20-%20Proxmox%20Configuration%20and%20Hardening/Time-Synchronization.md)

## December 11, 2026 - Access control and TOTP

- Created separate native PVE administrative and auditing accounts and associated groups and retained root in the Linux PAM realm.
- Corrected the administrator group ACL from PVEVMAdmin to PVEAdmin at / with propagation.
- Tested auditor authorization: an attempted administrator removal was denied with HTTP 403 (Realm.AllocateUser), despite the visible GUI button.
- Enrolled and successfully tested TOTP for all three accounts, as reported during login testing.
- Generated recovery keys for root and the administrator, while auditor recovery remains administrator-managed. Recovery-key login has not been tested.
- Planned WebAuthn as the preferred second factor, with TOTP fallback, after establishing hostname resolution and trusted HTTPS.
- Uploaded and embedded nine RBAC and MFA screenshots.

**Documentation:** [Access Control and MFA](03%20-%20Proxmox%20Configuration%20and%20Hardening/Access-Control-and-MFA.md)

## December 11, 2026 - Management hostname resolution

- Ran Windows PowerShell `Resolve-DnsName` against the internal Proxmox hostname and received DNS_ERROR_RCODE_NAME_ERROR.
- Selected a local Windows hosts-file mapping as the initial resolution method to avoid modifying shared router settings. Configured and validated the local mapping and confirmed TCP 8006 was reachable.

## December 11, 2026 - Trusted HTTPS and WebAuthn troubleshooting

- Inspected the existing node certificate and cluster CA using OpenSSL. The node certificate covers the management hostname.
- Exported only the public CA certificate, converted PEM to DER, compared SHA-256 fingerprints, and imported into the Windows current-user trusted root store.
- Resolved certificate conversion file-exists error. Investigated Schannel revocation-check failure with a request-scoped best-effort option, and live OpenSSL certificate and hostname verification passed.
- Chrome reported a secure connection after browser restart. Exact cause of the earlier persistent browser warning was not established.
- Configured WebAuthn relying-party settings and attempted enrollment, but registration did not complete. Windows Hello was unavailable and its PIN recovery redirected to organizational authentication.
- Deferred WebAuthn to avoid disrupting personal workstation access and retained working TOTP and privileged-account recovery keys. No SSH or firewall changes yet.
- Uploaded and embedded eleven TLS and WebAuthn troubleshooting screenshots.

**Documentation:** [Management TLS and WebAuthn](03%20-%20Proxmox%20Configuration%20and%20Hardening/Management-TLS-and-WebAuthn.md)

## December 11, 2026 - SSH baseline assessment

- Ran `systemctl is-active ssh`, `ss -lntp | grep ':22'` and filtered `sshd -T` output.
- SSH active on TCP 22, listening on IPv4 and IPv6 wildcard addresses. Effective configuration reports root login, public-key and password authentication enabled, with keyboard-interactive authentication disabled.
- Plan: establish and test a dedicated client SSH key before disabling password authentication. No SSH configuration changes yet.

## December 11, 2026 - SSH hardening and authentication validation

- Resolved initial SSH key generation failure by creating the missing Windows .ssh directory.
- Generated a dedicated passphrase-protected Ed25519 key pair and appended its public key to the root authorized_keys file without intentionally replacing existing entries.
- Retrieved the server host-key SHA-256 fingerprint and advised comparison before accepting first connection. Separate client fingerprint comparison evidence not supplied.
- Established SSH access and verified key-only authentication before configuration changes.
- Created a dedicated SSH hardening drop-in to disable password and keyboard-interactive authentication and retain root key access.
- Fresh positive key-only login succeeded, while negative password-only login returned Permission denied (publickey).
- Separate syntax/effective configuration/reload capture not supplied. Uploaded and embedded six SSH baseline, troubleshooting and authentication-test screenshots.

**Documentation:** [SSH Hardening](03%20-%20Proxmox%20Configuration%20and%20Hardening/SSH-Hardening.md)

## December 12, 2026 - Host firewall configuration and testing

- Reviewed Datacenter and node firewall options and confirmed no custom rules were configured, as reported during inspection.
- Verified the detected management subnet using pve-firewall localnet and retained DHCP on the management laptop.
- Enabled Datacenter firewall and changed node incoming logging from nolog to info. Retained DROP input, ACCEPT output and existing legacy backend settings.
- Confirmed pve-firewall status returned enabled/running.
- Tested TCP 8006 and 22 from the management laptop. Both succeeded.
- Tested TCP 9999. The connection failed and five matching policy DROP entries confirmed enforcement and logging.
- Analyzed the log fields and retransmission timing. The events were deliberately generated, not an intrusion.
- Captured final node and Datacenter settings. Uploaded nine screenshots and embedded them alongside the relevant configuration steps and test results.
- Retained local key-only SSH access. Public exposure and management subnet isolation remain unverified or pending.

**Documentation:** [Host Firewall Configuration and Testing](03%20-%20Proxmox%20Configuration%20and%20Hardening/Host-Firewall.md)

## December 12, 2026 - Router exposure assessment

- Inspected the shared router without changing its configuration. No manual port forwarding rules were visible, DMZ was disabled and UPnP was enabled.
- No dedicated IPv6 firewall option was visible.
- Ran `ip -6 -br addr` and `ip -6 route` on Proxmox. Confirmed the redacted bridge address had a fe80 link-local prefix, with no global IPv6 address or default IPv6 route observed.
- Retained local SSH access and recorded the limits of the assessment. Active UPnP mappings and external reachability were not independently tested.

**Documentation:** [Router Exposure Assessment](03%20-%20Proxmox%20Configuration%20and%20Hardening/Router-Exposure-Assessment.md)

## December 12, 2026 - Infrastructure notifications

- Inspected the built-in Sendmail target and default matcher. The test email was not received despite the configured recipient.
- Configured an authenticated Gmail SMTP target using a dedicated app password and TLS on TCP 465.
- Received the SMTP target test message in the Gmail inbox.
- Modified default-matcher to select gmail-alerts rather than mail-to-root. Retained Always match, kept the matcher enabled and updated its comment.
- Verified the saved notification configuration. Real infrastructure event delivery remains pending until a guest backup can be tested.
- Uploaded and embedded five selected notification screenshots alongside the relevant steps. The router review is documented in text without redundant images.

**Documentation:** [Infrastructure Notifications](03%20-%20Proxmox%20Configuration%20and%20Hardening/Infrastructure-Notifications.md)

## December 12, 2026 - Final host security review

- Refreshed package indexes and upgraded libunbound8 from 1.26.2-0+deb13u1 to 1.26.3-0+deb13u1. No remaining updates were listed in the later check.
- Verified running kernel, zero failed units, Secure Boot, GDS mitigation and synchronized time.
- Verified effective SSH key-only settings and active firewall status. Reviewed listening services and tested TCP 111 and 3128 from the laptop.
- TCP 111 was unreachable and TCP 3128 was reachable. UDP and external exposure remain unverified. TOTP login worked for all three accounts as reported.
- Checked host backup prerequisites, but deferred archive creation and transfer at the operator's request. No backup was created.

**Documentation:** [Final Host Security Review](03%20-%20Proxmox%20Configuration%20and%20Hardening/Final-Host-Security-Review.md)

## Current status

Proxmox is installed. Static address exclusion and management network connectivity have been verified. Remote web authentication has succeeded. Node Summary, CPU and storage verification are complete. Initial network checks are complete. Repository authorization errors resolved and package index refresh passed. System upgrades and reboot validation passed. GDS mitigation validated. Time synchronization verified. Group-based access control and TOTP implemented, trusted HTTPS was verified, WebAuthn was deferred, and SSH key-only access and password rejection were verified. Host firewall is enabled with default incoming DROP enforcement and logging verified. Read-only router and IPv6 assessment completed. Independent external reachability verification and narrower management restrictions remain pending. Gmail SMTP test delivery verified and notification matcher saved. Actual event-based delivery remains pending. Initial host security review complete. Host configuration backup deferred and not performed. Network architecture and isolation is next.

Future work will be added chronologically as it is completed, including configuration, validation results, errors and their resolutions, and links to supporting evidence.
