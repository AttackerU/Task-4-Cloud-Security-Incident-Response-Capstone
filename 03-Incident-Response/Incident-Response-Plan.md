# Incident Response Plan (IRP) — SecureCloud Technologies Pvt. Ltd.

**Document ID:** `SCT-IRP-001`  
**Version:** 2.0  
**Framework Alignment:** NIST SP 800-61 Rev. 3 & ISO/IEC 27001:2022 (`A.5.24–A.5.28`)  
**Owner:** CISO / Incident Response Lead

> **Simulation Notice:** This Incident Response Plan is tailored for the fictional organization SecureCloud Technologies Pvt. Ltd. and serves as an industry-grade operational baseline.

---

## 1. Purpose & Incident Response Lifecycle

This plan establishes a repeatable, six-stage framework for preparing for, detecting, containing, eradicating, recovering from, and learning from cybersecurity incidents across SecureCloud's cloud infrastructure, endpoints, CI/CD pipelines, AI services, and IoT fleet.

![Incident Response Workflow](../11-Diagrams/Incident-Response-Workflow.png)

*Figure 1: Six-Stage Incident Response Lifecycle ([Incident-Response-Workflow.png](../11-Diagrams/Incident-Response-Workflow.png)).*

```mermaid
flowchart LR
    P["1. Preparation"] --> I["2. Identification"]
    I --> C["3. Containment"]
    C --> E["4. Eradication"]
    E --> R["5. Recovery"]
    R --> L["6. Lessons Learned"]
    L -.->|Playbook & Control Updates| P
```

---

## 2. Incident Severity Classification Matrix

| Severity | Designation | Criteria & Examples | Initial Response SLA | Containment Target | Update Cadence |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **P1** | **Critical** | Confirmed compromise of privileged cloud account, active customer data exfiltration, production outage >30 min, or ransomware. | **15 minutes** | **1 hour** | Every 30 min to CISO/CEO |
| **P2** | **High** | Compromised standard employee account, suspicious staging bucket access, targeted phishing with credential entry, or high-risk API exploit attempt. | **30 minutes** | **2 hours** | Every 2 hours to CISO |
| **P3** | **Medium** | Malware quarantined by EDR on single laptop, isolated misconfiguration without observed exploitation, or repeated brute-force probes. | **4 hours** | **12 hours** | Daily summary |
| **P4** | **Low** | Benign policy violation, minor vulnerability scan alert, or unsuccessful spam/reconnaissance noise. | **24 hours** | **72 hours** | Weekly metrics report |

---

## 3. Roles, Responsibilities & Escalation Matrix

### 3.1 CSIRT Roles & Responsibilities
- **Incident Commander (IC) — CISO / Security Lead:** Overall authority during P1/P2 events; approves emergency production changes, external communications, and legal engagement.
- **Lead SOC Analyst (Triage & Detection):** Monitors SIEM/GuardDuty alerts, validates IOCs, enriches logs, and initiates initial P1/P2 bridge calls.
- **Cloud Security Engineer (Containment & Hardening):** Executes cloud IAM session revocation, key deactivation, WAF/SG blocks, and storage policy remediation.
- **Digital Forensics Investigator:** Performs volatile memory capture, immutable log export, disk/snapshot imaging, SHA-256 hashing, and chain-of-custody tracking.
- **DevSecOps / IT Administrator:** Rotates secrets, rebuilds clean infrastructure via IaC, isolates affected laptops via MDM/EDR, and patches vulnerabilities.
- **Legal, HR & Executive Liaison:** Assesses statutory breach notification obligations (e.g., DPDP Act / GDPR contractual SLAs), customer advisories, and HR actions.

