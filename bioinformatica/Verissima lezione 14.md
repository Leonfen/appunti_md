# Prevenzione delle strutture proteiche e tecniche di sequenziamento
## Struttura primaria ed avvento delle tecniche NGS
La struttura primaria è stata la prima ad essere studiata, ed ha contribuito notevolmente allo sviluppo degli algoritmi bioinformatici, specialmente con l'avvento delle tecniche di sequenziamento NGS (next-generation sequencing). 
Queste tecniche ad alto rendimento producono anche migliaia di sequenze in breve tempo, a differenza delle tecniche low throughput basate su metodo Sanger. 
### Impatto delle tecniche High Throughput sulle analisi bioinformatiche
Le tecniche high throughput hanno reso disponibili anche dati di migliai di sequenze, alimentando la proliferazione di algoritmi e soluzioni computazionli per analizzare le strutture primarie e tridimensionali delle proteine. 
Tuttavia, se da un lato c'è stata una crescita significativa nell'analisi delle strutture primarie, lo stesso non si può però dire per le strutture tridimensionali, rimanendo una sfida paerta nella ricerca. 
### Ruolo delle strutture secondarie e terziarie
Le strutture secondarie e terziarie delle proteine sono fondamentali, influenzando così le loro caratteristiche funzionali e spaziali. 
Le strutture secondarie principali includono inoltre le strutture alfa elica e filamenti beta, che possono legarsi fra loro attraverso strutture a lansa formando così la struttura terziaria, determinante per la configurazione tridimensionale delle proteine. 
### Importanza delle strutture secondarie e terziarie nell'analisi funzionale. 
Le caratteristiche funzionali delle proteine non dipendono solo dalla struttura primaria, ma anche dalla disposizione spaziale, evidenziano l'importanza delle strutture secondarie e terziarie nell'analisi e comprensione delle funzioni proteiche. 
#### Metodi computazionale per la predizione di strutture
I **metodi computazionali** cercano di predire le **strutture secondarie** e **terziarie** partendo dalle **strutture primarie**, evitando la necessità di costosi e lenti esperimenti di laboratorio. Questi metodi includono il **modeling comparativo**, i metodi di **pose recognition** e i metodi **ab initio**.
#### Modelling comparativo e ricerca di similarità
Il **modeling comparativo** si basa sull'analisi di similarità tra sequenze. Utilizzando strumenti come **BLAST**, si cercano sequenze simili già conosciute per dedurre la **struttura terziaria** e **secondaria** della proteina in studio.
### Banche dati e predizione strutturale da sequenze conosciute
Esistono diverse banche dati progettate per memorizzare modelli tridimensionali di proteine note, ottenuti tramite tecniche di laboratorio. 
Questi modelli anche conservati, permettono di inferire la struttura secondaria di sequenze socnosciute, anche trovando corrispondenze tramite strumenti com "blast". 
#### Limitazioni dei metodi comparativi
I metodi basati su confronti con dati noti sono affidabili, ma dipendono dall'assunzione di sequenze non ancora studiate. Quando i risultati di BLAST non sono soddisfacenti, si passa ad altre famiglie di metodi.
#### Approccio iniziale e simulazioni computazionali
Gli approcci iniziali sono basati sulla simulazione, senza fare assunzioni preliminari. Si utilizzano **tecniche di simulazione** per modellare le interazioni interatomiche tra gli atomi della molecola in studio, ricostruendo la forma tridimensionale in base alle forze conosciute.
##### Fault recognition e riconoscimento di modelli tridimensionali
La **fault recognition** si basa sulla tendenza di certe sequenze a configurarsi tridimensionalmente secondo pattern specifici. Anche se una sequenza completa non è trovata nel database, è possibile identificare parti locali corrispondenti a modelli tridimensionali noti.
##### AlphaFold e Deep Learning
AlphaFold è un algoritmo di riferimento per la previsione della **struttura tridimensionale** delle proteine. Basato su **reti neurali**, è noto per la previsione accurata delle strutture proteiche, rappresentando un'evoluzione nell'uso delle tecniche di deep learning in bioinformatica.
#### Ruolo delle reti neurali e algoritmi non neurali
Le reti neurali, come AlphaFold, hanno migliorato la previsione delle strutture tridimensionali, ma esistono ancora **tecniche non neurali**, come BLAST, che restano punti di riferimento nella bioinformatica.
#### Apprendimento neurale e riconoscimento delle proteine
Nel contesto della previsione delle proteine, le **tecniche neurali** come AlphaFold eccellono rispetto alle tecniche standard. Capire come funzionano queste tecniche neurali è cruciale per comprendere il loro impatto.
##### Approccio delle reti neurali e deep learning
Le tecniche neurali, specialmente il **deep learning**, si discostano dagli algoritmi convenzionali, mirando a emulare in modo semplificato il funzionamento del cervello umano. Si basano su un meccanismo di apprendimento che non richiede regole predefinite, simile al modo in cui impariamo a riconoscere oggetti.
##### Processo di apprendimento delle reti neurali
Quando si presenta a una rete neurale un insieme di immagini, essa costruisce internamente un concetto astratto dell'oggetto basandosi sulla varietà delle immagini fornite. Ad esempio, se addestrata con diverse immagini di mele, la rete imparerà a riconoscere una mela indipendentemente dal contesto.
##### Addestramento delle reti neurali e riconoscimento degli oggetti
L'addestramento delle reti neurali coinvolge l'esposizione a un'ampia gamma di immagini, consentendo alla rete di riconoscere oggetti specifici senza regole predefinite. È simile a educare un bambino ad identificare oggetti attraverso una vasta varietà di esempi.
#### Apprendimento neurale: addestramento e struttura di base
Nel campo dell'apprendimento neurale, l'addestramento dei modelli segue un processo simile a come impariamo a riconoscere oggetti o concetti. L'introduzione a queste tecniche richiede una comprensione della fase di addestramento e della struttura di base delle reti neurali.
##### Fase di addestramento e assegnazione di input/output
Durante la fase di addestramento, il sistema riceve sia gli **input** che gli **output** desiderati, consentendo al modello di apprendere autonomamente a produrre gli output corretti in risposta agli input forniti. Questo processo non richiede la scrittura dei passaggi specifici da seguire per produrre gli output.
##### Importanza della dimensione dell'insieme di addestramento
Un punto cruciale è la dimensione dell'insieme di addestramento, che deve essere significativamente grande per garantire un addestramento efficace. L'insieme deve contenere numerosi esempi diversificati per consentire al modello di apprendere correttamente.
##### Struttura base e funzionamento dei neuroni
All'interno dell'architettura neurale, il **neurone** è l'elemento chiave. Questo riceve input numerici, li elabora con un vettore di pesi corrispondenti a ciascun input, e produce un output basato sul prodotto scalare tra l'input e i pesi associati.
##### Ruolo dei pesi e input nell'architettura neurale
I **pesi** rappresentano i valori assegnati ai vari input. L'input è conosciuto, mentre i pesi sono valori geometrici che non vengono impostati inizialmente ma vengono adattati durante il processo di addestramento. Ad esempio, in un'immagine, i pixel costituiscono gli input.
#### Struttura e funzionamento delle reti neurali
Le reti neurali, nella loro struttura base, sono costituite da singoli **neuroni** interconnessi tra loro. Un singolo neurone non è sufficientemente espressivo per risolvere i problemi complessi. Pertanto, più neuroni sono collegati tra loro e interagiscono in fase di addestramento.
##### Interconnessione dei neuroni e ruolo degli input/output
I neuroni ricevono **input** e producono **output**. Questi input possono essere collegati a neuroni successivi, e i loro output possono diventare input per altri neuroni. La struttura complessa di connessioni consente la creazione di modelli di riconoscimento più avanzati.
##### Fase di addestramento e determinaizone dei pesi
Durante la fase di **addestramento**, vengono assegnati **pesi** ai collegamenti tra neuroni. Questi pesi determinano il comportamento complessivo della rete, aprendo la strada al riconoscimento di determinate caratteristiche delle immagini in ingresso.
##### Comprendere riconoscimento dei pattern
In questa fase, la rete si focalizza su determinate caratteristiche dell'immagine per distinguere tra oggetti diversi. Tuttavia, il funzionamento interno dei neuroni e il motivo per cui riconoscono certi pattern non sono sempre chiari, facendo emergere ricerche come l'**explainable AI**.
##### Configurazione e interconnessione dei neuroni
La configurazione dei neuroni e il loro collegamento sono attività cruciali. Sebbene non ci sia un vincolo teorico rigido sull'interconnessione, spesso la struttura della rete neurale viene progettata in modi specifici per garantire la leggibilità e l'efficacia.
#### Struttura e collegamento delle reti neurali
Le **reti neurali** sono composte da **neuroni** interconnessi, formando una rete grafica. Queste reti possono essere strutturate in **livelli sequenziali**, in cui ogni livello si collega al successivo senza connessioni all'indietro. Questo modello, usato anche in schemi come l'**Alphafold**, rappresenta una connessione in un'unica direzione.
#### Profondità delle reti neurali e capacità computazionale
La **profondità dei livelli** definisce la capacità delle reti neurali. In passato, le reti neurali erano limitate dalle capacità computazionali, ma con i supercalcolatori attuali, queste reti possono essere profonde, con miliardi di connessioni, rendendole performanti.
#### Addestramento e utilizzo delle reti neurali
L'**addestramento** richiede un grande sforzo computazionale, mentre l'**utilizzo** è più semplice una volta che i pesi sono stati fissati. Le reti neurali più professionali possono raggiungere dimensioni di miliardi di elementi, richiedendo servizi cloud o supercalcolatori per l'addestramento.
#### Verifica della struttura predetta delle molecole
Per **verificare** la similarità tra la struttura predetta e quella reale delle molecole, si confrontano le coordinate spaziali dei rispettivi atomi. Questa misura può coinvolgere il calcolo del **quadrato medio** delle differenze tra le coordinate.
#### Trasformazione e sovrapposizione delle strutture molecolari
La **sovrapponibilità** tra strutture molecolari coinvolge una serie di **trasformazioni** nel sistema di riferimento tridimensionale. Utilizzando **matrici di rotazione** e vettori di traslazione, si cerca la migliore rototraslazione che minimizzi la differenza tra le strutture.
##### Ruotare e trasformare
Le **matrici di rotazione** permettono di ruotare i punti nello spazio. Queste trasformazioni, spesso legate all'angolo di rotazione, mirano a **sovrapportare** le strutture molecolari, minimizzando la differenza tra la struttura predetta e quella reale.
##### Calcolare la distanza
La **distanza tra le strutture** si ottiene applicando la migliore rotazione possibile. Questo processo coinvolge la minimizzazione di una funzione che rappresenta la differenza tra le due strutture molecolari.
##### Fissare l'angolo di rotazione
Fissare un **angolo di rotazione** consente di ottenere una trasformazione geometrica, ruotando i punti delle strutture molecolari. Questo processo è fondamentale per sovrapportare le strutture e calcolare la loro distanza.
### Esplorando le reti biologiche: interazioni, regolazione e metabolismo
Le **reti biologiche** offrono un nuovo approccio all'analisi molecolare, richiedendo una visione più ampia e olistica dell'interazione tra geni, proteine e altre componenti biologiche. Questa panoramica più globale consente di esplorare le **interazioni** proteina-proteina, le **reti di regolazione genica** (GRN), e le complesse **reti metaboliche**.
#### Protein-Protein Interaction Networks
Le reti PPI (Protein-Protein Interaction) rappresentano **interazioni tra proteine** in cui ogni nodo denota una proteina e gli archi indicano le loro interazioni. Queste reti possono essere non orientate o specificare il tipo di interazione tra le proteine.
#### Gen Regulatory networks (GRN)
Le GRN sono **reti di regolazione genica** in cui i nodi rappresentano geni che codificano proteine o trascritti coinvolti nella regolazione. Le frecce indicano le direzioni delle regolazioni tra i trascritti.
#### Reti metaboliche
Le **reti metaboliche** modellano il **metabolismo cellulare** rappresentando processi e componenti interagenti. Queste reti sono utili per comprendere la sequenza dei processi metabolici.
##### Applicazioni e analisi informatica
L'analisi delle reti biologiche consente di esplorare le **interazioni molecolari** e comprendere l'impatto su patologie o l'efficacia dei farmaci. Approcci informatici, come la ricerca dei cammini più brevi, supportano lo studio dei percorsi molecolari.
### Esplorando le reti biologiche: studio di comunità e misure di centralità
Nel campo dell'informatica applicata alla biologia, l'attenzione si focalizza su due ambiti chiave: lo **studio delle comunità** all'interno delle **reti di interazione molecolare** e l'identificazione dei nodi più **centrali e influenti** in queste reti.
#### Studio delle comunità
Nelle reti di interazione molecolare, l'identificazione delle comunità è fondamentale per ridurre la complessità di reti molto vaste. Una comunità all'interno di una rete è definita da un elevato numero di connessioni interne rispetto alle connessioni esterne. Gli algoritmi di raggruppamento si concentrano sull'ottimizzazione di questi parametri, massimizzando le connessioni interne e minimizzando quelle esterne.
Questo studio delle comunità è vitale per focalizzare le analisi e gli studi molecolari su porzioni specifiche della rete, consentendo un approccio più mirato e concentrato su determinate interazioni.
#### Misure di centralità
Le misure di centralità identificano i nodi più cruciali all'interno delle reti. Esistono diverse definizioni di importanza dei nodi, tra cui la **centralità di grado**, che si basa sul numero di connessioni di un nodo, e la **centralità di vicinanza**, che si valuta sulla distanza media tra un nodo e tutti gli altri.
Queste misure di centralità rivelano i nodi fondamentali all'interno delle reti molecolari, dai geni più influenti alle proteine centrali nelle interazioni.
#### Misure di centralità e betweeness: definizioni e applicazioni
Le misure di centralità come la degree closeness e la closeness centrality rivelano i nodi cruciali nelle reti, mentre la betweeness offre un diverso quadro di analisi nell'importanza dei nodi all'interno della rete. 
La **degree centrality** misura la vicinanza di un nodo agli altri, basandosi sulla lunghezza del percorso più breve che unisce quel nodo a tutti gli altri. È una valutazione di quanto un nodo sia centrale o vicino agli altri nodi.
La **closeness centrality** determina il nodo più centrale della rete, osservando il nodo più vicino a tutti gli altri. Questo nodo è quello con una distanza minima rispetto a tutti gli altri nodi della rete.
Entrambe queste misure, esposte in termini di formule matematiche, offrono uno sguardo dettagliato sulle relazioni tra i nodi e la loro posizione centrale all'interno della rete.
##### Closeness centrality
Questo parametro si concentra su quanto un nodo sia vicino a tutti gli altri nella rete. La formula è espressa come la somma delle distanze inverse dai vicini. In breve, più il nodo è vicino ai suoi vicini, maggiore è la sua centralità.
##### Degree centrality
La Betweenness Centrality misura il grado di centralità di un nodo basandosi sulla quantità di percorsi più brevi che passano attraverso di esso. Un nodo con alta Betweenness Centrality svolge un ruolo cruciale nei collegamenti della rete, essendo parte di numerosi percorsi di connessione tra altri nodi.
##### Betweeness:
Questa misura complessa esplora la connessione tra i nodi considerando i percorsi tra di essi. Valuta l'importanza di un nodo nel collegare altre parti della rete. Se un nodo è critico per diversi percorsi di connessione tra sottogruppi, la sua B-twin-ness sarà significativa.
#### Esplorando le misure di centralità e loro implicazioni nelle reti biologiche
##### Closeness cenrrality
Misura quanto un nodo sia centrale in base al numero di percorsi che passano attraverso di esso. Maggiore è il numero di percorsi che includono il nodo, maggiore è la sua centralità. Ad esempio, se tutti i percorsi tra due nodi passano attraverso uno specifico nodo, la sua centralità sarà elevata.
##### Betweenness centrality
Identifica nodi strategici che, se persi, potrebbero disconnettere la rete o indebolirne significativamente le interazioni. Misura il numero di percorsi più brevi che passano attraverso un nodo, rivelando la sua importanza per mantenere la connessione nella rete.
##### Algoritmi e applicazioni
Gli algoritmi per calcolare la centralità su grafi sono fondamentali per comprendere le interazioni nelle reti biologiche. Sebbene siano presentati teoricamente, hanno una forte applicazione pratica nella comprensione dei meccanismi molecolari e delle interazioni tra componenti biologiche.