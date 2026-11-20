# Ricerca delle sequenze: approccio iniziale
La bioinformatica si concentra sulla ricerca delle caratteristiche delle sequenze genetiche. Un passaggio cruciale è identificare nuove sequenze all'interno dei vasti database biologici. Questo processo inizia con la comparazione delle sequenze, alla ricerca di somiglianze mediante algoritmi di allineamento
## Allineamento delle sequenze: costi e complessità
Gli algoritmi di allineamento esatto, come l'allineamento globale e locale, valutano la similarità fra le sequenze. Tuttavia, presentano un costo computazionale elevato e proporzionale alla lunghezza delle sequenze coinvolte. In scenari reali, con un elevato numero di sequenze nel database, il costo aumenta esponenzialmente. 
## Soluzioni alternative: algoritmi approssimati
Data la complessità dei database, si propone di adottare algoritmi approssimati che identificano rapidamente sequenze simili alla sequenza di partenza. Gli algoritmi logistici trovano inoltre un insieme di candidati più plausibile, anche se potrebbero includere sequenze dissimili. 
### Selezione e applicazione degli algoritmi
Dall'insieme dei candidati, si applicano algoritmi di allineamento esatto su un gruppo selezionato. Questo approccio consente di eseguire l'allineamento più rapidamente su un insieme ridotto, tramite algoritmi come Smith e Waters o Mila e Marebuccio. 
#### Approfondimento sugli algoritmi
Tra gli algoritmi più noti e ampiamente utilizzati, si trova FASTA, che ha rivestito un ruolo di rilievo in bioinformatica grazie alla sua diffusione e al suo utilizzo prolungato. 
#### Evoluzione di FASTA: Da FASTA-P a FASTA-A
L'algoritmo FASTA è stato inizialmente sviluppato come FASTA-é, dedicato esclusivamente alle sequenze proteiche. Tuttavia, la versione successiva, FASTA-A, si è evoluta per operare sia su sequenze proteiche che su quelle nucleotidiche. Si veda quindi l'evoluzione e l'uso di FASTA-A, creato da Dilson e Littman. 
##### Il formato FASTA: introduzione chiara
Il termine FASTA non indica solo un algoritmo, ma anche un formato di file. Questo formato di file, utilizzato per passare dati all'algoritmo FASTA, è diventato ampiamente accetto in vari software di bioinformatica. Si tratta di un semplice file di testo contenente commenti e sequenze, leggibile anche da molti software bioinformatici. 
##### Struttura del formato FASTA: facile e accessibile
Il formato FASTA è testuale e intuitivo. Consiste in commenti preceduti dal simbolo maggiore (>), seguiti dalle sequenze, interrotte da un nuovo simbolo maggiore o dalla fine del file. Questo formato offre anche facilità di modifica tramite qualsiasi editor di testo e permette il passaggio diretto dalle sequenze ai software bioinfroamtici. 
##### L'algoritmo FASTA: approccio efficiente
L'algoritmo FASTA mira a individuare rapidamente se una sequenza (come S2) potrebbe essere simile a un'altra (come S1) all'interno del database. Si utilizza quindi una "lookup table" per confrontare le sequenze, offrendo allora un metodo efficiente per selezionare candidati validi, evitando l'allineamento esatto che è computazionalmente più oneroso. 
##### Applicazione pratica: allineamento con FASTA
Nell'algoritmo FASTA, il confronto fra sequenze (come S1 e S2) è fondamentale. Si cerca allora di verificare se una sequqenza può essere un candidato valido all'interno del database, evitando l'allineamento diretto per selezionare le sequenze più promettenti. 
##### Vantaggi e utilizzo: potenziale di FASTA
L'approccio di FASTA offre un metodo efficiente per confrontare sequenze senza dover eseguire costosi allineamenti esatti. La sua semplice struttura di file e l'efficacia nell'identificare candidati potenziali lo rendono un'improtante risorsa nella bioinformatica. 
#### Anallisi delle sequenze e allineamento: algoritmo in azione
L'algoritmo in questione analizza le sequenze per individuare possibili allineamenti. si parte da un insieme di possibili amminoacidi, posti su righe della taella, e si procede confrontando anche le posizioni assunte da ogni simbolo nelle sequenze considerate. Questa operazione, se la sequenza è lunga N, comporta un costo N. 
##### Allineamento sequenziale: comprensione delle differenze
Successivamente, si valutano le differenze fra le posizioni dei simboli nelle sequenze S1 e S2, ottenendo una serie di confronti fra i numeri. Questo confronto fra le posizioni dei simboli si basa anche su scansione lineare, rendendo la complessità dell'algoritmo di ordine N^2. 
##### Utilizzo delle differenze: identificazione dei punti di allineamento
L'idea chiave è individuare le differenze identiche fra le sequenze, che indicano la possibilità di uno slittamento per ottenere allineamento perfetto. Ad esempio, se due differenze hanno stesso valore, si può anche far slittare una sequenza rispetto all'altra per allinearle. 
##### Approccio all'allineamento: ricerca di sequenze correlate
L'algoritmo procede identificando le zone in cui le sequenze potrebbero allinearsi, basandosi sulle differenze identiche fra i numeri. Si cerca poi di individuare i punti in cui le sequenze mostrano una corrispondenza nelle posizioni. 
##### Rappresentazione matriciale: visualizzazione chiara delle corrispondenze
Per una migliore comprensione, si può utilizzare una rappresentazione matriciale dei punti di allineamento fra le sequenze. Questa matrice permette inoltre di visualizzare in modo più chiaro le parti comuni fra le sequenze, anche se non è necessaria per il funzionamento dell'algoritmo stesso. 
##### Esplorazione delle possibilità: analisi visiva delle sequenze
Questa rappresentazione a matrice delle sequenze permette di esplroare visivamente le zone comuni e le corrispondenze fra i simboli, facilitando la comprensione delle relazioni fra le sequenze. 
#### Analisi delle differenze e allineamenti: matrice di allineamento
La matrice di allineamento, generata tramite le differenze tra sequenze, rivela i punti di allineamento e le relative distanze fra i simboli. Si individuano allora le corrispondenze fra le posizioni dei caratteri in modo visivo attraverso questa matrice. 
##### Identificazione dei punti di allineamento: distanze e corrispondenza. 
Si categorizzano i punti di allineamento in base alla distanza fra i simboli. A distanza zero, sulla diagnolae, si evidenziano le corrispondenze diretta fra simboli uguali. Poi, si esplorano allineamenti a distanza 1, 5, 4, 8, 10 e così via. 
##### Rappresentazione dei dati: utilizzo della matrice
La matrice rappresenta solo i punti di allineamento fra le sequenze, facilitando la comprensione visiva dei corrispondenti caratteri. Le distanze negative indicano invece il retrocessamento di una sequenza rispetto l'altra
##### Analisi dettagliata: esplorazione dei dati in tabella
L'analisi dettagliata rivela i punti di allineamento e le relative posizioni fra i simboli. Si considerano allora i casi di distanze positive e negative, individuando le corrispondenze fra i simboli per ciascuna distanza. 
##### Utilizzo della matrice: supporto visivo per l'algoritmo
La matrice rappresenta visivamente gli allineamenti fra le sequenze, offrendo un supporto visivo per comprendere i punti di corrispondenza e le relative posizioni fra i simboli. 
#### Allineamenti locali e matrici di sostituzione: ottimizzazione delle sequenze
In questo processo, si esplorano gli allineamenti locali fra le sequenze, identificando i semgneit di massimo interesse. Si utilizzano matrici di sostituzione per valutare l'efficacia dell'allineamento fra gli amminoacidi, attribuendo loro punteggi sulla base delle loro proprietà di accoppiamento. 
##### Applicazione delle matrici di sostituzione: determinazione dei vantaggi
Le matrici di sostituzione, sia a campo che in blocco, definiscono le relazioni di accoppiamento fra gli amminoacidi. Attraverso queste matrici, si valutano i benefici dell'allineamento fra i diversi amminoacidi, determinando l'efficacia dell'accoppiamento fra di essi. 
##### Soglia di accettazione e selezione dei segmenti: fase di scartamento
Si applicano le soglie per scartare i segmenti poco vantaggiosi. Le regioni non sufficientemente efficaci vengono eliminate, concentrandosi sui segmenti con i punteggi più elevati per la fase successiva dell'algoritmo. 
##### Fusione dei segmenti selezionati: creazione di allineamenti coerenti
Le migiori regioni selezionate vengono unite tramite inserimento di spazi (gap) in posizioni adeguate. Questa fase mira a costruire allineamenti coesi fra le regioni selezionate, utilizzando opportunamente spazi per fondere i segmenti adiacenti. 
##### Valutazione e applicazione delle regole di allineamento: raffianmento dell'allineamento
L'allineamento così ottenuto viene valutato utilizzando criteri classici come match, mismatch, apertura e chiusura del gap. Se l'allineamento è valido, la sequenza S2 viene inserita nella sequenza di allineamento risultante.
##### Considerazioni sull'allineamento
L'allineamento ottenuto è un risultato di un metodo euristico, quindi potenzialmente interessante ma soggetto a valutazioni ulteriori basate su regole di allineamento classiche per confermarne l'efficacia e l'accuratezza.
#### Processo di allineamento locale e scelta dei top allineamenti
Nel processo di allineamento, i migliori 10 allineamenti locali sono selezionati in base ai punteggi più eelvati attribuiti dalle matrici di sostiuzione considerate. Questi allineamenti locali sono ottenuti con algoritmo rapido e lineare rispetto invece alle dimensioni delle sequenze coinvolte, permettendo valutazione abbastanza veloce delle possibili candidature. 
#### Allineamenti locali e applicazione di algoritmi ottimali
I 10 migliori allineamenti locali sono uniti tramite un algoritmo ottimale, come quello di Smith & Woffman, per determinare una similitudine complessiva fra le sequenze. Tuttavia, l'allineamento ottenuto potrebbe non essere necessariamente il migliore, potendo presentare alcuni svantaggi o valori negativi da considerare. 
##### Ruolo delle matrici di sostituzione: vantaggi dell'allineamento
I vantaggi dell'allineamento sono rappresentati dalle valutazioni delle matrici di sostituzione utilizzate, fornendo un'indicazione dell'efficacia dell'allineamento in termini di energia e sostituzione fra le sequenze. 
##### Considerazioni sull'allineamento locale
L'allineamento locale, sebbene più rapido e adatto a sequenze simili e di lunghezza comporabile, non è sempre il metodo più idoneo. L'analisi globale può anche essere più utile in contesti specifici, come confronti fra genomi completi, sebbene possa richiedere più tempo e risorse. 
##### Metodologia di selezione dei candidati: processo iterativo
Il processo di selezione dei candidati utilizza diverse metodologie, come la scelta dei top allineamenti e l'applicazione di algoritmi ottimali per valutare la similitudine fra le sequenze. La seleizone è guidata dalle caratteristiche delle matrici di sostizuione e della necessità specifiche dell'analisi. 
##### Fase di scelta e applicazione delle regole di allineamento
Nella fase di scelta, vengono considerati i vantaggi dell'allineamento secondo le matrici di sostituzione. Le regole di allineamento guidano la selezione e l'applicazione delle migliori sequenze allineate per ottenere risultati accurati 
#### Generazione e selezione delle sequenze affini
Nel processo di generazione delel sequenze affini, vengono considerate tutte le possibili coppie di amminoacidi o nucleotidi, creando una tabella che tiene anche conto di tutte le combinazioni. Questo approccio è fondamentale per comprendere le posizioni e le differenze fra gli amminoacidi nelle sequenze. 
##### Ragionamento sulle sequenze e sulla lunghezza di parola
Nel lavoro su nucleotidi, si preferisce considerare tutte le possibili combinazioni di 3 o 4 nucleotidi, anzichè cercare singoli simboli. La scelta delle lunghezze delle sequenze affini, comunemente da 6 o 8, risulta cruciale nella tabella di Ducat, considerando la complessità delle sequenze da analizzare. 
##### Analisi delle sottostringhe sovrapposte
Le sequenze vengono poi sezionate in sottostringhe sovrapposte di lunghezza scleta W, consentendo di questo modo la valutazione più dettagliata della similarità fra frammenti. Questo processo permette anche di generare sequenze affinia  partire da una sequenza di partenza, modificando uno o due simboli per volta. 
##### Valutazione della similarità e definizione di soglie
La similarità fra le sequenze viene valutata anche attraverso una soglia definita, determinando quali sequenze affini soddisfino i criteri stabiliti. La selezione delle sequenze avviene in base al superamento di una soglia di similarità, considerando valori di affinità positivi e negativi fra i simboli confrontati. 
##### Processo di selezione e aspetti algoritmici
La scelta delle sequenze avviene in base a parametri algoritmici, inclusa la soglia di similarità, che può variare per definire la rilevanza delle sequenze affini. Questo processo consente anche di scartare sequenze al di sotto di una determinata affinità rispetto alla sequenza di riferimento. 
##### Passaggi per la generazione dei values
Il primo passo consiste nella generazione di stringhe di lunghezza specifica, seguito dalla selezione delle sequenze nel database che contengono almeno una delle stringhe generate. Questo metodo, inoltre, permette di individuare e selezionare le sequenze più rilevanti in base ai criteri di similarità definiti. 
#### Selezione e allineamento dei frammenti
Il processo di selezione e allineamento dei frammenti si basa sull'individuazione di sequenze simili e sulla successiva valutazione dell'allineamento complessivo per determinare la loro rilevanza. 
##### Definizione e selezione di sequenze affini
Una fase iniziale consiste nell'identificare e selezionare sequenze contenenti almeno una porzione in comune con la sequenza di interesse. Questo permette di individuare pezzetti rilevanti all'interno del database. 
##### Allineamento e valutazione della similarità
Una volta individuati i frammenti in comune, si procede a valutare l'estensione di tali frammenti sia in direzione positiva che negativa, determinando l'allineamento in modo da valutare l'adattamento delle sequenze coinvolte. 
##### Estensione dei frammenti e valutazione globale
L'estensione di un frammento coinvolge il confronto fra le sequenze, considerando match e mismatch. Questo processo permette di valutare il punteggio complessivo dell'allineamento e di decidere se la sequenza estesa rientra nei criteri prestabiliti. 
##### Valutazione del punteggio complessivo e selezione finale
La valutazione complessiva dell'allineamento viene eseguita, utilizzando anche una soglia di accettabilità per determinare l'efficacia dell'allineamento stesso. Se il punteggio supera la soglia stabilita, la sequenza viene inclusa nei candidati per ulteriori analisi. 
#### Definizione di HSP
Il frammento di allineamento con un punteggio sufficientemente alto viene definito come "HSP" (high-scoring segment pair), indicando la rilevanza oltre che la similitudine significativa fra le sequenze coinvolet nel confronto e nell'allineamento. 
#### Ottimizzazione e selezione dei candidati
Nella ricerca dei migliori candidati per l'allineamento, si adottano strategie per ottimizzare la selezione e ridurre il numero di falsi positivi e negativi
##### Definizione di HSP e HIT
L'High-scoring segment pair (HSP) indica la corrispondenza fra segmenti ad alto punteggio. La presenza di almeno un frammento affinito, con punteggio significativo, definisce la sequenza di database come "sequenza caratteristica" o HIT. 
##### Considerazioni su multipli corrispondenti
E' comune trovare più HSP nella stessa sequenza di database. Ad esempio, uan sequenza può contenere affinità con diverse porzioni nella sequenza di interesse. Questi multipli corrisponenti rendono cruciale la precisione nella selezione. 
##### Approccio a 2HIT per ridurre i candidati
L'approccio 2HIT, ulteriore raffinattezza nell'analisi, richiede che le sequenze che abbiano almeno due corripsondenze ravvicinate (meno di 40 simboli di distanza). Questa strategia mira a ridurre il numero di candidati, favorendo maggiore precisione nell'allineamento 
##### Compromesso fra falsi positivi e falsi negativi
Le impostazioni dei parametri di ricerca implicano una ricerca di compromesso fra falsi positivi e falsi negativi. Modificando la tolleranza della ricerca, si possono favorire uno dei deu tipi di errore a discapito dell'altro, quindi è cruciale trovare un equilibrio. 
##### Ruolo dei parametri predefiniti
Molti parametri sono predefiniti nei sistemi, basati su studi statistici e bilanciamento fra falsi positivi e falsi negativi. Questi valori sono stati determinati per ottenere il giusto compromesso nell'identificazione dei candidati più idonei all'allineamento. 
##### Bilanciare i falsi positivi e negativi
L'ottimizzazione della ricerca è una sfida perchè l'aumento dei falsi positivi potrebbe portare a idenificare erroneamente sequenze non simili, mentre un'eccessiva riduzione potrebbe far perdere corrispondenze significative. La regolazione dei parametri richiede una considerazione attenta per ottenere risultati accurati nell'allineamento delle sequenze. 
#### Filtraggio e significatività degli allineamenti
Nel processo di ricerca, si utilizzano filtri per escludere regioni a bassa complessità. Queste sequenze ripetitive e comuni non contribuiscono in modo significativi all'allineamento. 
#### Parametri di BLAST e l'importanza di E-value
BLAST offre la possibilità di filtrare regioni a bassa complessità automaticamente. Inoltre, fornisce un parametro rilevante chiamato E-value, utilizzato per valutare la significatività dell'allineamento ottenuto. 
##### Significatività e probabilità nell'allineamento
La significativià di un allineamento è legata alla probabilità che esso sia ottenuto casualmente. Si considera la probabilità di ottenere un allineamento con un determinato punteggio S, utilizzando sequenze casuali
#### Distribuzione di Cumbel e approccio di BLAST
La probabilità di significatività segue la distribuzione di Cumbel. BLAST utilizza il valore di e-value, calcolato in base ai parametri dell'allineamento e la lunghezza delle sequenze coinvolte.
##### Calcolo della significatività dell'allineamento
ILEDIU identifica il numero di sequenze casuali con un punteggio di allineamento uguale o migliore rispetto a quello ottenuto. Una bassa frequenza di sequenze casuali con un allineamento simile suggerisce una significatività elevata.
##### Interpretazione dei parametri di significatività
Analogamente al p-value, maggiore è la significatività, minore è la probabilità che l'allineamento sia ottenuto per caso. Tuttavia, mentre il p-value varia tra 0 e 1, l'e-value può crescere oltre 0, indicando una maggiore significatività in relazione ai dati casuali.
#### Varianti di BLAST: approfondimento sulle possibili traduzioni
Nell'analisi delle varianti di class, si evidenziano cinque diverse categorie: 
- BLAST N
- BLAST P
- BLAST X
- T-BLAST N
- T-BLAST X
Queste varianti rappresentano i differenti approcci nella ricerca e nella traduzione delle sequenze nei database. 
#### Differenze fra le verianti: approccio alla traduzione
Le varianti di BLAST N e BLAST P operano in database specifici: la prima, con sequenze nucloetidiche e la seconda con sequenze proteiche. Tuttavia, la variante in BLAST X premette una flessibilità maggiore, consentendo di tradurre sequenze nucleotidiche in proteine e cercarle in database proteici. 
#### Traduzione delle sequenze: errori e possibili ambiguità
La traduzione da sequenza nucleotidica a sequenza proteica può generare ambiguità. Ogni sequenza nucleotidica corrisponde a un aminoacido, ma potrebbero esserci diverse traduzioni corrette per una singola sequenza, dipendenti da contesti non sempre noti.
#### Multipla traduzione: sei possibili combinazioni
Date le ambiguità nella traduzione, una sequenza nucleotidica può avere fino a sei traduzioni possibili. La traduzione non è univoca, poiché una singola lettera potrebbe essere parte di più di una sequenza o traduzione.
##### Mutazioni e ambiguità nella traduzione
Le variazioni nelle sequenze possono generare diverse traduzioni, ma talvolta, l'ambiguità deriva dalla mancanza di informazioni chiare sull'inizio e la fine di una sequenza. L'interpretazione di una singola lettera può essere influenzata da contesti precedenti sconosciuti.
##### Considerazioni Fini: comprensione delle traduzioni e mutazioni
Le varianti di class e le possibili traduzioni evidenziano la complessità nell'interpretare le sequenze. L'identificazione di una singola lettera può essere soggetta a diverse interpretazioni, influenzate dalle informazioni pregresse e dalle eventuali mutazioni della sequenza.
#### Traduzione e variabili di BLAST: comprenisone dei diversi approcci
La traduzione delle sequenze e le varie opzioni di BLAST (basic local alignement search tool) offrono diverse prospettive nella ricerca e nelal comprensione delle sequenze di DNA e proteine
#### Traduzione delle sequenze: la complessità del six-frame translation
La traduzione delle sequenze da DNA a proteine è complessa, con molte possibili traduzioni. Il processo di Six-Frame Translation offre sei diverse opzioni, sia sullo strand diretto che inverso, generando varie combinazioni da considerare. 
#### Differente fra database: nucleotidico vs proteico
La discrepanza tra i database nucleotidici e proteici può portare a risultati diversi. Una sequenza potrebbe essere presente nel database proteico ma assente in quello nucleotidico, creando confusioni nell'individuazione.
#### Incertezze nella traduzione: direzione dello strand e ambiguità
L'incertezza nella direzione dello strand può generare confusione. La differenza tra lo strand diretto e inverso può influenzare la presenza della sequenza nei diversi database.
#### Comprensione delle variazioni: T-BLAST-N come approccio complesso
Tblastn, una delle varianti, esegue una traduzione completa delle sequenze nucleotidiche e proteiche in sei possibili modi, confrontando tutte le combinazioni generate. Questo metodo complesso offre una visione ampia ma dettagliata delle possibili corrispondenze.
#### Difficoltà nella traduzione inversa: da proteina a nucleotide
La traduzione inversa da proteina a nucleotide è estremamente complicata a causa delle molte possibili traduzioni per ogni aminoacido. Questo processo genera un elevato numero di combinazioni da considerare, rendendo difficile una traduzione diretta.
#### Risultati ambigui: interpretazione dei risultati di BLAST
L'interpretazione dei risultati di Blast può essere complessa. Le sequenze mancanti possono derivare dalle differenze nei database o dalle sfide nella traduzione inversa, creando ambiguità nell'individuazione delle sequenze specifiche.
#### Navigazione e parametri di BLAST: introduzione e utilizzo del sito BLAST
Blast, uno strumento essenziale in bioinformatica, offre diverse opzioni di ricerca e parametri per eseguire analisi su sequenze di DNA e proteine.
##### Guida all'interfaccia di BLAST: analisi e scelte preliminari
L'interfaccia di Blast presenta diverse opzioni, tra cui "blastn", "blastp", e "blastx". Qui è possibile inserire sequenze o identificativi di database noti per effettuare ricerche specifiche.
##### Parametri dell'algoritmo: impostazioni e scelte disponibili
Nell'impostazione dell'algoritmo, è possibile modificare vari parametri come la dimensione della parola, la matrice di scoring, i costi di apertura ed estensione del gap, e filtrare le regioni a bassa complessità.
##### Esecuzione di BLAST: utilizzo di algoritmo e tempi di ricerca
Dopo aver inserito la sequenza o l'identificativo, l'esecuzione di Blast richiede del tempo. I tempi di ricerca possono variare notevolmente a seconda dell'algoritmo utilizzato e della complessità della query.
##### Risultati di BLAST: interpretazione delle informazioni
I risultati di Blast mostrano la similarità delle sequenze trovate, indicando il punteggio di allineamento, la percentuale di identità e la probabilità di osservare similitudini casuali.
##### Analisi dei risultati: dettagli e informazioni aggiuntive
Blast fornisce dettagli sull'allineamento tra proteine e DNA, consentendo l'accesso a informazioni specifiche sull'identificativo della proteina trovata.
###### Blast N: variante di blast
"Blast End" è una variante di Blast che potrebbe offrire risultati più rapidi ma con minore accuratezza rispetto alla versione standard di Blast.
###### Conclusioni su BLAST: strumento versatile ma con specifiche differenze
L'utilizzo di Blast richiede la comprensione dei suoi parametri e delle varie opzioni disponibili, consentendo agli utenti di ottenere risultati diversificati e dettagliati in base alle necessità specifiche di ricerca bioinformatica.
###### Allineamento con sequenze nucleotidiche: analisi e parametri in BLAST END
L'allineamento in Blast End si concentra sulle sequenze nucleotidiche, offrendo parametri specifici che possono influenzare il risultato dell'analisi.
###### Differenze dei parametri in BLAST END: World size e matricità
I parametri variano rispetto alla versione standard di Blast: la "World Size" ora rappresenta il numero di sequenze, consentendo un range più ampio (da 16 a 256) per allineamenti più complessi.
###### Costi di Match e Mismatch: configurazioni e scelte limitate
Nel Blast End, i costi di match e mismatch sono predefiniti: il match vale 1, il mismatch -2. Le opzioni di configurazione sono limitate a scelte predefinite, imponendo una selezione specifica e non arbitraria.
###### Costi del GAP e focalizzazione dell'organismo: configurazioni aggiuntive
Si possono definire i costi del gap, scegliendo tra un modello lineare o specificando costi di apertura ed estensione. È possibile anche concentrarsi su un organismo specifico anziché cercare in tutti gli organismi noti.
###### Chiusura sull'allineamento singolo: conclusioni e punti essenziali
Questa sezione dettaglia i principali aspetti da considerare nell'utilizzo del Blast End per allineamenti su sequenze nucleotidiche, offrendo una panoramica dei parametri e delle impostazioni disponibili per risultati più accurati.