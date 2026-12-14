# GRE Tunnels

- **Date:** 2026-12-14
- **Topic area:** WAN Architectures
- **Difficulty:** Easy

## Objective
Build a GRE tunnel between R1 and R2 across the service provider network, then run OSPF over the tunnel so PC1 and PC2 can reach each other.

## Topology
![Starting-state topology: Office A (PC1, SW1, R1) and Office B (PC2, SW2, R2) connected through SPR1 and SPR2, with a GRE tunnel on 192.168.1.0/30 between R1 and R2](images/lab46pt1.png)

Two offices connected through a service provider network. R1 connects to SPR1 and R2 connects to SPR2, and SPR1 and SPR2 connect to each other. The tunnel runs between R1 and R2 on 192.168.1.0/30.


## Starting state

All the interface addressing was already configured. SPR1 and SPR2 were already running EIGRP 12 and knew each other's customer-facing networks:

```
SPR1#show ip route
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.0.0.0/24 is directly connected, GigabitEthernet0/0
L       10.0.0.1/32 is directly connected, GigabitEthernet0/0
     100.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       100.0.0.0/30 is directly connected, GigabitEthernet0/0/0
L       100.0.0.1/32 is directly connected, GigabitEthernet0/0/0
     200.0.0.0/30 is subnetted, 1 subnets
D       200.0.0.0/30 [90/3072] via 10.0.0.2, 00:22:24, GigabitEthernet0/0
```

SPR2 had the matching route, `D 100.0.0.0/30 [90/3072] via 10.0.0.1`.

R1 only knew its own connected networks, with no route to R2's WAN subnet (200.0.0.0/30):

```
R1#show ip route
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.0.1.0/24 is directly connected, GigabitEthernet0/0
L       10.0.1.1/32 is directly connected, GigabitEthernet0/0
     100.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       100.0.0.0/30 is directly connected, GigabitEthernet0/0/0
L       100.0.0.2/32 is directly connected, GigabitEthernet0/0/0
```

R2 was the same with its own networks (10.0.2.0/24 and 200.0.0.0/30), and no route to 100.0.0.0/30.

PC1 and PC2 couldn't reach each other. The replies came from each PC's own gateway:

```
C:\>ping 10.0.2.100

Pinging 10.0.2.100 with 32 bytes of data:

Reply from 10.0.1.1: Destination host unreachable.
Reply from 10.0.1.1: Destination host unreachable.
Request timed out.
Reply from 10.0.1.1: Destination host unreachable.

Ping statistics for 10.0.2.100:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

PC2 to 10.0.1.100 gave four `Reply from 10.0.2.1: Destination host unreachable.` I ran each ping twice with the same result.

## Key configuration

### Static route and GRE tunnel on R1:

The tunnel interfaces had no idea how to reach the physical WAN interface of the router at the other end of the tunnel, so each router got a static route to the other router's WAN subnet through its own service provider router. Then the tunnel.

```
R1#configure terminal
R1(config)#ip route 200.0.0.0 255.255.255.252 100.0.0.1
R1(config)#interface tunnel 0
R1(config-if)#tunnel source gigabitethernet0/0/0
R1(config-if)#tunnel destination 200.0.0.2
R1(config-if)#ip address 192.168.1.1 255.255.255.252
R1(config-if)#exit
R1(config)#exit
```

### Static route and GRE tunnel on R2:

The mirror image of R1.

```
R2#configure terminal
R2(config)#ip route 100.0.0.0 255.255.255.252 200.0.0.1
R2(config)#interface tunnel 0
R2(config-if)#tunnel source gigabitethernet0/0/0
R2(config-if)#tunnel destination 100.0.0.2
R2(config-if)#ip address 192.168.1.2 255.255.255.252
R2(config-if)#exit
R2(config)#exit
```

### OSPF config on R1:

OSPF process 1, area 0, on the tunnel and the LAN, with the LAN interface passive.

```
R1#configure terminal
R1(config)#router ospf 1
R1(config-router)#network 192.168.1.1 0.0.0.3 area 0
R1(config-router)#network 10.0.1.1 0.0.0.255 area 0
R1(config-router)#passive-interface gigabitethernet0/0
R1(config-router)#exit
R1(config)#exit
```

### OSPF config on R2:

```
R2#configure terminal
R2(config)#router ospf 1
R2(config-router)#network 192.168.1.2 0.0.0.3 area 0
R2(config-router)#network 10.0.2.1 0.0.0.255 area 0
R2(config-router)#passive-interface gigabitethernet0/0
R2(config-router)#exit
R2(config)#exit
```

When I entered the first `network` line on R2, the log showed the neighbour coming up over the tunnel:

```
%OSPF-5-ADJCHG: Process 1, Nbr 192.168.1.1 on Tunnel0 from LOADING to FULL, Loading Done
```

## Verification

### The tunnel:

R1's Tunnel0 in the running-config:

```
interface Tunnel0
 ip address 192.168.1.1 255.255.255.252
 mtu 1476
 tunnel source GigabitEthernet0/0/0
 tunnel destination 200.0.0.2
```

R2's matched, with 192.168.1.2 and destination 100.0.0.2.

```
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     10.0.1.1        YES NVRAM  up                    up 
GigabitEthernet0/0/0   100.0.0.2       YES manual up                    up 
Tunnel0                192.168.1.1     YES manual up                    up 
```

R1's routing table gained the tunnel network and the static route:

```
R1#show ip route
Gateway of last resort is not set

     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/30 is directly connected, Tunnel0
