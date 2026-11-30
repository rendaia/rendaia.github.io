---
layout: default
title: Page-cited RAG over public PDFs, with no vector database to start
description: "Turn public PDFs into page-tagged chunks and answer questions with exact page citations, in about 40 lines of Python and without a vector database."
lang: en
permalink: /rag-with-page-citations/
---

PDF-to-text converters usually lose the two things a retrieval-augmented generation (RAG) system needs most: **tables** and **the page each sentence came from**. Without page numbers, the assistant can't cite its sources and users can't check its answers.

This post turns a public PDF into page-tagged chunks and answers a question with a page citation. It is about 40 lines of Python, needs no LLM key and no vector database, and uses one hosted extraction step.

## 1. Extract page-tagged chunks

The extraction runs on Apify with the [PDF to Markdown, Tables & RAG Chunks Extractor](https://apify.com/rendaia/pdf-markdown-tables-rag-extractor?utm_source=rendaia-site&utm_medium=site). Disclosure: I built it.

```python
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("rendaia/pdf-markdown-tables-rag-extractor").call(logger=None, run_input={
    "urls": ["https://www.irs.gov/pub/irs-pdf/p15.pdf"],   # IRS Publication 15, a U.S. government work
    "pageRange": "36-40", "enableChunking": True, "chunkSizeTokens": 200, "chunkOverlapTokens": 20,
})
chunks = [c | {"source": row["url"]} for row in client.dataset(run["defaultDatasetId"]).iterate_items()
          if row["status"] == "ok" for c in row["chunks"]]
```

Each chunk looks like `{"chunkIndex": 0, "pageStart": 39, "pageEnd": 39, "estimatedTokens": 200, "content": "..."}`. Chunks never cross a page and never cut a word, so the page number is always exact.

## 2. Rank chunks with a tiny BM25

The full script is [`rag_with_citations.py`](https://github.com/rendaia/pdf-rag-extractor-examples/blob/main/python/rag_with_citations.py) in the examples repository. It scores chunks with BM25 and prints the top three with their source and page. In production, replace this step with your embedding model and vector store.

## 3. Real output

```text
Q: What is the maximum failure-to-file penalty?

[https://www.irs.gov/pub/irs-pdf/p15.pdf — page 39] unpaid tax due with that return. The maximum penalty is generally 25% of the tax due. Also, for each whole or part month the tax is paid late, there is a failure-to-pay (FTP) penalty of 0.5% per month...

[https://www.irs.gov/pub/irs-pdf/p15.pdf — page 36] if any failure to make a proper and timely deposit was due to reasonable cause and not to willful neglect...
```

The answer ("generally 25% of the tax due") arrives with the page you can open to check it.

## 4. Tables survive extraction

The same run returns ruled tables as data:

```text
| Calendar year | Wage base limit (each employee) | Tax rate on taxable wages and tips |
| --- | --- | --- |
| 2025—social security | $176,100 | 12.4% |
| 2025—Medicare | All wages | 2.9% |
```

Each table also comes as `headers` and `rows` arrays, together with its page number.

## Limits and cost

- **Born-digital PDFs only.** Scanned pages are flagged with `scanned_warning`, and there is no OCR. Borderless tables come out as text.
- **Pricing:** US$ 0.0015 per successful document plus US$ 0.0002 per page. Failed or scanned documents cost nothing.
- **Example cost:** the five pages above cost US$ 0.0025.

## Try it

**[Run the PDF to Markdown, Tables & RAG Chunks Extractor on Apify](https://apify.com/rendaia/pdf-markdown-tables-rag-extractor?utm_source=rendaia-site&utm_medium=cta&utm_campaign=rag-with-page-citations)**. Paste a public PDF URL and get Markdown, tables and page-cited chunks. US$ 0.0015 per document + US$ 0.0002 per page; failed or scanned documents cost nothing. Code: [integration examples](https://github.com/rendaia/pdf-rag-extractor-examples).
