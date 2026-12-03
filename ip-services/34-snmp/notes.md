# SNMP

- **Date:** 2026-12-03
- **Topic area:** IP services (SNMP communities, Get and Set from a MIB browser)
- **Difficulty:** Easy

## Objective
Set up SNMP read-only and read/write communities on R1, then use the MIB Browser on PC1 to read information from R1 with SNMP Get messages and change its hostname with an SNMP Set message.

## Topology
![Starting-state topology with R1 on the left, SW1 in the middle and PC1 on the right, all joined by green links](images/lab34pt1.png)

One LAN: R1, SW1 and PC1 on 192.168.1.0/24. The screenshot was taken in the starting state.

The lab warns that SNMP functionality is very limited in Packet Tracer.

## Starting state
SNMP was not enabled on R1. SW1 printed the same message.

```
R1# show snmp
%SNMP agent not enabled
```

R1's only configured interface was G0/0, and the routing table had only the connected and local routes for 192.168.1.0/24.

```
R1# show ip interface brief
GigabitEthernet0/0     192.168.1.254   YES manual up                    up 
GigabitEthernet0/1     unassigned      YES unset  administratively down down 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

## Key configuration

### SNMP communities on R1:

Cisco1 is the read-only community, and Cisco2 is the read/write community.

```
R1(config)# snmp-server community Cisco1 ro
%SNMP-5-WARMSTART: SNMP agent on host R1 is undergoing a warm start
R1(config)# snmp-server community Cisco2 rw
```

The warm start message appeared after the first command only.

## Verification

### Communities:

Cropped to the SNMP lines of the running config:

```
R1# show running-config
snmp-server community Cisco1 RO
snmp-server community Cisco2 RW
```

`show snmp` printed nothing after this, whereas before it printed `%SNMP agent not enabled`.

### SNMP Get from PC1:

The `snmp-server host` command isn't supported in Packet Tracer, so I used the MIB Browser on PC1 instead. I opened PC1 > Desktop > MIB Browser and typed R1's address, 192.168.1.254, in the Address field. In the Advanced window, I filled in the read community (Cisco1) and the write community (Cisco2). Both fields hide what you type, like password fields. I picked v2 in the SNMP Version dropdown.

The MIB Tree has four groups: router_std MIBs, router_advip MIBs, switch_L2 MIBs, and switch_multilayer MIBs. I only used router_std MIBs. I clicked each relevant object in the tree, which filled in the OID, chose Get in the Operations dropdown, and clicked GO.

In the trees below, ↓ is a branch I expanded and → is a branch I left collapsed. This is the system group:

```
↓MIB Tree
  ↓router_std MIBs
    ↓.iso
      ↓.org
        ↓.dod
          ↓.internet
            ↓.mgmt
              ↓.mib-2
                ↓.system
                  .sysDescr
                  .sysObjectID
                  .sysUptime
                  .sysContact
                  .sysName
                  .sysLocation
                → .interfaces
                → .ip
                → .ospf
                → .rip2
            → .private
  ↓router_advip MIBs
  ↓switch_L2 MIBs
  ↓switch_multilayer MIBs
```

| Question | Object | Result | Type |
|---|---|---|---|
| How long has R1 been running? | .sysUptime (.1.3.6.1.2.1.1.3.0) | 17 hours 1 minutes 3 seconds | TimeTicks |
| What is R1's hostname? | .sysName (.1.3.6.1.2.1.1.5.0) | R1 | OctetString |

This is the screenshot of the sysUpTime Get. It shows the MIB Browser with the single GetResponse for system uptime.

![MIB Browser on PC1 showing a Get on .1.3.6.1.2.1.1.3.0 against 192.168.1.254 with the result 17 hours 1 minutes 3 seconds](images/lab34pt2.png)

In the object details pane under the tree, Syntax, Access, and Description were blank for sysUpTime.

For the interface count, I opened .interfaces under .mib-2:

```
↓MIB Tree
  ↓router_std MIBs
    ↓.iso
      ↓.org
        ↓.dod
          ↓.internet
            ↓.mgmt
              ↓.mib-2
                → .system
                ↓.interfaces
                  .ifNumber
                  → .ifTable
                → .ip
                → .ospf
                → .rip2
            → .private
  ↓router_advip MIBs
  ↓switch_L2 MIBs
  ↓switch_multilayer MIBs
```

| Question | Object | Result | Type |
|---|---|---|---|
| How many interfaces does R1 have? | .ifNumber (.1.3.6.1.2.1.2.1.0) | 4 | Integer |

For the interface names, I expanded .ifTable and .ifEntry and picked .ifDescr:

```
↓MIB Tree
  ↓router_std MIBs
    ↓.iso
      ↓.org
        ↓.dod
          ↓.internet
            ↓.mgmt
              ↓.mib-2
                → .system
                ↓.interfaces
                  .ifNumber
                  ↓.ifTable
                    ↓.ifEntry
                      .ifIndex
                      .ifDescr
                      .ifType
                      .ifMtu
                      .ifSpeed
                      .ifPhysAddress
                      .ifAdminStatus
                      .ifOperStatus
                → .ip
                → .ospf
                → .rip2
            → .private
  ↓router_advip MIBs
  ↓switch_L2 MIBs
  ↓switch_multilayer MIBs
```

That returned four rows:

| OID | Value | Type |
|---|---|---|
| .1.3.6.1.2.1.2.2.1.2.1 | Vlan1 | OctetString |
| .1.3.6.1.2.1.2.2.1.2.2 | GigabitEthernet0/0 | OctetString |
| .1.3.6.1.2.1.2.2.1.2.3 | GigabitEthernet0/1 | OctetString |
| .1.3.6.1.2.1.2.2.1.2.4 | GigabitEthernet0/2 | OctetString |

I only ran Get on those four objects. The other things I could see in the tree but did not query are:

- under .system: sysDescr, sysObjectID, sysContact and sysLocation
- under .ifEntry: ifIndex, ifType, ifMtu, ifSpeed, ifPhysAddress, ifAdminStatus and ifOperStatus
- the collapsed branches: .ip, .ospf, .rip2 and .private

### SNMP Set from PC1:

I chose Set in the Operations dropdown, and a small SNMP Set window appeared with an empty OID field, a Data Type dropdown, and an empty Value field. I clicked .sysName in the tree, selected Set again, and the OID field filled in as .1.3.6.1.2.1.1.5.0. I picked OctetString as the data type, typed `Router1` as the value, clicked OK, and then GO in the main window.

The result table showed:

| Name/OID | Value | Type |
|---|---|---|
| .1.3.6.1.2.1.1.5.0 (.iso.org.dod.internet.mgmt.mib-2.system.sysName.0) | Router1 | OctetString |

On R1, the change had already taken effect. The prompt had become `Router1>` because the hostname changed, so I typed `enable` to get back to privileged EXEC:

```
Router1> enable
Router1# show running-config | include hostname
hostname Router1
```

## Where I struggled
The lab was easy, but it took a bit of exploration to figure out how the MIB Browser worked.

## Things to note
- The first `snmp-server community` command printed a warm start message, and the second did not.
- I typed `ro` and `rw`, and the running config shows `RO` and `RW`.
- `show snmp` printed `%SNMP agent not enabled` before the communities existed and nothing after. I didn't look into why.
- sysUptime returned 17 hours 1 minutes 3 seconds, even though the warm start message appeared when I entered the first community command. I didn't look into how those two relate.
- `ifNumber` returned 4, and the four `ifDescr` rows match the four interfaces in `show ip interface brief`. Vlan1 is first in the SNMP table and last in `show ip interface brief`.
- The Set changed R1's hostname immediately.
