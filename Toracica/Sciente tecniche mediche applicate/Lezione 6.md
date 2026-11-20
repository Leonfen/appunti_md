# Regressione logistica in cardiologia
La regressione logistica rappresenta uno dei primi modelli di classificazione utilizzati nell’ambito delle scienze tecniche di laboratorio applicate alla cardiologia.  
In questo contesto, si lavora con una **variabile target**, indicata con Y, che rappresenta lo stato clinico di un paziente: **malato (1)** oppure **sano (0)**.  
L’obiettivo è costruire un **modello matematico** in grado di prevedere questa condizione a partire da un insieme di dati clinici (le cosiddette _feature_), come la frequenza cardiaca, l’età, il sesso o i risultati di test diagnostici.
## Curva sigmoidale e funzione logistica
La regressione logistica si basa su una funzione chiamata **sigmoide** o **funzione logistica**, che descrive l’andamento della probabilità che un dato appartenga a una determinata classe (malato/sano).  
La sigmoide è una curva a forma di “S” che tende a 0 per valori molto negativi e a 1 per valori molto positivi, e si esprime matematicamente come: $$P(Y = 1|X) = \frac{1}{1 + e^{-z}}$$Dove $z$ è una **combinazione lineare** delle variabili esplicative. $$z = \beta_{0} + \beta_{1}x_{1} + \beta_{2}x_{2} + \dots + \beta_{n}x_{n}$$La funzione sigmoide consente di associare a ogni combinazione di variabili una probabilità compresa tra 0 e 1, interpretata come la probabilità che il paziente sia affetto da una patologia cardiaca.
### Odds e logit: interpretazione probabilistica
Il modello logit si fonda sul concetto di **odds**, ossia il rapporto tra la probabilità di successo e quella di insuccesso: $$\text{odds} = \frac{P}{1 - P}$$Il **logit** è invece il logaritmo naturale di tale rapporto: $$\text{logit}(P) = \ln\left( \frac{P}{1- P} \right)$$Il logit viene modellato come una **combinazione lineare** delle variabili esplicative, ovvero: $$\ln\left( \frac{P}{1 - P} \right) = \beta_{0} + \beta_{1}x_{1} + \beta_{2}x_{2} + \dots + \beta_{n}x_{n}$$Da questa relazione, è possibile ricavare la formula inversa per ottenere la probabilità $P$ in funzione delle variabili indipendenti, arrivando quindi alla sigmoide.
### Massimizzazione della versosomiglianza
L’obiettivo della regressione logistica è individuare i valori dei coefficienti βi che **massimizzano la verosimiglianza**, ovvero la probabilità che i dati osservati siano effettivamente generati dal modello stimato.
La **funzione di verosimiglianza (Likelihood)** viene costruita sulla base delle probabilità assegnate ai dati osservati.  
Se un paziente è effettivamente malato e il modello gli assegna una probabilità elevata di malattia, la verosimiglianza sarà alta.  
Viceversa, se il modello assegna bassa probabilità a un caso realmente positivo, la verosimiglianza diminuisce.
Il modello ottimale è quello che **massimizza la log-verosimiglianza**, cioè: $$\ln(L) = \sum_{i = 1}^n [y_{i} \ln(P_{i}) + (1 - y_{i}) \ln(1 - P_{i})]$$La stima dei coefficienti $\beta_{i}$ avviene proprio tramite massimizzazione di questa funzione.
#### Bias, varianza e qualità del modello
Nel costruire un modello di regressione logistica, è fondamentale mantenere un **equilibrio tra bias e varianza**, ovvero tra **underfitting** e **overfitting**.  
Un modello con **overfitting** tende a rappresentare troppo bene i dati di addestramento, ma fallisce quando applicato a nuovi dati, mostrando una drastica riduzione delle prestazioni (es. AUC ≈ 0.5).  
Un modello con **underfitting**, invece, è troppo semplice e non cattura le relazioni reali tra le variabili.
### Regolarizzazione nella regressione logistica
Per evitare questi problemi, si utilizzano tecniche di **regolarizzazione**, che riducono l’impatto di coefficienti troppo grandi e migliorano la generalizzazione del modello.
Le principali tecniche sono:
1. **Regolarizzazione L2 (Ridge)**: penalizza i coefficienti grandi riducendoli proporzionalmente alla loro magnitudine.  
    La penalità è espressa come: $$\lambda \sum_{j = 1}^n \beta_{j}^2$$
