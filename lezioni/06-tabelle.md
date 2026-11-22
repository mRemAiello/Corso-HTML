# Tabelle HTML

## 46. Basi delle tabelle

Una tabella rappresenta dati organizzati per righe e colonne. `table` delimita la tabella, `tr` crea una riga e `td` contiene un dato. Comincia dai dati e individua cosa rappresenta ogni riga e ogni colonna prima di scrivere il markup.

~~~html
<table>
  <tr><td>Martedì</td><td>10–18</td></tr>
  <tr><td>Sabato</td><td>10–18</td></tr>
</table>
~~~

## 47. Intestazioni delle tabelle

`th` identifica un’intestazione. Con `scope="col"` indica l’intestazione della colonna, con `scope="row"` quella della riga. Lo screen reader può annunciarle insieme al valore della cella.

~~~html
<table>
  <tr><th scope="col">Giorno</th><th scope="col">Orario</th></tr>
  <tr><th scope="row">Martedì</th><td>10–18</td></tr>
</table>
~~~

## 48. Colspan e rowspan

`colspan` estende una cella su più colonne. `rowspan` la estende su più righe. Conta le posizioni già occupate prima di aggiungere altre celle. Qui la prima cella occupa anche la riga successiva, così la seconda riga richiede una sola cella.

~~~html
<table>
  <colgroup span="2"></colgroup>
  <tr><th colspan="2" scope="colgroup">Letture del sabato</th></tr>
  <tr><td rowspan="2">Sala lettura</td><td>10:00</td></tr>
  <tr><td>15:00</td></tr>
</table>
~~~

Il `colgroup` dichiara il gruppo a cui si riferisce l’intestazione. Usa una struttura più semplice se i dati restano comprensibili senza celle unite.

## 49. Col e colgroup

`colgroup` definisce un gruppo di colonne. `col` può rappresentare una colonna o più colonne con `span`. Posiziona i gruppi dopo l’eventuale `caption` e prima delle righe. Poche proprietà CSS si applicano alle colonne, tra cui lo sfondo e la larghezza.

~~~html
<colgroup>
  <col>
  <col span="2" class="orari">
</colgroup>
~~~

## 50. Esercizio 10

**Consegna.** Crea una griglia della sala lettura. Unisci titolo delle fasce orarie e nome di una sala che compare su due righe.

**Verifica.** Ogni riga deve coprire due colonne anche quando contiene una sola cella scritta nel sorgente.

**Soluzione.** Nell’esempio HTML, osserva la tabella «Turni della sala lettura». L’intestazione usa `colspan="2"` e il nome della sala usa `rowspan="2"`. [Esempio HTML](../esempi/06-tabelle.html#turni)

## 51. Elemento caption

`caption` è il primo figlio di `table` e dà un titolo alla tabella. Scrivi una didascalia che permetta di distinguere due tabelle vicine. Puoi spostarla visivamente con la proprietà CSS `caption-side`.

~~~html
<table>
  <caption>Orari di apertura della biblioteca</caption>
  <tr><th scope="col">Giorno</th><th scope="col">Orario</th></tr>
  <tr><th scope="row">Sabato</th><td>10–18</td></tr>
</table>
~~~

## 52. Struttura di una tabella

Dopo `caption` e gli eventuali `colgroup`, usa `thead` per le intestazioni, `tbody` per i dati e `tfoot` per i riepiloghi. Puoi dividere i dati in più `tbody`. Un browser può inserire un `tbody` nel DOM anche quando il sorgente contiene righe direttamente sotto `table`. Questo spiega perché il selettore `table > tr` può trovare zero righe.

## 53. Tabelle annidate

Puoi inserire una tabella dentro una cella `td` per rappresentare dati secondari. Dai alla tabella interna una didascalia propria. Valuta se due tabelle autonome rendono più semplice leggere e confrontare i dati.

~~~html
<td>
  <table>
    <caption>Posti per fascia</caption>
    <tr><th scope="row">10:00</th><td>8 posti</td></tr>
    <tr><th scope="row">15:00</th><td>12 posti</td></tr>
  </table>
</td>
~~~

## 54. Tabelle e accessibilità

Usa intestazioni esplicite e una didascalia descrittiva. Per tabelle complesse, assegna un `id` univoco alle intestazioni e specifica sulla cella dati gli ID pertinenti in `headers`, separati da spazi. Su schermi stretti puoi rendere scorrevole un contenitore intorno alla tabella. Prova lo scorrimento anche da tastiera.

~~~html
<th id="posti" scope="col">Posti</th>
<!-- Nella riga dei dati -->
<th id="sabato" scope="row">Sabato</th>
<td headers="sabato posti">12</td>
~~~

## 55. Esercizio 11

**Consegna.** Crea una tabella con posti disponibili per attività, titolo e riga totale. Associa ogni valore all’attività e alla colonna.

**Verifica.** Identifica le intestazioni del valore 12 con gli strumenti di accessibilità o con uno screen reader. Somma le righe e confronta il totale.

**Soluzione.** «Posti disponibili per attività» usa `caption`, tre gruppi di righe e `scope` per assi semplici. Il totale è 20 perché somma 12 e 8. [Esempio HTML](../esempi/06-tabelle.html#posti)

[Indice del corso](../README.md) · [Strumenti e debug](07-debug.md)
