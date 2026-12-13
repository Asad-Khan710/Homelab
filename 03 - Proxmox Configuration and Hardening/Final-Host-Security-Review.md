# Final Host Security Review

**Date:** December 12, 2026  
**Status:** Initial host hardening and final review complete. Host configuration backup deferred by choice, not completed.

## 1. Patch management

The package indexes were refreshed using `apt-get update && apt list --upgradable`. All four configured repositories responded successfully. One additional security update was available for libunbound8, a DNS resolution and DNSSEC validation library.

```bash
apt-get install --only-upgrade libunbound8
apt list --upgradable
```

The --only-upgrade option restricts the requested installation to an existing package. The transaction upgraded libunbound8 from 1.26.2-0+deb13u1 to 1.26.3-0+deb13u1 with no removals or newly installed packages. The later combined check listed no remaining upgrades. This illustrates ongoing patch management rather than a permanent assurance that the host is fully patched.

## 2. System health and configuration persistence

```bash
pveversion
uname -r
uptime
systemctl --failed
mokutil --sb-state
cat /sys/devices/system/cpu/vulnerabilities/gather_data_sampling
timedatectl
```

| Check | Observed result |
| --- | --- |
| Proxmox version | 9.3.1 |
| Running kernel | 7.0.14-33-pve |
| Load averages | 0.09, 0.10, 0.09 |
| Failed systemd units | 0 |
| Secure Boot | Enabled |
| GDS mitigation | Mitigation: Microcode |
| Clock synchronized | Yes |
| NTP service | Active |
| RTC | UTC |

pveversion reports the installed Proxmox version, uname -r displays the kernel release, and uptime reports elapsed uptime and load averages. systemctl --failed lists failed service-manager units. mokutil --sb-state reports Secure Boot status, while the CPU vulnerability file reports the kernel's GDS mitigation assessment. timedatectl reports clock and time synchronization settings. The results confirm that the boot-related mitigation and core system settings remain active after the earlier shutdown and startup.

## 3. Network service and security review

```bash
apt list --upgradable
systemctl is-active ssh
sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) '
pve-firewall status
ss -lntup
```

SSH was active, with effective root login set to without-password (equivalent to prohibit-password), public-key authentication enabled and password and keyboard-interactive authentication disabled. The firewall reported enabled/running. These observations establish the current configuration, not a separate post-firewall reboot test.

ss is the Linux socket statistics utility. The flags -l, -n, -t, -u and -p show listening sockets with numeric addresses, TCP and UDP protocols and process information.

| Port | Service | Binding observed |
| --- | --- | --- |
| TCP 22 | SSH | Wildcard IPv4 and IPv6 |
| TCP 25 | Postfix | Loopback only |
| TCP 85 | Internal Proxmox API | IPv4 loopback only |
| TCP/UDP 111 | rpcbind | Wildcard IPv4 and IPv6 |
| UDP 323 | Chrony control | Loopback only |
| TCP 3128 | SPICE proxy | Wildcard |
| TCP 8006 | Proxmox web API and GUI | Wildcard |

A wildcard listener is not necessarily reachable through the firewall. Loopback listeners are local to the host.

From Windows PowerShell:

```powershell
Test-NetConnection <management-hostname> -Port 111
Test-NetConnection <management-hostname> -Port 3128
```

TCP 111 was unreachable from the management laptop, while TCP 3128 was reachable. UDP 111 and external reachability were not independently tested. RPCBind was retained pending future dependency review, and SPICE was retained for possible graphical guest console access. No services were removed. The operator also reported successful TOTP authentication for all three Proxmox accounts.

## 4. Backup decision and remaining work

The host backup prerequisites were checked with:

```bash
command -v tar gpg python3
df -h /root
ls -lh /var/lib/pve-cluster/config.db
findmnt /etc/pve
```

All three utilities were present, approximately 84 GiB was available on the root filesystem, the configuration database existed at 40 KiB, and /etc/pve was mounted using FUSE. No backup archive was created or transferred. The operator elected to defer backup in order to prioritize learning and network deployment. Hardware diagnostics and SSD health are point-in-time observations and do not guarantee future reliability.

The intended future backup should preserve the Proxmox configuration database and relevant host settings, use encryption and an independent storage destination, verify integrity and include a restoration test. Secrets and backup archives must not be published in GitHub.

Remaining items include host configuration backup, WebAuthn, an actual infrastructure event notification test, dedicated management network isolation, and independent external reachability verification. The initial hardening phase is closed with these items explicitly outstanding.

## 5. Next phase

Design virtual networks and a dedicated lab firewall without changing the household router or exposing vulnerable guests to the existing LAN. The network design and deployments will be recorded in the next numbered phase.

The results above are based on the supplied terminal captures and reported TOTP testing. Additional screenshots have not been uploaded for this checkpoint.
