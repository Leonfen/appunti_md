# Contesto produttivo del problema
Un'azienda farmaceutica produce e vende tre tipi di dolcificanti. Ogni unità di dolcificante richiede una quantità precisa di tempo di lavoro per essere prodotta. Il tempo di lavoro a disposizione complessivamente è di 40 ore. Tuttavia, vi è una particolarità: per produrre il dolcificante B è necessario utilizzare il dolcificante A come componente, mentre per produrre il dolcificante C è necessario il dolcificante B. In altre parole, la produzione di ciascun dolcificante dipende da quella dei precedenti. Le unità di A e B utilizzate come componenti non possono essere vendute sul mercato, e parte della produzione viene destinata a questo scopo.
## Tempi di produzione
La produzione di un'unità di dolcificante A richiede 4 ore di lavoro, mentre la produzione di una singola unità di dolcificante B richiede 2 ore. Inoltre, per produrre un'unità di B sono necessarie 2 unità di A. Analogamente, per produrre un'unità di C è necessaria un'unità di B. Questi dati sono essenziali per comprendere come gestire le risorse lavorative in modo ottimale.
## Obiettivo: massimizzare il ricavo
Obiettivo del modello di ottimizzazione è di massimizzare il ricavo totale derivante dalla vendita dei dolcificanti. Il ricavo totale dipende dalla quantità di dolcificanti venduti e dal prezzo di vendita unitario di ciascuno. Tuttavia, per massimizzare questo ricavo è necessario prendere decisioni basate sulle risorse disponibili, in particolare il tempo di laborazione e sulla produzione necessaria per soddisfare sia la domanda di mercato che i vincoli produttivi interni. 
## Identificazioni delle variabili decisionali
In un modello di ottimizzazione, le decisioni da prendere riguardano variabili che il decisore può controllare direttamenet, in questo caso le quantità di dolcificanti da produrre. Le variabili decisionali determinano sia l'obiettivo che i vincoli. Il decisore dovrà allora identificare il numero di unità di ciascun dolcificante (A, B e C) da produrre, considerando i limiti di tempo e la necessità di utilizzare una parte dell produzione come arteria prima per gli altri dolcificanti. 
### Funzione obiettivo e vincoli 
La funzione obiettivo è quella di massimizzare il ricavo totale della vendita dei dolcificanti. I vincoli sono dati dalle risorse limitate, in particolare le 40 ore di lavoro disponibili, e dalla necessità di utilizzare una parte della produzione di a e B come materia prima per proudurre B e C. La sfida è bilanciare queste esigenze in modo che il cavo complessivo sia il più alto possibile 
### Vendita e produzione
In molti casi, si assume che la quantità venduta corrisponda a quella prodotta. Una volta stabilito questo punto, si passa alla descrizione delle decisioni da prendere. Tali decisioni vengono prima identificate a livello concettuale e poi formalizzate matematicamente. L'azienda deve determinare le quantità di dolcificanti da produrre, che poi verranno messe in vendita.
### Rappresentazione matematica
Dopo aver chiarito i passaggi descrittivi delle decisioni, si procede con la rappresentazione matematica. Questo processo consente di tradurre le decisioni in termini numerici, rendendo possibile l'analisi e l'ottimizzazione delle risorse disponibili. Tuttavia, ci sono difficoltà legate alla definizione delle unità di misura, poiché non sempre è chiaro se si stia parlando di pezzi, confezioni, o altre unità.
### Relazione fra le risorse e processo produzione
Nel processo di produzione dei dolcificanti, ci sono legami funzionali che indicano la necessità di utilizzare determinate quantità di un prodotto per realizzarne altri. Ad esempio, per produrre il dolcificante B, sono necessarie due unità del dolcificante A. Inoltre, la produzione di B richiede un tempo di lavorazione che si somma a quello necessario per A, complicando ulteriormente il calcolo delle ore totali necessarie per il processo produttivo.
### Esercizi e considerazioni
Alcuni esercizi servono a forzare situazioni particolari per far comprendere meglio la gestione delle risorse. Nel caso descritto, per produrre il dolcificante C, è necessaria un'unità di B, che a sua volta richiede unità di A. Questo implica che per calcolare il tempo totale di produzione, bisogna tenere conto delle relazioni tra i diversi prodotti. Tuttavia, la descrizione del problema non sempre fornisce informazioni complete sul processo di lavorazione, rendendo difficile risolvere il problema in modo preciso.
### Ipotesi e limitazioni
Nel contesto di questi esercizi, è spesso necessario fare delle ipotesi, come ad esempio supporre che le unità di A, B e C siano differenti in termini di grandezza o peso. Queste ipotesi aiutano a gestire il problema, anche se i numeri utilizzati possono essere inventati e portare a risultati inconsistenti. Lo scopo di questi esempi è quello di illustrare come gestire risorse e prendere decisioni, anche in situazioni semplificate o non perfettamente realistiche.
### Allocazione delle risorse 
Il vero obiettivo dell'esercizio è mostrare come allocare risorse limitate, come il tempo di lavoro o i materiali, di modo da ottimizzare la produzione. Nel caso della produzione dei dolcificanti, le risorse principali sono il tempo di lavorazione ei materiali. Per fare un parallelo con la gestione di un ospedale, quando si gestiscono le sale operatorie, la risorsa principale è il tempo di utilizzo della sala, non tanto la sala stessa ol il personale. 
#### Gestione delle risorse disponibili
L'allocazione delle risorse implica la gestioen di una quantità totale disponibili. Ad esmepio, se si devono allocare diverse risorse economiche, si dispone di un budget da gestire (come 100 euro), e bisogna anche decidere come distribuirli. In questo caso, la risorsa disponibile è il tempo di lavoro, con un totale di 40 ore che devono essere distribuite per la produzione dei dolcificanti. 
#### Orizzonte temporale e risorse disponibili
Spesso, all'interno di un problema di ottimizzazione, è necessario considerare un orizzonte temporale specifico, come il giorno, la settimana o il mese, ma in questo caso non è stato definito. Abbiamo però a disposizione 40 ore totali, che devono essere distribuite per produrre le unità di dolcificanti A, B e C. Anche se il tempo totale è chiaro, manca anche l'indicazione della quantità di risorse materiali, come A e B, che possono essere utilizzate come delle materie prime. 
### Risorse variabili 
Poichè la quantità di risorse A e B disponibili non è specificata, queste diventano variabili del problema. In altre parole, la quantità di materia prima utilizzata (A e B) per la produzione è una variabile che sarà determinata una volta risolto il modello. 
Queste risorse variabili devono essere gestite all'interno del calcolo per capire quanto prodotto sarà venduto e quanto sarà utilizzato come materia prima per la produzione successiva. 
#### Decisioni sulla quantità
Le variabili utilizzate per rappresentare le quantità di dolcificante venduto e quelle utilizzate come materia prima sono indicate con $x$ e $y$, rispettivamente. Ad esempio, la quantità complessiva di dolcificante A prodotto sarà pari a $x_A + y_A$, dove $x_A$ rappresenta la quantità venduta e $y_A$ quella utilizzata come materia prima. Lo stesso vale comunque per il dolcificante B e C.
### Funzione obiettivo
L'obiettivo del modello è massimizzare il ricavo totale, assumendo una proporzionalità diretta fra le quantità vendute e il ricavo. La funzione obiettivo può essere espressa come:
$Z = 3x_A + 6.2x_B + 8.4x_C$ 
Dove il ricavo unitario per ogni dolcificante è dato da:
- 3 euro per ogni unità di dolcificante A venduta
- 6.2 euro per ogni unità di dolcificante B venduta
- 8.4 euro per ogni unità di dolcificante C venduta. 
Ad esempio, vendendo 3 unità di A, si ottiene un ricavo di 9 euro, vendendo 3 unità di B si ottengono 18.6 euro, e con 3 unità di C si ottengono 25.2 euro. 
#### Vincoli e allocazione delle risorse
L'allocazione delle risorse comporta dei vincoli che devono essere rispettati. In questo caso, il vincolo principale è il limite di 40 ore totali di lavoro a disposizione. Ogni tipo di dolcificante richiede una certa quantità di ore per essere prodotto:
- La produzione di un'unità A richiede 4 ore
- La produzione di un'unità di B richiede 2 ore
- La produzione di un'unità di C richiede una quantità variabile di A e B come materia prima, oltre che il tempo necessario alla lavorazione
Il totale del tempo impiegato per la produzione di A, B e C non può superare le 40 ore disponibili. Per esempio, se la produzione di due unità di A richiede 10 ore complessive, è necessario tenere conto di questo limite per evitare di superare le ore disponibili.
Nella risoluzione del problema, è necessario calcolare accuratamente il tempo totale di lavoro richiesto per ogni unità di prodotto, rispettando i vincoli imposti dalle risorse disponibili. La quantità di dolcificanti prodotta e venduta deve essere gestita in parallelo con la quantità di risorse utilizzata per la produzione interna. Attraverso questa pianificazione, si può massimizzare il ricavo totale, rispettando i limiti di tempo e materiali disponibili.
#### Quantità prodotta e materia prima utilizzata
La quantità complessiva di dolcificanti prodotta per ciascun tipo (A, B e C) è la osmma fra ciò che viene venduto e ciò che viene utilizzato come materia prima per la produzione di altri dolcificanti. Per esempio, la quantità di A complessivamente prodotta è data dalla somma fra la quantità venduta $x_A$ e la quantità utilizzata come materia prima $y_A$. Lo stesso vale per B, mentre per la C, la produzione coincide con la vendita, dato che C non viene utilizzato come materia prima. 
#### Consumo di tempo
Ogni dolcificante richiede quindi un certo numero di ore per essere prodotto:
- La produzione di unità di A richiede 4 ore
- La produzione di unità di B richiede 2 ore
- La produzione di un'unità di C richiede 3 ore
Il tempo totale per produrre queste unità non può superare le 40 ore a disposizione. Per esempio, se si producono due unità di A, due unità di B e due unità di C, il tempo complessivo richiesto sarà pari a 18 ore (8 ore per A, 4 ore per B, e 6 ore per C).
### Relazioni fra le materie prime
La produzione di B e C dipende direttamente dall’utilizzo di altre materie prime:
- Per produrre un'unità di B, sono necessarie due unità di A,
- Per produrre un'unità di C, è necessaria una unità di B.
Ciò implica che la produzione complessiva non è solo determinata dalle risorse temporali, ma anche dalla quantità di A e B utilizzata per produrre i rispettivi dolcificanti. Il modello deve quindi considerare l'allocazione di queste materie prime e le ore di lavoro impiegate.
### Uguaglianze e variabili
La gestione delle risorse può essere descritta tramite uguaglianze che definiscono le quantità di materie prime utilizzate. Per esempio:
- Se si produce un'unità di B, devono essere consumate due unità di A,
- Se si produce un'unità di C, deve essere consumata un'unità di B.
In questo contesto, le variabili $y_A$  e $y_B$ ​ rappresentano le quantità di A e B utilizzate come materie prime, e queste variabili influenzano direttamente la capacità produttiva del modello. Poiché non si conoscono a priori le quantità esatte di queste risorse, il modello determinerà tali quantità una volta risolto il problema.
#### Funzione obiettivo e vincoli
L'obiettivo del modello è massimizzare il ricavo totale, tenendo conto delle quantità vendute e delle risorse impiegate. Il modello impone vincoli come il limite massimo di 40 ore di lavoro disponibili e le quantità di materie prime necessarie per produrre ciascun dolcificante. Le uguaglianze e le variabili come $x_A$, $x_B$, $x_C$ (quantità vendute) e $y_A$, $y_B$ (quantità utilizzate come materia prima) permettono di formalizzare il problema. 
#### Allocazione ottimale delle risorse
Il modello finale determina come allocare in modo ottimale le risorse (tempo e materie prime) per massimizzare il ricavo totale. Per ogni unità di prodotto, occorre considerare sia il tempo di lavoro sia la quantità di materie prime impiegate. Una corretta allocazione permetterà di rispettare i vincoli del problema e ottenere il massimo ricavo possibile.
### Importanza della descrizione del problema
Quando si affronta la pianificazione e la gestione dei servizi sanitari, è fondamentale non concentrarsi immediatamente sulla soluzione del problema, ma piuttosto sulla sua descrizione. Questo processo iniziale richiede di problematizzare, ovvero mettere in evidenza le caratteristiche del problema in modo dettagliato e, a volte, in maniera non convenzionale. Non si tratta quindi di risolverlo subito, ma di definire chiaramente i parametri che lo costituiscono. 
#### La risorsa variabile
Nel caso specifico, la risorsa di riferimento è la materia prima indicata come "B". Questa risorsa, però, non è disponibile in quantità fissa; anzi, la quantità complessiva di risorse dipende da una variabile che viene determinata in base al modello utilizzato. Tale quantità dovrà essere definita in maniera puntuale attraverso un processo decisionale che si concretizzerà solo una volta risolto il modello. 
#### Modello di ottimizzazione e schema logico
Seguendo lo schema logico, possiamo dire che la struttura del modello descritta è chiara. Anche se alcune componenti possono sembrare variabili, il principio resta sempre lo stesso: per produrre una certa quantità di "B", sarà necessario impiegare una quantità ben definita di "A". Questo principio riflette una logica comune in cui le risorse impiegate per produrre un bene devono essere rispettate. Tuttavia, è importante sottolineare che in questa fase non è necessario risolvere il problema. 
Piuttosto, l'obiettivo è quello di costruire il modello che rappresenta più coerentemente la descrizione del problema. 
#### Fase di costruzione del modello
L'esercizio di costruzione del modello parte sempre dalla descrizione del problema e deve essere coerente con quest'ultima. Anche se il modello finale potrebbe non avere un significato pratico immediato: ciò che conta è la capacità di rappresentare correttamente il problema attraverso una codifica che porti a una soluzione. In questo processo, la quantità di risorse disponibili e utilizzate per produrre beni o servizi deve essere ben definita. 
#### Quantità disponibile ed utilizzata
Quando parliamo della risorsa "A", possiamo descriverla come $x_A$ (quantità disponibile alla vendita) più $y_A$ (quantità utilizzata). In pratica, la quantità disponibile di "A" corrisponde alla quantità che verrà effettivamente utilizzata per produrre un'unità di "B". La descrizione fa riferimento anche a un'ulteriore risorsa "C", che rappresenta invece un'altra parte coinvolta nella produzione. 
#### Produzione e distribuzione delle risorse
La quantità totale prodotta viene suddivisa in due parti:
1. Una destinata alla vendita
2. Una utilizzata come risorsa per la produzione. 
Questo meccanismo fa sì che le risorse disponibili siano variabili e che una parte del prodotto finale venga riutilizzata all'interno del ciclo produttivo, mentre l'altra venga distribuita sul mercato. 
#### Coefficienti tecnologici
I modelli di ottimizzazione impiegano quelli che vengono definiti "coefficienti tecnologici". Questi coefficienti rappresentano la quantità di risorse consumate per produrre un'unità di un determinato bene o servizio. In altre parole, essi descrivono l'efficienza con cui le risorse vengono utilizzate nel processo produttivo. Questi coefficienti fanno parte anche della matrice dei vincoli, che rappresenta la struttura sulla quale si basano le decisioni del modello. 
#### Quota unitaria di risorse consumate nella produzione
In un modello di produzione, la quota parte o unitaria di risorse consumate si riferisce alla quantità di risorse necessarie per produrre un'unità di un bene o servizio. Ad esempio, per produrre un'unità del bene "A" occorrono 4 ore di lavoro, per il bene "B" be servono 2, e per il bene "C" sono richieste 3 ore. Allo stesso modo, per produrre un'unità di "B" servono 2 unità di "A", mentre per un'unità di "C" sono necessarie 1 unità di "B". 
## Impianti di produzione e costi
Nella pianificazione produttiva, abbiamo due stabilimenti, "S1" e "S2". Nel primo impianto, ogni ora di lavorazione ha un costo di circa 50 euro, e nel secondo impianto, il costo per ora di lavorazione è pari a 75 euro. Ogni ora di lavoro produce una quantità specifica di prodotti: nel primo stabilimento, si producono 4 kg di "B" e 5 kg di "A", mentre nel secondo stabilimento i costi e le rese sono diversi.
### Domanda di produzione e vincoli
Per i tre farmaci in questione, c'è una richiesta giornaliera minima: almeno 90 kg di "A", 120 kg di "C", e 100 kg di "B". Questi quantitativi rappresentano il fabbisogno minimo da soddisfare per la giornata. Tuttavia, la produzione comporta anche la generazione di sostanze inquinanti. Per ogni kg di "A" prodotto, vengono generati 20 grammi di sostanze nocive, mentre per ogni kg di "B" e "C", si producono 10 grammi di sostanze inquinanti.
#### Restrizioni ambientali
Una legge nazionale sulla qualità ambientale stabilisce che non è possibile produrre più di 5kg di sostanze inquinanti al giorno. Questa quantità viene considerata come "vincolo nella pianificazione" e, quindi, è necessario tenerne conto nel modello. Dato che la produzione può essere continua, si devono formulare anche modelli di ottimizzazione lineare per gestire sia i costi, sia il rispetto dei limiti ambientali. 
#### Ottimizzazione dei costi di produzione
L'obiettivo principale del modello di pianificazione giornaliera è minimizzare i costi complessivi di produzione. Questo significa anche determinare quanto produrre di ogni farmaco (A, B, C) tenendo così conto delle capacità produttive degli impianti, dei costi di lavorazione e dei vincoli ambientali. L'unico dato di costo a nostra disposizione riguarda il costo per ora di lavorazione, quindi il modello deve cercare di ridurre al minimo questi costi. 
#### Scelte di produzione e decisioni nascoste
Nella pianificazione ottimale, è necessario stabilire le quantità di farmaco A, B e C da produrre, misurate in chilogrammi. Tuttavia, anche se queste decisioni sembrano evidenti, ci possono essere decisioni meno visibili che possono influenzare la formulazione del modello. Per esempio, anticipare la funzione obiettivo, in questo caso la minimizzazione dei costi totali, può facilitare la descrizione del modello.
#### Funzione obiettivo
La funzione obiettivo in questo modello è chiara: si tratta di minimizzare i costi totali di produzione. Il modello di ottimizzazione deve quindi tenere conto di tutte le risorse, le capacità produttive e i vincoli ambientali per ridurre al minimo i costi e massimizzare l'efficienza produttiva.
Abbiamo stabilito che la **funzione obiettivo z** è sempre una funzione delle decisioni da prendere. In questo caso, la funzione obiettivo deve essere una funzione lineare, dove i **costi** agiscono come coefficienti che moltiplicano le variabili decisionali, rappresentate dalle quantità di ore di lavoro impiegate nei due stabilimenti. Abbiamo due coefficienti di costo: 50 e 75, corrispondenti al costo di un'ora di lavoro nello stabilimento S1 e S2, rispettivamente. Questi coefficienti vanno moltiplicati per le ore di lavorazione decise per ciascun stabilimento.
#### Produzione e ore di lavorazione
Le quantità di farmaci prodotti (A, B e C) non sono determinate direttamente, ma implicitamente dalle ore di lavoro negli stabilimenti. Se, ad esempio, lo stabilimento S1 lavora 10 ore, può produrre 30 kg di A, 20 kg di B, o 30 kg di C. Pertanto, la decisione effettiva consiste nel determinare quante ore devono lavorare i due stabilimenti (S1 e S2) per soddisfare la domanda giornaliera di farmaci.
#### Variabili decisionali
Invece di concentrarci sulle quantità di farmaci da produrre, dobbiamo decidere quante ore far lavorare gli stabilimenti. Quindi, definiamo due variabili decisionali:
- **$x_1$**: numero di ore di lavoro per lo stabilimento S1
- $x_2$: numero di ore di lavoro per lo stabilimento S2
Queste decisioni ci permettono di determinare implicitamente la quantità prodotta di A, B, e C, assumendo che vi sia una proporzionalità diretta tra ore lavorate e quantità prodotte.
#### Funzioni obiettivo e vincoli
La funzione obiettivo è quella di minimizzare i costi complessivi di produzione. Pertanto, la funzione obiettivo sarà:
$z = 50x_1 + 75x_2$ 
Qui, $50x_1$ rappresenta il costo del lavoro per lo stabilimento S1 e $75x_2$ quello per S2. Ad esempio, se lo stabilimento S1 lavora per un'ora, il costo sarà 50 euro, mentre se lavora per 2 ore, il costo sarà 100 euro e così via. 
#### Vincoli di produzione
Per soddisfare la domanda giornaliera, dobbiamo anche garantire che la produzione di ogni farmaco sia sufficiente. Ad esempio, per produrre almeno 90kg di A, se facciamo lavorare lo stabilimento S1 per 1 ora, produrremo 3kg di A, mentre lo stabilimento S2 produrrà 4kg di A per ogni ora di lavoro. Il vingolo di produzione per A sarà quindi
$3x_1 + 4x_2 \geq 90$ 
Analogamente, i vincoli per B e C saranno definiti allo stesso modo, basandosi sulla capacità produttiva di ciascun stabilimento. 
#### Vincoli ambientali
La produzione di farmaci genera sostanze inquinanti. Ogni kg di A prodotto genera 20 grammi di sostanze inquinanti, mentre ogni kg di B e C ne genera 10 grammi. La legge impone un limite massimo di 5 kg (5000 grammi) di sostanze inquinanti prodotte giornalmente. Pertanto, dobbiamo formulare un vincolo che tenga conto delle emissioni prodotte da ciascuna ora di lavoro negli stabilimenti.
Per esempio, se lo stabilimento S1 produce 3kg di A per ogni ora di lavoro, esso genererà 60 grammi di sostanze inquinanti. Di conseguenza, il vincolo per il rispetto delle emissioni sarà:
$40x_1 + 40x_2 \leq 5000$ 
##### Struttura dati del modello di ottimizzazione
Quando si estraggono le strutture dati necessarie per formulare un modello di ottimizzazione, ci si basa su un formato standardizzato. In questo caso, si stanno definendo le variabili chiave e loro rispettivi ruoli all'interno del modello. La variabile $x$ è un vettore composto da $n$ componenti, mentre $C$ e $b$ sono anch'essi vettori di $n$ componenti. La variabile $d$ è invece uno scalare, mentre la matrice $A$ è una matrice di dimensioni $m * n$. 
#### Definizione delle variabili e vincoli
Nella costruzione del modello, il vettore $C$ contiene i coefficienti associati ai costi delle decisioni. In questo caso, $C$ sarà: $C = [50, 75]$. 
Dove 50 e 75 rappresentano i costi di un'ora di lavoro per gli stabilimenti S1 e S2 rispettivamente. 
Il vettore $b$, invece, contiene i termini relativi ai vincoli di produzione e alle limitazioni imposte dall'inquinamento:
$b = [90, 100, 120, 5000, 24, 24]$
Questi valori indicano i minimi di produzione richiesti per ciascun farmaco e il limite massimo di emissioni inquinanti (5k grammi). 
#### Coerenza nei vincoli e nella matrice
E' fondamentale mantenere coerenza nelle diseguaglianze e nei dati rappresentati. Se da un lato della diseguaglianza abbiamo una quantità, anche dall'altro lato dobbiamo avere una rappresentazione corrispondente. Questo principio vale anche per tutti quanti i vincoli inseriti nel modello. 
La matrice $A$ che rappresenta i coefficienti delle variabili in relazione ai vincoli di produzione e inquinamento sarà la seguente.

