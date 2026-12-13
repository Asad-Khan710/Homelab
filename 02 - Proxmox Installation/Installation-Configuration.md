# Proxmox VE - Installation Configuration

**Date:** December 10, 2026  
**Status:** Installation completed and first console boot observed. ICMP, TCP management connectivity and remote web login were verified, with further validation pending.

## 1. Installation method and firmware

I chose Proxmox VE as a dedicated bare-metal hypervisor rather than running the lab inside Windows. This allows the machine to dedicate its resources to virtual machines and containers, with centralized web management, virtual networking and storage.

| Option | Decision and rationale |
| --- | --- |
| UEFI boot | Retained because it is a modern firmware boot method compatible with the installer. |
| Legacy boot | Not selected, as it is unnecessary for this UEFI-capable hardware. |
| Secure Boot | Left enabled because the installer booted successfully without weakening the firmware boot policy. |
| F12 one-time boot | Used to select the USB without needing a permanent boot-priority change. |
| Graphical installer | Selected for straightforward configuration and visual review. |
| Terminal UI / serial console | Not required for a directly attached monitor and keyboard, but useful for troubleshooting or headless deployments. |

See [Installation Media](Installation-Media.md) and [BIOS Configuration](../01%20-%20Hardware%20and%20Planning/BIOS-Configuration.md) for earlier preparation.

## 2. Storage configuration

The internal Samsung 512 GB NVMe SSD was detected as `/dev/nvme0n1` (476.94 GiB). The following options were entered and reviewed before installation.

| Setting | Selected value | Reason |
| --- | --- | --- |
| Filesystem | ext4 | Familiar Linux filesystem, with standard LVM-thin guest storage with a straightforward single-disk layout. |
| hdsize | 476 GB | Use almost all available disk space. |
| swapsize | 8 GB | Provide a fallback for memory pressure, although swap does not replace adequate RAM. |
| maxroot | 96 GB | Cap the host root volume while leaving space for the OS, logs, ISO images and templates. |
| minfree | 16 GB | Keep unallocated LVM volume-group capacity for later adjustments. |
| maxvz | Automatic | Allow the installer to use the remaining available capacity for the guest data volume. |

### Filesystem alternatives

| Option considered | Why it was not selected |
| --- | --- |
| XFS | Also compatible with LVM and a reasonable choice for large-file or parallel workloads. No workload-specific need justified choosing it over ext4 here. |
| ZFS on one drive | Offers checksumming, compression and snapshots but adds storage-management complexity and memory overhead, and a single drive cannot provide disk-failure redundancy. |
| ZFS RAID1 / RAID10 / RAIDZ | Redundant layouts require multiple drives, but this node has only one SSD. |
| Btrfs | Provides copy-on-write, checksums and snapshots, but it was deferred to a future storage-focused experiment to keep the first deployment simple. |
| RAID0 | No disk-failure redundancy, and striping across drives is not useful for this single-drive system. |

![Selected storage allocation](screenshots/10-storage-allocation.webp)

*ext4 and LVM allocation settings entered.*

The installed layout was subsequently verified in [Storage Verification](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Storage-Verification.md), including actual capacity and the storage diagram. LVM-thin supports snapshots and thin provisioning, but neither snapshots nor local backups protect against failure of the same SSD.

## 3. Regional and administrative settings

| Setting | Decision |
| --- | --- |
| Region and time zone | Selected the local region and time zone for readable event timestamps and scheduled tasks. |
| Keyboard | U.S. English (en-us). |
| Administrator | Configured the initial root account through the installer. |
| Notifications | Dedicated homelab mailbox, separate from personal email. |

Time synchronization will be validated after installation to support reliable event correlation and scheduled jobs. A dedicated mailbox centralizes operational alerts. Email delivery, separate administrator identities, role-based access and multi-factor authentication will be configured and tested in the hardening phase. The initial root account is not intended for routine use after that phase.

## 4. Management network

| Setting | Selected approach | Reason |
| --- | --- | --- |
| Interface | Wired Intel NIC (nic0 / e1000e) | Reliable management connection without dependence on Wi-Fi. |
| Hostname | Numbered node naming (pve01) under an internal home.arpa namespace | Consistent identification as additional nodes are added. |
| IPv4 | Static address on the existing management LAN | Predictable web and SSH access and avoids unexpected address changes. |
| Prefix | /24 | Matches the selected management subnet. |
| Gateway | Existing home router | Provides outbound connectivity for updates. |
| DNS | Existing router resolver | Simple initial name resolution, with internal DNS to be configured later. |

