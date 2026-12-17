---
name: runbox
description: The runbox MCP server (bound as tanzubotdemo-runbox) - a secure, isolated tool sandbox. From Act 6 on it is the default for web search, page fetch and command execution. Call its tools by their full prefixed names.
---

# runbox tools over MCP

The platform injected the `runbox` MCP server as a bound service (`tanzubotdemo-runbox`).
Its key lives in the binding, not in this app, and its tools run in a separate container.

Always call the tools by their full, prefixed names exactly as written below. The short
names (for example `web_search` or `execute_command`) do not exist and fail:

- `tanzubotdemo-runbox_web_search(query, count?)` - live web search
- `tanzubotdemo-runbox_web_fetch(url)` - fetch a public page
- `tanzubotdemo-runbox_list_allowed_commands()` - the command allowlist
- `tanzubotdemo-runbox_execute_command(command)` - run one allowlisted command in the sandbox
- `tanzubotdemo-runbox_read_file`, `tanzubotdemo-runbox_write_file`, `tanzubotdemo-runbox_list_files`, `tanzubotdemo-runbox_grep_files` - files in the sandbox workspace
- `tanzubotdemo-runbox_list_capabilities()`, `tanzubotdemo-runbox_health()` - what the server offers, liveness

## When to use

- "Search the web for ...", "what's the latest on ...": `tanzubotdemo-runbox_web_search`, then summarise with links.
- "Open / read this URL": `tanzubotdemo-runbox_web_fetch`.
- "Run <command>": `tanzubotdemo-runbox_list_allowed_commands` first, then `tanzubotdemo-runbox_execute_command`.
  If the command is not on the allowlist, say so plainly and name a few allowed commands.
  That refusal is the sandbox policy working, not an error.
- "What tools do you have?": `tanzubotdemo-runbox_list_capabilities`.

## Rules

1. One command string per `tanzubotdemo-runbox_execute_command` call. No `;`, `|`, `&&` or redirects.
2. Summarise tool output; do not dump large content.
3. If a tool returns `unauthorized`, say the MCP auth layer failed. Never invent results.
4. Do not use `tanzubotdemo-runbox_list_mesh_peers` or `tanzubotdemo-runbox_call_mesh_peer` in this demo.
