# Problema della ricerca e rappresentazione dell'ambiente
In precedenti lezioni abbiamo affrontato il problema della ricerca in ambienti rappresentabili tramite grafi. In questo contesto, i **nodi del grafo** rappresentano gli **stati** in cui l'agente può trovarsi, mentre gli **archi** descrivono le possibili transizioni da uno stato all’altro, a seconda delle azioni disponibili.
L'obiettivo della ricerca è individuare un **nodo obiettivo**, ovvero uno stato in cui l'agente soddisfa la propria condizione di goal. Per farlo, è necessario esplorare il grafo in modo sistematico, applicando specifici algoritmi.
## Elementi fondamentali della ricerca
Abbiamo introdotto alcuni concetti fondamentali:
- **Grafo di ricerca**: struttura che descrive lo spazio degli stati.
- **Albero di ricerca**: rappresentazione gerarchica dell’esplorazione, in cui:
    - La **radice** corrisponde allo stato iniziale;
    - Le **foglie** rappresentano gli stati ancora da esplorare o quelli terminali.
- **Frontiera (o coda dei nodi aperti)**: insieme degli stati che l'agente deve ancora esplorare. È l'elemento cruciale che distingue i diversi algoritmi di ricerca.
In base al modo in cui la frontiera viene gestita, otteniamo vari algoritmi, ciascuno con comportamenti e proprietà specifici.
## Ricerca in ampiezza (Breadth-First Search)
Il primo algoritmo studiato è la **ricerca in ampiezza**. In questo metodo, la frontiera viene gestita come una **coda FIFO** (First-In, First-Out). I nodi vengono inseriti in fondo alla coda man mano che vengono generati, e vengono estratti dall'inizio per l'espansione. Di conseguenza, i nodi vengono esplorati nell’ordine in cui sono stati inseriti.
Una particolarità implementativa riguarda il **test del goal**: invece di verificare se un nodo soddisfa il goal durante l’espansione, la verifica viene effettuata nel momento in cui i figli del nodo espanso vengono generati e inseriti nella frontiera. Questo offre un piccolo vantaggio computazionale.
### Ordine di espansione dei nodi
L’algoritmo esplora i nodi in ordine di **profondità crescente**:
- Prima i nodi a profondità 0 (la radice),
- poi quelli a profondità 1 (i figli della radice),
- quindi quelli a profondità 2, e così via.
Una conseguenza importante di questo comportamento è che **la ricerca in ampiezza trova sempre il cammino più corto**, in termini di numero di passi, verso il nodo obiettivo.
### Ottimalità della ricerca in ampiezza
La proprietà sopra menzionata implica che la ricerca in ampiezza può trovare una **soluzione ottima**, ma solo a una condizione: **tutte le azioni devono avere lo stesso costo**.
> Se i costi delle azioni sono uniformi, allora il cammino più corto (in termini di profondità) coincide anche con quello a **costo minimo**.

### Completezza della ricerca in ampiezza
Un altro vantaggio dell’algoritmo è la sua **completezza**: se esiste una soluzione, la ricerca in ampiezza la troverà, a condizione che:
- La **profondità del nodo obiettivo** sia finita;
- Il **fattore di diramazione** (branching factor), cioè il numero massimo di figli generati da ogni nodo, sia finito.
### Analisi della complessità
![[image-1071.png]]
Per analizzare la complessità computazionale della ricerca in ampiezza, ipotizziamo che ogni nodo generi al massimo $b$ figli (dove $b$ è il **fattore di diramazione**) e che il nodo obiettivo si trovi a profondità $d$.
A ogni livello dell’albero di ricerca, il numero di nodi generati cresce esponenzialmente:
- Livello 0 (radice): 1 nodo
- Livello 1: b nodi
- Livello 2: $b^2$ nodi
- Livello 3: $b^3$ nodi
- ...
- Livello $d: b^d$ nodi. 
Il numero totale di nodi generati fino al livello $d$ è: $$\sum_{i = 0}^d b^i = \frac{b^{d + 1} -1}{b-1}$$Questa è la **complessità in termini di tempo**, poiché ogni nodo deve essere espanso. La **complessità in spazio** è anch’essa esponenziale, perché tutti i nodi presenti nella frontiera devono essere mantenuti in memoria.
Il numero totale di nodi espansi è quindi nella forma: $$1 + b + b^2 + b^3 + \dots + b^D$$Poiché il termine dominante in questa somma è $B^D$, possiamo descrivere la **complessità temporale** in notazione asintotica come: $$\mathcal O(b^d)$$Questa notazione, già incontrata probabilmente in analisi matematica o in informatica, ci permette di esprimere il comportamento dell’algoritmo **al crescere di** $b$ e $d$, ignorando costanti e termini di ordine inferiore. 
#### Ottimizzazione del goal test
Se l’algoritmo applicasse il **test del goal nel momento in cui espande un nodo**, allora sarebbe necessario generare anche i figli di quel nodo prima di verificare se uno di essi è la soluzione. In tal caso, l’algoritmo dovrebbe esplorare anche il livello $d + 1$, portando la complessità a: $$\mathcal O (b^{d + 1})$$Invece, nella versione ottimizzata dell’algoritmo (quella che abbiamo considerato), il test sul goal viene eseguito **al momento in cui un nodo viene inserito nella frontiera**, e non durante l'espansione. Questo consente di evitare l'esplorazione di un livello aggiuntivo e, di conseguenza, **riduce la complessità temporale di un ordine di grandezza**, mantenendola a: $$\mathcal O(b^d)$$Sebbene il guadagno non sia enorme, rappresenta comunque un’ottimizzazione significativa in contesti con alti valori di $b$ e $d$.
### Complessità spaziale della ricerca in ampiezza
La **complessità spaziale** riguarda la quantità di memoria necessaria durante l'esecuzione dell’algoritmo. Questa si misura principalmente in base a:
1. Il numero di nodi presenti nella **frontiera** (ovvero i nodi generati ma non ancora espansi).
2. Il numero di nodi esplorati e memorizzati nell’**explored set** (l’insieme degli stati già visitati per evitare esplorazioni ripetute). 
Poiché la soluzione si trova a livello $D$, durante l'esplorazione vengono espansi nodi fino alla profondità $d-1$. Pertanto:
- **L'explored set** conterrà tutti i nodi fino a livello $d -1$
- La **frontiera** potrà contenere, al massimo, tutti i nodi del livello $D$.
La **complessità spaziale** è quindi anch’essa esponenziale: $$\mathcal O(b^d)$$Infatti, anche se l’algoritmo non memorizza esplicitamente tutti i nodi generati, la frontiera deve contenere un numero di nodi che cresce con la profondità, specialmente se il nodo obiettivo si trova nei livelli più profondi.
#### Esempio esplicativo
Supponiamo che il fattore di diramazione sia $B = 3$ e che la soluzione si trovi al livello $D = 2$
1. **Inizialmente**, la frontiera contiene solo la **radice**.
2. Dopo l’espansione della radice, vengono aggiunti alla frontiera i suoi tre figli (livello 1).
3. Il primo nodo di livello 1 viene espanso. Se nessuno dei suoi figli (livello 2) soddisfa il goal, si passa al secondo nodo del livello 1.
4. Se uno dei figli del secondo nodo soddisfa il goal, l’algoritmo si arresta.
Nel **miglior caso**, il goal viene trovato tra i figli del primo nodo espanso a livello 1, e quindi pochi nodi vengono memorizzati:
- Nell’explored set finiranno solo:
    - La radice,
    - Il primo nodo del livello 1 espanso,
    - Eventualmente i suoi figli generati.
