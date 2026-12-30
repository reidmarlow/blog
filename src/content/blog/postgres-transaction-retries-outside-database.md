---
title: "A PostgreSQL transaction retry needs its application logic"
description: "Serialization failures and deadlocks call for a fresh transaction. External side effects make the retry boundary more complicated."
pubDate: 2026-12-31
tags: [postgresql, databases, programming]
---

A checkout transaction reads the last available seat, reserves it, and sends a confirmation email. Under concurrency, PostgreSQL may abort the transaction. If the application retries only the final `INSERT`, it carries forward a decision made from a view of the database that is no longer valid. If it retries the whole function after the email was sent, the customer could receive two confirmations.

A useful retry boundary has to cover the database decision and account for work that the database cannot roll back.

## What PostgreSQL asks you to retry

PostgreSQL's [serialization failure guidance](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html) says applications using Repeatable Read or Serializable isolation must be prepared to retry serialization failures, identified by SQLSTATE `40001`. The retry should include the entire transaction, including the logic that chooses SQL statements and values. PostgreSQL cannot automatically repeat that application logic correctly on your behalf.

A deadlock is another possible reason a transaction fails. PostgreSQL [detects deadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS) and aborts one participant; the documentation says retrying `40P01` may be advisable. Acquiring locks in a consistent order can reduce the chances of a deadlock in the first place. It does not eliminate the need to handle a failed transaction.

A uniqueness violation, `23505`, needs more judgment. A collision caused by two concurrent attempts to select a new key may be transient. A request that repeatedly tries to create an already-registered username is not fixed by repeating it. PostgreSQL explicitly cautions that some constraint errors represent persistent conditions.

## Repeat the decision, not a stale statement

Suppose the application reads inventory, checks that at least one unit remains, then writes a reservation. On `40001`, start a new transaction and read inventory again. The second attempt may find the item has sold out. Returning that result is correct even if the first attempt had decided to reserve it.

Keep a bounded retry policy and surface an error when attempts are exhausted. Contention can cause repeated failures; PostgreSQL does not promise that a retry will succeed. Record the SQLSTATE and attempt count so an operator can tell a persistent hotspot from an isolated conflict.

## Move external effects out of the retry

A database rollback cannot unsend an email or reverse a request already accepted by another service. A common design is to write the reservation and an outbox event in the same database transaction. A separate worker reads committed events and sends confirmations afterward. If the transaction aborts, neither the reservation nor its event commits.

The worker still needs a delivery policy: it can crash after sending the email and before marking the event complete. A stable event identifier and a recipient service that supports idempotency can help suppress duplicate effects. Where the recipient offers no such guarantee, the application must accept or reconcile possible duplicates. An outbox makes the database state and the intent to send atomic; it does not make every external delivery exactly once.

The same concern applies to an ambiguous commit result. If a connection drops while a commit is being acknowledged, the application may not know whether the transaction committed. Blindly repeating a purchase can create a second reservation. Give the original request a stable identifier and enforce its uniqueness in the database so a later attempt can look up the existing result. That is a separate problem from retrying a transaction PostgreSQL has explicitly aborted.
