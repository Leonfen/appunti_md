
# Raggruppamento e caratteristiche
Il raggruppamento, composto da celle adiacenti, è un elemento fondamentale nelle architetture di calcolo. Questo insieme di celle può infatti contenere 0 o più elementi e deve seguire due criteri chiave:
- Contenere solo celle adiacenti
- Numero di celle eguale a potenza di 2. 
## Inclusione dei valori indifferenti nei raggruppamenti
Nei raggruppamenti di 0 o 1, è possibile includere valori indifferenti, cioè valori derivanti da funzioni non complete, che non specificano quindi l'output per tutti gli input. 
Questo significa che è possibile creare raggruppamenti di 0 che contengono valori indifferenti o raggruppamenti di 1 che fanno lo stesso. 
Tuttavia, non è possibile raggruppare sia 0 che 1 assieme. 
### Estrazione della formula più valente per un raggruppamento
Per estrarre la formula più valente da un raggruppamento, identifichiamo il massimo valente e, successviamente, otteniamo un indicante primo o indicato primo, a seconda del caso. Poi, consideriamo le variabili che non cambiano di valore nel raggruppamento e le prendiamo, dirette o negate, in base 0 o 1. 
### Coperture come insieme di raggruppamenti rettangolari
La copertura è un insieme di raggruppamenti rettangolari identificati su mappa. 
Questi raggruppamenti devono racchiudere tutte le celle contenenti 1 se stiamo lavorando su 1, o tutte le celle contenenti 0 se stiamo lavorando con 0. 
In pratica, le coperture servono a identnficare le espressioni che descrivono in modo completo la funzione raprpesentata su mappa
#### Copertura minima come obiettivo principale. 
L'obiettivo principale è quindi trovare una copertura minima, cioè il minor numero possibili di raggruppamenti di dimensione massima possibile. 
Una copertura minima è costituita da raggruppamenti rettangolari di dimensione minima che definiscono in modo efficace la funzione rappresentata dalla mappa. 
#### Esempio 
Tramite questo esempio partico si illustra come vengano identificati i raggruppamenti della mappa di Karnaugh per quattro variabili, tenendo conto delle condizioni di indifferenza. 
Le condizioni di indifferenza rappresentano i casi in cui l'output non è specificato, rendendo allora la variabile indipendente da quella condizione. 
### Raggruppamenti massimi
Un raggruppamento massimo è un insieme di celle che non può essere ulteriormente espanso senza violare le regole. 
La dimensione di questi raggruppamenti deve essere una potenza di due (ad esempio 2, 4, 8). Tuttavia, è importante notare che le celle adiacenti includono anche quelle nella stessa riga, e questo influisce sul riconoscimento dei raggruppamenti massimi. 
#### Conseguenze dell'errore nell'identificazione
Se i raggruppamenti non vengono identificati correttamente come massimi, possono comportare l'inclusione di implicanti non minimi nelle espressioni. Gli implicanti non minimi sono più complessi e richiedono un numero maggiore di variabili, aumentando la complessità delle espressioni e dei circuiti associati
#### Importanza dell'ottimizzazione delle coperture
L'obiettivo principale è ottenere coperture minimi, ovvero il minor numero possibile di raggruppamenti di dimensione massima. L'approccio minimizza la complessità delle espressioni e dei circuiti, rendendo il sistema più efficiente. 
#### Esempio di ottimizzazione delle espressioni
Un esempio illustra come l'identificazione ottimale dei raggruppamenti può portare a un minor numero di coperture, e di conseguenza, a espressioni più efficienti. In questo esempio, tre raggrupapmenti sono sufficienti quindi per copreire tutti gli "1", nella mappa, mentre quattro coperture creano un dispendio di variabili e operazioni inutili.
#### Raggruppamenti massimi
Un raggruppamento massimo è un insieme di celle che non può essere ulteriormente espanso senza violare le regole, e la sua dimensione deve essere una potenza di due. Le celle adiacenti includono anche quelle nella stessa riga. L'errore nell'identificazione dei raggruppamenti può portare quindi a implicanti non minimi nelle espressioni. 
#### Ottimizzazione delle coperture. 
L'obiettivo principale è ottenere coperture minime, ovvero il minor numero di raggruppamenti di dimensione massima necessaria per coprire la mappa. Questo riduce quindi la complessità delle espressioni e circuiti
#### Forme di espressioni
E' importante che in una stessa mappa si deve considerare o la somma di prodotti, o i prodotti di somma per lavorare; ma non entrambe allo stesso tempo. Per questo è bene scegliere, per faiclitare l'esercizio, uan delle due tecniche per cercare le espressioni minime equivanlenti
#### Esempi di ottimizzazione
Un esempio mostra com identificare diversi raggruppamenti equivalenti per la stessa mappa, risutalndo quindi in diverse espressioni minime. 
Le coperture minime sono anche essenziali così da garantire che il cirucito sia il più efficiente possibile
#### Raggruappmenti speciali
In alcuni casi, come quando una mappa ha solo "1" o valori costanti, l'espressione risultante può anche essere una funzione identità. 
Questo significa che la funzione restituisce sempre "1", indipendentemente dagli input. 
#### Raggruppamenti massimi e forma canonica
Un raggruppamento massimo è un insieme di celle adiacenti, e l'obiettivo è identificare questi raggruppamenti così da ottenere espressioni minime. 
In alcuni casi, quando non è quidni possibile identificare raggruppamenti di dimensione maggiore di 1, l'espressione risultante sarà la forma canonica, simile a quella ottenuta tramite tabella di verità. 
#### Ruolo della mappa di Karnaugh
La mappa di Karnaugh è uno strumento prezioso per l'ottimizzazione delle espresisoni, però non è sempre utile. Quando si identificano solo raggruppamenti unitari, l'espressione sarà equivalente alla forma canonica. 
La scleta di quando utilizzare la mappa di Karnaugh dipende dalla complessità dell'epsressione e dalla presenza di raggruppamenti. 
#### Scleta fra forme prodotti di somma e somma di prodotti
Nel processo di ottimizzazione, è possibiel scegliere fra le forme di somme di prodotti e prodotti di somme. 
La scelta, in realtà, dipende dalla presenza di zeri o uno nella mappa. 
Quando ci sono quindi più zeri, la ofrma prodotti di somma potrebbe essere preferibile, riducendo il numero stesso di termini. 
Al contrario, la forma somma di prodotti potrebbe essere la scelta giusta quando ci sono più uno nella mappa.
#### Esempio pratico
Un esempio pratico illustra la differenza nell'uso della somma di prodotti e nei prodotti di somma. 
Entrambe le ofrme portano alla stessa espresisone minima, ma il modo in cui si identificano i raggruppamenti differisce. L'importante è quindi ottenere un'espressione minima più efficiente per la progettazione del circuito. 
### Strategie per identificare le espressioni minime con mappa di Karnaugh
Il processo di identificazione attraverso le mappe di Karnaugh richiede una strategia ben definita
#### Definire l'obiettivo
Prima di tutto, si deve decidere se lavorare sulle celle che contengono 1 o quelle che contengono 0. E' infatti essenziale determinare se si desideri ottenere un'espressione di somma di prodotti o prodotti di somma. 
#### Identificare raggruppamenti massimi
Il secondo passo consiste nell'individuare i raggruppamenti massimi fra le celle che vogliamo coprire. 
Si inizia con le celle che possono essere racchiuse in un singolo raggruppamento. 
Questi possono essere quindi identificati utilizzando anche valori indifferneti nei ritorni. 
Creiamo allora un raggruppamento di dimensione massima che include anche queste celle. 
#### Ripetizione del passo 2
Si continua allora a cercare altre celle che possono essere coperte in un solo raggruppamento. Identifichiamo allora i raggruppamenti successivi in modo simile a quanto fatto in precedenza. Questi raggruppamenti costituiranno allora le parti dell'espressione finale. 
#### Coprire le celle rimanenti
Infine, dobbiamo decidere come coprire le celle rimanenti che non sono state incluse nei raggruppamenti identificati. Qui si deve infatti fare attenzione alle condizioni di indifferenza e scegliere il raggruppamenti che fornisce l'espressione più compatta. 
#### Esempio pratico
Nle''esempio fornito, si è quindi seguito i passi per identificare l'espressione minima utilizzando la mappa di Karnaugh. Abbiamo quindi creato raggruppamenti massimi, scleto l'obiettivo di lavorare sui "1", e, alla fine, ottenuto un'espressione compatta che rappresenta la funzione. 
In questo modo è possibile quindi identificare le espressioni minime in modo efficiente utilizzato la mappa di Karnagh. 
### Analisi di un encoder con mappa di Karnaugh
Ricordiamo come gli encoder siano circuiti combinatori utilizzati per convertire le posizioni di input in codice binario
#### Caratteristiche degli encoder
Gli encoder ricevono input in cui solo una linea ha un valore 1 e tutte le altre hanno invece valore 0. L'obiettivo dell'encoder è convertire questa posizione in un codice binario. Ci sono infatti più input possibili rispetto agli output, si verificano quindi valori indifferenti quando più di un'input ha il valore 1. 
#### Combinazioni valide
- Se tutte le linee di input sono a 0, l'output è indeterminato
- Se solo una linea di input ha invece valore 1, l'output è una codifica binaria corrispondente a quella posizione. 
#### Gestione delle condizioni di indifferenza
Quando più di un'input ha un valore 1, l'output è indeterminato, poichè non è specificato quale delle due linee attivate dovrebbe avere la precedenza. Questa situazione è considerata indifferente, poichè è improbabile che si verifichi nell'uso reale. Il circuito produrrà anche un valore valido in questo caso, anche se l'input non è previsto. 
#### Mappe di Karnaugh equivalenti
Le mappe di Karnaugh sono strumenti utili per rappresentare le funzioni di output degli encoder. In questo caso, ci sono due mappe: una per l'output 0 e una per l'output 1.
Ogni mappa, inoltre, rappresenta le combinazioni possibili delle variabili di input, che possono essere disposte in ordine diverso a seconda delle necessità. 
Gli encoder rappresentano quindi un'applicazione pratica delle mappe di Karanugh nell'ambito delle architetture. 
La gestione delle condizioni di indifferenza è però essenziale per garantire che il circuito produca output validi in tutte le situazioni. 
##### Definizione delle variabili di input
L'encoder a tre bit ricordiamo avere tre diverse variabili di input: x0, x1, x2. Queste variabili rappresentano la posizione di input, con una sola variabile che vale 1 alla volta, mentre le altre due sono a 0. 
##### Fase 1: creazione delle mappe di Karnaugh
Iniziamo creando due diverse mappe di Karanugh, una per ciascun valore di output (y0 e y1). 
Dobbiamo quindi numerare tutte le combinazioni possibili delle varaibili di input (0, 1, 2) per determinare i valori corrispondenti. 
###### Applicazione della regola della distanza di Hamming:
Per compilare le mappe, applichiamo la regola della distanza di Hamming. Questo significa che identifichiamo le combinazioni delle variabili in cui il numero di bit differenti è minimo fra due righe o colonne
##### Fase 2: riempimento delle mappe
Assegniamo quindi valori alle caselle delle mappe in base alle combinazioni delle variabili di input e ai risultati dell'output.
Utilizziamo 0 per rappresentare quindi il valore 0 e 1 per rappresentare invece il valore 1 nelle celle corrispondenti. 
##### Fase 3: identificazione dei raggruppamenti
Ora dobbiamo invece identificare i raggruppamenti nelle mappe. Ci si concentra su un tipo di espressione (come la somma di prodotti). Identifichiamo allora gruppi di 1 nelle mappe che possono essere combinate così da semplificare le espressioni
##### Scrittura delle espressioni per le uscite
Ora, utilizzando i raggruppamenti identificati, scrivimoa le espressioni per y0 e y1 in base alle variabili di input. 
##### Implementazione del circuito
Per implementare il circuito, disegniamo un diagramma con tre ingressi (x0, x1, x2) e due porte OR per calcolare y0 e y1. Collegando quindi i fili in base alle espressioni identificate, otteniamo un circuito funzionante per l'encoder. 
##### Considerazioni sulle varaibili indifferenti
Le variabili indifferenti, in questo caso x2, non sono costantemente 1 o 0, ma possono variare in base ai dati di input. Ciò significa che il circuito deve essere in grado di gestire queste variabili indifferenti e produrre risultati corretti in entrambi i casi. 
### Componenti adder nell'architettura di calcolo
Da notare sono le componenti di half adder e full adder, fondamentali per le operazioni di somma nei numeri binari
#### Definizione dei componenti adder
Le componenti adder sono utilizzate nei circuiti addizionali per sommare numeri binari a più cifre. Esistono due tipi principali di componneti adder:
- Full adder
- Half adder
Entrambi i componenti contribuiscono alla somma di due cifre binarie, ma differiscono per il trattamento del riporto precedente
#### Full adder
Il full adder è un componente adder che tiene conto del riporto precedente quando somma due cifre binarie. Questo significa che se l'addizione delle due cifre produce un riporto precedente (carry-in), il full adder considera questo valore nella somma. 
Esso ha infatti un'uscita che rappresenta la somma delle cifre e un'altra che rappresenta invece il riporto successivo
##### Tabella di verità 
La tabella di verità del full adder mostra come l'uscita è determinata in base alle due cifre di input e al riporot precedente. Il full adder tiene quindi conto delle combinazioni di valori delle variabili di input, così da determinare l'uscita corretta. 
#### Half adder
L'half adder, invece, non considera il ripoto precedente nella somma. 
Il componente viene quindi utilizzato qunado non vi è riporto precedente da considerare. Non per caso esso ha una sola uscita, che rappresenta la somma delle cifre. 
#### Utilizzo dei componenti adder
I componenti adder vengono utilizzati in circuiti addizionali così da sommare numeri binari a più cifre. La scelta fra full adder e half adder dipende unicamente dalla presenza o assenza di un riporto precedente. Quando ci sono numeri binari a somma, si utilizza il full adder, ma quando l'addizione coinvolge solo due cire senza un riporto precedente, si usa l'half adder. 
#### Porta XOR
La porta logica XOR (Exclusive OR) è un componente fondamentale nella logica booleana e nell'elettronica digitale. Essa è rappresentata dal simbolo "⊕" o "XOR" ed è utilizzata per effettuare operazioni di confronto tra due valori booleani o bit (0 o 1). La porta XOR ha due ingressi e un'uscita ed è definita dalla seguente tavola di verità:

