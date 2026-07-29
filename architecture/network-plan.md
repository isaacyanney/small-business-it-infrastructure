# Network Segmentation Plan

| Zone | Example subnet | Permitted purpose | Key restriction |
|---|---|---|---|
| Corporate clients | 192.0.2.0/25 | Managed user devices | No direct management-plane access |
| Management | 192.0.2.128/27 | Network administration | Admin workstation and MFA only |
| Printers/IoT | 192.0.2.160/27 | Approved peripherals | Restricted east-west and internet access |
| Guest Wi-Fi | 198.51.100.0/24 | Visitor internet | Internet only; client isolation |
| Voice | 192.0.2.192/27 | Managed voice endpoints | Limited required services |

Documentation-only address ranges are used. Actual subnets must be selected for the deployed environment.

## Operational controls

- DHCP scopes and reservations are documented.
- DNS forwarding and filtering are monitored.
- Firewall rules have owner, reason and review date.
- Network-device configuration is backed up.
- Guest access is isolated and time-limited where appropriate.
- Changes are piloted and have a rollback plan.
