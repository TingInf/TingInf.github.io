---
layout: page
permalink: /publications/
title: publications
description:
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->

<div class="publications">

<h2 class="bibliography">conference papers</h2>
{% bibliography --group_by none --query @inproceedings %}

<h2 class="bibliography">presentations</h2>
{% bibliography --group_by none --query @misc %}

</div>
