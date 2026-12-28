title: Google Adds Guardrails to Stop Gemini Models From Being Used to Weaken Cryptography
dek: The policy change starts with the Gemini Carbon and Neon models and follows talks with defenders and the U.S. government.
date: 2026-12-27
category: AI
company: Google
source: TechCrunch|https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/
---
Google said it is adding safeguards to its latest Gemini models to prevent them from being used to undermine widely used cryptography, TechCrunch reported on December 27. The company announced the step on its DeepMind blog.

## What is changing

Google is updating its generative AI policy to prohibit using its models to reduce the security of widely used cryptography. The model changes begin with Gemini Carbon and Neon, which are being updated so they cannot be used to:

- break widely used cryptographic schemes;
- weaken the hardness assumptions that underpin cryptography; or
- reduce the gap between computational complexity classes in ways that affect cryptography.

Google said the changes followed "extensive discussions with defenders and engagement with the U.S. government."

## Limited scope, possible false positives

Google says the restrictions should affect only a limited number of very specific requests. Developers should still be able to port code to post-quantum cryptography and to secure software using cryptographic libraries. The company acknowledged that some users may see unnecessary refusals and said it will keep refining the safeguards to reduce false positives.

## Context

According to TechCrunch, the move comes after a month of heightened attention on cryptographic risk. The National Security Agency and other government organizations issued a statement earlier in December saying evolving threats require technology companies to work with the government to upgrade digital infrastructure and cybersecurity. Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI and Oracle then issued a joint statement saying they are working to speed the transition to post-quantum cryptography.

TechCrunch also noted that research from Anthropic and OpenAI described weaknesses in some of the cryptography that protects the internet, though both said the weaknesses are not an immediate threat to the public. Concern over the issue contributed to a sharp selloff in bitcoin and other cryptocurrencies, the outlet reported.

TechCrunch said some social media commenters have likened Google's step to Anthropic's recently announced restrictions on how Claude can be used for AI research, which drew criticism.
