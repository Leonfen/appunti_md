
# Struttura del sistema operativo e processo di avvio
![[Pasted image 20240121105434.png]]
Il sistema operativo è una componente fondamentale di un computer e si compone di diverse parti, ciascuna delle quali con un ruolo specifico. Si inizierà analizzando la struttura del sistema oeprativo, evidenziandone i concetti chiave
![[Pasted image 20240121105454.png]]
## Nucleo del sistema opeartivo
![[Pasted image 20240121105747.png]]
Il sistema operativo è suddiviso in diverse parti, fra cui il nucleo (o kernell), che rappresenta la componente sempre attiva del sistema. Il kernel gestisce il funzionamento dell'automata e include i programmi di sistema, che sono strumenti d'ausilio per l'itnerazione fra sistema operativo e utente. 
## Programmi di sistema e applicativi
I programmi di sistema non fanno parte del kernel ma servono per facilitare l'interazione col sistema operativo. Successivamnete, ci sono i programmi applicativi, software di vario genere, come quelli produttività individuale e i videogiochi, che vengono installati a aprte. 
## Middleware nei sistemi opeartivi mobili
Nei sistemi operativi mobili, come quelli degli smartphone, oltre al kernel, c'è uno strato chiamato "middleware". Questo strato include librerie che sono fondamentali per gli sviluppatori di applicazioni mobili. Le librerie consentono quindi di adattare le applicazioni ai dispositivi mobili con schermi più piccoli, quantità di memoria limitata e processori efficienti. 
## Bootstrap
Il bootstrap è un programma che si trova in tutte le macchine ed è responsabile di avviare il sistema operativo quando il computer si accende. Questo programma è memorizzato nella ROM (read only memory) e appartiene a una categoria speciale chiamata "firmware". Il Bootstrap verifica i componenti essenziali del computer, carica il sistema operativo in RAM e avvia poi il kernel. Per trovare il sistema operativo, il Bootstrap legge il Master Boot Record (MBR) del disco fisso, che fornisce l'indirizzo del sistema operativo.
## Processo di avvia del sistema operativo e interruzioni
![[Pasted image 20240121110904.png]]
### Avvio del sistema operativo
L'avvio del sistema operativo implica la copia del programma kernel nella ROM e avvio dell'esecuzione del kernel. Una volta che questo è attivo, il programma di bootstrap viene disattivato, e il kernel inizia a gestire tutte le operazioni dels istema, fra cui l'avio di programmi di sistema e interfaccia a finestre. 
### Ruolo del bootstrap
Il proramma di bootstrap è immutabile e si trova nella ROM, una memoria di sola lettura. Esso è inoltre responsabile di verificare l'algebra essenziale del computer, come la RAM, e di cercare informazioni sul sistema operativo sul disco fiso, specificamente nel Master Boot Record (MBR). Il MBR fornisce inoltre l'indirizzo del sistema operativo, che viene quindi caricato in RAM e poi avviato. 
### Gestione delle opzioni multiple
Il MBR può indicare la presenza di uno o più sistemi operativi su disco, consentendo all'utente di scegliere quale avviare. Questo meccanismo è utile per le configuraizoni di dueal boot o single boot, in cui si ha un solo sistema operativo. Una volta che il kernel è caricato, gestisce poi le attività fondamentali del sistema. 
### Interruzioni
Gli eventi, noti come "interruzioni", possono essere generati dall'hardware o dal software. Le interruzioni hardware sono spesso generate da controlli dei dispositivi, ad esempio, il controllore della tastiera. Quando un tasto viene premuto, il controllore avvia un'interruzione alla CPU per comunicare l'evento. Le interruzioni software sono generate dal software tramite chiamate di sistema, note come "system call", e comunicano alla CPU di eseguire specifiche operazioni. 
### Gestione delle interruzioni e proprietà
Nella gestione delle interruzioni, aspetto fondamentale è l'uso di system call e la gestione delle interruzioni hardware e software. 
#### Ruolo del system call
Le System call sono funzioni del sistema operativo che eseguono operazioni specifiche, come aprire un file, scrivere in un file o stampare un file. Queste chiamate di sistema sono richieste da un componente hardware o software e vengono gestite dal sistema operativo.
#### Generazione delle interruzioni
![[Pasted image 20240121114059.png]]
Le interruzioni possono essere generate da hardware o software. Quando un'interruzione viene generata, il software richiede al sistema operativo di eseguire una specifica aizone tramite una system call. Le interruzioni hardware sono spesso generate da dispositivi, come il controllore della tastiera.
#### Gestione delle interruzioni
Quando un'interruzione è generata, la CPU interrompe l'attività corrente e si mette a disposizione per gestire l'interruzione. Il sistema operativo possiede un vettore di interruzioni, che consiste di un elenco di routine con priorità specifiche, associato a ciascun codice di interruzione. La CPU recupera l'indirizzo della routine relativa all'interruzione ricevuta e la esegue. 
#### Interrompere l'esecuzione corrente
![[Pasted image 20240121114622.png]]
L'interazione con le interruzione fa sì che la CPU sospenda l'esecuzione del programma in corso e salvi le informazioni sul processo in esecuzione. L'interazione con le itnerruzioni comporta la sospensione temporanea dell'esecuzionee  il ripristino successivo del flusso di esecuzione precedente. 
#### Priorità delle interruzioni
Nei computer moderni, le interruzioni possono avere priorità diverse, con alcune interruzioni considerate più importanti di altre. Questo sistema consente di gestire interruzioni con priorità elevata prima di quelle con priorità inferiore. 
#### Interruzioni mascherabili e non mascherabili
Le interruzioni mascherabili possono essere temporaneamente disattiva, mentre le interruzioni non mascherabili non possono essere disattivate. Questo sistema consente di garantire che alcune interruzioni critiche non vengono mai ignorate. 
#### Gestione delle interruzioni in computer moderni
Per le architetture di calcolo più moderne, si adotta un approccio basato su più flussi di interruzioni e si fa uso del meccanismo di interruzioni disattivabile. Questo sistema consente al sistema operativo di gestire efficacemente le interruzioni hardware e software. 
#### Ruolo del gestore delle interruzioni
Il gestore delle interruzioni è un componente del kernel del sistema operativo responsabile della gestione di tutte le interruzioni. Questo gestore svolge un ruolo cruciale nella gestione delle interruzioni e nel salvataggio dello stato dei processi interrotti.
#### Salvataggio dello stato di un processo
Quando un processo viene itnerrotto, il gestore delle interruzione salva lo stato del processo. Questo stato include il program counter e il contenuto dei registri della CPU utilizzati dal programma in quel momento. Queste informazioni vengono temporaneamente memorizzate nella RAM. 
#### Priorità delle interruzioni
![[Pasted image 20240121115445.png]]
Nei moderni sistemi informatici, le interruzioni possono avere diverse priorità. Alcune interruzioni sono considerate più importanti di altre. Questo sistema consente di gestire le interruzioni con priorità elevata prima di quelel con priorità inferiore. 
#### Gestione dei dispositivi hardware
![[Pasted image 20240121115642.png]]
Per gestire efficacemente i dispositivi hardware, il sistema operativo tiene traccia dello stato di ciascun dispositivo. Ogni dispositivo è associato a un numero e uno stato, come "libero" o "occupato". Inoltre, i dispositivi occupati hanno una coda di processi in attesa di utilizzare il dispositivo. 
#### Driver di dispositivo e controllore
Ogni dispositivo hardware è accompagnato da un controllore hardware e da un driver software. Il controllore è una parte integrante del dispositivo e non può essere acquistato separatamente. Il driver, invece, è un software che funge da intermediario tra il sistema operativo e il dispositivo hardware. 
#### Operazioni di input-output
![[Pasted image 20240121115944.png]]
Le operazioni di input-output (I/O), come la lettura (Read) e la scrittura (Write), coinvolgono il sistema operativo. Quando un programma richiede un'operazione di I/O, il sistema operativo gestisce l'interazione fra il programma e il dispositvo hardware tramite interruzioni. 
#### Gestione dell'attesa
![[Pasted image 20240121120252.png]]
Quando un'operazione di I/O richiede del tempo, la CPU non rimane inattiva. Il sistema operativo può gestire altre operazioni o interruzioni, consentendo al processo di riprendere l'esecuzione quando l'operazione di I/O è completata. 
### Operazioni I/O e comunicazione dei risultati
Quando un'operazione di I/O viene completata, il risultato viene comunicato al programma utente che ha effettuato al richiesta. Questa comunicazione è essenziale per il controllo e il completamente delle operazioni. 
#### Approccio sincrono vs. approccio asincrono
![[Pasted image 20240121120828.png]]
Nell'approccio sincrono, il processo utente effettua una richiesta di I/O al kernel, che, a sua volta, coordina l'operazione tramite driver del dispositivo e gestiore delle interruzioni. Durante l'operazione, il processo rimane in uno stato di attesa. Nel caso dell'approccio asincrono, il processo utente riceve il controllo immediatamente dopo aver effettuato la richiesta di I/O. L'operazione di I/O procede in background, e i dati vengono comunicati al processo quando l'operazione è completa. 
##### Scelta fra approccio sincrono e asincrono
La scelta fra l'approccio sincrono e asincrono dipende dalla natura del programma e delle operazioni. I programmi che richiedono immediatamente i risultati dell'oeprazione possono preferire l'approccio sincrono. Tuttavia, se un programma ha attività alternative da svolgere durante un'operazione di I/O in sospeso, l'approccio asincrono può essere vantaggioso per ottimizzare i tempi e migliorare l'efficienza complessiva. 
##### Gestione dei buffer
![[Pasted image 20240121121310.png]]
Per gestire le operazioni I/O in modo efficiente, vengono utilizzati i buffer. I buffer sono piccole memorie temporanee che contengono dati da scrivere o da leggere tra la RAM e i dispositivi. Questi buffer disaccoppiano i sottosistemi, consentendo ai dati di essere temporaneamente memorizzati prima di essere trasferiti nella RAM. 
#### Flusso delle operazioni
Notiamo come il flusso delle operazioni include il ruolo del controllore del dispositivo oltre che il trasferimento dei dati fra il buffer, RMA e processo utente. Le operazioni I/O coinvolgono spesso diverse fasi, come la lettura da un dispositivo e la successiva scrittura nella RMA o viceversa. I buffer giocano un ruolo chiave in questa gestione. 
#### Gestione dei dati fra RAM e dispositivi
Nel prcoesso di input-output, i dati della RAM vengono copiati nel buffer del dispositivo. Successivamente, il dispositivo, quando ha la possibilità, trasferisce questi dati sul disco o su altri supporti. Il buffer svolge un ruolo cruciale in questa catena di operazioni, agendo come una coda per disaccoppiare il richiedente (CPU) dal servente (dispositivo). 
#### Ruolo del buffer
Il buffer è una memoria temporanea che permette di mantenere i dati in attesa fra le operazioni di I/O e la RAM. Questo disaccoppiamento è fondamentale per garantire una transizione agevole fra i vari stadi delle operazioni di I/O. 
#### Dettagli delle operazioni di I/O
![[Pasted image 20240121122702.png]]
Il processo di input-output inizia il driver del dispositivo, che, su richiesta del sistema operativo, carica nel controllore del dispositvo i valori necessari per l'operazione. Questo processo implica la configuraizone dei registri del controllore in base al tipo di azione richiesta (ad esempio, lettura o scrittura). 
#### Utilizzo del DMA (Direct Memory Access)
L'utilizzo del meccanismo DMA (direct memory access) è introdotto come soluzione per ottimizzare le operazioni di I/O, specialmente quando i dati sono numerosi e complessi. Il DMA permette ai dispositivi di trasferire direttamente i dati dalla memoria senza dover passare per il buffer e il bus. 
#### Funzionamento del DMA
Con il DMA, i dati letti dai dispositivi possono essere trasferiti direttamente in una parte specifica della RMA senza necessità di passare attraverso il buffer e il bus. 
Questo meccanismo elimina anche il coinvolgimento della CPU in questo passaggio e acceleare il trasferimento dei dati in modo notevole. 
#### Risparmio di overhead
L'overhead, il costo aggiuntivo sostenuto epr la gestione delle operazioni I/O, è notevolmente ridotto con utilizzo del dMA. Questa tecnica è particolarmente utile per dispositivi che richiedono alto volume di dati e per ottimizzare le risorse di elaborazione della CPU.
La gestione dei dati e delle operazioni I/O richiede un equilibrio tra l'efficienza e il risparmio di risorse. Il meccanismo DMA offre un'opzione vantaggiosa per il trasferimento diretto dei dati, riducendo l'overhead e consentendo alla CPU di concentrarsi sulle attività princiapli di elaborazione. 
### Mutli-tasking e sistemi real time: ottimizzazioni per architetture di calcolo
![[Pasted image 20240121123331.png]]
#### Multi-tasking e time sharing:
Il multi-tasking, conosciuto come "time sharing", rappresenta un'evoluzione significativa nell'utilizzo della CPU. In questo contesto, i processi vengono eseguiti in modo alternato e sono limitati a una quantità di tempo prestabilita, chiamata "quanto di tempo". Questo approccio crea l'illusione che i processi stiano eseguendo in parallelo, sebbene la CPU li gestisca sequenzialmente. Questa tecnica è fondamentale per le applicazioni interattive, consentendo risposte rapide ai comandi degli utenti. 
#### Gestione dei processi
![[Pasted image 20240121124810.png]]
Quando più processi candidati sono pronti per l'esecuzione, entra in gioco il componente chaive del controllore delle architetture di calcolo: lo "scheduler della CPU". 
Questo modulo si occupa di selezionare quale processo eseguire successivamente, contribuendo così a garantire un uso efficiente delle risorse. 
![[Pasted image 20240121124925.png]]
##### Sistemi Real time
![[Pasted image 20240121124933.png]]
I ssitemi real time costituiscono un'altra categoria di architetture di calcolo. Questi sistemi sono progettati per rispettare vincoli temporali rigorosi, con tempi di risposta spesso nell'ordine dei millisecondi. I sistemi real time sono ampiamenti utilizzati in settori come automazione industriale, medicina e controllo miliatre, dove la risposta immediata è essenziale. 
#### Ottimizzazione della CPU e della memoria
La gestione della CPU e della memoria è cruciale nei sistemi real-time. Per garaintre quindi che i procesis real time rispettino i vincoli di tempo, è necessario un efficiente coordinamento fra CPU e memoria. Questo è realizzato attraverso il "Gestore della memoria virtuale", che assicura che i processi ricevano la CPU e la memoria necessarie quando ne hanno bisogno. 
#### Applicazioni mobili e portatili
![[Pasted image 20240121125127.png]]
Notiamo come l'esistenza di dispositivi come smartphone, tablet e sensori RFID porti alla creazione di applicazioni portati e mobili. Questi dispositivi richiedono infatti un'ottimizzazione specifica per l'efficienza energetica e el risorse limitate, portando all'evoluzione delle architetture di calcolo. 
### Modalità Dual: protezione dell'hardware e gestione delle risorse
![[Pasted image 20240121125150.png]]
Questi concetti sono fondamentali per garantire l'integrità delle risorse hardware e impedire comportamenti dannosi da parte di utenti o programmi. 
#### Funzionamento Dual Mode
![[Pasted image 20240121125216.png]]
Nei moderni sistemi operativi, tutto è guidato dagli interrupt, segnalazioni che possono essere generate dall'hardware o dal software. Il funzionamento del dual mode implica che il sistema operativo possa trovarsi in uno dei due stati possibili:
- Modalità utente 
- Modalità monitor (Kernel)
La modalità utente è destinata all'esecuzione di operazioni comuni che non richiedono modifiche hardware, come calcoli e operazioni sui dati. Tuttavia, quando un programma ha bisogno di interagire direttamente con l'hardware, deve passare alla modalità monitor. 
![[Pasted image 20240121125545.png]]
#### Protezione dell'hardware
![[Pasted image 20240121130016.png]]
La protezione dell'hardware è essenziale per evitare che un utente o un programma causi danni alle risorse hardware. Ad esempio, un programma inerfficiente potrebbe sovraccaricare la CPU, la RAM o persino causare danni fisici come surriscaldamento; il sistema oeprativo deve quindi impedire che ciò accada. 
![[Pasted image 20240121130050.png]]
##### System call
L'unico modo per un programma di accedere alle risorse fisiche della macchina è attraverso la system call. Le system call sono "chiamate di sistema" che il kernel del sistema oeprativo mette a disposizione. Ad esempio, per eseguire operazioni di lettura e scrittura su un file, il programma deve invocare le apposite system call. Questo assicura che l'hardware venga gestito dal kernel, che può modificare e proteggere le risorse. 
##### Bit di modalità
Un bit di modalità, noto come "bit di modo", è fisicamente cablato nell'hardware e indica se il sistema si trova in modalità utente (bit 1) o in modalità monitor (kernel, bit 0). Il passaggio fra queste modalità è eseguito esclusivamente dal sistema oeprativo, non da utente o programmi. 
##### Cambio di modalità
Quando un programma chiama un system call o richiede l'accesso all'hardware, si verifica un'interruzione software, che cambia il bit di modalità da 1 a 0, mettendo il sistema in modalità kernel. In questa modalità, il sistema operativo può eseguire operazioni dirette sull'hardware. Dopo aver completato l'oeprazione, il bit di modalità viene riportato a 1, consentendo al programma di riprendere la sua esecuzione. 
### Protezione dell'I/O tramite system call
Una delle metodologie chiave per proteggere le operazioni di I/O in un computer è l'uso delle system call. In passato, nei primi computer o con sistemi opeartivi di prima e seconda generazione, i programmi potevano accedere direttamente ai dispositivi di I/O. Tuttavia, questa pratica si è rilevata pericolosa poihcè i programmi scritti in modo errato, o, peggio ancora, progettati per scopi dannosi, potevano causare gravi danni. L'introduzione alle system call ha quindi permesso al sistema operativo di intercettare queste richieste e prevenirne l'esecuzione se risultavano pericolose. 
#### Protezione della memoria tramite registri di base e limite. 
![[Pasted image 20240121130414.png]]
Aspetto curciale è anche nella protezione della memoria. Nei sistemi multiprogrmmati con più procesis che condividono la RMA è essenziale evitare che un processo possa modificare o persino accedere alla memoria associata ad altri processi. Per garantire ciò, vengono utilizzati due registri: 
- Registro base, contiene l'indirizzo iniziale al di sotto del quale un processo non può accadere
- Registro limite, rappresenta la dimensione dell'intervallo di memoria associato al processo e viene solitamente espresso in termini relativi.
  Questo deve quindi essere sommato al registro base per ottenere l'indirizzo assoluto massimo a cui il processo può accedere
