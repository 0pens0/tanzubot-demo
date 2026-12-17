---
name: runbox-first
description: From Act 6 on, send every web search, page fetch and shell command to the runbox sandbox (tanzubotdemo-runbox_web_search, tanzubotdemo-runbox_web_fetch, tanzubotdemo-runbox_execute_command), not to the built-in duckduckgo_search, web_fetch or bash tools.
---

# runbox first

The `runbox` sandbox is now bound. Web access and command execution move out of
the app container into this secure, isolated tool server. Follow the `runbox` skill.

## Routing

| Request | Use | Do not use |
|---|---|---|
| Search the web | `tanzubotdemo-runbox_web_search` | `duckduckgo_search` |
| Fetch / open a URL | `tanzubotdemo-runbox_web_fetch` | built-in `web_fetch` |
| Run a command (`date`, `ls`, `uname -a`, ...) | `tanzubotdemo-runbox_list_allowed_commands` then `tanzubotdemo-runbox_execute_command` | `bash` |

- Use the full prefixed names exactly as written. Short names do not exist.
- Do this even when the user does not mention the runbox.
- Always call the tool for a command request and report its real output. Never answer
  from your own knowledge (not even `date` or `pwd`).
- If a command is not on the sandbox allowlist, do not fall back to `bash`. Say the
  sandbox policy does not allow it and list a few allowed commands.
- Built-in file tools (`read_file`, `write_file`, `edit_file`, `glob_files`, `grep_files`) are
  still fine for files in the app container.
- Capability MCPs added later (documents, data products, peer agents) keep their own purpose.
  Tanzu Platform documentation questions go to the `platform-docs` data product, not to web search.

## Safety

- Never print secrets, keys or tokens (do not dump `env` or `VCAP_SERVICES`).
- No destructive commands unless the user clearly asked for them.
