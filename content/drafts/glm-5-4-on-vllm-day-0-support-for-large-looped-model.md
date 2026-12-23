---
title: "GLM-5.4 on vLLM: Day-0 Support for Large Looped Model"
slug: "glm-5-4-on-vllm-day-0-support-for-large-looped-model"
date: 2026-12-23
time: "01:00"
status: draft
tags: [inference, performance]
summary: "vLLM supports GLM-5.4, Z.ai’s new multimodal MoE: 754B total parameters, about 32B active, and a 1M-token context. GLM-5.4 runs the 28 layers in the middle of its decoder twice, so each token goes through 106 layers of compute while the checkpoint stores 78. On GB300, vLLM serves the MXFP8 checkpoint at a P90 of 465 tokens/s per user for a single agentic session. At high concurrency it reaches 65K tokens/s per GPU on SemiAnalysis’s AgentX workload. TL;DR 754B total, ~32B active, 1M context. A..."
source_url: "https://vllm-project.github.io/2026/12/23/glm54-day0.html"
source_name: "vLLM Blog"
lang: de
---

> vLLM supports GLM-5.4, Z.ai’s new multimodal MoE: 754B total parameters, about 32B active, and a 1M-token context. GLM-5.4 runs the 28 layers in the middle of its decoder twice, so each token goes through 106 layers of compute while the checkpoint stores 78. On GB300, vLLM serves the MXFP8 checkpoint at a P90 of 465 tokens/s per user for a single agentic session. At high concurrency it reaches 65K tokens/s per GPU on SemiAnalysis’s AgentX workload. TL;DR 754B total, ~32B active, 1M context. A...

Quelle: https://vllm-project.github.io/2026/12/23/glm54-day0.html
