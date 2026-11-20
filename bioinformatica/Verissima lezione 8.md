
# Tecniche di allineamento in informati
## Introduzione
Si è affrontato inizialmente l'allineamento di sequenze, esaminando gli algoritmi che permettono di trovare il miglior modo per allinearle. Questi includono sia allineamenti locali che globali. 
## Ricerca di sequenze simili nel database
Successivamente, abbiamo esplorato metodi per cercare sequenze simili all'interno di un basto database a partire da una sequenza data. Questo processo richiede confronti fra la sequenza di riferimento, diciamo Sq, e ciascuna sequenza nel database. In un caso ideale, questo comporterebbe anche un confronto fra Sq e ogni sequenza nel database, generando tutte le possibili coppie
## Algoritmi euristici per la riduzione del tempo di ricerca
L'allineamento di tutte queste coppie però risulta probitivamente oneroso quando si tratta di database estesi. Di conseguenza, si sono esaminati approcci algoritmi euristici che consentono di ridurre il tempo di ricerca del database, pur continuando a valutare le relazione fra coppie di sequenze. 
### Allineamento simultaneo di gruppi di sequenze
Oltre all'allineamento di coppie di sequenze, si veda anche il contesto in cui l'obiettivo non è limitato a due seqeunze, ma coinvolge il confronto fra gruppi di sequenze. Un esempio può essere la ricerca di porzioni di genoma comuni a diverse specie di mammiferi, dove si effettua allineamento simultaneo di più sequenze per identificare le regioni conservate
### Complessità computazionale dell'allineamento multiplo
Questo approccio, diversamente dall'allineamento di solo due seqeuzne, è computazionalmetne più complesso. Mentre gli algoritmi esatti possono allineare due seqeunze con costo proporzionale a n^2 (dove n è la lunghezza di seqeunza), quando si affronta l'allineamento simultaneo di più sequenze, la complessità computazionale cresce notevolmente. 
### Allineamento multiplo: sfide e approcci
Nel contesto dell'allineamento multiplo di sequenze, si affronta una sfida più complessa. L'algoritmo che si è studiato precedentemente per l'allineamento di due sequenze può anche essere esteso, ma al rappresentazione diventa più intricata quando coinvolgiamo anche una terza sequenza, s3, che è disposta lungo l'asse z. 
#### Rappresentazione tridimensionale
Si immagini di dover popolare un cubo con le sequenze: s1 lungo un asse, s2 lungo un altro asse, s3 lungo l'asse verticale. Se tutte le seqeunze hanno al stessa lunghezza, il cubo sarà composto da n^3 celle, dove n è la lunghezza di ciascuna sequenza. 
#### Complessità crescente
A differenza dell'allineamento di sole coppie di sequenze ora dobbiamo considerare sette celle contigue anziché tre, poiché lavoriamo su un cubo. Il numero di celle da riempire diventa n^3, e questa complessità cresce ulteirormente con aggiunta di una quarta sequenza, che richiederebbe una rappresentazione a quattro dimensioni. 
#### Allineamento multiplo essatto
L'allineamento multiplo esastto richiede l'applicazione dell'algoritmo studiato per due sequenze su un numero k di sequenze. Tuttavia, la complessità computazionale diventa notevolmente elevata, con un costo pari a n^k. 
#### Limitazioni dell'allineamento multiplo esatto
Se si desidera allineare k sequenze, il costo diventa intrattabile quando k aumenta. Mentre è gestibili per k piccoli, diventa proibitivo per valori più elevati, protando a un problema computazionale significativo. 
### Approcci alternativi: allineamento progressivo
Per affrontare questa sfida, gli algoritmi principali basati su allineamento progressivo emergono come soluzione principale. L'algoritmo di Gustav, ad esempio, inizia con un allineamento di coppia e aggiunge progressivamente nuove sequenze all'allineamento. Pur non garantendo l'allineamento ottimale, questa tecnica fornisce soluzioni ragionevoli in tempi  computazionalmente gestibili. 
L'allineamento multiplo presenta quindi sfide notevoli, e gli algoritmi progressivi offrono un approccio pratico per gestire l'aumento della complessità con un numero sempre crescente di sequenze.
### Allineamento sequenziale: procedure e algoritmi
#### Progressione graduale delle sequenze
L'allineamento sequenziale coinvolge l'aggiunta progressiva di nuove sequenze, fino a raggiungere l'allineamento desiderato, processo che avviene grdualemnte e con aggiunta di sequenze fino a ottenere un allineamento complessivo. 
#### Varianti dell'algoritmo Gustav
Nell'algoritmo classico di Gustav, esistono numerose varianti che si adattano a diverse situazioni, come ad esempio sequenze di amminoacidi, proteine e altro ancora. Qeusti algoritmi operano generlamente in quattro fasi
##### Approccio ai fondamenti dell'algoritmo
E' importante comprendere i fondamenti degli algoritmi esaminati precedenetmente, come gli algoritmi di Waterman-Smith, BLAST e altri. Questi contribuiscono inoltre le basi opeative fondamentali
##### Fase di allienamento iniziale
L'algoritmo inizia allineando tutte le possibile coppie di sequenze. Ad esempio, considerando 5 diverse sequenze: A, B, C, D ed E. Il primo passo consiste nell'allineare tutte le possibili coppie di sequenze, come A con B, A con C e così via. Per k sequenze quindi, il numero di allineamenti possibili sarà pari a (k x k-1)/2
##### Calcolo della matrice delle distanze
Dopo l'allineamento iniziale, viene calcolata la matrice delle distanze. Questa matrice riflette inoltre le distanze fra le sequenze considerate. Se ad esempio A è distante da B, questa distanza viene rappresentata su matrice. 
##### Valutazione della distanza fra sequenze
La valutazione della distanza fra le sequenze si basa su concetti simili a quelli di similarità, ma invertiti: un match contribuisce positiviamente alla similarità, mentre un mismatch penalizza la distanza
##### Costruzione dell'albero guida
Il terzo passaggio dell'algoritmo prevede la costruzione di una struttura denominata albero guida. Questo albero viene creato a paritre dalla matrice delel distanze, importante struttura guida nel processo di allineamento sequenze
La costruzione dell'albero guida e l'allineamento progressivo rappresentano quindi i passaggi fondamentali nell'ambito dell'allineamento multiplo. Questi passaggi seguono anche preciso iter che si svolge attraverso diverse fasi
###### Identificazione dei minimi e costruzioni di albero guida
La procedura inizia con individuazione dei minimi all'interno della matrice delle distanze ottenuta nel passaggio precedente. Ogni minimo identifica anche una coppia di sequenze da unire nell'albero guida, che viene creato a partire da tali associazioni. 
###### Progressione graduale e allineamento sequenziale
La costruzione dell'albero guida il successivo passaggio, che consiste nell'effettuare l'allineamento sequenziale fra le coppia individuate. Seguendo l'albero guida, si allineano sequenzialmente le coppie più promettenti. 
###### Complessità e ottimizzazione
L'algoritmo, sebbene guidato da una logica che seleziona le mosse ritenute migliori ad ogni passaggio, non garantisce necessariamente l'allineamento ottimale. La sua struttura si adatta ad altri algoritmi e segue anche un approccio che, pur mirando al migliore allineamento possibile in ogni passo, potrebbe non garantire la scelta ottimale nell'intero processo. 
###### Costo computazionale e ottimizzazione
La complessità computazionale dell'allineamento multiplo si riduce notevolmente passando anche da un costo esponenziale a uno polinomiale. Ciò permette di gestire il problema con visione computazionale più agevole, tuttavia, l'algoritmo di guida all'allineamento, pur utilizzando logica specifica, potrebbe non garantire sempre la soluzione ottimale. 
### Problema di coerenza e gestione delle sequenze
#### Limitazioni nell'allineamento: problemi di coerenza
L'allineamento multiplo di sequenze biologiche affronta diverse limitazioni, fra cui due principali problematiche:
- Perdita di informazioni
- Problema di coerenza
Quando si procede con allineamento fra sequenze con A e B, l'aggiunta successiva di una terza sequenza, come C, rende impossibile modificare l'allineamento iniziale. Questo comporta anche la perdita di flessibilità nell'esplorare ulteriori opzioni di allineamento una volta che sequenze sono state accoppiate. 
##### Problema di coerenza e gestione dell'allineamento
Il problema della coerenza si manifesta quando un allineamento indiretto tra due sequenze attraverso una terza potrebbe generare risultati peggiori rispetto all'allineamento diretto fra le due sequenze stesse. Questa limitazione deriva anche dalla visione limitata dell'algoritmo, che valuta le sequenze singolarmente senza una visione globale di allineamento. 
##### Introduzione dell'algoritmo Ticoffi per gestire la coerenza
Per gestire le limitazioni legate alla coerenza, è stato sviluppato l'algoritmo Ticoffi, basato sull'uso di alberi e orientato alla consistenza nell'allineamento multiplo. Ticoffi, sebbene sia mirato a migliorare la coerenza nell'allineamento, non ha raggiunto al stessa popolarità dell'algoritmo Plustal, più conosciuto e utilizzato nel campo della bioinformatica
###### Ticoffi: obiettivi e prestazioni
L'algoritmo Ticoffi mira a migliroare la gestione della coerenza nell'allineamento multiplo, fornendo uan valutazione più accurata delle sequenze rispetto ad altri algoritmi, come Plustal. Nonostante le sue funzionalità volte alla gestione della coerenza, Ticoffi non ha ricevuto lo stesso livello di adozione e riconoscimento come Plustal nell'ambito della bioinformatica. 
###### Tendenze e utilizzo nell'allineamento multiplo
Plustal rimane uno degli algoritmi più diffusi e utilizzati per l'allineamento multiplo, nonostante le prestazioni migliori segnalate di Ticoffi. La sua popolarità fra biologi evidenzia la presenza per soluzioni più consolidate e riconosciute nell'ambito dell'analisi delle sequenze biologiche. 
### Analisi degli allineamenti e valutazione dei vincoli
#### Valutazione qualitativa degli allineamenti
Nel processo di allineamento multiplo delle sequenze, emerge un'importante considerazione riguardo alla qualità dei risultati ottenuti. Nonostante alcuni metodi possano presentare alcune limitazioni o correggere i sistemi, nell'ambito pratico ciò che risulta da tali strumenti può essere soddisfacente per il biologo. I domini funzionali, le regioni biologiche di interesse maggiormente conservate, vengono comunque individuati con una certa accuratezza. Anche se il processo potrebbe non raggiungere l'ottimalità dal punto di vista computazionale, la sua rilevanza biologica è apprezzata. 
#### Scelta di strumenti e algoritmi per l'allineamento
Nella pratica, gli algoritmi più noti, come BLAST, continuano a essere preferiti per la loro diffusione e accessibilità. BLAST, ad esempio, offre interfaccia web intuitiva e accessibile, collegata anche a banche dati di rilevanza. Questa facilità d'uso, unita al supporto fornito da istituzioni come il CBI (consorzio di bioinformatica italiano), ne fa uno strumento popolare e ampiamente adottato. 
#### Fasi dell'algoritmo di allineamento
L'algoritmo di allineamento multiplo segue una serie di passaggi ben definiti. Inizialmente, vengono allineate le sequenze tramite doppio tipo di allineamento, sia locale che globale. Successivamente, vengono definite le coppie e si procede a stabilire i vincoli primari, valutando la similarità fra sequenze allineate. 
##### Definizione dei vincoli primari e estesi
I vincoli primari rappresentano le associazioni di simboli allineati fra sequenze, valutando la similarità sia localmente che globalmente. Si procede poi alla valutazione die vincoli estesi, valutando anche l'allineamento fra le sequenze in relazione all'aggiunta di nuove sequenze, e determinando se le associazioni precedenti rimangono consistenti. 
##### Valutazione delle associazioni e scoring
L'assegnazione dei punteggi, chiamati vincoli, si basa sulla valutazione della persistenza delle associazioni fra simboli nelle sequenze allineate, considerando l'effetto dell'aggiunta di nuove sequenze sull'allineamento preesistente. L'aumento del punteggio è legato alal coerenza e alla persistenza delle associazioni nel contesto dell'allineamento multiplo
##### Ottimizzazione e rilevanza biologica
Sebbene alcuni risultati potrebbero discostarsi dall'ottimo computazionale, la rilevanza biologica dei domini conservati resta il punto focale per i biologi, influenzando la scelta degli strumenti e degli algoritmi per l'analisi delle sequenze biologiche. 
#### Ottimizzazione degli allineamenti: vincoli e score
##### Valutazione dinamica degli allineamenti
Nel processo di allineamento, la valutazione delle coppie di simboli è cruciale. Se i simboli erstano allineati con aggiunta di una terza sequenza, l'incremento del loro score riflette anche la loro coerenza. Se, al contrario, la coerenza si perde, lo score rimane invariato, evidenziando anche robustezza dell'allineamento. 
##### Vincoli primari e estesi
I vincoli primari rappresentano gli score delle coppie di simboli allineati, mentre i vincoli estesi valutano l'allineamento di triplette. Questa fase sfrutta inoltre un algoritmo simile a Dress, ma si differenzia nell'uso di matrici di punteggio: non le standard come PAM o BLOSUM, ma matrici calcolate dai vincoli stessi. 
##### Utilizzo di CLUSTAL per allineamenti multiplici
L'algoritmo di CLUSTAL adotta queste matrici di punteggio personalizzate per valutare le coppie di simboli nell'allineamento multiplo. La strategia qui adottata mira a preservare i simboli con punteggio più alto, riducendo il problema della coerenza e cercando di mantenere l'allineamento anche nell'aggiunta di nuove sequenze. 
##### Perservazione dell'allineamento
L'approccio di CLUSTAL si concentra sull'ottimizzazione dell'allineamento multiplo, mantenendo le associazioni di simboli con i punteggi più alti. Questo riduce anche la probabilità che gli allineamenti vadano compromessi quando si lavora con più seqeunze, mantenendo la coerenza degli allineamenti anche nell'integrazione di nuove informazioni
## Costruzione di alberi filogenetici: struttura e classificaizoni
### Concezione informatica degli alberi filogenetici
Nella costruzione degli alberi filogenetici, si mira a rappresentare le relazioni evolutive fra unità biologiche, come organismi o geni, mediante struttura a nodi e rami. Questi alberi servono a delineare legami evolutivi e comprendere gli antenati comuni fra le unità considerate. 
### Nodi e rami: caratteristiche degli alberi
Gli alberi, diversamente dai graif, implicano vincoli specifici: ogni nodo può avere solo un genitore ma può generare più discendenti. Non sono consentite relazioni fra fratelli, e ogni nodo può avere un numero variabile di fili, distinguendo così gli alberi binari, ternari e oltre. 
#### Risoluzione e struttura degli alberi filogenetici
Un albero si definisce "completamente risolto" se ogni nodo presenta esattamente due figli, conferendo una struttura ben definita definita all'albero stesso. Si distinguono nodi esterni (terminali) e nodi interni, i primi rappresentano le unità osservabili attuali, mentre i secondi corrispondono a sequenze ancestrali
#### Cladogrammi e filogrammi: classificazioni degli alberi
Nei cladogrammi, la topologia degli alberi è prioritaria, indicando solamente i collegamenti fra figli e genitori. Nei filogrammi, la lunghezza dei rami è proporzionale alla distanza evolutiva, evidenziando anche l'evoluzione e le relazioni fra le sequenze. 
### Distinzioni e classificazioni in alberi filogenetici
#### Nodi e Rami: ruolo e significato
I nodi esterni (terminali) corrispondono alle unità biologiche attuali osservabili, mentre i nodi interni rappresentano le sequenze ancestrali. Nei cladogrammi, la topologia è fondamentale. 
Nei filogrammi, la lunghezza dei rami indica la distanza evolutiva, rivelando le relazioni fra le sequenze. 
#### Alberi filogenetici: relazioni evolutive fra sequenze
Gli alberi filogenetici mirano a stabilire le relazioni evolutive fra sequenze biologiche, colelgandole a un antenato comune. Attraverso l'allineamento multiplo, si identificano le sequenze evolutive vicine e si delineano le dimensioni evolutive, permettendo di tracciare la storia delle sequenze
#### Numerosità di alberi possibili e algoritmi di ottimizzazione
La complessità nell'identificare la storia evolutiva risiede nella vastità di possibili alberi che possono essere generati. Anche con pochi dati, come dieci otto, si possono ottenere milioni di ocnfigurazioni diverse di alberi. Gli algoritmi di clustering guidano la creazione degli alberi, distinguendosi in due tipologie: quelli basati su clustering e quelli di ottimizzazione. 
#### Algoritmi di clustering: concetto e utilizzo
Gli algoritmi di clustering, come UPGMA, si concentrano sulla formazione di gruppi simili fra dati non conosciuti, dividendo gli oggetti in cluster che presentano somiglianze fra loro. Questi algoritmi giocano un ruolo fondamentale nell'analisi dei dati biologici, aiutando a identificare pattern e relazioni fra le sequenze. 
#### Algoritmi di clustering: neighbor-joining
##### Obiettivo e concetto di clustering
L'obiettivo fondamentale dei metodi di clustering è la creazione di gruppi in cui gli oggetti all'interno di ciascun cluster siano molto simili fra loro, mentre tra cluster diversi vi sia una distanza massima. Questi algoritmi mirano a raggruppare dati in base alle loro somiglianze, senza presupporre una suddivisione predefinita come avviene nella classificaizone
##### Algoritmo Neighbor-joining: processo iterativo
L'algoritmo Neighbor-joining, un metodo di clustering, calcola inizialmente le distanze fra tutte le sequenze. Identifica poi le sequenze più simili e le raggruppa in un cluster. Successivamente, fonde le due unità astronomiche più vicine tramite algoritmo di allineamento, creando una nuova unità astronomica. In ogni passo, ricomputa la matrice delle distanze, ottimizzando l'unione delle sequenze in cluster. 
###### Caratteristiche e funzionamento dell'algoritmo
Questo algoritmo segue un approccio iterativo, eseguendo ripetutamente lo stesso processo di raggruppamento per formare cluster progressiamente più grandi. Ad ogni iterazione, calcola il costo minimo per unire le sequenze e ricompone la matrice delle distanze per il prossimo raggruppamento. Si tratta allora di un algoritmo gerarchico che crea albero in cui i rami hanno lunghezza uniforme, differenziandosi da altri algoritmi di clustering. 
#### Algoritmi di filogenetica: network joining
##### Analisi e costruzione di alberi filogenetici
Nel contesto dell'analisi filogenetica, l'algoritmo di Newtwrk joining è un metodo che crea alberi filogenetici, diversi dal cladogramma, dove la distanza assume un significato specifico. 
##### Struttura iniziale e calcolo delle distanze
L'algoritmo inizia con un albero a stella, in cui un nodo è conneso a diversi figli. Questo modello, detto "non risolto", comprende una struttura neurtrale, con ogni nodo che possiede numerosi figli. 
##### Valutazione della lunghezza dell'albero
Per misurare la lunghezza dell'albero filigenetico, è cruciale valutare la lunghezza complessiva di tutti i rami. La lunghezza dell'albero si calcola come la somma delle lunghezze dei rami, definite dalle distanze fra i nodi. 
##### Calcolo delle distanze e analisi del rischio
Le distanze fra i nodi, ad esempio ad A a B o da A a C, si misurano considerando il percorso fra i nodi. La somma totale delle distanze fra i nodi dell'albero a stella offre una valutazione inizlae del costo dell'albero generato
##### Valutazione e creazione degli alberi
Per creare l'albero filogenetico, l'algoritmo inizia dalla struttura a stella e procede con ottimizzazione delle distanze fra le sequenze. Esplora diverse combinazione di noti per costruire un albero filogenetico che rappresenti al meglio le relazioni evolutive fra le sequenze. 
##### Valutazione dell'albero e possibili approcci
Calcolare la lunghezza dell'albero filogenetico comporta la valutazione delel distanze fra le sequenze, passo cruciale per comprendere la strututra evolutiva delle sequenze biologiche. 
### Algoritmi di filogenetica: calcolo dei costi per la costruzione dell'albero
#### Strategie di risoluzione e ottimizzazione
Nel processo di costruzione dell'albero filogenetico, esistono diverse strategie anche per risolbere nodi specifici e poi ottimizzare la struttura dell'albero. 
#### Approcci per la risoluzione dei nodi
Creare un ramo dell'albero coinvolge la risoluzione di nodi con solo due figli, ad esempio Y e B, portando a una parte dell'albero che risulta risolta
##### Calcolo del costo e valutazione delle distanze
Per determinare il costo dell'albero, è essenziale calcolare le distanze fra i nodi. Quesot processo coinvolge la valutazione di nuovi rami nell'albero e la determinazione delle lunghezze dei percorsi. 
##### Valutazione delle possibilit distanze
Esaminare le diverse strade fra i nodi consente di valutare le possibili distanze fra di essi. Ad esempio, la distanza da A e C può essere calcolata come la somma delle distanze AY, XY e C o come AD - AY - D. 
##### Analisi delle combinazioni e somma delle distanze
Esplorare le diverse combinazioni di percorsi fra i nodi, come AD, AC, AB etc, e la loro somma fornisce un'indicazione dei costi coinvolti nella costruzione dell'albero filogenetico
##### Calcolo del costo totale dell'albero
Per ottenere il costo complessivo dell'albero, è fondamentale considerare la somma di tutte le distanze fra i nodi. Questa somma rappresenta il costo globale dell'intera struttura dell'albero. 
##### Variazioni e conclusioni
L'analisi delle distanze e la loro somma permettono di valutare i costo coinvolti nella costruzione dell'albero filogenetico, fornendo un'indicazione chiara dei passaggi necessari e delle distanze fra nodi. 
### Ottimizzazione degli algoritmi di filogenetica: valutazione dei costi e significatività statistica
#### Calcolo del costo complessivo dell'albero
Nel processo di valutazione dell'albero filogenetico, il costo totale dell'albero viene determinato dalla somma delle lunghezze di tutti i suoi rami, inclusi: Y, XY, C, D, E. Questa valutazione permette di comprendere il costo complessivo della struttura alberata, considerando i rami separati da B. 
#### Identificazione dei contributi delle distanze
Analizzando il costo complessivo, emerge che l'XY contribusce a metà di CD. L'analisi dei contributi delle diverse distanze fra i nodi dell'albero fornisce una comprensione dettagliata dei costi associati alla costruzione e all'isolamento dei nodi. 
#### Analisi delle relazioni fra le distanze
L'approccio di analisi delle distanze fra i nodi, ad esempio AB e XY, permette di ottenere valori specifici che influenzano il costo dell'albero complessivo. Questa valutazione fornisce indicazioni sulle relazioni fra le diverse distanze e i loro contributi al costo complessivo dell'albero
#### Algoritmi di ottimizzazione e valutazione statistica
Gli algoritmi utilizzati nell'ottimizzazione dell'albero filologenico valutano diverse coppie di nodi per minimizzare il costo complessivo. Questo approccio di valutazione statistica, come il metodo di Wurstra, impioega tecniche basate sul bootstrap per generare dati casuali e valutare la significatività statistica dell'albero ottenuto rispetto a quelli generati casualmente. 
#### Significativià statistica e valutazione dei risultati
La valutazione della significatività statistica si basa sull'analisi del numero di volte in cui l'albero ottenuto si rispecchia rispetto a quelli generati casualmente. Il confronto con dati casuali consente di determinare la significaitvità dei risultati ottenuti nell'albero filogenetico 
##### Approfondimenti e conclusioni
L'ottimizzazione degli algoritmi di filogenetica e analisi statistica dei costi complessivi forniscono una comprensione approfondita delle relazioni fra le distanze, dei contributi delle singole distanze al costo totale dell'albero e della significatività statistica dei risultati ottenuti. 
