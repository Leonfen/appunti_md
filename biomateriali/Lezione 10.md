# Caratterizzazione meccanica dei biomateriali
## Trasmissione del carico e formazione del materiale
La funzione di un materiale biometrico può riguardare sia la trasmissione del carico meccanico che il supporto di una sollecitazione. Questo aspetto è fondamentale perché influenza direttamente il modo in cui il materiale viene processato e formato per svolgere il proprio compito. Quando si analizza la risposta di un materiale a una sollecitazione meccanica, si fa riferimento a concetti come sforzo, deformazione e risposta elastica o plastica.
Poiché si tratta di grandezze vettoriali, sia lo sforzo che la deformazione dovrebbero essere definiti nello spazio tridimensionale. Tuttavia, per semplificare la caratterizzazione meccanica, nella maggior parte dei casi si utilizza una sollecitazione **uniaxiale** applicata lungo un'unica direzione. Questo metodo è comunemente impiegato nei test sperimentali per ottenere dati significativi sulla risposta meccanica dei materiali.
## La macchina per i test di sollecitazione meccanica
Uno strumento fondamentale per lo studio delle proprietà meccaniche dei biomateriali è la macchina di trazione **Instron**, la prima ad essere stata utilizzata per questi test. Questo strumento consente di applicare forze meccaniche uniaxiali sia in **compressione** che in **trazione**.
- **Compressione**: il materiale viene spinto, riducendo la sua lunghezza.
- **Trazione**: il materiale viene tirato, causando un allungamento.
La distinzione tra questi due test è fondamentale per comprendere il comportamento del materiale sotto differenti condizioni di carico.
## Geometrica della provetta e distribuzione delle sollecitazioni
Le provette utilizzate per i test meccanici hanno spesso una forma caratteristica, simile a un osso di cane. Questa geometria non è casuale, ma è studiata per garantire un fissaggio efficace alle estremità e per concentrare le sollecitazioni nella zona centrale.
Le zone rastremate hanno uno scopo ben preciso: assicurare che la forza applicata venga distribuita in modo uniforme lungo l’asse della provetta. In particolare, la lunghezza della provetta è progettata affinché le forze siano distanti dagli estremi, permettendo di ottenere una misurazione accurata della risposta meccanica nella regione centrale.
Nei biomateriali naturali, come pelle o ossa, non sempre è possibile realizzare provette con questa geometria ideale. In questi casi, si adottano delle approssimazioni, ma è sempre importante garantire che la forza applicata abbia una componente principale lungo un'unica direzione per evitare errori nelle misurazioni.
### Comportamento della provetta sotto sforzo
Quando viene applicata una forza di trazione alla provetta, si verifica una sequenza di eventi ben definita:
1. **Allungamento iniziale**: il materiale si estende lungo la direzione della forza applicata.
2. **Riduzione della sezione trasversale**: poiché il volume del materiale rimane costante, l'aumento di lunghezza comporta una diminuzione della sezione trasversale.
3. **Formazione del collo**: in un certo punto, la sezione si riduce significativamente, concentrando gli sforzi in quella zona.
4. **Frattura**: la concentrazione degli sforzi porta infine alla rottura del materiale.
Matematicamente, la relazione tra sforzo e deformazione è espressa come: $$\sigma = \frac F A$$Dove $\sigma$ è lo sforzo, $F$ è la forza applicata e $A$ è l'area della sezione trasversale su cui la forza agisce.
### Misurazione della risposta del materiale
La macchina di trazione registra l’andamento della **forza** rispetto alla **deformazione**. Questo dato viene inizialmente riportato in un **diagramma forza-deformazione**. Tuttavia, per una corretta analisi del materiale, questo grafico deve essere trasformato in un **diagramma sforzo-deformazione**, che tiene conto della geometria iniziale della provetta.
Per fare questa conversione, è necessario conoscere: 
- **La lunghezza iniziale della provetta** $L_{0}$
- **L'area della sezione trasversale iniziale** $A_{0}$
Lo sforzo viene calcolato come sopra indicato, mentre la deformazione ingegneristica $\epsilon$ è data da: $$\epsilon = \frac{\Delta L}{L_{0}}$$Dove $\Delta L$ è la variazione di lunghezza del campione
Un fattore critico che influenza la risposta del materiale è la **velocità di applicazione della forza**. Infatti, materiali diversi possono mostrare comportamenti differenti se sottoposti a carichi lenti o veloci. Questo parametro, spesso non evidenziato nei grafici standard, ha un impatto significativo sulle proprietà meccaniche del biomateriale in esame.
### Definizione del diagramma sforzo-deformazione
Quando si analizza un **diagramma sforzo-deformazione ingegneristico**, si fa riferimento a grandezze normalizzate rispetto alla geometria iniziale della provetta di test. In particolare:
- L'**area della sezione trasversale** viene considerata nella zona centrale, dove la forza applicata è unidirezionale e parallela all’asse della provetta.
- La **lunghezza del provino** non è la lunghezza totale, ma solo quella parte in cui si assume che la forza applicata abbia una singola componente diretta lungo un'unica direzione.
Questa precisazione è fondamentale per garantire che la misurazione della deformazione sia rappresentativa della reale risposta del materiale senza influenze dovute a fissaggi o dispersioni di sollecitazioni nelle estremità del campione.
#### Zone di comportamento del materiale
Indipendentemente dal tipo di materiale esaminato, il diagramma sforzo-deformazione presenta una forma qualitativamente simile. Tuttavia, la risposta varia a seconda delle caratteristiche del materiale.
1. **Zona elastica**:  
    In questa fase, il materiale si deforma in modo proporzionale allo sforzo applicato, seguendo la legge di Hooke: $$\sigma = E \cdot \epsilon$$dove $\sigma$ è  lo sforzo, $E$ il modulo di Young (parametro che descrive la rigidità del materiale) e $\epsilon$ la deformazione
    Questa fase è definita **elastica** perché, se la forza viene rimossa, il materiale recupera completamente la deformazione subita. L'energia immagazzinata nel materiale durante la sollecitazione viene restituita integralmente.
2. **Limite di snervamento**:
   Se lo sforzo supera un certo valore critico, il materiale entra in una zona in cui la deformazione **non è più proporzionale** allo sforzo. Questo punto teorico è detto **limite di snervamento**.
   Dopo questa soglia, il materiale si deforma in modo permanente, senza poter tornare allo stato iniziale una volta rimossa la forza applicata.
3. **Zona plastica e rottura**:  
   Proseguendo nell’applicazione dello sforzo, il materiale continua a deformarsi in modo irreversibile fino a raggiungere il **punto di frattura**.
   A livello microscopico, ciò è legato alla rottura dei legami tra le molecole o gli atomi che costituiscono il materiale. Questa transizione varia in base alla tipologia di legami chimici presenti.
#### Ruolo della struttura chimica nella deformazione
Per comprendere meglio la risposta meccanica di un materiale, è utile analizzare la sua struttura a livello atomico e i tipi di legami che lo mantengono coeso:
- **Legami ionici** (tipici dei materiali ceramici):  
    I materiali con legami ionici, come la ceramica, sono caratterizzati da forti interazioni elettrostatiche tra ioni di carica opposta. Se si applica una forza crescente, gli atomi vengono spostati rispetto alla loro posizione di equilibrio.
    Quando si supera un certo limite, gli ioni dello stesso segno si avvicinano troppo, generando una repulsione repentina che porta alla **frattura fragile** del materiale senza una significativa deformazione plastica. Questo è il motivo per cui i materiali ceramici sono **duri ma fragili**: resistono bene alla compressione, ma si rompono facilmente sotto trazione.
    Il comportamento del legame ionico può essere rappresentato dal diagramma **forza-distanza tra due atomi**, in cui si osserva una crescita esponenziale della forza necessaria per comprimere la struttura oltre il punto di equilibrio.
