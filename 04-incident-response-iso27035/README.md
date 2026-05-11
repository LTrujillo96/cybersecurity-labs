# Lab 04 — Incident Response Audit: ISO/IEC 27035 (Ransomware Case)

[![Framework](https://img.shields.io/badge/Framework-ISO/IEC_27035-0055A4?style=flat-square)](https://www.iso.org/standard/62071.html)
[![Tools](https://img.shields.io/badge/Tools-SIEM_·_IDS_·_GRC-00FF41?style=flat-square)](.)
[![Gaps](https://img.shields.io/badge/Critical_Gaps-6-red?style=flat-square)](.)
[![Result](https://img.shields.io/badge/Result-Executive_Report_Delivered-success?style=flat-square)](.)

## Objective

Audit the Incident Response Plan (IRP) of a simulated organization (SigmaTech) following a ransomware attack. Evaluate the plan against ISO/IEC 27035, identify critical gaps across all five phases, and deliver an executive report with prioritized remediation actions.

## Case Background

> **Organization:** SigmaTech (fictional manufacturing company, ~500 employees)  
> **Incident:** Ransomware attack — 60% of systems encrypted  
> **Detection time:** 72 hours after initial compromise  
> **IR Plan status:** Existed but critically underdeveloped

## ISO/IEC 27035 Framework — Five Phases Evaluated

### Phase 1 — Planning & Preparation

**Score: 62% ⚠️ Partial**

| Finding | Gap | Severity |
|---------|-----|----------|
| No ransomware-specific playbook | No documented response procedure for this attack type | 🔴 Critical |
| No SIEM deployed | No centralized log monitoring | 🔴 Critical |
| Staff not trained in IR procedures | Employees unaware of escalation paths | 🟠 High |

**Recommendations:**
- Deploy a SIEM solution (Splunk/ELK) with real-time alerting rules
- Develop and test incident response playbooks for top 5 threat scenarios
- Conduct quarterly IR tabletop exercises with all relevant staff

### Phase 2 — Detection & Reporting

**Score: 38% 🔴 Critical**

| Finding | Gap | Severity |
|---------|-----|----------|
| 72-hour detection delay | Industry benchmark: < 4 hours | 🔴 Critical |
| No IDS/IPS deployed | Lateral movement went undetected for days | 🔴 Critical |
| No automated alerting | No trigger for anomalous encryption activity | 🔴 Critical |

**Recommendations:**
- Deploy IDS (Suricata/Snort) with ransomware behavioral signatures
- Implement file activity monitoring — alert on mass encryption events
- Configure SIEM correlation rules for anomalous authentication and file access patterns

### Phase 3 — Assessment & Decision

**Score: 71% ⚠️ Partial**

| Finding | Gap | Severity |
|---------|-----|----------|
| No incident classification matrix | Severity assessed ad-hoc | 🟠 High |
| No defined decision authority | Unclear who can authorize containment | 🟠 High |

**Recommendations:**
- Implement incident classification matrix (P1–P4) with response time SLAs
- Define clear RACI for incident response decisions

### Phase 4 — Response

**Score: 55% ⚠️ Partial**

| Finding | Gap | Severity |
|---------|-----|----------|
| No automatic isolation capability | Manual containment = slow response | 🔴 Critical |
| Backups not verified | Restoration test had never been performed | 🔴 Critical |
| No crisis communication plan | Regulators and clients notified ad-hoc | 🟠 High |

**Recommendations:**
- Implement network segmentation with automated isolation triggers (EDR/SOAR)
- Establish 3-2-1 backup strategy with monthly restoration tests
- Develop crisis communication templates for regulators, clients, and media

### Phase 5 — Lessons Learned

**Score: 20% 🔴 Critical**

| Finding | Gap | Severity |
|---------|-----|----------|
| No post-incident review conducted | Incident closed without documented lessons | 🔴 Critical |
| No metrics tracked | No MTTD/MTTR baseline established | 🟠 High |

**Recommendations:**
- Mandate post-incident review within 5 business days of resolution
- Track MTTD, MTTR, and recurrence rate as IR KPIs

## Audit Summary

| Phase | Score | Status |
|-------|-------|--------|
| 1. Planning & Preparation | 62% | ⚠️ Partial |
| 2. Detection & Reporting | 38% | 🔴 Critical |
| 3. Assessment & Decision | 71% | ⚠️ Partial |
| 4. Response | 55% | ⚠️ Partial |
| 5. Lessons Learned | 20% | 🔴 Critical |
| **Overall IR Maturity** | **49%** | **🔴 Immature** |

## Prioritized Remediation Roadmap

| Priority | Action | Impact | Effort | Timeline |
|----------|--------|--------|--------|----------|
| P1 | Deploy SIEM with ransomware detection rules | Critical | Medium | 30 days |
| P1 | Implement network segmentation + auto-isolation | Critical | High | 45 days |
| P1 | Verify and test backup restoration | Critical | Low | 7 days |
| P2 | Develop IR playbooks (top 5 scenarios) | High | Medium | 30 days |
| P2 | Incident classification matrix | High | Low | 14 days |
| P3 | Crisis communication plan | Medium | Low | 21 days |

**Projected impact of full implementation:**
- MTTD reduction: 72h → < 4h
- MTTR reduction: ~80% improvement estimated
- Compliance gap closure: ISO 27035 maturity from 49% → 85%+

## Key Takeaways

- A documented IR plan that has never been tested is functionally equivalent to having no plan
- Detection speed is the single most impactful variable in ransomware outcomes — every hour of delay increases recovery cost exponentially
- Backup integrity must be verified regularly — untested backups are not backups
- Business context matters: technical gaps must be translated to risk language for executive buy-in (my background in International Business was directly applicable here)

## Tools & Frameworks Referenced

| Tool/Framework | Purpose |
|----------------|---------|
| ISO/IEC 27035 | IR lifecycle standard |
| SIEM (Splunk/ELK) | Centralized log monitoring |
| IDS/IPS (Suricata) | Network intrusion detection |
| NIST 800-61 | IR complementary framework |
| MITRE ATT&CK | Threat actor TTP mapping |

---

📄 [Full Lab Report (PDF)](./lab-report.pdf)  
📄 [IR Standard Procedure (PDF)](./ir-procedure-standard.pdf)  
🌐 [Portfolio](https://ltrujillo96.github.io) · ⚠️ *Educational purposes only — simulated organization*
