# Ottimizzazione della tabella delle pagine attraverso condivisione
## Necessità di ridurre lo spazio occupato in memoria
La gesitone delle pagine dei processi comporta anche la creazione di una tabella delle pagine per ogni processo, implicando allora un elevato consumo di spazio. Ogni tabella contiene inoltre tutte le possibili pagine del processo, anche se solo alcune sono in realtà presenti in memoria in un dato momento. 
Con l'aumentare dei processi attivi, lo spazio complessi occupato diventa significativo. 
### Soluzione: tabella delle pagine condivisa
![[Pasted image 20240128114006.png]]
L'approccio alternativo consiste anche nell'utilizzare un'unica tabella delle pagine condivisa fra i processi. 
Questa tabella memorizza inoltre coppie di valori rappresentanti il process ID e il numero di pagina. 
Ad esempio, più processi possono fare riferimento alla stessa pagina, quindi ogni coppia identifica anche la pagina rispetto al processo cui appartiene. 
![[Pasted image 20240128114808.png]]
### Vantaggi e compromessi
Questa soluzione ottimizza anche lo spazio utilizzato, ma implica una ricerca lineare all'interno della tabella condivisa per trovare il frame corrispondente a una specifica pagina di un processo. 
Sebbene si riduca lo spazio occupato, la ricerca lineare comprota anche un rellaentmaneto delle oeprazioni di accesso alla memoria. 
### Adattamenti necessari nella struttura dei dati
![[Pasted image 20240128114957.png]]
Per utilizzare questa strategia, la gestione delle pagine richiede un cambiamento nella generazione delle triplette (Process ID, numero di pagina, offset) anzichè delle coppie (Processo, Pagina). 
Questo adattamento permette inoltre l'utilizzo della cosiddetta "tabella delle pagine invertita" per individuare il frame corrispodnente alla pagina desiderata
### Chiarezza nell'implementazione
E' fondamentale che la CPU generi la coppia Process ID e numero di pagina, mentre il PID (Process ID) viene aggiunto invece dal sistema operativo. 
Questo garantisce inoltre una gestione chiara e ordinata delle informazioni. 
## Ottimizzazione della gestione della memoria attraverso segmentazione con paginazione
![[Pasted image 20240128115119.png]]
### Unione delle vantaggione modalità di gestione della memoria
Si esaminano quindi due approcci prettamente distinti: paginazione e segmentazione. Ognuno di questi presenta anche vantaggi e svantaggi chiaramente definiti
### Differenze fra paginazione segmentazione
La paginazione offre una gestione senza frammentazione interna, ma impone la crazione di moduli di memoria tutti della stessa dimensione, creando una separazione tra la visione logica dell'utente e la gestione effettiva della memoria. 
D'altra parte, la segmentazione consente la coincidenza fra la visione dell'utente e la struttura della memoria, ma l'allocazione di segmenti di dimensioni varaibili rende più complessa anche la ricerca di spazi liberi, potenzialmente causando migrazioni esterne. 
### Unire le vantaggiose caratteristiche
![[Pasted image 20240128115453.png]]
E' possibile combinare le potenzialità di entrambi i sistemi attraverso la segmentazione con paginazione. 
In questa tecnica, il programma viene suddiviso in segmenti di dimensioni variabili, corrispondenti alla logica del programma stesso. 
Tuttavia, anzichè allocare direttamente i segmenti in memoria, questi vengono divisi ulteriromente in base e poi allocati. 
Questo permette di semplificare l'allocazione delle pagine mantenendo la visione unitaria del segmento. 
### Tecnica della segmentazione con paginazione
Questa idea, utilizzata comunemente oggi, è stata introdotta dal sistema operativo Multics, derivato dal sistema UNIX. I segmenti vengono realizzati tramite un insieme di pagine, richiedendo la gestione di una tabella dei segmenti e una tabella delle pagine. 
Ogni indirizzo si compone quindi di una coppia SD (segmento, offset di segmento)
Il processo di accesso alla memoria coinvolge l'uso del Segmentable Base Register (STBR) che indica l'indirizzo di base della tabella dei segmenti per un dato processo. 
Combinando l'indirizzo di base dei segmenti con il segmento stesso, si accede alla tabella dei segmenti, ottenendo informazioni sulle pagine in cui è diviso il segmento stesso.
In questo modo, la gestione della memoria con la segmentazione con paginazione permette di sfruttare le peculiarità di entrambi i metodi, consentendo allora una gestione più flessibile ed efficiente della memoria. 
### Traduzione da indirizzo logico a fisico tramite segmentazione con paginazione
![[Pasted image 20240128120301.png]]
#### Conversione dell'indirizzo logico nella locazione fisica
La gestione della memoria richiede la conversione dell'indirizzo logico del processo nella posizioen fisica di memoria
Attraverso la segmentaizone con paginazione, questo processo di traduzione è reso possibile
#### Utilizzo della tabella dei segmenti e delle pagine
Un segmento, suddiviso in pagine di dimensioni variabili, richiede anche consultazione di una tabella per individuare la locazione delle pagine stesse. 
La tabella dei segmenti, nel caso della segmentazione con paginazione, contiene la lunghezza del segmento e un puntatore alla tabella delle pagine che elenca gli indirizzi di ciascuna pagine all'interno del segmento
#### Traduzione dell'indirizzo logico
Consideriamo un esempio con un segmento S3 e un'indirizzo logico D uguale a 300 all'interno di un segmento lungo 1000, suddiviso in pagine da 200. 
Per individuare allora la posizione reale all'interno delle pagine, dividiamo D per lunghezza delle pagine. 
Il risultato ci indica infine il numero della pagina, mentre il resto fornisce la posizione all'interno della pagina stessa. 
Ad esempio, se D è 700 in un segmento lungo 1000 e le pagine sono da 200, la divisione ci dà 3 come numero di pagina, e 100 come posizione all'interno della pagina. 
#### Conversione degli indirizzi logici in fisici tramite segmentaizone paginata
##### Individuazione della locazione fisica tramite segmentazione paginata
La conversione degli indirizzi logici in indirizzi fisici è essenziale per gestione della memoria. Attraverso segmentazione pagianta, questo processo diventa più chiaro. 
##### Utilizzo delle tabelle dei segmenti e delle pagine
Le tabelle dei segmenti e delle pagine giocano ruolo fondamentale nella segmentazione paginata. 
La tabella dei segmenti contiene informazioni sul segmento, mentre il puntatore nella tabella porta a posizione delle pagine all'interno del segmento
##### Conversione degli indirizzi logici in fisici
Il metodo per individuare la posizione fisica di un indirizzo logico coinvolge la divisione dell'indirizzo logico per la lunghezza della pagina. Questa operazione fornisce il numero di pagina e il relativo spiazzamento all'interno della pagina.Ad esempio, se l'indirizzo logico è 700 e la lunghezza della pagina è 200, il risultato della divisione è 3 (numero di pagina) e il resto è 100 (spiazzamento all'interno della pagina).
##### Utilizzo dell'indice di pagina
L'indice di pagina si somma poi all'indirizzo base della tabella delle pagine per individuare la locazione esatta della memoria. 
Ogni segmento ha inoltre tabella delle pagine, e sua struttura è fondamentale per funzionamento dei moderni processi, come quelli dalla famiglia Intel a partire dal Pentium. 
![[Pasted image 20240128121127.png]]
#### Memoria virtuale e gestione della memoria tramite paginazione e segmentazione
![[Pasted image 20240128121522.png]]
##### Ottimizzazione dell'accesso alla memoria
L'hardware svolge un ruolo cruciale nell'efficienza dell'accesso alla memoria attraverso meccanismi di segmentaizone e paginazione. 
Questa operazione, esternalizzata rispetto alla CPU, evita rallentamenti nel processo di traduzione degli indirizzi. 
##### Vantaggi della segmentazione e paginazione
L'uso combinato di segmentazione e paginazione consente una visione modulare del programma, con segmenti di dimensioni variabili dalla prospettiva del software e pagine di dimensione fissa dal lato della memoria. 
Ciò si traduce anche in allocazione agevole delle pagine e minimizza anche la frammentazione della memoria
##### Memoria virtuale e condivisione della RAM
![[Pasted image 20240128122055.png]]
La segmentazione e la paginazione, particolramente utili anche nella gestione della memoria virtuale, separano la percezione della memoriadisponibile anche da parte dei processi dalla memroia fisica effettiva. 
I processi credono di non aver accesso a tutta la RAM, ma in realtà condividono una porzione di memoria
##### Approcci alla memoria virtuale
L'implementazione della memoria virtuale coinvolge la gestioen dinamica del carico del programma in memoria. 
Si carica solo la parte del programma necessaria in un dato momento, ottimizzando anche l'utilizzo della memoria
##### Segmentazione su richiesta e paginazione su richiesta
L'approccio di segmentazione su richiesta carica i segmenti quando necessario, mentre la paginazione su richiesta gestisce il caricamento delle pagine in RAM o dal disco. 
La CPU genera anche indirizzi basati sull'esecuzione del programma, ma la presenza delle pagine in memoria può variare. 
##### Gestione dei page fault
![[Pasted image 20240128122258.png]]
Il page fault si verifica quando un indirizzo è valido ma la pagina corrispondente non è in memoria. 
Questo richiede allora il trasferimento della pagina dal disco alla RAM. 
Se lo spazio in memoria è pieno, si pone la questione dello scheduling, ovvero quale pagina eliminare per far spazio a quella richiesta. 
La memoria virtuale, gestita anche da segmentaizone e pagianzione, ottimizza anche l'utilizzo della memoria condivisa fra i processi, assicurando allora accesso efficeinte e gestione dinamica dello spazio disponibile in ram. 
#### Sostituzione delle pagine e gestione dei page fault
![[Pasted image 20240128122906.png]]
##### Ottimizzazione dello spazio di memoria
Quando una pagina deve essere inserita ma lo spazio è limitato, la scelta di quale pagina sostituire risulta fondamentale. 
diverse logiche, in realtà, possono essere adottate: l'uso di una logica FIFO (first in, first out), la rimozione di una pagina non immediatamente necessaria o la scelta di quelle meno utilizzate di recente. 
##### Impatto delle scelte sulla prestazione
La scelta errata nella sostituzione delle pagine può influenzare la performance future. rimuovere una pagina necessaria in un futuro prossimo causa un problema immediato, evidenziando l'importanza di una selezione occultata delle pagine da cacciare. 
##### Condizioni per il page fault
Il page fault si verifica quando si accede a una pagina che non risiede attualmente in memoria RAM, ma è presente nel disco. 
Questo si risolve allora caricando la pagina richiesta in RAM, con l'opzione di sostituire pagine se tutti i frame sono occupati
##### bit id validità e identificazione delle pagine in memoria
![[Pasted image 20240128123040.png]]
I bit di validità nella tabella delle pagine indicano se una pagina è rpesente in memoria o meno. 
Se il bit è zeor, la pagina non è in RAM, innescando così una page fault. 
La traduzione degli indirizzi usando la tabella delle pagine rileva la mancanza della pagina in memoria e richiede il suo caricamento. 
##### Gestione dei processi e sostituzione delle pagine
![[Pasted image 20240128123524.png]]
Nei cicli di vita dei processi, alcune pagine possono essere temproaneamente spostate dal disco alla RAM e viceversa. 
Quando la CPU richiede l'accesso a una pagina assente in RAM, la gestione dei page fault entra in gioco, richiedendo allora il caricamento della pagina mancante. 
##### Ottimizzazione del caricamento delle pagine
Il caricamento delle pagine può coinvolgere non solo singole pagine, ma anche gruppi di pagine. 
La necessità di spazio determina anche la rimozione di pagine dalla RAM per far spazio a quelle richieste, operazione fondamentale per garantire corretto funzionamento dei programmi. 
#### Gestione dei page fault e sostituzione delle pagine
![[Pasted image 20240128123642.png]]
![[Pasted image 20240128123756.png]]
##### Descrizione del processo di accesso alla memoria
Si esplora quindi il concetto di paginazione utilizzando un esempio di un programma con 8 pagine, ma solo 4 attualmente presenti in RAM: pagina 0, 2 e 5. 
La tabella delle pagine evidenzia infine le pagine presenti in RAM con bit di validità pari a 1, mentre le altre risiedono sul disco
##### Gestione del caricamento delle pagine mancanti
Se si accede a una pagina non in RAM, si scatena un page fault. Si deve recuperare la pagina mancante del disco, caricarla in una frame libero della RAM, aggiunrare la tabella delle pagine e riavviare anche l'operazione che ha generato il page fault. 
##### Dettaglio dei passi per gestione dei page fault
Il processo di gestione dei page fault richiede vari controlli, inclusa anche la verifica della validità della pagina nello spazio degli indirizzi. 
Se necessario, si cercherà anche un frame libero nella RAM, si carica la pagina, si aggiurna la tabella e si riprende l'operazione interrotta
##### Riesecuzione delle operazioni fallite
Dopo il caricamento di una pagina mancante, l'istruzione interrotta a causa del page fault viene rieseguita. 
Questo garantisce anche il completamento dell'operazione una volta che la pagina richiesta è stata caricata con successo
##### Procedura di esecuzione dell'operazione load
L'esecuzione di un'operazione di caricamento comporta anche la gestione dei page fault, recupero della pagina mancante dal disco, suo caricamento in RAM, l'aggiornamento della tabella delle pagine e la ripetizione dell'istruzione interrotta. 
#### Ottimizzazione delle prestazioni e gestione dei page fault
##### Implicazione della paginazione su richiesta
La paginazione su richiesta offre un approccio semplice, ma le implicazioni operative richiedono un'analisi approfondita delle prestazioni. 
Valutiamo quidni le prestazioni anche considerando la probabilità di page fault (P), che rappresenta la probabilità che una richiesta di pagina non trovi la pagina desiderata in memoria
##### Calcolo del tempo effettivo di accesso
Il tempo effettivo di accesso a una pagina è calcolato considerando il tempo di accesso in RAM (TMA) e il tempo di gestione del page fault (TPF). Il valore di P e i tempi TMA e TPF influenzano direttamente il tempo effettivo di accesso a una pagina.
##### Analisi numerica delle prestazioni
![[Pasted image 20240128125117.png]]
Un esempio numerico illustra come la probabilità di page fault influenzi significativamente le prestazioni. Se il P è elevato, anche solo 0,4, il tempo medio di accesso alla RAM può aumentare considerevolmente, rallentando le prestazioni del computer.
##### Riduzione dei page fault: approcci e strategie
![[Pasted image 20240128125322.png]]
L'obiettivo è minimizzare i page fault. Due approcci principali sono aumentare la RAM per ridurre la probabilità di page fault e sviluppare algoritmi di sostituzione delle pagine efficaci per ridurre i page fault anche con una quantità fissa di RAM.
##### Sostituzione delle pagine per ottimizzare le prestazioni
Il processo di sostituzione delle pagine, coinvolgendo swap out e swap in tra RAM e disco, mira a ridurre complessivamente i page fault nel periodo di osservazione. Riducendo i page fault, si migliora il tempo effettivo di accesso alla memoria.
### Gestione dei page fault e algoritmi di sostituzione delle pagine
#### Ottimizzazione del movimento dei dati fra RAM e disco
La gestione dei dati tra RAM e disco include la possibilità di spostare pagine dalla memoria al disco senza effettuare una scrittura effettiva sul disco. Se una pagina è già sul disco e non è stata modificata, può essere rimossa dalla RAM senza la necessità di una nuova copia sul disco.
#### Utilizzo del "Dirty Bit" per monitorare le modifiche
![[Pasted image 20240128125504.png]]
Un "dirty bit" viene utilizzato per tenere traccia delle modifiche alle pagine in memoria. Se una pagina non è stata modificata dalla sua ultima scrittura sul disco, il bit rimane a zero, indicando che la pagina è stata solo letta ma non modificata.
![[Pasted image 20240128125512.png]]
![[Pasted image 20240128125617.png]]
#### Strategie per ottimizzare le operazioni di sostituzione delle pagine
![[Pasted image 20240128125641.png]]
Esistono pagine, come quelle di solo lettura o dati statici non modificati, che possono essere rimosse dalla RAM senza richiedere una scrittura aggiuntiva sul disco. Questa ottimizzazione consente di ridurre la pressione sul disco.
#### Seleizone della pagina da sossituire 
Quando è necessario sostituire una pagina in memoria, se non si torva un frame libero, viene seleizonato euna "vittiam", ossia la pagina che verrà rimossa per fare spazio a una nuova. 
L'oepraizone coinvolge allora lo sposstamento della vittima sul disco e il caricamento della nuova pagina nella RAM. 
#### Algoritmi di sostituzione delle pagine: FIFO, ottimale e LRU
![[Pasted image 20240128125935.png]]
Fra gli algoritmi principali, l'algoritmo ottimale è considerato il migliore in temrini di prestaizoni ottimali. 
Tuttavia, richiede anche la conoscenza del futuro, rendendo la sua implementazione difficile nella pratica. Altri algoritmi come FIFO e LRU sono meno efficienti ma più pratici in situazioni reali. 
#### Algoritmi di sostituzione delle pagine e stringhe di richieste
##### Relazione fra il numero di frame e il numero di page fault
Nel contesto degli algoritmi di sostituzione delle pagine, è fondamentale consideerare la relazione fra il numero di frame disponibili in memoria e il numero di page fault che si verificano durante l'esecuzione di un programma. 
##### Stringa di richieste e gestione delle pagine
Una stringa di richieste rappresenta l'ordine delle pagine necessarie per l'eseucizone di un programma nel tempo, mostrando anche la sequenza in cui sono richieste le pagine senza considerare l'offset. 
Ciò è cruciale percheè il caricamento delle pagine in memoria avviene a livello di pagina, non di singole celle di memoria. 
##### Relazione fra il numero di frame e i page fault
Generalmente, all'aumentare del numero di frame disponibili in memoria, si osserva una diminuzione dei page fault e viceversa. Un numero ridotto di frame può portare a un maggior numero di page fault durante l'esecuzione di un programma.
##### Algoritmi di sostituzione delle pagine: FIFO
![[Pasted image 20240128130227.png]]
L'algoritmo FIFO (First In, First Out) sostituisce la pagina più vecchia quando è necessario caricare una nuova pagina in memoria. In un contesto di sostituzione locale, dove un processo ha un numero limitato di frame assegnati, la politica FIFO opera eliminando la pagina che è stata caricata per prima.
##### Esempio di applicaizone dell'algoritmo FIFO
Supponendo di avere tre frame disponibili e una stringa di richieste, l'algoritmo FIFO sostituirà la pagina più vecchia per fare spazio a una nuova quando tutti i frame sono occupati. Ad esempio, se si richiede la pagina 4 e i tre frame sono già utilizzati, la pagina 4 sostituirà la pagina che era stata caricata per prima, seguendo il principio del FIFO.
#### Analisi degli algoritmi di sostituzione delle pagine
##### Effetti del numero di frame sui page fault
Esaminando la dinamica della sostituzione delle pagine in base al numero di frame disponibili in memoria, osserviamo come questo numero influisca sul numero di page fault generati durante l'esecuzione di un programma.
##### Anomalia di Belady: aumento anomalo dei page fault
![[Pasted image 20240128130520.png]]
L'anomalia di Belady, una deviazione dal comportamento atteso, è un fenomeno in cui l'aumento del numero di frame non corrisponde a una diminuzione dei page fault, bensì produce un aumento di questi ultimi. Questo comportamento atipico non è la norma e solitamente l'aumento dei frame dovrebbe ridurre i page fault. Tuttavia, in circostanze eccezionali, come l'utilizzo dell'algoritmo FIFO, si può osservare un aumento dei page fault all'aumentare del numero di frame disponibili.
##### Esempi pratici: anomalie di Belady con algoritmo FIFO
Attraverso esempi pratici con l'algoritmo FIFO e variazioni del numero di frame, possiamo evidenziare questa anomalia. In situazioni specifiche, l'aumento dei frame può innescare un aumento anziché una diminuzione dei page fault, un comportamento anomalo che non si verifica con tutti gli algoritmi di scheduling.
##### Effetti grafici: andamento dei page fault in base ai frame
Graficando il numero di page fault rispetto al numero di frame, durante l'esecuzione di una stringa di richieste e l'applicazione dell'algoritmo FIFO, è possibile osservare questa particolare tendenza. In alcuni casi, l'aumento dei frame può portare a un aumento anziché una diminuzione dei page fault, una situazione non comune ma rilevante quando si esamina il comportamento dei sistemi di gestione della memoria.
##### Conclusioni e prospettive future
Nonostante l'anomalia di Belady, che può presentarsi in situazioni specifiche con l'algoritmo FIFO, generalmente l'aumento dei frame dovrebbe ridurre i page fault, conformemente al comportamento atteso. Ciò dimostra come la gestione dei frame disponibili possa influenzare significativamente le prestazioni del sistema di gestione della memoria.
NB, l'esempio utilizzato è in realtà stato costruito per dimostrare l'anomalia di Belady, non rappresenta infatti la norma e non si verifica con tutti gli algoritmi di scheduling. 