---
title: "Announcing vLLM-GR: Efficient Inference for Generative Recommendation"
slug: "announcing-vllm-gr-efficient-inference-for-generative-recommendation"
date: 2026-11-23
time: "17:00"
status: draft
tags: [inference, performance]
summary: "About Today we’re introducing vLLM-GR , an open-source inference and serving framework built on vLLM for generative recommendation models. Consider a video feed. Given a viewer’s history, a model such as OneRec can generate a semantic ID (SID) for a video the viewer might watch next. To assemble a feed, the application needs a set of candidates. vLLM-GR extends vLLM’s model execution and paged key-value (KV) cache with beam search that explores multiple candidate IDs in one request. The overv..."
source_url: "https://vllm-project.github.io/2026/11/23/vllm-gr-announcement.html"
source_name: "vLLM Blog"
lang: de
---

> About Today we’re introducing vLLM-GR , an open-source inference and serving framework built on vLLM for generative recommendation models. Consider a video feed. Given a viewer’s history, a model such as OneRec can generate a semantic ID (SID) for a video the viewer might watch next. To assemble a feed, the application needs a set of candidates. vLLM-GR extends vLLM’s model execution and paged key-value (KV) cache with beam search that explores multiple candidate IDs in one request. The overv...

Quelle: https://vllm-project.github.io/2026/11/23/vllm-gr-announcement.html
