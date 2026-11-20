# Interventi elettivi e pianificazione chirurgica
Nel contesto della gestione sanitaria, si possono affrontare interventi chirurgici attraverso vari approcci di pianificazione, alcuni dei quali possono includere metodi stocastici e tecniche di gestione dell'informazione. Tuttavia, il nostro focus è sugli **interventi elettivi**, ossia quegli interventi chirurgici programmabili e pianificati. A differenza delle emergenze, dove l'urgenza determina l'azione immediata, gli interventi elettivi consentono un maggior controllo sulla programmazione finanziaria e delle risorse. Le emergenze, tuttavia, costituiscono un elemento di incertezza che richiede risposte tempestive e flessibili.
## Gestione delle emergenze e ottimizzazione delle risorse
Quando si rende necessario un intervento chirurgico d’urgenza, gli ospedali devono spesso adattarsi rapidamente, specialmente in assenza di risorse dedicate esclusivamente alle emergenze. Una prassi comune è posticipare o spostare un intervento programmato per liberare una sala operatoria. Tale riadattamento può comportare spostamenti logistici, come la disponibilità di una sala alternativa o la rischedulazione dell’intervento programmato. La gestione delle emergenze richiede quindi una pianificazione flessibile, che consenta di affrontare i bisogni urgenti senza compromettere il resto delle operazioni.
## Variabilità della durata degli interventi
Un altro fattore di incertezza è rappresentato dalla durata degli interventi chirurgici. I dati disponibili per la pianificazione si basano su **durate medie** degli interventi, ma è noto che anche per procedure simili, la durata effettiva può variare in funzione del paziente e delle condizioni specifiche. Le informazioni che derivano dai dati raccolti contribuiscono alla comprensione della variabilità di ogni intervento e sono fondamentali per una gestione ottimizzata.
### Analisi dei dati e valutazione delle variabilità
![[Pasted image 20250129151507.png]]
Gli studi del 2015-2017 hanno analizzato istanze di dati relativi alle attività chirurgiche dell'ospedale di Cosenza. Questi dati includono, per ciascuna specialità chirurgica, il **tempo totale assegnato** e la **durata media degli interventi**. Calcolando la media per ogni tipologia di intervento e aggiungendo la **deviazione standard**, è possibile ottenere una misura della variabilità della durata di ogni intervento. Questa metrica è utile per comprendere e anticipare i possibili ritardi o variazioni nella durata degli interventi e ridurre così le liste d'attesa per ciascuna specialità.
### Strutturazione dei dati per la simulazione dei modelli
La raccolta dei dati, come descritta, rappresenta la base per costruire modelli di pianificazione. A partire dai dati storici, è possibile costruire casistiche per simulare problemi di pianificazione e testare le performance del modello. Per costruire queste istanze è fondamentale conoscere la disponibilità dei **blocchi temporali** associati alle sale operatorie. Questi blocchi temporali rappresentano intervalli di tempo dedicati per ogni sala, che possono variare per durata e frequenza.
### Definizione degli scenari e strutturazione dei blocchi temporali
![[Pasted image 20250129152134.png]]
Per la simulazione, sono stati considerati nove scenari differenti, ciascuno caratterizzato da una diversa struttura di blocchi temporali. Un esempio di scenario prevede **10 blocchi temporali**, ognuno della durata di 480 minuti (8 ore), per un totale di 4.800 minuti, coprendo così quasi un'intera giornata. Altri scenari prevedono un numero maggiore di blocchi temporali (15, 20, 25, fino a 40), con durate variabili. La struttura di ciascun blocco temporale permette una programmazione precisa per adattarsi alle esigenze chirurgiche.
### Scenari complessi e sovrapposizione dei blocchi
Negli scenari 7, 8 e 9, è stata introdotta una **variazione aggiuntiva nella struttura dei blocchi temporali**. Ad esempio, nello scenario 7 si prevedono **20 blocchi temporali** divisi in due gruppi da 10 blocchi ciascuno, con durate diverse. Il primo gruppo è composto da blocchi di 240 minuti ciascuno (4 ore), per un totale di 2.400 minuti, mentre il secondo gruppo prevede blocchi da 180 minuti (3 ore), per un totale di 1.400 minuti. Questa differenziazione è utile per gestire la variabilità operativa e ottimizzare l'allocazione del tempo in sala operatoria.
#### Suddivisione dei blocchi temporali negli scenari 8 e 9
Negli scenari 8 e 9, si introducono ulteriori suddivisioni dei **blocchi temporali** per modellare differenti configurazioni di durata e utilizzo. Lo **scenario 8** prevede 30 blocchi temporali suddivisi equamente in due gruppi da 15 blocchi ciascuno, mentre lo **scenario 9** prevede 40 blocchi temporali, divisi in due gruppi da 20. Ogni gruppo presenta una diversa struttura temporale, il che permette di rappresentare una certa variabilità nelle risorse disponibili e nella capacità di risposta dell’ospedale.
#### Assegnazione delle risorse e richiesta ad parte della specialità chirurgiche
![[Pasted image 20250129152553.png]]
A ciascun blocco temporale è associato un determinato utilizzo delle sale operatorie. Dall’altro lato, la **richiesta di risorse** proviene dalle diverse specialità chirurgiche e dai relativi team chirurgici, così come dalle liste d’attesa dei pazienti. Per rappresentare queste esigenze, sono state costruite sei **istanze specifiche**, ognuna con un numero variabile di specialità chirurgiche che simulano la configurazione di diversi reparti o strutture ospedaliere.
Queste istanze rappresentano scenari che vanno da due specialità chirurgiche, fino a un massimo di otto. Per ciascuna specialità viene determinato il **tempo totale disponibile** di utilizzo delle sale operatorie, con riferimento allo specifico scenario di pianificazione. Ad esempio:
- Nell’istanza 1 sono presenti due specialità chirurgiche, identificate genericamente come **S1** e **S2**, con una certa disponibilità temporale complessiva.
- Nell’istanza 2, si aggiunge una terza specialità, **S3**, con il rispettivo tempo disponibile.
- Nell’istanza 8, il numero di specialità arriva a otto, ciascuna con una quota assegnata di tempo di utilizzo delle sale.
#### Struttura dei team chirurgici e liste d'attesa
In ciascuna istanza è definito anche il numero complessivo dei **team chirurgici** all'interno di ogni specialità. La somma dei team rappresenta la capacità operativa dell’ospedale. Anche le **liste d’attesa** sono considerate nella pianificazione, variando da un totale di 136 pazienti fino a un massimo di 1.000. Inoltre, viene introdotta una lista d’attesa specifica, chiamata **L'**, che include pazienti per cui il tempo massimo di attesa è vicino alla scadenza o già scaduto, indicando quindi un’urgenza più elevata.
#### Definizione degli scenari operativi e istanze del modello
Le tabelle costruite forniscono informazioni dettagliate sulle risorse disponibili e sui fabbisogni di ciascuna specialità chirurgica, generando scenari operativi che simulano casi reali nei reparti chirurgici. Combinando la disponibilità dei blocchi temporali con le richieste delle specialità chirurgiche, si creano le istanze specifiche del modello di pianificazione. Questo modello include dati chiave come la struttura dei blocchi temporali, le specialità chirurgiche, i team, le liste d’attesa e le caratteristiche degli interventi.
##### Combinazione degli scenari e istanze di pianificazione
![[Pasted image 20250129152946.png]]
Per esplorare a fondo le capacità di ottimizzazione, vengono combinati i nove scenari di blocchi temporali con le sei istanze delle specialità chirurgiche. Questo genera una serie di configurazioni teoriche, con un massimo di **54 combinazioni possibili** (nove scenari per sei istanze). Tuttavia, per evitare complessità eccessive, solo alcune di queste combinazioni vengono testate, tenendo conto delle risorse disponibili e delle esigenze delle specialità.
##### Complessità del modello di ottimizzazione
La complessità del modello di ottimizzazione dipende dal numero di **variabili decisionali** e **vincoli** inclusi. In questo caso, il numero massimo di vincoli è di 2.432. Nonostante la presenza di variabili binarie (0,1) e vincoli aggiuntivi, questa configurazione non rappresenta una difficoltà insormontabile per un modello combinatorio di ottimizzazione.
#### Lunghezza dei cromosomi e struttura dell'individuo
![[Pasted image 20250129153556.png]]
La colonna relativa alla **lunghezza dei cromosomi** si riferisce all'applicazione di algoritmi genetici. Questi algoritmi utilizzano un vettore di **variabili decisionali** per rappresentare ciascun individuo nella popolazione di soluzioni possibili. Tale vettore è composto dalle variabili decisionali, incluse la variabile di assegnamento $x$, che descrivono le possibili assegnazioni all’interno della popolazione di soluzioni. La lunghezza del cromosoma corrisponde quindi al **numero totale di bit** che caratterizza il vettore decisionale e, in alcuni casi, può arrivare fino a **20.000 componenti**. Tuttavia, questo numero di componenti non rappresenta un carico computazionale eccessivo, rendendo l'elaborazione gestibile.
#### Soglie temporali e disponibili dei dati
Per ogni scenario sperimentale, vengono definite soglie minime e massime di **tempo operativo** entro le quali le specialità chirurgiche possono effettuare interventi. Inoltre, viene specificato il tempo massimo di utilizzo per ogni tipo chirurgico all’interno della specialità di riferimento. Questi parametri completano la disponibilità dei dati richiesti per caratterizzare il modello di pianificazione, e sono affiancati da altre variabili che verranno esaminate successivamente.
#### Configurazione del software e pianificazione settimanale
Nell'implementazione degli algoritmi genetici, è stato utilizzato un software di codifica disponibile in letteratura. La **pianificazione temporale** è impostata su un orizzonte di sette giorni, garantendo una struttura flessibile del calendario settimanale. Tuttavia, la costante riassegnazione dei blocchi temporali settimanali può essere percepita come problematica dagli utenti. Le priorità cliniche sono suddivise su tre livelli (1, 5 e 10), con un coefficiente di costo per l'overtime unificato a **1** per tutte le specialità, e una durata fissa per i turni di overtime di **60 minuti**.
#### Identificazione delle soluzioni ottimali con algoritmi genetici
L'applicazione degli algoritmi genetici consente di ottenere un **insieme di soluzioni ottimali**. Queste soluzioni rappresentano la configurazione ideale rispetto a cinque diverse **funzioni obiettivo** che caratterizzano il modello di pianificazione. La tabella risultante mostra l'insieme delle soluzioni migliori, offrendo al responsabile della pianificazione un ventaglio di opzioni ottimali. La prima istanza di esempio, denominata **1-1**, offre una panoramica della soluzione più semplice e immediata per l’utente.
##### Interpretazione della frontiera di soluzioni
Le dieci soluzioni presentate rappresentano la **frontiera delle soluzioni possibili**, ciascuna delle quali ottimizza in modo integrato le cinque funzioni obiettivo. Modificare una di queste soluzioni implica un compromesso, che può portare al peggioramento di uno o più obiettivi. Quindi, il **decision-maker** ha a disposizione dieci soluzioni alternative, ciascuna con valori distinti per le funzioni obiettivo, permettendogli di scegliere la configurazione che meglio bilancia le esigenze dell'ospedale rispetto alle risorse disponibili.
### Prima funzione obiettivo: numero complessivo di interventi schedulati
![[Pasted image 20250129153718.png]]
La **prima funzione obiettivo** misura il numero totale di interventi chirurgici programmabili in un orizzonte temporale stabilito. Tra le dieci soluzioni ottimali identificate, questo numero oscilla tra **82 e 89** interventi. Per esempio, se il responsabile della pianificazione sceglie la **soluzione 1**, questa consentirà di schedulare 89 interventi, il massimo possibile tra le opzioni disponibili.
### Seconda e terza funzione obiettivo
Le **altre due funzioni obiettivo** considerano il valore dei pazienti schedulati, ponderato in base alla loro priorità clinica. In particolare:
- La **seconda funzione obiettivo** (pazienti schedulati ponderati per priorità) varia tra **383 e 492**.
- La **terza funzione obiettivo** (pazienti della sottolista L1 con priorità elevata) ha valori compresi tra **569 e 684**.
Questi valori forniscono un’indicazione di come ogni soluzione risponde alla necessità di trattare pazienti con esigenze urgenti, rappresentando così un quadro delle priorità cliniche.
### Quarta funzione obiettivo: utilizzo della capacità degli blocchi
La **quarta funzione obiettivo** valuta l’uso efficiente della capacità dei blocchi temporali. Qui, i valori vanno da **1 a 7**, dove un valore inferiore indica un minor spreco di risorse temporali disponibili. Pertanto, la soluzione con valore **1** risulta essere la migliore in termini di utilizzo della capacità, in quanto ottimizza il tempo disponibile nei blocchi.
#### Assenza di overtime nelle soluzioni ottimali
Per quanto riguarda l'**overtime**, nessuna delle dieci soluzioni ottimali considerate prevede un ricorso all’overtime, indicando che tutte le soluzioni riescono a rispettare il tempo assegnato senza estensioni, mantenendo così un profilo di efficienza temporale.
#### Scelta della soluzione in base ai valori delle funzioni obiettivo
Le prime tre funzioni obiettivo sono configurate per essere **massimizzate**, quindi il valore migliore per ciascuna di esse è quello massimo. La quarta funzione obiettivo, invece, è progettata per essere **minimizzata**, rendendo quindi il valore più basso quello preferibile.
Nel caso della **soluzione 1**, questa risulta ottimale per il numero complessivo di interventi schedulati (89 interventi), ma non massimizza pienamente l’uso della capacità temporale disponibile, lasciando alcuni minuti inutilizzati. In alternativa, la **soluzione 7** massimizza la seconda funzione obiettivo (priorità clinica), consentendo di trattare il maggior numero di pazienti con priorità, ma permette di schedulare solo **82 interventi** in totale. Similmente, la **soluzione 6** ottimizza la terza funzione obiettivo ma porta il numero di pazienti complessivi schedulati al valore minimo di 82.
#### Compromessi nella scelta del Decision-Maker
Il **decision-maker** ha a disposizione una sorta di "cruscotto" decisionale con dieci possibili soluzioni, ognuna caratterizzata da diverse performance rispetto alle cinque funzioni obiettivo. La scelta della soluzione ottimale dipende dalle **priorità del reparto ospedaliero** e dalle condizioni operative correnti. Ad esempio, la soluzione con il miglior risultato per la funzione 4 (minimo valore possibile) è la **soluzione 5**.
#### Panoramica completa e tempi di calcolo
![[Pasted image 20250129154339.png]]
La tabella riassuntiva evidenzia i valori minimi e massimi per ciascuna delle cinque funzioni obiettivo, consentendo una visione d’insieme delle prestazioni di ogni soluzione. I tempi di calcolo richiesti per ottenere le soluzioni variano, con un massimo di **150 minuti** (2 ore e mezza). Questo tempo di calcolo è considerato adeguato per un problema di natura tattico-operativa, permettendo di ottenere risultati entro un lasso di tempo sostenibile per la gestione quotidiana del reparto.
#### Quadro sinottico delle soluzioni per il caso specifico "9.5"
![[Pasted image 20250129154825.png]]
La tabella successiva rappresenta un **quadro sinottico** del caso di studio indicato come **9,5**. Questo caso combina lo **scenario di risorse 9**, caratterizzato dalla massima disponibilità e variabilità dei blocchi temporali, con l'**istanza 5**, che presenta il maggior numero di specialità chirurgiche. In questo contesto vengono definite **cinque possibili strutture di scheduling**, ovvero soluzioni che descrivono l’assegnazione dei blocchi temporali alle specialità chirurgiche e il riempimento di questi con gli interventi.
#### Analisi delle soluzioni sulla frontiera di pareto
Le cinque soluzioni, situate sulla **frontiera di Pareto**, offrono differenti configurazioni ottimali per le funzioni obiettivo 1, 2, 3, 4 e 5, visualizzate tramite istogrammi. In particolare, i valori delle **funzioni obiettivo 4 e 5** riflettono la sottoutilizzazione e l’overtime dei blocchi temporali. La soluzione **Schedule 1** emerge come la migliore in termini di sottoutilizzazione, con un valore di **14**, ma richiede l’impiego di **4 blocchi di overtime**. Al contrario, **Schedule 3** non richiede alcun blocco di overtime, risultando quindi ottimale sotto questo aspetto.
##### Valutazione dell'efficacia per le prime tre funzioni obiettivo (F1, F2, F3)
Le funzioni obiettivo F1, F2 e F3 si concentrano sull’**efficacia del sistema**, mirando a massimizzare il numero di interventi chirurgici schedulati. Le cinque soluzioni sulla frontiera di Pareto evidenziano diversi compromessi tra queste funzioni. Ad esempio, **Schedule 1** ha il valore più basso per il numero totale di interventi, ma presenta valori elevati per gli interventi con priorità clinica e per quelli ponderati con il parametro di efficienza (W), dimostrando una maggiore attenzione ai casi di alta priorità.
##### Integrazione contestuale di livelli decisionali
Il modello utilizzato consente una **integrazione contestuale dei livelli decisionali tattico e operativo**. Tradizionalmente, questi livelli sono separati e implementati in modo gerarchico. In questo approccio, invece, il sistema permette di assegnare simultaneamente i blocchi temporali alle specialità chirurgiche e di riempirli con gli interventi programmati. Questo approccio integrato migliora sia l’efficacia complessiva, attraverso la massimizzazione degli interventi, sia l’utilizzo delle risorse disponibili.
##### Considerazioni sull'efficacia e sostenibilità del modello
![[Pasted image 20250129155351.png]]
Il modello di ottimizzazione proposto offre **buoni livelli di efficacia ed efficienza** nelle prestazioni, rappresentando un valido strumento di supporto alle decisioni. Tuttavia, una sfida risiede nella **praticabilità del sistema** in un contesto ospedaliero reale. Integrare questo modello in un sistema informativo ospedaliero potrebbe richiedere una riorganizzazione settimanale dei calendari chirurgici, un aspetto che non sempre è accolto favorevolmente dal personale, poiché impatta sull'organizzazione del lavoro e potrebbe entrare in conflitto con contratti e normative sindacali.
## Descrizione del processo produttivo e tempi di lavorazione
L'azienda specializzata nella produzione di dispositivi per la motricità utilizza **tre linee di montaggio robotizzate**, identificate come **L1**, **L2** e **L3**, per la realizzazione dei suoi modelli. Ogni dispositivo richiede l’uso integrato di queste tre linee per completare il processo produttivo. Nella seguente tabella sono riportati i **tempi di lavorazione** (in minuti) necessari per ogni modello su ciascuna linea, insieme al **profitto unitario** in euro ottenibile da ciascun modello.
Ad esempio, per completare la lavorazione del **modello 1** sulla linea **L1** sono necessari **20 minuti**, mentre il modello 2 richiede **30 minuti** e il modello 3 **62 minuti** sulla stessa linea. La tabella fornisce informazioni analoghe per le altre linee e modelli, includendo anche il profitto derivante dalla vendita di ogni dispositivo.
### Disponibilità delle linee di produzione
Le linee **L1** e **L2** sono operative per un massimo di **8 ore al giorno**, mentre la linea **L3** è disponibile per **5 ore al giorno**. Questa disponibilità rappresenta una **soglia massima**: le risorse possono essere impiegate fino a tale limite, senza necessariamente raggiungerlo.
### Vincoli sulla produzione dei dispositivi
Esistono due vincoli specifici per il numero di dispositivi prodotti:
1. **Dispositivi D3**: Il numero complessivo di dispositivi D3 prodotti non deve superare il **20%** del totale dei dispositivi prodotti (D1, D2 e D3), ossia: $$D_3 \leq 0.2 \times(D_1 + D_2 + D_3)$$
2. **Dispositivi D1**: Il numero di dispositivi D1 deve costituire almeno il **40%** della produzione complessiva, il che implica: $$D_1 \geq 0.4 \times (D_1 + D_2 + D_3)$$
### Primo scenario: massimizzazione del profitto con vendita completa
Il primo scenario prevede che **tutti i dispositivi prodotti vengano venduti**, un’assunzione che implica l’assenza di magazzino, ovvero ogni dispositivo prodotto è immediatamente destinato alla vendita. Questo richiede la formulazione di un **modello di ottimizzazione** che consenta di pianificare la produzione dei dispositivi al fine di **massimizzare il profitto complessivo**.
Per risolvere questo problema, è necessario determinare:
- La **quantità** di ciascun dispositivo da produrre quotidianamente.
- L’allocazione ottimale delle risorse produttive per massimizzare il profitto totale, indicato come funzione obiettivo $Z$, dove $Z$ rappresenta il profitto derivante dalla vendita dei dispositivi prodotti
### Formulazione delle variabili decisionali
Le variabili decisionali rappresentano il numero di dispositivi da produrre e vendere al giorno. Indichiamo le quantità prodotte di ciascun dispositivo come:
- $x_1$: numero di dispositivi D1 prodotti al giorno 
- $x_2$: numero di dispositivi D2 prodotti al giorno 
- $x_3$: numero di dispositivi D3 prodotti al giorno 
Queste variabili sono intere e non negative, ovvero: $$x_1,x_2,x_3 \geq 0, \quad x_1,x_2,x_3 \in \mathbb{Z}$$
### Funzione obiettivo; massimizzazione del profitto
La **funzione obiettivo** è quella di massimizzare il profitto totale $Z$, definito come: $$Z = p_1 x_1 + p_2x_2 + p_3x_3$$Dove: $p_1, p_2$ e $p_3$ sono i profitti unitari rispettivamente per i dispositivi D1, D2, D3. 
### Secondo scenario: produzione con linea unica
Il secondo scenario richiede di modificare il modello in modo che ciascun dispositivo venga prodotto su una **singola linea di montaggio**. In altre parole, ogni dispositivo deve completare il ciclo produttivo su un’unica linea, rendendo la pianificazione della produzione più rigida. Questo implica una nuova ottimizzazione che consideri questa restrizione aggiuntiva, ridefinendo il modo in cui le risorse temporali delle linee vengono allocate per ogni dispositivo.
In entrambi gli scenari, il processo di ottimizzazione si basa sulle **decisioni operative** legate alla produzione dei dispositivi e alla massimizzazione del profitto, garantendo il miglior utilizzo delle risorse e rispettando i vincoli di produzione stabiliti.
#### Dati e funzione obiettivo: profitto per dispositivo venduto
In questo problema, il **profitto** per ogni dispositivo è fornito direttamente e non necessita di calcoli di ricavo o costi aggiuntivi. La relazione tra vendita e profitto è lineare e proporzionale, quindi:
- Ogni dispositivo **D1** venduto genera un profitto di **1000 euro**.
- Ogni dispositivo **D2** genera un profitto di **1500 euro**.
- Ogni dispositivo **D3** genera un profitto di **2200 euro**.
La **funzione obiettivo** è quindi semplice: si tratta di massimizzare il profitto totale derivante dalla produzione e vendita dei dispositivi.
#### Vincoli di disponibilità delle linee di produzione
I **vincoli di disponibilità** riguardano il tempo disponibile sulle tre linee di produzione (L1, L2, e L3). Ogni linea ha un numero massimo di minuti al giorno per lavorare i dispositivi. I vincoli esprimono il tempo totale utilizzato su ciascuna linea per completare la lavorazione, tenendo conto dei tempi specifici richiesti da ciascun dispositivo su ogni linea.
Per esempio, se:
- La linea **L1** ha una disponibilità massima di **480 minuti** al giorno.
- La linea **L2** ha una disponibilità massima di **480 minuti**.
- La linea **L3** è disponibile per **300 minuti**.
I vincoli di tempo totale utilizzato su ogni linea possono essere espressi come segue (considerando $x_1, x_2$ e $x_3$ le quantità di D1, D2, D3 prodotti)
I vincoli per ciascuna linea sono quindi: $$20x_1+30x_2+62x_3 \leq 480 \quad (\text{Linea L1})$$ $$25x_1+35x_2+50x_3 \leq 480 \quad (\text{Linea L2})$$ $$15x_1+20x_2+30x_3 \leq 300 \quad (\text{Linea L3})$$Dove: 
- $x_1, x_2, x_3$ rappresentano il numero di dispositivi D1, D2 e D3 prodotti ogni giorno
#### Vincoli sulla composizione della produzione
Esistono due ulteriori vincoli legati alla **composizione percentuale** dei dispositivi prodotti:
1. **Percentuale massima di D3**: Il numero totale di dispositivi D3 non può superare il **20%** del totale dei dispositivi prodotti. Questo vincolo è espresso come: $$x_3 \leq 0.2 \times (x_1 + x_2+x_3)$$
2. **Percentuale minima di D1**: Il numero totale di dispositivi D1 deve costituire almeno il **40%** della produzione complessiva. Questo vincolo è espresso come: $$x_1 \geq 0.4 \times (x_1 + x_2 + x_3)$$
#### Funzione obiettivo: massimizzazione del profitto
La funzione obiettivo $Z$ rappresenta il profitto totale e viene calcolata in base ai profitti unitari di ciascun dispositivo. L'obiettivo è quindi **massimizzare** $Z$ con: $$Z = 1000x_1 + 1500x_2 + 2200x_3$$
### Secondo scenario: produzione con linee di montaggio indipendenti
Nel secondo scenario, ciascun dispositivo può essere prodotto **esclusivamente su una singola linea**. Questo implica una riformulazione del modello in cui ogni dispositivo viene assegnato a una specifica linea, creando una struttura di produzione più rigida. In questo caso, le variabili decisionali devono essere modificate per rappresentare la produzione per ciascun dispositivo su ogni linea. 
Definiamo quindi le variabili $x_{ij}$, dove: 
- $i$ indica il tipo di dispositivo (1, 2 o 3)
- $j$ indica la linea di produzione (L1, L2 o L3). 
Ad esempio, $x_{11}$ rappresenta la quantità di dispositivo D1 prodotto sulla linea L1. I vincoli di tempo e composizione della produzione devono ora essere riformulati per tenere conto di questa nuova struttura.
## Descrizione del problema di localizzazione degli ospedali
L'obiettivo è determinare in quali delle **sette città** (Latina, Lecce, Matera, Napoli, Potenza, Salerno e Roma) costruire ospedali ortopedici specializzati in modo che ogni città abbia accesso ad almeno un ospedale entro un **raggio di 200 km**. Questo implica che per ciascuna città ci sia un ospedale abbastanza vicino da coprire la sua domanda, ma non è permesso costruire più di un ospedale nella stessa città.
### Identificazione delle aree di copertura per ogni città
Analizziamo le **aree di copertura** per ciascuna città, ossia le città che si trovano entro 200 km di distanza e possono quindi condividere un ospedale:
- **Latina**: copre Latina, Napoli e Roma.
- **Lecce**: copre Lecce e Matera.
- **Napoli**: copre Napoli, Latina, Potenza e Salerno.
- **Potenza**: copre Potenza, Matera e Napoli.
- **Matera**: copre Matera, Napoli e Potenza.
- **Salerno**: copre Salerno, Napoli e Potenza.
- **Roma**: copre Roma e Latina.
### Obiettivo e vincoli del problema
L'obiettivo è formulare un **problema di ottimizzazione** per individuare l'allocazione più efficiente degli ospedali. Questo implica:
1. **Minimizzare il numero di ospedali** costruiti, assicurando al contempo che ogni città abbia accesso a un ospedale entro 200 km.
2. **Vincolo di copertura**: ogni città deve avere almeno un ospedale entro il raggio specificato.
3. **Vincolo di unicità**: in ogni città può essere costruito **al massimo un ospedale**.
### Formulazione delle variabili decisionali
Definiamo una variabile binaria $y_i$ per ciascuna città $i$ (dove $i$ rappresenta le sette città), tale che: $$y_i = \begin {cases*}  1 \quad \text{se si costruisce un ospedale nella città }i,\\ 0 \quad \text{altrimenti} \end{cases*}$$
#### Funzione obiettivo: minimizzazione degli ospedali costruiti
L'obiettivo è minimizzare il numero totale di ospedali costruiti, rappresentato dalla somma delle variabili $y_i$ per tutte le città: $$\min\sum_{i = 1}^7y_i$$
#### Vincoli di copertura
Per ciascuna città, formuliamo un vincolo di copertura che garantisca che ogni città abbia un ospedale entro 200 km. Ad esempio:
- Per **Latina**, essendo coperta da Latina, Napoli e Roma, si avrà: $$y_{latina} + y_{Napoli} + y_{Roma} \geq 1$$
  Questo vincolo assicura che almeno uno tra Latina, Napoli, o Roma abbia un ospedale, garantendo la copertura di Latina. Analogamente, definiamo vincoli per le altre città:
