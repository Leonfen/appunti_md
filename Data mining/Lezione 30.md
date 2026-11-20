# Acquisizione di immagini mediche: struttura e funzionamento
L’acquisizione di immagini mediche tramite strumenti come PET, risonanza magnetica e TAC prevede una struttura organizzata in set specifici. Questi set sono destinati alla raccolta e alla gestione dei dati acquisiti. Il processo include l’utilizzo di software dedicati per elaborare e ricostruire i file immagine, riferendosi a un sistema unico di coordinate.
La parte interessante di questa infrastruttura è il suo utilizzo pratico, come dimostrato in vari studi e applicazioni cliniche.
## Struttura di un repository per immagini mediche
Un repository di immagini mediche è organizzato in modo da includere una componente di metadati che fornisce informazioni dettagliate per ogni acquisizione. Nel sistema DICOM, ad esempio, ogni "slice" (o immagine) contiene:
- Informazioni sul paziente, come dosaggi utilizzati o dettagli sull'uso del mezzo di contrasto.
- Specifiche sull’apparecchiatura utilizzata, che potrebbe essere di marchi come General Electric, Siemens o Philips.
- Dati relativi alla struttura sanitaria che gestisce l’acquisizione.
Inoltre, ogni immagine RAW (non elaborata) include una rappresentazione dettagliata in termini di pixel, accompagnata dalle informazioni descrittive.
## Importanza del formato DICOM
Il formato DICOM (Digital Imaging and Communications in Medicine) è cruciale per gestire sia le immagini sia le informazioni correlate. Ogni file DICOM rappresenta:
- Le caratteristiche fisiche delle immagini, come le dimensioni e la risoluzione.
- Informazioni necessarie per ricondurre l’immagine al singolo paziente, garantendo la tracciabilità.
Questa struttura rende possibile un processo di anonimizzazione, essenziale per rispettare la privacy e le normative medico-legali. Ad esempio, in collaborazione con il centro San Raffaele, le informazioni personali sono rimosse o rese anonime prima di ulteriori analisi.
### AI generativa e implicazioni di immagini mediche
Durante un recente intervento, il collega Paolo Soda ha esplorato l’utilizzo dell’intelligenza artificiale generativa applicata alle immagini mediche. Questo approccio permette di correlare la complessità delle immagini DICOM con quella dei metodi di generazione delle immagini AI.
Tuttavia, l'uso di AI generativa comporta rischi significativi. Ad esempio, è teoricamente possibile iniettare lesioni artificiali o neoplasie false in un sistema di memorizzazione di immagini. Tali alterazioni potrebbero portare a diagnosi errate, con conseguenze devastanti sia per i pazienti sia per i professionisti sanitari. Questo fenomeno sottolinea l'importanza di una gestione accurata e sicura delle immagini mediche.
### Controllo delle immagini mediche: sfide e meccanismi di accesso
Oggi il controllo delle immagini mediche richiede un sistema strutturato e selettivo. Non è possibile sottoporsi a risonanze magnetiche o TAC con la stessa semplicità di fare una foto istantanea. Esistono meccanismi di controllo che limitano l’accesso, data la complessità e i costi delle procedure.
Un sistema di intelligenza artificiale potrebbe migliorare significativamente la gestione di tali dati, integrandosi con i meccanismi di archiviazione PACS (Picture Archiving and Communication System). Questo comporta non solo la rappresentazione tecnologica, ma anche un’efficace gestione dei dati, con enfasi sulla sicurezza e sull'affidabilità delle informazioni fornite.
### Struttura del formato DICOM e acquisizione dei dati
Il formato DICOM è fondamentale per gestire le informazioni generate dai dispositivi medici e dai pazienti. Il processo di acquisizione include:
1. **Raccolta dei dati**: I dispositivi acquisiscono immagini (slice) e le associano a dati descrittivi.
2. **Strutturazione dei dati**: Ogni immagine è correlata a una descrizione dettagliata e a un identificatore unico.
3. **Memorizzazione**: I dati sono organizzati in directory specifiche, strutturate come tabelle relazionali, dove ogni riga collega il paziente ai suoi dati e alle immagini.
#### Meccanismi di memorizzazione dei dati
Il sistema di archiviazione dei dati è organizzato su tre livelli principali:
1. **Sistema informativo**: Permette di accedere ai dati del paziente tramite un’interfaccia web con login e password. L'accesso può essere limitato ai pazienti di un reparto, un ospedale o una rete sanitaria specifica, come nel caso del San Raffaele tramite una Virtual Private Network (VPN).
2. **File system**: Consente la memorizzazione fisica dei file in modo efficiente, grazie a un meccanismo di indicizzazione che collega identificativi univoci (ad esempio, nome del paziente o data di nascita) alla posizione fisica dei dati.
3. **DICOM Viewer**: È il software necessario per visualizzare le immagini. Una volta che i file sono archiviati nel sistema PACS, vengono trasferiti in pacchetti per essere letti dal viewer.
#### Indicizzazione e localizzazione dei file
Il sistema di indicizzazione funziona in modo simile a una "file allocation table". Ogni elemento (ad esempio, un’indagine eseguita in una data specifica) è associato a un identificativo unico, come un nome o una data. Questo identificativo guida l'accesso al contenitore che ospita le directory DICOM.
All'interno del contenitore, i file sono organizzati per paziente, esame e data. Una volta identificata la posizione fisica, i file possono essere letti e analizzati tramite il DICOM Viewer.
#### Flusso di dati nel sistema PACS
Il sistema PACS memorizza i dati acquisiti e li trasferisce in pacchetti per essere utilizzati dai software di visualizzazione. Questo processo garantisce che le informazioni siano facilmente accessibili, sicure e ben organizzate, migliorando l'efficienza nella gestione e nell'analisi dei dati medici.
#### Trasferimento dei dati e visualizzazione delle immagini
Quando le immagini mediche devono essere trasferite, ad esempio al primario di neuroradiologia che le ha richieste, il sistema PACS garantisce che queste vengano pacchettizzate e inviate in maniera sicura. Questo processo è analogo a quando si acquista un prodotto online: il sistema identifica il richiedente, lo autentica e invia i dati.
Una volta ricevute, le immagini devono essere visualizzate tramite un software specifico, un DICOM Viewer. Questo strumento interpreta le directory DICOM leggendo per primo i metadati, che forniscono informazioni descrittive essenziali come identificatori e caratteristiche tecniche.
#### Gestione dei dati nelle immagini mediche
Le immagini mediche, ad esempio una TAC, possono occupare una grande quantità di memoria (anche centinaia di gigabyte). Per gestire questi volumi, i dati vengono pacchettizzati in segmenti compatibili con la capacità del sistema, come la RAM disponibile. Ad esempio, se il sistema dispone di 32 MB di RAM, i 300 MB di dati di una TAC vengono suddivisi in blocchi processabili.
Questo approccio richiede che i dati siano memorizzati e indicizzati in modo sequenziale, per consentire una lettura efficiente. Il sistema PACS si occupa di questa gestione, supportando anche modalità di memorizzazione ridondante per garantire la sicurezza e la disponibilità dei dati.
##### Ottimizzazione del sistema PACS
Uno degli aspetti più interessanti del sistema PACS è la sua capacità di ottimizzare la gestione e il trasferimento delle immagini senza perdita di qualità. Questo è fondamentale per garantire che i medici abbiano accesso a immagini affidabili e identiche a quelle che otterrebbero leggendo i dati direttamente da un supporto fisico, come un DVD.
Grazie a queste caratteristiche, i medici possono fornire referti accurati e legalmente affidabili, anche a distanza. Questo ha portato allo sviluppo di tecnologie di teleradiologia, che consentono di collegare diverse strutture sanitarie attraverso reti private, migliorando l’efficienza e la tempestività delle decisioni cliniche.
#### Applicazioni della Teleradiologia
La teleradiologia è particolarmente utile in contesti dove la distribuzione delle risorse sanitarie è disomogenea. Ad esempio, in una provincia con ospedali dotati di apparecchiature diagnostiche ma privi di specialisti, come neurochirurghi, la connessione a una rete RIS-PACS consente agli esperti di fornire consulenze e referti in tempo reale.
Un caso emblematico riguarda la gestione di pazienti politraumatizzati con danni alla colonna vertebrale, dove il neurochirurgo ha l’obbligo di intervenire entro 24 ore. Progetti come "Stroke Multistorm", sviluppati in collaborazione tra centri neurologici di Cosenza e Catanzaro, dimostrano l’efficacia della teleradiologia nel garantire decisioni rapide e interventi tempestivi.
#### Gestione rapida del paziente e interventi in emergenza
Nel caso di emergenze neurologiche, come un ictus ischemico, è fondamentale prendere decisioni rapide. Il paziente deve essere trasferito immediatamente in un centro specializzato, come uno stroke center, dotato di un sistema di neuroradiologia interventistica locale. Se il trasferimento al centro avviene oltre le 4 ore, il rischio di danni irreversibili al tessuto cerebrale aumenta.
Interventi neuroradiologici, come quelli eseguiti tramite accesso femorale o radiale, sono cruciali per rimuovere l’occlusione che impedisce la corretta ossigenazione di un emisfero cerebrale. Se non si interviene in tempo, l'ischemia può evolvere in necrosi irreversibile.
#### Organizzazione e funzionamento del sistema PACS
Il sistema PACS (Picture Archiving and Communication System) è organizzato per garantire una gestione efficace delle immagini mediche. Le informazioni sono archiviate in modo strutturato e associate a dati alfanumerici relativi al paziente. Questo include dati clinici, storici e amministrativi, utili anche per scopi di rimborso sanitario.
La memorizzazione delle immagini radiologiche è suddivisa in livelli:
1. **Memorizzazione immediata**: Riservata ai pazienti trattati di recente, per garantire un accesso rapido.
2. **Memorizzazione di secondo livello**: Utilizzata per il follow-up e per i pazienti meno recenti, con tempi di risposta leggermente più lunghi ma comunque efficienti.
Un esempio pratico è rappresentato dalla possibilità di cercare un paziente per nome e visualizzare le immagini associate con un ritardo minimo.
#### Standardizzazione e visualizzazione dei dati
Un aspetto fondamentale del PACS è la standardizzazione dei formati per garantire l’interoperabilità tra diversi sistemi, come GE, Siemens e Philips. In passato, la mancanza di uno standard uniforme rendeva difficile leggere i dati trasferiti da un sistema all’altro.
Nel 2010, si è iniziato a masterizzare direttamente i CD contenenti i risultati di angiografie, fornendoli al paziente al momento della dimissione. Questo ha permesso ai pazienti di consultare altri specialisti senza dover attendere l’accesso alla cartella clinica centralizzata.
##### Progetti di telemedicina e innovazioni tecnologiche
I primi progetti di telemedicina, avviati nel 2009-2010, avevano l’obiettivo di associare i dati raccolti nei pronto soccorso a sistemi di archiviazione centralizzata. Questi progetti hanno migliorato l’accesso alle informazioni in emergenza, garantendo supporto diagnostico a distanza.
Tuttavia, una delle sfide principali è stata la carenza di tecnici di radiologia, una figura professionale cruciale per il funzionamento del sistema. Il numero limitato di corsi di laurea e posti disponibili, come nel caso dell’Università di Catanzaro, ha contribuito alla scarsità di tecnici qualificati.
# Esercizi di monitoraggio dei dati
Un esercizio tipico consiste nel fornire uno scenario pratico in cui è necessario monitorare i dati. Il processo può essere suddiviso in più fasi:
1. **Caricamento dei dati**: Immaginiamo diverse unità che inseriscono dati in un sistema. Durante questa operazione, è utile implementare una **rappresentazione grafica in tempo reale** per migliorare la leggibilità delle informazioni.
2. **Analisi dei dati**: Una volta caricati, si possono applicare tecniche statistiche per analizzare i dati. Ad esempio:
    - Calcolare la frequenza media dei battiti cardiaci notturni utilizzando i dati precedenti.
    - Identificare valori "alti" o "bassi" attraverso un modello di classificazione.
