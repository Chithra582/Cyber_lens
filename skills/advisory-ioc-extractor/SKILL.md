---
name: advisory-ioc-extractor
description: Extraction and de-obfuscation of IOCs, CVE identifiers, and threat actor references from unstructured security text and advisories.
---

# Advisory IOC Extractor Skill

## Overview
The `advisory-ioc-extractor` skill ingests unstructured cybersecurity news articles, CERT bulletins, and threat research blogs, reliably extracting indicators of compromise (IPs, domains, hashes, URLs) and correlating them with known CVEs and threat actors.

## Core Capabilities
- **Regex & De-obfuscation Parsing**: Parses heavily defanged or obfuscated indicators (e.g., `hxxp[s]://evil[.]com/payload[.]exe`) into canonical forms.
- **CVE & Vulnerability Extraction**: Detects Common Vulnerabilities and Exposures (CVE) identifiers (e.g., `CVE-2024-38077`) and maps them to affected software.
- **Threat Actor & Campaign Tagging**: Extracts references to known APT groups (e.g., APT29, Lazarus, Volt Typhoon) and malware families (e.g., Cobalt Strike, RedLine).
- **False-Positive Filtering**: Suppresses common benign technical terms, documentation examples (`example.com`), and standard software version strings.

## Inputs
- `raw_text`: Unstructured text or markdown of the security article or advisory.
- `source_url`: Optional source URL for provenance tracking.

## Outputs
- `extracted_iocs`: Structured list of detected indicators grouped by type.
- `cve_list`: Array of identified CVE identifiers.
- `threat_actors`: Identified adversary groups and malware families.
- `extraction_confidence`: Overall confidence metric of the extraction pass.
