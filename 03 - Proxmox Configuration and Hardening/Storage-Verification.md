# Storage Verification

**Date:** December 11, 2026  
**Status:** Initial Linux, LVM and Proxmox storage checks passed. No configuration changes made.

## Objective

Validate the physical SSD layout, reserved LVM capacity, thin-pool utilization and storage recognition by Proxmox before deploying guests. Compare actual allocations with the [installation configuration](../02%20-%20Proxmox%20Installation/Installation-Configuration.md).

All commands below were executed in the Proxmox node shell. They are reporting commands, not disk modification commands.

## 1. Physical disk and partition layout

```bash
lsblk
```

**Name:** List block devices.  
**Purpose:** Display block devices, partitions, device-mapper volumes and mount points in a tree.  
**Arguments:** None, using default columns and tree output.  
**Impact:** Read-only.  
**Reason:** Confirm the disk layout produced by the installer.

| Output column | Meaning |
| --- | --- |
| NAME | Kernel block-device name |
| MAJ:MIN | Major and minor device numbers |
| RM | Removable-device indicator |
| SIZE | Reported device capacity |
| RO | Read-only indicator |
| TYPE | Disk, partition or mapped volume type |
| MOUNTPOINTS | Filesystem mount locations or swap marker |

| Device | Observed size | Interpretation |
| --- | --- | --- |
| nvme0n1 | 476.9 GiB | Physical 512 GB NVMe SSD |
| nvme0n1p1 | 1007 KiB | Small installer boot partition, with the exact partition type not verified by default lsblk output |
| nvme0n1p2 | 1 GiB | Mounted at /boot/efi |
| nvme0n1p3 | 475 GiB | Parent partition for the LVM volumes |
| pve-swap | 8 GiB | Active swap mapping |
| pve-root | 96 GiB | Root filesystem mounted at / |
| pve-data_tmeta | 3.5 GiB | Thin-pool metadata device |
| pve-data_tdata | 347.9 GiB | Thin-pool data device |
| pve-data | 347.9 GiB | Logical thin pool, not an additional physical allocation |

**Result:** The current disk layout contains the Proxmox boot and LVM volumes, with no separate Windows installation visible. This is not proof of secure erasure. The thin-pool mapping appears under both data and metadata devices because of its dependencies, so it must not be counted twice.

**Alternative:** `lsblk -f` can show filesystem types and identifiers, while `findmnt` shows mounted filesystems. These alternatives were not executed in this check.

![Block device layout](screenshots/03-lsblk.webp)

*Output of `lsblk`.*

## 2. LVM volume group

```bash
vgs
```

**Name:** LVM volume group reporting command.  
**Purpose:** Summarize volume groups, sizes, free extents and volume counts.  
**Arguments:** None.  
**Impact:** Read-only.  
**Reason:** Verify that the 16 GiB minfree setting from the installer was honored.

| Field | Observed value | Meaning |
| --- | --- | --- |
| VG | pve | Volume group name |
| #PV | 1 | Number of physical volumes |
| #LV | 3 | Number of visible logical volumes |
| #SN | 0 | Snapshot count reported by vgs |
| Attr | wz--n- | Writable, resizable, not exported, not partial, normal allocation policy, no shared/cluster flag |
| VSize | <475.00 GiB | Total VG capacity |
| VFree | 16.00 GiB | Unallocated capacity |

**Result:** The intended 16 GiB reservation is present. Keeping unused extents makes later LVM expansion possible, but this is not a backup.

**Alternative:** `vgdisplay` provides a detailed volume group report. It was not executed.

## 3. Logical volumes and thin provisioning

```bash
lvs
```

**Name:** LVM logical volume reporting command.  
**Purpose:** Report logical volume sizes, attributes and thin-pool utilization.  
**Arguments:** None.  
**Impact:** Read-only.  
**Reason:** Verify root, swap and thin-pool configuration and establish a utilization baseline.

| LV | VG | Attr | LSize | Data% | Meta% |
| --- | --- | --- | --- | --- | --- |
| data | pve | twi-a-tz-- | <347.90 GiB | 0.00 | 0.49 |
| root | pve | -wi-ao---- | 96.00 GiB | - | - |
| swap | pve | -wi-ao---- | 8.00 GiB | - | - |

