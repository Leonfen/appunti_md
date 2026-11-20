# Spazi lineari e classificazione in machine learning
## Definizione dello spazio e della separazione lineare
Un piano può essere considerato uno spazio bidimensionale, ovvero uno spazio di dimensione 2D, in cui ogni punto soddisfa un’equazione specifica. Se pensiamo a una retta all'interno di questo spazio, possiamo dire che i punti che appartengono alla retta soddisfano un'equazione particolare, definita come: $$w \cdot x + b = 0$$Questa equazione descrive l'insieme dei punti che giacciono su una retta in uno spazio bidimensionale. 
## Concetto di semispazio
![[Pasted image 20250308132313.png]]
Una proprietà fondamentale della classificazione è che una retta separa lo spazio in due regioni distinte, dette **semispazi**. Il termine _semispazio_ viene utilizzato per indicare che lo spazio è diviso in due parti, una superiore e una inferiore rispetto alla retta.
I semispazi sono determinati dalla disuguaglianza relativa all’equazione della retta: $$w \cdot x + b > 0$$$$w \cdot x  + b < 0$$Dove:
- Il primo rappresenta il **semispazio positivo** (i punti che si trovano sopra la retta).
- Il secondo rappresenta il **semispazio negativo** (i punti che si trovano sotto la retta).
Questa proprietà è fondamentale per la classificazione in Machine Learning.
## Definizione della funzione di decisione
Nel contesto della classificazione binaria, utilizziamo un'etichetta per ciascun punto appartenente al nostro spazio. Definiamo le classi possibili come: $$y \in \{+1, -1\}$$Per distinguere tra queste due classi, utilizziamo una funzione di decisione basata sul prodotto scalare: $$f(x) = \text{sign} (w \cdot x + b)$$Dove la funzione **sign** restituisce:
- +1 se il valore dentro la funzione è positivo
- -1 se il valore dentro la funzione è negativo.
Questa funzione non considera il valore assoluto del prodotto scalare, ma soltanto il **segno**, determinando se un punto si trova in un semispazio o nell'altro.
### Costruzione della classe di ipotesi
A questo punto, possiamo formalizzare la classe di ipotesi utilizzata nel nostro modello di classificazione. Ogni ipotesi è determinata da:
- Un vettore dei pesi $w$
- Un valore di soglia $b$
L'insieme delle ipotesi $H$ è definito come: $$H = \{(w, b) \space|\space w \in \mathbb R^d, b \in \mathbb R\}$$Ogni ipotesi determina una retta nel piano, e ogni funzione di classificazione corrisponde a una separazione dei punti nello spazio.
### Forma compatta della funzione di decisione
Per semplificare la notazione, possiamo estendere i vettori $w$ e $x$ aggiungendo un termine costante. Definiamo i vettori estesi come: $$w' = (w_1, w_2, \dots, w_d, b)$$$$x' = (x_1, x_2, \dots, x_d, 1)$$Ora, possiamo riscrivere il prodotto scalare in forma compatta come: $$w' \cdot x' = \sum_{i = 1}^d w_ix_i + b$$Questa notazione semplifica l'espressione della funzione di decisione: $$f(x) = \text{sign}(w' \cdot x')$$Dove il termine aggiuntivo nella moltiplicazione tiene conto del bias sena bisogno di un parametro separato.
# Concetti fondamentali della classificazione lineare
## Rappresentazione della funzione di decisione
Nella funzione di decisione utilizzata per la classificazione, compare sempre una sommatoria. Questa sommatoria include sia il prodotto scalare tra il vettore dei pesi $w$ e il vettore delle caratteristiche $x$, sia il termine di bias $b$, che viene moltiplicato per 1. $$w \cdot x + b  = \sum_{i = 1}^d w_ix_i + b$$Il termine $b$ compare esplicitamente nell'ultima componente della sommatoria e viene trattato separatamente rispetto agli altri termini. Questo modo di scrivere l’equazione è matematicamente equivalente alla forma più compatta che abbiamo introdotto precedentemente, in cui il bias viene incluso direttamente nel vettore dei pesi.
L'uso di una notazione rispetto all’altra dipende dal contesto, ma è importante ricordare che entrambe le forme esprimono lo stesso concetto matematico.
### Significato della separazione lineare
L’obiettivo della classificazione è determinare se un punto si trova sopra, sotto o esattamente sulla retta decisionale. Questo avviene valutando il segno della funzione: $$f(x) = \text{sign}(w \cdot x + b)$$Se il valore è positivo, il punto appartiene a una classe; se è negativo, appartiene all'altra. Questo principio è alla base di numerosi algoritmi di classificazione.
#### Teoria dell'apprendimento e generalizzazione
Il concetto di classificazione lineare si inserisce nel quadro teorico dell’apprendimento automatico. In particolare, si ricollega al **Teorema di PAC Learning**, che fornisce garanzie sulla capacità di un modello di generalizzare dai dati di addestramento a nuovi dati. Esistono varianti del teorema che si applicano sia a classi di ipotesi finite che infinite.
Nel caso specifico della separazione lineare, possiamo sfruttare queste garanzie teoriche per giustificare l’uso di determinati algoritmi di apprendimento.
#### Efficienza e interpretabilità degli algoritmi
Gli algoritmi di classificazione lineare, come il _percettrone_ o le _Support Vector Machines (SVM)_, sono noti per la loro efficienza computazionale. Essi forniscono risposte rapide e sono spesso facili da interpretare.
Questa interpretabilità deriva dal fatto che le decisioni prese dal modello possono essere visualizzate direttamente nello spazio delle caratteristiche. Possiamo osservare la posizione di un punto rispetto all’iperpiano separatore e determinare con chiarezza il motivo della classificazione.
Inoltre, studieremo in seguito il ruolo delle caratteristiche del dataset e come queste influenzino il risultato finale della classificazione. Questo è essenziale per comprendere la qualità e l’affidabilità di un modello.
#### Costruzione dell'iperpiano separatore
Uno degli obiettivi principali della classificazione lineare è trovare un **iperpiano separatore**, ovvero un’iper-superficie che divida perfettamente le due classi nel caso in cui siano **linearmente separabili**.
##### Definizione di linearmente separabile
Un dataset è **linearmente separabile** se esiste un iperpiano che separa completamente i punti appartenenti alle due classi senza errori di classificazione.
Se prendiamo un insieme di punti con etichette associate, la linearità della separazione significa che possiamo trovare una funzione lineare che divide perfettamente le due classi.
Ad esempio, se avessimo un punto etichettato come positivo in una regione dove sono presenti solo punti negativi, il dataset non sarebbe linearmente separabile. In questo caso, nessun iperpiano potrebbe separare perfettamente le due classi.
Se invece il dataset è **effettivamente separabile**, allora il nostro obiettivo è determinare l’iperpiano che minimizza gli errori di classificazione, o idealmente, che separa perfettamente le due classi.
### Approccio algoritmico alla separazione lineare
Il primo passo nella costruzione di un algoritmo di classificazione lineare consiste nell’assumere che i dati siano effettivamente separabili. In questo scenario, il nostro obiettivo è trovare il **miglior iperpiano separatore**, ovvero quello che divide perfettamente i punti del dataset con il margine massimo possibile.
In pratica, tuttavia, i dataset reali spesso **non** sono perfettamente separabili. Pertanto, dovremo considerare tecniche più avanzate, come l’introduzione di margini morbidi (_soft margins_), per gestire la presenza di dati rumorosi o non separabili in modo netto.
#### Ipotesi di separabilità lineare
![[Pasted image 20250308161107.png]]
Nelle prime fasi dell’analisi, assumiamo che il nostro dataset sia **linearmente separabile**. Questo significa che esiste un **iperpiano separatore** che suddivide perfettamente le due classi senza errori di classificazione.
Se rappresentiamo il dataset con i punti $x_i$ e le loro etichette corrispondenti $y_i$, la separabilità può essere formalizzata matematicamente. Esistono un vettore $w$ e un valore di bias $b$ tali che: $$y_i \cdot (w \cdot x_i + b) > 0, \quad \forall i$$Questa equazione esprime il fatto che i punti appartenenti a classi diverse si trovano in semispazi distinti, definiti rispetto all'iperpiano separatore.
#### Interpretazione della funzione di decisione
Per ogni punto nel dataset, il valore della funzione di decisione: $$f(x_i) = \text{sign}(w \cdot x_i + b)$$dovrebbe restituire sempre il valore corretto dell'etichetta $y_i$. Nel caso di un dataset **non separabile**, esisterà almeno un punto per cui questa equazione non è soddisfatta, generando errori nella classificazione.
#### Esistenza di più iperpiani separatori
Se un dataset è linearmente separabile, possiamo sempre trovare **almeno un iperpiano separatore**. Tuttavia, non è detto che l'iperpiano sia unico. Infatti, è possibile spostarlo leggermente mantenendo comunque la separabilità dei punti.
##### Esiste un iperpiano ottimale?
La domanda interessante è: **tra tutti gli iperpiani separatori, ce n’è uno migliore degli altri?**
L’idea è che alcuni iperpiani possano avere margini più ampi rispetto ad altri, ovvero possono separare le classi con maggiore sicurezza. Questo concetto ci porterà in seguito all’introduzione del _margine massimo_, utilizzato nelle **Support Vector Machines (SVM)** per trovare la soluzione ottimale.
### Manipolazione algebrica della condizione di separabilità
Possiamo riscrivere la condizione di separabilità in una forma equivalente: $$y_i \cdot (w \cdot x_i + b)> 0$$Poiché $y_i$ può essere +1 o -1, il prodotto mantiene sempre il segno corretto: 
- Se $y_i = 1$, il termine $w \cdot x_i + b$ deve essere positivo
- Se $y_i = -1$, il termine $w \cdot x_i + b$ deve essere negativo.
Questa scrittura garantisce che il prodotto sia sempre positivo e quindi che i punti siano correttamente classificati.
### Passaggio alla forma normalizzata
Per semplificare ulteriormente la notazione e facilitare l’ottimizzazione, possiamo imporre una condizione più forte: $$y_i \cdot (w \cdot x_i + b) \geq 1, \quad \forall i$$Questa forma impone un margine minimo di separazione, introducendo un vincolo che ci sarà utile per il calcolo del margine massimo nel caso delle **SVM**.
#### Distanza dall'iperpiano
Il valore della funzione di decisione, oltre a determinare la classificazione di un punto, fornisce anche un’indicazione della sua distanza rispetto all’iperpiano. In particolare, questa distanza è proporzionale a: $$\frac{|w \cdot x_i + b|}{||w||}$$Questo concetto sarà fondamentale quando analizzeremo gli algoritmi che cercano non solo un iperpiano separatore, ma **quello che massimizza la distanza tra le classi**, garantendo una maggiore robustezza nella classificazione.
#### Distanza e segno della funzione di decisione
La funzione di decisione in una classificazione lineare non solo determina la classe di appartenenza di un punto, ma fornisce anche una misura della sua **distanza** dall'iperpiano separatore.
Il valore della funzione: $$f(x) = w \cdot x + b$$non solo indica da quale lato dell'iperpiano si trova il punto, ma fornisce anche un'indicazione quantitativa sulla distanza dal margine.
- Se il valore è **positivo**, il punto si trova da un lato della retta.
- Se è **negativo**, si trova dall’altro lato.
- Più il valore è grande in valore assoluto, maggiore è la distanza del punto dall'iperpiano.
Questo significa che, se tutti i punti hanno un valore diverso da zero, nessun punto giace esattamente sulla retta, ma ciascuno ha una distanza ben definita. Il punto con il valore più vicino a zero sarà il più vicino alla retta.
Per normalizzare questa misura e ottenere la vera **distanza euclidea** dall'iperpiano, possiamo dividerla per la norma di $w$: $$\frac{|w \cdot x + b|}{||w||}$$Questa espressione rappresenta la distanza perpendicolare tra il punto e l'iperpiano separatore.
#### Formulazione del problema come ottimizzazione lineare
![[Pasted image 20250308162710.png]]
Il passo successivo consiste nel **trovare l'iperpiano che massimizza il margine** tra le due classi. Questo porta naturalmente a un problema di **ottimizzazione lineare**, ovvero un problema in cui la funzione da minimizzare (o massimizzare) è una funzione lineare soggetta a vincoli lineari.
In generale, un problema di **ottimizzazione lineare** ha la forma: $$\min_{w, b} \quad C \cdot w$$sogetto a vincoli lineari. Questi vincoli garantiscono che i dati siano separati correttamente dall'iperpiano.
#### Metodi di ottimizzazione lineare
Per risolvere un problema di questo tipo, si possono applicare diversi algoritmi. Uno di quelli più generali è il **metodo del gradiente discendente**, che cerca di minimizzare una funzione di più variabili iterando lungo la direzione del gradiente.
Tuttavia, nel caso specifico dell’ottimizzazione lineare, esistono algoritmi più efficienti, come i metodi basati sulla **programmazione lineare**, che garantiscono la convergenza a una soluzione ottimale in un numero finito di passi.
#### Vincoli nell'ottimizzazione per la separazione lineare
Quando formuliamo il problema di classificazione come un problema di ottimizzazione, dobbiamo aggiungere dei **vincoli** per garantire che l'iperpiano separatore divida correttamente i dati.
Ogni punto del dataset deve soddisfare la condizione: $y_i \cdot (w \cdot x_i + b) \geq 1$
Questo significa che: 
- I punti della classe +1 devono essere a una distanza **maggiore o uguale a 1** dall'iperpiano
- I punti della classe -1 devono essere a una distanza **minore o uguale a -1** dell'iperpiano.
Questi vincoli impongono che l’iperpiano che troviamo sia un **separatore con margine massimo**, garantendo una separazione più robusta tra le classi.
#### Interpretazione dei vincoli
Ogni vincolo nel problema di ottimizzazione lineare è direttamente collegato alla funzione che vogliamo minimizzare. La funzione da ottimizzare può apparire inconsueta, ma il suo obiettivo è trovare un vettore dei pesi $w$ che soddisfi tutti i vincoli imposti dal problema.
I vincoli rappresentano il fatto che il vettore $w$ deve effettivamente separare correttamente tutti i punti del dataset. Risolvere il problema di ottimizzazione significa, quindi, determinare un **iperpiano separatore** che soddisfi tali condizioni
Anche se la formulazione dell’ottimizzazione lineare può sembrare complessa, l'idea principale è chiara: **trovare un vettore separatore che rispetti tutti i vincoli imposti dai dati**.
### Algoritmo per la risoluzione del problema
L’ottimizzazione lineare si basa sul principio di minimizzazione di una funzione lineare all’interno di una regione delimitata dai vincoli. Questi vincoli, geometricamente, sono **equazioni lineari** che definiscono una regione nello spazio delle soluzioni.
#### Regione ammissibile
La **regione ammissibile** è l’insieme di punti dello spazio che soddisfano tutti i vincoli. Questa regione può avere diverse caratteristiche:
- **Regione ammissibile illimitata**: quando non esiste un vincolo che ne limita l’estensione in tutte le direzioni.
- **Regione ammissibile limitata**: quando i vincoli delimitano completamente l’area di ricerca.
- **Regione ammissibile vuota**: quando i vincoli sono incompatibili tra loro e non esiste alcun punto che soddisfa tutti i vincoli contemporaneamente.
#### Caso della regione ammissibile vuota
Una regione ammissibile vuota si verifica quando i vincoli sono **contraddittori** e non permettono di individuare alcuna soluzione. Ad esempio, se un vincolo impone che un punto si trovi **sopra** una retta, mentre un altro impone che si trovi **sotto**, la regione ammissibile risulta inesistente.
Nel contesto della classificazione lineare, questo si verifica quando il dataset **non è linearmente separabile**. Se i dati non possono essere separati da un iperpiano, il problema di ottimizzazione non ha soluzione e la regione ammissibile risulta vuota.
# Percettrone: algoritmo di apprendimento per la separazione lineare
![[Pasted image 20250308163712.png]]
## Problema della non-separabilità lineare
Se il dataset **non è linearmente separabile**, l’algoritmo visto in precedenza non è più applicabile. In questi casi, non esiste un iperpiano che possa separare perfettamente i punti delle due classi e quindi il nostro modello fallisce.
Per affrontare questa problematica, è necessario considerare nuovi algoritmi. Il primo che analizzeremo è il **percettrone**, un modello ispirato ai neuroni artificiali.
## Struttura del percettrone
Il percettrone può essere visto come un modello di neurone artificiale. Questo modello:
- Riceve in input una serie di segnali, corrispondenti agli attributi del dataset.
- Ogni input è moltiplicato per un peso corrispondente, rappresentato dagli elementi del vettore dei pesi $w$.
- A questi contributi viene aggiunto un termine di **bias**.
- Il valore risultante è passato attraverso una **funzione di attivazione**, che determina l’output finale.
Matematicamente, il modello del percettrone è descritto dalla funzione: $$f(x) = \text{sign} (w \cdot x + b)$$Dove il **prodotto scalare** tra $w$ e $x$ determina il valore dell'output.
### Regola di apprendimento del percettrone
![[Pasted image 20250308163915.png]]
L’algoritmo del percettrone segue un approccio iterativo per aggiornare i pesi, partendo da un’assegnazione casuale e correggendoli fino a che tutti i punti del **training set** siano classificati correttamente.
L’aggiornamento dei pesi avviene secondo la regola: $$w^{(t + 1)} = w^{(t)} + \eta \cdot y_i \cdot x_i$$Dove:
- $\eta$ è il **tasso di apprendimento** (solitamente un valore piccolo, es 0.1)
- $y_i$ è l'etichetta corretta del punto $x_i$
- $x_i$ è il vettore delle caratteristiche del punto mal classificato.
Se il punto $x_i$ è classificato erroneamente, il peso viene aggiornato **avvicinando** l’iperpiano verso la classificazione corretta. Questo processo continua fino a che **tutti i punti del training set sono correttamente classificati**.
### Dimostrazione della regola di aggiornamento
L’aggiornamento dei pesi si basa su una proprietà fondamentale del **prodotto scalare**: $$(a + b) \cdot c = a \cdot c + b\cdot c$$Questa proprietà ci permette di analizzare come cambia la funzione di decisione dopo ogni aggiornamento. Se confrontiamo l’errore prima e dopo un’iterazione, possiamo vedere se il modello sta migliorando nel classificare i punti. 
L’obiettivo dell’aggiornamento è migliorare progressivamente la separazione tra le due classi, modificando i pesi in modo da ridurre gli errori.
#### Limitazioni del percettrone
L’algoritmo del percettrone è efficace solo **se il dataset è linearmente separabile**. Se il dataset non è separabile, il processo di aggiornamento continuerà indefinitamente senza mai convergere.
Per gestire questi casi, vengono introdotte tecniche più avanzate, come:
- **Margine massimo**: utilizzato nelle **Support Vector Machines (SVM)**.
- **Percettrone con margine**: una variante che permette una migliore generalizzazione.
- **Reti neurali multi-strato (MLP)**: che utilizzano funzioni di attivazione più complesse per gestire dati non separabili linearmente.
#### Problema della non-separabilità e limiti dell'algoritmo
Abbiamo visto che il percettrone è in grado di trovare un iperpiano separatore **solo se il dataset è linearmente separabile**. Tuttavia, nel caso in cui il training set **non sia separabile**, l’algoritmo non converge e non fornisce una soluzione.
In teoria, esiste un limite superiore sul numero di iterazioni necessarie per trovare una soluzione, ma questo bound è puramente teorico e può risultare molto grande. Nella pratica, quindi, è difficile prevedere **quando** o **se** l’algoritmo troverà una soluzione.
Per gestire questa situazione, si applica una strategia comune: **imporre un numero massimo di iterazioni**. Questo significa che l’algoritmo verrà interrotto anche se non ha trovato un iperpiano separatore, evitando così un’esecuzione infinita.
### Analisi della regola di aggiornamento del percettrone
#### Proprietà del prodotto scalare nell'aggiornamento dei pesi
Un aspetto fondamentale dell'aggiornamento del **percettrone** è il modo in cui il **prodotto scalare** si comporta sotto le trasformazioni. Se nel prodotto scalare compare una **somma**, possiamo sfruttare la proprietà distributiva: $$(a + b) \cdot c = a\cdot c + b \cdot c$$Questa proprietà permette di scomporre l’aggiornamento dei pesi e di analizzare separatamente il contributo di ciascun termine.
Un'altra proprietà importante è che, se un termine **costante** è presente in un prodotto scalare, può essere **portato fuori** dal prodotto stesso: $$(c \cdot a) \cdot b = c \cdot (a \cdot b)$$Queste regole sono cruciali per comprendere il comportamento della regola di aggiornamento del percettrone.
#### Comportamento della regola di aggiornamento
L’aggiornamento dei pesi nel percettrone segue la formula: $$w^{(t + 1)} = w^{(t)} + \eta \cdot y_i \cdot x_i$$Dove:
- $\eta$ è il tasso di apprendimento
- $y_i$ è l'etichetta del punto $x_i$
- $x_i$ è il punto mal classificato
Se un punto è classificato erroneamente, il vettore dei pesi viene aggiornato **nella direzione del punto stesso**, correggendo la decisione futura.
#### Analisi matematica dell'aggiornamento
Se analizziamo la variazione del prodotto scalare tra il nuovo vettore dei pesi e il punto $x_i$ otteniamo: $$w^{(t + 1)} \cdot x_i = w^{(t)} \cdot x_i + \eta \cdot y_i \cdot x_i \cdot x_i$$Poiché $y_i$ è sempre $\pm 1$, il valore $y_i^2$ è sempre 1. Inoltre, la quantità $x_i \cdot x_i$ è la **norma al quadrato** del vettore $x_i$: $$||x_i||^2$$Quindi, il valore del prodotto scalare dopo l’aggiornamento aumenta sempre di una quantità **positiva**: $$w^{(t + 1)} \cdot x_i = w^{(t)} \cdot x_i + \eta||x_i||^2$$Questo significa che, ad ogni iterazione, l’algoritmo **spinge il separatore nella direzione corretta**, riducendo progressivamente l'errore.
#### Garanzia di convergenza dell'algoritmo
Sebbene l’aggiornamento migliori progressivamente la classificazione, la domanda chiave è: **quando il processo si ferma?**
Se il dataset è **linearmente separabile**, esiste un **numero finito di aggiornamenti** necessari per trovare il separatore corretto. In particolare, si può dimostrare che il percettrone converge entro al massimo: $$T \leq \frac{L^2}{\gamma^2}$$Dove:
- $L$ è il massimo valore della norma nei punti nel dataset
- $\gamma$ è il margine di separazione più piccolo tra le classi
Questo risultato garantisce che il **percettrone converge sempre se il dataset è linearmente separabile**.
Se il dataset **non è separabile**, il percettrone non si ferma mai, continuando a oscillare indefinitamente. In questo caso, sono necessari metodi più avanzati, come il **percettrone con margine** o le **Support Vector Machines (SVM)**.
#### Garanzie dell'algoritmo e caso di non seaprabilità
L’algoritmo del **percettrone** garantisce la convergenza solo nel caso in cui il **dataset sia linearmente separabile**. Tuttavia, nella pratica, non sempre è possibile sapere a priori se un dataset soddisfa questa condizione.
Abbiamo visto che esiste un **limite teorico** sul numero massimo di iterazioni necessarie affinché l’algoritmo trovi un separatore, ma questo limite potrebbe essere estremamente grande e poco pratico. Inoltre, nell’applicazione reale, spesso **non conosciamo i parametri necessari per calcolare questo bound**.
#### Strategia pratica: limite sul numero di iterazioni
Per evitare che l’algoritmo continui a iterare all’infinito su dataset non separabili, si imposta un **numero massimo di iterazioni**. In questo modo, se il modello non converge entro questo limite, possiamo concludere che il dataset non è linearmente separabile e valutare strategie alternative.
 
