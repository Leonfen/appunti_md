# Elaborazione di segnali analogici e digitali
Il circuito analogico dedicato consente di eseguire azioni specifiche sui segnali, permettendo operazioni o controlli su di essi. Ad esempio, possiamo prendere un segnale analogico, manipolarlo o confrontarlo con determinate soglie, e successivamente riconvertirlo in segnale digitale o analogico per adattarlo a una struttura di uscita.
## Esempio: monitoraggio della temperatura
Se abbiamo un'informazione relativa alla temperatura, potremmo voler eseguire calcoli su questo dato per confrontarlo con una soglia predefinita. In altri casi, potremmo aggregare informazioni provenienti da diversi sensori, integrandole per ottenere un unico valore utile. Questa operazione è spesso più semplice nel dominio digitale, dove i dati vengono processati da circuiti elettronici, come microcontrollori o microprocessori.
# Calcolo digitale e operazioni logiche
Nel contesto digitale, l'elaborazione delle informazioni avviene mediante operazioni logiche (ad esempio _AND_, _OR_, ecc.) e matematiche (somma, sottrazione, moltiplicazione, divisione). Questi calcoli vengono effettuati su dati già acquisiti e digitalizzati, minimizzando l'impatto di rumori o disturbi che potrebbero compromettere il segnale.
## Vantaggi del digitale
Il dominio digitale permette di mantenere alta la precisione delle operazioni, anche in presenza di rumore. Un segnale digitale, infatti, rappresenta valori discreti (0 e 1), eliminando la sensibilità a piccole variazioni indesiderate.
Tuttavia, la conversione da analogico a digitale comporta una perdita parziale delle informazioni originali. Per ridurre questo impatto, possiamo utilizzare rappresentazioni digitali a più bit, migliorando la precisione del segnale.
### Rappresentazione dei numeri: scala decimale e binaria
Un numero digitale è composto da una sequenza di bit, rappresentati secondo diverse basi numeriche. La rappresentazione decimale è la più comune, mentre la base binaria è ampiamente utilizzata nei sistemi digitali.
#### Rappresentazione decimale
Un numero in scala decimale può essere scomposto secondo i suoi pesi, ad esempio: $$135 = 3 \cdot 10^0 + 5 \cdot 10^1 + 1 \cdot 10^2$$
#### Rappresentazione binaria
Nella scala binaria, i numeri sono rappresentati utilizzando solo i valori 0 e 1. 
#### Vantaggi della rappresentazione binaria
I segnali binari sono particolarmente vantaggiosi per i sistemi digitali, grazie alla loro robustezza contro il rumore e alla semplicità di implementazione logica. Ad esempio, un valore di 0 o 1 non è influenzato da piccole variazioni del segnale originale, garantendo maggiore affidabilità durante l’elaborazione e la trasmissione.
## Funzionamento degli interruttori e circuiti logici
Un circuito digitale può essere paragonato a un sistema di interruttori che, a seconda della loro configurazione, permette o impedisce il passaggio della corrente. Per comprendere meglio questo concetto, consideriamo un esempio pratico con una lampadina e uno o più interruttori.
### Esempio: interruttore singolo
Immaginiamo un circuito composto da una lampadina e un interruttore (switch). Quando l’interruttore è aperto, la corrente non può fluire e la lampadina rimane spenta. Questo stato può essere rappresentato con lo 0 (spento). Al contrario, quando l’interruttore è chiuso, la corrente fluisce, accendendo la lampadina. Questo stato viene rappresentato con l’1 (acceso).
#### Tabelle di verità e operazioni logiche
Se aggiungiamo più interruttori al circuito, possiamo analizzare le varie configurazioni tramite una **tabella della verità**, che mostra tutte le combinazioni possibili degli stati degli interruttori e il corrispondente stato della lampadina (uscita). Supponiamo di avere due interruttori, $S_1$ e $S_2$, e una lampadina $L$: 
1. **Caso 1**: $S_1 = 0$, $S_2 = 0$
   Entrambi gli interruttori sono aperti. La corrente non passa e la lampadina rimane spenta ($L = 0$)
