# Fenomeni di trasporto nei vasi sanguigni
Il processo di trasporto delle specie chimiche all’interno di un fluido, come ad esempio il sangue, comporta un’analisi dettagliata del modo in cui queste specie si muovono all’interno del sistema vascolare. Quando un fluido entra in un vaso, esso trascina con sé determinate sostanze, e ciò genera effetti rilevanti, soprattutto nel contesto della fisiologia dei tessuti.
## Differenza di concentrazione e trasporto di ossigeno
Nel momento in cui il sangue penetra all'interno del vaso, porta con sé ossigeno in concentrazione elevata. Tuttavia, in prossimità della parete del vaso, la concentrazione di ossigeno risulta più bassa, in quanto le cellule presenti nei tessuti adiacenti consumano continuamente questa molecola per le proprie funzioni metaboliche.
Questa differenza di concentrazione genera un gradiente, il quale induce un flusso di ossigeno dal sangue verso i tessuti. Il fenomeno è guidato dalla legge del trasporto molecolare, secondo cui il flusso è proporzionale alla forza motrice del sistema, in questo caso la differenza di concentrazione: $$J = -D \cdot \nabla C$$Dove:
- $J$ è il flusso di massa della specie
- $D$ è il coefficiente di diffusione
- $\nabla C$ è il gradiente di concentrazione. 
## Distribuzione assiale della concentrazione di ossigeno
Se osservassimo il comportamento della concentrazione di ossigeno lungo l'asse del vaso (cioè da ingresso a uscita), potremmo notare che essa tende a diminuire. Questo accade perché, lungo il tragitto, l’ossigeno viene progressivamente consumato dalle cellule circostanti. Indicando l'origine del sistema di riferimento all’ingresso del vaso, possiamo immaginare un profilo di concentrazione decrescente in direzione longitudinale: $$C(x) ↘ \quad \text{per} \quad x \rightarrow L$$Dove:
- $C(x)$ rappresenta la concentrazione lungo l'asse $x$ del vaso. 
- $L$ è la lunghezza del tratto considerato
## Distribuzione radiale della concentrazione
Osservando invece la distribuzione della concentrazione lungo il raggio del vaso, ovvero dalla parte centrale (asse) verso la periferia (parete), notiamo un comportamento diverso. Affinché l’ossigeno venga trasportato efficacemente dal centro verso l’esterno, è necessario che vi sia una differenza di concentrazione anche in questa direzione: $$\frac{dC}{dr} < 0$$Questo garantisce un flusso radiale verso i tessuti, dove la richiesta di ossigeno è costante a causa del metabolismo cellulare. In assenza di questo gradiente, non ci sarebbe trasporto efficace verso l’esterno.
## Interazione coi tessuti cellulari
Nel tessuto che circonda il capillare, sono presenti diverse tipologie cellulari (epatiche, muscolari, gastriche, ecc.) che necessitano di ossigeno per svolgere le loro funzioni. Le cellule mantengono costantemente una bassa concentrazione di ossigeno al loro interno perché lo consumano rapidamente. Questa condizione mantiene il gradiente necessario per il trasporto continuo.
L’ossigeno, essendo un nutriente, deve quindi sempre viaggiare da una zona ad alta concentrazione (sangue) verso una zona a bassa concentrazione (tessuto). Il contrario si verificherebbe solo per i metaboliti di scarto, che viaggiano in direzione opposta (dal tessuto al sangue).
### Comportamento dei metaboliti e concetto di membrana pseudo-omogenea
Nel caso di sostanze di scarto, la direzione del flusso sarà invertita. In tali casi, la concentrazione del metabolita è più alta nei tessuti e più bassa nel sangue, e questo genera un trasporto verso il flusso sanguigno.
Infine, il passaggio di qualsiasi soluto attraverso la parete del capillare può essere considerato come un trasferimento attraverso una **membrana pseudo-omogenea**. Questo concetto indica che, anche se la parete non è una vera e propria membrana selettiva, si comporta come tale per il trasporto delle specie, agendo come un’interfaccia che regola il flusso di massa.
### Velocità di trasporto e condizioni all'interfaccia
Come abbiamo accennato, il trasporto di una specie chimica all’interno di un vaso può avvenire a velocità diverse. In genere si assume che il trasporto avvenga con una **velocità elevata** rispetto al movimento della sostanza all’interno del fluido, ad esempio nel caso dell’ossigeno nel sangue.  
Una “velocità elevata” implica che il sistema raggiunge rapidamente condizioni di equilibrio locale, specialmente in prossimità dell’interfaccia tra il sangue e i tessuti.
All’interfaccia tra due fasi (come sangue e tessuto), si può assumere che vi sia **equilibrio termodinamico**, ovvero le concentrazioni sono legate da una relazione di equilibrio. Ciò significa che possiamo descrivere il comportamento delle specie sia dal lato del sangue, sia dal lato del tessuto, assumendo continuità di flusso e discontinuità di concentrazione.
### Concentrazione a cavallo dell'interfaccia: salto di concentrazione
Prendiamo come esempio una **sostanza idrofobica**. Questa avrà una **bassa solubilità nel sangue**, ma una **maggiore solubilità nella membrana cellulare**, grazie alla presenza di un doppio strato lipidico. Questo comporta un **salto di concentrazione** all’interfaccia: $$C_{\text{membrana}} > C_{\text{sangue}}$$La relazione tra queste due concentrazioni è governata dalla **condizione di equilibrio**: $$\frac{C_{\text{tessuto}}}{C_{\text{sangue}}} = K$$Dove $K$ è una costante di ripartizione dipendente dalla natura chimico-fisica della specie
## Trasporto attraverso il tessuto e diffusione molecolare
Una volta attraversata la parete del capillare, la specie entra nel tessuto. Se il tessuto è, ad esempio, fortemente idratato, la solubilità della sostanza potrebbe diminuire. In questo caso, il trasporto all’interno del tessuto avviene prevalentemente per diffusione molecolare.  
In condizioni ideali (cioè senza consumo), il profilo di concentrazione all’interno del tessuto è **lineare**: $$C(x) = C_{0} - \left( \frac{C_{0} - C_{L}}{L} \right)x$$Dove:
- $C_{0}$ è la concentrazione all'interfaccia
- $C_{L}$ è la concentrazione a distanza $L$
- $x$ è la coordinata lungo al direzione del trasporto
Tuttavia, nel tessuto sono presenti **cellule attive**, che consumano la sostanza trasportata (ad esempio l’ossigeno). Pertanto, il trasporto non è solo fisico, ma è **accoppiato a reazioni metaboliche**.
In questo caso, la variazione di concentrazione **non sarà più lineare**. La curva sarà **più che lineare** (concava), a causa del consumo locale della sostanza: $$\frac{d^2C}{dx^2} = \frac{R(C)}{D}$$Dove:
- $R(C)$ rappresenta la velocità di reazione (o di consumo)
- $D$ è il coefficiente di diffusione
La pendenza della curva dipende dall’intensità del consumo: maggiore è il consumo cellulare, più rapida sarà la diminuzione della concentrazione lungo la direzione del trasporto.
### Sintesi del processo di trasporto multistadio
A questo punto possiamo costruire un quadro generale del fenomeno di trasporto, che si articola in **più fasi distinte**:
1. **Trasporto all’interno del fluido**:  
    La specie è veicolata dal flusso ematico lungo il vaso, con profilo di concentrazione che varia lungo l’asse.
2. **Trasferimento all’interfaccia**:  
    Attraverso l’interfaccia tra fluido e parete capillare, si manifesta un salto di concentrazione governato dall’equilibrio termodinamico.