2. **Regolarizzazione L1 (LASSO)**: annulla completamente i coefficienti di feature poco significative, portandole a zero: $$\lambda \sum_{j = 1}^n |B_{j}|$$
3. **Regolarizzazione Elastic Net**: combina le penalizzazioni L1 e L2 per ottenere un compromesso bilanciato: $$\lambda_{1} \sum_{j = 1}^n |B_{j}| + \lambda_{2} \sum_{j = 1}^n \beta_{j}^2$$
Il parametro C (o λ) controlla la forza della regolarizzazione: valori elevati di C riducono la penalizzazione, mentre valori bassi la aumentano.
# Support vector machine (SVM)
Un altro modello utilizzato nella classificazione cardiologica è il **Support Vector Machine (SVM)**.  
Questo metodo mira a individuare una **frontiera di separazione ottimale** tra le classi, ovvero una linea (o iperpiano) che massimizza la distanza, detta **margine**, tra i punti appartenenti alle due categorie (pazienti sani e malati).
Il margine è definito come la distanza tra la linea di separazione e i punti più vicini ad essa, chiamati **support vectors**.  
L’obiettivo dell’SVM è massimizzare tale margine, ottenendo così un modello più robusto e generalizzabile.
## Separazione delle classi e margine decisionale
Per distinguere due classi di dati, ad esempio una **classe A** (pazienti sani) e una **classe B** (pazienti con patologia cardiaca), è necessario definire una **decision boundary**, ovvero una linea di confine che separa le due categorie.  
Gli elementi del dataset che si trovano più vicini a questa linea di separazione vengono chiamati **support vectors**.
L’obiettivo dell’algoritmo è **massimizzare la distanza** tra la decision boundary e i punti di ciascuna classe più vicini ad essa.  
Più questa distanza (detta **margine**) è ampia, più le due classi risulteranno chiaramente distinte e la classificazione sarà stabile e affidabile.
### Support vector machine (SVM) e caso non lineare
Quando la relazione tra le variabili non è lineare — cioè quando non è possibile separare le due classi mediante una semplice retta — si utilizza una variante dell’SVM, chiamata **SVM con kernel**.  
In questi casi, i dati vengono **trasformati in uno spazio a dimensione superiore** (ad esempio da due a tre dimensioni) mediante una funzione kernel.
In questo nuovo spazio tridimensionale, diventa possibile tracciare un **piano di separazione** che distingue le due classi (es. “classe rossa” e “classe blu”).  
Una volta individuato il piano, la trasformazione inversa riporta il risultato nello spazio originario, dove la separazione tra classi appare come una **curva o superficie non lineare** (ad esempio una forma circolare o radiale).
Questa procedura consente di classificare correttamente dati che in origine non mostravano una separazione lineare, condizione frequente nei dataset cardiologici complessi.
### Alberi decisionali e information gain
Un altro metodo di classificazione ampiamente utilizzato nelle scienze di laboratorio è quello degli **alberi decisionali** (_Decision Trees_).  
Essi si basano su una sequenza di **domande sui dati**, che generano **ramificazioni** fino a raggiungere nodi “puri”, cioè nodi che contengono esclusivamente una classe (ad esempio solo pazienti sani o solo pazienti malati).
La costruzione dell’albero avviene in modo **iterativo**, scegliendo a ogni passaggio la variabile che permette di ottenere la **massima riduzione dell’impurità** del nodo.  
Questo miglioramento è misurato tramite il cosiddetto **information gain**, ossia il guadagno informativo ottenuto da ciascuna divisione.
### Misure di impurità: indice di Gini, entropia ed errore di classificazione
Per valutare la purezza dei nodi, vengono impiegati diversi criteri:
1. **Indice di Gini**  
    Misura la probabilità che un elemento scelto casualmente sia classificato in modo errato, ed è espresso come: $$\text{Gini} = 1 - \sum_{i = 1}^n P_{i}^2$$Se Gini = 0, il nodo è puro (continee una sola classe): valori più alti indicano una maggiore impurità
2. **Entropia**  
    Rappresenta il grado di disordine o incertezza del nodo: $$\text{Entropia} = - \sum_{i = 1}^n P_{i} \log_{2}(P_{i})$$Quando l’entropia è pari a 0, il nodo è completamente puro.  
    Maggiore è l’entropia, più miste sono le classi contenute nel nodo.
3. **Errore di Classificazione** 
    Pari a 1 - Pmax, dove Pmax è la probabilità della classe più frequente nel nodo 
    Questo metodo, pur meno preciso, può essere utile per una valutazione semplificata.
