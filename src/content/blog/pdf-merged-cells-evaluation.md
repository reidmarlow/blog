---
title: "The PDF table extraction test that catches missing categories"
description: "A supplier price-list exercise shows why character accuracy misses merged cells, repeated headers, and case prices."
pubDate: 2026-12-26
tags: ["pdf", "data", "ai"]
---

A supplier price list can have every digit read correctly and still produce the wrong purchase order. If a category spans four product rows, a simple PDF table extractor may attach it to the first product and leave the next three blank. A two-level header can hide an entire price column.

[Nextia's document AI lesson](https://learning.nextia-ai.com/courses/document-ai/m03/tables-and-spreadsheets/) works through a deliberately generated, two-page supplier catalogue. Its quick pdfplumber extraction gets 172 of 246 expected cells right, even though the lesson says the characters themselves were read correctly. The catalogue and prices are fictional; the failure is easy to reproduce in real document layouts.

The useful unit of measurement here is not text recognition alone. It is whether a downstream application receives each product's category and the correct price for the requested unit.

## Why a clean-looking extraction loses data

The exercise has 41 products and six expected columns. A category is printed once in a tall cell beside several products. The raw extraction puts its text in the first row and returns empty cells for the other rows. Across the example, 33 category cells are empty; another carries a continuation label that needs normalization.

The price header also spans two rows. The top row says “Price (CAD)” across two columns, while the second distinguishes each-item and case-of-six prices. Treat the first row as the complete header and the case column has no usable name. The lesson reports 40 missing case prices from this mistake. The remaining case entry is correctly marked unavailable.

The page break adds another problem: both header rows reappear on page two. A pipeline that treats each row as a product produces 45 rows instead of 41.

## Build a small acceptance set

Choose examples from each supplier layout before sending a full catalogue into a search index or purchasing workflow. Include a row inside a merged category, a row on each side of a page break, and a product with different item and case prices. Record the expected fields and the original page for each.

For the lesson's synthetic sprinkler hose, the item price is CAD 16.00 and the case price is CAD 86.40. Multiplying the first by six gives CAD 96.00, a plausible but wrong answer because the case price is discounted. A retrieval system should return the printed case price with its header and page, not infer it from an item price.

The exercise combines the two header rows, carries category values through merged cells, removes repeated headers and joins the page continuation. It reports 246 correct cells out of 246 on that example. That result is for one generated catalogue, not evidence of accuracy across other suppliers.

Keep a provenance marker when filling a merged category: the source page, the original cell's bounding box and a flag that says the value was inherited. That lets a reviewer distinguish text printed beside the row from a value carried down from a spanning cell. Don't fill every blank automatically: a blank can also mean missing data, so check that the layout supports the merge.

## Choose the source before the parser

If the supplier also provides a spreadsheet, inspect its native cells first. Nextia's equivalent spreadsheet exercise still needs merged-range handling, but its values have sheet and cell addresses. Formula values can be absent if the producing application didn't save a computed value, so check those separately.

For PDF-only inputs, a parser such as KolmoPDF can convert the document into Markdown for inspection or downstream processing. Compare its output with the source pages and the acceptance set before using it for purchasing decisions. A clean Markdown table alone does not prove that a category, header or price survived in the right place.

The lesson's PDF method depends on ruled tables and does not cover scanned tables. For a new layout, check known rows on every page, test the expected column names and route ambiguous cells for review. Keep the original document available so a person can resolve a mismatch.
