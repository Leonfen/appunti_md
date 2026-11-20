# Architettura del computer e il modello di Von Neumann
**L'architettura generale del computer** serviranno da base per la comprensione degli aspetti relativi al funzionamento del calcolatore.
## Componenti fondamentali di un computer
![[Pasted image 20230927200556.png]]
Un computer può essere suddiviso in **tre componenti principali**:
1. **Processore**: questo è il cuore del computer ed è inoltre responsabile dei dati. Le macchine moderne, spesso, hanno anche più processsori. 
2. **Memorie**: esistono diversi tipi di memoria all'interno del computer, utili quindi allo studio e funzione dei diversi componenti. 
3. **Dispositivi I/O**: questi consentono l'acquisizione e la creazione dei dati. 
Questi tre macro-componenti sono interconnessi attraverso una struttura chiamata "**bus**", che agisce come un sistema di collegamento per il trasferimento dei dati fra i vari componenti. 
### Ruolo del bus
![[Pasted image 20230927200610.png]]
Il **bus** è una rete di collegamenti su cui i dati viaggiano fra la **CPU** (Central Processing Unit), la **memoria**, e i **dispositivi I/O**. Questo permette inoltre lo scambio di dati fra:
- Processore
- Memoria
- Dispositivi esterni (dischi, tastiere, monitor)
## Architettura di Von Neumann
![[Pasted image 20230927200629.png]]
L'organizzazione dei componenti di un computer in cui sono collegati tramite il bus è spesso chiamata "**architettura di Von Neumann**". Questo modello, ideato dall'omonimo informatico, è alla base di tutti i computer moderni. 
Il modello preposto si basa sulla presenza di una componente fondamentale chiamata "**RAM**" (Random Access Memory), che può essere accessa in tempo costante in qualsiasi punto, contenendo sia istruzioni di programma che dati su cui lavorano i programmi stessi. 
### Memoria del Computer
La **RAM** contiene:
- **Istruzioni di programma**
- **Dati utilizzati** da programma
Ad esempio, scrivendo un programma in Python che opera su un array, sia il programma stesso (le istruzioni) che i dati dell'array devono essere presenti in memoria. 
Questo modello di Von Neumann differisce da modelli precedenti in cui i dati e le istruzioni erano memorizzate separatamente. 
### Interazione fra CPU e memoria tramite Bus
Si noti come la CPU interagisce con la memoria, rappresentando di questo modo il **cuore** del pc, responsabile per **l'elaborazione dei dati**. 
L'interazione avviene attraverso il **bus**, una vera e proprio rete di collegamenti. 
Esistono due tipi principali di **bus**:
1. **Bus degli indirizzi**: utilizzato per trasferire gli **indirizzi di memoria**, che rappresentano specifiche posizioni nella memoria
2. **Bus dei dati**: utilizzato per trasferire **dati** fra CPU e memoria. Questo è bidirezionale, consentendo il flusso di dati in entrambe le direzioni. 
### RAM e accesso casuale
La **RAM** (Random Acess Memory) è considerata un array di locazioni di memoria, ognuna con un indice unico. Gli **indirizzi** nel bus degli indirizzi permettono alla CPU di specificare quale locazione di memoria si desidera accedere. 
La RAM è un tipo di memoria in cui ogni punto può essere accesso in **tempo costante**, il che significa che ogni locazione di memoria può essere raggiunta con la stessa velocità. 
#### Caricamento dei programmi in RAM
Quando si scrive un programma, questo deve essere **copiato nella RAM** prima di poter essere eseguito. Quindi, il programma diventa eseguibile solo quando viene spostato dalla memoria di archiviazione (come il disco rigido) alla RAM. Senza la presenza della RAM, un computer non può funzionare perchè nessun programma può essere eseguito senza essere caricato in memoria. 
#### La CPU e i suoi componenti interni
![[Pasted image 20230927211020.png]]
La CPU è composta da diversi componenti interni, tra cui:
1. **Unità di controllo**: responsabile della lettura delle istruzioni della macchina centrale e della determinazione del tipo di operazioni da eseguire
2. **ALU (Arithmetic Logic Unit)**: questa unità svolge operazioni aritmetiche e logiche, come somme e confronti fra numeri. 
3. **Registri**: i registri sono utilizzati per memorizzare temporaneamente i dati in ingresso e uscita dall'ALU. La dimensione dei registri può anche variare da 8, 16, 32, 64 bit a seconda della configurazione del PC. 
### Registri e la loro funzione nella CPU
Si veda come i **registri** all'interno della **CPU** sono fondamentali nell'elaborazione dei dati. Esistono vari tipi di registri, importanti però sono quelli presenti su tutti i computer. 
#### Program counter e Instruction Register
Ogni CPU contiene due registri chiave:
1. **Program Counter (PC)**, questo contiene l'indirizzo di memoria della prossima istruzione da eseguire. 
   Ad esempio, se stiamo eseguendo un programma con 100 istruzioni numerate da 0 a 99, il PC terrà traccia dell'indirizzo dell'istruzione successiva da eseguire. 
   Dopo l'esecuzione di ciascuna istruzione, il PC viene incrementato di uno per puntare all'istruzione successiva. Questo processo continuerà fino a quando tutte le istruzioni sono eseguite. 
