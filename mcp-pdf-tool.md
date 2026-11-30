---
layout: default
title: Give your AI assistant a PDF tool with tables and page citations (MCP)
description: "Give Claude or any MCP client a PDF tool that returns Markdown, tables as JSON and chunks tagged with their source page."
lang: en
permalink: /mcp-pdf-tool/
---

Assistants such as Claude, Cursor or VS Code agents can call tools through the Model Context Protocol (MCP). This post adds one tool that reads a public PDF and returns Markdown, structured tables and page-cited chunks. There is no server to run: Apify hosts the MCP endpoint.

Disclosure: I built the extraction Actor.

## 1. Add the server

```json
{
  "mcpServers": {
    "pdf-extractor": {
      "url": "https://mcp.apify.com/?tools=rendaia/pdf-markdown-tables-rag-extractor,get-dataset-items"
    }
  }
}
```

The first time, the client opens a browser to sign in to Apify (OAuth). The `get-dataset-items` tool lets the assistant read the results once the run finishes.

## 2. Ask for something concrete

> Extract the tables from page 39 of https://www.irs.gov/pub/irs-pdf/p15.pdf and tell me the 2025 social security wage base, citing the page.

The assistant calls `rendaia--pdf-markdown-tables-rag-extractor`, which returns the run status and the dataset ID, and then calls `get-dataset-items`. The table on that page includes `2025—social security | $176,100 | 12.4%`, so the answer can cite page 39.

## 3. What the protocol exchange looks like

The examples repository has [`mcp_call.py`](https://github.com/rendaia/pdf-rag-extractor-examples/blob/main/mcp/mcp_call.py), which runs the protocol by hand with plain JSON-RPC. A real run:

```text
Tools: ['get-dataset-items', 'rendaia--pdf-markdown-tables-rag-extractor', 'get-actor-run', 'get-key-value-store-record', 'abort-actor-run']
Run: SUCCEEDED dataset: 7M0AqfXUu5ivDpDS9
ok https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf
<!-- page: 1 -->

Dummy PDF file
```

## Tips

- Ask for a `pageRange` on long documents so the tool output stays small enough for the context window.
- Scanned PDFs return `scanned_warning` and are not charged. There is no OCR.
- **Cost:** US$ 0.0015 per successful document plus US$ 0.0002 per page. A 10-page report costs US$ 0.0035.

[Open the Actor page](https://apify.com/rendaia/pdf-markdown-tables-rag-extractor?utm_source=rendaia-site&utm_medium=site)

## Try it

**[Run the PDF to Markdown, Tables & RAG Chunks Extractor on Apify](https://apify.com/rendaia/pdf-markdown-tables-rag-extractor?utm_source=rendaia-site&utm_medium=cta&utm_campaign=mcp-pdf-tool)**. Paste a public PDF URL and get Markdown, tables and page-cited chunks. US$ 0.0015 per document + US$ 0.0002 per page; failed or scanned documents cost nothing. Code: [integration examples](https://github.com/rendaia/pdf-rag-extractor-examples).
