+++
title = 'NAT'
date = '2026-11-27T21:55:34-05:00'
weight = 160
draft = false
+++

## Configure static NAT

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

## Configure dynamic NAT with a pool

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

## Configure PAT with a pool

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

## Remove a NAT configuration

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