- **Legami metallici** (tipici dei metalli):  
    Nei metalli, gli atomi sono legati da un **mare di elettroni liberi**, che consente loro di scorrere gli uni sugli altri senza una rottura immediata del reticolo cristallino.
    Quando un metallo viene sottoposto a uno sforzo, gli atomi si riorganizzano attraverso il movimento delle dislocazioni nel reticolo, permettendo una deformazione plastica prima della frattura. Questo conferisce ai metalli una maggiore **duttilità** rispetto ai materiali ceramici.
In sintesi, la natura dei legami chimici determina il tipo di risposta meccanica del materiale:
- **Materiali ceramici (legami ionici)** → **fragili**, si rompono improvvisamente senza significativa deformazione plastica.
- **Metalli (legami metallici)** → **duttili**, possono deformarsi plasticamente prima della rottura.
Questo spiega perché i metalli sono spesso utilizzati per applicazioni strutturali che richiedono resistenza e deformabilità, mentre i materiali ceramici sono scelti per applicazioni in cui è richiesta durezza e resistenza all'usura, come nei rivestimenti protettivi o nei componenti ad alta temperatura.
### Concetto di deformazione plastica
Quando si osserva un diagramma sforzo-deformazione, è possibile individuare una transizione ben definita tra la **zona elastica**, in cui la deformazione è reversibile, e la **zona plastica**, in cui la deformazione non viene più recuperata.
Il termine **plastico** in questo contesto non si riferisce esclusivamente ai polimeri, ma descrive una proprietà meccanica di qualsiasi materiale, inclusi **metalli, polimeri e compositi**. In altre parole, un materiale si dice plastico quando, superato un certo limite di sforzo, subisce una deformazione permanente che non scompare al cessare della forza applicata.
Spesso si fa confusione tra i **materiali plastici** e il **comportamento plastico**. I **polimeri** sono una classe di materiali, mentre la **plasticità** è un comportamento meccanico che può essere osservato anche nei **metalli** e in altre categorie di materiali.
#### Limite di snervamento nei metalli
Nei **metalli**, il valore della **tensione di snervamento** è ben definito e rappresenta il punto oltre il quale il materiale cede, passando dalla risposta elastica a quella plastica.
Il legame che tiene insieme gli atomi in un metallo è il **legame metallico**, caratterizzato dalla presenza di una **nuvola di elettroni liberi** che circonda gli atomi del reticolo cristallino. Questo "mare di elettroni" conferisce ai metalli la capacità di deformarsi plasticamente senza rompersi immediatamente.
Quando si applica uno sforzo a un materiale metallico:
1. Gli **atomi si spostano** all'interno del reticolo, ma non si rompono immediatamente perché la nuvola di elettroni continua a mantenerli coesi.
2. La **forza di interazione tra gli atomi diminuisce**, il materiale si deforma plasticamente, ma non si spezza subito.
3. La struttura si adatta gradualmente alla nuova configurazione, rendendo possibile la deformazione plastica senza frattura immediata.
Questo comportamento è molto diverso da quello dei materiali con **legami ionici**, dove l'assenza di elettroni mobili porta a una frattura netta e improvvisa quando si supera un certo sforzo.
#### Comportamento dei polimeri
Nei **polimeri**, la struttura è costituita da lunghe catene macromolecolari tenute insieme da **forze intermolecolari deboli**, come legami van der Waals o ponti idrogeno. Sebbene queste forze siano deboli su scala microscopica, nel loro insieme conferiscono al materiale una resistenza meccanica significativa.
A seconda della struttura e del tipo di legami tra le catene polimeriche, i polimeri possono comportarsi in modo **elastico, plastico o fragile**. Questo aspetto verrà analizzato più in dettaglio in seguito.
### Interpretazione del diagramma sforzo-dimensone
#### Lettura e correlazione con la struttura del materiale
Imparare a leggere un **diagramma sforzo-deformazione** è essenziale per comprendere il comportamento meccanico di un materiale e valutarne l'idoneità per specifiche applicazioni.
Dalla forma della curva si possono estrarre informazioni fondamentali sulle proprietà del materiale. In particolare: 
- **Modulo di Young (E) o rigidità**:
  Misura quanto un materiale resiste alla deformazione elastica. Più il modulo di Young è elevato, più il materiale è rigido. Viene espresso come:$$E = \frac \sigma \epsilon$$Dove $\sigma$ è lo sforzo e $\epsilon$ la deformazione
- **Modulo di taglio (G)**:  
  Definisce la resistenza del materiale alle sollecitazioni di taglio ed è espresso come: $$G = \frac \tau \gamma$$Dove $\tau$ è lo sforzo di taglio e $\gamma$ la deformazione da taglio.
- **Modulo di compressibilità (K)**:  
  Definisce la resistenza del materiale alla variazione di volume sotto una pressione uniforme, ed è dato da: $$K = -V \frac{dP}{dV}$$Dove $P$ è la pressione e $V$ il volume
Questi parametri consentono di caratterizzare la risposta elastica del materiale, sia in trazione che in compressione.
#### Definizione dei moduli di elasticità
Indipendentemente dal tipo di sollecitazione applicata a un materiale, la sua risposta elastica può essere descritta attraverso **moduli di elasticità**. Questi parametri misurano la capacità del materiale di deformarsi reversibilmente sotto carico e di restituire l'energia accumulata una volta rimossa la forza applicata.
Se il materiale si trova nella **zona elastica**, il suo comportamento è lineare, e la deformazione è proporzionale allo sforzo secondo la legge di Hooke: $$\sigma = E \cdot \epsilon$$Dove $E$ è il **modulo di Young**, che caratterizza la risposta elastica a una sollecitazione **assiale** (trazione o compressione).
Oltre al modulo di Young, esistono altri moduli di elasticità che descrivono diversi tipi di sollecitazione:
1. **Modulo di taglio** $G$
	1. Caratterizza la risposta elastica del materiale a uno **sforzo di taglio** (scorrimento relativo tra due superfici).
	2. Definito come rapporto tra lo sforzo di taglio $\tau$ e la deformazione angolare $\gamma$ $$G = \frac \tau \gamma$$
2. **Compressibilità** $K$
	- Descrive la resistenza del materiale a una **compressione uniforme** in tutte le direzioni (variazione di volume).
	- Relazione con la pressione applicata $P$ e la variazione di volume $V$: $$K = -V \frac{dP}{dV}$$
- **Modulo di elasticità in condizioni isotrope**
	- I moduli $E, C, K$ sono collegati dalla relazione: $$E = 2G(1 + \nu)$$Dove $\nu$ è il **coefficiente di Poisson**, che descrive la tendenza di un materiale a contrarsi lateralmente quando viene allungato assialmente.
