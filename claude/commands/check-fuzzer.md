---
allowed-tools: Bash(curl:*), Bash(echo:*), Bash(jq:*), Read
description: Check if a fuzzer instance exists and show a quick summary.
---

# Check Fuzzer

Verify that a JDozerFuzzer instance exists and display a quick summary.

**Fuzzer UUID:** $ARGUMENTS

## Instructions

1. Initialize an MCP session:
```bash
SESSION_RESPONSE=$(curl -s -D /tmp/mcp-headers.txt -X POST "http://localhost:3000/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json,text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"jdozer-analyst","version":"1.0.0"}}}')
echo "$SESSION_RESPONSE"
```

2. Extract session ID:
```bash
SESSION_ID=$(grep -i "mcp-session-id" /tmp/mcp-headers.txt | awk '{print $2}' | tr -d '\r')
echo "Session ID: $SESSION_ID"
```

3. Send initialized notification:
```bash
curl -s -X POST "http://localhost:3000/mcp" \
  -H "Content-Type: application/json" \
  -H "Mcp-Session-Id: $SESSION_ID" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

4. Call `get_fuzzer_summary` with the provided UUID:
```bash
curl -s -X POST "http://localhost:3000/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json,text/event-stream" \
  -H "Mcp-Session-Id: $SESSION_ID" \
  -d "{\"jsonrpc\":\"2.0\",\"id\":2,\"method\":\"tools/call\",\"params\":{\"name\":\"get_fuzzer_summary\",\"arguments\":{\"fuzzerId\":\"$ARGUMENTS\"}}}"
```

5. Report to the user:
   - If the fuzzer exists: show the summary (operations count, FZZ count, AUD count)
   - If not found: inform the user that the fuzzer ID does not exist in the database