| Vincolo             | $x_1$​ | $x_2$​ |
| ------------------- | ------ | ------ |
| $3x1+4x2 ​≥90$      | 3      | 4      |
| $2x1+4x2≥ 100$      | 2      | 4      |
| $3x1+5x2≥120$       | 3      | 5      |
| $40x1+40x2≤5000$    | 40     | 40     |
| $110x1+170x2​≤5000$ | 110    | 170    |
| $x1≤24$             | 1      | 0      |
| $x2≤24$             | 0      | 1      |
Questa matrice rappresenta i vincoli di produzione e di emissioni inquinanti, collegando il numero di ore lavorative degli stabilimenti alle quantità di farmaci prodotti e ai limiti ambientali.
#### Vincoli per le ore di lavoro
Un esempio di vincolo sulle ore di lavoro è espresso come segue:
- $x_1 \leq 24$: il numero di ore di lavoro nello stabilimento S1 non può superare le 24 ore giornaliere
- $x_2 \leq 24$: lo stesso vale per lo stabilimento S2
Questi vincoli assicurano che entrambi gli stabilimenti rispettino il limite di ore lavorative giornaliere.
#### Risoluzione del modello
Per risolvere questo modello utilizzando un software di ottimizzazione, è necessario fornire queste strutture dati come input al sistema. Le dimensioni delle strutture (vettori e matrici) devono essere coerenti e i coefficienti devono essere inseriti nelle posizioni corrette. Solo in questo modo sarà possibile ottenere una soluzione valida e ottimale per il problema in esame.