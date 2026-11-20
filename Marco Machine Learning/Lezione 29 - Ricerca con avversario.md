Lezione 29 - 14.05.2025
##### RICERCA CON AVVERSARIO
Introduciamo algoritmi di ricerca con più di un agente in cui gli obbiettivi di ciascuno di loro sono in conflitto (**ambiente competitivo**, ma possono anche esserci **ambienti cooperativi**). Questo scenario da luogo alla **ricerca con avversario** basata sulla **teoria dei giochi**. Questi modelli sono molto complessi e sono usati in vari ambiti di modellazione reale, ad esempio: finanza, traffico, etc
Noi ci occupiamo di giochi semplici caratterizzati da:
- **solo due giocatori**
- **ambiente deterministico**
- **basati su turni**
- **gli agenti hanno informazioni complete sull'ambiente**
Esempio perfetto che rientra in questo è il gioco degli scacchi.

Lo stesso gioco degli scacchi a fatto da traino per molti degli sviluppi in questo settore, basati pensare a i primi algoritmi predittivi per le mosse di gioco come ad esempio, l'algoritmo **Minimax**, usato per prendere decisioni in giochi a due giocatori, è stato progettato per valutare le mosse migliori basandosi sull'ipotesi che l'avversario giochi in modo perfetto. 

Definiamo meglio ambiente di gioco:
- i giocatori saranno: **MAX e MIN**
- Lo stato iniziale (ovvero il primo turno) $s_{0}$ è una posizione di partenza 
- **Player(s)**: esprime di chi è il turno nello stato _s_
- **Action(s)**: mosse lecite che un giocatore può compiere a partire da _s_
- **Result(s, a)**: restituisce lo stato risultante dopo che un'azione _a_ è stata eseguita a partire dallo stato _s_.
- **Terminal(s)**: restituisce True se il lo stato _s_ è terminale (fine partita) o se siamo in una situazione di stallo
- **Utility(s, p)**: valore numerico del risultato del gioco per il giocatore _p_ che termina nello stato _s_. Esempio: la funzione restituisce +1 = vince MAX, −1 = vince MIN, 0 = patta

A partire da queste definizioni, possiamo costruire una **struttura ad albero** chiamata _albero di gioco_:
- La **radice dell’albero** è lo stato iniziale.
- Ogni **nodo** rappresenta uno stato del gioco.
- I **livelli dell’albero** si alternano tra mosse di Max e mosse di Min.
- Ogni **arco** rappresenta un'azione possibile da parte del giocatore di turno.
- Le **foglie** dell’albero rappresentano stati terminali, valutati tramite la funzione di utilità.
Questo albero consente di modellare tutte le possibili sequenze di gioco. L'albero ha quest'aspetto nel caso del gioco del tris:
![[Pasted image 20250514120223.png]]
Ogni partita sarà rappresentata da un sottoalbero. Tra loro le partite risulteranno ovviamente asimmetriche: alcuni sottoalberi raggiungeranno prima il nodo di goal rispetto ad altri.

In un normale problema di ricerca la soluzione ottima è una sequenza di azioni che porta ad uno stato goal. Qui invece la soluzione va ricercata in base alla strategia migliore per il giocatore MAX, basata sui seguenti punti:
- stabilire la mossa di MAX a $s_{0}$
- stabilire la mossa di MAX in risposta all'apertura (la prima mossa) di MIN
- stabilire tutte le successive mosse di MAX in risposta a tutte le precedenti risposte di MIN
Una strategia ottima produce un risultato migliore di qualsiasi altra strategia se si suppone che MIN sia un giocatore infallibile: è questa la base dell'algoritmo MINMAX
##### ALGORITMO MINMAX
La strategia ottimale di MAX a partire da un nodo _s_ è data dal suo valore MM:
$$
MM(s)=\begin{cases}Utility(s) \quad \text{se  Terminal(s)} \\
max(MM(Results(s, a))) \quad \text{se Player(s)=MAX}  \\
min(MM(Results(s, a))) \quad \text{se Player(s)=MIN}
\end{cases}
$$
In poche parole MM(s) esprime il valore della funzione di utilità dello stato terminale a cui si arriverà a partire da s se MAX e MIN giocano le mosse migliori.

