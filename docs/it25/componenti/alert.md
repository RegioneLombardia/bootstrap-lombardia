---
layout: it25_docs
title: Alert
group: componenti
toc: true
---

<style>
  /* Style override for Documentation purposes */
  .test-docs .notification {
    position: static;
    top: auto;
    bottom: auto;
    right: auto;
    left: auto;
    transform: none;
    display: block;
  }
  .test-docs .notification.dismissable {
    position: relative;
  }
  .test-desktop, .test-animation {
    width: 100%;
    height: 500px;
    background: #fafafa;
    border: 1px solid #eee;
    position: relative;
    overflow: hidden;
  }
  .test-desktop .notification {
    position: absolute;
    display: block;
  }
</style>

Breve messaggio di testo con uno stile grafico distintivo, utile per avvisare gli utenti di un evento o di un'azione che richiede la loro attenzione.


## Desktop + Mobile

{% comment %}Example name: Notifiche (alias alert){% endcomment %}
{% capture example %}
<div class="container test-docs">
  <div class="row">
    <div class="col-12 col-md-6 mb-4">
      <p class="mb-4"><strong>Successo</strong></p>
      <div class="notification it25-alert with-icon success dismissable" role="alert" aria-labelledby="not2dms-title" id="not2dms">
        <h2 id="not2dms-title" class="h5 "><svg class="icon icon-sm me-1"><use href="{{ site.baseurl }}/dist/svg/sprites.svg#it-check-circle"></use></svg>Titolo notifica</h2>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor…</p>
        <button type="button" class="btn notification-close">
          <svg class="icon"><use href="{{ site.baseurl }}/dist/svg/sprites.svg#it-close"></use></svg>
          <span class="visually-hidden">Chiudi notifica: Titolo notifica</span>
        </button>
      </div>
    </div>
    <div class="col-12 col-md-6">
      <p class="mb-4"><strong>Attenzione</strong></p>
      <div class="notification it25-alert with-icon warning dismissable" role="alert" aria-labelledby="not2dms-title" id="not2dms">
        <h2 id="not2dms-title" class="h5 "><svg class="icon icon-sm me-1"><use href="{{ site.baseurl }}/dist/svg/sprites.svg#it-warning-circle"></use></svg>Titolo notifica</h2>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor…</p>
        <button type="button" class="btn notification-close">
          <svg class="icon"><use href="{{ site.baseurl }}/dist/svg/sprites.svg#it-close"></use></svg>
          <span class="visually-hidden">Chiudi notifica: Titolo notifica</span>
        </button>
      </div>
    </div>
  </div>
  <div class="row">
    <div class="col-12 col-md-6 mb-4">
      <p class="mb-4"><strong>Errore</strong></p>
      <div class="notification it25-alert with-icon error dismissable" role="alert" aria-labelledby="not2dms-title" id="not2dms">
        <h2 id="not2dms-title" class="h5 "><svg class="icon icon-sm me-1"><use href="{{ site.baseurl }}/dist/svg/sprites.svg#it-error"></use></svg>Titolo notifica</h2>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor…</p>
        <button type="button" class="btn notification-close">
          <svg class="icon"><use href="{{ site.baseurl }}/dist/svg/sprites.svg#it-close"></use></svg>
          <span class="visually-hidden">Chiudi notifica: Titolo notifica</span>
        </button>
      </div>
    </div>
    <div class="col-12 col-md-6">
      <p class="mb-4"><strong>Info</strong></p>
      <div class="notification it25-alert with-icon info dismissable" role="alert" aria-labelledby="not2dms-title" id="not2dms">
        <h2 id="not2dms-title" class="h5 "><svg class="icon icon-sm me-1"><use href="{{ site.baseurl }}/dist/svg/sprites.svg#it-info-circle"></use></svg>Titolo notifica</h2>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor…</p>
        <button type="button" class="btn notification-close">
          <svg class="icon"><use href="{{ site.baseurl }}/dist/svg/sprites.svg#it-close"></use></svg>
          <span class="visually-hidden">Chiudi notifica: Titolo notifica</span>
        </button>
      </div>
    </div>
  </div>
</div>
{% endcapture %}{% include example.html content=example class="no_toc_section" %}


## Posizionamento

Desktop e tablet: in basso a sinistra.  
Mobile: in alto al centro (restringere la finestra per verificare)

{% comment %}Example name: Posizione predefinita{% endcomment %}
{% capture example %}
<div class="container test-desktop">
  <div class="notification it25-alert with-icon success dismissable" role="alert" aria-labelledby="not2dms-title" id="not2dms">
    <h2 id="not2dms-title" class="h5 "><svg class="icon icon-sm me-1"><use href="{{ site.baseurl }}/dist/svg/sprites.svg#it-check-circle"></use></svg>Titolo notifica</h2>
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor…</p>
    <button type="button" class="btn notification-close">
      <svg class="icon"><use href="{{ site.baseurl }}/dist/svg/sprites.svg#it-close"></use></svg>
      <span class="visually-hidden">Chiudi notifica: Titolo notifica</span>
    </button>
  </div>
</div>
{% endcapture %}{% include example.html content=example class="no_toc_section" %}


## Utilizzo delle classi
La classe `it25-alert` condiziona solo l'aspetto e il posizionamento predefinito.  
Questo componente *alert* specifico per Regione Lombardia, si basa sul componente **[Notifiche]({{ site.baseurl }}/docs/componenti/notifiche/)**,


{% capture callout %}
## {{ site.data.short.dt }}
Per ulteriori dettagli sulle caratteristiche e l'attivazione delle funzionalità del componente, si consultino le voci:  
**[{{ site.data.short.dtl1 }}{{ site.baseurl }}{{ site.data.short.dtl2 }}
Notifiche]({{ site.baseurl }}/docs/componenti/notifiche/)**  
**[{{ site.data.short.dtl1 }}{{ site.baseurl }}{{ site.data.short.dtl2 }}
Attivazione tramite codice]({{ site.baseurl }}/docs/componenti/notifiche/#attivazione-tramite-codice)**
{% endcapture %}{% include callout.html content=callout type="info" %}
