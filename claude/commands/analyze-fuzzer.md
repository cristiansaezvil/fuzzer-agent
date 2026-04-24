---
allowed-tools: Bash(curl:*), Bash(echo:*), Bash(cat:*), Bash(mkdir:*), Bash(jq:*), Bash(base64:*), Read, Write
description: Analyze a JDozerFuzzer run by its UUID. Validates the fuzzer exists, surveys operations and findings, then generates a full security assessment report.
---

# Analyze Fuzzer Run

You have been asked to analyze a JDozerFuzzer run. The user will provide a fuzzer UUID.

**Fuzzer UUID:** $ARGUMENTS

## Instructions

Follow this exact workflow:

### 1. Initialize MCP Session
Initialize a session with the MCP server and capture the session ID:
```bash
curl -s -D /tmp/mcp-headers.txt -X POST "http://localhost:3000/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json,text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"jdozer-analyst","version":"1.0.0"}}}'
```
Extract the session ID from headers:
```bash
grep -i "mcp-session-id" /tmp/mcp-headers.txt
```

### 2. Send Initialized Notification
```bash
curl -s -X POST "http://localhost:3000/mcp" \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: $SESSION_ID" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

### 3. Validate Fuzzer Exists
Call `get_fuzzer_details` with the provided UUID. If not found, inform the user and stop.

### 4. Get Summary
Call `get_fuzzer_summary` to get counts of operations, FZZ records, and AUD records.

### 5. List Operations
Call `list_operations` to see all tested API endpoints.

### 6. Find Critical Issues
Call `get_audit_records_by_severity` with severity `CRITICAL`, then `HIGH`.

### 7. Investigate Vulnerability Categories
For each category that has findings, call `get_audit_records_by_category`.

### 8. Deep Dive
For the most interesting findings, call `get_audit_record_detail` and `get_fuzzing_record_detail` to get full evidence.

### 9. Cache Results
Save the summary and key findings to `./cache/$ARGUMENTS/`:
- `summary.json` - Fuzzer stats
- `operations.json` - Operations list
- `critical-findings.json` - Critical/High findings

### 10. Generate Report
Create a comprehensive security assessment report and save it to `./reports/$ARGUMENTS-report.md`.

The report MUST include:
- Executive Summary with key metrics
- Table of operations tested
- All CRITICAL and HIGH findings with full details (CWE, OWASP, evidence, remediation)
- Contract validation issues
- Statistical summary
- Prioritized recommendations
