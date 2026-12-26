# Secure Cloud Architecture — SecureCloud Technologies Pvt. Ltd.

**Document ID:** `SCT-ARCH-001`  
**Version:** 1.0  
**Classification:** Confidential — Capstone Consulting Deliverable  
**Organization:** SecureCloud Technologies Pvt. Ltd. (~100 Employees)  
**Scope:** Production & Migration Cloud Infrastructure (`ap-south-1` Primary, `ap-southeast-1` DR)

> **Simulation Notice:** SecureCloud Technologies Pvt. Ltd. is a fictional organization created for this cybersecurity capstone engagement. Cloud resource names, network CIDRs (`10.20.0.0/16`), and example identifiers are simulated for architectural and educational purposes.

---

## 1. Architectural Overview & Design Principles

SecureCloud Technologies Pvt. Ltd. is migrating its flagship SaaS platform (**SecureDesk Cloud**), REST API microservices, customer analytics database, AI assistant (**SecureAssist AI**), and IoT telemetry ingestion pipeline from legacy on-premises virtualized servers to a multi-tier cloud environment.

The target architecture enforces **Zero Trust Network Access (ZTNA)**, **defense-in-depth**, **least privilege**, and **encryption everywhere**, directly addressing the security gaps uncovered during the simulated cloud migration incident (`IR-2026-0412`).

### Core Architectural Tenets
1. **Identity as the Primary Perimeter:** All human and workload access is authenticated via a centralized Identity Provider (IdP) with phishing-resistant FIDO2/WebAuthn MFA for administrators and conditional access policies for employees.
2. **Strict Network Segmentation:** Three-tier VPC design separating edge ingress (Public Subnets), compute/API/AI microservices (Private Application Subnets), and databases/secrets/backups (Isolated Data Subnets with no internet gateway route).
3. **Zero Long-Lived Credentials:** Ephemeral short-lived STS tokens via OIDC/IAM Roles replace static IAM access keys for engineers and CI/CD pipelines.
4. **Centralized Observability:** Immutable, write-once-read-many (WORM) centralized logging in a dedicated Security Account, feeding a cloud-native SIEM and automated SOAR playbooks.

---

## 2. Cloud Architecture Diagram

![Secure Cloud Architecture](../11-Diagrams/Cloud-Architecture.png)

*Figure 1: Target Secure Cloud Architecture for SecureCloud Technologies Pvt. Ltd. (High-resolution diagram in [Cloud-Architecture.png](../11-Diagrams/Cloud-Architecture.png)).*

