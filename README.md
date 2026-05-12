# Cybersecurity Labs — Luis Trujillo

[![eJPT v2](https://img.shields.io/badge/eJPT_v2-Certified-red?style=flat-square)](https://security.ine.com/)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-Top_7%25-C11B1B?style=flat-square&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/luisvargas.truji)
[![Labs](https://img.shields.io/badge/Labs_Completed-14+-00FF41?style=flat-square)](.)
[![THM Rooms](https://img.shields.io/badge/TryHackMe_Rooms-74-red?style=flat-square)](./05-tryhackme-progress/)

> Hands-on cybersecurity lab writeups covering penetration testing, web application security, digital forensics and incident response. All labs performed in controlled, legal environments using Docker-based vulnerable machines.

---

## Labs

| # | Project | Skills | Tools |
|---|---------|--------|-------|
| 01 | [Network Penetration Testing — Metasploitable 2](./01-network-pentest-metasploitable2/) | Enumeration · Exploitation · Post-exploitation | Nmap · Metasploit · Kali Linux |
| 02 | [Web Application Security — BadStore v1.2](./02-web-app-security-badstore/) | SQLi · XSS · Broken Access Control | Burp Suite · Gobuster · SQLmap |
| 03 | [Digital Forensics — Android Device](./03-digital-forensics-android/) | Mobile Forensics · Evidence Analysis · Timeline | Autopsy · FTK concepts |
| 04 | [Incident Response Audit — ISO/IEC 27035](./04-incident-response-iso27035/) | IR Lifecycle · Gap Analysis · GRC | SIEM concepts · ISO 27035 |
| 05 | [TryHackMe Progress — Top 7% · 74 Rooms · 16 Badges](./05-tryhackme-progress/) | Pentesting · Web Security · SOC · Forensics | Nmap · Burp Suite · Metasploit · Splunk |

---

## Environment

All labs run in isolated Docker environments on Kali Linux:

```bash
# Attacker machine
docker pull kalilinux/kali-rolling

# Target machines (examples)
docker pull cyberacademylabs/metasploitable2
docker pull cyberacademylabs/badstore
```

---

## Methodology

Labs follow industry-standard frameworks:

- **Penetration Testing:** PTES (Penetration Testing Execution Standard)
- **Web Security:** OWASP Testing Guide v4
- **Digital Forensics:** NIST SP 800-101 (Mobile Device Forensics)
- **Incident Response:** ISO/IEC 27035

---

## About

**Luis Alfonso Trujillo Vargas** — Junior Cybersecurity Analyst  
📧 luisvargas.trujillo@gmail.com  
💼 [LinkedIn](https://www.linkedin.com/in/luis-trujillo-14269b210/) · 🔴 [TryHackMe Top 7%](https://tryhackme.com/p/luisvargas.truji) · 🌐 [Portfolio](https://ltrujillo96.github.io)

> ⚠️ All activities documented here were performed in legal, controlled lab environments for educational purposes only.
