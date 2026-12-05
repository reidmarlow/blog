---
title: "Prelude 9B makes multilingual model evaluation more interesting"
description: "OpenEuroLLM released a multilingual base model with training artifacts. Here's what to check before using it for a language-specific workflow."
pubDate: 2026-12-06
tags: ["ai", "open source", "llm", "evaluation"]
---

A model can read a sentence in your language and still mishandle the detail your application needs. If you're extracting a payment deadline from a document, a fluent answer with the wrong date is a failure regardless of how natural it sounds.

OpenEuroLLM's [Prelude 9B announcement](https://openeurollm.eu/blog/prelude-announcement) gives developers a useful research starting point for this problem. The consortium describes a dense, text-only base model trained on roughly 10 trillion tokens across 35 languages. It publishes checkpoints, training configuration, code, logs and evaluation results. The announcement says pre-annealing data is available; the annealing data was still being packed when the announcement was written. Check the actual artifact you need rather than assuming every stage is already downloadable.

## A base model needs more work

Prelude predicts the next token. The consortium says it hasn't been instruction-tuned or safety-filtered and advises against deploying it as a chatbot without further fine-tuning and safety mitigations. Loading the weights into an inference server doesn't supply those missing layers. If you need an assistant today, compare against an instruction-tuned model and evaluate the complete application, including its prompt and output checks.

The team says the model follows the Qwen 3 architecture and was trained with a 4K context, later extended to support 256K tokens. That advertised maximum is worth testing, not a promise that a detail buried in a long document will be retrieved correctly. Test your actual document lengths and measure latency and memory on the hardware you intend to use.

## Measure each language separately

The announced data mix puts 80% in English, math and code, with the rest spread across the other languages. The team reports multilingual benchmark results and says performance is strongest in high-resource languages. Neither the language count nor an aggregate benchmark tells you how accurately a particular task works in Finnish, German or any other language.

For a document workflow, make a small set of examples with verified answers in each target language. Include the details that would hurt if wrong: dates, negation, amounts and names. Run the same extraction task on each language and inspect errors by category. If you translate inputs into English first, measure that pipeline separately; a translation error can survive even when the extraction step behaves correctly. Keep the original text alongside the answer so a reviewer can check it.

The published training artifacts make another kind of investigation possible. If a language performs badly, the data catalogue and configuration give researchers a place to inspect the training mix and design a follow-up experiment. They don't prove which training examples caused an individual answer, and inspecting the data alone won't establish that your downstream fine-tune is safe.

Prelude's [announcement and linked evaluation resources](https://openeurollm.eu/blog/prelude-announcement) are the place to start. For an actual deployment decision, keep a held-out set of your own documents and compare task accuracy per language, using the exact checkpoint and inference settings you plan to ship.
