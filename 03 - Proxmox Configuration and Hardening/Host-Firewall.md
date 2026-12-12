# Host Firewall Configuration and Testing

**Date:** December 12, 2026  
**Status:** Host firewall enabled and default incoming DROP policy verified. Dedicated management isolation and public exposure verification remain pending.

## 1. Objective and baseline

The goal is to restrict unnecessary incoming connections without losing access to the Proxmox web interface or SSH. This adds network-layer protection to the SSH key authentication and web MFA already configured.

Proxmox has Datacenter, node and guest firewall scopes. Datacenter activation is required for the configured host rules to be enforced. The node firewall was already set to Yes, but the Datacenter firewall was No. Both rule lists were reported empty. No guest workloads are deployed yet.

| Datacenter setting | Before | After |
| --- | --- | --- |
| Firewall | No | Yes |
| ebtables | Yes | Yes |
| Log rate limit | 1/second, burst 5 | Unchanged |
| Input Policy | DROP | DROP |
| Output Policy | ACCEPT | ACCEPT |
| Forward Policy | ACCEPT | ACCEPT |

![Initial Datacenter settings with global firewall disabled](screenshots/63-datacenter-firewall-before.webp)

*Initial Datacenter settings with global firewall disabled.*

ACCEPT permits matching traffic, DROP silently discards it, and REJECT returns a rejection response. The incoming default DROP policy applies to unmatched traffic, subject to the built-in exceptions. Forward Policy is not proof of guest isolation and forwarding rules require the appropriate firewall backend.

| Node setting | Before | After |
| --- | --- | --- |
| Firewall | Yes | Yes |
| SMURFS filter | Yes | Yes |
| TCP flags filter | No | No |
| NDP | Yes | Yes |
| nf_conntrack_max | Default | Default |
| nf_conntrack_tcp_timeout_established | Default | Default |
| log_level_in | nolog | info |
| log_level_out, log_level_forward | nolog | nolog |
| tcp_flags_log_level, smurf_log_level | nolog | nolog |
| nftables | No | No |

![Initial node settings with incoming logging disabled](screenshots/64-node-firewall-before.webp)

*Initial node settings with incoming logging disabled.*

The SMURFS filter addresses certain broadcast-based attacks. NDP supports IPv6 Neighbor Discovery. Connection tracking maintains network flow state, with its maximum size and established TCP timeout left at defaults. The TCP flags filter provides additional checks of flag combinations. ebtables relates to Ethernet frame filtering in the legacy backend. We retained the current backend rather than changing unrelated components.

## 2. Management subnet and DHCP

From the root shell:

```bash
pve-firewall localnet
```

This read-only command reports the node hostname, management address and detected local network. The reported /24 network matched the existing household LAN. The workstation still held its previous DHCP address. A three-day DHCP lease does not guarantee an address change every three days. The client normally attempts renewal before expiry, but the assigned address may change.

![Detected local management network, addresses redacted](screenshots/65-local-network-detection.webp)

*Detected local management network, addresses redacted.*

The built-in management exceptions allow local management connections under the existing configuration. No static laptop address, router reservation or router changes were made. Allowing the local subnet for now avoids locking out the workstation when DHCP changes its address, but other reachable household devices can still attempt management authentication. A dedicated management network and narrower source restrictions are planned. IP allowlisting alone does not prove device identity.

## 3. Configure logging and enable firewall

In the GUI:

1. Open the node, then Firewall > Options.
2. Change log_level_in from nolog to info.
3. Leave the other node settings unchanged.
4. Keep an existing management session open and ensure physical console recovery is available.
5. Open Datacenter > Firewall > Options and change Firewall from No to Yes.
6. Retain the default DROP input and ACCEPT output policies.

The info setting enables applicable incoming firewall logging at informational severity. It does not send notifications by itself. The existing rate limit reduces log flooding, so the log is not a complete packet capture.

![Node firewall options after enabling informational incoming logging](screenshots/70-node-firewall-after.webp)

*Node firewall options after enabling informational incoming logging.*

![Datacenter firewall enabled with default DROP input and ACCEPT output](screenshots/71-datacenter-firewall-after.webp)

*Datacenter firewall enabled with default DROP input and ACCEPT output.*

Verify activation:

```bash
pve-firewall status
```

Observed output: Status: enabled/running. The service is active, but this alone does not prove a particular rule works.

![Firewall service status confirms enabled and running](screenshots/66-firewall-enabled-running.webp)

*Firewall service status confirms enabled and running.*

## 4. Validate permitted management connections

