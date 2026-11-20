# LLM e strategie di minimizzazione del rischio
Nella lezione precedente, abbiamo introdotto l'obiettivo principale della prossima fase del nostro percorso: determinare una classe di ipotesi ottimale per il problema in esame. In particolare, abbiamo accennato alla strategia empirica di minimizzazione del rischio, che sarà il fulcro dell'argomento trattato oggi.
Oltre a esplorare gli algoritmi che consentono di ridurre il rischio di misclassificazione, analizzeremo anche la classe di ipotesi ottimale che minimizza il rischio associato. Tuttavia, prima di immergerci in questi concetti, è essenziale richiamare alcune nozioni matematiche fondamentali che ci accompagneranno lungo questa trattazione. Alcuni concetti potrebbero essere nuovi per voi, mentre altri rappresentano argomenti già noti, ma che è utile rivedere per consolidarne la comprensione.
# Il concetto di Norma
Nella scorsa lezione, abbiamo introdotto la norma di un vettore. La norma è una misura della grandezza di un vettore, analogamente al valore assoluto di un numero reale. Quando lavoriamo con numeri reali, il valore assoluto di un numero ci indica quanto esso è grande indipendentemente dal segno. Allo stesso modo, la norma ci fornisce una misura della grandezza di un vettore, indipendentemente dalla sua direzione.
Una delle norme più comuni è la **norma Euclidea** (o **norma 2**), definita come: $$||\mathbb x||_2 = \sqrt{\sum_{i = 1}^nx_i^2}$$Ad esempio, per un vettore $\mathbb x = (1,1)$, la sua forma Euclidea sarà: $$||\mathbb x||_2 = \sqrt{1^2 + 1^2} = \sqrt 2$$Questo dimostra che vettori diversi possono avere la stessa norma, il che significa che la norma misura la grandezza del vettore ma non la sua direzione.
Esistono diverse famiglie di norme, ma per i nostri scopi ci concentreremo sulla norma Euclidea, poiché essa ci permette di misurare la distanza di un punto dall'origine.
### Il prodotto scalare
Un altro concetto fondamentale è quello di **prodotto scalare** tra due vettori. Questa operazione è definita come segue: $$\mathbb {x \cdot y} = \sum_{i = 1}^n x_iy_i$$Un'altra rappresentazione del prodotto scalare coinvolge l'angolo tra i due vettori: $$\mathbb {x \cdot y} = ||\mathbb x|||\mathbb y|| \cos \theta$$Dove $\theta$ è l'angolo tra i due vettori. Questa formula evidenzia che il prodotto scalare può essere visto anche come una misura della proiezione di un vettore sull'altro.
Esistono diverse notazioni per il prodotto scalare. Una delle più comuni in matematica è l’uso del punto $(\mathbb{x \cdot y})$, mentre in altri contesti, come l'algebra lineare, si usa la notazione matriciale $\mathbb x^T \mathbb y$ , che risulta particolarmente utile nelle operazioni matriciali.
#### Prodotto tra matrici
Passiamo ora al concetto di prodotto tra matrici. Se abbiamo due matrici $A$ e $B$, il loro prodotto è possibile solo se il numero di colonne di $A$ coincide con il numero di righe di $B$. La formula generale per il prodotto matriciale è: $$(A \cdot B)_{ij} = \sum_k A_{ik}B_{kj}$$L'operazione consiste nel moltiplicare ogni riga della prima matrice per ogni colonna della seconda matrice e sommare i prodotti corrispondenti.
Ad esempio, consideriamo due matrici $A$ e $B$: $$A = \begin{bmatrix}1 & 2 \\ 3 & 4\end{bmatrix} \quad B = \begin{bmatrix}0 & 1 \\ 2 & 3\end{bmatrix}$$Il loro prodotto sarà: $$A \cdot B = \begin{bmatrix} (1 \cdot 0 + 2 \cdot 2) & (1 \cdot 1 + 2 \cdot 3) \\ (3 \cdot 0 + 4 \cdot 2) & (3 \cdot 1 + 4 \cdot 3) \end{bmatrix} = \begin{bmatrix}4 & 7 \\ 8 & 15\end{bmatrix}$$Una proprietà importante del prodotto tra matrici è che, in generale, **non è commutativo**, cioè: $$A \cdot B \not = B \cdot A$$Questa proprietà è fondamentale e spesso viene sottovalutata. Se si provasse a calcolare $B \cdot A$ , si otterrebbe un risultato diverso da quello appena trovato. Questo comportamento è molto diverso dal prodotto tra numeri reali, dove la commutatività è sempre garantita.
### Proprietà delle matrici: inversa, trasposta e simmetria
Nelle lezioni precedenti abbiamo discusso il concetto di prodotto scalare e prodotto tra matrici. Oggi ci concentreremo su alcune proprietà fondamentali delle matrici, tra cui l'inversa, la trasposta e la loro relazione con la simmetria.
#### Matrice identità e l'elemento neutro del prodotto
Una delle proprietà chiave delle matrici è l'esistenza di una matrice particolare, detta **matrice identità**, indicata con $I$. Questa matrice ha la proprietà che, moltiplicata per qualsiasi altra matrice compatibile, lascia invariata quest'ultima. $$A \cdot I = I \cdot A = A$$La matrice identità può essere vista come l'analogo del numero 1 per il prodotto tra numeri reali. È una matrice quadrata con elementi pari a 1 sulla diagonale principale e 0 altrove: $$I = \begin{bmatrix}1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1\end{bmatrix}$$Questa proprietà è essenziale nelle operazioni algebriche con matrici e gioca un ruolo centrale nella definizione della matrice inversa.
#### Inversa di una matrice
Per un numero reale diverso da zero, esiste sempre un suo inverso $x^{-1}$ tale che: $$x \cdot x^{-1} = 1$$Analogamente, una matrice $A$ ammette un'inversa, indicata $A^{-1}$, se esiste una matrice tale che: $$A \cdot A^{-1} = A^{-1} \cdot A = I$$Tuttavia, a differenza dei numeri reali, **non tutte le matrici ammettono un'inversa**. Infatti, alcune matrici non nulle non possiedono un inverso. Una condizione necessaria affinché una matrice quadrata $A$ sia invertibile è che il suo **determinante sia diverso da zero**: $$\det(A) \not = 0$$Se questa condizione non è soddisfatta, la matrice è detta **singolare** e non ammette inversa.
Esempio di matrice non invertibile: $$B = \begin{bmatrix}1 & 2 \\ 2 & 4\end{bmatrix}$$Il determinante di questa matrice è: $$\det(B) = (1 \cdot 4) - (2 \cdot 2) = 4 - 4 = 0$$Poiché il determinante è zero, $B$ non ha un'inversa.
#### Matrice trasposta
Un concetto più semplice rispetto all’inversa è quello della **matrice trasposta**, indicata con $A^T$. La trasposizione di una matrice consiste nello scambiare le righe con le colonne. 
Se partiamo dalla matrice $$A = \begin{bmatrix}1 & 2 & 3 \\ 4 & 5 & 6\end{bmatrix}$$La sua trasposta sarà: $$A^T = \begin{bmatrix}1 & 4 \\ 2 & 5 \\ 3 & 6\end{bmatrix}$$La trasposizione di una matrice **non cambia i valori al suo interno**, ma ne altera la disposizione.
Per le **matrici quadrate**, la trasposta conserva le dimensioni originali, mentre per le matrici rettangolari lo scambio di righe e colonne modifica la forma della matrice.
Una proprietà interessante è che **una matrice è detta simmetrica se coincide con la sua trasposta**: $$A^T = A$$Ad esempio, la seguente matrice è simmetrica: $$S = \begin{bmatrix}1 & 2 & 3 \\ 2 & 5 & 6 \\ 3 & 6 & 9\end{bmatrix}$$Poiché trasponendola si ottiene la stessa matrice, possiamo affermare che è simmetrica. Da notare che **solo le matrici quadrate possono essere simmetriche**, poiché la trasposizione di una matrice rettangolare cambia le sue dimensioni.
#### Prodotto tra una matrice e la sua trasposta
Una proprietà fondamentale delle matrici è che **una matrice può sempre essere moltiplicata per la sua trasposta**. Questo è vero per qualsiasi matrice di dimensioni $m \times n$, poiché il numero di colonne della matrice originale coincide sempre con il numero di righe della sua trasposta: $$A \in \mathbb R ^ {m \times n} \quad A^T \in \mathbb R^{n \times m}$$Quindi il prodotto: $$A^T A$$è sempre definito ed è una **matrice quadrata di dimesnioni** $n \times n$. Questo risultato è particolarmente utile nelle applicazioni di machine learning, specialmente nella costruzione di matrici di covarianza e nel calcolo delle derivate nei modelli di regressione lineare.
#### Minimizzazione del rischio empirico e metodo del gradiente
Nella lezione precedente abbiamo introdotto il concetto di minimizzazione del rischio empirico, senza tuttavia entrare nei dettagli formali del problema. Oggi ci focalizzeremo su come formalizzare matematicamente questa idea, trasformandola in una funzione da minimizzare. Per farlo, è essenziale introdurre il concetto di **gradiente**, uno strumento fondamentale per affrontare problemi di ottimizzazione in più dimensioni.
## Introduzione alla minimizzazione del rischio
![[Pasted image 20250308110425.png]]
L’obiettivo della nostra analisi è minimizzare il **rischio empirico**, il quale può essere espresso come una funzione matematica dipendente da vari parametri. Per minimizzare questa funzione, dobbiamo calcolare le sue derivate e identificare i punti in cui essa assume i valori minimi.
Tuttavia, quando il problema è definito in più dimensioni, è necessario un metodo più generale che permetta di descrivere il comportamento della funzione rispetto a tutte le sue variabili indipendenti. Il concetto chiave per questo scopo è il **gradiente**, che ci permette di determinare la direzione di massima variazione di una funzione in uno spazio multidimensionale.
### Il gradiente di una funzione
Il **gradiente** di una funzione scalare $f(x_1, x_2, \dots, x_n)$ è un vettore che contiene le derivate parziali della funzione rispetto a ciascuna delle sue variabili indipendenti. Formalmente, il gradiente è definito come: $$\nabla f = \left( \frac{\partial f}{\partial x_1}, \frac{\partial f}{\partial x_2}, \ldots, \frac{\partial f}{\partial x_n} \right)$$Ogni componente del gradiente rappresenta la derivata parziale di $f$ rispetto a una delle variabili, mentre le altre variabili vengono trattate come costanti durante il calcolo
#### Esempio di calcolo del gradiente
Consideriamo una funzione a due variabili: $$f(x_1, x_2) = x_1^2 + x_1x_2$$Per trovare il gradiente, calcoliamo le derivate parziali rispetto a $x_1$ e $x_2$: 
1. **Derivata parziale rispetto a** $x_1$: $$\frac {\partial f}{\partial x_1} = 2x_1 + x_2$$
2. **Derivata parziale rispetto a** $x_2$: $$\frac{\partial f}{\partial x_2} = x_1$$
Quindi, il gradiente della funzione è: $$\nabla f = (2x_1 + x_2, x_1)$$
##### Significato del gradiente
Il gradiente fornisce informazioni importanti sulla variazione della funzione:
- **Direzione di massima crescita**: Il gradiente punta nella direzione in cui la funzione cresce più rapidamente.
- **Minimi e massimi locali**: Nei punti in cui il gradiente si annulla ($\nabla f = 0$) possiamo trovare minimi o massimi locali
- **Ottimizzazione**: Per trovare il minimo di una funzione, possiamo muoverci nella direzione opposta al gradiente, poiché indica dove la funzione aumenta di più.
#### Metodo del gradiente per l'ottimizzazione
![[Pasted image 20250308110913.png]]
Poiché il calcolo analitico del minimo può essere impraticabile per funzioni complesse, utilizziamo il **metodo del gradiente** per trovare il minimo in modo iterativo.
L’idea è la seguente: 
1. **Si parte da un punto iniziale** $x^{(0)}$
2. **Si aggiorna la posizione** muovendosi nella direzione opposta al gradiente: $$x^{t + 1} = x^t - \eta \nabla f (x^t)$$
3. **Si ripete il processo** fino a quando il gradiente è sufficientemente piccolo (cioè siamo vicini a un minimo).
![[Pasted image 20250308111103.png]]
##### Visualizzazione del metodo del gradiente
![[Pasted image 20250308111327.png]]
Immaginiamo una funzione tridimensionale, con la variabile $z$ che rappresenta i valori della funzione in uno spazio bidimensionale ($x_1, x_2$). Il metodo del gradiente ci permette di "scendere" lungo la superficie della funzione, passando attraverso minimi locali fino a raggiungere il punto più basso possibile.
Nella pratica, possiamo rappresentare questa discesa con curve di livello o con grafici tridimensionali che mostrano il percorso seguito dal gradiente fino al minimo.
#### Curve di livello e metodo del gradiente
Nel contesto dell'ottimizzazione e dello studio delle funzioni a più variabili, le **curve di livello** sono uno strumento essenziale per visualizzare il comportamento di una funzione e comprendere la direzione della sua variazione.
#### Definizione di curve di livello
Le **curve di livello** di una funzione sono le linee lungo le quali la funzione assume un valore costante. Se consideriamo una funzione $f(x, y)$ a due variabili, una curva di livello è definita dall'equazione: $$f(x, y) = c$$Dove $c$ è una costante.
##### Esempio pratico
Consideriamo un **paraboloide**, una superficie tridimensionale descritta dalla funzione: $$f(x, y) = x^2 + y^2$$Le curve di livello di questa funzione sono date da:  $$x^2 + y^2 = c$$che rappresentano circonferenze concentriche attorno all'origine. Questo significa che, osservando la funzione dall'alto, vedremmo delle curve concentriche che corrispondono a sezioni della superficie tagliata da piani orizzontali.
L'idea è simile a quella delle mappe topografiche: ogni linea rappresenta un'altitudine costante e indica una sezione orizzontale della superficie della funzione.
#### Curve di livello in funzioni a una variabile
Nelle funzioni di una sola variabile non esiste il concetto di curve di livello, perché il grafico della funzione è semplicemente una curva in due dimensioni. Invece, quando si considera una funzione di due variabili, possiamo visualizzare come i punti con lo stesso valore della funzione si distribuiscono nel piano $xy$. 
Possiamo immaginare di tagliare la superficie della funzione con piani paralleli al piano $xy$: le intersezioni risultanti formano le curve di livello.
Se la funzione è più complessa, le curve di livello possono assumare forme diverse, come ellissi o forme irregolari, anziché semplici circonferenze
##### Relazione tra gradiente e curve di livello
![[Pasted image 20250308113513.png]]
Il gradiente di una funzione $\nabla f$ ha una proprietà fondamentale: $$\nabla f \text{ è sempre perpendicolare alle curve di livello}$$In altre parole, il gradiente punta nella direzione in cui la funzione cresce più rapidamente, mentre le curve di livello rappresentano regioni in cui la funzione rimane costante.
Questa proprietà è fondamentale nell’ottimizzazione, poiché ci permette di sapere in quale direzione muoverci per aumentare o diminuire il valore della funzione.
#### Spostarsi lungo le curve di livello
Immaginiamo di voler muoverci lungo una curva di livello. Poiché il gradiente è perpendicolare alla curva, spostarsi lungo di essa non cambia il valore della funzione.
D'altro canto, se vogliamo **raggiungere un minimo**, dobbiamo muoverci nella direzione **opposta** al gradiente. Questo principio è alla base del **metodo del gradiente discendente**.
### Metodo del gradiente discendente
Per trovare il minimo di una funzione, utilizziamo un algoritmo iterativo che segue questi passi
1. **Si parte da un punto iniziale** $x^{(0)}$
2. **Si calcola il gradiente della funzione** nel punto corrente.
3. **Si aggiorna la posizione** muovendosi nella direzione opposta al gradiente: $$x^{(t  + 1)} = x^{(t)} - \eta \nabla f (x^{(t)})$$Dove $\eta$ è il **tasso di apprendimento**, che determina la lunghezza del passo.
4. **Si ripete il processo** fino a convergere a un minimo.
#### Visualizzazione del metodo del gradiente
Possiamo immaginare il metodo del gradiente come un percorso su una mappa topografica, dove cerchiamo di raggiungere la valle più bassa.
- **Curve di livello vicine** indicano una variazione rapida della funzione (pendenza ripida).
- **Curve di livello lontane** indicano una variazione più graduale (pendenza dolce).
- **Muoversi lungo il gradiente** significa salire o scendere velocemente.
- **Muoversi lungo le curve di livello** non cambia l’altitudine.
Attraverso iterazioni successive, il gradiente discendente ci permette di avvicinarci progressivamente al minimo globale della funzione.
### Discesa del gradiente e learning rate
Uno degli algoritmi fondamentali nell'ottimizzazione e nell'apprendimento automatico è la **discesa del gradiente**. Questo metodo si basa sulle proprietà del gradiente, che indica la direzione di massima crescita di una funzione. Per trovare i **minimi** della funzione, dobbiamo invece muoverci nella direzione **opposta** al gradiente.
#### Principio della discesa del gradiente
L'idea alla base della discesa del gradiente è semplice:
1. **Si parte da un punto iniziale** nel dominio della funzione.
2. **Si calcola il gradiente** nel punto corrente per determinare la direzione di massima crescita.
3. **Ci si sposta nella direzione opposta al gradiente**, con un certo passo determinato da un parametro detto **learning rate** ($\eta$).
4. **Si ripete il processo** iterativamente fino a raggiungere un minimo della funzione.
L'aggiornamento dei parametri segue la formula: $$x^{(t  + 1)} = x^{(t)} - \eta \nabla f (x^{(t)})$$Dove:
- $x^{(t)}$ è il punto attaule
- $\nabla f(x^{(t)})$ è il gradiente della funzione nel punto corrente.
- $\eta$ è il **learning rate**, che determina di quanto ci spostiamo lungo la direzione opposta al gradiente.
#### Ruolo del Learning Rate
![[Pasted image 20250308113541.png]]
Il **learning rate** ($\eta$) è un parametro fondamentale per il funzionamento dell'algoritmo.
- **Se il learning rate è troppo grande**: i passi saranno molto ampi e potremmo saltare il minimo invece di avvicinarci progressivamente.
- **Se il learning rate è troppo piccolo**: la convergenza sarà molto lenta e serviranno molte iterazioni per raggiungere il minimo.
In alcuni casi, il **learning rate può essere adattivo**, variando nel tempo per migliorare la stabilità e la velocità di convergenza.
#### Visualizzazione della discesa del gradiente
Immaginiamo di voler minimizzare una funzione. Se iniziamo da un punto in alto su una "collina", calcoliamo il gradiente e ci muoviamo in direzione opposta.
- **Direzione del gradiente**: punta verso la massima crescita della funzione.
- **Direzione della discesa**: opposta al gradiente.
- **Dimensione del passo**: controllata dal learning rate.
Se il learning rate è impostato correttamente, il percorso seguirà le **curve di livello** della funzione, avvicinandosi progressivamente al minimo.
#### Learning Rate variabile
Nella formulazione classica della discesa del gradiente, il learning rate è **fisso**. Tuttavia, in molti algoritmi avanzati, il learning rate può variare nel tempo:
- **Learning rate decrescente**: si riduce gradualmente man mano che ci si avvicina al minimo, per evitare oscillazioni.
- **Adattamento dinamico**: tecniche come _AdaGrad, RMSprop e Adam_ modificano il learning rate in base alle caratteristiche della funzione.
L'uso di un learning rate dinamico può migliorare la stabilità dell'ottimizzazione e accelerare la convergenza.
#### Scelta del punto di partenza
Anche il punto di partenza dell’algoritmo è un **iperparametro**, cioè un valore scelto prima dell’esecuzione dell’algoritmo.
- **Scelta casuale**: in molti problemi, il punto iniziale viene scelto casualmente per evitare bias nei risultati.
- **Scelta basata su euristiche**: in alcuni casi si utilizzano metodi più avanzati per selezionare un buon punto di partenza.
La scelta del punto iniziale può influenzare il tempo di convergenza e la qualità del minimo trovato, soprattutto in funzioni con **minimi locali** multipli.
##### Scelta della strategia e convessità delle funzioni
Quando utilizziamo un algoritmo di ottimizzazione come la **discesa del gradiente**, è fondamentale stabilire **quando fermarsi** e **quale soluzione adottare** tra le possibili iterazioni. Inoltre, la **forma della funzione da minimizzare** influisce direttamente sulla qualità del risultato ottenuto.
###### Quando fermare l'ottimizzazione?
Esistono diverse strategie per determinare il criterio di arresto di un algoritmo di ottimizzazione. Due approcci comuni sono:
1. **Fissare un numero massimo di iterazioni**
    - L’algoritmo si ferma dopo un certo numero di passaggi prestabiliti.
    - È una soluzione semplice, ma può risultare inefficiente se il minimo non è ancora stato raggiunto o se l’algoritmo continua a eseguire iterazioni inutili.
