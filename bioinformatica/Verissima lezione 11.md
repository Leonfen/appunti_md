
# Analisi computazionale della gene prediction
La gene prediction rappresenta una fase cruciale nell'identificare le parti codificanti di una sequenza di DNA. 
Si vedano quindi i passi chiavi che sono coinvolti in questo processo presentano tre aspetti fondametnali:
- Individuazione delle ORF
- Analisi dei sensori di segnale e contenuto
- Valutazione della struttura ordinata delle basi nelle regioni codificanti
## Individuazione delle ROF (Open Reading Frames)
Nel processo di gene prediction, il primo passo consiste anche nell'individuare le ORF, ovvero le porzioni di sequenza che vanno da un codone di start a uno di stop. 
Questa fase è inoltre essenziale per determinare anche le potenziali regioni codificanti. 
## Analisi dei sensori di segnale e contenuto
Una volta individuate le ORF, l'analisi prosegue anche esaminando i sensori di segnale e contenuto all'interno della sequenza. 
I sensori di segnale includono quindi siti promotori ed altre compoennti che precedono una regione codificante, mentre i sensori di contenuto valutano la presenza di informazioni specifiche, come la ferquenza di tiolettine ed esameri
### Valutazione della struttura ordinata delle basi
Aspetto spesso trascurato è la considerazione della disposizione ordinata delle basi nelle regioni codificanti. Alcuni studiosi, inoltre, suggeriscono che la sequenza di basi in queste regioni sia meno causale rispetto alle regioni non codificanti. 
Le misure basate sulla mutua informaizone vengono anche impiegate per valutare quanto la disposizione delle basi sia strutturata e non casuale. 
#### Mutua informazione e matrice di transizione
La mutua informazione valuta l'influenza reciproca fra due simboli, ad esempio, fra una base G e la successiva. 
Viene inoltre calcolata utilizzando una matrice di transizione, costruita confrontando anche regioni codificanti con regioni non codificanti. 
La matrice viene successivamente normalizzata. 
#### Traduzione in amminoacidi e normalizzazione delle occorrenze
Le regioni estratte vengono quindi tradotte in amminoacidi, e per ogni coppia di amminoacidi, viene calcolato il numero di occorrenze. 
Questo valore viene anche normalizzato, offrendo allora una prospettiva più accurata sulla frequenza delle coppie amminoacidiche nelle regioni codificanti. 
#### Analisi della mutua informazione nelle sequenze amminoacidiche
Questa analisi riveste inoltre importanza nel determinare la presenza di pattern significativi nelle sequenze, indicando così la potenziale nautra codificante o non codificante di una regione. 
#### Calcolo della mutua informazione: sequenze conosciute e sconosciute
Per comprendere quindi la frequenza delle interazioni fra aminoacidi, consideriamo anche una matrice di transizione che rappresenta quante volte un amminoacido è seguito da un altro nelle sequenze conosciute. 
##### Matrice di transizione per le sequenze conosciute
Prendiamo allora come esempio una sequenza di amminoacidi (K, L, I, M, J, C) e calcoliamo inoltre la frequenza di occorrenza fra le coppie. 
La matrice risultate sarà inoltre normalizzata per ottenere valori fra 0 e 1, indicando così la probabilità di transizione fra amminoacidi. 
##### Appliaczione alle sequenze sconosciute
Una volta ottenute le matrici per regioni codificanti e non, applichiamo lo stesso principio a sequenze sconosciute. 
Calcoliamo quindi la mutua informaizone, misurando l'influenza reciproca fra amminoacidi, mediante sommatoria del logaritmo dei valori di transizione fra le posizioni.
Questa misura ci fornisce inoltre un'indicazione sulla struttura e la regolarità della seqeunza, consentendo così di inferire se la regione sia potenzialmente codificante. 
##### Normalizzazione e interpretazione dei risultati
La normalizzazione delle matrici di transizione è cruciale per ottenere valori comparabili fra sequenze di lunghezza diversa. 
Dividendo allora ogni elemento per la somma totale, garantiamo che i valori siano compresi fra 0 e 1, facilitando anche la comparazione e valutazione della significatività delle interazioni. 
#### Analisi della mutua inforamzione per identificare la codifica nelle sequenze amminoacidiche
L'analisi della mutua informaizone per determinare la presenza di codifica nelle sequenze aminoacidiche, attraverso utilizzo di matrici di transizione e calcoli comparativi.
##### Matrici di transizione ed analisi delle sequenze conosciute e sconosciute
L'analisi inizia con la comprensione delle matrici di transizione, che rappresentano la frequenza con cui un aminoacido è seguito anche da un altro nelle sequenze conosicute. 
Queste matrici vengono inizialmente calcolate per sequenze note in letteratura, sia per regioni codificanti che non codificanti. 
###### Calcolo dell'indicie di informazione per sequenze conosciute
Le matrici di transizione vengono calcolate separatamente per le regioni codificanti e non codificanti, fornendo un indice in quanto frequentemanete un amminoacido sia seguito da un altro in queste sequenze.
Questo indice rappresenta inoltre la struttura e la probabilità delle interazioni nella sequenza. 
###### Applicazione alle sequenze sconosciute
Quando si valuta una sequenza sconosciuta, la sua matrice di transizione viene calcolata e confrontata con quelle ottenute dalle sequenze note. 
Questo confronto consente di determinare se la sequenza ignota sia più simile alle regioni codificate e non codificate, fornendo indicazione sulla sua natura. 
##### Utilizzo delle matrici precedentemente calcolate
Le matrici di transizione calcolate per sequenze note in letteratura rimangono costanti e fungono così da punti di riferimento per il confronto con nuove sequenze. 
Questi dati noti vengono anche confrontati con le matrici calcolate per sequenze ignote per determinare la somiglianza o la dissimilarità con le regioni codificate e non codificate. 
## Analisi delle sequenze aminoacidiche e valutazione dell'entropia
### Analisi delle sequenze conosciute e sconosciute
L'analisi inizia distinguendo anche l'influenza degli aminoacidi nelle sequenze casuali rispetto a quelle codificanti. 
Nelle regioni casuali, gli aminoacidi non influenzano ciò che segue, mentre nelle regioni codificanti hanno un impatto sul susseguirsi degli amminoacidi
#### Calcolo degli indici e loro significato
Gli indici calcolati differiscono in natura: le sequenze casuali, essendo più casuali, trasportano meno informazioni, mentre le sequenze codificate hanno un peso informativo maggiore. 
Questi indici, ottenuti dalla letteratura, sono confrontati con le sequenze non note per valutarne la natura
#### Calcolo dell'indice per sequenze sconosciute
Il calcolo di un nuovo indice attraverso una matrice 20x20 per sequenze non conosciute, basato su occorrenze delle coppie aminoacidiche, permette di non confrontare e valutare se tale indice sia più simile a quello codificante o non codificante.
### Utilizzo delle matrici di occorrenza e normalizzazione
Le matrici di occorrenza, ottenute dalle sequenze note e non note, sono essenziali per il calcolo degli indici. Queste matrici, di dimensioni 20x20, rappresentano anche il numero di occorrenze di coppie di aminoacidi, sia nelle regioni codificanti che non codificanti
#### Interpretazione e normalizzazione dei risultati
La normalizzazione è necessaria per confrontare indici derivati da sequenze di lunghezze diverse, garantendo un confronto equo. 
Tale confronto è cruciale per determinare se una sequenza socnoscita assomigli più a una regione codificante o non codificante. 
#### Valutazione dell'entropia e contenuto informativo
L'entropia, comunemente intesa come il grado di disordine di un sistema, è utilizzata anche come misura del contenuto informativo delle sequenze. 
Si valuta quindi la probabilità infroamtiva di eventi come parte dell'analisi delle sequenze amminoacidiche. 
#### Teoria dell'informazione ed entropia nelle sequenze
##### Concetti fondamentali della teoria dell'informazione
La teoria inizia illustrando come il contenuto informativo sia inversamente proporzinoale alla probabilità di verificarsi. 
Eventi comuni hanno quindi un basso contenuto informatiov, mentre quelli rari e inattesi hanno alto contenuto inforamtivo
###### Calcolo del contenuto informatico
Il contenuto informatico di un evento si calcola utilizzato il -log(p(E)). Più bassa è quindi la porbabilità, maggiore sarà il contenuto informativo
###### Definizione dell'entropia
L'entropia rappresenta il valore atteso del contenuto informativo, sommando il prodotto della probabilità dell'evento per il suo contenuto informatico. 
E' una misura della casualità nella sequenza.
#### Applicazione dell'entropia alle sequenze nucleotidiche
Si costruisce poi un vettore multidimensionale così da rappresentare la frequenza di ciascuna base nucleotidica in diverse porizoni anche all'interno di una sequenza. 
Il vettore, rappersentato come F, riflette la frequenza di occorrenza di ciascuna base in specifiche posizioni
##### Interpretazione del vettore F e delle frequenze nucleotidiche
Il vettore F, con dodici dimensioni corrispondenti alle quattro basi e allte tre posizioni, riflette anche il numero di occorrenze di ciascuna base nucleotidica in specifiche posizioni. 
Il vettore multidimensionale offre anche informazioni sulel frequenze delle basi nelle posizioni specifiche all'interno delle sequenze nucleotidiche. 
### Calcolo delle probabilità e dell'entropia nei vettori delle sequenze
#### Fondamenti del calcolo probabilistico
Si illustra come la divisione degli elementi per la lunghezza della stringa generi anche una serie di frequenze relative, offrendo così la probabilità di occorrenza di specifici eventi in determinate posizioni
##### Calcolo delle probabilità delle posizioni
La suddivisione degli eleemtni per la lunghezza della stringa fornisce le probabilità di occorrenza di specifici eventi in posizioni precise del vettore. 
Questo approccio consente anche di calcolare l'entropia, valutando così il grado di disordine del vettore
##### Calcolo dell'entropia del vettore
Utilizzando la formula che somma il prodotto della probabilità di occorrenza per il logaritmo della stessa probabilità, si ottiene anche l'entropai del vettore. 
Questo valore indica allroa quanto sia disordinato il valore stesso
#### Applicaizone dell'entropia e comparazione delle sequenze
Si utilizza il vettore di probabilità per confrontare quindi il grado di disordine fra le diverse sequenze. 
Si introduce inoltre il concetto di divergenza, che permette così di valutare quanto due sequenze siano simile fra loro dal punto di vista delle frequenze casuali
##### Calcolo della divergenza fra le sequenze
La divergenza, calcolata utilizzando due vettori 12-dimensionali derivati da sequenze diverse, offre anche indicazione del grado di disordine e similitudine fra le sequenze stesse. 
Questo approccio fonrnisce poi una prospettiva differente rispetto all'allineamento delle sequenze, valutando così la similitudine basata sulle frequenze casuali. 
#### Applicazioni della divergenza nelle analisi delle sequenze
La divergenza si rivela utile per valutare la similitudine di sequenze da una prospettiva di disordine. Mentre tradizionalmente si considera l'allineamento per valutare la similitudine, la divergenza apre una nuova prospettiva, focalizzandosi sulle frequenze delle basi e sul grado di disordine nelle sequenze.
##### Parametri chiave per il confronto fra le sequenze
I parametri chiave per il confronto tra sequenze includono le lunghezze delle sequenze (N1 e N2) e il vettore F ottenuto considerando l'intera lunghezza combinata delle sequenze coinvolte. La divergenza offre un approccio complementare nell'analisi delle sequenze, considerando il loro aspetto di disordine e casualità.
### Confronto fra sequenze e valutazione delle tecniche algoritmiche
#### Confronto e caratterizzazione delle sequenze
Partendo dalle sequenze S1 ed S2, procediamo anche al calcolo dei rispettivi vettori F1 ed F2. Determiniamo allora le frequenze delle basi presenti in posizioni specifiche all'interno di ciascuna sequenza, utilizzando questo approccio per valutare anche il grado di disordine delle stringe. 
Otteniamo poi il vettore F concatenando le due sequenze, consentendo valutazione unificata del disordine complessivo. 
#### Misura di differenza e divergenza fra sequenze
Il grado di disordine fra le due sequenze è valutato anche come F0, che indica la similarità fra le sequenze, e tramite la misura di differenzza. 
La misura di differenza, rappresentata da C, riflette la distanza fra le sequenze. 
Quando la differenza risulta significativa, T cresce, riflettendo inoltre la grande disparità fra le sequenze confrontate. 
#### Valutazione delle tecniche algoritmiche
Nel contesto della bioinformatica, valutiamo le tecniche algoritmiche considerando concetti chaive come la sensibilità e specificità. 
La sensibilità indica la capacità della tecnica di individuare tutti gli elementi rilevanti, mentre la specificità valuta invece la sua precisione nel trovare solo elementi specifici di interesse 
Questi valori sono essenziali di modo da valutare l'efficacia delle tecniche nell'identificare e classificare correttamente gli elementi di interesse all'interno del DNA. 
##### Misurare sensibilità e specificità.
La sensibilità si misura considerando anche gli esoni correttamente identificati rispetto al totale degli esoni effettivi presenti nella sequenza. 
La specificità, invece, riflette la precisione nel trovare solo esoni corretti rispetto a quelli totali individuati. 
#### Calutazione dei risultati e concetti fondamentali
##### Valutazinoe dei risultati
Esaminiamo allora gli esoni corretti e totali identificati in un confronto fra previsioni e realtà. 
gli esno corretti sono inoltre quelli corrispondenti alle regioni rosse, mentre quelli totali prevedibili sono invece inclusi nella previsione. 
Affrontiamo quidni le varie soluzioni in cui la corrispondenza fra esoni corretti e totali può anche differire a seconda delle predizioni effettuate
##### Concetti fondamentali: sensnbilit, specificità
La sensibilità misura la capacità di individuare tutti gli elementi rilevanti, mentre la specificità valuta la precisione di trovare solo gli elementi di interesse. 
Si noti come entrambi riflettino in realtà l'efficenza e accuratezza nell'identificare e distinguere gli elementi all'interno del DNA
##### Interpretazione delle misure
Si noti la significatività di sensibilità e specificità, esaminando inoltre il loro intervallo di valori. 
Entrambi questi indicatori forniscono informaizoni complementari, uno valuta la complettezza delle previsioni, mentre l'altro la precisione nell'individuare solo ciò che risulta rilevante, senza aggiungere informazioni superflue. 
Inoltre, è da evidenziare anche la coerenza stante fra questi concetti e la selettività, sottolineando così come differenti terminologie possano indicare lo stesso concetto nelle varie fonti letterarie. 
