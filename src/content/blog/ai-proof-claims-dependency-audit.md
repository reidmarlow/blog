---
title: "An AI proof claim is a dependency audit, not a passing test"
description: "OpenAI's abc conjecture preprint makes a useful case study in tracking claims, dependencies and independent verification."
pubDate: 2026-12-14
tags: ["AI", "verification", "developer tools"]
---

A generated proof can be internally polished, cite a stack of lemmas and still contain a mistake. The useful engineering response is to preserve the claim and its dependencies so someone qualified can check them—not to promote the document's conclusion to a verified result.

OpenAI's December 11 [abc conjecture preprint](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) provides a timely example. Its abstract claims a proof and an explicit bound. The repository [describes it as a preprint](https://github.com/openai/math/tree/main/preprints/The-abc-conjecture-December-11-2026); publication in a repository is not independent mathematical verification. I haven't verified its proof, and the claims below describe what the manuscript says, not an established resolution of the conjecture.

## Start with the exact claim

The paper considers coprime positive integers `a`, `b` and `c` with `a + b = c`. Write `rad(abc)` for the product of the distinct primes dividing `abc`. For example, `1 + 8 = 9` and `rad(1 × 8 × 9) = 2 × 3 = 6`.

The manuscript states that for every positive ε there is a bound of the form `c ≤ Kε × rad(abc)^(1+ε)`. It goes further and states an explicit threshold; for rational ε it says the least multiplier can be computed. Those are statements to check. A few examples can help catch transcription mistakes, but no finite selection of examples proves a statement about all qualifying triples.

The distinction matters for software too. A model can produce a SQL migration, show three successful examples and assert that it preserves an invariant. The examples may be useful regression tests. They don't establish the invariant for every input, transaction ordering or database version.

## Follow the dependencies

The paper's introduction says its explicit bound uses an effective truncated Vojta inequality, with a numerical specialization to a marked line. The bibliography identifies that inequality with [another OpenAI preprint](https://github.com/openai/math/blob/main/preprints/Vojtas-conjecture-and-strong-Bombieri-Lang-December-11-2026/paper.pdf). The introduction also describes a separate argument based on exceptional triples at different heights.

This is a reason to draw the dependency graph before treating citations as corroboration. A reference can be an essential premise without being an independent confirmation. A reviewer has to inspect the application of the referenced result and, if that result is also unverified, its proof. Calling both documents evidence from two independent sources would misrepresent the relationship.

The same pattern appears in an agent's code review: one generated report asserts the parser is safe because a second generated report says inputs are validated. Trace that assertion to the actual validation boundary, not just another summary. If both reports derive from the same unchecked analysis, the second report hasn't added independent assurance.

## Make the review reproducible

For a high-stakes claim, keep four things together:

- The exact artifact and version: repository commit, file path and a checksum of the document or code examined.
- The claim in a form that can be challenged: assumptions, conclusion and scope, including what is *not* claimed.
- The dependency list: which statements are external, which are proved in the artifact, and which remain unverified.
- The checks and their limits: tests run, cases covered, reviewer identity or expertise where relevant, and unresolved objections.

The preprint's repository supplies [LaTeX source and build instructions](https://github.com/openai/math/tree/main/preprints/The-abc-conjecture-December-11-2026/build). Rebuilding the PDF can check that the source produces a document; it cannot check that the mathematical argument is valid. Likewise, a green build or a passing unit test is a useful result with a specific scope, not a certificate for every claim in a generated report.

For ordinary code, narrow the work until a test can exercise the risky behavior, add edge cases and have someone inspect the diff. For a proof of a longstanding conjecture, the bottleneck is expert mathematical review of the argument and its dependencies. Treating those as the same validation task would give a misleading sense of certainty.

When sharing an agent's result, link the exact artifact and label its review status. If the model's confidence is the only evidence a claim is correct, the next step is verification, not another layer of summary.
