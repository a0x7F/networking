# 02. Corporate Network Segmentation

A two-floor office that used to be one flat LAN. Departments stay separated even when people sit on the same switch, and a person on the other floor can still be in the same department.

![Topology: IT, HR, and Finance on the left switch, IT, Finance, and a guest laptop on the right, server and router on the core switch](topology.png)

```text
  PC0 IT .10      PC2 HR .10      PC4 Finance .11
         \             |              /
          \            |             /
                 SW1  192.168.99.3
                       |
                    trunk
                       |
  Laptop guest .10     SW0  192.168.99.2 ---- Server .10
  PC1 IT .11           |  \
  PC3 Finance .10      |   trunk to R1
         \             |     Gi0/0
          \            |      |
                 SW2  192.168.99.4
```

SW1 is the left floor, SW2 the right floor, SW0 the core. One cable from the core switch reaches the router. The router is a Cisco 2911. The switches are 2960-24TT.

## VLANs

Each VLAN is its own `/24`. The third octet is the VLAN id. Hosts use static addresses. `.1` is the gateway on the router. `.0` and `.255` are not hosts.

| VLAN | Name | Network | Gateway | Who |
|------|------|---------|---------|-----|
| 10 | IT | `192.168.10.0/24` | `192.168.10.1` | PC0 `.10` on the left, PC1 `.11` on the right |
| 20 | HR | `192.168.20.0/24` | `192.168.20.1` | PC2 `.10` on the left |
| 30 | FINANCE | `192.168.30.0/24` | `192.168.30.1` | PC4 `.11` on the left, PC3 `.10` on the right |
| 40 | GUEST | `192.168.40.0/24` | `192.168.40.1` | Laptop `.10` on SW2 FastEthernet0/4 |
| 50 | SERVERS | `192.168.50.0/24` | `192.168.50.1` | Server `.10` on an access port of SW0 |
| 99 | MANAGEMENT | `192.168.99.0/24` | `192.168.99.1` | The switches and the router only |
| 999 | NATIVE | none | none | No hosts and no address |

User ports are access ports. The switch adds the VLAN tag. The PC does not know the VLAN number. Links between the switches, and the link from SW0 GigabitEthernet0/1 to the router, are 802.1Q trunks.

The router has no address on physical GigabitEthernet0/0. Each VLAN has a subinterface: `Gi0/0.10` through `Gi0/0.50`, `Gi0/0.99`, and `Gi0/0.999`. The number after `dot1Q` is the VLAN id. `Gi0/0.999` is `encapsulation dot1Q 999 native` and has no IP address. Gi0/1 and Gi0/2 stay shut down.

VLAN 999 is the native VLAN on every trunk: SW1 FastEthernet0/1, SW2 FastEthernet0/1, and on SW0 the two floor trunks plus GigabitEthernet0/1. Frames for that VLAN go out untagged. Nothing is assigned to it. VLAN 1 remains the factory default and has no users.

## Management

The switches are reached on VLAN 99, not on a user VLAN.

| Device | Address |
|--------|---------|
| R1 | `192.168.99.1` |
| SW0 | `192.168.99.2` |
| SW1 | `192.168.99.3` |
| SW2 | `192.168.99.4` |

Each switch has `ip default-gateway 192.168.99.1`. Without it the switch cannot answer a PC that sits in another subnet. Remote login is SSH version 2 only. The account is local, and the VTY lines do not accept Telnet. The domain name `biuro.local` is used only to name the SSH keys. This project has no DNS server.

An administrator on PC0 opens `ssh` to `.2`, `.3`, `.4`, or `.1`. The PC stays in VLAN 10. The router forwards the session into VLAN 99.

## Who can reach whom

Each department ACL is applied inbound on that department's subinterface. The first matching line wins. A final `permit ip any any` is required. An empty end of the list would also drop the ping to that VLAN's own gateway.

| From | Denied | Still allowed |
|------|--------|----------------|
| IT | HR, Finance | Servers, management, its own gateway |
| HR | IT, Finance, management | Servers, its own gateway |
| Finance | IT, HR, management | Servers, its own gateway |
| Guest | IT, HR, Finance, servers, management | Its own gateway |

A guest packet to `192.168.50.10` is dropped on the way in from VLAN 40. The router answers `Destination host unreachable` from `192.168.40.1`. The same answer comes back when HR tries to open a switch address.

IT to a switch is different. List 110 does not mention `192.168.99.0/24`, so the permit line forwards it. PC0 can SSH to SW1 at `192.168.99.3`.

Two computers in IT ping each other through the switches only. Both addresses are on `192.168.10.0/24`, so the router is not on that path. A ping from HR to an IT PC used the router before the ACL existed, because the router holds both gateways. After the lists, that ping dies at `192.168.20.1`.

## What belongs on a CV line

Inter-VLAN routing on one trunk, access and trunk ports, an inbound ACL per department, a guest network that cannot start sessions into the company, and SSH management limited to IT.
