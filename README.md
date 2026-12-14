# Convertitore RGB → CMYK

![Versione](https://img.shields.io/badge/versione-1.0-blue)
![Licenza](https://img.shields.io/badge/licenza-GPL--3.0-green)
![Piattaforma](https://img.shields.io/badge/piattaforma-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)
![Dipendenze](https://img.shields.io/badge/dipendenze-nessuna-brightgreen)

Applicazione web locale a singolo file HTML per convertire valori colore da RGB/Hex a percentuali CMYK.

## Caratteristiche

- **Zero dipendenze:** singolo file HTML autonomo funzionante in locale su Windows, macOS e Linux senza server né connessioni esterne.
- **Formati in ingresso supportati:** triplette decimali (`180, 72, 34`), sintassi CSS (`rgb(180, 72, 34)`), codici esadecimali a 3 o 6 cifre (`#B44822`, `#F80`) e valori percentuali (`70%, 28%, 13%`).
- **Incolla rapido ovunque:** intercettazione globale di `Ctrl+V` (Windows/Linux) e `Cmd+V` (macOS) sull'intera finestra, oltre al pulsante dedicato per la lettura dagli appunti.
- **Campionamento diretto:** supporto al selettore colore nativo del browser e all'API `EyeDropper` (nei browser desktop compatibili) per il prelievo del colore dallo schermo.
- **Due modalità di conversione:**
  - *Formula diretta:* conversione matematica pura dai canali RGB normalizzati.
  - *GCR leggero:* euristica che sposta parte della componente neutra comune sul canale del nero (`K`).
- **Anteprima e copia:** visualizzazione immediata del campione colore, dei valori RGB/Hex/normalizzati e copia rapida della quaterna `C, M, Y, K` negli appunti.

## Utilizzo

1. Scaricare il file `index.html` (o `rgb_cmyk_converter.html`).
2. Aprirlo con un doppio clic in qualsiasi browser moderno.
3. Digitare un valore colore, selezionarlo tramite palette/contagocce oppure premere `Ctrl+V` / `Cmd+V` in qualsiasi punto della pagina per ottenere immediatamente le percentuali CMYK.

## Note tecniche

La conversione da RGB a CMYK effettuata da questo strumento utilizza formule matematiche dirette e non applica profili ICC tipografici specifici (come ISO Coated v2 / FOGRA39). I valori ottenuti rappresentano un riferimento rapido a schermo e non sostituiscono una separazione colore gestita da software di prestampa.

## Licenza

Questo progetto è distribuito sotto licenza **GNU General Public License v3.0 (GPL-3.0)**. Consultare il file `LICENSE` nel repository per i dettagli completi.

---

Officina degli Enigmi  
Copyright © 2026 by Alessandro Valli
