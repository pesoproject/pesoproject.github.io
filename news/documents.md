---
title: Documents
description: Annual reports, E4S release notes, papers, and other PESO publications.
section_tag: Updates
layout: page
permalink: /news/documents
---

<div class="log">
{% for item in site.data.news %}
{% if item.category == 'document' %}
<div class="log-row"><span class="log-date mono">{{ item.date }}</span>{% if item.link %}<a href="{{ item.link }}">{{ item.title }}</a>{% else %}<span>{{ item.title }}</span>{% endif %}</div>
{% endif %}
{% endfor %}
</div>
