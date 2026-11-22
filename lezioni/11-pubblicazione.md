# Progetto finale e pubblicazione

## 96. Esercizio 15 finale

**Consegna.** Realizza una pagina «Prenota una lettura» con menu, titolo, tabella dei turni, modulo con etichette, scelta di una sessione e conferma leggibile. Cura larghezze ridotte e navigazione da tastiera. Collega gli orari e il contenuto multimediale già creati.

**Verifica.** Completa la procedura con Tab e Invio, verifica la validazione di un campo obbligatorio, controlla il messaggio di conferma e apri la pagina con una finestra stretta. Valida l’HTML prima della pubblicazione.

**Soluzione.** L’esempio combina una tabella con intestazioni, una scelta obbligatoria e una regione di stato aggiornata al submit. L’invio è simulato nel browser, quindi puoi usare il file su un hosting statico. [Progetto HTML](../esempi/11-progetto-finale.html)

## 97. Mettere online il sito

Per un sito statico su GitHub, apri **Settings → Pages**, seleziona **Deploy from a branch**, poi `main` e la cartella di pubblicazione. Pubblicando la radice di questo repository, apri il percorso `/Corso-HTML/esempi/` sul dominio GitHub Pages dell’account, una volta completato il deploy. Per un sito autonomo, mantieni un `index.html` alla radice della directory pubblicata. Verifica via HTTPS link, media e moduli. Per ricevere invii reali serve un servizio o un backend.

## 98. Struttura finale di un sito

Organizza i file in directory con nomi descrittivi. Pubblica solo gli asset necessari e mantieni coerenti i percorsi relativi.

~~~text
sito/
├── index.html
├── eventi/
│   └── index.html
├── assets/
│   ├── stili.css
│   └── immagini/
├── robots.txt
└── sitemap.xml
~~~

## 99. Robots.txt

`robots.txt` comunica ai crawler conformi quali risorse possono esplorare. Va alla radice dell’origine, per esempio `https://biblioteca.example/robots.txt`. Un file sotto `/Corso-HTML/` su un dominio condiviso non diventa il robots del dominio. Puoi indicare anche l’URL della sitemap.

~~~text
User-agent: *
Disallow: /bozze/
Sitemap: https://biblioteca.example/sitemap.xml
~~~

Una risorsa bloccata alla scansione può comunque comparire nell’indice se il motore ne conosce l’URL. Proteggi contenuti riservati con autenticazione. [Documentazione robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro)

## 100. Sitemap.xml

La sitemap elenca gli URL canonici pubblici che vuoi segnalare. Usa URL assoluti, sostituisci il dominio d’esempio e mantieni solo pagine effettivamente disponibili. La sitemap aiuta la scoperta e l’indicizzazione rimane una decisione del motore di ricerca.

~~~xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://biblioteca.example/</loc></url>
  <url><loc>https://biblioteca.example/eventi/</loc></url>
</urlset>
~~~

## 101. File .htaccess

Su Apache, `.htaccess` applica direttive a una directory se l’hosting consente gli override pertinenti. Per esempio, questo redirect di `mod_alias` può reindirizzare una pagina spostata.

~~~apache
Redirect 301 /vecchi-orari.html /orari.html
~~~

Verifica in un ambiente di prova con `curl -I` e controlla il codice e l’intestazione `Location`. GitHub Pages gestisce l’hosting statico e non interpreta `.htaccess`. [Manuale Apache](https://httpd.apache.org/docs/2.4/howto/htaccess.html)

## 102. Cosa sono i CDN

Una Content Delivery Network distribuisce copie dei file attraverso più nodi. Un visitatore può ricevere immagini e altri asset da un nodo vicino. Configura durata della cache e versioni degli asset in base a quanto spesso cambiano. Per controllare un aggiornamento, osserva le intestazioni di cache nelle richieste.

## 103. A cosa serve CSS

CSS controlla presentazione, spaziature, tipografia e layout. Collega un foglio esterno nel `head` e prova a cambiare una regola senza modificare le informazioni contenute in HTML.

~~~html
<link rel="stylesheet" href="assets/stili.css">
~~~

## 104. A cosa serve JavaScript

JavaScript reagisce a eventi, aggiorna il DOM e può scambiare dati con un server. Carica uno script classico esterno con `defer` nel `head` così verrà eseguito dopo che il browser ha analizzato il documento.

~~~html
<script src="assets/app.js" defer></script>
~~~

## 105. Prossimi passi

1. Estrai gli stili ripetuti in un file CSS e prova Grid e Flexbox.
2. Estrai lo script del progetto finale e prova a leggere i valori del form con `FormData`.
3. Verifica focus, interazioni e mobile, poi pubblica una versione statica.
4. Collega un backend di prova se vuoi passare dalla conferma simulata a una prenotazione persistente.

[Indice del corso](../README.md) · [Tutti gli esempi HTML](../esempi/index.html)
