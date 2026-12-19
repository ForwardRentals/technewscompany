title: Anthropic Says Its Next Opus Model Will Block Help With LLM Pretraining Research
dek: The company says the block covers pretraining data, tokenizers, architectures, optimizers and scaling, and that it expects the policy to be unpopular with some customers.
priority: 5
date: 2026-12-18
category: AI
company: Anthropic
source: Anthropic|https://www.anthropic.com/news/expanding-safeguards-ai-research
---
Anthropic said in a December 18 post that, starting with its next Opus model, Claude will be blocked from helping with large language model pretraining research. The post was written by Sam McCandlish, the company's co-founder and Responsible Scaling Officer.

## What will be blocked

According to Anthropic, the block applies at all model sizes and covers:

- Pretraining data
- Tokenizers
- Model architectures
- Optimizers
- Scaling work

Anthropic says most reinforcement learning and kernel work will not be blocked on the next Opus model, though it expects to add reinforcement learning blocks to future models. Non-LLM machine learning, such as financial models, recommendation systems and fraud prevention, is not targeted.

## How it works

Blocks are visible to users. In Anthropic's apps, blocked requests fall back automatically to an earlier Claude model, and API developers can opt in to the same fallback. The company acknowledged that the blocks are imperfect and may catch unintended work, and said it is trying to improve accuracy. It applies them to all users by default because it often cannot tell who is making a request.

Separately, Anthropic says that since the Claude Fable 5.2 launch it has changed how it trains publicly released models to limit gains in pretraining methods, AI architectures and kernels. It says those changes are built into the model rather than triggered by specific requests, and that it disclosed them in November without detailing them.

## Anthropic's reasoning

The company points to "compute multipliers," algorithmic improvements that cut the computing power needed to train a model and that can spread through papers, leaks, shared code or staff moves. Anthropic lists three concerns: dangerous models spreading without safeguards, progress outpacing human control through self-improving loops, and China closing the gap with democracies.

It also says its internal research models do not carry these limits.

## Context

Anthropic says it expects the policy to be unpopular but "the right thing to do for safety," and that it supports laws applying to all frontier developers, including waiting periods of roughly 60 to 90 days and government power to block training runs or releases. Anthropic also reported, from its own unverified internal evaluation, that Fable 5.2 scored 1,137 on honesty Elo against 1,118 for a version without the training changes.
