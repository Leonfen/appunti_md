%%
![[Lezione 7 2025-03-11 11.54.10.excalidraw]]
Nell'imamgine presentata si noti come il miglior separato re sia dfata dalla linea rossa, che non solo separa bene le due calsssi, ma ha un margimento maggiore rispetto quella gialla. 
Il margine quindi non è altro che al distanza del punto più vicino all'iperpiano di rifimetno,. 
Il margine dell'iperpiano giallo saraò allor amaggiore rispetot a quello dell'iperiano rosso.
Esiste qui allora un punto del training set al quale si trova più vicino. 
Quindi, quello che vorremo fare è trovare un iperpiano comn margine massimo. 
Si deve avere quindi una formla per descrivere un puto deall'ieprpinao. 
Questa è quindi la formula: $$\frac{|<w, x_{i}>|}{||w||}$$Un iperpiano quindi non è che 
Consideriamo quidni: ![[Lezione 7 2025-03-11 11.58.57.excalidraw]]
Questa formula non è altro che una motivazione delmla distanza fra la retta e il punto che noi abbiamo in modo perpendicolare. 
Riconducendoci a questa scrittura stiamo utilizzando quelal che è 

---
%%
# Machine learning e classificatori lineari
L'argomento che approfondiremo questa settimana riguarda il _machine learning_, con particolare attenzione ai classificatori lineari. Abbiamo già trattato alcuni concetti fondamentali relativi a questo tema quando abbiamo discusso dei _modelli lineari_. In particolare, alcuni modelli di classificazione lineare rappresentano un caso specifico di questi ultimi.
Quando abbiamo analizzato i classificatori lineari, abbiamo osservato che questi modelli forniscono un'esportazione dei dati e, in particolare, strumenti come il _percettrone_ e la _regressione lineare_ offrono soluzioni applicabili a scenari specifici. Tuttavia, mentre alcuni modelli rispondono solo a condizioni ben definite, altri sono in grado di adattarsi a situazioni più generali.
# Scelta del piano di separazione ottimale
Un aspetto cruciale nei classificatori lineari riguarda la scelta del miglior iperpiano separatore. Abbiamo notato che non tutti i classificatori si equivalgono: esistono criteri specifici per stabilire quale piano sia più adatto a separare i dati.
Ad esempio, un buon separatore lineare dovrebbe massimizzare la distanza tra i punti appartenenti a classi diverse. Supponiamo di avere due possibili iperpiani separatori, rappresentati rispettivamente da una retta gialla e una retta rossa. La domanda che sorge spontanea è: quale dei due è più efficace?
Immaginiamo di avere un insieme di punti appartenenti a due classi diverse. Se un nuovo punto della classe X si trova vicino al bordo della distribuzione della classe X, è ragionevole supporre che esso venga classificato correttamente. Tuttavia, un iperpiano posizionato in modo inadeguato potrebbe portare a una classificazione errata. Ad esempio, un iperpiano potrebbe assegnare erroneamente tale punto alla classe opposta.
## Definizione di iperpiano ottimale
![[Pasted image 20250315162753.png]]
L'idea alla base della scelta del miglior iperpiano separatore è quella di selezionare il piano che non solo divide correttamente le classi, ma che si trovi anche alla massima distanza possibile da tutti i punti di entrambe le classi.
Formalmente, definiamo il _margine_ come la minima distanza tra il piano e i punti del dataset.
Matematicamente, il margine è espresso come: $$M = \min_{i} d(x_{i}, H)$$Dove $d(x_{i}, H)$ rappresenta la distanza del punto $x_{i}$ dall'iperpiano $H$.
L'obiettivo è dunque quello di trovare l'iperpiano che massimizza questa quantità.
### Calcolo della distanza di un punto da un iperpiano
Per formalizzare il problema, dobbiamo determinare una formula per calcolare la distanza di un punto da un iperpiano. Consideriamo un iperpiano definito dall'equazione: $$w \cdot  x + b = 0$$Dove $w$ è il vettore normale al piano e $b$ è il termine di bias. La distanza di un punto generico $P(x_{0})$ dall'iperpiano è data da: $$d(P, H) = \frac{|w \cdot x_{0} + b|}{||w||}$$Questa formula esprime la distanza in termini della proiezione ortogonale del punto $P$ sul piano.
#### Determinazione del punto di intersezione
Il nostro obiettivo è determinare la distanza tra un punto $P$ e un iperpiano dato. Per fare ciò, dobbiamo individuare il punto di intersezione tra l'iperpiano e una retta perpendicolare ad esso che passa per $P$. 
Per trovare tale punto di intersezione, costruiamo un sistema di equazioni che descrive sia l'iperpiano sia la retta perpendicolare. Questo sistema ci permetterà di individuare la coordinata $x'$ del punto di intersezione. 
#### Proprietà del prodotto scalare
Un passaggio chiave nel calcolo della distanza è l'uso delle proprietà del prodotto scalare. Ricordiamo che il prodotto scalare è _lineare_, il che significa che possiamo decomporlo come la somma dei prodotti scalari dei singoli termini. Inoltre, se il prodotto scalare coinvolge uno scalare moltiplicato per un vettore, possiamo estrarre lo scalare fuori dal prodotto.
Questa proprietà ci permette di riorganizzare i termini dell'equazione in modo più conveniente.
#### Calcolo della distanza tra il punto e l'iperpiano
Una volta determinato il punto di intersezione $x'$, possiamo calcolare la distanza tra $P$ e l'iperpiano usando la norma della differenza tra le coordinate di questi due punti. Formalmente, la distanza è data da: $$d(P, H) = ||x' - P||$$Dobbiamo ora esplicitare $x'$. Notiamo che il vettore normale dell'ierpiano gioca un ruolo cruciale in questa operazione, poiché il punto $x'$ si trova lungo la direzione definita dal normale.
#### Normalizzazione e proprietà della norma
Ora utilizziamo una proprietà importante della norma vettoriale: se un vettore è moltiplicato per uno scalare $\lambda$, allora la norma di questo vettore è data da: $$||\lambda v|| = |\lambda|\space ||v||$$Dove il valore assoluto di $\lambda$ è necessario per garantire che la norma sia sempre positiva. Questo è importante perché, se $\lambda$ fosse negativo, prendere la norma senza valore assoluto potrebbe invertire il segno del risultato. 
Nel nostro caso, possiamo esprimere la distanza $d(P, H)$ in termini del vettore normale $w$ e del termine di bias $b$ dell'iperpiano: $$d(P, H) = \frac{|w \cdot P + b|}{||w||}$$Questa formula rappresenta la distanza effettiva di un punto da un iperpiano e sarà essenziale per sviluppare algoritmi di machine learning basati su margini, come le _Support Vector Machines (SVM)_.
#### Massimizzazione del margine in un classificatore lineare
##### Determinazione della formula per la distanza
Abbiamo ora definito formalmente la distanza tra un punto $P$ e un iperpiano $H$. Il passaggio fondamentale è stato esprimere questa distanza in una forma matematica compatta: $$d(P, H) = \frac{|w \cdot P + b|}{||w||}$$Questa formula rappresenta la distanza tra un punto $P$ e l'iperpiano definito dal vettore normale $w$ e dal termine di bias $b$. 
##### Interpretazione della formula in un contesto di classificazione
Nelle lezioni precedenti, abbiamo introdotto una notazione più compatta per descrivere i classificatori lineari. In particolare, abbiamo visto che l'equazione del classificatore può essere riscritta utilizzando la funzione segno: $$f(x) = \text{sign}(w \cdot x  + b)$$Questa formulazione consente di determinare l'etichetta di un punto $x$ basandosi sul segno del prodotto scalare con il vettore normale $w$. Se esiste un iperpiano separatore, allora il prodotto scalare tra $w$ e un punto appartenente alla classe $y_{i}$ avrà lo stesso segno di $y_{i}$
Quindi possiamo riscrivere la formula della distanza in modo più esplicito utilizzando l'etichetta $y_{i}$: Per tutti i punti $x_{i}$ nel dataset.
#### Definizione del margine e obiettivo del modello
![[Pasted image 20250315164915.png]]
Ora possiamo definire il concetto di _margine_ di un classificatore lineare. Il margine è la distanza minima tra l'iperpiano separatore e i punti del dataset: $$M = \min_{i} d(x_{i},  H)$$L'obiettivo del modello è trovare il classificatore che massimizza il margine, ovvero l’iperpiano che separa le classi tenendosi il più lontano possibile dai punti di entrambe le classi.
Matematicamente, il problema si riduce a massimizzare il margine sotto il vincolo che tutti i punti siano classificati correttamente: $$\max_{w, b} \frac 1 {||w||}$$
##### Importanza della massimizzazione del amrgine
Perché vogliamo massimizzare il margine? L'idea alla base di questa strategia è garantire una migliore capacità di _generalizzazione_ del modello. Se l'iperpiano separatore è molto vicino ai dati di addestramento, un piccolo cambiamento nei dati potrebbe causare errori di classificazione.
Se invece troviamo un iperpiano che mantiene la massima distanza possibile dai punti di entrambe le classi, il modello sarà più _robusto_ rispetto a variazioni nei dati di test. Questo significa che piccole perturbazioni nei dati di input non porteranno facilmente a errori di classificazione.
In altre parole:
- **Un margine più grande** → **Modello più robusto**
- **Un margine più piccolo** → **Modello più sensibile a variazioni nei dati**
#### Ottimizzazione del margine nei classificatori lineari
##### Dalla distanza alla massimizzazione del margine
Abbiamo visto come la distanza tra un punto $P$ e un iperpiano possa essere espressa in modo compatto. Tuttavia, il nostro obiettivo finale non è solo calcolare questa distanza, ma _massimizzare il margine_, ovvero la minima distanza tra l'iperpiano e tutti i punti del dataset.
La scrittura compatta della distanza è utile per definire il problema, ma non è direttamente utilizzabile in un algoritmo di ottimizzazione. Dobbiamo quindi riformulare il problema per poterlo risolvere in modo efficiente.
##### Condizione di separabilità e minimizzazione della norma
Abbiamo visto che un iperpiano separatore deve soddisfare la condizione: $$y_{i}(w \cdot x_{i} + b) \geq 1, \quad \forall i$$Questa espressione garantisce che il classificatore assegni correttamente ogni punto alla sua classe. Se la condizione vale per tutti i punti del dataset, significa che l'iperpiano separa correttamente le classi.
Ora, per trovare l'iperpiano con il margine massimo, dobbiamo osservare che nella formula della distanza il vettore $w$ compare al denominatore. Per massimizzare la distanza, dobbiamo minimizzare la norma di $w$, ovvero: $$\min ||w||$$
##### Minimizzazione della norma quadratica
![[Pasted image 20250315165010.png]]
In realtà, nella pratica non si minimizza direttamente $||w||$, ma il suo quadrato: $$\min \frac 1 2 ||w||^2$$Minimizzare $||w||^2$ invece di $||w||$ ha due vantaggi: 
1. **Elimina la radice quadrata**, semplificando i calcoli.
2. **Garantisce un problema di ottimizzazione convesso**, rendendo più semplice la ricerca della soluzione ottimale.
Dato che $||w||^2$ è sempre positivo, minimizzarlo equivale a minimizzare $||w||$, senza modificare la posizione del minimo.
##### Formulazione finale del problema di ottimizzazione
Ora possiamo formulare il problema di ottimizzazione finale per il nostro classificatore lineare: $$\min_{w, b} \frac 1 2 ||w||^2$$soggetto alla condizione di separabilità: $$y_{i}(w \cdot x_{i} + b) \geq 1, \quad \forall i$$Questo problema rientra nella categoria dell’**ottimizzazione quadratica con vincoli lineari**, una classe ben studiata di problemi per cui esistono algoritmi efficienti di risoluzione.
#### Legame con la programmazione lineare
Osservando la struttura del problema, notiamo che è molto simile a problemi standard di **programmazione lineare**. La differenza principale è nella funzione obiettivo: mentre nei problemi di programmazione lineare classica si minimizzano funzioni lineari, qui minimizziamo una funzione quadratica.
Tuttavia, i vincoli rimangono lineari, il che permette di usare tecniche avanzate di ottimizzazione, come i _metodi dei moltiplicatori di Lagrange_ o l'_algoritmo di ottimizzazione duale_, che vedremo nelle prossime sezioni.
# Support vector machines (SVM) e vettori di supporto
## Importanza della norma quadratica
Nella versione iniziale del nostro classificatore lineare, ci limitavamo a trovare il primo iperpiano separatore disponibile. Tuttavia, con la modifica introdotta – ovvero l'uso della norma quadrata nel criterio di ottimizzazione – siamo ora in grado di individuare _l'iperpiano migliore_, quello che massimizza il margine tra le due classi.
In pratica, l'iperpiano ottimale si trova esattamente _a metà strada_ tra le due classi, garantendo la massima distanza possibile dai punti più vicini di ciascuna classe. Questo è il motivo per cui il metodo prende il nome di **Support Vector Machine (SVM)**.
## I vettori di supporto
Il termine _Support Vector_ deriva dal fatto che esistono alcuni punti chiave nel dataset, chiamati **vettori di supporto**, che determinano l'iperpiano separatore. Questi punti sono i più vicini all’iperpiano e definiscono la minima distanza tra le classi e il piano stesso.
Matematicamente, il margine è dato dalla distanza minima tra l’iperpiano e i vettori di supporto. Questa distanza è soddisfatta da uno o più punti del dataset che si trovano esattamente ai bordi del margine.
I vettori di supporto sono dunque fondamentali nel modello: non solo determinano la posizione dell'iperpiano, ma sono gli unici punti del dataset che influiscono sulla soluzione ottimale.
## Limitazione del modello: dati separabili e non separabili
![[Pasted image 20250315170551.png]]
Finora, abbiamo impostato il problema supponendo che i dati siano **linearmente separabili**, ovvero che esista almeno un iperpiano in grado di separare perfettamente le due classi. In questo caso, il modello trova l’iperpiano ottimale tra tutti quelli possibili.
Tuttavia, nella realtà, i dati spesso **non sono separabili in modo perfetto**. Se non esiste un iperpiano separatore, la versione base della SVM fallisce, poiché l’algoritmo si basa sulla condizione di separabilità.
### Adattare l'SVM a dati non separabili
Il prossimo obiettivo sarà capire come modificare il nostro approccio per gestire situazioni più realistiche, ovvero dataset **non perfettamente separabili**. Esploreremo tecniche che permettono alla SVM di funzionare anche in presenza di dati parzialmente sovrapposti, introducendo margini più flessibili e funzioni di perdita che tollerano alcuni errori di classificazione.
Questa estensione sarà cruciale per applicare il modello a problemi reali, in cui i dati non possono essere separati in modo netto da un semplice iperpiano.
#### Limiti della formulazione standard delle SVM
Finora, abbiamo visto che la formulazione classica delle _Support Vector Machines (SVM)_ si basa su margini rigidi: i due iperpiani paralleli all'iperpiano separatore definiscono una regione in cui non devono trovarsi punti del dataset.
Matematicamente, se consideriamo i due iperpiani margine, nessun punto del dataset può cadere tra di essi. Tuttavia, questa rigidità rende il modello inefficace in situazioni reali, dove spesso i dati **non sono perfettamente separabili**.
Per affrontare questo problema, dobbiamo introdurre un metodo che consenta piccole violazioni della separabilità senza compromettere l'efficacia del modello.
#### Variabili di Slack
L'idea principale per rendere la SVM più flessibile è quella di introdurre delle **variabili di slack** ($\xi_{i}$), che misurano l'entità dell'errore di classificazione per ciascun punto. 
Queste variabili soddisfano le seguenti condizioni:
- Se un punto è classificato correttamente e si trova al di fuori della regione di margine, allora $\xi_{i} = 0$
- Se un punto cade all'interno della regione di margine, ma è ancora correttamente classificato, allora $0 < \xi_{i} < 1$
- Se un punto è classificato erroneamente, significa che si trova al di là dell'iperpiano separatore opposto, quindi $\xi_{i} > 1$
Queste variabili consentono alla SVM di ammettere errori, regolando il compromesso tra **massimizzazione del margine** e **minimizzazione degli errori di classificazione**.
#### Nuova formulazione con margine soft
![[Pasted image 20250315171050.png]]
Con l'introduzione delle variabili di slack, i vincoli del modello cambiano. Prima, nella formulazione rigida, il vincolo di separabilità era: $$y_{i}(w \cdot x_{i} + b) \geq 1, \quad \forall i$$
Ora, con l'aggiunta delle variabili di slack $\xi_{i}$, il vincolo diventa: $$y_{i}(w \cdot x_{i} + b) \geq 1 - \xi_{i} \quad \forall i$$Questa modifica permette di classificare correttamente anche i dati non separabili perfettamente, tollerando piccoli errori di classificazione. 
Inoltre, per evitare che le variabili di slack crescano in modo arbitrario e rendano il modello troppo permissivo, imponiamo la condizione $\xi_{i} \geq 0$, garantendo che la deviazione della separabilità sia sempre positiva.
##### Obiettivo del modello con margine soft
Poiché ora accettiamo la possibilità di errori, l’obiettivo del modello diventa una combinazione di due termini:
1. **Minimizzazione della norma di $w$** per mantenere il margine ampio.
2. **Minimizzazione della somma delle variabili di slack** per limitare gli errori di classificazione.
La funzione obiettivo della SVM con margine morbido diventa: $$\min_{w, b, \xi}\frac 1 2||w||^2+\frac{C}{m}\sum_{i}\xi_{i}$$Dove $C$ è un iperparametro che controlla il trade-off tra **massimizzazione del margine e minimizzazione degli errori**.
- Se $C$ è grande, il modello penalizza fortemente gli errori e cerca di ridurli al minimo
- Se $C$ è piccolo, il modello accetta più errori per ottenere un margine più ampio.
##### Controllo degli errori di classificazione
Abbiamo visto che, introducendo le variabili di slack ($\xi_i$​), il nostro modello di _Support Vector Machine_ diventa più flessibile e può gestire dati non perfettamente separabili. Tuttavia, se lasciassimo crescere i valori di $\xi_i$​ senza alcun vincolo, potremmo ottenere una soluzione in cui l'iperpiano separatore ammette un numero eccessivo di errori di classificazione.
Per evitare che le disclassificazioni diventino troppo numerose, nella funzione obiettivo abbiamo introdotto un nuovo termine che penalizza l'eccessiva crescita delle variabili di slack. La nuova funzione da minimizzare diventa quindi: $$\min_{w, b, \xi}\frac 1 2||w||^2 + \frac{C}{m} \sum_{i}\xi_{i}$$Qui, il parametro $C$ gioca un ruolo fondamentale:
- Un valore alto di $C$ **riduce il numero di errori**, forzando il modello a separare i dati con il minimo margine possibile.
- Un valore basso di $C$ **permette più errori**, dando priorità alla massimizzazione del margine.
Questo equilibrio tra **massimizzazione del margine** e **minimizzazione degli errori** è essenziale per garantire una buona capacità di generalizzazione del modello.
### Nuova definizione dei vettori di supporto
Nella formulazione classica delle _Support Vector Machines_, i vettori di supporto erano quei punti del dataset che si trovavano esattamente sul margine. Ora, con l’introduzione delle variabili di slack, la definizione cambia:
- **I vettori di supporto non sono più solo quelli sul bordo del margine**. Ora includono anche i punti che si trovano all'interno della regione del margine e persino alcuni punti che sono stati classificati in modo errato.
- **I nuovi vettori di supporto sono tutti i punti che influenzano la posizione dell'iperpiano**. Questo significa che un punto può essere un vettore di supporto anche se si trova dalla parte sbagliata dell’iperpiano separatore.
In altre parole, mentre nella SVM rigida esistevano due iperpiani paralleli all’iperpiano separatore che delimitavano la regione del margine e che non potevano contenere alcun punto del dataset, nella nuova formulazione questi iperpiani non sono più una barriera invalicabile: alcuni punti possono trovarsi al loro interno o addirittura oltre.
#### Interpretazione grafica dei cambiamenti
Se consideriamo la versione rigida della SVM, i due iperpiani paralleli definiscono un margine all'interno del quale non possono esserci punti. Tuttavia, nella versione con margine morbido:
- Alcuni punti possono trovarsi all’interno del margine, violando leggermente la separabilità.
- Alcuni punti possono addirittura trovarsi dalla parte sbagliata dell'iperpiano separatore.
Questa flessibilità permette alla SVM di adattarsi meglio a dati reali, dove la separabilità perfetta non è garantita.
### Bilanciamento tra margine e errori nelle SVM
#### Vettori di supporto nella soft margin SVM
Abbiamo visto che, nella _Support Vector Machine (SVM) con margine rigido_, nessun punto poteva trovarsi all’interno della regione tra i due iperpiani paralleli al separatore. Tuttavia, nella _Soft Margin SVM_, questa restrizione viene allentata, permettendo a certi punti di entrare nella regione del margine o addirittura di essere classificati in modo errato.
Ora, i **vettori di supporto** includono:
1. **I punti all'interno del margine**: sono quelli che si trovano tra gli iperpiani tratteggiati.
2. **I punti mal classificati**: sono quelli che si trovano dalla parte sbagliata dell’iperpiano separatore.
Questa modifica amplia la definizione di vettore di supporto: nella versione rigida erano solo i punti sul bordo del margine, ora possono essere anche punti all'interno o erroneamente classificati.
#### Ruolo del parametro $C$
Un aspetto chiave della SVM con margine morbido è il parametro **$C$**, che regola il compromesso tra:
- **Massimizzazione del margine**, che garantisce una migliore generalizzazione.
- **Minimizzazione degli errori**, che cerca di classificare correttamente il maggior numero possibile di punti.
##### Effetto di $C$ sul Modello
- **Se $C$ è molto piccolo**:
    - Diamo poca importanza agli errori di classificazione.
    - Il modello ammette più errori pur di mantenere un margine ampio.
    - I margini saranno più larghi e il numero di vettori di supporto aumenterà.
    - Adatto quando si vuole ottenere un modello più generalizzabile.
