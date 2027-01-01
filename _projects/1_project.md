---
layout: page
title: MoH-ParT
description: Sparse Mixture-of-Heads Transformers for Robust and Efficient Jet Tagging (2026)
importance: 1
category: research
---

Jet tagging at the Large Hadron Collider requires models that deliver high classification accuracy under strict latency and computational constraints. MoH-ParT, the Mixture-of-Heads Particle Transformer, extends the Particle Transformer architecture by dynamically activating a sparse subset of attention heads per input, reducing theoretical attention FLOPs by up to 75% while preserving ROC AUC comparable to the dense baseline.

<div class="row justify-content-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/moh-part.png" title="Mixture-of-heads routing" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Mixture-of-heads routing with shared and jet-dependent sparse attention. Illustrative configuration: k = 2 routed heads with routed ratio r = 0.50.
</div>

It was evaluated across four benchmark jet-tagging datasets: Quark-Gluon, TopLandscape, JetNet, and JetClass. Analysis of expert usage reveals an emergent partitioning of physical regimes without explicit supervision, aligning with known jet substructure characteristics.

Developed as part of my doctoral research with the Artificial Intelligence Imaging Group (AIIG) at the University of Puerto Rico at Mayagüez, and published in the *Journal of Instrumentation* in November 2026.

**Publication:** [doi:10.1088/1748-0221/21/11/P11039](https://doi.org/10.1088/1748-0221/21/11/P11039)

**Accepted manuscript:** [PDF](/assets/pdf/moh-part-accepted-manuscript.pdf)

*This is the Accepted Manuscript version of an article accepted for publication in Journal of Instrumentation. IOP Publishing Ltd is not responsible for any errors or omissions in this version. The Version of Record is available online at the DOI above.*
