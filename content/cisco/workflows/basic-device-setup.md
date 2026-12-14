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