- **Se $C$ è molto grande**:
    - Diamo molta importanza alla classificazione corretta di tutti i punti.
    - Il margine sarà più stretto e il modello diventerà più rigido.
    - Potrebbe portare a overfitting, perché il modello cercherà di separare i dati nel modo più preciso possibile, anche a costo di ridurre il margine.
Nel caso estremo, quando $C \rightarrow \infty$, la SVM cerca di riprodurre il comportamento della versione rigida, separando i dati in modo simile a una SVM con margine perfettamente rigido (separabilità lineare). Tuttavia, nei dati reali, non potremo mai ottenere una separazione perfetta in dataset non separabili linearmente.
#### Formulazione duale del problema di ottimizzazione
![[Pasted image 20250315171558.png]]
Oltre alla formulazione standard della SVM con margine morbido, esiste un'altra rappresentazione matematica, chiamata **formulazione duale**.
La **teoria della dualità** in ottimizzazione afferma che ogni problema di minimizzazione può essere associato a un problema duale, con variabili di ottimizzazione diverse, che tuttavia porta alla stessa soluzione finale.
Questa formulazione alternativa permette di risolvere il problema in modo più efficiente e sarà particolarmente utile quando lavoreremo con il **kernel trick**, una tecnica che permette di estendere la SVM ai problemi non linearmente separabili.
##### Concetto di problema duale
Nell’ottimizzazione, ogni problema di minimizzazione ha un problema _duale_ associato. Questo significa che il problema originale e il suo duale sono collegati e, risolvendo il duale, possiamo ottenere la soluzione del problema primale.
La formulazione duale della _Support Vector Machine_ (SVM) permette di riscrivere il problema di ottimizzazione in una forma differente, più efficiente in molti casi.
##### Differenze tra formulazione primale e duale
Nella formulazione **primale**, il problema veniva espresso in termini del vettore $w$, ovvero il vettore normale all'iperpiano separatore. Il numero di variabili da ottimizzare dipendeva dalle **dimensioni dello spazio delle caratteristiche** (numero di feature).
Nella formulazione **duale**, invece, il problema viene riscritto in termini di **moltiplicatori di Lagrange** $\alpha_{i}$​. Il numero di variabili da ottimizzare ora dipende dal **numero di punti del dataset**, non dalle dimensioni dello spazio delle caratteristiche.
##### Osservazioni sulla formulazione duale
Un aspetto chiave della formulazione duale è che i punti $x_{i}$ del dataset compaiono solo nei **prodotti scalari** tra coppie di punti. In altre parole, le uniche informazioni necessarie per ottimizzare il modello sono i prodotti scalari tra i punti del dataset.
Matematicamente, possiamo esprimere il vettore ottimale $w^*$ come: $$w^* = \sum_{i}\alpha_{i}x_{i}$$Dove:
- $\alpha_{i}$ sono i parametri di Lagrange
- $x_{i}$ sono i punti del dataset
Un aspetto fondamentale di questa rappresentazione è che **solo i vettori di supporto hanno moltiplicatori** $\alpha_{i}$ **diversi da zero**. Questo significa che possiamo descrivere l’iperpiano separatore usando solo i vettori di supporto, ignorando tutti gli altri punti del dataset.
#### Importanza dei vettori di supporto
Grazie alla formulazione duale, possiamo osservare che l’intera soluzione del problema dipende esclusivamente dai **vettori di supporto**.
- Questo rende il modello più efficiente, perché possiamo ridurre il numero di punti utilizzati per definire l’iperpiano separatore.
- Se il numero di vettori di supporto è piccolo, il modello sarà più semplice da rappresentare e utilizzare.
Questo concetto è cruciale perché ci suggerisce che, per migliorare l’efficienza del modello, è preferibile trovare soluzioni che utilizzino **meno vettori di supporto** possibile.
#### Vantaggi della formulazione duale
La formulazione duale della SVM porta a due vantaggi principali:
1. **Efficienza Computazionale**: Quando il numero di esempi di addestramento è inferiore al numero di feature, la formulazione duale è spesso più efficiente.
2. **Kernel Trick**: Poiché la formulazione duale si basa solo su prodotti scalari tra i punti, permette di estendere la SVM ai problemi **non linearmente separabili** grazie ai _kernel_.
#progetto_machine_learning 
# Implementazione con scikit-learn
In pratica, possiamo implementare la SVM in Python utilizzando la libreria _Scikit-Learn_ (_sklearn_). All’interno di _sklearn_, la classe `SVC` permette di definire e addestrare una SVM in modo semplice. Il modulo `sklearn.svm` contiene tutto il necessario per implementare una SVM, sia nella formulazione primale che in quella duale.

