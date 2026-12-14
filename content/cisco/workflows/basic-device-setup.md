+++
title = 'Basic device setup'
date = '2026-11-27T21:55:34-05:00'
weight = 10
draft = false
+++

## Set the hostname and assign an interface IP address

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

## Assign a management IP address to a switch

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

## Set a default gateway on a router or switch

A device can send traffic directly only to hosts in its own connected subnets. To reach any other subnet, it needs a route or a default gateway. Without one, the device can't reply to a host on another subnet, so remote management and pings from other subnets fail. Layer 2 switches and routers set the default gateway with different commands.

### Set the default gateway on a Layer 2 switch

A Layer 2 switch doesn't route, so it has no routing table to hold a default route. Run `ip default-gateway <address>` in global configuration mode instead. The address must be a router in the same subnet as the switch's management SVI. In this example, SW1's management address is 10.10.10.10/24, and its gateway is R2 at 10.10.10.2. To verify the setting, run `show running-config | include default-gateway`.

```text
SW1(config)#ip default-gateway 10.10.10.2
SW1(config)#do sh running-config | include default-gateway
ip default-gateway 10.10.10.2
```

A Layer 2 switch holds only one default gateway. If you run `ip default-gateway` again with a different address, the new address replaces the old one. To protect the switch against a gateway failure, point it at a **virtual IP address** that two routers share with a **first hop redundancy protocol (FHRP)**, such as HSRP (Cisco-proprietary) or VRRP (open standard). If the active router fails, the standby router takes over the same address, so the switch's gateway setting doesn't change. A Layer 3 switch with IP routing enabled uses default routes, like a router.

### Set the default gateway on a router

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

## Configure HSRP for a redundant default gateway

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

## Verify that hosts use the HSRP virtual MAC address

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

## Set the HSRP priority and preemption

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

## Test HSRP failover with a continuous ping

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

## Configure a DNS server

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

## Configure a router as a DHCP server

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

## Remove a DHCP server configuration

To stop a router from acting as a DHCP server, remove the pool and the excluded addresses. Add `no` before each command you used to configure them. Run `no ip dhcp excluded-address` with the same address range you excluded, and run `no ip dhcp pool <name>` to delete the pool and all of its settings:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#no ip dhcp excluded-address 10.10.10.1 10.10.10.10
R1(config)#no ip dhcp pool ExamplePool
```

To verify, run `show running-config | section dhcp`. The output no longer includes the `ip dhcp excluded-address` or `ip dhcp pool` lines.

## Relay DHCP requests to a server on another subnet

A DHCP client sends its request as broadcast traffic, and routers don't forward broadcast traffic by default. If the DHCP server is on a different subnet than the hosts, the router drops the requests and the hosts never get an address. In this example, R1 doesn't forward requests from the hosts on 10.10.10.0/24 to the DHCP server at 10.10.20.10, so the router must relay them. Run `ip helper-address <server-address>` on the router interface that faces the hosts. The router then forwards each DHCP broadcast it receives on that interface to the server as a unicast. This example configures R1's Fa0/1, the gateway for the 10.10.10.0/24 hosts, to relay requests to the DHCP server at 10.10.20.10:

```text
R1(config)#int f0/1
R1(config-if)#ip helper-address 10.10.20.10
```

When R1 relays a request, it adds the address of the interface that received it, 10.10.10.1, to the request. The server uses that address to pick the pool for the client's subnet, so the server needs a pool for 10.10.10.0/24.

## Set the enable password and encrypt stored passwords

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

## Set the console and VTY line options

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

## Set a console password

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

## Restrict VTY access with a password and an ACL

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

## Display a banner before login

Run `banner login <delimiter>` to set a message that the router displays before the login prompt. The **delimiter** is a character that marks where the message ends. IOS prompts for the text, and you end it by entering the delimiter again. This example uses `"`:

```text
R1(config)#banner login "
Enter TEXT message.  End with the character '"'.
Authorized users only"
```

## Authenticate VTY users with a local username

A line password is shared by everyone who connects. To give each administrator their own credentials, create a local user with `username <name> secret <password>`. Then run `login local` on the VTY lines. The router then prompts for a username and password from its local database and ignores the line password:

```text
R1(config)#username admin secret Example2
R1(config)#line vty 0 15
R1(config-line)#login local
```

`secret` stores the password as a hash, the same way `enable secret` does.

## Enable SSH on a router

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

## Sync the clock with an NTP server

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

## Enable SNMP with community strings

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

## Send log messages to a syslog server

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
