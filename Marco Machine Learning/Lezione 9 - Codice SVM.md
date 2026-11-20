Lezione 9 - 13.03.2025
#### CODICE SVM
##### DATASET CIRCOLARE
```python
#Anzitutto generiamo randomicamente un dataset circolare:
import numpy as np  
import matplotlib.pylab as plt  
import SVM_functions  
from sklearn.svm import SVC

size = 100  
radius = 10  
var1 = 1  
var2 = 0.5  
X,y = SVM_functions.concentric_dataset(size,radius,var1,var2) #funzione del prof per generare il dataset 
  
plt.scatter(X[:,0], X[:,1], c=y, cmap = plt.cm.brg)
```
Otteniamo: 
![[Pasted image 20250324105906.png]]
```python
#proviamo a classificarlo con un kernel lineare 
clf = SVC(kernel='linear', C=1)  
clf_fit = clf.fit(X, y)  
plt.figure()  
SVM_functions.SVM_plot(X,y,clf,'linear separation')
```
![[Pasted image 20250324110043.png]]
come è intuibile questa separazione non si adatta bene al dataset, dividendo il cerchio a metà rispetto all'effettiva divisione (ovvero una funzione di circonferenza). Inoltre si noti il gran numero di vettori di supporto, praticamente l'interezza della classe centrale del dataset.
```python
#facciamo ora una separazione polinomiale con un grado (degree) quadratico
clf = SVC(kernel='poly', degree=2, C=1, gamma=1, coef0=0)  
clf_fit = clf.fit(X, y)  
plt.figure()  
SVM_functions.SVM_plot(X,y,clf,'quadratic separation')
```
![[Pasted image 20250324110222.png]]
con un kernel polinomiale la separazione è molto più semplice e precisa. 
Dai dati tra parentesi scriveremo la funzione di kernel come:
$$
 K(x,x')=(\gamma<x,x'>+r)^n = (<x,x'>)^{2}
 \text{, con } \gamma =1, r = 0 \text{ (chiamato coef0 su), n= 2}

$$
###### DIMOSTRAZIONE UGUAGLIANZA $(<x,x'>)^{2}= <\varphi(x),\varphi(x')>$ 
(crediti a Martina D'Aiello perché sta parte l'ho presa da lei)

La nostra Kernel è $K(x,x')= (<x,x'>)^{2}$ e stiamo lavorando su uno spazio bidimensionale $R^{2}$ in cui i nostri dati sono:
$$
x=\begin{bmatrix}
x_{1} \\
x_{2}
\end{bmatrix}
\text{ , }
x'=\begin{bmatrix}
x'_{1} \\
x'_{2}
\end{bmatrix}
$$
$$
(<x,x'>)^{2}=(x_{1}x'_{1}+x_{2}x'_{2})^{2}= (x_{1}x'_{1})^{2} +(x_{2}x'_{2})^{2}+2x_{1}x'_{1}x_{2}x'_{2}
$$
Passiamo ora al termine $<\varphi(x),\varphi(x')>$:
$$
\varphi(x)=\begin{bmatrix}
x_{1}^{2} \\
x_{2}^{2} \\
\sqrt{ 2 } \text{ }x_{1}x_{2}
\end{bmatrix}
\varphi(x')=\begin{bmatrix}
x_{1}^{'2} \\
x_{2}^{'2} \\
\sqrt{ 2 } \text{ } x'_{1}x'_{2}
\end{bmatrix}
$$
$$
<\varphi(x),\varphi(x')>=x_{1}^{2}x_{1}^{'2}+x_{2}^{2}x_{2}^{'2}+2x_{1}x'_{1}x_{2}x'_{2}=(x_{1}x'_{1})^{2} +(x_{2}x'_{2})^{2}+2x_{1}x'_{1}x_{2}x'_{2}
$$
Ora siamo certi che la funzione di kernel sia equivalente al prodotto delle trasformazioni

Tornando al codice, proviamo ora a effettuare la trasformazione $\varphi(x)$ esplicita nel codice:
```python
x3d = X[:,0]**2  #asse delle x è uno degli attributi al quadrato
y3d = np.sqrt(2)*X[:,0]*X[:,1]  #asse delle y è il prodotto per la radice di 2
z3d = X[:,1]**2  #asse delle z è l'altro attributo al quadrato
fig = plt.figure()  
ax = fig.add_subplot(111, projection='3d')  
ax.scatter(x3d,y3d,z3d,c=y,cmap = plt.cm.brg)
```
Otteniamo:
![[Pasted image 20250324140743.png]]
Come si vede è successo l'analogo di quello che è successo all'inizio con il dataset a una sola dimensione: tutti i punti blu convergono in un apice, intuibilmente separabile dal resto dei punti verdi con un piano che "taglia" l'apice dalla base dei punti. La funzione di questo piano sarà genericamente:
$$
 w_{1}x+w_{2}y+w_{3}z+b=0
$$
sostituendo le variabili con gli attributi di $\varphi(x)$
$$
 w_{1}x^{2}+w_{2}x^{'2}+w_{3}\sqrt{ 2 }xx'+b=0
$$
Che è esattamente quello che abbiamo scritto sul codice per ottenere il plot dei dati. Inoltre questa forma ricorda la scrittura della funzione ellittica: $ax^{2}+by^{2}+cxy+d=0$. Come vediamo tutto torna.

##### KERNEL POLINOMIALE

Prima di addentrarci nel codice il prof si sofferma su alcune delle librerie utilizzate:
- **TensorFlow**: Una delle librerie più diffuse per il deep learning, sviluppata da Google.
- **Keras**: Un'API di alto livello integrata in TensorFlow che semplifica la costruzione e l'addestramento delle reti neurali.
- **PyTorch**: Un'altra libreria popolare per il deep learning, sviluppata da Facebook AI, spesso preferita per la sua flessibilità e semplicità d’uso.
- 
Il Dataset che utilizziamo oggi è **MNIST**, un insieme di dati composto da immagini di cifre scritte a mano. Le caratteristiche principali di questo dataset sono:
- **Formato delle immagini**: 28 × 28 pixel in scala di grigi.
- **Classi**: 10 categorie, corrispondenti alle cifre da 0 a 9.
- **Origine**: Il dataset è stato creato negli anni '90 con l'obiettivo di fornire un benchmark per la classificazione di immagini.
Le immagini contenute nel dataset MNIST sono state ottenute digitalizzando le cifre scritte a mano da diverse persone. Il dataset è stato sviluppato per supportare la ricerca nella **computer vision**, in particolare nel riconoscimento automatico della scrittura.

L'obiettivo principale del dataset MNIST è quello di addestrare e testare algoritmi di classificazione delle immagini. Questo dataset è stato utilizzato in numerose competizioni di machine learning per sviluppare modelli sempre più accurati.
Uno dei primi modelli di successo su MNIST è stato basato su **reti neurali convoluzionali (CNN)**, un'architettura specializzata nell'elaborazione di immagini che affronteremo alla [[Lezione 11 - Reti Convoluzionali]]. Tali reti sono diventate lo standard per il riconoscimento di pattern visivi e verranno trattate in dettaglio nelle prossime lezioni.
Per ora, ci limiteremo a esplorare il dataset e usarlo per task più semplici del riconoscimento di ogni cifra.

Un altro elemento nuovo questa volta è l'introduzione del concetto di riduzione della dimensionalità. Un metodo molto utilizzato per questo scopo è **Principal Component Analysis (PCA)**.
PCA permette di trasformare i dati in un numero ridotto di componenti principali, eliminando la ridondanza. La libreria che utilizziamo per implementare PCA in Python è **Scikit-learn**.
L'uso di PCA è particolarmente utile quando si lavora con dataset ad alta dimensionalità, in quanto permette di migliorare l'efficienza degli algoritmi di machine learning riducendo la complessità computazionale
```python
import numpy as np  
from sklearn.svm import SVC  
import matplotlib.pyplot as plt  
import SVM_functions  
from tensorflow.keras.datasets import mnist  #importamo il dataset
from sklearn.decomposition import PCA #importiamo la PCA

(x_train, y_train), (x_valid, y_valid) = mnist.load_data()  #importiamo i dati da mnist
digit0 = 0 #consideriamo solo le cifre con 0 e 1
digit1 = 1  
I_train = np.where((y_train==digit0)+(y_train==digit1))  #il set di training sarà composto solo da cifre con 0 e con 1
y_train = y_train[I_train]  
x_train = x_train[I_train]  
I_valid = np.where((y_valid==digit0)+(y_valid==digit1))  #idem per il test set
y_valid = y_valid[I_valid]  
x_valid = x_valid[I_valid]  
  
x_train = x_train.astype('float32')  
x_valid = x_valid.astype('float32')  
x_train /= 255      # dividiamo per 255 per normalizzare, considerando che sono pixel con un valore numerico da 0 a 255 associato a un colore. 
x_valid /= 255  
n = x_train[0].size  
#il resto serve per visualizzare meglio   
x_train = x_train.reshape(x_train.shape[0], n)  
x_valid = x_valid.reshape(x_valid.shape[0], n)  
X = np.c_[x_train.T,x_valid.T]  
X = X.T  
y = np.concatenate((y_train,y_valid))  
  
print(f"X SHAPE:{X.shape}")  
print(f"y SHAPE:{y.shape}\n")  
  
pixels = X[0].reshape((28, 28))  
plt.imshow(pixels,cmap='gray')  
plt.show()
```
![[Pasted image 20250324144159.png]]
esempio di cifra in MNIST
```python
# PCA per la riduzione della dimensionalità  
pca = PCA(n_components=2)  
X_PCA = pca.fit_transform(X)  
X_PCA = X_PCA-np.min(np.min(X_PCA))  
  
# Divisione in training e validation set  
training_size = 300  
X_train = X_PCA[0:training_size]  
X_valid = X_PCA[training_size:X_PCA.shape[0]]  
Y_train = y[0:training_size]  
Y_valid = y[training_size:X_PCA.shape[0]]  
  
# Grafico training set  
  
plt.scatter(X_train[:,0], X_train[:,1], c=Y_train, cmap = plt.cm.brg)  
plt.show()
```
![[Pasted image 20250324145334.png]]
```python
#Come per la regressione polinomiale operiamo adesso un kernel polinomiale che ci darà una classificazione attraverso polinomi di grado crescente tramite un ciclo for
deg_max = 6  
train_err = [0] * deg_max  
valid_err = [0] * deg_max  
  
for i in range(deg_max):  
    clf = SVC(kernel = 'poly', degree = i+1, gamma = 'auto', C = 1)  
    fit = clf.fit(X_train, Y_train)  
    train_err[i] = 1 - clf.score(X_train, Y_train)  
    valid_err[i] = 1 - clf.score(X_valid, Y_valid)  
    plt.figure()  
    SVM_functions.SVM_plot(X_train,Y_train,clf,'degree '+str(i+1))  
    
```
![[Confronto grafici SVM.excalidraw.png]]
Come si constata anche ad occhio dal grado 3 in poi il miglioramento della divisione è praticamente nullo. 
```python
# Grafico degli errori al variare del grado del kernel  
degs = np.arange(1,deg_max+1)  
plt.figure()  
plt.plot(degs,train_err,degs,valid_err)  
plt.legend(['training error','validation error'])  
plt.show()
```
![[Pasted image 20250324145700.png]]

##### DATASET A SPIRALE

```python
import numpy as np  
from sklearn.svm import SVC  
import matplotlib.pyplot as plt  
import SVM_functions

#generiamo il dataset
train_size = 200  
length = 4 * np.pi  
sep = 1  
var = 0.5  
X,Y = SVM_functions.spirals_dataset(train_size,length,sep,var)  #funzione per la generazione del dataset a spirale
  
plt.scatter(X[:,0], X[:,1], c=Y, cmap = plt.cm.brg)
```
![[Pasted image 20250324150722.png]]
```python
#usiamo ora lo stesso codice usato nell'esempio precedente che sfrutta un kernel polinomiale
deg_max = 3  
for i in range(deg_max):  
    clf = SVC(kernel = 'poly', degree = i+1, gamma = 'auto', C = 1, max_iter=10000)  
    fit = clf.fit(X, Y)  
    SVM_functions.SVM_plot(X,Y,clf,'degree '+str(i+1))
```
![[confronto svm kernel spirale.png]]
come si può notare il kernel polinomiale, men che meno quello lineare, si adatta bene a questo tipo di dataset.
```python
#usiamo ora un Kernel gaussiamo (scritto sotto come rbf, radial basis function)
clf = SVC(kernel = 'rbf', gamma = 'auto', C = 1)  
fit = clf.fit(X, Y)  
SVM_functions.SVM_plot(X, Y, clf,'rbf')
```
![[Pasted image 20250324151401.png]]
Il kernel RBF è particolarmente utile quando i dati **non sono linearmente separabili in nessuno spazio polinomiale**, perché consente di **proiettare i dati in uno spazio di dimensione superiore**, dove le classi risultano separabili.

##### STUDIO VARIAZIONE PARAMETRO C

```python
#vogliamo ora studiare come varia l'operato di un modello SVM al variare del parametro C di peso degli slack
import numpy as np  
import matplotlib.pylab as plt  
from sklearn.svm import SVC  
import SVM_functions

#creiamo il dataset
a = 1.5  
train_size = 100  
X,Y = SVM_functions.twoclasses_dataset(a,train_size)  #dataset a due classi
  
valid_size = 200  
X_valid, Y_valid = SVM_functions.twoclasses_dataset(a,valid_size)  
  
plt.scatter(X[:,0], X[:,1], c=Y, cmap = plt.cm.brg)
```
![[Pasted image 20250324174117.png]]
```python
cs = np.arange(0.001,1,0.01) # contiene i valori del parametro C considerati  
csize = cs.size  
margins = np.zeros(csize)  #i margini sono identificati dai punti con c=0
score = np.zeros(csize)  #valuta il valore dei punti che cadono sul margine
best_score = 0  #miglior score corrente fra i vari kernel lanciati con c variabile
best_c = cs[0]  
supp_numbers = np.zeros(csize)  
  
# SVM con i vari valori di C  
for i in range(csize):  
    clf = SVC(kernel='linear', C=cs[i])  
    fit = clf.fit(X, Y)  
    margin = 1 / np.sqrt(np.sum(clf.coef_ ** 2))  # margin = 1/norm(w)  
    margins[i] = margin  
    score[i] = clf.score(X_valid,Y_valid)  
    supp_numbers[i] = clf.support_vectors_.shape[0]  
    if score[i] > best_score:  #l'if aggiorna i valori di best score 
        best_score = score[i]  
        best_clf = clf  
        best_c = cs[i]  
  
# Separazione ottenuta con il C che ottiene il minimo errore di validazione  
SVM_functions.SVM_plot(X,Y,best_clf,'Best value: C='+str(best_c))  
  
# Grafico dell'ampiezza del margine al variare del parametro C  
plt.plot(cs,margins)  
plt.xlabel('C')  
plt.ylabel('margin width')  
plt.show()  
  
# Grafico del numero di vettori di supporto del margine al variare del parametro C  
plt.plot(cs,supp_numbers)  
plt.xlabel('C')  
plt.ylabel('support vectors')  
plt.show()  
  
# Grafico dell'errore di classificazione sul validation set del margine al variare del parametro C  
plt.plot(cs,1-score)  
plt.xlabel('C')  
plt.ylabel('validation error')  
plt.show()
```
I 4 grafici che otteniamo sono:
![[4 grafici.png]]
Da destra a sinistra:
- SVM con margine best score
- ampiezza del margine al variare di C
- numero di SV al variare di C
- Errore empirico al variare di C

C controlla il bilanciamento tra:
- **Massimizzazione del margine** tra le classi.
- **Penalizzazione degli errori di classificazione**.
Se C è molto alto, il modello **penalizza fortemente gli errori**, cercando di separare i dati in modo più rigido. Se C è basso, il modello **permette qualche errore**, ma ottiene una separazione più generale.
Osservando i grafici ottenuti variando C, notiamo alcuni comportamenti interessanti:
- Con **C basso**, il modello è più flessibile, accetta alcuni errori di classificazione ma mantiene un margine più ampio.
- Con **C alto**, il modello diventa più rigido, cercando di separare i dati perfettamente, ma rischiando di andare in **overfitting**.
L'aspetto più interessante non è tanto il valore esatto di C che ottiene il punteggio migliore, ma **come la variazione di C influisce sulla separazione delle classi**:
- Quando **C è vicino a 0**, il modello concede più errori di classificazione e il margine diventa **più largo**. Questo significa che le **linee tratteggiate** (che delimitano il margine) si allargano, includendo più punti all'interno della zona di margine.
- Quando **C aumenta**, il modello diventa più rigido, cercando di **minimizzare le classificazioni errate**. Di conseguenza, i margini diventano **più stretti**, e il modello tende a separare le classi in modo più rigoroso.
Questa osservazione **conferma esattamente l'intuizione teorica** che avevamo discusso in precedenza: un valore di C più alto corrisponde a una separazione più rigida, mentre un valore più basso concede più flessibilità al modello.
Osserviamo il grafico che mostra l’errore al variare di **C**. Notiamo che:
- L'errore non cambia drasticamente con l’aumento di **C**.
- A un certo punto, l'errore diminuisce leggermente (passando da **0.010 a 0.008**), ma la variazione è **molto ridotta**.
- La riduzione dell’errore è minima rispetto all'aumento della rigidità del modello.
Questa osservazione ci porta a una conclusione importante: **aumentare eccessivamente C non sempre porta a un miglioramento significativo delle prestazioni**, e può anzi rendere il modello più complesso senza un reale beneficio in termini di accuratezza.

L'esperimento viene perfezionato dal prof in una parte di codice che vi tralascio, infatti l'incremento lineare dei 3 casi usati nel codice è troppo piccolo per applicare modifiche sostanziali nel risultato del SVM. Queste saranno più evidenti se procediamo ad aumentare il valore di C in maniera esponenziale. 

##### ANOMALY DETACTION CON ONE CLASS SVM
Finora abbiamo utilizzato il modello **SVC (Support Vector Classifier)** per la classificazione. Tuttavia, esistono varianti di SVM che possono essere applicate a diversi tipi di problemi.
Ad esempio:
- **SVR (Support Vector Regression)**: per problemi di regressione.
- **One-Class SVM**: utilizzato per problemi di **Anomaly Detection**.

L’**Anomaly Detection** è il processo di identificazione di dati che si discostano significativamente dalla distribuzione generale. Un'anomalia è un dato che appare **molto distante dagli altri**, suggerendo che potrebbe essere stato generato da un **meccanismo diverso** rispetto alla maggior parte della popolazione.
Quindi similmente al SVC anche nell'anomaly detection noi andiamo a creare 2 classi "anomalo" e "non anomalo" (prima erano "giusto" e "sbagliato"), ma differentemente dalla classificazione il processo qui è **non supervisionato**, ovvero non conosciamo il numero di labels a priori dell'analisi dei dati.

<span style="color:rgb(0, 176, 240)">(Ripasso da data mining: un'analisi si dirà supervisionata se conosciamo già a priori il numero delle classi a cui i dati appartengono e si tratterà solo di classificarli correttamente. Un'analisi non supervisionata è invece induttiva, a partire dai dati delineiamo una serie di classi per distanza comune tra i punti del dataset)</span>

<span style="color:rgb(0, 176, 240)">Vi riporto il codice ma sarà vagamente commentato perché il prof non vi ci sofferma molto</span>
```python
import numpy as np  
from sklearn.svm import OneClassSVM  
import matplotlib.pyplot as plt  
import SVM_functions  
from tensorflow.keras.datasets import mnist  
from sklearn.decomposition import PCA

# DATASET ONE-CLASS  
normals_train = 100  
normals_test = 100  
anomalies = 10  
a = 3  
x_train,x_test,y_test = SVM_functions.one_class_dataset(a,normals_train,normals_test,anomalies)

clf = OneClassSVM(kernel='poly',degree=4,nu=0.9,gamma='auto')  #come si vede la funzione cambia da una normale SVM a una one-class, in quanto deve congiungere verso una sola classe che raggruppa la maggioranza dei dati e il resto saran anomalie
clf.fit(x_train)

#stampa della figura del training set
plt.figure()  
plt.scatter(x_train[:, 0], x_train[:, 1],c=np.array(normals_train*[0]), cmap=plt.cm.brg)  
plt.title('TRAINING SET')  
ax = plt.gca()  
xlim = ax.get_xlim()  
ylim = ax.get_ylim()  
xx = np.linspace(xlim[0]*2.5, xlim[1]*2.5, 200)  
yy = np.linspace(ylim[0]*2.5, ylim[1]*2.5, 200)  
YY, XX = np.meshgrid(yy, xx)  
xy = np.vstack([XX.ravel(), YY.ravel()]).T  
Z = clf.decision_function(xy).reshape(XX.shape)  
ax.contour(XX, YY, Z, colors='k', levels=[-1, 0, 1], linestyles=['--', '-', '--'])

#stampa della figura del test set
plt.figure()  
plt.scatter(x_test[:, 0], x_test[:, 1],c=y_test, cmap=plt.cm.brg)  
plt.title('TEST SET')  
ax = plt.gca()  
xlim = ax.get_xlim()  
ylim = ax.get_ylim()  
xx = np.linspace(xlim[0], xlim[1], 200)  
yy = np.linspace(ylim[0], ylim[1], 200)  
YY, XX = np.meshgrid(yy, xx)  
xy = np.vstack([XX.ravel(), YY.ravel()]).T  
Z = clf.decision_function(xy).reshape(XX.shape)  
ax.contour(XX, YY, Z, colors='k', levels=[-1, 0, 1], linestyles=['--', '-', '--'])
```
![[one class.png]]
(nel training le anomalie, ovvero i punti in verde non sono segnate per un qualche errore nel codice)
i punti in blu fuori dal cerchio saranno le false anomali, ovvero dati soggetti ad errore di classificazione.