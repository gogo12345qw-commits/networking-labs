# Lab 04 — Wireshark Packet & Traffic Analysis

**Tools:** Wireshark  
**Focus:** Display filters, IP/host traffic isolation, protocol inspection (TCP, UDP, mDNS), and bidirectional conversation analysis.

---

## Key Filters Practiced
- **All traffic to/from host:** `ip.addr == 192.168.1.102`
- **Destination-only traffic:** `ip.dst == 192.168.1.102` (identifying inbound traffic from external IPs)
- **Source-only traffic:** `ip.src == 192.168.1.102` (inspecting outbound TCP/443, UDP, and local mDNS queries)
- **IP range filtering:** `ip.addr >= 192.168.1.102 and ip.addr <= 108.177.15.188`
- **Direct host-to-host conversation:** `ip.addr == 192.168.1.102 and ip.addr == 108.177.15.188`

---

## Capture & Analysis Screenshots

![Wireshark Screenshot 1](./screenshots/screenshot_01.png)
![Wireshark Screenshot 2](./screenshots/screenshot_02.png)
![Wireshark Screenshot 3](./screenshots/screenshot_03.png)
![Wireshark Screenshot 4](./screenshots/screenshot_04.png)
![Wireshark Screenshot 5](./screenshots/screenshot_05.png)
![Wireshark Screenshot 6](./screenshots/screenshot_06.png)
![Wireshark Screenshot 7](./screenshots/screenshot_07.png)
![Wireshark Screenshot 8](./screenshots/screenshot_08.png)
![Wireshark Screenshot 9](./screenshots/screenshot_09.png)
![Wireshark Screenshot 10](./screenshots/screenshot_10.png)
