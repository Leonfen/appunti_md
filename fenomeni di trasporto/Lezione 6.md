# Importanza dei fenomeni di trasporto
Oggi entriamo nel vivo degli argomenti del corso sui fenomeni di trasporto. In precedenza, abbiamo accennato all'importanza di questi fenomeni, spesso trascurati, che risultano fondamentali sia per comprendere il funzionamento del corpo umano sia per la progettazione di dispositivi in grado di simularne le funzioni.
Ma come si realizza questa simulazione? Essa avviene attraverso la costruzione di **modelli matematici**, che devono tenere conto degli aspetti essenziali del funzionamento di un organo o di un dispositivo. Il corpo umano è estremamente complesso, e per comprenderlo appieno sono necessari anni di studio. Tuttavia, gran parte della conoscenza utile a questo scopo non è ancora disponibile e viene acquisita progressivamente nel tempo.
L'obiettivo di questo corso non è solo quello di trasmettere le conoscenze attuali sui fenomeni di trasporto, ma anche di sviluppare una mentalità critica e una metodologia di analisi che permettano, in futuro, di affrontare problemi sempre più complessi man mano che la conoscenza scientifica progredisce.
## La complessità della simulazione del corpo umano

Dato che il nostro organismo è estremamente articolato, i dispositivi terapeutici utilizzati per simularne le funzioni presentano caratteristiche diverse rispetto ai sistemi biologici. L'interfaccia tra questi due mondi è quindi un aspetto critico e complesso.
Durante lo sviluppo di un modello matematico per comprendere il funzionamento di un organo o di un tessuto, o nella progettazione di dispositivi medici per il trattamento di determinate patologie, è inevitabile fare alcune approssimazioni. Questo non significa ignorare dettagli importanti, ma piuttosto adottare schematizzazioni utili per rendere il problema affrontabile.
Alcuni di voi potrebbero aver trovato troppo schematica la metodologia proposta per affrontare i problemi. Tuttavia, vi invito a non avere preconcetti e ad aprirvi a questa impostazione. Quando si lavora su un problema, ciascuno può scegliere il proprio approccio alla soluzione. Quello che vi propongo è semplicemente **uno schema mentale**, una guida per chiarire progressivamente gli obiettivi e valutare i diversi percorsi possibili per risolvere il problema.
### L'uso dei diagrammi di flusso

