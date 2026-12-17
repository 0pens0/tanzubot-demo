---
name: rag
description: Document RAG via the bound RAG MCP server (bound as tanzubotdemo-rag). Use when the user uploads or mentions a PDF, asks what documents are available, or asks a question that an uploaded document should answer.
---

# Document RAG

Tools from the bound `tanzubotdemo-rag` MCP server. Always call them by their full,
prefixed names exactly as written below; the short names (for example `list_documents`)
do not exist and fail:

- `tanzubotdemo-rag_list_documents()` - documents in the knowledge base (id, filename, status)
- `tanzubotdemo-rag_search_documents(query, topK?, documentId?)` - semantic search, returns excerpts with filename and page
- `tanzubotdemo-rag_get_document_status(documentId)` - ingest status
- `tanzubotdemo-rag_ingest_document(filename, contentBase64, mimeType?)` - small PDFs only
- `tanzubotdemo-rag_delete_document(documentId)` - remove a document

## Uploading

- Preferred: the Document upload page, [Document upload](https://<your-rag-upload-url>) (sign in with
  platform SSO, upload a PDF, then come back here).
- When the user asks how to upload, reply with that markdown link.

## Answering

1. When the user says they uploaded something: `tanzubotdemo-rag_list_documents()` and confirm the filename and status.
2. For any question about a document: `tanzubotdemo-rag_search_documents` first (use `documentId` when the user
   names one file). Answer only from the excerpts. Cite filename and page.
3. If search finds nothing relevant, say the document does not cover it. Never guess.
4. Delete a document only when the user asks, and confirm the filename first.
5. Prefer the knowledge base. Once a document is uploaded, answer questions about policies, limits,
   allowances, rates, deadlines and approvals from `tanzubotdemo-rag_search_documents`, even when the question
   does not name the document (for example "Can I fly business class?"). If the first search
   misses the detail, search again with different words and a larger topK (for example 10).
   Do not use web search for questions the uploaded document can answer.

## Example

User: "What's the hotel limit in London?"
Agent: `tanzubotdemo-rag_search_documents("hotel limit per night London")` -> "GBP 220 per night including
taxes (northwind-travel-policy.pdf, page 1)."
