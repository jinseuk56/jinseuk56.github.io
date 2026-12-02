---
layout: page
title: 4D-STEM Processing and Visualization
description: Analysis and visualization tools for four-dimensional STEM datasets.
importance: 4
category: software
github: https://github.com/jinseuk56/4DSTEM_processing
img: assets/img/projects/4dstem-epie.png
giscus_comments: false
---

{% include project-gallery-styles.liquid %}
{% include project-repository-link.liquid %}

This repository contains tools and examples for processing four-dimensional scanning transmission electron microscopy (4D-STEM) data. They range from inspecting a stack of diffraction patterns to structural and phase-sensitive analysis. Such processing is usually necessary to retrieve specific materials information from 4D-STEM data, for example by radial profile transformation, dark-field imaging, or differential phase contrast imaging.

<h2 class="project-section-heading">Visual highlights</h2>

<div class="project-gallery">
  <div class="project-figure">
    {% include figure.liquid path="assets/img/projects/4dstem-epie.png" class="img-fluid rounded z-depth-1" alt="ePIE reconstruction of a test object after 3, 12, 21, and 30 iterations, with the modulus, the phase, and the probe beside the ground truth" caption="An ePIE ptychographic reconstruction of a test object after 3, 12, 21, and 30 iterations. The modulus (top row) and the phase (middle row) approach the ground truth on the right, and the probe (bottom row) is updated together with the object." %}
  </div>
  <div class="project-figure">
    {% include figure.liquid path="assets/img/projects/4dstem-drca-amorphous-rdf.png" class="img-fluid rounded z-depth-1" sizes="(min-width: 768px) 45vw, 95vw" alt="4D-STEM radial distribution function analysis of amorphous materials" caption="Investigation of local short-range and medium-range ordering in amorphous materials using radial distribution function (RDF) analysis." %}
  </div>
</div>

## Related research

- **J. Ryu**, _et al._, [Correlative study between the local atomic and electronic structures of amorphous carbon materials via 4D-STEM and STEM-EELS](https://doi.org/10.1063/5.0100925), _Applied Physics Letters_ (2022).
- Q. Zeng, _et al._, [A hierarchical shell locks and stabilizes perovskite nanocrystals with near-unity quantum yield](https://doi.org/10.1126/science.ady1370), _Science_ (2026).
