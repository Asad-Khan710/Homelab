# Management Network Troubleshooting

**Date:** December 10, 2026  
**Status:** Resolved - management network connectivity restored.

## Incident

After installing Proxmox VE, I attempted to access the web management interface from my ASUS laptop. The browser could not reach the server.

## Diagnostic tests

From Windows PowerShell, I used the following commands (management address omitted from public examples):

```powershell
ping <management-ip>
Test-NetConnection <management-ip> -Port 8006
```

| Test | Before corrective action | After corrective action |
| --- | --- | --- |
| ICMP | Destination host unreachable | Successful replies, observed 3–6 ms, TTL 64 |
| TCP 8006 | Connection failed | TcpTestSucceeded: True |

The initial ping returned unreachable messages from the laptop itself. The displayed 0% packet loss did not indicate successful communication with the server.

![Initial connectivity failure](screenshots/17-initial-connectivity-failure.webp)

*Initial ICMP and TCP failure.*

## Root cause and resolution

The server was configured to use its wired network interface but the Ethernet cable had not been connected to the router. I connected the Dell's RJ45 interface to a router LAN port and repeated both tests from the laptop over Wi-Fi.

Both tests passed after connecting the cable. No firewall, router DHCP, or Proxmox IP changes were needed. TCP reachability verified the management port was accessible. Subsequent browser access and authentication also succeeded.

![Successful ping](screenshots/18-ping-success.webp)

*Successful ICMP replies after connecting Ethernet.*

![Successful TCP test](screenshots/19-tcp-8006-success.webp)

*TCP port 8006 connectivity verified.*

## Lessons learned

- Check physical connectivity (OSI Layer 1) before changing network configuration.
- Distinguish ICMP error messages from successful echo replies.
- Test the application-specific TCP port in addition to basic network reachability.
- Verify the result after applying a corrective action.