Per esempio, se in una tabella mancano i valori relativi ai battiti notturni, un sistema può essere allenato per predire tali valori, basandosi su altri dati disponibili.
## Statistiche applicabili
Le analisi sui dati possono essere di due tipi principali:
1. **Statistica descrittiva**: Fornire un quadro generale del dataset, identificando medie, mediane o variazioni.
2. **Statistica inferenziale**: Fare inferenze sui dati, per esempio prevedendo valori futuri o associando comportamenti.
Ad esempio, è possibile implementare un sistema di classificazione che identifichi se un valore (ad esempio i battiti cardiaci) è alto o basso. Questo approccio, però, può essere ulteriormente raffinato attraverso modelli predittivi o inferenziali.
### Scrittura di pseudocodice per il monitoraggio
La definizione di **pseudocodice** è fondamentale per descrivere i passi operativi da eseguire. Si tratta di una rappresentazione testuale o grafica dei processi, che può essere anche uno schema a blocchi. L’obiettivo è rendere chiaro il flusso delle operazioni, senza entrare nei dettagli tecnici del codice.
Un esempio di pseudocodice potrebbe includere i seguenti passi:
1. **Modulo di acquisizione dati**: Caricamento delle informazioni da sorgenti diverse.
2. **Verifica dei dati**: Controllo di qualità e gestione degli errori.
3. **Visualizzazione grafica**: Creazione di grafici per monitorare in tempo reale i valori inseriti.
4. **Analisi statistica**: Calcolo delle metriche rilevanti e inferenze sui dati.
L’importante è dimostrare di aver compreso il valore dell’organizzazione e del monitoraggio dei dati.
### Collaborazione per studi clinici
Durante un incontro a Catanzaro, è emersa una discussione con un collega di chirurgia vascolare riguardo a un’idea legata al monitoraggio dei dati e agli studi clinici. L’obiettivo principale è definire un approccio collaborativo, in particolare con l'Università Federico II, per affrontare una patologia specifica. Una studentessa del quarto anno è interessata a sviluppare una tesi su questo argomento, ma al momento non sono ancora chiari i confini tra il contributo ingegneristico e quello medico.
#### Raccolta e gestione dei dati
Per avviare il progetto, il primo passo consiste nel creare una cartella condivisa in cui archiviare i dati necessari. Il contenuto iniziale include un file Excel con le informazioni dei pazienti. È importante precisare che non è rilevante acquisire l'identità dei pazienti (ad esempio ID o età), bensì i dati clinici utili alla ricerca, come:
- Pressione arteriosa.
- Parametri relativi a patologie cardiache.
- Monitoraggio per pazienti sottoposti a trattamenti chemioterapici.
#### Procedura per gestione dei parametri
Quando si definiscono procedure per l’analisi dei dati, è fondamentale focalizzarsi su parametri specifici. Ad esempio, si possono impostare condizioni come:
- **Se il valore di un parametro supera una determinata soglia**, generare un avviso.
- **Se il valore inserito è superiore alla media degli ultimi 10 dati**, correggere automaticamente la terapia o segnalarlo.
Questo tipo di monitoraggio assicura che i dati in ingresso siano compatibili con i requisiti previsti, minimizzando errori. Per esempio:
- Se il valore è nullo o incoerente, bloccare l’inserimento.
- Se mancano parametri richiesti, segnalare l’errore e impedirne la registrazione.
#### Monitoraggio e analisi dei dati
Il monitoraggio si svolge in diverse fasi operative, spesso supportate da strumenti come fogli Excel. Una volta caricati i dati, è possibile:
1. **Effettuare analisi dirette** per controllare la validità dei dati.
2. **Creare rappresentazioni grafiche** che mostrino i dati in tempo reale.
3. **Applicare modelli statistici** per identificare anomalie o tendenze.
Per esempio, i dati possono essere analizzati tramite software come R o SPM, a seconda del tipo di statistica che si desidera applicare. Questi strumenti sono utili per generare report clinici che confluiscono nella tesi finale.
##### Applicazioni di intelligenza artificiale
Un aspetto interessante del progetto è l’utilizzo di reti neurali per allenare modelli predittivi. Questo richiede:
- **Dati sufficienti** per garantire un allenamento efficace.
- Una rete configurata per attività ripetitive che migliorino la capacità predittiva.
Ad esempio, si possono impostare modelli per identificare anomalie nei parametri cardiaci o per suggerire modifiche alla terapia in base ai dati storici.
### Esercizio: procedura di clustering
Un esercizio pratico può consistere nella creazione di un sistema di clustering applicato ai dati dei pazienti. Ad esempio:
- Identificare gruppi di pazienti con caratteristiche cliniche simili.
- Analizzare i dati offline per prevedere la necessità di ulteriori interventi clinici.
Questa attività, anche se semplificata per la tesi triennale, dimostra la comprensione delle tecniche avanzate di analisi dati e la loro applicazione in contesti reali.
### Strutturazione del dataset
#### Creazione della tabella
Per iniziare, è necessario definire la struttura della tabella. Questa deve includere i seguenti elementi chiave:
- **Informazioni cliniche** rilevanti per i pazienti nefrologici.
- **Gruppo di trattamento**: un gruppo riceve il farmaco attivo, l’altro un placebo.
- **Monitoraggio in cieco**: i pazienti e i ricercatori non conoscono il trattamento somministrato, ma le informazioni devono essere registrate da qualche parte per analisi future.
#### Esempio di campi nella tabella
- Parametri clinici principali (pressione arteriosa, creatinina, ecc.).
- Informazioni demografiche (età, sesso, ecc.).
- Tipo di trattamento (farmaco o placebo).
- Risultati del monitoraggio a intervalli regolari.
### Analisi dei dati raccolti
#### Prima fase: presentazione statistica
Una volta raccolti i dati, è possibile eseguire una prima analisi statistica. Questa fase prevede
1. **Visualizzazione dei dati**:
    - Creazione di istogrammi.
    - Tracciamento di grafici temporali per evidenziare l’andamento dei parametri clinici.