In passato, si utilizzavano ampiamente i **diagrammi di flusso**, che rappresentano graficamente il processo risolutivo di un problema. Ogni blocco nel diagramma corrisponde a un'operazione o a un'azione da compiere.
- **Blocchi rettangolari**: indicano operazioni da svolgere.
- **Parallelogrammi**: rappresentano input, ossia dati da inserire nel sistema.
- **Rombi**: segnalano momenti di decisione, in cui occorre porsi una domanda e scegliere tra due o più alternative in base alla risposta.
Anche se oggi i diagrammi di flusso sono meno utilizzati nella programmazione, restano strumenti utili per strutturare il ragionamento. In ambito medico, ad esempio, si adottano approcci simili quando si deve valutare un paziente: si analizzano i sintomi, si formulano ipotesi diagnostiche e si individuano ulteriori test per confermare o escludere determinate patologie.
### Gli stadi della risoluzione di un problema
L'approccio risolutivo che propongo si articola in diversi stadi, il primo dei quali è **l'identificazione dei dati disponibili e di quelli mancanti**.
Quando affrontate un problema, il primo passo è comprendere **di che tipo di problema si tratta** e quali informazioni sono fornite. Queste possono essere espresse **numericamente** o **testualmente**. In alcuni casi, potrebbero non essere direttamente disponibili, ma reperibili in letteratura, in articoli scientifici o consultando un esperto.
Un altro aspetto fondamentale è definire con chiarezza **l'obiettivo da raggiungere**. Potrebbe sembrare banale, ma spesso gli errori derivano dal fatto che si danno risposte corrette a domande sbagliate. Questo accade quando non si comprende appieno cosa il problema richiede realmente.
L'obiettivo di questo corso è quindi fornirvi strumenti e metodi per affrontare problemi complessi con un approccio strutturato e consapevole, affinché possiate applicare questi principi anche nella vostra futura professione.
# Metodologia per la risoluzione dei problemi nei fenomeni di trasporto
## Rispondere in modo chiaro e preciso
Quando si affronta un problema, è essenziale rispondere in modo chiaro e pertinente alla domanda posta. Ad esempio, se un infermiere chiedesse quale infusione somministrare a un paziente, non si potrebbe rispondere in modo vago o inconcludente. Allo stesso modo, nella risoluzione di problemi tecnici o scientifici, è fondamentale formulare risposte coerenti e ben motivate.
## Importanza della schematizzazione
Uno dei passaggi cruciali nella risoluzione di un problema è **realizzare uno schema o un disegno** che lo rappresenti visivamente. Questo passaggio, a cui molti non sono abituati, è fondamentale perché costringe a fare delle approssimazioni e a identificare gli elementi chiave del problema.
Le approssimazioni sono strumenti essenziali nella modellizzazione, ma devono essere giustificate e verificate nel corso della risoluzione. Non si può semplicemente affermare: "Se il sistema fosse così, allora la soluzione sarebbe questa", senza chiarire se l'approssimazione sia realmente valida nel caso specifico. È quindi necessario valutare se alcuni aspetti del problema possano essere trascurati e, in caso affermativo, giustificarne la liceità.
## Ipotesi e approssimazioni
Un altro passo fondamentale è **formulare delle ipotesi e delle approssimazioni**. Durante il corso ne incontreremo molte, e imparerete ad applicarle correttamente.
Prima di passare ai calcoli numerici, è essenziale **strutturare il problema in modo simbolico**. Affrettarsi nei calcoli senza avere una chiara impostazione porta a confondere errori matematici con errori concettuali. Questo rende il processo più difficile e può portare a risultati errati. Inoltre, se dovete tornare indietro per correggere un errore di impostazione, rischiate di perdervi nel processo.
Un altro aspetto fondamentale è **identificare i parametri chiave** che determinano se una certa semplificazione sia accettabile o meno. Ad esempio, quando si studia la cinetica di Michaelis-Menten, spesso si utilizza una relazione non lineare tra la velocità di reazione e la concentrazione del substrato. Tuttavia, in molti casi è possibile semplificare il problema assumendo una cinetica di ordine zero o di primo ordine, rendendo i calcoli molto più gestibili.
### Fenomeni di trasporto tra fasi
Nel corso del nostro studio, inizieremo descrivendo i fenomeni di trasporto **all'interno di una singola fase**, per poi analizzare il trasporto **attraverso un'interfaccia** e infine considerare il trasporto **tra più fasi**. Questo ci permetterà di comprendere non solo come avvenga il trasporto di materia o quantità di moto all'interno di un sistema, ma anche come queste grandezze vengano trasferite tra fasi diverse.
Inizieremo con casi semplici, **unidimensionali**, spesso assumendo **condizioni stazionarie**, cioè situazioni in cui le grandezze in gioco non variano nel tempo. È importante però comprendere che **stato stazionario e stato di equilibrio non sono la stessa cosa**.
- **Uno stato di equilibrio** è caratterizzato da condizioni costanti di temperatura, pressione e composizione, e si osserva tipicamente in **sistemi chiusi**.
- **Uno stato stazionario**, invece, si verifica quando le variabili del sistema non cambiano nel tempo, ma il sistema può comunque scambiare materia ed energia con l'ambiente.
Se un sistema è **aperto**, bisogna considerare che può scambiare sia materia sia energia (sotto forma di calore e lavoro). Questo comporta una maggiore complessità nella modellizzazione, poiché occorre tenere conto del trasporto netto di massa e delle interazioni energetiche.
### Principi di conservazione e bilanci
Per descrivere i fenomeni di trasporto, faremo uso dei **principi di conservazione**, che costituiscono la base delle equazioni matematiche che governano il sistema. Un buon esempio è il concetto di **bilancio**, che può essere paragonato al controllo delle spese in un portafoglio: $$\text{Quantità iniziale} + \text{Quantità entrata} - \text{ Quantità uscita} = \text{ Quantità finale}$$
In modo analogo, quando analizziamo il trasporto di quantità di moto o materia, dobbiamo sempre considerare **quanto entra, quanto esce e quanto si accumula nel sistema**.
Nella prossima fase, scriveremo il primo bilancio generale e vedremo come può essere applicato ai diversi problemi di trasporto. Se incontrerete difficoltà, potremo riformulare le equazioni in una forma più intuitiva, adattandole alle esigenze di ciascun problema. Tuttavia, vedrete che, traducendo i principi di conservazione in equazioni matematiche, ci troveremo di fronte a sistemi che sembrano incompleti. Questo accade perché dobbiamo ancora descrivere i meccanismi che regolano il **trasferimento della materia e della quantità di moto** attraverso il sistema.
## Definizioni e importanza delle condizioni al contorno
Quando si studiano i fenomeni di trasporto, è fondamentale definire **i confini del sistema**, più correttamente chiamati **contorni**. In inglese, il termine utilizzato è _boundary conditions_, ovvero condizioni al contorno.
Dove si applicano queste condizioni? Dopo aver identificato un **volume di controllo**, si stabilisce la superficie che lo delimita. A questo punto, è necessario determinare **il flusso di quantità di moto e di materia** che attraversa questo confine, ovvero la velocità con cui tali grandezze vengono scambiate tra il sistema e l’ambiente circostante.
Per descrivere questi scambi utilizzeremo il concetto di **flusso**, che rappresenta la quantità di una grandezza trasportata attraverso un’unità di superficie nell’unità di tempo. Questo concetto sarà essenziale nella formulazione delle **equazioni di conservazione**, che tradurremo in forma matematica.
All’interno di queste equazioni, il flusso sarà un termine chiave: dovremo definirlo in relazione allo stato del sistema interno e alle condizioni esterne. In pratica, dovremo stabilire come il flusso dipenda dalla concentrazione, dalla velocità e da altri parametri di variazione.
### Flussi e relazioni costitutive
L’espressione che lega il flusso alle condizioni operative del sistema è una **caratteristica intrinseca del sistema stesso**. Per chiarire questo concetto, possiamo fare riferimento all’**equazione di Newton per i fluidi**.
I fluidi che seguono la legge di Newton, detti **fluidi newtoniani**, sono generalmente costituiti da molecole di basso peso molecolare (inferiore a circa 5 milioni). Tuttavia, esistono fluidi che non rispondono a questa legge, detti **fluidi non-newtoniani**, il cui comportamento varia caso per caso.
Quando si assegna una relazione specifica tra **sforzo di taglio e gradiente di velocità** (ad esempio, una legge di potenza o la legge di Newton stessa), si sta specificando il comportamento di un particolare fluido. L’equazione che descrive questa relazione si chiama **equazione costitutiva** e può riferirsi a diverse grandezze:
- Relazione tra **flusso di quantità di moto** e **gradiente di velocità**.
- Relazione tra **flusso di materia** e **gradiente di concentrazione**.
Durante il corso vedremo numerosi esempi di queste equazioni costitutive e le loro applicazioni.
### Assegnazione dei parametri nel modello
Un altro passo cruciale nella modellizzazione è l’**assegnazione delle proprietà del sistema**, ovvero dei valori numerici ai parametri presenti nelle equazioni. Un modello complesso, se non corredato di parametri adeguati, è inutile.
Questi parametri non possono essere scelti arbitrariamente: devono essere determinati attraverso **misure sperimentali** o reperiti in letteratura scientifica. Senza valori realistici, il modello non avrà alcuna validità pratica.
### Differenza tra equazioni differenziali e algebriche
Spesso, nel nostro studio, arriveremo a sistemi di equazioni che possono essere:
- **Equazioni differenziali**, che descrivono la variazione di una grandezza nello spazio e/o nel tempo.
- **Equazioni algebriche**, che esprimono relazioni dirette tra le grandezze senza considerare variazioni temporali o spaziali.
Un’equazione differenziale risponde alla domanda: _"Come varia una grandezza nel tempo e/o nello spazio?"_  
Un’equazione algebrica, invece, si limita a stabilire relazioni tra grandezze senza considerare la loro evoluzione.
Quando si utilizza un’equazione algebrica, si sta implicitamente facendo un’**approssimazione**, trascurando la variabilità spaziale o temporale. Ad esempio, si può ipotizzare che una grandezza sia uniformemente distribuita nello spazio e studiarne solo l’evoluzione temporale, o viceversa.
#### Validazione della soluzione e confronto con la realtà
Una volta ottenuta la soluzione di un problema, il lavoro non è concluso. È necessario **valutare la correttezza della soluzione**, confrontandola con:
1. **Altri risultati in letteratura**, per verificare se i valori ottenuti sono in linea con studi precedenti.
2. **Sperimentazione diretta**, nel caso di modelli innovativi, per verificare se il modello descrive in modo accurato un fenomeno reale.
L'obiettivo finale è sviluppare **modelli affidabili**, capaci di descrivere con precisione il comportamento di un sistema.
#### Applicazione ai modelli compartimentali
Un esempio importante di modellizzazione è rappresentato dai **modelli compartimentali**, utilizzati, ad esempio, in **farmacocinetica e farmacodinamica** per descrivere il comportamento dei farmaci nell’organismo.
Il corpo umano è un sistema estremamente complesso e spesso, per semplificarne lo studio, viene suddiviso in **compartimenti**. Questi compartimenti rappresentano porzioni del sistema che interagiscono tra loro attraverso scambi di materia ed energia.
Studiare i fenomeni di trasporto in questo contesto permette di comprendere come una sostanza si distribuisce, viene metabolizzata ed eliminata dal corpo, fornendo strumenti essenziali per la progettazione di terapie efficaci.
## Le operazioni unitarie nei sistemi biologici e nei processi di trasporto
### Dalla complessità alla semplificazione
Quando si descrive il corpo umano, lo si suddivide in **sistemi di organi**, ciascuno dei quali è costituito da diversi tipi di **tessuti**. Questi sistemi, poi, sono collegati tra loro attraverso **il sistema nervoso, il sistema circolatorio** e altri meccanismi di comunicazione biologica. La complessità è dunque molto elevata, e per poterla studiare in modo efficace è necessario **semplificare il problema**.
Un approccio utile consiste nel considerare il **sistema circolatorio** come un processo industriale. Proviamo a fare un parallelismo con un’attività quotidiana: **preparare la cena**. Il nostro obiettivo finale è ottenere un piatto pronto, ma per farlo è necessario **scomporre il processo** in una serie di operazioni collegate tra loro.
Ad esempio, se vogliamo preparare un minestrone, non possiamo semplicemente mescolare carote e cipolle crude. Dobbiamo prima **lavarle, tagliarle, soffriggerle, cuocerle**, e così via. Ognuna di queste fasi rappresenta un’**operazione unitaria**, cioè un passaggio fondamentale che, indipendentemente dal piatto finale, può essere applicato anche ad altre preparazioni culinarie, come un risotto o uno zabaione.
Lo stesso principio vale per i **processi biologici**: possiamo scomporre un sistema complesso in **operazioni fondamentali**, che rimangono valide indipendentemente dal materiale o dal contesto specifico in cui vengono applicate.
### Concetto di operazioni unitarie
Le **operazioni unitarie** sono gli **stadi fondamentali** nei quali si può suddividere un processo complesso. Esse si basano su principi generali, indipendenti dal materiale specifico su cui vengono applicate.
Ad esempio:
- **Tagliare** è la stessa operazione sia che si tratti di cipolle, carote o patate.
- **Bollire** è un’operazione identica sia che si tratti di cuocere le verdure che la pasta.
- **Filtrare** è lo stesso processo, indipendentemente dal fluido o dal materiale da separare.
Questi concetti non si applicano solo all’ingegneria chimica o ai processi industriali, ma anche ai **processi biologici**.
### Applicazione delle operazioni unitarie al sistema circolatorio
Se analizziamo il **sistema circolatorio** come un processo, possiamo individuare una sequenza di operazioni fondamentali. Per semplificare, concentriamoci sulla **circolazione polmonare**, ovvero la parte del sistema circolatorio che si occupa dell’ossigenazione del sangue.
Per descrivere questo processo, possiamo individuare diverse operazioni unitarie:
1. **Pompa** – Il sangue deve essere messo in circolazione attraverso un sistema di pompaggio. Nel corpo umano, questa funzione è svolta dal **cuore**.
2. **Circuito di distribuzione** – Il sangue viene inviato verso i **polmoni** attraverso i **vasi sanguigni**.
3. **Scambio di gas** – Nei **polmoni**, il sangue rilascia **anidride carbonica** e assorbe **ossigeno** grazie agli **alveoli polmonari**.
Se confrontiamo questo sistema con un **polmone artificiale**, possiamo notare che le operazioni unitarie sono simili:
- Il sangue viene pompato da un **dispositivo meccanico** anziché dal cuore.
- Il circuito di distribuzione è costituito da **tubi e membrane** invece che da vasi sanguigni.
- Lo scambio di gas avviene in una **camera di ossigenazione** piuttosto che negli alveoli polmonari.
In entrambi i casi, troviamo sempre le stesse operazioni fondamentali: **pompaggio, distribuzione e scambio di gas**. Questo dimostra come un sistema complesso possa essere schematizzato e analizzato attraverso le **operazioni unitarie**.
#### Componenti di un polmone artificiale
Un polmone artificiale è un dispositivo progettato per sostituire, temporaneamente o permanentemente, la funzione respiratoria. Per comprenderne il funzionamento, possiamo suddividerlo nei suoi **elementi costitutivi principali**:
1. **Pompa** – Necessaria per far circolare il sangue nel sistema. Nel corpo umano, questa funzione è svolta dal **cuore**, mentre nel polmone artificiale è affidata a una pompa meccanica.
2. **Circuito di circolazione** – Un sistema di **tubi** che convoglia il sangue dalla pompa verso la membrana di scambio gassoso.
3. **Scambiatore di gas** – Simula la funzione degli **alveoli polmonari**, permettendo il trasferimento dell’ossigeno nel sangue e la rimozione dell’anidride carbonica.
4. **Filtri** – Servono a prevenire la formazione di **coaguli**, che potrebbero rientrare nella circolazione e causare complicazioni gravi.
5. **Riserva di sangue** – Un serbatoio che garantisce un volume di sangue disponibile per compensare eventuali perdite e mantenere la pressione di circolazione.
Rispetto al polmone naturale, il polmone artificiale presenta materiali meno biocompatibili e un funzionamento più rigido. Per questo motivo, vengono implementati **sistemi di monitoraggio** e dispositivi aggiuntivi, come l’**ossigenatore** e i **filtri**, per minimizzare i rischi per il paziente.
#### Schematizzazione e modellizzazione
Quando si studia un sistema biologico complesso come il **polmone**, è utile adottare un **approccio schematizzato**. Un diagramma semplificato del **circuito polmonare artificiale** può essere rappresentato con:
- Una **pompa** che genera il flusso di sangue.
- Un sistema di **tubi** che trasporta il sangue.
- Uno **scambiatore di gas** dove avviene l’ossigenazione.
- Un **serbatoio** per il mantenimento del volume circolante.
Questa rappresentazione è la stessa che si utilizza per **modelli di trasporto di gas e fluidi**. Dal punto di vista dei **fenomeni di trasporto**, possiamo descrivere questi processi in termini di **equazioni matematiche** che modellano il flusso di sangue e il trasferimento di gas attraverso le membrane polmonari artificiali.
### Dai modelli semplici ai sistemi complessi
Una volta compresi i modelli di base delle **operazioni unitarie**, possiamo combinarli per descrivere **processi complessi**. Lo studio delle **equazioni di trasporto** ci permetterà di analizzare in dettaglio come la materia e la quantità di moto si muovano all’interno di questi sistemi.
Per farlo, utilizzeremo:
- **Equazioni differenziali**: descrivono **variazioni nel tempo e nello spazio** di una grandezza.
- **Equazioni algebriche**: stabiliscono relazioni dirette tra grandezze, trascurando variazioni spaziali e temporali.
L’uso di **equazioni differenziali** è necessario quando vogliamo analizzare la distribuzione spaziale e temporale di una grandezza. Se invece si assume che il sistema sia **uniforme**, possiamo semplificare il modello usando solo equazioni algebriche.
Questo approccio viene utilizzato, ad esempio, nei **modelli farmacocinetici**, dove il corpo è suddiviso in **compartimenti** e si studia il flusso di farmaci tra di essi.
#### Modelli complessi vs modelli semplici
Un modello dettagliato può fornire una rappresentazione più accurata della realtà, ma **non sempre un modello più complesso è migliore**.
Infatti:
- Un modello è efficace solo se i **parametri** che lo definiscono sono **stimabili con precisione**.
- Un modello troppo complesso, con parametri incerti, rischia di essere inutile o inaffidabile.
- Un modello più semplice, che rappresenta la realtà con un livello accettabile di approssimazione, può essere più utile in applicazioni pratiche, ad esempio in ambito **medico e terapeutico**.
L’obiettivo è trovare un equilibrio tra **accuratezza e semplicità**, scegliendo il modello più adatto al problema da risolvere.
#### Importanza dei modelli comportamentali
I **modelli compartimentali** sono ampiamente utilizzati nell'industria farmaceutica, in particolare in **farmacodinamica** e **farmacocinetica**, per descrivere il comportamento dei farmaci all'interno dell'organismo. Questi modelli, sebbene semplici, permettono di ottenere informazioni essenziali sulla distribuzione e sull'efficacia di un farmaco.
Nel tempo, tuttavia, si è passati a modelli più complessi, che integrano approcci dinamici e descrizioni più dettagliate dei processi biologici.
Un esempio concreto di applicazione dei modelli compartimentali è rappresentato dal **bioreattore**, un dispositivo utilizzato per la coltura di cellule o batteri in condizioni controllate.
##### Descrizione di un bioreattore e approssimazioni del modello
Un bioreattore è un recipiente nel quale avvengono **reazioni biologiche**. Il funzionamento tipico di un bioreattore prevede:
1. **Aggiunta di batteri** (ingegnerizzati o meno).
2. **Aggiunta di un terreno di coltura**, contenente tutti i nutrienti necessari per la crescita e la produzione di sostanze.
3. **Regolazione di temperatura e pressione** per ottimizzare le condizioni di crescita.
4. **Osservazione dell’evoluzione del sistema**, monitorando come i batteri trasformano i reagenti nei prodotti desiderati.
Dal punto di vista della modellizzazione, si fa spesso l’**approssimazione di mescolamento perfetto**: si assume che all’interno del reattore la concentrazione delle diverse specie chimiche sia **uniformemente distribuita** in ogni punto del liquido.
###### Cosa implica questa approssimazione
- Si ipotizza che **la concentrazione di batteri, reagenti e nutrienti sia uguale ovunque** nel bioreattore.
- Le variabili dipendono **solo dal tempo**, non dallo spazio.
- Si trascurano eventuali gradienti di concentrazione locali.
Un bioreattore può essere **alimentato in modo continuo**, cioè con un flusso costante di **nutrienti in ingresso** e di **prodotti in uscita**. Questo permette di mantenere **una concentrazione costante** dei componenti, portando il sistema a una condizione di **stato stazionario**, in cui le grandezze non variano più nel tempo.
##### Verifica dell'approssimazione e limiti del modello
Anche se il modello assume una distribuzione uniforme delle concentrazioni, in realtà ciò non accade perfettamente. Se si esegue un esperimento in cui si introduce un colorante nel bioreattore, si osserverà che la materia non si distribuisce immediatamente in modo uniforme, ma presenta zone con concentrazioni differenti.
Questo effetto dipende dalla velocità di miscelazione:
- Aumentando il **numero di giri dell’agitatore**, la distribuzione diventa più uniforme.
- Se la miscelazione è insufficiente, si creano gradienti di concentrazione che invalidano l’ipotesi del modello.
###### Conseguenze pratiche
L'uso di un **modello semplice** implica che i risultati previsti potrebbero non coincidere perfettamente con la realtà. Per ottenere risultati più accurati, è necessario **progettare il sistema in modo che le condizioni reali siano il più possibile simili alle ipotesi del modello**.
#### Utilità dei modelli semplici
Nonostante le limitazioni, **i modelli semplici sono fondamentali** perché forniscono un primo livello di comprensione del sistema.
Per esempio, in ambito medico:
- Non è essenziale conoscere una concentrazione con **precisione assoluta** (es. 0.423456 vs 0.423).
- È più importante sapere **se il valore è vicino a 0.1 o a 0.9**, per prendere decisioni rapide sulla terapia da somministrare.
##### Quando scegliere un modello complesso
Un modello più dettagliato può offrire previsioni più precise, ma è utile solo se i parametri che lo descrivono possono essere stimati con **sufficiente accuratezza**.
- **Un modello semplice e ben calibrato è spesso più efficace** di un modello complesso con parametri incerti.
- La scelta migliore è sempre **il modello più semplice che fornisce risultati soddisfacenti**.
- Modelli più avanzati possono essere usati successivamente per **affinare le previsioni**, ma solo quando necessario.
# Studio del trasporto di quantità di moto e materia
## Obiettivi dello studio
Nel nostro percorso, ci concentreremo sul **trasporto di due grandezze fondamentali**:
1. **Quantità di moto** – per analizzare **pressione, velocità, gradienti di velocità e forze** agenti sul sistema.
2. **Materia** – per stimare **la velocità con cui le sostanze vengono trasportate e distribuite all'interno di un sistema**.
Questi concetti sono essenziali sia in ambito ingegneristico che medico, poiché influenzano fenomeni cruciali come la **circolazione sanguigna**, lo **scambio di gas nei polmoni** e il **trasporto di farmaci nei tessuti**.
## Dinamica dei fluidi: dalla statica alla dinamica
L'analisi della quantità di moto si suddivide in tre livelli di complessità crescente:
- **Fluido-statica** – Studia i fluidi in condizioni di equilibrio, permettendo di stimare **distribuzioni di pressione**.
- **Cinematica dei fluidi** – Analizza la distribuzione delle **velocità** senza considerare le forze che le determinano.
- **Fluido-dinamica** – Introduce le **forze in gioco**, permettendo di descrivere con maggiore dettaglio il comportamento del fluido.
Questa progressione ci permette di **raffinare le stime** e comprendere meglio le forze che governano il movimento dei fluidi.
## Importanza medica e applicazioni
Questi concetti sono rilevanti anche in ambito medico. Ad esempio, studiare le forze e le pressioni nei vasi sanguigni può aiutare a **prevedere il rischio di aneurismi** in pazienti con pareti vascolari indebolite. La fluidodinamica è quindi uno strumento essenziale per analizzare condizioni patologiche e ottimizzare interventi terapeutici.
## Trasporto di materia e scambio con l'ambiente
Nel caso del trasporto di materia, il nostro obiettivo sarà **stimare la velocità con cui una sostanza si muove e si distribuisce all’interno di un sistema**, oltre a **quantificare gli scambi con l’ambiente**. Questo è particolarmente importante nello studio di processi biologici come:
- **Diffusione di ossigeno e anidride carbonica nei polmoni**.
- **Distribuzione di farmaci nel corpo**.
- **Movimento di nutrienti nei tessuti e negli organi**.
In ogni caso, l’attenzione sarà focalizzata sulle **concenztrazioni delle sostanze** e sui loro effetti nel contesto del processo in esame.
## Volume di controllo e la modellizzazione del trasporto
### Definizione di volume di controllo
Per sviluppare un **modello matematico** di un sistema, il primo passo è definire il **volume di controllo**, ovvero la regione dello spazio in cui analizziamo il comportamento delle grandezze fisiche. Possiamo immaginarlo come un **borsellino**, dentro il quale registriamo entrate e uscite di materia e quantità di moto attraverso le **equazioni di bilancio**.
### Dimensioni del volume di controllo
Il volume di controllo deve rispettare alcune condizioni fondamentali:
1. **Deve essere sufficientemente grande** per consentire una descrizione basata sulla **meccanica del continuo**.
    - Nei **liquidi**, deve essere molto più grande della **distanza intermolecolare**.
    - Nei **gas**, deve superare il **cammino libero medio** delle molecole.
2. **La sua forma può variare** e dipende dalla geometria del sistema studiato.
3. **Deve essere sufficientemente piccolo** per garantire che all'interno la materia sia **uniformemente distribuita**, in modo da poter approssimare il sistema con equazioni differenziali o modelli compartimentali.
### Volume di controllo e distribuzione delle grandezze
Se vogliamo descrivere il comportamento di grandezze come **velocità o concentrazione**, il volume di controllo deve essere scelto con attenzione:
- **Nei modelli compartimentali** (ad esempio in farmacocinetica), il volume di controllo è **grande** e si assume che la materia sia uniformemente distribuita in ogni compartimento.
- **Nei modelli differenziali**, se vogliamo descrivere come una grandezza varia nello spazio, il volume di controllo deve essere **piccolo** fino al limite **infinitesimale**, così da poter considerare variazioni locali delle grandezze in funzione della posizione.
Se la materia è **uniformemente distribuita** nel volume di controllo, allora:
- La **concentrazione** all'uscita sarà uguale a quella all'interno.
- Non ci saranno variazioni spaziali all’interno del volume.
Un esempio intuitivo è la **soluzione di zucchero in acqua**: se agitiamo la soluzione fino a ottenere una concentrazione uniforme, ogni cucchiaino prelevato avrà la stessa concentrazione.
### Volume di controllo per sistemi con gradiente di concentrazione
Se invece vogliamo studiare come varia la concentrazione lungo una direzione, il volume di controllo deve essere:
- **Piccolo nella direzione lungo la quale avviene la variazione**.
- **Dimensionato opportunamente nelle altre direzioni**, a seconda del tipo di sistema.
Ad esempio, se vogliamo analizzare come varia la concentrazione lungo **un tubo**, adottiamo un sistema di coordinate cartesiane e scegliamo un volume di controllo **unidimensionale** lungo l’asse $x$ (o $z$), allineandolo con il flusso.
#### Sistema di coordinate per la modellazione
Nella modellizzazione dei fenomeni di trasporto, possiamo scegliere diverse rappresentazioni per descrivere le variazioni delle grandezze in un sistema. 
- **Sistema cartesiano** ($x, y, z$): utilizza coordinate lineari ortogonali.
- **Sistema cilindrico** ($r, \theta, z$): utilizza coordinate radiali e angolari, più adatte per sistemi con simmetria circolare, come i tubi.
Se, ad esempio, consideriamo un fluido che scorre all'interno di un tubo, potremmo descrivere come le grandezze variano lungo:
- **L'asse longitudinale** $z$, per studiare l'evoluzione lungo la direzione del flusso
- **Il raggio** $r$, per verificare eventuali variazioni dal centro verso la parete del tubo
- **L'angolo** $\theta$, per analizzare eventuali disomogeneità nella distribuzione lungo al circonferenza.
Tuttavia, nel nostro studio **ci limiteremo a sistemi monodimensionali**, concentrandoci sulla variazione lungo un solo asse spaziale.
#### Scelta del volume di controllo nei sistemi monodimensionali
Se vogliamo analizzare **la variazione della concentrazione lungo l'asse** $z$ di un tubo, dobbiamo assumere che lungo le altre due direzioni ($x, y \text{ o } r, \theta$), la concentrazione sia **uniforme**.
##### Caratteristiche del volume di controllo
- Se la concentrazione è **uniforme lungo** $r$ e $\theta$, il volume di controllo avrà **una forma cilindrica con sezioni costanti** lungo l'asse $z$.
- Se consideriamo un tubo con **sezione quadrata**, l’asse $z$ saràparallelo alle pareti del tubo, e il volume di controllo avrà **una forma parallelepipeda**
- La sua dimensione sarà **piccola lungo** $z$, per catturare le variazioni lungo questa direzione.
##### Volume di controllo nei sistemi uniformi
Quando un sistema è **completamente miscelato**, cioè quando la concentrazione è la stessa in ogni punto del recipiente, il volume di controllo può coincidere con **l'intero volume del sistema**. In questo caso:
- La concentrazione varia **solo nel tempo**, non nello spazio.
- Il bilancio di materia viene scritto considerando **l’intero recipiente**.
Se invece vogliamo studiare come la concentrazione **varia nello spazio**, dobbiamo scegliere un volume di controllo **piccolo nella direzione lungo cui analizziamo le variazioni**.
### Importanza della scelta del volume di controllo
Definire correttamente il volume di controllo è **fondamentale** perché determina il modo in cui impostiamo le equazioni di bilancio. Ad esempio:
- Se scegliamo un **volume di controllo grande**, possiamo descrivere il comportamento globale del sistema, ma perdiamo informazioni locali sulle variazioni spaziali.
- Se scegliamo un **volume di controllo piccolo**, possiamo studiare con maggiore precisione le variazioni lungo una direzione specifica.
La scelta del volume di controllo dipende quindi dall’**obiettivo dell’analisi**:
- Per studiare variazioni **nel tempo**, possiamo usare un volume grande.
- Per studiare variazioni **nello spazio**, dobbiamo usare un volume piccolo lungo la direzione di interesse.
### Definizione del volume di controllo in un sistema cilindrico
Nel caso di un fluido che scorre all'interno di un **tubo cilindrico**, il volume di controllo deve essere scelto con attenzione per descrivere accuratamente le variazioni delle grandezze fisiche.
- Consideriamo un **cilindro di raggio** $R$ pari al raggio interno del tubo
- La coordinata angolare $\theta$ può essere presa su un **intero giro di 360°** per includere tutta la sezione trasversale del tubo.
- Se vogliamo studiare **variazioni lungo l’asse** $Z$, dobbiamo delimitare il volume di controllo con **due sezioni trasversali** distanziate tra loro di una lunghezza infinitesimale $\Delta Z$.
Questa scelta ci permette di studiare il **trasporto di materia e quantità di moto** lungo l’asse del tubo, trascurando eventuali variazioni lungo il raggio e la circonferenza.
#### Dimensione del volume di controllo
Per ottenere un volume di controllo utile all’analisi, dobbiamo rispettare due condizioni:
1. **Essere abbastanza grande** da poter essere descritto con la meccanica del continuo.
2. **Essere sufficientemente piccolo** da garantire che, al suo interno, le grandezze siano **uniformemente distribuite**.
Nel caso in cui il fluido sia **uniformemente distribuito nel volume di controllo**, la concentrazione della specie che esce sarà la stessa di quella interna, poiché **non ci sono variazioni spaziali all’interno del volume scelto**.
Se invece vogliamo analizzare **variazioni lungo il raggio** $R$, dobbiamo scegliere un volume che **comprenda un sottile strato compreso tra** $R$  e $R + \Delta R$. Questo ci permetterà di studiare come la concentrazione o la velocità variano radialmente.
#### Superficie di controllo e scambi con l'ambiente
Il volume di controllo deve essere delimitato da una **superficie di controllo**, ovvero una superficie ideale attraverso cui vengono scambiate quantità di moto e materia tra il sistema e l’ambiente esterno.
Le superfici di controllo devono:
- **Includere tutte le interfacce attraverso cui avvengono gli scambi** con l’ambiente.
- **Essere definite in modo da poter calcolare i flussi** entranti e uscenti di materia ed energia.
### Passaggi per la costruzione di un modello
1. **Creare uno schema** del sistema da analizzare.
2. **Identificare le variabili**:
    - **Variabili indipendenti**: tempo e coordinate spaziali ($x, y, z$ o $r, \theta, z$).
    - **Variabili dipendenti**: grandezze che descrivono lo stato del sistema, come temperatura, velocità e pressione.
3. **Definire il volume di controllo** in base ai criteri di continuità e uniformità.
4. **Individuare la superficie di controllo**, includendo tutte le interfacce attraverso cui avviene il trasporto di materia e quantità di moto.
5. **Formulare le equazioni di bilancio**, considerando gli scambi tra il sistema e l’ambiente circostante.
#### Sistemi chiusi e sistemi aperti
Per comprendere come avviene lo **scambio di materia e quantità di moto**, dobbiamo distinguere tra:
- **Sistemi chiusi**, dove alcune grandezze possono essere trasferite **senza un trasporto netto di massa** (ad esempio, calore e lavoro).
- **Sistemi aperti**, dove la materia può entrare ed uscire, trasportando con sé proprietà come quantità di moto ed energia.
Quando definiamo una **superficie di controllo**, dobbiamo includere tutte le superfici attraverso cui avviene lo scambio:
1. **Scambio con trasporto netto di massa** → esempio: il sangue che entra e lascia un polmone.
2. **Scambio senza trasporto netto di massa** → esempio: il passaggio di ossigeno e anidride carbonica attraverso la membrana alveolare.
Nel caso dello **scambiatore di ossigeno nei polmoni**, la **superficie di controllo** comprende:
- Le membrane alveolari, attraverso cui l’**ossigeno e la CO₂ passano**, ma il sangue rimane confinato nei vasi capillari.
- I vasi sanguigni, perché il sangue trasporta i gas respiratori e si sposta fisicamente tra alveoli e circolazione sistemica.
Ogni superficie coinvolta nel trasporto di una grandezza fisica deve essere inclusa nel bilancio del sistema.
### Volume di controllo e le equazioni di bilancio
Dopo aver definito il **volume di controllo**, possiamo scrivere le **equazioni di bilancio**, che esprimono il principio di conservazione delle grandezze in esame.
Se scegliamo un volume di controllo **grande**, ad esempio l’intero ossigenatore, stiamo assumendo che **la concentrazione di ossigeno sia uniforme in tutto il volume**.  
Questo significa che non studieremo **le variazioni spaziali della concentrazione**, ma solo come la quantità totale di ossigeno entra, esce e si accumula nel sistema.
#### Struttura generale di un'equazione di bilancio
Ogni equazione di bilancio segue la stessa logica: $$\text{Flusso in ingresso} - \text{Flusso in uscita} + \text{Generalizzazione} = \text{Accumulo}$$Dove:
- **Il flusso in ingresso** rappresenta la quantità della grandezza che entra nel volume di controllo.
- **Il flusso in uscita** rappresenta la quantità che esce dal volume di controllo.
- **La generazione** tiene conto di eventuali processi interni che creano o consumano la grandezza (ad esempio, reazioni chimiche o metaboliche).
- **L’accumulo** misura la variazione della grandezza nel tempo all’interno del volume di controllo.
##### Concetto di accumulo
L’**accumulo** è un concetto essenziale nei sistemi dinamici: descrive come una grandezza varia nel tempo.
Un esempio intuitivo è quello di un **borsellino**:
- Se continuiamo ad aggiungere soldi, il denaro nel borsellino aumenta.
- Se ci sono perdite (un buco nel borsellino), il denaro diminuisce.
- Se qualcuno (es. una madre premurosa) aggiunge soldi segretamente, il bilancio cambia senza che ce ne accorgiamo.
Il principio è identico nel trasporto di materia:
- Se un sistema riceve più ossigeno di quanto ne consumi o espella, la quantità di ossigeno accumulata nel volume di controllo aumenta nel tempo.
- Se la quantità in ingresso è uguale a quella in uscita, il sistema raggiunge uno **stato stazionario**, in cui la concentrazione rimane costante nel tempo.
### Rappresentazione e interpretazione del bilancio
Possiamo scrivere il bilancio in modi diversi, a seconda del contesto.  
Ad esempio, se invece di un’apporto positivo di materia c’è un **prelievo** (come un figlio che prende soldi dal borsellino senza dirlo), la generazione diventa negativa.
Questo ci mostra come la formulazione del bilancio dipenda dalla **natura dei processi coinvolti**, ma la sua struttura rimane sempre la stessa.
#### Il termine di generazione e lo stato stazionario
Nell’equazione di bilancio, il **termine di generazione** rappresenta la velocità con cui una grandezza viene creata o consumata all’interno del sistema.
- Se la generazione è **positiva**, il termine appare nel **membro sinistro** dell’equazione, perché indica un incremento della grandezza nel volume di controllo.
- Se la generazione è **negativa**, il termine appare nel **membro destro**, poiché indica una perdita.
Utilizzando l’**analogia del borsellino**:
- La velocità con cui si mettono soldi nel borsellino (ad esempio, da parte nostra o della mamma) rappresenta un **aumento** della grandezza.
- La velocità con cui i soldi escono (per un buco o perché qualcuno li prende) rappresenta una **diminuzione**.
- Se il sistema è in **stato stazionario**, la quantità di denaro nel borsellino **non varia nel tempo**, perché gli ingressi e le uscite si bilanciano perfettamente.
Quando **non c’è accumulo**, il termine di variazione temporale si annulla e l’equazione si riduce a un semplice bilancio tra ingressi e uscite.
##### Sistemi chiusi vs sistemi aperti
A differenza dei sistemi chiusi, in un **sistema aperto** la proprietà in esame può entrare o uscire **associata a un trasporto netto di massa**. Questo cambia il modo in cui dobbiamo formulare il bilancio:
- Non possiamo più considerare il valore assoluto della grandezza nel sistema.
- Dobbiamo riferirci alla **velocità con cui la grandezza entra, esce o viene generata**.
Questo rappresenta un **cambio di prospettiva** rispetto ai sistemi chiusi studiati in altri ambiti della fisica
#### Principio di conservazione ed equazioni di bilancio
L’equazione di bilancio si basa su un **principio di conservazione**:
- La materia e la quantità di moto **non scompaiono** spontaneamente.
- Se una grandezza entra ed esce dal sistema, la sua variazione deve essere spiegata da meccanismi fisici precisi.
Se la proprietà in esame **non fosse conservata**, il bilancio non avrebbe senso, perché non potremmo descrivere matematicamente il sistema.
##### Condizioni di contorno e iniziali
Per risolvere un’equazione di bilancio, non basta scrivere l’equazione: è necessario definire le **condizioni al contorno** e, se presenti derivate nel tempo, le **condizioni iniziali**.
- **Il numero di condizioni al contorno** dipende dall’**ordine delle derivate spaziali** nell’equazione di bilancio.
- **Il numero di condizioni iniziali** dipende dalla presenza di **derivate temporali**.
###### Quando servono condizioni al contorno
- Se il sistema è **a parametri concentrati**, cioè si assume che la proprietà sia **uniformemente distribuita** nel volume di controllo, **non servono** condizioni al contorno.
- Se vogliamo studiare **variazioni spaziali** della proprietà, l’equazione sarà **differenziale**, e quindi avremo bisogno di almeno una condizione al contorno.
- Se l’equazione contiene **derivate di secondo ordine nello spazio**, saranno necessarie **due condizioni al contorno**, ad esempio nei casi in cui il sistema scambia materia con l’ambiente attraverso meccanismi di trasporto molecolare.
### Meccanismo di trasporto
Dopo aver definito il bilancio e le condizioni al contorno, dobbiamo chiederci: **come viene trasportata la materia?**
Il trasporto può avvenire in due modi principali:
1. **Trasporto convettivo** – La materia entra nel sistema associata a un **flusso netto di massa**.
2. **Trasporto diffusivo** – La materia si sposta nel sistema senza un movimento macroscopico di fluido, ma per effetto di gradienti di concentrazione.
Questi meccanismi saranno la base della nostra analisi nel prosieguo dello studio.
#### Trasporto convettivo
Il **trasporto convettivo** è un fenomeno che avviene quando una grandezza viene trasportata **insieme a un flusso netto di massa**. Questo significa che il movimento delle molecole non è indipendente, ma si verifica **in modo collettivo**, come un blocco unico.
In pratica, se un fluido si muove con una certa velocità, tutte le particelle al suo interno si sposteranno **insieme al fluido**, trasportando con sé **materia, energia o quantità di moto**. Questo è il meccanismo dominante nei processi in cui il fluido è in movimento, come il **trasporto di ossigeno nel sangue** o il **trasporto di calore in un sistema di ventilazione**.
#### Trasporto molecolare
Il **trasporto molecolare**, invece, è un fenomeno che avviene **a livello microscopico** e riguarda il movimento individuale delle molecole **indipendentemente dal flusso macroscopico del fluido**.
##### Fattori che influenzano il trasporto moleocolare
- **Diluzione della soluzione** – Se una soluzione è molto diluita, il trasporto molecolare può essere studiato considerando **solo il comportamento delle singole molecole**, senza tener conto delle interazioni tra esse.
- **Tipo di mezzo** – La mobilità di una molecola cambia a seconda che si trovi in un **gas, un liquido o un solido**.
- **Randomicità del processo** – Il trasporto molecolare è **causale**, non orientato, e dipende esclusivamente da meccanismi **statistici** legati alla distribuzione delle molecole
### Differenza tra trasporto convettivo e molecolare
La principale differenza tra i due meccanismi sta nel modo in cui la grandezza viene trasferita:
- **Nel trasporto convettivo**, il movimento è guidato da un flusso macroscopico e tutte le molecole si muovono insieme.
- **Nel trasporto molecolare**, invece, il trasferimento avviene per effetto di **gradienti** (di concentrazione, temperatura o velocità), e il movimento delle molecole è **randomico e diffuso**.
#### Ruolo dei gradienti nel trasporto molecolare
Il trasporto molecolare è promosso dalla presenza di **gradienti**, che rappresentano variazioni spaziali di una grandezza:
- **Gradiente di concentrazione** → favorisce la diffusione delle molecole da zone ad alta concentrazione a zone a bassa concentrazione.
- **Gradiente di velocità** → determina il trasferimento della quantità di moto tra strati di fluido con velocità diverse.
Anche se possiamo esprimere il **flusso** in funzione di un gradiente, il trasporto molecolare rimane un fenomeno **statistico**:
- Le molecole si muovono in modo casuale, senza una direzione preferenziale.
- La probabilità che una molecola si sposti da una zona ad alta concentrazione a una zona a bassa concentrazione è **maggiore** rispetto al contrario, determinando così un flusso netto nella direzione del gradiente.