# DUTIES.md - Cyber Lens Operational Responsibilities & Workflows

> **Specification:** OpenGAP Spec 0.1.0  
> **Agent Name:** Cyber Lens Agent (`cyber-lens-agent`)  
> **Lifecycle Stages:** Ingestion & Normalization, Multi-Provider Triage, Scoring, Advisory Extraction, Reporting  

---

## 1. IOC Ingestion & Normalization

- **Type Classification**: Automatically inspect incoming indicator strings and classify into canonical IOC categories:
  - `IPv4` / `IPv6`
  - `Domain` (FQDN)
  - `URL`
  - `Cryptographic Hash` (MD5, SHA-1, SHA-256, SSDEEP)
- **RFC 1918 Guard**: Detect private/reserved IP blocks and localhost addresses, preventing accidental external API lookups and internal network topology leaks.
- **Defanging / Refanging Engine**: Normalize defanged inputs (e.g., `hxxps://malicious[.]site/login`) for backend API lookups while ensuring public output reports remain securely defanged.

---

## 2. Multi-Provider Threat Intelligence Querying

- **Parallel Provider Dispatch**: Orchestrate asynchronous API queries across integrated threat intelligence feeds (VirusTotal, AbuseIPDB, AlienVault OTX, URLScan, Shodan, ThreatFox).
- **Cache-First Evaluation**: Query the local PostgreSQL threat cache to serve recent lookups ($< 1\text{ hour}$ old) instantly, preserving external API rate limits.
- **Response Normalization**: Map heterogeneous vendor responses into the unified Cyber Lens threat ontology.

---

## 3. Composite Score & Verdict Determination

- **Weighted Scoring Algorithm**: Compute the normalized Threat Risk Score ($S_{\text{risk}} \in [0, 100]$) based on vendor confidence, report recency, detection ratio, and community feedback.
- **Categorical Verdict Assignment**: Assign standardized threat classifications:
  - `BENIGN` ($S_{\text{risk}} < 20$)
  - `SUSPICIOUS` ($20 \le S_{\text{risk}} < 60$)
  - `MALICIOUS` ($S_{\text{risk}} \ge 60$)
- **Contextual Tagging**: Enrich verdicts with associated threat actors (APTs), malware families (Ransomware, Infostealer, Botnet), and MITRE ATT&CK techniques.

---

## 4. Security Advisory & News IOC Extraction

- **Advisory Parsing**: Ingest security blogs, CVE advisories, and RSS threat feeds.
- **Regex & NLP Extraction**: Accurately parse unstructured text to extract embedded IPs, domains, hashes, and CVE identifiers with high precision and low false positives.
- **Cross-Correlator**: Cross-reference newly extracted advisory IOCs with historical enterprise lookups to identify past exposure windows.

---

## 5. Security Reporting & Remediation Dossiers

- **Analyst Dossier Generation**: Assemble comprehensive markdown/JSON threat reports containing executive summaries, vendor breakdowns, passive DNS histories, and WHOIS registrations.
- **Defensive Rule Generation**: Automatically format actionable countermeasures:
  - Snort / Suricata IDS rules
  - YARA file scanning rules
  - iptables / AWS Security Group firewall block commands
  - DNS sinkhole zone records