![[Pasted image 20250514122523.png]]
In questo esempio più generico partendo dallo stato A, la mossa spetta a MAX. Egli giudicherà in base al valore di MM di ciascuno dei tre stati che si trova di fronte: e visto che è MAX opterà per quello più grande ovvero B.
L'algoritmo esplorerà prima il sottoalbero in B, poi in C poi in D.
Ora gioca MIN quindi in base al valore minore (quello che contribuisce di meno alla vittoria di MAX, ovviamente) sceglierà lo stato $b_{1}$. Anche qua l'esplorazione dei vari sottoalberi si baserà sul valore, minimo in questo caso, di MM.
Il processo continua fino a esplorare completamente tutte le possibili evoluzioni del gioco, secondo l’alternanza di turni MAX-MIN-MAX-... La **ricorsione** è centrale in questo schema: ogni chiamata della funzione MM esplora l'albero in profondità e propaga verso l'alto i valori di utilità.
Questa metodologia riflette una **forma di ragionamento strategico predittivo**, tipica dell’intelligenza artificiale nei giochi: ogni mossa viene scelta non solo per il vantaggio immediato, ma per la previsione delle mosse future dell’avversario e delle risposte future a quelle mosse.

Algoritmo in pseudocodice
```
def function MINIMAX(s):
    return argmax(MIN-VALUE(Result(s, a))) 

def function MIN-VALUE(s): 
    if Terminal(s): return Utility(s) #se lo stato è terminale ritorna Utility
    v = +∞ 
    for a in Actions(s): 
        v = min (v, MAX-VALUE(Result(s, a))) #ritorna il valore minimo a partire dall'ultima mossa di MAX nello stato precedente

def function MAX-VALUE(s): 
    if Terminal(s): return Utility(s) 
    v = −∞
    for a in Actions(s): 
        v = max (v, MIN-VALUE(Result(s, a))) #qui invece si punta a massimizzare nello stato s il valore per ottenuto nello stato precedente
```
Per molti giochi questo tipo di ricerca è troppo onerosa: il numero di stati di gioco da esaminare è esponenziale nella profondità dell’albero di gioco (anche qui, si pensi al gioco degli scacchi). MINMAX in questi casi può solo che fungere da base per algoritmi più evoluti.
##### ALPHA BETA PRUNING
La visita in profondità vista finora è essenzialmente inapplicabile per la teoria dei giochi , perché anche in un gioco semplice l'albero generato è immenso e si espande esponenzialmente con l'aumentare dei turni.
Con il **pruning alpha-beta** andiamo ad escludere i sotto alberi con valore peggiore del peggiore valore in un sotto albero già espanso. 
![[Pasted image 20250514132216.png]]
Nell’esempio precedente, osservando solo il primo figlio del nodo C, ci accorgiamo che il suo valore non può essere maggiore di 3, ergo lo escludiamo.
Si escludono insomma i sottoalberi nati dai nodi con valori MM(s) minori del minore valore trovato finora nei nodi esplorati.
Quindi il pruning si può effettuare solo dopo aver esplorato parzialmente il sottoalbero del nodo con minore MM(s).

Si chiama alpha-beta perché:
- chiamiamo $\alpha$ il miglior valore nel cammino corrente per MAX (rispetto allo stato corrente)
- chiamiamo $\beta$ il miglior valore nel cammino corrente per MIN (rispetto allo stato corrente)
I valori di $\alpha$ e $\beta$ sono costantemente aggiornati ad ogni stato.

ALPHA-BETA fa pruning su una buona parte dell’albero di gioco ma deve comunque arrivare ai nodi terminali. Ciò significa che può essere accoppiato a una funzione euristica iterativa  come visto in [[Lezione 27 - ID e Ricerca Euristica]]. 

