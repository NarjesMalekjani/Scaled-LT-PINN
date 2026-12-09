# Scaled LT-PINN: locking-point prediction in superheated steam drying

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NarjesMalekjani/Scaled-LT-PINN/blob/main/LT_PINN_Interactive_Demo.ipynb)

[Notebook and saved plots](LT_PINN_Interactive_Demo.ipynb) · [Published article](https://doi.org/10.1038/s41598-026-59320-1)

## Overview

This educational example demonstrates a physics-informed neural network for radial solid-mass-fraction prediction and the onset of structure formation in a shrinking SiO₂–water droplet. It combines a logarithmic state transformation, q = ln(Y), with Péclet-number-based scaling of the surface boundary residual. Locking occurs when the surface solid mass fraction reaches 0.7757.

## Example: 50 K superheating

**▶ Click the play icon on the animation below to see droplet shrinkage and the evolution of solid concentration.**

![Animated droplet cross-sections](droplet_drying.gif)

[▶ Open the full-size animation](./droplet_drying.gif)

*Cross-sections reconstructed from the one-dimensional radial predictions of a freshly trained Scaled LT-PINN (seed 42, Quick training) and the refined Crank–Nicolson (CN) reference. Concentration panels share a fixed logarithmic colour scale; the absolute-error panel uses a separate linear scale. The animation stops at the earlier locking event. Playback time is not physical drying time.*

### Physical inputs

| Parameter | Value |
|---|---:|
| Initial droplet radius | 0.5 mm |
| Initial solid volume fraction | 0.001 |
| Initial solid mass fraction | 0.002303 |
| Nanoparticle radius | 20 nm |
| Liquid density | 958.3 kg/m³ |
| Solid density | 2210 kg/m³ |
| Liquid viscosity | 0.2822 × 10⁻³ Pa·s |
| Boiling temperature used in the model | 372.15 K |
| Vapour thermal conductivity | 0.025 W/(m·K) |
| Specific evaporation enthalpy | 2.25 × 10⁶ J/kg |
| Nusselt number | 2 |

The 50 K case has a calculated Péclet number of 24.007. The radius follows the prescribed d²-law.

### Concentration profiles

![Full-domain and near-surface profiles](concentration_profiles.png)

Solid lines: CN. Open circles: PINN. Four fractions of CN locking time are shown.

### Surface enrichment and locking

![Surface enrichment and locking](locking_prediction.png)

The surface concentration is plotted without clipping. The locking threshold is indicated by the dotted line.

## Run the example

1. Click **Open in Colab**.
2. Select a superheating temperature (10, 30, 50, 70 or 100 K). The default is 50 K.
3. Choose `Quick training` (maximum 3000 Adam epochs) or `Paper settings` (maximum 10000 Adam epochs). Both use early stopping and L-BFGS.
4. Choose **Runtime → Run all**. The network is trained from scratch using the PDE and surface boundary residuals, not CN data. No weight file or external dataset is needed.
5. The notebook generates the plots and metrics. The animation is enabled by default; disable `make_animation` to skip it.

A GPU is optional and recommended for training. For Jupyter, install the packages with `pip install -r requirements.txt` and open the notebook.

## Example numerical results

These values and all displayed figures come from one fresh CPU run at 50 K, using Quick training and seed 42. They are not multi-seed publication statistics.

| Metric | Value |
|---|---:|
| Field MARE | 0.825% |
| CN locking time | 98.724 s |
| PINN locking time | 98.196 s |
| Absolute relative locking error | 0.535% |

[Full numerical metrics](example_metrics.csv) · [Mass-balance diagnostic](mass_balance.png)

## Ablation Study: Why Scaled LT-PINN?

The three PINN formulations are independently trained
from scratch and evaluated against the same
Crank–Nicolson reference.

The comparison is demonstrated at ΔT = 100 K,
the most challenging operating condition in the study.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NarjesMalekjani/Scaled-LT-PINN/blob/main/LT_PINN_Ablation_Comparison.ipynb)

### Comparison of the Three Formulations

| Method | Field MARE | Locking time error |
|---|---:|---:|
| Baseline PINN | 95.92% | Not predicted |
| LT-PINN | 4.74% | 3.83% |
| Scaled LT-PINN | 1.18% | 0.50% |

Results from a single Google Colab run at
ΔT = 100 K, Pe = 48.01, seed = 42,
using Quick training mode.

### Concentration Profiles

![Profile comparison](comparison_profiles.png)

### Locking Point Prediction

![Locking comparison](comparison_locking.png)

### Prediction Accuracy

![Error comparison](comparison_errors.png)

The results illustrate the benefits of logarithmic
concentration transformation and Péclet-based
residual scaling for this challenging case.

## Demo scope

This is a single-seed numerical demonstration of pre-locking transport, not experimental validation or a full reproduction of the published study. Exact solute mass conservation is not enforced; in the example, maximum absolute mass deviations over the common pre-lock interval are 8.93% (PINN) and 0.22% (CN). Field MARE and locking agreement should be interpreted alongside this diagnostic. The default 50 K Quick training run, including the GIF, was tested locally; other training settings and direct Colab execution of this revision have not yet been tested.

## Citation

Malekjani, N., Bück, A., Tsotsas, E. & Kharaghani, A. (2026). PINN for stiff moving-boundary PDE to predict the locking point in superheated steam drying. *Scientific Reports*, 16, 19548. https://doi.org/10.1038/s41598-026-59320-1
