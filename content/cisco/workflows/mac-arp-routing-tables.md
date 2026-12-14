+++
title = 'MAC, ARP, and routing tables'
date = '2026-11-27T21:55:34-05:00'
weight = 50
draft = false
+++

## View and clear the MAC address table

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

## Configure port security on access ports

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

## View the ARP table

Run `show arp` to list the IP-to-MAC address mappings the router has learned on its connected subnets. Use this command to confirm that the router can reach a neighbor at Layer 2, such as its next-hop router or a server. The **Age (min)** column shows how many minutes ago the router learned each entry. A `-` in that column marks the router's own interface address.

```text
R1#show arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  10.10.10.1              -   0090.0CD7.0D01  ARPA   FastEthernet0/0
Internet  10.10.10.2              2   0004.9A96.A9A5  ARPA   FastEthernet0/0
Internet  10.10.10.10             2   0090.21C6.D284  ARPA   FastEthernet0/0
```

## View and add routes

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

## Remove a static route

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

## Add floating static routes as a backup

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
