# Introduzione nei sistemi di supporto alle decisioni cliniche
L'approccio ontologico è basato su una struttura formale che definisce i concetti di un determinato dominio. In un'ontologia, si specificano le proprietà e le restrizioni di ciascun concetto, applicando condizioni e limitazioni che caratterizzano il dominio in questione. Questo tipo di approccio rientra nell'ambito dell'intelligenza artificiale simbolica, la quale organizza e codifica la conoscenza attraverso metodi deduttivi e meccanismi logici.
## Utilizzo dell'ontologia per la codifica delle linee guida cliniche
Un esempio di applicazione dell'approccio ontologico è il lavoro svolto dal gruppo di intelligenza artificiale del Dipartimento di Informatica, che ha codificato linee guida internazionali relative alle cellule interminarie. Le linee guida, che sono essenzialmente un insieme di regole, offrono un modello chiaro di come un approccio ontologico possa essere implementato. Ogni linea guida può essere vista come una serie di condizioni strutturate secondo lo schema logico "if-then-else". In base ai valori clinici specifici di un paziente, si possono ottenere diversi esiti. Questo insieme di regole codificate costituisce la base di conoscenza del sistema.
### Integrazione di ontologia e machine learning nei sistemi di supporto alle decisioni cliniche
Nel contesto dei sistemi di supporto alle decisioni cliniche, esistono anche approcci basati su inferenze statistiche e metodi di machine learning. Ad esempio, utilizzando dati retrospettivi (ovvero informazioni raccolte da casi clinici passati), è possibile costruire modelli predittivi o descrittivi. La casistica retrospettiva consente di identificare attributi specifici di ciascun caso clinico, come la frequenza cardiaca, la frequenza respiratoria o la temperatura corporea. Questi attributi, noti come variabili indipendenti o "features", permettono di caratterizzare ogni singolo caso.
### Metodi predittivi per lo scompenso cardiaco
Nel caso dello scompenso cardiaco, ad esempio, è essenziale monitorare vari parametri clinici su un lungo periodo per comprendere se vi sia un esito di destabilizzazione o una condizione stabile. L'analisi di questa casistica retrospettiva, tramite strumenti di machine learning, permette di costruire modelli predittivi capaci di anticipare esiti futuri. Questi modelli, una volta costruiti, vengono implementati nel motore del sistema di supporto alle decisioni cliniche. Quando si presenta un nuovo paziente, si raccolgono gli stessi dati utilizzati nella casistica retrospettiva, e il sistema inferisce, con una certa probabilità, quale potrebbe essere l'esito atteso.
### Approccio induttivo e machine learning
Un esempio utile per spiegare l'approccio induttivo è quello dell'esercizio ripetuto: immaginate di esercitarvi con 100 problemi, avendo sempre a disposizione la soluzione. Confrontandovi con le soluzioni, apprendete dalle caratteristiche di ogni esercizio. Quando affrontate il 101º esercizio, non avete più la soluzione, ma grazie all'esperienza acquisita nei 100 esercizi precedenti, riuscite a svolgerlo basandovi su quanto appreso. Allo stesso modo, un nuovo paziente rappresenta il "101º esercizio", ovvero un caso sconosciuto che non fa parte della casistica retrospettiva, ma su cui è possibile fare delle inferenze basandosi sui dati precedentemente acquisiti.
#### Apprendimento supervisionato e non supervisionato
Il ciclo di apprendimento supervisionato si basa su una serie di esercizi con soluzioni note, ad esempio come avere 100 esercizi con la soluzione di ciascuno. In un contesto non supervisionato, invece, non si ha accesso alle soluzioni degli esercizi. In questo caso, l'analisi che si può condurre è di tipo descrittivo, focalizzandosi sui pattern che emergono dai dati. Un esempio classico di apprendimento non supervisionato è il clustering, dove i dati vengono suddivisi in gruppi basati su schemi simili. Esiste anche una forma ibrida di apprendimento, definita semi-supervisionata, che combina elementi supervisionati e non supervisionati.
### Alberi di classificazione e machine learning
Nel campo medico, gli alberi di classificazione sono particolarmente apprezzati perché forniscono una rappresentazione visuale immediata e intuitiva della situazione clinica. Gli alberi di classificazione rappresentano una sequenza di condizioni sotto forma di regole "if-then-else". Partendo dalla radice dell'albero, ogni ramo rappresenta una condizione basata su soglie cliniche, e queste condizioni sono generate dal processo di apprendimento che si basa sull'analisi della casistica. Seguendo il percorso dall'inizio dell'albero fino ai nodi foglia, che rappresentano i nodi terminali, è possibile ricostruire le regole che permettono di inferire nuove conoscenze applicabili a nuovi casi.
Diversamente, le reti neurali, sebbene potenti, tendono a produrre risultati che non sono facilmente interpretabili. L'albero di classificazione, invece, offre una struttura chiara che facilita la comprensione dei processi decisionali.
### Sistemi di supporto alle decisioni cliniche: prospettiva storica
I primi sistemi di supporto alle decisioni cliniche risalgono agli anni '60 e '70 e utilizzavano approcci logici basati su regole semplici di ingresso-uscita. Questi sistemi, noti come "sistemi esperti", erano tra i primi strumenti a supportare la diagnosi differenziale in vari ambiti della medicina. Ad esempio, uno di questi sistemi, il "Le DomBali", era utilizzato per la diagnosi differenziale del dolore addominale acuto. "Interniste AI", invece, supportava la diagnosi nell'ambito della medicina interna, mentre il sistema "MAESINE" era impiegato nel trattamento delle infezioni del sangue.
Questi sistemi si basavano su una casistica medica completa, elencando tutte le possibili diagnosi per spiegare determinati sintomi o manifestazioni cliniche. In sostanza, il processo clinico può essere rappresentato in modo macro, considerando vari domini di situazioni che evolvono sulla base di valori specifici di sintomi e segni clinici osservati.
### Evoluzione dei sistemi di supporto: esempi moderni
Sistemi più recenti includono "LISA", un sistema per la diagnosi della leucemia linfoblastica infantile, e "Atena", che supporta il trattamento dell'AIDS e la gestione dell'ipertensione nella medicina di base. Questi strumenti integrano vari ambiti di intervento, offrendo un supporto diagnostico e terapeutico nelle situazioni più complesse.
Un esempio pratico nell'ambito diagnostico riguarda il percorso per il riconoscimento e la gestione delle cefalee, specialmente nell'intervento del medico di base. Le cefalee possono essere classificate in cefalee primarie o cefalee secondarie, con quest'ultime spesso causate da condizioni gravi come ischemie cerebrali o ictus. È fondamentale per il medico di base poter distinguere rapidamente tra questi due tipi, e attraverso le linee guida si possono fornire strumenti di supporto per facilitare questa diagnosi differenziale.
#### Diagnosi differenziale delle cefalee
Quando un paziente che non ha mai sofferto di cefalee manifesta improvvisamente un episodio acuto, diventa essenziale effettuare una diagnosi differenziale tra cefalea primaria e cefalea secondaria. Le cefalee secondarie, come quelle indotte da ischemie o ictus, richiedono un intervento immediato. Grazie a strumenti diagnostici basati su linee guida, il medico di base può avere a disposizione un supporto semplice ed efficace per identificare tempestivamente il tipo di cefalea e agire di conseguenza.
#### Classificazione delle cefalee: diagnosi differenziale primaria e secondaria
Quando si tratta di cefalee secondarie, il paziente deve essere inviato immediatamente al pronto soccorso per una valutazione approfondita. Se la cefalea è primaria, è possibile procedere con una classificazione più precisa, suddividendo le cefalee in 4-5 tipologie diverse, come stabilito dalle linee guida. Questi strumenti di classificazione sono utili per i pazienti che assumono trattamenti specifici e aiutano i medici a fornire una gestione adeguata del quadro clinico.
#### Sistemi di gestione e supporto alle decisioni cliniche
Esistono sistemi di gestione per studi clinici che, sebbene oggi possano sembrare datati, forniscono ancora utili esempi di strumenti a supporto delle decisioni cliniche. L'enfasi moderna è posta su sistemi specifici per problematiche particolari, piuttosto che su strumenti generali. La valutazione dell'impatto di questi sistemi nella pratica clinica attuale è fondamentale, così come la loro accettabilità e aderenza da parte degli utenti.
#### Valutazione delle esigenze e efficacia nei sistemi
Per introdurre efficacemente l'utilizzo di sistemi di supporto alle decisioni cliniche, è essenziale valutare il contesto specifico e le esigenze degli utenti. Questi sistemi devono dimostrare di essere capaci di fornire un supporto di alto livello, risultando più efficaci rispetto ai metodi manuali precedenti. La chiave per il successo di tali sistemi risiede nella loro integrazione con altri strumenti già in uso. Questo aspetto, noto come interoperabilità, rappresenta una sfida tecnica, soprattutto quando si tratta di far comunicare diversi sistemi informativi utilizzati da varie strutture ospedaliere, come accade in città differenti.
#### Interfaccia uomo-sistema e contesto organizzativo
Un altro fattore cruciale è l'interfaccia uomo-sistema, che deve essere il più intuitiva e user-friendly possibile. La valutazione dell'impatto nel contesto organizzativo è altrettanto importante, poiché l'introduzione di nuove tecnologie può modificare il modo in cui i medici lavorano. Inoltre, un problema spesso trascurato, ma molto sentito dai professionisti, riguarda chi deve occuparsi dell'inserimento dei dati. Sebbene l'acquisizione dei dati sia tecnicamente semplice, il processo deve essere il meno oneroso possibile per i medici, in modo da garantire la qualità e l'accuratezza della conoscenza accumulata nel sistema.
##### Aggiornamento del sistema e formazione degli utenti
Un altro aspetto fondamentale è l'aggiornamento periodico della base di conoscenza. Così come i modelli linguistici come GPT si basano su un vocabolario predefinito, anche i sistemi di supporto alle decisioni devono essere costantemente aggiornati per restare al passo con le nuove conoscenze mediche e garantire una maggiore affidabilità. Infine, la formazione dell'utente è un elemento imprescindibile. Le tecnologie non possono essere semplicemente imposte dall'alto: è necessaria una formazione continua che consenta agli operatori di acquisire familiarità con gli strumenti e utilizzarli in modo consapevole.
#### Analisi del problema e approccio grafico
Quando ci si confronta con un problema, è utile iniziare con una lettura complessiva del testo per avere un'idea generale della sua struttura. Successivamente, si procede con un'analisi più dettagliata. Un esempio pratico di questo approccio è rappresentato dall'uso di esercizi grafici, in cui è necessario comprendere visivamente la struttura del problema per poterlo risolvere.
## Struttura del problema
Vi ricordo che avete 90 minuti per completare l'esercizio, un tempo più che sufficiente per affrontare le diverse fasi del problema. Il contesto del problema è il trasporto di preparati terapeutici da due impianti di produzione, denominati **I1** e **I2**, verso due magazzini, **M1** e **M2**. Parte del preparato viene venduta all'ingrosso direttamente ai magazzini, mentre un'altra parte viene distribuita a quattro centri di distribuzione: **D1**, **D2**, **D3**, e **D4**.
### Richieste e prezzi dei centri di distribuzione
I quattro centri di distribuzione necessitano di una quantità minima di preparato. Le richieste specifiche sono le seguenti:
- **D1**: almeno 150 quintali
- **D2**: almeno 190 quintali
- **D3**: almeno 220 quintali
- **D4**: almeno 170 quintali
I prezzi per quintale per ciascun centro di distribuzione sono rispettivamente:
- **D1**: 350 euro/quintale
- **D2**: 280 euro/quintale
- **D3**: 200 euro/quintale
- **D4**: 270 euro/quintale
### Tabella dei costi di trasporto fra impianti e magazzini
Una tabella successiva riporta i costi di trasporto per un quintale di preparato tra ciascun impianto e ciascun magazzino. I costi sono definiti come segue:
- **I1 → M1**: 210 euro/quintale
- **I1 → M2**: 250 euro/quintale
- **I2 → M1**: 270 euro/quintale
- **I2 → M2**: 200 euro/quintale
### Definizioni di insiemi e notazioni
Per semplificare la rappresentazione del problema, possiamo definire i seguenti insiemi:
- i rappresenta gli impianti, dove $i \in {I_1, I_2}$ 
- j rappresenta i magazzini, dove $j \in {M_1, M_2}$ 
- k rappresenta i centri di distribuzione, dove $k \in {D_1, D_2, D_3, D_4}$
Le variabili di costo per il trasporto da un impianto a un magazzino vengono indicate come $C_{ij}$, dove il costo del trasporto da $I_1$ a $M_1$ è rappresentato da $C_{11} = 210$, da $I_1$ a $M_2$ come $C_{12} = 250$, da $I_2$ a $M_1$ come $C_{21} = 270$, e da $I_2$ a $M_2$ come $C_{22} = 200$
### Costi di trasporto dai magazzini ai centri di distribuzione
Altra tabella riporta i costi necessari per trasportare un quintale di preparato dai magazzini ai centri di distribuzione. Questi costi sono definiti come $F_{jk}$, dove: 
- $F_{11}, F_{12}, F_{13}, F_{14}$ indicano i costi di trasporto da **M1** ai centri **D1**, **D2**, **D3**, e **D4**
- $F_{11}, F_{12}, F_{13}, F_{14}$, indicano i costi di trasporto da **M2** agli stessi centri
#### Capacità di produzione degli impianti e prezzi di vendita
Gli impianti di produzione hanno una capacità massima di produzione:
- **I1** può produrre al massimo 3000 quintali
- **I2** può produrre al massimo 2000 quintali
I prezzi di vendita all'ingrosso ai magazzini sono:
- **M1**: 50 euro/quintale
- **M2**: 170 euro/quintale
#### Rappresentazione virtuale dei nodi di vendita
I nodi di vendita **V1** e **V2** sono rappresentazioni fittizie all'interno dei magazzini. Non esiste un vero trasporto fisico tra i nodi, ma le frecce che collegano **M1** a **V1** e **M2** a **V2** denotano la quantità di prodotto che viene venduta direttamente dal magazzino. Questi "archi virtuali" servono solo a rappresentare la quantità venduta senza effettivo trasporto fisico tra i nodi.
#### Quantità minime e vincoli commerciali
Per ragioni commerciali, la quantità di preparato terapeutico venduto all'ingrosso in ciascun magazzino deve essere almeno di 500 quintali. Questo significa che da ciascun magazzino (**M1** e **M2**) deve uscire una quantità minima di 500 quintali da vendere. Inoltre, tutto il preparato che arriva ai magazzini deve essere o venduto direttamente o trasportato ai centri di distribuzione, senza che rimangano scorte non vendute nei magazzini. Questo implica che i magazzini agiscono come **nodi di transito**, dove tutto ciò che entra equivale a ciò che esce.
#### Modello di ottimizzazione: decisioni ed obiettivi
Il problema richiede di costruire un modello di ottimizzazione che permetta di determinare le quantità di preparato terapeutico da produrre in ciascun impianto (**I1** e **I2**) e di stabilire come distribuire tale produzione tra i magazzini (**M1**, **M2**) e i centri di distribuzione (**D1**, **D2**, **D3**, **D4**), in modo da massimizzare il profitto.
In queste poche righe, il testo chiarisce le **decisioni** da prendere e l'**obiettivo** da raggiungere. Si tratta dunque di identificare le quantità da trasportare lungo la rete di distribuzione e definire l'obiettivo, che è quello di massimizzare il profitto.
### Rappresentazione della rete di flusso
La rete descritta è una **rete di flusso**, dove bisogna determinare i flussi di materiale su ciascun arco della rete, ossia le quantità di preparato trasportate dagli impianti ai magazzini e dai magazzini ai centri di distribuzione. Questi flussi devono soddisfare la domanda dei centri di distribuzione e allo stesso tempo massimizzare i profitti.
Il **profitto** viene calcolato come la differenza tra i **ricavi** derivanti dalle vendite e i **costi** di trasporto. I ricavi provengono dalla vendita del preparato nei centri di distribuzione e direttamente nei magazzini, mentre i costi sono quelli di trasporto dalle fabbriche ai magazzini e dai magazzini ai centri di distribuzione.
#### Definizione delle variabili di decisione
Le variabili di decisione rappresentano le quantità di preparato trasportate lungo i vari archi della rete. In particolare, distinguiamo tra:

- **Quantità trasportate** tra gli impianti e i magazzini
- **Quantità vendute** direttamente nei magazzini

Ad esempio, possiamo chiamare la quantità trasportata tra un impianto **I** e un magazzino **M** come $X_{ij}$, dove: 
- $i$ rappresenta l'impianto (I1 o I2)
- $j$ rappresenta il magazzino (M1 o M2)
#### Flussi fra magazzini e centri di distribuzione
Inoltre, esiste un flusso tra i magazzini e i centri di distribuzione. Le quantità trasportate da un magazzino **M** a un centro di distribuzione **D** possono essere indicate con $F_{jk}$, dove:
- $j$ rappresenta il magazzino
- $k$ rappresenta il centro di distribuzione
#### Sintesi del modello
Il modello di ottimizzazione richiede quindi di:
1. **Determinare le quantità** di preparato terapeutico da produrre negli impianti (**I1**, **I2**).
2. **Distribuire tali quantità** tra i magazzini (**M1**, **M2**) e i centri di distribuzione (**D1**, **D2**, **D3**, **D4**) in modo da soddisfare le domande minime.
3. **Massimizzare il profitto**, tenendo conto dei costi di trasporto e dei ricavi derivanti dalla vendita.
##### Obiettivo del modello e variabili
Una volta fissate le denominazioni per i costi e le variabili di decisione, possiamo utilizzare le seguenti notazioni:
- $X_{ij}$: quantità trasportata dagli impianti ai magazzini
- $F_{jk}:$ quantità trasportata dei magazzini ai centri di distribuzione. 
- I costi di trasporto sono espressi come $C_{ij}$ per i trasporti dagli impianti ai magazzini e $F_{jk}$ per i trasporti dai magazzini ai centri di distribuzione. 
- I ricavi derivano dalla vendita nei centri di distribuzione e nei magazzini, dove le quantità vendute direttamente nei magazzini sono indicate come flussi fittizi che rappresentano il materiale venduto, senza un vero trasporto fisico.
#### Quantità e vincoli del problema
Le quantità di preparato terapeutico possono essere frazionarie, non necessariamente intere, e devono essere maggiori o uguali a zero. Nella risoluzione del problema, è importante seguire tutti i passaggi e costruire una rappresentazione grafica che illustri la rete di distribuzione. Una volta definite le decisioni e tradotte in variabili decisionali, si può procedere con l'impostazione del modello di ottimizzazione.
#### Vincoli del modello
I vincoli da rispettare includono le capacità produttive e le quantità minime da vendere. Le condizioni principali sono:
1. La produzione massima degli impianti: 
	1. Tutto ciò che esce dall'impianto **I1** non può superare i 3000 quintali:$$x_{11}+x_{12}\leq 3000$$
	2. Tutto ciò che esce dall'impianto **I2** non può superare i 2000 quintali:$$x_{21}+x_{22}\leq 2000$$
	Dove il primo indice si riferisce all'impianto (**I1** o **I2**) e il secondo indice al magazzino (**M1** o **M2**).
