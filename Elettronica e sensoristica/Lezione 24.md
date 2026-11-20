# Lavorazione digitale in sensoristica
Nell'ultima parte di questo corso di tecnica fisica, ci concentriamo sull'elaborazione digitale applicata alla sensoristica. Questo settore si occupa principalmente di acquisire, processare e confrontare dati provenienti dai sensori. Le operazioni principali includono confronti, analisi di differenze e applicazioni specifiche come il filtraggio e la trasformazione dei segnali. Una parte cruciale di questo processo è la conversione dei segnali analogici in segnali digitali, resa necessaria dall'interfacciamento con i sensori tecnologici moderni.
## Conversione analogico-digitale
L'informazione acquisita dai sensori, tipicamente analogica, viene digitalizzata per facilitarne l'elaborazione e la memorizzazione. I segnali digitali, essendo costituiti da cifre discrete, risultano più semplici da trasmettere e archiviare rispetto a quelli analogici. Esistono diverse rappresentazioni numeriche dei segnali digitali: binaria, decimale o altre. Nel nostro caso, ci concentriamo sul sistema binario, caratterizzato da due stati distinti (ad esempio, acceso/spento o alto/basso).
## Sistemi a segnale binario
Un segnale binario singolo può rappresentare lo stato di un sistema, come uno switch che può essere aperto o chiuso. Ad esempio, uno switch può permettere o interrompere il passaggio della corrente per accendere o spegnere una lampadina.
Quando si utilizzano più segnali binari, è possibile implementare operazioni logiche complesse. Ad esempio:
- Con **switch in serie**, si realizza una funzione logica **AND**, che permette il passaggio di corrente solo se tutti gli switch sono chiusi.
- Con **switch in parallelo**, si ottiene una funzione logica **OR**, che consente il passaggio di corrente se almeno uno degli switch è chiuso.
Questi principi di base possono essere estesi per creare sistemi più complessi con più ingressi, utilizzando combinazioni di serie e parallelo.
### Circuiti e porte logiche
I circuiti digitali utilizzano porte logiche per realizzare operazioni sui segnali. Le porte logiche di base includono:
- **AND**: restituisce "vero" se entrambi gli ingressi sono veri.
- **OR**: restituisce "vero" se almeno uno degli ingressi è vero.
- **NOT**: inverte lo stato logico del segnale.
Con queste porte elementari, è possibile costruire circuiti più complessi. Ad esempio, una porta **NOR** (Not-OR) è una combinazione di OR e NOT, che restituisce "vero" solo se tutti gli ingressi sono falsi. Qualsiasi circuito logico può essere realizzato utilizzando esclusivamente porte NOR, rendendola una delle basi della logica digitale.
### Realizzazione e analisi dei circuiti
Quando si analizzano i circuiti, è importante comprenderne il comportamento senza necessariamente conoscere tutti i dettagli interni. Questo consente di identificare la funzionalità principale e determinare i componenti necessari per la sua realizzazione. Ad esempio, il comportamento di un circuito può essere rappresentato con schemi circuitali che illustrano le connessioni tra le diverse porte logiche.
### Funzioni complesse con porte logiche
Le funzioni logiche più complesse possono essere realizzate combinando porte elementari in modi specifici. Ad esempio:
- Una porta **AND** può essere combinata con altre porte per implementare funzioni personalizzate.
- Utilizzando una serie di porte logiche, è possibile costruire sistemi complessi capaci di elaborare segnali multipli e prendere decisioni logiche basate su più ingressi.
### Diverse porte logiche
Le porte logiche sono componenti fondamentali per la realizzazione di circuiti digitali. Ecco una descrizione delle principali porte logiche e delle loro funzionalità:
- **Porta AND**: L'uscita è alta (1) solo se entrambi gli ingressi sono alti. In termini matematici: $$Y = A \cdot B$$
- **Porta OR**: L'uscita è alta (1) se almeno uno degli ingressi è alto. La relazione logica è: $$Y = A + B$$
- **Porta NOT**: Questa porta inverte il segnale d’ingresso. Se l’ingresso è 0, l’uscita sarà 1, e viceversa: $$Y = \lnot A$$
- **Buffer**: Un componente che replica l’ingresso sull’uscita, senza modificarne lo stato.
### Porte logiche complesse
Alcune porte logiche più complesse sono costruite combinando porte elementari:
- **Porta NAND**: Realizzata con una porta AND seguita da una porta NOT. La sua uscita è alta in tutti i casi tranne quando entrambi gli ingressi sono alti: $$Y = \lnot(A \cdot B)$$
- **Porta NOR**: Costruita con una porta OR seguita da una porta NOT. L’uscita è alta solo quando entrambi gli ingressi sono bassi: $$Y = \lnot(A + B)$$
- **Porta XOR** (OR esclusivo): L’uscita è alta solo quando gli ingressi sono diversi: $$Y = A \oplus B$$Questa porta è utile per confrontare due segnali e rilevarne differenze
- **Porta XNOR** (OR esclusivo negato): L’uscita è alta solo quando gli ingressi sono uguali: $$Y = \lnot (A \oplus B)$$
Queste porte vengono utilizzate, ad esempio, per verificare condizioni di eguaglianza fra segnali, come il confronto fra un valore misurato e una soglia preimpostata. 
#### Algebra di Boole e semplificazione
L'algebra di Boole è fondamentale per progettare e semplificare circuiti digitali. Essa consente di ridurre espressioni logiche complesse in forme più semplici, mantenendo inalterato il comportamento logico ma riducendo il numero di componenti richiesti. Le leggi di De Morgan, ad esempio, sono particolarmente utili nella semplificazione: $$\lnot(A + B) = \lnot A \cdot \lnot B$$$$\lnot(A \cdot B) = \lnot A + \lnot B$$
#### Logica combinatoria e sequenziale
I sistemi digitali possono essere classificati in:
1. **Logica combinatoria**: L'uscita dipende esclusivamente dagli ingressi correnti. Esempio: $$Y = A \cdot \lnot B + C$$
2. **Logica sequenziale**: L'uscita dipende sia dagli ingressi correnti che dallo stato precedente. Questo tipo di logica richiede l'uso di elementi di memoria, come i flip-flop, per mantenere lo stato del sistema.
#### Realizzazione di circuiti logici complessi
Per progettare circuiti complessi, si combinano più porte logiche elementari e complesse in catene o reti. Ad esempio, una funzione logica complessa potrebbe essere rappresentata come: $$Y = \lnot((A + B)\cdot C)$$Dove ogni termine rappresenta una componente del circuito. Seguendo questo principio, si possono concatenare più funzioni logiche per realizzare sistemi avanzati. 
#### Approcci grafici per la semplificazione delle espressioni logiche
Oggi analizziamo come semplificare graficamente espressioni logiche complesse. Questo approccio permette di individuare il metodo più efficiente per implementare una funzione logica, rappresentando visivamente i casi in cui l’uscita è vera o falsa. Ad esempio, è possibile costruire un’espressione logica basandosi su condizioni specifiche, come vedremo più avanti.
### Costruzione di espressioni logiche complesse
Un esempio pratico è la costruzione di una funzione logica complessa. Supponiamo di avere un’espressione logica composta da più operazioni. Un caso potrebbe essere: $$\lnot((A + \lnot B)\ \cdot(B \cdot C))$$Questa funzione logica si costruisce come segue:
1. Sommiamo $A$ e il complemento di $B$ ($\lnot B$)
2. Moltiplichiamo il risultato per $B \cdot C$
3. Complementiamo il risultato dell'intera operazione. 
Questo tipo di costruzione è utile per rappresentare combinazioni logiche complesse in modo sistematico. 
#### Comprensione della XOR (OR esclusivo)
La porta XOR restituisce un’uscita alta (1) solo quando i due ingressi sono diversi. Graficamente, questa funzione logica è descritta dalla tabella della verità: $$\text{XOR}: A \oplus B = (A \cdot \lnot B) + (\lnot A \cdot B)$$Ciò significa:
- Quando $A = 1$ e $B = 0$, o viceversa, l'uscita è 1. 
- Quando $A$ e $B$ sono uguali (entrambi 0 o entrambi 1), l'uscita è 0. 
Questo tipo di funzione viene utilizzato, ad esempio, per confrontare due valori o per implementare circuiti di confronto. 
#### Metodo alternativo: somma dei mintermini
Un altro approccio consiste nel rappresentare una funzione logica come somma di mintermini, cioè considerando i casi in cui l’uscita è alta (1). Ad esempio, per una funzione logica definita dalla tabella della verità, si individuano le combinazioni degli ingressi che portano a un’uscita alta e si scrivono i rispettivi termini booleani. Se $A, B$ e $C$ rappresentano gli ingressi. 
- Quando l'uscita  alta per $A = 1, B = 0$ e $C = 1$, aggiungiamo il termine: $$A \cdot \lnot B \cdot C$$
- Quando l'uscita è alta per altre combinazioni, sommiamo i termini corrispondenti. 
L'espressione completa sarà quindi una somma logica di questi termini. 
#### Ottimizzazione e semplificazione
La semplificazione delle espressioni logiche è cruciale per progettare circuiti più efficienti. Ad esempio, applicando le leggi di De Morgan, possiamo semplificare un’espressione come: $$\lnot(A \cdot B) + C$$In: $$\lnot A + \lnot B + C$$Questa semplificazione riduce il numero di porte logiche necessarie nel circuito. 
#### Importanza della scelta della rappresentazione logica
La scelta di come rappresentare una funzione logica influisce direttamente sull’efficienza del circuito. Ad esempio:
- Una funzione semplificata utilizza meno porte logiche, riducendo i costi e migliorando le prestazioni.
- Una rappresentazione complessa può richiedere più componenti, aumentando il consumo energetico e la difficoltà di implementazione.
Conoscere le diverse tecniche di rappresentazione logica, come la somma di mintermini o l’uso delle leggi booleane, permette di progettare circuiti ottimizzati per esigenze specifiche.
### Realizzazione di funzioni logiche complesse
Le funzioni logiche possono essere costruite combinando diversi ingressi e operazioni. Ad esempio, per rappresentare un’espressione logica complessa come: $$(A \cdot \lnot C) + (\lnot A \cdot B) + (A \cdot B \cdot C)$$si identificano i casi in cui l’uscita è alta (1) e si scrivono i relativi termini booleani. Ogni termine corrisponde a una combinazione di ingressi che soddisfa la funzione.
#### Metodo per la semplificazione
L’espressione risultante può essere semplificata, ma anche senza farlo è possibile implementarla direttamente in un circuito logico. Per realizzarla:
1. Costruiamo una porta AND per ciascun termine dell’espressione.
2. Combiniamo i risultati di queste porte AND utilizzando una porta OR finale.
Questo approccio consente di rappresentare qualsiasi funzione logica come una somma di prodotti (SOP), una forma standard nell’algebra di Boole.
### Funzioni logiche con minimi termini
Quando realizziamo funzioni logiche complesse, possiamo utilizzare i minimi termini per semplificare il design:
- **Mintermini**: Sono le combinazioni di ingressi che rendono l’uscita alta. Ogni minitermine corrisponde a una riga della tabella della verità.
- La funzione logica è quindi una somma logica di tutti i minitermini con uscita alta.
Ad esempio, per una funzione con ingressi $A, B, C$, i mintermini potrebbero essere: 
- $A \cdot \lnot B \cdot C$
- $\lnot A \cdot B \cdot C$
Combinando questi termini, otteniamo la funzione logica. 
#### Rappresentazione circuitale
Le funzioni logiche possono essere implementate in circuiti utilizzando porte logiche elementari. Consideriamo la costruzione di una porta OR: 
- Una porta OR con ingressi $A$ e $B$ produce un'uscita alta se almeno uno degli ingressi è alto: $$Y = A + B$$
- Dal punto di vista circuitale, questa operazione può essere realizzata utilizzando interruttori collegati in parallelo: se almeno uno degli interruttori è chiuso, il circuito permette il passaggio della corrente. 
#### Implementazione con cascata
Per funzioni logiche con più ingressi, possiamo utilizzare una combinazione di porte:
- Porte OR in cascata per combinare ingressi multipli.
- Porte AND per calcolare prodotti logici di ingressi specifici.
#### Approccio grafico ed alternativo
Un metodo alternativo per rappresentare una funzione logica è disegnare il circuito corrispondente e osservare il comportamento degli ingressi. Ad esempio:
- Una **porta OR con tre ingressi** può essere costruita collegando più porte OR in cascata, oppure utilizzando una singola porta OR con tre ingressi.
- Una **porta AND** con più ingressi funziona analogamente, richiedendo la connessione di più ingressi a una singola porta.
#### Ottimizzazione elettrica
Le scelte progettuali influenzano il comportamento elettrico dei circuiti. Ad esempio:
- Una funzione logica implementata con un numero elevato di porte può richiedere maggiore energia e introdurre ritardi.
- La semplificazione delle espressioni logiche, utilizzando le leggi booleane, riduce la complessità del circuito e migliora le prestazioni.
Esempio di semplificazione: $$(A \cdot \lnot C) + (A \cdot C) \rightarrow A$$
#### Analisi delle espressioni logiche e tabella di verità
Ogni funzione logica può essere rappresentata come una somma di prodotti o come un prodotto di somme. Queste rappresentazioni derivano dalla **tabella della verità**, in cui ogni riga indica una combinazione di ingressi e la relativa uscita. La rappresentazione finale può essere costruita includendo solo i casi in cui l’uscita è alta (1).
Ad esempio, data la funzione logica con ingressi $A, B, C$, possiamo rappresentarla come: $$(A \cdot \lnot B \cdot C) + (\lnot A\cdot B \cdot C) + (A \cdot B \cdot \lnot C)$$Questo approccio consente di scrivere qualsiasi circuito come somma di mintermini (quando consideriamo solo i valori in cui l'uscita è alta). 
#### Ottimizzazione delle funzioni logiche
La costruzione diretta delle espressioni logiche può non essere ottimale. Ad esempio, una funzione espressa come: $$(A \cdot \lnot B \cdot C) + (\lnot A \cdot B \cdot C)$$Può essere semplificata combinando i termini in base ai fattori comuni: $$C \cdot ((A \cdot \lnot B) + (\lnot A \cdot B))$$In questo caso, il termine $(A \cdot \lnot B) + (\lnot A \cdot B)$ rappresenta una porta XOR, e la funzione può essere riscritta come: $$C \cdot (A  \oplus B)$$Questo tipo di semplificazione è fondamentale per ridurre il numero di componenti nel circuito. 
#### Circuiti con porte logiche uniformi
Ogni funzione logica può essere implementata utilizzando un solo tipo di porta logica, come NOR o NAND. Questo approccio si basa sul fatto che:
- Le porte NOR possono essere combinate per simulare tutte le altre porte logiche.
- Lo stesso vale per le porte NAND.
Ad esempio, una funzione come: $$\lnot(A + B) \cdot \lnot C$$
Può essere implementato utilizzano esclusivamente porte NOR, costruendo prima le negazioni e poi le combinazioni necessarie. 
#### Metodo per scrivere espressioni logiche
Per rappresentare una funzione logica complessa:
1. **Costruire la tabella della verità**: Identificare tutte le combinazioni di ingressi che producono un’uscita alta (1).
2. **Scrivere i mintermini**: Per ogni riga con uscita 1, scrivere il prodotto degli ingressi con i complementi appropriati.
3. **Sommare i mintermini**: Combinare tutti i mintermini per ottenere l’espressione logica.
Ad esempio, per una funzione con $A, B, C$: 
- Se $A = 1, B = 0, C = 1$, il mintermine sarà $A \cdot \lnot B \cdot C$
- Se $A = 0, B = 1, C = 1$, il mintermine sarà $\lnot A \cdot B \cdot C$
La funzione completa è quindi: $$(A \cdot \lnot B \cdot C) + (\lnot A \cdot B \cdot C)$$
#### Considerazioni sull'ottimizzazione
Non tutte le rappresentazioni sono ottimali dal punto di vista circuitale. L’ottimizzazione consente di:
- Ridurre il numero di porte logiche.
- Migliorare l’efficienza energetica del circuito.
- Diminuire i ritardi di propagazione.
Un esempio pratico è il seguente: $$(A + B + C) \cdot (A \cdot \lnot C) \cdot (\lnot B + C)$$Semplificando i termini, possiamo ottenere una rappresentazione più compatta. 
#### Approccio all'ottimizzazione delle espressioni logiche
L’ottimizzazione delle espressioni logiche consiste nel trovare la rappresentazione più efficiente di una funzione logica. Questo può essere fatto attraverso la semplificazione delle espressioni o tramite tecniche che garantiscono una rappresentazione ottimale per uno specifico circuito.
Un’espressione ottimizzata può essere ottenuta in diversi modi, ad esempio:
- Ricavandola direttamente dalla tabella della verità.
- Utilizzando leggi booleane per semplificare i termini.
- Combinando ingressi e termini comuni.
#### Creazione di espressioni a partire dalla tabella di verità
Quando si costruisce una funzione logica da una tabella della verità:
1. Si identificano i casi in cui l’uscita è alta (1).
2. Per ogni riga della tabella in cui l’uscita è 1, si scrive un minitermine.
3. I minitermini vengono combinati tramite un'operazione logica OR.
Ad esempio, per una tabella con ingressi $B, C, D$ e uscite alte in alcune righe, la funzione può essere scritta come: $$(B \cdot \lnot C \cdot D) + (\lnot B \cdot C \cdot \lnot D) + (\lnot B \cdot \lnot C \cdot D)$$
##### Semplificazione delle espressioni logiche
La semplificazione consente di ridurre il numero di componenti logici necessari per implementare il circuito. Consideriamo l'esempio precedente: $$(B \cdot \lnot C \cdot D) + (\lnot B \cdot C \cdot \lnot D) + (\lnot B \cdot \lnot C \cdot D)$$Questa espressione può essere semplificata identificando termini comuni:
1. Raggruppiamo ($\lnot B \cdot \lnot C \cdot D$) e $(B \cdot \lnot C \cdot D)$: $$\lnot C \cdot D \cdot (B + \lnot B)$$Poichè $B + \lnot B = 1$, si semplifica a: $$\lnot C \cdot D$$
2. L'espressione semplificata diventa: $$\lnot C \cdot D + (\lnot B \cdot C \cdot \lnot D)$$
#### Implementazione circuitale
Le espressioni semplificate possono essere utilizzate per progettare circuiti più efficienti:
- Una porta AND rappresenta un prodotto logico.
- Una porta OR rappresenta una somma logica.
- Le negazioni ($\lnot A$) possono essere implementare con porte NOT. 
Ad esempio, l'espressione semplificata: $$\lnot C \cdot D + (\lnot B \cdot C \cdot \lnot D)$$Richiede:
1. Una porta AND per calcolare $\lnot C \cdot D$
2. Una porta AND per $\lnot B \cdot C \cdot \lnot D$
3. Una porta OR per combinare i due termini
#### Applicazione della logica NOR
Un'altra tecnica consiste nell’utilizzare porte NOR per implementare qualsiasi funzione logica. Questo approccio sfrutta il fatto che le porte NOR sono universali e possono essere utilizzate per costruire tutte le altre porte logiche.
Ad esempio, un circuito basato esclusivamente su porte NOR potrebbe essere costruito rappresentando l’espressione logica in termini di NOR. Se l’espressione originale è: $$\lnot(A + B) + C$$Questa può essere scritta come: $$\text{NOR}(A, B) + C$$
#### Considerazioni sull'ottimizzazione
L’ottimizzazione delle espressioni logiche non sempre garantisce una soluzione unica. Diversi metodi di semplificazione possono portare a risultati diversi, ciascuno con vantaggi specifici:
- Riduzione del numero di porte logiche.
- Miglioramento della velocità del circuito.
- Riduzione del consumo energetico.
Per ottenere il risultato ottimale, è necessario considerare il contesto specifico e i vincoli del progetto.
### Costruzione e analisi di sistemi logici
Quando si analizza un sistema logico, è fondamentale rappresentare le relazioni tra gli ingressi e le uscite in modo chiaro e sistematico. Questo processo può essere gestito attraverso:
1. L'uso di una tabella della verità per elencare tutte le possibili combinazioni di ingressi.
2. La definizione di un'espressione logica che descriva il comportamento del sistema.
#### Generazione della tabella della verità
Supponiamo di avere un sistema con $n$ ingressi. Per rappresentare il comportamento del sistema:
1. Creiamo una tabella bidimensionale che elenca tutte le possibili combinazioni di valori degli ingressi.
2. Assegniamo un valore all’uscita per ogni combinazione.
Ad esempio, con tre ingressi $A, B, C$, possiamo generare una tabella di verità ad 8 righe (una per ogni combinazione dei valori binari di ingressi). 

| $A$ | $B$ | $C$ | Uscita |
| --- | --- | --- | ------ |
| 0   | 0   | 0   | 1      |
| 0   | 0   | 1   | 0      |
| 0   | 1   | 0   | 1      |
| 0   | 1   | 1   | 0      |
| 1   | 0   | 0   | 1      |
| 1   | 0   | 1   | 0      |
| 1   | 1   | 0   | 1      |
| 1   | 1   | 1   | 0      |

#### Raggruppamenti e minimizzazione delle espressioni
Una volta completata la tabella della verità, possiamo utilizzare tecniche di minimizzazione per ridurre la complessità dell’espressione logica:
1. **Raggruppamenti**: Identificare termini adiacenti che differiscono per un solo bit.
2. **Karnaugh Map**: Creare una mappa di Karnaugh per visualizzare le relazioni tra i termini e semplificare l’espressione.
##### Regole di raggruppamento
Per ottenere dei raggruppamenti validi
- I gruppi devono contenere $2^n$ celle (1, 2, 4, 8, ecc)
- Ogni cella deve differire da quelle adiacenti per un singolo bit. 
Ad esempio, se $A, B, C$ sono gli ingressi, un raggruppamento potrebbe anche portare alla semplificazione: $$(A \cdot B) + (A \cdot \lnot B) \rightarrow A$$
#### Espressioni logiche derivanti dalla tabella
Una funzione logica può essere costruita sommando i **minitermini**, ovvero i prodotti che descrivono le combinazioni di ingressi che portano l'uscita a 1. Ad esempio: $$F(A, B, C) = (A \cdot \lnot B \cdot C) + (\lnot A \cdot B \cdot C)$$
Questa espressione può essere semplificata identificando fattori comuni: $$F(A, B, C) = C \cdot ((A \cdot \lnot B) + (\lnot A \cdot B))$$
#### Raggruppamenti non validi
Non tutti i raggruppamenti sono validi:
- Se un gruppo contiene celle che differiscono per più di un bit, non è accettabile.
- I raggruppamenti validi devono mantenere la coerenza con le leggi booleane.
Ad esempio:
- Un gruppo di 4 celle è valido solo se queste celle differiscono per un singolo bit rispetto alle loro adiacenti.
- Se differiscono per due o più bit, il raggruppamento non è accettabile.
#### Implementazione circuitale
Una volta ottenuta l'espressione logica semplificata, questa può essere implementata in un circuito logico utilizzando porte logiche:
- **AND** per il prodotto logico.
- **OR** per la somma logica.
- **NOT** per la negazione.
Se la funzione è semplificata a: $$F(A, B, C) = C \cdot (A \oplus B)$$Il circuito richiederà 
1. Una porta XOR per calcolare $A \oplus B$
2. Una porta AND per combinare $C$ con $A \oplus B$ 
#### Analisi delle mappe di Karnaugh e ottimizzazione
##### Funzionamento di base delle mappe di Karnaugh
Le mappe di Karnaugh sono strumenti utili per semplificare espressioni logiche derivanti da tabelle della verità. Ogni cella della mappa rappresenta una combinazione di ingressi, e i valori di uscita (1 o 0) definiscono il comportamento del sistema. Per ridurre la complessità di un’espressione logica:
1. I gruppi validi vengono formati unendo celle adiacenti che differiscono per un singolo bit.
2. I gruppi devono contenere un numero di celle pari a una potenza di due (1,2,4,8,…). 
#### Rappresentazione dei termini nelle mappe
Consideriamo un sistema con quattro ingressi ($A, B, C, D$):
- Ogni riga della mappa corrisponde a una combinazione di ingressi.
- Le celle contenenti 1 rappresentano le combinazioni per cui l’uscita è alta.
- Le celle vengono raggruppate per semplificare i termini logici.
#### Formazione dei gruppi
1. **Gruppo 1:** unisce celle che differiscono per un bit, ad esempio: $$(A \cdot B \cdot \lnot C \cdot D) \quad \text e \quad (A \cdot B \cdot C \cdot \lnot D)$$Questo gruppo si semplifica in: $$A \cdot B \cdot (C + \lnot C) \quad \rightarrow A \cdot B$$
2. **Gruppo 2**: unisce altre celle valide come: $$(\lnot A \cdot B \cdot \lnot C \cdot D) \quad \text e \quad (\lnot A \cdot B \cdot C \cdot \lnot D)$$Semplificando: $$\lnot A \cdot B$$
#### Espressioni logiche ottimizzate
Dopo aver identificato i gruppi, possiamo scrivere l’espressione logica semplificata. Ad esempio, una funzione che ha 1 per alcune combinazioni potrebbe essere scritta come: $$F (A, B, C, D) = A \cdot B + \lnot A \cdot B$$Questa rappresentazione è più compatta rispetto a elencare i mintermini individualmente. 
#### Regole per i raggruppamenti
**Potenza di Due**: I gruppi validi devono contenere $2^n$ celle (1, 2, 4, 8,...)
**Differenza di un bit**: le celle unite in un gruppo devono differire per un solo bit. 
Esempio: 
- $A \cdot \lnot B \cdot C$ e $A \cdot B \cdot C$ sono adiacenti perchè differiscono solo per B. 
- Si combinano in $A \cdot C$. 
#### Interpretazione delle mappe
Le mappe di Karnaugh permettono di visualizzare facilmente le ottimizzazioni: 
- **Celle adiacenti**: i valori 1 vicini possono essere raggruppati per eliminare variabili ridondanti. 
- **Esclusione di variabili**: se una variabile non influisce sul risultato, può essere eliminata. 
Ad esempio: $$F(A, B, C, D) = (A \cdot B) + (\lnot A \cdot B)$$Può essere semplificato ulteriormente come: $$F(A, B, C, D) = B$$
#### Analisi dei gruppi delle mappe di Karnaugh
Le mappe di Karnaugh consentono di semplificare le espressioni logiche rappresentando visivamente i gruppi di valori logici che producono un'uscita alta. Ogni gruppo è composto da celle adiacenti che rispettano specifiche regole di variazione dei bit.
##### Creazione di gruppi efficienti
Un gruppo è considerato efficiente se soddisfa le seguenti condizioni:
1. Le celle del gruppo differiscono per **un solo bit** tra gli ingressi.
2. Il numero di celle nel gruppo deve essere una potenza di due ($1, 2, 4, 8, \dots)$. 
Esempio:
Un gruppo i 4 celle può essere formato se: 
- Il bit A passa da 0 a 1
- Il bit C passa da 0 a 1
Questo tipo di raggruppamento consente di semplificare l'espressione booleana in una forma più compatta. 
#### Esempio di semplificazione
Consideriamo un gruppo di 4 celle con ingressi A, B, C, D. Supponiamo che il gruppo includa i seguenti valori: 
- $A = 0, B = 1, C = 0, D = 1$
- $A = 0, B = 1, C = 1, D = 1$
- $A = 1, B = 1, C = 0, D = 1$
- $A = 1, B = 1, C = 1, D = 1$
In questo caso, il gruppo differisce per i bit $A$ e $C$, mentre $B$ e $D$ rimangono costanti. L'espressione booleana semplificata sarà: $$F(A, B, C, D) = B \cdot D$$
### Gruppi consentiti e non consentiti
#### Gruppi consentiti
Un gruppo è considerato valido se rispetta le regole di adiacenza e potenza di due. Ad esempio:
- Un gruppo di 4 celle che differisce solo per i bit A e C
- Un gruppo di 8 celle che differisce per A, B, ma non per C e D
Esempio: un gruppo con:
- A = 0, 1
- B = 0
- C = 0, 1
- D = 1 risulterà in $$F(A, B, C, D) = \lnot B \cdot D$$
##### Gruppi non consentiti
Un gruppo non è valido se:
- Differisce per più di un bit tra le celle adiacenti.
- Non contiene un numero di celle pari a una potenza di due.
#### Raggruppamenti e dipendenze
I gruppi identificano quali ingressi influenzano l'uscita. Ad esempio:
- Se un gruppo include celle con lo stesso valore di B e D, ma varia in A e C, l'uscita dipende solo da B e D
Esempio di dipendenze:
- Un gruppo di 4 celle con A e C variabili, ma B = 1 e D = 0, porterà a: $$F(A, B, C, D) = B \cdot \lnot D$$
#### Esempi di espressioni semplificate
Supponiamo di avere una mappa con più gruppi: 
1. Gruppo da 4 celle: dipendente da A e D $$F(A, B, C, D) = A \cdot D$$
2. Gruppo da 2 celle: dipende da B, C, e D: $$F(A, B, C, D) = \lnot A \cdot B \cdot C \cdot D$$
3. Singola cella: dipendente da tutti gli ingressi: $$F(A, B, C, D) = \lnot A \cdot \lnot B \cdot C \cdot D$$
#### Regole di gruppi validi
1. **Potenza di due**: i gruppi devono contenere $2^n$ celle (1, 2, 4, 8,...)
2. **Adiacenza**: la celle devono differire per un solo bit
3. **Ridondanza**: i gruppi possono sovrapporsi per ottenere una semplificazione massima
Esempio: 
- Due gruppi sovrapposti, uno di 4 celle e uno di 2 celle, semplificano: $$F(A, B, C, D) = A \cdot D + \lnot A \cdot B$$
#### Esemplificazione delle espressioni logiche tramite mappe di Karnaugh
##### Importanza dei gruppi nelle mappe di Karnaugh
Nelle mappe di Karnaugh, la dimensione dei gruppi influisce direttamente sulla semplificazione delle espressioni logiche:
1. **Gruppi più grandi**: Consentono di eliminare più variabili, riducendo la complessità dell'espressione.
    - Un gruppo di 4 celle rappresenta un'espressione con 2 variabili.
    - Un gruppo di 2 celle rappresenta un'espressione con 3 variabili.
    - Un singolo 1 rappresenta un'espressione con tutte le variabili.
2. **Gruppo completo**: Un unico gruppo che copre tutte le celle con valore 1 rappresenta una funzione costante.
Esempio:  
Un gruppo da 4 celle può essere rappresentato come: $$F(A, B, C, D) = B \cdot \lnot D$$
#### Regole per la formazione dei gruppi
Per creare gruppi validi:
- **Potenza di Due**: Ogni gruppo deve contenere $2^n$ celle ($1, 2, 4, 8, \dots$).
- **Celle Adiacenti**: Le celle devono differire per un solo bit.
- **Nessuna Ridondanza**: Ogni 1 deve essere incluso nel minor numero di gruppi possibile.
Un gruppo che non rispetta queste regole non è valido. Ad esempio, tre celle adiacenti non possono formare un gruppo, ma possono essere incluse in due gruppi separati.
#### Costruzione della mappa di Karnaugh
- **Definizione della Mappa**: Creiamo una mappa con A e B sulle righe e C e D sulle colonne
- **Inserimento dei Valori**: Posizioniamo 1 nelle celle corrispondenti alle combinazioni di ingressi che producono un'uscita alta.
- **Identificazione dei gruppi**: uniamo le celle con valori 1 in gruppi validi
Esempio di mappa: 

| $AB \setminus CD$ | 00  | 01  | 11  | 10  |
| ----------------- | --- | --- | --- | --- |
| 00                | 1   | 1   | 0   | 0   |
| 01                | 1   | 0   | 0   | 1   |
| 11                | 0   | 1   | 1   | 0   |
| 10                | 0   | 0   | 1   | 1   |
#### Esempio di raggruppamento e semplificazione
Supponiamo di avere la seguente con 1 posizionati come sopra. Formiamo i gruppi:
1. **Gruppo 1**: le celle in AB = 00, CD = 00, 01: $$F_1 = \lnot A \cdot \lnot B \cdot \lnot D$$
2. **Gruppo 2**: le celle in AB = 01, CD = 00, 10: $$F_2 = \lnot A \cdot B \cdot C$$
Combinando i termini: $$F(A, B, C, D) = F_1 + F_2 = \lnot A \cdot \lnot B \cdot \lnot D + \lnot A \cdot B \cdot C$$
#### Creazione di gruppi ottimali
Per ottenere la semplificazione ottimale:
1. Identificare i gruppi più grandi possibili.
2. Assicurarsi che ogni 1 nella mappa sia incluso in almeno un gruppo.
3. Minimizzare il numero di variabili nei termini risultanti.
Esempio: Se un gruppo copre tutte le celle con $AB = 00$, allora: $$F(A, B, C, D) = \lnot A \cdot \lnot B$$
#### Applicazione delle mappe specifiche
Supponiamo di avere la seguente mappa:

| AB \ CD | 00  | 01  | 11  | 10  |
| ------- | --- | --- | --- | --- |
| 00      | 1   | 1   | 0   | 0   |
| 01      | 1   | 0   | 0   | 1   |
| 11      | 0   | 1   | 1   | 0   |
| 10      | 0   | 0   | 1   | 1   |
Formiamo i gruppi: 
1. **Gruppo 1**: celle in AB = 00, CD = 00, 01: $$F_1 = \lnot A \cdot \lnot B$$
2. **Gruppo 2**: celle in AB = 01, CD = 00, 10: $$F_2 = \lnot A \cdot B \cdot D$$
L'espressione finale sarà: $$F(A, B, C, D) = \lnot A \cdot \lnot B + \lnot A \cdot B \cdot D$$
#### Analisi della funzione booleana e semplificazione
##### Identificazione dei gruppi nella mappa di Karnaugh
Quando si costruisce una funzione booleana, uno dei primi passi è identificare i gruppi nella mappa di Karnaugh:
- **Gruppi grandi**: Coprono più celle e riducono il numero di variabili nell’espressione logica.
- **Gruppi piccoli**: Mantengono più variabili ma permettono di includere tutte le combinazioni non ancora coperte.
Esempio:
1. **Gruppo 1**: Questo gruppo è grande e copre un insieme in cui la variabile $C$ varia. Non dipende da C o A, ma dipende da B. $$F_1 = B$$
2. **Gruppo 2**: un gruppo più piccolo che dipende da A negato e da C: $$F_2 = \lnot A \cdot C$$
3. **Gruppo 3**: un altro gruppo che dipende da A e dal complemento di C $$F_3 = A \cdot \lnot C$$
#### Semplificazione della funzione booleana
Combinando i termini identificati, otteniamo l’espressione logica semplificata: $$F(A, B, C) = B + (\lnot A \cdot C) + (A \cdot \lnot C)$$
In questo caso, possiamo notare che i termini $\lnot A \cdot C$ e $A \cdot \lnot C$ formano una porta XOR: $$F(A, B, C) = B + (A \oplus C)$$
#### Comportamento della funzione XOR
La funzione XOR, $A \oplus C$, produce un'uscita alta (1) quando A e C sono diversi: 
- Se A = 0 e C = 1, l'uscita è 1. 
- Se A = 1 e C = 0, l'uscita è 1. 
Quando A e C sono uguali (entrambi 0 o entrambi 1), l'uscita è 0. 
#### Creazione della mappa di Karnaugh e ottimizzazione
- **Costruzione della Mappa**:
    - Definiamo gli ingressi A, B, e C.
    - Posizioniamo i valori di uscita (1 o 0) nelle celle corrispondenti.
- **Formazione dei Gruppi**:
    - Identifichiamo i gruppi massimi possibili:
        - Gruppi da 4 celle.
        - Gruppi da 2 celle.
        - Singoli punti se necessario.
- **Espressione Finale**: La funzione è quindi rappresentata come:$$F(A, B, C) = B + A \oplus C$$
#### Considerazioni sull'efficienza
L’ottimizzazione della funzione booleana riduce il numero di porte logiche necessarie per implementare il circuito. Questo porta a:
- **Risparmio di risorse hardware**: Meno porte logiche significano circuiti più semplici e meno costosi.
- **Efficienza energetica**: Circuiti più semplici consumano meno energia.
- **Prestazioni migliorate**: Ridotti ritardi di propagazione.
#### Funzionamento delle porte logiche e gestione dei ritardi
##### Realizzazione di porte logiche con Switch
Le porte logiche possono essere rappresentate attraverso schemi basati su interruttori (switch). Un esempio comune è la porta AND:
- La porta AND consente il passaggio del segnale in uscita solo se entrambi gli ingressi sono attivi (1).
- Con switch in serie, l’uscita è alta solo quando tutti gli switch sono chiusi.
Esempio:
1. **Ingresso** $A = 1, B = 1$: l'uscita è alta (1)
2. **Ingresso** $A = 1, B = 0$: l'uscita è bassa (0), poiché uno degli switch è aperto. 
##### Ritardo delle porte logiche
Ogni porta logica introduce un ritardo nel tempo di propagazione del segnale:
- **Porte semplici (NOT)**: Ritardo minimo.
- **Porte complesse (AND, OR)**: Ritardo maggiore, poiché coinvolgono più componenti interni.
Il ritardo è un aspetto fisico dovuto ai limiti elettronici dei circuiti. Quando un segnale passa attraverso una porta:
1. Se $A = 0$ cambia a $A = 1$, il segnale potrebbe non aggiornarsi istantaneamente. 
2. Durante questo breve intervallo, l'uscita può risultare temporaneamente errata. 
#### Esempio di ritardo in cascata
Consideriamo un circuito con due segnali, $A$ e $A_{negato}$, in ingresso a una porta AND: 
- L'espressione logica è $A \cdot \lnot A$, che produce sempre 0. 
- Tuttavia, se $A$ cambia da 0 a 1, la propagazione del segnale attraverso l'inverter introduce  un ritardo. Durante questo tempo: 
	- $A = 1$ e $\lnot A = 1$ temporaneamente. 
	- L'uscita può risultare erroneamente 1. 
Questo fenomeno è noto come **glitch temporaneo**. 
#### Implicazioni dei ritardi nei circuiti logici
1. **Errori Temporanei**: I ritardi possono causare stati intermedi non previsti, generando errori temporanei.
2. **Cascata di Errori**: In un circuito con porte logiche in cascata, un glitch su una porta può propagarsi e causare ulteriori errori.
3. **Soluzioni**:
    - **Sincronizzazione**: Utilizzare segnali di clock per garantire che i segnali siano valutati solo dopo che tutti i ritardi si sono stabilizzati.
    - **Progettazione Accurata**: Ridurre i ritardi utilizzando circuiti più semplici.
#### Applicazione nei sistemi binari
Nel contesto digitale, i ritardi sono particolarmente rilevanti nei sistemi binari, come nei contatori o nei sommatori:
- **Sommatori**: Se si sommano due numeri binari, il ritardo può influenzare il riporto (carry)
	- Esempio: somma di 1 + 1
		- L'uscita diretta è 0 (somma dei bit)
		- Il riporto è 1, ma potrebbe essere ritardato. 
### Realizzazione di Half-adder e full-adder
#### Concetti preliminari
Gli **adder** (sommatore) sono circuiti logici fondamentali per l’aritmetica digitale. Si dividono principalmente in:
1. **Half-Adder**:
    - Somma due bit $A$ e $B$
    - Non considera il riporto in ingresso ($C_{in}$)
2. **Full-adder**:
	1. Somma due bit A e B includendo un riporto in ingresso ($C_{in}$)
##### Funzionamento di un Half-Adder
Un Half-adder calcola: 
- La somma $S$ come XOR dei due bit: $$S = A \oplus B$$
- Il riporto C come AND dei due bit: $$C = A \cdot B$$Esempio di tabella della verità per un half-adder:

| A   | B   | S (Somma) | C (Riporto) |
| --- | --- | --------- | ----------- |
| 0   | 0   | 0         | 0           |
| 0   | 1   | 1         | 0           |
| 1   | 0   | 1         | 0           |
| 1   | 1   | 0         | 1           |
#### Funzionamento di un full adder
Il full-adder estende il concetto dell’half-adder includendo un riporto in ingresso $C_{in}$. Calcola: 
- La somma $S$: $$S = (A \oplus B) \oplus C_{in}$$
- Il riporto in uscita $C_{out}$: $$C_{out} = (A \cdot B) + (C_{in} \cdot (A \oplus B))$$
Tabella della verità per un full-adder: 

| A   | B   | $C_{\text{in}}$​ | S (Somma) | $C_{\text{out}}$​ (Riporto) |
| --- | --- | ---------------- | --------- | --------------------------- |
| 0   | 0   | 0                | 0         | 0                           |
| 0   | 0   | 1                | 1         | 0                           |
| 0   | 1   | 0                | 1         | 0                           |
| 0   | 1   | 1                | 0         | 1                           |
| 1   | 0   | 0                | 1         | 0                           |
| 1   | 0   | 1                | 0         | 1                           |
| 1   | 1   | 0                | 0         | 1                           |
| 1   | 1   | 1                | 1         | 1                           |
#### Implementazione circuitale
##### Half-adder
Un half-adder può essere implementato con due porte logiche:
- XOR per calcolare la somma.
- AND per calcolare il riporto.
Schema logico: $$S = A \oplus B, \quad C = A \cdot B$$
##### Full-Adder
Un full-adder può essere costruito combinando due half-adder:
1. Il primo half-adder somma A e B, generando $S_1$ e $C_1$: $$S_1 = A \oplus B, \quad C_1 = A \cdot B$$
2. Il secondo half-adder somma $S_1$ e $C_{in}$, producendo $S$ e $C_2$: $$S = S_1 \oplus C_{in}, \quad C_2 = S_1 \cdot C_{in}$$
3. Il riporto in uscita è dato da: $$C_{out} = C_1 + C_2$$
#### Uso delle mappe di Karnaugh per progettare un full-adder
Le mappe di Karnaugh possono essere utilizzate per semplificare le espressioni booleane di $S$ e $C_{out}$. Per esempio
- Per S, la mappa di Karnaugh conferma che: $$S = (A \oplus B) \oplus C_{in}$$
- Per $C_{out}$, la semplificazione porta a: $$C_{out} = (A \cdot B) + (C_{in} \cdot (A \oplus B))$$
#### Utilizzo delle mappe di Karnaugh per somma e riporto
Per progettare circuiti come l’**half-adder** o il **full-adder**, utilizziamo due mappe di Karnaugh:
1. Una per la somma (S)
2. Una per il riporto $C_{out}$
##### Mappa per il riporto $C_{out}$
La mappa del riporto indica i casi in cui $C_{out} = 1$
- $C_{out}$ è alto quando: 
	- $A = 1$ e $B = 1$
	- $C_{in} = 1$ e $A = 1$
	- $C_{in} = 1$ e $B = 1$
L'espressione logica semplificata per il riporto è: $$C_{out} = (A \cdot B) + (C_{in} \cdot (A + B))$$
##### Mappa per la somma S
La somma S è alta in base alla combinazione di A, B, e $C_{in}$
- La somma si calcola come XOR fra i valori
- Espressione logica: $$S = A \oplus B \oplus C_{in}$$
#### Espressioni booleane dettagliate
##### Riporto ($C_{out}$)
Utilizzando le mappe di Karnaugh:
1. **Termini principali**: $$C_{out} = (A \cdot B) + (C_{in} \cdot A) + (C_{in} \cdot B)$$
2. **Semplificazione**: Applicando le leggi di De Morgan e la proprietà distributiva, otteniamo: $$C_{out} = (A \cdot B) + (C_{in} \cdot (A + B))$$
##### Somma 
1. **Espressione base**: $$S = (A \oplus B) \oplus C_{in}$$
2. **Dettaglio dei termini XOR**: $$S = (\lnot A \cdot B + A \cdot \lnot B) \oplus C_{in}$$
##### Progettazione circuitale
###### Realizzazione con porte logiche elementari
Il circuito può essere costruito utilizzando porte logiche elementari:
- **Somma**
	- Due porte XOR in cascata: 
		1. La prima XOR calcola $A \oplus B$
		2. La seconda XOR combina il risultato con $C_{in}$
- **Riporto** ($C_{out}$)
	- Una porta OR per combinare i termini $A \cdot B$ e $C_{in} \cdot (A + B)$
##### Circuito completo (full-adder)
Il full-adder può essere costruito combinando:
1. Un **half-adder** per calcolare la somma iniziale ($S_1 = A \oplus B$) e il riporto parziale ($C_1 = A \cdot B$)
2. Un secondo **half adder** per sommare $S_1$ e $C_{in}$, ottenendo S. 
3. Un'operazione OR fra $C_1$ e il riporto generato dal secondo half-adder per ottenere $C_{out}$
##### Ottimizzazioni con le leggi di De Morgan
Utilizzando le leggi di De Morgan, possiamo ulteriormente ottimizzare le espressioni per implementare i circuiti con meno porte logiche:
1. **Somma**: $$S = A \oplus B \oplus C_{in}$$
2. **Riporto**: $$C_{out} = (A \cdot B) + (C_{in} \cdot (A + B))$$
#### Progettazione del sommatore a cascata con carry propagation
##### Concetto di somma bit per bit
In un sommatore digitale, ogni **bit di ingresso** contribuisce alla somma finale attraverso una catena di operazioni logiche:
1. Il **primo bit** (meno significativo) viene sommato senza alcun riporto in ingresso. Questo può essere gestito con un **half-adder**.
2. I successivi bit utilizzano il riporto generato dal bit precedente, richiedendo quindi un **full-adder** per includere il riporto in ingresso.
##### Struttura del sommatore a cascata
Un sommatore con carry propagation è organizzato in una catena di **full-adder** e un **half-adder** iniziale:
- **Primo bit ($A_0, B_0$​)**: Viene sommato usando un **half-adder**, poiché non esiste un riporto in ingresso. $$S_0 = A_0 \oplus B_0, \quad C_1 = A_0 \cdot B_0$$
- **Bit intermedi** ($A_1, B_1, \dots, A_{n-1}, B_{n - 1}$): **)**: Utilizzano un **full-adder** che include il riporto generato dal bit precedente. $$S_i = (A_i \oplus B_i) \oplus C_i, \quad C_{i + 1} = (A_i \cdot B_i) + (C_i \cdot (A_i \oplus B_i))$$
- **Ultimo bit** ($A_n, B_n$): Genera il riporto finale $C_{n + 1}$, che rappresenta il bit più significativo del risultato. 
#### Propagazione del carry
Per ogni bit:
1. L’**half-adder** o il **full-adder** calcola:
    - La somma parziale
    - Il riporto
