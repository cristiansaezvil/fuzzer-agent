---
allowed-tools: Bash(curl:*), Bash(echo:*), Bash(jq:*), Bash(base64:*), Read
description: Search for specific vulnerability types in a fuzzer run's audit records.
---

# Search Vulnerabilities

Search for specific vulnerability types in a JDozerFuzzer run.

**Input:** $ARGUMENTS

The input should be in the format: `<fuzzerId> <category>` where category is one of:
`XSS`, `SQLi`, `DoS`, `XXE`, `SSRF`, `PathTraversal`, `CommandInjection`, `LDAPi`, `NoSQLi`, `TypeConfusion`, `AuthBypass`, `IDOR`

Or: `<fuzzerId> <severity>` where severity is one of:
`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`

## Instructions

1. Parse the input to extract the fuzzerId and the filter type (category or severity).
2. Initialize an MCP session if one is not active.
3. Call the appropriate tool:
   - If category: `get_audit_records_by_category`
   - If severity: `get_audit_records_by_severity`
4. For each finding found, display:
   - Title and severity
   - Category and subcategory
   - CWE and OWASP reference
   - Confidence score
   - Brief description
   - Endpoint affected
5. If the user wants more detail on a specific finding, use `get_audit_record_detail` with the caseId.
6. Decode any base64 payloads when presenting evidence.
