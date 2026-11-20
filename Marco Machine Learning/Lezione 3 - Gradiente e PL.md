Lezione 3 - 27.02.2025
Prima di andare avanti nella ricerca di una classe di ipotesi ottimale è necessario richiamare alcuni concetti fondamentali dalla matematica


La norma di un vettore è la radice quadrata della somma al quadrato delle sue componenti. La norma è una misura della grandezza di un vettore, analogamente al valore assoluto di un numero reale. 
$$|\vec{x}| = \sqrt{\sum_{i = 1}^nx_i^2}$$ 

In ambito informatico indichiamo il prodotto scalare tra due vettori X e Y come:
$$
<X,Y> = \sum x_{i}y_{i}=(x_{1}y_{1}+x_{2}y_{2}+x_{3}y_{3}\dots x_{n}y_{n})
$$
L'operazione consiste nel moltiplicare ogni riga della prima matrice per ogni colonna della seconda matrice e sommare i prodotti corrispondenti.
Ad esempio, consideriamo due matrici $A$ e $B$: $$A = \begin{bmatrix}1 & 2 \\ 3 & 4\end{bmatrix} \quad B = \begin{bmatrix}0 & 1 \\ 2 & 3\end{bmatrix}$$Il loro prodotto sarà: $$A \cdot B = \begin{bmatrix} (1 \cdot 0 + 2 \cdot 2) & (1 \cdot 1 + 2 \cdot 3) \\ (3 \cdot 0 + 4 \cdot 2) & (3 \cdot 1 + 4 \cdot 3) \end{bmatrix} = \begin{bmatrix}4 & 7 \\ 8 & 15\end{bmatrix}$$Una proprietà importante del prodotto tra matrici è che, in generale, **non è commutativo**, cioè: $$A \cdot B \not = B \cdot A$$

Esiste la matrice identità, tale per cui: $A*I = I*A = A$. La matrice identità può essere vista come l'analogo del numero 1 per il prodotto tra numeri reali. È una matrice quadrata con elementi pari a 1 sulla diagonale principale e 0 altrove: $$I = \begin{bmatrix}1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1\end{bmatrix}$$

- $A^{-1}$ = MATRICE INVERSA, ovvero quella per cui $A*A^{-1}=A*A^{-1}=I$

- $A^t$ = MATRICE TRASPOSTA, ovvero con righe e colonne invertite rispetto la matrice A
   Se partiamo dalla matrice $$A = \begin{bmatrix}1 & 2 & 3 \\ 4 & 5 & 6\end{bmatrix}$$La sua trasposta sarà: $$A^T = \begin{bmatrix}1 & 4 \\ 2 & 5 \\ 3 & 6\end{bmatrix}$$

- $A^m$= MATRICE SIMMETRICA, ovvero una matrice trasposta identica alla matrice originale
   Ad esempio, la seguente matrice è simmetrica: $$S = \begin{bmatrix}1 & 2 & 3 \\ 2 & 5 & 6 \\ 3 & 6 & 9\end{bmatrix}$$
 Una proprietà fondamentale delle matrici è che **una matrice può sempre essere moltiplicata per la sua trasposta**. Quindi il prodotto: $A^T*A$ è sempre definito ed è una **matrice quadrata di dimensioni**. Questo risultato è particolarmente utile nelle applicazioni di machine learning, specialmente nella costruzione di matrici di covarianza e nel calcolo delle derivate nei modelli di regressione lineare.
---
##### DISCESA DEL GRADIENTE
La ricerca di un ipotesi $h_{s}$ richiede di trovare una funzione $f(w): R^d \to R$, ovvero una funzione reale con parametro w. Questo viene fatto tramite la tecnica della **Discesa del Gradiente** (**GD**). Si tratta di un algoritmo iterativo che aggiorna il valore del minimo corrente sfruttando il **gradiente della funzione**, che ci permette di determinare la direzione di massima variazione di una funzione in uno spazio multidimensionale.. Il gradiente individua la direzione di crescita della funzione, quindi l’idea è spostarsi nella direzione opposta, ricercando di volta in volta il minimo della funzione stessa. Nello spostamento bisogna tenere in considerazione anche l’entità dello spostamento η, detto parametro di passo.

