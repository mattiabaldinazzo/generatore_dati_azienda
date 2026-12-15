Librerie di terze parti usate da index.html, copiate qui per funzionare senza rete.
Si caricano solo al primo uso della sezione che le richiede.

zxing-wasm 3.1.7 (sezione "Lettore QR")
Fonte: https://www.npmjs.com/package/zxing-wasm  (licenza MIT, vedi LICENSE-zxing-wasm.txt)
Motore: zxing-cpp (licenza Apache-2.0)
- zxing-reader.js      = dist/iife/reader/index.js
- zxing_reader.wasm    = dist/reader/zxing_reader.wasm
Nota: il file .wasm non si carica aprendo la pagina da file:// (doppio clic);
funziona dal sito pubblicato o da un server locale.

JSZip 3.10.1 (sezione "Pulizia documenti Word")
Fonte: https://www.npmjs.com/package/jszip  (licenza MIT o GPLv3 a scelta, vedi LICENSE-jszip.md)
- jszip.min.js         = dist/jszip.min.js
Funziona anche aprendo la pagina da file://.
Il motore legge un dato interno di questa versione (metodo di compressione
originale di ogni parte): se aggiorni JSZip, riprova la pulizia di un .docx.

Per aggiornare: sostituisci i file con la stessa versione del pacchetto npm.
