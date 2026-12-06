---
layout: page
permalink: /publications/
title: publications
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->

<div class="publications">

<h2 class="bibliography">Preprint</h2>
{% bibliography --group_by none --query @*[abbr=arXiv] %}

{% bibliography --query @*[abbr!=arXiv] %}

</div>
