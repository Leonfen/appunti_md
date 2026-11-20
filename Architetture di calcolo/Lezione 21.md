# Diagramma di stato dei processi e la struttura del process control block (PCB)
![[Pasted image 20240124102213.png]]
Il **diagramma di stato dei processi** è una mappa che illustra i vari stati attraversati da un processo durante il suo **ciclo di vita**, dall'inizio alla fine. Oltre a questo, evidenzia i diversi **punti della memoria** in cui il processo risiede. Inizialmente, appena creato, il processo si trova nell'insieme di tutti i processi esistenti, prima di essere preparato per l'esecuzione e collocato nella coda dei processi **"pronti"**. Una volta in esecuzione, si trova nella CPU e ci sono ulteriori **fasi di transizione**. 
## Processo control block
![[Pasted image 20240124102731.png]]
Il **process control block (PCB)** è una **struttura dati** essenziale. contiene tutte le informazioni necessarie per il **movimento di un processo** da una parte all'altra della memoria, gestendo anche le situazioni di **sospensione e riattivazione**. Ogni PCB memorizza dati cruciali come lo **stato del processo, il Program Counter** (indirizzo dell'istruzione successiva), e **registri CPU in uso**. Questi registri, fondamentali per l'esecuzione del processo, vengono salvati al momento della sospensione per garantire la **continuità dell'esecuzione** dallo stesso punto quando il processo viene riattivato
Il PCB **include anche informazioni** relative ai **limiti di memoria**, l'**utente proprietario del processo**, e aspetti contabili come il **tempo di utilizzo della CPU** e i **file aperti**. Il concetto di **proprietario di processo**, simile a quello dei file, determina i **diritti di esecuzione associati** al processo stesso. Ad esempio, un processo eseguito come amministratore eredita i privilegi dell'amministratore, mentre uno eseguito come utente meno privilegiato ha accesso limitato ai file di quel determinato utente.
## Gestione dei processi e sicurezza del sistema
La gestione dei processi, attraverso il PCB e il diagramma di stato, è cruciale per mantenere l'**integrità del sistema** e **prevenire potenziali minacce** come i virus. L'attribuzione dei diritti di esecuzione basata sul proprietario aiuta a **limitare l'impatto di eventuali infezioni**. Questa stratificazione dei privilegi assicura una **maggiore sicurezza del sistema**, impedendo a processi dannosi di compromettere l'intero sistema.
### Conclusione e risvolti nella sicurezza informatica
In sintesi, la comprensione approfondita del **funzionamento del PCB** e del **diagramma di stato dei processi** è fondamentale per la **gestione efficiente dei processi** e per **rafforzare la sicurezza informatica**. La corretta implementazione di queste strutture e concetti può ridurre notevolmente il rischio di vulnerabilità e garantire un ambiente informatico più sicuro e stabile.
## Ruolo del Process Control Block nei sistemi operativi multiprogrammati
![[Pasted image 20240124103047.png]]
Il **Process Control Block** (PCB) assume una **rilevanza cruciale** all'interno dei **sistemi operativi** multiprogrammati, soprattutto in contesti di **time-sharing**. Nei sistemi di gestione tradizionali, come quelli batch degli anni Sessanta, il PCB ha un'importanza limitata, poiché il processo, una volta avviato, non viene interrotto fino alla sua conclusione.
Tuttavia, nei **sistemi multiprogrammati** in cui vi è la **condivisione di risorse di tempo** tra i processi, il PCB diventa essenziale. All'interno del sistema, sono presenti diverse **code di gestione** come la **coda dei processi** e le **code dei dispositivi**. La coda dei processi funge da **anticamera**, determinando quali processi devono essere spostati dalla fase di creazione (quando un programma viene eseguito e diventa un processo) alla fase in cui sono **pronti per l'esecuzione**.
![[Pasted image 20240124103331.png]]
### Ruolo delle code nei sistemi operativi e gestione delle risorse
Oltre alla coda dei processi, ci sono le **code dei dispositivi**, che gestiscono le richieste dei processi per l'accesso a **risorse hardware** specifiche, come una stampante o un disco. Queste code sono **dinamiche**, poiché cambiano continuamente in base allo **stato dei processi**. Le operazioni principali coinvolte nella gestione di queste code sono l'**inserimento in fondo** e il **prelievo dall'inizio**. L'uso di **due puntatori** (testa e coda) facilita tali operazioni, permettendo l'aggiunta e la rimozione rapida degli elementi.
### Gestione efficiente di PCB e code di dispositivi
L'**aggiornamento delle code** avviene in base allo **spostamento dei processi** attraverso i diversi stati, come da _ready_ a _running_, da _running_ a _waiting_ e così via. Le code, come la **ready queue** e le **code dei dispositivi**, vengono costantemente modificate per riflettere lo **stato attuale dei processi** e delle richieste di risorse.
### Operazioni di aggiornamento e gestione delle code
L'**inserimento** di un processo in coda viene eseguito aggiungendo il **PCB** alla lista, aggiustando i puntatori **head** e **tail** per includere il nuovo elemento. Viceversa, la **rimozione** di un elemento coinvolge il **puntatore head**, che viene spostato al successivo PCB nella coda.
### Illustrazione delle code e loro funzionalità
![[Pasted image 20240124103931.png]]
L'immagine mostra un esempio di **ready queue** con due processi e le **code dei dispositivi**, come quella associata al **disco**, evidenziando quali processi sono attualmente in attesa di **operazioni di input/output**.
![[Pasted image 20240124104132.png]]
### Efficienza e rapporto fra PCB e code di dispositivi
L'uso efficiente del **PCB** e la gestione delle **code dei dispositivi** sono fondamentali per garantire una **condivisione efficiente delle risorse** e una **gestione ottimale dei processi** nei sistemi operativi multiprogrammati.
### Gestione dei processi e scheduling nei sistemi operativi 
Nel contesto delle **architetture di calcolo** e dei **sistemi operativi**, è fondamentale comprendere il **sistema di gestione dei processi** e il loro **scheduling** attraverso le **diverse code** presenti nel sistema. 
#### Stati dei processi e meccanismi di scheduling 
![[Pasted image 20240124104143.png]]
L'analisi di un'immagine rappresentativa permette di identificare i **diversi stati dei processi**. Ad esempio, i processi 7 e 2 si trovano nello stato di *ready*, mentre i processi 3, 14, 6 e 5 sono in stato di *waiting*, poichè attendono il completamento di operazioni di **I/O**. 
#### Dinamicità delle code e cambiamenti negli stati dei processi
Le operazioni di **inserimento** e **rimozione** dei processi dalle varie code sono dinamiche e dipendono dalle **politiche di scheduling specifiche**. Ad esempio, i processi in attesa di operazioni di I/O ritornano nello stato di *ready* una volta completate le richieste ai dispositivi. 
#### Approcci di scheduling: priorità e strutture delle code
La **priorità dei processi** può influenzare la loro posizione nelle code. Gli **scheduler** possono assegnare posizioni differenti ai processi in base alla loro improtanza o alla **priorità numerica** assegnata. Alcuni sistemi adottano **code strutturate**, dividendo i processi in code di diverse priorità per gestire l'esecuzione in base a regole specifiche. 
##### Riflessione sulle politiche di scheduling 
Le **politiche di inserimento** e **rimozione** dalle code cambiano a seconda dell'algoritmo di scheduling utilizzato. L'immagine rappresentativa del flusso dei processi attraverso le diverse code evidenzia come questi si spostano da una fase all'altra del loro ciclo di vita in base alle decisioni dello scheduler. 
##### Cambiamenti negli stati dei processi: cenni sugli eventi
I processi possono transitare attraverso **diverse fasi** del loro ciclo di vita, come l'entrata nella coda dei protni, l'esecuzione sulla CPU e uscita dalle code per motivi come completamento delle istruzioni, operazioni di I/O o la scadenza di un *time slice*. 
##### Riflessione finale su scheduling e gestione dei processi
L'efficienza di un sistema operativo è fortemente influenzata dalle scelte di scheduling e gestione delle code. La comprensione dei **meccanismi di transizione dei processi** e delle dinamiche delle **code di esecuzione** risulta cruciale per garantire un utilizzo ottimale delle risorse e dei tempi di esecuzione.
### Gestione dei processi: creazione e controllo
Nell'ambito delle **architetture di calcolo** e dei **sistemi operativi**, il **controllo dei processi** e la **loro interazione** rivelano aspetti fondamentali della gestione operativa. Analizzeremo i concetti di **creazione** e **controllo dei processi** attraverso varie fasi e interazioni tra processi padre e figlio, nonché i meccanismi di **scheduling**.
#### Fork, creazione dei processi Figlio e sospensione del padre
Il concetto di **fork**, o biforcazione, rappresenta la **creazione di un processo figlio** da parte di un processo padre. Di solito, il processo padre sospenderà la propria esecuzione fino a quando il processo figlio non termina l'attività che gli è stata assegnata dal padre. Questo crea un'**attesa sincronizzata** tra i due processi.
##### Interazione Padre-figlio e coinvolgimento dello scheduler
Una volta creato il figlio, il padre potrebbe continuare la propria esecuzione solo dopo il completamento dell'attività del figlio. Tuttavia, non è il padre a decidere il proprio reinserimento nell'esecuzione: **lo scheduler** è responsabile di tale decisione, poiché gestisce la sequenza di esecuzione dei processi.
##### Situazioni di blocco e gestione degli eventi
Altre situazioni in cui un processo può essere sospeso coinvolgono **eventi di blocco**, come richieste di I/O o attese di eventi generati da altri processi. Quando tali eventi si verificano, il processo lascia la CPU e torna nella coda dei processi pronti, attendendo un nuovo turno per l'esecuzione.
##### Ruolo degli scheduler e strutture di gestione dei processi
![[Pasted image 20240124105303.png]]
Nei sistemi operativi, troviamo diversi **scheduler**: il **job scheduler**, il **scheduler della CPU** e il **scheduler a medio termine**. Quest'ultimo gestisce lo **swapping** di memoria, essenziale quando la RAM si satura, spostando i processi tra memoria RAM e disco.
###### Importanza dello swapping e dinamiche di gestione della memoria
![[Pasted image 20240124105436.png]]
Lo **swapping** diventa necessario quando la memoria RAM non è sufficiente per ospitare tutti i processi. Il ruolo dello **scheduler a medio termine** è garantire lo spostamento dei processi tra RAM e disco per ottimizzare l'utilizzo della memoria.
###### Impatto della gestione dei processi sulla strutture delle code
![[Pasted image 20240124105503.png]]
L'introduzione dello **scheduler a medio termine** comporta l'aggiunta di una nuova coda. Tale aggiunta modifica la gestione delle code dei processi, consentendo l'allocazione di processi in attesa tra diverse fasi di esecuzione.
### Gestione della memoria e funzionamento degli scheduler
Nel contesto delle **architetture di calcolo**, la gestione della **memoria** e il ruolo degli **scheduler** svolgono un ruolo cruciale nella **produttività** e nell'efficienza dei **sistemi operativi**. Vediamo come gli **scheduler a lungo, medio e breve termine** si integrano con le dinamiche della memoria.
#### Coda di I/O e sospensione dei processi
Nella gestione della **memoria**, esiste una coda dedicata alle operazioni di **I/O** e alla **sospensione dei processi**. Quando un processo utilizza la CPU, potrebbe essere temporaneamente rimosso dalla RAM attraverso lo **swap out** per fare spazio ad altri processi. Questa coda ospita i processi parzialmente eseguiti, aspettando un ritorno nella RAM.
#### Ruolo dello scheduler a medio termine e gestione della memoria
Lo **scheduler a medio termine** interviene per rimettere i processi **swapped out** nella coda principale quando la situazione della RAM lo consente. Tuttavia, non porta immediatamente il processo all'esecuzione, ma lo prepara nel **ready queue** per l'intervento dello scheduler a breve termine.
#### Differenze di frequenza e ambiti di azione degli scheduler
Gli **scheduler** agiscono con **frequenze** diverse. Lo **scheduler a breve termine** è veloce nel prendere decisioni di esecuzione tra i processi pronti. Invece, lo **scheduler a lungo termine** lavora a frequenze più lente, monitorando il livello di punti programmazione, ovvero il numero di processi nel sistema.
#### Impatto del livello di punti programmazione sulla produttività della CPU
Un **livello di punti programmazione** basso potrebbe ridurre la **produttività** della **CPU** poiché la CPU non sarebbe costantemente impegnata. Tuttavia, un incremento graduale di processi può aumentare la produttività fino a un certo punto. Oltre una certa soglia, l'aumento dei processi potrebbe non migliorare ulteriormente la produttività.
##### Analogie fra livello di punti programmazione e gestione personale
Questa situazione può essere paragonata alle attività quotidiane: se si effettuano troppe attività contemporaneamente, si potrebbe perdere efficienza. Allo stesso modo, aggiungere troppi processi potrebbe non incrementare significativamente la produttività della CPU.
##### Ottimizzazione della produttività della CPU
Ottimizzare il **livello di punti programmazione** consente di mantenere la **CPU** costantemente occupata, garantendo una produttività ottimale senza sovraccarico. Tuttavia, oltre una certa soglia, l'eccesso di processi potrebbe ridurre l'efficienza complessiva.
### Ottimizzazione del tempo di cambio contesto e produttività della CPU
Nel contesto delle **architetture di calcolo**, il **tempo impiegato per il cambio di contesto** tra diversi processi gioca un ruolo significativo nella **produttività della CPU**. Esploriamo come questo tempo possa influenzare l'efficienza del sistema e la gestione degli **scheduler**.
#### Cambio di contesto e perdita di tempo
![[Pasted image 20240124110422.png]]
Quando si passa da un'attività all'altra, si sperimenta una **fase di transizione** che richiede tempo. Nel caso dei **computer**, questo intervallo tra attività contribuisce a una perdita di efficienza dovuta al **cambio di contesto**. Sebbene aumentare il numero di programmi in esecuzione possa impegnare la CPU, oltre un certo punto, questo può ridurre la sua effettiva produttività.
#### Ruolo dello scheduler di lungo termine
Il **ruolo dello scheduler di lungo termine** è cruciale nel determinare il giusto **livello di multiprogrammazione**, monitorando costantemente la produttività della CPU. Se rileva una bassa produttività, aumenta il numero di processi in esecuzione, cercando di ottimizzare l'uso della CPU.
#### Classificazione dei processi: CPU bound vs IO bound
I **processi nella vita quotidiana** eseguono operazioni di **CPU** o **I/O**, alternandosi continuamente. Alcuni processi tendono a fare più operazioni di **I/O** rispetto a quelle di **CPU**, e viceversa. Quelli con un'elevata attività di I/O sono definiti **IO bound**, mentre quelli con un'intensa attività di CPU sono **CPU bound**.
##### Esempi di processi CPU bound e IO bound
Ad esempio, un programma che esegue **calcoli matematici su matrici** richiederà principalmente l'uso della **CPU**, essendo le matrici presenti nella **RAM** e non coinvolgendo spesso il disco. Invece, **programmi di editing di testo o immagini**, che coinvolgono frequenti salvataggi su disco, saranno maggiormente **IO bound**.
##### Importanza della classificazione dei processi
Classificare i processi come **CPU bound** o **IO bound** è cruciale perché consente di bilanciare il carico di lavoro della CPU. Un giusto mix di processi **IO bound** e **CPU bound** consente di massimizzare l'utilizzo della CPU, ottimizzando così l'efficienza del sistema.
##### Bilanciare i processi per ottimizzare l'utilizzo della CPU
L'equilibrio tra **processi IO bound e CPU bound** può massimizzare l'utilizzo della **CPU**. Questo bilanciamento è essenziale per garantire che la CPU sia costantemente impegnata, sfruttando al meglio le risorse del sistema.
Il **monitoraggio costante del carico di lavoro dei processi** e la loro corretta distribuzione possono migliorare notevolmente l'efficienza complessiva del sistema.
#### Cambio di contesto e ottimizzazione dell'utilizzo della CPU
Nel contesto delle **architetture di calcolo**, il processo di **cambio di contesto** tra differenti attività richiede la salvaguardia e il ripristino dello stato dei processi, coinvolgendo operazioni complesse.
#### Ruolo dei PCB e il cambio di contesto
Ogni processo è associato a un **Process Control Block (PCB)** che memorizza il suo stato. Quando un processo viene sospeso, il suo stato viene salvato nel PCB corrispondente. Il **cambio di contesto**, chiamato **Context Switch** in inglese, implica il salvataggio e il recupero dello stato dei processi.
#### Impatto del tempo di CPU e lavoro utile
Queste operazioni hanno un **costo temporale significativo**, richiedendo tempo sia per il salvataggio che per il ripristino. La CPU perde tempo durante queste operazioni, influenzando il lavoro effettivo eseguito. In un esempio con due processi (P0 e P1), si evidenzia che durante i cambi di contesto, né P0 né P1 sono attivi, e il kernel si occupa delle operazioni di cambio di contesto.
#### Efficienza e ottimizzazione del contesto
L'effettivo lavoro svolto dalla CPU è solo una frazione del tempo totale, dato anche dalle operazioni del kernel per i cambi di contesto. Il tempo perso durante questi cambi si sottrae al tempo utile per l'esecuzione del codice dei programmi. L'obiettivo è minimizzare questo tempo di cambio di contesto.
#### Ruolo del quanto di tempo nel time sharing
La scelta della **lunghezza del quanto di tempo** nel sistema di **time sharing** è cruciale per ottimizzare il tempo trascorso nel cambio di contesto rispetto al tempo totale. Un quanto di tempo più lungo potrebbe comportare più elaborazioni per ciascun quanto, ma potrebbe anche incrementare il tempo totale impiegato nei cambi di contesto. L'ottimizzazione richiede quindi un equilibrio tra la lunghezza del quanto di tempo e l'efficienza del cambio di contesto.
#### Ottimizzazione del contesto e scegliere la lunghezza del quanto di tempo
In un contesto di **architetture di calcolo**, la scelta del **quanto di tempo** impatta notevolmente sull'efficienza complessiva del sistema. Il tempo necessario per il **cambio di contesto**, cioè per salvare e ricaricare i dati dei Process Control Block (PCB), contribuisce a definire la percentuale di tempo trascorso in operazioni di cambio rispetto al tempo totale.
#### Equilibrio fra cambio di contesto e tempo utile della CPU
Supponendo un tempo di due millisecondi per ciascuna operazione di salvataggio e caricamento dei PCB, l'effetto sul tempo totale varia con la scelta del quanto di tempo. Un quanto più lungo potrebbe ridurre la percentuale di tempo speso nel cambio di contesto, aumentando così il tempo utile della CPU per le operazioni effettive.
##### Scelta del valore ottimale del quanto di tempo
La selezione del valore ottimale del quanto di tempo è cruciale. Un quanto di tempo estremamente lungo potrebbe ridurre il costo del cambio di contesto, ma potrebbe portare a problemi: se troppo grande, i processi potrebbero aderire indefinitamente, compromettendo l'efficienza e portando a una riduzione dell'utilizzo effettivo della CPU.
##### Impatto sul sistema e sulle decisioni di implementazione
![[Pasted image 20240124111644.png]]
Nel mondo dei sistemi operativi mobili, come iOS e Android, le scelte sul quanto di tempo influenzano l'esperienza utente e la gestione dei processi. Il cambio di contesto è centrale nelle decisioni di priorità dei processi, specialmente nel multitasking mobile, dove i processi in foreground e background richiedono strategie diverse per massimizzare l'efficienza e garantire un'esperienza d'uso ottimale.
#### Processi in background e creazioni di processi: relazioni e risorse
Nel contesto dei **sistemi operativi**, alcune operazioni possono avvenire in **background** senza interrompere l'esperienza dell'utente. Ad esempio, il download di un file può avvenire in background poiché è un'operazione di durata finita e non richiede un'interfaccia diretta.
#### Varianti e gestione dei processi in background
Alcuni sistemi permettono la **condivisione dello schermo** in modalità "speed view", consentendo più applicazioni in primo piano su tablet o dispositivi mobili avanzati. Modalità come Picture in Picture consentono di visualizzare contemporaneamente un'app in primo piano e un'altra in una finestra più piccola.
##### Differenze fra sistemi operativi mobili
![[Pasted image 20240124111948.png]]
Mentre iOS ha sviluppato capacità avanzate per gestire più processi in modalità foreground tramite Picture in Picture, Android, derivante da Linux, non impone limiti specifici sui processi in background, consentendo virtualmente a qualsiasi servizio associato a un'app di girare in background senza l'uso del display.
##### Creazione e relazione fra processi
![[Pasted image 20240124112915.png]]
I **processi** possono essere creati da altri processi e vengono identificati tramite un PID (Process Identifier). Quando un processo crea un figlio, possono sorgere diverse situazioni riguardo alla condivisione delle risorse tra il padre e il figlio, inclusi file e altri asset. Le politiche di condivisione delle risorse possono variare da una condivisione totale a una separazione completa. Le relazioni tra padre e figlio possono riguardare anche la modalità di esecuzione e la condivisione della RAM, influenzando il codice eseguibile dai figli e le risorse accessibili a essi.
### Creazione e gestione dei processi in sistemi operativi
Nel contesto dei **sistemi operativi**, i processi figlio possono avere differenti livelli di accesso all'**area testo** o codice del processo padre. Questa variazione serve a definire comportamenti specifici, soprattutto per quanto riguarda il processo più cruciale di tutti: il sistema operativo stesso.
#### Processi fondamentali e ruoli
![[Pasted image 20240124113030.png]]
Il sistema operativo, come il processo **init** in UNIX, crea una serie di processi che gestiscono diverse parti fondamentali del sistema. Ad esempio, il processo **login** gestisce l'accesso alla macchina, attendendo l'inserimento dell'username e della password e, se corretti, fornendo l'accesso tramite una bash, un terminale a linea di comando di Linux.
#### Esecuzione e persistenza dei processi
![[Pasted image 20240124113158.png]]
All'interno della **bash**, l'utente può eseguire vari comandi. Alcuni comandi come **ps** terminano dopo aver mostrato i processi attivi, mentre altri, come **imax** (un editor di testo), persistono fino a quando non vengono chiusi esplicitamente dall'utente.
#### Creazione e funzionamento dei processi in linux
Il processo **init** e altri processi come **sshd** (secure shell daemon) gestiscono servizi in background, consentendo connessioni remote e permettendo agli utenti di lavorare sulla macchina. Ogni servizio o connessione remota crea ulteriori processi che gestiscono la comunicazione specifica con quegli utenti o servizi remoti.
##### Interfaccia a linea di comando (CLI) e processi in Linux
**Bash** rappresenta una delle tante **interfacce a linea di comando** (CLI) in cui gli utenti possono inserire comandi interpretati dall'interprete dei comandi. Altri esempi di CLI includono **csh** e altre interfacce simili.
###### Comandi per la creazione dei processi in Linux
![[Pasted image 20240124113323.png]]
Due comandi fondamentali per la **creazione dei processi** in Linux sono **fork** ed **exec**. Fork crea un nuovo processo, mentre exec assegna al processo figlio un programma separato da eseguire, spesso diverso dal codice del padre.
#### Creazione di processi in sistemi operativi: Fork ed Exec
Nel contesto della gestione dei processi in sistemi operativi, l'operazione di **fork** è fondamentale. Essa crea una biforcazione, generando un processo figlio identico al processo padre. Questo schema è particolarmente significativo quando il padre attende la terminazione dei processi figli.
##### Schema di fork ed Exec
L'operazione di **fork** comporta la creazione di un processo figlio. Il padre si mette in attesa (**wait**), mentre il figlio esegue un nuovo codice tramite l'operazione di **exec**. La terminazione del figlio riattiva il padre.
##### Esempio pratico in Linguaggio C
Un esempio in linguaggio C aiuta a comprendere il funzionamento di fork ed exec. La creazione di un processo figlio comporta la clonazione del padre, condividendo codice e dati. La distinzione tra padre e figlio si basa sul valore del **PID (Process Identifier)**.
![[Pasted image 20240124113511.png]]
```
#include <unistd.h>

int main() {
    pid_t PID;

    PID = fork();

    if (PID < 0) {
        fprintf(stderr, "Fallimento nell'operazione di fork\n");
        return 1;
    }

    if (PID > 0) {
        // Codice del padre
        wait(NULL); // Attende la terminazione del figlio
    } else {
        // Codice del figlio
        exec(); // Riceve e esegue il codice specifico
        exit(0); // Termina il processo figlio
    }

    return 0;
}
```
##### Distinzione fra padre e figlio
La variabile **PID** assume un valore diverso da zero nel padre e zero nel figlio. Questa distinzione è cruciale per comprendere quale ramo del codice il processo deve eseguire, garantendo una corretta gestione della biforcazione.
##### Comprendere l'identità del processo: ruolo del PID
L'identità di un processo in un sistema operativo è determinata dal **PID (Process Identifier)**, fondamentale per distinguere se il processo è padre o figlio.
###### Discernere l'identità: utilizzo del PID
Il PID, che assume valore zero nel figlio, è cruciale per comprendere il ruolo del processo. Questo valore è decisivo nel flusso operativo, determinando se il processo si comporterà da figlio o da padre.
##### Esempio pratico: Fork e utilizzo del PID
In un esempio pratico, il processo figlio esegue una system call **EXELP**, eseguendo il comando **BINLS** per elencare i file nella cartella corrente. Nel frattempo, il padre, riconoscendo di non avere PID uguale a zero, entra in **WAIT**, attendendo la terminazione del figlio.
###### Significato del PID: identità e distinzione
Il PID è determinante per il processo stesso nel comprendere se è il padre o il figlio. Senza guardare questo valore, il processo non sarebbe in grado di discernere la propria identità, simile alla situazione di un film in cui un personaggio si ritrova a casa con il proprio clone, incapace di riconoscere l'originale.
##### Conclusione: utilità della variabile PID
Il valore del PID è cruciale per permettere a un processo di identificare la propria natura, distinguendo se è il padre o il figlio all'interno della gerarchia dei processi.