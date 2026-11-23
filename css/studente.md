# CSS · Studente

Apri gli esempi nel browser. Per ogni esercizio, lavora nella tua copia del repository così da conservare i percorsi dei fogli di stile e delle immagini. Apri `esercizio.html`, modifica `esercizio.css`, salva e ricarica. Gli esempi usano file locali del repository.

## Fondamenti e DevTools

[Apri il demo](esempi/01-fondamenti/esempio.html) · [Leggi il CSS](esempi/01-fondamenti/esempio.css)

[Apri la pagina con gli stili predefiniti](esempi/01-fondamenti/default.html) per il confronto.

### 1. CSS di default

Il foglio di stile del browser, detto user agent stylesheet, assegna per esempio margini ai paragrafi e marcatori alle liste. Apri anche la versione senza CSS e confrontale.

### 2. Come inserire CSS

Collega un file riutilizzabile con `<link rel="stylesheet" href="esempio.css">` nel `head`. Un blocco `<style>` vale per il documento, mentre `style="color: teal"` riguarda il singolo elemento. Prova i tre modi su una copia.

Nella pagina di prova, il file esterno imposta il colore di base, il blocco nel `head` aggiunge una sottolineatura e l’attributo sulla seconda frase cambia il suo colore. In DevTools individua l’origine di ciascuna dichiarazione.

[Prova i tre modi di inserimento](esempi/01-fondamenti/inserimento.html)

### 3. Come viene applicato il CSS

Il browser analizza HTML e CSS, associa i selettori agli elementi, risolve i valori delle proprietà e usa tali valori per calcolare il layout e dipingere la pagina. Una dichiarazione non valida viene in genere ignorata.

### 4. Spiegazione DOM

Il DOM rappresenta il documento come un albero di nodi. Nel demo `main` contiene `article`, che contiene `p`. Nel pannello Elementi espandi questi nodi. Il DOM può cambiare dopo il caricamento.

### 5. Sintassi

In `.avviso { color: #17435c; }` trovi selettore, blocco e dichiarazione. La dichiarazione associa una proprietà a un valore, e il punto e virgola la separa dalle altre.

### 6. Commenti

Scrivi `/* nota */` per spiegare la ragione di una regola. I commenti CSS non si annidano. Prova a disattivare temporaneamente una dichiarazione racchiudendola in un commento.

### 7. Cascata

Tra dichiarazioni pertinenti, il browser valuta origine e importanza, inclusi i layer, prima della specificità. Quando i criteri precedenti sono pari, l’ordine risolve il conflitto. Scambia l’ordine delle due regole del demo per lo stesso selettore.

### 8. Ereditarietà

Proprietà come `color` e `font-family` passano normalmente dal genitore ai figli privi di un proprio valore. Proprietà come `border` no. `inherit` chiede esplicitamente il valore del genitore.

### 9. Specificità

Confronta nell’ordine ID, classi/attributi/pseudo-classi, poi elementi/pseudo-elementi. `#notizia` ha peso `1-0-0`, `.avviso` ha `0-1-0`. Il confronto vale a parità dei criteri di cascata precedenti.

### 10. Utilizzare DevTools

Seleziona un elemento con Ispeziona. In Stili individua le dichiarazioni barrate e in Computed/Calcolato espandi `color` per trovare la dichiarazione vincente. Le modifiche nella pagina si perdono al ricaricamento.

### 11. Esercizio 1

**Consegna.** Dai al primo paragrafo la classe avviso e usa due regole per quella classe con colori diversi. Aggiungi una regola per l’ID notizia già presente. Indica quale colore vince e perché.

[Apri lo starter](esempi/01-fondamenti/esercizio.html) · [File CSS da modificare](esempi/01-fondamenti/esercizio.css)

**Verifica.** L’ID vince sulle due classi. Disattivandolo negli strumenti vince la seconda classe. Il paragrafo senza classe o ID eredita il colore dell’articolo.

## Selettori di base

[Apri il demo](esempi/02-selettori/esempio.html) · [Leggi il CSS](esempi/02-selettori/esempio.css)

### 12. Categorie di selettori

Un selettore semplice testa un criterio. In `p.novita` due selettori semplici descrivono lo stesso elemento. Un combinatore può invece esprimere una relazione fra elementi. Una virgola indica alternative.

### 13. Globale

Il selettore universale `*` corrisponde a qualsiasi elemento e non aggiunge specificità. Nel demo applica `box-sizing` in modo uniforme agli elementi.

