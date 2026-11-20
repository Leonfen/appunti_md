# Reti generative
Le reti generative sono modelli di intelligenza artificiale progettati per generare nuovi dati che siano simili a quelli su cui sono state addestrate. Il loro obiettivo principale è creare contenuti originali, come immagini o testi, a partire da un insieme di dati di riferimento[^1].
## Obiettivi delle reti generative
Quando parliamo di reti generative, ci poniamo alcune domande fondamentali: quali sono gli obiettivi che vogliamo far perseguire a questi modelli? Abbiamo già affrontato concetti come la classificazione e il riconoscimento, ma il focus delle reti generative è la produzione di nuovi dati. Il loro scopo è, infatti, quello di creare materiale innovativo, come testi e immagini, in modo autonomo.
L’importanza di questi modelli risiede nel loro utilizzo in diversi campi di ricerca, dalla generazione di contenuti digitali alla sintesi di nuovi materiali. Le reti generative sono strumenti potenti che permettono di sviluppare applicazioni avanzate in vari settori, dalla creatività artificiale fino alla scienza dei dati.
## Struttura delle reti generative
Una caratteristica fondamentale delle reti generative è la loro struttura, che si distingue dalle classiche reti neurali per alcuni elementi chiave. In particolare, queste reti presentano una suddivisione in tre livelli principali:
- **Layer di input ($D_{in}$)**: riceve i dati iniziali
- **Spazio latente** ($Z$): rappresenta un livello intermedio con una dimensione inferiore rispetto l'input
- **Layer di output ($D_{out}$)**: restituisce i gati generati, con la stessa dimensione dell'input[^2].
La peculiarità delle reti generative non risiede tanto nella natura dei layer, quanto nella loro funzione. In particolare, il passaggio attraverso lo spazio latente permette di apprendere una rappresentazione compressa e strutturata dei dati.
### Autoencoder e compressione dei dati
Un esempio di rete generativa particolarmente noto è l’autoencoder. Questo modello è stato inizialmente utilizzato per la rilevazione di anomalie nei dati. L’idea di base è che la rete riesca a ricostruire con maggiore precisione i dati più comuni nel dataset, mentre incontrerà maggiori difficoltà con gli elementi rari o anomali.
Durante l’addestramento, l’autoencoder impara una mappatura dallo spazio originale a uno spazio latente di dimensione ridotta. Questo processo di riduzione dimensionale è simile al Principal Component Analysis (PCA), ma con la differenza che le operazioni eseguite dall’autoencoder possono includere non linearità, permettendo una rappresentazione più efficace e flessibile rispetto al PCA tradizionale.
Matematicamente, l’autoencoder può essere descritto da due funzioni principali: 
1. **Codifica**: $Z = f(D_{in})$[^3]
2. **Decodifica**: $D_{out} = g(Z)$[^4]
Dove $f$ e $g$ sono funzioni apprese dalla rete neurale che trasformano i dati dallo spazio originale allo spazio latente e viceversa.
### Modelli generativi avanzati: variational autoencoder (VAE)
![[Pasted image 20250330125702.png]]
Uno dei modelli generativi più avanzati è il Variational Autoencoder (VAE). A differenza degli autoencoder tradizionali, i VAE impongono una struttura probabilistica allo spazio latente, garantendo che le rappresentazioni apprese siano continue e semanticamente significative.
L’idea alla base dei VAE è quella di modellare lo spazio latente come una distribuzione di probabilità, piuttosto che come un insieme di punti discreti. Questo significa che, invece di ottenere una singola rappresentazione per ogni dato di input, il modello genera una distribuzione di possibili rappresentazioni.
Matematicamente, il VAE cerca di ottimizzare la funzione di perdita composta da due termini: $$\mathcal L = \mathbb E_{q(Z|D_{in})}[\log p(D_{in}|Z)]-D_{KL}(q(Z|D_{in}))||p(Z))$$Dove:
- Il primo termine misura la qualità della ricostruzione dei dati.
- Il secondo termine (divergenza di Kullback-Leibler) penalizza le deviazioni della distribuzione latente dalla distribuzione desiderata.
Questa tecnica consente ai modelli generativi di creare dati più realistici e coerenti, migliorando la qualità delle generazioni rispetto agli autoencoder tradizionali.
### Rappresentazione latente e organizzazione dello spazio nei modelli generativi
I modelli generativi avanzati, come i **Variational Autoencoder (VAE)**, sono progettati per apprendere rappresentazioni intermedie dei dati, consentendo la generazione di nuovi esempi realistici. Il concetto chiave dietro questi modelli è la **trasformazione dello spazio dei dati**, che permette di organizzare le informazioni in modo continuo e strutturato.
#### Dalla trasformazione alla rappresentazione intermedia
Quando applichiamo una trasformazione a un dato di input, desideriamo ottenere una rappresentazione intermedia significativa. L'idea è che un punto nello spazio latente rappresenti una sintesi delle informazioni più rilevanti dei dati originali. Tuttavia, questa proprietà non è garantita automaticamente nei modelli standard: se prendiamo un punto nello spazio latente e lo manipoliamo, potremmo ottenere un dato d'uscita che non ha alcun significato rispetto alla distribuzione originale.
L'obiettivo di un modello generativo è quindi **creare una rappresentazione continua** nello spazio latente, in modo che la generazione di nuovi dati risulti coerente. Questo significa che, partendo da una distribuzione iniziale (come una distribuzione Gaussiana), il modello impara a trasformarla in modo che rappresenti efficacemente i dati originali, garantendo una certa struttura interna. 
Matematicamente, il modello cerca di approssimare la distribuzione latente $p(Z)$ in modo tale che la distribuzione condizionata dei dati, $p(X|Z)$, generi nuovi esempi simili a quelli di partenza.
#### Addestramento del modello e la generazione di nuovi dati
Durante l’addestramento, il modello impara a codificare i dati in un **spazio latente strutturato**. Questo significa che i punti dello spazio latente non corrispondono direttamente ai dati originali, ma possono essere utilizzati per generare nuovi esempi che condividono caratteristiche con quelli di partenza.
Se scegliamo un punto nello spazio latente e lo decodifichiamo, otterremo un dato d'uscita coerente con la distribuzione dei dati di addestramento, anche se non identico a nessun esempio specifico del dataset. Questo consente di creare nuovi dati che **seguono lo schema della distribuzione originale**, pur non essendo una copia diretta degli esempi visti in fase di training.
Per ottenere questa proprietà, il modello cerca di minimizzare la **divergenza di Kullback-Leibler (KL)** tra la distribuzione latente appresa e una distribuzione di riferimento (ad esempio, una Gaussiana standard). La funzione di perdita utilizzata nel **VAE** è la seguente: $$\mathcal L = \mathbb E_{q(Z|D_{in})}[\log p(D_{in}|Z)]-D_{KL}(q(Z|D_{in}))||p(Z))$$Dove:
- Il primo termine misura la qualità della ricostruzione.
- Il secondo termine impone una struttura regolare allo spazio latente.
Questa regolarizzazione garantisce che lo spazio latente sia **continuo e organizzato**, permettendo una transizione fluida tra diverse classi di dati.
#### Organizzazione dello spazio latente e transizione tra classi
![[Pasted image 20250330130700.png]]
Uno degli aspetti più affascinanti dei modelli generativi è la loro capacità di **organizzare autonomamente lo spazio latente**. Senza fornire esplicitamente informazioni sulle classi dei dati, il modello riesce a suddividere lo spazio latente in regioni che corrispondono a diverse categorie.
Se consideriamo un dataset di cifre scritte a mano (come **MNIST**), possiamo visualizzare come il modello organizza lo spazio latente in una griglia continua. Ad esempio, il modello può allocare una regione per le cifre "3", un'altra per i "7", e un’altra ancora per i "9".
Osserviamo alcune proprietà interessanti:
- I numeri simili (come il "7" e l'"8") tendono ad essere vicini nello spazio latente.
- Esiste una **transizione fluida** tra una classe e l’altra. Per esempio, se ci spostiamo gradualmente nello spazio latente, possiamo vedere la trasformazione di un "7" in un "3" o in un "9".
- Anche senza supervisionare direttamente il modello con le etichette delle classi, esso **impara autonomamente** a strutturare lo spazio in modo organizzato.
In pratica, ogni punto dello spazio latente può essere decodificato in un’immagine, e il risultato sarà una versione interpolata tra le immagini reali presenti nel dataset.
#### Generazione e interpolazione fra i dati
L'organizzazione dello spazio latente permette di eseguire operazioni di interpolazione tra le classi. Se selezioniamo due punti corrispondenti a due immagini diverse e generiamo dati intermedi, otteniamo immagini che rappresentano **transizioni fluide** tra le due categorie.
Ad esempio, se consideriamo il passaggio tra il "7" e l'"8", possiamo osservare immagini ibride che contengono caratteristiche di entrambi i numeri. Questo effetto è dovuto al fatto che il modello ha appreso una rappresentazione continua dei dati, e i punti intermedi nel **manifold latente**[^5] corrispondono a versioni interpolate delle immagini originali.
Questa proprietà è particolarmente utile in molte applicazioni, come:
- **Generazione di volti realistici**, con transizioni fluide tra espressioni diverse.
- **Stile artistico generativo**, dove è possibile fondere le caratteristiche di più opere.
- **Data augmentation**, per creare nuove varianti di dati di training senza modificarne la distribuzione.
Uno degli aspetti più interessanti delle reti generative è la loro capacità di interpolare tra diversi esempi presenti nel dataset, generando risultati intermedi che non esistono nei dati originali. Ad esempio, se prendiamo due numeri scritti a mano, come il "2" e il "9", e ci muoviamo nello spazio latente tra i punti che li rappresentano, il modello può produrre un'immagine intermedia che non corrisponde esattamente a nessun numero noto, ma rappresenta una transizione fluida tra i due.
Questo effetto diventa ancora più evidente quando il modello viene applicato a dataset più complessi, come immagini di volti umani. In questo caso, spostandosi nello spazio latente, è possibile ottenere **nuovi volti che combinano caratteristiche di più persone**, mantenendo una certa coerenza visiva.
#### Organizzazione dello spazio latente e clustering delle caratteristiche
![[Pasted image 20250330131755.png]]
L'organizzazione dello spazio latente avviene in modo tale che elementi simili si trovino vicini tra loro. Ad esempio, se addestriamo un modello su immagini di volti, potremmo osservare che:
- Le persone con capelli biondi tendono a raggrupparsi in una determinata regione dello spazio latente.
- Le persone con capelli scuri sono in un'altra area.
- All'interno di ogni gruppo, le variazioni di età, espressione o angolazione del viso si dispongono in modo continuo.
Questo significa che, spostandosi gradualmente in una direzione specifica dello spazio latente, possiamo **modificare determinate caratteristiche di un volto in modo controllato**
![[Pasted image 20250330131852.png]]
Un esempio pratico di questa proprietà è la manipolazione di espressioni facciali:
- Se muoviamo un punto nello spazio latente nella direzione associata al "sorriso", possiamo trasformare un volto neutro in uno sorridente.
- Se ci spostiamo nella direzione opposta, possiamo ottenere un'espressione più seria o triste.
Questa capacità di controllare le caratteristiche generate rende i modelli generativi estremamente potenti in applicazioni come il fotoritocco e la creazione di immagini sintetiche.
#### Dai variational autoencoder (VAE) alle generative adversarial networks (GAN)
![[Pasted image 20250330132307.png]]
Fino a questo punto abbiamo discusso di autoencoder e **Variational Autoencoder (VAE)**, ma esistono altre architetture che sono state sviluppate con l'obiettivo specifico di **generare dati realistici**. Tra queste, un ruolo fondamentale è giocato dalle **Generative Adversarial Networks (GAN)**.
Le **GAN** sono composte da due reti neurali che lavorano in competizione tra loro:
1. **Il Generatore**: ha il compito di creare dati che sembrino il più possibile realistici.
2. **Il Discriminatore**: cerca di distinguere tra i dati reali e quelli generati artificialmente.
L'addestramento avviene come una sorta di "gioco a due giocatori":
- Il **generatore** cerca di ingannare il **discriminatore**, producendo dati sempre più realistici.
- Il **discriminatore** cerca di migliorare la sua capacità di distinguere tra i dati reali e quelli generati.
L'obiettivo finale è che il **generatore** diventi talmente bravo da creare dati indistinguibili dagli originali, portando il discriminatore a una probabilità di classificazione del 50%, ovvero all'incapacità di distinguere i due tipi di dati.
#### Differenze fra VAE e GAN
Le **VAE** e le **GAN** hanno approcci diversi alla generazione di dati:

|**Caratteristica**|**VAE**|**GAN**|
|---|---|---|
|**Approccio**|Probabilistico|Competitivo|
|**Obiettivo**|Modellare la distribuzione latente|Generare dati realistici|
|**Qualità dei Dati Generati**|Buona, ma con tendenza alla sfocatura|Alta, con risultati molto realistici|
|**Addestramento**|Stabilità maggiore|Più instabile e difficile da bilanciare|

Le **VAE** sono ottime per l'analisi dei dati e l'interpretabilità dello spazio latente, mentre le **GAN** eccellono nella generazione di immagini estremamente realistiche, come volti o ambienti.
#### Equilibrio tra il generatore e il discriminatore nelle GAN
Nelle **Generative Adversarial Networks (GAN)**, il processo di addestramento non si basa su una singola funzione di perdita (**loss**), ma su due diverse:
1. **Loss del generatore**: misura la capacità del generatore di creare dati realistici.
2. **Loss del discriminatore**: misura l’abilità del discriminatore nel distinguere tra dati reali e generati.
L’obiettivo non è semplicemente minimizzare una di queste due funzioni, ma trovare un **equilibrio tra le due reti**, affinché il generatore migliori continuamente la qualità dei dati generati senza che il discriminatore diventi troppo forte o troppo debole.
##### Problema dell'equilibrio tra generatore e discriminatore
Se il **discriminatore** fosse perfetto (ossia con una loss vicina a zero), saprebbe distinguere in modo infallibile i dati reali da quelli generati. Questo implicherebbe che il generatore è inefficace e produce dati scadenti. In altre parole, il generatore potrebbe essere talmente debole da generare immagini senza senso, rendendo il compito del discriminatore banale.
D’altro canto, se la **loss del generatore** fosse bassa, questo non significherebbe necessariamente che le immagini generate siano realistiche. Potrebbe invece indicare che il discriminatore è poco efficace e non riesce a distinguere tra dati reali e sintetici.
#### Dinamica competitiva nelle GAN
Il motivo per cui le GAN vengono definite "avversarie" è che il generatore e il discriminatore lavorano con obiettivi opposti:
- Il **generatore** cerca di ingannare il discriminatore producendo dati realistici.
- Il **discriminatore** cerca di migliorare continuamente la sua capacità di identificare dati falsi.
Questa competizione porta a un miglioramento progressivo del generatore, fino a raggiungere uno stato di **equilibrio**, in cui i dati sintetici sono talmente realistici da essere difficili da distinguere da quelli reali. Tuttavia, il processo di addestramento è delicato, perché se uno dei due modelli diventa troppo forte rispetto all’altro, il sistema smette di migliorare efficacemente.
#### Dati sequenziali e reti neurali ricorrenti (RNN)
![[Pasted image 20250330133107.png]]
Fino ad ora, abbiamo considerato modelli che elaborano i dati **in modo indipendente**, senza tenere conto delle informazioni precedenti. Questo approccio funziona bene per immagini statiche, ma non è ideale per dati che hanno una **struttura sequenziale**, come:
- **Serie temporali**: dati che variano nel tempo (ad esempio, previsioni meteorologiche o dati finanziari).
- **Video**: sequenze di immagini correlate tra loro.
- **Testo e linguaggio naturale**: parole che assumono significato solo in relazione alle parole precedenti e successive.
In questi casi, è fondamentale utilizzare modelli che possano **memorizzare il contesto passato** e usarlo per interpretare i dati successivi.
#### Reti neurali ricorrenti (RNN)
![[Pasted image 20250330133957.png]]
Per elaborare dati sequenziali, sono state introdotte le **Reti Neurali Ricorrenti (RNN)**, che permettono di mantenere una sorta di "memoria" degli input precedenti. L’idea alla base delle RNN è che ogni **elemento della sequenza** venga elaborato tenendo conto del **contesto storico** fornito dagli elementi precedenti.
La struttura di una RNN può essere rappresentata come segue:
1. Ogni elemento della sequenza $x_{t}$ viene fornito come input alla rete.
2. La rete produce un **vettore di stato** $h_{t}$, che contiene informazioni sul passato della sequenza.
3. Questo stato $h_{t}$ viene aggiornato a ogni passo temporale usando sia il nuovo dato in ingresso $x_{t}$ sia il valore precedente $h_{t - 1}$.
Matematicamente, il processo può essere descritto con le variabili:
- $W_{h}$ e $W_{x}$ sono matrici di pesi della rete.
- $f$ è una funzione di attivazione (tipicamente una **tangente iperbolica**) o una **ReLu**).
- $h_{t}$ rappresenta la memoria del sistema fino al tempo $t$.
#### Applicazioni delle reti neurali ricorrenti
Le **RNN** sono utilizzate in numerosi contesti, tra cu:i
1. **Elaborazione del linguaggio naturale (NLP)**: traduzione automatica, sintesi vocale, chatbot.
2. **Analisi di serie temporali**: previsioni economiche, analisi del traffico web.
3. **Generazione di testo**: creazione automatica di articoli, generazione di codice.
4. **Riconoscimento di gesti e movimenti**: interpretazione di segnali biometrici o controllo di robot.
Tuttavia, le **RNN standard** soffrono di alcuni problemi, tra cui la **difficoltà nel memorizzare informazioni a lungo termine**. Questo problema, noto come **vanishing gradient**, limita la capacità della rete di catturare relazioni a lungo raggio nei dati.
Per risolvere questo problema, sono state sviluppate varianti più avanzate come:
- **Long Short-Term Memory (LSTM)**
- **Gated Recurrent Unit (GRU)**
Questi modelli introducono meccanismi di memoria più sofisticati che permettono di catturare informazioni su periodi di tempo più lunghi, migliorando notevolmente le prestazioni in compiti sequenziali complessi.
##### Memoria nelle reti neurali ricorrenti (RNN) e problema della sequenza lunga
![[Pasted image 20250330134703.png]]
Le **Reti Neurali Ricorrenti (RNN)** sono state progettate per elaborare dati sequenziali, tenendo traccia delle informazioni passate e aggiornandole man mano che nuovi elementi vengono elaborati. Questo avviene tramite un meccanismo in cui ogni nuovo stato è calcolato come una funzione dello stato precedente e del nuovo input ricevuto.
Matematicamente, il processo può essere rappresentato da: $$h_{t} = f(W_{h}h_{t-1} + W_{x}x_{t})$$Dove:
- $h_{t}$ è lo stato corrente della rete
- $h_{t - 1}$ è lo stato precedente
- $x_{t}$ è il nuovo input
- $W_{h}$ e $W_{x}$ sono matrici di pesi apprese durante l'addestramento.
![[Pasted image 20250330135139.png]]
Questo meccanismo consente alla rete di **accumulare informazioni** dalla sequenza nel tempo. Tuttavia, nella pratica, le **RNN standard soffrono di problemi significativi quando devono elaborare sequenze molto lunghe**.
![[Pasted image 20250330135148.png]]
#### Problema della dimenticanza nelle sequenze lunghe
Quando una **RNN standard** elabora sequenze particolarmente lunghe, si verifica un problema noto come **vanishing gradient problem** (problema della dispersione del gradiente). Questo porta a due conseguenze
1. **Difficoltà a mantenere informazioni a lungo termine**: le informazioni relative ai primi elementi della sequenza vengono progressivamente perse man mano che nuovi elementi vengono elaborati.
2. **Mancanza di memoria contestuale**: la rete tende a concentrarsi solo sugli elementi più recenti della sequenza, trascurando quelli più lontani nel tempo.
Ad esempio, se una frase è:  
_"Non dovete copiare agli esami!"_  
e la rete dimentica la prima parola, il significato della frase può cambiare drasticamente.
Questa limitazione rende le **RNN standard** poco adatte per compiti che richiedono la comprensione di relazioni a lungo termine nei dati, come la traduzione automatica o l'analisi del linguaggio naturale.
#### Long short-term memory (LSTM): soluzione alla perdita di memoria
![[Pasted image 20250330140202.png]]
Per risolvere il problema della memoria a lungo termine, è stata introdotta un’architettura più avanzata chiamata **Long Short-Term Memory (LSTM)**.
La principale differenza tra una **RNN classica** e una **LSTM** è che quest'ultima introduce un nuovo meccanismo di **memoria a lungo termine**. In particolare, oltre al classico **stato nascosto** ($h_{t}$), viene aggiunto un **canale di memoria** ($c_{t}$) che conserva le informazioni rilevanti per un periodo più lungo.
![[Pasted image 20250330140657.png]]
L'aggiornamento dello stato in un **LSTM** avviene tramite tre **"gate"** (blocchi che regolano il flusso di informazioni):
1. **Forget gate**: decide quali informazioni eliminare dalla memoria.
2. **Input gate**: regola quali nuove informazioni aggiungere alla memoria.
3. **Output gate**: determina quale parte della memoria sarà utilizzata per calcolare l'output corrente.
Matematicamente, l’aggiornamento dello stato in un **LSTM** è descritto dalle seguenti equazioni: $$f_{t} = \sigma(W_{f}[h_{t-1}, x_{t}] + b_{f})$$$$i_{t} = \sigma(W_{i}[h_{t-1}, x_{t}]+b_{i})$$$$\tilde{c}_{t} = \tanh(W_{c}[h_{t-1},x_{t}]+b_{c})$$$$c_{t} = f_{t} \odot c_{t-1} + i_{t} ​⊙ \tilde{c}_{t} $$$$o_{t} = \sigma(W_{o}[h_{t-1}, x_{t}] +b_{0})$$$$h_{t} = o_{t} \odot \tanh(c_{t})$$Dove:
- $f_{t}, i_{t}, o_{t}$ sono rispettivamente il forget gate, input gate e output gate.
- $c_{t}$ è il vettore di memoria a lungo termine
- $h_{t}$ è lo stato nascosto aggiornato
- $\sigma$ è la funzione sigmoide, utilizzata per limitare i valori tra 0 e 1
- $\tanh$ è la funzione tangente iperbolica, utilizzata per normalizzare i valori.
L’introduzione di questi gate permette alla rete **di mantenere informazioni utili per periodi più lunghi**, superando le limitazioni delle **RNN classiche**.
##### Applicazioni delle reti LSTM
Grazie alla loro capacità di gestire relazioni a lungo termine nei dati sequenziali, le **LSTM** sono ampiamente utilizzate in vari contesti, tra cui:
1. **Elaborazione del linguaggio naturale (NLP)**
    - Traduzione automatica (es. Google Translate).
    - Riconoscimento vocale.
    - Generazione di testo.
