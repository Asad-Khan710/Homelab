# BIOS Configuration - Dell OptiPlex 7070 Micro

**Date:** December 9, 2026  
**Phase:** Hardware preparation / pre-installation  
**Status:** Settings photographed and Windows startup recovery encountered after restart. Proxmox installer boot verified on December 10, 2026.

## Objective

Before installing Proxmox VE, I reviewed the BIOS settings on my Dell OptiPlex 7070 Micro. The main purpose was to make sure hardware virtualization was enabled, the storage controller was configured appropriately, and the server could support remote management while keeping unnecessary features to a minimum.

## Accessing the BIOS

I restarted the OptiPlex and entered the BIOS using **F2** during startup. I reviewed the virtualization, security, power management, networking and storage settings. The following table records the values visible in my BIOS photos, but it does not imply that every value was changed from its original setting.

## Configuration summary

| Setting | Observed value | Why it matters |
| --- | --- | --- |
| VT-d | Enabled | Supports IOMMU device assignment. Passthrough remains untested. |
| VT-x | Enabled | Hardware-assisted CPU virtualization for KVM. |
| Block Sleep | Enabled | Prevents supported sleep modes from interrupting services. |
| Wake on LAN/WLAN | LAN Only | Supports wired remote startup, not yet tested. |
| Deep Sleep Control | Disabled | Retains remote wake capability at the expense of standby power. |
| AC Recovery | Last Power State | Returns to previous power state after AC loss. |
| Intel SGX | Disabled | Not required by planned workloads. |
| TPM 2.0 | Enabled, TPM On checked | Retains platform security capabilities. TPM Clear was not selected. |
| Secure Boot | Enabled | Verifies firmware boot signatures. |
| Integrated NIC | Enabled, UEFI Network Stack enabled | Changed from Enabled w/PXE to Enabled. |
| SATA Operation | AHCI | Uses AHCI rather than firmware RAID mode. |

## Key firmware evidence

![VT for Direct I/O (VT-d) BIOS setting: Enabled](screenshots/01-vt-d.webp)

*Figure 1: VT for Direct I/O (VT-d) - Enabled.*

![Intel Virtualization Technology (VT-x) BIOS setting: Enabled](screenshots/02-vt-x.webp)

*Figure 2: Intel Virtualization Technology (VT-x) - Enabled.*

![Wake on LAN/WLAN BIOS setting: LAN Only](screenshots/04-wake-on-lan.webp)

*Figure 4: Wake on LAN/WLAN - LAN Only.*

![AC Recovery BIOS setting: Last Power State](screenshots/06-ac-recovery.webp)

*Figure 6: AC Recovery - Last Power State.*

![TPM 2.0 Security BIOS setting: Enabled, with TPM On checked](screenshots/08-tpm-security.webp)

*Figure 8: TPM 2.0 Security - Enabled, with TPM On checked.*

![Secure Boot BIOS setting: Enabled](screenshots/09-secure-boot.webp)

*Figure 9: Secure Boot - Enabled.*

## Validation and next steps

Dell hardware diagnostics passed according to my initial testing. UEFI USB boot with Secure Boot enabled was confirmed, followed by installation and the first local Proxmox console boot. Runtime CPU and Secure Boot verification is recorded in [Host System Baseline](../03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Baseline.md).

## Troubleshooting: Windows startup recovery

After configuring the BIOS and restarting the OptiPlex, the existing Windows installation entered automatic recovery and reported that the device could not be repaired. The recovery screen also reported that it could not connect to the network and referenced the log file `C:\WINDOWS\System32\Logfiles\Srt\SrtTrail.txt`.

A possible cause is a mismatch between the AHCI storage controller setting and the storage driver configuration of the existing Windows installation, if Windows was originally installed in RAID mode. The previous storage mode has not been confirmed, so this remains a suspected cause rather than a verified diagnosis. Dell hardware diagnostics had previously passed.

Because Windows was being replaced, I retained AHCI and proceeded with the planned Proxmox installation. Windows repair was not required.

![Windows startup recovery screen after BIOS configuration](screenshots/12-windows-startup-recovery.webp)

*Figure 12: Windows automatic recovery reported that the device could not be repaired and referenced SrtTrail.txt. Cropped from the original photograph.*

**Status:** Windows recovery remains unresolved, but Proxmox installer USB boot passed. Proxmox installation completed and local console boot observed.
