# Concetto di trasporto di materia
Quando si studia un sistema, spesso si considera un gruppo o un compartimento nel quale entra e da cui esce materia in modo continuo. Questo approccio rappresenta l’inizio dell’analisi dei cosiddetti _fenomeni di trasporto_. Si tratta di un punto fondamentale per comprendere come descrivere quantitativamente i meccanismi attraverso cui la materia si muove all'interno di un sistema, sia esso biologico, chimico o fisico.
## Dal centro alla periferia: distribuzione della specie
In molti casi, all’interno del sistema non solo la materia entra ed esce, ma subisce anche una distribuzione interna: sostanze prodotte dal centro vengono trasportate verso la periferia, e viceversa. Questa dinamica può avvenire attraverso vari mezzi, come canali, tessuti o fluidi, e serve a mantenere l’equilibrio tra le diverse regioni del sistema. La sfida è comprendere _come_ e _quanto velocemente_ questi trasporti avvengano.
## Importanza di una motivazione consapevole
Una domanda da porsi è: perché studiare questi fenomeni? Lo si fa perché si è realmente interessati o solo perché è richiesto dal corso? Riflettere su questo può rafforzare la motivazione. Inoltre, trattandosi di un corso a scelta, è ancor più importante trovare un senso personale nello studio, piuttosto che seguirlo passivamente.
### Specie trasportate: esempi concreti
Non si tratta solo di concetti astratti. I fenomeni di trasporto riguardano anche le proteine, il sangue, i farmaci e numerose altre sostanze che l'organismo produce e mobilita. Un esempio pratico è il trasporto di farmaci tramite il sangue, o la diffusione di sostanze attive da un sito di deposito a uno di utilizzo.
### Necessità del calcolo quantitativo
Ci sono casi clinici in cui è fondamentale eseguire calcoli precisi. Pensiamo alla capacità di un paziente di eliminare tossine o anidride carbonica: serve una stima numerica accurata, non un’approssimazione qualitativa. È necessario saper calcolare i flussi e la capacità del corpo di gestire questi processi, ad esempio durante trattamenti di detossificazione.
### Bilanci e variazioni critiche nei compartimenti
Un esempio chiave è il bilancio idrico nei compartimenti del corpo. Supponiamo di avere una variazione del 10% nel volume di un compartimento. Quanto è grave? Questo tipo di squilibrio potrebbe essere critico per il paziente. In precedenza abbiamo parlato del bilancio macroscopico dell’acqua nei diversi compartimenti corporei. Ora ci chiediamo: se uno di questi si modifica del 10%, è sostenibile?
### Applicazioni pratiche: plasmaterapia
La plasmaterapia è un trattamento che illustra bene l'importanza della precisione nei calcoli. Serve a eliminare sostanze tossiche dal sangue attraverso dispositivi medici specifici. È un processo complesso che ha vantaggi e svantaggi, e richiede una buona comprensione della meccanica dei fenomeni di trasporto per poter progettare soluzioni efficaci e sicure.
#### Distribuzione e cinetica delle sostanze
Immaginate di usare un cerotto medicato (patch). Questo dispositivo, di forma generalmente quadrata, ha una struttura composta da un materiale adesivo e un gel contenente un farmaco. Il farmaco attraversa la pelle e raggiunge il circolo sanguigno. La velocità con cui viene rilasciata la sostanza determina la sua concentrazione nel plasma nel tempo.
### Analisi retrospettiva del rilascio del farmaco
Per il medico o il ricercatore, è importante saper risalire alla velocità di rilascio del farmaco in base alla sua concentrazione osservata nel plasma. Questo implica l’uso di modelli cinetici per descrivere l’andamento temporale della concentrazione plasmatica. Tali modelli, anche se semplificati, permettono stime ragionevoli senza dover necessariamente ricorrere a strumenti complessi o calcoli computazionali avanzati.
La concentrazione del farmaco nel sangue in funzione del tempo t può essere descritta con modelli come: $$C(t) = C_{0}e^{-kt}$$Oppure, nei casi di rilascio controllato: $$C(t) = \frac{D}{V}(1 - e^{-kt})$$Dove:
- $C(t)$: concentrazione al tempo $t$
- $C_{0}$: concentrazione iniziale
- $k$: costante di eliminazione o assorbimento
- $D$: dose del farmaco
- $V$: volume di distribuzione
#### Importanza della semplicità nei modelli
Anche se le equazioni complesse potrebbero teoricamente fornire risultati più accurati, nella pratica clinica o sperimentale è spesso meglio utilizzare modelli semplici che si riescono a controllare e interpretare, piuttosto che affidarsi a strumenti che richiedono software avanzati o competenze di simulazione numerica non sempre disponibili.
## Traporto di materia nei fluidi
Uno dei primi concetti fondamentali nel trattare i fenomeni di trasporto è comprendere come la materia venga trasferita tra un sistema e l’ambiente esterno. Quando un fluido attraversa un volume – per esempio un cubo – questo processo può avvenire attraverso diverse superfici: quelle principali, attraverso cui si osserva un _trasporto netto di massa_, e quelle laterali, dove possono avvenire fenomeni più locali.
Il trasporto netto di massa implica che una quantità misurabile di materia attraversa una superficie, mentre in altri casi possono muoversi solo componenti specifici del fluido, come i soluti, senza spostare l’intera massa del fluido.
### Differenza tra trasporto di soluti e trasporto netto di massa
È importante distinguere tra il trasporto di singoli soluti e quello della massa complessiva del fluido. Quando si ha il passaggio di soluti attraverso una membrana o una superficie, non è detto che ci sia un vero _trasporto netto di massa_. In altre parole, la composizione può variare (la concentrazione di una specie cambia), ma la massa totale può rimanere invariata.
Questo tipo di fenomeno è tipico in sistemi biologici, come nei capillari. Spesso si assume che il trasporto netto di massa sia trascurabile, ma questa è solo una prima approssimazione. Infatti, studi più accurati – come quelli basati sul principio di Starling – mostrano che nei capillari avvengono effettivamente flussi netti di massa, determinati da pressioni idrostatiche e osmotiche.
### Flusso di Starling e trasporto attraverso mezzi interstiziali
Il lavoro di Starling ha evidenziato che tra il sangue e i tessuti circostanti si verificano effettivamente dei flussi netti di massa. Questi flussi sono regolati da un equilibrio tra pressione idrostatica e pressione osmotica e saranno trattati in dettaglio quando discuteremo il trasporto attraverso mezzi interstiziali.
In prima approssimazione, però, è spesso utile trascurare questo effetto per semplificare i calcoli, senza però dimenticare che in realtà esso può essere significativo. È fondamentale sapere _come stimare_ l'entità del trasporto netto di massa rispetto al trasporto delle singole specie disciolte.
#### Relazione tra fluido dinamica e trasporto 
Il modo in cui un fluido si muove all'interno di un condotto influenza direttamente la distribuzione delle specie chimiche (soluti) trasportate. Le concentrazioni cambiano nel tempo e nello spazio, soprattutto tra le zone centrali del flusso (bulk) e quelle più vicine alle pareti, dove può avvenire il trasferimento attraverso superfici.
### Dispositivi ideali per lo studio del trasporto: CSTR e PFR
Per comprendere meglio il comportamento del trasporto di materia in sistemi dinamici, si utilizzano due modelli ideali: il **CSTR** (_Continuous Stirred Tank Reactor_) e il **PFR** (_Plug Flow Reactor_).
- Il **CSTR** rappresenta un sistema completamente miscelato. In questo modello, ogni punto del reattore ha la stessa concentrazione della corrente in uscita. Supponendo una reazione del primo ordine: $$A \to \text{Prodotti}$$con una velocità di reazione $r = kC$, il bilancio di massa al regime stazionario è: $$Q(C_{\text{in}} - C_{\text{out}}) = VkC_{\text{out}}$$Dove:
	- $Q$ è la portata volumetrica
	- $V$ il volume del reattore
	- $C_{in}$ e $C_{out}$ sono le concentrazioni in ingresso ed uscita
	- $k$ è la costante cinetica
	Risolvendo, otteniamo: $$C_{out} = \frac{C_{in}}{1 + k\tau}$$con $\tau = \frac{V}{Q}$: il tempo di residenza
