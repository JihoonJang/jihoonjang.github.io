---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download CV](/CV/CV.pdf)

Education
======
* Ph.D. in Computer Science and Engineering, Seoul National University, South Korea, Aug. 2020 - Feb. 2026
  * Advisor: Professor Kunsoo Park
  * Dissertation: *Efficient Enumeration and Search of Relaxed Cliques*
* B.S. in Computer Science and Engineering, Sogang University, South Korea, Feb. 2016 - Aug. 2020
  * Overall GPA: 3.92/4.3, Summa Cum Laude

Research interests
======
* Large-scale graph analytics
* Cohesive subgraph mining, including clique, k-defective clique, and k-plex problems
* Subgraph matching
* Vector databases and high-dimensional indexing

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>

Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Honors
======
* Merit-based scholarship, Seoul National University, Aug. 2021
* Honors Scholarship for Academic Excellence, Sogang University, Feb. 2016
