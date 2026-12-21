<p align="right"> <strong>🇺🇸 English</strong> | <a href="./README.pt-br.md">🇧🇷 Português</a> </p>

<img width="2048" height="768" alt="image" src="https://github.com/user-attachments/assets/9c095dfe-91bb-4d13-a556-b2190f07ef93" />

# 🛡️ Cybersecurity Projects

![Cybersecurity](https://img.shields.io/badge/Cybersecurity-000000?style=for-the-badge&logo=kalilinux&logoColor=white) ![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

## 📝 About the Repository

This repository brings together projects developed during my studies and hands-on practice in **Cybersecurity**, focusing on networking, cryptography, authentication, data analysis, automation, reconnaissance, and web application security.

The goal is to maintain an evolving collection of practical projects, documenting my learning journey and exploring different concepts, tools, and techniques used in **Cybersecurity**.

The projects are primarily written in **C and Python**, applying different approaches depending on the objective of each tool.

---

## 📑 Table of Contents

* [🚀 Projects](#-projects)
  * [🔐 Cryptography & Password Security](#-cryptography--password-security)
  * [🔑 Authentication](#-authentication)
  * [🌐 Networking & Reconnaissance](#-networking--reconnaissance)
  * [🕸️ Web Security](#%EF%B8%8F-web-security)
  * [🛡️ Intrusion & Threat Detection](#%EF%B8%8F-intrusion--threat-detection)
* [🧰 Technologies](#-technologies)
* [📊 Areas of Study](#-areas-of-study)
* [🔧 How to Run](#-how-to-run)
* [📚 Objective](#-objective)
* [⚠️ Usage Disclaimer](#%EF%B8%8F-usage-disclaimer)
* [📈 Status](#-status)

---

## 🚀 Projects

### 🔐 Cryptography & Password Security

Projects focused on studying hashing, cryptographic operations, credential management, and information protection.

#### 🔨 Hash Cracker

**Language:** C

A tool developed to explore the concept of **hash cracking**, demonstrating in practice how brute-force and/or dictionary attacks can be executed against hash functions.

**Concepts practiced:**

* Hashing
* Cryptography and hash functions
* Brute Force
* Dictionary Attack
* File handling
* Performance in C

## How to Run

### Prerequisites

* GCC
* OpenSSL
* A `wordlist.txt` file in the project directory.

### Linux (Kali/Debian/Ubuntu)

**1. Install dependencies:**

```bash
sudo apt update
sudo apt install build-essential libssl-dev
```

**2. Compile the program:**

```bash
gcc hash_cracker.c -o hash_cracker -lcrypto
```

**3. Run:**

```bash
./hash_cracker
```

### Windows (MSYS2 UCRT64)

**1. Install GCC and OpenSSL:**

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-openssl
```

**2. Compile the program:**

```bash
gcc hash_cracker.c -o hash_cracker.exe -lcrypto
```

**3. Run:**

```bash
./hash_cracker.exe
```

### Required Files

The `wordlist.txt` file must be located in the program's execution directory.

### Notes

* The project uses MD5 to compute the hash of words present in the wordlist.
* The target hash is defined directly in the source code.
* MD5 is used exclusively for educational purposes and to demonstrate hash identification and comparison concepts. It is not recommended for modern cryptographic applications.

📂 [View project](./password-security/hash-cracker/)

---

#### 🔑 Pass Manager

**Language:** C

A password manager developed in C to store and organize credentials associated with different services. The tool records the service name, username, and password in a `.txt` file, applying an **XOR operation to obfuscate stored passwords**.

The project explores core concepts of file handling, bitwise operations, and sensitive data management.

**Concepts practiced:**

* Bitwise operations (Bitwise XOR)
* Password obfuscation
* File handling in C
* Reading and writing data
* Credential management
* String manipulation
* Sensitive information security

## How to Run

### Prerequisites

* GCC (GNU Compiler Collection).

### Linux (Kali/Debian/Ubuntu)

**1. Install GCC if not already installed:**

```bash
sudo apt update
sudo apt install build-essential
```

**2. Compile the program:**

```bash
gcc pass_manager.c -o pass_manager
```

**3. Run:**

```bash
./pass_manager
```

### Windows (MSYS2 UCRT64)

**1. Install GCC if not already installed:**

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc
```

**2. Compile the program:**

```bash
gcc pass_manager.c -o pass_manager.exe
```

**3. Run:**

```bash
./pass_manager.exe
```

### Generated Files

* `password_db.txt`: automatically created file used to store registered services, usernames, and passwords.

### Notes

* The program prompts for the service, username, and password.
* Credentials are stored in `password_db.txt`.
* Passwords undergo an XOR operation using a fixed key (`K`) before being written to disk.
* **Warning:** XOR with a fixed key is only a form of obfuscation, not secure encryption. This project is for educational purposes only and must not be used to store real passwords.

📂 [View project](./password-security/pass-manager/)

---

#### 🔏 Message Encryption & Decryption

**Language:** C

A C program developed to demonstrate message encryption and decryption using the **XOR (Exclusive OR)** operation. The program takes a message, applies XOR with a defined key, displays the encrypted output, and uses the same key to recover the original message.

The project explores fundamental concepts of symmetric encryption, bitwise operations, and data reversibility.

**Concepts practiced:**

* Symmetric encryption
* Bitwise operations (Bitwise XOR)
* Message encryption and decryption
* Key usage and reuse
* String manipulation in C
* Operation reversibility
* Cryptography fundamentals

## How to Run

### Prerequisites

* GCC (GNU Compiler Collection).
* No external libraries required.

### Linux (Kali/Debian/Ubuntu)

**1. Install GCC if not already installed:**

```bash
sudo apt update
sudo apt install build-essential
```

**2. Compile the program:**

```bash
gcc crypto.c -o crypto
```

**3. Run:**

```bash
./crypto
```

### Windows (MSYS2 UCRT64)

**1. Install GCC if not already installed:**

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc
```

**2. Compile the program:**

```bash
gcc crypto.c -o crypto.exe
```

**3. Run:**

```bash
./crypto.exe
```

### Features

* Receives a message via terminal input.
* Defines a single-character key.
* Applies the XOR operation to transform the message.
* Recovers the original message using the same key.

### Notes

* The project uses only standard C libraries.
* The XOR operation is reversible when applied again with the same key.
* The implementation uses a single character as the key.
* **Warning:** This implementation is strictly didactic and does not provide real cryptographic security. XOR with a fixed or short key must not be used to protect sensitive information.

📂 [View project](./cryptography/message-encryption-c/)

---

#### 🔒 Fernet Encryption & Decryption

**Language:** Python

A Python script built with the `cryptography` library and its `Fernet` module to demonstrate message encryption and decryption. The program takes a message, encrypts it with a generated key, displays the encrypted payload and the key used, and then decrypts the data to recover the original message.

The project explores modern symmetric encryption, key management, and data integrity protection—allowing a direct comparison between the earlier XOR implementation in C and a more robust cryptographic solution.

**Concepts practiced:**

* Symmetric encryption with Fernet
* Python `cryptography` library
* Key generation and management
* Message encryption and decryption
* Data integrity and authenticity
* Encrypted data encoding
* Information security fundamentals

## How to Run

### Prerequisites

* Python 3 installed.
* `cryptography` library.

### Linux (Kali/Debian/Ubuntu)

**1. Create a virtual environment (optional, but recommended):**

```bash
python3 -m venv venv
source venv/bin/activate
```

**2. Install dependencies:**

```bash
pip install -r requirements.txt
```

**3. Run the script:**

```bash
python3 crypto.py
```

### Windows

**1. Create and activate a virtual environment (optional, but recommended):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**2. Install dependencies:**

```powershell
pip install -r requirements.txt
```

**3. Run the script:**

```powershell
python crypto.py
```

### Dependencies

The `requirements.txt` file should contain:

```text
cryptography
```

### Features

* Automatic symmetric key generation using Fernet.
* Message encryption.
* Message decryption using the same key.
* Displays the generated key, encrypted content, and original message.

### Notes

* The project uses the `cryptography` library and the Fernet algorithm.
* A new key is generated on every execution.
* The key remains in memory during program execution.
* This demonstration operates on user-typed messages and does not perform file encryption.
* The generated key is required to decrypt the data later. If lost, the encrypted message cannot be recovered.

📂 [View project](./cryptography/fernet-encryption-python/)

---

### 🔑 Authentication

Projects focused on studying authentication, credential validation, and user data storage.

#### 🔐 Authentication System

**Language:** Python

An authentication system developed in Python to simulate user registration and login workflows. The `auth_system` module registers users and stores their passwords as **SHA-256** hashes in a `.json` file. The `login` module verifies whether the user exists and validates the provided credentials to simulate the authentication process.

**Concepts practiced:**

* User authentication
* Password hashing with SHA-256
* JSON file handling
* Credential registration and validation
* Hash comparison
* Python module structuring
* Information security fundamentals

## How to Run

### Prerequisites

* Python 3 installed.

### Linux (Kali/Debian/Ubuntu)

**1. Verify your Python installation:**

```bash
python3 --version
```

**2. Run the registration script:**

```bash
python3 auth_system.py
```

**3. Run the authentication script:**

```bash
python3 login.py
```

### Windows

**1. Verify your Python installation:**

```powershell
python --version
```

**2. Run the registration script:**

```powershell
python auth_system.py
```

**3. Run the authentication script:**

```powershell
python login.py
```

### Generated Files

* `users.json`: file created by `auth_system.py` containing registered usernames and their corresponding SHA-256 password hashes.

### Workflow

1. Run `auth_system.py` to register a user.
2. Enter the desired username and password.
3. The system computes the SHA-256 hash of the password and saves the record to `users.json`.
4. Run `login.py` to authenticate.
5. Enter the registered credentials.
6. The system compares the hash of the provided password against the stored value and returns the authentication result.

### Notes

* Both scripts must remain in the same directory as `users.json`.
* `users.json` is automatically created during registration.
* The project uses SHA-256 to demonstrate password hash storage and comparison.
* **Warning:** Plain SHA-256 is not recommended for password storage in production applications. Real-world systems should use dedicated password-hashing algorithms such as Argon2id, bcrypt, or scrypt.

📂 [View project](./authentication/authentication-system/)

---

### 🌐 Networking & Reconnaissance

Tools developed to study device communication, network reconnaissance, scan result processing, and automation.

#### 🔎 Port Scanner

**Language:** Python

A port scanner developed to identify **open TCP ports** on a target host. The project explores foundational networking and reconnaissance concepts used in security assessments.

**Concepts practiced:**

* TCP/IP
* Sockets
* Port Scanning
* Network Reconnaissance
* Connection handling
* Python automation

## How to Run

### Prerequisites

* Python 3 installed.
* No external libraries required.

### Linux (Kali/Debian/Ubuntu)

**1. Verify your Python installation:**

```bash
python3 --version
```

**2. Run the scanner:**

```bash
python3 port_scanner.py
```

### Windows

**1. Verify your Python installation:**

```powershell
python --version
```

**2. Run the scanner:**

```powershell
python port_scanner.py
```

### Configuration

The target host and port range are defined directly in the source code:

```python
scanner = PortScanner('127.0.0.1', 20, 100)
```

* `127.0.0.1`: target IP address.
* `20`: starting port.
* `100`: ending port.

To customize the scan, modify the arguments passed to the `PortScanner` class constructor.

### Features

* TCP port scanning.
* Open port detection via socket connections.
* Configurable connection timeout.
* Displays the target, scanned range, and scan results.

### Notes

* The project uses only Python's standard library.
* Scanning uses TCP connections with a 0.5-second timeout.
* The default target is `127.0.0.1`, limited to ports 20 through 100.
* Use this tool only on systems and networks you own or have explicit authorization to test.

📂 [View project](./network/port-scanner/)

---

#### 📊 Scan Parser

**Language:** Python

A utility designed for **processing and analyzing scan results**, transforming raw output into more structured and readable data.

The project aims to streamline the analysis of outputs generated by reconnaissance tools and network scanners.

**Concepts practiced:**

* Data parsing
* Automation
* File handling
* Regular expressions
* Result processing and organization

## How to Run

### Prerequisites

* Python 3 installed.
* No external libraries required.

### Linux (Kali/Debian/Ubuntu)

**1. Verify your Python installation:**

```bash
python3 --version
```

**2. Run the script:**

```bash
python3 scan_parser.py
```

### Windows

**1. Verify your Python installation:**

```powershell
python --version
```

**2. Run the script:**

```powershell
python scan_parser.py
```

### Configuration

IP addresses and their respective ports are defined directly in the `dic` dictionary in the source code:

```python
dic = {
    "192.168.1.1": [22, 21, 443],
    "10.0.0.5": [443, 22],
    "172.16.0.100": [8080, 80, 443, 22, 21]
}
```

To add or modify entries, update the IP addresses and port lists.

### Features

* Stores IP addresses and ports in a dictionary structure.
* Iterates through records using loops.
* Displays IP addresses and their associated ports in the terminal.

### Notes

* The project uses only native Python features.
* The data is static and defined directly in the code.
* The script does not perform network scans or vulnerability checks; it only formats and displays the provided data.

📂 [View project](./network/scan-parser/)

---

### 🕸️ Web Security

Projects related to automated information gathering and web application analysis, exploring HTTP, reconnaissance, and potential vulnerability identification.

#### 🌐 Web Scraper

**Language:** Python

A tool built to perform **automated collection of information from web pages**, enabling the study of scraping techniques and content processing.

**Concepts practiced:**

* HTTP/HTTPS
* Web Scraping
* HTTP requests
* HTML parsing
* Automation
* Data manipulation

## How to Run

### Prerequisites

* Python 3 installed.
* `requests` and `beautifulsoup4` libraries.

### Linux (Kali/Debian/Ubuntu)

**1. Create and activate a virtual environment (optional, but recommended):**

```bash
python3 -m venv venv
source venv/bin/activate
```

**2. Install dependencies:**

```bash
pip install -r requirements.txt
```

**3. Run the script:**

```bash
python3 web_scraper.py
```

### Windows

**1. Create and activate a virtual environment (optional, but recommended):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**2. Install dependencies:**

```powershell
pip install -r requirements.txt
```

**3. Run the script:**

```powershell
python web_scraper.py
```

### Dependencies

The `requirements.txt` file should contain:

```text
requests
beautifulsoup4
```

### Features

* Sends HTTP requests using `requests`.
* Parses HTML content with `BeautifulSoup`.
* Extracts the page title.
* Identifies and displays links found in the HTML.

### Notes

* The currently configured target URL is `https://quotes.toscrape.com/`.
* The script verifies that the request returns HTTP status `200` before processing the content.
* This project is for educational purposes, demonstrating basic Web Scraping concepts.

📂 [View project](./web-security/web-scraper/)

---

#### 🛡️ Web Vulnerability Scanner

<badge>C and Python Versions</badge>

An experimental tool developed to explore the fundamentals of **automated security testing for web applications**.

The scanner uses a rule-based detection engine stored in a CSV file. Both implementations execute HTTP requests, analyze responses using regular expressions, and log potential matches to a `report.txt` file.

The project features two implementations:

**C Version**

* C Language
* `libcurl` library
* `regex.h`
* GET and POST requests
* CSV rule parsing
* Report generation

**Python Version**

* Python
* `requests` library
* `re` module
* `csv` module
* GET and POST requests
* Report generation

**Concepts practiced:**

* Web Security
* HTTP/HTTPS
* HTTP requests
* Regular expressions (Regex)
* Signature-based detection
* Security testing automation
* CSV file parsing
* HTTP response analysis

**Project evolution:**

* Initial implementation in C.
* Refactoring and reimplementation in Python.
* Future expansion of security rules and checks.

**Documentation & execution:** see the project's individual README.

📂 [Full documentation](./web-security/web-vulnerability-scanner/README.md)

---

### 🛡️ Intrusion & Threat Detection

#### 📡 Intrusion Detection System (IDS)

<badge>C and Python Versions</badge>

An experimental passive network monitoring tool developed to explore the fundamentals of **network security, packet capture, and Deep Packet Inspection (DPI)**.

The IDS places the network interface in Promiscuous Mode to intercept packets in real time, dissect IP, TCP, and Application layer headers, and trigger alerts upon detecting stealth port scans (`TCP SYN Scan`) and cleartext HTTP traffic.

The project features two implementations:

**C Version**

* C Language
* `libpcap` library
* Native headers (`<netinet/ip.h>`, `<netinet/tcp.h>`)
* Pointer arithmetic and *bitwise* operations
* Detection of TCP SYN flags and HTTP payloads

**Python Version**

* Python 3
* `scapy` library
* Continuous capture (`sniff`) without RAM retention
* Object-oriented dissection of IP/TCP/Raw layers
* Detection of SYN scans and HTTP requests

**Concepts practiced:**

* Network Security (Blue Team)
* TCP/IP encapsulation
* Promiscuous Mode
* Pointer arithmetic and Endianness
* Bitwise operations on TCP Flags
* Deep Packet Inspection (DPI)
* Signature-based detection

**Project evolution:**

* Initial implementation in C with `libpcap`.
* Refactoring and reimplementation in Python with `Scapy`.
* Future expansion with disk logging and statistical anomaly analysis.

**Documentation & execution:** see the project's individual README.

📂 [Full documentation](intrusion-detection/intrusion-detection-system/README.md)

---

#### 🕵️ Pegasus Telemetry Detection — Categorical Naive Bayes

**Language:** Python

A research project that uses the **Categorical Naive Bayes** algorithm from Scikit-Learn to classify network telemetry data and identify patterns associated with malicious activity linked to Pegasus spyware.

The solution was designed with a focus on potential deployment as a first-line filter in a **Security Operations Center (SOC)**, prioritizing threat detection. When evaluated on a synthetic dataset, the model achieved **93.78% Recall** across 300 test samples.

**Concepts practiced:**

* Machine Learning applied to Cybersecurity
* Bayes' Theorem
* Categorical Naive Bayes
* Supervised classification
* Network telemetry analysis
* Data engineering and preprocessing
* Quantile-based discretization (`pd.qcut`)
* Categorical feature encoding (`OrdinalEncoder`)
* Model evaluation: Recall, Precision, F1-Score, and Accuracy
* Threat detection and SOC context

**Technologies used:**

* Python 3.10+
* Pandas & NumPy
* Scikit-Learn
* Matplotlib & Seaborn

**Documentation & execution:** see the project's individual README.

📂 [Full documentation](intrusion-detection/pegasus-naivebayes-detection)

---

## 🧰 Technologies

Currently, the projects primarily use:

| Technology | Application |
| --- | --- |
| C | Low-level tool development and performance studies |
| Python | Automation, networking, data processing, and security tooling |
| libcurl | HTTP communication in C |
| Requests | HTTP requests in Python |
| Regex | Pattern matching and analysis |
| CSV / JSON | Data storage and processing |
| Linux | Development environment and security studies |
| Git/GitHub | Version control and project documentation |

---

## 📊 Areas of Study

The projects in this repository explore several cybersecurity domains:

| Area | Concepts |
| --- | --- |
| 🔐 Cryptography | Hashing, XOR, Fernet, and symmetric encryption |
| 🔑 Authentication | User registration, validation, and credential storage |
| 🌐 Networking | TCP/IP, sockets, ports, and protocols |
| 🔎 Reconnaissance | Port scanning and information gathering |
| 📊 Analysis | Parsing, processing, and organizing data |
| 🤖 Automation | Security scripts and custom tools |
| 🕸️ Web Security | HTTP, scraping, and web application analysis |
| 🛡️ Blue Team | Monitoring, logging, and intrusion detection |
| 🐧 Linux | Environment, tooling, and security fundamentals |

---

## 🔧 How to Run

Each project has its own requirements, dependencies, and execution steps.

To run a tool:

1. Clone the repository:

   ```bash
   git clone https://github.com/gianlucca/cybersecProjects.git
   ```

2. Navigate to the repository directory:

   ```bash
   cd cybersecProjects
   ```

3. Enter the folder corresponding to the desired tool.

4. Follow the specific installation and execution instructions.

**Note:** Projects have different dependencies and configurations. Detailed instructions are documented individually as each tool is organized.

---

## 📚 Objective

This repository serves as a **personal cybersecurity lab**, where new projects, experiments, and studies are continuously added.

The goal is to turn theoretical concepts into practical implementations, building hands-on experience in:

* Network Security
* Cybersecurity
* Offensive Security
* Defensive Security
* Security Automation
* Scripting
* Network Reconnaissance
* Cryptography
* Linux Security
* Web Application Security

As new projects are built, they will be added to this repository along with their documentation and tech stack.

---

## ⚠️ Usage Disclaimer

The tools in this repository were developed for **educational purposes, research, and testing in authorized environments**.

Do not use these tools against systems, networks, or applications without explicit authorization.

Some implementations are experimental and should not be considered production-ready security solutions.

---

## 📈 Status

<badge color="success">Under Continuous Development</badge>

New projects, features, and improvements will be added over time.

---

*Repository developed as part of my ongoing studies and hands-on practice in Cybersecurity.*