2. **Analisi descrittiva**:
    - Calcolo della media, varianza e deviazione standard per ogni gruppo.
3. **Confronto tra gruppi**:
    - Valutazione delle differenze tra il gruppo trattato con il farmaco e quello trattato con placebo.
#### Seconda fase: estrazioni di informazioni
Con i dati disponibili, è possibile esplorare relazioni nascoste tramite tecniche avanzate, come:
- **Clustering**:
    - Raggruppamento di pazienti in base a caratteristiche comuni, come età o risposta al trattamento.
    - Identificazione di sottogruppi con risultati clinici specifici.
- **Association Rules** (esempio: "Pazienti con caratteristiche X tendono a rispondere meglio al trattamento Y").
Un caso esemplare potrebbe essere quello dei pazienti con determinate condizioni (ad esempio, età avanzata) che rispondono in modo diverso al trattamento rispetto ad altri sottogruppi.
#### Caso studio: clinica sant'Anna
Un altro esempio riguarda i dati forniti dal primario della clinica Sant’Anna, che ha ipotizzato una relazione tra il tempo di utilizzo della cannula per l’alimentazione e i tempi di recupero dei pazienti in stato neurovegetativo.
##### Obiettivo dello studio
- **Monitoraggio dei pazienti** sottoposti a diversi metodi di alimentazione (cannula, endovenosa, ecc.).
- **Valutazione dei tempi di recupero** dopo la rimozione della cannula.
##### Analisi proposta
- Creazione di grafici temporali per confrontare i tempi di recupero nei pazienti con diversi tipi di alimentazione.
- Utilizzo di tecniche statistiche per individuare correlazioni significative.
- Applicazione di modelli predittivi per anticipare i tempi di recupero in base ai parametri iniziali.
#### Approccio tecnica e strategico
##### Ruolo del medico e del tecnico
Il progetto richiede l’adozione di due prospettive complementari:
1. **Prospettiva medica**:
    - Identificazione dei parametri clinici rilevanti.
    - Giustificazione delle scelte basate sull’esperienza clinica.