```mermaid
flowchart TB
    subgraph External["External & Endpoint Layer"]
        Users["SaaS Customers & Employees<br/>(Managed Laptops + EDR)"]
        Admins["Privileged Cloud Admins<br/>(FIDO2 MFA + PAM Bastion)"]
        IoT["Office & Server-Room IoT Sensors<br/>(mTLS + X.509 Device Certs)"]
    end

    subgraph Identity["Identity & Governance Plane"]
        IdP["Enterprise IdP / SSO<br/>(SAML 2.0 / OIDC + Conditional Access)"]
        MFA["Phishing-Resistant MFA<br/>(FIDO2 / WebAuthn)"]
        IAM["Cloud IAM & Org SCPs<br/>(Least Privilege Roles, No Static Keys)"]
    end

    subgraph Edge["Edge & Public Subnet (10.20.1.0/24, 10.20.2.0/24)"]
        DNS["Cloud DNS + DNSSEC + DDoS Shield"]
        WAF["Web Application Firewall (WAF)<br/>(OWASP Core Rules + Bot/Rate Limit)"]
        ALB["Application Load Balancer<br/>(TLS 1.3 Termination)"]
        IoTGW["IoT Core / MQTT Broker<br/>(mTLS Mutual Auth)"]
    end

    subgraph AppTier["Private Application Subnet (10.20.10.0/23)"]
        APIGW["API Gateway<br/>(JWT Validation, Schema & Throttling)"]
        WebApp["Web App Containers (ECS/EKS)<br/>(Signed Images, Non-Root)"]
        RestAPI["REST API Microservices<br/>(mTLS Service Mesh)"]
        AISvc["SecureAssist AI Service<br/>(Guardrails, PII Redaction, Private LLM Endpoint)"]
    end

    subgraph DataTier["Isolated Data Subnet (10.20.20.0/23 - No IGW)"]
        DB[("Managed Relational DB<br/>(Multi-AZ, KMS TDE, IAM Auth)")]
        ObjStore[("Encrypted Object Storage<br/>(SSE-KMS CMK, Block Public Access, VPC Endpoint)")]
        Secrets["Secrets Manager & KMS<br/>(Auto-Rotation 30d, HSM-Backed CMKs)"]
    end

    subgraph SecOps["Security, Logging & DR Plane (Isolated Security Account)"]
        Logs["Immutable Central Log Archive<br/>(CloudTrail, VPC Flow, WAF, IdP, S3 Data Events)"]
        SIEM["Cloud SIEM & Threat Detection<br/>(GuardDuty + Correlation Rules + SOAR)"]
        Backup["Immutable Backup Vault & Cross-Region DR<br/>(Object Lock WORM + ap-southeast-1 Replication)"]
    end

    Users -->|HTTPS TLS 1.3| DNS --> WAF --> ALB
    Admins -->|SSO + FIDO2| IdP --> MFA --> IAM
    IoT -->|MQTT over TLS 1.3 + mTLS| IoTGW --> APIGW
    Users -.->|Authenticate| IdP
    ALB --> WebApp
    ALB --> APIGW
    APIGW --> RestAPI
    RestAPI --> AISvc
    WebApp --> RestAPI
    RestAPI --> DB
    RestAPI --> ObjStore
    AISvc --> ObjStore
    RestAPI --> Secrets
    WebApp --> Secrets

    Edge -.->|Telemetry| Logs
    AppTier -.->|Audit & App Logs| Logs
    DataTier -.->|Data Events & KMS Logs| Logs
    Identity -.->|Auth Logs| Logs
    Logs --> SIEM
    DB -->|Encrypted Snapshots| Backup
    ObjStore -->|Cross-Region Replication| Backup
```

---

## 3. Component-by-Component Architecture Explanation

| Layer | Component | Implementation Details & Security Controls |
| :--- | :--- | :--- |
| **Users & Admins** | Workforce & Privileged Accounts | ~100 employees on MDM-enrolled laptops with EDR. Standard users authenticate via Corporate IdP (OIDC/SAML). Privileged administrators (~6 engineers/admins) use separate admin identities requiring hardware FIDO2 keys and Just-In-Time (JIT) elevation via Privileged Access Management (PAM) with 1-hour session TTL. |
| **Identity & Access** | IAM, MFA, & SCPs | Centralized SSO with Service Control Policies (SCPs) denying root account usage, unencrypted storage creation, and public S3 ACLs. Zero permanent IAM user access keys; workloads use IAM Roles with OIDC federation. |
| **Edge Security** | WAF & Load Balancer | Cloud DNS with DNSSEC and L3/L4 DDoS protection fronts a managed Web Application Firewall (WAF) enforcing OWASP Top 10 rules, geo-fencing where applicable, and API rate limiting (1,000 req/min/IP). Application Load Balancer (ALB) terminates TLS 1.3 using ACM certificates (`TLS_AES_256_GCM_SHA384`). |
| **Network Segments** | Public, Private, & Isolated VPC Subnets | Multi-AZ VPC (`10.20.0.0/16`). **Public Subnets** (`10.20.1.0/24`, `10.20.2.0/24`) host only ALB and NAT Gateways. **Private App Subnets** (`10.20.10.0/23`) host API Gateway, containers, and VMs. **Isolated Data Subnets** (`10.20.20.0/23`) host databases and KMS endpoints with zero route to an Internet Gateway. |
| **Application & API** | API Gateway, App Servers, & AI Service | API Gateway enforces OAuth 2.0 / JWT signature verification, JSON schema validation, and per-tenant throttling. Container workloads run on managed Kubernetes/ECS using distroless, signed container images, read-only root filesystems, and non-root UIDs. |
| **Data & Storage** | Managed DB & Object Storage | Managed PostgreSQL in Multi-AZ deployment with KMS Transparent Data Encryption (TDE) and IAM database authentication. Object storage enforces **Block Public Access** at account level, SSE-KMS Customer Managed Keys (CMK), versioning, and VPC Gateway Endpoint policies restricting access to authorized VPCs and IAM roles. |
| **Secrets Management** | Secrets Manager & Cloud KMS | All DB credentials, API keys, and signing certificates are stored in Secrets Manager with automatic 30-day rotation. HSM-backed CMKs enforce annual key rotation and strict key policies separating key administrators from key users. |
| **Logging & Monitoring** | Centralized Logging & SIEM | Organization-wide audit trail (CloudTrail management + S3 data events), VPC Flow Logs, WAF logs, IdP sign-in logs, and container runtime logs stream to an isolated **Log Archive Account** protected by S3 Object Lock (Governance/Compliance mode) and analyzed by SIEM + threat detection. |
| **Backup & DR** | Backup Vault & Cross-Region DR | Automated daily snapshots and continuous point-in-time recovery (PITR) encrypted with a separate DR KMS key. Backups are replicated to `ap-southeast-1` (Singapore) into an immutable Backup Vault (WORM lock) to prevent ransomware or compromised-admin deletion. **RPO:** 15 minutes; **RTO:** 2 hours. |

