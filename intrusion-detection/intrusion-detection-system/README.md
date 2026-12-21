<p align="right"> <strong>🇺🇸 English</strong> | <a href="./README.pt-br.md">🇧🇷 Português</a> </p>

# 📡 Intrusion Detection System (IDS)

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![libpcap](https://img.shields.io/badge/libpcap-003366?style=for-the-badge&logo=wireshark&logoColor=white) ![Scapy](https://img.shields.io/badge/Scapy-2E8B57?style=for-the-badge&logo=python&logoColor=white) ![Network Security](https://img.shields.io/badge/Network_Security-8B0000?style=for-the-badge&logo=linux&logoColor=white)

## 📝 Project Description

The **Intrusion Detection System (IDS)** is an experimental passive network monitoring tool built to study the fundamentals of **Deep Packet Inspection (DPI)** and real-time anomaly detection.

The project features two implementations—one in C and one in Python—that place the network interface into **Promiscuous Mode** to capture raw traffic, dissect Network (IP), Transport (TCP), and Application (HTTP) layer headers, and trigger alerts upon detecting suspicious behavior.

During development, controlled lab environments (such as **Nmap** for simulating stealth port scans and **HTTPBin/cURL** for generating cleartext web traffic) were used to validate analysis accuracy.

## 🚀 Implementations

### 🔹 C Version

Built at a low level using `libpcap` for direct network interface capture and native Linux kernel structures (`<netinet/*>`) for byte-by-byte header dissection.

**Technologies & features:**

* C Language
* `libpcap` (Promiscuous Mode and Capture Loop)
* Pointer arithmetic for layer offset traversal (Ethernet, IP, and TCP)
* *Endianness* conversion (`ntohs`) and IP formatting (`inet_ntoa`)
* TCP *flag* analysis via *bitwise* operations (`& TH_SYN`)
* HTTP payload inspection (`GET` and `POST`)

### 🔹 Python Version

Reimplementation using the **Scapy** library to abstract low-level memory manipulation and streamline object-oriented dissection of network layers.

**Technologies & features:**

* Python 3
* Scapy (`sniff`, `IP`, `TCP`, `Raw`)
* Continuous capture without RAM retention (`store=0`)
* Port and TCP *flag* identification (`'S'`)
* Safe decoding of raw payloads (`UTF-8`)

## ⚙️ How It Works

The IDS engine operates through a continuous interception and analysis pipeline:

1. **Interface Discovery & Opening:** Identifies the active network interface and starts listening in Promiscuous Mode.
2. **Interception (Callback):** Triggers the handler function for each frame captured on the interface.
3. **Layer 3 Dissection (IP):** Extracts source and destination IP addresses and identifies the encapsulated protocol.
4. **Layer 4 Dissection (TCP):** Extracts source/destination ports and inspects the state of control *flags*.
5. **SYN Scan Detection:** Triggers an alert when packets with an isolated `SYN` flag are detected (classic Nmap *Stealth Scan* pattern).
6. **Layer 7 Inspection (Payload):** Checks for application-layer data and raises an alert if unencrypted HTTP requests (`GET` or `POST`) are detected in transit.

## 🔍 Detected Signatures

| Signature | Layer | Detection Criteria | Generated Alert |
| --- | --- | --- | --- |
| **TCP SYN Scan** | Transport (L4) | `SYN` flag set exclusively in the TCP header | Possible connection initiation or port scan (Nmap `-sS`) |
| **HTTP Cleartext** | Application (L7) | Payload starting with `GET ` or `POST ` methods | Cleartext HTTP request intercepted with partial payload preview |

## 🔧 How to Run

> **Permission Note:** Enabling Promiscuous Mode requires administrative privileges (`CAP_NET_RAW`) on the operating system. Run both programs using `sudo`.

### Prerequisites

**C Version:**

* GCC or a compatible C compiler.
* `libpcap-dev` development library installed.

**Python Version:**

* Python 3.
* `scapy` library (`python3-scapy`).

### C Version

Navigate to the implementation directory:

```bash
cd c
```

Compile and link against `libpcap`:

```bash
gcc ids.c -o ids -lpcap
```

Run with superuser privileges:

```bash
sudo ./ids
```

### Python Version

Navigate to the implementation directory:

```bash
cd python
```

Install the dependency (if not already present on the system):

```bash
sudo apt install python3-scapy
```

Run with superuser privileges:

```bash
sudo python3 ids.py
```

## 🛡️ Concepts Practiced

* Network Security & Blue Team Operations
* Network Encapsulation (OSI / TCP-IP Model)
* Promiscuous Mode & Packet Capture
* Pointer Arithmetic & Memory Layout in C
* Network Byte Order (Big-Endian vs. Little-Endian)
* Bitwise Operations on TCP Headers
* Deep Packet Inspection (DPI)
* Traffic Analysis & Signature-Based Detection

## 🔭 Future Improvements

* Structured alert logging to disk with timestamps.
* Time-window threshold counting to reduce false positives on legitimate TCP connections.
* Support for analyzing additional protocols (UDP, ICMP, and DNS queries).
* Event export in JSON format for SIEM integration.

## ⚠️ Usage Disclaimer

This project was developed strictly for educational purposes and hands-on study of network architecture and defensive security.

Traffic monitoring in Promiscuous Mode should only be performed on networks you own or within properly authorized lab environments.

---

*Project developed as part of my hands-on studies in Cybersecurity, focusing on Network Security, protocol analysis, and defensive tool development.*