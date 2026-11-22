# Immagini

## 26. Elemento immagine

`img` incorpora un’immagine. `src` ne indica il percorso e `alt` ne comunica il significato nel contesto. Usa `alt=""` se l’immagine è puramente decorativa. Se è l’unico contenuto di un link, descrivi la destinazione o l’azione.

~~~html
<img src="immagini/ingresso.jpg" alt="Ingresso della biblioteca con rampa a sinistra"
     width="800" height="450">
~~~

Usa larghezza e altezza coerenti con le proporzioni dell’immagine, così il browser può riservare spazio prima del caricamento. Con `max-width: 100%; height: auto;` in CSS l’immagine può restringersi mantenendo le proporzioni.

## 27. Immagini e copyright

Usa immagini tue, autorizzate o distribuite con condizioni compatibili. Verifica sulla pagina originale chi detiene i diritti e quale licenza si applica. Se usi un’immagine CC BY 4.0, indica autore e fonte quando disponibili, inserisci un riferimento alla licenza e segnala eventuali modifiche come un ritaglio. Conserva questi dati vicino all’immagine o in una pagina dei crediti. [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/)

## 28. Formati delle immagini

| Formato | Quando usarlo |
| --- | --- |
| JPEG | Foto con ampia compatibilità e compressione con perdita |
| PNG | Screenshot o illustrazioni raster con trasparenza e compressione senza perdita |
| WebP | Foto o illustrazioni con compressione con o senza perdita e supporto alla trasparenza |
| AVIF | Foto compresse, dopo aver confrontato qualità e dimensione dei file |
| SVG | Icone, loghi e diagrammi che devono restare nitidi a diverse dimensioni |
| GIF | Animazioni semplici con una tavolozza di colori limitata |

Confronta due esportazioni della stessa immagine alla dimensione effettiva di visualizzazione. Scegli in base a qualità, peso e supporto dei browser del tuo pubblico.

## 29. Immagini e SEO

