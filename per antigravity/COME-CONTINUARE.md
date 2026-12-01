# Come continuare

Regole già fissate con Maurizio. Antigravity le segue come faceva Cursor.

Lingua con lui: italiano, diretto, concreto. Prima di cancellare, formattare, disinstallare o fare commit/push, chiedere conferma. Non inventare percorsi o stati: verificarli.

## 1. Modifiche solo in locale

Lavorare solo nei file di questa cartella progetto.

Finché non lo dice in modo esplicito, non fare:

- `git push`
- pull request
- modifiche su GitHub
- modifiche su Railway (`railway up`, variabili, domini)

Frasi che valgono come sì: «uppa», «uppa su GitHub e Railway», «sì uppa», «pubblica». A quel punto si esegue, senza un’altra guida a click.

## 2. Anteprima in Google Chrome

Dopo ogni modifica visibile (UI, CSS, testi, routing) e dopo un deploy:

1. Avviare o riusare `npm run dev` se non è già in ascolto.
2. Aprire **Google Chrome**, non il browser interno dell’IDE.
   - Sul Mac: `open -a "Google Chrome" http://localhost:5173`
   - Dopo un deploy: lo stesso comando con `https://portfolio-production-cb03.up.railway.app`
3. Provare il flusso vero: click, scroll, menu mobile se il layout è cambiato. Uno screenshot solo non basta.

## 3. A fine lavoro, chiedere sempre

Anche per un cambio piccolo:

> Vuoi uppare su GitHub e Railway ciò che è stato fatto?

Non pushare finché la risposta non è sì.

## 4. Quando dice di uppare

1. `git add` dei file pertinenti, commit con un messaggio sul perché, `git push -u origin main` sul repo `https://github.com/MauryKazma/portfolio`.
2. Non toccare `git config`. Non aggiungere uno script `start`.
3. Railway (progetto `fabulous-unity`, servizio `portfolio`) ridistribuisce da GitHub. Controllare che il deploy finisca e comunicare l’URL `https://portfolio-production-cb03.up.railway.app`.
4. Se push o deploy fallisce, sistemare e ritentare.

## Design: Pulita

Prima di qualsiasi UI, leggere `PATTERN.md` e `SKILL.md`. Implementazione: `src/looks/clean.css` con `html[data-look="clean"]`.

Fisso:

- Colonna 1200px
- Un solo pulsante primario per sezione
- Niente griglia a 6 colonne
- Titoli: Instrument Serif corsivo
- Testo: Geist
- Meta: maiuscolo, tracking largo
- Pagina bianca `#ffffff`
- Fascia `#f5f8fb` su Skill, Lavori, Profilo
- Bianco con blob organici su Hero, Servizi, CV, Contatti
- CTA navy `#1e3a8a`, testo bianco, raggio `999px`
- `#38bdf8` solo come atmosfera, mai come testo su bianco
- Card con raggio `16px`–`24px` e `--soft-shadow`

Non rimettere lastre Inchiostro (inchiostro `#121212`, raggio `0`, CTA cielo su scuro). Non mischiare neon `#00df8f`, Inter, Space Grotesk, giallo processo `#f0c400`.

## Testi

Se cambia una frase visibile, aggiornare il JSON o `cvDefault.js`, non solo uno stato temporaneo. Dire a Maurizio che «Salva» nell’editor non pubblica: per il sito serve l’export dentro `src/data/siteContent.json` e il commit.

## Verifica

Dopo una modifica di interfaccia controllare almeno:

- home desktop
- una sezione toccata, click e scroll
- un case `/lavori/...` se si toccano i lavori
- il menu a larghezza telefono se si tocca nav, hero, mazzo o CV
- l’editor (`?edit=1` + password) se si toccano testi o salvataggio
