# Calibrated Retrieval-Augmented Diffusion for Biomedical Time-Series Forecasting

A retrieval-augmented diffusion framework for forecasting physiological signals (ECG), designed to perform more reliably on the **rare clinical events** that matter most for patient safety, and to produce **calibrated** uncertainty estimates.

> Advanced STEM Research Placement (**FOSE7902**), Macquarie University (2026). Supervisor: A/Prof. Amin Beheshti.

---

## Overview

Forecasting how a patient's vital signs will evolve is a high-stakes task in clinical AI, and it is hardest for the rare events that matter most. Diffusion models are well suited to this because they produce a *distribution* of possible futures rather than a single prediction — but on real biomedical data they are unstable on rare cases, lack a strong conditioning signal, and their uncertainty is not guaranteed to be reliable.

This project adapts **retrieval-augmented diffusion (RATD)** to ECG signals through three design choices:

1. **Heartbeat-level retrieval** — references are matched at the level of individual heartbeats, where cardiac conditions actually express themselves, rather than over whole windows.
2. **Cascade retrieval** — the model draws first on the patient's *own* past recordings and falls back on a population database only when patient history is insufficient.
3. **Calibration assessment** — forecasts are evaluated for whether their stated uncertainty can be trusted, especially on rare events.

## Background

The work follows a **baseline-first** design: two published diffusion models (**CSDI** and **RATD**) were reproduced and validated against their original results before the proposed framework was built on top of the verified baseline.

## Key Features

- Probabilistic forecasting (a distribution of plausible futures, not a single value)
- Heartbeat-level retrieval for clinically meaningful references
- Two-stage cascade over patient-history and population databases
- Reference-Modulated Attention (RMA) conditioning, adapted from RATD
- Calibration evaluation (prediction-interval coverage) on rare clinical events

## Tech Stack

| Area | Tools / Technologies |
|------|----------------------|
| Language | Python |
| Deep learning | PyTorch |
| Models | Diffusion models (DDPM), CSDI, RATD |
| Data | MIMIC-IV-ECG (PhysioNet); Electricity benchmark |
| Methods | Retrieval-augmented generation, beat segmentation, uncertainty calibration |

## Datasets

- **MIMIC-IV-ECG** — large public ECG dataset (~800k 12-lead recordings), used as the primary target. *Access requires PhysioNet credentialing; data is not included in this repository.*
- **Electricity benchmark** — standard forecasting dataset, used to validate the baselines against published results.


