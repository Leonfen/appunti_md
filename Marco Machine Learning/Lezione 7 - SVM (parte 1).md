Lezione 7 - 11.03.2025
##### SUPPORT VECTOR MACHINE - SVM
Definiamo il margine come la minima distanza di un istanza del training set dall'iperpiano:
$$
mind(x_{i},h_{w})=min{|<x_{i},w>| \over {||w||}}
$$
---
###### DIMOSTRAZIONE DISTANZA DALL'IPERPIANO:
![[Dimostrazione distanza.png]]
possiamo separare i termini del prodotto scalare come segue:
$$<w,x_{0}>+t<w,w>+b=0$$ con $|w|^{2}$ modulo del vettore w
$$<w,x_{0}> +t |w|^{2} +b = 0$$
ricaviamoci _t_ 
$$t= -{{<w,x_{0}>+b} \over {|w|^{2}}}$$
ricaviamoci ora $x_{p}$ sostituendo t nella formula:
$$x_{p}=x_{0}+tw$$
$$x_{p} = x_{0} - {{<w,p>+b} \over {|w|^{2}}}\times w $$
$$d(x_{0}, x_{p})=||x_{0}-x_{p}||={(<w,x_{0}>+b)\over {||w||^{2}}} \times ||w||= {(<w,x_{0}>+b)\over {||w||}}$$

