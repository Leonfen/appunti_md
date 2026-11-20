# Formulazione degli obiettivi
![[Pasted image 20250129124821.png]]
In questa fase ci concentreremo sulla definizione degli obiettivi, articolandoli in tre macro-obiettivi principali, i quali verranno ulteriormente suddivisi in cinque specifiche dettagliate. Nell'ambito di questo processo, prenderemo in considerazione sia le caratteristiche del contesto di riferimento sia le peculiarità del problema specifico che stiamo affrontando. In modo particolare, i criteri generali che guideranno la nostra analisi saranno quelli di **efficacia** ed **efficienza**.
## Criterio di efficacia
L’efficacia riguarda principalmente il mantenimento di una qualità adeguata del servizio offerto al paziente. Consideriamo come presupposto che le capacità e le competenze professionali dei team siano adeguate e che gli interventi chirurgici programmati siano appropriati per ogni specifica situazione clinica. Questo aspetto, quindi, non è oggetto di valutazione. Invece, il focus sulla qualità del servizio si concentra su due aspetti fondamentali:
1. **Rispetto delle scadenze programmate**: Essendo interventi pianificabili, è essenziale che siano effettuati entro le date prefissate.
2. **Riduzione dei tempi di attesa**: È cruciale evitare che i pazienti debbano aspettare un periodo eccessivo per l’intervento.
In concreto, questi obiettivi si traducono nel criterio di massimizzare il numero di pazienti trattati, ossia di aumentare il numero di interventi chirurgici eseguiti. Questo criterio deve essere adattato in base alla priorità clinica assegnata ai pazienti nella visita iniziale (baseline) e tenendo conto del tempo massimo di attesa, determinando così la qualità del servizio offerto. Tale qualità sarà quindi misurata dalla **massimizzazione degli interventi effettuati** nell'orizzonte temporale pianificato.
## Criterio di efficienza
Il criterio di efficienza, invece, si riferisce all’ottimizzazione delle risorse disponibili, in particolare al **tempo di utilizzo delle sale operatorie**. A parte le specialità chirurgiche e i team coinvolti, la risorsa chiave è rappresentata proprio dal tempo a disposizione per l’uso delle sale operatorie. L'efficienza viene garantita attraverso l’ottimizzazione dell'allocazione temporale delle sale, cercando di riempire i blocchi temporali disponibili nel modo più efficiente possibile.
Poiché uno degli obiettivi principali è massimizzare il numero di interventi, anche questo si traduce indirettamente in un maggiore utilizzo delle sale operatorie, in modo da sfruttare al massimo i blocchi temporali. Alcuni di questi blocchi consentono l'uso di **overtime**, ovvero del tempo straordinario che consente al team di estendere la durata del blocco temporale assegnato.
Tuttavia, l'overtime rappresenta un costo aggiuntivo per la struttura sanitaria, e pertanto è necessario gestirlo con attenzione. Per mitigare l’utilizzo del tempo straordinario, questo verrà associato a un costo o a un peso, che verrà incluso nel modello di ottimizzazione dell'efficienza.
### Obiettivi specifici e funzioni obiettivo
I criteri di efficacia ed efficienza si concretizzeranno in **cinque funzioni obiettivo**:
- Tre funzioni dedicate all'efficacia.
- Due funzioni relative all’efficienza.
Il tema della priorità clinica e del tempo massimo di attesa nella lista è stato gestito tramite regole operative di schedulazione, basate su **meccanismi di priorità**. Questi meccanismi assegnano un **peso** specifico alla variabile decisionale che determina la schedulazione degli interventi. Tale peso può assumere valori in base alla priorità clinica, oppure essere aumentato in funzione di altri fattori, come il tempo massimo di permanenza in lista d’attesa.
### Regole di schedulazione e priorità
![[Pasted image 20250129124839.png]]
Per spiegare il funzionamento di queste regole di schedulazione, possiamo fare riferimento a una rappresentazione grafica. Supponiamo di avere una linea temporale sull'asse orizzontale, che si estende da sinistra a destra.
A partire da questo riferimento temporale, vengono stabiliti i limiti entro cui ciascun paziente dovrebbe essere chiamato per l’intervento. Il **peso** associato a ogni intervento dipende dalla combinazione tra la priorità clinica e il tempo massimo consentito per l’attesa.
#### Definizione del piano temporale di pianificazione
La pianificazione viene effettuata a partire dalla **data corrente**, la quale funge da punto di riferimento per l'**inizio dell'orizzonte temporale** di pianificazione. Questo orizzonte copre un numero definito di giorni, come precedentemente stabilito. Di conseguenza, l'intervallo di tempo che parte dalla data corrente rappresenta il periodo all'interno del quale devono essere programmati gli interventi, ed è su questa finestra temporale che la pianificazione si basa.
### Attesa dei pazienti e tempo di permanenza in lista
Al momento della pianificazione, disponiamo di una lista d'attesa contenente i pazienti che necessitano di intervento. Consideriamo un paziente che sia entrato in lista d'attesa in una specifica data, a seguito della visita iniziale. **Il tempo trascorso** tra la data di ingresso in lista e la data corrente viene indicato come **tempo di attesa**, o "elapse time". Supponiamo che per questo paziente sia stato stabilito un **tempo massimo di attesa** $MT$, limite che indica entro quanto dovrebbe avvenire l'intervento
In particolare, se questo tempo massimo di attesa cade entro l'orizzonte temporale di pianificazione, ciò implica che sarebbe auspicabile programmare l'intervento del paziente entro la data corrente per evitare ulteriori ritardi. Qualora l'intervento non venisse schedulato entro questa data, si genererebbe un ritardo, espresso come ulteriori giorni di attesa che si accumulano fino al limite massimo di tempo di attesa.
#### Creazione di una sottolista di priorità
I pazienti che si trovano in questa situazione, ovvero che dovrebbero essere trattati entro l’orizzonte temporale di pianificazione per rispettare il loro tempo massimo di attesa, vengono inseriti in una **sottolista di attesa** chiamata “L''”. Questa sottolista è un sottoinsieme della lista d'attesa complessiva e comprende esclusivamente i pazienti che necessitano di un intervento prioritario. Le informazioni riguardanti questi pazienti e il loro stato di attesa sono note e disponibili, facilitando così una gestione accurata della pianificazione.
#### Calcolo del peso e priorità clinica
Per i pazienti inclusi nella sottolista L', viene assegnato un **peso** specifico, ottenuto moltiplicando la priorità clinica per il numero di giorni di ritardo accumulati (rappresentato da un segmento rosso). Questa moltiplicazione consente di dare maggiore enfasi alla priorità clinica per quei pazienti che stanno attendendo più del previsto. Successivamente, questa configurazione di pesi verrà integrata in una **funzione obiettivo** che ha l’obiettivo di massimizzare il numero di pazienti trattati all’interno di L', considerando il peso aggiuntivo calcolato.
### Approccio empirico per la schedulazione
L'approccio descritto è di natura empirica e mira a favorire la programmazione tempestiva dei pazienti con alta priorità clinica. Tale metodo consente di mettere in evidenza l’urgenza di questi pazienti, ottimizzando l’uso delle risorse disponibili.
### Esempi di scenari di pianificazione
![[Pasted image 20250129125917.png]]
Per comprendere meglio il processo, consideriamo due possibili scenari. Supponiamo di avere un asse temporale che rappresenta il mese in corso, e che le date chiave siano il giorno 3, il giorno 10 e il giorno 25:
1. **Data Corrente**: Giorno 10 (data in cui si effettua la pianificazione).
2. **Orizzonte Temporale di Pianificazione**: 15 giorni, il che significa che il periodo di pianificazione si conclude il giorno 25.
3. **Esempio di un Paziente**: Un paziente è stato inserito in lista d’attesa il giorno 3. Al momento della data corrente (giorno 10), risulta in lista da 7 giorni.
In questo scenario, il paziente ha accumulato sette giorni di attesa, e in base all’orizzonte di pianificazione disponibile, dovrebbe essere programmato per un intervento prima del giorno 25
#### Parametro di massima permanenza e trattamento dei pazienti in lista d'attesa
Immaginiamo un paziente con una **massima durata di permanenza in lista** di 10 giorni. Al momento della data di pianificazione corrente, questo paziente non ha ancora superato il suo tempo massimo di attesa, e dunque, può essere trattato con una certa **precocità**. In altri termini, anche se non venisse schedulato immediatamente, il paziente ha ancora alcuni giorni residui, sebbene limitati, entro i quali può rimanere in lista senza risultare in ritardo. Una volta superato questo limite, invece, il paziente entrerebbe in stato di ritardo e sarebbe quindi prioritario il suo trattamento.
##### Estremo caso di ritardo
![[Pasted image 20250129130053.png]]
Consideriamo ora un caso estremo. Se un paziente è in lista da 7 giorni e la data corrente coincide con il termine del suo tempo massimo di attesa, allora la mancata schedulazione entro la data corrente (ad esempio, giorno 10) comporterebbe automaticamente un ritardo. Questo paziente, quindi, verrebbe inserito in una **lista prioritaria** chiamata “L'”, che raccoglie i pazienti per i quali è scaduta o sta per scadere la durata massima di permanenza in lista.
##### Calcolo del peso e assegnazione delle priorità
![[Pasted image 20250129130558.png]]
Ogni paziente nella lista L' è associato a un **peso** calcolato come prodotto tra la priorità clinica e i giorni di ritardo accumulati (visualizzati come barra rossa). Se il paziente ha ancora giorni rimanenti (segmento verde), il peso si riduce alla sola priorità clinica. Invece, se il paziente è in ritardo (segmento rosso), il peso viene calcolato moltiplicando la priorità clinica per i giorni di ritardo. Questo approccio consente di enfatizzare ulteriormente la priorità clinica per i pazienti in stato di ritardo, guidando la pianificazione verso un trattamento tempestivo di questi pazienti.
Indichiamo tale peso con la notazione $\omega_p$, il quale assume due valori distinti a seconda che il paziente sia in stato di ritardo o meno. Questo metodo empirico privilegia, dunque, quei pazienti che sono prossimi alla scadenza del loro tempo massimo di attesa in lista, riflettendo una gestione più mirata dell'efficacia nella schedulazione.
### Funzione obiettivo per massimizzare l'efficacia
![[Pasted image 20250129134854.png]]
Le funzioni obiettivo sono tre e mirano a **massimizzare l’efficacia complessiva**, cioè il numero di pazienti trattati. Ognuna di queste funzioni è strutturata in modo da massimizzare il numero di interventi eseguiti, con la variabile decisionale $Y$ che gioca un ruolo centrale. La variabile $Y$ rappresenta la decisione binaria (1 o 0) di eseguire omeno un intervento specifico e si basa sulle seguenti componenti: 
- **Specialità chirurgica** $S$: il tipo di specializzazione dell'intervento
- **Tempo chirurgico** $T$: squadra designata per eseguire l'intervento
- **Blocco temporale** $B$: l'allocazione del tempo per la sala operatoria. 

