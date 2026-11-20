# Algoritmi di sostituzione di pagina: FIFO vs Ottimale
## Visibilità delle richieste
Per comprendere il modo in cui le richieste vengono gestite, abbiamo esplorato l'algoritmo FIFO. 
Questo metodo sostituisce inoltre la pagina più a lungo in memoria quando è necessario inserire una nuova pagina in uno spazio di frame libero. 
Tuttavia, la sua semplicità presenta un'inefficienza nota come "anomalia di Begali", in cui l'aumento dei frame può paradossalmente incrementare il numero di page fault, a differenza di quanto ci si aspetti. 
Il comportamento sebbene raro, contraddice la normale riduzione dei page fault con l'aumento dei frame. 
## Approccio ottimale  
![[Pasted image 20240128144803.png]]
L'algoritmo ottimale, rispetto al FIFO, si discosta nel criterio di selezione della pagina da eliminare. 
Qui, la decisione si basa sulla pagina meno utilizzata nel futuro immediato. 
Quando più pagine sono inoltre in memoria e si deve scegliere quale eliminare, ci si orienta verso quella necessaria più avanti nel tempo. 
La logica intuitiva favorisce anche la rimozione di pagine non richieste nell'immediato, così garantendo un'ottimizzazione nel lungo termine.
### Esempio esemplificativo
Per chiarire questo concetto, consideriamo anche una sequenza di richieste di accesso alle pagine 1,2,3,4, di nuovo 1,2,5 e così via. 
Supponiamo quindi di avere 4 frame disponibili. Le prime 4 richieste causano dei page fault, ma senza sostituzione di pagina perchè i frame sono vuoti. 
Successivamente quando la pagina 5 deve essere inserita, dobbiamo anche selezionare quale delle pagine attualmente in memoria eliminare fra 1, 2, 3 e 4. 
La sua scelta si orienta anche verso la pagina che verrà utilizzata meno presto, considerando allora la sequenza delle richieste future. 
Se la pagina 4 è la più distante nel tempo tra le presenti, viene sostituita con la 5.
Questo processo si ripete quando si arriva nuovamente alla pagina 4, e così via. 
L'algoritmo ottimale previene i page fault anticipando l'utilizzo futuro delle pagine, garantendo una gestione più efficiente della memoria. 
## Strategie di sostituzione pagina: ordine di utilizzo e algoritmi di gestione
### Predire il futuro delle pagine
La determinazione della pagina da sostituire richiede una prospettiva sul futuro. 
Consideriamo il caso di dover scegliere fra le pagine 1, 2, 3 e 4 per sostituire la pagina 5. 
L'unico punto certo è che non possiamo sostituire la pagina 5, ma rimane incerto quale fra 1, 2 e 3 dovrà essere eliminata. 
In assenza di informazioni chiare, il criterio da seguire è quello subordinato, chiamato criterio "FICO". 
Qui, fra le opzioni già disponibili, la pagina 1 viene scelta in base all'ordine FICO. 
### Algoritmo LRU: least recently used
![[Pasted image 20240128145439.png]]
L'algoritmo LRU (Least Recently used) rappresenta un approccio opposto all'ottimale. 
Si basa sulla sostituzione della pagina che è stata utilizzata meno di recente, rispetto alle altre. 
In partica, guardando un esempio con 4 frame applichiamo questo algoritmo a una sequenza di richieste di accesso alle pagine, similarmente a prima. 
Tuttavia, qui, la scelta si basa non sul futuro ma sul passato: la pagina meno recentemente usata viene sostituita con quella nuova. 
### Analisi dell'utilizzo passato delle pagine
Nell'esempio, sostituendo le pagine anche in base alla loro storia d'uso, identifichiamo la pagina che ha esperienza d'uso più antica rispetto alle altre, eliminandola in favore della nuova. 
Questo processo si ripete in base all'analisi del passato d'utilizzo delle pagine, garantendo così un'efficienza crescente nella gestione della memoria. 
### Efficienza e limitazioni degli algoritmi
Tra i tre algoritmi esaminati, l'ottimale si dimostra il più efficiente nella riduzione dei page fault, anche se presenta delle limitazioni legate alla necessità di predire le future richieste di pagine, spesso non prevedibili invece nella realtà pratica. 
## Approcci alla sostituzione delle pagine: contatori e stack
![[Pasted image 20240128150206.png]]
### Implementazione degli algoritmi di sostituzione 
L'uso dell'algoritmo ottimale è spesso impraticabile nella realtà, poichè predire il futuro delle richieste di pagina risulta difficile. 
Gli altri algoritmi di sostituzione come quello LRU, si avvicinano al comportamneto ottimale. 
L'algoritmo LRU (Least Recently Used) si basa sulla sostituzione della pagina meno utilizzata di recente. 
### Approccio basato su contatori
Opzione è data anche dall'approccio basato su contatori, dove ad ogni pagina viene associato anche un registro contatore. 
Questo registro salva poi il valore del clock nel momento in cui la pagina viene acceduta. 
Tuttavia, la ricerca della pagina da sostituire richiede la scansione di tutti i registri, un processo non efficiente con gran numero di pagine. 
### Approccio basato sullo stack
![[Pasted image 20240128150941.png]]
Alternativa più semplice è l'approccio basato su stack, che utilizza una struttura dati a pila per gestire le pagine. 
Questo stack opera seguendo la logica LIFO (last in, first out), garantendo anche la pagina più recentemente usata sia in cima allo stack. Quando si deve sostituire una pagina, viene eliminata quella alla base dello stack, corrispondente alla pagina meno recentemente utilizzata. 
#### Principio di gestione dello stack
Si immagini la struttura come una pila di piatta: si prende quindi un piatto (pagina) da qualsiasi punto e lo si mette in cima. 
Ogni volta che si usa un piatto, lo si rimette in cima, assicurando anche che l'ultimo utilizzato sia sempre lì. 
In questo modo, sostituire allora una pagina equivale a eliminare quella alla base dello stack, la più vecchia fra quelle presenti
#### Conclusione su efficienza
L'approccio basato sullo stack offre un modo più efficiente di gestire la sostituzione delle pagine rispetto all'approccio basato sui contatori. 
Utilizzando allora logica LIFO, rende facile individuare e sostituire la pagine meno recentemente utilizzata, migliorando anche la gestione della memoria. 
### Approccio di algoritmo di seconda chance nella gestione delle pagine
![[Pasted image 20240128151404.png]]
#### Soluzione intermedia fra memoria ed efficienza
Sia l'approccio basato sullo stack, sia quello basato su contatori per sostituzione delle pagine, richiedeono notevoli risorse di memoria, soprattutto con alto numero di pagine. 
Per mitigare questo impatto, spesso si ricorre all'uso di un'approssimazione dell'algoritmo LRU, come l'algoritmo di seconda chance. 
#### Concetto di seconda chance
L'algoritmo di seconda chance si basa sull'associare a ciascuna pagina un singolo bit, anzichè un contatore più ampio. 
Questo bit, inizialmente a 0, viene impostato a 1 ogni volta che la pagina viene riferita. 
#### Processo di sostituzione delle pagine
Quando si deve eliminare una pagina, si cerca una pagina con bit pari a 0. 
Se esiste, viene eliminata; altrimenti, si adotta a un criterio di "seconda chance". 
Si utilizza allora un puntatore per scorrere le pagine, anche invertendo bit della prima pagina con bit 1 che si incontra. 
Se dopo un'intera scansione tutti i bit sono diventati 0, si ripete il ciclo, ripartendo allora da dove si è interrotto. 
#### Logica della "seconda chance"
![[Pasted image 20240128153522.png]]
Il termine detto"seconda chance" deriva dal fatto che l'algoritmo non elimina immediatamente la pagina quando incontra il bit 1, ma gli dà una seconda possibilità: imposta il bit a 0, e solo se al ritorno successivo il bit è ancora 0, la pagina verrà eliminata. 
Se il bit è diventato invece 1, si riparte di nuovo col conteggio. 
#### Efficacia e punti di forza
L'algoritmo di seconda chance rende improbabile allora l'eliminazione delle pagine frequentemente utilizzate, perchè i bit vengono continuamente ripristinate a 1. 
D'altro canto, le pagine meno utilizzate hannno maggiore possibilità di essere eliminate, perchè ricevono una seconda possibilità, ma, nella seconda scansione, vengono eliminati con certezza se il bit sarà 0. 
##### Risultato finale e applicaizoni
Questo algoritmo però offre una soluzione intermedia, garantendo quindi buona gestione delle pagine senza elevato consumo di risorse. 
Esso è anche uno degli algoritmi adottati dagli informatici di modo da gestire la sostituzione delle pagine anche in modo più efficiente. 
### Ottimizzazione e diversificazione negli algoritmi di sostituzione delle pagine
![[Pasted image 20240128154153.png]]
#### Evoluzione di algoritmo di seconda chance
L'algoritmo di seconda chance, inizialmente basato su un solo bit, ha subito anche miglioramenti di modo da comprendere sia il bit di riferimento, sia il bit di modifica; così consentendo quattro diverse combinazioni possibili. 
Si propone allora di rimuovere le pagine meno cruciali, identificate anzi in base a questa nuova classificazione. 
#### Esplorazione delle classi di importanza
L'aggiuta di due bit per pagina offre anche quattro diverse classi di importanza:
- Pagine riferite e modificate
- Riferite non di recente, ma modificate
- Modificate di recente, ma non riferite
- Riferite e modificaet di recente
Si adotta infine un criterio di modo da rimuovere la pagina che si trova nella classe meno prioritaria, quando questa non è vuota. 
#### Complessità nell'implementaizone pratica
Problema emerso riguarda anche la necessità di gestire più code, essendo richiesto lo scandire di più code alla ricerca delle pagine da eliminare. 
Altri algoritmi, non inclusi negli esami, appratengono alla teoria e si basano anche sul contesto, ma non sono ampiamente usati nella pratica
##### Approccio dei contatori e l'LFU e MFU
![[Pasted image 20240128154534.png]]
Altri algoritmi, come l'LFU (Least Frequently used) e l'MFU (most frequenly used), absati sui conteggi delle volte in cui una pagina è stata utilizzata, si basano su una logica ad eliminazione. 
L'LFU elimina le pagine meno utilizzate, mentre l'MFU quelle più utilizzate
##### Complessità nell'interpretazione dei conteggi. 
Tuttavia, la valutazione basata sui conteggi potrebbe non essere sufficiente, perchè una pagina con conteggio elevato potrebbe non essere più necessaria e viceversa. 
Non si considera quindi il tempo trascroso dall'ultimo utilizzo, aspetto invece cruciale nella gestione delle pagine.
##### Considerazioni su tempo e conteggio
Il mero conteggio delle volte in cui una pagina è stata utilizzata potrebbe non riflettere la reale necessità della pagina in base a tempo intercorso dall'ultimo utilizzo. 
Questo aspetto può anche influenzare notevolmente l'efficacia degli algoritmi di sostittuizone delle pagine.
#### Esercitazione pratica con algoritmi di sostituzione
Esempio pratico dimostra l'esecuzione degli algoritmi FIFO, ottimale e Ruse, mostrando quindi la logica di inserimento e rimozione delle pagine in base anche ai frame disponibili. 
### Analisi dei metodi di sostituzione delle pagine
#### Algoritmo FIFO: tracciando la sequenza
![[Pasted image 20240128154940.png]]
L'algoritmo FIFO (first in, first out) si basa sull'ordine di inserimento delle pagine. 
Seguendo quindi analisi sequenziale, le pagine vengono sostituite nel medimo ordine in cui le stesse sono state inserite. 
Tuttavia, ciò può anche condurre ad alto numero di page fault, specialmente in situazioni la cui sequenza di accesso alle pagine non è ottimale. 
##### Algoritmo ottimale: prospettiva futuristica
![[Pasted image 20240128154950.png]]
L'approccio dell'algoritmo ottimale si focalizza sulla sostituzione delle pagine in base all'accesso futuro. 
E' un metodo che quindi richiede la previsione delle pagine meno utilizzate in futuro di modo da ridurre il numero di page fault. 
Questo approccio, sebbene teoricamente efficace, richiede anche conoscenza su accesso futuro alle pagine, che non sono sempre disponibili o prevedibili. 
##### Algoritmo NRU: analisi dell'utilizzo passato
![[Pasted image 20240128154959.png]]
L'approccio dell'algoritmo NRU (Not Recently Used) valuta il passato nell'utilizzo delle pagine. 
Considera quindi quale pagine è stata utilizzata meno di recente, piuttosto di quando è stata inserita. 
Questo può ridurre anche il numero di page fault confrontando l'utilizzo passato delle pagine, nonostante non sia sempre preciso nel valutare quale pagine sia più critica. 
##### Confronto fra algoritmi e aspetti da considerare
L'analisi comparativa di questi algoritmi mette in luce anche differenti prospettive nella sostituzione delle pagine. 
Mentre il FIFO si basa su ordine di inserimento, l'ottimale richiede conoscenze sul futuro accesso alle pagine e il NRU valuta anche l'utilizzo passato. 
Ognuno di questi algoritmi ha anche limitazioni e vantaggi specifici, necessitando di approcci anche diversificati nella gestione delle pagine di modo da ottimizzare il tasso di page fault
##### Considerazioni su implementazione e impatto sulla memoria
Valutare quindi quale algoritmo adottare dipende dall'equilibrio fra complessità di implementazione ed impatto sull'efficienza di accesso alla memoria. 
L'obiettivo è quindi ridurre il numero di page fault, senza aumentare eccessivamente carico di gestione della memoria stessa. 
#### Conclusione: approcci variabili per gestione ottimizzata
La selezione dell'algoritmo di sostituzione delle pagine è un processo cruciale quali richiede la considerazione di diverse variabili. 
L'ottimizzazione dell'accesso alla memoria richiede una comprensione approfondita di come ciascun algoritmo interpreta ed agisce sulla sequenza di accesso alle pagine.
# Ottimizzazione dell'utilizzo della memoria
![[Pasted image 20240128155206.png]]
## Crashing e trashing: impatto sulle prestazioni
L'ambito virtuale può inciampare in fenomeni come il "Crashing", un riflesso della scarsità di memoria. 
Quando la sostituzione delle pagine diventi necessaria per far spazio a nuovi programmi, l'esecuzione dei processi rallenta notevolmente, perchè il tempo è investito principalmente nella gestione delle pagine. 
Lo scheduler, cercando di mantenere attiva la CPU, potrebbe tentare di aumentare il numero di programmazioni in esecuzione, portando però a un ciclo dannoso. 
## Ciclo vizioso del trashing: analisi profonda
![[Pasted image 20240128155437.png]]
Il "trashing" è un effetto generato da questo circolo vizioso, in cui il sistema dedica più tempo allo spostamento di pagine fra memoria e disco all'esecuzione effettiva dei programmi. 
L'immagine di ciò può essere rappresentata su grafico che confronta il grado di multiprogrammazione (quanti processi sono in esecuzione) con l'utilizzo effettivo della CPU. 
### Fasi di beneficio e crollo: andamento della produttività
Inizialmente, l'auemnto del numero di programmi porta a maggiore occupazione della CPU, ma arriva un punto critico in cui il beneficio si trasforma in improvviso declino dela produttività. 
Questo fenomeno, identificato come "Crashing", rappresenta il momento in cui l'eccessiva multiprogrammazione genera più problemi che benefici. 
#### Località e paginazione: studio delle dinamiche di utilizzo delle pagine
Gli studi mirano a prevenire il "trashing" basandosi su concetto di "località". 
Le pagine vengono utilizzate in gruppi contigui, seguendo quindi logica del porgramma che si sposta fra diverse parti. 
Quando la somma degli spazi di località supera la memoria disponibili, si verifica il fenomeno del "trashing". 
#### Limite della paginazione: impatto su prestazioni del sistema
La "paginazione del genere" si maniefsta quando il numero di pagine utilizzate contempornaemnte supera capacità di memoria disponbile, anche causando movimento di pagine fra memoria e disco. 
Questo fenomeno di continuo swapping può anche influenzare negativamente le prestazioni del sistema, rallentando esecuzinoe dei programmi. 
## Ottimizzazione della sostituzione delle pagine
![[Pasted image 20240128155822.png]]
### Scelta fra sostituzione locale e globale
Per gestire la sostituzione delle pagine in memoria, esistono deu approcci:
- Sostituzione locale
- Sostituzione globale, coinvolge eliminazione di un frame per fare spazio a una nuova pagina, così selezionando fra tutti i frami allocati in memoria, indipendentemente dal processo al quale appartengono
  Noitmoa come questo metodo possa compromettere la capacità di un controllo di un processo sui propri dati di memoria, essendo soggetto a interferenza da parte di altri processi. 
