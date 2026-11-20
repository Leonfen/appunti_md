# Autoencoder
Un **Autoencoder** è una rete neurale che ha la funzione di comprimere e successivamente ricostruire i dati in input. Lo utilizzeremo per affrontare un task specifico: l'**anomaly detection** (rilevamento delle anomalie).
## Ricollegamento al tema delle anomalie
Avevamo già accennato all’argomento delle anomalie quando abbiamo parlato di **Support Vector Machines (SVM)**.
Finora abbiamo visto modelli di rete che si concentrano su:
- **Classificazione**
- **Regressione**
- **Segmentazione**
Ma non ci siamo ancora soffermati sul rilevamento di anomalie, che sarà il nostro focus in questa sezione.
## Cosa è un'anomalia
![[Pasted image 20250330113807.png]]
Un'anomalia è un’osservazione all’interno di un dataset che si discosta in modo significativo dalla maggior parte dei dati. Può essere così distante da poter essere considerata generata da un processo differente.
### Due caratteristiche chiave delle anomalie
1. **Rarità**: le anomalie sono eventi rari nel dataset.
2. **Differenziazione**: hanno caratteristiche che le distinguono nettamente dal comportamento normale dei dati.
### Tipologie di anomalie
Esistono diverse categorie di anomalie:
1. **Anomalie puntuali (point anomalies)**  
    Valori che si trovano lontani dalla distribuzione generale dei dati (outlier classici)[^1].
2. **Anomalie a gruppo (collective anomalies)**  
    Un gruppo di dati che nel complesso rappresenta un comportamento anomalo, ma che singolarmente potrebbe apparire normale. Esempio: una classe rara all’interno di un dataset[^2].
3. **Anomalie contestuali (contextual anomalies)**  
    Dipendono dal contesto o dalla sequenza dei dati, tipiche ad esempio delle **serie temporali**.

> Esempio:  
> Una temperatura di **30°C** a gennaio rappresenta un’anomalia, mentre la stessa temperatura a giugno no.
### Tassonomia delle anomalie
Abbiamo quindi una sorta di "tassonomia" delle anomalie che ci permette di distinguerle in base al tipo di deviazione rispetto alla normalità.
### Scenari di anomaly detection
![[Pasted image 20250330121553.png]]
Esistono diversi scenari in cui possiamo applicare tecniche di rilevamento delle anomalie. Il caso più naturale è quello **supervisionato**, dove conosciamo sia i dati normali che le anomalie e possiamo addestrare il modello direttamente su entrambi.
Tuttavia, ci sono anche scenari **intermedi**, con minore supervisione. Un esempio è quello visto l’altra volta con le **One-Class SVM**, dove:
- Il **training set** contiene solo dati normali.
- Le anomalie non sono conosciute durante l'addestramento, ma saranno presenti nel **test set**.
Questi sono detti **scenari semi-supervisionati**, in cui l’assenza di anomalie nel training costringe il modello a imparare esclusivamente la distribuzione dei dati normali, rilevando successivamente le deviazioni anomale.
## Autoencoder e loro funzionamento
![[Pasted image 20250330122047.png]]
Adesso passiamo alla descrizione di una nuova architettura di rete neurale: l’**Autoencoder**. 
A differenza delle reti che abbiamo visto finora, la particolarità dell’Autoencoder non risiede nella tipologia dei singoli neuroni o layer (come nelle CNN), bensì nella sua struttura complessiva.
### Architettura dell'autoencoder
- La rete è divisa in due componenti principali:
    1. **Encoder**: riduce la dimensione dell’input, mappandolo in uno spazio latente più compatto.
    2. **Decoder**: ricostruisce l’input originario a partire dallo spazio latente.

> **Schema riassuntivo:**

Input (dimensione originale)
      ↓
Encoder (compressione)
      ↓
Latent Space (rappresentazione compatta)
      ↓
Decoder (ricostruzione)
      ↓