2. **Analisi di serie temporali**
    - Previsioni di borsa.
    - Analisi delle tendenze climatiche.
3. **Riconoscimento di azioni nei video**
    - Identificazione di movimenti in video sorveglianza.
    - Riconoscimento di gesti per interazioni uomo-macchina.
4. **Biometria e salute**
    - Analisi di segnali EEG ed ECG per il monitoraggio medico.
##### Combinazione di reti LSTM e reti convoluzionali (CNN)
Le **LSTM** possono essere combinate con altre architetture neurali per affrontare compiti più complessi. Ad esempio:
- **CNN + LSTM per il riconoscimento di video**: le **CNN** estraggono caratteristiche visive dalle immagini, mentre le **LSTM** elaborano la sequenza temporale delle immagini.
- **CNN + LSTM per la generazione di testo da immagini**: le **CNN** analizzano il contenuto visivo, e le **LSTM** generano una descrizione testuale coerente.
Un esempio di utilizzo pratico è il **captioning automatico di immagini**, dove un modello prende un’immagine in input e genera una descrizione testuale.
#### Modelli autoregressivi per la generazione di sequenze
![[Pasted image 20250330155744.png]]
Le reti neurali ricorrenti (**RNN**), oltre a essere utilizzate per la classificazione e l'analisi di serie temporali, possono essere sfruttate anche per **generare nuovi dati**. L'obiettivo è far sì che il modello impari la struttura sequenziale dei dati e sia in grado di **predire e generare nuove sequenze** coerenti con quelle di partenza.
Uno degli approcci più utilizzati per questo scopo è il metodo **autoregressivo**, che consente alla rete di generare nuovi elementi basandosi su quelli precedenti.
#### Approccio autoregressivo nella generazione dei dati
Il concetto di **autoregressione** consiste nel prevedere il prossimo elemento di una sequenza a partire dai precedenti. Per addestrare il modello, si segue questa procedura:
1. Si fornisce in input alla rete una sequenza di elementi, indicata come $x_{1}, x_{2},\dots, x_{t-1}$.
2. Si rimuove (o si nasconde) l'ultimo elemento $x_{t}$
3. La rete viene addestrata a **predire** $x_{t}$ a partire dalla sequenza $x_{1}, x_{2}, \dots, x_{t-1}$
4. La funzione di perdita misura la differenza tra il valore reale $x_{t}$ e il valore predetto dalla rete: $f(x_{1}, x_{2}, \dots, x_{t-1})$
5. Questo processo si ripete per tutti gli elementi della sequenza, in modo che la rete impari a predire ogni valore sulla base di quelli precedenti. 
Matematicamente, l'obiettivo dell'addestramento è minimizzare la norma al quadrato della differenza tra il valore reale e quello predetto: $$\mathcal L = ||x_{t}-f(x_{1}, x_{2}, \dots, x_{t-1})||^2$$In altre parole, il modello impara a prevedere il prossimo elemento di una sequenza basandosi sul contesto precedente.
#### Esempio applicativo: previsione di parole nel testo
Se applichiamo questo concetto al **linguaggio naturale**, possiamo pensare a un modello che tenta di **predire la parola successiva in una frase**.
1. Si fornisce alla rete una sequenza di parole:
    - **Input:** "Il gatto è seduto sul..."
    - **Output atteso:** "tappeto"