2. **Utilizzare un criterio basato sulla convergenza**
    - Si monitora il valore della funzione da minimizzare e si arresta l’algoritmo quando il miglioramento tra due iterazioni consecutive è inferiore a una soglia prefissata.
    - Un’alternativa è verificare se la norma del gradiente si avvicina a zero, indicando che siamo vicini a un minimo.
In alcuni casi, la soluzione ottenuta all’**ultima iterazione** non è la migliore. Per esempio, potremmo preferire il **punto in cui la funzione ha assunto il valore più basso durante l'intero processo di ottimizzazione**, che non sempre coincide con l'ultima iterazione.
#### Scelta del punto di partenza
Un aspetto critico nell'ottimizzazione è la scelta del punto iniziale $x^{(0)}$, che può influenzare notevolmente il risultato finale.
- Se la funzione è **semplice e ben comportata**, il punto di partenza può avere un impatto marginale.
- Se la funzione è **complessa con molti minimi locali**, il punto iniziale diventa cruciale per evitare di rimanere bloccati in un **minimo locale subottimale**.
Nella pratica, spesso si utilizzano approcci casuali per l'inizializzazione del punto di partenza, soprattutto in problemi di ottimizzazione complessi come il **training delle reti neurali**.
#### Convessità delle funzioni e minimi globali
La **convessità** è una proprietà fondamentale che semplifica il problema dell’ottimizzazione. Una funzione $f(x)$ è **convessa** se per ogni coppia di punti $x_1, x_2$ nel dominio vale la seguente condizione: $$f(\lambda x_1 + (1 - \lambda)x_2) \leq \lambda f (x_1) + (1 - \lambda)f(x_2), \quad \forall \lambda \in [0, 1]$$
##### Proprietà delle funzioni convesse
- Una funzione convessa ha **un unico minimo globale**, quindi la discesa del gradiente porta sempre alla soluzione ottimale indipendentemente dal punto di partenza.
- Se una funzione ha una sola derivata seconda, la sua convessità è garantita quando la matrice Hessiana (la matrice delle derivate seconde) è **semidefinita positiva**.
##### Esempio: Funzione convessa
Un esempio di funzione convessa è una **parabola** $f(x) = x^2$. Se prendiamo due punti sulla curva e tracciamo il segmento che li collega, noteremo che **sta sempre al di sopra della curva stessa**, confermando la proprietà di convessità. 
Grazie a questa proprietà, possiamo essere certi che qualsiasi minimo locale sia anche il minimo globale.
#### Minimi locali e funzioni non convesse
Se la funzione da minimizzare **non è convessa**, il problema diventa più difficile perché possono esistere **molti minimi locali**.
##### Esempio: Funzione non convessa
Immaginiamo una funzione con molte oscillazioni, simile a una catena montuosa. Se iniziamo la discesa del gradiente da un punto qualsiasi, potremmo finire in una "valle" che non è il minimo globale, ma solo un **minimo locale**.
In questo caso, la qualità del risultato dipende fortemente dal punto di partenza.
###### Strategie per affrontare funzioni non convesse
1. **Eseguire l'ottimizzazione più volte con punti di partenza diversi**
    - Un metodo comune è avviare più volte l'algoritmo da posizioni diverse e confrontare i risultati ottenuti.
    - Il valore più basso tra quelli trovati sarà il candidato al minimo globale.
