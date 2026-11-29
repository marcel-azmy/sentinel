# Sentinel: Tool Specifications

All tools are **read-only**. Every tool output passes through a **redaction
layer** (emails, tokens, IPs masked as `[REDACTED]`) before the LLM sees it.

## Overview

| # | Tool | Purpose |
|---|---|---|
| 1 | `search_logs` | Search logs by keyword, service, time window |
| 2 | `summarize_log_patterns` | Cluster repeated errors |
| 3 | `get_recent_changes` | Deploys, config changes, feature-flag flips |
| 4 | `get_metrics` | Metric series with anomaly flags |
| 5 | `search_runbooks` | Semantic search over runbooks and past postmortems |
| 6 | `check_dependencies` | Upstream and downstream services |
| 7 | `write_postmortem` | Render the final report |

## 1. `search_logs`
**Description:** Searches log files by keyword or regex, filtered by service, level and time window.

**Input:**
| Field | Type | Required | Notes |
|---|---|---|---|
| `query` | string | yes | Keyword or regex |
| `service` | string | no | e.g. `payments-api` |
| `start` | string (ISO 8601) | yes | |
| `end` | string (ISO 8601) | yes | |
| `level` | enum: `ERROR`, `WARN`, `INFO` | no | |
| `limit` | integer | no | Default 20, max 50 |

**Output:** `list[{timestamp: str, service: str, level: str, message: str}]`

## 2. `summarize_log_patterns`
**Description:** Groups similar log lines and returns the most frequent patterns.

**Input:** `{service: str, start: ISO8601, end: ISO8601}`

**Output:** `list[{pattern: str, count: int, first_seen: str, last_seen: str}]`

## 3. `get_recent_changes`
**Description:** Lists deploys, config changes and feature-flag flips in a time window (from a Git log or changelog file).

**Input:** `{start: ISO8601, end: ISO8601, service: str (optional)}`

**Output:** `list[{time: str, type: "deploy"|"config"|"flag", author: str, description: str, commit_id: str}]`

## 4. `get_metrics`
**Description:** Reads a metric time series (CSV or Prometheus export) and flags anomalies.

**Input:** `{metric: "cpu"|"memory"|"latency"|"error_rate", service: str, start: ISO8601, end: ISO8601}`

**Output:** `{values: list[float], timestamps: list[str], anomalies: list[{time: str, severity: "low"|"medium"|"high"}]}`

## 5. `search_runbooks`
**Description:** Semantic (RAG) search over runbooks and past postmortems using local embeddings.

**Input:** `{query: str, top_k: int (default 3)}`

**Output:** `list[{doc_id: str, title: str, snippet: str, score: float}]`

## 6. `check_dependencies`
**Description:** Looks up the service dependency graph to find what could be upstream or downstream of a failing service.

**Input:** `{service: str}`

**Output:** `{upstream: list[str], downstream: list[str]}`

## 7. `write_postmortem`
**Description:** Renders the final incident report from structured findings. This is the only tool that writes a file, and it only writes to the `reports/` folder.

**Input:** `{title: str, timeline: list[{time, event}], root_cause: str, evidence: list[{source, detail}], actions: list[{type: "immediate"|"long-term", text}]}`

**Output:** `str` (Markdown, also saved as `reports/<title>.md`)

## Guardrail layer (not a tool)

| Guardrail | Where it runs |
|---|---|
| Redact emails, IPs, tokens, API keys | On every tool output, before the LLM |
| Cap output size (e.g. 50 log lines) | Inside each tool, to protect the 8 GB context budget |
| Max 10 tool calls | In the agent loop |
| Validate tool arguments against the schema | Before executing any tool |