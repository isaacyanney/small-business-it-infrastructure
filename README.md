# Small-Business IT Infrastructure Design

A complete, supportable IT design for a fictional 50-person hybrid company. The project connects identity, endpoints, network segmentation, backup, recovery, asset ownership, risk management and phased implementation.

## Scenario

The company has one Berlin office, hybrid staff, managed Windows laptops and cloud collaboration. It needs stronger account security, isolated guest access, predictable device management, tested recovery and clear operational ownership.

## Design principles

- identity is the primary security boundary
- standard and administrative accounts are separate
- sensitive access requires managed, compliant devices
- corporate, guest, management and peripheral traffic are segmented
- backup success is proven through restore tests
- every asset, exception, firewall rule and risk has an owner
- implementation is phased with pilot and rollback gates

## Contents

```text
├── architecture/overview.md
├── architecture/network-plan.md
├── operations/implementation-plan.md
├── operations/backup-disaster-recovery.md
├── security/access-control.md
├── security/risk-register.csv
└── templates/asset-register.csv
```

## Architecture areas

| Area | Core decision |
|---|---|
| Identity | Cloud identity, MFA, role groups and separate administrator accounts |
| Endpoints | Managed devices, compliance controls and staged updates |
| Network | Corporate, guest, management, voice and peripheral segmentation |
| Data protection | Approved retention, isolated recovery copy and tested restores |
| Operations | Monitoring, asset register, runbooks and supplier escalation |
| Governance | Risk owner, exception expiry and regular access review |

## Evidence boundary

This is an architecture case study, not a claim that the fictional environment was purchased or deployed. Product selection, licensing, data classification and recovery objectives require stakeholder approval before implementation.

## Suggested review path

1. Read the architecture overview.
2. Review network boundaries and assumptions.
3. Inspect the access-control model.
4. Review the risk and asset templates.
5. Follow the phased implementation plan.
6. Challenge recovery assumptions with the backup test schedule.

## Author

**Isaac Lovelace Yanney** — IT Support & Technical Operations  
[GitHub](https://github.com/isaacyanney) · [LinkedIn](https://www.linkedin.com/in/isaac-lovelace-yanney/)
