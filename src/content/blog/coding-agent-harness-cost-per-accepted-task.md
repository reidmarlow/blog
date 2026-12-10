---
title: "Measure your coding agent's harness before changing models"
description: "A same-model comparison shows why agent tool schemas, cached context, and task quality belong in the same cost evaluation."
pubDate: 2026-12-11
tags: ["ai", "agents", "programming", "testing"]
---

Two coding agents can use the same model and leave you with similar-looking patches while consuming very different amounts of context. If you compare model prices without looking at the agent harness—the loop that selects tools, assembles prompts, runs commands, and returns results—you can miss a substantial part of the bill.

The [MiniMax Code technical report](https://arxiv.org/abs/2612.13801) provides a useful starting point. Its authors ran the same M4 checkpoint in eight harnesses on 230 curated tasks. In their single-run snapshot, MiniMax Code scored 57.59% and Claude Code 58.18%, while consuming 20.68 million and 48.23 million raw candidate tokens per assigned task, respectively. The authors develop MiniMax Code, so this is a vendor comparison worth checking against your own workloads.

Those token counts include cache reads, uncached input, and output. They are not dollar amounts. In the report's weighted calculation, using a cache-read multiplier of 0.2 and an output multiplier of 4, the corresponding figures were 5.01 million and 11.16 million weighted tokens per assigned task. Actual spend depends on your provider's prices and what your configuration sends to each model.

## What the comparison can and cannot tell you

The tasks came from public suites spanning software engineering, terminal workflows, computer use, security, search, and other tool-assisted work. Each harness used its native defaults and the same model checkpoint, with frozen verifiers. Execution failures counted as zero. At snapshot time one task each for MiniMax Code and pi was still in flight; those were excluded from their scores, although token totals were divided by all 230 assigned tasks.

That is a useful controlled comparison, not a prediction for a particular repository. It is one checkpoint, one run, a curated mix of tasks, and a set of defaults. The score is the verifier's judgment, which can miss defects that matter to a maintainer. The authors report confidence intervals for score differences that span zero among the top peers; that does not prove the harnesses produce equivalent patches. Some role-routed configurations also omit non-M4 auxiliary calls from the candidate-token totals. Include every model call when measuring your own total cost.

## Look at the repeated context

A tool call costs more than its output. The next request may carry the conversation, previous results, tool declarations, and instructions again. Prefix caching can discount repeated input, but cached tokens may still be billed, and a change near the start of a prompt can reduce cache reuse.

In the report's tool-use suite, 162 connected MCP tools across 32 servers had an estimated 46,168 tokens of declarations before a task began. The MiniMax harness keeps frequently used tools available and defers extension schemas beyond its thresholds, using search to find a tool when needed. That saves space only if the agent can still find and call the right tool. A smaller prompt that makes tool discovery fail is a bad trade.

The same logic applies to large command outputs. Consider an agent running a test suite that prints thousands of lines on every failure. Returning the failure summary and the relevant traceback may reduce subsequent context, while storing the full log where the agent can retrieve it. Keep a path to the original output so the agent can inspect details when the summary is insufficient. Treat this as a design to evaluate, not a measured result from the paper.

## Run a small comparison on your own work

Choose a fixed set of representative tasks, such as a failing test, a small dependency update, and a bug requiring a repository search. Record the starting commit and give each harness the same task text, model, permissions, and time budget where feasible. Keep their configurations and tool availability alongside the results; defaults are part of the system being compared.

For each run, save:

- Whether the final patch passes the same tests and review criteria, including failures and abandoned runs.
- Uncached input, cached input, and output tokens for every model and worker, plus the applicable prices.
- Elapsed time and the number of times a person had to clarify, intervene, or redo work.
- The prompt and tool-output changes that affected the result, without storing secrets in logs.

Calculate total spend divided by accepted tasks, not just the average token count of successful runs. For example, if ten assigned tasks cost $10 in total and a reviewer accepts five, the observed cost is $2 per accepted task. A harness that declines a difficult task cheaply should not look artificially efficient because the failed attempt disappeared from the denominator.

Then change one thing at a time. Try deferring rarely used tools, limiting oversized outputs with a way to fetch the full log, or keeping stable instructions ahead of changing session data. Rerun the same cases and compare acceptance as well as cost. The paper's attention figures are modeled from interactions rather than timed with human participants, so measure actual review and intervention time if that cost matters to your team.

The practical question is whether a harness leaves you with an acceptable patch at a cost your workflow can support. Keep the test failures, human corrections, and all worker calls in the record; those are often where a cheap-looking run becomes expensive.
