# Lensless reconstruction with Le-ADMM-U and DFCT

## Reproduce the paper (v2.0.0)

Download [lensless-reconstruction-v2.0.0.zip](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/download/v2.0.0/lensless-reconstruction-v2.0.0.zip) and open the README inside the archive. It contains the training and evaluation code, weights for all 15 models trained in the study, dataset splits, and per-image scores for DiffuserCam and PhlatCam. The [v2.0.0 release notes](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/tag/v2.0.0) give the archive checksum and replay results.

## Reconstruct the Figure 2 example (v1.0.0)

1. Download and extract [DiffuserCam-reader-example.zip (v1.0.0)](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/download/v1.0.0/DiffuserCam-reader-example.zip). The ZIP contains the inference code, weights and step-by-step instructions.
2. Obtain the measurements and reference images for `im2` and `im3`, together with the measured `psf.tiff`, from the [Waller Lab DiffuserCam dataset](https://waller-lab.github.io/LenslessLearning/dataset.html).
3. Follow `README.md` inside the ZIP to reconstruct both images and generate their PSNR and SSIM report. Figure 2 shows `im2`.

The [v1.0.0 release notes](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/tag/v1.0.0) include the RTX 5090 results and the SHA-256 checksum for the ZIP.
