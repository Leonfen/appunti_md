Lezione 26 - 06.05.2025

Quel che ci mancava da analizzare nella ricerca in ampiezza era la complessità. Considerando un albero con b figli per ogni nodo la radice genera b figli a livello 1, poi a livello 2 avremo $b^{2}$ figli al 3 avremo $b^{3}$ e così via. Il numero di nodi generati sarà quindi: $b+b^{2}+b^{3}\dots b^d=O(b^d)$ ovvero consideriamo solo il termine di $b^d$ per stimare il costo di questo algorimto perché è quello che cresce più velocemente. Nel caso peggiore la soluzione, nodo goal, si trova nell'ultimo livello d-esimo. Ogni nodo generato rimane in memoria, in particolare avremo $O(b^{d-1})$ nodi in E e $O(b^d)$ noti nella frotniera F, questo considerando la complessità spaziale.
(Non ha ben distinto e spiegato la differenza tra complessità temporale e spaziale in questo ambito).
Quando ogni step ha lo stesso costo, la ricerca in ampiezza è ottimale perché espande sempre il nodo meno profondo. Nel caso generale, invece di espandere il nodo meno profondo, scegliamo di espandere il nodo a cui siamo arrivati con il minor costo complessivo. Chiamiamo g(n) la funzione che restituisce il costo complessivo del cammino dalla radice fino al nodo n. Implementiamo F tramite una coda di priorità ordinata da g.
L'idea è implementare nel nostro algoritmo una **una coda di priorità** nella quale noi assegnamo a ogni chiamata della funzione un coefficiente di priorità.
L'algoritmo quindi come prima inizializzerà la frontiera con la radice e con E vuoto. Se F è vuoto, come nell'algoritmo normale, abbiamo un fail e l'algoritmo si interrompe. Altrimenti cercchiamo il nodo n con il minore costo di g(n) e lo rimuoviamo da F. In questo caso rispetto la nromale ricerca in ampienzza effettuo il goal test sul nodo n e non sui suoi nodi figli. Se n è un nodo goal lo restituisco, altrimenti aggiungo ogni nodo figlio del nodo alla ricerca. In particolare: se c non compare né in E né in F, aggiungilo a F altrimenti, se c compare in F con un costo g più alto, sostituisci il nuovo cammino in F. Il motivo per cui in questo tipo di ricerca non si espande ai figli è che l'algoritmo ricerca il cammino minimo, ma questo è garantito solo fino al nodo a cui è arrivato, la proprietà non si estende ai nodi figli (ESPANDI). Fermandoci al nodo padre e applicando il goal test li e solo successivamente in base a priorità ai figli siamo certi che il stiamo perseguendo il cammino minimo

Quindi: ci sono due importanti differenze con la ricerca in ampiezza
- Il goal test è applicato quando un nodo è selezionato per l’espansione 
- C’è un test aggiuntivo in caso si trovi un cammino migliore per un nodo che sta sulla frontiera
![[Pasted image 20250506123523.png]]
(tutta questa parte è scritta completa sul quaderno)

<span style="color:rgb(192, 0, 0)">La ricerca uniforme espande i nodi ordinati secondo i costi dei loro cammini ottimali</span>.<span style="color:rgb(192, 0, 0)"><span style="color:rgb(192, 0, 0)">
</span>
</span> 

Se esistono azioni a costo zero la ricerca a costo uniforme può entrare in loop. Se tutte le azioni hanno costo zero l'algoritmo circa collassa sulla ricerca in ampienzza, con la differenza di quando pone il goal test (farà dei cicli in più perché esso sarà applicato sui nodi genitori e non su quelli figli).

Considerando il costo minimo di un azione $\varepsilon > 0$ e  C* il costo della soluzione ottimale, il costo spaziale/temporale della ricerca uniforme è: $O(b^{1+\lfloor  {C^* \over \varepsilon}\rfloor})$. 

##### RICERCA IN PROFONDITA'

L'idea alla base p molto simile alla ricerca in ampiezza , ma in questo caso si sfrutta un sistema LIFO. Il nodo più recente è il più profondo perché è di un livello più profondo del nodo padre che era stato scelto precedentemente. La ricerca in profondità può essere implementata in maniera ricorsiva.
In pseudocodice l'algoritmo può essere scritto come:
def Rec-DF(problema, n): Se n è un nodo goal, restituiscilo Per ogni c nodo figlio di n richiama Rec-DF(problema, c)

In schema: 
![[Pasted image 20250506130724.png]]

Rispetto la ricerca in ampiezza quella in profondità è eglio per ...
Alcuni svantaggi sono docuto all'entrar dentro i loop nella versione ricorsiva (che non completa la ricerca). La verisone standard, ovvero quella non ricorsiva, ritrova la soluzione sicuramente, ma non è detto sia quella migliore: incapperà nella prima che trova, pur essendo subottimale. Non c'è alcun parametro come la distanza dalla radice nella ricerca in ampiezza che ci permette di stimare quanto buona sia la soluzione trovata. 

La versuibe standard di ricerca in profondità è poco efficiente all'aumentare dei noddi del grafo, a nodi infiniti il costo temporale andrà ad infinito. Nella ricerca in ampiezza abbiamo dato dei limiti ai numeor di espansionid a dare, questo in questo tipo di ricerca non si può fare. In quella ricorsiva anche peggio perché il numero di cicli può essere maggiore del numero dis tati.

La complessità spaziale invece:
- per la versione standard nel caso peggiore devo inserire in E tutti i nodi dell’albero di ricerca. Questi sono dell’ordine O(b m)
- per quella ricorsiva bisogna tenere in F un unico cammino dall’origine fino a una foglia e che tutti i fratelli ancora non espansi dei nodi sul cammino. Una volta che un nodo e tutti i suoi discendenti vengono espansi, questo viene rimosso da F e non compare più in nessuna parte della memoria. Il costo complessivo è O(bm)

Per mantenere la leggerezza di questa versione, specialmente quella ricorsiva, ma garantendo una soluzione possiamo fissare la prodondità di ricerca $l$ ad una certa soglia, considerando i nodi entro quella soglia (in genere fissata in base alla natura del problema). Questo risolve il problema dei loop ma non quella del risultato migliore, ergouna soluzione la troviamo ma potrebbe essere subottimale.Ovviamente se non c'è alcuna soluzione a profondità $l$, quindi la profondità della soluzione $d >l$, non otteniamo alcuna soluzione. 
In pseudocodice:
def Rec-DL(problema, n, ℓ): Se ℓ = 0, restituisci fail Se n è un nodo goal, restituiscilo Per ogni c nodo figlio di n richiama Rec-DL(problema, c, ℓ − 1)

Nella sua versione ricorsiva l’algoritmo ha complessità temporale O(b^ ℓ ) e complessità spaziale O(bℓ).
