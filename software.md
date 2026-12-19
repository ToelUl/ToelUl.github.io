---
title: "Software"
permalink: /software/
---
# Research software

These repositories are presented by scientific purpose rather than by GitHub activity metrics.

{% for item in site.data.software %}
## [{{ item.name }}]({{ item.url }})

{{ item.description }}

{% assign paper = site.publications | where: 'code_url', item.url | first %}
{% if paper %}
[Paper]({{ paper.url | relative_url }}){% if paper.release_url %} · [Release]({{ paper.release_url }}){% endif %}
{% endif %}

<span class="tags">{{ item.tags | join: " · " }}</span>
{% endfor %}