2. **Caso 2**: $S_1 = 1$, $S_2 = 0$
   Il primo interruttore è chiuso, ma il secondo è aperto. La corrente non passa, quindi la lampadina è spenta ($L = 0$)
3. **Caso 3:** $S_1 = 0$, $S_2 = 1$
   Il primo interruttore è aperto, mentre il secondo è chiuso. La corrente non passa e la lampadina è spenta 
4. **Caso 4**: $S_1 = 1$, $S_2 = 1$
   Entrambi gli interruttori sono chiusi. La corrente fluisce e la lampadina si accende
In questo esempio, il circuito si comporta come una **funzione AND**. La lampadina si accende solo quando entrambi gli interruttori sono chiusi, ovvero quando $S_1 \wedge S_2 = 1$  
##### Circuiti in parallelo e operazioni OR
Consideriamo ora una configurazione diversa, in cui gli interruttori $S_1$ e $S_2$ sono collegati in parallelo. La tabella di verità cambia come segue:
1. **Caso 1**: $S_1 = 0, S_2 = 0$
   Entrambi gli interruttori sono aperti. La corrente non passa e la lampadina è spenta ($L = 0$)
2. **Caso 2**: $S_1 = 1, S_2 = 0$
   Il primo interruttore è chiuso. La corrente passa e la lampadina si accende ($L = 1$)
3. **Caso 3**: $S_1 = 0, S_2 = 1$
   Il secondo interruttore è chiuso. La corrente passa e la lampadina si accende ($L = 1$)
4. **Caso 4**: $S_1 = 1, S_2 = 1$
   Entrambi gli interruttori sono chiusi. La corrente passa e la lampadina si accende ($L = 1$)
