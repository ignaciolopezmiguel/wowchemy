---
title: Paper accepted at NeurIPS 2026
subtitle: "ORCAID: Oblique Rule-Based Continuous-Action Interpretation for Deep RL Policies"

# Summary for listings and search engines
summary: "ORCAID: Oblique Rule-Based Continuous-Action Interpretation for Deep RL Policies"

# Link this post with a project
projects: []

# Date published
date: '2026-12-04T00:00:00Z'

# Date updated
date: '2026-12-04T00:00:00Z'

# Is this an unpublished draft?
draft: false

# Show this page in the Featured widget?
featured: false

# Featured image
# Place an image named `featured.jpg/png` in this page's folder and customize its options here.
image:
  focal_point: ''
  placement: 2
  preview_only: false

authors:
  - admin

tags:
  - Academic
---

Our paper "ORCAID: Oblique Rule-Based Continuous-Action Interpretation for Deep RL Policies" has been accepted at the <a href="https://neurips.cc/virtual/2026/poster/148887" target="_blank" rel="noopener">Conference on Neural Information Processing Systems (NeurIPS 2026)</a>. See you in Paris! Come and see our poster at Poster Session 5 on December 11.

## Abstract

Explainability remains a key issue in reinforcement learning (RL). Distilling an interpretable policy from an agent trained in a complex environment is particularly challenging when the action space is continuous. We introduce ORCAID, a novel method for extracting interpretable rule-based policies from RL agents operating in mixed continuous-discrete environments with continuous action spaces. Our main contribution is an efficient oblique decision tree training algorithm that partitions the state space by hyperplanes and fits local linear models. The key idea lies in a three-stage split search: efficient random initialization, local refinement, and backward elimination. Finally, adjacent leaves are merged to yield a concise set of interpretable rules describing a given deep RL policy. We evaluate ORCAID across multiple RL environments, demonstrating that the extracted rule-based policies maintain strong performance with a low number of parameters and can even be used to improve the performance of the original deep RL policy.

![ORCAID poster at NeurIPS 2026](poster.png)
