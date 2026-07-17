# Indovina il Posto 🌍📸

Piccolo gioco a pagina singola: indovina la località in cui è stata scattata ogni foto.
Pensato per essere usato da iPhone e ospitato gratis su GitHub Pages.

## Come aggiungere nuove foto

1. Metti il file immagine dentro la cartella `assets/` (es. `roma.JPG`).
2. Apri `index.html`, cerca l'array `LOCATIONS` (vicino all'inizio dello `<script>`) e aggiungi una riga:

```js
{ file: 'assets/roma.JPG', answer: 'Roma' },
```

- `file` = percorso dell'immagine (attenzione a maiuscole/minuscole, su GitHub Pages contano!)
- `answer` = il nome che l'utente deve indovinare

Non serve altro: il punteggio finale (`X / totale`) e la gif mostrata a fine gioco si adattano
automaticamente al numero di foto presenti nell'array.

## Gif finale

In base alla percentuale di risposte corrette viene mostrata una gif diversa (già configurate in `assets/`):

- 100% → `panda-1.gif`
- 75%+ → `panda-2.gif`
- 50%+ → `panda-3.gif`
- 25%+ → `panda-4.gif`
- sotto il 25% → `panda-4.gif`

Puoi cambiare le soglie modificando l'array `RESULT_TIERS` in `index.html`.

## Come pubblicarlo su GitHub Pages

```bash
git init
git add .
git commit -m "Prima versione del gioco"
git branch -M main
git remote add origin https://github.com/<tuo-utente>/<nome-repo>.git
git push -u origin main
```

Poi su GitHub: **Settings → Pages → Source: branch `main`, cartella `/ (root)`** e salva.
Dopo qualche minuto il gioco sarà online su:

```
https://<tuo-utente>.github.io/<nome-repo>/
```

Quel link è quello da condividere da iPhone.