Questi moduli sono validi **solo nella regione elastica**, ovvero finché il materiale risponde linearmente alla sollecitazione applicata.
### Sforzo di resa e inizio della deformazione plastica
Oltre alla risposta elastica, è fondamentale individuare il punto in cui il materiale **inizia a cedere**, cioè il **limite di snervamento** o **sforzo di resa**.
#### Definizione dello sforzo di resa
Lo sforzo di resa è il valore dello sforzo a cui il materiale **non risponde più in modo lineare** alla deformazione applicata. Nei **metalli**, questo valore è ben definito e si manifesta con un leggero **overshoot** della curva sforzo-deformazione.
Tuttavia, nei **materiali polimerici e ceramici**, questa transizione è meno netta, e il materiale inizia gradualmente a rispondere in modo **meno che proporzionale** all’aumento dello sforzo.
Matematicamente, ciò si traduce nel fatto che la **derivata della curva sforzo-deformazione diminuisce**, ovvero la tangente alla curva si abbassa progressivamente.
#### Metodo di determinazione dello sforzo di resa
Poiché la transizione dalla zona elastica a quella plastica non è sempre chiara, viene adottata una **convenzione standard** per la sua definizione. La **Società Americana degli Ingegneri Meccanici (ASM)** ha stabilito un metodo basato sulla cosiddetta **deformazione plastica convenzionale** dello **0,2%**.
Il metodo consiste nel:
1. **Tracciare una retta parallela alla zona elastica** della curva sforzo-deformazione.
2. **Far partire questa retta da una deformazione pari allo 0,2%**.
3. **Intersecare questa retta con la curva sperimentale**.
4. **Definire l’intersezione come il valore dello sforzo di resa**.
Questa procedura standardizzata permette di confrontare diversi materiali e stabilire un criterio oggettivo per determinare il passaggio dalla risposta elastica a quella plastica.
### Sforzo ultimo e sforzo di rottura
Dopo il limite di snervamento, il materiale continua a deformarsi plasticamente fino a raggiungere il suo **sforzo massimo**, noto come **Ultimate Tensile Strength (UTS)** o **sforzo di trazione ultimo**.
#### Sforzo di trazione ultimo (UTS)
- **Definizione**: è il valore massimo di sforzo che il materiale può sopportare prima che inizi la fase di frattura.
- **Utilizzo**: è un parametro chiave per i progettisti, che lo utilizzano come **limite massimo di carico** in molte applicazioni ingegneristiche.
- **Importanza**: se si supera l’UTS, il materiale può continuare a deformarsi fino a rompersi con uno sforzo leggermente inferiore.
Tuttavia, l’UTS **non coincide con lo sforzo di rottura**, perché in questa fase il materiale non si è ancora fratturato completamente.
#### Sforzo e deformazione a rottura
Il **punto di rottura** è l'ultimo stadio del comportamento meccanico del materiale. Qui la provetta si spezza completamente, e il valore di sforzo in questo punto viene definito come **sforzo di rottura**.
In un diagramma sforzo-deformazione, è possibile identificare:
1. **Sforzo di resa**: segna l’inizio della plasticità.
2. **Sforzo di trazione ultimo (UTS)**: rappresenta il massimo sforzo sopportato.
3. **Sforzo di rottura**: il valore di sforzo al quale il materiale si frattura definitivamente.
Ad ogni **punto caratteristico della curva** è associato un valore di **sforzo** e un valore di **deformazione** corrispondente.
#### Sforzo ultimo e sforzo a rottura
È importante distinguere tra lo **sforzo di trazione ultimo (UTS - Ultimate Tensile Strength)** e lo **sforzo a rottura**.
- **UTS (Sforzo di trazione ultimo)**: è il valore massimo dello sforzo raggiunto nella curva sforzo-deformazione.
- **Sforzo a rottura**: è il valore di sforzo al quale il materiale si frattura definitivamente.
Nel diagramma sforzo-deformazione ingegneristico, l’UTS corrisponde al **punto massimo** della curva. Tuttavia, questo valore non rappresenta necessariamente il punto in cui il materiale si rompe. Infatti, se invece di riferirsi allo sforzo ingegneristico si considera lo **sforzo vero**, la curva non mostra un massimo, ma cresce continuamente fino alla rottura.
Ciò accade perché il **calcolo dello sforzo ingegneristico** è riferito all’**area iniziale della sezione trasversale**, mentre lo sforzo vero tiene conto della riduzione della sezione che avviene durante la deformazione plastica. Questa differenza introduce un effetto artificiale nella rappresentazione grafica.
#### Fragilità e duttilità nei materiali
Un concetto fondamentale per la classificazione dei materiali è la distinzione tra **materiali fragili** e **materiali duttili**.
- **Materiali fragili**: si rompono senza subire una significativa deformazione plastica. Un tipico esempio è la **ceramica**, che si frattura immediatamente se sottoposta a un carico eccessivo.
- **Materiali duttili**: sono in grado di deformarsi plasticamente prima della rottura. Per esempio, il **film plastico da cucina** è altamente duttile, mentre un **piatto di ceramica** si rompe senza deformarsi.
La duttilità di un materiale può essere quantificata attraverso due parametri:
1. **Allungamento percentuale a rottura**: misura la variazione della lunghezza del campione fino alla rottura, in rapporto alla lunghezza iniziale.
2. **Riduzione della sezione trasversale**: misura la diminuzione dell’area della sezione trasversale fino alla rottura, poiché il volume del materiale rimane costante.
Entrambi questi parametri forniscono indicazioni sulla capacità del materiale di sostenere deformazioni plastiche prima della frattura.
#### Capacità di assorbire energia: resilienza e toughness
Oltre alla duttilità, un altro aspetto fondamentale per valutare la resistenza di un materiale è la sua capacità di **assorbire energia** senza rompersi. Questo porta all’introduzione di due nuovi parametri:
1. **Resilienza**
    - Indica la capacità del materiale di assorbire energia **elasticamente**, cioè senza deformazioni permanenti.
    - È legata alla capacità di un materiale di **recuperare completamente la forma originaria** una volta rimosso il carico.
    - Nel linguaggio comune, il termine resilienza viene usato per descrivere persone capaci di affrontare situazioni di stress e riprendersi senza subire danni duraturi.
2. **Toughness (Tenacità o Resistenza all’Urto)**
    - Indica la capacità di un materiale di assorbire energia **prima di rompersi**, includendo sia la risposta elastica che quella plastica.
    - Un materiale con alta **toughness** può deformarsi significativamente prima di fratturarsi.
