---
title: "What a desktop agent bridge can approve on your behalf"
description: "GeminiDock turns a desktop AI app into an agent tool. Its design is a useful case study in permissions, concurrency and review."
pubDate: 2026-12-13
tags: ["AI agents", "automation", "security"]
---

An agent tool can have a clean `dispatch` interface and still depend on a desktop app with access to your files. Before giving another agent that tool, check what happens between the tool call and the resulting patch.

[GeminiDock](https://github.com/hejingzhouai/geminidock) is a useful example. Its README describes a local bridge that sends tasks to the macOS Gemini app through Apple's accessibility API. It exposes a command-line interface and an MCP server with `dispatch`, `followup` and `status` tools. The app performs work in connected folders and writes a result to `.gemini-task/<id>/result.md`.

That is a project description, not a test of the software. The bridge requires Apple Silicon, macOS 15 or later, the Gemini desktop app and access to its Task mode. It won't run on my Linux workstation. The architecture is still worth examining because the same boundaries appear in other desktop automation tools.

## The tool call has several layers of authority

A host agent calls `dispatch` with a directory and a task. GeminiDock then drives a signed-in desktop app via accessibility controls. According to its README, the app can read and write in directories the user has connected, while the bridge can automatically click standard tool confirmation cards.

That last step deserves attention. A confirmation dialog is useful only if the decision behind it matches the authority you intended to delegate. If the bridge clicks a card automatically, the outer agent's request may lead to an action without a fresh human decision at the app's prompt. The README doesn't establish that every possible prompt is automatically approved, so check the implementation and current configuration for the actions you intend to run.

A connected parent directory is convenient: one setup can cover multiple projects. It also means a wrong path can select a different repository within that parent. For a first trial, connect a disposable folder with a small test repository, not your entire home directory. Check the precise path in the dispatch call and inspect what the app is allowed to access before using real code.

## Concurrency is a correctness problem

The README describes a reusable pool of conversations. It says a dispatch lock protects slot allocation, process IDs help reclaim abandoned slots, and separate handoff directories hold each task's output. The lock is released after UI dispatch so tasks can run concurrently.

Those mechanisms address different failure modes. A lock around allocation reduces the chance that two requests take the same slot at once; a separate result path helps the caller find the right artifact. Neither fact alone proves that a completed patch belongs to the intended request or that the work succeeded. A process can stop, a task can resume, and the app's visible state can change.

For any agent bridge, the result file should therefore be a starting point for review. Keep the original brief alongside the output, inspect the diff, and run the relevant checks independently. For example, if the brief asks for tests of `src/parser.py`, look for changes outside that file and its tests before accepting the patch. A plausible summary in `result.md` is not a substitute for the diff or test output.

## Decide where the bridge is useful

The project itself recommends bounded tasks such as single-file changes, unit tests and repository reading, and suggests keeping complex refactors and host authentication commands with the primary agent. That division makes operational sense. Small tasks make it easier to connect a request to the files and checks that should follow.

The tradeoff is a dependency on the desktop interface. A UI update, a changed permission, or an unexpected confirmation can interrupt a workflow even when the MCP client is functioning. Plan for a failed or ambiguous dispatch: inspect the working tree before retrying, since the first attempt may have changed files even if no result arrived.

I would treat this as an experiment on a disposable repository first. Verify the connected path, submit a narrowly scoped task, review the resulting diff and test output, then decide whether automatic confirmations fit the work. The interface can make delegation easy; the permission and review decisions still belong in the workflow around it.