Nel **caso peggiore**, il goal si trova tra i figli dell’ultimo nodo a livello 1, e l’explored set dovrà contenere tutti i nodi di livello 0 e 1. Tuttavia, **nessun nodo del livello 2** (eccetto i figli del nodo finale esplorato) verrà conservato permanentemente, poiché la ricerca si arresta non appena trova il goal.
##### Dimensioni di explored set e frontiera nella ricerca in ampiezza
Nel caso della ricerca in ampiezza, l’insieme degli **stati esplorati** (explored set) conterrà, al massimo, tutti i nodi fino al livello immediatamente precedente rispetto alla profondità del nodo obiettivo (goal).
Al contrario, la **frontiera** potrà arrivare a contenere un numero di nodi massimo proprio quando la soluzione si trova **all’ultimo posto** del livello in cui è presente il goal. Questo è considerato il **caso peggiore**, perché tutti i nodi di quel livello saranno stati generati ma nessuno di essi sarà ancora stato espanso.
Nel caso generale, se il nodo obiettivo si trova a profondità $D$ e il fattore di ramificazione è $B$, la **frontiera** può contenere fino a $b^d$ nodi. Per esempio, con $B = 3$ e $D = 2$ avremo: $$3^2 = 9 \text{ nodi nella frontiera}$$In sintesi:
- L'**explored set** avrà al massimo $\mathcal O(b^{d - 1})$ nodi
- La **frontiera**, nel caso peggiore, potrà contenere $\mathcal O(b^d)$ nodi. 
#### Proprietà della ricerca in ampiezza
La ricerca in ampiezza presenta alcuni **vantaggi** importanti:
- È **completa**, ovvero garantisce di trovare una soluzione se esiste.
- È **ottimale** solo se **tutte le azioni hanno lo stesso costo**.
Tuttavia, presenta anche **limiti significativi**:
- Non garantisce l’**ottimalità** quando i costi delle azioni variano.
- Ha una **complessità spaziale e temporale esponenziale**, che la rende poco efficiente per problemi complessi o con spazio di ricerca molto grande.
In particolare, la ricerca in ampiezza trova la **soluzione a profondità minima**, ma questo non implica necessariamente che sia anche la **soluzione ottima in termini di costo**. È possibile, infatti, che esista una soluzione più profonda (cioè con più azioni), ma il cui **costo complessivo sia inferiore**, perché le azioni coinvolte sono meno costose.
### Migliorare l'ottimalità: coda di priorità
![[image-1072.png]]
Per gestire situazioni in cui **le azioni hanno costi differenti**, l’algoritmo può essere modificato per considerare il **costo accumulato del percorso** anziché solo la profondità.
A tal fine, invece di usare una semplice coda FIFO per la frontiera, si utilizza una **coda di priorità**. Questo tipo di struttura assegna un livello di urgenza a ciascun nodo in base a una **funzione di priorità**, estraendo per primo il nodo con la priorità più alta (cioè con valore più basso).
#### Definizione della funzione di costo
La funzione di priorità viene implementata tramite una funzione detta $g(n)$, che rappresenta: $$g(n) = \text{ costo totale del cammino dalla radice al nodo }n$$Questa funzione viene calcolata ogni volta che si inserisce un nodo nella frontiera. Poiché, per inserire un nodo, è necessario aver già trovato un cammino dalla radice a quel nodo, il costo $g(n)$ è sempre **disponibile** e noto nel momento in cui il nodo viene generato. 
#### Nuovo criterio di estrazione
Con questa modifica, l’algoritmo estrae dalla frontiera **il nodo con il costo** $g(n)$ **più basso**, invece del nodo semplicemente più "vecchio" nella coda. 
Questo approccio permette di:
- **Gestire in modo ottimale azioni con costi diversi**.
- Avvicinarsi alle tecniche di ricerca informata come l’**Uniform Cost Search**, che garantisce l’ottimalità anche quando le azioni hanno costi variabili.
#### Struttura generale dell'algoritmo di ricerca con costo uniforme
![[image-1073.png]]
L’algoritmo di ricerca che utilizza il **costo cumulativo** (come nel caso della Uniform Cost Search) segue una struttura iterativa ben definita. Inizialmente:
- La **frontiera** viene inizializzata con lo **stato iniziale** (radice).
- L’insieme degli **stati esplorati**, indicato come $E$, è inizialmente vuoto
Successivamente, in un ciclo
1. Se la frontiera è vuota e il nodo obiettivo non è stato trovato, **non esiste soluzione**.
2. Altrimenti, si seleziona il nodo $n$ nella frontiera che ha il **valore minimo di costo** secondo la funzione $g(n)$, che misura il costo totale del cammino dalla radice fino a $n$.
3. Il nodo $n$ viene rimosso dalla frontiera ed espanso.
##### Differenza con la ricerca in ampiezza
Rispetto alla classica **ricerca in ampiezza**, c’è una differenza fondamentale: il **test sul goal** viene eseguito **sul nodo che si sta espandendo**, non sui suoi figli. Nella ricerca in ampiezza, infatti, il test veniva anticipato ai figli, guadagnando un livello di profondità.
Nel caso della ricerca con costo uniforme, invece:
- I figli vengono aggiunti alla frontiera **solo se** non sono già stati esplorati o se **esiste un percorso con costo minore** rispetto a quello già noto.
- In particolare, per ogni figlio $c$ del nodo $n$: 
	- Se $c \not \in E$ e $c \not \in F$, allora lo si aggiunge alla frontiera
	- Se $c \in F$ ma il nuovo cammino ha un costo minore, si **aggiorna il valore** di $g(n)$ nella frontiera. 