| Field | Meaning |
| --- | --- |
| LV / VG | Logical volume and its volume group |
| Attr | Encoded type, permissions, allocation, activity and other flags |
| LSize | Logical volume size |
| Pool / Origin | Associated pool or snapshot origin |
| Data% | Thin-pool data utilization |
| Meta% | Thin-pool metadata utilization |
| Move / Log | Migration or mirror log details where applicable |
| Cpy%Sync / Convert | Copy, synchronization or conversion progress where applicable |

**Result:** The intended 96 GiB root and 8 GiB swap are present. The thin pool is active, with 0.00% data usage and 0.49% metadata usage. The metadata stores block mappings and requires monitoring independently from data capacity. No capacity concern was observed at capture, although this is not a disk integrity test.

**Alternative:** `lvdisplay` reports detailed LV information, while `lvs -a` includes internal volumes. These were not executed.

![Logical volume utilization](screenshots/05-lvs.webp)

*Output of `lvs`, including thin-pool data and metadata utilization.*

## 4. Proxmox storage status

```bash
pvesm status
```

**Name:** Proxmox VE Storage Manager (`pvesm`).  
**Argument:** `status` displays storage availability and utilization.  
**Purpose:** Confirm configured storage is available at the hypervisor layer.  
**Impact:** Read-only.  
**Reason:** Linux and LVM device existence alone do not establish that Proxmox recognizes the storage.

| Storage | Total | Used | Available |
| --- | ---: | ---: | ---: |
| local | 93.93 GiB | 4.22 GiB | 84.90 GiB |
| local-lvm | 347.90 GiB | 0 GiB | 347.90 GiB |

Both pools reported active. KiB values are converted to GiB by dividing by 1,048,576. The directory filesystem's available space is less than total minus used because filesystem accounting can reserve space or exclude it from ordinary availability, but the exact cause has not been separately checked. The 96 GiB root LV and 93.93 GiB reported filesystem capacity describe different layers.

**Result:** Both storage pools are active. Directory storage is intended for ISO images, templates and backup files, while LVM-thin is intended for guest disks. Exact enabled content types will be verified separately. The same physical SSD backs both pools, so neither pool provides physical redundancy.

**Alternative:** Datacenter Storage and node storage Summary views provide GUI verification. They do not replace the lower-layer LVM checks.

![Proxmox storage status](screenshots/06-pvesm-status.webp)

*Output of `pvesm status`, confirming both storage pools are active.*

## Verified storage architecture

```mermaid
flowchart TD
    SSD["Samsung NVMe - 476.9 GiB"] --> BOOT["Boot partitions"]
    SSD --> PV["LVM partition - 475 GiB"]
    PV --> VG["pve volume group - under 475 GiB"]
    VG --> ROOT["root LV - 96 GiB"]
    VG --> SWAP["swap LV - 8 GiB"]
    VG --> DATA["Thin-pool data - 347.9 GiB"]
    VG --> META["Thin-pool metadata - 3.5 GiB"]
    VG --> FREE["Unallocated VG space - 16 GiB"]
    ROOT --> LOCAL["local - dir - 93.93 GiB"]
    DATA --> THIN["local-lvm - 347.90 GiB"]
    META --> THIN
```

The diagram omits internal metadata spare and other overhead. Values are rounded.

## Configuration decisions and validation

- ext4 with LVM-thin was selected for a straightforward single-drive setup. ZFS redundancy was not possible with one drive and would add complexity for this initial deployment.
- Reserved VG space matches the installation target. No resizing is necessary at this stage.
- Thin provisioning allocates data blocks as needed and supports snapshots, but overprovisioning can exhaust the pool. Monitor both data and metadata utilization.
- A snapshot or backup on the same SSD is not protection against drive failure. Separate backup storage and restore testing are future tasks.

## References

- Local Linux manual pages: `man lsblk`, `man vgs`, `man lvs`.
- [Proxmox VE Storage Manager documentation](https://pve.proxmox.com/pve-docs/pvesm.1.html).
