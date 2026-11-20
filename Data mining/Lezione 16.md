

# Introduzione alla problematica di classificazione
Immaginiamo un problema in cui abbiamo due categorie (o classi) distinte, come ad esempio pazienti con tumori maligni e non maligni. Sapendo a priori che i dati appartengono a due classi, possiamo definire una tipologia di problema di classificazione supervisionata. Questo tipo di problema richiede spesso grandi quantità di dati, ma ipotizziamo che in questo caso il numero di dati a disposizione sia limitato. Nonostante ciò, possiamo comunque sfruttare le informazioni osservazionali per determinare a quale classe potrebbe appartenere un nuovo elemento analizzando i dati già acquisiti.
# Definizione della soglia di separazione
Se osserviamo i dati disponibili, possiamo identificare un “valore di soglia” che ci permette di distinguere tra le due classi. Questa soglia si basa sul confronto tra i nuovi dati e i valori di riferimento dei dati già osservati. In termini geometrici, possiamo pensare a questa soglia come il punto mediano tra il dato appartenente alla classe “rossa” più vicino e quello appartenente alla classe “blu” più vicino. Questo valore rappresenta, quindi, una divisione tra le due classi, anche se non abbiamo esplicitato che cosa rappresentano gli assi o il tipo di valori sui quali stiamo lavorando.
## Separazione geometrica fra le classi
Dal punto di vista geometrico, possiamo definire un elemento di separazione identificando il punto in cui le osservazioni delle due classi sono più vicine. Questo “confine” è utile per determinare un criterio di distinzione tra le due classi. Per costruire questo modello, dobbiamo:
1. Definire il problema specifico, ovvero capire quale tipo di dati stiamo analizzando.
2. Verificare quali sono gli elementi distintivi delle classi in modo da poter determinare una soglia efficace per la classificazione.
## Vettori di supporto e classificazione del modello
Consideriamo ora il concetto di “vettore di supporto”. In un caso semplice, possiamo immaginare che i dati siano rappresentati su una linea monodimensionale. Questi vettori di supporto rappresentano gli elementi delle due classi che sono più vicini tra loro. Il motivo per cui li chiamiamo “vettori” è perché, in matematica, un vettore $v$ è un insieme di valori, e in questo contesto stiamo mappando le caratteristiche dei dati in un'unica dimensione. 
Supponiamo, ad esempio, di avere informazioni su pazienti, come nome, età, peso, e altri dati. In questo modello, stiamo semplificando queste informazioni su una scala monodimensionale per rendere il concetto più gestibile. Pertanto, i vettori di supporto identificano gli elementi delle due classi più vicini tra loro, aiutando nella costruzione di un confine tra le due categorie note a priori.
## Algoritmo di classificazione basato su Support Vector Machine (SVM)
Il metodo descritto qui si collega alla metodologia della Support Vector Machine (SVM), un algoritmo di classificazione supervisionata che sfrutta i vettori di supporto per creare un confine di separazione tra due classi. Quando un dataset contiene dati di cui le classi sono note a priori, l’algoritmo SVM è in grado di identificare un elemento di separazione ben definito, che possiamo utilizzare per classificare nuovi dati futuri.
In pratica, il modello SVM prende in ingresso due insiemi di dati con caratteristiche che permettono di distinguerli. L’obiettivo è individuare una caratteristica binaria (o una combinazione di caratteristiche) che permetta di suddividere i dati in due sottoinsiemi, come la classe $C_1$ (ad esempio, pazienti obesi) e la classe $C_2$ (ad esempio, pazienti non obesi). Se arriva un nuovo dato, il modello SVM può stabilire se esso appartiene alla classe degli obesi e non obesi, oppure, in un altro contesto, alla classe dei tumori maligni o benigni. 
### Introduzione all'iperpiano e classificazione con SVM
Per iniziare, definiamo meglio il concetto di "valore di soglia" all'interno della classificazione: questo elemento, chiamato in realtà “iperpiano”, rappresenta il confine che separa due classi nello spazio multidimensionale. In alcuni esempi semplici, come classificare immagini di cani e gatti, un algoritmo di Support Vector Machine (SVM) può essere impiegato per distinguere tra le classi anche in situazioni bidimensionali o multidimensionali.
### Classificazione in spazi bidimensionali e tridimensionali
Quando i dati si trovano in uno spazio bidimensionale, l’elemento di separazione tra le due classi assume la forma di un “piano” bidimensionale, che funge da confine divisorio. Se abbiamo dati caratterizzati da tre dimensioni, l’elemento di separazione sarà un piano tridimensionale che divide lo spazio in modo netto. Ad esempio, se classifichiamo pazienti obesi e non obesi utilizzando variabili come altezza e peso, questi dati possono essere rappresentati in uno spazio tridimensionale, e il confine di separazione tra le due classi sarà un iperpiano.
### Concetto di vettori di supporto
I “vettori di supporto” sono elementi essenziali della metodologia SVM; rappresentano i punti dei dati di ciascuna classe che sono più vicini all’iperpiano di separazione. Il concetto di vettore in questo contesto si riferisce a un insieme di caratteristiche che definiscono ciascun elemento, e che sono mappate in uno spazio multidimensionale. L’obiettivo dell’SVM è identificare questo iperpiano che permette di distinguere tra le due classi con la massima distanza possibile tra i vettori di supporto di ciascuna classe.
#### Separazione degli oggetti nello spazio e rilevanza dell'iperpiano
Nel contesto della classificazione, la soglia non è rappresentata da un singolo valore ma da un oggetto nello spazio ridotto di una dimensione rispetto allo spazio dei dati. In uno spazio 3D (con assi $x, y, z$), l’iperpiano di separazione sarà un piano bidimensionale; in uno spazio bidimensionale, invece, l’elemento di separazione sarà una retta. L’obiettivo è quindi scegliere una retta o un piano che permetta di separare le classi in modo netto, posizionando ogni nuovo dato in una delle due parti dello spazio.
#### Selezione dell'iperpiano e metodologia SVM
La scelta dell’iperpiano ottimale avviene dopo aver posizionato gli oggetti nello spazio e dipende dai vettori di supporto: sono questi elementi, i più vicini al confine, che determinano la posizione e l’orientamento dell’iperpiano. In sintesi, il metodo SVM si basa sul calcolo di una separazione spaziale tra le classi, identificando i vettori più vicini al confine e generando così una “barriera” che separa le classi, assicurando che il modello possa classificare correttamente nuovi dati in base alla loro posizione rispetto all’iperpiano di separazione.
### Vettori di supporto e metrica di separazione
I vettori di supporto sono gli elementi che definiscono il confine di separazione tra le classi e possono essere diversi, a seconda della distribuzione dei dati. Questi vettori devono essere caratterizzati in base a una metrica di distanza rispetto all’elemento di separazione, noto come "iperpiano". In uno spazio bidimensionale, l'iperpiano è rappresentato da una retta, mentre in uno spazio tridimensionale diventa un piano, e in generale, per uno spazio $n$-dimensionale, si riduce a una figura di $n - 1$ dimensioni. 
#### Concetto di metrica e la necessità di definire una distanza
Per separare i due insiemi di dati, è essenziale definire una metrica di distanza, ovvero un criterio per misurare quanto vicini o lontani sono i punti nello spazio dati. Per esempio, se analizziamo pazienti con caratteristiche che possono indicare una maggiore o minore probabilità di carcinoma maligno o benigno, dobbiamo avere un criterio per valutare questa "distanza". La distanza potrebbe basarsi su diversi parametri: potrebbe derivare dal contrasto di un'immagine medica oppure da analisi dei valori di specifici marcatori.
Graficamente, possiamo rappresentare questa distanza tra due classi tracciando due rette parallele, dove un elemento vicino all’iperpiano di separazione risulta più prossimo alla retta parallela che passa attraverso l’elemento più vicino alla classe opposta.
#### Definizione di margine e vettori di supporto
Il "margine" è definito come la somma delle distanze tra l’iperpiano di separazione e i vettori di supporto delle due classi. Per calcolare questa distanza, costruiamo delle rette parallele all'iperpiano attraverso i vettori di supporto, in modo da massimizzare il margine tra le due classi. Tuttavia, poiché l'SVM è già implementato in librerie di machine learning, non è necessario costruire manualmente questo margine. È comunque importante comprendere quando utilizzare l'SVM e con quali tipi di dati, specialmente quando i dati sono limitati ma è necessario separare due classi in modo chiaro.
#### Sfide con dati inconsistenti ed overlapping
L'efficacia di un SVM può diminuire quando i dati iniziano a sovrapporsi o a diventare meno distinti. Immaginiamo, ad esempio, di avere un dataset con dati classificati erroneamente: un paziente inizialmente etichettato come "rosso" (ad esempio, indicativo di una determinata caratteristica) risulta poi appartenere alla classe "blu" dopo test successivi. Questi errori possono rendere difficile mantenere un margine di separazione stabile e affidabile.
Quando i dati si mescolano o diventano più complessi da separare, diventa più arduo individuare i vettori di supporto che formano un confine chiaro tra le classi. Una soluzione è introdurre una dimensione aggiuntiva nello spazio dati, consentendo una separazione più netta tra i gruppi e facilitando la definizione dell'iperpiano di separazione, anche in situazioni di forte sovrapposizione tra le classi.
#### Aggiunta di dimensioni nello spazio di dati
Quando parliamo di vettori nello spazio dati, consideriamo che essi possano avere più dimensioni. Aggiungere una dimensione significa passare dallo spazio originario a uno spazio $n + 1$-dimensionale, introducendo così un nuovo attributo che può essere una combinazione di quelli esistenti o una nuova informazione rilevante. Esempio matematico comune per questo processo è prendere i valori dei dati su un asse, come l'asse $x$, e calcolarne il quadrato per ognuno. Questa trasformazione introduce anche una nuova dimensione, che permette così di rappresentare i dati in uno spazio ampliato, facilitando così l'individuazione di confini di separazione. 
#### Iperpiano, vettori di supporto e cambiamenti nella forma dei dati
In uno spazio bidimensionale, il confine di separazione tra le classi può essere rappresentato da una retta. Tuttavia, passando a una dimensione superiore, i dati possono assumere forme diverse, come una curva o una parabola, che permettono di isolare con più efficacia le classi. In questo contesto, i vettori di supporto, cioè i punti di confine che rappresentano la separazione tra le classi, diventano fondamentali per definire l'iperpiano di distinzione nello spazio.
#### Margine di separazione ed aggiunta di dimensioni per migliorare la classificazione
Se il dataset è complesso o in continua evoluzione, può diventare necessario ricalcolare l'iperpiano di separazione per adattarlo alle nuove informazioni. Quando i dati non sono ben distinti, l'aggiunta di una dimensione può migliorare la distinzione tra le classi. Ad esempio, se trasformiamo un insieme di dati unidimensionali in bidimensionali utilizzando una funzione come $x^2$, i dati distribuiti su una linea possono esssere rappresentati in una curva (come una parabola). A questo punto, possiamo calcolare un confine di separazione, come una retta, per dividere anche le due clasis con maggiore margine di separazione. 
#### Massimizzare il margine fra le classi. 
Per garantire una separazione efficace, il margine tra i vettori di supporto più vicini deve essere massimizzato. Questo significa identificare un confine (come una retta o un piano) che ottimizza la distanza tra i vettori di supporto delle due classi. L'SVM cerca quindi un iperpiano che massimizzi il margine e permette di distinguere chiaramente le classi anche in spazi più complessi.
#### Funzione di separazione e complessità dell'iperpiano
In molti casi, la funzione di separazione non è semplicemente una retta o un piano uniforme, ma può assumere forme più complesse. Quando i dati sono rappresentati in spazi tridimensionali o di dimensioni superiori, il confine di separazione può richiedere una funzione non lineare che meglio si adatti alla distribuzione dei dati. L’iperpiano, quindi, può essere il risultato di una funzione complessa, necessaria per gestire dati distribuiti in modo irregolare o sovrapposti, garantendo che i vettori di supporto siano correttamente individuati e che la separazione sia ottimale.
#### Calcolo Offline della funzione di separazione
Il calcolo della funzione di separazione per il modello SVM viene eseguito in modalità "offline". Ciò significa che, una volta ottenuti i dati, il modello calcola una funzione di separazione (o iperpiano) e costruisce il modello di classificazione. Successivamente, quando arriva un nuovo campione, il modello utilizza questa funzione per classificarlo. La funzione di separazione può variare in complessità e potrebbe non essere una semplice retta o piano; infatti, si tratta spesso di una funzione matematica nota come "kernel", che può assumere forme non lineari in spazi multidimensionali.
### Funzione Kernel e separazione non lineare
In un contesto tridimensionale, l'iperpiano di separazione non è sempre un piano lineare uniforme; potrebbe richiedere una funzione complessa, come una curva a campana gaussiana, per dividere efficacemente lo spazio. Quando un nuovo elemento viene classificato, il modello applica la funzione $f$ al vettore in ingresso e verifica se il risultato si trovi sopra o sotto funzione di separazione. 
Sebbene una retta o un piano semplice siano desiderabili, la realtà dei dati richiede spesso funzioni di separazione più complesse per una classificazione efficace, perchè i dati non sempre si distribuiscono linearmente.
#### Importanza dell'esperto di dominio nella definizione di attributi
Un passo cruciale nel processo di classificazione è la selezione degli attributi di separazione, un compito che richiede la conoscenza dell'esperto di dominio. Per esempio, un esperto di dominio in oncologia è in grado di identificare le caratteristiche di un campione prostatico che suggeriscono un carcinoma maligno o benigno. Questi attributi vengono utilizzati per definire i vettori di supporto e costruire il modello SVM, che viene addestrato su un dataset, generalmente utilizzando il 70% dei dati per il training e riservando il restante 30% per la valutazione.
#### Calibrazione e valutazione del modello
Dopo la costruzione del modello SVM, si procede con la valutazione della sua accuratezza, utilizzando metriche come la matrice di confusione. Se l’accuratezza iniziale non soddisfa le aspettative, è possibile ottimizzare ulteriormente il modello agendo sul kernel della funzione di separazione. Per esempio, una funzione kernel che produce un’accuratezza del 65-70% può richiedere una revisione per garantire una separazione più precisa tra le classi.
##### Applicazione dell'SVM in ambiti con dati limitati e la dimensione dello spazio dati
L'SVM è particolarmente utile in contesti con una quantità limitata di dati iniziali, come nei casi di riconoscimento incrociato nelle immagini. Il modello può essere migliorato progressivamente, anche con pochi dati iniziali, adattandosi man mano che vengono aggiunti nuovi campioni. Una delle caratteristiche distintive dell'SVM è la capacità di mappare i dati in uno spazio di dimensione superiore quando la separazione risulta difficile nello spazio corrente. Questo aumento di dimensione, gestito automaticamente dalla libreria SVM, facilita la ricerca di un iperpiano di separazione efficace. Il kernel della funzione di separazione viene selezionato in base alla distribuzione dei dati: se una funzione semplice è inefficace, il modello può utilizzare un kernel più complesso, come una funzione polinomiale, per migliorare la classificazione.
##### Codifica in python ed applicazione del calcolo del margine
Implementare il calcolo della separazione con Support Vector Machine (SVM) in Python è un'operazione relativamente semplice e ampiamente utilizzata per l'analisi e la classificazione dei dataset. Nel contesto della separazione, l’obiettivo è scegliere la retta o l’iperpiano che massimizza il margine, ovvero la somma delle distanze tra le rette parallele passanti per i vettori di supporto di ciascuna classe. Scegliere il margine massimo permette di ottimizzare la separazione, minimizzando il rischio di errore di classificazione con nuovi dati.
### Scelta della linea di separazione ed ottimizzazione del margine
In uno spazio di separazione, potrebbero esserci diverse possibili linee o piani tra cui scegliere. Il criterio principale per selezionare quello “corretto” è massimizzare il margine, rappresentato dalla distanza tra i vettori di supporto delle due classi. Maggiore è il margine, più sicura e chiara sarà la separazione tra le classi. La funzione di ottimizzazione associata a questo processo massimizza il margine considerando i parametri $X$, che rappresentano lo spazio delle caratteristiche dei dati. 
### Definizione del margine totale e significatività della separazione
Il margine totale è la somma delle distanze tra l'iperpiano di separazione e i vettori di supporto di ciascuna classe. Un margine più ampio indica una maggiore significatività nella separazione tra le classi, riducendo così la probabilità di errore. Infatti, un margine più ampio implica una decisione più netta e meno soggetta a discrezionalità, rendendo il modello di classificazione più robusto e accurato.
#### Aggiunta di dimensioni e funzioni kernel per la separazione non lineare
In molti casi, una separazione lineare non è sufficiente per distinguere correttamente le classi. In queste situazioni, è possibile aumentare la dimensionalità dello spazio, mappando i dati in uno spazio superiore. Ad esempio, se si parte da uno spazio bidimensionale, si può aggiungere una terza dimensione utilizzando una trasformazione come $x_j^2 - x_1$, che aiuta a rendere la separazione più semplice e consente l'uso di un iperpiano lineare in questo nuovo spazio per distinguere efficacemente le classi. 
#### Funzione di trasformazione ed isomorfismo nello spazio dei dati
L’operazione di passare a uno spazio di dimensioni superiori non è una semplice traslazione, ma richiede una funzione di trasformazione che sia un isomorfismo. Questa funzione permette di mappare i dati in uno spazio in cui la separazione è più agevole e consente di riportare il risultato finale nello spazio originale una volta completata la classificazione. Ad esempio, aggiungere una dimensione ai nuovi dati come fatto nel training consente di sfruttare la separazione, e poi riconvertire i risultati nello spazio di partenza.
#### Kernel e scelta della funzione di separazione
La funzione di separazione (o "kernel") può essere lineare o non lineare, come nel caso di un kernel gaussiano. La scelta del kernel giusto è fondamentale per ottimizzare la separazione dei dati e dipende dalla distribuzione dei punti. L’elenco dei diversi kernel utilizzabili mostra varie opzioni; ogni kernel è progettato per trasformare lo spazio dei dati in modo tale che un iperpiano lineare possa distinguere meglio le classi nello spazio trasformato.
#### Importanza degli esempi e della rappresentazione visiva
Il testo di Morgan Kaufman fornisce numerosi esempi e illustrazioni per aiutare a comprendere il funzionamento della Support Vector Machine (SVM), sebbene la documentazione generale rimanga a volte generica. Un aspetto importante illustrato è come la SVM gestisca la mancanza di una distinzione lineare chiara nei dati. Quando i dati non sono separabili linearmente (ad esempio, quando classi diverse si sovrappongono nello stesso spazio), una soluzione comune è aumentare la dimensionalità dello spazio utilizzando una funzione di kernel. Questo consente di rappresentare le informazioni in una struttura differente, in cui la separazione è più agevole.
#### Concetto di margine e scelta della linea di separazione
Per separare due dataset, la SVM identifica i “vettori di supporto” che rappresentano i punti di confine tra le classi. In questo spazio multidimensionale, l’algoritmo traccia diverse linee o piani di separazione e seleziona quello che crea il margine più ampio, minimizzando così gli errori di classificazione. L’ampiezza del margine rappresenta la distanza totale tra i vettori di supporto di ciascuna classe, assicurando una maggiore separazione e riducendo il rischio di classificazioni errate.
#### Identificazione dell'iperpiano di separazione ed utilizzo delle funzioni kernel
Il processo di costruzione del modello SVM prevede due fasi principali. La prima fase consiste nell’individuare i vettori di supporto e quindi calcolare i punti di separazione. La seconda fase è quella in cui si definiscono uno o più iperpiani di riferimento, e l'algoritmo sceglie quello che massimizza la distinzione tra le classi. Per ottenere questa separazione, l'SVM utilizza diverse funzioni kernel:
- **Kernel Lineare**: per situazioni in cui i dati sono quasi separabili linearmente.
- **Kernel Polinomiale**: utile per separazioni più complesse che non seguono una linearità.
- **Kernel Gaussiano (RBF)**: utile per trasformare i dati in spazi non lineari in modo più flessibile.
- **Kernel Sigmoide**: adatto per spazi di dati complessi, creando confini di separazione curvi, simili a una “sella” nello spazio.
#### Vantaggi dell'SVM rispetto le reti neurali
Uno dei vantaggi principali dell'SVM è che, dopo l'apprendimento iniziale offline, può operare con nuovi dati in modo efficiente senza richiedere una nuova fase di apprendimento, come invece accade per le reti neurali. L’accuratezza e la scelta del kernel influenzano la capacità del modello di classificare correttamente nuovi elementi.
##### Implementazione di esempi di Python per la SVM
Per comprendere meglio l'uso delle Support Vector Machine (SVM), sono disponibili alcuni esempi di codice Python. Questi mostrano come le SVM possano essere utilizzate per classificare i dati separandoli con un iperpiano che massimizza il margine. Un elemento chiave è scegliere l'iperpiano che ottimizza la distanza tra i vettori di supporto di ciascuna classe, migliorando la capacità del modello di classificare nuovi dati. Ad esempio, se scegliessimo una linea $P_2$ con un margine ridotto, risulterebbe meno efficace nel separare chiaramente le classi rispetto ad una linea con margine maggiore. 
#### Importazione delle librerie e calcolo del modello. 
In pochi passaggi di codice Python, è possibiel importare librerie come `svm` per eseguire il caoclo di funzioni lineari o di punti più complesse, a seconda delle necessità di separazione dei dati. Ad esempio, si può cominciare con una funzione lineare, ma, in caso di dati non separabili linearmente, si possono introdurre anche nuovi funzioni kernel, come una funzione quadratica $x^2$, per ottenere quindi una separazione più accurata. Quando i dati di diverse classi (es. blu e rosso), si dispongono su una curva, una trasformazione quadratica può facilitare la separazione, garantendo che ciascuna classe rimanga nella propria regione dello spazio di dati. 
#### Adattamento del modello con nuovi dati e funzioni kernel
Quando nuovi dati, come quelli di pazienti aggiuntivi, vengono acquisiti e il modello non riesce più a classificarli correttamente, è necessario ricalibrare il modello SVM. Questo processo può includere l'adozione di kernel più avanzati per migliorare la separazione. Le funzioni kernel più comuni includono:
- **Kernel Lineare**: per separazioni dirette.
- **Kernel Polinomiale**: per separazioni su più dimensioni.
- **Kernel Gaussiano (RBF)**: per dati distribuiti in modo non lineare.
- **Kernel Sigmoide**: utile per separazioni con confini curvilinei.
##### Utilizzo dell'SVM in ambiti diversi ed applicazioni pratiche
La tecnica SVM è impiegata non solo in ambito medico, ma anche in problemi di ottimizzazione generali. Ad esempio, nei sistemi logistici, un SVM può essere utilizzato per ottimizzare le fermate degli autobus determinando se un nuovo percorso rientra in una classe ottimale. Il vantaggio principale di eseguire il calcolo offline è che permette di massimizzare l'accuratezza e l'efficienza, poiché l'SVM può gestire classificazioni complesse senza dover ripetere l'addestramento per ogni nuovo dato.
Per consolidare la comprensione di queste tecniche, vengono forniti esempi pratici di codice da utilizzare direttamente. Questi esempi permettono di esplorare vari scenari di separazione e di comprendere come la scelta del kernel e del margine influenzi il rendimento del modello in differenti contesti applicativi.
##### Vari codici che esemplificano il tutto in python
###### Classificazione SVM con Kernel lineare
```python
# Importa le librerie necessarie
import numpy as np
import matplotlib.pyplot as plt
from sklearn import svm
from sklearn.datasets import make_blobs

# Crea un dataset con due classi
X, y = make_blobs(n_samples=100, centers=2, random_state=6)

# Crea e addestra il modello SVM con un kernel lineare
clf = svm.SVC(kernel='linear')
clf.fit(X, y)

# Visualizza i dati e la linea di separazione
plt.scatter(X[:, 0], X[:, 1], c=y, s=30, cmap=plt.cm.Paired)

# Ottieni i vettori di supporto e traccia il margine
ax = plt.gca()
xlim = ax.get_xlim()
ylim = ax.get_ylim()

# Crea una griglia per il confine di separazione
xx = np.linspace(xlim[0], xlim[1], 30)
yy = np.linspace(ylim[0], ylim[1], 30)
YY, XX = np.meshgrid(yy, xx)
xy = np.vstack([XX.ravel(), YY.ravel()]).T
Z = clf.decision_function(xy).reshape(XX.shape)

# Traccia il confine di separazione e i margini
ax.contour(XX, YY, Z, colors='k', levels=[-1, 0, 1], alpha=0.5,
           linestyles=['--', '-', '--'])

# Evidenzia i vettori di supporto
ax.scatter(clf.support_vectors_[:, 0], clf.support_vectors_[:, 1], s=100,
           linewidth=1, facecolors='none', edgecolors='k')
plt.show()
```
In questo esempio, il modello cerca il miglior confine lineare fra le due classi. La linea centrale è il confine di separazione, mentre le due linee tratteggiate rappresentano i margini ai lati
###### Classificazione SVM con Kernel non lineare (RBF)
In questo esempio, utilizziamo il kernel RBF (Radial Basis Function), adatto per dati non separabili linearmente.

