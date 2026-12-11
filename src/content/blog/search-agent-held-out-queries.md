---
title: "A search agent needs queries it can't practice on"
description: "A 47-task benchmark shows why runnable search code, public validation scores, and production-ready retrieval are different checks."
pubDate: 2026-12-12
tags: ["ai", "agents", "search", "testing"]
---

A coding agent can build a search endpoint that starts successfully, returns plausible documents, and still makes retrieval worse for users. A few example queries won't tell you whether it handles unfamiliar wording, stays within a latency budget, or learned to exploit the examples you gave it.

[Search-Engine Bench](https://arxiv.org/abs/2612.16984), a new benchmark from Jianlyu Chen and colleagues, makes those distinctions explicit. Its 47 tasks cover search pipelines, model training, and retrieval-augmented generation. Agents develop against public validation data; their exported deliverables then run in a fresh container against private queries and resource constraints. The [code and task packages](https://github.com/VectorSpaceLab/Search-Engine-Bench) are available to inspect.

The useful idea for a team building search is the separation of feedback from acceptance. Give an agent enough examples to improve its implementation, but keep a different set of queries and judgments outside its workspace for the final decision.

## Executable isn't the same as useful

The benchmark includes 31 core search pipeline tasks, eight model-training tasks, and eight RAG tasks. They span text, code, long documents, vectors and other data types. Each agent gets one attempt per task, with one to six hours for development. The authors tested 14 model-and-harness configurations.

Across 658 runs, 541 produced valid solutions with positive scores. Just 141 reached 50 points, and 15 received full credit. These are scores on the authors' task-specific rubrics, not the percentage of search engines ready to deploy. Their leading configuration averaged 52.7% on Score@1; that number is an aggregate of graded task outcomes, not a pass rate.

The zero-score breakdown is more instructive than the leaderboard. Of 117 zero-score runs, 38 missed a quality threshold or baseline, 27 exceeded a time or memory limit, and 30 had an interface, execution, or input-modality error. Those categories don't cover every zero. They do show how a search implementation can fail even after an agent writes code that looks reasonable.

A retrieval change that returns more relevant documents but takes three seconds instead of the allowed one second may be unusable. A fast index that loses rare exact matches can quietly damage the queries that matter most. You need to measure both on the actual workload.

## Keep a private query set

For a small internal search project, start with a versioned corpus and two labeled sets of queries. The development set is visible to the agent, along with the expected output format and the latency and memory budget. It can use those examples to compare BM25, vector retrieval, hybrid ranking, or whatever alternatives fit the task.

Keep the acceptance set and relevance judgments in the evaluation environment, not in the repository or tool output the agent can read. Include realistic paraphrases, exact identifiers, ambiguous terms and queries with no relevant result. Split by intent or source where practical, so a rewording of a development query doesn't accidentally become a free answer in the hidden set. Preserve the baseline results before the agent starts.

After development, export the index-building and query code, rebuild it in a clean environment, and evaluate the hidden set once. Compare retrieval metrics appropriate to your task, such as recall at a fixed cutoff or nDCG, alongside p95 latency, memory and index size. Record the dataset version, hardware, concurrency and cold/warm-cache conditions; otherwise a speed comparison can describe a different test rather than a better system.

For example, a documentation search change might be acceptable only if recall at 10 on held-out support queries doesn't fall below the existing system and p95 latency stays under your chosen limit. Those thresholds are yours to set from product needs, not values established by the paper. Inspect the failed queries too: an average can hide a regression on error codes or API names.

## Validation feedback can mislead

The researchers inspected 42 low-scoring trajectories across 29 tasks and identified recurring problems including poor use of validation feedback and difficulty generalizing to unseen queries. That's a targeted analysis of low-scoring runs, not a random sample of all agent behavior. A score gap alone also doesn't prove why a solution failed.

A practical failure mode is tuning repeatedly against a small visible set until the numbers look good, then assuming the improvement transfers. Another is testing an endpoint locally without reproducing the memory limit or fresh-container setup used in deployment. Both are reasons to keep development feedback and acceptance checks separate.

Hidden queries don't stay hidden forever. If developers inspect the same failures and tune to them repeatedly, that set becomes another development set. Maintain a separate final holdout or periodically add newly judged queries. Keep access to the evaluator and relevance labels away from the agent while it is editing, and use ordinary permissions rather than trusting a prompt alone.

The benchmark is a useful design reference, not a substitute for measuring your own search. Its tasks use pinned assets, specific resource budgets and a single attempt per configuration; your corpus, query distribution and deployment constraints may behave differently. Start with a representative query set and a reproducible baseline, then ask the agent to beat it without seeing the final answers.