### 14. Elementi

Il selettore di tipo `p` seleziona tutti i paragrafi. Usalo per impostazioni di base comuni.

### 15. ID

Con `#incontro` selezioni l’elemento con quell’ID. L’ID deve essere univoco nel documento e può servire come destinazione di un link.

### 16. Classi

Con `.novita` selezioni gli elementi la cui lista di classi contiene `novita`. Più elementi possono condividere la stessa classe.

### 17. Liste di selettori

In `h2, p` ciascun selettore è un’alternativa. Se un selettore è invalido, la normale lista separata da virgole viene scartata.

### 18. Esercizio 2

**Consegna.** Imposta uno stile per tutti i paragrafi, aggiungi un evidenziatore riutilizzabile e usa l’ID per distinguere un solo elemento. Raccogli i margini condivisi di titolo e paragrafi in una lista.

[Apri lo starter](esempi/02-selettori/esercizio.html) · [File CSS da modificare](esempi/02-selettori/esercizio.css)

**Verifica.** I due elementi con classe sono evidenziati, solo il primo paragrafo ha un bordo inferiore e il terzo paragrafo ha il solo stile comune.

## Selettori di attributo

[Apri il demo](esempi/03-attributi/esempio.html) · [Leggi il CSS](esempi/03-attributi/esempio.css)

### 19. Attributi

Usa `[download]` per la presenza, `[aria-current="page"]` per il valore esatto, `[href^="https://"]` per l’inizio e `[href$=".html"]` per la fine. `[attr*="testo"]` trova una sottostringa. Un selettore di attributo contribuisce alla colonna delle classi.

### 20. Esercizio 3

**Consegna.** Evidenzia la pagina corrente, distingui il link di download e marca il link HTTPS con un bordo. Usa selettori di attributo e verifica cosa cambia quando sposti aria-current.

[Apri lo starter](esempi/03-attributi/esercizio.html) · [File CSS da modificare](esempi/03-attributi/esercizio.css)

**Verifica.** L’evidenziatore segue aria-current, la sottolineatura doppia appartiene al download e solo il link HTTPS ha il bordo.

## Pseudo-classi, pseudo-elementi e combinatori

[Apri il demo](esempi/04-relazioni/esempio.html) · [Leggi il CSS](esempi/04-relazioni/esempio.css)

### 21. Pseudo-classi e pseudo-elementi

Una pseudo-classe seleziona stati o posizioni come `:focus-visible` e `:first-child`. Un pseudo-elemento come `::before` o `::first-letter` consente di stilizzare una parte dell’elemento. Usa contenuto generato per dettagli decorativi.

### 22. Combinatori

Uno spazio indica un discendente, `>` un figlio diretto, `+` il fratello immediatamente successivo e `~` i fratelli successivi. Confronta `.agenda li` e `.agenda > li` sulla lista annidata.

### 23. Esercizio 4

**Consegna.** Evidenzia il primo figlio diretto dell’agenda, aggiungi un indicatore decorativo al gruppo e uno stile di focus al link. Distingui il paragrafo immediatamente dopo il titolo.

[Apri lo starter](esempi/04-relazioni/esercizio.html) · [File CSS da modificare](esempi/04-relazioni/esercizio.css)

**Verifica.** La voce annidata resta senza sfondo, Tab mostra un contorno sul link e solo il primo dei due paragrafi subito sotto il titolo riceve il bordo.

## Colori e decorazione

[Apri il demo](esempi/05-colori/esempio.html) · [Leggi il CSS](esempi/05-colori/esempio.css)

### 24. Tipi di colori in CSS

Un colore si può esprimere con un nome, HEX, `rgb()` o `hsl()`. Per esempio `#006855` equivale a `rgb(0 104 85)`. Una barra introduce l’alpha, come in `rgb(0 0 0 / .18)`.

### 25. Nuovi colori in CSS

OKLCH esprime luminosità percettiva, croma e tinta. Definisci prima un colore compatibile. Se usi una custom property, sostituiscila dentro `@supports (color: oklch(45% .10 174))`, come nel demo. `color(display-p3 …)` consente di esprimere colori in un gamut più ampio.

### 26. Psicologia dei colori

Un verde può evocare natura in un contesto e indicare un’azione riuscita in un altro. Le associazioni dipendono da cultura e contesto. Confronta interpretazioni e accompagna lo stato con testo.

### 27. Creare una palette