---

## 4. Network Architecture & Data-Flow Explanation

### 4.1 North–South Traffic Flow (Customer & Admin Access)
1. **Customer Request:** A customer accesses `app.securecloud.example` over HTTPS (TLS 1.3). DNS resolves to the edge CDN/DDoS shield and passes through the **WAF** (`10.20.1.0/24`), which inspects HTTP headers, payloads, and rate limits.
2. **Load Balancing & API Validation:** Clean traffic reaches the **ALB**, which terminates TLS 1.3 and forwards requests over internal TLS to the **API Gateway** (`10.20.10.0/23`). The API Gateway validates the OAuth 2.0 JWT against the IdP's JWKS endpoint before routing to microservices.
3. **Database & Object Storage Access:** Microservices retrieve short-lived database credentials or IAM tokens from **Secrets Manager**, connect to the **Managed DB** (`10.20.20.0/23`) over TLS inside the Isolated Subnet, and read/write customer attachments via a **Private VPC Gateway Endpoint** to **Encrypted Object Storage**—ensuring traffic never traverses the public internet.
4. **Administrative Access:** Cloud Engineers do not SSH directly over the internet. They authenticate to the Enterprise IdP with FIDO2 MFA, request JIT elevation for a specific role, and connect via **Systems Manager Session Manager** (tunneled over authenticated control plane) with full keystroke/session recording exported to the Log Archive Account.

### 4.2 East–West & Telemetry Data Flow
- **Microservice-to-Microservice:** Internal REST calls and **SecureAssist AI** inference calls use mutual TLS (mTLS) enforced by the service mesh and Security Groups permitting only explicit source-security-group-to-destination-port flows (e.g., `SG-API -> SG-AI:8443`, `SG-API -> SG-DB:5432`).
- **IoT Ingestion Flow:** Environmental and physical access sensors connect via **IoT Core MQTT Broker** using per-device X.509 certificates (mTLS) inside a dedicated IoT VLAN/VPN, which publishes validated JSON telemetry into an ingestion queue for the monitoring dashboard.
- **Security Telemetry Flow:** Every authentication event, API call (`AssumeRole`, `CreateAccessKey`, `GetObject`), VPC flow record, and WAF block event is pushed asynchronously via private log streams to the **Isolated Security Account** within 60 seconds, triggering real-time SIEM detections.

---

## 5. Summary of Architectural Safeguards Addressing Migration Risks

| Migration Vulnerability Observed (Simulated) | Target Architectural Control |
| :--- | :--- |
| Long-lived static IAM keys created during migration | Organization SCP blocking `iam:CreateAccessKey` for human roles; mandatory STS temporary credentials (1-hour max TTL). |
| Publicly accessible migration staging bucket | Account-level **S3 Block Public Access** + SCP preventing public bucket policies + VPC Endpoint condition keys. |
| Phishable TOTP/push MFA allowing AiTM session hijack | Hardware **FIDO2/WebAuthn** bound to legitimate origin (`sso.securecloud.example`) + device posture verification (MDM/EDR check). |
| Delayed correlation of anomalous bulk downloads | Real-time S3 Data Events streamed to SIEM with UEBA threshold alert (`>100 GetObject` in 5 min from novel ASN) + automated session revocation SOAR playbook. |
