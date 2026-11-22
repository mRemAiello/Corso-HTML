# Corso HTML

Impara a scrivere pagine web con HTML. Costruirai progressivamente il sito di una biblioteca di quartiere, dalla prima pagina fino a immagini responsive, audio, video e contenuti incorporati.

Ti bastano un editor di testo e un browser. Salva i file in UTF-8 con estensione `.html` e apri `index.html` nel browser. Dopo ogni modifica, salva e ricarica la pagina. Gli esempi che contengono percorsi come `media/lettura.mp4` richiedono file locali con quei nomi. Puoi usare file tuoi o con una licenza adatta. Per gli esempi che dipendono da HTTP, dalla cartella di lavoro avvia `python3 -m http.server 8000` e apri `http://localhost:8000/`.

## Programma

| Lezioni | Modulo | Pratica |
| --- | --- | --- |
| 1–8 | [Struttura e testo](lezioni/01-struttura.md) | Prima pagina |
| 9–16 | [Formattazione, liste e citazioni](lezioni/02-testo.md) | Avviso e programma |
| 17–25 | [Link e navigazione](lezioni/03-link.md) | Contatti e menu |
| 26–36 | [Immagini](lezioni/04-immagini.md) | Mappa e galleria |
| 37–45 | [Multimedia e grafica vettoriale](lezioni/05-multimedia.md) | Lettura multimediale e progetto finale |

Ogni esercizio include un risultato da verificare e una soluzione commentata. Prova prima a svolgere la consegna, poi confronta il tuo codice con la soluzione.

[Manuale HTML su MDN](https://developer.mozilla.org/en-US/docs/Web/HTML) · [Validatore HTML](https://validator.w3.org/nu/)

## Esempi HTML da provare

La cartella [esempi](esempi/) contiene cinque pagine HTML complete, una per modulo, con immagini e file multimediali inclusi. Dopo aver scaricato o clonato il repository, puoi aprire `esempi/index.html` nel browser. Per provare anche i sottotitoli WebVTT e i frammenti di testo, avvia dalla radice del repository:

```bash
python3 -m http.server 8000
```

Apri quindi `http://localhost:8000/esempi/`. Gli esempi locali funzionano senza risorse esterne. Il lettore YouTube e i collegamenti esterni richiedono una connessione.
