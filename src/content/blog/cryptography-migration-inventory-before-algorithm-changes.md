---
title: "Before changing cryptography, find where your systems use it"
description: "Anthropic and OpenAI disclosed undisclosed cryptographic weaknesses. A practical first step is to map dependencies and rehearse replacement, without guessing which algorithms are affected."
pubDate: 2026-12-07
tags: ["security", "cryptography", "infrastructure", "devops"]
---

A cryptographic migration can stall on a mundane question: which of our services actually negotiates which algorithm? The answer may be spread across an application library, a load balancer, an older client and a vendor integration. Changing one package does not update the whole connection.

On December 5, [Anthropic and OpenAI said](https://www.anthropic.com/news/joint-statement-cryptography) their researchers had independently found mathematical weaknesses in some cryptography while testing unreleased models. They say the findings do not affect NIST's post-quantum standards and are not an immediate public threat. They have not published the affected algorithms, methods or exact discovery timelines. The companies say they are moving their own migrations forward to the first half of 2027, with critical systems earlier.

That statement is enough reason to examine migration readiness. It isn't enough to identify a vulnerable library or declare a specific protocol broken. Treat a precise list circulating without evidence as speculation.

## Map the connection, not just the package

Start with one service and trace a request end to end. Record the public endpoint, TLS termination point, internal hops, client libraries and external parties. For each boundary, identify who controls the server and the client, which software versions implement the handshake, and where its configuration lives.

A small inventory can fit in a spreadsheet:

```text
service | boundary | owner | TLS terminator | clients | crypto config | upgrade path
orders  | public   | team A| edge proxy     | web, mobile | proxy policy | proxy + client test
orders  | internal | team A| service mesh   | payments    | mesh policy  | mesh rollout
```

These are illustrative entries, not a claim about a particular deployment. Add certificate issuance and renewal, signing systems, backups, hardware security modules and vendor-managed endpoints where they apply. A dependency inventory should say *who can change each component*, since a managed gateway or an embedded client may have a different release schedule from the application.

Inventory also needs an expiry date. Capture versions and configurations automatically where possible, then compare the record with the deployed state. An old spreadsheet can be worse than a missing one if it makes a migration look complete.

## Rehearse a change across both ends

Post-quantum migration is not a single configuration toggle. A connection depends on compatible implementations and policy at both ends. Before a production change, stage a representative client and endpoint, observe what they negotiate, and test failure as well as success. Include old mobile clients, automated jobs and partner integrations in the test set when they use that boundary.

Keep a rollback that restores the previous *known-working configuration*, and decide beforehand what telemetry will show failed handshakes or unexpected fallback. Rollback improves availability; it does not remove a cryptographic exposure. If a specific weakness is later disclosed, use its actual advisory to decide whether rollback is acceptable.

Avoid rolling a home-grown hybrid protocol or changing cryptographic primitives in application code based on a headline. Use maintained implementations and the deployment guidance for the systems you actually run. NIST publishes the standards and supporting resources at its [post-quantum cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography).

## Prioritize long-lived exposure and slow dependencies

Rank the inventory by consequence and replacement time. Sensitive data that must remain confidential for years deserves attention alongside systems whose clients are hard to update. An internal test service and a public API embedded in thousands of devices have different migration problems.

For each high-priority boundary, assign an owner and a next action: determine the current configuration, ask the vendor for its supported migration path, or run a compatibility test. Keep unknowns visible. The joint statement does not name the affected mathematics, so there is no defensible shortcut from this announcement to a list of emergency patches.

The first deliverable can be modest: one verified connection map, a list of client versions and a tested way to change the endpoint's cryptographic configuration. That gives the team something concrete to update when vendors and researchers publish more detail.
