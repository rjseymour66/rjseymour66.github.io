+++
title = 'Workflows'
date = '2026-11-27T21:55:34-05:00'
weight = 200
draft = false
+++

## Basic device setup

### Set the hostname and assign an interface IP address

Run `hostname <name>` in global configuration mode to name the device. The prompt changes to the new name as soon as you press Enter. To assign an IP address, enter interface configuration mode and run `ip address <address> <mask>`. The **Method** column in `show ip interface brief` changes to `manual` for the configured interface. Router interfaces are shut down by default, so F0/0 stays `administratively down` until you run `no shutdown`.

```text
Router>enable
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#hostname R2
R2(config)#do sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        unassigned      YES unset  administratively down down 
FastEthernet0/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R2(config)#int f0/0
R2(config-if)#ip address 10.10.10.2 255.255.255.0
R2(config-if)#
R2#
%SYS-5-CONFIG_I: Configured from console by console

R2#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        10.10.10.2      YES manual administratively down down 
FastEthernet0/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

To enable the interface, run `no shutdown` in interface configuration mode. The router logs the link and line protocol state changes, and `show ip interface brief` shows the interface as `up`/`up`. This example shows the same step on R1.

```text
R1(config)#int f0/0
R1(config-if)#no shutdown

R1(config-if)#
%LINK-5-CHANGED: Interface FastEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up

R1(config-if)#do sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        10.10.10.1      YES manual up                    up 
FastEthernet0/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

### Assign a management IP address to a switch

A Layer 2 switch forwards frames without an IP address, but it needs one before you can manage it remotely, for example with Telnet or SSH. Assign the address to a **switch virtual interface (SVI)**, a logical Layer 3 interface for a VLAN. Every switch port is in VLAN 1 by default, so hosts on any port can reach the VLAN 1 SVI (`Vlan1`).

Run `show vlan brief` to see which ports belong to each VLAN. In this output, all ports are in VLAN 1. Then run `show ip interface brief` to check the interfaces. The physical ports are `down`/`down`, which means they have no link. `Vlan1` is `administratively down`.

```text
Switch>enable
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname SW1
SW1(config)#do sh vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/1, Gig0/2
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active    
SW1(config)#do sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/1        unassigned      YES manual down                  down 
...
Vlan1                  unassigned      YES manual administratively down down
```

To assign the address, run `interface vlan 1`, then `ip address <address> <mask>`. To show only the SVI, pipe `show ip interface brief` to `include Vlan1`. The SVI has its address but stays `administratively down` until you run `no shutdown`. The log messages at the end show Fa0/1 and Fa0/2 coming up as devices connect to them.

```text
SW1(config)#int vlan1
SW1(config-if)#ip address 10.10.10.10 255.255.255.0
SW1(config-if)#
SW1#
%SYS-5-CONFIG_I: Configured from console by console

SW1#sh ip int brief | include Vlan1
Vlan1                  10.10.10.10     YES manual administratively down down
```

To enable the SVI, run `no shutdown` in interface configuration mode.

```text
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#int Vlan1
SW1(config-if)#no shutdown
```

The switch also needs a default gateway to reply to management traffic from other subnets. Run `ip default-gateway <address>` in global configuration mode. In this example, the gateway is R2 at 10.10.10.2. To verify the setting, run `show running-config | include default-gateway`. The output shows the configured gateway address.

```text
SW1(config)#ip default-gateway 10.10.10.2
SW1(config)#do sh running-config | include default-gateway
ip default-gateway 10.10.10.2
```

### Set a default gateway on a router or switch

A device can send traffic directly only to hosts in its own connected subnets. To reach any other subnet, it needs a route or a default gateway. Without one, the device can't reply to a host on another subnet, so remote management and pings from other subnets fail. Layer 2 switches and routers set the default gateway with different commands.

#### Set the default gateway on a Layer 2 switch

A Layer 2 switch doesn't route, so it has no routing table to hold a default route. Run `ip default-gateway <address>` in global configuration mode instead. The address must be a router in the same subnet as the switch's management SVI. In this example, SW1's management address is 10.10.10.10/24, and its gateway is R2 at 10.10.10.2. To verify the setting, run `show running-config | include default-gateway`.

```text
SW1(config)#ip default-gateway 10.10.10.2
SW1(config)#do sh running-config | include default-gateway
ip default-gateway 10.10.10.2
```

A Layer 2 switch holds only one default gateway. If you run `ip default-gateway` again with a different address, the new address replaces the old one. To protect the switch against a gateway failure, point it at a **virtual IP address** that two routers share with a **first hop redundancy protocol (FHRP)**, such as HSRP (Cisco-proprietary) or VRRP (open standard). If the active router fails, the standby router takes over the same address, so the switch's gateway setting doesn't change. A Layer 3 switch with IP routing enabled uses default routes, like a router.

#### Set the default gateway on a router

A router uses a **default route** instead of `ip default-gateway`. A default route matches every destination (0.0.0.0/0), so the router uses it only when no more specific route matches. Run `ip route 0.0.0.0 0.0.0.0 <next-hop>` in global configuration mode. This example points R1's default route to the ISP at 203.0.113.2.

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

The next hop is the IP address of a neighboring router's interface on a subnet that's directly connected to this router. It's the first router on the path, not the router closest to the ISP. R1 connects to the ISP, so its next hop is the ISP router's address on that link, 203.0.113.2. A router farther from the ISP uses the address of its neighbor's interface on their shared link. That neighbor needs its own route toward the ISP, so every router on the path needs a route.

Run `show ip route static` to verify the route. The `Gateway of last resort` line shows the next hop, and the `*` next to `S` marks the default route as the candidate default.

```text
R1# show ip route static
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
. . .
       ia - IS-IS inter area, * - candidate default, U - per-user static route
. . .
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
S*    0.0.0.0/0 [1/0] via 203.0.113.2
S     192.168.2.0/24 [1/0] via 192.168.12.2
S     192.168.3.0/24 [1/0] via 192.168.13.2
```

A router can have more than one default route. If two default routes have the same AD, the router adds both to the routing table and load-balances traffic across them. If they have different ADs, the router uses the route with the lower AD. The other route becomes a floating backup that takes over only when the primary route leaves the routing table.

On Ethernet, a primary static route usually leaves the table only when its exit interface goes down. If the next-hop router fails but the link stays up, the primary route stays in the table and the router keeps sending traffic to the failed router. To detect that failure, track the next hop with IP SLA, which is a CCNP-level topic.

### Configure HSRP for a redundant default gateway

Hosts can have only one default gateway, so a single gateway router is a single point of failure. The **Hot Standby Router Protocol (HSRP)** is a Cisco-proprietary first hop redundancy protocol (FHRP) that lets two or more routers share a **virtual IP address**. Hosts use the virtual IP as their default gateway. One router is **active** and forwards traffic sent to the virtual IP. Another is **standby** and takes over if the active router fails, so hosts keep working without any change to their gateway.

