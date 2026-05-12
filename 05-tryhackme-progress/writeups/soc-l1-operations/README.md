# Writeup — SOC L1 Operations (Alert Triage · SIEM · EDR)

[![Rooms](https://img.shields.io/badge/Rooms_Covered-7-00FF41?style=flat-square)](.)
[![Badge](https://img.shields.io/badge/Badge_Earned-SOC_Apprentice_(Rare_5.8%25)-blueviolet?style=flat-square)](.)
[![Badge2](https://img.shields.io/badge/Badge_Earned-First_Step_into_SOC_(Rare_7.1%25)-blueviolet?style=flat-square)](.)
[![Badge3](https://img.shields.io/badge/Badge_Earned-Defensive_Toolsmith_(Rare_4.7%25)-blueviolet?style=flat-square)](.)

## Overview

This writeup covers the **SOC Level 1** learning path on TryHackMe — 7 rooms covering the day-to-day operations of a Security Operations Center analyst. This track earned **3 Rare badges** and demonstrates my dual offensive/defensive skillset.

| Room | Focus |
|------|-------|
| Junior Security Analyst Intro | SOC role, responsibilities, career path |
| SOC Role in Blue Team | Team structure, tiers, escalation |
| Introduction to SIEM | Log aggregation, correlation rules |
| Splunk: The Basics | Splunk SPL queries, dashboards |
| SOC L1 Alert Triage | Alert classification, investigation workflow |
| SOC L1 Alert Reporting | Documenting findings, escalation procedures |
| Introduction to EDR | Endpoint Detection & Response fundamentals |

---

## Module 1 — The SOC Analyst Role

### SOC Tier Structure

```
Tier 1 — Alert Triage Analyst
  ├─ Monitor SIEM dashboards 24/7
  ├─ Triage incoming alerts (True Positive / False Positive)
  ├─ Follow runbooks for common alert types
  └─ Escalate confirmed incidents to Tier 2

Tier 2 — Incident Responder
  ├─ Investigate escalated incidents in depth
  ├─ Perform containment and forensic analysis
  └─ Escalate critical incidents to Tier 3

Tier 3 — Threat Hunter / Senior Analyst
  ├─ Proactive threat hunting
  ├─ Develop detection rules
  └─ Handle APT-level incidents
```

### Core L1 Responsibilities

- Monitor SIEM alerts continuously
- Perform initial triage: is this a real threat or a false positive?
- Investigate context: what happened before and after the alert?
- Document findings in a ticketing system
- Escalate when criteria are met (severity, confidence, impact)

---

## Module 2 — SIEM Fundamentals

### What is a SIEM?

A **Security Information and Event Management** system aggregates logs from across the infrastructure, applies correlation rules, and generates alerts.

```
Log Sources → SIEM Ingestion → Normalization → Correlation Rules → Alerts
   ↑
Firewalls, IDS/IPS, Endpoints (EDR), Servers, Cloud services, Active Directory
```

### Key SIEM Concepts Practiced

#### Log Sources

| Source | Data Provided |
|--------|--------------|
| Windows Event Logs | Login events (4624/4625), process creation (4688), PowerShell (4103/4104) |
| Syslog (Linux) | Authentication, service events, kernel messages |
| Firewall logs | Allow/deny decisions, traffic flows |
| IDS/IPS | Signature-based alerts, anomaly detections |
| Web proxy | HTTP requests, URLs, user agents |

#### Correlation Rules — Examples

```yaml
# Brute force detection
IF: count(failed_login) > 10 FROM same_src_ip WITHIN 5 minutes
THEN: Alert "Brute Force Attack Detected" SEVERITY: High

# Lateral movement detection
IF: same_user authenticates to > 3 hosts WITHIN 1 hour
THEN: Alert "Potential Lateral Movement" SEVERITY: Critical

# Data exfiltration detection
IF: outbound_bytes > 100MB TO external_ip NOT in whitelist
THEN: Alert "Potential Data Exfiltration" SEVERITY: High
```

---

## Module 3 — Splunk SPL (Search Processing Language)

### Core SPL Queries Practiced

```spl
# Basic search — find all failed logins
index=windows EventCode=4625

# Search with time filter
index=windows EventCode=4625 earliest=-24h latest=now

# Count by source IP — find brute force
index=windows EventCode=4625
| stats count by src_ip
| sort -count
| head 10

# Find PowerShell execution events
index=windows EventCode=4103 OR EventCode=4104
| search Message="*Invoke-Mimikatz*" OR Message="*-EncodedCommand*"

# Detect lateral movement via network share access
index=windows EventCode=5140
| stats dc(ShareName) as shares_accessed by SubjectUserName, IpAddress
| where shares_accessed > 3

# Top web requests by URL
index=proxy
| stats count by url
| sort -count
| head 20
```

### Building a Splunk Dashboard

```
1. Run a search query
2. Save as Report
3. Add to Dashboard
4. Configure auto-refresh interval (e.g., every 5 minutes)
5. Share dashboard with team
```

---

## Module 4 — Alert Triage Workflow

### The L1 Triage Process

```
Alert Received
      │
      ▼
[1] Read the alert
    - What triggered it?
    - Which rule fired?
    - What are the IOCs? (IP, hash, domain, user)
      │
      ▼
[2] Gather context
    - Search SIEM for related events (same IP, user, host)
    - Check threat intel (VirusTotal, Shodan, AbuseIPDB)
    - Look at timeline: what happened 5 min before/after?
      │
      ▼
[3] Classify the alert
    ┌──────────────────┬────────────────────────────────────┐
    │ True Positive    │ Real threat — investigate further  │
    │ False Positive   │ Legitimate activity — close alert  │
    │ Benign Positive  │ Real activity but authorized       │
    └──────────────────┴────────────────────────────────────┘
      │
      ▼
[4] Act
    - False/Benign: document reason, close, tune rule if needed
    - True Positive: follow incident runbook, escalate if needed
```

### Threat Intelligence Lookups

```bash
# Check IP reputation
curl "https://api.abuseipdb.com/api/v2/check?ipAddress=1.2.3.4" \
  -H "Key: YOUR_API_KEY"

# VirusTotal hash lookup
curl "https://www.virustotal.com/api/v3/files/{sha256}" \
  -H "x-apikey: YOUR_KEY"

# Shodan for IP context
curl "https://api.shodan.io/shodan/host/1.2.3.4?key=YOUR_KEY"
```

### Common Alert Types and Actions

| Alert Type | First Action | Escalate If |
|------------|-------------|-------------|
| Brute force (login) | Check if IP is internal/external, check success after failures | Successful login from brute-forced account |
| Suspicious PowerShell | Check command line in event, look for encoding | Encoded commands, download cradles, Invoke-Mimikatz |
| Malware detection (AV) | Check file hash on VT, check if quarantined | Not quarantined, spreading to multiple hosts |
| Large outbound transfer | Check destination IP, normal business activity? | To known malicious IP, off-hours, exfil-shaped traffic |
| Impossible travel | Check if VPN, known service account? | Credential compromise confirmed |

---

## Module 5 — Alert Reporting

### Ticket Documentation Template

```
TICKET #: INC-2024-XXXX
SEVERITY: [P1/P2/P3/P4]
STATUS: [Open / In Progress / Escalated / Closed]
ANALYST: luisvargas.truji

--- ALERT SUMMARY ---
Alert Name: Brute Force Attack Detected
Source IP: 185.220.xxx.xxx (Tor exit node — AbuseIPDB score: 100%)
Target: webserver01.corp.local
Time: 2024-01-15 03:42:17 UTC
Events: 847 failed login attempts over 3 minutes

--- INVESTIGATION ---
1. Searched SIEM for src_ip=185.220.xxx.xxx → 847 EventCode=4625
2. Checked for successful logins (EventCode=4624) → NONE found
3. VirusTotal lookup → IP flagged as Tor exit node (43/90 vendors)
4. AbuseIPDB → 100% abuse confidence score, reported 1,247 times

--- VERDICT ---
TRUE POSITIVE — Active brute force from known malicious IP
No successful compromise detected

--- ACTIONS TAKEN ---
- Blocked src_ip at perimeter firewall (ticket #FW-2024-089)
- Reset passwords for targeted accounts as precaution
- Added IP to blocklist

--- ESCALATION ---
No escalation required — no successful access confirmed
```

---

## Module 6 — EDR Fundamentals

### What is EDR?

**Endpoint Detection and Response** tools monitor endpoints in real-time, collect telemetry, and enable detection and response at the host level.

```
EDR Agent on Endpoint
    ├─ Monitors: process creation, network connections, file writes, registry changes
    ├─ Sends telemetry to EDR Platform
    └─ Can: isolate host, kill processes, quarantine files remotely

EDR Platform
    ├─ Aggregates telemetry from all endpoints
    ├─ Applies behavioral detection rules
    ├─ Generates alerts
    └─ Enables threat hunting across all endpoints
```

### Key EDR Capabilities Practiced

| Capability | What It Does |
|------------|-------------|
| **Process tree visualization** | See parent-child process relationships (detects living-off-the-land attacks) |
| **Network connection timeline** | Which process made which connection, to where, when |
| **File integrity monitoring** | Alert on changes to critical system files |
| **Host isolation** | Disconnect a compromised host from the network instantly |
| **Threat hunting** | Query all endpoints for IOCs (hash, domain, registry key) |

### Detecting a Living-Off-the-Land Attack

```
Alert: Suspicious PowerShell Network Connection

Process tree:
  explorer.exe (PID 2048)
    └─ winword.exe (PID 3390)   ← macro execution
         └─ powershell.exe (PID 4521) -WindowStyle Hidden -EncodedCommand ...
              └─ [Network connection to 185.220.xxx.xxx:443]

Verdict: Macro-enabled document dropped a PowerShell downloader.
Action: Isolate host → investigate further → forensic image
```

---

## Key Takeaways

- The SOC L1 role requires **speed + accuracy** in triage — most alerts are false positives
- **Context is everything** — a single alert means little; the surrounding events tell the story
- Splunk SPL fluency is a highly marketable skill — `stats`, `eval`, `transaction`, `lookup` are core
- EDR dramatically reduces dwell time — the earlier you detect, the smaller the blast radius
- Good documentation is as important as good investigation — tickets are the evidence trail

---

🌐 [Portfolio](https://ltrujillo96.github.io) · ⚠️ *Educational purposes only — TryHackMe controlled environment*