#### Funzione obiettivo 1: massimizzazione del numero complessivo di interventi
La prima funzione obiettivo mira a massimizzare il numero totale di interventi chirurgici pianificati. Questa funzione somma le decisioni binarie $Y_{S,T,B}$ per ogni specialità chirurgica $S$, team $T$, e blocco temporale $B$: $$\max\sum_S\sum_T\sum_BY_{S,T,B}$$Dove: 
- $Y_{S,T,B} = 1$ se l'intervento è pianificato per il team $T$ nella specialità $S$ durante il blocco temporale $B$, 0 altrimenti
#### Funzione obiettivo 2: massimizzazione degli interventi ponderati dalla priorità clinica
Questa funzione obiettivo massimizza il numero di interventi pesati dalla priorità clinica del paziente, dando maggiore importanza agli interventi con priorità clinica più elevata: $$\max\sum_S\sum_T\sum_B\text{Priorità clinica } \cdot Y_{S,T,B}$$Dove: 
- **priorità clinica** rappresenta il coefficiente di peso assegnato a ciascun paziente in base alla sua urgenza clinica.
#### Funzione obiettivo 3: massimizzazione degli interventi per i pazienti nella lista $L'$ (in scadenza)
La terza funzione obiettivo si applica solo al sottoinsieme dei pazienti nella lista $L'$, ossia quelli vicini alla scadenza del loro tempo massimo di permanenza. Qui, la variabile $Y_{S,T,B}$ è pesata col parametro $\omega$ (o $\omega_p$), calcolato empiricamente per enfatizzare la priorità: $$\max\sum_S\sum_T\sum_{B \in L'} \omega \cdot Y_{S,T,B}$$Dove: 
- $\omega$ è il peso che considera la priorità clinica e i giorni di ritardo per i pazienti prossima alla scadenza
#### Funzione obiettivo 4: massimizzazione dell'efficienza dei blocchi temporali
Questa funzione minimizza lo spazio temporale non utilizzato all'interno dei blocchi temporali, ovvero minimizza la differenza tra la capacità totale dei blocchi e il tempo effettivamente utilizzato per gli interventi:$$\min\bigg(\sum_B(\text{durata blocchi + overtime})-\sum_i \text{durata media intervento}_i\cdot Y_i\bigg)$$Dove: 
- **durata blocchi** è la durata complessiva dei blocchi temporali assegnati,
- **overtime** rappresenta eventuali tempi straordinari assegnati ai blocchi,
- **durata media intervento** indica il tempo medio di ogni intervento schedulato $i$
##### Funzione obiettivo 5: minimizzazione dell'utilizzo dell'overtime
La quinta funzione obiettivo gestisce l’uso dell’overtime minimizzando un parametro di costo associato. L’utilizzo dell’overtime è controllato dalla variabile binaria $O$, che assume valore 1 se si utilizza il tempo straordinario e 0 altrimenti. Il costo dell'overtime è rappresentato dal coefficiente $c_{overtime}$: $$\min c_{overtime} \cdot O$$Dove: 
- $c_{overtime}$ è il costo dell'overtime per il blocco temporale
- $O$ è la variabile binaria per l’utilizzo dell’overtime (1 = utilizzato, 0 = non utilizzato).
Queste cinque funzioni permettono una pianificazione bilanciata, orientata sia a massimizzare il numero di interventi che a ottimizzare l'uso delle risorse disponibili, minimizzando al contempo il ricorso all'overtime.
### Struttura del modello di ottimizzazione e funzioni obiettivo
![[Pasted image 20250129135542.png]]
L'intero modello di ottimizzazione qui presentato si basa su una struttura unica che include **cinque funzioni obiettivo**. Queste funzioni sono raccolte in un **vettore di funzioni obiettivo**, il che significa che l'ottimizzazione riguarda più criteri contemporaneamente, ognuno con una finalità specifica. Nella fase sperimentale, i costi dell'overtime sono stati uniformati, attribuendo a tutti i blocchi un **coefficiente di costo pari a 1** per evitare favoritismi tra i diversi blocchi temporali.
Le cinque funzioni obiettivo rappresentano una sintesi degli obiettivi principali del modello e sono suddivise in:
- **Tre funzioni di massimizzazione**: orientate all’aumento dell’efficacia e della qualità del servizio.
- **Due funzioni di minimizzazione**: focalizzate sull'efficienza e sul contenimento dell'overtime.
#### Regione ammissibile e soluzioni ottimali
Le soluzioni ottimali del modello sono determinate all'interno della **regione ammissibile**, cioè l'insieme delle soluzioni che rispettano tutti i vincoli del problema. All'interno di questa regione, il modello seleziona i valori delle variabili decisionali che massimizzano o minimizzano le cinque funzioni obiettivo nel miglior modo possibile. Tuttavia, dato che queste funzioni possono essere in conflitto tra loro, la soluzione ottimale non è unica.
#### Frontiera di pareto: equilibrio fra le funzioni obiettivo
![[Pasted image 20250129135625.png]]
In un modello multi-obiettivo come questo, il concetto di **frontiera di Pareto** è centrale. La frontiera di Pareto rappresenta un insieme di **soluzioni di compromesso**, in cui migliorare una funzione obiettivo implica inevitabilmente peggiorarne un'altra. In altre parole, una soluzione si trova sulla frontiera di Pareto se, modificandola, si migliorerebbe una funzione obiettivo solo al costo di peggiorarne un'altra.
Questo equilibrio è essenziale per garantire che ogni funzione raggiunga un valore ottimale relativo, massimizzando o minimizzando i risultati in modo bilanciato. Se si considera una funzione di massimizzazione, "migliorarla" significa aumentare il suo valore, mentre "peggiorarla" comporta una riduzione del valore. Viceversa, per una funzione di minimizzazione, migliorare significa ridurre il valore e peggiorare significa aumentarlo.
### Approccio euristico per la risoluzione
Per individuare le soluzioni migliori in un modello con più funzioni obiettivo, si può ricorrere a vari metodi risolutivi. In questo contesto, è stato adottato un **approccio euristico**, ossia un metodo di risoluzione che, pur non garantendo sempre una soluzione ottima, produce spesso risultati validi e accettabili in tempi ragionevoli.
#### Algoritmi genetici: principio di selezione naturale
![[Pasted image 20250129140932.png]]
Uno degli approcci euristici applicati in questo modello è quello basato sugli **algoritmi genetici**. Gli algoritmi genetici si ispirano ai meccanismi della **selezione naturale** e della **riproduzione sessuale**. Essi simulano i processi biologici, utilizzando operatori come selezione, incrocio e mutazione per esplorare le possibili soluzioni e migliorare iterativamente la qualità delle soluzioni, fino a ottenere un compromesso ottimale tra le diverse funzioni obiettivo.
Questi algoritmi sono particolarmente efficaci in contesti complessi, dove è necessario trovare soluzioni di compromesso tra molteplici obiettivi, come avviene nel modello di ottimizzazione multi-obiettivo descritto.
##### Modello di ottimizzazione e algoritmi genetici: esplorazione della regione ammissibile
Quando si affronta un problema di ottimizzazione, l’obiettivo è trovare i valori delle variabili decisionali che soddisfano i **vincoli** del modello e che ottimizzano la **funzione obiettivo**. Questa ricerca avviene all'interno di una regione chiamata **regione ammissibile**, che contiene tutte le possibili soluzioni ammissibili. In pratica, si tratta di un insieme di "punti" (o "individui") che rappresentano i diversi valori delle variabili decisionali che rispettano i vincoli imposti dal problema.
Ogni punto all'interno della regione ammissibile è caratterizzato da un insieme di valori, corrispondenti a diverse combinazioni delle variabili decisionali. Possiamo immaginare ciascun punto come un **individuo** con un proprio **genoma** — i valori delle variabili decisionali.
##### Ricerca esaustiva e funzione obiettivo
![[Pasted image 20250129141158.png]]
Nella risoluzione classica, un algoritmo esplora tutti i punti della regione ammissibile, calcolando la funzione obiettivo in ciascuno di essi per trovare il valore ottimale, massimo o minimo a seconda dei casi. Questo approccio permette di determinare il punto in cui la funzione obiettivo assume il valore migliore, confrontando ciascuna possibile soluzione.
Per esempio:
- Un punto con coordinate $(0,0)$ rappresenta una particolare combinazione delle variabili decisionali
- Un altro punto, come $(1,0)$, rappresenta un'altra configurazione possibile. 
Questa ricerca esaustiva implica calcolare la funzione obiettivo per ogni possibile combinazione, individuando così la soluzione migliore.
##### Algoritmi genetici: simulazione dell'evoluzione di popolazione
Gli **algoritmi genetici** offrono un approccio alternativo ed efficace per esplorare lo spazio delle soluzioni, soprattutto nei modelli complessi con variabili binarie (0 e 1). Questo approccio simula i processi di **evoluzione naturale**, partendo da una popolazione iniziale di individui e applicando iterativamente meccanismi come la **selezione**, l'**incrocio** (crossover), e la **mutazione**.
###### Inizializzazione ed evoluzione della popolazione
1. **Inizializzazione della Popolazione**: La popolazione iniziale $P$ è costituita da $n$ stringhe di bit (0 e 1), dove ciascuna stringa rappresenta un individuo con una combinazione unica di variabili decisionali. Nel nostro modello, queste variabili sono binarie, quindi ciascun individuo può essere rappresentato da una sequenza di 0 e 1.
2. **Generazioni Successive**: Gli individui della popolazione iniziale vengono combinati per creare nuove generazioni. Attraverso meccanismi di selezione e incrocio, la popolazione evolve, generando progressivamente individui che possiedono configurazioni migliori rispetto alla funzione obiettivo. Ogni generazione produce individui più “adatti” in termini di valori della funzione obiettivo, che rispondono meglio ai criteri imposti dal problema.
###### Esempio di evoluzione della popolazione
Supponiamo di avere una popolazione iniziale composta da individui con stringhe di bit come segue: 
- Individuo 1: 0110
- Individuo 2: 1101
- Individuo 3: 0011
Questi individui rappresentano possibili soluzioni con specifiche combinazioni di variabili decisionali. Attraverso la **selezione** e l'**incrocio** tra queste stringhe, si ottengono nuove stringhe che rappresentano altre configurazioni di soluzioni. Il processo continua fino a generare una popolazione che massimizza o minimizza la funzione obiettivo in modo ottimale.
###### Adattamento ed ottimizzazione
Questo approccio euristico migliora gradualmente la configurazione della popolazione, avvicinandosi a una soluzione ottimale senza esplorare esaustivamente tutte le combinazioni. Ogni iterazione cerca di produrre individui con caratteristiche migliori, ossia soluzioni che rispondono in maniera più efficiente ai vincoli e agli obiettivi definiti dal modello.
#### Funzione di fitness ed evoluzione della popolazione negli algoritmi genetici
![[Pasted image 20250129142158.png]]
Negli algoritmi genetici, per valutare la qualità di ciascun individuo si utilizza una **funzione di fitness**. Questa funzione, specificamente progettata per il modello in questione, fornisce un criterio che misura l'efficacia di ogni soluzione (individuo) rispetto agli obiettivi definiti dal problema. Un individuo viene quindi considerato migliore o peggiore in base al valore della funzione di fitness: maggiore è il valore di fitness, migliore è l'adattamento dell'individuo al problema.
##### Paesaggio di idoneità (fitness landscape)
![[Pasted image 20250129142340.png]]
La funzione di fitness crea una "mappa" della qualità di ogni punto nella regione ammissibile, chiamata **fitness landscape** (o **paesaggio di idoneità**). Questo paesaggio mostra la distribuzione dei valori di fitness per ogni possibile combinazione di variabili decisionali, rendendo visibili i punti di alta idoneità (buona adattabilità) e quelli meno favorevoli.
Ad esempio, supponiamo di avere quattro individui caratterizzati dalle seguenti combinazioni di variabili: 
- 00
- 01
- 10
- 11
Calcolando la funzione di fitness per ciascun individuo, otteniamo una rappresentazione della loro qualità complessiva rispetto al problema. Questo processo ci permette di determinare quali individui sono "più adatti" e quindi idonei a essere selezionati per generare la prossima generazione.
##### Creazione della nuova generazione: selezione, crossover e mutazione
Dopo aver calcolato la fitness per ogni individuo, si passa alla **creazione di una popolazione figlia** applicando alcuni operatori genetici ispirati alla selezione naturale e alla genetica.
###### Operatori genetici
![[Pasted image 20250129143310.png]]
- **Selezione**: Questo operatore si basa sui valori di fitness. Gli individui con un valore di fitness più alto sono considerati più "forti" e quindi hanno maggiori probabilità di essere selezionati per la riproduzione. Gli individui con fitness bassa, invece, vengono generalmente esclusi o "fatti estinguere". In pratica, si imposta una soglia di fitness, e solo gli individui che la superano vengono selezionati.
  ![[Pasted image 20250129143457.png]]![[Pasted image 20250129143635.png]]