2. **Instruction Register (IR)**, questo contiene l'istruzione attualmente in esecuzione. Quando la CPU desidera eseguire un'istruzione, preleva l'istruzione dalla memoria (RAM) utilizzando l'indirizzo memorizzato nel PC e la copia nell'IR.
   L'IR contiene il codice binario che rappresenta l'istruzione attuale, ad esempio, un codice per l'addizione o la sottrazione. 
#### Registri generali
Oltre al PC e all'IR, una CPU contiene anche i registri generali, noti come "**General Purpose Registers**". Questi registri sono quindi utilizzati per memorizzare dati intermedi o risultati parziali durante le operazioni. La quantità di questi registri può anche variare da una CPU all'altra, ma solitamente ve ne sono diverse decine. 
##### Memory Address Register (MAR) e Memory Data Register (MDR)
Due registri importanti sono il **Memory Address Register** (MAR) e il **Memory Data Register** (MDR). Il MAR è inoltre progettato per contenere indirizzi di memoria, mentre l'MDR è utilizzato per contenere dati.
Il MAR è collegato ai **bus degli indirizzi**, poichè contiene indirizzi e viene utilizzato per inviare richieste di accesso alla memoria.
D'altra parte, l'MDR è collegato anche al **bus dei dati**, poichè contiene dati che vengono letti o scritti dalla memoria. 
Questa separazione fra MAR e MDR riflette inoltre la loro funzione nell'interazione con la memoria. 
### Esecuzione di istruzioni di programma nella CPU
Si veda come una CPU andrà a eseguire un'istruzione all'interno del programma. 
Questo processo coinvolge diversi passaggi, comprese le operazioni dei registri già dapprima menzionate. 
#### Passo 1: caricamento dell'indirizzo dall'Instruction Pointer (PC) al MAR
Il primo passo coinvolge quindi il registro del "**Program Counter** (PC)", che contiene l'indirizzo della prossima istruzione da eseguire. Questo indirizzo viene inoltre copiato nel registro da **Memory Address Register (MAR)**. Ad esempio, se il PC contiene l'istruzione "000", questo valore viene copiato anche nel MAR. 
#### Passo 2: lettura della memoria al Memory Data Register (MDR)
Dopo aver copiato l'indirizzo nel MAR, la CPU informa la memoria che deve effettuare una lettura, il che avviene attivando un segnale, indicato come "LEDGY" nel passo 2. 
La memoria, utilizzando il bus degli indirizzi, legge quindi il contenuto dell'indirizzo memorizzato nel MAR. Il contenuto di questa cella di memoria, che rappresenta il codice di un'operazione, viene copiato nel **Memory Data Register (MDR)** della CPU. 
#### Passo 3: copia dall'MDR al Registro di istruzione (PR)
L'MDR ora contiene l'istruzione da eseguire.  Questa istruzione deve essere copiata nel **Registro di istruzione** (PR) della CPU (ad esempio, se rappresenta un'operazione di somma, sottrazione, etc.). Il Pr ora contiene anche l'istruzione da eseguire. 
#### Decodifica e esecuzione dell'istruzione
Per eseguire l'istruzione, la CPU deve prima decodificarla. Le istruzioni sono rappresentate anche da codici, ad esempio "001" potrebbe rappresentare un'operazione di somma. La CPU confronta il codice nell'PR con una tabella interna che associa i codici alle operazioni effettive (come somma o sottrazione). Questo processo di comprensione viene definito come "decodifica". Una volta decodificata, l'ALU (Arithmetic Logic Unit) eseguirà l'operazione corrispondente, ad esempio, sommerà due valori se l'istruzione era una somma. 
### Esecuzione 
![[Pasted image 20230927211038.png]]
Nella CPU, dobbiamo gestire diversi linguaggi per decodificare e eseguire anche istruzioni. Quando si parla di "codifica", ci si riferisce al processo in cui un circuito trasforma un valore, come ad esempio "77" in combinazioni adeguate di segnali elettrici che possono rapprasentare operazioni come somma, sottrazione, etc. 
Quindi, abbiamo due "linguaggi" distinti:
- Linguaggio binario nella RAM
- Impulsi elettrici nella CPU
Dobbiamo allora convertire i segnali elettriche per far funzionare la CPU. 
Quando chiediamo quindi alla CPU di eseguire un'operazione, dobbiamo specificare anche gli operandi da dover usare. 
Gli operandi sono infatti dati su cui deve anche agire l'operazione, come fossero gli addendi per la somma. 
### Operazioni della CPU
![[Pasted image 20230927211108.png]]
La CPU deve quindi lavorare e caricare questi operandi anche nei registri appropriati. 
Per portare i dati dalla RAM ai registri eseguiamo anche una serie di operazioni:
1. Si deve dapprima sapere in quale cella di memoria si trova l'operando. 
   La CPU memorizza l'indirizzo dell'operando nel **Memory Address Register** (MAR o MARRAN), che è il registro degli indirizzi. 
   Informiamo quindi la RAM di leggere il contenuto della cella specificata dall'indirizzo memorizzato nella MAR
2. La RAM recupera il valore dell'indirizzo fornito dal MAR, lo copia poi nella **Memory Data Register (MDR)** e, a seconda di come intendiamo utilizzare quel dato, lo indirizza appropriamente. 
   Se il dato rappresenta un'istruzione, viene spostato nel **Registro di istruzione (IR)**. 
   Inoltre, se il dato è invece un operando su cui effettueremo un'operazione, viene spostato poi in uno dei **registri generali** della CPU, che sono collegati all'**ALU (Arithmetic Logic Unit)** 
3. L'ALU prende poi i dati dai registri, eseguendo l'operazione richiesta (somma, sottrazione, divisione, etc), e il risultato viene memorizzato di questo modo in un nuovo registro. 
Per ogni operazione, quindi, i dati devono passare dalla RAM all'MDR, quindi ai registri per poi essere elaborati dall'ALU e infine memorizzati nuovamente. 
Questi processi avvengono anche in background, nascosti al programmatore, ma sono comunque fondamentali per il funzionamento del programma. 
#### Ottimizzazione e movimento dei dati
![[Pasted image 20230927211123.png]]
Notiamo come, in caso di memorizzazione di un risultato in un registro della CPU, questo risultato è "nascosto", per lo meno finchè non lo mettiamo nuovamente in memoria RAM. 
L'operazione per permettere questa notiamo essere quindi la contraria a quella appena descritta. 
Per riposizionare infatti il risultato nella RAM dobbiamo eseguire alcuni passaggi:
1. Dapprima indichiamo al "**Memory address Register (MAR)**" con l'indirizzo nella RAM in cui desideriamo posizionare il risultato appena calcolato: ead esempio, se vogliamo inserire il risultato nella cella di memoria "1000", scriveremo "1000" nella stessa MAR. 
2. Mettiamo adesso il valore del registro contenente il risultato calcolato all'interno del **Memory Data Register (MDR)**. Comunichiamo quindi alla RAM di leggere il contenuto dell'MDR (che è un dato), e di memorizzarlo nella cella specificata già nella MAR. (Il processo viene eseguito per ciascuna istruzione nel nostro programma)
3. Una volta completato il tutto torneremo adesso all'inizio; al punto cioè in cui torniamo a leggere il valore successivo dal "**Program Counter (PC)**", che è stato incrementato automaticamente dopo l'istruzione precedente. 
Tutto questo ciclo continau fino a quando raggiungiamo l'ultima istruzione; ma come fare a riconoscere l'ultima istruzione. 
Per fare ciò, andiamo a inserire un codice speciale definito come "END PROGRAM", il quale indica appunto la fine del programma. 
#### Leggere e scrivere in memoria
![[Pasted image 20230927211137.png]]
La scrittura e la memoria sono descritti da diversi comandi, quali possiamo rappresentare con la presenza di segnali definiti come "LEGGI" e "SCRIVI". 
La CPU utilizza allora i diversi segnali per comunicare anche con la memoria RAM. Quando la CPU emette allora il segnale di "LEGGI", la RAM legge il contenuto della MAR, accede alla cella corrispondente e copia poi il valore nell'MDR. 
Quando, invece, la CPU emette il segnale "SCRIVI", la RAM esegue anche l'operazione opposta: si prende qui il valore dalla MAR e lo copia nella cella indicata dall'MDR. 
#### Gli impulsi principali
Si veda però la presenza anche di istruzioni aggiuntive quali non sono però menzionate, che vengono gesitte da "**Unità di controllo**", che invia i diversi comandi all'ALU (l'unità aritmetica e logica) attraverso diversi impulsi elettrici. 
Ci sono quindi tre diversi impulsi princiapli:
- Esegui, singolo impulso che dice all'ALU di procedere con l'operazione
- Operazione, trasfroma il codice di istruzione del "**Registro di Istruzione (IR)**" in una sequenza di impulsi che dicono all'ALU quale operazione da seguire. 
- Stato, segnale di ritorno che va dall'ALU alla PSU (unità di stato e periferiche), che indica l'esito dell'operazione (se è stata un successo o ha subito errori)
La PSU gestisce inoltre le istruzioni, trasformandole in operazioni elettirche specifiche, permettendo all'ALU di effettuare i calcoli necessari. 
##### Gestione degli errori e codici
Quando l'unità di controllo restituisce però un errore si permetterà la distinzione dell'errore stesso in due diverse macrocategorie:
- Errori fatali
- Errori warning
Un errore fatale, di solito, viene definito come un errore grave che può anche causare il "crash" dell'applicazione o del sistema. 
Ad esempio, un errore fatale potrebbe essere la divisione per 0. In questo caso, il programma si interrompe anche immediatamente. Tuttavia, se l'errore non è fatale, non provoca però l'interruzione del programma. 
A seconda del sistema, potrebbe appararire un semplice avviso o "warning" a schermo
E' importante notare che ci sono vari tipi di codici che indicano anche risultati diversi. 
##### Data Path e cicli di Clock
![[Pasted image 20230927211137.png]]
Il concetto di "data path" è fondamentale e descrive il percorso che i dati seguono durante l'esecuzione delle operazioni. Per esempio, consideriamo l'operazione di somma fra due numeri, A e B. 
I valori di A e B sono inizialmente nei registri generali e devono essere spostati in registri specifici denominati A e B. Successivamente, l'unità di controllo invia anche un comando alla ALU per eseguire operazione di somma, e risultato che viene immagazzinato in un altro registro. 
Il percorso dei dati in questo caso inizia e termina nei registri. E' inoltre importante notare che l'operazione di somma richiede un singolo ciclo di data path per essere completata, ma operazioni più complesse come la divisione richiedono più cicli di clock. 
La durata di un ciclo di data path è strettamente legata anche alla frequenza di clock della CPU. La frequenza di clock rappresenta quanti impulsi l'orologio produce al secondo. Ad esempio, se la frequenza di clock è invece di 1MHz, significa che ci sono 1 milione di impulsi al secondo. 
La frequenza di clock è fondamentale anche per determinare la velocità di esecuzione delle istruzioni. Un'istruzione semplice può anche essere compltata in un singolo ciclo di clock, mentre quelle più complesse richiedono più cicli. 
La frequenza di clock e la durata dei cicli del data path sono cruciali per stabilire quante istruzioni possono essere eseguite in un determinato periodo di tempo. 
##### Frequenza di clock e ciclo di Data Path
La frequenza di clock, misurata in megahertz o gigahertz, è un aspetto chiave delle CPU. Indica quanti impulsi l'orologio produce al secondo. Ad esempio, con una frequenza di clock di un gigahertz, si generano un miliardo di impulsi al secondo. 
Questo è importante perchè determina quante operazioni possono essere eseguite anche in un determinato periodo. 
Tuttavia, è importante notare che non tutte le operazioni richiedono lo stesso tempo per essere completate. Alcune operazioni sono più complesse e richiedono più cicli di clock. Quindi, la capacità di esecuzioni di una CPU dipende dalla combinazione di frequenza di clock e quanti cicli di clock sono necessari per ciascuna operazione. 
###### Calcolo del numero di operazioni al secondo
![[Pasted image 20230927211213.png]]
Per calcolare quante operaizoni una CPU può eseguire al secnodo, dobbiamo considerare la frequenza di clock e il numero di cicli di clock richiesti da un'istruzione. Se un'istruzione richiede N cicli di clock, allora il numero di istruzioni al secondo sarà dato dalla frequenza di clock divisa per N. 
In pratica, le CPU eseguono una varietà di istruzioni, alcune richiedono un ciclo di clock, altre anche due o più. Pertanto, il numero totale di operazioni al secondo dipende dalla distribuzione di queste istruzioni. 
###### Misurare le prestazioni di una CPU
![[Pasted image 20230927211221.png]]
Per misurare le prestazioni di una CPU, vengono utilizzati i benchmark: programmi che eseguono una serie di test e operazioni standard in proporzioni appropriate. 
Questi benchmark consentono di valutare quanto velocemente una CPU può eseguire una serie di operazioni realistiche. 
Per un confronto equo fra due CPU, è essenziale utilizzare lo stesso set di benchmark su entrambe le macchine. In questo modo è possibile determinare quale CPU è più veloce e adatta anche alle specifiche esigenze. 
### Importanza dell'ambiguità nella riduzione delle dimensione dei transistor
L'ambiguità è un concetto importante nella tecnologia dei transistor. Riducendo le dimensioni dei transistor, possiamo collocarne più all'interno dello stesso spazio. 
Ciò porta a un aumento del numero di operazioni che una CPU può eseguire e, di conseguenza, a una maggiore velocità di elaborazione
### Evoluzione delle dimensioni dei transistor e dell'architettura
Nel 1971 il numero di transistor per processore era di soli 2.3k. 
Nel corso del tempo, questa cifra è cresciuta a 3 miliardi di transistor all'interno dello stesso volume. 
Questo significativo aumento ha permesso inoltre di rendere i processori più veloci. 
#### Approccio al surriscaldamento e al parallelismo
Tuttavia, esiste comunque un limite fisico alla velocità del processore dovuto proprio al riscaldamento: aumentando la velocità, si genera più calore, che, a sua volta, può danneggiare la CPU. 
Di conseguenza si è scelto di non aumentare esponenzialmente la velocità del processore, quanto più di introdurne di più. 
Questi processori possono eseguire anche operazioni in parallelo, aumentandone l'efficienza senza aumentare la velocità singola del core. 
#### Misurazione delle prestazioni col parametro MIPS
Le prestazioni dei processori sono spesso misurate anche in base al parametro MIPS (milioni di istruzioni al secondo). 
Questo valore rappresenta infatti quante istruzioni di linguaggio macchina il processore potrà anche eseguire in un secondo. 
Nel corso degli anni si noti come la capacità di esecuzione dei processori è aumentata notevolmente passando da 0.07 MIPS nel 1971 a 412.090k nel 2018. 
### Ciclo "Fetch-Decode-Execute"
![[Pasted image 20230927211239.png]]
Per semplificare la comprensione del funzionamento delle istruzioni, viene utilizzato un ciclo chiamato "Fetch-Decode-Execute". 
Si noti coe questo ciclo si compone di tre diverse fasi:
- **Fetch**: acquisizione dell'istruzione dalla memoria
- **Decode**: decodifica dell'istruzione, così da prepararla all'esecuzione
- **Execute**: esecuzione effettiva dell'istruzione.
Queste fasi, inoltre, si ripetono continuamente durante l'esecuzione delle istruzioni permettendo il corretto funzionamento del processore. 
#### Parallelismo e soluzione al problema del surriscaldamento
Oggi, i processori non solo aumentano la velocità stessa dle core, ma sfruttano il parallelismo con processori Multi-core. 
Questo approccio aiuta a risolvere anche il problema del surriscaldamento, poichè consente una distribuzione più efficiente del carico di lavoro. 
#### Ciclo Fetch-Decode-Execute
![[Pasted image 20230927211251.png]]
Il ciclo di esecuzione delle istruzioni in un processore è quindi suddiviso in queste tre fasi principali:
- **Fetch (Recupero)**: durante questa fase, si legge l'istruzione successiva dalla memoria, così come indicate dal program counter. 
  Questa istruzione viene quindi caricata nell'IR (instruction register) e il PC (program counter) viene incrementato così da puntare all'istruzione successiva. 