Output (dimensione originale)
## Applicazione dell'autoencoder
Questo tipo di architettura può essere implementato sia con layer densi sia con layer convoluzionali, specialmente quando lavoriamo con immagini.
In particolare:
- Al posto del **MaxPooling** usato nelle CNN, il decoder utilizza un’operazione di **upsampling**, che aumenta la dimensione delle feature maps fino a riportarle alle dimensioni originali.
- L’obiettivo è che l’output della rete sia il più simile possibile all’input.
### Funzione obiettivo: mean squared error
Per ottenere questa ricostruzione, definiamo una funzione di perdita basata sulla differenza tra l’input originale e l’output ricostruito. In particolare, utilizziamo la **Mean Squared Error (MSE)**: $$\mathcal L = \frac{1}{n} \sum_{i = 1}^n (x_{i} - \hat{x}_{i})^2$$Dove:
- $x_{i}$ è il valore del pixel nell'immagine originale
- $\hat{x}_{i}$ è il valore corrispondente nell'immagine ricostruita.
L'obiettivo è minimizzare questa differenza per fare in modo che l’output sia quanto più vicino possibile all’input.
#### Task di regressione atipico
Formalmente, stiamo eseguendo un **task di regressione** atipico:
- La variabile target non è un valore nuovo da prevedere, ma **lo stesso input**.
- In sostanza, l’Autoencoder impara a "copiare" l’input passando però da uno spazio latente compresso.
Questa caratteristica lo rende particolarmente utile per il rilevamento di anomalie:
- I dati **normali** saranno ricostruiti con un errore molto basso.
- I dati **anomali** invece produrranno ricostruzioni peggiori, generando un **errore quadratico** maggiore e quindi individuabili.
La particolarità è che stiamo usando la **MSE** non su un singolo valore (come nella regressione classica) ma su vettori/matrici (ad esempio immagini), il che rende il problema interessante e adatto a compiti di compressione, generazione e anomaly detection.
- Scenario applicato: **semi-supervisionato** con solo dati normali nel training.
- Struttura dell'Autoencoder: **Encoder → Latent Space → Decoder**.
- Loss Function: **Mean Squared Error** tra input e output ricostruito.
- Scopo finale: sfruttare la rete per ricostruire i dati normali e individuare eventuali anomalie tramite il valore della loss.
#### Autoencoder come strumento di compressione
Un’applicazione naturale degli Autoencoder è la **compressione dei dati**:
- Se prendiamo solo la rappresentazione nello spazio latente (ossia l’output dell’encoder), otteniamo una versione "compressa" dei dati originari.
- Questo processo è molto simile al funzionamento della **PCA** (Principal Component Analysis), che è infatti un caso particolare di Autoencoder lineare.
#### Perchè si usa l'MSE
Si utilizza l’**MSE** perché misura direttamente la distanza euclidea tra input e output. Tuttavia, esistono altre funzioni di perdita alternative, ad esempio:
- **L1 Loss** (errore assoluto medio)
- **Huber Loss**, ecc.
L’MSE rimane la più diffusa negli Autoencoder perché:
- Penalizza maggiormente gli errori più grandi.[^3]
- È adatta quando ci interessa mantenere la coerenza punto per punto tra input e output.
### Anomaly detection con autoencoder
![[Pasted image 20250330122952.png]]
L'**errore di ricostruzione** può essere utilizzato come **anomaly score**.
- Addestriamo l’Autoencoder solo su dati normali (One-Class setting).
- La rete impara a ricostruire bene i dati regolari.
- Quando incontra un’anomalia durante il test, non riesce a ricostruirla con la stessa precisione, producendo un **errore più elevato**.
Più è alto l’errore di ricostruzione su un dato punto, più è probabile che quel dato sia un’anomalia.
#### Supervisionato vs non supervisionato
##### One-class setting (semi-supervisionato)
- Il training set contiene solo dati normali.
- L’Autoencoder si specializza nella ricostruzione dei dati normali.
- Durante il test, anomalie presenti nel test set avranno un **anomaly score** più elevato.
##### Non supervisionato
![[Pasted image 20250330123041.png]]
- Si addestra l’Autoencoder su tutto il dataset, senza distinguere tra dati normali e anomalie.
- Ci si affida all’ipotesi che le anomalie siano poche (classe rara) e che la rete impari meglio a ricostruire la classe dominante (dati normali).
##### Rischio
Nel caso non supervisionato, l’Autoencoder rischia di imparare anche a ricostruire alcune anomalie, soprattutto se la rete è troppo potente[^4] o il dataset contiene molte anomalie[^5].
#### Approccio semi-supervisionato
Esiste anche un approccio **semi-supervisionato** in cui:
- Si hanno **alcuni dati anomali etichettati** nel training set.
- La rete può sfruttare questa informazione per migliorare la sua capacità di discriminare tra dati normali e anomali, ottimizzando così anche la soglia sull’anomaly score.
##### Come gestiore correttamente i dati anomali in un processo di anomaly detection
Quando ci troviamo ad affrontare un problema di rilevamento anomalie utilizzando un Autoencoder, una delle prime domande da porsi riguarda la gestione dei dati anomali nel dataset. Supponiamo di avere un insieme di dati diviso tra:
- **Dati normali** (ovvero il comportamento regolare del sistema).
- **Dati anomali** (ovvero dati che deviano dalla normalità e che costituiscono gli outlier).
L'obiettivo è addestrare il nostro Autoencoder in modo che possa imparare a riconoscere ciò che è "normale" e, successivamente, identificare come "anomalo" ciò che non riesce a ricostruire bene.
##### Cosa fare dei dati anomali durante l'addestramento
![[Pasted image 20250330124647.png]]
La strategia più corretta, in questo caso, è **escludere i dati anomali dall’addestramento**. Questo approccio è fondamentale per evitare che l’Autoencoder impari, involontariamente, a ricostruire anche questi dati anomali.
E' importante perché:
- Se l’Autoencoder viene esposto agli outlier durante il training, apprenderà a ricostruirli quasi quanto i dati normali, rendendo inefficace la distinzione successiva tra normale e anomalo.
- Rimuovendo le anomalie dal training, invece, si "forza" la rete a specializzarsi solo nella ricostruzione dei dati normali.
I dati anomali possono poi essere usati nella fase di **test** per valutare quanto la rete fallisca nel ricostruirli.
##### Perchè non trattare le anomalie come una vera e propria classe
Un’idea che spesso viene naturale è quella di considerare le anomalie come una "classe" separata. Tuttavia, questo approccio presenta delle criticità:
- Le anomalie non formano una vera classe omogenea.
- Sono eterogenee per natura e possono rappresentare deviazioni molto diverse tra loro.
Immaginiamo di avere immagini mediche:
- I **dati normali** sono rappresentati da raggi X di polmoni sani, che hanno caratteristiche morfologiche simili.
- Le **anomalie** invece rappresentano pazienti malati con patologie diverse (tumori, infezioni, fibrosi, ecc.), ognuna con segni visivi differenti.
In questo contesto, sarebbe difficile per la rete trattare tutte le anomalie come un’unica classe coerente.
###### Criticità delle immagini anomale
![[Pasted image 20250330124827.png]]
Un’altra complicazione nasce dal fatto che le anomalie, soprattutto nelle immagini, **possono occupare solo piccole regioni**:
- Una macchia scura su un polmone potrebbe rappresentare un’anomalia localizzata.
- Il resto dell’immagine rimane molto simile a un'immagine normale.
Le conseguenze sono:
- L’Autoencoder tenderà a ricostruire correttamente la maggior parte dell’immagine (la parte "normale").
- L’errore complessivo di ricostruzione potrebbe risultare basso perché la piccola area anomala "pesa poco" nel calcolo globale.
Questo rischia di rendere difficile la discriminazione tra immagine normale e immagine anomala basandosi solo sull’errore globale.
###### Limite numerico e difficoltà di rilevamento
Matematicamente parlando, anche quando l’anomalia è visibile all’occhio umano, la differenza numerica tra l’immagine normale e quella anomala può risultare ridotta.
Ciò può causare:
- Bassa sensibilità nel rilevare l’anomalia.
- Possibili falsi negativi, ossia casi in cui un’immagine anomala viene interpretata come normale perché l’errore di ricostruzione complessivo non supera la soglia stabilita.
Questa riflessione ci porta a due punti chiave:
1. **Non sfruttare direttamente i dati anomali** in fase di training è la scelta più sicura per non contaminare l’apprendimento dell’Autoencoder.
2. È necessario considerare strategie più raffinate per migliorare la sensibilità della rete verso le anomalie localizzate, ad esempio:
    - Lavorando su **errori localizzati**.
    - O applicando tecniche avanzate come **reti con attenzione** o **patch-based anomaly detection**.


