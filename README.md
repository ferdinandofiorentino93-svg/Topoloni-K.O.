# TOPOLONI K.O. — Biblioteca digitale

Sito pubblico per leggere i capitoli di **Topoloni K.O.** direttamente dal browser.

## Pubblicazione

Il sito viene pubblicato con GitHub Pages tramite GitHub Actions. Il workflow si avvia automaticamente a ogni push su `main`.

Dopo il primo deploy, il sito sarà disponibile qui:

https://ferdinandofiorentino93-svg.github.io/Topoloni-K.O./

## Come caricare un capitolo

1. Apri il sito e vai su **Area autore**.
2. Scrivi il titolo e, facoltativamente, una descrizione.
3. Seleziona un archivio ZIP con le tavole del capitolo.
4. Inserisci un GitHub Fine-grained Personal Access Token.
5. Premi **Pubblica il capitolo**.

Un archivio ZIP corrisponde a un capitolo. Sono supportati JPG, JPEG, PNG, WEBP, GIF e PDF. I file vengono ordinati in base al nome (per esempio `01.jpg`, `02.jpg`, `03.jpg`). Il sito conserva i file nel repository sotto `chapters/` e aggiorna `chapters/index.json`.

### Permessi del token

Crea un token fine-grained limitato esclusivamente a questo repository e concedi **Repository permissions → Contents → Read and write**. Non inserire mai il token nel codice del sito o in un file del repository. Il campo del sito lo mantiene soltanto in memoria durante la sessione e lo invia direttamente alle API GitHub.

La lettura dei capitoli è pubblica e non richiede account.

## Struttura

- `index.html` — sito, biblioteca, lettore e area autore
- `chapters/index.json` — indice pubblico dei capitoli
- `chapters/<slug>/chapter.json` — metadati e ordine delle pagine
- `chapters/<slug>/page-001.jpg` — tavole del capitolo
- `.github/workflows/pages.yml` — pubblicazione automatica

## Limiti di caricamento

Per mantenere il caricamento affidabile, il sito accetta ZIP fino a 80 MB, file estratti fino a 20 MB ciascuno e un massimo complessivo di 80 MB di contenuti per capitolo. Il repository è pubblico: anche gli archivi pubblicati e le tavole diventano accessibili a tutti.
