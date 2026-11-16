---
title: "Submitted to ACM SenSys 2027: Thimble"
date: 2026-11-11
permalink: /posts/2026/11/thimble-sensys27/
tags:
  - papers
  - thimble
  - intermittent-computing
---

**Thimble**, our energy storage system for batteryless, intermittent sensor nodes, is submitted to ACM SenSys 2027 and the preprint is now [on arXiv](https://arxiv.org/abs/2611.15681).

Intermittent nodes buffer harvested energy in capacitors, and the right capacitor depends on the task: big ones power big tasks but leak, small ones leak little but brown out. Earlier work fixed the task-to-capacitor map at compile time for a predetermined workload. Thimble instead models a node's data-dependent workload as a Markov chain over tasks, picks the capacitor bank at design time, and remaps tasks to capacitors at run time.

In SPICE simulation on recorded harvesting traces, Thimble matches the simulation-ranked baseline (LEACS) to within 0.3–4% when deployment resembles training. On a starved source, where the baseline's static plan stalls, Thimble delivers 22–29% higher throughput.

Details, figures, and the full citation are on the [publication page](/publication/2026-11-11-thimble). Joint work with John Madden (equal contribution), Alec Levy, Steve McGuire, and Colleen Josephson.
