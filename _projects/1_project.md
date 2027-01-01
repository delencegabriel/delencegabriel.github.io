---
layout: page
title: MoH-ParT
description: Sparse mixture-of-heads transformer for jet tagging at the LHC (2026)
importance: 1
category: research
---

Jet tagging at the Large Hadron Collider requires models that deliver high classification accuracy under strict latency and computational constraints. MoH-ParT, the Mixture-of-Heads Particle Transformer, extends the Particle Transformer architecture by dynamically activating a sparse subset of attention heads per input, reducing theoretical attention FLOPs by up to 75% while preserving ROC AUC comparable to the dense baseline.

It was evaluated across four benchmark jet-tagging datasets: Quark-Gluon, TopLandscape, JetNet, and JetClass. Analysis of expert usage reveals an emergent partitioning of physical regimes without explicit supervision, aligning with known jet substructure characteristics.

Developed as part of my doctoral research with the Artificial Intelligence Imaging Group (AIIG) at the University of Puerto Rico at Mayagüez, and published in the *Journal of Instrumentation* in November 2026.

**Publication:** [doi:10.1088/1748-0221/21/11/P11017](https://doi.org/10.1088/1748-0221/21/11/P11017)
