# Dai neuroni artificiali alla reti neurali profonde
Il primo modello di neurone artificiale è stato il _percettrone_, che ha rappresentato il punto di partenza per successive evoluzioni nel campo delle reti neurali. A partire da questa struttura di base, sono stati introdotti diversi miglioramenti, come l’utilizzo di nuove funzioni di attivazione in sostituzione della funzione sigmoide tradizionale.
Inoltre, anziché concentrarsi su un singolo neurone isolato, si è passati a considerare gruppi di neuroni organizzati in livelli (layer) gerarchici, che comunicano tra loro. Questo ha portato alla nascita delle **reti neurali profonde** (_deep neural networks_), in cui i neuroni sono disposti su più livelli successivi, noti come **hidden layers**. Durante la progettazione di una rete neurale, vengono definiti diversi parametri chiave, tra cui:
- La **funzione di loss**, che misura l'errore del modello
- La **struttura dei layer di output**, determinata in base al tipo di problema da risolvere
- Il **numero di neuroni nel layer di output**, variabile a seconda della natura del compito svolto dalla rete
## Processo di addestramento e gradiente stocastico
Una volta definita la struttura della rete, il passo successivo riguarda il processo di **addestramento** (_training_), che consiste nell'ottimizzazione dei pesi sinaptici affinché la rete sia in grado di minimizzare il **rischio empirico**.
Tuttavia, questa operazione presenta alcune problematiche:
1. Le funzioni di loss utilizzate nei modelli di machine learning **non sono sempre funzioni convesse**, il che significa che non è possibile garantire di raggiungere il minimo globale della funzione di perdita.
2. L’ottimizzazione si basa sulla ricerca di **minimi locali**, che possono essere più o meno vantaggiosi a seconda della situazione.
Per affrontare questo problema, l’addestramento si basa su un metodo noto come **discesa del gradiente** (_gradient descent_). In particolare, viene impiegata una variante chiamata **discesa del gradiente stocastica** (_Stochastic Gradient Descent, SGD_), che differisce dalla versione standard poiché l'aggiornamento dei pesi non avviene analizzando l'intero dataset, ma lavorando su piccoli sottoinsiemi di dati (_mini-batch_)[^1].
### Backpropagation: algoritmo di ottimizzazione
Un'altra difficoltà dell’addestramento risiede nel calcolo delle **derivate delle funzioni di attivazione**, che possono risultare complesse. Per risolvere questo problema si utilizza l’**algoritmo di backpropagation**, basato sulla **regola di derivazione delle funzioni composte**.
L'algoritmo di backpropagation si sviluppa in due fasi principali:
1. **Forward pass**: i dati vengono propagati attraverso la rete per calcolare la funzione di loss su un mini-batch di esempi.
2. **Backward pass**: l'errore viene propagato all'indietro attraverso i layer, aggiornando i pesi della rete grazie alla derivata della funzione di attivazione, calcolata tramite la regola della catena.
# Reti neurali convoluzionali e principio di convoluzione
## Differenza tra reti dense e reti convoluzionali
Le **reti neurali dense** (fully connected networks) possono essere applicate a qualsiasi tipo di dato, senza vincoli sul dominio di utilizzo. Tuttavia, quando si lavora con immagini e problemi di **computer vision**, le reti neurali dense risultano inefficienti, poiché non sfruttano la struttura spaziale dei dati[^2].
Per ovviare a questo problema, sono state sviluppate le **reti neurali convoluzionali** (_Convolutional Neural Networks, CNNs_), che sono particolarmente adatte all'elaborazione di immagini. Il principio fondamentale su cui si basano è l’**uso di filtri convoluzionali**, un concetto già presente nella computer vision classica.
## Filtri e convoluzione nelle immagini
Un **filtro** (_kernel_) è un operatore matematico che viene applicato a ciascun pixel di un'immagine, considerando anche i pixel vicini. Questo permette di individuare schemi specifici all'interno dell'immagine. Alcuni esempi di filtri comunemente utilizzati in computer vision sono:
- **Filtri per il rilevamento dei bordi**, che evidenziano i contorni degli oggetti nell’immagine
- **Filtri di sfocatura**, che riducono il livello di dettaglio dell’immagine
- **Filtri per l'accentuazione dei dettagli**, che migliorano la nitidezza dell’immagine
Il processo con cui un filtro viene applicato all'immagine prende il nome di **convoluzione**.
### Operazione matematica della convoluzione
La convoluzione è un’operazione matematica che si effettua sovrapponendo un filtro (_kernel_) a una porzione dell'immagine e calcolando il prodotto tra i valori corrispondenti, per poi sommare i risultati. Formalmente, la convoluzione tra un'immagine $I$ e un filtro $K$ può essere espressa come: $$S(i, j) = \sum_{m}\sum_{n}I(i + m, j + n)K(m,n)$$Dove:
- $S(i, j)$ è il valore risultante dopo applicazione del filtro alla posizione $(i, j)$ dell'immagine
- $I(i + m, j + n)$ è il valore dei pixel dell'immagine
- $K(m, n)$ è il valore dei coefficienti del filtro
In pratica, l’operazione di convoluzione consiste nel **far scorrere** il filtro lungo l'immagine ed eseguire il calcolo sopra descritto per ogni posizione.[^3]
#### Esempio di applicazione di un filtro
![[Pasted image 20250330011100.png]]
Consideriamo un'immagine in cui il filtro è rappresentato da una matrice $3 \times 3$ e viene applicato al pixel centrale (ad esempio, il pixel con valore 6). Il calcolo della convoluzione avviene moltiplicando ogni valore del filtro per il corrispondente valore dei pixel nell’area selezionata, e poi sommando i risultati.
Esempio: se il filtro è $$\begin{bmatrix} 1 & 0 & -1 \\ 1 & 0 & -1 \\ 1 & 0 & -1 \end{bmatrix}$$e viene applicato a una porzione dell'immagine, il valore risultante per il pixel centrale sarà dato dalla somma ponderata dei prodotti tra i valori della matrice del filtro e i valori dei pixel corrispondenti dell'immagine.
### Applicazione del filtro a un'immagine
Nel processo di convoluzione, l’operazione consiste nell'applicare un filtro all'immagine, spostandolo sistematicamente su ogni pixel. Per esempio, se si volesse applicare il filtro al pixel con valore $2$, si eseguirebbe il calcolo: $$1 \times 0 + 5 \times 1 + \dots$$Il risultato di questa operazione verrebbe memorizzato nell’immagine di output, accanto al valore calcolato precedentemente.
#### Problema della convoluzione ai bordi dell'immagine
![[Pasted image 20250330011152.png]]
Un problema che sorge nell’applicazione dei filtri è la gestione dei **bordi** dell’immagine. Quando il filtro si trova vicino al margine, una parte di esso esce dai confini dell'immagine, rendendo impossibile eseguire la convoluzione su quei pixel.
Per risolvere questo problema si utilizza una tecnica chiamata **padding**, che consiste nell’estendere artificialmente l’immagine aggiungendo pixel ai bordi. Questo permette di applicare il filtro anche ai pixel più vicini ai margini.
##### Strategie di padding
Esistono due strategie principali per riempire i pixel aggiunti:
1. **Padding con zeri (zero-padding)**: i nuovi pixel vengono impostati a zero, il che significa che non influenzano direttamente l’operazione di convoluzione. Questo metodo è spesso utilizzato per mantenere le dimensioni originali dell’immagine.
2. **Padding con replicazione (border replication)**: i nuovi pixel assumono il valore del pixel più vicino nell’immagine originale. Questo metodo evita di introdurre valori artificiali e preserva meglio la struttura dell’immagine. 
In alcuni casi, per evitare la perdita di informazioni, si utilizza **un padding più esteso**. Se, ad esempio, si usa un filtro $5 \times 5$, è necessario un padding di 2 pixel su ogni lato per garantire che il filtro possa essere applicato anche ai pixel più esterni.
## Le reti convoluzionali e il ruolo dei filtri
### Differenza tra filtri predefiniti e apprendimento dei filtri
![[Pasted image 20250330011303.png]]
Nella computer vision classica, si utilizzava un insieme di **filtri predefiniti**, ognuno con un compito specifico, come il rilevamento dei bordi o la sfocatura. Con l’introduzione delle **reti neurali convoluzionali (CNNs)**, questa strategia è stata rivoluzionata.
Ora, invece di assegnare manualmente i valori dei filtri, si lascia che sia la rete a **impararli automaticamente** durante l’addestramento. Ciò significa che i **coefficienti dei filtri** non sono più determinati a priori, ma vengono ottimizzati attraverso il processo di backpropagation.
Durante l'addestramento, la rete apprende quali filtri sono più efficaci per il compito specifico, adattando i loro valori per minimizzare l’errore complessivo. In altre parole, i filtri diventano dei **pesi da ottimizzare**, proprio come accade per le connessioni in una rete neurale densa.
### Applicazione dei filtri nei vari livelli della rete
Nelle reti convoluzionali, a differenza delle tecniche classiche, non viene applicato un singolo filtro, ma un **insieme di filtri in parallelo**. La dimensione di ciascun filtro è stabilita a priori[^4], ma il numero di filtri utilizzati in ogni livello è un parametro che può essere scelto durante la progettazione della rete.
In pratica, a ogni livello convoluzionale vengono applicati più filtri simultaneamente, ciascuno in grado di estrarre caratteristiche diverse dai dati in ingresso. Questo approccio permette alla rete di catturare informazioni sempre più complesse man mano che si procede verso gli strati più profondi della rete.
### Molteplici filtri e output multicanale
![[Pasted image 20250330011802.png]]
Quando si applica un filtro a un'immagine, il risultato è una nuova immagine che rappresenta una trasformazione dell'originale. Tuttavia, nelle **reti convoluzionali** non viene applicato un singolo filtro, bensì un insieme di filtri contemporaneamente.
Se, ad esempio, in un determinato livello convoluzionale applichiamo **10 filtri**, il risultato non sarà più una sola immagine in uscita, ma **10 immagini**, ognuna ottenuta mediante l’applicazione di un filtro specifico all’immagine di partenza. Questo principio si applica a tutti i livelli della rete, generando un numero crescente di rappresentazioni intermedie dei dati.[^5]
### Bias e funzione di attivazione nelle convoluzioni
Un'importante differenza tra le operazioni di convoluzione nelle **reti convoluzionali** rispetto alla computer vision classica è l'aggiunta di un **termine di bias**. Analogamente a quanto avviene nelle **reti neurali dense**, l'output della convoluzione non è semplicemente la somma dei prodotti tra i valori del filtro e i pixel dell'immagine, ma viene modificato dall’aggiunta di un termine di **bias $B$**.
Dopo questa operazione, il valore ottenuto viene trasformato attraverso una **funzione di attivazione**, che ha il compito di introdurre non-linearità nel modello e di regolare l’intervallo dei valori in uscita. Alcune delle funzioni di attivazione più comuni sono:
- **ReLU (Rectified Linear Unit)**: imposta a zero tutti i valori negativi, garantendo che l'output sia sempre positivo.
- **Tanh (Tangente Iperbolica)**: normalizza i valori in uscita in un intervallo tra $-1$ e $1$, utile per stabilizzare l’addestramento.
Nella progettazione di una rete convoluzionale, è quindi possibile scegliere:
1. La **dimensione dei filtri**
2. Il **numero di filtri**
3. La **funzione di attivazione** da applicare dopo la convoluzione
#### Flusso della computazione e flattening
Dopo aver applicato una serie di livelli convoluzionali, si procede con un’operazione chiamata **flattening** (_piattizzazione_). Questa operazione trasforma una matrice multidimensionale in un **vettore unidimensionale**, rendendolo compatibile con le reti neurali dense utilizzate nelle fasi finali della rete.
Se, ad esempio, un’operazione convoluzionale restituisce un’**immagine trasformata di dimensione** $3 \times 3$, il flattening la converte in un vettore lungo **9 elementi**. Formalmente, se un'immagine ha dimensione $h \times w \times d$ (altezza, larghezza e profondità), l'output del flattening sarà un vettore di dimensione: $$\text{dimensione vettore} = h \times w \times d$$Questo vettore viene quindi utilizzato come input per i livelli completamente connessi della rete (_fully connected layers_), responsabili delle decisioni finali, come la classificazione in categorie.
#### Ordine degli elementi nella flattenizzazione
L’operazione di flattening può essere implementata seguendo diverse convenzioni:
- **Per righe** (_row-major order_): si procede riga per riga, inserendo i valori nel vettore secondo l'ordine di lettura naturale.
- **Per colonne** (_column-major order_): si procede colonna per colonna, inserendo prima tutti i valori della prima colonna, poi della seconda, e così via.
Nella pratica, l’ordine con cui i dati vengono disposti nel vettore **non influisce sul risultato finale**. Questo perché, nei livelli completamente connessi, ogni neurone è collegato a tutti i neuroni del livello successivo (**fully connected layer**), indipendentemente dalla disposizione iniziale dei dati.
#### Dalla convoluzione alla classificazione
Il flusso di elaborazione di una rete convoluzionale segue quindi questi passaggi principali:
1. Applicazione di più livelli convoluzionali con diversi filtri.
2. Applicazione di una funzione di attivazione dopo ogni convoluzione.
3. Flattening delle matrici ottenute per trasformarle in un vettore.
4. Passaggio ai livelli completamente connessi, che elaborano il vettore risultante per produrre l’output finale (es. classificazione).
Ad esempio, se il compito della rete è la classificazione binaria (due categorie), l’ultimo livello sarà costituito da due neuroni corrispondenti alle due classi previste. La scelta del numero di neuroni nell’ultimo livello dipende sempre dal compito specifico della rete.
### Dalla matrice al tensore: l'output di un layer convoluzionale
Nelle **reti convoluzionali**, l’operazione di convoluzione con più filtri genera più immagini di output. Ad esempio, se nell’ultimo livello convoluzionale abbiamo utilizzato **$k$ filtri**, il risultato sarà un set di **$k$ matrici**, ognuna corrispondente all’applicazione di un filtro all’immagine di input.
In questo caso, quindi, non si ha **una sola matrice** da trasformare in un vettore, ma un **insieme di matrici**, che insieme formano un oggetto matematico chiamato **tensore**.
Un **tensore** può essere visto come un’estensione delle matrici: mentre una matrice è bidimensionale (**righe × colonne**), un tensore può avere più dimensioni. Nel nostro caso, il tensore risultante è un insieme di matrici **impilate l’una sull’altra**, rappresentando quindi una struttura tridimensionale[^6].
### Flattening di un tensore
L’operazione di **flattening** (o piattizzazione) ha l’obiettivo di trasformare questo tensore in un **vettore unidimensionale**, indipendentemente dal numero di matrici contenute nel tensore.
Se abbiamo un tensore di dimensione $h \times w \times d$ (altezza, larghezza e numero di canali o filtri), il vettore risultante avrà dimensione: $$\text{dimensione vettore} = h \times w \times d$$
#### Esempio con due filtri
Supponiamo di aver utilizzato **2 filtri** in un livello convoluzionale. Il risultato sarà un **tensore composto da 2 matrici**. L’operazione di flattening prenderà gli elementi di entrambe le matrici e li riarrangerà in un unico vettore.
In generale, quindi, il numero di neuroni nel primo **layer denso** della rete sarà pari al **numero totale di elementi** nel tensore di input, calcolato come: $$\text{neuroni nel layer denso} = \text{altezza} \times \text{larghezza} \times \text{numero di filtri}$$Poiché l'ordine in cui i valori vengono inseriti nel vettore non influisce sulle connessioni della rete (ogni neurone è connesso a tutti i neuroni del livello successivo), la scelta tra ordinamento **per righe** o **per colonne** non ha un impatto significativo[^7].
### Gestione della dimensionalità e impatto sul modello
#### Problema della dimensionalità elevata
Uno degli aspetti critici dell’operazione di flattening è il numero di **neuroni** generati nel passaggio da una rappresentazione tridimensionale (tensore) a una rappresentazione vettoriale.
Se il numero di **filtri** è molto elevato e le dimensioni delle immagini non sono state ridotte adeguatamente, il primo **layer denso** della rete conterrà un numero enorme di neuroni[^8]. Questo comporta:
- **Maggiore complessità computazionale**: più neuroni significano più pesi da aggiornare, rendendo l’addestramento più lento.
- **Rischio di overfitting**: un numero eccessivo di parametri può portare la rete a **memorizzare** i dati di training invece di generalizzare.
Per questo motivo, nelle reti convoluzionali, prima di applicare il flattening si utilizza spesso un’operazione chiamata **pooling**, che riduce le dimensioni spaziali delle matrici di attivazione.
#### Introduzione al pooling
![[Pasted image 20250330012904.png]]
Dopo un **layer convoluzionale**, è comune inserire un **layer di pooling** prima di effettuare il flattening. L’idea del pooling è quella di **ridurre la dimensionalità** delle rappresentazioni intermedie, rendendo il modello più efficiente e meno incline all'overfitting.
#### Importanza del pooling nelle reti convoluzionali
L'uso di **più filtri convoluzionali** in un layer è paragonabile all'uso di **più neuroni in un layer denso**. Questa strategia aumenta l'espressività della rete, rendendola più potente e capace di apprendere rappresentazioni più complesse. Tuttavia, come già discusso, un numero eccessivo di filtri può **rallentare l’addestramento** e rendere la rete meno efficiente.
Per questo motivo, oltre ai **layer convoluzionali**, si introducono i **layer di pooling**, il cui scopo è **semplificare le rappresentazioni intermedie** riducendo la dimensione delle immagini elaborate. L'obiettivo è ottenere **feature maps più compatte**, senza perdere informazioni significative per il compito da svolgere.
#### Strategia di riduzione della dimensione delle feature maps
Dopo ogni livello convoluzionale, le feature maps risultanti tendono ad essere di dimensioni elevate. Tuttavia, per garantire che la rete funzioni in modo efficiente, è necessario **ridurre progressivamente la dimensione delle immagini**. Questo processo deve essere eseguito in modo tale da **preservare le informazioni essenziali** per il compito finale della rete, che potrebbe essere, ad esempio, una classificazione.
L’idea chiave è che, man mano che i dati passano attraverso i livelli convoluzionali, si riduca la loro dimensione ma si mantengano le **informazioni discriminanti** più importanti. In questo modo, quando si arriverà alla fase di **flattening**, il vettore risultante non sarà eccessivamente grande, evitando così un layer denso troppo complesso e oneroso dal punto di vista computazionale.
#### Pooling: tecnica per ridurre la dimensionalità
![[Pasted image 20250330013201.png]]
Un **layer di pooling** è una componente delle reti convoluzionali che prende in input una feature map e la trasforma in un’**immagine più piccola**, mantenendo comunque le informazioni più significative.
Dopo l’output di un livello convoluzionale (che genera un certo numero di immagini in parallelo), il **layer di pooling** produce lo stesso numero di immagini, ma di dimensioni inferiori.
##### Tipologie di pooling 
Esistono due strategie principali per effettuare il pooling:
1. **Max Pooling**
    - Suddivide l'immagine in regioni più piccole (es. **2×2**) e seleziona **il valore massimo** all'interno di ogni regione.
    - L'idea alla base è che il valore massimo rappresenti la caratteristica più importante della regione.
    - Questo metodo è ampiamente utilizzato perché aiuta a **preservare i dettagli più significativi** dell'immagine.