### 3.2 Incident Escalation Matrix
| Escalation Tier | Trigger Condition | Notified Parties | Maximum Timeframe |
| :--- | :--- | :--- | :---: |
| **Tier 1 (SOC Triage)** | Any SIEM/EDR/GuardDuty alert | On-call SOC Analyst | Immediate (automated page) |
| **Tier 2 (CSIRT Mobilization)** | Confirmed P2/P1 security event or multi-system anomaly | Incident Commander, Cloud Sec Eng, Forensics Lead | Within 15 min of confirmation |
| **Tier 3 (Executive & Legal)** | Confirmed P1 breach, privileged compromise, or PII/customer exposure | CEO, CTO, General Counsel / External Legal | Within 30 min of P1 declaration |
| **Tier 4 (External / Regulatory)** | Confirmed unauthorized customer data exfiltration or statutory breach | Affected Enterprise Customers, CERT-In / Data Protection Authorities, Cyber Insurer | Per legal & contractual SLA (e.g., 6–72 hrs) |

---

## 4. Six-Stage Operational Playbooks

### Stage 1: Preparation
- **Objective:** Ensure people, processes, telemetry, and tooling are ready before an incident occurs.
- **Responsible Team:** CISO, Cloud Security Engineer, SOC Analysts, IT Administrator.
- **Required Activities:** Maintain centralized WORM log archive; pre-stage isolated Forensic Clean-Room VPC; issue FIDO2 hardware keys; conduct semi-annual tabletop exercises; maintain offline emergency contact roster.
- **Tools and Technologies:** Enterprise IdP, Cloud SIEM, AWS Config/CSPM, EDR/MDM, Forensic S3 Evidence Locker, SOAR runbooks.
- **Documentation:** Approved IRP (`SCT-IRP-001`), asset inventory, network diagrams, contact tree, chain-of-custody templates (`SCT-COC-001`).
- **Expected Outcome:** CSIRT can authenticate out-of-band, access immutable logs within 5 minutes, and execute automated containment playbooks.

### Stage 2: Identification
- **Objective:** Detect, correlate, validate, and classify suspicious activity accurately to minimize dwell time.
- **Responsible Team:** SOC Analysts (Lead), Cloud Security Engineer.
- **Required Activities:** Triage SIEM/GuardDuty alerts; correlate IdP impossible-travel events with CloudTrail (`CreateAccessKey`, `AssumeRole`) and S3 Data Events (`GetObject`); verify with employee out-of-band whether login was legitimate; assign Severity (`P1–P4`) and open incident ticket.
- **Tools and Technologies:** Cloud SIEM, GuardDuty, CloudTrail Lake, IdP Risk Logs, EDR Console, Threat Intel feeds.
- **Documentation:** Incident Ticket (`IR-YYYY-NNNN`), initial triage notes, preliminary IOC list, timeline start timestamp.
- **Expected Outcome:** Confirmed scope, severity classification, and CSIRT bridge activation within SLA (15 min for P1).

### Stage 3: Containment
- **Objective:** Stop ongoing attacker access and prevent lateral movement while preserving forensic evidence.
- **Responsible Team:** Cloud Security Engineer (Lead), SOC Analyst, IT Administrator, Forensics Investigator.
- **Required Activities:**
  - *Short-Term Containment:* Revoke active SSO/IdP refresh tokens and STS sessions; deactivate unauthorized IAM access keys; block malicious source CIDRs at WAF/NACL; lock down misconfigured S3 bucket policies; network-isolate compromised employee laptop via EDR without powering off (preserve RAM).
  - *Forensic Preservation:* Snapshot affected EBS volumes and export raw CloudTrail/IdP logs to Forensic Locker *before* destroying resources.
  - *Long-Term Containment:* Apply temporary SCPs restricting migration roles while clean rebuilds proceed.
- **Tools and Technologies:** IdP Admin API, Cloud IAM/STS, WAF/NACLs, EDR Network Quarantine, Forensic Snapshot Scripts.
- **Documentation:** Containment action log (exact UTC timestamps, operator, commands executed), Evidence Acquisition Logs.
- **Expected Outcome:** Attacker session and persistence paths terminated; exfiltration halted; volatile and cloud evidence preserved intact.