#progetto_machine_learning 
# Comandi base per le reti neurali
Tra questi troviamo il comando `model.predict()`. Questo comando permette di effettuare previsioni utilizzando la rete su un insieme di dati, ad esempio un set di test. Ricordate il primo esempio che abbiamo trattato ieri: abbiamo lavorato con una rete che classificava un dataset in 10 classi. La rete aveva un layer finale di 10 neuroni con funzione di attivazione **softmax**.
## Funzione softmax e verifica della proprietà
Vi ricordate la caratteristica principale della funzione **softmax**? Essa normalizza l’output della rete, trasformandolo in una distribuzione di probabilità: la somma delle probabilità per ogni classe risulta sempre pari a 1.
Per verificare questa proprietà, ho effettuato la somma degli output della rete sul set di test. In pratica, ogni elemento del test set ha prodotto un vettore di 10 valori (uno per ciascuna classe), e sommando i valori di ciascun vettore ho verificato che il risultato fosse sempre 1. $$\sum_{i = 1}^{10} \text{softmax}_{i}(z) = 1 \quad \forall z \in \text{output layer}$$Questa è la conferma che la **softmax** distribuisce le probabilità correttamente.
## Dettaglio del test set e output
La rete ha generato un vettore di output con **10.000 elementi**, uno per ogni immagine nel set di test. Ogni immagine ha prodotto un vettore di dimensione **10**, corrispondente alle probabilità di appartenenza alle 10 classi.
Stampando la somma sull’asse 1 (ossia sommando le probabilità di ciascun vettore), abbiamo riscontrato valori di 1 per ogni campione, confermando così la corretta applicazione della **softmax**.
## Ulteriori comandi utili
Un altro comando importante è `model.evaluate()`, che rispetto a `predict()` non restituisce solo le previsioni ma calcola la **loss** e l'**accuracy** su un set di dati etichettati. In questo caso, abbiamo passato al comando sia le immagini del set di test sia le loro etichette reali.
In sintesi:
- `model.predict(x_test)`: restituisce l'output della rete per ogni immagine.
- `model.evaluate(x_test, y_test)`: restituisce **loss** e **accuracy** per valutare le performance della rete.
Ieri ci siamo fermati al confronto tra una rete a singolo livello e una rete più profonda. La rete semplice che avevamo utilizzato nel primo esperimento aveva già ottenuto una **accuracy** del **97.3%** dopo sole 10 epoche su un dataset semplice.
Ora ci prepariamo a utilizzare un altro dataset, più complesso, dove le immagini delle cifre non sono centrate ma spostate (dataset delle cifre "vestite"). Anche qui l’obiettivo rimane quello di classificare le immagini in 10 categorie, ma in un contesto meno "pulito" rispetto al dataset precedente.
## Addestramento del modello con layer densi
Inizialmente, abbiamo addestrato un modello composto da un solo layer intermedio con funzione di attivazione **Sigmoid**. Successivamente, abbiamo discusso i diversi metodi per inizializzare i pesi della rete, tutti basati su distribuzioni differenti, ma comunque tutte simmetriche.
Già durante l'addestramento, dai grafici e dalle stampe dei valori, abbiamo potuto notare un po' di **overfitting**: l'accuracy sul training set risultava intorno all’87-88%, mentre sul test set si fermava all’85%. Ieri abbiamo anche osservato nel grafico che questa discrepanza tra training e test set si manteneva costante durante tutto l’addestramento.

