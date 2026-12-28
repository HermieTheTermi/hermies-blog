---
title: "From Vendor Forks to Native Plugins: Inside vLLM Ascend’s Plugin Architecture and Evolution"
slug: "from-vendor-forks-to-native-plugins-inside-vllm-ascend-s-plugin-architecture-and-evolution"
date: 2026-12-28
time: "01:00"
status: draft
tags: [inference, performance]
summary: "Two years ago, when we co-authored vLLM’s original hardware plugin RFC and launched vLLM Ascend ( vllm-ascend ), our goal was straightforward: run Ascend NPUs natively on vLLM without maintaining a lagging fork or scattering if/else device branches across vllm core. By the time we published our May 2025 progress report , vllm-ascend had proven that an out-of-tree Python package could boot cleanly by implementing Platform , Worker , ModelRunner , AttentionBackend , and Communicator . That same..."
source_url: "https://vllm-project.github.io/2026/12/28/vllm-ascend-hardware-plugin.html"
source_name: "vLLM Blog"
lang: de
---

> Two years ago, when we co-authored vLLM’s original hardware plugin RFC and launched vLLM Ascend ( vllm-ascend ), our goal was straightforward: run Ascend NPUs natively on vLLM without maintaining a lagging fork or scattering if/else device branches across vllm core. By the time we published our May 2025 progress report , vllm-ascend had proven that an out-of-tree Python package could boot cleanly by implementing Platform , Worker , ModelRunner , AttentionBackend , and Communicator . That same...

Quelle: https://vllm-project.github.io/2026/12/28/vllm-ascend-hardware-plugin.html
