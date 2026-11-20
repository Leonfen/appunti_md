
# Struttura del sistema operativo: system call, librerie e interfacce
## Struttura delle chiamate di sistema e standardizzazione
Le chiamate di sistema (system call) costituiscono il ponte fra il software applicativo e il sistema operativo, funzionando come funzioni che accedono alle funzionalità principali del sistema. Mentre le system call di Windows sono definite da Microsoft, nell'ambito Unix, una famiglia di sistemi operativi, la diversità ha portato all'iniziativa di standardizzazione chiamata "POSIX" (Portable Operating System Interface for Unix). Questo sforzo, guidato dall'IEEE (Intestitute of Electrical and Electronics Engineers), ha mirato a uniformare il formato delle system call per garantire coerenza fra le diverse implementazioni Unix.  
### Categorie di System Call e standardizzazione
![[Pasted image 20240122143406.png]]
Le system call, che si suddidono principalmente in cinque categorie, goveranano:
- Processi
- File
- Dispositivi di input/output
- Informazioni di sistema
- Comunicazione
L'iniziativa di standardizzazione di POSIX ha contribuito a stabiliare una sintassi uniforme per queste system call, consentendo una maggiore portabilità dei programmi fra diverse piattaforme Unix, tra cui Linux e MacOS. 
### Ruolo dell'IEEE e struttura di sistema
L'IEEE, noto come Institute of Electrical and Electronics Engineers, è l'organizzazione chiave dietro l'iniziativa di standardizzazione delle system call. Nella rappresentazione concentrica del sistema computerico, il Kernel, nulceo del sistema oeprativo, è circondato dalle system call, e, successivamente, dalle librerie. Le librerie fungono anche da interfaccia di alto livello fra il programma e le system call, consentendo agli sviluppatori di utilizzare sintassi più astratte rispetto a quelle specifiche delle chiamate di sistema
### Librerie come interfaccia di alto livello
Le librerie svolgono un ruolo chiave nell'interazione fra i programmi e le system call. Agendo come interfaccia di alto livello, consentono agli sviluppaotir di scrivere programmi in linguaggi come Python, mentre le system call sottostanti possono essere implementate in linguaggi nativi come C o C++. Questo strato intermedio facilita la scrittura di codice più portabile e astratto, adattandosi alle specificità del sistema operativo sottostante. 
### Operazioni di file: procedura di copia e chiamate di sistema
![[Pasted image 20240122143902.png]]
#### Procedura di copia dei file e ruolo di chiamate di sistema
La copia di nu file, azione apparentemente semplice, nasconde una sequenza di chiamate di sistema fondamentali. Anche se spesso gli utenti non ne sono consapevoli, ogni interazione, come copiare un file, coinvolge una serie di operazioni di anche basso livello gestite dalle chiamate di sistema. 
##### Fasi di copia di un file
La copia di un file coinvolge diverse fasi, ognugna implementata attraverso specifiche chaimate di sistema. Inizialmente, acquisiamo il nome del file di input, che può avvenire attraverso interfacce grafiche o prompt dei comandi. Successivamente, occorre aprire il file di input, predisponendo la copia della memoria al disco. Lo stesso vale per il file di output, che può richiedere la creazione o la verifica della volontà di sovrascriverlo. La fase centrale è un loop in cui ogni blocco del file di input viene letto e scritto nel file di output, operazioni che sono anch'esse gestite da specifiche chiamate "di sistema", sia di lettura che scrittura. 
##### Importanza della chiusura dei file
Aspetto spesso trascurato è la necessità di chiudere i file dopo le operazioni di lettura e scrittura. La chiusura di un file comporta il trasferimento del contenuto dalla memoria al disco, evitando anche la perdita dei dati. Questa operazione è cruciale sia dopo la lettura, sia dopo la scrittura del file. Infatti, la mancata chiusura di un file dopo la scrittura potrebbe anche comportare la perdita di tutte le operazioni eseguite, poichè il file non verrebbe effettivamnete salvato su disco. 
##### Loop di copia e gestione degli errori
La copia sequenziale dei blocchi del file avviene attraverso loop che continua fino a che l'ultima lettura non fallisce, indicando quindi la fine del file. E' improtante ricordare anche la gestione degli errori in ogni fase della procedura della copia. Ad esempio, se la lettura del file di input fallisce, il loop si interrompe, garantendo anche che la copia venga eseguita solo quando tutte le operazioni precedenti sono avvenute con successo. 
##### Chiusura dei File e gestione degli accessi
Aspetto cruciale nella gestione dei file è la corretta chiusura dopo le operazioni. Tralasciare questo passo implica anche mantenere il file bloccato per eventuali nuove operaizoni, causando prolbemi di accesso. Poichè un file aperto in lettura impedisce a un processo di scriverci contemporaneamente, trascurare la chiusura, però, può generare inconvenienti che richiedono il riavvio del sistema per risolversi. Anche se il sistema operativo segnala un errore se si tenta di scrivere su un file bloccato, la soluzione manuale potrebbe richiedere all'utente di sbloccare il file, un'azione non sempre intuitiva. 
##### Loop di copia e frequenza delle system call
La procedura di copia di un file coinvolge un loop che, sebbene implementi solo una decina di system call di base, può eseguire centinaia di migliaia di chiamate durante l'intera operazione. Questo è particolramente rilevante quando si copia directory con numerosi file. La frequenza delle system call, anche in operaizoni apparentemente semplici come la copia di un file, evidenzia come il sistema operativo deidchi gran parte del suo tempo a eseguire queste istruzioni di basso livello. 
##### Scelta di linguaggio e efficienza.
Le system call, in genere, sono scritte in linguaggi come C e C++. Questa scelta ha radici storiche, poiché la maggior parte dei sistemi operativi attuali ha avuto le prime implementazioni quando C e C++ dominavano la scena informatica. Tuttavia, oltre a motivi storici, la scelta di questi linguaggi è anche dettata dalla loro efficienza. C e C++ offrono un livello di controllo più dettagliato rispetto a linguaggi interpretati come Python o Java, consentendo un controllo più preciso degli aspetti critici delle operazioni di sistema.
###### Ruolo di C++ e compatibilità
![[Pasted image 20240122144410.png]]
C++ ha la sua radice in C, indicato anche come "C più-più" per l'operatore di incremento. Pur introducendo estensioni e modifiche significative rispetto a C, C++ mantiene una compatibilità con il suo predecessore. Questa flessibilità consente la scrittura di moduli di sistema operativo in C++ più moderno, senza compromettere la compatibilità con i moduli più anziani scritti in C.
##### Lettura in file in linguaggi di sistema
Prendendo in esame l'operazione di lettura nei sistemi UNIX, focalizziamo la funzione "read" presente nelle librerie di UNIX e Linux. Questa funzione, di vitale importanza per le operaizoni di lettura di blocchi di file, richiede parametri specifici. La sintassi, supper estranea a chi non conosce il linguaggio, è fondamentale per comprendere il funzionamento. Ad esempio, il parametro "fd" rappresenta il descrittore del file, mnetre "buff" è un array destinato a contenere il blocco letto. "Count" indica invece il byte da leggere e restituisce il valore effettivamente letti. 
##### Struttura comune nelle system call
La struttura generale delle system call rimane costante, indipendentemente dalla sintassi specifica del linguaggio. La necessità di specificare il tipo dei parametri, tipica di linguaggi come C++, evidenzia la natura tipata di tali linguaggi. L'utilizzo di puntatori, seppur complesso, consente di passare parametri di input/output. 
##### Equivalenze in ambienti diversi
![[Pasted image 20240122144747.png]]
Anche in ambienti come Windows, pur con sintassi e parametri leggermente diversi, troviamo funzioni analoghe a "read". Ad esempio, "ReadFile" ha un parametro di handle che funge da identificatore del file e un "IpVoid" che rappresenta un buffer, simile a "buff". La consistenza nella struttura delle operazioni evidenzia l'universalità dei concetti, indipendentemente dalla piattaforma. 
##### Sfide nella programmazione di sistema
Scrivere programmi di sistema richiede una comprensione più profonda rispetto a linguaggi di alto livello come Python o Java. La sintassi più complessa e la gestione dettagliata dei parametri introducono sfide, ma la conoscneza di queste operazioni di basso livello è essenziale per una programmazione efficace a livello di sistema. 
## Interazioni fra linguaggi e system call: ruolo del runtime
![[Pasted image 20240122144956.png]]
### Funzionamento del runtime
Quando operiamo con file o svolgiamo operazioni di lettura/scrittura, non chiamiamo direttamente le **system call**. Invece, utilizziamo librerie del linguaggio, supportate da un **runtime**, come python o java. Il runtime è quindi l'ambiente di esecuzione del linguaggio, responsabile di tradurre le istruzioni ad alto livello in system call, anche se i programmatori non le invocano esplicitamente. 
### Funzioni del runtime
Il **runtime** agisce come una sorta di macchina virtuale, interpretando le istruzioni del linguaggio per girare su diverse piattaforme. E' in grado anche di tradurre le istruzioni di Python su windows in diverse system call rispetto a quelle su Unix, garantendo quidni la portabilità del programma
#### Portabilità e semplicità
La portabilità, la capacità di eseguire un programma su diverse piattaforme, è ottenuta grazie al runtime. In passato, la ricompilazione costante dei programmi e la personalizzazione delle chiamate di sistema rendevano difficile l'uso e la diffusione di librerie scritte in linguaggi come C o C++. Con linguaggi interpretati come Python, questo problema si riduce notevolmente.
#### Ruoli diversi dei runtime
Esistono **runtime** diversi: quelli di Python e Java interpretano le istruzioni, mentre quelli di C e C++ sono progettati per la compilazione, traducendo il codice. I runtime, essendo fondamentali per la portabilità e la facilità d'uso, differiscono nel loro approccio alla gestione delle istruzioni dei linguaggi.
#### Versatilità del runtime
Oltre a interpretare istruzioni di linguaggio diversi, i runtime possono essere utilizzati su diverse architetture, come CPU e GPU, fornendo anche flessibilità di esecuzione su varie piattaforme senza modifiche sostanziali al codice sorgente. 
### Gestione delle JVM in diverse piattaforme
#### Interazione fra JVM e piattaforme
Quando si esegue un programma Java su diverse piattaforme, come Windows o Linux, l'elemento cruciale è la JVM (java virtual machine). Questo ambiente di esecuzione traduce i comandi del programma in system call specifiche della piattaforma in uso. 
#### Ruolo della JVM
La **JVM** funge da ponte tra il programma scritto in Java e il sistema operativo. Su un PC Windows, ad esempio, la JVM interpreta le istruzioni del programma e le esegue attraverso le system call di Windows. Su una macchina Linux, è necessaria una JVM specifica in grado di interpretare e tradurre gli stessi comandi per la piattaforma Linux.
#### Adattamento della JVM
La necessità di adattamento deriva dalla diversità delle system call e delle architetture tra piattaforme. Una **JVM** progettata per Windows deve essere un file eseguibile per Windows e deve comunicare con il sistema Windows. Al contrario, una **JVM** per Linux deve essere in grado di operare su tale piattaforma, comprensiva delle specifiche system call e dell'architettura di Linux.
#### Le differenze fra JVM
Le diverse **JVM** per piattaforme differenti hanno la capacità di comprendere lo stesso input ma generano output diversi. Ad esempio, se si cercano le versioni di Java o Python per diverse piattaforme, si troveranno versioni specifiche per Windows, Linux e Mac, ciascuna ottimizzata per funzionare in modo ottimale su quella particolare piattaforma. 
### Gestione delle applicazioni e chiamate al sistema
![[Pasted image 20240122150640.png]]
#### Ruolo del Runtime nell'esecuzione di programmi
La presenza di un **runtime** come strato intermedio consente un'interfaccia uniforme fra ambienti diversi senza dover modificare il codice originale. Sebbene il **programma** rimanga invariato, il **runtime** varia a seconda dell'ambiente e dell'implementazione fornita dagli **sviluppatori** del runtime stesso. 
#### Compilazione e esecuzione dei programmi in linguaggi come C e C++
![[Pasted image 20240122150648.png]]
Nei linguaggi non interpretati come C o C++, il programma viene passato a un **compilatore** che genera un file eseguibile specifico per la piattaforma. Ad esempio, un file eseguibile per Windows funzionerà solo su Windows, richiedendo altra compilazione per eseguirsi su Linux, spesso accompaganta da modifiche nel codice per adattarlo all'ambiente
#### Differenze fra le applicazioni mobile per piattaforme diverse
Le app per dispositivi mobili hanno una versione dedicata per Android e un'altra per Mac/iOS. Questa differenziazione dipende dall'uso di funzionalità specifiche delle piattaforme, come **librerie grafiche di Android** utilizzate dalle app Java o quelle di Mac, utilizzate dalle app scritte in C#. 
#### Modalità di chiamata e passaggio al Kernel
Quando un'applicazione utente effettua una chiamata di sistema, ad esempio per aprire un file, questa operazione avviene in **modalità utente**. Successivamente, il sistema operativo esegue la chiamata nel **kernel mode**, accedendo alle routine appropriate e restituendo il controllo all'applicazione in modalità utente una volta completata l'operazione.
#### Descrizione di un piccolo pezzo di codice in C
Il frammento di codice in C include direttive al preprocessore per l'importazione delle **librerie standard di input/output**. La funzione **main** indica l'inizio del programma principale, illustrando la struttura di base per l'utilizzo delle librerie di input/output standard in C.
#### Gestione delle chiamate di sistema in C/C++
##### Significato del valore di ritorno nel programma principale
Il programma principale, denominato **main**, non riceve parametri esterni e restituisce un valore intero. In C o C++, il valore restituito può essere zero o diverso da zero, fungendo spesso da **codice di errore**. Il **RETURN zero** indica il completamento senza errori, mentre un valore diverso segnala un'anomalia nell'esecuzione.
##### Funzione printf e invocazione delle System call
La funzione **printf** in C, utilizzata per stampare messaggi a schermo, appartiene alla libreria **stdio.h**. Sebbene non sia direttamente una **system call**, rappresenta una chiamata indiretta a una **system call**, in particolare una **write** che scrive sul dispositivo dello schermo, coinvolgendo il passaggio da **user mode** a **kernel mode** e ritornando successivamente all'esecuzione del programma principale.
##### Operazioni di copia File e utilizzo delle system call
![[Pasted image 20240122151351.png]]
La copia di un file richiede una sequenza di operazioni, rappresentabili in linguaggi come C o C++. Si immagina una funzione **copy file** che, attraverso la chiamata **fopen**, apre i file di input e output. Le operazioni di apertura potrebbero restituire errori nel caso in cui i file non esistano o ci siano problemi di spazio su disco.
###### Descrizione del processo di copia file in C
Il processo di copia file in C potrebbe essere rappresentato da un ciclo **while** che legge e scrive dati dal file di input al file di output fino al raggiungimento della fine del primo file. Utilizzando **get** per leggere blocchi dal file di input e **append** per scrivere nel file di output, si esegue la copia. Infine, si chiudono entrambi i file con **fclose** e si restituisce un valore di successo o fallimento.
##### Utilizzo delle system call in programmi di livello basso
Questo esempio in C evidenzia l'impiego delle **system call** in programmi a basso livello, mostrando come queste operazioni vengano svolte tramite le funzioni standard del linguaggio.
### Metodi di passaggio dei parametri nelle system call
![[Pasted image 20240122151651.png]]
#### Approcci al passaggio dei parametri
Esaminiamo i diversi modi in cui una **system call** può ricevere i parametri su cui agire. Esistono tre approcci distinti che differiscono nella gestione e nell'ottimizzazione del passaggio di tali parametri.
##### Passaggio tramite registri della CPU
Il metodo più diretto coinvolge il **passaggio dei parametri nei registri della CPU**. Se una funzione richiede tre parametri, devono essere allocati tre registri per contenere tali valori. Durante l'esecuzione della funzione, questi registri vengono letti in ordine per utilizzare i parametri necessari.
##### Passaggio tramite blocco di memoria in RAM
Un metodo più flessibile consiste nel **posizionare i valori dei parametri in un blocco di memoria RAM**. Qui, solo l'indirizzo iniziale del blocco e, se necessario, la dimensione vengono memorizzati nei registri. La **system call** accede direttamente alla memoria per recuperare i parametri.
##### Utilizzo dello stack per il passaggio dei Parametri
Il terzo metodo sfrutta **uno stack** come area di passaggio per i parametri. L'**allocazione tramite push e il recupero tramite pop** permettono di inserire e prelevare dati da questa area di memoria. Lo stack, essendo dinamico e più grande della dimensione dei registri, consente un passaggio di parametri più flessibile e senza limiti di dimensione.
#### Esempio di passaggio parametri tramite blocco di Memoria
Vediamo un esempio di **system call numerale** in cui i parametri sono inseriti in un blocco di memoria, indicato da un registro specifico. Prima di invocare la system call, il blocco contenente i parametri necessari viene caricato per consentire l'esecuzione corretta della funzione.
![[Pasted image 20240122153205.png]]
#### Considerazioni finali sul passaggio parametri
Questi diversi metodi di passaggio dei parametri nelle **system call** illustrano le diverse strategie di gestione dei dati e forniscono alternative con vantaggi specifici, dall'ottimizzazione della dimensione alla flessibilità nella gestione dei parametri. La scelta del metodo dipende spesso dalle esigenze specifiche della funzione e dalla struttura del sistema operativo.
### Struttura e ruolo dei programmi di sistema
#### Funzioni dei programmi di sistema
I **programmi di sistema** rappresentano un'interfaccia di livello più alto rispetto alle **system call** e riflettono le stesse funzionalità fondamentali. Ad esempio, per la gestione dei processi, Windows utilizza **create process**, **exit process**, e **wait for single object**, equivalenti in Unix a **fork**, **exit**, e **wait**. La creazione e la manipolazione dei file, come **read file** e **create file** in Windows, corrispondono rispettivamente a **read** e **open** in Unix.
#### Programmi di sistema come interfaccia
I **programmi di sistema** sono considerati un'alternativa all'utilizzo diretto delle **system call** nei programmi degli utenti. Questi programmi offrono costrutti predefiniti come **cp** per la copia dei file, semplificando operazioni complesse che altrimenti richiederebbero un notevole sforzo di programmazione.
#### Utilizzo dei programmi di sistema
Spesso, anziché scrivere codice per compiti come la copia di un file, si utilizzano **programmi di sistema predefiniti** come **cp**. Questi programmi sono effettivamente il codice sorgente di funzioni specifiche come la copia di file, che vengono eseguite da comandi di alto livello come **cp** a livello di interfaccia utente.
#### Esempi di programi di sistema
Oltre ai programmi base come **cp**, ci sono **compilatori** come **gcc**, strumenti che vanno oltre le semplici operazioni di base e che sono fondamentali per la creazione di nuovi software. Altri programmi di sistema gestiscono la comunicazione, come il comando **telnet**, che consente la connessione a macchine remote e il lavoro su di esse.
#### Ruolo storico e futuro dei programmi di sistema
![[Pasted image 20240122153221.png]]
I **programmi di sistema** come i compilatori hanno una storia radicata nel bisogno di integrare il codice del sistema operativo stesso. Tuttavia, la definizione dei programmi di sistema può cambiare nel tempo, e linguaggi come Python potrebbero vedere i loro compilatori considerati **programmi di sistema** se diventassero cruciali per la costruzione di componenti del sistema operativo.
#### Comandi e protocolli per la gestione dei sistemi remoti
Esistono **comandi di sistema** come **telnet**, **rlogin**, e **ssh** che permettono di connettersi a macchine remote. In aggiunta, i **programmi di sistema** dedicati al **trasferimento file**, come **ftp** e **scp**, facilitano lo spostamento di dati tra macchine diverse.
#### Importanza dei programmi di sistema nella gestione del sistema
I **programmi di sistema** svolgono un ruolo fondamentale nella gestione e nell'amministrazione dei sistemi, semplificando operazioni complesse altrimenti necessarie da programmare manualmente.
#### Bilanciamento fra utilizzo e complessità del sistema operativo
![[Pasted image 20240122153638.png]]
La progettazione dei **sistemi operativi** è complessa in quanto deve soddisfare due prospettive: quella dell'**utente**, che desidera un sistema facile da usare ma sicuro e veloce, e quella del **sistema**, che richiede facilità di progettazione, manutenzione, correzione degli errori e affidabilità.
#### Affidabilità ed efficienza nel software
Nel contesto del software, l'**affidabilità** solitamente prevale sull'**efficienza**. Un sistema estremamente robusto può sacrificare l'efficienza, risultando meno veloce. Il compromesso tra queste caratteristiche è cruciale, simile alla scelta tra una macchina sicura ma pesante e non efficiente.
![[Pasted image 20240122154346.png]]
#### Evoluzione dei linguaggi nei sistemi operativi
![[Pasted image 20240122154553.png]]
Nell'evoluzione dei **sistemi operativi**, i linguaggi utilizzati per lo sviluppo sono cambiati nel tempo. Se in passato si preferiva l'**assembly** per la sua efficienza, oggi **C e C++** dominano, essendo più adatti a progetti complessi, nonostante siano meno efficienti del linguaggio assembly.
### Evoluzione dei linguaggi e processo di debugging
#### Abbandono dell'assembler e utilizzo dei linguaggi ad alto livello
L'utilizzo dell'**assembly** è diminuito notevolmente, considerando che ciò che richiede poche righe in **C++** o **Python** richiede un numero notevolmente maggiore in assembly. Questo implica che progetti complessi, come Windows con milioni di righe di codice, non sarebbero pratici da sviluppare interamente in assembler.
#### Debugging e utilizzo di Core dump e crash dump
![[Pasted image 20240122154705.png]]
Il **debugging** è cruciale per individuare gli errori nei processi. Si effettua tramite il **dump della memoria**, ottenendo l'immagine della memoria del processo fallito (**core dump**) o del kernel (**crash dump**). Il core dump si riferisce alla memoria del processo che ha incontrato l'errore, mentre il crash dump si riferisce alla memoria del kernel che ha fallito.
#### Analisi delle cause del fallimento di sistema
Il fallimento del sistema non è sempre dovuto a un **bug del software**, ma può anche derivare da problemi hardware come celle di memoria danneggiate. È essenziale distinguere tra un bug del kernel e un guasto hardware, poiché il crash del sistema non è sempre riconducibile a un difetto nel codice.
![[Pasted image 20240122154856.png]]
#### Strategie operative: monolitiche vs. modulari
![[Pasted image 20240122155024.png]]
##### Approccio monolitico
Gli **stili operativi** si suddividono principalmente in due tipologie: **monolitici** e **modulari**. L'approccio **monolitico**, analogo a un massiccio blocco di pietra, raggruppa tutte le funzioni di gestione delle risorse del sistema all'interno del **kernel**. Sebbene ci siano varie funzioni distinte come la gestione dei file o della memoria, tutte operano all'interno del kernel stesso. Questo implica che un bug in una qualsiasi di queste funzioni potrebbe far collassare l'intero sistema, poiché ogni processo è parte integrante del kernel.
##### Approccio multitasking vs. multitraded
Un esempio tangibile dell'approccio **multitasking** si riscontra nel browser **Chrome**, dove ogni scheda aperta genera un processo separato. Se una di queste schede dovesse riscontrare un problema, solo quella scheda si chiude, mantenendo intatto il resto del browser. Al contrario, altri browser utilizzano un unico processo con **thread** interni, una strategia **multitraded**, che, sebbene sia più leggera in termini di consumo di risorse, rende l'intero browser più vulnerabile a eventuali crash se una finestra incontra un problema.
##### Approcci operativi: monolitico vs. modulare
###### Sicurezza e struttura
L'**approccio monolitico**, sebbene soggetto agli stessi problemi dei browser **multitraded**, può essere considerato accettabilmente sicuro quando l'implementazione è stata accuratamente testata nel corso degli anni da team di sviluppatori e tester. È come scrivere un programma che risiede interamente in una singola funzione, simile alla filosofia dei sistemi operativi monolitici o alla scrittura di codice Python in un unico blocco, il che può risultare pratico e veloce in alcuni casi.
###### Esperimenti passati con MS-DOS
![[Pasted image 20240122155442.png]]
MS-DOS, esempio di un sistema operativo **monotasking**, presenta un modello di progettazione che permette a ogni programma di accedere all'intera area di memoria. Questo approccio, nato per funzionare su sistemi con risorse molto limitate (come una RAM di soli 640 kilobyte), è stato pensato per utilizzare meno memoria possibile, nonostante le previsioni di Bill Gates affermassero che un mega di RAM fosse più che sufficiente per qualsiasi computer. Le tecnologie e le esigenze di memoria hanno però dimostrato il contrario nel corso del tempo.
![[Pasted image 20240122155917.png]]
![[Pasted image 20240122155927.png]]
#### Struttura di architettura transduttiva
##### Approccio alla comunicazione
In un'**architettura transduttiva**, la struttura non definisce una netta separazione tra le funzioni, consentendo a livelli diversi di comunicare direttamente tra loro senza passare per chiamate di sistema. Questo modello permette ai livelli superiori di invocare direttamente le routine dei livelli sottostanti, creando due percorsi: uno tradizionale, in cui ogni livello invoca solo quello sottostante, e uno alternativo, in cui il livello superiore può chiamare direttamente le routine del livello inferiore per motivi di efficienza.
##### MS-DOS e sicurezza
Nel caso di MS-DOS, l'approccio di consentire ai programmi di accedere direttamente alle chiamate di sistema, senza passare attraverso il kernel, aveva lo scopo di ottimizzare le operazioni di input/output. Tuttavia, questa scelta comprometteva la sicurezza del sistema, rendendo possibile a qualsiasi programma causare danni sostanziali. L'alto rischio di virus e la mancanza di affidabilità rendevano la sicurezza e la robustezza di MS-DOS estremamente limitate.
##### Evoluzione delle architetture di sistema
###### Adattamenti nell'utilizzo della memoria
Nei sistemi operativi, la gestione ottimizzata della memoria è cruciale durante l'esecuzione dei processi. Quando un processo potenzialmente si espande durante l'esecuzione, richiedendo più memoria per la creazione di strutture dati, si comprende l'importanza di ottimizzare ogni spazio disponibile. Questa necessità si manifesta nella riduzione dello spazio dell'interprete dei comandi per favorire ulteriori allocazioni di memoria.
##### Approcci a sistemi operativi: esperimento di Unix
![[Pasted image 20240122160111.png]]
Unix, nato nell'ambito di hardware poco performante alla fine degli anni '70, si distingueva dal sistema MS-DOS per la sua ambizione: un sistema complesso su macchine non altrettanto avanzate. Laddove MS-DOS aveva un approccio monolitico, Unix adottò uno stratificato, con un kernel e un programma di sistema inizialmente semplici ma arricchiti successivamente da molteplici funzionalità come shell e compilatori.