Il gradiente di una funzione f(x) come la derivata parziale di ogni sua variabile: 
$$\nabla f = \left( \frac{\partial f}{\partial x_1}, \frac{\partial f}{\partial x_2}, \ldots, \frac{\partial f}{\partial x_n} \right)$$
se ad esempio $f(x_{1}, x_{2}) = x_{1}^2 +x_{2}^2$, il gradiente sarà al somma delle derivate parziali ovvero $\nabla f(x)= 2x_{1} +2x_{2}$

Se abbiamo un vettore a 5 dimensioni andremo a derivare ciascuna componente in maniera parziale, cioè rispetto alla variazione infinitesima di quella componente.
In quanto derivata nei punti di minima e di massima il gradiente sarà uguale a 0
![[Pasted image 20250309165526.png]]
A livello algoritmico possiamo considerare la discesa del gradiente considerando un punto iniziale $w^{0}=[0, 0, \dots, 0]$. Consideriamo la funzione di spostamento per questa curva paraboloide in 2 dimensioni come: 
$$
w^{t+1}=w^t- \nabla \eta f(w^t) 
$$
ovvero il punto a t+1 sarà uguale al punto a t meno lo spostamento che sarà opposto al gradiente (quindi alla crescita) della funzione, con passi sempre più piccoli. Il parametro $\eta$  nella funzione prende il nome di learning rate, che approfondiremo tra poco.
![[Pasted image 20250309170012.png]]
Se abbiamo una curva paraboloide in 3 dimensioni, come mostrato su, definiremo **le curve di livello** come le linee lungo le quali la funzione assume un valore costante: in questo caso circonferenze concentriche i cui punti appartenenti alla curva hanno tutte derivata uguale. 
<span style="color:rgb(192, 0, 0)">Nelle funzioni di una sola variabile non esiste il concetto di curve di livello</span>, perché il grafico della funzione è semplicemente una curva in due dimensioni. Invece, quando si considera una funzione di due variabili, possiamo visualizzare come i punti con lo stesso valore della funzione si distribuiscono nel piano $xy$. 
Possiamo immaginare di tagliare la superficie della funzione con piani paralleli al piano $xy$: le intersezioni risultanti formano le curve di livello
L'algoritmo di discesa del gradiente in questo caso sarà uguale a quello in 2D.
Il gradiente per sua definizione punterà sempre nella direzione opposta al crescere delle curve di livello, di conseguenza il numero di curve di livello determinerà il numero di passaggi che il gradiente dovrà fare per raggiungere il minimo della funzione
L'obbiettivo fondamentale di ottimizzazione della tecnica di discesa del gradiente è ridurre il numero di passi per ridurre i costi totali di calcolo.
![[Pasted image 20250309171301.png]]
Quando noi ci spostiamo da una curva di livello all’altra il passo è determinato da un numero reale costante, il learning rate, il cui valore cambia enormemente i risultati del GD: se $\eta$ è troppo elevato può succedere che il gradiente diverga dal valore minimo della curva, come mostrato nel terzo grafico; se è troppo piccolo lo spostamento sarà minimo, fenomeno legato all'overfitting .

