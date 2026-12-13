# Vexilla

![Version](https://img.shields.io/badge/version-2.4.4-blue)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)
![Platform](https://img.shields.io/badge/platform-Web-orange)
![Technology](https://img.shields.io/badge/technology-HTML%20%2F%20CSS%20%2F%20JavaScript-yellow)

**Vexilla -- Ancient and Fantasy Wargame** è un wargame tattico da
browser basato su una griglia esagonale flat-top. Permette di giocare
battaglie in ambientazione storica antica e medievale oppure fantasy,
contro un avversario controllato dall'intelligenza artificiale o in
modalità giocatore contro giocatore.

## Caratteristiche

-   **Griglia esagonale** con visualizzazione della plancia su canvas.
-   **Due ambientazioni:** Storico Antico e Fantasy.
-   **Generazione procedurale** del campo di battaglia, con scelta del
    seme (*seed*) e del tipo di ambiente.
-   **Scenari storici precostruiti:** 17 battaglie, dalla Maratona (490
    a.C.) ad Agincourt (1415 d.C.).
-   **Roster distinti** per le diverse fazioni e selezione degli
    eserciti nelle partite procedurali.
-   **Schieramenti prestabiliti** negli scenari storici.
-   **Comando a PIP:** tiro di 1d6 per determinare i Punti Iniziativa
    disponibili nel turno.
-   **Movimento e orientamento delle unità** sulla griglia, con costi di
    comando e regole legate alla distanza dal generale.
-   **Combattimento tattico** con tipologie di unità e interazioni con
    il terreno.
-   **Terreni differenti**, tra cui pianure, colline, boschi, aree aride
    e fiumi, con effetti sulle possibilità di movimento e combattimento.
-   **Avversario AI** con modalità tattica e aggressiva, oltre alla
    modalità PvP.
-   **Annullamento dell'ultima mossa** e ricentramento della plancia.
-   **Zoom e spostamento della mappa**.
-   **Salvataggio ed esportazione** dello stato della battaglia in
    formato JSON e successivo ripristino tramite importazione.
-   **Schede storiche** consultabili per ogni battaglia, con contesto,
    schieramenti, svolgimento articolato in tre fasi, esito e
    conseguenze.

## Scenari storici

Gli scenari disponibili sono:

| Battaglia | Data | Eserciti coinvolti |
|---|---:|---|
| Maratona | 490 a.C. | Ateniesi e Plateesi contro Impero persiano |
| Termopili | 480 a.C. | Coalizione greca guidata da Sparta contro Impero persiano |
| Leuttra | 371 a.C. | Tebani e alleati contro Spartani e alleati |
| Trebbia | 218 a.C. | Cartaginesi contro Repubblica romana |
| Canne | 216 a.C. | Cartaginesi contro Repubblica romana |
| Zama | 202 a.C. | Cartaginesi contro Repubblica romana |
| Cinoscefale | 197 a.C. | Regno di Macedonia contro Repubblica romana |
| Adrianopoli | 378 d.C. | Goti contro Romani d’Oriente |
| Campi Catalaunici | 451 d.C. | Unni e alleati contro coalizione romano-visigota |
| Dara | 530 d.C. | Impero sasanide contro Impero bizantino |
| Yarmuk | 636 d.C. | Califfato dei Rashidun contro Impero bizantino |
| Poitiers / Tours | 732 d.C. | Omayyadi di al-Andalus contro Franchi e Aquitani |
| Hastings | 1066 d.C. | Normanni contro Anglosassoni |
| Hattin | 1187 d.C. | Ayyubidi contro Regno di Gerusalemme |
| Bannockburn | 1314 d.C. | Scozzesi di Roberto I contro Inglesi di Edoardo II |
| Crécy | 1346 d.C. | Inglesi contro Francesi e alleati genovesi |
| Agincourt | 1415 d.C. | Inglesi contro Francesi |

Le schede storiche forniscono un inquadramento divulgativo degli eventi.
Le ricostruzioni e le interpretazioni sono sintetiche e, quando
necessario, segnalano la presenza di questioni storiografiche discusse.

## Avvio

Vexilla è realizzato come applicazione web autonoma. Per utilizzarlo:

1.  Scarica il file HTML del progetto.
2.  Apri `vexilla_ancient_and_fantasy_wargame_2.4.0.html` con un browser
    moderno.
3.  Scegli l'ambientazione, la modalità di gioco e gli eserciti oppure
    seleziona uno scenario storico.
4.  Avvia la battaglia e utilizza i controlli di comando per impartire
    gli ordini.

Non è richiesto un processo di compilazione.

## Salvataggi

La funzione **Salva / Carica JSON** consente di esportare lo stato della
partita in un file `.json` e di ripristinarlo successivamente tramite
importazione.

## Tecnologie

-   HTML
-   CSS
-   JavaScript
-   Canvas 2D
-   SVG per gli elementi dell'interfaccia

## Licenza

Questo progetto è distribuito secondo i termini della **GNU General
Public License v3.0**. Consulta il file `LICENSE` per il testo completo
della licenza.

------------------------------------------------------------------------

**OFFICINA DEGLI ENIGMI**\
Copyright © 2026 by Alessandro Valli
