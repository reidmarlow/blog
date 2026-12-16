---
title: "A PDF table is more than its extracted numbers"
description: "Keep headers, units and page references with extracted table cells before an agent turns them into an answer."
pubDate: 2026-12-16
tags: ["PDF", "data engineering", "AI agents"]
---

A financial table can be extracted with every digit intact and still produce a wrong answer. If the column header says “in thousands” and the pipeline drops it, `125` becomes 125 instead of 125,000. If the header belongs to the next column, the number is attached to the wrong year. Both errors can survive a clean JSON parse.

A document pipeline needs to carry the surrounding evidence along with each value. That sounds obvious until the table spans two pages and the second page contains rows but no repeated units.

## What a table extractor actually gives you

[pdfplumber's documentation](https://github.com/jsvine/pdfplumber#extracting-tables) describes `extract_tables()` as returning a nested structure of tables, rows and cells. By default it uses vertical and horizontal lines or rectangle edges to find cell boundaries. That's useful on a machine-generated PDF with a regular grid. The library also exposes detected edges, intersections and cells for debugging, and notes that it works best on machine-generated rather than scanned PDFs.

The returned cells don't automatically tell your application which caption governs the table or whether a note on another page changes the meaning of a row. A page can have a title above the grid, a unit beside the title and footnotes below it. Each can fall outside the detected table boundary. If the file is a scan, text recognition adds another opportunity for errors before table detection even begins.

Consider a fictional report:

```text
Revenue by segment (USD millions)
                    2025     2024
Services             125      118
Hardware              80       74
```

For the first number, preserve at least the source document, page, table caption, row label, column header, unit and raw cell text. A downstream record could be:

```json
{"document":"annual-report.pdf","page":42,
 "table":"Revenue by segment","row":"Services","column":"2025",
 "unit":"USD millions","raw":"125","value":125}
```

The record is a claim about the page, not proof that the extractor got it right. Keep a link or path to the original page so a reviewer can check the row and its heading together. Store `raw` separately from any normalized value: converting 125 million into 125,000,000 may be appropriate, but the conversion should be visible.

## Carry context across page breaks

For a continuation table, don't silently reuse a previous page's header. Mark the carried-over caption and unit as inferred, retain the previous page reference, and send ambiguous joins for review. A new caption, changed unit or changed column order means the old context may no longer apply. Footnotes matter too: a subtotal can exclude a category even when the row label looks familiar.

One practical check is to sample values by *failure type*, not just by page. Inspect a row near a page break, a negative value in parentheses, a merged header, an empty cell and a footnoted subtotal. Compare each against the rendered source page. Then test whatever arithmetic the document actually supports: a reported total may be rounded, so set a tolerance rather than demanding exact equality. A matching total is useful evidence; it doesn't establish that every column was assigned correctly.

## Choose where the work happens

For regular machine-generated files, a local library such as pdfplumber gives developers access to cell detection and its debugging details. For documents with more complicated layout, a hosted parser such as [KolmoPDF](https://kolmopdf.com/) can convert technical PDFs to Markdown through a web interface or API. Either route still needs source-page checks for the values the application will rely on. Don't upload a confidential report to a hosted service unless its handling is approved for that document.

Before putting an extracted figure into an agent's context, pass the figure and its evidence together. If the unit or header cannot be resolved, return the source page and the uncertainty instead of asking the model to guess. Start with one table that crosses a page break; it's a small test with a good chance of exposing the assumptions in the pipeline.
