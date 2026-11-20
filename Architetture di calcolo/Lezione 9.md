# Mappature delle tabelle di verità
Si veda come le combinazioni delle variabili input vengano disposte e numerate così da creare una mappa di Karnaugh, anche a partire da una tabella di verità fino a un massimo di 6 variabili (dove, avendo una tabella a 5 e 6 variabili si devono rispettivamente utilizzare 2 e 4 diverse mappe di Karnaugh). 
## Rappresentazione delle tabelle di verità
Le tabelle di verità sono un modo estremamente efficace per rappresentare una funzione logica. Ad esempio, la tabella di verità di una funzione logica a tre variabili (A, B, R) può essere composta a questo modo:

| A | B | R | Uscita |
|---|---|---|--------|
| 0 | 0 | 0 |   ?    |
| 0 | 0 | 1 |   ?    |
| 0 | 1 | 0 |   ?    |
| 0 | 1 | 1 |   ?    |
| 1 | 0 | 0 |   ?    |
| 1 | 0 | 1 |   ?    |
| 1 | 1 | 0 |   ?    |
| 1 | 1 | 1 |   ?    |

### Combinazione delle variabili
Quando le variabili sono solo due, la numerazione è semplice:
- A = 0, B = 0, R = 1
Tuttavia, con tre variabili, dobbiamo prestare attenzione al modo in cui numeriamo le combinazioni.
Inoltre, dobbiamo anche garantire che due configurazioni adiacenti differiscano di al più un bit. 
## Mappa di Karnaugh
![[Pasted image 20240109175039.png]]
La mappa di Karnaugh è quindi una rappresentazione bidimensionale della tabella di verità, in cui i valori sui bordi raprpesentano combinazioni di variabili di input che differiscono al più di un bit dalla combinazione successiva. 
Questo è fondamentale per la successiva fase di iminimizzazione. 
Inoltre, quando si elencano le configuraizoni delle variabili din input su una riga o su una colonna, è importante che ogni singola configurazione adiacente all'altra differisca per al più di un bit. Questo garantisce che la mappa di Karnaugh possa essere utilizzata efficacemente per la semplificazione delle funzioni logiche. 
### Esempio pratico
![[Pasted image 20240109175339.png]]
Prendiamo, ad esempio, una tabella di verità a quattro variabili (p, q, r, s). Per leggere questa tabella, adottiamo un sistema di numerazione in cui '00' rappresenta p = 0 e q = 0; 01, invece, rappresenterebbe p = 0  e q = 1 e così via. Questo sistema, quindi, permetterebbe di rappresentare efficacemente tutte le combinazioni possibili delle variabili di input. 
### Funzionamento di un sommatore completo
Un sommatore completo è un circuito che accetta due bit di input, chiamata "A e B", e un bit di riporto del calcolo precedente, denominato "R". 
Il sommatore completo produce in uscita due valori: somma S e riporto successivo. Questo dispositivo è fondamentale per l'addizione di numeri binari nell'ALU. 
All'inizio del calcolo, il sommatore complete ricevere A = 1, B = 0  e R = 0. 
Il primo passaggio permetterà il calcolo della somma di A e B, che è uguale 1, e il riporto R1, che, invece, è uguale a 0. 
Questo risultato diventerà quindi input per il passaggio successivo
Nel secondo passaggio, il sommatore riceve A = 0, B = 1 e R = 0. Visto che il riporto precedente è uguale a 0, la somma sarà ancora 1 e il riporto successivo rimane comunque 0. 
Nel terzo passaggio, il sommatore riceve A = 1, B = 1 e R = 0. Dato che entrambi i bit di input sono 1 e il riporto precedente è 0, anche la somma sarà 0 ma il riporto successivo diverrà 1. 
Il processo quindi si ripete iterativamente per ciascuna coppia di bit di input, calcolando la somma e il riporto in modo consecutivo. Alla fine, otteniamo allora il risultato dell'addizione binaria. 
Il sommatore completo è quindi uno dei componenti chiave nelle architetture di calcolo e svolge un ruolo fondamentale nell'esecuzione di operazioni aritmetiche binarie. 
#### Applicazione delle tabelle di verità
Le tabelle di verità come quella del sommatore completo sono strumenti esenziali. Questi strumenti, infatti, forniscono una panoramica chiara dei risultati possibili in base alle variazioni delle variabili di input
### Analisi delle variabili in ingresso
Nel caso di sommatore completo, vediamo come le variabili di ingresso A, B e il riporto influenzino la generazione del riporto successivo, anche denotato come R'. Questa analisi dettagliata delle variabili d'ingresso è fondamentale per comprendere il funzionamento del sommatore completo
### Calcolare con precise operazioni
Grazie alle tabelle di verità, possiamo calcolare con precisione i risultati dell'operazioni, come l'addizione binaria, sui circuiti elettrici.
#### Generazione del riporto
Le tabelle di verità ci mostrano cmoe un riporto venga generato solo quando ci sono due valori in ingresso uguali a 1
### Utilizzo di mappa di Karnaught per il controllo di parità
La parità, rappresenta un bit aggiuntivo che indica se il numero di bit impostato su 1 è pari o dispari. Le tabelle di verità ci permettono di determinare in modo efficiente la parità di una sequenza di bit. 
#### Calcolo della parità
La parità è un cocnetto matematico importante che indica se il numero di bit impostati su 1 in una sequenza è pari o dispari. Ad esempio, quando tutti i bit sono 0, il numero di bit in 1 è dispari, quindi il valore di parità è 0, che rappresenta una sequenza pari. 
##### Funzione di calcolo
Nel calcolo della parità, utilizziamo tabelle di valori, ad esempio, per determinare la parità di una sequenza di bit. Se abbiamo un solo bit impostato su 1, il numero di bit in 1 è dispari, e quindi il valore di parità è 1, indicando una sequenza dispari. 
##### Applicazione pratica
Quando sommiamo due numeri decimali, sommiamo le loro cifre una per una. Se la somma delle cifre supera 9, otteniamo un riporto, che aggiungiamo alle cifre successive. Questo processo è fondamentale per le operazioni di somma binaria e implica il calcolo del riporto precedente, che può essere 0, e il risultato della somma. 
### Somma binaria
Il processo di somma binaria coinvolge un circuito che riceve due cifre di un numero, con ciascuna cifra che può essere 0 o 1 nel caso binario. Inoltre, il circuito riceve un bit di riporto dalla somma precedente, che può essere 0 o 1 ed è sempre 0 quando è la prima somma. Questo processo può alla fine, essere paragonato a una "XOR". 
Per esempio, 0 + 0 = 0; 0 + 1 = 1; 1 + 0 = 1, ma 1 + 1 = 0 con riporto di 1. 
La somma di 1 + 1 in somma binaria corrisponde a 0, mentre l'operazione di 1 + 1 un contesto di somma tradizionale produce 2. 
### Mappe di Karnought
![[Pasted image 20240109180549.png]]
Per rappresentare il comportamento della somma binaria, è necessario creare una tabella di verità che elenchi tutte le possibili combinazioni di ingresso e il risultato corrispondente. Successivamente, è possibile generare anche due mappe di Carnot, una per la somma effettiva, e una per il bit del riproto. 
Le mappe di Carnot sono particoralmente utili quando si analizzano le scelte adiacenti, ossia le combinazioni di ingressi in cui le coordinate differiscono di un bit. Queste sclete sono connesse e influiscono sul comportamento complessivo del circuito. Ad esempio, una scleta con coordinate 0, 0 è adiacente a scelte con coordinate 0, 1 e 1, 0; ma non è adiacente a una scleta con coordinate 1, 1 perchè queste ultime differiscono di 2 bit. 
#### Mappe di 3 variabili
Le mappe in tre variabili le scelte adiacenti sono definitibili in base alla differenza di un bit nelle loro coordinate. Ad esempio, se una scelta è (1,1,1) le scelte adiacenti saranno (1,0,1), (0,1,1), (1,0,0) poichè differiscono di un singolo bit. 
#### Mappe di 4 variabili
Le mappe di 4 variabili mantengono lo stesso concetto di adiacenza, ma possono richiedere una rappresentazione grafica diversa per individuare le sclete adiacenti. E' importante notare che le scelte che confinano per un lato sono adiacenti, ma possono esserci casi in cui le scelte che sembrano distanti sono comunque adiacenti a causa delle differenze di bit nelle coordinate
#### Mappe di 5 variabili
![[Pasted image 20240109180707.png]]
In mappe di 5 variabili, è necessario utilizzare matrici di dimensione 2x2 o 4x4 per rappresentarle. 
Anche qui, il concetto di scelte adiacenti persiste, ma la rappresentazione può anche divenire più complessa a causa delle dimensioni delle mappe. La minimizzazione delle variabili gioca un ruolo fondamentale nella scelta della giusta rappresentazione. 
#### Variabili e mappe di Karnought
Consideriamo adesso il caso in cui abbiamo cinque diverse variabili: a, b, c, d, e. 
Per rappresentare la variazione delle singole variabili, creiamo una mappa di Karanought. In questa mappa, possiamo tenere fisse alcune variabili (ad esempio, "a") e variare le altre. 
Ogni cella della mappa rappresenterà quindi il valore di uscita della funzione per una specifica combinazione di valori delle variabili che non abbiamo scelto come "fisse".
##### Lettura delle mappe di Karnought
Per leggere la mappa di Karanought, consideriamo due mappe separate. La prima rappresenta i valori di uscita quando "a" è fissato, e le altre variabili cambiano. La seconda rappresenta invece quando i valori di uscita quando "a" cambia, mentre "b, c, d, e" rimangono costanti. 
Questo metodo facilita quindi la visualizzaziione delle diverse combinazioni. 
##### Regole di adiacenza
Le regole di adiacenza per le celle della mappa indicano che le celle adiacenti sono quelle che confinano lungo un lato o che si trovano sulla stessa riga o colonna. Inoltre, vi è un'ulteriore regola di adiacenza: le celle nelle stesse posizioni delle sottomappe adiacenti sono considerate adiacenti, poichè condividono gli stessi valori delle coordinate tranne che il bit che abbiamo mantenuto fisso (questo cambia perchè andiamo a considerare la seconda o n-esima mappa di Karnought dovuta alla 5a o 6a variabile). 
#### Rappresentazione di funzioni con sei variabili
![[Pasted image 20240109180926.png]]
Se abbiamo sei variabili, ad esempio "a, b, d, e, f" e possiamo rappresentare al massimo quattro variabili in una singola mappa, dobbiamo trovare un modo per rappresentare anche le altre due. La soluzione consiste nell'ottenere quattro sottomappe, ognuna delle quali rappresenta una delle quattro combinaizone delle due variabili mancanti. 
### Raggruppamenti rettangolari o relazioni fra implicati e implicanti. 
![[Pasted image 20240109181049.png]]
Per analizzare la funzione booleana, utilizziamo le mappe di Karnought per identificare anche i raggruppamenti rettangolari, che sono insiemi di celle contenenti tutti 1 o tutti 0. 
Questi raggruppamenti sono classificati in base all'ordine P, che rappresenta la potenza di 2 corrispondente al numero di celle di ciascun raggruppamento. 
I raggruppamenti rettangolari sono utili per definire le relazioni fra implicanti (insiemi di variabili che rendono vera la funzione) e implicati (valori delle variabili che soddisfano la funzione). 
![[Pasted image 20240109181457.png]]
Ad esempio, un raggruppamento di oridne con due celle di mintermini definisce un inmplicante, mentre un raggruppamento di ordine due con quattro celle di maxtermini definisce un implicato. 
![[Pasted image 20240109181511.png]]
#### Implicanti e implicati
Gli implicanti sono definiti sulle somme di prodotti, mentre gli implicati sono definiti dai prodotti di somma. Questi rappresentano allora un insieme di variaibli presneti in uno dei termini della somma o del prodotto delle due forme canoniche. 
#### Raggruppamenti rettangolari
Un raggruppamento rettangolare di odine P è costituito da raggruppamenti di variabili che identificano i maxtermini o i mintermini di una funzione. 
Nel prodotto (se abbiamo una somma di prodotti con mintermini) compaiono solo le varaibili che rimangono costanti nel raggruppamento rettangolare di ordine P. 
##### Esempio pratico
Si considera un esempio con una tabella di verità, dove i valori 1 rappresentano le condizioni di interesse. Se questi valori sono adiacenti fra loro e corrispondono a potenze di 2, creiamo un raggruppamento rettangolare di ordine 1, che rappresentano un implicante. Ogni implicante è composto da min-termini (1 messi adiacenti) all'interno della tabella di Karnought. 
#### Minimizzazione degli implicanti
![[Pasted image 20240109182306.png]]
Per minimizzare un impliacnte, cerchiamo di combinare implicanti adiacenti per creare una forma minima. Un gruppo di implicanti adiacenti di dimnesione 2 può essere raggruppato insieme. Per creare una forma minima, scriviamo un termine che include le variabili che non cambiano valore nell'intero gruppo, prendendo le varaibili dirette se il valore è 1, negate se il valore è 0. 
Il risultato sarà quindi la forma minima che rappresenta l'implicante ottenuto dalla combinazione degli implicanti adiacenti. Questo processo ci permette allora di semplificare le espressioni booleane in modo automatico senza la necessità di una minimizzazione manuale. 
### Somma e riporto
La somma di due numeri binari, come 1 + 1, genera un risultato di 2, rappresentato come "10" in binario. 
Questo processo coinvolge la somma dei bit e la gesitone del riporto, che è un concetto chiave nelle operazioni binarie, "l'1 + 1" dà come risultato "10", dove "1" rappresenta il riporto. 
##### Rappresentazione binaria
Abbiamo anche esaminato la rappresentazione binaria dei numeri. Per esempio, il numero decimale "3" è rappresentato come "11" in binario, dove ciascun bit rappresenta una potenzia di 2 bit. La comprensione della rappresentazione binaria è fondamenatle per lavorare con operazioni binarie e per calcolare il riporto e la somma. 
##### Applicazione alle addizioni booleane
Abbiamo applicato questi concetti al calcolo booleano e alle addizioni booleane. Per esempio, abbiamo esaminato il processo di somma di due bit in un full adder e calcolare il risultato di somma e riporto. Questo processo aiuta a comprendere come funzionano gli addendi in calcolo booleano. 
### Semplificazione con espressioni booleane
Per eseguire la semplificazione delle espressioni booleane prendiamo ad esempio due termini raggruppati, e vediamo come questi possano essere semplificati così da ridurne la complessità. 
La chiave per la semplificazione è in relatà identificare le variabili comuni presenti fra i due termini. 
#### Rappresentazione dei termini booleani
La rappresentazione dei termini booleani avviene facendo uso di "mintermini" e "maxtermini", e come questi sono duali fra loor. Questo concetto è importante per capire come semplificare le espressioni e trovare le variabili comuni fra i termini. 
##### Semplificazione dei termini raggruppati
Il processo di semplificazione dei termini raggruppati, si identificano le variaibli che hanno gli stessi valori in entrambi i termini. Utilizzando quindi le proprietà di coerenza, vediamo come queste varaibili possono essere semplificate, riducendo così il numero di termini e rendendo l'espressione più chiara. 
#### Regola chiave: numero di variabili da identificare
Una delle regole chiave è capire quanti termini devono essere identificanti quando si tratta di un raggruppamento. Questo dipende in realtà dal numero di variabili coinvolte e può essere anche calcolato sottraendo il numero di termini dal totale delle varaibili. Ad esempio, per un raggruppamento di quattro celle, identificando due termini, avremo due variabili nell'espressione risultante. 
##### Semplificazione dei termini booleani
Il nostro obiettivo ricordiamo essere ridurre le complessità delle espressioni, il che diventa essenziale quando si lavora con le architetture di calcolo. Prendiamo ad esempio termini raggruppati e vediamo come questi possano essere semplificati. La chiave per la smeplificazione sta proprio nell'identificazione delle variaibli comuni tra i termini. 
##### Rappresentazione dei termini booleani
Si discuta anche la rappresentazione dei termini booleani utilizzando i mintermini e i maxtermini, evidenziando anche come questi concetti siano duali fra di loro. comprendere questa dualità è cruciale per semplificare le espressioni e identificare le varaibili comuni fra i termini
##### Regola chiave: numero di variabili da identificare
Una delle regole chaive è capire quante variabili devono essere identificate quando si tratta di un raggruppamento. Questo dipende dal numero di varaibli coinvolte ed essenziale per semplificare le espressioni
##### Identificazione di implicanti primi
![[Pasted image 20240109182840.png]]
Gli implicanti primi sono parti di espressioni booleane che non possono essere ulteriormente semplificate o eliminate. Vediamo che per identificare gli implicanti primi su una mappa di Karanugh non è interamente incluso in un altro, ma identifica un implicante primo. 
![[Pasted image 20240109183034.png]]
##### Condizioni di indifferenza
Il concetto di condizioni di indifferenza si verifica quando una funzione booleana non specifica il valore dell'output per alcune combinazioni di variabili di input. Le variabili con valori indeterminati, spesso indicati con "x", possono essere utilizzati a nostro vantaggio durante la semplificazione.
##### Semplificazione dei termini booleani con variabili indeterminate
E' possibile semplificare i termini booleani in presenza di variabili indeterminate, rappresentate da "x". Queste condizioni di indifferenza consentono di considerare sia "1" che "0" per le variabili indeterminate, a seconda delle esigenze. Questa flessibilità è cruciale per semplificare le espressioni. 
##### Identificazione di implicanti primi su una mappa di Karnough
L'identificazione di implicanti primi su una mappa di Karnough coinvolge la creazione di raggruppamenti basati su forme canoniche, che possono rappresentare i valori "0", "1", o variazioni indeterminate. 
##### Considerazioni sulle sovrapposizione nei raggruppamenti
Quando diversi raggruppamenti condividono alcune celle, è imporatnte decidere come gestirli. Si veda che, in alcuni casi, è possibile ignorare raggruppamenti ridondanti quando tutte le celle sono comunque coperte da altri raggruppamenti. 
##### Esempio di semplificazione con sovrapposizioni
![[Pasted image 20240109183204.png]]
Si veda che le celle comuni fra raggruppamenti possono essere ridotte, eliminando così la ridondanza nelle espressioni booleane. 
##### Regola fondamentale per le sovrapposizioni
![[Pasted image 20240109183314.png]]
Quando identifichiamo un raggruppamento che si sovrappone ad altri raggruppamenti, ma tutte le celle all'interno sono uguali, abbiamo l'opzione di evitarlo. Questa regola ci offre anche una strategia di semplificaizone preziosa. Se il raggruppamento non è però essenziale per il compito, è preferibile evitarlo, risparmiando allora un ulteriore processo di semplificazione
##### Esempio di sovrappososizione nei raggruppamenti
Esaminiamo quindi un esempio specifico in cui una sovrapposizione si verifica in una forma di prodotti di somme su una mappa di Karnaugh. In questo caso, la zona rossa rappresenta un raggruppamento di dimensione 2^2 (4 celle) e sembra essere una copertura valida. Tuttavia, poichè le celle con valore 0 all'interno di questo raggruppamento sono già coperte da altri raggruppamenti nella mappa, possiamo infatti evitare di includere la zona rossa nell'espressione booleana. 
