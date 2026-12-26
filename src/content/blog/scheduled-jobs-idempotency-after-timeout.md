---
title: "Your scheduled job timed out. Did the write happen?"
description: "Cron concurrency settings cannot resolve an API request with a lost response. Give scheduled work a durable identity and a recovery path."
pubDate: 2026-12-27
tags: ["automation", "reliability", "backend"]
---

A scheduled worker sends a request to create a customer report. The remote service commits it, but the connection drops before the response arrives. The worker records a timeout. An hour later, a retry creates a second report and emails it again.

The worker's log accurately describes what it observed. It says nothing conclusive about whether the remote write happened.

This is a useful failure to design around in small automation systems, including agents with write tools. The scheduler can start the work, and a lock can reduce overlap. Neither can recover a response that disappeared after the server committed a change.

## What a cron concurrency setting covers

The [Kubernetes CronJob documentation](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) explicitly says scheduling is approximate: in some circumstances, two Jobs may be created, or none may be created. It recommends idempotent Jobs.

Its `concurrencyPolicy: Forbid` setting prevents concurrent runs belonging to the same CronJob. It does not coordinate different CronJobs. A separate recovery job can therefore overlap the daily job even when both use `Forbid`.

There is also a simpler case: the first worker finishes, and someone reruns the task tomorrow. There is no concurrency left to prevent. The second execution still needs to recognize the report already created by the first.

I would keep overlap control and completed-work detection separate. A concurrency setting protects worker capacity and reduces races. A durable operation identity lets another worker recognize the same intended action after the original process is gone.

## Name the intended action before attempting it

For a daily report, an internal operation identity might contain:

```text
customer-report / account-42 / 2026-12-27 / revision-1
```

The date needs a defined business timezone. A retry after midnight must retain the original reporting date, rather than silently becoming tomorrow's report. If the input is revised, the revision needs an explicit meaning: replace the existing artifact, create a corrected edition, or require a review.

The worker attempt can have its own random ID for logs. Reusing that attempt ID as the operation identity defeats deduplication because every restart receives a new one.

Persist the operation identity and intended request before calling the external service. Keep a stable provider idempotency key with it when the endpoint supports one. Use an opaque key for the provider; there is no need to send customer identifiers in a header.

A database uniqueness constraint can prevent two local records from claiming to be different operations for the same report. It does not make the database transaction atomic with a remote HTTP request. A worker can still crash between the remote write and the local success update.

## Read the endpoint's actual retry contract

[Stripe's idempotent-request documentation](https://docs.stripe.com/api/idempotent_requests) provides a concrete example of the guarantees to check. For API v1, Stripe stores the first request's status code and body after endpoint execution begins. A retry using the same key receives that saved response, including a `500` response.

The distinction matters operationally. Switching to a fresh key because the saved response is inconvenient removes the protection against performing the operation again.

The same documentation says API v1 compares the new parameters with the original request and rejects mismatches. Freeze the request used for an operation. Regenerating report contents, changing an amount, or letting an agent rewrite a payload during a retry can turn recovery into a different request.

Key retention also has a limit. Stripe's API v1 documentation says keys are removed after they are at least 24 hours old; reusing a removed key produces a new request. A local operation record therefore needs to survive the provider's deduplication window if your recovery process can run later.

These are API v1 semantics. The documentation describes different behavior for API v2, where retries can continue failed or partially failed work. Check the version and endpoint your integration actually uses before borrowing a retry rule from another client.

## Keep an unknown outcome visible

A small operation record should distinguish an observed success from an unresolved attempt. For example:

| Local state | What the worker knows | Next action |
| --- | --- | --- |
| Prepared | Request saved; no send attempt started | Claim and send |
| Sending | An attempt started; no conclusive result recorded | Recover using the endpoint's retry or lookup contract |
| Confirmed | Provider returned a successful result and its ID is saved | Reuse that result |
| Needs review | Automatic recovery cannot determine the outcome safely | Inspect the provider before another write |

A stale `Sending` record is deliberately ambiguous. The process may have died just before sending or just after the remote commit. Treating every stale record as failed recreates the duplicate-write problem.

When the service supports idempotent retries, recover with the stored key and unchanged request within the documented window. When it provides an authoritative lookup by a client reference, use that to recover the remote ID. An empty search result is useful only if the service's consistency and uniqueness guarantees make it conclusive.

Some endpoints offer neither. For a consequential action such as sending a customer email, an unresolved timeout may need manual review. Marking it `Needs review` is more accurate than either claiming success or automatically sending again.

## Test the interruption after the write

A happy-path rerun test catches only the easiest duplicate. The more useful test lets a fake provider create the artifact, then drops the response before the worker records success. Restart the worker with the same operation identity and inspect the provider's artifacts.

Also try the restart after the provider's key-retention window, and try two workers handling the same operation at once. A uniqueness constraint or atomic claim should coordinate local ownership; the remote recovery contract must handle a worker that dies after sending.

For an agent workflow, keep this identity and state in the tool adapter or job runner. A fresh conversation should be able to resume an operation without asking the model to remember whether its last write succeeded. Start with the endpoint most likely to cause trouble when repeated, and test the crash immediately after its remote commit.
