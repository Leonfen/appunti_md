# Segmentazione: organizzazione dei programmi
![[Pasted image 20240127152026.png]]
La segmentazione in architetture di calcolo non alloca il programma in modo contigue all'interno della memoria. Piuttosto, lo divide in diversi segmenti, ciascuno con una sua dimensione specifica. 
Si affrontano quindi due problemi princiapli:
- Trovare lo spazio adatto per i segmenti
- Ricordare costantemente la posizione dei singoli segmenti
## Indirizzamento in segmenti
![[Pasted image 20240127152256.png]]
A differenza dell'allocazione contigua che usa i singoli numeri come indirizzi logici, la segmentazione richiede invece diversa rappresentazione degli indirizi. 
Ogni indirizzo in un segmento richiede inoltre due coordinate: 
- Numero del semgneto di rifeimento
- Posizione relativa all'interno del segmento, chiamata "offset"
Il concetto espresso è cruciale: ogni semgneot inizia infatti da 0 e le sue celle interne sono numerate consecutivamente fino alla lunghezza del segmento meno 1
## Generazione degli indirizzi in segmenti
Il compito di generare queste coppie di indirizzi non è del programmatore, ma del complitaroer. 
Quando quindi scriviamo un programma, il compilatore divide il codice in segmenti come main, moduli o funzioni. 
Ogni segmento ha inoltre proprio numero e le istruzioni all'interno vengono anche numerate da 0 a n-1, con numero di segmento diverso per i diversi segmenti. 
### Traduzione degli indirizzi bidimensionali
L'indirizzamento bidimensinoale (numero di segmento, offset) richiede una traduzione in un unico indirizzo lineare, perchè la memoria è, alla base, un array. 
La soluzione è quidni la tabella dei segmenti: la tabella, compste da righe corrispondenti ai segmenti del programma, traduce l'indirizzo bidimensionale (segmento, offset) in un indirizzo lineare, rappresentato dal singolo numero della memoria. 
#### Tabella dei segmenti: strumento di traduzione
![[Pasted image 20240127152733.png]]
La tabella dei segmenti è composta da righe corrispondenti ai segmenti del programma. 
Ogni riga contiene quindi due numeri:
- Indirizzo di base
- Indirizzo limite
I due parametri consentono anche di tradurre gli indirizzi bidimenisonali in un formato lineare, semplificando così l'accesso alla memoria.
#### Traduzione degli indirizzi bidimensionali in indirizzi lineari
![[Pasted image 20240127152854.png]]
Nell'ambito delle architetture di calcolo, la trasformazione degli **indirizzi bidimensionali** (S e D) in un singolo indirizzo della memoria è cruciale. Questo processo coinvolge la consultazione della **tabella di indirizzi** per individuare il segmento corrispondente al numero S e rilevare i valori di base e limite.
#### Verifica e calcolo dell'indirizzo assoluto
Una volta trovato il segmento in base al numero S, la verifica si concentra sullo spiazzamento (D). Il limite indica la dimensione massima del segmento, mentre la base rappresenta il punto di inizio del segmento stesso. È cruciale assicurarsi che lo spiazzamento sia minore del limite per evitare accessi a posizioni non esistenti nel segmento.
##### Calcolo dell'indirizzo assoluto: base più offset
Per calcolare l'indirizzo assoluto, si effettua una semplice somma tra il valore di D (lo spiazzamento) e il valore della base, che indica l'inizio del segmento. Questo processo genera l'indirizzo assoluto all'interno del segmento, fornendo il punto esatto corrispondente all'indirizzo bidimensionale.
#### Ruolo della tabella dei segmenti
![[Pasted image 20240127154312.png]]
La **tabella dei segmenti** svolge un ruolo fondamentale nel processo di traduzione. Essa fornisce la base di partenza per ogni segmento identificato dal numero S. Questa tabella contiene informazioni su dove inizia ciascun segmento, facilitando così la traduzione degli indirizzi bidimensionali in indirizzi lineari.
#### Organizzazione della tabella dei segmenti
La tabella dei segmenti è strutturata con righe corrispondenti ai segmenti del programma. Ogni riga indica il numero del segmento e l'indirizzo di base, fornendo un quadro completo degli spazi di memoria occupati dai vari segmenti del programma.
##### Conclusione: traduzione degli indirizzi bidimensionali
La trasformazione degli indirizzi bidimensionali in indirizzi lineari è essenziale per l'accesso ai dati nella memoria. Questo processo di traduzione, svolto mediante la consultazione della tabella dei segmenti, consente di individuare in modo preciso le posizioni nella memoria fisica, garantendo un corretto accesso alle celle di memoria all'interno dei segmenti.
### Localizzazione e accesso ai segmenti in memoria
La tabella dei segmenti svolge un ruolo fondamentale nel determinare la posizione di ogni segmento nella memoria. Questo strumento, inoltre, ci permette di individuare facilmente la collocazione dei diversi segmenti, fornendo poi informazioni chiave come l'intervallo di memoria in cui si trovano. 
#### Accesso ai segmenti mediante la tabella
Per accedere a un segmento specifico, come il segmento 2, ci affidiamo anche alla tabella dei segmenti. 
La tabella fornisce l'intervallo di memoria corrispondente al segmento desiderato, consentendo di individuare agevolmente la sua collocazione esatta all'interno della memoria. 
#### Navigazione all'interno dei segmenti
Una volta individuato il segmento desiderato, accedervi è anche un processo di navigazione diretto all'interno della memoria. 
Ad esempio, se si vuole raggiungere l'istruzione numero 10 all'interno di un segmento, basta spostarsi di sole 10 unità dall'inizio del segmento stesso. 
#### Segmentazione: soluzione alla frammentazione esterna
![[Pasted image 20240127154745.png]]
La segmentaziione, sebbene introduca una complessità superiore rispetto all'allocazione continua, affronta efficacmente il problema della frammentazione esterna. 
Suddivide un programma in più parti, semplificando la ricerca di spazi addatti per ospitare i vari segmenti. 
#### Rilocazione e condivisione dei segmenti
La segmentaizone supporta la rilocazione dinamica dei segmenti, consentendo loro spostamento da un punto all'altro della memoria. 
Inoltre, permette anche la condivisione di segmenti tra diversi programmi, ottimizzando l'utilizzo delle risorse di memoria. 
#### Problemi residui nell'allocazione dei segmenti
Tuttavia, l'allocazione di un segmento richiede ancora la ricerca di uno spazio libero sufficiente per ospitarlo.
L'utilizzo di tecniche come first fit o best fit mira a trovare spazi adeguati, riducendo la frammentazione esterna ma non eliminandola completamente. 
#### Gestione della memoria e sicurezza
![[Pasted image 20240127155244.png]]
La tabella dei segmenti può inoltre contenere informazioni aggiuntive, come il **bit di validità**, che indica se un segmento è attualmente in memoria. 
Questo elemento contribuisce a garantire la correttezza delle operazioni di accesso ai segmenti. 
##### Conclusioni sulla segmentazione
La segmentazione, sebbene affronti la frammentazione esterna in modo anche più efficace rispetto all'allocazione continua, presenta sfide nell'allocazione e nella gestione dei segmenti, mantenendo conmuqneu un approccio flessibile e ottimizzando l'utilizo della memoria. 
#### Segmentazione e gestione dei privilegi
La **tabella dei segmenti** non solo definisce la collocazione dei segmenti in memoria ma include anche informazioni sui privilegi. Questi attributi definiscono inoltre le capacità di accesso a un segmento, consentendo, ad esempio, la sola lettura o l'esecuzione
#### Allocazione dinamica e problemi associati
I segmenti, a differenza delle pagine, hanno anche dimensioni variaibli, creando quindi la necessità di un'**allocazione dinamica** in memoria. Questo implica la ricerca dinamica di spazi liberi per ospitare i segmenti, contrariamente alla paginazione, che utilizza pagine in dimensione fissa. 
#### Condivisione di segmenti e utilizzo di programmi identici
![[Pasted image 20240127155659.png]]
Quando più istanze di un programma, come due editor di documenti, lavorano su documenti separati, la **condivisione di codice** è pratica comune. Il codice dell'editor, inoltre, identico in entrambi i programmi, viene caricato una sola volta in memoria, mentre le aree dati relative ai documenti sono separate. 
#### Gestione della memoria tramite tabelle dei segmenti
Ciascun programma possiede inoltre la propria **tabella dei segmenti** che definisce la disposizione dei segmenti in memoria. 
Ad esempio, un semgento identificato come segmento 0 avrà le stesse informazioni di entrambe le tabelle dei segmenti dei programmi. 
# Introduzione alla paginazione e problematiche risolte
La **paginazione** emerge come soluzione alla frammentazione esterna associata alla segmentaizone. 
Suddivide inoltre la memoria in pagine di dimensione fissa, evitando così la frammentazione esterna ma generando così una piccola frammentazione interna dovuta alle dimensioni variabili dei programmi. 
## Differenze fra segmentazione e paginazione
Mentre la segmentazione riflette una visione modulare del programma, la paginazione suddivide la memoria in **partizioni fisse**, risolvendo così la frammentazione esterna ma presentando alcune problematiche legate alla gestione delle pagine. 
![[Pasted image 20240127161321.png]]
## Sfide della paginazione e benefici della segmentaizone
Sebbene la paginazione risolva la frammentazione esterna, introduce anche nuove sfide legate alla gestione delle pagine di dimensione fissa. 
D'altra parte, la segmentazione rappresenta una visione più **naturale e modulare** del programma. 
## Analisi delle tecniche di gestione della memoria
Mentre la segmentazione riflette la natura modulare del software, la paginazione offre una soluzione più diretta alla frammentazione esterna, introducendo però alcune problematiche legate alle dimensioni fisse delle pagine.
## Organizzazione tramite paginazione e indirizzi logici
Nell'ambito della **paginazione della memoria**, l'organizzazione delle pagine è cruciale. 
Un esempio: se abbiamo una pagina lunga 1000 e una memoria principale lunga 200, il processo principale deve anche essere suddiviso in tre pagine. 
L'indirizzamento logico, però, cambia: non basta più un semplice numero di segmento seguito dalla posizione di distribuzione, poichè all'interno dello stesso modulo possono esserci anche più pagine. 
## Differenze fra segmentazione e paginazione
La **traduzione del programma** in uno schema paginato è più complessa rispetto alla segmentaizone. 
Fortunatamente, questa complessità è gestita dal compilatore, garantendo che lo spazio logico degli indirizzi associati a un programma rimanga comunque invariato e non necessariamente contiguo. 
### Concetto di frame e paginazione della RAM
![[Pasted image 20240127161523.png]]
La **memoria** viene divisa in **frame**, blocchi di dimensioni identiche in cui sono collocate le pagine. 
I processi, come A e B, costituiti da pagine (A0, A1, B0, B1, B2), possono essere assegnati anche a qualsiasi posizione o ordine all'interno dei frame, incluso lo spazio vuoto per pagine non attualmente allocate. 
### Gestione degli indirizzi nella paginazione
![[Pasted image 20240127161723.png]]
Analogamente alla segmentazione, nella **paginazione**, si utilizzano **indirizzi bidimensionali** composti dal numero di pagina e dall'offset. 
Ogni processo ha inoltre la sua **tabella delle pagine**, che trasforma il numero di pagina in un indirizzo di base, sommandolo poi all'offset per ottenere l'indirizzo finale. 
### Struttura degli indirizzi logici e fisici
![[Pasted image 20240127161846.png]]
Gli **indirizzi logici** sono costituiti da due parti:
- Numero di pagina
- Offse
Entrambi questi numeri sono inoltre divisibili in bit n e m-n, rispettivamente. 
Modificando allora n, la dimenisone della pagine varia, influenzado anche la quantità di pagine e loro grandezza: all'aumentare di n, diminuiscono anche il numero di pagine e la grandezza di ciascuna e viceversa. 
#### Relazione fra n, pagina e numero di pagina
Modificare n, il numero di bit utilizzati per l'offset, **influenza direttamente** la grandezza delle pagine: un n più grande implica anche una maggiore capacità per l'offset e, quindi, pagine di dimensioni maggiori, riducendo di conseguenza il numero totale di pagine disponibili
#### Compensazione fra n e numero di pagine
La scelta della dimensione delle pagine (n bit per l'offset) implica una compensazione tra il numero di pagine disponibili e la dimensione di ciascuna pagina. Un valore più elevato di n consente un maggior numero di pagine, mentre un valore più basso riduce la dimensione delle pagine, fornendo maggiore flessibilità nella gestione della memoria.
#### Gestione dinamica della memoria con paginazione
![[Pasted image 20240127162613.png]]
La **paginazione** rappresenta una soluzione efficace per la gestione dinamica della memoria nei sistemi operativi moderni. Questa tecnica, ampiamente adottata, offre un approccio flessibile alla suddivisione della memoria in pagine di dimensione uniforme, semplificando il processo di allocazione e garantendo un efficiente utilizzo degli spazi disponibili.
### Traduzione degli indirizzi logici con pagina e offset
La traduzione degli indirizzi logici bidimensionali in indirizzi fisici monodimenisonali avviene attraverso una tabella specifica: la **tabella delle pagine**. 
Gli indirizzi logici sono generati in forma di coppia (p, d), dove p rappresenta il numero di pagina e d è l'offset all'interno della pagina. 
La tabella delle pagine fornisce inoltre indirizzo di base del frame (f) associato al unmero di pagina. 
#### Mapping fra processi e frame
Il sistema operativo gestisce attentamente l'attività di **mapping** tra processi e frame. Ogni processo possiede la propria **tabella delle pagine**, consentendo al sistema operativo di tenere traccia di quale frame sia associato a ciascun processo. Ciò facilita la gestione degli spazi liberi in memoria e garantisce un'allocazione efficiente durante l'arrivo di nuovi processi.
#### Dinamismo della paginazione e tabella dei frame
![[Pasted image 20240127163012.png]]
La **dinamicità** della paginazione richiede la gestione accurata della **tabella dei frame**. Questa tabella, unica per l'intero sistema, indica quali frame siano liberi e quali siano assegnati a specifici processi. Il sistema operativo, attraverso questa tabella, è in grado di rispondere alle richieste di nuovi processi, allocando dinamicamente spazi in memoria.
##### Esempio pratico: allocazione di frame per un nuovo proceso
![[Pasted image 20240127163149.png]]
Supponiamo che alcuni frame siano liberi (14, 13, 18, 20, 15) e che un nuovo processo richieda l'allocazione di quattro pagine (0, 1, 2, 3). Il sistema operativo assegna le pagine ai frame disponibili, aggiornando la tabella delle pagine del nuovo processo. In questo modo, si ottiene un'allocazione efficiente della memoria.
![[Pasted image 20240127163300.png]]
##### Interazione fra scheduling della CPU e paginazione
L'utilizzo della paginazione implica un'interazione più complessa tra **scheduling della CPU** e gestione della memoria. Ogni cambio di contesto (context switch) comporta la gestione delle tabelle delle pagine, introducendo un leggero overhead in termini di tempo. Tuttavia, la paginazione offre vantaggi significativi nella gestione dinamica della memoria.
##### Considerazioni su context switch e ottimizzazione
Il **context switch**, influenzato dalle attività connesse alla paginazione, richiede una pianificazione attenta. L'ottimizzazione di questa interazione è essenziale per garantire un funzionamento efficiente del sistema, minimizzando il tempo perso durante i cambi di contesto.
#### Gestione della memoria con paginazione
![[Pasted image 20240127164019.png]]
La **paginazione** si presenta quindi come una soluzione alle sfide dell'allocazione contigua. 
Tuttavia, se da un lato risolve queste problematiche, dall'altro introduce un certo **overhead**. 
Questo, sebbene in parte compensato, sorge a causa delle operazioni di traduzione eseguite a livello hardware, incorportao nella scheda madre sel sistema.
#### Ruolo critico delle tabelle delle pagine
L'analisi delle **tabelle delle pagine** direttamente in memoria risulta essere fondamentale per efficienza del processo di paginazione.
Rappresentae come array nel kernel, ciascuna tabella è anche associata ad un processo. 
Ne deriva quindi che ogni **process control block PCB** contiene un puntatore alla tabella delle pagine del rispettivo processo
#### Struttura e funzione delle tabelle delle pagine
![[Pasted image 20240127164152.png]]
La **tabella delle pagine** agisce come una mappatura dei frame di memoria. Questo array, sebbene non sia contenuto direttamente nel PCB, è essenziale per la gestioen dello stato del processo, incluendo allora i registri e altre informazioni.
OGni processo richiede inoltre il proprio puntatore alla tabella delle pagine per garantire un'adeguata gestione della memoria
#### Elaboraizone hardware delle operazioni di paginazione
Va sottolineato che le **operazioni di traduzione** sebbene essenziali, non sono eseguite direttamente dal sistema operativo, ma piuttosto da hardware integrato nella scheda madre. 
La caratteristica contribuisce anche a rendere più efficienti le operazioni di paginazione. 
#### Interfaccia fra Kernel e processi
L'interfaccia fra le **tabelle delle pagine** ed i singoli processi avviene attraverso i PCB, evidenziando di questo modo l'improtanza di qeusta struttura dati nel garantire un'efficiente gestione della memoira per ciascun processo. 
### Struttura e funzionamento delle tabelle delle pagine
Le **tabelle delle pagine** giocano un ruolo fondamentale nel processo di trasduzione degli indirizzi logici in indirizzi fisici. 
Ogni processo è inoltre associato a una propria tabella delle pagine, che viene indirizzata attraverso il **PCB (process control block)** del processo stesso. 
L'accesso a queste tabelle richiede anche due informaizoni chiave:
- **PTBR (Page Table Base register)**: fornisce l'indirizzo base della tabella delle pagine, indicando anche dove inizia la tabella della RAM
- **PTLR (Page Table Length Register)**: definisce la lunghezza della tabella, anche adattandosi al numeor di pagine utilizzate dal programma. 
  Si noti qui come la dimensione della tabella vari a seconda delle esigenze del programma stesso
### Processo di traduzione degli indirizzi
Per tradurre un **indirizzo logico in un indirizzo fisico**, è necessario attraversare la tabella delle pagine. 
Questo processo comporta anche un doppio passaggio: prima si accede al PTBR per trovare la tabella, poi si trova la riga corrispondente alla pagina così da individuare l'indirizzo di base o il segmento. 
#### TLB: strumento di ottimizzazione
![[Pasted image 20240127165218.png]]
Per ovviare alla complessità del doppio passaggio, si utilizza una struttura simile al **caching** chiamata **TLB (Translation Lookaside Buffer)**. Il TLB funge da registro associativo, consentendo di individuare rapidamente la traduzione di una pagina nel corrispondente frame, senza dover passare attraverso la tabella delle pagine.
##### Efficienza nell'accesso alla memoria
![[Pasted image 20240127165338.png]]
Analogamente al concetto di caching, il TLB si basa su un sistema di buffering che memorizza temporaneamente le traduzioni delle pagine, ottimizzando gli accessi futuri alla memoria. Tuttavia, il TLB contiene solo un sottoinsieme delle pagine, e se una pagina non è presente, si deve ricorrere alla tabella delle pagine per il percorso standard.
##### Riflessi sull'architettura di traduzione degli indirizzi
Introdurre l'**architettura basata su TLB e TLP** modifica il processo di traduzione degli indirizzi. Si adotta un approccio iniziale di ricerca nella TLP per determinare se una pagina è presente. Se sì, si ottiene direttamente il numero di frame, altrimenti si segue il percorso standard attraverso la tabella delle pagine.
### Valutazione dell'architettura basata su TLP
![[Pasted image 20240127165622.png]]
L'**efficacia** di un'architettura basata su **TLP** dipende dalla frequenza con cui si trova l'elemento cercato nella **TLP**. Calcolare il **"hit ratio"** diventa cruciale: rappresenta la percentuale di volte in cui l'elemento è presente nella **TLP**, determinando così l'efficienza dell'architettura.
#### Calcolo del tempo di accesso effettivo
Il **tempo di accesso effettivo medio** in memoria viene calcolato considerando il tempo di ricerca dell'elemento nella **TLP** e il tempo di accesso alla memoria normale. Si scompone in due componenti principali:
- **Se l'Elemento è Trovato nella TLP**: Si calcola considerando la probabilità di trovare l'elemento nella **TLP** e il tempo impiegato per questa ricerca, aggiungendo il tempo di accesso alla memoria.
- **Se l'Elemento non è Trovato nella TLP**: In questo caso, si considera il tempo necessario per cercare nella tabella associativa, aggiungendo due tempi di accesso alla memoria: uno per accedere alla tabella delle pagine e uno per accedere effettivamente alla memoria.
#### Analisi dei risultati
Il calcolo dei valori medi avviene ipotizzando variabili come la frequenza di successo, il tempo di accesso alla memoria associativa e il tempo di accesso alla memoria non associativa. Se la probabilità di successo (hit ratio) è alta, il tempo di accesso effettivo tende a diminuire. Al contrario, se la probabilità di successo è bassa, il tempo di accesso effettivo aumenta, rendendo meno conveniente l'architettura basata su **TLP**.
#### Conclusioni sull'efficacia dell'architettura
Il processo di valutazione si basa su una media ponderata dei tempi di accesso, tenendo conto delle probabilità di successo e del tempo necessario per cercare nella **TLP** e nella memoria associativa. L'obiettivo è individuare un'architettura che minimizzi il tempo di accesso medio, rendendo più efficienti gli accessi alla memoria.
### Gestione della memoria: segmentazione e paginazione
Nell'ambito delle architetture di calcolo vi sono deu approcci disinti utili alla gestioen della memoria: segmentaizone e paginazione
### Attributi dei segmenti e dei frame
Entrambi i metodi, sia la segmentazione che la paginazione, presentano **attributi specifici** associati ai segmenti e ai frame nella memoria. Questi attributi, come la validità, l'legalità e i bit di protezione, determinano la gestione e l'utilizzo dei dati memorizzati.
### Gestione dell'illegalità e della validità
![[Pasted image 20240127170102.png]]
Nel caso della paginazione, ad esempio, il concetto di validità diventa centrale: determina se una pagina è legale o meno, fungendo da **indicatore critico** durante l'esecuzione del processo. La presenza di pagine non valide può portare alla necessità di riallocare o disattivare queste pagine, indicandole come illegali o non utilizzabili.
#### Condivisione delle pagine
![[Pasted image 20240127171247.png]]
Analogamente alla segmentazione, anche la paginazione supporta la **condivisione delle pagine**. Il concetto di **"codice rientrante"** indica la possibilità di condividere parti di codice tra differenti esecuzioni di un programma. Questo tipo di codice, essendo di sola lettura, può essere condiviso tra diverse istanze del medesimo programma, rendendo più efficiente l'utilizzo della memoria.
![[Pasted image 20240127171422.png]]
#### Applicazioni pratiche
![[Pasted image 20240127171806.png]]
L'utilizzo di segmentazione e paginazione trova applicazioni pratiche in situazioni di **esecuzione multiutente**, consentendo la condivisione di programmi tra utenti distinti collegati allo stesso computer. Questi metodi diventano fondamentali in scenari di server multiutente, dove più utenti eseguono contemporaneamente lo stesso programma.
#### Organizzazione della memoria: sistemi di paginazione gerarchica
Nel contesto delle **architetture di calcolo**, l'approccio della **paginazione gerarchica** emerge come una soluzione per ottimizzare lo spazio delle tabelle di gestione della memoria.
![[Pasted image 20240127172008.png]]
##### Gestione efficienti dei programmi
Immaginiamo di avere un programma, come un editor, composto da una parte di **codice condivisibile** in tre pagine e una quarta pagina contenente i dati dell'utente. L'allocazione di queste pagine richiede un'approccio specifico.
###### Allocazione ottimizzata delle pagine
Le pagine contenenti il codice dell'editor possono essere allocate una sola volta e condivise tra diverse istanze del programma. Tuttavia, le pagine contenenti i **dati dell'utente** devono essere allocate separatamente per ciascun utente.
###### Strutture delle tabelle delle pagine
Simile alla segmentazione, la tabella delle pagine utilizzata nella paginazione riflette queste distinzioni. Le prime voci delle tabelle per tutti e tre i processi saranno uguali, mentre l'ultima varia in base alla gestione dei dati dell'utente.
###### Sfide nell'utilizzo delle tabelle
Con l'aumento delle dimensioni dei programmi, lo spazio occupato dalle tabelle diventa significativo. Le strutture delle tabelle, essendo un array continuo in RAM, comportano **sfide di inserimento e gestione**.
#### Approcci innovativi: paginazione gerarchica
Per ovviare a questo problema, è stato introdotto il concetto di **paginazione gerarchica**. In questo sistema, anziché una singola tabella che punta ai frame del programma, si usano due livelli o addirittura più, per organizzare le tabelle delle pagine.
##### Strutture delle tabelle a due livelli
Nel caso della paginazione a due livelli, l'indirizzo viene diviso in tre parti: l'offset di pagina e due numeri di pagina. Questi numeri si riferiscono alle tabelle di primo e secondo livello, permettendo di trovare il frame associato a una pagina specifica.
##### Rappresentazione degli indirizzi nella paginazione gerarchica
![[Pasted image 20240127172107.png]]
Nel caso di indirizzi a 32 bit con pagine da 20 bit, divise in due sottopagine da 10 bit, si utilizza il primo numero di pagina per accedere alla tabella esterna e il secondo per individuare la tabella di secondo livello, ottimizzando la gestione delle pagine.

![[Pasted image 20240127172310.png]]
##### Vantaggi della struttura gerarchica
Questa struttura consente una **gestione più flessibile** delle tabelle delle pagine, riducendo lo spazio necessario e ottimizzando l'accesso ai frame della memoria.
### Architetture di calcolo: ottimizzazione della gestione della memoria
Nell'ambito delle **architetture di calcolo**, il metodo della **paginazione gerarchica** si presenta come un'ottimizzazione dello spazio occupato dalle tabelle di gestione della memoria.
#### Struttura delle tabelle gerarchiche
Si introduce un'organizzazione a più livelli: una **tabella esterna** e una serie di **tabelle interne**. La tabella esterna indica la riga P1, fornendo l'indirizzo della tabella di secondo livello associata a quel valore.
##### Organizzazione delle tabelle interne
Ogni riga delle tabelle interne corrisponde a un'ulteriore tabella, e ognuna di queste tabelle interne punta a un insieme di frame. Questo schema consente un'ampia capacità di indirizzamento.
##### Potenziale di intdirizzamento delle tabelle
![[Pasted image 20240127172323.png]]
Considerando che ogni tabella interna può puntare a 1024 tabelle, con un totale di 1024 per 1024 tabelle, si ottiene un potenziale di **1.048.256 pagine**.
##### Dimensioni e struttura delle pagine
Ogni pagina può contenere **4096 righe**, ognuna corrispondente a una word di 32 bit, determinata dall'offset di 12 bit.
##### Vantaggi della struttura gerarchica
La divisione in tabelle più piccole facilita l'allocazione in memoria, evitando la necessità di trovare spazi continui enormi come nel caso di una singola tabella contenente 2^20 righe.
##### Compromesso spazio tempo
Sebbene l'organizzazione gerarchica ottimizzi lo spazio, comporta un costo temporale a causa del doppio passaggio richiesto per individuare il frame desiderato.
##### Evoluzione della struttura delle tabelle
La struttura gerarchica offre una soluzione ottimizzata, nonostante l'aggiunta di un passaggio extra nell'individuazione dei frame. Questo ha spinto la ricerca di alternative per migliorare questo compromesso.
### Implementazione delle tabelle hash per la gestione della memoria
![[Pasted image 20240127172335.png]]
Una delle **alternative** esplorate nella gestione delle **tabelle delle pagine** riguarda l'utilizzo delle **tabelle hash**. Ricordando le nozioni delle **strutture dati** e delle tabelle hash, si evidenzia l'impiego di una **funzione di hash**.
#### Proprietà delle tabelle hash
![[Pasted image 20240127172516.png]]
La caratteristica cruciale delle tabelle hash è la capacità di permettere la **ricerca in tempo costante** quando dimensionate correttamente. Questo permette di trovare le informazioni memorizzate con efficienza.
#### Applicazione delle tabelle hash alla gestione della memoria
Si propone l'impiego delle tabelle hash per **ottimizzare la ricerca delle pagine** e tradurre pagine in frame. L'idea principale è applicare la funzione di hash al **numero di pagina**, individuare la riga corrispondente nella tabella hash e consultare la **lista di collisione**.
#### Gestione delle collisioni e individuaizone dei frame
Quando si verificano collisioni, cioè più valori di pagina corrispondono allo stesso valore di hash, si utilizza una **lista collegata** per memorizzare le pagine. La ricerca si svolge iterando la lista finché non si trova il valore desiderato, recuperando quindi il **numero di frame** corrispondente.
##### Indirizzamento finalizzato
Sommando l'**indirizzo di base del frame** allo **spiazzamento** ottenuto dalla funzione di hash, si individua la **cella di memoria** che contiene l'informazione cercata.
##### Comprensione del processo
L'applicazione di queste tecniche consente di recuperare le informazioni di interesse in modo efficiente, tramite una serie di operazioni ben definite e ottimizzate.