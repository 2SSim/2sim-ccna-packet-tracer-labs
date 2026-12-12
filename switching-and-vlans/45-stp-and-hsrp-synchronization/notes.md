# STP & HSRP Synchronization

- **Date:** 2026-12-12
- **Topic area:** Switching and VLANs
- **Difficulty:** Easy

## Objective
Configure HSRP on the two distribution switches so that each one is the active router for one VLAN, and make the same switch the STP root for that VLAN, so the Layer 2 path and the Layer 3 gateway agree.

- VLAN 10: DSW1 is HSRP active and STP root; DSW2 is HSRP standby and secondary root.
- VLAN 20: DSW2 is HSRP active and STP root; DSW1 is HSRP standby and secondary root.

## Topology
![Starting-state topology: DSW1 and DSW2 linked on G1/0/3, each linked to both ASW1 and ASW2, PC1 on ASW1 in VLAN 10 and PC2 on ASW2 in VLAN 20](images/lab45pt1.png)

Two distribution switches (DSW1, DSW2) and two access switches (ASW1, ASW2). Each access switch has an uplink to each distribution switch, and the distribution switches are linked to each other. PC1 is in VLAN 10 on ASW1 and PC2 is in VLAN 20 on ASW2.

Both PCs already had their default gateways configured statically, so I used those addresses (10.0.10.254 and 10.0.20.254) as the HSRP virtual IPs.

## Starting state

The trunks (DSW G1/0/1 to G1/0/3, ASW G0/1 and G0/2) and the SVIs were already configured. HSRP wasn't:

```
DSW1#show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
DSW1#
```

DSW2 showed the same empty output.

STP was on its defaults, and DSW2 was the root for every VLAN. DSW1 for VLAN 10 (VLAN 20 and VLAN 1 looked the same):

```
DSW1#show spanning-tree
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    32778
             Address     0001.C912.B090
             Cost        4
             Port        3(GigabitEthernet1/0/3)

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     000C.856A.50BD
```

DSW2 for VLAN 10:

```
DSW2#show spanning-tree
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    32778
             Address     0001.C912.B090
             This bridge is the root

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0001.C912.B090

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Gi1/0/1          Desg FWD 4         128.1    P2p
Gi1/0/2          Desg FWD 4         128.2    P2p
Gi1/0/3          Desg FWD 4         128.3    P2p
```

On the access switches, PC1's VLAN 10 traffic left ASW1 towards DSW2, and PC2's VLAN 20 traffic left ASW2 towards DSW2:

```
ASW1#show spanning-tree
VLAN0010
Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Desg FWD 19        128.1    P2p
Gi0/1            Altn BLK 4         128.25   P2p
Gi0/2            Root FWD 4         128.26   P2p
```

```
ASW2#show spanning-tree
VLAN0020
Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Desg FWD 19        128.1    P2p
Gi0/1            Root FWD 4         128.25   P2p
Gi0/2            Altn BLK 4         128.26   P2p
```

## Key configuration

### On DSW1:

HSRP active for VLAN 10 (priority 150), standby for VLAN 20 (priority 50), preempt on both. STP root for VLAN 10 and secondary root for VLAN 20.

```
DSW1#configure terminal
DSW1(config)#interface vlan 10
DSW1(config-if)#standby 10 ip 10.0.10.254
DSW1(config-if)#standby 10 priority 150
DSW1(config-if)#standby 10 preempt
DSW1(config-if)#exit
DSW1(config)#interface vlan 20
DSW1(config-if)#standby 20 ip 10.0.20.254
DSW1(config-if)#standby 20 priority 50
DSW1(config-if)#standby 20 preempt
DSW1(config-if)#exit
DSW1(config)#spanning-tree vlan 10 root primary
DSW1(config)#spanning-tree vlan 20 root secondary
DSW1(config)#exit
```

### On DSW2:

The reverse: standby for VLAN 10 (priority 50), active for VLAN 20 (priority 150), preempt on both. Secondary root for VLAN 10 and STP root for VLAN 20.

