# Link e navigazione

## 17. Creare link in HTML

L’elemento `a` con `href` crea un collegamento. Il valore di `href` indica la destinazione e il testo tra i tag identifica l’azione o il contenuto.

~~~html
<a href="orari.html">Consulta gli orari della biblioteca</a>
~~~

Crea `orari.html` accanto a `index.html`, inserisci il link nella pagina iniziale e attivalo nel browser. Senza `href`, `a` non crea un collegamento navigabile.

## 18. Migliori pratiche per i link

Scrivi un testo comprensibile anche quando si legge il link isolatamente. Indica se la destinazione è un PDF o se si aprirà una nuova scheda. Mantieni visibile il focus da tastiera, poi prova il link con Tab e Invio. Usa un link per raggiungere una risorsa e un pulsante HTML per azioni come aprire una finestra di dialogo.

~~~html
<a href="regolamento.pdf">Scarica il regolamento (PDF)</a>
~~~

## 19. Percorsi assoluti e relativi

Immagina che la pagina corrente sia `https://biblioteca.example/eventi/index.html`.

| Valore di href | Destinazione |
| --- | --- |
| `https://biblioteca.example/orari.html` | URL assoluto, con schema e dominio |
| `laboratorio.html` | `/eventi/laboratorio.html`, nella stessa cartella |
| `../orari.html` | `/orari.html`, nella cartella superiore |
| `/orari.html` | `/orari.html`, a partire dalla radice del sito |

Nel sito del corso, usa `../orari.html` per risalire da una sottocartella. Un percorso che parte da `/` punta alla radice dell’origine e può perdere il prefisso quando il sito viene pubblicato sotto una sottocartella, come accade per molti siti di progetto su GitHub Pages.

## 20. Link email e telefono

~~~html
<a href="mailto:info@biblioteca.example">info@biblioteca.example</a>
<a href="tel:+390612345678">06 1234 5678</a>
~~~

`mailto:` apre l’app di posta configurata. `tel:` passa il numero all’app compatibile del dispositivo. Usa il prefisso internazionale nel valore di `href` e un formato leggibile nel testo. Sostituisci i contatti di esempio prima di pubblicare la pagina.

## 21. Frammenti di documento e di testo

Un frammento come `#orari` porta all’elemento con `id="orari"`. L’identificatore deve essere univoco nella pagina. Puoi anche raggiungere una sezione di un altro file con `orari.html#sabato`.

~~~html
<a href="#orari">Vai agli orari</a>
<h2 id="orari">Orari</h2>
<p>Apertura serale il giovedì</p>
<a href="#orari:~:text=Apertura%20serale">Trova l’orario serale</a>
~~~

Un frammento di testo con `:~:text=` chiede ai browser compatibili di evidenziare una corrispondenza testuale. `%20` codifica uno spazio. Apri il collegamento da un altro documento o incolla l’URL nella barra degli indirizzi per provarlo. Se la frase cambia o la funzione non è disponibile, l’ID offre una destinazione più stabile.

## 22. Attributo rel

`rel` descrive il rapporto tra pagina e destinazione. Puoi scrivere più valori separati da spazi.

~~~html
<a href="https://example.org/" target="_blank" rel="noopener">
  Sito del progetto (nuova scheda)
</a>
~~~

- `noopener` impedisce alla nuova pagina di accedere alla finestra di origine tramite `window.opener`. Nei browser moderni è implicito con `target="_blank"` e può essere indicato esplicitamente.
- `noreferrer` impedisce anche l’invio del referrer.
- `sponsored` e `ugc` identificano rispettivamente collegamenti a pagamento e collegamenti inseriti dagli utenti. `nofollow` segnala che non si vuole associare il sito alla destinazione. I motori di ricerca possono trattare questi valori come indicazioni.

## 23. Esercizio 4

**Consegna.** Da `eventi/index.html`, collega la sezione sabato di `orari.html` nella cartella superiore. Aggiungi un link email e un link esterno in una nuova scheda.

**Verifica.** Attiva i link con la tastiera. Il primo deve raggiungere il titolo «Sabato». Sul link email prova l’apertura di un nuovo messaggio, se hai un’app di posta configurata.

**Soluzione.** `..` risale da `eventi/` e il frammento individua il titolo nell’altro file.

~~~html
<!-- eventi/index.html -->
<a href="../orari.html#sabato">Orari del sabato</a>
<a href="mailto:info@biblioteca.example">Scrivi alla biblioteca</a>
<a href="https://example.org/" target="_blank" rel="noopener">
  Sito del progetto (nuova scheda)
</a>
~~~

~~~html
<!-- orari.html -->
<h2 id="sabato">Sabato</h2>
<p>Dalle 10 alle 18.</p>
~~~

## 24. Il concetto di menu

Un menu di navigazione mette a disposizione i collegamenti principali del sito. Racchiudili in `nav`, usa etichette coerenti tra le pagine e identifica il collegamento corrente con `aria-current="page"`. Se la pagina ha più aree di navigazione, assegnagli nomi distinti.

~~~html
<nav aria-label="Navigazione principale">
  <ul>
    <li><a href="index.html" aria-current="page">Pagina iniziale</a></li>
    <li><a href="orari.html">Orari</a></li>
  </ul>
</nav>
~~~

## 25. Esercizio 5

**Consegna.** Inserisci un menu in `index.html`, `orari.html` ed `eventi/index.html`. Tieni le voci nello stesso ordine e marca la pagina corrente in ogni documento.

**Verifica.** Visita tutte le pagine partendo da quella degli eventi. Usa Tab e Invio per percorrere il menu. In ogni pagina deve risultare corrente una sola voce.

**Soluzione.** Nella sottocartella, i link agli altri due file risalgono di un livello.

~~~html
<!-- eventi/index.html -->
<nav aria-label="Navigazione principale">
  <ul>
    <li><a href="../index.html">Pagina iniziale</a></li>
    <li><a href="../orari.html">Orari</a></li>
    <li><a href="index.html" aria-current="page">Eventi</a></li>
  </ul>
</nav>
~~~

Nelle due pagine alla radice usa rispettivamente `index.html`, `orari.html` ed `eventi/index.html` per i tre link. Sposta `aria-current="page"` sulla prima voce in `index.html` e sulla seconda in `orari.html`.

[Indice del corso](../README.md) · [Immagini](04-immagini.md)