- **Crossover (Incrocio)**: Dopo la selezione, i migliori individui vengono accoppiati nel **mating pool** (pool di accoppiamento) per generare nuove combinazioni. Durante il crossover, si seleziona un punto di taglio nel "genoma" (stringa di bit) di due genitori. Successivamente, i segmenti di genoma dei due genitori vengono scambiati, producendo una nuova coppia di discendenti che combina le caratteristiche di entrambi. Ad esempio, se i genitori sono:
    - Genitore A: 11001
    - Genitore B: 00111
    E il punto di crossover è dopo i primi due bit, il risultato sarà: 
    - Discendente 1: 11011
    - Discendente 2: 00101
      ![[Pasted image 20250129143721.png]]
    Questo processo arricchisce la variabilità genetica della popolazione, permettendo così la combinazione di tratti favorevoli da diversi individui. 
3. **Mutazione**: La mutazione introduce casualmente piccoli cambiamenti in uno o più geni di un individuo. Se un bit della stringa muta, il valore cambia da 0 a 1 o viceversa, aumentando la diversità genetica della popolazione e prevenendo l’evoluzione verso soluzioni subottimali. Ad esempio, se un gene di valore 0 subisce una mutazione, diventerà 1.
   ![[Pasted image 20250129143747.png]]
##### Processo di evoluzione iterativo: diagramma di flusso
![[Pasted image 20250129143813.png]]
Il ciclo degli algoritmi genetici segue un flusso iterativo:
1. **Inizializzazione**: Si parte con una popolazione iniziale di individui.
2. **Valutazione della Fitness**: Ogni individuo viene valutato tramite la funzione di fitness.
3. **Condizione di Arresto**: Se il valore di fitness raggiunge un livello soddisfacente per tutti gli individui, l'algoritmo si arresta e considera l'attuale popolazione come la soluzione finale.
4. **Applicazione degli Operatori Genetici**: Se il valore di fitness non è soddisfacente, si applicano gli operatori di selezione, crossover e mutazione per generare una nuova generazione.
5. **Ripetizione**: Il processo continua fino a raggiungere una soluzione ottimale o un limite prefissato di iterazioni.
Questo approccio iterativo consente di migliorare progressivamente l'adattamento della popolazione agli obiettivi del problema, creando una configurazione ottimale che soddisfa al meglio i criteri definiti.
##### Calcolo iterativo della funzione di fitness e frontiera di pareto
![[Pasted image 20250129143833.png]]
Il processo di ottimizzazione continua iterando il **calcolo della funzione di fitness** per ogni generazione di individui. Questo ciclo iterativo prosegue fino a raggiungere una configurazione della popolazione che si avvicina alla **frontiera di Pareto**. Tale frontiera rappresenta l'insieme di soluzioni ottimali di compromesso, dove migliorare una funzione obiettivo implica inevitabilmente peggiorarne un'altra.
###### Schematizzazione del problema e caratteristiche degli algoritmi genetici
Gli **algoritmi genetici** sono particolarmente efficaci nella risoluzione di problemi di **ottimizzazione multi-obiettivo**, poiché permettono di esplorare simultaneamente molteplici soluzioni possibili e di selezionare quelle che meglio soddisfano diversi obiettivi. Tuttavia, il loro funzionamento ottimale richiede un’accurata gestione dei numerosi parametri del modello.
###### Sfide nella configurazione degli algoritmi genetici
Per ottenere prestazioni ottimali dagli algoritmi genetici, è necessario identificare e modulare vari parametri critici, come:
- **Punto di Crossover**: la scelta del punto di taglio nella stringa genetica, che determina come vengono combinati i tratti dei genitori.
- **Gene da Mutare**: la selezione di quali geni specifici debbano subire mutazioni per introdurre variabilità.
- **Soglia della Fitness**: il valore di fitness utilizzato per filtrare e selezionare gli individui migliori all'interno della popolazione, garantendo che solo i più adatti continuino a riprodursi.
La scelta di questi parametri può influenzare significativamente il successo dell'algoritmo, poiché determina quanto efficacemente esso riesce a individuare la frontiera di Pareto e a ottimizzare le funzioni obiettivo.
## Problema di ottimizzazione per la produzione e vendita di vaccini
Un'azienda farmaceutica intende lanciare due nuovi tipi di vaccini, ciascuno composto al 70% da due tipologie di virus attenuati, indicati come **virus 1** e **virus 2**. La formulazione di ogni vaccino deve rispettare alcuni requisiti di composizione, oltre che ottimizzare il profitto derivante dalle vendite.
### Requisiti di composizione dei vaccini
I vaccini sono definiti da una specifica composizione virale:
- **Vaccino A**: Ogni dose deve contenere almeno il **30% di virus 1**.
- **Vaccino B**: Ogni dose deve contenere almeno il **40% di virus 1**.
Questa composizione implica che per produrre ciascun tipo di vaccino sia necessario miscelare le due tipologie di virus rispettando le proporzioni indicate.
### Obiettivo del modello
L'obiettivo dell'azienda è **massimizzare il ricavo** derivante dalla vendita delle dosi di vaccino A e B. Il prezzo di vendita per ciascun tipo di vaccino è:
- **Vaccino A**: 25 euro per dose.
- **Vaccino B**: 20 euro per dose.
Pertanto, la funzione obiettivo del modello sarà: $$\max Z = 25Y_A + 20Y_B$$
#### Definizione delle variabili e vincoli
Poiché il vaccino deve essere composto da entrambi i virus, definiamo le variabili decisionali relative alla quantità di virus 1 e virus 2 utilizzati nei vaccini A e B. Indichiamo: 
- $X_{1A}$: unità di virus 1 nel vaccino A
- $X_{2A}$: unità di virus 2 nel vaccino B
- $X_{1B}$: unità di virus 1 nel vaccino A
- $X_{2B}$: unità di virus 2 nel vaccino B
La composizione deve rispettare che il 70% di ciascun vaccino sia costituito dalla somma dei due virus: $$X_{1A} + X_{2A} = 0.7Y_A \qquad e \qquad X_{1B} + X_{2B} = 0.7Y_B$$
#### Vincoli sulle scorte di magazzino
L'azienda dispone di una quantità limitata di virus in magazzino:
- **Virus 1**: 75 unità totali.
- **Virus 2**: 40 unità totali.
Questi vincoli si traducono nelle seguenti disuguaglianze:$$X_{1A}+X_{1B} \leq 75$$$$X_{2A} + X_{2B} \leq 40$$
##### Vincoli di composizione per i vaccini
Inoltre, ogni vaccino deve contenere una percentuale minima di virus 1, che viene espressa come: 
- **Vaccino A**: $X_{1A} \geq 0.3Y_A$
- **Vaccino B**: $X_{1B} \geq 0.4Y_B$
##### Riassunto del modello di ottimizzazione
Il modello complessivo si può formulare come segue:
###### Funzione obiettivo: 
$$\max Z = 25Y_A + 20Y_B$$
###### Vincoli
1. Composizione totale: $$X_{1A} + X_{2A} = 0.7Y_A \qquad e \qquad X_{1B} + X_{2B} = 0.7Y_B$$
2. Limiti di scorte: $$X_{1A}+X_{1B} \leq 75$$$$X_{2A} + X_{2B} \leq 40$$
3. Percentuale minima di virus 1: $$X_{1A} \geq 0.3Y_A$$$$X_{1B} \geq 0.4Y_B$$
Questo modello permette di determinare le quantità ottimali di vaccini da produrre, rispettando le disponibilità e i requisiti di composizione, e massimizzando i ricavi complessivi dell'azienda.