To configure HSRP, give each router its own address on the subnet, then run `standby <group> ip <virtual-ip>` on the interface. Use the same group number and virtual IP on every router in the group. Before you start, check R1's interfaces with `show ip interface brief`:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     203.0.113.2     YES manual up                    up 
GigabitEthernet0/1     unassigned      YES unset  administratively down down 
GigabitEthernet0/2     10.10.20.1      YES manual up                    up 
Vlan1                  unassigned      YES unset  administratively down down
```

This example gives R1's Gi0/1 the address 10.10.10.2 and R2's Gi0/1 the address 10.10.10.3. Both routers join HSRP group 1 with the virtual IP 10.10.10.1:

```text
R1(config)#int g0/1
R1(config-if)#ip address 10.10.10.2 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#standby 1 i 10.10.10.1
```

```text
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#int g0/1
R2(config-if)#ip add 10.10.10.3 255.255.255.0
R2(config-if)#no shut
R2(config-if)#standby 1 ip 10.10.10.1
```

To verify, run `show standby`:

```text
R1#show standby
GigabitEthernet0/1 - Group 1
  State is Active
    4 state changes, last state change 00:06:00
  Virtual IP address is 10.10.10.1
  Active virtual MAC address is 0000.0C07.AC01
    Local virtual MAC address is 0000.0C07.AC01 (v1 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 0.538 secs
  Preemption disabled
  Active router is local
  Standby router is 10.10.10.3
  Priority 100 (default 100)
  Group name is hsrp-Gig0/1-1 (default)
```

- **State is Active** and **Active router is local:** R1 is the active router and forwards traffic for the group.
- **Standby router is 10.10.10.3:** R2 is the standby router.
- **Virtual IP address is 10.10.10.1:** hosts on 10.10.10.0/24 use this address as their default gateway.
- **Active virtual MAC address is 0000.0C07.AC01:** the active router answers ARP requests for the virtual IP with this MAC address. HSRP version 1 builds it from `0000.0C07.AC` plus the group number in hex, so group 1 ends in `01`. When R2 takes over, it uses the same MAC, so hosts don't need to update their ARP caches.
- **Hello time 3 sec, hold time 10 sec:** the routers exchange hellos every 3 seconds. If the standby router doesn't hear from the active router for 10 seconds, it becomes active.
- **Priority 100 (default 100):** the router with the highest priority becomes active. If priorities tie, the router with the highest interface IP address wins.
- **Preemption disabled:** a router with a higher priority or IP address doesn't take over from the current active router. R2 has the higher IP address, but R1 stays active because R1 became active first and preemption is off.

### Verify that hosts use the HSRP virtual MAC address

HSRP works only if hosts send their traffic to the virtual MAC address instead of to one router's physical MAC. The active router answers ARP requests for the virtual IP with the virtual MAC, so every router in the group must agree on both. Run `show standby` on the standby router, R2, to confirm that it uses the same virtual IP and virtual MAC as R1:

```text
R2#show standby
GigabitEthernet0/1 - Group 1
  State is Standby
    4 state changes, last state change 00:07:29
  Virtual IP address is 10.10.10.1
  Active virtual MAC address is 0000.0C07.AC01
    Local virtual MAC address is 0000.0C07.AC01 (v1 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 0.782 secs
  Preemption disabled
  Active router is 10.10.10.2
  Standby router is local
  Priority 100 (default 100)
  Group name is hsrp-Gig0/1-1 (default)
```

R2 reports the same group from the other side. Its state is `Standby`, the active router is 10.10.10.2 (R1), and the standby router is `local`. Both routers agree on the virtual IP and the virtual MAC.

To confirm that hosts use the virtual gateway, run `arp -a` on a host after it sends traffic to another subnet:

```text
C:\>arp -a
  Internet Address      Physical Address      Type
  10.10.10.1            0000.0c07.ac01        dynamic
```

The host maps its default gateway, 10.10.10.1, to the virtual MAC address 0000.0c07.ac01, not to the physical MAC of R1's Gi0/1. If R1 fails, R2 takes over the same virtual MAC, so the host's ARP entry stays correct and traffic continues without the host doing anything.

### Set the HSRP priority and preemption

HSRP picks the active router by priority. The router with the highest priority becomes active, and the default priority is 100. To choose which router is active, run `standby <group> priority <0-255>` on that router's interface. This example raises R1's priority to 110:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int g0/1
R1(config-if)#standby 1 priority 110
R1#show standby
GigabitEthernet0/1 - Group 1
  State is Active
    4 state changes, last state change 00:06:00
  Virtual IP address is 10.10.10.1
  Active virtual MAC address is 0000.0C07.AC01
    Local virtual MAC address is 0000.0C07.AC01 (v1 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 2.034 secs
  Preemption disabled
  Active router is local
  Standby router is 10.10.10.3
  Priority 110 (configured 110)
  Group name is hsrp-Gig0/1-1 (default)
```

The `Priority 110 (configured 110)` line confirms the new priority. `Preemption disabled` means the priority alone isn't enough. Without preemption, a router with a higher priority doesn't take over from the current active router. If R1 fails and recovers, R2 stays active even though R1 has the higher priority.

To let R1 take back the active role whenever it has the highest priority, run `standby <group> preempt`:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int g0/1
R1(config-if)#standby 1 preempt
R1#show standby
GigabitEthernet0/1 - Group 1
  State is Active
    4 state changes, last state change 00:06:00
  Virtual IP address is 10.10.10.1
  Active virtual MAC address is 0000.0C07.AC01
    Local virtual MAC address is 0000.0C07.AC01 (v1 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 2.37 secs
  Preemption enabled
  Active router is local
  Standby router is 10.10.10.3
  Priority 110 (configured 110)
  Group name is hsrp-Gig0/1-1 (default)
```

`Preemption enabled` confirms the change. R1 is already active, so nothing changes now. If R1 fails, R2 becomes active. When R1 recovers, it preempts R2 and becomes active again because its priority of 110 is higher than R2's priority of 100.

### Test HSRP failover with a continuous ping

To prove that HSRP works, fail the active router while a host pings the gateway, and watch the standby router take over. On Windows, `ping <address> -n <count>` sends `<count>` pings, one per second, so a large count keeps the ping running for the whole test. Press `Ctrl+C` to stop it early.

This test uses the setup from the previous workflows. R1 is active with priority 110 and preemption enabled, R2 is standby, and a PC on 10.10.10.0/24 uses the virtual IP 10.10.10.1 as its default gateway.

1. On the PC, start a continuous ping to the virtual IP:

   ```text
   C:\>ping 10.10.10.1 -n 10000
   ```

2. On R1, shut down the interface in the HSRP group to simulate a failure:

   ```text
   R1(config)#int g0/1
   R1(config-if)#shutdown
   ```

   On the PC, a few pings fail with `Request timed out`, then replies resume. R2 becomes active when it stops receiving hellos from R1, so the outage lasts up to the 10-second hold time.

3. On R2, confirm that it took over:

   ```text
   R2#show standby
   ```

   The output shows `State is Active` and `Active router is local`.

4. On R1, bring the interface back up:

   ```text
   R1(config-if)#no shutdown
   ```

   Because preemption is enabled and R1 has the higher priority, R1 takes back the active role. The ping might drop a reply or two during the switch.

5. On R1, confirm that it's active again:

   ```text
   R1#show standby
   ```

   The output shows `State is Active` and `Standby router is 10.10.10.3`.

6. On the PC, press `Ctrl+C` to stop the ping. The statistics at the end show how many pings were lost during the two failovers.

The PC's default gateway never changed during the test. Both routers answered for the same virtual IP and virtual MAC, so the PC kept sending to 10.10.10.1 the whole time.

### Configure a DNS server

Run `ip name-server <ip-address>` in global configuration mode to set the DNS server that the router queries to resolve hostnames. With a DNS server configured, you can use hostnames instead of IP addresses in commands such as `ping` and `telnet`.

```text
R1(config)#ip name-server 10.10.10.10
```

Run `show hosts` to verify the configuration. The `Name servers are` line lists the configured DNS server. The table at the bottom lists cached hostname-to-address mappings and is empty until the router resolves a name.

```text
R1(config)#do show hosts
Default Domain is not set
Name/address lookup uses domain service
Name servers are 10.10.10.10

Codes: UN - unknown, EX - expired, OK - OK, ?? - revalidate
       temp - temporary, perm - permanent
       NA - Not Applicable None - Not defined

Host                      Port  Flags      Age Type   Address(es)
```

### Configure a router as a DHCP server

A Cisco router can act as a DHCP server and hand out IP addresses, a default gateway, and a DNS server to hosts on its connected subnets. To configure it:

1. Run `ip dhcp excluded-address <first> <last>` in global configuration mode to reserve addresses that the router must never hand out, such as the gateway and any statically addressed servers or printers.
2. Run `ip dhcp pool <name>` to create a pool and enter DHCP pool configuration mode.
3. Run `default-router <address>` to set the default gateway that hosts receive.
4. Run `dns-server <address>` to set the DNS server that hosts receive.
5. Run `network <network> <mask>` to set the subnet the pool hands out addresses from.

This example reserves 10.10.10.1 through 10.10.10.10 and creates a pool named `ExamplePool` for the 10.10.10.0/24 subnet. Hosts get 10.10.10.1 as their default gateway and 10.10.20.10 as their DNS server:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#ip dhcp excluded-address 10.10.10.1 10.10.10.10
R1(config)#ip dhcp pool ExamplePool
R1(dhcp-config)#default-router 10.10.10.1
R1(dhcp-config)#dns-server 10.10.20.10
R1(dhcp-config)#network 10.10.10.0 255.255.255.0
```

The router hands out addresses from 10.10.10.11 through 10.10.10.254. A DHCP client sends its request as a broadcast, which routers don't forward. The pool serves only hosts on a subnet that the router is directly connected to, unless a router on the host's subnet relays the request.

To verify, run `show ip dhcp binding` after a host gets an address. It lists each leased address and the client that holds it:

```text
R1#sh ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
10.10.10.11      0000.0CA0.A359           --                     Automatic
10.10.10.12      0002.164E.D116           --                     Automatic
```

Two hosts leased 10.10.10.11 and 10.10.10.12, the first two addresses after the excluded range. The **Hardware address** column shows each client's MAC address. `Automatic` means the router assigned the address from the pool, not from a manual binding.

### Remove a DHCP server configuration

To stop a router from acting as a DHCP server, remove the pool and the excluded addresses. Add `no` before each command you used to configure them. Run `no ip dhcp excluded-address` with the same address range you excluded, and run `no ip dhcp pool <name>` to delete the pool and all of its settings:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#no ip dhcp excluded-address 10.10.10.1 10.10.10.10
R1(config)#no ip dhcp pool ExamplePool
```

To verify, run `show running-config | section dhcp`. The output no longer includes the `ip dhcp excluded-address` or `ip dhcp pool` lines.

### Relay DHCP requests to a server on another subnet

A DHCP client sends its request as broadcast traffic, and routers don't forward broadcast traffic by default. If the DHCP server is on a different subnet than the hosts, the router drops the requests and the hosts never get an address. In this example, R1 doesn't forward requests from the hosts on 10.10.10.0/24 to the DHCP server at 10.10.20.10, so the router must relay them. Run `ip helper-address <server-address>` on the router interface that faces the hosts. The router then forwards each DHCP broadcast it receives on that interface to the server as a unicast. This example configures R1's Fa0/1, the gateway for the 10.10.10.0/24 hosts, to relay requests to the DHCP server at 10.10.20.10:

```text
R1(config)#int f0/1
R1(config-if)#ip helper-address 10.10.20.10
```

When R1 relays a request, it adds the address of the interface that received it, 10.10.10.1, to the request. The server uses that address to pick the pool for the client's subnet, so the server needs a pool for 10.10.10.0/24.

### Set the enable password and encrypt stored passwords

Two commands protect privileged EXEC mode:

- `enable password <password>` stores the password in plain text in the running configuration.
- `enable secret <password>` stores an MD5 hash of the password. The `5` before the hash marks the type, and the `$1$` prefix identifies an MD5 crypt hash.

If you configure both, the router uses the enable secret and ignores the enable password. In this example, `Password2` opens privileged EXEC mode and `Password1` doesn't:

```text
R1(config)#enable password Password1
R1(config)#enable secret Password2
R1#sh run
Building configuration...

Current configuration : 786 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname R1
!
!
!
enable secret 5 $1$mERr$J2XZHMOgpVVXdLjC9lYtE1
enable password Password1
```

Anyone who can view the configuration can read `Password1`. To hide plain-text passwords, run `service password-encryption` in global configuration mode:

```text
R1(config)#service password-encryption
R1(config)#
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#sh run
Building configuration...

Current configuration : 796 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname R1
!
!
!
enable secret 5 $1$mERr$J2XZHMOgpVVXdLjC9lYtE1
enable password 7 0807404F0A1207180A59
```

The enable password now shows as type `7`, and the enable secret doesn't change. Type 7 is a weak, reversible cipher that only stops someone from reading the password over your shoulder. Tools can decode it in seconds, so use `enable secret` for privileged EXEC access.

### Set the console and VTY line options

Two line options make the CLI easier to use on the console and on remote sessions:

- `logging synchronous` reprints your command line after a log message interrupts it, so the message doesn't split what you're typing.
- `exec-timeout <minutes> [<seconds>]` ends an idle session after the time you set. This example ends a session after 15 idle minutes.

Set both options on the console line and on all 16 VTY lines:

```text
R1(config)#line console 0
R1(config-line)#logging synchronous
R1(config-line)#exec-timeout 15
R1(config-line)#exit
R1(config)#line vty 0 15
R1(config-line)#logging synchronous
R1(config-line)#exec-timeout 15
```

### Set a console password

By default, anyone with a cable to the console port gets user EXEC access without a password. To require one, run `login` and `password <password>` on the console line. IOS warns that login stays disabled until you set the password:

```text
R1(config)#line console 0
R1(config-line)#login
% Login disabled on line 0, until 'password' is set
R1(config-line)#password Example3
```

To test the password, run `logout` to end your session. The router prompts for the console password when you press Enter to start a new one:

```text
R1#logout
```

### Restrict VTY access with a password and an ACL

The **virtual terminal (VTY)** lines accept remote Telnet and SSH sessions. To require a password and allow sessions from one host only, follow these steps:

1. Create a standard ACL that permits the management host. This example permits 10.0.0.10.
2. Run `login` on the VTY lines to require a password. IOS warns that login stays disabled on each line until you set a password.
3. Run `password <password>` to set the VTY password.
4. Run `access-class <acl> in` to apply the ACL to incoming sessions. The ACL's implicit deny blocks every other source.

```text
R1(config)#access-list 1 permit host 10.0.0.10
R1(config)#line vty 0 15
R1(config-line)#login
% Login disabled on line 388, until 'password' is set
% Login disabled on line 389, until 'password' is set
...
% Login disabled on line 403, until 'password' is set
R1(config-line)#password Example1
R1(config-line)#access-class 1 in
```

IOS numbers the lines internally, so VTY 0 through 15 appear as lines 388 through 403 in the warnings.

### Display a banner before login

Run `banner login <delimiter>` to set a message that the router displays before the login prompt. The **delimiter** is a character that marks where the message ends. IOS prompts for the text, and you end it by entering the delimiter again. This example uses `"`:

```text
R1(config)#banner login "
Enter TEXT message.  End with the character '"'.
Authorized users only"
```

### Authenticate VTY users with a local username

A line password is shared by everyone who connects. To give each administrator their own credentials, create a local user with `username <name> secret <password>`. Then run `login local` on the VTY lines. The router then prompts for a username and password from its local database and ignores the line password:

```text
R1(config)#username admin secret Example2
R1(config)#line vty 0 15
R1(config-line)#login local
```

`secret` stores the password as a hash, the same way `enable secret` does.

### Enable SSH on a router

**Secure Shell (SSH)** encrypts remote sessions, but Telnet sends everything in plain text. To enable SSH, the router needs an RSA key pair. IOS names the key pair from the hostname and the domain name, so set both before you generate the keys. R1 already has its hostname, so set the domain name:

```text
R1(config)#ip domain-name example.com
```

Run `crypto key generate rsa` in global configuration mode, then enter the key size in bits. SSH version 2 requires a key of at least 768 bits:

```text
R1(config)#crypto key generate rsa
The name for the keys will be: R1.example.com
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 768
% Generating 768 bit RSA keys, keys will be non-exportable...[OK]
```

SSH starts as soon as the keys exist. To test it, connect from a host with `ssh -l <username> <address>`. The VTY lines use `login local`, so log in with the local username and secret:

```text
C:\>ssh -l admin 10.0.0.1

Password: 



R1>exit
```

The VTY lines still accept Telnet, which sends the session in plain text. To allow SSH only, run `transport input ssh` on the VTY lines. Then run `ip ssh version 2` in global configuration mode. By default, IOS accepts both SSH version 1 and version 2, and this command limits the router to the more secure version 2:

```text
R1(config)#line vty 0 15
R1(config-line)#transport input ssh
R1(config-line)#exit
R1(config)#ip ssh version 2
```

### Sync the clock with an NTP server

**Network Time Protocol (NTP)** syncs the router's clock with a time server, so that log messages and timestamps on every device line up. Run `clock timezone <name> <hours-offset>` to set the local time zone, then run `ntp server <address>` to point the router at the server:

```text
R1(config)#clock timezone PST -8
R1(config)#ntp server 10.0.1.100
```

The time zone only changes how the router displays time. NTP always works in UTC. The clock doesn't sync right away, because NTP exchanges several messages with the server before it trusts the time. Wait a few minutes, then run `show ntp status`:

```text
R1#sh clock
7:6:8.478 PST Fri Dec 11 2026
R1#sh ntp status 
Clock is synchronized, stratum 2, reference is 10.0.1.100
nominal freq is 250.0000 Hz, actual freq is 249.9990 Hz, precision is 2**24
reference time is FFFFFFFFEE986B70.000003BE (15:6:24.958 UTC Fri Dec 11 2026)
clock offset is 1.00 msec, root delay is 0.00  msec
root dispersion is 41.53 msec, peer dispersion is 0.12 msec.
loopfilter state is 'CTRL' (Normal Controlled Loop), drift is - 0.000001193 s/s system poll interval is 4, last update was 3 sec ago.
```

The first line confirms the sync:

- **Clock is synchronized:** R1 accepted the server's time.
- **Stratum 2:** The **stratum** is the number of hops from an authoritative time source. R1 is one level below the server, so the server is stratum 1.
- **Reference is 10.0.1.100:** R1 syncs to this server.

The reference time is 15:06 UTC, and `show clock` displays 7:06 PST, eight hours earlier. Packet Tracer shows the time as `7:6:8.478` instead of zero-padding each field like `07:06:08.478`.

Until the clock syncs, `show ntp status` shows `Clock is unsynchronized, stratum 16` and `never updated`. If the clock stays that way, ping the server to check reachability, and run `show ntp associations` to see whether R1 gets replies.

### Enable SNMP with community strings

**Simple Network Management Protocol (SNMP)** lets a management station read a device's status and change its settings. SNMPv2c authenticates requests with a **community string**, which works like a password. Run `snmp-server community <string> <ro|rw>` in global configuration mode:

- `ro` (read-only) lets the station read values from the router.
- `rw` (read-write) also lets the station change the router's configuration.

The first community string starts the SNMP agent, and IOS logs a warm start message:

```text
R1(config)#snmp-server community Example4 ro
%SNMP-5-WARMSTART: SNMP agent on host R1 is undergoing a warm start
R1(config)#snmp-server community Example5 rw
```

SNMPv2c sends community strings in plain text. Anyone who captures the read-write string can change the router's configuration, so limit `rw` access or use SNMPv3, which adds authentication and encryption.

### Send log messages to a syslog server

By default, the router logs messages to the console and to a buffer in memory. To keep logs after a reload and collect them from every device in one place, send them to a **syslog server**. Run `logging <address>` to set the server, then run `logging trap <level>` to set the lowest severity that the router sends:

```text
R1(config)#logging 10.0.0.100
R1(config)#logging trap debugging
```

The router sends messages at the level you set and every more severe level. `debugging` is the least severe level, so R1 sends all messages:

| Level | Keyword | Description |
| --- | --- | --- |
| 0 | emergencies | System is unusable |
| 1 | alerts | Immediate action needed |
| 2 | critical | Critical conditions |
| 3 | errors | Error conditions |
| 4 | warnings | Warning conditions |
| 5 | notifications | Normal but significant conditions |
| 6 | informational | Informational messages |
| 7 | debugging | Debugging messages |

To verify the setup, run `show logging` and read the **Trap logging** section:

```text
R1#sh logging
Syslog logging: enabled (0 messages dropped, 0 messages rate-limited,
          0 flushes, 0 overruns, xml disabled, filtering disabled)

No Active Message Discriminator.


No Inactive Message Discriminator.


    Console logging: level debugging, 3 messages logged, xml disabled,
          filtering disabled
    Monitor logging: level debugging, 3 messages logged, xml disabled,
          filtering disabled
    Buffer logging:  level debugging, 0 messages logged, xml disabled,
          filtering disabled

    Logging Exception size (4096 bytes) 
    Count and timestamp logging messages: disabled
    Persistent logging: disabled

No active filter modules.

ESM: 0 messages dropped
    Trap logging: level debugging, 3 message lines logged
        Logging to 10.0.0.100  (udp port 514,  audit disabled,
             authentication disabled, encryption disabled, link up),
             2 message lines logged,
             0 message lines rate-limited,
             0 message lines dropped-by-MD,
             xml disabled, sequence number disabled
             filtering disabled

Log Buffer (4096 bytes):
```

The **Trap logging** line shows level `debugging`. R1 sends to 10.0.0.100 on UDP port 514, the standard syslog port, and has sent 2 messages to the server so far.

## Interfaces

### Find configured interfaces

Run `show ip interface brief` to list each interface with its IP address and status in a single table. Use this command to check which interfaces have addresses and which are up. An interface with no IP address shows `unassigned` in the **IP-Address** column. An interface that's shut down shows `administratively down` in the **Status** column. The example uses the abbreviated form, `sh ip int brief`.

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     10.10.10.1      YES manual up                    up 
GigabitEthernet0/1     unassigned      YES unset  administratively down down 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

### Find an interface MAC address

Run `show interface <interface>` to display an interface's status and hardware details, including its MAC address. Find the line that begins with `Hardware is`. The value after `address is` is the MAC address the interface currently uses. The `bia` value in parentheses is the burned-in address, which the manufacturer assigned. The two values match unless someone configures a different MAC address on the interface.

```text
R1#show interface g0/0
GigabitEthernet0/0 is up, line protocol is up (connected)
  Hardware is CN Gigabit Ethernet, address is 0090.2b82.ab01 (bia 0090.2b82.ab01)
...
```

### Add an interface description

Run `description <text>` in interface configuration mode to label an interface. A description records what the interface connects to, so you and other administrators can identify links without tracing cables. The description has no effect on how the interface forwards traffic. It appears in `show running-config`, `show interfaces`, and `show interfaces description`.

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int f0/0
R1(config-if)#description Link to SW1
```

### Find an interface's speed and duplex

Run `show interfaces <interface>` to check the speed and duplex that an interface is using. Find the line that shows the duplex setting and speed, such as `Full-duplex, 100Mb/s`. Both ends of a link must use the same duplex setting. Don't confuse this line with the `BW` value, which is a configurable bandwidth that routing protocols use to calculate metrics. The `Description` line shows the label you set with the `description` command.

```text
SW1#sh int f0/1
FastEthernet0/1 is up, line protocol is up (connected)
  Hardware is Lance, address is 00e0.8fd6.8901 (bia 00e0.8fd6.8901)
  Description: Link to R1
 BW 100000 Kbit, DLY 100 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s
```

### Set an interface's speed and duplex

By default, Ethernet interfaces autonegotiate speed and duplex with the device on the other end of the link. To set them manually, run `duplex <full|half>` and `speed <10|100|1000>` in interface configuration mode. Configure both values on both ends of the link. If you set both values on one end only, that end stops autonegotiating. The other end can sense the speed but defaults to half duplex at 10 or 100 Mbps, which causes a duplex mismatch.

```text
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#int f0/2
SW1(config-if)#duplex full
SW1(config-if)#speed 100
```

### Create a loopback interface

Run `interface loopback <number>` in global configuration mode to create a **loopback interface**. A loopback is a virtual interface that isn't tied to a physical port. It stays up unless you shut it down, so it doesn't depend on any physical link. Assign it an IP address with a /32 mask (`255.255.255.255`), then run `do sh ip route` to confirm that the router added the route.

```text
R1(config)#interface loopback0

R1(config-if)#
%LINK-3-UPDOWN: Interface Loopback0, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Loopback0, changed state to up

R1(config-if)#ip address 192.168.0.1 255.255.255.255
R1(config-if)#do sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 13 subnets, 3 masks
C       10.0.0.0/24 is directly connected, FastEthernet0/0
L       10.0.0.1/32 is directly connected, FastEthernet0/0
C       10.0.1.0/24 is directly connected, FastEthernet0/1
L       10.0.1.1/32 is directly connected, FastEthernet0/1
C       10.0.2.0/24 is directly connected, FastEthernet1/0
L       10.0.2.1/32 is directly connected, FastEthernet1/0
C       10.0.3.0/24 is directly connected, FastEthernet1/1
L       10.0.3.1/32 is directly connected, FastEthernet1/1
S       10.1.0.0/16 [95/0] via 10.0.3.2
D       10.1.0.0/24 [90/30720] via 10.0.0.2, 00:12:36, FastEthernet0/0
D       10.1.1.0/24 [90/33280] via 10.0.0.2, 00:12:36, FastEthernet0/0
D       10.1.2.0/24 [90/35840] via 10.0.0.2, 00:12:36, FastEthernet0/0
D       10.1.3.0/24 [90/289280] via 10.0.0.2, 00:12:36, FastEthernet0/0
     192.168.0.0/32 is subnetted, 1 subnets
C       192.168.0.1/32 is directly connected, Loopback0
```

The last two lines show the new route. The router lists `192.168.0.1/32` as a connected (`C`) route on `Loopback0`. Each physical interface has a connected route for its /24 subnet and a separate local (`L`) /32 route for its own address. The loopback has only the connected route, because its /32 subnet already matches its single address.

### Get an interface IP address from DHCP

A router interface can get its IP address from a DHCP server instead of a static address. ISPs commonly assign the address on the link to a customer's router this way. To make an interface a DHCP client, run `ip address dhcp` in interface configuration mode. This example sets R1's Fa0/0, which is administratively down with no address, to get its address from DHCP:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        unassigned      YES unset  administratively down down 
FastEthernet0/1        10.10.10.1      YES manual up                    up 
FastEthernet1/0        10.10.20.1      YES manual up                    up 
FastEthernet1/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int f0/0
R1(config-if)#ip address dhcp
R1(config-if)#no shutdown
```

The interface must be up before it can request an address, so run `no shutdown` if the interface is administratively down. To verify, run `show ip interface brief`:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        203.0.113.2     YES DHCP   up                    up 
FastEthernet0/1        10.10.10.1      YES manual up                    up 
FastEthernet1/0        10.10.20.1      YES manual up                    up 
FastEthernet1/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

Fa0/0 is `up`/`up` with the address 203.0.113.2. The **Method** column shows `DHCP`, which means the router learned the address from a DHCP server. The other interfaces show `manual` because you configured their addresses.

### Change an interface from a static address to DHCP

To switch an interface from a static address to DHCP, remove the static address before you enable DHCP. Shut the interface down first, so it doesn't send traffic with the wrong address during the change. Then bring it back up so it sends a new DHCP request:

1. Run `shutdown` on the interface.
2. Run `no ip address` to remove the static address.
3. Run `ip address dhcp` to make the interface a DHCP client.
4. Run `no shutdown`. The interface comes up and requests an address from the DHCP server.

This example changes R1's Fa0/0 from a static address to DHCP:

```text
R1(config)#int f0/0
R1(config-if)#shutdown

R1(config-if)#
*Feb 28, 12:34:52.3434: %LINK-5-CHANGED: Interface FastEthernet0/0, changed state to administratively down
*Feb 28, 12:34:52.3434: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to down
R1(config-if)#no ip address
R1(config-if)#ip address dhcp
R1(config-if)#no shutdown

R1(config-if)#
*Feb 28, 12:35:20.3535: %LINK-5-CHANGED: Interface FastEthernet0/0, changed state to up
*Feb 28, 12:35:20.3535: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up
R1(config-if)#end
```

To verify, run `show ip interface brief`:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        203.0.113.13    YES DHCP   up                    up 
FastEthernet0/1        10.0.1.1        YES manual up                    up 
FastEthernet1/0        10.0.2.1        YES manual up                    up 
FastEthernet1/1        unassigned      YES manual administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

Fa0/0 has the address 203.0.113.13, and the **Method** column shows `DHCP`. The other interfaces keep their static addresses and show `manual`.

#### Use the DHCP address for PAT

When the ISP assigns the outside address with DHCP, you don't know the address in advance, and it can change. Instead of a pool, configure PAT to use whatever address the outside interface has. Run `ip nat inside source list <acl> interface <interface> overload`. This is the most common NAT configuration on small office and home routers.

Mark the inside and outside interfaces:

```text
R1(config)#int f0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
R1(config)#int f1/0
R1(config-if)#ip nat inside
R1(config-if)#exit
```

Then create the ACL that selects the inside hosts and tie it to the outside interface:

```text
R1(config)#access-list 1 permit 10.0.2.0 0.0.0.255
R1(config)#ip nat inside source list 1 interface f0/0 overload
```

R1 now translates traffic from 10.0.2.0/24 to Fa0/0's DHCP address, 203.0.113.13, with a unique port for each connection. If the ISP assigns a new address, R1 uses the new address automatically.

To watch the translations, run `debug ip nat` and send traffic from an inside host. This output shows 10.0.2.10 sending traffic to 203.0.113.20:

```text
R1(config)#
*Feb 28, 12:40:13.4040: NAT: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [5]
R1(config)#
*Feb 28, 12:40:13.4040: NAT*: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [6]
*Feb 28, 12:40:13.4040: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.10 [16]
*Feb 28, 12:40:13.4040: NAT*: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [7]
*Feb 28, 12:40:13.4040: NAT*: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [8]
*Feb 28, 12:40:13.4040: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.10 [17]
*Feb 28, 12:40:13.4040: NAT*: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [9]
*Feb 28, 12:40:13.4040: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.10 [18]
*Feb 28, 12:40:13.4040: NAT*: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [10]
```

- **s=10.0.2.10->203.0.113.13:** outbound packets leave with Fa0/0's DHCP address as the source.
- **d=203.0.113.13->10.0.2.10:** R1 translates the replies back to the inside host.
- **NAT and NAT\*:** the first packet shows `NAT:`, and the later packets show `NAT*:`. The asterisk means R1 translated the packet in the fast-switching path, using the translation it already built for the first packet.

Traffic from a second inside host, 10.0.2.11, translates to the same address:

```text
R1(config)#
*Feb 28, 12:41:24.4141: NAT: s=10.0.2.11->203.0.113.13, d=203.0.113.20 [1]
*Feb 28, 12:41:24.4141: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.11 [19]
*Feb 28, 12:41:24.4141: NAT*: s=10.0.2.11->203.0.113.13, d=203.0.113.20 [2]
*Feb 28, 12:41:24.4141: NAT*: s=10.0.2.11->203.0.113.13, d=203.0.113.20 [3]
*Feb 28, 12:41:24.4141: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.11 [20]
*Feb 28, 12:41:24.4141: NAT*: s=10.0.2.11->203.0.113.13, d=203.0.113.20 [4]
*Feb 28, 12:41:24.4141: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.11 [21]
*Feb 28, 12:41:24.4141: NAT*: s=10.0.2.11->203.0.113.13, d=203.0.113.20 [5]
```

Both 10.0.2.10 and 10.0.2.11 leave as 203.0.113.13, and each one gets its replies back. That's PAT: R1 keeps the two hosts' connections apart by port number, so they can share one public address. To see the port numbers R1 assigned, run `show ip nat translations`:

```text
R1#sh ip nat translation
Pro  Inside global     Inside local       Outside local      Outside global
tcp 203.0.113.13:1024  10.0.2.11:1025     203.0.113.20:80    203.0.113.20:80
tcp 203.0.113.13:1025  10.0.2.10:1025     203.0.113.20:80    203.0.113.20:80
```

Both hosts opened an HTTP connection (port 80) to 203.0.113.20, and both used source port 1025. If R1 translated both to 203.0.113.13:1025, it couldn't tell which host a reply belongs to. R1 keeps port 1025 for 10.0.2.10 and changes 10.0.2.11's port to 1024. Every inside global address and port pair in the table is unique.

To see totals for the whole NAT configuration, run `show ip nat statistics`:

```text
R1#sh ip nat statistics
Total translations: 2 (0 static, 2 dynamic, 2 extended)
Outside Interfaces: FastEthernet0/0
Inside Interfaces: FastEthernet1/0
Hits: 30  Misses: 15
Expired translations: 12
Dynamic mappings:
```

- **Total translations: 2 (0 static, 2 dynamic, 2 extended):** two active translations, both dynamic. **Extended** means the translation includes port numbers, which PAT always uses.
- **Outside Interfaces** and **Inside Interfaces:** confirm that `ip nat outside` and `ip nat inside` are on the right interfaces. Check these first when NAT doesn't work.
- **Hits** and **Misses:** a hit is a packet that matched an existing translation. A miss is a packet that needed a new translation.
- **Expired translations: 12:** translations that timed out after their traffic stopped, such as the earlier pings.

Turn off debugging with `undebug all` when you finish.

### Bundle links into an EtherChannel with LACP

If you connect two switches with more than one link, STP blocks all but one link to prevent a loop. An **EtherChannel** bundles the links into one logical interface, called a **port channel**. STP treats the port channel as a single link, so every link in the bundle forwards traffic. The bundle adds bandwidth, and it keeps working if one link fails.

The **Link Aggregation Control Protocol (LACP)** is an open standard (IEEE 802.3ad) that negotiates the bundle between the two switches. To add ports to an EtherChannel with LACP, run `channel-group <number> mode active` in interface configuration mode. In `active` mode, the port starts LACP negotiation. The other end must use `active` or `passive` mode for the bundle to form.

This example bundles Fa0/23 and Fa0/24 on Acc3 into port channel 1, then configures the port channel as a trunk to CD1:

```text
Acc3(config)#int range f0/23-24
Acc3(config-if-range)#channel-group 1 mode active
%EC-5-L3DONTBNDL2: Fa0/23 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/24 suspended: LACP currently not enabled on the remote port.
Acc3(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

Acc3(config-if-range)#exit
Acc3(config)#interface port-channel 1
Acc3(config-if)#description Link to CD1
Acc3(config-if)#switchport mode trunk
Acc3(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

Acc3(config-if)#switchport trunk native vlan 199
```

- **%EC-5-L3DONTBNDL2 ... suspended:** CD1's ports don't run LACP yet, so Acc3 suspends Fa0/23 and Fa0/24 until the other end joins the bundle. Configure the matching EtherChannel on CD1 to bring the bundle up.
- **Creating a port-channel interface Port-channel 1:** IOS creates the logical interface `Port-channel1` automatically when you add the first port to channel group 1.
- **interface port-channel 1:** configure trunking, the native VLAN, and the description on the port channel, not on the member ports. IOS applies the port channel's settings to every member port. The member ports flap after `switchport mode trunk` because IOS applies the trunk setting to them.

Configure the matching EtherChannel on CD1. The channel group number is local to each switch, but using the same number on both ends makes the link easier to follow:

```text
CD1(config)#int range f0/23-24
CD1(config-if-range)#channel-group 1 mode active
%EC-5-L3DONTBNDL2: Fa0/23 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/24 suspended: LACP currently not enabled on the remote port.
CD1(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

CD1(config-if-range)#exit
CD1(config)#int port-channel 1
CD1(config-if)#description Link to Acc3
CD1(config-if)#switchport mode trunk
CD1(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINK-3-UPDOWN: Interface Port-channel1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

CD1(config-if)#switchport trunk native vlan 199
```

CD1 logs the same `suspended` messages briefly, but this time LACP negotiation with Acc3 succeeds. `Port-channel1` changes state to up, which shows that both ends formed the bundle. When you set the port channel to trunk mode, `Port-channel1` goes down and comes back up while IOS applies the setting to its member ports.

Repeat the steps to bundle Acc3's uplinks to CD2. This example bundles Fa0/21 and Fa0/22 into port channel 2 on both switches:

```text
Acc3(config)#int range f0/21-22
Acc3(config-if-range)#channel-group 2 mode active
%EC-5-L3DONTBNDL2: Fa0/21 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/22 suspended: LACP currently not enabled on the remote port.
Acc3(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

Acc3(config-if-range)#exit
Acc3(config)#int port-channel 2
Acc3(config-if)#description Link to CD2
Acc3(config-if)#switchport mode trunk
Acc3(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

Acc3(config-if)#switchport trunk native vlan 199
```

```text
CD2(config)#int range f0/21-22
CD2(config-if-range)#channel-group 2 mode active
%EC-5-L3DONTBNDL2: Fa0/21 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/22 suspended: LACP currently not enabled on the remote port.
CD2(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

%LINK-5-CHANGED: Interface Port-channel2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to up

CD2(config-if-range)#exit
CD2(config)#int port-channel 2
CD2(config-if)#description Link to Acc3
CD2(config-if)#switchport mode trunk
CD2(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINK-3-UPDOWN: Interface Port-channel2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

%LINK-5-CHANGED: Interface Port-channel2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to up

CD2(config-if)#switchport trunk native vlan 199
```

To verify, run `show etherchannel summary` on each switch. Acc3 has both port channels:

```text
Acc3#sh etherchannel summary
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P)
```

CD1 and CD2 each have one port channel to Acc3:

```text
CD1#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P) 
```

```text
CD2#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P)
```

- **Po1(SU) and Po2(SU):** `S` means the port channel is a Layer 2 interface, and `U` means it's in use. A healthy Layer 2 bundle shows `(SU)`.
- **(P):** each member port is in the port channel. A port that shows `(s)` is suspended, `(I)` is stand-alone, and `(D)` is down. Any of these means the port isn't carrying traffic in the bundle.
- **Protocol LACP:** the bundle uses LACP.

Member ports must match each other in speed, duplex, and switchport settings, such as the trunk mode and native VLAN. If one port doesn't match, IOS leaves it out of the bundle.

### Bundle links into an EtherChannel with PAgP

The **Port Aggregation Protocol (PAgP)** is Cisco's proprietary alternative to LACP. It negotiates the bundle the same way, but works only between Cisco devices. To add ports to an EtherChannel with PAgP, run `channel-group <number> mode desirable`. In `desirable` mode, the port starts PAgP negotiation. The other end must use `desirable` or `auto` mode for the bundle to form. Two `auto` ports never start negotiation, so they don't form a bundle.

| PAgP mode | LACP mode | Behavior |
| --- | --- | --- |
| `desirable` | `active` | Starts negotiation |
| `auto` | `passive` | Responds to negotiation but doesn't start it |

Configure everything else the same way as an LACP bundle: create the channel group on the member ports, then set the trunk mode, native VLAN, and description on the port channel. This example bundles Acc4's uplinks into port channel 1 to CD2 and port channel 2 to CD1:

```text
Acc4#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Acc4(config)#int range f0/23-24
Acc4(config-if-range)#channel-group 1 mode desirable
%EC-5-L3DONTBNDL2: Fa0/23 suspended: PAGP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/24 suspended: PAGP currently not enabled on the remote port.
Acc4(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

Acc4(config-if-range)#exit
Acc4(config)#interface port-channel 1
Acc4(config-if)#description Link to CD2
Acc4(config-if)#switchport mode trunk
Acc4(config-if)#switchport trunk native vlan 199
Acc4(config-if)#
%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

Acc4(config-if)#exit
Acc4(config)#int range f0/21-22
Acc4(config-if-range)#channel-group 2 mode desirable
%EC-5-L3DONTBNDL2: Fa0/21 suspended: PAGP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/22 suspended: PAGP currently not enabled on the remote port.
Acc4(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

Acc4(config-if-range)#exit
Acc4(config)#interface port-channel 2
Acc4(config-if)#description Link to CD1
Acc4(config-if)#switchport mode trunk
Acc4(config-if)#switchport trunk native vlan 199
```

Configure the matching bundles on CD2 and CD1. Each end of a bundle must use the same protocol:

```text
CD2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
CD2(config)#int range f0/23-24
CD2(config-if-range)#channel-group 1 mode desirable
%EC-5-L3DONTBNDL2: Fa0/23 suspended: PAGP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/24 suspended: PAGP currently not enabled on the remote port.
CD2(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

CD2(config-if-range)#exit
CD2(config)#interface port-channel 1
CD2(config-if)#description Link to Acc4
CD2(config-if)#switchport mode trunk
CD2(config-if)#
%LINK-3-UPDOWN: Interface Port-channel1, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to down
CD2(config-if)#switchport trunk native vlan 199
```

```text
CD1(config)#int range f0/21-22
CD1(config-if-range)#channel-group 2 mode desirable
%EC-5-L3DONTBNDL2: Fa0/21 suspended: PAGP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/22 suspended: PAGP currently not enabled on the remote port.
CD1(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

%LINK-5-CHANGED: Interface Port-channel2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to up

CD1(config-if-range)#exit
CD1(config)#int port-channel 2
CD1(config-if)#description Link to Acc4
CD1(config-if)#switchport mode trunk
CD1(config-if)#
%LINK-3-UPDOWN: Interface Port-channel2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to down

CD1(config-if)#switchport trunk native vlan 199
```

The port channel on CD2 and CD1 goes down after `switchport mode trunk`. It comes back up when both ends of the bundle have matching trunk settings. On Acc4, `Port-channel1` comes up after you set the native VLAN to 199 on both ends.

To verify, run `show etherchannel summary` on each switch:

```text
CD1#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           PAgP   Fa0/21(P) Fa0/22(P) 
```

```text
CD2#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           PAgP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P)
```

```text
Acc4#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           PAgP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           PAgP   Fa0/21(P) Fa0/22(P)
```

- **Acc4:** both port channels use PAgP, and every member port shows `(P)`.
- **CD1 and CD2:** each switch runs one LACP bundle to Acc3 and one PAgP bundle to Acc4. A switch can run different protocols on different bundles, as long as both ends of each bundle use the same protocol.

### Bundle links into a static EtherChannel

A **static EtherChannel** bundles ports without a negotiation protocol. To create one, run `channel-group <number> mode on` on the member ports. The switch forces the ports into the bundle without sending LACP or PAgP messages, so both ends must use `mode on`. A port in `on` mode doesn't negotiate with a port in `active`, `passive`, `desirable`, or `auto` mode, so mixing them doesn't form a bundle.

Because the switches don't negotiate, they can't detect a misconfiguration, like a cable connected to the wrong switch or a member port that doesn't match. A static bundle with a mistake on one end can cause a loop or drop traffic. Use LACP when both devices support it.

This example bundles Gi0/1 and Gi0/2 between CD1 and CD2 into port channel 3:

```text
CD1(config)#int range g0/1-2
CD1(config-if-range)#channel-group 3 mode on
CD1(config-if-range)#
Creating a port-channel interface Port-channel 3

%LINK-5-CHANGED: Interface Port-channel3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel3, changed state to up

CD1(config-if-range)#exit
CD1(config)#int port-channel 3
CD1(config-if)#description Link to CD2
CD1(config-if)#switchport mode trunk
CD1(config-if)#switchport trunk native vlan 199
```

```text
CD2(config)#int range g0/1-2
CD2(config-if-range)#channel-group 3 mode on
CD2(config-if-range)#
Creating a port-channel interface Port-channel 3

%LINK-5-CHANGED: Interface Port-channel3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel3, changed state to up

CD2(config-if-range)#exit
CD2(config)#int port-channel 3
CD2(config-if)#description Link to CD1
CD2(config-if)#switchport mode trunk
CD2(config-if)#switchport trunk native vlan 199
```

Unlike the LACP and PAgP examples, IOS doesn't log any `suspended` messages. `Port-channel3` comes up as soon as you create it, because the switch doesn't wait for the other end to agree.

To verify, run `show etherchannel summary`:

```text
CD1#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 3
Number of aggregators:           3

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           PAgP   Fa0/21(P) Fa0/22(P) 
3      Po3(SU)           -      Gig0/1(P) Gig0/2(P) 
```

```text
CD2#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 3
Number of aggregators:           3

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           PAgP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P) 
3      Po3(SU)           -      Gig0/1(P) Gig0/2(P) 
```

Po3 shows `-` in the **Protocol** column because a static bundle doesn't use LACP or PAgP. Both member ports show `(P)`, so the bundle is up and carrying traffic.

#### How the EtherChannel changes spanning tree

Without the bundle, Gi0/1 and Gi0/2 are two parallel links between CD1 and CD2. STP sees a loop and blocks one of the links on CD2, so only one GigabitEthernet link carries traffic. The blocked link sits idle until the other link fails.

With the bundle, STP sees `Po3` as a single port instead of two. There's no loop to break, so STP doesn't block either member link, and both links forward traffic:

- **Root bridge:** CD1 is still the root bridge for VLAN 10, because the bundle doesn't change any bridge priority. CD1's `Po3` is a designated port. On CD2, `Po3` becomes the root port, the path to CD1, and replaces the single Gi0/2 root port.
- **Bandwidth:** the bundle has a combined bandwidth of 2 Gbps, twice the bandwidth of one link. STP calculates a lower cost for the port channel than for a single link. With the default short path cost method, a single GigabitEthernet link costs 4 and a two-port GigabitEthernet bundle costs 3. The same applies to the FastEthernet bundles to the access switches, which have 200 Mbps each.
- **Per-flow traffic:** the switch spreads traffic across member links by hashing addresses in each frame, such as the source and destination MAC addresses. Each flow uses one member link, so a single flow never gets more than 1 Gbps. The extra bandwidth helps when many flows share the bundle.
- **Link failure:** if one member link fails, the bundle stays up on the other link. STP doesn't recalculate the topology, so traffic keeps flowing without the 30-second or longer STP delay. Only the bandwidth drops.

To check the result, run `show spanning-tree vlan 10` on CD2. `Po3` appears as a single interface with the role `Root`, and Gi0/1 and Gi0/2 no longer appear on their own.

### Bundle routed ports into a Layer 3 EtherChannel

A **Layer 3 EtherChannel** bundles routed ports instead of switchports. The port channel acts as a single routed interface with its own IP address, like a router interface with extra bandwidth. Use it to connect Layer 3 switches when you route between them instead of trunking VLANs.

To create one:

1. Run `no switchport` on the member ports to turn them into routed ports. Do this before you add them to the channel group, so IOS creates a Layer 3 port channel.
2. Run `channel-group <number> mode active` to bundle the ports with LACP.
3. Run `interface port-channel <number>`, then `ip address <address> <mask>` to address the port channel. Put the IP address on the port channel, not on the member ports.
4. Run `no shutdown` on the port channel.

This example connects three Layer 3 switches in a triangle. Each link is a two-port bundle with its own /30 subnet:

| Link | Port channel | Subnet | Addresses |
| --- | --- | --- | --- |
| Switch1 to Switch2 | Po1 | 192.168.0.0/30 | Switch1 .1, Switch2 .2 |
| Switch1 to Switch3 | Po2 | 192.168.0.4/30 | Switch1 .5, Switch3 .6 |
| Switch2 to Switch3 | Po3 | 192.168.0.8/30 | Switch2 .9, Switch3 .10 |

Switch1 bundles Gi1/0/1-2 into Po1 to Switch2 and Gi1/0/3-4 into Po2 to Switch3:

```text
Switch1(config)#int range g1/0/1-2
Switch1(config-if-range)#no switchport
Switch1(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to up

Switch1(config-if-range)#channel-group 1 mode active
%EC-5-L3DONTBNDL2: Gig1/0/1 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/2 suspended: LACP currently not enabled on the remote port.
Switch1(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to up

Switch1(config-if-range)#exit
Switch1(config)#int port-channel 1
Switch1(config-if)#ip add 192.168.0.1 255.255.255.252
Switch1(config-if)#no shut
Switch1(config-if)#
%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

Switch1(config-if)#exit
Switch1(config)#int range g1/0/3-4
Switch1(config-if-range)#no switchport
Switch1(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to up

Switch1(config-if-range)#channel-group 2 mode active
%EC-5-L3DONTBNDL2: Gig1/0/3 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/4 suspended: LACP currently not enabled on the remote port.
Switch1(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to up

Switch1(config-if-range)#exit
Switch1(config)#int port-channel 2
Switch1(config-if)#ip add 192.168.0.5 255.255.255.252
Switch1(config-if)#no shut
```

Switch2 bundles Gi1/0/1-2 into Po1 to Switch1 and Gi1/0/5-6 into Po3 to Switch3:

```text
Switch2(config)#int range g1/0/1-2
Switch2(config-if-range)#no switchport
Switch2(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to up

Switch2(config-if-range)#channel-group 1 mode active
%EC-5-L3DONTBNDL2: Gig1/0/1 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/2 suspended: LACP currently not enabled on the remote port.
Switch2(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to up

%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

Switch2(config-if-range)#exit
Switch2(config)#int port-channel 1
Switch2(config-if)#ip add 192.168.0.2 255.255.255.252
Switch2(config-if)#no shut
```

```text
Switch2(config)#int range g1/0/5-6
Switch2(config-if-range)#no switchport
Switch2(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to up

Switch2(config-if-range)#channel-group 3 mode active
%EC-5-L3DONTBNDL2: Gig1/0/5 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/6 suspended: LACP currently not enabled on the remote port.
Switch2(config-if-range)#
Creating a port-channel interface Port-channel 3

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to up

Switch2(config-if-range)#exit
Switch2(config)#int port-channel 3
Switch2(config-if)#ip add 192.168.0.9 255.255.255.252
Switch2(config-if)#no shut
```

Switch3 bundles Gi1/0/3-4 into Po2 to Switch1 and Gi1/0/5-6 into Po3 to Switch2:

```text
Switch3(config)#int range g1/0/3-4
Switch3(config-if-range)#no switchport
Switch3(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to up

Switch3(config-if-range)#channel-group 2 mode active
%EC-5-L3DONTBNDL2: Gig1/0/3 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/4 suspended: LACP currently not enabled on the remote port.
Switch3(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to up

%LINK-5-CHANGED: Interface Port-channel2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to up

Switch3(config-if-range)#exit
Switch3(config)#int port-channel 2
Switch3(config-if)#ip add 192.168.0.6 255.255.255.252
Switch3(config-if)#no shut
```

```text
Switch3(config)#int range g1/0/5-6
Switch3(config-if-range)#no switchport
Switch3(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to up

Switch3(config-if-range)#channel-group 3 mode active
%EC-5-L3DONTBNDL2: Gig1/0/5 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/6 suspended: LACP currently not enabled on the remote port.
Switch3(config-if-range)#
Creating a port-channel interface Port-channel 3

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to up

%LINK-5-CHANGED: Interface Port-channel3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel3, changed state to up

Switch3(config-if-range)#exit
Switch3(config)#int port-channel 3
Switch3(config-if)#ip add 192.168.0.10 255.255.255.252
Switch3(config-if)#no shut
```

To verify, run `show etherchannel summary` on each switch:

```text
Switch1#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(RU)           LACP   Gig1/0/1(P) Gig1/0/2(P) 
2      Po2(RU)           LACP   Gig1/0/3(P) Gig1/0/4(P) 
```

```text
Switch2#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(RU)           LACP   Gig1/0/1(P) Gig1/0/2(P) 
3      Po3(RU)           LACP   Gig1/0/5(P) Gig1/0/6(P) 
```

```text
Switch3#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

2      Po2(RU)           LACP   Gig1/0/3(P) Gig1/0/4(P) 
3      Po3(RU)           LACP   Gig1/0/5(P) Gig1/0/6(P) 
```

Each port channel shows `(RU)`. `R` means the port channel is a Layer 3 interface, and `U` means it's in use. A Layer 2 bundle shows `(SU)` instead. If a port channel shows `(SU)` when you expect `(RU)`, you added the member ports to the channel group before you ran `no switchport`.

Routed links don't carry VLANs, so spanning tree doesn't run on them and never blocks any of the three bundles. To send traffic between the switches, configure a routing protocol such as OSPF, or static routes, on the port channel subnets.


### Configure a trunk between switches

A **trunk** carries traffic for multiple VLANs over one link between switches. Before you configure one, run `show interfaces <interface> switchport` to check the port's current mode:

```text
SW1#sh int g0/1 switchport 
Name: Gig0/1
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: On
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
Voice VLAN: none
```

- **Administrative Mode: dynamic auto:** the port uses the **Dynamic Trunking Protocol (DTP)** and becomes a trunk only if the other end asks for one. A `dynamic auto` port never asks, so if both ends are `dynamic auto`, the link stays an access link.
- **Operational Mode: static access:** the port is working as an access port, not a trunk.
- **Operational Trunking Encapsulation: native:** the port isn't trunking, so it doesn't tag frames.
- **Negotiation of Trunking: On:** the port sends and answers DTP messages.
- **Access Mode VLAN: 1:** the port carries only VLAN 1.

To make the port a trunk, run `switchport mode trunk` in interface configuration mode on both ends of the link. Some switches support two trunking encapsulations, ISL and 802.1Q. On those switches, run `switchport trunk encapsulation dot1q` first, because IOS rejects `switchport mode trunk` while the encapsulation is set to negotiate. Switches that support only 802.1Q, like SW1 and SW3 in this example, don't have that command. SW2 needs it on both of its trunk ports:

```text
SW1(config)#int g0/1
SW1(config-if)#switch mode trunk
SW2(config)#int g0/1
SW2(config-if)#switch trunk encap dot1q
SW2(config-if)#switch mode trunk
SW2(config-if)#int g0/2
SW2(config-if)#switch trunk encap dot1q
SW2(config-if)#switch mode trunk
SW3(config)#int g0/2
SW3(config-if)#switch mode trunk
```

To verify, run `show interfaces trunk`. Each trunk port appears with its encapsulation, its native VLAN, and the VLANs it carries. You can also run `show interfaces <interface> switchport` again. **Administrative Mode** and **Operational Mode** both show `trunk`.

### Set the VTP domain and mode

The **VLAN Trunking Protocol (VTP)** shares VLAN configuration between switches over trunk links. You create a VLAN once on a switch in **server** mode, and VTP sends it to the other switches in the same **VTP domain**. Run `vtp domain <name>` to set the domain name and `vtp mode <mode>` to set the switch's role. This example sets SW1's domain to `ExampleDomain` and confirms that SW1 is a VTP server:

```text
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#vtp domain ExampleDomain
Changing VTP domain name from NULL to ExampleDomain
SW1(config)#%SW_VLAN-6-VTP_DOMAIN_NAME_CHG: VTP domain name changed to ExampleDomain.

SW1(config)#vtp mode server
Device mode already VTP SERVER.
```

- **from NULL to ExampleDomain:** SW1 had no domain name before this change. The name is case-sensitive, so every switch in the domain must use exactly `ExampleDomain`.
- **Device mode already VTP SERVER:** server is the default mode, so SW1 was already a server.

VTP has three modes:

| Mode | Creates and changes VLANs | Syncs VLANs from other switches | Forwards VTP messages |
| --- | --- | --- | --- |
| Server | Yes | Yes | Yes |
| Client | No | Yes | Yes |
| Transparent | Yes, locally only | No | Yes |

Set the mode on each of the other switches. This example makes SW2 transparent:

```text
SW2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#vtp mode transparent
Setting device to VTP TRANSPARENT mode.
```

This example makes SW3 a client and sets its domain:

```text
SW3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW3(config)#vtp mode client
Setting device to VTP CLIENT mode.
SW3(config)#vtp domain ExampleDomain
Domain name already set to ExampleDomain.
```

SW3 already had the `ExampleDomain` domain name before you set it. A switch with no domain name takes the domain name from the first VTP advertisement it receives on a trunk, so SW3 learned `ExampleDomain` from the other switches.

To verify, run `show vtp status`. It shows the domain name, the mode, and the **configuration revision** number, which increases each time you change a VLAN on a server.

{{< admonition "Warning" error >}}
Switches in a VTP domain sync to the VLAN database with the highest configuration revision number. If you connect a switch with a higher revision number and the same domain name, its VLANs overwrite the VLANs on every other switch in the domain, even when it's a client. Ports assigned to deleted VLANs stop forwarding traffic. Before you add a switch to a production domain, reset its revision number to 0. To reset it, set the switch to transparent mode and then back, or change its domain name and then change it back.
{{< /admonition >}}

### Create and name VLANs

To create a VLAN, run `vlan <id>` in global configuration mode. IOS enters VLAN configuration mode, where `name <name>` gives the VLAN a descriptive name. You can run `vlan <id>` again from VLAN configuration mode to create the next VLAN without returning to global configuration mode. This example creates VLAN 10 for engineering, VLAN 20 for sales, and VLAN 199 for the trunk native VLAN:

```text
SW1(config)#vlan 10
SW1(config-vlan)#name Eng
SW1(config-vlan)#vlan 20
SW1(config-vlan)#name Sales
SW1(config-vlan)#vlan 199
SW1(config-vlan)#name Native
SW1#
%SYS-5-CONFIG_I: Configured from console by console

SW1#sh vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/2
10   Eng                              active    
20   Sales                            active    
199  Native                           active 
```

- **VLANs 10, 20, and 199:** each VLAN is `active` with its new name, but has no ports. A new VLAN has no ports until you assign access ports to it.
- **VLAN 1:** every access port is still in the default VLAN.
- **Gig0/1 is missing:** `show vlan brief` lists only access ports, and Gig0/1 is the trunk to SW2.

SW1 is a VTP server, so VTP sends the new VLANs to SW3, the client. SW2 is transparent, so it forwards the VTP messages but doesn't add the VLANs to its own database.

### Assign access ports to a VLAN

An **access port** carries traffic for a single VLAN, usually to an end device like a PC. To assign a port to a VLAN, run `switchport mode access` and then `switchport access vlan <id>` in interface configuration mode. `switchport mode access` makes the port a permanent access port, so it never negotiates a trunk. To configure several ports at once, run `interface range <first>-<last>`. This example puts SW1's Fa0/1 and Fa0/2 in VLAN 10 (Eng) and Fa0/3 in VLAN 20 (Sales):

```text
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#int range f0/1-2
SW1(config-if-range)#switch mode access
SW1(config-if-range)#switch access vlan 10
SW1(config-if-range)#int f0/3
SW1(config-if)#switch mode access
SW1(config-if)#switch access vlan 20
```

On SW3, Fa0/1 and Fa0/2 go in VLAN 20 (Sales) and Fa0/3 goes in VLAN 10 (Eng). SW3 is a VTP client, so it learned VLANs 10 and 20 from SW1 and you don't need to create them:

```text
SW3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW3(config)#int range f0/1-2
SW3(config-if-range)#switch mode access
SW3(config-if-range)#switch access vlan 20
SW3(config-if-range)#int f0/3
SW3(config-if)#switch mode access
SW3(config-if)#switch access vlan 10
```

To verify, run `show vlan brief`. Each port appears in the **Ports** column of its new VLAN instead of VLAN 1.

### Change the native VLAN on a trunk

An 802.1Q trunk sends frames in its **native VLAN** without a VLAN tag. The native VLAN is VLAN 1 by default. To change it, run `switchport trunk native vlan <id>` in interface configuration mode on both ends of the trunk. The native VLAN must match on both ends. If it doesn't, untagged frames from one VLAN arrive in a different VLAN on the other switch, and CDP logs a `NATIVE_VLAN_MISMATCH` message. This example sets the native VLAN to 199 on every trunk:

```text
SW1(config)#int g0/1
SW1(config-if)#switch trunk native vlan 199
```

```text
SW2(config-if)#int g0/2
SW2(config-if)#switch trunk native vlan 199
SW2(config-if)#
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/2 (199), with SW3 GigabitEthernet0/2 (1).
```

```text
SW3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW3(config)#int g0/2
SW3(config-if)#
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/2 (1), with SW2 GigabitEthernet0/2 (199).

SW3(config-if)#switch trunk native vlan 199
SW3(config-if)#%SPANTREE-2-UNBLOCK_CONSIST_PORT: Unblocking GigabitEthernet0/2 on VLAN0199. Port consistency restored.

%SPANTREE-2-UNBLOCK_CONSIST_PORT: Unblocking GigabitEthernet0/2 on VLAN0001. Port consistency restored.
```

The logs show what happens while the two ends of a trunk don't match:

- **`%CDP-4-NATIVE_VLAN_MISMATCH` on SW2:** after you change SW2's Gi0/2, CDP reports that SW2 uses native VLAN 199 and SW3 still uses VLAN 1. SW3 logs the same mismatch from its side.
- **`%SPANTREE-2-UNBLOCK_CONSIST_PORT` on SW3:** while the native VLANs didn't match, spanning tree blocked Gi0/2 on VLAN 1 and VLAN 199 to prevent frames from leaking between the two VLANs. After you set SW3's native VLAN to 199, both ends match, and spanning tree unblocks the port on both VLANs.

To verify, run `show interfaces trunk` on each switch and check the **Native vlan** column. Each trunk port shows `199`. SW2 is in VTP transparent mode, so VTP doesn't send it VLAN 199. Create VLAN 199 on SW2 with `vlan 199` so the VLAN exists on every switch that uses it.

### Route between VLANs with router on a stick

Hosts in different VLANs are in different subnets, so they need a router to reach each other. In a **router on a stick** design, one physical router interface connects to a switch trunk and routes for every VLAN. You split that interface into **subinterfaces**, one per VLAN. Each subinterface tags its traffic with a VLAN ID and acts as the default gateway for that VLAN's subnet.

A **subinterface** is a logical interface that IOS creates on top of a physical interface. Each subinterface has its own IP address, its own VLAN, and its own connected route, but it shares the physical port's link and bandwidth. A router needs an interface in each subnet it routes between, and a physical interface has only one primary IP address. The trunk carries frames from every VLAN on the same wire, each with an 802.1Q tag. When a frame arrives, the router reads its tag and hands it to the subinterface with the matching `encapsulation dot1q` VLAN ID. The router routes the packet, then sends it back out the subinterface for the destination VLAN, tagged with that VLAN's ID.

Subinterfaces let one router port serve many VLANs without a separate cable and port for each one. The tradeoff is that all routed traffic between VLANs crosses the same link twice, once in and once out. In larger networks, a Layer 3 switch with a switch virtual interface (SVI) for each VLAN usually does this job instead.

Start by checking the router's interfaces with `show ip interface brief`:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        unassigned      YES unset  administratively down down 
FastEthernet0/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

To configure router on a stick:

1. Enter interface configuration mode for the physical interface and run `no ip address`. The physical interface doesn't need an address because the subinterfaces carry the IP addresses.
2. Run `no shutdown` on the physical interface. Subinterfaces stay down while the physical interface is shut down.
3. Run `interface <interface>.<number>` to create a subinterface. The number after the dot can be any value, but matching it to the VLAN ID makes the configuration easier to read.
4. Run `encapsulation dot1q <vlan-id>` to tag the subinterface's traffic with the VLAN ID.
5. Run `ip address <address> <mask>` to set the default gateway address for that VLAN.

This example creates subinterfaces for VLAN 10 (10.10.10.0/24) and VLAN 20 (10.10.20.0/24) on Fa0/0:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int f0/0
R1(config-if)#no ip address
R1(config-if)#no shutdown

R1(config-if)#
%LINK-5-CHANGED: Interface FastEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up

R1(config-if)#int f0/0.10
R1(config-subif)#
%LINK-3-UPDOWN: Interface FastEthernet0/0.10, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0.10, changed state to up

R1(config-subif)#encapsulation dot1q 10
R1(config-subif)#ip address 10.10.10.1 255.255.255.0
R1(config-subif)#int f0/0.20
R1(config-subif)#
%LINK-3-UPDOWN: Interface FastEthernet0/0.20, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0.20, changed state to up
```

Run `encapsulation dot1q` before `ip address`. If the subinterface has no encapsulation, IOS rejects the IP address with this error:

```text
% Configuring IP routing on a LAN subinterface is only allowed if that
subinterface is already configured as part of an IEEE 802.10, IEEE 802.1Q,
or ISL vLAN.
```

The router's subinterfaces send and receive tagged frames, so the switch port that connects to the router must be a trunk. In this example, SW2's Fa0/1 connects to R1. SW2 supports both ISL and 802.1Q, so it needs `switchport trunk encapsulation dot1q` before `switchport mode trunk`:

```text
SW2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#int f0/1
SW2(config-if)#switch trunk encap dot1q
SW2(config-if)#switchport mode trunk
```

To verify, run `show ip interface brief` on the router. Each subinterface shows its gateway address and is `up`/`up`:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        unassigned      YES unset  up                    up 
FastEthernet0/0.10     10.10.10.1      YES manual up                    up 
FastEthernet0/0.20     10.10.20.1      YES manual up                    up 
FastEthernet0/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

Fa0/0 has no IP address, but it's `up`/`up`. Fa0/0.10 is the gateway for VLAN 10 at 10.10.10.1, and Fa0/0.20 is the gateway for VLAN 20 at 10.10.20.1.

#### Delete a subinterface

To delete a subinterface, run `no interface <interface>.<number>` in global configuration mode. This removes the subinterface and its configuration, including its IP address and encapsulation. For example, to delete a subinterface you created by mistake, like Fa0/0.120:

```text
R1(config)#no int f0/0.120
```

On real IOS, the deleted subinterface can stay in `show ip interface brief` with the status `deleted` until you reload the router. It no longer routes traffic. If you create a subinterface with the same number before the reload, IOS reuses that entry.

### Route between VLANs with a Layer 3 switch

A **Layer 3 switch** can route between VLANs itself, so traffic doesn't need to cross a trunk to an external router and back. Instead of router subinterfaces, you create a **switch virtual interface (SVI)** for each VLAN and give it the VLAN's default gateway address. The switch routes between the SVIs internally.

To configure a Layer 3 switch:

1. Run `ip routing` in global configuration mode. Routing is turned off by default, so without this command the switch doesn't route between its SVIs.
2. Run `interface vlan <vlan-id>` to create the SVI for a VLAN.
3. Run `ip address <address> <mask>` to set the default gateway address for that VLAN.

This example enables routing on SW2 and creates SVIs for VLAN 10 and VLAN 20:

```text
SW2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#ip routing
SW2(config)#int vlan 10
SW2(config-if)#
%LINK-5-CHANGED: Interface Vlan10, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan10, changed state to up

SW2(config-if)#ip add 10.10.10.1 255.255.255.0
SW2(config-if)#int vlan 20
SW2(config-if)#
%LINK-5-CHANGED: Interface Vlan20, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan20, changed state to up
```

Vlan10 and Vlan20 come up as soon as you create them. An SVI is up only when its VLAN exists on the switch and at least one port in that VLAN is up, either an access port or a trunk that carries the VLAN. Vlan10 uses the gateway address 10.10.10.1, the same address that R1's Fa0/0.10 used in the router on a stick workflow. Hosts keep the same default gateway when you move routing from the router to the switch.

## Spanning tree

### Set the spanning tree root bridge for a VLAN

Spanning Tree Protocol (STP) blocks redundant links between switches to prevent loops. Every other switch builds its path toward one switch, the **root bridge**. The switch with the lowest **bridge ID** becomes the root. The bridge ID is the bridge priority plus the switch's MAC address, so if every switch keeps the default priority, the switch with the lowest MAC address wins. That switch might be an old access switch at the edge of the network. Set the root yourself so traffic takes the best paths, and pick a backup root that takes over if the root fails.

Cisco switches run a separate spanning tree for each VLAN, so you set the root per VLAN. Run `spanning-tree vlan <vlan-id> root primary` on the switch that should be the root. This example makes CD1 the root bridge for VLAN 10:

```text
CD1(config)#spanning-tree vlan 10 root primary
CD1#show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    24586
             Address     0090.0CA0.3902
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    24586  (priority 24576 sys-id-ext 10)
             Address     0090.0CA0.3902
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/21           Desg FWD 19        128.21   P2p
Fa0/24           Desg FWD 19        128.24   P2p
Gi0/1            Desg FWD 4         128.25   P2p
Gi0/2            Desg FWD 4         128.26   P2p
```

- **This bridge is the root:** CD1 is the root bridge for VLAN 10. The **Root ID** and **Bridge ID** match.
- **Priority 24586 (priority 24576 sys-id-ext 10):** `root primary` set CD1's priority to 24576, which is lower than the default of 32768. IOS adds the VLAN number, the **system ID extension**, so the bridge ID priority is 24576 + 10 = 24586.
- **Desg FWD:** every port on the root bridge is a **designated port** in the forwarding state. The root bridge never blocks its own ports.

Run `spanning-tree vlan <vlan-id> root secondary` on the switch that should take over if the root fails. This example makes CD2 the backup root:

```text
CD2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
CD2(config)#spanning-tree vlan 10 root secondary
CD2#show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    24586
             Address     0090.0CA0.3902
             Cost        4
             Port        26(GigabitEthernet0/2)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    28682  (priority 28672 sys-id-ext 10)
             Address     0090.0C16.7A9B
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/21           Desg FWD 19        128.21   P2p
Fa0/24           Desg FWD 19        128.24   P2p
Gi0/1            Desg FWD 4         128.25   P2p
Gi0/2            Root FWD 4         128.26   P2p
```

- **Priority 28682 (priority 28672 sys-id-ext 10):** `root secondary` set CD2's priority to 28672. That's higher than CD1's 24576 but lower than the default 32768, so CD2 becomes the root only if CD1 fails.
- **Root ID:** CD2 lists CD1's priority and MAC address as the root.
- **Cost 4** and **Port 26(GigabitEthernet0/2):** CD2 reaches the root through Gi0/2 with a cost of 4, the cost of one GigabitEthernet link. Gi0/2 is CD2's **root port**, its best path to the root.

Run `show spanning-tree vlan <vlan-id>` on the access switches to check which links they use and which they block:

```text
Acc3#show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    24586
             Address     0090.0CA0.3902
             Cost        19
             Port        24(FastEthernet0/24)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0001.C962.D43D
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/21           Altn BLK 19        128.21   P2p
Fa0/24           Root FWD 19        128.24   P2p
```

```text
Acc4#show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    24586
             Address     0090.0CA0.3902
             Cost        19
             Port        21(FastEthernet0/21)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0060.708A.D564
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/21           Root FWD 19        128.21   P2p
Fa0/24           Altn BLK 19        128.24   P2p
```

- **Priority 32778 (priority 32768 sys-id-ext 10):** both access switches keep the default priority, so neither can become the root while CD1 or CD2 is up.
- **Cost 19:** each access switch reaches the root over one FastEthernet link, which has a cost of 19. Acc3 uses Fa0/24 as its root port, and Acc4 uses Fa0/21.
- **Altn BLK:** each access switch has a second uplink in the **alternate** role and the **blocking** state. Acc3 blocks Fa0/21 and Acc4 blocks Fa0/24. The alternate port doesn't forward traffic, which prevents a loop. If the root port fails, the alternate port takes over.

### Enable PortFast and BPDU guard on edge ports

When a port comes up, STP holds it in the listening and learning states for 30 seconds before it forwards traffic. On a port that connects to a single host, like a PC, server, or router, that delay serves no purpose and can make the host's DHCP request time out. **PortFast** skips the listening and learning states, so the port forwards traffic as soon as it comes up.

A PortFast port must never connect to another switch, because skipping the listening and learning states can create a loop. **BPDU guard** protects against that mistake. If a BPDU guard port receives a bridge protocol data unit (BPDU), which only switches send, the switch shuts the port down in the **err-disabled** state. Enable both features together on every edge port.

To enable them, run `spanning-tree portfast` and `spanning-tree bpduguard enable` in interface configuration mode. This example enables both on Fa0/1, the host port on Acc3 and Acc4:

```text
Acc3(config-if)#spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single
host. Connecting hubs, concentrators, switches, bridges, etc... to this
interface  when portfast is enabled, can cause temporary bridging loops.
Use with CAUTION

%Portfast has been configured on FastEthernet0/1 but will only
have effect when the interface is in a non-trunking mode.
Acc3(config-if)#spanning-tree bpduguard enable
```

```text
Acc4(config-if)#spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single
host. Connecting hubs, concentrators, switches, bridges, etc... to this
interface  when portfast is enabled, can cause temporary bridging loops.
Use with CAUTION

%Portfast has been configured on FastEthernet0/1 but will only
have effect when the interface is in a non-trunking mode.
Acc4(config-if)#spanning-tree bpduguard enable
```

This example enables both on Gi0/1 on CD1 and CD2:

```text
CD1(config)#int g0/1
CD1(config-if)#spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single
host. Connecting hubs, concentrators, switches, bridges, etc... to this
interface  when portfast is enabled, can cause temporary bridging loops.
Use with CAUTION

%Portfast has been configured on GigabitEthernet0/1 but will only
have effect when the interface is in a non-trunking mode.
CD1(config-if)#spanning-tree bpduguard enable
```

```text
CD2(config)#int g0/1
CD2(config-if)#spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single
host. Connecting hubs, concentrators, switches, bridges, etc... to this
interface  when portfast is enabled, can cause temporary bridging loops.
Use with CAUTION

%Portfast has been configured on GigabitEthernet0/1 but will only
have effect when the interface is in a non-trunking mode.
CD2(config-if)#spanning-tree bpduguard enable
```

IOS prints two messages for each `spanning-tree portfast` command:

- **%Warning:** PortFast belongs only on ports that connect to a single host. Connecting a switch, hub, or bridge to a PortFast port can cause a temporary loop.
- **%Portfast has been configured ... non-trunking mode:** PortFast works only on access ports. On a trunk, IOS ignores the command.

To bring an err-disabled port back up, remove the device that sent the BPDU, then run `shutdown` and `no shutdown` on the port.

## MAC, ARP, and routing tables

### View and clear the MAC address table

Run `show mac address-table dynamic` to list the MAC addresses the switch has learned and the port where it learned each one. Each entry maps a MAC address to a VLAN and a port. A port with several entries, like `Fa0/24` in this example, often connects to another switch or router.

```text
SW1#show mac address-table dynamic 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.9626.8970    DYNAMIC      Fa0/24
   1    000c.cf84.8418    DYNAMIC      Fa0/24
   1    0060.2fb3.9152    DYNAMIC      Fa0/2
   1    0090.2b82.ab01    DYNAMIC      Fa0/1
   1    00d0.9701.02a9    DYNAMIC      Fa0/24
```

Run `clear mac address-table dynamic` to remove all dynamic entries. Clear the table when you want the switch to relearn addresses, for example after you move a device to a different port. The table stays empty until the switch receives new frames.

```text
SW1#clear mac address-table dynamic
SW1#show mac address-table dynamic 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
```

### Configure port security on access ports

**Port security** limits which MAC addresses can send traffic into a switch port, and how many. If an unknown device connects to the port, or too many devices connect through it, the switch takes action against the port. By default, the switch shuts the port down.

Before you configure port security, find the MAC address of each host. On a Windows host, run `ipconfig /all` and read the **Physical Address** line. This example shows PC1, which connects to Fa0/1:

```text
C:\>ipconfig /all

FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..: 
   Physical Address................: 0000.1111.1111
   Link-local IPv6 Address.........: FE80::200:CFF:FEA0:A359
   IPv6 Address....................: ::
   IPv4 Address....................: 10.10.10.10
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
```

You can also run `show mac-address-table` on the switch to see which MAC address it learned on each port:

```text
SW1#sh mac-address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0000.1111.1111    DYNAMIC     Fa0/1
   1    0000.2222.2222    DYNAMIC     Fa0/2
```

To configure port security:

1. Run `switchport mode access`. Port security doesn't work on a port that negotiates its mode with DTP, so set the mode explicitly.
2. Run `switchport port-security` to enable port security on the port. With no other settings, the port allows one MAC address, learns it from the first frame it receives, and shuts down if a second MAC address appears.
3. Optional: run `switchport port-security maximum <number>` to allow more than one MAC address.
4. Optional: run `switchport port-security mac-address <mac>` to configure an allowed MAC address manually.

This example allows two MAC addresses on Fa0/1, one configured manually as 0000.1111.1111. Fa0/2 uses the defaults:

```text
SW1(config)#int f0/1
SW1(config-if)#switchport mode access
SW1(config-if)#switchport port-security
SW1(config-if)#switchport port-security maximum 2
SW1(config-if)#switchport port-security mac-address 0000.1111.1111
SW1(config-if)#int f0/2
SW1(config-if)#switchport mode access
SW1(config-if)#switchport port-security
```

Send traffic between the hosts so the switch learns their MAC addresses. This example pings PC1 (10.10.10.10, on Fa0/1) from PC2 (10.10.10.11, on Fa0/2):

```text
C:\>ping 10.10.10.10

Pinging 10.10.10.10 with 32 bytes of data:

Reply from 10.10.10.10: bytes=32 time<1ms TTL=128
Reply from 10.10.10.10: bytes=32 time<1ms TTL=128
Reply from 10.10.10.10: bytes=32 time<1ms TTL=128
Reply from 10.10.10.10: bytes=32 time<1ms TTL=128

Ping statistics for 10.10.10.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

To verify, run `show port-security address` to list the secure MAC addresses on every port:

```text
SW1#sh port-security address
               Secure Mac Address Table
-----------------------------------------------------------------------------
Vlan    Mac Address       Type                          Ports   Remaining Age
                                                                   (mins)
----    -----------       ----                          -----   -------------
   1    0000.1111.1111    SecureConfigured              Fa0/1        -
   1    0000.2222.2222    DynamicConfigured             Fa0/2        -
-----------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 0
Max Addresses limit in System (excluding one mac per port) : 1024
```

- **SecureConfigured:** you configured 0000.1111.1111 on Fa0/1 manually.
- **DynamicConfigured:** the switch learned 0000.2222.2222 on Fa0/2 from the host's traffic.

Run `show port-security interface <interface>` to see the settings and status of one port:

```text
SW1#sh port-security interface f0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 2
Total MAC Addresses        : 1
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0000.1111.1111:1
Security Violation Count   : 0
```

```text
SW1#sh port-security interface f0/2
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0000.2222.2222:1
Security Violation Count   : 0
```

- **Port Status: Secure-up:** port security is on and the port is forwarding traffic.
- **Violation Mode: Shutdown:** the default action. If a violation occurs, the switch puts the port in the err-disabled state.
- **Maximum MAC Addresses:** Fa0/1 allows 2 addresses, as configured. Fa0/2 allows the default of 1.
- **Total MAC Addresses** and **Configured MAC Addresses:** Fa0/1 has one address, the one you configured. It can still learn one more. Fa0/2 has one learned address and no configured addresses, so it has reached its maximum.
- **Security Violation Count: 0:** no unauthorized device has tried to send traffic on either port.

### View the ARP table

Run `show arp` to list the IP-to-MAC address mappings the router has learned on its connected subnets. Use this command to confirm that the router can reach a neighbor at Layer 2, such as its next-hop router or a server. The **Age (min)** column shows how many minutes ago the router learned each entry. A `-` in that column marks the router's own interface address.

```text
R1#show arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  10.10.10.1              -   0090.0CD7.0D01  ARPA   FastEthernet0/0
Internet  10.10.10.2              2   0004.9A96.A9A5  ARPA   FastEthernet0/0
Internet  10.10.10.10             2   0090.21C6.D284  ARPA   FastEthernet0/0
```

### View and add routes

Run `show ip route` to view the routes the router uses to forward packets. At the start, R1 has only a connected (`C`) route and a local (`L`) route for its one configured interface, G0/0. The connected route covers the interface's subnet. The local route is a /32 host route for the interface's own IP address.

```text
R1>show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0
```

To add connected and local routes, assign an IP address to an interface and enable it with `no shutdown`. When the interface comes up, the router adds both routes for the new subnet. Run `do show ip route` to check the routing table without leaving configuration mode.

```text
R1>enable
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int g0/1
R1(config-if)#ip address 10.10.20.1 255.255.255.0
R1(config-if)#no shutdown

R1(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up

R1(config-if)#do show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0
C       10.10.20.0/24 is directly connected, GigabitEthernet0/1
L       10.10.20.1/32 is directly connected, GigabitEthernet0/1
```

A **static route** tells the router how to reach a remote subnet that has no connected route. Configure static routes in small networks, or for a stub network with only one path out, where you don't need a routing protocol to learn routes. Run `ip route` in global configuration mode:

```text
ip route <network> <mask> {<next-hop-ip> | <exit-interface>}
```

- `<network>` and `<mask>`: The destination subnet.
- `<next-hop-ip>`: The IP address of the next router. R1 must already have a route to this address. In this example, the connected route for 10.10.10.0/24 reaches 10.10.10.2.
- `<exit-interface>`: The local interface that sends the packets. Use this option on point-to-point links.

The router marks the route with `S`. In `[1/0]`, `1` is the administrative distance and `0` is the metric. A static route has a default administrative distance of 1, so the router prefers it over a route to the same subnet that a routing protocol learns.

```text
R1(config-if)#exit
R1(config)#ip route 10.10.30.0 255.255.255.0 10.10.10.2
R1(config)#do show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 5 subnets, 2 masks
C       10.10.10.0/24 is directly connected, GigabitEthernet0/0
L       10.10.10.1/32 is directly connected, GigabitEthernet0/0
C       10.10.20.0/24 is directly connected, GigabitEthernet0/1
L       10.10.20.1/32 is directly connected, GigabitEthernet0/1
S       10.10.30.0/24 [1/0] via 10.10.10.2
```

### Remove a static route

To remove a static route, enter the same `ip route` command with `no` in front of it. The `no` command must match the configured route exactly. If it doesn't match, IOS returns `%No matching route to delete` and leaves the route in place.

Check the routing table to find the route's exact form. In this example, each static route lists both a next hop and an exit interface, such as `via 10.0.0.2, FastEthernet0/0`. Those routes were configured with both values, so the `no` command must include both:

```text
Router(config)#do sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 8 subnets, 2 masks
C       10.0.0.0/24 is directly connected, FastEthernet0/0
L       10.0.0.1/32 is directly connected, FastEthernet0/0
C       10.0.1.0/24 is directly connected, FastEthernet0/1
L       10.0.1.1/32 is directly connected, FastEthernet0/1
C       10.0.2.0/24 is directly connected, FastEthernet1/0
L       10.0.2.1/32 is directly connected, FastEthernet1/0
S       10.1.2.0/24 [1/0] via 10.0.0.2, FastEthernet0/0
S       10.1.3.0/24 [1/0] via 10.0.0.2, FastEthernet0/0

Router(config)#no ip route 10.1.2.0 255.255.255.0 f0/0 10.0.0.2
Router(config)#no ip route 10.1.3.0 255.255.255.0 f0/0 10.0.0.2
```

### Add floating static routes as a backup

A **floating static route** is a static route with an administrative distance higher than the dynamic routing protocol's, so the router uses it only when the dynamic route disappears. A static route normally has an AD of 1 and always wins. To make one float, add the AD as the last argument of `ip route`. An AD of 95 is higher than EIGRP's 90, so EIGRP routes take priority while EIGRP is up.

Each router below gets a /16 summary route toward the other half of the network. If EIGRP fails, traffic still has a path:

```text
R1(config)#ip route 10.1.0.0 255.255.0.0 10.0.3.2 95
R2(config)#ip route 10.0.0.0 255.255.0.0 10.1.0.1 95
R3(config)#ip route 10.0.0.0 255.255.0.0 10.1.1.1 95
R4(config)#ip route 10.0.0.0 255.255.0.0 10.1.3.2 95
R5(config)#ip route 10.0.0.0 255.255.0.0 10.0.3.1 95
R5(config)#ip route 10.1.0.0 255.255.0.0 10.1.3.1 95
```

In privileged EXEC mode, run `show ip route` on R1 to check the result:

```text
R1#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
E1 - OSPF external type 1, E2 - OSPF external type 2
i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
ia - IS-IS inter area, * - candidate default, U - per-user static route
o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
+ - replicated route, % - next hop override
Gateway of last resort is not set
10.0.0.0/8 is variably subnetted, 13 subnets, 3 masks
C 10.0.0.0/24 is directly connected, FastEthernet0/0
L 10.0.0.1/32 is directly connected, FastEthernet0/0
C 10.0.1.0/24 is directly connected, FastEthernet0/1
L 10.0.1.1/32 is directly connected, FastEthernet0/1
C 10.0.2.0/24 is directly connected, FastEthernet1/0
L 10.0.2.1/32 is directly connected, FastEthernet1/0
C 10.0.3.0/24 is directly connected, FastEthernet1/1
L 10.0.3.1/32 is directly connected, FastEthernet1/1
S 10.1.0.0/16 [95/0] via 10.0.3.2
D 10.1.0.0/24 [90/30720] via 10.0.0.2, 00:04:48, FastEthernet0/0
D 10.1.1.0/24 [90/33280] via 10.0.0.2, 00:04:45, FastEthernet0/0
D 10.1.2.0/24 [90/35840] via 10.0.0.2, 00:04:41, FastEthernet0/0
D 10.1.3.0/24 [90/266240] via 10.0.0.2, 00:03:02, FastEthernet0/0
```

The static route shows `[95/0]`: an AD of 95 and a metric of 0. It appears in the table next to the EIGRP routes because it has a different prefix length. The router compares AD only between routes to the same prefix. For a packet to a host in 10.1.1.0/24, the router uses the longest prefix match, so the EIGRP /24 route wins and traffic goes out Fa0/0. If EIGRP loses its /24 routes, the /16 static route still matches, and traffic goes to 10.0.3.2 out Fa1/1 instead.

The heading now reads 13 subnets and 3 masks because the /16 route adds a third mask length to the /24 and /32 routes.

## RIP

### Configure RIP on a network

To configure RIP on a network, complete these steps. The workflows that follow show each step in detail.

1. On each router, run `router rip` to start the RIP process.
2. Run `version 2` so the router sends classless updates to 224.0.0.9.
3. Run `no auto-summary` so the router advertises its subnets instead of summarizing them to the classful network.
4. Run `network <classful-network>` for each classful network that contains the router's interfaces. RIP sends updates out those interfaces and advertises their connected subnets.
5. On the router that connects to the ISP, run `passive-interface <interface>` on the ISP-facing interface. Add a `network` command for the ISP link's subnet if you want the internal routers to learn it.
6. On the same router, configure a default route to the ISP with `ip route 0.0.0.0 0.0.0.0 <isp-address>`. Then run `default-information originate` to advertise a default route to the other RIP routers.
7. In privileged EXEC mode, run `show ip route rip` to verify the routes each router learned from RIP.
8. Run `show ip rip database` to see every route RIP knows, including routes that aren't in the routing table.
9. To watch updates as they're sent and received, run `debug ip rip`. Run `undebug all` when you finish.

```text
R1(config)#router rip
R1(config-router)#version 2
R1(config-router)#no auto-summary
R1(config-router)#network 10.0.0.0
```

### Configure RIP and debug its updates

**Routing Information Protocol (RIP)** is a distance vector routing protocol that uses hop count as its metric. Configure it in three commands:

- `router rip` starts the RIP process and enters router configuration mode.
- `network 10.0.0.0` enables RIP on every interface with an address in the classful network 10.0.0.0/8. R1 sends updates out those interfaces and advertises their connected subnets.
- `no auto-summary` stops R1 from summarizing subnets to their classful network at a major network boundary.

```text
R1(config)#router rip
R1(config-router)#network 10.0.0.0
R1(config-router)#no auto-summary
```

In privileged EXEC mode, run `debug ip rip` to watch the updates R1 sends and receives. The output shows two update cycles from R1, each sent out all four interfaces:

```text
R1#debug ip rip
RIP protocol debugging is on
R1#RIP: sending  v1 update to 255.255.255.255 via FastEthernet0/0 (10.0.0.1)
RIP: build update entries
      network 10.0.1.0 metric 1
      network 10.0.2.0 metric 1
      network 10.0.3.0 metric 1
RIP: sending  v1 update to 255.255.255.255 via FastEthernet0/1 (10.0.1.1)
RIP: build update entries
      network 10.0.0.0 metric 1
      network 10.0.2.0 metric 1
      network 10.0.3.0 metric 1
RIP: sending  v1 update to 255.255.255.255 via FastEthernet1/0 (10.0.2.1)
RIP: build update entries
      network 10.0.0.0 metric 1
      network 10.0.1.0 metric 1
      network 10.0.3.0 metric 1
RIP: sending  v1 update to 255.255.255.255 via FastEthernet1/1 (10.0.3.1)
RIP: build update entries
      network 10.0.0.0 metric 1
      network 10.0.1.0 metric 1
      network 10.0.2.0 metric 1

R1#RIP: sending  v1 update to 255.255.255.255 via FastEthernet0/0 (10.0.0.1)
RIP: build update entries
      network 10.0.1.0 metric 1
      network 10.0.2.0 metric 1
      network 10.0.3.0 metric 1
RIP: sending  v1 update to 255.255.255.255 via FastEthernet0/1 (10.0.1.1)
RIP: build update entries
      network 10.0.0.0 metric 1
      network 10.0.2.0 metric 1
      network 10.0.3.0 metric 1
RIP: sending  v1 update to 255.255.255.255 via FastEthernet1/0 (10.0.2.1)
RIP: build update entries
      network 10.0.0.0 metric 1
      network 10.0.1.0 metric 1
      network 10.0.3.0 metric 1
RIP: sending  v1 update to 255.255.255.255 via FastEthernet1/1 (10.0.3.1)
RIP: build update entries
      network 10.0.0.0 metric 1
      network 10.0.1.0 metric 1
      network 10.0.2.0 metric 1
```

Each update in the output has the following parts:

- `sending v1 update`: R1 runs RIP version 1, the default version it sends after `router rip`.
- `to 255.255.255.255`: RIPv1 broadcasts its updates. RIPv2 sends them to the multicast address 224.0.0.9.
- `via FastEthernet0/0 (10.0.0.1)`: The interface that sends the update and that interface's IP address.
- `network 10.0.1.0`: A subnet R1 advertises. RIPv1 is **classful**, so the update carries no subnet mask. The receiving router applies the mask of its own interface in the same major network.
- `metric 1`: The hop count to the subnet. R1 advertises its connected subnets with a metric of 1.
- The second cycle: RIP sends a full update out every enabled interface every 30 seconds by default.

Each update leaves out the subnet of the interface that sends it. For example, the update out FastEthernet0/0 (10.0.0.1) lists 10.0.1.0, 10.0.2.0, and 10.0.3.0, but not 10.0.0.0. This behavior is **split horizon**: a router doesn't advertise a route out the interface it uses to reach that route. Split horizon prevents routing loops between neighbors.

### Switch RIP to version 2

**RIP version 2 (RIPv2)** is classless: its updates carry a prefix length with each subnet. To switch R1 to RIPv2, run `version 2` in router configuration mode. With RIPv2, `no auto-summary` takes effect, and R1 advertises its subnets instead of summarizing them to the classful network at a major network boundary.

Debugging from the previous workflow is still on, so R1's RIPv2 updates appear right after the command:

```text
R1(config)#router rip
R1(config-router)#version 2
R1(config-router)#RIP: sending  v2 update to 224.0.0.9 via FastEthernet0/0 (10.0.0.1)
RIP: build update entries
      10.0.1.0/24 via 0.0.0.0, metric 1, tag 0
      10.0.2.0/24 via 0.0.0.0, metric 1, tag 0
      10.0.3.0/24 via 0.0.0.0, metric 1, tag 0
RIP: sending  v2 update to 224.0.0.9 via FastEthernet0/1 (10.0.1.1)
RIP: build update entries
      10.0.0.0/24 via 0.0.0.0, metric 1, tag 0
      10.0.2.0/24 via 0.0.0.0, metric 1, tag 0
      10.0.3.0/24 via 0.0.0.0, metric 1, tag 0
RIP: sending  v2 update to 224.0.0.9 via FastEthernet1/0 (10.0.2.1)
RIP: build update entries
      10.0.0.0/24 via 0.0.0.0, metric 1, tag 0
      10.0.1.0/24 via 0.0.0.0, metric 1, tag 0
      10.0.3.0/24 via 0.0.0.0, metric 1, tag 0
RIP: sending  v2 update to 224.0.0.9 via FastEthernet1/1 (10.0.3.1)
RIP: build update entries
      10.0.0.0/24 via 0.0.0.0, metric 1, tag 0
      10.0.1.0/24 via 0.0.0.0, metric 1, tag 0
```

The RIPv2 updates differ from the RIPv1 updates in these ways:

- `v2 update to 224.0.0.9`: R1 sends updates to the RIPv2 multicast address instead of broadcasting them. Only devices that listen for RIPv2 process them.
- `10.0.1.0/24`: Each entry includes its prefix length, so the receiving router doesn't have to guess the mask.
- `via 0.0.0.0`: The next-hop field. A value of 0.0.0.0 tells the receiving router to use R1's address, the source of the update, as the next hop.
- `tag 0`: The route tag field. A tag can mark routes, for example routes redistributed from another protocol. A value of 0 means no tag is set.

Split horizon still applies. Each update leaves out the subnet of the interface that sends it.

### View RIP routes

RIP is simple to configure and runs on most vendors' routers because it's an open standard. Use it in small networks or labs where you want routers to learn routes without configuring a static route for every subnet. RIP doesn't scale well:

- It measures distance in hop count only, so it ignores link bandwidth.
- A route with 16 hops is unreachable, which limits a RIP network to 15 hops.
- It converges slowly after a topology change, because routers learn about changes from periodic updates.

In larger networks, use OSPF or EIGRP instead.

Run `show ip route rip` to display only the routes R1 learned from RIP:

```text
R1#sh ip route rip
     10.0.0.0/8 is variably subnetted, 12 subnets, 2 masks
R       10.1.0.0/24 [120/1] via 10.0.0.2, 00:00:01, FastEthernet0/0
R       10.1.1.0/24 [120/2] via 10.0.0.2, 00:00:01, FastEthernet0/0
                    [120/2] via 10.0.3.2, 00:00:16, FastEthernet1/1
R       10.1.2.0/24 [120/2] via 10.0.3.2, 00:00:16, FastEthernet1/1
R       10.1.3.0/24 [120/1] via 10.0.3.2, 00:00:16, FastEthernet1/1
```

Each RIP route has the following parts:

- `R`: The router learned the route from RIP.
- `[120/1]`: `120` is RIP's administrative distance, and `1` is the metric in hops. A connected or static route to the same subnet has a lower administrative distance, so the router prefers it over the RIP route.
- `via 10.0.0.2`: The next hop, which is the neighbor that advertised the route.
- `00:00:01`: The time since R1 last received an update for the route.
- `FastEthernet0/0`: The exit interface toward the next hop.

R1 has two paths to 10.1.1.0/24, one through each neighbor. Both cost 2 hops, so R1 installs both routes and load balances traffic across them.

The heading counts 12 subnets because it includes every route in 10.0.0.0/8, such as connected and local routes, even though the command displays only the RIP routes.

### View the RIP database

The **RIP database** holds every route that RIP knows about, including routes it doesn't install in the routing table. `show ip route rip` shows only the RIP routes that won a place in the routing table. If another source, such as OSPF, offers the same prefix with a lower administrative distance, the RIP route stays in the RIP database but not in the routing table. Run `show ip rip database` to see what RIP learned, whether or not the router uses it:

```text
R2#sh ip rip database
10.0.1.0/24    auto-summary
10.0.1.0/24
    [4] via 10.1.0.1, 00:00:13, FastEthernet0/1
10.0.2.0/24    auto-summary
10.0.2.0/24
    [4] via 10.1.0.1, 00:00:13, FastEthernet0/1
10.0.3.0/24    auto-summary
10.0.3.0/24
    [3] via 10.1.0.1, 00:00:13, FastEthernet0/1
10.1.0.0/24    auto-summary
10.1.0.0/24    directly connected, FastEthernet0/1
10.1.1.0/24    auto-summary
10.1.1.0/24
    [1] via 10.1.0.1, 00:00:13, FastEthernet0/1
10.1.2.0/24    auto-summary
10.1.2.0/24
    [2] via 10.1.0.1, 00:00:13, FastEthernet0/1
10.1.3.0/24    is possibly down
10.1.3.0/24
    [2] via 10.1.0.1, 00:00:13, FastEthernet0/1    is possibly down
```

Each prefix has two lines. The first line is a summary entry for the prefix. The second line shows the details of the route:

- `[4]`: The metric in hops.
- `via 10.1.0.1`: The neighbor that advertised the route.
- `00:00:13`: The time since R2 last received an update for the route.
- `FastEthernet0/1`: The interface that received the update.

R2 learns every remote route from a single neighbor, 10.1.0.1, on Fa0/1. Subnet 10.1.0.0/24 shows `directly connected` because RIP advertises R2's own connected network on Fa0/1.

`is possibly down` means that RIP has marked 10.1.3.0/24 as unreachable and placed it in **holddown**. During holddown, RIP ignores updates for the route with a worse metric, which prevents the router from accepting bad information about a failed network while the topology converges.

### Stop RIP updates toward the default gateway

Run `passive-interface <interface>` under the RIP process on the interface that faces the default gateway. The router stops sending RIP updates out that interface, so the ISP doesn't learn your internal routes. RIP still advertises the interface's subnet to your internal routers if a `network` command matches it. In this example, R4 connects to the ISP on Fa1/1 (203.0.113.0/24).

```text
R4(config)#router rip
R4(config-router)#passive-interface f1/1
R4(config-router)#network 203.0.113.0
```

The `network 203.0.113.0` command enables RIP on Fa1/1 and adds 203.0.113.0/24 to R4's updates, so your internal routers learn a route to the ISP link. Without `passive-interface f1/1`, that same command would also make R4 send RIP updates out Fa1/1 to the ISP. The two commands work together: the subnet is advertised inside your network, but no updates leave toward the ISP. The order of the two commands doesn't matter.

A passive interface behaves differently in RIP than in EIGRP and OSPF:

- **RIP:** The interface stops sending updates but still receives and processes them. RIP has no hellos or neighbor adjacencies.
- **EIGRP and OSPF:** The interface stops sending hellos, so no neighbor forms and the routers exchange no routes.

You can also leave the interface's subnet out of every `network` command. RIP then doesn't run on the interface at all, so it doesn't send or receive updates there. RIP also doesn't advertise that subnet to your internal routers. Use `passive-interface` when you still want the subnet advertised.

If most interfaces should be passive, run `passive-interface default` to make every interface passive. Then run `no passive-interface <interface>` on each internal link that needs to exchange RIP updates.

### Advertise a default route with RIP

Run `default-information originate` under the RIP process on the router that connects to the ISP. That router advertises a default route to the other RIP routers, so they can reach the internet without a static default route on each one. In this example, R4 is the edge router and advertises the default route to the internal routers. RIP advertises the default route even if R4 has no default route of its own. R4 still needs one to forward that traffic to the ISP, such as `ip route 0.0.0.0 0.0.0.0 <isp-address>`.

```text
R4(config)#router rip
R4(config-router)#default-information originate
```

### Turn off debugging

Debugging uses CPU, and on a busy router the output can flood the console. Turn it off when you finish. In privileged EXEC mode, run `no debug ip rip` to turn off RIP debugging only, or run `undebug all` to turn off every active debug:

```text
R1#no debug ip rip
R1#undebug all
```

## OSPF

### Enable OSPF on a router

**Open Shortest Path First (OSPF)** is an open-standard link-state routing protocol. Two commands enable OSPF on R2 and add its interfaces to a single area:

- `router ospf 1` starts OSPF process 1 and enters router configuration mode. The **process ID** is locally significant, so it doesn't have to match on neighboring routers.
- `network 10.0.0.0 0.255.255.255 area 0` enables OSPF on every interface with an address that starts with 10, and places those interfaces in area 0. The second value is a **wildcard mask**, not a subnet mask: a 0 bit must match and a 1 bit can be anything. **Area 0** is the backbone area.

```text
R2(config)#router ospf 1
R2(config-router)#network 10.0.0.0 0.255.255.255 area 0
```

### View the OSPF link-state database

Each OSPF router stores the **link-state advertisements (LSAs)** it learns in its **link-state database (LSDB)**, then runs the shortest path first (SPF) algorithm on that database to build its routes. Every router in an area holds the same LSDB, so you can check from any router which routers and segments OSPF knows about. In privileged EXEC mode, run `show ip ospf database`:

```text
R1#show ip ospf database
            OSPF Router with ID (10.0.3.1) (Process ID 1)

                Router Link States (Area 0)

Link ID         ADV Router      Age         Seq#       Checksum Link count
10.1.1.2        10.1.1.2        419         0x80000004 0x00529f 2
10.1.3.2        10.1.3.2        394         0x80000004 0x006e65 2
203.0.113.1     203.0.113.1     394         0x80000005 0x00df85 3
10.0.3.1        10.0.3.1        223         0x80000007 0x00557f 3
10.1.0.2        10.1.0.2        223         0x80000005 0x00cb51 1

                Net Link States (Area 0)
Link ID         ADV Router      Age         Seq#       Checksum
10.1.0.2        10.1.0.2        480         0x80000001 0x00c21f
10.0.3.1        10.0.3.1        426         0x80000002 0x0011fb
10.1.1.1        203.0.113.1     419         0x80000001 0x005e53
10.1.3.1        203.0.113.1     394         0x80000002 0x00347a
```

The heading shows that R1's **router ID** is 10.0.3.1 and that it runs OSPF process 1. The output has two sections:

- **Router Link States** are **Type 1 LSAs**. Each router in the area originates one Type 1 LSA that describes its own links. This area has five routers.
- **Net Link States** are **Type 2 LSAs**. The **designated router (DR)** on each multiaccess segment, such as an Ethernet LAN, originates one Type 2 LSA for that segment. This area has four segments with a DR. Router 203.0.113.1 is the DR on two of them.

The columns describe each LSA:

- **Link ID:** For a Type 1 LSA, the router ID of the router. For a Type 2 LSA, the DR's interface IP address on that segment.
- **ADV Router:** The router ID of the router that originated the LSA.
- **Age:** Seconds since the LSA was originated or last refreshed. OSPF refreshes each LSA every 30 minutes and removes an LSA that reaches 3600 seconds.
- **Seq#:** The LSA's version number. It starts at 0x80000001 and increases each time the originating router sends a new version, so routers can tell which copy is newer.
- **Checksum:** Detects corruption in the LSA contents.
- **Link count:** The number of links that the router describes in its Type 1 LSA.

### Set the OSPF reference bandwidth

OSPF calculates each interface's cost from the **reference bandwidth** divided by the interface bandwidth. The default reference bandwidth is 100 Mbps, so every interface of 100 Mbps or faster gets a cost of 1. FastEthernet, GigabitEthernet, and 10 Gigabit Ethernet links all look the same to OSPF, so it can't prefer a faster path. Run `auto-cost reference-bandwidth <mbps>` under the OSPF process to raise the reference bandwidth above your fastest link speed. This example sets it to 100000 Mbps (100 Gbps):

```text
R1(config)#router ospf 1
R1(config-router)#auto-cost reference-bandwidth 100000
% OSPF: Reference bandwidth is changed.
        Please ensure reference bandwidth is consistent across all routers.
```

The warning tells you to set the same reference bandwidth on every OSPF router. Each router calculates the cost of its own interfaces, and SPF adds those costs along the path. If routers use different reference bandwidths, their costs aren't comparable, and OSPF can choose a slower path.

To find the cost of a link, divide the reference bandwidth by the interface bandwidth, both in Mbps. IOS drops any fraction, and the lowest possible cost is 1. With a reference bandwidth of 100000 Mbps:

| Link | Bandwidth (Mbps) | Calculation | Cost |
| --- | --- | --- | --- |
| FastEthernet | 100 | 100000 / 100 | 1000 |
| GigabitEthernet | 1000 | 100000 / 1000 | 100 |
| 10 Gigabit Ethernet | 10000 | 100000 / 10000 | 10 |
| 100 Gigabit Ethernet | 100000 | 100000 / 100000 | 1 |

Each FastEthernet link now costs 1000, ten times the cost of a GigabitEthernet link. A path of up to nine GigabitEthernet links costs less than one FastEthernet link, so OSPF sends traffic over the faster links. The interface bandwidth comes from the `BW` value in `show interfaces`, which you can change with the `bandwidth` command. To check the cost OSPF uses, run `show ip ospf interface brief` in privileged EXEC mode and read the **Cost** column.

```text
R1#sh ip ospf int brief
Interface     PID   Area                     IP Address/Mask          Cost  State  Nbrs F/C
Fa0/0           1   0                         10.0.0.1/255.255.255.0   1000    DR  0/0
Fa0/1           1   0                         10.0.1.1/255.255.255.0   1000    DR  0/0
Fa1/0           1   0                         10.0.2.1/255.255.255.0   1000    DR  0/0
Fa1/1           1   0                         10.0.3.1/255.255.255.0   1000    DR  0/0
Lo0             1   0                    192.168.0.1/255.255.255.255   12    WAIT  0/0
```

Each FastEthernet interface has a cost of 1000, which matches the table. Lo0 has a cost of 12. IOS gives a loopback interface a bandwidth of 8,000,000 Kbps (8000 Mbps), and 100000 / 8000 is 12.5. IOS drops the fraction, so the cost is 12.

Two columns in this output are Packet Tracer display quirks. The **Nbrs F/C** column shows `0/0` on every interface, but `show ip ospf neighbor` confirms full adjacencies on Fa0/0 and Fa1/1. On real IOS, those rows show `1/1`. The **State** column shows `WAIT` for Lo0, but real IOS shows `LOOP` for a loopback interface.

To confirm the neighbors and the cost of a single interface, run `show ip ospf neighbor` and `show ip ospf interface <interface>`:

```text
R1#sh ip ospf neighbor


Neighbor ID     Pri   State           Dead Time   Address         Interface
192.168.0.2       1   FULL/BDR        00:00:36    10.0.0.2        FastEthernet0/0
192.168.0.5       1   FULL/BDR        00:00:35    10.0.3.2        FastEthernet1/1
R1#sh ip ospf int f0/0

FastEthernet0/0 is up, line protocol is up
  Internet address is 10.0.0.1/24, Area 0
  Process ID 1, Router ID 192.168.0.1, Network Type BROADCAST, Cost: 1000
...
```

R1 has a full adjacency with 192.168.0.2 on Fa0/0 and with 192.168.0.5 on Fa1/1. Each neighbor is the BDR on its link, so R1 is the DR. The `show ip ospf interface` output confirms that Fa0/0 has a cost of 1000.

### Find the DR and BDR on a segment

OSPF elects a **designated router (DR)** and a **backup designated router (BDR)** on each broadcast segment, such as an Ethernet LAN. To find them, run two commands on any router on the segment. `show ip ospf neighbor` shows the role of each neighbor, and `show ip ospf interface <interface>` shows the local router's role along with the DR and BDR. You need both because the neighbor table doesn't list the local router.

```text
R6#sh ip ospf neighbor


Neighbor ID     Pri   State           Dead Time   Address         Interface
192.168.0.7       1   FULL/BDR        00:00:38    172.16.0.7      FastEthernet0/0
192.168.0.8       1   FULL/DROTHER    00:00:32    172.16.0.8      FastEthernet0/0
192.168.0.9       1   FULL/DROTHER    00:00:36    172.16.0.9      FastEthernet0/0
R6#sh ip ospf int f0/0

FastEthernet0/0 is up, line protocol is up
  Internet address is 172.16.0.6/24, Area 0
  Process ID 1, Router ID 192.168.0.6, Network Type BROADCAST, Cost: 1000
  Transmit Delay is 1 sec, State DR, Priority 1
  Designated Router (ID) 192.168.0.6, Interface address 172.16.0.6
  Backup Designated Router (ID) 192.168.0.7, Interface address 172.16.0.7
...
```

Read the output this way:

- **State column:** the text after the slash is the neighbor's role on the segment. 192.168.0.7 is the BDR. 192.168.0.8 and 192.168.0.9 are **DROTHER** routers, which are neither the DR nor the BDR.
- **State DR:** R6 is the DR on Fa0/0.
- **Designated Router and Backup Designated Router lines:** these lines name the DR (192.168.0.6) and the BDR (192.168.0.7) by router ID and interface address. They confirm the neighbor table.
- **FULL:** R6 has a full adjacency with every neighbor because it's the DR. DROTHER routers form full adjacencies only with the DR and BDR. Two DROTHER routers stay in the `2WAY` state with each other.

The election picks the highest interface priority, then the highest router ID. Every router here has priority 1, so 192.168.0.9 has the highest router ID but isn't the DR. The election is non-preemptive: a DR keeps its role until it fails or its OSPF process restarts, even if a better router joins the segment later. R6 most likely became the DR because it came up on the segment first.

After a new election on the same segment, the same commands on R6 show different roles:

```text
R6#sh ip ospf neighbor


Neighbor ID     Pri   State           Dead Time   Address         Interface
192.168.0.7       1   2WAY/DROTHER    00:00:37    172.16.0.7      FastEthernet0/0
192.168.0.8       1   FULL/BDR        00:00:31    172.16.0.8      FastEthernet0/0
192.168.0.9       1   FULL/DR         00:00:35    172.16.0.9      FastEthernet0/0
R6#show ip ospf int f0/0

FastEthernet0/0 is up, line protocol is up
  Internet address is 172.16.0.6/24, Area 0
  Process ID 1, Router ID 192.168.0.6, Network Type BROADCAST, Cost: 1000
  Transmit Delay is 1 sec, State DROTHER, Priority 1
  Designated Router (ID) 192.168.0.9, Interface address 172.16.0.9
  Backup Designated Router (ID) 192.168.0.8, Interface address 172.16.0.8
```

- **DR and BDR:** 192.168.0.9 is the DR and 192.168.0.8 is the BDR. Every router has priority 1, so the two highest router IDs won.
- **State DROTHER:** R6 is now a DROTHER on Fa0/0.
- **FULL and 2WAY:** R6 has a full adjacency with the DR and the BDR. With 192.168.0.7, the other DROTHER, R6 stays in the `2WAY` state.

### Make a router the DR with OSPF priority

The DR election picks the router with the highest interface priority first and uses the router ID only to break a tie. To make a router the DR, run `ip ospf priority <0-255>` on its interface to that segment and set a value higher than every other router on it. The default priority is 1, and a priority of 0 means the router never becomes the DR or BDR. The election is non-preemptive, so a new priority doesn't take effect until the next election. Run `clear ip ospf process` in privileged EXEC mode to restart OSPF and force a new election. This command resets every OSPF adjacency on the router, not only the adjacencies on that segment.

This example sets R6's priority on Fa0/0 to 100 and restarts OSPF:

```text
R6(config)#int f0/0
R6(config-if)#ip ospf priority 100
R6(config-if)#end
R6#
%SYS-5-CONFIG_I: Configured from console by console

R6#clear ip ospf process
```

To verify, run `show ip ospf neighbor` and `show ip ospf interface <interface>`:

```text
R6#sh ip ospf neighbor


Neighbor ID     Pri   State           Dead Time   Address         Interface
192.168.0.7       1   FULL/DROTHER    00:00:34    172.16.0.7      FastEthernet0/0
192.168.0.8       1   FULL/BDR        00:00:38    172.16.0.8      FastEthernet0/0
192.168.0.9       1   FULL/DROTHER    00:00:32    172.16.0.9      FastEthernet0/0
R6#sh ip ospf int f0/0

FastEthernet0/0 is up, line protocol is up
  Internet address is 172.16.0.6/24, Area 0
  Process ID 1, Router ID 192.168.0.6, Network Type BROADCAST, Cost: 1000
  Transmit Delay is 1 sec, State DR, Priority 100
  Designated Router (ID) 192.168.0.6, Interface address 172.16.0.6
  Backup Designated Router (ID) 192.168.0.8, Interface address 172.16.0.8
```

- **State DR, Priority 100:** R6 is now the DR on Fa0/0, with priority 100.
- **Designated Router line:** the DR is 192.168.0.6, which is R6.
- **Pri column:** every neighbor still has priority 1, so R6 has the highest priority on the segment.
- **FULL/DROTHER:** 192.168.0.9 was the DR before the change and is now a DROTHER. 192.168.0.8 is still the BDR.
- **FULL:** R6 has a full adjacency with every neighbor because it's the DR.

To return the interface to the default priority of 1, run `no ip ospf priority` in interface configuration mode.

### Set the OSPF router ID

The **router ID** identifies a router in the OSPF domain, and OSPF uses it to break DR and BDR election ties. To set it manually, run `router-id <id>` under the OSPF process. The ID is written as an IPv4 address, but it doesn't have to be an address configured on the router. Run `show ip protocols` before and after the change to check the **Router ID** line.

```text
R6(config-router)#do sh ip protocols

Routing Protocol is "ospf 1"
  Outgoing update filter list for all interfaces is not set 
  Incoming update filter list for all interfaces is not set 
  Router ID 192.168.0.6
  Number of areas in this router is 1. 1 normal 0 stub 0 nssa
  Maximum path: 4
  Routing for Networks:
    192.168.0.0 0.0.0.255 area 0
    172.16.0.0 0.0.0.255 area 0
  Routing Information Sources:  
    Gateway         Distance      Last Update 
    192.168.0.6          110      00:26:06
    192.168.0.7          110      00:26:08
    192.168.0.8          110      00:26:07
    192.168.0.9          110      00:26:08
  Distance: (default is 110)

R6(config-router)#router-id 1.1.1.1
R6(config-router)#Reload or use "clear ip ospf process" command, for this to take effect
```

R6 starts with router ID 192.168.0.6. IOS accepts the new ID but doesn't use it yet. The new router ID takes effect only after you reload the router or run `clear ip ospf process` in privileged EXEC mode. After the restart, `show ip protocols` shows the new ID:

```text
R6#sh ip protocols

Routing Protocol is "ospf 1"
  Outgoing update filter list for all interfaces is not set 
  Incoming update filter list for all interfaces is not set 
  Router ID 1.1.1.1
  Number of areas in this router is 1. 1 normal 0 stub 0 nssa
  Maximum path: 4
  Routing for Networks:
    192.168.0.0 0.0.0.255 area 0
    172.16.0.0 0.0.0.255 area 0
  Routing Information Sources:  
    Gateway         Distance      Last Update 
    1.1.1.1              110      00:00:39
    192.168.0.6          110      00:27:22
    192.168.0.7          110      00:00:39
    192.168.0.8          110      00:00:33
    192.168.0.9          110      00:00:39
  Distance: (default is 110)
```

- **Router ID 1.1.1.1:** R6 now uses the new router ID.
- **Routing Information Sources:** 1.1.1.1 appears as a new source. The 192.168.0.6 entry still has its old timer (00:27:22) because R6 stopped sending updates under its old ID. The old entry stays in the link-state database until it ages out.

**Warning: Don't change the router ID on a production router unless you plan for an outage.** The change requires `clear ip ospf process` or a reload, which drops every OSPF adjacency on the router. Traffic through the router stops until the adjacencies come back up and OSPF reconverges. Set the router ID when you first configure OSPF, or change it during a maintenance window.

### Load-balance OSPF routes with interface cost

OSPF installs every path to a destination that ties for the lowest total cost, and load-balances traffic across them. To make two paths tie, run `ip ospf cost <cost>` in interface configuration mode. This command sets the interface's cost directly and overrides the cost that OSPF calculates from the reference bandwidth. OSPF applies an interface's cost to traffic that leaves through it, so the cost changes only the routes that use that interface as an exit.

In this example, R1 reaches 10.1.2.0/24 on R4 over two paths: through R5 out Fa1/1, or through R2 and R3 out Fa0/0. Every link starts with a cost of 1000. Before the change, R1 installs only the path through R5:

```text
R1#sh ip route
...
O       10.1.2.0/24 [110/3000] via 10.0.3.2, 00:02:23, FastEthernet1/1
...
```

Raise the cost to 1500 on both ends of the R1-R5 link and the R5-R4 link. Set R1's Fa1/1, R4's Fa1/0, and both of R5's interfaces:

```text
R1(config)#int f1/1
R1(config-if)#ip ospf cost 1500
```

```text
R4(config)#int f1/0
R4(config-if)#ip ospf cost 1500
```

```text
R5(config)#int f0/0
R5(config-if)#ip ospf cost 1500
R5(config-if)#int f1/1
R5(config-if)#ip ospf cost 1500
```

The route to 10.1.2.0/24 now has two entries with the same cost of 4000, one through each neighbor:

```text
R1#sh ip route
...
O       10.1.2.0/24 [110/4000] via 10.0.3.2, 00:00:34, FastEthernet1/1
                    [110/4000] via 10.0.0.2, 00:00:34, FastEthernet0/0
...
```

The total cost of each path is the sum of the outgoing interface costs along the way:

| Path | Before | After |
| --- | --- | --- |
| Through R5 | R1 Fa1/1 (1000) + R5 to R4 (1000) + R4 to 10.1.2.0 (1000) = **3000** | R1 Fa1/1 (1500) + R5 to R4 (1500) + R4 to 10.1.2.0 (1000) = **4000** |
| Through R2 and R3 | R1 Fa0/0 (1000) + R2 to R3 (1000) + R3 to R4 (1000) + R4 to 10.1.2.0 (1000) = **4000** | Unchanged = **4000** |

Before the change, the path through R5 costs 3000 and wins. After the change, both paths cost 4000, so R1 installs both and splits traffic between Fa0/0 and Fa1/1. R1's Fa1/1 cost changes only R1's outbound cost. R5's interface toward R4 adds the other 500 that brings the path through R5 to 4000. Setting the cost on both ends of each link also gives traffic in the other direction the same costs, so R4 load-balances its traffic back to R1 the same way.

### Stop OSPF hellos toward the default gateway

Run `passive-interface <interface>` under the OSPF process on the interface that faces the internet. OSPF stops sending hellos out that interface, so it never forms an adjacency with the ISP router and never sends it your internal routes. OSPF still advertises the interface's subnet to your internal routers if a `network` command matches it. In this example, R4 connects to the internet on Fa1/1 (203.0.113.0/24). The `network` command adds that subnet to area 0, so the internal routers learn a route to the ISP link.

```text
R4(config)#router ospf 1
R4(config-router)#passive-interface f1/1
R4(config-router)#network 203.0.113.0 0.0.0.255 area 0
```

The order of the two commands doesn't matter. Without `passive-interface f1/1`, the `network` command would also make R4 send hellos out Fa1/1 to the ISP.

### Advertise a default route with OSPF

To give every OSPF router internet access, configure a default route on the router that connects to the ISP and advertise it into OSPF. First, add a static default route that points to the ISP. Then run `default-information originate` under the OSPF process. In this example, R4 sends internet traffic to the ISP router at 203.0.113.2:

```text
R4(config)#ip route 0.0.0.0 0.0.0.0 203.0.113.2
R4(config)#router ospf 1
R4(config-router)#default-information originate
```

A static route isn't part of OSPF, so OSPF doesn't advertise R4's default route on its own. The `default-information originate` command tells OSPF to advertise a default route (0.0.0.0/0) to its neighbors. R4 sends the route as an external route in a **Type 5 LSA**, which every router in the OSPF domain receives. Because R4 injects a route from outside OSPF, R4 becomes an **autonomous system boundary router (ASBR)**. By default, R4 advertises the route as external type 2 (E2) with a metric of 1, and only while R4 has a default route in its own routing table.

R4 now advertises a default route to every router in the OSPF domain, so all OSPF routers have internet access. Each internal router learns the route as `O*E2 0.0.0.0/0` and forwards internet traffic toward R4. R4 then sends that traffic to 203.0.113.2.

Run `sh ip route` on an internal router to verify. On R1, the gateway of last resort is now set:

```text
R1#sh ip route
...
Gateway of last resort is 10.0.3.2 to network 0.0.0.0
...
O    203.0.113.0/24 [110/4000] via 10.0.3.2, 00:00:32, FastEthernet1/1
                    [110/4000] via 10.0.0.2, 00:00:32, FastEthernet0/0
O*E2 0.0.0.0/0 [110/1] via 10.0.3.2, 00:00:32, FastEthernet1/1
               [110/1] via 10.0.0.2, 00:00:32, FastEthernet0/0
```

The output shows the following:

- `O*E2`: `O` means OSPF, `*` marks the candidate default route, and `E2` means OSPF external type 2. The route is external because R4 injected it from a static route, not from an OSPF network.
- `[110/1]`: OSPF's administrative distance is 110. An E2 route keeps the metric that the originating router assigned, which is 1 by default, and OSPF doesn't add the internal cost to reach R4.
- Two next hops: Both paths to R4 cost 3000, through R5 (1500 + 1500) and through R2 and R3 (1000 + 1000 + 1000). R1 installs both and load-balances internet traffic across Fa1/1 and Fa0/0.
- `203.0.113.0/24`: The ISP link's subnet, which R4 advertises because of the `network` command in the previous workflow. It costs 4000 through either path: 3000 to reach R4 plus R4's Fa1/1 cost of 1000.

If the `O*E2` route doesn't appear, check `show ip route static` on R4. R4 installs its static default route only if it can reach the next hop. If R4's ISP-facing interface has no IP address, R4 has no default route and OSPF has nothing to advertise.

Unlike RIP, OSPF advertises the default route only while R4 has a default route in its own routing table. If R4 loses its static default route, OSPF stops advertising it. To advertise the default route even when R4 has none, run `default-information originate always`.

### Enable OSPF on Layer 3 switches

A Layer 3 switch runs OSPF the same way a router does, but you must turn on routing first. Run `ip routing` in global configuration mode, then configure OSPF. This example enables OSPF on the three switches from the Layer 3 EtherChannel workflow. One `network` statement with the wildcard mask `0.0.0.255` matches every address from 192.168.0.0 to 192.168.0.255, so it covers all three port channel subnets:

```text
Switch1(config)#ip routing
Switch1(config)#router ospf 1
Switch1(config-router)#network 192.168.0.0 0.0.0.255 area 0
```

```text
Switch2(config)#ip routing
Switch2(config)#router ospf 1
Switch2(config-router)#network 192.168.0.0 0.0.0.255 area 0
```

```text
Switch3(config)#ip routing
Switch3(config)#router ospf 1
Switch3(config-router)#network 192.168.0.0 0.0.0.255 area 0
```

To verify, run `show ip ospf neighbor` on each switch. Every neighbor is in the `FULL` state:

```text
Switch1#sh ip ospf neighbor


Neighbor ID     Pri   State           Dead Time   Address         Interface
192.168.0.9       1   FULL/DR         00:00:37    192.168.0.2     Port-channel1
192.168.0.10      1   FULL/BDR        00:00:33    192.168.0.6     Port-channel2
```

```text
Switch2#sh ip ospf neighbor


Neighbor ID     Pri   State           Dead Time   Address         Interface
192.168.0.5       1   FULL/BDR        00:00:33    192.168.0.1     Port-channel1
192.168.0.10      1   FULL/DR         00:00:35    192.168.0.10    Port-channel3
```

```text
Switch3#sh ip ospf neighbor


Neighbor ID     Pri   State           Dead Time   Address         Interface
192.168.0.9       1   FULL/BDR        00:00:31    192.168.0.9     Port-channel3
192.168.0.5       1   FULL/DR         00:00:35    192.168.0.5     Port-channel2
```

These switches have no loopback interfaces, so each one uses its highest interface IP address as its router ID. Switch1 is 192.168.0.5, Switch2 is 192.168.0.9, and Switch3 is 192.168.0.10. Each port channel is an Ethernet link, so OSPF elects a DR and BDR on it, even though only two switches share the link.

### Remove OSPF from a router

To stop running OSPF on a router, add `no` before the command that started the process. The process ID must match the one you configured. Removing the process also deletes every command under it, such as its `network` statements. The router drops its OSPF neighbor adjacencies and removes its OSPF-learned routes from the routing table:

```text
R3(config)#no router ospf 1
```

## EIGRP

### Configure EIGRP and verify its routes

**Enhanced Interior Gateway Routing Protocol (EIGRP)** is a Cisco-developed distance vector routing protocol. Unlike RIP, which counts hops, EIGRP calculates a metric from the bandwidth and delay along the path, so it prefers faster links. Three commands enable EIGRP on R1:

- `router eigrp 100` starts EIGRP and enters router configuration mode. The number is the **autonomous system (AS) number**. Unlike an OSPF process ID, the AS number must match on every router that forms an EIGRP neighbor relationship.
- `no auto-summary` turns off automatic summarization at classful network boundaries, so EIGRP advertises each subnet with its own mask.
- `network 10.0.0.0 0.255.255.255` enables EIGRP on every interface with an address that starts with 10. The second value is a wildcard mask.

```text
R1(config)#router eigrp 100
R1(config-router)#no auto-summary
R1(config-router)#network 10.0.0.0 0.255.255.255
```

After the neighbors exchange routes, run `show ip route` in privileged EXEC mode to see the EIGRP routes:

```text
R1#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 12 subnets, 2 masks
C       10.0.0.0/24 is directly connected, FastEthernet0/0
L       10.0.0.1/32 is directly connected, FastEthernet0/0
C       10.0.1.0/24 is directly connected, FastEthernet0/1
L       10.0.1.1/32 is directly connected, FastEthernet0/1
C       10.0.2.0/24 is directly connected, FastEthernet1/0
L       10.0.2.1/32 is directly connected, FastEthernet1/0
C       10.0.3.0/24 is directly connected, FastEthernet1/1
L       10.0.3.1/32 is directly connected, FastEthernet1/1
D       10.1.0.0/24 [90/30720] via 10.0.0.2, 00:01:38, FastEthernet0/0
D       10.1.1.0/24 [90/33280] via 10.0.0.2, 00:01:07, FastEthernet0/0
D       10.1.2.0/24 [90/35840] via 10.0.0.2, 00:00:41, FastEthernet0/0
D       10.1.3.0/24 [90/289280] via 10.0.0.2, 00:00:41, FastEthernet0/0
```

- `D`: The route came from EIGRP.
- `[90/30720]`: 90 is the administrative distance for internal EIGRP routes, and 30720 is the EIGRP metric. EIGRP's AD is lower than RIP's 120 and OSPF's 110, so the router prefers an EIGRP route when more than one of these protocols offers the same prefix.
- `via 10.0.0.2`: The next-hop neighbor. R1 learns all four remote subnets through the same neighbor on Fa0/0.

The metric to 10.1.3.0/24 is 289280, far higher than the other routes. The path to that subnet includes a link with lower bandwidth or higher delay than the other paths.

### View EIGRP neighbors

Run `show ip eigrp neighbors` to list the routers that formed an EIGRP adjacency with this router. Use it to confirm that EIGRP is running between two routers before you check for missing routes. In this example, R1 has two neighbors: 10.0.0.2 on Fa0/0 and 10.0.3.2 on Fa1/1. These are the same next hops that appear in R1's EIGRP routes.

```text
R1#show ip eigrp neighbors
IP-EIGRP neighbors for process 100
H   Address         Interface      Hold Uptime    SRTT   RTO   Q   Seq
                                   (sec)          (ms)        Cnt  Num
0   10.0.0.2        Fa0/0          14   00:34:36  40     1000  0   75
1   10.0.3.2        Fa1/1          13   00:34:06  40     1000  0   29
```

The columns show the following:

- **H:** The handle, which numbers neighbors in the order the router learned them, starting at 0.
- **Address:** The neighbor's IP address on the shared link.
- **Interface:** The local interface that connects to the neighbor.
- **Hold:** The seconds left before R1 declares the neighbor down. Each hello from the neighbor resets the timer.
- **Uptime:** How long the adjacency has been up.
- **SRTT:** The smooth round-trip time, in milliseconds. It's the average time the neighbor takes to acknowledge a reliable EIGRP packet.
- **RTO:** The retransmission timeout, in milliseconds. R1 waits this long for an acknowledgment before it resends a reliable packet.
- **Q Cnt:** The number of EIGRP packets waiting to be sent to the neighbor. A value that stays above 0 points to a problem on the link.
- **Seq Num:** The sequence number of the last reliable packet that R1 received from the neighbor.

### Advertise a loopback interface with EIGRP

To advertise a loopback address to EIGRP neighbors, add a `network` command that matches it under the existing EIGRP process. The wildcard mask `0.0.0.255` matches every address from 192.168.0.0 to 192.168.0.255, which includes R1's loopback address, 192.168.0.1.

```text
R1(config)#router eigrp 100
R1(config-router)#network 192.168.0.0 0.0.0.255
```

Run `sh ip route` to verify the loopback routes:

```text
R1#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
E1 - OSPF external type 1, E2 - OSPF external type 2
i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
ia - IS-IS inter area, * - candidate default, U - per-user static route
o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
+ - replicated route, % - next hop override
Gateway of last resort is not set
10.0.0.0/8 is variably subnetted, 13 subnets, 3 masks
C 10.0.0.0/24 is directly connected, FastEthernet0/0
L 10.0.0.1/32 is directly connected, FastEthernet0/0
C 10.0.1.0/24 is directly connected, FastEthernet0/1
L 10.0.1.1/32 is directly connected, FastEthernet0/1
C 10.0.2.0/24 is directly connected, FastEthernet1/0
L 10.0.2.1/32 is directly connected, FastEthernet1/0
C 10.0.3.0/24 is directly connected, FastEthernet1/1
L 10.0.3.1/32 is directly connected, FastEthernet1/1
S 10.1.0.0/16 [95/0] via 10.0.3.2
D 10.1.0.0/24 [90/30720] via 10.0.0.2, 00:04:53, FastEthernet0/0
D 10.1.1.0/24 [90/33280] via 10.0.0.2, 00:04:53, FastEthernet0/0
D 10.1.2.0/24 [90/35840] via 10.0.0.2, 00:04:53, FastEthernet0/0
D 10.1.3.0/24 [90/261120] via 10.0.3.2, 00:04:24, FastEthernet1/1
192.168.0.0/32 is subnetted, 5 subnets
C 192.168.0.1/32 is directly connected, Loopback0
D 192.168.0.2/32 [90/156160] via 10.0.0.2, 00:00:26, FastEthernet0/0
D 192.168.0.3/32 [90/158720] via 10.0.0.2, 00:00:23, FastEthernet0/0
D 192.168.0.4/32 [90/161280] via 10.0.0.2, 00:00:20, FastEthernet0/0
D 192.168.0.5/32 [90/386560] via 10.0.3.2, 00:00:17, FastEthernet1/1
```

The 192.168.0.0/32 heading now lists 5 subnets. R1's own loopback stays a connected (`C`) route. The other four /32 routes are EIGRP (`D`) routes to the loopbacks on the other routers, which means those routers also advertise their loopbacks into EIGRP. R1 sends traffic for 192.168.0.2, 192.168.0.3, and 192.168.0.4 to 10.0.0.2 out Fa0/0. It sends traffic for 192.168.0.5 to 10.0.3.2 out Fa1/1. The loopback routes have higher metrics than the /24 routes because a loopback interface has a default delay of 5000 microseconds, and EIGRP adds that delay to the path's total delay.

### Make an interface passive in EIGRP

Run `passive-interface <interface>` under the EIGRP process to stop EIGRP from sending hellos on an interface. A **passive interface** can't form an EIGRP adjacency, but EIGRP still advertises the interface's subnet if a `network` command matches it. Use it on interfaces where no EIGRP neighbors should exist, such as a loopback.

```text
R1(config)#router eigrp 100
R1(config-router)#passive-interface loopback0
R1(config-router)#passive-interface f1/1
%DUAL-5-NBRCHANGE: IP-EIGRP 100: Neighbor 10.0.3.2 (FastEthernet1/1) is down: holding time expired
```

R1 stops exchanging hellos on Fa1/1, so its adjacency with 10.0.3.2 goes down when the hold timer expires.

### Advertise internal networks only with EIGRP

EIGRP runs only on interfaces that a `network` command matches. An interface that no `network` command matches sends no hellos and forms no adjacency, and EIGRP doesn't advertise its subnet. To keep the ISP link out of EIGRP, write `network` commands that match every internal interface but not the ISP-facing one. In this example, R4's internal links are in 10.0.0.0/8 and its loopback is in 192.168.0.0/24. Its ISP link is on Fa1/1 (203.0.113.0/24), which neither wildcard matches.

```text
R4(config)#router eigrp 100
R4(config-router)#network 10.0.0.0 0.255.255.255
R4(config-router)#network 192.168.0.0 0.0.0.255
```

Choose the `network` commands that match what you want to advertise:

| Goal | Configuration |
| --- | --- |
| Advertise internal networks only and leave the ISP link out of EIGRP | Match only internal ranges, as in the example. |
| Also advertise the ISP link's subnet to internal routers, without sending hellos to the ISP | Add `network 203.0.113.0 0.0.0.255` and `passive-interface f1/1`. |
| Match every interface with `network 0.0.0.0 255.255.255.255` | Add `passive-interface f1/1` so EIGRP doesn't send hellos to the ISP. |

To verify, run these commands in privileged EXEC mode:

- `show ip eigrp interfaces`: Lists the interfaces that EIGRP runs on. The ISP-facing interface shouldn't appear. Passive interfaces don't appear in this list either.
- `show ip protocols`: Lists the networks EIGRP routes for and any passive interfaces.
- `show ip route eigrp` on an internal router: Lists the EIGRP (`D`) routes. Every internal subnet should appear. 203.0.113.0/24 appears only if you advertise the ISP link's subnet.

Internal routers still need a route to the internet. EIGRP has no `default-information originate` command like RIP. Instead, configure a static default route on the edge router and run `redistribute static` under the EIGRP process. Internal routers learn the default route as an external EIGRP route (`D*EX`).

```text
R4(config)#ip route 0.0.0.0 0.0.0.0 <isp-address>
R4(config)#router eigrp 100
R4(config-router)#redistribute static
```

### Remove RIP and EIGRP from a router

To remove a routing protocol, add `no` before the command that started it. RIP runs a single process with no number, so `no router rip` is enough. EIGRP needs the AS number you configured. Each command deletes the protocol's configuration, including its `network` statements, and removes the routes the router learned from that protocol:

```text
R5(config)#no router rip
R5(config)#no router eigrp 100
```

## IPv6

### Assign IPv6 addresses to router interfaces

To assign an IPv6 address to an interface, enter interface configuration mode and run `ipv6 address <address>/<prefix-length>`. IPv6 uses a prefix length instead of a subnet mask. This lab assigns /64 prefixes from the `2001:db8::/32` documentation prefix:

| Router | Interface | Address | Prefix |
| --- | --- | --- | --- |
| R1 | F0/1 | 2001:db8::1/64 | 2001:db8:0:0::/64 |
| R1 | F0/0 | 2001:db8:0:1::1/64 | 2001:db8:0:1::/64 |
| R2 | F0/0 | 2001:db8:0:1::2/64 | 2001:db8:0:1::/64 |
| R2 | F0/1 | 2001:db8:0:2::2/64 | 2001:db8:0:2::/64 |
| R3 | F0/0 | 2001:db8:0:2::1/64 | 2001:db8:0:2::/64 |
| R3 | F0/1 | 2001:db8:0:3::1/64 | 2001:db8:0:3::/64 |

`2001:db8::1` is the compressed form of `2001:db8:0:0::1`. The double colon (`::`) replaces one run of consecutive all-zero groups, so R1's F0/1 address is in the `2001:db8:0:0::/64` prefix.

Configure R1. Run `no shut` on each interface because router interfaces are shut down by default:

```text
R1(config)#int f0/1
R1(config-if)#ipv6 add 2001:db8::1/64
R1(config-if)#no shut
R1(config-if)#exit
R1(config)#int f0/0
R1(config-if)#ipv6 add 2001:db8:0:1::1/64
R1(config-if)#no shut
```

Configure R2:

```text
R2(config)#int f0/0
R2(config-if)#ipv6 address 2001:db8:0:1::2/64
R2(config-if)#no shut
R2(config-if)#exit
R2(config)#int f0/1
R2(config-if)#ipv6 address 2001:db8:0:2::2/64
R2(config-if)#no shut
```

Configure R3:

```text
R3(config)#int f0/0
R3(config-if)#ipv6 add 2001:db8:0:2::1/64
R3(config-if)#no shut
R3(config-if)#exit
R3(config)#int f0/1
R3(config-if)#ipv6 add 2001:db8:0:3::1/64
R3(config-if)#no shut
```

When you assign a global unicast address, IOS also generates a **link-local address** in `FE80::/10` on that interface. To see both addresses, run `show ipv6 interface brief`:

```text
R1#sh ipv6 int brief
FastEthernet0/0            [up/up]
    FE80::20D:BDFF:FE2D:27D4
    2001:DB8:0:1::1
FastEthernet0/1            [up/up]
    FE80::2D0:97FF:FE64:3118
    2001:DB8::1
FastEthernet1/0            [administratively down/down]
    unassigned
FastEthernet1/1            [administratively down/down]
    unassigned
Vlan1                      [administratively down/down]
    unassigned
```

Each configured interface lists its link-local address first, then its global unicast address. Both interfaces show `[up/up]` because you ran `no shut`. Interfaces without IPv6 addresses show `unassigned`.

IOS builds the link-local interface ID with modified EUI-64. For F0/0, `20D:BDFF:FE2D:27D4` comes from MAC address `000D.BD2D.27D4`. IOS inserted `FFFE` in the middle and flipped the U/L bit, which changed the first byte from `00` to `02`.

### Generate the interface ID with EUI-64

Add `eui-64` to the `ipv6 address` command, and IOS builds the 64-bit interface ID from the interface MAC address. You enter only the /64 prefix. IOS creates the **modified EUI-64** interface ID in three steps:

1. Split the 48-bit MAC address in half.
2. Insert `FFFE` between the halves.
3. Flip the seventh bit of the first byte, the universal/local (U/L) bit.

In this lab, PC1 and PC2 are routers that act as hosts. PC1 gets an address in R1's `2001:db8:0:0::/64` prefix:

```text
PC1(config)#int f0/0
PC1(config-if)#ipv6 address 2001:db8::/64 eui-64
PC1(config-if)#no shut
```

PC2 gets an address in R3's `2001:db8:0:3::/64` prefix:

```text
PC2(config)#int f0/0
PC2(config-if)#ipv6 add 2001:db8:0:3::/64 eui-64
PC2(config-if)#no shut
```

To see the address that IOS generated, run `show ipv6 interface brief`.

### Set a static link-local address

IOS generates a link-local address with EUI-64 by default, so the address is long and hard to recognize. To replace it with a short address that you choose, run `ipv6 address <address> link-local` in interface configuration mode. A link-local address only has to be unique on its link, so a router can use the same address on every interface. This lab gives each router a link-local address that matches its router number:

```text
R1(config)#int f0/0
R1(config-if)#ipv6 add fe80::1 link-local
R1(config-if)#exit
R1(config)#int f0/1
R1(config-if)#ipv6 add fe80::1 link-local
```

```text
R2(config)#int f0/0
R2(config-if)#ipv6 add fe80::2 link-local
R2(config-if)#exit
R2(config)#int f0/1
R2(config-if)#ipv6 add fe80::2 link-local
```

```text
R3(config)#int f0/0
R3(config-if)#ipv6 add fe80::3 link-local
R3(config-if)#exit
R3(config)#int f0/1
R3(config-if)#ipv6 add fe80::3 link-local
```

Run `show ipv6 interface brief` on each router. The static link-local address replaces the EUI-64 address on each configured interface, and the global unicast address doesn't change:

```text
R1#sh ipv6 int brief
FastEthernet0/0            [up/up]
    FE80::1
    2001:DB8:0:1::1
FastEthernet0/1            [up/up]
    FE80::1
    2001:DB8::1
FastEthernet1/0            [administratively down/down]
    unassigned
FastEthernet1/1            [administratively down/down]
    unassigned
Vlan1                      [administratively down/down]
    unassigned
```

```text
R2#sh ipv6 int brief
FastEthernet0/0            [up/up]
    FE80::2
    2001:DB8:0:1::2
FastEthernet0/1            [up/up]
    FE80::2
    2001:DB8:0:2::2
FastEthernet1/0            [administratively down/down]
    unassigned
FastEthernet1/1            [administratively down/down]
    unassigned
Vlan1                      [administratively down/down]
    unassigned
```

```text
R3#sh ipv6 int brief
FastEthernet0/0            [up/up]
    FE80::3
    2001:DB8:0:2::1
FastEthernet0/1            [up/up]
    FE80::3
    2001:DB8:0:3::1
FastEthernet1/0            [administratively down/down]
    unassigned
FastEthernet1/1            [administratively down/down]
    unassigned
Vlan1                      [administratively down/down]
    unassigned
```

IPv6 routing protocols use link-local addresses as next hops, so short static addresses make routing tables and neighbor output easier to read.

To test a link-local address, ping it from a neighbor on the same link. Every interface has a link-local address in `FE80::/10`, so the routing table can't choose the exit interface. IOS prompts for **Output Interface**, and you enter the interface that connects to the neighbor. R2 reaches R1 out F0/0:

```text
R2#ping fe80::1
Output Interface: FastEthernet0/0
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to FE80::1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

R2 reaches R3 out F0/1:

```text
R2#ping fe80::3
Output Interface: FastEthernet0/1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to FE80::3, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

Routers never forward packets sent to a link-local address, so a successful ping proves that the two interfaces share a link.

### View the IPv6 routing table

Before you add routes, check what the router already knows. Run `show ipv6 protocols` to list the sources IOS uses to build its IPv6 routing table:

```text
R1#sh ipv6 protocols
IPv6 Routing Protocol is "connected"
IPv6 Routing Protocol is "ND"
```

R1 runs no routing protocol. `connected` adds the prefixes on R1's own interfaces. `ND` is **Neighbor Discovery**, which can install default and prefix routes that it learns from router advertisements.

To check for static routes, filter the running configuration for `ipv6 route`. Empty output means R1 has no static IPv6 routes:

```text
R1#sh run | include ipv6 route
R1#
```

Run `show ipv6 route` to view the routing table:

```text
R1#sh ipv6 route
IPv6 Routing Table - 5 entries
Codes: C - Connected, L - Local, S - Static, R - RIP, B - BGP
       U - Per-user Static route, M - MIPv6
       I1 - ISIS L1, I2 - ISIS L2, IA - ISIS interarea, IS - ISIS summary
       ND - ND Default, NDp - ND Prefix, DCE - Destination, NDr - Redirect
       O - OSPF intra, OI - OSPF inter, OE1 - OSPF ext 1, OE2 - OSPF ext 2
       ON1 - OSPF NSSA ext 1, ON2 - OSPF NSSA ext 2
       D - EIGRP, EX - EIGRP external
C   2001:DB8::/64 [0/0]
     via FastEthernet0/1, directly connected
L   2001:DB8::1/128 [0/0]
     via FastEthernet0/1, receive
C   2001:DB8:0:1::/64 [0/0]
     via FastEthernet0/0, directly connected
L   2001:DB8:0:1::1/128 [0/0]
     via FastEthernet0/0, receive
L   FF00::/8 [0/0]
     via Null0, receive
```

The table has three kinds of entries:

- **C (connected):** One /64 for each interface prefix. R1 is connected to `2001:DB8::/64` on F0/1 and `2001:DB8:0:1::/64` on F0/0.
- **L (local):** One /128 for each of R1's own global unicast addresses. `receive` means that R1 processes packets sent to the address instead of forwarding them.
- **L FF00::/8:** The IPv6 multicast range. IOS installs it as a local route to Null0.

The table has no entries for link-local addresses, because routers never forward them. It also has no routes to `2001:DB8:0:2::/64` or `2001:DB8:0:3::/64`, so R1 can't reach R3's prefixes until you add static routes or a routing protocol.

### Set a default route on an IPv6 host

PC1 and PC2 are routers that act as hosts, so they need a default route to reach prefixes beyond their own link. Run `ipv6 route ::/0 <next-hop>` in global configuration mode. `::/0` is the IPv6 default route and matches every destination. Set the next hop to the global unicast address of the router interface on the host's link.

PC1 is on `2001:db8:0:0::/64`, so its next hop is R1's F0/1 address:

```text
PC1(config)#ipv6 route ::/0 2001:db8::1
```

PC2 is on `2001:db8:0:3::/64`, so its next hop is R3's F0/1 address:

```text
PC2(config)#ipv6 route ::/0 2001:db8:0:3::1
```

### Enable IPv6 routing

IOS doesn't forward IPv6 packets by default. An interface with an IPv6 address can send and receive its own traffic, but the router drops IPv6 packets that it would need to route to another link. To enable IPv6 forwarding, run `ipv6 unicast-routing` in global configuration mode on each router:

```text
R1(config)#ipv6 unicast-routing
```

```text
R2(config)#ipv6 unicast-routing
```

```text
R3(config)#ipv6 unicast-routing
```

The command also makes the router send **router advertisements (RAs)** on its IPv6 interfaces. Hosts use RAs to learn the link's prefix and a default router. Don't run the command on PC1 or PC2. They act as hosts, so they don't forward packets.

### Add static IPv6 routes

To add a static IPv6 route, run `ipv6 route <prefix>/<length> <next-hop>` in global configuration mode. R1 reaches `2001:db8:0:2::/64` and `2001:db8:0:3::/64` through R2. The next hop for both routes is R2's F0/0 address, `2001:db8:0:1::2`, on the link that R1 and R2 share:

```text
R1(config)#ipv6 route 2001:db8:0:2::/64 2001:db8:0:1::2
R1(config)#ipv6 route 2001:db8:0:3::/64 2001:db8:0:1::2
```

You can also use a link-local address as the next hop. Link-local addresses aren't unique across links, so you must also name the exit interface, for example `ipv6 route 2001:db8:0:2::/64 f0/0 fe80::2`.

## Access control lists

### Filter traffic with a standard numbered ACL

An **access control list (ACL)** is an ordered list of rules that permit or deny packets. A **standard ACL** matches packets only by their source IP address. Standard numbered ACLs use the numbers 1 to 99 and 1300 to 1999.

To filter traffic with a standard ACL:

1. Run `access-list <number> {deny | permit} <source> <wildcard>` in global configuration mode for each rule. IOS adds each rule to the end of the list.
2. Enter interface configuration mode for the interface where you want to filter traffic.
3. Run `ip access-group <number> {in | out}` to apply the ACL. `in` filters packets as they arrive on the interface, and `out` filters packets as they leave it.

This example denies traffic from 10.0.2.0/24 and permits traffic from 10.0.1.0/24 as it leaves R1's Fa0/0:

```text
R1(config)#access-list 1 deny 10.0.2.0 0.0.0.255
R1(config)#access-list 1 permit 10.0.1.0 0.0.0.255
R1(config)#int f0/0
R1(config-if)#ip access-group 1 out
```

The router checks each packet against the rules from top to bottom and stops at the first match:

- **Packets from 10.0.2.0/24** match the first rule and are dropped.
- **Packets from 10.0.1.0/24** match the second rule and are forwarded.
- **Packets from any other source** match neither rule. Every ACL ends with an invisible **implicit deny**, so the router drops them too. To allow other traffic, add `access-list 1 permit any` as the last rule.

Because a standard ACL can match only the source address, place it as close to the destination as possible. If you place it near the source, it also blocks that source from reaching every other destination behind the interface.

To verify, run `show access-lists` to see the rules and how many packets matched each one. Run `show ip interface f0/0` to confirm that the ACL is applied outbound on the interface.

### Filter traffic with an extended numbered ACL

An **extended ACL** matches packets by protocol, source address, destination address, and port. That lets you block one service, like Telnet, while you allow everything else. Extended numbered ACLs use the numbers 100 to 199 and 2000 to 2699.

| | Standard ACL | Extended ACL |
| --- | --- | --- |
| **Matches on** | Source IP address only | Protocol, source IP, destination IP, and source or destination port |
| **Numbers** | 1-99 and 1300-1999 | 100-199 and 2000-2699 |
| **Example rule** | `access-list 1 deny 10.0.2.0 0.0.0.255` | `access-list 100 deny tcp 10.0.1.0 0.0.0.255 host 10.0.0.2 eq telnet` |
| **Placement** | Close to the destination | Close to the source |

Each rule uses this syntax:

```text
access-list <number> {permit | deny} <protocol> <source> <destination> [eq <port>]
```

- **Protocol:** `ip` matches every IP packet. `tcp`, `udp`, and `icmp` match one protocol.
- **Source and destination:** use `host <address>` for one address, `<address> <wildcard>` for a range, or `any` for every address.
- **eq \<port\>:** matches a destination port by number or by name, such as `telnet` for TCP port 23.

This example lets only PC1 (10.0.1.10) Telnet to R2 (10.0.0.2) and blocks Telnet to R2 from the rest of the 10.0.1.0/24 subnet. All other traffic is allowed. The ACL is applied inbound on R1's Fa1/0, the interface that faces the 10.0.1.0/24 hosts:

```text
R1(config)#access-list 100 permit tcp host 10.0.1.10 host 10.0.0.2 eq telnet
R1(config)#access-list 100 deny tcp 10.0.1.0 0.0.0.255 host 10.0.0.2 eq telnet
R1(config)#access-list 100 permit ip any any
R1(config)#int f1/0
R1(config-if)#ip access-group 100 in
```

The rules work in order:

1. **PC1 to R2 on Telnet:** permitted. This rule must come before the deny rule, because PC1 is also in 10.0.1.0/24. If the deny rule came first, it would match PC1's traffic and block it.
2. **The rest of 10.0.1.0/24 to R2 on Telnet:** denied.
3. **All other IP traffic:** permitted. Without this rule, the implicit deny at the end of the ACL would drop everything else, including pings.

Place an extended ACL as close to the source as possible. It matches the exact traffic to block, so it doesn't affect other destinations, and the router drops the traffic before it crosses the network.

To verify, test from each host. PC1 can Telnet to R2:

```text
C:\>telnet 10.0.0.2
Trying 10.0.0.2 ...Open


User Access Verification

Password: 
R2>
```

PC2 can still ping R2, because the third rule permits all other IP traffic. Its Telnet connection times out, because the second rule denies it:

```text
C:\>ping 10.0.0.2

Pinging 10.0.0.2 with 32 bytes of data:

Reply from 10.0.0.2: bytes=32 time<1ms TTL=254
Reply from 10.0.0.2: bytes=32 time<1ms TTL=254
Reply from 10.0.0.2: bytes=32 time<1ms TTL=254
Reply from 10.0.0.2: bytes=32 time<1ms TTL=254

Ping statistics for 10.0.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>telnet 10.0.0.2
Trying 10.0.0.2 ...
% Connection timed out; remote host not responding
```

On R1, run `show access-lists <number>` to see how many packets matched each rule:

```text
R1#sh access-lists 100
Extended IP access list 100
    permit tcp host 10.0.1.10 host 10.0.0.2 eq telnet (22 match(es))
    deny tcp 10.0.1.0 0.0.0.255 host 10.0.0.2 eq telnet (12 match(es))
    permit ip any any (12 match(es))
```

Each rule shows a match count, so you can confirm that the tests hit the rules you expected. The first rule counted PC1's Telnet session, the second rule counted the Telnet packets it dropped from PC2, and the third rule counted other traffic, such as PC2's pings. A rule with no matches after a test usually means the traffic didn't take the path you expected, or an earlier rule caught it first.

### Remove an ACL from an interface

To stop an ACL from filtering traffic on an interface, run `no ip access-group <number> {in | out}` in interface configuration mode. Use the same number and direction you used to apply it. This example removes ACL 100 from R1's Fa1/0:

```text
R1(config)#int f1/0
R1(config-if)#no ip access-group 100 in
```

This command only removes the ACL from the interface. The ACL itself stays in the configuration, so you can apply it again later with `ip access-group`. To delete the ACL and all of its rules, run `no access-list <number>` in global configuration mode.

To verify, run `show ip interface f1/0`. The inbound access list line shows that no ACL is set.

### Filter traffic with a named extended ACL

A **named ACL** uses a name instead of a number. The rules work the same way as in a numbered ACL, but a name like `f1/0_in` tells you where and how the ACL is applied. IOS also gives each rule in a named ACL a sequence number, so you can delete or insert a single rule without rebuilding the whole list.

To create a named extended ACL:

1. Run `ip access-list extended <name>` in global configuration mode. IOS enters named ACL configuration mode, shown by the `(config-ext-nacl)#` prompt.
2. Enter each rule without the `access-list <number>` prefix, starting with `permit` or `deny`.
3. Run `exit`, then apply the ACL to an interface with `ip access-group <name> {in | out}`.

This example rebuilds the Telnet rules from the numbered ACL workflow and adds rules for ping. It's applied inbound on R1's Fa1/0, the interface that faces the 10.0.1.0/24 hosts:

```text
R1(config)#ip access-list extended f1/0_in
R1(config-ext-nacl)#permit tcp host 10.0.1.10 host 10.0.0.2 eq telnet
R1(config-ext-nacl)#deny tcp 10.0.1.0 0.0.0.255 host 10.0.0.2 eq telnet
R1(config-ext-nacl)#permit icmp host 10.0.1.11 host 10.0.0.2 echo
R1(config-ext-nacl)#deny icmp 10.0.1.0 0.0.0.255 host 10.0.0.2 echo
R1(config-ext-nacl)#permit ip any any
R1(config-ext-nacl)#exit
R1(config)#int f1/0
R1(config-if)#ip access-group f1/0_in in
```

The rules work in order:

1. **PC1 (10.0.1.10) to R2 on Telnet:** permitted.
2. **The rest of 10.0.1.0/24 to R2 on Telnet:** denied.
3. **PC2 (10.0.1.11) pings to R2:** permitted. The `echo` keyword matches ICMP echo requests, the packets that `ping` sends.
4. **The rest of 10.0.1.0/24 pings to R2:** denied. PC1 is in 10.0.1.0/24, so PC1 can no longer ping R2.
5. **All other IP traffic:** permitted.

The result is the opposite access for each PC: PC1 can Telnet to R2 but can't ping it, and PC2 can ping R2 but can't Telnet to it.

To verify, run `show access-lists f1/0_in` to see each rule with its sequence number and match count.

## NAT

### Configure static NAT

**Network address translation (NAT)** rewrites the IP addresses in packets as they cross a router. Hosts inside your network use private addresses, which can't be routed on the internet. NAT swaps a private address for a public one as traffic leaves, and swaps it back as replies return. **Static NAT** maps one private address to one public address permanently. Use it for a server that hosts on the internet must reach, because the server always has the same public address.

To configure static NAT:

1. Run `ip nat outside` on the interface that faces the internet.
2. Run `ip nat inside` on the interface that faces the private network.
3. Run `ip nat inside source static <inside-local> <inside-global>` in global configuration mode to map the private address to the public address.

This example maps the server at 10.0.1.10 to the public address 203.0.113.3. Fa0/0 faces the internet and Fa0/1 faces the private network:

```text
R1(config)#int f0/0
R1(config-if)#ip nat outside
R1(config-if)#int f0/1
R1(config-if)#ip nat inside
R1(config-if)#ip nat inside source static 10.0.1.10 203.0.113.3
```

`ip nat inside source static` is a global configuration command. IOS runs it even when you enter it from interface configuration mode, as in this example.

To verify, run `show ip nat translations` after traffic passes through the router:

```text
R1#sh ip nat translation
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.3:6     10.0.1.10:6        203.0.113.20:6     203.0.113.20:6
icmp 203.0.113.3:7     10.0.1.10:7        203.0.113.20:7     203.0.113.20:7
icmp 203.0.113.3:8     10.0.1.10:8        203.0.113.20:8     203.0.113.20:8
---  203.0.113.3       10.0.1.10          ---                ---
tcp 203.0.113.3:443    10.0.1.10:443      203.0.113.20:1025  203.0.113.20:1025
```

NAT uses four terms for the addresses in a translation:

| Term | Meaning | In this example |
| --- | --- | --- |
| **Inside local** | The inside host's address on the private network | 10.0.1.10 |
| **Inside global** | The inside host's address as hosts on the internet see it | 203.0.113.3 |
| **Outside local** | The outside host's address as inside hosts see it | 203.0.113.20 |
| **Outside global** | The outside host's real address | 203.0.113.20 |

The outside local and outside global addresses are the same because R1 translates only inside addresses.

- **The `---` line:** the static mapping itself. It stays in the table permanently, whether or not traffic is flowing.
- **The icmp lines:** ping traffic between the server and the outside host at 203.0.113.20. The number after the colon is the ICMP query ID, which NAT uses in place of a port number.
- **The tcp line:** the outside host at 203.0.113.20 connected from its port 1025 to 203.0.113.3 on port 443 (HTTPS). R1 translated the destination to 10.0.1.10, so the connection reached the server. Static NAT allows connections that start on the internet, which dynamic NAT and PAT don't.

### Configure dynamic NAT with a pool

**Dynamic NAT** maps inside hosts to public addresses from a pool, one host per address. When an inside host sends traffic to the internet, the router assigns it the next free address in the pool. When the translation times out, the address goes back to the pool for another host. Use dynamic NAT when you have a block of public addresses but don't need hosts to have a fixed one.

To configure dynamic NAT:

1. Run `ip nat outside` and `ip nat inside` on the interfaces, the same as for static NAT.
2. Run `ip nat pool <name> <first-address> <last-address> netmask <mask>` to define the range of public addresses.
3. Create a standard ACL that permits the inside addresses to translate.
4. Run `ip nat inside source list <acl> pool <name>` to tie the ACL to the pool.

This example translates hosts in 10.0.2.0/24 to addresses from 203.0.113.4 to 203.0.113.12. Fa0/0 faces the internet and Fa1/0 faces the 10.0.2.0/24 hosts:

```text
R1(config)#int f0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
R1(config)#int f1/0
R1(config-if)#ip nat inside
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#ip nat pool ExamplePool 203.0.113.4 203.0.113.12 netmask 255.255.255.240
R1(config)#access-list 1 permit 10.0.2.0 0.0.0.255
R1(config)#ip nat inside source list 1 pool ExamplePool
R1#
*Feb 28, 12:18:35.1818: %SYS-5-CONFIG_I: Configured from console by console
```

The pool holds nine addresses, 203.0.113.4 through 203.0.113.12, so up to nine inside hosts can reach the internet at the same time. A tenth host gets no translation until an address frees up. The ACL decides which inside hosts NAT translates. It doesn't filter traffic, because it isn't applied to an interface.

To watch translations as they happen, run `debug ip nat` in privileged EXEC mode. This output shows a ping from 10.0.2.10 to the outside host at 203.0.113.20:

```text
R1#debug ip nat
IP NAT debugging is on
R1#
*Feb 28, 12:18:59.1818: NAT: s=10.0.2.10->203.0.113.4, d=203.0.113.20 [1]
R1#
*Feb 28, 12:19:05.1919: NAT: s=10.0.2.10->203.0.113.4, d=203.0.113.20 [2]
*Feb 28, 12:19:05.1919: NAT*: s=203.0.113.20, d=203.0.113.4->10.0.2.10 [13]
R1#
*Feb 28, 12:19:06.1919: NAT: s=10.0.2.10->203.0.113.4, d=203.0.113.20 [3]
*Feb 28, 12:19:06.1919: NAT*: s=203.0.113.20, d=203.0.113.4->10.0.2.10 [14]
R1#
*Feb 28, 12:19:07.1919: NAT: s=10.0.2.10->203.0.113.4, d=203.0.113.20 [4]
*Feb 28, 12:19:07.1919: NAT*: s=203.0.113.20, d=203.0.113.4->10.0.2.10 [15]
```

- **s=10.0.2.10->203.0.113.4:** on the way out, R1 changes the source address from the inside host's private address to 203.0.113.4, the first address in the pool.
- **d=203.0.113.4->10.0.2.10:** on the way back, R1 changes the destination address of the reply back to the inside host's private address.
- **The first ping has no reply line.** The first ping of a new connection often times out while the devices resolve MAC addresses with ARP.

Debugging uses router CPU, so turn it off when you finish with `undebug all`.

To verify, run `show ip nat translations`:

```text
R1#sh ip nat translation
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.4:1     10.0.2.10:1        203.0.113.20:1     203.0.113.20:1
icmp 203.0.113.4:2     10.0.2.10:2        203.0.113.20:2     203.0.113.20:2
icmp 203.0.113.4:3     10.0.2.10:3        203.0.113.20:3     203.0.113.20:3
icmp 203.0.113.4:4     10.0.2.10:4        203.0.113.20:4     203.0.113.20:4
---  203.0.113.3       10.0.1.10          ---                ---
tcp 203.0.113.3:443    10.0.1.10:443      203.0.113.20:1025  203.0.113.20:1025
```

The four icmp lines show 10.0.2.10 translated to 203.0.113.4, one line for each ping. The last two lines are the static NAT mapping for 10.0.1.10 from the previous workflow. Static and dynamic NAT can run on the same router at the same time. Unlike the static mapping, the dynamic entries disappear from the table when they time out.

### Configure PAT with a pool

**Port address translation (PAT)**, also called **NAT overload**, lets many inside hosts share one public address. The router tells their connections apart by the source port, so it gives each connection a unique port on the public address. Dynamic NAT needs one public address for each host, but PAT can translate thousands of hosts to a single address. Most home and office routers use PAT to share one ISP address.

To turn dynamic NAT into PAT, add the `overload` keyword to the end of the `ip nat inside source list` command. Before you change the NAT configuration, run `clear ip nat translation *` to remove the existing dynamic translations. IOS doesn't let you change a dynamic NAT rule while translations that use it are still in the table. The command clears only dynamic entries, so static mappings stay:

```text
R1#sh ip nat translation
Pro  Inside global     Inside local       Outside local      Outside global
---  203.0.113.3       10.0.1.10          ---                ---
tcp 203.0.113.3:443    10.0.1.10:443      203.0.113.20:1025  203.0.113.20:1025

R1#clear ip nat translation *
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#ip nat inside source list 1 pool ExamplePool overload
```

The new command replaces the dynamic NAT rule from the previous workflow. Hosts in 10.0.2.0/24 still translate to addresses from `ExamplePool`, but now many hosts can share each address. R1 uses the first address in the pool for every host and moves to the next address only when the first one runs out of ports.

To verify, send traffic from two or more inside hosts and run `show ip nat translations`. Every host shows the same inside global address, 203.0.113.4, with a different port number.

### Remove a NAT configuration

To remove NAT from a router, undo every part of the configuration with `no` in front of the original command:

1. Run `no ip nat outside` and `no ip nat inside` on each NAT interface. The router stops creating new translations.
2. Run `clear ip nat translation *` to remove the existing translations. IOS doesn't let you delete a static mapping or a dynamic rule while translations that use it are still in the table.
3. Run `no ip nat inside source static <inside-local> <inside-global>` to remove each static mapping.
4. Run `no ip nat inside source list <acl> pool <name> [overload]` to remove the dynamic NAT or PAT rule.
5. Run `no ip nat pool <name>` to delete the pool.
6. Run `no access-list <number>` to delete the ACL that selected the inside hosts.

This example removes the static NAT, dynamic NAT, and PAT configuration from the previous workflows:

```text
R1(config)#int f0/0
R1(config-if)#no ip nat outside
R1(config-if)#int f0/1
R1(config-if)#no ip nat inside
R1(config-if)#int f1/0
R1(config-if)#no ip nat inside
R1(config-if)#end
R1#clear ip nat translation *
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#no ip nat inside source static 10.0.1.10 203.0.113.3
R1(config)#no ip nat inside source list 1 pool ExamplePool overload
R1(config)#no ip nat pool ExamplePool 203.0.113.4 203.0.113.12 netmask 255.255.255.240
R1(config)#no access-list 1
R1(config)#end
R1#show run | section nat
R1#
```

If a `no ip nat inside source static` command doesn't take effect, IOS usually reports `%Static entry in use, cannot remove`. Run `clear ip nat translation *` again, then repeat the command.

To verify, run `show running-config | section nat`. IOS prints nothing, which confirms that no NAT configuration is left.

## Discovery and troubleshooting

### Discover neighbors with CDP

**Cisco Discovery Protocol (CDP)** is a Cisco-proprietary Layer 2 protocol that Cisco devices use to advertise themselves to directly connected neighbors. CDP is enabled by default. Use it to confirm which device and port sit on the other end of a link without tracing cables. Run `show cdp neighbors` to list each neighbor's hostname (**Device ID**), your local interface, the neighbor's platform, and the neighbor's port (**Port ID**). The **Holdtme** column shows how many seconds the device keeps the entry if no new advertisement arrives.

In this output, R1's Fa0/0 connects to SW1's Fa0/1:

```text
R1>enable
R1#show cdp neighbors
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone
Device ID    Local Intrfce   Holdtme    Capability   Platform    Port ID
SW1          Fas 0/0          22             S       2960        Fas 0/1
```

CDP advertisements reveal device details such as the hostname, platform, and IOS version. Disable CDP on interfaces that connect to devices you don't manage. To disable CDP on one interface, run `no cdp enable` in interface configuration mode. Here, SW1 lists R1 and R2 as neighbors, then disables CDP on Fa0/1, its link to R1:

```text
SW1>enable
SW1#show cdp neighbors
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone
Device ID    Local Intrfce   Holdtme    Capability   Platform    Port ID
R2           Fas 0/2          172            R       C2800       Fas 0/0
R1           Fas 0/1          172            R       C2800       Fas 0/0
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#int f0/1
SW1(config-if)#no cdp enable
```

To disable CDP on every interface, run `no cdp run` in global configuration mode. To enable it again, run `cdp run`:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#no cdp run
R1(config)#cdp run
```

R1 runs CDP again, but its neighbor table is empty. The `no cdp run` command cleared the table, and R1 rebuilds it only as new advertisements arrive:

```text
R1#show cdp neighbors
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone
Device ID    Local Intrfce   Holdtme    Capability   Platform    Port ID
```

### Troubleshoot an unreachable host

To troubleshoot an unreachable host:

1. Run `ping` to confirm that the host is unreachable.
2. Run `traceroute` to find the router where the path fails.
3. On that router, run `show ip interface brief` to check interface status.
4. Fix the fault. For example, run `no shutdown` on an interface that's shut down.
5. Run `traceroute` again to confirm that the router forwards traffic.
6. If a ping by hostname fails, check the `Translating` line for the DNS server address.
7. Replace a wrong DNS server with `no ip name-server` and `ip name-server`.
8. Ping the host by hostname to confirm the fix.

#### Isolate the fault and check each layer

These steps follow a general method that applies to any reachability problem. First, isolate the device where the path fails. Then check that device from the bottom of the stack up. Use `traceroute` or a series of pings from the source toward the destination to find the last router that responds. The fault is usually on that router or the next hop after it. On that router, work through these checks in order:

| Check             | Command                         | What to look for                                                                                                                                 |
| ----------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Interface status  | `show ip interface brief`       | `administratively down` means the interface is shut down. `down`/`down` points to a physical problem. `up`/`down` points to a data link problem. |
| Addressing        | `show ip interface <interface>` | An IP address and mask in the same subnet as the neighbor.                                                                                       |
| Routing           | `show ip route`                 | A route to the destination subnet.                                                                                                               |
| Next-hop neighbor | `show arp`                      | An ARP entry for the next-hop address.                                                                                                           |
| Name resolution   | `show hosts`                    | The correct DNS server address.                                                                                                                  |

Follow these rules as you work:

- **Read the failure codes.** `U` from `ping` or `!H` from `traceroute` means a router reported that it can't forward the packet. A `.` or `*` means no reply arrived, which can also mean a missing return route.
- **Test with IP addresses before hostnames.** If a ping by IP address succeeds but a ping by hostname fails, the problem is name resolution, not routing.
- **Check both directions.** A ping fails if the destination has no route back to the source. Check the routing table on each router in the return path too.
- **Change one thing at a time.** Test again after each change so you know which change fixed the problem.

#### Example: Restore R3's connection to the DNS server

##### Confirm that the host is unreachable

In this example, R3 can't reach the DNS server at 10.10.10.10. Both `telnet` and `ping` fail. In the `ping` output, each `U` means a router on the path returned an ICMP destination unreachable message. The `.` entries alternate with the `U` entries because IOS rate-limits the unreachable messages it sends.

```text
R3>enable
R3#telnet 10.10.10.10
Trying 10.10.10.10 ...
% Connection timed out; remote host not responding
R3#ping 10.10.10.10

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.10.10.10, timeout is 2 seconds:
U.U.U
Success rate is 0 percent (0/5)
```

##### Find where the path fails

Run `traceroute` to find where the path fails. Traceroute sends probes with a time-to-live (TTL) of 1, then increases the TTL by 1 for each hop. Each router that decrements a probe's TTL to 0 drops the probe and returns an ICMP time exceeded message, which identifies that router. IOS sends three probes per hop and displays one line per hop: the hop number, the address of the router that replied, and the round-trip time for each probe. An asterisk (`*`) means a probe timed out. A code such as `!H` means the router returned an error instead of forwarding the probe.

In this output, R2 (10.10.20.2) answers at the first hop, then returns `!H` (host unreachable) at the second hop. R2 has no route to 10.10.10.0/24, so the fault is on R2.

```text
R3#traceroute 10.10.10.10
Type escape sequence to abort.
Tracing the route to 10.10.10.10

  1   10.10.20.2      20 msec   0 msec    0 msec    
  2   10.10.20.2      !H        *     !H        
  3   *     *         
```

##### Bring up the interface on R2

On R2, run `show ip interface brief`. F0/0 (10.10.10.2) is `administratively down`, so R2 has no connected route to 10.10.10.0/24. Run `no shutdown` on the interface to bring it up and restore the connected route.

```text
R2>enable
R2#show ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        10.10.10.2      YES NVRAM  administratively down down 
FastEthernet0/1        unassigned      YES NVRAM  administratively down down 
FastEthernet1/0        10.10.20.2      YES NVRAM  up                    up 
FastEthernet1/1        unassigned      YES NVRAM  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#int f0/0
R2(config-if)#no shutdown

R2(config-if)#
%LINK-5-CHANGED: Interface FastEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up

R2(config-if)#do sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        10.10.10.2      YES NVRAM  up                    up 
FastEthernet0/1        unassigned      YES NVRAM  administratively down down 
FastEthernet1/0        10.10.20.2      YES NVRAM  up                    up 
FastEthernet1/1        unassigned      YES NVRAM  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

##### Verify the path with traceroute

Run `traceroute` from R3 again. R2 no longer returns `!H`, so it now forwards the probes toward 10.10.10.0/24.

```text
R3#traceroute 10.10.10.10
Type escape sequence to abort.
Tracing the route to 10.10.10.10

  1   10.10.20.2      0 msec    0 msec    0 msec    
  2   *     *     *     
  3   *     *     0 msec
```

##### Fix the DNS server on R3

Next, ping R1 by hostname from R3. The ping fails because the `Translating` line shows R3 sending DNS queries to 10.10.10.1, which is R1, not the DNS server. Run `no ip name-server 10.10.10.1` to remove the wrong server. Then run `ip name-server 10.10.10.10` to point R3 to the correct DNS server. The ping by hostname then succeeds, which confirms that R3 can resolve names and reach the 10.10.10.0/24 subnet.

```text
R3#ping R1
Translating "R1"...domain server (10.10.10.1)
% Unrecognized host or address or protocol not running.

R3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R3(config)#no ip name-server 10.10.10.1
R3(config)#ip name-server 10.10.10.10
R3(config)#do ping R1
Translating "R1"...domain server (10.10.10.10)
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.10.10.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/2/9 ms
```

### Fix a missing static route

To fix a missing static route:

1. On the router that can't reach the network, run `show ip route static` to confirm that the route is missing.
2. Find the neighbor router that has a route to the network.
3. Run `ip route <network> <mask> <next-hop>` to add a static route that points to that neighbor.
4. Run `show ip route static` again to confirm that the router added the route.

#### How routers forward packets hop by hop

Each router forwards a packet based only on its own routing table. When a packet arrives, the router looks for a route that matches the destination. If it finds one, it sends the packet to that route's next hop, and the next router repeats the same lookup. If it finds no match and has no **gateway of last resort** (a default route), it drops the packet.

A router can't pass a packet to a neighbor and let the neighbor work out the path. It sends the packet to a neighbor only when a route in its own table points there. With static routing, routers don't share routes with each other, so a neighbor's route doesn't help until you add a matching route on this router. You can mix static and dynamic routes on the same router. In this lab, the routers use only static routes, so you add the missing route by hand.

#### Example: Add R3's route to 10.1.2.0/24

##### Confirm that the route is missing

In this example, R3 has no route to 10.1.2.0/24. Run `sh ip route static` on R3. R3 has static routes to 10.0.0.0/24 through 10.0.3.0/24 and to 10.1.3.0/24, but none to 10.1.2.0/24. A packet for 10.1.2.0/24 matches no route on R3, so R3 drops it before it reaches any other router.

```text
R3#sh ip route static
     10.0.0.0/8 is variably subnetted, 9 subnets, 2 masks
S       10.0.0.0/24 [1/0] via 10.1.0.2
S       10.0.1.0/24 [1/0] via 10.1.0.2
S       10.0.2.0/24 [1/0] via 10.1.0.2
S       10.0.3.0/24 [1/0] via 10.1.0.2
S       10.1.3.0/24 [1/0] via 10.1.1.1
```

##### Find the router that has the network

R3 already sends traffic for 10.1.3.0/24 to 10.1.1.1. Run `sh ip route` on that router, R4. R4 has 10.1.2.0/24 as a connected (`C`) network on Fa0/1, and its own address on the link to R3 is 10.1.1.1 (the `L` route on Fa0/0). R4 is the correct next hop for 10.1.2.0/24.

R4 also has static routes back to R3's networks through 10.1.1.2, so replies from 10.1.2.0/24 can return. The only missing piece is R3's route to 10.1.2.0/24.

```text
R4#sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 11 subnets, 2 masks
S       10.0.0.0/24 [1/0] via 10.1.1.2
S       10.0.1.0/24 [1/0] via 10.1.1.2
S       10.0.2.0/24 [1/0] via 10.1.1.2
S       10.0.3.0/24 [1/0] via 10.1.1.2
S       10.1.0.0/24 [1/0] via 10.1.1.2
C       10.1.1.0/24 is directly connected, FastEthernet0/0
L       10.1.1.1/32 is directly connected, FastEthernet0/0
C       10.1.2.0/24 is directly connected, FastEthernet0/1
L       10.1.2.1/32 is directly connected, FastEthernet0/1
C       10.1.3.0/24 is directly connected, FastEthernet1/0
L       10.1.3.1/32 is directly connected, FastEthernet1/0
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/24 is directly connected, FastEthernet1/1
L       203.0.113.1/32 is directly connected, FastEthernet1/1
```

##### Add the static route

On R3, add a static route to 10.1.2.0/24 with R4 (10.1.1.1) as the next hop. Then check the static routes again. The table now lists 10 subnets, and the new route `10.1.2.0/24 [1/0] via 10.1.1.1` appears. R3 now sends packets for 10.1.2.0/24 to R4, and R4 delivers them out Fa0/1.

```text
R3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R3(config)#ip route 10.1.2.0 255.255.255.0 10.1.1.1
R3(config)#do sh ip route static
     10.0.0.0/8 is variably subnetted, 10 subnets, 2 masks
S       10.0.0.0/24 [1/0] via 10.1.0.2
S       10.0.1.0/24 [1/0] via 10.1.0.2
S       10.0.2.0/24 [1/0] via 10.1.0.2
S       10.0.3.0/24 [1/0] via 10.1.0.2
S       10.1.2.0/24 [1/0] via 10.1.1.1
S       10.1.3.0/24 [1/0] via 10.1.1.1
```

IOS adds a static route to the routing table only if it can reach the next hop. The 10.1.1.1 next hop works because R3 has a connected route to 10.1.1.0/24. If you mistype the next hop, the `ip route` command still appears in the running configuration, but the route doesn't appear in the routing table. To catch this mistake, compare the output of `show running-config | include ip route` with `show ip route static`. A route that appears in the first output but not the second has an unreachable next hop.

R3 now sends both 10.1.2.0/24 and 10.1.3.0/24 to 10.1.1.1. These two /24 networks fit exactly in 10.1.2.0/23, so you can replace both routes with one **summary route**: `ip route 10.1.2.0 255.255.254.0 10.1.1.1`.

## Configuration management

### Filter the running configuration by section

The full running configuration is long, so finding one setting means scrolling through every line. Pipe `show running-config` to `section` to display only the lines that match a pattern, along with any indented lines under them. The pattern can match anywhere in a line:

```text
R1#sh run | section version
version 15.1
 version 2
ip flow-export version 9
R1#sh run | section interface
interface FastEthernet0/0
 ip address 10.0.0.1 255.255.255.0
 duplex auto
 speed auto
 shutdown
interface FastEthernet0/1
 ip address 10.0.1.1 255.255.255.0
 duplex auto
 speed auto
interface FastEthernet1/0
 ip address 10.0.2.1 255.255.255.0
 duplex auto
 speed auto
interface FastEthernet1/1
 bandwidth 10000
 ip address 10.0.3.1 255.255.255.0
 duplex auto
 speed auto
interface Vlan1
 no ip address
 shutdown
```

- `section version` matches three lines: the IOS version (`version 15.1`), the RIP version under `router rip` (` version 2`), and the NetFlow export version (`ip flow-export version 9`). The indented ` version 2` line appears without its parent `router rip` line, so you need to know where it belongs.
- `section interface` matches each `interface` line and displays every command configured under it. This is a quick way to check addresses, shutdown state, and other settings for all interfaces at once.

### Reset a router and save its configuration

Run `show running-config | exclude !` to view the running configuration without the `!` separator lines. The `exclude` filter hides every line that contains the string you specify, so the output is shorter and easier to scan:

```text
R1#sh running-config | exclude !
Building configuration...

Current configuration : 700 bytes
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname R1
ip cef
no ipv6 cef
license udi pid CISCO2911/K9 sn FTX152447Z1
spanning-tree mode pvst
interface GigabitEthernet0/0
 ip address 10.10.10.1 255.255.255.0
 duplex auto
 speed auto
interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
interface Vlan1
 no ip address
 shutdown
ip classless
ip flow-export version 9
line con 0
line aux 0
line vty 0 4
 login
end
```

To reset the router to a blank configuration, run `write erase` to erase the startup configuration from NVRAM. Then run `reload` to restart the router. The router boots with no saved configuration:

```text
R1#write erase
Erasing the nvram filesystem will remove all configuration files! Continue? [confirm]y[OK]
Erase of nvram: complete
%SYS-7-NV_BLOCK_INIT: Initialized the geometry of nvram
R1#reload
Proceed with reload? [confirm]ySystem Bootstrap, Version 15.1(4)M4, RELEASE SOFTWARE (fc1)
```

The `exec-timeout` command sets how long an idle console session stays open before the router logs you out. The first value is minutes and the second is seconds, so `exec-timeout 30 0` sets a 30-minute timeout. After you change the configuration, run `copy run start` to save the running configuration to the startup configuration. Changes you don't save are lost when the router reloads:

```text
R1(config)#line con 0
R1(config-line)#exec-timeout 30 0
R1(config-line)#end
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#copy run start
Destination filename [startup-config]? 
Building configuration...
[OK]
```

### Back up the configuration to flash and a TFTP server

Back up the configuration before you make major changes so you can restore it if something goes wrong. You can save a copy to the router's flash memory or to a server on the network.

Run `copy run flash` to save the running configuration as a file in flash. At the prompt, enter a filename. Then run `show flash` to confirm that the file exists. The output lists each file with its size in bytes. Here, `bak1` is 722 bytes, and the IOS image `c2900-universalk9-mz.SPA.151-4.M4.bin` is stored in the same directory:

```text
R1#copy run flash
Destination filename [running-config]? bak1
Building configuration...
[OK]
R1#show flash

System flash directory:
File  Length   Name/status
  6   722      bak1
  3   33591768 c2900-universalk9-mz.SPA.151-4.M4.bin
  4   696      demo
  5   722      running-config
  2   28282    sigdef-category.xml
  1   227537   sigdef-default.xml
[33849727 bytes used, 221894273 available, 255744000 total]
249856K bytes of processor board System flash (Read/Write)
```

A backup in flash is lost if the router fails. To keep a copy off the router, run `copy start tftp` to send the startup configuration to a Trivial File Transfer Protocol (TFTP) server. Enter the server's address and a filename. The router suggests `R1-confg` as the default name. This example saves the file as `bak2` on the server at 10.10.10.10:

```text
R1#copy start tftp
Address or name of remote host []? 10.10.10.10
Destination filename [R1-confg]? bak2

Writing startup-config....!!
[OK - 722 bytes]

722 bytes copied in 3.028 secs (238 bytes/sec)
```

### Recover a lost enable password

If you lose the enable password, you can't enter privileged EXEC mode. To recover access without losing the saved configuration, you change the **configuration register** so the router ignores the startup configuration at boot. The configuration register is a 16-bit value that controls how the router boots. You then load the saved configuration, remove or replace the password, and set the register back to its default.

These are the general steps:

1. Boot the router into ROMMON.
2. Set the configuration register to `0x2142` with `confreg`, then restart with `reset`.
3. Answer `no` to the initial configuration dialog.
4. Load the saved configuration with `copy start run`.
5. Remove or replace the enable secret.
6. Run `no shutdown` on G0/0.
7. Set the configuration register back to `0x2102`.
8. Save the configuration and reload.

#### How the configuration register controls booting

| Value    | Boot behavior                                      |
| -------- | -------------------------------------------------- |
| `0x2102` | Default. Loads IOS and the startup configuration.  |
| `0x2142` | Loads IOS but ignores the startup configuration.   |
| `0x2120` | Boots into ROMMON instead of IOS.                  |

The last hex digit is the boot field. A `0` boots the router into ROMMON. The `4` in `0x2142` tells the router to ignore the startup configuration in NVRAM.

#### Set a password to recover

This example first sets an enable secret and saves it, so there's a password to recover. The `do` prefix runs a privileged EXEC command from configuration mode:

```text
R1(config)#enable secret ExamplePassword1
R1(config)#do copy run start
Destination filename [startup-config]? 
Building configuration...
[OK]
```

#### Boot into ROMMON

Set the configuration register to `0x2120` and reload. The router boots into **ROMMON** (ROM monitor), a minimal environment that runs before IOS loads. On a real router you're locked out of, you can't run `config-register`. Instead, you send a break signal from the console during boot to reach ROMMON:

```text
R1(config)#config-register 0x2120
R1(config)#end
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#reload
```

#### Bypass the startup configuration

In ROMMON, `confreg 0x2142` sets the register to ignore the startup configuration, and `reset` restarts the router. IOS boots with a blank running configuration, so the router starts the initial configuration dialog. Answer `no`:

```text
rommon 1 > confreg 0x2142
rommon 2 > reset

Would you like to enter the initial configuration dialog? [yes/no]: no
```

The running configuration is blank. The hostname is the default `Router`, and G0/0 has no IP address:

```text
Router#sh run | exclude !
Building configuration...

Current configuration : 695 bytes
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname Router
no ip cef
no ipv6 cef
license udi pid CISCO2911/K9 sn FTX152447Z1
spanning-tree mode pvst
interface GigabitEthernet0/0
 no ip address
 duplex auto
 speed auto
 shutdown
```

The startup configuration is still in NVRAM. It contains the hostname `R1`, the enable secret, and the G0/0 address:

```text
Router#sh start
Using 771 bytes
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname R1
enable secret 5 $1$mERr$J2XZHMOgpVVXdLjC9lYtE1
no ip cef
no ipv6 cef
license udi pid CISCO2911/K9 sn FTX152447Z1
spanning-tree mode pvst
interface GigabitEthernet0/0
 ip address 10.10.10.1 255.255.255.0
 duplex auto
 speed auto
interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
interface Vlan1
 no ip address
 shutdown
ip classless
ip flow-export version 9
line con 0
 exec-timeout 30 0
line aux 0
line vty 0 4
 login
end
```

#### Restore the saved configuration

Run `copy start run` to load the startup configuration into the running configuration. The prompt changes to `R1` because the router applies the saved hostname:

```text
Router#copy start run
Destination filename [running-config]? 

771 bytes copied in 0.416 secs (1853 bytes/sec)
R1#
```

The `copy start run` command merges the startup configuration into the running configuration instead of replacing it. G0/0 gets its IP address, but it keeps the `shutdown` command from the blank configuration because the startup configuration contains no `no shutdown` to remove it. G0/0 is administratively down:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     10.10.10.1      YES manual administratively down down 
GigabitEthernet0/1     unassigned      YES unset  administratively down down 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R1#sh run
Building configuration...

Current configuration : 781 bytes
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname R1
enable secret 5 $1$mERr$J2XZHMOgpVVXdLjC9lYtE1
no ip cef
no ipv6 cef
license udi pid CISCO2911/K9 sn FTX152447Z1
spanning-tree mode pvst
interface GigabitEthernet0/0
 ip address 10.10.10.1 255.255.255.0
 duplex auto
 speed auto
 shutdown
```

#### Remove the password and restore the register

Bring up G0/0 with `no shutdown`, then remove the forgotten password with `no enable secret`. IOS accepts the global command from interface configuration mode and returns you to global configuration mode. Set the configuration register back to `0x2102` so the router loads the startup configuration on the next boot. If you leave it at `0x2142`, the router ignores the saved configuration every time it reloads. Save the configuration and reload:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int g0/0
R1(config-if)#no shutdown

R1(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

R1(config-if)#no enable secret
R1(config)#config-register 0x2102
R1(config)#end
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#copy run start
Destination filename [startup-config]? 
Building configuration...
[OK]
R1#reload
Proceed with reload? [confirm]
```

#### Verify the recovery

After the reload, R1 loads its saved configuration. The `enable` command doesn't prompt for a password, the running configuration has no enable secret, and G0/0 is up/up. The `NVRAM` method shows that G0/0 got its address from the startup configuration:

```text
R1>en
R1#sh run
Building configuration...

Current configuration : 722 bytes
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname R1
no ip cef
no ipv6 cef
license udi pid CISCO2911/K9 sn FTX152447Z1
spanning-tree mode pvst
interface GigabitEthernet0/0
 ip address 10.10.10.1 255.255.255.0
 duplex auto
 speed auto
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     10.10.10.1      YES NVRAM  up                    up 
```

## IOS image management

### Restore a deleted IOS image from a TFTP server

The router loads IOS from an image file in flash. If that file is deleted or corrupted, the router can't boot IOS and stops at **ROMMON** (ROM monitor), a minimal environment with no IOS commands and no interface configuration. ROMMON's `tftpdnld` command downloads an IOS image from a TFTP server and writes it to flash. To use it, you need a copy of the image on a TFTP server before the failure happens.

These are the general steps:

1. Back up the configuration to flash and to the TFTP server.
2. Copy the IOS image to the TFTP server with `copy flash tftp`.
3. Delete the image and reload. The router can't boot and stops at ROMMON.
4. Set the ROMMON variables that tell `tftpdnld` how to reach the TFTP server.
5. Run `tftpdnld` to download the image to flash.
6. Run `reset` to boot the restored image.

#### Back up the configuration

Save the running configuration to flash as `Backup-1`:

```text
R1#copy run flash
Destination filename [running-config]? Backup-1
Building configuration...
[OK]
R1#show flash
System flash directory:
File Length Name/status
5 728 Backup-1
```

Save the startup configuration to the TFTP server at 10.10.10.10 as `Backup-2`. This copy matters most. The `tftpdnld` warning later in this workflow says it erases all data on flash, which includes `Backup-1`:

```text
R1#copy start tftp
Address or name of remote host []? 10.10.10.10
Destination filename [R1-confg]? Backup-2
Writing startup-config....!!
[OK - 698 bytes]
698 bytes copied in 3.007 secs (242 bytes/sec)
```

#### Back up the IOS image

Run `show flash` to find the IOS image filename. Here it's `c2900-universalk9-mz.SPA.151-4.M4.bin`. Then run `copy flash tftp` and enter the source filename, the server address, and the destination filename. Press Enter at the destination prompt to keep the original name:

```text
R1#show flash
System flash directory:
File Length Name/status
5 728 Backup-1
3 33591768 c2900-universalk9-mz.SPA.151-4.M4.bin
2 28282 sigdef-category.xml
1 227537 sigdef-default.xml
[33848315 bytes used, 221895685 available, 255744000 total]
249856K bytes of processor board System flash (Read/Write)
R1#copy flash tftp
Source filename []? c2900-universalk9-mz.SPA.151-4.M4.bin
Address or name of remote host []? 10.10.10.10
Destination filename [c2900-universalk9-mz.SPA.151-
4.M4.bin]?
```

#### Delete the image and reload

This lab deletes the IOS image to simulate a lost or corrupted file. After the reload, the router finds no bootable image and stops at the `rommon 1 >` prompt:

```text
R1#delete flash:c2900-universalk9-mz.SPA.151-4.M4.bin
Delete filename [c2900-universalk9-mz.SPA.151-4.M4.bin]?
Delete flash:/c2900-universalk9-mz.SPA.151-4.M4.bin?
[confirm]
R1#reload
Proceed with reload? [confirm]
Boot process failed...
The system is unable to boot automatically. The BOOT
environment variable needs to be set to a bootable
image.
rommon 1 >
```

#### Set the ROMMON variables

ROMMON doesn't read the IOS configuration, so it doesn't know the router's IP address or where the TFTP server is. You supply that information with environment variables. Set each one with `VARIABLE=value`:

| Variable          | Value in this example                   | Purpose                                     |
| ----------------- | --------------------------------------- | ------------------------------------------- |
| `IP_ADDRESS`      | `10.10.10.1`                            | IP address the router uses for the download |
| `IP_SUBNET_MASK`  | `255.255.255.0`                         | Subnet mask for `IP_ADDRESS`                |
| `DEFAULT_GATEWAY` | `10.10.10.1`                            | Gateway to reach a server on another subnet |
| `TFTP_SERVER`     | `10.10.10.10`                           | Address of the TFTP server                  |
| `TFTP_FILE`       | `c2900-universalk9-mz.SPA.151-4.M4.bin` | Image filename on the TFTP server           |

The TFTP server is on the router's own subnet, so the router reaches it directly and doesn't use the gateway. This example sets `DEFAULT_GATEWAY` to the router's own address.

#### Download the image with tftpdnld

Run `tftpdnld`. ROMMON lists the variables so you can check them, then warns that the command erases all data on flash. Enter `y` to continue:

```text
rommon 2 > IP_ADDRESS=10.10.10.1
rommon 3 > IP_SUBNET_MASK=255.255.255.0
rommon 4 > DEFAULT_GATEWAY=10.10.10.1
rommon 5 > TFTP_SERVER=10.10.10.10
rommon 6 > TFTP_FILE=c2900-universalk9-mz.SPA.151-4.M4.bin
rommon 7 > tftpdnld
IP_ADDRESS: 10.10.10.1
IP_SUBNET_MASK: 255.255.255.0
DEFAULT_GATEWAY: 10.10.10.1
TFTP_SERVER: 10.10.10.10
TFTP_FILE: c2900-universalk9-mz.SPA.151-4.M4.bin
Invoke this command for disaster recovery only.
WARNING: all existing data in all partitions on flash will
be lost!
Do you wish to continue? y/n: [n]: y
```

#### Boot the restored image

After the download finishes, run `reset` to restart the router. The router boots the restored IOS image from flash:

```text
rommon 8 > reset
```

### Upgrade the IOS image on a switch

To upgrade a switch, copy the new IOS image from a TFTP server to flash, point the switch at the new image, and reload. Run `show version` before and after the upgrade to confirm which version the switch runs.

These are the general steps:

1. Check the current IOS version with `show version`.
2. Copy the new image from the TFTP server to flash with `copy tftp flash`.
3. Set the image the switch boots with `boot system`.
4. Save the configuration with `copy run start`.
5. Reload the switch.
6. Confirm the new version with `show version`.

Run `show version` to see which IOS version the switch runs now:

```text
SW1>en
SW1#sh version
```

Run `copy tftp flash` and enter the TFTP server address and the image filename. Press Enter at the destination prompt to keep the same filename in flash:

```text
SW1#copy tftp flash
Address or name of remote host []? 10.10.10.10
Source filename []? c2960-lanbasek9-mz.150-2.SE4.bin
Destination filename [c2960-lanbasek9-mz.150-2.SE4.bin]? 
```

If flash holds more than one image, use the `boot system` command to tell the switch which one to load. Save the configuration with `copy run start` so the `boot system` command persists through the reload. Then reload the switch:

```text
SW1#config t
SW1(config)#boot system c2960-lanbasek9-mz.150-2.SE4.bin
SW1(config)#end
SW1#copy run start
SW1#reload
```

After the reload, `show version` confirms that the switch runs Version 15.0(2)SE4, the image you copied:

```text
SW1>en
SW1#show version
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
...
```
