# Maestra Marta – La Bacheca delle Schede Didattiche

Sito web statico che mostra una bacheca interattiva di schede didattiche per bambini della scuola elementare. Le schede puntano a video YouTube, giochi online e altre risorse educative.

🌐 **Live:** [maestramarta.versusf.it](https://maestramarta.versusf.it/)

---

## Come funziona

La pagina `index.html` legge i dati da un **foglio Google Sheets** pubblicato come CSV e genera dinamicamente le card. Nessun build step, nessuna dipendenza da installare.

Per i link YouTube, la thumbnail viene estratta automaticamente dall'URL.

## Aggiungere o modificare schede

Apri il [foglio Google Sheets](https://docs.google.com/spreadsheets/d/e/2PACX-1vTm6EUyk2Pt1Qmo-ROnMP4qgQ5ASQdCWMLfPmAGhfO5WjL0xgmm8bsUEQmP_NFo66Rm7JX9PGrAj1Ao/pub?gid=0&single=true&output=csv) e modifica direttamente le righe. Le modifiche appaiono sul sito entro circa un minuto.

La prima riga è l'intestazione e non va modificata:

```
titolo,descrizione,immagine,url
```

| Campo         | Obbligatorio | Note                                                                                 |
| ------------- | :----------: | ------------------------------------------------------------------------------------ |
| `titolo`      |      ✅       |                                                                                      |
| `descrizione` |      ❌       | Breve testo mostrato sotto al titolo                                                 |
| `immagine`    |      ❌       | URL di un'immagine; se omesso e l'URL è YouTube, viene usata la thumbnail automatica |
| `url`         |      ❌       | Link aperto al click sulla card                                                      |

## Struttura del progetto

```
index.html   # Pagina principale (HTML + CSS + JS in un unico file)
cards.csv    # Snapshot storico dei dati (la sorgente attiva è Google Sheets)
sitemap.xml  # Sitemap per i motori di ricerca
robots.txt   # Direttive per i crawler
```

## Deploy

Il sito è statico: basta copiare i file su qualsiasi hosting web (o GitHub Pages). Nessuna configurazione server richiesta.

Per testarlo in locale, avvia un server HTTP nella cartella del progetto:

```bash
python3 -m http.server
```

poi apri [http://localhost:8000](http://localhost:8000).
