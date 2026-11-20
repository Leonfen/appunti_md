Lezione 6 - 06.03.2025
##### CODICE CLASSIFICATORI LINEARI

###### REGRESSIONE LINEARE
Anzitutto le funzioni da importare e i caricamento dei dati:
```python
import matplotlib.pyplot as plt  
import numpy as np  
import sklearn.linear_model  
import sklearn.preprocessing

ds = np.genfromtxt('ds_altezzapeso.csv', delimiter=';')  
x = np.array([ds[:,0]]).T  
y = np.array([ds[:,1]]).T  
'''Con x e y otteniamo degli array a due dimensioni ("ds") che rendono tutte le righe (si usa iil simbolo del ":") della colonna 0 in un caso e 1 nell'altro. il ".T" serve per trasporre l'array per avere x e y con una sola colonna'''
  
print(f"X: \nSHAPE = {x.shape}")  
print(f"{x[0:5,:]}\n")  
print(f"Y: \nSHAPE = {y.shape}")  
print(f"{y[0:5,:]}\n")  #in pratica stampiamo le dimenisoni degli array

```
```
Gli array che ottenimo sono fatti come si vede sotto: 1024 righe per una sola colonna, e per visualizzazione stampiamo i primi 5 valori.
X:  
SHAPE = (1034, 1)  
[[1.62110522]  
[1.76461064]  
[1.75572064]  
[1.66003453]  
[1.72650074]]  
  
Y:  
SHAPE = (1034, 1)  
[[54.87610387]  
[62.17308969]  
[55.15996198]  
[56.93205665]  
[46.37501175]]
```
```python
reg = sklearn.linear_model.LinearRegression()  
reg.fit(x,y)  #il comando "fit" serve ad addestrare il modello.
  
print("Parametri:")  
print(reg.coef_[0][0], reg.intercept_[0])  # Calcoliamo poi il coefficiente di regressione e il valore dell'intercetta. 
print()  
  
print("Regressore lineare:")  
print(f"y = {np.round(reg.coef_[0][0],2)}*x{np.round(reg.intercept_[0],2)}")  
yt = reg.coef_[0]*x + reg.intercept_  #definiamo una retta e nel plot usiamo per i punti del dataset i "." e per la retta i "-". 
  
plt.plot(x,y,'.')  
plt.plot(x,yt,'-')  
plt.show()
```
Otteniamo: 
![[Pasted image 20250313131300.png]]
```python
'''Andiamo poi a verificare l'algoritmo ottenuto con un test set: dando l'altezza chiediamo all'algoritmo di regressione di predire il valor di peso'''
x_test = np.array([[1.60, 1.80, 2.10]])  
x_test = x_test.T  
reg.predict(x_test)
```
```
l'array che otterremo a video sarà: 
array([[50.43857366],  
      [61.91908323],  
      [79.13984757]])
```
Passiamo alla soluzione in forma chiusa (che ricordiamo essere dalla [[Lezione 5 - Tipi di Regressioni]]: $w = (X^T*X)^{-1} * X^Ty$ ):
```python
x1 = sklearn.preprocessing.add_dummy_feature(x) # Portiamo in coordinare omogenee  
x1[:,[0,1]] = x1[:,[1,0]]  
w = np.linalg.pinv(x1.T@x1)@x1.T@y  
  
print("Parametri:")  
print(w[:,0].T)  
print()  
  
print("Regressore lineare:")  
print(f"y = {np.round(w[:,0].T[0],2)}*x{np.round(w[:,0].T[1],2)}")
```
Qui cambia la semantica ma il risultato è uguale: stiamo riscrivendo la formula del vettore minimo w in forma chiusa ma in codice e a video otterremmo stampato:
```python
Parametri:  
[ 57.40254783 -41.40550287]  
  
Regressore lineare:  
y = 57.4*x-41.41
```
Passiamo ora alla regressione polinomiale con grado 1 (deg=1)
```python
poly = np.polyfit(x[:,0],y,deg=1)  
  
print("Parametri:")  
print(poly[:,0].T)  
print()  
  
print("Regressore lineare:")  
print(f"y = {np.round(poly[:,0].T[0],2)}*x{np.round(poly[:,0].T[1],2)}")
```
il risultato e sempre lo stesso e cambia ancora una volta la semantica. Ricordiamo che la regressione polinomiale predice meglio i valori degli attributi quando la distribuzione dei dati segue una qualche forma di curva.