```python
# Importa le librerie necessarie
from sklearn import datasets
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC

# Crea un dataset con due classi non linearmente separabili
X, y = datasets.make_circles(n_samples=100, factor=0.5, noise=0.1)

# Normalizza i dati
scaler = StandardScaler()
X = scaler.fit_transform(X)

# Crea e addestra il modello SVM con un kernel RBF
clf = SVC(kernel='rbf', gamma=0.5, C=1)
clf.fit(X, y)

# Visualizza i dati e la separazione
plt.scatter(X[:, 0], X[:, 1], c=y, s=30, cmap=plt.cm.Paired)

# Crea una griglia per visualizzare il confine di separazione
ax = plt.gca()
xlim = ax.get_xlim()
ylim = ax.get_ylim()
xx = np.linspace(xlim[0], xlim[1], 50)
yy = np.linspace(ylim[0], ylim[1], 50)
YY, XX = np.meshgrid(yy, xx)
xy = np.vstack([XX.ravel(), YY.ravel()]).T
Z = clf.decision_function(xy).reshape(XX.shape)

# Traccia il confine di separazione
ax.contour(XX, YY, Z, colors='k', levels=[-1, 0, 1], alpha=0.5,
           linestyles=['--', '-', '--'])

plt.show()
```
In questo caso, il kernel RBF permette al modello di trovare un confine di separazione curvo, ideale per dati che non possono essere separati con una linea retta.
###### Classificazione SVM con Kernel polinomiale
Questo esempio utilizza un kernel polinomiale per separare i dati con una curva di grado superiore.
```python
# Importa le librerie necessarie
from sklearn import datasets
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC

# Crea un dataset con due classi non linearmente separabili
X, y = datasets.make_moons(n_samples=100, noise=0.1)

# Normalizza i dati
scaler = StandardScaler()
X = scaler.fit_transform(X)

# Crea e addestra il modello SVM con un kernel polinomiale
clf = SVC(kernel='poly', degree=3, C=1)
clf.fit(X, y)

# Visualizza i dati e la separazione
plt.scatter(X[:, 0], X[:, 1], c=y, s=30, cmap=plt.cm.Paired)

# Crea una griglia per visualizzare il confine di separazione
ax = plt.gca()
xlim = ax.get_xlim()
ylim = ax.get_ylim()
xx = np.linspace(xlim[0], xlim[1], 50)
yy = np.linspace(ylim[0], ylim[1], 50)
YY, XX = np.meshgrid(yy, xx)
xy = np.vstack([XX.ravel(), YY.ravel()]).T
Z = clf.decision_function(xy).reshape(XX.shape)

# Traccia il confine di separazione
ax.contour(XX, YY, Z, colors='k', levels=[-1, 0, 1], alpha=0.5,
           linestyles=['--', '-', '--'])

plt.show()
```
Il kernel polinomiale permette di gestire separazioni più complesse, utilizzando curve polinomiali per adattarsi meglio ai dati.