> **NB, in questa cartella saranno contenuti i codici commentati da Michele De Rose, commentando ogni singolo parametro e funzione**

# Linear classifier
## Importazione del drive
```python
from google.colab import drive
drive.mount('/content/drive')
import os
os.chdir("/content/drive/MyDrive/Esercitazioni_AIML")
```
Questa funzione serve unicamente a collegare al servizio di cloud il tuo drive (`drive.mount('/content/drive')`) dove sarà presente la cartella "esercitazioni_AIML", settando qui la root del percorso (`os.chdir("/content/drive/MyDrive/Esercitazioni_AIML")`)
## Importazione dei moduli necessari al codice
```python
import numpy as np
import scipy
import sklearn
import sklearn.preprocessing
import sklearn.linear_model
import matplotlib
import matplotlib.pyplot as plt
```
Questi saranno i moduli principalmente utilizzati dove:
- **Numpy, scipy, sklearn** saranno utilizzati per le operazioni matematiche e rappresentazioni vettoriali
- **sklearn.preprocessing e sklearn.linear_model** saranno funzioni necessarie alla creazione del modello di classificazione lineare e al processamento dei dati per essere rappresentati
- **matplotlib**: libreria necessaria alla rappresentazione grafica dei dati
## Dichiarazione ed elaborazione delle variabili globali
### Test
```python
ds1 = np.genfromtxt('ds_altezzapeso.csv', delimiter=';')
ds2 = np.genfromtxt('ds_altezzapeso2.csv', delimiter=';')
ds = np.block([[ds1[:,:]], [ds2[:,:]]])
ds = sklearn.preprocessing.minmax_scale(ds) #NORMALIZZAZIONE
y = np.block([np.ones(len(ds1)), -1*np.ones(len(ds2))])
i = (y==1)
j = (y==-1)
plt.figure()
plt.title("Dataset")
plt.plot(ds[i,0],ds[i,1],'.',ds[j,0],ds[j,1],'.')
```
Per ogni singolo linguaggio di programmazione sequenziale è necessario prima di tutto la dichiarazione delle variabili globali; queste saranno:
- **ds1**: array NumPy generato dal dataset csv "altezzapeso1", dove ogni valore è diviso dall'altro attraverso il carattere ";" 
- **ds2**: array NumPy generato dal dataset csv "altezzapeso2", dove ogni valore è diviso dall'altro attraverso il carattere ";" 
- **ds** sarà creato da: 
	1. Dall'unione di tutti i valori contenuti in **ds1** e **ds2** attraverso la funzione "**block**"
	2. Normalizzato attraverso la funzione **minmax_scale**[^1]
- **y** sarà un array di integer (+1, -1), di lunghezza uguale alla somma delle singole lunghezze dei vettori ds1 e ds2
- **i** e **j** saranno invece vettori di booleani rispettivamente opposti fra loro. 
Il dataset standardizzato verrà disposto in grafico utilizzando la libreria matplotlib col comando "plot", dove i punti blu saranno rappresentati dai valori true per "i (ovvero tutti quelli contenuti nel dataset 1)".[^2] 
>**Importanza è come alcuni dei punti siano intersecati fra loro, rendendo il dataset _non linearmente separabile_**

