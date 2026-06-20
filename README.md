# 🌐 Network Traffic Analysis using Wireshark (Windows)

## 📌 Project Overview
This project focuses on capturing and analyzing live network traffic using Wireshark on Windows. The goal is to understand how data flows through a network by analyzing packets and identifying DNS, HTTP, and TCP communication patterns.

The project demonstrates basic network traffic monitoring and packet-level inspection used in cybersecurity analysis.

---

## 🎯 Objectives
- Capture live network traffic using Wireshark
- Analyze DNS, HTTP, and TCP SYN packets
- Understand how client-server communication works
- Identify normal network behavior patterns
- Perform basic traffic inspection for cybersecurity learning

---

## 🛠️ Tools Used
- Wireshark (Packet Analyzer)
- Windows Operating System
- Npcap (Packet Capture Driver)
- Web Browser (for generating traffic)

---

## 📡 Methodology

1. Installed Wireshark and Npcap on Windows
2. Selected active Wi-Fi interface for packet capture
3. Started live traffic capture
4. Generated network traffic using:
   - Web browsing (Google, YouTube, etc.)
   - Search engine queries
5. Applied Wireshark filters to analyze traffic
6. Captured screenshots of different packet types
7. Documented observations and findings

---

## 🔍 Filters Used in Wireshark

### DNS Traffic Analysis

dns


### HTTP Traffic Analysis

http


### TCP SYN Packet Analysis

tcp.flags.syn == 1


### General IP Traffic

ip


---

## 📊 Key Observations

- DNS queries were observed resolving domain names such as Google and YouTube
- HTTP requests show web communication (most modern traffic uses HTTPS encryption)
- TCP SYN packets represent connection initiation between client and server
- Normal browsing generates continuous DNS and TCP traffic patterns
- No malicious or abnormal traffic was observed in this controlled environment

---

## 📸 Screenshots

The repository contains screenshots of:
- DNS packet analysis
- HTTP traffic analysis
- TCP SYN packet analysis
- Packet details view

All screenshots are stored in the `/screenshots` folder.
---

## 🧠 Key Learnings

- Basics of network packet capture and analysis
- Understanding DNS resolution process
- TCP/IP communication behavior
- Network traffic monitoring using Wireshark
- Identifying patterns in real-time network communication

---

## 🚀 Future Improvements

- Real-time intrusion detection system
- Advanced anomaly detection using rules
- Automated traffic analysis using Python
- Integration with cybersecurity monitoring tools (SIEM)

---
## 📌 Conclusion

This project demonstrates how Wireshark can be used to capture and analyze live network traffic on Windows. It helps understand how devices communicate over a network and provides foundational knowledge in cybersecurity and packet analysis.

---