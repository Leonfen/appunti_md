Lezione 4 - 04.03.2025
Se l'iperpiano è rappresentato dalla formula $<w,x> + b = 0$[^1], i due semispazi ad essi correlati si esprimeranno dalle disuguaglianze $<w, x> + b < 0$ e $<w, x> + b > 0$. Considerando il label set daremo al primo semispazio l'etichetta - e all'altro l'etichetta + attraverso la funzione sign, come visto sul finire della scorsa lezione. 
$$ h_{w}(x) = sign(<w,x> + b) $$
L'obbiettivo è trovare una funzione h(x) che minimizzi il rischio empirico $L_S(h)$, ma per farlo anzitutto dobbiamo considerare il training set **come linearmente separabile**: ovvero che può essere diviso perfettamente da un iperpiano determinato da una funzione lineare.

Questa proprietà di separabilità può essere rappresentata in questo modo:
$$ sign(<w, x_i> + b) = y_i$$
ovvero il valore di etichetta y dell'elemento i-esimo elemento[^2] deve coincidere con il segno del semispazio. 
Può anche essere scritto come $$y_(<w, x_i> + b) > 0$$E' equivalente, in quanto il prodotto tra i due termini è positivo solo all'occorrenza che i due coincidano nel valore di 1[^3]. 

Tuttavia, i dataset reali spesso **non** sono perfettamente separabili. Pertanto, dovremo considerare tecniche più avanzate.

Il problema della separazione lineare può essere scritto come un'istanza di **Programmazione Lineare** (da questo il titolo del paregrafo), in cui i vincoli esprimo il fatto che oggetti di classi diverse stiano in uno dei due semipiani opposti all'altro (un semipiano per classe) scritto come:$$y_i(<w', x'_i>) > 1$$
Dove l'indice i indica che sono tanti vincoli quanti sono gli attributi del dato x. 
Mentre per la funzione obbiettivo sarà la minimizzazione scriveremo $$min(<w', 0_{d+1}>)$$
Dove il secondo è un vettore nullo con tutte le componenti uguali a zero. Significa essenzialmente minimizzare la distanza tra il punto del dataset e l'iperpiano.
<span style="color:rgb(0, 176, 240)">Minimizzando la distanza tra l'iperpiano e i dati, si riduce il rischio di overfitting. Un iperpiano che passa vicino ai punti dei dati sarà in grado di generalizzare meglio su nuovi dati, piuttosto che adattarsi solo ai dati di addestramento. Un iperpiano ottimale sarà meno influenzato dai dati anomali o rumore nel dataset, portando a un modello più robusto.
</span>

##### PERCEPTRON DI ROSENBLATT
![[Pasted image 20250310121722.png]]
Lo abbiamo intravisto nel corso di data mining, ma repetita iuvant. 
Come un neurone riceve numerosi segnali del tipo eccitatorio o inibitorio (quindi 1 e 0) sulle sinapsi e poi produce in uscita un segnale che può essere a sua volta inibitorio o eccitatorio; così si comporta anche un perceptron. Se nei neuroni il segnale in arrivo dalle sinapsi varia di intensità in base a una moltitudine di fattori (iperpolarizzazione, potenziamento sinaptico, tipo di neurotrasmettitore) nel perceptron questa varianza è rappresentata da un vettore dei pesi _w_ le cui componenti sono il peso di ogni dato sull'algoritmo di classificazione del perceptron. L'output del perceptron come si vede è la funzione di ipotesi $h_w(x)$. 

L'algoritmo del perceptron può essere schematizzato come:

$w'^{0}=[0,\dots,0]$
while $\exists \text{ }i \text{ }/ \text{ }  y_i(<w'^t, x'_i>) \leq 0$:
    $w'^{t+1}  = w'^t +\eta y_ix'_i$
    t = t+1

<span style="color:rgb(255, 104, 204)"> 
Quello sopra scritto è un algoritmo matematico che viene iterato finchè non si esauriscono tutti gli elementi presenti nel training set, (e che rispettino il vincolo $y_i(\langle w', x'_i) \rangle > 1$)) tale che il peso seguente ($w^{(t + 1)}$) venga riaggiornato a partire dal peso di partenza. Successivamente verrà reiterato l'algoritmo, aumentando il tempo (passando quindi alla prossima "epoca")  
<\span>