2. **Prospettiva tecnica**:
    - Elaborazione di strategie per analizzare i dati raccolti.
    - Sviluppo di rappresentazioni grafiche e modelli statistici per interpretare i risultati.
##### Strategia tecnologica
- **Clustering avanzato** per identificare gruppi omogenei di pazienti.
- **Monitoraggio automatico dei dati** con regole semplici, ad esempio:
    - Generare un alert se un parametro supera una soglia.
    - Identificare trend anomali rispetto alla media degli ultimi dieci valori.
### Costruzione della tabella dei dati
#### Identificazione dei campi
La costruzione del dataset inizia con l'identificazione delle informazioni cliniche rilevanti. Tra i campi suggeriti:
- **Numero di pazienti.**
- **Informazioni anagrafiche** (sesso, età, provenienza).
- **Tipologia di alimentazione** (ad esempio, sondino gastrico, alimentazione parenterale).
- **Condizione di ingresso e di uscita** (ad esempio, con o senza cannula).
- **Eventuali interventi** (es. menoplastica, tracheotomia).
- **Data di ricovero e dimissione.**
Una volta definiti i campi, i dati possono essere organizzati per rappresentare lo scenario clinico in modo coerente.
#### Approccio strategico
È importante partire con un **quadro descrittivo** prima di compilare la tabella. Questo significa:
1. Descrivere l’intuizione alla base dello studio.
2. Definire quali dati sono rilevanti per analizzare l’ipotesi.
3. Costruire la tabella solo dopo aver chiarito il contesto.
Ad esempio, se si vuole studiare la relazione tra la tipologia di alimentazione (in ingresso e uscita) e i tempi di dimissione, bisogna prima descrivere questa ipotesi e successivamente progettare il dataset per raccogliere i dati necessari.
#### Analisi del Dataset
##### Visualizzazioni e analisi descrittive
Una volta completata la tabella, la prima fase di analisi può includere:
1. **Visualizzazioni grafiche**:
    - Diagrammi per rappresentare la distribuzione dei tempi di dimissione.
    - Istogrammi per confrontare la tipologia di alimentazione tra gruppi di pazienti.