|Ingresso A|Ingresso B|Uscita (A ⊕ B)|
|---|---|---|
|0|0|0|
|0|1|1|
|1|0|1|
|1|1|0|

Ora, spieghiamo i diversi casi:

1. Quando entrambi gli ingressi sono 0 (A = 0 e B = 0), l'uscita è 0. Questo rappresenta un caso di "nessuna esclusione" o di "uguaglianza", in quanto entrambi gli ingressi sono uguali.
2. Quando uno dei due ingressi è 1 (A = 0 e B = 1 o A = 1 e B = 0), l'uscita è 1. Questo rappresenta un caso di "esclusione", in cui uno dei due ingressi è diverso dall'altro.
3. Quando entrambi gli ingressi sono 1 (A = 1 e B = 1), l'uscita è 0. Questo rappresenta nuovamente un caso di "nessuna esclusione", poiché entrambi gli ingressi sono uguali.
La porta XOR è spesso utilizzata in vari contesti, inclusi circuiti logici, crittografia e comunicazioni. Ad esempio, può essere utilizzata per confrontare due segnali e rilevare quando sono diversi (uscita 1) o uguali (uscita 0). In crittografia, il XOR è utilizzato per cifrare e decifrare i dati. È un'operazione molto versatile e fondamentale nell'ambito dell'elaborazione digitale dell'informazione.