# diffusercam-le-admm-u-dfct
Inference code and trained weights for reproducing the DiffuserCam example with Le-ADMM-U + DFCT.

## Reconstruct the Figure 2 example

1. Download and extract [DiffuserCam-reader-example.zip (v1.0.0)](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/download/v1.0.0/DiffuserCam-reader-example.zip). The ZIP contains the inference code, weights and step-by-step instructions.
2. Obtain the measurements and reference images for `im2` and `im3`, together with the measured `psf.tiff`, from the [Waller Lab DiffuserCam dataset](https://waller-lab.github.io/LenslessLearning/dataset.html).
3. Follow `README.md` inside the ZIP to reconstruct both images and generate their PSNR and SSIM report. Figure 2 shows `im2`.

The [v1.0.0 release notes](https://github.com/zheyuanhan1990/diffusercam-le-admm-u-dfct/releases/tag/v1.0.0) include the RTX 5090 results and the SHA-256 checksum for the ZIP.