#### Random forest: foresta di alberi
Il **Random Forest** è un algoritmo di classificazione che si basa su un insieme (_ensemble_) di alberi decisionali.  
Come suggerisce il nome, la “foresta” è costituita da numerosi alberi, ciascuno costruito a partire da un **campionamento casuale** del dataset (con ripetizione, metodo _bootstrap_), e selezionando per ogni albero **un sottoinsieme casuale di variabili (feature)**.
Ogni albero fornisce una predizione e la classificazione finale viene determinata tramite **votazione maggioritaria** tra tutti gli alberi.  
Questo approccio:
- Riduce il rischio di **overfitting**,
- Diminuisce l’effetto del **rumore** nei dati,
- Aumenta la **robustezza** e la **stabilità** del modello.

L’unico svantaggio è un maggiore **costo computazionale**, dovuto al numero elevato di modelli costruiti.
#### K-nearest neighbors (K-NN)
Un altro metodo di classificazione è l’algoritmo **K-Nearest Neighbors (K-NN)**.  
Esso si basa sul concetto di **vicinanza**: un elemento viene classificato in base alla classe predominante tra i suoi K vicini più prossimi, misurati secondo una **distanza** (ad esempio euclidea): $$d(x_{i}, x_{j}) = \sqrt{ \sum_{k = 1}^n (x_{ik} - x_{jk})^2 }$$I dati appartenenti alla stessa classe presentano distanze minori tra loro.  
Il metodo K-NN è intuitivo e può essere usato sia per **classificazione** che per **regressione**.  
Tuttavia, risulta **meno efficiente** su dataset di grandi dimensioni o con un numero elevato di variabili, poiché richiede calcoli intensivi per determinare le distanze.
#### Metriche di valutazione delle prestazioni
Nel campo cardiologico, per valutare l’efficacia dei modelli di classificazione si utilizzano diverse metriche, tra cui:
- **Accuratezza (Accuracy)**: proporzione di classificazioni corrette sul totale.
- **Sensibilità (Recall o True Positive Rate)**: capacità di individuare correttamente i casi positivi.
- **Specificità**: capacità di riconoscere i casi negativi.
- **Precisione (Precision)**: frazione dei veri positivi tra tutti i casi classificati come positivi.
#### Curva ROC e AUC (area under the curve)
Una delle metriche più utilizzate in ambito medico è la **Curva ROC (Receiver Operating Characteristic)**.
Essa rappresenta graficamente la relazione tra il **True Positive Rate (TPR)** e il **False Positive Rate (FPR)**, dove: $$TRP = \frac{\text{TP}}{\text{TP + FN}} \quad e \quad \text{FPR} = \frac{\text{FP}}{\text{FP + TN}}$$L’**area sotto la curva (AUC)** indica la capacità complessiva del modello di discriminare tra le due classi:
- AUC=1.0: classificatore perfetto
- AUC=0.8: buona classificazione (comune nei modelli cardiologici)
- AUC=0.5: assenza di potere discriminante (equivalente al lancio di una moneta)

Un modello ideale tende ad avere una curva ROC che si avvicina all’angolo superiore sinistro del grafico, dove i **falsi positivi** sono nulli e i **veri positivi** sono massimi.
#### Ottimizzazione dei modelli di classificazione
Ogni modello di classificazione (logistico, SVM, Random Forest o K-NN) è caratterizzato da parametri interni che devono essere **ottimizzati** per massimizzare una specifica metrica di prestazione.
Ad esempio, nel contesto cardiologico possiamo desiderare di **massimizzare l’accuratezza** o l’**AUC** per ottenere una migliore distinzione tra pazienti sani e patologici.  
Questa ottimizzazione si ottiene mediante **ricerca di iperparametri** (come C per la regressione logistica o K per K-NN) e tecniche come la **validazione incrociata**, che permettono di valutare la performance del modello su dati non ancora visti.
##### Ottimizzazione degli iperparametri nei modelli di classificazione
In un modello di machine learning applicato alle scienze tecniche di laboratorio in cardiologia, alcune variabili fondamentali — come il valore del parametro C nei modelli regolarizzati o la profondità massima degli alberi nei modelli basati su decision tree — influenzano significativamente la qualità della classificazione.
L’obiettivo centrale è ottimizzare questi **iperparametri** tramite un processo chiamato **hyperparameter tuning**, che consiste nel selezionare le configurazioni più efficaci all’interno di una griglia di possibili valori, al fine di ottenere un modello che **massimizzi la metrica desiderata** (di solito accuracy o AUC).
### Train, validation e test set
Per effettuare un tuning affidabile, è necessario utilizzare dati che il modello **non ha mai visto**, così da evitare sovrastima delle prestazioni.  
Questo avviene mediante un processo chiamato **validazione**, che prevede la suddivisione del dataset originario in tre parti:
1. **Training set**: utilizzato per addestrare il modello.
2. **Validation set**: usato per valutare gli iperparametri durante il tuning.
3. **Test set**: insieme finale, completamente indipendente, utile per verificare la bontà del modello dopo la scelta degli iperparametri.

