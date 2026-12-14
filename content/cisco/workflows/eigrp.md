+++
title = 'EIGRP'
date = '2026-11-27T21:55:34-05:00'
weight = 110
draft = false
+++

## Configure EIGRP and verify its routes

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

## View EIGRP neighbors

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

## Advertise a loopback interface with EIGRP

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

## Make an interface passive in EIGRP

Run `passive-interface <interface>` under the EIGRP process to stop EIGRP from sending hellos on an interface. A **passive interface** can't form an EIGRP adjacency, but EIGRP still advertises the interface's subnet if a `network` command matches it. Use it on interfaces where no EIGRP neighbors should exist, such as a loopback.

```text
R1(config)#router eigrp 100
R1(config-router)#passive-interface loopback0
R1(config-router)#passive-interface f1/1
%DUAL-5-NBRCHANGE: IP-EIGRP 100: Neighbor 10.0.3.2 (FastEthernet1/1) is down: holding time expired
```

R1 stops exchanging hellos on Fa1/1, so its adjacency with 10.0.3.2 goes down when the hold timer expires.

## Advertise internal networks only with EIGRP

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

## Remove RIP and EIGRP from a router

To remove a routing protocol, add `no` before the command that started it. RIP runs a single process with no number, so `no router rip` is enough. EIGRP needs the AS number you configured. Each command deletes the protocol's configuration, including its `network` statements, and removes the routes the router learned from that protocol:

```text
R5(config)#no router rip
R5(config)#no router eigrp 100
```
