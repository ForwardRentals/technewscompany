title: Anthropic Releases Claude Opus 5.6 and Sonnet 5.6, Adding Safeguards and Holiday Usage Boost
dek: Both models are available now across Anthropic's apps and API, AWS, Google Cloud and Microsoft Foundry, with prices unchanged from their predecessors.
priority: 5
date: 2026-12-21
category: AI
company: Anthropic
source: Anthropic|https://www.anthropic.com/news/claude-opus-5-6-and-sonnet-5-6
image: /img/news/anthropic-releases-claude-opus-5-6-sonnet-5-6.jpg
image_credit: Department for Science, Innovation and Technology / CC BY 2.0 via Wikimedia Commons|https://commons.wikimedia.org/wiki/File:Secretary_of_State_Peter_Kyle_visits_Anthropic_in_San_Francisco._(54098999333).jpg
---
Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 on December 21, describing them as more capable models for coding, analysis and visual work. The model IDs are `claude-opus-5-6` and `claude-sonnet-5-6`.

## Pricing and availability

Anthropic said pricing matches the previous generation on its Claude Platform:

- **Opus 5.6:** $4 per million input tokens and $20 per million output tokens.
- **Sonnet 5.6:** $2 per million input tokens and $10 per million output tokens.
- **Opus 5.6 Fast mode:** up to 2.5 times faster at $8 and $40 per million tokens. It is available on Google Cloud and listed as coming soon to the Claude Platform.

Both models are offered on Amazon Web Services, Google Cloud and Microsoft Foundry. In the Claude apps they are available on all paid plans, and Sonnet 5.6 becomes the default for free users. Paid plans that are eligible receive up to twice the usual usage limits from December 21 until January 3 at 4 p.m. Pacific time. Anthropic also introduced Claude 3D Builds, an artifact type for creating 3D models that can be exported or printed.

## Benchmarks

Anthropic published selected results against the prior generation, noting that some come from internal evaluations:

- FrontierCode 2.0: Opus 5.6 scored 57.6% versus 47.3% for Opus 5.5; Sonnet 5.6 scored 52.1% versus 42.2% for Sonnet 5.5.
- Terminal-Bench 4.1: Opus 5.6 scored 73.0% versus 69.2%; Sonnet 5.6 scored 67.9% versus 68.8%.
- AA Intelligence Index v5.1: 65 for Opus 5.6 versus 55, and 59 for Sonnet 5.6 versus 52.

## Safeguards

Classifiers can redirect blocked requests to an earlier model, and the user is notified. Anthropic listed biology, cryptography and advanced math, cybersecurity and harmful-image categories. The company said a block on help with large language model pretraining research applies to Opus 5.6 only, following its [December 18 announcement](https://www.anthropic.com/news/expanding-safeguards-ai-research). Anthropic reported trigger rates below 0.5% of sessions for biology and cybersecurity and below 0.1% for the other areas.

Thinking is always on for both models, and requests that try to disable it return an error. In its automated alignment audit, Anthropic said both models matched or beat earlier models on 10 of 11 measures.

## Why it matters

The release follows the company's recent safeguards and policy posts and extends Sonnet-tier models into its biology safeguards for the first time, according to Anthropic.