2. Il **riporto** si propaga lungo la catena fino all'ultimo stadio, determinando così il risultato finale. 
Esempio per un sommatore a 4 bit: 
- Ingressi: $A = A_3 A_2 A_1 A_0 , B= B_3 B_2 B_1 B_0$
- Uscite: Somma $S = S_3S_2S_1S_0$ e carry out ($C_4$)
Schema: 
- Primo stadio: $A_0, B_0$ (half adder)
- Secondo stadio: $A_1, B_1, C_1$ (full adder)
- Terzo stadio: $A_2, B_2, C_2$ (full adder)
- Quarto stadio: $A_3, B_3, C_3$ (full adder)
#### Considerazioni sul propagatore di Carry (carry propagate)
Il **carry propagate** è un meccanismo che influenza la velocità del calcolo:
- **Vantaggio**: Il circuito è semplice da progettare e implementare.
- **Svantaggio**: Il tempo di propagazione del carry può essere significativo nei circuiti con molti bit, causando ritardi.
Per mitigare questo problema, si possono usare sommatrici avanzate come il **carry look-ahead adder**.
#### Semplificazione dell'operazione di somma
Un'importante ottimizzazione nell’implementazione logica consiste nell’utilizzare il risultato dell’operazione XOR: $$S = A \oplus B \oplus C_{in}$$Questo permette di minimizzare il numero di porte logiche necessarie e ridurre sia in costi energetici, che ini etmpi di propagazione del segnale. 
##### Vantaggi dell'ottimizzazione
1. **Efficienza energetica**: Minore consumo di energia dovuto a un numero ridotto di componenti attivi.
2. **Velocità**: La riduzione delle porte logiche diminuisce il tempo complessivo necessario per calcolare la somma.
3. **Semplicità circuitale**: Una struttura più compatta e facile da progettare.
#### Struttura del carry-lookahead
Un sistema ottimizzato per il calcolo del riporto è il **carry-lookahead adder**, che riduce il tempo di propagazione del carry calcolandolo in parallelo: $$C_{out} = (A \cdot B) + (C_{in} \cdot (A + B))$$Questo schema evita la propagazione sequenziale del carry, migliorando le prestazioni nei circuiti a più bit.
#### Applicazione pratica
Un **full-adder** implementato in cascata genera i risultati $S$ e $C_{out}$ (riporto) bit per bit. Ogni stadio riceve il carry generato dal precedente, calcolando: 
 - S usando una porta XOr a più ingressi
 - $C_{out}$ con una combinazione di porte AND e OR. 