Windows PowerShell:

```powershell
Test-NetConnection <management-hostname> -Port 8006
Test-NetConnection <management-hostname> -Port 22
```

Test-NetConnection attempts a TCP connection to the destination. -Port specifies the remote TCP service. The hostname placeholder refers to the existing internal management name.

Both tests returned TcpTestSucceeded: True. TCP 8006 is the Proxmox HTTPS management service and TCP 22 is SSH. The screenshots establish TCP reachability, not a fresh authenticated login. The web interface remained usable for the firewall log and final options captures.

![Successful TCP connectivity tests for HTTPS and SSH](screenshots/67-management-connectivity.webp)

*Successful TCP connectivity tests for HTTPS and SSH.*

## 5. Validate default-deny enforcement

```powershell
Test-NetConnection <management-hostname> -Port 9999
```

TCP 9999 was selected as an unapproved test port, with no custom allowance configured. The test returned TcpTestSucceeded: False and the accompanying ping timed out. A failed TCP connection alone could also occur when no service is listening, so the firewall log was checked for matching evidence.

![Failed TCP connection to unapproved port 9999](screenshots/68-blocked-port-test.webp)

*Failed TCP connection to unapproved port 9999.*

Open the node Firewall > Log. Five entries showed PVEFW-HOST-IN, policy DROP, TCP destination port 9999 and the expected source and destination addresses. This confirms that the default policy actually discarded the test packets. No temporary rule or additional service was required.

![Five matching firewall DROP log entries for the test connection](screenshots/69-firewall-drop-log.webp)

*Five matching firewall DROP log entries for the test connection.*

## 6. Analyze the firewall log

| Field | Meaning and observation |
| --- | --- |
| PVEFW-HOST-IN | Host input firewall chain |
| policy DROP | Packet discarded by the default policy |
| IN | vmbr0, logical bridge |
| PHYSIN | nic0, physical ingress interface |
| MAC | Ethernet header information, redacted |
| SRC / DST | Management workstation and host addresses, redacted |
| LEN | IP packet length of 52 bytes |
| TOS / PREC | Type of service and legacy precedence fields, both zero |
| TTL | Time to Live, observed 128 |
| ID / DF | IPv4 identification and Don't Fragment flag |
| PROTO | TCP |
| SPT / DPT | Source port 48075 and destination port 9999 |
| SEQ / ACK | TCP sequence and acknowledgment fields, ACK value zero |
| WINDOW | Advertised receive window of 65535 |
| SYN | Synchronize flag indicating connection initiation |

Five matching SYN packets were logged with the same source port, destination port and sequence number. The observed gaps were 1, 2, 4 and 8 seconds, consistent with TCP retransmission backoff after no response. These packets are consistent with one connection attempt rather than five distinct attacks. This was an intentional test, not evidence of an intrusion.

## 7. SSH exposure and remaining risks

Port 22 is widely scanned on internet-facing systems. Changing the SSH port can reduce routine scan noise but does not prevent discovery. We retained the standard port for local maintenance and troubleshooting, and password-only root SSH access was previously rejected. Keeping the service available is a deliberate trade-off. Disabling it entirely would reduce attack surface but remove an independent management path.

The private IPv4 address alone does not verify external isolation. A subsequent [router exposure assessment](Router-Exposure-Assessment.md) found no visible manual port forwarding rules, DMZ disabled, UPnP enabled and only a link-local IPv6 address on the management bridge. Dynamic mappings and external reachability remain independently unverified. Do not expose management ports publicly. A future management network and source allowlist will reduce access from other household devices. An authenticated VPN would be preferable to direct public SSH if remote access is needed.

## 8. Recovery and next steps

If a firewall change interrupts remote management, use the physical console to inspect or disable the offending rule or global firewall activation. The emergency command pve-firewall stop can stop the legacy firewall, but it is not a permanent configuration fix and removes protection while stopped. Restore a safe configuration and retest before relying on remote access. Recovery was not needed during this test.

Firewall enforcement and logging passed. Infrastructure notifications, centralized log collection, intrusion detection and isolated networks remain future work. A firewall log is not a SIEM alert, and a blocked connection alone does not establish malicious activity.

## Screenshot notes

Nine captures are embedded beside their relevant configuration steps and verification results. Network identifiers were intended to be masked in the public copies. See the [screenshot index](screenshots/README.md) for the full inventory.

## References

- [Proxmox firewall documentation](https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html)
- [OpenSSH configuration manual](https://man.openbsd.org/sshd_config)
