---
layout: page
title: scenario execution
description: Scenario-based testing for ROS 2
img: assets/img/projects/scenario.gif
importance: 1
category: open source
---

I'm a co-author of [scenario execution](https://github.com/cps-test-lab/scenario-execution), an open-source library for scenario-based testing and reproducible experiments in robotics.

Scenario execution reads a scenario written in the generic scenario description language [OpenSCENARIO 2](https://www.asam.net/static_downloads/public/asam-openscenario/2.0.0/welcome.html), translates it into a [py_trees](https://py-trees.readthedocs.io/) behavior tree and executes it.
Separating the scenario definition from its implementation greatly reduces the manual effort of creating robotics scenarios.
The library is backend-agnostic: the same scenario runs in simulators such as [Gazebo](https://gazebosim.org/) or NVIDIA Isaac Sim and on physical robots, with minimal changes to the scenario file.
It can be used as a plain Python library, but it mainly targets [ROS 2](https://www.ros.org/).

The library is described in the preprint [Scenario Execution for Robotics](https://arxiv.org/abs/2409.07080).

<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/scenario.gif" title="scenario execution" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