2. **Average Pooling**
    - Suddivide l'immagine in regioni più piccole e calcola **la media** dei valori in ciascuna regione.
    - Ha l’effetto di **appiattire** i valori dell’immagine, rendendo l’output più uniforme.
    - Tuttavia, poiché la media tende a ridurre la variazione nei dati, questo metodo può portare alla perdita di dettagli importanti.
#### Quale metodo è preferibile
Empiricamente, si è osservato che il **Max Pooling funziona meglio** rispetto all’Average Pooling. Anche se il Max Pooling elimina alcune informazioni selezionando solo il valore massimo in ogni regione, tende a **preservare meglio le caratteristiche discriminanti** dell'immagine.
L’Average Pooling, invece, può portare a una perdita di informazioni perché attenua troppo le variazioni tra i pixel, rischiando di rendere i dati meno distintivi per la classificazione.
#### Riduzione della dimensionalità tramite convoluzioni
![[Pasted image 20250330013356.png]]
Un altro metodo per ridurre la dimensione delle immagini all’interno delle CNN è **modificare il modo in cui viene applicata la convoluzione stessa**. In altre parole, possiamo progettare i layer convoluzionali in modo da **controllare direttamente la dimensione dell’output**.
Ci sono **tre parametri principali** che determinano la dimensione delle immagini di output in un layer convoluzionale:
1. **Dimensione del Filtro**: Un filtro più grande riduce maggiormente la dimensione dell’output.
2. **Stride**: Il numero di pixel di avanzamento del filtro. Un valore più alto comporta una riduzione più rapida delle dimensioni.
3. **Padding**: L’aggiunta di pixel ai bordi dell'immagine per mantenere le dimensioni dell’output costanti.
L’uso combinato di questi parametri permette di **controllare la dimensione delle feature maps**, evitando che diventino eccessivamente grandi o troppo piccole.
#### Parametri fondamentali per il controllo della dimensionalità
Quando si applica un'operazione di convoluzione in una **rete convoluzionale**, tre parametri chiave determinano la **dimensione dell’output**:
1. **Dimensione del filtro**: rappresenta la grandezza della matrice del filtro che viene fatto scorrere sull’immagine.
2. **Stride**: indica di quanti pixel ci si sposta a ogni passo dell’applicazione del filtro.
3. **Padding**: determina se e quanti pixel aggiungere ai bordi dell’immagine prima di applicare la convoluzione, per controllare la dimensione dell’output.
Questi parametri influenzano direttamente **quanto viene ridotta la dimensione dell'immagine dopo ogni convoluzione** e come vengono catturate le caratteristiche della stessa.
#### Stride: controllo del passo della convoluzione
Il **parametro di stride** permette di specificare di **quanto** il filtro si sposta nell’immagine a ogni applicazione. Se il valore di stride è **1**, il filtro viene applicato pixel per pixel su tutta l’immagine. Se invece lo stride è **2**, il filtro salta un pixel a ogni passo, riducendo il numero di posizioni su cui viene applicato.
##### Esempio con Stride = 2
![[Pasted image 20250330013506.png]]
Consideriamo un filtro $3 \times 3$ e un’immagine di input di **dimensione $6 \times 6$**, con **stride 2** e **padding 0** (cioè senza aggiunta di bordi artificiali).
1. Il filtro viene applicato alla prima posizione disponibile.
2. Successivamente, invece di spostarsi di un solo pixel, **salta di 2 pixel** e viene applicato alla nuova posizione.
3. Se raggiunge il bordo e non può essere applicato interamente, l'operazione di convoluzione si interrompe.
4. Una volta terminata la prima riga, lo stesso processo viene ripetuto scendendo di **2 righe alla volta**.
Nel nostro esempio, l’output sarà un’immagine più piccola, di dimensione $2 \times 2$.
#### Padding: controllo della conservazione della dimensione
![[Pasted image 20250330013536.png]]
Senza **padding**, i filtri non possono essere applicati ai bordi dell’immagine perché mancherebbero pixel per completare il calcolo. Per risolvere questo problema si introduce il **padding**, che aggiunge pixel artificiali intorno ai bordi.
Esistono diverse strategie di padding, tra cui:
- **Padding con zeri (zero-padding)**: si aggiungono pixel di valore zero ai bordi.
- **Padding riflessivo**: i pixel aggiunti sono copie dei pixel più vicini.
Se usiamo un filtro $3 \times 3$ su un'immagine $6 \times 6$ con **stride 2** e **padding = 1**, aggiungeremo **una cornice di pixel** intorno all’immagine. Questo permetterà di applicare più convoluzioni e ottenere un **output di dimensione maggiore** rispetto al caso senza padding.
Se invece impostiamo **padding = 2**, la cornice avrà spessore 2 e il filtro potrà essere applicato a un numero ancora maggiore di pixel.
#### Metodi per ridurre la dimensione delle immagini
Abbiamo due strategie principali per ridurre progressivamente la dimensione delle immagini nelle **reti convoluzionali**:
1. **Utilizzare livelli di pooling**
    - Il **max pooling** e l’**average pooling** riducono la dimensione selezionando il massimo o la media dei valori in una regione dell’immagine.
