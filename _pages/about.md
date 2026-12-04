---
permalink: /
layout: archive
title: "About me"
excerpt: "Yu Ji studies human-computer interaction, using computer vision, natural language processing, and agentic workflows to design interactive systems."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I'm Yu Ji. My research at Santa Clara University focuses on human-computer interaction (HCI). I use advances in computer vision and natural language processing to build systems that can respond to what people see and say. I also explore agentic workflows, where an AI system carries out a task in stages. I'm interested in where people can step in, revise a choice, or steer the next step.

## Selected Research

{% assign instapose = site.publications | where: "permalink", "/publications/instapose/" | first %}

### [{{ instapose.title }}]({{ instapose.url | relative_url }})

{{ instapose.authors }}<br>
*ICCV Workshops {{ instapose.year }}*

[Paper (PDF)]({{ instapose.paper_url }}) · [GitHub (Dataset)]({{ instapose.repository_url }})

InstaPose retrieves photographs from similar scenes and suggests a range of poses to try while framing a shot.

## Earlier work

Before working on photography, I studied how visual information can help identify altered words in video descriptions. I also explored how convolutional and recurrent networks classify news articles. [View my publications](/publications/).
