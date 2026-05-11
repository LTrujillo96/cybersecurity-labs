# Lab 03 — Digital Forensics: Android Device (Insider Threat Case)

[![Tools](https://img.shields.io/badge/Tools-Autopsy_·_Mobile_Forensics-00FF41?style=flat-square)](.)
[![Standard](https://img.shields.io/badge/Standard-NIST_SP_800--101-0055A4?style=flat-square)](https://csrc.nist.gov/publications/detail/sp/800-101/rev-1/final)
[![Evidence](https://img.shields.io/badge/Evidence_Items-14-orange?style=flat-square)](.)
[![Result](https://img.shields.io/badge/Result-Full_Timeline_Reconstructed-success?style=flat-square)](.)

## Objective

Conduct a forensic examination of a mobile device image in a simulated insider threat scenario. Reconstruct the attack timeline, identify threat actors, catalog digital evidence and produce a forensic report admissible as documentation.

## Case Summary

> **Case:** Insider Threat — Corporate Data Exfiltration  
> **Scenario:** A recently terminated employee is suspected of leaking confidential company data and selling it in underground markets, with the assistance of current employees.

**Threat actors identified:**
- **Primary suspect:** Terminated employee — orchestrated the exfiltration
- **Danny Rand:** External cybercriminal contact — monetized stolen data
- **Jessica:** Internal employee — provided access to sensitive `/etc/shadow` file
- **Matt Murdock:** Internal accomplice — facilitated the introduction to Danny Rand (intellectual participant)

## Methodology — NIST SP 800-101

### Phase 1 — Evidence Acquisition

```bash
# Create forensic image with hash verification (integrity chain)
dd if=/dev/sdX of=android_dump.img bs=4096
md5sum android_dump.img    > android_dump.md5
sha256sum android_dump.img > android_dump.sha256

# Never work on original — always use the forensic copy
```

**Chain of custody established:** Original device → Write blocker → Forensic image → Analysis copy

### Phase 2 — File System Analysis (Autopsy)

```bash
# Launch Autopsy with case configuration
autopsy --case insider_threat_case --image android_dump.img

# Key modules executed:
# - Recent Activity
# - Hash Lookup (NSRL database)
# - File Type Identification
# - Deleted File Recovery
# - Keyword Search
# - Communication Artifacts
```

**File system structure analyzed:** EXT4 partition, internal storage, app sandboxes

### Phase 3 — Deleted File Recovery

Autopsy's file carving recovered **847 files** previously deleted, including:

- Corporate documents with proprietary data
- Screenshots of internal CRM systems
- The `/etc/shadow` file from a company server (critical evidence)
- APK installation files for non-approved applications

### Phase 4 — Communication Analysis

**SQLite databases examined:**

| App | Database | Finding |
|-----|----------|---------|
| SMS/MMS | `mmssms.db` | Coordination messages with Matt Murdock |
| Telegram | `cache4.db` | Encrypted channel with Danny Rand — data exfil |
| WhatsApp | `msgstore.db` | Contact with Jessica — shadow file received |
| Google Drive | App cache | Evidence of bulk file uploads (non-corporate account) |

### Phase 5 — Attack Timeline Reconstruction

```
[Week -3]  Jessica provides /etc/shadow file to suspect via WhatsApp
[Week -2]  Suspect installs VPN app (subsequently deleted — recovered by Autopsy)
[Week -2]  Matt Murdock introduces suspect to Danny Rand via Telegram
[Week -1]  Bulk upload of corporate files to personal Google Drive account
[Week -1]  Screenshots of CRM system captured (47 images found)
[Day  -1]  /etc/shadow cracked offline (GPU-based password cracking implied)
[Day   0]  Suspect terminated by company
[Day  +1]  Danny Rand begins monetizing data in underground markets
```

## Evidence Catalog (14 Items)

| # | Item | Type | Hash Verified |
|---|------|------|--------------|
| E01 | `/etc/shadow` (company server) | Critical document | ✅ |
| E02 | Telegram conversation — Danny Rand | Communication | ✅ |
| E03 | WhatsApp conversation — Jessica | Communication | ✅ |
| E04 | 47 CRM screenshots | Images | ✅ |
| E05 | VPN app install/uninstall logs | System artifact | ✅ |
| E06 | Google Drive upload logs | App artifact | ✅ |
| E07–E14 | Corporate documents (recovered deleted) | Documents | ✅ |

## Key Takeaways

- Deleted files are recoverable — secure wipe is mandatory for sensitive devices
- Encrypted messaging apps (Telegram) leave metadata artifacts even without message content
- Insider threats are harder to detect than external — monitoring of data exfiltration paths is critical
- Chain of custody must be established at acquisition — any break can invalidate evidence

## Tools Used

| Tool | Purpose |
|------|---------|
| Autopsy 4.x | Primary forensic analysis platform |
| File carving | Deleted file recovery |
| SQLite Browser | App database analysis |
| dd / sha256sum | Forensic image acquisition and integrity |

---

📄 [Full Lab Report (PDF)](./lab-report.pdf)  
🌐 [Portfolio](https://ltrujillo96.github.io) · ⚠️ *Educational purposes only — simulated case study*
