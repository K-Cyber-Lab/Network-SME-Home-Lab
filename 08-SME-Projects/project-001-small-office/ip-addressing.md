# IP Addressing — Project 001

## Network
- Network address: `192.168.10.0/24`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.10.1`
- Usable host range: `192.168.10.1`–`192.168.10.254`
- Broadcast address: `192.168.10.255`

A /24 prefix means that 24 bits identify the network portion of the address.

## Address allocation

| Device | Address | Mask | Gateway | DNS entered on host |
|---|---|---|---|---|
| SME-R1 LAN interface | 192.168.10.1 | 255.255.255.0 | N/A | N/A |
| SME-SRV1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 | Not applicable |
| PC1 | 192.168.10.101 | 255.255.255.0 | 192.168.10.1 | 192.168.10.10 |
| PC2 | 192.168.10.102 | 255.255.255.0 | 192.168.10.1 | 192.168.10.10 |
| PC3 | 192.168.10.103 | 255.255.255.0 | 192.168.10.1 | 192.168.10.10 |
| PC4 | 192.168.10.104 | 255.255.255.0 | 192.168.10.1 | 192.168.10.10 |

## Addressing notes
- Each device has a unique address in the same subnet.
- The router address is the default gateway for the PCs and server.
- DNS was entered as `192.168.10.10` on the PCs, but DNS service configuration and name-resolution testing have not yet been completed.
- Addresses are manually assigned in this lab; DHCP is not configured.
