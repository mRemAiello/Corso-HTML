# Moduli HTML

## 59. Come funzionano i form

Un modulo raccoglie dati e li invia alla destinazione indicata da `action`. `GET` aggiunge i dati all’URL ed è adatto a ricerche e filtri. `POST` invia i dati nel corpo della richiesta ed è adatto a operazioni che modificano lo stato. Usa HTTPS per proteggere il trasporto e convalida sul server i dati ricevuti.

## 60. Primo form

~~~html
<form action="08-moduli.html" method="get">
  <label for="libro">Titolo del libro</label>
  <input id="libro" name="titolo" type="search" required>
  <button type="submit">Cerca nel catalogo</button>
</form>
~~~

Inserisci «Il barone rampante», invia e leggi il parametro `titolo` nell’URL. Per cercare davvero nel catalogo serve una logica che legga il parametro e mostri i risultati.

## 61. Struttura di un form

Il contenitore `form` racchiude i controlli. `fieldset` raggruppa quelli correlati e `legend` dà un nome al gruppo. Evita di annidare moduli. Un pulsante `type="submit"` avvia l’invio dopo la validazione del browser.

## 62. Struttura di un form control

`label[for]` deve corrispondere all’`id` del controllo. `name` è la chiave inviata e `value` è il valore iniziale di molti input. `required` richiede un valore. Un controllo `disabled` è escluso dall’invio, mentre un campo di testo `readonly` può essere inviato. Usa `aria-describedby` per collegare istruzioni aggiuntive.

## 63. Input text, password, email e hidden

- `text` raccoglie testo su una riga. Puoi aggiungere `autocomplete="name"` per il nome.
- `password` maschera i caratteri. Per un campo di accesso usa `autocomplete="current-password"`.
- `email` applica un controllo di forma. La verifica che la casella esista richiede un passaggio ulteriore.
- `hidden` invia un valore invisibile nel modulo. Il valore rimane leggibile e modificabile con DevTools.

## 64. Input number, tel e range

`number` serve per quantità su cui ha senso fare calcoli. Puoi specificare `min`, `max` e `step`. `tel` facilita l’inserimento di un numero telefonico, che può contenere prefisso e separatori. `range` offre un cursore per scegliere un valore entro limiti. Mostra il valore accanto al cursore se serve leggerlo con precisione.

## 65. Input per data e ora

Usa `date` per una data, `time` per un orario e `datetime-local` per una data con orario locale. Il vecchio `datetime` è obsoleto. `datetime-local` invia valori come `2027-01-16T15:00` privi di fuso orario. Raccogli il fuso a parte se l’evento coinvolge sedi in zone diverse.

## 66. Input color e search

`color` mostra un selettore di colore. Puoi dare un valore iniziale come `#2c6155`. `search` è un campo per interrogazioni e può offrire un pulsante di cancellazione a seconda del browser.

## 67. Checkbox

Le caselle consentono scelte indipendenti. Usa lo stesso `name` per opzioni correlate e un `value` distinto per ciascuna. L’invio include solo quelle selezionate e può ripetere più volte la stessa chiave.

~~~html
<label><input type="checkbox" name="tema" value="romanzi"> Romanzi</label>
<label><input type="checkbox" name="tema" value="fumetti"> Fumetti</label>
~~~

## 68. Radio

Raggruppa pulsanti radio con lo stesso `name` per consentire una sola scelta. Usa `fieldset` e `legend` per dare un nome alla domanda e un’etichetta per ciascuna risposta. `required` su un radio del gruppo rende obbligatoria una scelta nel gruppo.

## 69. Input file

`type="file"` consente di scegliere file dal dispositivo. `accept` suggerisce i tipi al selettore e `multiple` permette più file. Per un caricamento effettivo usa `method="post"` e `enctype="multipart/form-data"`. Controlla tipo e dimensione anche sul server.

~~~html
<label for="allegato">Locandina (PNG o JPEG)</label>
<input id="allegato" type="file" name="locandina" accept="image/png,image/jpeg">
~~~

## 70. Button

`type="submit"` invia il modulo, `type="button"` serve per azioni gestite da script e `type="reset"` ripristina i valori iniziali. Scrivi il tipo esplicitamente. Il valore predefinito di un pulsante nel form può causare un invio involontario.

## 71. Textarea

`textarea` raccoglie testo su più righe. `rows` suggerisce l’altezza iniziale e `maxlength` limita la lunghezza. Il testo iniziale va tra i tag. Associa sempre un’etichetta.

## 72. Select

`select` offre scelte definite da `option`. Il testo è ciò che l’utente legge e `value` è il dato inviato. Puoi raggruppare le opzioni con `optgroup`. Con `required`, usa una prima opzione con `value=""` per richiedere una scelta esplicita nel menu a selezione singola.

## 73. Datalist

Collega `input[list]` al `datalist[id]` per proporre suggerimenti. L’utente può digitare anche un valore diverso. Il comportamento può variare con il browser e con le tecnologie assistive. Prova l’input anche senza scegliere un suggerimento.

## 74. Progress e meter

`progress` rappresenta l’avanzamento di un’operazione e senza `value` mostra uno stato indeterminato. `meter` rappresenta un valore misurato entro limiti noti. Usa un’etichetta per entrambi.

~~~html
<label for="lettura">Obiettivo di lettura</label>
<progress id="lettura" max="10" value="4">4 su 10</progress>
<label for="occupazione">Posti occupati</label>
<meter id="occupazione" min="0" max="20" value="12">12 su 20</meter>
~~~

## 75. Esercizio 12

**Consegna.** Crea un form GET che richieda un titolo e faccia scegliere una sezione del catalogo. Rendi il titolo obbligatorio.

**Verifica.** Invia con il titolo vuoto. Poi inserisci «Storie», scegli «Ragazzi» e controlla nell’URL `titolo=Storie` e `sezione=ragazzi`.

**Soluzione.** Il form «Ricerca nel catalogo» abbina ogni etichetta al suo campo e assegna una chiave a ciascun valore inviato. [Esempio HTML](../esempi/08-moduli.html#ricerca)

## 76. Esercizio 13

**Consegna.** Crea una prenotazione con email, sessione, interessi, data e un file opzionale. Raggruppa sessioni e interessi separatamente.

**Verifica.** Prova il campo email con un valore incompleto. Seleziona una sola sessione e più interessi, poi invia. La demo mostra i nomi dei campi raccolti e resta sulla pagina.

**Soluzione.** Il form di prova usa radio per la sessione e checkbox per gli interessi. Dichiara la codifica multipart ma intercetta l’invio con JavaScript. Per ricevere prenotazioni reali occorre un endpoint POST che validi e salvi i dati. [Esempio HTML](../esempi/08-moduli.html#prenotazione)

[Indice del corso](../README.md) · [Layout e accessibilità](09-layout-accessibilita.md)