2. **Statistica descrittiva**:
    - Calcolo di medie, varianze e deviazioni standard.
    - Identificazione di pattern evidenti nei dati.
#### Identificazione di regole associative
Un passo successivo consiste nell'applicare tecniche per individuare **regole associative**. Ad esempio:
- Esaminare se i pazienti con cannula in ingresso tendono a mantenere lo stesso tipo di alimentazione anche in uscita.
- Valutare la relazione tra la provenienza del paziente e la tipologia di trattamento ricevuto.
Queste associazioni possono essere utili per formulare ipotesi cliniche o tecniche.
#### Predizione e tecniche avanzate
##### Predizione degli andamenti
Si può prevedere l'andamento di indicatori chiave (ad esempio, tempi di dimissione, variazioni cliniche) per il secondo anno di monitoraggio. L'obiettivo è identificare trend significativi o valori anomali.
##### Tecniche utilizzate
L’approccio prevede l’uso di:
1. **Clustering**:
    - Raggruppare pazienti con caratteristiche comuni.
    - Esplorare correlazioni tra indicatori clinici.
2. **Modelli predittivi**:
    - Stimare l’evoluzione di parametri clinici in base ai dati raccolti.
3. **Tecniche statistiche**:
    - Identificare variazioni significative nei dati.
    - Determinare i principali fattori che influenzano le dimissioni o i risultati clinici.
