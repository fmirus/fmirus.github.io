---
layout: page
title: capacity of vector representations
description: How much information fits into a Vector Symbolic Architecture?
img: assets/img/projects/spa_power_representation_two_items.png
importance: 2
category: earlier research code
---

Vector Symbolic Architectures (VSAs) are cognitive modeling approaches that encode symbols and structures in high-dimensional vectors.
Similar to human short-term memory, the amount of information such a vector can hold is limited.
In this project, we analyze these limits for simple superposition and for structured representations that use convolutive powers to encode spatial information.
In two experiments, we find upper bounds for the number of concepts that can be stored in a single vector, depending only on the dimensionality of the vector space.

The [source code](https://github.com/fmirus/spa_capacity_analysis) accompanies our IJCNN 2020 paper _Analyzing the Capacity of Distributed Vector Representations to Encode Spatial Information_.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/spa_power_representation_one_item.png" title="one item" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/spa_power_representation_two_items.png" title="two items" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
