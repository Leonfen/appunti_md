>NB, qui il professore ha creato una funzione custom: illustrerò le funzioni man mano che verranno usate: per trovarle facilmente le marcherò col tag #funzioni_professore
# SMV, linear
## Caricamento del drive
```python
from google.colab import drive
drive.mount('/content/drive')
import os
os.chdir("/content/drive/MyDrive/Esercitazioni_AIML")
```
Identico blocco di codice visto nei [[Modelli lineari#Importazione del drive]]: questo servirà a collegare il proprio drive per poi mettere il system root nella cartella dove si conterranno i diversi dataset e i pacchetti creati dal professore
## Importazione delle librerie
```python
import matplotlib.pylab as plt
import numpy as np
from sklearn.svm import SVC
import SVM_functions
```
Si noti la presenza di due funzioni SVC: 
- `sklearn.svm.SVC`: presente a partire dalla libreria sklearn
- `SVM_function`: pacchetto creato invece dal professore e che si deve quindi scaricare dal suo teams
## Creazione del dataset
```python
a = 1
train_size = 100
X,y = SVM_functions.twoclasses_dataset(a,train_size)
print("X.shape = ",X.shape)
print("y.shape = ",y.shape)
plt.scatter(X[:,0], X[:,1], c=y, cmap = plt.cm.brg)
```
In questo blocco di codice si andrà a creare un dataset di 200 punti (100 appartenenti alla label 1, 100 appartenenti alla label 2) per poi graficarlo:
![[Pasted image 20250323143749.png]]
### Focus su twoclasses_dataset
La #funzioni_professore `twoclasses_dataset` prende in argomento:
- a: il punto di riferimento rispetto al quale i dati verranno traslati (così da essere più facilmente divisibili)
- `train_size`: quanti punti vogliamo che siano presenti nel train dataset (duplicati se consideriamo anche il test set contenuto).
Questa funzione restituirà quindi una tupla contenente due ndarray: 
- `X`: che contiene le coordinate dei punti (di entrambe le classi)
- `y`: che contiene le etichette dei punti.
```python
    # train_size is the size of each class
    x0 = np.random.multivariate_normal(np.zeros(2), np.eye(2), train_size)
    x1 = np.random.multivariate_normal(np.zeros(2), np.eye(2), train_size)
    X = np.r_[x0 - [a, a], x1 + [a, a]]
    y = [0] * train_size + [1] * train_size
    y = np.array(y)
    return X,y
```
La funzione `multivariate_normal` restituisce un array di valori distribuiti secondo una gaussiana di riferimento, dove:
- Il primo argomento si riferisce alla media lungo quale sono distribuiti i valori (in questo caso `np.zeros`)
- Il secondo argomento si riferisce alla covarianza (la distanza dei punti rispetto la media)
	- `np.eye` restituisce una matrice di dimensioni $n$, con i valori della diagonale principale uguali a 1 e altri valori uguali a zero
La variabile:
- `x0` si riferisce ai punti con label uguale a 0
- `x1` si riferisce ai punti con label uguale a 1
>**NB, l'inizializzazione di una matrice di 0 e di una matrice identità (matrice quadrata a diagonale uguale a 1) è necessaria per la creazione di valori che si distribuiscano in modo eterogeneo sulla gaussiana**

La funzione `np.r_` concatena invece i due ndarray, traslandoli però rispetto a un punto di riferimento `a`.
Questo significa che:
- I punti del primo ndarray (con label 0) si troveranno in basso a sinistra rispetto al punto di coordinate (a, a)
- I punti del secondo ndarray (con label 1) si troveranno in alto a destra rispetto al punto di coordinate (a, a)
Attraverso queste due righe di codice viene invece creato il vettore delle label 
```python
    y = [0] * train_size + [1] * train_size
    y = np.array(y)
```
La riga di codice:
1. Crea una lista python di valori 0 e 1, di dimensioni pari a due volte il train_size (100 valori saranno uguali a 1, 100 valori saranno uguali a 0)
2. Trasforma la lista prima in un ndarray di NumPy, facilitando così l'elaborazione.
## Classificazione dei punti
```python
clf = SVC(kernel = 'linear',C=1000)
clf_fit = clf.fit(X, y)
plt.figure()
SVM_functions.SVM_plot(X, y, clf, 'linear separation')
```
La funzione `SCV` della libreria `sklearn` genera un iperpiano a partire da una funzione kernel lineare con un parametro di regolarità pari a (si ricordi che a valori di C più alto si avrà un margine maggiore).
Il modello verrà quindi allenato attraverso la funzione di `fit` per poi essere prospettato attraverso la funzione del professore `SVM_plot`
### Focus della #funzioni_professore `SVM_plot`
```python
    plt.scatter(X[:, 0], X[:, 1], c=y, cmap=plt.cm.brg) # Creazione dello scatter plot
    plt.title(title) # Titolo dello scatter plot
    ax = plt.gca()
    xlim = ax.get_xlim()
    ylim = ax.get_ylim()
    xx = np.linspace(xlim[0], xlim[1], 200)
    yy = np.linspace(ylim[0], ylim[1], 200)
    YY, XX = np.meshgrid(yy, xx)
    xy = np.vstack([XX.ravel(), YY.ravel()]).T
    Z = clf.decision_function(xy).reshape(XX.shape)
    ax.contour(XX, YY, Z, colors='k', levels=[-1, 0, 1], linestyles=['--', '-', '--'])
    ax.scatter(clf.support_vectors_[:, 0], clf.support_vectors_[:, 1], s=100, linewidth=1, facecolors='none',edgecolors='k')
    plt.ion()
    plt.pause(1.00001)
    plt.show()
```
Spiegherò linea per linea, data la sequenzialità della funzione:
- `plt.scatter(X[:, 0], X[:, 1], c=y, cmap=plt.cm.brg)`:
    - Disegna un grafico a dispersione (`scatter plot`) dei dati.
    - `X[:, 0]` e `X[:, 1]` sono le coordinate dei punti.
    - `c=y` usa le etichette `y` per colorare i punti (0 e 1).
    - `cmap=plt.cm.brg` applica una mappa di colori blu-rosso-verde per distinguere le classi.
- `ax = plot.gca()`: dichiara una variabile ax che rappresenta l'asse delle ordinate e delle ascisse.
- `xlim` e `ylim` sono invece i limiti degli assi X e Y: questi saranno necessari per calcolare tutti i punti dall'inizio al confine degli assi
- `xx` e `yy` utilizzano la funzione `np.linspace` per creare 200 punti dall'inizio alla fine degli assi
- Questi punti verranno immessi nella funzione `np.meshgrid` per creare invece una matrice 2d dove ogni punto delle ascisse verrà unito al punto associato delle ordinate
- `xy = np.vstack([XX.ravel(), YY.ravel()])` questa funzione convertirà la griglia di array prima creata in un array di tuple (x, y) utile al classificatore. Questo avviene grazie alla funzione
	- `ravel`che creerà un array unidimensionale
	- `vstack` andrà invece a mettere in colonna i valori immessi (ovvero la tupla (x, y))
- `Z` è invece la variabile che conterrà i valori (sotto forma di griglia così da poterli graficare) insieme al loro valore derivante dalla funzione di decisione.
- Si avrà ora il disegno delle linee di decisione attraverso la funzione `ax.contour`: da notare sono i parametri:
	- `levels` dove:
		- 0 è il vero confine di decisione fra le classi
		- +1 e -1 i margini della SVM
	- `linestyles` raffigurerà una linea tratteggiata per i margini e continua per il vero confine
- I vettori di supporto verranno invece evidenziati attraverso la funzione `ax.scatter`
- Si avrà, infine, una visualizzazione interattiva data dalle linee di codice:
	- `plt.ion()`: attiva la modalità interattiva
	- `plt.pause()`: richiede una pausa per aggionrare la visualizzazione
	- `plt.show()`: mostra lil grafico
Si avrà ora la seguente figura:
![[Pasted image 20250323154542.png]]
## Parametri riscontrati
```python
w = clf.coef_[0]
print(f"w: {w}")
b = clf.intercept_[0]
print(f"b: {b}")
```
I parametri verranno così mostrati: nella figura avranno i seguenti valori:
```
w: [1.00085035 1.18830044] 
b: -0.07303639628187467
```
Dove 
- `w` è il coefficiente angolare
- `b` è invece l'intercetta.
La seguente line di codice sarà utile invece a mostrare l'output della funzione di decisione rispetto i punti considerati
```python
cls_1 = clf.decision_function(X)
print(cls_1)
```
La seguente linea di codice mostrerà invece la posizione rispetto l'iperpiano (sopra se valore positivo), dove `np.inner` permetterà il prodotto scalare fra il vettore pesi e il vettore punti (X):
```python
cls_2 = np.inner(X,w) + b
print(cls_2)
```
>**NB le variabile `cls_1` e `cls_2` avranno lo stesso identico valore**

La seguente funzione, infine, mostrerà la distanza rispetto l'iperpiano di riferimento ad ogni punto: 
```python
nw = np.linalg.norm(w) # Normale di w
dist = clf.decision_function(X)/nw
print(dist)
```
### Risultati finali
```python
sup_vec = clf.support_vectors_
print(sup_vec)
sup_vec_idx = clf.support_
print(sup_vec_idx)
n_sup_vec = clf.n_support_
print(n_sup_vec)
```
Attraverso queste righe di codice si prospetterà, in ordine:
- Le coordinate dei vettori di supporto
- L'indice associato ai valori di supporto (dove si trovano rispetto al dataset di riferimento)
- Il numero totale di vettori di supporto (rispettivamente divisi se appartenenti alla classe 1 o 2)
# SVM: concentric
## Creazione del dataset
```python
size = 100
radius = 10
var1 = 1
var2 = 0.5
X,y = SVM_functions.concentric_dataset(size,radius,var1,var2)
plt.scatter(X[:,0], X[:,1], c=y, cmap = plt.cm.brg)
```
Il blocco di codice permetterà la creazione di un grafico a punti concentrico.
Questo conterrà 200 punti totali: 
- 100 appartenenti alla classe 0, colorati in blu e posizionati al centro del grafico a covarianza di 0.5 rispetto al perimetro del cerchio immaginario
- 100 appartenenti alla classe 1, colorati in verde e posizionati a raggio 10, ognuno dei quali a distanza 1 rispetto al perimetro del cerchio immaginario. 
![[Pasted image 20250323160411.png]]
### Focus sulla #funzioni_professore `concentric_dataset`
```python
def concentric_dataset(size,radius,var1,var2):
    # size is the size of each class
    x1 = var1*np.random.multivariate_normal([0, 0], np.eye(2), size)
    x2theta = 2 * np.pi * np.random.random(size)
    x2 = np.array((np.cos(x2theta).T, np.sin(x2theta).T))
    x2 = radius * x2.T
    x2 = x2 + var2 * np.random.multivariate_normal([0, 0], np.eye(2), size)
    X = np.c_[x1.T, x2.T]
    X = X.T
    y = [0] * size + [1] * size
    return X,y
```
La funzione prende in argomento 4 variabili:
- `size`: il numero di elementi presenti sia nel training che nel test set
- `radius`: raggio maggiore sul quale si dispongono i dati
- `var1`: varianza su quali i punti in blu si dispongono lungo il cerchio immaginario
- `var2`: varianza su quali i punti in verde si dispongono lungo il cerchio immaginario.
>**NB, le funzioni viste qui sono le stesse presenti in [[#Focus della funzioni_professore `SVM_plot`]]

## Kernel lineare
```python
clf = SVC(kernel='linear', C=1)
clf_fit = clf.fit(X, y)
plt.figure()
SVM_functions.SVM_plot(X,y,clf,'linear separation')
```
Similarmente a prima, si addestra un kernel lineare con un "C" (parametro di regolarizzazione) pari a 1. 
Si ottiene in questo modo un iperpiano con una funzione di questo tipo: 
![[Pasted image 20250331184054.png]]
## Kernel polinomiale
```python
clf = SVC(kernel='poly', degree=2, C=1, gamma=1, coef0=0)
clf_fit = clf.fit(X, y)
plt.figure()
SVM_functions.SVM_plot(X,y,clf,'quadratic separation')
```
Si usa ora un kernel di tipo polinomiale, con lo stesso parametro di regolarizzazione pari alla funzione precedente.
La differenza sta proprio nell'equazione di descrizione dell'iperpiano, data in questo caso da un'espressione di tipo polinomiale di secondo grado, che, come visto in figura, rappresenta un'ellisse piuttosto che una retta. 
Da notare però sono:
- `gamma`: questo controlla **l'influenza dei singoli punti di training**
- `coef0`: questo parametro è invece un **termine indipendente aggiunto nel calcolo del kernel**: maggiore è il valore, più il bias è rilevante.
![[Pasted image 20250331184449.png]]
### Trasformazione kernel esplicita
```python
# Trasformazione kernel esplicita
x3d = X[:,0]**2
y3d = np.sqrt(2)*X[:,0]*X[:,1]
z3d = X[:,1]**2
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')
ax.scatter(x3d,y3d,z3d,c=y,cmap = plt.cm.brg)
```
Si trasforma la funzione precedente in una raffigurazione 3d, esplicitando la funzione polinomiale dapprima descritta (quella dell'ellisse).
Da notare è:
- **Asse x (in 3D)**: corrisponde all'ascissa del punto elevata al quadrato
- **Asse y (in 3D):** corrisponde all'ordinata del punto elevata al quadrato
- **Asse z (in 3D)**: corrisponde al prodotto della radice quadrata di 2, dell'ascissa e dell'ordinata del punto.
Vengono ora semplicemente prospettati i punti in uno spazio tridimensionale.
![[Pasted image 20250331185059.png]]
# SVM rbf (radial basis function; gaussiana) 
```python
train_size = 200 # Numero di punti nel training set e nel test set
length = 4 * np.pi # Numero di "giri" della spirale
sep = 1 # Distanza minima fra tutti i punti bianchi e tutti i punti verdi
var = 0.5 # Variazione nella disposizione dei punti lungo l'equazione della spirale immaginaria
X,Y = SVM_functions.spirals_dataset(train_size,length,sep,var)
plt.scatter(X[:,0], X[:,1], c=Y, cmap = plt.cm.brg)
```
Similarmente alle funzioni viste prima, questa restituisce un dataset con punti disposti a spirale come visto nella prossima immagine
![[Pasted image 20250331190441.png]]
## Focus sulla #funzioni_professore `spirals dataset`
```python
def spirals_dataset(train_size,length,sep,var):
    # train_size is the size of each class
    tr = length * np.random.random(train_size) + sep
    x1 = tr * np.cos(tr)
    x2 = tr * np.sin(tr)
    spiral_tr = np.c_[x1.T, x2.T] + var * np.random.multivariate_normal(np.zeros(2), np.eye(2), train_size)
    sr = length * np.random.random(train_size) + sep
    x1 = sr * np.cos(sr)
    x2 = sr * np.sin(sr)
    spiral_sr = np.c_[x1.T, x2.T] + var * np.random.multivariate_normal(np.zeros(2), np.eye(2), train_size)
    spiral_sr = -spiral_sr
    X = np.c_[spiral_sr.T, spiral_tr.T].T
    X = X + [10, 10]
    Y = [0] * train_size + [1] * train_size
    return X,Y
```


## Kernel polinomiale
```python
deg_max = 3
for i in range(deg_max):
    clf = SVC(kernel = 'poly', degree = i+1, gamma = 'auto', C = 1, max_iter=10000)
    fit = clf.fit(X, Y)
    SVM_functions.SVM_plot(X,Y,clf,'degree '+str(i+1))
```
In questo blocco di codice verranno disegnati diversi iperpiani usando una funzione di tipo polinomiale come già visto in [[#Kernel polinomiale]]. In questo caso verranno utilizzate equazioni di grado:
- Primo:![[Pasted image 20250331190742.png]]
- Secondo:![[Pasted image 20250331190749.png]]
- Terzo: ![[Pasted image 20250331190754.png]]
Da notare è come, a qualsiasi grado, l'iperpiano separatore non è in grado di classificare efficientemente i punti.
```python
clf = SVC(kernel = 'rbf', gamma = 'auto', C = 1)
fit = clf.fit(X, Y)
SVM_functions.SVM_plot(X, Y, clf,'rbf')
```
Si utilizza quindi un kernel gaussiano. 
Da notare è il valore `gamma`automatico: questo controlla quanto ogni punto influisce sulla classificazione. 
Ciò significa che ad alti valori di gamma il modello si adatterà molto ai dati, mentre, a valori più bassi il modello andrà a perdere dettagli.
Verrà quindi scelto dalla funzione il valore migliore, grazie al valore `auto`.
![[Pasted image 20250331191056.png]]
# SVM oneclass
