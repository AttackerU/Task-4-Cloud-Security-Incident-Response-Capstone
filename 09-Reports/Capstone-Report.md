# TASK 4 — CLOUD SECURITY, INCIDENT RESPONSE & CYBERSECURITY CAPSTONE REPORT

**Comprehensive Cybersecurity Architecture, Threat Assessment, Incident Investigation, Digital Forensics, DevSecOps, AI/IoT Security, and 90-Day Governance Strategy**

**Prepared For:** Executive Leadership & Academic Evaluation Committee  
**Client Organization (Fictional):** SecureCloud Technologies Pvt. Ltd.  
**Engagement ID:** `SCT-CAP-2026-04`  
**Modules Covered:** Modules 13, 14, and 15  
**Date:** December 2026  
**Classification:** Academic & Professional Consulting Deliverable (Simulated Data)

---

## 2. Declaration & Project Information

| Project Metadata Field | Details |
| :--- | :--- |
| **Project Title** | Task 4 – Cloud Security, Incident Response & Cybersecurity Capstone |
| **Difficulty Level** | Challenged / Capstone (Modules 13–15) |
| **Fictional Client** | SecureCloud Technologies Pvt. Ltd. (~100 Employees, IT Services & Cloud SaaS) |
| **Simulated Incident Case ID** | `IR-2026-0412` (Compromised Cloud Migration Account & Staging Storage Access) |
| **Standards & Frameworks** | NIST CSF 2.0, NIST SP 800-61 Rev. 3, NIST SP 800-86, ISO/IEC 27001:2022, CIS Controls v8.1, MITRE ATT&CK, OWASP Top 10 / API / LLM |
| **Simulation & Ethics Declaration** | This capstone report integrates fictional organizational profiles, simulated incident logs, RFC 5737 documentation IP addresses (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`), RFC 2606 `.example` domains, and placeholder credentials (`AKIAIOSFODNN7EXAMPLE`). No real systems were scanned, attacked, or breached, and no real threat intelligence IOCs or confidential personal data are included. |

---

## 3. Executive Summary

SecureCloud Technologies Pvt. Ltd., an expanding ~100-employee IT services and cloud SaaS provider, is migrating its flagship multi-tenant *SecureDesk Cloud* platform, REST APIs, relational databases, AI ticket assistant (*SecureAssist AI*), and office environmental IoT telemetry into public cloud infrastructure (`ap-south-1` primary with `ap-southeast-1` disaster recovery). During this migration sprint, rapid delivery pressures introduced temporary security exceptions—most notably broad migration IAM permissions, a legacy static IAM service user, phishable TOTP multi-factor authentication (MFA), and an unprotected migration staging storage bucket lacking data-plane logging enforcement.

To evaluate the organization's readiness, this consulting engagement models and investigates a realistic simulated P1 security incident (**Case `IR-2026-0412`**). In the scenario, an adversary used an Adversary-in-the-Middle (AiTM) phishing proxy (`203.0.113.45`) to intercept the SSO session of a Senior Cloud Migration Engineer (`rohan.mehta@securecloud.example`), replayed the stolen session cookie from an external VPS (`198.51.100.77`), assumed an over-privileged `MigrationEngineerRole`, generated a persistent IAM access key (`AKIAIOSFODNN7EXAMPLE`) on `svc-legacy-migrator`, and exfiltrated **1,420 objects (~4.8 GB)**—including staging customer ticket exports and a plaintext `.env.migration` file—from `sct-migration-staging-prod-backup`. Although the Security Operations Center (SOC) detected the bulk download via SIEM correlation rule `SIEM-IAM-014` and achieved full containment within **21 minutes** (`11:45 UTC`), the dwell time of **2 hours and 7 minutes** exposed systemic governance gaps.

A baseline assessment against 36 core cloud controls revealed that only **22.2% (8/36)** of controls were fully implemented, while **44.4% (16/36)** were partially implemented and **33.3% (12/36)** were not implemented. To close these gaps systematically, this report delivers:
1. A **Zero-Trust Multi-Tier Cloud Architecture** (`SCT-ARCH-001`) isolating edge ingress, private microservices/AI workloads, and encrypted data tiers alongside an isolated WORM Security & DR account.
2. A **STRIDE Threat Model & Risk Register** (`SCT-TM-001`, `SCT-RA-001`) quantifying 10 core cloud risks and aligning controls across **NIST CSF 2.0**, **ISO/IEC 27001:2022**, and **CIS Controls v8.1**.
3. A six-stage **Incident Response Plan** (`SCT-IRP-001`) and **NIST SP 800-86 Digital Forensics & Chain-of-Custody Framework** (`SCT-FOR-001`, `SCT-COC-001`) demonstrated through the full reconstruction of `IR-2026-0412`.
4. A **Shift-Left DevSecOps Security Plan** (`SCT-DEVSEC-001`) backed by an executable GitHub Actions workflow (`security-workflow.yml`), plus dedicated **AI Security** (OWASP LLM Top 10) and **IoT Security** (NISTIR 8259A) assessments.
5. A prioritized **90-Day Cybersecurity Improvement Roadmap** (`SCT-MAP-90D`) and **Cybersecurity Career Development Guide** (`SCT-CAR-001`) empowering SecureCloud's technical staff to sustain long-term maturity.

---

## 4. Table of Contents

1. Cover Page
2. Declaration & Project Information
3. Executive Summary
4. Table of Contents
5. Introduction
6. Organization Overview
7. Secure Cloud Architecture
8. Cloud Threat Model and Risk Assessment
9. Cloud Security Checklist
10. Security Framework Mapping
11. Incident Response Plan
12. Fictional Incident Investigation (`IR-2026-0412`)
13. Incident Timeline and Attack Path
14. Digital Forensics and Chain of Custody
15. DevSecOps Security Plan
16. AI Security Assessment
17. IoT Security Assessment
18. 90-Day Improvement Roadmap
19. Cybersecurity Career Development
20. Conclusion
21. References

---

## 5. Introduction

Modern cloud migrations fundamentally alter an enterprise's trust perimeter. Traditional network perimeters—firewalls, corporate VPNs, and physical server rooms—dissolve when infrastructure becomes software-defined, APIs are exposed globally, and identity providers serve as the master key to compute, storage, and backups. Growing technology organizations frequently encounter a dangerous maturity gap during migration: engineering teams adopt agile cloud primitives faster than governance, identity hardening, and continuous monitoring can mature.

This capstone project addresses that exact real-world challenge across Modules 13, 14, and 15. Rather than treating cloud architecture, governance frameworks, incident response, digital forensics, DevSecOps, AI safety, and IoT hardening as isolated silos, this report synthesizes them into a unified, defense-in-depth consulting engagement for SecureCloud Technologies Pvt. Ltd. Every recommendation is directly traceable from threat identification to architectural design, compliance mapping, operational detection, forensic preservation, and phased executive remediation.

---

## 6. Organization Overview

SecureCloud Technologies Pvt. Ltd. is a fictional ~100-employee IT Services and Cloud-Based Software Solutions firm headquartered in Bengaluru, India, serving small-to-enterprise business clients through its flagship SaaS offering, **SecureDesk Cloud**.

### 6.1 Workforce & Operational Profile

| Department / Function | Headcount | Key Security Exposure & Responsibilities |
| :--- | :---: | :--- |
| **Engineering & DevOps** | 42 | Develops *SecureDesk Cloud* REST APIs, container workloads, *SecureAssist AI* RAG services, and Terraform IaC. |
| **Cloud Operations & IT** | 12 | Administers cloud accounts, Enterprise IdP/SSO, ~100 MDM-managed laptops, and ~35 office IoT sensors. |
| **Cybersecurity / SecOps** | 4 | Comprises 1 CISO/Security Lead, 1 Cloud Security Engineer, and 2 SOC/Forensics Analysts managing SIEM & IR. |
| **Customer Success & Sales** | 30 | Accesses CRM, support ticket portals, and staging customer onboarding exports. |
| **Executive, HR, Finance & Legal** | 12 | Governs enterprise risk, budget approval, regulatory compliance, and vendor/customer contracts. |

### 6.2 Technology Footprint
- **Cloud Platform:** Primary workloads in `ap-south-1` (Mumbai) with cross-region DR in `ap-southeast-1` (Singapore).
- **Applications & Data:** Cloud-hosted web application, REST API microservices, managed PostgreSQL relational database, encrypted cloud object storage, virtual machines, and container workloads.
- **Automation & Emerging Tech:** GitHub Actions CI/CD pipelines, centralized SIEM/logging, *SecureAssist AI* LLM ticket summarization feature, and ~35 IoT environmental/physical access monitoring sensors.

---

## 7. Secure Cloud Architecture

To remediate migration exposures and establish Zero Trust Network Access (ZTNA), SecureCloud's target architecture enforces strict identity verification, three-tier VPC segmentation, ephemeral credentials, and isolated immutable observability.

![Figure 1: Target Secure Cloud Architecture — Zero Trust Multi-Tier VPC](../11-Diagrams/Cloud-Architecture.png)

*Figure 1: Target Secure Cloud Architecture for SecureCloud Technologies Pvt. Ltd. (`SCT-ARCH-001`).*

### 7.1 Architectural Layers & Security Controls
1. **Users, Endpoints & Identity Plane:** All ~100 employee laptops are enrolled in Mobile Device Management (MDM) with Endpoint Detection and Response (EDR) and full-disk encryption. Workforce authentication routes through a centralized Enterprise IdP (SAML 2.0 / OIDC) enforcing conditional access. Privileged administrators and cloud engineers operate dedicated `-adm` accounts protected by phishing-resistant **FIDO2/WebAuthn hardware tokens** and Just-In-Time (JIT) Privileged Access Management (PAM) with 1-hour session expiry. Organization-wide Service Control Policies (SCPs) prohibit root account activity, block `iam:CreateAccessKey` for human/legacy accounts, and enforce account-level storage encryption.
2. **Edge & Public Subnets (`10.20.1.0/24`, `10.20.2.0/24`):** Public ingress traverses Cloud DNS (with DNSSEC and L3/L4 DDoS mitigation) into a managed **Web Application Firewall (WAF)** operating in blocking mode with OWASP Core Rule Sets and per-IP rate limiting (1,000 req/min). An **Application Load Balancer (ALB)** terminates TLS 1.3 (`TLS_AES_256_GCM_SHA384`) and forwards traffic exclusively to private subnets. IoT sensors authenticate separately to a managed **IoT Core MQTT Broker** over TLS 1.3 with per-device X.509 mutual TLS (mTLS).
3. **Private Application Subnets (`10.20.10.0/23`):** Host the **API Gateway** (performing JWT signature verification against IdP JWKS endpoints and OpenAPI schema validation), non-root signed **Web/REST containers**, and **SecureAssist AI** inference services. Inter-service communication uses mTLS and restrictive Security Groups.
4. **Isolated Data Subnets (`10.20.20.0/23` — No Internet Gateway):** Host Multi-AZ **Managed PostgreSQL** with KMS Transparent Data Encryption (TDE) and IAM database authentication, **Secrets Manager** (30-day automatic credential rotation), and **HSM-backed Cloud KMS** Customer Managed Keys (CMKs) with split key-administrator and key-user IAM policies. **Encrypted Object Storage** enforces account-wide Block Public Access, SSE-KMS CMK encryption, versioning, and bucket policies restricted to `aws:SourceVpce` VPC Gateway Endpoints.
5. **Isolated Security, Logging & DR Account:** CloudTrail management logs, S3 Data Events (`GetObject`/`PutObject`), IdP sign-in telemetry, WAF logs, and VPC Flow Logs stream within 60 seconds to a separate Security Log Archive Account protected by **S3 Object Lock (WORM Compliance Mode)**. Automated DB snapshots and object storage replicate cross-region to an immutable Backup Vault in `ap-southeast-1` supporting a **15-minute RPO** and **2-hour RTO**.

### 7.2 Network & Data-Flow Narrative
North–south customer requests enter via HTTPS (TLS 1.3) through WAF and ALB to the API Gateway in the private application subnet, which authorizes the JWT before invoking backend REST services. Backend services fetch short-lived database credentials from Secrets Manager and query PostgreSQL or Object Storage over private VPC endpoints—meaning sensitive data never traverses the public internet. Administrative shell access bypasses public SSH entirely, operating exclusively over **Systems Manager Session Manager** with full session logging archived in the Security Account.

---

## 8. Cloud Threat Model and Risk Assessment

A **STRIDE** threat model (`SCT-TM-001`) was conducted across five trust boundaries: Edge/Internet (`TB-1`), IdP/Cloud Control Plane (`TB-2`), API-to-Microservice (`TB-3`), App-to-Data (`TB-4`), and CI/CD/Endpoints (`TB-5`).

![Figure 2: Cloud Threat Model & Trust Boundaries (STRIDE)](../11-Diagrams/Cloud-Threat-Model.png)

*Figure 2: STRIDE Cloud Threat Model and Trust Boundary Mapping (`SCT-TM-001`).*

### 8.1 Cloud Threat & Risk Assessment Matrix (`SCT-RA-001`)
Risks are scored using `Inherent Risk = Likelihood (1–5) × Impact (1–5)` (`20–25 Critical`, `12–19 High`, `6–11 Medium`, `1–5 Low`).

*Table 1: Prioritized Cloud Security Risk Assessment Register (Hypothetical Pre-Remediation Baseline).*

| Risk ID | STRIDE / Threat Scenario | Affected Assets | L | I | Inherent Score | Core Mitigation Strategy | Residual Score |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| **RSK-01** | **Spoofing:** Credential Compromise & AiTM Session Hijack | Employee SSO, Migration Accounts | 5 | 5 | **25 (Critical)** | FIDO2 hardware MFA, MDM device trust, 1h TTL, SOAR auto-revoke. | **6 (Med)** |
| **RSK-02** | **Info Disclosure:** Misconfigured Cloud Object Storage | Staging & Backup Buckets | 4 | 5 | **20 (Critical)** | Org SCP + Block Public Access, SSE-KMS CMK, VPC Endpoint policies. | **4 (Low)** |
| **RSK-03** | **EoP:** Excessive IAM Permissions & Static Keys | `MigrationEngineerRole`, Service Users | 4 | 5 | **20 (Critical)** | Least-privilege IAM boundaries, SCP blocking static keys, JIT PAM. | **5 (Low)** |
| **RSK-04** | **Info Disclosure:** Data Leakage (`.env` & Git Secrets) | GitHub Repos, Staging Storage | 4 | 4 | **16 (High)** | Gitleaks + GitHub Push Protection, Secrets Manager 30d rotation. | **4 (Low)** |
| **RSK-05** | **Tampering / Info Disc:** Insecure REST & AI APIs (BOLA) | API Gateway, Microservices, AI | 4 | 4 | **16 (High)** | JWT + RBAC/BOLA tests, OpenAPI validation, WAF Block, ZAP DAST. | **6 (Med)** |
| **RSK-06** | **Repudiation:** Inadequate Data-Plane Logging | S3 Data Events, IdP, Endpoints | 4 | 4 | **16 (High)** | Global CloudTrail + S3 Data Events into isolated WORM Security Account. | **4 (Low)** |
| **RSK-07** | **Info Disclosure:** Publicly Exposed Migration Services | Staging VMs (`0.0.0.0/0` SSH/DB) | 3 | 4 | **12 (High)** | Private subnets only, SSM Session Manager, automated Config drift fix. | **3 (Low)** |
| **RSK-08** | **DoS:** Insufficient Backup Protection (No WORM) | DB Snapshots, Object Backups | 3 | 5 | **15 (High)** | Cross-account, cross-region WORM Backup Vault + quarterly DR tests. | **4 (Low)** |
| **RSK-09** | **Info Disc / Tamper:** Weak Encryption / Shared KMS Keys | Legacy Endpoints, Storage Keys | 3 | 4 | **12 (High)** | Enforce TLS 1.2/1.3 globally; split KMS key-admin/key-user policies. | **3 (Low)** |
| **RSK-10** | **EoP / Info Disc:** Uncontrolled AI & IoT Lateral Paths | *SecureAssist AI*, Office Sensors | 3 | 4 | **12 (High)** | `VLAN 40-IoT` + mTLS; AI prompt guardrails, PII redaction, tenant filter. | **6 (Med)** |

---

## 9. Cloud Security Checklist

A 36-control hypothetical baseline assessment (`SCT-CHK-001`) was evaluated across 12 cloud security domains. Overall baseline compliance stood at **22.2% Implemented (8)**, **44.4% Partially Implemented (16)**, and **33.3% Not Implemented (12)**.

*Table 2: Representative High-Priority Controls from the 12-Domain Cloud Security Checklist (Hypothetical Assessment).*

| Control ID | Domain | Security Requirement | Verification Method | Priority | Hypothetical Status | Target Recommendation |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **IAM-02** | IAM | Least-privilege role policies without wildcard `*` | IAM Access Analyzer | Critical | Not Implemented | Scope `MigrationEngineerRole` & enforce boundaries. |
| **IAM-03** | IAM | Elimination of static IAM user access keys | IAM Credential Report | Critical | Not Implemented | Revoke static keys; SCP block `CreateAccessKey`. |
| **MFA-02** | MFA | Phishing-resistant FIDO2/WebAuthn for admins | IdP Auth Policy Check | Critical | Not Implemented | Enroll FIDO2 hardware keys for all privileged staff. |
| **PAM-01** | PAM | Separate `-adm` accounts & JIT elevation | IdP Directory & PAM Logs | Critical | Not Implemented | Issue dedicated `-adm` accounts; 1h JIT approval. |
| **STR-01** | Storage | Account-level Block Public Access globally | S3 Config & Org SCP | Critical | Partially Implemented | Enable across migration sandbox via Org SCP. |
| **STR-02** | Storage | Bucket policies restricted to VPC Endpoints | Bucket Policy `Condition` | Critical | Not Implemented | Mandate `aws:SourceVpce` + `aws:SecureTransport`. |
| **ENC-01** | Encryption | Customer Managed Keys (CMKs) across tiers | RDS/S3/EBS Metadata | High | Partially Implemented | Migrate staging buckets/snapshots to CMKs. |
| **NET-03** | Network | Isolated IoT & guest VLAN segmentation | Switch/Firewall ACLs | High | Not Implemented | Move ~35 IoT sensors to `VLAN 40-IoT` + mTLS. |
| **FW-02** | Firewalls | Zero `0.0.0.0/0` ingress on admin/DB ports | Config `restricted-ssh` | Critical | Partially Implemented | Remove temporary migration SSH rules immediately. |
| **LOG-01** | Logging | Global CloudTrail + S3 Data Events active | CloudTrail Event Selectors | Critical | Partially Implemented | Enable `GetObject`/`PutObject` logging everywhere. |
| **SEC-01** | Secrets | Centralized Secrets Manager (no `.env` files) | Repo & S3 DLP Scan | Critical | Partially Implemented | Purge `.env.migration`; inject secrets at runtime. |
| **BKP-02** | Backup | Immutable cross-region WORM Backup Vault | Vault Lock Policy Check | High | Not Implemented | Replicate encrypted snapshots to `ap-southeast-1`. |
| **VUL-03** | Vuln Mgmt | Automated SAST, SCA, & IaC PR gates | GitHub Branch Status | High | Not Implemented | Enforce `security-workflow.yml` checks on PRs. |
| **IR-01** | IR Ready | Approved IRP & cloud containment playbooks | IRP & Playbook Audit | High | Partially Implemented | Adopt `SCT-IRP-001` & run executive tabletop drill. |

*(Full 36-control checklist available in [Cloud-Security-Checklist.md](../01-Cloud-Security/Cloud-Security-Checklist.md).)*

---

## 10. Security Framework Mapping

To align executive governance, external auditability, and engineering execution, SecureCloud maps all controls across three complementary standards (`SCT-MAP-001`):
- **NIST CSF 2.0** establishes strategic risk outcomes across six functions (**Govern, Identify, Protect, Detect, Respond, Recover**), linking cybersecurity risk directly to executive accountability (`GV`).
- **ISO/IEC 27001:2022** provides a certifiable Information Security Management System (ISMS) and Annex A control baseline demanded by enterprise SaaS buyers.
- **CIS Critical Security Controls v8.1** supplies prescriptive, prioritized technical safeguards (`IG1–IG3`) that engineers implement directly in cloud, endpoint, and CI/CD configurations.

*Table 3: Multi-Framework Control Mapping Matrix (Accurate Official Control References).*

| Control Category | Security Requirement | NIST CSF 2.0 | ISO/IEC 27001:2022 | CIS Controls v8.1 | Required Audit Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Governance & Risk** | Security policy, roles & risk register | `GV.OC`, `GV.RM`, `GV.RR` | `A.5.1`, `A.5.2` | `17.1`, Governance | Signed policy, Steering minutes, `SCT-RA-001`. |
| **Asset Inventory** | Cloud, laptop, AI & IoT inventory | `ID.AM-01`, `ID.AM-02`, `ID.AM-07` | `A.5.9` | `1.1`, `2.1` | Cloud Config export, MDM & IoT registry. |
| **Access Control** | SSO, least-privilege IAM, zero static keys | `PR.AA-01`, `PR.AA-05` | `A.5.15`, `A.5.16`, `A.5.18`, `A.8.2` | `5.1`, `5.4`, `6.1`, `6.8` | IdP export, IAM Credential Report, PAM logs. |
| **Authentication/MFA** | Universal MFA & FIDO2 for admins | `PR.AA-01`, `PR.AA-03` | `A.5.17`, `A.8.5` | `6.3`, `6.4`, `6.5` | IdP Conditional Access JSON, 100% MFA report. |
| **Data & Storage** | CMK encryption, TLS 1.3, Block Public S3 | `PR.DS-01`, `PR.DS-02` | `A.5.12`, `A.8.12`, `A.8.24` | `3.6`, `3.10`, `3.11` | S3 Block Public config, KMS rotation, TLS scan. |
| **Network Security** | 3-tier VPC, WAF Block, IoT VLAN | `PR.IR-01` | `A.8.20`, `A.8.21`, `A.8.22` | `4.4`, `12.2`, `13.4` | VPC route tables, SG audit, WAF & VLAN ACLs. |
| **Secrets & Config** | Vault 30d rotation & CIS hardening | `PR.PS-01`, `PR.AA-02` | `A.8.9` | `4.1`, `4.7` | Secrets Manager logs, CIS benchmark scores. |
| **Logging & SIEM** | Immutable central audit & data logs | `DE.CM-01`, `DE.CM-03`, `DE.AE-02` | `A.8.15`, `A.8.16`, `A.8.17` | `8.2`, `8.5`, `8.9`, `8.11` | CloudTrail/S3 Data settings, WORM Object Lock. |
| **DevSecOps** | SAST, SCA, IaC, container & DAST gates | `ID.RA-01`, `PR.PS-06` | `A.8.8`, `A.8.25`, `A.8.28` | `7.1`, `7.5`, `16.1`, `16.12` | CI workflow logs, Dependabot & SLA metrics. |
| **Backup & DR** | Cross-region WORM backups & drills | `PR.DS-11`, `RC.RP-01` | `A.5.30`, `A.8.13` | `11.2`, `11.3`, `11.4` | Vault Lock policy, signed DR restore report. |
| **IR & Forensics** | 6-stage IRP, SHA-256 CoC & PIR | `RS.MA-01`, `RS.AN-03`, `RS.MI-01`, `RS.CO-02` | `A.5.24`, `A.5.26`, `A.5.28` | `17.1`, `17.2`, `17.4`, `17.7` | Approved `SCT-IRP-001`, CoC logs, PIR docs. |
| **AI/IoT Supply Chain** | Vendor reviews, SBOM, model/firmware | `GV.SC-01`, `ID.RA-09` | `A.5.19`, `A.5.21` | `15.1`, `16.4` | Vendor reviews, SBOMs, signed OTA hashes. |

---

## 11. Incident Response Plan

SecureCloud's Incident Response Plan (`SCT-IRP-001`), aligned with **NIST SP 800-61 Rev. 3** and **ISO/IEC 27001:2022 (`A.5.24–A.5.28`)**, establishes structured roles, severity SLAs, escalation paths, and six operational lifecycle phases.

![Figure 3: Six-Stage Incident Response Lifecycle & Escalation Workflow](../11-Diagrams/Incident-Response-Workflow.png)

*Figure 3: Six-Stage Incident Response Lifecycle and P1–P4 SLA Matrix (`SCT-IRP-001`).*

### 11.1 Lifecycle Stages, Governance & Validation
1. **Preparation:** Security Engineering maintains WORM logging, FIDO2 keys, clean-room forensic VPCs, SOAR containment scripts, and semi-annual tabletop drills.
2. **Identification:** SOC Analysts triage SIEM/GuardDuty alerts within 15 minutes (P1), correlate IdP and CloudTrail telemetry, verify legitimacy out-of-band with the user, and assign `P1–P4` severity.
3. **Containment:** Cloud Security Engineers revoke IdP/STS tokens, deactivate rogue IAM keys, restrict S3 bucket policies, and block adversary CIDRs while Forensics captures volatile RAM and raw logs *prior* to endpoint wipe.
4. **Eradication:** DevSecOps rotates all potentially exposed credentials, deletes unauthorized persistence objects, reimages affected endpoints via MDM, and patches IaC misconfigurations.
5. **Recovery & Validation:** Access is restored only after FIDO2 enrollment, data restoration from verified immutable backups (if required), and a mandatory **14-day heightened SIEM watchlist** confirming zero residual IOCs.
6. **Lessons Learned:** Within 5 business days, the Incident Commander leads a blameless Post-Incident Review (PIR), updates SIEM correlation rules, and enters corrective actions into the 90-Day Roadmap.

**Management Notification & Escalation:** Tier 1 alerts page on-call SOC immediately; Tier 2 mobilizes CSIRT within 15 minutes of P1/P2 confirmation; Tier 3 notifies CEO, CTO, and Legal Counsel within 30 minutes of P1 declaration; Tier 4 coordinates legal-approved customer/regulatory notifications per statutory SLAs.

---

## 12. Fictional Incident Investigation (`IR-2026-0412`)

> **Simulation Disclaimer:** All logs, IP addresses (RFC 5737), `.example` domains, and access keys (`AKIAIOSFODNN7EXAMPLE`) below are completely fictional and simulated for capstone demonstration.

On **November 18, 2026**, at **11:24 UTC**, Cloud SIEM rule `SIEM-IAM-014` triggered a **P1 Critical** alert for anomalous bulk `s3:GetObject` transfers combined with impossible-travel authentication on the account of **Rohan Mehta** (`rohan.mehta@securecloud.example`, Employee ID `SC-EMP-047`).

### 12.1 Investigation Findings & Simulated Telemetry
- **Suspicious Authentication Records:** Following a legitimate login from Bengaluru corporate IP `192.0.2.15` at `09:05:12 UTC`, the employee clicked a spearphishing link (`it-migration@securecloud-support.example`) at `09:38:05 UTC` leading to an AiTM reverse-proxy (`sso-securecloud-auth.example`, `203.0.113.45`). At `09:41:50 UTC`, the attacker replayed the stolen session cookie from `198.51.100.77` (Frankfurt VPS ASN).
- **Simulated CloudTrail Persistence Record (`iam:CreateAccessKey`):** At `10:15:44 UTC`, the assumed `MigrationEngineerRole` created key `AKIAIOSFODNN7EXAMPLE` on legacy service user `svc-legacy-migrator`.
- **Simulated S3 Data Event Exfiltration:** Between `10:29:10 UTC` and `11:18:50 UTC`, `198.51.100.88` executed `1,420` automated `Boto3` `GetObject` requests against `sct-migration-staging-prod-backup`, transferring **4.83 GB** (`4,831,838,208 bytes`), including `exports/staging-customer-tickets-2026-11.csv.gz` (14,500 simulated staging records across 3 pilot tenants) and `config/.env.migration`.

### 12.2 Business Impact & Root Cause Analysis (`SCT-RCA-001`)
- **Business Impact:** High confidentiality impact to staging datasets and `.env.migration` test secrets; Low integrity impact (zero `PutObject`/`DeleteObject` events); Minimal availability impact (production *SecureDesk Cloud* remained 100% operational; simulated response/notification cost ~USD 42,000).
- **Five-Whys Root Cause:** Cloud migration velocity outpaced security governance—temporary migration exceptions (wildcard `MigrationEngineerRole`, un-retired `svc-legacy-migrator`, disabled S3 Block Public Access, audit-only IdP impossible-travel logging, and phishable TOTP MFA) created an unguarded path to staging exports.

---

## 13. Incident Timeline and Attack Path

![Figure 4: Incident Attack Path & Containment Timeline — Case IR-2026-0412](../11-Diagrams/Incident-Attack-Path.png)

*Figure 4: Reconstructed Attack Path, MITRE ATT&CK Mapping, and Containment Summary (`IR-2026-0412`).*

*Table 4: Condensed Chronological Timeline & MITRE ATT&CK Alignment (Simulated Case `IR-2026-0412`).*

| Timestamp (UTC) | Stage / MITRE ATT&CK | Telemetry Event Summary |
| :--- | :--- | :--- |
| `09:05:12` | Baseline (IdP) | Legitimate login from Bengaluru corporate IP `192.0.2.15` (`SC-LPT-047`). |
| `09:14:22` | Initial Access (`T1566.002`) | Spearphishing email arrives from `it-migration@securecloud-support.example`. |
| `09:38:05` | Credential Theft (`T1557`) | Employee authenticates on AiTM proxy `203.0.113.45` (`sso-securecloud-auth.example`). |
| `09:41:50` | Session Hijack (`T1539`) | Attacker replays session cookie from `198.51.100.77` (impossible-travel flag logged). |
| `10:02:18` | Privilege Access (`T1078.004`) | Attacker invokes `sts:AssumeRole` on over-privileged `MigrationEngineerRole`. |
| `10:15:44` | Persistence (`T1098.001`) | `iam:CreateAccessKey` generates `AKIAIOSFODNN7EXAMPLE` on `svc-legacy-migrator`. |
| `10:24–11:18` | Discovery & Exfil (`T1619`, `T1530`) | `198.51.100.88` lists buckets and downloads `1,420` objects (`4.83 GB`) via `GetObject`. |
| `11:24:00` | **SIEM Detection** | Rule `SIEM-IAM-014` triggers P1 Critical Alert (MTTD: 1h 46m from hijack). |
| `11:39:15` | Forensic Preservation | CloudTrail, IdP logs, and `SC-LPT-047` RAM exported to WORM Locker (`EVD-001`..`003`). |
| `11:45:00` | **Full Containment (21m)** | Sessions revoked, `AKIAIOSFODNN7EXAMPLE` deactivated, CIDRs blocked, bucket locked. |
| `12:30:00` | Eradication | `.env.migration` secrets rotated, `svc-legacy-migrator` deleted, phishing quarantined. |
| `Nov 19 16:00` | Recovery & Validation | Laptop reimaged, FIDO2 enrolled, scoped role deployed, 14-day SIEM watch active. |

---

## 14. Digital Forensics and Chain of Custody

Aligned with **NIST SP 800-86** and **ISO/IEC 27037**, SecureCloud's Digital Forensics Plan (`SCT-FOR-001`) governs identification, volatile-first collection (RAM → ephemeral logs → disk/cloud snapshots → audit archives), **SHA-256 cryptographic hashing**, immutable WORM preservation, working-copy-only analysis, and auditable Chain of Custody (`SCT-COC-001`).

![Figure 5: Digital Forensics & Chain-of-Custody Workflow](../11-Diagrams/Digital-Evidence-Handling.png)

*Figure 5: NIST SP 800-86 Digital Evidence Handling Lifecycle and Sample SHA-256 Chain-of-Custody Records.*

**Why Integrity & Documentation Matter:** Computing SHA-256 digests immediately upon collection proves mathematically that zero bytes were altered during storage or transfer to external legal counsel. Coupled with contemporaneous transfer signatures, strict UTC normalization, and separation between raw facts and analytical conclusions, Chain-of-Custody documentation guarantees legal admissibility, regulatory audit defensibility, and scientific reproducibility. Forensic examination of `EVD-2026-0412-001` through `EVD-2026-0412-005` confirmed zero endpoint malware on `SC-LPT-047` and verified that zero objects were modified or deleted in cloud storage.

---

## 15. DevSecOps Security Plan

To prevent secrets leakage and insecure IaC deployments from reaching production, SecureCloud integrates automated security gates across every Git commit, pull request, container build, and staging deployment (`SCT-DEVSEC-001`).

![Figure 6: DevSecOps CI/CD Security Pipeline & Automated Release Gates](../11-Diagrams/DevSecOps-Pipeline.png)

*Figure 6: SecureCloud GitHub Actions DevSecOps Pipeline and Vulnerability SLAs.*

### 15.1 Pipeline Controls & Tooling Architecture
- **Pre-Commit & Git Security:** Branch protection on `main` (2 approvals, signed commits, CODEOWNERS), GitHub Push Protection, and local `Gitleaks` hooks block `.env` files or API keys before push.
- **Automated CI Workflow ([security-workflow.yml](../05-DevSecOps/github-actions/security-workflow.yml)):**
  - *Secrets & SAST:* `Gitleaks` + `Semgrep` (OWASP Top 10, audit, secrets rules) upload SARIF findings and block PRs on High/Critical hits.
  - *SCA & IaC:* `Dependabot` + `Trivy FS` scan dependencies; `Trivy Config` validates Terraform/Kubernetes manifests against CIS Benchmarks.
  - *Container & DAST:* Non-root distroless container images are scanned by `Trivy Image`, accompanied by CycloneDX SBOMs; `OWASP ZAP` executes baseline scans against authorized staging endpoints (`https://staging-api.securecloud.example`).
- **Keyless Deployment & SLAs:** Deployments authenticate via short-lived **GitHub OIDC tokens** (eliminating long-lived cloud keys in CI secrets). Critical CVEs follow a **24–48 hour** remediation SLA, High **14 days**, and Medium **30 days**.

---

## 16. AI Security Assessment

SecureCloud's *SecureAssist AI* uses Retrieval-Augmented Generation (RAG) over support tickets and internal knowledge bases (`SCT-AI-001`), creating exposure to **OWASP Top 10 for LLM Applications** threats.

![Figure 7: AI & IoT Security Architecture and Threat Surfaces](../11-Diagrams/AI-IoT-Threat-Model.png)

*Figure 7: Defense-in-Depth Architecture for SecureAssist AI and Office/Server-Room IoT Devices.*

### 16.1 Key AI Risks & Mitigations
1. **Indirect Prompt Injection (`LLM01` — Critical):** Malicious instructions embedded inside customer support tickets could hijack model behavior. *Mitigation:* Strict separation of system prompts vs. ticket data, input/output guardrail classifiers, HTML/markdown stripping, and read-only tool permissions.
2. **Sensitive Information & Cross-Tenant Disclosure (`LLM02` — Critical):** Tickets may contain customer PII or tokens. *Mitigation:* Automated PII redaction (Presidio/DLP) prior to LLM inference, mandatory `tenant_id` metadata filters on every vector database query, and contractual Zero-Data-Retention LLM endpoints.
3. **RAG Poisoning (`LLM04` — High) & Supply Chain (`LLM03` — High):** Enforced reviewer approval for knowledge-base updates, `safetensors` format instead of unsafe `pickle` serialization, SHA-256 weight verification, and SIEM monitoring of guardrail blocks and anomalous token spikes.

---

## 17. IoT Security Assessment

SecureCloud operates ~35 environmental and badge sensors across headquarters and server closets (`SCT-IOT-001`). Previously sharing corporate Wi-Fi without per-device certificates, these devices posed a **Critical (Score 20)** lateral-movement risk.

### 17.1 IoT Risks, Checklist & Controls
- **Network Isolation:** Migrate all sensors onto dedicated **`VLAN 40-IoT`** with 802.1X/NAC authentication and deny-all east-west ACLs blocking access to employee laptops and cloud VPNs.
- **Identity & Encryption:** Eliminate factory default passwords and plaintext HTTP/MQTT (`1883`); issue per-device X.509 certificates stored in hardware secure elements authenticating via **TLS 1.3 mTLS** on port `8883`.
- **Firmware & Supply Chain:** Disable UART/JTAG debug ports, enforce ECDSA + SHA-256 signed Over-The-Air (OTA) firmware updates, ingest device heartbeat/disconnect logs into SIEM, and require 5-year vendor CVE support SLAs.

---

## 18. 90-Day Improvement Roadmap

Remediation tasks (`SCT-MAP-90D`) are sequenced by risk reduction impact across three 30-day phases:

*Table 5: Prioritized 90-Day Cybersecurity Improvement Roadmap Summary.*

| Phase | Timeline | Task IDs | Key Deliverables & Owners | Success Metric |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1: Immediate Security Improvements** | Days 1–30 | `RM-01` – `RM-06` | Org SCPs blocking `CreateAccessKey` & public S3 (`Cloud Sec Eng`); FIDO2 hardware keys (`IT Admin`); S3 Data Events & `.env` purge (`Cloud Sec Eng`); secret rotation (`DevSecOps`); close `0.0.0.0/0` SGs (`Cloud Sec Eng`); SOAR impossible-travel auto-revoke (`SOC Analyst`). | `0` public buckets; `0` static IAM user keys; `100%` admin FIDO2; `<2 min` SOAR session revoke. |
| **Phase 2: Security Strengthening** | Days 31–60 | `RM-07` – `RM-12` | Separate `-adm` JIT PAM (`IT Admin`); WORM Security Log Account (`Cloud Sec Eng`); GitHub Actions DevSecOps gates (`DevSecOps`); `VLAN 40-IoT` + mTLS (`IT Admin`); *SecureAssist AI* guardrails (`Dev Team`); 30d secret rotation (`DevSecOps`). | `100%` prod repos gated; `100%` IoT segmented; `0` AI PII leaks; `100%` WORM log coverage. |
| **Phase 3: Governance & Maturity** | Days 61–90 | `RM-13` – `RM-16` | Cross-region WORM Backup Vault & DR drill (`IT Admin`); Executive IR tabletop (`CISO/SOC`); OWASP & AiTM awareness (`CISO`); ISO 27001 / NIST CSF 2.0 audit & Board KPI dashboard (`CISO`). | `<2 hr` sandbox DR restore; `>=95%` training; `>=90%` checklist controls Implemented; `0` Critical risks. |

---

## 19. Cybersecurity Career Development

To sustain these capabilities internally, SecureCloud's talent roadmap (`SCT-CAR-001`) maps six core cybersecurity roles across technical skills, tooling, hands-on labs, and tiered certifications:

| Role | Core Focus & Key Tooling | Beginner Certs | Intermediate Certs | Advanced Certs |
| :--- | :--- | :--- | :--- | :--- |
| **Cloud Security Engineer** | IAM, SCPs, VPCs, KMS, Terraform (`Checkov`, `Trivy`, AWS Config) | Security+ | AWS Security – Specialty, Azure AZ-500 | CCSP, CISSP |
| **SOC Analyst** | SIEM correlation, log triage, hunting (`Splunk`, `Sentinel`, `EDR`) | Security+ | CySA+ | GCIH, GCIA |
| **Incident Response Analyst** | Containment, scoping, playbooks, crisis ops (`SOAR`, `Velociraptor`) | Security+ | CySA+, GCIH, CEH | GCFA, CISSP |
| **Digital Forensics Investigator** | RAM/disk/cloud forensics, SHA-256 CoC (`Volatility 3`, `Plaso`, `FTK`) | Security+ | CySA+, CHFI | GCFE, GCFA |
| **DevSecOps Engineer** | CI/CD gates, SAST/DAST/SCA (`Gitleaks`, `Semgrep`, `Trivy`, `ZAP`) | Security+ | CKS, AWS Security – Specialty, CEH | CISSP, GCSA |
| **Security Architect** | Zero Trust, STRIDE, NIST/ISO governance (`Landing Zones`, `GRC`) | Security+ | AWS Security – Specialty, AZ-500 | CISSP, CISM |

**Personal Next-Learning Priorities (12-Month Plan):** **Q1:** Master Cloud IAM/VPC fundamentals and deploy a lab SIEM (**CompTIA Security+**); **Q2:** Author Sigma/KQL cloud detections and complete DFIR memory/disk Chain-of-Custody labs (**CompTIA CySA+ / GCIH**); **Q3:** Build end-to-end Terraform + GitHub Actions DevSecOps pipelines (**AWS Certified Security – Specialty / AZ-500**); **Q4:** Conduct OWASP LLM & IoT mTLS hardening exercises and full framework gap audits (long-term track toward **CISSP**).

---

## 20. Conclusion

Simulated incident `IR-2026-0412` demonstrates a fundamental truth of modern cloud operations: **phishing-resistant identity, least-privilege IAM guardrails, private storage enforcement, and real-time data-plane telemetry are inseparable**. While SecureCloud's SOC contained the simulated breach within 21 minutes, preventing future high-impact compromises requires closing the underlying architectural and governance gaps exposed during migration. By executing the Zero Trust cloud architecture, 6-stage IRP, NIST SP 800-86 forensic standards, automated DevSecOps CI/CD gates, AI/IoT segmentations, and prioritized 90-day remediation roadmap detailed in this report, SecureCloud Technologies Pvt. Ltd. will eliminate its Critical risks, establish audit-ready alignment with NIST CSF 2.0, ISO/IEC 27001:2022, and CIS Controls v8.1, and scale its SaaS business securely.

---

## 21. References

1. National Institute of Standards and Technology (NIST). *The NIST Cybersecurity Framework (CSF) 2.0*. Feb 2024. https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf
2. National Institute of Standards and Technology (NIST). *NIST SP 800-61 Rev. 3: Incident Response Recommendations and Considerations for Cybersecurity Risk Management*. Apr 2025. https://csrc.nist.gov/pubs/sp/800/61/r3/final
3. National Institute of Standards and Technology (NIST). *NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response*. Aug 2006. https://csrc.nist.gov/pubs/sp/800/86/final
4. International Organization for Standardization (ISO). *ISO/IEC 27001:2022 — Information security, cybersecurity and privacy protection*. https://www.iso.org/standard/27001
5. Center for Internet Security (CIS). *CIS Critical Security Controls v8.1*. Jun 2024. https://www.cisecurity.org/controls/v8-1
6. MITRE Corporation. *MITRE ATT&CK Enterprise & Cloud Matrix*. https://attack.mitre.org/
7. OWASP Foundation. *OWASP Top 10 Web Application Security Risks*. https://owasp.org/www-project-top-ten/
8. OWASP Foundation. *OWASP API Security Top 10 (2023)*. https://owasp.org/API-Security/
9. OWASP Foundation. *OWASP Top 10 for Large Language Model Applications*. https://genai.owasp.org/
10. National Institute of Standards and Technology (NIST). *NISTIR 8259A: IoT Device Cybersecurity Capability Core Baseline*. https://csrc.nist.gov/pubs/ir/8259/a/final
11. Amazon Web Services. *AWS Security Documentation & IAM Best Practices*. https://docs.aws.amazon.com/security/
12. GitHub. *Security Hardening for GitHub Actions*. https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions
