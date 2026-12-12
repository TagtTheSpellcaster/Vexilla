# Vexilla — Ancient and Fantasy Wargame

[![Version](https://img.shields.io/badge/version-1.4.9-blue.svg)](https://github.com/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Platform](https://img.shields.io/badge/platform-Web-orange.svg)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)

**Vexilla** è un wargame tattico a turni ambientato in scenari storici antichi e in contesti fantasy. Il gioco utilizza una mappa esagonale sulla quale due eserciti si affrontano attraverso movimenti, manovre, combattimenti e gestione del terreno.

L'applicazione è realizzata in HTML, CSS e JavaScript ed è utilizzabile direttamente in un browser.

[Puoi giocarci qui](https://tagtthespellcaster.github.io/Vexilla/)

## Caratteristiche

- Campo di battaglia basato su griglia esagonale.
- Due ambientazioni: **Storico Antico** e **Fantasy**.
- Generazione procedurale delle mappe tramite seed.
- Scenari storici predefiniti.
- Differenti dimensioni del campo di battaglia.
- Biomi e tipologie di terreno con effetti su movimento, combattimento e visibilità.
- Schieramento automatico degli eserciti.
- Modalità giocatore contro IA, con comportamento tattico o aggressivo.
- Modalità locale per due giocatori.
- Sistema di attivazione delle unità basato sui PIP e sul lancio di un dado.
- Movimento, orientamento e combattimento delle unità.
- Attacchi a distanza e combattimenti ravvicinati.
- Linea di vista, zone di controllo e modificatori del terreno.
- Cronaca degli scontri.
- Legende dinamiche per terreni e composizione degli eserciti.
- Salvataggio ed esportazione delle partite in formato JSON.
- Ripristino delle partite precedentemente salvate.

## Ambientazioni e scenari

### Storico Antico

Sono disponibili diversi eserciti ispirati a formazioni storiche:

- Legione Romana (Polibiana)
- Falange Ellenistica (Macedone)
- Orda della Steppa (Parti / Unni)
- Impero Persiano (Achemenide)
- Guerrieri Galli / Germani
- Normanni / Feudali (XI secolo)

Gli scenari storici predefiniti comprendono:

- Battaglia di Canne (216 a.C.)
- Passo delle Termopili (480 a.C.)
- Battaglia di Cinoscefale (197 a.C.)
- Battaglia di Maratona (490 a.C.)
- Battaglia di Hastings (1066 d.C.)

### Fantasy

Sono disponibili eserciti appartenenti all'ambientazione fantasy:

- Regno della Luce
- Orde dell'Abisso
- Coven Silvestre (Elfi e Arcani)

## Tipologie di unità

Gli eserciti possono comprendere dieci archetipi:

| Codice | Tipologia |
|---|---|
| BD | Fanteria Pesante |
| PK | Picchieri / Falange |
| KN | Cavalleria Pesante |
| LH | Cavalleria Leggera |
| BW | Arcieri / Balestrieri |
| PS | Schermagliatori |
| HERO | Eroe / Campione |
| BEH | Mostro / Behemoth |
| FLY | Creatura Volante |
| MAG | Mago / Arcanista |

Ogni tipologia possiede caratteristiche specifiche di combattimento, movimento e gittata. Alcune unità dispongono inoltre di abilità particolari, come il volo, il terrore o gli attacchi magici.

## Terreni

Il campo di battaglia comprende otto tipologie di terreno:

- Pianura Aperta
- Terreno Ondulato
- Collina
- Altura Ripida
- Bosco Fitto
- Terreno Accidentato
- Fiume Profondo
- Guado Fluviale

Le caratteristiche del terreno influenzano i costi di movimento, la difesa, la linea di vista e le possibilità di attraversamento. La mappa visualizza inoltre strade, ponti e zone di schieramento.

## Modalità di gioco

**1 giocatore contro IA**

Il giocatore controlla uno degli eserciti, mentre l'altro è gestito dall'intelligenza artificiale. Sono disponibili due comportamenti:

- Tattico
- Aggressivo

**2 giocatori locali**

Due giocatori possono affrontarsi sullo stesso dispositivo, controllando alternativamente le rispettive fazioni.

## Generazione delle mappe

Le mappe procedurali sono generate a partire da un seed configurabile. Utilizzando lo stesso seed e le medesime impostazioni è possibile riprodurre la generazione della mappa.

Le dimensioni disponibili sono:

- 12 × 9 — Rapida
- 16 × 12 — Standard
- 18 × 14 — Ampia

È inoltre possibile selezionare il bioma e configurare la profondità dello schieramento, dove previsto.

## Salvataggi

Le partite possono essere esportate in formato JSON e successivamente ripristinate.

Il salvataggio conserva le impostazioni della partita, la configurazione della mappa, le unità, le posizioni, lo stato del turno, le perdite e la cronaca degli scontri.

## Requisiti

- Browser moderno con supporto JavaScript.
- Connessione Internet per il caricamento delle dipendenze esterne.

L'applicazione utilizza Tailwind CSS tramite CDN e i caratteri Inter e JetBrains Mono tramite Google Fonts.

Non è richiesto un backend per l'esecuzione del gioco.

## Installazione ed esecuzione

Vexilla è un'applicazione web statica.

1. Scaricare o clonare il repository.
2. Aprire il file HTML principale con un browser moderno.

In alternativa, è possibile pubblicare il file su GitHub Pages o su un altro servizio di hosting statico.

## Versione

**1.4.9**

## Licenza

Questo progetto è distribuito secondo i termini della **GNU General Public License v3.0**.

Consultare il file [LICENSE](LICENSE) per il testo completo della licenza.

https://www.gnu.org/licenses/gpl-3.0.html

---

**OFFICINA DEGLI ENIGMI**  
Copyright © 2026 by Alessandro Valli