### Stage 4: Eradication
- **Objective:** Remove all attacker artifacts, persistence mechanisms, and underlying vulnerabilities from the environment.
- **Responsible Team:** Cloud Security Engineer, DevSecOps Engineer, Forensics Investigator, Development Team.
- **Required Activities:** Delete rogue IAM keys/roles; rotate all secrets exposed in `.env` files, DBs, or APIs via Secrets Manager; reimage compromised employee laptop from golden MDM image; scan Git repositories and CI/CD runners for backdoors; patch exploited misconfigurations in IaC (Terraform).
- **Tools and Technologies:** Secrets Manager, Terraform/IaC, Gitleaks, Trivy, Semgrep, MDM Wipe/Reprovision.
- **Documentation:** Secret rotation ledger, IaC remediation PRs, malware/artifact eradication checklist.
- **Expected Outcome:** Zero residual attacker footholds or exposed credentials remain in cloud, code, or endpoints.

### Stage 5: Recovery & Validation
- **Objective:** Restore affected systems safely to production and verify security posture before resuming normal operations.
- **Responsible Team:** Cloud Ops / IT Administrator, DevSecOps Engineer, SOC Analyst, Incident Commander.
- **Required Activities:** Re-enable user access only after hardware FIDO2 enrollment and password reset; restore altered/deleted data from clean immutable backups if needed; deploy hardened IaC configurations; perform **Recovery Validation** (verify S3 Public Access Block, zero static keys, elevated SIEM watch rules for 14 days, API health & integrity checks).
- **Tools and Technologies:** Immutable Backup Vault, Cloud Config Rules, SIEM Watchlist Dashboards, Automated Smoke Tests.
- **Documentation:** Recovery Validation Sign-Off Checklist, Change Control emergency tickets, heightened monitoring log.
- **Expected Outcome:** Services operating normally with verified security controls and no re-infection or unauthorized access over a 14-day observation window.

### Stage 6: Lessons Learned (Post-Incident Activity)
- **Objective:** Conduct a blameless root-cause review and convert findings into durable engineering and governance improvements.
- **Responsible Team:** Incident Commander (CISO), Entire CSIRT, Engineering Leads, Legal/HR.
- **Required Activities:** Hold formal Post-Incident Review (PIR) within 5 business days of closure; finalize Root Cause Analysis (`5 Whys`); update SIEM detections and IRP playbooks; feed systemic fixes into the 90-Day Security Roadmap; deliver executive briefing.
- **Tools and Technologies:** Risk Register, Ticketing System (Jira), Security Awareness Platform.
- **Documentation:** Final Incident Report, Root Cause Analysis (`SCT-RCA-001`), updated Risk Register, Board/Executive Summary.
- **Expected Outcome:** Measurable reduction in likelihood of recurrence and updated controls tracked to completion.

---

## 5. Communication Plan & Management Notification

| Audience | Channel | Trigger | Content Requirements | Owner |
| :--- | :--- | :--- | :--- | :--- |
| **Internal CSIRT** | Dedicated Encrypted War-Room Channel + Out-of-Band Voice Bridge | P1/P2 Declaration | Live timeline, containment owners, IOCs (never share secrets in chat). | Incident Commander |
| **Executive Management (CEO/CTO/Board)** | Executive Briefing Email + Live Call | P1 within 30 min; P2 within 4 hrs | Business impact, affected data scope, containment status, legal/PR posture, resource needs. | CISO |
| **Affected Employees** | Corporate Email / Direct Manager Call | Account compromise | Password/MFA reset instructions, phishing awareness notice (non-punitive). | IT Admin & HR |
| **Customers & Regulators** | Legal-Approved Security Advisory / Statutory Portal | Confirmed customer PII/data exposure | Factual scope, timeline, protective actions taken, customer remediation steps (no speculation). | General Counsel & CEO |
