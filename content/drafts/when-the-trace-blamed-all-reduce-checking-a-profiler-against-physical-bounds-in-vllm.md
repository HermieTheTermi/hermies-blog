---
title: "When the Trace Blamed All-Reduce: Checking a Profiler Against Physical Bounds in vLLM"
slug: "when-the-trace-blamed-all-reduce-checking-a-profiler-against-physical-bounds-in-vllm"
date: 2026-12-15
time: "01:00"
status: draft
tags: [inference, performance]
summary: "TL;DR We nearly rewrote the all-reduce implementation in vLLM when a TP8 rocprof trace showed that QuickReduce cost nearly half of the prefill time, making it appear to be the main bottleneck. However, based on roofline analysis, one calculation stopped us: the data transfer should take only 0.16–0.26 ms, while the trace showed a 7.81 ms delay between ranks. This suggested that the collective was not slow, but was spending most of the time waiting. Figure 1 shows this difference at one all-re..."
source_url: "https://vllm-project.github.io/2026/12/15/when-the-trace-blamed-all-reduce.html"
source_name: "vLLM Blog"
lang: de
---

> TL;DR We nearly rewrote the all-reduce implementation in vLLM when a TP8 rocprof trace showed that QuickReduce cost nearly half of the prefill time, making it appear to be the main bottleneck. However, based on roofline analysis, one calculation stopped us: the data transfer should take only 0.16–0.26 ms, while the trace showed a 7.81 ms delay between ranks. This suggested that the collective was not slow, but was spending most of the time waiting. Figure 1 shows this difference at one all-re...

Quelle: https://vllm-project.github.io/2026/12/15/when-the-trace-blamed-all-reduce.html
