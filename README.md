# Windowed cross-attention for lensless imaging

Reproduction materials for “Windowed cross-attention fusion of an unrolled ADMM estimate and its U-Net refinement for lensless imaging.”

## Current complete release

[Download v2.0.2](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/tag/v2.0.2). Select the attached lensless-reconstruction-v2.0.2.zip asset. GitHub's automatically generated Source code archives are not the complete model/data release.

The attached package contains training, inference and scoring code; all 15 fitted model states and the shared initialization; data split identifiers, validation histories and per-image scores; Dataset 1; and the current figure/table sources and regeneration scripts. It includes the added PhlatCam validation and grid-contrast records for the 11 December 2026 revision.

Version 2.0.2 updates the figure sources to the shared TeX Gyre Heros/txfonts style, with XeLaTeX, embedded fonts and no Type 3 fonts. Figure 5 is a vector plot generated from the Dataset 1 PSF tables; all 60 plotted values match the archived results. The 15 fitted models, training, inference and scoring code, Dataset 1, Supplement 1 and replay evidence are unchanged from v2.0.1. Documentation, manifests and the figure rebuild entry point are updated.

After extracting the complete asset:

    python verify_release.py
    python reproduction/rebuild.py tables --out current-results
    python reproduction/rebuild.py validation --out current-results
    python reproduction/rebuild.py figures --out current-results

See the package README and TRAINING.md for raw-data preparation, training and full model replay. See reproduction/figures/README.md for figure builds and dependencies.

The model states and inference/scoring implementation are unchanged from v2.0.0. The recorded RTX 5090 replay covered 13,193 model–image evaluations, with maximum absolute model-mean PSNR difference 0.00029 dB and maximum individual-image difference 0.01493 dB. v2.0.1 completed the public records; v2.0.2 updates the figure workflow. No new training, inference or GPU replay was performed for either update.

[Previous complete release v2.0.1](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/tag/v2.0.1) and [v2.0.0](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/tag/v2.0.0) remain available. [v1.0.0](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/tag/v1.0.0) is the earlier limited inference example.
