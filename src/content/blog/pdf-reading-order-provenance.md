---
title: "A PDF parser returned every word. The answer was still wrong."
description: "A practical workflow for retaining reading order and page references when technical PDFs become searchable text."
pubDate: 2026-12-28
tags: [pdf, python, rag, developer-tools]
---

A search index can contain all the words from a PDF and still give a reader the wrong passage. Imagine a two-column manual where the left column describes a supported configuration and the right column describes an exception. If extraction interleaves the columns line by line, a retrieval system can return a passage that never appeared in the document.

The failure happens before the embedding model or the search query. It starts with how a page becomes text.

[PyMuPDF's text extraction guide](https://pymupdf.readthedocs.io/en/latest/recipes-text.html) notes that plain extraction follows the text as coded in a document, which may differ from the visible reading order. A header inserted after the page's main content, for example, can show up at the end of extracted text even though a person sees it at the top. The library can return blocks or words with position information, and its `sort` option attempts a top-left-to-bottom-right order. That is a useful starting point, not a guarantee that a two-column layout has been reconstructed correctly.

## Keep the page, not just the text

For a retrieval pipeline, retain the original file and keep a page number alongside each extracted block. When position information is available, store its bounding box too. A result can then take the reader back to the page, and a reviewer can compare the extracted passage with its visual neighbors.

A simple record might look like this:

```json
{
  "document_id": "manual-v3",
  "page": 12,
  "bbox": [72, 145, 285, 241],
  "text": "Extracted passage goes here",
  "extraction_method": "pymupdf-blocks"
}
```

Those values are illustrative. Define whether page numbers are one-based or zero-based, and record the parser version separately so a future extraction can be compared with the first one. A bounding box is a navigation aid, not evidence that the content inside it is correct.

For a machine-generated PDF, PyMuPDF's block or word extraction gives you coordinates to work with. [pdfplumber](https://github.com/jsvine/pdfplumber) exposes characters, lines and rectangles and includes visual debugging; its maintainers say it works best on machine-generated rather than scanned PDFs. These tools are useful when you need to inspect the geometry that produced a bad passage or build a rule for a repeated template.

Scanned pages need a route that can recognize text in images. For mixed technical documents, [KolmoPDF](https://kolmopdf.com) provides PDF-to-Markdown conversion through a web interface and API, and describes support for multi-column layouts, formulas and tables. Its advertised output is another candidate to inspect against the original page; the product does not remove the need for that check. Check your organization's document-handling requirements before sending files to any hosted service. KolmoPDF also lists an enterprise option for private deployment.

## Test the boundaries where meaning changes

A useful test set can be small. Pick a handful of pages from the documents your application actually handles: a two-column page, a page with a header inserted separately, a scan, and a page where a paragraph continues after a figure. For each one, write down the expected text order and where the passage begins and ends. Keep the expected result next to the source page.

Compare candidate output at the passage level. A character-level score alone can reward an extraction that contains every word while joining sentences from separate columns. Check whether a sentence stays with its heading, whether the next paragraph belongs to the same column, and whether the page reference points back to the displayed source. For tables, check the row and column relationships separately; the right number under the wrong heading is still a wrong answer.

Chunk only after deciding on reading order. If a paragraph crosses a page boundary, a chunk can include both parts, but it should retain both page references. Avoid silently merging an uncertain passage: mark it for review or exclude it from answers that require an exact quotation.

## Make a bad result easy to investigate

When a user reports a bad answer, the useful trail is the retrieved passage, its page reference, the extracted block and the source page. That lets you distinguish an extraction error from a retrieval error. If the indexed passage already mixes two columns, tuning search ranking cannot put the original sentences back in order. If the passage is correct but the wrong one was selected, the next investigation belongs in retrieval.

For an initial implementation, start with a parser that gives you page-level provenance and inspect the difficult pages before indexing the whole collection. Keep the test pages and expected passages when you change parsers. The goal is to know which errors reach readers, and to make each one traceable to the page that produced it.
