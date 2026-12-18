title: Google Releases Gemini Live 1 and Gemini Live Duplex 1 Voice Models
dek: The two speech-to-speech models are available to developers in Google AI Studio, and Gemini Live 1 is rolling out in the Gemini app on mobile.
priority: 3
date: 2026-12-16
category: AI
company: Google
source: Google blog|https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/
image: /img/news/google-gemini-live-1-duplex-1-voice-models-ai-studio.jpg
image_credit: Asoundd / CC BY-SA 4.0 via Wikimedia Commons|https://commons.wikimedia.org/wiki/File:Googleplex_HQ_(cropped).jpg
---
Google on December 16 released two real-time voice models, Gemini Live 1 and Gemini Live Duplex 1, making both available to developers in Google AI Studio and through the Live Interactions API.

## The two models

Gemini Live 1 is described as a production-grade dialogue model for voice agents. Google says it supports more than 70 languages and more than 2,000 voices, and that it is rolling out across Gemini Live on mobile in the Gemini app.

Gemini Live Duplex 1 is a full-duplex model, meaning it can listen and speak at the same time. Google says it can see, listen and talk at once, and can keep watching video while it speaks. It is primarily optimized for English and also offers more than 2,000 voices. Google's post does not say it is available in the Gemini app.

Both models build on an upgraded foundation from Gemini 4 Live, and all audio they produce carries an imperceptible SynthID watermark.

## Availability and pricing

- Model IDs in the API are gemini-live-1 and gemini-live-duplex-1.
- Implicit context caching is supported, with a 95% discount on cached input tokens.
- Developer platforms integrating the Live API include Agora, Fishjam, LiveKit, Pipecat, Stream Agents and Vercel.

Google did not list other prices in the announcement and pointed to its pricing page.

## Reported benchmarks

These results come from Google's announcement and were not independently verified here.

- Gemini Live Duplex 1 ranks first overall on the Artificial Analysis Speech-to-Speech Index, with Gemini Live 1 ranked third.
- Duplex 1 leads Full-Duplex-Bench v1.5 with an 88.4% average.
- Gemini Live 1 reaches 88.0% task completion on Sierra's Tau-Bench 3.0 Voice, up from 79.2% for the previous model.
- Google also introduced LiveAV-Bench, a new benchmark for real-time audio-visual models.

## Context

Voice agents are a growing area for the major AI labs, and full-duplex models aim to handle interruptions and overlapping speech more naturally than turn-based systems. Google summarized the release by saying Duplex 1 "debuts as our full-duplex model," while Live 1 "upgrades our production engine for global scale."