###### REGRESSIONI LINEARI MULTIPLE
Passiamo ora a un altro esempio usando un altro dataset, in questo caso multiparametrico. In particolare si tratta di un database, come vediamo sotto, con 20 istanze (le regioni italiane) e 5 attributi. L'import delle funzioni per questo pezzo di codice è il seguente:
```python
import numpy as np  
import sklearn.linear_model  
import sklearn.preprocessing  
import pandas

a = pandas.read_csv('Scheda.csv',sep=';',index_col = 0)  
ds = np.array(a)  
print("SHAPE DATASET: ", ds.shape, "\n")  
print(a)
```
![[Pasted image 20250322112620.png]]
Su vediamo il dataset "Scheda.csv" che è un insieme di dati per le 20 regioni italiane.
I dati prima di essere usati devono essere normalizzati (anche se qui il prof non lo fa, ovvero devono essere resi omogenei per poter essere confrontati. Per esempio quando lavoreremo con le immagini, essendo esse nient'altro che una matrice di pixel con all'interno associato un numero tra 0 e 255 (ovvero i 256 livelli di colore, sia esso a scale di grigio o RGB, associato a quel pixel) per normalizzare divideremo per 255.
```python
'''c=4 fa riferimento alla colonna che vuole essere il nostro target di predizione, appunto il quarto attributo chiamto "TD"'''
c = 4  

'''Scegliamo training set e test set: per il primo consideriamo 2 istanze, le righe 5 e 16, che togliamo col comando "np.delete", togliendo anche la prima riga (indice 0) che riguarda il nome degli attributi'''  
train = np.delete(ds,[5,16],0)  
test = ds[[5,16],:]  # Il test set sarà invece composto dalle righe appena tolte, la 5 e la 16.
  
print(f"TRAIN SHAPE: {train.shape}")  
print(f"TEST SHAPE: {test.shape}\n")  

'''Per il training prendiamo tutti gli attributi di "train" meno la colonna 4 (c) che serve per i valori da predirre. Si deve escludere la prima colonna perché la colonna con indice 0 è quella dei nomi delle regioni, infatti sotto dopo la c si esplicità che si parte dalla colonna 1'''
x_train = np.delete(train,c,1)  # x_train è l'insieme dei dati del training set 
y_train = train[:,c] #y_train è l'insieme degli attributi da predire 

#Facciamo poi la stessa divisione tra x e y per il set di test
x_test = np.delete(test,c,1)  
y_test = test[:,c]  
  
print(f"X TRAIN SHAPE = {x_train.shape}")  
print(f"Y TRAIN SHAPE = {y_train.shape}\n")  
print(f"X TEST SHAPE = {x_test.shape}")  
print(f"Y TEST SHAPE = {y_test.shape}")
```
(Tralascio ciò che viene stampato che sarebbe di nuovo il dataset di cui sopra + forma dei set di training e test)
```python
reg = sklearn.linear_model.LinearRegression()  
reg.fit(x_train,y_train)  #usiamo di nuovi il comando fit per addestrare
  
print("Parametri:")  
print(reg.coef_, reg.intercept_, "\n")  
  
y_pred = reg.predict(x_test)  
print('MSE:',sklearn.metrics.mean_squared_error(y_pred,y_test))  
  
y_pred = reg.predict(x_train)  
res  = (y_train-y_pred)**2  #varianza residua
R2 = 1 - np.var(res)/np.var(y_train)  #varianza spiegata
print('R2: '+str(R2))
```
Come aggiunta in questo caso stampiamo i coefficienti di regressione (ne avremo uno per ogni attributo) e l'intercetta (che sarà uno solo comune) e saranno:
```
Parametri:  
[-0.00106773, -0.32525372, 0.62483238, -0.01230544] 0.005624132988161047
```
L'intercetta è fuori di parentesi.

Inoltre abbiamo il calcolo dell'errore quadratico medio (MSE) e della **Varianza Spiegata**, scritta qui come R2. La varianza Spiegata si calcola come:
$$
R^2= 1 -\frac{\text{varianza residua (res)}}{\text{varianza totale}}=\frac{{s^{2}(y-h(x))}^{2}}{s^{2}(y)}
$$
ovvero la variabilità dei residui (le differenze tra i valori osservati e quelli predetti dal modello) al quadrato, fratto la varianza dei dati "reali".
Ricordiamo che la varianza si calcola come: 
$$
s^{2}={\frac{1}{m-1}}\sum_{i=1}^m(x_{i}-\mu)
$$
e misura la variazione totale dei dati rispetto alla loro media di distribuzione

Non sempre il calcolo del MSE è possibile (magari il valore di training y_test non si conosce), in questi caso ci affidiamo alla varianza spiegata.

La varianza spiegata è un valore tra 0 e 1, che più è grande più esprime il fatto che i regressori stanno "catturando bene" la predizione della variabile di output y. Più regressori aggiungi più il valore tende ad uno, perché se  $\frac{{s^{2}(y-h(x))}^{2}}{s^{2}(y)} \to 0$ significa che $R^{2} \to 1$, perché $res \ll s^2(y)$ e che quindi la variazione tra gli scarti quadratici diviene piccola piccola rispetto alla variazione nel valore reale di quegli attributi. Questo "annullarsi" del rapporto dipende dal numero di regressori che si utilizzano, perché più sono più il modello impara a predire con accuratezza.

Va tenuto conto però che la semplicità del modello predittivo è preferito: tanti regressori potrebbero oltre che incorrere in overfitting anche essere onerosi sul costo del calcolo. Meglio una varianza spiegata più piccola con meno regressori, che una leggermente migliore con una mole maggiore di regressori.

###### REGRESSIONI POLINOMIALI

Usiamo ora il codice per ricreare la regressione polinomiale:
```python
import numpy as np  
import sklearn.linear_model  
import sklearn.metrics  
import sklearn.preprocessing  
import matplotlib.pyplot as plt

'''Il caricamento dei dati è identico a quello della regressione lineare, tanto che pure il dataset è lo stesso. Usiamo anche lo stesso dataset altezza-peso'''
ds = np.genfromtxt('ds_altezzapeso.csv', delimiter=';')  
x = np.array([ds[:,0]]).T  
y = np.array([ds[:,1]]).T

#REGRESSIONE LINEARE CON NUNPY
'''Come abbiamo visto nella teoria consideriamo un vettore avente come componenti le potenze di uno stesso attributo x. La funzione per addestrare si chiama in questo caso "polyfit"'''
poly = np.polyfit(ds[:,0],ds[:,1],deg=2)  #deg=2, consideriamo solo il quadrato
params = poly  #i parametri che otterremo saranno i coefficienti della funzione polinomiale di cui sopra + l'intercetta. 
  
print("Parametri:")  
print(params)  
print()  
  
print("Regressore Polinomiale:")  
print(f"y = {np.round(params[0],2)}*x^2{np.round(params[1],2)}*x+{np.round(params[2],2)}")
```
In stampa avremo:
```
Parametri:  
[ 19.52796065 -10.04201317 16.78439885]  
  
Regressore Polinomiale:  
y = 19.53*x^2-10.04*x+16.78
```
(nel file ci sta anche un altro metodo per usare la regressione polinomiale che non usa la libreria "numpy" ma "sklearn", il risultato è lo stesso quindi lo incollo ma tralascio il commento)
```python
xx = np.block([x*x,x])  
reg = sklearn.linear_model.LinearRegression()  
reg.fit(xx,y)  
  
print("Parametri:")  
print(reg.coef_[0], reg.intercept_)  
print()  
  
print("Regressore Polinomiale")  
print(f"y = {np.round(params[0],2)}*x^2{np.round(params[1],2)}*x+{np.round(params[2],2)}")

'''Ora per testare la regressione polinomiale in un caso più complesso. Per fare ciò il prof crea un codice che genera un dataset sintetico basato su un polinomio casuale e lo utilizza per testare la capacità di interpolazione di polinomi di diversi gradi. Il codice confronta l'errore di training e test per diversi modelli polinomiali per evidenziare fenomeni come l'overfitting'''


'''La funzione "get_random_poly2D_ds" serve solo a generare un dataset 2D con _n_ (30 quindi in questo caso) punti casuali, per cui non entrerò nel dettaglio nello spiegarla.'''
def get_random_poly2D_ds(n, poly):  
    ds = np.zeros((n,2))  
    ds[:,0] = np.random.random(n)  
    ds[:,1] = poly(ds[:,0])+(2*np.random.random((1,n))-1)*np.random.exponential(1,n)  
    #normalizing data  
    ds[:,1] = ds[:,1] - poly(0)  
    ds[:,1] = ds[:,1]/(poly(1)-poly(0))  
    return ds


np.random.seed(32)  #serve a randomizzare il polinomio
deg_ds = 5  #grado del polinomio
n = 30  #serve per randomizzare get_random_poly2D_ds
poly = np.poly1d(np.random.random(deg_ds+1)*20-10)  #generiamo il nostro polinomio di quinto grado randomicamente
print("Polynomial function:\n", poly)  
ds_train = get_random_poly2D_ds(n, poly)  #dividiamo i dati in test set e training 
ds_test = get_random_poly2D_ds(n, poly)
```
A video otteniamo:
```
Polynomial function:  
       5         4         3          2  
7.178 x - 2.546 x + 1.103 x + 9.113 x + 4.733 x + 6.324
```
questa funzione è il polinomio che distribuisce i dati nel set. Lo scopo del prof è essenzialmente testare il modello randomicamente generato in precedenza approssimandolo a polinomi di grado 1 (lineare) 5 e 25. Ovviamente noi che abbiamo creato il dataset in maniera randomica già sappiamo che il grado che lo descrive è il quinto, quindi già possiamo aspettarci che quando faremo l'addestramento con un polinomio del grado quinto avremo un minore errore, ma vogliamo dimostrarlo in maniera empirica:
```python
i=0  #serve per il ciclo for più avanti
degrees = [1,5,25]  #i 3 gradi da testare
nd = len(degrees)  
error = np.zeros((nd,2))  
  
for deg_train in degrees:  #usiamo un ciclo for per sare polyfit su training set di volta in volta con un grado diverso
    p = np.poly1d(np.polyfit(ds_train[:,0],ds_train[:,1],deg_train))  #l'input è la prima colonna di ds_train (altezza) e l'output da predirre è la seconda (peso)
    error_train = sklearn.metrics.mean_squared_error(ds_train[:,1],p(ds_train[:,0]))  #stampiamo MSE di training e test set
    error_test = sklearn.metrics.mean_squared_error(ds_test[:,1],p(ds_test[:,0]))  
    error[i,0] = error_train  #"error" e l'indice "i" servono fondamentalmente per far stampare bene i diversi MSE
    error[i,1] = error_test  
    print("deg:", deg_train, "error train:", error_train, "error test:", error_test)  
  '''La parte inferiore del codice serve per il plot, che tralascio di commentare perché il dataset è generato randomicamente, quindi se voi lanciate il codice ne otterrete uno diverso'''
    i = i+1  
    plt.figure()  
    dsx = np.sort(np.block([ds_train[:,0]]))  
    plt.plot(ds_train[:,0],ds_train[:,1],'.',ds_test[:,0],ds_test[:,1],'.',dsx,p(dsx))  
    plt.title(("Degree:",deg_train))  
    plt.ion()  
    plt.show()  
    plt.pause(1.0001)

```
Come si può immaginare l'errore dell'addestramento con polinomio al grado 5 sarà inferiore di molto rispetto agli altri due.
Come si vede più e complesso il polinomio che usiamo più intersecherà bene i dati del training, ma andrà in overfitting oltre il grado che meglio rappresenta la distribuzione di dati, ovvero il quinto, facendo aumentare sempre più l'errore sul test set.
![[Pasted image 20250306181233.png]]

###### PERCEPTRON 
Prima di vedere il codice ricordo 2 cose:
- l'algoritmo di apprendimento del perceptron visto nella [[Lezione 4 - Perceptron]]
-  la funzione di classificazione del perceptron è $y_i(<w'^t, x'_i>) \leq 0$ con $x' = [x'_{1}, x'_{2}, x'_{3}… x'_{n}, 1] \text{ , }$ $w' = [w'_{1}, w'_{2}, w'_{3}…w'_{n},\text{ } b]$ in modo da omettere il bias b, come visto nella [[Lezione 3 - Gradiente e PL]]
```python
import numpy as np  
import scipy  
import sklearn  
import sklearn.preprocessing  
import sklearn.linear_model  
import matplotlib  
import matplotlib.pyplot as plt

#Definiamo poi la funzione di un perceptron:
def perceptron(ds,y):  #y: array con etichette della classe (+1 o -1).
    (n,d) = ds.shape;  #ds: matrice con n campioni e d caratteristiche (features).
    ds = sklearn.preprocessing.add_dummy_feature(ds);  #serve per aggiungere una colonna di 1 alla matrice `ds` per includere il termine di bias nel modello
    
    w = np.zeros(d+1);  #Vettore dei pesi `w` inizializzato a zeri, con `d+1` elementi (per includere il bias)
    learning_rate = 1;  #eta è impostato di base a 1
    activation_function = np.sign  #la funzione di attivazione è sign 
    miss = np.where(y * np.dot(ds,w) <= 0)[0];  #np.dot calcola la predizione per ogni campione mentre y * np.dot  individua i campioni con predizione errata
    while(len(miss)>0):  #il ciclo while continua fino a che esiste la classe di elementi in miss
        i = miss[0];  #si seleziona il primo punto errato miss[0]
        yt = activation_function(np.dot(ds[i,:],w));  #predizione corrente per il punto i
        w = w + learning_rate*y[i]*ds[i,:];  #aggiorniamo il vettore dei pesi w
        miss = np.where(y * np.dot(ds,w) <= 0)[0];  #si riaggiorna la lista dei miss fino al suo esaurimento
    return w; #si riporta il vettore w


'''tetsiamo il Perceptron su un database'''
ds1 = np.genfromtxt('ds_altezzapeso.csv', delimiter=';')  
ds2 = np.genfromtxt('ds_altezzapeso2.csv', delimiter=';')  
'''i file per il dataset sono in csv, quindi usiamo genfromtext per ottenere dei valori numerici. Per separare una stringa dall'altra usiamo il ; e poi viene convertita in un int'''
ds = np.block([[ds1[:,:]], [ds2[:,:]]])  #unisce i due array lungo le righe, creando un unico dataset ds
ds = sklearn.preprocessing.minmax_scale(ds) #NORMALIZZAZIONE  
y = np.block([np.ones(len(ds1)), -1*np.ones(len(ds2))])  #array di etichette
i = (y==1)  #classe delle etichette +1
j = (y==-1)  #classe delle etichette -1
  
plt.figure()  
plt.title("Dataset")  
plt.plot(ds[i,0],ds[i,1],'.',ds[j,0],ds[j,1],'.'
```
Il dataset appare così:
![[Pasted image 20250316173636.png]]
come si vede il dataset non è separabile (caso tendenzialmente reale). per separarlo dobbiamo eseguire un "taglio":
```python
'''con i1 e i2 andiamo a filtrare i dati che creano intersezione: in particolare andiamo a prendere la colonna del peso e tagliamo tutti quelli con peso inferiore a 69 e tutti quelli con peso maggiore a 71 (il prof non spiega mai perché proprio questi valori, ma vabbè il punto e prendere due valori di cut off per evitare interposizioni tra i due gruppi del dataset)''' 
i1 = ds1[:,1]<69  
i2 = ds2[:,1]>71  
ds = np.block([[ds1[i1,:]], [ds2[i2,:]]])  #come prima uniamo gli array in un dataset
ds = sklearn.preprocessing.minmax_scale(ds) #NORMALIZZAZIONE  
y = np.block([np.ones(np.sum(i1)), -1*np.ones(np.sum(i2))])  #stesso di prima
i = (y==1)  
j = (y==-1)  
plt.figure()  
plt.title("Dataset")  
plt.plot(ds[i,0],ds[i,1],'.',ds[j,0],ds[j,1],'.')
```
Il nuovo dataset:
![[Pasted image 20250316174423.png]]
come si vede è anche intuibile la divisione lineare possibile adesso tra i due gruppi. 
Usiamo ora la funzione "perceptron" definita su per classificare:
```python
w = perceptron(ds,y)  
wp0 = -w[1]/w[2]  
wp1 = -w[0]/w[2]  
plt.figure()  
plt.title("Perceptron")  
plt.plot(ds[i,0],ds[i,1],'g.',ds[j,0],ds[j,1],'y.',ds[:,0],wp0*ds[:,0]+wp1,'-')
```
Ora, il prof non spiega a che servono w0 e w1, ma essenzialmente servono per visualizzare la funzione della retta di divisione trovata dal perceptron (perché se andassimo a stampare il solo risultato di classificazione avremmo solo le due classi di dati) scritta come: $w_{2}y+w_{1}x+w_{0}=0$. Nel plot infatti la annotiamo e inoltre cambiamo colore pure ai due gruppi ora divisi, avremo:
![[Pasted image 20250316175343.png]]
il prof ci mostra anche l'algoritmo di classificazione che usa PL (usando un iperpiano) sullo stesso dataset, con un risultato identico (che ometto). Il codice è il seguente:
```python
def linear_classifier(ds,y):  
    (n,d) = ds.shape;  
    ds = sklearn.preprocessing.add_dummy_feature(ds);  
    A = np.array([y]).T * ds; #y viene traslata e moltiplicata per ogni lemento di ds. Questo cambia il segno delle righe di ds in base al valore di y, che contiene solo +1 e -1 
    res = scipy.optimize.linprog(np.zeros(d+1), A_ub = -1*A, b_ub = -1*np.ones(n),bounds=[None,None]);  #tutta questa linea essenzialmente risolve il problema di ottimizzazione considerando il vincoli A_ub=-A che equivale a `y_i (w^T x_i) ≥ 1`.
    print(res.message);  
    return res.x;
```
###### REGRESSIONE LOGISTICA

Facciamo ora la logistic regression, con lo stesso dataset (ricordiamo che questa regressione è uno strumento di classificazione che può essere usato in dataset non separabili). La regressione logistica non ci da un etichetta ma la probabilità che un certo dato appartenga a una certa classe.
```python
clf = sklearn.linear_model.LogisticRegression(solver='lbfgs',max_iter=3000)  
clf.fit(ds,y) 
'''anzitutto addestriamo l'algoritmo con "fit" su clf. Clf sarà del tipo **'lbfgs'**, che è adatto a piccoli/medi dataset e con massime iterazioni possibili (leggasi spostamenti della discesa del gradiente) fisse a 3000'''
yt = clf.predict(ds)  #predirà la classe di appartenenza del dato
yp = clf.predict_proba(ds)  #calcola la probabilità di assegnazione a quella classe
it = yt==1  #classe valori +1
jt = yt==-1  #classe valori -1
i0p = np.array([np.abs(yp[:,0]-0.5)<0.25])  
i1p = np.array([np.abs(yp[:,1]-0.5)<0.25])  
'''i0p e i1p sono i punti di classificazione incerta, ovvero identifica i punti in cui la probabilità di appartenere alla classe di riferimento è vicina a 0.5'''
ysep = (-1*clf.coef_[0,0]*ds[:,0] - clf.intercept_)/clf.coef_[0,1]
''' ysep calcola la **retta decisionale**, ovvero l'iperpiano di separazione. clf.coef è il coefficiente angolare della retta e clf.intercept è ovviamente l'intercetta'''
```
risultato:
![[Pasted image 20250316182730.png]]
