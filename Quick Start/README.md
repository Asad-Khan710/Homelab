# Proxmox VE Quick Start Guide

A practical setup guide based on my standalone Proxmox VE 9.3.1 homelab. Follow sections 1-5 for a working host, then choose the relevant security and management improvements in section 6.

For screenshots, command explanations, alternatives and troubleshooting, see the [detailed documentation](../03%20-%20Proxmox%20Configuration%20and%20Hardening/) or [main README](../README.md). Settings below are examples, not universal requirements. Expand the screenshot sections to see the relevant fields highlighted in red.

## 1. Prepare hardware and BIOS

- Back up anything you need from the target disk. The installer will erase it.
- Check the SSD health and run hardware diagnostics.
- Connect the server to your router or management switch using Ethernet.
- Enter BIOS (F2 on my Dell OptiPlex) and check the following.

| Setting | Suggested value |
| --- | --- |
| Boot mode | UEFI |
| Intel VT-x / AMD-V | Enabled for hardware virtualization |
| Intel VT-d / AMD IOMMU | Enabled if supported, for device passthrough |
| Secure Boot | Enabled if supported by the installer |
| Integrated Ethernet | Enabled |
| Storage controller | AHCI where appropriate for this hardware |
| Wake on LAN / AC recovery | Optional, according to your needs |

Do not change storage modes on an existing OS without understanding driver and boot implications.

[Detailed BIOS settings and screenshots](../01%20-%20Hardware%20and%20Planning/BIOS-Configuration.md)

## 2. Create the installer

