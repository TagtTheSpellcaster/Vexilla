# Vexilla — Regole e Strategia

**Versione del regolamento:** 1.4.9  
**Gioco:** Vexilla — Ancient and Fantasy Wargame  
**Licenza del software:** GNU General Public License v3.0

Questo documento descrive le regole implementate nella versione 1.4.9. Le sezioni strategiche contengono consigli tattici dedotti dalle meccaniche effettive del programma: non sono regole aggiuntive.

## 1. Obiettivo della battaglia

Una partita si conclude quando si verifica una delle seguenti condizioni:

1. Il Generale (★) di una fazione viene eliminato.
2. Una fazione raggiunge **quattro perdite**.

La fazione avversaria vince immediatamente. Le perdite comprendono qualsiasi unità eliminata, non soltanto il Generale.

## 2. Preparazione della partita

Prima dell'inizio si configurano:

- **Ambientazione:** Storico Antico oppure Fantasy.
- **Eserciti:** una formazione per il Nord e una per il Sud.
- **Mappa:** scenario storico predefinito oppure generazione procedurale.
- **Bioma:** per le mappe procedurali.
- **Dimensioni:** 12×9, 16×12 oppure 18×14 esagoni.
- **Seed:** valore usato per la generazione procedurale. A parità di impostazioni, lo stesso seed consente di riprodurre la mappa.
- **Profondità dello schieramento:** configurabile nella mappa 18×14.
- **Modalità:** giocatore contro IA oppure due giocatori locali.

Gli eserciti vengono collocati nelle rispettive zone di schieramento. Il Nord è rappresentato in blu, il Sud in rosso. Ogni formazione comprende un Generale identificato dal simbolo ★.

## 3. Sequenza del turno e PIP

Le fazioni si alternano. All'inizio del proprio turno il giocatore tira un dado a sei facce (**1d6**) e ottiene da **1 a 6 PIP** (Punti Iniziativa).

I PIP sono la risorsa utilizzata per impartire ordini di movimento e rotazione.

### 3.1 Costo degli ordini

| Condizione | Costo |
|---|---:|
| Ordine a un'unità entro 4 esagoni dal proprio Generale | 1 PIP |
| Ordine a un'unità a più di 4 esagoni dal Generale | 2 PIP |
| Seconda attivazione della stessa unità nello stesso turno | +1 PIP |
| Seconda attivazione oltre 4 esagoni dal Generale | 3 PIP |

Il costo maggiorato per la seconda attivazione si applica anche quando l'unità fa parte di un gruppo compatto: se almeno un componente del gruppo è già stato attivato, il costo del gruppo aumenta di 1 PIP.

### 3.2 Fine del turno

Quando il giocatore termina il turno:

- la fazione attiva passa all'avversario;
- i PIP vengono azzerati;
- le unità vengono deselezionate;
- per tutte le unità vengono azzerati i contatori di attivazione e combattimento;
- il numero del turno aumenta quando il controllo torna al Nord.

Le unità possono quindi essere nuovamente attivate e combattere nel proprio turno successivo.

## 4. Movimento

Ogni unità dispone di un valore massimo di movimento espresso in punti movimento. Il costo di attraversamento degli esagoni dipende dal terreno e dalle caratteristiche dell'unità.

Il movimento richiede un ordine e il pagamento dei relativi PIP. Il giocatore seleziona un'unità e sceglie una destinazione evidenziata come raggiungibile.

### 4.1 Valori di movimento delle unità

| Codice | Unità | Movimento |
|---|---|---:|
| BD | Fanteria Pesante | 2 |
| PK | Picchieri / Falange | 2 |
| KN | Cavalleria Pesante | 3 |
| LH | Cavalleria Leggera | 4 |
| BW | Arcieri / Balestrieri | 2 |
| PS | Schermagliatori | 3 |
| HERO | Eroe / Campione | 3 |
| BEH | Mostro / Behemoth | 2 |
| FLY | Creatura Volante | 4 |
| MAG | Mago / Arcanista | 2 |

Il valore indica il budget di movimento dell'unità per un singolo ordine. I costi dei terreni attraversati vengono sommati durante il calcolo del percorso.

### 4.2 Costi dei terreni

