# Razionalità e azioni razionali
![[image-1039.png]]
Un'azione razionale è quella che mira a **massimizzare un certo obiettivo**. Questo approccio si distingue nettamente da quello che tenta di imitare il pensiero umano, perché si basa su una visione più _utilitaristica_ dell’intelligenza artificiale.
L’obiettivo, quindi, non è “pensare come un umano”, ma **agire in modo razionale**. Abbiamo già osservato come il pensiero umano non coincida necessariamente con il concetto di razionalità e, anzi, quest'ultima risulti spesso più semplice da formalizzare e implementare.
Questo stesso concetto era già presente anche nella parte relativa agli approcci induttivi: si trattava, in fondo, di massimizzare un obiettivo, come ad esempio minimizzare l'errore di predizione.
## La ricerca come massimizzazione dell'obiettivo
Tutti gli approcci che affronteremo a partire da ora possono essere visti sotto questa luce comune: quella della **massimizzazione di un risultato** o del **raggiungimento di un obiettivo**. Questo ci conduce al concetto chiave su cui si fonda questa sezione del corso: **l’agente**.
## Concetto di agente
![[image-1040.png]]
In questa parte del corso ci concentreremo sul concetto di **agente**, che sarà analizzato in dettaglio anche da un punto di vista tecnico.
Una prima definizione generale ci dice che un agente è **un’entità che vive in un ambiente, percepisce segnali da esso e agisce su di esso**. Più precisamente, un agente è composto da:
- **Sensori**: strumenti che gli permettono di ricevere informazioni dall’ambiente.
- **Attuatori**: strumenti che gli permettono di agire sull’ambiente, modificandolo in qualche modo.
Questa è una definizione molto generale, che ci permette di considerare molti esempi anche a livello astratto.
### Esempi di agenti
![[image-1041.png]]
#### Agente umano
Un essere umano può essere considerato un agente secondo questa definizione:
- **Sensori**: i sensi (vista, udito, tatto, ecc.), che permettono di raccogliere informazioni dall’ambiente.
- **Attuatori**: le mani, le gambe, la bocca, che ci permettono di compiere azioni nel mondo (camminare, parlare, interagire fisicamente).
Per esempio, camminando ci muoviamo nell’ambiente; cambiando slide con le mani, modifichiamo lo stato di un sistema.
#### Agente robotico
Nel caso di un robot, i sensori possono essere:
- Telecamere (come occhi),
- Microfoni (come orecchie),
- Altri dispositivi per raccogliere dati dall’ambiente.
Gli attuatori, invece, sono:
- Motori,
- Bracci meccanici,
- Ruote o gambe robotiche.
Questi permettono al robot di compiere movimenti o altre azioni fisiche nell’ambiente.
#### Agente virtuale: il chatbot
Anche un **chatbot** può essere considerato un agente, seppure in senso più astratto. In questo caso:
- **Sensori**: sono i meccanismi che permettono di interpretare il testo in input (es. una frase scritta da un utente).
- **Attuatori**: sono i componenti che generano e restituiscono una risposta, ovvero l’output testuale che modifica lo stato della conversazione.
Nonostante non interagisca fisicamente con il mondo, anche il chatbot riceve informazioni, le elabora e produce un’azione coerente all’interno di un ambiente definito (il contesto conversazionale).
### Definizione operativa di agente
![[image-1042.png]]
Abbiamo introdotto una definizione molto generale di **agente**: un'entità capace di percepire e agire in un ambiente. Le azioni che un agente compie dipendono dalla **sequenza delle percezioni** che ha ricevuto nel tempo. Questa sequenza rappresenta la storia dell’interazione dell’agente con l’ambiente.
Nel progettare un agente automatico, cioè un agente che opera autonomamente, possiamo immaginare un sistema che memorizza tutte le **possibili sequenze di percezioni**. Per ciascuna di queste sequenze, associamo una **specifica azione** da compiere. Questo approccio, in forma tabellare, associa a ogni possibile input sensoriale una decisione ottimale. In tal modo, definiamo completamente il comportamento dell’agente.
#### Esempio: aspirapolvere intelligente
![[image-1043.png]]
Consideriamo un esempio semplice e didattico: un ambiente composto da **due stanze**, A e B. L’agente, in questo caso, è un **aspirapolvere automatico** il cui compito è **pulire entrambe le stanze**.
##### Azioni possibili
- **Pulire** la stanza in cui si trova.
- **Spostarsi a sinistra** (verso A).
- **Spostarsi a destra** (verso B).
Naturalmente, se l’agente si trova nella stanza A e prova a muoversi verso sinistra, rimane fermo. Lo stesso accade in B se prova a spostarsi a destra.
##### Sensori dell'agente
- Un sensore che rileva **in quale stanza si trova** (A o B).
- Un sensore che rileva se la **stanza è sporca o pulita**.
#### Razionalità e strategia
Vogliamo che l’agente sia **razionale**, ovvero che massimizzi la propria performance rispetto a un obiettivo prestabilito.
##### Obiettivo
Pulire **entrambe** le stanze.
Una **strategia semplice** potrebbe essere:
> Se la stanza in cui ti trovi è sporca, **pulisci**. Altrimenti, **spostati** nell’altra stanza.