#### Perchè non testare il goal sui figli
![[image-1074.png]]
Testare il goal sui figli, come avviene nella ricerca in ampiezza, potrebbe portare a **trovare una soluzione non ottima**. Infatti, mentre sappiamo che il nodo n che stiamo espandendo ha il **costo minimo** tra tutti i nodi della frontiera (grazie alla coda di priorità ordinata per $g(n)$), **non abbiamo la stessa garanzia per i suoi figli**.
È possibile, infatti, che un determinato figlio possa essere raggiunto **in futuro** con un percorso più economico. Se testassimo il goal subito su un figlio, potremmo **fermarci prematuramente su una soluzione subottima**.
Espandendo invece solo i nodi con costo minimo e testando il goal **al momento della loro espansione**, garantiamo che **quando troviamo il goal, lo facciamo nel modo più economico possibile**.
#### Ottimalità dell'algoritmo
Questa strategia ha un costo computazionale leggermente maggiore (perché i goal possono essere testati più tardi), ma offre un **grande vantaggio teorico**: **l’ottimalità della soluzione**.
Infatti, un'importante proprietà della ricerca con costo uniforme è che **ogni nodo espanso è raggiunto attraverso il cammino più economico possibile**. Questa proprietà **non si estende ai suoi figli**, motivo per cui non si esegue il test goal su di essi.
#### Esempio di esecuzione
![[image-1075.png]]
Consideriamo ora un esempio di esecuzione dell’algoritmo su un **sottografo** già analizzato in precedenza.
- Supponiamo di voler arrivare a un nodo specifico, ad esempio il nodo $M$
- Si inizia inserendo il nodo iniziale $S$ nella frontiera
- La frontiera, in questo caso, è una **coda di priorità**, che ordina i nodi in base al valore della funzione $g$
Per ogni nodo inserito, come $S$, è necessario associare anche il valore di $g(S)$, che rappresenta il **costo accumulato** per raggiungerlo. Ad esempio: $$g(S) = 0 \quad (\text{perchè è il nodo iniziale})$$Quando si generano i figli di $S$, ciascuno riceve un valore $g$ calcolato come: $$g(c) = g(S) + \text{costo}(S, c)$$Ogni nodo viene quindi inserito nella coda di priorità con il proprio valore di $g$, garantendo che il nodo successivo da espandere sarà sempre quello con **costo complessivo minore**. 
##### Inizializzazione dell'algoritmo: valore della funzione G
All'inizio dell'esecuzione dell'algoritmo, assegniamo al nodo iniziale $S$ un valore della funzione $G$ pari a zero, poiché rappresenta il punto di partenza. $$g(S) = 0$$In questa fase, l'insieme dei nodi esplorati (o "explored set") è vuoot, e la frontiera (o "frontier"), che tiene traccia dei nodi da espandere, contiene solo il nodo $S$.
##### Espansione del nodo iniziale
Il primo passo consiste nell'estrarre il nodo con il valore $G$ minimo dalla frontiera. Dato che c'è un solo elemento, estraiamo $S$. Dopo averlo espanso, lo aggiungiamo all'insieme dei nodi esplorati. 
Esaminiamo quindi i figli di $S$. Se un figlio non è presente nè l'insieme dei nodi esplorati, nè della frontiera, possiamo aggiungerlo alla frontiera. Supponiamo che $S$ abbia due figli: $R_{80}$ e $R_{99}$, con costi di 80 e 99. 
##### Espansione del nodo con G minimo
Estraiamo ora dalla frontiera il valore con $G$ più basso: $R_{80}$. Effettuiamo allora il _goal test_ su $R_{80}$: se non è il nodo obiettivo, ne si analizzano i figli
Supponiamo che uno dei suoi figli sia $S$, già presente nell'insieme dei nodi esplorati. In tal caso, non lo consideriamo ulteriromente, evitando così cicli unitili e duplicazioni nella frontiera. Senza questo controllo, $S$ potrebbe rientrare nella frontiera con un nuovo costo.
Tuttavia, utilizziamo l’insieme dei nodi esplorati proprio per evitare questo tipo di problemi. Consideriamo quindi solo i figli non ancora visitati e non presenti nella frontiera. Supponiamo che uno di questi sia un nodo $T$ con azione pari a 97. Questo significa che: $$g(T) = g(R_{80}) + 97 = 177$$Aggiungiamo ora $T$ alla frontiera e spostiamo $R_{80}$ nell'insieme dei nodi esplorati. 
La frontiera sarà quindi data da: $$F = \{ R_{99}, T_{177} \}$$
##### Espansione successiva
Proseguiamo estraendo il prossimo nodo con valore minimo, cioè **T**. Anche in questo caso, il **goal test** fallisce.
Il figlio di $T$ è il nodo $F$, che non è presente nè in frontiera, nè in **explored set**, quindi può essere aggiunto alla frontiera: $$g(F) = 177 + 135 = 312$$Aggiorniamo nuovamente: $$F = \{ R_{99}, F_{312} \}$$Aggiungiamo anche $T$ nell'explored set. 
##### Espansione del nodo $R_{99}$
Estraiamo quindi $R_{99}$, dal costo minore di $F_{312}$. Anche qui il goal test fallisce. I figli di $R_{99}$ sono, $S$ e $B$. $S$ è già nell'**explored set**, quindi viene ignorato. $B$ si trova invece nella frontiera, ma a costo maggiore. 
Calcoliamo quindi di nuovo il costo: $$g(B) = g(R_{99}) + \text{costo}(R_{99}, B) \Rightarrow g(B) = 99  + 211 = 310$$Dato che $310 < 312$, allora aggiorniamo la frontiera in: $$F = \{ B_{310}, F_{312} \}$$
##### Espansione del nodo $F_{312}$
Ora estraiamo $F_{312}$, il goal test fallisce anche qui
Espandendo $F$, troviamo due figli: $B$ e $P$.
$B$ è già presente nella fronteira con costo di 310. Calcoliamo però se il nuovo cammino tramite $F$ risulta più conveniente. $$g(B) = g(F) + \text{costo}(F, B) =312 + 187 = 499$$Dato che $499 > 310$, non aggiorniamo la frontiera per $B$. Aggiungiamo invece il nodo $P$: $$G(P) = 312 + \text{costo}(F \rightarrow P) = 312 + 80 = 392$$Aggiorniamo quindi la frontiera: $$F = \{ B_{310}, P_{392} \}$$
##### Ultima espansione e conclusione
A questo punto estraiamo $B$ dalla frontiera. Il **goal test** viene eseguito sul nodo e risulta **positivo**: abbiamo trovato lo stato obiettivo. 
L'algoritmo restituisce quindi $B$, con valore di costo minimo uguale a: $$g(B) = 310$$e risulta al cammino minimo che collega la radice $S$ e a $B$.
L’uso dell’**Explored Set** è fondamentale per evitare l’espansione di nodi già visitati e prevenire loop o calcoli ridondanti. Inoltre, il fatto che il goal test venga effettuato **sul nodo espanso e non sui suoi figli** è ciò che garantisce l’ottimalità della soluzione, poiché solo in quel momento abbiamo la certezza che il costo $G$ associato al nodo è il minimo possibile
#### Ricostruzione del percorso ottimo
Il percorso ottimo viene ricavato risalendo dal nodo goal (di arrivo) fino alla radice, seguendo i riferimenti ai predecessori. Una volta ottenuta la sequenza, questa viene invertita per ricostruire il cammino corretto dalla radice al goal. Per esempio, un percorso ottenuto potrebbe essere: **C → D → U → R → ... → Goal**.
### Importanza del goal test nel punto giusto
Una riflessione importante riguarda il momento in cui viene eseguito il _goal test_. Se questo fosse eseguito sui **figli di un nodo appena espanso**, come accade nell’algoritmo di ricerca in ampiezza (_Breadth-First Search_), si potrebbe ottenere una soluzione **non ottima**.
Nel nostro esempio, il nodo _Bucharest_ era già stato generato come figlio prima dell’espansione che ha portato alla soluzione ottima. Se il goal test fosse stato applicato prematuramente, Bucharest sarebbe stato accettato come soluzione prima di trovare il percorso realmente ottimale.
### Goal test al momento della rimozione della frontiera
Il comportamento corretto nell’algoritmo di ricerca a costo uniforme (_Uniform Cost Search_) è quello di eseguire il goal test **quando un nodo viene rimosso dalla frontiera**, non quando viene generato. Questo garantisce che il valore di $g(n)$, , ovvero il costo per raggiungere il nodo dalla radice, sia **minimo** tra tutti i percorsi possibili per quel nodo.
In altre parole, quando un nodo viene selezionato per l'espansione:
- Il valore $g(n)$ corrisponde al costo minimo per arrivare a quel nodo.
- Se il goal test ha esito positivo, il nodo rappresenta sicuramente una **soluzione ottima**.
#### Necessità di costi non negativi
Una condizione fondamentale per la correttezza dell’algoritmo è che tutti i costi delle azioni siano **non negativi**, ovvero: $$\forall a, \quad \text{costo}(a) \geq 0$$Infatti, se esistessero azioni con costi negativi, l’algoritmo potrebbe espandere ciclicamente alcuni nodi per ridurre il costo totale, portando a una **ricorsione infinita** e impedendo la corretta determinazione di un percorso ottimale.
#### Ordine di espansione dei nodi
![[image-1076.png]]
Nel caso della ricerca in ampiezza, l’espansione avviene seguendo la profondità dei nodi: prima quelli a profondità 0, poi a profondità 1, e così via.
Invece, nella ricerca a costo uniforme, i nodi vengono espansi in ordine di **costo cumulativo minimo** dalla radice. Questo significa che l’algoritmo dà priorità ai nodi più vicini alla radice in termini di costo, e non in termini di numero di passi.
#### Quando la ricerca a costo uniforme diventa ricerca in ampiezza
Nel caso in cui tutte le azioni abbiano **lo stesso costo**, ad esempio 1, la ricerca a costo uniforme si comporta esattamente come la ricerca in ampiezza, con una sola differenza:  
il _goal test_ nella ricerca in ampiezza viene effettuato sui **figli** durante la generazione, mentre nella ricerca a costo uniforme viene effettuato **al momento della rimozione del nodo dalla frontiera**.
Quindi
- Ordine di espansione dei nodi: **identico**
- Percorso restituito: **identico**
- Differenza: solo nel **momento del goal test**, che può causare un numero diverso di cicli.
##### Ottimalità e complessità
L’algoritmo di ricerca a costo uniforme:
- Fornisce sempre una **soluzione ottima**, se i costi sono non negativi.
- È una generalizzazione della ricerca in ampiezza.
- È più efficiente in termini di **qualità della soluzione**, ma può richiedere più risorse computazionali in termini di memoria e tempo, a seconda della distribuzione dei costi.
Nel prosieguo dell’analisi, è possibile discutere la **complessità temporale e spaziale** dell’algoritmo, per confrontarla con altre strategie di ricerca.
#### Definizioni chiave $C^*$ e $\epsilon$
In un contesto di ricerca a costo uniforme, definiamo: 
- $C^*$: **il costo della soluzione ottima**, ovvero la somma dei costi delle azioni che compongono il percorso migliore. Ad esempio, in un certo problema, potremmo avere $$C^* = 278$$
- $\epsilon$ è il **costo minimo** tra tutte le azioni possibili. Si assume che tutte le azioni abbiano **costo positivo**, quindi non sono ammessi costi nulli o negativi. 
Queste due grandezze sono fondamentali per comprendere la **complessità** dell’algoritmo di ricerca a costo uniforme.
#### Complessità spaziale e temporale
Sotto le ipotesi sopra, la **complessità sia spaziale che temporale** dell’algoritmo è data dalla seguente formula: $$\mathcal O\left(b^{1 + \left \lfloor \frac{C^*} {\epsilon} \right \rfloor}\right)$$Dove:
- $b$: fattore di ramificazione dell'albero di ricerca (numero massimo di figli per ogni nodo)
- $\lfloor \cdot \rfloor$: **funzione floor**, cioè la parte intera inferiore di un numero reale
Questa espressione ci dice che il numero di nodi che l’algoritmo potrebbe dover espandere (e quindi anche tenere in memoria) **cresce esponenzialmente** in base al rapporto tra $C^*$ e $\epsilon$
##### Implicazioni della formula
Da questa formula si deducono due conseguenze importanti:
1. **Crescita diretta rispetto a** $C^*$
   Più è alto il costo della soluzione ottima $C^*$, più nodi dovranno essere espansi, quindi **aumentano tempo e spazi necessari**
