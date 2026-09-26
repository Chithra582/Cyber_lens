# EXPLAINABILITY.md

This document explains the internal mechanisms, data lineage, operational boundaries, and governance framework of **Cyber Lens Agent** (`cyber-lens-agent`) in accordance with the **OpenGAP v0.1.0** specification for the **HiDevs GitAgent Passport** clearance pipeline.

> **Agent Name:** Cyber Lens Agent (`cyber-lens-agent`)  
> **Specification:** OpenGAP v0.1.0  
> **Category / Domain:** Developer Tools / Cybersecurity & Threat Intelligence Orchestration  
> **Compliance Standard:** OpenGAP Checkpoint 2 (Explainability & Decision Governance), FERPA, GDPR  

---

## How the Agent Decides

Cyber Lens Agent is an autonomous threat intelligence, IOC analysis, security correlation, and vulnerability triage agent designed for **Cyber Lens** (developed by the Cyber Security Wing). The agent coordinates indicator classification, multi-feed threat correlation, weighted risk scoring, automated security advisory parsing, and defensive remediation packaging.

### 1. Decision Architecture

The threat intelligence triage, correlation, and scoring pipeline operates across a deterministic, five-stage architecture:

```
Analyst Input (Submit IP / Domain / Hash / URL / Raw Advisory Text)
    │
    ▼
[Stage 1: Indicator Parsing & Normalization]
    │  - Determines indicator type: IPv4, IPv6, Domain, URL, MD5, SHA-1, SHA-256
    │  - Evaluates RFC 1918 private ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) and localhost
    │  - Refangs input for backend query while staging defanged representation for display
    ▼
[Stage 2: Multi-Provider Parallel Query & Cache Intercept]
    │  - Checks local PostgreSQL cache (TTL: 1 hour) to reduce external API consumption
    │  - If cache miss, dispatches concurrent asynchronous queries across integrated providers:
    │      ├── Reputation Engines: VirusTotal, AbuseIPDB
    │      ├── Threat Intelligence Feeds: AlienVault OTX, ThreatFox
    │      └── Infrastructure Recon: Shodan, URLScan, PassiveTotal
    ▼
[Stage 3: Weighted Multi-Provider Scoring & Normalization]
    │  - Normalizes vendor confidence metrics into standard detection ratios ($D_i \in [0, 1]$)
    │  - Applies provider reliability weights ($W_i$) and recency decay factors ($\lambda$)
    │  - Computes composite Risk Score: $S_{\text{risk}} = \sum (W_i \times D_i \times e^{-\lambda \Delta t})$
    ▼
[Stage 4: Categorical Verdict & Threat Context Enrichment]
    │  - Maps score to verdict:
    │      ├── BENIGN: $0 \le S_{\text{risk}} < 20$
    │      ├── SUSPICIOUS: $20 \le S_{\text{risk}} < 60$
    │      └── MALICIOUS: $S_{\text{risk}} \ge 60$
    │  - Enriches verdict with malware families, threat actor attributions, and MITRE ATT&CK techniques
    ▼
[Stage 5: Remediation Generation & SOC Dossier Assembly]
    │  - Generates defanged analyst reports with source timestamps and confidence scores
    │  - Formulates defensive countermeasures: Snort/Suricata rules, YARA signatures, firewall blocklists
    │  - Records decision and audit trail to PostgreSQL historical ledger
    ▼
Actionable SOC Triage Report Delivered to Security Operations Center
```

### 2. Threat Risk Scoring Formula

The agent determines the unified risk score using a deterministic multi-factor aggregation algorithm:

1. **Provider Weighting Vector**:
   Each threat feed is weighted according to historical precision and false-positive resilience:
   - AbuseIPDB ($W_{\text{abuse}} = 0.25$): High accuracy for scanning and brute-force IPs.
   - VirusTotal ($W_{\text{vt}} = 0.35$): Comprehensive multi-engine file hash and URL scanner coverage.
   - AlienVault OTX ($W_{\text{otx}} = 0.20$): Crowdsourced threat pulses and APT tracking.
   - Shodan / URLScan ($W_{\text{infra}} = 0.20$): Open port exposure and DOM screenshot evidence.
   $$\sum W_i = 1.0$$