| Terreno | Costo base |
|---|---:|
| Pianura Aperta | 1,0 |
| Terreno Ondulato | 1,2 |
| Collina | 1,5 |
| Altura Ripida | 2,0 |
| Bosco Fitto | 2,0 |
| Terreno Accidentato | 2,0 |
| Fiume Profondo | Invalicabile normalmente |
| Guado Fluviale | 2,0 |

Modificatori al costo:

- **Strade:** riducono a 1,0 il costo dei terreni il cui costo base è superiore a 1,0.
- **Schermagliatori (PS):** attraversano boschi e terreno accidentato al costo di 1,0.
- **Creature Volanti (FLY):** attraversano qualsiasi terreno al costo di 1,0.
- **Fiume con ponte stradale:** il passaggio sul fiume costa 1,0.
- **Fiume aperto:** Cavalleria Leggera (LH) e Schermagliatori (PS) possono attraversarlo al costo di 3,0; le altre unità terrestri non possono farlo.
- **Guado:** attraversabile da tutte le unità terrestri al costo di 2,0.

Il percorso deve rispettare il budget di movimento dell'unità. Un esagono occupato da un'altra unità non è una destinazione libera.

### 4.3 Orientamento

Le unità hanno un fronte orientato verso una delle sei direzioni dell'esagono. La rotazione di 60° costa un ordine e quindi consuma PIP secondo le stesse regole di distanza dal Generale e di riattivazione applicate al movimento.

L'orientamento è importante per:

- determinare la Zona di Controllo;
- stabilire quali unità possono essere attaccate in mischia;
- calcolare attacchi di fianco e alle spalle;
- organizzare gruppi compatti.

Quando un'unità entra nella Zona di Controllo di un nemico, il suo fronte viene allineato automaticamente verso quel nemico. Le unità volanti non subiscono questo allineamento automatico.

## 5. Gruppi compatti

Unità alleate adiacenti, con lo stesso orientamento e non impegnate nella Zona di Controllo nemica, possono formare un gruppo compatto.

Un gruppo compatto può avanzare di **un esagono in avanti** con un unico ordine, pagando il costo PIP del gruppo invece di pagare un ordine per ogni unità.

Condizioni principali:

- tutte le unità devono appartenere alla stessa fazione;
- devono essere adiacenti, direttamente o attraverso altri componenti del gruppo;
- devono avere lo stesso orientamento;
- non devono trovarsi nella Zona di Controllo nemica;
- ogni componente deve poter avanzare nell'esagono immediatamente davanti a sé;
- le destinazioni devono essere libere, salvo che siano occupate da un altro componente dello stesso gruppo.

Un gruppo compatto non effettua un movimento libero di più esagoni: la manovra coordinata prevista dal sistema è un singolo passo in avanti.

## 6. Zone di Controllo e disimpegno

La **Zona di Controllo (ZoC)** di un'unità è l'esagono immediatamente davanti al suo fronte.

Quando un'unità entra in una ZoC nemica, il movimento si arresta e l'unità viene orientata verso il nemico che esercita il controllo.

Un'unità che si trova già in una ZoC nemica non può normalmente muoversi.

Possono disimpegnarsi dalla ZoC:

- Cavalleria Leggera (LH);
- Schermagliatori (PS);
- Creature Volanti (FLY).

Le altre tipologie non possono sganciarsi con un normale ordine di movimento.

Le creature volanti ignorano le ZoC nemiche durante il movimento.

## 7. Combattimento

Il combattimento non consuma PIP. Un'unità può attaccare un bersaglio valido durante il proprio turno senza spendere i punti comando destinati al movimento e alla rotazione.

Ogni unità può combattere una sola volta per turno.

### 7.1 Mischia

Un attacco in mischia è possibile quando un'unità nemica occupa l'esagono direttamente davanti all'unità attaccante.

L'orientamento determina quindi l'accesso alla mischia: un nemico adiacente sul fianco o alle spalle non è automaticamente un bersaglio valido per quell'unità.

### 7.2 Attacchi a distanza

Possono attaccare a distanza:

| Unità | Gittata |
|---|---:|
| BW — Arcieri / Balestrieri | 2 esagoni |
| MAG — Mago / Arcanista | 3 esagoni |

Per effettuare un attacco a distanza:

- non deve esserci un nemico nell'esagono immediatamente davanti al tiratore;
- il bersaglio deve trovarsi entro la gittata;
- il bersaglio deve trovarsi nel settore frontale del tiratore;
- deve esistere una linea di vista valida.

