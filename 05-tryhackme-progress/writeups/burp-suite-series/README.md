# Writeup — Burp Suite Series (5 Rooms)

[![Rooms](https://img.shields.io/badge/Rooms_Covered-5-00FF41?style=flat-square)](.)
[![Badge](https://img.shields.io/badge/Badge_Earned-Burp'ed_(Rare_5.4%25)-blueviolet?style=flat-square)](.)
[![Tool](https://img.shields.io/badge/Tool-Burp_Suite_Professional-orange?style=flat-square)](https://portswigger.net/burp)

## Overview

Five consecutive rooms covering the full Burp Suite toolkit — from intercepting your first request to building custom extensions. These rooms earned the **Rare "Burp'ed" badge** (top 5.4% of users).

| Room | Focus |
|------|-------|
| Burp Suite: The Basics | Proxy, intercept, HTTP history |
| Burp Suite: Repeater | Manual request modification and replay |
| Burp Suite: Intruder | Automated fuzzing and brute force |
| Burp Suite: Other Modules | Decoder, Comparer, Sequencer |
| Burp Suite: Extensions | BApp Store, custom extension loading |

---

## Module 1 — The Basics (Proxy & Interception)

### Setup

```
Browser → FoxyProxy extension → Burp Suite (127.0.0.1:8080)
```

Install the Burp CA certificate to intercept HTTPS traffic:
1. Browse to `http://burpsuite` while proxy is active
2. Download CA certificate → import into browser

### Core Concepts

**HTTP History** — every request/response automatically logged:
- Right-click any request → *Send to Repeater / Intruder / Scanner*

**Intercept** — pause traffic and modify requests in-flight:

```
Request intercepted:
GET /profile?id=1337 HTTP/1.1
Host: target.com
Cookie: session=abc123

← Modify id=1337 → id=1 → Forward
```

**Scope** — filter to only capture traffic for the target domain:
```
Target → Scope → Add → Include: *.target.com
```

---

## Module 2 — Repeater (Manual Testing)

Repeater lets you modify and resend individual HTTP requests manually — essential for manual vulnerability verification.

### Workflow

1. Find a request in HTTP History
2. Right-click → *Send to Repeater* (Ctrl+R)
3. Modify the request parameters
4. Click *Send* — observe the response

### Practical Uses

#### Testing SQLi Manually

```http
POST /login HTTP/1.1
Host: target.com
Content-Type: application/x-www-form-urlencoded

username=admin'--&password=anything
```

→ Send → Look for successful login response or SQL error in response

#### Testing Parameter Tampering

```http
GET /api/order?order_id=1001 HTTP/1.1

# Modify order_id to access other users' orders:
GET /api/order?order_id=1000 HTTP/1.1
GET /api/order?order_id=999 HTTP/1.1
```

#### Comparing Responses

Switch between requests in Repeater to spot differences in responses that reveal boolean-based SQLi or IDOR.

---

## Module 3 — Intruder (Fuzzing & Brute Force)

Intruder automates sending large numbers of modified requests — useful for brute forcing, fuzzing parameters, and enumeration.

### Attack Types

| Type | Use Case |
|------|----------|
| **Sniper** | One payload set, one position at a time |
| **Battering Ram** | Same payload in all positions simultaneously |
| **Pitchfork** | Multiple payload sets, one per position (paired) |
| **Cluster Bomb** | Every combination of all payload sets |

### Brute Force Login Example

```
1. Send login POST to Intruder (Ctrl+I)
2. Clear default positions
3. Mark the password field as payload position: §password§
4. Attack type: Sniper
5. Payload: Simple list → load rockyou.txt (or subset)
6. Start Attack

Filter by: Response length or Status code → 200 with different length = success
```

### File Extension Fuzzing (Upload Bypass)

```
1. Intercept file upload request
2. Send to Intruder
3. Mark extension as position: filename="shell.§php§"
4. Payload: php, php3, php4, php5, phtml, shtml, pHp ...
5. Start Attack → look for responses without "Extension not allowed"
```

---

## Module 4 — Other Modules

### Decoder

Encode/decode values on the fly:

```
Input:  admin:password123
Base64: YWRtaW46cGFzc3dvcmQxMjM=

Input:  <script>alert(1)</script>
HTML:   &lt;script&gt;alert(1)&lt;/script&gt;
URL:    %3Cscript%3Ealert%281%29%3C%2Fscript%3E
```

### Comparer

Compare two responses side-by-side at word or byte level — useful for:
- Spotting differences in blind SQLi responses
- Identifying which parameter causes different behavior

### Sequencer

Analyzes token randomness (session IDs, CSRF tokens). A low entropy score means tokens are predictable and can be guessed.

---

## Module 5 — Extensions (BApp Store)

### Key Extensions Installed

| Extension | Purpose |
|-----------|---------|
| **Logger++** | Advanced request logging with filtering |
| **Turbo Intruder** | High-speed fuzzing — bypasses rate limiting |
| **Active Scan++** | Additional active scan checks |
| **JSON Beautifier** | Format JSON in Repeater for readability |
| **Param Miner** | Auto-discover hidden parameters |

### Loading a Custom Extension

Extensions are written in Java, Python (Jython), or Ruby (JRuby):

```python
# Simple Burp extension skeleton (Python/Jython)
from burp import IBurpExtender

class BurpExtender(IBurpExtender):
    def registerExtenderCallbacks(self, callbacks):
        callbacks.setExtensionName("My Extension")
        print("[+] Extension loaded successfully")
```

---

## Burp Suite Workflow Summary

```
1. Proxy → Intercept + HTTP History → understand the application
2. Target → Site Map → map all endpoints
3. Repeater → verify vulnerabilities manually
4. Intruder → automate fuzzing / brute force
5. Decoder → handle encoded data
6. Extensions → extend functionality as needed
```

---

## Key Takeaways

- Burp Suite is the **industry-standard** web application testing platform
- Repeater is the most used tool in manual pentesting — fast hypothesis → test cycle
- Intruder (community edition) is rate-limited — Turbo Intruder extension removes this
- Understanding HTTP at the raw level (headers, cookies, parameters) is a prerequisite for effective Burp usage
- Extensions dramatically extend Burp's capabilities — always check the BApp Store

---

🌐 [Portfolio](https://ltrujillo96.github.io) · ⚠️ *Educational purposes only — TryHackMe controlled environment*