![[Pasted image 20250322124232.png]]
### Separabilità lineare
```python
#PER AVERE SEPARABILITÀ LINEARE
i1 = ds1[:,1]<69
i2 = ds2[:,1]>71
ds = np.block([[ds1[i1,:]], [ds2[i2,:]]])
ds = sklearn.preprocessing.minmax_scale(ds) #NORMALIZZAZIONE
print(np.sum(i1))
y = np.block([np.ones(np.sum(i1)), -1*np.ones(np.sum(i2))])
i = (y==1)
j = (y==-1)
plt.figure()
plt.title("Dataset")
plt.plot(ds[i,0],ds[i,1],'.',ds[j,0],ds[j,1],'.')
```
Il codice sarà lo stesso di sopra (senza la dichiarazione delle variabili globali), solamente che verranno rimossi tutti quanti i punti che si intersecano fra loro, traslandoli poi con la seconda funzione "block"
- $i_{1}$ dice che verranno presi tutti i campioni con un peso minore di 69
- $i_{2}$ dice che verranno presi tutti i campioni con peso maggiore a 71
![[Pasted image 20250322125137.png]]
## Percettrone
```python
def perceptron(ds,y):
    (n,d) = ds.shape; # prende le dimensioni della matrice ds
    ds = sklearn.preprocessing.add_dummy_feature(ds); 
    w = np.zeros(d+1);# si crea un array di zeri di dimensione uguali agli attributi del dataset + 1
    learning_rate = 1;
    activation_function = np.sign # funzione di attivazione (in questo caso funzione segno)
    miss = np.where(y * np.dot(ds,w) <= 0)[0]; 
    while(len(miss)>0):
        i = miss[0];
        yt = activation_function(np.dot(ds[i,:],w));
        w = w + learning_rate*y[i]*ds[i,:];
        miss = np.where(y * np.dot(ds,w) <= 0)[0];
    return w;
#PERCEPTRON
w = perceptron(ds,y)
wp0 = -w[1]/w[2]
wp1 = -w[0]/w[2]
plt.figure()
plt.title("Perceptron")
plt.plot(ds[i,0],ds[i,1],'g.',ds[j,0],ds[j,1],'y.',ds[:,0],wp0*ds[:,0]+wp1,'-')
```
NB, di sopra vi è la funzione di **costruzione e allenamento del percettrone**, di sotto, invece, la chiamata della funzione e intestazione delle variabili. 
Gli argomenti della funzione "percepetron" sono:
- **DS**: il dataset di riferimento con cui vogliamo addestrare il percettrone. 
- **Y**: le etichette associate ai punti (si ricordi come il percettrone ha valori di +1 e -1, rispettivamente al di sopra e al di sotto della funzione soglia).
Il dataset verrà quindi reinizializzato usando la funzione `add_dummy_feature()`, quale aggiunge un padding (in default di 1) alla cornice del dataset. Questo è necessario per la funzione di di `np.dot()` (prodotto scalare).
Il vero allenamento del percettrone sarà però realizzato dal vettore "miss": `miss = np.where(y * np.dot(ds,w) <= 0)[0]`: il vettore sarà dato da tutti i punti che non rispetteranno la condizione di separabilità lineare, equivalente al vincolo: $y(\langle ds, w \rangle) \geq 0$, ovvero, il segno dell'etichetta deve essere concorde al punto considerato rispetto all'iperpiano di riferimento.
Finchè il vettore miss avrà un valore, i pesi dell'iperpiano che vogliamo creare cambieranno. Facciamo quindi un focus su questo blocco di codice:
```python
    while(len(miss)>0):
        i = miss[0];
        yt = activation_function(np.dot(ds[i,:],w));
        w = w + learning_rate*y[i]*ds[i,:];
        miss = np.where(y * np.dot(ds,w) <= 0)[0];
```
1. La variabile **i** rappresenta il primo valore del vettore **miss**
2. **yt** è il vettore derivante dalla funzione segno, iterata su tutti quanti i punti rispetto l'iperpiano di riferimento
3. **w** è invece il vettore peso, che cambierà in funzione di:
	1. **Learning rate**
	2. **L'etichettà reale associata al punto**
	3. **Il valore dell'ordinata associata al punto**
