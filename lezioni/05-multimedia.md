# Multimedia e grafica vettoriale

## 37. Video

`video` incorpora un filmato. `controls` mostra i comandi del browser, `poster` indica l’immagine di anteprima e `preload="metadata"` suggerisce di caricare inizialmente i metadati. Se offri più formati, il browser valuta le sorgenti in ordine.

~~~html
<video controls preload="metadata" poster="immagini/anteprima.jpg"
       width="640" height="360">
  <source src="media/lettura.webm" type="video/webm">
  <source src="media/lettura.mp4" type="video/mp4">
</video>
<p><a href="media/lettura.mp4">Apri il filmato (MP4)</a></p>
~~~

Il supporto dipende sia dal contenitore sia dai codec. Per esempio, MP4 con video H.264 e audio AAC è una combinazione diffusa. Il link esterno all’elemento rimane disponibile anche quando il lettore fatica a riprodurre il file.

## 38. Audio

`audio` incorpora un suono senza un riquadro video. Offri i controlli e una trascrizione per le registrazioni parlate. Con `preload="none"` suggerisci al browser di attendere l’avvio della riproduzione prima di caricare il file.

~~~html
<audio controls preload="none">
  <source src="media/intervista.mp3" type="audio/mpeg">
</audio>
<p><a href="trascrizione.html">Leggi la trascrizione dell’intervista</a></p>
~~~

## 39. Sottotitoli video

Collega un file WebVTT con `track`. Usa `kind="captions"` per parole e suoni rilevanti nella lingua del video e `kind="subtitles"` per sottotitoli come quelli tradotti. `srclang` indica la lingua e `label` è il nome mostrato nel lettore.

~~~html
<video src="media/lettura.mp4" controls>
  <track kind="captions" src="media/lettura-it.vtt" srclang="it"
         label="Italiano" default>
</video>
~~~

Salva `media/lettura-it.vtt` in UTF-8. Lascia una riga vuota dopo `WEBVTT` e tra i blocchi. Ogni intervallo è espresso in ore, minuti, secondi e millesimi.

~~~vtt
WEBVTT

00:00:00.000 --> 00:00:02.500
[Applausi]

00:00:02.500 --> 00:00:06.000
Benvenuti alla lettura di gruppo.
~~~

Per provare la traccia, usa il server locale descritto nell’indice e tieni video e VTT sulla stessa origine, cioè con gli stessi schema, host e porta.

## 40. Esercizio 8

**Consegna.** Registra un breve saluto. Aggiungi un lettore video e uno audio, poi prepara una traccia WebVTT in italiano e una trascrizione leggibile nella stessa pagina.

**Verifica.** Riproduci entrambi i file con i controlli, attiva le didascalie e verifica che appaiano a tempo. Adatta i tempi al tuo filmato.

**Soluzione.** Usa la traccia della lezione 39, modificandone i tempi e le parole secondo la registrazione. Il link alla trascrizione raggiunge la sezione sulla stessa pagina.

~~~html
<h2>Saluto della biblioteca</h2>
<video controls preload="metadata" src="media/lettura.mp4">
  <track kind="captions" src="media/lettura-it.vtt" srclang="it"
         label="Italiano" default>
</video>
<h3>Versione audio</h3>
<audio controls preload="none" src="media/saluto.mp3"></audio>
<p><a href="#trascrizione">Leggi la trascrizione del saluto</a></p>
<h3 id="trascrizione">Trascrizione del saluto</h3>
<p>[Applausi] Benvenuti alla lettura di gruppo.</p>
~~~

## 41. Iframe

`iframe` incorpora una pagina all’interno di un’altra. Dai al riquadro un `title` che identifichi il contenuto e usa la chiusura `</iframe>`. Puoi limitare le capacità del documento incorporato con `sandbox`. L’attributo vuoto applica tutte le restrizioni del sandbox, tra cui il blocco degli script.

~~~html
<iframe src="orari.html" title="Orari della biblioteca" loading="lazy"
        width="640" height="340" sandbox></iframe>
<p><a href="orari.html">Apri la pagina degli orari</a></p>
~~~

Alcuni siti impediscono l’incorporamento tramite le proprie intestazioni HTTP. Il link accanto al riquadro offre un accesso diretto.

## 42. Incorporare video YouTube

In YouTube apri **Condividi**, poi **Incorpora** e copia il codice fornito. L’URL del player usa `/embed/ID_VIDEO`. Sostituisci `ID_VIDEO` con l’identificatore di un video che permette l’incorporamento e aggiorna il titolo. La modalità di privacy avanzata usa il dominio `youtube-nocookie.com`.

~~~html
<iframe src="https://www.youtube-nocookie.com/embed/ID_VIDEO"
        title="YouTube: lettura di gruppo" width="560" height="315"
        loading="lazy" allowfullscreen></iframe>
