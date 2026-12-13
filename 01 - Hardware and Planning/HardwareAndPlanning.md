# Hardware Selection and Validation

## Overview

I am building a dedicated cybersecurity and IT infrastructure homelab to gain hands-on experience with virtualization, system administration, networking and security monitoring. I chose a compact enterprise desktop because I wanted a dedicated system that could be upgraded and eventually joined to a multi-node cluster.

## Hardware

| Component | Specification |
|---|---|
| System | Dell OptiPlex 7070 Micro |
| Processor | Intel Core i7-9700T |
| Memory | 16 GB DDR4 |
| Storage | Samsung MZALQ512HBLU-00BL2 NVMe SSD, 512 GB (476.94 GiB) |
| Hypervisor | Proxmox VE 9.3.1 |
| Future memory upgrade | 32 GB if needed |

## Physical connectivity

The front panel has a USB-C port, a USB-A port and two audio jacks. The rear panel has one RJ45 Ethernet port, four USB-A ports, two DisplayPort outputs, an antenna connector and a DC power input. Wired Ethernet will be used for Proxmox management, while a rear USB-A port and DisplayPort output can be used for initial installation.

<table>
  <tr>
    <td align="center"><img src="screenshots/13-optiplex-7070-front.webp" alt="Dell OptiPlex 7070 Micro front panel" height="480"></td>
    <td align="center"><img src="screenshots/14-optiplex-7070-rear.webp" alt="Dell OptiPlex 7070 Micro rear panel" height="480"></td>
  </tr>
  <tr>
    <td align="center">Front panel</td>
    <td align="center">Rear panel</td>
  </tr>
</table>

## Hardware validation

Before replacing the existing Windows installation, I performed hardware checks and ran Dell's built-in diagnostics. All diagnostics passed. I also checked the SSD using CrystalDiskInfo and recorded 92% health.

## Design considerations

I plan to start with 16 GB of memory and upgrade only when resource usage requires it. The lab will use wired Ethernet for management. Intentionally vulnerable systems will be isolated from my personal network before security testing begins. In the future, I plan to add nodes to explore clustering, migration and infrastructure resilience.

See [BIOS Configuration](BIOS-Configuration.md) for firmware settings and troubleshooting.
