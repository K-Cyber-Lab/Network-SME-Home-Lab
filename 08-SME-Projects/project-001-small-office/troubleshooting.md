# Troubleshooting Notes — Project 001

## Current status
The PC-to-server Simple PDU test succeeded. No unresolved connectivity fault has been reported.

## Useful checks if connectivity fails

1. **Check physical/logical links:** confirm the correct devices are connected to the switch and link indicators are green.
2. **Check endpoint addressing:** confirm each device has a unique IP address, subnet mask `255.255.255.0`, and the correct gateway.
3. **Check the router interface:** use `show ip interface brief` and confirm GigabitEthernet 0/0 is up/up.
4. **Check the router configuration:** use `show running-config` to inspect the interface address and configuration.
5. **Check reachability in stages:** test the default gateway first, then another PC, then the server.
6. **Check DNS separately:** IP connectivity does not prove DNS works. Configure the server's DNS service and test name resolution independently.

## Commands to remember

```text
show ip interface brief
show running-config
ping 192.168.10.1
ping 192.168.10.10
```

## Troubleshooting log
Add an entry here whenever an issue is encountered:

| Date | Symptom | Checks performed | Cause | Resolution |
|---|---|---|---|---|
| — | No fault reported | PC-to-server Simple PDU succeeded | — | — |
