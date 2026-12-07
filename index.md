---
title: Home
---
<section class="hero">
<p class="whoami"><span class="prompt">~$</span> whoami</p>
<h1>{{ site.author.name }}</h1>
<p class="lead">{{ site.tagline }}</p>
</section>

I investigate threats for a living: triaging alerts, hunting in Microsoft Sentinel with KQL, and working out what really happened from the evidence. Outside work I play CTFs to keep sharp.

This site is where I write up what I learn: detection ideas, hunting queries, investigation lessons, and CTF walkthroughs.

## Latest posts
{% assign latest = site.posts | slice: 0, 5 %}
{% include post-list.html posts=latest %}

[See all posts →](/blog/)
