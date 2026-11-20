
# Sistema operativo e interfaccia
![[Pasted image 20240120162415.png]]
Un sistema operativo è un complesso insieme di programmi che svolge la cruciale funzione di intermediario fra gli utenti e l'hardware di un computer
## Struttura del sistema operativo
L'interfaccia fra gli utenti e l'hardware risiede in una zona centrale, dove i vari utenti accedono al software e ai servizi forniti dalla macchina. Diversi utenti possono anche condividere lo stesso software, ciascuno utilizzando applicazioni specifiche come Word o Excel, che si integrano nell'ambito di sistema operativo. E' importante notare che i programmi di sistema e applicativi differiscono in quanto i primi sono forniti insieme al sistema operativo per agevolarne l'uso, mentre i programmi applicativi sono legati a specifiche applicazioni
## Ruolo dei programmi di sistema
![[Pasted image 20240120170050.png]]
I programmi di sistema, pur non facendo parte integrante del sistema operativo, sono distribuiti insieme ad esso così da semplificare il funzionamento della macchina. Questi programmi includono:
- Risorse del computer
- Driver delle periferiche
- Elementi necessari al corretto funzionamento del sistema. 
![[Pasted image 20240120170505.png]]
## Importanza del sistema operativo
Il sistema oepartivo può essere analizzato da due prospettive:
- Utente, da questo punto di vista, il sistema oepartivo funge da interfaccia che nasconde i dettagli tecnici interni alla macchina come:
	- Utilizzo dei driver
	- Utilizzo delle periferiche
	- Organizzazione della memoria
 Queste diverse operazioni permettono di semplificare notevolmente l'interazione fra utente e computer
