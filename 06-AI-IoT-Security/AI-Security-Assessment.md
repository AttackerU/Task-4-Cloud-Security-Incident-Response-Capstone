# AI Security Assessment — SecureCloud Technologies Pvt. Ltd.

**Document ID:** `SCT-AI-001`  
**Target System:** *SecureAssist AI* (RAG-Enabled Ticket Summarization & Knowledge Assistant)  
**Framework Alignment:** OWASP Top 10 for LLM Applications (2025) & NIST AI Risk Management Framework (AI RMF 1.0)

> **Simulation Notice:** *SecureAssist AI* is a fictional application feature within SecureCloud's *SecureDesk Cloud* SaaS platform evaluated for this capstone.

---

## 1. AI System Architecture & Threat Landscape

*SecureAssist AI* ingests customer support tickets, internal runbooks, and knowledge-base articles into a vector store (Retrieval-Augmented Generation / RAG) and invokes a hosted LLM inference endpoint via an internal AI Gateway. Because AI systems process unstructured natural language, traditional input validation alone cannot prevent semantic manipulation or sensitive cross-tenant leakage.

![AI and IoT Threat Model](../11-Diagrams/AI-IoT-Threat-Model.png)

*Figure 1: AI & IoT Security Architecture and Threat Surfaces ([AI-IoT-Threat-Model.png](../11-Diagrams/AI-IoT-Threat-Model.png)).*

---

## 2. AI Risk Domain Evaluation

1. **Training & RAG Data Security:** Ensuring fine-tuning corpora and RAG vector embeddings are encrypted at rest (SSE-KMS CMK), tenant-isolated, and stripped of secrets/credentials prior to indexing.
2. **Data Privacy & Sensitive Information Disclosure (`LLM02`):** Preventing PII (customer emails, phone numbers, API tokens in support tickets) from leaking into shared LLM prompts, model logs, or third-party model-provider training pools.
3. **Data Poisoning (`LLM04`):** Guarding RAG knowledge ingestion pipelines against maliciously crafted tickets or compromised internal docs designed to bias model outputs or plant hidden trigger instructions.
4. **Prompt Injection — Direct & Indirect (`LLM01`):** Defending against user inputs or external ticket text containing hidden instructions attempting to override system prompts, exfiltrate system context, or trigger unauthorized backend tool calls.
5. **Model Theft & Extraction:** Protecting proprietary fine-tuned weights, embedding models, and system prompts stored in object storage via strict IAM least privilege, VPC endpoints, and query-rate monitoring.
6. **Model Integrity:** Verifying cryptographic checksums (`SHA-256`) and provenance signatures of downloaded open-weights/ML models (`safetensors` preferred over unsafe `pickle` serialization to block arbitrary code execution).
7. **Unauthorized Model Access & Excessive Agency (`LLM06`):** Enforcing per-user JWT authorization at the AI Gateway and limiting LLM tool-calling permissions strictly to read-only, tenant-scoped actions with human-in-the-loop approval for state changes.
8. **AI Supply-Chain Risks (`LLM03`):** Auditing third-party foundational model APIs, HuggingFace artifacts, LangChain/SDK dependencies, and vector database plugins via SCA and vendor security agreements (Zero Data Retention clauses).
9. **Model Monitoring & Observability:** Logging anonymized prompt/response metadata, token-usage spikes, guardrail block rates, and drift indicators into the centralized SIEM.
10. **Access Control:** Isolating the AI inference microservice inside Private App Subnets (`10.20.10.0/23`) reachable only via mTLS from the API Gateway—never directly from the public internet.

---

## 3. AI Security Risk Assessment Matrix

| Risk ID | AI Threat / Vulnerability | OWASP LLM Ref | Likelihood (1–5) | Impact (1–5) | Risk Level | Practical Mitigation Strategies |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **AI-01** | **Indirect Prompt Injection via Support Tickets** | `LLM01` | 4 | 5 | **20 (Critical)** | Separate system instructions from untrusted ticket data; deploy input/output guardrail classifier; strip HTML/hidden markdown; disable autonomous state-changing tools. |
| **AI-02** | **Sensitive Information / Cross-Tenant PII Leakage** | `LLM02` | 4 | 5 | **20 (Critical)** | Apply automated PII/secret redaction (Presidio/DLP) before LLM calls; enforce mandatory `tenant_id` metadata filter on every vector DB query; sign Zero-Data-Retention API addendum. |
| **AI-03** | **RAG Data Poisoning** | `LLM04` | 3 | 4 | **12 (High)** | Restrict knowledge-base write access to authenticated reviewers; sanitize ingested documents; version and snapshot vector indexes for rollback. |
| **AI-04** | **AI Supply-Chain & Unsafe Model Serialization** | `LLM03` | 3 | 4 | **12 (High)** | Ban `pickle` model loading in favor of `safetensors`; verify model SHA-256 hashes; scan Python ML dependencies with Trivy/Dependabot. |
| **AI-05** | **Unauthorized Model Access & Model Extraction** | `LLM06 / LLM10` | 3 | 4 | **12 (High)** | Enforce JWT auth + per-tenant token quotas at AI Gateway; isolate model artifacts in CMK-encrypted S3 restricted to VPC endpoint; alert on anomalous query volume. |
| **AI-06** | **Insecure Output Handling (XSS/SQLi from LLM Output)** | `LLM05` | 3 | 4 | **12 (High)** | Treat all LLM responses as untrusted input: HTML-encode before UI rendering and use parameterized APIs; never pass raw LLM output to `eval()` or SQL. |
| **AI-07** | **Missing AI Telemetry & Guardrail Monitoring** | — | 4 | 3 | **12 (High)** | Stream guardrail triggers, token spikes, and denied vector queries to SIEM (`LOG-01`) with automated rate-limiting alerts. |
