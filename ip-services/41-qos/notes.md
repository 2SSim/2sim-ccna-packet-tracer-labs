# QoS

- **Date:** 2026-12-09
- **Topic area:** IP services (QoS marking and queueing, DSCP values)
- **Difficulty:** Easy

## Objective
Configure QoS on R1 to mark HTTPS, HTTP, and ICMP traffic with different DSCP values and give each class a share of the bandwidth, apply it outbound on G0/0/0, then use simulation mode to see the DSCP value on packets leaving R1.

## Topology
![Starting-state topology with PC1 and SW1 on the left, R1 and R2 joined by a dashed WAN link in the middle, and SW2 and SRV1 on the right, all links green](images/lab41pt1.png)

PC1 sits behind SW1 and R1. R1 connects to R2 over a WAN link, and R2 connects to SRV1 through SW2. The screenshot was taken in the starting state.

## Starting state
Everything was preconfigured, with a default route on each router pointing at the other.

```
R1#show ip route
Gateway of last resort is 172.16.0.2 to network 0.0.0.0
C       172.16.0.0/30 is directly connected, GigabitEthernet0/0/0
L       172.16.0.1/32 is directly connected, GigabitEthernet0/0/0
C       192.168.0.0/24 is directly connected, GigabitEthernet0/0/1
L       192.168.0.1/32 is directly connected, GigabitEthernet0/0/1
S*   0.0.0.0/0 [1/0] via 172.16.0.2
```

SRV1 runs DNS, HTTP, and HTTPS. The DNS service has one A record, `$$im.com`, which points to SRV1's own address, 10.0.0.100.

Before configuring anything, I pinged the server name from PC1 in simulation mode:

```
C:\> ping $$im.com

Pinging 10.0.0.100 with 32 bytes of data:

Reply from 10.0.0.100: bytes=32 time=11ms TTL=126
Reply from 10.0.0.100: bytes=32 time<1ms TTL=126
Reply from 10.0.0.100: bytes=32 time<1ms TTL=126
Reply from 10.0.0.100: bytes=32 time<1ms TTL=126

Ping statistics for 10.0.0.100:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

I captured the moment R1 started forwarding the ICMP packet. The screenshot shows the topology, the event list below it, and a small window beside it with the outbound PDU details at R1.

![Simulation mode at R1 showing the topology, the event list, and the outbound PDU IPv4 header of the ICMP packet before QoS](images/lab41pt2.png)

The event is at 0.012 seconds, last device SW1, at device R1, type ICMP. In the IPv4 header, the DSCP field is 0x00, which is default forwarding (best effort). Packet Tracer doesn't show the ECN field.

## Key configuration

### Configuring class-maps, markings and bandwidth percentages:

Each class matches a protocol, sets a DSCP value, and reserves a share of the bandwidth. HTTPS gets 10% as a priority queue, HTTP gets a minimum of 10%, and ICMP gets a minimum of 5%. I typed `policy-map g0/0/0_out` once for each class, so it added a class to the same policy each time.

```
R1(config)# class-map HTTPS_MAP
R1(config-cmap)# match protocol https
R1(config-cmap)# exit
R1(config)# policy-map g0/0/0_out
R1(config-pmap)# class HTTPS_MAP
R1(config-pmap-c)# set ip dscp AF31
R1(config-pmap-c)# priority percent 10
R1(config-pmap-c)# exit
R1(config-pmap)# exit
R1(config)# class-map HTTP_MAP
R1(config-cmap)# match protocol http
R1(config-cmap)# exit
R1(config)# policy-map g0/0/0_out
R1(config-pmap)# class HTTP_MAP
R1(config-pmap-c)# set ip dscp AF32
R1(config-pmap-c)# bandwidth percent 10
R1(config-pmap-c)# exit
R1(config-pmap)# exit
R1(config)# class-map ICMP_MAP
R1(config-cmap)# match protocol icmp
R1(config-cmap)# exit
R1(config)# policy-map g0/0/0_out
R1(config-pmap)# class ICMP_MAP
R1(config-pmap-c)# set ip dscp CS2
R1(config-pmap-c)# bandwidth percent 5
R1(config-pmap-c)# exit
R1(config-pmap)# exit
```

### Applying the policy outbound on G0/0/0
```
R1(config)# interface gigabitethernet0/0/0
R1(config-if)# service-policy output g0/0/0_out
R1(config-if)# exit
R1(config)# exit
```

## Verification

### The running config:

Cropped to the relevant lines of the running config:

```
R1#show running-config
class-map match-all HTTPS_MAP
 match protocol https
class-map match-all HTTP_MAP
 match protocol http
class-map match-all ICMP_MAP
 match protocol icmp
!
policy-map g0/0/0_out
 class HTTPS_MAP
  priority percent 10
  set ip dscp af31
 class HTTP_MAP
  bandwidth percent 10
  set ip dscp af32
 class ICMP_MAP
  bandwidth percent 5
  set ip dscp cs2
!
interface GigabitEthernet0/0/0
 ip address 172.16.0.1 255.255.255.252
 service-policy output g0/0/0_out
```

### New DSCP markings for each traffic type:

For each test, I looked at the outbound PDU at R1, in the IPv4 header.

**ICMP:** I pinged `$$im.com` from PC1 again. This time the DSCP field showed a different value on R1's outbound packet, as the configuration says it should.

**HTTP:** I opened `http://$$im.com` on PC1. I captured the moment R1 started forwarding the TCP packet. The screenshot has the same layout as the earlier one.

![Simulation mode at R1 showing the topology, the event list, and the outbound PDU IPv4 header of the HTTP TCP packet after QoS](images/lab41pt3.png)

**HTTPS:** I opened `https://$$im.com` on PC1, and the DSCP field showed a different value again.

| Traffic | Protocol field | DSCP name | Decimal | Hex | Binary |
|---|---|---|---|---|---|
| Ping, before QoS | 0x01 (ICMP) | default | 0 | 0x00 | 000000 |
| Ping, after QoS | 0x01 (ICMP) | CS2 | 16 | 0x10 | 010000 |
| HTTP | 0x06 (TCP) | AF32 | 28 | 0x1c | 011100 |
| HTTPS | 0x06 (TCP) | AF31 | 26 | 0x1a | 011010 |

Other fields in those captures:

| Capture | Total length | Flags | TTL |
|---|---|---|---|
| Ping, before QoS | 128 | 0x0 | 127 |
| Ping, after QoS | 128 | 0x0 | 127 |
| HTTP | 44 | 0x2 (Don't Fragment) | 127 |
| HTTPS | 44 | 0x2 (Don't Fragment) | 127 |

All four were at the event at 0.012 seconds, last device SW1, at device R1. The source address is 192.168.0.10, and the destination is 10.0.0.100 in each one.

## Things to note
- The DSCP values match what I configured. The ping went from 0 (default) to 16 (CS2), HTTP is 28 (AF32), and HTTPS is 26 (AF31).
- I only looked at the packets as they left R1, not at R2 or SRV1, and only in the direction from PC1 to the server.
- The running config shows `match-all` on each class map, and lowercase `af31`, `af32` and `cs2`. I typed `match prot`, and it shows `match protocol`.
