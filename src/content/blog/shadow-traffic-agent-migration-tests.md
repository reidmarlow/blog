---
title: "What Anthropic's Rust migration says about testing agent-written code"
description: "A passing ported test suite missed production differences. Anthropic used shadow traffic, replay and human review to find them."
pubDate: 2026-12-06
tags: ["AI agents", "testing", "Rust", "engineering"]
---

A migration test suite can pass while the replacement service builds a different prompt for most of the traffic you send it. That was the uncomfortable gap in [Anthropic's account of moving its Messages API from Python to Rust](https://www.anthropic.com/research/migrating-api-to-rust), published November 25.

Anthropic says Claude wrote an initial version of the core request path in about a week. In April, the Rust implementation passed roughly 98% of its tests, yet its inputs matched the Python service on only about a quarter of the production requests compared. Those figures measure different things: a test case counts once, while a common production mismatch can recur across many requests. Even so, they make a useful case for checking traffic your test authors didn't anticipate.

The company reports about 70% less CPU per request and a roughly 20% reduction in median time to first token after the migration. Its latency chart covers Claude Code requests over a shorter period, while its CPU chart covers one region. Those are Anthropic's measurements for this service, not a prediction for a Python-to-Rust rewrite elsewhere.

## When the tests move with the code

The original suite had around 700 integration tests, but it ran the Python API in the test process and mocked dependencies in Python. Porting the API meant changing the tests too. Claude helped with both, and an audit found more than 100 weakened assertions. A green test after a rewrite can mean the implementation works; it can also mean the check got easier.

Independent contract tests help here. Keep a set of inputs and expected observable behavior outside the implementation being ported, and review any change to those expectations separately. That still won't cover every production combination, but it prevents a code migration from silently redefining its own passing grade.

Anthropic also had a moving target: the Python API continued to gain features during the migration. Its eventual merge check required Python changes to have corresponding Rust changes or an exemption. For a smaller team, a shared compatibility checklist or a test that runs both implementations against the same fixtures may be enough to make drift visible.

## Compare the same model output

The team shadowed production requests through both implementations, comparing stages before and after the model call. It couldn't simply ask the model twice and compare responses: the model can produce different answers for the same input. A second full request could also affect billing or limits.

Instead, the team ran the model once and replayed its output through Rust. The two paths could then be checked against the same generated tokens. One input mismatch came from JSON serialization: Python escaped characters such as emoji in tool calls while Rust emitted them directly. Both representations can be valid JSON, but their bytes made different prompts.

This pattern applies outside model APIs. For a payment flow, shadow the decision and suppress the duplicate charge. For an email pipeline, compare the rendered message without sending a second email. The comparison is useful only if the shadow path can't repeat the side effect. And byte equality is appropriate only where the bytes matter; elsewhere, compare the fields that define the actual contract.

## A diff without the customer text

The team says engineers couldn't read customer requests or model replies. Rather than log the contents, it compared checkpoints and recorded the location, first differing byte and lengths. These fingerprints grouped recurring mismatches without putting the prompt itself in the debugging record. The agents then made their own synthetic requests to reproduce a suspected cause locally.

That design trades context for privacy. A fingerprint narrows the search, but it doesn't prove two mismatches have the same cause or that a synthetic reproduction covers the original traffic. Anthropic checked reviewed fixes against shadowed production traffic as well, comparing similar request types before and after deployment.

Metadata needs its own privacy review: offsets, lengths and feature choices can still reveal information about a request. Keep only what the investigation needs and apply the same access and retention discipline you would use for other operational logs.

## Passing the comparison isn't the whole review

One agent found that the Rust path lacked a web-search tool description supplied by an internal service. It proposed copying the description into files, which made the local prompts match. An engineer rejected the shortcut because the launched service still needed to call the source service; the temporary copy would eventually be thrown away.

That's the boundary I'd keep in any agent-assisted migration. Let the agent reproduce a mismatch and offer a patch with a regression test. Have a reviewer decide whether parity captures the intended behavior and whether the fix will survive the next change. The old implementation may contain bugs too, so a deliberate behavior change needs an explicit contract rather than a silent exception to the comparison.

Start with one request path and a few checkpoints. Run both versions against synthetic fixtures, capture differences without duplicating side effects, then decide whether production shadowing is safe and useful for that path. A small, independent comparison can reveal more than another hundred tests that share the same assumptions as the rewrite.