In questa configurazione, il circuito si comporta come una **funzione OR**. La lampadina si accende se almeno uno degli interruttori è chiuso, ovvero quando $S_1 \lor S_2 = 1$ 
#### Estensione a più interruttori
Se estendiamo il circuito a tre interruttori $S_1, S_2, S_3$, il numero di combinazioni possibili cresce esponenzialmente. Per $n$ interruttori, ci sono $2^n$ configurazioni. Ad esempio, con tre interruttori, avremo $2^3 = 8$ combinazioni, rappresentate nella tabella della verità. 
Questo approccio è alla base della logica digitale e di tutte le operazioni fondamentali eseguite dai circuiti elettronici, come quelli nei computer, nei telefoni e in molti altri dispositivi elettronici.
##### Circuiti logici a tre interruttori: AND e OR
Consideriamo un circuito in cui sono presenti **tre interruttori** collegati fra loro, $S_1, S_2, S_3$. Possiamo analizzare il comportamento della lampadina in due casi principali: 
###### Configurazione in serie (AND)
In questa configurazione, la lampadina si accende solo se **tutti gli interruttori sono chiusi**. Con tre interruttori, ci sono 8 combinazioni possibili (poiché $2^3 = 8$), e la lampadina sarà accesa in un solo caso, ovvero quando $S_1 = 1, S_2 = 1$ e $S_3 = 1$. Questa situazione può essere espressa come una **funzione logica AND**: $$L = S_1 \land S_2 \land S_3$$In questa formula, $L$ rappresenta lo stato della lampadina, che è acceso (1) solo se tutti gli ingressi $S_1, S_2, S_3$ sono attivi. 
###### Configurazione in parallelo (OR)
Se invece gli interruttori sono collegati in parallelo, la lampadina si accende quando **almeno uno degli interruttori è chiuso**. Anche in questo caso ci sono 8 combinazioni possibili, ma la lampadina sarà spenta solo in un caso: quando tutti gli interruttori sono aperti ($S_1 = 0, S_2 = 0, S_3 = 0$). Questa configurazione si rappresenta con la **funzione logica OR**: $$L = S_1 \lor S_2 \lor S_3$$
##### Combinazioni logiche miste
Se volessimo combinare circuiti in serie e in parallelo, otterremmo configurazioni più complesse. Supponiamo, ad esempio, di avere due interruttori $S_2$ e $S_3$ in parallelo, ma collegati in serie con $S_1$. In questo caso, la lampadina si accende se $S_1$ è chiuso e almeno uno fra $S_2$ e $S_3$ è chiuso. La formula logica sarebbe: $$L = S_1 \land (S_2 \lor S_3)$$Questa combinazione richiede l'uso delle parentesi per indicare correttamente l'ordine delle operazioni logiche, distinguendo così fra le operazioni di AND $\land$ e OR $\lor$ 
#### Incremento delle combinazioni: numero di stati
Il numero di combinazioni possibili cresce esponenzialmente all’aumentare del numero di ingressi (interruttori). Con $n$ ingressi, il numero totale di combinazioni è: $$2^n$$Ad esempio: 
- Con 3 ingressi ($S_1, S_2, S_3$), ci sono $2^3 = 8$ combinazioni
- Con 4 ingressi, 16 combinazioni
- Con 5, 32 e così via. 
#### Realizzazione pratica con porte logiche
Questi ragionamenti logici possono essere implementati nei circuiti elettronici utilizzando le **porte logiche**, che costituiscono i blocchi fondamentali dei sistemi digitali come computer e telefoni. Le porte logiche principali includono:
1. **Porte AND**: Richiedono che tutti gli ingressi siano attivi per ottenere un'uscita attiva.
2. **Porte OR**: Richiedono che almeno un ingresso sia attivo per avere un'uscita attiva.
3. **Porte NOT**: Invertono lo stato logico dell'ingresso.
Le porte logiche permettono di costruire sistemi complessi partendo da operazioni semplici. Ad esempio, il comportamento descritto in precedenza con interruttori in serie e in parallelo può essere riprodotto elettronicamente utilizzando combinazioni di porte AND e OR.
## Porte logiche: introduzione e simboli
Le **porte logiche** rappresentano i blocchi fondamentali dei circuiti digitali e permettono di eseguire operazioni logiche di base. Ogni porta ha un simbolo grafico e una funzione specifica. Esaminiamo alcuni concetti chiave:
- Una **porta AND** produce un'uscita alta (1) solo se **tutti** gli ingressi sono alti (1).
- Una **porta OR** produce un'uscita alta (1) se **almeno uno** degli ingressi è alto.
- Una **porta NOT** (negazione) inverte lo stato dell'ingresso: se l'ingresso è 1, l'uscita sarà 0 e viceversa.
### Rappresentazione delle Porte con Simboli e Notazione
#### Porta not
L'uscita di una porta NOT viene indicata come: $$X = \lnot A$$In questa notazione, il simbolo della negazione (così come il cappellino sopra la varaibile) indica l'inversione logica. 
#### Buffer
Un **buffer** è un dispositivo che riproduce l'ingresso sull'uscita senza modifiche: $X = A$
Tuttavia, se si aggiunge una NOT al buffer, l'uscita sarà negata. 
### Combinazione di porte AND, OR e XOR
#### Combinazione AND
Una porta AND produce un'uscita alta solo se **tutti** gli ingressi sono alti. Ad esempio, con due ingressi $A$ e $B$: $$X = A \land B$$
#### Combinazione OR
La porta OR, invece, produce un'uscita alta se **almeno uno** degli ingressi è alto: $$X = A \lor B$$
#### La porta XOR: funzionamento e formula
La **porta XOR** (eXclusive OR) è una variante della porta OR. L'uscita sarà alta (1) **solo se gli ingressi sono diversi**. Se gli ingressi sono uguali (entrambi 0 o entrambi 1), l'uscita sarà bassa (0). La tabella della verità è la seguente: 

