+++
title = 'OSPF'
date = '2026-11-27T21:55:34-05:00'
weight = 100
draft = false
+++

## Enable OSPF on a router

**Open Shortest Path First (OSPF)** is an open-standard link-state routing protocol. Two commands enable OSPF on R2 and add its interfaces to a single area:

- `router ospf 1` starts OSPF process 1 and enters router configuration mode. The **process ID** is locally significant, so it doesn't have to match on neighboring routers.
- `network 10.0.0.0 0.255.255.255 area 0` enables OSPF on every interface with an address that starts with 10, and places those interfaces in area 0. The second value is a **wildcard mask**, not a subnet mask: a 0 bit must match and a 1 bit can be anything. **Area 0** is the backbone area.

```text
R2(config)#router ospf 1
R2(config-router)#network 10.0.0.0 0.255.255.255 area 0
```

## View the OSPF link-state database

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

## Set the OSPF reference bandwidth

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

## Find the DR and BDR on a segment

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

## Make a router the DR with OSPF priority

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

## Set the OSPF router ID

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

## Load-balance OSPF routes with interface cost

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

## Stop OSPF hellos toward the default gateway

Run `passive-interface <interface>` under the OSPF process on the interface that faces the internet. OSPF stops sending hellos out that interface, so it never forms an adjacency with the ISP router and never sends it your internal routes. OSPF still advertises the interface's subnet to your internal routers if a `network` command matches it. In this example, R4 connects to the internet on Fa1/1 (203.0.113.0/24). The `network` command adds that subnet to area 0, so the internal routers learn a route to the ISP link.

```text
R4(config)#router ospf 1
R4(config-router)#passive-interface f1/1
R4(config-router)#network 203.0.113.0 0.0.0.255 area 0
```

The order of the two commands doesn't matter. Without `passive-interface f1/1`, the `network` command would also make R4 send hellos out Fa1/1 to the ISP.

## Advertise a default route with OSPF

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

## Enable OSPF on Layer 3 switches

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

## Remove OSPF from a router

To stop running OSPF on a router, add `no` before the command that started the process. The process ID must match the one you configured. Removing the process also deletes every command under it, such as its `network` statements. The router drops its OSPF neighbor adjacencies and removes its OSPF-learned routes from the routing table:

```text
R3(config)#no router ospf 1
```