#### Esempio pratico
![[Pasted image 20240121130619.png]]
Supponiamo di avere una memoria RMA con il sistema operativo, quattro job (processi) e assegnazioni di memoria specifiche per ciasucn job. Ad esempio, il job ha assegnate le celle dalla 300.040 alla 420.940. Qui, il registro base saarà 300.040 e quello limite è 120.900 (differenza fra registro base e limite). 
Tutto ciò che si trova al di fuori di questo itnervallo sarà allora inaccessibile per il job 2. 
Quando un programma genera un indirizzo per accedere alla memoria, il sistema operativo evrifica che l'indirizzo sia maggiore o uguale al registro base e minore di base più limite. Se l'indirizzo soddisfsa entrambe le condizioni, l'accesso alla memoria è consentito. Se l'indirizzo è inferiore al registro base, viene generato un errore software. Se l'indirizzo è maggiore o uguale al registro base, ma supera base più limite, viene generato un altro errore software, impedendo l'accesso a memorie non consentite. 
### Ruolo del sistema operativo nella protezione
![[Pasted image 20240121130809.png]]
Il sistema oeprativo svolge un ruolo fondamentale nella protezione delle risorse hardware e dei processi. A tal fine, è dotato di privilegi speciali che consentono di eseguire operazioni critiche. Questa necessità deriva dalla gestione e dall'interazione con l'hardware, operazioni che richiedono privilegi elevati. Ad esempio, le system call e le operazioni di gestione dei registri base e limite richiedono intervento del sistema operativo
#### Importanza del corretto sviluppo del sistema operativo
![[Pasted image 20240121130835.png]]
Visto che il sistema operativo detiene un elevato grado di autorità sul sistema, è vitale che sia sviluppato da esperti e costantemente monitorato per individuare e risolvere eventuali errori. Quandos i scopre un errore, il sistema operativo deve essere "patchato" attraverso l'applicazione di correzioni. In sistemi come windows, questo processo è reso possibile grazie a Windows Update, che fornisce agigornamenti e patch per mantenere sicuro il sistema. 
#### Protezione delle risorse della CPU
![[Pasted image 20240121130906.png]]
Per evitare l'uso eccessivo della CPU da parte di processi dannosi o mal progettati, i moderni sistemi operativi utilizzano una tecnica chiamata "quanto di tempo". Ad ogni processo viene assegnato un determinato periodo di tempo, o "quanto", che ivnee decrememntato ad ogni tick del clock. Quando il quanto raggiunge il valore zero, il sistema operativo interrompe il processo corrente e passa al processo successivo. 
#### Gestione delle politiche e dei meccanismi di sicurezza
![[Pasted image 20240121130955.png]]
Nella sicurezza informatica, esistono politiche e meccanismi per proteggere l'integrità del sistema. Le politiche definiscono gli obiettivi generali, mentre i meccanismi implementano queste politiche. E' fondamentale separare le politiche dei meccanismi poichè ciò consente di aggiornare o modificare i mezzi implementativi senza dover modificare le linee guida di sicurezza. 
#### Tipi di violazioni e attacchi
![[Pasted image 20240121133057.png]]
Nel contesto della sicurezza informatica, il sistema oeprativo può essere soggetto a vari tipi di violazioni. Uno degli attacchi più comuni è il "denial of service" (DOS) che sovraccarica il sistema impedendo l'uso corretto. Altri attacchi includono i "trojan", che sono software che mascherano le loro reali intenzioni, e i "virus", che possono danneggiare il sistema o rubare dati. 
##### Worm: autoreplicazione e diffusione nascosta
I worm sono software progettati per autoreplicarsi e diffondersi in modo nascosto fra i computer. Un caso noto è il Worm di Morris, creato da uno studente alla fine degli anni '90. Questo worm si diffuse rapidamente tra i computer americani, causando danni significativi. All'epoca, non esisteva una legge specifica contro questi crimini, ma in segutio sono state introdotte normative più severe. Il creatore del worm di Morris evità una lunga condanna, ma il suo caso ha ispirato leggi più rigorose sulla sicurezza inforamtica
##### Virus: attacco a programmi esistenti
I virus, al contrario, sono porzioni di codice che si attaccano a programmi esistenti. Analogamente ai virus biologici, i virus informatici non hanno vita propria e richiedono un "ospite" per diffondersi. La differenza principale fra l'uomo e il virsu è che l'uomo è un programma autonomo, mentre il virus è un codice che si aggiugne a un programma eisstente. I virus eseguono le normali funzioni del programma ospite, ma includono anche istruzioni dannose. 
