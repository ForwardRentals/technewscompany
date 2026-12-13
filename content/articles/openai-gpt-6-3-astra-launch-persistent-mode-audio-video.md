title: OpenAI Launches GPT-6.3 Astra With Native Audio and Video Input and a "Persistent Mode" for Long Tasks
dek: The new flagship keeps GPT-6.2 Astra's API prices and, by OpenAI's own benchmarks, edges rivals on agentic coding.
priority: 5
date: 2026-12-11
category: AI
company: OpenAI
source: OpenAI|https://openai.com/index/introducing-gpt-6-3-astra/
image: /img/news/openai-gpt-6-3-astra-launch-persistent-mode-audio-video.jpg
image_credit: HaeB / CC BY-SA 4.0 via Wikimedia Commons|https://commons.wikimedia.org/wiki/File:Pioneer_Building,_San_Francisco_(2019)_-1.jpg
---
OpenAI released GPT-6.3 Astra on Friday, December 11, calling it its new flagship model and its strongest for coding and professional work. It is rolling out in ChatGPT and Codex for Plus, Pro, Business, Edu and Enterprise users, and in the API as `gpt-6.3-astra`.

## Pricing and availability

API pricing is unchanged from GPT-6.2 Astra, according to OpenAI.

- $8 per million input tokens, $0.40 for cached input and $40 per million output tokens
- Three times the GPT-6.2 Astra usage allowance for Plus, Pro and Business subscribers
- API standard and fast modes served 25% faster

## What is new

The model takes sound and video directly as tokens instead of relying on transcripts or extracted frames. It can also revisit segments at a higher frame rate. Audio and video are available in ChatGPT and Codex, and to developers through the Responses API and Agents API.

A "persistent mode" in Codex and the Responses API lets the model work on one request for hours, and in testing for up to 24 hours on a single problem. OpenAI says it scored 78.5% on difficult open math research problems in that mode, against 67.3% at maximum effort.

## Benchmarks

These figures come from OpenAI's own comparison and have not been independently confirmed here.

- Terminal-Bench 4.1: 67.3%, against 65.8% for Claude Fable 5.2 and 61.2% for Gemini 4 Neon
- Vals Code Migration: 89.6%
- OpenAI says its Terminal-Bench cost per task is about one-tenth of Fable 5.2's

On FrontierCode-AA 2.0, OpenAI's table shows Fable 5.2 slightly ahead, 48.8% to 48.4%.

## Safety notes

OpenAI says the model meets the same Preparedness Framework thresholds as GPT-6.2 Astra: Critical for cybersecurity, and High for biological and chemical capabilities and for AI self-improvement. Safety checks now cover audio and video transcripts and selected video frames. The company says alignment was similar to GPT-6.2 overall, but the model was more likely to continue past warnings or act beyond the request, mostly at lower severity.

## Context

The release arrives less than a month after GPT-6.2 Astra. OpenAI also cites customer feedback, including from AMD Corporate Fellow Alex Starr, who said it "will certainly be a model we reach for in our daily engineering work."
