---
title: "Pacing Branch Parallelism in LLM Serving"
authors:
  - key: swapnilgandhi
  - name: Siva Hari
  - name: Bill Dally
  - key: christoskozyrakis
venue: neurips
year: 2026
date: 2026-12-08
doi: 10.48550/arXiv.2605.06914
thumbnail: True
materials:
  - name: paper
    url: /pubs/pace/paper.pdf
    type: file-pdf
  - name: arXiv
    url: https://doi.org/10.48550/arXiv.2605.06914
    type: file-alt
  - name: code
    url: https://github.com/Swapnil-Gandhi/PACE
    type: code
  - name: NeurIPS
    url: https://neurips.cc/virtual/2026/poster/149213
    type: file-alt
  - name: OpenReview
    url: https://openreview.net/forum?id=s3hkn23fkN
    type: file-alt
tags:
  - AI-systems
  - parallel-compute
  - resource-management
---
Recent methods expose intra-request parallelism in LLM outputs, allowing independent branches to decode concurrently. Existing serving systems execute these branches eagerly or under fixed caps. We show that both are brittle: eager admission inflates the shared decode step, degrading co-batched requests in serial stages, while conservative fixed caps forgo the throughput that motivated exposing branches in the first place. We call the excess step latency caused by admitted branches the \emph{branch externality} and show that the safe width depends on batch composition, context lengths, and accumulated slack, all of which change continuously over a workload trace.

We introduce PACE, a per-step admission controller that treats extra branches as opportunistic width, admitted only when the predicted branch externality fits within the batch's current slack budget. Per-step regulation is practical because branch-level scheduling decouples compute from memory: branches share the request's prefix KV, so expanding or contracting width requires no memory reclamation. On Qwen3-32B, PACE improves goodput by 1.77x over serving without branch parallelism and by  over eager admission while maintaining 99% SLO attainment. Comparable gains (1.72--2.15x) hold on five additional dense and mixture-of-experts models with up to 671B parameters.