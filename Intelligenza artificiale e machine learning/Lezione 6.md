#progetto_machine_learning 
# Introduzione al machine learning e alla regressione lineare
In questa lezione, lavoreremo con un dataset che ci aiuterà a comprendere meglio il concetto di regressione lineare. Il codice che utilizzeremo è disponibile in una cartella condivisa, quindi, se non l'avete ancora fatto, vi consiglio di scaricarlo e organizzarlo correttamente sul vostro ambiente di lavoro, preferibilmente all'interno di una cartella su Google Drive, così da poterlo richiamare facilmente anche in futuro.
Per garantire la compatibilità tra tutti gli studenti e ridurre al minimo i problemi tecnici legati alle librerie, utilizzeremo Google Colab. Questo ambiente ci permette di lavorare con le stesse versioni delle librerie e di evitare possibili conflitti che potrebbero sorgere in altri ambienti.
## Librerie utilizzate
Le librerie che useremo oggi sono già state introdotte nelle lezioni precedenti, ma oggi approfondiremo il loro utilizzo. In particolare, ci concentreremo sulla sotto-libreria di `scikit-learn` che gestisce i modelli lineari, come la regressione lineare e la regressione logistica.
Per prima cosa, dobbiamo assicurarci che le librerie siano installate e funzionanti. Se non l’avete già fatto, scaricate il dataset necessario, che useremo per l’analisi.
# Dataset e problema della regressione lineare
Utilizzeremo lo stesso dataset della lezione precedente, in cui era presente una relazione tra altezza e peso degli individui. Nella scorsa lezione, lo abbiamo usato per un problema di classificazione, distinguendo tra due classi: adulti e bambini.
Questa volta, invece, useremo il dataset per un problema di **regressione lineare**. In particolare, ci concentreremo solo sulla classe degli adulti e analizzeremo la relazione tra l'altezza (variabile indipendente $X$) e il peso (variabile dipendente $Y$). 
Poiché stiamo considerando una sola variabile indipendente, il problema rientra nella **regressione lineare semplice**, il caso più basilare della regressione lineare. In generale, una regressione lineare semplice può essere rappresentata dalla seguente equazione: $$Y = mX + q$$
Dove:
- $Y$ è la variabile dipendente (peso)
- $X$ è la variabile indipendente (altezza)
- $m$ è il coefficiente angolare della retta (quanto varia il peso al variare dell'altezza)
- $q$ è l'intercetta (il valore di $Y$ quando $X = 0$)
Il nostro obiettivo sarà trovare i valori di $m$ e $q$ che meglio descrivono la relazione tra altezza e peso.
## Descrizione del dataset
Il dataset è composto da **1034 elementi**, ognuno rappresentante una persona adulta con due attributi principali:
- $X$ **(altezza in cm)**: la nostra variabile indipendente o regressore,
- $Y$ **(peso in kg)**: la variabile di output o target, che vogliamo prevedere.
Il nostro scopo è trovare una funzione matematica che descriva il peso di un individuo in base alla sua altezza.
## Metodi per la regressione lineare
Abbiamo già visto due metodi principali per risolvere il problema della regressione lineare:
1. **Soluzione Analitica** (detta anche "formula chiusa"), che utilizza la formula derivata dall'ottimizzazione dell'errore quadratico medio.
2. **Metodo Numerico** basato su algoritmi iterativi, come la discesa del gradiente, per trovare i parametri ottimali.
In `scikit-learn`, possiamo implementare la regressione lineare utilizzando la classe `LinearRegression`. Il comando per richiamarla è: 
```python
from sklearn.linear_model import LinearRegression

modello = LinearRegression()
```
Una volta inizializzato il modello, possiamo addestrarlo sui nostri dati utilizzando il metodo `.fit()`, che gli permette di apprendere la relazione tra altezza e peso:
```python
modello.fit(X_train, Y_train)
```
Dopo aver addestrato il modello, possiamo utilizzarlo per fare previsioni su nuovi dati con il metodo `.predict()`, che applica la funzione appresa per stimare il peso in base all’altezza:
```python
predizioni = modello.predict(X_test)
```
### Fasi del machine learning
Nel **Machine Learning**, il processo si divide generalmente in due fasi:
1. **Fase di Addestramento**:
    - Si forniscono al modello i dati storici (input $X$ e output $Y$), affinché apprenda la relazione tra di essi.
    - In questa fase, il modello ottimizza i parametri per minimizzare l'errore.
2. **Fase di Inferenza**:
    - Una volta addestrato, il modello può essere utilizzato per prevedere i valori di $Y$ su nuovi dati $X$ mai visti prima.
Il metodo `.fit()` si occupa proprio della fase di addestramento, mentre `.predict()` viene usato nella fase di inferenza
## Addestramento e inferenza nella regressione lineare
### Introduzione al metodo `.fit()`
In ogni metodo di apprendimento automatico, il comando `.fit()` è fondamentale, poiché permette di addestrare il modello. Anche se ciascun modello può avere parametri specifici personalizzabili, il concetto di base rimane invariato: bisogna fornire i dati di addestramento affinché il modello possa apprendere la relazione tra le variabili indipendenti (input) e la variabile dipendente (output).
Nel nostro caso, stiamo addestrando un modello di regressione lineare utilizzando: 
- $X$: altezza degli individui, che è la variabile indipendente (regressore)
- $Y$: il peso degli individui, che è la variabile da predire (output)
All'interno del modello, il metodo `.fit()` implementa automaticamente il processo di ottimizzazione basato sulla **discesa del gradiente**. Questo significa che il modello cerca di minimizzare l'errore quadratico medio ($\text{MSE}$) per trovare la migliore retta che rappresenta la relazione tra le due variabili.
### Calcolo dei coefficienti della regressione lineare
Dopo l’addestramento, il modello genera una **retta di regressione**, essendo un caso di regressione monodimensionale. L’equazione della retta segue la forma: $$Y = mX + q$$Dove:
- $m$ è il coefficiente angolare (quando varia $Y$ al variare di $X$)
- $q$ è l'intercetta, ovvero il valore di $Y$ quando $X = 0$
In `scikit-learn`, questi coefficienti vengono salvati automaticamente nei seguenti attributi del modello:
- `reg.coef_`: contiene il valore di mmm (coefficiente angolare),
- `reg.intercept_`: contiene il valore di $q$ (intercetta).
Possiamo visualizzarli nel nostro codice con:
```python
print("Coefficiente angolare (m):", reg.coef_)
print("Intercetta (q):", reg.intercept_)
```
#### Rappresentazione grafica della regressione
Dopo aver addestrato il modello, possiamo visualizzare i risultati graficamente. Nel grafico risultante, avremo:
- I **punti dati** (rappresentati con `.`) che indicano i valori reali del dataset.
- La **retta di regressione** (rappresentata con `-`) che mostra la relazione appresa dal modello.
In Python, possiamo ottenere questa visualizzazione con `matplotlib`:
```python
import matplotlib.pyplot as plt

# Scatter plot dei dati reali
plt.scatter(X, Y, marker='.', label="Dati reali")

# Disegno della retta di regressione
plt.plot(X, reg.predict(X), linestyle='-', color='red', label="Regressione lineare")

# Aggiunta etichette
plt.xlabel("Altezza (cm)")
plt.ylabel("Peso (kg)")
plt.legend()
plt.show()
```
La funzione `.predict()` viene utilizzata per generare i valori stimati dal modello, tracciando la retta appresa.
#### Utilizzo del modello per le previsioni
Dopo l’addestramento, possiamo usare il nostro modello per predire il peso di nuovi individui conoscendo solo la loro altezza. Questo processo è chiamato **fase di inferenza**, ed è gestito dal comando `.predict()`.
Ad esempio, supponiamo di avere tre nuove altezze per le quali vogliamo stimare il peso:
```python
nuove_altezze = [[160], [175], [190]]
pesi_predetti = reg.predict(nuove_altezze)

print("Pesi predetti:", pesi_predetti)
```
Il metodo `.predict()` applica semplicemente la formula appresa dal modello: $$Y = mX + q$$e restituisce il peso stimato per ogni altezza fornita.
#### Trasparenza dei modelli di regressione rispetto le reti neurali
Un aspetto importante da sottolineare è che i modelli di regressione lineare offrono un’equazione chiara e interpretabile. Ad esempio, se il modello ha ottenuto la formula: $$Y = 0.57X - 41$$possiamo immediatamente comprendere come l'altezza influisca sul peso. Questa trasparenza è una caratteristica distintiva dei modelli di regressione e di altri metodi statistici più semplici.
Tuttavia, con modelli più complessi come le **reti neurali**, questa interpretabilità viene persa. Le reti neurali sono estremamente potenti e spesso offrono prestazioni migliori in scenari complessi, ma il loro funzionamento interno è meno comprensibile, rendendo difficile ottenere una formula chiara come nel caso della regressione lineare.
Nelle prossime lezioni, vedremo come lavorare con modelli più avanzati e come la presenza di più regressori influenzi l'interpretabilità del modello.
### Metodi alternativi per la regressione lineare e normalizzazione dei dati
#### Confronto tra le diverse soluzioni della regressione lineare
Nella lezione precedente, abbiamo visto che la regressione lineare può essere risolta in modo analitico, ottenendo una formula esplicita che descrive la relazione tra le variabili. Oggi confronteremo diverse modalità per ottenere la stessa soluzione, dimostrando che il risultato rimane invariato indipendentemente dal metodo scelto.
Uno dei metodi per calcolare la regressione lineare utilizza l'inversa della matrice. In particolare, possiamo esprimere la soluzione nella forma: $$\theta = (X^TX)^{-1}X^TY$$Dove:
- $X$ è la matrice dei dati in input
- $Y$ è il vettore delle osservazioni (output)
- $\theta$ contiene i coefficienti della regressione lineare
Possiamo calcolare questa soluzione in Python utilizzando NumPy:

```python
import numpy as np

theta = np.linalg.pinv(X.T @ X) @ X.T @ Y
```
Se confrontiamo questi valori con quelli ottenuti in precedenza utilizzando `scikit-learn`, vedremo che i coefficienti risultano esattamente gli stessi.
#### Regressione polinomiale e il metodo `polyfit`
Oltre alla regressione lineare standard, esiste un altro metodo per calcolare la regressione utilizzando la **regressione polinomiale**. In particolare, se utilizziamo un polinomio di **grado 1**, il risultato sarà equivalente alla regressione lineare.
Possiamo sfruttare la funzione `polyfit` di NumPy, che permette di ottenere i coefficienti della regressione polinomiale in un'unica riga di codice:
```
coeff = np.polyfit(X.flatten(), Y, deg=1)
```
Dove:
- `deg=1` indica che stiamo eseguendo una regressione **lineare**.
- Il risultato `coeff` conterrà i coefficienti della retta di regressione.
Anche in questo caso, i valori ottenuti coincidono con quelli derivati dagli altri metodi. Questo dimostra che esistono diverse strade per ottenere la stessa soluzione e che possiamo scegliere il metodo più conveniente a seconda delle necessità.
### Importanza della normalizzazione dei dati
Un aspetto cruciale nel Machine Learning è la **normalizzazione dei dati**. Il dataset che stiamo analizzando contiene informazioni socio-economiche su diverse regioni italiane, tra cui:
- Spese mensili totali,
- Spese alimentari,
- Rapporto tra spese alimentari e spese totali,
- Indice di distribuzione della ricchezza,
- Tasso di mortalità.
Questi valori sono già stati **normalizzati**, il che significa che sono stati trasformati in modo da avere una distribuzione più uniforme.
#### Cos'è la normalizzazione
La normalizzazione consiste nel trasformare i dati affinché abbiano caratteristiche omogenee e comparabili tra loro. Esistono diversi metodi di normalizzazione, uno dei più comuni è: $$X' = \frac {X - \mu}{\sigma}$$Dove:
- $X'$ è il valore normalizzato
- $\mu$ è la media dell'attributo
- $\sigma$ è la deviazione standard
Questo processo assicura che i dati abbiano una **media pari a zero** e una **varianza unitaria**, facilitando il confronto tra variabili con scale molto diverse.
#### Perchè la normalizzazione è necessaria
Se i dati originali fossero espressi in unità molto diverse, il modello di Machine Learning potrebbe attribuire più importanza a certe variabili solo a causa della loro scala numerica. Ad esempio:
- Se l’altezza fosse espressa in **centimetri**, i valori andrebbero da circa **150 a 200**.
- Se il peso fosse espresso in **tonnellate**, i valori sarebbero nell’ordine di **0.05 - 0.1**.
Senza normalizzazione, il modello potrebbe considerare l’altezza molto più importante del peso, solo perché i suoi valori sono numericamente più grandi.
Normalizzando i dati, invece, rendiamo tutte le variabili confrontabili e miglioriamo la stabilità del modello.
#### Normalizzazione per omogeneizzare le variabili
La normalizzazione dei dati è una tecnica fondamentale nel Machine Learning per rendere omogenee le scale delle diverse variabili. Nel metodo di normalizzazione più comune, chiamato **standardizzazione**, si trasforma ogni valore sottraendo la media e dividendo per la deviazione standard: $$X' = \frac {X - \mu}{\sigma}$$Dove:
- $X'$ è il valore normalizzato
- $\mu$ è la media dell'attributo
- $\sigma$ è la deviazione standard
Questa tecnica garantisce che i dati abbiano una **media pari a zero** e una **varianza unitaria**, facilitando il confronto tra variabili di scale diverse.
#### Esempio di normalizzazione con immagini
Se avete già lavorato con immagini, saprete che esse vengono rappresentate come matrici di pixel con valori compresi tra **0 e 255**. In alcuni contesti, è utile trasformare questi valori in un intervallo compreso tra **0 e 1**. Questa normalizzazione può essere ottenuta semplicemente dividendo per 255: $$X' = \frac X {255}$$Questa tecnica viene spesso utilizzata nei modelli di deep learning per migliorare l'efficienza e la stabilità numerica del training.
#### Problema di regressione con dati socio-economici
Abbiamo un dataset contenente informazioni socio-economiche su **20 regioni italiane**, con **5 attributi principali**. L'obiettivo è costruire un modello di regressione che ci permetta di **predire un attributo** a partire dagli altri quattro.
Ad esempio, potremmo voler predire il **tasso di disoccupazione** utilizzando le altre quattro variabili come **regressori**.
#### Divisione del dataset in training e test set
Per valutare la qualità del modello, dividiamo i dati in:
- **Training Set**: usato per addestrare il modello.
- **Test Set**: usato per valutare le sue prestazioni su dati mai visti prima.
Nel nostro caso, scegliamo di **rimuovere due regioni** dal training set e usarle come test set. Supponiamo di eliminare le regioni **5 e 16**:
- **Training Set**: tutte le regioni tranne la 5 e la 16.
- **Test Set**: solo le regioni 5 e 16.
Possiamo effettuare questa separazione in Python:
```python
# Creiamo il training set rimuovendo le righe 5 e 16
X_train = np.delete(X, [5, 16], axis=0)
y_train = np.delete(y, [5, 16], axis=0)

# Creiamo il test set selezionando solo le righe 5 e 16
X_test = X[[5, 16], :]
y_test = y[[5, 16]]
```
Tuttavia, avere un test set con **solo due regioni** può essere problematico. Più il test set è piccolo, meno possiamo fidarci delle prestazioni del modello, poiché l'errore calcolato su pochi esempi potrebbe non essere rappresentativo dell'errore generale del modello.
Se testiamo il modello su **4, 5 o più regioni**, il risultato sarà più affidabile. In generale, è consigliabile **avere un test set più grande**, ma nel nostro caso siamo limitati dal numero ridotto di dati disponibili.
#### Calcolo dei coefficienti della regressione
Ora possiamo addestrare il modello utilizzando `scikit-learn`:
```python
from sklearn.linear_model import LinearRegression

# Creazione del modello
modello = LinearRegression()

# Addestramento sui dati di training
modello.fit(X_train, y_train)

# Stampa dei coefficienti
print("Coefficiente angolare (m):", modello.coef_)
print("Intercetta (q):", modello.intercept_)
```
I coefficienti ottenuti descrivono l’importanza di ogni variabile indipendente nel predire il tasso di disoccupazione. In particolare, il modello segue la forma: $$Y = m_1X_{1} + m_{2}X_{2} + m_{3}X_{3} + m_{4}X_{4} + q$$Dove:
- $X_{1}, X_{2}, X_{3}, X_{4}$ sono gli attributi scelti come regressori.
- $m_{1}, m_{2}, m_{3}, m_{4}$ sono i coefficienti che indicano quanto ogni attributo influisce sulla predizione del tasso di disoccupazione. 
- $q$ è l'intercetta
##### Interpretazione dei coefficienti
I coefficienti ottenuti rappresentano il **peso** di ogni variabile nel modello. Ad esempio, se otteniamo i seguenti valori: $$m_{1} = -0.02, \quad m_{2} = 0.5, \quad m_{3} = 0.1, \quad m_{4} = 0.3$$significa che:
- Il primo attributo ha un **effetto negativo** sulla disoccupazione (maggiore è il suo valore, minore è la disoccupazione).
- Il secondo e il quarto attributo hanno un **effetto positivo** (aumentano la disoccupazione).
- Il terzo attributo ha un effetto negativo, ma più debole.
L’intercetta $q$ indica il valore della disoccupazione quando tutti gli altri fattori sono **zero**.
#### Moltiplicazione degli attributi con i coefficienti
In un modello di regressione lineare, ogni attributo del dataset viene moltiplicato per un coefficiente specifico. Questo coefficiente indica quanto quell'attributo influisce sul valore della variabile dipendente.
Ad esempio, se nel nostro modello abbiamo: $$Y = m_1X_{1} + m_{2}X_{2} + m_{3}X_{3} + m_{4}X_{4} + q$$Allora:
- $m_{1}$ si moltiplica per il primo attributo $X_{1}$ (ad esempio, **posti letto negli ospedali**)
- $m_{2}$ per il secondo attributo $X_{2}$ (**spese sanitarie**)
- $m_{3}$ per il terzo attributo $X_{3}$ (**spese totali**)
- $m_{4}$ per il quarto attributo $X_{4}$ (**rapporto tra spese alimentari e totali**).
L'intercetta $q$ (o **bias**) è l’unico valore che non si associa a nessun attributo specifico, ma rappresenta un valore costante del modello.
#### Interpretazione del segno dei coefficienti
Il **segno** dei coefficienti ci aiuta a capire se un attributo ha un impatto positivo o negativo sulla variabile dipendente.
- Se il coefficiente è **negativo**, significa che all’aumentare di quell’attributo, la variabile di output **diminuisce** (correlazione inversa).
- Se il coefficiente è **positivo**, significa che all’aumentare dell’attributo, la variabile di output **aumenta** (correlazione diretta).
Ad esempio, supponiamo che il modello abbia il coefficiente dei **posti letto negli ospedali** pari a **-0.22**. Se inizialmente ci sono **10 posti letto**, il contributo di questo attributo alla previsione della disoccupazione sarà: $$10 \times (-0.22) = -2.2$$Se raddoppiamo i posti letto a 20, il contributo diventerà: $$20 \times (-0.22) = -4.4$$Questo significa che un aumento dei posti letto è associato a una riduzione della disoccupazione secondo il modello.
#### Strategie per intervenire sulla variabile dipendente
Se il nostro obiettivo è **ridurre il tasso di disoccupazione**, dobbiamo agire sugli attributi tenendo conto dei loro coefficienti:
- Se un attributo ha un coefficiente **negativo**, dovremmo cercare di **aumentarlo**.
- Se un attributo ha un coefficiente **positivo**, dovremmo cercare di **ridurlo**.
Ad esempio, se i coefficienti sono: $$m_{1} = -0.22, \quad m_{2} = -0.15, \quad m_{3} = 0.30, \quad m_{4} = -0.10$$allora, per ridurre la disoccupazione, dovremmo **aumentare** gli attributi 1, 2 e 4 (che hanno coefficienti negativi) e **ridurre** il terzo attributo (che ha un coefficiente positivo).
##### Perchè abbiamo 4 coefficienti se il dataset contiene 5 attributi
Abbiamo iniziato con 5 attributi, ma ne utilizziamo solo 4 nei regressori. Il motivo è che **uno di questi attributi è stato scelto come variabile da predire**.
Nel nostro caso, la variabile da predire è il **tasso di disoccupazione**, quindi rimangono solo 4 attributi indipendenti.
Inoltre, il modello include un parametro **intercetta $q$** che rappresenta un valore fisso. Questo è utile perché ci permette di modellare una retta che **non passa necessariamente per l’origine** del grafico.
#### Ruolo dell'intercetta nella regressione
L’intercetta (bias) è un termine importante nei modelli di regressione. In un caso unidimensionale, la funzione avrebbe la forma: $$Y = mX + q$$Se $q = 0$, allora il modello assume che la relazione passi per l’origine del sistema di assi cartesiani ($X = 0, Y = 0$). Questo però **non è sempre corretto**.
In uno spazio multidimensionale, la formula diventa: $$Y = W^TX + q$$Dove $W$ è il vettore dei coefficienti e $X$ è il vettore degli attributi. Aggiungere l’intercetta significa non vincolare il modello a passare per l’origine, permettendo una maggiore flessibilità nella predizione.
### Valutazione della regressione: errore quadratico medio e varianza spiegata
#### Importanza dell'iperpiano separatore
Nella regressione lineare, l’**iperpiano separatore** è un concetto chiave perché ci permette di interpretare l’importanza di ciascun attributo nel modello. Questo iperpiano definisce la relazione tra le variabili indipendenti e la variabile di output, consentendo di comprendere quali attributi influiscono maggiormente sulla predizione.
Tuttavia, nei modelli più avanzati, come le **reti neurali**, questa interpretazione diretta tende a scomparire. Questi modelli spesso offrono prestazioni migliori, ma il loro comportamento è meno interpretabile, rendendo più difficile comprendere esattamente come le variabili di input influenzino il risultato.
#### Calcolo dell'errore e della varianza spiegata
Dopo aver addestrato il modello, dobbiamo valutarne l’accuratezza. Il primo passo è confrontare i valori **predetti** dal modello con i valori **reali** del test set.
##### Errore quadratico medio (MSE - Mean squared error)
L'**Errore Quadratico Medio (MSE)** è una delle metriche più utilizzate per valutare le prestazioni della regressione e si calcola come: $$\text{MSE} = \frac{1}{n} \sum_{i = 1}^n(Y_{reale, i} - Y_{predetto, i})^2$$Dove:
- $Y_{reale, i}$ è il valore effettivo della variabile target
- $Y_{predetto, i}$ è il valore stimato dal modello
- $n$ è il numero di osservazioni nel test set
In Python, possiamo calcolare l'MSE con `scikit-learn`:
```python
from sklearn.metrics import mean_squared_error

mse = mean_squared_error(y_test, y_pred)
print("Errore Quadratico Medio (MSE):", mse)
```
#### Varianza spiegata ($R^2$)
Un’altra metrica importante per valutare il modello è la **varianza spiegata**, anche nota come **coefficiente di determinazione** ($R^2$). Questa misura indica quanto bene il modello riesce a spiegare la variabilità della variabile target.
La formula è: $$R^2 = 1- \frac{\text{Varianza degli errori}}{\text{Varianza della variabile target}}$$Se il valore di $R^2$ è vicino a **1**, significa che il modello spiega bene la variabilità della variabile target. Se invece è vicino a **0**, significa che il modello non è in grado di catturare la relazione tra gli attributi e la variabile di output.
In Python, possiamo calcolarlo con:
```python
from sklearn.metrics import r2_score

r2 = r2_score(y_test, y_pred)
print("Varianza Spiegata (R^2):", r2)
```
Se, ad esempio, otteniamo un valore $R^2 = 0.32$, significa che il modello spiega solo il **32% della varianza** della variabile target, il che indica che potrebbe essere migliorato.
##### Quando usare l'MSE e quando l'$R^2$
L’**MSE** è utile quando abbiamo i valori reali della variabile target nel test set, mentre l’**$R^2$** è utile quando vogliamo capire **quanto** il nostro modello sia in grado di spiegare la variabilità della variabile target.
Se il **test set non contiene i valori reali**, l’MSE non può essere calcolato, mentre $R^2$ può ancora fornire informazioni utili.
#### Effetto dell'aggiunta o rimozione di variabili indipendenti
Un esperimento interessante è osservare come cambia il valore di **$R^2$** quando aggiungiamo o rimuoviamo regressori.
1. **Se aggiungiamo variabili rilevanti**, il valore di $R^2$ **aumenta**, perché il modello è in grado di spiegare meglio la variabilità della variabile target.
2. **Se aggiungiamo variabili irrilevanti**, $R^2$ può rimanere invariato o addirittura peggiorare, perché il modello potrebbe diventare più complesso senza un reale beneficio.
Possiamo testarlo eliminando una variabile dal dataset e ricalcolando $R^2$
```python
# Creiamo un nuovo dataset senza una variabile
X_train_reduced = np.delete(X_train, 2, axis=1)  # Elimina la terza colonna
X_test_reduced = np.delete(X_test, 2, axis=1)

# Riadattiamo il modello
modello.fit(X_train_reduced, y_train)
y_pred_reduced = modello.predict(X_test_reduced)

# Ricalcoliamo R^2
r2_reduced = r2_score(y_test, y_pred_reduced)
print("Nuovo R^2 dopo la rimozione di una variabile:", r2_reduced)
```
Se il nuovo valore di $R^2$ è **più basso**, significa che la variabile eliminata era importante per la predizione.
### Selezione delle variabili e semplicità del modello
#### Riduzione del numero di attributi
Nel nostro esperimento, abbiamo provato a predire la **colonna 3** prima utilizzando tutte e **4 le altre colonne**, e poi rimuovendo un attributo e utilizzando solo le **colonne 1, 2 e 5**.
Il risultato è stato un cambiamento minimo nella **varianza spiegata**: $$R_{\text{iniziale}}^2 = 0.94999 \quad \rightarrow \quad R_{\text{ridotto}}^2 = 0.9496$$Questo significa che, eliminando un attributo, il modello ha perso pochissima capacità predittiva.
#### Quale modello è prevedibile
Se dovessimo scegliere tra i due modelli, istintivamente potremmo pensare che quello con la **varianza spiegata più alta** sia sempre meglio. Tuttavia, la realtà è più complessa.
Supponiamo di dover scegliere tra:
1. Un **modello con 10.000 attributi** e varianza spiegata **0.95001**.
2. Un **modello con solo 3 attributi** e varianza spiegata **0.9499**.
In questo caso, il secondo modello è **preferibile**, perché:
- Ha **meno attributi**, quindi è più facile da interpretare e gestire.
- Ha una **varianza spiegata molto simile**, quindi la perdita di accuratezza è trascurabile.
- È **più efficiente** dal punto di vista computazionale.
#### Impatti nella pratica: quando ridurre gli attributi
Immaginiamo di essere **governatori regionali** e dover decidere su quali variabili intervenire per migliorare una certa condizione economica o sociale.
Se l’attributo che abbiamo eliminato era **difficile o costoso da modificare**, allora la scelta del modello con meno variabili diventa ancora più vantaggiosa.
Ad esempio, se l’attributo rimosso fosse qualcosa di **costoso da influenzare** (come un grande investimento infrastrutturale), allora sarebbe preferibile un modello che ne faccia a meno senza perdere troppa accuratezza.
#### Modelli semplici vs. complessi
I **modelli più semplici** hanno diversi vantaggi:
- **Migliore interpretabilità**: È più facile capire quali fattori influenzano l'output.
- **Maggiore affidabilità**: Meno variabili riducono il rischio di overfitting.
- **Migliore gestione**: Un numero minore di attributi semplifica il lavoro di chi deve prendere decisioni basate sul modello.
Quindi, **gli utenti finali** tendono a preferire modelli più semplici, anche a discapito di una minima perdita di accuratezza.
# Regressione polinomiale e bilanciamento tra accuratezza ed overfitting
## Regressione polinomiale
La regressione polinomiale è un'estensione della regressione lineare, in cui il modello include termini polinomiali per catturare relazioni più complesse tra le variabili.
Nel nostro esperimento, abbiamo testato tre modelli di regressione polinomiale con gradi diversi:
- **Grado 1** (Regressione Lineare)
- **Grado 5**
- **Grado 25**
L’obiettivo è analizzare come il grado del polinomio influenzi l’errore del modello e la sua capacità di generalizzare su nuovi dati.
## Errore empirico vs. capacità di generalizzazione
Abbiamo valutato i modelli calcolando due tipi di errore:
1. **Errore empirico**: misura quanto il modello si adatta ai dati di training.
2. **Errore di generalizzazione**: misura quanto il modello si adatta ai dati di test.
### Quale modello ha l'errore empirico più basso
Il **modello di grado 25** ha l’errore empirico più basso, poiché è in grado di adattarsi perfettamente ai dati di training.
### Quale modello ha la migliore capacità di generalizzazione
Il **modello di grado 1** (regressione lineare) ha la migliore generalizzazione, poiché non si adatta troppo ai dettagli specifici del training set e riesce a fare previsioni più stabili su nuovi dati.
**Conclusione:**
- **Modelli con gradi alti** (es. 25) tendono a **overfittare** i dati di training, adattandosi eccessivamente ai punti e catturando anche il rumore casuale.
- **Modelli con gradi bassi** (es. 1) generalizzano meglio ma possono risultare troppo semplicistici.
- **Modelli intermedi** (es. grado 5) spesso rappresentano un buon compromesso tra accuratezza e generalizzazione.
## Esempio numerico e overfitting
Durante l’esperimento, abbiamo visto che il **grado 5** ha ottenuto il miglior equilibrio tra errore empirico e generalizzazione.
Quando abbiamo analizzato il **grado 25**, il polinomio si è adattato perfettamente ai dati di training, ma con un effetto negativo: **overfitting**.
### Cos'è l'overfitting
L’overfitting si verifica quando un modello si adatta troppo ai dati di training, includendo anche dettagli e rumore che non sono generalizzabili. Di conseguenza, il modello ha **un errore molto basso sul training set**, ma **un errore elevato sul test set**.

|Grado del Polinomio|Errore Empirico (Training Set)|Errore di Generalizzazione (Test Set)|
|---|---|---|
|**1 (Lineare)**|Alto|**Basso (migliore generalizzazione)**|
|**5**|Medio|**Equilibrato**|
|**25**|**Molto Basso**|**Molto Alto (overfitting)**|
L’esperimento ha dimostrato che **scegliere il giusto grado del polinomio è essenziale per evitare overfitting**.
- Un **modello troppo semplice** (grado 1) può sottostimare la relazione tra le variabili (**underfitting**).
- Un **modello troppo complesso** (grado 25) si adatta perfettamente ai dati di training ma perde capacità di generalizzazione (**overfitting**).
- Un **modello con grado intermedio** (grado 5) tende a bilanciare bene accuratezza e generalizzazione.
Nel Machine Learning, è fondamentale trovare il giusto **compromesso** tra complessità e capacità di generalizzazione per ottenere un modello robusto ed efficace.
#### Bilanciamento tra accuratezza e generalizzazione nella regressione polinomiale
Abbiamo analizzato come il grado del polinomio influisca sulla qualità del modello. Abbiamo visto che:
- Un **modello di grado 1** è troppo semplice e non cattura la complessità dei dati (**underfitting**).
- Un **modello di grado 25** si adatta perfettamente ai dati di training, ma ha difficoltà a generalizzare su nuovi dati (**overfitting**).
- Un **modello intermedio** (ad esempio, grado 5) rappresenta un buon compromesso tra accuratezza e capacità di generalizzazione.
Questa dinamica può essere osservata nel **grafico dell'errore**, che mostra come l'errore sui dati di training diminuisca all’aumentare del grado del polinomio, mentre l’errore sui dati di test inizialmente diminuisce, ma poi torna ad aumentare a causa dell’overfitting.
### Dalla regressione alla classificazione
Dopo aver esplorato la regressione polinomiale, ci spostiamo su un altro concetto fondamentale del Machine Learning: **la classificazione logistica**.
#### Cos'è la classificazione logistica
La regressione logistica è un modello utilizzato per problemi di **classificazione**, in cui l’obiettivo è assegnare un’osservazione a una delle **due classi** disponibili.
A differenza della regressione lineare, che fornisce un output numerico continuo, la **regressione logistica** utilizza la **funzione sigmoide** per trasformare i risultati in probabilità comprese tra 0 e 1: $$P(Y = 1 | X) = \frac 1 {1 + e^{-(W^TX+b)}}$$Dove:
- $W$ è il vettore dei coefficienti
- $X$ è il vettore degli attributi
- $b$ è l'intercetta
- $e$ è la base del logaritmo naturale.
#### Interpretazione della decisione nella classificazione logistica
Quando un modello di regressione logistica è addestrato, i **coefficienti** determinano l’importanza di ciascun attributo nella decisione finale.
- Se un coefficiente è **positivo**, significa che un valore più alto dell'attributo **aumenta la probabilità** di appartenere a una determinata classe.
- Se un coefficiente è **negativo**, significa che un valore più alto dell'attributo **diminuisce la probabilità** di appartenere a quella classe.
Ad esempio, se stiamo classificando il rischio di default di un cliente di una banca, un modello potrebbe dire che:
- **Maggiore reddito** → **minore probabilità di default** (coefficiente negativo).
- **Maggiori debiti** → **maggiore probabilità di default** (coefficiente positivo).
##### Confini di decisione e interpretabilità
La regressione logistica separa le due classi tracciando un **iperpiano di separazione**, che può essere rappresentato graficamente per problemi bidimensionali.
Se i dati sono **lineari**, il confine sarà una **retta**. Se i dati sono **non lineari**, la regressione logistica potrebbe non essere sufficiente, e sarà necessario ricorrere a modelli più complessi come le **reti neurali** o il **Support Vector Machine (SVM) con kernel non lineari**.

