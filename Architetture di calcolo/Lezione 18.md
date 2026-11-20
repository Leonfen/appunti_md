# Gestione dei processi e meccanismi di sincronizzazioni
![[Pasted image 20240122111450.png]]
La gestione dei processi è un aspetto fondamentale dei sistemi operativi, coinvolgendo programmi in esecuzione che occupano risorse come la RAM, CPU e dispositivi di input/output. Il sistema operativo si occupa di creare, caricare in memoria e terminare i processi. Inoltre, gestisce operazioni come la sospensione, il ripristino e la sincronizzazione.
![[Pasted image 20240122111619.png]]
![[Pasted image 20240122111746.png]]
![[Pasted image 20240122112213.png]]
![[Pasted image 20240122112623.png]]
![[Pasted image 20240122112912.png]]
## Creazione e caricamento dei processi
Il sistema operativo assume il compito di creare processi, convertendo programmi in esecuzione. L'operazione di caricamento del programma in memoria è cruciale e gestita dal sistema operativo. Questo include anche la sospensione e il ripristino dei processi, consentendo uno scheduling efficace per l'uso condiviso della CPU.
## Sincronizzazione dei processi
La sincronizzazione dei processi è vitale per operazioni ordinate. Ad esempio, quando due o più processi condividono una risorsa come un file, è essenziale garantire l'ordine delle operazioni. I meccanismi, come i semafori o i blocchi, evitano situazioni indesiderate, assicurando che le operazioni vengano eseguite in modo coerente. La scrittura su un file richiede un lock esclusivo, mentre la lettura consente l'accesso concorrente.
## Comunicazione fra processi
I processi devono spesso scambiarsi dati, e il sistema operativo fornisce meccanismi per facilitare questo scambio. Evitando l'uso di file, che potrebbe essere lento, i processi possono comunicare direttamente attraverso la memoria condivisa o altri metodi più efficienti.
## Gestione del deadlock
Il deadlock, una situazione in cui i processi si bloccano a vicenda, è un fenomeno comune. Ad esempio, nel traffico stradale, se ogni veicolo aspetta l'altro, si crea un deadlock. Analogamente, nei sistemi operativi, il sistema deve evitare che i processi rimangano intrappolati aspettando condizioni che non si verificheranno mai. Questa gestione del deadlock è cruciale per garantire la stabilità del sistema.
### Scambio di messaggi
Quando i processi necessitano di comunicare, il sistema operativo offre due approcci principali. Il primo, denominato "scambio di messaggi", implica che il processo mittente scriva un messaggio, consegnandolo al kernel o sistema operativo. Questo messaggio viene quindi trasmesso al processo destinatario, garantendo la separazione completa delle memorie dei processi coinvolti. La system call svolge un ruolo chiave, facilitando l'invio e la ricezione dei messaggi.
### Memoria condivisa
La seconda modalità di comunicazione tra processi è la "memoria condivisa". In questo caso, il sistema operativo consente la creazione di processi con aree di memoria sovrapposte. L'area di memoria condivisa permette ai processi di condividere dati, ottimizzando il tempo senza coinvolgere il sistema operativo per lo scambio. Tuttavia, è fondamentale che il sistema operativo supporti questa sovrapposizione e gestisca le possibili interferenze.
#### Gestione della memoria e scheduling
![[Pasted image 20240122113849.png]]
Il sistema operativo assume il controllo della gestione della memoria, mantenendo traccia delle diverse aree di memoria assegnate a ciascun processo. Questa funzione è essenziale, specialmente in ambienti multiprogrammati, dove l'hardware da solo non può garantire la corretta gestione delle aree di memoria. Tecniche come i registri base e limite vengono impiegate per proteggere gli indirizzi generati dalla CPU e garantire che rimangano all'interno delle aree di memoria assegnate.
La gestione della memoria non si limita alla protezione ma include anche lo scheduling, determinando quale processo può utilizzare la memoria in condizioni di limitate risorse. Questa capacità del sistema operativo è cruciale per garantire un utilizzo efficiente della memoria disponibile.
## Gestione dei file
![[Pasted image 20240122115918.png]]
Parallelamente, il sistema operativo si occupa della gestione dei file, che sono logicamente considerati sequenze di byte. La semantica di un file dipende dall'applicazione che lo utilizza, potendo rappresentare testo, immagini o altri dati. L'aspetto logico dei file è distinto dall'implementazione fisica su disco, con il sistema operativo gestendo le operazioni di lettura, scrittura e organizzazione delle informazioni su supporti di memorizzazione.
### Struttura delle directory e ruolo delle cartelle
Le directory, o cartelle in sistemi Windows, sono considerate contenitori di file, moccorre comprendere che esse stesse sono file. In realtà, una directory è un file indice che fornisce informazioni su altri file. Sebbene comunemente le percepiamo come contenitori, sono essenzialmente indici logici associati a file specifici. Operazioni come creazione, cancellazione, ritenominazione e spostamento dei file sono tutte funzionalità fornite dal sistema operativo.
### Sistema di input/output e gestione delle periferiche
![[Pasted image 20240122120154.png]]
Il sistema operativo si occupa della gestione di tutte le periferiche attraverso un sistema di input/output (I/O). I driver delle periferiche, definiti come il "sistema operativo dei dispositivi," sono componenti indispensabili per utilizzare un dispositivo. Il sistema operativo gestisce l'aggiunta, la rimozione e l'indicizzazione di questi driver, fornendo un'interfaccia per visualizzare e gestire i dispositivi.
### Buffer caching e gestione dei dati fra dispositivi di memoria
La funzionalità di buffer caching, già discussa in precedenza, riveste particolare importanza nella gestione dei dati tra dispositivi e memoria. Questa gestione avviene attraverso i buffer presenti nei gestori dei dispositivi, facilitando la transizione efficiente dei dati. Poiché il trasferimento di dati dai dispositivi alla memoria può richiedere tempo, è essenziale gestire le attività di buffering o caching.
### Gestione della memoria in secondaria e ruolo del disco
![[Pasted image 20240122120634.png]]
La gestione della memoria in secondaria assume rilevanza, specialmente per quanto riguarda il disco. Sebbene tecnicamente sia un dispositivo di I/O, il disco si distingue dagli altri dispositivi per la sua essenziale funzione nella gestione dei processi. Il disco, come estensione della memoria, permette di utilizzare lo spazio disponibile in modo efficiente, fungendo da supporto di memorizzazione. L'introduzione del disco nei computer moderni ha portato vantaggi significativi, consentendo l'uso dello spazio su disco come estensione della memoria RAM e gestendo situazioni in cui la RAM potrebbe risultare insufficiente senza dover bloccare il sistema.
#### Estensione della RMA con disco
Nell'ottica di garantire prestazioni ottimali, l'uso del disco come estensione della RAM deve avvenire in modo circoscritto, adattandosi ai picchi di necessità del sistema operativo. Quando l'estensione del disco diventa una costante, aggiungere fisicamente più RAM diventa conveniente per evitare rallentamenti significativi.
#### Gestione della memoria secondaria: ruolo del sistema operativo
La gestione della memoria secondaria è un aspetto cruciale della funzione del sistema operativo. Questa funzione svolge diverse operazioni fondamentali, tra cui l'allocazione dei file su disco, la gestione della memoria libera (tracciando gli spazi disponibili sul disco) e lo scheduling del disco. L'allocazione dei file coinvolge la ricerca di spazi appropriati su disco per salvare i file, mentre la gestione della memoria libera tiene traccia degli spazi disponibili per determinare dove posizionare i file.
#### Schedule del disco: ottimizzazione delle richieste di accesso
Lo scheduling del disco implica la gestione delle richieste pendenti di accesso al disco. Oltre alla possibilità di servire le richieste in ordine di arrivo (FIFO), esistono strategie alternative volte a sfruttare l'architettura del disco. Ad esempio, si può ottimizzare il percorso della testina del disco, riducendo i movimenti e quindi il tempo di accesso complessivo. Questa ottimizzazione può essere raggiunta mediante tecniche di scheduling diverse da FIFO.
#### Evoluzione delle interfacce utente e comunicazioni fra computer
![[Pasted image 20240122121549.png]]
L'evoluzione delle interfacce utente è legata all'espansione delle comunicazioni tra computer. Inizialmente, quando i computer erano stand-alone, le comunicazioni erano limitate al trasferimento di file tramite dischetti. Con l'avvento dei BBS (Bulletin Board System), computer accessibili via telefono tramite modem, si aprirono nuove possibilità di comunicazione e condivisione di file. L'Internet ha poi rivoluzionato ulteriormente la connettività e l'accesso a risorse remote.
#### Architettura del sistema operativo e interfacce utente
L'architettura complessiva del sistema operativo integra tutti i servizi precedentemente descritti. I servizi, tra cui l'esecuzione di programmi, operazioni di input/output e altre attività, costituiscono l'interfaccia verso le attività del kernel. Il System Pulse rappresenta uno strato chiave che gestisce tutte le System Pulse sottostanti. Le funzioni del sistema operativo vengono utilizzate attraverso le interfacce utente, che possono essere grafiche o basate sulla linea di comando.
##### Interfacce utente: GUI e command-line
![[Pasted image 20240122122533.png]]
Le interfacce utente si suddividono principalmente in due categorie: Grafiche (GUI) e a linea di comando (Command-line). Entrambe fanno parte dell'interprete dei comandi, che traduce e esegue i comandi inseriti dall'utente. Le GUI offrono un'interfaccia visuale, mentre le interfacce a linea di comando consentono interazioni testuali più avanzate. In generale, le interfacce utente svolgono un ruolo essenziale nella facilitazione delle attività quotidiane dell'utente, offrendo strumenti intuitivi e accessibili.
###### Strutturazione di flussi di lavoro con la command line
![[Pasted image 20240122122624.png]]
La command-line interface (CLI) rappresenta un potente strumento per la strutturazione di flussi di lavoro, simile alla programmazione strutturata di linguaggi come Python. Mentre Python offre una programmazione strutturata con if, cicli, e altre strutture, la CLI è orientata a interagire direttamente con il sistema operativo. Per coloro che vogliono approfondire la scrittura di comandi strutturati per Linux, è disponibile un link con risorse utili.
###### Interfaccia utente grafica (GUI) e limiti della command line
Per gli utenti meno propensi alla programmazione, esiste l'interfaccia utente grafica (GUI), che semplifica le interazioni quotidiane con il sistema. Tuttavia, quando si tratta di compiti complessi e ripetitivi, la CLI offre un'alternativa efficiente. Gli ingegneri informatici, ad esempio, spesso si affidano alla CLI per eseguire operazioni ricorrenti o complesse.
###### Evoluzione delle interfacce a linea di comando
Negli anni '80, i computer erano dotati di un'interfaccia a linea di comando, come nel caso di MS-DOS. L'utente interagiva attraverso un prompt, inserendo comandi per eseguire varie operazioni. Questa modalità di interazione era predominante prima dell'avvento delle interfacce grafiche. Unix, con il suo shell, ha influenzato anche il design del DOS.
###### L'interprete dei comandi e struttura dei prompt
L'interprete dei comandi, come si presentava nel 1980, costituiva l'interfaccia primaria del sistema operativo. Un esempio è il command.com, che fungeva anche da kernel. Il prompt, come "C:>", indicava la disponibilità di inserire comandi. Le macchine Unix, come MacOS, conservano una struttura simile, ma introducono elementi di sicurezza, come i permessi sui file.
###### Login e controllo degli accessi
![[Pasted image 20240122123023.png]]
Al momento del login su una macchina Unix, viene visualizzato il "last login", indicando l'ultima connessione. Questo fornisce un controllo di sicurezza per rilevare accessi non autorizzati. Dopo il login, l'utente si trova nella sua directory home, pronta a inserire comandi. L'interfaccia a linea di comando fornisce solo la visione dei file autorizzati, offrendo un approccio controllato alla gestione dei dati.
###### Prompt e comandi di esempio
![[Pasted image 20240122123052.png]]
Il prompt mostra dettagli sulla macchina e sulla directory corrente. L'utente può inserire vari comandi, come l'esempio di "ssh" per la connessione remota. Un comando comune, come "rm file.txt", rimuove il file specificato. Questa interazione immediata con il sistema rende la CLI una scelta preferita per chi è abituato a lavorare con comandi diretti, offrendo un controllo dettagliato sulla macchina.
##### Gestione dei comandi e opzioni in UNIX: caso di "rm"
###### Esecuzione del comando "rm" e sue opzioni
La gestione dei comandi in UNIX, come nel caso del comando "rm" (remove), coinvolge diverse fasi. Nel caso specifico di un comando come "rm file.txt", il sistema cerca il programma "rm" sul disco, lo carica in memoria RAM, passa il parametro "file.txt" al programma, esegue il codice del programma per cancellare il file dal disco, termina il programma e restituisce il prompt.
###### Gestione di opzioni e sicurezza
L'introduzione di opzioni modifica il comportamento del comando. Ad esempio, l'opzione "-i" ("rm -i file.txt") richiede una conferma dall'utente prima di cancellare il file, fornendo un livello aggiuntivo di sicurezza. Altre opzioni come "-f" (forza la cancellazione senza conferme) e "-r" (cancella ricorsivamente le directory e il loro contenuto) offrono flessibilità nell'uso del comando.
###### Consultazione del manuale di UNIX
Per esplorare ulteriormente le opzioni e il funzionamento di un comando, gli utenti possono fare riferimento al "manuale di UNIX". Questa risorsa fornisce spiegazioni dettagliate su tutti i comandi disponibili e sulle opzioni associate, consentendo agli utenti di sfruttare appieno la versatilità del sistema operativo.
### Evoluzione dell'interfaccia utente: dalla shell al desktop grafico
#### Introduzione alla shell e creazione dei comandi
![[Pasted image 20240122123255.png]]
La shell di Windows offre un'interessante funzionalità che permette la creazione di file contenenti comandi. Ad esempio, su un sistema Mac, è possibile creare un file chiamato "primo.sh", aprire il file con un text editor e inserire comandi come "cd", "mkdir d1", "chmod 8.8.8.8 d1", e "cd d1". Questi comandi svolgono azioni come spostarsi tra directory e creare nuove directory.
#### Spiegazione dei comandi e concetto di directory utente
I comandi come "cd" (change directory) consentono di spostarsi tra le directory. Senza parametri, "cd" riporta alla directory dell'utente che esegue il comando. Ogni utente ha la propria directory, ad esempio, su Mac, la directory utente di Mario sarebbe chiamata "/mario". Pertanto, "cd" senza argomenti porta a "/mario".
#### Gestione dei permessi con comando "chmod"
Il comando "chmod" (change mode) è utilizzato per modificare i permessi di accesso di un file o una directory. Ad esempio, "chmod 444 d1" modifica i permessi della directory "d1" in modo che siano solo di lettura per tutti gli utenti. I permessi sono rappresentati da "r" (lettura), "w" (scrittura) e "x" (esecuzione), e possono essere combinati per definire l'accesso.
##### Concetto di permessi e utilizzo di bit
L'assegnazione dei permessi coinvolge tre tipi di permessi: lettura, scrittura ed esecuzione. Questi sono rappresentati da tre bit, ad esempio, "rwx". Il comando "chmod 444" assegna il permesso di sola lettura a tutti e tre i tipi di utenti. Questo approccio binario consente di definire tutte le possibili combinazioni di permessi.
#### Interfaccia utente nei sistemi operativi: da testo alle finestre
![[Pasted image 20240122123543.png]]
L'evoluzione dell'interfaccia utente ha seguito un percorso interessante. Dai primi terminali a linea di comando negli anni Sessanta, si è passati all'uso di finestre grafiche negli anni Settanta. L'introduzione del mouse negli anni Sessanta ha contribuito all'interazione con finestre grafiche, portando a innovazioni hardware significative. Il progetto Xerox Alto, sviluppato nel 1973, è stato un passo cruciale verso l'interfaccia grafica basata su finestre, portando infine all'ambiente desktop che conosciamo oggi.
##### Note sull'interfaccia utente grafica
L'ambiente GUI è strutturato in modo simile in tutti i sistemi operativi, basato sul concetto di desktop. Questo desktop, simile a una scrivania, è l'area dove gli utenti lavorano con i loro file e applicazioni. Nonostante le differenze grafiche, l'idea di avere un desktop con oggetti è stata presente fin dai primi sistemi GUI, sviluppatisi nei primi anni Settanta.
### Evoluzione delle interfacce grafiche e sistemi operativi: da Macintosh a Windows 1.0
#### Esplorazione storica delle interfacce grafiche
![[Pasted image 20240122123654.png]]
In questa sezione, daremo uno sguardo all'evoluzione delle interfacce grafiche, focalizzandoci su periodi cruciali come gli anni '80 e '90. Analizzeremo l'impatto di sistemi operativi come Macintosh e Windows 1.0, esplorando le scelte di design e le dinamiche di mercato.
#### Macintosh di Apple: innovazione e colori
Nel laboratorio degli anni '80, emerge l'acquisto degli Apple Macintosh, caratterizzati da un approccio innovativo con monitor a colori CRT e un sistema operativo basato su finestre. La grafica, seppur rudimentale, introduceva un concetto di finestra che occupava l'intero spazio visivo quando attivato.
#### Windows 1.0 e dualità con DOS
Nonostante la presenza di Macintosh, DOS e Windows 1.0 si affermarono come leader in termini numerici. Windows 1.0, un ambiente a finestre che operava su DOS, risultò più rudimentale rispetto al sistema Macintosh e agli ambienti Linux dell'epoca. Questa fase vide la coesistenza di due approcci differenti: Macintosh e il mondo DOS.
#### Monotasking vs Multitasking: scelta di Windows
Un aspetto cruciale fu la natura monotasking di Windows 1.0 e delle versioni successive fino a Windows 3.11, in contrasto con l'approccio multitasking di sistemi operativi come Linux. La scelta commerciale, il prezzo e la partnership con Intel e IBM contribuirono al successo di DOS e Windows.
#### Successo di windows: oltre le caratteristiche tecniche
Il successo di DOS e Windows non fu determinato solo dalle caratteristiche tecniche, ma anche da fattori come il prezzo e le scelte commerciali. La partnership con Bill Gates, fondatore di Microsoft, in un momento in cui c'era una mancanza di sistemi operativi per le macchine IBM compatibili, fu fondamentale.
#### Battaglia legale fra Macintosh e windows
La storia vide anche una battaglia legale riguardante l'uso del concetto di finestra da parte di Microsoft, considerato un clone di Macintosh. Sebbene fossero evidenti similitudini, piccoli accorgimenti furono adottati, come la posizione delle icone delle finestre, per sottolineare differenze.
#### Pluralità di ambienti su Linux: KDE e GNOME
Nel contesto Linux, l'ambiente delle finestre non è unico. Si sono sviluppati due filoni principali: KDE e GNOME. Entrambi open source, offrono possibilità di personalizzazione e sono utilizzati per creare distribuzioni Linux personalizzate.
#### Ambienti grafici su smartphone e android
![[Pasted image 20240122123902.png]]
L'evoluzione delle interfacce grafiche si estende ai dispositivi mobili. Android, basato su Linux, mantiene similitudini con il sistema operativo originale. Le ottimizzazioni energetiche nel kernel di Android sono progettate per prolungare la durata della batteria, riflettendo la crescente importanza di dispositivi mobili nell'ecosistema informatico moderno.
#### Interfaccia programmatore-OS: chiamate di sistema e API
##### Ottimizzazione energetica nei sistemi operativi desktop
![[Pasted image 20240122123944.png]]
In questo contesto, l'ottimizzazione energetica nei sistemi operativi desktop diviene un processo articolato, coinvolgendo la regolazione della velocità della CPU e l'opzione di sospensione (hibernation), pratiche meno comuni nei dispositivi mobili.
##### Chiamate di sistema e interfaccia programmatore
Le chiamate di sistema, o system call, rappresentano l'interfaccia attraverso la quale i programmatori invocano le funzionalità del sistema operativo. Queste chiamate vengono spesso presentate sotto forma di API (Application Programming Interface), librerie di programmazione disponibili in linguaggi come C o C++. L'API offre un set di funzioni, facilitando l'interazione tra programmi e sistema operativo.
##### Esempio di API: standardizzazione e POSIX
![[Pasted image 20240122124308.png]]
Un esempio concreto di API è la standardizzazione attraverso POSIX (Portable Operating System Interface). Questo standard definisce uniformità nelle system call, garantendo che le funzioni essenziali, come l'apertura di un file tramite la funzione "open," siano consistenti su diverse varianti Unix, compresi sistemi operativi come MacOS e Linux.
##### Vantaggi della standardizzazione: portabilità e flessibilità
La standardizzazione facilitata da POSIX consente ai programmatori di scrivere codice che può essere eseguito su varie piattaforme Unix. Questo si traduce in una maggiore portabilità e flessibilità, poiché un programma scritto per Unix può funzionare senza modifiche significative su diverse distribuzioni, inclusa MacOS.
##### Confronto fra windows e Unix: layers e standardizzazione
Mentre le chiamate di sistema in ambienti Windows sono principalmente definite da Microsoft, nel mondo Unix, la diversità delle distribuzioni richiese standardizzazione. POSIX unificò le system call, semplificando la creazione di programmi trasferibili tra diverse implementazioni Unix. Questo contrasto tra Windows e Unix ha influenzato la preferenza di alcuni professionisti per MacOS, in quanto offre una via di mezzo tra l'ambiente Windows e il vasto panorama Unix, fornendo una compatibilità con entrambi.