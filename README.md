[English](README.md) | [简体中文](README.zh-CN.md)

# Small-Sample A/B Testing Allocation and Inference System

This project addresses online experiments with limited traffic, noisy early effects, and adaptive allocation. The proposed system separates model-guided allocation from an independent randomized validation stream so that traffic can be used efficiently without giving up a simpler reference sample for treatment-control inference.

Chinese invention patent application **202511997982.0** was published on April 3, 2026. I am the first-named inventor and project lead. The application is public but has not been described here as a granted patent.

![Official CNIPA publication notice issued in Chinese](docs/cnipa-publication-notice-zh-CN.png)

*Official CNIPA publication notice, issued in Chinese. For international review, the key filing details are summarized in English below; no separate full-document translation is presented.*

## System design

```mermaid
flowchart LR
    U[Incoming traffic] --> S{Dual-stream split}
    S --> A[Adaptive allocation stream]
    S --> R[Independent randomized validation stream]
    A --> C[Confidence assessment]
    R --> E[Treatment-control effect estimate]
    C --> D[Conservative shrinkage for weak signals]
    E --> O[Joint experiment report]
    D --> O
```

- Allocate more traffic to stable, promising variants in the primary stream.
- Preserve an independent randomized stream for less biased treatment-control comparisons.
- Estimate confidence from effective sample size, historical effect variability, and early-trend stability.
- Apply conservative shrinkage when evidence is weak.
- Transfer information from related historical experiments through a dynamic feature-association representation.

## Why two streams

Adaptive allocation changes which users see each variant over time. If the same stream is used without adjustment for both allocation and evaluation, allocation-driven differences can be mistaken for treatment effects. The validation stream keeps a randomized comparison running in parallel and provides a clearer reference for inference.

## Public record and scope

[`docs/publication-record.md`](docs/publication-record.md) lists the application title, applicant, inventors, publication date, and official search information. The [official Chinese publication notice](docs/cnipa-publication-notice-zh-CN.png) is included as the primary evidence. This repository summarizes only the publicly disclosed method. It does not claim implementation performance because a validated simulation or software release is not yet available.

## Current conclusion and next validation step

The design contribution is architectural: adaptive learning and randomized effect validation are assigned to separate traffic streams, with conservative shrinkage preventing weak early signals from immediately driving allocation. The public record supports the system concept, but it does not yet establish empirical gains in power, regret, bias, or business outcomes. A credible next step is a simulation study against fixed randomization and single-stream adaptive baselines under multiple traffic levels, effect sizes, drift patterns, and cold-start conditions.

## My role

Project lead and first-named inventor. The application is a multi-inventor work; all inventors are listed in the public record.

