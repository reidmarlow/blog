---
title: "A concurrency limit is not necessarily a queue"
description: "GitHub Actions can serialize work, but the default pending-run policy may discard an intermediate request. Pick the policy to match the job."
pubDate: 2026-12-30
tags: [automation, github-actions, engineering]
---

Suppose a deployment workflow is running when two more commits arrive. You add a concurrency group because two deployments must not touch the same environment at once. The next question is easy to miss: what happens to the two runs waiting behind it?

In GitHub Actions, the default is not an unlimited first-in, first-out queue. GitHub's [concurrency documentation](https://docs.github.com/en/actions/concepts/workflows-and-actions/concurrency) says a group normally allows only one pending run. A newer pending run replaces the existing pending run. GitHub also documents an opt-in queuing mode for work that needs to run sequentially without that cancellation.

That's a meaningful distinction. “Don't overlap” says how many jobs can run together. It doesn't tell you whether every request gets its turn.

## When dropping an intermediate run is fine

Imagine a static site built from the current main branch. If commits A, B and C arrive quickly, and the build for A is already running, it may be perfectly reasonable to skip B and build C next. The desired result is the latest site, not an artifact for every intermediate revision.

A linter on a pull request can have the same property: the latest commit matters more than a stale result. GitHub also supports cancellation of an in-progress run when configured to do so. Whether that is appropriate depends on what the running job has already done. Canceling a read-only test wastes some compute; canceling a job halfway through an external change can leave work to reconcile.

## When each request matters

Now replace the static-site build with a job that processes a specific customer's export. B and C are different requests. Replacing B with C doesn't bring the system up to date; it loses an obligation.

The same applies to separate release operations, invoices, and migrations whose inputs represent distinct work. Serial execution may still be necessary, but the pending-work policy must retain the requests. GitHub's [workflow concurrency guide](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency) describes the available controls. Check the current limits and ordering details before relying on its queue for a production process.

A retained queue is not a complete delivery guarantee, either. A run can fail, be canceled, or make a remote change before its response is lost. For consequential writes, keep a durable record of the operation and its outcome outside the runner, and give retries a stable identity that the receiving system can recognize. A human should be able to find a request that needs attention rather than infer success from the absence of a running job.

## Choose the key as carefully as the policy

A concurrency group is a shared boundary. If unrelated environments use the same group, they wait on each other unnecessarily. If two workflows that touch the same environment use different groups, the limit won't protect that environment from overlap. Name the group after the resource being protected, and check which workflows use it.

Before changing the YAML, write down three things:

1. **Resource:** What must not be modified concurrently?
2. **Supersession:** Can a newer request safely replace an older pending one?
3. **Recovery:** If a run fails after an external write, where can someone see and reconcile its state?

For a rebuild of the latest branch, coalescing pending runs may be exactly right. For a stream of distinct requests, retain the requests and make their outcomes visible. Both systems can have a concurrency limit of one; they have very different responsibilities.
