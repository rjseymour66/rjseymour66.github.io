+++
title = 'IPv6'
date = '2026-11-27T21:55:34-05:00'
weight = 130
draft = false
+++

## Assign IPv6 addresses to router interfaces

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

## Generate the interface ID with EUI-64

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

## Set a static link-local address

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

## View the IPv6 routing table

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

## Set a default route on an IPv6 host

PC1 and PC2 are routers that act as hosts, so they need a default route to reach prefixes beyond their own link. Run `ipv6 route ::/0 <next-hop>` in global configuration mode. `::/0` is the IPv6 default route and matches every destination. Set the next hop to the global unicast address of the router interface on the host's link.

PC1 is on `2001:db8:0:0::/64`, so its next hop is R1's F0/1 address:

```text
PC1(config)#ipv6 route ::/0 2001:db8::1
```

PC2 is on `2001:db8:0:3::/64`, so its next hop is R3's F0/1 address:

```text
PC2(config)#ipv6 route ::/0 2001:db8:0:3::1
```

## Enable IPv6 routing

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

## Add static IPv6 routes

To add a static IPv6 route, run `ipv6 route <prefix>/<length> <next-hop>` in global configuration mode. R1 reaches `2001:db8:0:2::/64` and `2001:db8:0:3::/64` through R2. The next hop for both routes is R2's F0/0 address, `2001:db8:0:1::2`, on the link that R1 and R2 share:

```text
R1(config)#ipv6 route 2001:db8:0:2::/64 2001:db8:0:1::2
R1(config)#ipv6 route 2001:db8:0:3::/64 2001:db8:0:1::2
```

You can also use a link-local address as the next hop. Link-local addresses aren't unique across links, so you must also name the exit interface, for example `ipv6 route 2001:db8:0:2::/64 f0/0 fe80::2`.
