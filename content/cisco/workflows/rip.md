+++
title = 'RIP'
date = '2026-11-27T21:55:34-05:00'
weight = 90
draft = false
+++

## Configure RIP on a network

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

## Configure RIP and debug its updates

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

## Switch RIP to version 2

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

## View RIP routes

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

## View the RIP database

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

## Stop RIP updates toward the default gateway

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

## Advertise a default route with RIP

Run `default-information originate` under the RIP process on the router that connects to the ISP. That router advertises a default route to the other RIP routers, so they can reach the internet without a static default route on each one. In this example, R4 is the edge router and advertises the default route to the internal routers. RIP advertises the default route even if R4 has no default route of its own. R4 still needs one to forward that traffic to the ISP, such as `ip route 0.0.0.0 0.0.0.0 <isp-address>`.

```text
R4(config)#router rip
R4(config-router)#default-information originate
```

## Turn off debugging

Debugging uses CPU, and on a busy router the output can flood the console. Turn it off when you finish. In privileged EXEC mode, run `no debug ip rip` to turn off RIP debugging only, or run `undebug all` to turn off every active debug:

```text
R1#no debug ip rip
R1#undebug all
```
