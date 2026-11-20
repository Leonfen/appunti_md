# Integrazione dei segnali e generazione degli spike
Quando un neurone riceve un impulso in ingresso da un altro neurone, questo provoca una risposta elettrica. Se più impulsi arrivano contemporaneamente, le risposte si sommano, integrando così l'effetto complessivo degli spike in ingresso. 
Una volta che questa somma, nota come **potenziale di membrana** raggiunge una soglia prestabilita, si verifica un evento di superamento della soglia, il quale determina l'emissione di un nuovo spike in uscita. 
Nel modello descritto, gli impulsi sono considerati semplici eventi:
- Tutti hanno la stessa forma
- L'informazione non è contenuta nella forma dell'impulso, ma nella presenza o assenza di uno spike
Una volta generato uno spike, la membrana entra in uno stato refrattario, per poi ripristinarsi e poter ripetere nuovamente il processo. 
## Meccanismi biofisici della generazione degli spike
Altra domanda fondamentale è: **quali sono i meccanismi biologici, biofisici e chimici che generano gli spike**?
Come tutte le cellule, anche i neuroni sono circondati da una **membrana cellulare** che contiene delle **canaline ioniche (ion channels)**
Queste canaline possono aprirsi o chiudersi, permettendo il passaggio di ioni all'interno o all'esterno della cellula. Poiché gli ioni hanno una carica elettrica, il loro movimento modifica la distribuzione di carica e quindi il **potenziale di membrana**
Quando tale variazione è sufficientemente ampia, si genera il **potenziale d'azione**. 
### Modello di Hodgkin-Huxley
Questo meccanismo biofisico è formalizzato nel **modello di Hodgkin-Huxley**, elaborato da due neuroscienziati, Alan Hodgkin e Andrew Huxley, i quali ricevettero il premio nobel. 
Il modello descrive in modo matematico e sperimentale la dinamica del potenziale d'azione, includendo due elementi fondamentali:
- **Canali ionici**, che permettono il flusso passivo degli ioni
- **Pompe ioniche**, che utilizzano energia per creare un gradiente di concentrazione ionica.
#### Differenze di concentrazione e potenziale di membrana
Le pompe ioniche trasportano attivamente specifici tipi di ioni all'esterno e altri all'interno della cellula, generando così una **differenza di concentrazione** tra l'ambiente intracellulare e quello extracellulare.
Questa differenza di concentrazione, di per sé, è già in grado di generare una differenza di potenziale.
Per comprendere questo fenomeno, consideriamo un'analogia con la distribuzione delle molecole nell'atmosfera terrestre.
##### Analogia con la distribuzione delle molecole nell'aria
L'aria contiene molecole in costante movimento
Quando ci si sposta in alta montagna, la densità di queste molecole diminuisce: alla base di una montagna (0 m) l'aria è molto più densa rispetto a 4000m di altitudine.
Questa diminuzione della densità con l'altitudine segue una **distribuzione di Boltzmann**, che in fisica descrive l'equilibro delle particelle in un campo di forze.
Se una molecola di massa $m$ viene sollevata di un'altezza $h$, essa acquisisce un'energia potenziale $E$, pari a: $$E = mgh$$Dove:
- $g$ è l'accelerazione di gravità
- $h$ è l'altezza
La densità delle molecole $n(h)$ a un'altezza $h$ è proporzionale a: $$n(h) \propto e^{-\frac{E}{k_{b}T}} = e^{-\frac{mgh}{k_{B}T}}$$Dove:
- $k_{B}$ è la costante di Boltzmann
- $T$ è la temperatura assoluta.
#### Applicazione agli ioni
Lo stesso principio vale anche per le particelle cariche (ioni), ma invece della forza gravitazionale si considera un **potenziale elettrico**.
In un campo elettrico, la distribuzione degli ioni segue ancora una legge di tipo Boltzmann, con un'energia potenziale determinata dalla carica elettrica $q$ dell'ione e dal potenziale elettrico $V$: $$E =qV$$La distribuzione degli ioni è quindi: $$n(V) \propto e^{-\frac{q^V}{k_{B}T}}$$Questa differenza di concentrazione e potenziale è ciò che permette ai neuroni di generare e propagare i potenziali d'azione.
### Energia di potenziale e distribuzione degli ioni
Abbiamo visto che una differenza di concentrazione può generare spontaneamente una differenza di potenziale elettrico, seguendo una legge di distribuzione di tipo Boltzmann.
Nel caso degli ioni, il potenziale elettrico $V$ svolge un ruolo analogo all'altezza $h$ per le molecole nell'atmosfera: gli ioni tendono a distribuirsi in modo da minimizzare l'energia complessiva, ma la presenza di cariche elettriche e di canali selettivi crea un gradiente persistente. 
#### Pompa sodio-potassio e potenziale di riposo
Nel neurone, una delle principali pompe ioniche è la **pompa sodio-potassio (Na+/K+)**, che sposta attivamente:
- 3 ioni sodio verso l'esterno della cellula
- 2 ioni potassio verso l'interno della cellula
Questo processo richiede energia (ATP) e determina un **potenziale di riposo** di circa **-70mV**, con l'interno della cellula più negativo rispetto all'esterno.
#### Dinamica del potenziale di membrana
L'attività dei canali ionici e delle pompe crea una corrente elettrica. 
Applicando la legge di Kirchhoff per il bilancio delle correnti, si può modellare la membrana come un condensatore $C_{m}$ attraversato da correnti ioniche.
L'equazione generale per il potenziale di membrana $V_{m}$ è: $$C_{m} \frac{dV_{m}}{dt} = -(I_{Na} + I_{K} + I_{L} - I_{\text{app}})$$Dove:
- $I_{Na}$: corrente dovuta a ioni sodio
- $I_{K}$: corrente dovuta agli ioni potassio
- $I_{L}$: corrente di perdita (leak)
- $I_{\text{app}}$: eventuale corrente applicata esternamente
### Modello di Hodgkin-Huxley
Hodgkin e Huxley introdussero un modello dettagliato per le correnti ioniche 
Le correnti per sodio e potassio sono regolate da **conduttanze variabili nel tempo** e **dipendenti dal potenziale**: $$\begin{gather}
I_{Na} = g_{\text{Na}}m^3h(V_{m} - E_{\text{Na}}) \\
I_{K} = g_{K}n^4(V_{m} - E_{K}) \\
I_{L} = g_{L}(V_{m} - E_{L})
\end{gather}$$Dove:
- $g_{Na}, g_{K}, g_{L}$ sono le conduttanze massime rispettivamente per Na, K e il canale di perdita
- $E_{Na}, E_{K}, E_{L}$ sono i potenziali di equilibrio per ciascun tipo di ione
- $m, h, n$, sono variabili di stato (gating variables) che rappresentano la probabilità di apertura dei canali. 
#### Variabili di stato e dinamica dei canali
Le variabili $m, h, n$ seguono dinamiche descritte da equazioni differenziali del primo ordine: $$\frac{dx}{dt} = \alpha_{x}(1-x) - \beta_{x}x$$Dove $x \in \{ m, h, n \}$.
I coefficienti $\alpha_{x}$ e $\beta_{x}$ dipendono dal potenziale di membrana e sono ricavati sperimentalmente. 
Le soluzioni di queste equazioni permettono di determinare come i canali si aprono e chiudono in funzione del tempo e del potenziale, rendono possibile simulare l'intero processo di generazione del potenziale d'azione. 
### Significato biologico del modello
Questo modello è un punto di svolta nella neuroscienza teorica e computazionale perché:
- Permette di simulare il comportamento elettrico dei neuroni
- Spiega quantitativamente la forma e la propagazione degli spike
- Fornisce una base per modelli successivi semplificati (es. modelli di tipo integrate-and-fire)
Grazie a Hodgkin e Huxley, oggi possiamo comprendere fenomeni biofisici microscopici (movimento di ioni) generino comportamenti macroscopici osservabili (potenziali d'azione e trasmissione dell'informazione nel cervello). 
### Energia di una particella carica in un potenziale
Consideriamo una particella con carica $Q$ immersa in un potenziale elettrico $U$. 
L'energia associata a questa particella è data dalla relazione: $$E = Q \cdot U$$Questa relazione mostra che l'energia aumenta linearmente con il potenziale quando la carica $Q$ è fissa. 
Per le particelle cariche, la densità di distribuzione segue una legge esponenziale analoga a quella già vista per particelle neutre soggette a un campo gravitazionale, ma con il potenziale elettrico al posto dell'altezza. 
#### Struttura del neurone e ruolo delle pompe ioniche
Il neurone presenta tipicamente una forma piramidale, da cui il nome **neurone piramidale**. 
E' costituito da:
- **dendriti**, che ricevono i segnali in ingresso
- **soma** o corpo cellulare
- **assone**, che trasmette il segnale in uscita.
A livello microscopico, la membrana del neurone contiene diverse proteine specializzate, tra cui:
- **canali ionici**
- **pompe ioniche**, responsabili del trasporto attivo di ioni
Una delle pompe più rilevanti è la pompa sodio-potassio, che:
- Spinge gli ioni sodio (Na+) verso l'esterno della cellula
- Spinge gli ioni potassio (K+) verso l'interno
Di conseguenza:
- All'interno si trova una **bassa concentrazione di sodio** e una **alta concentrazione di potassio**
- All'esterno si trova una **alta concentrazione di sodio** e una **bassa concentrazione di potassio**
#### Differenze di concentrazione e potenziale elettrico
Focalizziamoci inizialmente sul sodio (Na+)
All'esterno della membrana esiste una **elevata densità di sodio $N_{2}$**, mentre all'interno la densità $N_{1}$ è bassa. 
Questo squilibrio di concentrazione può essere descritto utilizzando una distribuzione di tipo Boltzmann: $$N \propto e^{ - \frac{QU}{kT}}$$Dove:
- $k$ è la costante di Boltzmann
- $T$ la temperatura assoluta
Per confrontare l'interno e l'esterno della cellula: $$\frac{N_{1}}{N_{2}} = e^{ - \frac{Q(U_{1} - U_{2})}{kT}}$$Prendendo il logaritmo naturale di entrambi i lati: $$\ln\left( \frac{N_{1}}{n_{2}} \right) = - \frac{Q(U_{1} - U_{2})}{kT}$$Risolviamo ora per la differenza di potenziale $\Delta U = U_{1} - U_{2}$: $$\Delta U = U_{1} - U_{2} = - \frac{kT}{Q}\ln\left( \frac{N_{1}}{N_{2}} \right)$$
#### Equilibrio elettrochimico
Le pompe ioniche **creano attivamente una differenza di concentrazione**.
Il sistema raggiungerebbe uno stato di equilibrio se questa differenza di concentrazione fosse bilanciata da una corrispondente differenza di potenziale calcolata dalla formula precedente. 
In altre parole:
- La pompa sodio-potassio crea un gradiente di concentrazione
- Questo gradiente genera una differenza di potenziale necessaria per mantenere l'equilibrio elettrochimico. 
#### Potenziali di equilibrio per sodio e potassio
Applicando la formula alle concentrazioni tipiche di sodio, si ottiene un **potenziale di equilibrio**: $$E_{\text{Na}} \approx +50\text{mV} \sim + 70\text{mV}$$Analogamente, per il potassio (che ha un'alta concentrazione interna e bassa concentrazione esterna), si ottiene: $$E_{K} \approx -70 \text{mV} \sim - 85\text{mV}$$Questi valori sono essenziali per la comprensione del **potenziale di riposo** del neurone e per il meccanismo di generazione dei potenziali d'azione. 
### Differenze di concentrazione e potenziale di inversione
Le pompe ioniche, creando una differenza di concentrazione tra l'interno e l'esterno della cellula, inducono sempre una differenza di potenziale elettrico. Questo risultato è una conseguenza diretta della distribuzione di Boltzmann e porta a un concetto fondamentale: **il potenziale di inversione** (*reversal potential*).
Per un singolo tipo di ione, come il sodio (Na+), esiste un potenziale al quale il flusso netto attraverso la membrana è nullo. Questo potenziale di equilibrio, o **potenziale di inversione**, si calcola utilizzando l'**equazione di Nernst**, ampiamente usata in biofisica, biochimica e chimica fisica: $$E_{\text{ion}} = \frac{kT}{Q}\ln\left( \frac{[\text{ion}]_{\text{out}}}{\text{ion}_{\text{in}}} \right)$$
#### Proteine di membrana: pompe ioniche e canali ionici
La membrana cellulare contiene diversi tipi di proteine:
- **pompe ioniche**, che creano gradienti di concentrazione (ad esempio, la pompa sodio-potassio)
- **canali ionici**, che permettono il passaggio selettivo degli ioni attraverso la membrana
I canali ionici non sono tutti uguali: alcuni sono selettivi per il sodio, altri per il potassio, altri ancora per cloro o altri ioni. 
Nell'esperimento classico di Hodgkin e Huxley sul **grosso assone del calamaro** si osservano principalmente due tipi di canali: 
1. **Canale del sodio Na+**
2. **Canale del potassio K+**
Altri canali minori vengono trattati come un'unica entità detta **canale di perdita** (*leak channel*).
#### Verso il modello di Hodgkin-Huxley
Per costruire il modello di Hodgkin e Huxley (HH), rappresentiamo la membrana come:
- **due canali principali** (sodio e potassio)
- un **canale di perdita**
- una **capacità elettrica** che rappresenta la natura isolante della membrana al di fuori dei canali
##### Correnti in gioco
Se uno sperimentatore inietta una corrente $I_{\text{ext}}$ nella cellula, questa può
1. Caricare la **capacità di membrana** $C_{m}$
2. Fluire attraverso il **canale del sodio**
3. Fluire attraverso il **canale del potassio**
4. Fluire attraverso il **canale di perdita**. 
#### Batterie di Nernst e potenziali di inversione
Le pompe ioniche creano differenze di concentrazione, che corrispondono a un **potenziale di equilibrio** per ciascun tipo di ione.
Questa condizione può essere rappresentata come una **batteria** posta in serie con ogni canale ionico: 
- Per il sodio, la batteria ha un potenziale $E_{\text{Na}}$
- Per il potassio, un potenziale $E_{K}$
- Per il canale di perdita, un potenziale $E_{L}$
Questi potenziali di inversione derivano direttamente dall'equazione di Nernst e, in ultima analisi, dal lavoro delle pompe ioniche che mantengono i gradienti di concentrazione. 
### Equivalente circuitale della membrana
Il modello elettrico equivalente della membrana può essere rappresentato come:
- Una **capacità** $C_{m}$
- Tre **conduttanze** $g_{\text{Na}}, g_{K}, g_{L}$, ciascuna associata alla sua batteria di Nernst
Applicando la **legge di conservazione della corrente**, otteniamo l'equazione fondamentale: $$I_{\text{ext}} = C_{m} \frac{dV_{m}}{dt} + I_{\text{Na}} + I_{K} + I_{L}$$Dove:
- $I_{\text{Na}} = g_{\text{Na}} (V_{m} - E_{\text{Na}})$
- $I_{\text{K}} = g_{\text{K}} (V_{m} - E_{\text{K}})$
- $I_{\text{L}} = g_{\text{L}} (V_{m} - E_{\text{L}})$
Questa rappresentazione è la base per il modello di Hodgkin-Huxley. 
#### Corrente capacitiva
La capacità elettrica di un condensatore è definita come: $$C = \frac{Q}{U}$$Dove $C$ è la capacità, $Q$ la carica accumulata e $U$ la differenza di potenziale. 
Derivando rispetto al tempo, otteniamo la **corrente capacitiva**: $$I_{C} = C \frac{dU}{dt}$$Questa è la corrente necessaria per caricare la membrana cellulare quando la differenza di potenziale varia. 
#### Canali ionici e differenze di potenziale
Consideriamo ora un singolo canale ionico, ad esempio quello del sodio (Na+). 
Il potenziale totale della membrana è indicato con $U$, mentre il potenziale di equilibrio specifico per il sodio è $E_{\text{Na}}$
La differenza di potenziale attraverso il canale è quindi: $$U - E_{\text{Na}}$$Lo stesso concetto si applica al canale del potassio, con differenza $U - E_{K}$, e al canale di perdita (leak), con differenza $U - E_{L}$
#### Resistenze variabili e conduttanze
I canali ionici non sono resistenze fisse. Possono essere **aperti** o **chiusi**:
- Quando il canale è aperto, la sua resistenza è ridotta, ma mai nulla
- Quando il canale è chiuso, la sua resistenza diventa molto alta. 
Per comodità si utilizza la **conduttanza** $g = \frac{1}{R}$, che rappresenta la capacità del canale di far passare la corrente.
Ogni canale ionico possiede una **conduttanza massima** $\bar{g}$ raggiungibile quando il canale è completamente aperto. 
#### Variabili di Gating: $m, h, n$
Hodgkin e Huxley introdussero variabili addizionali per descrivere la probabilità che un canale fosse aperto o chiuso:
- $m$ e $h$ per il canale del sodio
- $n$ per il canale del potassio
Queste variabili agiscono come "porte" (gates) e modulano la conduttanza effettiva dei canali:
- Per il sodio: $$g_{Na} = \bar{g}_{Na}m^3h$$
- Per il potassio: $$g_{K} = \bar{g}_{K}n^4$$
Il canale di perdita viene trattato come una semplice resistenza ohmica con conduttanza costante $g_{L}$
#### Dinamica delle variabili di gating
Le variabili $m, h$ e $n$ evolvono nel tempo secondo equazioni differenziali di primo ordine: $$\frac{dx}{dt} = \frac{x_{\infty}(U) - x}{\tau_{x}(U)}$$
Dove $x \in \{ m, h, n \}$, con:
- $x_{\infty}(U)$: valore di equilibrio (dipendente dal potenziale di membrana $U$)
- $\tau_{x}(U)$: costante di tempo (anch'essa dipendente da $U$)
Queste equazioni descrivono un comportamento di rilassamento: 
- Se $x = x_{\infty}(U)$, la variabile è in equilibrio e non cambia più
- Se $x > x_{\infty}(U)$, la dinamica la riduce verso il suo valore target
- Se $x < x_{\infty}(U)$, la dinamica la incrementa. 
##### Risultati di Hodgkin e Huxley
Hodgkin e Huxley determinarono sperimentalmente le funzioni $x_{\infty}(U)$ e $\tau_{x}(U)$ per ciascun canale. 
Scoprirono che 
- **il valore di equilibrio $x_{\infty}$ dipende dal potenziale di membrana momentaneo**
- **La velocità di adattamento (costante di tempo $\tau_{x}$) dipende anch'essa dal potenziale**
Questi risultati permisero di costruire un modello matematico che univa:
1. **La conservazione della corrente totale nella membrana**
2. **L'apertura e chiusura dinamica dei canali ionici**
Il passo innovativo fu mostrare come le **resistenze di membrana non siano costanti**, ma dipendano dinamicamente dalla storia elettrica della cellula attraverso le variabili $m, h, n$.
### Equazione generale della dinamica di membrana
L'equazione fondamentale che descrive la dinamica del potenziale di membrana può essere riscritta ponendo la corrente capacitiva sul lato sinistro e le correnti ioniche sul lato destro. In particolare: $$C \frac{dU}{dt} = I_{\text{stim}} - \sum I_{\text{ion}}$$Dove:
- $C \frac{dU}{dt}$ è la corrente capacitiva
- $I_{\text{stim}}$ è la corrente di stimolazione applicativa
- $\sum I_{\text{ion}}$ è la somma delle correnti che attraversano i diversi canali ionici
Questa è la forma standard dell'equazione del modello di Hodgkin-Huxley. La complessità risiede nella descrizione dei canali ionici, che è catturata dai termini $I_{\text{Na}}, I_{K}, I_{L}$
#### Correnti ioniche
La suddivisione delle correnti avviene come segue
- **Corrente di sodio** $I_{\text{Na}}$
- **Corrente di potassio** $I_{k}$
- **Corrente di perdita (leak)**: $I_{k}$
L'equazione complessiva può essere quindi scritta come: $$C \frac{dU}{dt} = I_{\text{stim}} - (I_{\text{Na}} + I_{K} + I_{L})$$
#### Dinamica delle variabili di gating
Ciascun canale è modulato da variabili di gating, come $m, h, n$, che seguono la stessa struttura dinamica: $$\frac{dx}{dt} = \frac{x_{\infty}(U) - x}{\tau_{x}(U)}$$dove $x \in \{ m, h, n \}$.
Questa variabili tendono a raggiungere un valore target $x_{\infty}(U)$, dipendente dal potenziale di membrana, con una velocità determinata dalla costante di tempo $\tau_{x}(U)$, anch'essa dipendente dal potenziale. 
##### Esempio: variabile $n$ (Potassio)
Consideriamo la variabile $n$, associata al canale del potassio. 
- Se il potenziale $U$ è elevato, il valore target $n_{\infty}(U)$ tende a 1
- Ciò significa che la conduttanza del canale si avvicina alla sua conduttanza massima: $$g_{K} = \bar{g}_{K}n^4 \quad \text{con} \quad n \to 1$$E quindi il canale risulta aperto. 
Tuttavia, l'apertura non è istantanea: la variabile $n$ impiega un certo tempo per avvicinarsi a $n_{\infty}$. Questo tempo è determinato da $\tau_{n}(U)$.
Per valori elevati di $U$, ad esempio, $n$ tende verso 1 in circa 10ms. 
#### Differenze tra $m$ e $h$
- La variabile $m$ mostra una dinamica simile a $n$: per potenziali elevati tende ad aprire il canale del sodio
- La variabile $h$, invece, ha un andamento opposto: per potenziali elevati tende a chiudere il canale del sodio. 
Questa complementarietà tra $m$ e $h$ è cruciale per descrivere il comportamento del sodio durante il potenziale d'azione. 
#### Astrazione e modelli generici
Per semplificare l'analisi, le curve di dipendenza delle variabili ($x_{\infty}(U)$ e $\tau_{x}(U)$) possono essere sostituite con funzioni approssimate, ad esempio:
- **Curve spezzate lineari**
- **Funzioni a gradino**
In tal modo si ottiene un modello più astratto di canale ionico, non più il modello completo di Hodgkin-Huxley, ma un **modello generico di canale ionico**. 
Le variabili introdotte (che possiamo chiamare $R$ e $S$) seguono la stessa struttura dinamica: $$\frac{dx}{dt} = \frac{x_{\infty}(U) - x}{\tau_{x}(U)}$$ma con funzioni semplificate per descrivere il comportamento in funzione del potenziale. 
#### Modello di Hodgkin-Huxley: approfondimento
L'equazione principale comprende tre contributi fondamentali: 
- La **corrente del sodio**, modulata da variabili di gating che controllano l'apertura e la chiusura dei canali
- La **corrente del potassio**
- La **corrente di perdita (leak)**
In particolare, per il sodio, il comportamento dipende da due variabili di gating: $m$ e $h$.
La variabile $m$ tende ad assumere il valore $m_{0}$, che per valori elevati del potenziale di membrana si avvicina a 1. Ciò significa che, a tensioni elevate, $m$ aumenta rapidamente verso la nuova condizione di equilibrio. La velocità con cui avviene questa transizione è determinata dalla costante di tempo $\tau_{m}$, che risulta essere molto piccola, cioè più rapida rispetto a $\tau_{h}$. 
Al contrario, la variabile $h$, responsabile della chiusura del canale del sodio, tende a 0 per valori elevati di potenziale. Questo andamento opposto tra $m$ e $h$ è cruciale per la generazione e il controllo del potenziale d'azione. 
#### Problema della soglia
A questo punto emerge una domanda fondamentale: **dove si trova la soglia di attivazione del neurone nel modello di Hodgkin-Huxley**?
Nei modelli neuronali semplificati, la dinamica è descritta come segue:
- Il potenziale di membrana cresce
- Quando raggiunge una certa soglia prestabilita, si genera un potenziale d'azione (spike)
Tuttavia, nel modello di Hodgkin-Huxley la situazione è più complessa: abbiamo un sistema di equazioni differenziali continue. La questione diventa quindi:
- **Esiste una soglia intrinseca all'interno di queste equazioni?**
- **Se si, come può essere definita**
#### Simulazioni numeriche e risultati storici
Per rispondere a questo interrogativo, Hodgkin e Huxley ricorsero a simulazioni numeriche. Nei primi anni '50, le integrazioni venivano eseguite con calcolatori meccanici molto semplici: ad ogni iterazione era necessario "azionare la manovella" per ottenere il passo successivo. 
Nonostante la limitata tecnologia, riuscirono a integrare le equazioni e a mostrare che, applicando una corrente costante, il neurone rispondeva con una sequenza di impulsi periodici (spikes). 
La frequenza degli spike, definita come l'inverso del periodo ($f = \frac{1}{T}$), dipendeva dall'ampiezza della corrente applicata. 
- Per correnti sufficientemente intense, il neurone scaricava a circa 60Hz
- Per correnti più deboli, invece, non si osservava alcuna attività. 
Da qui si può definire un **valore critico della corrente costante**, al di sopra del quale il neurone passa da uno stato di silenzio a uno stato di scariche periodiche. Questo valore rappresenta la **soglia di corrente per la scarica ripetitiva**.
#### Stimolazione a impulsi brevi
Un altro approccio consiste nello stimolare il neurone con un **impulso di corrente breve**, anziché con una corrente costante. 
Ad esempio, considerando un impulso di durata pari a 1ms e con ampiezza di 7 unità arbitrarie. 
In questo caso:
- Il neurone genera un potenziale d'azione completo: il potenziale di membrana si innalza fino a circa +100mV, partendo da un valore di riposo prossimo a 0 (tra -5mV e +5mV).
Se invece l'ampiezza dello stesso impulso è leggermente ridotta, ad esempio a 6.9 unità, il neurone **non genera alcuno spike**: la risposta torna semplicemente verso il potenziale di riposo. 
Questo comportamento mostra chiaramente l'esistenza di una **soglia di eccitabilità**, definita in relazione all'ampiezza dello stimolo. 
#### Dipendenza dalla durata dello stimolo
Tuttavia, un interrogativo più sottile riguarda la durata dello stimolo. Cosa accade se, anziché 1ms, l'impulso ha durata di 0.5ms? La soglia rimane la stessa o cambia?
La domanda mette in luce un aspetto importante:
- La soglia non dipende unicamente dall'**ampiezza della corrente**
- Dipende anche dalla **durata dello stimolo**
Da ciò deriva che non si può semplicemente parlare di "soglia di corrente" o di "soglia di tensione", ma piuttosto di un **fenomeno dinamico intrinseco al sistema di equazioni differenziali**. 
#### Ruolo delle equazioni di Hodgkin-Huxley
Il modello di Hodgkin-Huxley è descritto da un sistema di equazioni differenziali accoppiate: 
- Per il potenziale di membrana $U$: $$C \frac{dU}{dt} = I_{\text{stim}} - (I_{\text{Na}} + I_{K} + I_{L})$$
- Per le variabili di gating $m, h, n$: $$\frac{dx}{dt} = \frac{x_{\infty}(U) - x}{\tau_{x}(U)} \quad \text{con} \quad x \in \{ m, h, n \}$$Dove:
	- $m$ regola l'apertura dei canali del sodio
	- $h$ regola la chiusura degli stessi
	- $n$ controlla l'apertura dei canali del potassio
Le soluzioni di queste equazioni sono **continue e lisce nel tempo**: non esiste un punto di discontinuità che identifichi chiaramente una soglia. Piuttosto, la soglia emerge come un fenomeno collettivo, risultante dall'interazione tra la dinamica del potenziale e quella delle variabili di gating. 
#### Analisi qualitativa
Per comprendere meglio la natura della soglia, si può ricorrere a un'analisi qualitativa tramite grafici. Consideriamo l'asse del potenziale $U$ e tracciamo la curva di equilibrio $m_{\infty}(U)$, che ha come valore massimo 1. 
Questa rappresentazione permette di visualizzare come le variabili di gating rispondono al potenziale di membrana e come, a seconda della condizione iniziale e dell'intensità dello stimolo, il sistema può convergere verso lo stato di riposo o verso la generazione di un potenziale d'azione. 
#### Analisi qualitativa del canale sodio
Per quanto riguarda la variabile $h$, il comportamento qualitativo è simile a quello di $M$, ma è invertito. Possiamo rappresentare $h_{0}(u)$ con una curva rossa, mentre $M_{0}(u)$ rimane quella di riferimento per $M$. Queste due variabili insieme determinano l'apertura del canale sodio. 
Se consideriamo un potenziale di membrana costante, possiamo osservare quanto segue
- Per un potenziale molto basso, il canale è chiuso perché $M \approx 0$
- Per un potenziale molto alto, il canale è chiuso perché $h \approx 0$
- Solo in un regime intermedio è possibile un'apertura parziale. 
Pertanto, con un potenziale costante ai valori estremi, il canale rimane chiuso. Abbiamo regolato i punti zero in modo tale che il potenziale di riposo sia approssimativamente zero. Al riposo: 
- $M$ è piccolo, ad esempio circa 0.1, quindi $M^3 \approx 0.001$, indicando che il canale sodio è quasi chiuso. 
- $h \approx 1$
In sintesi, per un potenziale costante, non si osservano dinamiche interessanti dei canali. 
#### Risposta a un impulso di corrente breve
Ora consideriamo un impulso di corrente breve come stimolo. La durata può essere di 0.5-1 millisecondo, e l’equazione di base del modello Hodgkin-Huxley descrive come la tensione evolve nel tempo: $$C_{m} \frac{dV}{dt} = I_{\text{stim}} - I_{\text{ion}}$$Prima dell'impulso, la membrana è a riposo e i canali sodio e potassio sono praticamente chiusi. La tensione è quindi $V \approx 0$. 
Quando applichiamo un impulso breve:
- Il canale non ha il tempo di aprirsi significativamente, quindi tutta la corrente iniziale va a caricare la capacità della membrana. 
- Questo produce un incremento immediato della tensione ($\Delta V$)
##### Apertura parziale del canale sodio
Se l'impulso è sufficiente a spostare la tensione a un nuovo valore $V_{\text{nuovo}}$, la variabile $M$ tenderà rapidamente a $M_{0}(V_\text{nuovo})$ grazie alla sua costante di tempo piccola. 
- Ad esempio, se $M \approx 0.5$, allora $M^3 \approx 0.125$, indicando una parziale apertura del canale. 
- Questo determina un flusso positivo di ioni sodio verso l'interno della cellula. 
Questo aumento di carica positiva nella cellula causa un ulteriore incremento della tensione, generando un **meccanismo di retroazione positiva**:
1. La tensione aumenta
2. $M$ si apre di più
3. Più sodio entra nella cellula
4. La tensione aumenta ulteriormente. 
Questo ciclo porta a un'esplosione rapida della tensione, tipica dell'inizio di un potenziale d'azione. 
#### Limitazione dell'escalation della tensione
Se il processo fosse illimitato, la tensione diverrebbe infinita. Tuttavia, nel neurone l'aumento della tensione è arrestato dal **potenziale di inversione per il sodio** ($E_{\text{Na}}$), che stabilizza il sistema e interrompe la retroazione positiva. 
In questo modo, il neurone evita un'esplosione elettrica e genera un potenziale d'azione fisiologicamente corretto. 
#### Limitazione della crescita del potenziale d'azione
Quando la tensione $U$ si avvicina al potenziale di inversione ($E_{\text{Na}}$), la corrente sodio diminuisce progressivamente. Se la tensione superasse il potenziale di inversione, la corrente si invertirebbe, cosa che in realtà non accade mai. 
Quindi, anche se inizialmente la tensione cresce rapidamente, la crescita è limitata per due motivi principali:
1. **Potenziale di inversione**: il flusso di ioni sodio diminuisce man mano che $U$ si avvicina a $E_{\text{Na}}$, impedendo alla tensione di crescere illimitatamente. 
2. **Chiusura del canale**: la variabile di gating $H$ tende a zero quando la tensione è molto alta. Poiché l'apertura del canale del sodio è proporzionale a $M \cdot H$, il canale si richiude, bloccando ulteriormente la crescita. 
In sintesi, la soglia per la generazione del potenziale d'azione è implicita nella dinamica della variabile $M$, mentre la sua ampiezza è limitata sia dal potenziale di inversione che dalla chiusura dei canali stessi. 
#### Ruolo della corrente di fuga e dei canali potassio
Quando il canale sodio si richiude, la tensione tende a tornare verso il valore di riposo. Questo è favorito anche dalla resistenza di fuga ($R_{\text{leak}}$) della membrana. 
Tuttavia, il ritorno rapido è principalmente mediato dalla variabile $N$, che controlla l'apertura dei canali potassio. 
- Se la tensione è molto alta, $N$ aumenta, aprendo i canali potassio. 
- Il potassio, concentrato all'interno della cellula, esce seguendo il gradiente elettrochimico, riportando la tensione verso valori più negativi e generando eventualmente un'iperpolarizzazione dopo il picco del potenziale d'azione. 
Questo ciclo di apertura e chiusura dei canali sodio e potassio descriva l'intera dinamica della generazione del potenziale d'azione, come formalizzato nel modello di Hodgkin-Huxley. 
#### Biologia dei canali ionici nel modello di Hodgkin-Huxley
Il modello Hodgkin-Huxley integra due tipi principali di canali:
1. **Canale sodio** ($\text{Na}^+$): controlla la fase ascendente del potenziale d'azione
2. **Canale potassio** ($K^+$): controlla la fase di ritorno e l'eventuale iperpolarizzazione. 
Le variabili di gating ($m, n, h$) giocano un ruolo cruciale nel determinare la dinamica temporale dell'apertura e chiusura dei canali. 
#### Misurazione delle variabili di gating
Come hanno fatto Hodgkin e Huxley a determinare queste variabili? Un approccio sperimentale consisteva nel bloccare farmacologicamente tutti i canali eccetto uno:
- Ad esempio, usando un blocco selettivo dei canali sodio, si può studiare solo la dinamica dei canali potassio, e viceversa.
- Dopo aver isolato un canale, si manipola la tensione della membrana: si fa un salto di tensione verso un nuovo valore e la si mantiene costante.
Attraverso questi esperimenti, è possibile misurare la risposta temporale della corrente ionica e risalire ai valori e alle costanti di tempo delle variabili di gating.
##### Dinamica dei canali potassio
Nelle esercitazioni successive, si studiano i canali potassio in modo simile a quanto fatto con i canali sodio. 
- Si applica uno **step di tensione** e si osserva la risposta della corrente potassio
- Da queste curve sperimentali, si possono determinare la costante di tempo della variabile $N$ e la sua potenza nel modello ($n^4$), che descrive l'apertura cooperativa dei quattro sottounità del canale potassio. 
Hodgkin e Huxley hanno costruito queste curve combinando esperimenti di questo tipo, procedendo "in avanti" dal comportamento osservato dei canali per inferiore le dinamiche interne. 
### Generazione di potenziali d'azione nel modello di Hodgkin-Huxley
Negli esercizi abbiamo osservato diversi modi in cui è possibile generare potenziali d'azione nel modello di Hodgkin-Huxley. Sul piano teorico, se si applica un breve impulso di corrente, si può eccitare uno spike con un'ampiezza tipica di circa 100mV al di sopra del potenziale di riposo. 
Questa osservazione si collega a un punto discusso in precedenza: nella formulazione delle equazioni di Hodgkin e Huxley compare una dipendenza di tipo legge di potenza. Durante gli esperimenti, i due autori misurano funzioni di tempo con un andamento specifico e decisero di linearizzare le equazioni in modo da renderle più facilmente analizzabili. L'unico modo per ottenere una forma lineare era scrivere la corrente come una potenza di una variabile di gating. In questo modo potevano costruire rappresentazioni grafiche semplici e dirette. 
#### Periodo refrattario e recupero
Se dopo il primo spike si applica nuovamente un impulso di corrente della stessa ampiezza, la risposta non è più un potenziale d'azione completo, ma soltanto una piccola deflessione della membrana. 
- Se il secondo impulso viene applicato immediatamente dopo il primo, non si osserva alcuno spike. 
- Se viene applicato con un leggero ritardo, la risposta rimane minima. 
- Solo dopo un intervallo di tempo sufficiente compare nuovamente un potenziale d'azione. 
Questo fenomeno è noto come **refrattarietà**: il neurone ha bisogno di un tempo di recupero prima di poter generare un altro spike. 
Nel modello di Hodgkin-Huxley, la refrattarietà emerge naturalmente dalla dinamica delle variabili di gating:
- La variabile $m$ favorisce l'apertura die canali sodio
- Successivamente, la variabile $h$ chiude i canali e rimane a valori bassi per un certo periodo. 
Finché $h$ non recupera, il neurone non è in grado di generare un nuovo potenziale d'azione, a meno di stimoli molto forti. Questo comportamento non è soltanto un artefatto del modello, ma corrisponde a una proprietà reale dei neuroni biologici. 
#### Sequenze irregolari di spike
Portando il modello di Hodgkin-Huxley su un computer e stimolandolo con una corrente d'ingresso variabile nel tempo, si osservano sequenze irregolari di spike. 
Questo comportamento è sorprendentemente simile a quello registrato nei neuroni reali del cervello. 
- Nel modello, la corrente viene iniettata artificialmente. 
- Nei neuroni biologici, la stessa dinamica deriva dalla somma delle correnti sinaptiche provenienti da migliaia di altre cellule. 
Se si analizza in dettaglio l'andamento della membrana, si notano fluttuazioni sub-soglia guidate dall'input esterno. Queste fluttuazioni non sono rumore, ma la conseguenza diretta della stimolazione. Solo quando si supera un valore critico - la **soglia** - si osserva l'emissione di uno spike.
#### Concetto di soglia: complessità e dipendenza dal contesto
Il concetto di soglia non è assoluto, ma dipende dal tipo di stimolo. Possiamo distinguere diversi paradigmi sperimentali:
1. **Corrente costante**: mantenendo una corrente continua, si può osservare un regime di scariche regolari con una frequenza proporzionale all'ampiezza della corrente. 
2. **Impulso breve**: un breve impulso di corrente può indurre un singolo spike
3. **Corrente a gradino** (**step current**): qui la corrente pasta istantaneamente da un valore iniziale $i_{1}$ a un valore finale $i_{2}$. 
Se indichiamo con $\Delta I = i_{2}-i_{1}$ la dimensione del gradino, il comportamento del neurone dipende non solo dal valore finale $i_{2}$, ma anche dall'ampiezza del salto:
- Se $i_{2} = 7$ partendo da $i_{1} = 6.5$, non si osservano spike, ma solo piccole oscillazioni
- Se invece si raggiunge $i_{2} = 7$ partendo da $i_{1} = 2$, compaiono potenziali d'azione regolari
Questo dimostra che la **storia dello stimolo** è determinante: la risposta neuronale non dipende solo dal valore finale della corrente, ma anche dalla traiettoria con cui tale valore viene raggiunto. 
#### Dinamiche della soglia e risposta neuronale
Consideriamo quindi l'effetto di correnti a gradino con differenti ampiezze. 
Se incremento la corrente di $\Delta I = 1.5$ raggiungendo un valore finale di $I = 2$, il risultato è soltanto una piccola deflessione della membrana, senza generazione di spike. 
Se invece applico un salto più ampio, ad esempio fino a $I = 5$ per poi tornare a $I = 2$, ottengono un singolo spike transitorio: i canali del sodio si aprono momentaneamente, generando un potenziale d'azione e si richiudono rapidamente. 
Questo mostra che non esiste una soglia unica e universale per l'attivazione neuronale. 
La generazione dello spike dipende dal tipo di stimolo: impulso, gradino o andamento lento. 
##### Influenza della dinamica di ingresso
Per un impulso breve, possiamo spiegare perché a una certa ampiezza si verifichi un'apertura esplosiva dei canali del sodio, che poi si interrompe grazie al potenziale di inversione. 
Nel caso di correnti a gradino, a volte si osservano spike e altre no: non basta fissare un valore minimo di corrente o tensione, ma occorre considerare la dinamica complessiva del sistema. 
Caso particolarmente interessante è la **corrente a rampa lenta**, cioè un incremento graduale della corrente. In questo scenario, il neurone può non generare alcuno spike, anche se la corrente raggiunge valori che in condizioni di gradino avrebbero indotto attività ripetitiva. Questo sottolinea che non esiste una soglia assoluta. 
Matematicamente, le equazioni di Hodgkin-Huxley sono un sistema di equazioni differenziali accoppiate. Tali equazioni ammettono soluzioni lisce e continue: $$\frac{dV}{dt} = f(V, m, h, n, I(t))$$Non può dunque esistere una soglia "vera e propria" indipendentemente dal tipo di stimolo. 
#### Soglia apparente e dipendenza dallo satto
In pratica, se utilizziamo un impulso dalla durata di 1ms, possiamo determinare una soglia sperimentale (ad esempio un'ampiezza minima per ottenere uno spike). Tuttavia, se usiamo correnti a gradino o a rampa, troveremo valori diversi. 
La generazione di un potenziale d'azione non dipende solo dal valore istantaneo del potenziale di membrana, ma anche dallo **stato interno delle variabili di gating**, come $m \text{ e } h$, le quali a loro volta dipendono dalla storia del potenziale ai tempi precedenti. 
##### Classi diverse di neuroni
Qui emerge una distinzione importante tra differenti classi di neuroni. 
Nel modello di Hodgkin-Huxley, sotto stimolazione costante o rampa lenta, il neurone resta silente fino a una soglia ben definita, poiché compare un regime di firing ripetitivo con una frequenza finita. La relazione frequenza-corrente (f-I curve) mostra quindi un salto netto. 
Tuttavia, in altre tipologie di neuroni (o modelli alternativi), la transizione può essere continua: la frequenza di scarica cresce gradualmetne da valori molto bassi, fino anche a 1Hz o 0.5Hz. 
### Risposta a impulsi brevi: due scenari
Consideriamo ora correnti impulsive molto brevi, che producono un incremento repentino del potenziale di membrana. Se l'impulso è sufficientemente ampio, viene generato un potenziale d'azione. Ma riducendo progressivamente l'ampiezza, possono verificarsi due scenari diversi:
- **Ritardo crescente nello spike**: l'impulso genera ancora un potenziale d'azione, ma questo compare sempre più tardi man mano che l'ampiezza si riduce
- **Diminuzione dell'ampiezza dello spike**: invece di un ritardo, la risposta diventa più debole, con spike di ampiezza ridotta. 
Entrambe le situazioni sono compatibili con la natura delle equazioni differenziali, che producono soluzioni continue e con transizioni graduali quando si modificano i parametri. 
#### Correnti sinaptiche e integrazione neuronale
Finora abbiamo considerato il caso sperimentale di correnti iniettate direttamente nel neurone. In realtà, all'interno del cervello, i neuroni ricevono stimoli da migliaia di altre cellule attraverso le sinapsi. 
Le sinapsi rappresentano i punti di contatto dove avviene la trasmissione del segnale. Dal punto di vista computazionale, anche qui troviamo canali ionici che possono aprirsi o chiudersi in risposta a segnali chimici. La loro dinamica segue principi simili a quella dei canali descritti dal modello di Hodgkin-Huxley, ma inserita in un contesto di interazione di rete molto più complesso. 
#### Trasmissione sinaptica e apertura dei canali ionici
Quando un potenziale d'azione raggiunge la terminazione presinaptica, viene rilasciato un neurotrasmettitore nello spazio sinaptico. Questo neurotrasmettitore diffonde attraverso la membrana e viene catturato dai recettori della cellula postsinaptica. 
Il legame del neurotrasmettitore con il recettore induce l'apertura di canali ionici sinaptici. La membrana neuronale, in condizioni normali, tende a ritornare al proprio potenziale di riposo, ma la presenza di questi canali modifica temporaneamente tale equilibrio. 
E' importante sottolineare che l'arrivo di uno spike non è equivalente a un impulso di corrente diretto: si tratta piuttosto di una variazione nello **stato dei canali sinaptici**, i quali sono caratterizzati da una **conduttanza** $g(t)$, cioè l'inverso della resistenza. 
#### Conduttanza, potenziale di inversione e dinamica sinaptica
Ogni canale ionico è selettivo per specifici ioni e quindi possiede un proprio **potenziale di inversione** $E_{\text{rev}}$, analogo a una batteria nel modello di Hodgkin-Huxley. 
La corrente sinaptica può essere descritta da: $$I_{\text{syn}(t)} = g(t) \cdot (V_{m}(t) - E_{\text{rev}})$$
- Se il canale è chiuso: $g(t) = 0$
- Se il canale è aperto: $g(t) > 0$, e rimane attivo per un intervallo di tempo proporzionale alla permanenza del neurotrasmettitore sul recettore
In termini modellistici, spesso si assume che al momento dell'arrivo dello spike il canale si apra istantaneamente, segua un'evoluzione temporale (ad esempio un decadimento esponenziale) e successivamente si richiuda: $$g(t) = g_{max}e^{-\frac{t-t_{\text{spike}}}{\tau}} \quad \text{per } t \geq t_{\text{spike}}$$
#### Sinapsi eccitatorie e inibitorie
A seconda del tipo di ione coinvolto e del valore di $E_{\text{rev}}$, distinguiamo due categorie principali:
1. **Sinapsi eccitatorie**
	1. Generano una corrente sinaptica detta **EPSC** (Excitatory Postsynaptic Current)
	2. L'effetto sulla membrana è una **depolarizzazione**, che porta alla formazione di un **EPSP** (Excitatory Postsynaptic Potential)
2. **Sinapsi inibitorie**:
	1. Generano una corrente sinaptica detta **IPSC** (Inhibitory Postsynaptic Current)
	2. L'effetto sulla membrana è un'**iperpolarizzazione**, che produce un **IPSP** (Inhibitory Postsynaptic Potential)
Dal punto di vista modellistico, la differenza dipende dal valore di potenziale di inversione
- Se $E_{\text{rev}}$ è più positivo del potenziale di membrana, il contributo sarà depolarizzante
- Se $E_{\text{rev}}$ è più negativo, il contributo sarà iperpolarizzante. 
#### Corrente vs conduttanza
Per semplificatà, molte volte si tratta l'ingresso sinaptico come un **impuslo di corrente**. 
Tuttavia, la descrizione più accurata è quella basata sulla **conduttanza dinamica** $g(t)$. 
Nel contesto della modellistica computazionale, entrambe le rappresentazioni sono utilizzate:
- **Corrente impulsiva**: utile per modelli semplificati
- **Conduttanza variabile**: più vicina alla biofisica. 
### Dall'assone del calamaro alla corteccia cerebrale
Il modello originale di Hodgkin e Huxley fu sviluppato studiando l'assone gigante del calamaro. Questo assone, di grandi dimensioni, era particolarmente adatto agli esperimenti elettrofisiologici. 
Tuttavia, oggi il nostro interesse principale riguarda i neuroni corticali. Nonostante condividano gli stessi principi biofisici dei canali ionici studianti nel calamaro, i neuroni corticali mostrano una **maggiore diversità di canali**. 
#### Espressione genetica dei canali ionici
Grazie ai progressi nelle neuroscienze molecolari e computazionali, è possibile analizzare il **profilo di espressione** di decine di canali ionici contemporaneamente. 
Ad esempio, studi come quelli condotti nel laboratorio di Henry Markram hanno mostrato che neuroni corticali possono esprimere **30-40 tipi diversi di canali ionici**, identificabili tramite analisi genetiche e trascrittomiche. 
Ogni canale può essere descritto attraverso:
- Potenziale di inversione $E_{\text{rev}}$
- Variabili di gating (apertura/chiusura) come $m$ e $h$
- Dinamiche temporali specifiche
In molti neuroni, solo alcuni canali sono particolarmente espressi. Per esempio, i canali al potassio della famiglia $KV$ giocano un ruolo cruciale nella regolazione del potenziale di membrana e nella frequenza di scarica. 
#### Modelli semplificati di canali ionici
Nella realtà biologica, un neurone può esprimere simultaneamente molti tipi di canali ionici. Tuttavia, per costruire modelli più semplici, è utile considerare solo i canali più rilevanti. Supponiamo quindi di avere un neurone semplificato, in cui identifichiamo come principali alcuni canali di potassio, ad esempio **KV 1.1** e **KV 3.1/3.2**, oltre ai classici canali di sodio. 
In questo caso, al posto del modello di Hodgkin-Huxley originario, possiamo costruire un modello bi-fisico basato su questi specifici canali identificati geneticamente. Lo schema risultante mantiene i canali di sodio, ma introduce più sottotipi di canali di potassio, ciascuno con dinamiche proprie. 
#### Parametri sperimentali per la modellizzazione
Per descrivere matematicamente questi canali, abbiamo bisogno dei dati sperimentali che caratterizzano le variabili di gating. In particolare, per ciascun canale ionico identificato, è necessario conoscere:
- Il valore stazionario della variabile di attivazione o inattivazione, ad esempio: $$n_{\infty}(U)$$
- La costante di tempo che descrive la dinamica di adattamento, funzione del potenziale $$\tau(U)$$
Questi parametri devono essere ricavati sperimentalmente, o forniti da laboratori specializzati. Una volta disponibili, è possibile costruire modelli bi-fisici più complessi, non solo con 3 canali, ma potenzialmente anche con decine. 
### Dinamica del modello con più canali
Consideriamo un modello semplificato con tre canali (un canale di sodio e due di potassio). Se stimoliamo questo modello con una corrente in ingresso dipendente dal tempo, osserviamo la generazione di potenziali d'azione. Come nel modello di Hodgkin-Huxley, possiamo distinguere due regimi:
- Una parte **sottosoglia**, in cui non si osservano spike
- Una parte **soprasoglia**, in cui compaiono spike a intervalli regolari
L'analisi può essere condotta con correnti costanti, correnti a gradino o correnti impulsive. 
#### Tipi di risposta neuronale: comportamento di tipo 1 e tipo 2
Se applichiamo una corrente costante o una rampa lenta di corrente, il comportamento del neurone differisce da quello del modello originale di Hodgkin-Huxley. In questo nuovo modello, infatti, non si osserva una transizione brusca (un "salto") verso il regime di spiking, bensì una curva continua. 
Ad esempio, anche per correnti di piccola ampiezza, il neurone può iniziare a scaricare a bassa frequenza, ad esempio **5 Hz**. Questa curva continua è caratteristica dei **neuroni di tipo 1**. 
Se invece stimoliamo il neurone con un impulso molto breve e di alta intensità (ad esempio un impulso 1 ms), osserviamo la generazione di un potenziale d'azione. Riducendo progressivamente l'ampiezza dell'impulso, l'ampiezza dello spike rimane pressocché costante, ma il tempo di latenza (cioé l'intervallo prima che compaia il picco) aumenta. Questo fenomeno rappresenta un effetto soglia peculiare, anch'esso tipico dei neuroni di tipo 1. 
Il confronto con i **neuroni di tipo 2**, invece, mostra dinamiche diverse e più simile a una transizione netta. In generale, modelli biofisici non presentano una soglia di attivazione "rigida": la generazione dello spike dipende in maniera continua e complessa dalle condizioni di input. 
##### La soglia nei modelli biofisici
Nei modelli semplificati, spesso si assume l'esistenza di una soglia definita: se il potenziale di membrana supera tale valore, si genera uno spike. Tuttavia, lo studio dettagliato delle dinamiche bi-fisiche mediante equazioni differenziali rivela che:
- Non esiste una **soglia di tensione rigida**
- Non esiste una **soglia di corrente netta**
- Il comportamento soglia dipende dal tipo di stimolo applicato. 
Questa prospettiva più realistica è fondamentale nella neuroscienza computazionale, poiché consente di catturare la complessità del comportamento neuronale osservato sperimentalmente. 
#### Verso modelli dettagliati di neuroni
Il modello di Hodgkin-Huxley ha posto le basi per un intero campo della neuroscienza computazionale. Oggi, i ricercatori cercano di costruire modelli dettagliati di neuroni utilizzando dati sui canali ionici identificati geneticamente. Tuttavia, esistono alcune sfide aperte:
- spesso si conosce il tipo di canali, ma non il loro numero,
- manca informazione sulla **densità dei canali** lungo la membrana,
- la distribuzione spaziale dei canali nei dendriti e nei rami dendritici non è sempre nota.
Un neurone reale, infatti, non è un punto isolato, ma ha una complessa **struttura spaziale** fatta di soma, dendriti e assoni. Costruire modelli dettagliati richiede dunque non solo dati sul tipo di canali, ma anche sulla loro posizione.
##### Importanza storica e prospettive
Hodgkin e Huxley hanno ricevuto il Premio Nobel per aver inaugurato questo approccio, che ha permesso di analizzare i canali ionici e di gettare le basi della **neuroscienza computazionale moderna**. Il loro modello rimane tuttora un punto di riferimento, soprattutto per la costruzione di modelli dettagliati.
Tuttavia, nei contesti pratici e in alcune simulazioni, è spesso più conveniente utilizzare modelli semplificati, come quelli visti in precedenza. Questi permettono di catturare le proprietà essenziali del comportamento neuronale senza dover ricorrere a una complessità eccessiva.