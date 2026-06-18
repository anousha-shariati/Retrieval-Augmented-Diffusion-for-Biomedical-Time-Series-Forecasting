# Placement Project: Calibrated Retrieval-Augmented Diffusion for Biomedical Time-Series Forecasting

## Student
Anousha Shariati, MRes Year 1, Macquarie University
Supervisor: Dr. Amin Beheshti

## Project goal
Extend the Retrieval-Augmented Time-series Diffusion (RATD) framework
(Liu et al., NeurIPS 2024) to biomedical time-series forecasting,
with a focus on:
1. Clinically meaningful retrieval over physiological signals
2. Controlled integration of references into the diffusion process
3. Calibrated uncertainty estimates, especially on rare clinical events

## Dataset
MIMIC-IV-ECG v1.0 (PhysioNet, open access)
~800k 12-lead 10-second ECGs at 500 Hz, ~160k patients, BIDMC 2008–2019.

## Code conventions
- Python 3.11, managed with uv
- PyTorch for the diffusion model
- wfdb-python for reading WFDB records
- Type hints on function signatures
- Docstrings in NumPy style
- One module per concern: data/, model/, retrieval/, train/, eval/

## Working style
- Walk me through plans before making large changes
- Prefer small, testable functions
- When uncertain about clinical or methodological choices, ask
- Explain non-obvious choices in comments


