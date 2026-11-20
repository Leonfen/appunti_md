# Reti avversarie nel machine learning
![[image-1117.png]]
Ora ci spostiamo verso contesti più complessi, caratterizzati dalla presenza di **più agenti** che interagiscono tra loro. Questo cambia radicalmente il paradigma: il comportamento ottimale di un agente dipende anche dalle scelte degli altri.
## Interazione tra agenti: cooperazione e competizione
Fin dalla prima lezione, abbiamo distinto due tipologie principali di ambienti multi-agente:
- **Ambienti cooperativi**, in cui gli agenti condividono gli stessi obiettivi.
- **Ambienti competitivi**, in cui ogni agente persegue un obiettivo proprio e potenzialmente opposto a quello degli altri.
In questa parte del corso, ci occuperemo principalmente dei **contesti competitivi**, in particolare quelli **a due giocatori**, dove ogni giocatore agisce per massimizzare il proprio risultato a scapito dell’altro. Questo modello è tipico dei cosiddetti _giochi a somma zero_.
## Giochi deterministici e a turni alternati
Il nostro focus sarà sui **giochi deterministici a due giocatori con turni alternati**, e dove **l'informazione è completamente accessibile** a entrambi i giocatori. In altre parole:
- L'ambiente non presenta casualità: le conseguenze delle azioni sono perfettamente prevedibili.
- I giocatori conoscono pienamente lo stato corrente del gioco.
- I giocatori agiscono a turno, e non simultaneamente.
Esempi tipici sono giochi come **scacchi**, **tris**, e **dama**. Giochi come il **poker**, invece, coinvolgono elementi aleatori e informazione parziale, e pertanto esulano dall’ambito attuale di studio.
### Perchè studiare giochi competitivi
Sebbene alcuni dei giochi studiati in questa sezione possano sembrare teorici o poco rilevanti per applicazioni pratiche, i principi alla base della loro analisi sono fondamentali. Infatti:
- Le tecniche sviluppate possono essere generalizzate e adattate a contesti reali più complessi.
- I giochi combinatori come gli scacchi presentano uno **spazio di stati enorme**, il che richiede algoritmi estremamente **efficienti** per poter prendere decisioni in tempi accettabili.
- In molti casi, trovare la **soluzione ottima è computazionalmente impossibile**, per cui è necessario definire strategie che portino a buone decisioni anche in condizioni di incertezza.
Un esempio storico è rappresentato da **Deep Blue**, il primo computer a sconfiggere un campione del mondo di scacchi, basato proprio su una prima versione dell’algoritmo che analizzeremo.
### Definizione formale del gioco
![[image-1118.png]]
Consideriamo un gioco composto dai seguenti elementi fondamentali:
- **Due giocatori**, chiamati _Max_ e _Min_.  
    L’obiettivo di Max è massimizzare il valore della funzione di utilità, mentre Min cerca di minimizzarlo. In altre parole, Max è il nostro agente, e Min il suo avversario.
- **Stato iniziale** $S_0$: lo stato in cui il gioco ha inizio (es. la configurazione iniziale degli scacchi).
- **Funzione di turno**:  
    Una funzione che, dato uno stato $S$, indica quale giocatore deve compiere la prossima mossa.
- **Funzione delle azioni lecite**: $$\text{Actions(S)}$$
  Questa funzione restituisce l'insieme delle mosse legali che il giocatore può effettuare dallo stato $S$.
- **Funzione terminale**: $$\text{Terminal}(S)$$Restituisce `vero` se $S$ è uno stato terminale (cioè il gioco è finito), `falso` altrimenti. 
- **Funzione di utilità** $$\text{Utility}(S)$$
  Definisce un valore numerico per ogni stato terminale $S$, ad esempio:
    - $\text{Utility}(S) = +1$ se Max vince,
    - $\text{Utility}(S) = -1$ se Min vince,
    - $\text{Utility}(S) = 0$ se la partita è patta.
