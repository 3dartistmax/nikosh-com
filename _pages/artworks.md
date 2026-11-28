---
title: "Gallery"
permalink: /artworks/
layout: single
---

<label class="artwork-filter__label" for="artwork-filter">Search the gallery</label>
<input id="artwork-filter" class="artwork-filter" type="search" placeholder="Search by title or description..." aria-label="Search the gallery">

<div class="artwork-grid" id="artwork-grid">
{% assign artworks_by_date = site.artworks | sort: "date" | reverse %}
{% for artwork in artworks_by_date %}
  <figure class="artwork-card" data-artwork-search="{{ artwork.title | append: ' ' | append: artwork.description | downcase | escape }}">
    {% if artwork.image %}
    <a href="{{ artwork.image | relative_url }}" class="artwork-card__link" data-lightbox>
      <img src="{{ artwork.image | relative_url }}" alt="{{ artwork.title }}">
    </a>
    {% endif %}
    <figcaption>
      <a href="{{ artwork.url | relative_url }}"><strong>{{ artwork.title }}</strong></a>
      {% if artwork.description %}<br><small>{{ artwork.description }}</small>{% endif %}
      {% if artwork.date %}<br><small>{{ artwork.date | date: "%B %d, %Y" }}</small>{% endif %}
    </figcaption>
  </figure>
{% endfor %}
</div>
<p id="artwork-empty" class="notice" hidden>No artwork found.</p>
