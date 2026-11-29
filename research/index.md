---
title: Research
nav:
  order: 1
  tooltip: Research directions of our lab!
---

# {% include icon.html icon="fa-solid fa-road" %}Research Directions

Each of our projects centers on one or more of three elements: the **robot**, the **algorithm** that drives the robot, or the **human** that interacts with the robot. You select an element below to sort our research accordingly.

{% include tags.html tags="robot, algorithm, human" %}

{% include search-info.html %}

{% include section.html %}

## Current

<div class="card-grid">
{% include list.html component="card" data="research" filter="group == 'current'" style="small" %}
</div>

{% include section.html %}

## Previous

<div class="card-grid">
{% include list.html component="card" data="research" filter="!group" style="small" %}
</div>
