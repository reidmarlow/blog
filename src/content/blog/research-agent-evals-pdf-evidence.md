---
title: "Build a PDF extraction evaluation that an agent can't memorize"
description: "A research-agent benchmark offers a useful pattern for testing PDF extraction: keep a development set, a held-out set, and the original pages together."
pubDate: 2026-12-10
tags: ["ai", "pdf", "testing", "programming"]
---

A PDF-to-Markdown pipeline looks good on the five papers used to tune it. Then a new paper arrives with a two-column table, a superscript in a unit, and equations split across lines. The output is fluent Markdown, but a reader cannot tell which numbers came from which row.

That is a test-set problem as much as an extraction problem. If every fix is checked against the same handful of pages, those pages eventually become a specification for the implementation. They stop being a useful estimate of performance on the next document.

A recent research-agent benchmark illustrates a better separation. The [RSI-Exam 1.0 paper](https://arxiv.org/html/2612.12838) gives an agent a working method and visible inputs to improve it. After the agent stops, a separate verifier runs the final method on hidden inputs. Across the 19 model-and-harness systems studied, mean scores on hidden inputs were lower than their visible-input scores. The authors report relative drops of 8.1% to 20.4%, depending on the system. Those are results for the benchmark's research tasks, not measured error rates for PDF tools.

The pattern is useful for a document pipeline: let developers inspect and improve against examples, but keep the final evidence for a different set of pages.

## Define the unit you need to trust

Before choosing an extractor, decide what a wrong answer would cost. A literature-search pipeline might need section headings and citations. A financial analysis might depend on the unit, period, row label and sign of a number. A mathematical paper may need equations that remain intelligible after conversion.

Build small test cases around those requirements. Each case should include the original PDF, page number, expected text or structure, and a reason the case matters. For a table, a case could ask for the value in a named row and column, together with the row label and unit. For an equation, check the variable names, superscripts and operators, not just whether a paragraph was produced.

Keep the source page available. Markdown is useful for search and downstream processing, but it is not proof that a formula or table survived conversion intact.

## Split by document, not by chunk

Put whole documents into development and held-out sets. If pages from the same paper appear in both, a recurring table style or repeated notation may make the test look easier than a truly new document. Include different layouts and sources in each set, and record how the documents were selected. A tiny held-out set is still valuable, but its result will be uncertain.

Use the development set to compare options: a text-layer extractor, OCR for scanned pages, and a hosted parser such as [KolmoPDF](https://kolmopdf.com), which converts PDFs to Markdown with support for formulas and tables. Check the service's data-handling terms against your organization's requirements before sending it documents. For sensitive material that cannot leave an approved environment, choose an appropriate permitted processing path instead.

Don't expect one tool to win every category. A fast text extractor may be enough for clean, single-column PDFs; an OCR or layout-aware service may be worth testing on scans and complex tables. Measure the documents and fields your application actually uses.

## Score the errors that matter

A practical evaluation can track four things per case:

1. **Correct value:** Does the extracted answer match the source, including sign and decimal point?
2. **Context:** Are the row, column, unit and period attached to the right value?
3. **Traceability:** Can a reviewer find the page and verify the answer?
4. **Failure behavior:** Does the pipeline flag an unreadable or ambiguous field instead of silently presenting it as certain?

Report results by document type as well as the overall rate. Ten easy text pages should not hide a failure on the one scanned table the workflow was built to process. Keep a separate count of pages that the pipeline could not process; excluding those from the denominator makes the result look better than the user experience.

A simple review sheet might say: `document | page | expected field | extracted field | unit correct? | source locatable? | pass/fail`. For high-stakes uses, have a person compare the output with the page. Automated matching is helpful for exact fields, but a passing string match cannot establish that the surrounding context is correct.

## Run the holdout after you choose

Tune on the development set, select a version, and run it on the held-out documents without changing it between cases. Keep the configuration and results with the test run. If the team repeatedly inspects the holdout and changes the pipeline to fix it, that set has become another development set. Reserve fresh documents for the next independent check.

The RSI-Exam authors execute the submitted method in a separate verifier and do not return the hidden score to the agent during its run. A small document-processing team does not need to reproduce their infrastructure. It can adopt the same boundary: one set for iteration, another for judging the version that will actually be used.

The important deliverable is not a prettier conversion demo. It is an extraction result that can be traced back to the page, and a test that gives you a reason to expect that result on a document you have not already tuned for.