2. **Gestire la convoluzione con stride e padding**
    - Un filtro più grande, uno **stride elevato** o l’assenza di **padding** riducono la dimensione della feature map risultante.
#### Applicazione dei filtri nei diversi livelli convoluzionali
![[Pasted image 20250330013659.png]]
Quando si applica un **secondo livello convoluzionale**, i filtri non vengono più applicati a una singola immagine, ma a un insieme di **feature maps** ottenute dal livello precedente. Se, ad esempio, il primo livello convoluzionale genera **10 feature maps**, i filtri del secondo livello convoluzionale dovranno essere applicati a tutte e 10 le feature maps contemporaneamente.
Questo significa che un filtro, invece di essere una singola **matrice** $3 \times 3$, sarà un **insieme di 10 matrici** $3 \times 3$, ognuna applicata a una specifica feature map del livello precedente.
Lo stesso concetto si applica alle **immagini a colori (RGB)**. Se invece di partire da un’immagine in scala di grigi (che ha una sola matrice di pixel), partiamo da un’immagine RGB, avremo **3 canali (Rosso, Verde, Blu)**, ciascuno rappresentato da una matrice. Di conseguenza, il filtro non sarà più una singola matrice $3 \times 3$, ma un insieme di 3 matrici $3 \times 3$, uno per ogni canale.
Questa logica si estende anche ai livelli convoluzionali successivi: ogni filtro sarà composto da un numero di **matrici pari al numero di feature maps** prodotte dal livello precedente.
#### Weight sharing: la riduzione del numero di pesi nelle reti convoluzionali
![[Pasted image 20250330013723.png]]
A prima vista, potrebbe sembrare che l’uso di più feature maps in ogni livello aumenti drasticamente il numero di **pesi da apprendere** nel modello. Tuttavia, le reti convoluzionali sfruttano un principio fondamentale chiamato **weight sharing**, che consente di ridurre drasticamente il numero di parametri rispetto alle **reti dense** tradizionali.
##### Cos'è il weight sharing
Il weight sharing significa che **gli stessi pesi vengono condivisi su tutta l’immagine**, ovvero **lo stesso filtro viene applicato su tutte le regioni dell’immagine**. In una rete neurale densa, ogni neurone ha una connessione unica con ciascun neurone del livello successivo, generando un numero di pesi molto elevato. Al contrario, nelle reti convoluzionali:
- **Lo stesso filtro scorre su tutta l’immagine**
- **Gli stessi pesi vengono utilizzati più volte**
Questo approccio riduce significativamente il numero di parametri, rendendo la rete **più efficiente e meno incline all’overfitting**.
#### Esempio di Weight sharing con una convoluzione
![[Pasted image 20250330013753.png]]
Immaginiamo di avere un’**immagine di input** $3 \times 3$ e un **filtro** $2 \times 2$. Se applichiamo la convoluzione con **stride 1 e padding 0**, otteniamo un’**immagine di output** $2 \times 2$.
Possiamo rappresentare questo processo in due modi:
1. **Come operazione convoluzionale** (l’output viene calcolato scorrendo il filtro sull’immagine)
2. **Come rete neurale completamente connessa** (dove ogni pixel dell’output è connesso a una specifica regione dell’immagine di input)
Nel secondo caso, noteremmo che **ogni peso viene utilizzato più volte** per calcolare i valori dell’output, dimostrando il concetto di **weight sharing**.
Se confrontiamo una **rete convoluzionale** con una **rete densa**, noteremo una grande differenza nel numero di connessioni:
- In una **rete densa**, ogni neurone del layer di output sarebbe collegato **a tutti i neuroni del layer precedente**.
- In una **rete convoluzionale**, ogni neurone dell’output è collegato solo a una **piccola regione dell’input**, riducendo il numero complessivo di pesi.
Questa è la chiave dell’efficienza delle reti convoluzionali: **meno pesi da apprendere significa reti più veloci e meno suscettibili all’overfitting**.
#### Riduzione del numero di connessioni
Una delle principali differenze tra le **reti neurali dense** e le **reti convoluzionali** riguarda il numero di **connessioni** tra i neuroni.
Nelle reti dense, **ogni neurone è connesso a tutti i neuroni del livello successivo**, generando un numero di connessioni molto elevato. Nelle **reti convoluzionali**, invece, un neurone è connesso solo a una **piccola regione locale dell’immagine**, riducendo significativamente il numero di connessioni.
Per esempio, nella rete convoluzionale:
- Il **terzo neurone del primo livello** sarà connesso solo a una **parte limitata** dei neuroni successivi.
- Al contrario, in una rete densa, ogni neurone sarebbe connesso a **tutti i neuroni del livello successivo**, aumentando il numero di connessioni e il costo computazionale.
Questa **sparsità delle connessioni** è una delle chiavi che rendono le reti convoluzionali più efficienti.
#### Weight sharing: condivisione dei pesi tra connessioni
Un altro aspetto fondamentale delle **CNN** è il concetto di **weight sharing**, che riduce drasticamente il numero di parametri da apprendere.
##### Come funziona il weight sharing
- Nelle reti dense, **ogni connessione ha un peso unico**, e quindi l’ottimizzazione richiede la regolazione di un numero enorme di parametri.
- Nelle reti convoluzionali, **lo stesso filtro viene applicato su tutta l'immagine**, quindi i **pesi vengono condivisi** tra diverse connessioni.
- Questo significa che invece di avere un peso separato per ogni connessione, **più connessioni usano gli stessi pesi**, riducendo significativamente il numero totale di parametri da apprendere.
#### Esempio pratico di Weight sharing
![[Pasted image 20250330013948.png]]
Supponiamo di avere:
- Un’**immagine di input $3 \times 3$**
- Un **filtro $2 \times 2$**
- **Stride = 1** e **Padding = 0**
L’output sarà una matrice **$2 \times 2$**.
Se rappresentiamo questa operazione con una **rete completamente connessa**, vedremo che il numero di connessioni sarebbe molto elevato. Tuttavia, nelle **CNN**, grazie al weight sharing:
- **I pesi del filtro vengono riutilizzati più volte** in tutta l’immagine
- **Tutte le connessioni che condividono un colore corrispondono allo stesso peso**
##### Impatto del weight sharing
Se confrontiamo una rete densa con una rete convoluzionale:
- In una **rete densa**, avremmo bisogno di **$9 \times 4 = 36$ pesi** per collegare 9 neuroni di input a 4 neuroni di output.
- Nella rete convoluzionale, invece, abbiamo solo **4 pesi**, uno per ogni elemento del filtro.
Questo riduce drasticamente la quantità di memoria necessaria e accelera il processo di addestramento.
##### Perchè il Weight sharing è efficace
L'idea alla base del weight sharing è che **le immagini hanno una struttura locale**:
- L’informazione di un pixel è **strettamente correlata** ai pixel vicini.
- Non è necessario connettere ogni pixel con tutti gli altri pixel dell'immagine.
Ad esempio, se un oggetto è presente in una determinata area dell’immagine, i pixel che lo compongono **collaborano tra loro** per rappresentarlo. Tuttavia, **non è necessario connettere questi pixel a regioni lontane dell’immagine**, poiché non aggiungerebbe valore informativo.
L’utilizzo delle **convoluzioni** sfrutta questa proprietà, concentrandosi su gruppi di pixel vicini e ignorando connessioni che non sarebbero utili.

