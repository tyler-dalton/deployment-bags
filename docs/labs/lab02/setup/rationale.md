# Lab 02 Rationale Explanations

## Network Architecture

The EX4550 acts as the central aggregation switch, connecting the student access switches and Raspberry Pi servers.

All devices operate within the `192.168.0.0/24` subnet using the default VLAN. This keeps the network simple and allows devices to communicate without routing between different networks.

The interface assignments are standardized to make deployment and troubleshooting easier.

| Interface | Purpose |
| --- | --- |
| xe-0/0/0 | SW01 uplink |
| xe-0/0/1 | SW02 uplink |
| xe-0/0/8–27 | Raspberry Pi servers |
| xe-0/0/31 | Management Pi |

## Management Access

SW00 uses `192.168.0.10` for management. SSH provides remote command-line access without requiring a physical console connection.

The `ta` account has administrative privileges, while direct root login over SSH is disabled. Root access remains available through the console for recovery. SSH version 2 is enabled to avoid the older SSHv1 protocol.

## Spanning Tree

Rapid Spanning Tree Protocol (RSTP) prevents Layer 2 loops by blocking redundant paths when necessary.

SW00 is assigned a bridge priority of `0`, making it the preferred root bridge. This keeps the network topology predictable and allows the central switch to control spanning-tree path selection.

## DHCP & Device Connectivity

The EX4550 operates as a Layer 2 switch for this lab. It does not need to provide DHCP or act as a DHCP relay. Because all devices share the same VLAN, DHCP broadcasts can reach the management Pi directly. The management Pi will handle IP address assignments once its DHCP service is configured.

## Student Port Configuration

Ports 1–22 on `SW01` and `SW02` are configured as access ports in VLAN 1. Each port is intended for a student laptop, allowing students to connect to the classroom network without additional switch configuration.

Two spanning-tree features are enabled on these ports:

- **PortFast:** Allows end devices to begin communicating without waiting through the normal spanning-tree transition.
- **BPDU Guard:** Disables a port if it receives a spanning-tree BPDU, helping prevent unauthorized switches from affecting the network topology.

These settings are intended for end devices, not switch-to-switch connections. BPDU Guard is therefore not enabled on the uplink to SW00.

## Backup Management Access

Port 23 is reserved as a backup management connection on `SW01` and `SW02`. This allows a TA to connect a laptop directly to the switch if the uplink or management infrastructure becomes unavailable.

The laptop can be assigned a static address within `192.168.0.0/24` to access the switch's management interface without relying on DHCP.

Port 24 is reserved for the uplink to SW00. Separating these ports from student connections keeps troubleshooting consistent across deployment bags.
