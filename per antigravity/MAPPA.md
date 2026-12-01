# Mappa del progetto

Radice = cartella del sito. Ultimo commit su `main` al momento del passaggio: `6dd2b2b` (9 settembre 2026), ombre dei pulsanti del curriculum.

## Da leggere per primi

| File | Ruolo |
| --- | --- |
| `per antigravity/` | Questo passaggio |
| `.cursor/rules/local-preview-then-deploy.mdc` | Locale, Chrome, poi chiedi se uppare |
| `.cursor/rules/pattern-full-bleed-grid.mdc` | Look Pulita, sempre attivo |
| `.cursor/skills/pattern-full-bleed-grid/PATTERN.md` | Token e ricette UI, fonte vera |
| `.cursor/skills/pattern-full-bleed-grid/SKILL.md` | Come applicare Pulita |
| `CSS_REFACTOR_PLAN.md` | Obsoleto. Ignorarlo |

## Avvio e contenuti

| File | Ruolo |
| --- | --- |
| `package.json` | `dev`, `build`, `lint`, `preview`. Nessuno `start` |
| `vite.config.js` | React, Tailwind, preload font, sitemap, `404.html`. URL canonico Railway |
| `index.html` | Meta, `data-look="clean"`, JSON-LD iniziale |
| `src/main.jsx` | Monta l’app e applica il look |
| `src/App.jsx` | Ordine sezioni, SEO, schema |
| `src/data/siteContent.json` | Testi pubblicati del sito, revisione 29 |
| `src/data/siteDefault.js` | Idrata e normalizza il JSON. `SITE_CONTENT_REVISION` |
| `src/data/siteStorage.js` | `localStorage` chiave `portfolio-site-content` |
| `src/data/cvDefault.js` | CV pubblicato. `CV_CONTENT_REVISION` = 8 |
| `src/data/cvStorage.js` | `localStorage` chiave `portfolio-cv-data` |
| `src/utils/contentFile.js` | Export / import di `siteContent.json` |
| `src/utils/editorSession.js` | Password editor (hash), sessione, `?edit=1` |
| `src/utils/route.js` | Path, SEO, dati strutturati |
| `src/utils/scroll.js` | Ancore e ritorno in home |
| `src/utils/typography.js` | Evita vedove in italiano |
| `src/looks/clean.css` | Tutto lo stile Pulita |
| `src/looks/fonts.css` | Instrument Serif, Geist, Geist Mono, self-hosted |
| `src/looks/chrome.css` | Barra dell’editor |
| `src/looks/applyLook.js` | Forza `data-look="clean"` |

## Componenti

| File | Ruolo |
| --- | --- |
| `src/components/Navbar.jsx` | Nav, dieci click, pulsanti Modifica / Salva / Esporta |
| `src/components/EditorUnlockDialog.jsx` | Dialogo password |
| `src/components/Hero.jsx` | Apertura e card lanciabili |
| `src/components/Tossable.jsx` | Fisica del lancio |
| `src/components/SiteTicker.jsx` | Fascia scorrevole |
| `src/components/Skills.jsx` | Barre e icone software |
| `src/components/Servizi.jsx` | Aree di lavoro |
| `src/components/LavoriRecenti.jsx` | Mazzo e filtri |
| `src/components/CasePage.jsx` | Pagina progetto e 404 |
| `src/components/cv/Curriculum.jsx` | CV pieghevole. Il resto è in `src/components/cv/` |
| `src/components/ChiSono.jsx` | Profilo a foglio |
| `src/components/AboutPlay.jsx` | Minigioco Pong nel profilo |
| `src/components/Footer.jsx` | Contatti |
| `src/components/ContactDock.jsx` | Contatto fisso |
| `src/components/Atmosphere.jsx` | Blob |
| `src/components/EditableText.jsx` | Campi inline in modifica |
| `src/context/SiteContentProvider.jsx` | Stato testi sito |
| `src/context/CVProvider.jsx` | Stato CV |
| `src/context/EditorAccessProvider.jsx` | Sblocco editor |

## File pubblici

| Path | Ruolo |
| --- | --- |
| `public/favicon.svg` | Icona |
| `public/og.png` | Anteprima social 1200×630 |
| `public/cv-maurizio-pecutari.pdf` | CV scaricabile |
| `public/icons/` | Suite Adobe, Figma, Cursor, Antigravity, AI |
| `public/hero-portrait.svg` | Ritratto di riserva |
| `public/work-*.svg` | Segni di riserva per i lavori |
| `public/works/` | Vuota (`.gitkeep`). Qui vanno le foto vere, con un path nel JSON |
| `public/robots.txt` | Indicizzazione + sitemap |
| `public/_redirects` | SPA: tutto verso `index.html` |

## Contesti da non rompere

- Un deploy nuovo non deve cancellare i testi già salvati nell’editor di Maurizio, né far rivivere testi vecchi. La revisione nel JSON comanda.
- Sul telefono il mazzo lavori resta nello schermo, senza ombre tagliate e senza blob che allargano la pagina.
- Il foglio del profilo e il CV si adattano al contenuto, non a un’altezza fissa.
- Il riquadro sticky del CV non deve tagliare l’ombra dei pulsanti.