Gli attacchi a distanza non consumano PIP.

### 7.3 Linea di vista

La linea di vista viene bloccata da:

- unità che occupano gli esagoni intermedi;
- colline;
- alture ripide;
- boschi, per gli attacchi a distanza ordinari.

Gli attacchi magici dei MAG ignorano l'ostacolo dei boschi, ma non quello delle colline e delle alture ripide. Le unità interposte continuano a bloccare la linea di vista anche per gli attacchi magici.

Un bersaglio adiacente non richiede un controllo di linea di vista intermedio.

## 8. Risoluzione degli scontri

Attaccante e difensore tirano ciascuno **1d6**. Al risultato si aggiunge il rispettivo fattore di combattimento e i modificatori applicabili.

**Punteggio = 1d6 + fattore di combattimento + modificatori**

### 8.1 Fattori base

| Unità | Fattore di combattimento |
|---|---:|
| BD — Fanteria Pesante | +4 |
| PK — Picchieri / Falange | +3 |
| KN — Cavalleria Pesante | +4 |
| LH — Cavalleria Leggera | +2 |
| BW — Arcieri / Balestrieri | +2 |
| PS — Schermagliatori | +2 |
| HERO — Eroe / Campione | +5 |
| BEH — Mostro / Behemoth | +5 |
| FLY — Creatura Volante | +3 |
| MAG — Mago / Arcanista | +2 |

Il Generale riceve un bonus di **+1** al proprio fattore di combattimento.

### 8.2 Modificatori

| Circostanza | Modificatore |
|---|---:|
| Unità su Collina o Altura Ripida | +1 al combattimento |
| Attacco di fianco | +1 all'attaccante |
| Attacco alle spalle | +2 all'attaccante |
| Ogni unità alleata adiacente al difensore, fino a 2 | +1 alla difesa per unità |
| Ogni unità alleata adiacente all'attaccante, fino a 2 | +1 alla difesa per unità |
| Terrore di un Behemoth contro nemico non eroico e non Generale | −1 al fattore avversario, secondo le condizioni sotto indicate |

Il bonus di altura si applica all'unità che occupa la collina o l'altura, sia in attacco sia in difesa.

Il supporto viene calcolato contando le unità alleate adiacenti all'unità che combatte, fino a un massimo di due. Il bonus di supporto è applicato al fattore del rispettivo combattente.

### 8.3 Fianco e retro

La posizione dell'attaccante rispetto al fronte del difensore determina l'arco di attacco:

- **Fronte:** nessun bonus.
- **Fianco:** +1 all'attaccante.
- **Retro:** +2 all'attaccante.

L'orientamento del difensore è quindi un elemento determinante della difesa.

### 8.4 Terrore

Il Behemoth causa Terrore.

- Un attaccante non eroico e non Generale subisce −1 quando attacca in mischia un Behemoth.
- Un difensore non eroico e non Generale subisce −1 quando viene attaccato in mischia da un Behemoth.
- Un attacco a distanza contro un Behemoth applica −1 al fattore del tiratore.
- Eroi e Generali non subiscono il malus da Terrore.

Il codice applica i modificatori del Terrore in base al tipo dell'unità e alla modalità di attacco.

### 8.5 Esiti

Si confrontano i punteggi finali:

| Risultato | Esito |
|---|---|
| Attaccante superiore, ma meno del doppio | Il difensore arretra di un esagono |
| Attaccante almeno doppio rispetto al difensore | Il difensore viene distrutto |
| Difensore superiore in mischia, ma meno del doppio | L'attaccante arretra di un esagono |
| Difensore almeno doppio rispetto all'attaccante in mischia | L'attaccante viene distrutto |
| Difensore superiore contro un attacco a distanza | Tiro inefficace; nessun arretramento |
| Punteggi uguali | Stallo; nessuna perdita |

L'arretramento avviene in una casella libera compatibile con la direzione di ritirata. Il sistema prova prima la direzione principale e poi le due direzioni laterali.

Se non esiste una casella valida in cui arretrare, l'unità viene distrutta.

## 9. Tipologie di unità: impiego