- Il **PFR** rappresenta un flusso "a pistone", dove ogni elemento fluido mantiene la sua identità lungo il percorso. In questo caso, l'equazione differenziale che descrive la concentrazione lungo la lunghezza $x$ del reattore è: $$\frac{dC}{dx} = - \frac{kC}{v}$$Dove $v$ è la velocità lineare del fluido. La soluzione per una reazione del primo ordine diventa: $$C(x) = C_{0}e^{-kt/v}$$Oppure, usando il tempo di residenza $\tau = \frac{L}{v}$: $$C_{out} = C_{0}e^{-k\tau}$$
### Differenze chiave tra i due modelli
La differenza tra CSTR e PFR non risiede solo nella geometria, ma soprattutto nel modo in cui la materia si distribuisce e si trasforma all’interno. Nel CSTR, grazie alla completa miscelazione, la concentrazione è omogenea, mentre nel PFR si osserva un gradiente di concentrazione lungo il flusso. Questo ha conseguenze significative sul rendimento e sul design dei dispositivi.
Tutti questi modelli, semplificati ma significativi, ci aiutano a comprendere come fluido dinamica e trasporto interagiscono per determinare la distribuzione delle sostanze. Anche se in certi casi si usano approssimazioni (trascurare il trasporto netto di massa, ad esempio), è importante sapere come e quando applicarle correttamente.
#### Due casi limite: completa miscelazione ed assenza di miscelazione
I due modelli teorici estremi sono:
- **CSTR (Continuous Stirred Tank Reactor)**: miscelazione completa in tutto il volume del reattore.
- **PFR (Plug Flow Reactor)**: totale assenza di miscelazione lungo la direzione del flusso.
Nel **PFR**, si assume che il fluido sia completamente miscelato **solo nella sezione trasversale**, perpendicolare alla direzione del flusso. Questo è giustificato dal fatto che il fluido scorre con moto a pistone, ovvero ogni strato avanza con la stessa velocità, mantenendo costante la concentrazione nella sezione.
Nel **CSTR**, la miscelazione è totale **sia nella sezione trasversale che lungo l’asse longitudinale**. In ogni punto del reattore la concentrazione è uniforme e pari a quella della corrente in uscita.
#### Applicazione al sistema biologico: caso del sangue
Nel corpo umano non è presente un miscelatore meccanico. Tuttavia, una miscelazione efficace può derivare da un’elevata portata di sangue rispetto al diametro dei capillari. Questo favorisce un comportamento più simile a un sistema miscelato, specialmente se i tempi di miscelazione sono brevi rispetto ai tempi delle reazioni chimiche.
#### Confronto tra tempi caratteristici
Per confrontare le dinamiche di trasporto e reazione, si utilizzano i **tempi caratteristici**:
- **Tempo di miscelazione**: indicato con $\tau$, definito come: $$\tau = \frac{V}{Q}$$Dove:
	- $V$ è il volume del reattore
	- $Q$ la portata volumetrica
