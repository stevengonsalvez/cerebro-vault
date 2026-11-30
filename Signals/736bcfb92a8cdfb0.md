---
title: "Looped Models are Fast Multi-Token Predictors"
category: coding-agents-llm
tags: [ai/llm-mechanics, cerebro/signal]
topic_tags: [ai/llm-mechanics]
source_tags: []
entity_tags: []
artifact_tags: [cerebro/signal]
workflow_tags: []
source: hackernews
url: https://arxiv.org/abs/2611.33896
score: 0.70
reason: "Looped models for multi-token prediction; direct LLM decoding mechanics."
captured: 2026-11-30T07:01:30.157857+00:00
rating:
---
# Looped Models are Fast Multi-Token Predictors

> Looped models for multi-token prediction; direct LLM decoding mechanics.

Computer Science > Machine Learning
  [Submitted on 25 Nov 2026]
    Title:Looped Models are Fast Multi-Token Predictors
View PDF HTML (experimental)
            Abstract:Looped language models can adapt computation for predicting a token without a proportional rescaling in unique model parameters by adjusting the number of loops. This property has been used for self-speculative decoding, taking shallow loops as fast drafters and deep loops as verifiers, which is effective since drafting still uses full parameters. In this paper, we show that shallow loops can be also predictive of several fut

## Community take
Commenters want real-world numbers: they suspect the headline 7.5x speedup holds only in one narrow case while most workloads gain about 1.1x, though they like the self-contained shallow-loop speculative decoding idea.


[Open ↗](https://arxiv.org/abs/2611.33896)
