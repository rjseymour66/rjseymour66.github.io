+++
title = 'Access control lists'
date = '2026-11-27T21:55:34-05:00'
weight = 100
draft = false
+++

## Filter traffic with a standard numbered ACL

An **access control list (ACL)** is an ordered list of rules that permit or deny packets. A **standard ACL** matches packets only by their source IP address. Standard numbered ACLs use the numbers 1 to 99 and 1300 to 1999.

To filter traffic with a standard ACL:

1. Run `access-list <number> {deny | permit} <source> <wildcard>` in global configuration mode for each rule. IOS adds each rule to the end of the list.
2. Enter interface configuration mode for the interface where you want to filter traffic.
3. Run `ip access-group <number> {in | out}` to apply the ACL. `in` filters packets as they arrive on the interface, and `out` filters packets as they leave it.

This example denies traffic from 10.0.2.0/24 and permits traffic from 10.0.1.0/24 as it leaves R1's Fa0/0:

```text
R1(config)#access-list 1 deny 10.0.2.0 0.0.0.255
R1(config)#access-list 1 permit 10.0.1.0 0.0.0.255
R1(config)#int f0/0
R1(config-if)#ip access-group 1 out
```

The router checks each packet against the rules from top to bottom and stops at the first match:

- **Packets from 10.0.2.0/24** match the first rule and are dropped.
- **Packets from 10.0.1.0/24** match the second rule and are forwarded.
- **Packets from any other source** match neither rule. Every ACL ends with an invisible **implicit deny**, so the router drops them too. To allow other traffic, add `access-list 1 permit any` as the last rule.

Because a standard ACL can match only the source address, place it as close to the destination as possible. If you place it near the source, it also blocks that source from reaching every other destination behind the interface.

To verify, run `show access-lists` to see the rules and how many packets matched each one. Run `show ip interface f0/0` to confirm that the ACL is applied outbound on the interface.

## Filter traffic with an extended numbered ACL

An **extended ACL** matches packets by protocol, source address, destination address, and port. That lets you block one service, like Telnet, while you allow everything else. Extended numbered ACLs use the numbers 100 to 199 and 2000 to 2699.

| | Standard ACL | Extended ACL |
| --- | --- | --- |
| **Matches on** | Source IP address only | Protocol, source IP, destination IP, and source or destination port |
| **Numbers** | 1-99 and 1300-1999 | 100-199 and 2000-2699 |
| **Example rule** | `access-list 1 deny 10.0.2.0 0.0.0.255` | `access-list 100 deny tcp 10.0.1.0 0.0.0.255 host 10.0.0.2 eq telnet` |
| **Placement** | Close to the destination | Close to the source |

Each rule uses this syntax:

```text
access-list <number> {permit | deny} <protocol> <source> <destination> [eq <port>]
```

- **Protocol:** `ip` matches every IP packet. `tcp`, `udp`, and `icmp` match one protocol.
- **Source and destination:** use `host <address>` for one address, `<address> <wildcard>` for a range, or `any` for every address.
- **eq \<port\>:** matches a destination port by number or by name, such as `telnet` for TCP port 23.

This example lets only PC1 (10.0.1.10) Telnet to R2 (10.0.0.2) and blocks Telnet to R2 from the rest of the 10.0.1.0/24 subnet. All other traffic is allowed. The ACL is applied inbound on R1's Fa1/0, the interface that faces the 10.0.1.0/24 hosts:

```text
R1(config)#access-list 100 permit tcp host 10.0.1.10 host 10.0.0.2 eq telnet
R1(config)#access-list 100 deny tcp 10.0.1.0 0.0.0.255 host 10.0.0.2 eq telnet
R1(config)#access-list 100 permit ip any any
R1(config)#int f1/0
R1(config-if)#ip access-group 100 in
```

The rules work in order:

1. **PC1 to R2 on Telnet:** permitted. This rule must come before the deny rule, because PC1 is also in 10.0.1.0/24. If the deny rule came first, it would match PC1's traffic and block it.
2. **The rest of 10.0.1.0/24 to R2 on Telnet:** denied.
3. **All other IP traffic:** permitted. Without this rule, the implicit deny at the end of the ACL would drop everything else, including pings.

Place an extended ACL as close to the source as possible. It matches the exact traffic to block, so it doesn't affect other destinations, and the router drops the traffic before it crosses the network.

To verify, test from each host. PC1 can Telnet to R2:

```text
C:\>telnet 10.0.0.2
Trying 10.0.0.2 ...Open


User Access Verification

Password: 
R2>
```

PC2 can still ping R2, because the third rule permits all other IP traffic. Its Telnet connection times out, because the second rule denies it:

```text
C:\>ping 10.0.0.2

Pinging 10.0.0.2 with 32 bytes of data:

Reply from 10.0.0.2: bytes=32 time<1ms TTL=254
Reply from 10.0.0.2: bytes=32 time<1ms TTL=254
Reply from 10.0.0.2: bytes=32 time<1ms TTL=254
Reply from 10.0.0.2: bytes=32 time<1ms TTL=254

Ping statistics for 10.0.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>telnet 10.0.0.2
Trying 10.0.0.2 ...
% Connection timed out; remote host not responding
```

On R1, run `show access-lists <number>` to see how many packets matched each rule:

```text
R1#sh access-lists 100
Extended IP access list 100
    permit tcp host 10.0.1.10 host 10.0.0.2 eq telnet (22 match(es))
    deny tcp 10.0.1.0 0.0.0.255 host 10.0.0.2 eq telnet (12 match(es))
    permit ip any any (12 match(es))
```

Each rule shows a match count, so you can confirm that the tests hit the rules you expected. The first rule counted PC1's Telnet session, the second rule counted the Telnet packets it dropped from PC2, and the third rule counted other traffic, such as PC2's pings. A rule with no matches after a test usually means the traffic didn't take the path you expected, or an earlier rule caught it first.

## Remove an ACL from an interface

To stop an ACL from filtering traffic on an interface, run `no ip access-group <number> {in | out}` in interface configuration mode. Use the same number and direction you used to apply it. This example removes ACL 100 from R1's Fa1/0:

```text
R1(config)#int f1/0
R1(config-if)#no ip access-group 100 in
```

This command only removes the ACL from the interface. The ACL itself stays in the configuration, so you can apply it again later with `ip access-group`. To delete the ACL and all of its rules, run `no access-list <number>` in global configuration mode.

To verify, run `show ip interface f1/0`. The inbound access list line shows that no ACL is set.

## Filter traffic with a named extended ACL

A **named ACL** uses a name instead of a number. The rules work the same way as in a numbered ACL, but a name like `f1/0_in` tells you where and how the ACL is applied. IOS also gives each rule in a named ACL a sequence number, so you can delete or insert a single rule without rebuilding the whole list.

To create a named extended ACL:

1. Run `ip access-list extended <name>` in global configuration mode. IOS enters named ACL configuration mode, shown by the `(config-ext-nacl)#` prompt.
2. Enter each rule without the `access-list <number>` prefix, starting with `permit` or `deny`.
3. Run `exit`, then apply the ACL to an interface with `ip access-group <name> {in | out}`.

This example rebuilds the Telnet rules from the numbered ACL workflow and adds rules for ping. It's applied inbound on R1's Fa1/0, the interface that faces the 10.0.1.0/24 hosts:

```text
R1(config)#ip access-list extended f1/0_in
R1(config-ext-nacl)#permit tcp host 10.0.1.10 host 10.0.0.2 eq telnet
R1(config-ext-nacl)#deny tcp 10.0.1.0 0.0.0.255 host 10.0.0.2 eq telnet
R1(config-ext-nacl)#permit icmp host 10.0.1.11 host 10.0.0.2 echo
R1(config-ext-nacl)#deny icmp 10.0.1.0 0.0.0.255 host 10.0.0.2 echo
R1(config-ext-nacl)#permit ip any any
R1(config-ext-nacl)#exit
R1(config)#int f1/0
R1(config-if)#ip access-group f1/0_in in
```

The rules work in order:

1. **PC1 (10.0.1.10) to R2 on Telnet:** permitted.
2. **The rest of 10.0.1.0/24 to R2 on Telnet:** denied.
3. **PC2 (10.0.1.11) pings to R2:** permitted. The `echo` keyword matches ICMP echo requests, the packets that `ping` sends.
4. **The rest of 10.0.1.0/24 pings to R2:** denied. PC1 is in 10.0.1.0/24, so PC1 can no longer ping R2.
5. **All other IP traffic:** permitted.

The result is the opposite access for each PC: PC1 can Telnet to R2 but can't ping it, and PC2 can ping R2 but can't Telnet to it.

To verify, run `show access-lists f1/0_in` to see each rule with its sequence number and match count.