A static address was selected outside the DHCP allocation range, subsequently confirmed in the router's DHCP settings. The router owner reported no manually configured devices. Subsequent ICMP and TCP tests passed. A router client list alone cannot prove an address is unused.

DHCP-only addressing was not selected because a stable management endpoint is useful for administration and future clustering. A separate management VLAN or physical network would offer stronger separation, but was deferred until the lab network architecture is configured. Wi-Fi was not selected for the host management link.

### Router-side address management

Proxmox uses a manually configured static address outside the reported DHCP pool. A DHCP reservation is a router-side mapping for DHCP clients, not a requirement for a statically configured host. The router's DHCP settings confirmed that DHCP is enabled, the subnet uses a /24 prefix, and the dynamic pool contains 245 addresses with a three-day lease. The server's static management address is outside this pool. No change to the DHCP range is necessary. The lease table was reviewed because it displays connected devices and their identifiers. No reservation was required because the static address was already outside the dynamic pool. No router settings were changed, and other household device details were not collected.

![Management network configuration](screenshots/13-management-network.webp)

*Management interface and settings, with identifying network values redacted.*

### Intended network design

```mermaid
flowchart TD
    INTERNET["Internet"] --> ROUTER["Home router / existing LAN"]
    ROUTER --> ASUS["ASUS management laptop"]
    ROUTER --> PVE["Proxmox node - wired management"]
    ASUS -. "HTTPS 8006" .-> PVE
    PVE -. "Planned internal bridge" .-> FW["Virtual firewall - planned"]
    FW -.-> LAB["Isolated lab networks - planned"]
```

Initially the host management interface is on the home LAN. This does not isolate guests by itself. Before deploying intentionally vulnerable systems, I will implement separate internal bridges and firewall policies, deny unintended access to personal devices and test isolation. No internet port forwarding to the management interface is planned.

Public documentation omits actual IP addresses, MAC addresses, private hostname details, email addresses and credentials.

## 5. Installation summary

The final installer summary confirmed ext4, the NVMe target, regional settings, administrator email, management interface and node name. Automatic reboot after successful installation was selected. This option reduces manual intervention, but the USB must be removed after installation finishes so the host can boot from its internal disk.

The installation replaced the existing Windows installation on the selected SSD. The installed system subsequently reached the Proxmox console login prompt. Repartitioning is not equivalent to a verified secure erase.

![Installer configuration summary](screenshots/14-installation-summary.webp)

*Final installer summary with sensitive details omitted.*

## 6. First boot

The installed Proxmox system displayed the welcome banner and node login prompt, along with the HTTPS management URL. This confirms the local console is available after installation. Remote web access was subsequently verified, and boot with the installer USB removed will be validated separately.

![First Proxmox console boot](screenshots/15-proxmox-first-boot.webp)

*First console boot, with management URL redacted.*

## 7. Management connectivity

Initial ICMP and TCP tests failed because the Ethernet cable was disconnected. Connecting the server to the router LAN restored reachability, and ICMP replies and TCP port 8006 passed. See [Management Network Troubleshooting](Network-Troubleshooting.md) for the full incident record. Subsequent browser access and Linux PAM authentication both succeeded.

## 8. First remote web login

I accessed the HTTPS management endpoint from my laptop and signed in using the initial root account with Linux PAM authentication. The dashboard showed Proxmox VE 9.3.1, an online node and both local and local-lvm storage. At the time of capture, CPU usage was 0.2%, memory usage 11.4%, local storage usage 4.5% and local-lvm usage 0%. These are point-in-time observations, not performance benchmarks.

The browser displayed an untrusted certificate indication. These initial findings were later addressed in [Management TLS and WebAuthn](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Management-TLS-and-WebAuthn.md), [Access Control and MFA](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Access-Control-and-MFA.md) and [Package Repository Configuration](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Package-Repository-Configuration.md).

![First authenticated Proxmox dashboard](screenshots/21-proxmox-first-dashboard.webp)

*Successful remote authentication and initial dashboard.*

## 9. Installation baseline

The Datacenter Summary confirmed one standalone online node with eight logical CPUs, 15.40 GiB host-visible memory and 441.83 GiB aggregate configured storage. No virtual machines or containers have been created. The exact CPU model, physical core count, kernel version and individual LVM allocations will be checked from the node Summary and shell during the next phase.

See [Phase 1 Checkpoint](Phase-1-Checkpoint.md) for the installation handoff and [Storage Verification](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Storage-Verification.md) for actual allocations.

## References

- [Proxmox VE installation documentation](https://pve.proxmox.com/pve-docs/chapter-pve-installation.html)
- [Proxmox VE storage documentation](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
- [RFC 8375 - home.arpa](https://www.rfc-editor.org/rfc/rfc8375.html)
