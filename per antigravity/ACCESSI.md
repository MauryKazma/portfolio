# Accessi

Tutto quello che è nel progetto. Non ci sono token Railway, chiavi API o password di GitHub salvati nei file: gli account sono quelli di Maurizio, già loggati sul suo computer.

Il repository GitHub è **pubblico**. La password qui sotto apre solo l’editor nel browser (testi in `localStorage`). Non entra su GitHub e non entra su Railway. Era già nello storico Git, in chiaro, prima che venisse sostituita da un hash.

## Sito online

- URL: https://portfolio-production-cb03.up.railway.app
- Sitemap: https://portfolio-production-cb03.up.railway.app/sitemap.xml
- Anteprima locale: http://localhost:5173

## GitHub

- Repo: https://github.com/MauryKazma/portfolio
- Owner: `MauryKazma`
- Branch di produzione: `main`
- Visibilità: pubblico
- Push che pubblica: `git push -u origin main` **solo** quando Maurizio dice di uppare
- Non modificare `git config`

## Railway

- Progetto: `fabulous-unity`
- Servizio: `portfolio`
- Collegato a GitHub: un push su `main` ridistribuisce da solo
- Non usare `railway up`, non cambiare variabili, domini o comandi di avvio, finché non lo chiede lui
- Nel repo non c’è `Dockerfile`, `railway.toml` né script `start`
- Dopo il deploy, controllare che finisca e ripetere l’URL sopra

## Editor del sito (password)

- Password: `SAMAEL666`
- Sale dell’hash, in `src/utils/editorSession.js`: `pulita.editor.v1`
- Digest SHA-256 di `pulita.editor.v1` + password: `3738ce1a69f2bf9187d8fbcdcdce15dfc840acac0323b4d2314be92e64b9a363`
- Come si apre:
  - dieci click sul nome «Maurizio Pecutari» nella nav, entro 2 secondi l’uno dall’altro
  - oppure aprire `http://localhost:5173/?edit=1` (o lo stesso parametro sul sito online)
- La sessione resta in `sessionStorage`, chiave `site-editor` = `1`, finché la scheda è aperta
- `?edit=1` da solo non sblocca più nulla: chiede la password

## Recapiti già pubblicati sul sito

Stanno in `src/data/siteContent.json` e `src/data/cvDefault.js`. Non sono credenziali.

- Email: mauriziopecutari98@gmail.com
- Telefono: +39 339 600 7752
- WhatsApp (solo nel CV): 3396007752
- Zona: Doganella di Ninfa (LT), disponibile su Latina e Roma
- LinkedIn, Behance, Instagram: voci presenti in footer, `href` ancora vuoto

## Cosa non è in questo progetto

- Nessun `.env`
- Nessun token Railway da copiare
- Nessuna password dell’account GitHub o Railway
- Nessun database
