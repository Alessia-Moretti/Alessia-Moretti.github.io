---
layout: archive
title: "Conferences and Workshops"
permalink: /conferences/
author_profile: true
---

{% include base_path %}

{% assign entries = site.conferences | sort: "date" | reverse %}

{% for post in entries %}
  {% include archive-single.html %}
{% endfor %}
