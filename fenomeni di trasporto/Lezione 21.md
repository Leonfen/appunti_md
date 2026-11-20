# Modellazione nei fenomeni di trasporto
Spesso, nel contesto professionale, possono emergere domande legate alla distribuzione temporale di una sostanza o di una grandezza fisica all'interno di un sistema. È fondamentale saper rispondere a questi quesiti utilizzando metodi appropriati e informazioni corrette. Per esempio, ci si può chiedere **come varia nel tempo una certa quantità all’interno di un sistema** o **quando un rapporto tra grandezze scende sotto una soglia prefissata**. Si tratta di domande tipiche, specialmente per chi lavora con i dati in ambito scientifico o industriale.
## Esempio: distribuzione di sostanze in piastre di coltura
Un esempio classico riguarda lo studio della diffusione di materia nel tempo all’interno di un contenitore come una piastra di coltura (Petri dish). Questo tipo di sistema è ampiamente utilizzato da medici e biologi per osservare fenomeni cellulari, come la crescita o il metabolismo cellulare. L’approccio comune in questi casi è **modellare la distribuzione della materia come uniforme** su tutta la superficie della piastra, anche se questa semplificazione non è sempre corretta.
In particolare, **la distribuzione dell’ossigeno** può essere non uniforme. Quando una piastra viene posta in un incubatore, si stabilisce un equilibrio tra la concentrazione di ossigeno nella fase gassosa e quella nella fase liquida. Questo equilibrio influenza l’evoluzione temporale della concentrazione di altre specie chimiche.
## Applicazione medica: farmacocinetica e tossicità
Un'applicazione rilevante in ambito medico riguarda la somministrazione di un farmaco. Supponiamo che un farmaco venga iniettato nel paziente e si distribuisca attraverso il sistema circolatorio. Il problema può emergere nel momento in cui **il farmaco genera metaboliti potenzialmente tossici**.
Spesso la tossicità non è dovuta al farmaco in sé, ma ai prodotti della sua degradazione. Supponiamo allora che il farmaco sia soggetto a **due reazioni chimiche**:
1. Una reazione di degradazione del farmaco.
2. Una reazione che porta alla formazione del metabolita tossico.
L’obiettivo sarà allora quello di mantenere **la concentrazione del metabolita il più bassa possibile**, e per farlo è necessario **modellare l’intero processo biochimico**.
### Bilancio di massa: principi generali
Per affrontare il problema, bisogna scrivere **le equazioni di bilancio per ciascuna specie chimica coinvolta** nel processo. Se ci sono $N$ specie, saranno necessarie $N$ equazioni. Ogni equazione terrà conto delle velocità di reazione in cui la specie è coinvolta, sia come reagente che come prodotto.
La velocità con cui una specie viene consumata o prodotta dipende dalla **cinetica di reazione**. Nelle equazioni di bilancio, queste velocità devono essere rappresentate con segno positivo se la specie è un prodotto, e con segno negativo se è un reagente.
### Esempio di equazioni di bilancio
Per una generica specie $A$, la cui concentrazione varia nel tempo a causa di una reazione chimica, l'equazione di bilancio può essere scritta come: $$\frac{dC_{A}}{dt} = -k C_{A}$$Dove:
- $C_{A}$ è la concentrazione della specie $A$
- $k$ è la costante cinetica della reazione
#### Strumenti di simulazione
Per risolvere queste equazioni differenziali, si possono usare diversi strumenti. Anche se non è obbligatorio, è possibile utilizzare **Excel** o software come **Polymath** per l’integrazione numerica. È consigliabile affrontare prima l’esercizio manualmente per comprenderne la logica, e solo successivamente utilizzare strumenti di supporto.
## Reattori ideali: il CSTR
Passando ora ai modelli di reattori ideali, consideriamo il **reattore continuo a flusso perfettamente miscelato** (CSTR). Immaginate un reattore nel quale, attraverso una pompa, viene continuamente immessa materia contenente una certa specie chimica alla concentrazione $C_{in}$, e simultaneamente una quantità equivalente di fluido esce adl sistema, con concentrazione $C_{out}$.
L'ipotesi chiave è che la **concentrazione all'interno del reattore sia uniforme in ogni punto**. In tal caso, la concentrazione all’uscita è uguale a quella all’interno del reattore, cioè: $$C_{out} = C$$In un caso generale, l’equazione di bilancio per una specie $A$ in un CSTR può essere scritta come: $$V \frac{dC_{A}}{dt} = F(C_{A, in} - C_{A}) - r_{A}V$$Dove:
- $V$ è il volume del reattore
- $F$ è la portata volumetrica
- $r_{A}$ è il tasso di reazione per $A$
- $C_{A, in}$ è la concentrazione in ingresso
- $C_{A}$ è la concentrazione nel reattore (e quindi anche in uscita).
### Tipi di miscelazione e implicazioni nel bilancio di materia
Come discusso in precedenza, una buona miscelazione all’interno di un reattore può essere ottenuta attraverso diversi strumenti: agitatori orbitali, miscelatori con ancorotto magnetico, eliche meccaniche, oppure tramite effetti fluidodinamici specifici. L’efficienza della miscelazione ha un impatto diretto sulla stesura dell’equazione di bilancio per una specie chimica che viene alimentata e rimossa in modo continuo dal reattore, e che può inoltre subire reazioni biochimiche o metaboliche al suo interno.
#### Scelta del volume di controllo
Nel momento in cui si deve impostare l’equazione di bilancio, è essenziale scegliere un sistema di riferimento, ovvero il **volume di controllo**. In questo contesto, bisogna tenere presente che **la concentrazione della specie può variare sia nel tempo che nello spazio**, poiché la concentrazione all’ingresso è diversa da quella all’uscita del reattore.
Tuttavia, se la miscelazione è sufficientemente efficiente da garantire una **distribuzione uniforme della materia**, è possibile considerare un volume di controllo coincidente con l’intero volume del liquido nel reattore. In questo caso, le equazioni di bilancio si semplificano notevolmente.
#### Semplificazione dell'equazione di bilancio
Quando le concentrazioni sono spazialmente uniformi, è possibile portare fuori dall’integrale i termini relativi alla concentrazione e alla velocità di reazione. L’equazione di bilancio, nel caso semplificato, assume la seguente forma: $$\frac{dN}{dt} = \dot{n}_{in} - \dot{n}_{out} + rV$$Dove:
- $N$ è il numero di moli della specie nel volume di reazione
- $\dot{n}_{in}$ è la portata molare in ingresso
- $\dot{n}_{out}$ è la portata molare in uscita
- $r$ è il tasso di produzione (o consumo) per unità di volume dovuto alla reazione
- $V$ è il volume del reattore
#### Interpretazione dell'equazione
L’equazione mostra che il **numero di moli** della specie nel reattore varia nel tempo secondo tre contributi:
1. La quantità di specie introdotta nel sistema.
2. La quantità rimossa dal sistema.
3. La quantità generata o consumata a causa di reazioni chimiche o biochimiche.
L’equazione può anche essere riscritta in termini di concentrazione, dato che il numero di moli è uguale al prodotto tra concentrazione e volume: $$N = C \cdot V$$Analogamente, le portate molari in ingresso e in uscita si possono esprimere come: $$\dot{n}_{in} = Q \cdot C_{in}, \quad \dot{n}_{out} = Q \cdot C$$Dove:
- $Q$ è la portata volumetrica
- $C_{in}$ è la concentrazione della specie all'ingresso
- $C$ è la concentrazione della specie all’interno del reattore (uguale a quella in uscita, in ipotesi di perfetta miscelazione).
Sostituendo, otteniamo l’equazione in forma di concentrazione: $$V \frac{dC}{dt} = Q(C_{in} - C) + rV$$
##### Considerazioni sulla densità del fluido
Nel caso di fluidi incomprimibili a densità costante (tipico per fasi liquide), è possibile semplificare ulteriormente l’analisi. In tali condizioni, possiamo **assumere che la portata volumetrica in ingresso sia uguale a quella in uscita**, cioè: $$Q_{in} = Q_{out} = Q$$Questo vale solo se la densità del fluido non cambia, perché la **conservazione della massa** garantisce l’uguaglianza tra **portate massiche**, non tra portate volumetriche.
La portata massica è infatti definita come: $$\dot{m} = \rho \cdot Q$$Pertanto, l'uguaglianza tra portate volumetriche implica anche che la densità sia costante. Questa ipotesi è generalmente valida per la maggior parte delle soluzioni liquide usate in ambito biologico o chimico.
##### Forma finale dell'equazione di bilancio
Sotto le ipotesi di:
- volume del reattore costante,
- densità del fluido costante,
- perfetta miscelazione,
l’equazione finale per la concentrazione della specie assume la forma: $$\frac{dC}{dt} = \frac{Q}{V}(C_{in} - C) + r$$Questa equazione è la base per descrivere l’evoluzione temporale della concentrazione in reattori perfettamente miscelati, ed è largamente utilizzata per progettare sistemi biochimici, farmacocinetici e biotecnologici.
### Tempo di permanenza nel reattore
Nel caso in cui il **volume del reattore sia costante**, è possibile semplificare l'equazione del bilancio portando il volume fuori dal segno di derivata. Dividendo entrambi i membri dell’equazione per il volume del reattore $V$, si ottiene il rapporto tra portata volumetrica $Q$ e volume $V$: $$\frac{Q}{V}$$Dal punto di vista dimensionale, questo rapporto rappresenta: $$\frac{\text{volume}}{\text{tempo}} \cdot \frac{1}{\text{volume}} = \frac{1}{\text{tempo}}$$Quindi, ha le dimensioni del reciproco di un tempo. Si definisce **tempo caratteristico del reattore**, anche detto **tempo di permanenza** $\tau$, ed è dato da: $$\tau = \frac{V}{Q}$$Tale parametro rappresenta il tempo medio che una particella fluida trascorre all’interno del reattore.
### Equazione generale del CSTR
L’equazione del bilancio di materia per un reattore perfettamente miscelato (CSTR) alimentato in continuo e con fluido a **densità costante** si può scrivere come: $$\frac{dC}{dt} = \frac{1}{\tau} (C_{in} - C) + r$$Dove:
- $C$ è la concentrazione della specie all'interno del reattore (e anche in uscita)
- $C_{in}$ è la concentrazione in ingresso
- $r$ è la velocità di reazione (positiva se la specie è prodotta, negativa se consumata)
- $\tau$ è il tempo di permanenza
#### Stato stazionario
Nel caso in cui il sistema abbia raggiunto **lo stato stazionario**, ovvero quando le concentrazioni **non variano più nel tempo**, il termine di accumulo scompare: $$\frac{dC}{dt} = 0$$Pertanto, l’equazione di progetto si riduce a una **relazione algebrica**: $$0 = \frac{1}{\tau}(C_{in} - C) + r \Rightarrow C = C_{in} + \tau(-r)$$L’equazione mostra che la concentrazione all’interno del reattore dipende da:
- la concentrazione in ingresso,
- il tempo di permanenza,
- e la velocità con cui la specie viene trasformata (prodotta o consumata) dalla reazione.
#### Dalla forma differenziale a quella algebrica
Nel reattore **discontinuo ideale**, le proprietà variano nel tempo, portando a equazioni differenziali. Nel **CSTR a regime stazionario**, invece, le proprietà non variano più nel tempo, e la distribuzione è spazialmente uniforme: non servono equazioni differenziali, ma **equazioni algebriche**.
Questo passaggio semplifica significativamente l’analisi del sistema e rappresenta un punto fondamentale nella modellazione dei reattori.
#### Concentrazione uniforme e condizione di uscita
In un CSTR ben miscelato, la concentrazione in uscita è la stessa in **ogni punto del reattore**, per definizione. Se ad esempio la specie di interesse entra con una concentrazione $C_{in} = 5$mol/L e in uscita misuro $C = 3$ mol/L, questa stessa concentrazione si riscontra ovunque all'interno del reattore, grazie alla perfetta miscelazione. 
##### Interpretazione della reazione all'ingresso
La variazione della concentrazione all’interno del reattore è istantanea: appena il fluido entra, assume immediatamente la concentrazione finale, distribuita uniformemente. Questo perché si suppone che il mescolamento avvenga istantaneamente.
Tuttavia, l’andamento della concentrazione dipende dal **segno del termine rrr**:
- Se la specie è **consumata** nella reazione, $r < 0$: la concentrazione decresce.
- Se la specie è **prodotta**, $r > 0$: la concentrazione aumenta.
La **somma algebrica di tutte le velocità di reazione** in cui la specie è coinvolta determina se il bilancio sarà positivo o negativo.
### Relazione molare equivalente
L’equazione può anche essere scritta in termini di moli: $$\frac{dN}{dt} = \dot{n}_{in} - \dot{n}_{out} + rV$$Con:
- $N = C \cdot V$
- $\dot{n}_{in} = Q \cdot C_{in}$
- $\dot{n}_{out} = Q \cdot C$
E quindi la versione finale dell'equazione in moli: $$\frac{d(CV)}{dt} = Q(C_{in} - C) + rV$$La forma finale di queste relazioni permette di calcolare la concentrazione all’interno del reattore conoscendo i parametri operativi e le condizioni di ingresso. Nei casi pratici, queste espressioni vengono utilizzate per la **progettazione e l’ottimizzazione dei processi chimici e biochimici**, specialmente nei sistemi a flusso continuo.
### Esercizio guidato: reazione nel CSTR
Affrontiamo ora un esercizio insieme. Non daremo subito la soluzione: l’obiettivo è sviluppare una **capacità qualitativa di previsione** dei fenomeni. L’esercizio propone una reazione irreversibile in cui **una mole di specie A si trasforma in due moli di B**: $$A \xrightarrow{k} 2B$$La reazione avviene in un **CSTR** (Continuous Stirred Tank Reactor), ovvero un reattore completamente miscelato, dove si assume che la **distribuzione della materia sia omogenea in tutto il volume**.
#### Dati del problema
La reazione è:
- **Irreversibile**
- **Di primo ordine** rispetto alla specie A
Vengono forniti:
- la **costante cinetica** $k$
- il **tempo di permanenza** $\tau$
La domanda è determinare la **concentrazione della specie A nell'effluente del reattore a regime stazionario**.
#### Equazione di progetto: concetto chiave
L’equazione di progetto per un CSTR in condizioni stazionarie è: $$0 = \frac{1}{\tau} (C_{in} - C) - kC$$Questa espressione è fondamentale nei processi chimici. Spesso biologi e medici tendono a concentrarsi su singole variabili (portata, volume, concentrazioni), ma qui è importante capire che ciò che conta è il **prodotto tra tempo di permanenza e velocità di reazione**, cioè: $$\tau\cdot R$$In altre parole, non è rilevante quanto grandi siano separatamente portata, volume o velocità: **finché il loro rapporto mantiene lo stesso valore di** $\tau \cdot k$, la variazione di concentrazione all'interno del reattore sarà la stessa.
#### Calcolo della concentrazione a stato stazionario
La reazione è di decomposizione. L'equazione da risolvere è: $$\frac{1}{\tau}(C_{in} - C) = kC$$Riarrangiamo l'equazione per risolverla rispetto a $C$: $$C_{in} = C(1 + k\tau) \Rightarrow C = \frac{C_{in}}{1 + kr}$$Questa è la **concentrazione della specie A nell’effluente del reattore** a regime stazionario.
#### Analisi temporale: variazione della concentrazione nel tempo
Nel secondo quesito si analizza l’**andamento temporale della concentrazione della specie A**. In questo caso, **non siamo più in condizioni stazionarie**, ma analizziamo il transitorio che si verifica dopo un evento iniziale.
Due scenari sono proposti:
1. **Concentrazione iniziale nulla** nel reattore. A è alimentata solo attraverso il flusso in ingresso.
2. **Presenza iniziale di A** nel volume del reattore.
##### Impostazione generale
All’istante iniziale $t=0$ si inizia ad alimentare il reattore con una corrente a portata $Q$ contenente la specie A a concentrazione $C_{\text{in}}$​. Vogliamo sapere **come varia nel tempo la concentrazione in uscita**.
La **concentrazione nel reattore nel tempo** $C(t)$ può essere descritta dall'equazione differenziale: $$\frac{dC}{dt} = \frac{1}{\tau}(C_{in} - C) - kC$$
##### Caso 1: nessuna A inizialmente
Nel primo caso, la concentrazione iniziale è: $$C(0) = 0$$Il fluido entra e inizia ad accumulare A nel reattore. Con il tempo, la concentrazione crescerà fino a raggiungere il valore stazionario: $$C_{\text{staz}} = \frac{C_{in}}{1 + k\tau}$$
###### Aspettativa qualitativa
Il grafico della concentrazione in uscita nel tempo $C(t)$ sarà una curva crescente che tende asintoticamente al valore stazionario. 
##### Caso 2: a presente inizialmente
Nel secondo caso, si parte da una **concentrazione iniziale maggiore di zero**: $$C(0) = C_{0}>0$$Qui la traiettoria temporale della concentrazione dipenderà dal valore iniziale rispetto a $C_\text{staz}$: 
- Se $C_{0}>C_{\text{staz}}$ la curva sarà **decrescente** nel tempo
- Se $C_{0} < C_{\text{staz}}$ sarà **crescente**
In entrambi i casi, $C(t)$ tenderà a $C_{\text{staz}}$ per $t \to \infty$
##### Interpretazione della variazione
Questa variazione non è dovuta a effetti spaziali (come nei reattori a pistone), ma è legata all’accumulo o alla deplezione della specie chimica all’interno di un volume ben miscelato. Il comportamento del sistema è determinato:
- dalla velocità di ingresso della specie A,
- dalla sua reazione di decomposizione,
- dalla sua uscita dal reattore.
La variazione sarà:
- **un incremento** se A è un prodotto di reazione,
- **un decremento** se A è un reagente.
Nel nostro caso, A è un **reagente**, quindi la **concentrazione nel reattore diminuisce** nel tempo a causa della reazione.
#### Evoluzione temporale della concentrazione: primo caso
Iniziamo con l'analisi qualitativa della variazione della **concentrazione della specie A** all'interno di un reattore CSTR, quando **all'inizio non è presente reagente nel recipiente**.
##### Situazione iniziale
Al tempo $t = 0$, il reattore è vuoto di specie A. Subito dopo si comincia ad alimentare il sistema con una corrente che contiene A a concentrazione $C_{in}$.
##### Qual è la concentrazione della corrente in uscita per $t = 0^+$
La concentrazione dell'uscita sarà inizialmente nulla: $$C_{\text{uscita}} (t = 0^+) = 0$$
##### Come evolve nel tempo
Con il passare del tempo, A comincia ad accumularsi nel reattore: parte viene trasformata dalla reazione, parte esce. Quindi, la concentrazione della corrente in uscita comincia ad **aumentare progressivamente nel tempo**.
La crescita **non è a gradini**: è **continua e asintotica** verso un valore limite, che è la concentrazione stazionaria. Non è una variazione spaziale ma **temporale**, che riflette il processo di riempimento del sistema con reagente.
#### Evoluzione temporale della concentrazione: secondo caso
Passiamo ora al caso opposto: supponiamo che **all’istante iniziale sia già presente reagente** nel reattore, ad esempio con concentrazione iniziale pari a 2mol/L
##### Situazione iniziale
Allora avremo: $$C(0) = 2 \frac{mol}{L}$$e, di conseguenza, anche la concentrazione in uscita sarà inizialmente pari a 2mol/L $$C_{\text{uscita}}(0) = 2$$
###### Come evolve
Dato che stiamo alimentando il sistema con una concentrazione diversa da quella presente nel reattore, il sistema reagirà. Se la concentrazione iniziale è **maggiore** di quella stazionaria, questa comincerà a **decrescere** nel tempo, man mano che il sistema si avvicina al nuovo equilibrio.
#### Entrambi i casi: convergenza allo stato stazionario
In entrambi gli scenari, il sistema evolve verso lo **stesso valore di concentrazione stazionaria**, che abbiamo ricavato risolvendo l'equazione di progetto a regime: $$C_{\text{staz}} = \frac{C_{in}}{1 + k\tau}$$Entrambe le curve, sia quella crescente che quella decrescente, **tendono asintoticamente** verso questo valore. Questa è una conseguenza fondamentale della dinamica del sistema in presenza di **cinetiche lineari**.
#### Significato dello stato stazionario
Lo **stato stazionario** si ottiene **annullando il termine di accumulo** nell'equazione del bilancio. Si tratta della condizione operativa che il reattore raggiunge **dopo un tempo sufficientemente lungo**.
Formalmente: $$\frac{dC}{dt} = 0 \Rightarrow \text{Stato stazionario}$$Ma è importante sottolineare che questa è **un’approssimazione** che rappresenta il comportamento del sistema **per** $t \to \infty$, a condizione che la cinetica del sistema sia lineare. 
##### Cinetiche non lineari: attenzione a soluzioni multiple
Il ragionamento cambia nel caso di **cinetiche non lineari**, ad esempio nel caso di **cinetiche autocatalitiche** o **Michaelis-Menten**. In questi casi, il sistema può **ammettere più soluzioni stazionarie**.
Se risolviamo l’equazione in condizioni stazionarie, otteniamo una **soluzione algebrica unica**, che **non tiene conto delle condizioni iniziali**. Al contrario, la **soluzione transitoria**, descritta da un'equazione differenziale del primo ordine, **dipende necessariamente da una condizione iniziale**: $$\frac{dC}{dt} = \frac{1}{\tau}(C_{in} - C) - kC \quad \text{con }C(0) = C_{0}$$La **vera evoluzione del sistema** si ottiene **risolvendo l’equazione differenziale nel dominio del tempo** e osservando come la concentrazione varia. Il valore a cui si tende per $t \to \infty$ **coincide con la soluzione stazionaria** solo nel caso di **cinetiche lineari**.
Nel caso non lineare, lo **stato finale può dipendere dalla condizione iniziale**, e quindi l’equazione algebrica ricavata dallo stato stazionario **potrebbe non rappresentare correttamente il comportamento reale del sistema**.
##### Dipendenza delle soluzioni dalle condizioni iniziali
Quando la **cinetica di reazione non è lineare**, la soluzione del sistema **dipende fortemente dalla condizione iniziale**. È importante tenere a mente questa osservazione, anche se viene spesso trascurata in ambito biologico. Nei corsi avanzati di reattori, si mostra esplicitamente come questa dipendenza possa condurre a **problemi di instabilità**, che in certi contesti applicativi sono cruciali.
##### Verifica di una soluzione transitoria
Si può verificare ciò integrando un’equazione differenziale che descrive il comportamento transitorio del sistema, nel caso di cinetica del primo ordine. Questa equazione deriva da: $$\frac{dC}{dt} = \frac{1}{\tau}(C_{in} - C) - kC$$Integriamo questa equazione con opportune condizioni iniziali. Se la concentrazione iniziale del reagente è **maggiore dello stato stazionario**, essa **decresce** fino a raggiungere il valore stazionario. Se invece si parte da una concentrazione nulla, essa **aumenta** nel tempo fino allo stesso valore stazionario. Questo comportamento rafforza il concetto di **stato stazionario** come il valore di equilibrio raggiunto per $t \to \infty$
##### Perchè studiare questo tipo di dinamica
Queste nozioni sono essenziali per comprendere ciò che si cela dietro i **modelli compartimentali**, ampiamente utilizzati in **farmacocinetica** e **farmacodinamica**. Quando affronterete questi modelli, vi verranno fornite direttamente le **soluzioni**; tuttavia, conoscere l'origine matematica e fisica di tali soluzioni ne favorisce una comprensione più profonda.
#### Cosa sono i modelli compartimentali
I modelli compartimentali rappresentano il corpo umano come un insieme di **compartimenti interconnessi**, ciascuno dei quali rappresenta un gruppo di tessuti con caratteristiche simili in termini di:
- affinità per un farmaco,
- portata di sangue,
- proprietà fisiologiche.
Questo approccio viene utilizzato per:
- studiare la distribuzione dei farmaci,
- valutare la tossicità,
- ottimizzare le **vie di somministrazione** (orale, nasale, dermica, intravenosa...).
Poiché il corpo umano è un sistema **chiuso**, la distribuzione delle sostanze varia nel **tempo**, ma non può protrarsi all’infinito: prima o poi, ogni sostanza introdotta deve essere metabolizzata, espulsa o immagazzinata.
##### Struttura dei modelli
Nei modelli compartimentali:
- il **compartimento centrale** rappresenta zone fortemente irrorate (come cuore, fegato, reni)
- altri compartimenti periferici si connettono a esso.
In modelli più sofisticati (come quelli per la dialisi), si possono avere fino a **9–10 compartimenti**, per rappresentare il corpo in modo più dettagliato
Tutti i fenomeni nei compartimenti sono descritti mediante **cinetiche del primo ordine**:
- le **reazioni metaboliche** sono proporzionali alla concentrazione del farmaco,
- i **trasporti** tra compartimenti sono modellati come: $$\text{Velocità} = k \cdot C$$
dove $k$ è una costante di trasferimento e $C$ la concentrazione nel compartimento di origine. 
#### Analisi quantitativa nei modelli compartimentali
Dopo aver impostato il modello, si esegue un'**analisi statistica** per studiare l'evoluzione della concentrazione nei diversi compartimenti nel tempo. I **parametri principali** stimati sono:
- $C_{\text{max}}$​: la massima concentrazione raggiunta,
- $t_{\text{max}}$​: il tempo in cui tale concentrazione si verifica,
- **Tempo di emivita**: legato alla costante cinetica di eliminazione,
- **Area sotto la curva (AUC)**: rappresenta l'integrale della concentrazione nel tempo: $$\text{AUC} = \int_{0}^\infty C(t) dt$$
Moltiplicando l’AUC per la **portata ematica** si ottiene la **dose effettiva**: $$\text{Dose} = \text{AUC} \cdot Q$$
#### Modelli a un compartimento
Tra i modelli più semplici troviamo quelli a **un solo compartimento**, dove si assume che la sostanza si **distribuisca istantaneamente e uniformemente**. In questo caso:
- non si rappresenta alcun ingresso esplicito,
- il farmaco si considera somministrato **in bolo**, ovvero come una singola dose istantanea.
Questo tipo di modello è utile per descrivere la farmacocinetica in modo semplificato e fornisce una prima approssimazione del comportamento dinamico del farmaco nel corpo.
##### Concentrazione iniziale e somministrazione in bolo
Quando un farmaco viene somministrato in **bolo**, la **dose totale** introdotta nel corpo viene distribuita all’istante in un certo volume (ad esempio il volume di sangue). La **concentrazione iniziale** della specie chimica nel corpo si ottiene quindi dividendo la dose per il volume: $$C_{0} = \frac{\text{Dose}}{V_{\text{sangue}}}$$In questo tipo di modello, si osserva **una sola freccia in uscita**, che rappresenta la **velocità di eliminazione del farmaco**, descritta tramite **cinetica del primo ordine**.
##### Somministrazione a velocità costante: cinetica di ordine zero
Esiste anche la possibilità che il farmaco venga somministrato in modo **continuo**, a velocità costante. Questo è il caso, ad esempio, di un paziente collegato a una **pompa a siringa** (un dispositivo che dosa il farmaco a tempo regolare). In tal caso, la velocità di somministrazione è una **costante** indicata con: $$\text{Velocità di somministrazione} = k_{A}$$L’eliminazione continua a seguire una **cinetica del primo ordine**, ma l’ingresso è **di ordine zero**.
#### Modello a due compartimenti
Un’estensione più realistica del modello a un compartimento è il **modello a due compartimenti**. Uno dei due compartimenti rappresenta, per esempio, il **volume di plasma**, mentre l’altro può rappresentare i **tessuti periferici** come il tessuto adiposo.
- Il **compartimento centrale** riceve il farmaco in bolo.
- Il farmaco può essere **eliminato** secondo una cinetica del primo ordine, con costante $k_{10}$
- Il farmaco può inoltre **migrare** verso un secondo compartimento con una velocità proporzionale a $k_{12}$ e può **ritornare** al compartimento centrale con velocità proporzionale a $k_{21}$
Le equazioni che regolano questi trasferimenti sono: $$\text{Velocità}_{\text{andata}} = k_{12} \cdot C_{1}, \, \text{Velocità}_{\text{ritorno}} = k_{21} \cdot C_{2}$$dove $C_{1}$ è la concentrazione nel compartimento centrale e $C_{2}$ in quello periferico. 
### Analogia con i reattori ideali
Questi modelli compartimentali **sono analoghi ai reattori ideali** studiati nei fenomeni di trasporto:
- Il compartimento centrale può essere assimilato a un **reattore continuo perfettamente miscelato (CSTR)**.
- Il compartimento periferico può essere visto come un **reattore discontinuo** o un altro CSTR.
Le equazioni di progetto sono le stesse che avete già visto e si basano sul principio del bilancio di materia. Nei modelli compartimentali, però, vengono spesso fornite già in forma di **soluzioni analitiche**, ad esempio: $$C(t) = Ae^{-k_{1}t} + Be^{-k_{2}t}$$I coefficienti $A$ e $B$ dipendono dai **parametri del sistema** e dalle **proprietà del farmaco**.
#### Limita e natura fittizia dei parametri
È fondamentale ricordare che molti parametri utilizzati in farmacocinetica (come le costanti $k$ o i volumi di compartimento) **non hanno necessariamente un significato fisico reale**.
- I **coefficienti $k$** rappresentano costanti empiriche derivate da modelli approssimati.
- Il cosiddetto **volume di distribuzione** può risultare superiore al volume totale del plasma corporeo. Ad esempio: $$V_{d} = \frac{\text{Dose}}{C_{0}}$$Se il plasma ha un volume reale di circa 5 litri, è possibile calcolare volumi apparenti di distribuzione anche superiori a 80 litri. Questo non implica che esista fisicamente un compartimento di tale dimensione, ma piuttosto che **il farmaco è altamente distribuito** nei tessuti.
## Terzo tipo di reattore ideale: il reattore a pistone
Dopo aver analizzato
1. il reattore **discontinuo ideale** (batch),
2. il reattore **continuo perfettamente miscelato** (CSTR),
affrontiamo ora il **terzo tipo di reattore ideale continuo**, ovvero il **reattore a pistone** (o **plug flow reactor**, PFR)
In questo tipo di sistema:
- una portata continua di fluido $Q$ contenente una certa concentrazione iniziale di reagente $C_{\text{in}}$​ viene alimentata in modo costante,
- simultaneamente, una portata di uguale entità esce dal reattore.
### Caratteristiche geometriche e fluidodinamiche
Il reattore a pistone viene tipicamente rappresentato come **un tubo lungo e stretto**, molto diverso dal recipiente agitato usato per il CSTR. Questa geometria sottolinea un’**assenza di miscelazione lungo l’asse del tubo**, mentre la materia è **perfettamente miscelata nelle sezioni trasversali**.
In sintesi:
- **Uniformità su sezioni ortogonali** all’asse del tubo,
- **Assenza di miscelazione** lungo la direzione di scorrimento.
### Variazione monodimensionale
Poiché la miscelazione trasversale è perfetta, mentre quella longitudinale è assente, **le variazioni delle proprietà del sistema (come la concentrazione)** avvengono **solo lungo la direzione longitudinale**, che chiamiamo $z$.
Queste rende il reattore un sistema **monodimensionale**: $$C = C(z)$$Non ci sono variazioni lungo gli altri assi.
#### Regime di moto e profili di velocità
Affinché questo modello sia valido, il fluido deve trovarsi in **regime turbolento**. In un **moto laminare**, infatti, il profilo di velocità è **parabolico**: $$v(r) = v_{\text{max}}\left( 1-\left( \frac{r}{R} \right)^2 \right)$$e le specie si muoverebbero a velocità differenti a seconda della loro posizione radiale. In questo caso, non potremmo applicare il modello a pistone.
In regime **turbolento**, invece, i **vortici radiali** mescolano efficacemente il fluido nelle sezioni trasversali, portando a una **distribuzione uniforme** della concentrazione su ogni sezione.
#### Trasporto per convezione
Nel reattore a pistone, il trasporto di materia avviene **esclusivamente per convezione**. Questo significa che ogni "porzione" del fluido (pacchetto fluido) si muove con una certa velocità lungo $z$, trasportando con sé la specie chimica, senza dispersione longitudinale. 
### Scelta del volume di controllo
Per impostare l’equazione di bilancio di materia, si definisce un **volume di controllo finito** che sfrutti la **simmetria del sistema**.
- Poiché le proprietà variano solo lungo $z$, si sceglie un piccolo tratto lungo questa direzione, di lunghezza $\Delta z$
- Il volume di controllo è dunque un **cilindro sottile** compreso tra due sezioni ortogonali $$\text{Volume} = A(z) \cdot \Delta z$$Dove $A(z)$ è **area della sezione trasversale**, che può eventualmente dipendere da $z$.
### Equazione di bilancio di materia
La scrittura del bilancio di materia segue la struttura classica: $$\text{Accumulo = Ingresso - Uscita + Generazione}$$Nel caso del reattore a pistone, l'equazione differenziale per una specie $A$, in condizioni stazionarie e con velocità costante $v$, è: $$v \frac{dC_{A}}{dz} = -r_{A}$$Dove:
- $C_{A}(z)$ è la concentrazione della specie $A$ lungo l'asse $z$
- $r_{A}$ è la velocità di reazione per $A$
- $v$ è la velocità assiale del fluido (costante)
Se $r_{A}$ dipende da $C_{A}$, l'equazione deve essere integrata numericamente o analiticamente per ottenere il profilo di concentrazione lungo il reattore
Il modello del reattore a pistone rappresenta il **caso opposto** rispetto al CSTR:
- nel **CSTR**, la concentrazione è uniforme ovunque,
- nel **PFR**, la concentrazione **cambia lungo l’asse** ma resta costante su ogni sezione trasversale.
È un modello semplice ma estremamente utile per descrivere flussi reali, specialmente in **reattori tubulari industriali** o **vascolarizzazione in sistemi biologici**.
#### Componenti dell'equazione di bilancio di materia
Nel bilancio di materia per una specie chimica all’interno di un volume di controllo, compaiono i seguenti termini fondamentali:
1. **Termine di accumulo**
2. **Termine di ingresso**
3. **Termine di uscita**
4. **Termine di generazione**
Nel nostro caso, si assume che la velocità di reazione $R_{i}$ sia **positiva**, ovvero che la specie venga **generata**
#### Interpretazione dei termini
##### Accumulo
Rappresenta la variazione temporale del numero di moli nel volume di controllo. Se la concentrazione $C_{i}$ della specie è uniforme all'interno del volume, i l numero di moli si esprime come: $$N_{i} = C_{i} \cdot V$$Quindi il termine di accumulo sarà: $$\frac{d(C_{i}\cdot V)}{dt}$$Se $V$ è costante, si semplifica in: $$V\cdot \frac{dC_{i}}{dt}$$
##### Ingresso
È il prodotto tra la portata volumetrica del fluido e la concentrazione della specie all’ingresso: $$Q \cdot C_{i}(z)$$Dove $z$ rappresenta la posizione della sezione in ingresso
##### Uscita
Allo stesso modo, l'uscita è data da: $$Q \cdot C_{i}(z + \Delta z)$$Dove $\Delta z$ è la lunghezza del volume di controllo lungo l'asse longitudinale del reattore (o tubo)
##### Generazione
Se la specie è distribuita uniformemente nel volume di controllo, il termine di generazione si esprime come: $$R_{i} \cdot V$$Dove $R_{i}$ è la velocità di generazione per unità di volume. 
#### Passaggio al modello differenziale
Per ottenere un modello locale (puntuale), dividiamo entrambi i membri dell’equazione per il volume $V = A \cdot \Delta z$, dove $A$ è l’area della sezione trasversale. In questo modo otteniamo una **forma specifica** dell’equazione, utile per lo studio delle variazioni spaziali e temporali della concentrazione.
##### Differenza tra ingresso e uscita: il flusso netto
La differenza tra la portata in ingresso e in uscita può essere espressa come: $$Q \cdot [C_{i}(z) - C_{i}(z +\Delta z)]$$Dividendo per $\Delta z$ e prendendo il limite per $\Delta z \to 0$, otteniamo una **derivata parziale**: $$-Q \cdot \frac{\partial C_{i}}{\partial z}$$Il segno negativo riflette la **convenzione** secondo la quale ciò che entra è positivo, e ciò che esce è negativo.
### Forma finale dell'equazione di bilancio
L’equazione di bilancio di materia in forma differenziale, per un flusso convettivo unidimensionale, è: $$\frac{\partial C_{i}}{\partial t}+ v \frac{\partial C_{i}}{\partial z} = R_{i}$$Dove:
- $\frac{\partial C_{i}}{\partial t}$ rappresenta l'accumulo temporale
- $v \frac{\partial C_{i}}{\partial z}$ è il **flusso netto convettivo**
- $R_{i}$ è il termine di generazione (o consumo)
#### Significato della derivata spaziale
La derivata spaziale del termine di portata (flusso molare) rappresenta il **flusso netto convettivo** della specie chimica nel punto considerato. Essa deriva dal **limite del rapporto incrementale**, ovvero dalla differenza del flusso tra due sezioni molto vicine, divisa per la distanza tra esse: $$\lim_{ \Delta z \to 0 } \frac{Q\cdot[C(z) - C(z + \Delta z)]}{\Delta z} = -Q \cdot \frac{\partial C}{\partial z}$$Questo procedimento è alla base della formalizzazione differenziale delle equazioni di bilancio.
#### Connessione col trasporto per diffusione
Quando si passerà allo studio del **trasporto diffusivo**, la struttura dell’equazione sarà simile. L’unica differenza sarà la sostituzione del flusso netto convettivo con quello **diffusivo**, secondo la **Legge di Fick**.
Nel caso diffusivo, il termine spaziale sarà: $$-D \cdot \frac{\partial^2 C}{\partial z^2}$$dove $D$ è il coefficiente di diffusione
In questo contesto, la derivata ha **un significato fisico ben preciso**: rappresenta la variazione spaziale o temporale della quantità di sostanza, e fornisce il **flusso netto** in entrata e uscita da un volume infinitesimo. Utilizzare il concetto di derivata consente di modellare sistemi reali in modo continuo, coerente e rigoroso.
#### Volume elementare in un condotto: considerazioni geometriche
Nel caso di un tubo a sezione costante, il **volume elementare** può essere calcolato come: $$dV = A \cdot dz$$dove: 
- $A$ è l'area della sezione trasversale
- $dz$ è un incremento infinitesimo lungo l'asse longitudinale $z$
Questa rappresentazione si basa sull’ipotesi che **la concentrazione e la quantità di moto siano distribuite uniformemente su ogni sezione ortogonale** rispetto all’asse del tubo. Pertanto, l’unica variazione significativa si registra lungo la direzione
##### Sezione trasversale variabile
Se invece il tubo non ha sezione costante, ma **convergente o divergente**, l'area della sezione $A$ diventa una frazione della coordinate longitudinale $z$ $$A = A(z)$$Pertanto, anche il volume elementare varia lungo $z$, diventando: $$dV = A(z) \cdot dz$$Questo tipo di rappresentazione è importante nei casi in cui la geometria del sistema influisce sul trasporto di materia o sull’efficienza di reazione, come nei condotti convergenti-divergenti o nei reattori a geometria variabile.
#### Descrizione analitica della variazione di sezione
L’area della sezione trasversale può essere espressa matematicamente in funzione di $z$. Ad esempio, per un tubo a sezione circolare: $$A(z) = \pi R(z)^2$$Dove $R(z)$ rappresenta il raggio, che può variare con $z$ in base a leggi geometriche determinate da considerazioni trigonometriche (es. in funzione delll'angolo di apertura nel caso di un tubo conico).
#### Connessione con l'equazione di bilancio
L’equazione di bilancio di materia, nel caso di **sezione variabile**, mantiene la stessa forma concettuale. Tuttavia, cambia la dipendenza spaziale del flusso: $$\frac{\partial}{\partial z} (A(z) \cdot J(z))$$Dove $J(z)$ è il **flusso molare** o **portata molare per unità di area**. Questo approccio consente di descrivere con precisione il trasporto attraverso sezioni non uniformi.
#### Caso di tubo a sezione costante
Per semplicità, consideriamo ora il caso di un tubo a **sezione trasversale costante**. In questo caso: 
- $A(z) = A =$ costante
- Il volume elementare è semplicemente $A \cdot dz$
La derivata della portata molare rispetto al **volume elementare** si può quindi trasformare nella derivata rispetto a $z$, grazie alla relazione $dV = A \cdot dz$: $$\frac{d\dot{n}}{dV} = \frac{1}{A} \cdot \frac{d\dot{n}}{dz}$$
##### Stato stazionario: semplificazione del bilancio
Quando il sistema è in **condizioni stazionarie**, le proprietà non variano più nel tempo. Quindi il termine di **accumulo** scompare: $$\frac{\partial C}{\partial t} = 0$$L’equazione di bilancio di materia, in forma generale, è: $$\frac{\partial C}{\partial t} + \frac{\partial}{\partial z}(vC) = R$$Semplificandola a **regime stazionario**, otteniamo: $$\frac{d}{dz}(vC) = R$$Se $v$ è costante, la relazione si riduce a: $$v \cdot \frac{dC}{dz} = R$$Questa è la **forma stazionaria dell’equazione di bilancio per un reattore a pistone**, o in generale per sistemi in cui il trasporto avviene prevalentemente per convezione.
Pertanto, nell'equazione rimangono solo le variazioni spaziali e i termini di generazione (o consumo) dovuti alla reazione chimica. 
##### Analisi dimensionale della formula
Avendo questa formula $$v \cdot \frac{dC}{dz} = R$$Sappiamo che il prodotto $v \cdot C_{i}$ rappresenta il **flusso molare convettivo**. Questo ha come unità dimensionali $$\left[ \frac{mol}{m^2\cdot s} \right]$$Ottenute da: $$\left[ \frac{m}{s} \right] \cdot \left[ \frac{mol}{m^3} \right] = \left[ \frac{mol}{m^2\cdot s} \right]$$
##### Tempo di permanenza nel reattore
Per comprendere meglio il significato fisico dell’equazione, introduciamo il **tempo di permanenza**. Considerando un reattore tubolare con **sezione trasversale costante**, possiamo scrivere:
- **Volume** del reattore (lunghezza $Z$): $$V = A \cdot Z$$
- **Portata volumetrica**: $$Q = A \cdot v$$
Quindi, il **tempo di permanenza** $\tau$ del fluido è: $$\tau = \frac{V}{Q} = \frac{A\cdot Z}{A \cdot v} = \frac{Z}{v}$$
#### Equazione di progetto del reattore a pistone
Utilizzando il tempo di permanenza $\tau = \frac{Z}{v}$, possiamo riscrivere l’equazione differenziale di bilancio in termini del tempo di permanenza: $$\frac{dC}{d\tau} = R(C)$$Questa è **formalmente identica** all’equazione che descrive un **reattore discontinuo ideale (batch reactor)** a densità costante. L’unica differenza è che, nel reattore batch, la variabile indipendente è il **tempo reale**, mentre qui è il **tempo di permanenza** legato alla posizione spaziale lungo il tubo.
##### Equivalenza tra PFR e reattore discontinuo
La somiglianza tra le equazioni dimostra che, per un fluido a densità costante, un **PFR (Plug Flow Reactor)** si comporta esattamente come un **reattore batch**.
- Il **PFR** è chiamato anche **reattore a pistone** perché il fluido scorre in modo ordinato, senza retro-miscelazione.
- La distribuzione della concentrazione è uniforme su ogni sezione trasversale.
- Ogni "pacchetto" di fluido si comporta come se fosse in un reattore batch individuale.
### Forma finale della legge di progetto
Se vogliamo ottenere il **profilo di concentrazione** lungo il reattore, possiamo integrare la forma differenziale a stato stazionario: $$\frac{dC}{dz} = \frac{R(C)}{v}$$
oppure, in termini di tempo di permanenza: $$\frac{dC}{d\tau} = R(C)$$Questa è la **forma canonica** dell’equazione di progetto di un PFR.
### Confronto con altri reattori ideali
Se si confronta questa equazione con quella del **reattore completamente miscelato (CSTR)**, si nota che:
- Nel **CSTR**, si assume concentrazione uniforme in tutto il volume,
- Nel **PFR**, la concentrazione **varia lungo $z$**, ma è uniforme nelle sezioni trasversali.
La differenza principale è nella **distribuzione spaziale** della concentrazione, ma le equazioni assumono **struttura simile**, evidenziando l’importanza del tempo di permanenza e della cinetica.
#### Obiettivo: calcolo del volume del reattore a stato stazionario
Una delle domande fondamentali che si pone nella progettazione di un reattore continuo (come nel caso del **CSTR** o del **PFR**) è la seguente:
> _“Qual è il volume di reattore necessario per ottenere una certa differenza di concentrazione tra ingresso e uscita, dato un flusso di alimentazione specifico?”_

Per rispondere, dobbiamo partire dall’equazione di bilancio di materia e **integrarla**, poiché la forma differenziale da sola non consente di determinare il volume.
#### Forma differenziale dell'equazione
A **stato stazionario**, il bilancio di materia per la specie $i$, in termini di **portata molare** $F_{i}$, è: $$\frac{dF_{i}}{dV} = R_{i}$$Dove:
- $F_{i} = v \cdot C_{i} \cdot A$ è la portata molare
- $R_{i}$ è la velocità di reazione per unità di volume
- $V$ è il volume del reattore
#### Metodo di integrazione: separazione delle variabili
Dato che sia $F_{i}$ che $R_{i}$ **dipendono dalla concentrazione** $C_{i}$, possiamo procedere separando le variabili e integrando: $$\int_{F_{i, in}}^{F_{i, out}} \frac{dF_{i}}{R_{i}(C_{i})} = \int_{0}^V dV$$L’integrale a sinistra rappresenta il cambiamento della portata molare all’interno del reattore in funzione della velocità di reazione. L’integrale a destra è semplicemente il **volume totale** del reattore.
##### Passaggio alla concentrazione
Poiché la portata molare $F_{i}$ è il prodotto tra portata volumetrica $v$ e concentrazione $C_{i}$ $$F_{i} = v \cdot C_{i}$$possiamo sostituire nell'integrale e ottenere: $$\int_{C_{in}}^{C_{out}} v\cdot \frac{dC_{i}}{R_{i}(C_{i})} = V$$Questa è la forma integrale **classica** dell’equazione di progetto per un **reattore tubolare (PFR)** a stato stazionario, sezione costante, densità e portata costante.
#### Esercizio: reazione del primo ordine
Supponiamo ora una **reazione del primo ordine**: $$R_{A} = -k\cdot C_{A}$$In questo caso, l'equazione di progetto diventa: $$\int_{C_{A, in}}^{C_{A, out}} \frac{v\cdot dC_{A}}{-k \cdot C_{A}} = V$$che si integra facilmente: $$V = \frac{v}{k}\ln\left( \frac{C_{A, in}}{C_{A, out}} \right)$$Questa espressione fornisce direttamente il **volume necessario** per ottenere una certa riduzione di concentrazione in un PFR con reazione del primo ordine.
##### Connessione con la velocità di produzione
Il secondo membro dell’equazione differenziale, ovvero $R_{A}$, rappresenta la **velocità di consumo o produzione** della specie $A$. In presenza di reazione del primo ordine: $$R_{A} = -k \cdot C_{A}$$Dove $k$ è la costante cinetica. La **negatività** del termine indica che la specie $A$ è un **reagente**, e quindi viene consumata.
### Soluzione transitoria nel reattore discontinuo: la formula esponenziale
Quando si considera un reattore discontinuo (batch), soggetto a una **cinetica del primo ordine**, la legge di decadimento della concentrazione della specie reagente $A$ nel tempo è: $$C_{A}(t) = C_{A, 0} \cdot e^{-kt}$$Dove:
- $C_{A, 0}$ è la concentrazione iniziale
- $k$ è la costante cinetica della reazione
- $t$ è il tempo. 
Poiché il reattore tubolare ideale (**PFR**, _Plug Flow Reactor_) ha la **stessa equazione di bilancio del reattore discontinuo** a densità costante, è possibile **riutilizzare questa stessa soluzione** per il PFR, a patto di sostituire il tempo $t$ con il **tempo di permanenza** $\tau$: $$C_{A}(\tau) = C_{A, 0} \cdot e^{-kt}$$
#### Reattore CSTR vs. Reattore PFR: quale volume serve
Una domanda chiave è:
> _“A parità di condizioni (stessa cinetica, stessi valori iniziali e finali di concentrazione), quale reattore richiede un volume maggiore per raggiungere una data conversione?”_

Per rispondere, è utile riflettere **sulla velocità di reazione media** all’interno del reattore. Se la reazione è **più veloce mediamente**, allora il volume necessario sarà **più piccolo**.
##### Concentrazione media e velocità di reazione
Poiché la velocità di reazione per una cinetica del primo ordine è: $$r = -kC$$la **velocità media di reazione** dipende dalla **concentrazione media** della specie reagente. Quindi:
- **Nel CSTR**, la concentrazione è costante e pari al valore di uscita $C_{A,\text{out}}$, che è **basso**.
- **Nel PFR**, la concentrazione **decresce gradualmente** lungo il reattore, partendo da $C_{A,\text{in}}$​ fino a $C_{A,\text{out}}$​. La concentrazione media è **più alta**.
> Il PFR ha mediamente una velocità di reazione **più alta** ⇒ **richiede meno volume** per la stessa conversione rispetto al CSTR.
#### Approccio fisico alla progettazione
Questa riflessione evidenzia un punto cruciale:
> La **fisica del processo** guida la matematica.

Il comportamento della concentrazione nei due reattori è qualitativamente differente:
- **Nel CSTR**, la concentrazione cambia istantaneamente da $C_{A,\text{in}}$,in​ a $C_{A,\text{out}}$​, senza transizione intermedia.
- **Nel PFR**, la variazione è **graduale** e descritta da un’esponenziale.
Per questo motivo, anche se l’equazione di progetto ha una forma analoga, il **comportamento reale del sistema cambia** radicalmente.
Le equazioni di progetto che si incontrano nei diversi reattori (batch, CSTR, PFR) hanno **strutture simili** ma richiedono approcci diversi per essere applicate. Per esempio:
- **Nel PFR**, si risolve un'equazione differenziale lungo la lunghezza del reattore.
- **Nel CSTR**, si risolve un’equazione algebrica a stato stazionario.
Per facilitare lo studio, nelle diapositive che saranno fornite, sono presenti **tabelle comparative** tra le equazioni di progetto dei vari reattori.