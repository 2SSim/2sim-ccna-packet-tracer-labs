# SSH

- **Date:** 2026-12-05
- **Topic area:** IP services (SSH remote access, console and VTY line security, VTY access-class)
- **Difficulty:** Easy

## Objective
Configure a newly added switch (SW2) from its console, then secure its console line, turn on SSH for remote access with local authentication and a 5-minute timeout, allow SSH only, and limit access to PC1 only.

## Topology
![Starting-state topology with R1 and R2 joined by a dashed WAN link, SW1 and PC1 on the left, SW2 on the right, and Laptop1 in the upper right with no connection](images/lab36pt1.png)

Two routers joined by a WAN link on 10.0.0.0/30. R1 has a LAN with SW1 and PC1, and R2 has a LAN with SW2. Laptop1 starts unconnected. The screenshot was taken in the starting state.


R1 and R2 each already had a default route pointing at the other.

## Starting state
SW2 was unconfigured: default hostname, Vlan1 shut down, no login on the console line, and no SSH.

```
Switch#show ip interface brief
Vlan1                  unassigned      YES manual administratively down down

Switch#show ip ssh
SSH Disabled - version 1.99
%Please create RSA keys (of atleast 768 bits size) to enable SSH v2.
Authentication timeout: 120 secs; Authentication retries: 3
```

R2 and SW1 printed the same `SSH Disabled - version 1.99` message. R1 printed this:

```
R1#show ip ssh
SSH Enabled - version 1.5
Authentication timeout: 120 secs; Authentication retries: 3
```

## Key configuration

### Basic config of SW2 from the console:

I connected Laptop1 (RS-232 port) to SW2's console port with a rollover cable. On Laptop1, I went to Desktop > Terminal > Port configuration and clicked OK with the default settings, then configured SW2 from there. The default gateway is R2's LAN address.

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2
SW2(config)# enable secret ccna
SW2(config)# username 2SSim secret ccna
SW2(config)# interface vlan 1
SW2(config-if)# ip address 192.168.2.253 255.255.255.0
SW2(config-if)# no shutdown

%LINK-3-UPDOWN: Interface Vlan1, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up

SW2(config-if)# exit
SW2(config)# ip default-gateway 192.168.2.254
SW2(config)# exit
```

### Console line security:

Local user authentication and a 5-minute exec timeout (the command takes minutes then seconds, so `5 0`).

```
SW2# configure terminal
SW2(config)# line console 0
SW2(config-line)# login local
SW2(config-line)# exec-timeout 5 0
SW2(config-line)# exit
SW2(config)# exit
```

### SSH config on SW2:

I generated 2048 bit keys, set SSH version 2, wrote an ACL that only permits PC1 (192.168.1.1) to port 22, and applied it to all 16 VTY lines with local login, a 5-minute timeout, and SSH as the only transport.

```
SW2# configure terminal
SW2(config)# ip domain-name $$imPT.com
SW2(config)# crypto key generate rsa
The name for the keys will be: SW2.$$imPT.com
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 2048
% Generating 2048 bit RSA keys, keys will be non-exportable...[OK]

SW2(config)# ip ssh version 2
*Feb 28 17:20:11.434: %SSH-5-ENABLED: SSH 2 has been enabled
SW2(config)# access-list 111 permit tcp 192.168.1.1 0.0.0.0 any eq 22
SW2(config)# line vty 0 15
SW2(config-line)# login local
SW2(config-line)# exec-timeout 5 0
SW2(config-line)# transport input ssh
SW2(config-line)# access-class 111 in
SW2(config-line)# exit
SW2(config)# exit
```

## Verification

### Basic configuration:

Cropped to the relevant lines of the running config:

```
SW2#show running-config
hostname SW2
enable secret 5 $1$mERr$Bok4KDfVutXOJolNq009M/
username 2SSim secret 5 $1$mERr$Bok4KDfVutXOJolNq009M/
interface Vlan1
 ip address 192.168.2.253 255.255.255.0
ip default-gateway 192.168.2.254

SW2#show ip interface brief
Vlan1                  192.168.2.253   YES manual up                    up
```

### Console line:

I exited the console session and logged back in. It asked for the username and password, and then for the enable password.

```
SW2#exit

SW2 con0 is now available

Press RETURN to get started.

User Access Verification

Username: 2SSim
Password: 

SW2>enable
Password: 
SW2#
```

Cropped to the console lines of the running config:

```
line con 0
 login local
 exec-timeout 5 0
```

### SSH configuration:

Cropped to the relevant lines of the running config. `line vty 5 15` matched `line vty 0 4`.

```
SW2#show running-config
ip ssh version 2
ip domain-name $$imPT.com
access-list 111 permit tcp host 192.168.1.1 any eq 22
line vty 0 4
 access-class 111 in
 exec-timeout 5 0
 login local
 transport input ssh
```

```
SW2#show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3
```

### Testing from R1 and PC1:

I pinged SW2's address from both, then tried SSH.

| From | Test | Result |
|---|---|---|
| R1 | `ping 192.168.2.253`, first attempt | `..!!!`, 3/5, 60% |
| R1 | `ping 192.168.2.253`, second attempt | `!!!!!`, 5/5, 100% |
| PC1 | `ping 192.168.2.253` | 4/4, 0% loss, TTL 253 |
| R1 | `ssh -l 2SSim 192.168.2.253` | `% Connection refused by remote host` |
| PC1 | `ssh -l 2SSim 192.168.2.253` | password prompt, then logged in to `SW2>` |

```
R1#ssh -l 2SSim 192.168.2.253

% Connection refused by remote host
R1#
```

```
C:\>ssh -l 2SSim 192.168.2.253

Password: 

SW2>enable
Password: 
SW2#show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3
SW2#exit

[Connection to 192.168.2.253 closed by foreign host]
C:\>
```

## Things to note
- The `%SSH-5-ENABLED` message appeared after `ip ssh version 2`, not after the key was generated.
- I typed the ACL as `192.168.1.1 0.0.0.0` and the router shows `host 192.168.1.1`.
- The pings from PC1 and R1 both succeeded, so SW2 can reply to hosts on other subnets. R1's ping to SW2 worked, but SSH from R1 was refused.
- R1's SSH attempt was refused. R1 isn't 192.168.1.1; the ACL on the VTY lines must have refused it.
- I passed the username with `-l`, so PC1 only asked for the password.
- I didn't wait out the 5-minute exec timeout on the console or the VTY lines.
