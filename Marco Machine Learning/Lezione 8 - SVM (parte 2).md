Lezione 8 - 12.03.2025
##### TRASFORMAZIONI E KERNEL
Il modello di soft SVM da una separazione ottimale (ma non la migliore possibile) nei casi in cui il training set non è linearmente separabile. 
![[Pasted image 20250312115315.png]]
Considerando questo dataset a dimensione 1 un iperpiano è rappresentato da una soglia, un unico punto: ad esempio metteremo due soglie in questo caso e al centro classificheremo come cerchi e ai margini come X. Questo tipo di training set non si prestano bene alla separazione lineare (come trovi la funzione di una retta che tagli il set con le due soglie suddette? non si può intuitivamente). L'idea per ottimizzare meglio l'applicazione di un classificatore in questo caso è la trasformazione non lineare, già vista nella lezione:
Consideriamo ogni punto nel nuovo spazio dimensionale come quello formato dai punti $\varphi (x)=(x_{1}^{2},x_{2}^{2}, \sqrt{ 2 }x_{1}x_{2})$, ovvero il quadrato dei gli attributi di x di x:
![[Pasted image 20250312115934.png]]
Adesso è molto semplice trovare un separatore lineare, ma ovviamente vogliamo riportarci alla funzione originale. Se a una dimensione maggiore il nostro iperpiano è $y=4$, la classificazione dei punti dipende se essi si trovano sopra o sotto alla retta, quindi dovremo considerare i due casi $x^{2}<4$ e $x^{2}>4$ (teniamo conto del valore quadratico del dataset originale).
La soluzione delle due disequazioni ci darà la classificazione delle x (ovvero $x<-2 \wedge x>2$) e dei cerchi ($-2<x<2$).
![[Pasted image 20250312120619.png]]
La trasformazione $\varphi$ (phi) determina la dimensione dello spazio di arrivo su cui noi ricerchiamo un iperpiano separatore. Ovviamente lavorare a alta dimensionalità è complicato e oneroso a livello di calcolo, tanto che viene definita una **maledizione della dimensionalità**: all'aumentare della dimensionalità del dataset abbiamo infatti:
- aumento del costo di computazionale
- maggiore sparsità dei dati nel dataset (aumenta la distanza tra i punti)
- le distanze tra i punti inoltre diviene meno discriminante (la differenza tra la distanza minima e quella massima si riduce e tende a zero, ovvero la distanza come criterio perde di capacità di classificazione)

Vogliamo trovare un modo di lavorare non in maniera esplicita (come con i predittori polinomiali), mantenendo l'efficacia del lavorare a dimensioni maggiori ma riducendo le problematiche suddette.

Per fare ciò introduciamo le **funzioni di Kernel**. La funzione di Kernel che simula un prodotto scalare tra due punti del dataset (x e x') in uno spazio a dimensione più alta senza necessitarci di calcolare la trasformazione (questa cosa prende il nome di **Kernel Trick**):
$$
K: X\to X \to R, \text{ } K(x,x')= <\varphi(x),\varphi(x')>

$$
<span style="color:rgb(0, 176, 240)">La dimostrazione di questa uguaglianza è stata fatta nella lezione</span> [[Lezione 9 - Codice SVM]]

Il Kernel ci può aiutare nella formulazione duale: come abbiamo visto la scorsa lezione [[Lezione 7 - SVM (parte 1)]] con essa possiamo calcolare la funzione obbiettivo di ricerca dell'iperpiano con i soli prodotti scalari, in particolare:
$$
min_{\alpha \in R}\sum_{i=1}^m \sum_{j=1}^m\alpha_{i}\alpha_{j} \text{ }K(x_{i},x_{j}) +{C \over m} \sum_{i=1}^m max\left( 0,1-\sum_{j=1}^m \alpha_{i}\text{ }K(x_{i},x_{j}) \right)
$$
Vediamo alcune funzioni di Kernel particolari:
* **Kernel Lineare**: $K(x,x')= <x,x'>$[^1]
- **Kernel Polinomiale**: $K(x,x')=(\gamma<x,x'>+r)^n$ [^2]
  dove n è il grado del polinomio e $\gamma$ e $r$ sono parametri che controllano quanto i punti di input influenzano la trasformazione nello spazio delle caratteristiche.
  In questo kernel la dimensione di arrivo sarà composta da tutti i monomi fino al grado n ($x,x^{2},x^{3},\dots,x^n$). Ma se le variabili sono due, x e y, il kernel conterrà non solo gli esponenziali delle due variabili ma anche i prodotti tra essi ($x^{2},y^{2},xy, x^{3}, y^{3},xy^{2},x^{2}y,x^4, \dots$), rendendo lo spazio di arrivo di dimensione esponenziale (inammissibile per il costo computazionale che si raggiungerebbe)
- Kernel Gaussiano: $K(x,x')=\exp(-\gamma||x-x'||^{2})^n$ [^3]
  A differenza del kernel polinomiale, che proietta i dati in uno spazio di dimensione finita (anche se molto grande), il kernel gaussiano proietta i dati in **uno spazio di dimensione infinita**.L’intuizione alla base di questa affermazione proviene dallo sviluppo in _serie di Taylor_ della funzione esponenziale.
  La funzione esponenziale può essere rappresentata come una serie infinita di potenze: $$e^x = \sum_{n = 0}^\infty \frac {x^n}{n!}$$Ciò implica che un kernel basato su un’esponenziale include **tutti** i monomi possibili delle variabili di partenza, senza un limite sul grado $N$. Ovviamente non continueremo la serie all'infinito ma <span style="color:rgb(192, 0, 0)">ci fermeremo prima</span> ad un approssimazione abbastanza convincente da restituirci un modello predittivo adeguato

<span style="color:rgb(0, 176, 240)">Per continuità di spiegazione la parte di codice di questa lezione è stata integrata con quello spiegato nella successiva</span>

[^1]: Usato soprattutto in dataset vagamente lineari

[^2]: Usato in dataset che seguono un andamento esponenziale: andrà infatti a generare un iperpiano a curva

[^3]: Utilizzato in dataset che seguono figure geometriche complesse, come una spirale
