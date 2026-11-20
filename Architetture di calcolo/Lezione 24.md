![[Pasted image 20240126103225.png]]
![[Pasted image 20240126103840.png]]
# Analisi delle operazioni concettuali e interferenze nell'esecuzione concorrente
In caso di incremento/decremento in linguaggi di alto livello come Python, ciò che sembra essere una singola istruzione si trasforma in una serie di passaggi di basso livello. Questi passaggi, se eseguiti in modo interleaved da produttori e consumatori che agiscono sulla stessa variabile, possono portare a risultati imprevisti. 
![[Pasted image 20240126103908.png]]
![[Pasted image 20240126104042.png]]
![[Pasted image 20240126104117.png]]
## Esempi di interverenza nell'esecuzione.
![[Pasted image 20240126104216.png]]
Immaginiamo un caso in cui un produttore incrementa la variabile di conteggio e un consumatore la decrementa. Se questi processi vengono eseguiti in parallelo, ma in realtà vengono alternati nell'utilizzo della CPU, potrebbe verificarsi un fenomeno di interleave tra le istruzioni, causando problemi nel risultato finale.
Ad esempio, se il produttore e il consumatore agiscono su una variabile inizialmente a 5, con il produttore che incrementa e il consumatore che decrementa, l'interferenza nell'esecuzione delle istruzioni a basso livello potrebbe portare a un valore errato per la variabile.
## Effetti dell'interleave sul risultato finale
![[Pasted image 20240126104223.png]]
![[Pasted image 20240126104515.png]]
In una simulazione, vediamo come l'interleaving delle istruzioni porta a un risultato non atteso: il produttore, bloccato prima di completare l'incremento, e il consumatore, agendo su un valore non aggiornato, generano un valore finale errato, 4 anziché 5. Se l'ordine di esecuzione delle istruzioni fosse stato diverso, ovvero se tutte le operazioni del produttore fossero state completate prima di quelle del consumatore, avremmo ottenuto il risultato corretto.
Questo esempio evidenzia come l'interferenza tra operazioni a basso livello possa influenzare il risultato finale, sottolineando l'importanza dell'ordine di esecuzione nell'ambito della concorrenza delle istruzioni di basso livello.
## Risoluzione delle race condition nelle operazioni su variabili condivise
Tornando alla precedente slide, esploriamo l'**interleaving** e i suoi impatti sui processi schedulati. È un fenomeno in cui la gestione e il blocco dei processi determinano un valore finale su una variabile condivisa, che può risultare inconsistente rispetto alle operazioni teoriche eseguite su quella variabile.
### Soluzione alla race condition
![[Pasted image 20240126104957.png]]
Esiste un modo per evitare questo problema? La risposta è sì. Se rendessimo **atomiche** le operazioni del produttore e del consumatore, ovvero indivisibili a livello basso, il problema verrebbe risolto. Ciò significa che le operazioni verdi e rosse verrebbero eseguite o completamente o non affatto. Questa soluzione, nota come **race condition**, è comune quando più processi agiscono concorrentemente su una variabile condivisa.
## Risoluzione delle race condition e leggi di Murphy
La race condition, in cui più processi manipolano concorrentemente una variabile condivisa, potrebbe generare un valore finale imprevedibile, determinato dallo scheduler. Lo scheduler, non controllabile dall'applicazione, può causare situazioni in cui un processo viene interrotto nel bel mezzo di un'istruzione.
### Prevenzione delle race condition
Sebbene la probabilità di interruzione nel mezzo di un'istruzione dipenda da vari fattori, non possiamo affidarci al fatto che il problema non si verifichi mai. La legge di Murphy, che suggerisce che le cose vadano male nel momento peggiore, ci insegna a non fidarci ciecamente che un programma funzioni senza problemi.
### Applicazioni e esempi di race condition
![[Pasted image 20240126105456.png]]
Un esempio di race condition si verifica quando due processi contemporanei richiedono la creazione di un processo e ricevono lo stesso numero identificativo, causando un conflitto nel sistema operativo.
Il riconoscimento e la risoluzione della race condition richiedono una progettazione attentamente studiata, anche se il problema potrebbe non verificarsi frequentemente nella pratica. Bisogna evitare di fidarsi ciecamente della corretta esecuzione di un programma, lavorando piuttosto su soluzioni proattive che impediscano il verificarsi di tali problemi.
### Risoluzione della race condition: concetto di sezione critica
Nella realtà, il problema della race condition non si verifica, ma perché? Il sistema operativo, consapevole di questo problema, rende atomico l'accesso alle variabili che identificano il numero di processi creati.
#### Problema della sezione critica
![[Pasted image 20240126105637.png]]
Nel sistema operativo, la race condition viene risolta attraverso il concetto di **sezione critica**. Questo problema riguarda l'accesso e la modifica di dati condivisi da parte di processi concorrenti. All'interno del codice di ogni processo, esiste una sezione in cui si modificano dati condivisi, come nel caso del produttore e del consumatore che operano sulla variabile `count`.
### Caratteristiche della soluzione della sezione critica
![[Pasted image 20240126105759.png]]
Perché una soluzione è considerata valida? Deve soddisfare tre caratteristiche: **mutua esclusione, progresso e attesa limitata**.
#### Definizione della sezione critica
La mutua esclusione è fondamentale: un processo che esegue la sua sezione critica non deve consentire ad altri processi di farlo contemporaneamente. Tuttavia, la soluzione deve anche garantire il **progresso**, assicurando che solo i processi interessati all'accesso alla sezione critica possano decidere chi vi accede.
### Requisiti della solizione della sezione critica
La soluzione deve permettere l'accesso alla sezione critica solo a chi ne ha effettivamente bisogno in quel momento. Per esempio, se una coda di persone desidera essere servita da un barista, questo deve avvenire in modo progressivo senza bloccare chi non ha intenzione di essere servito.
#### Concetto di attesa limitata
Infine, l'attesa limitata sottolinea che un processo non può essere fatto aspettare indefinitamente prima di accedere alla propria sezione critica. Deve esserci un limite al numero di volte in cui altri processi accedono alla risorsa prima che un processo entri nella sua sezione critica.
### Gestione delle sezioni critiche: approcci e concetti chiave
![[Pasted image 20240126110648.png]]
La gestione delle sezioni critiche richiede attenzione a diversi requisiti fondamentali. Vediamo come affrontare questa sfida e quali sono le soluzioni proposte per garantire l'accesso corretto e sicuro ai dati condivisi tra processi.
#### Requisiti cruciali
Nell'implementare una soluzione, è essenziale considerare tre requisiti primari: **limite di attesa, non dipendenza dalla velocità dei processi e ciclo di vita del processo**.
#### Punti chiave nella gestione delle sezioni critiche
![[Pasted image 20240126110746.png]]
Le soluzioni proposte seguono un modello comune, caratterizzato da un ciclo di vita del processo in cui ogni processo svolge ripetutamente una sequenza di azioni.
Il processo ha una fase di **accesso alla sezione critica** (entry section) per ottenere l'accesso a dati condivisi, segue la **sezione critica** in cui modifica variabili condivise, passa poi alla **sezione di uscita** (exit section) per rilasciare la risorsa della sezione critica e infine affronta una **sezione non critica** per compiere operazioni non critiche.
#### Protezione dell'accesso
L'entrata e l'uscita dalla sezione critica sono protette da codici di entry e exit section, che possono essere implementati tramite variabili condivise o tramite strumenti come i **semafori**.
Per esempio, un semaforo può essere usato per bloccare l'entrata in una sezione critica quando altri processi la stanno già utilizzando, garantendo così l'accesso esclusivo.
#### Approcci alle sezioni critiche
![[Pasted image 20240126110840.png]]
Esistono varie soluzioni, alcune proposte da autorevoli ricercatori come Dijkstra e Peterson, che affrontano casi specifici, come l'algoritmo di Peterson o gli algoritmi di Dijkstra che funzionano solo con due processi.
Per casi più generici con un numero variabile di processi, l'algoritmo di Lamport rappresenta una soluzione più complessa ma più flessibile.
#### Altri strumenti e concetti
Accanto a queste soluzioni, esistono approcci basati su **API (Application Programming Interface)** che offrono concetti come **mutex** (mutua esclusione) tramite librerie, oltre a concetti come **semafori** e **monitor**.
### Gestione delle sessioni critiche: limiti e progresso
![[Pasted image 20240126111248.png]]
Nel regolare l'accesso alle sezioni critiche, esploriamo l'Algoritmo 1, un approccio che mira a proteggere le sessioni critiche dei processi. Tuttavia, affronta limiti che ne compromettono il corretto funzionamento.
#### Limiti dell'algoritmo 1
L'Algoritmo 1 è progettato per funzionare in scenari con due processi. L'idea è di utilizzare una variabile chiamata "turno", inizializzata a 1. I processi possono accedere alla sezione critica in base al valore di questa variabile: se il turno è pari a 0, il processo 0 accede; se pari a 1, accede il processo 1. Tuttavia, questo approccio non soddisfa il requisito del progresso.
### Problemi di progresso e limitazioni
![[Pasted image 20240126112106.png]]
Il requisito del progresso richiede di dare la possibilità a chi desidera entrare nella sezione critica di farlo al momento opportuno. Qui, l'Algoritmo 1 fallisce: la rigida rotazione del turno senza considerare le effettive necessità di accesso dei processi impedisce il progresso. Ciò può portare a situazioni in cui un processo potrebbe attendere indefinitamente, nonostante potrebbe essere in grado di entrare senza conflitti.
#### Miglioramenti: vettore flag
![[Pasted image 20240126112120.png]]
Per superare questa limitazione, si propone l'uso di un vettore di bandiere (flag), un array di dimensione 2, inizializzato a false. Ogni elemento del vettore indica se un processo desidera o meno accedere alla sezione critica. Modificando il codice, l'ingresso in una sezione critica dipende ora dallo stato delle flag di entrambi i processi, consentendo un'uscita rapida dal loop di attesa se l'altro processo ha terminato la propria sessione.
#### Sintesi e passaggio successivo
L'Algoritmo 1, sebbene protegga le variabili delle sessioni critiche, non garantisce il progresso necessario. L'introduzione del vettore flag rappresenta un miglioramento che consente ai processi di decidere liberamente quando entrare in queste sezioni senza dover attendere senza motivo. Tale approccio è un passo avanti verso una gestione più efficiente delle sessioni critiche nei sistemi multi-processo.
#### Risoluzione del problema del progresso: soluzione di peterson
L'approccio precedentemente esaminato, pur apparentemente risolvendo il problema del progresso, presenta ancora una criticità importante. Se entrambi i processi desiderano accedere contemporaneamente alla sezione critica, potrebbero bloccarsi indefinitamente, rimanendo intrappolati nei rispettivi cicli di attesa.
#### Criticità della simultaneità di accesso
Immagina i processi 0 e 1 entrambi interessati ad accedere alla sezione critica. Se entrambi eseguono istruzioni di dichiarazione di ingresso contemporaneamente, si verifica un blocco reciproco: il processo 0 attende che la flag di 1 sia true mentre il processo 1 attende la flag di 0, creando un loop di attesa infinito. Questo problema potrebbe non presentarsi facilmente in esecuzioni normali, ma potrebbe emergere in circostanze eccezionali, portando a un blocco permanente.
#### Soluzione di peterson
![[Pasted image 20240126112457.png]]
Considerando gli approcci precedenti, la soluzione di Peterson combina l'idea di contorno con quella della dichiarazione di ingresso (flag) per ottenere una soluzione corretta al problema delle sezioni critiche. Questa combinazione consente di superare il rischio di blocco reciproco quando entrambi i processi vogliono accedere contemporaneamente alla sezione critica. La soluzione di Peterson emerge come un miglioramento dei precedenti approcci, fornendo una gestione più sicura e robusta delle sezioni critiche nei sistemi multi-processo.
### Algoritmo di peterson e la risoluzione delle criticità
L'algoritmo di Peterson, sorprendentemente, nasce dalla combinazione di due approcci non funzionanti. È l'unione di tali approcci che, insieme, risolve efficacemente il problema della sezione critica.
#### Variabili e funzionamento generale
Ogni processo P con un identificativo I utilizza sia la variabile TARNO (un intero 0/1) che un vettore booleano FLAG di dimensione 2, indicando l'intenzione di ingresso.
#### Strategia d'ingresso
Nell'entry section, il processo dichiara l'intenzione d'entrare, imposta il turno a J (dell'altro processo), e attende solo se l'altro desidera entrare e il turno è a lui associato.
#### Sottigliezze dell'esecuzione concorrente
L'interessante complessità sorge se due processi eseguono simultaneamente lo stesso codice. La variabile TARNO, condivisa, determina il turno, ma la sua modifica simultanea dai due processi implica che alla fine avrà un solo valore (0 o 1).
#### Garanzia di progresso e evitare blocchi
L'algoritmo di Peterson risolve la sezione critica senza provocare blocchi simultanei di entrambi i processi. Se uno desidera entrare mentre l'altro non lo desidera, non si verifica alcun blocco. La variabile TARNO, alla fine, impegna un solo processo alla volta.
#### Algoritmo ottimizzato per il progresso
![[Pasted image 20240126113250.png]]
L'algoritmo di Peterson supera le limitazioni delle soluzioni precedenti, fornendo una gestione robusta delle sezioni critiche. Grazie alla combinazione di concorrenza e aspetti sequenziali, garantisce che un solo processo alla volta acceda alla sezione critica, affrontando i rischi della simultaneità senza compromettere il progresso.
### Strategia del numeratore di Lamport: coda e accesso ordinato
![[Pasted image 20240126113830.png]]
Leslie Lamport, ispirato alle code dei supermercati, ideò un approccio con numeri per garantire un accesso ordinato alle sezioni critiche. Tuttavia, questa soluzione richiede un'ulteriore gestione nel contesto dei computer.
#### Confonrti e ordinamento dei numeri

