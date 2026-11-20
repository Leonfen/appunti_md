# Margine e separabilità nel machine learning
## Definizione nel margine  e separabilità lineare
Nel contesto del machine learning, quando si hanno dei dati da classificare, è possibile definire un criterio scientifico per determinare il confine tra le classi. Il concetto chiave in questo processo è il _margine_, ovvero la distanza tra il punto più vicino di un dataset (pre-set) e l'iperpiano separatore.
L'obiettivo principale è massimizzare questo margine, poiché un margine più ampio generalmente porta a una migliore capacità di generalizzazione del modello. Tuttavia, questa strategia funziona solo se il dataset è _linearmente separabile_, ovvero se esiste un iperpiano che può dividere le due classi senza errori. In questi casi, l'algoritmo SVM (Support Vector Machine) trova la separazione ottimale, massimizzando il margine.
## Variabili di slack e SVM soft margin
Nel caso in cui i dati non siano linearmente separabili, è necessario introdurre delle _variabili di slack_ $\xi_{i}$ che permettono di quantificare l'errore commesso per ogni punto del dataset. Questo porta al modello _Soft Margin SVM_, che consente alcuni errori nella classificazione per trovare un miglior compromesso tra separabilità e capacità di generalizzazione.
L'elemento chiave di questo modello è il parametro $C$, che bilancia il compromesso tra:
- Un margine più ampio, che tende a ridurre l'overfitting
- Un minor numero di errori di classificazione, che tende a migliorare le prestazioni sui dati di addestramento.
### Formulazione duale del problema
Abbiamo anche discusso la _formulazione duale_ del problema, che è cruciale per due motivi:
1. **Espressione dell'iperpiano separatore** – Nella formulazione duale, l'iperpiano separatore è espresso attraverso i coefficienti $\alpha_i$​. Solo alcuni di questi coefficienti sono non nulli, e corrispondono ai _vettori di supporto_, i punti che determinano il margine ottimale.
2. **Dipendenza dagli scalari del dataset** – La soluzione duale dipende esclusivamente dai prodotti scalari tra i punti del dataset di addestramento, il che rende possibile l'uso di tecniche come il _kernel trick_ per gestire dati non linearmente separabili.
### Limitazioni della separazione lineare
Abbiamo poi osservato che, anche quando una separazione lineare è possibile, essa potrebbe non essere la scelta migliore. Un esempio pratico è il caso di classi disposte in maniera concentrica:
- Una classe è raccolta attorno a un centro.
- L'altra classe è distribuita in una corona circolare attorno alla prima.
In questo scenario, una separazione lineare non è efficace, mentre una separazione basata su una circonferenza potrebbe essere più adatta.
#### Esempio in una dimensione
![[Pasted image 20250315210107.png]]
Consideriamo ora un esempio in un caso unidimensionale:
- Abbiamo una classe rappresentata da cerchi gialli, posizionati vicino allo zero.
- L'altra classe è composta da croci rosse, situate lontano dallo zero, sia in direzione positiva che negativa.
In uno spazio unidimensionale, un separatore lineare è rappresentato da una singola soglia che divide lo spazio in due regioni. Tuttavia, una sola soglia non permette una buona separazione delle classi in questo caso. Ad esempio:
- Se si sceglie una soglia a destra, tutti i cerchi gialli verranno classificati correttamente, ma molte croci rosse saranno classificate erroneamente.
- Se si sceglie una soglia a sinistra, il problema si presenta in modo simile.
#### Necessità di un modello non lineare
![[Pasted image 20250315210631.png]]
La soluzione più intuitiva è utilizzare _due soglie_ per separare correttamente le classi. In questo modo, possiamo classificare come "cerchi gialli" i punti all'interno dell’intervallo tra le due soglie, e come "croci rosse" quelli all'esterno.
Tuttavia, questo tipo di separazione non è possibile con un semplice classificatore lineare. È quindi necessario adottare tecniche più avanzate, come l’uso di _funzioni di kernel_ nelle SVM, per trasformare lo spazio dei dati e ottenere una separazione non lineare.
### Problema della separazione lineare
In alcuni casi, i dati non possono essere separati linearmente nello spazio originale. Un esempio tipico è il caso della circonferenza in due dimensioni: essa non può essere rappresentata da una retta, rendendo impossibile una separazione lineare diretta con un modello SVM tradizionale. Tuttavia, esiste un metodo per ottenere comunque una separazione efficace utilizzando solo strumenti lineari, trasformando opportunamente lo spazio dei dati.
Se si applica un SVM lineare a un dataset di questo tipo, l’algoritmo fornirà comunque una separazione, ma essa sarà inefficace. Intuitivamente, risulta chiaro che una retta non può rappresentare adeguatamente la struttura dei dati, portando a una separazione di scarsa qualità.
#### Idea della trasformazione dello spazio
L'approccio adottato è simile a quello della _regressione polinomiale_: si parte da uno spazio di dimensione inferiore e si trasforma in uno spazio di dimensione maggiore, introducendo nuovi termini non lineari. Questo permette di rendere separabili linearmente dati che, nello spazio originale, non lo erano.
Consideriamo un dataset unidimensionale costituito da punti $x$. Possiamo trasformarlo in uno spazio bidimensionale introducendo una nuova coordinata calcolata come il quadrato dei valori originali: $$(x, x^2)$$Per esempio:
- Se $x = 0$, la trasformazione porta il punto a ($0, 0$)
- Se $x = 1$, otteniamo ($1, 1$)
- Se $x = 7$, otteniamo ($7, 49$)
- Se $x = -1$, otteniamo ($-1, 1$)
Questa trasformazione ha l'effetto di disporre i punti lungo una parabola nello spazio bidimensionale.
#### Separazione nello spazio trasformato
![[Pasted image 20250315211341.png]]
Dopo aver trasformato i dati in uno spazio di dimensione superiore, è possibile applicare un classificatore lineare. In questo caso, la separazione tra le classi può essere ottenuta con una retta, ad esempio $y = 4$.
Questa retta separa chiaramente i punti corrispondenti alla classe delle "x rosse" da quelli della classe dei "cerchi gialli". L’operazione chiave è quindi stata la trasformazione del problema in uno spazio in cui la separazione è lineare.
#### Ritorno allo spazio originale
Dopo aver separato linearmente le classi nello spazio bidimensionale, possiamo riportare la separazione nello spazio originale. La retta separatrice $y = 4$ diventa una condizione sulla trasformazione effettuata: $$x^2 = 4$$Da qui si ottengono le soglie di separazione: $$-2 \leq x \leq 2$$Ciò significa che i punti tra $-2$ e $2$ appartengono a una classe, mentre quelli esterni ($x < -2$  e $x>2$) appartengono all'altra.
Questa operazione dimostra come sia possibile ottenere una separazione _non lineare_ in uno spazio inizialmente unidimensionale, utilizzando però strumenti lineari in uno spazio trasformato.
### Impatto della trasformazione lineare e la maledizione della dimensionalità
#### Effetti della trasformazione nello spazio originale
Dopo aver trasformato i dati in uno spazio di dimensione superiore per ottenere una separazione lineare, è fondamentale analizzare come questa trasformazione si ripercuote nello spazio di partenza. In altre parole, dobbiamo capire come la separazione ottenuta nello spazio trasformato si traduca nel nostro spazio originale.
Lo schema generale di questo processo è il seguente:
1. **Spazio originale $X$** - I dati iniziali appartengono a uno spazio di bassa dimensionalità, in cui la separazione lineare non è possibile
2. **Trasformazione** $T$ - Applichiamo u na funzione $T$ che proietta i dati in uno spazio di dimensione superiore
3. **Separazione lineare nello spazio trasformato** - In questo nuovo spazio, troviamo un iperpiano separatore efficace
4. **Riproiezione nello spazio originale** - La separazione ottenuta nello spazio trasformato viene reinterpretata nello spazio di partenza, spesso risultando in una separazione non lineare.
Questo approccio ci permette di ottenere separazioni più efficaci senza la necessità di utilizzare direttamente modelli non lineari nel nostro spazio originale.
#### Scelta della dimensionalità dello spazio trasformato
Un aspetto cruciale di questa tecnica è la scelta della dimensione dello spazio di destinazione. Infatti, la trasformazione $T$ determina la dimensionalità dello spazio risultante e questa scelta può influenzare significativamente le prestazioni del modello.
In particolare, l'aumento della dimensionalità introduce una serie di problemi noti nella letteratura del machine learning, tra cui la _maledizione della dimensionalità_.
#### La maledizione della dimesionalità
![[Pasted image 20250315211721.png]]
La maledizione della dimensionalità si riferisce ai problemi che emergono quando si lavora con spazi ad alta dimensione. Questi problemi si manifestano in diversi modi:
1. **Aumento del Costo Computazionale**
    - La complessità computazionale degli algoritmi di machine learning è spesso direttamente proporzionale alla dimensionalità dello spazio dei dati.
    - Se trasformiamo i dati in uno spazio di dimensione molto alta e poi applichiamo un algoritmo come l'SVM, il numero di calcoli necessari potrebbe diventare proibitivo.
    - Il tempo di convergenza degli algoritmi aumenta, rallentando l’intero processo di apprendimento.
