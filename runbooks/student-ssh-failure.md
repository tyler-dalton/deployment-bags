# Student SSH Connection Failure (RB06)

## Situation

A student cannot establish an SSH connection from their laptop to their assigned Raspberry Pi.

## Discovery

1. Verify the laptop has a valid `192.168.0.x` address using `ipconfig /all`.
2. Confirm the student is using the correct Raspberry Pi IP and SSH credentials.
3. Test connectivity:

   ```powershell
   ping 192.168.0.10
   ping <PI_IP>
   ```

## Recovery

| Observation | Action |
| --- | --- |
| No valid laptop IP | Follow [RB05 — DHCP Server Failure](./dhcp-server-failure.md) |
| Cannot ping SW00 | Check Ethernet cable, access switch, and uplink |
| Can ping SW00, not Pi | Check Pi power, Ethernet connection, and assigned IP |
| `Connection refused` | Verify SSH is running on the Pi using `sudo systemctl status ssh` |
| `Permission denied` | Verify username and password |

If SSH is stopped, access the Pi locally and run:

```bash
sudo systemctl enable --now ssh
```

## Verification

From the student laptop:

```powershell
ssh cechuser@<PI_IP>
```

Confirm the student reaches the Raspberry Pi's command-line prompt and can locate the provided lab scripts.

**Do not change switch configurations until the laptop and Pi connectivity have been verified.**
