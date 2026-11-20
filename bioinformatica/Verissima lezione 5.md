# Fondamenti dell'allineamento delle sequenze
Nell'ambito della bioinformatica, l'allineamento delle sequenze rappresenta un processo cruciale per identificare le corrispondenze e le discrepanze tra sequenze biologiche. Questo processo si basa sull'impiego di algoritmi che cercano di sovrapporre le sequenze minimizzando le operazioni di sostituzione, inserimento o cancellazione dei loro simboli.
## Principio di massima parsimonia nell'allineamento
Durante la ricerca dell'allineamento ottimale, spesso si adotta il principio di massima parsimonia. Questo principio mira a minimizzare il costo complessivo dell'allineamento, considerando il peso delle singole operazioni. Notiamo come questo ha radici sia nell'informatica, che in ambito biologico, in cui molti meccanismi naturali tendono a minimizzare l'energia
## Concetti fondamentali: efficacia ed efficienza degli algoritmi
Prima di esaminare gli algoritmi specifici, è essenziale comprendere l'efficacia e l'efficienza di questi strumenti computazionali. L'efficacia rappresenta la capacità di un algoritmo nel risolvere un problema, mentre l'efficienza considera quanto spazio e tempo richiede.
### Valutazione del costo temporale degli algoritmi
La valutazione del costo temporale degli algoritmi si basa sul numero di operazioni richieste piuttosto che sulle unità di tempo, che possono variare a seconda delle capacità della macchina su cui l'algoritmo viene eseguito. Il costo dipende anche dalla dimensione dei dati su cui l'algoritmo lavora.
#### Importanza della valutazione del costo degli algoritmi
La valutazione del costo degli algoritmi è cruciale per confrontarli e comprendere la loro efficienza. Algoritmi con complessità lineare rispetto alla dimensione dell'input sono generalmente più vantaggiosi di quelli con complessità quadratica, richiedendo meno risorse all'aumentare delle dimensioni dei dati in ingresso.
### Concetti fondamentali degli algoritmi di ordinamento
Nella bioinformatica, si discute degli algoritmi di ordinamento, come Google Merge Sort e Quick Sort. Si evidenzia la funzione "Sort" e si esplorano varie tecniche di ordinamento, ognuna con un impatto sulla complessità computazionale. Si menziona l'analogia con il Selection Sort, che lavora con un numero progressivamente più piccolo di elementi.
#### Complessità degli algoritmi di ordinamento
Si esamina la complessità computazionale degli algoritmi di ordinamento, che solitamente rientrano nella categoria di algoritmi quadratici. Si introduce il Merge Sort e l'X Sort, entrambi più efficienti in quanto operano in n log n operazioni, dimostrando teoricamente che questo è il costo minimo possibile per questo tipo di ordinamento.
##### Valutazione del costo asintotico
Si delinea il concetto di costo asintotico nell'analisi degli algoritmi, che considera l'ordine di grandezza delle operazioni piuttosto che i valori esatti. Si sottolinea che la base del costo rimane quadratico, mentre variazioni minori dipendono dalla scrittura del codice e dalla capacità del programmatore.
##### Problemi intrattabili e non risolvibili
Si affrontano problemi computazionali intrattabili, i cui migliori algoritmi hanno una complessità esponenziale, richiedendo tempi di esecuzione non ragionevoli. Si espone la distinzione tra problemi intrattabili e non risolvibili, dando esempi come la ricerca del numero primo più grande.
###### Illustrazione della crescita esponenziale
Si utilizza un esempio di crescita esponenziale, come il problema dei "grani sulla scacchiera", per dimostrare la rapida escalation delle operazioni. Si illustra il calcolo di operazioni eseguite e si fa riferimento alla potenza di calcolo del processore per mettere in prospettiva la complessità di queste operazioni.
##### Problemi intrattabili e importanza del costo degli algoritmi
In certi contesti, alcuni problemi sono definiti "non attendibili" o "intrattabili," il che significa che la loro complessità computazionale li rende difficili da gestire. Ma perché questo discorso sul costo degli algoritmi è rilevante per l'allineamento di sequenze in bioinformatica? Esaminiamo come questi concetti siano fondamentali in questo contesto.
##### Allineamento di sequenze: panorama iniziale
Quando si affronta l'allineamento di sequenze biologiche, è essenziale considerare tutte le possibili configurazioni. Date due sequenze di lunghezza m ciascuna, l'allineamento potrebbe variare notevolmente. La ricerca degli allineamenti possibili coinvolge diverse disposizioni di trattini, creando un numero esponenziale di opzioni.
##### Complessità esponenziale: sfida e soluzione
La generazione di tutti gli allineamenti possibili, anche con un approccio naif, può diventare impraticabile con una complessità esponenziale. Gli studiosi di bioinformatica hanno affrontato questa sfida sviluppando algoritmi più efficienti basati sulla programmazione dinamica. Questa tecnica generale risolve problemi utilizzando risultati precedentemente calcolati, contribuendo a ottimizzare il costo computazionale.
### Programmazione dinamica: una tecnica chiave
La programmazione dinamica, una tecnica generale con ampio utilizzo, trova applicazione nell'allineamento di sequenze biologiche. In termini semplici, questa tecnica impiega risultati già noti per risolvere un problema di dimensioni specifiche. Nel contesto dell'allineamento, conoscere gli allineamenti migliori di sottostringhe più corte aiuta a determinare l'allineamento ottimale delle sequenze complete.
#### L'intuizione dietro la programmazione dinamica
L'idea fondamentale è che per trovare l'allineamento ottimale tra due sequenze di lunghezza i e j, è possibile sfruttare le informazioni sugli allineamenti migliori di sottostringhe più brevi. Questo approccio riduce la complessità computazionale e migliora l'efficienza dell'algoritmo di allineamento.
### Trovare il miglior allineamento: approccio e algoritmo di mindelmann-busch
![[Pasted image 20240206223310.png]]
Il principio guida per individuare il miglior allineamento tra due sequenze si basa sull'idea che conoscere i migliori allineamenti parziali delle sottostringhe aiuti a determinare l'allineamento ottimale. Se comprendiamo come allineare i-1 con j, i con j-1 e i-1 con j-1, possiamo facilmente trovare il miglior allineamento per la coppia i e j.
#### Strategie per il miglior allineamento
L'analisi di questi tre allineamenti parziali ci permette di stabilire il costo migliore per allineare due caratteri. Se, ad esempio, il costo minore appartiene all'allineamento tra i-1 e j, allora si conviene mantenere i primi tre allineati e confrontare il quarto carattere per decidere se deve essere un match o un mismatch.
##### Scelta basata su costo minore
La decisione di mantenere l'allineamento dei primi tre caratteri dipende dal costo più basso tra i tre possibili allineamenti parziali. Se il costo minore è associato a un particolare allineamento, la scelta tra inserire, cancellare o sostituire il carattere successivo sarà determinata dal tipo di carattere e dalla similarità con quello corrispondente nell'altra sequenza.
##### Ruolo della similarità e dell'inserimento
La valutazione della similarità tra caratteri e l'inserimento di nuovi elementi influenzano la determinazione del miglior allineamento. La similarità tra le sequenze influisce sul costo computazionale e sull'allineamento ottimale, rendendo cruciale la scelta basata sul costo minore.
##### Approccio dell'algoritmo di Mindelmann-Busch
L'algoritmo di Mindelmann-Busch per l'allineamento di sequenze si basa su una matrice che rappresenta le possibili combinazioni tra due sequenze. Si iniziano le righe e le colonne con 0, e successivamente si valuta la similarità tra caratteri adiacenti o tra carattere e trattino, aiutando a stabilire i costi minimi per l'allineamento ottimale.
##### Esempi e strategie di allineamento
L'algoritmo analizza le sequenze carattere per carattere, valutando la similarità e calcolando i costi associati ai diversi tipi di allineamento. Questo approccio mira a determinare l'allineamento migliore tra due sequenze, aiutando a comprendere come valutare le possibili opzioni di inserimento, cancellazione o sostituzione per ottenere il risultato ottimale.
#### Valutazione dell'allineamento fra sequenze
Il processo di valutazione dell'allineamento tra sequenze coinvolge la considerazione della similarità tra i caratteri, cercando di individuare l'opzione di allineamento ottimale attraverso confronti parziali. Se, ad esempio, confrontiamo due sequenze fino al terzo carattere e decidiamo se il quarto carattere deve essere allineato con una di esse, dobbiamo valutare la similarità tra di loro.
##### Scleta fra diversi allineamenti
Considerando i diversi tipi di allineamento tra le sequenze, si valutano le similarità e i possibili match o mismatch tra i caratteri successivi. La scelta tra inserimento, cancellazione o match è basata sulla similarità massima, cercando di individuare il miglior allineamento tra tre configurazioni possibili.
##### Implementazione dell'algoritmo di allineamento
L'algoritmo sfrutta una matrice per valutare i vari allineamenti possibili tra le sequenze, utilizzando i risultati dei confronti precedenti per determinare la similarità massima. Ogni cella della matrice rappresenta un confronto parziale tra due sequenze, consentendo di individuare il miglior allineamento fino a quel punto.
###### Calcolo dell'allineamento ottimale
L'approccio dell'algoritmo coinvolge il calcolo della similarità massima fra le sequenze, esaminando le possibili combinazioni di confronti fra i caratteri. Questo processo consente di determinare la similarità massima fra le varie configurazioni, aiutando a individuare l'allineamento ottimale. 
#### Procedura di traceback: ricostruzione dell'allineamento ottmiale
La procedura di traceback è essenziale per ricostruire l'allineamento ottimale tra le due sequenze, partendo dalla cella in basso a destra della matrice di allineamento. Attraverso questa analisi retrospettiva, è possibile individuare le scelte che hanno portato a ciascun valore nella matrice, consentendo la costruzione dell'allineamento migliore.
#### Analisi retrospettiva: riavvolgimento della matrice
Cominciamo l'analisi retrospettiva dalla cella in basso a destra della matrice. La sequenza di operazioni che ha portato a ciascun valore è determinante per la ricostruzione dell'allineamento ottimale. La procedura esamina la provenienza di ciascun valore, distinguendo tra contributi dalla sinistra, dall'alto e dalla diagonale.
#### Ricostruzione di valori specifici
Osservando i valori specifici nella matrice, possiamo identificare le strade seguite per raggiungere determinati punti. Ad esempio, il valore 2 in una cella può derivare da contributi sia dalla sinistra che dalla diagonale. Questa analisi retrospettiva consente di comprendere le opzioni considerate dall'algoritmo per giungere a ciascun risultato parziale.
#### Vincoli e scelte multiple
Il processo di traceback implica l'identificazione di vincoli e scelte multiple in ogni punto della matrice. Ad esempio, un valore di 1 può derivare da diverse combinazioni di contributi, come 1 più 0 o 0 più 1. Questi vincoli sono essenziali per capire le opzioni valutate durante l'esecuzione dell'algoritmo.
##### Applicazione della procedura
L'applicazione della procedura di traceback implica il percorso attraverso la matrice, individuando le scelte effettuate in ciascuna cella e ricostruendo così l'allineamento ottimale. Questo processo è fondamentale per comprendere come l'algoritmo abbia valutato e selezionato le opzioni migliori a ogni passo, portando infine a un risultato di similarità tra le sequenze.
##### Selezione delle scelte dell'algoritmo
Durante la costruzione della matrice, ogni volta che viene effettuata una scelta operativa, viene segnata per indicare la direzione da cui è stata operata. Questo registro delle scelte effettuate durante il processo di allineamento rende più agevole il successivo traceback.
##### Esecuzione del traceback: percorso dall'angolo in basso a destra, a quello in alto a sinistra
La procedura di traceback inizia sempre dall'angolo in basso a destra della matrice di similarità. Seguendo i percorsi che portano all'angolo in alto a sinistra, è possibile comprendere le scelte fatte a ogni passo per ottenere il punteggio di similarità.
##### Analisi delle strade possibili e scelte alternative
Nel processo di traceback, esaminiamo le strade alternative possibili a ogni punto critico. Ad esempio, arrivando a un punto con più percorsi, si valutano le opzioni, come andare in diagonale, verso l'alto o verso sinistra, per determinare l'allineamento ottimale.
##### Costruzione di allineamenti alternativi e scelta del migliore
Esaminando le diverse strade, si possono identificare potenziali allineamenti alternativi. La scelta del percorso migliore dipende dall'obiettivo dell'allineamento e dalla similarità tra le sequenze. Ad esempio, il percorso in diagonale corrisponde a un'uguaglianza dei caratteri, mentre gli altri percorsi implicano eliminazioni o sostituzioni.
##### Determinazione dell'allineamento migliore
La scelta del percorso determina l'allineamento finale. Ogni strada seguita implica la gestione delle caratteristiche delle sequenze, come l'eliminazione di caratteri, i match o i mismatch. Alla fine del traceback, si ottiene l'allineamento ottimale tra le sequenze originali, con le modifiche necessarie per massimizzare la similarità.
#### Ottimizzazione delle sclete nell'allineamento sequenziale
Nel processo di allineamento delle sequenze, le scelte effettuate influenzano l'ottenimento del miglior allineamento. Analizziamo i criteri e le considerazioni per la selezione delle strade migliori nell'algoritmo di allineamento di Niedermann-Wusch.
#### Valutazione degli allineamenti alternativi
Durante il traceback, emergono molteplici possibilità di allineamenti alternativi. La valutazione di questi percorsi alternativi dipende dalle scelte fatte durante l'allineamento delle sequenze. Ad esempio, confrontando i diversi percorsi ottenuti, si possono identificare possibili mismatch o lineamenti di caratteri.
##### Scegliere il miglior percorso
Selezionare il percorso ottimale tra le opzioni disponibili è cruciale. Tuttavia, valutare ogni possibile percorso risulta oneroso in termini di tempo e computazione. È essenziale trovare criteri di selezione che guidino la scelta del percorso migliore senza dover valutare tutte le opzioni disponibili.
##### Personalizzazione dei criteri di allineamento
I criteri di allineamento possono variare in base agli obiettivi del ricercatore e alla natura biologica delle sequenze. La scelta dei costi relativi a mismatch, gap e match influisce direttamente sulla costruzione dell'allineamento ottimale.
#### Definire i valori di Gap, Match e Mismatch
Dare valori diversi a gap, match e mismatch modifica la percezione della similarità tra sequenze. Ad esempio, assegnare un valore negativo al gap implica una penalizzazione crescente con l'aumentare del numero di gap inseriti.
#### Considerazione biologiche dell'allineamento sequenziale
Il valore assegnato a gap, match e mismatch può essere personalizzato in base a considerazioni biologiche specifiche. Questa personalizzazione migliora l'allineamento, adattandolo agli obiettivi e alle caratteristiche biologiche delle sequenze trattate.
##### Ottimizzazione dei costi nel processo di allineamento
La scelta del percorso migliore nell'allineamento di sequenze dipende dai costi associati a gap, match e mismatch. La valutazione accurata dei costi relativi a ogni percorso aiuta a selezionare l'allineamento ottimale tra molteplici opzioni disponibili.
#### Personalizzazione dei costi di allineamento e mismatch
Nell'allineamento di sequenze, i valori attribuiti a gap, match e mismatch influenzano la qualità e la significatività biologica dell'allineamento stesso. Vediamo come la personalizzazione di questi valori abbia un impatto sulle sequenze allineate.
##### Modifica dei valori di gap e mismatch
Nell'algoritmo di allineamento, anziché adottare valori standard di 0 e 1 per gap e mismatch, è possibile personalizzare tali valori. Questa personalizzazione offre ai ricercatori un controllo maggiore sull'allineamento.
##### Importanza del peso del mismatch
Il mismatch non ha sempre lo stesso impatto sull'allineamento. Alcune sostituzioni tra aminoacidi possono essere più penalizzanti o addirittura vantaggiose, a seconda della loro similitudine chimico-fisica. Ad esempio, alcune mutazioni possono migliorare la fitness della proteina, mentre altre possono risultare dannose.
##### Considerazioni biologiche nell'allineamento sequenziale
I valori assegnati ai mismatch vengono spesso personalizzati per riflettere la reale similitudine tra gli aminoacidi. Matrici come PAM (Point Accepted Mutation) vengono costruite considerando le sostituzioni di aminoacidi osservate in sequenze strettamente legate da un punto di vista filogenetico.
###### Costruzioni delle matrici di PAM
La matrice PAM, valutata a un passo evolutivo, considera la frequenza delle sostituzioni tra gli aminoacidi. Questa valutazione si basa sulla probabilità osservata di una sostituzione rispetto alla probabilità casuale di tale mutazione. I valori in questa matrice riflettono la frequenza osservata delle sostituzioni tra aminoacidi.
###### Utilizzo della matrice di PAM
La matrice di PAM elenca i valori dei costi di sostituzione tra diversi aminoacidi. Questi valori indicano quanto costa sostituire un aminoacido con un altro, fornendo un'indicazione dei costi di match e mismatch nell'allineamento delle sequenze proteiche.
###### Riflessi dei valori di similarità
La matrice di PAM riflette i valori di similarità tra aminoacidi, con valori positivi per i match che migliorano la similarità e valori negativi per i mismatch che la peggiorano. La simmetria della matrice dipende dalla similarità tra specifici aminoacidi, che può variare a seconda delle caratteristiche chimiche e fisiche degli stessi.
#### Costruzione delle matrici di sostituzione per allineamenti
Nella bioinformatica, la costruzione delle matrici di sostituzione è cruciale per valutare l'allineamento di sequenze e capire le relazioni evolutive tra di esse.
##### Limiti della simmetria nella matrice di sostituzione
Le matrici di sostituzione, come la PAM1, non sono necessariamente simmetriche. Questo perché le sostituzioni in un senso non sono sempre equivalenti a quelle nell'altro.
##### Evoluzione sequenziale e costruzione delle PAM successive
Le matrici PAM successive alla PAM1, come la PAM2, vengono costruite valutando le probabilità delle sostituzioni tra aminoacidi a diversi passi evolutivi.
##### Approfondimento delle matrici di sostituzione
Le PAM successive vengono costruite sommando le probabilità delle sostituzioni tra aminoacidi a vari passi evolutivi. Questo processo consente di valutare le transizioni tra differenti aminoacidi in un certo numero di passi.
##### Utilizzo delle matrici di sostituzione nell'allineamento
Nell'allineamento di sequenze proteiche, anziché adottare costanti fisse per gap e mismatch, si utilizzano le matrici di sostituzione come la PAM o la BLOSUM per valutare il costo di ogni tipo di mutazione.
##### Utilizzo delle matrici PAM e BLOSUM
Le matrici PAM e BLOSUM sono essenziali nell'algoritmo di allineamento come BLAST. La scelta di quale matrice utilizzare può influenzare significativamente i risultati dell'allineamento.
###### Variazioni nel gap considerato
Nel calcolo dei gap, si possono utilizzare costanti fisse o valori variabili, come ad esempio -10 o -15, a seconda delle specifiche esigenze dell'allineamento.
###### Ruolo delle matrici di sostituzione nella bioinformatica
Nella pratica, le matrici di sostituzione guidano l'allineamento delle sequenze e sono fondamentali per comprendere l'evoluzione e le relazioni tra diverse sequenze biologiche. La scelta della matrice adatta può impattare significativamente l'accuratezza e la rilevanza dell'allineamento ottenuto.
###### Variazioni nel costo dei gap e dei match
Nell'allineamento di sequenze, valutare il costo dell'apertura e dell'estensione dei gap può rivelarsi significativo per comprendere l'evoluzione e la conservazione delle sequenze biologiche.
###### Differenze fra costo di apertura e di estensione dei gap
Il costo dell'apertura e dell'estensione dei gap può variare: l'apertura di un gap seguita da estensioni multiple può indicare una conservazione nella sequenza, mentre un allineamento con aperture e chiusure ripetute potrebbe indicare una regione meno compatta.
###### Approccio alla definizione dei costi dei gap
La valutazione del costo dei gap può differire tra l'apertura e l'estensione. Si potrebbe assegnare un costo di apertura diverso da quello dell'estensione, consentendo una comprensione più sfumata delle modifiche nelle sequenze.
###### Costi diversificati per apertura ed estensione
Considerare un costo inferiore per le estensioni rispetto alle aperture di gap potrebbe aiutare a catturare meglio le situazioni in cui i gap frazionano la sequenza originale o quando un gap aperto rimane tale nel tempo.
###### Approcci alternativi ai costi dei gap
Esistono diverse definizioni dei costi dei gap, ad esempio, funzioni logaritmiche che possono rendere le estensioni meno costose rispetto alle aperture, adattandosi alle situazioni in cui i gap frammentano la sequenza o rimangono aperti nel tempo.
###### Utilizzo degli algoritmi di allineamento nei contesti biologici
La comprensione dei costi dei gap e dei match negli allineamenti è cruciale per interpretare l'evoluzione e le relazioni tra le sequenze biologiche. L'applicazione di tali algoritmi è fondamentale per gli studi condotti dai biologi nelle analisi di sequenze reali.