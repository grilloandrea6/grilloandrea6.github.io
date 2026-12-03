---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 2
description: Embedded systems, FPGA acceleration and GPU infrastructure.
cv_pdf: /assets/pdf/Andrea-Grillo-CV.pdf
---

{% assign pdf_url = page.cv_pdf | relative_url %}
<p><a class="btn btn-primary" href="{{ pdf_url }}" download>Download CV (PDF)</a> <small class="ml-2">Updated December 2026</small></p>

<object class="d-none d-md-block" data="{{ pdf_url }}" type="application/pdf" width="100%" height="800" aria-label="Andrea Grillo’s CV">
  <a href="{{ pdf_url }}">Open Andrea Grillo’s CV (PDF)</a>
</object>
