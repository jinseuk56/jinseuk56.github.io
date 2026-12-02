---
layout: page
title: Data-driven and AI-assisted Microscopy Analysis
description: Data-driven methods that extract spectral, structural, and compositional information from high-dimensional microscopy data.
importance: 3
category: research
img: assets/img/projects/1d-cae-architecture.png
giscus_comments: false
---

{% include project-gallery-styles.liquid %}

Transmission electron microscopes (TEM) now produce large, high-dimensional datasets, such as three-dimensional spectrum images and four-dimensional scanning transmission electron microscopy (4D-STEM) scans. At each probe position, the detector records a spectrum with thousands of energy channels or a diffraction pattern with tens of thousands of pixels. These datasets are difficult to interpret because the signal-to-noise ratio is limited, particularly at low dose, and because conventional analysis is computationally demanding and depends on the analyst’s judgment. I develop data-driven methods that make these datasets easier to interpret while keeping the results connected to the underlying physics.

<h2 class="project-section-heading">Visual highlights</h2>

<div class="project-gallery">
  <div class="project-figure">
    {% include figure.liquid path="assets/img/projects/drca-workflow.png" class="img-fluid rounded z-depth-1" sizes="(min-width: 768px) 45vw, 95vw" alt="DRCA workflow from high-dimensional microscopy data to clustered features" caption="Dimensionality reduction followed by clustering turns multidimensional microscopy data into feature maps that can be interpreted." %}
  </div>
  <div class="project-figure">
    {% include figure.liquid path="assets/img/projects/4dstem-nmf-analysis.png" class="img-fluid rounded z-depth-1" sizes="(min-width: 768px) 45vw, 95vw" alt="Non-negative matrix factorization analysis of 4D-STEM data" caption="Non-negative matrix factorization extracts interpretable components from 4D-STEM data." %}
  </div>
  <div class="project-figure">
    {% include figure.liquid path="assets/img/projects/1d-cae-architecture.png" class="img-fluid rounded z-depth-1" sizes="(min-width: 768px) 45vw, 95vw" alt="Architecture of a one-dimensional convolutional autoencoder for spectrum data" caption="A one-dimensional convolutional autoencoder learns a compact representation of microscopy spectra." %}
  </div>
</div>

## Selected outputs

- **J. Ryu**, _et al._, [Dimensionality reduction and unsupervised clustering for EELS-SI](https://doi.org/10.1016/j.ultramic.2021.113314), _Ultramicroscopy_ (2021).
- J. Jo, **J. Ryu**, _et al._, [Direct three-dimensional observation of the plasmonic near-fields of a nanoparticle with circular dichroism](https://doi.org/10.1021/acsnano.4c10677), _ACS Nano_ (2024).
- **J. Ryu**, _et al._, [Resolving nanoscale heterogeneities in lead halide perovskites through low dose concurrent 4D-STEM-EDX mapping](https://doi.org/10.1002/adma.74382), _Advanced Materials_ (2026).
