[English](README.md) | [简体中文](README.zh-CN.md)

# Small-Sample A/B Testing Allocation and Inference System

[Read the full specification in English](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/small-sample-ab-testing-specification-en.pdf) · [Chinese original](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/small-sample-ab-testing-specification-zh-CN.pdf) · [Patent publication record](docs/)

This project addresses online experiments with limited traffic, noisy early effects, and adaptive allocation. The proposed system separates model-guided allocation from an independent randomized validation stream so that traffic can be used efficiently without giving up a simpler reference sample for treatment-control inference.

Chinese invention patent application **202511997982.0** was published on April 3, 2026. I am the first-named inventor and project lead. The application is public but has not been described here as a granted patent.

## System design

![Dual-path allocation, validation, and learning architecture](docs/system-architecture.svg)

The patent specification defines four cooperating modules rather than a single allocation rule:

| Module | Function |
|---|---|
| Allocation-decision generation | Produces a model-guided primary decision and an independent validation decision for the same request. The validation generator maintains a short decision queue and constrains local treatment-share imbalance. |
| Parallel computation and analysis | Aggregates outcomes under both labels and calculates primary and baseline treatment-control differences in rolling windows and at experiment completion. |
| Evaluation and learning | Combines sample size, historical effect variability, and trend stability into a decision-confidence score. Low-confidence evidence triggers weight decay before any directional reinforcement is considered. |
| Knowledge transfer | Maintains a dynamic feature-association graph and uses related historical features to initialize sparse or cold-start experiments. |

Requests are encoded at three levels—experiment type and metric, user and request context, and experiment stage. The primary model adds an exploration term whose size depends on how often a feature pattern has been updated and how stable its recent confidence scores have been. This lets the system explore less-learned patterns without treating every experiment as unrelated.

## Why two streams

Adaptive allocation changes which users see each variant over time. If the same stream is used without adjustment for both allocation and evaluation, allocation-driven differences can be mistaken for treatment effects. The validation stream keeps a randomized comparison running in parallel and provides a clearer reference for inference.

## Confidence-aware learning loop

1. Compute the effect difference under the primary allocation and under the randomized validation allocation.
2. Calibrate their agreement using current sample size, historical variability for comparable experiments, and the slope and volatility of recent effect windows.
3. Shrink associated weights toward zero when confidence is below the conservative threshold.
4. Reinforce a direction only when confidence and effect-size conditions are both met.
5. Update the feature-association graph and make the new weights available to later requests.

This ordering is deliberate: uncertain evidence can reduce an existing preference, but it cannot immediately create a stronger one.

## Public record and scope

The supporting documentation in [`docs/`](docs/) includes the Chinese technical manuscript, its complete English translation, and the official CNIPA publication notice. The English edition translates the abstract, all ten claims, the detailed description, and the drawings. It retains the original equations. The architecture figure above presents the publicly disclosed workflow in English for international review. This repository documents the system design and public filing status; empirical implementation performance is not reported because a validated simulation study or software release is not yet available.

## Current conclusion and next validation step

The design contribution is architectural: adaptive learning and randomized effect validation are assigned to separate traffic streams, with conservative shrinkage preventing weak early signals from immediately driving allocation. The public record supports the system concept, but it does not yet establish empirical gains in power, regret, bias, or business outcomes. A credible next step is a simulation study against fixed randomization and single-stream adaptive baselines under multiple traffic levels, effect sizes, drift patterns, and cold-start conditions.

## My role

Project lead and first-named inventor. The application is a multi-inventor work; all inventors are listed in the public record.