| Codice | Unità | Ruolo e caratteristiche |
|---|---|---|
| BD | Fanteria Pesante | Combattimento +4, movimento 2. Solida in mischia frontale. |
| PK | Picchieri / Falange | Combattimento +3, movimento 2. Formazione adatta a mantenere una linea compatta e contrastare la cavalleria. |
| KN | Cavalleria Pesante | Combattimento +4, movimento 3. Forte negli scontri su terreno aperto; meno adatta ai terreni difficili. |
| LH | Cavalleria Leggera | Combattimento +2, movimento 4. Rapida, può disimpegnarsi e attraversare fiumi aperti al costo previsto. |
| BW | Arcieri / Balestrieri | Combattimento +2, movimento 2, gittata 2. Attacco a distanza gratuito con linea di vista. |
| PS | Schermagliatori | Combattimento +2, movimento 3. Disimpegno, movimento agevolato in boschi e terreno accidentato. |
| HERO | Eroe / Campione | Combattimento +5, movimento 3. Unità eroica immune al Terrore. |
| BEH | Mostro / Behemoth | Combattimento +5, movimento 2. Causa Terrore; può essere colpito a distanza. |
| FLY | Creatura Volante | Combattimento +3, movimento 4. Sorvola i terreni e ignora le ZoC; attraversa ogni esagono al costo di 1,0. |
| MAG | Mago / Arcanista | Combattimento +2, movimento 2, gittata 3. Attacco magico che ignora la copertura dei boschi. |

## 10. Terreni: effetti tattici

| Terreno | Movimento | Effetto tattico |
|---|---:|---|
| Pianura Aperta | 1,0 | Terreno favorevole alle manovre e alla cavalleria. |
| Terreno Ondulato | 1,2 | Rallenta leggermente il movimento. |
| Collina | 1,5 | Conferisce +1 in combattimento a chi la occupa e blocca la linea di vista. |
| Altura Ripida | 2,0 | Conferisce +1 in combattimento e blocca la linea di vista; difficile da attraversare. |
| Bosco Fitto | 2,0 | Blocca il tiro ordinario; gli PS lo attraversano a 1,0. |
| Terreno Accidentato | 2,0 | Rallenta le unità; gli PS lo attraversano a 1,0. |
| Fiume Profondo | Invalicabile normalmente | Richiede un ponte o un guado per le unità terrestri ordinarie. |
| Guado Fluviale | 2,0 | Attraversamento consentito a tutte le unità terrestri. |

Le strade riducono a 1,0 il costo di movimento dei terreni con costo superiore a 1,0. Un ponte stradale consente di attraversare il fiume al costo di 1,0.

## 11. Generali

Ogni esercito dispone di un Generale, contrassegnato da ★.

Il Generale ha due funzioni fondamentali:

1. Fornisce +1 al fattore di combattimento della propria unità.
2. Riduce il costo degli ordini: le unità entro quattro esagoni pagano il costo ordinario; oltre tale distanza pagano un PIP aggiuntivo.

La perdita del Generale determina immediatamente la sconfitta della fazione, indipendentemente dal numero di unità ancora presenti.

## 12. Eserciti disponibili

### 12.1 Storico Antico

- **Legione Romana (Polibiana)**
- **Falange Ellenistica (Macedone)**
- **Orda della Steppa (Parti / Unni)**
- **Impero Persiano (Achemenide)**
- **Guerrieri Galli / Germani**
- **Normanni / Feudali (XI secolo)**

### 12.2 Fantasy

- **Regno della Luce**
- **Orde dell'Abisso**
- **Coven Silvestre (Elfi e Arcani)**

Le formazioni hanno composizioni differenti: la scelta dell'esercito determina quali tipologie di unità sono disponibili e la loro disposizione iniziale.

## 13. Modalità di gioco

### Giocatore contro IA

Un giocatore controlla una fazione e l'intelligenza artificiale controlla l'altra. Sono disponibili i comportamenti IA previsti dall'interfaccia:

- **Tattico**
- **Aggressivo**

### Due giocatori locali

Due giocatori si alternano sullo stesso dispositivo, controllando rispettivamente Nord e Sud.

## 14. Salvataggio e ripristino

La partita può essere esportata in formato JSON e successivamente importata.

Il salvataggio conserva i dati della mappa, le impostazioni della partita, la posizione e lo stato delle unità, il turno, la fazione attiva, i PIP, le perdite e la cronaca degli scontri.

---

# Strategie per vincere

I consigli seguenti derivano dalle regole e dai valori implementati in Vexilla 1.4.9. Non garantiscono la vittoria: i risultati dei combattimenti dipendono anche dai dadi.

