# Introduzione al problema
Un'azienda sanitaria locale (ASL) ha attivato due nuove postazioni per il prelievo di campioni di sangue in alcune zone rurali del proprio territorio di competenza. Il decisore responsabile di gestire anche questa situazione, deve pianificare come gestire il flusso dei campioni raccolti in queste postazioni. I campioni prelevati verranno inviati a tre laboratori di analisi presenti nei presidi ospedalieri della stessa ASL, situati in punti diversi del territorio. Le decisioni devono essere prese anche considerando le capacità delle postazioni e dei laboratori, così come i costi di trasporto. 
## Capacità delle postazioni
Le due postazioni di prelievo possono gestire anche un numero limitaot di campioni al mese. La prima postazione (T1) può effettuare al massimo 250 prelievi mensili, mentre la seconda (T2) può arrivare anche a 400. Questi limiti sono espressi in termini di massimo numero di prelievi, ovvero le postazioni non possono superare queste soglie. Pertanto, la capacità delle postazioni è riassunta in:
- T1: $\leq$ 250 prelievi al mese
- T2: $\leq$ 400 prelievi al mese
Questi vincoli devono essere rispettati di modo da evitare sovraccarichi che comprometterebbero il servizio
## Capacità dei laboratori
I tre laboratori di analisi presenti nel territorio hanno diverse capacità di esaminare i diversi campioni. I flussi di lavoro stabiliscono che i laboratori possano anche processare i seguenti numeri di campioni al mese
- L1: 120 campioni
- L2: 170 campioni
- L3: 130 campioni
In questo caso, non è specificato se tali quantità rappresentino un massimo o minimo. Si assume quindi che i laboratori siano in grado di esaminare esattamente questi nuemri di campioni su base mensile. 
### Associazione prelievi campioni
Per semplificare il problema, si assume che ogni prelievo di sangue sia associato ad un campione. Anche se teoricamente da un singolo prelievo si potrebbero ottenere più campioni, ai fini di questa pianificazione viene considerato anche un rapporto di uno a uno fra prelievi e campioni. 
### Costi di trasporto
Altro aspetto critico della pianificazione è il trasporto die campioni nelle postazioni ai laboratori. L'ASL deve sostenere dei costi per il trasporto, e questi costi variano in base alla postazione di partenza e al laboratorio di destinazione. Questi costi sono allora riportati in una tabella che associa ciascuna postazione (P1, P2) ai tre laboratori (L1, L2, L3). 
Ogni riga della tabella rappresenta anche una postazione, mentre ogni colonna un laboratorio. 
#### Costi unitari di trasporto
Nel contesto dell'organizzazione sanitaria, è essenziale definire i costi unitari per il trasporto di campioni dalle postazioni di prelievo ai laboratori. Questi costi rappresentano quanto l'ASL debba pagare per trasportare ogni campione da una specifica postazione ad un determinato laboratorio. Per esempio, il trasporto di un campione dalla postazione P1 al laboratorio L1 costa 2 euro, mentre lo stesso campione trasportato dalla postazione P2 al laboratorio L2 comporta un costo di 6 euro. 
Questi valori, espressi in euro per campione, sono riepigolati in una tabella con le postazioni nelle righe e i laboratori nelle colonne:
- Da **P1** a **L1**: 2 euro
- Da **P1** a **L2**: 4 euro
- Da **P1** a **L3**: 1 euro
- Da **P2** a **L1**: 3 euro
- Da **P2** a **L2**: 6 euro
- Da **P2** a **L3**: 5 euro
Questi costi devono essere considerati attentamente quando si pianifica il trasporto dei campioni, poiché influiscono direttamente sulle spese complessive della gestione sanitaria.
#### Configurazione del trasporto
Il problema riguarda la scelta della migliore configurazione per il trasporto dei campioni delle due postazioni di prelievo (P1 e P2) ai tre laboratori (L1, L2, L3) distribuiti su territorio. L'obiettivo è quello di minimizzare i costi complessivi di trasporto, trovando anche la soluzione ottimale che bilanci i flussi di campioni fra le postazioni e i laboratori. 
Supponiamo, per esempio, di trovarci nella **provincia di Cosenza**. Le due postazioni sono situate ad **Acri** e **Montalto**, mentre i laboratori si trovano presso gli ospedali di **San Giovanni in Fiore**, **Cetraro** e **Trebisacce**. Per ciascun campione prelevato in una postazione, si può scegliere di inviarlo a uno dei tre laboratori, tenendo conto dei costi di trasporto. Questa decisione deve essere presa per ottimizzare il sistema complessivo, distribuendo i campioni tra i laboratori in base a criteri economici.
#### Complessità del problema
Una complicazione che potrebbe rendere il problema più articolato riguarda anche la specificità degli esami che ogni laboratorio può eseguire o la capacità di lavorazione di ciascuno di essi. Se ci si basasse esclusivamente sui costi di trasporto, le decisioni risulterebbero semplici: si invierebbero i campioni sempre al laboratorio che offre il costo minore. Tuttavia, la realtà è più complessa, poichè i laboratori potrebbero avere specializzazioni diverse (es. esami allergologici, microbiologici, genetici, etc.) o una limitata capacità di esaminare un certo numero di campioni. Questi elementi devono essere considerati nella pianificazione per evitare così sovraccarichi o inefficienze. 
### Problema
Di fronte a questa descrizione, ci troviamo di fronte a una rappresentazione schematica piuttosto semplice di un problema di ottimizzazione del trasporto. E' importante notare acnhe che non possiamo affermare a priori che inviare tutto a L3, perchè costa meno, sia la migliore soluzione. Questo dipende infatti dalla configurazione complessiva del sistema e dalla quantità di campioni che si decide trasportare. Sebbene si presuma che, poichè i costi verso L3 sono inferiori, vi sia un flusso maggiore in quelal direzione, la vera configurazione ottimale emergerà dalla soluzione del modello. In questa fase ci limitiamo a descrivere il modello del problema. 
### Descrizione del modello
L'obiettivo è trasportare i campioni riducendo il costo totale, trovando la configurazione di trasporto ottimale. Ciò significa stabilire su quali tratte e verso quali laboratori inviare i campioni. Ad esempio, il costo di trasporto unitario viene stabilito in modo proporzionale: trasportare un campione da P1 a L1 costa 2 euro, due campioni costano 4, tre ne costano 6, etc etc. L'ipotesi alla base è che il costo sia sempre lineare, senza comportamenti anomali o non lineari. 
#### Configurazione del trasporto
Determinare il trasporto dei campioni implica stabilire quanti campioni inviare dalle postazioni P1 e P2 verso i laboratori L1, L2 e L3. L'obiettivo è quindi quello di configurare il sistema minimizzando i costi complessivi. In questo contesto, si lavora con unità discrete: non si parla infatti di frazioni di campioni, ma di numeri interi. Si deve allora decidere di lavorare con numeri interi è una delle assunzioni che adottiamo nell'analisi del problema. 
#### Condizioni e vincoli
Il problema richiede di determinare il numero di campioni da trasportare lungo le varie traiottorie, nel rispetto di determinate condizioni. Le condizioni includono quindi limiti sul numero di campioni che possono uscire dalle postazioni P1 e P2, e il numero esatto di campioni che devono arrivare ai laboratori L1, L2 ed L3. Questi vincoli sono parte essenziale della soluzione del modello e devono essere rispettati per trovare una configurazione ottimale. 
#### Struttura del modello
Abbiamo identificato tre diversi elementi chiave nella struttura del modello di ottimizzazione: 
- Decisioni
- Obiettivo
- Vincoli
Dal testo del problema dobbiamo estrarre i tre componenti essenziali per procedere con la risoluzione. 
#### Rappresentazione grafica del problema
Così come fatto per il problema P1, possiamo rappresentare graficamente la struttura del problema per facilitarne anche la comrensione. Nel caso di problemi di trasporto, una rappresentazione grafica è abbastanza comune. Questo problema rientra infatti nella classe die problemi di trasporto, tipici della logistica e della distribuzione, dove l'obiettivo è spostare beni o informazioni da un punto all'altra minimizzando i costi. Un esempio classico è quello della distribuzione di merci dai magazzini centrali, fino ai supermercati. 
#### Grafi e rappresentazione visiva
I problemi di trasporto, come molti altri problemi decisionali, possono essere rappresentati attraverso i grafi. I grafi sono costituiti da nodi ed archi e sono anche uno degli strumenti più utilizzati in matematica ed informatica per la rappresentazione di reti complesse. In questo caso, i nodi rappresentano le postazioni di partenza e arrivo (P1, P2, L1, L2, L3), mentre gli archi rappresentano i percorsi di trasporto. 
Utilizzare i grafi ci permette anche di visualizzare il problema e di analizzare anche le possibili soluzioni in maniera più efficace. 
### Costruzione del grafo
Il problema può essere rappresentato attraverso un grafo orientato e pesato. un grafo orientato significa che gli archi hanno una direzione specifica, mentre "pesato" implica che su ogni arco è associato anche un peso, in questo caso il costo di trasporto. Nel nostro esempio si hanno cinque nodi:
- Due punti di partenza (P1 e P2)
- Tre destinazioni (L1, L2 e L3)
Gli archi rappresentano i possibili percorsi di trasporto, con una freccia che indica anche la direzione di flusso, ad esempio da P1 a L1 o da P2 a L2. non è possibile però percorrere degli archi al contrario: i campioni viaggiano in una sola direzione. 
#### Costi di trasporto
Ogni arco del grafo è associato a un costo di trasporto. I costi fra i nodi sono distribuiti in questo modo:
- Da P1 a L1: 2 euro
- Da P1 a L2: 4 euro
- Da P1 a L3: 1 euro
- Da P2 a L1: 3 euro
- Da P2 a L2: 6 euro
- Da P2 a L3: 5 euro
#### Vincoli aggiuntivi
Oltre ai costi, possiamo anche aggiungere ulteriori informazioni al grafo che descrivono i vincoli del problema, come la quantità massima o esatta di campioni che possono essere trasportati. Ad esempio:
- Da P1, il numero massimo di campioni che possono essere inviati è 250
- Da P2, il numero massimo di campioni è 400. 
- A L1, devono arrivare esattamente 120 campioni, a L2 esattamente 100 e L3 esattamente 170
#### Struttura del problema
Attraverso questa rappresentazione grafica, possiamo visualizzare la struttura del problema. I nodi P1 e P2 rappresentano le fonti da cui i campioni partono, mentre L1, L2 e L3 sono i nodi di destinazione in cui devono arrivare anche quantità specifiche di campioni. Ogni nodo sorgente ha un limite massimo di campioni che può inviare, e i nodi di destinazione hanno vincoli sulla quantità esatta che devono ricevere. 
#### Definizione delle variabili
Per risolvere il problema, dobbiamo determinare il numero esatto di campioni da trasportare su ogni arco del grafo. Abbiamo quindi sei diversi archi (tre da P1 e tre da P2), e l'obiettivo è quindi minimizzare il costo totale del trasporto. Le decisioni riguardano quindi quanti campioni trasportare da P1 a L1, da P1 a L2, da P1 a L3, da P2 a L1, P2 a L2, P2 a L3. 
Per rappresentare tutte queste decisioni, possiamo utilzizare una variabile decisionale indicata con una "$X$". Usiamo due indici $i$ e $j$ dove:
- $i$ rappresenta il punto di partenza (P1 o P2)
- $j$ rappresenta la destinazione (L1, L2, o L3)
La variabile decisionale $X_{i,j}$ indica il numero di campioni trasportati da $P_i$ a $L_i$. Ad esempio:
- $X_{1,1}$ rappresenta il numero di campioni trasportati da P1 a L1
- $X_{1,2}$ rappresenta i campioni trasportati da P1 a L2 e così via
#### Matrice di trasporto
Per visualizzare meglio il problema, possiamo rappresentare queste decisioni con una matrice, dove le righe corrispondono alle postazioni di partenza (P1 e P2) e le colonne ai laboratori di destinazione (L1, L2, L3). La matrice permette di organizzare in modo chiaro il numero di campioni da trasportare tra le varie postazioni e destinazioni.
### Identificazione delle decisioni
Si inizia con l'identificazione delle decisioni che devono essere prese in base all'analisid el problema. Le decisioni riguardano anche il numero di campioni da trasportare dalle postazioni ai laboratori, e l'obiettivo è minimizzare i costi di trasporto rispettando determinate condizioni. Abbiamo allora rappresentaot il problema in maniera grafica, che ci ha permesso di visualizzare chiaramente i tragitti (gli archi del grafo) fra le postazioni e i laboratori. 
#### Variabili decisionali
Il problema si riduce quindi a determinare quante unità (campioni) devono essere trasportate anche su ciascun arco del grafo. Questa quantità sarà rappresentata da una variabile decisionale, che indicheremo con $x_{i,j}$. Qui $i$ rappresenta le postazioni (P1, P2) e $j$ i laboratori (L1, L2, L3). Questa notazione ci consente di modellare matematicamente il problema. 
#### Definizione del modello
Il grafo ci offre una visione chiara delle decisioni da prendere, ma è necessario completarlo aggiungendo anche informazioni cruciali come il costo associato ad ogni arco e la variabile decisionale $x_{ij}$, che rappresenta il numero di campioni da trasportare. Ogni variabile $x_{ij}$ deve essere maggiore o uguale a zero, essendo il numero di campioni una quantità intera e non negativa
#### Funzione obiettivo
Il nostro obiettivo è quindi minimizzare il costo totale del trasporto. La funzione obiettivo, indicata anche come $z$, sarà espressa in termini di costi unitari $c_{ij}$, che rappresentano il costo per trasportare un campione dalla postazione $i$ al laboratorio $j$. Questi costi sono già stati identificati e rappresentati nella tabella dei dati. 
La funzione obiettivo può essere anche scritta come una sommatoria, dove si sommano i prodotti fra il costo unitario $c_{ij}$ e la quantità trasportata $x_{ij}$ per ogni coppia di nodi $i$ e $j$. 
Matematicamente, il costo totale sarà espresso come $z = \sum_{i}\sum_{j}c_{ij}*x_{ij}$.
Questo significa che dobbiamo moltiplicare anche i costi per le quantità trasportate su ogni arco e sommare poi il tutto per ottenerne il costo totale. 
##### Esempio di calcolo
Per fare un esempio concreto, se il costo di trasporto da P1 a L1 è 2 euro e trasportiamo una quantità $x_{1, 1}$, il contributo al costo totale sarà $2*x_{1, 1}$. Se aggiungiamo poi i costi per gli altri tragitti otteniamo: $z = 2*x_{1, 1} + 4*x{1, 2} + 1*x_{1, 3} + 3*x_{2, 1} + 6*x_{2, 2} + 5*x_{2, 3}$. Ognuno di questi termini rappresenta il costo per trasportare un certo numero di campioni su un determinato percorso. 
#### Vincoli del modello
Oltre alla funzione obiettivo, il problema è soggetto a vincoli, che sono specificati dalle condizioni operative delle postazioni e dei laboratori. Ad esempio, da ogni postazione può uscire solo una quantità massima di campioni, mentre ogni laboratorio deve ricevere esattamente una determinata quantità di campioni. I vincoli sono espressi matematicamente e devono essere rispettati per garantire che la soluzione sia valida.
#### Introduzione del problema e vincoli
Nel contesto del problema di trasporto che stiamo affrontando, abbiamo definito anche alcuni vincoli chiave. In particolare, tutto ciò che esce dalla postazione P1 deve essere inferiore o uguale a 250 unità. Questo è rappresentato anche come la somma delle variabili $x_{1, 1}, x_{1, 2}, x_{1, 3}$, che corrispondono ai campioni trasportati da P1 verso i laboratori L1, L2 ed L3. Analogamente, la somma dei campioni trasportati da P2 verso i laboratori non deve superare le 400 unità, espressa anche come $x_{2, 1} + x_{2, 2} + x_{2, 3}$. 
#### Definizione dei flussi verso i laboratori
Per ogni laboratorio, dobbiamo determinare esattamente quanti sono i campioni che arrivano. Ad esempio, nel laboratorio L1, i campioni trasportati saranno dati anche dalla somma di $x_{1, 1}$ (i campioni che arrivano da P1) e $x_{2, 1}$ (i campioni che arrivano da P2). 
Lo stesso principio si applica anche per L2 e L3, dove i flussi di campioni sono espressi rispettivamente come $x_{1, 2} + x_{2, 2}$ per L2 e $x_{1, 3} + x_{2, 3}$ per L3.
#### Strutturazione del vettore delle variabili decisionali
Abbiamo allora definito un vettore delle variabili decisionali, che rappresenta anche i campioni trasportati fra le postazioni e i laboratori. Questa variabili saranno ordinate secondo uno schema preciso $x_{1, 1}, x_{1, 2}, x_{1, 3}, x_{2, 1}, x_{2, 2}, x_{2, 3}$. Si tratta di un vettore di dimensione 6, poichè ci sono sei variabili che rappresentano i possibili tragitti fra le postazioni e i laboratori. 
#### Vettore dei costi e matrice dei coefficienti
Una volta scelto questo ordinamento per le varaibili, dobbiamo essere anche coerenti nella definizione del vettore dei costi, indicato con $c$, che rappresenta i costi unitari per ogni tragitto. Ad esempio, il costo per trasportare un campione da P1 a L1 è $c_{1, 1}$, che abbiamo già definito come "2 euro". 
Il vettore dei termini noti, indicato come $b$, contiene i valori dei vincoli relativi alle quantità massime trasportabili dalle prestazioni e quelle esatte che devono arrivare ai laboratori. I valori sono: 250, 400, 120, 170 e 130, corrispondenti rispettivamente ai vincoli sulle postazioni e laboratori. 
La matrice $A$, che rappresenta i coefficienti dei vincoli, ha dimensione $6 × 5$ e serve a strutturare le relazioni fra le variabili decisionali e i vincoli. Per costruire correttamente la matrice, dobbiamo ordinare le variabili e i coefficienti in modo coerente, associando a ciasucn variabile alla riga corrispondente della matrice. 
#### Minimizzazione della funzione obiettivo
Il nostro obiettivo è minimizzare il costo totale del trasporto, espresso attraverso la funzione obiettivo $z$. La funzione obiettivo può anche essere scritta come:
$z = \sum_i\sum_j c_{i, j} * x_{i, j}$ dove $c_{i, j}$ rappresenta il costo unitario per trasportare il campione dalla postazione $i$ al laboratorio $j$, e $x_{i, j}$ è il numero di campioni trasportati. 
### Complessità nei problemi sociali e della sanità
Esempio di approccio limitato è al gestione delle aggressioni ai medici nei pronto soccorso: si cerca di risolvere quindi il problema con misure punitive, senza indicare a fondo sulle cause che portano anche a tali estremi. E' necessario esaminare tutte le variabili che possono influenzare questi eventi, come efficienza del sistema sanitario, le condizioni di lavoro dei medici e le liste d'attesa. Solo così si può comprendere pienamente la natura del problema e affrontarlo in modo efficace. 
Allo stesso modo, altro esempio è quello delle liste d'attesa nel sistema sanitario. Si propone di risolvere il probleam facendo anche lavorare i medici il sabato e la domenica, ma questa è solo parte della soluzione. Non si tiene conto, ad esempio, della mancanza delle risorse, della cattiva gestione o comunque di altre problematiche organizzative che influiscono sulla capacità del sistema di gestire i pazienti in modo efficace. 
### Approccio integrato alla scienza delle decisioni
![[Pasted image 20241230230517.png]]
L'idea è quella di adottare una capacità di analisi che permetta di vedere tutti i fattori coinvolti in un problema e non solo singoli aspetti. Questo approccio permane comunque fondamentale di modo da prendere decisioni efficaci in qualsiasi campo.
### Formalizzazione del processo decisionale
Si formalizza quindi quanto si è visto attraverso due esempi. Si è parlato di decisioni e processi decisionali, che si articola su tre livelli principali:
- Strategico
- Tattico
- Operativo.
Ogni livello decisionale comporta sfide ed obiettivi specifici, e il nostro scopo è ottimizzare tali processi attraverso un modello razionale sinoticco. Questo modello di ottimizzazione, utilizzato nei due esempi prima, rappresenta un approccio rigoroso e strutturato alla risoluzione dei problemi. 
### Sistemi di supporto alle decisioni
![[Pasted image 20241230230610.png]]
I modelli di ottimizzazione fanno parte di un sistema più complesso chiamato "sistemi di supporto alle decisioni". Questi sistemi prendono i dati dalla realtà, istanziando poi il modello di ottimizzazione e forniscono risultati che supportano le decisioni. La scienza delle decisioni, un campo della matematica applicata, si occupa proprio di questi modelli, e, in tempi recenti, viene associata anche all'intelligenza artificiale. Quest'ultima, infatti, può essere utilizzata per creare modelli decisionali che aiutano a prendere decisioni in contesti molto complessi. 
#### Intelligenza artificiale e supporto alle decisioni
L'intelligenza artificiale è un potente strumento per il supporto decisionale. Le macchine possono comunque elaborare dati, fornire suggerimenti e migliorare l'efficienza dei processi decisionali, ma la responsabilità finale rimane sempre all'essere umano, che possiede quindi il contesto e l'esperienza necessari a prendere decisioni informate e consapevoli. 
### Utilizzo della tecnologia nella diagnosi e pianificazione medica
La tecnologia ha rivoluzionato anche molti campi, inclusa la medicina. Quando un medico fa una diagnosi o pianifica una terapia, può utilizzare strumenti informatici per analizzare i dati, ma la decisione finale spetta sempre al medico stesso. Questo è particolarmente rilevante se consideriamo la crescente necessità di un approccio personalizzato e predittivi in medicina. 
Per garantire accuratezza e affidabilità, i medici devono trattare anche una mole sempre maggiore di dati. 
#### Analisi multivariata nei processi diagnostici
Tradizionalmente, i medici tendono a ragionare in modo univariato, cioè analizzano una variabile alla volta. Per esempio, osservano singolarmente il livello di colesterolo, trigliceridi o glicemia. Tuttavia, un approccio diagnostico più efficace richiede una visione complessiva dei dati. Per esempio, il semplice livello di colesterolo totale fornisce anche informazioni limitate; è il rapporto fra LDL (colesterolo "cattivo") e trigliceridi che rappresentano indicatore più significativo del rischio cardiovascolare. Questo approccio multivariato diventa essenziale per un'analisi più completa e precisa. 
#### Limiti umani e necessità di supporto tecnologico
L'essere umano ha limiti nella sua capacità di elaborare simultaneamente un gran numero di variabili. In media, la mente può gestire solo 8-10 parametri alla volta. E' qui che entrain gioco allora il supporto tecnologico: macchine e algoritmi possono assistere i medici nell'analisi di grandi quantità di dati in modo integrato, aiutandoa  prendere decisioni più informate
#### Scienza delle decisioni e modelli quantitativi
![[Pasted image 20241230230812.png]]
La scienza delle decisioni è una disciplina che fornisce modelli e metodi per gestire informazioni complesse e quantitativi misurabili. Questi strumenti permettono di fare scelte migliori sulla base di criteri predefiniti. Per esempio, nei problemi di trasporto, come quello visto in precedenza, l'obiettivo potrebbe essere minimizzare il costo totale, ma esistono diversi criteri con cui è possibile affrontare un problema, portando a soluzioni diverse.
#### Esempio di ottimizzazione in contesto medico
Nel contesto della gestione sanitaria, esempio pratico potrebbe riguardare le decisioni prese dalle centrali operative del 118. Quando un'ambulanza deve raggiungere un paziente, è necessario anche decidere il percorso più rapido e sicuro, tenendo così conto delle condizioni del traffico e del tempo di intervento. in questo caso, la scienza delle decisioni, supportata da algoritmi e modelli, permette di scegliere la traiettori ottimale per ridurre i tempi di risposta. 
#### Definizione di sistema e configurazioni
Un sistema può essere visto come qualsiasi contesto in cui operiamo o che dobbiamo analizzare. Può assumere diverse configurazioni a seconda delle condizioni e dei parametri in gioco. Nel caso del trasporot id campioni fra laboratori, il sistema era costituito dalle postazioni di prelievo e dai laboratori di analisi. Ogni configurazione del sistema è influenzata da variabili controllabili (come le alternative di trasporto) e da eventi non controllabili, chiemati scenari, che definiscono le condizioni al contorno. 
#### Scenari ed impatti
![[Pasted image 20241230231123.png]]
Gli scenari rappresentano condizioni che il decisore non può modificare ma che influenzano il sistema, come il numero di laboratori nel problema precedente. Se il numero di laboratori fosse stato diverso, l'intero sistema sarebbe cambiato. Ogni configurazione del sistema produce un impatto, e possiamo stabilire delle preferenze fra i vari impatti per decidere quale configurazione sia la più efficace o desiderabile. 
#### Configurazioni e scenari di problema decisionale
Per collegare quanto detto col problema decisionale, dobbiamo identificare comunque delle configurazioni come le possibili alternative. In questo caso, le alternative corrispondono alle quantità di campioni trasportate sulle sei diverse traiettorie disponibili. Lo scenario è poi fissato e definito dalle due postazioni e dai tre laboratori, che rappresentano anche le condizioni di contesto. Queste alternative generano anche impatti diversi sul funzionamento del sistema, e l'obiettivo è preferire l'alternativa che comporta l'impatto migliroe, ovvero il miglior consto possibile. 
#### Definizione di preferenze e criterio di scelta
![[Pasted image 20241230231231.png]]
Le preferenze vengono definite in base al criterio di scelta. Nell'esempio, il criterio scelto è minimizzare il costo totale del trasporto. Questo ci prota a scegliere l'alternativa che soddisfa al meglio tale criterio. Il decisore, quindi, deve selezionare fra le alternative ammissibili quella che genera l'impatto preferito, ovvero la soluzione ottimale per ridurre anche i costi. 
#### Scelta di alternative ammissibili
Un problema decisionale consiste anche nella scelta di un'alternativa fra le tante disponibili. Tuttavia, queste alternative devono essere ammisisibili, il che significa che devono rispettare tutti quanti i vincoli imposti dal sistema. I vincoli definiscono lo "spazio di ricerca", ovvero l'insieme di tutte le soluzioni psosibili all'interno delle quali si può trovare l'alternativa ottimale.
Nel nostro esempio, si sceglie la quantità di campioni da trasportare in mood tale da rispettare i limiti imposti dalle postazioni e dai lboratori, minimizzando il costo totale. 
#### Ruolo del decisore
Il decisore è colui che ha il controllo e la responsabilità di prendere una decisione. Sebbene un modello di ottimizzazione possa fornire diverse soluzioni, spetta al decisore scegliere quella più conveniente in base a criteri specifici. Ad esempio, nel settore finanziario, il decisore deve configurare un portafoglio di investimenti per massimizzare il rendimento e minimizzare i costi. Lo stesso approccio si applica a molti altri contesti, inclusa la pianificazione delle attività mediche.
#### Modelli decisionali ottimiazione
Il modello decisionale non si limita all'ottimizzazione di un singolo aspetto del problema, ma abbraccia l'intero processo decisionale. Questo modello può essere visto come un artefatto concettuale e analitico che individua gli elementi chiave del processo. Tra questi elementi vi sono il decisore, le sue capacità cognitive, la sua conoscenza del dominio di riferimento e i metodi utilizzati per trovare soluzioni.
#### Processo decisionale
Il processo decisionale comprende tutte le attività che vanno dalla formulazione del problema fino all'applicazione della soluzione nel contesto reale. Tuttavia, non sempre  la soluzione trovata si traduce automaticametne in un impatto positivo. Il successo di una soluzione dipende dalla sua applicabilità al contesto reale, e può essere necessario adattare ulteriormente la soluzione delle specifiche condizioni osprative. 
### Due aspetta fondamentali: dati completi e relazioni causa-effetto
![[Pasted image 20241230231523.png]]
Per descrivere adeguatamente la struttura matematica di un problema decisionale, sono necessari due aspetti fondamentali:
1. **Completezza dei dati**: dobbiamo disporre di tutte le informazioni rilevanti per caratterizzare il problema.
2. **Relazioni causa-effetto**: è importante comprendere come le variabili del problema siano collegate tra loro e quali relazioni di causa-effetto esistano.
Questi aspetti erano presenti nei due esempi precedenti e sono essenziali per una corretta modellazione del problema e per ottenere soluzioni efficaci.
#### Relazioni lineari e completezza dei dati
Nel contesto dei problemi precedenti, abbiamo assunto anche che la relazione fra costo totale e quantità trasportata fosse lineare e proporzionale. Questo significa che se trasportiamo una singola unità o 10 unità, il costo aumenta in modo proporzionale, semplicemente moltiplicando il numero di unità per il costo unitario. Inoltre, nel nostro esempio, avevamo a disposizione tutti i dati necessari per risolvere il problema in modo efficace. 
#### Esempio di navigazione e informazioni complete
![[Pasted image 20241230232152.png]]
Un esempio pratico di problema decisionale è la scelta del tragitto più breve, come fa un navigatore. Il navigatore ha accesso a una mappa completa di tutte le possibili strade, e può quindi confrontare ogni tragitto (dal primo al centesimo) per scegliere quello con distanza minore. Se non avesse queste informazioni complete, non sarebbe in grado di trovare la soluzione ottimale. Lo stesso vale per le decisioni industriali: per esempio, un'azienda automobilistica deve sapere quanti veicoli produrre anche in base alla domanda prevista e ai costi di produzione e stoccaggio. Se questi dati non fossero noti, sarebbe impossibile pianificare in modo efficiente. 
#### Scenari e stato di natura
![[Pasted image 20241230232206.png]]
Abbiamo parlato poi di scenari e stato di natura, che descrivono le condizioni del sistema che il decisore non può modificare. Ad essempio, nel problema precedente, il numero di postazioni e laboratori era fissato e rappresentava anche lo scenario di riferimento. In alcuni casi, questi scenari possono essere noti, mentre in altri potrebbero esserci anche incertezze. Se volessimo costruire un modello di ottimizzazione, dobbiamo anche essere in grado di considerare tutti i possibili scenari che potrebbero anche influire sul problema. 
#### Impatti e risultati
![[Pasted image 20241230232215.png]]
Ogni decisione presa in base a uno scenario comporta anche un impatto finale sul sistema. Questo impatto è il risultato dell'interazione fra decisione presa e le condizioni dello scenario. Nella pratica, per prendere una decisione ottimale dobbiamo considerare tutti gli scenari psosibili e le conseguenze associate a ciascuno. Anche se in alcuni problemi semplici, come quelli visti prima, c'era un solo criterio da seguire (ad esempio, minimizzare i costi), in problemi più complessi potrebbero esserci molteplici impatti da considerare
![[Pasted image 20241230232235.png]]
![[Pasted image 20241230232400.png]]
#### Modellazione per prendere decisioni razionali
Si utilziza quindi un approccio basato su modelli perchè ci permette di rappresentare in modo razionale e oggettivo di problemi, basandosi su dati ed analisi. Questo approccio ci consente anche di prendere decisioni informate e tempestive, soprattutto nei casi in cui si utilizzano software avanzati e sistemi di calcolo per affrontare problemi complessi in tempi ridotti. 
##### Vantaggi della modellazione
![[Pasted image 20241230232410.png]]
La modellazione non solo ci aiuta a trovare soluzioni oggettive basate su evidenze, ma ci permette anche di gestire la complessità del problema in modo strutturato. Utilizzando quindi modelli e software possiamo anche esplorare diverse alternative per poi arrivare a una decisione più efficiente e consapevole. Questo è particolarmente utile quando dobbiamo prendere decisioni rapide in contesti complessi, come quelli visti prima. 
#### Rappresentazione della realtà ed approssimazioni
![[Pasted image 20241230232436.png]]
I modelli che si creano sono rappresentaizoni sintetiche di una realtà complessa e mettono in luce solo alcuni aspetti estratti da quella realtà. Ad esempio, nel problema precednete, avremmo potuto considerare molteplici fattori, come il tipo di campioni, il tipo di prelievi o le capacità tecnologiche dei laboratori. Tuttavia, abbiamo scelto di concentrarci su un singolo aspetto specifico. Questa scelta comporta anche una descrizione ridotta della realtà, basata sulle esigenze immediate di analisi e risoluzione del problema. 
#### Assunzioni e approssimazione nei modelli
![[Pasted image 20241230232453.png]]
Ogni volta che costruiamo un modello, facciamo delle assunzioni e operiamo delle approssimazioni. Nel caso precedente, abbiamo assunto che i costi fossero proporzionali al numero di campioni trasportati, ma questa è un'approssimazione. 
In molti altri contesti, i costi non sono necessariamente proporzionali alle quantità trasportate o lavorate. Ciò significa che i modelli che si realizzano non riflettono mai in modo perfettamente fedele la realtà, ma rappresentano una semplificazione utile per affrontare il problema. 
#### Classificazione e strutturazione delle decisioni
![[Pasted image 20241230232511.png]]
Vedremo che le decisioni possono essere classificate in "strutturate" e "nono strutturate". Le decisioni strutturate sono quelle che seguono un processo ben definito, con regole chiare e prevedibili, mentre le decisioni non strutturate richiedono maggiore flessibilità ed adattamento. Man mano si costruirà anche una classificazione generale del processo decisionale e si schematizzerà in modo rigoroso l'altro processo. 
