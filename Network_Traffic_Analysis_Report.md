# Network Traffic Analysis Report

## 1. Objective
To capture and analyze network traffic using Wireshark on Windows and understand packet-level communication and detect possible anomalies.

---

## 2. Tools Used
- Wireshark
- Windows Operating System
- Npcap (Packet Capture Driver)

---

## 3. Methodology
- Installed Wireshark on Windows
- Selected active Wi-Fi interface
- Captured live network traffic
- Generated traffic using web browsing
- Applied filters for analysis

---

## 4. Filters Used
- DNS filter: dns
- HTTP filter: http
- TCP SYN filter: tcp.flags.syn == 1

---

## 5. Observations

### DNS Analysis:
- Multiple domain name queries were observed.
- Websites like Google and YouTube were accessed.
- DNS requests show domain resolution process.

### HTTP Analysis:
- HTTP requests were observed for web communication.
- Most modern traffic is encrypted (HTTPS), so limited HTTP data was visible.

### TCP SYN Analysis:
- Multiple SYN packets were observed.
- These represent connection initiation between client and server.

---

## 6. Findings
- Normal browsing activity generates DNS and TCP traffic.
- SYN packets indicate connection establishment process.
- No severe malicious activity was detected in this controlled environment.

---

## 7. Conclusion
Wireshark successfully captured and analyzed live network traffic. The study helped understand how DNS, HTTP, and TCP protocols function and how network communication occurs at packet level.