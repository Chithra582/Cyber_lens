---
name: threat-intel-aggregator
description: Multi-vendor threat intelligence query dispatch, response normalization, and caching across external feeds.
---

# Threat Intel Aggregator Skill

## Overview
The `threat-intel-aggregator` skill orchestrates parallel queries across multiple threat intelligence feeds (VirusTotal, AbuseIPDB, AlienVault OTX, URLScan, Shodan), normalizes vendor outputs into a unified ontology, and leverages local PostgreSQL caching to conserve API quotas.

## Core Capabilities
- **Parallel Feed Dispatch**: Queries multiple threat intelligence providers concurrently using non-blocking asynchronous requests.
- **Cache-First Lookups**: Checks local PostgreSQL threat cache to serve recent lookups ($<1\text{ hour}$) immediately.
- **Provider Normalization**: Maps diverse vendor response schemas into standardized detection ratios, confidence ratings, and category labels.
- **Rate-Limit Management**: Tracks API request usage and enforces exponential backoff when encountering provider throttles.

## Inputs
- `indicator`: Cleaned indicator string.
- `indicator_type`: Classified type of the indicator.
- `providers`: Optional list of specific providers to query (defaults to all enabled).
- `force_refresh`: Boolean flag to bypass local cache and query upstream providers.

## Outputs
- `provider_results`: Map of provider names to normalized detection metrics and raw metadata.
- `cache_status`: Information on whether data was retrieved from `CACHE_HIT` or `LIVE_QUERY`.
- `earliest_reported`: ISO 8601 timestamp of earliest known observation.
- `latest_reported`: ISO 8601 timestamp of most recent sighting.
