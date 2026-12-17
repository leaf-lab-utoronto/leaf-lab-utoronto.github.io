---
# Documentation: https://docs.hugoblox.com/managing-content/

title: 'AutoWorld: Learning Multi-Agent Traffic Simulation with Self-Supervised World Models'
authors:
- Mozhgan Pourkeshavarz
- Tianran Liu
- Nicholas Rhinehart
tags: ["autonomous driving", "computer vision", "forecasting", "machine learning", "robotics", "generative models"]
date: '2027-04-26'
acceptance_date: '2026-12-17'
acceptance_date_source: https://openreview.net/forum?id=yUy3ObMwyf
venue_date: '2027-04-26'
venue_date_source: https://iclr.cc/Conferences/2027/Dates
lastmod: 2026-12-17
publishDate: '2026-03-30'
url_pdf: https://arxiv.org/pdf/2603.28963
url_doi: https://doi.org/10.48550/arXiv.2603.28963
url_project: https://mpourkeshavarz.github.io/AutoWorld/
publication: '*International Conference on Learning Representations*'
publication_short: '**ICLR**'
links:
- name: OpenReview
  url: https://openreview.net/forum?id=yUy3ObMwyf
arxiv_date: '2026-03-30T20:10:21Z'
arxiv_date_source: https://arxiv.org/abs/2603.28963
publication_types:
- 'paper-conference'

abstract: >-
  Simulation with realistic traffic agents is essential for validating autonomous
  driving systems. Existing data-driven simulators learn agent behavior from
  higher-level abstractions such as 3D bounding boxes and polylines, inferred by
  upstream perception pipelines. These lossy abstractions discard sensory context that
  directly shapes agent behavior, limiting the distributional realism that simulation
  aims to reproduce. To address this limitation, we propose AutoWorld, a traffic
  simulation framework that grounds agent behavior in raw sensor observations through a
  self-supervised world model trained on LiDAR occupancy data. Given world model
  samples, AutoWorld constructs a coarse-to-fine predictive scene context as input to a
  multi-agent motion generation model. Furthermore, we designed a motion-aware latent
  supervision objective that enriches AutoWorld's latent representation of scene
  dynamics. To promote sample diversity, AutoWorld uses a cascaded Determinantal Point
  Process framework to guide the sampling processes of both the world model and the
  motion model. Experiments on nuPlan and Waymo demonstrate that AutoWorld improves
  generation realism, with larger gains in partially observed scenarios where trajectory
  abstractions are most limited. AutoWorld also generates physically plausible behavior
  under planner-controlled ego behavior and supports controllable, diverse
  safety-critical scenario generation.
categories: []
subtitle: ''
summary: ''
featured: false
draft: false
result_media:
  src: result-candidates/autoworld-snippet.mp4
  type: video
  alt: AutoWorld multi-agent traffic simulation result animation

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
  url: 'https://openalex.org/W7147413225'
  updated: '2026-04-02T13:53:19.096889'
  title: 'AutoWorld: Scaling Multi-Agent Traffic Simulation with Self-Supervised World Models'
---
