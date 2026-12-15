---
# title: Little Black Book
layout: layout.html
heroImg: /assets/chisenhale-hero.webp
---

## Welcome to Chisenhale Primary School’s Little Black Book.

Created by the school’s PTA, its aim is to both promote local businesses to our community and raise funds for the school.

Want to be featured? Get in touch at {% obfuscate"chisenhalelbb@gmail.com" %}

## Sponsors

<section>
{% for item in collections.sponsors %}
<a href="{{ item.url }}" data-slug="{{ item.fileSlug }}">
<article>
    <img src="{{item.data.heroImg}}" alt=""/>
    <h1>{{ item.data.title }}{% if item.data.offer %} <span aria-label="Special offer"{% if item.data.offerEndDate %} data-offer-end-date="{{ item.data.offerEndDate | date: '%Y-%m-%d', 'UTC' }}" hidden{% endif %}>✨️</span>{% endif %}</h1>
    {% if item.data.strapline %}<p>{{ item.data.strapline }}</p> {% endif %}
</article>
</a>
{% endfor %}
</section>