Dopo aver selezionato gli iperparametri ottimali (ad esempio, una profondità massima pari a 20 e una foresta composta da 100 alberi nel caso del Random Forest), il modello definitivo viene testato sul **test set**, composto da dati mai utilizzati nelle fasi precedenti.
#### Problema dei piccoli campioni e cross-validation
In cardiologia, come in molte aree biomediche, si lavora spesso con datasets di dimensioni ridotte, specialmente nello studio di patologie rare o di specifiche popolazioni cliniche.  
Dividere il dataset in tre parti (train, validation e test) può risultare svantaggioso quando, ad esempio, si dispone solo di 100 pazienti suddivisi in due sottotipi patologici.
Per ovviare a questo limite, si utilizza la **cross-validation**, in particolare la **k-fold cross-validation**.  
Il dataset viene suddiviso in k parti (fold), e il processo di validazione viene ripetuto kkk volte:
- A ogni iterazione un fold diverso funge da test set
- I restanti k−1 sono utilizzati come training
- Le prestazioni finali sono calcolate come **media** delle prestazioni ottenute in ciascuna iterazione

Questo permette di utilizzare **tutto il campione**, riducendo la perdita di dati e migliorando l'affidabilità delle metriche.
#### Grid search e random search
Esistono due principali strategie di ottimizzazione degli iperparametri:
##### Grid search
La **Grid Search** consiste nel definire una vera e propria griglia di valori, ad esempio:
- Numero di alberi: da 10 a 200
- Profondità dell’albero: da 5 a nessun limite
- Valori del parametro C: da 0.01 a 10

Il modello viene testato **esaustivamente** per ogni combinazione possibile.  
Questo metodo:
- garantisce un’esplorazione completa dello spazio degli iperparametri
- richiede un costo computazionale elevato
##### Random search
La **Random Search**, invece, seleziona casualmente combinazioni di iperparametri all’interno degli intervalli definiti.  
È molto più veloce, richiede meno risorse e spesso trova soluzioni vicine al massimo, soprattutto quando gli iperparametri più rilevanti sono pochi rispetto al totale.
La scelta tra i due metodi dipende dalle esigenze progettuali:
- massima precisione → Grid Search
- rapidità e riduzione del costo computazionale → Random Search
## Modelli di regressione
Dopo aver esaminato i modelli di classificazione, è importante considerare anche i **modelli di regressione**, il cui obiettivo è prevedere un valore quantitativo.  
In cardiologia ciò può riguardare:
- il livello di un biomarcatore
- la frazione di eiezione
- la temperatura misurata in laboratorio
- parametri emodinamici

La regressione più semplice e fondamentale è la **regressione lineare**.
### Regressione lineare: modello e interpretazione
In un modello di regressione lineare, si considerano:
- una **variabile dipendente** (output)
- una o più **variabili indipendenti** (feature cliniche o di laboratorio)

La relazione è modellata come: $$y = \beta_{0} + \beta_{1}x_{1} + \beta_{2}x_{2} + \dots + \beta_{n}x_{n}$$La regressione lineare cerca di **fittare una retta** (o iperpiano) che meglio rappresenta i dati.  
Nel grafico dei valori osservati, alcuni punti giacciono più vicino alla retta stimata, mentre altri se ne distanziano maggiormente.
La distanza verticale tra un punto e la retta è detta **residuo** o **errore**: $$\epsilon_{i} = y_{i} - \hat{y}_{i}$$L’obiettivo del modello è **minimizzare la somma dei quadrati dei residui**, ovvero: $$\min \sum_{i = 1}^n \epsilon_{i}^2$$Questo consente di ottenere la retta che meglio approssima la relazione tra variabili cliniche e variabile da predire.
#### Valutazione dell'errore e significato clinico
Le deviazioni dei punti dalla retta forniscono indicazioni importanti sulla **variabilità del dato clinico**.  
Un paziente che presenta un valore molto distante dalla regressione potrebbe mostrare:
- anomalie fisiologiche
- errori di misurazione di laboratorio
- condizioni cardiologiche atipiche