Assegna ruoli a sfondo, superficie, testo e accento. Registra le scelte in custom properties come `--superficie`. Verifica i colori nelle combinazioni in cui appaiono davvero.

### 28. Modalità scura

Interroga `prefers-color-scheme` e sostituisci i colori per ruolo. Usa `color-scheme` per consentire al browser di adattare i controlli nativi. Controlla i due temi con l’emulazione.

### 29. Background color

Con `background-color` imposti il colore della superficie. Il colore rimane sotto l’immagine di sfondo e copre anche il padding.

### 30. Contrasto tra colori

Per WCAG AA, testo normale almeno 4,5:1, testo grande almeno 3:1. Verifica con lo strumento di contrasto nel selettore colori di DevTools. Se ci sono sfumature, controlla anche la zona meno leggibile.

### 31. Background image

Puoi usare `url()` o un gradiente. Un’immagine decorativa va bene come sfondo. Per una foto informativa usa un elemento `img` con alternativa testuale.

### 32. Bordi

Con `border` imposti spessore, stile e colore. Il bordo partecipa al box model. `border-radius` arrotonda gli angoli.

### 33. Outline

Un `outline` si disegna fuori dal bordo e non modifica le dimensioni. `outline-offset` lo distanzia. Mantieni visibile il focus.

### 34. Box shadow

In `0 .25rem .8rem rgb(0 0 0 / .18)` trovi offset orizzontale, verticale e sfocatura. L’ombra non riserva spazio nel layout.

### 35. Esercizio 5

**Consegna.** Crea la scheda evento con palette a ruoli, temi chiaro e scuro, una decorazione sul titolo e un focus visibile. Verifica il contrasto del testo in entrambi i temi.

[Apri lo starter](esempi/05-colori/esercizio.html) · [File CSS da modificare](esempi/05-colori/esercizio.css)

**Verifica.** Il tema segue la preferenza di sistema, il titolo conserva il testo leggibile e il link ha un contorno visibile quando riceve focus da tastiera.

## Box model e spaziature

[Apri il demo](esempi/06-box-model/esempio.html) · [Leggi il CSS](esempi/06-box-model/esempio.css)

### 36. Box model

Il riquadro comprende contenuto, padding, bordo e margine. Con `content-box` la larghezza dichiarata riguarda il contenuto, con `border-box` comprende anche padding e bordo.

### 37. Margini

I margini separano i riquadri. In normal flow alcuni margini verticali dei blocchi possono collassare. Per centrare un riquadro con larghezza limitata usa `margin-inline: auto`.

### 38. Padding

Il padding separa contenuto e bordo. `padding-inline` e `padding-block` seguono gli assi della scrittura. Il padding non accetta valori negativi.

### 39. Dimensioni

Usa `max-inline-size` per un limite che lascia restringere la scheda e `min-block-size` se serve una dimensione verticale minima. Un’altezza fissa può far fuoriuscire il testo ingrandito.

### 40. Esercizio 6

**Consegna.** Centra una scheda larga al massimo 26rem. Aggiungi padding e bordo senza superare il limite. Confronta in DevTools le dimensioni con content-box e border-box.

[Apri lo starter](esempi/06-box-model/esercizio.html) · [File CSS da modificare](esempi/06-box-model/esercizio.css)

**Verifica.** La scheda resta nella finestra stretta. Con border-box e spazio disponibile misura al massimo 26rem, inclusi padding e bordo.

## Unità di misura

[Apri il demo](esempi/07-unita/esempio.html) · [Leggi il CSS](esempi/07-unita/esempio.css)

### 41. Unità di misura

I `px` sono pixel CSS. `rem` segue la dimensione di font della radice, `em` quella dell’elemento, salvo in `font-size`, dove segue il genitore. Le percentuali dipendono dalla proprietà e dal suo riferimento. `ch` usa la misura di avanzamento dello zero.

### 42. Nuove unità di misura

Le unità `svh`, `lvh` e `dvh` si riferiscono al viewport piccolo, grande e dinamico. Prova `svh` per una dimensione minima stabile su mobile. `cqi` misura l’1% della dimensione inline del contenitore di query.

### 43. Esercizio 7

**Consegna.** Limita la larghezza della scheda a 65ch, dai al contenuto un padding fluido con clamp e imposta un’altezza minima adatta a una finestra mobile. Controlla anche allo zoom 200%.

[Apri lo starter](esempi/07-unita/esercizio.html) · [File CSS da modificare](esempi/07-unita/esercizio.css)