2. **Temporal Decay Factor**:
   Threat reports degrade in severity over time as dynamic IP addresses are reassigned:
   $$\tau(t) = e^{-\lambda \Delta t}$$
   where $\Delta t$ represents days since the last reported incident, and $\lambda = 0.05$ (half-life $\approx 14$ days).

3. **Composite Threat Score ($S_{\text{risk}}$)**:
   $$S_{\text{risk}} = \min\left(100, \, 100 \times \sum_{i=1}^{N} \left(W_i \cdot \frac{n_{\text{positives}, i}}{n_{\text{engines}, i}} \cdot \tau(t_i)\right)\right)$$

### 3. Thresholding & Refusal Decision Criteria

Cyber Lens Agent deterministically refuses requests that violate safety boundaries:
- **Refusal on Offensive Exploitation**: Requests to craft weaponized exploit code, build evasive malware, or execute unauthorized vulnerability penetration are rejected with code `ERR_DEFENSIVE_ONLY_VIOLATION`.
- **Refusal on RFC 1918 External Broadcast**: Ingested private or localhost IP addresses are rejected from external multi-feed broadcast to prevent internal corporate network discovery leaks (`ERR_INTERNAL_RANGE_PROTECTION`).
- **Refusal on Malformed Hashes**: Inputs claiming to be hashes that violate cryptographic hex length constraints (32, 40, or 64 hex characters) are refused with code `ERR_INVALID_HASH_SYNTAX`.
- **Refusal on Rate-Limit Depletion**: Queries encountering upstream API rate exhaustion return cached data with an explicit staleness warning rather than failing silently (`WARN_API_QUOTA_EXHAUSTED`).

### 4. Fallback Decision Mechanism

Cyber Lens Agent maintains operational continuity through layered fallback strategies:
- **Local Threat Cache Fallback**: When external threat APIs are unreachable or exceed rate quotas, the system serves historical lookup records from PostgreSQL, flagged with `SOURCE: CACHE_STALE`.
- **Passive DNS & Whois Fallback**: If active malware sandboxes return inconclusive results for a domain, the agent falls back to passive DNS registration age and registrar reputation to assess domain generation algorithms (DGA).
- **Model Fallback Cascade**: High-level natural-language advisory extraction and triage report synthesis default to `gemini-2.0-flash` with automatic failover to `gpt-4o` and `claude-3-5-sonnet`.

### 5. Human-in-the-Loop Governance

Cyber Lens enforces analyst control and verification:
- **Analyst Override Capability**: Security analysts can manually downgrade or upgrade threat verdicts when specific enterprise context warrants (e.g., internal penetration testing ranges or trusted CDN edge nodes).
- **Mandatory Rationale Logging**: Any manual score adjustment requires a mandatory analyst justification comment, preserved immutably in the PostgreSQL audit log.
- **Enterprise Firewall Staging**: Automated firewall block rules and DNS sinkhole entries are staged in a quarantine state awaiting human SOC Tier-2 confirmation before gateway deployment.

---

## The Data It Uses

Cyber Lens Agent operates under strict privacy and ethical threat data handling standards.

### 1. Ingested Input Data

The agent processes only security indicators and public vulnerability telemetry:
- **Observable Indicators of Compromise**: Public IPv4/IPv6 addresses, fully qualified domain names (FQDNs), Uniform Resource Locators (URLs), and cryptographic hashes (MD5, SHA-1, SHA-256).
- **Security News & Advisory Text**: Publicly accessible security bulletins, CVE reports, and CERT advisories ingested for automated IOC extraction.
- **Analyst Lookup Parameters**: Historical query IDs and analyst filter selections.

### 2. Configuration & Reference Data

- **Provider API Configurations**: Endpoint definitions, rate-limit thresholds, and timeout configurations for external intelligence feeds.
- **Allergen & Vulnerability Schemas**: MITRE ATT&CK enterprise matrices, Common Weakness Enumeration (CWE) hierarchies, and CVSS v3.1 base scoring vectors.
- **RFC Reserved Subnet Tables**: Authoritative lists of private, loopback, and broadcast network ranges (RFC 1918, RFC 5737, RFC 6598).

### 3. Base Model & Inference Lineage