Matematicamente, la **resilienza** e la **toughness** possono essere espresse come l'**area sotto la curva sforzo-deformazione**:
- La **resilienza** corrisponde all’area sottesa dalla zona elastica della curva.
- La **toughness** è l’area totale fino al punto di rottura, e rappresenta l’energia totale che il materiale può assorbire prima della frattura.
#### Lavoro e energia assorbita dal materiale
La capacità di un materiale di assorbire energia è legata al concetto fisico di **lavoro meccanico**.
Quando si applica una forza a un materiale e questo si deforma, il lavoro compiuto è dato dal prodotto tra la forza applicata e lo spostamento risultante: $$W = F \cdot d$$Dove:
- $W$ è il lavoro meccanico
- $F$ è la forza applicata
- $d$ lo spostamento del materiale
Nel caso di una prova di trazione, l’energia immagazzinata nel materiale è rappresentata dall’**area sotto la curva sforzo-deformazione**.
Se l’energia assorbita dal materiale supera un certo limite, questo si rompe. L’obiettivo della progettazione di materiali resistenti è **massimizzare la capacità di assorbire energia senza raggiungere la frattura**.
##### Calcolo dell'energia assorbita nel campo elastico
Nel **campo elastico**, un materiale risponde proporzionalmente allo sforzo applicato, restituendo tutta l'energia accumulata una volta rimossa la sollecitazione. Per calcolare l'energia assorbita dal materiale in questa fase, si può pensare al processo come a una **somma incrementale di piccoli contributi di energia**.
L’energia trasmessa al materiale può essere vista come una **somma di prodotti differenziali di forza e spostamento**. Approssimando la curva sforzo-deformazione con tanti rettangoli infinitesimali, si ottiene: $$dW = F \cdot dL$$Dove:
- $dW$ è l'incremento infinitesimale dell'energia
- $F$ è la forza applicata
- $dL$ è il corrispondente incremento infinitesimale di allungamento
Se si esprimono la forza e l'allungamento in funzione della geometria iniziale del materiale, è possibile normalizzare il calcolo rispetto al **volume iniziale del campione**. Questo porta alla definizione del **lavoro specifico**, ovvero l’energia assorbita per unità di volume.
###### Formula integrale per il lavoro meccanico
Il **lavoro totale** compiuto sulla provetta fino a una certa deformazione $L$ si calcola come l'integrale: $$W = \int_{0}^L F \ dL$$
Poiché la forza è applicata lungo la stessa direzione dell'allungamento, il lavoro si esprime come: $$W = \int_{0}^L \sigma \cdot A_{0} \cdot dL$$Dove:
- $\sigma = \frac F {A_{0}}$ è lo **sforzo ingegneristico**
- $A_{0}$ è l’**area iniziale della sezione trasversale** della provetta.
Dividendo per il volume iniziale del materiale $V_{0}$, otteniamo **l'energia specifica** assorbita dal materiale: $$U = \frac W {V_{0}} = \int_{0}^\epsilon \sigma \ d\epsilon$$Questa quantità rappresenta l’**energia assorbita per unità di volume** ed è equivalente all’**area sottesa alla curva sforzo-deformazione**.
##### Resilienza: energia assorbita in campo elastico
La **resilienza** misura la capacità del materiale di assorbire energia **elasticamente**, ovvero senza deformazioni permanenti.
Se il materiale segue un comportamento elastico lineare, la curva sforzo-deformazione nella zona elastica è un **triangolo**. Pertanto, l’energia specifica assorbita fino al limite elastico è data da: $$U_{R} = \frac 1 2 \sigma_{Y}\epsilon_{Y}$$Dove:
- $\sigma_{Y}$ è lo **sforzo di snervamento** (yield strength)
- $\epsilon_{Y}$ è la **deformazione corrispondente allo snervamento**.
Le unità di misura della resilienza sono: $$\left[ \frac{J}{m^3} \right] = \text{Joule per metro cubo}$$Questa grandezza indica quanta energia può assorbire un materiale prima di iniziare a deformarsi plasticamente.
##### Toughness: energia assorbita fino alla rottura
Oltre alla resilienza, un altro parametro fondamentale è la **toughness** (o **tenacità**), che misura **l’energia totale che il materiale può assorbire prima di rompersi**. $$U_{T} = \int_0^{\epsilon_{r}} \sigma \ d\epsilon$$Dove $\epsilon_{r}$ è la la **deformazione a rottura**.
- **Materiali fragili** → hanno una **bassa toughness**, perché si rompono con una deformazione minima.
- **Materiali duttili** → hanno una **elevata toughness**, poiché possono deformarsi molto prima della rottura.
###### Applicazioni della toughness
La **toughness** è fondamentale per materiali che devono resistere a **urti o impatti improvvisi**, come:
- **Scudi protettivi**, che devono assorbire energia senza fratturarsi.
- **Materiali strutturali**, come le leghe metalliche utilizzate in aeronautica e nell’industria automobilistica.
- **Protesi biomeccaniche**, che devono resistere a sollecitazioni ripetute senza cedimenti improvvisi.
Per quantificare la toughness, si analizza **l’area totale sotto la curva sforzo-deformazione**, valutando quanta energia il materiale può assorbire prima della frattura.
#### Energia assorbita fino alla rottura
La **capacità di un materiale di assorbire energia prima della rottura** è rappresentata dall’**area totale sotto la curva sforzo-deformazione** fino al punto di rottura.
Per quantificare questa energia, si definiscono due parametri fondamentali:
- **Modulo di resilienza**, che misura l'energia assorbita **in campo elastico**.
- **Modulo di toughness (tenacità)**, che misura l'energia totale assorbita **fino alla rottura**.
Matematicamente, entrambi questi moduli sono definiti come integrali dell'area sottesa alla curva sforzo-deformazione, ma con **estremi di integrazione diversi**: $$U_{R} = \int_{0}^{\epsilon_{Y}} \sigma \ d \epsilon$$$$U_{T} = \int_{0}^{\epsilon_{R}}\sigma \ d\epsilon$$Dove:
- $\epsilon_{Y}$ è la **deformazione di snervamento**
- $\epsilon_{R}$ è la **deformazione a rottura**
Entrambi i parametri si misurano in **Joule per metro cubo** $[J/m^3]$, che rappresentano l'energia assorbita per unità di volume.
#### Fragilità e duttilità: ruolo della toughness
Il concetto di **fragilità e duttilità** è direttamente correlato all’area sottesa alla curva sforzo-deformazione.
- **Materiali fragili** → hanno un’area sotto la curva molto piccola e si rompono senza subire grandi deformazioni plastiche (es. ceramiche, vetro).
- **Materiali duttili** → hanno un’area sotto la curva più ampia e assorbono molta energia prima della rottura (es. metalli, polimeri duttili).
La toughness è un indicatore essenziale per la resistenza agli impatti, e viene utilizzata in applicazioni come **scudi protettivi, componenti strutturali, protesi e materiali per veicoli blindati**.
#### Influenza della temperatura e della velocità di deformazione
Fino a questo punto, abbiamo considerato i parametri meccanici come proprietà **intrinseche** del materiale. Tuttavia, il comportamento meccanico di un materiale dipende anche da **fattori esterni**, come:
- **Temperatura**
- **Velocità di deformazione**
##### Effetto della temperatura
Aumentare la temperatura influisce sulla mobilità delle molecole e sulla facilità con cui i legami interatomici possono riorganizzarsi.
- **All’aumentare della temperatura**:
    - **Il modulo di Young (E)** diminuisce → il materiale diventa **più morbido e meno rigido**.
    - **Lo sforzo di snervamento** diminuisce → il materiale cede più facilmente.
    - **La deformazione a rottura** aumenta → il materiale diventa più duttile.
In sintesi, un materiale risulta **più deformabile** ad alte temperature e **più fragile** a basse temperature.
##### Effetto della velocità di deformazione
Aumentare la **velocità di deformazione** ha un effetto opposto rispetto alla temperatura:
- Se il materiale è sollecitato molto rapidamente, **non ha tempo di riorganizzare la sua struttura interna**.
- Questo fa sì che si comporti **come se fosse più rigido**, perché le dislocazioni e i processi di rilassamento molecolare non riescono a seguire la velocità della deformazione.
- **All’aumentare della velocità di deformazione**:
    - **Il modulo di Young (E)** aumenta → il materiale diventa **più rigido**.
    - **Lo sforzo di snervamento** aumenta → il materiale oppone più resistenza prima di cedere.
    - **La deformazione a rottura** diminuisce → il materiale diventa più fragile.
#### Rigidità e deformabilità del materiale
Se un materiale viene ostacolato nel suo movimento interno, esso si comporta in modo più rigido, opponendosi maggiormente alla deformazione. Questo significa che sarà **più difficile da deformare** e presenterà un aumento della sua **resistenza meccanica**.
Tradurre questi concetti in termini quantitativi permette di comprendere meglio come i parametri meccanici variano in funzione delle condizioni ambientali e delle sollecitazioni applicate.
##### Effetti della temperatura sui parametri meccanici
Aumentando la **temperatura**, i materiali subiscono cambiamenti significativi nelle loro proprietà meccaniche:
- **Il modulo di elasticità diminuisce**, indipendentemente dal tipo di sollecitazione:
    - Se si tratta di trazione → diminuisce il **modulo di Young $E$**.
    - Se si tratta di taglio → diminuisce il **modulo di taglio $G$**.
    - Se si tratta di compressione isotropa → diminuisce il **modulo di bulk $K$**.
