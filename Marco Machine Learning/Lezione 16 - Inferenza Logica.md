Lezione 16 - 02.04.2025
##### INFERENZA LOGICA

L'inferenza logica si comporta di base come la matematica: a partire da delle assunzioni su un insieme di fatti (le ipotesi) possiamo dedurre fatti nuovi (le tesi). Questo processo si basa sul Modus Ponens, visto nella scorsa lezione.
Esempiò S = {c’è il sole}, M = {vado al mare}, B = {faccio il bagno} Base di conoscenza: S, S ⇒ M, M ⇒ B, quindi ricaviamo il fatto che se c'è il sole faccio il bagno.

La costruzione della conoscenza in _Machine Learning_ segue un approccio simile a quello della matematica moderna, che si basa su un insieme limitato di assiomi fondamentali dai quali si derivano tutte le altre proprietà e teoremi. In base al teorema di incompletezza di Gödel in un sistema logico sufficientemente complesso da descrivere i numeri naturali esistono sicuramente proposizioni che non possono essere né dimostrate né confutate, in altre parole ci sono sempre degli assiomi in un sistema logico sufficientemente complesso.  Di conseguenza, non ci si dovrà preoccupare di tali limiti nell'ambito delle inferenze automatiche.
Esistono altre "tecniche" di per dedurre fatti oltre al Modus Ponens:
- Modus Tollens: in cui l'idea è usare la stessa struttura logica del modus ponens ma al negativo, quindi diremo $(P \implies Q) \wedge \neg Q \implies \neg P$
- Dimostrazione per assurdo: $(\neg P \implies \bot)\equiv P$
- Dimostrazione per casi: dove svolgendo i vari casi di una proposizione P dimostriamo che una proposizione Q ad essa collegata è vera. Si basa sul principio che se una proposizione è vera in ogni scenario possibile, allora è vera in generale. La scriveremo come $(P \implies Q ) \wedge(\neg P \implies Q)\equiv Q$

Prima di introdurre il primo algoritmo, è necessario definire la struttura delle regole che utilizzeremo. Queste regole non saranno generiche, ma seguiranno una **forma specifica**, ovvero: $$A_{1} \land A_{2} \land \dots \land A_{n} \rightarrow B_{1} \lor B_{2} \lor \dots \lor B_{k}$$
Dove ogni $A_{n}$ è una **forma atomica positiva**, ovvero una proposizione slegata da congiunzioni logiche, che implica un  $B_{k}$, a sua volta forma atomica positiva. Possiamo riscrivere questo formato nella sua forma equivalente: $$\lnot A_{1} \lor \lnot A_{2} \lor \dots \lor \lnot A_{n} \rightarrow B_{1} \lor B_{2} \lor \dots \lor B_{k}$$
Questa trasformazione si basa sull'applicazione della **legge di De Morgan**, che consente di distribuire le negazioni in una espressione logica.
##### ALGORITMO DI FORWARD CHAINING

L'ide di base è che a partire dai fatti di partenza o regole, li utilizziamo finché riusciamo ad ottenere tutta la conoscenza possibile. Si tratta di un algoritmo iterativo, che ad ogni iterazione va a confrontare le regole con i fatti di partenza ottenendo una conclusione che entrerà a far parte dei fatti. Ad ogni iterazione successiva abbiamo quindi nuove regole su cui basarci, quando non ne abbiamo più l'algortimo si ferma. Questo algoritmo è monotono nell'aggiunta di nuovi fatti ad ogni iterazione:
$\mathbb{F}_{0}=\{A,B,C\dots\}$ 
$\mathbb{F}_{1} \subset \mathbb{F}_{0}$
$\mathbb{F}_{t+1}\subset \mathbb{F}_{t}$
l'algoritmo si ferma quando $\mathbb{F}_{t+1}=\mathbb{F}_{t}$ (il perché verrà spiegato alla prossima lezione), quindi quando non si può più aggiornare l'insieme dei datti noti.
Dato che le regole sono un numero finito, l'algoritmo arriva sempre a termine.
L'unico problema di questo algoritmo è che per rispondere a una domanda specifica ci servono n iterazioni fino ad arrivare alla risposta che cerchiamo (nel frattempo avremo fatto probabilmente molti passaggi inutili).
##### ALGORITMO DI BACKWARD CHAINING

In questo caso patendo da un fatto B noto si procede "indietro" verso i fatti che costituiscono la base di conoscenza. In pratica un fatto B è deducibile se esiste in KB almeno una regola del tipo $A \implies B$. Se B non è prodotto da nessuna regola nella base di conoscenza, posiamo a priori scartare B. Ma se A invece è a sua volta associata ad un'altra proposizione tramite un connettivo logico, dobbiamo porre la stessa verifica di esistenza su A per dimostrare B (quindi ricercheremo una regola nelle KB che si riconduce ad A).

In questo algoritmo oltre alle KB abbiamo anche un insieme di fatti da verificare $\mathbb{Q}$. Per ogni fato andiamo a cercare nella KB tutte le regole in cui il fatto appare a destra. Se la regola che verifica l'esistenza del fatto non è nella KB la si inserisce nell'insieme $\mathbb{Q}$ e diviene un fatto da verificare. Se un fatto di questo insieme non è deducibile esso viene scartato così come tutti i fatti che implica. 