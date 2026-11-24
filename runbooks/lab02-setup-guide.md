# Lab 02 — Lab Day Inventory & Setup

## Equipment Checklist

Verify all equipment is accounted for before leaving for the classroom.

| Equipment | Quantity |
| --- | --- |
| Raspberry Pis | 20 |
| Student laptops | 20 |
| Ethernet cables | 20 |
| Cisco Catalyst 3750 (SW01) | 1 |
| Cisco Catalyst 2960 (SW02) | 1 |
| Juniper EX4550 (SW00) | 1 |
| Management Raspberry Pi (SRV00) | 1 |
| Monitor | 1 |
| Keyboard | 1 |
| Mouse | 1 |

**Additional equipment:** Power supplies, power strips, switch uplink cables, and any required display adapters. Ensure the LED kits (breadboards, LEDs, resistors, jumper wires) are available for all 20 student stations.

## Classroom Setup

- [ ] Position SW00 in the front of the room, SW01 and SW02 in their designated locations.
- [ ] Connect SW01 to SW00 port 0 and SW02 to SW00 port 1.
- [ ] Connect all 20 student Raspberry Pis to SW00.
- [ ] Connect SRV00 to SW00 port 31.
- [ ] Connect the monitor, keyboard, and mouse to SRV00.
- [ ] Connect power and boot all equipment.

## Pre-Lab Verification

Complete these checks before students begin.

- [ ] Verify all three switches are powered on and uplink lights are active.
- [ ] Confirm SRV00 is running and the DHCP service is active.
- [ ] Verify student laptops receive an address in `192.168.0.150–199`.
- [ ] Ping a student Raspberry Pi and establish an SSH connection.
- [ ] Run one LED script to verify the hardware and Python environment.

## During the Lab

Keep the [Runbooks Index](./README.md) available for troubleshooting.

If DHCP fails, use the static addressing procedure in RB05. If a switch fails, relocate students to the working access switch using RB07.

## Post-Lab Teardown

- [ ] Shut down all Raspberry Pis and laptops.
- [ ] Power off the switches.
- [ ] Disconnect and collect all cables and peripherals.
- [ ] Account for all equipment using the inventory checklist.
- [ ] Return equipment to its designated storage location.