- **Lo sforzo di snervamento diminuisce**, poiché il materiale diventa più incline a deformarsi plasticamente.
- **L’energia assorbita dal materiale aumenta**, poiché esso si **deforma di più prima della rottura**.
- **La toughness aumenta**, poiché il materiale è in grado di assorbire più energia senza rompersi immediatamente.
Questi fenomeni possono essere compresi considerando che **a temperature più elevate le molecole del materiale hanno maggiore energia cinetica**, il che facilita il movimento delle dislocazioni nei metalli e l’orientamento delle catene polimeriche nei polimeri.
#### Effetti della velocità di deformazione
Se si aumenta la **velocità di deformazione**, il materiale non ha il tempo necessario per riorganizzare la sua struttura interna e adattarsi alle nuove condizioni di carico. Questo provoca un comportamento opposto rispetto a quello osservato con l’aumento della temperatura:
- **Il modulo di elasticità aumenta**, perché il materiale diventa più rigido.
- **Lo sforzo di snervamento aumenta**, poiché il materiale resiste maggiormente prima di cedere.
- **La deformazione a rottura diminuisce**, rendendo il materiale più fragile.
Questo effetto si verifica perché molti fenomeni di rilassamento meccanico, come il movimento delle dislocazioni nei metalli o il riorientamento delle catene nei polimeri, richiedono **un certo tempo per avvenire**. Se la deformazione avviene troppo velocemente, questi processi non possono verificarsi e il materiale si comporta in modo più rigido e fragile.
#### Interazione tra temperatura e velocità di deformazione
L’interazione tra **temperatura e velocità di deformazione** è fondamentale per comprendere il comportamento dei materiali. Analizzando i diagrammi sperimentali, si osservano due effetti principali:
1. **A temperature elevate, il materiale è meno sensibile alla velocità di deformazione** → le curve sforzo-deformazione cambiano meno con la velocità.
2. **A temperature basse, il materiale diventa molto più sensibile alla velocità di deformazione** → un piccolo aumento della velocità può renderlo notevolmente più rigido e fragile.
Ciò avviene perché **a basse temperature la mobilità molecolare è limitata**, quindi il materiale non può adattarsi facilmente alle variazioni di carico. Al contrario, **a temperature elevate il materiale ha un ampio spettro di risposte possibili**, risultando più adattabile alle condizioni di sollecitazione.
#### Confronto tra materiali: termoplastici: compositi e metalli
Osservando le **tabelle dei parametri meccanici**, si notano differenze significative tra le varie classi di materiali:
- **Metalli** (es. acciai) → modulo di Young nell’ordine dei **100-200 GPa**.
- **Polimeri termoplastici** → modulo di Young molto inferiore, nell’ordine di **1-5 GPa**.
- **Ceramici e materiali porosi** → molto rigidi, ma fragili (modulo di Young alto, ma toughness bassa).
- **Compositi** → mostrano proprietà intermedie, combinando resistenza e leggerezza.
Inoltre, i **polimeri** si deformano molto più dei metalli, con allungamenti a rottura che possono arrivare anche al **1000%**, mentre per i metalli è tipico un allungamento del **5-50%**.
##### Sforzo ultimo di trazione: un artefatto ingegneristico
Un altro aspetto importante riguarda il **significato dello sforzo ultimo di trazione (UTS)**.
Quando si riporta lo **sforzo ingegneristico** rispetto alla **deformazione ingegneristica**, si ottiene una curva che mostra un massimo. Tuttavia, questo è un **artefatto matematico**, dovuto al fatto che la forza viene divisa per l’area iniziale della sezione trasversale.
Se invece si considera lo **sforzo vero**, che tiene conto della riduzione dell’area della sezione trasversale, la curva non mostra un massimo, ma cresce continuamente fino alla rottura.
In effetti, negli esercizi pratici si può verificare che lo **sforzo ingegneristico** e lo **sforzo vero** portano a risultati numericamente diversi, poiché il secondo tiene conto della reale geometria deformata del campione.
##### Diminuzione della sezione trasversale e massimo fittizio nella curva sforzo-deformazione
Durante una prova di trazione, man mano che il campione viene allungato, **l’area della sua sezione trasversale diminuisce**. Di conseguenza, lo **sforzo reale che il materiale sopporta è maggiore di quello calcolato considerando un'area costante**.
Tuttavia, nella rappresentazione tradizionale del **diagramma sforzo-deformazione ingegneristico**, si assume che l’area della sezione trasversale rimanga invariata, pari a quella iniziale. Questo porta alla **formazione di un massimo fittizio** nella curva, che in realtà **non esiste** se si considera lo sforzo vero.
Per misurare l’**area reale della sezione trasversale** dopo la rottura, bisognerebbe interrompere la prova, misurare l’area residua e quindi continuare con un nuovo campione. Questo approccio, però, **non è pratico**, quindi si utilizza il concetto di **sforzo vero**, che tiene conto della variazione dell’area della sezione trasversale.
#### Definizione di sforzo vero e deformazione vera
Per calcolare lo **sforzo vero**, si tiene conto della reale sezione trasversale $A$ del campione durante la deformazione: $$\sigma_{\text{vero}} = \frac F A$$Dove:
- $\sigma_{\text{vero}}$ è lo **sforzo vero**
- $F$ è la forza applicata
- $A$ è l'area istantanea della sezione trasversale
Analogamente, la **deformazione vera** è definita come: $$\epsilon_{\text{vero}} = \ln\left( \frac{L}{L_{0}} \right)$$Dove:
- $L_{0}$ è la lunghezza iniziale
- $L$ è la lunghezza istantanea del campione
Questa espressione si ottiene espandendo in serie il **logaritmo naturale**, e per piccoli valori di deformazione ($\epsilon < 0.2$) si può approssimare con la deformazione ingegneristica: $$\epsilon_{\text{vero}} = \frac{\Delta L}{L_{0}}$$
##### Conservazione del volume e proporzionalità tra sezione trasversale e allungamento
###### Perchè servono i test di fatica
Le prove di trazione standard **non sono sufficienti** per caratterizzare il comportamento di un materiale in condizioni di **carico ciclico**, ovvero quando è sottoposto a sollecitazioni ripetute nel tempo.
Un materiale in esercizio può essere esposto a **sollecitazioni complesse**, che non si limitano alla sola trazione, ma possono includere:
- **Carichi torsionali**
- **Carichi di flessione**
- **Combinazioni di più sollecitazioni simultanee**
In queste condizioni, il materiale può **rompersi prima** di quanto previsto dalle curve sforzo-deformazione statiche.
###### Test di fatica e diagramma S-N
Per valutare la resistenza di un materiale a carichi ripetuti, si utilizzano i **test di fatica**, in cui si sottopone il campione a un numero crescente di cicli di sollecitazione fino alla sua rottura.
Il risultato di questi test è rappresentato nel **diagramma S-N**, che mostra la relazione tra:
- **Lo sforzo ciclico applicato (S)**
- **Il numero di cicli a rottura (N)**
Il **comportamento del materiale sotto fatica** dipende da numerosi fattori, tra cui l'ampiezza dello sforzo, la presenza di difetti superficiali e la temperatura di esercizio.
###### Curva S-N e comportamento a fatica
I materiali sottoposti a **sollecitazioni cicliche** tendono a rompersi a valori di sforzo **inferiori** rispetto a quelli determinati da una prova di trazione statica. Questo comportamento è rappresentato dalla **curva S-N**, che mette in relazione:
- **L’ampiezza dello sforzo applicato (S)**
- **Il numero di cicli a rottura (N)**
All’aumentare del numero di cicli, il materiale può sopportare **sforzi sempre più bassi** prima di rompersi. Per questo motivo, la progettazione dei materiali per applicazioni con **carichi ripetuti** richiede test specifici per valutare la resistenza a fatica.
##### Sollecitazioni complesse nei test di fatica
Il tipo di sollecitazione da applicare dipende dall’**utilizzo reale del materiale**. In alcuni casi, il materiale può essere sottoposto a una combinazione di carichi:
- **Trazione e torsione** (ad esempio in **componenti meccanici rotanti**)
- **Flessione e compressione** (come nei **telai delle biciclette**)
- **Carichi variabili e multidirezionali** (tipici di **strutture soggette a vibrazioni**)
Ad esempio, nei test sulle biciclette da montagna, i telai vengono sottoposti a sollecitazioni **più vicine alla realtà d’uso**, combinando **forze di impatto, flessione e torsione** per simulare i carichi reali a cui sono esposti.
Questo rende complesso **schematizzare un’unica prova universale**, poiché le condizioni di utilizzo possono variare notevolmente in base all’applicazione specifica.
##### Effetti delle imperfezioni e concentrazione degli sforzi
Un altro fattore critico nei test di fatica è la **presenza di imperfezioni superficiali o interne** nel materiale.
- Se il materiale presenta **difetti microscopici**, il carico applicato tende a **concentrarsi in quei punti**, aumentando localmente lo sforzo.
- Questo può portare alla **formazione di cricche**, che si propagano nel tempo fino a causare la frattura.
- Alcuni materiali presentano un **singolo punto di rottura netto**, mentre altri mostrano **fratture multiple** che si uniscono progressivamente.
Per ridurre il rischio di concentrazione degli sforzi, si adottano **soluzioni progettuali** come:
- **Raccordi con angoli smussati**, per distribuire meglio i carichi.
- **Superfici levigate**, per minimizzare la presenza di difetti iniziali.
##### Resistenza all'impatto e assorbimento di energia
Oltre alla fatica, un materiale può essere sottoposto a **sollecitazioni ad alta velocità**, come gli impatti. In questi casi, si valuta la capacità del materiale di **assorbire energia senza rompersi**.
Un esempio tipico è la **resistenza agli urti dei caschi protettivi**. Per testare questa proprietà, si utilizzano prove standardizzate con strumenti come:
- **Pendoli ad impatto**, in cui una massa viene lasciata cadere da un’altezza prestabilita per colpire il materiale.
- **Dispositivi a percussione**, che applicano un carico improvviso su una piccola area per simulare un impatto diretto.
In queste prove, si analizza:
1. **La deformazione permanente del materiale** dopo l’urto.
2. **L’energia assorbita** prima della rottura.
3. **Il punto di concentrazione degli sforzi** in cui si verificano le prime crepe.
## Test di durezza e resistenza all'impatto nei materiali
### Resistenza all'impatto nei caschi e nelle protesi
Per valutare la resistenza all'impatto di materiali utilizzati in dispositivi di protezione, come **caschi e protesi**, si eseguono test specifici.
Uno dei metodi più comuni consiste nel **far cadere una massa di acciaio con una punta conica** da una certa altezza. L’obiettivo è misurare:
- **La profondità di penetrazione della punta nel materiale**, che indica la **capacità del materiale di dissipare energia**.
- **La resistenza alla frattura**, ovvero la capacità del materiale di **non rompersi sotto l’impatto**.
Questi test sono essenziali per garantire che materiali utilizzati in **dispositivi di sicurezza** possano **assorbire l’urto senza rompersi**.
### Durezza: definizione e metodi di misurazione
La **durezza** è una proprietà che descrive la resistenza di un materiale alla **penetrazione di un altro corpo**.
Questa proprietà è particolarmente importante per materiali soggetti a **sollecitazioni localizzate**, come utensili da taglio, rivestimenti protettivi e componenti strutturali esposti a impatti o usura.
In generale, la durezza si misura **forzando una punta di forma e dimensioni standardizzate** all’interno del materiale sotto un carico predefinito e osservando:
1. **La profondità della penetrazione**.
2. **Il diametro o l’impronta lasciata dalla punta**.
Più il materiale è **duro**, meno la punta penetrerà nella sua superficie.
### Tipologie di test di durezza
Esistono diversi metodi per misurare la durezza, ognuno con caratteristiche specifiche:
1. **Durezza Brinell (HB)**
    - Utilizza una **sfera d'acciaio** o di carburo di tungsteno.
    - Si misura il **diametro dell’impronta** lasciata dal penetratore.
    - Adatta per materiali **morbidi e con superficie irregolare**.
