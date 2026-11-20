Lezione 25 - 12.05.2025
Seguendo l'esempio del viaggio Arad-Bucarest visto alla lezione prima, possiamo considerare lo spostamento dell'agente razionale da una città all'altra come: $$s_0 \xrightarrow{a_1} s_1 \xrightarrow{a_2} \cdots \xrightarrow{a_k} s_k$$
e dove $s_{0}$ è lo stato iniziale e $s_{k}$ è uno degli stati goal.
Considerando $\Pi$ come l'insieme di tutti i cammini che portano a uno stato goal e $\text{Costo}(\pi)$ rappresenta il costo totale del cammino $\pi$, la **soluzione ottima** è quella con **costo minimo**: $argmin(Costo(\pi))$.

Un punto fondamentale da tenere presente è che **la soluzione con la sequenza di azioni più breve non è sempre la soluzione ottima**. Questa equivalenza si verifica **solo** nel caso in cui **tutte le azioni abbiano lo stesso costo**. In tali condizioni, ridurre il numero di azioni equivale a ridurre il costo totale; quindi: soluzione ottima = soluzione più corta.
In casi più generali, dove le azioni hanno costi differenti, una sequenza più breve potrebbe risultare **più costosa** rispetto ad altre più lunghe ma con azioni meno onerose. Questo è un aspetto cruciale da comprendere prima di passare agli **algoritmi di risoluzione**.
##### ALBERO DI RICERCA

L’esplorazione del grafo degli stati è tracciata tramite un albero di ricerca in cui lo stato iniziale rappresenta la radice e ogni diramazione è data da azioni e stati successivi. 
L’albero di ricerca tiene traccia dell’esplorazione corrente del grafo degli stati e ad ogni iterazione si aggiorna tramite: l’espansione dello stato corrente (**nodo padre**) con la generazione di **nuovi nodi figli**. I nodi senza figli vengono detti **nodi foglia**, inoltre i nodi foglia in attesa di essere espansi formano **la frontiera F**.
La frontiera F contiene i nodi da espandere e viene gestita tramite le seguenti operazioni:
- **Empty?(F)**: restituisce true se F è vuota (quindi non ci sono nodi da espandere)
- **Pop(F)**: rimuove e restituisce il primo elemento di F (quindi esplora il nodo foglia)
- **Insert(n, F)**: inserisce il nodo n in F (quando si espande un nodo possiamo avere n nodi foglia ora appartenenti all'albero di ricerca, che vengono inseriti nell'insieme della Frontiera)
L’ordine con cui si immagazzinano i nodi in F caratterizza i vari algoritmi di ricerca, che infatti divideremo in base al modo di immagazzinamento.

Nell’esplorazione del grafo può capitare di incontrare dei cicli o, più in generale, dei cammini ridondanti. Per evitare queste situazioni teniamo traccia di tutti gli stati visitati in un **Explored Set E**, altra struttura ausiliaria ma centrale dell'albero di ricerca.

Riprendendo l'esempio del viaggio in Romania, l'albero di ricerca dovrebbe apparire qualcosa come:
![[Pasted image 20250512151453.png]]

Classifichiamo gli algoritmi di ricerca in base ad alcuni criteri:
1. **Completezza**: un algoritmo si dice **completo** se riesce a trovare una soluzione alla richiesta
2. **Ottimalità**: un algoritmo si dice **ottimale** se la soluzione trovata è a costo minimo
3. **Complessità**: ovvero la stima dei costi dell'algoritmo come spazio di memoria e tempo di calcolo. La complessità temporale è legata al **numero di nodi generati**, mentre quella spaziale dipende dal **numero massimo di nodi presenti nella frontiera**.
Altre caratteristiche da ricordare sono:
- **Fattore di ramificazione b**: numero massimo di successori (figli) posseduti da uno stato (nodo)
- **Profondità dello spazio di ricerca d**: minima profondità di un nodo goal, ovvero entro che livello dalla radice si trova il nodo goal

Il primo algoritmo di ricerca che andremo a vedere è **la ricerca in ampiezza**
##### RICERCA IN AMPIEZZA

La **ricerca in ampiezza** (_Breadth-First Search - BFS_) è un algoritmo di ricerca che esplora un grafo o un albero iniziando dal **nodo radice** e procedendo livello per livello. Espande tutti i nodi di una certa profondità prima di passare a quelli del livello successivo.
I passaggi sono:
1. **Inizializzazione**: si parte dal nodo iniziale (_root_, $s_{0}$), che viene inserito nella **frontiera** (F). $E=\varnothing$ all'inizio
2. **Espansione**: Se F è vuota al primo passo l'algoritmo da errore. Se il nodo n non compare in E, espandi n aggiungendo i suoi figli a F e dopo aggiungi n ad E.
3. **Aggiornamento**: i nuovi nodi vanno in fondo a F, i vecchi nodi vengono espansi per primi (algoritmo con priorità **FIFO**, **first-in-first-out**)
4. **Ripetizione**: il processo continua fino a trovare il nodo _goal_ o esaurire i nodi disponibili
![[Pasted image 20250512154520.png]]
In questo algoritmo il goal test su un nodo n viene effettuato quando **n viene generato, non quando viene espanso**, ovvero si effettua il goal test su tutti i nodi figli di un nodo espanso, prim'ancora di visitarli. Questo è estremamente vantaggioso per i costi di memoria rispetto gli altri algoritmi.
I nodi vengono espansi a profondità crescente e soprattutto su livelli paralleli. Per ogni n, la ricerca in ampiezza genera il cammino meno profondo fino ad n. 
Questo tipo di ricerca **è completa** solo nel caso in cui l'ambiente di ricerca è **deterministico** (d è limitato) e **discreto** (b è limitato).
L'algoritmo sarà anche o**ttimale se il costo dei cammini segue una funzione non decrescente** rispetto al livello dei nodi, ovvero: se al crescere del livello esplorato dall'algoritmo il costo di spostamento o è costante o aumenta allora l'algoritmo troverà la soluzione con il costo minimo. Se invece ci fossero **azioni a costo inferiore** nei livelli più profondi, allora la ricerca in ampiezza potrebbe **non essere ottimale**, perché espanderebbe prima i nodi più superficiali senza considerare soluzioni più economiche a profondità maggiori.