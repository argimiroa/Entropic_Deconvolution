# Entropic deconvolution — numerical experiments
### Argimiro Arratia @2026 argimiro.arratia@upc.edu

Companion notebook to the paper *Entropic deconvolution* (A, Arratia & H. Gzyl). It implements the entropic method of
Theorem 2.4 of the paper (box-constrained signal **and** noise, Fermi–Dirac entropy, dual minimized by
preconditioned L-BFGS or by the preconditioned spectral gradient method of Section 4) and compares it with the classical methods of Bertero, Boccacci & De Mol,
*Introduction to Inverse Problems in Imaging*.

**Methods**

| Name in tables | What it is | Tuning |
|---|---|---|
| `Entropic (box)` | the proposed method, $\alpha$ implied by the boxes | none (boxes only) |
| `Entropic (discrepancy γ)` | $\Psi_s+\gamma\Psi_n$, $\gamma$ such that $\lVert e^*\rVert=\delta=\sigma\sqrt N$ ($N$ = number of data) | needs $\sigma$ |
| `Entropic (oracle γ)` | $\Psi_s+\gamma\Psi_n$, $\gamma$ chosen to minimize the true error | oracle |
| `Tikhonov (box α)` | Tikhonov with the $\alpha$ implied by the boxes = **linearization of the entropic method** (Sec. 3.1) | none |
| `Tikhonov (oracle α)` | Tikhonov/Wiener filter $\overline{\hat K}\hat y/(\lvert\hat K\rvert^2+\alpha)$, best $\alpha$ | oracle |
| `Tikhonov (discrepancy α)` | Morozov discrepancy principle $\lVert Ax_\alpha-y\rVert=\delta$ | needs $\sigma$ |
| `… + clip` | the above clipped to $[a,b]$ — **the essential baseline** | |
| `Proj. Landweber` | $x\leftarrow P_{[a,b]}(x+\tau A^t(y-Ax))$, oracle / discrepancy stopping | oracle / $\sigma$ |
| `Richardson–Lucy` | EM, positivity only (when $a=0$), oracle stopping | oracle |
| `TV + box` | $\tfrac12\lVert Ax-y\rVert^2+\mu\,\mathrm{TV}(x)$, $x\in[a,b]$, Chambolle–Pock | oracle |
| `Gerchberg–Papoulis` | alternating projections in-band / box (Exp. 2 only) | oracle |

All Tikhonov variants use the same default image $x_0=\mu$ as the entropic method, so that the
comparison `Entropic (box)` vs `Tikhonov (box α)` isolates exactly the effect of the nonlinearity
(the box). "Oracle" methods use the ground truth to pick their parameter: they are **upper bounds**
on what those methods can achieve in practice, which makes them demanding baselines.

**Experiments**: 0. sanity check of the Tikhonov limit · 1. benchmark over noise type × level, incl.
coarse quantization · 2. band-limited kernel / incomplete DFT data · 3. non-periodic boundaries,
truncated and missing data · 4. hard bounds (transmittance mask, point sources, barcodes) ·
5. 1D spectroscopy · R. robustness (noise box, misspecified bounds) and diagnostics of $e^*$ vs $e$ ·
solver comparison.

**Correspondence with the paper** (Section 5, *Numerical experiments*)

| Notebook | Paper |
|---|---|
| Experiment 0 — Tikhonov limit | Section 5.2, Figure 1 (left) |
| Experiment 1 — benchmark, camera image | Section 5.3, Table 1 |
| Experiment 1b — quantized data | Section 5.3 (*Coarsely quantized data*), Figure 1 (right) |
| Experiment 2 — band-limited data | Section 5.4, Figure 2, Table 2 (column *Band*) |
| Experiment 3 — truncated and missing data | Section 5.5, Figure 3, Table 2 (columns *Truncated*) |
| Experiment 4a — transmittance mask | Section 5.6, Table 2 (columns *Mask*) |
| Experiment 4b — point sources | Section 5.6, Figure 4, Table 2 (columns *Stars*) |
| Experiment 4c — barcodes | Section 5.6, Figure 5, Table 2 (columns *Barcode*) |
| Experiment 5 — spectroscopy | Section 5.6, Figure 6, Table 2 (column *Spectrum*) |
| R1 — noise box | Section 5.7 (*Noise box*), Figure 7 (left) |
| R2 — signal bounds | Section 5.7 (*Signal bounds*), Figure 7 (right) |
| R3 — recovered noise $e^*$ | Section 5.7 (*What $e^*$ contains*), Figure 8 |
| Solver comparison | Section 5.8, Table 3 |
| Summary | not in the paper; see the discussion in Section 5.9 |

Everything runs on the Colab CPU runtime with the preinstalled packages (numpy, scipy,
scikit-image, pandas, matplotlib). Set `FAST = True` below for a quick pass. Figures, CSV and LaTeX
tables are written to `./results/`.