```
DSW2#configure terminal
DSW2(config)#interface vlan 10
DSW2(config-if)#standby 10 ip 10.0.10.254
DSW2(config-if)#standby 10 priority 50
DSW2(config-if)#standby 10 preempt
DSW2(config-if)#exit
DSW2(config)#interface vlan 20
DSW2(config-if)#standby 20 ip 10.0.20.254
DSW2(config-if)#standby 20 priority 150
DSW2(config-if)#standby 20 preempt
DSW2(config-if)#exit
DSW2(config)#spanning-tree vlan 10 root secondary
DSW2(config)#spanning-tree vlan 20 root primary
DSW2(config)#exit
```

## Verification

### STP & HSRP on DSW1 
```
DSW1#show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Vl10        10   150 P Active   local           10.0.10.2       10.0.10.254    
Vl20        20   50  P Standby  10.0.20.2       local           10.0.20.254    
```

The `root primary` and `root secondary` commands showed up in the running-config as fixed priorities:

```
spanning-tree mode pvst
spanning-tree vlan 10 priority 24576
spanning-tree vlan 20 priority 28672
```

```
DSW1#show spanning-tree
VLAN0010
  Root ID    Priority    24586
             Address     000C.856A.50BD
             This bridge is the root

  Bridge ID  Priority    24586  (priority 24576 sys-id-ext 10)
             Address     000C.856A.50BD

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Gi1/0/1          Desg FWD 4         128.1    P2p
Gi1/0/2          Desg FWD 4         128.2    P2p
Gi1/0/3          Desg FWD 4         128.3    P2p

VLAN0020
  Root ID    Priority    24596
             Address     0001.C912.B090
             Cost        4
             Port        3(GigabitEthernet1/0/3)

  Bridge ID  Priority    28692  (priority 28672 sys-id-ext 20)
             Address     000C.856A.50BD

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Gi1/0/1          Desg FWD 4         128.1    P2p
Gi1/0/2          Desg FWD 4         128.2    P2p
Gi1/0/3          Root FWD 4         128.3    P2p
```

### STP & HSRP on DSW2:
```
DSW2#show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Vl10        10   50  P Standby  10.0.10.1       local           10.0.10.254    
Vl20        20   150 P Active   local           10.0.20.1       10.0.20.254    
```

```
spanning-tree mode pvst
spanning-tree vlan 20 priority 24576
spanning-tree vlan 10 priority 28672
```

```
DSW2#show spanning-tree
VLAN0010
  Root ID    Priority    24586
             Address     000C.856A.50BD
             Cost        4
             Port        3(GigabitEthernet1/0/3)

  Bridge ID  Priority    28682  (priority 28672 sys-id-ext 10)
             Address     0001.C912.B090

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Gi1/0/1          Desg FWD 4         128.1    P2p
Gi1/0/2          Desg FWD 4         128.2    P2p
Gi1/0/3          Root FWD 4         128.3    P2p

VLAN0020
  Root ID    Priority    24596
             Address     0001.C912.B090
             This bridge is the root

  Bridge ID  Priority    24596  (priority 24576 sys-id-ext 20)
             Address     0001.C912.B090

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Gi1/0/1          Desg FWD 4         128.1    P2p
Gi1/0/2          Desg FWD 4         128.2    P2p
Gi1/0/3          Desg FWD 4         128.3    P2p
```

### Result
The HSRP active switch and the STP root match in both VLANs:

| VLAN | HSRP active | STP root | HSRP standby | STP secondary root |
|---|---|---|---|---|
| 10 | DSW1 | DSW1 | DSW2 | DSW2 |
| 20 | DSW2 | DSW2 | DSW1 | DSW1 |

## Things to note
- At the start, every VLAN had the default priority, and DSW2 was the root. Its bridge address (0001.C912.B090) is lower than DSW1's (000C.856A.50BD).
- `spanning-tree vlan 10 root primary` and `root secondary` aren't stored as those commands. The running-config shows fixed priorities instead: 24576 for the primary root and 28672 for the secondary root.
- While DSW1 was the only switch configured, its console log showed it going Standby and then Active for both VLAN 10 and VLAN 20. Once DSW2 was configured, `show standby brief` showed DSW1 as Standby for VLAN 20 (priority 50) and DSW2 as Active (priority 150).
- On DSW2, VLAN 10 went straight to Standby in the log because DSW1 was already active there.
- I only configured the distribution switches. ASW1 and ASW2 and the PCs were left as they were.
- I also set `logging synchronous` on the console line of both switches, so log messages don't interrupt what I'm typing.
