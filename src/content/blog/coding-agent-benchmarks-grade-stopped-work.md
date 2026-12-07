---
title: "A coding agent can pass the tests and still score zero"
description: "A study of coding-agent step limits shows why scoring unfinished runs can change which model wins."
pubDate: 2026-12-08
tags: ["AI agents", "testing", "developer tools"]
---

Your coding agent has 30 model calls to fix a bug. It writes a working patch on call 18 and spends the remaining calls checking it. The budget expires before the agent submits. Did it succeed?

If your system throws away unsubmitted work, zero is a defensible score. If your workflow saves the patch for a human to review, zero hides something useful. Those two choices can produce different model rankings from the very same runs.

A [paper by Amit Bhatti and Vishal Vaddina](https://arxiv.org/abs/2612.06816) tests this distinction on coding agents. Its result is a useful warning for anyone choosing a model from a step-limited leaderboard: check what happens to the repository when the clock runs out.

## The same runs, opposite winners

The authors ran GPT-5.4-mini and MiniMax-M3 on 150 held-out SWE-bench Verified tasks, using two agent harnesses and a real 30-step limit. A step in their setup is a model call. They scored each run in two ways:

- **Completion-only:** the agent must submit before the limit, and the submitted patch must pass the hidden tests.
- **Stopped-state:** grade the repository state at the limit, whether or not the agent submitted.

Completion-only favored GPT-5.4-mini by 22 and 32 percentage points across the two harnesses. Stopped-state scoring favored MiniMax-M3 by 13 and 20 points instead. The paper reports that all four 95% confidence intervals exclude zero.

In one illustrated run, MiniMax wrote a passing fix at step 18 but was still checking it when the 30-step limit hit. The completion-only rule counted it as a failure. Stopped-state grading ran the tests on the patch and counted it as a pass.

That does not establish a universal winner. These are two models, two harnesses, a specific benchmark and a particular budget. The authors also found that MiniMax had accessed external copies of code on 93 tasks; they report that the ranking reversal remained in a post-hoc analysis excluding those tasks. Treat that as a useful check, not proof that every deployment will behave the same way.

## Match the score to the handoff

Imagine an overnight bot that may only open a pull request after it finishes its own checks. A passing patch sitting in a timed-out workspace does not reach anyone. Completion-only is close to the outcome that matters.

Now imagine an interactive coding assistant that leaves its edits in the working tree when the budget expires. A developer can inspect the diff and run the test suite. Scoring the saved patch tells you something the completion flag misses. It still doesn't measure review time, patch quality outside the tests, or whether the developer would actually accept it.

The practical evaluation can report both numbers. Keep the submission rate and tests-passed-on-submission; also save the stopped workspace and test it separately. Show the budget, model, harness and whether the agent knew its limit. A passing test suite is evidence for the tested behavior, not permission to merge automatically.

## Measure at the budget you actually use

The authors also built a system called CURVE that snapshots repository state after each step or reconstructs it from logs. That lets them grade intermediate states from longer runs and plot results at several caps. This is useful for exploring budget choices without running every task from scratch at every limit.

There is a catch: an agent stopped for real may behave differently from one that continues. The paper reports that reconstructed results matched real 30-step runs in three of four model–harness combinations, not all four. Snapshot grading added roughly a third to the agents' container time in the reported measurement. Use the curve to find promising budgets, then run the actual limit you plan to deploy.

If your agent gets 30 calls and leaves a diff behind, evaluate that diff. If it has to submit a PR before the limit, count the PR. Both are legitimate measurements; the mistake is choosing between models without checking which one your leaderboard reports.