2. **Crescita inversa rispetto a $\epsilon$**
   Più è piccolo il costo minimo di un’azione $\epsilon$, maggiore sarà il numero di azioni necessarie per raggiungere $C^*$, quindi anche in questo caso **aumentano tempo e spazio necessari**
In breve: 
- $C^*$ $\uparrow \Rightarrow$ complessità $\uparrow$
- $\epsilon \downarrow \Rightarrow$ complessità $\uparrow$
##### Esempio di caso pessimo
Immaginiamo un grafo in cui esiste un percorso alternativo da **Sibiu** a **Bucharest**, composto da molti piccoli passi, ciascuno con costo $\epsilon = 1$. Anche se il costo totale della soluzione è corretto ($C^* = 278$), il numero di azioni potrebbe essere molto alto (quasi 278), richiedendo l'espansione di **un numero enorme di nodi** per trovarlo. 
Questo rappresenta un **caso pessimo** per l’algoritmo, dove le prestazioni degradano notevolmente a causa della profondità elevata e dei piccoli incrementi di costo per ciascun passo.
##### Complessità e struttura dell'albero di ricerca
L’analogia visiva è quella di un **albero molto profondo** (cioè con un numero elevato di azioni per arrivare al goal), ma con **rami sottili**, poiché ogni azione ha un impatto minimo sul costo totale. In questi scenari, anche se la soluzione è tecnicamente ottima, la sua ricerca può essere molto dispendiosa.
#### Caso particolare: azioni con costo uguale
Se tutte le azioni hanno lo stesso costo, la ricerca a costo uniforme si comporta esattamente come la **ricerca in ampiezza**, a parte un’unica differenza:  
**il momento in cui viene eseguito il goal test**.
- Ricerca in ampiezza: goal test sui **figli**
- Ricerca a costo uniforme: goal test sui **nodi espansi**
Tuttavia, in termini di ordine di espansione, comportamento e garanzia di ottimalità, i due algoritmi coincidono.
#### Strategie di ricerca: da ricerca in ampiezza a quella a costo uniforme
Nel contesto del machine learning e più in generale dell’intelligenza artificiale, le strategie di ricerca sono fondamentali per esplorare lo spazio degli stati alla ricerca di soluzioni ottime. Due esempi noti sono la **ricerca in ampiezza** (Breadth-First Search) e la **ricerca a costo uniforme** (Uniform-Cost Search).
Entrambe possono essere viste come istanze dell'**algoritmo di ricerca generale**, che gestisce i nodi tramite una struttura chiamata **frontiera** (o fringe), ma con una **priorità** diversa:
- La ricerca in ampiezza tratta i nodi in ordine di profondità crescente.
- La ricerca a costo uniforme assegna priorità ai nodi con costo cumulativo minore.
In un certo senso, possiamo immaginare che l’ultimo nodo inserito nella frontiera sia il primo a essere espanso **in caso di parità di priorità**, e comunque sarà tendenzialmente **più profondo** rispetto a quelli già espansi.
#### Algoritmo generale e scrittura ricorsiva
L’algoritmo di ricerca può essere implementato secondo lo schema standard visto in precedenza, dove si definisce una funzione generale che gestisce la frontiera, espande i nodi e tiene traccia degli stati già visitati.
Tuttavia, è possibile **scrivere una versione ricorsiva** dell’algoritmo, molto più compatta ed elegante. L’idea è la seguente:
```python
def ricerca(nodo):
    if is_goal(nodo):
        return nodo
    for figlio in figli(nodo):
        risultato = ricerca(figlio)
        if risultato is not None:
            return risultato
    return None
```
Questa funzione prende in input un nodo dello spazio degli stati e:
- Verifica se è un **goal**.
- Se non lo è, richiama **ricorsivamente** la stessa funzione su ciascuno dei suoi figli.
- Se nessuno dei figli porta a una soluzione, restituisce `None`.
Questa rappresentazione è utile per evidenziare la **struttura ad albero** della ricerca.
##### Mancanza di stato visitati e possibili problemi
Una differenza importante rispetto alla formulazione iterativa è che **la versione ricorsiva non gestisce esplicitamente l’insieme degli stati già esplorati** (solitamente chiamato $E$). Questo può portare a **problemi seri**, come:
- Espansione ripetuta degli stessi nodi.
- Cicli infiniti in presenza di **loop** nel grafo degli stati.
- Inefficienza, con esplorazioni inutili e costose.
È quindi fondamentale ricordare che un’implementazione pratica deve includere un **meccanismo per evitare l'esplorazione ridondante** degli stessi stati.
#### Analisi dell'espansione dei nodi: esempio
Vediamo ora un esempio pratico per capire in quale ordine vengono espansi i nodi.
1. Inizialmente, la frontiera contiene solo il nodo iniziale $A$
2. Vengono generati i figli di $A$, ad esempio $B$ e $C$, e inseriti nella frontiera. 
3. Si procede espandendo il primo nodo della frontiera (es. $B$), generando i suoi figli (es. $D, E$), che a loro volta vengono inseriti. 
4. Se non esiste un ordinamento chiaro tra i figli (stesso costo, stessa profondità), la scelta del nodo da espandere può essere arbitraria (es. il primo da sinistra).
Seguendo questo approccio, possiamo costruire una possibile sequenza di espansione: $$A \rightarrow B \rightarrow D \rightarrow E \rightarrow C \rightarrow \dots$$In questo scenario, i nodi vengono espansi secondo la loro **profondità** o **costo cumulativo**, a seconda dell’algoritmo usato.
#### Gestione della frontiera e nodi fratelli
Durante l’esecuzione dell’algoritmo, è possibile che nella frontiera si trovino **nodi alla stessa profondità** o **"fratelli"** (cioè figli dello stesso genitore). Ad esempio: 
- Dopo aver espanso $A$, nella frontiera si trovano $B$ e $C$
- Dopo aver espanso $B$, i figli $D$ ed $E$ vengono aggiunti alla frontiera
- Se successivamente viene espanso $C$, anche i suoi figli vengono messi in coda. 
La gestione della **priorità nella frontiera** (FIFO, LIFO, oppure in base al costo) determina in che ordine i nodi verranno effettivamente esplorati.
### Espansione dei nodi nella ricerca in profondità
![[image-1078.png]]
Nel contesto della ricerca in profondità (_depth-first search_), una volta che un nodo viene espanso, i suoi figli vengono inseriti nella frontiera e saranno esplorati prima dei fratelli dei nodi precedentemente espansi. Ad esempio, se si espande il nodo $E$, i suoi figli, come $G$ e $K$, vengono inseriti nella frontiera prima dei fratelli di $E$, come il nodo $C$. 
Questa modalità di esplorazione implica che, in assenza di un controllo sugli stati già visitati, l’algoritmo può incorrere in situazioni di loop, esplorando ripetutamente gli stessi stati. Ciò accade perché, nella versione base e ricorsiva della ricerca in profondità, non si tiene conto dell’insieme degli stati già esplorati, spesso indicato con $E$. Questo può portare a inefficienze o impossibilità di trovare una soluzione. 
#### Confronto con la ricerca in ampiezza
![[image-1079.png]]
Rispetto alla ricerca in ampiezza (_breadth-first search_), l’algoritmo di ricerca in profondità ha un comportamento diverso in termini di gestione della frontiera e del controllo cicli. La ricerca in ampiezza, infatti, mantiene una struttura dati (come una coda) che evita la riesplorazione degli stessi nodi e garantisce l’esame degli stati più superficiali prima di quelli più profondi.
In termini di memoria, la ricerca in profondità (soprattutto quella ricorsiva) ha una complessità spaziale inferiore rispetto alla ricerca in ampiezza, ma questo vantaggio viene pagato con il rischio di esplorazione ridondante e ciclica.
![[image-1080.png]]![[image-1081.png]]
#### Versione ricorsiva e rischi di incompletezza
![[image-1082.png]]
L’algoritmo di ricerca in profondità può essere implementato sia in modo iterativo che ricorsivo. Tuttavia, la versione ricorsiva presenta criticità significative: non è completa, cioè non garantisce sempre di trovare una soluzione anche se essa esiste. Questo è dovuto al fatto che, se il grafo contiene cicli e non si tiene traccia degli stati già visitati, la funzione ricorsiva può entrare in un loop infinito.
#### Completezza e ottimalità della ricerca
##### Completezza
- **Versione ricorsiva**: _non completa_. Potrebbe non terminare mai in presenza di cicli.
- **Versione iterativa con controllo sugli stati esplorati**: _completa_, poiché espande progressivamente tutti i nodi del grafo fino a trovare la soluzione, se esiste.
##### Ottimalità
L’algoritmo di ricerca in profondità non è ottimo, né nella versione ricorsiva né in quella iterativa. Questo significa che la soluzione trovata potrebbe non essere quella con il costo minore o la profondità minima. Ad esempio, se esistono due cammini verso un nodo obiettivo (goal), uno di profondità 2 e uno di profondità 5, la ricerca in profondità potrebbe esplorare prima quello più profondo, restituendo quindi una soluzione sub-ottimale.
#### Esempio di comportamento subottimale
Supponiamo che l’algoritmo stia cercando una soluzione all’interno di un grafo in cui esistono due goal:
- Uno raggiungibile in 3 passaggi.
- L'altro in 6 passaggi.
La ricerca in profondità, seguendo il primo cammino disponibile, potrebbe trovare il goal meno profondo solo dopo aver attraversato il cammino più lungo. Di conseguenza, l’algoritmo troverà sì una soluzione, ma non quella più efficiente in termini di profondità o costo.
#### Espansione e costi nei diversi algoritmi
Nel caso in cui esista una sola soluzione (goal), l’algoritmo di ricerca in profondità, per trovarla, potrebbe dover espandere molti nodi irrilevanti. Se la soluzione è molto distante dalla radice, e non si usano accorgimenti come la verifica degli stati esplorati, il numero di nodi visitati può essere molto elevato.
La ricerca in ampiezza, invece, evita questo comportamento esplorando prima i nodi più superficiali. Grazie al controllo dei nodi esplorati e alla gestione ordinata della frontiera, la ricerca in ampiezza tende ad essere più efficiente nel trovare soluzioni ottimali, specialmente quando queste si trovano a profondità contenute.
#### Analisi della complessità
![[image-1083.png]]
- **Ricerca in profondità (senza controllo degli stati)**:
	- _Spazio_: $\mathcal O(d)$, dove $d$ è la profondità massima raggiunta
	- _Tempo_: potenzialmente esponenziale, a causa dei loop e della riesplorazione