2. Il modello viene addestrato a **predire la parola "tappeto"** basandosi sulle parole precedenti.
3. Una volta addestrata, la rete può generare testi nuovi iniziando da un **seed** (una frase iniziale fornita dall’utente).
Questo metodo può essere generalizzato anche ad altri tipi di dati sequenziali, come le serie temporali finanziarie o il riconoscimento di pattern in segnali biometrici.
#### Mascheramento e predizione su parole a caso
Un’altra variante della tecnica autoregressiva prevede il **mascheramento di parole casuali** all’interno della sequenza, piuttosto che sempre l’ultima parola.
Questo metodo ha un’importante differenza:
- Se rimuoviamo sempre l’ultima parola, la rete impara a predire esclusivamente il termine finale di una frase.
- Se mascheriamo parole casuali, la rete impara a **ricostruire l’intera sequenza**, sviluppando una comprensione più generale della struttura del testo.
Questa tecnica è utilizzata nei **modelli Transformer**, come **BERT**, che non si limitano a predire l’elemento successivo, ma sono addestrati a **ricostruire parole mancanti all’interno di una frase**.
##### Dalla predizione alla generazione di nuovi dati
Una volta che la rete è stata addestrata a prevedere il prossimo elemento di una sequenza, possiamo utilizzarla per generare **nuove sequenze intere**.
1. **Fornire un seed**: si parte da una sequenza iniziale di input, ad esempio "Il sole splende e il cielo è...".
2. **Generare il primo elemento**: la rete predice la parola successiva, ad esempio "azzurro".
3. **Aggiornare la finestra di input**: ora la rete riceve "Il sole splende e il cielo è azzurro...".
4. **Ripetere il processo**: la rete continua a generare parole finché non si ottiene una sequenza completa.
Matematicamente, il processo può essere rappresentato come: $$x_{t+1} = f(x_{1}, x_{2}, \dots, x_{t})$$Dove ogni nuovo valore generato $x_{t+1}$ viene riutilizzato come input per generare il valore $x_{t+2}$ e così via.
#### Applicazione dei modelli di linguaggio (LLM)
Questa metodologia è alla base dei **Large Language Models (LLM)**, come **GPT**, che sono in grado di generare testi coerenti e di alta qualità.
Le differenze chiave tra le **RNN autoregressive** e i **modelli Transformer** più moderni sono:

