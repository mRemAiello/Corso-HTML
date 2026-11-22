# Struttura e testo

## 1. Struttura di base di una pagina HTML

HTML descrive la struttura e il significato dei contenuti di una pagina. Crea un file `index.html` con questo documento.

~~~html
<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8">
  <title>Biblioteca di quartiere</title>
</head>
<body>
  <h1>Biblioteca di quartiere</h1>
  <p>La biblioteca è aperta dal martedì al sabato.</p>
</body>
</html>
~~~

Il doctype fa usare al browser la modalità standard. `html` racchiude il documento, `head` contiene i metadati e `body` contiene ciò che la pagina presenta al lettore.

## 2. Gli elementi HTML

In `<p>Benvenuti!</p>`, `<p>` è il tag di apertura, il testo è il contenuto e `</p>` è il tag di chiusura. Tutti e tre formano l’elemento. Un attributo si scrive nel tag di apertura, come `lang="it"` in `<html lang="it">`.

Gli elementi possono essere annidati. Chiudi ciascun elemento prima di chiudere quello che lo contiene, come in `<p>Entrata <strong>gratuita</strong>.</p>`. Gli elementi vuoti, come `img`, `meta` e `br`, hanno solo il tag di apertura.

## 3. Elementi block e inline

Con gli stili predefiniti, un paragrafo genera un riquadro di blocco e comincia su una nuova riga. Un elemento inline come `em` scorre all’interno della riga di testo e può andare a capo con la frase.

~~~html
<p>Ogni prestito dura <em>tre settimane</em>.</p>
<p>Puoi chiedere un rinnovo al banco.</p>
~~~

Apri il documento e riduci la larghezza della finestra. Nota come si distribuisce il testo. Il CSS può cambiare la disposizione con `display`. Le regole di annidamento HTML dipendono dal modello di contenuto dell’elemento. Per esempio, un `p` può contenere `em`, ma non un altro `p`.

## 4. La sezione head nel dettaglio

~~~html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Orari e servizi | Biblioteca di quartiere</title>
  <meta name="description" content="Consulta gli orari e i servizi della biblioteca.">
  <link rel="stylesheet" href="stili.css">
  <script src="app.js" defer></script>
</head>
~~~

- `charset` dichiara la codifica. Mettilo all’inizio del documento, entro i primi 1024 byte.
- `viewport` adatta la larghezza iniziale della pagina allo schermo del dispositivo.
- `title` compare nella scheda del browser. Scegli un titolo specifico per ciascuna pagina.
- `description` riassume la pagina. Un motore di ricerca può usarla per lo snippet.
- `link` carica il foglio di stile. `script` con `defer` fa eseguire lo script classico esterno dopo l’analisi del documento. Inserisci queste righe quando hai i relativi file.

## 5. Titoli

Usa `h1` per il titolo principale, `h2` per le sezioni e `h3` per le sottosezioni. I livelli arrivano a `h6`. La gerarchia permette a chi usa uno screen reader di scorrere la pagina per titoli. Per cambiare la dimensione di un titolo, usa CSS.

~~~html
<h1>Biblioteca di quartiere</h1>
<h2>Servizi</h2>
<h3>Prestito a domicilio</h3>
<h2>Orari</h2>
~~~

## 6. Paragrafi

Racchiudi ogni unità di testo in un `p`. Nei paragrafi, gli spazi e i ritorni a capo nel sorgente vengono di norma compressi in un unico spazio. Usa `br` quando il ritorno a capo fa parte del contenuto, per esempio in un indirizzo postale. Regola la distanza tra paragrafi con CSS.

~~~html
<p>Per fare la tessera, porta un documento di identità.</p>
<p>Biblioteca di quartiere<br>Via delle Betulle 8</p>
~~~

## 7. Attributo lang sugli elementi

`lang="it"` sulla radice è ereditato dagli elementi discendenti. Se inserisci un passaggio in un’altra lingua, dichiarala sul passaggio. L’attributo aiuta gli screen reader a scegliere la pronuncia e permette al browser di applicare regole tipografiche adatte alla lingua.

~~~html
<p>Il nostro motto è <span lang="en">Read together</span>.</p>
~~~

Usa codici BCP 47 come `it`, `en` o `pt-BR` quando serve specificare anche la variante regionale.

## 8. Esercizio 1

**Consegna.** Crea la pagina iniziale. Scrivi un titolo per la scheda, una descrizione, un titolo principale e una sezione con gli orari. Aggiungi uno slogan in inglese con la lingua dichiarata.

**Verifica.** Controlla il titolo nella scheda e il testo nella pagina. Verifica nel sorgente che il documento sia in italiano e lo slogan in inglese.

**Soluzione.** Il titolo della scheda identifica la pagina e il titolo nel corpo introduce i contenuti. `span` limita il cambio di lingua allo slogan.

~~~html
<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Orari | Biblioteca di quartiere</title>
  <meta name="description" content="Gli orari della biblioteca di quartiere.">
</head>
<body>
  <h1>Biblioteca di quartiere</h1>
  <p>Il nostro motto è <span lang="en">Read together</span>.</p>
  <h2>Orari</h2>
  <p>Dal martedì al sabato, dalle 10 alle 18.</p>
</body>
</html>
~~~

[Indice del corso](../README.md) · [Formattazione, liste e citazioni](02-testo.md)