2. Quantità minime da vendere:
	1. Nel magazzino **M1** devono essere venduti almeno 500 quintali: $$z_1 \geq 500$$
	2. Nel magazzino **M2** devono essere venduti almeno 500 quintali:$$z_2 \geq 500$$
3. Soddisfare la domanda nei centri di distribuzione (**D1, D2, D3, D4**):
	1. La quantità che arriva a $D1$ deve essere almeno 150 quintali:$$y_{11} + y_{21} \geq 150$$
	2. La quantità che arriva a $D_2$ deve essere almeno 190 quintali:$$y_{12} + y_{22} \geq 190$$
	3. La quantità che arriva a $D_3$ deve essere almeno 220 quintali:$$y_{12} + y_{22} \geq 220$$
	4. La quantità che arriva a $D_4$ deve essere almeno 150 quintali:$$y_{12} + y_{22} \geq 150$$
#### Conservazione del flusso nei magazzini
Tutto ciò che entra nei magazzini deve essere uguale a ciò che esce, dato che non ci saranno scorte non vendute. Questo implica che per ogni magazzino:
- Nel magazzino **M1**, la quantità che entra (dal trasporto dai due impianti) deve essere uguale alla quantità che esce (sia per vendita diretta che per trasporto ai centri di distribuzione):$$x_{11} + x_{21} = z_1 + y_{11} + y_{12} + y_{13} + y_{14}$$
- Nel magazzino **M2**, la quantità che entra deve essere uguale anche a quella che esce. $$x_{12} + x_{22} = z_2 + y_{21} + y_{22} + y_{23} + y_{24}$$
#### Funzione obiettivo: massimizzare il profitto
La funzione obiettivo consiste nel massimizzare il profitto, che è dato dalla differenza tra ricavi e costi. I ricavi si ottengono dalle vendite nei magazzini e nei centri di distribuzione, mentre i costi derivano dal trasporto.
1. Ricavi delle vendite nei magazzini 
	1. Ricavi dalle vendite nei magazzini M1:$$150 × z_1$$
	2. Ricavi per la vendita nel magazzino M2:$$170×z_2$$
	Quindi, i ricavi complessivi dalla vendita dei magazzini sono: $$150×z_1 +170 × z_2$$
2. Ricavi dei centri di distribuzione:
	1. D1: 350 euro/quintale:$$350×(y_{11} + y_{21})$$
	2. D2: 280 euro/quintale $$280×(y_{12} + y_{22})$$
	3. D3: 200 euro/quintale $$200×(y_{13} + y_{23})$$
	4. D4: 270 euro/quintale $$270×(y_{14} + y_{24})$$
	Quindi, i ricavi complessivi dai centri di distribuzione sono:![[Pasted image 20241024152812.png]]
3. Costi di trasporto: 
	1. Costi di trasporto dagli impianti ai magazzini sono rappresentati dalla somma: $$\sum_{i = 1}^2\sum_{j=1}^2C_{ij}×x_{ij}$$
	   Dove $C_{ij}$ rappresenta i costi di trasporto dall'impianto $I_1$ o $I_2$ ai magazzini $M_1$ o $M_2$
	2. I costi di trasporto dai magazzini ai centri di distribuzione sono$$\sum_{j = 1}^2\sum_{k=1}^4F_{jk}×y_{jk}$$Dove $F_{jk}$ rappresenta i costi di trasporto dai magazzini ai centri di distribuzione. 
