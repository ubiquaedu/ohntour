# My OHN Tour — Mappa personalizzata per Open House Napoli

Mini app web statica: **mappa OpenStreetMap** (Leaflet) dei luoghi del tour
Open House Napoli. **La fonte dei dati è l'IMPORT**: preferiti direttamente
dal sito Open House (o dal file HTML «My tour» salvato dal browser). L'app
non contiene riferimenti all'edizione: luoghi, date e orari cambiano a ogni
edizione e vivono solo nei dati importati. Senza import l'app mostra la
**demo pubblica** di `data.js` (8 luoghi pubblici e famosi di Napoli, senza percorsi guidati), cosí
chi apre il sito non trova una pagina vuota.

## Contenuti

```
ohn/
├── index.html          # pagina: header + barra admin + mappa + lista
├── style.css           # stile (dark, responsive fino a smartphone)
├── app.js              # logica: mappa, lista, filtro giornata, tour, import, esclusioni
├── data.js             # demo pubblica: 8 luoghi famosi di Napoli (usata senza import)
├── assets/             # miniature: ohn-<codice>.jpg dei luoghi importati
└── _strumenti/         # utility di build (non pubblicate, innocue se caricate)
```

## Avvio locale

I moduli ES non funzionano aprendo il file con doppio clic (`file://`): serve un
piccolo server statico.

```
cd D:\coding\ohn
python -m http.server 8123
```

poi apri http://localhost:8123/ — oppure con l'estensione Live Server di VS Code.

## Come funziona

### Vista pubblica (senza password)

- **Mappa a sinistra, lista a destra** (su mobile impilate, mappa sopra).
- **Ricerca** per titolo/indirizzo/orari e **filtro per giornata**
  («Tutti», «Ven 2», «Sab 3», «Dom 4»): nasconde card e marker degli altri
  giorni; con una giornata selezionata la lista è **ordinata per orario di
  apertura** e card e popup mostrano **solo gli orari di quel giorno**.
- **Segnalibro (tour personale) per giornata**: con una giornata selezionata,
  il segnalibro sulla card aggiunge il luogo al piano **di quel giorno**.
  Salvato nel browser (`localStorage`, `mytour-scelte-per-giorno-v1`),
  sopravvive alla ricarica. Contatore «nel tour: N» e «↺ Reset segnalibri»
  (visibile solo nelle viste di giorno: svuota il tour di quel giorno).
- **Avvisi di conflitto orario**: riepilogo unico sopra la lista — una riga
  per GRUPPO di luoghi in conflitto (sovrapposizione o meno di 30 minuti di
  margine, `MARGINE_CONFLITTO_MIN` in testa ad `app.js`), nomi cliccabili.
- **Marker arancio «vicini da non perdere»**: con una giornata selezionata e
  almeno un segnalibro, i luoghi NON scelti aperti **solo quel giorno** e
  distanti **≤ 500 m** da un luogo scelto diventano arancioni; i scelti
  diventano **verdi**; gli altri restano blu.
- **Popup snellito**: nome, indirizzo, link Google Maps, «🏛 Scheda
  ufficiale OHN», nota 🟠 per i candidati. Foto, orari e conflitti restano
  sulla card.
- **Mappa ↔ lista**: clic su un marker scorre la lista alla card (e la fa
  lampeggiare); «📍 Vai» fa il contrario.
- Deep link per condividere un punto: `?vai=<id>`.

### Strumenti admin (password «» nel campo 🔒 in alto)

Dopo lo sblocco compaiono, **sotto l'header** (raggiungibili anche su mobile):

- **Import a due zone** (nella barra admin): sopra le zone, un'istruzione in
  testo semplice ricorda la procedura di salvataggio. La cartella immagini
  è **opzionale** — il solo file HTML riempie la lista (senza miniature).
  1. **📄 File HTML «My tour»**: scegliere il file `.html` — l'unica
     selezione indispensabile. La procedura:
     - sul sito **openhousenapoli.org**, con la tua autenticazione, apri la
       pagina **«My tour»** (i tuoi preferiti);
     - salva la pagina dal browser: **Ctrl+S**, tipo **«Pagina web,
       completa»** (oltre al file `.html` crea anche una cartella `…_files`
       con le foto);
     - nell'app, riempi la zona «📄 File HTML» e premi **«⬇ Esegui import»**.
  2. **🖼 Cartella immagini (opzionale)**: la cartella creata dal
     salvataggio contiene le immagini scaricate dal browser (3 sono icone
     del sito: il conteggio in zona mostra «immagini − 3 icone»). L'import
     le ridimensiona (200 px) e le **incorpora nei dati** (data URL):
     nessuna richiesta al sito, funziona offline e su mobile.
  Le due selezioni si consumano a import riuscito: le zone tornano vuote e
  si ricomincia (reimportare lo stesso file = risceglierlo). I messaggi
  dell'import **non** appaiono più in un banner flottante ma in una **riga
  di stato sotto i pulsanti** della barra admin (più leggibile).