4. Viene ora calcolato di nuovo il vettore **miss**
Tutto questo ci farà ottenere, in caso separabile, questo grafico:
![[Pasted image 20250322131604.png]]
>**NB, in caso di non separabilità, non si avrà creazione di alcun iperpiano, dovuto proprio alla funzione "while"**
## Linear classifier
```python
def linear_classifier(ds,y):
    (n,d) = ds.shape;
    ds = sklearn.preprocessing.add_dummy_feature(ds);
    A = np.array([y]).T * ds;
    res = scipy.optimize.linprog(np.zeros(d+1), A_ub = -1*A, b_ub = -1*np.ones(n),bounds=[None,None]);
    print(res.message);
    return res.x;

#LINEAR CLASSIFIER
w = linear_classifier(ds,y)
wp0 = -w[1]/w[2]
wp1 = -w[0]/w[2]
plt.figure()
plt.title("Linear Classifier")
plt.plot(ds[i,0],ds[i,1],'g.',ds[j,0],ds[j,1],'y.',ds[:,0],wp0*ds[:,0]+wp1,'-')
```
Nella funzione `linear_classifier` vi sono gli stessi argomenti ritrovati nella funzione [[#Percettrone]], ciò che cambia è la variabile:
- **A**: funzione di calcolo per l'ottimizzazione lineare, questa non sarebbe altro che [[Intelligenza artificiale e machine learning/Lezione 5#Soluzione analitica della regressione lineare|l'equazione in forma chiusa]] della regressione lineare, con `np.array([y]).T` la matrice trasporta, e **ds** la matrice dei nostri punti.
- **res** è invece una funzione di aggiornamento dei pesi ottimizzata dalla libreria scipy, dato l'elevato costo computazionale.
Successivamente la funzione viene richiamata e messa in grafico come prima. Il risultato sarà questo: 
![[Pasted image 20250322133215.png]]
>**NB, in caso di non separabilità, questa funzione, non avendo un'iterazione (non essendoci un operatore while), prospetterà una linea che interseca i due cluster.**
### Caso di non separabilità
```python
#LOGISTIC REGRESSION (Caso non separabile)

clf = sklearn.linear_model.LogisticRegression(solver='lbfgs',max_iter=3000)
clf.fit(ds,y)
yt = clf.predict(ds)
yp = clf.predict_proba(ds)
it = yt==1
jt = yt==-1
i0p = np.array([np.abs(yp[:,0]-0.5)<0.25])
i1p = np.array([np.abs(yp[:,1]-0.5)<0.25])
ysep = (-1*clf.coef_[0,0]*ds[:,0] - clf.intercept_)/clf.coef_[0,1]
plt.figure()
plt.title("Logistic Regression")
plt.plot(ds[it,0],ds[it,1],'.',ds[jt,0],ds[jt,1],'.',ds[:,0],ysep,'-',ds[i1p[0],0],ds[i1p[0],1],'o',ds[i0p[0],0],ds[i0p[0],1],'o')
```
In questo caso non costruiremo la nostra funzione di regressione logistica, ma ci affideremo alla funzione di sklearn `LogisticRegression`, da notare qui sono gli argomenti
- **Solver**: qui dato dalla stringa "lbfgs": questa corrisponde al metodo di risoluzione, in questo caso dato dal "Software for Large-scale Bound-constrained Optimization"
- **Max Iter**: il numero massimo di aggiornamenti che il nostro modello farà per la creazione di un iperpiano
Successivamente si andranno a predire le etichette dei valori e la probabilità delle etichette associati ad essi, creando così la linea dell'intercetta: tutto dettato da questo blocco di codice:
```python
yt = clf.predict(ds)
yp = clf.predict_proba(ds)
it = yt==1
jt = yt==-1
i0p = np.array([np.abs(yp[:,0]-0.5)<0.25]) 
i1p = np.array([np.abs(yp[:,1]-0.5)<0.25]) 
ysep = (-1*clf.coef_[0,0]*ds[:,0] - clf.intercept_)/clf.coef_[0,1] # coefficiente angolare dell'iperpiano
```
Da notare sono i valori: 
- **i0p** e **i1p**: questi indicano che verranno presi solo i valori con probabilità di appartenere alla giusta label di almeno il 75%
Il grafico risultante sarà questo:
![[Pasted image 20250322133327.png]]

