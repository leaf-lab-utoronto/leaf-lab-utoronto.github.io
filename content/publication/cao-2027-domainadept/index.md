---
title: 'Demystifying Cross-Domain Policy Adaptation with World Models'
authors:
- Chenyang Cao
- Yifan Ruan
- Ali Pesaranghader
- Igor Gilitschenski
- Nicholas Rhinehart
tags: ["reinforcement learning", "machine learning", "robotics", "model-based control", "manipulation"]
date: '2027-04-26'
acceptance_date: '2026-12-17'
acceptance_date_source: https://openreview.net/forum?id=vs7XUUjf4i
venue_date: '2027-04-26'
venue_date_source: https://iclr.cc/Conferences/2027/Dates
publishDate: '2026-12-17'
publication_types:
- 'paper-conference'
publication: '*International Conference on Learning Representations*'
publication_short: '**ICLR**'
links:
- name: OpenReview
  url: https://openreview.net/forum?id=vs7XUUjf4i
url_pdf: https://openreview.net/pdf?id=vs7XUUjf4i
abstract: >-
  Cross-domain policy adaptation seeks to reuse source-domain knowledge under dynamics
  shifts with limited target-domain interaction. Model-based methods address this
  problem by adapting source-pretrained world models, but their apparent
  sample-efficiency advantage may partly arise from value transfer: model-based methods
  often retain source-trained value functions, while model-free baselines learn critics
  from scratch. When we give model-free baselines the same source-trained critic, they
  initially adapt faster than their Dyna-style counterparts. Further analysis identifies
  that dynamics ensembles and prior-guided data collection jointly improve Dyna-style
  adaptation, allowing it to outperform the model-free baseline on average. Guided by
  these findings, we propose DomainADEPT, which improves model-based planning both with
  a dynamics ensemble to improve its accuracy and with "tethered" proposal policy
  fine-tuning to limit policy drift during data collection. Across four contact-rich
  manipulation tasks and one locomotion task, DomainADEPT achieves the highest average
  final performance among the evaluated methods under matched target-domain interaction
  budgets, improving average success by 25 percentage points over the strongest
  baseline. In sim-to-real experiments on two manipulation tasks, DomainADEPT reaches
  90–100% success after 50 real-world episodes, compared with 50–65% for SimDist.
featured: false
draft: false
---