---
Nella [[Lezione 4 - Perceptron]] abbiamo introdotto una notazione più compatta per descrivere i classificatori lineari. In particolare, abbiamo visto che l'equazione del classificatore può essere riscritta utilizzando la funzione segno: $$f(x):  y= \text{sign}(w \cdot x  + b)$$[^1]
Tramite questa funzione abbiamo poi stabilito la divisione del dataset in 2 classi in base alla disequazione: $y_{i}(w \cdot x_{i} + b) \geq 1$[^2]. Quindi possiamo, rispetto alla divisione delle classi, riscrivere il margine come: 
$$
min{{(y_{i}(<x_{i},w>)} \over {||w||}}
$$
questa è la scrittura compatta del margine e noi vogliamo minimizzare il margine il più possibile, perché se l'iperpiano separatore è molto vicino ai dati di addestramento, un piccolo cambiamento nei dati potrebbe causare errori di classificazione ma aumenterebbe la sensibilità del modello (inteso che una più piccola variazione dello spostamento dei dati potrebbe causare classificazioni erronee)[^3].
Se invece troviamo un iperpiano che mantiene la massima distanza possibile dai punti di entrambe le classi, il modello sarà più _robusto_ rispetto a variazioni nei dati di test[^4]. Questo significa che piccole perturbazioni nei dati di input non porteranno facilmente a errori di classificazione.
In altre parole:
- **Un margine più grande** → **Modello più robusto**
- **Un margine più piccolo** → **Modello più sensibile a variazioni nei dati**

Nel SVM a noi interessa trovare la funzione $h_{w^*}$[^5] che massimizzi il margine ovvero la funzione che restituisca un modello di classificazione il più robusto possibile.

Se vale la separazione dell'iperpiano $y_{i}<w,x_{i}> \geq 1$, possiamo massimizzare il margine, minimizzando la norma ||w|| al denominatore. La norma però ha cattive proprietà di ottimizzazione, quindi si preferisce minimizzare il quadrato.
(<span style="color:rgb(0, 176, 240)">Il prof non lo dice, ma si preferisce perché il calcolo della norma richiede una radice quadrata e lo studio della derivata è molto meno agevole rispetto a quello di una funzione convessa[^6]. Inoltre minimizzare il quadrato equivale a minimizzare la norma direttamente</span>)

La formulazione del problema diventa ora:
$$
\text{Funzione obbiettivo }w^* : \ \min(||w||^2)
$$
$$
\text{vincoli: } \text{ } y_{i}(w \cdot x_{i} + b) \geq 1
$$
è dunque un problema di ottimizzazione quadratica con vincoli lineari per il quale esistono algoritmi di risoluzione efficienti[^7]. I vincoli sono gli stessi del problema di ottimizzazione lineare, cambia la funzione obbiettivo che è in questo caso la minimizzazione della norma al quadrato.

Differentemente dalla programmazione lineare questo SVM funziona <span style="color:rgb(192, 0, 0)">solo su set separabili</span>, quindi trova il migliore iperpiano per separare il dataset se e solo se esiste almeno un iperpiano che rispecchi i criteri.
Questo tipo di descrizione del SVM, vista finora è chiamata **Hard SVM**. I margini in questo caso sono rigidi, ovvero la distanza tra l'iperpiano e piani paralleli tangenti ai punti del dataset più vicini. 

Vogliamo oltrepassare questo tipo di vincolo. Per far ciò introduciamo per ogni i una variabile di **slack** $\xi_{i} \geq 0$[^8] che misurerà l'entità della violazione del margine rigido per $x_{i}$. In altre parole il punto $x_{i}$ si trova dalla parte "giusta" o dalla parte "sbagliata" al più di $\xi_{i}$:
$$y_{i}<w,x_{i}> \geq 1- \xi_{i}$$ 
In questo modo la condizione sulla classificazione rientra in un intervallo di valori $[1- \xi,1]$ di distanza dal margine, entro cui l'assegnazione della classe è incerta ma comunque viabile.
Aumentando quanto vogliamo lo slack sicuramente renderemo più flessibile SVM perché  aumenteremo il numero di dati classificabili correttamente anche se leggermente fuori il margine, ma aumenteremmo di molto le misclassificazioni effettive. 

Definiamo i vettori di supporto come i punti tangenti ai piani definiti dal margine del SVM, almeno nel Hard SVM, ovvero i punti più vicini al nostro iperpiano[^9]. 
Nel caso di un Soft SVM i vettori di supporto sono tutti i dati che non rientrano nelle due categorie: quindi sono per esempio a distanza minore del margine oppure sono misclassificate nella categoria opposta. ![[Pasted image 20250317160250.png]]
Una proprietà opportunamente considerabile è quanto peso dare alla variabile di slack. Si usa per questo un parametro _C_. Se $C \to 0$ i margini sono più larghi, quindi diamo poco peso alle misclafficazioni (ne ammettiamo tante). Riscriviamo la funzione obbiettivo come:
$$
(w^*, \xi)= min_{w, \xi}(  ||w||^{2} + {C \over m} \sum_{i=1}^m{\xi_{i}})
$$
Poiché ora accettiamo la possibilità di errori, l’obiettivo del modello diventa una combinazione di due termini:
1. **Minimizzazione della norma di $w$** per mantenere il margine ampio.
2. **Minimizzazione della somma delle variabili di slack** per limitare gli errori di classificazione.
La Soft-SVM ha una formulazione per il problema di minimizzazione del tipo duale. La **formulazione duale** è un approccio utilizzato nella risoluzione di problemi di ottimizzazione. Consiste nel trasformare il problema originale (detto "problema primale") in un problema equivalente, chiamato appunto "problema duale". Questa trasformazione consente di sfruttare proprietà matematiche che possono rendere il problema più facile da risolvere o più adatto a certi algoritmi.

Nel contesto delle SVM la funzione obiettivo diventa:
$$
min_{\alpha \in R}\sum_{i=1}^m \sum_{j=1}^m\alpha_{i}\alpha_{j}<x_{i},x_{j}> +{C \over m} \sum_{i=1}^m max\left( 0,1-\sum_{j=1}^m \alpha_{i}<x_{i},x_{j}> \right)
$$

1. Invece di minimizzare direttamente il valore di $||w\|^2$ nel problema primale, si introduce un insieme di **moltiplicatori di Lagrange** $\alpha_i$[^10] per trasformare il problema in termini di questi coefficienti.
2. Il problema duale dipende solo dai **prodotti scalari** tra punti del dataset, cioè $<x_{i},x_{j}>$ . Questo è un grande vantaggio, perché consente di utilizzare i **kernel** per gestire dati non linearmente separabili nello spazio originale. Ma questo punto sarà chiarito nella prossima lezione
3. La soluzione duale fornisce informazioni dirette sui **vettori di supporto**: L'iperpiano ottimale si può scrivere come:
$$
w^*=\sum_{i=0}^m{\alpha_{i}x_{i}}
$$
    dove gli $\alpha_{i}$ saranno tutti nulli eccetto quelli relativi ai vettori di supporto. Da qui possiamo intuire che sono preferiti gli iperpiani che considerano il minor numero di vettori di supporto, in quanto riducono la complessità dell'iperpiano. 
Quindi, la formulazione duale riduce il problema a calcoli basati sulle interazioni tra i dati, anziché dipendere direttamente dalle dimensioni dello spazio.

###### PARTE DI CODICE

Il prof introduce il codice con cui utilizziamo gli SVM su Colab (o python), che però approfondiremo nelle lezioni successive.

Anzitutto per queste parti di codice il prof ci da un file "SVM_functions" contenente tutte le funzioni ad hoc fatte dal prof poter plottare i dataset è i risultati degli SVM e per poter generare randomicamente dataset peculiari (dataset concentrici, a spirale, a singola classe etc) utili solo ai fini didattici.

Il prof si sofferma poi sulla libreria "_Scikit-Learn_", che fornisce strumenti per la creazione e l’addestramento del modello SVM. Inoltre, possiamo definire alcune funzioni ausiliarie per generare dataset sintetici e visualizzare i risultati. Applichiamo dunque a un dataset lineare un modello di classificazione con soft SVM:
```python
import matplotlib.pylab as plt  
import numpy as np  
from sklearn.svm import SVC  
import SVM_functions


a = 1  # Punto verso il quale vengono traslati i valori del dataset; classe 1 in basso a destra, in questo caso, dal punto (1, 1); classe 2 in alto a sinistra, in questo caso, dal punto (1, 1)
train_size = 100  # Numero di punti contenuti nella classe 1 e nella classe 2 (200 punti in totale)
X,y = SVM_functions.twoclasses_dataset(a,train_size)  #generiamo un dataset lineare con due classi del tutto randomicamente
print("X.shape = ",X.shape)  
print("y.shape = ",y.shape)  
plt.scatter(X[:,0], X[:,1], c=y, cmap = plt.cm.brg) #stampiamo per visualizzare il dataset

clf = SVC(kernel = 'linear',C=1000)  #usiamo la funzione SVC di scikit-learni
'''in questo caso abbiamo una funzione di kernel "lineare" (vedremo nella prossima lezione cos'è) e il peso C degli slack è impostato a 100'''
clf_fit = clf.fit(X, y)  # Alleniamo il dataset
  
plt.figure()  # Accediamo alla figure (un cavas vuoto) di matplotlib
SVM_functions.SVM_plot(X, y, clf, 'linear separation') #plottiamo il grafico e lo nominimamo "linear separation"
```
Otteniamo:
![[Confronto con SVM.excalidraw.png]]
Le due classi (verdi e blu) sono separati dalla linea nera (iperpiano basato su una funzione lineare) i margini sono rappresentati dalla linea tratteggiata. I vettori di supporto, come da definizione per i soft SVM, sono cerchiati in nero e sono:
- i punti classificati erroneamente nell'altra classe
- i punti sull'iperpiano
- i punti sui margini o oltre i margini dell'iperpiano

Il resto del codice spiega i dettagli della classificazione:
```python
'''troviamo e stampiamo il coefficiente angolare e l'intercetta della funzione che identifica l'iperpiano'''
w = clf.coef_[0]  
print(f"w: {w}")  
b = clf.intercept_[0]  
print(f"b: {b}")

'''mostriamo i valori associati alle 2 classi sull'asse x (otterremo in stampa degli array lunghissimi con tutti i dati)'''
cls_1 = clf.decision_function(X)  
cls_1
'''stessa cosa ma coi punti presi dall'iperpiano'''
cls_2 = np.inner(X,w) + b  
cls_2

'''stampiamo ora la ditanza dei punti dall'iperpinao, secondo la formula vista ad inizio lezione'''
nw = np.linalg.norm(w)  #norma di w
dist = clf.decision_function(X)/nw  
print(dist)

'''riportiamo ora i vettori di supporto, i loro indici e il loro numeor totale'''
sup_vec = clf.support_vectors_  
print(sup_vec)  
sup_vec_idx = clf.support_  
print(sup_vec_idx)  
n_sup_vec = clf.n_support_  
print(n_sup_vec)

'''stampiamo tutti gli alpha (coefficienti di ottimizzazione duale) dei punti del dataset. Come si è visto nella formalizzazione del modello gli alpha sono 2, e così per ogni punto avremo una coppia di valori'''
alpha = clf.dual_coef_  
print(alpha)

'''stampiamo ora solo quelli relativi ai vettori di supporto. Come detto questi coefficienti sono uguali per tutti i vettori di supporto'''
w1 = np.dot(alpha,sup_vec)  
print(w1)

'''infatti il risultato che ottieniamo è [[1.00085035 1.18830044]], ovvero i valore dei due coefficienti di ottimizzazione realtivi ai vettori di supporto'''
```

[^1]: Si ricordi che le due diciture sono identiche: la differenza sta nel loro uso per la creazione di vincoli.

[^2]: Il vincolo per il problema di ottimizzazione lineare

[^3]: <span style="color:rgb(255, 104, 204)">  Essendo l'iperpiano separatore la linea di classificazione che divide le due label, più vicini (all'iperpiano) sono i punti da classificare, più un minimo spostamento di questa linea potrebbe mal-classificare i punti. </span>

