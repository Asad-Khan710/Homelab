# Host configuration screenshot index

| Screenshot | Evidence |
| --- | --- |
| [01-node-summary.webp](01-node-summary.webp) | Initial node Summary |
| [02-lscpu.webp](02-lscpu.webp) | CPU architecture and virtualization, cropped |
| [03-lsblk.webp](03-lsblk.webp) | Disk and partition layout |
| [05-lvs.webp](05-lvs.webp) | Logical volume utilization |
| [06-pvesm-status.webp](06-pvesm-status.webp) | Proxmox storage availability |
| [07-ip-brief-address.webp](07-ip-brief-address.webp) | Interface states and addresses |
| [08-bridge-link.webp](08-bridge-link.webp) | Bridge membership and forwarding |
| [09-network-interfaces.webp](09-network-interfaces.webp) | Persistent network configuration |
| [13-external-ping.webp](13-external-ping.webp) | External IPv4 reachability |
| [14-getent-hosts.webp](14-getent-hosts.webp) | Hostname resolution |
| [16-apt-update-before.webp](16-apt-update-before.webp) | HTTP 401 repository errors |
| [18-repositories-after.webp](18-repositories-after.webp) | Corrected repository configuration |
| [19-apt-update-success.webp](19-apt-update-success.webp) | Successful package index refresh |
| [20-dist-upgrade-simulation.webp](20-dist-upgrade-simulation.webp) | Simulated package upgrade |
| [22-dist-upgrade-completion.webp](22-dist-upgrade-completion.webp) | Upgrade completion and kernel boot image generation |
| [28-efi-boot-entries.webp](28-efi-boot-entries.webp) | EFI boot entry verification, identifiers redacted |
| [29-post-reboot-validation.webp](29-post-reboot-validation.webp) | Updated kernel, Secure Boot and service status, unresolved finding omitted |
| [30-microcode-policy.webp](30-microcode-policy.webp) | Installed and candidate microcode, loaded revision and boot parameters |
| [31-gds-kernel-diagnosis.webp](31-gds-kernel-diagnosis.webp) | Kernel GDS defaults and boot messages |
| [33-grub-after.webp](33-grub-after.webp) | GRUB configuration after adding GDS parameter |
| [35-gds-mitigation-verified.webp](35-gds-mitigation-verified.webp) | Validated microcode mitigation, AVX/AVX2 and Secure Boot |
| [36-time-synchronization.webp](36-time-synchronization.webp) | Chrony and system time synchronization |
| [39-initial-role-assignment.webp](39-initial-role-assignment.webp) | Initial PVEVMAdmin assignment |
| [40-corrected-admin-role.webp](40-corrected-admin-role.webp) | Corrected PVEAdmin assignment |
| [41-users-and-groups.webp](41-users-and-groups.webp) | Account and group membership |
| [42-auditor-visible-controls.webp](42-auditor-visible-controls.webp) | Auditor-visible user controls |
| [43-auditor-authorization-denied.webp](43-auditor-authorization-denied.webp) | HTTP 403 authorization denial |
| [45-totp-and-recovery-enrollment.webp](45-totp-and-recovery-enrollment.webp) | TOTP and recovery factor enrollment |
| [46-hostname-lookup-failure.webp](46-hostname-lookup-failure.webp) | Initial hostname lookup failure |
| [47-hostname-connectivity.webp](47-hostname-connectivity.webp) | Local hostname resolution and TCP connectivity |
| [48-certificate-inspection.webp](48-certificate-inspection.webp) | Node certificate and CA inspection |
| [50-revocation-check-error.webp](50-revocation-check-error.webp) | Schannel revocation checking error |
| [51-live-tls-verification.webp](51-live-tls-verification.webp) | Live TLS certificate chain and hostname verification |
| [52-tls-client-retest.webp](52-tls-client-retest.webp) | Windows client TLS retest with best-effort revocation checking |
| [53-webauthn-settings.webp](53-webauthn-settings.webp) | WebAuthn relying-party configuration |
| [55-webauthn-domain-error.webp](55-webauthn-domain-error.webp) | WebAuthn invalid-domain error |
| [57-ssh-baseline.webp](57-ssh-baseline.webp) | Initial SSH service, listening sockets and authentication baseline |
| [58-ssh-keygen-directory-error.webp](58-ssh-keygen-directory-error.webp) | Initial key generation failed because the destination directory did not exist |
| [61-ssh-password-denied.webp](61-ssh-password-denied.webp) | Negative test: password-only authentication rejected |
| [62-ssh-key-login-success.webp](62-ssh-key-login-success.webp) | Positive test: passphrase-protected key authentication succeeded |
| [67-management-connectivity.webp](67-management-connectivity.webp) | Successful TCP connectivity tests for HTTPS and SSH |
| [68-blocked-port-test.webp](68-blocked-port-test.webp) | Failed TCP connection to unapproved port 9999 |
| [69-firewall-drop-log.webp](69-firewall-drop-log.webp) | Five matching firewall DROP log entries for the test connection |
| [70-node-firewall-after.webp](70-node-firewall-after.webp) | Node firewall options after enabling informational incoming logging |
| [71-datacenter-firewall-after.webp](71-datacenter-firewall-after.webp) | Datacenter firewall enabled with default DROP input and ACCEPT output |
| [73-gmail-smtp-configuration.webp](73-gmail-smtp-configuration.webp) | Authenticated Gmail SMTP configuration with private fields redacted |
| [74-smtp-test-email.webp](74-smtp-test-email.webp) | SMTP test notification successfully received in Gmail |
| [75-matcher-targets.webp](75-matcher-targets.webp) | Gmail SMTP selected as the notification matcher target |
| [76-notification-final.webp](76-notification-final.webp) | Final saved SMTP target and modified default matcher |
