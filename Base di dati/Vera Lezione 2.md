
# Sistema informativo
![[Pasted image 20231005171049.png]]
Il sistema informativo è essenziale per comprendere la **gestione dei dati**. Dobbiamo ricordare che il **sistema informativo** è definito come una componente di un'organizzazione che gestisce le informazioni rilevanti per quell'organizzazione. Questa componente non si limita però a una singola area tematica. 
Oggi, gran parte delle informazioni è **digitalizzata**, e la tendenza è quella di digitalizzare sempre di più tutti i **processi**. 
![[Pasted image 20231005171102.png]]
La parte automatizzata del **sistema informativo** è comunemente chiamata "**sistema informatico**". 
Anche se la distinzione fra questi due concetti sta diventando sempre meno evidente poichè tutto sta diventando **digitalizzato**, essi rimangono concetti distinti. 
Se si provasse a tradurli con **Google Traduttore**, probabilmente si otterrebbe "information system" per "sistema informativo". 
![[Pasted image 20231005171118.png]]
## Base di dati
![[Pasted image 20231005171133.png]]
La **base di dati** è una "**raccolta di dati**". Ma è importante che sia **organizzata**. Si immagini di collezionare degli oggetti: è fondamentale organizzare la collezione, altrimenti, alla crescita della collezione, non si riuscirebbe a organizzare e trovare gli oggetti che la compongono. 
La **base di dati** è quindi un insieme **organizzato** di dati utiizzati per sopportare le attività di un'organizzazione, come un **ufficio** o una **persona**. Dal punto di vista tecnico, possiamo anche definire una **base di dati** come un insieme di dati gestiti da un **Database Management System (DBMS)**, che sta per "Sistema di Gestione di Basi di Dati". 
### DBSM - Sistema di Gestione di Basi di Dati
![[Pasted image 20231005171200.png]]
Un **DBMS** è un software che gestisce raccolte di dati, rendendoli disponibili, condivisi, **persistenti** e garantendo:
- **Integrità**
- **Affidabilità**
- **Sicurezza dei dati**
In quando software, questo deve essere **efficiente ed efficacie**
![[Pasted image 20231005171215.png]]
![[Pasted image 20231005171316.png]]
![[Pasted image 20231005171331.png]]
#### DBMS comuni
Ci sono numerosi **DBMS** disponibili, tra cui **DB2, Oracle, SQL Server, MySQL, PostgreSQL e Access**. 
E' da notare come **MySQL** è stato successivamente unito a **MariaDB**. 
Questi sistemi solitamente si basano sul **modello relazionale**, anche se ve ne sono altri. 
### Dimensione della basi di dati
Quando parliamo delle **dimensioni delle basi di dati**, il limite dovrebbe essere solo quello dei **dispositivi fisici** a disposizione, come il **disco rigido** del computer o i **server**. Le dimensioni delle basi di dati crescono man mano che vengono accumulati i dati. Aumentando la quantità di dati, diventa anche fondamentale per l'**analisi dei dati**, specialmente per i moderni sistemi di **intelligenza artificiale** che richiedono enormi quantità di dati per funzionare. I sistemi di intelligenza artificiale si basano spesso su **regole logiche** o **reti neurali** per l'**analisi dei dati**. 
### Analisi dei dati nei sistemi informativi
Il motivo per cui ci si preoccupa per l'analisi dei dati è che i **sistemi** sono progettati per eseguire questa operazione. Tuttavia, è improtante tenere presente che questi sistemi, pur analizzando un gran numero di dati, forniscono informazioni statistiche con un certo margine di errore. Questo errore è particolarmente evidente quando si tratta di individui unici, diversi dagli altri in termini di requisiti e comportamenti. 
#### La persistenza dei dati nei DBMS
I dati vengono memorizzati in modo permanente nei **sistemi di gestione dei database (DBMS)**. Questa caratteristica di **persistenza** è fondamentale, anche se potrebbe sembrare ovvia. La persistenza dei dati assicura che i dati siano disponibili anche dopo averli inseriti. In confronto, la memoria centrale di un computer è volatile, il che significa che i dati vengono persi quando il computer viene spento. 
#### Memoria centrale e importanza della RAM
Esempio concreto è il salvataggio di documenti in Word. Senza **salvataggio automatico**, si rischia di perdere dati importanti. La **memoria centrale**, o **RAM**, è una componente chiave dei computer, e una RAM più grande porterà quindi a rpestazioni più veloci. 
Se il computer lo permette, è possibile anche migliorare le prestazioni sostituendo o espandendo la RAM. Questo può essere fatto a costo relativamente basso, migliorando notevolmente le prestazioni del computer. 
#### Persistenza dei dati nei DBMS
Il concetto di **persistenza dei dati** si applica anche ai DBMS. Quando inserite dati in un DBMS, vengono memorizzati in modo permanente, senza necessità di salvataggio manuale frequente. Ogni inserimento viene automaticamente registrato, garantendo anche l'affidabilità dei dati. 
Questo è particolarmente importante anche in contesti **medici**, dove l'archiviazione dei dati dei pazienti è fondamentale. 
Invece di dover salvare manualmente i dati in un database come si farebbe in un'applicazione Word, il DBMS memorizza automaticamente ogni dato isnerito, garantendo che nulla venga perso. 
#### L'impatto della legge sulla digitalizzazione in Italia
L'importanza della persistenza dei dati è diventata evidente quando, nel **2005**, è stata introdotta l'obbligazione di **digitalizzare le informazioni in Italia**. Prima di questa legge, molti uffici medici utilizzavano sistemi separati che non condividevano dati. Ogni reparto aveva il proprio computer, ma questi non comunicavano tra loro, causando duplicazioni e problemi di aggiornamento. 
##### La condivisione dei dati nel 2023
Nel **2023**, è diventato **normale digitalizzare e condividere informazioni mediche** in modo da evitare la duplicazione di domande e procedure. Tuttavia, in alcuni casi, il passaggio dei dati tra diverse fasi del trattamento può ancora essere problematico. La condivisione dei dati e l'aggiornamento regolare dei sistemi sono diventati essenziali per garantire la qualità dell'assistenza medica. 
##### Conclusioni sull'importanza della persistenza dei dati
Quindi, l'importanza della **persistenza dei dati** non può essere sottolineata abbastanza, specialmente quando si tratta di condivisione di informazioni tra reparti e professionisti della salute. E' fondamentale per migliorare l'efficienza e la sicurezza dei dati nell'ambito medico. 
#### Gestione dei dati sanitari e la persistenza dei dati
Notiamo che la **persistenza dei dati** è un fenomeno molto importante, tanto che si viene a ritrovare nel 2023 un **fascicolo sanitario**, che raccoglie informazioni sulal vita delle persone, incluso l'elenco dei farmaci acquistati e delle ricette prescritte. 
Questi dati vengono poi **memorizzati** in modo permanente per scopi economici, ad esempio per i rimborsi. La condivisione dei dati tra applicazioni e utenti è fondamentale in questo contesto. 
#### Ridondanza dei dati e accesso concorrente
La **ridondanza dei dati** si verifica quando le stesse informazioni sono memorizzate in più posizioni. Questo porta a uno spreco di memoria e all'incoerenza dei dati. Da sottolineare è anche l'importanza dell'**accesso concorrente**, in cui più utenti cercano di accedere o modificare gli stessi dati contemporaneamente. 
#### Sicurezza e affidabilità dei DBMS
La sicurezza dei dati è una preoccupazione principale, specialmente in ambito medico. I **DBMS** devono inoltre garantire la **privacy dei dati** e anche fornire **meccanismi di autorizzazione** per limitare l'accesso. Vengono menzionati diversi livelli di autorizzazione, in base ai ruoli e alle responsabilità degli utenti. 
Da evidenziare è anche l'importanza di **backup e ripristino dei dati** per garantire l'affidabilità dei sistemi, specialmente in caso di eventi ome terremoti o disastri naturali. 
#### Distribuzione geografica per la resilienza del sistema
La **distribuzione geografica dei dati** come strategia per aumentare la resilienza del sistema. In caso di eventi catastrofici in una regione, i dati possono anche essere preservati in sedi distanti. L'obiettivo è ridurre al minimo il rischio di perdita di dati, anche se si verificano incidenti in diversi luoghi del mondo. La distribuzione dei dati in sedi remote può contribuire a garantire l'integrità dei sistemi di gestioni dati.  
#### Protezione dei dati e conservazione
Per garantire la protezione dei dati, è da menzionare anche la necessità di fare copie sicure e di conservare queste in luoghi sicuri. Ad esempio, mettendo i dati importanti su una pennetta USB e conservandoli in un cassetto, si può evitare l'accesso non autorizzato sulla rete o da parte degli hacker qui presenti
#### Gestione delle transazioni
![[Pasted image 20231005171404.png]]
Le transizioni sono, in informatica e gestione dei dati, un insieme di operazioni considerate fra loro indivisibili (atomiche come la scissione dell'atomo). 
Il concetto si può spiegare usando l'esempio di un bonifico bancario, in cui due operazioni (prelevare denaro da un conto e depositarlo in un altro) devono essere eseguite in modo indivisibile così da evitare errori. 
![[Pasted image 20231005171416.png]]
#### Memorizzazione permanente e effetti definitivi
![[Pasted image 20231005171428.png]]
L'importanza della memorizzazione permanente dei dati e degli effetti definitivi viene enfatizzata. Ciò significa che i dati devono essere archiviati in modo permanente e che le operazioni di gestione delle transazioni devono essere eseguite con successo e in modo definitivo. 
![[Pasted image 20231005171436.png]]
#### Efficienza e ottimizzazione
E' importante l'efficienza nei sistemi informatici. I programmi devono essere progettati in modo da utilizzare al meglio le risorse di memoria e il tempo di esecuzione. Ciò è anche cruciale per garantire risposte veloci quando si cercano informazioni nei database. 
#### Memoria principale e secondaria
Si veda la differenza fra memoria principale (RAM) e memoria secondaria (dischi rigidi, CD, etc). 
La memoria principale è utilizzata per l'esecuzione immediata dei programmi, mentre la memoria secondaria è utilizzata per archiviare dati a lungo termine. 
#### Ottimizzazione del consumo di memoria
L'obiettivo è quindi ridurre al minimo il consumo di memoria, ma si noti che con l'abbassamento dei prezzi della memoria, tutto questo è diventato meno critico di quanto fosse in passato. 
La ROM, invece, è la memoria centrale del sistema in cui sono stati caricati i componenti essenziali per avviare il computer. Tutto il resto, invece, viene caricato man mano che serve. 
#### **Memoria di Massa e Programmi in Esecuzione**
In questo testo, si affrontano concetti relativi alla memoria di massa e all'esecuzione dei programmi. La memoria di massa è necessaria per memorizzare dati in modo permanente, mentre per l'esecuzione di programmi, è importante avere sufficiente potenza di elaborazione.

#### **Efficienza ed Efficacia**
Si evidenzia la differenza tra efficienza (l'ottimizzazione dell'uso della memoria e del tempo) ed efficacia (il rendimento produttivo delle attività). Gli utenti vogliono che le loro attività siano produttive e che il sistema funzioni bene.

#### **Memorizzazione dei Dati**
La memorizzazione dei dati è essenziale, e il testo menziona come i dati siano solitamente memorizzati all'interno dei file nel sistema. Tuttavia, la condivisione dei dati tramite file può essere rudimentale, poiché spesso si deve condividere l'intero file.

#### **Database Management System (DBMS)**
![[Pasted image 20231005171527.png]]
Il testo introduce il concetto di DBMS, evidenziando che offre una visione più strutturata dei dati rispetto ai file. I programmi e le applicazioni interagiscono con il DBMS in base a specifiche regole, semplificando la gestione dei dati.

#### **Modellazione dei Dati**
![[Pasted image 20231005171606.png]]
Viene sottolineato l'importante ruolo della modellazione dei dati nei DBMS. Questa modellazione offre una rappresentazione più intuitiva dei dati per gli utenti, indipendentemente dalla loro rappresentazione fisica all'interno del computer. La modellazione dei dati segue modelli ben definiti.
Si sottolinea che non è necessaria la normalizzazione dei dati, poiché possono essere recuperati in base alle richieste. Questa visione dei dati è chiamata "viste" e rappresenta un modo flessibile di accedere ai dati.
![[Pasted image 20231005171612.png]]
##### **Esempio di Modellazione dei Dati**
![[Pasted image 20231005171618.png]]
Viene presentato un esempio di modellazione dei dati relativi ai rapporti sociali, come quelli su Facebook. Gli utenti interagiscono e creano relazioni di amicizia. L'uso di frecce e simboli rappresenta queste relazioni e interessi, facilitando la comprensione della rete sociale.

#### **Struttura Grafica e Nodi**
![[Pasted image 20231005171627.png]]
Si menziona la struttura grafica dell'esempio, con "palline" rappresentanti i nodi e "frecce" o "archi" che rappresentano le connessioni tra i nodi. Si sottolinea che la presenza di frecce non implica una direzione specifica nelle relazioni, ma dipende dai dati.

#### **Memorizzazione dei Dati Temporali**
![[Pasted image 20231005171640.png]]
Si discute della memorizzazione degli orari delle lezioni, sottolineando che è più conveniente utilizzare il tipo di dati "ora" anziché una stringa per rappresentare gli orari. Questo permette una maggiore flessibilità nell'elaborazione dei dati temporali.

#### **Schema e Istanze**
![[Pasted image 20231005171717.png]]
Si spiega la distinzione tra schema (la struttura invariante nel tempo) e istanze (i valori dei dati effettivi). Lo schema viene definito una sola volta e si applica a tutte le istanze dei dati, rendendo la gestione dei dati più efficiente.

##### **Modellazione dei Dati e Schema**
![[Pasted image 20231005171648.png]]
Il testo tratta della modellazione dei dati e delle diverse fasi coinvolte nell'organizzazione dei dati in un database. Si evidenzia che il "corpo" di una tabella consiste nelle righe inserite al suo interno, cioè le istanze dei dati.

### **Modelli Logici e Concettuali**
![[Pasted image 20231005171742.png]]
Vengono presentate due tipologie di modelli: modelli logici e modelli concettuali. I modelli logici sono adattati nei Database Management System (DBMS) e includono il modello relazionale. Questi modelli sono utilizzati dagli utenti e dai programmi per interagire con i DBMS. I modelli concettuali, invece, sono più astratti e indipendenti dai sistemi specifici. Sono utilizzati nella fase iniziale della progettazione per descrivere i concetti del mondo reale senza preoccuparsi dell'implementazione.
![[Pasted image 20231005171750.png]]

#### **Indipendenza dei Dati**
Si discute dell'indipendenza tra il livello logico e il livello fisico dei dati. Gli utenti interagiscono con uno schema logico e non sono interessati alla struttura interna fisica dei dati. Questo approccio offre flessibilità e adattabilità ai cambiamenti tecnologici.

#### **Schema Esterno e Vista**
![[Pasted image 20231005171758.png]]
Lo schema esterno rappresenta una parte della base di dati in un modello logico specifico. Le viste sono rappresentazioni personalizzate dei dati che possono variare da utente a utente, consentendo loro di visualizzare solo le informazioni rilevanti e di organizzarle in modo conveniente.

### **Organizzazione dei Dati e Utilizzo di SQL**
![[Pasted image 20231005171706.png]]
Il testo si concentra sull'organizzazione dei dati e l'uso di SQL per interrogare database relazionali. Viene evidenziata la necessità di creare tabelle o viste per rappresentare informazioni specifiche.

#### **Vista e Indipendenza dei Dati**
![[Pasted image 20231005171807.png]]
Viene introdotta l'idea di vista, una rappresentazione personalizzata dei dati in un database. Queste viste possono essere create per semplificare la visualizzazione delle informazioni rilevanti agli utenti.

Si distingue tra l'indipendenza fisica e logica dei dati. L'indipendenza fisica implica che le modifiche alla struttura fisica dei dati non influenzano gli utenti o lo schema logico. L'indipendenza logica significa che gli utenti vedono solo uno schema esterno, indipendentemente da come i dati sono effettivamente memorizzati.
![[Pasted image 20231005171825.png]]
#### **Linguaggio SQL**
Si menziona SQL come il linguaggio principale per gestire i database relazionali. SQL è suddiviso in Data Definition Language (DDL) per definire lo schema e Data Manipulation Language (DML) per operare sui dati. Si sottolinea che imparare SQL consente agli utenti di interrogare qualsiasi database relazionale.

#### **Strumenti e Interfaccia Grafica**
![[Pasted image 20231005171837.png]]
Si menzionano diversi strumenti per interrogare i database, compresi linguaggi di programmazione come Python con librerie di connessione a database, software specializzati come Access con un'interfaccia grafica intuitiva e linguaggi ad hoc integrati in alcuni software.

##### **Esempio di Query SQL**
Infine, viene fornito un esempio di come si esegue una query SQL per ottenere informazioni da due tabelle diverse attraverso la creazione di viste o mediante una ricerca diretta nella struttura delle tabelle.

### **Gestione dei Database e Linguaggio SQL**
![[Pasted image 20231005172052.png]]
In questo testo, si affronta il concetto di come comunicare con un database, utilizzando un linguaggio dichiarativo chiamato SQL (Structured Query Language). Si sottolinea che con SQL, gli utenti definiscono cosa desiderano ottenere dai dati, mentre il database si occupa di come effettuare la ricerca.
![[Pasted image 20231005172123.png]]
#### **Creazione di Query SQL**
![[Pasted image 20231005172134.png]]
Viene spiegato il processo di creazione di una query SQL. Gli utenti devono specificare cosa vogliono selezionare dalla tabella o vista desiderata e impostare le condizioni nella clausola "WHERE" per filtrare i risultati.

#### **Esempio Pratico in Access**
![[Pasted image 20231005172143.png]]
Viene menzionato il software Access, che offre un'interfaccia grafica intuitiva per creare query SQL senza la necessità di scrivere codice. L'utente può selezionare le tabelle, definire le colonne da visualizzare e impostare i filtri in modo visuale.
![[Pasted image 20231005172155.png]]
![[Pasted image 20231005172204.png]]
![[Pasted image 20231005172217.png]]
#### **Trattamento delle Transazioni**
![[Pasted image 20231005172303.png]]
Si discute del concetto di transazione, sottolineando che ogni istruzione SQL è considerata una transazione completa. Questo significa che o l'istruzione viene eseguita con successo e i dati vengono aggiornati, o non viene eseguita affatto, garantendo la coerenza dei dati.

#### **Ruoli Professionali legati ai Database**
![[Pasted image 20231005172231.png]]
Il testo menziona diverse figure professionali coinvolte nella gestione dei database, tra cui progettisti di database, programmatori di applicazioni, amministratori di database e utenti finali. Ogni ruolo ha responsabilità specifiche legate ai database.

##### **Ruolo dell'Amministratore di Database**
![[Pasted image 20231005172248.png]]
Viene sottolineato che l'amministratore di database è responsabile della gestione del database, inclusi i permessi di accesso e il controllo delle transazioni.

#### **Operatori e Database**
In un contesto simile a quello di una banca, ci sono operatori che lavorano con i dati. Tuttavia, ci sono limitazioni. Questi operatori sono detti "terminalisti" e non possono eseguire molte azioni in quanto le funzioni sono predefinite. Questo è dovuto al fatto che lavorano su un sistema basato su reti. Il Database Management System (DBMS) è una risorsa condivisa che offre notevoli vantaggi, tra cui la non necessità di ridimensionamento.

##### **Separare i Dati in Diverse Tabelle**
Tuttavia, ci sono situazioni in cui è utile separare i dati in più database. Ad esempio, alcuni dati possono essere esposti al pubblico, mentre altri sono più sensibili. In questi casi, potrebbe essere conveniente utilizzare due database separati: uno con tutti i dati e uno con i dati sensibili. Ciò consente di mantenere una separazione fisica tra i dati, ma entrambi i database devono essere aggiornati con coerenza.

##### **Esempio Pratico - Progetto di Database**
![[Pasted image 20231005172103.png]]
L'autore menziona un esempio di progetto di database, presumibilmente svolto dagli studenti. I dati erano organizzati in una tabella che includeva informazioni come nome, età, patologia e esame clinico. L'autore mette in discussione l'utilizzo dell'età come dato, suggerendo che l'anno di nascita potrebbe essere una scelta migliore per consentire il calcolo dell'età in qualsiasi momento.
![[Pasted image 20231005172108.png]]
![[Pasted image 20231005172316.png]]
![[Pasted image 20231005172323.png]]
###### **Scheda Clinica e Cartella del Paziente**
Infine, il testo menziona la cartella clinica, che rappresenta un momento di ricovero del paziente. Questa cartella contiene informazioni dettagliate sulla storia medica del paziente, compresi gli esami clinici e le cure prescritte. Il testo sottolinea che la gestione dei dati in un contesto clinico è più complessa della semplice età di un paziente.