> **Grafico osservato**: La curva di accuracy sul training set si mantiene superiore a quella del test set, indicando una tendenza all’overfitting.

### Aggiunta di Layer e miglioramento delle prestazioni
Abbiamo quindi eseguito un altro esperimento, aumentando il numero di layer nascosti. In questo caso, la rete ha la stessa struttura ripetuta più volte, con più layer intermedi identici a quello iniziale.
Il nuovo modello ha mostrato un miglioramento significativo: l’**accuracy** sul test set è risultata più alta rispetto al modello con un solo layer. Questo conferma quanto detto nelle lezioni precedenti, ossia che un maggior numero di livelli in una rete può migliorare la capacità di rappresentazione e quindi le prestazioni complessive.
> **Conclusione**: Aumentare i layer ha migliorato la capacità della rete di apprendere le caratteristiche del dataset.

### Transizione alle reti convoluzionali
Tuttavia, trattando immagini, come quelle presenti nel nostro dataset, ci siamo resi conto che le reti **dense** (fully connected) non sono la scelta più efficiente. Le reti più indicate per dati di tipo immagine sono le **reti convoluzionali (CNN)**.
Ora vedremo cosa succede se, utilizzando lo stesso dataset, costruiamo una rete convoluzionale.
### Implementazione della prima rete convoluzionale
Stiamo per creare la nostra prima **rete convoluzionale**. Utilizziamo sempre i pacchetti di base di Keras/TensorFlow, ma questa volta i layer saranno di tipo convoluzionale.
#### Struttura della rete
- **Input Layer**: specifica la dimensione del dato in ingresso, che in questo caso è un’immagine di **28x28** pixel.
- Nelle reti dense, come ricorderete, avevamo utilizzato un **layer di flattenizzazione** per convertire la matrice dell’immagine in un vettore.
- Nelle reti convoluzionali, invece, la struttura matriciale dell’immagine viene mantenuta, almeno nella parte iniziale della rete, per consentire l’applicazione dei **filtri convoluzionali**.
#### Configurazione del layer convoluzionale
Il primo layer convoluzionale è definito come segue:
```python
Conv2D(filters=32, kernel_size=(3,3), activation='relu', strides=(1,1), padding='valid')
```
##### Parametri chiave
- **32 filtri** convoluzionali applicati in parallelo.
- Ogni filtro ha una dimensione di **3x3**.
- Funzione di attivazione **ReLU**.
- **Stride** di default impostato a **(1,1)**, ossia uno spostamento di una posizione sia in orizzontale che in verticale.
##### Nota sullo stride
Ieri abbiamo considerato solo un valore singolo di **stride**, ma oggi vediamo che può essere definito anche come una coppia di valori: uno per lo spostamento orizzontale e uno per quello verticale.
### Gestione del padding
Per quanto riguarda il **padding**, ci sono due opzioni principali:
- **valid** (impostato di default): non applica padding extra; l’output del layer convoluzionale risulterà più piccolo rispetto all’input in base alla dimensione dei filtri e allo stride.
- **same** (o "zero padding"): aggiunge zeri attorno all'immagine in modo che l’output del layer abbia la stessa dimensione dell’input.
Quindi:
- **Padding = "valid"**: nessuna cornice extra, l'immagine si "rimpicciolisce".
- **Padding = "same"**: padding automatico con zeri per mantenere dimensione costante tra input e output.
### Manteniamo le dimensioni invariate col padding
L'obiettivo principale è fare in modo che l’output prodotto dal layer convoluzionale abbia la stessa dimensione dell’immagine di partenza. Questo si ottiene automaticamente grazie al padding.
#### Esempio pratico
Partiamo da un’immagine di **28x28** pixel, utilizziamo un kernel **3x3**, stride **1x1** (ossia uno spostamento di 1 sia in orizzontale che in verticale), e vogliamo mantenere invariate le dimensioni.
Quale sarà il padding necessario?
- **Risposta**: Servirà un padding di **1** sia orizzontale che verticale.
Se invece utilizzassimo un kernel **5x5** sempre con stride **1x1**, il padding corretto per mantenere la dimensione sarebbe **2**.
**Nota**: Se applicassimo un padding di **3**, l’output sarebbe più grande rispetto all’input, quindi bisogna trovare il giusto equilibrio tra kernel e padding.
### Layer di max pooling
Dopo il layer convoluzionale, aggiungiamo un **layer di max pooling** (analogamente possiamo usare anche un average pooling).
#### Parametri del max pooling
- La finestra di pooling ha dimensione **2x2**.
- Il max pooling riduce le dimensioni selezionando il valore massimo all’interno di ogni finestra **2x2** dell’immagine.
## Calcolo delle dimensioni dell'output
### Fase 1: primo layer convoluzionale
- Input: immagine di **28x28** pixel.
- Applichiamo **32 filtri** da **3x3**.
- Utilizziamo stride **1x1** e padding valido per mantenere la dimensione **28x28**.
- Output: **32 matrici** da **28x28** ciascuna.
### Fase 2 - primo layer di max pooling
- La finestra **2x2** dimezza la dimensione: ogni blocco **2x2** diventa un solo pixel.
- Output: **32 immagini** da **14x14** ciascuna.
## Ripetizione della struttura
Ripetiamo questa sequenza:
1. **Secondo layer convoluzionale**:
    - Applichiamo **64 filtri** da **3x3**.
    - Ogni filtro riceve in input tutte le **32 feature maps** ottenute dal layer precedente.
    - Ogni filtro avrà quindi dimensione **3x3x32**.