#### Proposta di pseudocodice
Il **pseudocodice** per l’analisi del dataset può essere organizzato come segue:
1. **Input**: Tabella contenente i dati raccolti.
2. **Elaborazione**:
    - Creazione di grafici per analisi visive.
    - Calcolo di indicatori statistici (media, varianza, ecc.).
    - Applicazione di algoritmi di clustering per individuare pattern nascosti.
3. **Output**:
    - Report contenente grafici e risultati delle analisi.
    - Eventuali regole associative o modelli predittivi.
### Principi di tecniche di data mining
Quando utilizzi una tecnica di data mining, è fondamentale capire e spiegare il **principio alla base**, senza necessariamente fornire i dettagli dell’algoritmo. Ad esempio:
- **Clustering**: il principio consiste nell’identificare gruppi omogenei all’interno dei dati, raggruppando gli elementi in base a caratteristiche comuni.
- **Regole associative**: il principio è individuare relazioni significative tra variabili nei dati, come associazioni che emergono in base alla co-occorrenza di determinati valori.
#### Applicazione contestualizzata
Quando applichi una tecnica, è importante dimostrare che:
1. **Conosci il principio** alla base della tecnica.
2. **Sai come scriverlo** e rappresentarlo.
3. **Hai applicato il metodo** correttamente nel contesto del tuo dataset.
Ad esempio, puoi definire una regola associativa contestualizzata, come: _"Se un paziente utilizza un farmaco X, allora è probabile che necessiti di un determinato intervento chirurgico Y entro un periodo di 5 anni."_ Questo richiede di:
- Scrivere la regola basandosi sui dati.
- Correggere la struttura della tabella per includere i campi necessari alla regola.
## Studio di analisi: struttura dei dati e tecniche
### Richiesta generale
Un esercizio tipico può prevedere:
1. **Definire la struttura del dataset**, elencando i dati rilevanti per l’analisi.
2. **Eseguire almeno tre operazioni statistiche**, come media, varianza, o correlazione.
3. **Applicare almeno due tecniche di data mining**, spiegandone la funzionalità e il contesto d’uso.
4. **Riportare un esempio** di analisi e interpretazione dei risultati.
### Esempio applicativo: studio su pazienti
Uno scenario pratico può coinvolgere uno studio su un campione di **1000 pazienti sottoposti ad angioplastica**. Lo studio richiede di:
- Monitorare parametri come **colesterolo LDL, HDL e trigliceridi**.
- Tenere traccia di pazienti che necessitano di un **secondo intervento angioplastico** entro 10 anni.
### Costruzione del dataset e studio prospettico
#### Definizione del dataset
Per condurre l’analisi, è necessario:
1. Costruire una tabella che includa:
    - **Informazioni di base**: ID paziente, età, sesso.
    - **Parametri clinici**: LDL, HDL, trigliceridi.
    - **Interventi**: presenza o assenza di un secondo intervento.
2. Suddividere il dataset in **training set** e **test set**:
    - Il **training set** serve per addestrare il modello e deve includere sia pazienti con un secondo intervento che senza.
    - Il **test set** è utilizzato per validare il modello.