~~~

Servi la pagina via HTTP e verifica il player, lo schermo intero e la disponibilità dei sottotitoli. Se il video non può essere incorporato, aggiungi un collegamento alla sua pagina su YouTube.

## 43. SVG

SVG descrive forme vettoriali. Puoi collegare un file SVG con `img` oppure scrivere `svg` direttamente nell’HTML. `viewBox` definisce il sistema di coordinate. Nell’esempio va da 0 a 48 in orizzontale e in verticale. Cambiando larghezza e altezza, la forma viene ridimensionata.

~~~html
<svg viewBox="0 0 48 48" width="96" height="96"
     role="img" aria-labelledby="titolo-cerchio">
  <title id="titolo-cerchio">Cerchio blu</title>
  <circle cx="24" cy="24" r="18" fill="#245789"/>
</svg>
~~~

Per un SVG informativo inline, associa un nome accessibile come nell’esempio. Per un file usato con `img`, fornisci il nome con `alt`.

## 44. Icone

Quando un’icona accompagna un’etichetta visibile che esprime già l’azione, nascondi l’icona alle tecnologie assistive con `aria-hidden="true"`. Un controllo con la sola icona deve comunque avere un nome accessibile, per esempio tramite `aria-label`.

~~~html
<a href="index.html">
  <svg viewBox="0 0 24 24" width="20" height="20"
       aria-hidden="true" focusable="false">
    <path fill="currentColor" d="M12 3 2 12h3v9h5v-6h4v6h5v-9h3z"/>
  </svg>
  Pagina iniziale
</a>
~~~

`currentColor` usa il colore del testo. Prova a cambiare il colore del link in CSS e verifica che l’icona lo segua.

## 45. Esercizio 9

**Consegna.** Completa `eventi/index.html` come pagina della lettura di gruppo. Includi titolo e descrizione, navigazione con pagina corrente, icona decorativa, immagine responsive con didascalia, video con didascalie in italiano e una trascrizione navigabile. Aggiungi un secondo contenuto in iframe, scegliendo la pagina orari o un video YouTube incorporabile.

**Verifica.** Segui il menu con Tab e Invio. Conferma che il link alla trascrizione raggiunga il titolo e che il lettore mostri i sottotitoli a tempo. Controlla la selezione della foto su schermi stretti e larghi e prova l’iframe dal server locale.

**Soluzione.** Salva questo documento in `eventi/index.html`. Usa i file degli esercizi 7 e 8 nelle cartelle `immagini/` e `media/` accanto a `orari.html`. I percorsi con `../` risalgono alla cartella principale. L’icona è decorativa perché il link ha già un’etichetta.

~~~html
<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Lettura di gruppo | Biblioteca di quartiere</title>
  <meta name="description" content="Guarda la lettura di gruppo e consulta gli orari.">
  <style>
    img, video, iframe { max-width: 100%; }
    img { height: auto; }
  </style>
</head>
<body>
  <nav aria-label="Navigazione principale">
    <ul>
      <li>
        <a href="../index.html">
          <svg viewBox="0 0 24 24" width="20" height="20"
               aria-hidden="true" focusable="false">
            <path fill="currentColor" d="M12 3 2 12h3v9h5v-6h4v6h5v-9h3z"/>
          </svg>
          Pagina iniziale
        </a>
      </li>
      <li><a href="../orari.html">Orari</a></li>
      <li><a href="index.html" aria-current="page">Eventi</a></li>
    </ul>
  </nav>
  <main>
    <h1>Lettura di gruppo</h1>
    <figure>
      <picture>
        <source media="(max-width: 600px)" srcset="../immagini/ingresso-dettaglio.jpg">
        <img src="../immagini/ingresso.jpg" alt="Ingresso con rampa di accesso"
             width="800" height="450">
      </picture>
      <figcaption>Accesso da via delle Betulle.</figcaption>
    </figure>
    <h2>Saluto di apertura</h2>
    <video controls preload="metadata" width="640" src="../media/lettura.mp4">
      <track kind="captions" src="../media/lettura-it.vtt" srclang="it"
             label="Italiano" default>
    </video>
    <p><a href="#trascrizione">Leggi la trascrizione del saluto</a></p>
    <h2 id="trascrizione">Trascrizione del saluto</h2>
    <p>[Applausi] Benvenuti alla lettura di gruppo.</p>
    <h2>Orari di visita</h2>
    <iframe src="../orari.html" title="Orari della biblioteca" loading="lazy"
            width="640" height="340" sandbox></iframe>
    <p><a href="../orari.html">Apri la pagina degli orari</a></p>
  </main>
</body>
</html>
~~~

[Indice del corso](../README.md) · [Tabelle HTML](06-tabelle.md)
