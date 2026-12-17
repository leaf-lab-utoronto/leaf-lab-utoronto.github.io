---
title: 'World-Model Policy Arbiter for Goal-Conditioned Reinforcement Learning'
authors:
- "Junwei Quan"
- "Evgenii Opryshko"
- "nicholas-rhinehart"
- "Igor Gilitschenski"
tags: ["reinforcement learning", "machine learning", "model-based control", "robotics"]
date: '2027-04-26'
acceptance_date: '2026-12-17'
acceptance_date_source: https://openreview.net/forum?id=0wxVjYBjTs
venue_date: '2027-04-26'
venue_date_source: https://iclr.cc/Conferences/2027/Dates
publishDate: '2026-10-07'
arxiv_date: '2026-10-07T21:41:33Z'
arxiv_date_source: https://arxiv.org/abs/2610.10932
publication_types:
- 'paper-conference'
publication: '*International Conference on Learning Representations*'
publication_short: '**ICLR**'
links:
- name: OpenReview
  url: https://openreview.net/forum?id=0wxVjYBjTs
url_pdf: https://arxiv.org/pdf/2610.10932
url_doi: https://doi.org/10.48550/arXiv.2610.10932
url_project: https://junwei0102.github.io/wmpa-webpage/
url_code: https://github.com/junwei0102/World-Model-Policy-Arbiter
abstract: >-
  Offline goal-conditioned reinforcement learning (GCRL) has produced a diverse set of
  goal-reaching algorithms, yet no single algorithm performs best across environments,
  goals, and even different phases of the same task. Rather than deploying only the
  best-performing policy, we ask whether a set of frozen goal-conditioned policies can
  be used collectively as a portfolio, deciding at every state which policy should act.
  Choosing a policy at each state is not straightforward. The policies' own value
  functions cannot be compared directly: they may use different scales, and some
  policies have no value function. We need to judge each policy by the states it is
  likely to reach, even though we can execute only one policy at a time. We also need to
  avoid switching so often that control becomes unstable. To address these challenges,
  we introduce World-Model Policy Arbiter (WMPA), a test-time framework that, given a
  set of frozen policies as input, rolls out each frozen policy in a learned state-space
  world model, evaluates the imagined futures with a shared goal-conditioned value
  function, and executes the highest-scoring policy for a short commitment interval
  before the next round of arbitration (policy selection). WMPA assumes access to a bank
  of frozen goal-conditioned policies and requires neither policy retraining nor
  privileged task-specific knowledge. Under the official OGBench evaluation protocol on
  18 state-based datasets spanning maze navigation as well as cube, scene, and puzzle
  manipulation, WMPA improves the macro-average success rate from the 44% achieved by
  the best policy selected per dataset to 58%, with statistically significant gains on
  12 datasets. These gains include +33 percentage points on cube-double-play and +36
  percentage points on scene-play.
summary: "WMPA selects among frozen goal-conditioned policies by simulating their futures in a learned world model and scoring them with a shared value function, without retraining the policies."
result_media:
  src: result-candidates/wmpa-snippet.mp4
  type: video
  poster: result-candidates/wmpa-poster.jpg
  alt: Animated figure sequence showing world-model policy arbitration and cube stacking
featured: false
draft: false
---

## Summary

WMPA selects among frozen goal-conditioned policies by simulating their futures in a learned world model and scoring them with a shared value function, without retraining the policies.
