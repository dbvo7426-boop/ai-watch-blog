---
title: "Cohere releases Parse 5.1, expanding document parsing from 9 to 80 languages at $1.00 per 1,000 pages"
description: "Parse 5.1 converts page images into structured Markdown, with language coverage up from 9 to 80, nearly four times the throughput of Parse 5.0, and a 12-benchmark average of 78.5 as reported by Cohere. Parse 5.0 is deprecated on February 15, 2027."
pubDate: 2026-12-16
category: cohere
type: news
tags: [Cohere, Parse, OCR, Document parsing]
source: https://cohere.com/blog/parse-5-1
draft: false
importance: medium
---

Cohere announced Parse 5.1 on December 16, 2026. The model turns page images (contracts, filings, scans, smartphone photos) into structured Markdown for search, RAG and agents.

**What changed from Parse 5.0**

- Language support grows from 9 to 80 languages, including Chinese, Hindi, Russian, Dutch, Polish, Turkish, Indonesian, Vietnamese, Hebrew, Persian, Thai and Greek.
- Better handling of tables, scans and photographed pages.
- Nearly four times the throughput: 8.7 pages per second on one NVIDIA H100, against 2.3 for Parse 5.0.
- Price on the Cohere API: $1.00 per 1,000 pages.

**Benchmarks (reported by Cohere)**

- 12-benchmark average (9 public): 78.5, above Parse 5.0 by more than 9 points. Cohere says only Claude Opus 5.5 scored higher (82.3) among systems tested, and that Parse 5.1 led Google Cloud Document AI, Azure Document Intelligence and Amazon Textract.
- ParseBench 2: 88.1 overall, second of 33 systems.
- MDPBench (17 languages): 89.6, versus 71.0 for Parse 5.0.

**Availability and migration**

- Available on the Cohere API, Model Vault, Microsoft Foundry, Amazon SageMaker, and private or on-premises deployment, with a free trial API key.
- API inputs and outputs are unchanged. Set the model name to `parse-v5.1`.
- `parse-v5.0` requests keep working with a deprecation notice until Parse 5.0 is deprecated on February 15, 2027. Parse 5.0 containers will no longer be maintained.