- **Tempo di reazione**: inversamente proporzionale alla costante cinetica $k$ della reazione del primo ordine: $$r_{A} = -kC_{A} \Rightarrow \tau_{reazione} = \frac{1}{k}$$
Se $\tau_{\text{miscelazione}} \ll \tau_{\text{reazione}}$, possiamo assumere che il sistema sia completamente miscelato, come nel CSTR.
#### Significato della costante cinetica $k$
La costante cinetica $k$ rappresenta la rapidità della reazione. Se $k$ è elevata, la reazione avviene più velocemente, il che implica che una certa quantità di soluto verrà trasformata in meno tempo. Dunque, $k$ è una misura indiretta della velocità del processo: $$r_{A} = -kC_{A} \Rightarrow [k] = s^{-1}$$Più grande è $k$, più breve sarà il tempo necessario per completare la trasformazione di una certa quantità di sostanza.
#### Regola pratica per valutare la miscelazione
In mancanza di un’analisi dinamica dettagliata (ad esempio attraverso la distribuzione dei tempi di residenza), si può applicare una regola pratica: **confrontare i tempi caratteristici**. Se il tempo di miscelazione è molto più breve rispetto a quello della reazione, possiamo ragionevolmente approssimare il sistema come completamente miscelato.
#### Velocità del fluido e distribuzione della concentrazione
In alcuni casi, il solo fatto che un fluido scorra ad alta velocità, ovvero con una portata elevata per unità di volume, fornisce già indicazioni importanti sulla distribuzione della concentrazione delle specie al suo interno. Questo è un punto di partenza utile per comprendere e _confrontare_ diversi comportamenti dinamici in base a un parametro temporale.
#### Confronto tra tempo di reazione e tempo di miscelazione
Quando si analizza un sistema, è fondamentale distinguere tra profili a **stato stazionario** e quelli in **regime transitorio**. Nel secondo caso, la variazione temporale della concentrazione all’interno del sistema (cioè il termine di accumulo) è significativa.
Nel caso del **CSTR** (Continuous Stirred Tank Reactor), si è osservato che, partendo da concentrazioni iniziali diverse, il sistema evolve nel tempo fino a raggiungere uno stato stazionario. La concentrazione si stabilizza, indipendentemente dal valore iniziale, dopo un certo tempo caratteristico.
Questo tempo di evoluzione può essere approssimato. Si assume generalmente che per raggiungere lo stato stazionario siano necessari circa **10 volte** il tempo di residenza, che è: $$\tau = \frac{V}{Q}$$Dove:
- $V$ è il volume del reattore
- $Q$ la portata volumetrica
##### Competizione tra trasporto e reazione
Nel sistema, due fenomeni agiscono in competizione:
1. **Trasporto fisico**, che tende a miscelare il sistema e a distribuire uniformemente il soluto;
2. **Reazione chimica o biochimica**, che consuma il soluto.
Se la reazione è **veloce**, il soluto viene trasformato prima che possa distribuirsi uniformemente. Se invece la reazione è **lenta**, la miscelazione può completarsi prima della trasformazione chimica.
#### Importanza della rappresentazione fisica prima di quella matematica
È fondamentale, nell'approccio a questi sistemi, ragionare prima fisicamente e poi matematicamente. La descrizione matematica, per quanto utile, rimane un’approssimazione della realtà. L’intuizione fisica consente di interpretare correttamente i fenomeni prima di rappresentarli con equazioni.
#### Ipotesi di lavoro: solo trasporto convettivo
Fino a questo punto, abbiamo descritto il trasporto all’interno della **fase fluida** assumendo che il passaggio di materia avvenga esclusivamente tramite **trasporto convettivo**, ossia associato al **trasporto netto di massa**.
Abbiamo considerato un tubo ideale in cui la materia entra e esce attraverso le sezioni terminali (ingresso e uscita), trascurando il contributo delle superfici laterali (le **pareti**) al trasporto.
##### Due meccanismi di trasporto: diffusivo e convettivo
Abbiamo identificato **due meccanismi principali di trasporto**:
1. **Diffusivo**, o molecolare – legato ai gradienti di concentrazione.
2. **Convettivo** – associato al movimento macroscopico del fluido e a un trasporto netto di massa.
Nelle equazioni di bilancio che abbiamo utilizzato per descrivere dispositivi come reattori o scambiatori, abbiamo stimato il flusso di materia solo **attraverso le superfici di ingresso e uscita**, escludendo volutamente ogni contributo diffusivo dalle pareti laterali.
##### Quando il trasporto diffusivo diventa rilevante
Tuttavia, sappiamo che il trasporto attraverso le superfici laterali può avvenire anche tramite **diffusione**. Un esempio tipico è il **trasporto capillare nel sangue**, in cui il flusso convettivo del plasma coesiste con un flusso diffusivo di soluti verso i tessuti circostanti.
In generale, anche se il nostro modello ideale rappresenta il sistema come un tubo, esso può essere
- **stretto e lungo**, 
- **largo e corto**.
La **forma geometrica** non è stata finora vincolata. Quello che cambia è il contributo del **trasporto diffusivo attraverso le pareti** (periferia del sistema), che può risultare non trascurabile a seconda del contesto.
Pertanto, sebbene il modello iniziale abbia semplificato il sistema limitandosi al solo trasporto convettivo, è necessario, in applicazioni reali, estenderlo includendo anche **contributi diffusivi**, soprattutto in sistemi biologici o materiali porosi. Il trasporto può avvenire:
- **dall’esterno verso l’interno** (ingresso di nutrienti o farmaci),
- oppure **dall’interno verso l’ambiente esterno** (eliminazione di metaboliti o tossine).
### Trasporto di soluti senza trasporto netto di massa
Un aspetto interessante nei fenomeni di trasporto riguarda la possibilità che un soluto venga trasferito da una zona a un’altra **senza che vi sia un trasporto netto di massa** del fluido. Questo accade, per esempio, quando il fluido è **stagnante**, ossia privo di movimento macroscopico. In tale condizione, l’unico meccanismo che consente il passaggio del soluto è la **diffusione molecolare**.
#### Esempi reali di trasporto diffusivo
Un caso tipico è quello dell’**ossigeno che penetra dalla superficie di un lago**: il fluido (l’acqua) è stagnante, e l’ossigeno si diffonde attraverso lo strato superficiale. Questo processo può essere fortemente limitato e influenzato da fattori ambientali, come l’inquinamento o la stratificazione delle temperature.
Un altro esempio riguarda i **tessuti biologici** con elevato contenuto d’acqua ma privi di circolazione attiva. Pensiamo, ad esempio, a un frammento di tessuto epiteliale oppure alla parete intestinale, dove il movimento del materiale è lento e il trasporto di alcune sostanze avviene principalmente per diffusione.
Nel caso dell’intestino, ad esempio, il **tempo di permanenza dei materiali** non è istantaneo, ma piuttosto prolungato. In questo intervallo, molecole come nutrienti o farmaci possono attraversare passivamente la parete intestinale, contribuendo al processo di assorbimento.
#### Caso del cerotto transdermico (patch)
Un esempio particolarmente chiaro è il **patch farmacologico**: un dispositivo contenente un principio attivo che, per diffusione, attraversa la pelle e raggiunge il flusso sanguigno.
Se la quantità rilasciata nel tempo è molto piccola rispetto a quella presente nel cerotto, la sua **concentrazione può essere considerata costante**, almeno approssimativamente. Questo caso rappresenta una **fonte ideale**: una sorgente da cui il soluto viene ceduto costantemente, senza che la concentrazione interna vari significativamente.
Analogamente, se nel compartimento ricevente (ad esempio il sangue) il soluto viene rapidamente distribuito ed eliminato, possiamo considerare anche quella zona una **sorgente o un pozzo ideale**, con concentrazione pressoché costante.
### Condizione per la diffusione: gradiente di concentrazione
Perché il **trasporto diffusivo** avvenga, deve esistere una **differenza di concentrazione** tra due regioni. È proprio questo gradiente che costituisce la forza motrice del processo diffusivo, descritto in forma semplificata dalla legge di Fick: $$J = -\mathcal D \frac{dC}{dx}$$Dove:
- $J$ è il flusso di materiale per unità di area
- $\mathcal D$: è il coefficiente di diffusione
- $\frac{dC}{dx}$ è il gradiente di concentrazione 
### Approccio sistematico alla descrizione del trasporto diffusivo
Per descrivere quantitativamente il processo di trasporto diffusivo in un sistema, ci interessano due aspetti:
1. **Il profilo di concentrazione**, ossia come varia la concentrazione del soluto tra la zona di ingresso e quella di uscita;
2. **Il flusso di materia**, ovvero la velocità con cui il soluto si sposta attraverso il mezzo.
Per affrontare il problema in modo ordinato, possiamo assumere alcune **ipotesi semplificative**, la prima delle quali è considerare **costante la sezione trasversale** del sistema, indicata con $A$. Questo rende più agevole l'applicazione delle equazioni del bilancio di massa.
#### Fonti e pozzi ideali: validità dell'approssimazione
L’approssimazione di **fonte o pozzo ideale** non è solo un costrutto teorico, ma si verifica in molti casi pratici, come nei sistemi in cui:
- Il rilascio della sostanza è lento rispetto alla quantità contenuta nella sorgente (es. cerotto),
- Il volume ricevente è sufficientemente grande da mantenere la concentrazione invariata (es. sangue).
In queste situazioni, le condizioni al contorno diventano più semplici da trattare e il problema di diffusione può essere risolto con metodi analitici o semi-analitici.
### Seconda ipotesi approssimativa: distribuzione uniforme su sezioni ortogonali
Un’ulteriore ipotesi semplificativa, molto comune nella modellazione dei fenomeni di trasporto, è assumere che **la concentrazione della specie sia distribuita in modo uniforme su ciascuna sezione ortogonale** all’asse principale del sistema (es. l’asse di un tubo o reattore). Questo consente di semplificare il problema e considerare la variazione della concentrazione **solo lungo una direzione**, che indichiamo con $z$.
#### Scelta del sistema di riferimento e definizione del volume di controllo
Per procedere alla scrittura di un’equazione di bilancio di materia, il primo passo è la scelta di un **sistema di riferimento** coerente con la simmetria del problema. In questo caso, utilizziamo un sistema **monodimensionale lungo l’asse** $z$, posizionando l'origine nella sezione di ingresso del nostro sistema.
Successivamente, si definisce il **volume di controllo**, ovvero il volume entro cui analizziamo gli scambi di materia. Poiché la variazione della concentrazione avviene solo lungo $z$, scegliamo un **cilindro infinitesimo** tra le sezioni $z$ e $z + \Delta z$, ciascuna di area $A$.
#### Bilancio generale di materia
L’equazione di bilancio di materia nella sua forma generale afferma che:
> **La velocità con cui la materia entra nel volume di controllo** è uguale a  
> **la velocità con cui essa esce**, più  
> **la velocità con cui essa viene generata (o consumata) all’interno** del volume.

