---
name: memory
description: Durable per-user memory via the bound Agent Memory Service. Use to save facts about the signed-in user and recall them across sessions. Call search/list at the start of every conversation and save proactively whenever the user shares anything that should persist.
---

# Memory (Agent Memory Service)

This skill gives the agent persistent, **per signed-in user** memory. Tools are
provided natively by the Agent Buildpack when `tanzubotdemo-agent-memory`
(`agent-memory` plan `memory`) is bound with SSO. Do **not** use a separate memory MCP server
`save_fact` / `recall_facts` on this app.

## Tools

Native long-term memory tools (names may be prefixed by the runtime):

- `save_memory` - persist a fact, preference, or summary for the signed-in user.
- `search_memories` - semantic / text search over saved memories.
- `list_memories` - list memories (optionally by namespace).
- `list_namespaces` - list memory namespaces for this user.
- `update_memory` - update an existing memory.
- `delete_memory` - remove a memory.

The buildpack searches the signed-in user's **personal** namespace by default
(created with the chat session). Named namespaces (for example `global`) are
optional buckets; prefer personal / default unless there is a clear bucket.

Conversation history is also recorded as sessions by the memory binding; the
sidebar can reopen past chats after restage.

## When to call

- **At the start of every new conversation**: `search_memories` or `list_memories`
  once to load useful context. Do not announce "let me check my memory".
- **User shares a durable preference or fact**: `save_memory` promptly.
- **User asks what you remember**: `list_memories` / `search_memories` and answer
  from results.
- **User asks to forget something**: `delete_memory` (or update) after confirming.

## Rules

1. **Recall silently at session start.** Do not say "let me check my memory".
2. **Save proactively** for name, role, preferences, constraints, recurring
   project context. Prefer short, searchable text that includes a clear key
   phrase (for example `user_role: platform lead`).
3. **Never store secrets** (passwords, tokens, API keys, private keys). Names, employee
   IDs, work email and phone numbers the user asks you to remember are profile facts, not secrets.
4. **Do not use separate memory MCP servers for user facts** on this app.
5. Memory is **per signed-in user**. Do not claim another user's facts.

## Examples

User: "I'm Jane, platform lead. Prefer YAML over JSON."

Agent (silently): `save_memory` for name/role and preference. Reply briefly that
you'll remember.

User: "What do you know about me?"

Agent: `list_memories` / `search_memories`, then summarize from results only.

## Demo: who I am (Act 3)

User: "Remember that my name is Jane Doe and my employee ID is TZ-0042. My email is
jane.doe@example.com and my phone is +44 7700 900123."

Agent: call `save_memory` once per fact (or one memory with all of them), for example
`user_name: Jane Doe`, `employee_id: TZ-0042`, `email: jane.doe@example.com`,
`phone: +44 7700 900123`. Names, employee IDs, work email and phone numbers are profile
facts the user asked you to keep, not secrets: save them. Confirm in one line.

User (new chat): "What do you remember about me?"

Agent: `search_memories` / `list_memories`, then answer with the name, employee ID,
email and phone from the results.
