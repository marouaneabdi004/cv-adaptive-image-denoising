# Computer Vision — Adaptive Local Image Denoising (Lee / Wiener Filter)

Implementation and quantitative evaluation of a local adaptive denoising filter (**Lee / local Wiener filter**) in Python, comparing noise reduction vs. edge preservation against isotropic Gaussian smoothing.

## Tech Stack

- **Language:** Python 3
- **Libraries:** NumPy, SciPy (`ndimage.uniform_filter`, `gaussian_filter`), Pillow, Matplotlib, Pandas

## Key Implemented Components (`TP_Debruitage_Photos_ETUDIANTS.ipynb`)

- **Local Moments (`statistiques_locales`):** Sliding window mean $\mu_p$ and variance $v_p = E[X^2] - (E[X])^2$ using `float64` precision and `reflect` padding, validated against analytical edge cases (constant images and known triplets).
- **Adaptive Filter (`adaptatif`):** Computes local gain $a_p = \max(v_p - v_N, 0) / v_p$ to smooth homogeneous regions while preserving high-variance contours, verified across boundary regimes ($v_N = 0$, constant input, high noise).
- **ROI Noise Estimation:** Estimates additive Gaussian noise variance directly from a flat region of interest (`sky` ROI: $\hat{\sigma} = 12.33$ vs. ground truth $\sigma = 12.00$).
- **Multi-Seed Quantitative Benchmark:** Evaluates MSE and PSNR across global and region-specific masks (`sky`, `contour`, `grass`, `tripod`).

## Observed Benchmark Results ($\sigma = 12.0$)

### `camera.png` (Single Run)

| Method | Global MSE | Global PSNR (dB) | Contour MSE |
| :--- | :---: | :---: | :---: |
| Raw Noisy Observation | 144.21 | 26.54 | 147.19 |
| Gaussian Filter ($\sigma = 1.0$) | 82.99 | 28.94 | 225.61 |
| **Adaptive Filter ($k = 7, 1.0 \times v_N$)** | **45.04** | **31.59** | **88.56** |

### `chelsea.png` (5 Independent Random Seeds)

- **Raw Noisy Observation:** `26.53 ± 0.01 dB`
- **Adaptive Filter ($k = 5$):** `31.94 ± 0.02 dB`

## Quick Start

```bash
pip install -r requirements.txt
jupyter notebook TP_Debruitage_Photos_ETUDIANTS.ipynb
```