### Albero di gioco
A partire da queste definizioni, possiamo costruire una **struttura ad albero** chiamata _albero di gioco_:
- La **radice dell’albero** è lo stato iniziale.
- Ogni **nodo** rappresenta uno stato del gioco.
- I **livelli dell’albero** si alternano tra mosse di Max e mosse di Min.
- Ogni **arco** rappresenta un'azione possibile da parte del giocatore di turno.
- Le **foglie** dell’albero rappresentano stati terminali, valutati tramite la funzione di utilità.
Questo albero consente di modellare tutte le possibili sequenze di gioco, e diventa la base per algoritmi decisionali come _Minimax_, che vedremo successivamente.
L’albero di gioco viene organizzato per livelli che rappresentano le profondità del processo decisionale. Se chiamiamo **livello 0** lo **stato iniziale** del gioco, allora:
- Il **livello 1** conterrà tutti gli stati generati dalle possibili mosse del primo giocatore, che considereremo come **Max**.
- Il **livello 2** includerà le risposte del secondo giocatore, **Min**, a ciascuna delle mosse di Max.
- E così via, alternando Max e Min ad ogni livello.
In generale, i **livelli dispari** dell’albero corrispondono alle mosse di **Max**, mentre i **livelli pari** corrispondono alle mosse di **Min**.
#### Definizione di mossa e sequenza
Nel contesto di questi giochi, con il termine **mossa** si può intendere una **singola azione di un giocatore**, ma spesso, a meno di specifica contraria, il termine viene utilizzato per riferirsi a una **coppia di azioni**: quella del giocatore corrente e la risposta dell’avversario. Questo uso è utile per raggruppare le interazioni tra i due agenti in un unico passaggio logico.
### Complessità dell'albero: caso del tris 
![[image-1119.png]]
Consideriamo un esempio pratico con il gioco del **tris** (su una griglia 3x3). Anche in un gioco apparentemente semplice, l’albero di gioco cresce rapidamente:
- Allo stato iniziale ci sono 9 celle libere, quindi 9 possibili mosse per Max.
- Dopo ogni mossa, Min può rispondere con 8 scelte, e così via.
Il numero totale di sequenze possibili è al massimo: $$9! = 362880$$Tuttavia, questo è un **limite superiore (upper bound)**. Non tutti i percorsi arrivano fino a 9 mosse, perché molte partite finiscono prima. Inoltre, **diverse sequenze possono condurre allo stesso stato finale**, quindi alcuni nodi nell’albero possono rappresentare lo stesso stato raggiunto in più modi differenti.
Ad esempio, una stessa configurazione finale può essere raggiunta effettuando le mosse in ordine diverso. Questo significa che l’albero di gioco **non è privo di ridondanza**, e i nodi non rappresentano necessariamente stati univoci.
### Differenze con giochi più complessi: caso degli scacchi
Gli scacchi, rispetto al tris, introducono ulteriori complessità:
- **La dimensione dello spazio di stati** è enormemente superiore.
- Alcuni pezzi (come cavalli, torri, regine) possono **muoversi avanti e indietro**, generando cicli e configurazioni ripetute.
- La possibilità di **ripetere mosse** aumenta la profondità e la ramificazione dell’albero.
Inoltre, la presenza di **regole particolari** (es. arrocco, promozione dei pedoni, en passant) rende la modellazione dell’albero ancora più intricata. L'effetto complessivo è che l’albero diventa **esponenzialmente più grande**, rendendo spesso impraticabile una generazione completa.
### Albero asimmetrico: profondità variabili dei nodi terminali
Un’importante osservazione riguarda la **profondità dei nodi terminali**. In teoria, potremmo immaginare che tutte le partite finiscano allo stesso livello dell’albero, ma in realtà non è così:
- Alcune partite terminano **prima del nono turno** (come nel tris, quando uno dei due giocatori vince rapidamente).
- Altre partite possono arrivare fino alla **massima profondità possibile**.
Questo significa che i **nodi terminali** (cioè gli stati finali del gioco) si trovano a **livelli differenti** nell’albero. Ad esempio:
- Una partita vinta in 6 mosse si troverà al **livello 6**.
- Una partita finita in pareggio alla nona mossa si troverà al **livello 9**.
#### Funzione di utilità: valutazione degli stati terminali
Ogni nodo terminale viene valutato tramite una **funzione di utilità**. Questa assegna un punteggio numerico allo stato finale in base all'esito della partita: $$\text{Utility}(S) = \begin{cases} +1 \quad \text{se vince Max} \\ -1 \quad \text{se vince Min} \\ 0 \quad \; \; \ \text{in caso di pareggio}\end{cases}$$Ad esempio:
- Se in uno stato terminale Min ha vinto, allora $\text{Utility}(S) = -1$
- Se la partita è finita in pareggio, $\text{Utility(S) = 0}$
- Se vince Max, $Utility(S) = +1$
#### Obiettivo: trovare una strategia ottimale
A differenza degli algoritmi di ricerca classici, qui non si cerca una **soluzione unica** o un **goal state** definito, ma piuttosto una **strategia vincente** per il giocatore Max. Questo significa che:
- Non basta trovare una sequenza specifica di mosse.
- È necessario determinare, per ogni possibile stato del gioco, **quale mossa Max dovrebbe fare per massimizzare il proprio vantaggio**, indipendentemente da come risponderà Min.
Questo concetto sarà il fondamento degli algoritmi come **Minimax**, che analizzeremo successivamente per costruire strategie robuste in contesti avversariali.
#### Che cos'è una strategia
![[image-1120.png]]
Nel contesto dei giochi competitivi a due giocatori, una **strategia** rappresenta molto più di una singola mossa. Una strategia per il giocatore Max (colui dal cui punto di vista stiamo ragionando) specifica:
- La mossa da compiere nello **stato iniziale** $S_{0}$​,
- E, **ricorsivamente**, le mosse da compiere in **ogni stato successivo** raggiungibile, tenendo conto **di tutte le possibili risposte dell’avversario**.
In altri termini, una strategia non è solo una singola decisione, ma un **piano d’azione completo** che anticipa qualsiasi possibile evoluzione del gioco. Per ogni possibile risposta di Min, Max deve già sapere come rispondere. E per ogni successiva risposta di Min, Max deve avere pronta una contromossa, e così via.
Una strategia è dunque una **mappa completa** da ogni stato possibile (non controllato dall’avversario) alla mossa da compiere, progettata per raggiungere l’obiettivo finale del giocatore.
#### Strategia ottimale e ipotesi sul comportamento avversario
Una **strategia ottimale** è una strategia che garantisce il miglior risultato possibile per Max, **assumendo che l’avversario (Min) giochi sempre in modo perfetto**, ovvero che scelga **la mossa che massimizza il suo stesso vantaggio**, e quindi **minimizza l’utilità di Max**.
L’idea chiave è che Max deve **ragionare in modo pessimista**: non può assumere che Min giochi in modo ingenuo o casuale, ma deve prepararsi al **peggiore scenario possibile**, ovvero:
> Min sceglierà sempre la mossa che peggiora il più possibile la posizione di Max.

