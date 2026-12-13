# Management TLS and WebAuthn

**Date:** December 11, 2026  
**Status:** Local hostname resolution and trusted HTTPS verified, with WebAuthn enrollment deferred.

## 1. Local hostname resolution

The initial Windows PowerShell `Resolve-DnsName` lookup returned DNS_ERROR_RCODE_NAME_ERROR. The management hostname existed in Proxmox configuration but was not resolvable by the workstation.

![Initial hostname lookup failure](screenshots/46-hostname-lookup-failure.webp)

*Initial hostname lookup failure.*

Edited the Windows hosts file as administrator using `notepad C:\Windows\System32\drivers\etc\hosts`, adding a static mapping from the private management IPv4 address to the existing internal FQDN (actual values withheld). This is local name resolution, not a new DNS server.

| Command (hostname placeholder) | Purpose / arguments |
| --- | --- |
| `ipconfig /flushdns` | IP configuration utility that clears resolver cache |
| `Resolve-DnsName <hostname>` | PowerShell name-resolution diagnostic |
| `Test-NetConnection <hostname> -Port 8006` | Tests TCP reachability to the HTTPS management port |

The cache flush succeeded, the hostname resolved to the expected IPv4 address, and TcpTestSucceeded was True. The shared router was not changed. Centralized internal DNS is deferred until more clients or services require it.

![Local hostname resolution and TCP connectivity](screenshots/47-hostname-connectivity.webp)

*Local hostname resolution and TCP connectivity.*

## 2. Existing certificate infrastructure

Proxmox generated its own cluster CA and node certificate during installation. No new CA or server certificate was generated during this phase. The CA public certificate verifies signatures, while the CA private key signs certificates. The node certificate identifies the server, and its corresponding private key proves possession during a full TLS handshake. Private keys were not exported.

Read-only inspection in the Proxmox root shell:

```bash
openssl x509 -in /etc/pve/local/pve-ssl.pem -noout -subject -issuer -ext subjectAltName
openssl x509 -in /etc/pve/pve-root-ca.pem -noout -subject -fingerprint -sha256
```

OpenSSL x509 inspects X.509 certificates, where -in selects a file, -noout suppresses encoded certificate output, -subject identifies the certificate holder, -issuer identifies the signer, -ext subjectAltName displays valid names and addresses, and -fingerprint -sha256 calculates a SHA-256 certificate fingerprint. The node SAN contained the management hostname, short hostname and private IPv4 address.

![Node certificate and CA inspection](screenshots/48-certificate-inspection.webp)

*Node certificate and CA inspection.*

## 3. Establish client trust

Copied the public certificate from `cat /etc/pve/pve-root-ca.pem` into Notepad on the Windows workstation. The file was saved as PEM (Base64-encoded certificate). Converted to DER (binary representation) for fingerprint comparison.

```powershell
notepad "$env:TEMP\pve-root-ca.pem"
certutil -decode "$env:TEMP\pve-root-ca.pem" "$env:TEMP\pve-root-ca.cer"
certutil -f -decode "$env:TEMP\pve-root-ca.pem" "$env:TEMP\pve-root-ca.cer"
certutil -hashfile "$env:TEMP\pve-root-ca.cer" SHA256
Import-Certificate -FilePath "$env:TEMP\pve-root-ca.cer" -CertStoreLocation Cert:\CurrentUser\Root
certmgr.msc
```

CertUtil is the Windows certificate utility. -decode converts Base64 PEM to binary, -f permits overwrite after ERROR_FILE_EXISTS, and -hashfile computes the specified file hash. The matching fingerprint was reported by the operator, although independent physical-console verification was advised, but not separately evidenced. Import-Certificate imports the certificate into the specified store. CurrentUser limits the trust change to the current user's store. Certificate Manager confirmed the import.

Trusting a root CA extends beyond the specific node certificate: certificates signed by the trusted CA may be accepted subject to application validation rules. Its private signing key must be protected. The public certificate can be shared but its authenticity must be established before importing. Temporary public certificate copies are not private keys and can be removed after import.

## 4. TLS troubleshooting and validation

The first browser visit still showed a warning. A CA certificate and a leaf server certificate are distinct, so different fingerprints and issue dates alone do not indicate a mismatch.

