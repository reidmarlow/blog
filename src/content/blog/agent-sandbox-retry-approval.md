---
title: "A sandbox failure is not permission to retry outside it"
description: "Codex's separate approval for unsandboxed retries is a useful way to think about agent permissions and error recovery."
pubDate: 2026-12-29
tags: ["ai", "agents", "security", "developer-tools"]
---

An agent runs a command to inspect a project. The command fails inside its sandbox. The agent tries again outside the sandbox, where it can see more files and potentially reach more services.

That second attempt may look like an ordinary retry in a log. It is a different request for access.

The [Codex CLI 0.179.0 release notes](https://github.com/openai/codex/releases/tag/rust-v0.179.0) call out a small change: retrying a sandboxed command without sandbox restrictions requires separate approval. The same release notes also say read-only sandbox restrictions are preserved when directories are reached through symlinks. Both changes address a practical problem for anyone building or operating an agent: a permission boundary should survive the paths the agent takes while trying to complete a task.

## The retry changes the question

Suppose a build command needs to download a dependency. In a restricted environment it fails because network access is unavailable. A useful next step might be to request network access, use an existing dependency cache, or ask the developer to run a setup step. Running the same command with fewer restrictions is another option, but its effects depend on the command and the environment it enters.

The command may run package lifecycle scripts. It may read local configuration or credentials available to the user account. It may also be perfectly benign. The point is that the original approval, if any, covered an execution under one set of constraints. A retry outside those constraints deserves its own decision.

A helpful approval prompt should show the exact command, the working directory, and the restriction being changed. It should say why the retry was requested and which resources may become accessible. A vague "allow retry?" makes it hard for a person to distinguish a network exception from a command that can also modify local files.

## A failure needs a diagnosis

Do not treat every nonzero exit as evidence that a sandbox blocked the command. A compiler can fail because of a typo. A test can fail because the application is wrong. A remote endpoint can return an error even when the sandbox permits the request. Retrying any of those with broader permissions may leave the original problem untouched.

A useful recovery sequence is:

1. Keep the original exit status and diagnostic output.
2. Determine whether the failure points to a denied operation, a missing dependency, a code error, or an external service.
3. If additional access is genuinely needed, ask for the narrowest available change and present the actual command to the approver.
4. Record the result of the new attempt separately from the sandboxed attempt.

These are design recommendations, not a description of every detail of Codex's implementation. They also apply to other systems that delegate shell commands to an agent.

## Paths can disguise the same resource

The symlink item in the release notes is related but distinct. A filesystem path can have more than one name. If a policy protects a directory under one path while an alias reaches the same directory, checking only the displayed path can leave the protection inconsistent.

For a team maintaining a sandbox, that suggests tests which exercise the intended restriction through both the direct path and an alias. Test the operation that matters, such as writing to a directory that should be read-only, rather than merely checking that a path string appears in a configuration file. Run such tests against disposable fixtures, and include the relevant operating systems and sandbox backends in the test plan.

The release notes identify the behavior change; they do not establish that every filesystem layout or platform is covered by a single test. Keep version-specific checks in your own environment.

## Make the approval useful

A sandbox and an approval dialog solve different parts of the problem. The sandbox restricts what a process can do during an attempt. Approval gives a person or policy engine a chance to decide whether a different attempt is warranted. An automatic fallback from one to the other removes the decision at precisely the point where the scope of access changes.

For agent workflows, inspect failure paths as carefully as the successful path. Find where a denied command can be retried, what changes in the execution environment, and who authorizes that change. Then make that transition visible in the log and in the prompt the operator actually sees.
