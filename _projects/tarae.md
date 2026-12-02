---
layout: page
title: "TARAE Project"
description: An open-source, cross-platform agentic suite for multimodal electron-microscopy characterization.
importance: 1
category: research
img: assets/img/projects/TARAE-idea.png
giscus_comments: false
---

{% include project-gallery-styles.liquid %}

TARAE (Task-Aware Research and Analysis Environment for Electron Microscopy) is open-source, cross-platform research software in which an AI agent takes part in the scientific analysis of electron microscopy data. The name is also the Korean word *tarae*, a skein of neatly wound thread, which stands for gathering intertwined multimodal data and putting them in order.

In TARAE, microscopy data, the results processed from them, and the relationships between them are kept in one workspace, together with their scientific context. The agent reads this workspace, turns the researcher’s question into an analysis plan, runs the plan with TARAE’s tools, and returns the results with the evidence that supports them. TARAE is therefore more than vendor-independent software that replaces proprietary viewers. It makes electron microscopy analysis reproducible and easier to scale, and it is a step toward autonomous characterization.

<h2 class="project-section-heading">Visual highlights</h2>

<div class="project-gallery">
  <div class="project-figure">
    {% include figure.liquid path="assets/img/projects/TARAE-idea.png" class="img-fluid rounded z-depth-1" sizes="(min-width: 768px) 45vw, 95vw" zoomable=true alt="TARAE's three roles: the researcher, the AI agent in its own sandbox, and TARAE on the researcher's computer, with the dialogue, requests, and results that pass between them" caption="The AI agent reasons and plans in its own sandbox, TARAE computes every step and keeps the record, and the researcher judges." %}
  </div>
  <div class="project-figure">
    {% include figure.liquid path="assets/img/projects/TARAE-ladder.png" class="img-fluid rounded z-depth-1" sizes="(min-width: 768px) 45vw, 95vw" zoomable=true alt="A four-step ladder from the researcher doing everything to the agent going from the question to the conclusion alone, under the outlook that autonomous experiments and autonomous characterization together make autonomous microscopy" caption="A ladder toward autonomous microscopy. Today the agent plans and runs the analysis and the researcher approves each decision; on request, the agent decides and runs by itself and the researcher reviews the result. Autonomous characterization is the next step." %}
  </div>
</div>
