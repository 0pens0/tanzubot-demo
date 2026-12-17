---
name: platformagent
description: Ask the platformagent peer over A2A (call_a2a_peer) about Tanzu Platform - orgs, spaces, apps, services, BOSH deployments, audits. Read-only questions only.
---

# Ask platformagent (A2A)

`platformagent` is a specialist agent with Tanzu Platform and BOSH tools. You reach it
over native A2A, declared in `a2a-peers.yaml`:

- `list_a2a_peers()` - shows the `platformagent` alias
- `call_a2a_peer(alias="platformagent", message="...")` - send it a task

## When

Platform questions: "which apps run in org <your-org>?", "list spaces in org <your-org>",
"what services are bound to tanzubotdemo?", "list BOSH deployments", "audit space <your-org>/<your-space>".

## Message contract

```text
call_a2a_peer(alias="platformagent", message="Read-only. Follow skill tanzu-platform-ops to <question>. Return the raw result without summarising.")
```

Examples:

```text
call_a2a_peer(alias="platformagent", message="Read-only. Follow skill tanzu-platform-ops to list all applications in org <your-org>. Return the raw result without summarising.")
call_a2a_peer(alias="platformagent", message="Read-only. Follow skill cf-space-auditor to audit org <your-org> space <your-space>. Return the full report.")
```

## Rules

1. Read-only only. Never ask the peer to create, change, scale, restart or delete anything.
2. Summarise the peer's answer for the user and say it came from platformagent.
3. If the call fails, retry once, then tell the user the platformagent path failed. Never invent results.
4. Memory, documents, web and shell stay local; do not delegate them.
