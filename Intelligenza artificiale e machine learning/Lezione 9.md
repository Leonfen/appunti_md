#progetto_machine_learning 
# Gestione del dataset e configurazione dell'ambiente di lavoro
Per lavorare con il dataset, è fondamentale configurare correttamente l'ambiente di lavoro. Il primo passo è montare il proprio Google Drive per accedere ai file necessari. Per farlo, utilizziamo il comando: 
```python
from google.colab import drive
drive.mount('/content/drive')
```
Successivamente, è necessario verificare che la directory corretta sia stata impostata, utilizzando il modulo `os` in Python:
```python
import os
os.chdir('/content/drive/My Drive/percorso_del_dataset')
```
Questa operazione permette al sistema di accedere alla cartella in cui sono contenuti i dati, facilitando così il caricamento e la manipolazione del dataset.
## Librerie utili al machine learning
Oggi analizzeremo un esperimento legato alla regressione polinomiale utilizzando le librerie principali per il machine learning. Tra le librerie più utilizzate troviamo:
- **TensorFlow**: Una delle librerie più diffuse per il deep learning, sviluppata da Google.
- **Keras**: Un'API di alto livello integrata in TensorFlow che semplifica la costruzione e l'addestramento delle reti neurali.
- **PyTorch**: Un'altra libreria popolare per il deep learning, sviluppata da Facebook AI, spesso preferita per la sua flessibilità e semplicità d’uso.
Tra TensorFlow e PyTorch, quest'ultimo è spesso scelto per la ricerca accademica, grazie alla sua struttura più intuitiva. Tuttavia, nel nostro esperimento utilizzeremo **TensorFlow con la sua API Keras**, che offre un'interfaccia più semplice per l'implementazione dei modelli.
### Dataset MNIST: un benchmark per il riconoscimento delle cifre
Uno dei dataset più utilizzati per la classificazione delle immagini è **MNIST**, un insieme di dati composto da immagini di cifre scritte a mano. Le caratteristiche principali di questo dataset sono:
- **Formato delle immagini**: 28 × 28 pixel in scala di grigi.
- **Classi**: 10 categorie, corrispondenti alle cifre da 0 a 9.
- **Origine**: Il dataset è stato creato negli anni '90 con l'obiettivo di fornire un benchmark per la classificazione di immagini.
Le immagini contenute nel dataset MNIST sono state ottenute digitalizzando le cifre scritte a mano da diverse persone. Il dataset è stato sviluppato per supportare la ricerca nella **computer vision**, in particolare nel riconoscimento automatico della scrittura.
### Scopo e applicazioni del dataset MNIST
L'obiettivo principale del dataset MNIST è quello di addestrare e testare algoritmi di classificazione delle immagini. Questo dataset è stato utilizzato in numerose competizioni di machine learning per sviluppare modelli sempre più accurati.
Uno dei primi modelli di successo su MNIST è stato basato su **reti neurali convoluzionali (CNN)**, un'architettura specializzata nell'elaborazione di immagini. Tali reti sono diventate lo standard per il riconoscimento di pattern visivi e verranno trattate in dettaglio nelle prossime lezioni.
Per ora, ci limiteremo a esplorare il dataset e a visualizzare alcune immagini di esempio.
#### Riduzione della dimensione dei dati con PCA
Un altro concetto fondamentale nel machine learning è la **riduzione della dimensionalità**, che consente di semplificare i dati senza perdere informazioni rilevanti. Un metodo molto utilizzato per questo scopo è **Principal Component Analysis (PCA)**.
PCA permette di trasformare i dati in un numero ridotto di componenti principali, eliminando la ridondanza. La libreria che utilizziamo per implementare PCA in Python è **Scikit-learn**, in particolare il modulo `decomposition`:
```python
from sklearn.decomposition import PCA
```
L'uso di PCA è particolarmente utile quando si lavora con dataset ad alta dimensionalità, in quanto permette di migliorare l'efficienza degli algoritmi di machine learning riducendo la complessità computazionale.
Nei problemi di machine learning, l'elevata quantità di dati e la loro complessità possono rappresentare un ostacolo significativo. Per affrontare questo problema, vengono utilizzati diversi metodi di riduzione della dimensionalità, tra cui **Principal Component Analysis (PCA)**.
L'idea alla base della PCA è quella di ridurre la dimensione del dataset mantenendo il massimo delle informazioni possibili. Supponiamo di avere un dataset con **D dimensioni**: possiamo utilizzare la PCA per proiettarlo in uno spazio di dimensione inferiore, minimizzando la perdita di informazioni. Questo metodo è particolarmente utile per eliminare variabili ridondanti o poco significative, migliorando così l'efficienza computazionale e facilitando la visualizzazione dei dati.
### Eliminazione dei componenti poco rilevanti
La PCA funziona selezionando i **componenti principali**, ovvero le direzioni lungo le quali i dati mostrano la massima varianza. L'obiettivo è mantenere i componenti più informativi ed eliminare quelli che contribuiscono poco alla variazione complessiva dei dati.
Un esempio di applicazione della PCA si trova nel trattamento delle immagini: in questo caso, molte delle informazioni contenute in un'immagine possono risultare ridondanti. L'utilizzo della PCA permette di ridurre la quantità di attributi mantenendo la struttura essenziale dell'immagine.
#### Lavorare con un dataset semplificato: MNIST (classi 0 e 1)
Per semplificare il problema, oggi lavoreremo con una versione ridotta del dataset **MNIST**, che contiene immagini di cifre scritte a mano. Invece di considerare tutte le 10 classi (da 0 a 9), selezioneremo solo le immagini corrispondenti alle cifre **0 e 1**. Questo ci permette di trattare il problema come una classificazione **binaria**, facilitando l'analisi e la rappresentazione dei dati.
#### Normalizzare dei dati
Per migliorare le prestazioni degli algoritmi di machine learning, è necessario **normalizzare i dati**. Abbiamo già affrontato il concetto di normalizzazione nel contesto della regressione lineare, ma in questo caso utilizzeremo un metodo più semplice.
Poiché sappiamo che i pixel delle immagini hanno valori compresi tra **0 e 255**, possiamo normalizzarli semplicemente **dividendo per 255**. $$X_{\text{normalizzato}} = \frac{X}{255}$$In questo modo, tutti i valori del dataset saranno compresi nell'intervallo **[0,1]**, rendendo più stabile l'addestramento del modello.
#### Proiezione in uno spazio bidimensionale con PCA
Un altro obiettivo della nostra analisi è rappresentare i dati in **due dimensioni** per poterli visualizzare in un grafico. Attualmente, le immagini di MNIST sono rappresentate da matrici **28 × 28**, ovvero **784 dimensioni**.
Utilizzando la PCA, possiamo ridurre la dimensionalità del dataset da **784 a 2**, ottenendo una rappresentazione bidimensionale con la **minor perdita possibile di informazione**. Questo ci permetterà di osservare come le classi 0 e 1 si distribuiscono nello spazio dopo la trasformazione.
L'intero processo può essere suddiviso nei seguenti tre passaggi principali:
1. **Selezione delle classi**: estraiamo solo le immagini delle cifre 0 e 1 dal dataset.
2. **Normalizzazione**: dividiamo i valori dei pixel per 255 per riportarli nell'intervallo [0,1].
3. **Proiezione bidimensionale con PCA**: riduciamo la dimensionalità dei dati da 784 a 2 per una migliore visualizzazione.
### Divisione del dataset in training e test set
Il dataset MNIST che utilizziamo è già pre-diviso in **training set e test set**. In particolare:
- `X_train` e `y_train` contengono i dati di addestramento (immagini e relative etichette).
- `X_test` e `y_test` contengono i dati di test, utilizzati per valutare il modello.
Questa suddivisione è stata effettuata automaticamente dalla libreria, quindi non dobbiamo preoccuparci di dividere manualmente i dati. Il vantaggio è che possiamo iniziare direttamente l'addestramento e la valutazione del modello senza ulteriori pre-processing.
#### Analisi della separazione delle classi con kernel polinomiale
L'obiettivo dell'esperimento è testare **diversi gradi del kernel polinomiale** per osservare come cambia la separazione tra le classi nel nostro dataset. In particolare, proveremo ad applicare **kernel polinomiali di grado crescente**, partendo da 2 fino ad arrivare a 6.
Analizzeremo come queste trasformazioni influenzano la separazione tra le classi e valuteremo quale grado produce la migliore suddivisione dei dati.
#### Visualizzazione della separazione tra le classi
Il codice che utilizziamo genera due grafici:
1. **Primo grafico**: mostra la separazione delle classi nel **training set**, evidenziando come il modello classifica i dati di addestramento.
2. **Secondo grafico**: rappresenta la separazione delle classi nel **test set**, permettendoci di valutare la capacità di generalizzazione del modello.
Per il momento, abbiamo commentato l’ultima riga del codice che genera il secondo grafico. Iniziamo quindi analizzando la separazione all’interno del **training set**.
#### Risultati dell'analisi con diversi gradi del Kernel polinomiale
##### Grado 1 (Separazione lineare)
Nel caso di un **kernel lineare (grado 1)**, il modello riesce a separare quasi perfettamente le due classi. L’unico errore è un **punto verde misclassificato**, posizionato nella regione sbagliata. Il modello ha individuato **sei vettori di supporto**, che definiscono il confine decisionale. Complessivamente, la separazione è abbastanza buona, ma presenta alcune limitazioni.
##### Grado 2 (Kernel polinomiale quadratico)
Con un **kernel di grado 2**, la separazione inizia a curvare leggermente, cercando di adattarsi meglio ai dati. Tuttavia, il punto verde erroneamente classificato nel primo caso rimane ancora nella regione sbagliata.
Questo indica che l’aumento della complessità del modello non ha ancora portato a un miglioramento significativo nella classificazione di questo particolare punto.
##### Grado 3 (kernel polinomiale cubico)
Quando utilizziamo un **kernel di grado 3**, notiamo la formazione di **doppie curve** nel confine decisionale. Il modello sta cercando di adattarsi meglio alla distribuzione dei dati, riducendo la distanza del punto verde dal confine. Tuttavia, questo punto rimane comunque dalla parte sbagliata, anche se più vicino alla separazione tra le classi.
##### Grado 4 (Kernel polinomiale quartico)
A partire da **grado 4**, il modello riesce finalmente a **classificare correttamente tutti i punti**, compreso quello verde che finora era rimasto nella zona sbagliata. Per ottenere questo risultato, la separazione tra le classi è diventata **più complessa**, con curve accentuate che seguono meglio la distribuzione dei dati.
##### Grado 5 e 6 (Kernel ad alta complessità)
Nei gradi **5 e 6**, la separazione tra le classi si mantiene corretta e il punto verde resta classificato nella regione giusta. Tuttavia, la complessità del modello continua ad aumentare. Questo potrebbe portare a **overfitting**, ovvero un’eccessiva adattabilità ai dati di training, con il rischio di peggiorare la generalizzazione sul test set.
#### Miglior grado di kernel
Ora che abbiamo analizzato le separazioni ottenute con diversi gradi, sorge una domanda: **qual è la migliore separazione tra quelle osservate?**
Alcuni hanno votato per il **grado 4**, in quanto è il primo in cui tutte le classi risultano perfettamente classificate. Tuttavia, dobbiamo considerare un aspetto importante: **il punto verde misclassificato nei primi esperimenti era davvero rappresentativo della classe blu?**
Osservando la distribuzione generale dei dati, questo punto sembra più vicino alla regione della classe blu rispetto alla classe verde. Forzare il modello a classificarlo come verde potrebbe essere un errore, portando a un modello eccessivamente complesso e poco generalizzabile.
Per verificare questa ipotesi, analizzeremo il **grafico della separazione nel test set**, che ci permetterà di valutare la reale capacità del modello di generalizzare su dati nuovi.
### Valutazione della separazione sul test set
Dopo aver analizzato la separazione delle classi nel **training set**, ora osserviamo come il modello si comporta nel **test set**. Questo ci permette di valutare la **capacità di generalizzazione** del modello, ovvero la sua efficacia nel classificare dati nuovi mai visti durante l'addestramento.
Osservando il test set, notiamo che ci sono diversi **punti misclassificati**, sia verdi che blu. In particolare, alcune regioni del grafico mostrano delle anomalie: alcune aree verdi sono state catturate correttamente, mentre alcuni punti blu risultano essere stati erroneamente classificati come verdi. Tuttavia, nel complesso, la separazione non sembra essere completamente errata.
### Analisi delle curve di separazione nei diversi gradi del kernel
#### Grado 2: un buon compromesso
Il **kernel di grado 2** introduce una **piccola curva** nel confine decisionale. Questa modifica potrebbe sembrare marginale, ma in realtà aiuta a gestire meglio alcune aree del dataset, migliorando la classificazione di determinati punti. In alcuni casi, il grado 2 sembra fornire una separazione più efficace rispetto al grado 1, in particolare nella gestione di alcuni punti critici.
#### Grado 3 e 4: curve più accentuate
A partire dal **grado 3**, il confine decisionale inizia a presentare **curve più pronunciate**, adattandosi sempre di più ai dati di training. Con il **grado 4**, questa tendenza si accentua ulteriormente: il modello cerca di inglobare anche quei punti che in precedenza risultavano misclassificati. Tuttavia, questo comportamento potrebbe portare a un fenomeno noto come **overfitting**, ovvero un adattamento eccessivo ai dati di training che compromette la generalizzazione ai nuovi dati.
#### Grado 5 e 6: overfitting evidente
Nei gradi superiori (5 e 6), il modello mostra una separazione molto precisa nel training set, ma nel test set emergono problemi. Il modello si è adattato troppo ai dati di addestramento, al punto che la sua capacità di classificare nuovi dati peggiora.
#### Qual è il miglior modello
Ora che abbiamo analizzato le separazioni ottenute con diversi gradi del kernel, la domanda è: **qual è il miglior grado per ottenere una buona generalizzazione?**
Per rispondere, calcoliamo l'errore sia sul **training set** che sul **test set**.
- La **linea azzurra** rappresenta l'errore nel training set: si riduce progressivamente fino a diventare quasi nullo a partire dal **grado 4**.
- La **linea arancione** rappresenta l'errore nel test set: mostra un comportamento diverso. Notiamo che l'errore aumenta nei gradi più alti, indicando che il modello sta soffrendo di **overfitting**.
Il risultato sorprendente è che il **miglior modello in termini di generalizzazione è quello di grado 2**.
L’**overfitting inizia già dal grado 2**, il che significa che il modello ha iniziato a sovradattarsi ai dati di training fin dalla prima curva generata per inglobare quel famoso **punto verde** misclassificato.
Pertanto, nonostante i modelli di grado superiore separino meglio il training set, il **grado 1 o 2** risultano essere la scelta migliore per garantire un buon equilibrio tra accuratezza e generalizzazione.
### Come identificare l'overfitting in un contesto reale
L’overfitting è un problema comune nel machine learning. Ma come possiamo individuarlo **quando non abbiamo un test set di riferimento**?
Nella pratica, spesso non disponiamo di un dataset separato per il testing, quindi dobbiamo adottare delle strategie per stimare la capacità del modello di generalizzare. Uno dei metodi più utilizzati è la **validazione incrociata (cross-validation)**, che prevede la suddivisione del dataset in **training set** e **validation set**.
#### Utilizzo del validation set
Per valutare le prestazioni del modello senza un test set separato, si utilizza un **validation set**, che viene ricavato dai dati di training. L'idea è quella di:
1. Suddividere il dataset in due parti:
    - Una parte (ad esempio il **70% o 80% dei dati**) viene utilizzata per l’**addestramento** del modello.
    - Il restante **30% o 20%** viene usato per la **validazione**.
