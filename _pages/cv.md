---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download CV (PDF)](/files/cv.pdf)

Education
======
* M.A. in Economics, Universidad de San Andrés, in progress (coursework completed)
* B.A. in Economics, Universidad Nacional del Nordeste, 2023


Experience
======
* 2024 – present: **Research Assistant / Consultant**, CAF – Development Bank of Latin America
  and the Caribbean, Buenos Aires
  * Econometric analysis of household survey microdata for the Economic and Development Report
  * Research papers and policy briefs on demographic transitions and labor markets in the region

* 2024: **Data and Policy Analyst**, PUNTO Labs, Buenos Aires
  * Quantitative analysis of energy transition, decarbonisation and regional development policy

* 2021 – 2022: **Data Analyst**, Provincial Institute of Statistics and Data Science (IPECD), Chaco
  * Administrative and survey datasets processed to produce statistical reports for provincial
    government planning

Working Papers
======
<ul>{% for post in site.publications reversed %}{% if post.category == 'workingpapers' %}
  {% include archive-single-cv.html %}
{% endif %}{% endfor %}</ul>

Policy Papers
======
<ul>{% for post in site.publications reversed %}{% if post.category == 'policy' %}
  {% include archive-single-cv.html %}
{% endif %}{% endfor %}</ul>

Earlier Work
======
<ul>{% for post in site.publications reversed %}{% if post.category == 'earlier' %}
  {% include archive-single-cv.html %}
{% endif %}{% endfor %}</ul>

Fellowships, Honors and Awards
======
* Scholarship for Graduate Studies, Universidad de San Andrés, March 2023
Teaching
======
<ul>{% for post in site.teaching reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>
