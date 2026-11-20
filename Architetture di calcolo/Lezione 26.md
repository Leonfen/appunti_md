![[Pasted image 20240127094018.png]]
![[Pasted image 20240127094233.png]]
![[Pasted image 20240127094451.png]]
![[Pasted image 20240127101210.png]]
![[Pasted image 20240127101456.png]]
![[Pasted image 20240127101617.png]]
# Address binding e gestione della memoria
Si inizia col chiarire il concetto di address binding, fondamentale nella gestione della memoria.
Quando si scrive un programma, questo viene anche memorizzato sul disco e poi caricato in memoria. 
Il programma, però, quando fa riferimento agli indirizzi nel suo codice, si aspetta che siano organizzati a partire dall'indirizzo 0. 
Questo significa anche che la prima istruzione nel codice è associata a indirizzo 0, la seconda all'1 e così via. Tuttavia, quando carichiamo il programma in memoria per eseguirlo come processo, è improbabile che venga allocato nella posizione 0 della RAM. Solitamente, la posizione 0 è riservata al Kernel del sistema operativo. 
Quindi, se nel programma di legge "load 100" (carica l'indirizzo di memoria 100 in registro), quel numero 100 deve anche essere modificato in base alla posizione effettiva in cui il programma è caricato in memoria. 
Ad esempio, se il programma viene caricato nella posizione 1000 anzichè nella posizione 0, quale 100 diverrà quindi 1100. 
E' necessario inoltre adattare i valori degli indirizzi nel programma originale e quelli relativi alla sua posizione iniziale in memoria. 
Questo "shift" degli indirizzi può nahce avvenire in tre momenti distinti:
- Compilazione
- Caricamento
- Esecuzione del programma. 
Tuttavia, è raro sapere in anticipo la posizione esatta in emmoria in cui il programma sarà caricaot, a meno che si tratti di programmi particolari, come quelli del sistema MS-DOS con estensione .com, in cui si conosceva già a priori la posizione in memoria di destinazione. Questo approccio, sebbene raro, permetteva di evitare la necessità di tradurre gli indirizzi, poichè gli indiriziz nel programma oroginale rimanevano gli stessi anche nella RAM, risparmando così tempo. 
Il concetto di address binding è quindi cruciale per comprendere come i programmi vengano gestiti in memoria e come gli indirizzi venogno adattati alla loro posizione effettiva durante l'esecuzione. 
![[Pasted image 20240127102444.png]]
![[Pasted image 20240127102458.png]]
![[Pasted image 20240127102631.png]]
![[Pasted image 20240127103509.png]]
## Approcci al binding degli indirizzi durante l'esecuzione
### Limiti del binding iniziale
Si veda il binding fra gli indirizzi logici e reali, evidenziando così la sua limitata applicabilità nel tempo. Questo tipo di collegamento, sebbene fondamentale, è diventato meno pratico man mano che ci si è spostati verso la seconda fase: binding in fase di caricamento
#### Binding in fase di caricamento
Quando il porgramma viene caricato nella RAM, avviene una traduzione degli indirizzi logici in indirizzi fisici. Questa traduzione si basa anche sulla posizione effettiva del programma in memoria: ad esempio, se il porgramma è caricato nella posizione 1000, ogni indirizzo logico viene trasformato sommando 1000 all'indirizzo logico originale. Tuttavia, questo approccio ha un limite evidente: la rilocazione del programma
##### Limiti della rilocazione
Spiegare quindi l'importanza della rilocazione diventa un momento per farvi una domanda: è necessario inoltre spostare un programma da una parte all'altra durante l'esecuzione?
Questo può anche accadere quando si deve fare spazio per un nuovo programma, e muovere un programma comporta la necessità di ritradurre tutti gli indirizzi. Questo ha portato inoltre allo sviluppo di un terzo approccio: il binding degli indirizzi a tempo di esecuzione
##### Binding a tempo di esecuzione
Durante l'esecuzione del programma, ogni riferimento a un indirizzo logico viene tradotto in un indirizzo fisico attraverso operazioni eseguite durante l'esecuzione stessa. 
Il sistema operativo o il supporto hardware effettuano questa traduzione ogni volta che il programma fa riferimento a un indirizzo logico. Questo approccio, diversamente dai precedenti, permette anche una flessibilità maggiore senza necessità di ricalcolare tutti gli indirizzi ogni ovlta che si muove il programma
##### Distinzione fra gli indirizzi logici e fisici
Ora è essenziale distinguere anche fra gli indirzzi logici e fisici. Gli indirizzi logici sono generati dalla CPU durante l'esecuzione del programma e sono anche correlati a ciò che è scritto nel codice. 
Gli indirizzi isici, invece, derivano dalla traduzione degli indirizzi logici e corrispondono alla posizione effettiva nella RAM, variano a seconda della posizione del programma in memoria
##### Operazione di binding e ruolo della MMU
![[Pasted image 20240127103837.png]]
Le operazioni che traducono gli indirizzi logici in quelli fisici prendono il nome di address binding. Questo collegamento è posisbile grazie alla Memory management unit (MMU), componente hardware dedicato nei computer. 
L'MMU permette inoltre di gestire efficacemente questa traduzione senza dover eseguire operazioni di somma tramite la CPU, risparimenado tempo ed evitando sprechi di risorse. 
### Binding degli indirizzi e gestione della memoria
![[Pasted image 20240127104213.png]]
![[Pasted image 20240127104230.png]]
#### Ruolo fondamentale dell'MMU
Il binding degli indirizzi risulta quindi essenziale per il funzionamento dei moderni computer, in paritoclare nel ruolo svolto dall'MMU così da effettuare traduzioni degli indirizzi in modo automatico oltre che hardware. 
#### Semplici approcci all'MMU
![[Pasted image 20240127105412.png]]
Esistono varie modalità per implementare l'MMU, e una delle più semplici coinvolge l'uso di un registro di rilocazione. In questo caso, la CPU genera un indirizzo logico che, ad esempio, potrebbe essere 346. Questo numero rappresenta una cella del programma originale, ma perchè il programma non è caricato alla posizione 0, ma, per esempio, alla posizione 14000, l'MMU effettua una somma di base fra indirizzo logico e indirizzo di sfasamento. 
Il risultato, 14346, corrisponde a indirizzo fisico effettivo della cella 346. 
#### Ruolo dell'MMU nell'esecuzione dei programmi
![[Pasted image 20240127105904.png]]
La CPU non è consapevole di questa trasformazione eseguita dall'MMU e continua a ragionare anche in termini di indirizzi logici. 
La trasformazione diventa poi fondamentale quando si ha bisogno di gestire l'accesso alla memoria, specialmente quando un programma assume che la RAM inizi a posizione 0, cosa che di solito non accade
#### Binding in fase di esecuzione e concetto di array
L'approccio, anche detto "binding in fase di esecuzione", è cruciale così da gestire la multiprogrammazione. 
Analogamente, quando si lavora con gli array in linguaggi di programmazione come Python, si fa riferimento a indici logici che, dietro le quinte, vengono tradotti in indirizzi fisici. 
Quindi, qunado is fa riferimento alla posizione 0 di un array, non si intende la posizione 0 della RMA, quanto più una posizione relativaall'inizio dell'array nella memoria fisica. 
#### Importanza della separazione degli indirizzi logici e fisici
La distinzione fra indirizzi logici e fisici è cruciale per la corretta gestione della memoria. 
Questo concetto, fondamentale per la multiprogrammazione, richiede dispositivi come l'MMU e controlli operativi implementati dal sistema operativo stesso per garantire quindi un funaizonmento efficiente e affidabile della memoria. 
#### Ruolo degli indirizzi logici nell'indicizzazione
Gli indirizzi logici, usati per indicizzare array o posizioni di memoria, venogono trasformati in indirizzi fisici in un processo invisibile alla CPU, ma fondamentale per il corretto funzionamento e ottimizzazione alldell'accesso alla memoria. 
### Caricamento dinamico e collegamento delle librerie
#### Ottimizzazione dell'utilizzo della memoria
Da esplorare è anche il concetto di caricamento dinamico e il suo impatto sul corretto utilizzo della memoria nei sistemi operativi. Questa pratica, volta a caricare solo ciò che è necessario in memoria durante l'esecuzione di un programma, mira anche a evitare sprechi di spazio e a consentire l'uso di programmi di dimneisoni maggiori, anche in spazi di memoria più limitati. 
#### Meccanismo del caricamento dinamico
Il caricamento dinamico divide il programma in moduli o funzioni. Durante il caricamento iniziale, viene caricato solo il programma principale (main), mentre le routine o funzioni vengono poi caricate solo qunado richiamat nel corso dell'esecuzione del programma. 
Sebbene questo ottimizzi di molto l'uso della memoria, comporta anche un rallentamento nella prima esecuzione di una routine, poichè richiede tempo per il caricamento in memoria. 
#### Trade-off fra velocità ed utilizzo della memoria
![[Pasted image 20240127111457.png]]
Il collegamento dinamico delle librerie, analogo al caricamento dinmico delle routine, offre vantaggi simili. 
Si può allora optare per il collegamento statico, che rende il programma più veloce, ma ne occupa più memoria sin dall'inizio, o colelgamento dinamico, che ocucpa solo la memoria necessaria ma risulta più lento. 
Tuttavia, il secondo approccio è spesso preferito così da ottimizzare l'uso della memoria
#### Applicazioni dei collegamenti dinamici nel sistema operativo
Nel sistema operativo Windoes, ad esempio, le DLL (Dynamic Link libraries) rappresentano librerie con colelgamento dinamico, utilizzate per risolvere il trade-off fra velocità ed utilizzo della memoria. 
Le DLL consentono anche il caricamento di parti di codice solo quando necessario, condividendo così il codice fra le diverse applciazioni ed ottimizzando anche l'utilizzo delle risorse di memoria. 
### Ottimizzazione del caricamento delle librerie e swapping fra memoria e disco
![[Pasted image 20240127112514.png]]
#### Condivisione e accesso alle DLL
Esplorando quindi il concetto di caricamento dinamico delle librerie e utilizzo di stub per permettere l'accesso condiviso a librerie da parte di più programmi. 
Le DLL (Dynamic Link libraries) vengono caricate anche in memoria quando un programma ne fa uso, evitando allora replicaizoni di codice. 
Gli Stub, piccole routine, consentono ai programmi di interagire con queste librerie senza incorporarle direttamente nel codice, garantendo così l'accesso separato a tali risorse condivise
#### Gestione dell'accesso e controllo delle DLL
Il sistema operativo mantiene anche un elenco delle DLL attive in memoria per evitare duplicazioni inutili. 
Quando una libreria non attiva viene invocata, il sistema la copia in memoria per consentirne l'uso. 
Gli Stub permettono ai programmi di accedere direttamente alla lbireria se è già in memoria. 
#### Swapping fra memoria e disco
![[Pasted image 20240127112908.png]]
Lo swapping avviene quando i processi vengono spostati dalla RAM su una memoria ausiliaria, spesso un'area del disco chiamata baking store. 
Il processo di spostamento (stop out) richiede tempo, determinato anche dalla velocità di trasferimento dei dati del disco. Un disco veloce non solo migliora la lettura e la scrittura dei file ma influenza anche i tmepi di swap, riducendo così il tempo necessario per il cambio di contesto dei processi
![[Pasted image 20240127113526.png]]
#### Problema dell'allocazione della memoria
L'allocazione della memoria solleva inoltre il problema di trovare spazio contigue o non contiguo per programmi di esecuzione. 
Questa operazione può anche essere affrontata in diverse modalità, come allocazione contigua e non contigua, infleunzado così la gestione della memoria del sistema. 
#### Strategie di allocazione della memoria: contigua e non contigua
Nelle architetture di calcolo l'allocazione della memoria è cruciale, esistono infatti diverse alternative che vanno dall'allocazione contigua all'allocazione non contigua
![[Pasted image 20240127113840.png]]
##### Allocazione contigua
![[Pasted image 20240127113903.png]]
L'allocazione contigua implica che l'intero programma venga allocato in un'unica posizione di memoria, senza interruzioni. 
Questo era anche il caso dei primi sistemi operativi, dove lo spazio rimanente dopo il sistema operativo veniva invece dedicato a un solo procesos, chiamato approccio a partizione singola.
In un approccio leggermente più avanzato, le partizioni multiprogrammatiche consentivano il caricamento di più programmi, con diverse modalità di allocazione. 
Si poteva inoltre avere un'allocazione basata su partizioni multiple o su partizioni fitte, predefinendo uno spazio per ogni processo, oppure un approccio più flessibile con confini non predeterminati
##### Allocazione non contigua
Le allocazioni non contigue prevedono la suddivisione di un processo in parti separate dalla memoria. Questo approccio può essere di due tipi:
- Segmentazione, i pezzi di un processo possono avere dimensioni variabili
- Paginazione, i pezzi devono avere la stessa dimenisone. 
##### Vantaggi e frammentazione
L'uso di partizioni multiple variabili riduce la formaizone di spazi frammentati noti come "frammentazione interna" e "frammentazione esterna". Quesiti spazi non utilizzati all'interno delle partizioni possono essere ottimizzait, migliroando l'efficienza della gestione della memoria. 
### Gestione della memoria: allocazione continua e suoi tipi
![[Pasted image 20240127114320.png]]
Nell'ambito delle architetture di calcolo, l'allocazione continua rappresenta un metodo in cui la memoria è suddivisa per esecuzione dei processi. 
La pratica si manifesta anche in diversi modi, come ad esempio nelle implementazioni monoprogrammate, come MS-DOS, dove un solo processo occupa la memoria alla volta, e nelle implementazioni multiprogrmmate, come MFT (multiprogramming with a fixed number of tasks), che prevedono più processi contemporaneamente. 
#### Allocazione continua: vantaggi e svantaggi
Con MFT, l'assegnazione predefinita degli spazi ai processi riduce la necessità di rilocare i processi. 
Tuttavia, se i processi sono più piccoli dello spazio assegnato, si genera una frammentazione interna, spazio inutilizzato all'interno delle partizioni.
Questa frammentaizone può essere esterna se si considera la parte non utilizzata esterna alla partizione. 
#### Tipi di allocazione continua
![[Pasted image 20240127114333.png]]
Esiste un approccio più flessibile: il multi program via variabile number of tasks, che non prevede limiti predeterminati per il numero di programmi o le loro dimensioni. 
Questo riduce anche la frammentazione interna, ma può craere frammentazione esterna quando lo spazio non utilizzato fra programmi non è sufficiente per ospitarne di nuovi. 
La frammentazione esterna si presenta quando, a causa dell'arrivo e della partenza dei processi, si creano spazi non contigui. 
![[Pasted image 20240127114415.png]]
#### Considerazioni sulle frammentazioni
La frammentazione interna si riferisce allo spazio inutilizzato all'interno di una partizione, mentre la frammentazinoe esterna riguarda lo spazio libero non contiguo fra i processi.
Questi approcci mostrano anche vantaggi e scantaggi differenti, in base alla predefinizione degli spazi e alla flessibilità concessa ai processi. 
Il MFT offre maggiore flessibilità ma può geenrare spazi non contigui, mentre l'allocazione fissa permette una gestione più definita ma può generare anche spazi non utilizzati all'interno delle partizioni.
#### Gestione della memoria: deframmentazione e allocazione dinamica
![[Pasted image 20240127114832.png]]
Il concetto di frammentaizone esterna emerge quando, a seguito dell'allocazione e rilascio dei processi della memoria, si creano spazi vuoti non contigui. Questi spazi, sebbene accumulativamente significativi, potrebbero anche non essere sufficientemente ampi per ospitare processi di grandi dimensioni. 
![[Pasted image 20240127115428.png]]
![[Pasted image 20240127115539.png]]
##### Deframmentazione: meccanismi e implicazioni
La deframmentazione rappresenta un tentativo di risolvere questa problematica spostando i processi di modo da creare spazi contigui più ampi. 
Tuttavia, questa operazione ha un costo: durante lo spostamento, i processi devono essere bloccait, il che potrebbe ancnhe compromettere l'efficienza dell'esecuzione
##### Gestione dinamica della memoria
In un sistema basato su partizioni multiple, il sistema operativo traccia i buchi liberi disponibili per allocare i processi. 
Quando arriva un nuovo processo, l'OS selezione la partizione migliore per ospitarlo. 
La scelta della "migliore" partizione non è una decisione semplice, perchè può variare in termini di velocità ed efficienza. 
##### Approcci di allocazione dinamica: First Fit, Best fit, Worst fit
![[Pasted image 20240127115609.png]]
Esisotno tre diversi tipi di approcci:
- First fit, che alloca il processo nella prima partizione libera e sufficientemente grande
- Best fit, che assegna il processo alla partizione più piccola fra quelle compatibili
- Worst fit, che lo inserisce poi alla partizione più grande fra quelle idonee. 
La scelta fra questi approcci può infleunzare di molto allora la frammentazione residua: il best fit tende a generare uno spazio libero minimo, mentre il worst fit tende a lasciare spazi più ampi ma meno efficienti. 
La dinamica di allocazione inoltre dipende dalla gestione dell'efficienza dello spazio libero in base anche alle dimensioni dei processi in arrivo. 
#### Gestione dei processi in memoria: approcci di allocazione
##### Dilemma dell'allocazione
La scelta dell'approccio di allocazione dei processi in memoria sottolinea un confronto fra diverse strategie: first fit, il best fit e worst fit. 
Ciascuna di queste tattiche si concentra su come ottimizzare anche lo spazio disponibile e gestire l'inserimento dei processi in memoria
##### Best fit vs. worst fit
Se da un lato il worst fit mira ad allocare i processi nella partizione più grande disponibile, generando solitamente uno spazio residuo, il best fit sceglie la partizione più piccola fra quelle compatibili, riducendo al minimo lo spazio libero non utilizzabile.
Tuttavia, sebbene il worst fit possa teoricamente lasciare uno spazio maggiormente utilizzabile, nella pratica il best fit tende a produrre allocaizoni migliori. 
##### Complessità delle decisioni
La scelta dell'approccio di allocazione non è però sempre diretta. Il best fit, pur offrendo migliroe allocazione in media, richiede un processo decisionale più complesso, perchè deve valutare più opzioni prima di assegnare un processo. 
Al contrario, il first fit può talvolta essere più efficiente, poichè può anche trovare spazi liberi in modo più rapido, specialmente se la memoria è ordinata per dimensioni decrescenti delle partizioni. 
##### Esempio pratico
![[Pasted image 20240127115943.png]]
Si immagini un sistema operativo che deve gestire l'allocazione di processi in una memoria con diverse partizioni libere. Questo arriva un nuovo processo da inserire, il sistema opta per una delle tattiche: first fit, best fit o worst fit. 
Nell'esempio fornito, se adottassimo il first fit, vedremmo che pur assegnando correttamente i primi tre processi, il quarto non trova spazio compatibile, rendendone l'esecuzione impossibile
Il principio di allocazione è come una sfida a incastri: se non si decide in modo efficace l'ordine di inserimento dei processi, potrebbe non esserci spazio sufficiente per ospitarli tutti, generando allora spreco di risorse. 
La gestione dinamica della memoria richiede allora equilibrio fra ottimizzaizone dello spazio disponibile e velocità di allocazione. 
La scelta dell'approccio più adatto dipende spesso dalle peculiarità ed esigenze del sistema in esame. 
![[Pasted image 20240127120126.png]]
![[Pasted image 20240127120138.png]]
#### Gestione dell'allocazione contigua: frammentazione e strategie di allocazione
##### Scelte nell'allocazione dei processi
Quando si tratta di allocare i processi in memoria, l'adozione di diverse strategie, come il best fit e il first fit, può determinare la capacità di inserire efficientemente i processi disponibili nello spazio di memoria. 
Nel caso del best fit, rispetto al first fit, si verifica un impiego più accurato dello spazio libero
##### Confronto fra best fit e first fit
Considerando allora istanza pratica, vediamo come il best fit, nel caso specifico, riesca a inserire tutti e quattro i processi nell'allocazione della memoria, mentre il first fit riesce a posizionarne solo tre. 
Sebbene questo esempio sia un causo estremo, si illustra come il best fit, su larga scala, riesca spesso a posizionare più processi risposti al first fit, presentando allora una maggiore capacità di sistemare i processi disponibili. 
##### Problema della frammentazione
![[Pasted image 20240127120421.png]]
Una problematica fondamentale nell'allocazione contigua è la frammentazione. 
Si osserva inoltre una crescita della frammentaizone esterna nel tempo: all'inizio, quando il computer è appena acceso, la frammentazione è minima. 
Tuttavia, man mano che i processi vengono eseguiti e terminati, la frammentazione aumenta, rendendo difficile l'isnerimento di nuovi processi
###### Frammentazione interna ed esterna
La frammentazione può essere interna, se si riferisce alle parti non utilizzate all'interno di una singola partizione, o esterna, quando si parla dello spazio residuo ttra le partizioni assegnate. 
Nelal pratica, la frammentaizone esterna diventa più rilevante nel tempo, riducendo così al capacità del sistema di ospitare nuovi processi
###### Impatto sulla multiprogrammazione
La frammentazione esterna ha un impatto diretto sulla capacità del sistema di supportare multiprogrammazione continua nel tempo. 
Man mano che aumenta anche l'utilizzo del computer nel corso del tempo, la frammentazione diventa un ostacolo significativo, spiengado allora a due alternative: riavvire il sistema o eseguire un'operazione di deframmentazione o compattazione, ma quest'ultima è dispendiosa in termini di risorse. 
##### Frammmentazione anche nella paginazione
Anche la paginazione non è immune dalla frammentazione. Sebbene rivolva la frammentazione esterna, introduce quella interna, ad esempio, quando un processo non occupa esattamento un multiplo delle pagine assegnate, lasciando allora una parte della pagina non utilizzata
##### Frammentazione: non solo nella RAM
La frammentazione è un problema che si riscontra in diversi contesti informatici, non solo nella gestione della memoria. 
La deframmentazione non riguarda solo la RAM ma si estende anche ai dischi, dove l'allocazione dei file in blocchi separati può generare frammentazione
##### Studio delle prestaizoni degli algoritmi
![[Pasted image 20240127121028.png]]
L'ottimizzazione delle prestazioni degli algoritmi di allocaizone è stato oggetto di svariati studi e sforzi, poichè la frammentaizone rappresenta una sfida fondamentale nella gestione delle risorse di sistema. 
#### Segmentaizone: gestione flessibile della memoria
![[Pasted image 20240127121040.png]]
##### Introduzione alla segmentazione
La segmentazione rappresenta un'alternativa all'allocazione di memoria non continua. 
L'approccio proposto si basa sull'idea di considerare un programma non come un'unica entità monolotiic, ma come una raccolta di moduli separati, ognuno con una propria area di memoria dedicata
###### Concetto di segmento nel programma
Ogni segmento corrisponde anche a un'unità logica separata all'interno del programma, svolgendo così funzioni specifiche come il main, proceduro, lo stack, la tabella dei simboli e altri componenti. 
Concettualmente, si può anche vasualizzare un programma come un insieme di questi segmenti, ognugno con precisa funzione
###### Allocazione dei segmenti
L'allocazione dei segmenti avviene in base allo spazio disponibile della memoria. 
Ad esempio, considerando diversi segmenti di varie dimenisoni, si procede ad assegnarli alla RAM dove vi sia spazio adeguato. 
L'utilizzo di metodo come il best fit permette di inserire i vari segmneti in spazi idonei
##### Gestione degli indirizzi logici e fisici
Per tenere traccia dell'associazione fra gli indirizzi logici e gli indirizzi fisici, si utilizza una tabella dei segmenti. 
La tabella consente anche di individuare la posizione fisica di ciascun segmento nella memoria RAM, facilitando così l'accesso e utilizzo dei segmenti nel programma in esecuzione.
 