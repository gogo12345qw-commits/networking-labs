# Networking & Packet Analysis Labs — Jihad Qanadilo

Hands-on networking and traffic analysis labs built with **Cisco IOS**, **Cisco Packet Tracer**, and **Wireshark**. Each lab documents the topology, step-by-step configuration, verification commands, and final outcome.

---

## 📂 Labs Included

| # | Lab | Focus & Outcome | Tools |
|---|-----|-----------------|-------|
| 01 | [VLAN Segmentation & Router-on-a-Stick](./01-vlan-configuration/README.md) | Isolated `VLAN 2` and `VLAN 3` across a 3-tier STP switch topology and enabled inter-VLAN routing via 802.1Q subinterfaces. | Cisco IOS, Packet Tracer |
| 02 | [Dynamic Routing with RIPv2](./02-rip-routing/README.md) | Configured RIPv2 across 5 routers and verified dynamic route propagation and equal-cost paths via `show ip rip database`. | Cisco IOS, Packet Tracer |
| 03 | [Single-Area OSPF Multi-Access Routing](./03-ospf-routing/README.md) | Configured OSPF Area 0 across 6 routers on a multi-access broadcast segment and verified LSDB + `FULL/DR` adjacencies. | Cisco IOS, Packet Tracer |
| 04 | [Wireshark Packet & Traffic Analysis](./04-wireshark-traffic-analysis/README.md) | Applied 19 display filters across IP, port, HTTP, TCP flag (`SYN`/`RST`), wireless beacon, and Ethernet broadcast/MAC layers. | Wireshark |
