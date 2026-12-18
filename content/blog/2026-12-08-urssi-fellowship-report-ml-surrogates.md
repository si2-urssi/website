---
title: "2026 URSSI Fellowship Report: Reliability Checks for Machine-Learning Surrogates"
date: 2026-12-08
author: "Isaac Malsky"
---

# 2026 URSSI Fellowship Report: Reliability Checks for Machine-Learning Surrogates

Machine-learning surrogate models are now common across a variety of domains in science. A surrogate model is a machine-learning framework that approximates the input-to-output mapping of a classical, deterministic solver. By training on examples from that solver, it can reproduce the solver's behavior at a fraction of the computational cost, while asymptoting toward the solver's accuracy. However, surrogate models can fail in catastrophic, and often silent, ways. As the field progresses, the systems required to build trust in surrogate models and ensure their validity, robustness, and accuracy have not kept up.

To help address the problem of building automated and robust checks of surrogate models, I built [vibe-check](https://github.com/imalsky/vibe-check). The goal of this project is to give scientists a standard, practical way to test their surrogate models for these silent failure modes before the models are trusted inside a larger scientific software system. You hand it a predict function and your data splits, numpy in and numpy out. You get back a report that someone who did not train the model can actually read.

As part of my URSSI fellowship, I released version 0.1.1 of [vibe-check](https://github.com/imalsky/vibe-check) (`pip install vibe-check-ml`, [doi:10.5281/zenodo.24697057](https://doi.org/10.5281/zenodo.24697057)). I'm working towards a JOSS submission, to share with the community. I've used this informally within the astronomy community. Specifically, for a radiative transfer emulator that a collaborator is creating to speed up simulations of the atmosphere of Uranus.

When a user runs vibe-check, the program delivers a suite of checks on the model that range from data leakage to normalization problems. The goal of this is to check as many common pitfalls that a user may not catch on their own. [Kapoor and Narayanan (2023)](https://arxiv.org/abs/2207.07048) found many cases of published models missing these common problems. For example, 294 papers across 17 fields had data leakage.

Currently, version 0.1.1 has the following checks: normalization leakage, split overlap, coverage, drift, pointwise error, field error, error by input, calibration, physical constraints, determinism, export round trip, and speed. In future iterations, after the end of the URSSI fellowship, I plan on expanding the set of checks based on user feedback. This will also be an iterative process, as different users show what features are most/least helpful.

![Percent error of the worst Darcy flow test sample](/img/vibe-check-darcy-error.png)
*Percent error of the worst test sample in the 2-D Darcy flow example, from vibe-check's field-error check.*

One example of a feature in this release is testing timesteps related to an emulator for the Robertson benchmark. This is one of the most common stiff chemical systems (Robertson 1966; [Ji et al. 2021](https://arxiv.org/abs/2011.04520)). Clear guidelines for how best to create a surrogate for this model serve as a community benchmark, much like the system itself. In this suite, vibe-check shows the longest timesteps have about twice the error. It also flagged 1,401 near-duplicate rows across splits.

One thing that was the most difficult about this process was trying to determine what suite would be specific enough to be helpful, but not so specific that no user would ever use it. I come from an astronomy background, so this required researching how other academics might be interested in this tool.

Next, I plan to work on the JOSS paper, more examples, visualizations, and outreach. Please try it on your surrogate and open GitHub issues.

Thanks to the URSSI team, especially Kyle Niemeyer and Nic Weber!

This work was supported by the US Research Software Sustainability Institute (URSSI) via grant G-2022-19347 from the Sloan Foundation.
