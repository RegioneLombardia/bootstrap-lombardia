---
layout: it25_docs
title: Chips
group: componenti
toc: true
---

Etichetta cliccabile che contiene brevi testi (tag) pe classificare, ordinare e filtrare contenuti e altri elementi.

## Hero

Aggiungendo la classe `it25-chip` si ottengono le chip conformi al {{ site.data.short.dsl }}.

#### Desktop
{% comment %}Example name: Chips Desktop{% endcomment %}
{% capture example %}
<div style="display: inline-flex">
  <div class="chip it25-chip chip-primary chip-lg chip-simple me-5">
    <span class="chip-label">#Text</span>
  </div>
  <div class="chip it25-chip chip-reverse chip-lg chip-simple">
    <span class="chip-label">#Text</span>
  </div>
</div>
{% endcapture %}{% include example.html content=example %}

La classe `chip-reverse` inverte i colori della chip primaria.

{% comment %}Example name: Chips Desktop sfondo primary{% endcomment %}
{% capture example %}
<div class="bg-primary p-3">
  <div class="chip it25-chip chip-outline chip-lg chip-simple me-5">
    <span class="chip-label">#Text</span>
  </div>
  <div class="chip it25-chip chip-reverse chip-lg chip-simple">
    <span class="chip-label">#Text</span>
  </div>
</div>
{% endcapture %}{% include example.html content=example %}


#### Mobile
{% comment %}Example name: Chips Mobile{% endcomment %}
{% capture example %}
<div style="display: inline-flex">
  <div class="chip it25-chip chip-primary chip-simple me-5">
    <span class="chip-label">#Text</span>
  </div>
  <div class="chip it25-chip chip-reverse chip-simple">
    <span class="chip-label">#Text</span>
  </div>
</div>
{% endcapture %}{% include example.html content=example %}


{% comment %}Example name: Chips Mobile sfondo primary{% endcomment %}
{% capture example %}
<div class="bg-primary p-3">
  <div class="chip it25-chip chip-outline chip-simple me-5">
    <span class="chip-label">#Text</span>
  </div>
  <div class="chip it25-chip chip-reverse chip-simple">
    <span class="chip-label">#Text</span>
  </div>
</div>
{% endcapture %}{% include example.html content=example %}



## Filtri

Aggiungendo anche la classe `chip-filter` si ottiene una chip filtro conforme al {{ site.data.short.dsl }}.

{% comment %}Example name: Chips Filtri{% endcomment %}
{% capture example %}
<div class="chip it25-chip chip-filter salert">
  <span class="chip-label">Text</span>
  <button  data-bs-dismiss='alert'>
    <svg class="icon"><use href="{{ site.baseurl }}/dist/svg/sprites.svg#it-close"></use></svg>
    <span class="visually-hidden">Elimina label</span>
  </button>
</div>
{% endcapture %}{% include example.html content=example %}
