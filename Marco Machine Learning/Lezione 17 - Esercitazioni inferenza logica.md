Lezione 17 - 03.04.2025

Riprendendo quello che abbiamo visto ieri entrambi gli algoritmi di inferenza si basano sul modus ponens. Nel forward partiamo dalla KB a salire verso tutti i possibili fatti da dimostrare, invece nel backward partiamo solo da fatti che possiamo collegare con le regole in KB.

La scorsa volta il prof partendo da un esempio di backward chaining si andava a costituire un albero di passaggi per andare a dimostrare una proposizione Q. Vediamo come è costituita la chain di implicazioni:
$R_{1}: P \implies Q$
$R_{2}:L,M \implies P$
$R_{3}:B,L \implies M$
$R_{4} A, B \implies L$
$F_{1}:A$
$F_{2}:B$
l'albero che costituiamo è come segue:
![[WhatsApp Image 2025-04-03 at 11.29.06.jpeg]]
Come si vede questo tipo di albero potrebbe generare un loop: se L fosse non direttamente correlato a A e B, ma ad M, avremmo un circuito in cui l'algoritmo non si smuove più (ma questo lo si vede meglio negli esercizi seguenti)
#### ESERCITAZIONE
1° Esercizio:
![[Pasted image 20250403101015.png]]
A partire da questa KB:
1. Il paziente ha la malattia X?
    La cosa migliore è utilizzare il backward chain. All'inizio $\mathbb{Q}:\{MX\}$ come vediamo in R2 ce la collega con F3 e con Infezione (I). Ora aggiorniamo $\mathbb{Q}:\{I\}$ che come vediamo è implicata direttamente da F1 e F2. Adesso $\mathbb{Q}:\{0\}$. In diagramma:
    ![[WhatsApp Image 2025-04-03 at 11.19.13.jpeg]]
    Come possiamo vedere le modalità della risposta sono più trasparenti rispetto agli algoritmi di learning, ci fideremmo di più a patto che l'esperto che ha inserito i fatti sia affidabile. L'affidabilità del modello si basa essenzialmente sull'affidabilità dei fatti. 
2. il paziente necessita di trattamento?
    $\mathbb{Q}:\{NT\}$ come vediamo da R4 NT è implicata da MX e "PazienteRischio" (PR), quindi $\mathbb{Q}:\{MX,PR\}$. Dobbiamo fare la stessa cosa che abbiamo fatto prima per MX (niente scorciatoie), quindi $\mathbb{Q}: \{I,PR\}$ e andremo a ricavarci il risultato su I (l'algoritmo è un first-in first-out, come visto in architetture^[1]) operando un tipo di visita del **grafo in profondità**^[2]. Risolta MX andiamo a PR, che è implicata da F3 e da "InterventoRecente" (F4) e l'algoritmo termina. In grafo:
    ![[WhatsApp Image 2025-04-03 at 11.19.13 (1).jpeg]]
3. bisogna efettuare un controllo per la polmonite?
    $\mathbb{Q}:\{CP\}$ con CP implicato con "DolorePetto" (DP) da R3. $\mathbb{Q}:\{DP\}$ ma DP non ha regole che lo riportano alla KB quindi l'algoritmo risponde negativamente (suca).
4. deduciamo tutte le info porssibili rigurardo il paziente
    Ovviamente qui dobbiamo usare una Forward Chain, quindi partiamo da $\mathbb{F}_{0}=\{F_{1},F_{2},F_{3},F_{4}\}$ e da li ricaviamo a step tutto, anzitutto usando R1 e R5 ricaviamo I e PR. Quindi $\mathbb{F}_{1}= \mathbb{F}_{0} \cup \{I, PR\}$ e così via fino alla fine, ovvero quando l'algoritmo raggiungerà una **differenza simmetrica vuota**^[3]. Questo algoritmo funziona invece come un backtracking^[4] a partire dai nodi figli fino alla radice. In diagramma:
    ![[WhatsApp Image 2025-04-03 at 11.19.14.jpeg]]

2° Esercizio:
![[Pasted image 20250403110517.png]]
In questo caso per rispondere alla query dobbiamo usare un backward chain, e in particolare C è implicato da A, quindi ora $\mathbb{Q}:\{A\}$. Ma A è implicato da B che a sua volta è implicato da A. In altre parole si genera un loop tra le regole R1 e R3 da cui l'algoritmo non può uscire (simile a quello visto a inizio lezione). 
(<span style="color:rgb(0, 176, 240)">Un modo per risolvere nella realtà è sfruttare dei sistemi che sfruttano delle maschere per cancellare le regole della base di conoscenza a mano a mano che le usiamo. Quindi cancelleremmo prima R3 e poi R1 e l'algoritmo si fermerebbe, senza entrare in un loop</span>)

(Nel file che ha mandato ci sono altri esercizi, ma che svilupperò in un file a parte, forse)

^[1] In un sistema FIFO (first-in-first-out), il primo elemento aggiunto è il primo a essere rimosso. Ciò significa che nell'insieme di $\mathbb{Q}$ il primo elemento inserito viene preso in esame per primo dall'algoritmo. Quindi nell'esempio prima MX, poi le proposizioni che dimostrano MX (ovvero I), e solo alla fine l'ultimo inserito. Usassimo un Last-in-last-out opereremmo prima su PR, poi MX poi sulle proposizioni di PR.
^[2]La **visita in profondità** di un grafo, nota come **Depth-First Search (DFS)**, è un algoritmo che esplora un grafo partendo da un nodo iniziale e procedendo lungo un ramo fino a raggiungere un vicolo cieco, per poi tornare indietro e cercare altre strade non ancora percorse. Facessimo invece **una visita in estensione**, andremmo a visitare prima tutti i nodi vicini a quello iniziale poi i successivi, quindi prima MX poi PR, operando su **livelli paralleli**. Da non confondere con la visita in parallelo o **parallel computing** dove si visitano più nodi dello stesso albero in contemporanea
^[3]Dati due insiemi A e B e la loro intersezione $A\cap B$ definiamo la differenza simmetrica $A\bigtriangleup B$ come $(A \setminus B)\cup(B \setminus A)$, dove il primo termine è l'insieme degli elementi che stanno in A ma non in B e viceversa il secondo termine è l'insieme degli elementi presenti in B ma non i A. Quando noi diciamo che $\mathbb{F}_{1}= \mathbb{F}_{0} \cup \{I, PR\}$ e come dire $\mathbb{F}_{0} \cap\mathbb{F}_{1}=\{I,PR\}$. L'algoritmo dovrà ricercare i prossimi elementi nell'insieme $\mathbb{F}_{0}\bigtriangleup\mathbb{F}_{1}$ non presi dall'intersezione, così lavora il forward chain. Quando suddetta differenza simmetrica arrivata all'ennesima iterazione è un insieme vuoto l'algoritmo non può che fermarsi. 
^[4]Il **backtracking** è una tecnica algoritmica utilizzata per risolvere problemi combinatori esplorando tutte le possibili soluzioni in modo sistematico. Se una scelta porta a una soluzione non valida, l’algoritmo "torna indietro" (backtrack) per provare un'alternativa.