[^1]: Questa è una funzione matematica del tipo $X_{\text{normalizzata}} = \frac{X-X_{\text{min}}}{X_{max}-X_{min}}$

[^2]: NB, tutti i punti avranno i valori di x e y compresi fra 0 e 1 proprio a causa della standardizzazione.
# Linear regression
## Librerie importate
```python
import matplotlib.pyplot as plt
import numpy as np
import sklearn.linear_model
import sklearn.preprocessing
```
## Importo dataset
```python
ds = np.genfromtxt('ds_altezzapeso.csv', delimiter=';')
x = np.array([ds[:,0]]).T
y = np.array([ds[:,1]]).T
print(f"X: \nSHAPE = {x.shape}")
print(f"{x[0:5,:]}\n")
print(f"Y: \nSHAPE = {y.shape}")
print(f"{y[0:5,:]}\n")
```
- **x** è il vettore colonna altezza, ottenuto dalla trasposizione del vettore riga
- **y** è il vettore colonna peso, ottenuto dalla trasposizione del vettore riga
Si prospettano ora la dimensione e i primi 5 valori di questi due vettori colonna.
Questi avranno i seguenti valori: 
```plaintext
X: SHAPE = (1034, 1) [[1.62110522] [1.76461064] [1.75572064] [1.66003453] [1.72650074]] 
Y: SHAPE = (1034, 1) [[54.87610387] [62.17308969] [55.15996198] [56.93205665] [46.37501175]]
```  
## Metodo 1: regressore lineare di Scikit-learn
```python
reg = sklearn.linear_model.LinearRegression()
reg.fit(x,y)
print("Parametri:")
print(reg.coef_[0][0], reg.intercept_[0])
print()
print("Regressore lineare:")
print(f"y = {np.round(reg.coef_[0][0],2)}*x{np.round(reg.intercept_[0],2)}")
yt = reg.coef_[0]*x + reg.intercept_
plt.plot(x,y,'.')
plt.plot(x,yt,'-')
plt.show()
```
- **Reg**: variabile che contiene il modello di linear regressione di scikit-learn
- `reg.fit()`: metodo che allena il modello basandosi sui due vettori colonna prima inizializzati
- Si prospettano i diversi parametri, con il coefficiente della linea di regressione, l'intercetta delle ordinate a x = 0.
```
Parametri: 57.402547832512255 -41.405502873284014 # Coefficiente angolare e intercetta
Regressore lineare: y = 57.4*x-41.41 # Equazione del regressione lineare
```
Viene ora prospettato il grafico con tutti i punti del dataset e il modello di regressione lineare, insieme alla sua equazione:
![[Pasted image 20250322142355.png]]
```python
x_test = np.array([[1.60, 1.80, 2.10]])
x_test = x_test.T
reg.predict(x_test)
```
Qui vengono invece predetti nuovi valori, e l'etichetta (valore numerico) che questi dovrebbero avere secondo la linea di regressione.
```python
array([[50.43857366],
       [61.91908323],
       [79.13984757]]) # Questi sono invece i valori predetti
```
## Metodo 2: soluzione in forma chiusa
```python
x1 = sklearn.preprocessing.add_dummy_feature(x) # Portiamo in coordinare omogenee
x1[:,[0,1]] = x1[:,[1,0]]
w = np.linalg.pinv(x1.T@x1)@x1.T@y
print("Parametri:")
print(w[:,0].T)
print()
print("Regressore lineare:")
print(f"y = {np.round(w[:,0].T[0],2)}*x{np.round(w[:,0].T[1],2)}")
```
> NB: l'operatore "@" in python rappresenta il prodotto matriciale di algebra lineare.