La regressione lineare, pur semplice, rappresenta un primo strumento fondamentale nella modellazione quantitativa dei dati cardiologici.
## Rappresentazione grafica nei modelli regressivi
Per comprendere il funzionamento della regressione nel contesto delle scienze tecniche di laboratorio applicate alla cardiologia, consideriamo un grafico in cui:
- sull’asse **X** rappresentiamo una variabile scelta (ad esempio una misura clinica o laboratoristica dei pazienti);
- sull’asse **Y** riportiamo il valore target, che nel caso della classificazione potrebbe essere una variabile binaria (sano/malato).

Ogni punto del grafico rappresenta un paziente, e il modello di regressione tenta di individuare una **linea** che descriva l’andamento complessivo della relazione fra variabile esplicativa e variabile risposta.
### La regressione lineare: modello e significato
La linea individuata dal modello (ad esempio la linea arancione del grafico) è descritta dalla classica equazione della retta: $$y = mx + b$$Dove:
- $m$ è il **coefficiente angolare**, che esprime la tendenza della linea;
- $b$ è il **bias** o intercetta.

Ogni paziente che si colloca **sulla retta** rappresenta un caso perfettamente predetto dal modello.  
Tuttavia, molti pazienti si trovano **al di sopra o al di sotto** della linea: la distanza verticale fra il punto e la retta è chiamata **errore**, o **offset**: $$\epsilon_{i} = y_{i} - \hat{y}_{i}$$L’obiettivo della regressione lineare è **minimizzare l’errore complessivo**, ovvero: $$\min \sum_{i = 1}^n \epsilon_{i}^2$$in modo da far sì che tutti i pazienti risultino il più possibile vicini alla linea di regressione.
### Dalla regressione lineare alla regressione multivariata
L’esempio precedente riguarda la regressione lineare semplice, cioè quella che utilizza **una sola variabile esplicativa**.
Nel caso in cui il numero delle variabili (feature) aumenti, la regressione non produce più una “retta” ma un **piano** (o iperpiano, se le dimensioni sono ancora maggiori).
Il modello diventa allora: $$y = \beta_{0} + \beta_{1}x_{1} + \beta_{2}x_{2} + \dots + \beta_{n}x_{n}$$Questa è chiamata **regressione lineare multipla**.
#### Esempio biologico: dataset delle vendite delle case
Per chiarire il concetto, si può esaminare un dataset realistico come quello relativo alle vendite delle case, che contiene diverse feature (numero di stanze, superficie, età dell’edificio, ecc.) e una variabile target (prezzo).
L’analisi esplorativa dei dati inizia osservando la **correlazione** tra ciascuna feature e il target. Ad esempio, la correlazione tra:
- **numero di stanze** e **prezzo** può essere lineare e positiva;
- altre variabili possono invece mostrare andamenti non lineari.

Quando si rappresentano graficamente i dati:
- nel caso del numero di stanze, i punti possono seguire bene una retta → **relazione lineare**;
- in altri casi il grafico mostra curvature o dispersione → **relazione non lineare**.

Se la correlazione con il target è debole o se il grafico mostra un andamento chiaramente non lineare, l’uso della regressione lineare **non è appropriato**.
#### Correlazione e scelta del modello in ambito cardiologico
Nelle scienze tecniche di laboratorio applicate alla cardiologia, è fondamentale eseguire sempre una fase di **analisi esplorativa dei dati**.
Ad esempio:
- correlazione tra **BMI** e **frequenza cardiaca**,
- correlazione tra **numero di episodi di aritmia** e **un parametro laboratoristico**,
- correlazione tra **parametri ecocardiografici** e **misure ematiche**.

Prima di costruire un modello, occorre verificare:
1. Esiste una correlazione?
2. L’andamento dei dati è lineare o no?

Se la relazione è lineare, la regressione lineare è adeguata.  
Se la relazione è non lineare, occorre utilizzare un modello diverso (ad esempio regressione polinomiale, regressione con kernel o modelli non lineari).
#### Esempio applicato: regressivo lineare sul numero di stanze
Nel caso in cui abbiamo verificato che:
- la relazione tra il numero di stanze e il prezzo della casa è lineare,
- i punti si dispongono intorno a una retta,

