---
title: "Published in Remote Sensing: BirdsEye"
date: 2026-12-08
permalink: /posts/2026/12/birdseye-remote-sensing/
tags:
  - papers
  - birdseye
  - agriculture
---

**BirdsEye**, our human-in-the-loop geospatial annotation system for field-deployed UAVs, has been accepted and published in MDPI [*Remote Sensing*](https://www.mdpi.com/2072-4292/18/24/4243) (open access, doi:[10.3390/rs18244243](https://doi.org/10.3390/rs18244243)). The preprint is also [on arXiv](https://arxiv.org/abs/2609.28767).

Manual image annotation cannot keep up with the imagery a UAV collects. BirdsEye moves the expert into the field instead: an operator records target locations with RTK positioning, and calibrated projective geometry propagates each one into every frame where the target is visible. The paper also derives how camera-pose uncertainty maps to pixel uncertainty, and inverts that mapping into a tool for budgeting sensor noise when designing a platform.

In a case study across three agricultural sites, two field workers produced 12,524 annotated frames carrying 55,600 labels in about 12 labor-hours, a 3.3× reduction over manual labeling. Detectors trained on that imagery recovered 56–89% of surveyed targets at a geographically distinct farm.

Details, figures, and the full citation are on the [publication page](/publication/2026-09-24-birdseye). Joint work with Adam Korycki, Nikolaas Bender, Luca Altaffer, Nick Kuipers, Colleen Josephson, and Steve McGuire.
