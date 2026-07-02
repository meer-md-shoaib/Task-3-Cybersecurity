<div align="center">

# 🛡️ Task 3 – Wireshark Packet Analysis

### Alfido Tech Cybersecurity Internship

![Wireshark](https://img.shields.io/badge/Wireshark-Network%20Analysis-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-11-0078D6?style=for-the-badge&logo=windows)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Internship](https://img.shields.io/badge/Internship-AlfidoTech-orange?style=for-the-badge)

---

### 🔍 Live Network Packet Capture & Protocol Analysis using Wireshark

</div>

---

# 📖 Overview

This project demonstrates live network packet capture and protocol analysis using **Wireshark**.

The objective was to inspect real-time network traffic, analyze packet structures, observe TCP connection establishment, identify commonly used protocols, and detect unusual network events.

The analysis was performed on my own Windows 11 system using a Wi-Fi network in a safe environment for educational purposes.

---

# 🎯 Objectives

- Capture live network traffic
- Analyze HTTP communication
- Inspect DNS queries and responses
- Observe the TCP Three-Way Handshake
- Analyze ARP requests and replies
- Inspect encrypted TLS traffic
- Detect unusual TCP packets
- Understand packet structures and protocol behavior

---

# 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Wireshark | Packet Capture & Analysis |
| Npcap | Packet Capture Driver |
| Windows 11 | Host Operating System |
| Google Chrome | Traffic Generation |

---

# 🌐 Protocols Captured

| Protocol | Description |
|-----------|-------------|
| 🌍 HTTP | Web communication |
| 🌐 DNS | Domain Name Resolution |
| 🔄 TCP | Reliable Transport Protocol |
| 🔐 TLS | Secure HTTPS Communication |
| 📡 ARP | Address Resolution Protocol |

---

# 🔍 Display Filters Used

| Filter | Purpose |
|---------|----------|
| `http` | HTTP Requests & Responses |
| `dns` | DNS Queries & Responses |
| `tcp` | TCP Communication |
| `arp` | ARP Packets |
| `tls` | TLS Encrypted Traffic |
| `tcp.flags.reset==1` | TCP Reset Packets |

---

# 📸 Analysis Screenshots

## 🌍 HTTP Traffic

![HTTP](HTTP%20Traffic.png)

---

## 🌐 DNS Traffic

![DNS](DNS%20Traffic.png)

---

## 🔄 TCP Three-Way Handshake

![TCP](TCP%20Three-Way%20Handshake.png)

---

## 📡 ARP Packets

![ARP](ARP%20Packets.png)

---

## 🔐 TLS Encrypted Traffic

![TLS](TLS%20Encrypted%20Traffic.png)

---

## ⚠️ Suspicious Packet Analysis

![Suspicious](Suspicious%20Packets.png)

---

# 📊 Key Findings

✅ Successfully captured HTTP traffic

✅ DNS queries and responses analyzed

✅ TCP Three-Way Handshake identified

✅ Packet structure and TCP flags inspected

✅ ARP request and reply packets observed

✅ TLS encrypted traffic analyzed

✅ TCP Reset packets identified during analysis

✅ No malicious traffic detected during capture

---

# ⚠️ Risk Assessment

| Risk Level | Findings |
|------------|----------|
| 🔴 High | None |
| 🟠 Medium | None |
| 🟢 Low | Normal TCP Reset packets |
| 🔵 Informational | HTTP, DNS, ARP and TLS traffic observed |

---

# 💡 Recommendations

- Monitor network traffic regularly.
- Analyze DNS activity for suspicious domains.
- Inspect TCP Reset packets when frequent.
- Prefer HTTPS communication whenever possible.
- Perform routine packet analysis for security monitoring.

---

# 📁 Repository Structure

```text
Task-3-Cybersecurity
│
├── README.md
├── Task3_Wireshark_Analysis_Report.pdf
├── task3_capture.pcapng
│
├── HTTP Traffic.png
├── DNS Traffic.png
├── TCP Three-Way Handshake.png
├── ARP Packets.png
├── TLS Encrypted Traffic.png
└── Suspicious Packets.png
```

---

# 📚 Learning Outcomes

- Packet Capture
- Protocol Analysis
- TCP/IP Networking
- DNS Resolution
- HTTP Communication
- TLS Inspection
- Network Troubleshooting
- Wireshark Filtering

---

# 🎓 Internship Information

**Intern:** Meer Mohammed Shoaib

**Candidate ID:** IS-2026-9126

**Domain:** Cybersecurity Internship

**Organization:** Alfido Tech

---

# ⭐ Conclusion

This project provided practical experience in capturing and analyzing live network traffic using Wireshark. Multiple network protocols including HTTP, DNS, TCP, ARP, and TLS were successfully identified and analyzed.

The exercise improved understanding of packet structures, TCP connection establishment, encrypted communication, and network monitoring techniques commonly used in cybersecurity.

---

<div align="center">

### ⭐ If you found this repository useful, consider giving it a star!

Made with ❤️ by **Meer Mohammed Shoaib**

</div>