2. Allenare il modello sulla parte di training e **valutarlo sulla parte di validation**.
3. Osservare l'andamento dell'errore: se l'errore nel training set diminuisce, ma quello nel validation set aumenta, significa che il modello sta andando in **overfitting**.
#### Considerazioni sulla divisione del dataset e k-fold cross validation
Nel nostro esempio, la divisione del dataset tra **training set e validation set** è stata impostata in modo non convenzionale, assegnando una percentuale molto bassa ai dati di training e una più alta ai dati di validazione. In genere, si fa il contrario, poiché è importante che il modello abbia abbastanza dati per apprendere correttamente. Tuttavia, in alcuni casi, questa configurazione può essere giustificata per esigenze specifiche di visualizzazione o di analisi.
Una sfida comune nel machine learning è la **disponibilità limitata di dati**. Quando il dataset è molto piccolo, riservare una parte significativa per la validazione (ad esempio il **20-30%**) può risultare problematico, poiché si riduce drasticamente la quantità di informazioni disponibili per l’addestramento.
Per affrontare questa situazione, si utilizza una tecnica chiamata **K-Fold Cross Validation**. L’idea è quella di suddividere il dataset in **K sottoinsiemi** (ad esempio, 10) e poi eseguire **K addestramenti**, in cui a ogni iterazione un sottoinsieme diverso viene utilizzato come validation set, mentre gli altri servono per il training. Alla fine, si calcola la **media delle prestazioni ottenute** nei diversi addestramenti, ottenendo così una stima più affidabile delle capacità del modello.
Questa tecnica è ampiamente utilizzata per migliorare la robustezza dei modelli e ridurre il rischio di overfitting. L'idea di base rimane comunque la stessa: **riservare una parte dei dati per la validazione** e utilizzarla per valutare l'efficacia del modello.
## Analisi della separazione con kernel polinomiale e limiti della generalizzazione
Abbiamo già analizzato l’**uso dei kernel polinomiali** per la classificazione, osservando che:
- La **separazione lineare** non sempre è efficace, specialmente quando le classi non sono linearmente separabili.
- Il **kernel polinomiale di grado 2 o superiore** permette di ottenere separazioni più complesse e adattabili ai dati.
- Tuttavia, con **gradi troppo alti**, si rischia di ottenere un modello che si adatta troppo bene ai dati di training, compromettendo la capacità di generalizzazione.
Abbiamo visto un esempio in cui gradi elevati permettevano una **perfetta separazione del training set**, ma risultavano meno efficaci nel test set. Questo conferma che una complessità eccessiva può portare a **overfitting**.
Ora, per giustificare l'introduzione di un terzo tipo di kernel, analizziamo un caso in cui né il **kernel lineare**, né il **kernel polinomiale** riescono a fornire una buona separazione.
### Classificazione di dati con struttura a spirale
Un esempio classico di problema non linearmente separabile è quello in cui i dati appartengono a **due classi distribuite secondo una forma a spirale**, attorcigliate l'una sull'altra.
Per generare un dataset con questa struttura, utilizziamo una funzione specifica che permette di controllare alcuni parametri chiave:
- **Numero di punti**: determina la densità dei dati all'interno delle spirali.
- **Lunghezza delle spirali**: influenza la distribuzione spaziale delle classi.
- **Varianza dei punti**: introduce rumore nei dati, rendendo la separazione più difficile.
Variando questi parametri, possiamo ottenere dataset con separabilità più o meno complessa.
### Fallimenti del kernel lineare e polinomiale su dati a spirale
Se proviamo ad applicare un **kernel lineare** a questo dataset, vediamo subito che **il modello non riesce a separare le classi** in modo soddisfacente. Poiché la separazione è basata su una linea retta, alcuni punti appartenenti a classi diverse risultano mescolati.
Anche aumentando il grado del **kernel polinomiale**, la situazione non migliora significativamente.
- Con **grado 2**, la separazione presenta **una sola curva**, che non è sufficiente a seguire l’intera struttura della spirale.
- Con **grado 3**, il modello cerca di adattarsi meglio, creando più curve, ma **non è comunque in grado di rappresentare correttamente l'intera forma della spirale**.
A questo punto, diventa evidente che i **kernel polinomiali non sono adatti per questo tipo di dataset**.
### Introduzione del kernel gaussiano (RBF - Radial basis function)
Per risolvere il problema, utilizziamo un **kernel diverso**, chiamato **Radial Basis Function (RBF)**, anche noto come **kernel gaussiano**.
Il kernel RBF è particolarmente utile quando i dati **non sono linearmente separabili in nessuno spazio polinomiale**, perché consente di **proiettare i dati in uno spazio di dimensione superiore**, dove le classi risultano separabili.
Per implementarlo, utilizziamo il parametro `kernel='rbf'` nella nostra funzione di classificazione.
```python
from sklearn.svm import SVC
clf = SVC(kernel='rbf', C=1.0, gamma='scale')
clf.fit(X_train, y_train)
```
L’uso di un **kernel RBF** permette al modello di individuare **confini di separazione più flessibili**, adattandosi meglio alla distribuzione dei dati a spirale. Questo è un esempio pratico di come la **scelta del kernel** influenzi significativamente la capacità di un modello di adattarsi ai dati reali.
#### Separazione perfetta con il kernel RBF
Utilizzando il **kernel gaussiano (RBF - Radial Basis Function)**, abbiamo ottenuto una separazione **quasi perfetta** tra le due classi. Il modello ha tracciato un confine che segue esattamente la forma delle spirali, migliorando significativamente la separazione rispetto ai **kernel polinomiali**.
Questa proprietà deriva dal fatto che il **kernel RBF proietta i dati in uno spazio di dimensione infinita**, permettendo una rappresentazione molto più flessibile delle classi.
##### Intuizione geometrica del kernel RBF
Per comprendere meglio questo concetto, consideriamo un modello polinomiale:
- Un **polinomio di grado 1** rappresenta una retta (senza curve).
- Un **polinomio di grado 2** genera una parabola (una curva).
- Un **polinomio di grado 3** può avere due curve, e così via.
L'idea alla base del **kernel RBF** è che, invece di limitarsi a un numero finito di curve, esso utilizza una combinazione infinita di funzioni per adattarsi ai dati. Questo spiega perché riesce a modellare perfettamente separazioni complesse, come quelle presenti nel dataset a spirali.
Ora, passiamo a un altro aspetto fondamentale: **l'impatto del parametro C nel modello SVM**.
### Ruolo del parametro C nella soft SVM
Il **parametro C** è un elemento fondamentale nella formulazione delle **Support Vector Machines** (SVM). Nella **Soft SVM**, C controlla il bilanciamento tra:
- **Massimizzazione del margine** tra le classi.
- **Penalizzazione degli errori di classificazione**.
Se C è molto alto, il modello **penalizza fortemente gli errori**, cercando di separare i dati in modo più rigido. Se C è basso, il modello **permette qualche errore**, ma ottiene una separazione più generale.
In termini matematici, C è il peso assegnato al secondo termine della funzione obiettivo della SVM, quello che misura le violazioni del margine.
Se aumentiamo C, il modello diventa più **rigido (hard-margin SVM)**.  
Se riduciamo C, il modello diventa più **flessibile (soft-margin SVM)**.
### Esperimento: variazione del parametro C
Per comprendere meglio l'effetto di C, riprendiamo il primo esperimento in cui abbiamo un dataset composto da **due classi separate**.
Creiamo un **insieme di valori di C** compresi tra **0.001 e 1** con incremento di **0.01**, utilizzando la funzione `np.arange`:
```python
import numpy as np
C_values = np.arange(0.001, 1, 0.01)
```
Nota: Il valore **C = 0** è escluso, perché nella formulazione della **Soft SVM** non è ammesso (porterebbe a un errore nella funzione obiettivo).
Per ogni valore di C, addestriamo un modello SVM e misuriamo:
- **L'ampiezza del margine di separazione**.
- **L'accuratezza della classificazione**.
- **Il numero di vettori di supporto utilizzati**.
Inoltre, memorizziamo il valore di **C che ottiene il miglior punteggio** in termini di accuratezza.
#### Automazione della ricerca del miglior C
Nell'esperimento attuale, stiamo cercando **manualmente** il miglior valore di C, provando diversi valori e selezionando quello che minimizza l’errore.
Esiste però un metodo più efficiente: la **Grid Search**, che permette di testare automaticamente diversi valori di un iperparametro e selezionare quello ottimale.
Ad esempio, con `GridSearchCV` di Scikit-Learn possiamo fare:
```python
from sklearn.model_selection import GridSearchCV
from sklearn.svm import SVC

param_grid = {'C': np.logspace(-3, 1, 10)}
grid = GridSearchCV(SVC(kernel='rbf'), param_grid, cv=5)
grid.fit(X_train, y_train)

best_C = grid.best_params_['C']
```
Questo metodo ci permette di trovare automaticamente il **valore ottimale di C** senza dover eseguire manualmente più addestramenti.
#### Analisi dei risultati
Osservando i grafici ottenuti variando C, notiamo alcuni comportamenti interessanti:
- Con **C basso**, il modello è più flessibile, accetta alcuni errori di classificazione ma mantiene un margine più ampio.
- Con **C alto**, il modello diventa più rigido, cercando di separare i dati perfettamente, ma rischiando di andare in **overfitting**.
L'aspetto più interessante non è tanto il valore esatto di C che ottiene il punteggio migliore, ma **come la variazione di C influisce sulla separazione delle classi**.
#### Larghezza del margine e impatto del parametro C
Come abbiamo visto, il parametro **C** influenza direttamente la **larghezza del margine** nella Support Vector Machine (SVM).
- Quando **C è vicino a 0**, il modello concede più errori di classificazione e il margine diventa **più largo**. Questo significa che le **linee tratteggiate** (che delimitano il margine) si allargano, includendo più punti all'interno della zona di margine.
- Quando **C aumenta**, il modello diventa più rigido, cercando di **minimizzare le classificazioni errate**. Di conseguenza, i margini diventano **più stretti**, e il modello tende a separare le classi in modo più rigoroso.
Questa osservazione **conferma esattamente l'intuizione teorica** che avevamo discusso in precedenza: un valore di C più alto corrisponde a una separazione più rigida, mentre un valore più basso concede più flessibilità al modello.
#### Numero di vettori di supporto e complessità del modello
Un altro aspetto interessante è il **numero di vettori di supporto**, ovvero i punti che determinano la posizione dell’iperpiano separatore.
- Quando il **margine è largo** (C basso), più punti rientrano nell’area di margine, quindi il numero di vettori di supporto **aumenta**.
- Quando il **margine è stretto** (C alto), il modello utilizza **meno vettori di supporto**, perché la separazione è più netta e meno punti rientrano nella zona di margine.
Questo significa che **modelli con margini più larghi** tendono a essere più robusti e generali, mentre quelli con margini più stretti possono essere **più sensibili al rumore nei dati**, aumentando il rischio di **overfitting**.
#### Errore sul validation set e impatto di C
Dopo aver analizzato la larghezza del margine e il numero di vettori di supporto, passiamo all’elemento più importante: **l’errore di classificazione sul validation set**.
Osserviamo il grafico che mostra l’errore al variare di **C**. Notiamo che:
- L'errore non cambia drasticamente con l’aumento di **C**.
- A un certo punto, l'errore diminuisce leggermente (passando da **0.010 a 0.008**), ma la variazione è **molto ridotta**.
- La riduzione dell’errore è minima rispetto all'aumento della rigidità del modello.
Questa osservazione ci porta a una conclusione importante: **aumentare eccessivamente C non sempre porta a un miglioramento significativo delle prestazioni**, e può anzi rendere il modello più complesso senza un reale beneficio in termini di accuratezza.
#### Influenza della generazione casuale dei dati
Un aspetto da considerare è che il dataset che utilizziamo viene generato in modo **casuale**. Questo significa che, se ripetiamo l’esperimento più volte, potremmo ottenere dataset leggermente diversi, con piccole variazioni nei punti dati.
##### Come funzionano i generatori di numeri pseudo-casuali
Nei computer, i numeri casuali vengono generati utilizzando **funzioni deterministiche**, dette **generatori di numeri pseudo-casuali (PRNG - Pseudo Random Number Generators)**. Queste funzioni non producono numeri davvero casuali, ma simulano il comportamento della casualità utilizzando **funzioni matematiche molto complesse**.
Ogni generatore di numeri pseudo-casuali parte da un **valore iniziale** chiamato **seed**.
Se il seed rimane lo stesso, il computer genererà **sempre la stessa sequenza di numeri**, quindi il dataset risultante sarà identico in ogni esecuzione. Se il seed cambia, il dataset sarà diverso.
##### Come il seed influenza gli esperimenti
- Se **impostiamo un seed fisso**, ogni volta che eseguiamo il codice otteniamo **esattamente lo stesso dataset** e quindi gli stessi risultati.
- Se **non impostiamo un seed**, il computer utilizza un valore variabile (spesso basato sull’orario di sistema), generando un dataset leggermente diverso a ogni esecuzione.
Questo spiega perché due persone che eseguono lo stesso codice possono ottenere risultati diversi.
#### Perchè i risultati possono variare tra diversi computer
Anche se due persone eseguono lo stesso codice nello stesso istante, potrebbero ottenere dataset differenti. Questo accade perché:
- Ogni computer utilizza una **rappresentazione interna del tempo** diversa per determinare il seed.
- I tempi di esecuzione possono variare anche di pochi millisecondi, influenzando il seed scelto dal generatore di numeri pseudo-casuali.
Se volessimo garantire che tutti ottengano gli **stessi dati**, dovremmo **impostare un seed fisso** all'inizio del codice:
```python
import numpy as np
np.random.seed(42)
```
Così facendo, anche se eseguiamo il codice su computer diversi, i risultati saranno **identici**.
#### Effetto del passo nella scelta di C
Dopo aver analizzato il comportamento del parametro **C**, possiamo trarre alcune osservazioni importanti:
- Nel nostro esperimento iniziale, il valore di **C** veniva variato con un passo di **0.01**. Tuttavia, questa variazione potrebbe essere **troppo piccola** per produrre un cambiamento significativo nelle prestazioni del modello.
- Ad esempio, utilizzare **C = 0.5001** oppure **C = 0.5002** non porta differenze apprezzabili nei risultati.
- Per ottimizzare meglio il parametro **C**, è più opportuno utilizzare **variazioni più ampie**, in modo da esplorare il suo effetto in maniera più significativa.
Per questo motivo, nel prossimo esperimento adotteremo un approccio diverso:
1. **Aumenteremo il passo**, per considerare intervalli più ampi di C.
2. **Utilizzeremo una scala esponenziale**, invece di incrementi lineari.
##### Nuovo esperimento: passi esponenziali per C e Gamma
Nel nuovo esperimento, invece di **incrementare C con un passo fisso**, lo faremo in maniera **esponenziale**. In particolare, i valori considerati saranno potenze di 2:
- $C = 2^{-5}, 2^{-3}, 2^{-1}, 2^{1}, \dots$
- $\gamma = 2^{-15}, 2^{-10}, 2^{-5}, 2^{0}, \dots$
Questa strategia ci permette di esplorare meglio il comportamento del modello, evitando di testare valori troppo vicini tra loro che non producono variazioni significative.
Inoltre, oltre a **C**, analizzeremo anche il parametro **γ (gamma)**, che regola l’influenza dei singoli punti nel **kernel RBF**.
#### Combinazioni di parametri e grid search
Poiché stiamo esplorando due parametri contemporaneamente (**C e gamma**), genereremo tutte le possibili combinazioni:
- Se scegliamo **11 valori per C** e **11 valori per gamma**, avremo **11 × 11 = 121 combinazioni**.
- Ogni combinazione verrà testata, e analizzeremo l’impatto sulle prestazioni del modello.
Questa strategia si chiama **Grid Search**, perché esplora una **griglia di valori possibili** per ottimizzare i parametri del modello. In pratica, possiamo eseguire questa ricerca in modo automatico con **Scikit-Learn**:
```python
from sklearn.model_selection import GridSearchCV
from sklearn.svm import SVC
import numpy as np

# Definizione della griglia di parametri
param_grid = {
    'C': [2**i for i in range(-5, 6)],  
    'gamma': [2**i for i in range(-15, 1)]
}

# Creazione del modello SVM
svm = SVC(kernel='rbf')

# Ricerca automatica dei migliori parametri
grid = GridSearchCV(svm, param_grid, cv=5)
grid.fit(X_train, y_train)

# Stampa dei migliori parametri trovati
print(grid.best_params_)
```
#### Importanza nella variazione adeguata dei parametri
L’idea principale di questo esperimento è che **le variazioni nei parametri devono essere proporzionate alla loro influenza sul modello**.
- Nel primo esperimento, l’incremento lineare **0.01** era troppo piccolo per C, quindi non abbiamo osservato variazioni significative.
- Passare a **una scala esponenziale** ci permette di ottenere una panoramica più chiara dell'effetto dei parametri.
- In generale, quando si lavora con parametri come **C e gamma**, è sempre meglio testare **variazioni più ampie** piuttosto che incrementi molto piccoli.
#### Oltre alla classificazione: altri modelli basati su SVM
Finora abbiamo utilizzato il modello **SVC (Support Vector Classifier)** per la classificazione. Tuttavia, esistono varianti di SVM che possono essere applicate a diversi tipi di problemi.
Ad esempio:
- **SVR (Support Vector Regression)**: per problemi di regressione.
- **One-Class SVM**: utilizzato per problemi di **Anomaly Detection**.
Il prossimo argomento che affronteremo è proprio **l’Anomaly Detection**, ovvero il rilevamento di anomalie nei dati.
## Anomaly detection con SVM
L’**Anomaly Detection** è un task di machine learning in cui il modello cerca di identificare **dati anomali** all'interno di un dataset.
Esempi di applicazione:
- **Frode finanziaria**: rilevare transazioni sospette.
- **Cybersecurity**: individuare attività anomale in una rete informatica.
- **Manutenzione predittiva**: identificare guasti in macchinari prima che si verifichino.
Per affrontare questo problema, utilizzeremo il modello **One-Class SVM**, che permette di separare il comportamento "normale" da eventuali anomalie nei dati.
L’**Anomaly Detection** è il processo di identificazione di dati che si discostano significativamente dalla distribuzione generale. Un'anomalia è un dato che appare **molto distante dagli altri**, suggerendo che potrebbe essere stato generato da un **meccanismo diverso** rispetto alla maggior parte della popolazione.
L'obiettivo dell’anomaly detection può quindi essere formulato nel seguente modo:

> **Abbiamo un dataset e vogliamo individuare i dati anomali**, ovvero quelli che si distinguono dalla distribuzione normale dei dati.
A prima vista, questo problema potrebbe sembrare simile alla **classificazione**, ma esistono differenze sostanziali tra i due approcci.
### Differenze tra anomaly detection e classificazione
Sebbene si possa immaginare l’anomaly detection come un problema di classificazione binaria (con due classi: **normale** e **anomalo**), in realtà il modo in cui il problema viene formulato è **molto diverso**.
#### Classificazione come problema supervisionato
Nel caso della classificazione, il modello viene addestrato su un **training set etichettato**, in cui conosciamo già la classe di ogni esempio:
- Se stiamo classificando cifre scritte a mano, sappiamo quali immagini rappresentano lo **0**, quali rappresentano l’**1**, ecc.
- Il modello apprende da questi dati e poi viene testato su un **test set**, in cui deve assegnare la classe corretta ai nuovi esempi.
#### Anomaly detection è un problema non supervisionato
Nel caso dell'anomaly detection, **non abbiamo un training set etichettato**.
- Abbiamo solo un **insieme di dati** e dobbiamo determinare autonomamente quali siano le anomalie.
- Non esiste una separazione chiara tra training set e test set come nella classificazione.
- Il modello deve **apprendere la struttura dei dati** e identificare automaticamente gli outlier.
### Anomaly detection e clustering: altra analogia
Un altro concetto che aiuta a distinguere l’anomaly detection dalla classificazione è il **clustering**.
Nel clustering, il nostro obiettivo è **raggruppare i dati** senza conoscere a priori le classi:
- Abbiamo un insieme di dati e vogliamo trovare delle **strutture nascoste** all’interno di essi.
- Ad esempio, possiamo usare l’algoritmo **K-Means** per suddividere i dati in **K gruppi** senza sapere in anticipo quali siano.
L’anomaly detection è simile perché:
- **Non abbiamo etichette predefinite**.
- Il modello deve **estrarre informazioni dai dati stessi**, invece di apprendere da esempi pre-classificati.
- Tuttavia, mentre nel clustering cerchiamo di **raggruppare i dati simili**, nell’anomaly detection vogliamo **individuare i punti che si discostano dalla norma**.
Questa distinzione è fondamentale per capire **perché il machine learning supervisionato si adatta meglio ai problemi di classificazione**, mentre i metodi non supervisionati sono più adatti per l’anomaly detection e il clustering.
#### Machine learning è ottimizzato per i task supervisionati
Abbiamo visto che la maggior parte dei modelli di **machine learning** è costruita attorno all'idea di **supervisione**:
- Il modello viene addestrato su un **training set** contenente dati etichettati.
- Impara a riconoscere pattern e associazioni tra gli input e le loro etichette.
- Durante la fase di **inferenza**, il modello applica ciò che ha appreso ai nuovi dati.
Questa struttura è stata **naturalmente pensata per i problemi supervisionati**, come la classificazione e la regressione.
##### Si può applicare il machine learning all'anomaly detection
Sebbene il machine learning sia più adatto ai problemi supervisionati, esistono approcci che permettono di **adattarlo all’anomaly detection**.
Alcune possibili strategie includono:
1. **Trasformare l’anomaly detection in un problema supervisionato**, ad esempio raccogliendo **dati etichettati di anomalie** e addestrando un modello a riconoscerle.
2. **Utilizzare metodi semi-supervisionati**, in cui il modello viene addestrato su dati normali e poi identifica le anomalie come deviazioni dalla normalità.
3. **Applicare tecniche non supervisionate specifiche**, come **One-Class SVM**, **Isolation Forest** o **Autoencoder** per individuare gli outlier.
Nella prossima parte, analizzeremo nel dettaglio come questi approcci possono essere applicati all’anomaly detection.

%%profilo michele.de.rose2323@gmail.com, conversazione "gestione dataset e ML", 3 iterazioni%%