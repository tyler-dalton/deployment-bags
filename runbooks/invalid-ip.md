# Duplicate IP Address / Invalid Address (RB08)

## Situation

A student laptop has an incorrect IP address, an address conflict, or a Windows automatically assigned address preventing communication with the lab network.

## Discovery

On the affected laptop:

```powershell
ipconfig /all
```

Check the Ethernet adapter's IPv4 address.

| Observation | Meaning |
| --- | --- |
| `192.168.0.150–199` | Expected DHCP address |
| `192.168.0.201–249` | Reserved student static address |
| `169.254.x.x` | Windows APIPA address; DHCP lease was not obtained |

> [!NOTE]
> A `169.254.x.x` address does not automatically mean an IP conflict. Windows assigns an APIPA address when it cannot obtain a DHCP lease.

## Recovery

1. Confirm the student is connected to the correct Ethernet network.
2. If using DHCP, renew the lease:

   ```powershell
   ipconfig /release
   ipconfig /renew
   ```

3. If DHCP remains unavailable, follow [RB05 — DHCP Server Failure](./dhcp-server-failure.md).
4. If using static addressing, verify the IP matches the laptop UID:

   | Laptop | Static IP |
   | --- | --- |
   | PC01 | `192.168.0.201` |
   | PC10 | `192.168.0.210` |
   | PC20 | `192.168.0.220` |

5. If two laptops have the same IP, correct the assignment before reconnecting both devices.

## Verification

```powershell
ipconfig /all
ping 192.168.0.10
ping <PI_IP>
```

Confirm each laptop has a unique address and can communicate with SW00 and its assigned Raspberry Pi.

Once DHCP is restored, return any temporarily configured static adapters to automatic addressing.