```powershell
curl.exe -I https://<hostname>:8006
curl.exe --ssl-revoke-best-effort -I https://<hostname>:8006
```

The first request returned CRYPT_E_NO_REVOCATION_CHECK from Schannel. The second used request-scoped best-effort revocation checking, but it does not disable chain or hostname verification globally. It reached the server and returned HTTP 501 because -I sends a HEAD request that the endpoint did not support. This is an HTTP response, not a TLS handshake failure. Revocation availability remains a limitation.

![Schannel revocation checking error](screenshots/50-revocation-check-error.webp)

*Schannel revocation checking error.*

```bash
openssl s_client -connect 127.0.0.1:8006 -servername <hostname> -CAfile /etc/pve/pve-root-ca.pem -verify_hostname <hostname> -verify_return_error -brief </dev/null
```

s_client tests the live TLS service, where -connect specifies address and port, -servername sends SNI, -CAfile selects the CA certificate, -verify_hostname validates identity, -verify_return_error stops on validation errors, and -brief summarizes the connection.

| Result | Observation |
| --- | --- |
| Verification | OK |
| Protocol | TLS 1.3 |
| Cipher suite | TLS_AES_256_GCM_SHA384 |
| Signature | rsa_pss_rsae_sha256 |
| Key establishment group | X25519MLKEM768 |

These are the OpenSSL test's negotiated algorithms, not a measurement of Chrome's session. TLS authenticates the server and protects transmitted data using symmetric session keys. Chrome subsequently reported Connection is secure after a browser restart. The precise reason the earlier browser warning persisted was not confirmed. No certificate or global revocation-policy replacement was necessary.

![Live TLS certificate chain and hostname verification](screenshots/51-live-tls-verification.webp)

*Live TLS certificate chain and hostname verification.*

![Windows client TLS retest with best-effort revocation checking](screenshots/52-tls-client-retest.webp)

*Windows client TLS retest with best-effort revocation checking.*

## 5. WebAuthn attempt and decision

Configured Datacenter > Options > WebAuthn Settings with the service display name, exact HTTPS origin including TCP 8006, and RP ID matching the management hostname without scheme or port.

![WebAuthn relying-party configuration](screenshots/53-webauthn-settings.webp)

*WebAuthn relying-party configuration.*

WebAuthn registers a separate public authentication credential with Proxmox. The authenticator holds or manages the private credential and signs a fresh challenge. Unlike TOTP, WebAuthn binds authentication to the relying party and is phishing-resistant when used correctly.

Registration returned a generic error and later SecurityError: This is an invalid domain. A subsequent attempt displayed the device prompt but no Windows Hello prompt appeared. Windows sign-in settings showed PIN unavailable. The filtered `dsregcmd /status` diagnostic showed workplace registration, no domain or Entra join, and NgcSet NO. PIN reset redirected to organizational authentication. These observations suggest a client authenticator issue but do not establish the sole cause of registration failure. The suggested browser authenticator API diagnostic was not performed.

**Decision:** Defer WebAuthn rather than disrupt workstation sign-in or organizational access. No successful enrollment or WebAuthn login is claimed. TOTP remains the working second factor, with recovery keys enrolled for the privileged accounts. No TPM clearing, registry modifications or organizational-account removal was performed. The final Windows Hello-only sign-in toggle state was not reported.

![WebAuthn invalid-domain error](screenshots/55-webauthn-domain-error.webp)

*WebAuthn invalid-domain error.*

## 6. Alternatives and ongoing maintenance

- Retain the verified existing Proxmox CA rather than regenerate certificates unnecessarily.
- Public ACME certificates are not appropriate for the private home.arpa name, but a separate private CA or owned public domain could be considered if requirements change.
- Do not ignore certificate warnings, use curl -k as a solution, or disable revocation checks globally.
- Revisit WebAuthn with a working compatible authenticator, making sure to verify origin and RP ID and preserve TOTP and recovery access.
- See [SSH Hardening](SSH-Hardening.md) and [Host Firewall](Host-Firewall.md) for the later management controls.

## References

- [Proxmox certificate management](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#sysadmin_certificate_management)
- [Proxmox user management and MFA](https://pve.proxmox.com/pve-docs/chapter-pveum.html)
- [curl manual](https://curl.se/docs/manpage.html)
