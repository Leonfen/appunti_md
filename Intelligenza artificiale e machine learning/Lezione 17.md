# Logica proposizionale e inferenza logica
Nella lezione precedente, è stato introdotto il concetto di logica proposizionale come strumento per modellare il processo di deduzione logica. Si è partiti da una **base di conoscenza**, che contiene fatti noti, e si sono definite delle **regole di inferenza**, che permettono di dedurre nuova conoscenza a partire dai fatti esistenti.
Oggi si analizzerà come questo processo di deduzione possa essere implementato su un calcolatore, illustrando quindi il meccanismo dell’**inferenza logica computazionale**.
## Simboli e connettivi logici
Nella scorsa lezione si sono introdotti i simboli fondamentali della logica proposizionale, in particolare i **connettivi logici**. Si è discusso del concetto di **insieme di connettivi completi**, ossia un insieme minimo di operatori logici attraverso i quali si può esprimere qualsiasi proposizione logica.
Per esempio, si è visto che qualsiasi proposizione può essere espressa utilizzando solo l'operatore **AND (∧)** e la **negazione (¬)**, oppure con un unico connettivo, come l’**NAND**. Inoltre, si è parlato delle **forme normali**, ovvero modi standardizzati di rappresentare formule logiche. Queste forme, pur utilizzando più simboli, permettono una scrittura più compatta e possiedono proprietà computazionali utili.
## Inferenza logica e deduzione di nuove informazioni
![[Pasted image 20250404161655.png]]
Dal punto di vista operativo, oggi si analizzerà come utilizzare le regole logiche per ottenere nuova conoscenza partendo dai fatti già noti nella base di conoscenza. Questo processo prende il nome di **inferenza logica**.
L’idea di base è simile al metodo usato in matematica: tutta la matematica moderna è costruita a partire da pochi **assiomi**, dai quali si deducono nuovi teoremi e fatti matematici. Allo stesso modo, nella logica proposizionale, si parte da fatti noti e regole di inferenza per generare nuova conoscenza.
Uno dei principi fondamentali utilizzati per l’inferenza logica è il **modus ponens**, una regola che afferma quanto segue: $$\text{Se } A \rightarrow B \text{ e } A \text{ è vero, allora anche } B \text{ è vero}$$In termini pratici, se nella base di conoscenza esiste una regola della forma $A \rightarrow B$  e sappiamo che il fatto $A$ è vero, allora possiamo dedurre che anche $B$ è vero.
#### Esempio pratico di inferenza logica
Per comprendere meglio l’applicazione del **modus ponens**, consideriamo un esempio concreto. Supponiamo di avere le seguenti proposizioni:
- **S**: "C'è il sole"
- **M**: "Vado al mare"
- **B**: "Faccio il bagno"
Se nella base di conoscenza sono presenti le seguenti regole:
1. $S \rightarrow M$ (Se c'è il sole, allora vado al mare)
2. $M \rightarrow B$ (Se vado al mare, allora faccio il bagno)
E sappiamo che **S è vero** (cioè, c’è il sole), possiamo dedurre i seguenti fatti:
3. Da $S \rightarrow M$ e $S$ vero, segue che **M è vero** (vado al mare)
4. Da $M \rightarrow B$ e $M$ vero, segue che **B è vero** (faccio il bagno)
Questa catena di deduzioni illustra chiaramente come il sistema di inferenza logica possa essere utilizzato per derivare nuova conoscenza in modo strutturato e sistematico.
### Deduzione logica
![[Pasted image 20250404162546.png]]
Uno dei concetti fondamentali della logica è il processo di deduzione, ossia il modo in cui possiamo derivare nuove conoscenze a partire da regole già note. Supponiamo di avere una base di conoscenza composta dalle seguenti regole:
- Se c'è il sole, allora vado al mare.
- Se vado al mare, allora faccio il bagno.
Inoltre, sappiamo che oggi il sole splende, quindi possiamo affermare che la proposizione $S$ (c'è il sole) è vera. A partire da questa informazione, possiamo applicare la prima regola: $$S \Rightarrow M$$Poiché $S$ è vera, possiamo dedurre che anche $M$ ("vado a mare") è vero. Questo rappresenta un nuovo fatto nella nostra base di conoscenza. 
Ora utilizziamo la seconda regola: $$M \Rightarrow B$$e sapendo che $M$ è vero, possiamo dedurre che $B$ ("faccio il bagno") è anch'esso vero. 
Questo processo si basa sul principio del modus ponens, una regola fondamentale della logica deduttiva che afferma che se $A \Rightarrow B$ e $A$ è vero, allora $B$ deve essere vero.
### Applicazione della deduzione ai modelli di Machine learning
Il ragionamento logico sopra descritto può essere applicato anche al campo del _Machine Learning_, dove la conoscenza viene appresa attraverso modelli in grado di inferire relazioni tra dati. Ad esempio, immaginiamo il caso di un sistema che predice la soddisfazione degli studenti in base alla difficoltà degli esami e ai voti ottenuti:
- Se la difficoltà dell’esame diminuisce, i voti aumentano.
- Se i voti aumentano, lo studente è contento.
Utilizzando lo stesso principio del _modus ponens_, se sappiamo che la difficoltà di un esame è diminuita, possiamo inferire che i voti aumenteranno e, di conseguenza, che lo studente sarà soddisfatto.
Nei modelli di _Machine Learning_, questa logica può essere rappresentata attraverso le reti neurali, i sistemi esperti o i modelli probabilistici, che utilizzano una combinazione di regole e dati per effettuare inferenze e predizioni.
#### Generalizzazione e logica del primo ordine
Il problema con il metodo deduttivo sopra esposto è che richiede di definire esplicitamente ogni regola per ogni combinazione possibile di esami e studenti. Se dovessimo modellare tutti gli esami di un corso di laurea e tutti gli studenti, dovremmo scrivere centinaia di regole distinte.
Per risolvere questo problema, si introduce la **logica del primo ordine**, che permette di utilizzare variabili per generalizzare le regole. Ad esempio, invece di scrivere regole specifiche per ogni esame e studente, possiamo scrivere una regola più astratta: $$\forall x, \forall y, (D(x)\Rightarrow V(y))\lor(V(y)\Rightarrow C(y))$$Dove:
- $x$ rappresenta un esame
- $y$ rappresenta uno studente
- $D(x)$ indica che la difficoltà dell'esame $x$ è bassa
- $V(y)$ indica che lo studente $y$ ottiene voti alti
- $C(y)$ indica che lo studente $y$ è contento
Questa formulazione ci permette di evitare la necessità di scrivere una regola per ogni caso specifico, rendendo il modello più scalabile e applicabile a situazioni più generali.
#### Assiomi e costruzione della conoscenza
La costruzione della conoscenza in _Machine Learning_ segue un approccio simile a quello della matematica moderna, che si basa su un insieme limitato di assiomi fondamentali dai quali si derivano tutte le altre proprietà e teoremi.
Ad esempio, la teoria degli insiemi, che costituisce la base della matematica, è costruita su pochi assiomi semplici come:
- Esistenza dell'insieme vuoto.
- Possibilità di costruire unione di insiemi.
Da questi pochi principi, si sviluppa tutta la teoria dei numeri e delle strutture matematiche, proprio come in _Machine Learning_ i modelli partono da assunzioni di base e apprendono regole sempre più complesse attraverso i dati.
### Teorema di incompletezza di Gödel e la logica nel machine learning
#### Teorema di incompetenza
Il teorema di incompletezza di Gödel è un principio fondamentale della logica matematica, il quale afferma che in un sistema logico sufficientemente complesso da descrivere i numeri naturali esistono proposizioni che non possono essere né dimostrate né confutate. Questo significa che, all'interno di tali sistemi, vi saranno sempre affermazioni la cui verità o falsità non può essere stabilita attraverso le regole del sistema stesso.
Tuttavia, nei modelli logici utilizzati in Machine Learning, questo problema non si presenta direttamente, poiché si tratta di sistemi più semplici, che non necessitano di incorporare l'intera aritmetica dei numeri naturali. Di conseguenza, non ci si dovrà preoccupare di tali limiti nell'ambito delle inferenze automatiche.
#### Inferenza e modus ponens nel machine learning
Uno degli strumenti principali per la generazione automatica di nuova conoscenza in sistemi di apprendimento automatico è il _modus ponens_, un principio basilare della logica proposizionale. Il _modus ponens_ afferma che:
Se abbiamo una proposizione della forma: $$P \rightarrow Q$$e sappiamo che $P$ è vera, allora possiamo dedurre logicamente che anche $Q$ è vera. 
Questo metodo di inferenza viene ampiamente utilizzato nei sistemi di Machine Learning per derivare nuove informazioni a partire da conoscenze esistenti.
Esistono, tuttavia, altri metodi di inferenza oltre al _modus ponens_, tra cui la dimostrazione per assurdo, utilizzata frequentemente in matematica. Questo metodo si basa sull'idea che, se la negazione di una proposizione porta a una contraddizione, allora la proposizione originale deve essere vera.
#### Applicazione del Modus Ponens nei sistemi di intelligenza artificiale
Nel contesto del Machine Learning e dei sistemi di intelligenza artificiale basati su regole, l'inferenza tramite _modus ponens_ è essenziale. Consideriamo un esempio concreto:
Abbiamo un sistema di conoscenza che contiene la regola: $$S \rightarrow M$$Dove:
- $S$ indica "c'è il sole"
- $M$ indica "vado al mare"
Sapendo che oggi c'è il sole ($S$ vero), possiamo applicare il _modus ponens_ e dedurre che andremo al mare ($M$ è vero).
Successivamente, possiamo utilizzare una seconda regola: $$M \rightarrow B$$Dove $B$ rappresenta il fatto che "faccio il bagno". Dal momento che abbiamo appena dimostrato che $M$ è vero, possiamo concludere che anche $B$ è vero. In questo modo, abbiamo ampliato la base di conoscenza del nostro sistema attraverso le inferenze logiche. 
#### Esempio applicativo nel riconoscimento di pattern
Un’applicazione pratica di questo tipo di inferenza può essere trovata nei sistemi di riconoscimento di pattern. Supponiamo di avere un classificatore che identifica oggetti nelle immagini in base a regole logiche:
1. Se un'immagine contiene bordi curvi e simmetria, allora potrebbe contenere un volto.
2. Se un'immagine contiene un volto e occhi aperti, allora potrebbe rappresentare una persona sveglia.
Seguendo questo schema, se un modello di Machine Learning rileva la presenza di bordi curvi e simmetria, può dedurre la probabilità di un volto. Se poi verifica che gli occhi sono aperti, può inferire che la persona sia sveglia.
#### Regole e inferenza nei sistemi complessi
Un problema che emerge nei sistemi basati su regole è la necessità di scrivere un numero molto elevato di regole per coprire tutti i casi possibili. Ad esempio, se volessimo rappresentare logicamente il comportamento degli studenti di un corso universitario, dovremmo definire molte regole individuali per ogni esame e ogni studente.
Per evitare questa complessità, nei modelli avanzati di Machine Learning si utilizza la **logica del primo ordine**, che introduce le variabili logiche. Invece di definire regole specifiche per ogni esame e ogni studente, possiamo generalizzare utilizzando simboli variabili, consentendo inferenze più efficienti e meno ridondanti.
#### Base matematica del machine learning
Il Machine Learning si basa su strutture matematiche solide, costruite a partire da pochi assiomi fondamentali. La matematica moderna, infatti, è fondata sulla **teoria degli insiemi**, che definisce concetti basilari come l'esistenza dell'insieme vuoto e l'unione tra insiemi.
A partire da questi principi fondamentali, è possibile sviluppare numeri naturali, interi, razionali, reali e tutti i concetti avanzati di analisi matematica, algebra e geometria utilizzati nei modelli di Machine Learning. Questi modelli sfruttano tali strumenti per costruire algoritmi di apprendimento automatico, in cui i dati vengono trattati secondo principi formali ben definiti.
### Introduzione alla catena di deduzione
![[Pasted image 20250404165643.png]]
In questo esempio analizziamo una catena di deduzioni più articolata rispetto a quelle precedenti. Tutte le deduzioni sono ottenute applicando il **modus ponens**, sfruttando le regole della base di conoscenza che abbiamo introdotto nelle lezioni precedenti. Alcune di queste regole sono già state citate, mentre altre saranno introdotte nel corso di questa spiegazione.
L’insieme di regole logiche che utilizziamo in questo contesto potrebbe essere espresso in **logica del primo ordine**, che vedremo più approfonditamente nelle lezioni successive. Tuttavia, poiché stiamo lavorando con la logica proposizionale, il numero di regole necessarie diventa elevato, rendendo la loro scrittura manuale più complessa, anche se teoricamente fattibile.
L'obiettivo è utilizzare queste regole per dedurre nuove conoscenze. Ad esempio, vogliamo inferire che nella posizione in alto a destra possiamo scrivere $Q(1, 4)$. Ora vedremo come farlo attraverso l'applicazione sistematica delle regole logiche
#### Struttura delle regole nella base di conoscenza
Prima di introdurre il primo algoritmo, è necessario definire la struttura delle regole che utilizzeremo. Queste regole non saranno generiche, ma seguiranno una **forma specifica**, ovvero: $$A_{1} \land A_{2} \land \dots \land A_{n} \rightarrow B_{1} \lor B_{2} \lor \dots \lor B_{k}$$Questa formulazione implica che le premesse della regola siano costituite da una serie di proposizioni unite da **operatori AND ($\land$)**, mentre le conclusioni siano costituite da proposizioni unite da **operatori OR ($\lor$)**.
Per garantire coerenza nel ragionamento logico, imponiamo le seguenti restrizioni:
- Non ammettiamo regole con negazioni nelle premesse, ovvero non accettiamo forme come $\lnot A \rightarrow B$
- Non ammettiamo regole con negazioni nelle conclusioni, come $A \rightarrow \lnot B$
#### Equivalenze logiche e conversione delle regole 
![[Pasted image 20250404165918.png]]
Una delle trasformazioni fondamentali per scrivere le regole in forma standard sfrutta l'equivalenza: $A \rightarrow B \equiv \lnot A \lor B$ Utilizzando questa equivalenza, possiamo trasformare una regola scritta nella forma: $$A_{1} \land A_{2} \land \dots \land A_{n} \rightarrow B_{1} \lor B_{2} \lor \dots \lor B_{k}$$nella sua forma equivalente: $$\lnot A_{1} \lor \lnot A_{2} \lor \dots \lor \lnot A_{n} \rightarrow B_{1} \lor B_{2} \lor \dots \lor B_{k}$$Questa trasformazione si basa sull'applicazione della **legge di De Morgan**, che consente di distribuire le negazioni in una espressione logica.
#### Applicazione del Modus Ponens del Machine learning
Il **modus ponens** è una delle tecniche principali utilizzate per inferire nuova conoscenza. La regola afferma che se una proposizione $P$ è vera e sappiamo che $P \rightarrow Q$, allora possiamo dedurre che anche $Q$ è vera: $$(P \rightarrow Q) \land P \Rightarrow Q$$In termini pratici, nel contesto del machine learning e dei sistemi basati sulla logica, questo metodo è alla base di molti algoritmi di inferenza automatizzata. Le reti neurali logiche, i sistemi esperti e gli algoritmi di deduzione simbolica spesso fanno uso di questa regola per costruire nuove conoscenze a partire da una base di dati iniziale.

#### Esempio di inferenza su una base di conoscenza
Consideriamo un sistema di regole logiche applicato a una base di conoscenza. Supponiamo di avere le seguenti informazioni: 
1. $T(4, 4)$ è vero $\rightarrow$ significa che nella posizione $(4, 4)$ c'è un numero. 
2. $U(1, 1)$ è vero $\rightarrow$ C'è un elemento alla posizione ($1, 1$)
3. Regola: se $T(4, 4)$ è vero, allora $\lnot T(1, 4)$ deve essere vero $\rightarrow$ Non possiamo avere un numero anche nella posizione $(1, 4)$
Applicando il modus ponens: $$T(4, 4) \Rightarrow \lnot T(1, 4)$$Dato che $T(4, 4)$ è confermato come vero, possiamo dedurre che $T(1, 4)$ è falso. 
Similmente, possiamo applicare questo ragionamento a più regole, costruendo una catena di deduzioni che ci porta a inferire che: $$Q(1, 4) \text{ è vero}$$Questo significa che possiamo scrivere $Q(1, 4)$ nella nostra soluzione.
### Deduzioni logiche nel machine learning: struttura e regole
Nel contesto del machine learning e della logica formale, l'inferenza basata su regole rappresenta un elemento chiave per la costruzione di sistemi intelligenti. Questo approccio consente di derivare nuove informazioni a partire da una base di conoscenza esistente, attraverso un insieme strutturato di regole. In questa trattazione analizziamo la struttura delle regole utilizzate e il modo in cui vengono impiegate per effettuare deduzioni logiche.
#### Motivazione delle restrizioni sulle regole
![[Pasted image 20250404170256.png]]
Non tutte le regole sono ammesse nella nostra base di conoscenza. Per semplificare il processo di inferenza, si evitano regole che contengano:
- **Operatori OR nella premessa**: ad esempio, una regola della forma $A_{1} \lor A_{2} \rightarrow B$ non è ammessa, poiché equivale a scrivere due regole separate: $$A_{1} \rightarrow B$$$$A_{2} \rightarrow B$$Anche in questo caso, la riscrittura semplifica la struttura delle regole
#### Regole con premesse o conclusioni vuote
È possibile che una regola abbia una premessa o una conclusione vuota. Questi due casi particolari rappresentano concetti importanti:
- **Regola senza premessa**: $$\rightarrow B$$Questo implica semplicemente che $B$ è **un fatto vero** nella base di conoscenza.
- **Regola senza conclusione**: $$A \rightarrow$$Questo equivale a dire che $A$ **è falso**. Riscritta nella forma normale disgiuntiva, diventa: $$\lnot A$$Ovvero, abbiamo una negazione esplicita di $A$
Questi concetti sono fondamentali nella gestione della conoscenza e nella risoluzione delle contraddizioni all'interno di un sistema logico.
#### Esempio di deduzione logica
Questi concetti sono fondamentali nella gestione della conoscenza e nella risoluzione delle contraddizioni all'interno di un sistema logico. 
1. $C \rightarrow B$
2. $C$ è un fatto noto
3. $\lnot A$ è un fattore noto
Utilizzando il primo fatto, possiamo dedurre che $B$ è vero. 
Se successivamente incontriamo un'informazione che afferma $A$ essere vero, entreremmo in una contraddizione, perché sappiamo già che $\neg A$ è vero. Questo evidenzia l'importanza di una gestione attenta delle regole e della verifica della coerenza delle deduzioni.
#### Definizione della base di conoscenza e delle regole
In un sistema di **apprendimento automatico basato su regole**, possiamo rappresentare la conoscenza utilizzando una serie di **fatti e regole logiche**. Supponiamo di avere una base di conoscenza definita dalle seguenti due regole:
- $A$ implica il nulla (ovvero non ha conseguenze esplicite).
- Il nulla implica $C$ (ovvero, $C$ è sempre vero).
In questa base di conoscenza:
- **$C$ è un fatto positivo**, il che significa che è vero.
- **$A$ è un fatto negativo**, quindi sappiamo che è falso.
Ora, esploriamo quali deduzioni possiamo trarre utilizzando il **modus ponens**, una regola logica fondamentale nel **reasoning automatico**.
##### Applicazione del Modus Ponens
Il **modus ponens** afferma che se una premessa $P$ è vera sappiamo che $P \Rightarrow Q$ allora possiamo concludere che $Q$ è vero. 
Applichiamolo ai nostri dati: 
1. Poiché $C$ è vero, e sappiamo che $C \Rightarrow B$, possiamo concludere che anche $B$ è vero
2. A questo punto, avendo stabilito che $B$ è vero, possiamo dedurre ulteriormente che $A$ è vero
A questo punto, la nostra **base di conoscenza** contiene i seguenti fatti: 
- $C$, che era già presente
- $B$, dedotto nella prima inferenza
- $A$, dedotto nella seconda inferenza.
Tuttavia, **qui emerge una contraddizione**: in partenza, sapevamo che $A$ era falso, ma adesso abbiamo dedotto che è vero
#### Problema dell'inconsistenza della base di conoscenza
Questa contraddizione indica che la nostra **base di conoscenza è inconsistente**, ovvero contiene informazioni contraddittorie. Abbiamo applicato correttamente le regole di inferenza, ma siamo giunti a un risultato incoerente.
Un'analogia utile per comprendere questo problema è **il Sudoku**:
- Supponiamo di avere una griglia in cui abbiamo già inserito alcuni numeri iniziali.
- Se seguiamo le regole del Sudoku, ci accorgiamo che a un certo punto non possiamo più collocare un numero in una casella senza violare le regole.
- Questo significa che la configurazione iniziale del Sudoku conteneva un errore o una contraddizione intrinseca.
Analogamente, nel **machine learning**, un modello basato su regole può contenere contraddizioni se la **base di conoscenza** è mal definita.
#### Eliminazione delle contraddizioni tramite restrizioni
Per evitare il verificarsi di contraddizioni nei sistemi di ragionamento automatico, è necessario **imporre ulteriori restrizioni alle regole**.
##### Vincoli sulle conclusioni delle regole
Un primo passo consiste nel modificare la struttura delle regole:
- Tutte le conclusioni devono essere **fatti positivi**.
- Le conclusioni **non devono contenere negazioni**.
Per esempio, una regola come: $$Q_{44} \Rightarrow \lnot Q_{14}$$non è ammessa, perchè porta a conclusioni negative.
##### Eliminazione dei fatti negativi
Inoltre, un altro vincolo importante riguarda la gestione dei **fatti negativi** (ovvero affermazioni del tipo "questo elemento non è vero"). Poiché i fatti negativi possono portare a **inconsistenze logiche**, si decide di eliminarli dalla rappresentazione della base di conoscenza.
#### Riformulazione della notazione per maggiore chiarezza
Infine, per rendere il sistema più chiaro e meno suscettibile ad ambiguità, possiamo semplificare la notazione. In particolare:
- Le **premesse** sono sempre combinate con l’operatore **AND**.
- Le **conclusioni** sono sempre combinate con l’operatore **OR**.
Di conseguenza, possiamo evitare di scrivere esplicitamente questi operatori e rappresentare le relazioni in forma più compatta.
Se prima scrivevamo una regola come: $$A \land B \Rightarrow C$$Possiamo invece rappresentarla come: $$\{A, B \} \Rightarrow C$$dove l'uso delle parentesi graffe indica automaticamente che gli elementi nella premessa sono combinati con **AND**.
#### Rappresentazione delle regole
Nel nostro sistema, vogliamo esprimere le regole in una notazione più compatta e coerente. In particolare, invece di scrivere esplicitamente l'operatore logico "AND" tra le condizioni, utilizzeremo una virgola, sapendo che nel nostro contesto essa rappresenta una congiunzione.
Allo stesso modo, nel caso dell'operatore "OR", utilizzeremo una virgola nella parte destra delle regole, sapendo che in quella posizione essa denota una disgiunzione. Tuttavia, per semplificare ulteriormente le regole, restringiamo la loro espressività:
- Nella parte destra della regola (le conclusioni) deve esserci esattamente **un solo termine**.
- Non possono esserci **più di un termine** nella conclusione.
- Non possono esserci **zero termini** nella conclusione, perché ciò equivarrebbe a dire che il risultato dell'implicazione è "falso", il che porterebbe a una contraddizione.
Pertanto, tutte le regole che utilizziamo avranno la forma: $$A_{1}, A_{2} \dots, A_{n} \Rightarrow B$$Dove $A_{1}, A_{2}, \dots, A_{n}$ sono le premesse e $B$ è l'unica conseguenza possibile.
#### Regole vietate
A causa delle restrizioni che abbiamo imposto, ci sono alcune strutture che non possiamo accettare nel nostro sistema. Ad esempio:
1. **Regole con più conclusioni** $$A \Rightarrow B_{1}, B_{2}$$Questa forma non è ammessa perché nella conclusione ci sono più termini
2. **Regole con conclusione vuota** $$A \Rightarrow ∅$$Questa regola implicherebbe che la premessa porta a una contraddizione, che non vogliamo.
#### Problema della disgiunzione
Per capire meglio perché vogliamo evitare più conclusioni nella parte destra delle regole, immaginiamo un caso concreto.
Supponiamo di avere la regola: $$A \Rightarrow B_{1} \lor B_{2}$$e che sappiamo che $A$ è vero. Applicando il **Modus Ponens**, deduciamo che $B_{1} \lor B_{2}$ è vero. 
Ora, consideriamo un'altra regola: $$B_{1} \Rightarrow C$$Ci troviamo in una situazione ambigua, perché la proposizione $B_{1} \lor B_{2}$ può essere vera in tre casi distinti: 
1. $B_{1}$ è vero e $B_{2}$ è falso
2. $B_{1}$ è falso e $B_{2}$ è vero
3. Entrambi $B_{1}$ e $B_{2}$ sono veri contemporaneamente
Nei primi e terzi casi possiamo dedurre $C$, mentre nel secondo caso no. Il problema è che, avendo solo l'informazione che $B_{1} \lor B_{2}$ è vero, non possiamo sapere in quale scenario ci troviamo.
Questa incertezza crea problemi negli algoritmi che vedremo, poiché non riusciamo a trarre conclusioni certe. Per questo motivo, restringiamo ulteriormente la nostra espressività e ci assicuriamo che ogni regola abbia sempre **una singola proposizione nella conclusione**.
## Algoritmo di Forward Chaining nel machine learning
### Conclusioni e regole logiche
Nel contesto del machine learning e della logica computazionale, una conclusione è sempre una singola proposizione. Questa unicità è fondamentale per evitare ambiguità e garantire che il sistema possa derivare conoscenze in modo deterministico.
Nel processo di inferenza, è importante evitare la generazione di più conclusioni diverse per lo stesso scenario, poiché ciò introdurrebbe complessità e incertezza nel modello. Per questo motivo, ci concentriamo su formule che non generano scenari multipli e manteniamo una struttura rigorosa nelle regole di inferenza.
### Algoritmo di Forward Chaining
![[Pasted image 20250404172605.png]]
L'algoritmo che analizzeremo è chiamato _Forward Chaining_ (Catena in Avanti). In realtà, abbiamo già applicato questo metodo nell'esempio precedente, in cui partivamo da una serie di fatti iniziali e utilizzavamo delle regole logiche per dedurre nuove informazioni, iterativamente, fino a ottenere tutte le conclusioni possibili.
Il funzionamento dell'algoritmo segue questi passi:
1. **Partenza dai fatti iniziali:** La base di conoscenza contiene una serie di proposizioni iniziali note.
2. **Applicazione delle regole:** A ogni iterazione, l'algoritmo esamina la base di conoscenza e verifica quali regole possono essere applicate. Una regola è applicabile se le sue premesse sono soddisfatte dai fatti già presenti.
3. **Deduzione di nuove informazioni:** Se una regola è applicabile, la sua conclusione viene aggiunta alla base di conoscenza.
4. **Ripetizione del processo:** Il ciclo continua finché non si possono più ottenere nuove deduzioni.
In ogni iterazione, quindi, il sistema confronta i fatti noti con le regole disponibili, verificando quali possono essere applicate attraverso il principio del _modus ponens_ (se _A → B_ e _A_ è vero, allora anche _B_ è vero).
#### Esempio di applicazione
Consideriamo un esempio per chiarire il funzionamento del Forward Chaining. Supponiamo di avere le seguenti regole:
- Se c'è il sole, allora vado al mare.
- Se vado al mare, allora faccio il bagno.
E supponiamo di sapere inizialmente che _c'è il sole_.
L'algoritmo seguirà questi passi:
1. Dato che "c'è il sole" è un fatto noto e la prima regola afferma che "_se c'è il sole, allora vado al mare_", possiamo dedurre "_vado al mare_".
2. Ora che "_vado al mare_" è noto, possiamo applicare la seconda regola "_se vado al mare, allora faccio il bagno_" e dedurre "_faccio il bagno_".
3. Non ci sono più regole applicabili, quindi il processo termina.
In questo caso, il sistema ha impiegato due iterazioni per raggiungere la conclusione finale.
#### Proprietà dell'algoritmo: monotonicità
Un'importante proprietà dell'algoritmo di Forward Chaining è la **monotonicità**: i fatti nella base di conoscenza possono solo aumentare nel tempo, mai diminuire. Questo implica che, a ogni iterazione, l'insieme dei fatti noti si espande e rimane invariato nelle iterazioni successive.
Formalmente, se definiamo: 
- $F_{0}$ come l'insieme iniziale dei fatti
- $F_{1}, F_{2}, \dots, F_{i}$, gli insiemi di fatti ottenuti a ogni iterazione
Allora vale sempre la relazione $$F_{0} \subseteq F_{1} \subseteq F_{2} \subseteq \dots \subseteq F_{n}$$a un certo punto, si raggiungere un'iterazione $n$ in cui: $$F_{n + 1} = F_{n}$$ossia, non vengono più aggiunti nuovi fatti e l'algoritmo si arresta
##### Convergenza dell'algoritmo
Un aspetto importante da considerare è: l'algoritmo termina sempre?  
Sì, perché il numero di fatti è finito e le regole non possono generare cicli infiniti. Quando non ci sono più regole applicabili, il processo si stabilizza.
Se in una iterazione $i$ una regola era applicabile, allora continuerà a esserlo anche nelle iterazioni successive. Tuttavia, poiché il sistema aggiunge fatti ma non li rimuove, a un certo punto non ci saranno più nuove deduzioni possibili, garantendo la convergenza dell'algoritmo.
### Algoritmo di deduzione nella base di conoscenza
L'algoritmo di deduzione è un processo iterativo che consente di espandere una base di conoscenza applicando regole logiche ai fatti già noti. Questo metodo è fondamentale in sistemi di inferenza, motori di ricerca semantici e in vari ambiti del machine learning simbolico. L'idea principale è applicare ripetutamente le regole disponibili finché non si raggiunge una stabilizzazione, ovvero finché non è più possibile dedurre nuovi fatti.
#### Monotonicità della base di conoscenza
Un aspetto chiave dell'algoritmo è la sua **monotonicità**: i fatti dedotti non vengono mai rimossi dalla base di conoscenza, ma solo aggiunti. Questo significa che l'insieme dei fatti cresce ad ogni iterazione, ma essendo le regole un numero finito, il processo terminerà inevitabilmente una volta esaurite tutte le deduzioni possibili.
Matematicamente, possiamo definire la crescita della base di conoscenza nel tempo attraverso una serie di insiemi $F_{0}, F_{1}, F_{2}, \dots$ tali che: $$F_{0} \subseteq F_{1} \subseteq F_{2} \subseteq \dots \subseteq F_{n}$$A un certo punto, raggiungeremo un'iterazione $n$ per cui: $$F_{n} = F_{n + 1}$$Questo significa che l'algoritmo ha raggiunto la convergenza e non ci sono più nuovi fatti da dedurre.
#### Esecuzione dell'algoritmo
![[Pasted image 20250404173953.png]]
L'algoritmo segue una struttura iterativa semplice:
1. **Inizializzazione**: si parte con un insieme iniziale di fatti $F_0$​.
2. **Applicazione delle Regole**: ad ogni iterazione, si controllano tutte le regole disponibili e si verificano quelle le cui premesse sono soddisfatte dai fatti noti.
3. **Aggiornamento della Base di Conoscenza**: se una regola è applicabile, il suo risultato viene aggiunto alla base di conoscenza.
4. **Iterazione**: il processo continua finché non emergono più nuovi fatti.
##### Esempio di applicazione
![[Pasted image 20250404174633.png]]
Consideriamo un insieme di fatti iniziali e un insieme di regole logiche:
- **Fatti iniziali**:  $$F_{0} = \{ A, B \}$$
- **Regole disponibili**: 
	- $A \land B \rightarrow C$
	- $C \rightarrow D$
	- $B \rightarrow E$
	- $E \land D \rightarrow F$
Vediamo passo dopo passo come evolve la base di conoscenza
1. **Iterazione 1**: 
	1. $A \land B$ è vero, quindi si deduce $C$
	2. $B$ è vero, quindi si deduce $E$
	   Nuova base di conoscenza: $$F_{1} = \{ A, B, C, E \}$$
2. **Iterazione 2**: 
	1. $C$ è ora vero, quindi si deduce $D$
	   Nuova base di conoscenza: $$F_{2} = \{ A, B, C, D, E \}$$
3. **Iterazione 3**: 
	1. $E$ e $D$ sono entrambi veri, quindi si deduce $F$
	   Nuova base di conoscenza: $$F_{3} = \{ A, B, C, D, E, F \}$$
4. **Iterazione 4**:
	2. Nessuna regola può più essere applicata, quindi $F_{3} = F_{4}$ e il processo termina
### Deduzione della conoscenza in machine learning
Nel contesto del machine learning, è possibile affrontare il problema della deduzione della conoscenza seguendo due approcci principali: il metodo basato sulla generazione completa della conoscenza e il metodo basato sulla verifica di singoli fatti. Quest'ultimo approccio risulta spesso più efficiente, poiché evita di generare l'intera base di conoscenza prima di rispondere a una domanda specifica.
#### Approccio tradizionale: generazione completa della conoscenza
Un metodo classico per estrarre informazioni da una base di conoscenza consiste nel dedurre tutti i fatti possibili partendo dai dati iniziali. Questo approccio, sebbene corretto, può risultare inefficiente in contesti in cui è sufficiente verificare la veridicità di un singolo fatto.
Ad esempio, se vogliamo determinare se un certo fatto $F$ appartiene alla base di conoscenza, non è necessario costruire l'intera rete di deduzioni. Invece, possiamo adottare un approccio più mirato, che analizzi direttamente se $F$ sia derivabile tramite le regole a disposizione.
#### Metodo della deduzione inversa
Un'alternativa più efficiente alla generazione completa della conoscenza è il metodo della deduzione inversa. Questo approccio parte da una domanda specifica e cerca di costruire un percorso logico che colleghi il fatto da verificare ai dati iniziali della base di conoscenza.
##### Principio fondamentale
Un fatto $F$ è deducibile se e solo se esiste almeno una regola nella base di conoscenza che lo ha come conclusione. In altre parole, se vogliamo verificare la veridicità di un fatto $Q$, dobbiamo cercare una regola della forma: $$P_{1}, P_{2}, \dots, P_{n} \rightarrow Q$$
Se una tale regola esiste, allora $Q$ è deducibile solo se tutti i fatti $P_{1}, P_{2}, \dots, P_{n}$ sono già presenti nella base di conoscenza o sono essi stessi deducibili attraverso altre regole
##### Esempio di applicazione
Consideriamo una base di conoscenza con le seguenti regole:
- $P \rightarrow Q$
- $L, F \rightarrow P$
Se vogliamo determinare se $Q$ è deducibile, osserviamo che esso compare nella regola 1. Tuttavia, affinché $Q$ sia vero, deve essere vero anche $P$. A sua volta, $P$ è deducibile solo se $L$ e $F$ sono veri, secondo la regola 2. 
Quindi, per verificare $Q$, dobbiamo controllare la validità di $P$, e per verificare $P$, dobbiamo assicurarci che $L$ e $F$ siano presenti nella base di conoscenza.
#### Formalizzazione dell'algoritmo
L'algoritmo per la deduzione inversa differisce dall'approccio tradizionale perché, oltre alla base di conoscenza, prende in input un insieme di fatti da verificare, indicato con $Q$
##### Input
- **Base di conoscenza**: un insieme di regole logiche.
- **Insieme di fatti da verificare**: un elenco di elementi la cui veridicità deve essere confermata.
##### Procedura
1. **Selezionare un fatto** $F$ dall'insieme $Q$.
2. **Verificare se $F$ è già noto** nella base di conoscenza.
    - Se sì, il fatto è deducibile.
    - Se no, procedere al passo successivo.
3. **Cercare regole che concludano $F$**.
    - Se non esiste alcuna regola che ha $F$ come conseguenza, allora $F$ non è deducibile.
4. **Per ogni regola trovata, verificare le premesse**:
    - Se tutte le premesse sono vere o deducibili, allora $F$ è deducibile.
    - Altrimenti, il processo continua verificando la deducibilità delle premesse.
L'algoritmo della deduzione inversa consente di rispondere a domande specifiche senza dover generare l'intera base di conoscenza, risultando particolarmente utile in applicazioni di machine learning basate su regole inferenziali.
Un esempio comune di applicazione di questo approccio è nei sistemi esperti, dove l'obiettivo è verificare la validità di una determinata ipotesi in base a un insieme di regole predefinite. Rispetto alla deduzione completa, questo metodo consente un notevole risparmio computazionale, specialmente in problemi complessi con molte regole e fatti interconnessi.
#### Deduzione e inferenza nel machine learning
Nell'ambito del **Machine Learning**, e più specificamente nei sistemi basati su conoscenza, è possibile strutturare il processo di inferenza attraverso un insieme di regole logiche che consentono di dedurre nuove informazioni a partire da una base di conoscenza. Analizziamo il procedimento in dettaglio.
#### Verifica delle condizioni di deduzione
Per verificare se un'affermazione $B$ può essere dedotta dalla base di conoscenza, consideriamo un insieme di regole della forma: $$A_{1}, A_{2}, \dots, A_{n} \rightarrow B$$Ciò significa che $B$ è vero solo se tutte le premesse $A_{1}, A_{2}, \dots, A_{n}$ sono soddisfatte. Per ogni premessa $A_{i}$, possono verificarsi due scenari
1. $A_{i}$ **è già presente nella base di conoscenza**, quindi è considerato vero senza ulteriori verifiche. 
2. $A_{i}$ **non è presente nella base di conoscenza**, e quindi dobbiamo controllare se può essere dedotto da altre regole. In questo caso, lo aggiungiamo a una lista di fatti da verificare, indicata con $Q$.
Se per una delle premesse $A_{i}$ non esiste alcuna regola che la renda deducibile, allora la regola iniziale non può essere utilizzata per dimostrare $B$.
##### Approccio basato sulla propagazione della verifica
Il metodo di inferenza segue un processo iterativo:
1. **Identificare tutte le regole che concludono con $B$** (ovvero tutte le regole che hanno $B$ nella parte destra dell'implicazione).
2. **Per ciascuna di queste regole, verificare se tutte le premesse $A_1, A_2, ..., A_n$ sono soddisfatte**.
3. **Se almeno una regola ha tutte le premesse soddisfatte, possiamo dedurre $B$**.
4. **Se una premessa non è verificata, si ripete il processo all’indietro**, cercando di dedurre quella premessa utilizzando altre regole della base di conoscenza.
Questo metodo garantisce che solo i fatti logicamente sostenibili vengano dedotti e che il processo di inferenza avvenga in modo efficiente.
##### Esempio pratico di deduzione
Supponiamo di avere le seguenti regole nella nostra base di conoscenza: 
1. $A, B \rightarrow L$
2. $L \rightarrow M$
3. $M, P \rightarrow R$
E vogliamo verificare se $R$ è deducibile. Seguiamo i passi dell'algoritmo:
- **Verifichiamo $R$**: la regola $R_{3}$ ci dice che $R$ è vero se $M$ e $P$ sono veri
- **Verifichiamo** $M$: la regola $R_{2}$ ci dice che $M$ è vero se $L$ è vero
- **Verifichiamo** $L$: la regola $R_{1}$ ci dice che $L$ è vero se $A$ e $B$ sono veri. 
- **Supponiamo che $A$ e $B$ siano nella base di conoscenza**: allora possiamo dedurre $L$, da cui deduciamo $M$, e se $P$ è nella base di conoscenza, otteniamo $R$.
Se una di queste condizioni non è verificata, allora $R$ non può essere dedotto.
