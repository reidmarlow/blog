---
title: "A rootless agent sandbox still needs a queue"
description: "open-daytona shows how a Slurm cluster can run agent sandboxes without Docker, and why admission control belongs in the design."
pubDate: 2026-12-06
tags: ["ai-agents", "linux", "infrastructure"]
---

An agent evaluation can need hundreds of short-lived environments. Starting all of them at once sounds efficient until they compete for the same CPUs and the test starts measuring contention instead of the agent.

[open-daytona](https://github.com/andylizf/open-daytona), an independent project created on November 29, takes an interesting approach for teams with access to a Slurm cluster. It runs sandboxes inside ordinary jobs using rootless gVisor and exposes an interface compatible with versions of the Daytona Python SDK. It is not affiliated with Daytona. Its design also puts a queue in front of sandbox creation, so an available node doesn't automatically become an overloaded node.

## The pieces

The project's [design](https://github.com/andylizf/open-daytona/blob/main/docs/design.md) describes a gateway that sends requests to node daemons running inside Slurm allocations. A daemon starts gVisor sandboxes under a user namespace; the gateway chooses a node based on load and whether it already has the requested image. A shared image cache avoids rebuilding the same image for every rollout.

That fits a particular constraint: a researcher may be able to submit jobs to a cluster without having root access or a Docker daemon on its nodes. The README lists Linux, unprivileged user namespaces, local disk space and, for a pool, Slurm and a shared filesystem as requirements. Rootless does not mean every host will accept the setup: check the namespace policy with your cluster administrator first.

The gateway's default admission rule assigns 0.8 CPU core per running sandbox and queues additional creates in FIFO order. That's an operational choice, not a guarantee that every workload needs the same fraction of a core. A CPU-heavy build, an idle shell and an agent waiting on a model API have different resource profiles.

## Read the benchmark alongside the queue

The project's README reports a replay of 1,536 recorded terminal-agent reinforcement-learning episodes. With CPU admission enabled, it reports a median command round trip of 0.070 seconds on open-daytona versus 0.156 seconds on hosted Daytona, measured from the same client. These are the project's measurements under its own setup, not a general ranking of the services.

The README separately reports median create-to-ready times of 4.0 and 32.1 seconds in a run that started all 1,536 sandboxes at once. That create-time result comes from a different run than the command-latency result. It should not be read as the latency of the admitted configuration under identical conditions.

For a team's own evaluation, compare completed tasks as well as startup speed. Record time spent waiting in the queue, command latency at the intended concurrency, infrastructure errors and the resulting test outcomes. Then vary the admission limit. A lower startup number is a poor trade if contention makes the reward or test result change.

## The boundary to check before deployment

A sandbox service also has a control plane. The project describes bearer-token authentication at the gateway and separate network stacks for sandboxes. Decide which clients can reach the gateway, where the token lives and which destinations sandbox processes can reach. A separate network stack alone doesn't establish an egress policy.

If you already have a Slurm allocation and need many disposable Linux environments, this project is worth reading. Start with one node, run a representative workload, and check behavior under contention before turning the pool loose on a full evaluation batch.
