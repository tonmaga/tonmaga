# Bluemerce — website

Statische marketingwebsite voor Bluemerce, een online marketingbureau. Gebouwd met vanilla HTML, CSS en JavaScript — geen build-stap of framework nodig.

## Structuur

```
index.html                  Home
diensten.html                Diensten (SEO, SEA, social, content, webdesign, automation)
cases.html                   Cases / resultaten
over-ons.html                Over ons / team
contact.html                 Contactformulier + FAQ
privacy.html                 Privacyverklaring (concept)
algemene-voorwaarden.html    Algemene voorwaarden (concept)
404.html                     Foutpagina
css/style.css                Volledig designsysteem (kleuren, typografie, componenten)
js/main.js                   Interacties: mobiel menu, scroll-animaties, tellers, FAQ, formulier
robots.txt / sitemap.xml     Basis SEO-configuratie
```

## Lokaal bekijken

Geen build nodig — open `index.html` direct in de browser, of start een lokale server:

```bash
python3 -m http.server 8000
```

en ga naar `http://localhost:8000`.

## Voor livegang nog te doen

- **Contactformulier**: verstuurt momenteel niets — er is geen backend. Koppel het formulier (`#contact-form` in `contact.html`) aan een formulierdienst (bijv. Formspree, Netlify Forms) of eigen backend.
- **Testimonials & teamleden**: de namen, bios en avatars op de homepage en `over-ons.html` zijn placeholders. Vervang door echte klantcitaten (met toestemming) en teamfoto's.
- **Cases**: de merknamen en resultaten in `cases.html` zijn fictieve voorbeelden ter illustratie van de opmaak. Vervang door echte, geverifieerde klantresultaten.
- **Bedrijfsgegevens**: adres, telefoonnummer en KvK/btw-gegevens zijn placeholders — pas aan in alle footers en op de contactpagina.
- **Juridische pagina's**: `privacy.html` en `algemene-voorwaarden.html` zijn conceptteksten. Laat ze controleren door een jurist.
- **Domeinverwijzingen**: `sitemap.xml`, `robots.txt` en de `canonical`/`og:url` meta-tags verwijzen naar `https://www.bluemerce.nl` — controleer dit bij het live zetten.
- **Analytics**: er is nog geen analytics/tag manager ingebouwd. Voeg toe indien gewenst.

## Deployen

De site is volledig statisch en kan direct gehost worden op elk platform dat statische bestanden serveert, bijvoorbeeld Netlify, Vercel, GitHub Pages of een reguliere webhost.
