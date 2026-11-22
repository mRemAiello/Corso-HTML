# Strumenti e debug HTML

## 56. Chrome DevTools

Apri una pagina in Chrome, fai clic destro su un elemento e scegli **Ispeziona**. **Elements** mostra il DOM elaborato dal browser, **Console** mostra i messaggi JavaScript e **Network** le richieste. Le modifiche al DOM eseguite da DevTools si perdono al ricaricamento. Applica quelle definitive al file sorgente.

## 57. Validare il codice HTML

Carica il file nel validatore Nu oppure incollane il contenuto. Correggi il primo errore e ricontrolla, perché un errore di struttura può generarne altri. La validazione verifica regole del markup. Prova anche interazione, leggibilità e accessibilità nel browser. [Validatore Nu](https://validator.w3.org/nu/)

## 58. Esempi di debug

| Sintomo | Dove controllare | Correzione |
| --- | --- | --- |
| Il CSS non raggiunge le righe | Elements mostra un `tbody` implicito | Usa `table > tbody > tr` |
| Il link va alla pagina ma resta in alto | Confronta il frammento in `href` e l’`id` in Elements | Allinea grafia e maiuscole |
| Un’immagine non compare | Ricarica con Network aperto e cerca una risposta 404 | Correggi il percorso rispetto al documento |

Nell’esempio, espandi la tabella in Elements e confronta il DOM con il blocco di codice mostrato nella pagina. Apri poi il pannello Accessibilità del campo di ricerca per vedere il nome derivato dalla sua etichetta.

[Esempio HTML](../esempi/07-debug.html) · [Indice del corso](../README.md) · [Moduli HTML](08-moduli.md)
