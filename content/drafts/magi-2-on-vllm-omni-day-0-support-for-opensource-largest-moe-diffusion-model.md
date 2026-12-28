---
title: "MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model"
slug: "magi-2-on-vllm-omni-day-0-support-for-opensource-largest-moe-diffusion-model"
date: 2026-12-29
time: "01:00"
status: draft
tags: [inference, performance]
summary: "vLLM-Omni now supports Sand.ai’s MAGI-2, a 482B-parameter diffusion transformer that generates video and stereo audio together. We ran the same ten-second café prompt on eight B300s with four different configurations of the routed experts. Switching FlashInfer’s routed experts from BF16 to NVFP4 cut peak GPU memory by 84.01 GiB . Generation time barely moved, from 113.36 to 111.58 seconds. We timed each configuration once, so we wouldn’t count on a repeatable 1.78-second speedup. Compare with..."
source_url: "https://vllm-project.github.io/2026/12/29/magi2-day0.html"
source_name: "vLLM Blog"
lang: de
---

> vLLM-Omni now supports Sand.ai’s MAGI-2, a 482B-parameter diffusion transformer that generates video and stereo audio together. We ran the same ten-second café prompt on eight B300s with four different configurations of the routed experts. Switching FlashInfer’s routed experts from BF16 to NVFP4 cut peak GPU memory by 84.01 GiB . Generation time barely moved, from 113.36 to 111.58 seconds. We timed each configuration once, so we wouldn’t count on a repeatable 1.78-second speedup. Compare with...

Quelle: https://vllm-project.github.io/2026/12/29/magi2-day0.html
