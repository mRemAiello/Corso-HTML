# Formattazione, liste e citazioni

## 9. Elementi di formattazione

Scegli l’elemento in base al significato. `strong` indica importanza, `em` segnala enfasi e `mark` evidenzia un testo pertinente al contesto, come un termine trovato in una ricerca. `b` richiama l’attenzione senza indicare particolare importanza, mentre `i` può indicare un termine tecnico o una voce diversa. Usa CSS per effetti puramente visivi.

~~~html
<p><strong>Iscrizione obbligatoria.</strong> Puoi iscriverti <em>anche</em> al banco.</p>
<p>Risultato della ricerca: corso di <mark>lettura</mark> ad alta voce.</p>
~~~

## 10. Esercizio 2

**Consegna.** Scrivi un avviso che dia importanza a una scadenza, sottolinei con enfasi che l’iscrizione è possibile anche di persona e mostri una corrispondenza di ricerca.

**Verifica.** Leggi l’avviso senza pensare a grassetto e corsivo. Controlla che ogni elemento aggiunga il significato richiesto.

**Soluzione.** L’intera scadenza è importante. L’enfasi sulla parola «anche» comunica che il banco è un’opzione aggiuntiva.

~~~html
<p><strong>Iscriviti entro venerdì.</strong> Puoi iscriverti <em>anche</em> al banco.</p>
<p>Risultato per «lettura»: Laboratorio di <mark>lettura</mark>.</p>
~~~

## 11. Commenti

Il browser non mostra i commenti nella pagina, ma chiunque può leggerli nel sorgente. Usali per note di manutenzione. Tieni le informazioni riservate fuori dal sorgente ed evita di annidare i commenti.

~~~html
<!-- Aggiornare gli orari a ogni cambio di stagione. -->
<h2>Orari estivi</h2>
~~~

## 12. Liste puntate e numerate

Usa `ul` per elementi il cui ordine è libero e `ol` per sequenze, graduatorie o istruzioni. Le voci sono elementi `li`. Per una sottolista, inserisci la nuova lista dentro la voce a cui appartiene.

~~~html
<ul>
  <li>Romanzi</li>
  <li>Fumetti</li>
</ul>
<ol>
  <li>Cerca il libro nel catalogo.</li>
  <li>Chiedi il prestito al banco.</li>
</ol>
~~~

## 13. Liste descrittive

`dl` raccoglie associazioni tra termini `dt` e descrizioni `dd`. Può rappresentare un glossario o un insieme di proprietà. Più descrizioni possono seguire lo stesso termine.

~~~html
<dl>
  <dt>Prestito</dt>
  <dd>Ritiro gratuito di un libro per 21 giorni.</dd>
  <dt>Rinnovo</dt>
  <dd>Estensione della scadenza del prestito.</dd>
</dl>
~~~

## 14. Citazioni

Usa `q` per una citazione nel flusso del testo e `blockquote` per una citazione autonoma. Il browser solitamente aggiunge le virgolette a `q`. L’attributo `cite` può indicare l’URL della fonte e rimane nel sorgente. Per mostrare il titolo dell’opera, usa l’elemento `cite`. Colloca l’attribuzione all’esterno del blocco citato.

~~~html
<p>Il regolamento dice che <q>il prestito dura 21 giorni</q>.</p>
<blockquote cite="regolamento.html">
  <p>Ogni utente può prendere in prestito fino a tre libri.</p>
</blockquote>
<p>Fonte: <cite>Regolamento della biblioteca</cite></p>
~~~

## 15. Altri elementi utili per la formattazione

~~~html
<p><abbr title="International Standard Book Number">ISBN</abbr></p>
<p>Acqua: H<sub>2</sub>O. Area: 25 m<sup>2</sup>.</p>
<p>Ricarica con <kbd>Ctrl</kbd> + <kbd>R</kbd>.</p>
<pre><code>&lt;p&gt;Ciao!&lt;/p&gt;</code></pre>
<hr>
<p>Prossimo incontro: <time datetime="2026-12-12">12 dicembre</time>.</p>
~~~

`sub` e `sup` rappresentano pedici e apici tipografici. `kbd` indica un input dell’utente. `pre` conserva la disposizione degli spazi e `code` identifica il codice. Scrivi l’HTML da mostrare come testo usando entità quali `&lt;` e `&gt;`. `hr` segnala un cambio di tema. `time` può associare una data leggibile a un valore interpretabile dal software.

## 16. Esercizio 3

**Consegna.** Crea una sezione evento con attività in ordine, materiali liberi, una definizione, una citazione e una data leggibile dal software.

**Verifica.** Scambia due materiali e prova a scambiare due attività. Solo il secondo scambio cambia la sequenza del programma.

**Soluzione.** Le attività usano una lista numerata e il glossario associa un termine alla sua definizione.

~~~html
<h2>Lettura di gruppo</h2>
<p><time datetime="2026-12-12">12 dicembre</time></p>
<h3>Programma</h3>
<ol>
  <li>Scegliamo il brano.</li>
  <li>Leggiamo e discutiamo.</li>
</ol>
<h3>Materiali</h3>
<ul>
  <li>Quaderno</li>
  <li>Matita</li>
</ul>
<dl>
  <dt>Lettura condivisa</dt>
  <dd>Lettura e discussione di un testo in gruppo.</dd>
</dl>
<blockquote><p>Ogni partecipante può proporre un brano.</p></blockquote>
<p>Fonte: <cite>Programma della biblioteca</cite></p>
~~~

[Indice del corso](../README.md) · [Link e navigazione](03-link.md)