Espressa matematicamente: $$\text{Ingresso - Uscita + Generazione = Accumulo}$$Nel caso stazionario, il termine di **accumulo** è nullo, quindi otteniamo: $$\text{Ingresso - Uscita + Generazione = 0}$$
#### Espressione dei termini di bilancio
##### Flusso entrante
Il flusso di materia che entra attraverso la sezione a $z$, espresso come **flusso molare** $J(z)$ (numero di moli per unità di tempo e superficie), moltiplicato per area $A(z)$, ci daà la portata molare in ingresso: $$\dot{n}_{in} = J(z) \cdot A(z)$$
##### Flusso uscente
Analogamente, il flusso in uscita dalla sezione a $z + \Delta z$ è : $$\dot{n}_{\text{out}} = J(z + \Delta z) \cdot A(z + \Delta z)$$
##### Termine di generazione della specie
All’interno del volume di controllo, la specie può essere **generata o consumata** da reazioni chimiche, processi biologici o fenomeni di assorbimento. Indichiamo la **velocità di generazione molare per unità di volume** con $R_{j}$. Quindi, il termine totale di generazione (o consumo) nel volume di controllo è: $$R_{j} \cdot A(z) \cdot \Delta z$$Se la specie partecipa a più reazioni, allora $R_{j}$ rappresenta **la somma delle velocità di reazione** relative a tute le reazioni in cui essa è coinvolta.
#### Formula finale del bilancio di materia
Mettendo insieme tutti i termini, l’equazione completa di bilancio stazionario diventa: $$J(z) \cdot A(z) - J(z + \Delta z) \cdot A(z + \Delta z) + R_{j} \cdot A(z) \cdot \Delta z = 0$$Dividendo ora per $\Delta z$ e passando al limite per $\Delta z \to 0$, otteniamo l'equazione differenziale del bilancio di materia lungo $z$: $$\frac{d}{dz}[J(z) \cdot A(z)] + R_{j} = 0$$
##### Osservazioni sulla portata molare
Il prodotto di $J(z) \cdot A(z)$ rappresenta la **portata molare** della specie lungo $z$, cioè il numero di moli che attraversano una sezione per unità di tempo. Scrivere l’equazione in questa forma rende evidente il legame tra il flusso e il bilancio di massa.
Con queste ipotesi e definizioni, abbiamo derivato una forma generale del bilancio di materia in un sistema con geometria semplificata e reazioni interne. Questo schema può essere adattato e specificato ulteriormente per includere effetti diffusivi, convettivi o reattivi, a seconda del sistema fisico o biologico considerato.
#### Velocità di generazione e termine di accumulo
Nel bilancio di materia, la **velocità di generazione** $R_{j}$ rappresenta al quantità di materia (espressa in moli) della specie $J$ che viene **prodotta o consumata** per effetto di reazioni chimiche o altri meccanismi, per **unità di volume e di tempo**. $$R_{j} = \text{velocità netta di generazione della specie j} \quad \left[ \frac{\text{mol}}{\text{m}^3 \cdot s} \right]$$Per ottenere la **quantità totale generata** all'interno del volume di controllo, si moltiplica $R_{j}$ per il volume $V$.
Il **termine di accumulo**, invece, tiene conto della variazione temporale della concentrazione nel volume: $$\text{Accumulo} = \frac{\partial C_{j}}{\partial t} \cdot V$$Dove $C_{j}$ è la concentrazione della specie $j$.
#### Espressione del flusso nei diversi meccanismi
Nel **trasporto convettivo**, il flusso molare $J$ (in $\frac{mol}{m^2 \cdot s}$)è dato dal prodotto tra **velocità del fluido** $v$ e la **concentrazione** $C_{j}$: $$J = v \cdot C_{j}$$Nel **trasporto diffusivo**, si applica la **legge di Fick** (analoga alla legge di Fourier per il calore e alla legge di Newton per la quantità di moto): $$J = - \mathcal D_{j} \frac{\partial C_{j}}{\partial z}$$Dove:
- $\mathcal D_{j}$ è il **coefficiente di diffusione** della specie $j$ nel mezzo considerato
- $\frac{\partial C_{j}}{\partial z}$ è il **gradiente di concentrazione** lungo la direzione $z$.
Il segno negativo indica che il flusso si muove **in direzione opposta** al gradiente di concentrazione.
##### Applicazione del bilancio con diffusione
Supponendo che:
1. La sezione trasversale $A$ sia costante
2. Il flusso sia solo diffusivo
Il **bilancio differenziale di materia** può essere quindi scritto come: $$-\frac{\partial}{\partial z}J(z) + R_{j} + \frac{\partial C_{j}}{\partial t} = 0$$Sostituendo a $J(z)$ la **legge di Fick**, quindi: $J(z) = -\mathcal D_{j} \frac{\partial C_{j}}{\partial z}$, otteniamo: $$\frac{\partial}{\partial z}\left( \mathcal D_{j} \frac{\partial C_{j}}{\partial z}\right) + R_{j} + \frac{\partial C_{j}}{\partial t} = 0$$
###### Caso generale: diffusività dipendente dalla concentrazione
In alcuni materiali, come tessuti biologici o mezzi polimerici, il **coefficiente di diffusione** $\mathcal D_{j}$ non è costante, ma **dipende dalla concentrazione** della specie o dalla presenza di altre sostanze. Un esempio è l’utilizzo del **DMSO (dimetilsolfossido)** come veicolo transdermico per farmaci: il DMSO altera la struttura della pelle aumentando la permeabilità e quindi la **mobilità** delle molecole.
In questi casi, la diffusività non è una costante, ma una funzione: $$D_{j} = D_{j}(C_{j})$$L'equazione qui diventa: $$\frac{\partial}{\partial z}\left( \mathcal D_{j}(C_{j}) \frac{\partial C_{j}}{\partial z}\right) + R_{j} + \frac{\partial C_{j}}{\partial t} = 0$$Questo comporta una maggiore complessità analitica o numerica nella risoluzione.
#### Caso semplificato: diffusività costante
Se invece si assume che $D_{j}$ sia costante (ipotesi comune in prima approssimazione), allora si può portare fuori dalla derivata: $$-D_{j} \frac{\partial^2C_{j}}{\partial z^2} + R_{j} + \frac{\partial C_{j}}{\partial t} = 0$$Questa è la **forma classica dell’equazione di diffusione-reazione**, che descrive l’evoluzione della concentrazione nel tempo e nello spazio per una specie soggetta a diffusione e reazione: $$\frac{\partial C_{j}}{\partial t} = D_{j} \frac{\partial^2 C_{j}}{\partial z^2} - R_{j}$$Il passaggio dalla forma generale a quella semplificata dipende dalla natura del mezzo e dalle condizioni operative. In sistemi biologici complessi o dispositivi farmacologici avanzati, come i cerotti transdermici con veicoli chimici (es. DMSO), occorre tenere conto dell'effetto delle concentrazioni sul coefficiente di diffusione per ottenere un modello realistico.
##### Segno del termine di reazione: produzione o consumo
Nel bilancio di materia, il termine $R_{j}$ che rappresenta la **velocità di reazione** può essere interpretato sia come un **termine di produzione** che come un **termine di eliminazione** della specie $J$. Di conseguenza, il **segno con cui compare nell'equazione cambia**:
- Se $R_{j} > 0$, si ha **produzione** della specie
- Se $R_{j} < 0$, si ha **consumo** della specie
L’interpretazione corretta dipende dal fenomeno fisico in esame e dal verso del bilancio.
##### Equazione di bilancio per trasporto diffusivo
Nel caso in cui la materia entri ed esca dal sistema **esclusivamente per diffusione**, l’equazione di bilancio in una dimensione (lungo l’asse $z$) assume la forma: $$\frac{\partial C_{j}}{\partial t} = D_{j} \frac{\partial^2 C_{j}}{\partial z^2} - R_{j}$$Questa equazione è valida sotto l’ipotesi che il **trasporto convettivo sia trascurabile**, e che il **coefficiente di diffusione** $D_{j}$ sia costante.
##### Interpretazione fisica dei termini
Per comprendere davvero questa equazione, è fondamentale **interpretare i termini fisicamente**, non solo matematicamente:
- Il termine $$\frac{\partial^2C_{j}}{\partial z^2}$$rappresenta la **variazione del gradiente di concentrazione**, ovvero la **variazione del flusso diffusivo** lungo $z$. Questo riflette il fatto che il flusso diffusivo non è uniforme: può cambiare da un punto all'altro. 
- Questo **gradiente del flusso** indica se **più materia entra rispetto a quella che esce**, o viceversa. In altre parole, è una misura del **flusso netto** all’interno del volume considerato.
- Il termine $R_{j}$ ci dice **quanta materia è generata o consumata** nel sistema per unità di volume e tempo.
- Infine, $$\frac{\partial C_{j}}{\partial t}$$è il **termine di accumulo**, cioè la variazione della concentrazione nel tempo.
#### Forma generale dell'equazione di bilancio
La forma completa e fisicamente interpretata dell’equazione di bilancio per trasporto puramente diffusivo, con generazione o consumo della specie, è: $$\underbrace{\frac{\partial C_J}{\partial t}}_{\text{Accumulo}} = \underbrace{D_J \frac{\partial^2 C_J}{\partial z^2}}_{\text{Diffusione}} - \underbrace{R_J}_{\substack{\text{Reazione} \\ \text{o consumo}}}$$Questa è la **Mass Balance Equation** (MBE) per sistemi diffusivi. Ci fornisce un modello quantitativo per prevedere **come evolve la concentrazione** di una specie nel tempo e nello spazio, tenendo conto della **diffusione** e delle **trasformazioni chimiche o biologiche**.
#### Applicazioni: analisi dei profili di concentrazione
Il prossimo passo nell’analisi dei fenomeni di trasporto consiste nell’**analizzare i profili di concentrazione** in dispositivi o sistemi reali. A seconda delle condizioni al contorno (concentrazioni fisse, flussi imposti, simmetrie, ecc.), si otterranno **forme specifiche dei profili** che descrivono l’andamento della concentrazione lungo il sistema.
Questa parte del lavoro consisterà quindi nel **risolvere l’equazione di bilancio** in diversi casi, al fine di comprendere meglio la dinamica della specie $J$ in presenza di diffusione e reazione.
#### Caso particolare: assenza di generazione
Analizziamo ora un caso specifico del bilancio di materia: **assenza di generazione**. In tale contesto, il termine di reazione $R_{j}$ scompare dall'equazione. Il **bilancio di materia** si semplifica, e la variazione del flusso netto è interamente bilanciata dal **termine di accumulo**
L'equazione assume la forma: $$\frac{\partial C_{j}}{\partial t} = D_{j} \frac{\partial^2C_{j}}{\partial z^2}$$Questa è nota come la **seconda legge di Fick**. La **prima legge di Fick**, invece, definisce il **flusso** diffusivo: $$J = - \mathcal D_{j} \frac{\partial C_{j}}{\partial z}$$
##### Caso stazionario senza generazione
Se consideriamo anche un **regime stazionario**, cioè $\frac{\partial C_{j}}{\partial t} = 0$, e nessuna generazione (cioè $R_{j} = 0$), otteniamo una forma ulteriormente semplificata: $$\frac{\partial^2C_{j}}{\partial z^2} = 0$$Si tratta di un’equazione differenziale del secondo ordine, la cui **soluzione generale** è una funzione lineare: $$C_{j}(z) = Az + B$$Dove $A$ e $B$ sono costanti da determinare attraverso le **condizioni al contorno**. 
###### Condizioni al contorno: sorgente e scarico ideali
Per determinare i valori delle costanti $a$ e $b$, è necessario specificare due **condizioni al contorno**, in quanto l'equazione è del secondo ordine. In un sistema con
- **Sorgente ideale** all'ingresso $z = 0$, dove $C_{j}(0) = C_{\text{in}}$
- **Scarico ideale** all'uscita $z = L$, dove $C_{j}(L) = C_{out}$
Si ottiene: $$\begin{cases} C_{J}(0) = C_{in} \\ C_{j}(L) = C_{out} \end{cases}$$Sostituendo nella soluzione generale: $$C_{j}(z) = C_{\text{in}} + \left( \frac{C_{out} - C_{in}}{L} \right)z$$Il profilo della concentrazione è **lineare** lungo il dispositivo.
#### Caso con due strati di diffusione
Supponiamo ora un sistema più complesso, costituito da **due materiali sovrapposti**, ciascuno con un proprio coefficiente di diffusione:
- Primo strato: lunghezza $L_{1}$, diffusività $D_{j1}$
- Secondo strato: lunghezza $L_{2}$, diffusività $D_{j_{2}}$
La soluzione per ogni strato è **linearmente decrescente** (data la forma dell’equazione in regime stazionario senza generazione): $$\begin{cases} C_{j}(z) = a_{1}z + b_{1} \quad \text{per } 0 \leq z \leq L_{1} \\ C_{j}(z) = a_{2}z + b_{2} \quad \text{per } L_{1} \leq z \leq L_{1} + L_{2} \end{cases}$$
##### Condizioni di interfaccia tra i due strati
Alla **superficie di contatto** tra i due materiali (in $z = L_{1}$), devono valere due condizioni:
- **Continuità della concentrazione** $$C_{j}^{(1)}(L_{1}) = C_{j}^{(2)}(L_{1})$$
- **Continuità del flusso**: $$-\mathcal D_{j_{1}} \frac{dC_{j}^{(1)}}{dz} \Bigg|_{z = L_{1}} = - \mathcal D_{j_{2}} \frac{dC_{j}^{(2)}}{dz} \Bigg|_{z = L_{1}}$$
Queste due condizioni permettono di collegare i due profili lineari, assicurando che la **concentrazione** e il **flusso** siano compatibili fisicamente attraverso l’interfaccia.
Il **profilo di concentrazione complessivo** sarà quindi **a tratti lineare**, con una **pendenza diversa in ciascun materiale**, proporzionale alla rispettiva diffusività. Se il secondo materiale è meno permeabile (cioè ha un $\mathcal D_{j}$ più basso), il **gradiente di concentrazione sarà più ripido**.
Questo comportamento è comune in strutture stratificate come:
- Membrane a doppio strato
- Tessuti biologici multilivello
- Barriere cutanee con strati epiteliali e sottocutanei
##### Determinazione del flusso diffusivo nei sistemi stratificati
Consideriamo un sistema composto da **due strati materiali in serie**, con differenti **coefficiente di diffusione**. Il soluto attraversa entrambi gli strati con un **flusso stazionario** e **puramente diffusivo**, in assenza di reazione o accumulo.
###### Espressione del flusso nel primo strato
Nel primo strato, di lunghezza $L_{1}$ e diffusività $D_{j_{1}}$, il flusso $J$ può essere espresso tramite la **prima legge di Fick**: $$J = -D_{j_{1}} \frac{C_{2} - C_{1}}{L_{1}}$$Dove:
- $C_{1}$ è la concentrazione all'inizio dello strato
- $C_{2}$ è la concentrazione al termine dello strato.
###### Espressione del flusso nel secondo strato. 
Nel secondo strato, di lunghezza $L_{2}$ e diffusività $D_{j_{2}}$, si ha: $$J = -\mathcal D_{j_{2}} \frac{C_{3} - C_{2}}{L_{2}}$$Dove $C_{3}$ è la concentrazione finale all'uscita del secondo strato. 
##### Condizioni di continuità del flusso all'interfaccia
Poiché l’interfaccia tra i due strati **non ha volume** (quindi non vi è accumulo) e **non avviene reazione chimica**, si impone la condizione di **continuità del flusso**: $$J_{1} = J_{2} = J_{3}$$Questa uguaglianza permette di legare le concentrazioni $C_{1}, C_{2}, C_{3}$, attraverso il medesimo flusso. 
##### Interpretazione del sistema come resistenze in serie
Possiamo riformulare il problema in **analogia elettrica**, interpretando ogni strato come una **resistenza al trasporto diffusivo**:
- Il flusso $J$ è l'equivalente della **corrente elettrica**
- La **differenza di concentrazione** è l'equivalente del **potenziale elettrico**
- Il **reciproco della diffusività** funge da **resistenza specifica**.
Scrivendo il flusso totale: $$J = \frac{C_{3} - C_{1}}{\frac{L_{1}}{D_{j_{1}}}+ \frac{L_{2}}{D_{j_{2}}}}$$Dove:
- $\frac{L_{1}}{D_{j_{1}}}$ è la resistenza del primo strato
- $\frac{L_{2}}{D_{j_{2}}}$ è la resistenza del secondo strato
##### Analogia con la legge di Ohm
Questa relazione è completamente analoga alla **legge di Ohm** per circuiti in corrente continua: $$I = \frac{\Delta V}{R_{1} + R_{2}}$$Dove $I$ è la corrente, $\Delta V$ la differenza di potenziale e $R$ la resistenza. Nell'analogia per il trasporto di materia: 
- $J$ è il flusso
- $C_{3} - C_{1}$ è la differenza di concentrazione
- $\frac{L}{D}$ è la resistenza al trasporto.
##### Importanza delle proprietà dei materiali all'interfaccia
Se i due materiali hanno **diverse proprietà di solubilità**, cioè il soluto si scioglie in modo differente nei due mezzi, bisogna considerare una **discontinuità nella concentrazione** all’interfaccia. Questo fenomeno si osserva, ad esempio, tra mezzi **idrofilici** e **idrofobici**.
In tal caso, non vale più la condizione $C^{(1)} = C^{(2)}$ all'interfaccia, ma entra in gioco il **coefficiente di ripartizione $K$**: $$C^{(2)} = K \cdot C^{(1)} \quad \text{all'interfaccia}$$Dove:
- $C^{(1)}$: concentrazione nella fase 1
- $C^{(2)}$: concentrazione nella fase 2
- $K$: dipende dalla **solubilità relativa** del soluto nei due materiali. 
Abbiamo ottenuto un modello completo per il trasporto diffusivo in **sistemi multistrato**, sia con condizioni di **continuità** che con **discontinuità** all’interfaccia. La comprensione e l’uso dell’**analogia elettrica** sono strumenti potenti per analizzare e semplificare la modellazione dei flussi di materia.
Per approfondire, è possibile esercitarsi assegnando valori numerici a:
- diffusività,
- lunghezze degli strati,
- concentrazioni ai bordi
e calcolare:
- flussi,
- resistenze,
- profili di concentrazione.