è possibile utilizzare la regressione lineare semplice per predire il prezzo in funzione del numero di stanze.
### Metodo RANSAC nella regressione
Un metodo particolare, utilizzato quando nel dataset sono presenti **outlier** che potrebbero distorcere la retta di regressione, è il metodo **RANSAC (Random Sample Consensus)**.
Il procedimento consiste nel:
1. Selezionare casualmente un **sottinsieme dei dati**.
2. Costruire un modello di regressione su questo sottoinsieme.
3. Verificare quali punti del dataset totale risultano coerenti con il modello (inliers).
4. Ripetere iterativamente questo processo per ottenere un modello stabile e robusto agli outlier.

RANSAC è particolarmente utile in contesti clinici o di laboratorio in cui possono comparire valori anomali dovuti a:
- errori di misura,
- interferenze analitiche,
- condizioni fisiopatologiche estreme.
#### Identificazione degli outlier tramite metodo RANSAC
Nel contesto dell’analisi dei dati cardiologici, può accadere che alcuni pazienti presentino valori anomali (outlier), spesso dovuti a:
- errori analitici,
- condizioni cliniche eccezionali,
- misurazioni effettuate in condizioni non standard.

Quando si applica una regressione lineare, i punti che si trovano molto distanti dalla linea di regressione presentano un **offset elevato**, cioè una differenza verticale molto ampia rispetto alla retta stimata.
Il metodo **RANSAC (Random Sample Consensus)** permette di identificare in modo robusto questi outlier grazie a un processo iterativo:
1. seleziona casualmente un sottoinsieme del dataset;
2. costruisce un modello di regressione sulla base di questi dati;
3. valuta quali dati del dataset completo siano coerenti con il modello (inliers) e quali ne siano lontani (outliers);
4. ripete il processo più volte, fino a individuare un modello stabile.

Una volta individuati gli outlier, si possono:
- **eliminare**, per migliorare le performance del modello,
- **mantenere**, consapevoli del fatto che influenzeranno le stime e che rappresentano casi clinicamente significativi.
### Metriche di performance della regressione
Per valutare l’accuratezza della regressione in ambito cardiologico, si utilizzano metriche quantitative.
#### Mean squared error (MSE)
Il **Mean Squared Error** è definito come: $$MSE = \frac{1}{n} \sum_{i = 1}^n (y_{i} - \hat{y}_{i})^2$$Dove:
 - $y_{i}$: valore reale
 - $\hat{y}_{i}$: valore predetto

Interpretazione:
- MSE **alto** → il modello ha errori consistenti, predice male i valori clinici (es. stima della gittata cardiaca o della pressione).
- MSE **basso** → il modello approssima bene i valori misurati.
#### Coefficiente di determinazione $R^2$
E' definito come: $$R^2 = 1 - \frac{\sum(y_{i} - \hat{y}_{i})}{\sum(y_{i} - \bar{y})^2}$$Dove:
- $R^2 \approx 1$: il modello spiega quasi del tutto la variabilità dei dati
- $R^2 \approx 0$: Il modello non spiega la variabilità, quindi non è utile

Nel contesto cardiologico, il valore delle metriche deve essere sempre interpretato dal **clinico**, che valuta se le stime ottenute hanno significato biologico o fisiologico.
### Regolarizzazione nella regressione lineare
La regressione lineare, soprattutto con molte variabili (ad esempio dataset cardiologici con centinaia di marcatori, parametri ecocardiografici e segnali elettrofisiologici), può risultare instabile. Per questo si utilizzano metodi di **regolarizzazione**, che riducono o eliminano coefficienti inutili.
#### Regolarizzazione L2 (ridge)
Aggiunge una penalizzazione basata sulla somma dei quadrati dei coefficienti: $$\text{Loss}_{\text{Ridge}} = \sum (y - \hat{y})^2 + \lambda \sum \beta_{j}^2$$Si riducono i coefficienti troppo grandi, stabilizzando il modello.
#### Regolarizzazione L1 (LASSO)
Aggiunge una penalizzazione basata sui valori assoluti dei coefficienti: $$\text{Loss}_{\text{LASSO}} = \sum (y - \hat{y})^2 + \lambda \sum |\beta_{j}|$$Si eliminano completamente le variabili irrilevanti ponendo il loro coefficiente a **zero**. E' utile quando il dataset contiene molte feature poco informative.
#### Elastic net
Combinazione di Ridge e LASSO: $$\text{Loss}_{\text{EN}} = \sum(y - \hat{y}) + \lambda_{1} \sum |\beta_{j}| + \lambda_{2} \sum \beta_{j}^2$$È un compromesso equilibrato tra riduzione dei coefficienti e selezione delle variabili.
### Regressione con alberi decisionali
Gli **alberi decisionali di regressione** rappresentano un approccio non lineare, molto utilizzato quando i dati cardiologici mostrano interazioni complesse tra variabili (ad esempio tra parametri ematici, variabili demografiche e misure strumentali).
Caratteristiche principali:
- suddividono lo spazio dei dati tramite decisioni successive;
- la profondità dell’albero e il numero dei nodi dipendono dagli iperparametri;
- ogni foglia fornisce un valore numerico finale (output della regressione).
#### Random forest regression
La **Random Forest Regression** costruisce numerosi alberi decisionali indipendenti e combina i risultati.
Procedura:
1. si sceglie un numero di alberi (es. 1000);
2. ogni albero è costruito su un campionamento casuale dei pazienti e delle variabili;
3. ogni albero produce un valore di output;
4. il valore finale del modello è la **media** di tutte le predizioni.

