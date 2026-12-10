# Port Security

- **Date:** 2026-12-10
- **Topic area:** Basic Network Security
- **Difficulty:** Easy

## Objective
Configure port security on SW1's PC ports (shutdown mode, one address, aging) and on SW2's link to SW1 (restrict mode, four addresses, sticky learning), then trigger a violation on each switch and see what each one does.

## Topology
![Starting-state topology: PC1, PC2 and PC3 on SW1 F0/1 to F0/3, SW1 G0/1 to SW2 G0/1, SW2 G0/2 to R1 G0/0, all on 10.0.0.0/24](images/lab42pt1.png)

One LAN, 10.0.0.0/24. The three PCs connect to SW1, SW1 connects to SW2, and SW2 connects to R1, which is the default gateway. All links were up at the start. All three PCs use 10.0.0.254 as their default gateway.

## Starting state
Neither switch had port security configured:

```
SW1#show port-security
SW1#
```

SW2 gave the same empty output. Both switches had `no spanning-tree vlan 1` already in their running-config, and Vlan 1 was shut on both. R1 had `no cdp run`.

Interfaces that were up at the start:

```
SW1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/1        unassigned      YES manual up                    up 
FastEthernet0/2        unassigned      YES manual up                    up 
FastEthernet0/3        unassigned      YES manual up                    up 
GigabitEthernet0/1     unassigned      YES manual up                    up 
```

```
SW2#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/1     unassigned      YES manual up                    up 
GigabitEthernet0/2     unassigned      YES manual up                    up 
```

```
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     10.0.0.254      YES manual up                    up 
```

PC1's addressing (PC2 and PC3 matched apart from their address and MAC):

```
C:\>ipconfig /all

FastEthernet0 Connection:(default port)

   Physical Address................: 0001.0001.0001
   IPv4 Address....................: 10.0.0.1
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     10.0.0.254
```

## Key configuration

### Port security config on SW1:

Shutdown mode, one address, no sticky learning, aging time of one hour (60 minutes).

```
SW1#configure terminal
SW1(config)#interface range fastethernet0/1 - 3
SW1(config-if-range)#switchport mode access
SW1(config-if-range)#switchport port-security
SW1(config-if-range)#switchport port-security violation shutdown
SW1(config-if-range)#switchport port-security maximum 1
SW1(config-if-range)#switchport port-security aging time 60
SW1(config-if-range)#exit
SW1(config)#exit
```

### Port security config on SW2:

Restrict mode, four addresses, sticky learning.

```
SW2(config)#interface gigabitethernet0/1
SW2(config-if)#switchport mode access
SW2(config-if)#switchport port-security
SW2(config-if)#switchport port-security violation restrict
SW2(config-if)#switchport port-security maximum 4
SW2(config-if)#switchport port-security mac-address sticky
SW2(config-if)#exit
SW2(config)#exit
```

### Triggering a violation on SW1:

On PC1, I went to Config > FastEthernet0 and changed the MAC address from 0001.0001.0001 to 0001.0001.000D.

### Triggering a violation on SW2:

I left PC1's MAC as 0001.0001.000D and re-enabled SW1's F0/1 so it would learn the new MAC. In practice, this is a bad idea, because before re-enabling the interface you'd need to disconnect the foreign host, but I did it so I could see a violation on SW2.

```
SW1#configure terminal
SW1(config)#interface fastethernet0/1
SW1(config-if)#shutdown
SW1(config-if)#no shutdown
SW1(config-if)#exit
SW1(config)#exit
```

## Verification

### Port security on SW1:

The interface config in the running-config:

```
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security aging time 60
```

F0/2 and F0/3 matched.

```
SW1#show port-security
Secure Port MaxSecureAddr CurrentAddr SecurityViolation Security Action
               (Count)       (Count)        (Count)
--------------------------------------------------------------------
        Fa0/1        1          0                 0         Shutdown
        Fa0/2        1          0                 0         Shutdown
        Fa0/3        1          0                 0         Shutdown
----------------------------------------------------------------------
```

```
SW1#show port-security interface fastethernet0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 60 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 0
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0000.0000.0000:0
Security Violation Count   : 0
```

F0/2 and F0/3 showed the same.

### Port security on SW2:

Right after configuring it, SW2 had already learned one sticky address on G0/1, before I had pinged from any PC:

```
interface GigabitEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 4
 switchport port-security mac-address sticky 
 switchport port-security violation restrict 
 switchport port-security mac-address sticky 0060.471C.1D19
```

```
SW2#show port-security interface gigabitethernet0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Restrict
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 4
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 0060.471C.1D19:1
Security Violation Count   : 0
```

### Letting SW2 learn the PCs' MACs:

I pinged the default gateway from each PC so SW2 would learn their MACs through sticky learning.