```python
from sklearn import svm

# Creazione del modello SVM
model = svm.SVC(kernel='linear', C=1.0)

# Addestramento del modello
model.fit(X_train, y_train)

# Predizione
y_pred = model.predict(X_test)
```
#### Librerie e funzioni di supporto
Per implementare la _Support Vector Machine (SVM)_ in Python, possiamo utilizzare la libreria _Scikit-Learn_, che fornisce strumenti per la creazione e l’addestramento del modello. Inoltre, possiamo definire alcune funzioni ausiliarie per generare dataset sintetici e visualizzare i risultati.
Tra le funzioni di supporto, possiamo includere strumenti per:
1. **Generare dataset sintetici**, utili per testare il modello.
2. **Visualizzare il margine e gli iperpiani separatori**, per interpretare meglio i risultati.
Per rendere il file accessibile, è sufficiente posizionarlo nella stessa cartella dello script principale in modo che possa essere importato correttamente.
##### Generazione del dataset sintetico
Nella nostra implementazione utilizziamo una funzione che genera un dataset bidimensionale con due classi separabili o parzialmente sovrapposte. Il parametro $a$ permette di regolare la distanza tra le classi:
- **Valori alti di $a$** aumentano la separabilità.
- **Valori bassi di $a$** riducono la distanza tra le classi, rendendo il problema più complesso.
Questa configurazione ci permette di testare il comportamento della SVM su diverse condizioni di separabilità.
#### Addestramento della SVM con scikit-learn
Per creare e addestrare il modello SVM in _Scikit-Learn_, utilizziamo la funzione `SVC`, che sta per _Support Vector Classifier_.
```python
from sklearn import svm

# Creazione del modello SVM con kernel lineare
model = svm.SVC(kernel='linear', C=1.0)

# Addestramento del modello con i dati di training
model.fit(X_train, y_train)

# Predizione sui dati di test
y_pred = model.predict(X_test)
```
##### Interpretazione del parametro $C$ e del kernel
Due parametri chiave nel modello SVM sono:
1. **$C$**: controlla il trade-off tra margine ampio e minimizzazione degli errori di classificazione. Un valore alto di $C$ forza il modello a ridurre gli errori, mentre un valore basso permette un margine più largo.
2. **Kernel**: per ora stiamo utilizzando un **kernel lineare**, che significa che la separazione tra le classi avviene tramite un iperpiano lineare.
Nei prossimi passi, vedremo come i kernel non lineari possano estendere la SVM a problemi più complessi.
##### Visualizzazione della separazione
Dopo aver addestrato il modello, possiamo visualizzare i risultati tracciando:
- **L’iperpiano separatore** (linea continua).
- **I margini paralleli** (linee tratteggiate).
- **I vettori di supporto**, che si trovano esattamente sui margini o, nel caso di SVM con margine morbido, anche all'interno della regione del margine o nella zona di classificazione errata.
In un grafico, possiamo distinguere:
- **Punti classificati correttamente all’interno del margine**: si trovano tra le linee tratteggiate.
- **Punti classificati correttamente ma ai bordi**: sono i veri vettori di supporto.
- **Punti classificati erroneamente**: si trovano oltre la linea di separazione corretta.
#### Classificazione degli errori nella soft margin SVM
Nella _Support Vector Machine (SVM) con margine morbido_, i punti del dataset possono essere classificati in diverse categorie a seconda della loro posizione rispetto all’iperpiano separatore e ai margini:
- **Punti classificati correttamente e fuori dal margine**: sono i punti ben separati che non influenzano direttamente l'iperpiano.
- **Punti classificati correttamente ma all’interno del margine**: sono considerati _vettori di supporto_, poiché influenzano la posizione dell'iperpiano. Hanno un costo in termini di errore, poiché si trovano in una zona di incertezza.
- **Punti classificati erroneamente**: si trovano dalla parte sbagliata dell'iperpiano e rappresentano errori di classificazione. Anche questi punti contribuiscono al costo della funzione obiettivo.
L'obiettivo della SVM con margine morbido è bilanciare la massimizzazione del margine e la minimizzazione degli errori, regolando il parametro $C$
#### Gestione della separabilità non lineare
Se utilizziamo una SVM lineare per classificare dati con una struttura complessa, come un dataset in cui i punti di classi diverse sono distribuiti in forma circolare, la separazione sarà insoddisfacente. Ad esempio, se i punti di una classe formano un anello attorno a quelli dell'altra classe, una separazione lineare non riuscirà a distinguere correttamente i dati.
L'idea è che in questi casi una separazione più efficace potrebbe essere realizzata attraverso una curva, ad esempio un **cerchio che racchiude una classe e tiene l’altra all’esterno**. Questo tipo di separazione non può essere ottenuto con una SVM lineare, ma richiede un'estensione del modello.
#### Introduzione a kernel non lineari
Per risolvere problemi in cui i dati non sono separabili linearmente, la SVM può essere estesa utilizzando il **kernel trick**. L’idea di base è trasformare i dati in uno spazio a dimensioni superiori in cui diventino linearmente separabili.
Ad esempio, per un problema in cui la separazione ottimale è circolare, possiamo usare un **kernel polinomiale** o **un kernel radiale (RBF, Radial Basis Function)**, che proietta i dati in uno spazio più adatto alla separazione.
Nel prossimo approfondimento, vedremo come i **kernel non lineari** permettono alla SVM di gestire dati complessi e di costruire separatori più flessibili. Analizzeremo il _kernel trick_ e come utilizzarlo nella pratica con Scikit-Learn.