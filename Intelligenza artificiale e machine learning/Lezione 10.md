# Interpretabilità nei modelli di machine learning
Una differenza cruciale che affronteremo nelle prossime lezioni riguarda una caratteristica che abbiamo incontrato finora nei modelli discussi: l'interpretabilità. Quando abbiamo lavorato con la regressione lineare, in particolare con la regressione lineare multipla — quella in cui abbiamo più variabili indipendenti o "regressori" — abbiamo notato che questo tipo di modello, oltre ad essere semplice (graficamente rappresentato come una retta nei casi più basilari), ci permette di interpretare chiaramente l'effetto di ciascun attributo sull'output della regressione.
Questa capacità di spiegare il comportamento del modello è stata presente anche in altri modelli lineari che abbiamo trattato, inclusi quelli per la classificazione. Tuttavia, come vedremo a breve, passando alle reti neurali, questa proprietà si perde. Da un lato, guadagneremo in termini di prestazioni e capacità predittiva (tanto che oggi l'intelligenza artificiale è spesso sinonimo di "reti neurali"), ma dall'altro lato perderemo la trasparenza e l'intuibilità dei modelli lineari.
## Neurone artificiale: punto di partenza
![[Pasted image 20250321170726.png]]
Il punto di partenza delle reti neurali è il concetto di neurone artificiale, un'idea che abbiamo già introdotto quando abbiamo parlato dei separatori lineari e dell’algoritmo del percettrone.
Il neurone artificiale è ispirato alla struttura del neurone biologico, ma ne conserva solo l’aspetto più basilare. Il modello prevede l’assegnazione di pesi $w_{1}, w_{2}, \dots, w_{n}$ agli input $x_{1}, x_{2}, \dots, x_{n}$. La somma pesata[^1] di questi input viene confrontata con una soglia (o bias), ed infine applicata una funzione di attivazione.
La formulazione base del neurone artificiale è: $$y = \begin{cases} 1 \quad \text{se} \sum_{i = 1}^n w_{i}x_{i} > \text{soglia} \\ 0 \quad \text{altrimenti}
\end{cases}$$Questa struttura è proprio quella che abbiamo visto con l'algoritmo del percettrone
### Limitazioni del percettrone
Ricordiamo però che l’algoritmo del percettrone presenta delle limitazioni:
- Non riesce a convergere se i dati non sono linearmente separabili[^2].
- Ha una limitata espressività, poiché restituisce un output binario (0 o 1), il che rende il modello poco flessibile in molti scenari.
### Funzioni di attivazione: oltre la soglia
![[Pasted image 20250321172237.png]]
Per superare i limiti del percettrone, nelle reti neurali moderne la funzione soglia viene sostituita da funzioni di attivazione più avanzate. Ecco alcuni esempi:
1. **Sigmoide**$$\sigma(x) = \frac 1 {1 + e^{-x}}$$Output compreso tra 0 e 1.
2. **Tangente iperbolica** (**Tanh**) $$\tanh(x)  = \frac{e^x -e^{-x}}{e^x + e^{-x}}$$
3. **ReLU (Rectified linear unit)**$$\text{ReLU(x) = max(0, x)}$$Restituisce 0 se $x \leq 0$, altrimenti restituisce $x$
**Nota:** La ReLU non è un valore assoluto, poiché il valore assoluto di −3 è $3$, mentre la ReLU di $-3$ è 0. Essa è nulla per valori negativi e lineare per valori positivi.
### Perchè diversificare le funzioni di attivazione
L’utilizzo di diverse funzioni di attivazione serve ad aumentare l’espressività del modello. Una funzione soglia binaria limita l'output del neurone a due soli valori (0 o 1). Con funzioni come la sigmoide o la tangente iperbolica, invece, l'output diventa continuo e può essere meglio sfruttato nei modelli complessi.
Ad esempio:
- Con la **sigmoide**, l’output sarà sempre compreso tra 0 e 1.
- Con la **tangente iperbolica**, l’output varia tra -1 e 1.
- Con la **ReLU**, l’output sarà 0 per input negativi e $x$ stesso per input positivi.
#### Grafico delle funzioni di attivazione
Nel grafico:
- La **sigmoide** mostra un andamento "a S" tra 0 e 1.
- La **tangente iperbolica** è simile alla sigmoide ma centrata attorno a 0.
- La **ReLU** ha un andamento lineare solo per valori positivi di $x$
#### Leaky ReLU: variante della ReLU
Partendo dalla ReLU ($\text{ReLU(x) = max(0, x)}$), sappiamo che essa produce un output positivo per input positivi e restituisce 0 per input negativi. Tuttavia, esiste una variante chiamata **Leaky ReLU**. L'idea alla base di questa funzione è simile a quella della ReLU classica, ma con una differenza importante: invece di mappare i valori negativi a 0, la Leaky ReLU assegna ai valori negativi degli output positivi ma molto piccoli, in valore assoluto.
Formalmente: $$\text{Leaky ReLU(x)} = \begin{cases} 
x \quad \text{se} \quad x> 0 \\ \alpha x \quad \text{se} \quad x\leq 0
\end{cases} $$Dove $\alpha$ è un piccolo coefficiente positivo (come 0.001).
Questa piccola modifica viene introdotta principalmente per motivi tecnici, per evitare che durante l’addestramento alcuni neuroni restino bloccati senza mai attivarsi (problema noto come "dead neurons")[^4].
#### Dalla singola unità alla rete di neuroni
![[Pasted image 20250321173145.png]]
Finora ci siamo occupati di modelli costituiti da un singolo neurone (come nel caso del percettrone). Tuttavia, proprio come avviene nel cervello umano dove i neuroni operano in sinergia all’interno di reti complesse, anche nelle reti neurali artificiali i neuroni lavorano in gruppo e in modo gerarchico.
Questa struttura a più neuroni e più livelli è ciò che giustifica il termine **rete neurale**.
##### Architettura gerarchica
Nel percettrone classico avevamo un solo livello (o "layer") costituito da un neurone unico che elaborava direttamente l’input e produceva l’output. Nelle reti neurali invece, i neuroni sono distribuiti su più livelli, creando così una **gerarchia**. Ogni neurone appartiene a uno specifico livello (o layer) e si possono distinguere **tre tipologie principali di layer**:
#### Layer di input
- **Funzione**: ricevere i dati grezzi di ingresso.
- **Struttura**: ogni neurone riceve un valore $x_n$​ dell'input e lo elabora tramite i suoi pesi $w$ e la funzione di attivazione.
L'output generato dai neuroni di questo layer non è ancora l’output finale, ma viene trasmesso ai neuroni del livello successivo.
#### Hidden layer (layer nascosti)
- **Funzione**: elaborare ulteriormente l'informazione.
- **Caratteristica**: ogni neurone prende in ingresso l’output di tutti i neuroni del layer precedente.
Possono esistere più hidden layer, e ogni neurone esegue lo stesso processo: applica i propri pesi agli input ricevuti e calcola un output tramite una funzione di attivazione.
#### Layer di output
- **Funzione**: produrre il risultato finale del modello.
- **Nota**: il numero di neuroni presenti nel layer di output dipende dal compito specifico (task) della rete neurale.
Ad esempio:
- **Per una classificazione binaria**, avremo un solo neurone di output.
- **Per una classificazione multi-classe**, avremo tanti neuroni quanti sono le classi da distinguere.
#### Confronto col percettrone
Nel modello del percettrone:
- Esisteva **un solo livello** (input direttamente collegato all’output).
- L’output veniva prodotto da **un unico neurone**.
Nel caso delle reti neurali:
- Esistono **più livelli**.
- Ogni livello può avere **un numero arbitrario di neuroni**.
- L’output può essere generato da **uno o più neuroni**, a seconda del problema.
#### Schema di rete neurale
Ecco un diagramma concettuale che rappresenta l’architettura tipica di una rete neurale semplice:
![[Pasted image 20250321173840.png]]
#### Layer di input: vincoli e funzione
Il **layer di input** in una rete neurale è vincolato dalla struttura dei dati che stiamo gestendo. Non abbiamo libertà di scegliere arbitrariamente il numero di neuroni in questo livello: dobbiamo necessariamente avere tanti neuroni quanti sono gli attributi o le caratteristiche (features) presenti nei dati in input.
Per esempio:
- Se il nostro dataset ha **10 attributi**, il layer di input avrà **10 neuroni**, ognuno responsabile di gestire un attributo specifico[^5].
Ogni neurone del layer di input elabora il proprio attributo e poi trasmette il risultato al **layer successivo** della rete neurale.
#### Le rappresentazioni intermedie nei layer nascosti
Nel **layer successivo** (il primo layer nascosto) possiamo invece scegliere liberamente il numero di neuroni da utilizzare. Questo layer, insieme ai successivi, genera ciò che chiamiamo **rappresentazioni intermedie**. In pratica:
- Ogni layer nascosto produce una nuova rappresentazione dei dati.
- La rete "trasforma" i dati input passandoli da un layer all’altro, fino ad arrivare al layer di output che fornisce la predizione finale.
Queste rappresentazioni intermedie non sono predefinite da noi, ma vengono apprese automaticamente dalla rete durante l’addestramento, secondo il principio della **minimizzazione del rischio empirico**. In altre parole, la rete impara da sola quali trasformazioni effettuare sui dati al fine di ottimizzare il proprio comportamento rispetto al task assegnato (classificazione, regressione, ecc.).
#### Le trasformazioni apprese automaticamente
Un concetto chiave è che queste trasformazioni dei dati, layer dopo layer, non vengono progettate manualmente ma emergono automaticamente dal processo di addestramento[^6]. La rete neurale si specializza nel trovare **spazi rappresentazionali** più adatti a risolvere il problema specifico.
- Dall’input all’output, ogni layer intermedio ridefinisce la rappresentazione dei dati in funzione dell’obiettivo finale.
- Tuttavia, non abbiamo controllo diretto su come la rete rielabora i dati nei layer intermedi: questa è una caratteristica che distingue le reti neurali da modelli più interpretabili come la regressione lineare.
#### A cosa servono tutti questi layer
A questo punto sorge la domanda: **perché inserire tutti questi layer intermedi?**
La risposta risiede in un’importante proprietà matematica, conosciuta come **Universal Approximation Theorem**. Essa afferma che:
> Una rete neurale con almeno un layer nascosto (quindi tre layer complessivi, uno nascosto, uno di input e uno di output) può approssimare qualsiasi funzione continua, a patto che abbia un numero sufficientemente grande di neuroni.[^7]

In parole semplici, una rete a due layer può teoricamente apprendere qualsiasi funzione di classificazione o di regressione.
##### Problema della complessità
Nonostante questa proprietà teorica sia vera, c'è una limitazione pratica:
- Per approssimare funzioni molto complesse con una rete **a due livelli**, il numero di neuroni richiesto nei layer nascosti cresce **esponenzialmente**.
Questa crescita porta a reti troppo grandi e computazionalmente inefficienti.
### Intuizione dietro il deep learning
Per questa ragione, nella pratica moderna si preferisce utilizzare reti **più profonde**, ovvero con più di due layer nascosti ma con **meno neuroni per layer**. Questo approccio:
- Riduce la complessità computazionale su ciascun layer.
- Permette alla rete di "comprimere" la conoscenza in maniera più efficiente.
Questa è proprio l’essenza del termine **deep learning**: modelli "profondi" con molteplici layer nascosti.
#### Empiricità del deep learning
A differenza dei modelli lineari (come SVM o regressione lineare), le reti neurali profonde non hanno tutte quelle belle proprietà teoriche garantite dalla statistica classica. Molto del funzionamento delle reti profonde si basa su evidenze **empiriche**:
- È stato osservato che suddividere il numero totale di neuroni su **più layer** migliora l’efficienza e la capacità della rete di apprendere.
- L’intuizione è che la rete impari a organizzare la conoscenza in maniera **gerarchica**, creando una catena di trasformazioni via via più astratte.
#### Apprendimento gerarchico
Questa gerarchia è un punto chiave:
- Nei **primi layer**, la rete apprende concetti di basso livello.
- Nei **layer più profondi**, la rete costruisce concetti sempre più complessi.
Per esempio, nel caso delle immagini (esempio che vedremo in seguito):
- I primi layer possono riconoscere pattern semplici come bordi o contorni.
- I layer successivi combinano queste informazioni per riconoscere strutture più complesse come forme, oggetti e infine categorie specifiche.
##### Apprendimento automatico delle gerarchie nei layer
Un aspetto fondamentale delle reti neurali è che **l'organizzazione gerarchica delle informazioni** non viene imposta da noi, ma è appresa automaticamente dalla rete stessa durante l’addestramento.
Nel caso specifico delle immagini, ciò che accade è che:
- **Nei primi layer** la rete apprende concetti semplici come i colori o i pattern basilari presenti nell'immagine.
- **Nei layer più profondi**, invece, la rete apprende concetti complessi, come il riconoscimento di oggetti o la distinzione delle forme contenute nell'immagine.
In sintesi:
- **Layer iniziali** → concetti generali e semplici.
- **Layer profondi** → concetti specifici e strutturati.
Questo processo avviene in modo automatico, senza che noi forniamo alla rete alcuna indicazione su come strutturare tale apprendimento. La rete organizza spontaneamente i concetti su livelli differenti man mano che ottimizza la propria capacità predittiva.
##### Layer di output: adattamento al task
Un'altra importante differenza rispetto ai modelli tradizionali è che **il layer di output** nelle reti neurali può essere composto da più neuroni. Il numero di neuroni nel layer di output varia a seconda del compito (o task) che la rete deve affrontare.
Per esempio:
- **Per una classificazione binaria**, il layer di output avrà un solo neurone.
- **Per una classificazione multi-classe**, il numero di neuroni nel layer di output corrisponderà al numero di classi da distinguere.
- **Per un task di regressione**, il numero di neuroni dipenderà dalle variabili target che si vogliono prevedere.
##### Versatilità delle reti neurali
A differenza dei modelli lineari, dove abbiamo trattato modelli distinti per compiti specifici (es. regressione lineare per la regressione, regressione logistica per la classificazione binaria), le reti neurali hanno una struttura flessibile.
Con piccole modifiche nei **parametri finali**, come la funzione di attivazione e la funzione di loss, una rete neurale può essere adattata per affrontare vari tipi di problemi:
- Classificazione binaria
- Classificazione multi-classe
- Task di regressione
- Task più avanzati come la segmentazione o la predizione di sequenze
#### Funzione di Loss: come scegliere la corretta
La **funzione di loss** è l'elemento chiave che guida l’addestramento della rete neurale[^8]. Essa misura l’errore del modello rispetto al compito specifico e varia in base al tipo di problema affrontato.
Abbiamo già introdotto il concetto di loss parlando di rischio empirico: la funzione di loss ci fornisce una metrica per quantificare l'errore del modello durante il training.
A seconda del task, la scelta della loss sarà differente:
- Per la **regressione**, utilizziamo comunemente l’**errore quadratico medio (MSE)**, poiché non ci interessa solo sapere se la previsione è sbagliata, ma anche di quanto si discosta dal valore reale. $$\text{MSE} = \frac 1 n \sum_{i = 1}^n(y_{i}-\hat{y_{i}})^2$$
- Per la **classificazione binaria**, si usa la **binary cross-entropy**: $$\mathcal L_{\text{BCE}} = -\frac 1 n \sum_{i = 1}^n[y_{i} \log(\hat{y}_{i})+(1-y_{i})\log(1-\hat{y}_{i})]$$Questa è la stessa loss già incontrata nella **regressione logistica**.
#### Relazione tra funzione di attivazione e loss
![[Pasted image 20250322010312.png]]
La funzione di loss deve essere sempre **coerente** con:
- Il numero di neuroni del layer di output.
- La funzione di attivazione scelta per l’ultimo layer.
Ad esempio:
- **Classificazione binaria**: si usa una funzione di attivazione sigmoide nell’ultimo neurone di output + binary cross-entropy come loss.
- **Classificazione multi-classe**: si utilizza la funzione **softmax** sull’output + **categorical cross-entropy**.
- **Regressione**: si utilizza una funzione di attivazione lineare (o nessuna attivazione) + MSE come loss.
#### Caso specifico: rete neurale come regressione logistica
Un’osservazione interessante è che:
> Se costruiamo una rete neurale con solo due layer (input e output), un singolo neurone nell'output, una funzione sigmoide e la binary cross-entropy come loss, otteniamo esattamente lo stesso comportamento della **regressione logistica**.

Quindi, la regressione logistica può essere vista come un caso particolare di rete neurale estremamente semplice.
Questa osservazione sottolinea come le reti neurali siano **generalizzazioni flessibili** dei modelli classici:
- Basta cambiare **funzione di attivazione** e **funzione di loss** per adattare la rete a diversi tipi di task.
- La loro capacità di apprendere strutture gerarchiche e rappresentazioni intermedie automatiche è ciò che le rende potenti e versatili rispetto ai modelli tradizionali.
#### Rete neurale semplice e regressione logistica: connessione diretta
Consideriamo una rete neurale composta da:
- Un **layer di input**.
- Un **layer di output** con **un solo neurone**.
- Una **funzione di attivazione sigmoide** nel layer di output.
- Una **funzione di loss** detta **binary cross-entropy**.
Questa configurazione di rete è equivalente, da un punto di vista funzionale e matematico, al modello della **regressione logistica** che abbiamo già studiato. Pertanto, possiamo affermare che le reti neurali includono come casi particolari i modelli lineari tradizionali.
#### Verso un modello più potente: regressione logistica profonda
Sulla base di questa osservazione, possiamo ipotizzare un miglioramento. Se aggiungiamo uno o più **layer nascosti** (hidden layer) tra input e output, aumentiamo la **profondità della rete**. Questo modello può essere visto come una **regressione logistica potenziata**, o meglio, una **regressione logistica profonda**.
L’intuizione è che, grazie a questa profondità, la rete possa apprendere **rappresentazioni intermedie** più efficaci, migliorando così le prestazioni nella classificazione binaria rispetto alla regressione logistica semplice.
#### Classificazione multiclasse: generalizzazione del modello
Passiamo ora al caso della **classificazione multiclasse**, in cui dobbiamo distinguere tra **n classi diverse**. Per gestire questo scenario:
- Utilizziamo una **generalizzazione** della binary cross-entropy, chiamata **categorical cross-entropy**.
- Il **numero di neuroni nel layer di output** sarà pari a **n**, ovvero al numero di classi.
- La **funzione di attivazione** per il layer di output sarà la **softmax**, una generalizzazione della sigmoide per il caso multiclasse.
#### Funzione softmax
La funzione softmax trasforma un vettore di output grezzi (logits) in un **vettore di probabilità**, assegnando ad ogni neurone di output una probabilità associata a ciascuna classe. La formula della softmax per l’output $z_{i}$ del neurone i-esimo è: $$\text{softmax}(z_{i}) = \frac{e^{z_{i}}}{\sum_{j = 1}^n e^{z_{j}}}  \quad \forall i$$Questa funzione ha una proprietà fondamentale: $$\sum_{i = 1}^n \text{softmax}(z_{i}) = 1$$Ovvero, la **somma delle probabilità** è sempre **uguale a 1**.
#### Rappresentazione delle etichette: one hot encoding
Nel caso di classificazione multiclasse, le etichette $y$ non sono più valori binari 0 o 1, ma vengono rappresentate tramite **vettori one-hot**. Un vettore one-hot è un vettore di dimensione $n$ in cui:
- Tutte le componenti sono 0, **tranne una** che è 1[^9].
- La posizione del valore 1 indica la **classe corretta** a cui appartiene il dato.
Esempio per 3 classi:
- Classe 1 → $[1, 0, 0]$
- Classe 2 → $[0,1,0]$
- Classe 3 → $[0,0,1]$
#### Output della rete: interpretazione
L’output di una rete neurale per la classificazione multiclasse sarà un vettore di dimensione $n$, prodotto dai $n$ neuroni dell’ultimo layer. Ogni componente rappresenta la **probabilità** che il dato in input appartenga alla rispettiva classe.
Esempio:  
Supponiamo che la rete abbia 3 neuroni in output e, dato in input un punto $x$, restituisca il seguente vettore: $$[0.1, 0.7, 0.2]$$Interpretazione: 
- Probabilità che $x$ appartenga alla **classe 1**: 0.1
- Probabilità per la **classe 2**: 0.7
- Probabilità per la **classe 3**: 0.2
Essendo una distribuzione di probabilità, la **somma dei valori** deve essere **esattamente 1**. Questo garantisce che il dato venga assegnato ad una sola classe tra quelle disponibili, con la probabilità massima.
#### Osservazione finale: flessibilità delle reti neurali
Questa analisi ci permette di osservare che:
1. Le reti neurali **generalizzano** i modelli lineari, potendoli replicare e superare.
2. Aggiungendo profondità, le reti possono apprendere rappresentazioni più complesse, migliorando la classificazione.
3. La **combinazione di funzione di attivazione e loss** è cruciale per adattare la rete a diversi tipi di task (binario, multiclasse, regressione).
#### Softmax e proprietà di normalizzazione 
La **funzione softmax**, applicata all’output dell’ultimo layer di una rete neurale, garantisce che la somma delle probabilità prodotte sia sempre pari a 1. Questo è ciò che consente di interpretare l’output come una distribuzione di probabilità tra le classi in una **classificazione multiclasse**.
Tuttavia, possono verificarsi situazioni in cui l’output restituisce valori uguali o prossimi tra loro, come ad esempio: $$[0.5, 0.5, 0]$$Questa è una situazione di **indecisione** da parte del modello, analoga a quella che accade in una separazione lineare quando un punto si trova esattamente sul margine del classificatore.
#### Addestramento della rete: collegamento coi dati
La rete apprende queste distribuzioni tramite il **processo di addestramento**:
- Durante il training, forniamo un insieme di dati di input $X$ e le relative etichette $Y$.
- Per ogni esempio $x_{i}$ sappiamo a quale classe appartiene
Per la classificazione multiclasse, le etichette $Y$ vengono codificate con **vettori one-hot**, come già discusso: $$[0, 1, 0]$$indica che il dato appartiene alla **seconda classe**.
##### Sigmoide su output multiclasse: quando ha senso?
Un collega ha chiesto se è possibile usare la **sigmoide** anche quando l’output ha più neuroni, come in una classificazione multiclasse. La risposta è sì, ma con un'importante distinzione:
- Se usiamo **sigmoidi** su ciascun neurone in un output di dimensione $n$, otterremo valori compresi tra 0 e 1 per ogni neurone **senza** che la somma complessiva faccia 1 (come accade invece con softmax).
Questa configurazione è tipica di un’altra famiglia di problemi: la **classificazione multilabel**.
##### Classificazione multilabel
A differenza della classificazione multiclasse (dove ogni dato appartiene ad una sola classe), nella **multilabel**:
- Un singolo dato può appartenere contemporaneamente a più classi.
Esempio di output multilabel: $$[0.8, 0.7, 0.2]$$In questo caso, potremmo decidere di utilizzare una soglia (es. 0.5) per stabilire che il dato appartiene alla **prima** e alla **seconda classe**, ma non alla terza.
Questa strategia è adatta quando le classi **non sono mutualmente esclusive**, come ad esempio nel caso in cui vogliamo etichettare un'immagine sia come "outdoor" che come "giorno".
#### Reti neurali per la regressione
Quando il nostro task non è più classificatorio ma di **regressione**, cambiano sia le funzioni di attivazione sia la struttura del layer di output:
- Solitamente, il layer di output avrà **un solo neurone** e **nessuna funzione di attivazione** (o una funzione lineare): $$f(x) = x$$
- Questo perchè in un problema di regressione vogliamo che l'output della rete possa assumere valori in tutto $\mathbb R$
Tuttavia, ci sono delle eccezioni:
- Se sappiamo che la variabile da predire è sempre positiva (ad esempio il **peso** di una persona in base all’altezza), possiamo usare **ReLU** sull’ultimo neurone per forzare l’output ad essere $\geq 0$: $$\text{ReLU}(x) = \max(0, x)$$
#### Regressione multivariata
In alcuni casi, la rete potrebbe dover prevedere **più di una variabile target** contemporaneamente (es. altezza e peso insieme). In questo scenario:
- Il layer di output avrà più neuroni, uno per ogni variabile da prevedere.
- Potremmo comunque scegliere tra una funzione di attivazione **lineare** o **ReLU** a seconda del dominio delle variabili.
La scelta della funzione di attivazione e della struttura dell’output dipende dal task:
- **Softmax + categorical cross-entropy** → classificazione multiclasse.
- **Sigmoidi indipendenti + binary cross-entropy** → classificazione multilabel.
- **Attivazione lineare o ReLU + MSE** → regressione.
### Bias: analogo del termine intercetta
Riprendendo il concetto già visto nei modelli lineari, anche nei neuroni artificiali, oltre alla somma pesata degli input, è presente un ulteriore termine chiamato **bias**. Questo termine:
- È analogo al termine $b$ che avevamo già incontrato nella regressione lineare e nella regressione logistica.
- Viene aggiunto alla somma dei pesi e degli input prima di applicare la funzione di attivazione del neurone.
In altre parole, l’input effettivo che un neurone passa alla sua funzione di attivazione non è solo $\sum w_{i}x_{i}$, ma: $$z = \sum_{i = 1}^n w_{i}x_{i} + b$$Il bias consente al neurone di avere una maggiore flessibilità nello "spostare" la funzione di attivazione lungo l’asse delle ascisse, migliorando la capacità di adattamento del modello.
#### Struttura parametrica di una rete neurale
Ora che conosciamo i componenti fondamentali dei neuroni, ci chiediamo:  
**Come possiamo addestrare una rete neurale per trovare l'ipotesi migliore, ossia quella che riduce al minimo l’errore sul nostro task?**
Per rispondere, dobbiamo prima comprendere come è strutturata matematicamente la rete.
Ogni rete neurale implementa una funzione complessa che mappa gli input $X$ sull'output $Y$ tramite una catena di trasformazioni
#### Dipendenza dai pesi e dai bias
Questa funzione complessiva
- Dipende da tutti i **pesi** $W$ e dai **bias** $b$ distribuiti su tutti i neuroni della rete
- Analogamente a quanto visto nei modelli lineari (dove cercavamo $w$ e $b$ per definire l'iperpiano di separazione), anche qui i parametri chiave sono proprio i **pesi** e i **bias**.
##### Differenza rispetto a modelli lineari
Nei modelli lineari avevamo un **unico set di** $w$ e $b$ 
Nelle reti neurali, invece, abbiamo **molti più parametri**, poiché ogni neurone in ogni layer ha i suoi pesi e il suo bias.
#### Propagazione dell'input nei layer
![[Pasted image 20250322011901.png]]
Vediamo ora come si propaga l’input $x$ attraverso una rete neurale composta da **tre layer** (oltre all'input):
1. **Primo layer**:
	1. Applichiamo i pesi $w^{(1)}$ e i bias $b^{(1)}$ agli input $x$
	2. Il risultato viene passato attraverso una funzione di attivazione $f$: $$h^{(1)} = f(w^{(1)}x + b^{(1)})$$
2. **Secondo Layer**
	1. Prendiamo l'output del primo layer $h^{(1)}$ e lo trasformiamo con i pesi $w^{(2)}$ e i bias $b^{(2)}$, poi applichiamo nuovamente una funzione di attivazione: $$h^{(2)} = f(W^{(2)}h^{(1)} + b^{(2)})$$
3. **Terzo Layer (Output):**
    - Infine, ripetiamo lo stesso processo per il terzo layer, ottenendo l’output finale della rete: $$y = f(W^{(3)}h^{(2)} + b^{(3)})$$
##### Nota sulle funzioni di attivazione
In questa scrittura ho indicato con la stessa lettera $f$ la funzione di attivazione, ma:
- Ogni layer può utilizzare **funzioni di attivazione diverse** (es. ReLU nel primo layer, sigmoide nell'output).
- La scelta della funzione di attivazione dipende dal compito da risolvere e dalle caratteristiche dei dati.
##### Funzione complessiva della rete: composizione di funzione
Nel complesso, la rete neurale realizza una **funzione composta**, dove:
- L’output di un layer è l’input del successivo.
- La funzione globale $H(X)$ può essere espressa come una **composizione di più trasformazioni**: $$H(X) = f^{(3)} ∘ f^{(2)} ∘ f^{(1)} (X)$$
Questa struttura a più livelli conferisce alla rete neurale una **notevole capacità espressiva**, molto superiore ai modelli lineari semplici, proprio perché ogni livello aggiunge una trasformazione non lineare dei dati.
#### Perdita di interpretabilità nelle reti neurali
Dall’esempio precedente si comprende perché, nelle reti neurali profonde, perdiamo la proprietà di **interpretabilità** tipica dei modelli lineari.
Nel caso dei **modelli lineari**, infatti:
- I pesi $w$ e $b$ definivano chiaramente un **iperpiano di separazione**.
- In uno spazio bidimensionale (ad esempio $\mathbb R^2$) riuscivamo a interpretare visivamente, conoscendo $w$ e $b$, su quale lato dell'iperpiano trovava un punto $x$ e quindi determinare direttamente la classificazione.
Inoltre:
- Ogni peso $w_{i}$, ci diceva l'importanza specifica di ogni attributo, nonché la direzione della relazione (positiva o negativa)
Con le reti neurali, questa **leggibilità** viene meno:
- La complessità della funzione composta da molteplici layer e da molteplici parametri fa sì che i pesi non siano più **direttamente interpretabili**.
Non possiamo più dedurre, a colpo d’occhio, quale variabile stia influenzando l’output e in quale misura.
#### Reti neurali: più potenza, meno trasparenza
La **gerarchia** delle reti neurali migliora notevolmente le prestazioni (come vedremo nelle esercitazioni), ma a discapito della trasparenza:
- Otteniamo ipotesi molto efficaci ma **illeggibili**.
- Non siamo più in grado di comprendere facilmente come avviene la classificazione.
##### Perdità della convessità
Un’altra proprietà che perdiamo rispetto ai modelli lineari è quella della **convessità**.
- Nei modelli lineari, la funzione di loss era **convessa**, con un solo minimo globale.
- La **discesa del gradiente** ci garantiva la convergenza a tale minimo globale in modo affidabile.
Nelle reti neurali, invece:
- Le funzioni di loss sono **non convesse**.
- La presenza di **molteplici minimi locali** implica che l’algoritmo di discesa del gradiente potrebbe fermarsi in un minimo locale sub-ottimale.
##### Come procedere, strategia con le epoche
Nonostante la perdita della convessità, continuiamo ad utilizzare la **discesa del gradiente**.
In particolare:
- L'algoritmo procede per un certo numero di **epoche** (iterations), ossia ripetizioni complete sul training set.
- Anche se potremmo fermarci in un **minimo locale**, spesso questo fornisce comunque una soluzione accettabile.
### Discesa del gradiente stocastica (SGD)
![[Pasted image 20250322012226.png]]
Nel caso delle reti neurali, utilizziamo una variante della discesa classica:
- Non calcoliamo il gradiente sull’intero training set contemporaneamente.
- Dividiamo il training set in **batch**, ovvero sottoinsiemi di dati.
Per ogni **batch**:
- Eseguiamo un aggiornamento dei pesi sulla base solo di quella porzione di dati, rendendo il processo più efficiente.
#### Formalizzazione del processo
La funzione di loss resta la stessa nella forma generale: $$\mathcal L = \sum_{i = 1}^n L(h_{w}(x_{i}), y_{i})$$Dove:
- $h_{w}$ è l'ipotesi della rete parametrizzata dai pesi $w$
- $L$ è la funzione di loss scelta per il problema.
#### Inizializzazione dei pesi
Come già osservato nella discesa del gradiente classica:
- I pesi iniziali $w_{0}$ vengono assegnati **casualmente**
- L’inizializzazione assume ancora più importanza nelle reti neurali poiché la funzione non è convessa:
    - Un’inizializzazione "sfortunata" potrebbe portare l’algoritmo a convergere rapidamente a un minimo locale non desiderato.
    - Un’inizializzazione "buona" può invece aumentare la probabilità di raggiungere un minimo locale migliore.
### Inizializzazione e batch nei modelli neurali
Nella pratica reale, selezionare **un punto di partenza ottimale** per i pesi di una rete neurale è praticamente impossibile. Per questo motivo, i pesi iniziali $w_{0}$ vengono scelti **casualmente**. Esistono strategie per rendere questa inizializzazione casuale più "intelligente" (come l'inizializzazione Xavier o He), ma l’approccio rimane comunque **stocastico**. 
#### Processo di addestramento: epoche e batch
Una volta inizializzati i pesi, si avvia l’addestramento della rete:
- Ogni iterazione completa sul training set viene chiamata **epoca**.
- Il training set viene suddiviso in **batch**, ovvero sottoinsiemi disgiunti di dati.
Per ogni batch:
- Viene effettuato un aggiornamento dei pesi.
Il numero di batch è determinato dalla scelta della **batch size**, che rappresenta quanti esempi vengono elaborati in ogni sottoinsieme.
#### Formulazione dell'aggiornamento dei pesi
L’aggiornamento dei pesi dopo ogni batch segue la classica regola della discesa di gradiente, ma applicata solo ai dati contenuti nel batch. Formalmente: $$w^{(t + 1)} = w^{(t)} - \eta \cdot \nabla_{w} \mathcal L_{\text{batch}}$$Dove:
- $\eta$ è il **learning rate**
- $\nabla_{w} \mathcal L_{\text{batch}}$ è il gradiente calcolato solo sui punti del batch attuale.
Rispetto alla discesa di gradiente classica:
- Qui la **somma** del gradiente viene eseguita solo sul batch corrente e non sull'intero training set $S$.
- La media viene quindi normalizzata sulla dimensione del batch (batch size) anziché sull’intero dataset.
#### Perchè utilizzare i batch
L’uso dei batch ha vantaggi sia **computazionali** che **pratici**:
- Aggiornare i pesi dopo aver visto l'intero dataset (batch size = dimensione del training set) sarebbe equivalente alla discesa classica su tutti i dati.
- Tuttavia, aggiornare i pesi **più frequentemente**, batch dopo batch, introduce una certa variabilità stocastica utile a "saltare" da minimi locali non ottimali.
- Questo approccio è anche legato al concetto di **stochastic gradient descent (SGD)**, che favorisce una maggiore "agilità" nell’aggiornamento dei parametri.
Infatti:
- Aggiornare i pesi solo alla fine di ogni epoca, dopo aver processato l’intero dataset, può causare **passi troppo ampi**, rischiando di saltare buoni minimi locali.
- Usando invece batch più piccoli, le oscillazioni del gradiente diventano simili a quelle di un learning rate più contenuto.
##### Batch size come iperparametro
La **batch size** è un **iperparametro** importante, scelto a priori:
- Batch troppo piccoli possono rendere l’ottimizzazione instabile.
- Batch troppo grandi possono rallentare l’apprendimento e rendere l’ottimizzazione simile alla discesa classica.
Spesso si scelgono batch size tra 32 e 512 elementi, ma dipende dalla rete e dalla disponibilità di risorse computazionali.
##### Problema della complessità del gradiente
Il calcolo del gradiente nelle reti neurali è più complesso rispetto ai modelli lineari per due motivi principali:
1. **Numero di parametri**:
    - Ogni neurone ha un proprio vettore di pesi $w$ e un bias $b$
    - Se la rete ha molti layer e molti neuroni per layer, i parametri da aggiornare diventano molto numerosi.
2. **Struttura della funzione di loss**:
	- La funzione di loss da derivare è composta e gerarchica, poiché l'output della rete è una **composizione di funzioni di attivazione** e trasformazioni lineari (pesi + bias) attraverso i diversi layer.
#### Verso il calcolo del gradiente nella rete
Per calcolare il **gradiente complessivo** della funzione di loss rispetto a tutti i parametri della rete:
- Dobbiamo derivare rispetto a ogni peso $w$ e ogni bias $b$ in ciascun layer.
- La procedura che useremo per eseguire questo calcolo, strato dopo strato, è la **backpropagation**, che vedremo più nel dettaglio successivamente.
Il processo quindi è:
1. Inizializziamo i pesi in modo casuale.
2. Dividiamo il training set in batch.
3. Per ogni batch:
    - Calcoliamo il gradiente della loss rispetto ai pesi.
    - Aggiorniamo i pesi sulla base di questo gradiente.
4. Ripetiamo il processo per un numero definito di **epoche**.
#### Calcolo del gradiente di una rete
Supponiamo di voler calcolare il **gradiente dell’errore quadratico medio** (MSE) per una rete neurale multilivello come quella che abbiamo descritto nei passaggi precedenti. La funzione della rete sarà composta, come visto, da più layer e da funzioni di attivazione concatenate tra loro.
Se applichiamo l’MSE, avremo qualcosa del tipo: $$\mathcal L = \frac 1 n \sum_{i = 1}^n (y_{i} - \hat{y}_{i})^2$$Dove $\hat{y}_{i}$ è l'output della rete neurale per l'input $x_{i}$
Ora il problema è: **come derivare questa funzione rispetto a tutti i pesi e bias** della rete?
#### Funzione composte e regola della catena
![[Pasted image 20250322012923.png]]
Il nodo centrale è che la rete neurale implementa una **composizione di funzioni**:
- Ogni layer applica una funzione di attivazione al risultato di una trasformazione lineare (pesi + bias).
- Di conseguenza, la funzione complessiva può essere scritta come: $$f = f^{(n)} ∘ f^{(n-1)} ∘ \dots ∘ f^{(1)}(x) $$
Per derivare questa funzione composta, useremo la **regola della catena** (o "chain rule"), concetto fondamentale di analisi matematica.
##### Chain rule
Se abbiamo: $$h(x) = f(g(x))$$La derivata di $h$ rispetto a $x$ è: $$h'(x) = f'(g(x)) \cdot g'(x)$$Nelle reti neurali, però, abbiamo **tante funzioni annidate**, quindi dobbiamo applicare la regola della catena **più volte**, uno strato alla volta, partendo dall’output e andando a ritroso.
### Backpropagation: derivare a ritroso
Questa procedura si chiama **backpropagation** e permette di calcolare efficientemente il gradiente della funzione di loss rispetto a tutti i pesi e bias della rete.
#### Flusso di backpropagation
- **Forward Pass**:
    - Eseguiamo la rete "in avanti": prendiamo l’input $x$ e calcoliamo l’output $\hat{y}$​ della rete.
    - Calcoliamo quindi l’errore rispetto al target $y$ utilizzando la loss (es. MSE).
- **Backward Pass**:
    - A partire dall’ultimo layer (l’output), calcoliamo le derivate della loss rispetto ai pesi del layer di output.
    - L’informazione sull’errore viene poi **propagata a ritroso**, layer dopo layer, aggiornando i pesi di ciascun layer basandosi sulle derivate locali.
#### Backpropagation nei layer
![[Pasted image 20250322013026.png]]
Per ogni layer:
- Calcoliamo la derivata locale della funzione di attivazione e la moltiplichiamo per la derivata già accumulata dagli strati successivi (grazie alla chain rule).
L’operazione continua a **propagarsi indietro**, fino a raggiungere i layer iniziali.
Quindi in:
- **Output layer**: calcoliamo $\frac{\partial C } {\partial w}$ direttamente sull'output
- **Hidden Layer**: la derivata dell’errore rispetto ai pesi e bias dipende sia dalla derivata locale che da quella propagata dall’output.
#### Perchè si chiama backpropagation
Il termine **backpropagation** deriva dal fatto che:
- L’errore calcolato sull’output viene "riportato indietro" attraverso tutti i layer della rete.
- Ad ogni passaggio, calcoliamo i contributi specifici dei singoli neuroni per il gradiente complessivo.
#### Implementazione su batch
Nel nostro caso stiamo lavorando su un **batch** (una porzione del training set):
- Per ogni batch, eseguiamo **forward pass**, **calcolo dell’errore**, e **backpropagation**.
- Ogni batch contribuisce all’aggiornamento incrementale dei pesi della rete.
##### Concetto operativo
1. Input batch → Output della rete.
2. Calcolo dell’errore (es. MSE).
3. Backpropagation → calcolo dei gradienti layer per layer.
4. Aggiornamento dei pesi su quel batch.
#### Funzioni composte e backpropagation
Un concetto fondamentale da ricordare è che le funzioni ipotetiche generate da una rete neurale sono **funzioni composte**. Ciò significa che per calcolare il gradiente necessario all’aggiornamento dei pesi dobbiamo applicare la **regola della catena**, proprio perché:
- Ogni neurone di ogni layer rappresenta una funzione che si compone con quelle degli altri layer.
##### Come si applica la regola della catena
Il procedimento è il seguente:
1. Si prende un **batch** di dati.
2. Si calcola l’**errore** sul batch.
3. Si calcola la derivata della loss **rispetto ai pesi dell’ultimo layer**.
4. Si propaga la derivata **all’indietro**, layer dopo layer.
Questo processo costituisce la **backpropagation**, dove:
- Si calcolano le derivate partendo dall’output e procedendo a ritroso.
- Si aggiornano progressivamente i pesi di ogni layer.
## Generalizzazione: reti convoluzionali
Ora passiamo ad una generalizzazione delle reti neurali: le **reti convoluzionali** (o CNN - Convolutional Neural Networks).  
Finora abbiamo parlato di **reti dense** (o fully connected), in cui ogni neurone di un layer è connesso a tutti i neuroni del layer successivo.
Con le CNN, invece:
- Questa connessione completa non esiste più: i neuroni sono collegati solo ad una parte locale dell’input.
- Le CNN sono **specializzate nell’elaborazione di immagini** e sfruttano concetti provenienti dalla **computer vision**, come **filtri** e **convoluzione**.
### Filtri nella computer vision
Un **filtro** (o kernel) è una piccola matrice che:
- Viene applicata ad una porzione locale di un’immagine.
- Elabora l’informazione dei pixel vicini.

Esempi di filtri classici:
- Filtri per il rilevamento dei contorni.
- Filtri per sfocatura (blur).
- Filtri per la rilevazione di bordi (edge detection).

In pratica:
- Si applica il **prodotto punto a punto** tra i valori del filtro e il vicinato del pixel (es. una finestra $3 \times 3$).
- Poi si calcola la **somma** di questi prodotti per ottenere il valore del pixel di output.
#### Operazione di convoluzione
Questa operazione di **prodotto e somma** viene ripetuta scorrendo il filtro **pixel per pixel** sull’intera immagine:
- Ogni posizione del filtro produce un valore nell’immagine di output.
- Il risultato finale è una **mappa** o **immagine trasformata**.
#### Problema ai bordi: padding
Quando il filtro viene applicato ai **pixel sul bordo** dell’immagine:
- Parte del filtro può "uscire" dall’immagine poiché non ci sono abbastanza pixel vicini.
Per risolvere:
- Si aggiungono pixel artificiali attorno all’immagine originale (operazione detta **padding**).
- Il padding può essere fatto, ad esempio, con valori zero oppure replicando i bordi.
Nelle reti convoluzionali:
- L’idea della computer vision classica (un filtro per ogni compito) viene **automatizzata**.
- Non dobbiamo più scegliere noi i filtri: la rete **apprende automaticamente** i valori dei filtri durante l’addestramento.
In altre parole:
- Le CNN "imparano" quali pattern rilevare (bordi, forme, texture) in funzione del compito da svolgere.
#### Addestramento dei filintri nelle reti convoluzionali
Nelle **reti convoluzionali** (CNN) l'idea fondamentale è che non saremo noi a stabilire i valori nei filtri, ma, durante l'addestramento, **sarò la rete stessa ad apprendere automaticamente** i filtri da utilizzare. 
Noi definiremo quindi solo la **dimensione** dei filtri e altri **parametri strutturali**della rete. 
Inoltre, i valori dei filtri (i numeri che li compongono), diventeranno a tutti gli effetti i **pesi da ottimizzare** tramite l'algoritmo di **backpropagation**.
Possiamo quindi dire che la rete apprende da sola **quali filtri** sono più adatti al compito, imparando quali pattern rilevare nell’immagine.
##### Apprendere e scegliere i filtri
In un approccio tradizionale alla computer vision, avremmo progettato manualmente i filtri:
- Un filtro specifico per la rilevazione dei bordi.
- Un altro per la sfocatura.
- E così via.
Con le CNN:
- Usiamo il concetto di **filtro** ma **non definiamo a priori** quali filtri applicare.
- I **valori** all’interno dei filtri (kernel) verranno **addestrati** esattamente come i pesi in una rete fully connected.
Notiamo come si possa risalire ai filtri appresi: una volta che la rete è stata addestrata possiamo infatti "guardare" i filtri appresi per **visualizzarne i valori**Questo è quindi utile per comprendere **quali caratteristiche visive** la rete sta cercando di catturare a ciascun livello.
La vera interpretazione non riguarda solo il filtro in sé, quanto più:
- **Come i filtri appresi trasformano l’immagine** nei diversi layer della rete.
- Le immagini che otteniamo come output dalle convoluzioni ai vari livelli vengono chiamate **feature maps** o **activation maps**.
##### Feature Maps
Le **feature maps** rappresentano:
- Le trasformazioni progressive che i filtri operano sull’immagine originale.
- Ogni layer trasforma l’immagine mettendo in evidenza determinati pattern o strutture:
    - Nei primi layer si evidenziano **pattern semplici** (es. bordi, texture).
    - Nei layer più profondi si evidenziano **pattern complessi** (es. sagome, oggetti riconoscibili).
In sostanza:
- Non ci interessa solo il filtro in quanto matrice numerica, ma soprattutto **l’effetto che quel filtro ha sull’immagine**.
Questo è importante perchè ci permette di capire **quali aree** dell'immagine vengono attivate dai diversi layer, oltre che analizzare il **comportamento della rete** e la sua strategia di estrazione dei pattern rilevanti.

[^1]: La somma pesata è la funzione che viene normalmente utilizzata, anche se è possibile tenere conto di una generica funzione $f(x, \dots, x_{n})$

[^2]: Questo proprio perchè se l'operazione non riesce a distinguere efficacemente le etichette dei punti è impossibile trovare un discriminante che permetta di classificarli

[^4]: Difatti, la ReLU si usa quando l'intervallo risulta essere positivo, o si vogliono escludere i valori negativi

[^5]: Ovviamente non l'attributo da classificare

[^6]: Si costruisce la rete, si immettono gli input e si aspetta il tuning del modello

[^7]: Si spiega perchè, sommando un numero $n$ di valori reali (derivanti dal prodotto scalare del vettore pesi e dei punti $\langle w, x \rangle$) si otterrà sempre il valore desiderato.

[^8]: Dato che modifica i pesi in base al suo valore

[^9]: Quella che rappresenta la classe di appartenenza; questo serve proprio per evitare un bias verso un'etichetta che sarebbe invece rappresentata tramite valore ordinale (1, 2, 3, ..., n)
