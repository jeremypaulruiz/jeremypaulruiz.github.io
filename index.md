---
title: Home
---
<section class="hero">
<p class="whoami"><span class="prompt">~$</span> whoami</p>
<h1>{{ site.author.name }}</h1>
<p class="lead">{{ site.tagline }}</p>
</section>

<!-- PLACEHOLDER: 2–3 sentences about where you are in your journey -->
I'm documenting my path into cybersecurity in public: the labs I build, the CTFs I play, the certs I study for, and the things I break (and fix) along the way.

## Latest posts
{% assign latest = site.posts | slice: 0, 5 %}
{% include post-list.html posts=latest %}

[See all posts →](/blog/)
