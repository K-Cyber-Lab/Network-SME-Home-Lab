# Testing and Results — Project 001

## Test environment
Cisco Packet Tracer simulation of a small office LAN.

## Completed test

| Source | Destination | Method | Result |
|---|---|---|---|
| PC (workstation) | SME-SRV1 (192.168.10.10) | Add Simple PDU | **Success** |

The Simple PDU test completed successfully. This demonstrates basic connectivity between the tested workstation and the server across the switched LAN.

## Additional tests to perform
Record the actual outcome after running each test; do not mark an unperformed test as successful.

| Test | Suggested method | Result |
|---|---|---|
| PC1 → default gateway (192.168.10.1) | Command Prompt: `ping 192.168.10.1` | Not yet recorded |
| PC1 → PC2 (192.168.10.102) | Command Prompt: `ping 192.168.10.102` | Not yet recorded |
| PC1 → server (192.168.10.10) | Command Prompt: `ping 192.168.10.10` | Not yet recorded |
| DNS name resolution | Configure DNS service on server, then test with `nslookup` | Not configured/tested |
| WAN/internet connectivity | Requires an upstream network and routing setup | Not in scope |

## Evidence to add
- Packet Tracer topology screenshot: `topology.png`
- Packet Tracer project: `project-001-small-office.pkt`
- Screenshots of successful test results, if captured
