# DHCP Server Failure (RB05)

## Situation

The management Pi is not issuing DHCP leases, preventing student laptops from receiving valid IP addresses.

## Recovery

1. Have students identify their laptop UID (`PC01`, `PC02`, etc.).
2. Open the Ethernet adapter's IPv4 settings and switch from DHCP to manual addressing.
3. Assign the following:

   | Setting | Value |
   | --- | --- |
   | IP address | `192.168.0.(200 + UID)` |
   | Subnet mask | `255.255.255.0` |

   **Examples:**
   - `PC01` → `192.168.0.201`
   - `PC10` → `192.168.0.210`
   - `PC20` → `192.168.0.220`

4. Apply the settings and verify connectivity.

## Verification

On the student laptop:

```powershell
ipconfig /all
ping 192.168.0.10
ping 192.168.0.100
```

Confirm the assigned IP matches the laptop UID and both devices respond.

If SW00 responds but the management Pi does not, the problem is not limited to DHCP. Continue troubleshooting the Pi or its network connection.

## Recovery to Normal Operation

Once DHCP service is restored:

1. Return the Ethernet adapter to automatic IP addressing.
2. Renew the DHCP lease:

   ```powershell
   ipconfig /release
   ipconfig /renew
   ```

3. Run `ipconfig /all` and confirm the laptop received an address from the DHCP pool (`192.168.0.150–199`).

**Do not leave student laptops configured with static addresses after the lab.**