- **Ricerca in ampiezza (con controllo degli stati):**
	- _Spazio_: $\mathcal O(b^d)$, dove $b$ è il branching factor e $d$ la profondità della soluzion
	- _Tempo_: $\mathcal O(b^d)$, ma garantisce il ritrovamento della soluzione ottima.
#### Efficienza e peggiori casi nella ricerca in profondità
La ricerca in profondità può, in certi casi, risultare efficiente grazie al suo basso consumo di memoria. Tuttavia, nel caso peggiore, l’algoritmo potrebbe dover espandere tutti i nodi dell’albero di ricerca, rendendolo inefficiente in termini di tempo. Il numero totale di espansioni necessarie dipende dalla posizione della soluzione all'interno dell'albero. Se essa si trova in profondità o lungo un ramo poco promettente, l’algoritmo potrebbe esplorare una grande quantità di stati prima di raggiungerla.
##### Mancanza di limiti precisi sull'espansione
A differenza della ricerca in ampiezza, che permette di stabilire limiti precisi sul numero di stati da espandere per trovare la soluzione ottimale, la ricerca in profondità non consente tali stime. Infatti, in alcuni casi, può essere necessario esplorare _tutti_ i nodi prima di trovare la soluzione o verificare che essa non esista.
##### Versione ricorsiva: criticità aggiuntive
La versione ricorsiva della ricerca in profondità presenta ulteriori criticità. In assenza di un controllo sugli stati già visitati, è possibile che lo stesso stato venga riesplorato più volte, causando una duplicazione degli sforzi computazionali. Questo porta non solo al rischio di loop infiniti, ma anche a un numero maggiore di espansioni complessive, aggravando ulteriormente l’inefficienza.
##### Complessità spaziale: confronto tra versioni
![[image-1084.png]]
Esiste una distinzione importante tra la versione **standard** (iterativa) e la **ricorsiva** dell’algoritmo per quanto riguarda l’uso della memoria:
- **Versione standard**: tutti i nodi esplorati possono essere memorizzati nell’insieme $E$, che tiene traccia dei nodi visitati. In questo modo si evita di riesplorare gli stessi stati, ma si ha un maggiore consumo di memoria.
- **Versione ricorsiva**: in memoria (nella struttura $F$) si conserva soltanto il percorso corrente dalla radice fino al nodo foglia attualmente esplorato, più gli eventuali fratelli di ciascun nodo lungo quel cammino che non sono ancora stati espansi. Una volta che un nodo viene rimosso da $F$, non può più essere recuperato, a meno che non venga reinserito come nuova istanza dello stesso stato. Questo riduce l’uso complessivo di memoria.
In sintesi, la versione ricorsiva ha una **complessità spaziale lineare**, proporzionale alla profondità $M$ dell’albero, rendendola vantaggiosa in scenari con risorse limitate.
Per riassumere la ricerca in profondità:
- Non è **ottima**: può trovare soluzioni non minime in termini di costo o profondità.
- Non è **completa** nella versione ricorsiva: in presenza di cicli, può non terminare.
- L’unico **vantaggio principale** è il basso consumo di memoria nella versione ricorsiva: la sua complessità spaziale è $\mathcal O(bM)$, dove $M$ è la profondità massima
##### Verso una versione migliorata: ricerca a profondità limitata
![[image-1085.png]]
Per superare le limitazioni della ricerca in profondità, è possibile introdurre una variante: **la ricerca a profondità limitata** (_depth-limited search_). L’idea è semplice ma efficace: si impone una soglia massima $L$ oltre la quale l'algoritmo non può espandere ulteriormente
Quando il percorso raggiunge un profondità $L$, si trattano i nodi a quelle profondità come se non avessero successori. Questo taglia la ricerca in profondità al livello desiderato, impedendo l'esplorazione infinita di rami ciclici o molto lunghi. Formalmente, si definisce: $$\text{Se la profondità del nodo } n \text{ è } \geq L, \text{allora }n \text{ non viene espanso}$$
##### Risoluzione del problema dei loop
Grazie alla limitazione della profondità, i cicli vengono interrotti. Ad esempio, se esiste un loop tra due nodi, come una sequenza ripetuta tra città $A$ e $B$ (cioè: $A \rightarrow B \rightarrow A \rightarrow B \rightarrow \dots$), l'algoritmo effettuerà al massimo $L$ espansioni prima di arrestarsi. In questo modo, si evita l'infinita reiterazione e si garantisce la terminazione. 
##### Limiti della ricerca a profondità limitata
Tuttavia, anche questo approccio non è privo di svantaggi. Se la profondità della soluzione ottima è $D$ e il limite imposto è $L < D$, allora l'algoritmo **non troverà la soluzione**, nemmeno se esiste. La sua correttezza, dunque, dipende criticamente dalla scelta del parametro $L$. 
In sintesi:
- Se $L \geq D$, allora la soluzione può essere trovata
- Se $L < D$, la soluzione non verrà mai esplorata. 
### Ricerca a profondità limitata: principio generale
![[image-1086.png]]
Nel contesto della ricerca negli spazi di stato, una variante della ricerca in profondità classica è la **ricerca a profondità limitata** (_depth-limited search_), in cui si impone un limite massimo $L$ alla profondità che l'algoritmo può esplorare. Questo limite rappresenta l'orizzonte entro cui l’algoritmo si muove a partire dalla radice dell’albero.
Se la soluzione si trova oltre questa soglia $L$, l’algoritmo non sarà in grado di trovarla. Al contrario, se $L$ è sufficientemente ampio da includere la profondità della soluzione, allora l’algoritmo potrà individuarla, anche se **non è garantito** che questa sia ottima.
#### Problema dell'ottimalità
La ricerca a profondità limitata **non garantisce l’ottimalità** della soluzione trovata. Supponiamo che esistano due soluzioni, $G$ e $G'$, dove:
- $G$ è ottima ma si trova più in profondità
- $G'$ è subottima ma si trova a una profondità inferiore. 
In questo scenario, l'algoritmo troverà $G'$ prima di $G$, fermandosi senza raggiungere la soluzione ottimale. Questo comportamento riflette la stessa limitazione della ricerca in profondità classica: la mancanza di un controllo sul costo del cammino esplorato.
##### Fissare il valore di $L$
In alcuni casi, è possibile **fissare a priori** il valore del parametro $L$ sulla base della conoscenza del dominio del problema. 
Ad esempio:
- Se il grafo rappresenta una mappa di città, si può impostare $L$ pari al **numero totale di città** nel grafo. In questo modo, si è certi che nessun percorso sarà più lungo di $L$
- Un approccio più raffinato consiste nel fissare $L$ pari alla **lunghezza del cammino massimo** tra due città nel grafo. Questo richiede conoscenze specifiche sulla struttura del problema, ma può aumentare significativamente l’efficienza della ricerca.
#### Implementazione ricorsiva dell'algoritmo
La ricerca a profondità limitata può essere implementata **in modo ricorsivo**, aggiungendo un parametro $L$ che rappresenta la profondità residua:
1. Se $L = 0$, l'algoritmo si arresta senza espandersi ulteriromente
2. Si verifica se il nodo corrente soddisfa il **goal test**
3. Se il goal non è stato raggiunto, si esplorano ricorsivamente i figli del nodo, ma con profondità $L - 1$
Quindi, se dalla radice si parte con un orizzonte $L$, i suoi figli avranno un orizzonte di $L - 1$, e così via, riducendo il limite a ogni livello dell'albero. 
##### Complessità computazionale
Le complessità dell’algoritmo dipendono direttamente dal valore di $L$ scelto. 
Indichiamo con
- $B$: **branching factor**; numero medio di figli per nodo
- $L$: **profondità massima esplorata**.
La complessità diventa:
- **Tempo**: $\mathcal O(b^L)$
- **Spazio**: $\mathcal O(b\cdot l)$
Per confronto, nella ricerca in profondità classica la complessità spaziale è $\mathcal O (bM)$, mentre quella temporale è $\mathcal O(b^M)$, con $M$ profondità massima dell'albero
##### Limiti e introduzione a iterative deepening
La ricerca a profondità limitata elimina il problema dei **loop infiniti**, ma non garantisce sempre la scoperta della soluzione. Se la soluzione si trova a profondità maggiore di $L$ essa verrà ignorata. Questo ci porta al prossimo passo evolutivo: **iterative deepening search**.
##### Anticipazione: iterative deepening search
L’**iterative deepening** è un algoritmo che combina i vantaggi della ricerca in profondità con quelli della ricerca in ampiezza. L’idea è quella di eseguire **più iterazioni** della ricerca a profondità limitata, ciascuna volta con un valore di $L$ crescente:
1. Prima si esegue la ricerca a $L = 0$
2. Poi $L = 1$
3. E così via, finchè non si trova una soluzione
Questo approccio garantisce:
- **Completezza**: una soluzione verrà sempre trovata, se esiste.
- **Ottimalità**: la prima soluzione trovata sarà quella a profondità minima, rendendola ottima nel caso di costi uniformi.
###### Verso la ricerca informata
Finora abbiamo trattato algoritmi di **ricerca non informata**, che non sfruttano alcuna conoscenza sul dominio del problema. La prossima evoluzione sarà l’introduzione degli algoritmi di **ricerca informata**, o **euristica**.
Questi algoritmi si basano su una **funzione euristica** $h(n)$, che stima il costo dal nodo corrente $n$ alla soluzione. L’uso dell’euristica consente di:
- Guidare la ricerca verso i percorsi più promettenti,
- Ridurre il numero di nodi esplorati,
- Trovare più rapidamente soluzioni ottime.
In sintesi, la ricerca a profondità limitata rappresenta un passo importante per evitare loop infiniti e controllare il consumo di memoria, ma non garantisce né completezza né ottimalità. L’**iterative deepening** risolve questi limiti, mentre gli algoritmi **euristici** rappresentano la fase successiva, sfruttando informazioni specifiche del dominio per guidare la ricerca.