I numeri generati come identificatori dei processi potrebbero esser ripetuti ma, seguendo un doppio ordinamento (valutazione del numero e del Process ID), determinano chi accede. Se due processi prendono lo stesso numero, il Process ID decide chi attende.
#### L'approccio Lamportp
![[Pasted image 20240126114002.png]]
L'algoritmo di Lamport generalizza il concetto di accesso ordinato. I dati condivisi comprendono due vettori: `choosing` (dimensione n, inizializzato a false) e `number` (dimensione n, inizializzato a 0), indicando se il processo ha scelto un numero e il numero stesso.
#### Strategia d'ingresso e uscita
Il codice si basa sull'assegnazione del numero, considerando il massimo dei numeri già assegnati e aggiungendo uno. L'ingresso e l'uscita dalla sezione critica richiedono una dichiarazione esplicita (`choosing`) seguita dall'assegnazione del numero (`number`).
#### Processo d'assegnazione numerica
![[Pasted image 20240126114219.png]]
Prima dell'assegnazione del numero, il processo indica la propria intenzione (`choosing`) e quindi determina il numero da prendere, considerando il massimo dei numeri degli altri processi e assegnandosi uno più grande. Questo approccio assicura un accesso ordinato alla sezione critica.
### Controllo sequenziale e aspettativa nei processi
L'algoritmo di Leslie Lamport richiede una gestione attenta per garantire l'accesso ordinato ai processi. La sequenza delle operazioni e l'attesa sono fondamentali per assicurare un funzionamento efficace.
#### Strategia di aspettativa sequenziale
Dopo aver scelto il numero, ogni processo entra in un ciclo che attende che tutti gli altri processi abbiano terminato la scelta del numero. Questo assicura che nessuno entri nella sezione critica finché ci sia almeno un processo con un numero più piccolo o non abbia finito la scelta del numero.
#### Aspettativa dell'interrompibilità dei processi
Il processo deve attendere che tutti abbiano smesso di scegliere il numero. Questo perché la natura interrompibile dei processi può causare interruzioni anche in punti imprevisti, come la scrittura dei numeri assegnati. Solo quando tutti i processi hanno terminato, indicato da `choosing d` diventato false, è possibile procedere.
#### Processo nell'accesso sequenziale
L'algoritmo rispetta il concetto di progresso, permettendo ai soli processi interessati all'accesso di partecipare alla decisione. Questo avviene mediante il controllo dei numeri assegnati ad altri processi, assicurando che la scelta sia fatta esclusivamente considerando quelli con numeri ancora da assegnare.
Questo approccio garantisce un accesso ordinato alla sezione critica, considerando l'interrompibilità dei processi e aspettando che tutti abbiano completato la scelta del numero.
### Ottimizzazione e concetti avanzati nell'accesso condiviso
![[Pasted image 20240126115441.png]]
#### Passaggio al lock per un utilizzo efficiente della CPU
In contesti in cui numerosi processi devono controllare risorse condivise, l'uso dei `lock` offre un metodo più efficiente rispetto al `visi-weighting`. Questo strumento di alto livello sostituisce l'entry section e l'exit section con operazioni di acquisizione e rilascio del lock, semplificando il controllo degli accessi e la gestione delle sezioni critiche.
![[Pasted image 20240126115552.png]]
#### Concetto di istruzione atomica e implicazioni
Un'altra nozione fondamentale è quella di "istruzione atomica", ovvero un'istruzione che non può essere interrotta. Questo concetto è cruciale per evitare le raise condition, come nel caso delle operazioni `counter più uguale 1` e `counter meno 1` nel problema produttore-consumatore. L'utilizzo di istruzioni atomiche garantisce un'esecuzione senza interferenze, consentendo solo due scenari di esecuzione validi, ma comunque risultanti nella corretta gestione delle risorse condivise.
#### Ordine e interferenze nelle istruzioni di basso livello
![[Pasted image 20240126115651.png]]
L'interleaving, o interferenza tra istruzioni di basso livello, non si verifica più nelle operazioni atomiche. Anche se l'ordine interno delle istruzioni di alto livello rimane costante, l'intercogliamento tra operazioni non si verifica più, garantendo solo due scenari possibili che conducono entrambi al risultato corretto.
#### Variabili atomiche e loro ruolo
![[Pasted image 20240126115740.png]]
Le "variabili atomiche" rappresentano variabili su cui tutte le operazioni sono atomiche per definizione, assicurando che le modifiche su queste variabili avvengano in modo indivisibile. Queste variabili sono soggette solo a istruzioni atomiche, garantendo un controllo rigido sull'accesso e sulla manipolazione di tali dati condivisi.
#### Introduzione al concetto di lock mutex
![[Pasted image 20240126115924.png]]
Il `lock mutex`, o "lucchetto di mutua esclusione", è un'entità astratta che prevede due sole operazioni: `lock` (chiudi) e `release` (rilascia). Il concetto può essere implementato in diversi modi, spesso attraverso una variabile booleana chiamata `available`, gestendo l'accesso alle risorse condivise in modo sicuro e organizzato.
Questi concetti avanzati offrono un metodo più efficiente e controllato per gestire l'accesso a risorse condivise, evitando interferenze tra processi e garantendo un utilizzo ottimale della CPU.
#### Ottimizzazione dell'accesso con i locks e la sospensione
##### Implementazione concettuale del lock
Nell'implementazione concettuale, le funzioni `acquire` e `release` controllano la variabile `available`. Mentre l'acquisizione del lock avviene quando `available` è `false`, il rilascio avviene quando diventa `true`. Questo concetto può essere implementato come un meccanismo per controllare l'accesso a sezioni critiche.
##### Utilizzo pratico del lock nel codice
Nella pratica, l'utilizzo di un `lock` è semplificato attraverso funzioni già disponibili nel linguaggio. Utilizzando `acquire` per l'accesso e `release` per l'uscita dalla sezione critica, si garantisce un controllo efficiente e sicuro delle risorse condivise senza la necessità di implementare direttamente il lock.
##### Busy waiting e spin lock: limitazioni e soluzioni
![[Pasted image 20240126120413.png]]
Il `busy waiting`, o l'attesa continua, rappresenta un problema in contesti con molti processi, poiché richiede un controllo costante delle variabili. Il `spin lock`, che implica una continua verifica per acquisire il lock, può essere inefficiente su un gran numero di processi. Per superare queste limitazioni, si adotta la sospensione dei processi come soluzione, inviando i processi in attesa quando non possono accedere alle risorse condivise. La sospensione evita l'uso continuo della CPU, migliorando l'efficienza complessiva.
##### Processi sospesi e risveglio
![[Pasted image 20240126120811.png]]
I processi possono essere sospesi quando non è il loro turno per accedere a risorse condivise. Durante la sospensione, il processo va in uno stato di dormienza fino a quando un altro processo, uscendo dalla sezione critica, non lo risveglia. Questa tecnica migliora l'efficienza riducendo il consumo della CPU nei momenti in cui l'accesso alle risorse non è possibile.
##### Implementazione ottimizzata dell'accesso a risorse condivise
L'utilizzo di locks e sospensioni ottimizza l'accesso alle sezioni critiche, evitando l'attesa continua e permettendo ai processi di attendere in uno stato dormiente fino a quando non possono accedere alle risorse. Questa metodologia migliora significativamente l'efficienza del sistema in situazioni con numerosi processi e risorse condivise.
#### Ottimizzazione dell'accesso: busy waiting vs. sospensione
##### Confronto fra stati di attesa
Il `busy waiting` mantiene costantemente lo stato di `aligning`, mentre la soluzione basata sulla `sospensione` alterna lo stato `running` con `waiting`, creando un pattern più efficiente. È evidente che l'approccio della sospensione è notevolmente più efficiente rispetto al busy waiting.
##### Ruolo dei semafori: rivoluzione dell'architettura
![[Pasted image 20240126120848.png]]
I `semafori`, ideati da Dijkstra, rappresentano un'importante innovazione nell'ambito della mutua esclusione e della sincronizzazione dei processi. Nonostante Dijkstra abbia avuto una storia controversa con algoritmi passati, è stato riconosciuto per aver introdotto questa soluzione cruciale, che ha avuto un impatto fondamentale negli sviluppi futuri dei sistemi operativi moderni.
##### ACM turing award ed eredità dei semafori
Dijkstra, nonostante alcune controversie in giovane età, è stato insignito dell'ACM Turing Award a soli 42 anni, un riconoscimento di prestigio nell'ambito dell'informatica. Questo premio si deve non solo ai semafori, ma anche alla sua contribuzione a vari aspetti formali che hanno influenzato lo sviluppo dei sistemi operativi moderni. I semafori verranno esplorati più approfonditamente nella prossima lezione.