2. **Sparseness dei Dati**
    - Quando si campionano dati in spazi a dimensioni sempre più alte, i punti tendono a disperdersi, diventando sempre più lontani tra loro.
    - Se prendiamo un numero fisso di punti (ad esempio 100) e li campioniamo in spazi di dimensioni crescenti, noteremo che la distanza media tra i punti aumenta.
    - Questo fenomeno rende difficile trovare strutture coerenti nei dati, poiché tutti i punti risultano equidistanti, riducendo l'efficacia delle metriche di similarità basate sulla distanza.
#### Bilanciare i benefici e rischi della trasformazione
L'obiettivo è ottenere i vantaggi di lavorare in spazi ad alta dimensione senza incorrere nei problemi legati alla maledizione della dimensionalità. Per fare ciò, bisogna adottare strategie che evitino di applicare trasformazioni rigide, come quelle usate nella regressione polinomiale, in cui i dati venivano trasformati esplicitamente prima di essere elaborati dagli algoritmi.
Invece di trasformare direttamente i dati in uno spazio di alta dimensione, si possono usare metodi più efficienti, come il _kernel trick_, che consente di operare implicitamente in spazi ad alta dimensionalità senza dover esplicitamente trasformare i dati, riducendo così il costo computazionale.
#### Distanze ed omogeneità dei dati
Uno degli effetti più problematici dell’aumento della dimensionalità è il comportamento delle distanze tra i punti. Se calcoliamo la distanza media tra tutti i punti campionati in uno spazio di dimensione crescente, noteremo due fenomeni principali:
1. **Le distanze medie aumentano** – Man mano che la dimensione dello spazio cresce, i punti tendono a essere sempre più lontani tra loro.
2. **Le distanze tra i punti diventano uniformi** – La differenza tra la distanza minima e la distanza massima tra i punti tende a zero, ovvero tutte le distanze tra coppie di punti diventano simili.
Questo secondo fenomeno è particolarmente problematico perché, in uno spazio in cui tutte le distanze sono quasi uguali, il concetto di distanza perde il suo potere discriminante. Di conseguenza, molte tecniche di machine learning, che si basano fortemente sulle distanze (come il calcolo del margine nei modelli SVM), diventano meno efficaci.
#### Implicazioni per le tecniche di separazione lineare
La separazione lineare stessa dipende dal concetto di distanza:
- Il margine massimizzato in una SVM si basa sulla distanza tra i vettori di supporto e l’iperpiano separatore.
- Il prodotto scalare tra vettori è direttamente legato alla distanza tra i punti.
Se le distanze diventano poco significative in spazi ad alta dimensionalità, anche la separazione lineare ottenuta in questi spazi rischia di perdere di efficacia. Questo è uno dei motivi principali per cui **trasformare direttamente i dati in uno spazio di dimensione superiore non è sempre una buona idea**.
#### Crescita esponenziale della dimensionalità
Negli esempi discussi finora, abbiamo visto trasformazioni relativamente semplici, come il passaggio da uno spazio unidimensionale a uno bidimensionale. Tuttavia, nella pratica, le trasformazioni utilizzate nei modelli di machine learning spesso portano a spazi di dimensioni molto più elevate.
In molti casi, la dimensione dello spazio trasformato cresce **esponenzialmente** rispetto alla dimensione originale: $$d' \approx 2^d$$Dove $d$ è la dimensione dello spazio originale e $d'$ la dimensione dello spazio trasformato.
In alcuni casi estremi, si possono ottenere spazi di **dimensione infinita**, il che rende impossibile rappresentarli esplicitamente. Questo rende impraticabile una trasformazione diretta dei dati in questi spazi.
#### Kernel trick: lavorare implicitamente in spazi ad alta dimensione
Per sfruttare i benefici della trasformazione senza incorrere nei problemi computazionali e di distanza visti sopra, si utilizza una tecnica chiamata **Kernel Trick**.
##### Cos'è una funzione kernel
Una funzione _Kernel_ è una funzione che prende in ingresso due punti dallo spazio originale e restituisce un numero reale, simulando il prodotto scalare tra i loro corrispettivi nello spazio trasformato: $$K(x, x') = \langle\Phi(x), \Phi(x')\rangle$$Dove $\Phi(x)$ è la trasformazione implicita che porta $x$ nello spazio di dimensione maggiore. 
In altre parole, il Kernel ci permette di **calcolare i prodotti scalari nello spazio trasformato senza dover esplicitamente trasformare i dati**.
Ad esempio, invece di trasformare i punti da uno spazio unidimensionale a uno spazio bidimensionale e poi calcolarne i prodotti scalari, possiamo usare una funzione Kernel che ci dà direttamente il risultato equivalente.
#### Importanza delle funzioni kernel nelle SVM
Il Kernel Trick è particolarmente utile nella formulazione duale delle Support Vector Machines (_Soft Margin SVM_), dove il problema viene riscritto in termini di prodotti scalari tra i dati.
Utilizzando un Kernel appropriato, possiamo quindi applicare una separazione lineare in spazi di alta dimensionalità **senza mai esplicitamente eseguire la trasformazione**. Questo ci permette di ottenere separazioni non lineari senza il costo computazionale proibitivo della trasformazione esplicita.
##### Importanza dei prodotti scalari nella formulazione duale
Una delle proprietà fondamentali della formulazione duale delle Support Vector Machines (_SVM_) è che essa si basa esclusivamente sul calcolo di _prodotti scalari_ tra i dati. Questo è un aspetto cruciale perché permette di sfruttare il _Kernel Trick_, ovvero l’uso di una funzione Kernel che calcola i prodotti scalari nello spazio trasformato senza la necessità di esplicitare la trasformazione dei dati.
In pratica, invece di applicare una trasformazione $\Phi(x)$ per portare i dati in uno spazio ad alta dimensione e poi calcolare i prodotti scalari tra i punti trasformati, utilizziamo direttamente una funzione Kernel $K(x, x')$ che ci fornisce il valore equivalente.
##### Kernel trick: lavorare implicitamente in spazi di alta dimensionalità
La formulazione duale dell’SVM con i Kernel assume la stessa struttura vista in precedenza, con la differenza che i prodotti scalari $\langle x_{i}, x_{j} \rangle$ vengono sostituiti da funzioni Kernel $K(x_{i}, x_{j})$. 
Questa tecnica ci permette di:
- **Lavorare concettualmente in uno spazio di dimensione maggiore**, in cui la separazione lineare è possibile.
- **Evitare di esplicitare la trasformazione dei dati**, mantenendo i calcoli nel loro spazio originale.
Un aspetto notevole è che, nella formulazione matematica del problema, non compare mai la trasformazione $\Phi(x)$ in modo esplicito. Tutti i calcoli avvengono direttamente nello spazio originale, semplificando notevolmente l’elaborazione.
#### Esempi di funzioni Kernel
![[Pasted image 20250315213209.png]]
##### Kernel lineare
Il _kernel lineare_ è il caso più semplice e corrisponde a non applicare alcuna trasformazione ai dati. Formalmente: $$K(x, x') = \langle x, x' \rangle$$Usando un kernel lineare, l’SVM opera direttamente nello spazio di partenza senza trasformazioni, risultando equivalente a una separazione lineare classica.
Nel codice Python con _Scikit-learn_, specificare `kernel='linear'` significa esattamente questo: stiamo utilizzando la formulazione standard dell’SVM senza introdurre trasformazioni.
##### Kernel polinomiale
Il _kernel polinomiale_ permette di eseguire una trasformazione implicita in uno spazio più grande, introducendo termini non lineari. La formula generale è: $$K(x, x') = (\gamma \langle x, x' \rangle + r)^n$$Dove:
- $n$ è il grado di polinomio
- $\gamma$ è un parametro di scaling
- $r$ è un termine di traslazione
Se $n = 2$, il kernel introduce una trasformazione tale che nello spazio risultante compaiano anche i termini $x^2, y^2$ e il termine misto $xy$
Se il nostro spazio originale ha una sola variabile $x$, la trasformazione produrrà le nuove variabili: $$\{x, x^2, x^3, \dots, x^n\}$$Se lo spazio originale ha due variabili $x, y$, la trasformaazione includerà tutti i monomi fino al grado $n$, come: $$\{x, y, x^2, y^2, xy, x^3, y^3, x^2y, xy^2, \dots \}$$Questo mostra che la crescita della dimensionalità può essere esponenziale, aumentando rapidamente il numero di variabili nel nuovo spazio.
###### Importanza del kernel trick
Il kernel polinomiale, così come altri kernel più avanzati (come il kernel Gaussiano o RBF), permette di ottenere separazioni non lineari senza dover esplicitamente trasformare i dati nello spazio ad alta dimensione. Questo è fondamentale per evitare i problemi della _maledizione della dimensionalità_ e per mantenere gestibile il costo computazionale dell’algoritmo.
Grazie al _Kernel Trick_, possiamo sfruttare il potere dei modelli non lineari lavorando comunque con operazioni efficienti nel loro spazio originale.
###### Esplosione della dimensione nello spazio trasformato
Man mano che aumenta il numero di variabili nello spazio originale, il numero di combinazioni possibili tra di esse cresce rapidamente. Questo è particolarmente evidente nei _kernel polinomiali_, dove lo spazio risultante include tutti i monomi fino a un certo grado $N$
Se lo spazio originale ha molte variabili, il numero di termini misti (combinazioni di variabili) aumenta esponenzialmente, portando a uno spazio trasformato di **dimensione esponenziale rispetto a quello di partenza**. Questo fenomeno rappresenta una delle principali difficoltà nell’applicazione diretta delle trasformazioni esplicite.
##### Kernel Gaussiano: uno spazio di dimensione infinita
Un altro tipo di kernel molto utilizzato è il _kernel gaussiano_ (o _Radial Basis Function_, RBF), che utilizza una funzione esponenziale per calcolare la similarità tra i punti: $$K(x, x') = \exp(-\gamma||x-x'||^2)^n$$Dove $\gamma$ è un parametro che controlla il raggio d'azione della funzione.
A differenza del kernel polinomiale, che proietta i dati in uno spazio di dimensione finita (anche se molto grande), il kernel gaussiano proietta i dati in **uno spazio di dimensione infinita**.
###### Perchè lo spazio nel kernel gaussiano è infinito
L’intuizione alla base di questa affermazione proviene dallo sviluppo in _serie di Taylor_ della funzione esponenziale.
La funzione esponenziale può essere rappresentata come una serie infinita di potenze: $$e^x = \sum_{n = 0}^\infty \frac {x^n}{n!}$$Ciò implica che un kernel basato su un’esponenziale include **tutti** i monomi possibili delle variabili di partenza, senza un limite sul grado $N$
Questa proprietà rende il kernel gaussiano estremamente potente:
- È in grado di modellare separazioni altamente complesse.
- Non richiede di scegliere un grado massimo di trasformazione, come avviene nei kernel polinomiali.
- Consente di lavorare con strutture di dati altamente non lineari.
### Approssimazione numerica e kernel gaussiano
#### Evitare la trasformazione esplicita
Abbiamo detto che, nel Kernel Trick, **non effettuiamo mai esplicitamente la trasformazione** nello spazio ad alta dimensione. Nonostante il kernel gaussiano implichi una proiezione in uno spazio infinito, in pratica **non calcoliamo mai i vettori trasformati**.
Infatti, se volessimo rappresentare questa trasformazione, otterremmo un vettore infinito della forma: $$\Phi(x) = (1, x, x^2, x^3, \dots)$$che include **tutte** le potenze di $x$. Tuttavia, non è possibile memorizzare o manipolare direttamente vettore infiniti.
Invece di calcolare la trasformazione esplicita $\Phi(x)$, calcoliamo direttamente il valore del _kernel_ $K(x, x')$ che rappresenta il prodotto scalare tra i vettori trasformati, senza doverli costruire esplicitamente.
#### Approssimazione nei calcoli numerici
Anche se il calcolo del kernel gaussiano è teoricamente basato su operazioni infinite, nella pratica si utilizzano **approssimazioni numeriche**.
Per esempio, la funzione esponenziale può essere espressa mediante la sua **serie di Taylor**: $$e^x = \sum_{n = 0}^\infty \frac{x^n}{n!}$$Questa espansione è una somma infinita di termini, il che significa che, in teoria, dovremmo eseguire un calcolo infinito per ottenere un valore esatto.
Poiché questo è impraticabile, i calcolatori utilizzano metodi di **analisi numerica** per calcolare funzioni come l’esponenziale in modo **approssimato ma efficiente**. L’obiettivo è trovare un equilibrio tra **precisione e velocità di calcolo**, evitando un costo computazionale eccessivo.
In generale, tutte le operazioni che coinvolgono grandezze infinite o numeri irrazionali devono essere **troncate** o **approssimate** in qualche modo. Questo principio si applica anche al calcolo dei kernel.
##### Kernel gaussiano ed esempi pratici
Nel caso del _kernel gaussiano_, il calcolo avviene direttamente sui dati originali, senza esplicitarne la trasformazione nello spazio infinito. Questo permette di ottenere separazioni non lineari senza il costo computazionale proibitivo della trasformazione esplicita.
Ad esempio, in _Scikit-learn_, quando eseguiamo un **SVM con kernel lineare**, scriviamo:
```python
svm.SVC(kernel='linear', C=1)
```
Ciò indica che stiamo lavorando nello spazio originale senza alcuna trasformazione
Se invece utilizziamo un **kernel polinomiale o gaussiano**, possiamo così specificarlo:
```python
svm.SVC(kernel='poly', degree=2, C=1)  # Kernel polinomiale di grado 2
svm.SVC(kernel='rbf', gamma=0.5, C=1)  # Kernel gaussiano
```
Nel caso del kernel gaussiano (`rbf`), il modello sta implicitamente lavorando in uno spazio di dimensione infinita **senza che noi dobbiamo effettivamente costruirlo**.
#### Decision Function: determinare la classe in un punto
Un concetto chiave nei modelli SVM è la _Decision Function_, che assegna un valore numerico a ogni punto del dataset per determinare da quale lato dell’iperpiano separatore si trova.
Matematicamente, questa funzione è definita come: $$f(x) = w \cdot x + b$$Dove $w$ è il vettore dei pesi, $x$ il punto da classificare e $b$ il termine di bias.
Il valore ottenuto da questa espressione indica la posizione del punto rispetto l'iperpiano.
- Se $f(x) > 0$, il punto appartiene a una classe
- Se $f(x) < 0$ il punto appartiene all'altra classe
- Se $f(x) = 0$, il punto si trova esattamente sull'iperpiano.
Questa funzione è chiamata _decision function_ perché il modello prende la decisione basandosi sul suo segno.
##### Distanza dall'iperpiano
La decision function è strettamente legata alla distanza dei punti dall’iperpiano. La distanza di un punto $x$ dall'iperpiano separatore è data da: $$d(x) = \frac{|w \cdot x + b|}{||w||}$$Questa quantità ci permette di misurare quanto un punto sia vicino o lontano dal margine della SVM. 
Il segno di $f(x)$ indica la classe di appartenenza, mentre il valore assoluto di $d(x)$ fornisce la distanza effettiva dall'iperpiano.
##### Identificazione dei vettori di supporto
I _vettori di supporto_ sono quei punti del dataset che definiscono il margine ottimale della separazione. In una SVM, possiamo estrarre informazioni su di essi attraverso diverse funzioni:
- **`support_vectors_`** → restituisce le coordinate dei vettori di supporto.
- **`support_`** → restituisce gli indici dei vettori di supporto all’interno del dataset originale.
- **`n_support_`** → indica quanti vettori di supporto ci sono per ciascuna classe.
Ad esempio, se una SVM ha identificato 6 vettori di supporto per ciascuna classe, allora il modello utilizza solo questi punti per determinare il margine ottimale, ignorando gli altri punti del dataset.
##### Coefficienti duali e formulazione duale
Nella _formulazione duale_ della SVM, il problema viene risolto attraverso i **coefficienti duali**, detti anche **alfa** (α\alphaα).
La funzione `dual_coef_` permette di ottenere questi coefficienti, che determinano il contributo di ciascun vettore di supporto alla definizione dell’iperpiano separatore.
###### Proprietà dei coefficienti duali
Ogni punto del dataset ha un coefficiente $\alpha$, ma solo quelli relativi ai vettori di supporto sono **non nulli**.
- La maggior parte degli α è zero, perché solo i punti più vicini al margine influenzano la soluzione.
- I valori di $\alpha$ indicano l’importanza di ciascun vettore di supporto nella definizione della separazione.
###### Dalla funzione kernel alla trasformazione esplicita
Abbiamo visto come il _Kernel Trick_ ci permetta di lavorare implicitamente in spazi di dimensione superiore, evitando di esplicitare la trasformazione dei dati. Tuttavia, per comprendere meglio il meccanismo sottostante, proviamo a esplicitare manualmente la trasformazione nel caso del _kernel polinomiale di grado 2_.
Se utilizziamo un _kernel quadratico_, l'espressione generale è: $$K(x, x') = (\langle x, x' \rangle + r)^2$$Dove:
- $x$ e $x'$ sono i vettori dei dati originali
- $r$ è un parametro del kernel
#### Rappresentazione dello spazio originale e della trasformazione
Consideriamo ora un dataset bidimensionale, in cui un punto $x$ è rappresentato come: $$x = (x_{1}, x_{2})$$Analogamente, un altro punto $x'$ sarà: $$x' = (x_{1}', x_{2}')$$Il prodotto scalare tra i due punti è: $$\langle x, x' \rangle = x_{1}x_{1}'+x_{2}x_{2}'$$
Se applichiamo la trasformazione del kernel quadratico, otteniamo: $$(x_{1}x_{1}' + x_{2}x_{2}'+r)^2$$Espandendo il quadrato, si ottiene: $$x_{1}^2x_{1}'^2 + x_{2}^2x_{2}'^2 + 2x_{1}x'_{1}x_{2}x'_{2} + 2r(x_{1}x_{1}'+x_{2}x_{2}') + r^2$$
#### Esplicitazione della trasformazione dei dati
Questa espansione suggerisce che i dati originali ($x_{1}, x_{2}$) vengono trasformati in uno spazio tridimensionale con le seguenti componenti: $$\Phi(x) = (x_{1}^2, x_{2}^2, \sqrt{ 2 }x_{1}x_{2})$$Dove:
- La prima componente è il quadrato della prima coordinata.
- La seconda componente è il quadrato della seconda coordinata.
- La terza componente è il prodotto delle due coordinate, moltiplicato per $\sqrt{ 2 }$ per normalizzare il termine.
In questo modo, lo spazio originale bidimensionale viene trasformato in **uno spazio tridimensionale**, dove la separazione lineare è possibile.
#### Verifica del prodotto scalare nello spazio trasformato
Ora, calcoliamo il prodotto scalare tra i punti trasformati: $$\Phi(x) \cdot \Phi(x') = x_{1}^2x_{1}'^2+x_{2}^2x_{2}'^2 + 2x_{1}x_{1}'x_{2}x_{2}'$$Osserviamo che questo risultato corrisponde esattamente all’espansione del kernel quadratico. Ciò significa che **il kernel polinomiale di grado 2 calcola il prodotto scalare in questo spazio tridimensionale senza dover esplicitare la trasformazione**.
#### Costruzione dello spazio tridimensionale
Per comprendere il funzionamento del _kernel polinomiale di grado 2_, proviamo a esplicitare la trasformazione e a costruire lo spazio tridimensionale risultante.
Dopo l’applicazione della trasformazione, otteniamo un nuovo spazio con tre componenti per ciascun punto:
- $x_{3, D} \rightarrow$ la prima componente elevata al quadrato: $x_{1}^2$
- $y_{3, D} \rightarrow$ il doppio prodotto delle due componente con un fattore di normalizzazione: $\sqrt{ 2 }x_{1}x_{2}$
- $z_{3,D} \rightarrow$ la seconda componente elevata al quadrato: $x_{2}^2$
Questa è al funzione di trasformazione $\Phi(x)$ che mappa ogni punto ($x_{1}, x_{2}$) bidimensionale in un punto tridimensionale ($x_{1}^2, \sqrt{ 2 }x_{1}x_{2}, x_{2}^2$)
##### Interpretazione geometrica della trasformazione
Se visualizziamo i dati in questo nuovo spazio tridimensionale, notiamo che:
- I **punti blu** si dispongono lungo la parte superiore di un cono.
- I **punti verdi** formano una fascia attorno alla base del cono.
Questo avviene perché la trasformazione quadratica distorce lo spazio originale, separando le classi lungo la terza dimensione.
##### Separazione lineare nel nuovo spazio
In questo spazio tridimensionale, possiamo applicare un _iperpiano separatore_ che divide perfettamente le due classi. Un iperpiano in tre dimensioni ha un’equazione della forma: $$w_{1}x_{1}+ w_{2}x_{2} + w_{3}x_{3} + b = 0$$Applicando questa equazione al nostro nuovo spazio tridimensionale otteniamo una separazione lineare.
Tuttavia, tornando allo spazio originale bidimensionale, questa separazione lineare si traduce in un’equazione quadratica. Infatti, sostituendo le variabili trasformate: $$w_{1}x_{1}^2 + w_{2}\sqrt{ 2 }x_{1}x_{2} + w_{2}x_{2}^2 + b = 0$$otteniamo un’equazione **conica**, ovvero l’equazione di una **circonferenza o ellisse**.
##### Connessione con le curve coniche
Nel nostro caso specifico, l’equazione risultante rappresenta una **circonferenza**, poiché i dati sono stati scelti in modo da ottenere questa particolare forma geometrica. In generale, però, a seconda dei pesi $w_{i}$, l'equazione può rappresentare altre curve coniche come ellissi o parabole.
Questo spiega perché, quando utilizziamo un _kernel polinomiale di grado 2_, la separazione nello spazio originale appare **non lineare**, mentre nel nuovo spazio trasformato è una separazione lineare.
#### Effetto del parametro $r$ nel kernel polinomiale
Nel kernel polinomiale, il parametro $r$ regola la trasformazione:
- Se $r = 0$, vengono considerati solo i monomi di **grado esattamente** $n$
- Se $r \not = 0$, vengono inclusi anche i monomi di **grado inferiore** a $n$
Nel nostro esempio, abbiamo utilizzato solo i monomi di grado 2 per mantenere la trasformazione in uno spazio tridimensionale, rendendola visualizzabile. Tuttavia, se includessimo anche i monomi di grado inferiore, la dimensione dello spazio trasformato crescerebbe ulteriormente, rendendo impossibile una rappresentazione grafica diretta.