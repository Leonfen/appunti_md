# Struttura del file system in Unix e directory principali
![[Pasted image 20240129161040.png]]
Unix si distingue per la sua struttura di file system, che differisce da Windows principalmente nella sintassi dei percorsi. 
In Unix, i percorsi sono descritti con direzione opposta rispetto a Windows: la barra in alto a sinistra indica la direzione. 
Questo dettaglio è quindi fondamentale nella navigazione dei percorsi
## Struttura di cartelle
![[Pasted image 20240129161136.png]]
Caratteristica peculiare di Unix è anche l'uso di numeri e la sua struttura di cartelle. 
Ad esempio, la directory **/users** o **/home** contiene le cartelle degli utenti come Tony, Dave e Pete. 
Queste cartelle rappresentano inoltre gli spazi personali di ciascun utente sulla macchina Unix. 
Importante notare è la differenza fra **/users** (**/home**) e **/usr**. 
La prima contiene le cartelle degli utenti, mentre **/usr** è solitamente destinata ai programmi principali del computer, come software di Office Automation o applicazioni come Google Home, Excel e simili, che risiedono in **/usr/bin**. 
Il file system di Unix ha due cartelle binarie: **/usr/bin** per i programmi applicativi deglu utenti e **/bin** direttamente nella root per i programmi essenziali del sistema, indispensabili quindi per le funzionalità di base come gestione dei file e operazioni di base. 
La directory **/dev** contiene i file descrittori dei dispositivi. 
Ad esempio, uqnado is installa una stampante, viene creato un file come **/dev/printer1**, consentendo l'utilizzo di quel dispositivo. 
Altra cartella chiave è **/etc**, che contiene tutti i file di configurazione della macchina, inclusi i file cruciali come le password e altre impostazioni di configurazione. 
In Unix, ogni file è identificato da un percorso unico, il **path name**, che include il percorso completo per accedervi nella root. 
![[Pasted image 20240129161151.png]]
Questo consente inoltre di individuare specifici file, ad esempio **/users/gen/pers/at.html**. 
Infine, per orientarsi nel file system Unix, il comando **pwd** indica la posizione attuale a partire dalla root, mentre **cd** (change directory) sposta l'utente nelle directory desiderato, portandolo di default nella propria home directory se non specificato diversamente. 
![[Pasted image 20240129161242.png]]
## Struttura e funzionamento del file system: concetti fondamentali
![[Pasted image 20240129161707.png]]
Per comprendere il funzionamento del sistema, è cruciale distinguere fra **interfaccia** e **implementazione**. 
L'interfaccia descrive i riferimenti del sistema, mentre l'implementazione descrive la rappresentazione dei file come "blocchi" su disco. 
Il concetto chiave da considerare è quello di **blocco**: sequenza di byte collocati nella stessa posizione del disco. 
Il disco magnetico, ad esempio, è composto da cilindri suddivisi in settori, ognuno dei quali contenente tracce che ospitano i blocchi. 
La dimensione di un blocco può inoltre varire, ad esempio da 512 byte a dimensioni maggiori, a seconda delle scelte dei progettisti del sistema. 
Nell'ottica dei file quindi, è cruciale pensare a essi come un insieme di blocchi. 
La lettura di un file richiede inoltre lettura di tutti i suoi blocchi. 
![[Pasted image 20240129163028.png]]
### Organizzazione dei blocchi nel file system
I blocchi possono inoltre essere organizzati in modi diversi: possono essere infatti contigui o sparsi su disco, collegati tramite puntatori, simile al concetto di linked list. 
Le strutture dati, come la linked list, trovano applicazione in diversi contesti, inclusi i sistemi di file
#### Livelli e moduli del file system
L'implementazione del file system può essere vista come una serie di **livelli**, che gestiscono funzionalità di basso livello fra applicazioni e dispositivi. 
Ad alto livello troviamo inoltre il **file system logico**, denominato "interface", che offre strumenti per manipolare, proteggere e riprodurre file. 
#### Struttura del file system: moduli e driver
Il **modulo di organizzazione dei file** si occupa della divisione dei file in blocchi e della loro gestione
Il **file system di base** si posiziona ancora più in basso rispetto al concetto di blocchi, gestendo allora l'accesso ai dischi. 
#### Ruolo dei Driver dei dispositivi
I **driver dei dispositivi** sono fondamentali per gestire la fisica lettura e scrittura dei dati su un dispositivo. Il sistema operativo invia inoltre richieste al driver di modo da recuperare specifici blocchi, mentre il driver, basandosi sull'hardware, esegue le operazioin fisiche necessarie
#### Funzionamento dei file system ed esempi pratici
I file system, sebbene complessi, sono cruciali nel funzionamento del sistema. 
Esempi noti includono NTFS e FAT utilizzati su Windows, con verie specifiche e adattamenti per supportare diverse tecnologie e dispositivi. 
#### File system: strutture e funzionamento di File System
![[Pasted image 20240129163909.png]]
In un sistema operativo, diversi file system svolgono ruoli specifici e gestiscono file di diverse dimensioni. Ad esempio, **NTFS** di Windows può gestire file di dimensioni nell'ordine dei gigabyte.
##### Evoluzione dei file system in linux e famiglie di File Systemm
In Linux, l'evoluzione ha portato alla famiglia degli **Extended File System (EXT)**, con la versione **EXT4** che attualmente rappresenta uno dei file system più diffusi. Anche i file system utilizzati sui dispositivi Mac derivano da Unix, come **APFS (Apple File System)**, simile a **Excel System**.
##### File System specializzati e utilizzati in specifiche piattaforme
![[Pasted image 20240129164120.png]]
Piattaforme come Google hanno sviluppato i propri file system, ad esempio il **Google File System** utilizzato nei data center di Google, noto anche come **Big Files**, specializzato nel mantenere dati in forma tabellare, come nel caso di Gmail.
##### Strutture dati e implementazione del file system
![[Pasted image 20240129164336.png]]
L'implementazione del file system richiede diverse strutture dati, alcune memorizzate sul disco e altre in memoria. La RAM detiene informazioni temporanee, mentre quelle permanenti sono conservate sul disco.
##### Caricamento e gestione del sistema operativo
Quando il computer si accende, il **master boot record** sul disco indica al sistema operativo dove trovarsi. Il sistema operativo viene quindi caricato in memoria (RAM) dalla ROM e avvia il kernel, eseguendo le istruzioni necessarie.
##### Gestione delle partizioni e manipolazione dei file
Per lavorare con le partizioni su un sistema, si caricano in memoria i **blocchi di controllo dei volumi**, contenenti informazioni cruciali su dimensioni e struttura della partizione stessa. Analogamente, il **blocco di controllo della directory** viene caricato in RAM quando si accede a una directory.
##### Passaggio di informazioni fra disco e RAM
Tutte le manipolazioni avvengono tra la memoria RAM e il disco, con un doppio passaggio: prima le informazioni vengono caricate in RAM, quindi vengono manipolate.
#### Strutture di dati fondamentali: file control block e iNODE
![[Pasted image 20240129165458.png]]
Il **File Control Block (FCB)** è una struttura di memoria che contiene informazioni sui file in uso. In Unix, è conosciuto come **iNode**, contenente informazioni come permessi, orari di creazione, dimensioni del file e puntatori ai blocchi associati al file.
##### Organizzazione dei blocchi e dei puntatori nel File Control Block
L'iNode può contenere direttamente i **puntatori ai blocchi dati** o **puntatori a nodi** che indicano i blocchi dei dati. Questi elementi sono cruciali per il corretto funzionamento e la gestione dei file nel sistema.
##### Gestione dei File System e strutture dati coinvolte
![[Pasted image 20240129165801.png]]
Nella gestione dei file system, le informazioni memorizzate in memoria si presentano come tabelle, note con diversi nomi, come ad esempio le "tabelle di montaggio". Queste contengono informazioni sui volumi attivi e montati al momento.
##### Strutture di supporto per esecuzione e manipolazione del file
Le "strutture di directory" sono tabelle che temporaneamente supportano l'esecuzione fornendo informazioni sulle directory utilizzate dai processi in esecuzione. Similmente, le "tabelle dei file aperti" contengono i "file control block" associati ai file aperti.
##### Processo di apertura e gestione dei file
![[Pasted image 20240129172711.png]]
L'apertura di un file da disco coinvolge il kernel che cerca le informazioni della directory in base al nome del file. Successivamente, il "file control block" viene caricato nella tabella dei file aperti per consentire l'accesso ai dati del file.
##### Lettura ed accesso ai file aperti
![[Pasted image 20240129172738.png]]
Le letture attraverso le tabelle dei file aperti avvengono sia attraverso la tabella del processo che quella generale, garantendo la coerenza dell'accesso ai file e prevenendo conflitti di scrittura simultanea.
##### Gestioen dei file system virtuali
![[Pasted image 20240129172755.png]]
Il concetto di "file system virtuale" agisce come intermediario tra l'interfaccia utente e i diversi file system specifici presenti su un disco. Esso traduce i comandi dell'utente nei linguaggi specifici dei vari file system, semplificando così l'interazione con i diversi tipi di file system.
![[Pasted image 20240129173038.png]]
### Gestione delle directory ed approcci alternativi
Le directory possono essere gestite tramite una lista lineare o una tabella hash, contenendo informazioni sui file al loro interno.
#### Metodi di allocazione dei file su disco
![[Pasted image 20240129173053.png]]
##### La semplicità delle liste e sue limitazioni
La differenza tra due modalità di gestione dei dati su disco, lista e puntatore, è evidente. La lista, struttura di base con nomi collegati tramite puntatori, è intuitiva e semplice, ma può essere inefficace in operazioni complesse.
##### Variatni delle liste: ordinate e la ricerca binaria
Le liste possono essere migliorate nell'efficienza attraverso varianti come le liste ordinate. Queste facilitano la ricerca grazie all'ordine alfabetico, rendendo la ricerca binaria una strategia efficiente e rapida.
##### Vantaggi e svantaggi nell'allocazione contigua
I blocchi di file su disco possono essere allocati in modo contiguo, dove ogni file occupa un insieme consecutivo di blocchi. Questa allocazione è vantaggiosa per l'accesso casuale e sequenziale, ma richiede spazio contiguo e può portare a frammentazione esterna.
##### Efficienza delle tabelle Hash per ricerca veloce
Le tabelle hash, familiari per la loro efficacia, possono essere impiegate per una ricerca veloce. Calcolando l'hash di un nome, è possibile identificare rapidamente la lista di collisioni contenente nomi con lo stesso hash.
##### Differenze fra allocazione contigua, concatenata e indicizzata
![[Pasted image 20240129173451.png]]
Per l'allocazione dei blocchi su disco, tre metodi principali sono in uso: l'allocazione contigua, concatenata e indicizzata. L'allocazione contigua supporta l'accesso casuale, ma richiede spazio contiguo, mentre l'allocazione concatenata usa puntatori ma può causare frammentazione. L'allocazione indicizzata offre un equilibrio, utilizzando un indice per accedere ai blocchi.
##### Sfide nell'allocazione contigua e tecniche di migliroamento
![[Pasted image 20240129173745.png]]
L'allocazione contigua presenta sfide, come la ricerca di spazio contiguo libero e la frammentazione esterna. Le tecniche di deframmentazione e la gestione attenta sono necessarie per mitigare tali problemi e ottimizzare l'uso del disco.
##### Conversione fra blocchi logici e fisici
Nel contesto di blocchi logici e fisici su disco, la conversione di un blocco logico (numerato da 0) in un blocco fisico è una sfida analoga a quella della paginazione. Richiede una mappatura accurata per determinare la corrispondenza tra i blocchi logici e fisici.
### Traduzionoe logica in fisica: allocazione contigua
#### Metodo di conversione: accesso diretto e divisione
![[Pasted image 20240129174136.png]]
Nell'allocazione contigua, tradurre un indirizzo logico in uno fisico è diretto. Una semplice divisione dell'indirizzo logico per la dimensione del blocco fornisce il numero del blocco e la posizione relativa all'interno di esso. Questo metodo consente l'accesso diretto ai dati mediante operazioni aritmetiche di divisione.
##### Esempi di accesso: operazioni aritmetiche per identificare posizioni
Attraverso operazioni aritmetiche di divisione, è possibile accedere a posizioni specifiche in un file con allocazione contigua. Utilizzando il risultato della divisione e il resto, si individuano i blocchi pertinenti e le posizioni interne, consentendo l'accesso rapido a dati specifici.
##### Accesso effettivo: utilizzo della RAM per accesso diretto
Sebbene si parli di accesso diretto sul disco, in realtà, il blocco relativo viene trasferito nella RAM per permettere l'accesso effettivo. Grazie all'accesso diretto supportato dalla RAM, si accede direttamente al blocco, rendendo l'intera operazione veloce ed efficiente.
![[Pasted image 20240129174914.png]]
##### Limitazioni dell'allocazione contigua: problemi di spazio e esponsabine dei file
L'allocazione contigua presenta limitazioni: se il file cresce e non c'è spazio consecutivo disponibile, diventa impossibile espanderlo. Una soluzione è l'estensione del file stesso, dove il puntatore indica un'altra area del disco per l'espansione.
###### Allocazione concatenata: vantaggi e limiti
![[Pasted image 20240129175016.png]]
L'allocazione concatenata collega i blocchi tramite puntatori al blocco successivo. Sebbene risolva il problema dello spazio inutilizzato, introduce l'inconveniente dell'accesso sequenziale: per accedere a un blocco specifico, occorre attraversare tutti i precedenti.
##### Sfida nella gestioen dell'accesso diretto: limiti  nell'allocazione concatenata
![[Pasted image 20240129175454.png]]
Nell'allocazione concatenata, se si desidera accedere a un blocco specifico, è necessario attraversare tutti i blocchi precedenti, poiché non esiste un accesso diretto. Questo è il trade-off per eliminare lo spazio inutilizzato.
#### Allocazione concatenata: accesso sequenziale e puntatori
##### Spostamento della testina: problemi dell'accesso sparsamento posizionato
Nell'allocazione concatenata, la distribuzione sparsa dei blocchi sul disco richiede alla testina di spostarsi ampiamente per recuperare i dati, a differenza di quando i blocchi erano contigui, facilitando l'accesso continuo.
##### Struttura dei blocchi: dimensioni e puntatori successivi
![[Pasted image 20240129175743.png]]
I blocchi, pur avendo dimensioni di, ad esempio, 512 byte, contengono principalmente puntatori al blocco successivo oltre ai dati effettivi. Questa struttura implica che una percentuale del disco sia occupata dai puntatori, modificando il mapping tra indirizzo logico e posizione del blocco.
##### Calcolo dell'accesso: divisione e posizioni interne
Per accedere a un blocco specifico in un'allocazione concatenata, la divisione dell'indirizzo logico per la dimensione del blocco (512 byte meno uno per il puntatore) fornisce la posizione del blocco a cui accedere. Il numero ottenuto indica i passi da compiere per raggiungere il blocco desiderato.
##### Accesso sequenziale: percorsi per identificare il blocco
Nell'allocazione concatenata, accedere a un blocco specifico richiede passare attraverso i blocchi precedenti. Ad esempio, per raggiungere il blocco 2, bisogna prima passare per i blocchi 9, 16, 1 e 10. Questo tipo di accesso non è diretto ma sequenziale.
##### Implicazioni e limiti: accesso sequenziale e struttura dei blocchi
L'allocazione concatenata, pur facilitando l'aggiunta di nuovi blocchi, richiede un accesso sequenziale che comporta il controllo dei puntatori di blocco per raggiungere quelli desiderati, sottraendo dall'efficienza dell'accesso diretto.
### FAT: lavorazione concatenata con accesso diretto
![[Pasted image 20240129180000.png]]
#### Sintesi dell'approccio: unione di vantaggi fra concatenata e continua
L'intento è combinare i vantaggi dell'allocazione concatenata e continua, ottenendo un accesso diretto efficiente. Sebbene non si possa realizzare l'accesso diretto puro nell'allocazione concatenata, si applica un escamotage per avvicinarsi all'efficienza dell'allocazione continua.
#### Tabella di allocazione dei file (FAT): ottimizzazione per l'accesso
![[Pasted image 20240129180355.png]]
Si propone di spostare i puntatori dai blocchi all'inizio del disco, creando una tabella con i successori di ciascun blocco. Questa tabella, posizionata strategicamente, consente di tracciare l'ordine dei blocchi senza contenere direttamente i dati.
#### Accesso e ricostruzione dei blocchi: utilizzo della tabella FAT
La FAT permette di determinare l'ordine dei blocchi necessari a un file. Consultando la tabella, si identificano i blocchi che compongono il file senza necessariamente cercare la posizione fisica di ciascun blocco, semplificando notevolmente l'accesso sequenziale.
#### Vantaggi e criticità della FAT: efficienza e vulnerabilità
Sebbene la FAT ottimizzi l'accesso, se essa si corrompe, l'intero disco diventa inaccessibile. A differenza dell'allocazione concatenata semplice, dove il danno interessa solo i file presenti nella parte danneggiata, qui una corruzione della FAT compromette l'intero disco.
##### Rischi e soluzioni: duplicazione della FAT
Per mitigare questo rischio, in molti sistemi la FAT viene duplicata in posizioni diverse sul disco. Questa duplicazione può avvenire all'inizio e alla fine o all'inizio e a metà disco, riducendo il rischio di perdita totale dei dati in caso di danneggiamento della FAT.
### Modalità di gestione dei file: allocazione indicizzata
![[Pasted image 20240129180651.png]]
#### Struttura della gestione dei File basata su allocazione indicizzata
![[Pasted image 20240129180913.png]]
Questa terza modalità, l'allocazione indicizzata, adotta un approccio diverso per organizzare i file. Il file stesso è diviso in una serie di blocchi, e questi blocchi sono elencati all'interno di un blocco chiamato "blocco indice". L'indirizzo del blocco indice contiene i numeri e i nomi dei blocchi che contengono effettivamente i dati.
#### Benefici e limitazioni dell'allocazione indicizzata
![[Pasted image 20240129180926.png]]
Questo metodo consente l'accesso diretto ai blocchi, ma ha il limite della dimensione massima del file, determinata dalla quantità massima di puntatori che possono essere memorizzati nel blocco indice. Ad esempio, se ogni blocco indice contiene 512 puntatori a blocchi, il massimo spazio per il file sarà 512 x 512.
#### Struttura dei blocchi indice e accesso ai file
I blocchi indice possono puntare ai blocchi di dati sparsi sul disco. Per accedere a un blocco specifico, si utilizza l'indirizzo logico diviso per la dimensione del blocco indice, permettendo di individuare il blocco desiderato tramite la riga del blocco indice e la posizione specificata all'interno del blocco.
#### Superamento dei limiti della dimensione dei file
![[Pasted image 20240129181523.png]]
Se la dimensione massima del file viene superata, si applicano soluzioni a più livelli. Si utilizza un approccio multidivello, dove un blocco indice di primo livello punta a blocchi di secondo livello, ampliando la capacità di memorizzazione a un cubo del numero di blocchi, superando i limiti di dimensione.
#### Approccio ibrido e implementazioni avanzate: esempio di UNIX
![[Pasted image 20240129181541.png]]
In ambito operativo, UNIX adotta un'indicizzazione ibrida, combinando strategie indicizzate per ottimizzare la gestione dei file, garantendo una gestione efficiente e flessibile, superando i limiti di dimensione dei file attraverso un approccio multidimensionale.
### Metodi di allocazione e scelta delle strutture dati per i file
![[Pasted image 20240129181727.png]]
#### Accesso ottimizzato con allocazione indicizzata
La valutazione indicizzata si adatta efficacemente sia ai file di piccole che grandi dimensioni. Quando trattiamo file di dimensioni limitate, i puntatori ai blocchi sono direttamente inclusi nel file control block, consentendo un accesso immediato ai primi 12 blocchi, ad esempio.
#### Strategie per file di dimensioni crescenti
Per file più grandi, si adotta un blocco indice di primo livello, permettendo l'accesso ai dati tramite puntatori. Se la dimensione del file supera i limiti dei blocchi disponibili, si passa a blocchi indice successivi, fino a un massimo di tre livelli, ampliando progressivamente l'accesso ai dati.
#### Scelte e decisioni nell'allocazione dei file
La scelta del metodo di allocazione dipende dalle dimensioni dei file e dagli obiettivi specifici. Ad esempio, i file system progettati per supportare dispositivi come le penne USB sfruttano una struttura di allocazione basata sulla File Allocation Table (FAT), ottimizzando l'efficienza per questi dispositivi.
#### Aspetti cruciali: affidabilità e gestioen dello spazio libero
L'affidabilità è fondamentale nella progettazione di file system per garantire la protezione dei dati da danneggiamenti del disco. Alcuni file system sono concepiti per minimizzare il rischio di perdita dati in caso di danneggiamento, mentre la gestione dello spazio libero richiede strutture dati come il bitmap, rappresentando la disponibilità dei blocchi attraverso un vettore di bit.
#### Ottimizzazione della rappresentazione dei dati liberi
Il vettore di bit, essendo una rappresentazione compatta e precisa, è utilizzato per rappresentare lo spazio libero su un disco. Esistono strutture dati alternative come i Bloom filters, che pur essendo più compatte, forniscono una risposta probabilistica sull'occupazione dei blocchi, non offrendo la stessa precisione del vettore di bit.
![[Pasted image 20240129182818.png]]![[Pasted image 20240129183125.png]]![[Pasted image 20240129185255.png]]
![[Pasted image 20240129185606.png]]
![[Pasted image 20240129185616.png]]![[Pasted image 20240129191815.png]]
![[Pasted image 20240129192034.png]]![[Pasted image 20240129192255.png]]
![[Pasted image 20240129192308.png]]
![[Pasted image 20240129192322.png]]
![[Pasted image 20240129192409.png]]
![[Pasted image 20240129192431.png]]
![[Pasted image 20240129192609.png]]
![[Pasted image 20240129192629.png]]![[Pasted image 20240129193934.png]]
![[Pasted image 20240129195711.png]]
![[Pasted image 20240129195811.png]]![[Pasted image 20240129195904.png]]
![[Pasted image 20240129195922.png]]![[Pasted image 20240129200003.png]]
![[Pasted image 20240129200026.png]]