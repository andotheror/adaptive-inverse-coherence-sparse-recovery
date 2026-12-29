# Adaptive Inverse Coherence for Sparse Recovery

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/adaptive-inverse-coherence-for-sparse-recovery.html) | [DOI](https://doi.org/10.5281/zenodo.25741249)

How many measurements are needed for sparse recovery when both the signal and noise can depend on the design matrix?

The error is measured coordinatewise relative to the largest absolute correlation between the noise and a design column. For normalized Gaussian designs with sparsity k growing and k = o(d) in dimension d, achieving any fixed unrestricted factor A > 1 requires asymptotically 8k² log(d/k)/(A − 1)² measurements, and this many suffice to leading order. The proof identifies the extreme row sums of inverse Gram submatrices selected after seeing the design. A linear program and two residual corrections achieve the sharp threshold. A further correction and a support selection rule attain the sharp excess over two for k-sparse output.

Keywords: sparse recovery, adaptive variable selection, inverse Gram matrix, sup norm estimation, Gaussian designs, sub-Gaussian designs

[Supplementary material](supplement.zip)