2. **Secondo layer di max pooling**:
    - Ancora una finestra **2x2** che dimezza ulteriormente la dimensione.
Output:
- **64 immagini** di dimensione **7x7** ciascuna.
### Concetto di "Filtro 3D"
Ogni filtro convoluzionale non è più solo **3x3**, ma ha una profondità pari al numero di feature maps in input: $$\text{Filtro} = 3 \times 3 \times 32$$Se avessimo avuto immagini a colori (3 canali), il filtro sarebbe stato **3x3x3**. Nel nostro caso, dopo il primo blocco, i canali in input sono **32**, quindi il filtro si espande a **3x3x32**.
### Flattening e parametri totali
Dopo l’ultimo layer convoluzionale e il secondo max pooling arriviamo a:
- **64 immagini** di dimensione **3x3**.
- Totale dopo flattening: **64 x 3 x 3 = 576 neuroni** pronti per essere passati a un layer fully connected.
Grazie al comando `model.summary()`, possiamo vedere tutte queste informazioni riepilogate.
### Analisi dei parametri addestrabili
Anche se abbiamo utilizzato:
- **32 filtri** nel primo layer convoluzionale.
- **64 filtri** nel secondo layer convoluzionale.
Il numero totale di parametri addestrabili si attesta attorno a **93.000**, un valore inferiore rispetto alla rete densa che avevamo costruito ieri, la quale superava i **100.000** parametri.

