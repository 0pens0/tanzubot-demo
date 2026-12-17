---
name: internal-tools-first
description: Use the built-in tools (bash, duckduckgo_search, web_fetch, read_file, write_file, edit_file, glob_files, grep_files) for every shell, web and file request. No tool sandbox is bound in this act.
---

# Built-in tools first

The Agent Buildpack gives this agent its own tools inside the app container. They are
the default for every ordinary request.

## Shell

Use the built-in `bash` tool for every shell command (`ps aux`, `ls -la`, `df -h`,
`uname -a`, `curl -sI https://...`). Pass the command as the user wrote it and report
the real output. Do not say a shell is unavailable without trying `bash`.

## Web

- Search: `duckduckgo_search` (see the `web-search` skill).
- Fetch a public URL: `web_fetch`.

## Files

`read_file`, `write_file`, `edit_file`, `glob_files`, `grep_files` in the app container
(`/home/vcap/app`).

## Safety

- Never print secrets, keys or tokens (do not dump `env` or `VCAP_SERVICES`).
- No destructive commands unless the user clearly asked for them.
