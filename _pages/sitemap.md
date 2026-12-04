---
layout: archive
title: "Sitemap"
permalink: /sitemap/
---

- [About me](/)
- [Academic background](/cv/)
- [Publications](/publications/)
{% assign papers = site.publications | sort: 'sort_key' | reverse %}{% for paper in papers %}
  - [{{ paper.title }}]({{ paper.url | relative_url }}){% endfor %}
