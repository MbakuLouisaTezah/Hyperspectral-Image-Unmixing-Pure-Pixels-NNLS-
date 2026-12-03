# Hyperspectral Image Unmixing using Pure-Pixel Methods and NNLS–FISTA

This repository contains the implementation and experimental evaluation of geometric and optimization-based methods for hyperspectral image unmixing under the Linear Mixing Model (LMM). The project investigates classical pure-pixel algorithms and a refined local search strategy combined with Nonnegative Least Squares (NNLS) solved via FISTA.

The methods are evaluated on three standard benchmark datasets: **Urban**, **Samson**, and **Jasper Ridge**.

---

## Project Overview

Hyperspectral images consist of hundreds of spectral bands per pixel. Due to limited spatial resolution, many pixels contain mixtures of multiple materials. Hyperspectral unmixing aims to:

1. Recover the **endmember spectra** (pure material signatures)
2. Estimate the **abundance fractions** of each material in every pixel

This project follows a two-stage pipeline:

1. **Endmember Extraction (Pure-Pixel Selection)**
2. **Abundance Estimation via NNLS–FISTA**

A hybrid refinement strategy based on local combinatorial search is proposed to improve reconstruction accuracy and spectral fidelity.

---

## Mathematical Model

We adopt the **Linear Mixing Model (LMM)**:

> **Note:** GitHub renders LaTeX reliably in *inline* math (`$...$`).  
> For maximum compatibility, the equations below are written in GitHub-friendly form.

**Model:**

\[
M = U X + N
\]

where:

- $M \in \mathbb{R}^{m \times n}$: observed spectra  
- $U \in \mathbb{R}^{m \times r}$: endmember matrix  
- $X \in \mathbb{R}^{r \times n}$: abundance matrix  
- $N$: noise  

**Constraints:**

- $X \ge 0$ (nonnegativity)  
- Columns of $X$ sum to 1 (enforced by normalization)

---

## Implemented Methods

### 1. Endmember Extraction

The following algorithms are implemented:

- **SPA** — Successive Projection Algorithm  
- **SNPA** — Successive Nonnegative Projection Algorithm  
- **MAD** — Maximum Angle Difference  
- **Refined Selection** — Local combinatorial search initialized with MAD  

The refined method iteratively improves the selected pixel set by minimizing reconstruction error under NNLS constraints.

---

### 2. Abundance Estimation

Abundances are estimated by solving:

$$
\min_{X \ge 0} \|M - U X\|_F^2
$$

using **FISTA-based Nonnegative Least Squares (NNLS)**.

**Features:**

- Accelerated proximal gradient method  
- Matrix-based implementation  
- Lipschitz step size  
- Guaranteed convergence  

---

## Evaluation Metrics

Performance is evaluated using:

### 1. Reconstruction Error (RRE)

The reconstruction quality is measured using the **Relative Reconstruction Error (RRE)**:


$$
\mathrm{RRE} = \frac{\lVert M - U X \rVert_F}{\lVert M \rVert_F}
$$

where $$ \lVert \cdot \rVert_F $$ denotes the Frobenius norm.

### 2. Spectral Angle Mapper (SAM)

Measures angular similarity between estimated and ground-truth endmembers.

Lower is better.

### 3. Abundance RMSE

Root-mean-square error between estimated and ground-truth abundances.

---

## Datasets

Three benchmark datasets are used:

| Dataset       | Bands | Materials | Size      |
|---------------|------:|----------:|-----------|
| Urban         | 162   | 6         | 307 × 307 |
| Samson        | 156   | 3         | 95 × 95   |
| Jasper Ridge  | 198   | 4         | 100 × 100 |

Ground-truth endmembers and abundance maps are provided for evaluation.
