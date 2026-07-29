# Infrastructure Overview

## Scenario

A fictional 50-person professional-services company with one main office, hybrid workers and no dedicated data centre. The organisation requires secure collaboration, managed Windows endpoints, guest Wi-Fi, reliable recovery and supportable operations.

## Logical architecture

```mermaid
flowchart TD
    Internet --> FW[Managed firewall]
    FW --> Corp[Corporate network]
    FW --> Guest[Isolated guest Wi-Fi]
    FW --> Mgmt[Management network]
    Corp --> Endpoints[Managed endpoints]
    Mgmt --> Network[Switches and access points]
    Entra[Entra ID and Microsoft 365] --> Endpoints
    Endpoints --> Backup[Approved cloud backup]
    Logs[Central monitoring] --> Support[IT operations]
    FW --> Logs
    Endpoints --> Logs
```

## Design decisions

- Cloud identity is the primary control plane.
- Managed devices are required for sensitive applications.
- Corporate, guest and management traffic are separated.
- Administrative identities are separate from daily accounts.
- SaaS data protection is assessed independently from platform availability.
- Monitoring, asset ownership and runbooks are part of the design, not afterthoughts.

## Assumptions

- Microsoft 365 Business Premium is evaluated as a candidate, not asserted as the only correct licence.
- Final firewall, switching, wireless and backup products require procurement and compatibility review.
- Data classifications, retention requirements and recovery targets require business approval.
