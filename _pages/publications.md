---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% assign papers = site.publications | sort: 'sort_key' | reverse %}
{% for paper in papers %}
## [{{ paper.title }}]({{ paper.url | relative_url }})

{{ paper.authors }} · *{{ paper.venue }}*, {{ paper.year }}.

{{ paper.excerpt }}

{% endfor %}