- **Miniature di riserva**: se esiste `assets/ohn-<codice>.jpg` (codice =
  numero `l=` della scheda) viene usata quando manca la cartella; per una
  miniatura manuale: apri la scheda del luogo su openhousenapoli.org,
  scarica la foto principale, riducila a 200px e salvala come
  `assets/ohn-<codice>.jpg`.
- **Geocodifica a strati**: per ogni luogo da posizionare Nominatim prova
  1) l'**indirizzo puro** con e senza numero civico («Via Santa Teresa degli
  Scalzi 76, Napoli») — con il titolo davanti Nominatim spesso perde il
  civico (caso «Palazzo…, Via…, 76»); 2) il **titolo intero** («Palazzo…»);
  3) le **parole chiave del titolo** una per una, scartando i termini
  generici («Disciplina», «Santa Croce» nel titolo dell'Arciconfraternita).
  Se nulla trova: avviso ⚠ nella riga di stato (non blocca la mappa) e il
  pulsante 🎯 sulla card per il click manuale («clicca il punto esatto»,
  Salta/Annulla).
  I luoghi rimasti in sospeso restano in fondo alla lista con 🎯
  **Posiziona**.
- **✕ = esclusa SOLO dal giorno selezionato**: nelle viste di giornata la ✕
  toglie la località dal piano **solo di quel giorno** (reversibile). I
  segnalibri degli altri giorni restano e non vengono mai toccati.
- **↺ Ripristina**: le località escluse appaiono in fondo alla lista (bordo
  rosso, solo admin); ↺ le rimette nel piano del giorno della vista, o di
  tutti i giorni nella vista «Tutti».
- **⬇ Esporta stato / ⬆ Importa stato**: JSON con dati importati, correzioni,
  segnalibri ed esclusioni — per trasferire tutto da PC a mobile.
- **🗑 Svuota dati**: con conferma cancella TUTTI i dati locali (import,
  correzioni, segnalibri, esclusioni): l'app riparte vuota, pronta per
  l'import della nuova edizione.
- Click sul campo 🔒 sbloccato per ribloccare; al refresh si torna bloccati.

### Storage (localStorage)

| chiave | contenuto |
| --- | --- |
| `mytour-dati-importati-v1` | dati risultanti dall'ultimo import |
| `mytour-mappa-correzioni-v1` | coordinate posizionate a mano (e testi) |
| `mytour-scelte-per-giorno-v1` | segnalibri per giornata |
| `mytour-esclusioni-v1` | esclusioni per giornata (la ✕) |

Diagnostica: `?reset=1` azzera tutto i dati e ricarica (equivalente a «🗑
Svuota dati», senza conferma).

## Pubblicazione su Cloudflare Pages

La cartella è tutta statica: si pubblica senza build. **Il sito è online su
https://myohntour.pages.dev.**

**Deploy automatico da GitHub (attivo)**: il repository
https://github.com/ubiquaedu/ohntour (branch `main`) è collegato a un
progetto Cloudflare Pages Git-connected: **ogni push su `main` produce un
nuovo deploy automatico** (circa un minuto). Basta commit+push.

Direct Upload (alternativa): dash.cloudflare.com → Workers & Pages → Pages →
Upload assets, trascinare l'intera cartella.

## Nuova edizione

1. **🗑 Svuota dati** (barra admin): l'app riparte pulita.
2. **Import** (dal sito o file HTML «My tour»): la lista e la mappa si
   riempiono; le località nuove vengono geocodificate (Nominatim, con
   ripiego sul titolo); le foto arrivano da `assets/ohn-<codice>.jpg` o
   dall'URL del sito. Se un luogo resta senza coordinate, 🎯 + click sulla
   mappa (o l'import lo trova da solo al prossimo giro).
3. Allinea in `index.html` le etichette dei pulsanti delle giornate
   («Ven 2 · Sab 3 · Dom 4»): i tasti restano gli stessi, cambia il testo.
4. Costruisci il piano con i segnalibri per giornata; usa ✕ per escludere
   le località che non puoi visitare (e ↺ se cambi idea).

### Immagini dei luoghi importati

**Ordine di priorità all'import**: (1) la foto della cartella `…_files` del
salvataggio «Pagina web, completa», incorporata come data URL (200 px);
(2) l'asset di riserva `assets/ohn-<codice>.jpg`; (3) niente. L'URL remoto
sul sito OHN non viene mai usato: il server blocca le richieste che non
arrivano da un browser reale (403) e l'immagine non caricherebbe mai.
Per una miniatura manuale: apri la scheda del luogo su openhousenapoli.org,
scarica la foto principale (`/location/fotolocation/<codice>_*.jpg`),
riducila a 200px di larghezza e salvala come `assets/ohn-<codice>.jpg`.