2. **Utilizzare metodi più avanzati di ottimizzazione**
    - Algoritmi come _Simulated Annealing_ o _Algoritmi Genetici_ sono progettati per evitare di rimanere intrappolati in minimi locali.
    - Tecniche come _momentum_ o _Adam optimizer_ nelle reti neurali possono aiutare a superare minimi locali poco profondi.
#### Ottimizzazione nelle reti neurali
Nei modelli di **deep learning**, il problema dell'ottimizzazione è ancora più complesso perché la funzione di costo da minimizzare non è convessa e presenta **strutture estremamente irregolari**.
- Le funzioni di costo nelle **reti neurali** hanno spesso numerosi minimi locali e "selle" (punti in cui il gradiente è nullo ma il punto non è un minimo).
- La convergenza dipende molto dall’**inizializzazione dei pesi** e dalla **configurazione del learning rate**.
Per questo motivo, si usano ottimizzatori avanzati come **Adam** o **RMSprop**, che modificano dinamicamente il learning rate durante l’addestramento.
## Criteri di arresto, learning rate e iperpiani
Dopo aver introdotto la discesa del gradiente come metodo di ottimizzazione, dobbiamo affrontare due questioni cruciali: **quando fermare l’algoritmo** e **come scegliere un learning rate ottimale**. Inoltre, anticipiamo un concetto fondamentale per i modelli di classificazione: gli **iperpiani**.
### Quando Fermarsi? Criteri di arresto
Per determinare quando interrompere l’ottimizzazione, possiamo utilizzare due strategie principali:
1. **Soglia sulla norma del gradiente**
    - Il gradiente è nullo nei minimi della funzione.
    - Se la **norma del gradiente** diventa inferiore a una soglia prefissata, possiamo assumere di essere vicini a un minimo e interrompere l’ottimizzazione.
    - Formalmente: $$||\nabla f(x)|| < \epsilon$$Dove $\epsilon$ è una soglia piccola scelta dall'utente