1. Download the [Proxmox VE ISO](https://www.proxmox.com/en/downloads) and obtain its published SHA-256 checksum.
2. On Windows, calculate the checksum and compare it with the official value for the exact ISO downloaded.

```powershell
Get-FileHash "C:\path\to\proxmox-ve.iso" -Algorithm SHA256
```

3. Open [Rufus](https://rufus.ie/), select the correct USB drive and the ISO, then start writing. Use DD mode if requested. This erases the USB.

   <details>
   <summary>Rufus - USB device and ISO selection</summary>

   ![Rufus - USB device and ISO selection](screenshots/01-rufus-selection.webp)

   </details>

4. Restart the server, open the one-time boot menu (F12 on the Dell), select the UEFI USB and choose Install Proxmox VE (Graphical).

[Installer media instructions](../02%20-%20Proxmox%20Installation/Installation-Media.md)

## 3. Install Proxmox

1. Accept the license and select the correct destination disk.
2. Choose a filesystem and storage allocation. ext4 with LVM-thin is a straightforward single-disk option.

   <details>
   <summary>Installer - storage allocation options</summary>

   ![Installer - storage allocation options](screenshots/02-storage-options.webp)

   </details>

3. Set your country, time zone, keyboard layout, strong root password and administrator email.
4. Configure the wired management interface, hostname, IP address, prefix, gateway and DNS.

   <details>
   <summary>Installer - management network fields (private values redacted)</summary>

   ![Installer - management network fields (private values redacted)](screenshots/03-management-network.webp)

   </details>


Example settings only (replace these with values appropriate for your network):

| Network field | Example |
| --- | --- |
| Hostname (FQDN) | pve01.lab.home.arpa |
| Static management IP | 192.168.50.2/24 |
| Gateway | 192.168.50.1 |
| DNS server | 192.168.50.1 (if it provides DNS) |

Choose an unused static address outside the DHCP pool, or coordinate a suitable reservation/exclusion with the network administrator. Do not copy these addresses without checking your subnet.

For reference, my 512 GB single-SSD build used ext4, 8 GiB swap, 96 GiB maxroot, 16 GiB minfree and automatic maxvz. Adjust allocations for your hardware and workload. Installer defaults are also a reasonable starting point.

5. Review the summary carefully, install, remove the installer USB when finished and boot from the internal disk.

[Full installation configuration](../02%20-%20Proxmox%20Installation/Installation-Configuration.md)

## 4. Access and verify the host

Open `https://<management-IP>:8006` on your management computer. Verify that you are connecting to your own server before trusting its initial certificate. Sign in as root using the Linux PAM realm.

If access fails, check Ethernet, addressing and the management port first:

```powershell
Test-NetConnection <management-IP> -Port 8006
```

Replace angle-bracket placeholders before executing commands.

From the node Shell, run:

```bash
pveversion
lscpu
lsblk
pvesm status
ip -br addr
ip route
timedatectl
systemctl --failed
```

These check the installed version, CPU, storage, addresses, routes, clock and failed services. Confirm both local and local-lvm are active if using the same storage layout.

[System baseline](../03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Baseline.md) | [Storage](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Storage-Verification.md) | [Networking](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Network-Verification.md) | [Connectivity troubleshooting](../02%20-%20Proxmox%20Installation/Network-Troubleshooting.md)

## 5. Configure repositories and update

On a non-subscribed standalone lab without Ceph:

1. Open Node > Updates > Repositories.
2. Disable the PVE Enterprise and Ceph Enterprise entries if enabled.
3. Add the official PVE No-Subscription repository. Keep Debian base, updates and security repositories enabled.

   <details>
   <summary>Proxmox - repository configuration</summary>

   ![Proxmox - repository configuration](screenshots/04-repositories.webp)

   </details>

4. Refresh and review updates in the GUI, or use the shell:

```bash
apt-get update
apt-get -s dist-upgrade
apt-get dist-upgrade
```

Read the simulation before applying changes. Stop if unexpected removals are proposed. Use the enterprise repository if you have a suitable subscription.

Reboot when required, then check:

```bash
pveversion
uname -r
systemctl --failed
apt list --upgradable
```

[Repository setup](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Package-Repository-Configuration.md) | [System updates](../03%20-%20Proxmox%20Configuration%20and%20Hardening/System-Updates.md)

## 6. Optional configuration and recommended security hardening

The following enhancements go beyond basic installation. The security controls are strongly recommended for any real deployment, especially on a shared network. Keep management access private, avoid public port forwarding and retain local console access while changing security settings.

### 6.1 Verify time and CPU security

```bash
timedatectl
chronyc tracking
mokutil --sb-state
grep . /sys/devices/system/cpu/vulnerabilities/*
```

Accurate time supports logs and TOTP. Review CPU-specific findings before applying any mitigation. Do not blindly copy boot parameters from another machine.

[Time synchronization](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Time-Synchronization.md) | [GDS remediation for my Intel host](../03%20-%20Proxmox%20Configuration%20and%20Hardening/CPU-Vulnerability-Remediation.md)

### 6.2 Separate accounts and enable MFA

- Datacenter > Permissions > Groups and Users: create a named PVE administrator and a separate read-only auditor if needed.
- Under Permissions, assign suitable group ACLs. My standalone lab used PVEAdmin for the administrator and PVEAuditor for the auditor at / with propagation.
- Datacenter > Permissions > Two Factor: enroll TOTP, save privileged recovery keys securely and test each login in a separate session.
- Keep root for host maintenance and recovery. Test authorization using disposable resources, not your working administrator account.

[RBAC and MFA procedure](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Access-Control-and-MFA.md)

### 6.3 Establish trusted HTTPS

- Resolve the management FQDN using internal DNS or a local hosts-file mapping.
- Inspect the node certificate and public Proxmox CA certificate in the root shell.

```bash
openssl x509 -in /etc/pve/local/pve-ssl.pem -noout -subject -issuer -ext subjectAltName
openssl x509 -in /etc/pve/pve-root-ca.pem -noout -fingerprint -sha256
```

- Obtain only the public CA certificate, verify its fingerprint independently and import it into the trusted root store on your management computer. Visit the matching hostname over HTTPS.
- Do not export private CA keys or disable certificate validation globally. WebAuthn can be added later with a compatible authenticator.

[Windows certificate import, TLS verification and WebAuthn troubleshooting](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Management-TLS-and-WebAuthn.md)

### 6.4 Secure SSH

On the management computer (Windows PowerShell):

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh"
ssh-keygen -t ed25519 -C "homelab-management" -f "$env:USERPROFILE\.ssh\id_ed25519_homelab"
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_homelab.pub"
```

Do not overwrite an existing key. Set a strong passphrase. In the trusted Proxmox root console, append the public key as a new line in /root/.ssh/authorized_keys, preserving existing entries. Verify the server host fingerprint before accepting it on the client:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Test key authentication successfully before disabling password access. Keep the GUI or physical console open.

Create /etc/ssh/sshd_config.d/00-homelab-hardening.conf with:

```text
PermitRootLogin prohibit-password
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Verify include precedence and effective settings before reloading:

```bash
sshd -t
sshd -T | grep -E '^(permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication) '
```

Only if correct, run `systemctl reload ssh`. Test fresh key-only access and password-only rejection before closing the existing session.

[Full SSH setup, test commands and recovery](../03%20-%20Proxmox%20Configuration%20and%20Hardening/SSH-Hardening.md)

### 6.5 Enable and verify the host firewall

For the legacy firewall backend used in this lab:

1. Check the existing rules at Datacenter and node level. Run `pve-firewall localnet` to confirm the intended management subnet.
2. Keep local console recovery available. Prepare explicit management allowances where required before enabling the firewall.
3. Node > Firewall > Options: Firewall Yes and log_level_in info.

   <details>
   <summary>Node firewall - enable and incoming logging</summary>

   ![Node firewall - enable and incoming logging](screenshots/05-node-firewall.webp)

   </details>

4. Datacenter > Firewall > Options: Firewall Yes, Input Policy DROP, Output Policy ACCEPT.

   <details>
   <summary>Datacenter firewall - activation and default policies</summary>

   ![Datacenter firewall - activation and default policies](screenshots/06-datacenter-firewall.webp)

   </details>

5. Run `pve-firewall status` and test new HTTPS and SSH connections.

Proxmox has built-in management exceptions. This setup alone does not isolate the management interface from the household LAN. Restrict management sources when appropriate and test any new policy.

From the management computer:

```powershell
Test-NetConnection <management-IP> -Port 8006
Test-NetConnection <management-IP> -Port 22
Test-NetConnection <management-IP> -Port 9999
```

The approved ports should be reachable if enabled and permitted. The unapproved test port should fail. Confirm a corresponding DROP entry in Node > Firewall > Log, since connection failure alone is not proof of filtering.

[Firewall configuration, log analysis and recovery](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Host-Firewall.md)

### 6.6 Review router exposure

Check manual port forwarding, DMZ, UPnP and IPv6 settings if you are authorized to inspect the router. Do not expose the Proxmox management interface directly to the internet. If the router is shared, avoid changing it without permission.

```bash
ip -6 -br addr
ip -6 route
```

A link-local fe80 address is not publicly routable. The absence of visible forwarding rules is not proof of external isolation.

[Router assessment](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Router-Exposure-Assessment.md)

### 6.7 Configure email notifications

Datacenter > Notifications > Add > SMTP. For an eligible Gmail account with 2-Step Verification, use a dedicated app password.

| Field | Value |
| --- | --- |
| Endpoint | gmail-alerts |
| Server | smtp.gmail.com |
| Encryption / port | TLS / 465 |
| Authenticate | Yes |
| Username / From | Your dedicated Gmail address |
| Password | Generated app password |
| Recipient | root@pam with the intended email configured, or your chosen recipient |

<details>
<summary>Gmail SMTP configuration (private fields redacted)</summary>

![Gmail SMTP configuration (private fields redacted)](screenshots/07-gmail-smtp.webp)

</details>


Save, select the endpoint and click Test. Confirm the message arrives. Modify default-matcher to select the new target instead of mail-to-root, keeping Always match initially. Test a real supported event later, such as a normal guest backup notification.

<details>
<summary>Notification matcher - select Gmail SMTP target</summary>

![Notification matcher - select Gmail SMTP target](screenshots/08-notification-matcher.webp)

</details>


[Notification setup and screenshots](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Infrastructure-Notifications.md)

## 7. Before deploying important workloads

- Review the [final host security checks](../03%20-%20Proxmox%20Configuration%20and%20Hardening/Final-Host-Security-Review.md).
- Create an encrypted, off-host configuration backup and test recovery. My initial host backup was deferred and is not complete.
- Design and test isolated networks before deploying vulnerable guests.
- Keep Proxmox updated and monitor storage usage.

This guide ends at the standalone host setup. Virtual networking, pfSense, guest deployment and security projects are separate phases.

[Back to repository overview](../README.md)
