---
name: ioc-reputation-analyzer
description: Normalization, classification, defanging, and reputation evaluation for Indicators of Compromise (IPs, domains, hashes, URLs).
---

# IOC Reputation Analyzer Skill

## Overview
The `ioc-reputation-analyzer` skill inspects, normalizes, and analyzes individual Indicators of Compromise (IOCs). It classifies indicator types, prevents private RFC 1918 range leaks, safely defangs malicious strings, and evaluates threat reputation metrics.

## Core Capabilities
- **Indicator Classification**: Accurately differentiates IPv4, IPv6, FQDNs, URLs, and cryptographic hashes (MD5, SHA-1, SHA-256).
- **Private Subnet Intercept**: Flags RFC 1918 private subnets and loopback addresses to prevent internal network topology disclosure to external vendors.
- **Defanging Engine**: Enforces defanged string representations (`hxxp`, `[.]`) for all public presentation layers.
- **Hash Integrity Verification**: Validates hex-string lengths and character sets for MD5 (32 chars), SHA-1 (40 chars), and SHA-256 (64 chars).

## Inputs
- `indicator`: Raw indicator string (e.g., `185.220.101.5`, `evil-malware[.]ru`, `44d88612fea8a8f36de82e1278abb02f`).
- `defang_output`: Boolean flag requesting defanged output formatting.

## Outputs
- `indicator_type`: Detected indicator category (`ipv4`, `ipv6`, `domain`, `url`, `hash_md5`, `hash_sha1`, `hash_sha256`).
- `is_private_range`: Boolean indicator of internal/reserved status.
- `defanged_value`: Safe defanged representation.
- `validation_status`: Validation outcome (`VALID`, `INVALID_SYNTAX`, `INTERNAL_RESERVED`).
