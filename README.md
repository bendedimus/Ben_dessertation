# Adaptive Grover on IBM Quantum (simulation + hardware)

This notebook explores **generalized Grover’s search** on today’s IBM devices:

- Compare **textbook Grover** (diffuser phase `φ=π`) vs **fixed-point-style** (`φ=π/3`).
- **Scan diffuser phase `φ`** and iterations `k` on a **noise model** derived from a real backend.
- Pick the **best (φ*, k*)** from the scan and run it on **real hardware**.
- Try **error mitigation** combinations: **Randomized Compiling (RC)**, **Dynamical Decoupling (DD)**, and **M3 readout mitigation**.
- **Noise-aware retuning**: estimate per-iteration error from gate counts and schedule duration, then retune `φ` for a fixed `k` to compensate noise growth.

> TL;DR: When depth is small and noise is low, `φ=π` wins. As depth/noise grows, smaller or retuned phases can outperform `π`. Mitigations (RC+DD+M3) tend to push results back toward the ideal behavior.

---

## What’s inside

The notebook is organized into self-contained sections:

- **3-qubit demo**: build & visualize Grover with `φ∈{π, π/3}`, ideal vs device-noise sim.
- **Hardware runs (SamplerV2)**: run the exact circuits on a real backend and plot success.
- **Mitigations**: randomized compiling (Pauli twirling), dynamical decoupling (XY4 or XX), and readout mitigation (M3).
- **Phase & k scans**: pick the best `(φ, k)` on the noise simulator before spending shots on real hardware.
- **Noise-aware phase retuning (k fixed)**: estimate per-iterate error and adjust `φ` to maintain high success at larger `k`.

Outputs (PNG plots, CSV summaries, JSON meta) are saved in per-experiment folders (e.g., `grover_pi_vs_pi3`, `grover_hw_mitigated`, `grover_phase_retune_torino`).

---

## Requirements

- Python 3.9+
- `qiskit`, `qiskit-aer`, `qiskit-ibm-runtime`
- `matplotlib`, `numpy`, `pandas`
- Optional (for readout mitigation): `mthree`
----------------------
#  Adaptive Grover's Algorithm under Realistic Noise (IBM Quantum)

This notebook implements a noise-adaptive variant of Grover's algorithm using phase tuning and iteration control, validated on real IBM Quantum hardware (e.g., `ibm_torino`). It dynamically adjusts the diffuser and oracle phases (φ, ϕ), as well as the number of Grover iterations (k), to compensate for noise — making Grover's algorithm more robust under real-world conditions.

---

##  Notebook Sections Overview

| Cell Range | Section | Description |
|------------|---------|-------------|
| 1–5        | Imports & Setup | Import Qiskit, define paths, load IBM backends |
| 6–10       | Noise Model | Pull live calibration and build noise-aware simulator |
| 11–15      | Helper Functions | Utility functions for circuit building, gate counting, etc. |
| 16–22      | Plotting & Metrics | Functions to calculate success, circuit fidelity, plot counts |
| 23–25      | Grover Circuit Builder | Modular functions to build oracle, diffuser, and full Grover circuits with parameterized ϕ, φ |
| 26–32      | Phase and Iteration Grid | Set up sweeping ranges for (ϕ, φ, k), prepare result buffer |
| 33–35      | Grid Sweep Simulation | Simulate all combinations over the grid on noise simulator |
| 36–39      | Plot Results | Visualize success landscape vs (φ, k) for fixed ϕ |
| 40–42      | Run Best Config on Real Hardware | Submit optimal configuration to IBM backend |
| 43–45      | Textbook Grover | Submit baseline textbook version (ϕ = φ = π) for comparison |
| 46–50      | Compare and Plot | Pull results, compare success rate on hardware vs ideal vs sim, plot histograms |

---

##  Key Features

- Realistic device noise pulled using `backend.properties()`
- Adaptive phase tuning (ϕ, φ) via sweep grid and Høyer’s method
- Circuit fidelity metrics and gate count analysis
- Visual heatmaps and surface plots
- Hardware comparison vs textbook Grover

---

##  Output Summary

The notebook outputs:
- Heatmaps of success vs φ and k
- Optimal configuration: `(ϕ*, φ*, k*)`
- Execution results on:
  - Ideal simulator
  - Noise-aware simulator
  - Real IBM Quantum hardware
- CSV logs and histograms





