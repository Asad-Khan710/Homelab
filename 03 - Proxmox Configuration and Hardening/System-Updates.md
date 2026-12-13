# System Updates

**Date:** December 11, 2026  
**Status:** System upgrade completed and new kernel boot verified. Subsequent GDS mitigation validated separately.

## Objective

Apply current Debian and Proxmox updates after fixing repository authorization, with a recorded pre-change baseline and post-change validation. See [Package Repository Configuration](Package-Repository-Configuration.md).

## 1. Simulate the upgrade

```bash
apt-get -s dist-upgrade
```

**Name:** Advanced Package Tool command-line utility (apt-get).  
**Arguments:** `-s` simulates operations without installing, configuring or removing packages. `dist-upgrade` resolves upgrades including dependency changes that may require new packages or removals. It is not by itself a distribution release migration.  
**Purpose:** Review the proposed transaction before permitting package changes.  
**Impact:** Simulation, with no package changes.  
**Reason:** Detect unintended removals, dependency conflicts and kernel changes. Proxmox documents apt-get dist-upgrade for routine system updates, and simulation provides an additional review step. Ordinary apt-get upgrade is more restrictive about dependency changes.

| Simulation summary | Observed |
| --- | ---: |
| Upgraded | 43 |
| Newly installed | 1 |
| To remove | 0 |
| Not upgraded | 0 |

New package: `proxmox-kernel-7.0.14-33-pve-signed`. Previously running kernel: `7.0.14-30-pve`. The visible package list includes libc6, libc-bin, OpenSSL, libssl3t64, pve-firmware, Proxmox access-control and cluster libraries, container services and backup tools. The visible libc6 and libc-bin transactions show Debian Security as the source. Not every upgrade is necessarily a security fix.

`Inst` describes a simulated package installation or upgrade and `Conf` describes simulated configuration. No removal is proposed in the displayed summary. The screenshot ends partway through the detailed transaction list, so full completion is not visible.

![Simulated package upgrade](screenshots/20-dist-upgrade-simulation.webp)

*Simulated package upgrade.*

## 2. Review and perform upgrade

```bash
apt-get dist-upgrade
```

The real transaction matched the simulation: 43 upgrades, one new signed kernel package, no removals and no packages held back. APT reported 437 MB download and 1,044 MB additional disk usage. The transaction was confirmed interactively, without the automatic `-y` flag. No guests were running. Stable power, console access and a protected configuration recovery copy were advised, although the recovery copy was not independently verified.

The final output showed package configuration, trigger processing and generation of `/boot/initrd.img-7.0.14-33-pve`. The full installation log was not captured, so the exit status and follow-up checks were used to validate the result.

![Upgrade completion and kernel boot image generation](screenshots/22-dist-upgrade-completion.webp)

*Upgrade completion and kernel boot image generation.*

## 3. Package integrity checks

| Command | Name, arguments and purpose | Observed result |
| --- | --- | --- |
| `echo $?` | Shell echo builtin, where $? expands to the preceding command's exit status | 0, assuming no intervening command |
| `dpkg --audit` | Debian package management utility, where audit checks incomplete installations and inconsistent package states | No output |
| `apt-get check` | Advanced Package Tool, where check verifies package dependencies | No errors displayed |
| `apt list --upgradable` | Advanced Package Tool, where list filters to packages with available upgrades | No packages listed in current indexes |

These checks do not install or remove packages. Together they provide evidence of a successful package transaction, not a comprehensive security audit.

## 4. Bootloader observation

The kernel hook reported that /etc/kernel/proxmox-boot-uuids was absent and skipped ESP synchronization. `proxmox-boot-tool status` (Proxmox Boot Tool, status report) confirmed the absent file. This does not by itself establish a bootloader fault.

`efibootmgr -v` was attempted but the capture was incomplete, while `efibootmgr` (EFI Boot Manager, default boot-entry report) showed BootCurrent 0002, BootOrder 0002,0000 and the Proxmox signed shim path. The Windows Boot Manager entry remains in firmware but does not establish that Windows is still installed. No EFI entry or bootloader configuration was modified. Device identifiers are redacted in the public evidence.

![EFI boot entry verification, identifiers redacted](screenshots/28-efi-boot-entries.webp)

*EFI boot entry verification, identifiers redacted.*

## 5. Reboot and validate

`reboot` requests a system restart, so the management connection temporarily disconnects. The host successfully returned online and remote shell access was restored.

| Command | Name / argument and purpose | Observed result |
| --- | --- | --- |
| `uname -r` | Unix name utility, where -r reports running kernel release | 7.0.14-33-pve |
| `pveversion` | Proxmox VE version report | pve-manager 9.3.1, running kernel 7.0.14-33-pve |
| `mokutil --sb-state` | Machine Owner Key utility, which reports Secure Boot state | SecureBoot enabled |
| `systemctl --failed` | systemd service manager, which filters failed units | 0 loaded units listed |
| CPU vulnerability sysfs check using `cat` | Read kernel-reported mitigation status for the previously identified finding | Still vulnerable at this checkpoint but subsequently mitigated (see linked report) |

These are read-only checks. The system upgrade and new kernel activation passed, but the CPU finding required separate microcode assessment and was subsequently mitigated. See [CPU Vulnerability Remediation](CPU-Vulnerability-Remediation.md). Do not confuse updated software with verified mitigation of hardware vulnerabilities.

![Updated kernel, Secure Boot and service status, unresolved finding omitted](screenshots/29-post-reboot-validation.webp)

*Updated kernel, Secure Boot and service status, unresolved finding omitted.*

## References

- [Proxmox VE administration guide - system software updates](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#sysadmin_system_software_updates)
- Local manual: `man apt-get`.