#progetto_machine_learning 
# Implementazione di una rete neurale con keras
## Introduzione alla libreria e ai file di supporto
Per costruire e addestrare una rete neurale in modo efficiente, utilizzeremo la libreria **Keras**, che consente di definire e gestire modelli di reti neurali, comprese le **reti dense e convoluzionali**, con un'implementazione veloce e intuitiva.
Nel nostro progetto, abbiamo a disposizione alcuni file di supporto:
- **`NNUtils.py`**: simile al file `SQMFunction` utilizzato in precedenza, contiene funzioni di supporto per facilitare alcune operazioni.
- **`NNWeights`**: una cartella in cui sono salvati i pesi di reti pre-addestrate. Questo ci permette di **evitare di ripetere il training da zero**, risparmiando tempo ed evitando lunghe attese durante l’esecuzione del codice.
Questi file vanno **caricati e importati correttamente** prima di eseguire il codice.
## Dataset utilizzato: MNIST
Per iniziare, useremo il **dataset MNIST**, un insieme di immagini di cifre scritte a mano, comunemente utilizzato per il training e il test di reti neurali.
### Caratteristiche del dataset MNIST
- Contiene **60.000 immagini di training** e **10.000 immagini di test**.
- Ogni immagine ha una dimensione di **$28 \times 28$ pixel**.
- Le immagini sono in **scala di grigi** e rappresentano cifre da 0 a 9.
- I dati sono **bilanciati**, ovvero ciascuna cifra è rappresentata con circa lo stesso numero di campioni.
Per adattare il dataset alla nostra rete neurale, eseguiremo un’operazione di **flattening**, ovvero trasformeremo ogni immagine da una **matrice $28 \times 28$** in un **vettore di dimensione 784**. In questo modo, i dati potranno essere utilizzati come input per una **rete neurale densa**.
## Definizione di una rete neurale con Keras
Il primo modello che implementiamo è una **rete neurale densa semplice**, composta da **due livelli**.
Utilizziamo **Keras** e definiamo il modello con la classe `Sequential`, che permette di **aggiungere i layer uno dopo l’altro**, mantenendo una struttura sequenziale della rete.
### Creazione del modello
```python
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense

# Inizializzazione del modello sequenziale
model = Sequential()

```
Il parametro `Sequential()` indica che il modello sarà formato da **layer aggiunti in successione**. Esistono architetture più complesse, con connessioni non lineari tra i layer, ma per ora utilizziamo questa struttura base.
#### Aggiunta del primo layer
```python
model.add(Dense(units=128, activation='relu', input_shape=(784,)))
```
##### Spiegazione dei parametri
1. **`Dense`**: Aggiunge un layer completamente connesso.
2. **`units=128`**: Il layer avrà **128 neuroni**.
3. **`activation='relu'`**: Viene utilizzata la funzione di attivazione **ReLU (Rectified Linear Unit)** per introdurre non-linearità.
4. **`input_shape=(784,)`**: Specifica la dimensione dell’input. Siccome ogni immagine 28×2828 \times 2828×28 è stata trasformata in un vettore di dimensione **784**, il primo layer deve accettare un input di **784 unità**.
##### Nota sulla funzione di attivazione
Se non si specifica esplicitamente la funzione di attivazione, Keras utilizza un valore di default. Tuttavia, è **sempre consigliabile definirla manualmente**, per avere un controllo preciso sul comportamento del modello.
Questo sarà il nostro livello intermedio. Il livello di input è inglobato in questo livello tramite un comando specifico, quindi l'input avrà dimensione 744.
Tuttavia, esiste un'altra modalità per strutturare la rete, ma per ora ci focalizziamo su questa configurazione. Il layer intermedio sarà composto da **128 neuroni**, con funzione di attivazione _ReLU_.
Ora aggiungiamo il **layer di output**. Poiché dobbiamo classificare **10 classi**, il numero di neuroni sarà **10**, e la funzione di attivazione sarà _softmax_, come richiesto per una classificazione multiclasse. La funzione _softmax_ garantisce che la somma delle probabilità delle classi sia pari a 1, permettendo così un'interpretazione probabilistica dell'output.
##### Struttura della rete
- **Layer di input**: dimensione 744 (determinata dai dati in input).
- **Layer nascosto**: 128 neuroni con attivazione _ReLU_.
- **Layer di output**: 10 neuroni con attivazione _softmax_
Siccome il layer di output segue un layer con **128 neuroni**, non è necessario specificare nuovamente la dimensione dell'input, poiché viene ereditata automaticamente.
#### Fase di compilazione della rete
Una volta definita la struttura, la rete deve essere **compilata**, specificando i dettagli relativi all'addestramento:
1. **Loss function** (_loss_): poiché stiamo eseguendo una classificazione multiclasse, la funzione di perdita sarà _categorical_crossentropy_.
2. **Ottimizzatore** (_optimizer_): utilizzeremo _Adam_, un algoritmo di ottimizzazione molto diffuso e basato su gradienti adattivi.
3. **Metriche di valutazione** (_metrics_): monitoriamo la _accuracy_ durante l’addestramento.
Il comando per la compilazione della rete è:
```python
model.compile(optimizer='adam', loss='categorical_crossentropy', metrics=['accuracy'])
```
Durante l'addestramento, la rete calcolerà l'accuratezza e la stamperà a video, permettendo di monitorare le prestazioni.
##### Salvataggio della rete
Dopo aver definito e compilato la rete, possiamo salvarla con un comando apposito, utile per riutilizzare il modello senza doverlo ricreare da zero.
```python
model.save('nome_modello.h5')
```
Questo comando salva l'architettura della rete, i pesi e i parametri di addestramento in un unico file `.h5`, permettendo di caricare il modello successivamente senza doverlo ricostruire.
#### Analisi della rete neurale
Utilizzando il comando `summary()`, possiamo ottenere informazioni sulla **dimensione dei layer**, il **numero di parametri** (pesi da addestrare) e, per le reti convoluzionali, dettagli aggiuntivi come la dimensione delle immagini intermedie.
Nel nostro caso:
- Il **layer nascosto** ha **128 neuroni**.
- Il **layer di output** ha **10 neuroni**.
- Il numero totale di parametri da ottimizzare è **circa 100.000**, un valore molto elevato rispetto ai modelli lineari classici.
Per fare un confronto:
- In una semplice separazione lineare in uno spazio di **784 dimensioni**, avremmo avuto **785 parametri** da ottimizzare.
- Qui, invece, il modello ha già **100.000 parametri**, evidenziando la **complessità** anche di una rete relativamente semplice.
Questa è una delle motivazioni per cui l'ottimizzazione nelle reti neurali è **computazionalmente intensa**, rendendo necessario l’uso di tecniche avanzate per il training.
##### Fase di addestramento
L'addestramento avviene con il comando:
```python
model.fit(x_train, y_train, epochs = 10, batch_size = 32)
```
Qui bisogna specificare:
1. **Dati di addestramento** (`x_train` e `y_train`): immagini e relative etichette.
2. **Numero di epoche** (`epochs`): indica quante volte la rete analizza l'intero dataset.
3. **Batch size** (`batch_size`): il numero di campioni elaborati insieme prima di aggiornare i pesi del modello.
Ad esempio:
- Se abbiamo **60.000 immagini** e scegliamo un **batch size di 32**, il dataset viene suddiviso in **1.875 batch**.
- Ad ogni epoca, la rete elabora **tutti** i batch, aggiornando i pesi gradualmente.
##### Monitoraggio dell'addestramento
Durante il training, il modello stampa:
- **Loss** (_categorical_crossentropy_), che misura l'errore della rete.
- **Accuracy**, che indica la percentuale di classificazioni corrette.
Poiché abbiamo specificato `metrics=['accuracy']` nel comando `compile()`, l'accuratezza verrà monitorata automaticamente.
L'obiettivo è **minimizzare la loss** e **massimizzare l'accuracy**. Se l'accuracy è elevata già sul training set, dobbiamo comunque verificare che non ci sia **overfitting**, confrontando i risultati sul test set.
##### Esperimento: reti profonde vs. reti superficiali
Ora analizziamo un esperimento per capire l'importanza delle **reti profonde**.
L’ipotesi è che una **rete profonda** (con più layer nascosti) **ottenga prestazioni migliori** rispetto a una rete poco profonda. Confrontando le performance, possiamo verificare se l’aumento della profondità migliora effettivamente l'accuratezza della classificazione.
La profondità della rete è un fattore chiave nelle prestazione di modelli complessi.
Adesso costruiremo due reti neurali:
1. **Una con un solo livello nascosto**
2. **Una con più livelli nascosti**
Le due reti saranno simili nella struttura, ma una sarà più profonda dell’altra. L'obiettivo è verificare le differenze di performance tra una rete meno profonda (**shallow network**) e una rete più profonda (**deep network**). In particolare, ci aspettiamo che la rete più profonda ottenga risultati migliori rispetto a quella meno profonda.
###### Dataset utilizzato
Inizialmente, potremmo provare a confrontare le due reti utilizzando un dataset semplice. Tuttavia, su dataset molto semplici, la differenza di performance tra le due architetture potrebbe non essere evidente. Per rendere l’esperimento più significativo, utilizzeremo un **dataset simile a MNIST**, ma con immagini di vestiti invece di cifre scritte a mano.
Le caratteristiche del dataset sono:
- **60.000 immagini per il training**
- **10.000 immagini per il test**
- **10 classi (ogni classe rappresenta un tipo di capo d'abbigliamento)**
- **6.000 immagini per classe nel training set, 1.000 immagini per classe nel test set**
Ecco alcuni esempi di immagini contenute nel dataset. Questo problema è più complesso rispetto a MNIST, perché gli oggetti rappresentati sono meno distinti rispetto alle cifre scritte a mano e la risoluzione dell'immagine è bassa.
##### Modello con un solo livello nascosto
Il primo modello che costruiremo è una **rete con un solo livello nascosto** di **16 neuroni**.
- Un aspetto importante è che, rispetto all'esempio precedente, **non eseguiremo un'operazione di reshape sulle immagini** inizialmente.
- Se vogliamo utilizzare una rete completamente connessa (**fully connected**), dobbiamo appiattire le immagini in un vettore unidimensionale prima di passarle attraverso i layer della rete.
###### Flatten layer
Per questa operazione, utilizziamo il layer **Flatten** di Keras.
- **Flatten** prende l'immagine bidimensionale (28×28 pixel) e la converte in un vettore di **784 elementi**.
- Questo passaggio è fondamentale, perché nelle reti neurali convoluzionali (che vedremo in seguito), la trasformazione delle immagini avviene all'interno della rete stessa, senza bisogno di eseguirla manualmente.
Ecco come implementiamo il layer Flatten in Keras:
```python
from tensorflow.keras.layers import Flatten
Flatten()
```
Questo layer verrà utilizzato prima di passare i dati agli altri layer densi della rete.
###### Struttura della rete
Ora definiamo la rete neurale:
- Il primo layer nascosto ha **16 neuroni** con **attivazione ReLU**.
- Il layer di output ha **10 neuroni**, corrispondenti alle **10 classi del dataset**.
- Specificheremo anche l'inizializzazione dei pesi della rete.
```python
from tensorflow.keras.models import Model
from tensorflow.keras.layers import Input, Dense

# Definizione dell'input
input_layer = Input(shape=(28, 28))

# Flatten Layer
x = Flatten()(input_layer)

# Layer nascosto con 16 neuroni
x = Dense(16, activation='relu')(x)

# Output Layer con 10 neuroni (softmax per la classificazione)
output_layer = Dense(10, activation='softmax')(x)

# Creazione del modello
model = Model(inputs=input_layer, outputs=output_layer)
```
###### Inizializzazione dei pesi
Nel codice abbiamo impostato un parametro chiamato **kernel_initializer**, che controlla come i pesi iniziali della rete vengono generati prima dell'addestramento.  
Esistono diverse strategie di inizializzazione, ognuna con vantaggi e svantaggi a seconda del problema:
1. **Random Normal**
2. **Random Uniform**
3. **Glorot/Xavier Initialization** (molto usata per reti profonde)
Queste strategie influenzano la convergenza della rete durante il training.
#### Inizializzazione dei pesi nella rete neurale
Quando addestriamo una rete neurale, dobbiamo scegliere un metodo per **inizializzare i pesi**.  
Non è possibile inizializzare tutti i pesi sempre nello stesso modo: possiamo farlo in modo completamente **randomico**, con un unico valore costante per tutti, oppure utilizzando strategie più avanzate.
I tre metodi principali di inizializzazione dei pesi sono:
1. **Inizializzazione casuale totale** – I pesi vengono scelti in modo completamente randomico.
2. **Inizializzazione uniforme** – Viene scelto un singolo valore uguale per tutti i pesi.
3. **Inizializzazione Xavier/Glorot** – Ottimizza la distribuzione dei pesi per evitare problemi di vanishing/exploding gradients.
Dopo aver inizializzato i pesi, possiamo **addestrare la rete** e osservare come questi impattano sui risultati.
##### Validazione del modello e monitoraggio delle metriche
Quando addestriamo un modello in **Keras**, possiamo usare il comando `fit()`, che accetta anche un parametro chiamato **validation_data**.
- Questo permette di valutare il modello **non solo sui dati di training**, ma anche su un **set di validazione**.
- Durante l'addestramento, il modello calcolerà la **loss** e le metriche sia sui dati di training che su quelli di validazione.
Ecco un esempio di codice che include la validazione:
```python
model.fit(X_train, y_train, validation_data=(X_test, y_test), epochs=10, batch_size=32)
```
- **X_train, y_train** → dati di training
- **X_test, y_test** → dati di validazione
Dopo ogni epoca di addestramento, il modello stamperà i seguenti valori:
- **Loss sul training set**
- **Loss sul validation set**
- **Accuratezza sul training set**
- **Accuratezza sul validation set**
Questi valori ci aiutano a capire **quanto bene il modello sta generalizzando**.
##### Overfitting e generalizzazione
Osservando i risultati della validazione, possiamo individuare se il modello sta soffrendo di **overfitting**.
- Se la **loss sul validation set** è significativamente più alta rispetto alla loss sul training set, significa che il modello sta **memorizzando troppo i dati di training** e non generalizza bene su nuovi dati.
- Questo problema si manifesta spesso quando il modello si **adatta troppo ai dati di training**, senza imparare caratteristiche generali utili per dati mai visti prima.
Nel nostro caso, vediamo che la **loss sul validation set** sta iniziando ad aumentare mentre la loss sul training set continua a diminuire. Questo è un segnale di **overfitting**.
###### Ottimizzazione e utilizzo di risorse cloud
L'addestramento di una rete neurale può richiedere molto tempo. Per questo motivo, spesso si utilizzano strumenti come **Google Colab** o altre piattaforme di cloud computing per eseguire gli esperimenti in modo più efficiente.
- Colab permette di **usare GPU gratuite**, rendendo il training molto più veloce rispetto all’uso di una CPU locale.
- In questo modo, possiamo ottenere risultati più rapidamente senza dover aspettare troppo tempo per il completamento dell’addestramento.
Una volta terminato il training, possiamo **salvare i risultati e analizzare i trend**, ad esempio confrontando i valori di loss e accuracy nei vari esperimenti.



[^1]: Questa si chiama "stocastica" perchè si basa sull'aumento di probabilità di trovare il minimo globale, a partire da multipli "batch" (considerati come l'intero training set utilizzato), ognuno dei quali parte da un punto diverso, fermandosi in un minimo locale diverso.

[^2]: Avranno un costo computazionale più alto, derivante dal numero di pixel totale dell'immagine, dalla posizione dell'immagine stessa, dal numero di layer e dei neuroni in essi contenuti

[^3]: $m$ e $n$ sono il numero di colonne e righe del filtro

[^4]: Il numero di colonne, righe, padding che compone il filtro 

[^5]: Quindi, si avranno, a partire da $n$ immagini iniziali, con $m$ filtri in ognuno degli $l$ layer, un totale finale di $n \times m \times l$ feature maps.

[^6]: Il tensore è quindi l'oggetto che racchiude tutte le feature maps.

[^7]: Nelle reti dense non viene sfruttata la posizionalità, per questo, qualsiasi sia la disposizione della matrice nello spazio unidimensionale, il risultato non varierà.

[^8]: > **NB, più aumentano le matrici finali contenute all'interno del tensore, più dovranno aumentare anche i neuroni di input**