| **Caratteristica**       | **RNN Autoregressiva**         | **Transformer (GPT, BERT, etc.)**          |
| ------------------------ | ------------------------------ | ------------------------------------------ |
| **Tipo di previsione**   | Predice un elemento alla volta | Considera l'intera sequenza                |
| **Efficienza**           | Difficoltà con sequenze lunghe | Più efficace con dati di grandi dimensioni |
| **Addestramento**        | Sequenziale (più lento)        | Parallelizzato (più veloce)                |
| **Memoria del contesto** | Limitata                       | Più ampia e strutturata                    |

Queste innovazioni hanno portato alla creazione di modelli in grado di **scrivere articoli, rispondere a domande e persino programmare in linguaggi come Python**.
#### Generazione di testi e musica con modelli autoregressivi
L’approccio **autoregressivo** è una tecnica chiave nella generazione di dati sequenziali, utilizzata per creare testi, musica e altri contenuti strutturati nel tempo. Il principio fondamentale consiste nel generare un elemento alla volta e utilizzare l’elemento appena prodotto come input per generare il successivo.
Questa tecnica è alla base di numerosi modelli di intelligenza artificiale, tra cui quelli che generano testi partendo da **tweet incompleti**, così come quelli che sintetizzano musica dopo aver "ascoltato" album di vari generi.
#### Generazione di testi: esperimento con i tweet di Trump
![[Pasted image 20250330160754.png]][^6]
Un esempio pratico dell’approccio autoregressivo è stato condotto su **Twitter**, con l’obiettivo di **predire e completare i tweet scritti dall’attuale Donald Trump**.
##### Metodo dell'esperimento
1. **Raccolta dei dati**: un modello è stato addestrato su un ampio dataset contenente tutti i tweet di Trump.
2. **Generazione condizionata**: dato un tweet incompleto, il modello è stato incaricato di generare il testo mancante, basandosi sullo stile e sul contenuto dei tweet precedenti.
3. **Risultati**: il modello ha prodotto frasi che sembravano plausibili nel contesto dello stile di scrittura originale, anche se alcune generazioni risultavano incoerenti o ambigue.
Questo tipo di esperimento dimostra come le reti neurali ricorrenti (**RNN**) e i modelli più avanzati, come i **Transformer**, siano in grado di **apprendere il pattern linguistico di una persona** e generare nuove frasi coerenti con il suo stile.
#### Generazione di musica con reti neurali
![[Pasted image 20250330160902.png]]
La generazione autoregressiva non si applica solo ai testi, ma anche ai dati audio, poiché anch’essi **possono essere rappresentati come sequenze temporali**.
##### Modellare la musica con le reti neurali
Un gruppo di ricercatori ha sperimentato la creazione di musica tramite **reti neurali generative**, seguendo un processo simile a quello usato per i testi:
1. **Selezione di Album**: sono stati scelti diversi album musicali appartenenti a generi differenti.
2. **Addestramento del Modello**: la rete neurale ha analizzato la struttura musicale, riconoscendo pattern melodici e armonici.
3. **Generazione di Nuovi Brani**: il modello ha prodotto tracce musicali "sintetizzate", basate sugli stili musicali appresi.
##### Risultati dell'esperimento
- La generazione musicale ha funzionato **particolarmente bene su generi ritmicamente semplici**, come **rock e musica elettronica**, dove le strutture sono più ripetitive.
- I risultati sono stati meno convincenti per generi più complessi, come la **musica classica** o il **jazz**, dove la variabilità e l’improvvisazione rendono più difficile l'apprendimento dei pattern.
- I testi delle canzoni sono stati generati separatamente tramite **reti neurali specializzate nella generazione di parole**, seguendo lo stesso approccio autoregressivo utilizzato nei modelli di linguaggio.
#### Miglioramenti con le tecniche moderne
Le prime generazioni di musica e testo prodotte da reti neurali autoregressive erano piuttosto limitate, ma oggi i modelli più avanzati utilizzano tecniche migliorative, come:
- **Transformer-based models**: modelli come **GPT per il testo** e **Jukebox per la musica** utilizzano architetture più potenti rispetto alle classiche **RNN**, permettendo una generazione più fluida e realistica.
- **Safe-Tensor e tecniche di quantizzazione**: nuove metodologie di compressione e apprendimento profondo migliorano la qualità della generazione musicale, riducendo errori e incoerenze nei suoni prodotti.
### Modelli generativi e apprendimento del linguaggio
L'obiettivo principale dei **modelli generativi di linguaggio** è riuscire a generare testi coerenti e contestualizzati in diversi domini. Per ottenere questo risultato, i modelli vengono **addestrati su grandi quantità di dati testuali**, in modo da apprendere la struttura e le sfumature del linguaggio naturale.
Un problema chiave in questo processo è garantire che il modello non sia limitato a un solo **dominio specifico**, ma sia in grado di comprendere e generare testi appartenenti a qualsiasi contesto.
#### Importanza della varietà nei dati di addestramento
Per costruire modelli in grado di adattarsi a qualsiasi tipo di contenuto, l'addestramento viene effettuato su **un corpus di dati estremamente ampio e variegato**, che comprende testi di ogni genere, dal linguaggio scientifico a quello colloquiale.
Questa strategia consente ai modelli di **ridurre il problema dei dati fuori distribuzione**:
- Se un modello viene addestrato solo su testi finanziari, avrà difficoltà a comprendere un testo riguardante la geografia o la letteratura.
- Se invece viene addestrato su una vasta gamma di contenuti, sarà in grado di **interpretare correttamente le parole in base al contesto**.
Ad esempio, il termine inglese _"bank"_ può riferirsi sia a una **banca** che alla **sponda di un fiume**. Se il modello è stato addestrato solo su testi economici, tenderà a interpretare sempre _"bank"_ come **banca**, anche quando il contesto suggerisce un significato diverso. Tuttavia, un modello ben addestrato su diversi tipi di dati riuscirà a **disambiguare il termine** in base alle parole circostanti.
#### Architettura dei language models e ruolo dell'attenzione
I modelli generativi moderni, noti come **Language Models (LMs)**, sono costruiti su architetture avanzate che permettono loro di elaborare enormi quantità di dati. Uno degli elementi chiave che ha rivoluzionato questi modelli è l’introduzione del **meccanismo di attenzione** (_Attention Mechanism_).
Fino a pochi anni fa, i modelli più utilizzati per l’elaborazione del linguaggio naturale erano le **reti neurali ricorrenti (RNN)** e le loro varianti più avanzate, come **LSTM** (Long Short-Term Memory). Tuttavia, questi modelli presentavano alcune limitazioni:
1. **Elaborazione sequenziale**: le RNN processano le parole una alla volta, il che rallenta l’addestramento e l’inferenza.
2. **Difficoltà con sequenze lunghe**: nel tempo, le informazioni più lontane nella sequenza vengono perse o degradate.
L’introduzione del **meccanismo di attenzione** ha risolto molti di questi problemi. A differenza delle RNN, il meccanismo di attenzione permette di **processare tutte le parole di una frase contemporaneamente**, rendendo il modello molto più efficiente.
#### Come funziona l'attenzione nei modelli transformer
![[Pasted image 20250330165409.png]]
Nei modelli basati su **Transformer**, come GPT o BERT, la sequenza di input viene suddivisa in **sottosequenze di lunghezza fissa**. Ogni sottosequenza viene elaborata indipendentemente dalle altre, il che consente un **processamento parallelo**.
1. **Suddivisione in blocchi**: la frase viene divisa in parti più piccole.
2. **Elaborazione parallela**: ogni blocco viene analizzato contemporaneamente, anziché parola per parola come nelle RNN.
3. **Meccanismo di auto-attenzione**: il modello calcola le relazioni tra tutte le parole di una frase, determinando quali sono più importanti per il contesto.
La capacità di analizzare più elementi contemporaneamente rende i Transformer **molto più veloci** rispetto ai modelli ricorrenti.
##### Differenza chiave tra RNN e transformer
|**Caratteristica**|**RNN/LSTM**|**Transformer**|
|---|---|---|
|**Elaborazione**|Sequenziale (una parola alla volta)|Parallela (più parole contemporaneamente)|
|**Efficienza**|Lento su grandi dataset|Molto veloce|
|**Memoria del contesto**|Limitata alle parole più vicine|Ampia, considera l'intera frase|
|**Scalabilità**|Difficile da scalare su dati molto grandi|Estremamente scalabile|
#### Vantaggi dell'attenzione e dei modelli transformer
L'introduzione del meccanismo di attenzione ha permesso ai **modelli Transformer** di superare i limiti delle reti ricorrenti, portando a miglioramenti significativi nelle applicazioni di elaborazione del linguaggio naturale.
**Principali vantaggi:**
- **Migliore comprensione del contesto**: il modello può analizzare contemporaneamente tutte le parole e assegnare più peso a quelle più rilevanti.
- **Maggiore efficienza computazionale**: grazie alla parallelizzazione, il tempo di elaborazione è drasticamente ridotto rispetto ai modelli sequenziali.
- **Capacità di gestire testi molto lunghi**: mentre le RNN perdono informazioni sulle parole lontane, i Transformer riescono a mantenere una memoria più ampia dell’intero testo.
Grazie a questi miglioramenti, i modelli basati su **Transformer** sono oggi alla base di sistemi avanzati come **ChatGPT, Google Bard e altri modelli di linguaggio di grandi dimensioni (LLM)**.
#### Tecniche di addestramento nei modelli generativi
L'addestramento dei modelli di linguaggio segue principi simili a quelli delle reti neurali ricorrenti (**RNN**), con alcune importanti differenze. Tra le tecniche più utilizzate troviamo quelle **autoregressive**, in cui il modello viene addestrato a predire il prossimo elemento di una sequenza basandosi sugli elementi precedenti.
Un approccio comune è quello di **mascherare** l'ultimo elemento della sequenza e addestrare il modello a ricostruirlo. Tuttavia, esistono tecniche più avanzate che permettono di migliorare la qualità dell’apprendimento e della generazione del testo.
#### Predizione di elementi nascosti in una sequenza
Oltre alla classica previsione dell’elemento successivo, esistono modelli che applicano una variante di questa tecnica:
- **Mascheramento di più elementi**: invece di nascondere solo l’ultima parola o l’ultimo dato di una sequenza, il modello viene addestrato a predire più elementi rimossi all'interno della frase.
- **Apprendimento contestuale**: grazie alla capacità di elaborare intere sequenze contemporaneamente, il modello può imparare a prevedere elementi mancanti senza dipendere da un ordine specifico.
Questa metodologia è resa possibile dall’**elaborazione parallela** introdotta dai modelli Transformer. Mentre le RNN processano le sequenze **una parola alla volta**, i Transformer dividono il testo in **sottosequenze** che vengono elaborate simultaneamente, permettendo così un addestramento molto più efficiente.
##### Meccanismo di attenzione
Uno degli elementi più innovativi nei modelli Transformer è il **meccanismo di attenzione**, che dà il nome alla tecnologia. Questo sistema consente al modello non solo di **predire l'elemento successivo**, ma anche di identificare **quali elementi della sequenza sono stati più importanti per generare la risposta**.
In pratica, il modello non considera ogni parola con lo stesso peso, ma dà maggiore rilevanza ai termini che hanno il maggiore impatto nel contesto. Ad esempio, in una frase come:
_"Il gatto salta sul tavolo perché ha visto un topo."_
Il modello deve capire che il pronome _"ha visto"_ si riferisce a _"il gatto"_, e non a _"il tavolo"_. Il meccanismo di attenzione aiuta a catturare queste relazioni contestuali.
Grazie a questa caratteristica, i modelli Transformer sono in grado di:
- **Comprendere le dipendenze a lungo raggio** tra le parole.
- **Migliorare la coerenza della generazione di testo.**
- **Essere altamente parallelizzabili**, riducendo drasticamente i tempi di addestramento rispetto alle reti ricorrenti.
#### Addestramento su grandi modelli di linguaggio
L’addestramento di un **Large Language Model (LLM)**, come quelli utilizzati in applicazioni avanzate di intelligenza artificiale, richiede un’enorme quantità di dati e risorse computazionali.
Alcuni aspetti chiave dell’addestramento includono:
- **Utilizzo di dataset enormi**, che comprendono testi provenienti dal web, libri, articoli accademici e conversazioni.
- **Addestramento su infrastrutture distribuite**, con migliaia di GPU e TPU che elaborano i dati in parallelo.
- **Alti costi energetici**, poiché l'addestramento di un LLM può richiedere **mesi di elaborazione** su supercomputer.
Nonostante l’efficienza migliorata dei Transformer, l’addestramento di questi modelli rimane **estremamente dispendioso** in termini di tempo e risorse.
##### Modelli di linguaggio e probabilità
![[Pasted image 20250330170715.png]]
Un aspetto importante da considerare è che i modelli generativi **non comprendono realmente il linguaggio**, ma apprendono **una distribuzione probabilistica delle parole**.
Quando un modello genera una frase, lo fa scegliendo parole che hanno **la maggiore probabilità** di apparire in quel contesto, secondo i dati su cui è stato addestrato. Questo approccio è alla base del comportamento autoregressivo:
1. Il modello predice la parola successiva basandosi sul contesto dato.
2. La parola generata viene aggiunta alla sequenza.
3. Il processo si ripete fino a ottenere un testo completo.
Tuttavia, questo sistema può portare a **errori e incoerenze**, note come **allucinazioni dei modelli LLM**.
##### Errori e limitazioni dei LLM
![[Pasted image 20250330171302.png]]
Anche se gli LLM sono strumenti potenti, non sono infallibili. Alcuni problemi comuni includono:
- **Allucinazioni**: i modelli possono generare informazioni false o non verificabili.
- **Difficoltà nel comprendere il ragionamento logico**: anche se eccellono nella generazione di testo, possono fare errori in compiti che richiedono deduzione logica complessa.
- **Mancanza di trasparenza**: è spesso difficile capire **perché** un modello ha dato una determinata risposta.
Poiché gli LLM sono addestrati su grandi quantità di dati, possono assorbire **pregiudizi** presenti nei dataset, portando a risposte distorte o discriminatorie in alcuni casi.
##### Personalizzazione e specializzazione dei modelli
Un aspetto positivo dei LLM è la possibilità di **personalizzarli** per applicazioni specifiche.
Attraverso un processo chiamato **fine-tuning**, un modello può essere ulteriormente addestrato su **dati di un settore specifico**, come la medicina o il diritto, per migliorarne l'accuratezza in quel campo.
Ad esempio:
- Un **modello specializzato in medicina** può essere addestrato su articoli scientifici e cartelle cliniche per migliorare le risposte nel contesto sanitario.
- Un **modello per il diritto** può essere affinato con documenti legali per fornire analisi più precise.
Questa capacità di **adattarsi a settori specifici** rende i modelli di linguaggio ancora più utili per applicazioni professionali.
#### Addestramento con apprendimento per rinforzo nei LLM
![[Pasted image 20250330171317.png]]
Uno degli approcci più avanzati per migliorare le prestazioni dei **Large Language Models (LLM)** in contesti specifici è l’**apprendimento per rinforzo** (**Reinforcement Learning**).
Questa tecnica si basa su un sistema di **ricompense e penalizzazioni**, in cui il modello viene premiato per le risposte corrette e penalizzato per quelle errate. Questo metodo consente di affinare le capacità del modello, migliorando la qualità delle risposte in domini particolari.
Un esempio pratico di questa strategia è l’**ottimizzazione dei LLM per il settore medico**. Poiché i modelli di base sono addestrati su una grande varietà di testi generici, spesso non forniscono risposte accurate in ambiti altamente specialistici. **Per migliorare l'accuratezza, il modello può essere addestrato su dati specifici del settore medico e ottimizzato attraverso l’apprendimento per rinforzo**.
##### Importanza delle specializzazione nei LLM
I modelli di linguaggio generali sono competenti su argomenti diffusi, ma tendono a essere meno affidabili in domini di nicchia, come la medicina o la ricerca scientifica, dove la quantità di dati disponibili online è più limitata.
Un **LLM è tanto più competente su un argomento quanto più sono presenti documenti su quel tema nel dataset di addestramento**. Se un modello viene addestrato principalmente su testi di uso comune, potrebbe avere difficoltà a rispondere correttamente a domande su discipline tecniche o settori poco documentati sul web.
Per superare questa limitazione, si possono adottare due strategie:
1. **Fine-tuning su dataset specializzati**: il modello viene riaddestrato con testi provenienti da un determinato settore.
2. **Apprendimento per rinforzo**: il modello viene migliorato attraverso un sistema di valutazione umana o automatizzata, che premia le risposte corrette e penalizza quelle errate.
Questa strategia viene utilizzata non solo per i modelli di linguaggio, ma anche in altri ambiti dell’intelligenza artificiale, come la **guida autonoma** o la **creazione di agenti di gioco artificiali**.
##### Errori e limitazioni dei LLM
Nonostante i progressi tecnologici, i LLM possono commettere errori, soprattutto in determinate condizioni. Le principali fonti di errore sono:
1. **Scarsità di fonti nei domini specialistici**
    - Se un argomento è poco trattato nei dataset di addestramento, il modello può fornire risposte vaghe o inesatte.
