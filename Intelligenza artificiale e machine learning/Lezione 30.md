# Algoritmi di ricerca euristica
L'algoritmo di cui parliamo è un algoritmo di **ricerca euristica**. A differenza della **ricerca non informata**, la ricerca euristica utilizza informazioni aggiuntive sul dominio del problema, anche se queste non sono esplicitamente contenute nella sua formulazione iniziale.
Queste informazioni sono incorporate in una **funzione euristica**, che viene impiegata nella selezione dei nodi da espandere all'interno della **frontiera** (cioè l'insieme dei nodi generati ma non ancora espansi).
## Implementazione della frontiera e funzione di selezione
La frontiera, anche in questo caso, viene implementata come una **coda di priorità**, esattamente come avviene nell'**algoritmo di ricerca a costo uniforme**. Tuttavia, mentre nella ricerca a costo uniforme la funzione di priorità si basa sul solo costo cumulativo del cammino $g(n)$, nell'algoritmo A* si introduce anche la funzione euristica $h(n)$, definendo così la funzione: $$f(n) = g(n) + h(n)$$Dove
- $g(n)$ è il costo per raggiungere il nodo $n$ dal nodo iniziale
- $h(n)$ è una stima euristica del costo per arrivare al nodo obiettivo a partire da $n$.
## Proprietà delle funzioni euristiche: ammissibilità e consistenza
Sono state definite due importanti proprietà delle funzioni euristiche:
- Un'euristica è **ammissibile** se **non sovrastima mai** il costo reale per raggiungere il nodo obiettivo. In altre parole, è "ottimista".
- Un'euristica è **consistente** (o **monotona**) se soddisfa una forma della **disuguaglianza triangolare**, ovvero: $$h(n) \leq c(n, a, n') + h(n')$$
per ogni nodo $n$ e ciascuno dei suoi successori $n'$, dove $c(n, a, n')$ è il costo per passare da $n$ a $n'$ mediante azione $a$.
Un teorema fondamentale (che è stato anche dimostrato) afferma che **se l'euristica è consistente, allora l'algoritmo A* è ottimale**, ovvero garantisce il ritrovamento della soluzione migliore possibile. Questo rende la consistenza una proprietà estremamente desiderabile nella progettazione delle euristiche.
### Analisi del comportamento $A^*$
Nella lezione precedente si è osservata una proprietà chiave dell’algoritmo A*: esso espande i nodi **in ordine crescente di** $f(n)$. In particolare, se un nodo $n'$ è un successore di un nodo $n$, allora vale $$f(n') \geq f(n)$$Questa proprietà è utile per analizzare il comportamento dell’algoritmo tramite un concetto grafico noto come **curve di livello**.
#### Le curve di livello della funzione $f$
![[image-1103.png]]
Le **curve di livello** sono linee che uniscono tutti i nodi per cui il valore della funzione $f$ è minore di una soglia prefissata. Per esempio:
- La curva a livello $f < 180$ include tutti i nodi per cui $f(n) < 180$
- La curva a $f < 400$, include tutti i nodi per cui $f(n) < 400$
- E così via
Queste curve hanno una struttura **concentrica**: ciascuna curva a valore maggiore include tutte quelle a valore minore.
Il motivo per cui queste curve sono rilevanti è che esse illustrano **l’ordine con cui i nodi vengono espansi** dall’algoritmo A*. L’algoritmo procede infatti **espandendo i nodi che si trovano all’interno di curve di livello sempre più ampie**, man mano che il valore di $f$ cresce.
### Confronto tra $A^*$ e la ricerca a costo uniforme
È stato sottolineato che l’algoritmo di ricerca a costo uniforme può essere considerato un **caso particolare** di A*, in cui la funzione euristica è nulla: $$h(n) = 0 \implies f(n) = g(n)$$In questo caso, le curve di livello dipendono unicamente dal costo del cammino già percorso.
Tuttavia, quando si utilizza una funzione euristica non nulla, le curve di livello di A* tendono ad avere una **forma più regolare e circolare**. Questo significa che i nodi espansi sono **più distribuiti attorno al nodo iniziale**, piuttosto che estendersi lungo percorsi allungati.
Nel caso della ricerca a costo uniforme, le curve di livello possono assumere forme più allungate, includendo nodi molto distanti anche se con basso costo cumulativo.
Per esempio, una curva di livello a $f<400$ nella ricerca a costo uniforme potrebbe includere sia un nodo $Z$ che un nodo $T$, anche se questi si trovano in regioni molto diverse dello spazio di ricerca.
### Forme delle curve di livello e loro impatto
![[image-1104.png]]
Le curve di livello associate all’algoritmo A* (A star) possono assumere forme diverse a seconda delle caratteristiche dell’euristica impiegata. Se l’euristica è ben progettata, queste curve tendono ad allungarsi nella direzione del nodo obiettivo (goal). In termini pratici, ciò significa che i nodi più vicini alla soluzione vengono inclusi all’interno delle curve di livello con valori di $f(n)$ più bassi
Questo comportamento implica che l’algoritmo A* riesce ad espandere un numero minore di nodi prima di trovare la soluzione. A parità di nodi espansi, A* ha quindi una maggiore probabilità di raggiungere il nodo goal più velocemente rispetto ad altri algoritmi.
#### Euristica e direzionalità nella ricerca
L’effetto pratico dell’uso di una buona euristica è che guida l’esplorazione del grafo verso il goal seguendo percorsi più diretti. Le curve di livello, in questo contesto, modellano l’espansione progressiva del grafo. Rispetto all’algoritmo di ricerca a costo uniforme (uniform-cost search), le curve di livello in A* risultano essere più allungate e direzionate verso il goal, rendendo l’esplorazione più efficiente.
#### Limiti di espansione e pruning
![[image-1105.png]]
L’algoritmo A* espande tutti i nodi il cui valore della funzione $f(n)$ è minore o uguale al costo della soluzione ottima, che denotiamo con $C^*$. In formule: $$\begin{align} f(n) \leq C^* \Rightarrow & \text{n sarà espanso} \\ f(n) > C^* \Rightarrow & \text{n non sarà mai espanso} \end{align}$$Questo implica che, durante l’esecuzione, A* può ignorare alcune porzioni dell’albero di ricerca. Ad esempio, se due nodi sono stati aggiunti alla frontiera iniziale ma il loro valore di $f$ è sempre risultato superiore a quello dei nodi selezionati, essi non verranno mai espansi. Questo comportamento viene chiamato _pruning_.
Il pruning consente all’algoritmo di evitare rami dell’albero che non contribuiscono alla soluzione ottima. Se un nodo come "Mitiora" è escluso, ciò significa che tutto il sottoalbero generato a partire da esso viene ignorato, senza compromettere l’ottimalità della soluzione.
#### Confronto con la ricerca a costo uniforme
Se confrontiamo questo comportamento con quello della ricerca a costo uniforme, notiamo una differenza fondamentale: la ricerca a costo uniforme espanderebbe comunque (almeno in parte) anche quei nodi non promettenti, mentre A*, grazie alla funzione euristica, riesce a evitarli. Questo rende A* più efficiente in termini di numero di nodi esplorati.
#### Efficienza ottimale di A*
Un’altra proprietà importante dell’algoritmo A* è la sua _ottima efficienza_. Tra tutti gli algoritmi ottimali che utilizzano la stessa funzione euristica $h(n)$, A* è quello che espande il numero minimo di nodi. Questo lo rende il più economico tra gli algoritmi euristici ottimali.
La proprietà si può sintetizzare così: se un qualsiasi algoritmo ottimale utilizza la stessa funzione euristica di A*, non potrà espandere meno nodi di quelli espansi da A* senza perdere l’ottimalità. In altri termini, A* è _ottimamente efficiente_. $$A^* \text{espande tutti e soli i nodi con }f(n) \leq C^*$$Un qualsiasi altro algoritmo che volesse espandere meno nodi, dovrebbe necessariamente evitare l’espansione di almeno un nodo con $f(n) \leq C^*$, rischiando così di non trovare la soluzione ottima.
#### Possibile perdita della soluzione ottima
Potrebbe accadere che, non espandendo alcuni nodi il cui valore della funzione $f(n)$ è minore di un certo valore, si finisca per escludere una soluzione ottima. Questo scenario rappresenta un rischio nei casi in cui si utilizzino euristiche non ben progettate o non ammissibili.
Tuttavia, l'algoritmo A* possiede una proprietà importante: **è il più economico tra tutti gli algoritmi ottimali** che utilizzano una funzione euristica fissata. In altre parole, tra tutti gli algoritmi che restituiscono una soluzione ottima e che si basano sulla stessa euristica $h(n)$, A* è quello che espande il minor numero di nodi.
## Problema dell'8-puzzle
![[image-1106.png]]
Per approfondire il concetto di euristica, consideriamo un esempio classico: l'**8-puzzle**. Questo è un gioco composto da una griglia 3×3 con otto tessere numerate e una casella vuota. L’obiettivo è ordinare le tessere in una configurazione predeterminata spostandole una alla volta.
Una prima euristica possibile consiste nel **contare il numero di tessere fuori posto**, ossia il numero di caselle che non si trovano nella posizione corretta rispetto alla configurazione obiettivo.
Ad esempio, se nella configurazione iniziale **tutte** le tessere sono nella posizione sbagliata, questa euristica assumerà il valore 8.
### Ammissibilità della prima euristica
Ora chiediamoci: questa funzione euristica è **ammissibile**? Ricordiamo che un'euristica è ammissibile se **non sovrastima mai** il costo reale per raggiungere il nodo obiettivo, ovvero se fornisce una stima **ottimista** del costo.
Nel caso dell’8-puzzle, questa euristica è effettivamente ammissibile. Anche se assegna un costo pari a 1 per ogni tessera fuori posto, nella realtà **ci vorrà almeno una mossa per ciascuna** di queste tessere (e spesso anche di più). Per esempio, se il numero 7 si trova lontano dalla sua posizione finale, serviranno **almeno tre mosse** per portarlo nella posizione corretta.
Quindi, pur sottostimando il numero reale di mosse, questa euristica **non lo sovrastima mai**, il che la rende ammissibile.
### Seconda euristica: distanza di Manhattan
![[image-1107.png]]
Possiamo ora considerare un’euristica più precisa: la **somma delle distanze di Manhattan** di ogni tessera dalla propria posizione obiettivo. La **distanza di Manhattan** (o **norma L1**) si calcola come la somma dei valori assoluti delle differenze tra le coordinate orizzontali e verticali: $$\text{Distanza di Manhattan} = |x_{1} -  x_{2}| + |y_{1} - y_{2}|$$Applicando questa distanza a ciascuna tessera e sommando tutti i contributi otteniamo un'altra funzione euristica, che in questo esempio ha valore 18.
Anche questa euristica è **ammissibile**, perché ogni spostamento conta il minimo numero di mosse necessarie per portare ogni tessera nella sua posizione corretta. Anche se nella pratica potrebbero essere necessarie più mosse (a causa di vincoli sul movimento), questa euristica **non sovrastima** mai il costo reale.
### Confronto tra le due euristiche
Dal confronto tra le due euristiche possiamo osservare che: $$h_{2}(n) \geq h_{1}(n)$$Dove:
- $h_{1}(n)$ è l'euristica basata sul numero di tessere fuori posto
- $h_{2}(n)$ è l'euristica basata su distanza di Manhattan
Questa disuguaglianza è sempre vera, poiché la distanza di Manhattan fornisce una stima più dettagliata del costo rispetto al semplice conteggio delle tessere fuori posto.
Entrambe le euristiche sono **ammissibili e consistenti**, il che significa che, se usate con l’algoritmo A*, garantiscono il ritrovamento della soluzione ottima in modo **efficiente**.
#### Osservazione finali sull'euristica
In questo caso, alcune considerazioni sulla **geometria del problema** ci hanno aiutato a progettare funzioni euristiche efficaci. L'euristica basata sulla distanza di Manhattan sfrutta la struttura del problema per fornire stime più realistiche, migliorando l’efficienza dell’algoritmo A* senza compromettere l’ottimalità.
Pertanto, la scelta dell’euristica non è solo una questione di correttezza, ma anche di **efficienza computazionale**, ed è cruciale nel campo del machine learning e della ricerca informata.
### Dominanza tra le euristiche: criteri di efficienza
![[image-1108.png]]
Nel confronto tra due euristiche, supponiamo di avere $h_1$​ e $h_2$​, dove la prima conta semplicemente il numero di tessere fuori posto e la seconda calcola una distanza più precisa, come quella di Manhattan. In questo caso, possiamo dire che: $$h_{2}(n) \geq h_{1}(n) \quad \text{per ogni nodo n}$$Questa relazione prende il nome di **dominanza**: diciamo che h2​ _domina_ h1​.
Questa è una proprietà molto importante, perché implica che l’algoritmo A*, se usa $h_2$​, sarà **più efficiente** rispetto a quando usa $h_1$​. Infatti, ogni nodo espanso da A* con $h_2$​ sarà necessariamente espanso anche da A* con $h_1$​, mentre il contrario non è vero.
Ciò significa che A* con $h_1$​ esplorerà **più nodi**, alcuni dei quali non sono rilevanti per il raggiungimento della soluzione ottima.
#### Conviene usare euristiche a valori più alti
A patto che le euristiche siano **ammissibili** (cioè non sovrastimino mai il costo reale), e possibilmente **consistenti** (soddisfino la disuguaglianza triangolare), è sempre preferibile usare quella che fornisce valori più elevati. Questo perché:
- Una euristica ammissibile tende a sottostimare il costo rimanente.
- Una euristica che sottostima "meno" è generalmente **più informativa**.
- Più un’euristica si avvicina al costo reale, più restringe lo spazio di ricerca.
#### Esempio limite di euristica ammissibile
Consideriamo un caso estremo: un’euristica $h$ che assume valore 0 nei nodi goal, e valore 1 in tutti gli altri nodi. Formalmente: $$h(n) = \begin{cases} 0 \quad \text{se n è un nodo goal} \\ \text{1} \quad \text{altrimenti} \end{cases}$$Questa euristica è **ammissibile**, perché stima un costo di almeno 1 nei nodi non goal, il che è corretto: ci vorrà almeno una mossa per arrivare alla soluzione.
Tuttavia, questa euristica è molto simile, nelle sue “curve di livello”, a quelle dell’**algoritmo di ricerca uniforme**, dove si espande il nodo con costo cumulativo $g(n)$ minimo. Infatti, la funzione valutata da A* è: $$f(n) = g(n) + h(n)$$Nel nostro caso, $h(n)$ è quasi costante, quindi A* si comporterà quasi come la ricerca uniforme. Ciò **non migliora l'efficienza** della ricerca.
#### Vantaggi di euristiche più precise
Usare euristiche che assumono **valori maggiori** (pur rimanendo ammissibili) consente di:
- **Allungare le curve di livello** della funzione $f(n)$
- **Assottigliare la frontiera** di ricerca,
- **Orientare la ricerca** in modo più mirato verso il goal.
L’obiettivo è costruire euristiche ottimistiche, ma **quanto più vicine possibile al vero costo**.
### Come progettare euristiche in modo sistematico
Nel caso dell’8-puzzle, la struttura geometrica del problema suggeriva naturalmente alcune euristiche. Tuttavia, in problemi più complessi, non è sempre possibile trovarle in modo intuitivo.
Una strategia generale consiste nel costruire **euristiche tramite problemi rilassati**.
## Concetto di problema rilassato
![[image-1109.png]]
Un **problema rilassato** è una versione semplificata del problema originale in cui si consentono **più azioni** di quelle permesse nel problema standard. In pratica:
- L'agente può compiere tutte le azioni previste dal problema originale,
- Ma può anche compiere ulteriori azioni aggiuntive.
A livello di grafo di ricerca, ciò si traduce nell’aggiunta di **nuovi archi** tra i nodi. I nodi del grafo rimangono gli stessi, ma il numero di collegamenti aumenta. Quindi otteniamo un **super-grafo** rispetto a quello originale (super nel senso che lo contiene come sottografo).
### Proprietà delle soluzione nel problema rilassato
Le relazioni tra i due problemi sono le seguenti:
- **Ogni soluzione valida del problema originale** è anche una soluzione del problema rilassato.
- Tuttavia, **la soluzione ottima del problema originale non è necessariamente ottima** nel problema rilassato.-
Questo accade perché nel problema rilassato sono state introdotte nuove azioni (nuovi archi) che possono portare a soluzioni **più brevi**, cioè a percorsi a **costo inferiore**.
#### Euristiche derivate da problemi rilassati
Un’idea utile per costruire euristiche ammissibili consiste nell’utilizzare la **soluzione ottima di un problema rilassato** come funzione euristica per il problema originale.
Ricordiamo che, per definizione, il costo della soluzione ottima del problema rilassato è **minore o uguale** al costo della soluzione ottima del problema originale. Questo garantisce che la funzione ottenuta sia **ammissibile**, cioè non sovrastimi mai il costo effettivo. 
#### Apparente paradosso dell'efficienza
Si potrebbe però sollevare un’obiezione: per costruire questa euristica, devo prima **risolvere un altro problema** (quello rilassato), e solo successivamente usarne la soluzione per risolvere il problema originale.
Dal punto di vista computazionale, questo non sembra efficiente. Tuttavia, l’idea è che i **problemi rilassati scelti siano facilmente risolvibili**, magari **in modo analitico**, cioè senza bisogno di eseguire un algoritmo di ricerca completo.
Se si riesce a caratterizzare il costo della soluzione del problema rilassato in maniera semplice e veloce, allora abbiamo ottenuto una funzione euristica efficace e utilizzabile direttamente.
### Esempio pratico: puzzle ad 8 tessere
![[image-1110.png]]
Consideriamo il classico esempio dell’8-puzzle. Le regole del problema originale stabiliscono che si può spostare una tessera da una posizione A a una posizione B **solo se**:
- B è una cella **vuota**, e
- B è **adiacente** ad A.
Quindi, ad esempio, se la tessera "5" si trova a sinistra del vuoto, possiamo spostarla verso destra nella posizione vuota.
Ora, possiamo costruire diverse versioni **rilassate** di questo problema modificando queste restrizioni.
#### Prima versione rilassata: scambio libero tra qualsiasi due tessere
Nel primo problema rilassato, permettiamo di **scambiare liberamente** il contenuto di due qualsiasi posizioni, senza restrizioni. In pratica, ogni tessera può andare ovunque, indipendentemente dal fatto che la casella di arrivo sia vuota o adiacente.
Nel grafo degli stati, questo significa che ci sono **nuovi archi** che collegano configurazioni che prima non erano raggiungibili con una sola mossa. Per esempio, si può scambiare direttamente la tessera "7" con la "3", anche se non sono adiacenti né coinvolgono la cella vuota.
Questo problema rilassato produce una **euristica molto ottimistica**, perché permette transizioni irrealistiche nel problema originale.
#### Seconda versione rilassata: scambio solo tra tessere adiacenti
Nel secondo problema rilassato, si consente lo scambio solo tra tessere **adiacenti**, ma **non è più necessario che una delle due sia la c ella vuota**.
In questo scenario, possiamo scambiare, ad esempio, la tessera "2" con la "7", se sono adiacenti, anche se nessuna delle due è nella posizione del vuoto. Questo è meno permissivo rispetto al primo rilassamento, ma comunque più permissivo del problema originale.
Di nuovo, nel grafo degli stati, emergono nuove connessioni che non esistevano prima. Alcuni scambi che erano impossibili ora diventano validi, e quindi il costo della soluzione diminuisce.
#### Terza versione rilassata: spostamento in qualsiasi cella vuota
Nel terzo problema rilassato, si mantiene il vincolo che la tessera debba essere spostata **in una cella vuota**, ma **non si richiede più l’adiacenza**.
In altre parole, una tessera può essere spostata **in qualunque posizione vuota**, anche se non è vicina. Tuttavia, se la casella di destinazione **non è vuota**, lo spostamento non è permesso.
Questa versione mantiene una parte della struttura originale, ma consente più flessibilità rispetto al problema reale. Alcune mosse che prima richiedevano più passaggi ora possono avvenire in una sola transizione.
### Sintesi e utilizzo euristico
In ciascuno dei tre rilassamenti, stiamo **ampliando** lo spazio delle azioni possibili. Questo rende il problema più facile da risolvere e fornisce **stime inferiori** del costo reale, quindi produce euristiche **ammissibili**.
L'idea chiave è che: $$h(n) = \text{costo della soluzione ottima del problema rilassato a partire da }n$$Poiché ogni mossa permessa nel problema originale è anche permessa (o più facile) nel problema rilassato, si ha: $$h(n) \leq h^*(n)$$Dove $h^*(n)$ è il vero costo minimo per arrivare al goal. Di conseguenza, $h(n)$ è una **funzione euristica ammissibile**, e può essere usata efficacemente in algoritmi come A*.
### Esempio di trasformazione di stato
Immaginiamo di avere un sistema che può trovarsi in uno specifico **stato patologico** e che, tramite una serie di eventi o processi, possa passare a un **nuovo stato**. Consideriamo, a titolo di esempio, il passaggio della cellula dallo **stato normale** a uno stato **displastico** (cioè alterato, ma ancora reversibile).
In questa analogia, si fa riferimento a una trasformazione — ad esempio, lo **spostamento di una struttura (come la cellula "7") in una posizione nuova ("X")** — che è permessa in una versione "rilassata" del modello patologico, ma **non nel modello clinico reale**. Ciò equivale a dire che in certi schemi teorici è possibile simulare passaggi di stato che nella realtà clinico-biologica non avvengono.
Questa trasformazione appartiene a una **classe più ampia di possibilità** (super-grafo di trasformazioni) che include più di una delle condizioni patologiche definite: ad esempio, può appartenere sia al "problema 2", sia al "problema 1", e anche al "problema 3".
#### Mappatura dei problemi e loro rilassamenti
Per maggiore chiarezza possiamo associare ciascun problema a un identificativo:
- Il **problema 1** rappresenta lo stato fisiologico normale.
- Il **problema 2** è una forma rilassata, ad esempio un’alterazione cellulare minima.
- Il **problema 3** è un’altra variante, come una metaplasia (trasformazione reversibile da un tipo cellulare a un altro).
Alcune transizioni tra stati possono essere permesse in più di una di queste versioni rilassate, e ognuna rappresenta un differente livello di severità o permissività rispetto alla norma.
### Stima del costo per raggiungere lo stato patologico
La domanda è: possiamo stimare il "costo" per passare da uno stato iniziale a uno finale (ovvero, da uno stato cellulare normale a uno patologico), **senza ricorrere a un modello complesso o algoritmico**, ma basandoci solo su osservazioni e criteri analitici?
In altre parole, possiamo prevedere quanto "sforzo patologico" serva per trasformare una cellula alterata in una che rientra nei criteri della patologia in esame?
#### Prima euristica: numero di anomalie visibili (H1)
Nel primo modello rilassato, possiamo "spostare" ogni struttura patologica nella posizione corretta, ovvero riportare ogni anomalia nella norma. In questo caso, il **costo totale della trasformazione** sarà proporzionale al **numero di elementi alterati**, cioè: $$h_{1} =\text{numero di alterazioni rispetto allo stato normale}$$Questa funzione euristica, detta anche **H1**, è una misura semplice e diretta della deviazione dallo stato fisiologico.
#### Seconda euristica: distanza complessiva della condizioni normali (H2)
Nel secondo problema rilassato, possiamo usare una valutazione basata non solo sulla presenza di anomalie, ma anche sulla **distanza funzionale** o morfologica delle cellule alterate rispetto al normale. Ad esempio, se una cellula si trova in uno stato più "lontano" (in senso differenziativo, strutturale o molecolare), allora richiederà più passaggi per essere corretta.
Questa distanza può essere rappresentata come: $$h_{2} = \sum_{i = 1}^n \text{distanza}(\text{cellula}_{i}, \text{stato normale})$$Dove la distanza può essere calcolata su base istologica, immunoistochimica o genetica. Questa funzione, detta **H2**, offre una stima più precisa della gravità complessiva.
#### Euristiche ottenute da rilassamenti del problema
Ciò che risulta interessante è che sia **H1** che **H2** possono essere ottenute **senza risolvere un modello completo**, ma semplicemente ragionando sulle **versioni semplificate (rilassate)** del problema e **applicando regole analitiche**.
In sintesi:
- **H1** corrisponde al **conteggio delle anomalie**.
- **H2** corrisponde alla **distanza cumulativa dalle condizioni fisiologiche**.
Entrambe possono essere considerate **euristiche ammissibili**, cioè strumenti validi per stimare l’evoluzione patologica di un tessuto o di un organo.
#### Esercizio d'esempio: navigazione in una griglia
![[image-1111.png]]
Veniamo ora a un esempio pratico, utile per esercitarsi in vista della parte scritta dell’esame.
Immaginate un agente che si trova in una **cella di partenza verde** (start) e deve raggiungere una **cella di arrivo rossa** (goal) all’interno di una **griglia**. Le celle della griglia sono colorate e il colore definisce il **costo del movimento**:
- **Bianco**: cella libera, costo = 1
- **Azzurro**: cella difficile (es. terreno fangoso), costo = 5
- **Nero**: cella non attraversabile, costo = ∞ (cioè inaccessibile)
L’agente può muoversi **solo in orizzontale o verticale** (sopra, sotto, destra, sinistra), non in diagonale.
Questo scenario rappresenta un **problema di pathfinding**, simile alla navigazione in un labirinto, dove bisogna minimizzare il costo totale del percorso evitando ostacoli (celle nere) e preferendo passaggi meno onerosi.
### Applicazione di algoritmi euristici
Per risolvere questo problema si possono usare algoritmi come **A***, che utilizzano una **funzione euristica** per stimare il costo rimanente verso l’obiettivo.
#### Esempio di funzione euristica
![[image-1112.png]]
Nel caso del **15-puzzle** (un puzzle numerico), una semplice euristica consiste nel **conteggio delle celle fuori posto** rispetto alla configurazione obiettivo. Questo tipo di euristica è detta **analitica** perché facilmente calcolabile.
In scenari più complessi, le **funzioni euristiche possono essere composte** da più termini. Ad esempio, possiamo definire una funzione $H$ come: $$H = \alpha \cdot H_{1} + \beta \cdot H_{2}$$Dove:
- $H_{1}$: misura una proprietà del problema (distanza di Manhattan)
- $H_{2}$: misura un'altra proprietà (numero di ostacoli in blu nel percorso)
- $\alpha, \beta \in [0, 1]$: sono **pesi** che determinano l'importanza relativa dei due termini.
- Inoltre, si impone che: $$\alpha + \beta = 1$$
Scegliere un valore di $\alpha$ vicino a 1 significa dare **maggiore peso a $H_{1}$** nella valutazione del percorso. 
#### Peso dei termini nella funzione euristica
Quando si definisce una **funzione euristica composta**, come: $$H = \alpha \cdot H_{1} + \beta \cdot H_{2}$$con $\alpha + \beta = 1$ e $\alpha, \beta \in [0,1]$, si può regolare importanza relativa dei due termini $H_{1}$ e $H_{2}$.
- Se $\alpha$ è vicino a 1, si dà **maggiore importanza a $H_{1}$
- Se $\alpha$ è vicino a 0, sarà $H_{2}$ a influenzare maggiormente il valore di $H$.
### Descrizione delle euristiche $H_{1}$ e $H_{2}$
#### Euristica $H_{1}$: distanza di Manhattan
L'euristica $H_{1}$ è la **distanza di Manhattan** tra un nodo $N$ e il nodo obiettivo (goal). Questa distanza si calcola come la somma delle distanze verticali e orizzontali, ignorando ostacoli o costi diversi delle celle.
Esempi: 
- Se da un nodo $S$ al goal ci sono tre spostamenti ortogonali, allora: $$H_{1}(S) = 3$$
- Se da un altro nodo sono necessari 3 spostamenti orizzontali e 1 verticale: $$H_{1} = 3 + 1 = 4$$Questa euristica è **semplice** e misura quanto manca al goal in termini di distanza pura, **senza considerare il costo effettivo del percorso**.
#### Euristica $H_{2}$: celle costose adiacenti
L’euristica $H_{2}$​ misura la **pericolosità del nodo attuale**, contando quante **celle azzurre (cioè costose)** si trovano tra le 8 celle adiacenti (sopra, sotto, destra, sinistra, e diagonali).
Più celle azzurre ci sono intorno, maggiore è il rischio che il percorso passi attraverso zone ad alto costo.
**Nota**: $H_1$​ non tiene conto dei costi delle celle, ma solo della distanza. $H_2$​ introduce una **valutazione locale del rischio**, complementare a quella di $H_{1}$.
#### Estensione e varianti dell'euristica
Esistono anche **varianti** di $H_{2}$, ad esempio:
- Una funzione $H_{3}$​ che conta le **celle nere** (inaccessibili) tra quelle adiacenti.
- Una versione modificata di $H_{2}$​ che tiene conto **sia delle celle azzurre che nere**, ponderando i due tipi di ostacoli.
In questo esercizio, però, si utilizza **solo la versione standard di $H_{2}$​**, che considera esclusivamente le celle azzurre.
#### Ammissibilità dell'euristica
È importante ricordare che **non tutte le euristiche sono ammissibili**. Un’euristica è ammissibile se **non sovrastima mai** il costo effettivo per arrivare al goal, e in particolare: $$H(goal) = 0$$Nel nostro caso, però, se si osserva il valore di $H_2$​ in corrispondenza del goal, si nota che **potrebbe essere maggiore di 0** (ad esempio, se c’è una cella azzurra intorno al goal). Quindi: $$H(\text{goal}) = 1 > 0$$Il che **viola la condizione di ammissibilità**.
#### Conseguenze sull'ottimalità
Poiché l’euristica non è ammissibile, **l’algoritmo A*** potrebbe **non trovare la soluzione ottima**. Il teorema che garantisce l’ottimalità in presenza di euristiche ammissibili non si applica più. Quindi:
- **Non è garantito** che il percorso trovato sia il più economico.
- **La scelta di α** influenza il risultato, ma non esiste un valore che assicuri sempre l’ottimalità.
#### Cosa viene richiesto nell'esercizio
Il compito consiste nel:
1. **Scegliere un valore di** $\alpha$ (da cui segue $\beta = 1 - \alpha$)
2. **Eseguire l'algoritmo A**\* utilizzando la funzione $H = \alpha \cdot H_{1} + \beta \cdot H_{2}$
3. **Verificare se la soluzione ottenuta è ottima**
4. **Commentare a posteriori** se la scelta di $\alpha$ è stata adeguata
Non è necessario che la scelta porti alla soluzione ottima, ma **è fondamentale valutare criticamente il risultato ottenuto**.
#### Esecuzione dell'algoritmo A*
Vediamo ora i primi passi dell’algoritmo, a partire da un esempio pratico.
Nel nostro scenario:
- Passare **attraverso celle azzurre** ha un costo elevato (es. 5 per cella).
- Passare **attraverso celle bianche** ha un costo basso (1 per cella).
Esempio:
- Il percorso superiore attraversa 2 celle azzurre: costo totale = 2 * 5 = 10
- Il percorso inferiore attraversa 8 celle bianche: costo totale = 8 * 1 = 8
Quindi, in questo caso, il **percorso ottimale** è quello che attraversa solo celle bianche.
#### Scelta iniziale dei pesi
Una scelta ragionevole dei pesi potrebbe essere: $$\alpha = 0.9, \quad \beta = 0.1$$Questo significa che si dà **priorità alla distanza di Manhattan**, ma si tiene comunque conto, in misura minore, della pericolosità locale del nodo.
Tuttavia, anche con questa scelta, **l’euristica rimane non ammissibile**, quindi l’algoritmo A* **potrebbe non restituire il percorso migliore**. È perciò essenziale analizzare criticamente il comportamento dell’algoritmo una volta eseguito.
#### Importanza relativa delle euristiche H1 e H2
In questo scenario, la mappa presenta un numero limitato di celle azzurre, ovvero celle con un alto costo di attraversamento. Per questo motivo, non è necessario dare troppo peso a H2, l'euristica che tiene conto del numero di celle azzurre adiacenti. Si preferisce invece focalizzarsi maggiormente su H1, che rappresenta la distanza di Manhattan dal nodo corrente al nodo obiettivo (goal).
Un'altra motivazione per scegliere un valore elevato di $\alpha = 0.9$ è pratica: l’esecuzione dell’algoritmo è già stata effettuata con questo valore, e quindi si prosegue con coerenza.
#### Inizio dell'algoritmo A*
Si parte con l’esecuzione dell’algoritmo A*. Il primo passo consiste nel considerare i nodi adiacenti a quello iniziale. Supponiamo di adottare una notazione del tipo `riga-colonna`, per cui il nodo 1-2 rappresenta la cella nella prima riga e seconda colonna (una cella azzurra), e il nodo 2-1 si trova nella seconda riga e prima colonna.
Questa notazione è utile per mantenere chiarezza nello stato di esplorazione.
##### Calcolo della funzione $F$
Per ogni nodo, la funzione di valutazione è definita come: $$f(n) = g(n) + h(n)$$dove $g(n)$ è il costo effettivo del percorso dal nodo iniziale a $n$, e $h(n)$ è una combinazione lineare tra le due euristiche.  $$h(n) = \alpha \cdot h_{1}(n) + \beta \cdot h_{2}(n)$$
###### Nodo 1-2
- **Costo G:** Il nodo 1-2 è una cella azzurra, quindi il costo di attraversamento è 5.
- **H1:** La distanza di Manhattan dal nodo 1-2 al goal è 2.
- **H2:** Tra le celle adiacenti, ce n'è una sola azzurra, quindi il valore è 1.
Il calcolo complessivo diventa: $$f(1,2) = 5 + (0.9 \cdot 2 + 0.1 \cdot 1) = 5 + 1.8 + 0.1 = 6.9$$
###### Nodo 2-1
- **Costo G:** Questa è una cella bianca, quindi $G=1$.
- **H1:** La distanza di Manhattan al goal è 4.
- **H2:** Nessuna delle celle adiacenti è azzurra, quindi $H_2 = 0$.
Il calcolo diventa: $$F(2,1) = 4.6$$
##### Espansione dei nodi
Poiché tra i due nodi in frontiera $F(2\text{-}1) < F(1\text{-}2)$, il nodo 2-1 viene espanso per primo. I suoi figli sono i nodi adiacenti, nel nostro caso la cella 3-1.
Il processo continua con il calcolo di $F(3\text{-}1)$, e l’algoritmo A* prosegue scegliendo di volta in volta il nodo con il valore di $F$ più basso. Si prosegue in questo modo finché non si raggiunge il nodo obiettivo (goal).