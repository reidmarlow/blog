---
title: "SGLang 1.0 changes the keys and flags your inference server accepts"
description: "A practical migration checklist for SGLang 1.0: admin credentials, removed flags, router changes, and request validation."
pubDate: 2026-12-06
tags: ["AI", "inference", "developer tools"]
---

An inference server can pass its chat smoke test while the job that updates model weights quietly starts failing. In [SGLang 1.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0), administrative routes require a separate admin key. A normal API key no longer unlocks them. If your deployment has a controller for LoRA adapters, profiling, or weight updates, include that controller in the upgrade test.

The release also removes options deprecated during 0.5 and rejects more unsupported settings instead of silently adjusting them. That's useful feedback, but it can turn a previously working container command into a startup failure. Here's where I'd look before changing the image in production.

## Separate inference from administration

SGLang says routes for weight updates, loading and unloading LoRA adapters, profiling, and several runtime controls return 403 unless the server has an admin key configured with `--admin-api-key` or `SGLANG_ADMIN_API_KEY`. These routes accept the admin key, not the regular `--api-key`. The release notes explicitly say `/flush_cache` and `/abort_request` are unchanged; don't assume every operational endpoint moved into the new category.

Inventory the clients that call admin routes. Give the control plane the admin credential through your existing secret mechanism, and keep ordinary application clients on the inference credential. Test both the expected success and the denial: a chat request using the normal key should work, while an admin request using that key should not. Test a real admin operation with the separate key in a staging environment. A successful health check won't exercise that path.

## Find old flags before the rollout

The 1.0 release removes flags and environment names deprecated during 0.5. One concrete example is `--disable-cuda-graph`: the migration table replaces it with both `--disable-decode-cuda-graph` and `--disable-prefill-cuda-graph`. A configuration that still supplies the old flag stops at startup. Search launch scripts, container arguments, and configuration files, not just the command in the README.

Other changes need more than a find-and-replace. The legacy `sgl-model-gateway` is removed from the repository and the project points users to `sgl-router` 0.1.0. The release notes say some gateway features have not yet made it into the router. Compare your actual routing configuration and test it with your workers before removing the old deployment. The router's flag checks also differ between the version in the 1.0 image and the 0.1.0 PyPI package, according to the release notes.

For NVIDIA installations, the project lists CUDA 13 driver and toolkit requirements for its PyPI package; its Docker images need the driver but not a toolkit installed on the host. Check the [installation table](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) for the image matching your hardware.

## Make failed requests visible

SGLang 1.0 rejects several invalid requests with a 4xx at the entry point where they previously failed later or crashed. Examples in the release notes include an assistant tool call without a function name and invalid values for `logprob_start_len`. This applies to the cases fixed in the release, not a promise that every malformed request is caught.

If your agent client retries every non-200 response, a permanent 4xx can become an expensive loop. Record the status and error body safely, distinguish invalid requests from transient server failures, and fix the request rather than sending the same payload again. Avoid logging prompts or credentials while collecting those errors.

Streaming deserves its own test. The project says it added tests at tool-call chunk boundaries and fixed dropped or merged calls in several parsers, while some parsers still have known gaps. Replay representative tool calls through the parser and model you actually use. A plain text completion won't tell you whether the client assembles a streamed function call correctly.

## Treat benchmark numbers as a starting point

The project reports up to 59% more throughput per GPU on a specific DeepSeek-V4.1-Flash disaggregated workload using GB300 hardware, and faster first tokens on a separate long-prefix test using four B300s. Those are project-reported results for particular configurations, not expected gains for a different model or GPU. The experimental Rust frontend is off by default; the new router and that frontend are separate pieces.

For a practical rollout, start one 1.0 staging worker with the real launch configuration, run normal and admin clients against it, and replay a small set of representative streaming requests. Keep the previous image and configuration available until the control-plane checks and workload measurements pass.