#### Selezione del training e test set
La selezione deve essere eseguita in modo **randomico**, garantendo una distribuzione equilibrata di pazienti. È importante includere sia casi positivi che negativi per evitare bias nei risultati.
#### Analisi dei dati e predizione
##### Classificazione
La classificazione permette di determinare, per un nuovo paziente, la probabilità di necessitare di un secondo intervento. Il processo comprende:
1. Addestrare il modello sul training set.
2. Eseguire una **predizione** sul paziente milleunesimo (un nuovo dato).
3. Confrontare i risultati predetti con i dati reali per calcolare la **accuracy**.
##### Valutazione delle prestazioni
Per misurare le prestazioni del modello, si calcolano metriche come:
- **True Positive** (casi correttamente predetti come positivi).
- **True Negative** (casi correttamente predetti come negativi).
- **Confusion Matrix**: una matrice che rappresenta tutte le possibili combinazioni di predizioni corrette e errate.
#### Estensione alle tecniche di analisi
##### Predizione e analisi statistica
Le tecniche applicabili includono:
- **Operazioni statistiche**:
    - Calcolo della media dei valori LDL.
    - Analisi della varianza per identificare gruppi di pazienti omogenei.
- **Modelli predittivi**:
    - Prevedere la probabilità di un secondo intervento basandosi su parametri clinici.
##### Regole associative
Ad esempio, una regola potrebbe essere: _"Pazienti con LDL > 130 mg/dL hanno una probabilità maggiore di subire un secondo intervento entro 5 anni."_
#### Miglioramento dei modelli di predizione: aggiunta di nuove variabili
Un’analisi efficace dei dati richiede un processo iterativo di aggiunta e valutazione delle variabili nel dataset. Ad esempio:
- **Domanda**: Il paziente farà follow-up oppure no?
- **Idea**: Se alla tabella aggiungiamo una colonna che rappresenta la "familiarità" (ad esempio, se un parente ha avuto la stessa condizione medica), il modello potrebbe migliorare le sue prestazioni in fase di training e testing.
L’aggiunta di informazioni rilevanti può aumentare la precisione delle predizioni, rendendo il sistema più robusto.
#### Sensibilizzazione agli strumenti e tecniche
Non basta saper scrivere codice o utilizzare un software di data mining. È necessario dimostrare di comprendere:
1. **I principi fondamentali** delle tecniche utilizzate.
2. **L’applicazione pratica**: come e quando utilizzare uno strumento in base al contesto.
3. **L’importanza dell’intuizione clinica** per identificare le variabili e interpretare i risultati.
##### Esempio di collaborazione
Maria Giulia Cristofalo, primaria di Maxillo Facciale, ha ottenuto risultati statistici avanzati nel suo studio clinico grazie all’aiuto di un team interdisciplinare, comprendendo che i dati non si limitano solo alla loro raccolta ma necessitano di analisi statistiche dettagliate per avere valore.
## Elaborazione e analisi delle immagini
### Struttura di immagine digitale
Un'immagine digitale è composta da pixel, ciascuno caratterizzato da una profondità in termini di bit. Ad esempio, un'immagine **512x512 pixel** con una profondità di 16 bit può essere rappresentata come segue:
- **Dimensione totale**: $512 \times 512 \times 16$bit
- Ogni pixel è associato a una tonalità di grigio, che può essere codificata per rappresentare informazioni diverse.
### Istogramma di un'immagine
L’**istogramma** di un’immagine rappresenta la distribuzione dei toni di grigio su un sistema di assi cartesiani:
- L'asse $x$: rappresenta i livelli di grigio
- L'asse $y$: rappresenta la frequenza di ciascun livello di grigio. 
#### Operazioni sull'istogramma
1. **Equalizzazione**: Regola i toni di grigio per migliorare il contrasto, distribuendo i valori in modo uniforme.
2. **Enhancing**: Potenzia i contrasti, aumentando i picchi associati ai livelli di grigio più scuri o più chiari.
    - Per esempio, moltiplicare l’istogramma per una funzione che annulla i valori bassi e amplifica quelli sopra una certa soglia.
