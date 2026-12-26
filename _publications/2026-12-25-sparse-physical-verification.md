---
title: Sparse Physical Verification Can Reverse Diffusion Inference-Time Scaling
collection: publications
layout: preprint
permalink: /publication/sparse-physical-verification/
detail_page: true
date: '2026-12-25'
publication_year: 2026
ssrn_id: '7867358'
paper_url: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7867358
pdf: /publication/sparse-physical-verification/sparse-physical-verification.pdf
bibtex_url: /files/citations/sparse-physical-verification.bib
author_list:
- Honghui Du
- Binyao Guo
- Jingjing Li
- Yihan Li
description: In an acoustic isolation model, generating more candidates increased the chance of finding a feasible design but reduced the chance of selecting one.
keywords:
- Diffusion Models
- Inverse Design
- Inference-Time Search
- Semi-Infinite Constraints
- Acoustic Transmission
abstract: >-
  Generating more candidates can make a feasible design easier to find and less likely to be delivered. We study this effect in acoustic isolation, where the aim is to use less absorbing material while limiting sound transmission throughout a frequency band. Checking only a few frequencies can miss violations between samples, allowing a thinner infeasible design to win. In a model with one resonant cavity, increasing the diffusion pool from one to 128 candidates under nine-frequency screening raises feasible coverage from 88.3% to 100% while lowering feasible delivery from 88.3% to 59.4%. Scrambled Sobol proposals exhibit a different scaling trajectory under the same selection rule. Experiments with sharper resonances show how proposal distributions and verification resolution jointly shape the allocation of queries between screening and rechecking.
comments: false
share: false
---

## What changes as the pool grows?

The screen checks nine frequencies and selects the thinnest design that passes. A narrow resonance can fall between those frequencies. With 128 candidates, every observed pool contained a feasible design, yet the selected design met the full constraint in only 59.4% of trials. These figures describe the single-cavity experiment. Changing the proposal distribution changes the trend.

[Companion study on allocating verification checks during training](/publication/verification-labels/)
