---
layout: page
title: Differentiable 2D Gaussian Splatting
description: A differentiable 2D Gaussian splatting renderer in PyTorch, written from scratch.
img: assets/img/publication_preview/2dgs_thumb.jpg
importance: 1
---

A self-directed project (2026) to understand Gaussian splatting from first principles, starting with the 2D case: an image is represented as a sum
of anisotropic Gaussians, and their parameters are fitted by gradient descent through a differentiable renderer.

- **Forward model.** I derived the forward model of rotated anisotropic Gaussians in their local frames, which avoids inverting each covariance
  matrix.
- **Renderer.** A vectorized PyTorch implementation with adaptive density control, which adds and removes Gaussians during training.
- **Evaluation.** Benchmarked against a fixed-capacity baseline.

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/2dgs_progress.jpg" title="2D Gaussian splatting training progress" alt="Reconstruction after 0, 500, 1000, 1500 and 2000 steps, with the final error map" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Fitting an image with 2D Gaussians. Red dots mark the initial Gaussian centres; PSNR reaches 29.3 dB after 2000 steps. The last panel shows the
  per-pixel error.
</div>

**Code:** [Colab notebook](https://colab.research.google.com/drive/1tFwiD5BdJp77XM1tJYDNfpYoDEdfGkZ6?usp=sharing)