| A   | B   | XOR (A ⊕ B) |
| --- | --- | ----------- |
| 0   | 0   | 0           |
| 0   | 1   | 1           |
| 1   | 0   | 1           |
| 1   | 1   | 0           |
La formula della porte XOR è: $$X = A ⊕ B$$Dove il simbolo ⊕ rappresenta l'operazione di XOR. La porta XOR si può realizzare combinando porte AND, OR e NOT nel seguente modo: $$X = (A \land \lnot B) \lor (\lnot A \land B)$$
#### Realizzazione delle porte XOR
Supponiamo di dover realizzare una porta XOR con due ingressi $A$ e $B$:
1. Quando $A$ è alto (1) e $B$ è basso (0), l'uscita è alta.
2. Quando $A$ è basso (0) e $B$ è basso (1), l'uscita è alta.
3. Negli altri casi (ingressi uguali), l'uscita è bassa. 
L'operazione XOR è utile, ad esempio, per verificare se due ingressi sono diversi o uguali. 
#### Estensione a più variabili
Se estendiamo il concetto di porte logiche a più variabili, il numero di combinazioni cresce esponenzialmente. Ad esempio, con tre ingressi ($S_1, S_2, S_3$), possiamo avere $2^3 = 8$ combinazioni, rappresentate nella **tabella di verità**
##### Esempio: XOR con tre ingressi
La porta XOR può essere estesa a più ingressi: $$X = A \oplus B \oplus C$$In questo caso, l'uscita sarà alta (1) solo se il numero di ingressi alti (1) **è dispari**. 
#### Porte logiche complesse e applicazioni
Oltre alle porte di base come AND, OR e NOT, esistono combinazioni più complesse di porte, utilizzate per realizzare circuiti avanzati. Tra queste troviamo:
- **Porta NAND** (NOT AND): L'uscita è la negazione della porta AND.
- **Porta NOR** (NOT OR): L'uscita è la negazione della porta OR.
- **Porta XNOR** (NOT XOR): L'uscita è alta (1) quando gli ingressi sono uguali.
Le porte logiche vengono utilizzate per costruire circuiti digitali complessi, come:
- Processori nei computer
- Sistemi di controllo
- Dispositivi elettronici integrati
### Funzioni logiche AND: proprietà e comportamento
Le **funzioni logiche AND** (congiunzione) seguono un principio chiaro: l'uscita è alta (1) solo se **tutti** gli ingressi sono alti (1). Consideriamo alcuni casi particolari per comprendere meglio il comportamento della porta AND.
#### AND e costanti
Se uno degli ingressi è una **costante**, il risultato dipende da questa costante:
- Se la costante è **0**, l'uscita sarà sempre **0**, indipendentemente dall'altro ingresso. $$A \land 0 = 0$$
- Se la costante è 1, l'uscita seguirà il valore dall'altro ingresso $A$: $$A \land 1 = A$$
#### AND fra un segnale e suo negato
Se colleghiamo un ingresso $A$ con la sua negazione avrà come risultato sempre 0: $$A \land \lnot A = 0$$Questo accada perchè se $A$ è 1, la sua negazione è 0 e viceversa, quindi la porta AND non troverà mai entrambi gli ingressi alti contemporaneamente. 
#### AND fra un segnale e se stesso
Quando un segnale $A$ viene collegato a se stesso, l'uscita sarà semplicemente $A$: $$A \land A = A$$
### Funzioni logiche OR: proprietà e comportamento
Le **funzioni logiche OR** (disgiunzione) seguono un altro principio: l'uscita è alta (1) se **almeno uno** degli ingressi è alto.
#### OR con costanti
Se uno degli ingressi è una **costante**, il risultato dipende da questa costante:
- Se la costante è **0**, l'uscita seguirà il valore dell'altro ingresso $A$: $$A \lor 0 = A$$
- Se la costante è 1, l'uscita sarà sempre 1, indipendentemente dall'altro ingresso: $$A \lor 1 = 1$$
#### OR fra un segnale a se stesso
Quando un segnale A viene collegato a se stesso, l'uscita rimane comunque A $$A \lor A = A$$
### Negazione: porta NOT e doppia negazione
La **porta NOT** (negazione) inverte lo stato di un segnale:
- Se $A = 1$, la negazione sarà $\lnot A = 0$
- Se $A = 0$, la negazione sarà $\lnot A = 1$
#### Doppia negazione
Applicando la negazione due volte a un segnale A, otteniamo il segnale originale: $$\lnot (\lnot A) = A$$Questo principio è fondamentale nella logica booleana e nella realizzazione dei circuiti digitali. 
### Le leggi di De Morgan e la logica booleana
Le **leggi di lavoro** nella logica booleana sono fondamentali per la progettazione e l'ottimizzazione dei circuiti digitali. Queste leggi permettono di semplificare espressioni logiche complesse, riducendo il numero di operazioni e, di conseguenza, l’utilizzo di porte logiche. Vediamo le principali proprietà e leggi.
#### Legge della distribuzione
La legge della distribuzione afferma che una funzione AND può essere distribuita su una funzione OR e viceversa. Matematicamente, possiamo esprimere la proprietà come segue: $$A \land (B \lor C) = (A \land B) \lor (A \land C)$$Questa relazione dice che l'operazione AND applicata fra A e la somma logica ($B \lor C$) equivale alla somma logica delle AND fra A e B, e tra A e C. 
##### Esempio pratico
Supponiamo di avere un'espressione con AND e OR: $$A \land (B \lor C)$$Possiamo riscriverla come: $$(A \land B) \lor (A \land C)$$Questa legge è utile perchè permette di ridistribuire operazioni logiche, facilitando così la semplificazione del circuito. 
#### Legge della commutatività
La **commutatività** afferma che l'ordine degli operandi non influisce sul risultato delle operazioni AND e OR. Questo vale per qualsiasi combinazione di segnali logici:
- Per l'AND: $A \land B = B \land A$
- Per l'OR $A \lor B = B \lor A$
#### Legge dell'assorbimento
La legge dell’assorbimento è un'importante proprietà semplificativa della logica booleana. Matematicamente si esprime come: $$A \lor (A \land B) = A$$Questa legge dice che, se A è già incluso nell'espressione AND con B, allora l'OR con A non aggiunge nuove informazioni. 
Analogamente per l'AND: $$A \land (A \lor B) = A$$
#### Leggi di De Morgan
Le **leggi di De Morgan** permettono di trasformare espressioni logiche complesse, invertendo AND e OR attraverso la negazione. Sono espresse come segue: 
1. **Negazione dell'AND**: $$\lnot(A \land B) = \lnot A \lor \lnot B$$
2. **Negazione dell'OR**$$\lnot (A \lor B) =\lnot A \land \lnot B $$
Queste leggi sono particolarmente utili quando dobbiamot rasfroamre ciruciti logici e minimizzare il numero di porte NOT. 
#### Ottimizzazione dei circuiti digitali
L’obiettivo principale dell’applicazione di queste leggi è ridurre la complessità dei circuiti digitali, semplificando le espressioni logiche. Questo aiuta a:
1. Ridurre il numero di porte logiche.
2. Minimizzare il consumo energetico.
3. Migliorare la velocità di elaborazione.
Ad esempio, semplificare un circuito con porte OR e AND riduce il numero di collegamenti e di componenti elettronici, rendendo il sistema più efficiente.
#### Implementazione di funzioni complesse
Consideriamo un esempio concreto per realizzare una funzione logica combinata: $$A \land \lnot(B \land C)$$
1. La **prima operazione** consiste nel calcolare $B \land C$
2. Successivamente, ne calcoliamo la negazione: $\lnot (B \land C)$
3. Infine, effettuiamo l'operazione AND fra $A$ e $\lnot(B \land C)$
Questo processo dimostra come realizzare un circuito combinato utilizzando porte AND, OR e NOT.
#### Logica combinatoria e sequenziale
La logica digitale può essere divisa in due categorie principali:
1. **Logica combinatoria**:  
    L'uscita dipende **solo dagli ingressi correnti**. Non esiste memoria dello stato precedente.  
    **Esempio**: Porte AND, OR, NOT semplici.
