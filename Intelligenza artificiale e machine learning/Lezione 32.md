# Gioco multiagente e ricerca con avversario
Uno degli ultimi temi affrontati nel corso riguarda la **ricerca con avversario**, che rientra nel contesto più ampio dei **giochi multiagente**. Abbiamo definito "gioco" uno scenario in cui **più agenti interagiscono**, spesso con **obiettivi in conflitto**.
Ci si è focalizzati su una classe specifica di giochi:
- **Deterministici**, cioè privi di elementi aleatori.
- **A turni alternati**, in cui i giocatori si alternano nel compiere le mosse.
- **A informazione completa**, ovvero ogni giocatore conosce perfettamente lo stato dell’ambiente in ogni momento.
Sebbene il termine "multiagente" implichi la presenza di più partecipanti, in questo corso ci siamo **limitati a due agenti**, semplificando così l’analisi e la modellazione delle strategie.
## Algoritmi e modelli per la ricerca nei giochi
Nel contesto dei giochi, è stata approfondita l’idea che ciascun agente cerchi di **massimizzare il proprio guadagno**, mentre l’altro cerca di **minimizzare quello dell’avversario**. Questo porta naturalmente alla **formulazione matematica** di algoritmi come **Minimax**, usato nei giochi a somma zero: $$\text{Minmax}(s) = \begin{cases}
\max_{a \in A(s)}\text{Minmax}(\text{Resut(s, a)}) \quad \text{se } s \text{ è uno stato del giocatore} \\ \min_{a \in A(s)}\text{Minmax}(\text{Resut(s, a)}) \quad \text{se } s \text{ è uno stato dell'avversario}
\end{cases}$$
Dove:
- $s$ è lo stato corrente
- $A(s)$ è l'insieme delle azioni disponibili in $s$
- $\text{Result}(s, a)$ è lo stato risultate dall'azione $a$
Questo tipo di modellazione è particolarmente rilevante in **machine learning**, soprattutto nell’ambito dell’apprendimento per rinforzo competitivo (_competitive reinforcement learning_) e nella simulazione di comportamenti intelligenti in ambienti simulati.
## Giochi competitivi a due agenti e strategie ottimali
Nel contesto del _machine learning_ applicato ai giochi, consideriamo situazioni in cui sono presenti **due agenti in conflitto**. In tali scenari, l'obiettivo è ideare un **algoritmo capace di individuare una strategia ottimale** per uno dei giocatori, definito "innovatore", assumendo che l'altro agente si comporti come un avversario razionale.
A tal fine, si introduce l’**algoritmo Minimax**, che opera assumendo che:
- il nostro obiettivo è **massimizzare una funzione di utilità**, che rappresenta quanto stiamo "vincendo" in uno stato terminale del gioco,
- l’avversario, al contrario, cercherà **di minimizzare** la stessa funzione.
L’assunzione chiave è che l'avversario scelga sempre la **mossa migliore a sua disposizione**, ovvero quella che riduce maggiormente il nostro vantaggio.
### Struttura e funzionamento dell'algoritmo minmax
L’algoritmo Minimax può essere descritto come un’esplorazione in profondità dell’**albero delle mosse del gioco**, con comportamenti alternati a seconda di chi ha il turno:
- Quando è il **nostro turno**, l’algoritmo seleziona la mossa che **massimizza** la funzione di utilità.
- Quando è il turno dell’**avversario**, l’algoritmo assume che verrà selezionata la mossa che **minimizza** tale funzione.
La formula ricorsiva del Minimax è la seguente: $$\text{Minmax}(s) = \begin{cases}
\max_{a \in A(s)}\text{Minmax}(\text{Resut(s, a)}) \quad \text{se } s \text{ è uno stato del giocatore} \\ \min_{a \in A(s)}\text{Minmax}(\text{Resut(s, a)}) \quad \text{se } s \text{ è uno stato dell'avversario}
\end{cases}$$Dove:
- $s$ è lo stato corrente
- $A(s)$ è l'insieme delle azioni disponibili in $s$
- $\text{Result}(s, a)$ è lo stato risultate dall'azione $a$
### Complessità dello spazio di ricerca
Uno degli aspetti più rilevanti nei giochi è che lo **spazio di ricerca tende a essere estremamente ampio**. Anche in giochi molto semplici, come il **tris** (tic-tac-toe), lo spazio degli stati è già abbastanza grande da rappresentare una sfida computazionale.
Nel caso del tris:
- Il gioco è **risolvibile completamente**, cioè è possibile **esplorare tutto l’albero delle mosse** e sapere, in ogni situazione, qual è la mossa ottimale.
- Un computer è in grado di farlo agevolmente, ma anche un essere umano, con tempo sufficiente, può esplicitare manualmente l’intero albero delle mosse e determinare l'esito migliore.
Questo porta alla nozione di **gioco risolto**: un gioco si considera risolto quando **si conosce l’esito della partita** (vittoria, sconfitta o pareggio), **assumendo che entrambi i giocatori giochino in modo perfetto**.
Nel tris, ad esempio, se entrambi i giocatori **non commettono errori**, il gioco finisce **sempre in pareggio**.
### Risoluzione nei giochi complessi: limiti del minmax
In giochi più complessi, come gli **scacchi**, non è noto se siano completamente risolti. Non sappiamo se esista una sequenza ottimale di mosse che garantisca sempre la vittoria al bianco, al nero o un pareggio, **assumendo gioco perfetto** da entrambe le parti.
Questo è dovuto alla **complessità computazionale** che impedisce agli algoritmi di ricerca, come Minimax, di **esplorare l’intero albero delle mosse**. La profondità e la ramificazione sono così estese da renderne l’esplorazione **computazionalmente proibitiva**.
### Ricerca parziale dell'albero: potature e strategie
Per superare questo ostacolo, si utilizzano strategie che permettono una **ricerca parziale**, evitando di esplorare interamente l’albero del gioco. Una delle più efficaci è l’**ottimizzazione alpha-beta pruning** (potatura alfa-beta).
L’idea è di escludere, durante l’esplorazione, **intere porzioni dell’albero che non possono influenzare il risultato finale**, riducendo così drasticamente il numero di stati da analizzare.
Pur tagliando rami dell’albero, l’algoritmo continua a restituire **la stessa mossa ottimale** che si otterrebbe con una ricerca Minimax completa. L’efficienza dell’algoritmo ne esce potenziata, **senza compromettere l’accuratezza** della decisione.
### Limiti dell'alpha-beta pruning
Tuttavia, l’alpha-beta pruning **non elimina del tutto il problema della profondità**. In molti casi, l’algoritmo deve comunque **esplorare almeno una (o più) ramificazioni dell’albero fino alla profondità massima**, ovvero **fino agli stati terminali** del gioco.
In giochi più complessi, questa esigenza rende ancora il metodo **inapplicabile nella pratica**, a causa dei costi computazionali eccessivi. La **profondità dell’albero**, in termini di mosse possibili e combinazioni, cresce in maniera esponenziale, rendendo difficile valutare ogni scenario fino alla fine della partita.
### Limiti della ricerca minmax nei giochi complessi
Nel contesto dei giochi complessi come gli scacchi, si osserva che alcune partite possono durare un numero estremamente elevato di mosse. Questo comporta che l'espansione completa dell'albero delle mosse — anche solo di una sua porzione — diventa computazionalmente **molto onerosa**.
Anche se l’**algoritmo di potatura alpha-beta** riesce a escludere porzioni dell’albero non necessarie per la decisione ottimale, in **almeno una linea di gioco** l’espansione fino agli **stati terminali** rimane obbligatoria. Ciò comporta comunque un costo elevato in termini di tempo e memoria.
### Ricerca a profondità limitata: soluzione pratica
Per affrontare questi limiti, si introduce una strategia basata sulla **ricerca a profondità limitata**. In questo approccio si accetta che, in scenari troppo complessi, **non sia possibile esplorare fino alla fine tutte le partite**. Pertanto, la ricerca viene **interrotta anticipatamente**, ovvero si definisce una **profondità massima $d$** oltre la quale **non si procede**.
Tutti gli stati raggiunti a questa profondità vengono **trattati come se fossero terminali**, anche se in realtà rappresentano **situazioni intermedie**.
#### Problema della valutazione degli stati non terminali
A differenza degli stati terminali, per i quali si può applicare una **funzione di utilità** (che indica chiaramente chi ha vinto o perso), negli stati intermedi **non è possibile determinare un vincitore**. In questi casi, è necessario introdurre un **criterio alternativo di valutazione**: la **funzione euristica**.
Questa funzione ha il compito di stimare **quanto sia vantaggiosa una certa configurazione di gioco** per il giocatore Max (il nostro agente). L’obiettivo è assegnare un valore che approssimi **la probabilità di vittoria futura**, a partire da quello stato.
## Combinazione di minmax ed euristica
Nel modello euristico del Minimax con profondità limitata, la logica dell’algoritmo si mantiene simile a quella classica, ma con una modifica chiave: **quando viene raggiunta la profondità limite**, non si applica la funzione di utilità, bensì la funzione euristica.
La formulazione dello pseudocodice può essere così descritta: $$\text{Minmax}_{h}(s, d) = \begin{cases}
h(s) \quad \text{se } d = 0 \text{ o } s \text{ è terminale}  \\
\max_{a \in A(s)}\text{Minmax}_{h}(\text{Resut(s, a)}, d - 1) \quad \text{se } s \text{ è uno stato di Max} \\ \min_{a \in A(s)}\text{Minmax}_{h}(\text{Resut(s, a)}, d-1) \quad \text{se } s \text{ è uno stato di Min}
\end{cases}$$
Dove:
- $h(s)$ è la funzione euristica che valuta lo stato $s$
- $d$ è la profondità residua della ricerca
Questa versione consente di mantenere la logica decisionale, ma rende l’algoritmo **più praticabile nei giochi con spazi di ricerca molto ampi**.
#### Limitazioni della profondità fissa
Nonostante la sua utilità, la **ricerca a profondità limitata** presenta alcune criticità:
- Il valore di profondità fissato $d$ potrebbe non essere sufficiente per cogliere **le dinamiche strategiche a lungo termine**.
- Le valutazioni ottenute tramite la funzione euristica **possono essere approssimative** e quindi meno affidabili in certi contesti.
#### Miglioramento tramite deepining iterativo
Una tecnica spesso utilizzata per migliorare questo approccio è il **deepening iterativo**. Si tratta di un metodo che combina **la ricerca a profondità crescente** con la valutazione euristica. In particolare:
1. Si imposta inizialmente una profondità molto bassa (ad esempio $d = 1$)
2. Si esegue la ricerca Minimax a quella profondità.
3. Si **aumenta progressivamente** il valore di $d$, ripetendo la ricerca ogni volta.
4. Si mantiene **in memoria l’ultima miglior mossa trovata**, così da avere sempre una soluzione approssimata, anche in caso di interruzione prematura.
Questa tecnica è particolarmente utile in **sistemi real-time** o quando si hanno **vincoli temporali rigidi**, perché permette di **bilanciare qualità della decisione e tempo disponibile**.
### Gestione del tempo nei giochi: perchè l'iterative deepening è fondamentale
L'**iterative deepening** (ricerca a profondità iterativa) è particolarmente utile nei giochi in cui il **tempo per effettuare una mossa è limitato**. In questi casi, è problematico decidere a priori a quale profondità esplorare l’albero delle mosse:
- Se si sceglie una **profondità troppo bassa**, l’algoritmo terminerà in tempo, ma la valutazione sarà **poco accurata**, poiché l’orizzonte decisionale è limitato.
- Se si opta per una **profondità troppo elevata**, si rischia di non terminare l’elaborazione in tempo, con il risultato di **non produrre alcuna mossa valida** entro il limite.
La soluzione è appunto l’**iterative deepening**: si inizia la ricerca a profondità 0, si sceglie una mossa, poi si ripete il processo aumentando la profondità ad 1, quindi 2, e così via. In ogni iterazione, la miglior mossa trovata fino a quel punto viene aggiornata. Quando il tempo scade, si restituisce la **mossa trovata all’ultima profondità completata**, che rappresenta la valutazione **più accurata possibile nel tempo disponibile**.
#### Ruolo della funzione euristica nei giochi
Quando si tronca l’esplorazione prima di raggiungere uno stato terminale, non è possibile usare direttamente la **funzione di utilità** (che indica l’esito di vittoria/sconfitta). In questi casi, si ricorre a una **funzione euristica**, che ha lo scopo di **stimare la probabilità di vittoria** a partire dallo stato corrente $S$.
La funzione euristica è quindi una **stima della funzione di utilità**, ed è utilizzata per attribuire un valore anche a **stati intermedi** del gioco, cioè a configurazioni in cui la partita non è ancora conclusa.
#### Differenze tra  euristiche nei contesti monoagente e multiagente
Nel **contesto monoagente** (come la ricerca di percorsi), la funzione euristica stimava la **distanza in termini di costo** da uno stato iniziale al nodo obiettivo.
Nel **contesto multiagente**, come nei giochi competitivi, la funzione euristica **non stima una distanza**, ma la **probabilità di arrivare a uno stato vincente**. Il nodo obiettivo non è definito a priori, ma dipende dalle mosse sia nostre che dell’avversario. L’euristica deve quindi valutare **quanto è favorevole la situazione attuale** per il giocatore Max.
#### Requisiti di una buona funzione euristica
Per essere efficace, una funzione euristica deve soddisfare tre proprietà fondamentali:
1. **Coerenza con la funzione di utilità**:  
    Se si applica la funzione euristica a **stati terminali**, il valore restituito deve essere **coerente con il risultato effettivo**. In altre parole:
    - Se si vince, la valutazione deve essere alta.
    - Se si perde, deve essere bassa.
    - Se si pareggia, deve avere un valore intermedio.
2. **Significato nei casi non terminali**:  
    Deve fornire una stima realistica della **probabilità di vittoria futura**, anche per stati intermedi del gioco.
3. **Efficienza computazionale**:  
    Deve essere **rapida da calcolare**. Se la funzione è molto accurata ma richiede troppo tempo per essere valutata, si rischia di **vanificare il risparmio ottenuto** dall’interruzione anticipata della ricerca.
#### Esempio di funzione euristica: caso del tris
![[image-1129.png]]
Nel gioco del **tris (tic-tac-toe)**, un esempio semplice ma efficace di funzione euristica può essere definito come segue: $$h(s) = n_{X} - n_{O}$$Dove:
- $n_{X}$ è il **numero di linee potenzialmente vincenti** ancora disponibili per il giocatore $X$
- $n_{O}$ è il numero di linee disponibili per il giocatore avversario $O$
Una linea è considerata "potenzialmente vincente" se **non contiene pedine dell’avversario** e c’è ancora spazio per completarla. Questo tipo di euristica **non garantisce una previsione esatta**, ma è una **buona approssimazione della forza della posizione**.
### Euristiche nei giochi: approccio strategico alla valutazione degli stati
Nel contesto del _machine learning applicato ai giochi_, una **funzione euristica** ha il compito di stimare il valore di una posizione di gioco, anche quando questa **non è uno stato terminale**. Questo è fondamentale nei giochi complessi dove non è possibile espandere l’intero albero delle mosse.
#### Esempio: euristica nel gioco del tris
Nel gioco del **tris**, una funzione euristica semplice ma efficace può essere: $$h(s) = n_{X} - n_{O}$$Dove:
- $n_{X}$ appresenta il numero di righe, colonne o diagonali ancora **libere** (cioè senza simboli avversari) che potrebbero permettere al giocatore $X$ di completare il tris
- $n_{O}$ rappresenta lo stesso numero ma per l'avversario $O$
Ad esempio, se il giocatore $X$ ha due linee ancora potenzialmente vincenti e l’avversario solo una, il valore dell’euristica sarà: $$h(s) = 2 - 1 = 1$$Questo valore positivo indica che la situazione è attualmente **più favorevole a** $X$. L’euristica assegna punteggi positivi agli stati in cui il nostro agente ha buone probabilità di vittoria, e punteggi negativi in cui è l’avversario ad avere vantaggio.
Nel tris, questa euristica è didattica perché **l’intero spazio degli stati è esplorabile** anche senza troncamenti o semplificazioni. Tuttavia, in giochi più grandi, come gli **scacchi**, le funzioni euristiche diventano essenziali.
#### Euristica semplice negli scacchi: conteggio del materiale
Uno degli approcci più basilari per definire una funzione euristica negli scacchi è il **conteggio dei pezzi in gioco**. Una prima formula possibile è: $$h(s) = \text{num}_{\text{miei}} - \text{num}_{\text{avversario}}$$Tuttavia, questa valutazione **ignora completamente il tipo di pezzo**, cioè considera un pedone e una regina equivalenti, il che è evidentemente sbagliato. Per superare questo limite, si introduce un **punteggio associato a ciascun pezzo**, comunemente accettato nella pratica scacchistica:
- Pedone = 1
- Cavallo/Alfiere = 3
- Torre = 5
- Regina = 9
##### Euristica ponderata sul valore dei pezzi
Possiamo allora riformulare l’euristica come: $$h(s) = B - N$$Dove:
- $B$ è la somma ponderata dei valori di tutti i pezzi **del nostro giocatore** presenti sulla scacchiera,
- $N$ è la somma ponderata dei pezzi **dell’avversario**.
Questa versione dell’euristica fornisce un’indicazione più precisa della **superiorità materiale**.
#### Limiti dell'euristica materiale: mancanza di informazioni posizionali
Tuttavia, anche questa euristica ha delle limitazioni importanti:
1. **Non tiene conto della posizione dei pezzi**:  
    Due configurazioni con lo stesso valore materiale possono avere significati strategici molto diversi, a seconda di dove si trovano i pezzi sulla scacchiera.
2. **Non considera il momento della partita**:  
    Per esempio, **perdere un pedone** nella terza mossa (quando tutti i pezzi sono ancora in gioco) ha un impatto strategico molto minore rispetto a perderlo nel **finale di partita**, quando restano solo pochi pezzi. In quest’ultimo caso, la perdita può risultare decisiva.
#### Euristica normalizzata: peso relativo del vantaggio
Per tener conto della dinamica della partita, si può introdurre un **fattore di normalizzazione**, in modo da modulare l'importanza del vantaggio materiale in base al totale dei pezzi ancora in gioco. Ad esempio: $$h'(s) = \frac{B - N}{B + N}$$Questa forma **pesa il vantaggio relativo**. Quando la somma $B + N$ è elevata (quindi all’inizio del gioco), una piccola differenza tra $B$ e $N$ ha **poco impatto**. Viceversa, a fine partita, quando ci sono pochi pezzi sulla scacchiera, **la stessa differenza pesa di più**.
#### Conoscenza del dominio e progettazione dell'euristica
Come osservazione finale, è fondamentale sottolineare che la progettazione di una buona funzione euristica **dipende fortemente dalla conoscenza del gioco specifico**. Nei giochi più complessi, chi conosce profondamente le regole e le dinamiche (come nel caso degli scacchi) sarà in grado di progettare euristiche **più sofisticate e realistiche**, che tengano conto anche di:
- controllo del centro,
- mobilità dei pezzi,
- struttura dei pedoni,
- sicurezza del re, ecc.
Tuttavia, queste forme avanzate non sono richieste a livello introduttivo o d’esame. Sono utili però per comprendere quanto **la qualità dell’euristica impatti direttamente sulle prestazioni dell’agente intelligente**.
#### Euristiche e conoscenza esperta: ruolo dell'esperienza nel gioco
Una buona **funzione euristica** nasce spesso dalla **conoscenza approfondita del gioco**. In generale, più un agente (o un progettista) conosce le dinamiche, le strategie e le regole di un gioco, più sarà in grado di progettare una **euristica raffinata, discriminante e precisa**.
Le euristiche migliori sono spesso sviluppate da esperti del dominio, che sanno individuare quali aspetti della configurazione di gioco hanno un impatto reale sull’esito finale.
#### Limiti delle euristiche basate solo sul materiale
![[image-1130.png]]
Consideriamo due scenari apparentemente simili negli **scacchi**, in cui i pezzi presenti sulla scacchiera sono gli stessi, e addirittura il giocatore nero ha un **vantaggio materiale** (cioè possiede più pezzi del bianco).
In entrambe le situazioni:
- Gioca il **bianco**.
- I pezzi totali sono identici.
- L’unica differenza è **la posizione della torre bianca**.
In una configurazione, il bianco è in pericolo perché sta per **perdere la torre** e quindi è costretto a una mossa difensiva. Nell’altra, invece, il bianco può **catturare la regina nera**, ottenendo così un vantaggio decisivo.
Le funzioni euristiche precedenti, basate esclusivamente sul **conteggio dei pezzi o sul valore materiale**, darebbero **lo stesso punteggio a entrambi gli stati**. Questo perché non valutano **la posizione dei pezzi né il contesto strategico**. Di conseguenza, non sono in grado di distinguere due scenari che invece, dal punto di vista tattico, sono profondamente diversi.
#### Impatto delle mosse future nella valutazione euristica
Il problema è che queste due configurazioni si trovano **allo stesso livello di profondità** nell’albero di ricerca, ovvero al livello in cui si **tronca** la valutazione (profondità limite). Poiché l’euristica viene applicata a questi stati senza considerare le mosse successive, non è in grado di **prevedere** le conseguenze immediate che porterebbero, ad esempio, alla perdita o alla cattura di un pezzo cruciale.
Questo mette in evidenza una limitazione fondamentale: **la qualità dell’euristica dipende fortemente dalla capacità di rappresentare scenari potenzialmente divergenti**, anche se le strutture superficiali appaiono simili.
#### Posizionamento dei pezzi: variabile critica
Un altro esempio dimostra che **la posizione dei pezzi** può determinare completamente l’esito della partita. Anche qui, due configurazioni presentano esattamente **gli stessi pezzi**, ma disposti in posizioni differenti. A parità di materiale, uno scenario può portare alla **vittoria sicura del bianco**, mentre nell’altro può essere una **sconfitta del nero**, se giocasse in modo errato.
Se l’euristica non tiene conto della **disposizione sulla scacchiera**, due stati che sono in realtà **molto diversi** verranno valutati allo stesso modo. Questo causa **scelte subottimali** da parte dell’agente, che seleziona mosse **casualmente** o in base all’ordine delle azioni nell’implementazione, non sulla base di una reale differenza di valore tra gli stati.
#### Complessità della progettazione euristica nei giochi complessi
La progettazione di funzioni euristiche nei giochi strategici come gli scacchi è **estremamente complessa**, a causa di:
- Regole articolate di spostamento dei pezzi.
- Condizioni di terminazione della partita non ovvie (scacco matto, stallo, ecc.).
- Profondità strategica elevata.
L’euristica deve saper **valutare configurazioni complesse in tempi molto rapidi**, spesso senza poter simulare molte mosse in avanti. Questo comporta una **difficoltà tecnica notevole** e richiede un’elevata competenza nel dominio specifico.
#### Asintosi all'euristica ottimale: livelli avanzati di giocatori
Un’euristica definita a mano da un esperto può **avvicinarsi a una funzione ottimale**, soprattutto se i giocatori a cui si riferisce sono molto forti. Infatti, in tornei ad alto livello, gli errori commessi dai giocatori sono minimi, e le configurazioni tipiche sono ben note.
Tuttavia, è importante ricordare che l’euristica **deve essere fissata in partenza** e **non può cambiare dinamicamente** durante il gioco. Una volta definita, essa rimane **costante per tutto il processo decisionale** dell’agente.
La progettazione dell’euristica può ovviamente coinvolgere **conoscenze umane**, ma il suo utilizzo in fase di gioco è **completamente automatizzato**. Non c’è intervento umano nella scelta delle mosse; l’umano contribuisce solo **alla progettazione della funzione**.
##### Dall'euristica umana alla collaborazione esperta
In passato, per progettare una buona **funzione euristica**, era fondamentale coinvolgere esperti del gioco. Ad esempio, nel caso degli scacchi, si poteva collaborare con un **grande maestro** per formulare una funzione capace di valutare accuratamente le configurazioni della scacchiera. Questo processo si basava sull’esperienza e sulla capacità dell’esperto di identificare pattern rilevanti e differenze strategiche tra situazioni apparentemente simili.
#### Cambiamento storico: salto evolutivo nel gioco intelligente
![[image-1132.png]]
Tuttavia, nel panorama della competizione tra **giocatori umani e intelligenze artificiali**, si è verificato uno **shift radicale**. Questo cambiamento è ben rappresentato da un grafico (descritto a lezione), che confronta l’andamento del **punteggio Elo** nel tempo:
- La **linea marrone** indica la performance del miglior **giocatore artificiale**.
- La **linea bianca** rappresenta il miglior **giocatore umano**.
Attualmente, **nessun essere umano è in grado di battere i sistemi artificiali di punta**, e il distacco è evidente. Questo **divario è emerso a seguito di un cambio metodologico**: la costruzione della funzione euristica non è più affidata all’uomo.
#### Euristiche apprese con reinforcement learning
L’innovazione chiave è consistita nel sostituire la progettazione manuale delle euristiche con un processo **automatico di apprendimento**, basato su tecniche di **reinforcement learning** (RL). In questo paradigma:
- Non si definisce più a mano quale regola distingue una configurazione vantaggiosa da una sfavorevole.
- Si **addestra una rete neurale** affinché apprenda da sola a valutare le situazioni.
##### Meccanismo di apprendimento
Il processo funziona nel modo seguente:
1. Il sistema comincia a **giocare contro se stesso**, esplorando migliaia (o milioni) di partite.
2. Ogni partita produce un esito finale (vittoria/sconfitta).
3. Per ciascuna posizione incontrata durante il gioco, il sistema **registra**:
    - La configurazione della scacchiera.
    - Il risultato finale ottenuto da quella partita.
Col tempo, il sistema apprende una **funzione di valutazione euristica** $h(s)$, tale che: $$h(s) \approx \mathbb P (\text{vittoria} | s)$$Cioè: il valore dell’euristica in uno stato $s$ è approssimato alla **probabilità empirica di vittoria** a partire da quella configurazione, stimata sulla base delle partite giocate.
#### Dal ragionamento deduttivo all'apprendimento induttivo
Questo passaggio ha segnato un cambiamento profondo nella progettazione dei sistemi intelligenti:
- **Prima**: sistemi **deduttivi**, basati su regole esplicite e definite da esperti umani.
- **Ora**: sistemi **induttivi**, basati sull’**esperienza accumulata** e sull’apprendimento automatico tramite osservazione e auto-gioco.
L'IA non cerca più regole astratte per distinguere le situazioni, ma **deduce dal comportamento e dagli esiti delle partite quali configurazioni sono favorevoli**.
#### Implicazioni competitive: supremazia dell'IA negli scacchi

Il risultato di questo approccio è che oggi **i migliori sistemi artificiali superano largamente ogni giocatore umano**. Tanto che sono stati istituiti **campionati mondiali dedicati esclusivamente ai motori di gioco artificiali**.
Il reinforcement learning ha permesso a questi agenti
- Di costruire **una propria conoscenza strategica**.
- Di affinare la propria funzione euristica senza intervento umano diretto.
- Di **autovalutarsi** e migliorare attraverso il gioco ripetuto.
#### Caso del tris vs scacchi
Un’ultima nota riguarda la distinzione tra giochi **risolti** e **non risolti**:
- Il **tris** è un gioco risolto: esiste una strategia ottimale nota, e sappiamo esattamente come finirà una partita tra giocatori perfetti (pareggio).
- Gli **scacchi**, invece, **non sono ancora risolti**: non conosciamo una strategia perfetta che garantisca l’esito finale della partita. Il gioco è troppo complesso per essere completamente mappato in modo esaustivo.
Questo rende ancora più significativa la capacità dei sistemi RL di apprendere **euristiche efficaci senza una comprensione completa del dominio**.
#### Verso la risoluzione computazionale del gioco degli scacchi
Lo sviluppo dei sistemi di intelligenza artificiale applicati al gioco degli scacchi ci sta progressivamente **avvicinando alla completa risoluzione del gioco**. Sebbene non sia ancora possibile determinare con certezza l’esito di una partita a partire dalla configurazione iniziale, notevoli progressi sono stati compiuti, specialmente nelle **fasi terminali** della partita.
#### Finali di partita: parte risolta
Gli scacchisti più esperti sanno che esiste una porzione del gioco che è **completamente risolta**. In particolare:
- Tutte le configurazioni in cui **rimangono sei o meno pezzi** sulla scacchiera sono state analizzate in modo esaustivo.
- A partire da queste configurazioni, è **noto con certezza l’esito della partita** (vittoria, sconfitta o patta) **assumendo gioco perfetto da entrambe le parti**.
In termini computazionali, possiamo trattare queste configurazioni come **nodi terminali dell’albero di gioco**, anche se la partita non è formalmente conclusa. In effetti, dato il numero limitato di pezzi, il numero di possibili mosse future è contenuto, e quindi l’analisi esaustiva diventa praticabile.
#### Motivo per cui i finali sono risolvibili
La risoluzione di questi scenari è stata possibile proprio grazie a due fattori:
1. **Il numero di pezzi in gioco è ridotto**, limitando il numero complessivo di stati raggiungibili.
2. **Il numero di mosse possibili per ciascun giocatore è contenuto**, permettendo di costruire **tablebases** (basi di conoscenza precomputate) che registrano esattamente la mossa migliore per ogni possibile configurazione.
Queste basi dati rappresentano **conoscenza perfetta** e sono oggi integrate nei motori scacchistici per garantire il comportamento ottimale nei finali.
#### Aperture: parte codificata e studiate
Un altro ambito ben definito nel gioco degli scacchi è costituito dalle **aperture**. I primi 10–15 movimenti della partita sono **ampiamente codificati** e studiati da secoli:
- Esistono **cataloghi di aperture** che descrivono le migliori sequenze di mosse iniziali.
- I giocatori, sia umani che artificiali, seguono queste sequenze per massimizzare le possibilità di ottenere una posizione favorevole.
Con l’aiuto dell’intelligenza artificiale e dell’analisi statistica, la **copertura delle aperture** si è estesa nel tempo, arrivando anche oltre le 20 mosse nei casi più avanzati.
#### Medio gioco: parte ancora non risolta
Il **punto critico** nella risoluzione del gioco è rappresentato dal **medio gioco**, ovvero la fase che collega:
- Le **aperture**, ben codificate,
- Ai **finali**, ormai risolti in molte configurazioni.
È proprio nel medio gioco che si concentrano:
- La **complessità strategica**,
- La **variabilità massima**,
- E quindi l’interesse residuo per il gioco umano.
Se in futuro si riuscisse a colmare anche questo divario, il gioco degli scacchi diventerebbe, come il **tris**, completamente risolto. In altre parole, si conoscerebbe:
- La sequenza ottimale di mosse dal primo turno alla fine,
- Per entrambi i colori (bianco e nero),
- Indipendentemente dalle risposte dell’avversario.
In sintesi:
- **I finali** sono risolti grazie alla computazione esaustiva e ai pochi pezzi in gioco.
- **Le aperture** sono codificate e oggetto di studio approfondito.
- **Il medio gioco** resta la parte più complessa e non completamente formalizzata.
Nel tempo, le tecnologie di **machine learning**, in particolare il reinforcement learning, stanno progressivamente riducendo questo intervallo. Ma per ora, la **completa risoluzione del gioco degli scacchi** resta una frontiera ancora da superare.

%% manca la seconda parte, conversaione zuzupets12@gmail.com, "pianificazione corso machine learning"