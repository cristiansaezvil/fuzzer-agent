---
allowed-tools: Bash(curl:*), Bash(echo:*), Bash(jq:*), Bash(base64:*), Bash(cat:*), Read
description: Investigate a specific test case by correlating its FZZ and AUD records.
---

# Investigate Case

Deep-dive into a specific test case, correlating its fuzzing record (FZZ) with its audit record (AUD).

**Input:** $ARGUMENTS

The input should be: `<fuzzerId> <operationId> <caseId>`

## Instructions

1. Initialize an MCP session if needed.
2. Fetch both records:
   - Call `get_fuzzing_record_detail` with the provided `fuzzerId`, `operationId`, `caseId`
   - Call `get_audit_record_detail` with the same parameters
3. Present the correlated analysis:

### Request Analysis
- HTTP Method and URL
- Headers (note any security-relevant ones)
- Body/Payload (decode from base64)
- Mutations applied (what was modified, which vector was used)

### Response Analysis
- Status code and message
- Response body (decode from base64)
- Timing analysis (total time, TTFB)
- OpenAPI contract validation results

### Security Findings
- List all findings from the AUD record
- For each finding: severity, category, CWE, confidence, evidence
- Decode and display relevant payloads

### Attack Vector
- If a vectorId is present in mutations, call `get_attack_vector_detail` to show the full vector info
- Show technique, context, browser specificity

### Verdict
Provide your expert assessment of whether this finding represents a genuine vulnerability or a false positive, and explain your reasoning.
