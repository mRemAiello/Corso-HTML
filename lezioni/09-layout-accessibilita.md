# Layout e accessibilità

## 77. Analisi del layout di una pagina web

Apri una pagina a schermo largo e a schermo stretto. Segna navigazione, contenuto principale, aree secondarie e piè di pagina. Confronta l’ordine visivo con quello del DOM usando DevTools e poi Tab. Parti dall’ordine di lettura quando progetti il markup.

## 78. Elementi semantici

`header` introduce la pagina o una sezione. `nav` raggruppa collegamenti importanti e `main` identifica il contenuto principale. Usa `article` per contenuti autonomi, `section` per gruppi tematici con titolo, `aside` per contenuti complementari e `footer` per informazioni di chiusura.

## 79. Div e span

`div` raggruppa contenuti per applicare stili o comportamento. `span` raggruppa una parte di testo. Entrambi sono generici. Se serve comunicare un ruolo preciso, scegli l’elemento HTML corrispondente.

## 80. Classi e ID

`class` contiene nomi riutilizzabili separati da spazi. `id` identifica un singolo elemento nel documento ed è usato anche da frammenti e riferimenti tra controlli ed etichette.

~~~html
<article id="prossima-lettura" class="scheda evento">
  <h2>Prossima lettura</h2>
</article>
~~~

In CSS, `.scheda` seleziona tutti gli elementi della classe e `#prossima-lettura` identifica la scheda specifica.

## 81. Elementi br e hr

`br` introduce un’interruzione di riga significativa, ad esempio in un indirizzo. `hr` indica un cambio di tema all’interno del contenuto. Usa margini e spaziatura CSS per regolare la distanza fra riquadri.

## 82. Esercizio 14

**Consegna.** Crea la pagina dell’evento con intestazione, navigazione, un articolo, una nota complementare e un piè di pagina. Aggiungi un link per saltare direttamente al contenuto.

**Verifica.** Premi Tab appena apri la pagina e attiva il primo link con Invio. Controlla l’ordine delle regioni a schermo stretto.

**Soluzione.** L’esempio mette il link di salto all’inizio e collega il frammento a `main`. Una classe riutilizzabile applica lo sfondo ai riquadri. Il layout passa da una colonna a due quando c’è spazio. [Esempio HTML](../esempi/09-layout-accessibilita.html)

## 83. Cos’è il responsive design

Un layout responsive adatta contenuti e comandi allo spazio disponibile. Usa il meta viewport, larghezze fluide, immagini adattabili e media query dove il contenuto richiede un cambio di disposizione. Imposta inizialmente una colonna e prova ad aggiungerne una a schermi più larghi.

## 84. Cos’è l’accessibilità

Una pagina accessibile permette a persone con diverse capacità e tecnologie di percepire i contenuti, navigare e completare le azioni. Per esempio, un link con focus visibile aiuta chi usa la tastiera e le didascalie rendono percepibile l’audio di un video.

## 85. Regole dell’accessibilità

Le WCAG organizzano i requisiti nei principi percepibile, utilizzabile, comprensibile e robusto. Verifica almeno navigazione da tastiera, focus visibile, nomi dei controlli, titoli ordinati, alternative testuali e contrasto. Per il livello AA il contrasto del testo normale è in genere almeno 4,5:1. Affianca ai controlli automatici prove manuali. [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/)

## 86. Installare uno screen reader (facoltativo)

Su Windows puoi installare NVDA dal sito di NV Access. Su macOS puoi attivare VoiceOver dalle impostazioni di accessibilità. Prova a trovare il titolo della pagina, spostarti per intestazioni e leggere il nome di un campo prima di compilarlo. [NV Access](https://www.nvaccess.org/download/) · [Guida VoiceOver](https://support.apple.com/guide/voiceover/welcome/mac)

## 87. Cos’è WAI-ARIA

WAI-ARIA definisce ruoli, stati e proprietà esposti alle tecnologie assistive. Un `button` nativo offre già semantica, focus e comportamento da tastiera. Un ruolo ARIA su un elemento generico aggiunge semantica, mentre interazione e focus richiedono implementazione separata.

## 88. Implementare WAI-ARIA

Usa `aria-current="page"` per la voce di navigazione corrente, `aria-describedby` per istruzioni collegate e `role="status"` per un aggiornamento non urgente. Crea la regione di stato nel DOM prima di inserirvi il messaggio. Per i dettagli espandibili del demo, `details` e `summary` espongono lo stato attraverso il comportamento nativo.

## 89. Accessibilità dei file multimediali

Aggiungi didascalie sincronizzate con dialoghi e suoni significativi, una trascrizione per il parlato e, quando l’azione visiva comunica informazioni assenti nell’audio, una descrizione audio o un’alternativa coerente con i requisiti applicabili. Dai al lettore controlli utilizzabili da tastiera. [Demo multimediale](../esempi/05-multimedia.html)

## 90. Accessibilità mobile

Consenti lo zoom, lascia spazio tra i comandi e controlla che il contenuto si redistribuisca senza scorrimento orizzontale per il testo corrente. Evita azioni disponibili solo al passaggio del mouse. Prova in orientamento verticale e orizzontale con zoom e tastiera quando disponibile.

[Indice del corso](../README.md) · [Interazioni ed email](10-interazioni-email.md)
