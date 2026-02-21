# Maestra Marta – La Bacheca delle Schede Didattiche

Sito web statico che mostra una bacheca interattiva di schede didattiche per bambini della scuola elementare. Le schede puntano a video YouTube, giochi online e altre risorse educative.

🌐 **Live:** [maestramarta.versusf.it](https://maestramarta.versusf.it/)

---

## Come funziona

La pagina `index.html` legge il file `cards.csv` e genera dinamicamente le card. Nessun build step, nessuna dipendenza da installare.

Per i link YouTube, la thumbnail viene estratta automaticamente dall'URL.

## Aggiungere o modificare schede

Modifica il file `cards.csv`. Il formato è:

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
cards.csv    # Dati delle schede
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
