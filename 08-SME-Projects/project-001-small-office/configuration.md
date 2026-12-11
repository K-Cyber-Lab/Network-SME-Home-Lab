# Configuration — Project 001

## Router: SME-R1
The router's GigabitEthernet 0/0 interface was assigned `192.168.10.1/24` and enabled.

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

## PCs
Each PC was configured through **Desktop → IP Configuration** with the static address shown in [ip-addressing.md](ip-addressing.md), subnet mask `255.255.255.0`, and default gateway `192.168.10.1`.

DNS was entered as `192.168.10.10`; however, the server DNS service has not been configured or verified.

## Server
The server was assigned `192.168.10.10/24` with default gateway `192.168.10.1`.

## Switch
The Cisco 2960 switch was used to interconnect the router, four PCs and server. No VLAN or management-interface configuration was part of this lab.
