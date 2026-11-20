# Operazioni bitwise e maschere di bit
![[Pasted image 20240107181826.png]]
Quando trattiamo sequenze di bit per rappresentare gli oggetti, dobbiamo spesso eseguire le operazioni "bitwise", operazioni cioè che lavorano bit per bit. Le operazioni bitwise, in generale, richiedono l'uso di maschere di bit: sequenze di bit con alcuni bit impostati a 1 e altri a 0, a seconda della loro funzione e necessità. 
## AND bitwise
Per sempio, l'operazione AND bitwise tra due sequenze di bit restituisce una nuova sequenza di bit della stessa lunghezza delle due sequenze d'input. In questa nuova sequenza, ogni bit è risultato dell'operazione AND fra i bit corrispondenti alle sequenze d'input. Ad esempio, se abbiamo uno 0 in una posizione in entrambe le sequenze d'input, il risultato sarà 0 in quella precisa posizione. 
## OR bitwise
Similarmente, l'operazione "OR" bitwise fra due sequenze di bit restituisce una sequenza di bit della stessa lunghezza. In questa sequenza, ogni singolo bit è il risultato dell'operazione OR fra i bit corrispondenti delle sequenze d'input. Se almeno uno dei bit delle stesse posizioni nelle sequenze d'input è 1, il risultato sarà 1 in quella posizione. 
## Applicazioni pratiche delle operazioni bitwise e delle maschere di bit 
![[Pasted image 20240107182219.png]]
Queste operazioni sono fondamentali così da comprendere e manipolare sequenze di bit che rappresentano gli oggetti. Ad esempio, se si desidera modificare il contenuto di una cella di memoria per rappresentare un colore diverso in un semaforo, è possibile utilizzare l'operazione OR bitwise con una maschera di bit appropriata così da impostare i bit desiderati a 1 senza influire sugli altri bit nella cella.
## Operazioni bitwise per modificare i valori
Per comprendere come modificare i valori all'inetrno delle variabili, si consideri l'utilizzo di operazioni bitwise come l'OR e l'AND. Queste operazioni sono fondamentali per effettuare modifiche specifiche ai bit all'interno delle variabili. 
### Operazioni OR bitwise per impostare a 1. 
L'operazione OR bitwise ci permette di impostare specifici bit in una variabile a 1. Per farlo, prendiamo il valore originale della variabile, ad esempio "x", e lo combiniamo con una maschera in cui solo i bit che desideriamo impostare a 1 sono effettivamente impostati a 1. Il risultato sarà una nuova variabile ocn i bit desiderati a 1 e gli altri invece invariati. 
### Operazione AND bitwise per impostare a 0
![[Pasted image 20240107182535.png]]
Allo stesso modo, possiamo anche utilizzare l'operazione "AND" bitwise così da azzerare specifici bit all'interno di una variabile. Si crea quindi una maschera in cui i bit che desideriamo azzerare sono impostati a 0, mentre gli altri sono impostati a 1. 
Si esegue quindi un'operazione AND fra la variabile originale e la maschera, dove il risultato sarà una nuova variabile con i bit desiderati azzerati a 0 e gli altri invariati. 
### Esempi pratici
Per chiarire questi concetti, è bene considerare qualche esempio. 
Se si vuole ad esempio impostare a 1 il terzo e il quarto bit di una variabile "x", creiamo una maschera con 1 solo nelle posizioni desiderate e 0 nelle altre. Eseguiamo quindi un'operazione OR fra "x" e la maschera per ottenere il risultato desiderato. 
Analogamente, se vogliamo azzerare il primo e ultimo bit di "x", creeremo una maschera con 0 nelle posizioni desiderate e 1 nelel altre. Utilizziamo quindi un'operaizone AND fra "x" e la maschera così da ottenere il risultato coi bit desiderati azzerati. 
## Differenze nella rappresentazione in virgola mobile e fissa
![[Pasted image 20240107182712.png]]
La rappresentazione in virgola mobile consente di spostare la posizione della virgola all'interno di un numero, consentendo una maggiore flessibilità rispetto alla virgola fissa
### Spostamento della virgola e precisione
La principale caratteristica della rappresentazione in virgola mobile è la capacità di spsotare la virgola in modo dinamico, il che significa che il numero di cifre decimale può variare. Questo permette anche una maggiore precisione nella rappresentazione dei numeri reali
### Utilizzo e vantaggi della rappresentazione in virgola mobile
La rappresentazione in virgola mobile è particolarmente adatta per la rappresentazione di numeri reali, in cui la precisione è fondamentale. Questo tipo di rappresentazione è ampiamente utilizzato in calcoli scientifici, finanziari e ingegneristici, dove è necessario gestire numeri con una vasta gamma di valori e precisioni. 
### Confronto con la rappresentazione in virgola fissa
![[Pasted image 20240107183022.png]]
A differenza della rappresentazione in virgola fissa, in cui la posizione della virgola è fissa e predefinita, la rappresentazione in virgola mobile consente una maggiore adattibilità alla scala dei numeri rappresentati. 
La capacità di spostare la virgola mobile rende la rappresentazione in virgol amobile un'opzione potente per gestire numeri reali in una variatà di applicazioni. La comprensione di questa differenza fra virgola mobile e fissa è quindi cruciale per la programmazione e la gestione di dati numerici in ambito informatico. 
### Cifre significative e versatilità
Nel mondo dell'informatica, la rappresentazione dei numeri in virgola mobile è una tecnica cruciale. Questo approccio permette infatti di gestire numeri reali con versatilità attraverso l'utilizzo delle "cifre significative". 
Queste sono dei metodi di scrittura dove il numero viene rappresentato con una parte significativa (mantissa, le cifre) insieme al suo esponente (moltiplicazione con elevazione in base 10). 
#### Flessibilità nello spostamento della virgola
Una caratteristica chiave della rappresentazione in virgola mobile è la possibilità di spsotare la virgola a sinistra o a destra in base alle necessità. Questa flessibilità permette anche di rappresentare numeri molto grandi o molto piccoli senza bisogno di specificare una quantità fissa di cifre per la parte intera o frazionale. 
#### Esempi di numeri in notazione scientifica
Per chiarire questo concetto, da esaminare alcuni esempi di numeri in notazione scientifica, anche conosciuta come "notazione ambigua" nell'ambito informatico.
Questa notazione è composta da parte significativa, rappresentata da cifre decimali, moltiplicata per 10 elevato a un esponente. L'intervallo dei valori esprimibili è determinato dall'esponente, mentre la precisione è data dalla parte significativa. 
#### Vantaggi della rappresentazione in virgola mobile
Nel mondo scientifico, questa rappresentazione è apprezzata per la sua compattezza e la capacità di gestire operazioni matematiche complesse fra numeri reali. In ambito prettamente informatico, consente di memorizzare numeri reali di grandi dimensioni e con sufficiente pressione, seguendo uno standard noto come "IEEE 754"
##### Standard IEE 754 per numeri in virgola mobile
![[Pasted image 20240107183553.png]]
###### Introduzione allo standard
Nel 1981, è stato introdotto lo standard IEEE 754 per la rappresentazione dei numeri in virgola mobile nei computer. Questo standard è stato allora fondamentale per stabilire anche una rappresentazione uniforme e coerente dei numeri reali su diverse piattaforme hardware. 
###### Ordine e uniformità tra i produttori di computer
IEEE 754 ha portato ordine nel mondo dei computer, garantendo che i numeri in virgola mobile fossero quindi interpretati in modo coerente da diverse macchine. Questo standard è stato adottato da numerosi produttori di computer ed è diventato anche un punto di riferimento essenziale per la programmazione e la gestione dei dati numerici. 
La rappresentazione in virgola mobile, con il suo standard, ha rivoluzionato quindi il modo in cui i computer gestiscono e memorizzano anche i numeri reali. La versatilità e la precisione di questa tecnica la rendono fondametnale sia per il mondo scientifico che per quello informatico, garantendo quindi coerenza e affidibilità nelle operazioni matematiche e nei calcoli numerici. 
### Rappresentazione dei numeri in virgola mobile
#### Numeri in virgola mobile: doppia e singola precisione
Esistono due modi principali per rappresentare i numeri interi in virgola mobile:
- Singola precisione
- Doppia precisione
Entrambi i modelli si basano sulla rappresentazione in virgola mobile, che comprende una mantissa e un esponente, ma differiscono nella quantità di bit allocati per ciascuna parte. 
##### Singola precisione
Nel modello a singola precisione, vengono utilizzati 32 bit. Un bit è riservato al segno, seguito poi da otto bit per l'esponente e 23 invece per la mantissa. Questo modello consente anche di rappresentare un vasto intervallo di numeri con una precisione limitata. 
##### Doppia precisione
La rappresentazione a doppia precisione impiega invece 64 bit e offre una maggiore precisione. Un bit è dedicato al segno, seguito da 11 bit per l'esponente e 52 bit per la mantissa. Ciò consente anche di rappresentare un intervallo ancora più ampio di numeri con una precisione significativamente migliore
##### Combinazioni possibili
Le combinazioni di bit disponbili in ciascun modello determinano l'intervallo di numeri rappresentabili e la precisione. Ad esempio, nella singola precisione, ci sono 2^23 (circa 8 milioni) possibili combinazioni per la mantissa, limitando il numero di cifre significative rappresentabili a 7-8. 
##### Vantaggi della doppia precisione
La doppia precisione è utile quando è necessaria un'accuratezza elevata, ad esempio durante calcoli complessi o divisioni ripetute, in cui l'errore può accumularsi rapidamente. Tuttavia, richiede il doppio dello spazio rispetto invece alla singola precisione, motivo per cui viene utilizzata solo quando è indispensabile. 
### Importanza della precisione in virgola mobile
#### Accuratezza e precisione
La rappresentazione in virgola mobile di numeri reali è fondamentale per garantire l'accuratezza dei calcoli nei calcolatori. Maggiore è il numero di cifre significative che possono essere rappresentate, minore sarà anche l'errore dei calcoli. 
#### Riduzione dell'errore
L'errore nei calcoli può infatti accumularsi durante operazioni matematiche complesse. Rappresentare numeri con una precisione più elevata (come la doppia precisione) aiuta quindi a minimizzare l'errore e a ottenere risultati ancora più accurati. 
#### Esempio di moltiplicazione
Se si moltiplicano numeri in singola precisione, l'errore si amplifica man mano che si andranno a effettuare ulteriori moltiplicazioni. Invece, utilizzando la doppia precisione, l'errore rimarrà più contenuto. 
#### Utilizzo ottimale della precisione
La scelta fra singola e doppia precisione dipende dalle esigenze specifiche dell'applicazion. Mentre la doppia precisione offre maggiore precisione, la singola è spesso sufficiente per molti scenari, consentendo quindi un utilizzo più efficiente della memoria. 
## Esecuzione delle istruzioni e rappresentazione in linguaggio macchina
Durante il funzionamento di un computer, le istruzioni vengono eseguite sequenzialmente. Ogni istruzione viene quindi elaborata una per volta, con l'unità di controllo che le intercetta e le esegue. Per comprendere meglio questo processo, consideriamo anche un esempio di istruzione elmentare come "l'ADD". 
### Rappresentazione in linguaggio macchina
Nel linguaggio macchina di un computer, le istruzioni non vengono espresse come "parole" o "frasi", ma come sequenze di bit. 
Ad esempio, l'operazione di "ADD" è rappresentata da una specifica sequenza di bit, che specifica anche quali registri saranno quindi coinvolti nell'operazione. 
#### Descrizione dell'esempio
Supponiamo di avere un'istruzione ADD che somma il contenuto di due registri specifici e memorizza anche il risultato in un terzo registro. I bit all'interno dell'istruzione specificano i registri coinvolti. Ad esempio, "00001" potrebbe rappresentare il registro di destinazione, mentre altri bit identificano i registri coinvolti nell'operazione. 
# Flusso di dati e comandi
Quando un'istruzione viene eseguita, è necessario gestire ancheil flusso dei dati e dei comandi all'interno della CPU. Ad esempio, supponiamo di avere 2 numeri:
- X
- Y
Questi sono inoltre memorizzati nei registri R02 e R03. L'obiettivo è sommare quindi i due numeri e memorizzare anche il risultato nel registro R01. 
## Percorso dei dati
Il percorso dei dati coinvolge la copia dei valori x ed y, dai registri R03 e R03 ai registri appropriati dell'unità di esecuzione (AU). Successivamente, il risultato dell'operazione di somma è anche memorizzato in un registro di uscita e, infine, copiato nuovamente nel registro R02. 
### Ruolo dell'unità di controllo
L'unità di controllo svolge un ruolo fondamentale nel coordinare le operazioni e controllare l'accesso alla memoria. Esso mantiene inoltre traccia dell'indirizzo della prossima istruzione da eseguire (program counter, PC) e dell'istruzione corrente (instruction register, IR). 
### Parola di stato del programma (PSW)
La PSW è una sequenza di bit che riflette l'esito delle istruzioni precedenti. Questo può inoltre segnalare, ad esempio, errori come divisioni per zero, fornendo quindi informazioni sull'esito dell'ultima operazione. 
### Registri MAR e MDR
All'interno della CPU, sono presenti anche registri aggiuntivi, come il memory address register (MAR) e il memory data register (MDR). Questi registri venogno utilizzati per facilitare il trasferimento di dati e indirizzi fra CPU e memoria. 
### Collegamenti fra CPU e memoria
I collegamenti fra la CPU e la memoria comprendono il collegamento di dati, il collegamento di indirizzi e il collegamento di controllo. 
Questi collegamenti consentono alla CPU anche di accedere e manipolare i dati memorizzati in memoria. 
#### Esempio di istruzione in un linguaggio di alto livello
Un esempio riguarda proprio l'istruzione in un linguaggio di alto livello, come python. 
Anche se questa istruzione sembra semplice, può corrispondere a diverse istruzioni di livello macchina, ognuna delle quali coinvolge anche operazioni specifiche su dati e indirizzi. 
La traduzione di un linguaggio ad alto livello a linguaggio macchina richiede la suddivisione dell'istruzione in una serie di passi dettagliati, che vengono eseguiti sequenzialmente. In questo processo, i dati vengono trasferiti fra registri e memoria, e le istruzioni vengono anche eseguite così da ottenere il risultato desiderato. 
## Rappresentazione delle istruzioni in memoria
Per comprendere il funzionamento delle architetture di calcolo, è essenziale capire come le istruzioni vengono memorizzate anche in memoria. Supponiamo che le istruzioni siano conservate dalla cella 789 alla cella 794 della RAM. Queste istruzioni sono rappresentate come sequenza di bit, dove il codice operativo è espresso in linguaggio assembly, come ad esempio "LOAD" invece di un semplice codice. 
### Traduzione in linguaggio macchina
Quando leggiamo la memoria, vediamo già le istruzioni tradotte nell'equivalente linguaggio assembly (ISA o ASMI). Ad esempio, "LOAD R024" indica di caricare il contenuto della cella 4000, che rappresenta la variabile A, nel registro R02. Questo richiede di consocere gli indirizzi delle variabili A, B e C, che sono memorizzate in celle specifiche della RAM
## Esecuzione delle istruzioni e flusso dei dati
Il processo di esecuzione delle istruzioni e il flusso dei dati all'interno della CPU sono fondamentali per il funzionamento delle architetture di calcolo. Si veda come un'istruzione in un linguaggio di alto livello viene suddivisa in una serie di istruzioni di basso livello. 
### Flusso dei dati
Prima di poter eseguire calcoli, è necessario caricare i dati dai registri di memoria appropriati. Ad esempio, per sommare le variabili A, B e C, dobbiamo caricare i loro valori nei registri corrispondenti all'unità di esecuzione (AU). 
### Esecuzione delle istruzioni
Dopo aver caricato i dati, eseguiamo le istruzioni di somma, che coinvolgono l'uso di registri come R02, R03 e R01. Per esempio, sommiamo il contenuto di R02 con quello di R03 e memorizziamo il risultato in R01. Tuttavia, per ottenere il risultato totale, dobbiamo sommare anche il valore di C. 
### Memorizzazione dei risultati
Una volta ottenuto il risultato finale, lo memorizziamo nuovamente in memoria. 
Utilizziamo l'istruzione "STORE", così da copiare il contenuto di R01 nella cella 4000, dove è memorizzata la variabile A. Il risultato è ora calcolato e conservato anche in memoria
#### Esecuzione dell'esempio in memoria
L'intero processo di esecuzione delle istruzioni viene anche visualizzato in memoria, con una sezione contenente le istruzioni e un'altra contenente i dati. L'unità di controllo determina anche l'ordine delle operazioni, mentre il "Program Counter" (PC) indica quale istruzione verra eseguita successivamente. 
Si noti quindi come un singolo comando in un linguaggio di alto livello viene tradotto in una serie di istruzioni di basso livello, che vengono anche eseguite dalla CPU per calcolare un risultato desiderato. Il flusso dei dati e delle istruzioni è fondamentale per il funzionamento delle architetture di calcolo. 
# Circuiti combinatori
![[Pasted image 20240107190127.png]]
Per comprendere le architetture di calcolo, è essenziale esaminare i circuiti combinatori. Questi circuiti operano su segnali digitali e sono caratterizzati dalla seguente definizione e da alcune proprietà chiave
## Definizione dei circuiti combinatori
Un circuiti combinatorio è un circuito digitale in cui i valori di output dipendono esclusivamente dai valori di input correnti. In altre parole, l'output di un circuito combinatorio non è influenzato da eventi passati o futuri, ma solo dai valori di input presenti
## Proprietà dei circuiti combinatori
1. **Indipendenza dagli Stati Precedenti:** I circuiti combinatori non mantengono uno stato interno. Il loro comportamento è completamente determinato dagli input attuali, indipendentemente dagli input precedenti.
2. **Determinismo:** Poiché l'output è completamente determinato dagli input, un insieme specifico di input produrrà sempre lo stesso output in un dato istante.
3. **Rappresentazione delle Funzioni Booleane:** Le funzioni booleane definiscono il comportamento dei circuiti combinatori. Ogni variabile di output in un circuito è calcolata come una funzione booleana delle variabili di input.
## Esempio pratico
Un esempio concreto di circuito combinatorio è un sommatore binario. In questo caso, il circuito prende due bit in input e calcola sia la somma che il riporto. La somma e il riporto sono calcolati in modo determiniscono dai valori dei bit di input, senza considerare eventi precedenti o successivi
# Circuiti sequenziali e memoria interna
Non solo sono presenti i circuiti combinatori, quanto anche i circuiti sequenziali. Questi differiscono da quelli combinatori in quanto possonoa vere un output che dipende non solo dai valori di input correnti ma anche dalla "storia" dei valori passati. Questa "storia" è memorizzata all'interno dei circuiti sequenziali grazie alla rpesenza di memorie interne. 
## Ruolo della memoria nei circuiti sequenziali
Nei circuiti sequenziali, la presenza di memorie interne consente al circuito di influenzare l'output in base alla storia delle operazioni passate. Questo concetto è simile anche la modo in cui le persone reagiscono agli input in funzione delle loro esperienze passate. Ad esempio, le reazioni di una persona a uno stesso input possono variare nel tempo in base alle esperienze accumulate. 
### Permanenza nei circuiti sequenziali
I circuiti sequenziali mantengono una sorta di "permanenza" degli stati interni, che può influenzare l'output in modo dinamico. Questa è una delle caratteristiche chiave che li differenzia dai circuiti combinatori, che dipendono esclusivamente dai valori di input correnti. 
## Importanza sui circuiti combinatori
![[Pasted image 20240107190456.png]]
Nonostante l'importanza dei circuiti sequenziali, importante saranno alle prime armi i ciruiti combinatori. Questi tipi di circuiti sono comunemente rappresentati utilizzando tabelle di verità, strumenti che consentono di descrivere il loro comportamento in modo esaustivo. Le tabelle di verità includono anche una sezione per gli imput e una per gli output, dove le variabili vengono elencate con valori binari (0 o 1). 
### Funzioni booleane e tabelle di verità
Le funzioni booleane definiscono il comportamento dei circuiti combinatori. Ogni variabile di output in un circuito è calcolata come una funzione booleana delle variabili di input. Questo ci consente di rappresentare chiaramente come il circuito elabora i dati e produce output in base ai valori di input. 
#### Funzioni incomplete nei circuiti combinatori
Va notato che talvolta una funzione di output di un circuito combinatorio può anche essere "incompleta". 
Ciò significa che non fornisce output per tutte le possibili combinazioni in input. In questi casi, alcuni input possono non essere considerati come possibili, e la funzione di output assegna loro valori indeterminati, come trattini o "X". 
I circuiti combinatori sono allora fondamentali per comprendere le architetture di calcolo e vengono anche descritti utilizzando le tabelle di verità, quali evidenziano come le variabili di output dipendano dai valori in input. 
I circutii sequenziali, d'altra parte, introducono una dimensione temporale attraverso la memoria interna, influenzando quindi l'output in base alla storia delle operazioni passate. 