## 15. Proteggere il Generale

La perdita del Generale conclude immediatamente la partita. Non conviene quindi esporlo per ottenere un vantaggio locale.

- Mantienilo dietro la linea principale o in una posizione protetta.
- Evita di lasciarlo isolato o raggiungibile dalla cavalleria avversaria.
- Controlla la distanza delle unità dal Generale: oltre quattro esagoni gli ordini costano un PIP aggiuntivo.
- Se il fronte si sposta, valuta di riposizionare il Generale per mantenere il maggior numero possibile di unità entro il raggio di quattro esagoni.

Il Generale non è soltanto un'unità da proteggere: è anche il centro logistico del sistema PIP.

## 16. Conservare i PIP

I PIP sono una risorsa limitata e casuale, compresa tra uno e sei per turno.

- Evita rotazioni non necessarie: anche cambiare fronte costa un ordine.
- Dai priorità alle unità che possono ottenere un risultato concreto nel turno.
- Sfrutta i gruppi compatti per avanzare più unità con un solo PIP.
- Non allontanare inutilmente le unità dal Generale.
- Considera il costo maggiorato delle seconde attivazioni prima di muovere un'unità una prima volta.

Il combattimento è gratuito in termini di PIP: quando un attacco valido è disponibile, può essere conveniente risolverlo prima di spendere i punti comando in altre manovre.

## 17. Mantenere una linea coerente

Una linea continua riduce le possibilità che il nemico raggiunga il fianco o il retro delle unità.

- Mantieni le unità da mischia in posizioni reciprocamente supportate.
- Evita di lasciare varchi che permettano alla cavalleria o alle unità volanti di penetrare.
- Orienta correttamente le unità prima che il nemico arrivi a contatto.
- Non creare sporgenze isolate: possono essere attaccate da più direzioni.

Il supporto alleato può aggiungere fino a +2 al fattore di combattimento. Le unità adiacenti non sono quindi soltanto una barriera fisica: contribuiscono direttamente alla difesa.

## 18. Cercare i fianchi e il retro

Gli attacchi laterali e posteriori aumentano il punteggio dell'attaccante:

- fianco: +1;
- retro: +2.

Per sfruttarli:

- usa LH e FLY per aggirare le linee nemiche;
- costringi il difensore a orientarsi verso una minaccia, poi attacca da un'altra direzione;
- concentra più unità contro un bersaglio già impegnato;
- evita di lasciare le unità con il fronte rivolto lontano dalle minacce più pericolose.

Un attacco alle spalle può trasformare un combattimento equilibrato in uno scontro nettamente favorevole.

## 19. Sfruttare le alture

Collina e Altura Ripida forniscono +1 in combattimento all'unità che le occupa e bloccano la linea di vista.

- Occupa le alture prima che lo faccia il nemico.
- Usa le posizioni elevate per rafforzare i reparti più importanti.
- Impiega le alture per interrompere il tiro degli arcieri e dei maghi avversari.
- Non affrontare frontalmente un'unità in altura se puoi aggirarla.

L'Altura Ripida costa 2,0 punti movimento, quindi può essere utile pianificare l'avanzata prima del contatto.

## 20. Impiegare correttamente le unità leggere

LH, PS e FLY possono disimpegnarsi dalle Zone di Controllo nemiche. Questa capacità permette loro di evitare combattimenti sfavorevoli e cambiare settore.

- Usa LH per minacciare fianchi, retro e linee arretrate.
- Usa PS per attraversare boschi e terreno accidentato con costo 1,0.
- Usa FLY per superare ostacoli e ZoC, raggiungendo posizioni difficili da difendere.
- Non impegnare queste unità in una mischia frontale prolungata contro reparti con fattori di combattimento superiori.

La mobilità è il loro vantaggio principale: sprecarla in uno scontro frontale riduce il loro valore tattico.

## 21. Proteggere arcieri e maghi

BW e MAG possono attaccare senza spendere PIP, ma hanno fattori di combattimento base relativamente bassi.

- Mantienili dietro le unità da mischia.
- Evita che un nemico occupi l'esagono direttamente davanti al tiratore: in quel caso il tiro a distanza non è disponibile.
- Mantieni libera la linea di vista.
- Ricorda che i boschi bloccano il tiro dei BW, ma non quello magico dei MAG.
- Usa la gittata dei MAG (3) per colpire da una posizione più arretrata rispetto ai BW (2).

