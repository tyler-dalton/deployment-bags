# Lab 02 switch configurations

Sanitized configuration baselines for the three switches used in Lab 02.

```text
configs/lab01/
├── cisco/
│   ├── 2960.cfg
│   └── 3750.cfg
└── juniper/
    └── 4550.conf
```

## Switch Inventory

| File | Switch | Management IP | Setup Guide |
| --- | --- | --- | --- |
| `cisco/3750.cfg` | SW01 — Catalyst 3750 | `192.168.0.11` | [3750 Setup](../../docs/labs/lab02/3750-setup.md) |
| `cisco/2960.cfg` | SW02 — Catalyst 2960 | `192.168.0.12` | [2960 Setup](../../docs/labs/lab02/2960-setup.md) |
| `juniper/4550.conf` | SW00 — EX4550 | `192.168.0.10` | [4550 Setup](../../docs/labs/lab02/4550-setup.md) |

## Configuration Notes

All switches operate within VLAN 1 on the `192.168.0.0/24` network. SW00 serves as the central aggregation switch, connecting the student access switches and Raspberry Pi servers.

Configuration files are intended as reusable baselines, not exact device backups. Credentials, password hashes, and other sensitive information must be removed before committing to the repository.

See the [Lab 02 Rationale](../../docs/labs/lab02/rationale.md) for configuration decisions.