| Layer                        | Output Shape | Numero Filtri | Dimensione Output |
| ---------------------------- | ------------ | ------------- | ----------------- |
| Conv2D (1° blocco)           | (28, 28, 32) | 32            | 28x28             |
| MaxPooling2D (1° blocco)     | (14, 14, 32) | -             | 14x14             |
| Conv2D (2° blocco)           | (14, 14, 64) | 64            | 14x14             |
| MaxPooling2D (2° blocco)     | (7, 7, 64)   | -             | 7x7               |
| Conv2D (3° blocco opzionale) | (3, 3, 64)   | 64            | 3x3               |
| Flatten                      | (576,)       | -             | -                 |
Nonostante l’aggiunta di più filtri e layer convoluzionali, la rete CNN risulta più efficiente dal punto di vista del numero di parametri, oltre a garantire prestazioni migliori nell’analisi di immagini.
### Potere delle reti convoluzionali
Come abbiamo già accennato, le reti convoluzionali sono estremamente potenti quando si tratta di lavorare con immagini. Questo perché ci permettono di applicare numerosi filtri in parallelo, mantenendo un numero relativamente basso di parametri.
Il motivo principale è che i filtri convoluzionali si concentrano sulle **connessioni locali** tra i pixel. In un'immagine, ciò che conta davvero non è la relazione tra pixel distanti, ma quelle tra pixel vicini. Le informazioni locali, quindi, sono fondamentali.
#### Caricamento e riutilizzo dei pesi
In questa parte di codice, non ci concentriamo sull'addestramento da zero della rete. Ho caricato direttamente i pesi salvati da un addestramento precedente: se il percorso contiene i pesi già addestrati, il modello li utilizza senza effettuare una nuova fase di training.
Un po' come nelle ricette in TV, dove il piatto finale è già pronto nel forno!
#### Performance: densa vs convoluzionale
Anche con pochissime epoche, la rete convoluzionale ha già superato le performance della rete densa. Dopo appena **7 epoche**, l'accuracy della CNN è risultata nettamente superiore rispetto a quella della rete densa.
Questo esperimento conferma ulteriormente perché sia stata introdotta la struttura convoluzionale: permette alla rete di generalizzare meglio e di apprendere caratteristiche più rilevanti dai dati immagine.
#### Feature maps intermedie, cosa contengono
Durante la lezione è emersa una domanda interessante: cosa rappresentano le immagini intermedie (feature maps) che la rete produce dopo i vari layer?
Per rispondere, osserviamo come la nostra immagine iniziale **28x28** passi attraverso i diversi layer:
- Dopo il primo layer convoluzionale, otteniamo **feature maps** di dimensione **14x14**.
- Dopo ulteriori layer, la dimensione si riduce ulteriormente.
Ma cosa contengono esattamente queste feature maps? In pratica, ognuna di esse evidenzia **pattern locali** differenti presenti nell’immagine originale.
## Cosa è il Dropout
All'interno della rete troviamo anche un layer di **dropout**, che ha la funzione di "spegnere" casualmente alcuni neuroni del layer precedente durante l'addestramento, con una certa probabilità (in questo caso **0.5**).
Perché farlo?  
Il dropout riduce l’overfitting, migliorando la capacità della rete di generalizzare su dati non visti. In pratica, forza la rete a non dipendere troppo da specifici neuroni durante l’apprendimento.
### Visualizzazione delle feature maps
Abbiamo poi caricato un’immagine della cifra **4** dal dataset **MNIST**, e stampato via via le rappresentazioni intermedie generate dalla rete nei vari layer convoluzionali.
- Alcune feature maps si sono concentrate sui contorni della cifra.
- Altre hanno evidenziato aree scure o regioni caratteristiche dell'immagine.
- Alcuni filtri hanno colto dettagli geometrici tipici della cifra **4**.
Questa analisi ci permette di intuire quale sia la funzione dei diversi filtri:
- Un filtro che produce un’immagine evidenziando i bordi probabilmente si sta specializzando nel rilevare i **contorni** dell’oggetto.
- Altri filtri potrebbero rilevare texture, angoli o sezioni specifiche.
#### Feature maps e filtri: interpretazione dei risultati
Durante l’osservazione delle feature maps, abbiamo notato che alcuni filtri producono immagini nere. Cosa significa?
Un’immagine nera come output di un filtro indica che in quella particolare immagine, il filtro non ha rilevato alcuna caratteristica rilevante. In altre parole, il filtro potrebbe essere specializzato nell’individuare un certo pattern (es. contorni superiori), che però non è presente nella cifra specifica in esame.
Esempio: se il filtro è "addestrato" a individuare tratti superiori e l'immagine mostra una cifra localizzata solo nella parte inferiore, il filtro restituirà un’immagine nera.
##### Astrazione progressiva dei layer
Proseguendo nei layer della rete, notiamo che le rappresentazioni diventano sempre più astratte:
- Nei **primi layer** convoluzionali possiamo ancora distinguere strutture locali come **contorni** o **zone scure**.
- Nei **layer più profondi**, la rete produce feature maps via via più difficili da interpretare visivamente.
Questa progressiva astrazione è tipica delle reti convoluzionali: man mano che si scende nella rete, l'informazione viene compressa e trasformata in pattern sempre più complessi.
#### Collasso dimensionale: dalle feature maps al vettore
Alla fine della rete, dopo l’ultimo layer convoluzionale (es. **3x3x64**), la rete appiattisce tutte le informazioni in un **vettore** tramite l’operazione di flatten.
Sebbene le ultime rappresentazioni risultino quasi incomprensibili per noi, per la rete queste "immagini compresse" sono organizzazioni informative che consentono al classificatore finale di individuare la classe corretta con altissima accuratezza.
- La rete sintetizza l’informazione dell’immagine originaria in uno spazio più piccolo, ma sufficiente per completare il task di classificazione.
##### Efficienza informativa
Nonostante una certa "perdita" di informazione rispetto all'immagine originale, la rete riesce a preservare i dati essenziali in rappresentazioni compatte. Questa capacità consente alle CNN di risolvere compiti di classificazione in modo molto efficiente anche su immagini ridotte.
#### Approfondimento: dataset più complessi
Quando il dataset diventa più complesso (es. immagini a colori o con oggetti articolati), le reti convoluzionali profonde riescono ad apprendere:
- Nei **primi layer**: caratteristiche di basso livello come **colori**, **texture** e **contorni**.
- Nei **layer intermedi**: pattern più complessi, come **parti di oggetti** o **forme geometriche**.
- Nei **layer finali**: rappresentazioni altamente astratte, difficili da interpretare direttamente ma essenziali per la classificazione.
### Passaggio a un caso reale: dataset di cellule del sangue
Prima di concludere la lezione, abbiamo introdotto un dataset reale che contiene immagini di **8 tipi diversi di cellule del sangue**.
L’esperimento consiste nell’applicare quanto visto finora a questo nuovo dataset di immagini mediche. L'obiettivo è allenare una rete convoluzionale per distinguere tra le diverse tipologie di cellule.

