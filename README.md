# Corso HTML

Impara a scrivere pagine web con HTML. Costruirai progressivamente il sito di una biblioteca di quartiere, dalla prima pagina fino al progetto finale con tabelle, moduli, accessibilità e pubblicazione.

Ti bastano un editor di testo e un browser. Salva i file in UTF-8 con estensione `.html` e apri `index.html` nel browser. Dopo ogni modifica, salva e ricarica la pagina. Gli esempi che contengono percorsi come `media/lettura.mp4` richiedono file locali con quei nomi. Puoi usare file tuoi o con una licenza adatta. Per gli esempi che dipendono da HTTP, dalla cartella di lavoro avvia `python3 -m http.server 8000` e apri `http://localhost:8000/`.

## Programma

| Lezioni | Modulo | Pratica |
| --- | --- | --- |
| 1–8 | [Struttura e testo](lezioni/01-struttura.md) | Prima pagina |
| 9–16 | [Formattazione, liste e citazioni](lezioni/02-testo.md) | Avviso e programma |
| 17–25 | [Link e navigazione](lezioni/03-link.md) | Contatti e menu |
| 26–36 | [Immagini](lezioni/04-immagini.md) | Mappa e galleria |
| 37–45 | [Multimedia e grafica vettoriale](lezioni/05-multimedia.md) | Lettura multimediale |
| 46–55 | [Tabelle HTML](lezioni/06-tabelle.md) | Turni e disponibilità |
| 56–58 | [Strumenti e debug HTML](lezioni/07-debug.md) | Ispezione del DOM e validazione |
| 59–76 | [Moduli HTML](lezioni/08-moduli.md) | Ricerca e prenotazione |
| 77–90 | [Layout e accessibilità](lezioni/09-layout-accessibilita.md) | Pagina evento responsive |
| 91–95 | [Interazioni ed email](lezioni/10-interazioni-email.md) | Cesta e newsletter |
| 96–105 | [Progetto finale e pubblicazione](lezioni/11-pubblicazione.md) | Pagina di prenotazione |

Ogni esercizio include un risultato da verificare e una soluzione commentata. Prova prima a svolgere la consegna, poi confronta il tuo codice con la soluzione.

[Manuale HTML su MDN](https://developer.mozilla.org/en-US/docs/Web/HTML) · [Validatore HTML](https://validator.w3.org/nu/)

## Esempi HTML da provare

L’[indice degli esempi HTML](esempi/index.html) collega le pagine pratiche dei moduli, con immagini e file multimediali inclusi. Le prenotazioni dimostrative sono simulate nel browser. Dopo aver scaricato o clonato il repository, puoi aprire `esempi/index.html` nel browser. Per provare anche i sottotitoli WebVTT e i frammenti di testo, avvia dalla radice del repository:

```bash
python3 -m http.server 8000
```

Apri quindi `http://localhost:8000/esempi/`. Gli esempi locali funzionano senza risorse esterne. Il lettore YouTube e i collegamenti esterni richiedono una connessione.

## Corso CSS

Il [corso CSS](css/README.md) riprende il progetto della biblioteca con guide per docente e studente, esempi interattivi nel browser e 15 esercizi.
