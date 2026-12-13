# Phase 1 - Installation baseline and handoff

**Date:** December 10, 2026  
**Status:** Historical checkpoint as of December 10. Installation and remote access passed. Subsequent hardening is recorded separately.

## Completed

- Validated hardware and prepared UEFI firmware with Secure Boot enabled.
- Verified the installation ISO with SHA-256 and created USB installation media in DD mode.
- Installed Proxmox VE with ext4 and LVM-thin storage on the dedicated NVMe SSD, replacing Windows.
- Configured a static management address outside the router's dynamic DHCP pool.
- Resolved a disconnected Ethernet link and verified ICMP, TCP port 8006 and remote web authentication.

## Initial Datacenter Summary

| Metric | Observed value |
| --- | --- |
| Proxmox version | 9.3.1 |
| Node health | Standalone node, online |
| Nodes | 1 online, 0 offline |
| Logical CPUs | 8 |
| CPU utilization | 0% (rounded display) |
| Memory | 1.77 GiB used / 15.40 GiB total (12% displayed) |
| Aggregate configured storage | 4.22 GiB used / 441.83 GiB total (1% displayed) |
| Virtual machines | 0 running, 0 stopped |
| LXC containers | 0 running, 0 stopped |
| Subscription | None |
| Uptime | 11 minutes, 7 seconds at capture |

These are initial dashboard observations, not performance benchmarks. The Datacenter Summary does not establish the exact processor model, physical core count, kernel version or actual individual storage pool sizes. See [Host System Baseline](../03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Baseline.md) and [Storage Verification](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Storage-Verification.md) for subsequent checks.

## Documentation

- [Installation media](Installation-Media.md)
- [Installation configuration and decisions](Installation-Configuration.md)
- [Network troubleshooting](Network-Troubleshooting.md)
