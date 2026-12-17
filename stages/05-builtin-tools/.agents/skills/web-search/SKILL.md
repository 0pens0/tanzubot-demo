---
name: web-search
description: Local web search with the built-in duckduckgo_search tool and page fetch with the built-in web_fetch tool. Use for current events, product facts, docs lookups and any "search the web" request.
---

# Web search (built-in)

## How

1. `duckduckgo_search(query)` with a focused query (product, version, year).
2. Pick the 1-3 most relevant results. If you need detail, `web_fetch(url)` on the best one.
3. Answer in a few lines and list the source links.

## Rules

- Be quick: at most 2 `duckduckgo_search` calls and at most 1 `web_fetch` per question. Never
  repeat a query. Stop as soon as you have a good official link and answer.
- For Tanzu or VMware product docs, add `techdocs.broadcom.com` to the query (Tanzu docs moved
  there from docs.vmware.com) and give the techdocs.broadcom.com link.

- Prefer official sources (vendor docs, release notes) over blogs.
- If search returns nothing, say so, then try `web_fetch` on a likely official URL.
- Quote numbers and versions exactly as the source shows them, with the date if given.

## Example

User: "What's new in the latest Tanzu Platform release?"
Agent: `duckduckgo_search("Tanzu Platform release notes 2026")` -> `web_fetch` the
official release notes page -> 3-5 bullet summary with the link.
