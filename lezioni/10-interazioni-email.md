# Interazioni ed email

## 91. Eventi sulla pagina

Il browser genera eventi come `click`, `input` e `submit`. Registra i gestori con `addEventListener`. Collega un’azione `click` a un pulsante nativo per farla partire anche con Invio o Spazio.

~~~js
const pulsante = document.querySelector('#salva');
pulsante.addEventListener('click', () => {
  document.querySelector('#stato').textContent = 'Preferenza aggiornata';
});
~~~

## 92. Drag and Drop

`draggable="true"` abilita l’avvio del trascinamento. In `dragstart` salva un identificatore in `dataTransfer`. Nella destinazione, annulla il comportamento predefinito di `dragover` per consentire `drop`, poi leggi l’identificatore e aggiorna la pagina. Offri lo stesso risultato con un pulsante per tastiera e touch. [Esempio HTML](../esempi/10-interazioni.html)

## 93. Attributi personalizzati

Gli attributi HTML `data-*` memorizzano dati specifici della pagina. In JavaScript, `data-codice-libro` si legge come `element.dataset.codiceLibro`. I valori sono stringhe e sono visibili nel sorgente.

~~~html
<li id="romanzo" data-codice-libro="R12" draggable="true">Il barone rampante</li>
~~~

## 94. Minificare il codice HTML

La minificazione riduce il peso di una copia distribuibile eliminando parti superflue. Conserva il sorgente leggibile. Usa uno strumento che capisca HTML, poi valida la copia generata e confronta il risultato nel browser. Spazi fra elementi inline e contenuto di `pre` e `textarea` possono avere significato. Prova anche la compressione HTTP lato server.

## 95. HTML nelle email

Il supporto di CSS varia tra i client email. Per una newsletter semplice, usa una struttura lineare, stili essenziali inline, collegamenti assoluti HTTPS e testo alternativo. Se il template richiede una tabella per il layout, applica `role="presentation"` a quella tabella. In produzione offri anche una parte testuale e prova su più client e dispositivi. L’anteprima del browser serve a leggere il template, mentre i test nei client stabiliscono la resa effettiva. [Template di esempio](../esempi/10-email.html)

[Indice del corso](../README.md) · [Progetto finale e pubblicazione](11-pubblicazione.md)