2. **Durezza Rockwell (HR)**
    - Utilizza una **punta conica di diamante (scala C, D) o una sfera d'acciaio (scale B, F, G, etc.)**.
    - Si misura la **profondità della penetrazione** sotto carico.
    - Rapido e utilizzato per test su **metalli duri**.
3. **Durezza Vickers (HV)**
    - Utilizza una **punta piramidale di diamante** con angolo di 136°.
    - Si misura la diagonale dell’impronta lasciata.
    - Utile per materiali molto duri e per campioni sottili.
4. **Durezza Knoop (HK)**
    - Simile a Vickers, ma con un penetratore allungato, usato per **materiali molto sottili**.
5. **Durezza Mohs**
    - Classifica i materiali in base alla loro capacità di essere scalfiti da altri materiali (scala da 1 a 10).
    - Adatta per un **confronto qualitativo**, ma non fornisce un valore numerico preciso.
#### Difficoltà nella correlazione tra le diverse scale di durezza
Poiché i test di durezza dipendono dal **tipo di penetratore, dal carico applicato e dal metodo di misurazione**, **non è sempre possibile convertire direttamente un valore di durezza da una scala all’altra**.
Ad esempio, un materiale con **durezza Vickers (HV)** potrebbe non avere un valore direttamente confrontabile con la **durezza Rockwell (HR)**, poiché i test utilizzano **metodi di misurazione diversi**.
Esistono **tabelle di conversione empiriche**, ma la conversione tra le scale di durezza può essere imprecisa, specialmente quando si testano materiali con proprietà anisotrope o campioni di spessore ridotto.
#### Limitazioni dei test di durezza
Alcuni fattori possono **influenzare l’accuratezza della misura della durezza**:
- **Campione troppo sottile** → Se il materiale è troppo sottile, può flettersi sotto il carico del penetratore, falsando la misurazione.
- **Prossimità ai bordi del campione** → Se il test viene eseguito vicino ai margini del campione, il materiale potrebbe rispondere in modo anomalo.
- **Effetti della velocità di applicazione del carico** → Se il carico è applicato troppo velocemente, il comportamento del materiale può risultare alterato.
#### Considerazioni sulle prove di durezza e raccomandazioni
Quando si effettuano test di durezza, è fondamentale seguire **raccomandazioni specifiche** per ottenere risultati affidabili. Ad esempio:
- **Lo spessore del campione** deve essere almeno **10 volte superiore** alla profondità presunta di penetrazione della punta.
- **La distanza tra le prove ripetute** deve essere adeguata per evitare interferenze tra le impronte.
Le differenze nei test di durezza derivano da **vari fattori**, tra cui:
- **La geometria del penetratore** (può essere una **sfera, un cono o una piramide**).
- **Il carico applicato** e **la velocità di applicazione**.
Questi aspetti influenzano i risultati e devono essere considerati attentamente per garantire misure affidabili.
#### Curva carico-penetrazione e parametri estratti
Durante un test di durezza, il **carico viene progressivamente aumentato**, causando la penetrazione del penetratore nel materiale. Osservando la curva carico-penetrazione, si possono ottenere diverse informazioni:
- **Forza massima di risposta del materiale**, che corrisponde alla profondità massima di penetrazione.
- **Deformazione plastica residua** ($h_{p}$) misurata dopo aver rimosso il carico.
##### Deformazione plastica e comportamento del materiale
- Se il materiale fosse **completamente elastico**, la curva di scarico tornerebbe a zero senza lasciare impronte.
- Tuttavia, nei materiali reali si osserva una **penetrazione permanente**, che indica una **deformazione plastica**.
- Questa deformazione plastica residua viene utilizzata per **calcolare la durezza** del materiale.
#### Tipologie di durezza e loro correlazione
I valori di durezza ottenuti nei test vengono spesso indicati con sigle specifiche:
- **H** = Hardness (durezza)
- **HR** = Rockwell
- **HB** = Brinell
- **HV** = Vickers
**Esempi di correlazioni:**
- La durezza **Brinell (HB)** può essere correlata alla **resistenza a trazione** ($\sigma_{\text{UTS}}$​).
- La durezza **Vickers (HV)** è spesso usata per materiali molto duri.
Tuttavia, **non tutte le scale di durezza sono convertibili tra loro**. Esistono tabelle empiriche per la conversione, ma è fondamentale leggere sempre **le note e le condizioni di validità** di ogni correlazione, poiché le relazioni possono variare in base al materiale testato.
##### Precauzioni nelle prove di durezza
Quando si effettuano **prove di durezza**, è importante seguire alcune **raccomandazioni tecniche** per ottenere risultati affidabili. Ad esempio:
- **Lo spessore del campione deve essere almeno 10 volte la profondità di penetrazione prevista** per evitare errori nella misurazione.
- **Non bisogna eseguire prove troppo vicine tra loro**, per evitare che le impronte interferiscano.
- **Il tipo di punta e il carico applicato devono essere scelti in base al materiale** testato.
Le **tabelle di conversione** tra diverse scale di durezza (Brinell, Rockwell, Vickers, etc.) sono basate su **relazioni empiriche**, quindi devono essere utilizzate con cautela, senza attribuire loro un valore assoluto.
#### Curva carico-penetrazione e deformazione permanente
Nei test di durezza, il **comportamento del materiale sotto carico** può essere rappresentato tramite una **curva carico-penetrazione**, che mostra:
- **L’aumento della forza applicata e la relativa profondità di penetrazione della punta**.
- **La fase di scarico**, in cui parte della deformazione viene recuperata se il materiale ha un comportamento elastico.
- **La deformazione plastica residua ($h_p$​)**, che rappresenta la parte di deformazione **non recuperabile**.
Se il materiale fosse **puramente elastico**, la curva tornerebbe esattamente al punto di origine dopo la rimozione del carico. Tuttavia, nella maggior parte dei casi, **una parte della deformazione è permanente** e corrisponde alla **deformazione plastica**.
##### Durezza e sigle standardizzate
I valori di durezza vengono indicati con sigle specifiche che identificano:
- **Il metodo di prova** (Brinell, Rockwell, Vickers, etc.).
- **Il tipo di penetratore utilizzato** (cono, sfera, piramide).
- **Il carico applicato**.
Ad esempio:
- **HB** → Durezza **Brinell** (Brinell Hardness).
- **HRB, HRC** → Durezza **Rockwell**, dove **B indica il penetratore a sfera**, mentre **C indica il cono di diamante**.
- **HV** → Durezza **Vickers**, che utilizza una punta piramidale di diamante.
#### Correlazioni tra durezza e resistenza meccanica
In alcuni casi, è possibile **correlare la durezza alla resistenza meccanica del materiale**, in particolare alla **resistenza a trazione** ($\sigma_{\text{UTS}}$). $$\sigma_{\text{UTS}} ≈ C \cdot HB$$Dove $C$ è un fattore empirico che varia in base al tipo di materiale. Tuttavia, queste correlazioni devono essere **interpretate con cautela**, poiché dipendono dalla microstruttura e dalla composizione del materiale.
Quando si utilizzano **grafici di correlazione**, è essenziale leggere attentamente la **legenda**, poiché le formule sono valide solo per **specifici tipi di materiali**.
#### Adesione dei rivestimenti superficiali
Oltre alla durezza, un altro parametro critico è la **capacità di adesione dei rivestimenti superficiali** applicati su un materiale per migliorarne le proprietà.
Un rivestimento deve essere ben aderente, altrimenti, sotto sollecitazione, potrebbe **distaccarsi** e perdere la sua funzione protettiva. Esistono test specifici per misurare l’adesione:
- **Prove di sollevamento (pull-off test)** → Il rivestimento viene sottoposto a una forza normale alla superficie per vedere a quale carico si stacca.
- **Prove di taglio (shear test)** → Il rivestimento è sollecitato con una forza parallela alla superficie per valutare la resistenza allo scorrimento.
#### Metodi per testare l'adesione dei rivestimenti
Per garantire che un **rivestimento superficiale** sia efficace, è essenziale verificare la sua **adesione al materiale sottostante**. Esistono diversi test per caratterizzare questa proprietà:
1. **Test di peeling**
    - Misura la forza necessaria per **staccare il rivestimento** dal substrato.
    - Un esempio comune è l’apertura di un **vasetto sigillato**: la forza di peeling deve essere abbastanza alta da garantire la tenuta, ma non eccessiva da impedire l’apertura.
