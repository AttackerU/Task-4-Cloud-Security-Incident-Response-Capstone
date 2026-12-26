# Digital Forensics and Evidence Handling Plan — SecureCloud Technologies Pvt. Ltd.

**Document ID:** `SCT-FOR-001`  
**Standard Alignment:** NIST SP 800-86 (*Guide to Integrating Forensic Techniques into Incident Response*) & ISO/IEC 27037 / ISO 27001 `A.5.28`  
**Owner:** Digital Forensics Investigator / CISO

> **Simulation Notice:** Forensic procedures, evidence locker names, and case examples align with the fictional organization SecureCloud Technologies Pvt. Ltd. and simulated case `IR-2026-0412`.

---

## 1. Purpose & Forensic Readiness Principles

When a cybersecurity incident escalates to potential data theft, insider misuse, or regulatory/legal scrutiny, ad-hoc troubleshooting can overwrite volatile memory, alter timestamps, or invalidate admissibility. This plan mandates **forensically sound handling** across all cloud, network, and endpoint evidence.

![Digital Evidence Handling Workflow](../11-Diagrams/Digital-Evidence-Handling.png)

*Figure 1: Digital Evidence Handling & Chain of Custody Workflow ([Digital-Evidence-Handling.png](../11-Diagrams/Digital-Evidence-Handling.png)).*

```mermaid
flowchart LR
    A["1. Identify"] --> B["2. Collect (Order of Volatility)"]
    B --> C["3. Hash (SHA-256)"]
    C --> D["4. Preserve (WORM Locker)"]
    D --> E["5. Document (Chain of Custody)"]
    E --> F["6. Analyze (Working Copy Only)"]
```

---

## 2. Nine-Phase Evidence Handling Lifecycle

### 2.1 Evidence Identification
- Map all volatile and persistent data sources relevant to the incident:
  - **Cloud Control & Data Plane:** CloudTrail JSON logs, S3 Server Access / Data Event logs, IAM credential reports, VPC Flow Logs, WAF logs.
  - **Identity & SaaS:** Enterprise IdP authentication/risk JSON logs, email gateway message headers.
  - **Endpoints & Compute:** Laptop RAM (`SC-LPT-047`), disk/EBS volume snapshots, container runtime logs (`stdout`/auditd).

### 2.2 Evidence Collection (Order of Volatility)
Following **RFC 3227** & **NIST SP 800-86**, collect most volatile evidence first:
1. **Volatile Memory (RAM) & Active Network State:** Capture RAM dump on `SC-LPT-047` (using signed LiME/Magnet/WinPmem collector) and active cloud STS sessions *before* rebooting or terminating instances.
2. **Cloud Ephemeral Logs & Caches:** Export IdP sign-in logs, WAF logs, and temporary container logs before retention roll-over.
3. **Cloud Storage & Disk Snapshots:** Create point-in-time EBS/VM snapshots and copy them into the isolated **Forensic Clean-Room Account**.
4. **Immutable Audit Logs:** Export raw CloudTrail `.json.gz` and S3 Data Event archives covering `T - 7 days` through `T + 24 hours`.

### 2.3 Evidence Preservation
- **Never investigate on original media.** Immediately mark raw exports as **Read-Only** and store them inside the WORM-locked **Forensic S3 Evidence Locker** (`sct-forensics-evidence-worm`, Compliance Mode Object Lock, KMS CMK restricted strictly to Forensics Lead).
- Physical hardware (e.g., seized laptop or hardware token) is placed in an anti-static tamper-evident bag with a physical evidence tag inside a dual-key access-controlled safe.

### 2.4 Evidence Integrity (SHA-256 Hashing Procedure)
Cryptographic hashing proves that acquired digital artifacts have not been altered, corrupted, or tampered with between acquisition, transfer, and courtroom/audit presentation.

**Mandatory SHA-256 Procedure:**
1. Immediately upon acquisition (at source or clean-room staging volume), compute the **SHA-256 digest** of every collected file, log archive, memory dump, and disk image:
   - *Linux/macOS:* `sha256sum EVD-2026-0412-001.tar.gz > EVD-2026-0412-001.sha256`
   - *Windows PowerShell:* `Get-FileHash -Algorithm SHA256 .\EVD-2026-0412-003.raw | Format-List`
2. Record the exact 64-character hexadecimal SHA-256 hash in the **Chain of Custody Log** (`SCT-COC-001`) alongside UTC timestamp and collector name.
3. Whenever evidence is copied to an analysis workstation or transferred to external legal counsel, **re-compute SHA-256** and verify an exact byte-for-byte match before beginning analysis.

### 2.5 Evidence Analysis
- Create a **verified working copy** in the isolated Forensic Analysis VPC (no outbound internet access).
- Perform timeline reconstruction (`log2timeline`/Plaso, Athena/Splunk queries on CloudTrail JSON), keyword/IOC searches, and browser history/phishing artifact extraction on the working copy only.
- Cross-check NTP clock offsets across IdP, CloudTrail, and endpoint logs so all events align accurately in UTC.

### 2.6 Evidence Documentation
- Maintain contemporaneous investigator notes detailing every command executed, tool version used, UTC timestamp, and analytical finding.
- Distinguish **observed forensic facts** (e.g., *"CloudTrail records `CreateAccessKey` at `10:15:44Z` from `198.51.100.77`"*) from **analytical inferences** (e.g., *"Consistent with automated script execution following AiTM hijack"*).

### 2.7 Evidence Storage
- **Digital Storage:** Isolated Forensic AWS Account (`sct-forensics-evidence-worm`), SSE-KMS encrypted with dedicated Forensics CMK, MFA-Delete & S3 Object Lock (minimum 3-year retention for P1 incidents, 7 years if legal hold applies).
- **Physical Storage:** Locked, badge-logged, CCTV-monitored evidence cabinet at Bengaluru HQ for physical laptops/drives.

### 2.8 Evidence Transfer
- Internal or external transfers (e.g., to external DFIR retainer or Legal Counsel) use encrypted, authenticated channels (pre-signed mTLS/S3 clean transfer or FIPS 140-3 encrypted drive sent via tracked courier).
- Both **Releasing Custodian** and **Receiving Custodian** must sign the Chain of Custody form and independently verify the SHA-256 hash upon receipt.

### 2.9 Chain of Custody Governance
Why forensic documentation matters:
- **Legal & Regulatory Admissibility:** Demonstrates unbroken custody and cryptographic integrity if litigation, law enforcement referral, or regulatory inquiry (e.g., DPDP Act / GDPR / cyber insurance claim) occurs.
- **Audit Defensibility:** Proves to enterprise customers and ISO 27001 auditors exactly what data was—and was *not*—accessed.
- **Reproducibility:** Enables an independent third-party investigator to re-run the analysis on the exact preserved dataset and reach the same conclusions.
