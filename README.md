 🛡️ Cybersecurity Internship — Task 3

## Web Application Vulnerability Assessment using OWASP ZAP

---

 📌 Project Overview

This repository documents the completion of **Task 3** of my Cybersecurity Internship, which focuses on performing a **web application vulnerability assessment** using **OWASP ZAP**.

The objective of this task was to simulate a real-world penetration testing scenario by identifying common security vulnerabilities present in a deliberately vulnerable web application hosted in a controlled lab environment.

---

 🎯 Objectives

* Configure a secure penetration testing environment
* Perform reconnaissance on a target system
* Conduct automated vulnerability scanning
* Analyze discovered security issues
* Understand risks and mitigation strategies

---

 🧰 Tools & Technologies Used

* Kali Linux
* Metasploitable Virtual Machine
* OWASP ZAP (Zed Attack Proxy)
* Nmap
* Linux Networking Utilities

---

 🖥️ Lab Environment

| Machine         | Purpose                      |
| --------------- | ---------------------------- |
| Kali Linux      | Attacker Machine             |
| Metasploitable  | Vulnerable Target Server     |
| Virtual Network | Isolated Testing Environment |

---

 ✅ Task Completion Summary

### ✔ Task 1 — Secure Environment Setup

A controlled penetration testing environment was successfully configured using virtual machines.

* Kali Linux attacker system prepared
* Metasploitable vulnerable machine deployed
* Network communication established

> ⚠️ Documentation screenshots were not captured as this phase involved initial setup configuration.

---

### ✅ Task 2 — Network Reconnaissance using Nmap

Network scanning was performed from Kali Linux against the Metasploitable target system.

#### Basic Scan
```bash
nmap 192.168.56.102

 Aggressive Scan
nmap -A 192.168.56.102

 Full Port Scan
nmap -p- 192.168.56.102

---

### ✔ Task 3 — Vulnerability Assessment (Main Task)

The vulnerable web application was scanned using **OWASP ZAP Active Scan**.

Steps performed:

1. Verified target availability using `ping`
2. Discovered open services using `nmap`
3. Added target URL to OWASP ZAP
4. Performed spidering and active scanning
5. Analyzed vulnerability alerts

---

 🔎 Reconnaissance Results

* Target host reachable
* HTTP service detected on **Port 80**
* Web application successfully accessed

---

 🚨 Vulnerabilities Identified

 🔴 High Risk — Path Traversal

**Description:**
Improper input validation allowed access to sensitive system files outside the web directory.

**Impact:**

* Unauthorized file access
* Information disclosure
* Potential privilege escalation

**Mitigation:**

* Strict input validation
* Restrict directory access

---

 🟠 Medium Risk — Absence of Anti-CSRF Tokens

**Description:**
Forms lacked CSRF protection mechanisms.

**Impact:**

* Unauthorized actions performed through victim sessions

**Mitigation:**

* Implement CSRF tokens
* Server-side token validation

---

 🟡 Informational — Sensitive Information in URL

**Description:**
Security tokens detected within URL parameters.

**Impact:**

* Session exposure via logs or browser history

**Mitigation:**

* Avoid passing sensitive data through URLs

---

 📸 Scan Evidence

| Screenshot   | Description                      |
| ------------ | -------------------------------- |
| Screenshot 1 | Network connectivity & Nmap scan |
| Screenshot 2 | Path Traversal vulnerability     |
| Screenshot 3 | Missing Anti-CSRF Token alert    |
| Screenshot 4 | Sensitive Information Disclosure |

*(Screenshots available in repository)*

---

 📊 Skills Demonstrated

* Web Application Security Testing
* Vulnerability Assessment
* OWASP ZAP Usage
* Network Reconnaissance
* Security Risk Analysis
* Ethical Hacking Methodology

---

 🎓 Learning Outcomes

Through this task, I gained practical exposure to:

* Automated web vulnerability scanning
* Understanding OWASP Top 10 risks
* Interpreting professional security scan reports
* Real-world penetration testing workflow

---

 ⚠️ Ethical Disclaimer

This project was conducted **only within an authorized lab environment** for educational purposes.
No unauthorized systems were targeted.

---

 📁 Repository Structure

```
Task-3/
│
├── README.md
├── Task3_Report.pdf
├── screenshot1.png
├── screenshot2.png
├── screenshot3.png
└── screenshot4.png
```

---

 👨‍💻 Author

**Abin M**
Cybersecurity Intern

---

 ⭐ Acknowledgment

This task was completed as part of a structured cybersecurity internship program focusing on hands-on penetration testing and vulnerability analysis.

---

