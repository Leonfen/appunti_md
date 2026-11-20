# MS-DOS: architettura semplificata e limitazioni
![[Pasted image 20240123153041.png]]
L'architettura di MS-DOS si distingue per la sua semplicità e la mancanza di una chiara separazione tra livelli. Consentiva alle applicazioni di livello utente di interagire direttamente con le routine di input-output offerte da BIOS (Basic Input Output System). Tuttavia, questa semplicità presentava varie limitazioni, soprattutto in termini di sicurezza. Questa architettura era nata dalla necessità di ottimizzare le limitate risorse delle macchine dell'epoca, caratterizzate da una memoria limitata (640 KB) indirizzabile da MS-DOS e dalle prime versioni di Windows fino alla 3.11.
![[Pasted image 20240123153516.png]]
## Linux: approccio modulare e monoliticoà
![[Pasted image 20240123153531.png]]
Linux, appartenente alla famiglia Unix, ha un kernel monolitico ma con struttura modulare. Ciò significa che è possibile aggiungere moduli al kernel per personalizzare il sistema operativo e aggiungere funzioni specifiche. Questa struttura modulare consente di affrontare i problemi tipici dei sistemi monolitici, dove un errore in un modulo può causare il crollo dell'intero sistema operativo.
![[Pasted image 20240123153855.png]]
# Architetture stratificate: vantaggi e limiti
![[Pasted image 20240123155114.png]]
Un'altra concezione architetturale è quella stratificata, che rappresenta il sistema operativo come una serie di cerchi concentrici. Questo approccio separa la funzione dal meccanismo che la implementa, permettendo ai livelli superiori di basarsi su quelli inferiori. Ciò offre vantaggi in termini di modularità, consentendo lo sviluppo separato di diverse funzionalità e la facilità di manutenzione. Tuttavia, implica anche la difficoltà di stabilire la dimensione corretta degli strati, un problema comune nelle architetture stratificate.
## Layered architecture: separazione di funzione e implementazione
![[Pasted image 20240123155359.png]]
L'architettura stratificata, nota anche come layered architecture, si basa sul concetto in cui i livelli superiori utilizzano i servizi dei livelli inferiori. Questo approccio separa nettamente la funzione dall'implementazione, consentendo la sostituzione del meccanismo interno di un livello senza dover riscrivere il livello superiore. In termini pratici, un livello i si basa su un livello i meno 1, utilizzandone le funzioni esportate come "black box" con funzioni nascoste e pubbliche.
## Internet e architetture stratificate
![[Pasted image 20240123155854.png]]
L'architettura stratificata si applica anche su Internet, dove esiste una pila protocolare come TCP/IP. Questa pila descrive i protocolli utilizzati su Internet, come TCP (livello trasporto) e IP (livello rete), e altri protocolli come HTTP per il web e la posta elettronica. Tuttavia, la difficoltà nel definire correttamente le dimensioni degli strati rimane una sfida significativa di questo approccio architetturale.
### Stratificazione protocollare: da cinque a sette strati
La stratificazione dei protocolli, una volta consolidata, ha portato alla creazione di un'architettura a cinque strati. Tuttavia, negli anni '80, l'ISO-OSI cercò di standardizzare un modello a sette strati, ma questo nuovo modello risultò troppo complesso e macchinoso nell'implementazione pratica. Quindi, l'architettura a cinque strati di TCP-IP prevalse sul modello a sette strati a causa della sua praticità.
### Limiti della stratificazione: complessità e adattabilità
L'architettura stratificata, sebbene conveniente, presenta sfide significative nella determinazione del numero ottimale di strati e delle relative funzionalità in base alle diverse macchine. Un sistema progettato con molti strati potrebbe risultare pesante su dispositivi meno potenti, portando a una mancanza di adattabilità dell'architettura.
### Costo della stratificazione: overhead e analogie
La stratificazione comporta un costo aggiuntivo in termini di esecuzione delle funzioni, simile all'overhead presente nelle operazioni commerciali che coinvolgono numerosi intermediari. Ogni livello aggiunto comporta una serie di passaggi che aumentano il tempo di esecuzione delle funzioni, generando un peso aggiuntivo.
### Diffusione delle architetture stratificate: impatto del web e internet
L'adozione delle architetture stratificate è stata favorita dall'incontro dei sistemi operativi con il mondo del web. L'avvento del web negli anni '90 ha rivitalizzato Internet, trasformandola in una rete globale di applicazioni interconnesse. Il web, con la sua struttura a ragnatela, ha portato al rapido sviluppo di Internet, trasformandolo da una semplice rete a un sistema complesso.
### Linux: kernel monolitico e stratificato
Linux è citato come esempio di kernel monolitico e stratificato. Ogni chiamata a un livello superiore può attraversare diversi strati, coinvolgendo diverse funzioni di livello inferiore, spesso richiedendo diversi passaggi prima dell'esecuzione effettiva delle funzioni sottostanti.
## Approcci Kernel: monolitico e microkernel
![[Pasted image 20240123160850.png]]
Esistono due approcci principali nei sistemi operativi: il kernel monolitico e il microkernel, caratterizzati da significative differenze. Mentre il monolitico si presenta come una struttura massiccia e completa, il microkernel si riduce a un nucleo più piccolo, contenente solo le funzioni di base. Le restanti funzioni presenti nel sistema operativo monolitico vengono gestite da componenti esterne al kernel.
### Ruolo del microkernel: comunicazione e funzioni di base
![[Pasted image 20240123161255.png]]
Il microkernel si occupa principalmente di facilitare la comunicazione tra programmi client e server all'interno del sistema operativo. I programmi client possono essere funzionalità di sistema, mentre i server implementano le operazioni fondamentali come la gestione della CPU e della memoria, operazioni non delegabili al di fuori del kernel.
#### Vantaggi del Microkernel: estensione e adattabilità
L'approccio microkernel offre vantaggi significativi, poiché la sua struttura compatta agevola l'estensione del sistema con funzionalità aggiuntive. Inoltre, la sua dimensione ridotta facilita le modifiche e il porting del kernel su nuove architetture, rendendo più agevole la sua adattabilità a diverse piattaforme.
#### Sfide nell'implementazione del microkernel: efficienza e sicurezza
Nonostante i suoi vantaggi, l'approccio microkernel affronta sfide simili ai sistemi monolitici stratificati, se non in misura maggiore, a causa dell'overhead derivante dalle comunicazioni esterne al kernel. La sua efficienza risulta compromessa dall'elevato numero di passaggi necessari per la comunicazione esterna.
#### Utilizzo del Microkernel: ambiti come iOS e MacOS
![[Pasted image 20240123161713.png]]
L'approccio microkernel è adottato in sistemi operativi utilizzati su dispositivi come iPhone e Mac. Ad esempio, MacOS e iOS, pur essendo due implementazioni diverse della stessa famiglia e entrambi Unix-like, sfruttano un modello stratificato parzialmente trasparente, consentendo una gestione flessibile e sicura delle funzioni del sistema.
![[Pasted image 20240123161832.png]]
![[Pasted image 20240123162218.png]]
![[Pasted image 20240123162319.png]]
![[Pasted image 20240123162457.png]]
## Macchine virtuali: espansione e utilizzo efficiente
![[Pasted image 20240123162633.png]]
Il concetto di macchine virtuali rappresenta una virtualizzazione della realtà all'interno dei sistemi operativi. Nonostante la percezione di un desktop e dei file, si tratta di una rappresentazione che differisce dalla macchina fisica reale. Tuttavia, le macchine virtuali non solo descrivono il funzionamento del sistema in modo efficace, ma consentono anche un utilizzo più efficiente della macchina fisica.
### Master Boot Record e scelta del sistema operativo
L'avvio del computer avviene tramite il programma di bootstrap, che individua il master boot record (MBR) per avviare il sistema operativo desiderato. Quando sono presenti più sistemi operativi, l'MBR offre la scelta di quale caricare in RAM, permettendo di selezionarne uno alla volta.
### Utilità delle macchine virtuali: sviluppo e test
Le macchine virtuali diventano cruciali quando si desidera testare un software su diversi sistemi operativi contemporaneamente. Questo approccio risulta utile per sviluppatori che vogliono verificare l'efficacia di un sistema su Windows, macOS e altri sistemi senza dover riavviare la macchina fisica ogni volta.
#### Funzionalità delle macchine virutali e gli hypervisor
L'uso delle macchine virtuali è reso possibile grazie agli hypervisor, software di gestione delle macchine virtuali. Strumenti come VirtualBox e VMware permettono di creare ambienti virtuali, configurando e avviando macchine virtuali con specifiche risorse (come RAM, processori e spazio su disco) diverse dalla macchina fisica ospitante.
#### Virtualizzazione: creazione di ambienti sovrapposti
L'ambiente virtuale generato consente di eseguire sistemi operativi multipli in un'unica macchina, emulando la presenza di più macchine senza la necessità fisica di avere dispositivi separati. Questo stratagemma è particolarmente utile quando si testano applicazioni di rete che coinvolgono diverse macchine senza richiedere l'utilizzo effettivo di più dispositivi fisici.
### Macchine virutali: simulazione e gestione delle risorse
La creazione di macchine virtuali consente di simulare ambienti operativi su una singola macchina fisica, sfruttando programmi come VMware o VirtualBox. Questa configurazione presenta una macchina principale chiamata host e diverse macchine virtuali, denominate guest.
#### Ipercittà della realtà virtuale e distribuzione delle risorse
Le macchine virtuali offrono un'illusione di operare su un ambiente fisico autonomo, anche se in realtà sono una rappresentazione virtuale all'interno della macchina fisica. Questo scenario è paragonabile a un sogno in cui si percepisce una realtà, ma si tratta di una situazione fittizia.
#### Approccio con e senza macchine virtuali: gestione delle risorse
La differenza tra l'approccio con e senza macchine virtuali è evidente: mentre nell'approccio standard i processi condividono fisicamente la RAM, nelle macchine virtuali sono virtualmente separati. Ogni macchina virtuale ha un proprio sistema operativo e i processi sono isolati, nonostante l'uso delle risorse condivise.
##### Condivisione delle risorse e tecniche di time sharing
L'allocazione delle risorse nelle macchine virtuali avviene tramite un sistema di virtualizzazione, che assegna risorse specifiche a ciascuna macchina virtuale. La condivisione di risorse come tastiera e monitor avviene tramite la tecnica di time sharing, che garantisce l'alternanza rapida fra ambienti, permettendo loro di percepire un uso esclusivo di risorse condivise.
##### Benefici delle macchine virtuali: isolamento e portabilità
L'uso di macchine virtuali offre vantaggi significativi. La possibilità di creare ambienti isolati permette di testare applicazioni complesse senza compromettere la macchina ospitante. Inoltre, le macchine virtuali si trasformano in file facilmente trasferibili, consentendo il trasporto agevole da un sistema fisico all'altro.
##### Applicazioni pratiche e utilizzi delle macchine virtuali
Le macchine virtuali trovano utilizzo in vari contesti, ad esempio, nel testing di applicazioni di rete su più sistemi operativi o nel trasferimento sicuro di ambienti operativi tra dispositivi senza compromettere l'integrità dei sistemi originali.
#### Ruolo delle macchine virtuali nel cloud computing
La trasportabilità delle macchine virtuali assume un ruolo fondamentale nel **cloud computing**. Questo sistema consente l'esecuzione efficiente delle applicazioni su internet, abbandonando l'idea dei server dedicati a vantaggio di macchine virtuali distribuite nel cloud.
#### Amazon e cloud computing
Amazon è il pioniere di questa tecnologia e ha introdotto il concetto attraverso **Amazon Web Services (AWS)**, il principale servizio cloud a livello globale. Utilizza la virtualizzazione per scalare dinamicamente la capacità di risposta ai picchi di traffico, adattando continuamente le risorse alle richieste.
#### Concetto di virtualizzazione e gestione delle risorse
La virtualizzazione permette la creazione di macchine virtuali, gestite tramite software come **VirtualBox o VMware**. Queste macchine possono essere create, avviate e installate con sistemi operativi diversi all'interno della macchina fisica, consentendo comunicazioni tra di loro e offrendo una flessibilità notevole.
#### Applicazioni pratiche delle macchine virtuali
Le macchine virtuali si prestano a molteplici utilizzi: dalla creazione di reti virtuali per testare applicazioni a garantire l'isolamento di programmi complessi, permettendo di trasportare intere macchine tra dispositivi con estrema facilità.
#### Utilizzo e disponibilità delle macchine virtuali
Il download e l'installazione di software come **Oracle VirtualBox** consentono agli utenti di creare e gestire le proprie macchine virtuali in modo semplice e gratuito, aprendo le porte a molteplici possibilità di esperimenti e applicazioni.
#### Versatilità e potenziale delle macchine virtuali
Le macchine virtuali rappresentano un mondo parallelo, consentendo di sperimentare, testare e lavorare con sistemi operativi diversi all'interno di una singola macchina fisica. La loro versatilità offre un vasto campo di opportunità, dalla comunicazione tra macchine al trasferimento fluido di interi ambienti di lavoro.
### Processi: concetti di base e struttura
![[Pasted image 20240123164743.png]]
La gestione dei processi è fondamentale nell'architettura di calcolo. Attraverso la comprensione dei termini e dei principi fondamentali, si acquisiscono le skill per comprendere il funzionamento dei processi e lo scheduler della CPU. 
#### Diverse nomenclature dei processi
Un processo può essere definito come un programma in esecuzione, con termini differenti a seconda del tipo di sistema operativo: job nei sistemi batch, processo o task nei sistemi timesharing. Nei moderni sistemi con supporto al multi-threading, emerge il concetto di thread, leggero e utile per aumentare il parallelismo.
#### Architetture Multi-Core e utilizzo di Multi-threading
Le architetture multi-core dividono una CPU in processori più piccoli, cores autonomi. Questi sistemi utilizzano i sistemi operativi multi-threading per sfruttare al massimo le architetture moderne, favorendo il parallelismo.
#### Definizione e struttura dei processi
![[Pasted image 20240123165326.png]]
Il processo, inteso come programma in esecuzione, è costituito da una sezione di testo (codice), dati (variabili globali), stack (area di memoria per le funzioni) e heap (memoria dinamica). Lo stack è caratterizzato da record di attivazione, utilizzati per le funzioni in esecuzione, e cambia dinamicamente in base al numero di funzioni in esecuzione.
##### Ruolo del program counter
Il program counter è un registro della CPU che indica la prossima istruzione da eseguire. Ogni processo ha il suo program counter, consentendo di mantenere lo stato di avanzamento del processo quando viene eseguito sulla CPU.
##### Passaggio da programma a processo attivo
Un programma, entità passiva, diventa attivo solo quando si trasforma in un processo. Questo concetto rivela l'evoluzione da file a entità operativa una volta eseguita.
#### Esecuzione dei programmi e gestione della memoria
L'avvio dei programmi può avvenire in diversi modi, da un comando a un doppio clic sull'icona o da un programma invocato all'interno di un altro programma. La memoria associata a un singolo processo si divide in diverse sezioni: text (codice), dati globali e stack heap.
##### Gestione dello Stack e dell'heap
Lo stack e l'heap, sezioni di memoria per lo stack e le variabili dinamiche, crescono in direzioni opposte per evitare limiti predefiniti. Questo permette loro di espandersi dinamicamente. Il superamento dell'area di memoria associata allo stack e all'heap causa un errore noto come stack heap overflow.
##### Stati dei processi e transizioni
![[Pasted image 20240123165814.png]]
I processi attraversano stati diversi durante il loro ciclo di vita: new (creato), running (in esecuzione), waiting (in attesa di un evento), ready (pronto ad eseguire) e terminated (completato l'esecuzione). Questi stati sono rappresentati tramite un automa a stati finiti che mostra le transizioni tra di essi.
![[Pasted image 20240123170626.png]]
###### Transizione da nuovo a pronto
![[Pasted image 20240123170750.png]]
Il passaggio di un processo dallo stato di nuovo allo stato di pronto avviene tramite l'operazione di ammissione (admitted) decisa dallo scheduler della CPU. Questo inserisce il processo nella coda dei processi pronti (ready queue) per l'esecuzione, una fase essenziale per il progresso nel codice di un processo.
#### Gestione dello stato del processo e cambi di fase
![[Pasted image 20240123171349.png]]
Quando un processo è pronto, significa che è preparato per l'utilizzo della CPU, ma non indica necessariamente un progresso nell'esecuzione. L'operazione di transizione dello stato di ready a quello di running, detta "dispatch", è fondamentale. Durante lo stato di running, un processo può anche concludersi tramite una chiamata "exit", essere interroto dallo scheduler, o essere temporaneamente sospeso per operazioni di input/output (I/O) o attese su eventi. 
##### Gestione dei processi in stato di Waiting
L'esecuzione di operazioni di I/O richiede che il processo venga temporaneamente rimosso dalla CPU e posto in uno stato di waiting. Questo stato comprende sia attese per l'I/O sia sospensioni volontarie richieste dal processo stesso. Al termine dell'attesa, il processo non ritorna direttamente allo stato di running, ma torna allo stato di ready, aspettando il proprio turno nell'esecuzione. 
##### Gestione dei processi e utilizzo delle risorse
![[Pasted image 20240123171431.png]]
La distribuzione dei processi fra i vari stati (running, waiting, ready) può avvenire sia su un singolo core/processore, sia su più core. Il passaggio dello stato di nuovo a ready può sembrare ridondante ma serve a ottimizzare l'efficienza della gestione dei processi e delle risorse del sistema operativo. 
#### Gestione del processo e scheduler: una visione approfondita
Il corretto funzionamento dei processi su un sistema richiede una gestione accurata attraverso uan serie di fasi ben definite. Queste fasi coinvolgono diverse tipologie di schedulers, o "pianificatori", che determinano quali processi hanno accesso alla CPU e in quale ordine. Questo controllo è fondamentale per mantenere un funzionamento efficiente e senza intoppi del sistema operativo. 
###### Scheduler di lungo e breve termine: equilibrio necessario
Per garantire un'efficienza ottimale, sono presenti due tipi principali di scheduler:
- Scheduler a lungo termine, seleziona i processi in stato di creaizone e decide quali di essi saranno ammessi nella coda dei processi pronti. 
  Questo permette inoltre di mantenere un equilibrio fra il numero di processi pronti e quelli che effettivamente ottengono l'accesso della CPU
- Scheduler a breve termine: fa la selezione fra i processi pronti per l'utilizzo immediato della CPU. 
###### Politiche di priorità e di time sharing: bilanciamento cruciale
I moderni sistemi operativi utilizzano algoritmi di scheduler basati sulla priorità e sul time sharing. Questi concetti si combinano per stabilire quali processi vengono eseguiti, e in quale ordine. La priorità del processo in attesa e il processi in esecuzione trascorso dal processo in esecuzione determinano le sclete del sistema operativo riguardo ai processi da eseguire o sospendere. 
##### Transizione di stato e gestione delle risorse
Le varie transizioni di stato, come da "running" a "ready", o da "running" a "waiting" sono gestite dal dispatcher, che si occupa nelle operazioni di revoca e delle richieste di I/O. L'evento di terminazione di un processo, sia in modo normale che anomalo, implica la liberazione delle risorse associate, consentendo al sistema di allocare tali risorse ad altri processi in esecuzione. 
