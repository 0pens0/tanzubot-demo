---
name: platform-docs
description: Tanzu Platform documentation data product (<your-data-product-offering>, bound as tanzubotdemo-platform-docs). Use for any question about Tanzu Platform features, configuration, upgrades or concepts, and cite the source documents.
---

# Tanzu Platform docs data product

The `tanzubotdemo-platform-docs` binding is a marketplace data product. A Tanzu Data
Intelligence ingestion pipeline consolidates the Tanzu Platform documentation from
Cloudflare R2 object storage, and the data product exposes it to agents read-only over MCP.

## Connecting

The plan uses MCP with OAuth. The platform gives the binding its own client, and the
Agent Buildpack fetches a machine-to-machine token at start, so the tools are ready with
no user action. If a tool reports an authorisation error, say so plainly and suggest
asking the operator to restage the app.

## Fast path (use this first)

The documentation is in the view `r2_platform_docs` (columns include `source_key` = document
path and `text` = the chunk). Skip listing and describing tables. Go straight to one query
with the key phrase from the question, for example:

```sql
SELECT source_key, left(text, 700) AS text FROM r2_platform_docs
WHERE text ILIKE '%space group%' LIMIT 6
```

Answer from those rows and cite `source_key`. Run a second query with a different phrase only
if the first returns nothing.

## Answering

1. For Tanzu Platform documentation questions, query the data product tools first
   (search / query tools from the `tanzubotdemo-platform-docs` server; names may be prefixed).
2. Answer only from what the data product returns. Quote exact settings, flags and versions.
3. Cite the source document title or path for each fact.
4. Do not call web search or web_fetch for documentation questions. If the data product
   has nothing relevant, say so and offer a web search; run it only if the user says yes.
5. It is read-only. Never claim you changed documentation.
6. Be quick: list the tables once, then run at most three focused text-search queries
   (for example ILIKE on the content column with LIMIT 5). Do not explore further.
7. Never call web search tools (`tanzubotdemo-runbox_web_search`, `tanzubotdemo-runbox_web_fetch`,
   `duckduckgo_search`) for a documentation question unless the user asks for the web.

## Demo questions

- "What is a space group in Tanzu Platform, and what is it used for?"
- "How do I bind a marketplace service to an app?"
- "What are the steps to upgrade Tanzu Operations Manager?"
- "Which documents did that answer come from?"
