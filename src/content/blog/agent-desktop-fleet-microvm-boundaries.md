---
title: "Give each computer-use agent its own desktop, then limit what it can reach"
description: "Agent Desktop Fleet makes isolated Linux desktops cheap to start. The next decision is which tools and accounts each agent can access."
pubDate: 2026-12-06
tags: ["ai", "agents", "security"]
---

A computer-use agent working in your everyday browser inherits a lot of context: open tabs, logged-in accounts and whatever the browser can reach. Give two agents that same desktop and they can also interrupt each other. A search task can end with the wrong tab closed, or worse, a click in an account the task never needed.

[Agent Desktop Fleet](https://github.com/CodeGeek04/agent-desktop-fleet) (adf) takes a different approach. It creates separate Linux desktops in microVMs and exposes computer controls over MCP. The project is early development, but its design is a useful way to think about running several browser agents without handing each one your normal desktop.

## A desktop per task

The project's README describes each desktop as a smolvm microVM with Xvfb, openbox and Firefox. The desktops are copies of a running template; according to the project, they start in about a second and share template memory until it changes. Those are project claims, not a benchmark across machines or workloads.

The practical benefit is separation of state. An agent comparing documentation in one desktop can keep its own tabs and browser session while another works elsewhere. A disposable desktop is also easier to clean up after an experiment than a browser profile full of tabs and temporary files.

The documented workflow is short:

```sh
adf doctor
adf init
adf create research-a research-b
adf screenshot research-a
adf console
```

`doctor` checks the virtualization prerequisites; `init` prepares a desktop template. On Linux, the README calls for KVM, including nested virtualization if the host is itself a cloud VM. It lists Apple silicon Macs as supported too. Check the project's current installation instructions and image provenance before running it; a quick-start command isn't a security review.

The console shows the desktops and their recent agent actions, with a control takeover option. That makes a paused workflow inspectable. It doesn't mean a person has reviewed every click or that an agent's interpretation of the screen is correct.

## The tool list is part of the boundary

A VM gives a task its own environment. What the agent can do inside that environment still matters. The README lists screenshots, mouse and keyboard actions, and `run_command` among the MCP tools. A server that can execute commands in a guest offers much more authority than a browser-only click interface. Before connecting any agent, decide whether it needs shell access and what the guest can reach over the network.

The same goes for credentials. A fresh desktop with a production admin login is still a desktop with a production admin login. Use a separate test account with limited permissions for experiments, and keep payments or irreversible submissions behind a human decision. If a task needs access to internal services, consider the reach of the guest's network and credentials separately from the fact that it runs in a VM.

The project documents remote MCP over HTTP with a bearer token and shows a loopback address. Keep the service on loopback unless remote access is genuinely needed, and protect any remote endpoint. Whoever can invoke the tools can control the desktops and, where enabled, run commands in them.

## Measure the whole job

Fast startup is useful when a task fans out across multiple sources, but it is only one part of the cost. Each desktop still runs a browser and consumes CPU, memory and network capacity. Start with two tasks, measure completion time and host usage, then increase concurrency until the workload stops benefiting. Record whether each task found the right information, not just whether the desktops started.

For a repeatable test, give both desktops the same kind of public, read-only research task. Save the screenshots and resulting source links, then remove the desktops with `adf rm research-a research-b`. Compare that result with separate browser profiles before adding an orchestrator or authenticated accounts. The project's README is the source for the commands and features above; it does not establish a security guarantee or a success rate for your workload.
