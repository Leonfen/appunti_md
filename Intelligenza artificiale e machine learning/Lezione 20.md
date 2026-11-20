# Logica proposizionale e inferenza
La logica proposizionale ha **limiti espressivi**: non è sufficientemente potente per modellare tutte le situazioni che vogliamo rappresentare. Per questo motivo, abbiamo successivamente introdotto un **nuovo linguaggio logico**, più potente, che ci consente una maggiore espressività.
## Estensione degli algoritmi di inferenza
L’obiettivo di oggi è **estendere gli algoritmi di inferenza** già visti, affinché siano compatibili con questo nuovo linguaggio logico, che include **variabili, costanti e quantificatori**. Il funzionamento di base degli algoritmi rimane lo stesso: si parte da una serie di fatti e si applicano in modo iterativo tutte le regole disponibili, fino a dedurre tutto ciò che è possibile.
Le difficoltà principali non derivano dalla struttura degli algoritmi, ma dal dover gestire **nuovi elementi**: variabili, quantificatori, e il modo in cui questi influenzano le inferenze.
### Quantificatori
Uno dei problemi principali che affrontiamo ora riguarda la **gestione dei quantificatori**, in particolare il quantificatore universale ($\forall$). Dobbiamo comprendere cosa significa operare su formule che contengono quantificatori e come possiamo gestirle all’interno degli algoritmi di inferenza.
#### Distanziatore universale
Il primo strumento che introduciamo è la **distanziazione universale**. Questo metodo permette di trasformare una formula contenente un quantificatore universale in una serie di proposizioni più semplici, eliminando il quantificatore.
Supponiamo di avere una formula del tipo: $$\forall x \ (P(x) \rightarrow Q(x))$$Questa affermazione dice che per ogni $x$, se $P(x)$ è vera, allora anche $Q(x)$ lo è. Per applicare la distanziazione universale, **sostituiamo la variabile $x$** con tutte le **costanti** presenti nella nostra **base di conoscenza**.
Ad esempio, se nella base di conoscenza sono presenti le costanti `John` e `Bob`, otteniamo due nuove formule: $$P(John) \rightarrow Q(John)$$ $$P(Bob) \rightarrow Q(Bob)$$E così via, per tutte le costanti conosciute. In questo modo, otteniamo una serie di regole che non contengono più variabili né quantificatori, e che possono essere trattate come **formule in logica proposizionale**.
## Dalla logica predicativa alla logica proposizionale
![[image-123.png]]
Una volta sostituite le variabili con costanti specifiche, i predicati applicati alle costanti diventano vere e proprie proposizioni. Per esempio, una formula come: $$P(John)$$è formalmente equivalente a una proposizione della logica proposizionale, poiché non contiene variabili né quantificatori. Di conseguenza, possiamo ora applicare le **tecniche di inferenza** sviluppate in precedenza per la logica proposizionale anche a queste nuove formule.
### Dalla logica del primo ordine alla logica proposizionale
Abbiamo visto come una **formula scritta in logica del primo ordine** può essere trasformata in una **serie di formule in logica proposizionale**. L'idea è semplice: quando abbiamo un **quantificatore universale** (cioè “per ogni”), possiamo generare una **regola distinta per ogni elemento** che appartiene al dominio della nostra base di conoscenza.
Ad esempio, se la regola è: $$\forall x \ \text{Studente}(x) \rightarrow \text{Promosso}(x)$$e nella nostra base di conoscenza abbiamo i nomi di tre studenti (Alice, Marco, Sara), possiamo sostituire $x$ con ciascuno di essi, ottenendo: $$\begin{gather} \text{Studente}(Alice) \rightarrow \text{Promosso}(Alice) \\ \text{Studente}(Marco) \rightarrow \text{Promosso}(Marco)  \\ \text{Studente}(Sara) \rightarrow \text{Promosso}(Sara) \end{gather}$$Questa trasformazione è ciò che chiamiamo **distanziazione universale**. In questo modo, le formule risultanti possono essere trattate come **formule proposizionali**, poiché non contengono più variabili né quantificatori.
### Distanziatore esistenziale
Esiste un'operazione analoga per il **quantificatore esistenziale** (cioè “esiste”). Supponiamo di avere una frase come: $$\exists x \ (\text{Corona}(x) \land \text{OnHead}(x, \text{Giovine}))$$Questa formula afferma che esiste una corona che si trova sulla testa del giovane. Invece di gestire la variabile $x$, possiamo darle un **nome specifico** creando una **costante**, ad esempio $c$. Così, la formula diventa: $$\text{Corona}(c) \land \text{OnHead}(c, \text{Giovine})$$In questo modo, abbiamo trasformato una formula con quantificatore esistenziale e variabile in una che utilizza solo **predicati applicati a costanti**. Anche se tecnicamente non è logica proposizionale, possiamo trattarla come tale nei nostri algoritmi di inferenza, perché le variabili e i quantificatori sono stati eliminati.
##### Esempio intuitivo
Immaginate di dimostrare che esiste un numero reale con una certa proprietà, come ad esempio il rapporto tra la circonferenza e il diametro di un cerchio (cioè il numero $\pi$): $$\exists x \ \text{ProprietàCirconferenza}(x)$$Una volta dimostrata l’esistenza di tale $x$, possiamo ssegnargli un nome, ad esempio $\pi$, e scrivere: $$\text{Proprietà Circonferenza}(\pi)$$Questa operazione di **denominazione** è alla base della distanziazione esistenziale: una volta dimostrata l'esistenza di un'entità, possiamo rappresentarla come una **costante identificabile** nella nostra base di conoscenza.
#### Applicazione pratica: un esempio completo
![[image-124.png]]
Consideriamo ora una **base di conoscenza** espressa in logica del primo ordine. Supponiamo che contenga le seguenti informazioni:
- Tutti i re avidi sono anche cattivi: $$\forall x \ (\text{Re}(x) \land \text{Avido}(x) \rightarrow \text{Cattivo}(x))$$
- John è un re: $$\text{Re}(John)$$
- John è avido: $$\text{Avido}(John)$$
- Richard è il fratello di John: $$\text{Fratello}(Richard, John)$$
Utilizzando la **distanziazione universale**, possiamo prendere la prima regola e applicarla alle costanti note nella base di conoscenza. Dato che conosciamo due nomi, `John` e `Richard`, possiamo generare due nuove regole: $$\begin{gather} (\text{Re}(John) \land \text{Avido}(John)) \rightarrow \text{Cattivo}(John) \\ (\text{Re}(Richard) \land \text{Avido}(Richard)) \rightarrow \text{Cattivo}(Richard)\end{gather}$$A questo punto, possiamo lavorare interamente con **formule proposizionali**, utilizzando le tecniche di inferenza viste in precedenza. Nel caso di John, abbiamo i fatti: $$\begin{gather} \text{Re}(John) \\ \text{Avido}(John) \end{gather}$$Applicando la regola corrispondente, possiamo dedurre: $$\text{Cattivo}(John)$$Questo processo mostra come, partendo da una logica del primo ordine, possiamo trasformare le informazioni in una **forma proposizionale**, utile per applicare algoritmi di inferenza già studiati.
#### Applicazione del forward chaining
![[image-125.png]]
Nel meccanismo di **forward chaining**, si parte da una **base di conoscenza** e si applicano le regole disponibili per dedurre nuove informazioni. Consideriamo, per esempio, due regole nella nostra base e concentriamoci sulla prima.
Supponiamo che la **prima regola** abbia tutte le premesse soddisfatte. Ad esempio, se la regola dice: $$\text{Re}(x) \land \text{Avido}(x) \rightarrow \text{Cattivo}(x)$$e sappiamo dalla base di conoscenza che John è un re e che John è avido, allora, per mezzo del forward chaining, possiamo concludere che John è cattivo: $$\text{Cattivo}(John)$$Tuttavia, la **seconda regola** potrebbe non avere ancora le condizioni soddisfatte e quindi non può essere applicata al momento. Il processo di forward chaining si ripete iterativamente: dopo ogni nuova deduzione, si verifica se altre regole possono essere attivate con i nuovi fatti appresi.
#### Limite della traduzione in logica proposizionale
Abbiamo visto che, in presenza di regole con quantificatori del tipo “per ogni”, possiamo generare più regole sostituendo le variabili con costanti note. Questo processo è noto come **distanziazione universale** e permette di tradurre una regola di logica del primo ordine in una serie di regole proposizionali.
Tuttavia, questa procedura ha dei limiti. Un esempio evidente è il **Sudoku**: se volessimo rappresentare tutte le regole del gioco in logica proposizionale, dovremmo specificare condizioni per ogni riga, ogni colonna e ogni valore. Questo implica la generazione di un numero **combinatoriamente esplosivo** di regole, una per ogni combinazione di riga, colonna e valore.
Il risultato è un sistema estremamente complesso, difficile da gestire e computazionalmente inefficiente. Per questo motivo, in alcuni casi, questa traduzione può risultare **scomoda o impraticabile**.
##### Problema delle funzioni
Un'altra complicazione si presenta quando nella logica compaiono **funzioni**. Consideriamo una funzione chiamata `Father`, che restituisce il padre di un individuo: $$\text{Father}(x)$$Supponiamo di avere una regola che afferma che se una certa proprietà vale per John, allora deve valere anche per suo padre, e così via. Potremmo scrivere: $$\text{Proprietà}(x) \rightarrow \text{Proprietà}(\text{Father}(x))$$Il problema è che questa funzione può essere applicata **ricorsivamente**: al padre del padre, al padre del padre del padre, e così via. Questo genera un numero **potenzialmente infinito di regole**, rendendo impossibile gestire la situazione con semplici sostituzioni o trasformazioni in logica proposizionale.
##### Verso un cambiamento di prospettiva
Alla luce di questi limiti, è necessario **cambiare punto di vista**. Supponiamo di avere la regola: $$\text{Re}(x) \land \text{Avido}(x) \rightarrow \text{Cattivo}(x)$$Invece di applicare la regola a ogni costante possibile, ci chiediamo: **esiste una sostituzione della variabile** $x$ **con una costante**, tale per cui le premesse della regola risultino vere nella base di conoscenza?
Se sì, possiamo allora concludere la parte destra della regola per quella particolare costante.
### Modus ponens generalizzato
Questa idea prende il nome di **modus ponens generalizzato**. È una generalizzazione del classico modus ponens nella logica proposizionale al contesto della **logica del primo ordine**.
Nel modus ponens tradizionale, abbiamo due affermazioni: 
- $A \rightarrow B$
- $A$
Da cui si deduce: 
- $B$
Nel contesto della logica del primo ordine, dobbiamo invece cercare una **sostituzione** delle variabili tale che le premesse risultino vere. Se questa sostituzione esiste, possiamo applicare il modus ponens anche in presenza di variabili, predicati e costanti.
Questa operazione di sostituzione è alla base di molti meccanismi di inferenza nei sistemi di intelligenza artificiale e machine learning basati su regole logiche.
### Applicazione generalizzata di regole
![[image-126.png]]
Possiamo riformulare il nostro ragionamento in termini più generali. Supponiamo di avere una regola del tipo: $$P_{1}(x) \land P_{2}(x) \Rightarrow Q(x)$$Questa esprime che, se sono veri i predicati $P_{1}$ e $P_{2}$ su una certa variabile $x$, allora anche il predicato $Q$ sarà vero su quella stessa variabile. 
#### Esempio con una costante
Ora, immaginiamo che i predicati $P_{1}$ e $P_{2}$ siano entrambi veri per una stessa costante $c$. In tal caso, possiamo dedurre che anche $Q(c)$ sarà vero. Questo procedimento è alla base dell'inferenza logica: invece di replicare la regola per ogni costante del nostro dominio, verifichiamo se esistono delle costanti per cui le premesse della regola risultano soddisfatte. Se sì, applichiamo direttamente la conclusione alla costante in questione.
### Regole quantificate universalmente
Tutte le regole che considereremo saranno espresse con il quantificatore universale. Ovvero, le regole avranno sempre la forma: $$\forall x(P_{1}(x) \land P_{2}(x) \Rightarrow Q(x))$$Queste regole sono le più naturali da usare in questo contesto per due motivi principali:
1. Si adattano bene a espressioni come uguaglianze e differenze.
2. L'uso del quantificatore esistenziale ($\exists$) può comunque essere gestito introducendo nuove costanti nel sistema.
#### Inferenza senza generazione di tutte le istanze
In precedenza, per applicare una regola su tutte le costanti del dominio, avremmo dovuto espandere la regola per ognuna di esse. Per esempio, con costanti $A, B, C, D, E$ avremmo scritto versioni della regola per ciascuna costante. Ma ciò diventa rapidamente inefficiente.
Nel nuovo approccio, invece, ci si limita a verificare se le premesse della regola sono soddisfatte per una specifica costante $c$. Se sì, possiamo direttamente dedurre $Q(c)$, senza scrivere esplicitamente una nuova regola per ogni possibile costante. Questo rende il sistema molto più efficiente e potente.
##### Sostituzione e unificazione
Per poter applicare questo approccio, è necessario determinare se esiste una sostituzione della variabile $x$ con una costante $c$ tale che entrambe le premesse, $P_{1}(c)$ e $P_{2}(c)$, siano vere nella base di conoscenza.
Il processo di ricerca di questa sostituzione prende il nome di **unificazione**.
#### Esempio di unificazione
Immaginiamo di avere una base di conoscenza con fatti noti. Ora poniamo una query, per esempio: $$? - isEvil(x)$$Questa query è diversa rispetto a quanto visto nella logica proposizionale. In quest’ultima, una query come: $$? - Q$$ci chiedeva semplicemente se $Q$ fosse vero o falso. Nella logica del primo ordine, invece, una query come: $$? - isEvil(x)$$chiede se esiste almeno un elemento del dominio (ovvero una costante nella base di conoscenza) tale che $isEvil(x)$
In sostanza, si vuole sapere se c’è **qualcuno** che è cattivo.
#### Query con variabili
Il vantaggio dell’utilizzo di variabili è che possiamo porre domande più generiche, come ad esempio: $$? - knows(John, x)$$Questa query cerca di sapere **chi è conosciuto da John**. Allo stesso modo, possiamo porre query del tipo:$$? - knows(x, Mary)$$per sapere **chi conosce Mary**. Queste query con variabili permettono di esplorare la base di conoscenza in modo più flessibile e potente rispetto alla logica proposizionale.
##### Esempi di Query e sostituzioni
![[image-127.png]]
Supponiamo di voler porre la seguente query: $$? - knows(John, x)$$Questa domanda significa: "chi conosce John?". Immaginiamo ora che nella base di conoscenza sia presente il fatto: $$knows(John, James)$$In questo caso, possiamo rispondere affermativamente alla query sostituendo $x$ con James. La sostituzione $x \leftarrow James$ genera un risultato che coincide con un fatto già presente nella base di conoscenza. Quindi, possiamo concludere che la query è vera per $x = James$.
##### Sostituzione nella base di conoscenza
Vediamo un altro esempio. Supponiamo che nella base di conoscenza ci sia il fatto: $$knows(x, Will)
$$Questo va interpretato come una regola generale: $$\forall x \space knows(x, Will)$$Il significato è: **chiunque conosce Will**.
Se ora poniamo una query del tipo: $$? - knows(x, Will)$$allora stiamo chiedendo esplicitamente: "chi conosce Will?". In questo caso, possiamo unificare la query con la regola nella base di conoscenza semplicemente usando la stessa struttura, confermando che la risposta è affermativa per ogni possibile $x$.
#### Unificazione e coincidenza di sostituzioni
In alcuni casi, avremo sia una regola nella base di conoscenza che una query, entrambe contenenti variabili. Per esempio, supponiamo che nella base di conoscenza ci sia: $$knows(x, y)$$e la query sia: $$? - knows(John, y)$$Per rispondere, possiamo applicare una sostituzione $x \leftarrow John$, e se $y$ coincide con un valore che produce un fatto noto, allora la query risulterà vera. Il processo prevede di trovare due sostituzioni che rendano coincidenti i termini delle due espressioni. Questo è un esempio di **unificazione**.
##### Ancora sull'unificazione 
Consideriamo un'altra formula nella base di conoscenza: $$\forall y \, knows(y, y)$$Questa affermazione implica che ogni persona conosce sè stessa.
Se sostituiamo $y$ con $John$, otteniamo: $$knows(John, John)$$Questa è una nuova istanza che può essere utile se nella query chiediamo: $$? - knows(John, John)$$Anche qui, l’unificazione tra la query e la regola nella base di conoscenza ci permette di rispondere affermativamente.
### Obiettivo dell'unificazione
Lo scopo dell’unificazione è trovare una sostituzione di variabili con costanti che renda due espressioni uguali. Questo ci permette di applicare regole del tipo: $$P_{1}(x) \land P_{2}(x) \Rightarrow Q(x)$$e verificarne le premesse nella base di conoscenza. Se esiste una sostituzione che rende vere tutte le premesse, possiamo dedurre logicamente la conclusione.
#### Verso un algoritmo generale
Ora abbiamo tutti gli strumenti per costruire una versione generalizzata della logica tradizionale, applicabile ai nostri algoritmi. Partiamo dunque dalla formulazione dell'algoritmo di inferenza.
La struttura dell’algoritmo sarà simile a quella già vista nella logica proposizionale. Tuttavia, la differenza principale riguarda il controllo delle premesse: invece di verificare semplicemente se una premessa è vera, dobbiamo eseguire un processo di **unificazione**, cercando sostituzioni che rendano vere le premesse con elementi già presenti nella base di conoscenza.
#### Inferenza con modus ponens generalizzato
![[image-128.png]]
Il nostro obiettivo è poter applicare un **modus ponens** generalizzato. Questo comporta:
1. **Verificare se le premesse** di una regola sono soddisfatte nella base di conoscenza.
2. **Trovare una sostituzione** di variabili con costanti tale che, applicata alle premesse, queste diventino veri fatti noti.
3. Se la sostituzione funziona, **dedurre** la conclusione, anch’essa con la stessa sostituzione.
Questo processo è alla base del motore inferenziale, che consente di dedurre nuova conoscenza da quella esistente.
#### Esempio: base di conoscenza
In questo esempio, che useremo per illustrare entrambi gli algoritmi di inferenza, partiamo da una serie di fatti e regole che costituiscono la nostra **base di conoscenza**.
La base di conoscenza include una legge, o regola, che possiamo esprimere così:

> **"Per ogni individuo $x$, se $x$ è un cittadino, e possiede un'arma, e se quest'arma è di tipo pericoloso, allora $x$ è un criminale."

Traduciamo questa regola formalmente: $$\forall x \, \left( \text{Cittadino}(x) \land \text{Possiede}(x, a) \land \text{Pericolosa}(a) \Rightarrow \text{Criminale}(x) \right)$$
##### Fatti con quantificatore esistenziale
![[image-129.png]]
Aggiungiamo ora un fatto alla base di conoscenza: la Corea possiede un missile. Questa informazione può essere rappresentata nel seguente modo: $$\exists x \, \left( \text{Missile}(x) \land \text{Possiede}(\text{Corea}, x) \right)$$Per poter usare questo fatto nei nostri algoritmi deduttivi, è utile applicare la **eliminazione del quantificatore esistenziale** (detta anche _skolemizzazione_). Assegniamo un nome a questo oggetto esistente — ad esempio, chiamiamolo $M$ (per "missile"). Otteniamo quindi: $$\text{Missile}(m) \quad \text{e} \quad \text{Possiede}(\text{Corea}, m)$$L’espressione esistenziale è così eliminata, e abbiamo introdotto due nuovi **fatti atomici** nella base di conoscenza.
###### Regola deduttiva sul commercio di missili
Aggiungiamo ora un'altra regola: tutti i missili posseduti dalla Corea sono stati venduti da un certo stato (indicato qui come $\heartsuit$). Formalmente: $$\forall x \, \left( \text{Missile}(x) \land \text{Possiede}(\text{Corea}, x) \Rightarrow \text{VendutoDa}(x, \heartsuit) \right)$$Questa affermazione stabilisce che ogni missile in possesso della Corea è stato venduto da $\heartsuit$ (un simbolo usato per rappresentare uno stato, probabilmente in modo astratto).
##### Interpretazione dei predicati
Vediamo ora il significato dei vari predicati usati:
- $\text{Missile}(x)$: vero se $x$ è un missile
- $\text{Arma}(x)$: vero se $x$ è un'arma
- $\text{Vende}(x, y, z)$: vero se $x$ vende l'oggetto $y$ al soggetto $z$.
Il predicato $\text{Vende}(x, y, z)$ è l'unico **ternario** (ha tre argomenti), e rappresenta una relazione commerciale
##### Regole ontologiche
Esistono anche **regole ontologiche**, che derivano da una classificazione dei concetti. Per esempio, possiamo stabilire che: $$\forall x \, \left( \text{Missile}(x) \Rightarrow \text{Arma}(x) \right)$$Questa è una tipica **regola di gerarchia** (ontologica), che afferma che ogni missile è anche un’arma. Tali regole derivano da una **ontologia delle armi**, ovvero un modello strutturato della conoscenza sul dominio militare.
###### Regole sulle conseguenze e la pericolosità
![[image-130.png]]
Aggiungiamo una regola che collega la pericolosità di un oggetto con il paese che lo possiede:

