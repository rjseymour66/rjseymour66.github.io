+++
title = 'Discovery and troubleshooting'
date = '2026-11-27T21:55:34-05:00'
weight = 120
draft = false
+++

## Discover neighbors with CDP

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

## Troubleshoot an unreachable host

To troubleshoot an unreachable host:

1. Run `ping` to confirm that the host is unreachable.
2. Run `traceroute` to find the router where the path fails.
3. On that router, run `show ip interface brief` to check interface status.
4. Fix the fault. For example, run `no shutdown` on an interface that's shut down.
5. Run `traceroute` again to confirm that the router forwards traffic.
6. If a ping by hostname fails, check the `Translating` line for the DNS server address.
7. Replace a wrong DNS server with `no ip name-server` and `ip name-server`.
8. Ping the host by hostname to confirm the fix.

### Isolate the fault and check each layer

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

### Example: Restore R3's connection to the DNS server

#### Confirm that the host is unreachable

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

#### Find where the path fails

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

#### Bring up the interface on R2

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

#### Verify the path with traceroute

Run `traceroute` from R3 again. R2 no longer returns `!H`, so it now forwards the probes toward 10.10.10.0/24.

```text
R3#traceroute 10.10.10.10
Type escape sequence to abort.
Tracing the route to 10.10.10.10

  1   10.10.20.2      0 msec    0 msec    0 msec    
  2   *     *     *     
  3   *     *     0 msec
```

#### Fix the DNS server on R3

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

## Fix a missing static route

To fix a missing static route:

1. On the router that can't reach the network, run `show ip route static` to confirm that the route is missing.
2. Find the neighbor router that has a route to the network.
3. Run `ip route <network> <mask> <next-hop>` to add a static route that points to that neighbor.
4. Run `show ip route static` again to confirm that the router added the route.

### How routers forward packets hop by hop

Each router forwards a packet based only on its own routing table. When a packet arrives, the router looks for a route that matches the destination. If it finds one, it sends the packet to that route's next hop, and the next router repeats the same lookup. If it finds no match and has no **gateway of last resort** (a default route), it drops the packet.

A router can't pass a packet to a neighbor and let the neighbor work out the path. It sends the packet to a neighbor only when a route in its own table points there. With static routing, routers don't share routes with each other, so a neighbor's route doesn't help until you add a matching route on this router. You can mix static and dynamic routes on the same router. In this lab, the routers use only static routes, so you add the missing route by hand.

### Example: Add R3's route to 10.1.2.0/24

#### Confirm that the route is missing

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

#### Find the router that has the network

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

#### Add the static route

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
