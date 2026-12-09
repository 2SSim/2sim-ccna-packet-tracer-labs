# Voice VLANs

- **Date:** 2026-12-09
- **Topic area:** Switching and VLANs (voice VLANs on access ports, router-on-a-stick, VLAN tagging)
- **Difficulty:** Easy

## Objective
Put the PC ports and the phone ports of SW1 into a data VLAN and a voice VLAN, set up router-on-a-stick between SW1 and R1, then use simulation mode to see whether a PC-to-PC ping and a phone-to-phone call are tagged with a VLAN ID.

## Topology
![Starting-state topology with PC1 and PC2 each connected to an IP phone, both phones connected to SW1, and SW1 connected to R1 with a red indicator near R1 F0/0](images/lab40pt1.png)

Each PC is plugged into an IP phone, and each phone is plugged into SW1. SW1 connects to R1 F0/0. The screenshot was taken in the starting state, which is why the SW1 to R1 link is red. The lab says the telephony configuration on R1 is not relevant to the CCNA and was preconfigured.


PH1 is ephone 2, and PH2 is ephone 1 in R1's config, so PH1's number is 2020, and PH2's is 2010.

## Starting state
R1's interfaces were all shut down with no addresses and no routes. SW1 had every port in VLAN 1, and `show interfaces trunk` printed nothing. G1/0/2 and G1/0/3 were up because the phones were connected, and G1/0/1 was down.

```
R1#show ip interface brief
FastEthernet0/0        unassigned      YES unset  administratively down down 
FastEthernet0/1        unassigned      YES unset  administratively down down 

SW1#show ip interface brief
GigabitEthernet1/0/1   unassigned      YES NVRAM  down                  down 
GigabitEthernet1/0/2   unassigned      YES NVRAM  up                    up 
GigabitEthernet1/0/3   unassigned      YES NVRAM  up                    up 
```

The telephony settings that were already on R1, cropped to the relevant lines:

```
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp pool VOICE
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 option 150 ip 192.168.20.1
telephony-service
 max-ephones 2
 max-dn 2
 ip source-address 192.168.20.1 port 2000
ephone-dn 1
 number 2010
ephone-dn 2
 number 2020
ephone 1
 mac-address 0001.437B.4124
 type 7960
 button 1:1
ephone 2
 mac-address 00D0.D357.40D9
 type 7960
 button 1:2
```

## Key configuration

### Access and voice VLAN config on SW1:

Each phone port is an access port in VLAN 10 with VLAN 20 as the voice VLAN. VLANs 10 and 20 didn't exist yet, and SW1 created them when I used them.

```
SW1(config)# interface gigabitethernet1/0/3
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
% Access VLAN does not exist. Creating vlan 10
SW1(config-if)# switchport voice vlan 20
% Voice VLAN does not exist. Creating vlan 20
SW1(config-if)# exit
SW1(config)# interface gigabitethernet1/0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# switchport voice vlan 20
SW1(config-if)# exit
```

### ROAS config:

On R1, one subinterface per VLAN:

```
R1(config)# interface fastethernet0/0
R1(config-if)# no shutdown
%LINK-5-CHANGED: Interface FastEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up

R1(config-if)# interface fastethernet0/0.1
%LINK-3-UPDOWN: Interface FastEthernet0/0.1, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0.1, changed state to up

R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
R1(config-subif)# exit
R1(config)# interface fastethernet0/0.2
%LINK-3-UPDOWN: Interface FastEthernet0/0.2, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0.2, changed state to up

R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
R1(config-subif)# exit
```

On SW1, the port to R1 becomes a trunk that only allows VLANs 10 and 20:

```
SW1(config)# interface gigabitethernet1/0/1
SW1(config-if)# switchport mode trunk
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to up

SW1(config-if)# switchport trunk allowed vlan 10,20
SW1(config-if)# exit
```

## Verification

### VLANs on SW1:

Cropped to the relevant lines of the running config (G1/0/3 matched G1/0/2):

```
SW1#show running-config
interface GigabitEthernet1/0/2
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
```