I parametri finali saranno qui virtualmente identici a quelli del primo metodo.
```
Parametri: [ 57.40254783 -41.40550287] 
Regressore lineare: y = 57.4*x-41.41
```
## Metodo 3: regressione polinomiale con grado 1
```python
poly = np.polyfit(x[:,0],y,deg=1)
print("Parametri:")
print(poly[:,0].T)
print()
print("Regressore lineare:")
print(f"y = {np.round(poly[:,0].T[0],2)}*x{np.round(poly[:,0].T[1],2)}")
```
Anche qui si avrà lo stesso identico risultato, utilizzando però una funzione di numpy.
```
Parametri: [ 57.40254783 -41.40550287] 
Regressore lineare: y = 57.4*x-41.41
```
# Linear regression multiple
## Importazione librerie
```python
import numpy as np
import sklearn.linear_model
import sklearn.preprocessing
import pandas
```
>NB. pandas è una libreria costruita per facilitare la visione di dataset in forma tabellare
## Load dataset
In questo caso il dataset sarà dato da "Scheda.csv", con i seguenti attributi:
- **PLIC**: Posti letto in istituti di cura
- **SC**: Spese mensili complessive
- **SA/SC**: Spese alimentari / Spese complessiveù
- **TD**: Tasso di disoccupazione
- **TMI**: Tasso di mortalità infantile
```python
a = pandas.read_csv('Scheda.csv',sep=';',index_col = 0)
ds = np.array(a)
print("SHAPE DATASET: ", ds.shape, "\n")
print(a)
```
```plaintext
SHAPE DATASET: (20, 5) 

	 PLIC  SC     SA_SC  TD     TMI 
Piem 0.088 0.471 -0.707 -0.607 -0.3950 
Vaos -1.545 0.348 -0.642 -0.813 1.5780 
Lomb 0.202 1.397 -0.836 -0.790 -0.5380 
TrAA 0.677 0.435 -1.269 -0.966 -0.0750 
Vene 0.088 1.334 -1.210 -0.848 -0.4970 
FrVG 0.639 -0.005 -1.028 -0.804 -1.3010 
Ligu 1.190 -0.247 0.470 -0.429 -0.3540 
EmRo 0.658 1.177 -1.315 -0.863 -0.3470 
Tosc 0.126 1.092 -0.795 -0.644 -1.3550 
Umbr -1.431 0.675 -0.140 -0.524 -1.2870 
Marc 0.278 1.090 -0.265 -0.702 -0.0006 
Lazi 2.329 0.546 -0.080 -0.113 -0.0140 
Abru 0.335 -0.373 0.402 -0.456 0.0400 
Moli 0.658 -1.289 0.065 0.451 -1.1510 
Camp -1.811 -1.314 2.031 1.664 0.4140 
Pugl -0.766 -0.926 1.038 0.648 1.1090 
Basi -0.747 -1.154 0.661 0.844 2.0010 
Cala -0.500 -1.727 1.571 2.153 0.6320 
Sici -0.918 -1.130 1.332 1.517 1.7830 
Sard 0.449 -0.403 0.717 1.285 -0.2380
```