3. **Diffusione nella parete vascolare**:  
    Il soluto attraversa una parete eterogenea (come una membrana o una barriera cellulare).
4. **Diffusione e reazione nel tessuto**:  
    All’interno del tessuto il trasporto avviene con meccanismo diffusivo, ma subisce anche il contributo del metabolismo cellulare.
## Descrizione matematica del trasporto di materia
Nella scorsa lezione abbiamo introdotto l’idea di dover descrivere in termini matematici i **fenomeni di trasporto**. In particolare, ci siamo concentrati sull’obiettivo di costruire una **equazione di bilancio di materia**, nota anche nella letteratura anglosassone come **Mass Transport Balance Equation**.
Tale equazione si basa su un principio fondamentale della fisica: il **principio di conservazione**. Ma a cosa si riferisce questo principio? Si applica alla **massa totale** del sistema, non alla singola specie. È da questa osservazione che partiremo per estendere il concetto di bilancio: non solo per la massa complessiva, ma anche per **ciascuna specie** presente all’interno di un sistema multicomponente.
### Dalla continuità al bilancio di specie
Quando trattiamo la **massa totale**, sappiamo già scrivere l’equazione corrispondente: si tratta della **equazione di continuità**, che rappresenta la conservazione della massa totale. Tuttavia, per descrivere il trasporto di una **singola specie chimica**, sarà necessario aggiungere ulteriori termini all’equazione di base.
### Meccanismi fondamentali del trasporto
Per rappresentare il comportamento delle specie chimiche in un sistema, è essenziale riconoscere i **meccanismi principali** che governano il trasporto. Ne abbiamo identificati due:
1. **Trasporto convettivo**  
    Associato al moto netto del fluido, dove la specie è trasportata lungo il sistema seguendo il flusso macroscopico. Si verifica, ad esempio, in un tubo, un capillare, una membrana o un compartimento qualsiasi.
2. **Trasporto diffusivo molecolare**  
    Avviene per effetto di **gradiente di concentrazione** e si manifesta anche in assenza di moto macroscopico del fluido.
A volte si parla di un terzo meccanismo, che però può essere considerato come **una combinazione dei due precedenti**.
#### Trasporto convettivo e forze coinvolte
Il **trasporto convettivo** è legato alla presenza di **forze meccaniche** che agiscono sul sistema. Queste forze non solo causano lo spostamento della materia, ma contribuiscono anche a determinare la **distribuzione spaziale** delle specie chimiche all’interno del volume di controllo.
Abbiamo già visto concetti simili quando abbiamo studiato il trasporto di **quantità di moto**: ora vedremo che anche nel trasporto di materia, le forze influenzano in modo significativo l’evoluzione della concentrazione.
### Bilancio macroscopico su volume di controllo
Per iniziare la trattazione matematica, si considera un **bilancio macroscopico**, ovvero un bilancio riferito a un **volume finito**. Questo volume è detto **volume di controllo**, ed è associato a una **superficie di controllo** che lo delimita.
> Il requisito fondamentale è che la **superficie di controllo** debba **intersecare le superfici** attraverso cui la materia entra o esce dal sistema.

La scelta del volume di controllo può essere ottimizzata sfruttando eventuali **simmetrie** presenti nel sistema. Questo vale anche nel caso del bilancio scritto in forma **differenziale**, dove il volume tende a zero.
### Forma generale dell'equazione di bilancio di materia
Durante la lezione precedente abbiamo scritto l’equazione del bilancio globale in forma macroscopica. Essa descrive quanto segue:

> **Velocità con cui la materia entra** nel volume di controllo  
> **+**  
> **Velocità con cui la materia è generata (o consumata)** all’interno del volume  
> **=**  
> **Velocità con cui la materia esce**  
> **+**  
> **Velocità con cui la materia si accumula** nel volume

