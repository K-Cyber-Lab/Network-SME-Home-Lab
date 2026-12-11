# Project 001: Small Office Network

## Project summary
This lab simulates a small business office network using Cisco Packet Tracer. The objective was to connect end-user devices and a server through a switch, provide a default gateway through a router, and verify basic connectivity.

## Scenario
A small office needs a simple wired LAN for four workstations and one server. The network uses a single IPv4 /24 subnet.

## Topology
Devices used:
- 1 × Cisco 1941 router — `SME-R1`
- 1 × Cisco 2960 switch — `SME-SW1`
- 4 × PCs — `PC1` to `PC4`
- 1 × Server — `SME-SRV1`

All end devices, the server and the router connect to the central switch.

> Add the Packet Tracer topology screenshot as `topology.png` when ready. The Packet Tracer project file (`.pkt`) should also be committed to this folder.

## Addressing plan
| Device | IPv4 address | Subnet mask | Default gateway |
|---|---:|---:|---:|
| SME-R1 LAN interface | 192.168.10.1 | 255.255.255.0 | — |
| SME-SRV1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.10.101 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.10.102 | 255.255.255.0 | 192.168.10.1 |
| PC3 | 192.168.10.103 | 255.255.255.0 | 192.168.10.1 |
| PC4 | 192.168.10.104 | 255.255.255.0 | 192.168.10.1 |

DNS was entered as `192.168.10.10` on the PCs. The server's DNS service has not yet been configured or tested, so DNS resolution is outside the verified scope of this lab.

## Router configuration
The router's LAN interface was configured with the default gateway address:

```text
enable
configure terminal
hostname SME-R1
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
end
write memory
```

## Verification
A Simple PDU test from a PC to `SME-SRV1` completed successfully in Packet Tracer.

This confirms basic PC-to-server connectivity in the simulated LAN. Other tests, including gateway ping, PC-to-PC ping, DNS resolution, and external/WAN connectivity, should be recorded only after they are performed.

## Files
- `topology.png` — topology screenshot (to be added)
- `project-001-small-office.pkt` — Packet Tracer project file (to be added)
- `ip-addressing.md` — addressing details
- `configuration.md` — device configuration
- `testing.md` — tests and results
- `troubleshooting.md` — troubleshooting notes

## Skills practised
- Building a basic switched LAN
- IPv4 addressing and subnet masks
- Configuring a router interface and default gateway
- Saving device configuration
- Verifying connectivity with a simulated PDU

## Limitations and next steps
This is a small, flat LAN. It does not yet include VLAN segmentation, DHCP, a configured DNS service, firewall policy, wireless access, internet connectivity, or monitoring. These can be introduced in later labs.

**Lab status:** Basic PC-to-server connectivity verified.  
**Environment:** Cisco Packet Tracer on Windows 11.  
**Completed:** 11 December 2026.
