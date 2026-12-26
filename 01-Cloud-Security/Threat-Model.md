# Cloud Threat Model — SecureCloud Technologies Pvt. Ltd.

**Document ID:** `SCT-TM-001`  
**Methodology:** STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege)  
**Scope:** SecureCloud Cloud Infrastructure, Identity Plane, APIs, Storage, and Migration Workloads

> **Simulation Notice:** All threat scenarios, architecture references, and incident linkages reflect a fictional consulting engagement for SecureCloud Technologies Pvt. Ltd.

---

## 1. Threat Modeling Overview & Trust Boundaries

SecureCloud's cloud environment crosses **five primary trust boundaries**:
- **TB-1 (Internet → Edge/WAF):** Untrusted external traffic entering public endpoints, authentication portals, and IoT gateways.
- **TB-2 (IdP/IAM → Cloud Control Plane):** Identity tokens and role assumptions governing cloud infrastructure modifications.
- **TB-3 (Edge/API Gateway → Private Application Tier):** Authenticated external API payloads entering internal microservices and AI inference engines.
- **TB-4 (Application Tier → Isolated Data Tier):** Service queries accessing multi-tenant databases, encrypted object storage, and Secrets Manager.
- **TB-5 (CI/CD & Admin Endpoints → Production Workloads):** Developer commits, container builds, and administrative sessions deploying or modifying production assets.

![Cloud Threat Model](../11-Diagrams/Cloud-Threat-Model.png)

*Figure 1: Cloud Threat Model & Trust Boundaries ([Cloud-Threat-Model.png](../11-Diagrams/Cloud-Threat-Model.png)).*

```mermaid
flowchart LR
    T1["External Adversary / Phishing"] -->|TB-1: Spoofing / DoS| Edge["WAF + ALB + IdP"]
    T2["Compromised Employee / Insider"] -->|TB-2: Credential Abuse / EoP| IAM["Cloud IAM & Migration Roles"]
    Edge -->|TB-3: Injection / Broken Auth| App["API Gateway + Microservices + AI"]
    App -->|TB-4: Data Leakage / Tampering| Data["DB + Object Storage + KMS"]
    Dev["CI/CD & Admin Laptops"] -->|TB-5: Supply Chain / Secrets Leak| App
    IAM -.->|Over-Privileged Policy| Data
```

---

## 2. STRIDE Threat Analysis

