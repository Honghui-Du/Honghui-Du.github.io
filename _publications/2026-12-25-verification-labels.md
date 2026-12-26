---
title: Allocating Physical Verification Labels for Objective-Targeted Generative Design
collection: publications
layout: preprint
permalink: /publication/verification-labels/
detail_page: true
date: '2026-12-25'
publication_year: 2026
ssrn_id: '7867758'
paper_url: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7867758
pdf: /publication/verification-labels/verification-labels.pdf
bibtex_url: /files/citations/verification-labels.bib
author_list:
- Honghui Du
- Binyao Guo
- Jingjing Li
- Yihan Li
description: When only 5% of the designs that pass a coarse screen can be rechecked, which training labels matter most for acoustic isolation and beam sizing?
keywords:
- Conditional diffusion
- inverse design
- multifidelity verification
- training data selection
- constrained optimization
abstract: >-
  Sparse physical checks can admit infeasible designs to a generator’s training set. Which labels should a limited verification budget target? In acoustic isolation and moving-load beam sizing, prioritizing the objective range corrects more errors there and fewer overall than prioritizing the feasibility threshold. Checking 5% of coarse passes this way raises the chance of finding a feasible design in range among 16 proposals by 3.99 and 5.21 percentage points at the respective principal targets. In a separate factorial study, uniform-weight cleaning contributes more than incremental reweighting in the beam, with the ordering uncertain in acoustics. At the principal acoustic target, verifying 5% of update rows raises conditioned success from 60.24% to 74.31% at 16 proposals. In an exploratory comparison with conditioning and budgets matched, target priority exceeds threshold priority by 6.94 points in acoustics at that pool size. Its 6.42-point advantage for one beam proposal falls to zero at 16, when all observed pools succeed. Label value depends on where errors occur and how often the generator meets the target within the proposal budget.
comments: false
share: false
---

## Where should verification effort go?

In both benchmarks, checking designs near the target objective corrected fewer errors overall but more errors in the range the generator needed to reach. With a 5% verification budget and 16 proposals, this strategy improved success over checking near the feasibility threshold by 3.99 percentage points for acoustic isolation and 5.21 points for beam sizing. The gains varied with the target and the number of proposals.

[Companion study on screening generated designs at inference time](/publication/sparse-physical-verification/)