2. **Confusione dovuta alla complessità del linguaggio**
    - Piccole variazioni nel modo in cui viene formulata una domanda possono indurre il modello a fornire risposte differenti.
    - Ad esempio, due domande che esprimono lo stesso concetto, ma in modo più articolato o complesso, possono generare risposte incongruenti.
3. **Difficoltà con problemi che richiedono ragionamento multi-step**
    - Alcuni compiti richiedono un ragionamento logico articolato, che va oltre la semplice generazione di testo.
    - Le versioni più recenti dei modelli, come **GPT-4**, hanno migliorato questa capacità, ma le versioni precedenti tendevano a fallire in problemi che richiedevano più passaggi logici.
4. **Allucinazioni del modello**
    - I LLM possono generare informazioni non corrette o completamente inventate, un fenomeno noto come **"allucinazione"**.
    - Questo accade perché il modello genera il testo sulla base di probabilità statistiche piuttosto che su una reale comprensione della verità.
##### Miglioramento delle risposte con tecniche di Prompt engineering
Per ridurre gli errori e migliorare la qualità delle risposte, si possono utilizzare tecniche di **Prompt Engineering**.
Il **prompt** è il testo di input fornito al modello per guidarne la risposta. Strutturare correttamente il prompt può **influenzare significativamente l’accuratezza della risposta**. Alcuni metodi per ottimizzare i prompt includono:
- **Fornire contesto dettagliato**: specificare informazioni aggiuntive per aiutare il modello a comprendere meglio la domanda.
- **Utilizzare esempi**: fornire un esempio di risposta corretta per orientare il modello.
- **Richiedere una spiegazione passo-passo**: chiedere al modello di spiegare il ragionamento dietro la sua risposta può migliorare l'accuratezza.
Queste tecniche sono fondamentali per migliorare l’affidabilità dei modelli nei compiti più complessi.
##### LLM sono black box: problema dell'interpretabilità
![[Pasted image 20250330172152.png]]
Un’altra sfida legata ai LLM è il fatto che siano **black box**, ovvero modelli opachi di cui non possiamo conoscere esattamente il funzionamento interno.
In altre parole
- Un LLM può fornire una risposta, ma **non possiamo accedere direttamente ai processi che lo hanno portato a quella risposta**.
- È come avere un sistema di **classificazione automatica**, in cui ci viene fornito un risultato, ma senza accesso ai criteri esatti utilizzati per arrivarci.
Questa mancanza di trasparenza è un problema critico, soprattutto in applicazioni sensibili come la medicina e il diritto, dove è importante sapere **perché** il modello ha preso una determinata decisione.
Per affrontare questo problema, i ricercatori stanno lavorando su tecniche di **Explainable AI (XAI)**, che mirano a rendere i modelli più trasparenti e comprensibili agli esseri umani.
##### Sfide dei modelli di linguaggio: interpretabilità, bias e impatto ambientale
L’uso dei **modelli di linguaggio di grandi dimensioni (LLM)** ha portato incredibili progressi nel campo dell’intelligenza artificiale, ma ha anche sollevato **problematiche importanti**. Tra le principali sfide troviamo:
1. **Mancanza di trasparenza e interpretabilità**
2. **Bias nei dati e nei risultati generati**
3. **Alto consumo energetico e impatto ambientale**
#### Problema della black box nei modelli neurali
![[Pasted image 20250330172610.png]]
Uno dei principali limiti degli LLM è che **funzionano come una "scatola nera"** (**black box**), il che significa che, anche se potessimo accedere ai loro parametri interni, **non saremmo in grado di comprendere esattamente come producono le loro risposte**.
- **Perdita di interpretabilità con modelli complessi**
	- Nei modelli più semplici, come una **rete neurale con pochi strati**, è possibile tracciare il collegamento tra input e output.
	- Tuttavia, nei modelli moderni, che possono avere **miliardi di parametri**, risulta **impossibile** seguire il ragionamento che porta alla generazione di una risposta.
