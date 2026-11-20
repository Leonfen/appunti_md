# Concetti fondamentali su classificazione e regressione in machine learning
## Separazione dei dati nei modelli di apprendimento
Quando si affronta un problema di machine learning, è fondamentale considerare come i dati vengono suddivisi e strutturati. Un aspetto cruciale riguarda la separazione dei set di dati iniziali, poiché una suddivisione errata può compromettere l’efficacia dell’algoritmo. Se i dati non sono organizzati in maniera corretta, gli algoritmi potrebbero non funzionare adeguatamente.
## Differenze tra classificazione e regressione
Un concetto chiave nel machine learning è la distinzione tra **problemi di classificazione** e **problemi di regressione**.
- **Classificazione**: il target dell’algoritmo è una variabile discreta, spesso binaria (0-1). Un esempio tipico è l’assegnazione di etichette a determinati insiemi di dati.
- **Regressione**: il target è una variabile continua. Un esempio pratico è la previsione del prezzo di una casa in base a caratteristiche come superficie e numero di stanze.
Se il **set di etichette (label set)** è composto da valori binari (0 e 1), il problema rientra nella classificazione. Se invece il target è una variabile continua, ci troviamo di fronte a un problema di regressione.
### Importanza della rappresentazione grafica
![[Pasted image 20250308172259.png]]
Per comprendere meglio il comportamento degli algoritmi, si ricorre spesso a rappresentazioni grafiche. Nel caso della classificazione, è possibile visualizzare i punti dati su un piano bidimensionale (X1, X2) e osservare la separazione tra le classi.
Nel caso della regressione, invece, è necessario estendere lo spazio grafico per rappresentare la variabile di output come una funzione continua rispetto alle variabili di input. Questo significa che, se nel caso della classificazione si poteva separare i dati con una linea o un iperpiano, nella regressione è necessario considerare una dimensione aggiuntiva per rappresentare la variabile target $Y$
### Algoritmo di regressione lineare
Uno dei modelli fondamentali di machine learning è la **regressione lineare**, che permette di stimare una relazione tra le variabili di input e l’output. Questa relazione viene espressa mediante un’equazione lineare: $$Y = w_0 + w_1X_1 + w_2X_2 + \dots + w_nX_n$$Dove:
- $Y$ è il valore predetto
- $X_i$ rappresentano le variabili indipendenti (i regressori)
- $w_i$ sono i coefficienti da apprendere tramite il processo di ottimizzazione.
In termini grafici, con un solo regressore $X_1$, la funzione risulta essere una retta in uno spazio bidimensionale. Se invece abbiamo due regressori $X_1, X_2$, la funzione è un piano nello spazio tridimensionali. 
### Limitazioni nella visualizzazione in spazi multidimensionali
Quando il numero di regressori aumenta, diventa impossibile rappresentare graficamente la funzione in uno spazio visivo intuitivo. Se per la classificazione era sufficiente un piano per separare due classi, nella regressione si deve considerare uno spazio multidimensionale per rappresentare la variabile target con accuratezza.
Questo aspetto evidenzia una delle principali sfide dell’analisi dei dati: anche se teoricamente possiamo costruire modelli in spazi con molte dimensioni, la loro interpretazione visiva diventa sempre più complessa.[^1]
### Rappresentazione grafica della decisione
Nel contesto del machine learning, un aspetto fondamentale è la rappresentazione grafica dei dati e delle decisioni prese dall’algoritmo. Quando lavoriamo con due variabili indipendenti $X_1$ e $X_2$, la variabile dipendente $Y$ rappresenta l'output del modello. 
Nei problemi di **classificazione**, la separazione tra le classi avviene grazie a una funzione di decisione, che permette di assegnare un’etichetta a ciascun punto dati. Nei problemi di **regressione**, invece, l’obiettivo è stimare un valore numerico continuo per $Y$, dato un certo valore di $X$
#### Minimizzazione dell'errore e funzione di Loss
Quando si costruisce un modello di regressione, l’obiettivo principale è ridurre l’errore nella previsione dell’output. Tuttavia, la definizione di errore nella regressione è diversa rispetto alla classificazione.
Ad esempio, se il valore reale del prezzo di una casa è di **100.000€**, e il modello predice **101.000€**, l’errore è relativamente basso. Tuttavia, se la previsione fosse di **200.000€**, l’errore sarebbe significativamente più grande. Per questo motivo, gli errori devono essere trattati in modo proporzionale alla loro entità.
Per quantificare l’errore, si utilizza una **funzione di loss**, che misura la discrepanza tra la previsione del modello e il valore reale. Una delle funzioni di loss più comuni per la regressione è l’**errore quadratico medio (MSE - Mean Squared Error)**: $$L = \frac 1 m \sum_{i = 1}^m (Y_i - \hat Y_i)^2$$Dove:
- $m$ è il numero totale di esempi del dataset
- $Y_i$ è il valore reale della variabile dipendente
- $\hat Y_i$ è il valore predetto dal modello
![[Pasted image 20250315125418.png]]
Questa funzione di loss penalizza gli errori più grandi in modo più significativo, perché eleva al quadrato la differenza tra la previsione e il valore reale.[^2]
### Dalla classificazione alla regressione lineare
Nella classificazione, il modello utilizzava la **funzione segno** per assegnare una classe (+1 o -1) in base alla posizione del punto rispetto all’iperpiano di decisione. Tuttavia, nella regressione lineare, non abbiamo più bisogno di una funzione segno, poiché il nostro output è un valore continuo e non una classe discreta.
L’**equazione della regressione lineare** assume la forma: $$Y = w_0 + w_1X_1 + w_2X_2 + \dots + w_nX_n$$Dove $w_i$ rappresentano i coefficienti della regressione, e vengono appresi tramite un processo di ottimizzazione. 
### Minimizzazione dell'errore e metodo dei minimi quadrati
![[Pasted image 20250315130042.png]]
Per ottimizzare il modello, dobbiamo trovare i valori dei coefficienti $w_i$ che minimizzano la funzione di loss. Questo avviene attraverso il **metodo dei minimi quadrati**, che cerca il vettore dei pesi $\mathbb w$ tale che: $$\mathbb w^* = \arg \min_\mathbb w \sum_{i = 1}^m (Y_i - \mathbb w^T \mathbb X_i)^2$$Dove: 
- $\mathbb X_i$ è il vettore delle caratteristiche dell'i-esimo esempio
- $\mathbb w$ è il vettore dei coefficienti
- $\mathbb w^T \mathbb X_i$ rappresenta la previsione del modello per l'i-esimo esempio.
Questo processo ci permette di ottenere il modello ottimale che meglio si adatta ai dati di addestramento, riducendo al minimo la differenza tra i valori predetti e i valori reali.[^3]
#### La media dell'errore nella regressione lineare
Nella regressione lineare, il nostro obiettivo è minimizzare l’errore commesso dal modello quando predice il valore della variabile dipendente. L’errore viene valutato su tutti i punti del dataset e si utilizza la **media dell’errore quadratico** come misura dell’accuratezza del modello.
La funzione di errore è definita come: $$L = \frac 1 m \sum_{i = 1}^m(Y_i - \hat Y_i)^2$$Dove:
- $M$ è il numero di esempi nel dataset
- $Y_i$ è il valore reale
- $\hat Y_i$ è il valore predetto dal modello
Per facilitare i calcoli durante l’ottimizzazione, si moltiplica la funzione di errore per $\frac 1 2$, ottenendo: $$L = \frac 1 {2m} \sum_{i = 1}^m(Y_i - \hat Y_i)^2$$Questo fattore $\frac 1 2$ non modifica il valore minimo della funzione, ma semplifica il calcolo della derivata nella fase di ottimizzazione, evitando la comparsa del coefficiente 2 nella derivata della funzione di errore.
#### Relazione tra le variabili
Nella regressione, ogni esempio nel dataset è rappresentato da una coppia ($X_i, Y_i$) Dove:
- $X_i$ è la variabile indipendente (input)
- $Y_i$ è la variabile dipendente (output)
Il modello cerca di trovare la relazione ottimale tra queste due variabili minimizzando l’errore tra il valore reale $Y_i$ e la previsione $\hat Y_i$.
L'ipotesi della regressione lineare è definita da: $$\hat Y = \mathbb W^T\mathbb X$$
Dove:
- $\mathbb W$ è il vettore dei pesi del modello
- $\mathbb X$ è il vettore delle caratteristiche dell'esempio considerato.
L'obiettivo è trovare il valore ottimale di $W$ che minimizzi l'errore complessivo. 
#### Minimizzazione della funzione di errore con il metodo del gradiente
![[Pasted image 20250315131253.png]]
Per trovare il valore ottimale dei pesi $W$, utilizziamo la **discesa del gradiente**. Questo metodo di ottimizzazione aggiorna iterativamente i valori dei pesi seguendo la direzione della derivata della funzione di errore rispetto ai pesi.
Il gradiente della funzione di errore è dato da:[^4] $$\frac{\partial L}{\partial W} = \frac 1 m \sum_{i = 1}^m (Y_i - \hat Y_i)x_i$$L'aggiornamento dei pesi avviene secondo la regola: $$W^{(t + 1)} = W^{(t)} - \eta \cdot \frac{\partial L}{\partial W}$$Dove:
- $\eta$ è il tasso di apprendimento, che controlla la dimensione dei passi nella discesa del gradiente,
- $\frac{\partial L}{\partial W}$ è il gradiente della funzione di errore rispetto ai pesi.
#### Perchè il fattore $\frac 1 2$ nella funzione di errore
Il motivo per cui introduciamo il fattore $\frac 1 2$ nella funzione di errore è legato alla derivata. Poiché la funzione di errore è un quadrato, la sua derivata genera un fattore 2: $$\frac d {dW} \sum_{i = 1}^m(Y_i - \hat Y_i)^2 = 2 \sum_{i = 1}^m(Y_i - \hat Y_i)x_i$$Introducendo il fattore $\frac 1 2$, semplifichiamo la derivata, eliminando il coefficiente 2 e rendendo il calcolo più pulito
#### Derivata della funzione di errore
Nel processo di ottimizzazione della regressione lineare, dobbiamo calcolare la derivata della funzione di errore rispetto ai parametri del modello. Questo è fondamentale per applicare il metodo della discesa del gradiente e trovare il valore ottimale dei pesi.
La funzione di errore che stiamo minimizzando è: $$L = \frac 1 {2m} \sum_{i = 1}^m (Y_i - \hat Y_i)^2$$Dove:
- $M$ è il numero di esempi
- $Y_i$ è il valore reale
- $\hat Y_i$ è il valore predetto della regressione
Sappiamo che la previsione $\hat Y_i$ è espressa come il prodotto scalare di: $$\hat Y_i = \mathbb W^T \mathbb X_i$$Ora dobbiamo calcolare la **derivata parziale** della funzione di errore rispetto ai pesi $W_j$
##### Derivazione parziale della funzione di errore
Applicando la regola della derivata della somma, possiamo concentrarci solo sul termine interno della sommatoria: $$\frac{\partial}{\partial W_j} \sum_{i = 1}^m (Y_i - \mathbb W^T\mathbb X_i)^2$$Utilizziamo la regola della derivata della funzione quadratica: $$\frac d {dx}(a - bx)^2 = 2(a - bx)(-b)$$Applicandola alla nostra funzione: $$\frac{\partial}{\partial W_j}(Y_i - \mathbb W^T \mathbb X_i)^2 = -2(Y_i - \mathbb W^T\mathbb X_i)X_{ij}$$Quindi, prendendo la media su tutti gli esempi: $$\frac{\partial L}{\partial W_j} = -\frac 2 {m} \sum_{i = 1}^m(Y_i - \mathbb W^T\mathbb X_i)X_{ij}$$Moltiplicando per il coefficiente $\frac 1 2$ della funzione di errore (il numero 2), otteniamo: $$\frac{\partial L}{\partial W_j} = - \frac 1 {m} \sum_{i = 1}^m(Y_i - \mathbb W^T\mathbb X_i)X_{ij}$$
#### Discesa del gradiente
Ora possiamo aggiornare i pesi utilizzando la **regola di aggiornamento della discesa del gradiente**: $$W_j^{(t+1)} = W_j^{(t)} - \eta \cdot \frac{\partial L}{\partial W_j} $$Dove $\eta$ è il **learning rate**, che controlla la dimensione del passo dell’aggiornamento.
Scrivendo la formula completa: $$W_j^{(t+1)} = W_j^{(t)} + \eta  \frac 1 m \sum_{i = 1}^m(Y_i - \mathbb W^T\mathbb X_i)X_{ij} \quad \forall j$$Questa è la formula base dell’**aggiornamento dei pesi nella regressione lineare**.[^5]
##### Convergenza della discesa del gradiente
La discesa del gradiente permette di trovare il minimo della funzione di errore, ma la convergenza dipende da diversi fattori:
1. **Learning rate**: Se è troppo alto, il modello potrebbe non convergere; se è troppo basso, la convergenza sarà molto lenta.
2. **Convessità della funzione di errore**: Se la funzione di errore è convessa (come nel caso della regressione lineare), il metodo del gradiente garantisce la convergenza verso un minimo globale. Se invece ci fossero minimi locali, la discesa del gradiente potrebbe fermarsi in un punto subottimale.
In sintesi, la discesa del gradiente è un metodo fondamentale per addestrare i modelli di regressione lineare, consentendo di trovare i pesi ottimali minimizzando la funzione di errore nel tempo.
#### Convergenza e forma della funzione di errore
Nel caso della **regressione lineare**, la funzione di errore ha una forma **convessa**, ovvero una parabola. Questo implica che possiede un **unico minimo globale**, facilitando la convergenza della discesa del gradiente. Non dobbiamo preoccuparci della presenza di minimi locali, poiché la funzione è ben definita e tende sempre al suo minimo assoluto.
#### Ruolo del fattore 2 nella funzione di errore
Nel calcolo del gradiente, abbiamo visto che il **fattore 2** compare naturalmente dalla derivazione della funzione di errore quadratico medio. Per semplificare i calcoli, nella funzione di errore utilizziamo un coefficiente $\frac 1 2$, così da eliminare il fattore 2 quando calcoliamo la derivata
Se non avessimo incluso questo termine, ci saremmo trovati con un 2 al numeratore nella derivata, il che avrebbe reso meno elegante la formula della discesa del gradiente. Questa scelta metodologica è stata adottata anche da Gauss, uno dei pionieri dell’algebra lineare e dell’analisi numerica.[^6]
##### Metodo della discesa del gradiente
La **discesa del gradiente** è un algoritmo iterativo che permette di trovare la soluzione ottimale della regressione lineare aggiornando i pesi $\mathbb W$ nel tempo. Il metodo funziona aggiornando i coefficienti nel seguente modo: $$W_j^{(t+1)} = W_j^{(t)} + \eta  \frac 1 m \sum_{i = 1}^m(Y_i - \mathbb W^T\mathbb X_i)X_{ij}$$Dove $\eta$ è il **learning rate**, che controlla l'ampiezza dei passi nell'aggiornamento dei pesi. Grazie a questa tecnica, il modello converge verso una retta di regressione che minimizza la media dell'errore quadratico. 
#### Soluzione analitica della regressione lineare
![[Pasted image 20250315145444.png]]
Oltre alla discesa del gradiente, esiste un **metodo analitico** per trovare la soluzione ottimale della regressione lineare. Questo metodo si basa sulla risoluzione diretta dell’equazione normale: $$\mathbb W = (\mathbb X^T \mathbb X)^{-1} \mathbb X^T \mathbb Y$$Dove: 
- $\mathbb X$ è la matrice delle variabili indipendenti.
- $\mathbb Y$ è il vettore dei valori target
- $\mathbb W$ è il vettore dei pesi ottimali.
Questa formula rappresenta la **soluzione esatta** della regressione lineare, ottenuta in un singolo passo senza bisogno di iterazioni. Tuttavia, ha un costo computazionale elevato, in quanto richiede il calcolo dell’**inversa della matrice** $\mathbb X ^ T \mathbb X$, che può essere proibitivo per dataset di grandi dimensioni
##### Problemi del metodo analitico e della matrice inversa
Il metodo analitico è efficiente quando il numero di variabili è limitato, ma diventa computazionalmente oneroso per dataset di grandi dimensioni. Inoltre, in alcuni casi la matrice $\mathbb X ^ T \mathbb X$ potrebbe non essere invertibile. Per risolvere questo problema, si utilizza la **pseudo-inversa di Moore-Penrose**[^7], che permette di ottenere una soluzione approssimata anche quando la matrice non è invertibile.
#### Confronto tra discesa del gradiente e soluzione analitica
![[Pasted image 20250315150439.png]]
- **Discesa del gradiente**:
    - Metodo iterativo.
    - Più efficiente per dataset di grandi dimensioni.
    - Richiede la scelta di un learning rate adeguato.
    - Converge a una buona approssimazione del minimo.