- **Lecce**:
    $$y_{\text{Lecce}} + y_{\text{Matera}} \geq 11$$
- **Napoli**:
    $$y_{Latina}​+y_{Napoli}​+y_{Potenza}​+y_{Salerno}​≥1$$
- **Potenza**:
    $$y_{Napoli}​+y_{Potenza}​+y_{Matera}​≥1$$
- **Matera**:
    $$y_{Napoli}​+y_{Potenza}​+y_{Matera}​≥1$$
- **Salerno**:
    $$y_{Napoli}​+y_{Potenza}​+y_{Salerno}​≥1$$
- **Roma**:
    $$y_{Roma}​+y_{Latina}​≥1$$
#### Condizioni di Efficienza e Efficacia
Il modello è progettato per garantire **efficacia** (ogni città ha accesso a un ospedale entro 200 km) ed **efficienza** (minimizzando il numero totale di ospedali costruiti). Non è necessario avere più di un ospedale nella stessa area di copertura, in quanto **un solo ospedale** è sufficiente a soddisfare il requisito di copertura.
#### Formulazione del problema di localizzazione degli ospedali: obiettivo di efficienza
In questo problema, l'**efficienza** si traduce nel **minimizzare il numero totale di ospedali da costruire**. Questo implica costruire solo il numero minimo di ospedali necessario per garantire la copertura sanitaria entro 200 km per ciascuna città.
#### Interpretazione dei vincoli e condizioni di efficacia
Questi vincoli assicurano che ogni città abbia un ospedale nel suo raggio di 200 km, garantendo **efficacia** nella copertura sanitaria. La presenza di **almeno un ospedale per ciascun gruppo di città** soddisfa la condizione di efficienza: non è necessario avere più di un ospedale in ciascun gruppo di copertura, quindi il modello minimizza il numero di ospedali richiesti.
La soluzione ottimale di questo modello indicherà in quali città costruire gli ospedali per garantire la copertura necessaria con il **minimo numero di strutture**. Ogni città sarà coperta da almeno un ospedale nel raggio stabilito, assicurando una distribuzione efficace e ottimizzata delle risorse sanitarie.
### Descrizione del problema di assegnamento degli informatori ai territori
Una **azienda farmaceutica** deve assegnare un gruppo di informatori a vari territori per massimizzare la **produttività complessiva**. Ogni informatore ha un indice di produttività per ciascun territorio, basato su una valutazione da 1 a 10, che riflette sia le caratteristiche del territorio che l’esperienza professionale dell'informatore.
L’obiettivo è massimizzare il totale della produttività, considerando due condizioni fondamentali:
1. Ogni **informator** può essere assegnato a **un solo territorio**.
2. Ogni **territorio** deve essere servito da **un solo informatore**.
#### Variabili decisionali
Per rappresentare le decisioni di assegnamento, introduciamo una **variabile binaria** $x_{ij}$ dove: 
- $i$ identifica l'informatore
- $j$ identifica il territorio. 
Quindi: $$x_{ij} = \begin {cases*} 1 \quad \text{se l'informatore } i \text{ viene assegnato al territorio }j \\ 0 \quad \text{altrimenti} \end{cases*}$$
#### Funzione obiettivo: massimizzazione della produttività totale
L’obiettivo è massimizzare il **valore complessivo della produttività** derivante dagli assegnamenti degli informatori ai territori. La produttività totale si calcola sommando i prodotti degli indici di produttività per ciascun assegnamento $x_{ij}$ valido. 
Se definiamo $p_{ij}$ come l'indice di produttività dell'informatore $i$ per il territorio $j$, la funzione obiettivo è: $$\max \sum_{i = 1}^m \sum_{j = 1}^n p_{ij}x_{ij}$$Dove $m$ è il numero di informatori e $n$ è il numero di territori. 
#### Vincoli di assegnamento
Per rispettare le condizioni del problema, formuliamo i seguenti vincoli:
1. **Vincolo di assegnamento unico per ogni informatore**: ogni informatore deve essere assegnato a un solo territorio. Per ciascun informatore $i$, abbiamo: $$\sum_{j = 1}^n x_{ij} = 1$$
2. **Vincolo di assegnamento unico per ogni territorio**: ogni territorio deve ricevere un solo informatore. Per ciascun territorio $j$, abbiamo: $$\sum_{i = 1}^m x_{ij} = 1$$
Questi vincoli assicurano che ogni informatore sia assegnato a un solo territorio e ogni territorio sia servito da un solo informatore.
#### Interpretazione del modello di ottimizzazione
Il problema formulato è un classico **problema di assegnamento** in cui l'obiettivo è trovare la combinazione ottimale di assegnamenti informatore-territorio per massimizzare la produttività totale. La soluzione identifica gli assegnamenti con i valori più alti di produttività, massimizzando così il contributo totale.
In questo modello di ottimizzazione, stiamo cercando la configurazione delle variabili $x_{ij}$ che **massimizza la produttività totale** rispettando i vincoli di assegnamento unico per ciascun informatore e ciascun territorio. La soluzione ottimale sarà quella in cui la somma dei valori di produttività $p_{ij}$ per gli assegnamenti validi $x_{ij} = 1$ è massima. 
