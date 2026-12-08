---
title: Random
permalink: /random/
---
# Random

Off the clock. Things I find interesting, random thoughts, and the occasional meme. Mostly security-adjacent, but no promises.

{% assign items = site.random | sort: "date" | reverse %}
<ul class="post-list">
{% for item in items %}
  <li>
    <span class="date">{{ item.date | date: "%Y-%m-%d" }}</span>
    <a href="{{ item.url | relative_url }}">{{ item.title }}</a>
  </li>
{% endfor %}
</ul>
