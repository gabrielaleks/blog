+++
author = "Gabriel Aleksandravicius"
title = "Generic Receive Offload: How the Linux Kernel Bundles Packets to Reduce CPU Load"
date = "2026-12-18"
summary = "Understanding Generic Receive Offload in Linux: how the kernel bundles packets of the same flow, splits them again before they leave, why TCP and UDP are treated differently and how the standard and fraglist bundles differ."
tags = [
  "networking",
  "linux",
  "openwrt",
  "tcp",
  "udp",
  "embedded",
]
categories = [
  "guide"
]
+++

## Table of Contents
- [Table of Contents](#table-of-contents)
- [Context](#context)
- [How GRO builds a bundle](#how-gro-builds-a-bundle)
- [Splitting the bundle](#splitting-the-bundle)
- [TCP vs UDP](#tcp-vs-udp)
- [Types of bundles: standard vs fraglist](#types-of-bundles-standard-vs-fraglist)
- [Wrap-up](#wrap-up)
- [References](#references)

## Context

When a packet passes through your AP (access point), the kernel runs a list of steps on it, such as:
- Connection tracking: find which connection the packet belongs to, using its addresses and ports.
- Firewall: check the packet against the rules and decide whether to accept or drop it.
- Routing: look up the destination IP address to choose the outgoing interface and next hop.
- NAT: replace the phone's private source address and port with the AP's public address.
- QoS: classify the packet, mark its DSCP label and queue it in the right priority queue before it's sent.

Each step looks mostly at the header: addresses, ports, the DSCP label, etc. Reading a header costs about the same whether the packet carries 100 bytes or 1400. So the cost grows with the number of packets.

A 100 Mbit/s upload in packets of about 1200 bytes is about 10,000 packets per second. At 1 Gbit/s, which Wi-Fi 7 can do, it's about 100,000 per second. Every step above runs that many times per second on your AP's small CPU.

The idea of GRO (Generic Receive Offload) is to optimize this process. When packets of the same flow (same addresses and ports) arrive close together, GRO ties them into one bundle as they enter the AP. The steps then run once per bundle instead of once per packet. With bundles of 3 packets, the header work drops to about a third.

Breaking **GRO** down:
- Generic: GRO is one framework in the kernel's core, shared by all drivers and protocols, rather than per-driver code.
- Receive: GRO happens where packets come in.
- Offload: in networking, "offload" means moving work from the CPU to the network card. GRO doesn't do this - it reduces the CPU's per-packet work, but it doesn't offload anything. The name comes from LRO (Large Receive Offload), which it replaced. LRO was done either by the card or in software by each driver, and it merged packets loosely: it threw away header details, so a bundle couldn't be split back exactly into the packets that arrived. That broke routers and bridges, which must send out what came in. GRO's merge rules are strict so that the bundle can always be split back exactly.

{{< figure src="/images/generic-receive-offload-how-the-linux-kernel-bundles-packets-to-reduce-cpu-load/flows-and-bundles.png" alt="Flows and Bundles" caption="A bundle's trip through the router.">}}

## How GRO builds a bundle

Imagine a situation where your phone is uploading data to the internet. The AP's radio receives packets and signals the CPU through an interrupt. The kernel then collects a batch from the driver (up to 64 packets in one pass). This is the driver's poll and the mechanism is called NAPI. Each packet in the batch goes through GRO before anything else on the AP sees it.

GRO keeps a short list of open bundles for each receive queue (at most 8). For each packet that arrives, it asks one question: is there an open bundle this packet may join? If so, then the packet gets added to the bundle. If not, then the packet starts a new bundle of its own. In detail, packets may join a bundle if these conditions are met:
- Same flow: same ethernet header, same protocol, same source and destination addresses, same ports.
- Same IP header details: same TTL, same DSCP label, etc. 
- In order: the segment's sequence number is exactly the next one the bundle expects. A lost or reordered segment can't join.
- Same size: every segment except the last has the same size. A smaller segment may join, but only as the last one.
- Same TCP header details: same ACK number, identical TCP options, and no special flags (SYN, RST, URG, CWR).
- Room left: a bundle stops growing at about 64 KB.

`eth_gro_receive()` checks the MAC header. `inet_gro_receive()` checks the IP addresses and protocol. `tcp_gro_receive()` checks the ports and the TCP rules above.

An arriving packet of the same flow that can't join because it didn't meet one of the conditions above closes that flow's bundle. By default, a bundle only contains packets that arrived in the **same batch**: GRO doesn't wait for packets that might come later, and bundles are closed at the end of the poll.

## Splitting the bundle

The GRO bundle moves through the AP as one big packet: it contains the first packet's headers followed by all the payloads. It also has a small "note" that works as a recipe for undoing the merge. This note indicates the **bundle type** (e.g. "TCP over IPv4"), the **segment size** (how many bytes of payload each original packet had) and the **number of segments** in the bundle.

When it's time to split the bundle, the kernel cuts it into pieces of the segment size. It then gives each piece a copy of the bundle's headers and fixes the fields that must differ from packet to packet: the IP total length, IP ID and IP checksum, TCP sequence number, TCP checksum and the PSH and FIN flags. Everything else is copied, since it's the same: addresses, ports, TTL and DSCP.

If something on the way changed the bundle's header, this modification propagates to every packet. For example, NAT rewriting the source address or QoS marking the DSCP are all done once, on the bundle, and then are copied to all pieces.

Note that this holds for the **standard bundle**. There's a second type, called **fraglist**, that behaves differently. A fraglist bundle keeps every packet whole, with its own header. Only the MAC header, addresses and ports are copied from the first packet. Every other field, such as the TTL and the DSCP, stays as it was when that packet arrived. So a change made to the bundle, like a lower TTL or a new DSCP mark, reaches only the first packet.

And where does the split happen?

Since the point of using GRO is to save work, the kernel keeps the packets in a bundle for as long as it can. Usually this means until the very end. Some options:
- At the outgoing device: before handing the packet to the driver, the kernel checks whether the device can take a bundle. If it can, the network card cuts the bundle itself (a process called **TSO, TCP Segmentation Offload**, which is a real hardware offload). If it can't, the kernel cuts the bundle in software before sending (a process called **GSO, Generic Segmentation Offload**, which isn't really an offload, just like GRO).
- Earlier, when a step needs single packets. The usual example is a traffic shaper: to pace traffic precisely, it splits bundles as they enter its queue.
- Never, when the AP itself is the destination.

There's a trade-off to take into consideration. Splitting costs per-packet work, just like bundling did. However, it runs only once and (usually) at the end. Every step before it ran once per bundle. So, the earlier a bundle gets split, the less GRO saves.

## TCP vs UDP

TCP is a byte stream. The program on the other end doesn't care how the bytes it is reading were cut into segments. For the AP itself, this means that the TCP stack takes the bundle as one large segment and the program never notices. For forwarded traffic, the bundle is split back exactly before it leaves the AP, so it also doesn't notice anything. Because of all that, TCP GRO is **on by default** in Linux.

UDP, on the other hand, sends datagrams, which are separate messages by definition. Suppose the sender sends "HELLO" and then "WORLD" as two datagrams. The receiver gets exactly two reads: "HELLO", then "WORLD". Every read returns one whole datagram, never half of one and never two glued together. Programs that use UDP rely on that promise. For example, a video call app expects each read to be one piece of a frame, with its own small header at the start. If 4 datagrams arrive and GRO bundles them together, the program would treat them as one message: read the header of the first, then take the other three as part of its data. The result is garbage. That's why UDP GRO is **off by default** in Linux. However, it is allowed where the boundaries are sure to survive: either by the program asking for GRO to be used (using the `UDP_GRO` socket option) or, for forwarded traffic, when a per-device switch turns it on, because the bundle is split back into separate datagrams before it leaves the AP.

## Types of bundles: standard vs fraglist

{{< figure src="/images/generic-receive-offload-how-the-linux-kernel-bundles-packets-to-reduce-cpu-load/standard-vs-fraglist-bundles.png" alt="Standard vs Fraglist bundles" caption="Standard vs fraglist bundles">}}

A few paragraphs above I glossed over the differences between the two existing types of bundles. Let's now look at them with more attention.

For a **standard bundle**, the kernel keeps only the first packet's header and attaches the payloads of the others, so their headers are thrown away. When splitting, the kernel recreates every packet with a copy of the bundle's header and fixes the per-packet fields (lengths, ids, sequence numbers).

For a **fraglist bundle**, the kernel chains the whole packets, headers included, onto a list behind the first one. The headers are not touched. When splitting, the kernel simply unchains them. Each packet gets the first packet's MAC header plus its addresses and ports if NAT changed them.

Fraglist's benefit is that it makes bundling cheaper at both ends: merging is just linking a packet onto the list and splitting is just unlinking. At no point are headers dropped or packets rebuilt. Only if NAT changed the addresses or ports does the kernel copy them to each packet. This matters most on a router, where every bundle must be split again before it leaves. The price, though, is that any other change made to the bundle reaches only the first packet.

To see which kind your AP uses, run `ethtool -k <dev>` on the receiving device. Two switches matter: `rx-gro-list` (fraglist) and `rx-udp-gro-forwarding` (standard bundles for forwarded UDP). Which kind of bundle a packet ends up in depends on the protocol, on those switches and on whether a program on the AP is waiting for it:
- TCP: standard bundle by default. With `rx-gro-list` on, forwarded TCP becomes fraglist. TCP for a program on the AP itself stays standard.
- UDP for a program on the AP: no GRO by default. If the program asks for it with `UDP_GRO`, it's a standard bundle. With `rx-gro-list` on, it's bundled as fraglist and split again before the program reads it.
- Forwarded UDP: no GRO by default. With `rx-udp-gro-forwarding` on, it's a standard bundle. With `rx-gro-list` on, it's fraglist, and fraglist wins if both switches are on.

`rx-gro-list` is off by default in Linux. OpenWrt, however, turns it on for every device. So on an OpenWrt router, most forwarded traffic is bundled as fraglist.

## Wrap-up

GRO is very useful as it trades per-packet work for per-bundle work. Packets of the same flow arriving together are grouped into one bundle at arrival, every step in the middle runs once per bundle and the bundle is split back into packets before it leaves. Routers can use it safely since it follows strict merge rules, making sure that only packets with identical headers can be bundled together.

We saw that TCP is always safe to bundle as it is a byte stream. On the other hand, UDP is not, because its message boundaries matter, so it only gets bundled when a program or a device setting allows it.

Finally, we talked about the two different forms a bundle can take. While a modification to a fraglist bundle reaches only its first packet, on a standard bundle it will eventually be propagated to the other packets when splitting the bundle. This is important to know: if something on your AP rewrites packet headers, verify which bundle type your AP uses before trusting every packet to get the change.

## References
- LR-Link - GRO: https://lr-link.com/glossary/gro/
- LWN.net - Generic Receive Offload: https://lwn.net/Articles/358910/
- Wikipedia - TCP offload engine: https://en.wikipedia.org/wiki/TCP_offload_engine
- OneUptime - How to Enable Generic Receive Offload (GRO) and TCP Segmentation Offload (TSO): https://oneuptime.com/blog/post/2026-03-20-enable-gro-tso-linux-network/view
- Zenn.dev - Understanding the Segmentation Offload in Linux Virtual Devices: https://zenn.dev/yutarohayakawa/articles/eafcc91dc290ab