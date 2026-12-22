title: AMD Demonstrates 763-Billion-Parameter DeepSeek V4.1 Flash on a Single Ryzen AI Max+ PRO 495
dek: The preliminary result, 32 tokens per second, relies on 2-bit weights and an SSD that holds roughly 135GB of the model.
priority: 3
date: 2026-12-18
category: Chips
company: AMD
source: Hardware Busters|https://hwbusters.com/news/deepseek-v4-1-flash-runs-on-one-192gb-ryzen-chip-at-32-tokens-per-second-with-nearly-half-of-it-on-an-ssd/
---
AMD said in a December 18 blog post that it ran DeepSeek V4.1 Flash, a model listed at 763 billion parameters, on a single Ryzen AI Max+ PRO 495 system, according to Hardware Busters. AMD reported an average of 32 tokens per second.

## How it fits

The 763 billion figure combines a 552 billion-parameter mixture-of-experts backbone, a 196 billion-parameter "Engram" lookup table and a 14 billion-parameter drafter. About 16 billion parameters are active for each generated token, per the report.

- **Hardware:** Ryzen AI Max+ PRO 495 with 192GB of memory shared between CPU and GPU.
- **Memory split:** about 165GB of weights in memory, with the 135GB Engram table kept on an NVMe SSD.
- **Compression:** an Unsloth build of roughly 2-bit weights, which shrinks the download from about 508GB to 300GB. AMD has not disclosed the effect on answer quality.
- **Context:** the test used a 256K-token window, a quarter of the model's 1 million maximum.

## Caveats

AMD called the figure preliminary and expects it to improve. The 32 tokens-per-second average came from three runs of one short SQL prompt. Hardware Busters, citing figures reported by Tom's Hardware, said speeds ranged from 28.3 to 31.8 tokens per second with the drafter enabled and 19.7 without it. A screenshot shared by AMD showed 171 GiB of 184 GiB in use, leaving little headroom.

## Why it matters

The demonstration shows how far local inference on a workstation-class chip can stretch with heavy quantization and storage offload. The model weights are MIT-licensed, and AMD lists support in LM Studio, Unsloth Desktop and AMD Lemonade. The result is a single-vendor demonstration and has not been independently benchmarked.
