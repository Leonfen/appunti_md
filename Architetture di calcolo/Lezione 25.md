# Implementazione dei semafori e metodi atomici
![[Pasted image 20240126155421.png]]
La creazione dei semafori può avvenire attraverso diverse modalità. In una definizione classica, all'interno del semaforo è presente anche un elemento cruciale: il contatore. 
Esso può anche essere gestito mediante due approcci rappresentanti metodi atomici, detti:
- Acquire
- Release
Una variabile atomica, simile al concetto di una variabile modificata da un'unica operazione, si può associare ad un metodo atomico, eseguibile da un singolo processo alla volta. Quando un processo invoca l'operazione acquire o release su un semaforo, nessun altro processo può simultaneamente eseguire la stessa operazione. 
La logica dietro questa restrizione è fondamentale: i metodi acquire e release modificano il contatore interno del semaforo. 
![[Pasted image 20240126155435.png]]
Questa restrizione impedisce che la variabile contatore sia modificata concorrentemente da più processi, evitando così situazioni di race condition. 
Tra i temrini utilizzati per indicare queste operazioni, acquire e release sono solo due degli esempi. 
In origine, queste funzioni erano anche note come "hit" e "go", dovuto all'iniziale "P" di "proper" (verifica), e "V" rappresenta l'incremento. 
Altri termini comuni comprendono anche il weight e signal, usati ad esempio di Java. 
![[Pasted image 20240126155515.png]]
## Utilizzo dei semafori
I semafori vengono impiegati quando un processo o un thread desiderano acquisire o rilasciare un semaforo, ipicamente per superare una sezione critica. 
L'acquisizione avviene attraverso il metodo acquire, mentre il rilascio avviene tramite il metodo release. Questa pratica consente di sostituire le istruzioni delle operazioni di entry ed exit section con le più semplici acquire e release. 
Il valore del contatore interno del semaforo svolge un ruolo chiave: se è negativo (o in alcuni casi anche nullo, a seconda dell'implementazione), il semaforo è anche considerato "rosso", causando la sospensione del thread che invoca l'operazione di acquire fino a quando il semaforo non ritorna "verde", ovvero fino a quando il contatore non diventa positivo. 
I semafori, pur presentando somiglianze con i lock, offrono maggiore flessibilità e una gesitone più ampia delle situazioni, consentendo quindi di affrontare la race condition in modo efficace. 
### Implementazione delle operazioni weight e signal
L'implementazione delle operazioni weight e signal può avvenire in vari modi. Ad esempio, la weight su un semaforo AS può essere realizzata tramite un loop di attesa attiva, dove si verifica costantemente se il semaforo è attivo. 
Se il contatore è inferiore o uguale a zero, il processo continua a verificare, uscendo poi dal ciclo solo quando il valore del contatore diventa maggiore di zeor. 
Successivamente, viene decrementato il semaforo, consentedo l'accesso al processo successivo. 
Le operazioni weight e signal sono fondamenali per gestire l'accesso a sezioni critiche garantendo la correttezza e sincronizzazione fra processi. 
### Gestione della mutua esclusione con semafori
![[Pasted image 20240126160102.png]]
Nel processo di sincronizzazione dei processi, l'obiettivo è garantire l'esecuzione esclusiva delle istruzioni A e B. L'esclusione è essenziale quando due processi, T1 e T2, eseguono le istruzioni A e B. 
Le istruzioni A e B richiedono quindi un'esecuzione esclusiva in quanto possono modificare variabili condivise dei processi T1 e T2. Per relizzare questa mutua esclusione, si utilizza uno strumento detto "semaforo mutens", progettato così da garantire la mutua esclusione in modo diretto
#### Uso del semaforo mutens per la mutua esclusione
![[Pasted image 20240126160523.png]]
Si parte con inizializzazione del semaforo a 1, condiviso da entrambi i processi. 
I blocchi A e B di T1 e T2 precedono con operazione di acquire e terminando poi con operazione di release. 
Supponiamo allora che T1 arrivi per primo e esegua s.acquire. L'effetto di S.acquire è il decremento di S di 1. 
Se S è maggiore di 0, T1 continua senza blocchi. Se, mentre T1 esegue A, arriva T2 e tensa S.acquire, viene bloccato perchè S è a 0. 
Quando T1 completa A ed esegue release, incrementa anche S, sbloccando così il processo successivo. 
Se T1 torna ad eseguire A mentre T2 esegue B, verrà anch'esso bloccato, assicurando mutua esclusione. 
#### Semafori per sincronizzazione sequenziale
![[Pasted image 20240126160727.png]]
Il semaforo può anche essere utilizzato così da garantire un ordine specifico di esecuzione fra due blocchi di istruzioni. Ad esempio, si desidera che il blocca A venga eseguito prima del blocco B. 
Si inizializza quindi il semaforo a 0 e si utilizza una singola acquire e release. Si colloca l'acquire prima del blocco B e la release dopo il blocco A.
Se T2 arriva prima di T1, tentando l'acquire, rimane bloccato finchè T1 non esegue A e rilascia il semaforo. Questo assicura l'esecuzione sequenziale e l'ordine desiderato fra i blocchi di istruzioni. 
![[Pasted image 20240126161015.png]]
#### Gestione prudente dei semafori per evitare il deadlock
L'uso dei semafori richiede attenzione e comprensione dei potenziali problemi derivanti da un loro utilizzo scorretto. Uno die classici problemi è il "deadlock", in cui due o più processi o thread rimangono bloccati indefinitamente in attesa di eventi causati da altri processi che a loro volta sono in attesa. 
Esempio emblematico è quello di quattro macchine in un incrocio, ognuna attende il passaggio della macchina alla sua destra. Questo scenario, seppur risolvibile con buon senso nella vita reale, in ambito di programmazione richiede un trattamento specifico. 
#### Rischio di deadlock negli utilizzi errati dei semafori
![[Pasted image 20240126161306.png]]
Immaginiamo quindi due thread, T1 e T2, che condividono due semafori: S1 e S2. 
Inizialmente, entrambi i semafori sono verdi. T1 deve acquisire S1 e S2, mentre T2 deve acquisire S2 e S1 per eseguire le rispettive sezioni di codice. 
Se entrambi i thread cercano di acquisire i semafori contemporaneamente, si verifica un blocco perpetuo. Ad esempio, se T1 acquisisce S1 e T2 acquisisce S2, entrambi cercano il secnodo semaforo bloccando l'altro thread. Nessun progresso è possibile perchè ciascun thread è bloccato nella sezione critica. 
#### Identificare e risolvere il deadlock
Il deadlock in questo caso è casuato dall'ordine non sincronizzato dell'acqusizione dei semafori da parte dei thread. T1 e T2 acquisiscono i semafori in ordine diverso, causando un blocco reciproco e perpetuo. 
Per evitare allora il deadlock, è cruciale sincronizzare l'acquisizione dei semafori in modo che i thread non si blocchino reciprocamente. 
La corretta gestione dell'acqusizione dei semafori è essenziale per garantire il corretto flusso dei processi. 
### Ottimizzazione e gestione dei semafori
L'ordinamento e l'acqusizione dei semafori rivestono un ruolo cruciale nell'evitare problematiche come il "deadlock". Nel codice in questione, l'acqusizione dei semafori avviene in un ordine diverso rispetto a quanto atteso, portando a situazioni problematiche. 
#### Risoluzione dei problemi di ordinamento dei semafori
Il cambiamento dell'ordine di acqusizione e rilascio dei semafori risolve la difficoltà principale. Se i processi acquisiscono i semafori nello stesso ordine, evitando inversioni, la situazione critica si risolve. 
L'importanza dell'ordine di acquisizione dei semafori diventa chiara per evitare blocchi indesiderati
#### Starvation e strumenti di mitigazione
![[Pasted image 20240126161836.png]]
La "starvation" è una problematica in cui un gruppo di processi rimane in attesa indefinita di risorse, causando allora inefficienza. 
Un approccio per mitigare questo problema è l'impiego di tecniche come edging o invecchiamento. Questo consiste nell'attribuire anche priorità a processi che hanno aspettato più a lungo, garantendo anche distribuzione più equa delle risorse. 
![[Pasted image 20240126161928.png]]
#### Semafori contatore per gestione flessibile delle risorse
![[Pasted image 20240126162016.png]]
I semafori contatore consentono la gestione di un numero variabile di processi che possono accedere alle risorse contemporaneamente. Qeusti semafori possonoa ssumere anche valori interni positivi, rappresentando allora il numero di permessi disponibili per l'accesso alle risorse. 
L'incremento o decremento di tali semafori avviene in base all'uso delle risorse stesse. 
### Semafori binari vs. semafori contatore.
I semafori binari consentono il passaggio di un solo processo per volta, mentre i semafori contatore possono permette anche l'accesso simultaneo a più processi di una sezione critica, gestendo quindi un numero specificato di permessi. 
### Metafora dei filosofi: semafori e risoluzione dei problemi
![[Pasted image 20240126162515.png]]
#### Il problema dei 5 filosofi
![[Pasted image 20240126162752.png]]
Il problema dei 5 filosofi rappresenta un esempio comune di utilizzo dei semafori, così da risolvere questioni di sincronizzazione e mutua esclusione. 
Cinque filosofi seduti attorno a un tavolo con un piatto di riso, ma condividendo solo cinque bacchete per mangaire, una a destra e una a sinistra di ciascuno. 
![[Pasted image 20240126163059.png]]
#### Scenari di starvation e deadlock
![[Pasted image 20240126163107.png]]
Si analizzano poi possibili scenari: la starvation, in cui un filosofo potrebbe rimanere senza poter mangiare, e il deadlock, in cui tutti i filosofi rimangono bloccati per sempre. 
La starvation potrebbe anche verificarsi quando un filosofo è circondato da altri che mangiano a turni, impedendogli di mangiare. Il deadlock avviene quando tutti i filosofi decidono simultaneamente di mangiare e cercano contemporanamente di acquisire le bacchette. 
#### Modellazione del problema e soluzioni
Per risolvere il problema, si propone anche uno pseudo-codice che utilizza semafori associati alle bacchette così da gestire l'acquisizone delle stesse da parte dei filosofi. 
Ogni filosofo esegue ciclicamente le azioni di mangiare e pensare, ma può mangiare solo se riesce ad acquisire entrambe le bacchette (destra e sinistra) tramite l'uso dei semafori. 
### Implementazione tramite semafori
L'implementazione prevede l'utilizzo di un array di semafori, ciascuno associato a una specifica bacchetta. 
Il filosofo, rappresentato come un processo, ciclicamente cerca di acquisire entrambe le bacchette tramite i semafori associati. 
L'uso dei semafori garantisce che il filosofo possa mangiare solo se entrambe le bacchette sono disponibili, evitando i problemi di starvation o deadlock.
#### Soluzioni per il problema dei filosofi mangiatori
![[Pasted image 20240126163519.png]]
##### Acquisizione simultanea delle bacchette
Nel tentativo di risolvere il problema dei filosofi che condividono bacchette per mangiare, si suggerisce un approccio in cui ogni filosofo deve acquisire contamporaneamente entrambe le bacchette: quella di sinistra e destra. 
L'indicizzazione delle bacchette è fatta considerando anche il modulo 5 delle posizioni, consentendo a ciascun filosofo di prendere entrabe le bacchette e mangiare. 
##### Rischio di deadlock e soluzioni alternative
Tuttavia, questo metodo potrebbe condurre al deadlock se tutti i filosofi cercano contemporaneamente di acquisire la bacchetta di sinistra, impedendo agli altri di ottenere la bacchetta di destra e generando un blocco complessivo. 
Ci sono allora proposte alternative che coinvolgono l'utilizzo dei semafori per proteggere le coppie di bacchette, evitando il blocco simultaneo di più filosofi. 
##### Diverse strategie di acquisizione
Altra strategia suggerita è far acquisire le bacchette in modi diversi in base alla posizione dl filosofo intorno al tavolo. 
Ad esempio, il filosofo 0 potrebbe prendere prima la bacchetta di sinistra e poi quella di destra, mentre altro filosofo potrebbe invertire l'ordine. 
Questa variazione nel modo di acquisire le bacchette può prevenire il deadlock, ma non risolve completamente il problema della starvation. 
#### Limitazioni e necessità di strumenti avanzati
Nessuna delle soluzioni proposte affronta efficacemente il problema della starvation. Per risolvere questo aspetto, è necessario ricorrere a strumenti più avanzati, come le sezioni critiche, che richiedono un livello di implementazione più sofisticato rispetto a semplici semafori. 
### Monitori: gestione della concorrenza
![[Pasted image 20240126164846.png]]
#### Introduzione
I monitori, ideati da Hans e Leroy anni af, rappresentando una struttura di dati che racchiude variabili e metodi, fornendo un ambiente protetto per la modifica concorrente della variabili. I metodi, simili ad "acquire" e "release" dei semafori, permettono di manipolare le variabili interne ai monitori
#### Metodi atomici e sospensione dei processi
![[Pasted image 20240126164945.png]]
I metodi atomici all'interno dei monitori eseguono in mutua esclusione, impedendo così l'accesso contemporaneo di altri processi a quei metodi. La sospensione dei processi può inoltre avvenire se un processo necessita di una risorse non disponibile, portandolo a sospendersi o mettersi in attesa su una condizione specifica. 
#### Gestione dell'accesso esclusivo e code
L'accesso mutuamente esclusivo nei monitori si basa sull'uso di code per regolare quindi l'entrata dei processi. Questo concetto di coda consente anche di garantire la correttezza e la fairness, consentendo a tutti i processi di accedere in modo equo. 
#### Lucchetti e mutua esclusione
![[Pasted image 20240126165302.png]]
I lucchetti all'interno dei monitori sono strumenti che garntiscono la mutua esclusività. Un solo processo alla volta può anche detenere il lucchetto, garantendo che i metodi vengono eseguiti uno alla volta. Quando un processo accede a un metodo, acquisisce il lucchetto e lo rilascia alla fine del metodo, garantendo anche la mutua esclusione. 
#### Gestione delle condizioni nei monitori
I monitori possono gestire anche condizioni specifiche come nel caso di problemi come il bounded buffer. Qui, vengono anche introdotte condizioni come "buffer vuoto" e "buffer pieno", regolando così l'accesso dei processi in base alla presenza di elementi di buffer. 
#### Utilizzo dei monitori per la gestione dei buffer
Nel contesto del bounded buffer, i monitori possono utilizzare anche condizioni come "buffer vuoto" e "buffer pieno" per regolare l'accesso die processi al buffer. Questi strumenti consentono di stabilire quando i processi possono inserire o prelevare elementi dal buffer in modo sincronizzato. 
##### Sospensione e svegliare i rpocessi in un monitor
Nel contesto die monitor, la sospensione e il successivo risveglio dei processi sono gestite attraverso condizioni specifiche. 
Quando un processo si sospende su un condizione come buffer pieno, viene inserito in una coda di attesa associata a quella specifica condizione. 
##### Gestione delle condizioni e risorse condivise
Le condizioni nel monitor funzionano come code in cui i processi vengono sospese quando non ci sono le risorse necessarie. Ad esempio, un produttore si sospende su "buffer pieno" finchè un consumatore non libera spazio nel buffer, risvegliando il produttore bloccato
##### Sbloccare processori in monitor
Nei monitor, spesso i processi di un tipo sbloccano quelli di un altro tipo. I produttori possono anche sbloccare i consumatori e viceversa, creando così interazione fra le diverse condizioni per corretta esecuzione
##### Utilizzo delle condizioni come code di sospensione
Le condizioni nel monitor funzionano come code di sospensione, dove i processi vengono inseriti quando non ci sono risorse disponibili per proseguire. Questi processi sospesi lasciano il monitor libero per altri processi in attesa
##### Esempi pratici delle conditions
![[Pasted image 20240126165903.png]]
Le conditions all'interno del monitor sono utilizzate con operazioni come "wait" e "signal", simili a quelle usate nei semafori. Ad esempio, un produttore bloccato su "buffer pieno" usa "wait" e si risveglia quando arriva un condusmoatre che utilizza "signal". 
#### Analisi pratica del monitor
![[Pasted image 20240126170414.png]]
Il monitor può essere visualizzato come una struttura ovale che contiene dati condivisi e variabili come contatori o buffer. Le condizioni come "buffer pieno" e "buffer vuoto" sono associate a code che rappresentano i processi bloccati su quelle condizioni
#### Ruolo dei metodi e manipolazione dei dati condivisi
I metodi nel monitor sono essenziali per manipolare i dati condivisi, eseguendo allora l'operazione come "PUT" e "GET" per inserire o prelevare elementi dai buffer condivisi. 
Questi metodi, atomici ed eseguiti uno alla volta, garantiscono l'accesso esclusivo ai dati condivsi
##### Accesso esclusivo e coda di ingresso
![[Pasted image 20240126170941.png]]
Per garantire quindi l'accesso esclusivo ai metodi, il monitor utilizza lock e unlock, insieme a una coda di ingresso, che regola anche l'accesso die processi ai metodi del monitor. 
![[Pasted image 20240126171358.png]]
![[Pasted image 20240126171428.png]]
### Gestione dei processi e delle code nei monitor
#### Ordine di accesso ai metodi
Nei monitor, i processi che desiderano utilizzare un metodo entrano direttamente se non vi è nessun altro in attesa. 
Altrimenti, si formano code per l'accesso ai metodi, come la "entry queue", e code specifiche per le condizioni
#### Le questioni delle segnalazioni nei monitor
Il problema principale riguarda il comportamento quando un processo sveglia altri processi che attendono una condizione all'interno del monitor. Due possibili scenari emergono da questa situazioni
#### Le signal nel monitor: differenze di approccio
Il dibattito fra Bohr e Hans riguarda come gestire il comporamento dei processi svegliati dalle signal. Una teoria suggerisce che il processo svegliato aspetti il completmaneto di quello che ha emsso la signla prima di entrare. 
L'altro suggerisce che il processo svegliato entri subito ma il processoo che ha emesso la signal debba aspettare al fine dell'altro
#### Analisi e ragionamenti su due scenari
Il dilemma su quale scenari sia più ragionevole porta a considerazioni dettagliate. 
In entrambi i casi, la priorità sembra dare vantaggio a quello già all'interno del monitor, evidenziando così una sorta di sequenza d'ingresso basata sull'ordine d'arrivo. 
#### Riflessioni su due approcci divergenti
La discussione fra i due approcci porta alla conclusione che uno dei due potrebbe favorire chi è già all'interno del monitor, mentre l'altro potrebbe favorire chi deve entrare, aspettando che chi è dentro finisca. 
#### Considerazioni finali e ricerca del consenso
Nonostante le opinioni contrastanti, entrambi gli approcci presentano motivazioni valide. L'analisi di questi scenari è cruciale per determinare un approccio che gestisca efficacemente l'ingresso dei processi svegliati dalle signal.
### Gestione dei processi e deadlock nel contesto di Mars Pathfinder
#### Approcci alla segnalazione: tempo di ingresso e sospensione
L'ingresso dei processi svegliati dalle signal in un monitor solleva una questione critica: l'opportunità di consentire al processo svegliato di entrare immediatamente o di attendere che chi ha effettuato la signal completi le sue operazioni. 
Ci sono allora diverse prospettive: quella di entrare immediatamente, di aspettare il completamento delle operazioni di chi sveglia, o una via di mezzo, dove chi sveglia termina le operazioni e chi entra lo fa alla fine dell'operazione di sveglio. 
#### Comportamenti nei monitor e problemi potenziali
L'uscita immediata dopo una signal potrebbe portare a problemi nel reingresso dei processi svegliati. Questo approccio potrebbe anche generare una situazione in cui il processo svegliato potrebbe non trovare le condizioni valide e doverle ricontrollare, portando a inefficienze nell'accesso e nell'attesa. 
#### Costi dell'attesa e implicazioni realistiche
Sebbene l'attesa basata sulla sospensione in un monitor non sia busy waiting, comporta comunque cost, come la necessità di riprovare le condizioni. Questo può anche avere impatti significativi quando applicato in situazioni reali, come nel caso di Mars Pathfinder. 
#### Problemi di Deadlock nel caso di Mars Pathfinder
L'errore nello scheduler di Mars Pathfinder ha causato seri problemi. Il sistema operativo progettato per gestire i software sul robot aveva un processo ad alta priorità, ABCDist, che attendeva una risorsa codivisa usata da un processo a priorità inferiore. Questo ha portato anche a blocco del processo a priorità inferiore, causando allora resets e malfunzionamenti del dispositivo. 
#### Implicazioni e rilevanza della gestione del deadlock
Questo esempio evidenzia anche l'importanza della gestione efficace del deadlock, poichè le inefficienze nella gestione dei processi possono causare anche gravi problemi in situazioni reali, come nel caso di Mars Pathfinder. Questa storia mostra anche come un'errata gestione della priorità e delle risorse condivise possa portare allora a malfunzionamenti significativi. 
#### Problema dell'inversione della priorità e gestione della memoria
##### Correzione dell'errore e problematica dell'inversione della priorità
L'errore dello scheduler del sistema operativo X-Wall ha causato fenomeno noto come "problema dell'inversione della priorità". Questo accade quando un processo ad alta priorità attende risorse da uno a bassa priorità, ma viene prelazionato da un altro processo, anch'esso ad altra priorità. 
Questo problema, sebbene evidente, è stato affrontato e corretto grazie a correzioni inviate da terra 
##### Atomicità e gestione dei processi
Nel contesto delle istruzioni atomiche, è cruciale garantire che l'esecuzione di un processo non venga interrotta da un altro, soprattutto quando coinvolge l'accesso a risorse condivise. 
Le istruzioni atomiche, impediscono l'inizio dell'esecuzione di un altro processo sulla stessa variabile. 
Anche se un processo può anche essere interrotto dallo scheduler, l'ambiente di esecuzione devo prevenire l'inizio di istruzioni atomiche da parte di un altro processo sulla stessa variabile. 
##### Integrazione fra CPU e RAM nella gestione della memoria
La gestione della memoria centrale è cruciale poichè i processi richiedono non solo l'uso della CPU ma anche l'accesso alla RAM. Il sistema operativo deve prendere decisioni sull'allocazione e la deallocazione della memoria per i processi, integrando così la gestione dei processi con quella della memoria. 
Esistono allora diveris algoritmi per gestiore la memoria, tutti basati su idea di una memoria come un vattore di parole accessibili in tempo costante. 
##### Ruolo del sistema operativo e istruzioni di accesso alla memoria
Il sistema operativo deve gestire le funzioni così da allocare e deallocare la memoria, decidere quali processi caricare o scaricare dalla RAM, e assicurarsi che le istruzioni di accesso alla memoria siano eseguite correttamente. 
Le istruzioni coinvolgono anche operazioni di lettura (load) e scrittura (store) fra la RAM e i registri del sistema, guidate così dall'esecuzione dei programmi e controllate da PrologCounting, che indica la prossima istruione da eseguire. 
#### Gestione della memoria: modello semplificato vs. reale
##### Modello semplificato e operativi moderni
In un modello semplificato, il sistema operativo tiene traccia anche delle aree di memoria associate ai processi utilizzando due registri: il registro base e il registro limite. 
Questi registri definiscono l'area di memoria di un processo, ma il modello reale è più complesso. Nei sistemi moderni, le aree di memoria non sono contigue; piuttosto, i blocchi di RMA sono piccoli ed allocati nei buchi liberi. 
Il sistema operativo gestisce quindi blocchi associati ai processi. 
##### Evoluzione del modello logico e fisico
Il modello logico precednete si adatta ai modelli più avanzati utilizzati oggi. 
Quando la CPU genera un indirizzo, questo viene controllato per verificare che sia compreso nell'area di memoria associata al processo. Se un processo tenta di superare questo limite, il sistema operativa genera un'eccezione che termina il processo
##### Coda di input e scarsità di RAM
La coda di input funge da limbo per i processi in attesa di essere caricati in RAM. Questa coda tende ad allungarsi quando c'è scarsità di RAM rispetto al numero dei processi in attesa di esecuzione. 
La gestione della RAM è critica; se la RAM fosse infinita, non sarebbe necessario mantenere un coda di input lunga. 
##### Binding degli indirizzi e allocazione della memoria
Il collegamento fra gli indirizzi logici utilizzati nel programma e gli indirizzi fisici nella RAM avviene attraverso il "binding degli indirizzi". Quando un programma viene caricato in memoria, non viene necessariamente copiato alla posizione zero della RAM; viene allocato nello spazio libero disponibile. 
Questa tecnica di allocazione è fondamentale per tradurre anche gli indirizzi logici in quelli fisici. 
### Approcci di allocazione della memoria
#### Allocazione continua vs. frammentata
L'allocazione continua implica un'unica area di memoria per il programma, permettendo allora un collegamento diretto fra gli indirizzi logici e quelli fisici tramite semplice somma. 
Tuttavia, l'allocaizone frammentata divide il programma in parti sparse della RAM, richiedendo quindi di localizzare ogni frammento prima di collegare gli indirizzi
#### Binding degli indirizzi in fasi diverse
Tra approcci distinti caratterizzano il binding degli indirizzi: in fase di combinazione, caricamento ed esecuzione. 
Il binding in fase di combinazione genererebbe un programma con indirizzi specifici, adatto solo a uno spazio di memoria predefinito. 
Questo approccio, seppur veloce, è estremamente limitante e non adatto a molte situazioni
#### Binding in fase di caricamento
Nell'approccio di binding in fase di caricamento, gli indrizzi nel progrmama sono relativi alla base di caricmaneto in RAM. 
Questo consente anche al programma di essere caricato in qualsiasi posizione di memoria, con indirizzo base sommato agli indirizzi logici per ottenere quelli fisici
#### Binding in fase di esecuzione 
Il binding, in fase di esecuzione, è il più flessibile: permette al programma di spsotarsi in diverse posizioni della RAM nel tempo. 
Questo metodo richiede la modifica dinamica del collegamento degli indrizzi mentre il programma è in esecuzione.
 