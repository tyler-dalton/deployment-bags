# Access Switch / Uplink Failure (RB07)

## Situation

One or more students lose connectivity because an access switch or its uplink to SW00 is unavailable.

## Discovery

1. Determine whether the issue affects one student or multiple students.
2. Check the affected switch's power and Ethernet link lights.
3. Verify the uplink connections:

   | Switch | Uplink |
   | --- | --- |
   | SW01 — Cisco 3750 | Fa1/0/24 → SW00 port 0 |
   | SW02 — Cisco 2960 | Fa0/24 → SW00 port 1 |

4. From an affected laptop, run:

   ```powershell
   ping 192.168.0.10
   ping 192.168.0.11
   ping 192.168.0.12
   ```

## Recovery

| Observation | Action |
| --- | --- |
| One student affected | Replace Ethernet cable or move to another student port |
| Uplink has no link lights | Reseat cable, replace cable, verify both interfaces |
| One switch is unreachable | Move affected students to available ports on the working switch |
| Both switches unreachable | Check SW00 power, uplinks, and connectivity |

If necessary, move students to the working access switch. Ports 1–22 on both switches have identical configurations.

## Verification

On the relocated student laptops:

```powershell
ipconfig /all
ping 192.168.0.10
ping <PI_IP>
```

Confirm students can reach their assigned Raspberry Pis and continue the lab.

**Do not return a failed switch to service until connectivity has been verified.**