Gli attacchi a distanza sono utili per indebolire o eliminare unità senza esporre direttamente i tiratori.

## 22. Usare il terreno per rallentare il nemico

I terreni difficili possono impedire a una formazione di raggiungere il fronte nel turno previsto.

- Difendi i passaggi obbligati presso fiumi, guadi e ponti.
- Usa boschi e terreno accidentato per ostacolare la cavalleria pesante.
- Controlla le strade: rendono più rapido il movimento attraverso i terreni difficili.
- Non affidare la difesa di un ponte a una sola unità se il nemico può concentrarvi più attacchi.

I fiumi sono particolarmente importanti: senza ponte o guado, molte unità non possono attraversarli.

## 23. Concentrare la forza

Il sistema premia la superiorità locale attraverso il supporto e gli attacchi da fianco.

- Evita di distribuire uniformemente tutte le unità lungo il fronte.
- Individua un settore nel quale ottenere superiorità numerica.
- Impegna il nemico frontalmente e cerca di colpirlo sul fianco con unità mobili.
- Mantieni riserve in grado di chiudere eventuali brecce.

Concentrare le forze su un bersaglio aumenta le possibilità di superare il suo punteggio e ottenere un arretramento o una distruzione.

## 24. Sfruttare le ritirate forzate

Un'unità sconfitta in combattimento arretra se trova una casella valida. Se non può arretrare, viene distrutta.

- Cerca di attaccare unità nemiche vicine a fiumi, bordi della mappa o altri ostacoli.
- Blocca le possibili caselle di ritirata con le tue unità.
- Evita di lasciare corridoi liberi dietro un reparto nemico che intendi eliminare.
- Valuta la posizione del bersaglio prima di scegliere quale unità attaccare.

Non è sempre necessario ottenere un punteggio doppio: anche una vittoria semplice può eliminare il bersaglio se la ritirata è impossibile.

## 25. Gestire la soglia delle perdite

La quarta perdita determina la rotta dell'esercito.

- Conta le perdite di entrambe le fazioni.
- Quando il nemico è vicino alla quarta perdita, privilegia gli attacchi con maggiori probabilità di eliminazione.
- Proteggi le unità già esposte o in posizione di ritirata bloccata.
- Non sacrificare un reparto per un vantaggio marginale se questo espone il Generale.

La vittoria può arrivare eliminando il Generale oppure raggiungendo quattro perdite: entrambe le condizioni devono guidare le priorità tattiche.

## 26. Priorità operative consigliate

Una sequenza di valutazione utile durante il turno è:

1. Verificare se il Generale è minacciato.
2. Controllare i bersagli che possono essere eliminati immediatamente.
3. Risolvere gli attacchi validi, che non consumano PIP.
4. Valutare se è possibile ottenere attacchi di fianco o alle spalle.
5. Usare i PIP per avanzare o ruotare le unità necessarie.
6. Preferire gli avanzamenti coordinati dei gruppi compatti.
7. Conservare una riserva di unità per proteggere i fianchi e il Generale.
8. Terminare il turno quando gli ordini disponibili non consentono ulteriori manovre utili.

---

## Riferimento rapido

| Regola | Valore |
|---|---|
| Dado comando | 1d6 PIP |
| Ordine entro 4 esagoni dal Generale | 1 PIP |
| Ordine oltre 4 esagoni dal Generale | 2 PIP |
| Seconda attivazione | +1 PIP |
| Rotazione | 1 ordine |
| Attacco in mischia | Gratuito |
| Attacco a distanza | Gratuito |
| Gittata BW | 2 esagoni |
| Gittata MAG | 3 esagoni |
| Bonus altura | +1 |
| Bonus fianco | +1 |
| Bonus retro | +2 |
| Supporto adiacente | +1 per unità, massimo +2 |
| Perdite per la rotta | 4 |
| Condizione alternativa di vittoria | Eliminazione del Generale |

## Nota sulla versione

Questo regolamento è riferito al comportamento del programma **Vexilla 1.4.9**. In caso di differenze tra questo documento e una versione successiva del software, fanno fede le meccaniche effettivamente implementate in quella versione.

---

**OFFICINA DEGLI ENIGMI**  
Copyright © 2026 by Alessandro Valli
