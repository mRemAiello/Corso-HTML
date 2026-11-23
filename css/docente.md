# CSS · Docente

Proietta il demo, chiedi una previsione e verifica insieme il risultato in DevTools. Distribuisci il link alla guida studente per assegnare le consegne. Ogni demo collegato a un esercizio è anche una soluzione eseguibile.

## Fondamenti e DevTools

Apri prima il confronto con gli stili del browser. In Elementi individua il paragrafo, poi disattiva la regola dell’ID e infine quella della classe. Chiedi alla classe di distinguere ordine, specificità ed ereditarietà prima di ciascun passaggio.

### Esercizio 1

**Correzione.** L’ID vince sulle due classi. Disattivandolo negli strumenti vince la seconda classe. Il paragrafo senza classe o ID eredita il colore dell’articolo.

[Soluzione nel browser](esempi/01-fondamenti/esempio.html) · [CSS della soluzione](esempi/01-fondamenti/esempio.css)

## Selettori di base

Applica una classe a un secondo elemento mentre la classe osserva il selettore nella scheda Stili. Chiedi quale regola converrebbe riusare per un terzo elemento e perché ogni ID deve essere unico.

### Esercizio 2

**Correzione.** I due elementi con classe sono evidenziati, solo il primo paragrafo ha un bordo inferiore e il terzo paragrafo ha il solo stile comune.

[Soluzione nel browser](esempi/02-selettori/esempio.html) · [CSS della soluzione](esempi/02-selettori/esempio.css)

## Selettori di attributo

Sposta aria-current da una voce all’altra in DevTools. Fai confrontare presenza, corrispondenza esatta e prefisso. Controlla che il significato di pagina corrente resti espresso nell’HTML.

### Esercizio 3

**Correzione.** L’evidenziatore segue aria-current, la sottolineatura doppia appartiene al download e solo il link HTTPS ha il bordo.

[Soluzione nel browser](esempi/03-attributi/esempio.html) · [CSS della soluzione](esempi/03-attributi/esempio.css)

## Pseudo-classi, pseudo-elementi e combinatori

Confronta discendente e figlio diretto sulla lista interna. Fai provare Tab prima del puntatore e chiedi quali informazioni resterebbero disponibili se il simbolo decorativo sparisse.

### Esercizio 4

**Correzione.** La voce annidata resta senza sfondo, Tab mostra un contorno sul link e solo il primo dei due paragrafi subito sotto il titolo riceve il bordo.

[Soluzione nel browser](esempi/04-relazioni/esempio.html) · [CSS della soluzione](esempi/04-relazioni/esempio.css)

## Colori e decorazione

Fai scegliere ruoli alla palette prima di assegnare i valori. In Rendering emula il tema scuro, controlla contrasto e focus in entrambi i temi e discuti le associazioni cromatiche dei partecipanti.

### Esercizio 5

**Correzione.** Il tema segue la preferenza di sistema, il titolo conserva il testo leggibile e il link ha un contorno visibile quando riceve focus da tastiera.

[Soluzione nel browser](esempi/05-colori/esempio.html) · [CSS della soluzione](esempi/05-colori/esempio.css)

## Box model e spaziature

Usa il diagramma del box model in DevTools. Con una finestra larga alterna content-box e border-box e fai prevedere la variazione di 56 pixel CSS con una radice di 16 pixel CSS.

### Esercizio 6

**Correzione.** La scheda resta nella finestra stretta. Con border-box e spazio disponibile misura al massimo 26rem, inclusi padding e bordo.

[Soluzione nel browser](esempi/06-box-model/esempio.html) · [CSS della soluzione](esempi/06-box-model/esempio.css)

## Unità di misura

Fai misurare il padding a due larghezze e mostra quale argomento di clamp determina il risultato. Spiega la differenza tra barra del browser visibile e nascosta per le unità del viewport mobile.

### Esercizio 7

**Correzione.** La scheda si restringe con la finestra, il padding resta tra 1rem e 2rem e il contenuto rimane leggibile a zoom elevato.

[Soluzione nel browser](esempi/07-unita/esempio.html) · [CSS della soluzione](esempi/07-unita/esempio.css)

## Tipografia e testo

Confronta un titolo serif e sans-serif allo stesso peso. Ingrandisci il testo, restringi la finestra e osserva badge, lingua e riferimento lungo. Per una prova con Web Font, prepara un WOFF2 di cui hai verificato i diritti di incorporamento.

