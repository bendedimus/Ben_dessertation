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