2. **Convergenza dei valori della funzione**
	- Se la differenza tra i valori della funzione in due iterazioni consecutive è inferiore a una soglia, significa che il miglioramento è minimo.
	- In tal caso, l’algoritmo può essere arrestato, poiché non sta più apportando cambiamenti significativi.
	- Il criterio è: $$|f(x^{(t + 1)}) -f(x^{(t)})| < \delta$$dove $\delta$ è una soglia piccola.
Questi criteri garantiscono che l’algoritmo non continui inutilmente dopo aver raggiunto una soluzione sufficientemente buona.
### Scelta del learning rate
Come discusso in precedenza, il learning rate ($\eta$) è un parametro che determina la dimensione dei passi nella discesa del gradiente
- **Se $\eta$ è troppo piccolo**, l'algoritmo procede molto lentamente e impiega molote iterazioni per raggiungere il minimo
- **Se $\eta$ è troppo grande**, potremmo saltare il minimo e oscillare tra due lati della funzione senza mai convergere.
#### Effetto di un learning rate troppo grande
Immaginiamo un punto di partenza su una funzione convessa. Se il learning rate è eccessivo, accadrà quanto segue:
1. Il primo aggiornamento sposta il punto **oltre** il minimo.
2. Il gradiente viene ricalcolato nel nuovo punto, portandoci di nuovo **dall’altra parte** del minimo.
3. Questo processo si ripete, generando un comportamento oscillatorio senza convergenza.
Per evitare questo problema, spesso si utilizza un learning rate **decrescente** o **adattivo**, che si riduce progressivamente man mano che ci si avvicina al minimo.
#### Overfitting e underfitting in relazione al learning rate
Il valore del learning rate può influenzare anche la capacità del modello di generalizzare i dati:
- **Learning rate troppo piccolo → rischio di overfitting**
    - Il modello si adatta eccessivamente ai dati di addestramento perché effettua aggiornamenti molto piccoli, evitando di esplorare soluzioni migliori.
