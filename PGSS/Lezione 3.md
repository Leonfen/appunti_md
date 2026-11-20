# Problema descritto
In questo testo si descrive un problema di pianificazione dei turni del personale medico all'interno di un'azienda ospedaliera, in particolare per l'unità di pronto soccorso. La questione riguarda l'organizzazione delle presenze in diverse fasce orarie, con la necessità di rispettare un numero minimo di personale previsto dalla normativa.
## Fasce orarie e numero minimo di personale
Il compito della direzione sanitaria è di assegnare al personale a sei diverse fasce orarie, per ciascuna delle quali è richiesto un numero minimo di unità di personale. Queste fasce orarie sono riassunte anche in una tabella che indica per ogni intervallo temporale (ad esempio, dalle 00:00 alle 04:00) il numero minimo di persone necessarie. Per esempio, nella fascia delle 00:00 alle 04:00 sono richieste almeno sei diverse unità di personale. Il concetto di "numero minimo" implica anche che sia possibile avere un numero maggiore di personale, ma non inferiore a quello stabilito. 
## Turni di lavoro e sovrapposizione temporale
Sono stati individuati, a seguito di accordi sindacali, sei turni di lavoro, ciascuno della durata di 8 ore. Per esempio, il turno 1 va dalle 20.00 alle 04.00, mentre il turno 3 va dalle 04.00 alle 12.00. Tuttavia, le fasce orarie di necessità di personale sono di 4 ore, il che crea una sovrapposizione parziale fra turni e fasce orarie. 
### Obiettivi della pianificazione
L'obiettivo della direzione è quello di determinare il numero ottimale di personale da assegnare a ciascun turno, garantendo il rispetto dei requisiti minimi per ciascuna fascia oraria. Inoltre, si cerca di impiegare la minor quantità possibile di forza lavoro per un uso efficiente delle risorse e un controllo adeguato dei costi.
### Interazione con esperto di dominio
La descrizione del problema è verbale e discorsivo, e potrebbe anche sembrare a prima vista ambiguo o incompleta. E' normale che nella fase iniziale si interagisca con vari esperti nel settore, in questo caso col responsabile della direzione sanitaria, per ottenere tutte le informazioni necessarie e specifiche riguardanti l'organizzazione del personale e i turni. questo processo serve per definire i requisiti e le condizioni che caratterizzano il problema decisionale in modo chiaro e strutturato. 
### Formulazione del problema
Il problema descritto è una rappresentazione verbale che illustra i principali aspetti della questione organizzativa, ma richiede una fase successiva di formalizzazione per diventare un problema decisionale ben definito. In sintesi, si tratta di gestire la pianificazione dei turni del personale sanitario in modo da rispettare i vincoli normativi, mantenere un adeguato livello di servizio e ridurre i costi operativi.
### Trasformazione del problema
Dopo aver descritto il problema in maniera discorsiva, è necessario trasformare questa rappresentaizone in una forma diversa, ma che mantenga la stessa sostanza. In altre parole, dobbiamo passare da una "fotografia" verbale del problema a una rappresentazione più formale, utilizzando un linguaggio e una codifica matematica. Anche se il contenuto rimane lo stesso, questa nuova rappresentazione ci permette anche di elaborare un modello di ottimizzazione. 
### Dalla rappresentazione verbale a quella matematica
Il passaggio della descrizione discorsiva a un modello matematico richiede anche di estrarre gli elementi  chiave che saranno utili a nuova rappresentazione. Questi elementi devono essere tradotti in un linguaggio matematico, mantenendo così la coerenza col problema originario. E' importante sottolineare che la modellazione amtematica è una semplificazione della realtà, quindi non potrà mai rappresentare con precisione assoluta tutti gli aspetti del problema. 
#### Processo di approssimazione nella modellazione
Quando modelliamo un contesto reale, inevitabilmente introduciamo approssimazioni. Non possiamo quindi descrivere ogni singolo dettaglio della realtà, ma cerchiamo di catturare gli aspetti principali. Ad esempio nella descrizione del problema dei turni nel personale medico, potrebbe anche mancare qualche dettaglio specifico, ma il modello deve comunque rappresentare fedelmente la situazione generale. 
#### Influenze esterne e dati storici
La modellazione non tiene però conto di ogni possibile variabile. Per esempio, il dato che richiede almeno sei medici fra le 00.00 e le 04:00 potrebbe derivare dall'analisi storica del numero medio di accessi in pronto soccorso durante quelle ore negli ultimi dieci anni. Tuttavia, tale dato non garantisce che in futuro non si verifichino situazioni anormale, come un improvviso aumento degli accessi. 
### Identificazione di elementi chiave
Per costruire il modello matematico, è essenziale individuare gli oggetti e le variabili rilevanti all'interno della descrizione discorsiva. Questo processo di "spacchettamento" ci permette di identificare i pezzi fondamentali del problema che devono essere tradotti in linguaggio matematico. Non esiste una regola universale per effettuare questa trasformazione, poiché ogni problema ha una struttura specifica.
### Tipologia del problema
Il riconoscimento del tipo di problema è cruciale per capire come affrontarlo. Nel caso specifico, si tratta di un problema ben noto nella letteratura, legato all'organizzazione dei turni di lavoro del personale. Questo tipo di problema decisionale è comune non solo in ambito sanitario, ma anche in ambiti industriali e pubblici, dove la gestione del personale è una questione centrale.
Il processo di modellazione del problema consiste quindi nel tradurre la descrizione discorsiva in una forma matematica più rigorosa, rispettando la sostanza del problema e cercando di affrontare il contesto reale con le opportune approssimazioni. Questo passaggio richiede la capacità di individuare e riconoscere gli elementi essenziali e di inserire il problema in una cornice decisionale più ampia e standardizzata.
### Determinazione delle unità di personale per turno
Il problema presentato riguarda l'organizzazione dei turni del personale medico persso l'unità di pronto soccorso. In particolare, il compito consiste nel determinare quante unità di problema assegnare a ciascun turno. Questo passaggio è quindi cruciale per risolvere il problema:  l'obiettivo è allora identificaer il numero di medici da assegnare a ogin turno, partendo dalla descrizione generale che richiede organizzazione dei turni di presenza del personale medico. 
#### Identificazione del problema e soluzione
Il tipo di problema è stato riconosciuto: dobbiamo organizzare i turni per poi assegnare il personale in modo efficiente. La soluzione consiste anche nel determinare il numero di unità di persoanle da assegnare a ciasucn turno, operazione che fa parte di un processo decisionale. Questo implica dover decidere, turno per turno, quanti medici assegnare al turno 1, al turno 2, turno 3 etc. 
#### Criteri di assegnazione e condizioni da rispettare
Per determinare il numero di medici da assegnare a ogni turno, il criteri di assegnazione da seguire è quello di minimizzare la forza lavoro totale, ovvero impiegaer il minor numero possibili di medici, mantenendo comunque il rispetto delle condizioni imposte. Le condizioni da rispettare sono chiare: per ogni fascia oraria deve essere garantito un numero minimo di medici. La decisione sarà considerata valida solo se rispetta queste condizioni minime.
#### Identificazione delle alternative ammissibili
Nel processo decisionale, si devono esplorare tutte le possibili alternative ammissibili, ovvero quelle che rispettano i vincoli imposti dal problema. Fra queste alternative, la scelta sarà guidata dal criterio di minimizzazione del personale complessivo, garantendo anche al contempo che per ogni fascia oraria siano presenti almeno il numero minimi di medici richiesto. 
#### Elementi fondamentali del modello
Tre sono quindi gli ingredienti fondamentali del modello di organizzazione che dobbiamo costruire:
1. Decisione: cosa dobbiamo decidere, ovvero il numero di medici da assegnare a ciascun turno. 
2. Criterio di scelta: dobbiamo minimizzare il numero complessivo di medici impiegati. 
3. Condizioni: i vincoli imposti dal problema, ovvero rispettare il numero minimo di medici per ogni fascia oraria. 
### Raccolta e istanziamento dei dati
Accanto a questi tre elementi fondamentali, dobbiamo identificare e acquisire i dati che caratterizzano il problema. I dati sono costituiti da sei fasce orarie e per ogni fascia viene indicato il numero minimo di unità di personale richiesto. Ci sono poi sei turni di lavoro, ognuno di 8 ore, e ogni turno si sovrappone parzialmente a una o più fasce orarie. Questi dati vengono istanziati, cioè rappresentati da valori effettivi, come il numero minimo di medici per ogni fascia (ad esempio 6, 9 o 14).
#### Flessibilità del modello
Una volta costruito il modello generale, è possibile aggiornarlo in base a cambiamenti nei dati. Ad esempio, se le fasce orarie o il numero minimo di medici richiesto dovessero cambiare, basterà aggiornare i valori dei dati senza dover però modificare la struttura del modelo. 
Questo rende il modello flessibile ed adattabile, e la sua struttura resta sempre la stessa anche quando i dati cambiano. 
## Introduzione al problema e parametri
Il concetto chiave di questa fase è quello di "parametro", un elemento variabile che può essere modificato. Per esempio, in un foglio Exel, la cella denominata "unità di personale" può contenere un valore che rappresenta anche il numero di medici assegnati, e quel valore può essere cambiato anche a seconda dell'ospedale o del contesto in cui viene applicato il modello. Questo significa anche che lo stesso modello può essere utilizzato per risolvere lo stesso tipo di problema in contesti differenti. 
### Identificazione del problema e problemi fondamentali
Dopo aver compreso il concetto di parametro, è anche necessario riconoscere il tipo di problema e individuare i parametri rilevanti. Tali parametri possono essere espressi anche in diverse strutture dait, come vettori, matrici o tabelle. Nel contesto specifico, i dati essenziali da considerare includono sei fasce orarie, il numero minimo di medici richiesti per ogni fascia  edurata dei turni di lavoro, che sono di 8 ore ciascuno. 
#### Obiettivo e vincolo del problema.
L'obiettivo principale del problema è determinato il numero minimo di medici da assegnare a ciascun turno, garantendo anche che in ogni fascia oraria siano rispettati i vincoli relativi al numero minimo di medici richiesti. Il criterio guida anche per la decisione è quello di minimizzare il numero totale di medici impiegati, garantendo che ogni fascia oraria soddisfi anche le condizioni di presenza minima. 
#### Analisi della struttura del problema
L'analisi del problema richiede anche di identificare tre elementi fondamentali:
1. Cosa determinare: il numero di medici da assegnare a ciascun turno
2. Criterio di scelta: minimizzare il numero totale di medici impiegati. 
3. Condizioni da rispettare: il rispetto del numero minimo di medici richiesti per ogni fascia oraria. 
#### Modello decisionale e ottimizzazione
Le decisioni da prendere riguardano il numero di medici da assegnare per ogni turno. I turni sono sei e vengono poi numerati da 1 a 6. Ad esempio, si decide quanti medici asssegnare al turno 1, quanti al turno 2, e così via. Il criterio di scelta, che rappresenta anche l'obiettivo del modello di ottimizzazione, è quello di minimizzare il numero complessivo di medici. 
#### Vincoli e ottimizzazione
Nel linguaggio dell'ottimizzazione, le condizioni da rispettare si chiamano "vincoli". In questo caso, i vincoli sono rappresentati dal numero minimo di medici richiesti per ogni fascia oraria. Pertanto, l'obiettivo è assegnare il numero più basso possibile di medici in totale, rispettano però i vincoli imposti dal problema. 
Il problema richiede di decidere quanti medici assegnare a ciascun turno, minimizzando il numero totale di medici, ma garantendo che per ogni fascia oraria siano rispettati i requisiti minimi di personale. Questa rappresentazione del problema identifica i tre ingredienti fondamentali del modello di ottimizzazione: decisioni, obiettivo e vincoli, che insieme definiscono la struttura del modello.
### Traduzione del problema in modello matematico
In qualsiasi modello che andiamo a costruire per risolvere problemi decisionali, è fondamentale includere anche tre elementi chiave:
- Decisioni
- Obiettivo
- Vincoli
Questi tre componenti devono essere anche identificati e rappresentati in linguaggio matematico. Solo quando li avremo correttamente definiti e tradotti, potremo dire di aver costruito un modello di ottimizzazione. 
### Modello di ottimizzazione: struttura e componenti
Il modello di ottimizzazione è costituito da tre parti principali:
1. **Decisioni**: Le scelte che dobbiamo fare, espresse in linguaggio matematico.
2. **Obiettivo**: Lo scopo da raggiungere, anch'esso tradotto in linguaggio matematico.
3. **Vincoli**: Le limitazioni che dobbiamo rispettare, rappresentate con formule matematiche.
Se non riusciamo a identificare questi tre componenti e a integrarli nel modello, significa che il nostro modello non è completo. La difficoltà principale non sta tanto nella costruzione tecnica del modello, quanto nell'abilità di individuare, dalla descrizione del problema, i tre elementi chiave. Questo richiede esperienza, intuizione e capacità di analisi.
#### Rappresentazione grafica del problema
Per facilitare la comprensione e la costruzione del modello, è utile creare una rappresentazione grafica o schematica del problema. Questo permette di visualizzare meglio la struttura e di organizzare le informazioni in modo chiaro. In questo caso specifico, possiamo rappresentare le fasce orarie e i turni di lavoro, aiutandoci con una rappresentazione temporale che chiarisca l'organizzazione delle 24 ore.
#### Identificazione dell'orizzonte temporale
Ogni problema decisionale ha un **orizzonte temporale** di riferimento. In questo esempio, l'orizzonte temporale è di 24 ore, suddivise in fasce orarie, ma in altri problemi potrebbe essere una settimana, un mese o un anno. Le 24 ore vengono divise in sei fasce orarie, e per ciascuna fascia è indicato il **numero minimo di medici** necessari, espresso in forma di vincolo.
#### Definizione dei turni di lavoro
Oltre alle fasce orarie, dobbiamo rappresentare anche i **turni di lavoro**. Ogni turno ha una durata di 8 ore e si sovrappone parzialmente alle fasce orarie. Ad esempio:
- **Turno 1**: dalle 20:00 alle 04:00 del mattino.
- **Turno 2**: dalle 00:00 alle 08:00.
- **Turno 3**: dalle 08:00 alle 16:00.
- E così via per tutti i sei turni.
#### Utilizzo di rappresentazioni grafiche
Questa rappresentazione schematica non segue uno standard fisso, ma è adattata alle caratteristiche specifiche del problema. In molti casi, le rappresentazioni grafiche permettono di visualizzare in modo sinottico il problema, offrendo una visione d'insieme immediata che facilita l'analisi.
In sintesi, per costruire un modello di ottimizzazione, è necessario identificare e tradurre in linguaggio matematico le decisioni, l'obiettivo e i vincoli. Per rendere più comprensibile il problema e la sua struttura, possiamo utilizzare rappresentazioni grafiche che schematizzano le informazioni essenziali, come le fasce orarie e i turni di lavoro. Questo aiuta a sintetizzare in un'unica forma la complessità del problema, permettendoci di affrontarlo in modo più efficace.
#### Decisione del numero di medici per turno
Il problema principale che dobbiamo affrontare consiste nel decidere quanti medici assegnare a ciascun turno. Questa decisione implica anche scegliere un valore fra varie alternative possibile, ciascuna delle quali conforme alle condizioni imposte, come il numero minimo di medici per fascia oraria. La scelta finale, determinata attraverso il modello di ottimizzazione, ofrnirà il numero esatto di medici per assegnare per turno. 
#### Definizione della variabile decisionale
In questo contesto, la deicisone non è un dato fisso, quanto più una variabile che può assumere diversi valori, a seconda delle condizioni. Dal punto di vista matematico, una decisione che può variare è rappresentata da una variabile decisionale. Ad esempio, possiamo rappresentare la variabile con la lettera "x", che può assumere valori come 1, 2, 3 e così via. Questa variabile indica quanti medici assegnare a ciascun turno. 
#### Variabili con indici
Le variabili possono essere ulteriormente specificate con degli indici, per esempio, $x_1$, $x_2$, $x_3$, dove:
- $x_1$ rappresenta il numero di medici assegnati al turno 1,
- $x_2$​ rappresenta il numero di medici assegnati al turno 2,
- E così via, fino a $x_6$​ per il turno 6.
Ogni variabile decisionale è quindi collegata a un turno specifico e ci consente di stabilire quanti medici assegnare per ciascun turno.
#### Definizione del dominio delle varaibili
Essendo i medici un'unità fisica, è importante comunque che i valori assegnati alle varaibili siano numeri interi e positivi. non ha senso assegnare "mezzo medico" o "mezzi negativi", quindi le varaibili decisionali assumeranno solo valori interi e positivi (ad esmepio 0, 1, 2, 3, ecc). 
#### Funzione obiettivo
L'obiettivo del modello è minimizzare il numero totale di medici assegnati. Questo obiettivo viene espresso matematicamente attraverso una **funzione obiettivo**. La funzione obiettivo dipende dalle variabili decisionali e rappresenta il numero totale di medici assegnati a tutti i turni. Il modello cerca di trovare i valori delle variabili che minimizzano questa funzione, ovvero il numero complessivo di medici utilizzati.
#### Vincoli del problema
Oltre all'obiettivo, il modello deve rispettare i **vincoli** imposti, ovvero le condizioni minime di presenza dei medici in ogni fascia oraria. Questi vincoli assicurano che in ogni fascia ci sia almeno il numero minimo di medici richiesti. Il modello deve quindi trovare il numero di medici da assegnare a ciascun turno, rispettando queste condizioni e minimizzando il totale complessivo.
### Rappresentazione del modello
Una volta identificati gli elementi fondamentali (variabili decisionali, funzione obiettivo e vincoli), possiamo rappresentare il modello in una forma schematica che aiuti a visualizzare le relazioni tra le variabili e i vincoli imposti. La soluzione del modello ci fornirà quindi la migliore combinazione possibile di medici per turno, riducendo al minimo il numero totale di medici necessari e rispettando le condizioni richieste.
### Funzione obiettivo: minimizzare il numero di medici
La **funzione obiettivo** rappresenta il numero totale di medici assegnati ai vari turni. Il nostro obiettivo è trovare la configurazione che assegna il numero minimo di medici, minimizzando così la funzione obiettivo. In termini matematici, possiamo chiamare questa funzione **z**, dove z è una funzione delle decisioni prese per ogni turno.
### Rappresentazione della funzione obiettivo
La funzione obiettivo esprime il totale dei medici assegnati, ed è calcolata come la somma delle variabili che rappresentano il numero di medici assegnati a ciascun turno. Ad esempio, se $x_1​$, $x_2$​, $x_3$​, ecc., rappresentano i medici assegnati ai rispettivi turni, la funzione obiettivo sarà: $z = x_1 + x_2 + x_3 + ... + x_6$
Il nostro scopo è minimizzare $z$, ovvero trovare i valori di $x_1, x_2, ..., x_6$ che riducono al minimo il numero totale di medici. 
#### Vincoli: condizioni da rispettare
Oltre a minimizzare il numero di medici, dobbiamo rispettare una serie di **vincoli**, ossia le condizioni imposte dal problema. I vincoli indicano il numero minimo di medici necessari per coprire ogni fascia oraria. Ad esempio:
- Nella fascia 1 devono essere presenti almeno 6 medici.
- Nella fascia 2, almeno 9 medici.
- E così via per le altre fasce orarie.
Questi vincoli vengono espressi matematicamente utilizzando le variabili $x_1, x_2, x_3$ e così via. Ad esempio, se la fascia 1 è coperta dai medici assegnati nei turni 1 e 2, il vincolo sarà: $x_1+x_2 ≥ 6$ 
Allo stesso modo, per la fascia 2, che potrebbe essere coperta dai turni 2 e 3, il vincolo sarà: $x_1+x_2 ≥ 9$ 
#### Risolvere il modelo: minimizzare la funzione e rispettare i vincoli
Il modello che stiamo costruendo ci permette di trovare la combinazione ottimale di medici assegnati a ciascun turno, rispettando così tutti i vincoli imposti. 
In particolare, dobbiamo trovare i valroi delle variabili $x_1, x_2, ..., x_6$ che soddisfano simultaneamente tutti i vincoli e che minimizzino la funzione obiettivo $z$
Formalmente, questo si scrive come: $min_z = x_1 + x_2 + x_3 + ... + x_6$.
Il tutto viene soggetto ai vincoli:
- $x_1+x_2 ≥ 6$ 
- $x_1+x_2 ≥ 9$ 
- $x_1+x_2 ≥ 14$ 
- $x_1+x_2 ≥ 9$ 
- $x_1+x_2 ≥ 11$ 
- $x_1+x_2+x_3+...+x_6 ≥ 0$ 
In questo caso, la funzione $z$ è lineare, così come i vincoli, il che rende questo un problema di "prgrammazione lineare"
#### Programmazione lineare
La programmazione lineare è una tecnica utilizzata per ottimizzare una funzione obiettivo (minimizzarla o massimizzarla) soggetta a vincoli lineari. In questo caso, tutti i vincoli e la funzione obiettivo sono lineari, il che semplifica notevolmente il problema e ci permette di utilizzare strumenti di ottimizzazione noti.
#### Riepilogo della struttura del modello
In sintesi, il modello è composto da:
- **Funzione obiettivo**: Minimizzare il numero totale di medici assegnati, rappresentato dalla somma delle variabili $x_1, x_2, x_3, ..., x_6$​.
- **Vincoli**: Garantire che in ogni fascia oraria sia rispettato il numero minimo di medici necessari, espressi con relazioni lineari.
- **Variabili decisionali**: $x_1, x_2, x_3, ..., x_6$​, che rappresentano i medici assegnati a ciascun turno e devono essere numeri interi e non negativi.
Questo tipo di modello è tipico della **programmazione lineare** e ci consente di risolvere problemi decisionali complessi in modo efficiente.
### Modello lineare: funzioni e struttura
In questo contesto, ci troviamo a lavorare con modelli lineari, in cui non compaiono funzioni compelsse come potenze, logaritmi o funzioni trigonometriche (seno, coseno, tangente). Le equazioni sono costituiti solo da "oggetti lineari", e tutte le varaibili sono intere, sato che rappresentino quantità fisiche come il numero di medici. In particolare, stiamo costruendo un modello di "programmazione lineare intera", che si basa su funzioni lienari e vincoli che dipendono da variabili decisionali. 
#### Rappresentazione generale del modello
Il modello si può scrivere in una forma "generale" attraverso una serie di espressioni matematiche:
- Funzioni obiettivo: minimizzare $z$, dove $z = C^Tx$, rappresenta il numero totale di medici assegnati
- Vincoli: $Ax ≥ b$, dove $A$ è una matrice di vincoli, $x$ è un vettore delle variabili decisionali, e $b$ è un vettore che contiene i valori minimi necessari. 
In questa forma, $x$ è un vettore a "n dimensioni", che rappresenta le variabili decisionali, mentre $A$ è una      matrice m x n, che definisci i vincoli del problema. 
#### Applicazioni del modello di turni
Nel caso specifico, il vettore $x$ rappresenta le decisioni su quanti medici assegnare a ciascun turno:
$x = \begin{pmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \\ x_5 \\ x_6 \end{pmatrix}$. 
Dove $x_1$ è il numero di medici assegnati al turno 1, $x_2$ al turno 2, e così via. 
Il vettore $c$, che definisce il coefficiente moltiplicativo per ogni variabile, è costituito da:
$c = \begin{pmatrix} c_1 \\ c_2 \\ c_3 \\ c_4 \\ c_5 \\ c_6 \end{pmatrix}$
Questi coefficienti, nel nostro caso, sono pari a 1, dato che stiamo minimizzando il numero totale di medici. 
#### Vincoli e matrice $A$
Il vettore $b$ rappresenta i requisiti minimi di perosnale per ciascuna fascia oraria. 
Ad esempio, il primo vincolo potrebbe indicare che nella fascia 1 servono almeno 6 medici, e questo viene espresso con: $x_1 + x_2 ≥ 6$. 
In generale, ogni vincolo viene rappresentato come somma di varaibili decisionali corrispondenti ai turni che coprono quella fascia oraria. La matrice $A$ raccoglie tutti questi vincoli in forma strutturata, ad esempio:
$A = \begin{pmatrix} 1 & 1 & 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 & 1 \end{pmatrix}$
### Funzione obiettivo e vincoli
La funzione obiettivo da minimizzare è: $z = x_1 + x_2 + x_3 + ... + x_6$ che rappresenta il totale di medici assegnati. 
I vincoli garantiscono inoltre che il numero minimo di medici sia rispettato in ciascuna fascia oraria. Ogni fascia ha un numero minimo di medici richiesto, e questo condizioni si esprimono attraverso diseguaglianze. Ad esempio:
#### Fascia 1: 
$x_1 + x_2 \geq 6$ 
#### Fascia 2: 
$x_2 + x_3 \geq 9$
#### Fascia 3: 
$x_3 + x_4 \geq 14$ 
#### Fascia 4: 
$x_4 + x_5 \geq 9$ 
#### Fascia 5: 
$x_5 + x_6 \geq 11$
#### Fascia 6
$x_6 + x_1 \geq 8$
## Sintesi del modello
Per costruire e risolvere questo modello, abbiamo bisogno di fornire i **dati** $A$, $b$ e $c$, che definiscono la struttura del problema. Questi rappresentano:
- **$A$**: la matrice dei vincoli,
- $b$: il vettore dei requisiti minimi,
- $c$: i coefficienti della funzione obiettivo.
La risoluzione di questo modello lineare ci permetterà di trovare il numero ottimale di medici da assegnare a ciascun turno, minimizzando il totale e rispettando i vincoli di ogni fascia oraria.
