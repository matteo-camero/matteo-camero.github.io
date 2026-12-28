# matteo-camero.github.io

Sito personale di Matteo Camero, consulente e sviluppatore software.

**Indirizzo:** https://matteo-camero.github.io

## Stato

Il sito è in anteprima privata: per vederlo serve una password.

## File

| File | Contenuto |
|---|---|
| `index.html` | Versione italiana |
| `en.html` | Versione inglese |

Ogni pagina è un file unico: HTML, CSS, JavaScript, font e immagini sono inclusi e cifrati al suo interno. Per questo nel repository non ci sono fogli di stile o script separati.

## Come funziona la protezione

La pagina si decifra nel browser, dopo l'inserimento della password.

- Cifratura: AES-256-GCM
- Chiave: derivata dalla password con PBKDF2-SHA-256, 600.000 iterazioni

La password non è presente nel repository.

## Tecnologie

HTML, CSS e JavaScript, senza framework. Pubblicato con GitHub Pages.