Usa nomi come `ingresso-biblioteca.jpg`, scrivi un `alt` pertinente e inserisci la foto vicino al testo che la spiega. Il testo alternativo deve comunicare l’informazione utile anche senza vedere la foto. Pubblica i file a URL accessibili ai crawler e usa dimensioni adatte alla pagina. [Google Search Central](https://developers.google.com/search/docs/appearance/google-images)

## 30. Lazy loading

`loading="lazy"` consente al browser di rimandare il caricamento di un’immagine lontana dalla porzione visibile. Usalo per le foto in fondo alla pagina. Lascia il caricamento predefinito per l’immagine principale visibile subito.

~~~html
<img src="immagini/scaffali.webp" alt="Scaffali della sezione ragazzi"
     width="640" height="480" loading="lazy">
~~~

Su una pagina abbastanza lunga, apri il pannello Rete degli strumenti di sviluppo, ricarica e scorri verso la foto. La distanza alla quale parte il caricamento varia in base al browser.

## 31. Immagini come sfondo

Usa CSS per gli sfondi decorativi e mantieni un colore di riserva leggibile. `cover` riempie il riquadro e può ritagliare l’immagine. Il percorso in un foglio CSS esterno è relativo alla posizione del foglio stesso.

~~~css
.banner {
  color: white;
  background: #203449 url("immagini/trama.png") center / cover no-repeat;
}
~~~

Applica la classe con `<header class="banner">…</header>`. Controlla il contrasto del titolo sopra il fondo. Per una foto informativa, usa `img` con una descrizione alternativa.

## 32. Mapping delle immagini

Una mappa associa zone di un’immagine a collegamenti. `usemap="#pianta"` richiama `map name="pianta"`. In un rettangolo `coords` indica sinistra, alto, destra e basso. Per un cerchio indica centro X, centro Y e raggio. Per un poligono usa coppie X e Y.

~~~html
<img src="immagini/pianta.png" alt="Pianta dei servizi al piano terra"
     width="600" height="300" usemap="#pianta">
<map name="pianta">
  <area shape="rect" coords="30,40,230,210" href="#prestiti" alt="Banco prestiti">
  <area shape="circle" coords="395,125,65" href="#lettura" alt="Sala lettura">
</map>
~~~

Misura le coordinate dal bordo superiore sinistro alla dimensione di visualizzazione prevista. Se ridimensioni l’immagine con CSS, verifica l’allineamento delle aree. I normali link testuali sotto la pianta rendono le destinazioni raggiungibili anche quando le zone sono difficili da usare.

## 33. Esercizio 6

**Consegna.** Disegna una pianta da 600 × 300 pixel con un rettangolo per i prestiti e un cerchio per la sala lettura alle coordinate dell’esempio. Salvala come `immagini/pianta.png`. Collega entrambe le zone alle sezioni della pagina e aggiungi link testuali equivalenti.

**Verifica.** Prova le zone a 600 pixel di larghezza e raggiungi le due sezioni con la tastiera usando i link testuali.

**Soluzione.** Mantieni la mappa della lezione 32 e aggiungi questa sezione. Gli ID corrispondono alle destinazioni delle aree.

~~~html
<ul>
  <li><a href="#prestiti">Banco prestiti</a></li>
  <li><a href="#lettura">Sala lettura</a></li>
</ul>
<h2 id="prestiti">Banco prestiti</h2>
<p>Ritira e restituisci i libri al piano terra.</p>
<h2 id="lettura">Sala lettura</h2>
<p>La sala è aperta durante gli orari della biblioteca.</p>
~~~

## 34. Elemento figure

`figure` raggruppa un contenuto autonomo come una foto, un diagramma o un esempio di codice. `figcaption`, se presente, compare come primo o ultimo figlio. Usa l’`alt` per l’informazione visiva e la didascalia per il contesto.

~~~html
<figure>
  <img src="immagini/ingresso.jpg" alt="Portone verde con una rampa sulla sinistra"
       width="800" height="450">
  <figcaption>L’ingresso da via delle Betulle.</figcaption>
</figure>
~~~

## 35. Elemento picture

`picture` permette di scegliere file diversi in base allo schermo o ai formati supportati. Il browser valuta gli elementi `source` nell’ordine e usa l’`img` finale come riserva. L’`alt` è sempre sull’`img`.

~~~html
<picture>
  <source media="(max-width: 600px)" srcset="immagini/ingresso-dettaglio.jpg">
  <source type="image/avif" srcset="immagini/ingresso.avif">
  <img src="immagini/ingresso.jpg" alt="Ingresso della biblioteca"
       width="800" height="450">
</picture>
~~~

Il primo file può essere un ritaglio più leggibile su schermi stretti. Se ti servono solo versioni di risoluzione diversa della stessa inquadratura, usa `srcset` e, per candidati con larghezze come `400w`, indica con `sizes` la larghezza prevista di visualizzazione.

## 36. Esercizio 7

**Consegna.** Prepara una foto e un ritaglio stretto, poi pubblicali come figura con didascalia. Usa il ritaglio fino a 600 pixel e la foto intera sopra questa soglia.

**Verifica.** Ridimensiona la finestra e controlla il file selezionato esaminando `currentSrc` dell’immagine negli strumenti di sviluppo. La didascalia deve restare la stessa.

**Soluzione.** Cambia il file in base al viewport e tieni l’immagine di riserva dentro `picture`. Per questo esempio esporta entrambe le versioni nello stesso rapporto 16:9.

~~~html
<figure>
  <picture>
    <source media="(max-width: 600px)" srcset="immagini/ingresso-dettaglio.jpg">
    <img src="immagini/ingresso.jpg" alt="Rampa di accesso alla biblioteca"
         width="800" height="450">
  </picture>
  <figcaption>Accesso da via delle Betulle.</figcaption>
</figure>
~~~

[Indice del corso](../README.md) · [Multimedia e grafica vettoriale](05-multimedia.md)