Questa strategia, data la capacità dell’agente di percepire posizione e stato di pulizia, permette di soddisfare l’obiettivo: entrambe le stanze verranno pulite.
#### Analisi della strategia
![[image-1044.png]]
Supponiamo che l’agente inizi nella **stanza A**, e che **entrambe le stanze siano sporche**.
1. L’agente vede che A è sporca → **pulisce**.
2. Poi A è pulita → si **sposta in B**.
3. B è sporca → **pulisce**.
4. Ora entrambe le stanze sono pulite → l’agente si **sposta di nuovo in A**.
5. A è pulita → si **sposta in B**.
6. B è pulita → si **sposta in A**.
7. ...
Questo ciclo continua all’infinito: l’agente si muove **senza più uno scopo**, ma seguendo comunque la logica della strategia definita.
Dal punto di vista formale, l’agente **è razionale** rispetto all’obiettivo definito (pulire entrambe le stanze), perché tale obiettivo viene raggiunto. Tuttavia, questa razionalità **è limitata**, perché non tiene conto dell’efficienza. In particolare, non penalizza i **movimenti inutili** che, ad esempio, potrebbero esaurire la batteria.
#### Strategia migliore
 Possiamo migliorare la strategia introducendo una logica **basata sulla memoria** delle percezioni passate. L’agente, infatti, ha accesso alla **storia completa delle sue percezioni** e sa di aver già pulito una stanza.
Una strategia più efficiente potrebbe essere:
> Se ti trovi in una stanza **sporca**, **pulisci**.  
> Altrimenti, **spostati solo se l’altra stanza non è ancora stata pulita**.

