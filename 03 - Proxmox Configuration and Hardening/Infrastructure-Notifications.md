# Infrastructure Notifications

**Date:** December 12, 2026  
**Status:** SMTP target tested successfully and default notification matcher saved. Event-based delivery remains to be tested with a real infrastructure event.

## 1. Objective and existing configuration

The goal is to receive infrastructure notifications without manually checking the Proxmox dashboard. A notification target determines how and where a message is delivered, while a matcher evaluates supported notification events and routes matching events to selected targets.

In Datacenter > Notifications, the built-in enabled mail-to-root target used Sendmail and the enabled default-matcher routed notifications to it. I selected mail-to-root, clicked Test and checked the configured root account email. The message was not received even though the email address was confirmed in Proxmox.

![Initial built-in Sendmail target and default notification matcher](screenshots/72-notification-baseline.webp)

*Initial built-in Sendmail target and default notification matcher.*

Sendmail relies on the local mail transfer agent, typically Postfix. An address alone does not establish working mail delivery. The exact reason for the missing test email was not diagnosed, so no specific mail server or network failure is claimed.

## 2. Select authenticated SMTP

SMTP (Simple Mail Transfer Protocol) is used to transmit email. I chose the dedicated homelab Gmail account as the sender and recipient rather than configuring a separate mail relay or relying on the unsuccessful Sendmail route.

Gmail supports authenticated SMTP using an app password when the account is eligible and 2-Step Verification is enabled. An app password is a separate revocable credential that allows an application to authenticate without interactively completing a second-factor prompt each time. It is not a one-time password and must be protected like any other persistent credential. The password can be revoked and regenerated if necessary.

The setup procedure was to open the Google Account security settings, enable 2-Step Verification if needed, create an app password for Proxmox Homelab and enter it in Proxmox. The exact account address and credential are excluded from this documentation. Do not publish the generated password or store it in plaintext notes. Protect host configuration backups containing SMTP credentials.

## 3. Configure the SMTP target

In Datacenter > Notifications, select Add > SMTP and enter the following settings.

| Setting | Value | Purpose |
| --- | --- | --- |
| Endpoint Name | gmail-alerts | Identifies the target |
| Enable | Yes | Allows the endpoint to be used |
| Server | smtp.gmail.com | Gmail outgoing mail server |
| Encryption | TLS | Establishes encrypted SMTP transport |
| Port | Default (465) | Implicit TLS, starting encryption when the connection is established |
| Authenticate | Yes | Authenticates Proxmox to the mail provider |
| Username | Dedicated Gmail address, omitted | Account identity |
| Password | Google app password, omitted | Application credential |
| From Address | Dedicated Gmail address, omitted | Sender address |
| Recipient(s) | root@pam | Uses the email address assigned to this Proxmox account |
| Additional Recipient(s) | Empty | No extra recipient required |
| Comment | Homelab infrastructure email notifications | Explains endpoint purpose |
| Author | Proxmox VE default | Display name |

Click Add to save the endpoint. Outbound SMTP uses the existing outbound connectivity and no inbound port forwarding was added. TLS protects the connection to the SMTP provider, not necessarily the message end to end.

![Authenticated Gmail SMTP configuration with private fields redacted](screenshots/73-gmail-smtp-configuration.webp)

*Authenticated Gmail SMTP configuration with private fields redacted.*

## 4. Test SMTP delivery

Select gmail-alerts under Notification Targets and click Test. The Gmail inbox received the subject Test notification with the message identifying the gmail-alerts target. This establishes successful test delivery, not just a successful submission reported by the application.

![SMTP test notification successfully received in Gmail](screenshots/74-smtp-test-email.webp)

*SMTP test notification successfully received in Gmail.*

The original Sendmail endpoint was retained rather than deleted. Its earlier delivery issue remains undiagnosed.

## 5. Route infrastructure events

Select default-matcher under Notification Matchers and click Modify.

- General: keep Enable checked and update the comment to Route infrastructure notifications to Gmail via authenticated SMTP.
- Match Rules: retain Always match and leave Invert Rule unchecked.
- Targets to Notify: select gmail-alerts and deselect mail-to-root.
- Click OK and verify the final Notifications page shows the enabled custom SMTP target and the enabled built-in modified matcher.

![Gmail SMTP selected as the notification matcher target](screenshots/75-matcher-targets.webp)

*Gmail SMTP selected as the notification matcher target.*

Always match routes every notification event processed by this matcher regardless of severity. It does not turn every system log entry into an alert. The previous target stays available but is no longer selected by this matcher.

![Final saved SMTP target and modified default matcher](screenshots/76-notification-final.webp)

*Final saved SMTP target and modified default matcher.*

```mermaid
flowchart LR
    A[Supported Proxmox event] --> B[default-matcher: Always match]
    B --> C[gmail-alerts]
    C --> D[Gmail SMTP over TLS]
    D --> E[Administrator inbox]
```

## 6. Validation and limitations

| Check | Result |
| --- | --- |
| Default Sendmail test | Email not received |
| SMTP target configuration | Saved and enabled |
| SMTP test email | Received in Gmail |
| Default matcher target selection and rules | Reviewed and saved |
| Actual infrastructure event through matcher | Pending first VM backup |

No real backup or failure notification has been generated yet because no guests or backup jobs are deployed. Test delivery does not prove event generation and matching. We will validate a normal backup notification after deploying a guest and selecting the appropriate notification mode.

For now, all supported notifications are useful for learning. As the lab grows, severity and event filters can reduce alert fatigue, which occurs when too many notifications make important events harder to notice.

## 7. Future monitoring

Proxmox notifications are a delivery mechanism for supported infrastructure events, not an intrusion detection system. Firewall DROP logs and suspicious SSH activity require separate detection and integration.

Future infrastructure monitoring can include Uptime Kuma for availability checks, Prometheus and Grafana for metrics, and ntfy or Gotify for push notifications. Wazuh and Snort or Suricata will be considered for separate security projects. These are planned, not installed. Monitoring hosted only on the Dell cannot reliably notify us if the entire Dell loses power or network access, so an independent monitor or external heartbeat service is a future consideration.

## Screenshot notes

Five selected captures are embedded beside the relevant steps. The account address and credential field were redacted in the prepared public copies. Redundant captures are omitted. See the [screenshot index](screenshots/README.md) for the inventory.

## References

- [Proxmox notification system](https://pve.proxmox.com/pve-docs/chapter-notifications.html)
- [Google app passwords](https://support.google.com/accounts/answer/185833)