2. **Test di delaminazione per indentazione**
    - Una punta viene premuta contro la superficie del materiale per valutare la **forza necessaria a rimuovere il rivestimento**.
3. **Test di scratch (graffio)**
    - Una punta viene fatta scorrere sulla superficie del materiale con un carico crescente.
    - Si misura **la resistenza del rivestimento alla rimozione** e l’entità del danno prodotto.
#### Monitoraggio dell'adesione tramite sensori acustici
Durante i test di graffio, il materiale viene progressivamente danneggiato. Poiché il danno è spesso **difficile da valutare visivamente**, si usano **sensori acustici** per rilevare le emissioni sonore generate dalla frattura del rivestimento.
- All’aumentare del danno, il **segnale acustico cresce**, segnalando il degrado progressivo del materiale.
- Quando il rivestimento **si delamina completamente**, il sensore rileva un segnale intenso, indicando il fallimento dell’adesione.
Questo metodo consente di **quantificare la resistenza del rivestimento** e prevedere il suo comportamento in condizioni reali.
#### Il comportamento dei materiali nel tempo
Fino a questo punto, abbiamo considerato i materiali come **proprietà intrinseche e stabili nel tempo**. Tuttavia, alcuni materiali, in particolare **i polimeri**, **invecchiano** e subiscono modifiche nelle loro proprietà meccaniche.
Nei **metalli**, il degrado è spesso trascurabile, a meno che non si considerino fenomeni come:
- **Ossidazione e corrosione**
- **Fenomeni di fatica strutturale**
Nei **polimeri**, invece, il comportamento nel tempo è molto più complesso.
#### Invecchiamento e degradazione nei polimeri
I materiali polimerici non sono **stabili termodinamicamente**: si trovano in uno **stato metastabile**, il che significa che, col tempo, tendono a **rilassarsi e perdere le loro proprietà meccaniche**.
Esempi comuni di invecchiamento nei polimeri:
- **Indurimento e perdita di elasticità** dei paraurti delle automobili, anche senza impatti.
- **Caschi da moto** che devono essere sostituiti dopo alcuni anni perché **il polimero si degrada** e perde capacità protettiva.
Questo fenomeno è causato da vari fattori, tra cui:
- **Esposizione alla luce ultravioletta (UV)**
- **Temperatura e umidità**
- **Sollecitazioni meccaniche ripetute**
### Caratterizzazione del creep nei polimeri
Per studiare il comportamento a lungo termine dei polimeri, si utilizzano **prove specifiche**, tra cui:
1. **Test di creep**
    - Misura come un materiale **si deforma nel tempo sotto un carico costante**.
    - È particolarmente rilevante per materiali utilizzati in **applicazioni strutturali**, come tubazioni in plastica o componenti di protesi.
2. **Test di rilassamento degli sforzi**
    - Si applica una **deformazione costante** e si misura come **lo sforzo interno diminuisce nel tempo**.
    - Utile per studiare la perdita di resistenza meccanica nei polimeri.
#### Test di creep: deformazione sotto carico costante
Uno dei principali fenomeni che influenzano il comportamento meccanico dei materiali nel tempo è il **creep**, ovvero la **deformazione progressiva sotto un carico costante**.
##### Come si esegue il test di creep
1. Si applica **un carico fisso** al campione di materiale.
2. Si misura **come varia la deformazione nel tempo**.
3. Si analizza la curva **deformazione-tempo**, che si suddivide in tre stadi:
	- **Stadio primario** → Il materiale si allunga rapidamente, con una velocità di deformazione **decrescente**.
	- **Stadio secondario** → Il materiale si allunga con **una velocità costante**, e la deformazione varia linearmente con il tempo.
	- **Stadio terziario** → La velocità di deformazione aumenta improvvisamente, portando alla **rottura del materiale**.
