---
layout: page
title: neuromorphic mobile manipulation
description: A pick-and-place task in spiking neural networks
img: assets/img/projects/omnibot_run.png
importance: 3
category: earlier research code
---

In a collaboration between the Neuroscientific System Theory group at TUM and the [Computational Neuroscience Research Group](http://compneuro.uwaterloo.ca/) at the University of Waterloo, we used the neural simulator [Nengo](https://www.nengo.ai/) to implement a pick-and-place task for a mobile robot manipulator entirely in spiking neural networks.

Details are in the [paper](https://www.sciencedirect.com/science/article/pii/S1389041717300955) in Cognitive Systems Research; the source code is on [GitHub](https://github.com/fmirus/nst_omni_sort).

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/omnibot_sysarch.png" title="system architecture" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/omnibot_run.png" title="robot run" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