### Esercizio 8

**Correzione.** Il badge ha padding anche verticale, l’arabo si allinea a destra e il riferimento va a capo senza scorrimento orizzontale.

[Soluzione nel browser](esempi/08-tipografia/esempio.html) · [CSS della soluzione](esempi/08-tipografia/esempio.css)

## Link, liste e tabelle

Fai esplorare la tabella tramite le intestazioni e prova la tastiera. Restringi il contenitore della tabella per verificare dove avviene lo scorrimento. Discuti quando avvisare dell’apertura di una nuova scheda.

### Esercizio 9

**Correzione.** Il testo del link annuncia la nuova scheda, Tab mostra il focus e i bordi aiutano a seguire righe e colonne. Il contenitore può scorrere se la tabella supera lo spazio.

[Soluzione nel browser](esempi/09-contenuti/esempio.html) · [CSS della soluzione](esempi/09-contenuti/esempio.css)

## Display e posizionamento

Disattiva flow-root con poco testo e osserva il bordo. Alterna contain e cover e chiedi quale parte della scena può essere tagliata. Disattiva position sul genitore e osserva come cambia il riferimento della didascalia.

### Esercizio 10

**Correzione.** La didascalia rimane nella figura, la foto mantiene le proporzioni e il bordo include il float anche con poco testo.

[Soluzione nel browser](esempi/10-posizionamento/esempio.html) · [CSS della soluzione](esempi/10-posizionamento/esempio.css)

## Trasformazioni e animazioni

Ricarica per rivedere la comparsa. Emula prefers-reduced-motion nel pannello Rendering e verifica anche con Tab. Chiedi quale codice distingue una transizione da un’animazione al caricamento.

### Esercizio 11

**Correzione.** Al caricamento compare una breve animazione. Il link si sposta con hover o focus e resta fermo con movimento ridotto. Il focus rimane visibile.

[Soluzione nel browser](esempi/11-movimento/esempio.html) · [CSS della soluzione](esempi/11-movimento/esempio.css)

## Normal flow, Grid e Masonry

Disattiva display per mostrare il flusso normale. Confronta le regole per Grid e Grid Lanes e verifica quale dichiarazione il browser seleziona. Segui con Tab i link delle schede.

### Esercizio 12

**Correzione.** Con Grid le schede passano a una colonna quando serve e le righe restano allineate. Se disponibile, Grid Lanes impacchetta le schede in colonne. L’ordine di tabulazione segue i link nel sorgente.

[Soluzione nel browser](esempi/12-griglia/esempio.html) · [CSS della soluzione](esempi/12-griglia/esempio.css)

## Layout multicolonna

Restringi il bollettino e segui l’ordine di lettura. Disabilita break-inside e dilata un blocco per rendere visibile la frammentazione.

### Esercizio 13

**Correzione.** Lo spazio ridotto produce una colonna. Allargando la finestra compaiono altre colonne e le sezioni brevi restano intere.

[Soluzione nel browser](esempi/13-colonne/esempio.html) · [CSS della soluzione](esempi/13-colonne/esempio.css)

## Flexbox

Con l’overlay Flex in DevTools mostra asse principale e asse trasversale. Alterna il ritorno a capo e verifica con Tab che l’ordine dei link rimanga stabile.

### Esercizio 14

**Correzione.** I link occupano lo spazio disponibile, vanno a capo su schermi stretti e conservano l’ordine del DOM.

[Soluzione nel browser](esempi/14-flessibile/esempio.html) · [CSS della soluzione](esempi/14-flessibile/esempio.css)

## Responsive design e media query

Con la barra dei dispositivi passa per 320, 600 e 1000 pixel CSS. Misura il punto di cambio con le impostazioni del browser in uso. Fai ripetere la prova allo zoom del 200%.

### Esercizio 15

**Correzione.** Sotto soglia gli orari seguono il contenuto. Sopra soglia sono affiancati. Il testo rimane leggibile e la finestra non scorre orizzontalmente.

[Soluzione nel browser](esempi/15-responsivo/esempio.html) · [CSS della soluzione](esempi/15-responsivo/esempio.css)

## Container query

Mostra le due schede nella stessa finestra. Fai prevedere quale risponde prima alla soglia e cambia la larghezza di un solo contenitore negli strumenti. Confronta il risultato con la media query del modulo precedente.

[Demo e CSS](esempi/16-contenitori/esempio.html)