---

#progetto_machine_learning[^1]
# Google colab e inizio di implementazione
Per facilitare l’implementazione e la sperimentazione degli algoritmi, possiamo utilizzare **Google Colab**, una piattaforma che permette di eseguire codice Python in cloud.
## Configurazione dell'ambiente
I primi passi nella configurazione dell’ambiente includono:
1. **Montare Google Drive**: per accedere ai file salvati.
2. **Impostare il percorso di lavoro**: consigliato creare una cartella con un nome standard, ad esempio `Esercitazioni_IML`, per mantenere tutto organizzato.
Le prime righe di codice servono proprio a questo:
```python
from google.colab import drive
drive.mount('/content/drive')

import os
os.chdir("/content/drive/MyDrive/Esercitazioni_IML")
```
In questo modo, ogni volta che eseguiremo gli esperimenti, lavoreremo sempre nella stessa directory.
### Caricamento e preparazione del dataset
Per testare l’algoritmo di classificazione, dobbiamo prima caricare un dataset. Un esempio classico è un dataset contenente informazioni su **altezza e peso** degli individui, con due classi distinte:
- **Adulti** (classe 1)
- **Bambini** (classe -1)
I punti vengono rappresentati in un grafico in cui:
- I punti **blu** corrispondono a una classe.
- I punti **arancioni** corrispondono all’altra classe.
Se il dataset originale **non è linearmente separabile**, i due algoritmi che abbiamo visto fino ad ora non funzioneranno. In questi casi, dovremo riflettere su **come gestire la non-separabilità** e quali alternative considerare.
### Esempio di dataset e problemi di separabilità
Il dataset utilizzato nell’esempio è costituito da due attributi:
- **Altezza**
- **Peso**
Le classi sono:
- **Individui appartenenti a una determinata categoria (blu)**
- **Individui appartenenti a un’altra categoria (arancione)**
Quando i dati vengono visualizzati su un grafico, possiamo verificare se esiste una separazione lineare tra le due classi.
#### Problema della non separabilità
Se i punti di classi diverse si sovrappongono, il dataset **non è separabile** e l’algoritmo del percettrone non convergerà mai. Per esempio, se alcuni punti arancioni si trovano all'interno della regione dei punti blu, **nessun iperpiano potrà separare perfettamente le due classi**.
#### Pulizia del dataset per la separabilità
Per testare il percettrone, possiamo **filtrare il dataset** in modo da renderlo separabile. Questo processo consiste nel rimuovere o modificare alcuni dati in modo che esista una chiara separazione tra le due classi.
Dopo questa pulizia, possiamo verificare che le due classi siano effettivamente separabili e quindi l’algoritmo possa convergere.
### Esecuzione dell'algoritmo di classificazione
Una volta ottenuto un dataset separabile, possiamo lanciare l'algoritmo del **percettrone** per trovare il separatore ottimale.
```python
# Definizione del Percettrone
class Percettrone:
    def __init__(self, learning_rate=0.1, max_iter=1000):
        self.learning_rate = learning_rate
        self.max_iter = max_iter

    def fit(self, X, y):
        self.w = np.zeros(X.shape[1] + 1)  # Aggiungiamo il bias
        for _ in range(self.max_iter):
            errore = False
            for i in range(len(X)):
                xi = np.insert(X[i], 0, 1)  # Aggiungiamo il bias
                if y[i] * np.dot(self.w, xi) <= 0:
                    self.w += self.learning_rate * y[i] * xi
                    errore = True
            if not errore:
                break

    def predict(self, X):
        X = np.insert(X, 0, 1, axis=1)
        return np.sign(np.dot(X, self.w))
```
Dopo aver addestrato il modello, possiamo testarlo su nuovi dati per verificarne l'accuratezza.
```python
# Addestramento del Percettrone
perc = Percettrone(learning_rate=0.01, max_iter=1000)
perc.fit(X_train, y_train)

# Predizione su nuovi dati
y_pred = perc.predict(X_test)
```
### Quale separatore è ottimale
#### Scelta del miglior iperpiano separatore
Abbiamo visto che, dato un dataset linearmente separabile, possono esistere **diversi iperpiani** in grado di suddividere correttamente le due classi. Tuttavia, la domanda naturale che sorge è: **qual è il separatore migliore?**
Un criterio intuitivo per scegliere il miglior separatore è quello di **massimizzare la distanza tra i punti più vicini delle due classi e l’iperpiano**. Questa idea porta alla formulazione del concetto di **margine massimo**, che sarà fondamentale nell'analisi delle **Support Vector Machines (SVM)**.
#### Limiti del percettrone e introduzione alla regressione logistica
Finora abbiamo trattato algoritmi che funzionano solo **se il dataset è linearmente separabile**. Tuttavia, se questa condizione non è soddisfatta, il percettrone non converge.
Per affrontare questo problema, il prossimo passo sarà introdurre **la regressione logistica**, un modello che consente di gestire anche dataset **non perfettamente separabili**.
Tuttavia, anche nei casi in cui i dati siano linearmente separabili, la regressione logistica potrebbe non fornire sempre **il miglior separatore possibile**. Per ottenere una soluzione ottimale in termini di margine massimo, dovremo ricorrere a un'altra tecnica più avanzata: **le Support Vector Machines (SVM)**.
#### Effetto del dataset non separabile su diversi algoritmi
Se proviamo ad applicare i nostri algoritmi su un **dataset non separabile**, otteniamo risultati molto diversi a seconda dell'approccio utilizzato.
1. **Ottimizzazione Lineare (Programmazione Lineare)**
    - L’algoritmo si bloccherà restituendo un errore del tipo **"regione ammissibile nulla"**.
    - Questo avviene perché il problema di ottimizzazione cerca di trovare un iperpiano che separi completamente i dati, ma una tale soluzione non esiste.
2. **Percettrone**
    - L'algoritmo entra in **un ciclo infinito**, continuando a modificare i pesi senza mai raggiungere una soluzione stabile.
    - Questo accade perché il percettrone aggiorna i pesi ogni volta che un punto è mal classificato, e in un dataset non separabile ci saranno sempre punti mal classificati.
#### Implicazioni pratiche
Un problema del ciclo infinito del percettrone è che **non possiamo sapere a priori se il dataset è separabile o meno**. Per questo motivo, è necessario inserire un **limite massimo di iterazioni** per evitare che l’algoritmo rimanga bloccato.

[^1]: NB. Userò questo tag per riferirsi a tutte le lezioni o spiegazioni in merito al progetto di machine learning

