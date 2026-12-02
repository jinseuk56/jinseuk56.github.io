---
layout: page
title: PTYKOR Project
description: A physics-informed reconstruction framework targeting high depth resolution with multi-tilt electron ptychography.
importance: 2
category: research
img: assets/img/projects/PTYKOR_main.PNG
giscus_comments: false
---

{% include project-gallery-styles.liquid %}

PTYKOR is the software behind the research project *Physics-Informed Deep Generative 3D Electron Ptychography for Achieving Single-Atomic-Layer Depth Resolution*. The project is supported by the Basic Science Research Program through the National Research Foundation of Korea (NRF), funded by the Ministry of Education, from 1 September 2026 to 31 August 2029.

Conventional electron tomography needs a high-dose tilt series over a wide range of angles, so it is difficult to apply to thin, two-dimensional, or beam-sensitive materials. This project instead combines differentiable multislice electron ptychography, 4D-STEM measurements at a few small tilt angles, virtual depth scanning, and a deep generative prior. The generative prior fills in the information that such a narrow tilt range leaves out (the missing wedge), and the ptychographic forward model constrains and verifies what it fills in. The target is a depth resolution of 5 Å or better.

<h2 class="project-section-heading">Visual highlights</h2>

<div class="project-gallery">
  <div class="project-figure">
    {% include figure.liquid path="assets/img/projects/PTYKOR_main.PNG" class="img-fluid rounded z-depth-1" sizes="(min-width: 768px) 45vw, 95vw" alt="PTYKOR research objective, methods, agent-assisted workflow, and three-year roadmap" caption="PTYKOR combines multi-tilt 4D-STEM, multislice ptychographic reconstruction, virtual depth scanning, and physics-informed AI." %}
  </div>
  <div class="project-figure">
    {% include figure.liquid path="assets/img/projects/PTYKOR_preliminary_result.PNG" class="img-fluid rounded z-depth-1" sizes="(min-width: 768px) 45vw, 95vw" alt="Preliminary PTYKOR ePIE reconstructions of a twisted WSe2 bilayer and a gold nanoparticle" caption="Preliminary ptychographic reconstructions of a twisted WSe2 bilayer and a gold nanoparticle, made with the current single-slice and multislice workflows based on the classical ePIE algorithm." %}
  </div>
</div>
