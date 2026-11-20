Lezione 5 - 05.03.2025
##### REGRESSIONE LINEARE
L'obbiettivo di una regressione è predire un valore per una variabile reale y date le variabili di input x (dette regressori). Ad ognuna delle due variabili è assegnato uno dei due assi cartesiani (no shit)

La funzione in questo contesto può considerare una solo regressore alla volta: nella funzione di iperpiano possiamo usare almeno due x nel piano cartesiano (ogni x è un attributo) e la y ci viene data dalla funzione di ipotesi, qui invece per rappresentare un dato a due variabili ci serve uno spazio tridimensionale. Questo significa che, se nel caso della classificazione si poteva separare i dati con una linea o un iperpiano, nella regressione è necessario considerare una dimensione aggiuntiva per rappresentare la variabile target $Y$ . Quindi un asse in più, una dimensione in più da considerare rispetto la funzione dell'iperpiano.

Se in un iperpiano facciamo un vero e proprio taglio n-1 dimensionale rispetto al piano di riferimento, in un funzione di regressione cerchiamo di predire il valore in funzione di tutti quanti gli altri punti che abbiamo.
![[Pasted image 20250310162419.png]]
- Graficamente nell'iperpiano generiamo una funzione che separi al meglio possibile i due sottospazi di dati, nell'ottica di predire la classificazione di nuovi dati in input. 
- Nella regressione generiamo una funzione che intersechi il più possibile i dati, in funzione di predire il valore di futuri dati in input 

Quando si costruisce un modello di regressione, l’obiettivo principale è ridurre l’errore nella previsione dell’output. Tuttavia, la definizione di errore nella regressione è diversa rispetto alla classificazione. Per quantificare l’errore, si utilizza una **funzione di loss**, che misura la discrepanza tra la previsione del modello e il valore reale. Una delle funzioni di loss più comuni per la regressione è **loss dell'errore quadratico** ($l_{sq}$). L'errore empirico della regressione si scriverebbe in questo caso come: 
$$L_{S}(h)=\frac{1}{m} \sum_{i=1}^{m} l_{sq}(h(x_{i},y_{i}))$$
Che può essere formalizzato con la formula del **errore quadratico medio (MSE - Mean Squared Error)**: $$L = \frac 1 m \sum_{i = 1}^m (h(x_{i}) - y_i)^2$$
Con y rappresentante il valore reale, m la cardinalità del dataset e h la funzione di ipotesi. Ci serve in questo caso a misurare la deviazione standard dei punti del training set dal valore di regressione più vicino.  Si usa l'errore quadratico così tutti i valori sono positivi. 
La funzione va quindi minimizzata: $$min[\frac 1 {2m} \sum_{i = 1}^m (<w,x_{i}> - y_i)^2]$$
(Il lettore non si curi al momento di quel "2" apparso al denominatore, sarà più chiaro in seguito)
Per minimizzare questa quantità consideriamo una funzione $f(w)=\frac 1 {2m} \sum_{i = 1}^m (<w,x_{i}> - y_i)^2$, uguale a su. Si tratta di una funzione convessa, quindi possiamo applicare il gradiente per ricercarne il valore minimo come visto nella [[Lezione 3 - Gradiente e PL]].
$$ \nabla f(w)= {\partial f(w) \over \partial w_{j}}= \frac 1 {m} \sum_{i = 1}^m (<w_{j},x_{i}> - y_i)x_{i}$$
(il 2 aggiunto precedentemente serviva puramente per semplificare la derivata parziale al numeratore)
L'algoritmo della regressione lineare sarà quindi:

$w'^{0}=[0,\dots,0]$
for t = [1, 2, 3, ..., T]:
    $w'^{t+1}  = w'^t -\eta \nabla f(w')$

Il vettore _w_ che minimizza il rischio empirico si può anche scrivere in forma chiusa come:
$$ w = (X^T*X)^{-1} * X^Ty$$
Dove X è la matrice dei dati $X^T$ è la sua trasposta e y è il valore "reale" dell'attributo  da predire 

{<span style="color:rgb(0, 176, 240)">il prof non dimostra come si arriva a questa formula e francamente meglio così perché sono numerosi passaggi di derivazione parziale a partire dall'errore quadratico medio. Prendete la formula per buona</span>}

A confronto l'equazione in forma chiusa non richiede un processo iterativo, il calcolo dell'inversa è però oneroso (anche perché $X^T*X$ potrebbe non essere invertibile). La forma a gradient descent ha però la problematica di dover impostare di volata in volta il learing rate e decidere criteri di arresto, ma il costo computazione è inferiore. 

##### REGRESSIONE POLINOMIALE
Non tutti i dataset sono associabili ad una regressione lineare, poiché la dispersione dei dati potrebbe assumere una forma non lineare ma di "curva". In questi casi dovremo considerare dei polinomi di grado $n: h_w(x)= w_0 + w_1x +w_1x^2 + ... +w_nx^n$ per studiare una regressione non lineare, ma **polinomiale**. 
Per rendere più semplice l'analisi (o per altre ragioni), consideriamo un nuovo insieme di variabili 
$x: [ 1, x^1, x^2, ... x^n] = \varphi_n(x)$ considerando  un vettore $\varphi$ in cui le sue componenti sono le potenze di x fino al grado n. 
In questo modo $h_w(x)= <w, \varphi_n(x)>$  

Abbiamo trasformato così un problema di regressione polinomiale d = 1, in un problema di regressione lineare con d = n +1. "_d_" intende il numero di regressori che consideriamo: siamo passati da un solo regressore in condizioni di non linearità a una situazione con più regressori ($x^2, x^3,$fino  a $x^n$) che dipendono dal regressore polinomiale, permettendo l'utilizzo dei regressori lineari anche se il modello di partenza non lo era di base.
Il grado n del polinomio è un **iperparametro** del modello, ovvero un parametro che viene definito a priori per la risoluzione del modello stesso, differente dai parametri per esempio contenuti nei dati. 
Adesso, perché siamo certi che questa traslazione a n+1 regressori è efficace?

Dalla matematica sappiamo che <span style="color:rgb(192, 0, 0)">da n +1 punti passa uno e un solo polinomio di grado n che passa per quei punti</span>:
- per 2 punti passa una e una sola retta che li allinea 
- per 3 punti passa uno e un solo piano che li interseca
- per 4 passerà un solo solido e così via
Quindi esiste matematicamente esiste sempre una funzione che passa per tutti i punti, ma vogliamo evitare di trovarla nella maggioranza dei casi, sia per questioni di costo che per questioni di overfitting (il rischio empirico sarebbe 0 ma l'errore di generalizzazione sarebbe altissimo). In altre parole ci basta una funzione che sia brava a predire, non una che sia perfetta perché sarebbe controproducente e ci metteremmo troppo a trovarla. 

<span style="color:rgb(0, 176, 240)">La rappresentazione a spazio tridimensionale è ancora possibile (con due regressioni), diventando geometricamente impossibile a 3 o più regressor</span><span style="color:rgb(0, 176, 240)">i</span>
##### REGRESSIONE LOGISTICA
Per il task di classificazione i due metodi di separazione lineare che abbiamo visto (Programmazione Lineare e Perceptron) falliscono su un training set non separabile. Si introduce quindi per queste situazioni la **Regressione Logistica** come strumento di classificazione.

Invece che dare un booleano, la regressione logistica risolve il task di classificazione dando un valore continuo nell'intervallo [0, 1]. Tale valore corrisponde alla probabilità condizionata di assegnazione di x alla categoria y = 1, quindi $h(x)=P[y=1|x]$. 

Vogliamo sempre usare dei separatori lineari, la precedente lezione abbiamo usato la funzione sign, ora dobbiamo usare una funzione che dia un output 0-1. Per farlo useremo la funzione sigmoide: $h(x)=\sigma<w,x>$ con sigma uguale a: $$\sigma(z)=\frac{1}{1+e^{-z}}$$
Gli output devono essere solo o 0 o 1 perché nonostante il nome la Regressione Logistica non è un metodo di regressione, ma un classificatore. Si chiama regressione perché comunque assegna un valore continuo, ovvero la probabilità di assegnazione ad una classe. 
![[Pasted image 20250315163644.png]]
Il grafico della funzione sigmoide può approssimare una funzione con solo 2 stati, appunto 0 e 1, e le sue proprietà sono:
- mappa tutti i valori nell'intervallo [0, 1]
- $\sigma(0)=0.5$ quindi il punto x sarà considerato nella classe "giusta" se $h_{w}(x) \geq 0.5$ e "nell'altra" altrimenti
- $\lim_{ n \to + \infty }\sigma(z)=1$
- $\lim_{ n \to - \infty }\sigma(z)=0$
- la derivata: $d\sigma(z)=\sigma(z)(1-\sigma(z))$

Vogliamo sempre usare la tecnica di discesa del gradiente, ci serve quindi considerare la funzione di loss, usando questa volta la sigmoide, ottenendo quella che viene chiamata **Binary Cross-Entropy**. Avremo:
$$
l= -\frac{1}{m} \sum_{i=1}^{m} y_{i}\log(h_{i}(x))+(1-y_{i})\log(1-h_{i}(x))
$$
<span style="color:rgb(0, 176, 240)">Il prof non spiega come funziona, ma ritengo sia un minimo utile saperlo per capire perché la prendiamo in considerazione:</span>
- m=<span style="color:rgb(0, 176, 240)">cardinalità del set</span>
- $y_{i}$= <span style="color:rgb(0, 176, 240)">valore reale i-esimo</span>
- $h_{i}(x)$= <span style="color:rgb(0, 176, 240)">valore predetto i-esimo</span>
- $y_{i}\log(h_{i}(x))$ <span style="color:rgb(0, 176, 240)">penalizza il modello quando prevede una bassa probabilità per la classe corretta: se ad esempio</span> $y_{i} \to 1$ <span style="color:rgb(0, 176, 240)">(classe "corretta") e</span> $h_{i}(x)\to 0$,<span style="color:rgb(0, 176, 240)"> questo valore sarà grande e aumenterà il loss</span>
- $(1-y_{i})\log(1-h_{i}(x))$ <span style="color:rgb(0, 176, 240)">penalizza il modello quando prevede una probabilità alta per la classe errata: se </span>$(1-y_{i}) \to 1$ <span style="color:rgb(0, 176, 240)">e</span> $(1-h_{i}(x)) \to 0$ <span style="color:rgb(0, 176, 240)">questo prodotto sarà molto grande è aumenterà la funzione di loss
In grafico:</span>
![[Pasted image 20250315172037.png]]
Esplicitando $h(x)$ scriviamo ora la funzione di errore da minimizzare:
$$
L_{S}(h)=-\frac{1}{m} \sum_{i=1}^{m} y_{i}\log(\sigma<w,x_{i}>)+(1-y_{i})\log(1-\sigma<w,x_{i}>)
$$
Scriviamone ora il gradiente:
$$
\nabla f(w)= {\partial f(w) \over \partial w_{j}}= \frac 1 {m} \sum_{i = 1}^m (\sigma<w_{j},x_{i}> - y_i)x_{i}
$$
(tutti i passaggi delle derivate parziali sono ovviamente stati omessi)
Che come si può notare è del tutto simile, eccetto per $\sigma$ a quello della regressione lineare, tant'è che anche l'algoritmo sarà uguale:

$w'^{0}=[0,\dots,0]$
for t = [1, 2, 3, ..., T]:
    $w'^{t+1}  = w'^t -\eta \nabla f(w')$

con la funzione di gradiente ovviamente diversa.