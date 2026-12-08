# Lab 04 — Wireshark Packet & Traffic Analysis

**Tools:** Wireshark  
**Focus:** Writing display filters to isolate host communications, detect cleartext/legacy protocols, inspect TCP handshakes and resets, and filter Layer 2 frames.

---

## 1. Objective
Practice isolating specific traffic patterns in live/captured network traces using Wireshark display filters—from IP-level and subnet-level filtering down to TCP flags, HTTP host tracking, and MAC-layer broadcast/multicast frames.

---

## 2. Step-by-Step Filter Walkthrough

### Part A — IP Address & Subnet Filtering
| Step | Display Filter | Goal & Observed Outcome |
|------|----------------|-------------------------|
| 1 | `ip.addr == 192.168.1.102` | Display all packets where `192.168.1.102` is either source or destination. |
| 2 | `ip.dst == 192.168.1.102` | Isolate **inbound** traffic to `192.168.1.102` (observed external sources `142.251.127.101`, `71.18.255.147`, `108.177.15.188`). |
| 3 | `ip.src == 192.168.1.102` | Isolate **outbound** requests over TCP/443 (e.g., to `46.43.65.146`), UDP, and local mDNS discovery queries. |
| 4 | `ip.addr >= 192.168.1.102 and ip.addr <= 108.177.15.188` | Filter packets falling within a specified IP address range. |
| 5 | `ip.addr == 192.168.1.102 and ip.addr == 108.177.15.188` | Isolate bidirectional traffic exclusively between `192.168.1.102` and `108.177.15.188`. |
| 6 | `!(ip.addr == 192.168.1.102)` | Exclude all traffic involving `192.168.1.102` to inspect background network activity. |
| 7 | `ip.addr == 192.168.1.0/24` | Capture all active hosts across the entire `192.168.1.0/24` subnet. |

<details>
<summary>📸 View Part A Screenshots (Steps 1–7)</summary>

| Step 1 (`ip.addr == 192.168.1.102`) | Step 2 (`ip.dst == 192.168.1.102`) |
|---|---|
| ![Step 1](./screenshots/step_01.png) | ![Step 2](./screenshots/step_02.png) |

| Step 3 (`ip.src == 192.168.1.102`) | Step 4 (IP Range) |
|---|---|
| ![Step 3](./screenshots/step_03.png) | ![Step 4](./screenshots/step_04.png) |

| Step 5 (Bidirectional Pair) | Step 6 (Exclude Host) |
|---|---|
| ![Step 5](./screenshots/step_05.png) | ![Step 6](./screenshots/step_06.png) |

| Step 7 (`192.168.1.0/24` Subnet) | |
|---|---|
| ![Step 7](./screenshots/step_07.png) | |

</details>

---

### Part B — Port, Application & Timestamp Filtering
| Step | Display Filter | Goal & Observed Outcome |
|------|----------------|-------------------------|
| 8 | `tcp.port == 25` | Check for unencrypted SMTP traffic on TCP port 25 (`No packet matched` — none active). |
| 9 | `tcp.dstport == 23` | Check for inbound/outbound cleartext Telnet connection attempts (port 23). |
| 10 | `ip.addr == 192.168.1.102 and tcp.port == 25` | Check specifically for SMTP traffic from/to `192.168.1.102`. |
| 11 | HTTP host filter (`google.com`) | Track HTTP requests directed to a specific domain. |
| 12 | Frame timestamp filter | Show packets captured after a specific date/time threshold. |

<details>
<summary>📸 View Part B Screenshots (Steps 8–12)</summary>

| Step 8 (`tcp.port == 25`) | Step 9 (`tcp.dstport == 23`) |
|---|---|
| ![Step 8](./screenshots/step_08.png) | ![Step 9](./screenshots/step_09.png) |

| Step 10 (Host + Port 25) | Step 11 (HTTP Domain) |
|---|---|
| ![Step 10](./screenshots/step_10.png) | ![Step 11](./screenshots/step_11.png) |

| Step 12 (Time Filter) | |
|---|---|
| ![Step 12](./screenshots/step_12.png) | |

</details>

---

### Part C — TCP Flags, Wireless & Layer 2 Frames
| Step | Focus | Goal & Observed Outcome |
|------|-------|-------------------------|
| 13 | TCP `SYN` flag | Isolate TCP handshake initiations (e.g., frame `33081` from `192.168.1.102` → `50.85.242.216:443`). |
| 14 | Initial connection requests (`SYN` without `ACK`) | Detect new session starts and potential port-scanning behavior. |
| 15 | Wi-Fi Beacon frames | Inspect wireless Access Point beacon advertisements. |
| 16 | Ethernet Broadcast (`ff:ff:ff:ff:ff:ff`) | Identify Layer 2 broadcast traffic such as ARP requests. |
| 17 | Multicast & Broadcast frames | Isolate all Ethernet multicast and broadcast traffic. |
| 18 | Local NIC MAC address filter | Display all Layer 2 frames sent or received by the host NIC. |
| 19 | TCP `RST` flag | Identify abruptly terminated or refused TCP sessions. |

<details>
<summary>📸 View Part C Screenshots (Steps 13–19)</summary>

| Step 13 (`SYN` Flag) | Step 14 (Initial Connection / Port Scan Detection) |
|---|---|
| ![Step 13](./screenshots/step_13.png) | ![Step 14](./screenshots/step_14.png) |

| Step 15 (Wi-Fi Beacons) | Step 16 (Ethernet Broadcast) |
|---|---|
| ![Step 15](./screenshots/step_15.png) | ![Step 16](./screenshots/step_16.png) |

| Step 17 (Multicast & Broadcast) | Step 18 (Host MAC Filter) |
|---|---|
| ![Step 17](./screenshots/step_17.png) | ![Step 18](./screenshots/step_18.png) |

| Step 19 (TCP `RST` Flag) | |
|---|---|
| ![Step 19](./screenshots/step_19.png) | |

</details>
