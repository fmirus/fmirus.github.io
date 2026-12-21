---
layout: page
title: ROS interface for TORCS
description: Connecting The Open Racing Car Simulator to ROS
img: assets/img/projects/torcs_ros.png
importance: 5
category: earlier research code
---

A [ROS implementation](https://github.com/fmirus/torcs_ros) of the client and driver from the [TORCS](http://torcs.sourceforge.net/) SCR C++ client.

It works with a [patched version of TORCS 1.3.7](https://github.com/fmirus/torcs-1.3.7), which adds the [SCR patch](https://github.com/barisdemirdelen/scr-torcs-1.3.7) and sends the current game image to other applications via shared memory.

<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/torcs_ros.png" title="TORCS and ROS" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