Formalmente, possiamo scriverla come: $$\text{Ingresso + Generazione = Uscita + Accumulo}$$In forma simbolica: $$\int_{\partial V} \mathbf J \cdot \mathbf{n} \, dS + \int_{V} R \, dV = \frac{d}{dt} \int_{V} C \, dV$$Dove:
- $\mathbf{J}$ è il flusso totale (convettivo + diffusivo)
- $R$ è il termine di generazione (positivo se c'è produzione, negativo se c'è consumo)
- $C$ è la concentrazione della specie
- $V$ è il volume di controllo
- $\partial V$ è la superficie del volume
#### Significato del termine di generazione
Il **termine di generazione** può essere presente in entrambi i membri dell'equazione. La sua collocazione ha un significato importante:
- Se compare nel **primo membro**, rappresenta una **velocità di produzione** (positiva), dovuta ad una reazione chimica o biochimica.
- Se è nel **secondo membro**, può essere interpretato come una **velocità di consumo**, quindi un termine negativo.
### Equazione di bilancio e principio di conservazione
Le equazioni che utilizziamo per descrivere i fenomeni di trasporto **non sono automatiche espressioni del principio di conservazione**, a meno che non vengano formulate correttamente come **equazioni di bilancio**.  
Per garantire la validità del principio di conservazione, dobbiamo scrivere **un’equazione per ciascuna specie** presente nel sistema. Se nel mezzo sono presenti $n$ specie chimiche, allora saranno necessarie $n$ **equazioni di bilancio**, una per ogni specie. 
Questa necessità nasce dal fatto che, per determinare le $n$ **concentrazioni incognite** (una per ciascuna specie in ogni punto del dominio), servono $n$ equazioni indipendenti. In alternativa, potremmo scrivere un’equazione di bilancio per la **massa totale**, ma ciò non sarebbe sufficiente a determinare il profilo completo delle singole specie.
#### Forma integrale del bilancio di materia
La **forma macroscopica o integrale** dell’equazione di bilancio include termini come:
- **Accumulo** della specie all’interno del volume di controllo,
- **Generazione o consumo** della specie (ad esempio per reazione),
- **Flusso netto attraverso la superficie** che delimita il volume.
In forma generale: $$\frac{d}{dt} \int_{V}C_{i} \, dV = - \int_{\partial V} \mathbf{J}_{i} \cdot \mathbf{n} \, dS + \int_{V} R_{i} dV$$Dove:
- $C_{i}$ è la concentrazione della specie $i$
- $\mathbf{J}_{i}$ è il flusso di materia della specie $i$
- $R_{i}$ è il tasso di generazione (o consumo) per reazione chimica
#### Distribuzione della specie e ruolo della convezione
Se le concentrazioni delle specie risultano **uniformi** in ogni punto del volume (condizione detta _completamente miscelata_), la trattazione si semplifica notevolmente. Ma quando è possibile questa ipotesi?
È possibile solo se esiste **un meccanismo efficace di rimescolamento**, come avviene in molti sistemi ingegneristici.
Pensate a quando aggiungete zucchero nel cappuccino: per uniformarne la distribuzione, lo **mescolate meccanicamente**. Allo stesso modo, nei reattori chimici, si impiegano **agitatore meccanici** (come eliche) per garantire l’omogeneità del sistema.
##### Miscelatori statici: trucchi fluidodinamici
Non sempre è necessario un agitatore attivo. Esistono dei dispositivi chiamati **miscelatori statici** (_static mixers_) che consentono di ottenere una buona miscelazione semplicemente **alterando il percorso del fluido**.
Ad esempio
- Inserendo **cilindri** o ostacoli lungo il percorso del fluido,
- Aggiungendo **buffers** o **barriere** sulla parete interna del condotto.
Questi elementi provocano **deviazioni e incroci dei flussi**, inducendo turbolenza e mescolamento. Il principio è simile a ciò che accade nel flusso intorno a un oggetto immerso: il fluido, per aggirarlo, genera vortici e si rimescola. Quando più oggetti sono presenti e vicini, il rimescolamento è ancora più intenso.
#### Condizione di completo mescolamento
Quando possiamo ritenere il sistema **completamente miscelato**, i termini di **accumulo** e **generazione** assumono forme semplificate:
- Il **termine di accumulo** diventa: $$\frac{d(C_{i} \cdot V)}{dt}$$Dove $V$ è il volume del sistema e $C_{i}$ la concentrazione uniforme della specie
- Il **termine di generazione** (o consumo) diventa proporzionale al volume: $$R_{i} \cdot V$$
### Espressione della velocità di reazione
Nel contesto delle reazioni chimiche, il termine di generazione si lega alla **cinetica chimica**. Supponiamo che la specie $R$ sia un reagente: la sua velocità di consumo per unità di volume si indica con $r_{R}$ (in minuscolo), ed è tipicamente espressa come: $$r_{R} = -k \cdot C_{R}^n$$Dove:
- $k$ è la costante cinetica della reazione
- $C_{R}$ è la concentrazione della specie reagente
- $n$ è l'ordine di reazione rispetto a quella specie. 
Per ottenere il **tasso totale di consumo** nel volume, si moltiplica per il volume $V$: $$\text{Totale Generazione =} r_{R} \cdot V$$Per modellare accuratamente un sistema che coinvolge fenomeni di trasporto, dobbiamo:
1. Scrivere **un’equazione di bilancio per ogni specie** coinvolta,
2. Considerare **i meccanismi di trasporto** (convezione e diffusione),
3. Includere **la cinetica chimica** quando sono presenti reazioni.
In questo modo possiamo ricavare il profilo di concentrazione spazio-temporale di ogni specie nel sistema.
#### Termine cinetico e dipendenza dalle concentrazioni
Nella lezione precedente abbiamo discusso del **termine cinetico** e del suo significato. Esso rappresenta la **velocità di reazione specifica**, ovvero la **velocità riferita all’unità di volume**.
Questa velocità dipende principalmente, in **prima approssimazione**, dalle **concentrazioni delle specie chimiche** presenti nel sistema reattivo. Tuttavia, essa può essere influenzata anche da altri fattori funzionali, come:
- la **temperatura**,
- il **pH** del mezzo,
- la **forza ionica**,
- la **concentrazione di enzimi** (nel caso di reazioni biochimiche),
- la **presenza di catalizzatori** o inibitori.
Questa relazione complessiva tra la velocità e le variabili del sistema prende il nome di **equazione cinetica**, e può essere considerata una **relazione costitutiva** del processo chimico, se dedotta da osservazioni sperimentali o modelli teorici.
#### Distribuzione uniforme delle specie e implicazioni sul bilancio
Se le **concentrazioni delle specie** sono **uniformi** all'interno del volume di controllo, allora anche la **velocità di reazione** sarà costante nello spazio. In questo caso, il termine di reazione può essere **estratto fuori dall’integrale** nella formulazione macroscopica del bilancio di materia. $$\text{Velocità totale di reazione} = r_{i} \cdot V$$Dove:
- $r_{i}$ è la velocità di reazione specifica della specie $i$
- $V$ è il volume del sistema
Allo stesso modo si semplifica anche il calcolo del **termine di accumulo** o del **consumo**.
Se, al contrario, le **concentrazioni non sono uniformi**, è necessario **integrare la velocità di reazione su tutto il volume**, sommandone i contributi locali: $$\text{Velocità totale di reazione} = \int_{V} r_{i}(\mathbb x) \, dV$$
#### Bilanci di materia su base massica e molare
Quando si scrivono equazioni di bilancio, è importante sapere a **quale quantità ci si riferisce**: **massa** o **moli**.
Nel bilancio di massa, un termine cruciale è il **flusso di massa della specie j**, espresso come: $$\dot{m}_{j} = \dot{m}_{\text{totale}} \cdot w_{j}$$Dove:
- $\dot{m}_{totale}$ è la portata massica totale del flusso entrante o uscente
- $w_{j}$ è la **frazione massica** della specie $j$
La **concentrazione** può essere espressa in molteplici forme:
- concentrazione molare (mol/L)
- concentrazione molare (mol/kg solvente)
- frazione molare o massica
- densità di massa (kg/m$^3$)
Tutte queste espressioni sono **convertibili tra loro**, e la scelta dipende dal contesto e dall'obiettivo del bilancio. 
##### Conversione tra quantità molari e massiche
Il **termine di velocità di reazione** è solitamente espresso in termini molari: $$r_{j} = \frac{\text{mol}_{j}}{\text{tempo} \cdot \text{volume}} = \frac{\text{mol}_{j}}{s \cdot m^3}$$Per convertirlo in **massa prodotta o consumata**, si deve moltiplicare per il **peso molecolare** della specie $j$ e per il volume del sistema: $$\dot{m}_{j} = r_{j} \cdot M_{j} \cdot V$$Dove:
- $M_{j}$ è il peso molecolare della specie $j$
- $V$ è il volume
In alternativa, se si vuole ottenere la **concentrazione massica**, si può procedere così: $$\begin{gather} \text{Concentrazione massica} = C_{j}^\text{molare} \cdot M_{j} \\ \left[ \frac{kg}{m^3} \right] =\left[ \frac{mol}{m^3} \right] \cdot \left[ \frac{kg}{mol} \right] \end{gather}$$E, infine, per ottenere la **frazione massica** della specie $j$: $$w_{j} = \frac{C_{j}^{\text{massica}}}{\rho}$$Dove $\rho$ è la **densità della soluzione**. 
Queste trasformazioni tra forme **massiche** e **molari** sono fondamentali per passare da un tipo di bilancio all’altro. Durante il corso, si ragionerà spesso in termini **molari**, ma è importante ricordare che i bilanci di materia si formulano, in prima istanza, sulla **massa**, e successivamente si traducono nel dominio molare tramite le relazioni viste.
Ecco perché, nella scrittura delle equazioni, vedremo sia:
- bilanci in forma **massica**, utili per la progettazione e per il controllo di processo,
- bilanci in forma **molare**, più comodi per il trattamento della **cinetica chimica**.
###### Significato fisico del prodotto portata volumetrica $x$ concentrazione molare
Cominciamo con una domanda fondamentale: **cosa rappresenta il prodotto tra la portata volumetrica di una corrente e la concentrazione molare di una specie chimica?** 
La **portata volumetrica** $\dot{V}$ ha dimensioni: $$[\dot{V}] = \frac{\text{volume}}{\text{tempo}} = \frac{m^3}{s}$$La **concentrazione molare** $C_{j}$ ha dimensioni: $$[C_{j}] = \frac{mol_{j}}{\text{volume}} = \frac{mol}{m^3}$$Moltiplicando i due termini: $$\dot{V} \cdot C_{j} = \frac{m^3}{s} \cdot \frac{mol}{m^3} = \frac{mol}{s}$$
##### Coerenza dimensionale nei bilanci
È importante ricordare che, in ogni equazione di bilancio, **tutti i termini devono avere la stessa dimensione fisica**. Ad esempio, in un bilancio molare:
- Ingresso e uscita: [mol/s]
- Accumulo: [mol/s]
- Generazione o consumo: [mol/s]
Questa coerenza permette di costruire equazioni corrette e di interpretare i risultati fisicamente.
## Bilancio di materia su sistemi macroscopici
Nel contesto dei **fenomeni di trasporto**, iniziamo a costruire i bilanci riferendoci a **sistemi macroscopici**, cioè a volumi finiti. In questi sistemi il comportamento della specie trasportata può essere influenzato sia dal **trasporto fisico** (convezione e diffusione), sia da **trasformazioni chimiche o biochimiche**.
Per rappresentare correttamente tali processi, si utilizzano i **modelli di reattori ideali**, che sono:
1. Reattore **discontinuo (batch)**
2. Reattore **a completa miscelazione (CSTR)**
3. Reattore **a flusso pistone (PFR)**
Ognuno di questi modelli rappresenta un caso limite ideale in cui le equazioni di bilancio assumono forme particolarmente semplici.
### Modello di reattore discontinuo
Nel **reattore discontinuo**:
- Il sistema è **chiuso**: non ci sono flussi in ingresso o uscita durante la reazione.
- La reazione avviene in **fase liquida**.
- La materia è **uniformemente distribuita**, quindi la concentrazione di ogni specie è **costante in tutto il volume** in ogni istante.
Un tipico esempio è un recipiente con **agitatore meccanico** (come un’**elica** o un **ancoretta magnetica**), utilizzato per garantire una miscelazione efficace.
#### Caratteristiche operative del reattore discontinuo
Nel reattore batch, si procede così:
1. Si **caricano i reagenti** nel recipiente.
2. Si **chiude il sistema**.
3. Si avvia eventualmente il controllo di temperatura o pressione.
4. La reazione **procede nel tempo**, senza scambio di materia con l’esterno.
Essendo un sistema chiuso e ben miscelato, **le concentrazioni cambiano nel tempo, ma non nello spazio**.
#### Scrittura del bilancio di materia
Nel caso più generale, il bilancio molare per una specie $j$ in forma integrale è: $$\frac{d}{dt} \int_{V}C_{j}(\mathbf x, t) \, dV = \text{Ingressi - Uscite +} \int_{V}R_{j}(\mathbf{x}, t) \, dV$$Nel reattore batch:
- Non ci sono **ingressi** 
- Non ci sono **uscite** 
- Il termine di **generazione o consumo** è dovuto alla reazione.
Se la concentrazione $C_{j}$ è **uniforme nel volume**, allora si può **portare fuori dall'integrale**, ottenendo: $$\begin{gather} \frac{dC_{j}(t)}{dt} \cdot \int_{V} dV = R_{j}(t) \cdot V \\ \Rightarrow \frac{dC_{j}(t)}{dt} = \frac{R_{j}(t) \cdot V}{V} = R_{j}(t)\end{gather}$$Dunque, l’equazione si riduce a una **semplice equazione differenziale ordinaria nel tempo**: $$\frac{dC_{j}}{dt} = R_{j}(C)$$
##### Esempio di termine di generazione
Se la velocità di reazione per la specie $j$ è data dalla legge di primo ordine: $$R_{j} = -k \cdot C_{j}$$Allora l'equazione diventa: $$\frac{dC_{j}}{dt} = -k \cdot C_{j}$$Che ha soluzione: $$C_{j}(t) = C_{j}(0) \cdot e^{-kt}$$
#### Interpretazione del bilancio: portata, concentrazione e quantità molare
Consideriamo il prodotto tra la **portata volumetrica** e la **concentrazione molare** di una specie chimica:
- La **portata volumetrica** $\dot{V}$ rappresenta il volume di soluzione che attraversa una sezione in un dato intervallo di tempo $\left[ \frac{m^3}{s} \right]$
- La **concentrazione molare** $C$ è il numero di moli della specie per unità di volume $[\frac{mol}{m^3}]$
Moltiplicando i due termini otteniamo $\frac{mol}{s}$
Questa espressione rappresenta il **flusso molare** della specie, ovvero la **quantità di moli che attraversa una sezione del sistema per unità di tempo**.
#### Accumulazione e relazione in un sistema perfettamente miscelato
Quando descriviamo un sistema perfettamente miscelato, possiamo assumere che la **concentrazione** $C$ sia **uniforme in tutto il volume**. Se applichiamo questa ipotesi al termine di accumulo del bilancio, otteniamo: $$\frac{d}{dt}\int_{V} C dV = \frac{dC}{dt} \cdot \int_{V} dV = \frac{dC}{dt} \cdot V$$Dove:
- $C \cdot V$ rappresenta la **quantità totale di moli** nel volume
- La derivata nel tempo di $C \cdot V$ è la **velocità con cui varia il numero di moli nel sistema**.
Se $C$ è costante nello spazio, anche il termine di **velocità di reazione $R$** può essere portato fuori dall’integrale: $$\int_{V} R \, dV = R \cdot V$$Pertanto, nel caso di sistema chiuso e perfettamente miscelato, l’equazione di bilancio della specie assume la forma: $$\frac{dN_{j}}{dt} = R_{j \cdot V}$$Dove:
- $N_{j} = C_{j} \cdot V$ è il numero di moli della specie $j$
- $R_{j}$ è la velocità di reazione molare per unità di volume
#### Applicazione pratica: assorbimento ed eliminazione di alcool
Per comprendere l’importanza di questi concetti, applichiamoli a un caso concreto: **l’ingestione di alcol** e la sua distribuzione nel corpo. 
##### Fase 1: assorbimento e miscelamento
Una volta ingerita una bevanda alcolica:
- L’alcol entra nel sangue attraverso l’apparato digerente.
- Il sangue, che ha una **portata media di circa 5 L/min**, circola rapidamente in tutto il corpo.
Questo significa che il **volume totale di sangue (~5 L)** viene **rimescolato ogni minuto**. Il rapporto tra il **volume del sistema** e la **portata volumetrica** è il **tempo di permanenza**: $$\tau = \frac{V}{\dot{V}} = \frac{5L}{\frac{5L}{\text{min}}} = 1min$$In genere, si considera che un sistema si **misceli completamente** in un tempo pari a **circa 5–10 volte il tempo di permanenza**, quindi **entro 5–10 minuti** dall’ingestione, la **concentrazione di alcol è uniforme** nel sangue.
##### Fase 2: metabolismo ed eliminazione
La rimozione dell’alcol avviene **nel fegato**, secondo reazioni biochimiche che lo trasformano in altre sostanze. Questo processo è **più lento** rispetto alla miscelazione.
Supponiamo che il fegato elimini l’alcol con una **cinetica di primo ordine**: $$\frac{dC}{dt} = -k \cdot C$$La soluzione è: $$C(t) = C_{0} \cdot e^{-kt}$$Dove $C_{0}$ è la concentrazione iniziale. Il **tempo caratteristico di eliminazione** è più lungo della fase di miscelamento: servono **decine di minuti o ore** per ridurre significativamente la concentrazione di alcol nel sangue.
##### Modellazione del sistema biologico come sistema chiuso
Il sangue, in assenza di trasfusioni o perdite, può essere **modellato come un sistema chiuso e completamente miscelato**, dove:
- **Ingresso = 0**
- **Uscita = 0**
- La variazione della concentrazione è dovuta **solo alla reazione biochimica** di eliminazione.
L’equazione di bilancio diventa: $$\frac{d(C \cdot V)}{dt} = -k \cdot C \cdot V \Rightarrow \frac{dC}{dt} = -k \cdot C$$
#### Dose e concentrazione iniziale
Se vogliamo determinare la **concentrazione iniziale $C_{0}$​**, dobbiamo conoscere:
- La **dose ingerita** (quantità di alcol in grammi o moli),
- Il **volume di distribuzione**, che per semplicità si può assumere pari al volume di sangue. 
$$C_{0} = \frac{\text{Dose}}{V_{\text{sangue}}}$$E da qui si può seguire l’evoluzione temporale della concentrazione per prevedere:
- Quando si raggiungerà un certo valore soglia (es. limite legale alla guida),
- Quanto tempo occorrerà per smaltire completamente l’alcol.
Attraverso l’uso dei **bilanci di materia**, possiamo modellare non solo sistemi chimici, ma anche **fenomeni biologici** rilevanti come l’assorbimento e la metabolizzazione di sostanze nel corpo umano.
Il concetto di **reattore perfettamente miscelato** trova applicazione anche nella fisiologia: il sangue, con la sua portata e circolazione costante, è assimilabile a un sistema dinamico ma chiuso, con meccanismi di trasformazione biochimica al suo interno.
#### Determinazione della concentrazione iniziale
Se conosco il numero di **moli di alcol ingerite**, posso determinare la **concentrazione iniziale** dell’alcol nel sangue semplicemente dividendo questo valore per il volume totale di sangue: $$C_{0} = \frac{n_{\text{alcol}}}{V_{\text{sangue}}}$$Dove:
- $C_{0}$ è la concentrazione iniziale di alcol (mol/m$^3$)
- $n_{\text{alcol}}$ è il numero di moli ingerite
- $V_{\text{sangue}}$ è il volume totale del sangue ($m^3$)
Da questo istante in poi, la concentrazione di alcol nel sangue **inizia a diminuire** nel tempo, secondo una velocità che dipende dal modo in cui l’alcol viene **consumato o metabolizzato**.
#### Analogia con i farmaci e valore applicativo del modello
Questo comportamento **non è esclusivo dell’alcol**: lo stesso principio si applica a qualsiasi sostanza introdotta nel corpo, come un **farmaco**. Il modello che stiamo descrivendo ha **valore generale** e sarà fondamentale per applicazioni future, sia in ambito medico che ingegneristico, poiché permette di **prevedere l’evoluzione temporale della concentrazione** di una sostanza all'interno di un sistema chiuso. 
#### Forma differenziale dell'equazione di bilancio
Abbiamo visto come, in un sistema perfettamente miscelato e chiuso, il bilancio di materia si riduce a una **forma differenziale** rispetto al tempo: $$\frac{dN_{i}}{dt} = -R_{i} \cdot V$$Dove:
- $N_{i}$ è il numero di moli della specie $i$
- $R_{i}$ è la velocità di reazione per unità di volume ($\frac{mol}{m^3 \cdot s}$)
- $V$ è il volume del sistema, che si **assume costante**.
#### Separazione delle variabili e integrazione
Poiché $R_{i}$dipende dalla concentrazione, e quindi indirettamente dal numero di $N_{i}$, e **non dipende esplicitamente dal tempo**, possiamo **separare le variabili**. L’espressione diventa: $$dt = \frac{dN_{i}}{-R_{i}}$$Se il volume è costante, possiamo scrivere: $$dt = \frac{dC_{i}}{-r_{i}}$$Dove:
- $r_{i} = \frac{R_{i}}{V}$  è la velocità di reazione molare per unità di volume
- $C_{i} = \frac{N_{i}}{V}$ è la concentrazione molare
Integrando entrambi i membri da $C_{0}$ a $C_{t}$, otteniamo il **tempo necessario** affinché la concentrazione passi da un valore iniziale a uno finale: $$\int_{C_{0}}^{C_{t}} \frac{dC_{i}}{-r_{i}(C_{i})} = \int_{0}^t dt \Rightarrow t = \int_{C_{0}}^{C_{t}} \frac{dC_{i}}{-r_{i}(C_{i})}$$Questa relazione consente di **calcolare il tempo necessario** affinché la concentrazione raggiunga un certo valore desiderato.
##### Applicazione pratica: guida dopo aver ingerito alcol
Questa formulazione può essere applicata per rispondere a una domanda pratica:

> Se una persona ha bevuto una certa quantità di alcol, quanto tempo deve attendere prima che la concentrazione nel sangue scenda sotto il limite legale per poter guidare?

Dalla **concentrazione iniziale** $C_0$​, conosciuta grazie alla dose ingerita, e conoscendo la **cinetica di eliminazione** dell’alcol $r(C)$, si può calcolare il tempo t necessario affinché $C_t$​ raggiunga il valore soglia stabilito dalla normativa.
#### Applicazione alla guida e normativa: stima del tempo di sicurezza
Questo modello può essere utilizzato, ad esempio, per **stimare il tempo necessario prima di potersi mettere alla guida** dopo aver assunto alcol.
##### Dati noti: 
- Quantità di alcol ingerito (in moli o grammi convertiti in moli),
- Volume di sangue,
- Concentrazione legale massima consentita (es. 0.5 g/L in Italia),
- Legge cinetica dell’eliminazione (tipicamente di primo ordine).
##### Obiettivo:
Determinare $t$ tale che: $$C(t) \leq C_{\text{limite}}$$A quel punto, possiamo dire al nostro “amico” con una certa precisione:
> "Devi attendere almeno **X minuti** prima di guidare, altrimenti sei ancora oltre il limite legale di concentrazione di alcol nel sangue."

