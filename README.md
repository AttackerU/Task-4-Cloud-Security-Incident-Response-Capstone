# Task 4 – Cloud Security, Incident Response & Cybersecurity Capstone

**Client Organization (Fictional):** SecureCloud Technologies Pvt. Ltd. (~100 Employees)  
**Modules Covered:** Modules 13–15 (Cloud Security & Governance, Incident Response & Digital Forensics, DevSecOps, AI/IoT Security & Career Development)  
**Engagement ID:** `SCT-CAP-2026-04`

> **SIMULATION & ETHICS DISCLAIMER:** SecureCloud Technologies Pvt. Ltd., incident case `IR-2026-0412`, authentication records, CloudTrail/S3 logs, SHA-256 hashes, RFC 5737 documentation IP addresses (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`), RFC 2606 `.example` domains, and placeholder access keys (`AKIAIOSFODNN7EXAMPLE`) are **100% fictional and simulated** for academic evaluation and industry consulting demonstration. No real environments were scanned or attacked, and no real threat intelligence IOCs or personal data are included.

---

## 1. Project Overview

This repository presents a complete, industry-standard cybersecurity consulting capstone engagement prepared for **SecureCloud Technologies Pvt. Ltd.**, a growing ~100-employee IT Services and Cloud-Based Software Solutions provider migrating its flagship multi-tenant SaaS platform (*SecureDesk Cloud*) to public cloud infrastructure.

During the cloud migration, suspicious authentication events and bulk cloud storage downloads were simulated (**Case `IR-2026-0412`**) to test organizational readiness. This project investigates the simulated compromise, quantifies baseline risks, designs a Zero-Trust cloud architecture, maps controls across leading frameworks, establishes forensic chain-of-custody standards, automates DevSecOps CI/CD security gates, evaluates emerging AI and IoT risks, and delivers an actionable 90-day remediation roadmap alongside an 18-page formal report and 18-slide executive deck.

---

## 2. Project Objectives

1. **Cloud Security & Governance (Module 13):** Architect a Zero-Trust multi-tier cloud environment, build a STRIDE threat model & risk register, evaluate a 36-control baseline checklist, and map controls to **NIST CSF 2.0**, **ISO/IEC 27001:2022**, and **CIS Controls v8.1**.
2. **Incident Response & Digital Forensics (Module 14):** Establish a six-stage **NIST SP 800-61 Rev. 3** Incident Response Plan, investigate simulated incident `IR-2026-0412` with MITRE ATT&CK mapping and 5-Whys Root Cause Analysis, and design a **NIST SP 800-86** SHA-256 Chain-of-Custody framework.
3. **DevSecOps, AI/IoT & Careers (Module 15):** Implement shift-left GitHub Actions CI/CD security gates, assess AI (*SecureAssist AI*, OWASP LLM Top 10) and IoT (~35 office sensors, NISTIR 8259A) risks, create a prioritized 90-day improvement roadmap, and outline a cybersecurity career progression plan.

---

## 3. Fictional Organization Scenario

- **Organization:** SecureCloud Technologies Pvt. Ltd. (Bengaluru HQ, ~100 employees: 42 Engineering/DevOps, 12 Cloud Ops/IT, 4 SecOps, 30 Customer Success/Sales, 12 Exec/Admin).
- **Infrastructure:** Cloud-hosted *SecureDesk Cloud* web app, REST API microservices, managed PostgreSQL DB, encrypted object storage, VMs/containers, GitHub Actions CI/CD, centralized SIEM/logging, ~100 MDM/EDR laptops, *SecureAssist AI* (RAG assistant), and ~35 IoT environmental/access sensors.
- **Simulated Incident (`IR-2026-0412`):** On November 18, 2026, an adversary used an AiTM phishing proxy (`203.0.113.45`) to steal `rohan.mehta@securecloud.example`'s SSO session cookie, replayed it from `198.51.100.77`, assumed an over-privileged `MigrationEngineerRole`, created static key `AKIAIOSFODNN7EXAMPLE` on legacy user `svc-legacy-migrator`, and exfiltrated **1,420 objects (4.83 GB)**—including staging customer ticket exports and `.env.migration`—from `sct-migration-staging-prod-backup` before SOC containment in **21 minutes**.

---

## 4. Technologies & Frameworks

| Category | Standards, Frameworks & Technologies |
| :--- | :--- |
| **Governance & Compliance** | NIST CSF 2.0, ISO/IEC 27001:2022, CIS Critical Security Controls v8.1, CIS Benchmarks |
| **IR & Digital Forensics** | NIST SP 800-61 Rev. 3, NIST SP 800-86, MITRE ATT&CK, RFC 3227, SHA-256 Integrity Hashing |
| **App, AI & IoT Security** | OWASP Top 10, OWASP API Security Top 10, OWASP Top 10 for LLM Applications, NIST AI RMF, NISTIR 8259A |
| **Cloud & Identity** | Multi-Tier VPC (`10.20.0.0/16`), Enterprise SSO (OIDC/SAML 2.0), FIDO2/WebAuthn MFA, Org SCPs, KMS CMKs, WORM Object Lock |

---

## 5. Target Cloud & Security Architecture

![Secure Cloud Architecture](11-Diagrams/Cloud-Architecture.png)

*Figure 1: Zero-Trust Multi-Tier Cloud Architecture (`SCT-ARCH-001`).*

---

## 6. Repository Folder Structure & Navigation

```text
Task-4-Cloud-Security-Incident-Response-Capstone/
├── README.md                                  # Master navigation & project overview
├── REFERENCES.md                              # Authoritative standards & official URLs
├── 01-Cloud-Security/
│   ├── Cloud-Architecture.md                  # Zero-Trust multi-tier VPC architecture
│   ├── Cloud-Security-Checklist.md            # 36-control hypothetical assessment across 12 domains
│   ├── Threat-Model.md                        # STRIDE threat model & trust boundaries
│   └── Cloud-Risk-Assessment.md               # Quantified 10-risk register (L x I)
├── 02-Security-Frameworks/
│   └── Framework-Control-Mapping.md           # NIST CSF 2.0 <-> ISO 27001:2022 <-> CIS v8.1
├── 03-Incident-Response/
│   ├── Incident-Response-Plan.md              # 6-stage IRP, P1-P4 SLAs & escalation matrix
│   ├── Incident-Scenario.md                   # Case IR-2026-0412 executive investigation & logs
│   ├── Incident-Timeline.md                   # UTC chronological timeline & MTTD/MTTC metrics
│   ├── Indicators-of-Compromise.md            # Simulated RFC 5737 & .example IOCs
│   └── Root-Cause-Analysis.md                 # 5-Whys RCA & CAPA plan
├── 04-Digital-Forensics/
│   ├── Evidence-Handling-Plan.md              # NIST SP 800-86 lifecycle & SHA-256 procedures
│   ├── Chain-of-Custody-Template.md           # Sample records & reusable CoC template
│   └── Forensic-Analysis.md                   # RAM, disk & CloudTrail/S3 forensic findings
├── 05-DevSecOps/
│   ├── DevSecOps-Security-Plan.md             # 13-domain shift-left security plan & tool comparison
│   ├── Secure-CICD-Workflow.md                # CI/CD hardening & OIDC keyless specification
│   └── github-actions/
│       └── security-workflow.yml              # Validated GitHub Actions security pipeline
├── 06-AI-IoT-Security/
│   ├── AI-Security-Assessment.md              # SecureAssist AI risk matrix (OWASP LLM Top 10)
│   └── IoT-Security-Assessment.md             # IoT threat model, checklist & VLAN/mTLS controls
├── 07-Remediation-Roadmap/
│   └── 90-Day-Security-Roadmap.md             # Phased 16-task remediation plan (Days 1-90)
├── 08-Career-Development/
│   └── Cybersecurity-Career-Roadmap.md        # 6 roles, tiered certifications & 12-month plan
├── 09-Reports/
│   ├── Capstone-Report.md                     # Complete 21-section academic/consulting report
│   └── Capstone-Report.pdf                    # Formatted 18-page PDF deliverable
├── 10-Presentation/
│   ├── Executive-Presentation.pptx            # 18-slide executive presentation deck
│   └── Executive-Presentation.pdf             # PDF export of presentation
└── 11-Diagrams/
    ├── Cloud-Architecture.png                 # Target Zero-Trust cloud architecture
    ├── Cloud-Threat-Model.png                 # STRIDE threat model & trust boundaries
    ├── Incident-Attack-Path.png               # IR-2026-0412 attack path & containment
    ├── Incident-Response-Workflow.png         # 6-stage IR lifecycle & P1-P4 SLAs
    ├── Digital-Evidence-Handling.png          # Forensic lifecycle & sample CoC hashes
    ├── DevSecOps-Pipeline.png                 # CI/CD security gates & SLAs
    └── AI-IoT-Threat-Model.png                # AI & IoT security architecture
```

### Quick Navigation Links
- **Reports & Presentation:** [Capstone Report (MD)](09-Reports/Capstone-Report.md) | [Capstone Report (PDF)](09-Reports/Capstone-Report.pdf) | [Executive Presentation (PPTX)](10-Presentation/Executive-Presentation.pptx) | [Executive Presentation (PDF)](10-Presentation/Executive-Presentation.pdf)
- **Cloud & Governance:** [Cloud Architecture](01-Cloud-Security/Cloud-Architecture.md) | [Threat Model](01-Cloud-Security/Threat-Model.md) | [Risk Assessment](01-Cloud-Security/Cloud-Risk-Assessment.md) | [Security Checklist](01-Cloud-Security/Cloud-Security-Checklist.md) | [Framework Mapping](02-Security-Frameworks/Framework-Control-Mapping.md)
- **Incident Response & Forensics:** [Incident Response Plan](03-Incident-Response/Incident-Response-Plan.md) | [Incident Scenario](03-Incident-Response/Incident-Scenario.md) | [Timeline](03-Incident-Response/Incident-Timeline.md) | [IOCs](03-Incident-Response/Indicators-of-Compromise.md) | [Root Cause Analysis](03-Incident-Response/Root-Cause-Analysis.md) | [Evidence Handling](04-Digital-Forensics/Evidence-Handling-Plan.md) | [Chain of Custody](04-Digital-Forensics/Chain-of-Custody-Template.md) | [Forensic Analysis](04-Digital-Forensics/Forensic-Analysis.md)
- **DevSecOps, AI/IoT & Strategy:** [DevSecOps Plan](05-DevSecOps/DevSecOps-Security-Plan.md) | [CI/CD Spec](05-DevSecOps/Secure-CICD-Workflow.md) | [GitHub Actions YAML](05-DevSecOps/github-actions/security-workflow.yml) | [AI Assessment](06-AI-IoT-Security/AI-Security-Assessment.md) | [IoT Assessment](06-AI-IoT-Security/IoT-Security-Assessment.md) | [90-Day Roadmap](07-Remediation-Roadmap/90-Day-Security-Roadmap.md) | [Career Roadmap](08-Career-Development/Cybersecurity-Career-Roadmap.md) | [References](REFERENCES.md)

---

## 7. Security Tools Integrated

- **Secrets & Code Security:** `Gitleaks`, GitHub Secret Scanning & Push Protection, `Semgrep`, GitHub Advanced Security (`CodeQL`).
- **Dependencies, IaC & Containers:** `Dependabot`, `Trivy` (Filesystem, Config/IaC, Container Images), `Cosign` / CycloneDX SBOMs.
- **Dynamic Testing & Edge Defense:** `OWASP ZAP` (authorized staging DAST), Managed WAF (OWASP Core Rules), API Gateway JWT/Schema validation.
- **Cloud Monitoring & Forensics:** CloudTrail + S3 Data Events, Cloud SIEM (`SIEM-IAM-014`), GuardDuty, SOAR auto-revocation, EDR/MDM, `WinPmem`, `Volatility 3`, `FTK Imager`, `SHA-256` WORM Evidence Locker.

---

## 8. Key Findings & 90-Day Improvement Strategy

### Baseline & Incident Findings (Hypothetical / Simulated)
- **Baseline Checklist Maturity:** Only **22.2% (8/36)** of assessed cloud controls were fully implemented (`44.4%` partially implemented; `33.3%` not implemented).
- **Critical Risks Identified:** Phishable TOTP MFA (`RSK-01`, Score 25), misconfigured migration object storage (`RSK-02`, Score 20), and excessive IAM permissions/static keys (`RSK-03`, Score 20)—all three chained directly in simulated case `IR-2026-0412`.
- **Containment vs. Dwell Time:** SOC containment succeeded in **21 minutes** after detection, but audit-only impossible-travel logging resulted in a **2-hour 7-minute** dwell time.

### 90-Day Remediation Strategy
- **Phase 1 (Days 1–30 — Immediate):** Enforce Org SCPs blocking `iam:CreateAccessKey` & public S3; issue FIDO2 hardware keys; enable S3 Data Events globally; purge `.env` files & rotate secrets; close `0.0.0.0/0` security groups; deploy `<2-min` SOAR impossible-travel auto-revocation.
- **Phase 2 (Days 31–60 — Strengthening):** Implement `-adm` JIT PAM; build isolated WORM Security Log Archive; deploy GitHub Actions CI/CD security gates; segment IoT onto `VLAN 40-IoT` + mTLS; harden *SecureAssist AI* PII/prompt guardrails.
- **Phase 3 (Days 61–90 — Governance & Maturity):** Deploy cross-region WORM Backup Vault & `<2-hr` DR drill; execute IR tabletop; complete staff OWASP/AiTM training; reach `>=90%` checklist maturity for ISO/IEC 27001 readiness.

---

## 9. Ethical Considerations

This project strictly adheres to responsible cybersecurity engineering practices:
- All network scans, DAST workflows (`security-workflow.yml`), and forensic playbooks are explicitly scoped for **authorized organizational environments** only.
- No real credentials, proprietary business secrets, personally identifiable information (PII), or active threat-actor infrastructure are included.
- Every fictional artifact, log sample, and indicator is clearly labeled as **simulated**.

---

## 10. References

See [REFERENCES.md](REFERENCES.md) for the complete bibliography with official URLs across NIST, ISO/IEC, CIS, MITRE, OWASP, AWS, Azure, GitHub, and IETF standards.