Cropped to VLANs 10 and 20 in `show vlan brief`. G1/0/2 and G1/0/3 are no longer listed under VLAN 1.

```
SW1#show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
10   VLAN0010                         active    Gig1/0/2, Gig1/0/3
20   VLAN0020                         active    Gig1/0/2, Gig1/0/3
```

### Router-on-a-stick:

Cropped to the relevant lines:

```
R1#show running-config
interface FastEthernet0/0
 no ip address
interface FastEthernet0/0.1
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface FastEthernet0/0.2
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

R1#show ip interface brief
FastEthernet0/0        unassigned      YES unset  up                    up 
FastEthernet0/0.1      192.168.10.1    YES manual up                    up 
FastEthernet0/0.2      192.168.20.1    YES manual up                    up 

R1#show ip route
Gateway of last resort is not set
C       192.168.10.0/24 is directly connected, FastEthernet0/0.1
L       192.168.10.1/32 is directly connected, FastEthernet0/0.1
C       192.168.20.0/24 is directly connected, FastEthernet0/0.2
L       192.168.20.1/32 is directly connected, FastEthernet0/0.2
```

```
SW1#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig1/0/1    on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig1/0/1    10,20

Port        Vlans allowed and active in management domain
Gig1/0/1    10,20

Port        Vlans in spanning tree forwarding state and not pruned
Gig1/0/1    10,20
```

G1/0/1 is now up and up in `show ip interface brief` on SW1.

### Pinging from PC1 to PC2 in simulation mode:

**Prediction** = The frame will be untagged, because SW1 G1/0/2 and G1/0/3 are access ports.

I captured the moment PC2 received the first ICMP request. The screenshot shows the topology, the event list below it, and a small window beside the event list with the Ethernet header from the inbound PDU details.

![Simulation mode at PC2 showing the topology, the event list, and the inbound PDU Ethernet header of the first ICMP request](images/lab40pt2.png)

The event is at 0.004 seconds, last device PH2, at device PC2, type ICMP. The path is PC1, PH1, SW1, PH2, PC2.

| Field | Value |
|---|---|
| DEST ADDR | 0010.1132.15D3 (PC2's MAC) |
| SRC ADDR | 0090.2B3A.7B48 (PC1's MAC) |
| TYPE | 0x0800 |
| Data | IPv4 and ICMP, 192.168.10.11 to 192.168.10.12 |

The frame is untagged. The EtherType 0x0800 comes straight after the source MAC, with no 802.1Q tag in between. That matches my prediction.

### Call from PH2 to PH1 in simulation mode:

**Prediction** = The traffic will be tagged, because traffic on voice VLANs is always tagged on access ports.

I dialled PH1's number, 2020, on PH2. I captured the inbound PDU at PH1 with the same layout as before: topology, event list, and the Ethernet header window.

![Simulation mode at PH1 showing the topology, the event list, and the inbound PDU Ethernet 802.1q header of the call signalling](images/lab40pt3.png)

The event is at 0.008 seconds, last device SW1, at device PH1, type SCCP. The PDU is shown as an `Ethernet 802.1q` frame.

| Field | Value |
|---|---|
| DEST ADDR | 00D0.D357.40D9 |
| SRC ADDR | 000B.BEAA.1E01 |
| TPID | 0x8100 |
| TCI | 0x0014, which is 20 in decimal |
| Type | 0x1 |
| Data | IPv4 and SCCP over TCP (protocol 0x06), 192.168.20.1 to 192.168.20.11 |

The frame has an 802.1Q tag, and the tag is VLAN 20. That matches my prediction.

| Test | Tagged? | VLAN in the tag |
|---|---|---|
| PC1 to PC2 ICMP request, as it arrived at PC2 | No | none |
| Call signalling, as it arrived at PH1 | Yes | 20 |

## Things to note
- I only looked at the ping frame as it arrived at PC2, not at the other hops, so I only know it was untagged on the last hop.
- The destination MAC in that frame, 00D0.D357.40D9, is the MAC under ephone 2 in R1's config, which fits PH1 being ephone 2. The source MAC, 000B.BEAA.1E01 must belong to PH2.
