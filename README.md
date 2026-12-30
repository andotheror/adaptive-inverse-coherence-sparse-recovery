# Adaptive Inverse Coherence for Sparse Recovery

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/adaptive-inverse-coherence-for-sparse-recovery.html) | [DOI](https://doi.org/10.5281/zenodo.25793061)

A design matrix X ∈ ℝ^(n×d) is fixed first. Then an adversary who has seen X chooses a k-sparse signal θ* and noise ξ, and the learner observes y = Xθ* + ξ. We ask for the smallest factor A such that the signal can always be recovered with ‖θ̂ − θ*‖∞ ≤ A‖Xᵀξ‖∞. For Gaussian designs, Chen et al. (2026) showed that a constant factor is possible if n ≳ k² log(d/k), and conjectured that this number of measurements is necessary. We prove the conjectured lower bound and identify the exact constant when the estimate need not itself be sparse. For every design X the optimal factor equals the maximum of ‖v‖∞/‖XᵀXv‖∞ over 2k-sparse vectors v. For Gaussian designs with k → ∞, k = o(d) and n ≫ k log d this maximum is 1 + (1+o(1))√(8k² log(d/k)/n). So a factor A > 1 is possible exactly from n = (8+o(1))k² log(d/k)/(A−1)² measurements on. The proof determines the largest row sum among the inverses of all s × s principal submatrices of XᵀX. One anchor column selects the columns that correlate most with it. Exact block inversion and the independence of Gaussian projections then control the inverse on the selected columns and the correlations with all others. A polynomial-time estimator achieves the sharp threshold using one linear program and two residual corrections, without a bound on the signal or noise. The same asymptotic law and algorithm hold for independent entries drawn from any fixed standardized sub-Gaussian law after rescaling. For k-sparse output the optimal excess over two is asymptotically the same as the unrestricted excess over one, and one further correction attains it in polynomial time.

Keywords: sparse recovery, adaptive variable selection, inverse Gram matrix, sup norm estimation, Gaussian designs, sub-Gaussian designs, linear programming

[Supplementary material](supplement.zip)

## First release

The [original release](main_2026-08-13.pdf) of August 13, 2026, its [timestamp proof](main_2026-08-13.pdf.ots) and its [source](main_2026-08-13.tex) remain available.