- **Learning rate troppo grande → rischio di underfitting**
    - Il modello non converge mai su una buona soluzione e non riesce a catturare la struttura dei dati.
Per questo motivo, nella pratica si sperimentano diversi valori di $η$, o si utilizzano metodi di ottimizzazione avanzati come **Adam** o **RMSprop**, che regolano automaticamente il learning rate.
#### Concetto di iperpiano e separazione dei dati
![[Pasted image 20250308121018.png]]
Passiamo ora a un concetto geometrico essenziale nell’apprendimento automatico: gli **iperpiani**.
##### Cos'è un iperpiano?
Un **iperpiano** è una generalizzazione del concetto di **retta** in spazi di dimensione superiore:
- In **due dimensioni**, un iperpiano è una **retta**.
- In **tre dimensioni**, un iperpiano è un **piano**.
- In **n dimensioni**, un iperpiano ha dimensione $n - 1$
Matematicamente, un iperpiano è definito da un'equazione del tipo: $$w_1x_1+w_2x_2+\dots+w_nx_n+b=0$$Dove:
- $w_1, w_2, \dots, w_n$ sono **i coefficienti** che determinano l'orientamento dell'iperpiano.
- $b$ è il **termine di bias**, che controlla la posizione dell'iperpiano nello spazio.
##### Perchè gli iperpiani sono importanti?
Gli iperpiani sono cruciali nella **classificazione lineare**. L’idea è che possiamo usare un iperpiano per separare due classi di punti in uno spazio multidimensionale.
###### Esempio in due dimensioni
Se abbiamo due classi di punti (cerchi e quadrati) in uno spazio bidimensionale, possiamo tracciare una **retta** per separarle.
- I punti **da un lato della retta** appartengono a una classe.
- I punti **dall’altro lato** appartengono all’altra classe.
#### Generalizzazione agli iperpiani in più dimensioni
Quando passiamo a spazi di dimensione superiore, il concetto rimane lo stesso:
- In **tre dimensioni**, invece di una retta, avremo un **piano** che separa le classi.
- In **quattro o più dimensioni**, avremo un **iperpiano**, che non possiamo visualizzare direttamente, ma che segue lo stesso principio matematico.
##### Utilizzo degli iperpiani nei modelli di machine learning
Gli iperpiani sono alla base di algoritmi di classificazione come:
- **Perceptron**: Un semplice classificatore lineare che utilizza iperpiani per separare i dati.
- **Support Vector Machines (SVM)**: Algoritmi che trovano l’iperpiano ottimale con il massimo margine di separazione tra le classi.
- **Reti Neurali**: Sebbene non limitate agli iperpiani, le reti neurali utilizzano trasformazioni lineari che spesso includono iperpiani nelle prime fasi di elaborazione.
##### Rappresentazione di una retta in forma esplicita
Una **retta** in due dimensioni può essere scritta nella forma: $$y = mx + q$$Dove:
- $m$ è il **coefficiente angolare**, che determina l'inclinazione della retta.
- $q$ è l'intercetta, cioè il punto in cui la retta incontra l'asse $y$.
Questa è una forma semplificata di un iperpiano, che in forma generica è rappresentato da: $$w_1x + w_2y + b = 0$$Dove i coefficienti $w_1, w_2$ e $b$ determinano la posizione e l'orientamento dell'iperpiano nello spazio.
#### Iperpiani, classificazione e separazione dei dati
Abbiamo già introdotto il concetto di **iperpiano** come generalizzazione della retta in spazi multidimensionali. Ora approfondiremo il suo ruolo nella **classificazione dei dati**, evidenziando come gli iperpiani possano essere utilizzati per separare punti appartenenti a classi diverse.
#### Equazioni di rette e iperpiani
##### Caso in due dimensioni: rette nel piano
In due dimensioni, una **retta** è descritta dalla classica equazione: $$y = mx + q$$Dove:
- $m$ è il **coefficiente angolare**, che determina l'inclinazione della retta
- $q$ è **l'intercetta**, ovvero il punto in cui la retta interseca l'asse $y$.
Se invece vogliamo rappresentare la retta in una forma più generica, possiamo scrivere: $$a_1x_1 + a_2x_2 + b = 0$$Dove:
- $x_1$ e $x_2$ sono le variabili della funzione.
- $a_1$ e $a_2$ sono i coefficienti che determinano l'orientamento della retta
- $b$ è il termine di bias, che controlla lo spostamento della retta nel piano.
Possiamo riscrivere questa equazione per ottenere la forma esplicita: $$x_2 = -\frac{a_1}{a_2}x_1 - \frac b {a_2}$$che corrisponde esattamente alla classifica equazione della retta con $m = -\frac{a_1}{a_2}$ e $q = - \frac{b}{a_2}$
##### Caso in tre dimensioni: piani nello spazio
Se ci spostiamo in tre dimensioni, la retta viene generalizzata a un **piano**, descritto dall’equazione: $$a_1x_1 + a_2x_2 + a_3x_3 + b = 0$$Dove:
- $x_1, x_2, x_3$ sono le variabili indipendenti
- $a_1, a_2, a_3$ determinano l'inclinazione del piano.
- $b$ è il bias.
#### Formula generale: iperpiani in $n$ dimensioni
Un **iperpiano** in uno spazio di dimensione $n$ è rappresentato dall'equazione: $$w_1x_1 + w_2x_2 +\dots + w_nx_n + b = 0$$Oppure, usando la notazione del **prodotto scalare**: $$\mathbb {w \cdot x} + b = 0$$Dove: 
- $\mathbb w = (w_1, w_2, \dots, w_n)$ è un **vettore** che determina l'orientamento dell'iperpiano
- $\mathbb x = (x_1, x_2, \dots, x_n)$ rappresenta un punto nello spazio.
- $b$ è il bias.
Il vettore $\mathbb w$ è **perpendicolare** all'iperpiano e ne definisce la direzione.
#### Separazione dello spazio tramite un iperpiano
Un iperpiano divide lo spazio in **due semispazi**, in base al segno dell'espressione $\mathbb {w \cdot x} + b$: $$\mathbb {w \cdot x} + b > 0 \quad \Rightarrow \quad \text{Punto in un semispazio}$$ $$\mathbb {w \cdot x} + b < 0 \quad \Rightarrow \quad \text{Punto nell'altro semispazio}$$$$\mathbb {w \cdot x} + b = 0 \quad \Rightarrow \quad \text{Punto sull'iperpiano}$$Questa proprietà è alla base della **classificazione lineare**: possiamo assegnare una **classe** a ciascun punto in base al segno dell’operazione sopra.
#### Iperpiani e classificazione
Definiamo una **funzione ipotesi** che assegna una classe a ogni punto: $$h(\mathbb x) = \begin{cases}+1, \quad \text{se }\mathbb {w \cdot x} + b > 0 \\ -1, \quad \text{se }\mathbb {w \cdot x} + b < 0 \end{cases}$$Questa funzione prende un punto $\mathbb x$ e restituisce +1 o -1 a seconda di quale semispazio si trova.
Possiamo quindi usare gli **iperpiani** come **classificatori lineari**:
- Se un punto è **da un lato dell’iperpiano**, appartiene alla **classe +1**.
- Se è **dall’altro lato**, appartiene alla **classe -1**.
#### Numero di iperpiani possibili
Poiché gli iperpiani sono definiti da un vettore $\mathbb w$ e da un termine $b$, **esistono infiniti iperpiani** in uno spazio continuo.
Ciò significa che la classe di ipotesi che stiamo considerando contiene **un numero infinito di ipotesi**, poiché possiamo avere **infinite combinazioni di** $\mathbb w$ e $b$ che definiscono iperpiani diversi.
Questa caratteristica rende gli iperpiani molto flessibili, ma pone anche il problema di scegliere **quale iperpiano sia il migliore** per separare i dati nel modo più efficace.
##### Difficoltà delle classificazioni con iperpiani
L'uso di iperpiani funziona bene quando i dati sono **linearmente separabili**, ovvero quando esiste un iperpiano che divide le due classi perfettamente.
Tuttavia, nei problemi più complessi, i dati non sono sempre separabili da un solo iperpiano. In questi casi, possiamo:
1. **Utilizzare trasformazioni non lineari** per mappare i dati in uno spazio dove diventano separabili.
2. **Utilizzare reti neurali**, che sono un’estensione degli iperpiani, ma con capacità di apprendere separazioni più complesse.
Infatti, come vedremo nelle prossime lezioni, molti algoritmi più avanzati, come le **reti neurali profonde**, possono essere visti come una generalizzazione dei modelli basati su iperpiani.