Questa ipotesi è necessaria per costruire strategie affidabili anche contro un avversario molto forte.
### Algoritmo minmax: funzione ricorsiva
![[image-1121.png]]
L’algoritmo che formalizza questo processo decisionale si chiama **Minimax**. L’obiettivo dell’algoritmo è calcolare, per ogni stato del gioco, il **valore Minimax**, che rappresenta l'utilità attesa per Max, assumendo che entrambi i giocatori giochino al meglio.
#### Definizione della funzione minmax
La funzione **Minimax** è definita in modo **ricorsivo**. Data uno stato $S$, il valore della funzione è: $$\text{Minmax(S)} = \begin{cases} \text{Utility(S)} \quad \text{se S è uno stato terminale} \\ \max_{a \in \text{Actions(S)}} \text{Minmax(Result(S, a))} \quad \text{se è il turno di Max} \\ \min_{a \in \text{Actions(S)}} \text{Minmax(Result(S, a))} \quad \text{se è il turno di Min} \end{cases}$$In parole semplici: 
- Se $S$ è uno **stato terminale**, il valore è semplicemente il valore della **funzione di utilità**, cioè: $$\text{Utility}(S) = \begin{cases} +1 \quad \text{se vince Max} \\ -1 \quad \text{se vince Min} \\ 0 \quad \; \; \ \text{se la partita finisce in pareggio} \end{cases}$$
- Se non è terminale, e il turno è di Max, si sceglie l'azione che **massimizza** il valore minmax dei successivi stati
- Se è il turno di Min, si assume che Min sceglierà l'azione che **minimizza** il valore Minmax degli stati successivi
#### Intuizione dietro minmax
L’idea è che Max cerchi di **massimizzare il valore finale** (cioè l'utilità a lui favorevole), mentre Min cerca di **minimizzarlo**. Questo crea una situazione di **contrapposizione** continua:
- Max valuta ciascuna delle proprie mosse in base al risultato peggiore che Min potrebbe infliggere in risposta.
- Min, allo stesso modo, cerca di scegliere la mossa che causi il maggior danno possibile a Max.
Quindi Max non può semplicemente scegliere la mossa che **sembra migliore**, ma deve scegliere quella che **minimizza il danno massimo** che Min potrebbe infliggergli. Questo è noto anche come **principio di minimizzazione del massimo danno**.
#### Scelta strategica sotto incertezza avversaria
Poiché Max **non può sapere in anticipo quale mossa sceglierà Min**, non può basare le sue decisioni sulla speranza che l’avversario giochi male. Invece, Max deve **prepararsi allo scenario peggiore**, ovvero:
> "Se Min sceglierà sempre la mossa migliore per lui, qual è la mia mossa che mi garantisce il miglior risultato possibile in quel contesto?"

Questa è la chiave del **ragionamento difensivo e ottimale** di Minimax. Anche se Min gioca sempre perfettamente, Max sarà in grado di ottenere il miglior risultato **possibile contro un avversario perfetto**.
L’**obiettivo di Max** è quello di scegliere una strategia che, nell’insieme di tutte le possibili evoluzioni del gioco, **massimizzi il valore della funzione di utilità**, tenendo conto che l’avversario cercherà sempre di minimizzarlo. Questo è il fondamento della funzione **Minimax**, la quale costituisce la base di molte applicazioni del **machine learning in contesti avversariali**, come nel reinforcement learning competitivo, nella pianificazione strategica e nell’intelligenza artificiale per i giochi.
#### Calcolo del valore minmax: caso base e caso ricorsivo
Quando ci troviamo in uno **stato terminale** del gioco, ovvero in una condizione in cui la partita è conclusa, il valore **Minimax** di quello stato corrisponde semplicemente alla **funzione di utilità**. Ad esempio:
$$\text{Utility}(S) = \begin{cases} +1 \quad \text{se vince Max} \\ -1 \quad \text{se vince Min} \\ 0 \quad \; \; \ \text{se la partita finisce in pareggio} \end{cases}$$Se invece lo stato attuale non è terminale, dobbiamo proseguire con la valutazione **ricorsiva**, secondo chi è il giocatore di turno.
##### Valutazione di uno stato quando è il turno di max
Supponiamo che il giocatore di turno sia **Max**. In tal caso, dobbiamo analizzare **tutte le possibili azioni** che Max può compiere a partire dallo stato corrente $S$. Per ciascuna azione $a$, si calcola: $$\text{Result}(S, a)$$Cioè, lo stato successivo ottenuto dall'azione $a$. Per ogni stato successivo $S'$, si calcola ricorsivamente: $$\text{Minmax}(S')$$Infine, si seleziona il **massimo** tra questi valori, perché Max mira a **massimizzare** il proprio guadagno: $$\text{Minmax}(S) = \max_{a \in \text{Actions}(S)} \text{Minmax(Result(S, a))}$$Se uno di questi stati $S'$ è terminale, la funzione di utilità può essere valutata direttamente senza ulteriore esplorazione. 
##### Esempio: scelta di una mossa con stato terminale
Immaginiamo di essere nel seguente stato $S$, con Max (cioè noi) che deve effettuare la prossima mossa. Supponiamo che tra le varie azioni disponibili, ce ne sia una che porta direttamente a uno **stato terminale** vincente $S'$, con: $$\text{Utility}(S') = +1$$
In tal caso, possiamo già assegnare: $$\text{Minmax}(S') = +1$$e considerare questa mossa come altamente desiderabile. Tuttavia, potremmo avere anche altre mosse che non portano immediatamente a uno stato terminale. Per valutare quelle, dobbiamo estendere ulteriormente l’albero.
#### Valutazione di uno stato quando è il turno di min
Quando invece è il turno dell’avversario **Min**, il calcolo cambia. Anche in questo caso si valutano tutte le possibili azioni $a$ che Min può compiere, ottenendo per ciascuna: $$\text{Result(S, a)}$$e calcolando: $$Minmax(S') \quad \text{per ogni } S' = \text{Result}(S, a)$$Min, però, cercherà di **minimizzare** l’utilità di Max, quindi la formula sarà: $$\text{Minmax}(S) = \min_{a \in \text{Actions}(S)} \text{Minmax}(\text{Result}(S, a))$$
#### Esplorazione dell'albero
L’**esplorazione dell’albero di gioco** segue una logica ricorsiva e alternata tra i due giocatori:
- Max esamina ogni sua possibile mossa e sceglie quella che **massimizza** la funzione Minimax.
- Min, invece, considera ogni sua mossa e sceglie quella che **minimizza** la funzione Minimax.
Questo processo si ripete fino a raggiungere nodi terminali, dove i valori vengono assegnati secondo la funzione di utilità.
#### Caso pratico: due scenari possibili
Supponiamo che Max abbia due possibili mosse:
- **Mossa A**: porta a uno stato terminale $S_{A}$ con $\text{Utility}(S_{A}) = + 1$
- **Mossa B**: porta a uno stato intermedio $S_B$​, dove sarà Min a dover decidere cosa fare
Nel caso di **Mossa A**, la valutazione è diretta: Max vince, quindi Minimax = +1. Nel caso di **Mossa B**, dobbiamo considerare tutte le mosse che Min può effettuare da $S_{B}$ e tra i vari possibili stati successivi valutare il **minimo valore Minimax**, poiché Min sceglierà la mossa peggiore per noi.
Ad esempio:
- Se Min risponde portando il gioco a uno stato $S_{B1}$ in cui vince, allora $\text{Minmax}(S_{B_{1}}) = -1$
- Se ci sono altre possibilità, si valuta il minimo tra i minmax di tutti questi stati.
Alla fine, Max confronterà $\text{Minmax}(S_{A}) = +1$ con $\text{Minmax}(S_{B})$ e sceglierà la mossa con il valore maggiore.
#### Approccio ricorsivo alla decisione ottimale
Il processo continua fino a esplorare completamente tutte le possibili evoluzioni del gioco, secondo l’alternanza di turni Max-Min-Max-... La **ricorsione** è centrale in questo schema: ogni chiamata della funzione Minimax esplora l'albero in profondità e propaga verso l'alto i valori di utilità.
Questa metodologia riflette una **forma di ragionamento strategico predittivo**, tipica dell’intelligenza artificiale nei giochi:
- Ogni mossa viene scelta non solo per il vantaggio immediato,
- Ma per la previsione delle mosse future dell’avversario, e delle risposte future a quelle mosse.
L’algoritmo Minimax è un esempio fondamentale di **ricerca nello spazio degli stati** in contesti **adversariali**, cioè competitivi. In ambito _machine learning_, questo approccio viene integrato in modelli più complessi per la **pianificazione strategica** e l’**apprendimento in ambienti ostili**, come nei giochi, nella sicurezza informatica o nelle simulazioni multi-agente.
Il principio guida è:
> “Assumere sempre che l’avversario giochi in modo ottimale, e scegliere l’azione che massimizza il proprio vantaggio anche nel caso peggiore”.
### Struttura della ricorsione nel minmax
Nel calcolo del valore **Minimax**, l’algoritmo esegue un’esplorazione ricorsiva dell’albero delle possibili mosse. Quando ogni ramo è stato espanso fino ai **nodi terminali**, il valore viene propagato verso l’alto seguendo un principio preciso:
- Se il nodo corrente corrisponde a una mossa di **Max**, si prende il **massimo** tra i valori Minimax dei suoi figli.
- Se invece tocca a **Min**, si prende il **minimo**.
Questa alternanza tra massimo e minimo riflette la logica di gioco ottimale: Max cerca di **massimizzare il guadagno**, mentre Min cerca di **minimizzarlo**.
#### Obiettivo della funzione minmax
Lo scopo della funzione Minimax applicata a uno stato $S$ è quello di stimare il **valore dell’utilità del miglior esito possibile** raggiungibile da quello stato, **assumendo che entrambi i giocatori agiscano in modo ottimale**.
In questo contesto:
- **Max** cerca di **massimizzare** l’utilità (ossia di vincere).
- **Min** cerca di **minimizzarla** (ossia di vincere lui o almeno evitare la vittoria di Max).
$$\text{Minmax(S)} = \begin{cases} \text{Utility(S)} \quad \text{se S è uno stato terminale} \\ \max_{a \in \text{Actions(S)}} \text{Minmax(Result(S, a))} \quad \text{se è il turno di Max} \\ \min_{a \in \text{Actions(S)}} \text{Minmax(Result(S, a))} \quad \text{se è il turno di Min} \end{cases}$$
#### Esempio: albero di gioco con due livelli
![[image-1122.png]]
Per comprendere il funzionamento della funzione, consideriamo un **esempio semplice** con un albero a **due livelli**:
- **Livello 1**: Max effettua una mossa partendo dallo stato iniziale $A$
- **Livello 2**: Min risponde con una mossa, e si arriva a uno **stato terminale**.
Tutti gli stati a profondità 2 sono terminali e hanno assegnata una **funzione di utilità** (numeri arbitrari per questo esempio).
#### Calcolo del minmax: espansione del nodo A
Supponiamo che Max debba decidere la mossa da compiere a partire dallo stato iniziale $A$. Questo nodo ha tre figli: $B$, $C$ e $D$.
##### Espansione di B
1. Da $A$, Max può scegliere una mossa che porta a $B$. 
2. Non essendo $B$ uno stato terminale, dobbiamo esaminare i suoi figli (risposte di min)
3. Supponiamo che i figli di $B$ abbiano valori di utilità: $$\text{Utility =} \{ 3, 12, 8 \}$$
Poiché è il turno di Min, il valore Minimax di $B$ sarà il **minimo** di questi: $$\text{Minmax}(B) = \min \{ 3, 12, 8 \} = 3$$
##### Espansione di C
- Analogamente, esploriamo il nodo $C$
- Supponiamo che i figli di $C$ abbiano valori: $$\text{Utility} = \{ 2, 4 \}$$
Essendo ancora il turno di Min, il valore sarà: $$\text{Minmax}(C) = \min \{ 2, 4 \} = 2$$
##### Espansione di D
- Infine, esploriamo $D$
- I valori terminali dei figli di $D$ sono: $$\text{Utility} = \{ 5, 2 \}$$
Anche qui: $$\text{Minmax}(D) = \min \{ 5, 2 \} = 2$$
##### Scelta della mossa ottimale da A
Ora che abbiamo i valori Minimax dei tre figli di $A$, possiamo determinare il valore di $A$: $$\text{Minmax}(A) = \max \{ \text{Minmax}(B), \text{Minmax}(C), \text{Minmax}(D) \} = \max \{ 3, 2, 2 \} = 3$$La strategia ottimale per Max, dunque, sarà **scegliere la mossa che porta allo stato** $B$, in quanto essa garantisce il miglior risultato **nel caso peggiore**.
Questo esempio mostra chiaramente la **logica di esplorazione e propagazione del Minimax**:
- Ogni nodo viene valutato in base al comportamento ottimale del giocatore di turno.
- Le decisioni vengono propagate dal basso verso l’alto, dai nodi terminali fino alla radice.
- Il processo si basa su **ricorsione** e **ottimizzazione sequenziale**.
Tale approccio è alla base di molte tecniche in **machine learning**, specialmente in **reinforcement learning avversariale**, **sistemi di gioco AI** e **simulazioni multi-agente**, dove si devono prevedere e contrastare le azioni di un agente opponente.
#### Scelta strategica e valori potenziali
Nel calcolo di una strategia ottimale, può accadere che una mossa alternativa – che inizialmente sembra meno promettente – conduca a uno stato terminale con **utilità maggiore** rispetto a quella selezionata. Tuttavia, dato che l'avversario gioca sempre in modo ottimale, noi dobbiamo assumere che egli scelga la **mossa peggiore per noi** (cioè la migliore per sé stesso).
Pertanto, anche se **una mossa come A3** potrebbe sembrare più favorevole (ad esempio se porta a un nodo D1 con valore più alto), dobbiamo sempre considerare **lo scenario avverso**: ovvero che l'avversario risponda nel modo peggiore possibile per noi.
#### Massimizzazione sotto avversità
Nel gioco, l’obiettivo di Max è **massimizzare l’utilità**, qualunque significato abbia questa funzione nel contesto specifico. Ma non possiamo semplicemente selezionare la mossa con la migliore utilità potenziale. Piuttosto, dobbiamo **massimizzare l’utilità nello scenario peggiore**.
Questo implica che la strategia vincente è quella che garantisce il miglior risultato **supponendo che l’avversario agisca in modo perfetto**.
#### Esplorazione ricorsiva dell'albero di gioco
Il comportamento dell’algoritmo Minimax si basa su una **ricorsione profonda** che attraversa l’intero **albero di gioco**. A partire dallo stato iniziale, l’algoritmo esplora tutti i nodi figli, successivamente i figli dei figli, e così via fino a raggiungere i nodi terminali. A quel punto, si risale verso l’alto **propagando i valori Minimax**.
##### Principio di propagazione
- Nei nodi di **Max**, si prende il **massimo** tra i valori dei figli.
- Nei nodi di **Min**, si prende il **minimo**.
Questa alternanza permette di costruire una strategia ottimale per Max che tiene conto delle possibili risposte dell’avversario in ogni punto dell’albero.
### Pseudocodice dell'algoritmo minmax
![[image-1123.png]]
L’algoritmo può essere descritto tramite due funzioni ricorsive principali:
#### Funzione `max-value(S)`: 
$$\text{max-value}(S) = \begin{cases} \text{Utility}(S) \quad \text{se } S \text{ è terminale} \\ \max_{a \in \text{Actions}(S)}\text{min-value}(\text{Result}(S, a)) \quad \text{altrimenti} 
\end{cases}$$
#### Funzione `min-value(S)`: 
$$\text{min-value}(S) = \begin{cases} \text{Utility}(S) \quad \text{se } S \text{ è terminale} \\ \min_{a \in \text{Actions}(S)}\text{max-value}(\text{Result}(S, a)) \quad \text{altrimenti} 
\end{cases}$$
La funzione principale `minimax(S)` invoca `max-value(S)` se è il turno di Max, e `min-value(S)` se è il turno di Min.
#### Esplorazione in profondità dell'albero
L’algoritmo Minimax opera tramite un’esplorazione in **profondità** (_depth-first search_), che visita tutti i nodi terminali dell’albero per poi risalire calcolando i valori ricorsivi. Questo approccio è corretto ma comporta un **costo computazionale elevatissimo**, specialmente quando lo spazio degli stati è molto ampio.
#### Limiti computazionali del minmax
![[image-1124.png]]
Nel caso di giochi semplici, come il **tris**, la profondità massima è limitata (al più 9 mosse), quindi l’algoritmo può esplorare l’intero albero in tempi ragionevoli.
Tuttavia, in giochi complessi come gli **scacchi**, la situazione cambia radicalmente:
- Le partite possono durare **centinaia di mosse**.
- Alcune mosse sono **reversibili**, altre no.
- L'albero dei giochi ha dimensione **esponenziale** rispetto alla profondità.
Questo rende **infeasibile** esplorare l’intero albero in maniera esaustiva.
### Complessità computazionale
Il numero totale di stati di gioco è generalmente **esponenziale** rispetto alla profondità: $$\text{Numero di stati} \in \mathcal O(b^d)$$dove:
- $b$ è il **fattore di ramificazione** (numero di mosse possibili per ogni stato),
- $d$ è la **profondità** massima della partita.
Nel caso degli scacchi, $b \approx 35$ e $d$ può arrivare a 100 o più, rendendo l’albero inaccessibile con approcci esaustivi.
#### Strategia: ottimizzare la versione base del minmax
Nonostante la sua eleganza teorica, il Minimax puro è troppo costoso per essere applicato nei giochi reali senza ottimizzazioni. L’idea è quindi quella di usare Minimax come **base teorica**, su cui costruire **algoritmi più efficienti**, che riducono il numero di stati esplorati ma mantengono prestazioni comparabili.
#### Inefficienza della ricerca completa nell'albero di gioco
Abbiamo visto che l’algoritmo **Minimax**, nella sua versione base, effettua una **visita in profondità completa** dell’albero di gioco. Questo significa che esplora **tutte le foglie** dell’albero, ovvero tutte le possibili sequenze di gioco fino agli stati terminali.
Tuttavia, questo approccio diventa **inefficiente** anche per giochi relativamente semplici, perché il numero di stati cresce **esponenzialmente** con la profondità dell’albero.  
Per questo motivo, in pratica, è spesso **impraticabile** usare Minimax in modo completo.
### Idea del pruning: ignorare rami inutili
![[image-1125.png]]
Per rendere la ricerca più efficiente, possiamo introdurre un concetto già noto nei problemi di ricerca mono-agente: il **pruning**, ovvero la **potatura dell’albero**.  
Il pruning consiste nell’**ignorare porzioni dell’albero** che, in base alle informazioni disponibili, **non influenzeranno il risultato finale**.
Questo permette di effettuare una **ricerca parziale**, ottenendo comunque la **stessa decisione ottimale** che si otterrebbe esplorando tutto l’albero. In particolare, il pruning è efficace quando riusciamo a determinare **in anticipo** che un certo ramo **non potrà migliorare la soluzione corrente**.
#### Esempio introduttivo di pruning
Consideriamo un esempio. 
Supponiamo di essere nello stato iniziale $A$, e da lì Max può scegliere tra tre mosse che portano agli stati $B, C$, e $D$.
##### Espansione di $B$
- $B$ non è uno stato terminale, ma ha tre figli terminali con valori di utilità: $$\text{Utility} = \{ 3, 9, 8 \}$$
- Poiché è il turno di min, calcoliamo: $$\text{Minmax(B)} = \min\{ 3, 9, 8 \} = 3$$
##### Espansione di $C$
- Iniziamo ad esplorare $C$, ma appena visitiamo il primo figlio di $C$, scopriamo che ha un valore di utilità pari a **2**.
- Ora, poiché anche in $C$ è il turno di **Min**, sappiamo che: $$\text{Minmax}(C) \leq  2$$
Questo è sufficiente per **interrompere** l’espansione del nodo $C$:  
Anche se esplorassimo altri figli di $C$, **il valore Minimax di $C$ non potrà mai superare 2**.  
Poiché $\text{Minimax}(B) = 3$, allora $C$ **non potrà mai essere scelto** da Max, che al livello superiore deve fare: $$\text{Minmax}(A) = \max\{ \text{Minmax(B)}, \text{Minmax}(C), \dots \}$$E 2 è **già peggiore** del valore corrente 3.
#### Motivazione del pruning: confronto tra azioni
In termini più generali:
- Se abbiamo già calcolato che una mossa (es. $A_{1}$) porta a un risultato con valore **Minmax = 3**, allora: 
- Se esplorando una nuova mossa (es. $A_{2}$) vediamo che **la prima risposta dell'avversario** ha valore 2, possiamo concludere **subito** che: $$\text{Minmax}(A_{2}) \leq 2 < 3$$
Questo significa che **non ha senso continuare ad esplorare A2**, perché abbiamo già trovato una mossa (A1) con un risultato migliore, **anche nel peggiore dei casi**.
#### Risparmio computazionale in pratica
Questo meccanismo è particolarmente utile quando:
- I nodi che stiamo esplorando hanno **alberi profondi**, con molte mosse successive.
- Il **primo valore esplorato** già ci garantisce una decisione peggiore rispetto ad alternative già conosciute.
Nel nostro esempio, se i figli di $C$ non fossero terminali ma aprissero altri sottoalberi profondi, il pruning ci eviterebbe di esplorare **interi rami** molto costosi in termini di tempo di calcolo.
### Sintesi: condizione di potatura
![[image-1126.png]]
Possiamo formalizzare il principio di potatura come segue:  
Durante la visita dell’albero, se in un nodo Max si ha già un valore corrente $\alpha$, e da un altro ramo si scopre che **Minimax sarà al massimo** $\beta$, con: $$\beta \leq \alpha$$allora possiamo **interrompere l’esplorazione** di quel ramo, poiché **non migliorerà mai il risultato** per Max.
#### Verso alpha-beta pruning
Questo principio sarà formalizzato e sistematizzato nell’algoritmo noto come **Alpha-Beta Pruning**, che permette di **integrare il pruning in Minimax** in modo efficiente e strutturato, migliorando notevolmente le prestazioni **senza sacrificare l’ottimalità**.
#### Concetto di "Record" nei valori minmax
Durante l’esecuzione dell’algoritmo **Minimax**, possiamo pensare ai valori dei nodi figli come a **record provvisori**. Ad esempio, se il primo figlio esplorato di un nodo ha un valore Minimax pari a 3, quel valore diventa il **valore corrente da battere**.
Poiché il nodo corrente è controllato da **Max**, che cerca di massimizzare l’utilità, quel 3 sarà trattato come un record **positivo**. Continuiamo quindi a esplorare gli altri figli per verificare se esiste un valore più alto che possa **superare** tale record.
#### Record negativi nei nodi di min
Nel momento in cui esploriamo un sottoalbero associato a **Min**, la logica si inverte: cerchiamo il **minimo** tra i valori dei figli.
Se il primo figlio di $C$, ad esempio, ha valore 2, questo valore è un “record negativo”: è il valore da **superare in senso decrescente**. Tuttavia, se sappiamo già che questo 2 è **inferiore** al miglior valore ottenuto in un altro sottoalbero (es. 3 ottenuto da B), allora possiamo **interrompere subito** l’esplorazione di $C$.
#### Dinamica dell'esecuzione: passo per passo
Supponiamo che ci troviamo nel nodo $A$, appartenente al giocatore **Max**.  
Max dovrà selezionare la mossa che conduce al figlio con il **valore Minimax più alto**.
L’algoritmo esplora i figli di $A$ nell’ordine:
1. Espande $B$
2. Espande $C$
3. Espande $D$
##### Espansione di B
- Si calcola il valore Minimax dei figli di $B$, controllati da **Min**.
- Supponiamo che $B$ abbia tre figli con valori: $$\text{Utility} = \{ 3, 9, 8 \}$$
- Allora: $$\text{Minmax}(B) = \min \{ 3, 9, 8 \} = 3$$
Questo valore diventa il **record corrente** per max.
##### Pruning su nodo C
Durante l'espansione di $C$:
- Il primo figlio visitato ha valore 2
- Poiché siamo nel nodo **Min**, sappiamo che: $$\text{Minmax}(C) \leq 2$$
Questo ci basta per concludere che **C non può superare B** (che ha valore 3).  
Non serve esplorare gli altri figli di $C$, perché Max dovrà comunque selezionare il massimo, e un valore massimo non può migliorare passando da $C$.
Questa è una **potatura efficace**: abbiamo evitato l’esplorazione completa del ramo di $C$.
##### Situazione diversa nel nodo D
Nel caso del nodo $D$, la situazione è differente:
1. Il primo figlio esplorato di $D$ ha valore 14.
	1. $\text{Minmax}(D) \leq 14$, ma ancora non è noto se scenderà sotto 3
2. Il secondo figlio ha valore 6
	1. $Minmax(D) \leq 6$
3. Il Terzo figlio ha valore 2. $$\text{Minmax(D)} = \min \{ 14,6,2 \} = 2$$
Solo **dopo aver esplorato tutti i figli**, abbiamo ottenuto un valore definitivo.  
In questo caso, **non è stato possibile applicare il pruning**, perché il valore 2 che rende D subottimo è emerso solo alla fine.
#### Pruning: quando funziona e quando no
Il pruning è possibile quando, **già dopo l’esplorazione parziale di un nodo**, possiamo stabilire che esso non migliorerà il risultato corrente.
Nel caso di C, questo è avvenuto al **primo figlio**, permettendo di tagliare il resto dell’albero.  
Nel caso di D, invece, il valore critico è arrivato **dopo l’ultimo figlio**, rendendo il pruning inefficace.
#### Sintesi della strategia
Durante la valutazione dei figli di un nodo Max (ad esempio $A$), manteniamo in memoria il **miglior valore minmax corrente**, ad esempio $\alpha = 3$. Se durante l'esplorazione di un nuovo figlio scopriamo che il suo minmax sarà **al massimo 2**, possiamo già interrompere: $$\text{Minmax}(C) \leq 2 < \alpha$$
Poichè Max prenderà comunque il massimo, C è **irrilevante** ai fini della decisione ottimale.
#### Preparazione dell'alpha-beta pruning
Il comportamento descritto sopra costituisce la **base concettuale** dell’algoritmo di **Alpha-Beta pruning**, che formalizza e automatizza la potatura.  
Con Alpha-Beta, si utilizzano due limiti dinamici:
- α: miglior valore per Max
- β: miglior valore per Min
Questo consente di **evitare sistematicamente** l’esplorazione di rami inutili, migliorando radicalmente l’efficienza dell’algoritmo Minimax, senza comprometterne la correttezza.
#### Pruning che dipende dall'ordine di espansione
Come mostrato nell'esempio del nodo C, in alcuni casi è possibile **applicare il pruning** già dopo l'espansione del primo figlio. Tuttavia, la possibilità di effettuare pruning **dipende fortemente dall'ordine** con cui i figli vengono espansi.
In altri casi, il pruning può avvenire **dopo aver esaminato più figli** (ad esempio, solo dopo aver osservato che un secondo figlio ha un valore peggiore). In alcuni scenari, il pruning **non è possibile affatto**, nemmeno quando la mossa in esame è subottimale: è il caso, ad esempio, del nodo D, dove solo l’ultimo figlio ci rivela che l’intera mossa è da escludere.
#### Criterio generale per applicare il pruning
Dal punto di vista concettuale, la potatura può essere eseguita se, durante l’esplorazione di un nodo terminale N, scopriamo che un suo **antenato** (cioè un nodo più in alto nell’albero) ha già una **mossa alternativa migliore**.
Formalmente, se esiste una scelta in un nodo A (ad esempio, la mossa A1) che porta a un valore Minimax migliore di quello ottenuto da una seconda scelta (ad esempio, A2), possiamo **ignorare l’intero sottoalbero** di A2. Questo è il caso di C: la mossa $A1 \rightarrow B$ aveva già fornito un valore Minimax superiore, quindi non serve esplorare completamente C.
### Introduzione ai parametri $\alpha$ e $\beta$
Per formalizzare questa idea ed estendere la capacità di pruning in modo sistematico, introduciamo due parametri fondamentali:
- **α**: rappresenta il **valore massimo** che Max può garantire nel percorso esplorato fino a quel momento. Viene aggiornato nei nodi appartenenti a Max.
- **β**: rappresenta il **valore minimo** che Min può garantire nel proprio turno. Viene aggiornato nei nodi appartenenti a Min.
#### Inizializzazione e aggiornamento
Durante l’esecuzione dell’algoritmo:
- In un nodo Max, si aggiorna $\alpha$ ogni volta che troviamo un valore maggiore del precedente: $$\alpha = \max(\alpha, \text{valore attuale})$$
- In un nodo min, si aggiorna $\beta$ ogni volta che troviamo un valore inferiore: $$\beta = \min(\beta, \text{valore attuale})$$
#### Condizione di interruzione (pruning)
Il pruning avviene **quando si verifica la seguente condizione**: $$\beta \leq \alpha$$Questa condizione ci dice che:
- Il nodo corrente (che stiamo ancora esplorando) **non potrà mai produrre un risultato migliore** per il giocatore attuale rispetto a un nodo già esplorato.
- Quindi, possiamo **interrompere l’esplorazione** del ramo attuale e non considerare gli altri figli.
Nel nostro esempio:
- Dopo aver esplorato B completamente e aver ottenuto $\text{Minimax}(B) = 3$, sappiamo che: $$\alpha = 3$$
- Quando esploriamo il primo figlio di C e otteniamo $\beta = 2$, con $\beta < \alpha$, possiamo **applicare pruning su** C.
#### Esecuzione del pruning: comportamento osservato
Nel nodo C:
- Dopo il primo figlio con valore 2, sappiamo: $$\text{Minmax}(C) \leq 2 < 3 = \alpha$$
  Possiamo quindi **interrompere subito l'esplorazione del sottoalbero di C**, ignorando i figli rimanenti
Nel nodo D, però
- I valori dei figli sono 14, 6, 2
- Solo l'ultimo valore ci consente di determinare che: $$\text{Minmax}(D) = \min \{ 14, 6, 2 \} = 2$$
- In questo caso, non è stato possibile **pruning anticipato**, perché il valore critico è arrivaot solo alla fine. 
##### Significato del nome: alpha-beta pruning
L’algoritmo prende il nome di **Alpha-Beta pruning** proprio perché:
- Tiene **traccia del miglior valore garantito da Max ($\alpha$)** e
- Del **peggior valore accettabile da Min ($\beta$)**
E utilizza il confronto tra questi due per **decidere quando potare** i rami dell’albero: $$\text{Se} \beta \leq \alpha \Rightarrow \text{potatura del ramo}$$
##### Vantaggi computazionali del pruning
L’utilizzo di α e β consente di **risparmiare calcoli** in maniera significativa:
- Se il ramo attuale **non può migliorare il risultato**, non viene più esplorato.
- In situazioni favorevoli (ordine di esplorazione ottimale), il pruning può ridurre il numero di nodi visitati da **esponenziale a quadratico**, portando la complessità da $\mathcal O(b^d)$ a $\mathcal O(b^{d/2})$
Dove:
- $b$ è il **branching factor** (numero di figli per nodo)
- $d$ è la **profondità dell'albero**
#### Motivazione della potatura: profondità e complessità
Nel nostro esempio, abbiamo osservato che il pruning (potatura) è utile per risparmiare risorse computazionali.  
Ad esempio, se sotto il nodo C ci fosse stato un **sottoalbero molto profondo**, il fatto di poterne evitare l’espansione completa grazie al pruning avrebbe comportato **un significativo guadagno di efficienza**.
Tuttavia, c'è un limite: per eseguire il pruning, occorre comunque **esplorare almeno uno dei sottoalberi fino in fondo**, come nel caso del nodo B. Se il sottoalbero è molto profondo, il costo resta elevato, anche quando la potatura si rivela possibile.
Questo pone un serio problema nei giochi con **profondità di gioco arbitrariamente alta**, come gli **scacchi**, dove il numero di mosse successive può essere enorme. In questi casi, la strategia Minimax “completa” (che esplora tutto fino ai nodi terminali) diventa **impraticabile**.
#### Strategia di troncamento: ricerca a profondità limitata
![[image-1127.png]]
Per ovviare a questo problema, si introduce una strategia analoga a quella già vista nella **ricerca mono-agente a profondità limitata**:
> **Troncare l’esplorazione dell’albero a una profondità prefissata D**.

In questo modo, non si arriva necessariamente ai **nodi foglia** dell’albero.  
Tuttavia, questo solleva un problema fondamentale:  
l’algoritmo Minimax classico si basa sulla funzione di utilità, che è **definita solo sui nodi terminali**.
##### Soluzione: funzione euristica per la valutazione intermedia
Poiché non possiamo sempre arrivare ai nodi terminali, dobbiamo disporre di una funzione che permetta di valutare **stati non terminali**.  
Introduciamo quindi una **funzione euristica** $h(s)$, che stima quanto uno stato s sia favorevole per Max.
Questa funzione può essere definita in vari modi, a seconda del dominio:
- In un gioco come il **tris**, può contare il numero di righe potenzialmente vincenti.
- Negli **scacchi**, può stimare il vantaggio materiale e posizionale sulla scacchiera.
Quindi, invece di usare la funzione di utilità classica solo nei nodi terminali, definiamo il valore Minimax nel seguente modo: $$\text{Minimax}(s) = \begin{cases} \text{Utility}(s) & \text{se } s \text{ è terminale} \\ h(s) & \text{se la profondità massima } D \text{ è raggiunta} \\ \max_{a \in \text{Actions}(s)} \text{Minimax}(\text{Result}(s, a)) & \text{se } s \text{ è di Max} \\ \min_{a \in \text{Actions}(s)} \text{Minimax}(\text{Result}(s, a)) & \text{se } s \text{ è di Min} \end{cases}$$
##### Integrazione con alpha-beta pruning
Questa forma di Minimax **euristico** può essere utilizzata anche in combinazione con **Alpha-Beta pruning**.
L’unica differenza è che, invece di fermarsi ai nodi terminali veri e propri, l’esplorazione si **interrompe a profondità D**, e i valori di quei nodi vengono stimati tramite $h(s)$.
L’uso congiunto di **profondità limitata** e **pruning** consente di:
- Contenere la crescita esponenziale dell’albero.
- Mantenere una buona qualità nelle decisioni, grazie alla funzione euristica.
#### Tecnica dell'iterative deepening
![[image-1128.png]]
Una criticità della profondità limitata è **la scelta del valore D**:
- Se D è troppo basso → si rischia di **non vedere** situazioni strategicamente importanti.
- Se D è troppo alto → l’algoritmo potrebbe **non completare l’esecuzione in tempo**.
Per risolvere questo problema, si utilizza la tecnica dell’**iterative deepening**, che consiste nel:
1. Eseguire Minimax (con pruning) a profondità 1.
2. Poi a profondità 2.
3. Poi a profondità 3.
4. ... e così via, fino a esaurimento del tempo disponibile.
In questo modo, si ottiene **progressivamente una stima sempre più accurata**, e si è sempre in grado di restituire una soluzione **valida** anche nel caso in cui il tempo venga interrotto bruscamente.