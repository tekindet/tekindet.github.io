---
layout: default
title: Home
---

<ul class="post-list">
{% for post in site.posts %}
  <li>
    <span class="post-meta">{{ post.date | date: "%B %-d, %Y" }}</span>
    <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    <div class="post-excerpt">
      {{ post.excerpt | strip_html | truncate: 200 }}
    </div>
  </li>
{% endfor %}
</ul>