**Verifica.** La scheda si restringe con la finestra, il padding resta tra 1rem e 2rem e il contenuto rimane leggibile a zoom elevato.

## Tipografia e testo

[Apri il demo](esempi/08-tipografia/esempio.html) · [Leggi il CSS](esempi/08-tipografia/esempio.css)

### 44. Dimensioni e margini inline

In un elemento inline non sostituito, come `span`, larghezza, altezza e margini verticali non spostano le righe. `inline-block` consente di dimensionare il riquadro mantenendolo nella riga.

### 45. Font family

Elenca font in ordine di preferenza. Usa le virgolette per nomi composti e termina con una famiglia generica, per esempio `Georgia, "Times New Roman", serif`.

### 46. Copyright dei font

Controlla la licenza per distribuzione, incorporamento web e modifiche. Una licenza desktop può avere termini diversi da quella web. Conserva l’avviso di licenza quando richiesto.

### 47. Web fonts

Con `@font-face` assegni un nome e indichi la risorsa, per esempio `src: url("lettura.woff2") format("woff2")`. `font-display: swap` mostra prima il fallback. Il demo usa font di sistema e funziona senza rete.

Per fare una prova, aggiungi un file WOFF2 autorizzato accanto al CSS. Ricarica e controlla in Rete che il file venga scaricato. Togli temporaneamente il file per osservare il fallback.

~~~css
@font-face {
  font-family: "Lettura";
  src: url("lettura.woff2") format("woff2");
  font-style: normal;
  font-weight: 400;
  font-display: swap;
}

.lettura {
  font-family: "Lettura", system-ui, sans-serif;
}
~~~

### 48. Abbinare font insieme

Prova un serif per i titoli e un sans-serif per le istruzioni. Valuta peso, dimensione apparente e leggibilità. Due gerarchie si possono creare anche con una sola famiglia.

### 49. Psicologia dei font

Una scelta tipografica può suggerire formalità o familiarità in base al genere e al pubblico. Confronta versioni dello stesso titolo e chiedi a persone diverse come le percepiscono.

### 50. Stile dei font

Controlla dimensione e peso con `font-size` e `font-weight`, e l’inclinazione con `font-style`. Usa `em` e `strong` quando vuoi esprimere enfasi o importanza nel contenuto.

### 51. Text direction

Dichiara la direzione di base con `dir="rtl"` in HTML. Usa `dir="auto"` per testo di direzione sconosciuta e `text-align: start` per seguire la direzione.

### 52. Text shadow

Una leggera `text-shadow: 0 1px 2px …` può dare profondità al titolo. Confronta la leggibilità con e senza ombra.

### 53. Text layout

Con `line-height: 1.6` dai spazio tra le righe. `max-inline-size: 65ch` offre un limite approssimativo alla lunghezza delle righe.

### 54. Overflow

Usa `overflow-wrap: anywhere` per spezzare una parola lunga quando serve. `overflow: auto` aggiunge scorrimento se necessario. Con `hidden` il contenuto fuori dal riquadro è tagliato alla vista.

### 55. Esercizio 8

**Consegna.** Abbina font di sistema, trasforma il badge in inline-block, preserva la direzione del testo arabo e rendi leggibile il riferimento lungo su mobile.

[Apri lo starter](esempi/08-tipografia/esercizio.html) · [File CSS da modificare](esempi/08-tipografia/esercizio.css)

**Verifica.** Il badge ha padding anche verticale, l’arabo si allinea a destra e il riferimento va a capo senza scorrimento orizzontale.

## Link, liste e tabelle

[Apri il demo](esempi/09-contenuti/esempio.html) · [Leggi il CSS](esempi/09-contenuti/esempio.css)

### 56. Stile dei link

Mantieni riconoscibili i link con la sottolineatura nel testo. Prova `:hover` e `:focus-visible`. In `:visited` solo alcune proprietà, soprattutto di colore, sono ammesse per tutelare la privacy.

### 57. Accessibilità link esterni

Usa un testo che identifichi la destinazione. Se apri una nuova scheda, dichiaralo nel testo del link e aggiungi `rel="noopener"` insieme a `target="_blank"`.

### 58. Stile delle liste

Con `list-style-type` scegli il marcatore. `::marker` permette di personalizzarne il colore preservando la lista HTML.

### 59. Stile delle tabelle

Usa `caption` e intestazioni `th` con `scope`. Con `border-collapse: collapse` le celle condividono i bordi. Limita l’eventuale scorrimento orizzontale a un contenitore della tabella.