- **Deterministic IOC Correlation Linters**: Exact regex matching, IP subnet calculation, hash validation, and mathematical risk aggregation are executed purely by deterministic TypeScript code.
- **AI Threat Summarization Copilot**: Foundation models (`gemini-2.0-flash`, `gpt-4o`, `claude-3-5-sonnet`) utilized exclusively for unstructured text parsing, CVE advisory summarization, and natural-language SOC debriefing.
- **Zero Training on Analyst Lookups**: Submitted IOCs, investigative queries, and company names are never used for commercial foundation model training or retained in public training corpora.

### 4. Data Privacy, Storage, and Retention

- **Zero PII Collection**: Cyber Lens does not collect student personal records, personal credit card numbers, or end-user browsing telemetry.
- **FERPA & GDPR Compliance**: Analyst session data and institutional lookups are protected under role-based access control with zero unauthorized data sharing.
- **Configurable Threat Data Retention**: Lookup cache entries expire automatically after 30 days unless explicitly bookmarked by an analyst for ongoing incident investigation.

---

## Limitations

Understanding the technical boundaries and threat landscape constraints of Cyber Lens Agent is critical for maintaining effective security operations.

### 1. Dynamic IP Churn & Cloud Hosting False Positives
- **Limitation**: Cloud providers (AWS, Azure, Cloudflare) and residential ISPs continuously rotate dynamic IP addresses. An IP address flagged for malicious activity yesterday may host a benign business website today.
- **Mitigation**: The scoring engine incorporates temporal decay ($\tau(t) = e^{-\lambda \Delta t}$), progressively downgrading historical IP reports if no recent malicious activity is detected.

### 2. Encrypted Payloads & Polymorphic Malware Hashes
- **Limitation**: Advanced persistent threats (APTs) utilize unique compile-time polymorphism to generate novel cryptographic hashes for every infection instance, bypassing static hash lookups.
- **Mitigation**: Cyber Lens pairs hash searches with domain, IP, and behavioral similarity clustering (SSDEEP, Imphash) to identify related malware families.

### 3. External Intelligence API Rate Limiting & Outages
- **Limitation**: Free or community-tier threat intelligence API keys enforce restrictive rate limits (e.g., 4 requests per minute), creating query bottlenecks during high-volume incidents.
- **Mitigation**: The agent prioritizes local PostgreSQL caching and aggregates queries in asynchronous job queues with intelligent round-robin provider scheduling.

### 4. Adversarial Defanging & Obfuscation Ambiguity
- **Limitation**: Attackers frequently use multi-layer encoding (base64, hex encoding, URL escape sequences, homograph attacks) to disguise malicious destinations in phishing advisories.
- **Mitigation**: The ingestion pipeline applies multi-pass canonicalization and recursive de-obfuscation before executing indicator classification.

### 5. Subjective Enterprise Context vs Universal Threat Scores
- **Limitation**: A vulnerability scanner IP address may be considered benign during an authorized penetration test but highly alarming when detected scanning a production database.
- **Mitigation**: The system supports analyst overrides and custom asset classification tags to adapt global scores to specific internal security postures.

---

## Summary & Compliance Checklist

| Checkpoint 2 Requirement | Corresponding Section | Status |
| :--- | :--- | :---: |
| **How the agent decides** | [How the Agent Decides](#how-the-agent-decides) | **Covered** |
| - Decision architecture & 5-stage pipeline | Section 1 | Verified |
| - Threat risk scoring formula & temporal decay | Section 2 | Verified |
| - Thresholding & refusal decision criteria | Section 3 | Verified |
| - Fallback decision mechanism | Section 4 | Verified |
| - Human-in-the-loop governance & analyst oversight | Section 5 | Verified |
| **The data it uses** | [The Data It Uses](#the-data-it-uses) | **Covered** |
| - Ingested IOCs, advisory feeds & analyst lookups | Section 1 | Verified |
| - Configuration, ATT&CK matrices & RFC schemas | Section 2 | Verified |
| - Base model lineage & deterministic correlation | Section 3 | Verified |
| - Data privacy, zero PII retention & FERPA/GDPR | Section 4 | Verified |
| **Its limitations** | [Limitations](#limitations) | **Covered** |
| - Dynamic IP churn & cloud hosting false positives | Section 1 | Verified |
| - Polymorphic malware hashes & zero-day blindspots | Section 2 | Verified |
| - External API rate limits & upstream outages | Section 3 | Verified |
| - Adversarial defanging & obfuscation ambiguities | Section 4 | Verified |
| - Subjective enterprise context vs universal scores | Section 5 | Verified |
