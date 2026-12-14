+++
title = 'DHCP and DNS'
date = '2026-11-27T21:55:34-05:00'
weight = 140
draft = false
+++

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