## Operazioni sul dataset
```python
c = 4
train = np.delete(ds,[5,16],0)
test = ds[[5,16],:]
print(f"TRAIN SHAPE: {train.shape}")
print(f"TEST SHAPE: {test.shape}\n")
x_train = np.delete(train,c,1)
y_train = train[:,c]
x_test = np.delete(test,c,1)
y_test = test[:,c]
print(f"X TRAIN SHAPE = {x_train.shape}")
print(f"Y TRAIN SHAPE = {y_train.shape}\n")
print(f"X TEST SHAPE = {x_test.shape}")
print(f"Y TEST SHAPE = {y_test.shape}")
```
Qui viene suddiviso il dataset in train e test set, di modo da poter addestrare il modello di regressione logistica e poi controllare la sua validità
## Regressione lineare multipla
```python
reg = sklearn.linear_model.LinearRegression()
reg.fit(x_train,y_train)
print("Parametri:")
print(reg.coef_, reg.intercept_, "\n")
y_pred = reg.predict(x_test)
print('MSE:',sklearn.metrics.mean_squared_error(y_pred,y_test))
y_pred = reg.predict(x_train)
res  = (y_train-y_pred)**2
R2 = 1 - np.var(res)/np.var(y_train)
print('R2: '+str(R2))
```
Viene ora importato e addestrato il modello secondo i metodi prima visti, con la predizione delle label ad essi appartenenti.
L'accuratezza del modello viene quindi calcolata attraverso il metodo `mean_squared_error` e l'errore `R2`, rispetto alle label predette e quelle reali. Questi avranno i seguenti valori:
```
Parametri: [-0.00106773 -0.32525372 0.62483238 -0.01230544] 0.005624132988161047 
MSE: 0.019700500227565067 
R2: 0.949624843268477
```
# Polynomial regression
## Moduli importati
```python
import numpy as np
import sklearn.linear_model
import sklearn.metrics
import sklearn.preprocessing
import matplotlib.pyplot as plt
```
Da notare è il modulo **metrics**, con il quale potremo calcolare l'affidabilità del modello
## Variabili globali
```python
ds = np.genfromtxt('ds_altezzapeso.csv', delimiter=';')
x = np.array([ds[:,0]]).T
y = np.array([ds[:,1]]).T
print(f"X: \nSHAPE = {x.shape}")
print(f"{x[0:5,:]}\n")
print(f"Y: \nSHAPE = {y.shape}")
print(f"{y[0:5,:]}\n")
```
Si usa il dataset altezza peso, trasformando i due attributi in dei vettori colonna a partire da vettori riga, e ne si prospettano i primi 5 valori.
## Regressione polinomiale
### Regressione polinomiale di numpy
```python
poly = np.polyfit(ds[:,0],ds[:,1],deg=2)
params = poly
print("Parametri:")
print(params)
print()
print("Regressore Polinomiale:")
print(f"y = {np.round(params[0],2)}*x^2{np.round(params[1],2)}*x+{np.round(params[2],2)}")
```
> NB, questa è la stessa identica funzione vista nel blocco [[#Metodo 3 regressione polinomiale con grado 1]], con la sola differenza data dal *deg = 1* della funzione `polyfit`

I suoi valori saranno: 
```
Parametri: [ 19.52796065 -10.04201317 16.78439885] 
Regressore Polinomiale: y = 19.53*x^2-10.04*x+16.78
```
### Regressione lineare multipla
```python
xx = np.block([x*x,x])
reg = sklearn.linear_model.LinearRegression()
reg.fit(xx,y)
print("Parametri:")
print(reg.coef_[0], reg.intercept_)
print()
print("Regressore Polinomiale")
print(f"y = {np.round(params[0],2)}*x^2{np.round(params[1],2)}*x+{np.round(params[2],2)}")
```
La linea di codice `xx = np.block([x*x,x])` inizializza la variabile **la nuova dimensione** proveniente dall'asse x di modo da predire, a partire da un singolo attributo, anche il secondo attributo (la seconda dimensione sarà pari al quadrato del primo attributo). 
Il modello, dopo essere addestrato, darà questi parametri: 
```
Parametri: [ 19.52796065 -10.04201317] [16.78439885] 
Regressore Polinomiale y = 19.53*x^2-10.04*x+16.78
```
## Creazione di una randomica funzione polinomiale
```python
def get_random_poly2D_ds(n, poly):
    ds = np.zeros((n,2))
    ds[:,0] = np.random.random(n)
    ds[:,1] = poly(ds[:,0])+(2*np.random.random((1,n))-1)*np.random.exponential(1,n)
    #normalizing data
    ds[:,1] = ds[:,1] - poly(0)
    ds[:,1] = ds[:,1]/(poly(1)-poly(0))
    return ds
```
Gli argomenti della funzione saranno:
- **n**: il numero di punti che si vogliono avere nel dataset
- **poly**: la funzione polinomiale che abbiamo generato casualmente a partire dal seguente codice
```python
np.random.seed(32)
deg_ds = 5
n = 30
poly = np.poly1d(np.random.random(deg_ds+1)*20-10)
print("Polynomial function:\n", poly)
ds_train = get_random_poly2D_ds(n, poly) # ottengo qui 30 punti randomici per il training set
ds_test = get_random_poly2D_ds(n, poly) # ottengo qui 30 punti randomici per il test set
```
Avendo quindi un seed (che ci permetterà di ricondurre il test avendo risultati uguali) otterremo la seguente funzione polinomiale randomica: 
```
Polynomial function:  
7.178 x^5 - 2.546 x^4 + 1.103 x^3 + 9.113 x^2 + 4.733 x + 6.324
```
### Valutazione di accuratezza
```python
i=0
degrees = [1,5,25] # tutti i gradi che verrano testati
nd = len(degrees) # tutti quanti i gradi che si vogliono quantificare
error = np.zeros((nd,2)) # si inizializza un array di errori per ogni singolo grado
for deg_train in degrees: # per ogni singolo punto si vede l'accuratezza della funzione di predizione
    p = np.poly1d(np.polyfit(ds_train[:,0],ds_train[:,1],deg_train)) # La variabile continene una funzione polinomiale derivante dall'addestramento dei dati di training e dal grado che si vuole calcolare
    error_train = sklearn.metrics.mean_squared_error(ds_train[:,1],p(ds_train[:,0])) # Si calcola qui l'errore quadratico medio sul train
    error_test = sklearn.metrics.mean_squared_error(ds_test[:,1],p(ds_test[:,0])) # Si calcola qui l'errore quadratico medico sul test
    error[i,0] = error_train # si immettono i valori in un'unico vettore NumPy (dapprima inizializzato a zero)
    error[i,1] = error_test
    print("deg:", deg_train, "error train:", error_train, "error test:", error_test) # Si prospettano qui i risultati
    i = i+1
    plt.figure()
    dsx = np.sort(np.block([ds_train[:,0]]))
    plt.plot(ds_train[:,0],ds_train[:,1],'.',ds_test[:,0],ds_test[:,1],'.',dsx,p(dsx)) # Si prospetta qui il grafico dell'errore: i punti arancioni rappresenteranno il test set, mentre il training è rappresentato da quelli blu
    plt.title(("Degree:",deg_train))
    plt.ion()
    plt.show()
    plt.pause(1.0001)
```
> NB: per facilitare la comprensione il codice è stato commentato direttamente riga per riga

#### Grado 1 (funzione lineare)
![[Pasted image 20250322150959.png]]
Qui i valori di errore saranno: deg: 1 error train: 0.006755537668763118 error test: 0.005681510122220685
#### Grado 5
![[Pasted image 20250322151029.png]]
Valori di errore: deg: 5 error train: 0.0005973612877652517 error test: 0.001787082730809656
#### Grado 25
![[Pasted image 20250322151104.png]]
Valori di errore: deg: 25 error train: 8.48995879880644e-05 error test: 22.33099828911368
#### Valutazione degli errori
Nei grafici si nota come all'aumentare dei gradi della funzione polinomiale aumenterà anche l'adattamento del modello al training set (e quindi diminuzione dell'error train), a scapito però di un errore di generalizzazione più alto (error test più alto): questo significa che il modello sta andando **in overfitting**.
Possiamo graficare questo attraverso la seguente funzione:
```python
plt.figure()
plt.xlabel("Degree")
plt.semilogy(["1","5","25"], error[:,0])
plt.semilogy(["1","5","25"], error[:,1])
plt.legend(["Error train", "Error test"])
plt.ion()
plt.show()
```
![[Pasted image 20250322151443.png]]
Da questo grafico otteniamo anche una valenza empirica: 
> **All'aumentare delle dimensioni di una funzione di predizione, aumenterà l'adattamento di suddetta funzione al training set**.