### 60. Esercizio 9

**Consegna.** Stila il collegamento esterno, i marcatori e la tabella degli orari. Controlla focus, intestazioni e comportamento a larghezza ridotta.

[Apri lo starter](esempi/09-contenuti/esercizio.html) · [File CSS da modificare](esempi/09-contenuti/esercizio.css)

**Verifica.** Il testo del link annuncia la nuova scheda, Tab mostra il focus e i bordi aiutano a seguire righe e colonne. Il contenitore può scorrere se la tabella supera lo spazio.

## Display e posizionamento

[Apri il demo](esempi/10-posizionamento/esempio.html) · [Leggi il CSS](esempi/10-posizionamento/esempio.css)

### 61. Display

`block` e `inline` cambiano il comportamento del riquadro nel flusso. `none` lo rimuove dal layout e normalmente anche dall’albero di accessibilità.

### 62. Position

`relative` conserva lo spazio nel flusso e può fare da riferimento per un figlio `absolute`. `absolute` esce dal flusso. Prova anche `fixed` per un elemento ancorato al viewport e `sticky` con un inset per osservare l’aggancio durante lo scroll.

### 63. Z-index

`z-index` ordina i livelli all’interno del contesto di sovrapposizione. Un figlio con valore alto non supera il contesto di un genitore collocato sotto un altro contesto.

### 64. Float

`float` consente al testo di circondare un elemento. Applica `display: flow-root` al contenitore per includere il float nella sua altezza.

### 65. Object fit

`cover` riempie il riquadro preservando le proporzioni e può tagliare i bordi. `contain` mostra tutta l’immagine. Prova le due modalità a parità di dimensioni.

### 66. Esercizio 10

**Consegna.** Crea una didascalia sopra la foto, ritaglia la foto con cover e fai scorrere il testo attorno alla figura. Verifica che il bordo dell’articolo racchiuda l’intera figura.

[Apri lo starter](esempi/10-posizionamento/esercizio.html) · [File CSS da modificare](esempi/10-posizionamento/esercizio.css)

**Verifica.** La didascalia rimane nella figura, la foto mantiene le proporzioni e il bordo include il float anche con poco testo.

## Trasformazioni e animazioni

[Apri il demo](esempi/11-movimento/esempio.html) · [Leggi il CSS](esempi/11-movimento/esempio.css)

### 67. Transform

`translate`, `rotate` e `scale` trasformano la resa del riquadro senza ridisporre i suoi vicini. In una lista di funzioni l’ordine cambia il risultato.

### 68. Transition

Con `transition: transform 180ms ease-out` il browser interpola due valori quando cambia lo stato. Indica le proprietà da animare.

### 69. Animazioni

Usa `@keyframes` per definire fasi e `animation` per avviarle. Con `prefers-reduced-motion` rispetti la preferenza di chi vuole ridurre il movimento.

### 70. Esercizio 11

**Consegna.** Anima una sola volta all’apertura e applica una transizione all’interazione con il link. Verifica con mouse, tastiera e preferenza di movimento ridotto.

[Apri lo starter](esempi/11-movimento/esercizio.html) · [File CSS da modificare](esempi/11-movimento/esercizio.css)

**Verifica.** Al caricamento compare una breve animazione. Il link si sposta con hover o focus e resta fermo con movimento ridotto. Il focus rimane visibile.

## Normal flow, Grid e Masonry

[Apri il demo](esempi/12-griglia/esempio.html) · [Leggi il CSS](esempi/12-griglia/esempio.css)

### 71. Introduzione ai layout

Scegli in base al contenuto. Grid allinea righe e colonne. Flexbox organizza gli elementi principalmente lungo un asse. Il flusso normale offre già una disposizione lineare leggibile.

### 72. Normal flow

I riquadri di blocco si succedono lungo l’asse di blocco, mentre il testo inline si distribuisce nelle righe. Disattiva `display: grid` per vedere l’ordine di partenza.

### 73. Grid layout

`grid-template-columns` definisce le tracce. `repeat(auto-fit, minmax(min(100%, 12rem), 1fr))` adatta il numero di colonne allo spazio disponibile.

### 74. Masonry layout

Una disposizione masonry distribuisce elementi di altezza diversa riempiendo gli spazi verticali senza allineare tutte le righe. La sintassi nativa CSS Grid Lanes è in evoluzione e il supporto varia. Il demo offre una griglia utilizzabile e abilita Grid Lanes solo se il browser riconosce la proprietà e il valore.

