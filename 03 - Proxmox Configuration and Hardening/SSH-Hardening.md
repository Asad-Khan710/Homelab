# SSH Hardening

**Date:** December 11, 2026  
**Status:** Key-only access and password rejection verified through fresh SSH sessions.

## Objective and prerequisites

Secure the existing SSH management entry point without losing remote access. The Proxmox GUI remains the primary administration interface, while SSH is a secondary path for maintenance and troubleshooting. Start with working HTTPS or physical console access and Windows OpenSSH available. Keep the working console available throughout the procedure.

## 1. Baseline and threat model

SSH (Secure Shell) was active on TCP 22, listening on both IPv4 and IPv6 wildcard addresses. The management network is a shared household LAN. Any reachable client could attempt SSH authentication, and the Proxmox web interface's TOTP protection does not protect Linux SSH login.

```bash
systemctl is-active ssh
ss -lntp | grep ':22'
sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) '
```

- systemctl is-active checks the service state.
- ss displays socket information: -l listening, -n numeric, -t TCP, -p process.
- sshd -T prints effective server configuration, while grep -E uses an extended regular expression to select settings.

Baseline: port 22, PermitRootLogin yes, PasswordAuthentication yes, PubkeyAuthentication yes, KbdInteractiveAuthentication no.

![Initial SSH service, listening sockets and authentication baseline](screenshots/57-ssh-baseline.webp)

*Initial SSH service, listening sockets and authentication baseline.*

## 2. Generate a dedicated client key

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh"
ssh-keygen -t ed25519 -C "homelab-management" -f "$env:USERPROFILE\.ssh\id_ed25519_homelab"
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_homelab.pub"
```

The first interactive generation attempt failed because the destination directory did not exist. New-Item created the directory, and -Force tolerates an existing directory. The second attempt succeeded as reported by the operator. ssh-keygen -t selects Ed25519, -C adds an identifying comment, and -f sets a dedicated output path. The utility creates both a private key and a .pub public key. A passphrase encrypts the private key at rest and is not transmitted to the server.

The public key was copied into /root/.ssh/authorized_keys using nano, preserving existing entries.

In the Proxmox web interface, open the node Shell as root and run:

```bash
nano /root/.ssh/authorized_keys
```

Append the complete single-line output of Get-Content on a new line. Save with Ctrl+O, Enter, and exit with Ctrl+X. The file authorizes public keys for the root account rather than storing the client's private key. Never overwrite Proxmox-managed authorized keys, export private key contents, or publish passwords or passphrases.

![Initial key generation failed because the destination directory did not exist](screenshots/58-ssh-keygen-directory-error.webp)

*Initial key generation failed because the destination directory did not exist.*

![Created the missing Windows .ssh directory](screenshots/59-ssh-directory-created.webp)

*Created the missing Windows .ssh directory.*

## 3. Verify host identity and establish access

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

-l displays the fingerprint and -f selects the existing server public key. The SHA-256 fingerprint was retrieved through the Proxmox shell before first connection. The operator was instructed to compare it exactly before accepting the host, but a separate matching client fingerprint capture was not supplied.

![Retrieved the server Ed25519 host-key fingerprint](screenshots/60-ssh-host-key-fingerprint.webp)

*Retrieved the server Ed25519 host-key fingerprint.*

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519_homelab" -o HostKeyAlgorithms=ssh-ed25519 root@<management-hostname>
ssh -i "$env:USERPROFILE\.ssh\id_ed25519_homelab" -o IdentitiesOnly=yes -o PreferredAuthentications=publickey root@<management-hostname>
```

-i selects the private identity file and -o sets an SSH client option. HostKeyAlgorithms selects the host-key algorithm for comparison. IdentitiesOnly restricts offered keys to configured identities, while PreferredAuthentications=publickey limits authentication attempts to public-key authentication. Initial connection and key-only login succeeded as reported.

Host authentication uses the server host key, while user authentication uses the client key. The client proves possession of its private key with a digital signature without sending the private key itself to the server. A trusted host key is recorded in known_hosts on first acceptance.

## 4. Configure SSH hardening

Opened a separate configuration file from the node Shell:

```bash
nano /etc/ssh/sshd_config.d/00-homelab-hardening.conf
```

Entered these four directives and saved with Ctrl+O, Enter, Ctrl+X:

```text
PermitRootLogin prohibit-password
PasswordAuthentication no
PubkeyAuthentication yes
KbdInteractiveAuthentication no
```

A dedicated drop-in is easier to review and reverse than editing the packaged main configuration. The early filename is intended to give the file precedence where the standard Include is processed first. Effective settings must be checked rather than assuming filename precedence.

| Control | Before | Intended after |
| --- | --- | --- |
| Root SSH login | yes | prohibit-password |
| Password authentication | yes | no |
| Public-key authentication | yes | yes |
| Keyboard-interactive authentication | no | no |

PermitRootLogin prohibit-password blocks root password and keyboard-interactive login while retaining root key access. PasswordAuthentication no rejects password authentication for all SSH users, PubkeyAuthentication yes enables public-key authentication, and KbdInteractiveAuthentication no disables keyboard-interactive authentication. The latter is kept disabled so it cannot provide an alternative password-like prompt.

Validation and activation procedure:

```bash
sshd -t
sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) '
systemctl reload ssh
```

sshd -t checks syntax (no output normally means success), sshd -T prints effective settings, and systemctl reload instructs the service to reread configuration. Run the reload only if syntax and effective settings match the intended values. Reload is preferred to restart here to preserve established sessions. Keep a working SSH session and web/local console access available. The operator confirmed creating the drop-in and supplied the post-change login tests below. Separate syntax-check, effective-configuration and reload output was not supplied, so do not claim it was independently observed.

## 5. Functional validation

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519_homelab" -o IdentitiesOnly=yes -o PreferredAuthentications=publickey root@<management-hostname>
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password root@<management-hostname>
```

| Test | Observed result | Status |
| --- | --- | --- |
| Fresh public-key login | Passphrase prompt, Linux banner and root shell | PASS |
| Password-only login | Permission denied (publickey), with no password prompt | PASS |

The negative test disables client public-key authentication and requests password authentication. The server rejected the attempt and advertised publickey as the remaining method. This verifies the practical restriction for root from the management workstation, but global effective configuration output is still a separate evidence item.

![Negative test: password-only authentication rejected](screenshots/61-ssh-password-denied.webp)

*Negative test: password-only authentication rejected.*

![Positive test: passphrase-protected key authentication succeeded](screenshots/62-ssh-key-login-success.webp)

*Positive test: passphrase-protected key authentication succeeded.*

## 6. Decisions, alternatives and limitations

- Retained SSH as a secondary management and troubleshooting path while keeping the GUI as the primary interface.
- Selected Ed25519 and a passphrase-protected dedicated key rather than reusable password authentication.
- Retained root key access rather than PermitRootLogin no, to preserve the current maintenance path and future Proxmox infrastructure needs. A separate privileged Linux account could be considered later.
- Did not change port 22: a nonstandard port is not an authentication control.
- SSH keys authenticate key possession, not a particular laptop. A stolen, unlocked private key or compromised client remains a risk. Keep the key protected and revoke it if lost.
- Web login passwords, TOTP and physical console authentication are not changed by these SSH settings.
- Firewall network restrictions are next, and no firewall changes are claimed. Future isolated lab networks and guest firewall policies remain separate.

## 7. Recovery and ongoing review

If a configuration error prevents a fresh login, use the retained web shell or physical console to edit or remove only the dedicated drop-in, validate with sshd -t and reload SSH. Re-test access before closing the recovery session. Do not restore password authentication indefinitely as a workaround. If the client key is lost or compromised, generate a replacement on a trusted client, authorize and test it, then remove the affected public key from authorized_keys without disturbing other entries. These recovery steps are reference procedures, not actions performed during this build.

## Screenshot notes

Six screenshot files are present in the repository. Separate configuration-validation and reload output is not captured. Hostname placeholders in the commands must be replaced with the actual local hostname when reproducing the steps.

## References

- [OpenSSH sshd_config manual](https://man.openbsd.org/sshd_config)
- [OpenSSH ssh-keygen manual](https://man.openbsd.org/ssh-keygen)
- [OpenSSH ssh manual](https://man.openbsd.org/ssh)

## Subsequent effective configuration check

The December 12 [final host security review](Final-Host-Security-Review.md) confirmed SSH active, PermitRootLogin without-password, PubkeyAuthentication yes, PasswordAuthentication no and KbdInteractiveAuthentication no. This supplies later effective configuration evidence, but does not establish that the original syntax-check and reload commands were captured.