2. **Logica sequenziale**:  
    L'uscita dipende sia dagli ingressi correnti sia dagli **stati precedenti**. Questo tipo di logica utilizza elementi di memoria (flip-flop).
I **processori** moderni combinano entrambi i tipi di logica per funzionare in modo efficiente e gestire operazioni complesse.
#### Ottimizzazione dei circuiti: importanza pratica
Semplificare le espressioni logiche è fondamentale per:
- Ridurre il numero di porte logiche.
- Minimizzare i consumi energetici.
- Aumentare la velocità dei circuiti.
Ad esempio, se un segnale cambia di stato frequentemente, l'ottimizzazione logica riduce il numero di variazioni, migliorando così l'efficienza complessiva del sistema.
#### Implementazione e semplificazione di funzioni logiche
In questo testo affrontiamo come derivare e rappresentare **funzioni logiche** utilizzando le leggi fondamentali della logica booleana. Verranno esaminati alcuni esempi pratici, la semplificazione tramite le **leggi di De Morgan** e l'approccio per ricavare una funzione logica da una tabella della verità.
#### Esempio pratico con AND e OR
Consideriamo un circuito con due variabili $A$ e $B$ e un'operazione combinata. Supponiamo di partire da un'operazione AND fra $A$ e $B$ e aggiunge una negazione: $$\lnot (A \land B)$$Questa operazione rappresenta la **negazione** di una porta AND, equivalente a una **NOR** secondo le leggi di De Morgan. La trasformazione risulta in: $$\lnot (A \land B) = \lnot A \lor \lnot B$$
### Ricavare una funzione logica dalla tabella di verità
Per ricavare una funzione logica partendo dalla tabella della verità:

1. **Identificare i casi in cui l’uscita è 1**.
2. Scrivere i termini associati a quei casi prendendo gli **ingressi diretti** se sono 1 e i **negati** se sono 0.
3. Sommare logicamente (OR) tutti i termini per costruire l’espressione finale.
**Esempio**: Supponiamo di avere la seguente tabella della verità:

| $A$ | $B$ | Uscita |
| --- | --- | ------ |
| 0   | 0   | 0      |
| 0   | 1   | 1      |
| 1   | 0   | 1      |
| 1   | 1   | 0      |

I casi in cui l’uscita è **1** corrispondono a:
- $A = 0$ e $B = 1$ $\rightarrow \lnot A \land B$ 
- $A = 1$ e $B = 0 \rightarrow A \land \lnot B$ 
La funzione logica finale è: $$\text{Uscita} = (\lnot A \land B) \lor (A \land \lnot B)$$Questa espressione rappresenta anche una **XOR** fra $A$ e $B$. 
#### Funzione logica e ritardi nei circuiti
Quando realizziamo circuiti logici complessi, è importante considerare anche i **ritardi di propagazione** introdotti dalle porte logiche. Ogni porta logica impiega un certo tempo per elaborare il segnale in ingresso e fornire l’uscita. Di conseguenza:
- Più operazioni logiche vengono eseguite in cascata, maggiore sarà il ritardo complessivo del circuito.
- L’ottimizzazione delle espressioni logiche consente di **ridurre i ritardi**, migliorando l’efficienza del circuito.
#### Circuiti combinatori e sequenziali
- **Circuiti combinatori**: L’uscita dipende solo dagli **ingressi correnti** e non esiste memoria. Esempi includono addizionatori, moltiplicatori e decoder.
- **Circuiti sequenziali**: L’uscita dipende sia dagli ingressi correnti che dagli **stati precedenti**. Questi circuiti utilizzano **elementi di memoria** (flip-flop) per mantenere uno stato.
Nella realizzazione fisica dei circuiti logici, è importante considerare i **ritardi di propagazione**. Ogni porta logica introduce un piccolo ritardo tra l’ingresso e l’uscita, quindi più è complesso il circuito, maggiore sarà il tempo complessivo per ottenere il risultato finale.