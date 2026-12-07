# Checklist Fumetti (PWA)

App installabile sul telefono e sul computer, che funziona anche senza rete.
I dati restano sul dispositivo (localStorage per i fumetti, IndexedDB per le copertine).

## Cosa c'è dentro
- `index.html`: l'app (un solo file)
- `data.json`: la tua collezione attuale (180 voci) e le copertine, caricate solo alla prima apertura
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`: servono per installarla
- `sw.js`: la fa funzionare offline

## Come metterla online (gratis, serve https)
**Netlify (più veloce):** vai su app.netlify.com/drop e trascina la cartella. Ricevi un indirizzo https.
**GitHub Pages:** crea un repository, carica tutti i file, poi Settings > Pages > Deploy from branch.

## Come installarla
- **Android (Chrome):** apri l'indirizzo, menu ⋮ > "Installa app" o "Aggiungi a schermata Home".
- **iPhone (Safari):** apri l'indirizzo, Condividi > "Aggiungi a schermata Home".
- **Computer (Chrome/Edge):** icona di installazione nella barra dell'indirizzo.

## Importante
- Ogni dispositivo ha i suoi dati: non c'è sincronizzazione automatica. Per spostare i dati usa
  **Strumenti > Scarica backup (.json)** e poi **Ripristina da file** sull'altro dispositivo.
  Il backup comprende anche le copertine. Fanne uno ogni tanto.
- Se cancelli i dati del browser perdi la collezione: tieni sempre un backup.
- Per aggiornare l'app sostituisci i file e cambia il numero di versione in `sw.js` (riga `CACHE`).
- Se vuoi ripartire dai dati iniziali, cancella i dati del sito dal browser e riapri l'app.

## Lucca
- In "Dove" scegli **Luccacomics**: il fumetto riceve il badge Lucca (liste, schede e serie) e compare nel filtro Luccacomics.
- Il badge predefinito è semplice. Per usare il logo vero: Strumenti > Logo Lucca > carica il file.
- Nel modulo c'è il campo **Variant / edizione speciale** (compare accanto al titolo).

## Aggiornamento del 28/11/2026
- Dati aggiornati: acquisti di Lucca e nuove serie dal file Hobbyverse, Slam Dunk e Invincible Omnibus arrivati, lista online aggiornata (nuovo stato **Abbandonato**).
- **Se avevi già installato la versione precedente**, i tuoi dati restano com'erano: per caricare quelli nuovi vai in
  Strumenti > Ripristina da file e scegli `data.json` (contiene anche le copertine). Attenzione: sostituisce i dati presenti.
- Se hai già fatto modifiche nella versione installata, scarica prima un backup (.json) dalla stessa pagina.

## Aggiornamento del 30/11/2026
- Home semplificata: sei card (Marvel, DC, PK, Manga, Altri, Online) e due pulsanti. Il resto è nelle altre pagine.
- Nuove categorie **PK** (Paperinik, PK2, PKEDA) e **Manga** (tankobon e editori manga). Si calcolano da sole dai dati, quindi non serve ricaricare i dati.
- Nuova pagina **In arrivo e uscite** (arrivi, prossime uscite in Italia e negli USA).
- Per aggiornare un'app già installata: sostituisci i file online e riapri l'app (i dati restano).