Anche se avessimo accesso ai **pesi della rete**, la loro interpretazione sarebbe estremamente difficile, a causa della **complessità e della dimensione del modello**.
Questo problema è particolarmente rilevante in settori come la medicina, la finanza o il diritto, dove è fondamentale comprendere **come e perché un modello ha preso una determinata decisione**.
###### Bias nei modelli e decisioni discriminatorie
Un altro problema critico è che i modelli possono ereditare bias dai dati su cui sono stati addestrati.
Un esempio riguarda l’uso dell’intelligenza artificiale nei processi di selezione del personale. Un’azienda ha implementato un sistema basato su modelli di linguaggio per valutare le candidature, addestrandolo sui dati delle assunzioni passate. Dopo un periodo di utilizzo, è emerso che il modello discriminava alcuni candidati in base al loro genere o alla loro etnia.
Il problema non risiedeva direttamente nel modello, ma nei dati su cui era stato addestrato. Se in passato l’azienda aveva assunto prevalentemente uomini per determinati ruoli, il modello ha appreso questa tendenza, penalizzando le candidature femminili.
A causa della complessità del modello, l'azienda non poteva identificare chiaramente quali fattori influenzassero maggiormente le decisioni. Un modello più semplice, come un classificatore lineare, avrebbe permesso di individuare con maggiore facilità quali variabili avevano un impatto più significativo sull'output del sistema.
###### Impatto ambientale dell'addestramento dei modelli di linguaggio
Un aspetto spesso trascurato, ma molto rilevante, è l’impatto ambientale dei modelli di linguaggio di grandi dimensioni.
L’addestramento di un modello avanzato può richiedere settimane o mesi su supercomputer dotati di migliaia di GPU e TPU, con un consumo energetico paragonabile a quello di un intero Paese di piccole dimensioni.
Alcuni studi indicano che l’addestramento di un solo modello di grandi dimensioni può consumare più energia di un’intera città per mesi. Inoltre, anche l’utilizzo quotidiano di questi modelli, come le interrogazioni su chatbot basati su intelligenza artificiale, ha un impatto significativo in termini di consumo energetico.
Oltre al dispendio di energia, l’addestramento di questi sistemi comporta elevate emissioni di anidride carbonica, contribuendo all’impatto ambientale delle infrastrutture cloud.
##### Soluzioni possibili per affrontare queste sfide
L’uso di modelli di linguaggio avanzati presenta numerosi vantaggi, ma anche criticità che devono essere affrontate per garantirne un utilizzo etico e sostenibile.
Alcune soluzioni includono:
1. **Migliorare l’interpretabilità**
    - Sviluppare modelli di intelligenza artificiale spiegabile, in modo da rendere più trasparente il processo decisionale.
