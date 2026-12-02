# 01. Small Office Network

Two office networks joined by one router. The left side holds the web and DNS server. The right side is a workstation that reaches that server through its default gateway.

![Topology: Server0 and PC0 on Switch0, PC1 on Switch1, both switches uplinked to Router0](topology.png)

## Topology

A Cisco 2901 sits in the middle. Each of its ports is its own `/24`. A 2960 on the left connects the server and a PC. A second 2960 on the right connects the other PC.

```text
        Server0 .5          PC0 (DHCP)
              \             /
               \           /
                Switch0
                   |
              Gi0/0  192.168.1.1
                 Router0
              Gi0/1  192.168.2.1
                   |
                Switch1
                   |
                  PC1 .10
```

## Addressing

| Device | Port | Address | Mask | Gateway | DNS |
|--------|------|---------|------|---------|-----|
| Router0 | GigabitEthernet0/0 | `192.168.1.1` | `/24` | — | — |
| Router0 | GigabitEthernet0/1 | `192.168.2.1` | `/24` | — | — |
| Server0 | FastEthernet0 | `192.168.1.5` | `/24` | `192.168.1.1` | `192.168.1.5` |
| PC0 | FastEthernet0 | `192.168.1.100` via DHCP | `/24` | `192.168.1.1` | `192.168.1.5` |
| PC1 | FastEthernet0 | `192.168.2.10` | `/24` | `192.168.2.1` | `192.168.1.5` when it should open the site by name |

The two router ports cannot both sit in `192.168.1`. Each would claim the same network.

## Services

DHCP on the router serves only the left network. Addresses `.1` through `.99` are excluded, so the gateway and the server keep their numbers. The first client received `192.168.1.100`, plus the gateway and the DNS server.

The server hosts HTTP on port 80. An A record for `www.biuro.local` points at `192.168.1.5`.

## Traffic

A host on the left asks ARP for the server's MAC, then sends an ICMP echo. A host on the right has only `192.168.2.1` in its ARP table. It does not reach `192.168.1.5` directly. It hands the packet to the router, and the router forwards it out the left port.

Opening `www.biuro.local` is a DNS query (UDP) to `192.168.1.5`, then HTTP inside TCP on port 80 to that same address. Turning DNS off removes the name. A ping to `192.168.1.5` still succeeds.

PC1 opens the server by number at `192.168.1.5` with no DNS. By name, only if its DNS field is `192.168.1.5`. A bare `.5` would mean `192.168.2.5`, some other host on the right-hand network.