L’algoritmo del perceptron segue un approccio iterativo per aggiornare i pesi, partendo da un’assegnazione casuale e correggendoli fino a che tutti i punti del **training set** siano classificati correttamente. Se il punto $x_i$ è classificato erroneamente (ovvero quando il vincolo della separazione lineare è minore o uguale a 0), il peso viene aggiornato **avvicinando** l’iperpiano verso la classificazione corretta. Questo processo continua fino a che **tutti i punti del training set sono correttamente classificati**. La costante $\eta$ è il tasso di apprendimento, equivalente al parametro di passo. 
Ma come siamo sicuri che lo spostamento sia sempre positivo? Dimostriamolo:

Un aspetto fondamentale dell'aggiornamento del **perceptron** è il modo in cui il **prodotto scalare** si comporta sotto le trasformazioni. Se nel prodotto scalare compare una **somma**, possiamo sfruttare la proprietà distributiva: $$(a + b) \cdot c = a\cdot c + b \cdot c$$Questa proprietà permette di scomporre l’aggiornamento dei pesi e di analizzare separatamente il contributo di ciascun termine.
Un'altra proprietà importante è che, se un termine **costante** è presente in un prodotto scalare, può essere **portato fuori** dal prodotto stesso: $$(c \cdot a) \cdot b = c \cdot (a \cdot b)$$Queste regole sono cruciali per comprendere il comportamento della regola di aggiornamento del perceptron. 
$$w^{(t + 1)} = w^{(t)} + \eta \cdot y_i \cdot x_i$$$$w^{(t + 1)} \cdot x_i = w^{(t)} \cdot x_i + \eta \cdot y_i \cdot x_i \cdot x_i$$
Poiché $y_i$ è sempre $\pm 1$, il valore $y_i^2$ è sempre 1. Inoltre, la quantità $x_i \cdot x_i$ è la **norma al quadrato** del vettore $x_i$: $$||x_i||^2$$Quindi, il valore del prodotto scalare dopo l’aggiornamento aumenta sempre di una quantità **positiva**: $$w^{(t + 1)} \cdot x_i = w^{(t)} \cdot x_i + \eta||x_i||^2$$Questo significa che, ad ogni iterazione, l’algoritmo **spinge il separatore nella direzione corretta**, riducendo progressivamente l'errore.

Se il dataset è **linearmente separabile**, esiste <span style="color:rgb(192, 0, 0)">un  numero finito di aggiornamenti  necessari per trovare il separatore corretto</span>. In particolare, si può dimostrare che il perceptron converge entro al massimo: $T \leq (RB)^2$, dove con R intendiamo la cardinalità dell'intero dataset (ovvero tutte le $x_i$ presenti) e B è legato al **minimo margine di separazione**  tra le classi. In particolare definiamo B come: $B= min\{|w'|: \forall x_{i} \in S, y_{i}<w',x_{i}> \geq 1\}$ ovvero la minima norma del vettore w' nell'insieme dei vettori che rispettano il vincolo di separazione lineare. 
Si noti che nella realtà non sempre il dataset è linearmente separabile e che molto spesso B non è nota.

<span style="color:rgb(0, 176, 240)">Alternativamente si può scrivere il limite di passaggi necessari come </span>$T \leq (\frac{R}{\gamma })^{2}$ <span style="color:rgb(0, 176, 240)">dove</span> $\gamma$ <span style="color:rgb(0, 176, 240)">è margine geometrico del dataset e svolge la stessa funzione di B</span>
 

[^1]: <span style="color:rgb(255, 104, 204)"> NB, l'operazione "$\langle w, x \rangle$" è un prodotto scalare fra il vettore dei pesi $\mathbb w$ e il vettore attributi $\mathbb x$

[^2]: Secondo questa definizione il range può assumere solo due valori discreti: 0 e 1 (data la funzione segno)

[^3]: Questa è una dicitura che ritroveremo invece nella costruzione di problemi di ottimizzazione lineare: non sarebbe altro che un vincolo.
