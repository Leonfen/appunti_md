
# Schedule della CPU
## Obiettivi
![[Pasted image 20240125155956.png]]
Lo schedule, all'interno dei sistemi di calcolo, ha diversi obiettivi in base al contesto operativo. In generale, il suo scopo principale nella gestione della CPU è massimizzare l'utilizzo di quest'ultima, evitandone i periodi di inattività. Questo risultato si ottiene alternando i processi in modo tale da mantenere attiva la CPU, un concetto consolidato nel campo dei sistemi operativi. 
## CPU BURST e IO BURST: ciclo di vita dei processi
![[Pasted image 20240125161536.png]]
Per massimizzare l'uso della CPU, si introducono i concetti di CPU BURST e IO BURST. Un BURST rappresenta una sequenza di operazioni, indicando la serie di operazioni relative all'uso della CPU e dell'input/output. Il ciclo di vita di un processo segue un modello ciclico, passando da fasi di CPU BURST a fasi di IO BURST e viceversa, fino all'ultima operazione che è necessariamente una operazione di CPU. 
### Esempio di alternanza CPU e IO
![[Pasted image 20240125161733.png]]
consideriamo un esempio pratico: un programma che alterna operazioni di CPU e IO. Ad esempio, il programma potrebbe eseguire operazioni di CPU come load o store, seguite da un'operazione di IO come la lettura da un file. Questo alternarsi fra le operazioni di CPU e IO segue un modello ciclico nel ciclo di vita di un processo. 
### Gestione delle operazioni di IO
![[Pasted image 20240125162152.png]]
Quando si richiede un'operazione di IO, ad esempio una lettura da file tramite una system call, il flusso delle operazioni di CPU si interrompe temporaneamente. Le operazioni di IO vengono gestite dal sistema operativo per conto del processo, garantendo un'efficienza nel funzionamento complessivo. 
### Distinzione fra operazione di CPU e IO
Le operazioni di CPU sono eseguite direttamente dal programma, mentre quelle di IO sono gestite dal sistema operativo per conto del processo. Questa distinzione riflette inoltre una fase di attesa del processo durante le operazioni di IO. 
### Tipologie di processi: C++ e IO
Esistono due tipi princiapli di processi:
- Quelli dominati dalle operazioni di CPU (C++)
- Quelli orientati all'input/output (IO). 
Questa distinzione si basa sulla prevalenza delle rispettive operazioni all'interno di un processo. 
### Distribuzione delle durete dei CPU: implicazioni per lo scheduling
![[Pasted image 20240125162322.png]]
La distribuzione delle durate delle operazioni di CPU è cruciale per lo scheduling ottimale all'interno dei sistemi. Contrariamente all'aspettativa di una distribuzione uniforme o gaussiana delle durate, la realtà mostra una frequenza maggiore di brevi CPU rispetto a quelli burst. Questo fenomeno è gratificamente rappresentato con pocchi di frequenza a durate specifiche, come ad esempio il picco a 3 millisecondi nel grafico illustrativo. 
#### Grafico delle frequenze dei CPU burst
![[Pasted image 20240125162341.png]]
Analizzando il grafico delle frequenze dei CPU burst, si nota una predominanza di brevi durate con un numero maggiore di CPU burst intorno ai 3 millisecondi, seguiti poi da una diminuzione graduale al crescere della durata. Tale distribuzione non segue inoltre forma gaussiana, ma si avvicina piuttosto a modelli come la distribuzione di Pareto o Zipf, fenomeni riscontrabili anche in altri ambiti nautrali ed economico-sociali. 
#### Ruolo nell'algoritmo di scheduling
La conoscenza della distribuzione delle durate dei CPU consente agli algoritmi di scheduling di adattarsi in modo appropriato. Questi algoritmi possono prendere decisioni più informate basandosi sulla frequenza e la tipologia delle durate dei processi.
#### Preemption e transizioni di stato dei processi
![[Pasted image 20240125162631.png]]
Nel contesto operativo, la transizione dei processi tra diversi stati può avvenire spontaneamente o per forza esterna. Tale forzatura è denominata "preemption", rappresentando una transizione dovuta a una decisione esterna, come ad esempio quella dello scheduler all'interno del sistema operativo.
#### Processi e transizioni di stato: forzati o spontanei?
Il passaggio di un processo da uno stato all'altro può avvenire con **preemption** o in modo **spontaneo**, determinato dal contesto dell'esecuzione. Nel caso della **preemption**, il passaggio è influenzato da fattori esterni al processo stesso, come ad esempio quando un'operazione di I/O impone un cambio di stato da "running" a "waiting". Al contrario, la transizione spontanea avviene quando il processo compie le proprie azioni, come esaurire il proprio codice, passando dallo stato "running" a "terminated".
Nel ciclo di vita di un processo, alcuni passaggi avvengono in modo forzato, come il **context switch**, gestito dal **dispatcher** del sistema operativo. La **latenza di dispatch**, ovvero il tempo necessario al dispatcher per completare il context switch, è un parametro critico nell'efficienza del sistema
![[Pasted image 20240125163103.png]]
#### Criteri di valutazione delle politiche di scheduling
Nella definizione delle politiche di **scheduling**, è cruciale valutare le alternative secondo criteri misurabili. Due di questi criteri sono l'**utilizzo della CPU** e la **produttività**. L'utilizzo della CPU rappresenta la percentuale di tempo in cui la CPU è attiva, mentre la produttività conta quanti processi completano la loro esecuzione in un'unità di tempo prestabilita. Questi criteri sono fondamentali per valutare l'efficacia delle politiche di scheduling nei sistemi informatici.
### Analisi dei parametri di performance nel scheduling dei processi
#### Metriche chiave nel valutare l'efficienza
![[Pasted image 20240125163252.png]]
Valutare l'efficienza di un sistema operativo coinvolge la misurazione di vari parametri che riflettono la gestione dei processi. La misurazione del **throughput**, ossia il numero di processi completati in un'unità di tempo, assume rilevanza specialmente in contesti **batch**, dove le esecuzioni seguono un ciclo predeterminato senza interazione utente.
D'altra parte, nei processi **interattivi**, la valutazione del **tempo di turnaround** (o completamento), il **tempo di waiting** (o attesa), e il **tempo di risposta** sono indicatori cruciali. Il tempo di risposta, in particolare, è fondamentale negli ambienti interattivi, poiché rappresenta il periodo che trascorre tra l'innesco di un processo e il suo effettivo avvio.
#### Obiettivi e criteri di ottimizzazione
![[Pasted image 20240125163628.png]]
Definendo chiaramente i parametri, si delineano anche gli obiettivi del sistema. Massimizzare l'**utilizzo della CPU** e il **throughput**, mentre si minimizzano il tempo di completamento, di attesa e il tempo di risposta, è una prassi comune. Tuttavia, la scelta di quale parametro minimizzare può generare un dilemma: puntare a ridurre il valore medio o concentrarsi sulla **varianza** del parametro stesso.
Nel contesto della varianza, rappresenta la dispersione dei valori rispetto alla media. In un sistema dove l'obiettivo è garantire una certa stabilità e prevedibilità, minimizzare la varianza può essere altrettanto importante quanto minimizzare il valore medio.
Nella pratica, il focus principale solitamente rimane sul valore medio, ma la comprensione della varianza può fornire una prospettiva più ampia sulla distribuzione dei valori e sulla loro consistenza.
### Ottimizzazione delle prestazioni dei sistemi interattivi
#### Varianza nel tempo di risposta
Nell'ambito dei sistemi interattivi, si privilegia la minimizzazione della **varianza** del tempo di risposta piuttosto che il suo valore medio. Questa scelta deriva dalla considerazione che una bassa varianza, anche se associata a una media leggermente più alta, riduce la possibilità di picchi negativi nell'esperienza utente. 
Per esempio, un tempo di risposta medio di 10 millisecondi può implicare situazioni in cui alcuni processi aspettano 20 millisecondi mentre altri solo 1 millisecondo. In contrasto, una media di 12 millisecondi, con una distribuzione più uniforme intorno a questo valore ptorebbe offrire un'esperienza più coerente, evitando quindi picchi negativi. 
#### Algoritmo FCFS: First Come First Served
![[Pasted image 20240125164200.png]]
Esplorando gli algoritmi di scheduling, consideriamo l'algoritmo **FCFS** (First Come First Served), dove i processi vengono serviti in base all'ordine di arrivo. Immaginiamo tre processi P1, P2 e P3 con tempi di CPU di 24, 3 e 3 millisecondi rispettivamente. Se inseriti in coda come P1, P2 e P3, e considerando l'esecuzione senza interruzioni, il tempo di attesa per P1 è nullo, mentre P2 attende per 24 millisecondi e P3 per 27 millisecondi.
![[Pasted image 20240125164315.png]]
![[Pasted image 20240125165040.png]]
### Ottimizzazione dell'effetto convoglio e algoritmo "Shortest Job First"
#### Riorientamento dei processi per ridurre l'effetto convoglio
Nell'analisi dei tempi di attesa medi, è evidente come la disposizione dei **processi in coda** influenzi significativamente questa misurazione. Se consideriamo tre processi identici (P1, P2 e P3) e ne variamo l'ordine di esecuzione, otteniamo risultati sostanzialmente diversi.
#### Effetto convoglio e soluzioni ottimali
![[Pasted image 20240125165100.png]]
L'**effetto convoglio**, un fenomeno in cui la presenza di un processo lento all'inizio della coda causa un tempo di attesa medio più lungo, trova riscontro nell'ambito stradale: come un camion che rallenta il traffico intorno a sé. Tuttavia, gli algoritmi di scheduling possono mitigare questo fenomeno. L'algoritmo **Shortest Job First** (SJF) priorizza l'esecuzione dei processi più brevi prima di quelli più lunghi, riducendo l'effetto convoglio.
#### Varianti dell'algoritmo SJF
L'**algoritmo SJF** presenta due approcci: **preemptive** e **non preemptive**. Nel primo caso, se arriva un processo più breve di quello in esecuzione, esso viene interrotto e il processo più breve prende il controllo, mentre nel secondo, il processo in esecuzione completa il proprio ciclo, anche se un altro più breve è arrivato nel frattempo.
L'uso di algoritmi di scheduling come SJF si dimostra cruciale nel ridurre gli effetti negativi legati al tempo di attesa, garantendo una maggiore efficienza nell'esecuzione dei processi.
#### Modelli di scheduling: preemptive e non preemptive
##### Due approcci chiave: preemption e non preemption
Nell'**ambito dello scheduling**, si delineano due approcci fondamentali: **preemptive** e **non preemptive**, ognuno dei quali determina il comportamento nell'esecuzione dei processi.
###### Schema non preemptive
![[Pasted image 20240125165516.png]]
Il **modello non preemptive** implica che un processo in esecuzione continui finché non termina, anche se durante la sua esecuzione arriva un processo più breve. In questo caso, il processo in esecuzione completa il suo ciclo prima di passare al successivo.
###### Schema preemptive
![[Pasted image 20240125165658.png]]
Al contrario, lo **schema preemptive** prevede la scelta continua del processo più breve per l'esecuzione. Se durante l'esecuzione di un processo arriva uno più breve, il processo in esecuzione viene interrotto per far spazio a quello più breve.
#### SRTF: short remaining time first
L'algoritmo **SRTF (Shortest Remaining Time First)**, un'implementazione dell'approccio preemptive, si basa sulla priorità dei processi in base al tempo rimanente per il completamento anziché sulla loro durata iniziale. Questo algoritmo consente di minimizzare il tempo di attesa medio, ottimizzando l'esecuzione dei processi.
### Implementazioni e ottimizzazione con SRTF
![[Pasted image 20240125165814.png]]
#### Esempi pratici di SGF-PREMTIP
L'algoritmo **SGF-PREMTIP** (Shortest Job First - Preemptive) rappresenta una delle modalità di scheduling che minimizza il tempo di attesa medio. Attraverso esempi pratici con quattro processi distinti, il diagramma di Gantt illustra la sequenza di esecuzione ottimizzata. In questo caso, si considerano i tempi di arrivo e di esecuzione dei processi per determinare la priorità di esecuzione.
Questo approccio dimostra come l'uso di algoritmi di scheduling come l'SRTF possa effettivamente minimizzare il tempo di attesa medio, garantendo una maggiore efficienza nell'esecuzione dei processi.
### Ottimizzazione dell'esecuzione: analisi dei tempi di attesa
#### Identificare il tempo di atteso medio
Per valutare l'efficienza degli algoritmi di **scheduling**, è essenziale comprendere come il **tempo di attesa medio** influisca sull'esecuzione dei processi.
#### Calcolo del tempo di attesa
Per calcolare il tempo di attesa medio, è necessario esaminare i tempi trascorsi prima dell'esecuzione effettiva di ciascun processo. Consideriamo i casi di P1, P2, P3 e P4:
- P1: Tempo di attesa pari a 0 in quanto è stato eseguito immediatamente dopo l'arrivo.
- P2: Arrivato a 2, eseguito a 8, quindi il tempo di attesa è di 6.
- P3: Arrivato a 4, eseguito a 7, quindi il tempo di attesa è di 3.
- P4: Arrivato a 5, eseguito a 12, quindi il tempo di attesa è di 6.
#### Analisi con SRTF: shortest remaining time first
Nel contesto di un **algoritmo SRTF (Shortest Remaining Time First)**, la gestione dei tempi di attesa è più dinamica. Consideriamo il caso in cui P1 (7 ms) sia in esecuzione e arrivi P2 (4 ms) al tempo 2.
#### Adattamento dinamico nell'esecuzione
In questa situazione, il sistema deve decidere se sospendere P1 per eseguire P2 che richiede meno tempo. A tempo 4, arriva anche P3 (1 ms), e P1 deve ancora attendere 5 ms. Quindi, P3 assume il controllo da P2, in quanto P2 ha ancora 2 ms rimanenti, mentre P1 ne ha 5.
#### Ottimizzazione sequenziale
L'ordine di esecuzione diventa P1, P3, P2, e infine P4 poiché P4 arriva dopo P3 ma richiede più tempo rispetto a P1. Questa sequenza di esecuzione mira a minimizzare i tempi di attesa complessivi, garantendo una maggiore efficienza nell'allocazione delle risorse di calcolo.
#### Ottimizzazione dei tempi di attesa: analisi dei processi
##### Calcolo del tempo di attesa medio per ogni processo
Per valutare l'efficacia del sistema, è fondamentale considerare il **tempo di attesa** di ciascun processo
- P1: Passa 9 millisecondi in attesa, dall'istante 2 all'istante 11.
- P2: Inizialmente non passa tempo in attesa in quanto viene eseguito da subito. Viene sospeso per 1 millisecondo con l'arrivo di P3, quindi aspetta P1.
- P3: Trascorre un breve periodo in attesa di P1.
- P4: Arriva a 5, parte a 7, quindi aspetta 2 millisecondi
##### Analisi del tempo di attesa medio
Calcolando il tempo di attesa medio per ciascun processo:
- P1: 9 ms
- P2: 1 ms
- P3: 2 ms
- P4: 4 ms
La somma complessiva dei tempi di attesa per tutti i processi è 16, che divisa per il numero di processi (4) dà un tempo di attesa medio di 4 millisecondi, un miglioramento rispetto al precedente tempo medio di attesa.
### Previsto vs effettivo: calcolo del prossimo valore
#### Tecnica di previsione del prossimo valore
![[Pasted image 20240125171428.png]]
Nell'esecuzione di un algoritmo o di un programma, anticipare la durata del prossimo **Bars** diventa cruciale. Di solito, non conosciamo questa durata in anticipo, ma usiamo delle tecniche di **previsione** basate sulle letture precedenti.
#### Formulazione di previsione del prossimo valore
La formula utilizzata per stimolare il valore successivo (**tau con n più 1**) si basa su una **media pesata**. 
- ![[Pasted image 20231121211927.png]]
Dove:
- Alpha è una costante compresa tra 0 e 1, solitamnete 0.5
- Tn rappresenta il valore effettivamente misurato al passo precedente
- TauN è la previsione del valore al passo precedente
#### Concetto di previsto e reale
Mentre Tn rappresenta il valore reale, tauN è una previsione. Questa distinzione è simile a un pronostico meteorologico: se prevediamo 20 gradi ma poi si registrano 18 gradi, il valore reale è 18 gradi mentre il valore previsto sarà di 20 gradi. 
#### Affidabilità della previsione
L'affidabilità della stima di tauN+1 dipende da alpha e dalla storia recente (valore effettivo tn) insieme alla storia passata (previsione precedente tauN). 
#### Rappresentazione grafica
In un grafico, la linea spezzata rappresenta i valori effettivi (Tn), mentre la linea continua rappresenta le previsioni (TauN+1). Queste previsioni possono variare dalla realtà ma sono influenzate dai valori passati. 
##### Conclusioni sull'affidabilità delle previste
Le previsioni possono o meno coincidere con i valori effettivi, ma la formula di previsione fornisce un metodo per anticipare i prossimi valori in base alle letture precedenti. 
### Previsioni e stime: Tau e valore reale
#### Tracciare paralleli fra valore previsto e reale
Nella stima dei prossimi valori, l'improtanza non risiede nella coincidenza fra il valore **tau** previsto e il valore reale **t**. La variabilità elettrica rende tale coincidenza impossibile. Piuttosto, ciò che conta è che la curva calcolata come **tau con n più 1** segue l'andamento della linea reale. 
##### L'approssimazione di Tau rispetto a t
Tau segue l'andamento di t, approssimandone il valore. L'obiettivo è ottenere un'idea approssimativa della lunghezza del prossimo **Bars** di ogni processo. 
##### Rappresentazione grafica di t e tau
Nel grafico, la linea continua rappresentata da **t** (valore reale), mentre la linea tratteggiata rappresenta **tau** (valore previsto) per vari istanti. Ad esempio, in un istante *i*, se **t** è 6 e **tau** è 10, **t** è il valore reale mentre **tau** è la previsione.
##### Implicazioni dell'utilizzo di alfa
Il parametro alpha determina il peso della storia recente rispetto a quella passata nella previsione. Se alpha è 0, tau coinvide col valore previsto più antico, trascurando la storia recente. Se alpha è 1, tau predice il valore successivo come il valore più recente **t**, ignorando la storia passata. 
##### Formula ricorsiva: Tau come approssimazione del tempo 
![[Pasted image 20240125171748.png]]
La formula ![[Pasted image 20231121220540.png]] è ricorsiva. Ogni tau successivo dipende dal precedente tau, calcolato usando la stessa formula. Questo crea inoltre peso decrescente per i valori passati. 
##### Effetto di alpha su pesi dei termini
![[Pasted image 20240125171800.png]]
Alpha determina il peso di t e tua nelle previsioni successive. (1 - alpha) è sempre più piccolo di 1, il che significa che i termini con potenze più alte di (1 - alpha) diventano sempre più piccoli. Ciò implica che i termini più recenti pesano di più rispetto a quelli più antichi nella previsione. 
![[Pasted image 20240125171907.png]]
### Scheduling con priorità: algoritmi e starvation
![[Pasted image 20240125172237.png]]
#### Applicazione delle priorità nell'algoritmo di Scheduling
L'utilizzo delle priorità negli algoritmi di scheduling si basa sulla designazione di un numero intero a ciascun processo, rappresentante la sua priorità. Questo approccio può essere preemptive o non preemptive, determinando se il processo con la priorità più elevata può interrompere un processo in esecuzione.
#### Algoritmo di schedule con priorità: concetti fondamentali
L'algoritmo di schedule con priorità assegna più CPU al processo con la priorità più alta quando è in attesa. La differenza tra preemptive e non preemptive si basa sulla possibilità di interruzione dei processi in esecuzione
#### Starvation: crudeltà dei sistemi operativi
Il concetto di **starvation** emerge quando un processo non ottiene risorse a causa della presenza costante di processi di priorità più elevata. Questo fenomeno può causare blocchi persistenti. L'**aging** emerge inoltre come soluzione, garantendo la promozione periodica dei processi a priorità inferiore, evitando la priorità costante dei processi in attesa. 
##### Implementazione dell'invecchiamento: soluzione alla starvation
L'invecchiamenot assicura che i processi, anche a bassa priorità, ottengano promozioni periodiche, consentendo a processi meno prioritari di acquisire, nel tempo, una priorità più elevata. Questa soluzione previene la starvation e assicura l'esecuzione di tutti i processi nel tempo. 
##### Esempio di scheduling basato su priorità
![[Pasted image 20240125172607.png]]
Esempio ipotetico di 5 processi illustra come la priorità, basata sulla convenzione di numeri più bassi per priorità più alte, impatti lo scheduling. Ogni processo ha inoltre un burst, e l'approccio considera l'arrivo simultaneo dei processi all'istante 0, introducendo il concetto di promozione periodica attraverso aging per evitare la starvation.
### Algoritmi di scheduling: time slice e contesto di esecuzione
![[Pasted image 20240125172629.png]]
#### Round-robin: assegnazione ciclica della CPU
L'algoritmo **Round-Robin** prevede l'assegnazione ciclica del tempo di CPU ai processi in attesa. Ogni processo riceve inoltre un time slice, un quanto di tempo, variabile nei moderni sistemi operativi, per svolgere le proprie attività. Quando il time slice di un processo termina, viene reinserito nella coda dei processi in attesa. 
#### La coda dei processi e il time slice
La **Dynamic Time Quantum Queue (DTQ)** funge da coda circolare, assegnando il time slice a ciascun processo in attesa. Il time slice è inoltre assegnato ad ogni processo a intervalli regolari, rappresentando una frazione della CPU in blocchi di frequenze Q. 
#### Time slice e Burst dei processi
![[Pasted image 20240125172809.png]]
L'assegnazione del time slice è mediamente effettiva, poichè spesso un processo termina prima della scadenza del suo time slice. La durata del burst dei processi è il principale detemrinante per la terminazione anticipata rispetto alla scadenza del time slice. 
![[Pasted image 20240125172902.png]]
#### Upper bound e principio di scadenza
Un **upper bound** determina il massimo tempo di attesa per ogni processo prima della sua esecuzione, considerando anche gli altri processi che hanno già eseguito al massimo Q di tempo. Questo principio si basa sul caso peggiore, dove ogni processo attende il massimo possibile prima di eseguire. 
#### Scelta ottimale del time slice
La selezione del time slice ideale si basa su due regole: una **qualitativa** e una **quantitativa**. La regola qualitativa afferma che il time slice deve essere significativamente più grande del tempo di contest switch, mentre la regola quantitativa considera il tempo di elaborazione e il time slice stesso per evitare il contesto switch aggiuntivi non necessari. 
##### Ottimizzazione del time slice
Un time slice troppo grande potrebbe portare a situazioni simili all'algoritmo FIFO, in cui i processi vengono rilasciati spontaneamnte prima della scadenza del time slice. D'altro canto, un time slice troppo piccolo potrebbe generare numerosi context switch aggiuntivi, influenzado il tempo di risposta e la latenza di dispatching. La scelta ottimale del time slice dipende quindi da un equilibrio fra il tempo di context switch e il tempo di elaborazione dei processi. 
### Ottimizzazione del time slice e scheduling Round Robin
#### Ottimizzazione del time slice: qualitativa e quantitativa
Per scegliere un time slice ottimale, esistono due regole: una **qualitativa** e una **quantitativa**. La regola qualitativa afferma che il time slice deve essere significativamente maggiore del tempo di contest switch. La regola quantitativa, invece, considera il numero di contest switch aggiuntivi generati da un determinato time slice.
##### Esempio di scheduling round robin
![[Pasted image 20240125173311.png]]
Se consideriamo un **scheduling round robin** con un time slice prestabilito di 20 unità e quattro processi pronti all'istante 0, come funzionerebbe? Ad ogni intervallo di tempo di 20 unità, il processo in esecuzione viene interrotto e inserito nuovamente in coda
![[Pasted image 20240125173558.png]]
##### Implementazione del scheduling round robin
Durante l'implementazione del round robin con un time slice di 20 unità, si osserva il passaggio dei processi attraverso l'assegnazione di tempo. I processi vengono eseguiti per l'intervallo di tempo assegnato, interrompendosi quando terminano o quando il time slice scade.
##### Scenario di assegnazione dei processi
Se durante l'esecuzione dei processi ne arrivano di nuovi, il sistema aggiunge questi nuovi processi alla coda e assegna loro il tempo di esecuzione in base all'ordine di arrivo. Il comportamento della coda durante l'arrivo e l'esecuzione simultanea di nuovi processi richiede un'organizzazione chiara della gestione dei tempi residui e dell'ordine di esecuzione dei processi.