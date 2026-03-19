# 📊 Results

This repository contains evaluation outputs, ablation summaries, and model comparison results for the project:

> *"Unseeing Visual Artifacts in Mask-Based Image Watermarking"*

It is intended as a structured results archive for quantitative analysis and qualitative comparison across baseline and proposed watermarking models.

## 📁 Repository Structure

```
├── inference-comparison
├── results-ablation-blurred-sobel-sigma
├── results-ablation-encoder-weight
├── results-ablation-hyperparameters
├── results-main
└── README.md
```

## 🧪 Results Overview

### Main Benchmark Results (`results-main/`)

Contains per-model result folders for the primary comparison setup:

- `MaskWM-D/` - Decoder-only baseline
- `MaskWM-ED/` - Encoder-decoder baseline from MaskWM
- `Our-Balanced/` - Final balanced variant
- `Our-Color-Heavy/` - Final color-focused variant
- `WAM/` - Additional watermarking baseline used for comparison

### Inference Comparisons (`inference-comparison/`)

Contains qualitative inference outputs used for side-by-side visual inspection:

- `Our model (balanced)/`
- `Our model (color-heavy)/`

### Ablation: Blurred Sobel Sigma (`results-ablation-blurred-sobel-sigma/`)

Stores `.txt` result files for varying Gaussian blur values $\sigma$ in the blurred Sobel loss term:

- $\sigma \in \{1, 3, 5, 7, 9, 11, 13, 15\}$
- File naming pattern includes `blurred_sobel_16.0_sigma_<value>`

### Ablation: Encoder Weight (`results-ablation-encoder-weight/`)

Stores `.txt` result files for encoder loss weighting sweeps:

- Encoder weight range: `0.5` to `20.0`
- File naming pattern includes `encoder_weight_<value>`

### Ablation: Hyperparameters (`results-ablation-hyperparameters/`)

Stores `.txt` result files for combined loss-weight configurations, including:

- Saturation term
- Color term
- Blurred Sobel term (with optional $\sigma$)

File names encode the full setup, e.g. saturation/color/blurred-sobel factors and evaluation split.