##### Parametri fondamentali estratti dal test di creep
- **Tempo a rottura** → Indica dopo quanto tempo, sotto un certo carico, il materiale si rompe.
- **Velocità di deformazione nella fase lineare** → Fornisce informazioni sulla resistenza del materiale a lungo termine.
#### Effetto della temperatura sul creep
Il comportamento di creep **dipende fortemente dalla temperatura**. Se la temperatura aumenta, le molecole del materiale **diventano più mobili**, facilitando la deformazione.
- **A temperatura più alta**, la deformazione sarà **maggiore a parità di tempo e carico**.
- Nei **polimeri**, questo effetto è particolarmente evidente, poiché la mobilità delle macromolecole aumenta con la temperatura.
L’aumento della deformazione a temperatura elevata è dovuto alla **maggiore capacità delle catene polimeriche di riorganizzarsi**, adattandosi meglio alla sollecitazione.
##### Rilassamento degli sforzi: test a deformazione costante
Un altro fenomeno importante nei materiali polimerici è il **rilassamento degli sforzi**, che si manifesta quando:
1. Si **impone una deformazione fissa** sul campione.
2. Si misura **come varia lo sforzo nel tempo**.
Nei polimeri, gli sforzi **decrescono progressivamente** nel tempo, perché le macromolecole **si riorganizzano** e ridistribuiscono la tensione interna.
#### Influenza della storia termica nei polimeri
A differenza dei metalli, i **polimeri** non sono materiali statici, ma **cambiano nel tempo**, anche in assenza di sollecitazioni.
- **Il modo in cui il polimero è stato fuso e raffreddato influisce sulle sue proprietà meccaniche.**
- **La struttura delle macromolecole dipende dalla velocità di raffreddamento**, influenzando la disposizione spaziale delle catene polimeriche.
Questo significa che **due polimeri dello stesso tipo, ma trattati termicamente in modo diverso, possono avere proprietà meccaniche molto differenti**.
##### Effetti della temperatura nei metalli e nelle ceramiche
Mentre nei polimeri il creep si manifesta **anche a temperature relativamente basse**, nei **metalli e nei ceramici** il fenomeno si osserva solo a temperature molto elevate.
- Nei metalli, il creep diventa significativo solo quando la temperatura è una **frazione significativa della temperatura di fusione** ($T > 0.4T_{\text{fusione}}$
- Nelle ceramiche, la temperatura necessaria per osservare deformazioni visibili è **ancora più alta** a causa della loro struttura cristallina molto rigida.
#### Temperatura di fusione vs. temperatura vetrosa nei polimeri
Nei **materiali cristallini**, come metalli e ceramiche, la struttura è **ordinata e ben organizzata**, quindi la loro deformazione plastica avviene **solo a temperature elevate**, quando l'energia termica è sufficiente a permettere lo scorrimento delle dislocazioni.
Nei **polimeri**, invece, il comportamento meccanico non è legato solo alla **temperatura di fusione**, ma anche alla **temperatura di transizione vetrosa** ($T_{g}$).
- **La temperatura di transizione vetrosa** è il punto oltre il quale le catene polimeriche **diventano più mobili** e il materiale passa da uno stato **rigido e fragile (vetroso)** a uno **più flessibile e gommoso**.
- **Molti polimeri hanno una temperatura di transizione vetrosa vicina alla temperatura ambiente**, il che rende il loro comportamento **molto sensibile alle variazioni di temperatura**.
Per questo motivo, **i polimeri mostrano un comportamento tempo-variabile** molto più evidente rispetto ai metalli.
#### Test di rilassamento degli sforzi
Nei test di **creep**, si applica **un carico fisso** e si osserva **come la deformazione varia nel tempo**.
Nei test di **rilassamento degli sforzi**, invece, si impone **una deformazione costante** e si misura **come varia la tensione interna**.
Un esempio pratico:
- Se **tendete un foglio di plastica trasparente** e lo fissate in posizione, noterete che **inizialmente è necessaria una certa forza per mantenerlo teso**.
- **Dopo un po’ di tempo, senza che voi facciate nulla, il materiale "cede" e la forza necessaria per mantenerlo teso diminuisce**.
- Questo è un tipico esempio di **rilassamento degli sforzi nei polimeri**.
#### Metodi di caratterizzazione delle proprietà meccaniche
Oltre ai test di **trazione e compressione**, esistono molti altri metodi per caratterizzare i materiali.
- **Test di flessione** → Valutano la resistenza di un materiale quando è sottoposto a una forza che tende a piegarlo.
- **Test multiassiali** → Simulano condizioni più realistiche rispetto alle prove uniaxiali di trazione e compressione.
Questi test sono regolati da **normative standardizzate**, che definiscono **le procedure, i parametri di prova e i tipi di macchine da utilizzare**.
### Stress residui nei materiali
#### Cosa sono gli stress residui
Di solito si assume che un materiale **non sottoposto a carichi esterni** sia in uno stato di **assenza di tensioni interne**. Tuttavia, **questa ipotesi non è sempre vera**: un materiale può avere **sforzi residui** anche **senza applicazione di carico esterno**.
Gli stress residui possono essere:
1. **Intenzionali**, creati volutamente per migliorare la resistenza del materiale.
2. **Non intenzionali**, dovuti a errori nel processo produttivo.
##### Esempio: cemento armato precompresso
Un esempio classico di **stress residuo voluto** è il **cemento armato precompresso**.
- **Problema**: Il calcestruzzo è un materiale **molto resistente a compressione, ma debole a trazione**.
- **Soluzione**: Prima che il cemento venga messo in opera, si applica **una compressione pregressa**.
##### Come funziona
- Durante la realizzazione, il calcestruzzo viene compresso **prima dell’applicazione del carico reale**.
- Quando la struttura viene utilizzata e sottoposta a trazione, la compressione pregressa **compensa parte degli sforzi di trazione**, riducendo il rischio di frattura.
In questo modo, la struttura ha **margini di sicurezza più elevati** e una **durata maggiore nel tempo**.
#### Stress residui indesiderati
Esistono anche casi in cui gli stress residui **non sono voluti**, ma derivano da errori nella lavorazione del materiale.
Le cause principali possono essere:
- **Raffreddamento non uniforme** → Se un materiale viene raffreddato rapidamente in superficie e lentamente all'interno, si creano **tensioni interne**.
- **Lavorazioni meccaniche** → Processi come **saldatura o lavorazione con utensili** possono indurre sforzi residui che compromettono la resistenza del materiale.
#### Accoppiamento di materiali con rigidità differente
Quando si combinano due materiali con **caratteristiche meccaniche differenti**, come il **materiale A** e il **materiale B**, si possono verificare diverse situazioni a seconda della loro interazione.
##### Caso 1: materiali non collegati fra loro
- Se i materiali **non sono incollati o fissati**, ciascuno reagisce **indipendentemente** sotto deformazione.
- Il materiale **elastico** recupera completamente la sua deformazione quando il carico viene rimosso.
- Il materiale **plastico**, invece, subisce una **deformazione permanente** e non torna alla sua forma originale.
##### Caso 2: materiali collegati tra loro
Se i due materiali sono **incollati o fissati insieme**, la loro deformazione sarà vincolata:
- Il materiale **elastico tena di tornare alla sua forma originale**, ma viene **bloccato dal materiale plastico**.
- Il materiale **plastico** non riesce a rilassarsi completamente, perché è trattenuto dall’elastico.
Il risultato?
- Il materiale elastico rimane **in uno stato di trazione** (allungato).
- Il materiale plastico rimane **in uno stato di compressione** (compresso).
Questo fenomeno crea uno stato tensionale **anche se il carico esterno è stato rimosso**, dando origine a **stress residui** all’interno della struttura.
#### Stress residui nei materiali
Lo **stress residuo** è una tensione interna che rimane nel materiale **anche in assenza di forze esterne**.
##### Perchè si formano gli stress residui
1. **Differenze nei processi di raffreddamento** → Se una parte del materiale si raffredda più velocemente rispetto a un’altra, si generano tensioni interne.
2. **Produzione non omogenea** → Se il materiale presenta **variazioni nella struttura interna**, alcune zone risponderanno diversamente alla deformazione.
3. **Fasi cristallografiche differenti** → Nei metalli, possono formarsi zone con **diverse strutture cristalline**, creando tensioni interne tra loro.
#### Esempio: cemento armato precompresso
Un caso pratico in cui gli **stress residui vengono utilizzati in modo vantaggioso** è il **cemento armato precompresso**.
- **Problema**: Il calcestruzzo resiste molto bene alla **compressione**, ma è **debole a trazione**.
- **Soluzione**: Viene applicata **una compressione pregressa** per compensare gli sforzi di trazione futuri.
##### Come funziona
1. **Il cemento viene compresso prima dell’uso** con l’inserimento di cavi in acciaio tesi al suo interno.
2. **Quando la struttura viene caricata**, gli sforzi di trazione sono **annullati** dallo stato di compressione preesistente.
3. Il risultato è una struttura **più resistente e durevole**, con **meno rischio di fratture**.
#### Quando gli stress residui sono un problema
Non sempre gli stress residui sono desiderabili. Se non vengono controllati, possono causare:
- **Deformazioni impreviste** nel tempo.
- **Riduzione della resistenza del materiale**.
- **Rottura prematura sotto carico**.
Nei processi di produzione, è quindi **fondamentale monitorare e controllare** gli stress residui per garantire prestazioni ottimali del materiale.