- **Decode (Decodifica)**: durante la decodifica, si consulta una tabella specifica nella CPU così da interpretare il codice dell'istruzione presente nell'IR. In base a questo codice vengono poi determinate le operazione da eseguire. 
- **Execute (Esecuzione)**: in questa fase, si eseguono effettivamente le operazioni specificate dall'istruzione, coinvolgendo anche l'unità di calcolo aritmetico-logica (ALU) e gli operandi necessari. 
  Questi oeprandi sono spesso rappresentati in parole bianrie di una certa lunghezza, in genere 32 bit, prelevate da memoria o registri. 
NB, queste fasi si ripetono ciclicamente per l'esecuzione continua delle istruzioni. 
### Numeri binari e rappresentazione in base diversa
![[Pasted image 20230927211305.png]]
In informatica si noti come non si usino diverse basi per rappresentare i numeri e i dati contenuti all'interno delle diverse componenti:
- **Base decimale**: base che utilizza le cifre a cui siamo abituati (da 0 a 9)
- **Base binaria**: base che utilizza unicamente cifre di 0 e 1
- **Base esadecimale**: base che utilizza le cifre da 0 a 9 per poi utilizzare le lettere che vanno da A (10 se trasformato in base decimale) a F (15 se trasformato in base esadecimale)
La rappresentazione quindi della base esadecimale può combinare cifre e lettere, rimanendo sempre in un formato binario. Ad esempio, "9B" rappresenta un numero in base esadecimale che può essere convertito in base binaria o decimale. 
#### "H" nell'esadecimale
La lettera "H" che si ritrova vicino a un numero indica la base esadecimale che viene utilizzata per rappresentare suddetto numero (che risulterà essere diverso in altra componente). Ad esempio, "20H" significa 20 in base esadecimale, che avrebbe valore diverso in altra base. 
#### Indirizzi e rappresentazione
Si veda infatti come il program counter andrà a conterrà un indirizzo esadecimale (e non decimale o binario), che potremo ad esempio rappresentare con il termine di "20H", indicando di questo modo anche il successivo indirizzo da prendere per poi prelevare l'istruzione.

