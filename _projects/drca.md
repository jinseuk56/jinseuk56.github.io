---
layout: page
title: DR-Assisted Cluster Analysis
description: Unsupervised feature extraction from high-dimensional microscopy data.
importance: 2
category: software
github: https://github.com/jinseuk56/drca
img: assets/img/projects/drca-workflow.png
giscus_comments: false
---

{% include project-gallery-styles.liquid %}
{% include project-repository-link.liquid %}

DRCA is a Python toolkit for extracting features from multidimensional microscopy data. It combines dimensionality reduction with unsupervised clustering, so spatially resolved patterns can be found without predefined labels.

<h2 class="project-section-heading">Visual highlights</h2>

<div class="project-gallery">
  <div class="project-figure">
    {% include figure.liquid path="assets/img/projects/drca-workflow.png" class="img-fluid rounded z-depth-1" alt="DRCA dimensionality reduction and clustering workflow" caption="DRCA applies linear or nonlinear dimensionality reduction and then density-based clustering, which makes a complex microscopy dataset easier to explore." %}
  </div>
  <div class="project-figure">
    {% include figure.liquid path="assets/img/projects/drca-plasmon-eels.png" class="img-fluid rounded z-depth-1" alt="DRCA application to plasmonic EELS data" caption="DRCA separates and maps spatially overlapping plasmonic features in EELS data." %}
  </div>
</div>

## Related research

- **J. Ryu**, _et al._, [Dimensionality reduction and unsupervised clustering for EELS-SI](https://doi.org/10.1016/j.ultramic.2021.113314), _Ultramicroscopy_ (2021).