In questo modo, l’agente evita di tornare in una stanza già pulita, riducendo al minimo i movimenti inutili.
#### Razionalità ed efficienza
Se nel nostro **criterio di valutazione** introduciamo una **penalità per ogni spostamento**, la seconda strategia diventa più razionale della prima. Non solo raggiunge l’obiettivo (ambiente pulito), ma lo fa anche in modo **più efficiente**, evitando sprechi di energia o tempo.
In sintesi:
- La **prima strategia** è razionale rispetto all'obiettivo minimo (pulizia), ma inefficiente.
- La **seconda strategia** è razionale rispetto a un **obiettivo più sofisticato** che include anche l’efficienza operativa.
### Strategie di agenti e tabelle di decisione
La strategia dell'agente, come già illustrato, può essere rappresentata tramite una **tabella decisionale**. Questa tabella associa a ogni possibile **sequenza di percezioni** una **specifica azione** da intraprendere. In pratica, si tratta di una funzione che, data la storia sensoriale dell’agente, restituisce un’azione da eseguire.
Nelle prime righe della tabella possiamo trovare, ad esempio, sequenze molto brevi. Una riga potrebbe descrivere il caso in cui l'agente si trova nella **stanza A** in uno stato specifico: la risposta in quel caso potrebbe essere “spostati a destra”. Un'altra riga potrebbe rappresentare una sequenza leggermente più lunga: ad esempio, percezione iniziale "stanza A sporca" → azione "pulisci".
All’aumentare del tempo e delle interazioni, la tabella si arricchisce di **sequenze di lunghezza crescente**: prima di lunghezza 2, poi 3, e così via. Questo permette all’agente di prendere decisioni anche sulla base di **contesti più articolati**.
#### Limiti dell'approccio tabellare
Sebbene l’idea di costruire una tabella completa possa sembrare efficace in teoria, presenta **limiti pratici molto seri**. Infatti, la **quantità di possibili sequenze** di percezioni che un agente può ricevere è **potenzialmente infinita**, poiché dipende dalla **lunghezza arbitraria delle interazioni** con l’ambiente.
Di conseguenza, una tabella che associa sequenze di percezioni ad azioni sarebbe **enormemente grande** e **del tutto inefficiente** da rappresentare e da utilizzare in un programma reale. Questo rende impraticabile l’implementazione esplicita di tale tabella in un sistema automatico.
#### Dall'esplicitazione alla generalizzazione
Per superare questo limite, l’obiettivo diventa quello di scrivere un **programma per l’agente** che sia una **descrizione compatta** della strategia di azione. Invece di riportare ogni singola riga della tabella, vogliamo **generalizzare** il comportamento dell’agente sotto forma di **regole o funzioni** che determinano le azioni appropriate a partire dalle percezioni.
In questo modo, otteniamo un comportamento equivalente a quello descritto dalla tabella, ma senza doverla costruire esplicitamente.
#### Strategie basate sull'ultima percezione
Nell’esempio dell’aspirapolvere, abbiamo notato che la strategia usata era **molto semplice**: dipendeva **solo dall’ultima percezione**. In particolare:
- Se l'agente percepiva di trovarsi in una stanza **pulita**, si spostava.
- Se percepiva **sporco**, puliva.
Questo tipo di comportamento **non tiene conto della storia** completa delle percezioni. In molte situazioni reali, tuttavia, è importante che un agente possa **considerare tutta la sequenza passata** per decidere la prossima azione. Ad esempio, sapere di aver già pulito una stanza può evitare spostamenti inutili.
#### Memoria e rappresentazione dello stato
Per implementare agenti capaci di **decisioni informate sulla base del passato**, è necessario che essi possiedano **una forma di memoria**. Anche se non conservano l’intera sequenza di percezioni, devono essere in grado di **estrarre le informazioni rilevanti** da essa per guidare il comportamento.
Questo porta alla necessità di scrivere **funzioni o modelli** che rappresentano in modo compatto le decisioni dell'agente. Tali modelli devono essere in grado di **mappare** una sequenza di percezioni, o un riassunto significativo di essa, su un’azione efficace. In altre parole, vogliamo implementare una funzione: $$f:\text{Percezioni passate} \rightarrow \text{Azione}$$
##### Razionalità e performance
![[image-1045.png]]
Abbiamo già definito il concetto di **agente razionale**: un agente è razionale quando **sceglie l’azione giusta** in base alle informazioni disponibili. Ma cosa significa concretamente “fare la cosa giusta”? Dipende dallo **scopo** o **obiettivo** che vogliamo far raggiungere all’agente.
Per valutare la razionalità di un agente, useremo una **funzione di performance**, che misura **quanto bene l'agente si sta comportando** rispetto al suo obiettivo.
Quindi, il concetto di razionalità per noi è strettamente legato a questa misura di performance: $$\text{Razionalità} \propto \text{Performance rispetto l'obiettivo}$$Questa misura ci permette di confrontare diverse strategie, valutare miglioramenti e, più in generale, **progettare agenti che si comportino in modo sempre più efficace** nell’ambiente in cui operano.
#### Conoscenza dell'agente e sue possibili azioni
Nel caso precedente, la **conoscenza** dell’agente era rappresentata dalla **posizione corrente** (ad esempio nella cella A o B) e dallo **stato dell’ambiente** in quella posizione (pulito o sporco). Le **azioni disponibili** per l’agente erano:
- **Spostarsi a sinistra**
- **Spostarsi a destra**
- **Pulire**
La strategia dell’agente si basava sulla **sequenza delle percezioni** ricevute fino a quel momento. Già in precedenza ci eravamo chiesti se tale strategia potesse essere considerata **razionale**. Come discusso, ciò dipende dal **contesto** e, in particolare, da come definiamo la **misura di performance**.
#### Razionalità che dipende dalla misura di performance
Supponiamo di definire una misura di performance che penalizza l’agente per ogni **spostamento effettuato**. In tal caso, la strategia precedentemente analizzata **non sarebbe razionale**, poiché genera spostamenti che potrebbero essere evitati.
Al contrario, se la misura di performance **non include** tale penalizzazione, la stessa strategia potrebbe risultare **perfettamente razionale**.
Un’altra possibile misura potrebbe essere il **numero totale di operazioni di pulizia effettuate**. Se premiamo l’agente ogni volta che pulisce, allora egli sarà incentivato a eseguire il maggior numero possibile di operazioni di pulizia.
Tuttavia, questa metrica presenta **dei limiti**. Per esempio, se l'agente continua a pulire la stessa area ripetutamente, ciò **non migliora realmente le condizioni dell'ambiente**, ma **aumenta artificialmente il punteggio**. Inoltre, potrebbe **comportare più spostamenti** e quindi **peggiorare l’efficienza globale**.
#### Evoluzione del modello: azione di "sporcare"
Immaginiamo ora di **ampliare il set di azioni** disponibili per l’agente. Ad esempio, potremmo supporre che l’agente abbia una **capacità limitata di accumulo dello sporco**. Dopo un certo numero di pulizie, dovrebbe **liberarsene**.
A questo scopo, introduciamo una nuova azione: **“sporcare la cella corrente”**, ovvero l’agente può volontariamente rilasciare lo sporco accumulato.
In questo scenario, se la **misura di performance** continua a premiare le operazioni di pulizia, un agente razionale potrebbe adottare una strategia **paradossale**, del tipo:
> _"Sporca → Pulisci → Sporca → Pulisci..."_

Questa strategia massimizza la metrica, ma chiaramente **non è desiderabile**. È un comportamento simile a quello di chi **provoca un problema solo per poterlo risolvere** e ottenere una ricompensa.
#### Razionalità e definizione corretta della performance
Questo esempio mostra chiaramente che il concetto di **razionalità** dipende **interamente** dalla misura di performance. Formalmente: $$\text{Un agente è razionale se massimizza la misura di performance.}$$Tuttavia, **massimizzare una misura di performance mal definita** può portare a comportamenti **non desiderati** o **controproducenti**. Pertanto, la **scelta della misura di performance** è **cruciale**: essa deve rispecchiare con precisione gli **obiettivi reali** del sistema.
#### Quattro elementi per definire un agente
![[image-1046.png]]
Per descrivere formalmente un agente, possiamo individuare **quattro componenti fondamentali**:
1. **La misura di performance**  
    Definisce il criterio con cui valutiamo il comportamento dell’agente.
2. **L’ambiente**  
    Lo spazio all’interno del quale l’agente opera.
3. **Gli attuatori (effettori)**  
    I meccanismi attraverso cui l’agente **interagisce con l’ambiente**, eseguendo azioni.
4. **I sensori**  
    Gli strumenti tramite i quali l’agente **percepisce lo stato dell’ambiente**.
A questi si aggiunge il **modello interno** dell’agente, che determina **come reagisce** alle percezioni per produrre azioni.
### Esempio: auto a guida autonoma
Consideriamo il caso di un **veicolo a guida autonoma**. In questo scenario, una misura di performance realistica potrebbe includere:
- **La sicurezza del viaggio**: evitare incidenti o situazioni pericolose.
- **La velocità nel raggiungere la destinazione**: senza ritardi eccessivi.    
- **Il rispetto delle regole del traffico**: evitare infrazioni.
- **Il comfort del passeggero**: guida fluida e prevedibile.
- **L’ottimizzazione dei costi**: ad esempio, ridurre i consumi di energia o carburante.
Un agente progettato per questo compito dovrà **bilanciare più obiettivi** contemporaneamente, il che rende particolarmente importante la **definizione ponderata della misura di performance**.
#### Conflitti tra obiettivi nella guida autonoma
Nel contesto della guida autonoma, è importante considerare che **diversi obiettivi possono entrare in conflitto** tra loro. Ad esempio, un’auto potrebbe voler:
- Massimizzare la **velocità** del viaggio.
- Garantire il **comfort** del passeggero.
- Ottimizzare il **profitto** del servizio.
Tuttavia, aumentare troppo la velocità può compromettere il comfort: non è possibile, per esempio, affrontare una curva ad alta velocità senza causare fastidio al passeggero. Inoltre, per massimizzare il profitto, non è detto che l’auto debba sempre scegliere il **percorso più veloce**: potrebbe scegliere invece una strada più lunga ma più economica o più semplice da gestire.
#### Misura di performance composita
In un sistema complesso come la guida autonoma, **la misura di performance non può essere un singolo parametro**, ma piuttosto una **combinazione ponderata di più fattori**:
- Sicurezza del viaggio
- Tempo di percorrenza
- Comfort del passeggero
- Costo operativo
- Rispetto delle regole
Definire una buona misura di performance in questo caso è **non banale** e richiede una **modellazione attenta**, poiché bilanciare tutti questi fattori è difficile. Alcuni esempi che vedremo più avanti nel corso presenteranno misure di performance **più semplici da definire e ottimizzare**, ma nel mondo reale questo tipo di modellazione è complessa.
#### Definizione dell'ambiente: caso guida autonoma
Nel nostro esempio, l’ambiente include **tutti gli elementi esterni** che influenzano il comportamento del veicolo autonomo, come:
- La **strada**
- La **segnaletica**
- Gli **altri veicoli**
- I **pedoni**
- Le **condizioni atmosferiche**
##### Attuatori
Gli attuatori sono tutti i meccanismi tramite cui l’auto **interagisce con l’ambiente**, ad esempio:
- Il **volante**
- L’**acceleratore**
- Il **freno**
- I **fari**
- Gli **indicatori di direzione**
##### Sensori
I sensori sono i dispositivi che consentono all’agente di **percepire l’ambiente**, come:
- **Telecamere** per rilevare ostacoli, corsie e segnaletica
- **Radar e LIDAR** per misurare distanze
- Sensori di **velocità** e **posizione**
- **Microfoni o interfacce vocali** con cui il passeggero può comunicare con il sistema
Questo esempio è interessante anche per ragioni storiche: il libro da cui è tratto indicava che la guida autonoma era ancora lontana dalla realtà. Oggi, invece, **veicoli autonomi esistono e funzionano con un buon grado di affidabilità**.
#### Classificazione dei task enviroment
![[image-1047.png]]
A seconda delle caratteristiche della coppia agente–ambiente, possiamo classificare i cosiddetti **task environment** (ambienti di compito) in base a vari criteri.
##### Osservabilità: totale vs parziale
Un ambiente è detto **completamente osservabile** se l’agente ha accesso, tramite i suoi sensori, a **tutte le informazioni rilevanti** per prendere una decisione. In altre parole, l’agente percepisce tutto ciò che serve per **selezionare correttamente l’azione successiva**.
Formalmente: $$\text{Ambiente totalmente osservabile} \iff \text{tutte le variabili rilevanti per l'azione sono accessibili ai sensori}$$Se anche solo una parte delle informazioni rilevanti non è percepibile, allora l’ambiente è detto **parzialmente osservabile**.
#### Numero di agenti: singolo vs multiagente
Un ambiente può essere:
- **Ad agente singolo**: l’unico agente presente interagisce solo con l’ambiente.
- **Multiagente**: ci sono **più agenti** che condividono lo stesso ambiente e **interagiscono anche tra loro**.
Gli ambienti multiagente sono **più complessi da modellare**, soprattutto quando entrano in gioco le **interazioni strategiche** tra agenti.
#### Competizione e cooperazione
Negli ambienti multiagente possiamo distinguere tra:
- **Ambienti competitivi**: gli obiettivi degli agenti sono **in contrasto**. Il miglioramento della performance di un agente avviene a discapito dell’altro. Un esempio classico sono i giochi a somma zero, come gli **scacchi**, dove la vittoria di un giocatore implica la sconfitta dell’altro.
- **Ambienti cooperativi**: gli agenti condividono **obiettivi comuni**, e quindi **collaborano** per raggiungerli. In questo caso, migliorare la performance di uno contribuisce a migliorare quella dell’altro.
#### Deterministo vs stocasticità
Una delle classificazioni fondamentali di un ambiente riguarda il concetto di **determinismo**. Un ambiente si definisce **deterministico** se, data una certa situazione e una specifica azione da parte dell’agente, il risultato è sempre lo stesso. Cioè, l’ambiente evolve **in modo prevedibile e senza elementi di casualità**.
Al contrario, un ambiente è detto **stocastico** (o **non deterministico**) quando **la stessa azione, eseguita nella stessa situazione**, può produrre **esiti differenti**, a causa di variabili aleatorie presenti nell’ambiente.
#### Episodicità vs sequenzialità
Un’altra distinzione importante riguarda la **struttura temporale delle interazioni** tra agente e ambiente:
- In un **ambiente sequenziale**, le percezioni e le azioni dell’agente si susseguono **a intervalli di tempo regolari**. L’agente osserva l’ambiente, agisce in base a quell’osservazione e riceve poi una nuova percezione in un ciclo continuo.
- In un **ambiente episodico**, invece, **le percezioni e le azioni non seguono un ritmo regolare**. Gli episodi sono indipendenti tra loro, e non necessariamente concatenati in modo causale.
#### Staticità vs dinamicità
Un ambiente può essere:
- **Statico**: non cambia nel tempo a meno che **l’agente** non effettui un’azione. Tutto rimane invariato finché non si interviene.
- **Dinamico**: può evolversi **autonomamente**, anche **senza alcuna azione** da parte dell’agente. Un esempio classico è il **mercato azionario**, in cui i valori cambiano nel tempo indipendentemente dalle scelte del singolo investitore.
#### Discreto vs continuo
Questa distinzione riguarda sia **le azioni** che l’agente può compiere, sia la **struttura dell’ambiente** stesso
- Un ambiente è **discreto** quando:
    - Lo stato dell’ambiente può assumere **un numero finito o numerabile di configurazioni**.
    - Le azioni possibili dell’agente sono **in numero limitato**.    
    Ad esempio, nel caso del robot aspirapolvere con due stanze, l’ambiente è discreto perché:
    - Ci sono solo due posizioni.
    - Ogni posizione può essere pulita o sporca.
    - Le azioni dell’agente sono in numero limitato (es. spostarsi, pulire).
- Un ambiente è **continuo** quando:
    - Gli stati dell’ambiente o le azioni dell’agente **appartengono a un insieme continuo**.
    Ad esempio, nel caso di un taxi autonomo, se vogliamo modellare il volante con **rotazioni di qualsiasi grado** a destra o a sinistra, allora:
    - Lo spazio delle azioni è continuo.
    - Anche le coordinate della posizione del taxi possono variare in modo continuo.
    Tuttavia, è sempre possibile **discretizzare** un ambiente continuo, ad esempio arrotondando le rotazioni a intervalli predefiniti.
#### Ambiente noto vs ambiente ignoto
Questa distinzione riguarda il **livello di conoscenza che l’agente ha del funzionamento dell’ambiente**
- Un ambiente è **noto** se l’agente conosce **le regole** con cui l’ambiente evolve in risposta alle azioni. Sa quindi prevedere con esattezza il risultato delle proprie decisioni.
- Un ambiente è **ignoto** quando l’agente **non conosce** tali regole e deve **apprenderle** attraverso l’interazione, spesso tramite esplorazione o esperienza passata
#### Esempio 1: robot aspirapolvere
Caratteristiche dell’ambiente in questo esempio
- **Osservabilità**: totale. L’agente può percepire completamente lo stato dell’ambiente.
- **Numero di agenti**: singolo.
- **Determinismo**: l’ambiente è deterministico, ogni azione produce un risultato prevedibile.
- **Sequenzialità**: sequenziale. L’agente percepisce e poi agisce in un ciclo regolare.
- **Staticità**: l’ambiente è statico (non cambia da solo).
- **Discrezione**: l’ambiente è discreto.
Tuttavia, se si introducesse un evento casuale, come **la comparsa improvvisa di sporco** in modo autonomo, l’ambiente diventerebbe:
- **Stocastico**: perché la sporcizia appare in modo casuale.
- **Dinamico**: perché l’ambiente cambia senza intervento dell’agente.
#### Esempio 2: gioco degli scacchi
Caratteristiche dell’ambiente:
- **Osservabilità**: totale. Entrambi i giocatori vedono l’intera scacchiera.
- **Numero di agenti**: multiagente (due giocatori).
- **Determinismo**: ogni mossa ha un effetto deterministico e noto.
- **Sequenzialità**: fortemente sequenziale, le mosse si alternano in turni.
- **Discrezione**: lo spazio di stati e mosse è **finito**, seppur molto ampio
#### Esempio 3: gioco del poker
Nel poker, alcune caratteristiche cambiano:
- **Osservabilità**: parziale. Ogni giocatore **non conosce** le carte dell’avversario.
- **Numero di agenti**: multiagente.
- **Stocasticità**: l’elemento della **probabilità** è fondamentale, ad esempio nella distribuzione delle carte o nella stima del comportamento avversario
- **Sequenzialità**: le azioni si svolgono in sequenza.
- **Discrezione**: il numero di azioni e stati è ancora discreto, ma molto vasto.
#### Ambienti multiagente: cooperazione e competizione
In molti scenari reali, come quello del traffico urbano, l'ambiente non coinvolge un solo agente, ma **molteplici agenti** che interagiscono tra loro. Ad esempio, se consideriamo un taxi autonomo che opera in una città, è realistico assumere che **vi siano anche altri taxi o veicoli autonomi**. In questo caso, l’ambiente diventa **multiagente**.
In un contesto multiagente, la relazione tra agenti può essere di tipo
- **Cooperativo**, dove gli agenti collaborano per un obiettivo comune, ad esempio minimizzare il tempo medio di percorrenza per tutti.
- **Competitivo**, dove ogni agente mira **a massimizzare la propria performance personale**, anche a discapito del sistema nel suo complesso.
Nella realtà, spesso prevale il comportamento competitivo: un agente cercherà di migliorare la propria performance, anche se questo comporta un peggioramento per altri.
#### Azioni continue e discretizzazione
Nel caso del taxi autonomo, l’ambiente può essere **modellato in modo continuo**, poiché molte delle sue azioni **non sono naturalmente discrete**. Alcuni esempi includono:
- Ruotare il volante di un certo angolo verso destra o sinistra.
- Accelerare o decelerare aumentando o diminuendo la velocità in modo continuo.
Queste azioni si descrivono meglio con **variabili continue**. Tuttavia, **è sempre possibile discretizzare** un ambiente continuo per fini pratici. Ad esempio, invece di permettere al taxi di girare di **qualsiasi angolo**, si può limitare il set di azioni a un numero finito di scelte: ad esempio, girare solo di 10°, 20°, 30°, e così via.
Questa operazione si chiama **discretizzazione**, e permette di trattare un problema continuo con strumenti discreti, spesso più semplici da gestire computazionalmente.
#### Diagnosi medica come ambiente episodico
Un esempio interessante di **ambiente episodico** si ha nel contesto della **diagnosi medica automatizzata**. In questo caso, l'agente effettua delle diagnosi **ogni volta che riceve nuovi dati**, come i risultati di un esame o di un'analisi.
A differenza degli ambienti sequenziali, in cui le osservazioni avvengono a intervalli regolari, **qui non esiste una cadenza temporale fissa**. L’agente agisce solo **quando riceve nuove informazioni**, e ogni episodio è **indipendente dagli altri**.
Questo tipo di ambiente si adatta bene a scenari dove l'interazione avviene **a richiesta**, e non in modo continuo o sincronizzato nel tempo.
### Classificazione degli ambienti
Finora abbiamo visto diverse dimensioni per classificare un ambiente nel contesto del machine learning:
- **Deterministico vs Stocastico**: riguarda la prevedibilità degli esiti.
- **Episodico vs Sequenziale**: riguarda la struttura temporale delle osservazioni.
- **Statico vs Dinamico**: se l’ambiente cambia o meno in autonomia.
- **Discreto vs Continuo**: riguarda la natura degli stati e delle azioni.
- **Singolo agente vs Multiagente**: quanti agenti interagiscono nell’ambiente.
- **Noto vs Ignoto**: se l’agente conosce o meno le regole di funzionamento dell’ambiente.
#### Verso la progettazione degli agenti
Ora che abbiamo classificato i vari tipi di ambiente, possiamo introdurre alcune **tipologie di agenti**. Vedremo quattro categorie principali, che differiscono per il modo in cui usano le percezioni per decidere le azioni.
#### Agenti basati sulla percezione corrente (simple reflex agents)
![[image-1048.png]]
La prima tipologia che consideriamo è quella degli **agenti reattivi semplici** (_Simple Reflex Agents_). Questi agenti scelgono la loro azione **esclusivamente in base alla percezione attuale**, cioè all’**ultima informazione disponibile** sull’ambiente, ignorando completamente la storia passata delle percezioni.
Un esempio già visto è quello dell’agente aspirapolvere: esso decide se pulire o spostarsi **basandosi solo sullo stato della stanza in cui si trova** al momento, senza considerare le stanze già visitate.
Questi agenti sono:
- **Molto semplici da programmare**, poiché la loro logica decisionale può essere implementata come una **funzione** che associa a ogni percezione un’azione.
- **Limitati**, poiché non tengono conto del contesto globale né della storia delle interazioni.
Formalmente, possiamo definire la funzione agente come: $$f:\text{Perception} \to \text{Action}$$Dove ogni percezione produce un'azione, senza memoria. 
#### Agenti reattivi: semplicità e contesto attuale
In alcuni scenari, gli **agenti semplici basati sulla percezione corrente** (simple reflex agents) possono risultare perfettamente adeguati, anche se la loro **espressività è limitata**. Questi agenti prendono decisioni basandosi esclusivamente **sulla percezione attuale**, ignorando la storia passata.
Un esempio emblematico è quello del **taxi a guida autonoma**. In un contesto dinamico come il traffico cittadino, **non ha senso prendere decisioni basandosi su osservazioni fatte tre minuti prima**, poiché l’ambiente può essere cambiato radicalmente. Se davanti al veicolo appare ora un ostacolo, il sistema deve decidere di frenare **sulla base di questa osservazione attuale**, e non su ciò che era presente in passato. In questi casi, l’utilizzo di agenti reattivi risulta non solo ragionevole, ma anche efficace.
#### Agenti basati su modello (model-based reflex agents)
![[image-1050.png]]
Il secondo tipo di agente è l’**agente basato su modello** (_model-based reflex agent_), che si differenzia dai reattivi semplici per una caratteristica fondamentale: **mantiene una memoria dello stato dell’ambiente**. Questi agenti elaborano la sequenza di percezioni ricevute e aggiornano un **modello interno** dello stato del mondo.
Questo stato interno rappresenta una sorta di **riassunto della storia delle percezioni**, utile per prendere decisioni più informate. A ogni nuova percezione, l’agente aggiorna il proprio modello e **agisce di conseguenza**.
Entrambi i tipi di agenti visti finora (reattivi semplici e basati su modello) possono essere implementati usando **sistemi esperti basati su regole logiche**, come "Se condizione, allora azione"
Ad esempio:
- **Se** davanti c’è un ostacolo, **allora** frena.
- **Se** ti trovi in una cella sporca, **allora** pulisci.
- **Se** la cella attuale è pulita **e** sai che anche l’altra cella è pulita, **allora** non fare nulla.
- **Se** la cella attuale è pulita **ma** non hai informazioni sull’altra, **allora** muoviti nell’altra.
In quest’ultimo caso, l’agente utilizza **conoscenze pregresse** per agire, poiché la frase “sai che l’altra cella è pulita” implica **una memoria delle percezioni precedenti**.
### Agenti basati su obiettivi (Goal-based agents)
![[image-1051.png]]
Il terzo tipo di agente, su cui si concentra la parte principale del corso, è l’**agente basato su obiettivi** (_goal-based agent_). A differenza dei precedenti, **non si basa solo su regole fisse**, ma è guidato da **un obiettivo esplicito** che deve perseguire.
Questo agente valuta le azioni possibili in base a quanto **lo avvicinano al raggiungimento del goal**. L’obiettivo è determinare **quale sequenza di azioni** permette di arrivare allo stato desiderato nel modo più efficiente.
Nei due agenti precedenti, l’obiettivo era **implicito** nelle regole. Ad esempio, una regola come: "Se la cella è pulita e anche l'altra è pulita -> non fare nulla", sottintende che l’obiettivo sia **pulire tutte le celle**, anche se non viene dichiarato esplicitamente.
Negli agenti goal-based, al contrario, **l’obiettivo è chiaramente definito** e costituisce la guida fondamentale per il comportamento dell’agente. Spetta poi al sistema **calcolare le azioni da compiere** per realizzare tale obiettivo.
### Agenti basati sull'utilità (Utility-based agents)
![[image-1052.png]]
Infine, introduciamo una leggera estensione del concetto precedente: l’**agente basato sull’utilità** (_utility-based agent_). La differenza principale rispetto agli agenti basati su obiettivi è che, mentre un goal definisce un **criterio binario** (l’obiettivo è raggiunto o no), l’utilità permette una **valutazione più granulare** dei diversi stati raggiunti.
In altre parole, l’agente non si limita a cercare **un qualsiasi stato accettabile**, ma cerca di raggiungere **il miglior stato possibile** secondo una funzione di utilità, ad esempio: $$U: State \rightarrow \mathbb{R}$$Dove $U(s)$ misura quanto è "buono" lo stato $s$. L'agente sceglierà, tra le opzioni disponibili, quella che massimizza $U(s)$, ottimizzando quindi la **qualità** del risultato, non solo il suo conseguimento.
### Agenti basati sull'utilità
In alcuni casi, è più appropriato **massimizzare una funzione di utilità** piuttosto che semplicemente raggiungere un obiettivo. La funzione di utilità consente di esprimere **diversi gradi di soddisfazione**: ad esempio, potrei essere molto soddisfatto, moderatamente soddisfatto o poco soddisfatto in base al risultato ottenuto. Questo approccio permette una rappresentazione **più graduale e flessibile** del raggiungimento del goal, rispetto a una visione binaria (obiettivo raggiunto sì/no).
Tuttavia, nel nostro corso ci concentreremo principalmente sugli **agenti basati su obiettivi** (_goal-based agents_), salvo diversa indicazione.
#### Assunzioni sull'ambiente
Gli agenti che studieremo agiranno in **ambienti totalmente osservabili**, dove l’agente ha piena conoscenza dello stato corrente del mondo. Inoltre, l’ambiente sarà **deterministico**, cioè le azioni avranno sempre **effetti prevedibili e determinati**. Questo ci permette di escludere la componente di casualità dal modello.
In un primo momento, considereremo **ambienti con un solo agente**. Solo verso la fine del corso introdurremo i **modelli multi-agente**, in particolare quelli **competitivi**, come i giochi a due giocatori in cui gli agenti sono **avversari**.
#### Esempio introduttivo: viaggio in Romania
![[image-1053.png]]
Per introdurre i concetti fondamentali, utilizzeremo un esempio che ci accompagnerà nelle prossime lezioni.
Immaginate di trovarvi **in vacanza in una città della Romania**, di nome _Arad_. Il vostro obiettivo è **raggiungere la città di Bucharest entro domani**, poiché da lì prenderete il volo di ritorno.
Questo esempio illustra un **agente umano** (voi stessi), che ha un **goal esplicito** (arrivare a Bucharest) e che può misurare la propria performance sulla base di diversi criteri:
- la **durata del viaggio**,
- le eventuali **fermate intermedie** desiderate,
- o una combinazione dei due.
L’insieme delle **azioni disponibili** consiste nello **spostarsi da una città all’altra**. Ad esempio, da Arad si possono raggiungere tre città diverse, ma nessuna di queste è Bucharest. In assenza di ulteriori informazioni, l’agente può solo scegliere **casualmente** una delle tre direzioni.
#### Conoscenza migliora il processo decisionale
![[image-1054.png]]
Se però l’agente dispone di una **mappa stradale** della Romania (cioè ha accesso alla struttura dell’ambiente), può **analizzare i percorsi disponibili** e pianificare un tragitto che lo porti al proprio obiettivo.
La mappa può essere rappresentata come un grafo, dove:
- **i nodi** rappresentano le città,
- **gli archi** rappresentano le strade,
- **le etichette sugli archi** indicano la distanza (in chilometri) tra due città.
Questa struttura consente all’agente di **esplorare i percorsi possibili** e **selezionare la sequenza di azioni** (spostamenti) più adatta al raggiungimento dell’obiettivo.
#### Assunzioni formali sull'ambiente
![[image-1055.png]]
In questo esempio, assumiamo che l’ambiente soddisfi le seguenti proprietà:
- **Osservabile**: l’agente conosce sempre in quale città si trova.
- **Discreto**: le azioni disponibili sono in numero finito (ogni città ha un numero limitato di città vicine).
- **Noto**: l’agente ha accesso a una **mappa completa**, che descrive tutte le città e le connessioni esistenti.
- **Deterministico**: ogni azione ha un **esito certo**. Se l’agente sceglie di andare da Arad a Sibiu, finirà **esattamente a Sibiu**.
#### Definizione del problema di ricerca
Con queste ipotesi, possiamo **formalizzare il problema del viaggio verso Bucharest** come un **problema di ricerca**. L’obiettivo è trovare una **sequenza di azioni** (cioè una serie di città da attraversare) che porti l’agente dalla posizione iniziale (**Arad**) allo stato obiettivo (**Bucharest**).
Questo processo consiste in:
1. Definire lo **stato iniziale** $s_{0}$
2. Definire lo **stato obiettivo** $s_{\text{goal}}$
3. Determinare l'insieme di **azioni possibili** in ciascuno stato
4. Calcolare la **sequenza di azioni** $a_{1}, a_{2}, \dots, a_{n}$ tale che: $$s_0 \xrightarrow{a_1} s_1 \xrightarrow{a_2} \dots \xrightarrow{a_n} s_{goal}$$
#### Spazio degli stati
Lo **spazio degli stati** rappresenta tutti i possibili stati in cui l’agente può trovarsi. Ogni **stato** è una rappresentazione dell’insieme delle **osservazioni** che l’agente percepisce dall’ambiente in un dato momento.
- Nell’esempio del viaggio in Romania, lo stato iniziale potrebbe essere: _essere nella città di Arad_.
- Nell’esempio dell’aspirapolvere, lo stato iniziale potrebbe essere: _essere nella cella A e la cella A è sporca_.
Esiste almeno uno **stato goal**, cioè uno stato che soddisfa l’obiettivo dell’agente.
- Nel caso della Romania, lo stato goal è _essere nella città di Bucharest_.
- Nel caso dell’aspirapolvere, è _entrambe le celle sono pulite_.
#### Funzione di transizione
La **funzione di transizione** definisce come un’azione modifica lo stato attuale, portando l’agente in un nuovo stato. In altre parole, data un’azione e uno stato, la funzione di transizione restituisce lo stato successivo.
Formalmente: $$\delta(s, a) = s'$$Dove:
- $s$ è lo stato corrente
- $a$ l'azione eseguita
- $s'$ lo stato risultante
- Nell’esempio dell’aspirapolvere: un’azione “pulisci” nella cella A, se questa è sporca, porterà a uno stato in cui la cella A è pulita.
- Nell’esempio della Romania: un’azione “viaggia verso Sibiu” partendo da Arad, porterà allo stato _essere a Sibiu_.
#### Funzione di goal test
La **funzione di goal test** è una funzione booleana che verifica se uno stato soddisfa l’obiettivo prefissato. $$GoalTest(s) = 
\begin{cases}
\text{true} & \text{se } s \text{ soddisfa il goal} \\
\text{false} & \text{altrimenti}
\end{cases}$$
- Nel caso dell’aspirapolvere, la funzione restituisce `true` se _entrambe le celle sono pulite_.
- Nel caso della Romania, la funzione restituisce `true` se _la città corrente è Bucharest_.
##### Funzione di costo
La **funzione di costo** associa un costo ad ogni transizione da uno stato a un altro tramite un’azione: $$Cost(s, a, s') \in \mathbb{R}^{\geq 0}$$Questa funzione può rappresentare diversi criteri di ottimizzazione, come la distanza, il tempo, o anche preferenze personali.
- Nel problema della Romania, il costo può essere la **distanza in chilometri** tra due città.
- In altri contesti, il costo potrebbe essere personalizzato, ad esempio includendo anche un parametro di **gradimento** per una città più piacevole rispetto a un’altra.
##### Rappresentazione tramite grafo
L’intero problema può essere rappresentato come un **grafo orientato**, dove:
- **I nodi** rappresentano gli **stati** dell’ambiente.
- **Gli archi** rappresentano le **transizioni tra stati**, etichettati con le **azioni** e i **costi associati**.
Se esiste un’azione che porta da uno stato $A$ a uno stato $B$, esiste un arco dal nodo $A$ al nodo $B$.
Un **cammino** in questo grafo rappresenta una **sequenza di azioni** che l’agente può compiere per muoversi nello spazio degli stati.
##### Definizione di soluzione
Una **soluzione** al problema di ricerca è un **cammino** (cioè una sequenza di azioni) che parte dallo **stato iniziale** e termina in **uno stato goal**, ovvero uno stato per cui la funzione di goal test restituisce `true`.
##### Soluzioni ottime
È possibile che esistano **più soluzioni valide**, cioè più cammini che portano a uno stato goal. Tra queste, la **soluzione ottima** è quella con **costo totale minimo**.
Formalmente, se $P$ è una sequenza di azioni che porta dallo stato iniziale $s_{0}$ a uno stato goal $s_{\text{goal}}$, il **costo totale** è: $$Cost(P) = \sum_{i=0}^{n-1} Cost(s_i, a_i, s_{i+1})$$Una soluzione è ottima se: $$Cost(P^*) = \min_{P \in \mathcal{S}} Cost(P)$$Dove $\mathcal S$ è l'insieme di tutte le soluzioni valide.
Nel caso dell’aspirapolvere, due stati distinti possono soddisfare il goal (entrambi con le celle pulite, ma l’aspirapolvere in posizioni diverse). Entrambi sono stati goal, ma il cammino che raggiunge uno di essi con **minor costo** sarà considerato **ottimo**.
## Soluzione nel problema di ricerca
Per concludere, possiamo ricapitolare il concetto fondamentale: nel contesto di un problema di ricerca, **una soluzione corrisponde a un cammino nel grafo degli stati**, che parte da un **nodo iniziale** e conduce a un **nodo goal**, ovvero uno stato che soddisfa il criterio di goal.