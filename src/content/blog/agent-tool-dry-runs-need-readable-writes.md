---
title: "Agent tool dry runs need writes they can read back"
description: "A look at ToolVisor's private write overlay, and what happens when an agent finally commits its plan."
pubDate: 2026-12-15
tags: ["AI agents", "developer tools", "testing"]
---

An agent creates an email draft, edits it, reads it back, and then sends it. Now run that workflow 20 times to compare plans without sending 20 emails. Blocking the send call is easy. Making each trial see its own draft and edits is the harder part.

Microsoft's [ToolVisor paper](https://arxiv.org/abs/2612.17637) describes a proxy that keeps speculative writes private while letting later tool calls observe their effects. The paper reports results from Microsoft Copilot Tuning and an agent benchmark; it is a preprint, and the numbers describe those specific setups.

## A private overlay for each trial

A fake success response from `create_draft` isn't enough. If `get_draft` then asks the real mailbox for the new ID, the draft doesn't exist. A mock mailbox can make the sequence work, but its data and behavior need to stay in sync with the real service.

ToolVisor puts a handler between the agent and each service. A speculative write records a modeled effect in the session instead of calling the live write endpoint. A later read can combine live data with that session's changes. For a draft created in the session, the handler can answer entirely from the overlay. Each trial has its own history, so one candidate plan doesn't see another candidate's draft.

A minimal sequence looks like this:

```text
create_draft → temporary ID v1, private draft recorded
update_draft(v1) → private draft changed
get_draft(v1) → returns the changed private draft
send_draft(v1) → pending send recorded, no email sent
```

The diagram omits a lot of service-specific work. The handler needs to know which fields an update leaves alone, whether a deleted item appears in a list and how list pagination changes. Tool schemas alone don't describe all those relationships. The paper reports a median of 598 lines of handler code per tool server across its deployment. This is an integration project, not a generic flag on an MCP client.

## Search gets a more useful branch

The authors evaluated tree search on 600 AutomationBench tasks. They report 43.7% pass@1 for single-shot inference, 48.6% for tree search that must commit at each write, and 77.0% for tree search with virtualization. The comparison is about that benchmark and its search setup, not a promise that adding a proxy raises every agent's success rate by 28.4 points.

The mechanism is worth separating from the score. When a search branch can inspect the consequences of several dependent writes without releasing them, it can evaluate a longer candidate workflow before choosing one. A mock might allow that too, but its simulated service behavior and data can diverge from the real one.

There are still places where live reads plus an overlay cannot reconstruct the right answer. Search ranking might depend on hidden server logic. A deleted item can change a page boundary in ways that require fetching more results. The authors' interface inspection found no such reconstruction limits for 688 of 713 tools; that is an assessment of those interfaces, not a measured guarantee that every response was exact.

## Commit is a separate problem

Once a user approves a chosen plan, ToolVisor can replay its recorded writes. The temporary ID from `create_draft` must become the real service ID in later calls. Replacing every occurrence of the temporary string would be unsafe: the same text might legitimately appear in the email body. The paper describes substituting IDs in declared reference fields.

Failures matter more at this boundary. If creating the real draft times out, the service might have created it even though the client never received a response. Blindly retrying can create a duplicate. ToolVisor records outcomes and stops on uncertainty unless retry is safe. A later failed call also does not undo earlier successful writes. Sending across independent services is not an atomic transaction.

The overlay doesn't give snapshot isolation either. Another user can change the live mailbox between reads. And a proxy cannot protect calls that bypass it, including a nominally read-only endpoint with hidden side effects.

## What to build first

For a small agent integration, start with one workflow and write down what each call changes and what subsequent calls must see. Test create → update → read → delete, including list results and missing objects. Give generated objects temporary IDs that cannot be confused with live ones. At commit, show the planned side effects, require approval where appropriate, and record each outcome before advancing.

Also test the unglamorous cases: an external edit during a trial, a timeout after a create, a failed second write, and a call that skips the proxy. If the service cannot tell you whether a timed-out create succeeded, stop and surface the uncertainty rather than retrying blindly. A dry run is useful only when its boundary is clear to the person approving the real run.