- **Soluzione analitica**:
    - Metodo diretto (un solo passo).
    - Più efficiente per dataset piccoli o moderati.
    - Può essere computazionalmente costoso per grandi dataset.
    - Richiede il calcolo dell’inversa della matrice, che può non essere definita.
In conclusione, la **discesa del gradiente** è spesso preferita per grandi dataset, mentre la **soluzione analitica** è utile quando il numero di variabili è limitato e si vuole ottenere la soluzione esatta in un unico passo.
# Regressione polinomiale e trasformazione delle variabili
![[Pasted image 20250315150700.png]]
## Problemi della regressione lineare e possibili soluzioni
Nei modelli di regressione lineare, una delle principali difficoltà riguarda la **scelta dei parametri** e il **criterio di arresto** della discesa del gradiente. Questi problemi emergono in qualsiasi processo di ottimizzazione, ma quando la funzione di costo è ben definita e convessa, il loro impatto è minore.
Tuttavia, se il modello lineare non è in grado di rappresentare adeguatamente i dati, possiamo considerare un’**espansione del set di regressori** introducendo nuove variabili derivate dai dati originali.
## Regressione polinomiale: introduzione della non-linearità
![[Pasted image 20250315151751.png]]
Un modo per migliorare la capacità predittiva del modello è trasformare le variabili indipendenti $X$ utilizzando funzioni non lineari. Invece di utilizzare solamente $X$, possiamo considerare $X^2$, $X^3$, fino a un certo grado $N$. 
Se partiamo da un solo regressore $X$, possiamo espandere il set di regressori come segue: $$\hat X = [1, X, X^2, \dots, X^N]$$Questa trasformazione permette di **mantenere l’ipotesi di linearità** nella struttura del modello, ma aggiunge flessibilità, consentendo di catturare relazioni più complesse tra le variabili.
### Espansione del dataset con trasformazioni non lineari
Invece di modificare direttamente la funzione ipotesi, il metodo consiste nel **trasformare il dataset** aggiungendo nuove colonne che rappresentano potenze delle variabili esistenti. Così facendo, la regressione lineare viene eseguita su un set di dati esteso, che incorpora informazioni derivanti da trasformazioni non lineari delle variabili originali.
L’idea alla base di questo metodo è che, se la relazione tra $X$ e $Y$ non è strettamente lineare, una **trasformazione polinomiale** potrebbe adattare meglio i dati.
##### Esempio pratico: stima del prezzo delle case
Supponiamo di voler prevedere il prezzo di una casa $Y$ in base alla sua area $X$ (metri quadri). Se la relazione tra $X$ e $Y$ non è ben rappresentata da una semplice retta, possiamo provare ad aggiungere nuove caratteristiche al modello, come: $$X, X^2, X^3, \dots, X^N$$Questo significa che il modello non considererà solo la grandezza della casa, ma anche il suo **quadrato, cubo e altre potenze** per catturare eventuali effetti non lineari.
Ad esempio, se il prezzo di una casa non cresce in modo strettamente proporzionale alla sua area, ma segue un’andamento quadratico o cubico, allora una regressione lineare sui dati trasformati potrà catturare meglio queste relazioni.
##### Vantaggi e svantaggi della regressione polinomiale
###### Vantaggi
- Aggiunge flessibilità al modello senza modificare la struttura della regressione lineare.
- Può catturare relazioni non lineari tra le variabili.
- Può migliorare significativamente l’accuratezza del modello quando le relazioni tra input e output non sono semplicemente lineari.
###### Svantaggi
- Aumentare il grado del polinomio può portare al **problema dell’overfitting**, ovvero il modello si adatta troppo ai dati di training e generalizza male su nuovi dati.
- Un numero elevato di regressori può rendere il modello computazionalmente più oneroso.
- In alcuni casi, la matrice $X^T$  potrebbe diventare **non invertibile**, rendendo difficile il calcolo della soluzione analitica della regressione.
#### Estensione della regressione lineare con regressori non lineari
Nel modello di **regressione polinomiale**, invece di utilizzare un solo regressore $X$, si introducono nuove variabili ottenute da trasformazioni non lineari del regressore originale. Ad esempio, possiamo includere: $$X, X^2, X^3, \dots, X^N$$Questo approccio permette di modellare meglio le relazioni complesse tra variabili, pur mantenendo una struttura lineare nella rappresentazione del modello.
Da un punto di vista matematico, passiamo da una **regressione lineare con un solo regressore** a una **regressione lineare con più regressori**, dove questi ultimi sono derivati dalla trasformazione non lineare della variabile di partenza.
#### Problema della scelta del grado del polinomio
Un aspetto critico della regressione polinomiale è la scelta del **grado del polinomio**. 
Un principio matematico fondamentale afferma che, dati $n + 1$ punti distinti, esiste un **unico polinomio di grado $n$ che li interpola esattamente**.
Ad esempio:
- Con **due punti**, esiste un’unica **retta** che li collega.
- Con **tre punti**, esiste una **parabola** (grado 2) che passa esattamente per tutti e tre.
- Con **quattro punti**, possiamo trovare un **polinomio di grado 3** che li intercetta esattamente.
Tuttavia, se scegliamo un grado troppo alto, rischiamo di cadere nell’**overfitting**, ovvero il modello si adatta perfettamente ai dati di training ma non generalizza bene su nuovi dati.
La selezione del grado del polinomio è quindi un problema fondamentale, spesso risolto sperimentalmente o con tecniche di **validazione incrociata**.
##### Impatto computazionale della regressione polinomiale
L’aggiunta di nuovi regressori comporta un aumento delle **dimensioni del modello**, richiedendo più risorse computazionali per stimare i parametri. Man mano che aumentiamo il grado del polinomio, il numero di dimensioni cresce, rendendo il calcolo più oneroso.
## Dalla regressione alla classificazione: introduzione alla regressione logistica
![[Pasted image 20250315153030.png]]
Dopo aver affrontato la **regressione lineare e polinomiale**, possiamo ora tornare al **problema della classificazione**.
Nella classificazione binaria, avevamo introdotto modelli come il **percettrone** e la **separazione lineare**, che funzionano bene solo se i dati sono **linearmente separabili**. Tuttavia, nella realtà, spesso i dati non sono separabili in modo netto con un iperpiano.
Per gestire questi casi, introduciamo un nuovo algoritmo: **la regressione logistica**.
### Cos'è la regressione logistica?
Nonostante il nome, la **regressione logistica** è in realtà un algoritmo di **classificazione**. Questo può sembrare controintuitivo, ma la ragione risiede nella natura della funzione che utilizza per generare le predizioni.
Mentre nella regressione lineare otteniamo un output **continuo**, nella regressione logistica l'output è una **probabilità** che un determinato punto appartenga a una certa classe.
### Dal modello lineare alla probabilità
A differenza della regressione lineare, in cui il modello produce un valore reale qualsiasi, la regressione logistica utilizza la **funzione sigmoide** per trasformare il valore lineare in una probabilità: $$h(X) = \frac 1 {1 + e^{-\mathbb W^T \mathbb X}}$$Questa funzione ha le seguenti proprietà:
- Converte qualsiasi valore reale in un numero compreso tra **0 e 1**.
- Se l'output è **vicino a 0**, il punto è probabilmente della **classe 0**.
- Se l'output è **vicino a 1**, il punto è probabilmente della **classe 1**.
In sintesi, invece di restituire direttamente un valore binario (+1 o -1), il modello restituisce una probabilità: $$P(Y = 1 | X) = \frac 1 {1 + e^{-\mathbb W^T \mathbb X}}$$Questa probabilità rappresenta la **certezza del modello** che un punto $X$ appartenga alla classe 1
Se la probabilità è superiore a una certa soglia (tipicamente **0.5**), si assegna il punto alla **classe 1**. Altrimenti, viene assegnato alla **classe 0**.
#### Dalla classificazione binaria alla probabilità
Nella regressione logistica, invece di restituire un valore binario (0 o 1) come nei modelli di classificazione tradizionali, otteniamo un valore continuo compreso tra **0 e 1**, che rappresenta la **probabilità** che un dato appartenga a una determinata classe.
Ad esempio, se il modello restituisce un valore di **0.7**, significa che c’è una probabilità del **70%** che il punto appartenga alla **classe 1**.
Questa interpretazione probabilistica differenzia la regressione logistica da metodi come il **percettrone**, che classificano in modo rigido senza indicare il grado di certezza della decisione.
##### Perchè si chiama "regressione" logistica
Nonostante sia un algoritmo di **classificazione**, il nome “regressione logistica” deriva dal fatto che il modello genera un **output continuo**, come avviene nella regressione lineare. Tuttavia, invece di prevedere valori su tutta la retta reale $\mathbb R$, il modello produce probabilità comprese tra 0 e 1 utilizzando la **funzione sigmoide**: $$\sigma(z) = \frac 1 {1 + e^{-z}}$$Dove:
![[Pasted image 20250315154732.png]]
- $z = \mathbb W^T \mathbb X$ è il prodotto scalare tra il vettore die pesi $\mathbb W$ e il vettore delle caratteristiche $\mathbb X$.
Questa funzione ha le seguenti proprietà:
- Quando $z \rightarrow + \infty$, la sigmoide tende a 1.
- Quando $z \rightarrow -\infty$, la sigmoide a 0.
- Quando $z = 0$, la sigmoide restituisce **0.5**, indicando massima incertezza sulla classificazione.
#### Interpretazione geometrica della regressione logistica
![[Pasted image 20250315154749.png]]
Nella regressione logistica, il valore di $\mathbb W^T \mathbb X$ ci dice **dove si trova il punto rispetto all'iperpiano di separazione**.
- Se $\mathbb W^T \mathbb X > 0$, il punto è **sopra l’iperpiano** e ha maggiore probabilità di appartenere alla classe 1.
- Se $\mathbb W^T \mathbb X < 0$, il punto è **sotto l’iperpiano** e ha maggiore probabilità di appartenere alla classe 0.
- Se $\mathbb W^T \mathbb X \approx 0$, significa che il punto è **vicino all’iperpiano** e quindi il modello è più incerto sulla classificazione (probabilità vicina a **0.5**).
Più il valore di $\mathbb W^T \mathbb X$ è lontano da 0, più il modello è sicuro della sua previsione.
##### Dalla regressione lineare alla regressione logistica
![[Pasted image 20250315155118.png]]
Nella regressione lineare, abbiamo cercato di modellare una funzione continua su tutta $\mathbb R$, mentre nella regressione logistica **vogliamo ottenere un valore compreso tra 0 e 1**.
Per farlo, utilizziamo la funzione sigmoide per trasformare il valore $\mathbb W^T \mathbb X$ in una probabilità: $$P(Y = 1 | X) = \frac 1 {1 + e^{-\mathbb W^T \mathbb X}}$$Questa trasformazione permette di adattare un modello lineare a un problema di classificazione, mantenendo la capacità di quantificare l’incertezza nelle predizioni.
![[Pasted image 20250315155134.png]]
###### Vantaggi della regressione logistica
✅ **Fornisce probabilità invece di decisioni rigide**, permettendo di gestire classificazioni incerte.  
✅ **Può essere utilizzata con separatori lineari**, garantendo efficienza computazionale.  
✅ **È interpretabile**, poiché il valore della sigmoide rappresenta direttamente la probabilità di appartenenza a una classe.

[^1]: La rappresentazione a spazio tridimensionale è ancora possibile (con due regressioni), diventando geometricamente impossibile a 3 o più regressori

[^2]: NB. nella funzione della slide $h(x_{i})$ corrisponde al valore reale della variabile dipendente, mentre $y_{i}$ rappresenta il valore predetto dal modello

[^3]: Nella slide i due termini nella sottrazione sono invertiti, il risultato (essendo l'argomento della sommatoria elevato al quadrato) sarà sempre uguale 

[^4]: Si ricordi che la funzione di errore è definita come: $L = \frac 1 {2m} \sum_{i = 1}^m(Y_i - \hat Y_i)^2$ 

[^5]: Si noti che nella slide si ha il segno **meno** dietro il simbolo $\eta$, questo è dovuto allo scambio dei termini della sottrazione.

[^6]: Il termine da minimizzare ricordiamo essere vettore dei pesi $\mathbb w$, quindi, un qualsiasi coefficiente posto non influisce sul valore assoluto del singolo peso $w$.

[^7]: https://it.wikipedia.org/wiki/Pseudo-inversa