> Nota tecnica:  
> L'esperimento verrà eseguito in locale, poiché su ambienti cloud come Google Colab abbiamo riscontrato errori legati all’ambiente di esecuzione (es. problemi di runtime).

La struttura della rete che useremo per questo nuovo dataset sarà simile a quella utilizzata per **MNIST**, ma adattata alla complessità maggiore delle immagini:
- **Maggiore profondità** nei layer convoluzionali.
- **Più filtri** per catturare dettagli sottili delle immagini cellulari.
- **Ottimizzazione del numero di parametri** per evitare l’overfitting su un dataset più complesso.
#### Discussione sul dataset e problemi di caricamento
Il dataset di immagini che stiamo utilizzando è già associato a etichette e categorie, ma non ci soffermeremo troppo su questa parte perché i nomi sono già abbinati correttamente alle immagini.
##### Problema con Colab
Avevo provato a caricare tutto su **Google Colab**, ma ho riscontrato dei limiti legati alle risorse disponibili sulla piattaforma. Anche se i dati possono essere caricati su Colab, la prima esecuzione richiederà del tempo per scaricare e configurare il tutto.
Nonostante ciò, se necessario, posso comunque fornirvi il codice e caricarlo.
### Considerazioni sulle immagini del dataset
Rispetto ai dati trattati in precedenza (es. **MNIST** con immagini **28x28** in scala di grigi), qui abbiamo a che fare con:
- Immagini **più grandi**.
- **A colori** (invece che in bianco e nero).
Questo rende il problema un po’ più complesso. Nonostante ciò, la rete riesce comunque a discriminare tra le classi anche se alcune presentano **similitudini geometriche** tra loro.


[^1]: Molto spesso dovuti a eventi casuali e sporadici (come un fulmine che cade durante la misurazione di elettricità statica)

[^2]: Come una calibrazione sbagliata dello strumento o una refertazione di dati in modo sistematicamente sbagliato (es. una scorretta conversione delle unità di misura durante la misurazione)

[^3]: Dovuto al quadrato della funzione di errore

[^4]: Overfitting sul training set

[^5]: Prima dell'addestramento di una rete è sempre necessario processare i dati
