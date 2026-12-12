# Router Exposure Assessment

**Date:** December 12, 2026  
**Status:** Read-only router and host review completed. No obvious configured public management exposure identified, but external reachability is not independently verified.

## Objective

Determine whether the Proxmox HTTPS and SSH management services have an obvious path from the public internet. The router is shared with other household members, so this assessment does not include changing its configuration or testing unrelated devices.

## 1. Port forwarding and DMZ

Opened the router administration interface at the existing default gateway and inspected Advanced tools and settings > Networking.

The Port forwarding page displayed no configured rules. The DMZ page showed Off. Port forwarding maps an external port to an internal service, while a consumer-router DMZ host can receive otherwise unsolicited incoming traffic. Neither setting showed an explicit path to Proxmox.

These observations describe the visible configuration at the time of inspection, not a test of external reachability.

## 2. UPnP

Universal Plug and Play (UPnP) was enabled. Compatible applications can request automatic port mappings, which is useful for some games and peer-to-peer applications but also creates a potential exposure if abused by compromised devices.

No active mapping was identified in the visible port forwarding list, but dynamic mappings were not independently enumerated. UPnP was left enabled because this is a shared router and changing it could disrupt other users. Disabling unnecessary UPnP is worth considering on a future dedicated lab router.

## 3. IPv6 address and routing review

No dedicated IPv6 firewall option was visible in the router interface. Instead, I inspected the host's IPv6 addressing and routes from the Proxmox root shell:

```bash
ip -6 -br addr
ip -6 route
```

The ip utility displays network configuration. The -6 option selects IPv6, -br requests brief output, addr displays interface addresses, and route displays the routing table.

| Observation | Interpretation |
| --- | --- |
| lo, ::1/128 | IPv6 loopback |
| vmbr0, UP, fe80 prefix | Link-local address on the management bridge |
| fe80::/64 dev vmbr0 proto kernel metric 256 pref medium | Kernel-installed link-local route with the displayed metric and preference |
| No global IPv6 address observed | No direct globally routable IPv6 address identified |
| No IPv6 default route displayed | No normal default IPv6 path observed |

The complete bridge address was deliberately removed from the screenshot for privacy. I confirmed that it starts with fe80. Link-local addresses are limited to their local link and cannot be forwarded by routers to the public internet. The presence of such an address is normal and does not justify disabling IPv6.

The route output is a snapshot of the displayed routing table. It does not verify the router's IPv6 filtering configuration or every possible route or tunnel.

## 4. Decision and limitations

Retain standard TCP 22 for key-based SSH management and TCP 8006 for HTTPS on the local network. Host firewall enforcement and SSH password rejection were verified in earlier steps. No router changes were performed.

No manual forwarding rules, enabled DMZ or global host IPv6 address were observed. This reduces concern about obvious direct exposure but does not establish that the services are unreachable externally. UPnP mapping enumeration, independent external reachability testing and router IPv6 firewall verification remain outstanding. Other household devices can still reach the local management services under the current management exceptions.

Dedicated management network isolation, infrastructure notifications and centralized security monitoring remain planned.

## Screenshot notes

Router settings and redacted host IPv6 output were captured during the assessment. Images will be embedded beside the relevant steps when uploaded to the repository.