L       192.168.1.1/32 is directly connected, Tunnel0
     200.0.0.0/30 is subnetted, 1 subnets
S       200.0.0.0/30 [1/0] via 100.0.0.1
```

(The 10.0.1.0 and 100.0.0.0 entries were unchanged.) R2's table matched, with `S 100.0.0.0/30 [1/0] via 200.0.0.1`.

Pinging the other end of the tunnel:

| From | To | Result | Notes |
|---|---|---|---|
| R1 | 192.168.1.2 | 2/5 | First three lost (`...!!`) |
| R1 | 192.168.1.2 | 5/5 | Rerun, round trip 0/0/3 ms |
| R2 | 192.168.1.1 | 5/5 | No loss |

```
R1#ping 192.168.1.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.2, timeout is 2 seconds:
...!!
Success rate is 40 percent (2/5), round-trip min/avg/max = 0/0/0 ms
```

### OSPF over the tunnel:

R1's OSPF config in the running-config:

```
router ospf 1
 log-adjacency-changes
 passive-interface GigabitEthernet0/0
 network 192.168.1.0 0.0.0.3 area 0
 network 10.0.1.0 0.0.0.255 area 0
```

R2's matched, with 10.0.2.0 for its LAN. Each router learned the other office's LAN through the tunnel:

```
R1#show ip route
O       10.0.2.0/24 [110/1001] via 192.168.1.2, 00:02:09, Tunnel0
```

```
R2#show ip route
O       10.0.1.0/24 [110/1001] via 192.168.1.1, 00:03:35, Tunnel0
```

```
R1#show ip protocols

Routing Protocol is "ospf 1"
  Router ID 192.168.1.1
  Routing for Networks:
    192.168.1.0 0.0.0.3 area 0
    10.0.1.0 0.0.0.255 area 0
  Passive Interface(s): 
    GigabitEthernet0/0
  Routing Information Sources:  
    Gateway         Distance      Last Update 
    192.168.1.1          110      00:01:15
    200.0.0.2            110      00:02:33
  Distance: (default is 110)
```

R2 showed Router ID 200.0.0.2 and the same two sources.

### PC1 to PC2:

PC1 can now reach PC2 with no loss on the first attempt:

```
C:\>ping 10.0.2.100

Pinging 10.0.2.100 with 32 bytes of data:

Reply from 10.0.2.100: bytes=32 time<1ms TTL=126
Reply from 10.0.2.100: bytes=32 time<1ms TTL=126
Reply from 10.0.2.100: bytes=32 time<1ms TTL=126
Reply from 10.0.2.100: bytes=32 time<1ms TTL=126

Ping statistics for 10.0.2.100:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

| From | To | Result | TTL |
|---|---|---|---|
| PC1 | 10.0.2.100 | 4/4 | 126 |

### The GRE-encapsulated ICMP packet in simulation mode:

![Simulation mode: the ICMP packet from PC1 arriving at R1, with the event list below and the Outbound PDU Details window showing the outer IP header, GRE header and inner IP header](images/lab46pt2.png)

I captured the moment the ICMP packet from PC1 reached R1, the first end of the tunnel (simulation time 0.002 sec, last device SW1, at device R1). The Outbound PDU Details window shows the packet as R1 sends it out: an outer IPv4 header, then a GRE header, then the original IPv4 header and ICMP data.

| Layer | Field | Value |
|---|---|---|
| Outer IPv4 | SRC IP | 100.0.0.2 (R1 G0/0/0) |
| Outer IPv4 | DST IP | 200.0.0.2 (R2 G0/0/0) |
| Outer IPv4 | PRO | 0x2f (47, GRE) |
| Outer IPv4 | TTL | 255 |
| Outer IPv4 | DSCP | 0x00 |
| GRE | Flags | 0 |
| GRE | Protocol type | 2048 (0x0800, IPv4) |
| Inner IPv4 | SRC IP | 10.0.1.100 (PC1) |
| Inner IPv4 | DST IP | 10.0.2.100 (PC2) |
| Inner IPv4 | PRO | 0x01 (ICMP) |
| Inner IPv4 | TTL | 127 |
| Inner IPv4 | DSCP | 0x00 |

The outer addresses are the WAN interface addresses, not the tunnel addresses (192.168.1.1 and 192.168.1.2). The tunnel addresses don't appear in this packet.

## Things to note
- The lab's instructions only mention the tunnel and OSPF. I added a static route on each router to the other router's WAN subnet, through the service provider router next to it, because the tunnel interfaces had no idea how to reach the physical WAN interface of the opposite tunnel endpoint. The starting-state routing tables show no route to the other side's WAN subnet on R1 or R2.
- `mtu 1476` appeared on both tunnel interfaces without me setting it.
- On R1, `Tunnel0` went to line protocol up as soon as I entered the tunnel destination, before I had configured anything on R2. I didn't look into why.
- I typed the OSPF `network` lines with host addresses (192.168.1.1, 10.0.1.1), and the running-config stored them as network addresses (192.168.1.0, 10.0.1.0).
- I didn't set a router ID. R1 used 192.168.1.1 and R2 used 200.0.0.2.
- The replies to PC1's ping came back with TTL 126, and the inner TTL was 127 at R1's outbound. I think the inner TTL only drops at R1 and R2 because SPR1 and SPR2 only look at the outer header, but I haven't tested it.
- I only captured the packet leaving R1. I didn't capture it at SPR1, SPR2, or R2.