Ci sono però alcuni problemi: l'inizializzazione (ovvero trovare il punto $w^0$ da cui partire) è complessa  e dipende dal tipo di funzione che stiamo considerando: ad esempio in una funzione convessa (ovvero una funzione in cui <span style="color:rgb(192, 0, 0)">la congiungente dei due punti della curva sta sempre sopra la curva stess</span><span style="color:rgb(192, 0, 0)">a</span>) vale la proprietà che un punto di minimo locale è anche globale, quindi possiamo trovare un qualsiasi punto $w^0$ anche con un algoritmo randomico e giungeremo sempre a un valore minimo assoluto.   In una funzione non convessa invece la randomicità del punto di inizializzazione cambia il minimo locale a cui possiamo arrivare:
![[Screenshot 2025-03-09 172312.png]]
Nella funzione di cui sopra un diverso punto di partenza $w^0$ può cambiare non solo il numero di passi fino a un punto di minimo, ma anche che potremo finire per trovarci in un punto di minimo locale e non globale (quindi ottenere una soluzione subottimale). 
Per risolvere lanciamo il programma con più iterazione e più punti di inizializzazione random e, ottenuti diversi valori di minimo locale, scegliamo il più piccolo di tutti.

<span style="color:rgb(0, 176, 240)">Esistono altri algoritmi per uscire da punti di minimo locale, come: simulated annealing, algoritmi genetici, adam optimizer. </span>

##### IPERPIANO
Un iperpiano è un conc e PROGRAMMAZIONE LINEAREetto matematico che generalizza la nozione di piano in spazi a dimensioni superiori. In un contesto tridimensionale (3D), un iperpiano è semplicemente un piano, mentre in uno spazio a dimensioni superiori (ad esempio in uno spazio a quattro dimensioni o più), un iperpiano è un sottospazio piatto di una dimensione inferiore rispetto allo spazio in cui si trova.

L’iperpiano è determinato dall’equazione di una retta in due dimensioni: 
$$a_{1}x_{1}+a_{2}x_{2}+b=0$$
Quindi la somma di almeno due variabili moltiplicati per i loro coefficienti + un valore b detto termine di bias (che ci serve perché così abbiamo tutte le infinite rette non solo quelle passanti per l'origine). 
Nota: non usiamo x e y, ma $x_1$ e $x_2$ perché poi andremo a generalizzare rispetto ai dati in un dataset (e chiameremo le componenti allo stesso modo).

In 3D come detto corrisponde a un piano, in 4D corrisponderà a un elemento in tre dimensioni e così via generalizzeremo a N dimensioni con la formula:
$$
\sum_{i=1}^{N}{a_{i}x_{i}} +\text{ }b = 0
$$
Scritta in questa forma possiamo rappresentare l'iperpiano come un prodotto scalare tra i vettori $x = [x_{1}, x_{2}, x_{3}… x_{n}]$ e $w = [w_{1}, w_{2}, w_{3}…w_{n}]$ scritto come $<w, x> + b = 0$ 
ovvero $\sum_{i=1}^{N}{w_{i}x_{i}} +\text{ }b = 0$

Rendendo ancora più elegante il calcolo dell'iperpiano possiamo modificare i vettori:
$$
x' = [x'_{1}, x'_{2}, x'_{3}… x'_{n}, 1] \text{ , } \text{ } w' = [w'_{1}, w'_{2}, w'_{3}…w'_{n},\text{ } b]
$$
in modo che l'ultimo termine della sommatoria sia 1*b, ottenendo come formula dell'iperpiano $<w', x'>=0$. 

Gli iperpiani servono perché dividono lo spazio dei dati in due semispazi, aiutando la categorizzazione. Sono dunque alla base di numerosi algoritmi di classificazione come: SVM, Neural Network, Perceptron.  Infatti se avremo il valore di <w', x'> negativo avremo il dato x in uno dei semispazi, se positivo nell'altro, se esattamente uguale 0 ci troveremo sull'iperpiano.
![[Pasted image 20250309191903.png]]

In questo modo possiamo scrivere la funzione di ipotesi come:
$$
h_{w}(x)=sign(<w',x'>)
$$
La funzione "sign" restituisce +1 se il valore tra parentesi è positivo e -1 se è negativo. 
Questo formato semplifica la scrittura della funzione di ipotesi e il calcolo dell’ipotesi per il rischio minimo. 