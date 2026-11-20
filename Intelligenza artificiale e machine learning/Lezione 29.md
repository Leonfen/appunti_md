# Ricerca con profondità
Dopo aver introdotto l'algoritmo di **ricerca di profondità**, abbiamo analizzato il suo funzionamento nelle due varianti principali. La prima è la **versione standard**, che segue l’approccio tradizionale visto nelle fasi iniziali. In questa implementazione, la "portiera" (il gestore della frontiera dei nodi) è strutturata come una coda (o _villa_, come metafora), mentre l’autologazione è **ricorsiva**, un metodo che abbiamo notato essere più conciso dal punto di vista della scrittura. Tuttavia, questa forma ricorsiva ha lo svantaggio di non poter facilmente integrare strategie basate sui _first steps_ (i primi passaggi del percorso), con il rischio di non gestire correttamente situazioni in cui il controllo delle iterazioni risulta essenziale.
## Funzionalità ed efficienza delle varianti standard e ricorsiva
Abbiamo osservato che la **versione standard** dell’algoritmo è in grado di trovare una soluzione (una funzione di output valida), anche se non necessariamente **ottimale**. Lo stesso vale per la **versione ricorsiva**, che presenta un rischio ulteriore: la possibilità di finire in **loop infiniti**, ovvero cicli ricorsivi senza uscita.
Tuttavia, un vantaggio notevole della versione ricorsiva, soprattutto in termini di **complessità spaziale**, è che necessita di una quantità ridotta di memoria. In particolare, la sua **complessità spaziale è lineare**, cioè proporzionale alla profondità della ricerca: $$\mathcal O(bd)$$Dove $d$ è la profondità della soluzione. 
## Ricerca a profondità limitata
Per affrontare il problema dei loop infiniti, abbiamo introdotto l’**algoritmo di ricerca a profondità limitata**. Questo approccio prevede l’impostazione di un **limite massimo di profondità**, indicato con il parametro $L$, che rappresenta **orizzonte di ricerca**. .
Quando si raggiunge la profondità $L$, l’espansione dei nodi si arresta e i nodi a quella profondità vengono considerati **senza successori**. In questo modo, eventuali loop vengono **interrotti forzatamente** alla profondità $L$, prevenendo iterazioni infinite.
### Limiti della ricerca a profondità limitata
Sebbene questa variante risolva i problemi di loop, non è **completa**. Se la **soluzione si trova a una profondità maggiore di $L$**, l’algoritmo non la troverà. Inoltre, anche se la soluzione si trova a profondità minore di $L$, può comunque essere **non ottimale** a causa dell’orientamento della ricerca verso la profondità (depth-first), che tende a esplorare cammini lunghi prima di valutare quelli brevi.
### Influenza della conoscenza del dominio
Un possibile rimedio a queste limitazioni consiste nell’utilizzare **conoscenze specifiche del dominio del problema**. Ad esempio, nel caso di una rete di città, se poniamo $L$ pari al **numero di città**, la soluzione sarà certamente trovata, dato che il cammino ottimale non necessita di attraversare più nodi di quelli presenti. 
### Ricorsione nella ricerca a profondità limitata
Anche l’algoritmo di ricerca a profondità limitata può essere implementato in forma **ricorsiva**. L’unica differenza rispetto all’algoritmo ricorsivo precedente è l’introduzione del parametro $L$ come argomento della funzione. A ogni chiamata ricorsiva, $L$ viene **decrementato di 1**, poiché si sta scendendo di un livello nella gerarchia dell'albero di ricerca. $$\text{Ricerca Limitata}(\text{nodo}, L) \Rightarrow \text{Ricerca Limitata}(\text{figlio}, L - 1)$$Questa struttura riflette il fatto che i nodi figli operano con un orizzonte di ricerca ridotto.
### Complessità computazionale
Per quanto riguarda il **costo computazionale**, l’algoritmo eredita molte delle caratteristiche della ricerca in profondità classica. Tuttavia, la **profondità massima** non è determinata da un valore emergente ($M$, come nella ricerca classica), ma è fissata esplicitamente a $L$, cioè il limite imposto dall'algoritmo stesso
### Ricerca iterativa per profondità crescente
![[image-1087.png]]
Per superare la **non completezza** dell’algoritmo a profondità limitata, abbiamo introdotto una nuova variante: la **ricerca iterativa per profondità crescente** (_Iterative Deepening Depth-First Search_, IDDFS). Questo approccio prevede di eseguire ripetutamente l’algoritmo di profondità limitata, **aumentando progressivamente il valore di** $L$
L'idea alla base è semplice: partiamo da $L = 0$, e aumentiamo iterativamente $L$ fino a trovare la soluzione. La formulazione concettuale è la seguente: 
```
Per ogni L = 0, 1, 2, ...
    Esegui ricerca a profondità limitata con parametro L
```
Nel primo passo, con $L = 0$, si analizza solamente la **radice** dell’albero. Successivamente, si estende gradualmente l’orizzonte di ricerca, mantenendo i benefici della **ricerca in profondità** (basso utilizzo di memoria), ma garantendo anche la **completezza** tipica della **ricerca in ampiezza**.
#### Esecuzione iterativa con profondità crescente
Nel contesto dell'algoritmo **Iterative Deepening Depth-First Search (IDDFS)**, ogni esecuzione inizia dalla **radice** dell'albero di ricerca e si sviluppa con una profondità crescente. Ad esempio, per una profondità $L = 1$, l’algoritmo esplora i figli della radice mantenendo una strategia **depth-first** (in profondità). In questa fase, i nodi vengono analizzati nell’ordine in cui appaiono nei rami, ma la profondità massima raggiunta è limitata a 1.
Se $L = 2$, la procedura si ripete partendo nuovamente dalla radice, e si approfondisce fino a due livelli. Così, dopo aver esaminato i nodi di primo livello, si esplorano i loro figli, ma si interrompe ogni ramo non appena si raggiunge la profondità 2. I nodi situati a tale profondità sono trattati come terminali: non vengono generati ulteriori successori.
#### Ripartenza dalla radice e comportamento ricorsivo
Ad ogni iterazione dell’IDDFS, l’algoritmo **riparte dalla radice**, incrementando la profondità massima consentita. Se ad esempio si passa da $L=2$ a $L=3$, l’algoritmo analizza nuovamente i nodi già visti, come B e i suoi figli, e può ora discendere ulteriormente nel ramo, esplorando nodi come H, che si trovano al terzo livello.
Questa strategia mostra chiaramente la natura **ricorsiva** dell’algoritmo: ogni iterazione è una nuova esecuzione indipendente con un vincolo di profondità maggiore, fino a quando non si individua una **soluzione (goal)** o si esaurisce l’intero spazio di ricerca.
#### Termina al primo goal trovato
Un aspetto fondamentale di IDDFS è che **si interrompe non appena trova un nodo obiettivo (goal)**. Ad esempio, se $H$ è un goal e viene raggiunto durante l'esecuzione a profondità $L = 3$, l'algoritmo si arresta. Ciò implica che alcuni rami dell'albero, come quello che conduce a $C$, potrebbe non essere esplorati se non più necessari. 
Questo comportamento garantisce efficienza **in termini di tempo**, almeno nei casi in cui il goal si trova a bassa profondità.
#### Apparente inefficienza: rianalisi dei nodi
Un effetto collaterale evidente è che **la radice viene analizzata più volte**, una per ogni valore di $L$. Per esempio, la radice sarà riesaminata per $L = 0, 1, 2, 3, \dots,$ finchè non viene trovata una soluzione. Questo può sembrare inefficiente, poiché implica una **ripetizione inutile di operazioni** già svolte.
Tuttavia, tale ripetizione è una conseguenza della scelta di **non mantenere uno "explored set"**, ovvero un insieme di nodi già visitati. L’algoritmo, per ridurre l’uso di memoria, evita volutamente di memorizzare gli stati già visti.
### Strategie ricorsiva e complessità spaziale
La scelta di **non usare un explored set** è motivata dalla volontà di minimizzare il consumo di memoria. L’implementazione ricorsiva dell’IDDFS garantisce una **complessità spaziale lineare**, pari alla profondità massima $L$: $$\mathcal O(bL)$$Se invece si utilizzasse un explored set per tenere traccia dei nodi già visitati, sarebbe necessario mantenere in memoria una quantità potenzialmente molto maggiore di dati, perdendo l'efficienza spaziale che caratterizza IDDFS.
#### Analisi di completezza e ottimalità
L’algoritmo IDDFS è **completo**, cioè garantisce che, se esiste una soluzione, verrà trovata. Questo è possibile perché la profondità massima $L$ viene incrementata ad ogni iterazione. Dato che il limite $L$ cresce indefinitamente, prima o poi l’algoritmo esplorerà qualsiasi profondità necessaria per raggiungere il goal.
Inoltre, l’algoritmo è anche **ottimale**, ma **solo nel caso in cui tutte le azioni abbiano lo stesso costo**. In queste condizioni, trovare una soluzione alla **minima profondità** equivale a trovare una soluzione con **costo minimo**, esattamente come accade nella **ricerca in ampiezza (Breadth-First Search)**.
Se la profondità della soluzione ottimale è $D$, allora IDDFS la troverà esattamente all’iterazione in cui $L=D$. Questo garantisce che la **prima soluzione trovata sia la migliore possibile**, purché il costo delle azioni sia uniforme.
#### Trovare la soluzione alla profondità ottimale
L’algoritmo **IDDFS** riesce a trovare una soluzione solo quando la profondità massima consentita $L$ e la **profondità effettiva della soluzione ottimale** $D$ coincidono. Prima di quel punto, ogni esecuzione con $L < D$ non sarà in grado di raggiungere il nodo obiettivo (goal), perché l'orizzonte di ricerca è troppo limitato. 
Quindi, la **soluzione verrà trovata nell'iterazione in cui** $L = D$. Supponendo che il nodo $H$ rappresenti il goal e si trovi esattamente alla profondità $D = 3$, l'algoritmo non lo troverà nelle prime iterazioni con $L = 0, 1, 2$, ma lo individuerà solo al quarto ciclo, fermandosi immediatamente
#### Ripetizione degli stati: compromesso inefficiente
![[image-1088.png]]
Uno degli svantaggi evidenti di IDDFS è la **ripetizione delle visite agli stessi stati**. Alcuni nodi, specialmente quelli vicino alla radice, vengono analizzati più volte. Ad esempio, lo stato iniziale (la radice dell’albero) viene generato $D$ **volte**, una per ogni iterazione dell'algoritmo fino a raggiungere il livello $D$. 
In maniera simile:
- Gli **stati di profondità 1** (cioè i figli della radice) vengono generati **$D−1$** volte.
- Gli **stati di profondità 2** vengono generati **$D−2$** volte.
E così via, fino a:    
- Gli **stati di profondità $D−1$**, che vengono generati **2 volte** (penultima e ultima iterazione).
- Gli **stati a profondità $D$**, cioè quelli contenenti il goal, vengono generati **una sola volta**, nella chiamata in cui la soluzione è trovata.
#### Calcolo della complessità temporale
Supponiamo un **fattore di ramificazione** $B$, cioè ogni nodo genera $B$ figli. 
Consideriamo ora la **quantità di stati generati per profondità**, assumendo il caso peggiore (la soluzione si trova nell’ultimo nodo del livello $D$): 
- Profondità 0: $$1 \text{ stato (radice)} \times D = D$$
- Profondità 1: $$B \text{ nodi} \times (D - 1)$$
- Profondità 2: $$B^2 \text{ nodi} \times (D - 2)$$
- ...
- Profondità $D - 1$: $$B^{D - 1} \text{ nodi} \times 2$$
- Profondità $D$: $$B^D \text{ nodi} \times 1$$
La **somma complessiva del numero di stati generati** sarà quindi: $$T(D) = D + B(D - 1) + B^2(D - 2) + \dots  + B^{D - 1} \cdot 2 + B^D$$Nel **caso peggiore**, il numero di nodi generati può essere approssimato da: $$\mathcal O (B^D)$$Il termine dominante, ovvero $B^D$, rappresenta la **complessità temporale asintotica** dell’algoritmo. Anche se ci sono molte ripetizioni degli stessi nodi nei livelli superiori, il costo maggiore deriva comunque dal numero di nodi esplorati al livello $D$.
#### Efficienza spaziale a confronto
Nonostante la ripetizione degli stati, IDDFS è estremamente vantaggioso in termini di **complessità spaziale**, grazie alla sua implementazione ricorsiva che evita l'uso di una struttura dati per tracciare gli stati già visitati.
La **complessità spaziale** rimane: $$\mathcal O(bD)$$Dove $D$ è la profondità della soluzione. Questo rappresenta un compromesso accettabile in scenari dove la memoria è una risorsa critica, come spesso accade in applicazioni di **machine learning** con grandi spazi di ricerca.
#### Dominanza asintotica e crescita esponenziale
Per analizzare il comportamento asintotico dell’algoritmo **IDDFS**, dobbiamo considerare quale termine cresce più rapidamente al crescere della profondità $D$ e del fattore di ramificazione $B$ (cioè il numero medio di figli per nodo). 
Quando si analizzano espressioni composte da più termini, come: $$f(x) = x + e^x$$è evidente che, per $x \to \infty$, il termine dominante è $e^x$, poiché cresce molto più velocemente di qualunque termine polinomiale. Analogamente, in un polinomio come: $$f(x) = x^5 + 7x^3 + 2$$il termine che domina asintoticamente è $x^5$, indipendentemente dai coefficienti numerici associati agli altri termini. Questo perché il **grado del termine** determina la sua crescita all'infinito, non il suo coefficiente.
Lo stesso principio si applica all’algoritmo IDDFS. Anche se alcuni stati vengono visitati più volte (soprattutto quelli ai livelli superiori dell’albero), il termine dominante rimane: $$\mathcal O (b^d)$$Dove $d$ è la profondità della soluzione e $b$ il branching factor. Questo termine rappresenta il numero totale di stati generati a livello massimo, che domina il costo computazionale complessivo. 
#### Confronto con la ricerca in ampiezza
Nel confronto con la **ricerca in ampiezza (Breadth-First Search, BFS)**, notiamo che BFS visita ciascun nodo **una sola volta** e mantiene **tutti i nodi generati** in memoria fino alla scoperta del goal. IDDFS, invece, riesamina più volte gli stessi nodi, specialmente quelli più vicini alla radice, a causa della ripetizione delle iterazioni con profondità crescente.
Tuttavia, **asintoticamente**, sia IDDFS che BFS generano un numero di stati con lo **stesso ordine di crescita**, dominato da $b^d$. La differenza risiede nella **costante moltiplicativa**: IDDFS genera più stati totali, ma la forma nella crescita è la stessa. 
Se rappresentassimo il numero di nodi generati in funzione della profondità $d$, noteremmo che:
- La curva di IDDFS è **sempre al di sopra** di quella di BFS.
- Ma entrambe le curve **crescono con lo stesso tasso esponenziale**.
#### Efficienza della memoria: punto di forza di IDDFS
Il grande vantaggio di IDDFS non è il tempo, ma la **gestione della memoria**. A differenza di BFS, che deve mantenere in memoria **tutti i nodi esplorati** (quindi richiede memoria esponenziale), IDDFS può essere implementato in modo **ricorsivo** e richiede **solo la memoria necessaria a memorizzare il cammino corrente** dalla radice al nodo attuale.
Durante l'espansione di un nodo $h$, la memoria conterrà:
- **Percorso della radice a** $h$
- I **fratelli dei nodi** lungo questo percorso, che non sono ancora stati espansi.
Non appena si prosegue verso un nuovo nodo, $h$ viene rimosso dalla memoria, a meno che non sia necessario per un backtracking.
In formule, la **complessità spaziale** di IDDFS è: $$\mathcal O(bd)$$Dove $d$ è la profondità della soluzione. 
#### Assenza dell'explored set: un trade-off
Un'altra caratteristica dell’IDDFS, implementato in forma ricorsiva, è che **non utilizza un “explored set”**, cioè non tiene traccia degli stati già visitati. Questo lo rende vulnerabile a **loop** in ambienti con cicli, ma consente un consumo di memoria molto contenuto.
Infatti
- Con l’explored set, potremmo evitare di rianalizzare stati già visitati.
- Senza l’explored set, otteniamo un **forte risparmio di memoria**, ma potremmo riesaminare lo stesso stato più volte.
Nel contesto del **machine learning**, dove gli spazi di ricerca possono essere vasti (come nei problemi di modellazione iperparametri, alberi decisionali o ricerca su spazi latenti), IDDFS rappresenta un **compromesso vantaggioso**: accetta un costo temporale maggiore in cambio di una **riduzione drastica della memoria**, rendendolo praticabile anche su hardware con risorse limitate.
L’**Iterative Deepening Depth-First Search** è un algoritmo potente nel contesto della ricerca euristica e dell’esplorazione degli spazi in **machine learning**, grazie a:
- **Completezza** garantita.
- **Ottimalità** quando i costi sono uniformi.
- **Basso impatto sulla memoria** grazie all’assenza dell’explored set.
- **Complessità temporale** pari a $\mathcal O(b^d)$, simile alla ricerca in ampiezza
- **Complessità spaziale** pari a $\mathcal O(bd)$, molto più efficiente di BFS
Questo rende IDDFS una scelta efficace per problemi in cui la **profondità della soluzione è bassa** ma il **branching factor è elevato**, e per i quali la **memoria disponibile è una risorsa critica**.
#### Complessità spaziale nella ricerca in profondità
Nel corso dell'esplorazione, è utile osservare come la memoria venga utilizzata in una ricerca in profondità. Consideriamo un cammino che porta fino a un nodo $k$: in questo caso, l'unico nodo "fratello" ancora presente in memoria può essere, ad esempio, $c$. Questo è importante perché ci permette di analizzare la **complessità spaziale**. 
Se la profondità del cammino attuale è $D$ (ovvero il numero di livelli dall'inizio al nodo corrente), e ogni nodo ha al massimo $B$ fratelli, allora al più memorizziamo $D \times B$ nodi, cioè tutti i fratelli non ancora esplorati di ciascun nodo lungo il cammino. La complessità della memoria è quindi **lineare**: $$\mathcal O(b \cdot d)$$Nel caso dell’algoritmo di ricerca in profondità semplice, $d$ può crescere indefinitamente in presenza di loop, rendendo poco utile il vantaggio spaziale. Ma in varianti più controllate, come la **ricerca a profondità limitata** o l’**IDDFS**, $d$ è vincolato dal parametro $L$ (profondità limite), quindi la complessità spaziale rimane lineare e prevedibile.
## Ricerca informata
Concludendo la panoramica sulla **ricerca non informata**, si apre ora il campo della **ricerca informata**, detta anche **euristica**. Prima, però, citiamo brevemente una variante significativa: la **ricerca bidirezionale**.
### Ricerca bidirezionale: concetto e limiti
![[image-1089.png]]
L’idea della **ricerca bidirezionale** è quella di avviare due ricerche simultanee:
- Una **a partire dalla radice** (lo stato iniziale).
- Una **a partire dal nodo obiettivo** (goal).
Per applicare questa tecnica, è **necessario conoscere esplicitamente il nodo goal**, non solo verificarlo attraverso un _goal test_. Ad esempio, se il goal è "Bucharest", occorrerebbe poter iniziare una ricerca da Bucharest, come se un secondo agente vi si trovasse già.
Il criterio di arresto, in questo caso, non è il raggiungimento del goal, ma l’intersezione tra le due ricerche. In altri termini, l’obiettivo è determinare **se i due fronti di ricerca si incontrano**.
### Complessità e ottimalità nella ricerca bidirezionale
Ogni ramo della ricerca bidirezionale può essere implementato con uno degli algoritmi già visti (es. ricerca in ampiezza). Se entrambi usano **Breadth-First Search**, la complessità scende notevolmente: $$\mathcal O(b^{d/2})$$Questo perché si esplorano solo metà livelli da ciascun lato invece che tutti i $d$ livelli da una sola direzione. Tuttavia, questa strategia **non garantisce l’ottimalità**: il primo punto di incontro potrebbe non corrispondere al **cammino più corto** tra l’inizio e la fine.
Inoltre, non è sempre possibile espandere dal goal: in ambienti complessi o parzialmente osservabili, questa operazione potrebbe non essere realizzabile.
### Riepilogo degli algoritmi di ricerca
![[image-1090.png]]
A questo punto, è utile ricapitolare tutti gli algoritmi di ricerca visti finora, valutandoli in termini di:
- **Completezza** (garantisce sempre una soluzione?)
- **Ottimalità** (la soluzione trovata è la migliore?)
- **Complessità temporale**
- **Complessità spaziale**
Gli algoritmi considerati includono
1. **Ricerca in ampiezza (Breadth-First Search)**
2. **Ricerca a costo uniforme (Uniform Cost Search)**
3. **Ricerca in profondità (Depth-First Search)**
4. **Ricerca a profondità limitata**
5. **Ricerca iterativa approfondita (IDDFS)**
6. **Ricerca bidirezionale**
Una tabella riepilogativa permette di confrontare le caratteristiche di ciascun metodo e di scegliere quello più adatto al problema da affrontare in un contesto di machine learning, dove spesso si lavora su **spazi di ricerca molto grandi**.
### Vantaggi della ricerca profonda ricorsiva
Nell’approccio ricorsivo alla ricerca in profondità, non viene utilizzato un **explored set**. Questo comporta:
- **Risparmio di memoria**, perché si memorizza **solo il cammino attuale**.
- Il costo è solo quello del **path corrente** e dei **fratelli da espandere** nei livelli precedenti.
Ad esempio, se si sta espandendo il nodo $H$, la memoria conterrà: 
- Tutti i nodi da radice a $H$
- I fratelli dei nodi lungo questo percorso che non sono stati ancora espansi
In una versione iterativa con explored set, invece, $H$ rimarrebbe memorizzato anche dopo la sua espansione, con impatto maggiore sulla memoria.
# Ricerca euristica
![[image-1091.png]]
Iniziamo ora l’analisi di una nuova classe di algoritmi di ricerca: quelli **informati**, noti anche come **euristici**. A differenza degli algoritmi visti finora — come la ricerca in ampiezza, in profondità o a costo uniforme — questi metodi fanno uso di **conoscenze specifiche del problema** da risolvere.
Fino a questo punto, gli algoritmi considerati erano **generici**: applicabili in modo indistinto a qualsiasi problema (dalle città della Romania al puzzle dell'aspirapolvere), senza sfruttare alcuna informazione particolare relativa alla struttura o al contenuto del problema. Gli algoritmi euristici si differenziano proprio perché **incorporano conoscenza contestuale**, il che permette loro di guidare la ricerca in modo più efficiente.
## Funzione di valutazione $f(n)$
Ogni nodo nella ricerca informata è associato a una **funzione di valutazione** $f(n)$. Questa funzione determina **quale nodo espandere successivamente**, sulla base di un criterio prioritario.
Dal punto di vista dell’implementazione, l’algoritmo segue un comportamento analogo alla **ricerca a costo uniforme**, ma al posto del costo cumulativo $g(n)$, utilizza $f(n)$ per gestire la coda di priorità. La funzione $f$ viene quindi usata per determinare quale nodo ha **la maggiore priorità di espansione**, e sarà quello con il valore minimo di $f(n)$.
A differenza di $g(n)$, che rappresenta un **costo effettivo**, $f(n)$, può essere costruita in modo **parametrico**, per adattarsi allo specifico problema. Una delle sue componenti principali sarà la funzione **euristica** $h(n)$.
## Funzione Euristica $h(n)$
La funzione euristica $h(n)$ rappresenta una **stima del costo minimo** necessario per raggiungere il **goal** a partire dal nodo $n$. Essa è una previsione, non un valore certo. Se conoscessimo il costo esatto, significherebbe che abbiamo già risolto il problema.
In termini matematici, la funzione $h$ ha le seguenti proprietà: $$\begin{gather} h(n) \geq 0 \quad \forall n \\ h(n) = 0 \quad \text{se è solo se } n \text{ è il nodo goal}\end{gather}$$Dunque, $h(n)$ misura **quanto siamo lontani dal goal**, mentre $g(n)$, nella ricerca a costo uniforme, misura **quanto ci è costato arrivare a n**.
## Costruzione di $f(n)$ tramite $h(n)$
L’algoritmo informato utilizza una funzione di valutazione che può essere, ad esempio: $f(n) = h(n)$ In questo caso, si parla di **Best-First Search**, in cui si espande sempre il nodo che sembra **più vicino al goal** secondo l’euristica. Più avanti vedremo che combinare $g(n)$ e $h(n)$ permette di ottenere strategie più sofisticate, come l'algoritmo **A\***
### Esempio: distanza lineare come euristica
![[image-1092.png]]
Un esempio pratico di funzione euristica riguarda il problema delle città della Romania. Supponiamo che il nostro obiettivo sia raggiungere **Bucarest**. I pesi sugli archi nel grafo rappresentano le **distanze stradali reali** tra le città.
Come euristica, possiamo usare la **distanza in linea d’aria** tra ciascuna città e Bucarest. Questa scelta è razionale: anche se non corrisponde al percorso su strada, fornisce una **stima coerente** della distanza minima teorica, e quindi è una buona guida per l’algoritmo.
Esempio: $$h(\text{Arad}) = \text{Distanza euclidea tra Arad e Bucarest}$$
Questa euristica è semplice da calcolare e, se ben costruita, può migliorare notevolmente l’efficienza della ricerca.
### Proprietà della funzione $h(n)$
La funzione $h(n)$ è **problema-specifica**, ovvero costruita in base alla struttura e alla semantica dello spazio degli stati. Ad esempio:
- In un problema di navigazione, può essere la distanza geometrica.
- In un puzzle (come l’8-puzzle), può essere il numero di mosse rimanenti o il numero di pezzi fuori posto.
- In un problema di apprendimento, può essere la stima dell’errore futuro.
### Funzioni euristiche e specificità del problema
Una **funzione euristica** è utile solo se ha senso rispetto al **contesto specifico del problema**. Ad esempio, utilizzare la distanza in linea d'aria tra città ha senso per un problema di **navigazione geografica**, come quello in cui dobbiamo raggiungere **Bucarest** partendo da un’altra città.
Tuttavia, **non ha alcun significato** in un contesto come il problema dell’**aspirapolvere**, in cui gli stati del sistema rappresentano la **posizione dell’agente** e lo **stato dell’ambiente** (cioè se una stanza è sporca o pulita). In questi casi, non si tratta di spostarsi su un piano fisico misurabile in chilometri, ma di cambiare configurazioni discrete. Quindi, la distanza in linea d’aria è inapplicabile e irrilevante.
### Proprietà fondamentali della funzione euristica
La funzione euristica $h(n)$ che abbiamo definito deve rispettare due proprietà minime: 
1. Deve essere **non negativa** per ogni nodo: $$h(n) \geq 0 \quad \forall n$$
2. Deve essere **nulla nel nodo goal**: $$h(n) = 0 \quad \text{se n è il nodo goal}$$
La distanza in linea d’aria da Bucarest a sé stessa è ovviamente zero, quindi $h(\text{Bucarest}) = 0$. Per ogni altra città $c, h(c) > 0$, rispettando entrambe le condizioni. Questa è una funzione **euristica valida**. 
#### Informazioni aggiuntive della funzione euristica
Un punto essenziale è che la funzione euristica **aggiunge informazioni** rispetto a quelle già codificate nel problema base. Nel grafo del problema originario, i pesi sugli archi rappresentano le **distanze stradali reali** (chilometri da percorrere seguendo strade), come definito nella formalizzazione del problema.
Queste distanze sono il **costo reale** delle azioni, mentre la funzione euristica $h$ fornisce una **stima aggiuntiva**, spesso approssimata, del costo residuo per arrivare al goal. È quindi una forma di **conoscenza esterna** che si aggiunge alla descrizione del dominio.
#### Differenza tra distanze stradali e linea d'aria
Nel grafo del problema, i numeri rappresentano i **chilometri da percorrere su strada**, che costituiscono la base per calcolare il **costo cumulativo $g(n)$**. La funzione euristica, invece, rappresenta una stima idealizzata, ad esempio la **distanza euclidea** tra una città e il goal (come Bucarest), che può anche essere **minore** della distanza stradale se il percorso su strada è tortuoso o indiretto.
Questo ci dice che:
- Il grafo del problema codifica i **costi reali**,
- La funzione $h(n)$ introduce **una stima esterna** basata su conoscenze del dominio.
#### Esempio di funzione euristica triviale
È possibile definire anche una funzione euristica **banale**, come: $$h(n) = \begin{cases} 0 \quad \text{se n è Bucarest} \\ 1 \quad \text{altrimenti} \end{cases}$$Questa funzione soddisfa i requisiti formali, ma è **poco informativa**. Non fornisce alcuna guida significativa su **quale direzione prendere** nella ricerca, rendendola inefficace rispetto a funzioni più raffinate, come la distanza in linea d’aria.
### Utilizzo della funzione euristica nella ricerca
![[image-1093.png]]
La funzione $f(n)$, che determina **la priorità dei nodi nella frontiera**, può essere definita in modo molto semplice come: $$f(n) = h(n)$$Questo approccio corrisponde alla strategia di **Best-First Search**, dove il nodo selezionato per l'espansione è sempre quello con il valore più basso di $h(n)$, ovvero quello **più vicino al goal secondo l’euristica**.
Quindi, nel contesto della **ricerca informata**, la funzione di valutazione $f$ può coincidere direttamente con la funzione euristica $h$, assumendosi il compito di guidare la ricerca sfruttando conoscenze specifiche sul dominio.
## Ricerca Greedy: scelte avidamente ottimistiche
Il termine _greedy_ (avido) si riferisce a una classe di algoritmi che, in ogni passo, effettuano la scelta che **sembra offrire il miglior vantaggio immediato**. Nel contesto della ricerca euristica, questo significa selezionare il nodo che ha la **minore distanza stimata dal goal**, secondo la funzione euristica $h(n)$.
Quindi, se stiamo cercando di raggiungere **Bucarest** in un grafo di città, un algoritmo greedy selezionerà la città che si trova **in linea d’aria più vicina** a Bucarest, indipendentemente dai costi cumulativi del percorso. La decisione si basa **esclusivamente sull’euristica**, senza tenere conto del costo già accumulato.
### Esecuzione dell'algoritmo Greedy: caso pratico
Supponiamo di partire da **Arad**. I suoi tre figli sono **Sibiu**, **Timisoara** e **Zerind**, ciascuno con una stima $h$ della distanza in linea d'aria da Bucarest: 
- $h(Sibiu) = 253$
- $h(\text{Timisoara}) = 329$
- $h(\text{Zerind}) = 374$
L’algoritmo greedy seleziona **Sibiu**, in quanto ha il valore di $h$ più basso. Successivamente, espande Sibiu, i cui figli potrebbero includere nuovamente Arad. Se si tiene traccia degli **stati già visitati**, si evita di reintrodurre Arad nella frontiera, riducendo i cicli.
Dopo Sibiu, si seleziona **Fagaras**, che risulta avere la stima più bassa fra i figli, e infine si arriva a **Bucarest**
Il percorso trovato è: $$Arad \to Sibiu \to Fagaras \to Bucarest$$
#### Analisi del risultato: è ottimale?
Sebbene questo percorso conduca al goal, **non è necessariamente il più economico** in termini di costo reale (chilometri percorsi). Esistono percorsi alternativi con **costo totale inferiore**, come ad esempio quello che passa per **Rimnicu Vilcea**.
L’algoritmo greedy, infatti, **non garantisce l’ottimalità** perché non tiene conto del costo cumulativo già sostenuto (cioè la funzione $g(n)$), ma si affida unicamente alla previsione $h(n)$.
#### Incompletezza e limiti pratici
![[image-1094.png]]
In alcuni casi, l’algoritmo greedy può essere addirittura **incompleto**. Questo accade se non si tiene traccia degli stati già visitati e l’euristica induce l’algoritmo in **loop infiniti** o in **vicoli ciechi**.
Consideriamo, ad esempio, una ricerca da **Iasi** a **Fagaras**. Se i valori di h sono progettati in funzione della distanza da Bucarest (che non è il goal in questo caso), l’algoritmo potrebbe muoversi verso una città che **sembra più vicina a Bucarest**, ma non è collegata a Fagaras. Questo porta l’algoritmo in una **direzione sbagliata**, rendendolo inefficace per il problema attuale.
### Euristica: deve essere contestuale
Un errore comune è usare **una funzione euristica progettata per un obiettivo diverso**. Nel caso citato, usare un’euristica basata sulla distanza da **Bucarest** per un problema il cui goal è **Fagaras** è una scelta errata. Il nodo selezionato potrebbe apparire promettente rispetto a un altro obiettivo, ma del tutto inutile per quello effettivo.
Questo dimostra che l’efficacia della ricerca greedy dipende criticamente da **quanto bene la funzione $h(n)$** riflette il problema e l’obiettivo specifico.
### Limiti dell'euristica greedy
L'algoritmo _Greedy Best-First Search_ (ricerca avida) può risultare poco efficace o addirittura fallimentare in presenza di vincoli strutturali nel grafo. Un esempio è la presenza di **barriere fisiche** o **assenza di collegamenti** tra due città, anche se sembrano vicine in linea d’aria. In questi casi, una funzione euristica basata solo sulla distanza geometrica $h(n)$ può portare a percorsi errati o addirittura a **non trovare alcuna soluzione**, rendendo l’algoritmo **incompleto**.
Dal punto di vista della **complessità**, l’algoritmo greedy ha nel caso peggiore una crescita esponenziale in spazio e tempo: $$\mathcal O (b^m)$$Dove $b$ è il fattore di ramificazione e $m$ la profondità massima. Scelte più intelligenti della funzione euristica possono ridurre questo costo, ma il comportamento generale rimane problematico in molte configurazioni.
### Problema dell'avidità: solo il vantaggio immediato
![[image-1095.png]]
Il vero limite dell’approccio greedy è che **considera solo il vantaggio immediato**, ignorando:
- il **percorso già compiuto** (nessuna memoria del passato),
- e le **conseguenze future** delle scelte attuali.
Ad esempio, in un grafo in cui si oscilla tra due città senza progredire verso il goal, l’algoritmo continuerà a preferire la direzione con il minor valore $h(n)$, anche se porta in un vicolo cieco. Questo succede perché **non si tiene conto del costo già sostenuto** per raggiungere un nodo.
## A*: algoritmo che considera passato e futuro
L'algoritmo **A*** è stato sviluppato proprio per superare queste debolezze. La sua strategia si basa su una funzione di valutazione: $$f(n) = g(n) + h(n)$$Dove:
- $g(n)$ è il **costo effettivo** per raggiungere il nodo n dalla radice (cioè il percorso già compiuto),
- $h(n)$ è la **stima euristica** del costo rimanente da n al goal.
In questo modo, A* prende decisioni che bilanciano il **costo passato** e la **proiezione futura**, risultando in una ricerca **più informata e robusta**.
### Interpretazione della funzione $f(n)$
![[image-1096.png]]
La funzione $f(n)$ rappresenta una **stima del costo totale minimo** di una soluzione che passa per $n$. Si può leggere come: $$f(n) \approx \text{Costo totale stimato del percorso ottimale dalla radice al goal passando per } n$$Utilizzando $f(n)$ per gestire la **coda di priorità**, A* sceglie i nodi più promettenti da esplorare.
#### Relazione con altri algoritmi
L’algoritmo A* può essere visto come una **fusione tra due algoritmi precedenti**:
- Se si imposta $h(n) = 0$ per tutti i nodi, si ottiene l'algoritmo di **Uniform Cost Search**, dove: $$f(n) = g(n)$$
- Se si imposta $g(n) = 0$, si ottiene il comportamento della **ricerca greedy**, dove: $$f(n) = h(n)$$
Quindi A* **generalizza** entrambe le strategie, combinando i vantaggi di ciascuna.
#### Implementazione operativa
![[image-1097.png]]
Operativamente, A* segue lo stesso schema degli altri algoritmi di ricerca:
- Utilizza una **frontiera** (tipicamente una coda di priorità),
- Seleziona, a ogni iterazione, il nodo con valore minimo di $f(n)$,
- Espande i nodi, aggiornando i valori di $g(n)$ e $f(n)$,
- Termina quando viene estratto un nodo goal.
All’inizio: $$g(radice) = 0, \quad f(radice) = h(radice)$$Man mano che i nodi vengono espansi, $g(n)$ aumenta, e la somma $g(n)+h(n)$ guida la ricerca verso il goal in modo **più bilanciato**.
### A* in azione: panoramica sul comportamento
![[image-1098.png]]
Alla prima iterazione dell’algoritmo **A***, espandiamo il nodo iniziale, ad esempio **Arad**, valutando ciascuno dei suoi figli (come **Sibiu**) sulla base della somma tra:
- il **costo reale** del percorso da Arad a Sibiu, denotato come $g(\text{Sibiu}) = 140$
- e la **distanza in linea d'aria** da Sibiu a Bucarest, che è euristica $h(\text{Sibiu}) = 253$
Quindi, la funzione di valutazione sarà: $$f(\text{Sibiu}) = g(\text{Sibiu}) + h(\text{Sibiu}) = 140 + 253 = 393$$A differenza dell’approccio greedy, che considerava solo $h(n)$, qui si sommano **costo accumulato** e **stima rimanente**.
#### Espansione ottimizzata: come A* sceglie
![[image-1099.png]]
Nella seconda iterazione, A* non sceglierà necessariamente lo stesso percorso scelto dalla ricerca greedy. Questo perché ora considera **il costo complessivo $f(n)$** e non solo la distanza stimata al goal.
Se un nodo ha un valore $f(n)$ inferiore rispetto agli altri nella frontiera, sarà quello selezionato per l’espansione successiva. In questo modo, A* riesce a correggere decisioni locali sbagliate dell’approccio greedy, scegliendo il **cammino complessivamente più promettente**.
Nel caso del problema delle città, A* riesce a identificare il percorso ottimale che da **Arad** porta a **Bucarest** passando per le città che minimizzano il **costo totale del viaggio**.
#### Soluzione è sempre ottimale?
A questo punto è naturale chiedersi: il comportamento ottimo di A* in questo esempio è solo una coincidenza, o è garantito?
La risposta dipende interamente dalla qualità della **funzione euristica** $h(n)$. In particolare, due proprietà sono fondamentali
##### Euristica ammissibile
Una funzione euristica $h(n)$ è detta **ammissibile** se, per ogni nodo $n$, la sua stima del costo rimanente non **sovrastima mai** il costo reale. Formalmente: $$h(n) \leq h^*(n)$$Dove $h^*(n)$ è il costo reale del percorso più economico da $n$ al goal.
Un’euristica ammissibile è dunque **ottimista**, poiché **sottostima** o al più uguaglia il costo effettivo.
##### Euristica consistente
Una funzione euristica $h(n)$ è **consistente** (o monotona) se, per ogni nodo $n$ e per ogni successore $n^′$ ottenuto tramite un’azione $a$, vale: $$h(n) \leq c(n, a, n{'}) + h(n')$$Dove:
- $c(n, a, n{'})$ è il costo dell'azione per passare da $n$ a $n'$
- $h(n')$ è la stima dle costo da $n'$ al goal
Questa proprietà è nota anche come **disuguaglianza triangolare** ed è analoga alla proprietà geometrica secondo cui "la lunghezza di un lato di un triangolo è sempre minore o uguale alla somma degli altri due".
In termini intuitivi, ciò significa che la stima da un nodo n non può essere maggiore del costo per raggiungere un nodo vicino più la stima da quel nodo al goal.
#### Esempio: distanza in linea d'aria
La **distanza in linea d’aria** tra città, usata come funzione euristica nel problema delle città rumene, **è ammissibile**. Perché?
Perché la distanza su strada (che è il costo reale) **non può mai essere inferiore alla distanza in linea d’aria**, poiché le strade seguono percorsi tortuosi, mentre la linea d’aria rappresenta la distanza più breve possibile tra due punti: $$\text{Distanza stradale} \geq \text{Distanza in linea d'aria}$$Quindi: $$h(n) = \text{linea d'aria da } n \text{ al goal} \leq \text{distanza reale}$$Questo garantisce che la funzione $h$ sia **ammissibile**.
Inoltre, la distanza in linea d’aria soddisfa anche la **consistenza**, perché muoversi da una città a una vicina non può aumentare la stima verso il goal in modo incoerente rispetto al costo dell’azione.
L’algoritmo A* **garantisce l’ottimalità** della soluzione se la funzione euristica è **ammissibile**. Se, in più, è **consistente**, allora A* è anche più efficiente: non riconsidera i nodi già esplorati e non rischia di fare backtracking. 

| Proprietà     | Descrizione                            | Effetto su A*                                    |
| ------------- | -------------------------------------- | ------------------------------------------------ |
| Ammissibilità | $h(n) \leq \text{costo reale al goal}$ | A* trova sempre una soluzione ottima             |
| Consistenza   | $h(n) \leq c(n, a, n') + h(n')$        | A* non rianalizza i nodi e migliora l'efficienza |
#### Ammissibilità e consistenza: relazione e intuizione geometrica
![[image-1100.png]]
Quando si imposta una funzione euristica per l’algoritmo A*, è fondamentale comprendere le sue proprietà teoriche. Ad esempio, nel caso del calcolo dei percorsi su una mappa geografica, se tra due città non esiste una strada diretta o se la strada esistente è più lunga della distanza in linea d’aria, la funzione euristica basata sulla distanza geometrica rimane **valida**. Questo è vero perché:
- Le **distanze in linea d’aria** sottostimano o uguagliano sempre le **distanze su strada**;
- Le **relazioni geometriche** soddisfano naturalmente la **disuguaglianza triangolare**.
##### La relazione tra ammissibilità e consistenza
A questo punto sorge una domanda importante: esiste una relazione tra **ammissibilità** e **consistenza**?
La risposta è **sì**: **ogni funzione euristica consistente è anche ammissibile**.
##### Dimostrazione: la consistenza implica ammissibilità
Consideriamo un nodo arbitrario $n$, e supponiamo che il goal si trovi in un nodo $n^*$. Sia:
- $P = \{ n = n_{0},n_{1},n_{2},\dots,n_{k} = n^* \}$
  Il **percorso ottimale** da $n$ a $n^*$, ottenuto con le azioni $a_{1}, \dots, a_{k}$
- $c(n_{i}, a_{i + 1}, n_{i + 1})$ il **costo effettivo** dell'azione da $n_{i}$ a $n_{i + 1}$
La **consistenza** dell’euristica implica che, per ogni coppia di nodi consecutivi nel cammino, valga: $$h(n_{i}) \leq c(n_{i} + a_{i + 1}, n_{i + 1}) + h(n_{i + 1})$$Applichiamo questa diseguaglianza in cascata:
$$\begin{aligned} h(n_0) &\leq c(n_0, a_1, n_1) + h(n_1) \\ &\leq c(n_0, a_1, n_1) + c(n_1, a_2, n_2) + h(n_2) \\ &\leq \cdots \\ &\leq \sum_{i=0}^{k-1} c(n_i, a_{i+1}, n_{i+1}) + h(n_k) \end{aligned}$$Ma $n_{k} = n^*$ è il nodo goal, quindi $h(n_{k}) = h(n^*) = 0$. Allora: $$h(n) = h(n_{0}) \leq \sum_{i=0}^{k-1} c(n_i, a_{i+1}, n_{i+1}) = \text{costo effettivo da }n \text{ a } n^*$$Questa è esattamente la definizione di **ammissibilità**.
#### Intuizione geometrica: la diseguaglianza triangolare
La proprietà di consistenza può essere vista come un’analogia con la geometria euclidea. In un triangolo, la lunghezza di un lato è sempre minore o uguale alla somma degli altri due. Analogamente, la stima della distanza da un nodo $n$ al goal non deve mai eccedere la somma del costo per arrivare a un successore $n'$ e la stima da $n'$ al goal: $$h(n) \leq c(n, a, n') + h(n')$$
### Teorema: se $h$ è consistente, A* è ottimale
![[image-1101.png]]
Possiamo ora affermare il seguente **teorema fondamentale**:
**Se l’euristica $h$ è consistente**, allora **l’algoritmo A***, che utilizza la funzione di valutazione: $$f(n) = g(n) + h(n)$$è **ottimale**, ovvero troverà sempre una **soluzione con costo minimo** (se esiste una soluzione).
Questa è la risposta alla domanda emersa in precedenza: il fatto che A* abbia trovato una soluzione ottima nell’esempio non era un caso fortuito. Era garantito dal fatto che l’euristica (es. la distanza in linea d’aria) era consistente.
#### Dimostrazione del teorema
La dimostrazione si basa su due fatti:
1. **Non rientra mai in loop**: grazie alla consistenza, A* non rivaluta mai i nodi già esplorati.
2. **Espande i nodi nell’ordine corretto**: A* espande prima i nodi con il costo stimato più basso $f(n)$, e grazie alla consistenza, questo ordine riflette la distanza reale
Una volta che A* estrae il nodo goal dalla frontiera, si può dimostrare che **nessun altro percorso ha costo inferiore**, quindi il percorso trovato è ottimo.
#### Dimostrazione dell'ottimalità dell'algoritmo A*
In questa sezione, analizziamo formalmente **perché l’algoritmo A***, quando utilizza una **funzione euristica consistente**, garantisce di trovare la **soluzione ottima**. La dimostrazione si articola in due punti fondamentali.
##### Funzione di valutazione monotona su ogni cammino
**Obiettivo:** Dimostrare che, se l’euristica $h(n)$ è **consistente**, allora il valore della funzione di valutazione $f(n) = g(n) + h(n)$ **non decresce** lungo qualsiasi cammino nel grafo. 
###### Dimostrazione
Sia $n$ un nodo e $n'$ un suo successore tramite l'azione $a$. Per definizione: $$f(n') = g(n') + h(n')$$Espandiamo il termine $g(n')$: $$g(n') = g(n) + c(n, a, n')$$Dove $c(n, a, n')$ è il costo dell'azione da $n$ a $n'$. Sostituendo otteniamo: $$f(n') = g(n) + c(n, a, n') + h(n')$$Applicando ora la **proprietà di consistenza**: $$h(n) \leq c(n, a, n') + h(n') \Rightarrow h(n) + g(n) \leq g(n) + c(n, a, n') + h(n') \Rightarrow f(n) \leq f(n')$$Quindi: $$f(n') \geq f(n)$$**Conclusione:** lungo qualsiasi cammino, il valore di $f(n)$ **non diminuisce**. La funzione è quindi **monotona non decrescente**, ovvero:
- I nodi successivi lungo un cammino non avranno mai un valore $f$ inferiore a quello del nodo precedente.
- Questo vincolo è cruciale per la **correttezza** e l’**efficienza** dell’algoritmo A*.
##### Quando A* espande un nodo, il suo percorso è ottimo
**Obiettivo:** Dimostrare che ogni volta che A* espande un nodo $n$, il cammino $g(n)$ associato è il **più economico possibile** per arrivare a $n$.
###### Argomento per assurdo
![[image-1102.png]]
Supponiamo, per assurdo, che esista un percorso alternativo verso lo stesso nodo $n$, con un costo inferiore rispetto a $g(n)$. Questo implicherebbe l'esistenza di un altro nodo $n'$ nella frontiera, il cui percorso verso $n$ ha un valore $f(n') < f(n)$
Ma questo contraddice il funzionamento stesso della **coda di priorità** in A*, che seleziona per l’espansione sempre il nodo con il **valore di** $f$ più basso. 
**Conclusione:** se A* ha scelto di espandere $n$, significa che non esiste alcun altro nodo nella frontiera che possa fornire un percorso verso $n$ con costo inferiore. Dunque, $g(n)$ è il costo **minimo** per arrivare a $n$
#### Sintesi della dimostrazione
Mettendo insieme i due risultati:
1. L’algoritmo A* esplora i nodi in **ordine non decrescente** rispetto a $f(n)$.
2. Quando un nodo n viene espanso, **il cammino trovato verso di esso è ottimale**.
Queste due proprietà garantiscono che il primo cammino verso il nodo **goal** che viene espanso sia anche quello con **costo minimo**, cioè il cammino ottimo.
#### Quando A* espande il nodo goal: la soluzione è ottima
Una delle proprietà chiave dell’algoritmo **A*** è che, nel momento in cui seleziona il **nodo goal** $n^*$ per l’espansione, il percorso associato è garantito essere **ottimo**.
##### Perchè A* selezione il nodo ottimo
Nel momento dell'espansione di $n^*$, vale la relazione: $$f(n^*) = \min_{n \in \text{frontiera}} f(n)$$Ovvero, il valore di $f(n)$ nel nodo $n^*$ è il più basso tra tutti i nodi ancora presenti nella frontiera. Ma per il nodo goal sappiamo anche che: $$h(n^*) = 0 \Rightarrow f(n^*) = g(n^*)$$Poiché $h(n^*)$ è la stima del costo rimanente e nel goal tale costo è nullo, il valore $f(n^*)$ rappresenta **esattamente il costo reale del cammino ottimo** che porta da nodo iniziale a $n^*$. 
##### Nessun nodo con costo minore
Se anche volessimo proseguire l’espansione oltre il goal, A* continuerebbe a selezionare nodi con valori $f(n)$ **non decrescenti**, per la proprietà dimostrata in precedenza (monotonicità della funzione $f$).
Questo implica che:
- tutti i percorsi alternativi trovati dopo $n^*$ avranno costo **maggiore o uguale** a quello già identificato,
- il primo goal espanso è necessariamente quello con **costo minimo**.
Questa proprietà ci permette di affermare che **A*** è **ottimale**, **completo** (se il fattore di ramificazione è finito e i costi sono positivi) e **informato** — ma la sua efficacia dipende completamente dalla funzione euristica utilizzata.