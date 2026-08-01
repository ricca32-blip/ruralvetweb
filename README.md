# Rural Vet — sito statico

## Aprire il sito
Aprire `index.html` con un browser moderno. Per un controllo identico alla pubblicazione è preferibile servire la cartella tramite un normale server statico.

## Modificare l'email
Cercare `info@ruralvet.it` in `index.html` e sostituirla in tutti i punti. Il commento `TODO` indica il blocco principale dei contatti.

## Modificare telefono e mobile
In `index.html` sostituire sia il numero visibile sia il relativo link `tel:`:
- telefono: `+39 0523 379695` / `tel:+390523379695`
- mobile: `+39 335 205861` / `tel:+39335205861`

## Sostituire le immagini
Le fotografie e il logo sono in `assets/images/`. Mantenere gli stessi nomi file e proporzioni, oppure aggiornare i percorsi e gli attributi `width` e `height` in `index.html`.

## Pubblicare
Caricare l'intera cartella su un hosting statico mantenendo invariata la struttura. Impostare `index.html` come pagina iniziale. Il font EB Garamond viene richiamato da Google Fonts e dispone di fallback Garamond/Georgia.