- Computer
### Semplificazione dell'interazione
Il sistema operativo semplifica ulteriormente l'interazione fra l'utente-macchina, rendendo azioni comuni come apertura di file accessibili attraverso un'interfaccia utente intuitiva, anche se sottolineando che sotto la superficie ci sono complesse operazioni e chiamate di sistema. 
### Gestione degli errori
Il sistema operativo gestisce anche situazioni di errore durante l'esecuzione dei progrmami, garantendo che i malfunzionamenti o gli errori di programmazione siano affrontati in modo appropriato. In sintesi, il sistema operativo svolge un ruolo fondamentale nel garantire l'efficienza e accessibilità nell'uso di calcolatori. 
### Gestione delle risorse e ruolo nel sistema operativo
E' essenziale comprendere il ruolo chiave svolto dal sistema operativo nella gestione delle risorse e nella facilitazione delle operazioni dell'utente. 
#### Gestione degli errori e soluzioni di recupero
Il sistema operativo svolge una serie di funzioni cruciali, tra cui il recupero degli errori. In situazioni di errore, il sistema operativo cerca di implementare soluzioni per evitare il blocco completo del processo. Questo potrebbe comportare il blocco del processo in errore o tentativi di recupero, ad esempio, nel caso di una stampante offline. 
#### Deadlock e tecniche di prevenzione
In determinate circostanze, l'interazione fra diversi programmi potrebbe anche protare a situazioni particolari conosciute come "deadlock", in cui più processi sono intrappolati l'un l'altro. Il sistema operativo implementa quindi algoritmi e tecniche per prevenire il deadlock. Tuttavia, in alcune situazioni, i deadlock potrebbero essere irrisolivibili, richiedendo il riavvio del computer. 
### Ruolo del sistema operativo come supervisore
Dal punto di vista del calcolatore, il sistema operativo agisce come un supervisore e un gestore di risorse. Le risorse del computer, fra cui il processo, le memorie primarie e secondarie insieme alle periferiche, devono essere condivise fra i vari programmi o processi in esecuzione. Il sistema operativo offre quindi soluzioni che ottimizzano l'uso di queste risorse.
#### Visione virtuale delle risorse
Il sistema operativo offre una visione virtuale delle risorse a livello dell'utente, rappresentando tali risorse tramite icone o altre informazioni virtuali. Questo impedisce quindi all'utente di modificare direttamente l'hardware tramite il sistema operativo, con quest'ultimo che gestisce tali modifiche per conto dell'utente. 
#### Funzioni principali del sistema operativo 
Le funzioni principali del sistema operativo includono:
- Gestione del processore
- Gestione della memoria
- Gestione delle periferiche
Queste diverse gestioni coinvolgono la presenza di algoritmi di pianificaione del processore e della memoria, che mirano quindi all'ottimizzare l'uso di risorse, evitando sovrapposizioni fra processi. Il sistema operativo deve avere una visione globale delle risorse disponibili e fornire all'utente una visione smeplificata e virtuale di queste risorse. Inoltre, deve gestire anche i processi in base a criteri di priorità, riconoscendo che non tutti i processi hanno la stessa importanza. 
#### Priorità dei processi e gestione delle risorse
La gestione dei procesis è quindi fondamentale. Tipicamente, i processi del sistema operativo godono di priorità massima rispetto a quelli degli utenti, ma anche fra i processi degli utenti, esistono diverse scale di priorità. Ad esempio, i processi interattivi, che coinvolgono frequenti interazioni con l'utente, ricevono una proprità maggiore rispetto ai processi in background. 
#### Gestione delle risorse: CPU e memoria
La CPU è una risursa cruciale, ma non è l'unica. La RAM, contente codice e dati, è altrettanto importante e deve anche essere condivisa fra i programmi o i processi in esecuzione. Il sistema operativo risulta allora responsabile di assegnare porzioni di RMA a ciascun programma, basandosi su criteri specifici
##### Gestione di Input e Output
La gestione di input e output costituisce un'ulteriore componente chiave del sistema operativo. Ciò include operazioni come la scrittura e la lettura da disco, visulizzazione su monitor, uso del mouse e delle stampanti. 
##### Gestione dei programmi e dei file
Il sistema operativo svolge un ruolo fondamentale nella gestione dei programmi, permettendo loro di essere anche avviati e terminati. Inoltre, si gestiscono i file attraverso un sistema di gestione dei file, che include interfaccia logica visibile all'utente e implementazione fisica che definisce come i file sono memorizzati su disco. 
##### Interfaccia di File system e implementazione
Il sistema operativo offre un'interfaccia utente per accedere al file system, inclusi nomi di file e directory. Allo stesso tempo, è responsabile dell'implementazione fisica del file system, che definisce come i dati sono memorizzati su disco. 
#### Shell e interfaccie utente
Le interfacce fornite dal sistema oeprativo per l'accesso alle funzioni vengono chiamate "shell". Le interfacce forniscono un ambiente interattivo in cui gli utenti possono anche comunicare con la macchina in modo più semplice. 
#### Gestione della sicurezza
Il sistema operativo è anche coinvolto nelal gestione della sicurezza, proteggendo il computer da minacce come virus e malware. Vengono implementate anche le tecniche per mitigare i rischi e mantenere la macchina al sicuro. 
# Evoluzione dei sistemi operativi
![[Pasted image 20240120172457.png]]
E' inoltre importante considerare l'evoluzione dei sistemi operativi nel corso della storia. Si comprendere inoltre come si è arrivati al mondo in cui utilizziamo i computer oggi è fondamentale per apprezzare gli sforzi e le innovazioni nel campo di architetture di calcolo
I computer possono quindi essere suddivisi in quattro generazioni principali che hanno portato a notevoli cambiamneit nell'architettura e nei sistemi opeartivi. Ogni generazione ha inoltre contribuito a plasmare la tecnologia informatica in modo significativo. 
## Prima generazione: le valvole
![[Pasted image 20240120172724.png]]
La prima generazione, compresa fra il 1945 e il 1955, è caratterizzata dall'uso di valvole termoioniche come componenti principali nei primi computer. Le valvole fungevano inoltre da interruttori e sono precursori dei transistor. Qeusti computer erano enormi e non avevano sistemi operativi. 
## Seconda generazione: invenzione dei transistor
![[Pasted image 20240120172934.png]]
La seconda generazione, che si colloca nel periodo in cui sono stati inventati i transistor, ha visto l'avvento di tecnologie a stato solido che hanno sostituito le valvole. Questi transistor erano molto più piccoli, veloci ed efficienti dal punto di vista energetico. In questa fase, sono stati sviluppati i primi sistemi operativi, noti come "batch operating systems", in cui i programmi venivano eseguiti in lotti o insiemi secondo politica ben definita. 
![[Pasted image 20240120173303.png]]
![[Pasted image 20240120173422.png]]
![[Pasted image 20240120173749.png]]
## Terza generazione: circuiti integrati e microprocessori
![[Pasted image 20240120173802.png]]
La terza generazione è stata caratterizzata dall'uso di transistor integrati in circuiti, noti come "circuiti integrati", che hanno portato alla creazione dei primi microprocessori. Questi chip contenevano numerosi transistori collegati fra loro e hanno costituito la base delle CPU moderne. Questa fase ha inoltre sengato l'inizio di sistemi operativi multiprogrammati, in cui la CPU esegue più programmi in mood sequenziale. 
![[Pasted image 20240120174746.png]]
### Sistema operativi princiapli
![[Pasted image 20240120174935.png]]
Nella terza generazione, sono nati molti dei sistemi operativi che conosciamo oggi. I principali sono:
- Sistemi operativi Batch: gestiscono i programmi come lotti o insiemi e seguono una politica ben definita per l'esecuzione. 
- Sistemi operativi time-sharing: permettono la condivisione del tempo della CPU fra più programmi, eseguendo il tutto in modo sequenziale. 
- Sistemi operativi in tempo reale: usati in contesti specifici, come l'ambito medico e l'ingegneria biomedica, questi sistemi gestiscono l'esecuzione di progrmami entro tempistiche precise
Ogni generazione di computer e sistemi oeprativi ha quindi portato notevoli cambiamenti, contribuendo anche a definire l'evoluzione della tecnologia informatica e rendendo possibile l'uso dei computer moderni in una vasta gamma di applicazioni. 
#### Sistemi Operativi real-time e loro importanza
I sistemi operativi rivestono quindi un ruolo fondamentale nel funzionamento dei computer, influenzando direttamente la velcoità e l'efficacia delle operazioni. Si veda come i sistemi operativi in tempo relae si basano proprio sulla reattività e la precisione dei sistemi operativi in condizioni cruciali. 
##### Cos'è un sistema operativo real time
I sistemi opertivi real time progettati per gestiore operazioni in cui la tempestività e la precisione sono fondamentali. In queste situazioni, il tempo di rispsota deve essere il più breve possibile, garantendo che i processi vengano eseguiti senza ritardi indesiderati. Questo tipo di sistemi si divide ulteriromente in due categorie principali:
- Soft Real time: questi sistemi si sforzando di rispettare gli impegni temporali, ma possono tollerare occasionali ritardi senza conseguenze gravi. Sono comunemente utilizzati in applicazione dove la precisione non risulta vitale. 
- Hard Real-time: questi sistemi garantiscono assolutamente che gli impegni temporali siano rispettati. Anche un ritardo minimo può avere conseguenze gravi, motivo per cui vengono utilizzati in situazioni dove la precisione è critica, come nell'ambito medico o dell'ingegneria. 
##### Applicazione dei sistemi operativi Real-time
I sistemi operativi real-time trovano impego in molte aree, dove le loro caratteristiche di risposta immediata sono indispensabili. Ecco alcune applicazioni:
- Medicina: in un ambiente medico, la vita delle persone può dipendere dalla prontezza con cui un sistema può reagire a situazioni critiche. I sistemi operativi real-time sono utilizzati in apparecchiature mediche come monitor cardiaci o dispositivi di somministrazione di farmaci. 
- Automotive: nei veicoli moderni, i sistemi operativi real time gestisocno la funzionalità di sicurezza cruciali come i sistemi di frenata antibloccaggio (ABS) o i controlli di stabilità. Un ritardo anche minimo potrebbe portare a incidenti gravi. 
- Industria: in un ambiente di produzione industriale, i sistemi operativi rela time controllano macchinari e robot utilizzati in linee di produzione. La precisione dei tempi di esecuzione è essenziale per garantire un funzionamento efficiente. 
NB, questi tipi di sistemi operativi sono creati specificamente per soddisfare le esigenze delle applicazioni in cui vengono impiegati. Mantengono inoltre il controllo delle risorse e riservano risorse sufficienti per i processi critici per garantire che vengano eseguiti in modo tempestivo e preciso. 
## Evoluzione delle architetture di calcolo e importanza della storia
Nel contesto delle architetture di calcolo l'esplorazione dell'evoluzione di tecnologie nel corso degli anni è importante per comprenderne il passato, così da apprezzare il presente. In particolare, si notano quattro diverse epoche chiave e come le concezioni di calcolo sono cambiamente nel tempo. 
### Radici del calcolo e la user experience
All'inizio dell'era del calcolo, gli scienziati stavano cercando di creare macchine capaci di ricevere input e produrre output, un concetto fondamentale che rimane rilevante ancora oggi. Tuttavia, all'epoca non esisteva il concetto di "user experience" o interazioni utente. Invece, gli utenti dovevano perforare schede per codificare le istruzioni e inserirle in un'apposita macchina che leggeva e interpretava queste istruzioni. Questa procedura rappresentava allora un notevole progresso rispetto ai metodi precedenti, che coinvolgemvano il collegamento di fili direttamente al computer. Il termine "bug" ha persino origine in questo periodo, proprio quando gli errori di programmazione potevano essere causati da insetti fisicamente intrappolati all'interno delle macchine. 
Questa primitiva esperienza utente non assomiglia quindi a quella dei giorni nostri, dove l'interazione col software è invece facilitata da interfacce grafiche intuitive. Comprendere questa evoluzione storica è allora curcilae per apprezare quanto sia avanzata la tecnologia e quanto abbiamo guardagnato in termini di user experience. 
### Avvento delle schede perforate e sistema batch
Nella storia delle architetture di calcolo, un momento significativo è rappresentato dall'uso delle schede perforate negli anni 70. Questa fase, sebbene fosse un passo avanti rispetto ai metodi precendeti, rimane comunque scomoda
#### Programmazione primitiva e codice binario
Le schede perforate erano utilizzate per contenere istruzioni, ma queste istruzioni non erano scritte in linguaggi moderni come Python o Java, nè in Assembly. Erano scritte direttamente in linguaggio macchina, ovvero sequenze binarie. I progrmamatori dovevano scrivere il codice binario direttamente sulle schede, senza alcuna astrazioen tipica dei linguaggi di programmazione o di Assembly.
#### Esecuzione Batch e sequenze di programmi
Un sistema comune in quegli anni era l'esecuzione batch, in cui i diversi utenti condividevano una macchina estremamente costosa. Ognuno scriveva allora un programma, ma la macchina ne poteva solo eseguire uno alla volta. Quindi, i programmi venivano messi in sequenza in gruppi chiamati "batch" e venivano eseguiti uno dopo l'altro.
#### Ruolo dei lettori di schede e dei sistemi Batch
La macchina, come l'IBM7094, non poteva leggere direttamente le schede perforate. Invece, veniva prima utilizzato un dispositivo detto "IBM 1401" per convertire il contenuto delle schede in formato digitale, che veniva quindi memorizzato su nastro magnetico. 
Questo nastro veniva successivamente trasferito al computer principale per l'esecuzione. 
##### Sistema batch e vantaggi
Il sistema operativo Batch, chiamato così perchè eseguiva ciclicamente i programmi in batch, caricava, eseguiva, stampava e scaricava programmi uno alla volta. Questo sistema semplificava notevolmente l'uso delle macchine, anche se risultava ancora primitivo rispetto agli standard moderni. Tuttavia, offriva un avanziamento significativo rispetto alle metodologie precedneti. 
### Evoluzione di Fortran e impatto del sistema Batch
#### Fortran, linguaggio di programmazione duraturo
Fortran, il linguaggio di programmazione, ha dimostrato di resistere al passare del tempo, essendo in suo ancora oggi, anche se principalmente in ambito scientifico. Questa longevità, che supera ormai i 60-70anni, testimonia la sua importanza storica.
#### Automatizzazione col sistema Batch
Il sistema operativo Batch ha rivoluzionato la gestione delle macchine e semplificato notevolmente il lavoro degli amministratori dei sistemi. In precedenza, gli amministratori dovevano essere presenti di fronte alla macchina per caricare manualmente un job alla volta, attendendo poi il termine dell'esecuzione. Con introduzione del sistema Batch, il sequenziamento dei job veniva automatizzato, consentendo di dare in input una serie di job alla macchina e ricevere i risultati successivamente. 
##### Ottimizzazione dell'esecuzione dei job
Si sono sviluppati diversi tentativi di rendere l'esecuzione più efficiente, raggruppando i job con caratteristiche simili per copertura. Questo permetteva di completare i job più brevi all'inizio, ottenendo anche risultati più rapidi, mentre i job più lunghi venivano gestiti successivamente. 
#### Processo di elaborazione dei programmi
Il flusso di lavoro coinvolgeva l'utente che scriveva programmi sulle schede perforate, che venivano poi trasformate in cassette magnetiche utilizzando dispositivi come l'IBM1401. Queste cassette venivano inserite in un lettore di cassette collegato al computer principale, come l'IBM 7094, che eseguiva i calcoli. I risultati venivano quindi scritti sui nastri, stampati e resistuiti agli utenti. Questo processo richiedeav un notevole sforzo e tempo, con necessità di riprotare i nastri alla periferica IMB1401 per la stampa e analisi dei risultati
#### Verifica e gestione dei Job
La programmazione di quei tempi non era compito leggero. Prima dell'esecuzione di un job era prima necessario un processo di verifica. Il termine "job" veniva utilizzato invece di "processo" o "task" per riferirsi a un lavoro da completare. 
Quindi, si richiedeva una stretta interazione con le macchine oltre che un notevole investimento di tempo ed energia. 
#### Evoluzione dei sistemi in Batch: batch multiprogrammati e monitor
Un "job" all'epoca era un programma scritto in FORTRAN, che comprendeva quindi sia il codice effettivo che i dati necessari all'esecuzione. Questi porgrammi venivano delimitati chiaramente così da consentire al sistema operativo di copiarli in memoria, visto che questa doveva essere occupata dal programma. 
##### Mainframe
Il mainframe era il termine utilizzato per descrivere i computer centrali condivisi da diversi utenti, che si collegavano a essi tramite terminali, costituiti da monitor e tastiere. Questi terminali erano privi di elaborazione locale, condividendo l'unico computer centrale. 
Il sistema operativo dell'epoca, meglio noto come "monitor", era responsabile del sequenziamento automatico dell'esecuzione dei job. Era costantemente in esecuzione e passava il controllo da un "job" all'altro, garantendo un'automazione nella sequenza di esecuzione.
Successivamente, nella terza generazione, fra il 1960 e il 1965, emersero i sistemi batch multiprogramati, che combinarono una significativa riduzione dei costi delle macchine con il concetto di multiprogrammazione. La multiprogrammazione consentiva a più programmi di essere eseguiti concorrentemente su un singolo processore, alternandosi ciclicamente per l'utilizzo delle risorse. 
L'introduzione di circuiti integrati più efficienti contribuì alla riduzione dei costi delle macchine, aprendo la strada a un'evoluzione significativa nei sistemi di calcolo batch. Questa fase di evoluzione rappresentò un passo importante nell'automatizzazione e nell'ottimizzazione dell'elaborazione dei "job" in ambiente mainframe. 
#### Architetture di calcolo: sistemi multiprogrammati e gestione dei processi
![[Pasted image 20240120220024.png]]
Si esplori l'idea chiave dietro i sistemi multiprogrammati e la gestione dei processi nei primi calcolatori. L'obiettivo è quindi eseguire simultaneamente più programmi, aumentandone l'efficienza dell'elaborazione
![[Pasted image 20240120220045.png]]
##### Esecuzione concorrente di programmi
Nel contesto dei sistemi multiprogrammati, la principale innovazione era l'esecuzione simultanea di più programmi. Questi processi erano caricati in memoria, consentendo l'esecuzione di tre o quattro programmi in parallelo. 
Inizialmente, un singolo programma veniva selezionato per l'esecuzione. 
Tuttavia, quando un programma richeideva operazioni di input-output (I/O), rilasciava la CPU poichè le operazione I/O venivano gestite separatamente. In questo momento, la CPU veniva assegnata a un altro programma già pronto in memoria. Questa strategia permetteva un utilizzo più efficiente della CPU, riducendo il tempo in cui rimaneva inattiva. 
##### Ottimizzazione dell'utilizzo della CPU
L'alternanza fra operazioni di I/O e operazioni di CPU rappresenta un notevole miglioramente rispetto ai sistemi precedenti, in cui la CPU doveva aspettare il completamente di un'operazione I/O prima di passare al prossimo programma. La gestione concorrente dei processi consentiva una maggiore efficienza nell'uso della CPU.
#### Sfide nell'implementazione
Ci sono alcune sfide nell'implementare questa architettura. Innanzitutto, serviva più memoria il che era possibile solo con le macchine dell'epoca, con limitate risorse di memoria, spesso nell'ordine di Kilobytes. Inoltre, era necessario gestire l'alternanza dei processi, inetrrompendo i programmi quando necessario e dando priorità a quelli in attesa.
### Evoluzione della gestione dei processi e ruolo delle interruzioni
Il progresso nell'architettura dei calcolatori ha portato a introduzione di concetti chiave che hanno rivoluzionato la gestione dei processi e la simultaneità delle operazioni. Uno dei principali sviluppi è la gestione delle interruzioni
#### Gestione delle interruzioni
L'introduzione delle interruzioni ha portato a una gestioen più efficiente dei processi nei sistemi operativi moderni. Le interruzioni sono segnali utilizzati per vari scopi, tra cui il complemtaneto di operazioni di lettura e scrittura, il blocco temporaneo di un processo di riavvio di un processo precedentemente interrotto. 
Negli odierni sistemi operativi, la gestione dell'interruzioni è alla base del loro funzionamento ed è nota come "interrotto driven". Questo approccio è quindi fondamentale per garantire che l'elaborazione die processi avvenga in modo efficiente e coerente
#### Spooling (simultaneous peripheral operation online)
Sviluppo importante è stato l'implementazione dello "spooling", che ha rivoluzionato l'uso delle periferiche di input e output. Prima, le schede perforate o il nastro dovevano essere utilizzati come input per il "job sequencer". Tuttavia, il crescente volume e costo delle periferiche, come i dischi fissi, ha portato all'idea di utilizzare il disco come contenitore per i programmi. Questo approccio ha semplificato l'accesso ai programmi e ha contribuito all'ottimizzazione complessiva del sistema. 
##### Auto-ottimizzazione nell'utilizzo del disco
L'uso del disco come contenitore di programmi ha consentito l'auto ottimizzazione dei processi e l'accesso diretto ai programmi memorizzati su disco. Questo cambiamento ha notevolmente semplificato la gestione e l'esecuzione dei programmi, eliminando la necessità di un operatore per le periferiche e migliorando l'efficienza dell'elaborazione. 
### Arhitetture di calcolo e ruolo del sistema operativo
#### Presenza del sistema operativo
Il sistema operativo è un componente essenziale di qualsiasi sistema informatico. E' sempre presente in tutte le tipologie di sistemi operativi, compresi gli M60 e altri. La sua presenza è dovuta alla necessità di fornire le istruzioni necessarie per gestire la macchina. In pratica, in ogni computer, il sistema operativo è sempre caricato, e poi engono aggiunti altri programmi nel tempo. 
#### Monoprogrammazione e sovrapposizione
Nei sistemi monoprogrammati, un unico programma è caricato nella memoria principale. Tuttavia, nei sistemi multiprogrammati, dopo il sistema operativo, possono essere presenti più programmi in memoria contemporaneamente, purchè ci sia spazio disponibile. 
La monoprogrammazione è necessaria per garantire la sovrapposizione fra uso della CPU e uso delle operazioni input/output (I/O). 
#### Ruolo chiave del sistema operativo
Il sistema operativo svolge numerose funzioni fondamentali. Una di queste è fornire ai programmi delle routine o istruzioni per eseguire operazioni input/output. Le richieste di I/O dei programmi non vengono gestite direttamente da essi, ma tramite il sistema operativo. Ad esempio, quando si desidera scrivere su disco, viene invocata una funzione chiamata "write", ma è il sistema operativo a eseguire effettivamente l'operazione. 
Il sistema operativo agisce come intermediario tra i programmi e le periferiche, consentendo la gestione efficiente delle risorse. Inoltre, il sistema operativo gestisce la memoria, garantendo che i programmi vengano allocati correttamente e prevenendo sovrapposizioni o conflitti tra di essi. 
#### Gestione della memoria
La gestioen della memoria è cruciale. I programmi possono richiedere memoria dinamicamente, e il sistema opeartivo deve assegnare spazio in modo efficiente e prevenire sovrapposizioni. Vengono inoltre utilizzate tecniche come la preallocazione intelligente dello spazio per garantire che i programmi abbiano accesso a quanto necessario. 
Inoltre, per impedire che un programma acceda alla memoria di un altro, è essenziale tenere traccia dei limiti di memoria di ciascun programma. Tecniche avanzate come la paginazione e la segmentazione aiutano a evitare problemi di spazio e accesso non autorizzato alla memoria. 
#### Scheduling dei processi
Altro aspetto importante del sistema operativo è lo "scheduling" dei processi. Quando si dispone di più programmi in memoria, il sistema operativo deve decidere quali processi eseguire e quando farlo. Lo "scheduling" è essenziale per garantire l'equa distribuzione delle risorse della CPU tra i programmi e la gestioen efficiente dei processi. 
#### Politiche di scheduling e ottimizzazione nell'architettura di calcolo
Nel contesto delle architetture di calcolo, uno degli asspetti chiave da considerare è la gestione dei processi e il modo in cui vengono pianificati per l'esecuzione. 
##### Politiche di Scheduling: dilemma della scelta
Una delle sfide principali nella gestione dei processi è decidere quale processo far eseguire successivamente quando più di uno è pronto. Una soluzione iniziale potrebbe essere la politico "FIFO" (first-in-first-out), dove il primo processo caricato è il primo ad essere eseguito. Tuttavia, questa politica non è sempre ottimale, poichè può portare a situazioni problematiche. 
Ad esempio, se il primo processo è molto breve e veloce, mentre quelli successivi richiedono più tempo, ciò può causare lunghe attese per i processi successivi, influenzando negativamente il tempo medio di attesa complessivo. 
###### Shortest job first (SJF) e tempi di attesa
Per affrontare questo problema, una politica nota come "Shortest job first" può essere utilizzata. Con SJF, si dà priorità all'esecuzione del processo più breve disponibile. Anche se questa politica non può garantire sempre l'esecuzione del processo più breve, è possibile stabilire limiti massimi al numero di processi più brevi che vengono eseguiti prima di passare a quelli più lunghi. 
##### Automazinoe dei dispositivi e gestione dei processi
Altra sfida nell'architettura di calcolo è la gestione dei dispositivi condivisi fra i processi. Ad esempio, se più processi devono stampare su una stampante condivisa, è necessario coordinare l'accesso in modo efficiente. 
In un ambiente moderno, l'automazione dei dispositivi svolge un ruolo essenziale nella gestione dei processi e nella prevenzione di conflitti. La pianificazione intelligente e la gestione delle code consentono di ottimizzare l'utilizzo dei dispositivi condivisi e migliorare la fluidità delle operazioni.
#### Ottimizzazione del tempo di risposta
La gestione dell'interazione fra l'utente e il software gioca un ruolo cruciale nell'ottimizzazione delle prestazioni complessive. Si veda la coda per le richieste e come i sistemi di condivisione del tempo migliorano l'interattività. Inoltre, si affronterà il concetto fondamentale del "tempo di risposta" e come ridurlo al minimo per migliorare l'esperienza dell'utente. 
##### Creazione di una coda per le richieste
Per gestire le richieste degli utenti in modo efficiente, una soluzione semplice ma efficace consiste nella creazione di una coda. Questa coda viene utilizzata per mettere in attesa gli oggetti da stampare e altre risorse, permettendo una gestione più fluida delle richieste. Questo approccio non si applica solo alle stampanti ma anche ad altri dispositivi come monitor, trastiera e disco. 
##### Sistemi di condivisione del tempo (Time sharing)
Ulteriore sviluppo nell'architettura di calcolo riguarda i "sistemi di condivisione del tempo" (Time Sharing System). Questi sistemi sono progettati per eseguire calcoli interattivi, dove l'utente può interagire direttamente col software e attendersi risposte in tempo reale. Questa interattività è una caratteristica distintiva di software come broser web o lettori musicali. 
L'interazione in tempo reale richiede algoritmi specifici per minimizzare il "tempo di risposta", ovvero il tempo trascroso tra input dell'utente e la risposta del software. Il tempo di risposta è cruciale per valutare quanto un software sia reattivo e influisce notevolmente sull'esperienza dell'utente. 
###### Ridurre il tempo di risposta
Ridurre il tempo di risposta è essenziale per garantire un'esperienza utente ottimale. Se anche una breve attesa si verifica frequentemente, può causare notevoli disagi. Il tempo di risposta è fondamentale anche in applicazioni di computer interaction, dove l'interazione diretta con l'utente richiede uan risposta rapida. Per migliorare l'efficienza e ridurre quindi il tempo di risposta, sono necessari algoritmi ottimizzati e una gestione attenta delle risorse del sistema. 
L'ottimizzazione del tempo di rsiposta è quindi cruciale nell'architettura di calcolo per fornire un'esperienza utente più reattiva. L'interazione in tempo reale richiede anche una progettazione attenta e algoritmi specifici per garantire che l'utente non debba attendere troppo a lungo per le risposte del software. 
###### Principi del time Sharing
Il principio alla base del time sharing è semplice. Si immagini diavere un sistema informatico con un vassoio di tempi, in cui più processi richiedono esecuzione. Questi processi condividono il tempo del processore in modo equo, garantendo che ognuno abbia un tempo di risposta accettabile
###### Utilizzo del Quanto di tempo (Q)
Per assicurare un tempo di risposta sufficientemente piccolo, si introduce il concetto di "quanto di tempo". Il quanto di tempo rappresenta una durata, ad esempio, 10 millisecondi, durante la quale ciascun processo può essere eseguito. 
###### Esempio di time sharing
Si immagini di avere due processi:
- +1
- +2
Quando "+1" inizia a eseguire all'istante zero, dopo un tempo di Q (in questo esempio 10 millisecondi), il controllo passerà poi a "+2". Questo processo ciclico permette a tutti i processi di ottenere un tempo di CPU equo. Inoltre, il tempo di attesa massimo per un processo è limitato a Q. 
###### Ottimizzazione del tempo di risposta
Per migliorare il tempo di risposta, è possibile ridurre il valore di Q. Un valore più basso di Q implica che i processi aspettano meno tempo prima di eseguire nuovamente. Tuttavia, bisogna bilanciare questa riduzione col tempo perso durante il cambio di contesto fra i processi. Un tempo di cambio di contesto troppo elevato potrebbe anche comportare una perdita di efficienza. 
###### Reattività vs. velocità
E' importante notare che la reattività e la velocità non sono la stessa cosa. Una maggiore reattività, ottenuta attraverso un tempo di Q più basso, potrebbe comportare una minore efficienza generale. Ad esempio, è come correre una gara: iniziare rapidamente per potersi affaticare alla fine. 
#### Time sharing e concetto di processo
Nei sistemi di time sharing, il focus si sposta dai "job" o "attività" ai "processi". I processi rappresentano le attività in esecuzione e sono gestiti in modo efficace così da garantire una risposta rapida alle richieste degli utenti. 
##### Gestione della memoria nei sistemi time sharing
![[Pasted image 20240121103601.png]]
Uno dei problemi chiave nei sistemi time sharing è la gestione limitata della memoria. In quanto tale, è fondamentale allocare la memoria in modo efficiente per tutti i processi. Tuttavia, quando la memoria è scarsa e si devono far partire nuovi processi, entra in gioco il concetto di "swapping". 
##### Utilizzo dello Swapping
![[Pasted image 20240121103818.png]]
Lo swapping è il procsso di spostare dati fra la memoria principale (RAM) e il disco rigido. Questo è utilizzato per liberare spazio in memoria quando si desidera far partire nuovi processi. Quando non c'è spazio sufficiente in memoria per ospitare un nuovo processo, uno dei processi in esecuzione viene "swap out", ovvero spostato dalla memoria al disco per fare spazio. 
Questo meccanismo consente ai sistemi time sharing di gestire dinamicamente la memoria a disposizione, garantendo che i processi siano eseguiti in modo efficienet, senza esaurire la memoria fisica. Inoltre, i processi di "swap out" possono essere riportati in memoria quando è il loro turno per l'esecuzione. 
In conclusione, i sistemi di time sharing, come il famoso sistema UNIX, utilizzano il concetto di processo e lo swapping per ottimizzare l'utilizzo della memoria e garantire una risposta rapida alle richieste degli utenti, mantenendo al contempo l'efficienza e l'equità nella getsione delle risorse. 
### Avvento del persona computer e sistemi operativi a finestre
![[Pasted image 20240121104151.png]]
Si esplora quindi l'emergere dei personal computer e l'introduzione dei sistemi operativi a finestre nei primi anni '80, rappresentando una significativa trasformazione nell'architettura dei calcolatori.
#### Introduzione dei personal computer
Gli anni '80 segnarono una svolta nell'utilizzo dei computer, poichè divennero accessibili ai singoli utenti. Prima di questo periodo, i computer erano principalmente confinati nei data center e nei mainframe, ma con l'avvento della tecnologia MSI (Large-Scale integration), si riuscì a creare computer di dimensioni più ridotte, simili a quelli utilizzati oggi. 
#### Diffusione dei personal computer
Il computer personale, noto come "personal computer" o "PC", diventò il dispositivo informatico più diffuso negli anni '80. Questi PC erano progettati per essere utilizzati da utenti individuali e offrivano un'interfaccia grafica, che rappresentava una netta evoluzione rispetto ai sistemi operativi basati su riga di comando, come il DOS. 
#### Innovazione dei sistemi operativi a finestre
![[Pasted image 20240121104419.png]]
In questa epoca, emersero i sistemi operativi con un'interfaccia utente a finestre. Questa innovazione permise agli utenti di interagire con il computer in modo più intuitivo e visuale. Il concetto di finestre divenne uno standard nei sistemi operativi, aprendo la strada all'uso contemporaneo delle interfacce grafiche.
Questi cambiamenti hanno contribuito a definire un nuovo modo di utilizzare i computer, con una maggiore enfasi sull'esperienza utente e sulla facilità d'uso. I computer personali sono diventati dispositivi flessibili, progettati per essere accessibili a tutti e per eseguire una vasta gamma di applicazioni. Infine, questa evoluzione ha preparato il terreno per la diffusione di Internet negli anni '90, che avrebbe ulteriormente trasformato il mondo dei calcolatori.
#### Emergenza di internet e il web
Internet, inizialmente sviluppato alla fine degli anni '60, ha trovato la sua diffusione fra il grande pubblico negli anni '90. Questo cambiamento è stato reso possibile dalla creazione del World Wide Web, basato sul protocollo HTTP, che ha reso Internet più accessibile e comprensibile per gli utenti comuni. Prima di questo, internet era vista come una tecnologia oscura e specializzata. 
#### Sistemi operativi per internet
Negli anni '90, i sistemi operativi si sono adattati a questa nuova realtà, dando vita ai "sistemi operativi di internet". Questi sistemi operativi sono progettati per comunicare tramite protocolli Ethernet, consentendo agli utenti di navigare in rete, scaricare file e molto altro. Internet è resa accessibile a livello globale grazie a una rete di server che memorizzano le informazioni e ai client che accedono a tali risorse. 
#### Sistemi distribuiti e cloud computing
Nell'attuale quarta generazione delle architetture di calcolo, stiamo assitendo all'ascesa dei "sistemi distribuiti" e del "cloud computing". Questi sistemi sono caratterizzati da server diffusi in tutto il mondo e consentono agli utenti di accedere e gestire risorse decentralizzate. Nel cloud computing, i dati e i servizi risiedono in data center gestiti da varie aziende. Gli utenti possono accedere a questi servizi in modo trasparente, anche se non conoscono la loro posizione fisica. 
### Sistemi Embedded: tecnologia incorporata
I sistemi embedded, invece, rappresentano la tecnologia incorporata in dispositivi fisici come elettrodomestici, televisori, automobili e molto altro. Questi sistemi includono piccoli computer integrati all'interno dei dispositivi per gestirne il funzionamento e l'interazione con l'utente. Sebbene possano passare inosservati, sono fondamentali per il funzionamento di molti oggetti di uso comune.
## Evoluzione dei sistemi operativi: da CPM e Linux
### Primordi dei sistemi operativi
All'epoca dei primi personal computer con processori come l'8080, il sistema operativo più noto era CPM. Questo sistema fu inventato da un italiano e rappresentò un passo significativo nell'evoluzione delle architetture di calcolo. 
### Emergere di MS-DOS e Windows
Con l'introduzione dei processori Intel 8086 e 80286, Microsoft sviluppo MS-DOS, un sistema operativo che divenne ampiamente utilizzato. Successivamente, MAC-OS introdusse l'ambiente delle finestre con Windows 3.1. Questo ambiente forniva un'interfaccia grafica utente e contribuì a ridefinire il modo in cui interagiamo con i computer. 
### Rivoluzione di Linux
In questa epoca, si assistette alla nascita di Linux, un sistema oeprativo creato da uno studente con l'obiettivo di offrire una versione leggera del sistema Unix. Il successo di Linux è stato straordinario, attirando l'attenzione di sviluppatori e aziende. La sua natura open source, che significa che il codice sorgente è accessibile a tutti, ha permesso di individuare e correggere bug in modo collaborativo. Questo aspetto lo ha reso una scelta popolare per i server
#### Linux, il cuore di molti server
Linux ha rapidamente guardagnato terreno nell'industria e molte aziende hanno scelto linux per i loro server. Questo sistema operativo è noto per la sua affidabilità e la collaborazione paerta nella risoluzione dei problemi. Al contrario, sistemi operativi come Microsoft e Mac OS sono considerati chiusi, il che rende difficile per gli sviluppatori esterni identificare e risolvere i bug. 
### Integrazioen dei driver di dispositivo
All'interno di un sistema operativo, i driver di dispositivo rivestono un ruolo cruciale. Questi driver sono piccoli programmi specifici per dispositivi hardware particolari. Il loro scopo principale è permettere al sistema oeprativo di comunicare e interagire con questi dispositivi in modo efficace. Ciò significa che ogni volta che si aggiunge un nuovo dispositivo all'architetture di calcolo, è necessario disporre del driver corrispondente. 
#### Funzione dei driver
I driver non sono semplici blocchi di codice inutili; invece, contengono una serie di routine che controllano e gestiscono il dispositivo associato. Ad esempio, un driver per una stampante conterrà istruzioni su come stampare file, regolare la lunghezza e la qualità della stampa, monitorare il livello dell'inchiostro nelle cartucce e così via. Queste routine sono fondamentali per il funzionamento corretto del dispositivo.
#### Specificità dei dati
Un aspetto cruciale dei driver di dispositivo è la loro specificità. Ogni driver è progettato per un dispositivo hardware particolare e per il sistema operativo con cui si intende utilizzarlo. Ad esempio, se si possiede una stampante e si vuole usarla con Windows, si dovrà utilizzare il driver specifico per Windows fornito dal produttore. Allo stesso modo, se si desidera utilizzare la stessa stampante con un sistema Mac, sarà necessario il driver Mac corrispondente. In altre parole, il driver deve essere altamente specifico per il dispositivo e il sistema operativo in uso.