### 75. Esercizio 12

**Consegna.** Disponi schede di altezza diversa con Grid. Prova finestre strette e larghe, poi verifica se il browser attiva Grid Lanes. Mantieni l’ordine del DOM.

[Apri lo starter](esempi/12-griglia/esercizio.html) · [File CSS da modificare](esempi/12-griglia/esercizio.css)

**Verifica.** Con Grid le schede passano a una colonna quando serve e le righe restano allineate. Se disponibile, Grid Lanes impacchetta le schede in colonne. L’ordine di tabulazione segue i link nel sorgente.

## Layout multicolonna

[Apri il demo](esempi/13-colonne/esempio.html) · [Leggi il CSS](esempi/13-colonne/esempio.css)

### 76. Multi-column layout

`column-width` propone una larghezza per le colonne, `column-count` ne limita il numero quando è combinato con la larghezza. Il testo scorre lungo una colonna prima di passare alla successiva. `break-inside: avoid` chiede di mantenere insieme un blocco quando possibile.

### 77. Esercizio 13

**Consegna.** Organizza il bollettino in fino a tre colonne con larghezza indicativa di 15rem. Evita, quando c’è spazio, di dividere ciascuna sezione tra due colonne.

[Apri lo starter](esempi/13-colonne/esercizio.html) · [File CSS da modificare](esempi/13-colonne/esercizio.css)

**Verifica.** Lo spazio ridotto produce una colonna. Allargando la finestra compaiono altre colonne e le sezioni brevi restano intere.

## Flexbox

[Apri il demo](esempi/14-flessibile/esempio.html) · [Leggi il CSS](esempi/14-flessibile/esempio.css)

### 78. Flexbox

`flex-direction` imposta l’asse principale. `justify-content` distribuisce spazio lungo quell’asse e `align-items` allinea sull’asse trasversale. `flex-wrap` consente più righe. `flex: 1 1 12rem` imposta crescita, riduzione e base.

### 79. Esercizio 14

**Consegna.** Costruisci una barra di collegamenti flessibile con gap e ritorno a capo. Fai crescere gli elementi partendo da una base di 12rem e verifica l’ordine con Tab.

[Apri lo starter](esempi/14-flessibile/esercizio.html) · [File CSS da modificare](esempi/14-flessibile/esercizio.css)

**Verifica.** I link occupano lo spazio disponibile, vanno a capo su schermi stretti e conservano l’ordine del DOM.

## Responsive design e media query

[Apri il demo](esempi/15-responsivo/esempio.html) · [Leggi il CSS](esempi/15-responsivo/esempio.css)

### 80. Concetto di responsive design

Parti da una pagina fluida che funziona in poco spazio. Scegli il punto di cambio dove il contenuto richiede una nuova disposizione. Il meta tag viewport rende utile la larghezza reale in pixel CSS sui dispositivi mobili.

### 81. DevTools responsive

Apri DevTools, attiva la barra dei dispositivi e prova larghezze libere, per esempio 320, 600 e 1000 pixel CSS. Prova a passare anche lo zoom al 200% in una finestra normale.

### 82. Media query

`@media (min-width: 42rem)` applica regole quando il viewport raggiunge la soglia. Si possono interrogare anche preferenze come `prefers-reduced-motion` o tipi di media come `print`.

### 83. Esercizio 15

**Consegna.** Disponi contenuto e orari in una colonna e passa a due da 42rem. Verifica appena sotto e sopra la soglia e con lo zoom.

[Apri lo starter](esempi/15-responsivo/esercizio.html) · [File CSS da modificare](esempi/15-responsivo/esercizio.css)

**Verifica.** Sotto soglia gli orari seguono il contenuto. Sopra soglia sono affiancati. Il testo rimane leggibile e la finestra non scorre orizzontalmente.

## Container query

[Apri il demo](esempi/16-contenitori/esempio.html) · [Leggi il CSS](esempi/16-contenitori/esempio.css)

### 84. Container query

Dichiara `container: zona / inline-size` sull’antenato e interroga la sua larghezza con `@container zona (min-width: 26rem)`. Le regole agiscono sui discendenti del contenitore. La scheda può cambiare disposizione nella zona ampia e restare verticale nella colonna stretta anche nello stesso viewport.

**Prova.** Con una finestra larga confronta le due schede. Restringi la finestra fino a portare anche la seconda zona sotto 26rem e osserva il cambio.