| Threat ID | STRIDE Category | Threat Scenario | Target Component | Attack Vector / Preconditions | Impact | Mitigation Controls |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TM-01** | **Spoofing** | **Credential Compromise & AiTM Session Hijack** | Enterprise IdP / Cloud SSO | Phishing email lures migration engineer to adversary-in-the-middle proxy, capturing password + TOTP/session token (directly modeled in `IR-2026-0412`). | Unauthorized cloud console & CLI access as privileged user. | FIDO2/WebAuthn hardware MFA (origin-bound), device-trust conditional access, short session lifetimes (1 hr), impossible-travel SIEM alerts. |
| **TM-02** | **Elevation of Privilege** | **Excessive Permissions & IAM Key Persistence** | Cloud IAM / Migration Roles | Over-permissive `MigrationEngineerRole` allows `iam:CreateAccessKey` on service accounts, enabling persistent out-of-band API access even after SSO logout. | Full tenant data access, lateral movement, persistence. | Least-privilege IAM boundaries, SCP prohibiting `iam:CreateAccessKey`, JIT PAM elevation with peer approval, IAM Access Analyzer alerts. |
| **TM-03** | **Information Disclosure** | **Misconfigured Cloud Object Storage** | Object Storage (`sct-migration-staging-prod-backup`) | Migration bucket created with permissive ACL/bucket policy lacking VPC endpoint restriction or Public Access Block, exposing customer staging snapshots. | Mass exfiltration of PII, backups, and `.env` secrets. | Account-level Block Public Access, AWS Config/CSPM auto-remediation, SSE-KMS CMK encryption, VPC Endpoint-only bucket policies, Macie/DLP scanning. |
| **TM-04** | **Tampering / Info Disclosure** | **Insecure APIs (BOLA / Broken Auth)** | API Gateway & REST Microservices | Missing object-level authorization checks (`OWASP API1:2023`) or unvalidated JSON payloads allow tenant A to read/modify tenant B tickets. | Cross-tenant data exposure and record tampering. | Centralized JWT validation at API Gateway, mandatory RBAC/ABAC object ownership enforcement in backend, OpenAPI schema validation, DAST in CI/CD. |
| **TM-05** | **Information Disclosure** | **Publicly Exposed Services & Admin Ports** | VMs, Containers, & Staging DBs | Security group temporarily opened (`0.0.0.0/0` on port `22`, `5432`, or `8080`) during migration troubleshooting and left unclosed. | Brute force, unpatched service exploitation, direct DB probing. | Zero public IPs on Private/Data subnets, automated Security Group drift detection, Systems Manager Session Manager replacing SSH/RDP. |
| **TM-06** | **Information Disclosure** | **Data Leakage via Secrets in Code / Env Files** | Git Repositories, CI/CD, & Storage | Developers commit `.env` files, DB strings, or API keys to Git or upload unencrypted config backups to staging buckets. | Direct compromise of databases and third-party APIs. | Pre-commit & CI Gitleaks secret scanning, GitHub Push Protection, Secrets Manager with 30-day auto-rotation, KMS envelope encryption. |
| **TM-07** | **Information Disclosure / Tampering** | **Weak Encryption or Unmanaged Keys** | Data at Rest & In Transit | Legacy TLS 1.0/1.1 enabled on older endpoints, or default service-managed keys without key separation allowing any IAM admin to decrypt data. | Passive traffic interception or unauthorized decryption by compromised admin. | Enforce TLS 1.2/1.3 (prefer 1.3) at ALB/API GW, HSTS, SSE-KMS CMKs with split key-admin vs. key-user policies. |
| **TM-08** | **Repudiation** | **Inadequate Logging & Log Tampering** | CloudTrail, S3 Data Events, App Logs | S3 data-plane (`GetObject`) logging disabled during migration to save cost, or logs stored in same account where compromised admin can delete them. | Inability to detect exfiltration or reconstruct forensic timeline. | Enable organization-wide CloudTrail + S3 Data Events; stream logs to isolated Security Account with S3 Object Lock (WORM). |
| **TM-09** | **Denial of Service** | **Insufficient Backup Protection & Ransomware** | Backup Vaults & Databases | Backups stored in same account without immutability lock; attacker with compromised admin role deletes snapshots before encrypting/deleting primary DB. | Permanent data loss and extended business outage. | Cross-account, cross-region immutable Backup Vault (WORM lock + MFA delete), automated weekly restore drills. |
| **TM-10** | **Denial of Service / Abuse** | **API Rate Exhaustion & Volumetric Flood** | Edge / WAF / AI Inference Endpoint | Unthrottled public API or expensive LLM summarization endpoint targeted by automated scripts, exhausting compute and incurring cloud billing spike. | Service unavailability for legitimate customers and financial loss. | Edge DDoS protection, WAF rate-based rules, API Gateway per-tenant token-bucket throttling, billing anomaly alarms. |

---

## 3. Threat Modeling Key Takeaways for SecureCloud

1. **Migration Windows Are Peak Risk Periods:** Temporary exceptions (broad IAM roles, staging buckets, relaxed firewall rules) created for speed during migration were the single largest risk multiplier in SecureCloud's environment.
2. **Data-Plane Logging Is Non-Negotiable:** Without S3 Data Events (`GetObject`/`PutObject`), control-plane audit logs alone cannot prove what files an attacker accessed during an account compromise.
3. **Control Separation Prevents Blast-Radius Escalation:** Separating the **Production Account**, **Security/Log Archive Account**, and **Backup Vault** ensures a single compromised migration engineer account cannot blind monitoring or destroy recovery points.