> "Se un paese possiede oggetti pericolosi, allora è considerato potenzialmente pericoloso."

Questa regola può essere modellata in termini logici in una forma più complessa, ma il concetto resta chiaro: l'inferenza viene fatta **per transitività della pericolosità**.
##### Fatti e regole: differenze
Nella nostra base di conoscenza, distinguiamo due categorie:
- **Fatti**: affermazioni concrete e senza variabili (tutti i termini sono costanti).
- **Regole**: affermazioni generali contenenti variabili, che spesso sono implicite nel loro uso. Quando diciamo: $$P(x) \Rightarrow Q(x)$$Intendiamo in realtà: $$\forall x \, \left( P(x) \Rightarrow Q(x) \right)$$Cioè una regola valida per tute le istanze di $x$.
##### Verso l'applicazione dell'algoritmo
Abbiamo quindi costruito una base di conoscenza composta da:
- Fatti atomici (senza variabili).
- Regole generali (con variabili, quantificatori impliciti e predicati).
Siamo ora pronti per applicare un **algoritmo deduttivo** in grado di estrarre nuova conoscenza da questi elementi. Nella prossima fase, prenderemo questa base di conoscenza come input e vedremo come, tramite un algoritmo (es. **forward chaining**), possiamo inferire nuovi fatti.
##### Attivazione di una regola: processo di unificazione
Quando parliamo di **attivare una regola**, ci riferiamo a un processo fondamentale nel ragionamento automatico, ossia il **processo di unificazione**. Questo processo consiste nel confrontare la premessa della regola con i fatti presenti nella **base di conoscenza**, cercando di trovare delle sostituzioni tra **variabili e costanti** tali da rendere vera la premessa. In altre parole, vogliamo vedere se, con le informazioni attuali, possiamo "far partire" la regola.
###### Analisi della regola 1: tentativo di applicazione
![[image-131.png]]
Prendiamo in considerazione la **Regola 1**, la cui premessa contiene **quattro predicati** (cioè quattro condizioni che devono essere soddisfatte).
La strategia è verificare, uno per uno, se questi predicati sono soddisfatti dai fatti nella base di conoscenza e se le sostituzioni delle variabili coinvolte sono coerenti tra loro.
Supponiamo, per esempio, che nella premessa appaia una variabile $x$, e che uno dei fatti presenti nella base di conoscenza sia: $$\text{Statunitense}(\text{Smith})$$In questo caso, possiamo pensare a una sostituzione: $$x := \text{Smith}$$Questa sostituzione deve essere **coerente** lungo tutta la premessa: ogni occorrenza della variabile $x$
deve essere rimpiazzata con la **stessa cosatnte**, ovvero $\mathrm{Smith}$
Se, per esempio, nella premessa successiva troviamo un predicato come: $$\text{MercatoVerde}(x)$$Allora anche lì, $x$ deve essere sostituito con $\mathrm{Smith}$, senza introdurre ambiguità.
###### Quanto una premessa non è soddisfatta
Se anche solo **una delle parti** della premessa **non è verificata** dalla base di conoscenza, la regola **non può essere attivata**.
Supponiamo che una delle condizioni nella premessa sia: $$\text{Arma}(m)$$E questo fatto **non sia presente** nella base di conoscenza. Allora non possiamo concludere nulla da quella regola. Tuttavia, se quel fatto fosse stato presente, ad esempio se avessimo: $$\text{Arma}(m) \land \text{Possiede}(x, m)$$Allora potremmo sostituire: $$y := m$$e proseguire con la terza parte della premessa, come ad esempio: $$\text{Vende}(x, y, z)$$Qui, le variabili $x$ e $y$ sono già state assegnate rispettivamente a $\mathrm{Smith}$ e $m$, quindi l'unica variabile ancora da unificare è $z$. Bisogna quindi controllare se nella base di conoscenza esiste un fatto del tipo: $$\text{Vende}(\text{Smith}, m, z)$$Se questo non avviene, la regola comunque **non si attiva**.
**Conclusione**: nel nostro caso, la **Regola 1 non è applicabile**, e passiamo quindi ad analizzare la **Regola 2**.
##### Applicazione della Regola 2: unificazione riuscita
La **Regola 2** ha una premessa che inizia con il predicato: $$\text{Missile}(x)$$Supponiamo di avere nella base di conoscenza il fatto: $$\text{Missile}(m)$$Allora possiamo effettuare la sostituzione $$x := m$$La seconda parte della premessa della regola 2 potrebbe essere: $$\text{Possiede}(\text{Corea}, x)$$Dal momento che abbiamo già fissato $\mathrm{x := m}$, controlliamo se esiste anche il fatto: $$\text{Possiede}(\text{Corea}, m)$$Se questo fatto è presente nella base di conoscenza, allora entrambe le condizioni della premessa sono soddisfatte con la **stessa sostituzione**. A questo punto, possiamo applicare il **modus ponens generalizzato** per concludere il fatto che rappresenta la conseguenza della regola.
#### Cosa succede se esistono più fatti compatibili
Supponiamo ora un caso alternativo: se nella base di conoscenza avessimo avuto anche il fatto: $$\text{Missile}(M)$$allora il sistema potrebbe procedere **scegliendo la prima sostituzione trovata**, ad esempio: $$x:= M$$e verificando poi le altre condizioni con questa nuova assegnazione.
Questo mostra che **l’ordine dei fatti nella base di conoscenza** può influenzare il processo deduttivo se non si controllano tutte le possibili sostituzioni.
#### Controllo della base di conoscenza: prime sostituzioni
Dopo un primo tentativo di applicazione, si verifica se nella **base di conoscenza** è presente il fatto `Possiede(Corea, x)`. Supponiamo che si voglia testare la sostituzione: $$x := n$$e che quindi si stia cercando il fatto: $$Possiede(Corea, n)$$Se questo fatto **non è presente**, **non significa automaticamente** che la **regola 2** non possa essere utilizzata. Potrebbero esistere altre sostituzioni valide per $x$
##### Fallimento della prima sostituzione
Nel caso della **regola 1**, il procedimento si interrompeva perché **non esisteva alcuna sostituzione** tale che `Vende(x, Arma, ...)` risultasse vera. Nel caso della **regola 2**, invece, si tenta inizialmente la sostituzione $\mathrm{x:=n}$, ma si verifica che **questa particolare assegnazione non funziona**. Si prova allora una **nuova sostituzione** per xxx, esplorando ulteriori possibilità nella base di conoscenza.
Per esempio, se si trova il fatto: $$Missile(k)$$si può provare a sostituire: $$x := k$$Anche in questo caso si controlla se, dopo tale sostituzione, le condizioni nella premessa della regola risultano soddisfatte.
##### Possibili configurazioni alternative
Si potrebbe anche avere la situazione inversa: magari non esiste il fatto `Missile(n)`, ma esiste invece `Possiede(Corea, n)`. In tal caso, la prima sostituzione $x:=n$ sarebbe corretta, e la regola si potrebbe applicare immediatamente.
Se entrambe le informazioni fossero presenti nella base di conoscenza, ossia: $$\begin{gather} Missile(n) \\ Possiede(Corea, n)\end{gather}$$allora avremmo **due istanze** in cui la regola 2 può essere applicata. Ciò produrrebbe **due deduzioni distinte**.
#### Deduzioni multiple e peculiarità della logica del primo ordine
Questa situazione è un buon esempio delle potenzialità della **logica del primo ordine**, in cui è possibile generare **più deduzioni** utilizzando la **stessa regola**, applicata con **diverse sostituzioni**.
Questa capacità non era presente nella **logica proposizionale**, dove ogni regola può essere applicata una sola volta, in base alla verità o falsità delle proposizioni. La presenza di **variabili** permette invece un'applicazione più dinamica e flessibile delle regole.
#### Verifica della Regola 3
Passando ora alla **regola 3**, la sua premessa contiene un solo predicato: $$EInVendita(x)$$Si verifica se esiste una sostituzione che rende **vera la premessa**. Se nella base di conoscenza è presente: $$EinVendita(qualcuno)$$si può allora applicare la sostituzione: $$x:= qualcuno$$e dedurre la conclusione prevista dalla regola 3, senza dover verificare ulteriori condizioni.
##### Applicazione della Regola 4
La **regola 4** ha come premessa: $$Nemico(x, StatiUniti)$$Si cerca quindi se esiste un fatto corrispondente nella base di conoscenza. Se, ad esempio, si trova: $$Nemico(Corea, StatiUniti)$$Si può applicare la sostituzione: $$x:= Corea$$Poiché la premessa ha un solo predicato, **non è necessario verificare altre condizioni** per coerenza. Si applica quindi la regola e si ottiene una nuova deduzione.
##### Stato della base di conoscenza dopo le inferenze
A questo punto, abbiamo ottenuto diverse nuove informazioni. In particolare:
- Sappiamo che `Missile(M)` è un'**arma**.
- Sappiamo che **Smith ha venduto l’arma $M$ alla Corea**.
- Sappiamo che la **Corea è nemica degli Stati Uniti**.
Queste nuove deduzioni sono state ottenute attraverso l’applicazione delle **regole 2, 3 e 4**, usando le rispettive sostituzioni.
#### Espansione della base di conoscenza
La **base di conoscenza** è quindi **cresciuta** grazie alle nuove inferenze. Ora è necessario verificare se le nuove informazioni permettono di applicare **nuovamente le regole**. Si torna alla **regola 1**, e si verifica se esiste una nuova sostituzione tale che la **prima parte della premessa** sia soddisfatta.
Si cerca quindi se esiste $x$ e una sostituzione $\theta$ tale che il primo predicato nella premessa della regola 1 risulti **vero** nella base di conoscenza attuale: $$\exists x \,.\, \text{Premessa}_1(x) \in \text{BaseDiConoscenza}$$Se sì, si può tentare una nuova inferenza.
##### Applicazione della Regola 1: sostituzione della variabile x
Si parte verificando la possibilità di applicare la **regola 1**, la cui premessa contiene diversi predicati. Si esamina se esiste una **sostituzione** per la variabile $x$ tale che la prima parte della premessa risulti vera
Nel nostro caso, prendiamo: $$x := Smith$$Con questa sostituzione, il predicato: $$Statunitense(x)$$Diventa: $$Statunitense(Smith)$$Che è **vero**, in quanto già noto nella base di conoscenza.
##### Secondo predicato nella premessa
La regola contiene un secondo predicato nella premessa, che **non coinvolge la variabile** $x$. Per questo motivo, è necessario trovare una **nuova sostituzione** che renda vero anche questo secondo predicato.
Supponiamo che il predicato sia: $$Applicatoria(x)$$e che si voglia verificare la validità con una nuova sostituzione. Si prova quindi: $$x:= M$$Se questo fatto risulta vero, si può procedere all'applicazione della regola.
##### Terzo predicato e introduzione alla variabile Z
A questo punto, entra in gioco una nuova variabile $z$, e si considera la sostituzione: $$z:= Corea$$Questa sostituzione deve essere coerente con quelle già fatte. Se lo è, si verifica il terzo predicato: $$Pericolosa(z)$$che ora diventa: $$Pericolosa(Corea)$$Se questo fatto è presente nella base di conoscenza, la sostituzione è valida e si può proseguire con l’applicazione della regola.
##### Conclusione della deduzione: criminale(x)
Rispettando tutte le condizioni e con le sostituzioni:
- $x:= Smith$
- $z := Corea$
la regola 1 permette di dedurre: $$Criminale(Smith)$$Questa deduzione era in effetti l'obiettivo principale dell'esercizio. 
##### Validità delle sostituzioni e coerenza logica
Durante l’analisi si considerano diverse possibili sostituzioni. Tuttavia, non tutte conducono a deduzioni valide. Ad esempio, se si fosse ipotizzato: $$Pericolosa(Italia)$$non si sarebbe potuto applicare la regola 1, poiché la sostituzione $z:=Italia$ **non è coerente** con le altre sostituzioni richieste dalla regola. In logica del primo ordine, **tutte le sostituzioni devono essere consistenti** tra i vari predicati della stessa regola.
##### Esistenza di una sola sostituzione valida
Nel nostro esempio, **esiste un’unica combinazione di sostituzioni** che rende vera tutta la regola:
- $x:= Smith$
- $z:=Corea$
Questa è l'unica che permette di ottenere il fatto: $$Criminale(Smith)$$
##### Verifica dell'applicabilità delle regole
Anche se la regola 2 è già stata applicata in precedenza, è lecito chiedersi se possa essere applicata **nuovamente**. In logica del primo ordine, le regole possono essere riutilizzate, **ma non con le stesse sostituzioni**, poiché ciò porterebbe alla generazione di fatti già dedotti.
In altre parole, una regola può essere riapplicata **solo se si utilizzano sostituzioni differenti**, che portano a nuovi fatti. In caso contrario, la deduzione sarebbe ridondante.
##### Considerazioni su regole 2, 3, 4
Il discorso appena fatto si estende anche alla **regola 3** e alla **regola 4**. Se per esempio si fosse potuto dedurre: $$Missile(z)$$allora la regola 2 avrebbe potuto essere applicata nuovamente con una nuova istanza di $z$. Tuttavia, nel nostro caso specifico, non ci sono ulteriori deduzioni da fare con le stesse sostituzioni. 
##### Stato finale della base di conoscenza
Alla fine di questa seconda interazione, la nuova informazione ottenuta è il fatto: $$Criminale(Smith)$$La nuova base di conoscenza, che possiamo chiamare $F_{2}$, sarà data dall'unione della base precedente $F_{1}$ con il nuovo fatto: $$F_2 = F_1 \cup \{Criminale(Smith)\}$$