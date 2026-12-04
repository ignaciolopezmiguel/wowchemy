---
title: "ORCAID: Oblique Rule-Based Continuous-Action Interpretation for Deep RL Policies"
publication_types:
  - "1"
authors:
  - admin
  - Ezio Bartocci
  - Thomas Eiter
  - Martin Tappler
doi: 10.48550/arXiv.2607.07235
publication: In the 40th Annual Conference on Neural Information Processing Systems (NeurIPS)
publication_short: In *NeurIPS'26*
url_pdf: https://openreview.net/forum?id=uSYUHzQCCR
url_poster: uploads/orcaid_neurips2026_poster.pdf
abstract: >-
  Explainability remains a key issue in reinforcement learning (RL). Distilling an interpretable policy 
  from an agent trained in a complex environment is particularly challenging when the action space is continuous. 
  We introduce ORCAID, a novel method for extracting interpretable rule-based policies from RL agents operating 
  in mixed continuous-discrete environments with continuous action spaces. Our main contribution is an efficient 
  oblique decision tree training algorithm that partitions the state space by hyperplanes and fits local linear models. 
  The key idea lies in a three-stage split search: efficient random initialization, local refinement, and backward elimination. 
  Finally, adjacent leaves are merged to yield a concise set of interpretable rules describing a given deep RL policy. We evaluate 
  ORCAID across multiple RL environments, demonstrating that the extracted rule-based policies maintain strong performance with 
  a low number of parameters and can even be used to improve the performance of the original deep RL policy.

draft: false
featured: false
image:
  caption: ORCAID poster at NeurIPS 2026
  focal_point: Smart
  preview_only: false
date: 2026-07-09T08:24:40.295Z
---
