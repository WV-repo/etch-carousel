# Embla-carousel voor Etch — gedeelde asset

Herbruikbaar carousel-script voor Etch-sites. Eén keer hosten, op elke klantsite gebruiken.

**Bron:** [SnippetNest — Building Reusable, Accessible Carousels in Etch with Embla](https://snippetnest.com/tutorial/building-reusable-accessible-carousels-in-etch-with-embla/).
Het bestand is ongewijzigd overgenomen.

## Belangrijk: dit is een ES-module

Twee dingen die vaak misgaan:

1. **Laden als `type="module"`.** Regel 47 is een top-level `import`; in een klassiek
   `<script>` gooit dat een syntaxfout.
2. **`initEmblaCarousel` is niet globaal.** Het is de enige export van de module en wordt
   nergens aan `window` gehangen. De aanroep moet dus ín een module staan, met een `import`.

## Live URL

```
https://cdn.jsdelivr.net/gh/WV-repo/etch-carousel@v1.0.0/embla-carousel-init.js
```

Repo: https://github.com/WV-repo/etch-carousel (publiek — vereist voor jsDelivr).
Geverifieerd 2026-08-08: `application/javascript` + `Access-Control-Allow-Origin: *`.

**Pin altijd op een tag.** Nieuwe versie nodig? Commit, tag (`v1.1.0`), en zet die tag in de
URL van de site die je wilt bijwerken. Zo verandert er nooit iets op een site die je niet
aanraakt. Gebruik `@main` niet.

## Hosting — eisen en opties

Een module wordt altijd met CORS opgehaald. De host moet dus:

- `Content-Type: application/javascript` (of `text/javascript`) sturen
- bij cross-origin gebruik `Access-Control-Allow-Origin` sturen
- HTTPS zijn

Gemeten op 2026-08-08:

| Host | Content-Type | CORS | Bruikbaar |
|---|---|---|---|
| `raw.githubusercontent.com` | `text/plain` + `nosniff` | `*` | **Nee** — browser weigert uit te voeren |
| `snippetnest.com` (de originele download) | `application/javascript` | *ontbreekt* | **Nee** cross-origin |
| `cdn.jsdelivr.net/gh/...` | `application/javascript` | `*` | Ja |
| Eigen domein / child theme | zelf in te stellen | n.v.t. bij same-origin | Ja |

**Voor één site:** in het child theme zetten. Same-origin, geen CORS, geen externe partij.

**Voor meerdere sites:** één gedeelde URL op een domein dat je zelf beheert (bv.
`webvorm.nl/assets/embla-carousel-init.js`), Cloudflare Pages/R2, of een publieke GitHub-repo
via jsDelivr. Bij jsDelivr: **pin op een tag of commit-hash**, niet op `@main` — anders
verandert elke klantsite mee zodra je iets pusht.

## Gebruik

Markup (viewport + container + slides). `role` en `aria-label` zijn jouw
verantwoordelijkheid — het script zet die bewust niet, omdat alleen jij weet wat de carousel
voorstelt:

```html
<div class="mijn-carousel" role="region" aria-label="Onze opdrachtgevers">
  <ul class="embla__container" role="list">
    <li class="embla__slide">…</li>
  </ul>
</div>
```

Een `<ul>`/`<li>` mag: Embla zoekt op class, niet op elementtype, dus de lijstsemantiek blijft.

Init, via WPCodeBox (PHP-snippet) of een andere plek die een module kan uitvoeren:

```php
add_action('wp_footer', function () {
    $src = 'https://…/embla-carousel-init.js';
    ?>
    <script type="module">
      import { initEmblaCarousel } from '<?php echo esc_url($src); ?>';
      document.querySelectorAll('.mijn-carousel').forEach((el) => {
        initEmblaCarousel(el, { loop: true, autoScroll: true, autoScrollSpeed: 1 });
      });
    </script>
    <?php
}, 100);
```

`querySelectorAll` en niet een selector-string: een string initialiseert alleen het eerste
element, wat misgaat zodra een component vaker op de pagina staat.

Vereiste CSS (site-breed, één keer):

```css
section:has([class*="embla"]) { overflow-x: clip; }
.embla__container {
  display: flex;
  touch-action: pan-y pinch-zoom;
  cursor: grab;
}
.embla__container:active { cursor: grabbing; }
```

Configuratie-opties (loop, autoplay, autoScroll, slidesVisible, mobileOnly, knoppen, dots)
staan in de tutorial.

## Externe afhankelijkheid

Ook als je dit bestand zelf host, haalt het Embla tijdens het laden op bij **jsDelivr** —
regel 47 voor de kern, regel 502 voor de auto-scroll plugin, regel 516 voor autoplay. Wil je
helemaal geen extern CDN, dan moet Embla lokaal mee en moeten die imports naar je eigen pad
wijzen.


