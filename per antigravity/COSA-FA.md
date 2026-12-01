# Cosa fa questo sito

Portfolio di **Maurizio Pecutari**, graphic designer (impaginazione editoriale GDO, identità, video, tool con Cursor e Antigravity).

È un sito statico: **React 19 + Vite 8 + Tailwind 4**. Nessun backend, nessun database, nessun login utente. I testi pubblici stanno nei file del repo. L’editor nel browser scrive solo nel `localStorage` di chi lo usa.

Nome npm del pacchetto: `test-full-sito`.

## Pagine

Routing a mano, senza React Router. Vedi `src/utils/route.js` e `src/hooks/useRoute.js`.

| URL | Cosa mostra |
| --- | --- |
| `/` | Home, una pagina lunga |
| `/lavori/<id>` | Case di un progetto |
| qualsiasi altro path | «Progetto non trovato» |

In build, `vite.config.js` copia `index.html` in `dist/404.html` e genera `dist/sitemap.xml`. `public/_redirects` rimanda tutto a `index.html` (SPA).

### Home, dall’alto

1. **Hero** — titolo, testo, ritratto, disponibilità. Le card si possono lanciare (`Tossable`).
2. **Ticker** — fascia di parole che scorre.
3. **Skill** (`#skill`) — mestiere a sinistra, barre software a destra, tratti e competenze utili. Icone in `public/icons/`.
4. **Servizi** (`#servizi`) — quattro aree: Impaginazione, Identità visiva, Montaggio video, Tool alternativi. Card chiuse finché non si clicca.
5. **Lavori** (`#lavori`) — mazzo di carte. Filtri: Tutti, GDO, Video, Brand, Digitale. Sul telefono il mazzo si muove da solo. Tap apre il case.
6. **CV** (`#curriculum`) — curriculum pieghevole, modificabile in editor, PDF in `public/cv-maurizio-pecutari.pdf`.
7. **Profilo** (`#chi-sono`) — foglio con passioni, ironia, serate. Dentro c’è un minigioco tipo Pong (`AboutPlay`): racchetta, palline che aumentano, dito / mouse / frecce. Record in `sessionStorage` (`portfolio-about-pong-best`).
8. **Contatti** — footer con email, telefono, zona. Dock contatti e pulsante «torna su».

Nav fissa: Skill, Servizi, Lavori, CV, Profilo, e a destra la pill **Contatti**. Dieci click sul nome in nav (entro 2 secondi l’uno dall’altro) aprono la password dell’editor. Vale anche `?edit=1`, che **chiede** la password e non la salta.

## Progetti (case)

Dati in `src/data/siteContent.json`, chiave `lavori.projects`. Molte foto sono vuote di proposito: non si pubblicano immagini senza permesso. Placeholder e crop stanno nel componente, non vanno riempiti a caso.

| id | Cliente | Titolo |
| --- | --- | --- |
| `rc-volantino` | Risparmio Casa | Volantino rete |
| `rc-pop` | Risparmio Casa | POP |
| `rc-cartellonistica` | Risparmio Casa | Cartellonistica |
| `pb-volantino` | Prezzo Bomba / rete | Volantino |
| `pb-newsletter` | — | Newsletter |
| `pb-pop` | — | POP |
| `stadio-olimpico` | Stadio Olimpico | Maxischermo / LED |
| `pb-video` | — | Video |
| `rc-video` | Risparmio Casa | Video |
| `tracina` | Tracina | — |
| `landaway` | Landaway | Identità tipografica |
| `kitaku` | Kitaku | Wordmark |
| `cubot` | CUBOT | Gestionale interno (Python, FastAPI, Vue; fatto con Cursor e Antigravity) |

URL di un case: `/lavori/cubot` e così via.

## Look

Un solo look: **Pulita**. `html` ha `data-look="clean"`. CSS in `src/looks/clean.css`. Il cielo `#38bdf8` è solo atmosfera (blob, ticker). I pulsanti sono pill navy `#1e3a8a`. Font: Instrument Serif corsivo per i titoli, Geist per il testo. Colonna contenuti 1200px. Dettaglio completo in `PATTERN.md`.

`src/looks/applyLook.js` forza sempre `clean` e cancella un eventuale `localStorage` `site-look` vecchio.

## Editor testi

Due blocchi di contenuto:

| Cosa | File pubblicato | Chiave localStorage | Revisione |
| --- | --- | --- | --- |
| Testi del sito | `src/data/siteContent.json` | `portfolio-site-content` | `contentRevision` (oggi 29) |
| Curriculum | `src/data/cvDefault.js` | `portfolio-cv-data` | `CV_CONTENT_REVISION` (oggi 8) |

Flusso sito:

1. Sblocca l’editor (password in `ACCESSI.md`).
2. **Modifica** — i campi diventano editabili.
3. **Salva** — solo `localStorage` di quel browser. Un deploy **non** porta online queste modifiche.
4. **Esporta JSON** — scarica `siteContent.json`.
5. Sostituisci `src/data/siteContent.json` con quel file.
6. Commit e, solo se Maurizio lo chiede, push su `main`.

**Importa JSON** ricarica un export nell’editor.

Il CV non ha l’export JSON: le modifiche pubbliche si scrivono in `src/data/cvDefault.js`. Il PDF è un file a parte in `public/`.

Se `contentRevision` nel repo è più nuova di quella salvata nel browser, il sito pubblicato vince e il localStorage vecchio non rimette testi superati. Non abbassare la revisione a mano.

Immagini incollate come data-URL riempiono il `localStorage` (errore «Spazio pieno»). Per le foto vere usare un file in `public/` e un percorso tipo `/works/nome.jpg`.

## SEO

`index.html` ha titolo, description, Open Graph e JSON-LD di partenza. A ogni cambio pagina `applySeo` e `applyStructuredData` in `src/utils/route.js` aggiornano titolo, canonical, descrizione e schema (Person in home, CreativeWork sul case). Anteprima social: `public/og.png`. `public/robots.txt` punta alla sitemap del dominio Railway.

## Build

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # cartella dist/
npm run preview  # dist in locale
npm run lint     # oxlint
```

Non c’è TypeScript. Non c’è script `start`: non aggiungerlo. Railway lancia la build dal dashboard, non da uno script inventato nel repo.
