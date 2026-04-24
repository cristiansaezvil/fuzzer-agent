---
allowed-tools: Bash(curl:*), Bash(jq:*), Read
description: List all available JDozerFuzzer instances in the database.
---

# List Fuzzers

Discover all available JDozerFuzzer instances.

## Instructions

1. Initialize an MCP session with the server at `http://localhost:3000/mcp`.
2. Call the `list_fuzzer_instances` tool.
3. For each fuzzer found, call `get_fuzzer_summary` to show:
   - Fuzzer UUID
   - Number of operations
   - Number of fuzzing records (FZZ)
   - Number of audit records (AUD)
4. Present the results as a formatted table to the user.

If no fuzzers are found, inform the user that the database is empty or the MCP server may not be connected to the right Redis instance.
