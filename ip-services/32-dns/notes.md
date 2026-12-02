# DNS

- **Date:** 2026-12-01
- **Topic area:** IP services, DNS
- **Difficulty:** Easy

## Objective
Configure a default route on R1, point the three PCs and R1 at the DNS server 1.1.1.1, and add host entries on R1 for R1 and the PCs. Then, in simulation mode, ping youtube.com by name from PC1 and analyze the DNS messages.

## Topology
![Topology with two servers, youtube.com and 1.1.1.1, connected through an INTERNET cloud to R1 G0/0. R1 G0/1 connects through SW1 to PC1, PC2 and PC3.](images/lab32pt1.png)

R1 connects to the Internet on G0/0 and to the PCs through SW1 on G0/1. The INTERNET cloud is a router named INTERNET, with two servers behind it.


## Starting state
Outputs are cropped to the lines that matter.

R1 had no default route and no DNS server set:

```
R1# show ip route
Gateway of last resort is not set

     192.168.0.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.0.0/24 is directly connected, GigabitEthernet0/1
L       192.168.0.254/32 is directly connected, GigabitEthernet0/1
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, GigabitEthernet0/0
L       203.0.113.1/32 is directly connected, GigabitEthernet0/0
```

```
R1# show hosts
Default Domain is not set
Name/address lookup uses domain service
Name servers are 255.255.255.255

Host                      Port  Flags      Age Type   Address(es)
```

The INTERNET router was already configured, including a static route back to the PC LAN:

```
INTERNET# show ip route
S    192.168.0.0/24 [1/0] via 203.0.113.1
```

The PCs had their addresses and gateways but no DNS server. PC1 as an example (PC2 and PC3 matched, with `.2` and `.3`):

```
PC1> ipconfig /all
IPv4 Address....................: 192.168.0.1
Subnet Mask.....................: 255.255.255.0
Default Gateway.................: ::
                                  192.168.0.254
DNS Servers.....................: ::
                                  0.0.0.0
```

## Key configuration

### Default route config on R1:

```
R1# configure terminal
R1(config)# ip route 0.0.0.0 0.0.0.0 gigabitethernet0/0 203.0.113.2
```

### DNS server on the PCs:

On each PC, I opened Config > Global settings and typed 1.1.1.1 as the DNS server under the Gateway/DNS IPv4 settings.

### DNS server and host entries configured on R1:

Partway through, before adding the host entries, I tried to ping PC1 by name to see what would happen (the output is in Verification).

```
R1# configure terminal
R1(config)# ip domain lookup
R1(config)# ip name-server 1.1.1.1
R1(config)# ip host R1 192.168.0.254
R1(config)# ip host PC1 192.168.0.1
R1(config)# ip host PC2 192.168.0.2
R1(config)# ip host PC3 192.168.0.3
```

## Verification

### Default route:
```
R1# show ip route
Gateway of last resort is 203.0.113.2 to network 0.0.0.0

     192.168.0.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.0.0/24 is directly connected, GigabitEthernet0/1
L       192.168.0.254/32 is directly connected, GigabitEthernet0/1
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, GigabitEthernet0/0
L       203.0.113.1/32 is directly connected, GigabitEthernet0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```

### PCs using 1.1.1.1 as a DNS server:

All three PCs show 1.1.1.1 as the DNS server and resolve youtube.com. PC1 as an example:

```
PC1> ipconfig /all
DNS Servers.....................: ::
                                  1.1.1.1
```

```
PC1> nslookup youtube.com
Server: [1.1.1.1]
Address:  1.1.1.1

Non-authoritative answer:
Name:   youtube.com
Address:   172.217.6.78
```

| PC | DNS server | `nslookup youtube.com` |
|---|---|---|
| PC1 | 1.1.1.1 | 172.217.6.78 |
| PC2 | 1.1.1.1 | 172.217.6.78 |
| PC3 | 1.1.1.1 | 172.217.6.78 |

### R1 DNS server and host entries:

Before adding the host entries, pinging PC1 by name failed:

```
R1(config)# do ping PC1
Translating "PC1"...domain server (1.1.1.1)
% Unrecognized host or address or protocol not running.
```

After adding them:

```
R1# show hosts
Default Domain is not set
Name/address lookup uses domain service
Name servers are 1.1.1.1

Host                      Port  Flags      Age Type   Address(es)
PC1                       None  (perm, OK)  0   IP      192.168.0.1
PC2                       None  (perm, OK)  0   IP      192.168.0.2
PC3                       None  (perm, OK)  0   IP      192.168.0.3
R1                        None  (perm, OK)  0   IP      192.168.0.254
```

```
R1# ping PC1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.0.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

### Pinging youtube.com by name from PC1:

I pinged twice. The first attempt lost the first two requests. The second had no loss.

| Attempt | Result | TTL | Notes |
|---|---|---|---|
| 1 | 2/4 | 126 | First two requests timed out, first reply 10 ms |
| 2 | 4/4 | 126 | |

```
PC1> ping youtube.com
Pinging 172.217.6.78 with 32 bytes of data:

Request timed out.
Request timed out.
Reply from 172.217.6.78: bytes=32 time=10ms TTL=126
Reply from 172.217.6.78: bytes=32 time<1ms TTL=126

Ping statistics for 172.217.6.78:
    Packets: Sent = 4, Received = 2, Lost = 2 (50% loss),
```

I analyzed the second attempt in simulation mode. This capture shows the topology and the moment PC1 receives the DNS response from 1.1.1.1. The event list below the topology shows just the DNS query and response moving through the devices, and the window beside it shows the PDU information at PC1 with its OSI layer details.

![Packet Tracer simulation mode showing the topology, an event list with the DNS query and response, and the PDU window for PC1 receiving the DNS response from 1.1.1.1 with its OSI layer information.](images/lab32pt2.png)

The inbound PDU at PC1, just the UDP header, DNS header, DNS query, and DNS answer:

![Inbound PDU details at PC1 showing the UDP header, DNS header, DNS query and DNS answer for the response resolving youtube.com.](images/lab32pt3.png)

The response is a UDP packet from the DNS server's port to a client port on PC1:

| Section | Field | Value |
|---|---|---|
| UDP header | Source port | 53 (DNS server) |
| | Destination port | 1030 (PC1) |
| | Length | 0x003c (60 bytes) |
| | Checksum | 0 |
| DNS header | Transaction ID | 0xe94c |
| | QR | 1 (response) |
| | OPCODE | 0x1 |
| | RCODE | 0x0 (no error) |
| | QDCOUNT | 1 |
| | ANCOUNT | 1 |
| | NSCOUNT | 0 |
| | ARCOUNT | 0 |
| DNS query | Name | youtube.com |
| | Type | 1 (A record) |
| | Class | 1 (IN) |
| DNS answer | Name | youtube.com |
| | Type | 1 (A record) |
| | Class | 1 (IN) |
| | TTL | 86400 seconds (24 hours) |
| | Length | 4 (bytes, the size of an IPv4 address) |
| | IP | 172.217.6.78 |

The AA, TC, RD, RA, and Z fields were blank in the PDU window. The query block there also showed a TTL of 86400 and a length of 0.

## Things to note
- `ipconfig /displaydns` and `ipconfig /flushdns` don't work on Packet Tracer PCs, so I couldn't look at a DNS cache.
- The second ping from PC1 still sent a new DNS query. I think PC1 doesn't keep the earlier answer, but I couldn't check it because `/displaydns` doesn't work.