#### Quantità esprimibile in moli o concentrazioni: equivalenza operativa
Il modello può essere scritto sia in termini di:
- **Concentrazione molare** $C_{i}$​,
- **Numero di moli totali** $N_{i}$​,
a seconda delle esigenze dell’applicazione. Basta ricordare che, con volume costante: $$N_{i} = C_{i} \cdot V$$Pertanto, la scelta dell’una o dell’altra dipende solo dalla comodità di calcolo o dai dati a disposizione.
#### Equazione di bilancio per un reattore discontinuo ideale
Nel caso di un **reattore discontinuo ideale**, abbiamo visto che l’equazione di bilancio di materia può essere formulata in modo semplificato grazie a due ipotesi fondamentali:
1. Il fluido è **incomprimibile**, quindi il **volume del reattore rimane costante**;
2. La **miscela è perfettamente miscelata**, per cui la **concentrazione è uniforme in tutto il volume**.
Queste condizioni sono spesso valide in ambito biologico, ad esempio nei bioreattori, dove la velocità di reazione rappresenta una **velocità di scomparsa** di una specie, come nei processi metabolici.
#### Cinetica di ordine zero: definizione e contesto 
Nel caso di un **reattore discontinuo ideale**, abbiamo visto che l’equazione di bilancio di materia può essere formulata in modo semplificato grazie a due ipotesi fondamentali:
1. Il fluido è **incomprimibile**, quindi il **volume del reattore rimane costante**;
2. La **miscela è perfettamente miscelata**, per cui la **concentrazione è uniforme in tutto il volume**.
Queste condizioni sono spesso valide in ambito biologico, ad esempio nei bioreattori, dove la velocità di reazione rappresenta una **velocità di scomparsa** di una specie, come nei processi metabolici.
#### Cinetica di ordine zero: definizione e contesto biologico
Consideriamo il caso in cui la reazione segue una **cinetica di ordine zero**, ovvero: $$r = k$$Dove:
- $r$  è la velocità di reazione ($\left[ \frac{mol}{L \cdot s} \right]$)
- $k$ è la costante cinetica, **indipendente dalla concentrazione** del reagente.
In questo caso, la **velocità di scomparsa** della specie è costante. È importante ricordare che questa cinetica rappresenta un **caso particolare**, valido solo quando la concentrazione del reagente è **molto maggiore** rispetto alla **costante di Michaelis** $K_M$​, nelle reazioni che seguono la cinetica di **Michaelis-Menten**.
#### Applicazione al bilancio di materia
Scriviamo ora l’equazione di bilancio per una **specie A** che scompare per reazione, nel reattore chiuso e perfettamente miscelato: $$\frac{dC_{A}}{dt} = -r_{A}$$Se la velocità è costante e pari a $k$, allora: $$\frac{dC_{A}}{dt} = -k$$Questa è un’equazione differenziale **a variabili separabili**. Possiamo integrarla nel tempo: $$\begin{gather}
\int_{C_{A, 0}}^{C_{A}(t)} dC_{A} = -k \int_{0}^t dt \\ C_{A}(t) = C_{A, 0} - k\cdot t
\end{gather}$$Dove:
- $C_{A, 0}$ è la concentrazione iniziale della specie A
- $C_{A}(t)$ è la concentrazione nel tempo $t$
- $k$  è la costante cinetica [mol/(L·s)].
Questa relazione descrive una **diminuzione lineare** della concentrazione nel tempo.
#### Legame con la legge di Arrhenius
La **costante cinetica** $k$ può essere **dipendente dalla temperatura** secondo la **legge di Arrhenius**: $$k(T) = A \cdot e^{-\frac{E_{a}}{RT}}$$Dove:
- $A$ è il **fattore di frequenza** (pre-esponenziale),
- $E_{a}$ è **energia di attivazione** [J/mol],
- $R$ è la costante universale dei gas [8.314 J/(mol·K)],
- $T$ è la **temperatura assoluta** ([K])
Questa relazione è fondamentale per capire come varia la velocità di reazione al variare della temperatura.
##### Michealis-Menten e limiti della cinetica di ordine zero
Molte reazioni biologiche, specialmente quelle **enzimatiche o metaboliche**, seguono una cinetica **non lineare** che può essere descritta con il modello di **Michaelis-Menten**: $$r = V_{\text{max}} \cdot \frac{[S]}{K_{M} + [S]}$$In questo modello: 
- Per $[S] \gg K_{M}$, si ha **cinetica di ordine zero**: $r \approx V_{\text{max}}$
- Per $[S] \ll K_{M}$, si ha **cinetica di primo ordine**. $r \approx \frac{V_{\text{max}}}{K_{M}}\cdot[S]$
Quindi:
- **Ordine zero**: saturazione enzimatica (alta concentrazione di substrato)
- **Primo ordine**: cinetica limitata dal substrato (bassa concentrazione)
#### Esercizio sulla cinetica di primo ordine
Per completezza, consideriamo anche il caso in cui la reazione segue una **cinetica di primo ordine**, cioè: $$\frac{dC_{A}}{dt} = -k\cdot C_{A}$$Separando le variabili e integrando: $$\int_{C_{A, 0}}^{C_{A}(t)} \frac{1}{C_{A}}dC_{A} = -k \int_{0}^t dt \Rightarrow \ln\left( \frac{C_{A}(t)}{C_{A, 0}} \right) = -k \cdot t \Rightarrow C_{A}(t) = C_{A, 0} \cdot e^{-kt}$$Questo rappresenta un **decadimento esponenziale**, tipico di molte reazioni biologiche a bassa concentrazione.
- Il **modello a ordine zero** è adatto quando il reagente è in eccesso, come spesso avviene in ambiente cellulare in presenza di enzimi saturi.
- Il **modello a primo ordine** è adatto quando il reagente è in quantità limitata.
- Entrambi i modelli sono **semplificazioni** del modello più generale di **Michaelis-Menten**, che descrive con maggiore accuratezza l’intera gamma di comportamenti cinetici.
Queste formulazioni sono alla base della **modellazione dinamica** di sistemi biologici e chimici, e si integrano naturalmente nell’ambito dei **fenomeni di trasporto**, quando è necessario descrivere l’evoluzione spazio-temporale delle concentrazioni.
##### Integrazione dell'equazione di bilancio per una reazione di primo ordine
Consideriamo il caso di una reazione in cui la **cinetica è di primo ordine**, ovvero la velocità di reazione è proporzionale alla concentrazione della specie reagente $C_{A}$: $$\frac{dC_{A}}{dt} = -kC_{A}$$Questa è una **relazione differenziale a variabili separabili**, che può essere risolta integrando entrambi i membri. Ma prima di farlo, occorre specificare una **condizione iniziale**.
###### Condizione iniziale
Al tempo $t = 0$, la concentrazione della specie è pari a $C_{A}(0) = C_{A, 0}$
##### Integrazione dell'equazione
Separiamo le variabili: $$\frac{dC_{A}}{C_{A}} = -k \, dt$$Ora integriamo entrambi i membri: $$\int_{C_{A, 0}}^{C_{A}(t)} \frac{1}{C_{A}} \, dC_{A} = -k \int_{0}^t \, dt$$$$\ln \left(\frac{C_{A}(t)}{C_{A, 0}}\right) = -kt$$Esprimendo $C_{A}(t)$ esplicitamente: $$C_{A}(t) = C_{A, 0}\cdot e^{-kt}$$Questa è la **soluzione analitica** della cinetica del primo ordine in un sistema perfettamente miscelato a volume costante.
##### Interpretazione grafica della soluzione
Dal punto di vista grafico, la curva $C_{A}(t)$ è un’esponenziale decrescente. Quanto più grande è la costante cinetica $k$, tanto **più rapidamente** decresce la concentrazione nel tempo.
Per linearizzare la relazione, possiamo prendere il **logaritmo naturale** di entrambi i lati: $$\ln(C_{A}(t)) = \ln(C_{A, 0})-kt$$Oppure, in forma di rapporto: $$\ln\left( \frac{C_{A}(t)}{C_{A, 0}} \right) = -kt$$
##### Validazione sperimentale: linearizzazione dei dati
Questa espressione suggerisce che, se si dispone di **dati sperimentali** e si sospetta che il processo segua una **cinetica di primo ordine**, è sufficiente: 
1. Calcolare il rapporto $\frac{C_{A}(t)}{C_{A, 0}}$ per ogni tempo $t$
2. Calcolare il **logaritmo naturale** di ciascun valore,
3. Tracciare il grafico di $\ln\left( \frac{C_{A}}{C_{A, 0}} \right)$ in funzione del tempo $t$
###### Se la cinetica è di primo ordine
I punti sperimentali si **disporranno su una retta**.
La retta sarà caratterizzata da:
- **Pendenza**: $-k$, negativa e proporzionale alla velocità di decadimento
- **Intercetta**: $\ln(C_{A, 0})$
##### Studio del grafico e significato della costante cinetica
La **pendenza della retta** nel diagramma $\ln\left( \frac{C_{A}}{C_{A, 0}} \right)$ contro $t$ è numericamente uguale a $-k$. Quindi:
- Un valore alto di $k$ implica una **pendenza più ripida** → **decadimento più veloce**
- Un valore basso di $k$ implica una **pendenza meno inclinata** → **reazione più lenta**.
##### Curva esponenziale vs. rappresentazione logaritmica
Nel piano $C_{A}(t)$ vs. $t$, la curva è **decrescente esponenziale**
Nel piano $\ln\left( \frac{C_{A}}{C_{A, 0}} \right)$ vs $t$, la curva diventa **una retta**. Questa trasformazione è utile in analisi sperimentali per:
- **Determinare la natura della cinetica** (verifica del modello di primo ordine),
- **Estrarre la costante cinetica $k$** dai dati sperimentali.
### Tempo di emivita e vita media: definizioni e significato fisico
Un parametro importante spesso utilizzato nell’analisi delle **curve di decadimento** (sia per specie chimiche che per sostanze radioattive) è il **tempo di emivita** o **tempo di vita media**.
Il **tempo di emivita** (indicato con $t_{1/2}$​) rappresenta l’intervallo temporale necessario affinché la concentrazione iniziale di una sostanza si **riduca alla metà**: $$C(t_{1/2}) = \frac{C_{0}}{2}$$Questo concetto è molto comune, ad esempio:
- Nella farmacocinetica: per valutare quanto tempo un farmaco resta attivo nel corpo;
- Nella medicina nucleare: per determinare **quando un isotopo radioattivo perde efficacia diagnostica o terapeutica**.
Nella maggior parte dei casi si assume che il decadimento (chimico o radioattivo) segua una **cinetica del primo ordine**, quindi la concentrazione segue un'esponenziale decrescente: $$C(t) = C_{0} \cdot e^{-kt}$$Applicando la definizione di emivita: $$\frac{C_{0}}{2} = C_{0} \cdot e^{-kt} \Rightarrow \ln(2) = kt_{1/2} \Rightarrow t_{1/2} = \frac{\ln(2)}{k}$$
#### Cinetiche complesse: reazioni in serie
In molti sistemi reali, specialmente in **biochimica e fisiologia**, una specie può essere coinvolta in **più reazioni**. In questi casi, la velocità netta di produzione o scomparsa della specie dipende dalla **somma degli effetti** delle diverse reazioni in cui essa partecipa.
##### Esempio: due reazioni in serie
Consideriamo il seguente schema reattivo: $$A \xrightarrow{k_1} B \xrightarrow{k_2} C$$Dove:
- $A$ è il reagente iniziale,
- $B$ è un **intermedio reattivo**,
- $C$ è il prodotto finale.
Tutte le reazioni sono di **primo ordine** rispetto al reagente da cui partono.
##### Bilancio di materia per ciascuna specie
**Specie A**:
La specie A si **trasforma in B** con velocità: $$\frac{dC_{A}}{dt} = -k_{1}C_{A}$$
**Specie B**: 
La concentrazione di B **aumenta** per effetto della reazione $A \rightarrow B$ e **diminuisce** per la reazione $B \rightarrow C$. Quindi: $$\frac{dC_{B}}{dt} = k_{1}C_{A} - k_{2}C_{B}$$**Specie C**:
La specie C si **forma a partire da B** con velocità: $$\frac{dC_{C}}{dt} = k_{2}C_{B}$$
###### Nota sulla stechiometria e segni
Nel formulare correttamente un sistema di equazioni di bilancio, ogni termine di velocità dovrebbe essere **moltiplicato per il coefficiente stechiometrico** associato alla specie nella reazione: $$\text{Velocità di reazione} \times \nu_{j}$$Dove $\nu_{j}$ è il **coefficiente stechiometrico**
- Positivo per un **prodotto**,
- Negativo per un **reagente**.
Nel caso semplificato in cui i rapporti molari siano 1:1 e tutte le reazioni avvengano con stechiometria unitaria, possiamo evitare di esplicitare i coefficienti nei calcoli, ma il principio generale va tenuto presente.
##### Rappresentazione grafica e interpretazione dei parametri
Quando si studiano le **curve di concentrazione** nel tempo per specie A, B e C:
- La **curva di A** è esponenzialmente decrescente;
- La **curva di B** presenta un massimo (viene prima prodotta da A e poi consumata da C);
- La **curva di C** è monotona crescente, fino a raggiungere un valore asintotico.
###### Dipendenza dal valore delle costanti
- Maggiore è $k_{1}$​, più rapidamente A si trasforma in B;
- Maggiore è $k_{2}$, più rapidamente B viene convertita in C.
##### Numero di equazioni richieste
Per descrivere completamente un sistema con **n specie**, è necessario scrivere **n equazioni di bilancio di materia**, una per ciascuna specie coinvolta nella reazione, se la loro concentrazione è **variabile nel tempo**.
In molti casi, alcune specie (come catalizzatori o solventi) si assumono **a concentrazione costante**, e non vengono inclusi nel bilancio.
Nel nostro esempio servono **3 equazioni**:
- una per $C_{A}(t)$
- una per $C_{B}(t)$
- una per $C_{C}(t)$
##### Bilancio di materia e costante del numero totale di moli
Quando una reazione avviene in acqua, come spesso accade in sistemi biologici o biochimici, la **quantità di acqua** è molto più elevata rispetto alle altre specie presenti. Per questo motivo, il **numero totale di moli** nel sistema può essere considerato **costante** nel tempo.
Prendiamo in esame una sequenza di reazioni in serie: $$A \xrightarrow{k_1} B \xrightarrow{k_2} C$$In questo sistema, la somma delle concentrazioni delle tre specie coinvolte resta **costante nel tempo**: $$C_{A}(t) + C_{B}(t) + C_{C}(t) = C_{A, 0}$$Dove $C_{A, 0}$ è la concentrazione iniziale della specie $A$, mentre $C_{B}(0) = 0$ e $C_{C}(0) = 0$ poiché B e C sono prodotti solo successivamente alla trasformazione di A.
###### Equazioni di bilancio di materia
Scriviamo ora le **equazioni differenziali** che descrivono l’andamento temporale delle tre specie.
**Specie A**: $$\frac{dC_{A}}{dt} = -k_{1}C_{A}$$**Specie B**: $$\frac{dC_{B}}{dt} = k_{1}C_{A} - k_{2}C_{B}$$**Specie C**$$\frac{dC_{C}}{dt} = k_{2}C_{B}$$Queste tre equazioni sono **differenziali ordinarie del primo ordine**, e richiedono, per la loro integrazione, le **condizioni iniziali**: 
- $C_{A}(0) = C_{A, 0}$
- $C_{B}(0) = 0$
- $C_{C}(0) = 0$
Poiché il sistema è chiuso e la somma delle concentrazioni si conserva, possiamo ridurre il sistema a **due equazioni** e ricavare la terza tramite la relazione algebrica: $$C_{C}(t) = C_{A, 0} - C_{A}(t) - C_{B}(t)$$
##### Soluzione e integrazione: approccio qualitativo
In alcuni casi, l’integrazione analitica di queste equazioni può risultare complessa. Tuttavia, è possibile procedere con una **valutazione qualitativa dei profili di concentrazione** nel tempo o utilizzare software di calcolo numerico (come **Polymath**, **MATLAB**, **Python**, ecc.).
###### Specie A
Poiché segue una reazione del primo ordine senza altri termini, il profilo di $C_{A}(t)$ è un esponenziale decrescente: $$C_{A}(t) = C_{A, 0}\cdot e^{-k_{1}t}$$
###### Specie B: analisi qualitativa
La variazione della concentrazione di B è data da: $$\frac{dC_{B}}{dt} = k_{1}C_{A} - k_{2}C_{B}$$All’**istante iniziale** $t = 0$
- $C_{A}(0) = C_{A, 0}$
- $C_{B}(0) = 0$
Quindi: $$\frac{dC_{B}}{dt}\Bigg|_{t = 0} = k_{1}C_{A, 0}$$Questo significa che la concentrazione di B inizia a **crescere linearmente** con pendenza iniziale pari a $k_{1}C_{A, 0}$
Nel tempo:
- $C_{A}$ diminuisce -> il termine $k_{1}C_{A}$ si riduce
- $C_{B}$ aumenta -> il termine $k_{2}C_{B}$ cresce
Quando questi due termini si **eguagliano**, si raggiunge un **massimo** nella concentrazione di B: $$\frac{dC_{B}}{dt} = 0 \Rightarrow k_{1}C_{A} = k_{2}C_{B}$$Dopo questo punto, $k_{2}C_{B} > k_{1}C_{A}$ e la concentrazione di B comincia a **decrescere**
###### Specie C: crescita continua
Poiché $C_{C}$ è il prodotto finale, la sua velocità di crescita è sempre positiva: $$\frac{dC_{C}}{dt} = k_{2}C_{B}$$Dato che $C_{B}$ è positiva per ogni $t > 0$, $C_{C}$ **aumenta continuamente** fino a raggiungere, asintoticamente, il valore $C_{A, 0}$, mentre A e B si esauriscono. 
##### Risoluzione del sistema: approcci alternativi
**Analitico**: Si può risolvere l’equazione di $C_{A}$ facilmente, una volta nota $C_{A}(t)$, si può sostituirla nell'equazione di $C_{B}$ e risolverla col metodo dell'integratore fattoriale
**Numerico**: L’approccio più pratico per questi sistemi è l’utilizzo di metodi numerici, come Runge-Kutta, disponibili in molti software.
##### Analisi qualitativa della concentrazione della specie B e C
###### Evoluzione della specie B
Quando la specie A si trasforma in B secondo una reazione del primo ordine, la concentrazione di B inizialmente cresce. Tuttavia, a un certo punto questa crescita si **arresta**, raggiungendo un **massimo**, perché: 
- La concentrazione di A continua a **decrescere** nel tempo;
- Aumenta la velocità di **consumo** di B per trasformarsi nella specie successiva (C).
Dal punto di vista dell’equazione: $$\frac{dC_{B}}{dt} = k_{1}C_{A} - k_{2}C_{B}$$Quando $C_{A} \rightarrow 0$, il termine $k_{2}C_{B}$ prende il sopravvento e quindi la derivata diventa **negativa**, causando un **declino** della concentrazione di B. 
###### Evoluzione della specie C
Per la specie C, la velocità di formazione è: $$\frac{dC_{C}}{dt} = k_{2}C_{B}$$All'**istante iniziale**, $C_{B} = 0$, quindi: $$\frac{dC_{C}}{dt} \Bigg|_{t = 0} = 0$$Questo implica che la **curva della concentrazione di C** inizia con **pendenza nulla**, ma poi cresce progressivamente man mano che B viene prodotta.
## Introduzione del flusso continuo: da batch a reattore CSTR
Consideriamo ora un’estensione importante: il **reattore perfettamente miscelato continuo**, anche noto come **CSTR** (_Continuous Stirred Tank Reactor_). In questo caso:
- Si introduce un flusso **continuo** di fluido nel reattore;
- Il volume del sistema resta **costante**, grazie a una **portata di uscita** bilanciata
- È presente un sistema di **miscelazione efficiente** che rende **uniforme** la concentrazione delle specie in ogni punto del volume.
### Implicazioni sul bilancio di materia
Quando si passa da un reattore batch a uno **continuo**, cambia la forma dell’equazione di bilancio. Oltre all’accumulo e alla produzione, bisogna considerare i termini di **ingresso e uscita** della specie chimica:
#### Forma generale del bilancio per la specie $j$
$$\frac{dN_{j}}{dt} = \dot{n}_{j, in} - \dot{n}_{j, out} + R_{j}V$$Dove:
- $N_{j}$: numero di moli della specie $j$ nel reattore
- $\dot{n}_{j, in}$: flusso molare in ingresso
- $\dot{n}_{j, out}$: flusso molare in uscita
- $R_{j}$: velocità di produzione/consumo della specie $j$ per reazione
- $V$: volume del reattore (costante)
Assumendo che la concentrazione sia **uniforme** nel reattore e pari a quella nella corrente in uscita: $$\dot{n}_{j, in} = F_{in} \cdot C_{j, in} \quad \dot{n}_{j, out} = F_{out} \cdot C_{j}$$Se $F_{in} = F_{out} = F$, allora: $$\frac{d(C_{j}V)}{dt} = F(C_{j, in} - C_{j}) + R_{j}V$$Se il volume è costante, possiamo scrivere: $$V \frac{dC_{j}}{dt} = F(C_{j, in} - C_{j}) + R_{j}V$$Dividendo entrambi i membri per $V$: $$\frac{dC_{j}}{dt} = \frac{F}{V}(C_{j, in} - C_{j}) + R_{j}$$
- $\frac{F}{V}$ è **l'inverso del tempo di residenza o tempo di permanenza** del fluido nel reattore
- $C_{j, in}$: concentrazione della specie in ingresso
- $C_{j}$: concentrazione della specie all’interno del reattore (uguale a quella in uscita, per ipotesi di perfetta miscelazione);
- $R_{j}$: velocità con cui la specie viene **consumata** o **prodotta** dalla reazione
#### Bilancio molare in un reattore continuo perfettamente miscelato (CSTR)
Nel contesto dei fenomeni di trasporto in un reattore continuo, è possibile scrivere l’equazione di bilancio non solo in termini di concentrazione, ma anche in termini **molari**, per facilitare il calcolo diretto del numero di moli presenti o trasferite.
##### Equazione generale del bilancio molare
La forma generale del bilancio di materia per una specie $j$ in un reattore a volume costante è: $$\frac{dN_{j}}{dt} = \dot{n}_{j, in} - \dot{n}_{j, out} + R_{j}V$$Dove:
- $N_{j} = C_{j}V$: molti della specie $j$ nel reattore
- $\dot{n}_{j, in} = Q C_{j, in}$: moli di specie $j$ che **entrano** per unità di tempo
- $\dot{n}_{j, out} = Q C_{j, out}$: moli di specie $j$ che **escono** per unità di tempo
- $R_{j}$: velocità di reazione per unità di volume
- $V$: volume del reattore
- $Q$ portata volumetrica
> **NB**:
- Il termine $Q \cdot C_{j, in}$ rappresenta la **portata molare in ingresso
- Il termine $Q \cdot C_{j}$ rappresenta la **portata molare in uscita**, calcolata usando la concentrazione nel reattore (assunta uniforme)
- Il termine $R_{j} V$ è il **numero di moli prodotte o consumate per reazione** nell'unità di tempo
- Il termine a sinistra, $\frac{d(C_{j}V)}{dt}$, rappresenta l'accumulo
Se il volume è costante, si può scrivere: $$V \frac{dC_{j}}{dt} = Q(C_{j, in}-C_{j}) + R_{j}V$$Dividendo entrambi i membri per $V$: $$\frac{dC_{j}}{dt} = \frac{Q}{V}(C_{j, in} - C_{j}) + R_{j}$$
###### Tempo di permanenza ($\tau$)
La quantità: $$\tau = \frac{V}{Q}$$è detta **tempo di permanenza** o **tempo di residenza** del fluido nel reattore. È un parametro fondamentale perché rappresenta il **tempo medio** che una particella di fluido trascorre all’interno del reattore.
Sostituendolo, l'equazione di bilancio di materia diventa: $$\frac{dC_{j}}{dt} = \frac{1}{\tau}(C_{j, in}- C_{j}) + R_{j}$$
##### Stato stazionario del reattore (steady state)
In **condizioni stazionarie**, l'accumulo è nullo: $$\frac{dC_{j}}{dt} = 0$$Quindi, l'equazione si riduce a: $$0 = \frac{1}{\tau}(C_{j, in} - C_{j}) + R_{j}$$Da cui si ottiene: $$C_{j} = C_{j, in} + \tau R_{j}$$Questa formula permette di **calcolare la concentrazione della specie all’interno del reattore** (che è uguale a quella in uscita) a partire dalla concentrazione in ingresso e dalla velocità di reazione.
Questa formulazione è particolarmente utile per:
- Analizzare sistemi a flusso continuo, come reattori biologici (bioreattori);
- Valutare l’impatto di **diverse cinetiche di reazione** (es. ordine zero, primo ordine, Michaelis-Menten);
- Effettuare **simulazioni numeriche** e confronti con dati sperimentali.
Se la miscelazione è perfetta, si assume che **in ogni punto del reattore la concentrazione sia uniforme**, e quindi anche la corrente in uscita ha la **stessa concentrazione** del volume interno.