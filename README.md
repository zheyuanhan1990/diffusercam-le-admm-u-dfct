# Windowed cross-attention for lensless imaging

Reproduction materials for “Windowed cross-attention fusion of an unrolled ADMM estimate and its U-Net refinement for lensless imaging.”

## Current complete release

[Download v2.0.1](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/tag/v2.0.1). Select the attached lensless-reconstruction-v2.0.1.zip asset. GitHub's automatically generated Source code archives are not the complete model/data release.

The attached package contains training, inference and scoring code; all 15 fitted model states and the shared initialization; data split identifiers, validation histories and per-image scores; Dataset 1; and the current figure/table sources and regeneration scripts. It includes the added PhlatCam validation and grid-contrast records for the 11 December 2026 revision.

After extracting the complete asset:

    python verify_release.py
    python reproduction/rebuild.py tables --out current-results
    python reproduction/rebuild.py validation --out current-results

See the package README and TRAINING.md for raw-data preparation, training and full model replay. See reproduction/README.md for figure builds and dependencies.

The model states and inference/scoring implementation are unchanged from v2.0.0. The recorded RTX 5090 replay covered 13,193 model–image evaluations, with maximum absolute model-mean PSNR difference 0.00029 dB and maximum individual-image difference 0.01493 dB. v2.0.1 completes the public records and updates the figure/table workflow; it does not claim a new GPU replay.

[Previous complete release v2.0.0](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/tag/v2.0.0) remains available. [v1.0.0](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/tag/v1.0.0) is the earlier limited inference example.
