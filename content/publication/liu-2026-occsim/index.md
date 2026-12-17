---
# Documentation: https://docs.hugoblox.com/managing-content/

title: 'OccSim: Multi-kilometer Driving Simulation with Long-horizon Occupancy World Models'
authors:
- Tianran Liu
- Shengwen Zhao
- Mozhgan Pourkeshavarz
- Weican Li
- Nicholas Rhinehart
tags: ["autonomous driving", "computer vision", "forecasting", "generative models", "machine learning", "robotics"]
date: '2027-04-26'
acceptance_date: '2026-12-17'
acceptance_date_source: https://openreview.net/forum?id=3xacAhxAf0
venue_date: '2027-04-26'
venue_date_source: https://iclr.cc/Conferences/2027/Dates
lastmod: 2026-12-17
publishDate: '2026-03-30'
url_pdf: https://arxiv.org/pdf/2603.28887
url_doi: https://doi.org/10.48550/arXiv.2603.28887
url_project: https://orbis36.github.io/OccSim/
publication: '*International Conference on Learning Representations*'
publication_short: '**ICLR**'
links:
- name: OpenReview
  url: https://openreview.net/forum?id=3xacAhxAf0
arxiv_date: '2026-03-30T18:13:51Z'
arxiv_date_source: https://arxiv.org/abs/2603.28887
publication_types:
- 'paper-conference'

abstract: >-
  Data-driven driving simulation relies on pre-recorded logs or spatial priors such as
  HD maps, so the environments it can produce are capped by the scale of existing
  annotated datasets. To break this bottleneck, we present OccSim, the first 3D
  occupancy world model driven simulator that requires neither HD maps nor log-derived
  layouts. OccSim obviates the requirement for long continuous logs or HD maps; it is
  conditioned only on a single initial frame and a sequence of future ego-actions. It
  can stably generate over 3000 continuous frames, an 80x improvement in stable
  generation length over previous SoTA occupancy world models, and fuses them into maps
  spanning over 9 kilometers. Further qualitative stress tests show that it can roll out
  beyond 110K frames. OccSim couples W-DiT, a static occupancy world model that builds
  rigid transformations into its architecture for ultra-long-horizon rollout, with a
  Layout Generator that populates the synthesized topology with reactive agents. With
  these designs, OccSim can synthesize massive, diverse simulation streams. Extensive
  experiments demonstrate its downstream utility: data collected directly from OccSim
  can pre-train 4D semantic occupancy forecasting models to achieve up to 67% zero-shot
  performance on unseen data, outperforming previous asset-based simulator by 11%. When
  the collected data is scaled up to 5x its original size, zero-shot performance
  increases to 74%.
categories: []
subtitle: ''
summary: ''
featured: false
draft: false
result_media:
  src: result-candidates/occsim-snippet.mp4
  type: video
  alt: OccSim occupancy world model simulation result animation

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ''
  focal_point: ''
  preview_only: false

# Projects (optional).
#   Associate this post with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects = ["internal-project"]` references `content/project/deep-learning/index.md`.
#   Otherwise, set `projects = []`.
projects: []
paper_versions:
- retrieved_at: '2026-05-22T01:04:48+00:00'
  source: 'openalex'
  url: 'https://openalex.org/W7146954426'
  updated: '2026-04-02T13:53:19.096889'
  title: 'OccSim: Multi-kilometer Simulation with Long-horizon Occupancy World Models'
---