#### Decofica delle istruzioni
Per decodificare un'istruzione, la CPU copia l'istruzione della RMA attraverso il bus dei dati nell'Instruction Memory Data Register (MDR) e quindi nell'Instruction Register (IR). Successivamente, nel processore, consulterà una tabella così da interpretare l'istruzione. 
Ad esempio, "AD64AL" potrebbe significare "prendi il contenuto della cella di memoria all'indirizzo 64H e aggiungilo al valore del registro AL (che ipotizziamo essere 0.4A)". Il risultato viene quindi riscritto nuovamente all'indirizzo 64H

### Esecuzione di un'operazione in tre passi
Si esamina adesso il processo di esecuzione di un'operazione di somma fra due elementi. 
Questi elementi hanno un valore specifico, e il risultato dell'operazione verrà anche memorizzato altrove. L'intero processo avverrà quindi in tre passi distinti. 
#### Primo passo: Fetch
Nel primo passo, definito come "Fetch", otteniamo un'istruzione dall'indirizzo puntato dal program counter (PC), che viene automaticamente incrementato. Ad esempio, se il PC era all'istruzione 20H, questa andrà a riprendere l'istruzione 21H. L'istruzione verrà quindi messa nell'Instruction Register (IR).
#### Secondo passo: decodifica
Nel secondo passo, decodificheremo l'istruzione contenuta invece nell'IR. Questo passo ci aiuta anche a comprendere cosa l'istruzione veramente rappresenta. Ad esempio, se l'istruzione rappresenta "AV64HL", ciò significa qualcosa di specifico che richiede ulteriori azioni
#### Terzo passo: esecuzione
![[Pasted image 20230927211324.png]]
Il terzo passo, l'esecuzione, è la porzione più intensiva in termini di operazioni; questa coinvolge diverse azioni:
1. Recupero di valori specifici dalla memoria
2. Copiare i valori nei registri
3. Sommare o operare i diversi valori ad altri prelevati
4. Memorizzare il risultato in un terzo registro
5. Infine, copiare il risultato in una porzione specifica della RAM. 
Questo ciclo notimao come si ripeta in realtà fino a quando il valore iniziale dell'istruzione cambia. Ad esempio, ci saranno valori differenti da copiare e sommare in cicli successivi. 
##### Ottimizzazioni per velocizzare l'esecuzione
Per migliorare l'efficienza e accelerare anche l'esecuzione di operazioni, è necessario considerare le ottimizzazioni. Queste ottimizzazioni mirano sempre a ridurre i tempi di latenza legati alle diverse operazioni coinvolte. Ad esempio, se il bus dei dati è lento, si potrà andare a creare un vero e porprio collo di bottiglia, anche se il processore è veloce (la comunicazione fra RAM e processore è data proprio dal BUS). 
Quindi, per ottenere prestazioni ottimali, è importante anche garantire che tutte le parti del sistema operino al meglio delle loro capacità. Le ottimizzazioni vengono anche introdotte così da ridurre il carico sul BUS migliorandone l'efficienza complessiva del sistema. 
Inoltre, anche se si ha un processore velocissimo, sarà sempre il componente più lento a determinare il tempo complessivo necessario per eseguire le diverse operazioni: per questo è importante ottimizzare tutti i componenti del sistema per evitare colli di bottiglia. 
##### Ottimizzazione dell'esecuzione delle istruzioni
Durante l'esecuzione delle istruzioni, è importante ottimizzare il processo. Un aspetto chiave è la precaricazione delle istruzioni di modo che siano protne quando devono essere invece eseguite. 
Questo solleva la domanda se dovremmo utilizzare registri dedicati per le istruzioni incisive, di modo da non doverle recuperare ogni volta. 
##### Registri per le istruzioni incisive
L'idea di utilizzare registri per contenere le istruzioni successive è stata proposta. Ad esempio, potremmo avere anche altri registri denominati come "PC, PC-1, PC-2, PC-3" che contengono istruzioni che verranno eseguite in futuro. 
Questo consente allora di prelevare le istruzioni in anticipo prima che queste siano necessarie per l'esecuzione. 
##### Prevenzione dei colli di bottiglia
Prendere le istruzioni in anticipo può migliorare anche le prestazioni complessive. 
Tuttavia, per caricare tutti i programmi direttamente nella CPU non è pratico visto che richiederebbe molta memoria. La soluzione è dividere l'esecuzione della istruzioni in due parti:
- Prelievo dell'istruzione
- Esecuzione del programma
###### Pipeline per l'esecuzione delle istruzioni
![[Pasted image 20230927211346.png]]
Un'idea più avanzata è anche l'uso di una pipeline. Invece di dividere quindi solo l'esecuzione in due fasi, la pipeline divide il flusso di esecuzioni in più fasi. Ad esempio, potrebbe essere divisa anche in 5 stadi:
- Prelievo
- Decodifica
- Caricamento
- Esecuzione
- Scrittura dei risultati
###### Funzionamento della pipeline
La pipeline ricordiamo funzionar ein modo sequenziale. Ad ogni stadio, si lavora su un'istruzione diversa. Per esempio, nello stadio 1, viene prelevata l'istruzione 1, mentre nello stadio 2, viene decodificata invece l'istruzione 1. Nel frattempo, nello stadio 1, viene prelevata l'istruzione 2 e così via. 
###### Massimizzare il parallelismo
Lo stadio 5 della pipeline scrive i risultati dell'istruzione 1 mentre altri stadi eseguono, prelevano e decodificano istruzioni successive. Questa massimizza anche il parallelismo e migliora le prestazioni complessive dell'esecuzione delle istruzioni. 
###### Simbolismo e asse dei tempi
L'asse dei tempi mostra anche cosa accade nei vari stadi del sistema in diversi istanti di tempo. Ad esempio, al clock 1, lo stadio 1 preleva l'istruzione 1, mentre al clock 2, preleva l'istruzione 2 e così via. 
##### Conclusioni sulla Pipeline
La pipeline è un approccio efficace per accelerare l'esecuzione delle istruzioni dividendo il flusso di lavoro in stadi consecutivi. Questo massimizza l'uso delle risorse del processore e migliora l'efficienza complessiva. 
### Parallelismo in un sistema sequenziale
Importante è concentrarsi come si stanno eseguendo, alla fine della pipeline, ben 5 diverse attività simultaneamente utilizzando anche solo un singolo processore. Difatti, quando lo stadio 5 viene prelevato dalla memoria RAM e immagazzinato quindi nella MAR allo stesso modo l'istruzione numero 1 è allo stadio 5, con quindi la scrittura dei risultati
#### Utilizzo di componenti specializzati
Abbiamo definito componenti in grado di lavorare separatamente su diverse attività. Questo ci consente di parallelizzare l'esecuzione, anche se di per sè è intrinsecamente sequenziale.
#### Analogia con la catena di montaggio
Una catena di montaggio è anche un esempio di parallelismo nelal vita reale. Su una linea continua, infatti, diverse stazioni svolgono azioni specifiche in sequenza. Mentre un'azione viene completata in una stazione, la successiva viene eseguita nella stazione successiva. Anche se le operazioni sono sequenziali, il lavoro procede in parallelo. 
#### Parallelismo e risparmio di tempo
Il parallelismo, anche in sequenza di operazioni, risparmia tempo. Questo è un modello dinamico di pipeline. Ad esempio, in una pipeline di 5 stadi, l'istruzione 2 non viene caricata finchè non si è conclusa l'operazione 1, causando però ritardi. 
#### Differenze fra pipelining e prefetching
Il prefetching può essere considerato una versione a due stadi del pipelining. Il prefetching infatti prevede solamente i primi due passaggi del pipelining (caricamento ed esecuzione), mentre il pipelining stesso ha invece 5 diversi stadi.
#### Varianti dei pipelining
Esistono numerose varianti del modello di pipelining. Una di queste è la "doppia pipeline", che prevede anche l'uso di due unità di elaborazione (ALU) invece di una. Qeusto consente di gestire due istruzioni per coppia. 
Le varianti possono inoltre includere pipeline con più stadi e caratteristiche specializzate. 
##### Conclusioni sul pipelining
Il pipelining è un concetto chiave nell'ottimizzazione delle prestaizoni dei processori, consentendo anche l'esecuzione di istruzioni in parallelo e migliorando l'efficienza complessiva. Le varianti del pipelining possono essere adattate in base alle esigenze specifiche del sistema. 
### Architetture pipelining e superscalari
Nel contesto delle archietetture dei processori, esaminiamo le possibilità di implementare anche il pipelining e le architetture superscalari
#### Pipelining multiplo con due ALU
![[Pasted image 20230927211401.png]]
Con due unità di elaborazione (ALU), possiamo creare due pipeline in parallelo. Ogni pipeline può includere più di 5 stadi, ma il primo stadio, che coinvolge in prelievo delle istruzioni, deve essere sequenziale. 
Successivamente, le fasi successive possono essere eseguite in parallelo su due linee, ognuna associata a un'ALU. Quindi, abbiamo un doppio parallelismo: uno sulle ALU e uno sulle operazioni prometeutiche. 
##### Limitazioni del parallelismo
Perchè due istruzioni possano essere eseguite in parallelo nello tsadio S4, non devono esserci conflitti nell'uso delle risorse, che includono i registri CPU condivisi. In altre parole, due operazioni di somma in parallelo devono evitare di utilizzare gli stessi registri condivisi. 
#### Architetture superscalari
![[Pasted image 20230927211417.png]]
Le architetture superscalari comprendono diverse sottoarchitetture, consentendo più unità di esecuzione indipendenti per varie attività tipiche dello stadio S4. Questo consente sia un parallelismo all'interno della pipeline che intorno all'intera CPU attraverso componenti specializzati. 
#### Gerarchia della memoria
![[Pasted image 20230927211425.png]]
Passando alla gerarchia della memoria, troviamo i registri come la più veloce ma limitata unità di memorizzazione direttamente all'interno della CPU. Sotto i registri c'è anche la memoria cache, che è più veloce della RAM ed è anche utilizzata per memorizzare temporaneamente i dati sensibili per accelerare l'accesso alla CPU, evitando il passaggio attraverso il bus di sistema. 
#### Memoria Cache e la sua funzione
La memoria cache è un tipo di memoria che si trova all'interno della CPU ed è notevolmente più velcoe della RAM. Essa è anche molto più piccola della stessa RAM. La sua funzioen principale è proprio quella di contenere dati temporaneamente, di modo da poterli accedere rapidamente quando necessario. Questi dati memorizzati nella cache sono una sorta di "scrivania" virtuale in cui mettiamo anche documenti importanti che dobbiamo consultare spesso. 
##### Cache vs. RAM: velocità e dimensioni
Per comprendere meglio il concetto, possiamo fare un parallelo tra la cache (scrivania) e la RAM (armadio). 
La cache è quindi come la scrivania, dove mettiamo anche i documenti che vogliamo a partata di mano in modo rapido. 
D'altra parte, la RAM è come un grande armadio dove invece archiviamo molti dati, ma richiede più tempo per accedervi. 
##### Gestione della Cache: scegliere cosa memorizzare
La scleta di cosa mettere nella cache non è semplice e anzi, coinvolge diverse tecniche, come il concetto di  "località". 
Se prendiamo dati da una parte specifica della RAM è probabile che avremo bisogno di dati vicini in futuro. Pertanto, copiamo anche i dati vicini nella cache, in modo che siano immediatamente disponibili quando ne abbiamo bisogno. 
#### Gerarchia della memoria
La memoria cache è solo una parte della gerarchia della memoria. Al di sotto della cache, troviamo anche la memoria principale (chiamata anche come RAM) che è più lenta rispetto alla cache. 
In termini di velocità, la RAM è più lenta rispetto alla cache, ma più veloce di altri dispositivi di memorizzazione. 
Inoltre, la RAM è sinonimo di memoria centrale o principale, ed è il principale luogo di archiviazione dei dati all'interno del computer. 
La sua dimensione notiamo essere significativamente maggiore rispetto alla cache. 
Si veda allora come nella gerarchia della memoria di un computer, la memoria cache svolge un ruolo centrale. 
Essa è posizionata al centro di questa gerarchia, rappresentata come una piramide, ed è colorata di rosso così da simboleggare le cache. 
Qeuste cache hanno dimensioni diverse rispetto alle tre memorie superiori, che sono volatili, cioè perdono il loro contenuto quando il computer viene spento. 
##### Volatilità delle memorie
La volatilità si riferisce alla caratteristica di perdere dati quando si spegne il computer. Le tre memorie nella parte superiore della piramide sono volatili.  Ad esempio, la RAM è un esempio di memoria volatile, in quanto perde tutti i dati quando si spegne il computer. 
##### Memorie persistenti e offline
Al contrario, ci sono memorie persistenti, come i dischi fissi o solid-state drive (SSD) che mantengono i dati anche quando il computer viene spento. Alcune memorie persistenti sono anche definite come "offline", il che significa che non sono sempre connesse al computer, ma vengono collegate solo quando necessario. 
Ad esempio, i dischi ottici, come i DVD, sono memorie persistenti offline. Anche i nastri magnetici sono stati utilizzati in passato così da memorizzare i dati. 
##### Ruolo delle memorie nella gerarchia
In sintesi, le memorie hanno il compito di memorizzare una varietà di informazioni, inclusi dati, programmi e processi di esecuzione. 
La loro posizione nella gerarchia della memoria dipende dalla loro velocità e dalla loro capacità di mantenere i dati dopo lo spegnimento del computer. 
#### Definizione di processo
Un processo è essenzialmente un programma in esecuzione. Quindi è da tenere a mente che un processo è una versione in azione del programma. Quando si clicca su un programma così da avviarlo, esso diventa un processo. I dati vengono quindi caricati nella RMA e il ciclo di esecuzione inizia per eseguire le istruzioni. 
#### Classificazione delle memorie
Le memorie possono essere classificate in base a quattro criterie principali che ho già introdotto: possono essere informazioni memorizzate come dati "volatili" o "persistenti", queste possono essere anche:
- Online, sempre disponibili
- Offline, richiedono un montaggio prima dell'uso (vi è bisogno di dispositivi precisi). 
#### Costo delle memorie
Il costo delle memorie varia in base alla loro dinamica. In altre parole, più una memoria è veloce e reattiva, più sarà costosa. Il costo è generalmente riferito all'unità di memoria, quindi si parla di costo per byte. Ad esempio, i registri sono molto costosi per byte rispetto alla stessa quantità di memoria RAM. 
I dispositivi di memorizzazione più economici per unità di memoria includono nastri e dischi elettronici. 
##### Utilizzo dei nastri
I nastri, specialmente nei centri di elaborazioni, sono comunemente utilizzati per il backup dei dati. Questi nastri possono contenere terabyte di dati e sono molto convenienti, spesso costando solo alcune decine di euro per terabyte. Questi sono ideali per i data center che devono gestire grandi quantità di dati. 

##### Relazione tra Dimensione e Costo
Tuttavia, è importante notare che all'aumentare delle dimensioni della memoria, il costo relativo diminuisce. In altre parole, il costo per unità di memoria è molto più elevato per i registri rispetto ai nastri. Ad esempio, se dovessimo memorizzare un terabyte di dati, ci costerebbe circa 100.000 euro se utilizzassimo registri, mentre sarebbe notevolmente meno costoso se utilizzassimo nastri.