Questa tecnica:
- riduce l’overfitting,
- stabilizza il modello,
- è robusta ai dati cardiologici rumorosi o eterogenei.

Gli iperparametri, come:
- numero di alberi,
- profondità massima,
- numero minimo di campioni per foglia,

non vengono scelti arbitrariamente, ma ottimizzati tramite:
- **Grid Search**,
- **Randomized Search**,

come illustrato nelle sezioni precedenti.
## Apprendimento non supervisionato in cardiologia
L’apprendimento non supervisionato rappresenta un insieme di tecniche utili per analizzare dati complessi senza avere a disposizione un valore target, cioè senza sapere a priori se un paziente appartiene a un determinato gruppo clinico (ad esempio sano, a rischio, patologico).  
Si tratta quindi di uno strumento fondamentale quando si vuole:
- eseguire un’analisi esplorativa dei dati cardiologici,
- identificare pattern o gruppi naturali all’interno del dataset,
- ridurre la dimensionalità quando le variabili sono molte (parametri biochimici, dati emodinamici, segnali ECG, misure ecocardiografiche),
- preparare i dati per successive analisi supervisionate.

In questo contesto i **cluster** rappresentano gruppi di pazienti che condividono caratteristiche simili, pur senza avere un'etichetta clinica predefinita.
### Concetto di cluster e distanza tra pazienti
Quando consideriamo pazienti con numerosi parametri cardiologici, la distanza tra loro (ad esempio distanza euclidea nello spazio delle feature) indica quanto due soggetti siano simili.
Se due pazienti presentano una distanza molto ridotta, significa che condividono caratteristiche simili e quindi possono appartenere allo stesso cluster.  
Al contrario, distanze elevate indicano differenze marcate e dunque l’appartenenza a gruppi diversi.
#### Esempio generale: clusterizzazione per comportamenti di acquisto
Per chiarire il concetto, si può pensare a un esempio fuori dalla cardiologia: clienti di un supermercato con comportamenti diversi in termini di spesa e frequenza di visita.  
Una clusterizzazione potrebbe identificare:
- clienti che spendono molto e visitano poco il supermercato,
- clienti che spendono poco ma frequentano spesso,
- clienti che spendono molto e visitano frequentemente.

Allo stesso modo, nella cardiologia di laboratorio, il clustering permette di raggruppare pazienti in base a combinazioni di variabili come:
- livelli di troponina
- frequenza cardiaca,
- parametri ecocardiografici,
- profilo lipidico,
- marcatori di infiammazione.
#### Algoritmo K-means per la clusterizzazione
Uno dei metodi più comuni è **K-Means**, che richiede di stabilire a priori il numero di cluster desiderati.  
Il procedimento è il seguente:
1. si sceglie un numero k di cluster (parametro progettuale);
2. si individuano dei punti centrali (centroidi), rappresentati graficamente spesso con un asterisco;
3. ogni paziente viene assegnato al cluster il cui centro è più vicino;
4. i centroidi vengono aggiornati;
5. il processo continua iterativamente finché la configurazione non si stabilizza.

