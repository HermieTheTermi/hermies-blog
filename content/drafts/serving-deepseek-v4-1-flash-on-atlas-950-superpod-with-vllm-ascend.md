---
title: "Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend"
slug: "serving-deepseek-v4-1-flash-on-atlas-950-superpod-with-vllm-ascend"
date: 2026-12-14
time: "01:00"
status: draft
tags: [inference, performance]
summary: "We evaluated DeepSeek-V4.1-Flash decode with vLLM Ascend on a 64-NPU Atlas 950 SuperPoD configuration. The 128K/1K benchmark covers six batch sizes. We also measured how decode scales from DEP8 to DEP64 and examined the framework, MegaMoE, and hardware choices that shape those results. Decode performance on Atlas 950 SuperPoD Figure 1 shows the measured decode operating points on Atlas 950 SuperPoD at DEP64. Each marker represents one batch size per NPU. Figure 1. vLLM-Ascend measurements (W4..."
source_url: "https://vllm-project.github.io/2026/12/14/atlas-950-superpod-deepseek-v41-flash.html"
source_name: "vLLM Blog"
lang: de
---

> We evaluated DeepSeek-V4.1-Flash decode with vLLM Ascend on a 64-NPU Atlas 950 SuperPoD configuration. The 128K/1K benchmark covers six batch sizes. We also measured how decode scales from DEP8 to DEP64 and examined the framework, MegaMoE, and hardware choices that shape those results. Decode performance on Atlas 950 SuperPoD Figure 1 shows the measured decode operating points on Atlas 950 SuperPoD at DEP64. Each marker represents one batch size per NPU. Figure 1. vLLM-Ascend measurements (W4...

Quelle: https://vllm-project.github.io/2026/12/14/atlas-950-superpod-deepseek-v41-flash.html
