# Concetto di mobilità e diffusione
Nel contesto dei fenomeni di trasporto, abbiamo introdotto una serie di grandezze utili a descrivere come le molecole si muovono all'interno di un mezzo. Tra queste, una in particolare è legata alla **mobilità molecolare**: si tratta di un parametro che quantifica quanto agevolmente una particella si muove in un mezzo, in funzione di forze applicate o gradienti di concentrazione.
Questo parametro è spesso associato alla **viscosità** del mezzo e alla **diffusività**, che rappresenta la capacità di un soluto di diffondersi all’interno di un solvente. Quando si studia la diffusione, si fa riferimento a **coppie soluto-solvente**, poiché il comportamento del soluto è influenzato dalle proprietà fisiche e chimiche del solvente in cui è disperso.
## Stima della diffusività: approccio semplificato
Durante il corso sono state presentate alcune relazioni empiriche per stimare il **coefficiente di diffusione**, sia nel caso in cui il solvente sia un liquido, sia nel caso in cui si tratti di un gas. È importante sottolineare che queste relazioni sono **semplificazioni** di modelli più complessi e vengono applicate solo in particolari condizioni, come quando il sistema è **fortemente diluito**.
In una miscela fortemente diluita, la specie diffondente è presente in quantità molto inferiori rispetto al totale delle molecole presenti. Questo significa che le interazioni tra le diverse specie sono trascurabili, e il flusso netto di materia può essere approssimato con maggiore semplicità.
## Flusso molare e conservazione della massa
Quando più molecole si muovono per diffusione a causa di **gradienti di concentrazione**, il flusso netto tende a spostarsi dalla zona a concentrazione maggiore verso quella a concentrazione minore. Perché il principio di conservazione della massa sia rispettato, è necessario che vi sia un **bilancio molecolare**: un pari numero di moli deve fluire in direzioni opposte o complementari, in modo che non si creino squilibri nelle masse totali.
Nel caso specifico di miscele diluite, si può assumere che soltanto una specie sia in movimento, mentre le altre restino praticamente **stazionarie**. Questo vale, ad esempio, per l’ossigeno nell’aria: esso rappresenta circa il 21% in volume, mentre l’azoto costituisce circa l’80%. In prima approssimazione, si può trattare l’azoto come **invariabile**, mentre si considera solo la diffusione dell’ossigeno.
### Quando l'approssimazione non è valida
Questa semplificazione, tuttavia, non è sempre applicabile. Se ci troviamo di fronte a situazioni in cui **più componenti** sono presenti con gradienti di concentrazione significativi, allora il metodo semplice non è più adeguato. In questi casi, sarebbe necessario utilizzare **modelli più complessi** per descrivere i fenomeni di trasporto. Tali modelli, però, esulano dallo scopo di questo corso, il quale è focalizzato su un’introduzione ai fenomeni di trasporto, non su una trattazione ingegneristica completa.
### Flussi e profili di concentrazione
Nonostante le semplificazioni adottate, è comunque fondamentale acquisire familiarità con il calcolo di **flussi** e **profili di concentrazione**. Per farlo, è necessario stimare il coefficiente di diffusione $D$.
Il primo principio da seguire è:
- Se è disponibile un valore sperimentale di $D$ nella letteratura scientifica, e se le condizioni operative del sistema sono compatibili con quelle in cui il coefficiente è stato misurato, allora **si utilizza quel valore**.
- Se non è disponibile, occorre **stimarlo** mediante modelli empirici.
### Modello per la stima del coefficiente di diffusione
Un modello empirico spesso utilizzato mostra come il **coefficiente di diffusione** di un soluto (in un solvente presente in eccesso) dipenda da diverse variabili. La formula tipica è: $$D \propto \frac{T^n}{P \cdot \sqrt{ M_{1} + M_{2} }}$$Dove:
- $T$ è la **temperatura assoluta** (in Kelvin)
- $P$ è la **pressione**
- $M_{1}$ e $M_{2}$ sono i **pesi molecolari** del soluto e del solvente.
- $n > 1$ è un esponente che esprime una **dipendenza non lineare** dalla temperatura.
In generale:
- Aumentando la **temperatura**, aumenta anche la **mobilità molecolare** e quindi la diffusività.
- Aumentando la **pressione**, diminuisce il **volume specifico**, aumentano la densità e il numero di urti molecolari. Questo porta a una **diminuzione** della diffusività, poiché le molecole che si urtano frequentemente subiscono deviazioni nella direzione del moto.
### Diffusione nei liquidi: approccio semiempirico
Nel caso dei liquidi, le relazioni che descrivono la diffusione non derivano da una teoria rigorosa come nel caso dei gas, dove si fa riferimento alla **teoria cinetica dei gas**. Nei liquidi, invece, le correlazioni sono di tipo **semiempirico**, cioè basate su dati sperimentali combinati con modelli semplificati.
Queste correlazioni dipendono fortemente dalla **dimensione della molecola** che diffonde. Ad esempio, il coefficiente di diffusione dell’ossigeno in un gas ha un ordine di grandezza di: $$D_{\text{gas}} \approx 10^{-5} \frac{m^2}{s}$$Se, invece, l'ossigeno diffonde in un liquido come l'acqua il coefficiente di diffusione scende di circa quattro ordini di grandezza: $$D_{\text{liquido}} \approx 10^{-9} \frac{m^2}{s}$$Questa drastica riduzione è dovuta principalmente alla **densità** molto più elevata dei liquidi rispetto ai gas (di almeno 1000 volte), che rende il movimento delle molecole molto più difficoltoso.
#### Relazione di Stokes-Einstein
Una delle correlazioni più semplici e comunemente usate per stimare la diffusione nei liquidi è l’equazione di **Stokes-Einstein**. Essa mette in relazione il coefficiente di diffusione $D$ con la temperatura, la viscosità del fluido e la dimensione della molecola (espressa secondo **raggio di Stokes**). La formula è: $$D = \frac{k_{B}T}{6\pi \eta R}$$Dove:.
- $k_{B}$ è la costante di Boltzmann
- $T$ è la temperatura assoluta
- $\eta$ è la viscosità dinamica del fluido
- $R$ è il raggio di Stokes della molecola. 
Da questa relazione si deduce che:
- **All’aumentare della temperatura**, la diffusività aumenta, poiché cresce l’energia cinetica delle molecole.
- **All’aumentare della viscosità**, la diffusività diminuisce, perché il fluido oppone maggiore resistenza al moto.
- **All’aumentare della dimensione della molecola**, la diffusività diminuisce, poiché molecole più grandi si muovono più lentamente.
#### Confronto tra acqua e plasma
Supponiamo di voler stimare il coefficiente di diffusione dell’ossigeno in **acqua** e in **plasma**. Quale dei due casi presenterà un valore maggiore?
Riferendoci alla formula di Stokes-Einstein, possiamo notare che il coefficiente di diffusione è **inversamente proporzionale alla viscosità**. Poiché la **viscosità del plasma è maggiore** rispetto a quella dell’acqua, il coefficiente di diffusione dell’ossigeno sarà **più piccolo nel plasma**.
Quindi: $$\eta_{\text{plasma}} > \eta_{\text{acqua}} \Rightarrow D_{\text{plasma}} < D_{\text{acqua}}$$Questo tipo di ragionamento è essenziale per stimare correttamente i valori di diffusione, specialmente quando non si dispone di dati sperimentali diretti. In questi casi, è possibile ricorrere a **tabelle** fornite nella letteratura, oppure usare le **correlazioni empiriche** disponibili.
#### Ruolo della polarità
Un altro fattore che può influenzare la diffusione è la **polarità** del soluto. Tuttavia, questo parametro diventa particolarmente rilevante quando la molecola deve **attraversare una barriera**, come una membrana cellulare. In tali casi, la polarità influenza la permeabilità e la capacità della molecola di attraversare ambienti con diversa composizione chimica. Affronteremo questo argomento più avanti.
#### Stima del raggio di Stokes e considerazioni strutturali
Il **raggio di Stokes** non dipende direttamente dal peso molecolare, ma dalla **dimensione effettiva** della molecola nel mezzo. Questo parametro è particolarmente importante per stimare la diffusione quando si ha a che fare con molecole di cui non si conosce direttamente $D$. 
Nel caso delle **proteine**, come ad esempio **albumine** o **fibrinogeno**, la stima del raggio di Stokes diventa più complicata. Le proteine non sono sferiche e, in certe condizioni (come sotto sforzo di taglio), possono **cambiare forma**. Questo fenomeno rende difficile una rappresentazione accurata della loro dimensione effettiva.
Tuttavia, in **assenza di informazioni più precise**, si può approssimare la proteina come una **sfera equivalente**, sapendo che ciò introduce un certo margine d’errore.
#### Molecole piccole vs molecole grandi
Le correlazioni empiriche come quella di Stokes-Einstein sono più affidabili per molecole **piccole**, che mantengono una struttura definita anche durante il moto. Al contrario, le **molecole grandi**, come le proteine complesse, soffrono di limitazioni dovute alla **flessibilità strutturale** e alla **variabilità della forma**, che possono alterarsi con il flusso e le condizioni esterne.
Pertanto, mentre le molecole piccole possono essere trattate con modelli semplici e stabili, le molecole grandi richiedono **approcci più avanzati** o **dati sperimentali diretti** per ottenere stime affidabili del coefficiente di diffusione.
### Validità della correlazione e interpretazione dei diagrammi logaritmici
Le correlazioni usate per stimare il coefficiente di diffusione sono affidabili solo **entro certi limiti dimensionali**. I dati sperimentali, rappresentati nei diagrammi che trovate nei testi o nelle diapositive, sono validi per molecole con **peso molecolare relativamente basso**.
Un aspetto importante da tenere presente è che questi grafici sono **diagrammi logaritmici-logaritmici**, quindi sia l’asse del logaritmo del coefficiente di diffusione che quello del logaritmo del peso molecolare sono su scala logaritmica. In tali grafici, le decadi (cioè i passaggi da 10ⁿ a 10ⁿ⁺¹) sono **equispaziate**, ma **la variazione è maggiore nei primi intervalli**. Ad esempio, la variazione tra log(1) e log(2) è più significativa, in termini relativi, rispetto a quella tra log(100) e log(200).
Questa attenzione è fondamentale per **non fraintendere i valori** quando si leggono o si estrapolano dati da questi diagrammi.
#### Pendenza della correlazione e stima del coefficiente di diffusione
Quando si rappresenta graficamente il **logaritmo del coefficiente di diffusione** in funzione del **logaritmo del peso molecolare**, i dati seguono un andamento lineare con una **pendenza di circa −** $\frac{1}{3}$. Questo significa che: $$\log(D) \propto -\frac{1}{3} \log(M) \quad \Rightarrow \quad D \propto M^{-1/3}$$Questa relazione può essere sfruttata per stimare $D$ di una molecola di peso molecolare noto, a partire da un’altra molecola per cui si conosce già il coefficiente di diffusione. Si tratta quindi di una **correlazione empirica utile in assenza di dati sperimentali diretti**.
##### Esempio di lettura del diagramma
Un esempio spesso discusso riguarda l'interpretazione di un coefficiente di diffusione letto dal grafico come $0.3 \times 10^5$. Qui il valore effettivo è: $$D = 3 \cdot 10^4$$Ricordate che in scala logaritmica, spostarsi di una decade (ad esempio da $10^5$ a $10^6$) significa **moltiplicare per 10**. Un errore frequente è scambiare il valore "0,3" come coefficiente diretto anziché come moltiplicatore all’interno di una potenza di 10.
#### Costante di Boltzmann e relazioni termodinamiche
Un’altra informazione utile per le relazioni che coinvolgono la diffusione è la **costante di Boltzmann** $k_{B}$, che può essere calcolata come rapporto tra la **costante universale dei gas** $R$ e **numero di Avogadro** $N_{A}$: $$k_{B} = \frac{R}{N_{A}}$$Questi valori sono riportati in quasi tutte le tabelle scientifiche:
- $R \approx 8.314 \frac{J}{\text{mol} \cdot K}$
- $N_{A} \approx 6.022 \times 10^{23} \text{mol}^{-1}$
Ricordare questi valori aiuta a non doverli cercare ogni volta e a comprendere meglio la base delle relazioni fisiche coinvolte.
#### Molecole grandi: proteine e polisaccaridi
Quando si ha a che fare con **molecole di grandi dimensioni**, come **proteine** o **polisaccaridi**, non è più possibile utilizzare la correlazione con esponente $-\frac{1}{3}$. Queste molecole richiedono **modelli differenti**, adatti alle loro caratteristiche strutturali.
##### Per le proteine
Esiste una relazione specifica che mantiene l’andamento **inversamente proporzionale** tra coefficiente di diffusione e peso molecolare, ma con un'espressione modificata. Questi modelli sono validi fino a **peso molecolare dell’ordine di** $10^6$. Le proteine, inoltre, hanno **conformazioni ben definite** che tendono a mantenersi anche in soluzione. 
##### Per i polisaccaridi (es. destrani)
I destrani e altri polisaccaridi assumono invece **forme meno rigide** (a bastoncino), e ciò influisce sulla loro diffusione. In questi casi, la correlazione più adatta ha una **dipendenza più forte dal peso molecolare**: $$D \propto M ^{-0.48}$$Questo significa che, a parità di massa, **i polisaccaridi diffondono più lentamente** delle proteine, in quanto sono più idratati e strutturalmente meno compatti.
#### Dipendenza dalla viscosità a temperatura
Non va mai dimenticata la dipendenza del coefficiente di diffusione anche dalla **viscosità** del fluido, come indicato nella **relazione di Stokes-Einstein**: $$D = \frac{k_{B}T}{6 \pi \eta R}$$In questa relazione, la **temperatura $T$** compare al numeratore, mentre la **viscosità $\eta$** è al denominatore. Tuttavia, poiché anche la viscosità **varia con la temperatura**, l’andamento complessivo non è semplicemente lineare. In particolare:
- Se la temperatura aumenta, la viscosità tende a **diminuire**.
- Quindi, l’effetto complessivo è un **aumento della diffusività** con la temperatura, più marcato di quanto indicherebbe solo il termine $T$.
#### Correzione della diffusività per la variazione di viscosità con la temperatura
Quando si stima la diffusività di una specie in un fluido, è fondamentale tener conto della dipendenza della viscosità dalla temperatura. Tale dipendenza influisce direttamente sulla stima della diffusione, specialmente nei progetti di trasporto di massa.
Un diagramma precedentemente mostrato, rappresentato in scala semi-logaritmica (ovvero con l’asse del coefficiente di diffusione su scala logaritmica rispetto al peso molecolare su scala lineare), mostra che l’andamento non è più lineare come ci si aspetterebbe. Questa deformazione del grafico riflette la complessità del sistema analizzato.
#### Caso dell'ossigeno nei fluidi biologici
L’ossigeno è una delle molecole di riferimento più comuni per l’analisi del trasporto molecolare nei fluidi biologici, soprattutto per applicazioni mediche. Per comprendere quanto rapidamente l'ossigeno si diffonda in un fluido, è utile considerare le tabelle che riportano i valori del coefficiente di diffusione in presenza di diversi soluti.
Quando nel fluido sono presenti elettroliti, essi agiscono da ostacolo alla diffusione dell'ossigeno, aumentandone la resistenza al movimento. All’aumentare della concentrazione di elettroliti, si osserva una riduzione del coefficiente di diffusione, perché le molecole di ossigeno incontrano più ostacoli nel loro percorso.
Aggiungendo proteine al fluido (come avviene nel plasma), si osserva un’ulteriore diminuzione del coefficiente di diffusione. Infine, nel sangue, l'introduzione delle cellule contribuisce a una significativa caduta della diffusività dell'ossigeno, fino a un 25% circa. Questo avviene perché l’ossigeno non solo viene ostacolato dalle cellule, ma può anche penetrare al loro interno, dove la mobilità è molto più ridotta. Tale trattenimento dell’ossigeno all’interno delle cellule si manifesta come un ulteriore rallentamento del trasporto molecolare.
### Equazione del bilancio di materia in condizioni stazionarie
Passiamo ora alla formulazione matematica del fenomeno diffusivo. Consideriamo un soluto che diffonde in condizioni **stazionarie**, in un **mezzo omogeneo**, e in **assenza di generazione o reazione chimica**. Il soluto si muove unicamente per diffusione molecolare.
In queste condizioni, l’equazione di bilancio di materia è: $$D_j \frac{d^2 C_j}{dz^2} = \frac{dC_j}{dt}$$Dove:
- $D_{j}$ è il coefficiente di diffusione del soluto $j$
- $C_{j}$ è la concentrazione del soluto
- $z$ è la coordinata spaziale lungo la direzione di diffusione
- $t$ è il tempo
Fisicamente, questa equazione rappresenta un **bilancio di flusso netto**: la variazione del flusso dovuta alla diffusione (il termine a sinistra) è bilanciata dall'accumulo (o dalla deplezione) del soluto nel volume di controllo (il termine a destra).
#### Tempo di diffusione e distanza percorsa
Una domanda interessante da porsi è: _data una distanza fissa, quanto tempo impiega una molecola a percorrerla esclusivamente per diffusione?_
Alternativamente, possiamo chiederci: _dopo un certo tempo, quanto si sarà spostata mediamente una molecola?_
Queste domande sono fondamentali per stimare **ordini di grandezza** nel trasporto diffusivo. La risposta si può ottenere, in prima approssimazione, usando una relazione semplificata che lega la distanza $L$ percorsa alla diffusività $D$ e al tempo $t$: $$t \approx \frac{L^2}{D}$$Questa relazione fornisce una stima utile del tempo necessario per la diffusione su una distanza $L$.
### Analisi dimensionale dell'equazione di bilancio
Per comprendere meglio l’importanza relativa dei termini presenti nell’equazione di bilancio, possiamo effettuare un'**analisi dimensionale**. Questo consiste nel riscrivere l’equazione utilizzando **grandezze adimensionali**, ottenute dividendo ciascuna variabile per il suo valore caratteristico massimo.
Ad esempio, per la concentrazione $C_{j}$, si può definire una concentrazione adimensionale $\theta$ come: $$\theta = \frac{C_j}{C_{j,\text{max}}}$$Analogamente, si può adimensionalizzare lo spazio e il tempo, ottenendo un’equazione più generale che mette in evidenza il contributo relativo di ciascun termine e permette di fare confronti tra sistemi diversi.
Questa procedura è fondamentale nella modellazione del trasporto nei sistemi biologici e ingegneristici, perché consente di ridurre la complessità del problema e concentrarsi sui parametri chiave che ne determinano il comportamento.
#### Definizione di variabili adimensionali
Per facilitare l’analisi dei fenomeni di trasporto, in particolare della diffusione, si introduce una **concentrazione adimensionale**. Questa è definita come: $$C_{j}^* = \frac{C_{j}}{C_{0}}$$Dove:
- $C_{j}$: è la concentrazione assoluta della specie
- $C_{0}$ è un valore di riferimento, tipicamente scelto come la **massima concentrazione** nel sistema (ad esempio, la concentrazione all'ingresso)
Questa scelta permette di normalizzare la concentrazione: mentre la concentrazione assoluta può assumere qualsiasi valore (molare, millimolare, nanomolare, ecc.), la concentrazione adimensionale varia **tra 0 e 1**. Quindi, il suo ordine di grandezza sarà al massimo 1.
#### Adimensionalizzazione della variabile spaziale
Procediamo in modo analogo con la variabile spaziale $z$, definendo una variabile spaziale adimensionale. $$z^* = \frac{z}{L}$$dove $L$ è una lunghezza caratteristica del sistema, ovvero la massima distanza su cui la specie può diffondere. Mentre $z$ può variare da nanometri a metri, $z^*$ varierà sempre tra 0 e 1.
#### Adimensionalizzazione del tempo
Per quanto riguarda il tempo, introduciamo una **variabile adimensionale del tempo**: $$t^* = \frac{t}{\tau}$$Dove $\tau$ è il **tempo caratteristico della diffusione** della specie nel mezzo, su una distanza $L$. Questo tempo non è ancora noto, ma può essere stimato più avanti in funzione degli altri parametri del sistema. Questa adimensionalizzazione ci permette di confrontare dinamiche senza conoscere esattamente la scala temporale assoluta.
#### Vantaggi dell'analisi dimensionale
Sostituendo tutte le variabili con le loro versioni adimensionali, possiamo riscrivere l’equazione del bilancio di materia in forma più semplice e confrontabile. Supponiamo che la concentrazione adimensionale sia data da: $$C_j = C_0 \cdot C_j^*$$e che, analogamente: $$\begin{align} z = L \cdot z^* \\ t = \tau \cdot t^* \end{align}$$Sostituendo queste relazioni nell'equazione originale di diffusione: $$D_j \frac{\partial^2 C_j}{\partial z^2} = \frac{\partial C_j}{\partial t} $$Diventa: $$D_j \frac{\partial^2 (C_0 C_j^*)}{\partial (L z^*)^2} = \frac{\partial (C_0 C_j^*)}{\partial (\tau t^*)}$$Poiché $C_{0}$ è una costante, la si può portare fuori dalle derivate: $$C_0 D_j \cdot \frac{1}{L^2} \cdot \frac{\partial^2 C_j^*}{\partial z^{*2}} = C_0 \cdot \frac{1}{\tau} \cdot \frac{\partial C_j^*}{\partial t^*}$$Dividendo ambo i lati per $C_{0}$, otteniamo: $$D_j \cdot \frac{1}{L^2} \cdot \frac{\partial^2 C_j^*}{\partial z^{*2}} = \frac{1}{\tau} \cdot \frac{\partial C_j^*}{\partial t^*}$$Infine, riorganizzando: $$\frac{\partial C_j^*}{\partial t^*} = \left( \frac{D_j \tau}{L^2} \right) \cdot \frac{\partial^2 C_j^*}{\partial z^{*2}}$$
### Interpretazione del termine adimensionale
Il termine tra parentesi: $$\frac{D_{j} \tau}{L^2}$$è adimensionale, e rappresenta l’importanza relativa tra il tempo caratteristico $\tau$ e la scala di diffusione fissata dalla lunghezza $L$ e dalla diffusività $D_{j}$. Se vogliamo che il coefficiente davanti alla derivata spaziale sia 1 (per semplificare ulteriormente l'equazione), possiamo scegliere. $$\tau = \frac{L^2}{D_{j}}$$Questo ci fornisce una **stima del tempo caratteristico** necessario affinché la specie diffonda su una distanza $L$.
#### Coerenza nell'adimensionalizzazione
Quando adimensionalizziamo un’equazione (come quella di bilancio di materia), non stiamo commettendo alcun abuso, a patto che le quantità introdotte **non siano nulle**. Questo perché stiamo solo trasformando la forma delle grandezze senza modificare la **relazione funzionale** tra esse.
Per esempio, possiamo moltiplicare e dividere entrambi i membri di un’equazione per una stessa grandezza (come $\bar{T}$, un tempo caratteristico) senza alterarne il significato. Quello che otteniamo è un'equazione formalmente diversa, ma **funzionalmente equivalente**, che ci aiuta a identificare termini significativi e a valutarne l’ordine di grandezza.
#### Gruppo adimensionale
Consideriamo l’equazione di bilancio della materia nella forma adimensionalizzata. Se moltiplichiamo entrambi i lati per $\bar{T}$, otteniamo: $$D_j \cdot \frac{1}{L^2} \cdot \bar{T} \cdot \frac{\partial^2 C_j^*}{\partial z^{*2}} = \frac{\partial C_j^*}{\partial t^*}$$Possiamo ora definire il **gruppo adimensionale**: $$\frac{D_j \bar{T}}{L^2}$$Questo gruppo rappresenta l’**ordine di grandezza del secondo termine** e ci dice quanto pesano i fenomeni diffusivi rispetto alla scala temporale che abbiamo scelto. Se in un futuro aggiungeremo più termini (ad esempio, trasporto convettivo oltre che diffusivo), potremo **valutare l’importanza relativa** di ciascuno e decidere se è lecito trascurarne uno.
#### Condizioni di confronto tra termini
Attenzione: **non possiamo trascurare arbitrariamente un termine**. Per esempio, non possiamo porre uguale a zero l’accumulo se non è giustificato dal problema fisico. L’equazione di bilancio di materia non dice “l’accumulo è nullo”, bensì: $$\text{flusso netto} = \text{accumulo}$$Quindi, anche quando vogliamo semplificare, dobbiamo farlo in modo coerente: possiamo moltiplicare e dividere per una stessa quantità (diversa da zero), ma **mai annullare artificiosamente un termine**, perché significherebbe cambiare il fenomeno che stiamo descrivendo.
#### Interpretazione fisica del tempo caratteristico
Supponiamo ora di voler stimare **quanto tempo impiega una molecola a diffondere** su una distanza $L$. A partire dalla diffusività $D_{j}$, possiamo definire un **tempo caratteristico**: $$\bar{T} = \frac{L^2}{D_{j}}$$Questo rappresenta un **tempo di diffusione**. Al contrario, fissando un tempo $T$, possiamo ricavare la **distanza percorsa** da una molecola per diffusione come: $$L \approx \sqrt{ D_{j} T }$$Per una stima più precisa si può usare: $$L \approx \sqrt{ 2 D_{j}  T} $$
#### Approssimazione sugli ordini di grandezza
Quando si lavora sugli **ordini di grandezza**, non è necessario essere perfettamente precisi. Se usiamo: $$L \approx \sqrt{ D_{j} T }$$anziché $$L \approx \sqrt{ 2 D_{j} T }$$Stiamo introducendo un'**approssimazione del 40%**, poichè $\sqrt{ 2 } \approx 1.41$. Questa differenza può essere trascurabile in molte applicazioni, specialmente quando stiamo solo cercando un valore indicativo. Ad esempio:
- Se il tempo stimato è di 10 secondi,
- con l’approssimazione, otteniamo un errore di circa 4 secondi.
In questo contesto, è una stima accettabile.
#### Confronto tra diffusione e convezione
Nel caso in cui siano presenti **sia diffusione che convezione**, l’equazione del bilancio diventa più complessa: $$\text{velocità diffusiva} + \text{velocità convettiva} = Q_{\text{totale}}$$Qui possiamo confrontare i due contributi. Se uno dei due è di **ordine di grandezza molto minore** rispetto all’altro, può essere trascurato **solo se questo confronto è fondato** e coerente. Tuttavia, **non si può porre un termine a zero** se non c’è una giustificazione fisica. Il confronto tra termini può essere fatto solo se **sono dello stesso ordine di grandezza**: altrimenti, la semplificazione diventa arbitraria e altera il significato dell’equazione.
#### Approssimazioni e ordine di grandezza nel mondo reale
Un'approssimazione del **40%** può sembrare elevata, ma nel contesto degli **ordini di grandezza**, essa è del tutto accettabile. Saper che un certo processo avviene nell’ordine del **secondo** – piuttosto che in minuti o millisecondi – è già una stima significativa.
Nel mondo reale, soprattutto in ambito clinico o biologico, le misure variano naturalmente di un **20–25%** a causa delle differenze fisiologiche tra individui, stili di vita, condizioni corporee. Pertanto, è importante **abituarsi a lavorare con margini di incertezza** e ad accettare che una precisione assoluta spesso non sia necessaria né realistica.
#### Diffusività come rapporto tra area e tempo
Ricordiamo che la **diffusività** ha dimensioni fisiche pari a: $$[D] = \frac{L^2}{T}$$Ovvero, una **superficie (area) per unità di tempo**. Questo significa che, dato un certo tempo, la diffusività indica **l’area entro cui una molecola può diffondersi**. Viceversa, dato uno spazio (lunghezza), si può ricavare un tempo caratteristico.
Questa riflessione permette di legare direttamente le grandezze osservabili alla formulazione dell’equazione di bilancio della materia, dando un significato fisico alle lunghezze caratteristiche dei problemi di diffusione.
#### Scegliere la lunghezza caratteristica
La **lunghezza caratteristica** è un parametro fondamentale per descrivere un processo diffusivo. Se si conosce solo la diffusività (un’area divisa per tempo), ci si può chiedere: _quale lunghezza bisogna usare per caratterizzare il sistema?_
L’analisi attraverso il bilancio di materia aiuta a rispondere a questa domanda. Consideriamo alcuni esempi pratici.
#### Diffusione lungo direzioni diverse
Supponiamo di avere un oggetto, come una **barretta**, in cui la diffusione avviene **lungo una sola direzione** (ad esempio lungo l'asse z). Se alimentiamo la barretta con ossigeno solo da una faccia e chiudiamo tutte le altre superfici, la lunghezza caratteristica della diffusione sarà data dallo **spessore** della barretta nella direzione del flusso.
Ma se l'ossigeno viene somministrato da **entrambe le facce opposte**, esponendo quindi la barretta a concentrazioni uguali di ossigeno su entrambi i lati, la **distanza massima** su cui può avvenire il trasporto sarà: $$\frac{L}{2}$$ovvero la **metà dello spessore**.
#### Simmetria e profilo di concentrazione
Questa dimezzamento della lunghezza è legata alla **simmetria** del sistema. Nel punto centrale della barretta, il **profilo di concentrazione** presenta un **massimo o un minimo**, a seconda della configurazione.
Dal punto di vista matematico, in corrispondenza del punto di simmetria, la derivata prima della concentrazione rispetto alla direzione del flusso (ad esempio $z$) è nulla: $$\left. \frac{dC}{dz} \right|_{z = z_{\text{asse}}} = 0$$Secondo la **prima legge di Fick**, il flusso diffusivo è proporzionale alla derivata della concentrazione: $$J = -D \frac{dC}{dz}$$Quindi, se la derivata è nulla, anche il **flusso è nullo**: $$J = 0$$.
##### Significato di flusso nullo
Un flusso nullo nel punto centrale significa che **la materia non passa oltre quel punto**. Questo avviene perché le due porzioni della barretta (a destra e a sinistra dell’asse) **contribuiscono con flussi opposti**, che si **annullano a vicenda**. Il risultato è che in quel punto il **flusso netto è zero**, confermando l’esistenza di una simmetria nel sistema.
Questo tipo di considerazione, che unisce **fisica e matematica**, è utile per interpretare correttamente i profili di concentrazione e per impostare correttamente le condizioni al contorno nei problemi reali di trasporto.
#### Trasporto convettivo e diffusivo in un mezzo omogeneo
In un **mezzo omogeneo**, un **soluto** può essere trasportato tramite **convezione**: ciò significa che esso si muove **insieme al fluido** che lo contiene, attraverso un **trasporto netto di massa**. Questo accade, ad esempio, quando il fluido scorre in una conduttura e trasporta con sé le specie chimiche disciolte.
Al contrario, se il fluido è **in quiete** (cioè stagnante), il trasporto del soluto avviene unicamente tramite **diffusione molecolare**, senza alcun movimento macroscopico del fluido stesso.
#### Esempio: profilo di concentrazione lungo un tubo
Riflettiamo ora su un esempio classico: la variazione della concentrazione di una specie lungo un **tubo** in cui scorre un fluido contenente un reagente. In una delle prime analisi viste a lezione, è stato osservato come la concentrazione del soluto lungo il tubo decresca nel tempo secondo una **legge del primo ordine**, ovvero in maniera **esponenziale**: $$C(z) = C_{0} e^{-kz}$$Dove 
- $C(z)$ è la concentrazione alla posizione $z$
- $C_{0}$ è la concentrazione all'ingresso del tubo
- $k$ è una costante di decadimento associata a reazione chimica.
#### Sovrapposizione tra convezione e diffusione
Se il fluido che scorre nel tubo contiene una specie chimica che **reagisce**, il profilo di concentrazione lungo il tubo presenterà valori **più alti in prossimità dell’ingresso** e **più bassi verso l’uscita**. Questo indica la presenza di un **gradiente di concentrazione**.
Quando una molecola è caratterizzata da una sufficiente **mobilità** nel fluido, a questo trasporto per convezione si **sovrappone un trasporto per diffusione**. La diffusione avviene **in direzione opposta al gradiente di concentrazione**, e accelera il movimento netto delle molecole.
Quindi, il trasporto effettivo non è più soltanto convettivo, ma include anche un contributo **diffusivo**. In termini pratici, se ci si muove lungo l’asse del tubo (ad esempio in direzione $z$), e si osserva una sezione alla volta, si noterà che la **concentrazione non è uniforme**, proprio a causa di trasporto diffusivo. 
#### Velocità di trasporto: relativa o assoluta?
Nel caso in cui il fluido sia **fermo**, il **trasporto totale** coincide con il trasporto diffusivo. La **velocità del trasporto** è quindi misurata rispetto a un **sistema di riferimento inerziale**, come un osservatore fermo all’esterno.
Quando invece il fluido **si muove**, le molecole del soluto si spostano sia perché sono trascinate dal fluido (convezione), sia perché diffondono a causa del gradiente di concentrazione. In questo caso, la velocità del trasporto diffusivo è **relativa** rispetto alla velocità media del fluido.
In formule: $$\vec{J} = \vec{J}_{\text{conv}} + \vec{J}_{\text{diff}}$$
Dove:
- $\vec{J}$ è il flusso totale di materia
- $\vec{J}_{\text{conv}} = C \vec{v}$ è il contributo convettivo (con $\vec{v}$ velocità del fluido)
- $\vec{J_{\text{diff}}} = -D \nabla C$ è il contributo diffusivo (secondo Fick)
##### Interpretazione tramite riferimento relativo
Questa distinzione tra velocità assoluta e relativa si può comprendere con un’analogia: immaginate un **treno in movimento**. Se un passeggero si muove all’interno del treno, la sua velocità rispetto al treno è **relativa**. Tuttavia, per un osservatore esterno, la sua velocità effettiva è la **somma** della velocità del treno e della velocità relativa nel treno.
Allo stesso modo, le **molecole di soluto** vengono trasportate:
- dal **movimento del fluido** (come il treno),
- e contemporaneamente si **diffondono nel fluido stesso** (come il passeggero che cammina nel treno).
La **velocità assoluta** del trasporto è la somma dei due contributi.
#### Simboli e significato fisico del flusso $\vec{J}$
Quando si imposta il **bilancio di materia**, si usa il simbolo $\vec{J}$ per indicare il **flusso di materia**. Se il mezzo è stagnante, $\vec{J}$ rappresenta **esclusivamente il flusso diffusivo**. In questo caso, la **velocità di trasporto** è netta e riferita a un **sistema di riferimento fisso** (inerziale).
In presenza di **movimento del fluido**, il simbolo $\vec{J}$ rappresenta la **somma** dei due meccanismi: diffusione e convezione. E' importante, quindi, distinguere: 
- $\vec{J}$: flusso totale
- $\vec{J}_{\text{diffusione}}$: diffusione
- $\vec{J}_{\text{conv}}$: convezione.
#### Significato della legge di Fick
La Legge di Fick **non** descrive la velocità assoluta con cui le molecole si spostano rispetto a un sistema di riferimento inerziale. Piuttosto, essa indica la velocità con cui le molecole si muovono a causa del **trasporto molecolare**, cioè per effetto della diffusione promossa da un **gradiente di concentrazione**.
Se, nel frattempo, le molecole vengono anche **trascinate dal fluido**, allora il loro spostamento effettivo sarà la somma di due contributi:
- uno dovuto alla **convezione**, ossia lo spostamento del fluido stesso;
- uno dovuto alla **diffusione**, in risposta al gradiente di concentrazione.
In questo caso, la velocità complessiva con cui le molecole si muovono è la somma di quella dovuta alla convezione e quella dovuta alla diffusione.
##### Definizione dei flussi: N e J
Per descrivere il trasporto totale, si introduce il simbolo $N$, che rappresenta il **flusso di moli per unità di superficie e per unità di tempo**, riferito a un sistema di riferimento **inerziale**.
Al contrario, il simbolo $J$ viene utilizzato per indicare il **flusso molecolare** dovuto **solo alla diffusione**, riferito a un sistema di riferimento **che si muove con il fluido**, ovvero un sistema che osserva solo il contributo diffusivo, trascurando quello convettivo.
Pertanto, la differenza tra $N$ e $J$ è che:
- $N$ include sia il contributo **convettivo** sia quello **diffusivo**;
- $J$ include **solo** il contributo **diffusivo**, rispetto al fluido in movimento.
##### La scelta del sistema di riferimento
Nel formulare le equazioni di bilancio, possiamo scegliere tra due approcci:
- **euleriano**, in cui l'osservatore è fisso nello spazio e osserva il fluido che scorre;
- **lagrangiano**, in cui l'osservatore si muove con il fluido e quindi vede solo il trasporto molecolare.
Nel caso di flussi convettivi, è preferibile l’approccio **euleriano**, poiché ci permette di osservare entrambi i contributi al trasporto.
Perciò, se in alcune formule troviamo scritto $J$ e in altre $N$, non dobbiamo confonderci: in linea di principio si dovrebbe usare sempre $N$, ma talvolta si usa $J$ per evidenziare che il trasporto in questione è **esclusivamente diffusivo** (secondo la Legge di Fick).
#### Bilancio di materia con convezione e diffusione
Quando un soluto è soggetto **simultaneamente** a trasporto per **convezione** e per **diffusione**, il flusso totale sarà la **somma** dei due contributi. Quindi: $$N = c \cdot v + J$$Dove:
- $c$ è la concentrazione del soluto
- $v$ è la velocità del fluido (contributo convettivo)
- $J$ è il flusso diffusivo, dato dalla legge di Fick $$J = -D \frac{dc}{dz}$$
Sommando i due termini, otteniamo l'espressione del flusso totale: $$C \cdot v - D \frac{dc}{dz} = N$$Questa somma non è arbitraria, ma riflette una **reale sovrapposizione di meccanismi di trasporto**. È quindi fondamentale comprendere **perché** li stiamo sommando: perché entrambi i fenomeni si manifestano contemporaneamente.
#### Bilancio di materia nel tubo
Supponiamo ora di voler scrivere l’equazione del bilancio di materia per un fluido che scorre all’interno di un **tubo**, lungo l’asse $z$. La concentrazione del soluto varia solo lungo questa direzione (problema unidimensionale).
Per farlo:
- definiamo un **volume di controllo differenziale** lungo $z$, con sezione trasversale costante $A$ e spessore infinitesimo $\Delta z$;
- supponiamo che, a causa della turbolenza o di un'efficace miscelazione, la **concentrazione sia uniforme** in ogni sezione trasversale.
Il volume del nostro elemento di controllo sarà: $$\Delta V = A \cdot \Delta z$$
#### Equazione differenziale di bilancio
Il bilancio di materia afferma che la variazione di massa all’interno del volume di controllo è uguale alla **differenza tra flusso entrante e uscente**, al netto di eventuali reazioni chimiche.
Dividendo per $A \cdot \Delta z$ e passando al limite per $\Delta z \to 0$, otteniamo: $$\frac{\partial N}{\partial z} + r = \frac{\partial c}{\partial t}$$Dove:
- $N$: flusso totale del soluto (convezione + diffusione)
- $r$ è il termine di **reazione chimica** (negativo se il soluto viene consumato),
- $\frac{\partial c}{\partial t}$ è il termine di **accumulo** (che si annulla in condizioni stazionarie).
In condizioni **stazionarie** e senza reazioni, si ha: $$\frac{\partial N}{\partial z} = 0 \Rightarrow N = \text{costante lungo }z$$Nel caso generale, usando espressione di $N$ trovata prima: $$\frac{\partial}{\partial z}\left( C \cdot v -D \frac{dc}{dz} \right) + r =  \frac{\partial C}{\partial t}$$
#### Caso limite: solo trasporto convettivo
Nel caso in cui il trasporto sia **puramente convettivo**, il termine diffusivo $J$ si annulla, quindi: $$N = C \cdot v$$In questo caso, il profilo di concentrazione varia solo a causa della **convezione**, e la forma dell’equazione di bilancio si semplifica.
#### Espansioni di bilancio di materiale e contributi al trasporto
L'equazione di bilancio di materia rimane formalmente invariata anche quando si considerano contemporaneamente il trasporto convettivo e quello diffusivo. La differenza, rispetto ai casi precedenti, risiede nel modo in cui viene definito il flusso: ora è necessario tenere conto sia del contributo convettivo che di quello diffusivo.
Quando si inseriscono questi due contributi nell'equazione, la derivata spaziale del flusso totale si scompone in due termini distinti, applicando la proprietà distributiva della derivata. Si ottiene quindi: $$\frac{d}{dz}(N) = \frac{d}{dz}(N_{\text{convettivo}}) + \frac{d}{dz}(N_{\text{diffusivo}})$$Assumendo che il coefficiente di diffusione $D$ sia costante lungo la direzione $z$ (quindi indipendente dalla concentrazione), lo si può portare fuori dal segno di derivata. Inoltre, si suppone che il tubo abbia una sezione costante.
#### Ipotesi semplificate e formulazione dell'equazione stazionaria
L’equazione di continuità, in presenza di sezione costante, implica che densità e velocità siano anch'esse costanti e non variino lungo l’asse $z$. In questo caso, si possono portare fuori dalla derivata, ottenendo una forma semplificata dell’equazione di bilancio.
Nel caso in cui si analizzi un processo a **stato stazionario**, il termine di accumulo scompare. Le derivate parziali rispetto al tempo diventano nulle e quelle rispetto allo spazio si riducono a derivate ordinarie. Si ottiene così: $$\frac{d}{dz}(N_{\text{convettivo}} + N_{\text{diffusivo}}) + r = 0$$Dove $r$ rappresenta la velocità di reazione. Se la reazione è assente, ovvero $r = 0$, anche questo termine può essere eliminato.
#### Condizioni per la dominanza di convettivo o diffusivo
Per determinare quale tra i due contributi – convettivo o diffusivo – può essere trascurato, si deve confrontarne l’ordine di grandezza. Come già visto in casi precedenti, è utile riscrivere l’equazione in forma adimensionale.
Definendo variabili adimensionali per concentrazione e lunghezza (ad esempio $C^* = \frac{C}{C_{0}}$ e $z^* = \frac{z}{L}$), le derivate diventano numeri puri, e i coefficienti che le precedono rappresentano **numeri adimensionali**. Questi parametri permettono di stimare quale fenomeno domina.
#### Trasporto puramente convettivo e diffusivo
Nel caso limite di **trasporto puramente convettivo**, la velocità di trasporto convettivo deve essere molto maggiore di quella diffusiva. Si ha: $$v\gg \frac{D}{L}$$In questo scenario, il trasporto è dominato dal movimento netto del fluido. Si possono modellare i sistemi come **reattori ideali a pistone** (PFR), dove il fluido scorre senza mescolamento radiale.
Al contrario, se il **trasporto diffusivo** è significativamente più veloce, ad esempio in presenza di gas o fluidi con alta mobilità molecolare, la diffusione tende a **uniformare le concentrazioni** eliminando i gradienti. In tal caso: $$\frac{D}{L} \gg v$$Questa situazione si verifica, ad esempio, nel trasporto di ossigeno in aria, dove il coefficiente di diffusione è molto elevato rispetto alla velocità del fluido.
#### Interpretazione fisica del trasporto diffusivo dominante
Quando la diffusione è dominante, agisce per ridurre o eliminare i gradienti di concentrazione. In questo contesto, il comportamento del sistema è assimilabile a quello di un **reattore perfettamente miscelato** (CSTR). La diffusione agisce come se fosse presente un miscelatore interno, rendendo le concentrazioni uniformi in tutto il volume.
Fisicamente, si può interpretare questo come una tendenza all'equilibrio, anche se l’equilibrio vero e proprio implica condizioni termodinamiche più specifiche. La diffusione, comunque, agisce in modo tale da "spianare" le variazioni di concentrazione, rendendo il sistema più omogeneo nel tempo.
#### Diffusione e uniformità delle concentrazioni
La diffusione è un meccanismo che tende a rendere **uniformi le concentrazioni** all’interno del volume di reazione. In termini fisici, è come se fosse presente un agitatore che mescola il contenuto del reattore, distribuendo omogeneamente le specie chimiche.
Un sistema con queste caratteristiche viene modellato come un **reattore perfettamente miscelato** (CSTR, Continuous Stirred Tank Reactor). Invece, quando la diffusione è trascurabile rispetto alla convezione, il sistema si comporta come un **reattore a pistone** (PFR, Plug Flow Reactor), dove non avviene mescolamento radiale.
#### Dal CSTR al PFR: ruolo della diffusione
Quando la **velocità di diffusione è molto alta**, il sistema tende al comportamento di un CSTR. Quando invece la **convezione è dominante**, il comportamento si avvicina a quello di un PFR. Nella maggior parte dei casi pratici ci si trova in una **zona intermedia**, dove entrambi i meccanismi contribuiscono al trasporto.
Per stabilire quale modello adottare, è necessario valutare la **velocità relativa** dei fenomeni di trasporto e della reazione chimica. Questo richiede un'analisi dimensionale dell’equazione di bilancio della materia.
##### Non dimensionalizzazione dell'equazione di bilancio
Per effettuare questa analisi, si parte dalla forma **dimensionale** dell’equazione di bilancio di materia, e si definiscono **variabili adimensionali**.
- La **concentrazione adimensionale** $C^*$ viene definita rispetto al valore massimo atteso, solitamente la concentrazione in ingresso $C_{0}$: $$C^* = \frac{C}{C_{0}}$$
- La **variabile spaziale adimensionale** $z^*$ è ottenuta dividendo la coordinata spaziale per la **lunghezza caratteristica del reattore** $L$: $$z^* = \frac{z}{L}$$
Sostituendo queste variabili nell’equazione di bilancio, si ottiene la forma **adimensionale** dell’equazione. Supponendo una portata costante, si può riscrivere: $$v \frac{dC}{dz} = D \frac{d^2C}{dz^2} -r(C)$$In forma adimensionale, diventa: $$\mathrm{Pe}\cdot \frac{dC^*}{dz^*} = \frac{d^2C^*}{dz^{*2}} -\phi(C^*)$$Dove:
- $\mathrm{Pe}$ è il **numero di Peclet**
- $\phi(C^*)$ è la forma adimensionale del termine di reazione. 
###### Numero di Peclet: significato fisico
Il **numero di Peclet** è un parametro adimensionale che quantifica il rapporto tra **trasporto convettivo** e **trasporto diffusivo**: $$\mathrm{Pe} = \frac{vL}{D}$$
- Quando $\mathrm{Pe} \gg 1$, la **convezione** è dominante: il trasporto avviene prevalentemente per moto del fluido, e la diffusione può essere trascurata
- Quando $\mathrm{Pe} \ll 1$, domina la **diffusione**, che tende a uniformare la concentrazione in tutto il reattore
- Quando $Pe \approx 1$, **entrambi i meccanismi devono essere considerati**
La presenza della lunghezza $L$ nel numero di Peclet evidenzia che anche la **scala del sistema** influisce sull'importanza relativa di diffusione e convezione.
#### Scelta del modello di reattore in base al numero di Peclet
Il valore di Pe consente di scegliere il modello di reattore più adatto:
- **CSTR** (reattore perfettamente miscelato): $$Pe \ll 1$$Le specie sono trasportate e mescolate rapidamente per diffusione
- **PFR** (reattore a pistone) $$Pe \gg 1$$Il trasporto è dominato dalla convezione, le concentrazioni variano lungo il reattore ma non radialmente
- **Zona intermedia** $$Pe \approx 1$$Nessuno dei due meccanismi è trascurabile
#### Adimensionalità del parametro $C^*$
La concentrazione adimensionale $C^*$, definita come: $$C^* = \frac{C}{C_{0}}$$è, per costruzione, una **quantità adimensionale**. Di conseguenza, anche ogni gruppo di parametri in cui $C^*$ compare deve essere privo di dimensioni fisiche. Questo vincolo è utile per costruire equazioni e confronti che abbiano senso fisico indipendentemente dall’unità di misura utilizzata.
#### Tempo di residenza: parametro $\tau$
Il simbolo $\tau$ rappresenta il **tempo di residenza** (detto anche _hold-up time_). È un parametro fondamentale nei bilanci di materia, in quanto misura **quanto tempo, in media, un soluto rimane all’interno del reattore**. Si tratta quindi di un **tempo caratteristico del sistema**, legato ai fenomeni di trasporto convettivo e alle proprietà del reattore stesso.
Le sue dimensioni sono quelle del tempo: $$[\tau] = T$$Il tempo di residenza può essere stimato, ad esempio, come: $$\tau = \frac{V}{Q}$$Dove:
- $V$ è il volume del reattore,
- $Q$ è la portata volumetrica del fluido
#### Costante cinetica $k$ e suo significato
Il parametro $k$ è la **costante cinetica** di una reazione chimica del **primo ordine**. Le sue dimensioni sono: $$[k] = T^{-1}$$Ciò significa che $k$ rappresenta una **velocità specifica di reazione**, ovvero il reciproco del tempo caratteristico della reazione.
#### Interpretazione del prodotto $k\tau$
Il prodotto adimensionale: $$k\tau$$rappresenta il **rapporto tra due velocità caratteristiche**:
- la **velocità con cui il fluido si muove** attraverso il reattore (relativa al tempo di permanenza),
- la **velocità con cui la reazione chimica avviene** (relativa alla costante cinetica).
In altre parole, questo parametro confronta **quanto tempo il reagente trascorre nel reattore** con il **tempo necessario affinché la reazione si completi**.
- Se $k\tau \gg 1$: la reazione è molto veloce rispetto al tempo di residenza $\rightarrow$ il sistema avrà conversioni elevate
- Se $k\tau \ll 1$: la reazione è lenta $\rightarrow$  il fluido esce prima che la reazione abbia avuto luogo in modo significativo. 
##### Importanza di $k\tau$ per il comportamento del reattore
Questo parametro sarà **centrale** nell’analisi congiunta di **trasporto fisico e reazione chimica**. A seconda del valore di $k\tau$, cambieranno i **profili di concentrazione** all'interno del reattore, influenzando conversioni, selettività e resa.
In sintesi:
- $\tau$ misura il **tempo disponibile alla reazione**
- $k$ misura la **prontezza della reazione** a consumare i reagenti
- $k \tau$ indica se la reazione riesce a procedere in modo significativo nel tempo disponibile. 
