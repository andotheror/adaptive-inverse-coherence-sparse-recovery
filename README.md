# Adaptive Inverse Coherence for Sparse Recovery

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/adaptive-inverse-coherence-for-sparse-recovery.html) | [DOI](https://doi.org/10.5281/zenodo.25691515)

How many Gaussian measurements are needed to recover a sparse signal if an adversary sees the measurement matrix before choosing the signal and the noise?

We study recovery of a k-sparse vector in dimension d from n measurements, with error in the maximum norm compared with the largest correlation between the noise and the columns of the matrix. For every fixed matrix X, the best possible approximation factor equals the maximum of ‖v‖∞/‖XᵀXv‖∞ over 2k-sparse vectors v. For Gaussian matrices with k growing, k = o(d) and n much larger than k log d, this factor is 1 + (1+o(1)) √(8k² log(d/k)/n). This proves, with the exact constant, the conjecture that about k² log(d/k) measurements are necessary for a constant factor.

Keywords: sparse recovery, compressed sensing, adaptive adversary, random matrix theory, support recovery, sample complexity, minimax lower bounds

## First release

`main_2026-08-13.pdf` is the paper as first published on August 13, 2026, with its OpenTimestamps proof. It proves the lower bound up to constants. The TeX source and bibliography in this repository belong to that release.
