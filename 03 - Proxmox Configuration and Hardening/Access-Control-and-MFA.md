# Access Control and Multi-Factor Authentication

**Date:** December 11, 2026  
**Status:** Group-based account setup and TOTP implemented, with WebAuthn and further host hardening pending.

## Objective

Separate routine web administration, read-only auditing and unrestricted host maintenance. Apply role-based access control (RBAC), least privilege and individual web authentication. Validate authorization using a denied operation rather than assuming visible interface controls enforce privileges.

## Authentication realms and accounts

| Account (public labels) | Realm | Intended role |
| --- | --- | --- |
| root | Linux PAM | Built-in superuser, used for host maintenance and recovery |
| Named administrator (username withheld) | PVE | Routine Proxmox management |
| Auditor | PVE | Read-only monitoring and access-control testing |

PAM means Pluggable Authentication Modules. Native PVE identities do not themselves create Linux shell accounts. LDAP, Active Directory and OpenID Connect were deferred because dedicated identity infrastructure is not currently deployed.

## Group and role configuration

Created homelab-admins and homelab-auditors via Datacenter > Permissions > Groups. Created enabled native PVE accounts in Users and assigned each to its corresponding group.

The administrator ACL initially used PVEVMAdmin, which is focused on guest management. It was corrected to PVEAdmin for broader infrastructure management without assigning the unrestricted Administrator role. The corrected administrator ACL was visible at path / with propagation enabled.

![Initial PVEVMAdmin assignment](screenshots/39-initial-role-assignment.webp)

*Initial PVEVMAdmin assignment.*

![Corrected PVEAdmin assignment](screenshots/40-corrected-admin-role.webp)

*Corrected PVEAdmin assignment.*

| Group | Intended role | Path | Propagate |
| --- | --- | --- | --- |
| homelab-admins | PVEAdmin | / | Yes |
| homelab-auditors | PVEAuditor | / | Yes |

The auditor account and group membership were visible and the denied operation was tested, but a final screenshot of the auditor ACL assignment itself was not captured. Root remains available separately. Group assignments simplify onboarding and removal of privileges. Root should be used only where required.

![Account and group membership](screenshots/41-users-and-groups.webp)

*Account and group membership.*

## Negative authorization test

While logged in as auditor, the Users page showed an enabled Remove button for the named administrator. Attempting the operation produced:

```text
Permission check failed (/access/realm/pve, Realm.AllocateUser) (403)
```

HTTP 403 indicates forbidden access. The operation was denied by server-side authorization even though the GUI exposed the control. This is evidence for the tested operation only, not an exhaustive permission audit. Future destructive authorization tests should use disposable test resources, not the working administrator account.

![Auditor-visible user controls](screenshots/42-auditor-visible-controls.webp)

*Auditor-visible user controls.*

![HTTP 403 authorization denial](screenshots/43-auditor-authorization-denied.webp)

*HTTP 403 authorization denial.*

## Multi-factor authentication (MFA)

The Two Factor page offered TOTP, WebAuthn, Recovery Keys and Yubico OTP. TOTP (Time-Based One-Time Password) was selected first because it works offline with a compatible authenticator and does not depend on a trusted WebAuthn origin. Time synchronization was verified separately.

Enrolled TOTP through Datacenter > Permissions > Two Factor > Add > TOTP for each account, using an authenticator app and verification code. Login testing for all three accounts was reported successful. The completed enrollment page shows three enabled TOTP entries and two enabled recovery entries.

| Account | TOTP | Recovery keys | WebAuthn |
| --- | --- | --- | --- |
| root | Tested | Generated | Planned |
| Named administrator | Tested | Generated | Planned |
| Auditor | Tested | Not enrolled | Planned |

Recovery keys are single-use emergency factors. The user elected to keep recovery keys only for the two privileged accounts. The auditor is a testing account and its factor can be reset by authorized administration. Recovery-key login was not tested, and secret storage is private and not independently verified. No QR codes, secrets, OTP values or recovery keys are collected in this repository.

![TOTP and recovery factor enrollment](screenshots/45-totp-and-recovery-enrollment.webp)

*TOTP and recovery factor enrollment.*

## WebAuthn - deferred

Preferred future login method is password plus WebAuthn (Windows Hello if supported), with TOTP as an alternative second factor and recovery keys for emergency access on the privileged accounts. WebAuthn is origin-bound and provides phishing resistance. Local hostname resolution and trusted HTTPS were subsequently established. WebAuthn configuration was attempted, but enrollment did not complete and was deferred. See [Management TLS and WebAuthn](Management-TLS-and-WebAuthn.md). Yubico OTP is not required for the current setup. Do not enforce realm-wide MFA or remove working fallback factors prematurely.

Proxmox web MFA does not secure Linux SSH or console authentication. See [SSH Hardening](SSH-Hardening.md) and [Host Firewall](Host-Firewall.md) for those separate controls.

## References

- [Proxmox VE user management and two-factor authentication](https://pve.proxmox.com/pve-docs/chapter-pveum.html)