### Generazione di immagini ecografiche
#### Principio di funzionamento
Un’ecografia è generata sfruttando il principio del **piezoelettrico**, secondo cui una sonda emette onde sonore ad alta frequenza che interagiscono con i tessuti corporei. Queste onde, riflesse in modi diversi a seconda del tipo di tessuto, generano un segnale che viene:
1. **Acquisito** dal trasduttore.
2. **Convertito** in un’immagine digitale.
#### Dettagli tecnici
- **Rumore**: Deve essere gestito per migliorare la qualità dell’immagine.
- **Slice**: Le immagini sono ottenute sezionando il corpo in strati (slice), ognuno rappresentato con una risoluzione specifica.
## Esercizio: applicazione tecnica e rappresentazione grafica
1. **Descrivere il principio di generazione**:
    - Spiegare il funzionamento dell’ecografia a partire dalla sonda piezoelettrica.
    - Analizzare il concetto di slice e come influisce sulla risoluzione.
2. **Eseguire un’operazione sull’immagine**:
    - Equalizzare o migliorare il contrasto tramite istogrammi.
    - Motivare i vantaggi di queste operazioni nel contesto medico.
3. **Presentare un esempio**:
    - Creare un disegno tecnico che illustri il funzionamento del sistema ecografico, dai segnali acustici all’immagine.
### Tecniche di diagnostica per immagini: applicazioni e vantaggi
#### Ecografia e diagnostica non invasiva
L'ecografia rappresenta un vantaggio significativo, in particolare in contesti come la gravidanza, grazie alle sue caratteristiche principali:
- **Non invasiva**: Non danneggia i tessuti e non causa disagio al paziente.
- **Rapida ed economica**: Consente di ottenere risultati immediati a basso costo.
- **Versatilità diagnostica**: Può essere utilizzata per confronti temporali, ad esempio monitorando dimensioni e forme di noduli nel tempo.
#### Confronto fra ecocardiografia
Le principali tecniche di diagnostica per immagini includono:
- **TAC**: Offre immagini ad alta risoluzione in tempi brevi (circa 15 minuti), ma non fornisce informazioni funzionali.
- **PET**: Richiede tempi e costi maggiori, in quanto implica l’uso di farmaci di contrasto e preparazioni specifiche per il paziente, ma permette di analizzare il metabolismo cellulare.
Queste tecniche sono complementari e spesso integrate per fornire una diagnosi più completa.
### Struttura tecnica della diagnostica per immagini
#### Generazione delle immagini
Le immagini mediche vengono prodotte attraverso dispositivi che combinano:
1. **Generazione del segnale**: Ad esempio, onde sonore per l’ecografia o raggi X per la TAC.
2. **Ricezione e ricostruzione**: I segnali riflessi vengono elaborati per generare l’immagine digitale.
3. **Memorizzazione e visualizzazione**: Le immagini vengono archiviate nei sistemi PACS (_Picture Archiving and Communication System_), che permettono la consultazione e condivisione tra medici.
### Caso studio: predizione di PET tramite risonanza magnetica
#### Progetto di Mattia
Un progetto innovativo presso il **Massachusetts General Hospital (MGH)** sfrutta dati di risonanza magnetica (RM) e PET con farmaci di contrasto per pazienti con **tumori cerebrali**. L'obiettivo è allenare una rete neurale per **predire le immagini PET** utilizzando esclusivamente dati di risonanza magnetica.
##### Dettagli del modello
- **Dataset**: 85 pazienti con lesioni tumorali cerebrali sottoposti a RM e PET.
- **Tecnica**: La rete è stata allenata utilizzando tutte le slice (sezioni) delle immagini di risonanza magnetica per generare una versione predittiva della PET.
- **Output**:
    - La rete genera una slice PET predittiva basata sui dati di risonanza magnetica.
    - Offre al clinico una PET completa ricostruita senza effettivamente sottoporre il paziente alla PET tradizionale.
##### Vantaggi potenziali
- **Riduzione dei costi**: La PET predittiva elimina la necessità di utilizzare farmaci di contrasto e riduce i tempi di esecuzione.
- **Minor invasività**: Rende la diagnostica meno impegnativa per il paziente.
- **Efficienza clinica**: Fornisce rapidamente dati utili per monitoraggi periodici o diagnosi iniziali.
#### Applicazioni future
##### Possibilità di diagnostica avanzata
Se il modello di predizione basato su RM si dimostra affidabile, potrebbe rivoluzionare l’ambito della diagnostica medica:
- **Diagnosi predittive più rapide**.
- **Integrazione nei flussi clinici** per ridurre l’uso di tecniche invasive.
- **Scalabilità** per diversi tipi di patologie, come tumori in altri distretti corporei.
##### Sfide e prospettive
- **Risoluzione**: Le immagini predittive potrebbero avere una qualità inferiore rispetto a quelle tradizionali.
- **Validazione clinica**: Sarà necessario un ampio studio per dimostrare l'affidabilità del modello.