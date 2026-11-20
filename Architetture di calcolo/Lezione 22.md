
# Gestione dei processi: relazioni padre-figlio e terminazione
Nel panorama delle architetture di calcolo, la relazione padre-figlio dei processi costituisce un meccanismo cruciale. La creazione di un processo padre e processo figlio permette la coesistenza temporanea, dove il padre riprende l'esecuzione una volta che il figlio termina. Questo processo, fondamentale nelle strutture di calcolo, si articola attraverso terminologie specifiche e operazioni chiave. 
## Relazione padre-figlio e controllo dell'esecuzione
![[Pasted image 20240124120031.png]]
La terminologia essenziale comprende le system call "exit" e "wait". Il processo padre, desiderando attendere il completamente del figlio, richiama l'operazione "wait", bloccandosi fino all'exit del figlio. Inoltre, esiste un'operazione per la terminazione esplicita dei figli, importante per gestire situazioni anomale come fallimenti o crash.
![[Pasted image 20240124120152.png]]
## Terminazione a cascata e gestione delle risorse
In alcuni sistemi operativi, la terminazione a cascata può verificarsi: se un processo nell'albero termina, i rpocessi figli associati a esso possono subire anche terminazione simultanea. Questo approccio, sebbene intuitivo, mira a semplificare la gestione delle situazioni critiche. La complessità emergerebbe se i processi figli potessero persistere dopo la caduta del padre, creando incertezza su dove indirizzare i risultati delle operazioni
## Deallocazione delle risorse e scenari anomali
![[Pasted image 20240124120230.png]]
Quando un processo termina, è fondamentale deallocare le risorse da esso occupate per renderle disponibili ad altri processi. Questa pratica si estende oltre il corso, influenzando anche l'uso delle risorse nel sistema operativo durante attività come la navigazione web. La gestione delle connessioni e la liberazione graduale delle risorse illustrate mostrano come l'efficienza sia cruciale per garantire l'utilizzo ottimale delle risorse di sistema. 
### Processi "Zombie" e progetti orfani
Un aspetto improtante riguarda i processi "zombie": quando un processo termina ma il genitore non lo "chiede", questo processo diventa quindi "zombie". In genere, questa condizione è transitoria e non comporta problemi significativi; tuttavia, se prolungata, può determinare una perdita di risorse. 
Analogamente, la situazione dei "progetti orfani" emerge quando il genitore non invoca "wait", lasciando i figli senza un controllo attivo. 
## Esecuzione dei comandi: modalità di background e foreground
![[Pasted image 20240124120515.png]]
L'esecuzione dei comandi all'interno della shell può avvenire in due modalità: foreground e background. 
Queste modalità determinano anche come la shell gestisca l'esecuzione di un comando e la possibilità di continuare altre attività durante l'elaborazione. 
### Distinzione fra modalità di esecuzione
Quando si esegue un comando, come ad esempio `ls -l prog* > proginfo`, la shell crea un nuovo processo figlio dedicato a tale esecuzione. In modalità **foreground**, la shell si blocca durante l'elaborazione del comando, impedendo ad altre attività fino a completamento e salvataggio del risultato di un file, come nel caso di proginfo. 
### Opzione di esecuzione in background
Tuttavia, è possibile eseguire il comando in **background** semplicemente aggiungendo il simbolo "&" alla fine dell'istruzione. Questo indica alla shell di eseguire il comando in modo non bloccante, consentendo di proseguire con altre attività senza attendere il completamento immediato del comando. Questa modalità è utile quando si desidera salvare il risultato in un file per poi consultarlo in un secondo momento. 
### Differenze nell'esecuzione dei comandi
L'utilizzo del background corrisponde sostanzialmente a eseguire una fork seguita da un exec, ma senza attendere il completamento del figlio (senza la wait). Al contrario, l'esecuzione in **foreground** comporta una fork, un exec e un'atteso del complematento del processo figlio (con la wait). 
### Sintesi delle modalità di esecuzione
![[Pasted image 20240124120712.png]]
L'uso delle modalità foreground e background consente di gestire l'esecuzione dei comandi in modo flessibile, permettendo agli utenti di decidere se aspettare il completamento immediato di un comando o di proseguire con altre attività mentre il comando viene eseguito in secondo piano. La comprensione di queste modalità facilita la gestione dei processi all'interno della shell.
### Processi e comunicazione: collaborazione e struttura dei browser
![[Pasted image 20240124120726.png]]
All'interno delle architetture di calcolo, la creazione e la gestione dei processi rivestono un ruolo fondamentale non solo nelle operazioni di linea di comando, ma anche nell'utilizzo di software quotidiani come i browser. I browser moderni, come Google Chrome, sfruttano in modo avanzato il concetto di **processi multipli** per gestire la navigazione web in modo efficace e sicuro. 
#### Creazione dei processi nei browser
Quando apriamo una nuova scheda del browser, il processo princiaple crea un nuovo processo indipendente, detto **renderer**, per gestire la visualizzazione di quella specifica scheda. Questo approccio consente al browser di funzionare con una serie di processi separati, garantendo un'esperienza di navigazione fluida e sicura. 
#### Sandbox e robustezza
I processi **renderer** vengono eseguiti all'interno di **sandbox**, ambienti di esecuzione isolati dagli altri. Questo meccanismo assicura che un eventuale crash di un processo **renderer** non influenzi altri processi associati da altre schede, garantendo quindi robustezza elevata del browser. 
#### Componenti aggiuntivi e comunicazione fra processi
Oltre ai processi interni come i **renderer**, ci sono i **plugin**, processi aggiuntivi che possono essere integrati nel browser. Questi componenti, come i vecchi plugin Flash, sono fondamentali per la gestione di siti basati su script più complessi
##### Cooperazione fra processi e obiettivi comuni
![[Pasted image 20240124121231.png]]
La comunicazione fra processi, attraverso scambio di messaggi e condivisione di memoria, supporta la cooperazione fra essi. Questo concetto di cooperazione è essenziale in sistemi in cui più processi devono collaborare per raggiugnere uno scopo comune, come la condivisione di informazioni o accelerazione delle elaborazione sfruttando risorse multiple. 
#### Ruolo della cooperazione: condivisione e accelerazione
La cooperazione fra processi è finalizzata a consentire ai processi di lavorare insieme per realizzare obiettivi comuni a vantaggio dell'utente. Questi obiettivi comprendono considivisone delle inofrmazioni, accelerazione del calcolo sfruttnado risorse multiple e relizzazione di compiti complessi ni mood più efficiente e rapido. 
### Strategie di ottimizzazione e sincronizzazione dei processi
Ottimizzare le operazioni attraverso la **cooperazione fra processi** è fondamentale. Questa collaborazione può portare a notevoli miglioramenti nelle prestazioni e nell'eficeinza delle operazioni. 
#### Ottimizzazione della ricerca attraverso la parallelizzazione
Esempio concetro è dato dalla ricerca di un array non ordinato. Se disponiamo di più processori, possiamo suddividere l'array in porzione e assegnare a ciascun processo un sottoinsieme. L'elaborazione parallela permette ai processi di lavorare simultaneamente su diverse sezioni dell'array, accelerando così l'operazione complessiva. 
#### Limiti e vantaggi dell'utilizzo di più CPU
Tuttavia, l'effettiva accelerazione dipende dalla disponibilità di più unità di elaborazione. Se si utilizza una singola CPU, i processi si alternano su processore mediante il **timesharing**, limitando l'efficacia della parallelizzazione. 
#### Modularità e sviluppo del software
La cooperazione fra processi consente la **modularità** del software. Nell'esempio del browser chrome, i vari moduli (come il **renderer** e il **browser**) eseguono operazioni diverse, portando a una gestione più efficiente del sistema nel tempo. 
#### Benefici della suddivisione delle funzioni
Suddividere un programma in più sottofunzioni assengate a diversi processi permette di eseguire diverse operaioni in parallelo, anche se non necessariamente in termini di velocità. Questo approccio facilita la gestione complessiva del sistema, consentendo l'elaborazione simultanea di più operazioni. 
#### Sincronizzazione e comunicazione fra processi
![[Pasted image 20240124122030.png]]
I processi cooperanti possono scambiare informazioni tramite **sincronizzazione basata su eventi**, come ad esempio uso degli **interrupts** generati da system call. Alcuni meccanismi di sincronizzazione come **Send and Receive** e i **semafori** permettono al comunicazione fra processi, facilitando il coordinamento delle risorse della macchina. 
### Ottimizzazione e sincronizzazione dei processi
#### Controllo dell'accesso alle risorse con semafori
Nel controllo degli accessi alle risorse condivise, i **semafori** giocano un ruolo cruciale. Esempio classico è quello del semaforo binario, in cui il processo che acquisisce il semaforo (impostandolo a "rosso") ottiene l'accesso esclusivo alla risorsa. Gli altri processi che cercano di accedervi mentre il semaforo è "rosso" si bloccano fino a quando il semaforo non viene sbloccato (impostato a "verde") dal processo che lo detiene.
#### Semafori contatori per accesso multi-processo
Esistono anche i **semafori contatori**, che consentono la'ccesso a una risposta da parte di un numero definito di processi contemporaneamente. Se, ad esempio, il contatore viene inizializzato a 5, fino a 5 processi possono accedere alla risorsa contemporaneamente. Quando il contatore raggiunge lo zero, nessun altro processo può accedervi fino a quando uno dei processi non lo rilascia. 
#### Sincronizzazione e comunicazione fra processi
Nei moderni sistemi operativi, la **memoria condivisa** e il **message passing** sono i principali metodi di comunicazione fra processi. La memoria condivisa permette inotlre a processi cooperanti di condividere informazioni attraverso un'area di memoria condivisa in RAM. Il message passing, invece, viene utilizzato quando la memoria non è condivisa e le informaizoni vengono scambiate attraverso i messaggi. 
#### Concetto di Thread nel multi-Threading
Il **multi-threading** estende il concetto di processo introducendo i **thread**, che sono flussi di esecuzione interni a un processo. Questa modalità permette l'esecuzione concorrente di parti di codice all'interno dello stesso processo. Il multi-threading è conveniente perchè consente la gestione efficiente di flussi di esecuzione concorrenti senza necessità di creare processi separati. 
#### Vantaggi del multi-threading rispetto a processi separati. 
Mentre i processi separati richiedono complessi meccanismi di cooperazione, il multi-threading offre un'alternativa più diretta per far cooperare parti diversi in un programma. Inoltre, l'uso di thread consente di sfruttare in modo più efficiente le risorse di sistema senza carico aggiuntivo necessario per la creazione di processi separati. 
#### Ottimizzazione del context switching nei processi multi-threaded
##### Problema del context switching nei processi
![[Pasted image 20240124122343.png]]
Il problema princiaple che si presenta quando si lavora con più processi è il **context switching**. Questo avviene quando un processo deve essere sospeso per dar spazio a un altro processo sulla CPU. Durante questo cambio di contesto, tutte le informazioni del processo in esecuzione devono essere salvate (in un blocco chiamato Process Control Block, o PCB), e poi ripristinate quando il processo riprende l'esecuzione. Questo processo può anche diventare inefficiente, soprattutto quando si hanno molti processi che si alternano frequentemente
##### Introduzione dei Thread
![[Pasted image 20240124122317.png]]
Per ridurre l'impatto negativo del context switching, si introduce il concetto di **thread**. Un thread è un flusso di esecuzione interno a un processo. Contrariamente ai processi tradizionali, i thread di un processo condividono di default la memoria, semplificando così l'accesso alle risorse comuni. 
##### Vantaggi dei thread
![[Pasted image 20240124122809.png]]
- **Minimizzazione del context switching**: i thread condividono la memoria, il context switching fra di essi richiede meno operazioni rispetto a context switching fra processi separati. I thread possono eseguire in modo più efficiente, riducendo anche i tempi di cambio di contesto. 
- **Accesso condiviso alla memoria**: dato che i thread condividono la stessa area di memoria, non è necessario ricorrere a meccanismi di comunicazione interprocesso complessi per scambiare le informazioni. I thread possono accedere direttamente alla memoria condivisa. 
##### Ottimizzazione nell'utilizzo di server Web Multi-threaded
![[Pasted image 20240124122952.png]]
Nel contesto di un server web che riceve numerose richieste, l'uso di un'architettura **multi-threaded** può portare a un significativo miglioramento delle prestazioni. Poichè ogni richiesta può essere gestita da un thread separato, la necessità di context switching fra processi diminuisce, consentendo al server di concentrarsi maggiormente sull'elaborazione delle richieste invece che sulla gestione dei processi. 
#### Evoluzione del Multi-Threading e utilizzo dei thread nei processi multi-core
![[Pasted image 20240124123006.png]]
##### Multi-Threading: ottimizzazione e modulazione del codice
L'uso di sistemi **multi-threaded** ha radicalmente cambiato l'approccio alla programmazione. Questo modello, che permette di eseguire più **thread** di esecuzione all'interno di un unico processo, ha diverse applicazioni pratiche e vantaggi notevoli in termini di efficienza, modularità e velocità del software. 
##### Applicazioni dei multi-threaded: contesti real-time e acquisizione dei dati
L'utilizzo dei **thread** trova impiego in molteplici scenari, fra cui le applicazioni **real time**, come il controllo di impianti fisici (es. sensori medici, meteo, astronomia) che richiedono acquisizione simultanea di dati da diverse fonti. La capacità dei thread di eseguire in parallelo consente una gestione più efficiente delle operazioni di acquisizione dati
##### Vantaggi della modularità e velocità del multi-threading
L'approccio **multi-threaded** consente non solo un livello superiore di **parallelismo** e una maggiore velocità di esecuzione, ma offre anche una maggiore **modularità** al codice. Scrivere applicazioni multi-threaded semplifica inoltre la struttura del programma, facilitando la gestione dei vari flussi di esecuzione e condivisione dei dati. 
##### Introduzione dei processori multi-core e sfruttamento dei thread
Negli anni '90, il multi-threading era principalmente uno studio teorico, ma è diventato praticamente rilevante negli anni 200, quando i **processori multi-core** sono diventati la norma. Questi processori consentono ai sistemi operativi di eseguire ogni **thread** su un core separato, permettendo così di sfruttare al massimo le risorse di calcolo della macchina. 
##### Concetto di thread e condivisione di risorse
Il **thread**, o flusso di esecuzione, rappresenta un'unità di esecuzione all'interno di un programma. Ogni **thread** condivide inoltre lo stesso spazio di memoria, consentendo la condivisione di dati fra i vari thread appartenenti allo stesso processo. Questo permette la scrittura e lettura condivisa dei dati, semplificando lo scambio di informaizoni fra i flussi di esecuzione. 
##### Vantaggi della velocità del context switching
Il **context switching** fra thread all'interno dello stesso processo è più rapido rispetto a quello fra processi separati. Il motivo sta nella condivisione dei dati e delle informaioni, che rende il passaggio da un thread all'altro meno oneroso in termini di salvataggio e ripristino delle informazioni. 
##### Thread come processi "leggeri" all'interno del processo principale
I Thread possono essere considerati come **processi "leggeri"** all'interno del processo principale. Pur vivendo all'interno di questo contesto, hanno una propria esecuzione e condivisione di risorse. Tuttavia, visto che i thread condividono molto informazioni, il passaggio fra di essi è più veloce e meno complesso rispetto ai passaggi fra processi separati. 
##### Conclusioni su impatto del multi-threading
L'adozione diffusa del multi-threading ha aperto nuove strade nella programmazione, consentendo un utilizzo più efficiente delle riosrse di calcolo dei moderni processori multi-core e una gestione più agile delle operazioni multi-threaded, contribuendo alla creazione di applicazioni più veloci e modulari. 
### Processi leggeri e pesanti: concetto di thread
![[Pasted image 20240124124342.png]]
#### Differenze fra lightweight e heavyweight Process
Per comprendere meglio il concetto di **processo leggeri e pesanti**, dobbiamo associare il termine **lightweight processo** a quello di **thread**, flusso di esecuzione separato all'interno di un processo. In contrasto, il **heavyweight process** rappresenta un processo normale, o, semplicemeente, un processo singolo. 
#### Illustrazione della differenza fra processi single-threaded e multi-threaded
![[Pasted image 20240124124408.png]]
Guardando un processo **single-threaded** si nota un unico flusso di esecuzione. Questo processo contiene inoltre tutti gli attributi comuni a un processo standard: file aperti, stack, registri e dati, ma ha un singolo flusso di esecuzione determinato da unico programma. 
Invece, osservando un **processo multi-threaded**, come ad esempio uno con tre thread, si evidenzia la condivisione dei dati e dei file fra i vari thread. Tuttavia, i registri, tra cui il program counter, e l'area dello stack rimangono separati. Lo stack, essenziale per le funzioni in esecuzione, è anche diviso fra i thread, ognunno eseguendo le proprie funzioni all'interno del proprio stack. 
##### Esempio di applicazioni Multi-threaded e Parallelismo
![[Pasted image 20240124124710.png]]
Applicazioni come Mozilla o Firefox sono esempi di browser **multi-threaded**, dove diversi thread si occupano di diverse funzioni, come il controllo dell'interfaccia utente, il salvataggio dei file su disco o controllo degli aggiornamenti del software. Anche Microsoft Word è un **editor di testo multi-threaded**, dove differenti thread gestiscono funzioni diverse, come controllo ortografico e interfaccia utente. 
![[Pasted image 20240124124800.png]]
#### Legge di Amdahl e limitazioni dell'utilizzo dei processi Multi-core
![[Pasted image 20240124124830.png]]
La **legge di Amdahl**, formulata negli anni '60, evidenzia che non tutti i programmi possono essere completamente parallelizzati. Ogni applicazione ha una parte "seriale" che non può essere divisa fra i core, limitando il beneficio dell'utilizzo di macchine **multicore** solo sulla parte parallelizzabile del programma
##### Confronto fra parte serializzabile e parallelizzabile di un programma
Se un programma ha una parte **serializzabile** pari al 50%, significa che solo metà del programma può essere parallelizzata. Se, ad esempio, una parte del programma si esegue in 100 secondi in modo sequenziale, ma solo 50 secondi possono essere parallelizzati, l'uso di una macchina con 5 core ridurrebbe il tempo solo della parte parallelizzabile a 10 secondi, senza influire sui restanti 50 secondi della parte non parallelizzabile. 
##### Legge di Amdahl e limitazioni dell'utilizzo dei processori multi-core
###### Analisi della legge di Amdahl e limiti dell'accelerazione multi-core
Se un programma di 100 secondi ha una parte seriale di 0,5 (cioè la metà, 50%) e viene eseguito su 5 core, quanto impiegherà? La parte non comprimibile, ossia 50 secondi, non può essere ridotta. Tuttavia, i restanti 50 secondi, eseguiti su 5 core, diventano 10 secondi (50 diviso 5).
Con una porzione sequenziale dello 0.5 e 5 processori, il tempo di esecuzione scende quindi dal 100% al 60%, risparmiando solo il 40% del tempo. Questa osservaizone, espressa attraverso la formula di Amdahl, indica che lo speedup (accelerazione) ottenuta usando n core è limitata dalla frazione seriale non comprimibile S e dal numero di core N. 
###### Formula di Amdahl e limitazioni nell'incremento di velocità
Amdahl dimostrò che lo speedup è sempre minore o uguale a ![[Pasted image 20231120171520.png]], dove S rappresenta la frazione seriale e n è il numero dei processori. Se un'applicazione è parallelizzabile al 75% (25% non parallelizzabile quindi) e passa da 1 a 2 processori, ottiene uno speedup di 1.6. 
###### Confronto fra speedup previsto e realizzato
L'aumento divelocità effettivo ottenuto passando da 1 a 2 core non è il doppio (speedup di 2) come ci si potrebbe aspettare, ma di 1.6. Anche passando da 1 a 4 core, lo speedup è poco più di 2. In generale, con N che tende a infinito, lo speedup massimo sarà 1/S. 
###### Frazioni sequenziali e limitazioni dello speedup
La legge di Amdahl dimostra che nonostante il numero di core cresca, lo speedup massimo ottenibile è sempre limitato dalla frazioen seriale. Questo concetto suggerisce che investire in macchine con gran numero di core non sia la soluzione ottimale. E' più vantaggioso quindi concentrarsi su aumentare la velocità dei singoli core. 
###### Parti incompressibili e limiti dello speedup
Le parti non comprimibili di un programma, come la lettura/scrittura su disco e la comunicazione, sono sequenziali e limitano lo speedup massimo ottenibile. Se la frazione sequenziale è molto piccola, lo speedup può essere notevole. Tuttavia, è necessario analizzare queste parti per determinare il potenziale di accelerazione di un programma. 
###### Thread e supporto del sistema operativo
L'utilizzo dei thread è cruciale e richiede il supporto del sistema operativo per sfruttarne appieno i vantaggi, rendendo così il processo di esecuzione più efficiente. 
### Modelli di thread e relazione fra utente e kernel
![[Pasted image 20240124125228.png]]
#### Tipologie di thread e la creazione
![[Pasted image 20240124125548.png]]
Esistono due diversi tipi di thread:
- Thread a livello utente, gestiti da programmatore
- Thread a livello di sistema, gestiti da kernel. 
La creazione dei thread a livello utente dipende dal linguaggio di programmazione utilizzato. Ad esempio, in Java, è possibile creare un thread istanziando una classe specifica. I linguaggi moderni offrono strumenti per la creazione di thread, con libreria come posix.thread, compatibile con UNIX. 
##### Thread a livello Kernel e operatività
![[Pasted image 20240124125541.png]]
A livello di Kernel, un thread è un processo leggero gestito dal CPU scheduler del sistema operativo. Praticamente tutti i sistemi operativi moderni supportano il multithreading, incluso iOS e Android per dispositivi mobili, consentendo esecuzione concorrente di applicazioni multitasking. 
##### Relazione fra thread utente e kernel
![[Pasted image 20240124125559.png]]
Esistono tre modelli possibili per la relazione fra i thread utente e quelli kernel:
- Modello 1-1, qui ogni thread utente corrisponde direttamente a un thread nel  kernel, garantendo un'equivalenza diretta
- Modello molti-a-1, implica che due o più thread utente possano essere mappati su unico thread kernel
- Modello molti a molti, permette una variazione flessibile, associando un numero variabile di thread utente a un insieme di thread kernel
##### Caratteristiche dei modelli di relazione thread-kernel
![[Pasted image 20240124125640.png]]
Il modello molti a 1 implica che molti thread a livello untente corrispodnano a unico thread nel kernel, risultato in un'esecuzione sequenziale dei thread utente, senza vera concorrenza. Questo modello è stato usato nei vecchi sistemi operativi e permetteva la scrittura di programmi multi-threaded, ma senza implementazione reale di multitasking nel sistema operativo stesso. 
##### Vantaggi e svantaggi dei modelli di relazione
![[Pasted image 20240124125730.png]]
Il modello molti a 1 presentava semplciità nell'implemntazione per il sistema operativo, ma sacrificava la concorrenza. 
Il kernel gestiva quindi un flusso unico di esecuzione, anche se i programmi potevano essere scritti come multi-threaded. 
Tuttavia, bloccando un thread per richiesta di I/O, tutti gli altri thread si bloccavano, perdendo allora l'effetto della concorrenza. 
![[Pasted image 20240124125917.png]]
#### Approccio molti a molti
![[Pasted image 20240124130012.png]]
Il modello 1-1 rappresenta una corrispodnenza diretta fra i thread utente e quelli kernel. Ogni thread a livello utente si trasforma in un thread nel kernel, permettendo allo stesso di vedere una traccia di esecuzione separata per ogni thread definito da programmatore. 
Al contrario, nel modello molti a molti, un numero fisso di thread del kernel viene mappato su un gruppo di thread utente. Se, ad esempio, ci sono 100 thread utente e solo 10 di sistema, ogni thread del kernel gestisce in media 10 thread utente, condividendo il tempo fra loro. 
##### Vantaggi e svantaggi del modello molti a molti
Questo approccio offre il vantaggio di avere un numero fisso di thread del kernel, potenzialmente uguale al numero di core della macchina, consentendo un parallelismo direttamente proporzionale alle capacità della macchina stessa. Tuttavia, quando il numero di thread utente supera il numero di thread di sistema, si verifica un sovraccarico sui thread del kernel, limitando il livello di parallelismo effettivo.
### Librerie a livello utente e kernel
![[Pasted image 20240124130200.png]]
Con l'esistenza di due tipologie di thread, si rende necessaria l'esistenza di due tipi di librerie: quelle a **livello utente** utilizzate per la programmazione e quelle a **livello di kernel** impiegate dalle macchine virtuali per gestire i thread utente. Questo principio di stratificazione si riflette, ad esempio, nella Java Virtual Machine (JVM), che utilizza librerie a livello di kernel internamente e offre librerie a livello utente all'esterno.
#### Esempi di librerie
![[Pasted image 20240124130303.png]]
Tra le diverse librerie disponibili, troviamo le **librerie di thread POSIX per Unix**, le **librerie Win64 per Windows** e le **librerie di Java**, ciascuna con un ruolo specifico e una gerarchia di utilizzo all'interno dei sistemi operativi.