| From | To | Result | TTL | Notes |
|---|---|---|---|---|
| PC1 | 10.0.0.254 | 4/4 | 255 | No loss on the first attempt |
| PC2 | 10.0.0.254 | 4/4 | 255 | Same as PC1 |
| PC3 | 10.0.0.254 | 4/4 | 255 | Same as PC1 |

```
C:\>ping 10.0.0.254

Pinging 10.0.0.254 with 32 bytes of data:

Reply from 10.0.0.254: bytes=32 time=21ms TTL=255
Reply from 10.0.0.254: bytes=32 time<1ms TTL=255
Reply from 10.0.0.254: bytes=32 time<1ms TTL=255
Reply from 10.0.0.254: bytes=32 time<1ms TTL=255

Ping statistics for 10.0.0.254:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

SW2's G0/1 afterwards:

```
interface GigabitEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 4
 switchport port-security mac-address sticky 
 switchport port-security violation restrict 
 switchport port-security mac-address sticky 0001.0001.0001
 switchport port-security mac-address sticky 0002.0002.0002
 switchport port-security mac-address sticky 0003.0003.0003
 switchport port-security mac-address sticky 0060.471C.1D19
```

```
SW2#show port-security
Secure Port MaxSecureAddr CurrentAddr SecurityViolation Security Action
               (Count)       (Count)        (Count)
--------------------------------------------------------------------
       Gig0/1        4          4                 0         Restrict
----------------------------------------------------------------------
```

```
SW2#show port-security interface gigabitethernet0/1
Maximum MAC Addresses      : 4
Total MAC Addresses        : 4
Sticky MAC Addresses       : 4
Last Source Address:Vlan   : 0060.471C.1D19:1
Security Violation Count   : 0
```

All four slots on G0/1 were now full.

### Violation on SW1:

**Prediction** = SW1's F0/1 will be disabled immediately.

PC1 with its new MAC:

```
C:\>ipconfig /all

FastEthernet0 Connection:(default port)

   Physical Address................: 0001.0001.000D
   IPv4 Address....................: 10.0.0.1
```

```
C:\>ping 10.0.0.254

Pinging 10.0.0.254 with 32 bytes of data:

Request timed out.
Request timed out.
Request timed out.
Request timed out.

Ping statistics for 10.0.0.254:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

SW1's console:

```
%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to administratively down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to down
%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/1, putting Fa0/1 in err-disable state.
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 0001.0001.000D on port FastEthernet0/1.
```

```
SW1#show port-security interface fastethernet0/1
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
Aging Time                 : 60 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 0
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0001.0001.000D:1
Security Violation Count   : 1
```

The interface was error-disabled immediately because of the violation, as I predicted.

### After re-enabling SW1 F0/1:

```
%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to up
```

```
SW1(config-if)#do show port-security interface fastethernet0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 60 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0001.0001.000D:1
Security Violation Count   : 0
```

SW1 has now, unfortunately, authorized 0001.0001.000D.

### Violation on SW2:

**Prediction** = SW2's G0/1 violation count will go up by 1.

```
SW2#%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 0001.0001.000D on port GigabitEthernet0/1.
```

```
SW2#show port-security interface gigabitethernet0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Restrict
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 4
Total MAC Addresses        : 4
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 4
Last Source Address:Vlan   : 0060.471C.1D19:1
Security Violation Count   : 1
```

The count went up by 1 as I predicted. Unlike SW1, SW2 kept G0/1 up (Secure-up) and logged the violation.

## Things to note
- `violation shutdown` and `maximum 1` don't appear in SW1's running-config, but `show port-security` shows Shutdown and 1, so both took effect. I think they're hidden because they're the default values.
- SW2 learned 0060.471C.1D19 on G0/1 before any PC sent traffic. It's the MAC of SW1's own G0/1:

  ```
  SW1#show interfaces gigabitethernet0/1
  GigabitEthernet0/1 is up, line protocol is up (connected)
    Hardware is Lance, address is 0060.471c.1d19 (bia 0060.471c.1d19)
  ```

  Because SW1's MAC took one of the four slots, G0/1 was full once the three PCs had pinged, so PC1's new MAC was a fifth address.
- Sticky addresses were written into the running-config as soon as they were learned, as `switchport port-security mac-address sticky` lines.
- When F0/1 was error-disabled, the log said "changed state to administratively down" even though I didn't shut it. `show port-security` showed Secure-shutdown and Total MAC Addresses dropped to 0.
- After `shutdown` and `no shutdown` on F0/1, the violation count reset to 0, and the port learned the new MAC.
- SW2's Aging Time showed 0 mins. I didn't set an aging time there.
- When I was done, I disabled the relevant links, changed PC1's MAC back to 0001.0001.0001, and enabled the links again.