#### Prevalenza dell'approccio locale
Spesso si preferisce la sostituzione locale, in cui ogni processo ha un numero di frame assegnato noto come "working set", gestito esclusivamente da processo stesso. 
In questo modo, quando è necessario eliminare una pagina, ciò avviene all'interno del porcesso e non coinvolge altri processi. 
##### Working set: concetto chiave
![[Pasted image 20240128160602.png]]
Il "working set" rappresenta l'insieme dei frame assegnati a un processo. 
Questi valori, minimo e massimo, sono determinanti. 
Il valore minimo garantisce al processo una quantità minima di memoria, mentre il massimo indica il numero massimo di frame che un processo può occupare simultaneamente. 
##### MyCycle2Windows: approccio basato su Working set
Esempio di approccio basato appunto su "Working set" è il MyCycle2Windows. 
Assegna inoltre a ciascun processo un working set minimo e un working set massimo. 
Il sistema quindi, tramite meccanismo di "trimming", periodicamente rivede ed adatta dinamicamente questi valori in base al numero di processi e memoria disponibile. 
Questo garantisce un'ottimizzazione dei frame allocati ai processi, riducendo eventuali eccessi e massimizzando l'efficienza della memoria. 
##### Dinamicità dei valroi del working set
La regolazione dinamica dei valori di working set, in base alle variazioni del carico di lavoro del sistema, consente di mantenere un equilibrio ottimale fra memoria assegnata ai processi e la memoria compelssiva disponibile, così evitando sovraccarichi eccessivi
##### Conclusioni ed approfondimento
Ci sono molte altre tecniche di genistione della memoria, ma queste metodologie offrono un quatro per ottimizzare l'allocaizone dei frame ai processi. Questi approcci consentono inoltre di mantenere un controllo più preciso anche sulla gestione della memoria, così ottimizzando le prestaizoni di sistema. 
# Interfaccia di file system e concetto di file
![[Pasted image 20240128161222.png]]
## Definizione dell'interfaccia del file system
L'interfaccia del file system rappresenta l aparte del sistema operativo che agevola l'accesso ai file.
Questa è un'entità quale offre una serie di programmi e funzionalità al fine di interagire coi file e programmi presenti nel computer. 
### Significato di File
![[Pasted image 20240128161257.png]]
Un file, in termini fondamentali, è un'unità logica di memorizzazione di dati omogenei. 
Questi dati possono essere interpretati come sequenze binarie di bit, che quando elaborati tramite software appropriato, assumo significato, come ad esempio visualizzazione di foto, o lettura di un file di testo. 
### Identificazione e nomenclatura di un file
Ogni file è identificato da un nome e, nel contesto dei sistemi operativi, può anche essere associato ad un'estensione. 
Questa, non modificandone il contenuto del file, fornisce anche indicazione all'utente sul tipo di contenuto del file stesso
### Gestione dei permessi
I file possono essere associati anche a permessi come "read", "write", e "execute". 
Questi permessi non sono direttamente inseriti nel file, ma sono invece gestiti dai direttori: strutture dati quali forniscono informazioni sui file. 
#### Classificazione dei file
![[Pasted image 20240128161849.png]]
Solitamente, i file vengono distinti in tre categorie principali:
- File di testo, contenenti caratteri comprensibili
- File sorgenti, che includono isturzioni per i processi
- File eseguibili, che possono essere eseguiti direttamente da sistema operativo
##### File testuali e binari
Una suddivisione ulteirore dei file avviene fra i file testuali (contenenti caratteri interpretabili) e file binari (contenenti dati non interpretabili come tetso). 
Gli ultimi pososno anche includere foto, progrmami, database e sistema operativo stesso. 
##### Sistema di gestione dei file
Il sistema di gestione dei file è l'architetture quale organizza i file su dispositivo di memorizzazione, come disco rigido. 
Il sistema è inoltre diversificato in base al dispositivo di memorizzazione utilizzato, come dischi fissi dei computer, dischi esterni o altri supporti di memorizzazione.
## Struttura e organizzazione del file system
![[Pasted image 20240128163456.png]]
Il file system, cuore della gestioen dei contenuti nei dispositivi di memorizzazione, presenta organizzazione gerarchica che si riflette nei file e cartelle. 
### Organizzazione gerarchica dei file
L'interfaccia del file system mostra anche una struttura gerarchica a cartelle (o directories). Queste contengono inoltre file e ulteirori sottocartelle, creando così organizzazione ad "albero" con radice che rappresenta il disco stesso
### Separazione fra visualizzazione e organizzazione fisica
E' fondamentale comprendere la distinzione fra ciò che l'utente vede (organizzazione a cartelle e file) e come il sistema operativo memorizza effettivamente i dati, ovvero blocchi di disco dedicati.
#### Attributi e gestione dei file
![[Pasted image 20240128163628.png]]
I file sono associati a vari attributi, come nome, tipo (spesso dedotto da estensione del file), posizione fisica su disco, dimensione espressa in byte, protezione (per lettura, scrittura ed esecuzione), data di creazione, modifica e accesso, nonchè i diritti associati a utente e gruppo
#### Tabella delle direttorie globali
![[Pasted image 20240128163751.png]]
Le informazioni relative ai file, come attributi e posizioni, sono registrate alla directory globale. Quesat funge anche da elenco centrale di tutti i file e relativi attributi, facilitando così l'accesso e gestione. 
#### Operazioni sui file
![[Pasted image 20240128163924.png]]
Le operazioni comuni sui file includono la creazione, lettura, scrittura, copia, spostamento e eliminazione. 
Nonostante l'idea comune che lo spostamento di un file significhi il suo trasferimento fisico, in realtà si modifica solo la tabella di riferimento della cartella, non la posizione fisica del file su disco. 
#### Tipi di file
I file possono essere di vario tipo, come eseguibili (file oggetto, script), file di testo o altri tipi specifici anche utilizzati per svolgere operazioni specifiche. 
#### Gestione delle operazioni sui file
Ogni operazione sui file richiede l'utilizzo di System call, istruzioni sottostanti che gestiscono l'operazione richiesta, come la gestione di un nuovo file o sua allocazione nello spazio disponibile su disco.
#### Organizzazione e gestione dei file: accesso e modifica
La gestione dei file coinvolge operazioni di lettura, scrittura e manipolazione, le quali richiedono allora comprensione del concetto di puntatori, accesso casuale e sequenziale, otlre a implicazioni delle operazioni eseguite sui file. 
#### Modifica e scrittura dei file
La modifica di un file implica anche la scrittura dei dati. Per effettuare quindi modifiche, è fondamentale anche avere un puntatore ai dati del file, che consente di recuperare blocchi di memoria associatia  file stesso. 
Durante la modifica i blocchi vengono copiati alla memoria del disco alla RAM, le modifiche vengono apportate e successivamente i dati modificati vengono riprotati anche sulla memoria del disco. 
![[Pasted image 20240128164119.png]]
#### Lettura e accesso casuale
![[Pasted image 20240128164129.png]]
La lettura di un file richiede anch'essa l'utilizzo di un puntatore per accedere ai blocchi associati. 
Questo accesso viene anche definito casuale quando permette di raggiugnere direttamente il blocco desiderato senza passare attraverso quelli precedenti. 
Contrariamente, l'accesso sequenziale richiede la navigazione attraverso i blocchi precedenti per raggiungere la posizione desiderata. 
#### Caratteristiche dell'accesso casuale. 
L'accesso casuale, desiderabile anche in termini di efficienza, consente la modifica di singoli elementi di un file senza dover necessariamente attraversare i dati precedenti. 
Tuttavia, il tipo di file system può anche limitare questa caratteristica, favorendo l'accesso sequenziale in alcuni casi. 
#### Cancellazione dei file e la directory
![[Pasted image 20240128164414.png]]
La cancellazione di un file comporta la rimozione della sua voce dalla tabella nella directory, ma non implica la sua completa eliminazione fisica. 
Se i blocchi non sono sovrascritti, i dati possono anche essere recuperati. 
Software specializzato può sovrascrivere fisicamente i blocchi per rendere irrecuperabili i dati cancellati. 
#### Operazioni comuni sui file
L'operazione di copia di un file implica la creazione di un nuovo file a la lettura/scrittura die dati del file originano nel nuovo file. 
Lo spostamento di un file è tecnicamente più veloce della copia, soprattutto se avviene nello stesso volume o dispositivo.
#### Monitoraggio dei file aperti
Il sistema tiene traccia dei file aperti da ogni processo mediante tabella dei file aperti presente nel Process Control Block (PCB) di ciascun processo. 
Questo monitoraggio permette inoltre di gestire l'accesso simultaneo ai file da parte di differenti processi, evitando quindi conflitti e garantendo un corretto utilizzo delle risorse. 
![[Pasted image 20240128164509.png]]