2. **Mitigare i bias**
    - Controllare attentamente i dataset di addestramento e implementare tecniche di riduzione dei bias.
3. **Ridurre l’impatto ambientale**
    - Ottimizzare l’efficienza computazionale dei modelli e adottare infrastrutture cloud più sostenibili.
Nonostante le difficoltà, il progresso nel campo dell’intelligenza artificiale continua ad avanzare, richiedendo un uso sempre più responsabile e consapevole di queste tecnologie.
###### Verso un'intelligenza artificiale più interpretabile
Un aspetto sempre più rilevante nello sviluppo dell’intelligenza artificiale è la possibilità di rendere i modelli **più interpretabili**, senza rinunciare alla loro efficienza. L’obiettivo è quello di sviluppare **modelli di AI che possano fornire spiegazioni per le loro decisioni**, permettendo così una maggiore trasparenza nei risultati.
Questa esigenza ha portato alla nascita di una branca della ricerca focalizzata su tecniche che consentano di **comprendere meglio il funzionamento interno dei modelli neurali**. Non si tratta di sostituire gli attuali modelli avanzati, ma di trovare strategie per interpretarli meglio, rendendo più chiaro il processo che porta alla generazione delle risposte.
###### Approfondimento sulle tecniche di interpretabilità
Nella prossima sessione verranno introdotte alcune **tecniche di interpretabilità dell’intelligenza artificiale**, con una breve panoramica sui principali approcci utilizzati in questo campo. Successivamente, si discuterà del progetto, analizzando le metodologie che saranno impiegate per svilupparlo e le tecniche che si riveleranno più utili nel contesto applicativo.

[^1]: Quasi come una sorta di regressione, però su contenuti informativi a matrice non numerici

[^2]: Ma non con gli stessi identici valori all'interno della matrice

[^3]: Crea uno spazio latente $Z$ a partire da un input di riferimento $D_{in}$

[^4]: Crea una matrice in output $D_{out}$ rispetto allo spazio latente $Z$ di riferimento

[^5]: (stato di transizione latente)

[^6]: Marco de Crea core. Peggio dei matematici **ricchioni** che hanno sviluppato una RNN per sta cacata mannaggia la troia: l'unica cosa che predice è il numero di cazzi che prendono in culo
