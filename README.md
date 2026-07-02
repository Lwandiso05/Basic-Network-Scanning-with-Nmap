# Basic-Network-Scanning-with-Nmap
Security Analyst Internship | TASK 1: Network reconnaissance with Nmap. Covers open port identification, service enumeration, and basic vulnerability reporting.
# TASK 1 : Basic Network Scanning with Nmap
## Creator

**Lwandiso**

---

## Project Overview

This project demonstrates the use of Nmap to perform basic network reconnaissance and identify open ports and services running on a target host. The exercise was completed as part of a cybersecurity learning track to develop practical skills in network discovery and security analysis.

---

## Objective

The objectives of this task were to:

* Install and verify Nmap functionality.
* Perform a basic network scan.
* Identify open ports and running services.
* Conduct service version detection.
* Perform operating system detection.
* Analyse potential security risks associated with exposed services.
* Document findings in a structured and professional manner.

---

## Tools and Environment

| Component         | Details         |
| ----------------- | --------------- |
| Operating System  | Kali Linux      |
| Scanning Tool     | Nmap 7.98       |
| Terminal          | Linux Terminal  |
| Target Host       | scanme.nmap.org |
| Target IP Address | 45.33.32.156    |

---

## About Nmap

Nmap (Network Mapper) is an open-source network scanning and security auditing tool widely used by network administrators and cybersecurity professionals. It assists in discovering hosts, identifying open ports, detecting services, and determining operating systems running on networked devices.

---

## Importance of Network Scanning

Network scanning plays a critical role in cybersecurity by helping organisations:

* Identify exposed services and open ports.
* Detect unnecessary or insecure services.
* Reduce the system attack surface.
* Improve network visibility and security posture.
* Support vulnerability assessments and penetration testing activities.

---

## Ethical Considerations

Network scanning should only be performed on systems that you own or for which you have received explicit authorization.

For this project, all scans were performed against **scanme.nmap.org**, an official public test server provided by the Nmap Project for educational and training purposes.

---

## Scan Commands Used

### Basic Network Scan

```bash
nmap scanme.nmap.org
```

### Service Version Detection

```bash
nmap -sV scanme.nmap.org
```

### Operating System Detection

```bash
sudo nmap -O scanme.nmap.org
```

---

## Scan Results

| Port      | State | Service        | Description                                                        |
| --------- | ----- | -------------- | ------------------------------------------------------------------ |
| 22/tcp    | Open  | SSH            | Secure remote administration service                               |
| 80/tcp    | Open  | HTTP           | Web server service                                                 |
| 31337/tcp | Open  | Custom Service | High-numbered service port used for testing or custom applications |

---

## Security Analysis

### Port 22 - SSH

SSH (Secure Shell) is used for secure remote access and system administration. While SSH provides encrypted communication, publicly accessible SSH services may become targets for brute-force attacks if weak authentication mechanisms are used.

### Port 80 - HTTP

HTTP is commonly used to serve web applications and websites. Since HTTP traffic is transmitted without encryption, sensitive information may be exposed during transmission if HTTPS is not enforced.

### Port 31337 - Custom Service

Port 31337 is an uncommon high-numbered port typically associated with testing environments or custom applications. Services operating on non-standard ports should be monitored and properly secured to prevent unauthorized access.

---

## Observations

During the scan, Nmap reported dropped probes and automatically adjusted its transmission rate by increasing the send delay and retransmission intervals. This behaviour suggests that the target server implements rate limiting or traffic filtering mechanisms to mitigate aggressive scanning activity.

The following open ports were successfully identified:

```text
22/tcp    open    ssh
80/tcp    open    http
31337/tcp open    Elite
```

---

## Key Learning Outcomes

Through this project, I gained practical experience in:

* Performing network reconnaissance using Nmap.
* Identifying open ports and running services.
* Understanding the security implications of exposed services.
* Conducting basic security analysis.
* Documenting technical findings in a professional format.

---

## Conclusion

This exercise provided valuable hands-on experience with one of the most widely used tools in cybersecurity and network administration. The project reinforced the importance of network visibility, service management, and responsible security practices when performing network assessments.

