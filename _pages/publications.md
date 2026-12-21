---
layout: page
permalink: /publications/
title: publications
description: Papers, preprints and theses in reverse chronological order, followed by patents.
nav: true
nav_order: 3
---

<!-- _pages/publications.md -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography --file papers %}

</div>

## patents

<div class="publications">

{% bibliography --file patents --group_by none %}

</div>