[^4]: E quindi più affidabile

[^5]: La generica funzione $h_{w}$ rappresenta una qualsiasi ipotesi, e quindi un qualsiasi iperpiano, quindi, la $h_{w^*}$ ne rappresenta invece la migliore ipotesi possibile in questo spazio. 
	>**NB. Il calcolo del miglior iperpiano è praticamente impossibile dato l'elevato costo computazionale in dataset reali**

[^6]: <span style="color:rgb(255, 104, 204)">Il calcolo della norma (euclidea) avrà una complessità computazionale lineare</span> $O(n)$ <span style="color:rgb(255, 104, 204)">coinvolgendo solo somme, moltiplicazioni e radici. Il calcolo della derivata, invece, richiede di calcolare il gradiente di ognuna delle</span> $n$ <span style="color:rgb(255, 104, 204)">variabili della funzione. La complessità sarà quindi di</span> $O(nm)$<span style="color:rgb(255, 104, 204)">, dove</span> $m$ <span style="color:rgb(255, 104, 204)">sarà il numero di funzioni da dover derivare.  </span>
 
[^7]: A complessità computazionale lineare.

[^8]: Per chiarire: questo è letteralmente l'errore che che si riesce a tollerare

[^9]: Essendo questi gli ultimi punti che possono essere, per definizione, classificati effettivamente (si vedrà dopo che, nella soft SVM, si avranno i vettori di supporto contenuti anche all'interno dei margini)

[^10]: Questi "moltiplicatori di Lagrange" sono in realtà una serie di valori disposti a matrice, di dimensione uguale al numero totale di punti. 
	>**NB.  solamente i vettori di supporto (i punti contenuti all'interno dei margini, mal classificati o tangenti ai margini) avranno valori di moltiplicatori di Lagrange diversi da 1**