Il centro di ogni cluster rappresenta il **punto più rappresentativo** del gruppo, cioè il paziente “medio” dal punto di vista delle variabili considerate.
#### Scelta del numero ottimale di cluster: metodo Elbow
Determinare il numero corretto di cluster è fondamentale.  
Un metodo oggettivo per questa scelta è il **Metodo Elbow**, che consiste nel:
- calcolare la somma delle distanze al quadrato tra ciascun dato e il centro del proprio cluster,
- ripetere questo calcolo per diversi valori di k,
- rappresentare graficamente il risultato.

La **somma delle distanze al quadrato** è spesso indicata come: $$SSE(k) = \sum_{i = 1}^n ||x_{i} - c_{k(i)}||^2$$Dove:
- $x_{i}$: vettore del paziente
- $c_{k(i)}$: centro del cluster assegnato

Nel grafico si individua un “ginocchio” (elbow):  
il punto oltre il quale aggiungere altri cluster migliora pochissimo la riduzione della distorsione.  
Questo punto rappresenta il valore ideale di k.
#### Utilizzo di K-means come base per un'analisi supervisionata
Una volta individuati i cluster, questi possono diventare **nuove etichette** per un’eventuale successiva analisi supervisionata.  
Ad esempio, dopo aver scoperto che i pazienti si raggruppano naturalmente in tre cluster, si possono utilizzare tali etichette per costruire un modello classificativo che impari a distinguere automaticamente questi gruppi in base alle caratteristiche iniziali.
### Cluster gerarchico
Oltre a K-Means, esiste un altro metodo: il **clustering gerarchico**, che può seguire due approcci
- **Bottom-up (agglomerativo)**: ogni paziente parte come cluster singolo e i gruppi vengono progressivamente uniti.
- **Top-down (divisivo)**: si parte da un unico cluster contenente tutti i pazienti, che viene poi diviso in modo iterativo.

Questo approccio genera una struttura ad albero (dendrogramma) utile per visualizzare i livelli di somiglianza tra i soggetti.
Nel clustering gerarchico, i pazienti vengono inizialmente considerati come elementi singoli, ognuno appartenente a un proprio cluster elementare.  
Il metodo procede calcolando iterativamente la distanza tra i soggetti e unendo progressivamente quelli più simili tra loro.

Ad ogni passaggio:
- si individuano le coppie (o gruppi) con distanza minima,
- questi vengono fusi in un nuovo cluster,
- la procedura continua fino a ottenere raggruppamenti sempre più ampi.

Man mano che si “sale” lungo l’altezza del dendrogramma, i cluster diventano più grandi perché includono aggregazioni successive di soggetti.
#### Costruzione del dendrogramma
Il **dendrogramma** rappresenta graficamente questo processo di unione progressiva.  
Ogni “altezza” del grafico corrisponde alla distanza alla quale due cluster vengono fusi.
Ad esempio:
- due pazienti con distanza molto ridotta vengono uniti alla base del dendrogramma, formando un cluster elementare;
- successivamente, cluster vicini tra loro, anch’essi caratterizzati da distanze basse, vengono uniti formando cluster più estesi;
- procedendo in altezza, il numero dei cluster diminuisce perché le loro dimensioni aumentano.

Il dendrogramma permette di visualizzare
- come si formano i cluster nel tempo,
- quali gruppi sono più simili,
- a quali livelli di distanza avvengono le unioni.
##### Scelta del numero di cluster tramite altezza del dendrogramma
A differenza dell’algoritmo K-Means, che richiede di impostare in anticipo il numero di cluster, il clustering gerarchico permette di scegliere i gruppi **in base all’altezza del dendrogramma**.
Tracciando una linea orizzontale (ad esempio rossa o blu) a una determinata altezza si determinano i cluster risultanti:
- una linea posta più in basso produce **più cluster**,
- una linea più alta produce **meno cluster**, perché racchiude aggregazioni più ampie.

Il metodo permette quindi di decidere visivamente:
- quanti gruppi considerare,
- a quale distanza ritenere clinicamente rilevante la separazione tra i pazienti,
- quali soggetti risultano realmente simili secondo le variabili disponibili.
#### Interpretazione clinica nel contesto cardiologico
Applicato alla cardiologia, il clustering gerarchico può evidenziare sottogruppi di pazienti accomunati da profili simili, ad esempio:
- pattern biochimici (troponina, BNP, D-dimero, marker infiammatori),
- parametri emodinamici
- caratteristiche ECG o ecocardiografiche,
- combinazioni di fattori di rischio cardiometabolico.

Il dendrogramma consente di valutare rapidamente quali soggetti risultano simili e quali, invece, appartengono a gruppi distanti per caratteristiche cliniche.