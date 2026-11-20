# Contesto fisiologico del trasporto
Per comprendere l’importanza dello studio dei fenomeni di trasporto, prendiamo come esempio il passaggio di materia tra capillari arteriosi e capillari venosi. Sapete bene che in condizioni fisiologiche esiste un trasporto netto di massa tra questi due distretti. Il meccanismo principale alla base di questo trasporto è la **differenza di pressione idrostatica**, che genera un flusso diretto.
Tuttavia, questo effetto può essere attenuato dalla presenza di una **differenza di pressione osmotica**. In condizioni omeostatiche, tale bilanciamento previene l’insorgere di squilibri, ma in condizioni patologiche questo equilibrio può essere compromesso, dando luogo a un’alterazione del trasporto.
## Descrizione del flusso netto di massa
Quando si genera un flusso netto di massa, possiamo descriverlo con precisione. Abbiamo già visto come, sia in geometrie cilindriche sia in quelle piane, si possa valutare la **resistenza al trasporto** attraverso:
- Fasi omogenee
- Fasi eterogenee
Nel caso delle fasi eterogenee, utilizziamo un **approccio pseudo-omogeneo**. Sebbene la fase sia eterogenea nella realtà, nelle equazioni applicheremo i principi della meccanica del continuo, trattandola come se fosse omogenea, ovvero con proprietà costanti in ogni punto.
## Parametri di trasporto e approccio pseudo-omogeneo
La **eterogeneità reale** del sistema viene presa in considerazione nel momento in cui definiamo i **parametri di trasporto**. In pratica, sebbene il trasporto avvenga fisicamente attraverso i pori della fase eterogenea, assumiamo che **tutta la superficie sia attivamente coinvolta nel trasporto**. Per rendere conto della selettività del sistema, introduciamo dei correttivi nei parametri.
Un esempio fondamentale è l’**introduzione del coefficiente di riflessione di Staverman**, che ci consente di modellare come la parete selettiva influenzi il tipo di soluti trasportati. I parametri di trasporto principali sono tre:
1. **Coefficiente di permeabilità idraulica**
2. **Coefficiente di riflessione di Staverman**
3. **Permeabilità diffusiva**
### Definizione di permeabilità diffusiva
Un parametro importante nella descrizione del trasporto diffusivo è il coefficiente di permeabilità della membrana, $P_{M}$. Per una **membrana piana**, questo è definito come: $$P_{M} = \frac{D_{\text{eff}}}{\delta}$$Dove:
- $D_{eff}$ coefficiente di diffusione effettivo nella membrana
- $\delta$: spessore della membrana
Nel caso di una **membrana cilindrica**, possiamo utilizzare l’approssimazione della parete piana quando lo spessore $\delta$ è molto più piccolo del raggio $r$. Questo ci consente una prima stima dei parametri di trasporto anche in geometrie più complesse
### Resistenze al trasporto in sistemi fisiologici
Supponiamo di voler studiare il trasporto di materia tra un’arteriola e una venula, ignorando temporaneamente la rete intermedia dei capillari. In questo caso, dobbiamo considerare due principali resistenze:
1. **Resistenza offerta dalla parete del vaso** (capillare o arteriolare)
2. **Resistenza del mezzo interstiziale** che separa i due compartimenti
Il mezzo interstiziale è fortemente eterogeneo e la sua complessità richiede un trattamento globale, mediato.
#### Approccio sperimentale e modellazione
Con le tecniche appropriate e una stima sperimentale dei parametri, è possibile **stimare il trasporto di massa** anche in assenza di informazioni complete sul sistema. Per fare ciò, è necessario:
1. **Definire un sistema di riferimento inerziale**
2. **Individuare un volume di controllo differenziale**, orientato lungo la direzione in cui si prevede una variazione del trasporto
3. **Scrivere l’equazione di bilancio di materia**, che include quattro termini: $$\text{Ingresso - Uscita + Generazione = Accumulo}$$Oppure, in forma differenziale: $$\frac{\partial C}{\partial t} + \nabla \cdot \mathbf{J} = R$$Dove:
	1. $C$: concentrazione della specie
	2. $\mathbf{J}$: flusso di materia (diffusivo o convettivo)
	3. $R$: termine di generazione (o consumo)
#### Importanza del termine di generazione nei fenomeni di trasporto
Fino ad ora abbiamo trascurato il **termine di generazione** nelle nostre analisi, assumendo che non ci fossero reazioni in gioco. Tuttavia, in molti contesti biologici reali questo non è realistico. Prendiamo ad esempio il trasporto dell’**ossigeno**: è uno dei casi più frequenti da considerare, in quanto l’ossigeno è essenziale per la produzione di energia attraverso il **ciclo di Krebs**.
Senza energia, le cellule non sono in grado di sopravvivere. L’ossigeno non è solo coinvolto in reazioni metaboliche, ma è anche fondamentale per la **sintesi proteica**, poiché partecipa a trasformazioni chimiche che generano molecole come **AMP**, **ADP** e **ATP**, con contenuti energetici crescenti.
#### Bilancio macroscopico: trasporto e consumo
I fenomeni di trasporto non si limitano quindi al semplice spostamento della sostanza, ma influenzano direttamente il bilancio energetico cellulare. Se ipotizziamo che una grande quantità di ossigeno venga trasferita dal sistema arterioso a quello venoso, ciò che conta non è la quantità assoluta, ma la **velocità di trasporto**, ovvero la **quantità per unità di tempo**.
Supponiamo ora che la velocità di trasporto dell’ossigeno in uscita dall’arteria sia elevata. Questo implica necessariamente che la stessa quantità arrivi alla vena? Non è detto. In un **bilancio macroscopico di materia**, la quantità che entra in un volume di controllo compreso tra arteria e vena nell’unità di tempo è nota, ma ciò che ne esce dipende da due fattori:
- La **velocità di consumo** da parte dei tessuti.
- L’eventuale **accumulo** all’interno del volume stesso.
Il consumo dipende fortemente dal **metabolismo cellulare**, mentre l'accumulo può variare in funzione delle condizioni fisiologiche locali.
#### La natura dei termini nel bilancio di materia
Nel bilancio differenziale, è fondamentale distinguere tra termini di superficie e termini di volume:
- Il **flusso entrante** e il **flusso uscente** sono termini **di superficie**, poiché attraversano le superfici del volume di controllo.
- I termini di **accumulo** e di **generazione**, invece, sono **di volume**, poiché dipendono da ciò che avviene **all'interno** del volume di controllo.
Abbiamo scelto di esprimere la velocità di reazione come **velocità per unità di volume**, in modo da adattarla al formalismo della meccanica del continuo. Il volume di controllo, seppur piccolo, deve comunque essere sufficientemente grande da poter assumere una **concentrazione uniforme** al suo interno, evitando la necessità di un'analisi molecolare dettagliata.
#### Descrizione cinetica: modello di Michaelis-Menten
La **velocità di generazione** è spesso modellata con la **cinetica di Michaelis-Menten**, che prevede: $$v = \frac{V_{\text{max}} \cdot [S]}{K_{m} + [S]}$$Dove:
- $v$: velocità di reazione
- $V_{\text{max}}$: è la **velocità di reazione a saturazione**
- $[S]$: **concentrazione del substrat** (es. ossigeno)
- $K_{m}$: **costante di Michaelis**, che rappresenta la concentrazione del substrato per cui si raggiunge **metà della velocità massima**.
##### Interpretazione di $K_{m}$
- Se $K_{m}$​ è **piccolo**, significa che è sufficiente una **bassa concentrazione** di substrato per raggiungere la velocità massima. Questo implica una **elevata affinità** tra il substrato e il sistema che lo consuma (es. enzimi, cellule, ecc.).
- Se $K_{m}$​ è **grande**, è necessaria una **concentrazione maggiore** per raggiungere la metà di $V_{\text{max}}$​, quindi l'affinità è **bassa**.
In altre parole, $K_{m}$​ misura **l'affinità** del substrato per il sistema che lo consuma.
##### Integrazione della cinetica nel bilancio di materia
Per considerare il consumo (o eventualmente la produzione) della specie chimica nel nostro modello di trasporto, è necessario includere:
- La **densità di cellule** (o di altri sistemi reattivi) presenti nel volume di controllo.
- La **capacità specifica di consumo** di queste cellule.
Questo tipo di approccio è del tutto analogo a ciò che abbiamo fatto quando, nel contesto della **meccanica dei continui**, abbiamo legato la **velocità di deformazione** a una **forza interna** tramite una relazione costitutiva. Anche qui, stiamo definendo un **comportamento specifico** del sistema (es. cellule che consumano ossigeno) attraverso un’equazione cinetica.
#### Cinetica di reazione: legge del primo ordine
Nel caso più semplice di reazione chimica irreversibile, la velocità di reazione può essere espressa attraverso la legge del primo ordine: $$-r_{A} = k \cdot C_{A}$$Dove:
- $r_{A}$: velocità di scomparsa del reagente $A$
- $k$: costante cinetica
- $C_{A}$: concentrazione del reagente $A$
In generale, per una reazione di ordine $n$, la legge cinetica diventa: $$-r_{A} = k \cdot C_{A}^n$$Questa relazione descrive come la velocità della reazione dipenda dalla concentrazione dei reagenti. Stiamo considerando una reazione irreversibile, che procede dalla trasformazione del reagente $A$ al prodotto $P$, senza possibilità che $P$ riconverta in $A$
##### Fattori che influenzano la velocità di reazione
Le velocità delle reazioni chimiche, in particolare quelle biochimiche, dipendono da molte variabili ambientali e non sono costanti. Oltre alla concentrazione dei reagenti, i fattori che influenzano la velocità di una reazione enzimatica includono:
- Temperatura
- pH
- Forza ionica del mezzo
- Concentrazione dell’enzima catalizzante
- Presenza di effettori allosterici (attivatori o inibitori)
Questi fattori influenzano la struttura e l'attività degli enzimi, in particolare se si tratta di enzimi allosterici che cambiano conformazione in risposta alla presenza di effettori.
##### Costante cinetica non è una vera costante
La cosiddetta "costante cinetica" $k$, in realtà, dipende da numerosi fattori e non è costante. In passato, veniva spesso espressa come un valore fisso, ma oggi si riconosce che essa incorpora la dipendenza da vari parametri, tra cui:
- Temperatura
- pH
- Forza ionica
- Concentrazione di enzima
Quindi, una descrizione più accurata della velocità di reazione prevede di scomporre kkk in termini che riflettano questa complessità.
##### Dipendenza della cosatnte cinetica dalla temperatura: equazione di Arrhenius
La dipendenza della costante cinetica dalla temperatura è espressa dall’equazione di Arrhenius: $$k = k_{0} \cdot e^{\frac{-E_{a}}{RT}}$$Dove:
- $k_{0}$: fattore di frequenza
- $E_{a}$: energia di attivazione della reazione
- $R$: costante universale dei gas
- $T$: temperatura assoluta
Questa relazione mostra come anche una piccola variazione di temperatura possa influenzare drasticamente la velocità della reazione, a causa dell'andamento esponenziale.
##### Approccio semplificato: dipendenza ridotta della costante cinetica
In ambito biologico, si può spesso trascurare la dipendenza della velocità dalla temperatura, poiché la maggior parte delle reazioni avviene in un intervallo ristretto di temperatura fisiologica (circa 37–38 °C). In tal caso, si riformula la costante cinetica come: $$k  = k'([H^+], I, [E])$$Dove $k'$ include la dipendenza da:
- Concentrazione protonica
- Forza ionica ($I$)
- Concentrazione dell'enzima $[E]$.
Questo approccio consente di focalizzarsi sugli effetti chimici e biologici senza dover considerare la temperatura in modo esplicito.
##### Caso clinico: impatto della temperatura sul metabolismo
Un esempio clinico illustra chiaramente l’importanza della temperatura sulla velocità di reazione. Un giovane rimasto sommerso nei Navigli di Milano per circa 20 minuti fu rianimato con successo, senza riportare danni cerebrali, nonostante la lunga esposizione all’anossia. Questo fu possibile perché, a causa della bassa temperatura dell’acqua, la velocità delle reazioni metaboliche (e quindi il consumo di ossigeno) si ridusse drasticamente. L’ossigeno presente nel sangue risultò quindi sufficiente a sostenere le funzioni vitali.
L’effetto della temperatura sulla velocità metabolica, secondo l’equazione di Arrhenius, è esponenziale: anche una piccola riduzione della temperatura può causare una forte diminuzione della velocità di reazione, rallentando il metabolismo e preservando l’ossigeno.
### Velocità specifica e consumo cellulare
Quando si analizza una reazione chimica a livello cellulare, al posto della concentrazione $C_{e}'$ relativa alla fase esterna o extracellulare), si introduce spesso una grandezza chiamata **velocità specifica di consumo**, indicata con $G'$. Questa rappresenta la velocità con cui una singola cellula consuma una determinata specie chimica (come l’ossigeno) e si misura in funzione della concentrazione cellulare.
La velocità specifica è dunque definita come: $$G' = \text{velocità di consumo per unità di cellula}$$Questa grandezza è ampiamente utilizzata in ambito biologico e bioingegneristico per descrivere la cinetica di consumo o produzione da parte delle cellule in coltura o in tessuti.
#### Trasporto di ossigeno tra arteria e vena
Poniamoci ora una domanda centrale nei fenomeni di trasporto biologico: **quanta quantità di ossigeno arriva al sangue venoso che scorre?** La risposta dipende da due fattori principali:
1. **La densità cellulare nel tessuto** interposto tra arteria e vena, ovvero quante cellule sono presenti per unità di volume e quindi partecipano al consumo.
2. **La velocità specifica** $G'$ con cui ciascuna di queste cellule consuma ossigeno.
Separare questi due contributi è fondamentale, perché non tutte le cellule hanno lo stesso metabolismo. Alcuni esempi:
- **Fibroblasti**: cellule molto resistenti, con basso consumo di ossigeno. Possono sopravvivere anche in condizioni ambientali estreme.
- **Epatociti** e **osteoblasti**: cellule metabolicamente attive, molto più sensibili alla disponibilità di ossigeno.
#### Adattamento cellulare alla disponibilità di ossigeno
La velocità specifica di consumo $G'$ dipende non solo dal tipo cellulare, ma anche dall’ambiente a cui le cellule sono adattate. Ad esempio:
- **Cellule staminali**: vivono in ambienti detti “nicchie” con concentrazioni di ossigeno estremamente basse, anche **inferiori all’1%**, o in termini di pressione parziale, inferiori a **1 mmHg**.
- **Altri tipi cellulari**: si adattano a valori più alti, tra **4-5 mmHg**.
- **Epatociti periportali**: richiedono concentrazioni vicine alla saturazione arteriosa, circa **21%** (sebbene il valore reale sia leggermente inferiore a causa del consumo lungo il tragitto).
- **Epatociti perivenosi**: sopportano concentrazioni più basse, attorno al **7-10%**.
Da ciò si deduce che la **capacità di sopravvivenza cellulare** dipende strettamente dall’apporto di ossigeno, cioè:
- Da **quante cellule** sono presenti.
- Da **quanto ossigeno** ciascuna consuma.
- Da **quanto efficientemente** il trasporto avviene da una zona all’altra.
#### Interazione tra trasporto e reazione: resistenze e profili
Per comprendere appieno il sistema, è necessario **descrivere il profilo di concentrazione dell’ossigeno** tenendo conto sia:
- delle **resistenze al trasporto** (diffusione e convezione),
- della **velocità di consumo** dell’ossigeno da parte delle cellule.
Quando si instaura un profilo stazionario, il risultato non è semplicemente la somma dei due effetti. Questo perché:
- Se entrambi i contributi (trasporto e reazione) **sono lineari** rispetto alla concentrazione, **vale il principio di sovrapposizione degli effetti**: si possono sommare.
- Se uno o entrambi i contributi sono **non lineari** (come accade frequentemente in biochimica), **il principio di sovrapposizione non è valido**: bisogna considerare le **interazioni** tra i fenomeni.
##### Colture cellulari e organi bioartificiali
Nel caso delle colture in vitro o di organi bioartificiali (ad esempio un fegato artificiale), si ha una configurazione spaziale che richiama i modelli di **trasporto con reazione**:
- L’ossigeno e i nutrienti vengono **somministrati** in una certa sezione.
- Il **consumo** avviene altrove, all’interno del costrutto cellulare.
Questa situazione è analoga al **trasferimento di materia** da una fase all’altra in presenza di **convezione e diffusione**. In particolare, la somministrazione dell’ossigeno può essere vista come un processo di **trasporto in una singola fase** oppure **attraverso un’interfaccia** tra due fasi (ad esempio, gas-liquido o liquido-solido).
In entrambi i casi, è essenziale **considerare il bilancio di massa** comprendente sia il trasporto che la reazione:
- Quando non c'è un'interfaccia, si ha una **reazione distribuita** nella fase.
- Quando c’è un’interfaccia, il trasferimento è accompagnato da una **reazione localizzata** o successiva.
##### Parallelismo tra sistemi biologici e modelli ingegneristici
La differenza tra questi due approcci riflette le due situazioni classiche studiate nell’ingegneria chimica:
1. **Trasporto in una fase omogenea** con reazione distribuita.
2. **Trasporto tra due fasi** (interfaccia) con eventuale reazione nella fase ricevente.
Capire questo parallelismo è fondamentale per modellare accuratamente i fenomeni che avvengono nei tessuti viventi o nei sistemi artificiali. In entrambi i casi, l’obiettivo è **prevedere il profilo di concentrazione** della specie chimica (come l’ossigeno), tenendo conto sia del trasporto sia del consumo cellulare.
## Contesto sperimentale: colture cellulari su piastre
L’esempio che consideriamo è comune nei laboratori biologici e medici: si vogliono studiare le caratteristiche funzionali di alcune cellule. Le cellule vengono coltivate su una superficie solida — ad esempio una piastra di Petri. Inizialmente le cellule si depositano come “palline” sul substrato, e progressivamente si stratificano, formando un vero e proprio strato cellulare.
Sopra questo strato di cellule si aggiunge un volume di terreno di coltura, che contiene nutrienti, fattori di crescita, e tamponi per mantenere condizioni fisiologiche. Il sistema complessivo viene poi inserito in un incubatore che mantiene costante la concentrazione di CO₂.
### Ruolo della CO2 e del sistema tampone
La CO₂ viene mantenuta ad una concentrazione fissa perché essa interagisce chimicamente con l'acqua del mezzo, formando carbonati e bicarbonati. Questo equilibrio chimico è fondamentale per stabilizzare il pH del terreno di coltura. La CO₂ disciolta non è presente solo in forma fisica, ma anche in forma chimicamente legata, ed è proprio questa la base del sistema tampone utilizzato.
### Definizione del profilo di concentrazione dell'ossigeno
Supponiamo ora che la concentrazione di ossigeno all’interno dell’incubatore sia uniforme. Possiamo quindi analizzare come varia la concentrazione di ossigeno lungo la direzione perpendicolare alla superficie delle cellule. Definiamo un asse z, con origine posta in corrispondenza della superficie del liquido (a contatto con la fase gassosa), e che cresce verso il basso, in direzione delle cellule.
Ci aspettiamo che la concentrazione di ossigeno diminuisca progressivamente man mano che ci si avvicina alle cellule, a causa del loro consumo metabolico.
#### Determinazione della concentrazione iniziale di ossigeno disciolto
Per stimare la concentrazione di ossigeno disciolto al confine tra fase gas e fase liquida, ci rifacciamo ai principi della termodinamica, in particolare alla **legge di Henry**, secondo cui la concentrazione dell’ossigeno disciolto nel liquido, $C_{O_{2}}$, è proporzionale alla sua pressione parziale nella fase gas: $$C_{O_2} = k_H \cdot p_{O_2}$$Dove:
- $C_{O_{2}}$ è la concentrazione dell'ossigeno disciolto
- $k_{H}$: costante di Henry (dipendente da temperatura e unità di misura)
- $pO_{2}$: pressione parziale dell'ossigeno in fase gas.
#### Calcolo della pressione parziale dell'ossigeno
La pressione parziale dell’ossigeno nella fase gas si ottiene come: $$p_{O_2} = y_{O_2} \cdot P_{tot}$$Dove:
- $y_{O_{2}}$: frazione molecolare dell'ossigeno nella miscela gassosa
- $P_{\text{tot}}$: pressione totale del gas (ad esempio, pressione atmosferica)
Quindi, possiamo stimare la concentrazione di ossigeno in fase liquida a partire da dati noti della fase gassosa, assumendo che il gas si comporti idealmente (cosa valida a pressioni moderate e basse frazioni molari).
#### Legge dei gas ideali e concentrazione dell'ossigeno
Possiamo iniziare stimando la concentrazione dell’ossigeno in fase gassosa utilizzando la legge dei gas ideali. In particolare, la pressione parziale dell’ossigeno può essere espressa come: $$P_{O_{2}} = \frac{n_{O_{2}}RT}{V}$$Da cui otteniamo la concentrazione molare dell'ossigeno in fase gas: $$C_{O_{2}}^\text{gas} = \frac{n_{O_{2}}}{V}$$Questa è a tutti gli effetti una concentrazione molare. Tuttavia, per comprendere quanto ossigeno sarà disponibile in fase liquida, è necessario considerare la **solubilità** del gas, ovvero quanto ossigeno può effettivamente dissolversi nel mezzo acquoso.
##### Legge di Henry per la fase liquida
La concentrazione dell’ossigeno disciolto nel liquido dipende dalla legge di Henry: $$C_{O_{2}}^\text{liq} = H \cdot P_{O_{2}}$$Dove $H$ è la costante di Henry, che esprime la solubilità dell’ossigeno nel liquido. Questa dipendenza ci permette di calcolare la concentrazione all’interfaccia tra la fase gas e la fase liquida. Tale concentrazione iniziale sarà assunta rapidamente in equilibrio, ma successivamente può variare a causa del consumo da parte delle cellule.
##### Rappresentazione grafica della distribuzione dell'ossigeno
Consideriamo ora un sistema in cui l’asse verticale $z$ parte dalla superficie del liquido e va verso il basso, verso le cellule. La concentrazione di ossigeno sarà massima al pelo libero, dove il liquido è a contatto con il gas, e decrescerà verso il fondo, dove si trovano le cellule. Questo andamento è rappresentabile graficamente con un profilo di concentrazione:
- In alto (interfaccia gas-liquido): $C_{O_{2}}^\text{liq} = H \cdot P_{O_{2}}$
- In basso (superficie delle cellule): $C_{O_{2}}^\text{cellule} < C_{O_{2}}^\text{liq}$
Questo graidente promuove il trasporto di ossigeno verso il basso. 
#### Solubilità dell'ossigeno e proprietà chimico-fisiche
È importante notare che l’ossigeno è una molecola **apolare**, mentre l’acqua è un fluido **fortemente polare**. A causa di questa scarsa affinità chimica, la solubilità dell’ossigeno in acqua è molto bassa. Questo implica che:
- Anche con un’alta pressione parziale in fase gas, $C_{O_{2}}^\text{liq}$ rimane relativamente basso. 
- La concentrazione disciolta è sufficiente solo in determinati range per la sopravvivenza cellulare.
##### Consumo di ossigeno da parte delle cellule
Le cellule adese sul fondo del contenitore consumano ossigeno con una **velocità specifica di consumo**, che può essere espressa come: $$r_{O_{2}} = q_{O_{2}} \cdot C_{\text{cell}}$$Dove:
- $q_{O_{2}}$ è la velocità specifica di consumo ($\frac{\mathrm{mol }O_{2}}{\text{cellula} \times \text{tempo}}$)
- $C_{\text{cell}}$ è la densità superficiale delle cellule (cellule/unità di superficie).
Dato che le cellule si trovano adese alla superficie, la loro concentrazione è espressa per unità di area, non di volume.
##### Parametri sperimentali nel sistema di coltura
In un tipico esperimento di coltura cellulare, il biologo fissa alcuni parametri noti:
- Il numero di cellule iniziali, noto dal protocollo.
- La superficie del piattino, che è standardizzata.
- Il volume del terreno di coltura aggiunto, tipicamente specificato nel protocollo (es. 2 mL).
Questi dati permettono di definire le condizioni iniziali del sistema.
##### Transitorio e equilibrio nella concentrazione. 
Quando il piattino è posto nell'incubatore, si ha un **transitorio iniziale** durante il quale l’ossigeno gassoso si dissolve nel liquido fino a raggiungere l’equilibrio. Successivamente, si instaura un gradiente di concentrazione tra: 
- $C_{O_{2}}^\text{liq}$ all'interfaccia (equilibrata con la fase gas)
- $C_{O_{2}}^\text{cellule}$ al fondo (ridotta per il consumo cellulare)
### Problema fisico da analizzare
Il problema fondamentale è: **le cellule ricevono abbastanza ossigeno per sopravvivere?**
Fisicamente, questo si traduce in verificare che la concentrazione di ossigeno alla superficie cellulare sia sufficiente. Spesso si assume, in modo errato, che la concentrazione dell’ossigeno nel liquido sia costante e pari a quella imposta dall’incubatore. Tuttavia, **questa ipotesi trascura il trasporto e il consumo dell’ossigeno**, portando a conclusioni non corrette.
Per affrontare il problema in modo corretto, è necessario:
1. Definire le condizioni al contorno.
2. Rappresentare graficamente il profilo di concentrazione.
3. Risolvere l’equazione di diffusione tenendo conto del termine di consumo.
#### Comprendere il fenomeno prima di modellarlo
Prima ancora di costruire un modello matematico per descrivere un fenomeno, è fondamentale comprenderlo dal punto di vista fisico. Se non capiamo cosa sta realmente succedendo nel sistema, anche il modello più sofisticato sarà inutile. Dobbiamo quindi partire da una descrizione qualitativa dei processi.
#### Condizioni iniziali: mezzo di coltura e cellule
Consideriamo un volume di terreno di coltura che è stato equilibrato con l'ambiente, ad esempio all'interno di un incubatore. In questa situazione iniziale, la concentrazione dell’ossigeno è uniforme in tutto il volume. Quando versiamo questo terreno sulle cellule coltivate, tipicamente si assume che la concentrazione dell’ossigeno rimanga quella dell’incubatore, e che quindi le cellule siano esposte a tale concentrazione.
Questa ipotesi inizialmente è corretta, ma non appena il mezzo entra in contatto con le cellule, qualcosa cambia.
#### Primo istante: consumo all'interfaccia
Nei primi istanti dopo il contatto, osserviamo cosa succede all’interfaccia tra il mezzo di coltura e lo strato cellulare. Immaginiamo che lo strato di cellule sia abbastanza omogeneo, e quindi lo trattiamo come uno strato pseudoomogeneo. Sebbene questa sia un'approssimazione, ci consente di analizzare il fenomeno.
All'interfaccia tra le cellule e il mezzo, le cellule iniziano a consumare ossigeno. Questo comporta una diminuzione locale della concentrazione: $$C_{O_{2}}(t = 0) = C_{0} \Rightarrow C_{O_{2}}(t> 0) < C_{0}$$Questa caduta di concentrazione avviene inizialmente solo all’interfaccia.
##### Formazione del gradiente di concentrazione
Poiché le cellule continuano a consumare ossigeno, la concentrazione all’interfaccia resta più bassa rispetto a quella nel seno del liquido. Si instaura così un gradiente di concentrazione che promuove il trasporto dell’ossigeno dal mezzo di coltura verso le cellule: $$\frac{dC_{O_{2}}}{dz} < 0$$Questo meccanismo di diffusione è guidato dalla differenza di concentrazione tra la massa del fluido e la superficie cellulare. Man mano che il tempo passa, questa caduta di concentrazione si propaga nel seno del fluido.
##### Velocità di consumo di ossigeno
Le cellule consumano ossigeno a una certa velocità specifica. Possiamo esprimere questa velocità di consumo per unità di superficie come: $$r_{O_{2}} = q_{O_{2}} \cdot C_{\text{cellule}}$$Dove:
- $q_{O_{2}}$ è la velocità specifica di consumo di ossigeno (mol di O2 consumato per cellula per unità di tempo)
- $C_{\text{cellule}}$ è la concentrazione superficiale di cellule (numero di cellule per unità di superficie)
Questa relazione è valida se consideriamo lo strato cellulare distribuito omogeneamente sulla superficie.
#### Ipotesi sulla cinetica del consumo
Solitamente si assume che la cinetica del consumo dell’ossigeno segua una legge di tipo Michaelis-Menten: $$r_{O_{2}} = \frac{q_{\text{max}} \cdot C_{O_{2}}}{K_{m}  + C_{O_{2}}}$$Tuttavia, se la concentrazione di ossigeno $C_{O_{2}}$ ​ è molto maggiore della costante di saturazione $K_{m}$​, possiamo semplificare la relazione e considerare la velocità di consumo costante: $$r_{O_{2}} \approx q_{\text{max}} \cdot C_{\text{cellule}}$$In questo caso, il consumo non dipende dalla concentrazione locale di ossigeno.
##### Perchè la concentrazione diminuisce
Anche se la velocità di consumo da parte delle cellule rimane costante, la concentrazione dell’ossigeno nel mezzo diminuisce nel tempo perché il trasporto dell’ossigeno (cioè la sua diffusione) non è istantaneo. Il trasporto avviene con una certa velocità finita, e ciò comporta una progressiva rarefazione dell’ossigeno disponibile.
All’inizio il gradiente di concentrazione è molto marcato, e quindi il flusso è elevato, ma via via che il gradiente si estende e la concentrazione si abbassa anche nel mezzo, il flusso rallenta, mentre le cellule continuano a consumare ossigeno allo stesso ritmo.
#### Dinamica iniziale: trasporto vs consumo
All'inizio, la velocità di trasporto dell’ossigeno verso le cellule è bassa, mentre la velocità con cui le cellule lo consumano è elevata. Questo squilibrio porta alla formazione di un gradiente di concentrazione, che tende ad aumentare. Perché accade questo? Perché il sistema cerca naturalmente di compensare, fornendo alle cellule la quantità di ossigeno necessaria per soddisfare il loro fabbisogno.
#### Stabilizzazione del profilo di concentrazione
Per garantire che le cellule ricevano ossigeno alla stessa velocità con cui lo consumano, il gradiente di concentrazione tra il mezzo fluido e l’interfaccia cellulare deve aumentare fino a raggiungere un equilibrio. Questo equilibrio si manifesta in un profilo di concentrazione che si stabilizza nel tempo, avvicinandosi sempre più all’interfaccia.
Il profilo smetterà di cambiare quando il flusso di ossigeno verso le cellule uguaglierà la velocità di consumo. Si tratta di una condizione di **pseudo-stato stazionario**: nonostante il sistema sia ancora dinamico, il bilancio tra trasporto e consumo è costante.
#### Obiettivo del modello matematico
Ci poniamo ora la domanda: qual è la concentrazione effettiva di ossigeno a cui coltiveremo le cellule?
La concentrazione in prossimità dell’interfaccia non sarà uguale a quella iniziale, ma sarà più bassa. Tale valore dipende da:
- La velocità con cui le cellule consumano ossigeno.
- La velocità con cui l’ossigeno viene trasportato dal mezzo fluido alle cellule.
Quindi, non basta conoscere la cinetica di consumo: è essenziale considerare anche il meccanismo di trasporto.
#### Meccanismo di trasporto
Per determinare la velocità di somministrazione dell’ossigeno, dobbiamo chiederci: quale meccanismo di trasporto è dominante?
Se il fluido è stagnante (cioè non viene agitato), allora la resistenza al trasporto è determinata esclusivamente dalla diffusione. Questo sarà un punto chiave da verificare nel modello matematico.
#### Costruzione del modello matematico
Entriamo ora nella fase di modellazione matematica. Come primo passo, scegliamo un sistema di riferimento, che abbiamo già definito.
##### Scelta del volume di controllo
Il secondo passo è la scelta del volume di controllo. Esso deve essere:
- Finito in due direzioni, ma
- Differenziale nella direzione in cui ci aspettiamo variazioni di concentrazione.
Nel nostro caso, la direzione critica è quella verticale, indicata con $z$. Il volume di controllo sarà quindi una "fettina" differenziale di spessore $\Delta z$, compresa tra due superfici di area $A$. Il volume è: $$\Delta V = A \cdot \Delta z$$
##### Scrittura del bilancio di materia
A questo punto, formuliamo il bilancio di materia per l’ossigeno nel volume di controllo. Considereremo un sistema a **stato stazionario**, cioè senza variazioni nel tempo.
###### Termini del bilancio
Scriviamo il termine di ingresso del flusso di ossigeno nella posizione $z$. Il flusso è dovuto a diffusione, e possiamo descriverlo tramite la legge di Fick: $$J(z) = -D \cdot \frac{dC}{dz}$$Dove:
- $J(z)$: fliusso diffusivo di ossigeno [mol / (m²·s)]
- $D$: coefficiente di diffusione [m²/s]
- $\frac{dC}{dz}$: gradiente di concentrazione lungo la direzione $z$
Il segno meno è dovuto al fatto che la diffusione avviene nella direzione del gradiente decrescente di concentrazione.
Per ottenere la **portata molare** (cioè la quantità di ossigeno che attraversa l’interfaccia per unità di tempo), moltiplichiamo il flusso per l’area: $$\text{Portata in ingresso} = -D \cdot A \cdot \left. \frac{dC}{dz} \right |_{z} $$
##### Termini mancanti e dimensioni fisiche
È importante ricordare che ogni termine del bilancio deve avere coerenza dimensionale. Il coefficiente di diffusione ha dimensione: $$[D] = \frac{L^2}{T}$$E il flusso ha dimensioni di: $$[J] = \frac{mol}{L^2 \cdot T}$$Pertanto, la portata molare attraverso un'area $A$ avrà unità: $$\frac{mol}{T}$$
#### Dimensione della portata diffusiva
Nel nostro sistema, stiamo considerando una **portata diffusiva** (o "portata a muovare", per usare il linguaggio parlato della lezione). La prima domanda da porsi è: **qual è la dimensione fisica** di questa portata? 
Se indichiamo con $J(z)$ il **flusso molare diffusivo** lungo la direzione $z$, espresso in $\mathrm{mol/(m^2 \cdot s)}$, allora la **portata molare** associata a un’area $A$ si ottiene moltiplicando: $$\dot{n}(z) = J(z) \cdot A = -D \cdot A \cdot \frac{dC}{dz}$$Dove:
- $D$: coefficiente di diffusione
- $C$: concentrazione
- $\frac{dC}{dz}$: gradiente di concentrazione
La portata molare $\dot{n}(z)$ ha quindi dimensione mol/s.
##### Significato del gradiente: direzione e verso
Attenzione al segno: il flusso ha verso opposto rispetto al gradiente di concentrazione, da qui il segno meno nella legge di Fick.
Quando consideriamo la derivata $\frac{dC}{dz}$, è fondamentale capire **dove** va applicata. Non basta scrivere la derivata in astratto: dobbiamo sapere a **quale punto o superficie** la riferiamo, ad esempio all'interfaccia con le cellule. L'ingresso dell'ossigeno è assunto nel verso positivo dell'asse z. Se questa ipotesi fosse errata, il modello stesso — e i risultati che otteniamo — ci fornirebbero indicazioni per correggerla.
##### Bilancio di materia e termine di generazione
Scriviamo ora il **bilancio di materia** per il volume di controllo differenziale: $$\text{Ingresso - Uscita + Generazione = Accumulo}$$Nel nostro caso, assumendo **regime stazionario**, l'accumulo è nullo. Inoltre, la generazione all’interno del fluido è assente (l’ossigeno viene consumato solo dalle cellule all’interfaccia), quindi: $$\text{Ingresso - Uscita = 0} \Rightarrow \frac{d}{dz}\left( -D \frac{dC}{dz} \right) = 0$$
##### Integrazione dell'equazione differenziale 
Partendo da: $$\frac{d^2C}{dz^2} = 0$$integriamo una prima volta: $$\frac{dC}{dz} = A$$Dove $A$ è una costante di integrazione.
Integriamo una seconda volta. $$C(z) = Az + B$$Anche $B$ è una costante di integrazione. Questo ci dice che il profilo di concentrazione $C(z)$ è **lineare** lungo la direzione $z$.
#### Determinazione delle condizioni al contorno
Per determinare i valori delle costanti $A$ e $B$, ci servono due **condizioni al contorno**. 
##### Condizione al contorno in z = 0
Supponiamo che alla superficie superiore del fluido (interfaccia con l’ambiente) la concentrazione sia nota e pari a $C(0) = C_{0}$ $$C(0) = B = C_{0}$$
##### Condizione al contorno in $z = h$
In $z = h$, cioè all’interfaccia con le cellule, possiamo scrivere un bilancio di materia su un **volume di controllo infinitesimo** attorno all’interfaccia. In questo caso, il bilancio assume la forma di: flusso entrante per diffusione = velocità di consumo da parte delle cellule. 
Quindi il flusso diffusivo in $z = h$: $$J(H) = - D \cdot \left. \frac{dC}{dz} \right |_{z = h}$$Velocità di consumo $q \cdot A$, dove $q$ è il consumo molare per unità di area. 
Ponendo uguaglianza: $$-D \cdot \left. \frac{dC}{dz} \right |_{z = h} = q \Rightarrow 
 \left. \frac{dC}{dz} \right |_{z = h} = -\frac{q}{D}$$Questa rappresenta la **seconda condizione al contorno**.
##### Soluzione completa del profilo di concentrazione
A partire dalle due condizioni: 
1. $C(0) = C_{0}$
2. $\frac{dC}{dz}|_{z = h} = - \frac{q}{D}$
Otteniamo: $$\frac{dC}{dz} = A = -\frac{q}{D} \Rightarrow C(z) = - \frac{q}{D}z + C_{0}$$
##### Forma adimensionale del profilo
Introduciamo ora le **variabili adimensionali**:
- Concentrazione adimensionale: $$\theta(z) = \frac{C(z)}{C_{0}}$$
- Posizione adimensionale: $$\xi = \frac{z}{h}$$Sostituendo $$\theta(\xi) = \frac{-\frac{q}{D}h \cdot \xi + C_{0}}{C_{0}} = 1 - \left( \frac{qh}{DC_{0}} \right)\xi$$Il termine tra parentesi è un **numero adimensionale**, che rappresenta il **rapporto tra il consumo cellulare e la capacità diffusiva del sistema**. Questo parametro è cruciale per capire l'efficienza del trasporto di ossigeno.
##### Influenza della velocità di consumo e diffusività sulla pendenza del profilo di concentrazione
Consideriamo il termine che sottrae 1 all'interno della nostra espressione: questo incide direttamente sulla pendenza del profilo di concentrazione. La conclusione è la seguente: **quanto più alto è questo termine, tanto maggiore sarà la pendenza del profilo di concentrazione**.
Cosa significa questo dal punto di vista fisico? Significa che la pendenza sarà tanto più marcata quanto maggiore sarà
- La **velocità di consumo** dell’ossigeno da parte delle cellule.
- La **diffusività** del gas (in questo caso, $\mathrm{CO_2}$​) all’interno del mezzo.
Questo è coerente con le aspettative: ci si attende una maggiore caduta di concentrazione (quindi una maggiore pendenza del profilo) quando la velocità di consumo è elevata o quando la diffusione è più intensa.
#### Influenza dell'altezza del mezzo sul profilo
Anche l’altezza $H$, ovvero la distanza tra il fondo e la superficie libera del mezzo, influisce: **maggiore è $H$, maggiore sarà la pendenza del profilo di concentrazione**.
Allo stesso modo, quanto più bassa è la concentrazione iniziale o al bordo, tanto più accentuata sarà la caduta.
#### Numero di Damköhler
Il gruppo adimensionale che rappresenta la combinazione dei fattori appena descritti è chiamato **Numero di Damköhler**. Questo numero mette in relazione il tempo caratteristico della reazione chimica con quello del trasporto diffuso, e ha la seguente forma: $$Da = \frac{rh^2}{DC_{0}}$$Dove:
- $r$: velocità di reazione (o consumo)
- $h$: altezza del mezzo
- $D$: coefficiente di diffusione
- $C_{0}$: concentrazione iniziale o al bordo
Il numero di Damköhler indica quanto il sistema è dominato dalla reazione rispetto al trasporto. Valori alti indicano che la reazione è molto più rapida del trasporto diffuso, e quindi la concentrazione decresce rapidamente nel mezzo.
##### Implicazioni sperimentali e biologiche
Un punto cruciale riguarda l’**importanza delle condizioni al contorno**. Non è solo la velocità di consumo a determinare il profilo di concentrazione, ma anche **l’altezza del mezzo** liquido o del gel sopra le cellule. Questo è un aspetto spesso trascurato, anche in normative complesse come quelle ISO sulla biocompatibilità.
Il risultato pratico è il seguente: **più elevata è la velocità di consumo di ossigeno da parte delle cellule, più bassa sarà la concentrazione disponibile nelle loro immediate vicinanze**.
Di conseguenza, l’errore tipico di molti biologi è quello di correlare **la concentrazione misurata nell’incubatore** alla velocità di consumo cellulare. Tuttavia, questo approccio è fallace: **la reale concentrazione percepita dalle cellule può essere molto più bassa**, soprattutto se esse sono altamente metaboliche.
## Reattore spinner-flask e immersione del tessuto
Quando un frammento di tessuto viene immerso in un terreno di coltura, si utilizza un particolare tipo di reattore detto _spinner-flask_. In questo sistema, il terreno di coltura viene agitato meccanicamente, ma non ruota il contenitore (la fiasca), bensì il fluido al suo interno. Questo moto del fluido garantisce un miglior rimescolamento del mezzo e una distribuzione più uniforme delle specie chimiche, come l’ossigeno.
### Ipotesi semplificative sul trasporto
Supponiamo di aver selezionato un pezzetto di tessuto con **spessore $2\delta$** piccolo rispetto all’area delle sue facce principali. In queste condizioni, possiamo assumere che il trasporto dell’ossigeno avvenga **prevalentemente attraverso le due facce principali del tessuto**, mentre i contributi dai lati sono trascurabili.
L’ossigeno penetra quindi simmetricamente da entrambe le facce verso il centro del tessuto. Se la **concentrazione nel terreno di coltura è uguale su entrambe le facce**, allora anche il **flusso di ossigeno** sarà uguale da entrambi i lati. Questo comporta un comportamento simmetrico nel trasporto.
### Concentrazione lungo l'asse di simmetria
A causa della simmetria nel trasporto, al **centro del tessuto** (cioè lungo l’asse di simmetria) si osserva la **concentrazione minima** di ossigeno. Questo accade perché l’ossigeno viene continuamente consumato dalle cellule all’interno del tessuto, mentre entra solo dalle facce esterne. Dalla superficie esterna verso il centro, la concentrazione diminuisce gradualmente, fino a raggiungere il minimo al centro.
La presenza di simmetria e di proprietà uniformi del tessuto (cioè proprietà di trasporto identiche in ogni direzione) fa sì che **l’asse centrale si comporti come una superficie impermeabile**: il flusso netto attraverso l’asse è nullo perché l’ossigeno proveniente da una faccia viene esattamente controbilanciato da quello proveniente dall’altra.
### Bilancio di materia: equilibrio trasporto e consumo
La **caduta di concentrazione** osservata nel tessuto sarà tanto più accentuata quanto maggiore è il consumo di ossigeno da parte delle cellule. Se si effettua un bilancio macroscopico della materia, si osserva che la **quantità di ossigeno che entra nel tessuto per unità di tempo è pari a quella consumata** dalle cellule: $$\text{Ossigeno entrante} = \text{Ossigeno consumato}$$Questo equilibrio definisce la condizione di **stato stazionario**, in cui non vi è accumulo netto di ossigeno nel sistema.
### Riduzione del modello a una mezzo simmetrico
Dal punto di vista matematico, se le proprietà del tessuto sono uniformi, il sistema si comporta come se fosse costituito da **una sola metà**, poiché l’altra è speculare. Inoltre, se le **superfici laterali del tessuto sono trascurabili** rispetto alle facce principali, si può semplificare ulteriormente il modello assumendo che il trasporto avvenga **solo in una direzione**, perpendicolare alle due facce.
### Formulazione del bilancio di materia
Per determinare il **profilo di concentrazione dell’ossigeno** nel tessuto, si imposta un **bilancio differenziale di materia** su un **volume di controllo** infinitesimo, compreso tra due superfici parallele alle facce principali.
Definiamo un sistema di coordinate monodimensionali lungo l’asse x, con origine sulla faccia esterna del tessuto. Il volume di controllo ha:
- Superficie $A$ (uguale alle facce esterne del tessuto)
- Spessore infinitesimo $\Delta x$
### Equazione del bilancio in regime stazionario
Poiché ci troviamo in **regime stazionario**, il termine di accumulo è nullo. Rimangono tre contributi nel bilancio: $$\text{Ingresso - Uscita + Generazione (o consumo) = 0}$$Assumendo che non vi sia trasporto convettivo netto (quindi trasporto **solo per diffusione**), l’equazione diventa: $$-D \frac{d^2C}{dx^2} = R(C)$$Dove:
- $D$: coefficiente di diffusione nel tessuto
- $C(x)$: concentrazione di ossigeno in direzione $x$
- $R(C)$: velocità di consumo di ossigeno da parte delle cellule
#### Trasporto diffusivo dell'ossigeno nel tessuto
In questo contesto, il trasporto di ossigeno avviene esclusivamente per diffusione. La quantità di ossigeno che entra in un volume di controllo nell'unità di tempo — ovvero la **portata molare** — è determinata dal prodotto tra l'area della sezione attraverso cui avviene il flusso e il **flusso diffusivo** stesso.
Il flusso diffusivo è descritto dalla legge di Fick: $$\dot{n}_{O_2, in} = -A \cdot D_{eff} \cdot \left.\frac{dC_{O_2}}{dx}\right|_{x}$$Dove:
- $A$: area della superficie del volume di controllo
- $D_{\text{eff}}$: coefficiente di diffusione effettivo dell'ossigeno nel tessuto
- $\frac{dC_{o_{2}}}{dx}$: gradiente di concentrazione di ossigeno valutato in punto $x$
Questo coefficiente di diffusione può essere stimato tenendo conto della struttura eterogenea del tessuto (come la frazione volumetrica occupata da cellule e fibre).
Il termine di uscita sarà analogo, ma calcolato alla posizione $x + \Delta x$
#### Generazione e bilancio di materia
Nel tessuto, l’ossigeno può anche essere **consumato** da reazioni biochimiche. La velocità di consumo (o generazione negativa) per unità di volume, moltiplicata per il volume elementare ($A \cdot \Delta x$), fornisce il contributo della reazione all'equazione di bilancio. 
Scrivendo l'equazione di bilancio di materia per lo stato stazionario, si ha: $$\frac{-D_{eff} \cdot \left(\frac{dC_{O_2}}{dx}\big|_{x + \Delta x} - \frac{dC_{O_2}}{dX}\big|_x\right)}{\Delta x} = r_{O_2}$$Dove $r_{O_{2}}$: velocità di consumo di ossigeno per unità di volume. 
Nel limite per $\Delta x \to 0$, otteniamo la forma differenziale dell'equazione di bilancio. 
$$D_{eff} \cdot \frac{d^2 C_{O_2}}{dx^2} = -r_{O_2}$$Questa è una classica equazione di trasporto stazionario con consumo. Il termine a sinistra rappresenta il **flusso netto** di ossigeno attraverso il tessuto, mentre il termine a destra rappresenta il **consumo** dell’ossigeno da parte delle cellule.
#### Condizioni al contorno
Per risolvere l’equazione, sono necessarie due **condizioni al contorno**. La scelta del sistema di riferimento con origine sulla superficie esterna del tessuto permette di definire chiaramente le condizioni: 
1. **Alla superficie esterna** ($X = 0$), si conosce la concentrazione dell'ossigeno, che può essere stimata all'equilibrio con la concentrazione nel mezzo di coltura. $$C_{O_2}(0) = C_{O_2}^{eq}$$
   Questa concentrazione può differire da quella del mezzo a causa della diversa solubilità dell'ossigeno nel tessuto. Se il tessuto è fortemente idratato, la concentrazione sarà simile. Se il tessuto è idrofobico, come nel caso della pelle, la concentrazione sarà significativamente diversa.
2. **All’emispessore del tessuto**, in corrispondenza dell’asse di simmetria ($x = \delta$), la superficie è considerata **impermeabile**. Questo implica che il flusso di ossigeno è nullo: $$\left.\frac{dC_{O_2}}{dx}\right|_{x = \delta} = 0$$ 
##### Integrazione dell'equazione differenziale
L’equazione differenziale: $$\frac{d^2C}{dx^2} = \frac{r_{O_{2}}}{D_{\text{eff}}}$$non è più omogenea (cioè non ha secondo membro nullo), per cui la sua soluzione non sarà lineare. Integrando una prima volta si ottiene: $$\frac{dC}{dx} = \frac{r_{O_{2}}}{D_{\text{eff}}}x + C_{1}$$Integrando una seconda volta: $$C(x) = \frac{r_{O_{2}}}{2D_{\text{eff}}}x^2 + C_{1}x + C_{2}$$Si osservi che nella prima integrazione compare il termine lineare in $x$
, mentre nella seconda integrazione compare un termine quadratico. Questo conferma che il profilo di concentrazione ha **forma parabolica**. 
#### Determinazione delle costanti di integrazione
Le costanti $C_{1}$ e $C_{2}$ si determinano imponendo le condizioni al contorno:
1. $C(0) = C_{eq} \Rightarrow C_{2} = C_{eq}$
2. $\frac{dC}{dx}|_{x = \delta} = 0 \Rightarrow\frac{r_{O_{2}}}{D_{\text{eff}}}\delta + C_{1} = 0 \Rightarrow C_{1} = -\frac{r_{O_{2}}}{D_{\text{eff}}}\delta$
Sostituendo, il profilo di concentrazione finale diventa: $$C(x) = \frac{r_{O_{2}}}{2D_{\text{eff}}}x^2 -\frac{r_{O_{2}}}{D_{\text{eff}}}\delta x + C_{eq}$$
##### Interpretazione del profilo di concentrazione
Il profilo ottenuto è **parabolico decrescente**, il che significa che la concentrazione dell’ossigeno diminuisce all’interno del tessuto man mano che ci si allontana dalla superficie esterna. Questo comportamento è dovuto al **consumo continuo** di ossigeno da parte delle cellule, che induce una “caduta” del profilo maggiore rispetto al caso lineare.
Infine, si evidenzia l’importanza dei **parametri caratteristici del tessuto** (coefficiente di diffusione $D_{\text{eff}}$​, velocità di consumo $r_{O_2}$​, spessore $\delta$) nel determinare la forma e la pendenza del profilo di concentrazione. Una variazione di questi parametri influisce direttamente sulla distribuzione dell’ossigeno all’interno del tessuto.
#### Parametri che influenzano il profilo di concentrazione
Quando si studia la diffusione dell’ossigeno all’interno di un tessuto, i parametri fondamentali da considerare sono:
- La **concentrazione di ossigeno all’interfaccia** (cioè alla superficie del tessuto);
- La **velocità di consumo di ossigeno** da parte delle cellule;
- Il **semispessore della lastrina** di tessuto (ovvero la distanza dalla superficie al piano di simmetria);
- Il **coefficiente di diffusione effettivo** dell’ossigeno nel tessuto.
Questi parametri, considerati singolarmente, non sono sempre utili per comprendere appieno l’andamento del profilo di concentrazione. Per questo motivo si ricorre a una **formulazione adimensionale** del problema.
#### Formulazione adimensionale: concentrazione e distanza
Si definisce una **concentrazione adimensionale** $C^*$ come il rapporto tra la concentrazione locale $C(x)$ e la concentrazione massima $C_{0}$, che si trova in corrispondenza della superficie del tessuto: $$C^* = \frac{C(x)}{C_{0}}$$Inoltre, si introduce una **variabile spaziale adimensionale** $z$, definita come il rapporto tra la coordinata spaziale $x$ e il semispessore del tessuto $L$: $$z = \frac{x}{L}$$Riscrivendo l’equazione di bilancio in termini adimensionali, si ottiene un’espressione in cui la caduta di concentrazione dipende da un **unico gruppo adimensionale**, il **modulo di Thiele**, indicato con $\phi$, il cui quadrato compare nell'equazione
#### Modulo di Thiele: interpretazione fisica
Il modulo di Thiele $\phi$ è un parametro adimensionale che rappresenta il bilancio tra il trasporto diffusivo e reazione chimica/metabolica. Essi si esprime come: $$\phi^2 = \frac{R \cdot L^2}{D}$$Dove:
- $R$: **velocità di consumo dell'ossigeno per unità di volume**
- $L$: **semispessore** del tessuto
- $D$: **coefficiente di diffusione effettivo** dell'ossigeno
Questo parametro è differente dal numero di Damköhler, che si applica a fenomeni in serie (prima trasporto, poi reazione), mentre il modulo di Thiele si riferisce a eventi che avvengono **simultaneamente**, come la diffusione e il consumo metabolico.
##### Implicazioni del modulo di Thiele
Il modulo di Thiele indica quanto la concentrazione di ossigeno decada nel tessuto. Più precisamente:
- **Una $\phi$ elevata** implica che la diffusione è lenta rispetto al consumo: il profilo di concentrazione subisce una **forte caduta**, soprattutto verso il centro del tessuto.
- **Una $\phi$ bassa** indica che il trasporto è efficiente rispetto al consumo: la **cinetica di reazione** controlla la distribuzione di ossigeno.
Dunque, $\phi$ aumenta se:
- la **velocità di consumo** è alta;
- il **semispessore** è grande (dato che $L^2$ pesa quadraticamente);
- la **diffusività** è bassa.
##### Impatti pratici sulla progettazione dei tessuti
In applicazioni scientifiche e biotecnologiche, il valore del modulo di Thiele ha implicazioni pratiche importanti:
- **Per scopi scientifici**, si preferisce un modulo di Thiele **basso**, che garantisce una distribuzione di ossigeno più uniforme nel tessuto.
- **Per l’uso efficiente del tessuto**, si accetta un modulo di Thiele **alto**, ma non così alto da compromettere la **viabilità cellulare**. Se la concentrazione al centro del tessuto scende **sotto una soglia critica**, le cellule rischiano di entrare in **apoptosi** o **necrosi**.
##### Ruolo della vascolarizzazione
Nel corpo umano, il problema della scarsità di ossigeno è mitigato dalla **vascolarizzazione interna** del tessuto. I capillari forniscono ossigeno anche alle regioni centrali. Tuttavia, quando un tessuto viene **espiantato** o coltivato **in vitro**, i vasi non comunicano più con l’esterno. In questo caso, l’ossigeno può raggiungere le cellule solo tramite **diffusione**.
In tali condizioni, con tessuti normali, si osserva che la concentrazione di ossigeno tende quasi a **zero** già nei primi **100 μm** dalla superficie. Questo rappresenta un **limite serio** sia per le colture cellulari (per studiare ad esempio l’effetto di farmaci), sia per la progettazione di **tessuti bioingegnerizzati**.
##### Limiti alla progettazione di tessuti artificiali
Il fenomeno descritto impone un **vincolo progettuale**: non è possibile costruire tessuti bioartificiali troppo spessi, poiché oltre un certo limite **l’ossigeno non riesce a raggiungere le cellule interne**, rendendo il tessuto non vitale. La dimensione massima del tessuto è quindi **limitata dalla diffusione**.
##### Condizioni al contorno: semispessore o spessore intero
Dal punto di vista matematico, le condizioni al contorno non cambiano sostanzialmente se si considera un tessuto simmetrico (quindi con un **semispessore**) o un tessuto appoggiato su un supporto (in questo caso si considera lo **spessore totale**). In entrambi i casi, si applicano le stesse equazioni, ma cambiano i riferimenti spaziali e le condizioni geometriche.
###### Condizioni al contorno: impermeabilità
In questo modello di diffusione dell’ossigeno nei tessuti, la **condizione al contorno** rimane invariata: la superficie del tessuto a contatto con il substrato è considerata **impermeabile**, ovvero non permette il passaggio di ossigeno. Questo implica che il flusso diffusivo attraverso quella superficie è nullo: $$\left. \frac{dC}{dx} \right |_{x = 0} = 0$$Dove $C$ è al concentrazione di ossigeno $x = 0$ rappresenta la superficie impermeabile.
##### Calcolo del modulo di Thiele con cinetica di primo ordine
Per esercizio, è utile stimare il **modulo di Thiele** nel caso in cui la cinetica del consumo di ossigeno sia di **primo ordine**, cioè la velocità di reazione sia proporzionale alla concentrazione: $$R = k \cdot C$$In questo caso, il modulo di Thiele adimensionale $\phi$ è espresso come: $$\phi^2 = \frac{k \cdot L^2}{D}$$dove:
- k è la costante cinetica di primo ordine $[s^{-1}]$,
- L è il semispessore del tessuto [m],
- D è il coefficiente di diffusione [m^2].
Questa formulazione permette di descrivere in modo semplice il profilo di concentrazione all’interno del tessuto.
##### Modulo di Thiele e cinetica di Michaelis-Menten
Nel caso in cui si utilizzi la **cinetica completa di Michaelis-Menten**, l’analisi diventa leggermente più complessa. La velocità di consumo dell’ossigeno è data dalla ben nota equazione: $$R = \frac{v_{\text{max}} \cdot C}{k_{M} + C}$$Quando si passa alla forma adimensionale, oltre al modulo di Thiele, emerge un **nuovo gruppo adimensionale** che caratterizza il sistema: $$\frac{k_{M}}{C_{0}}$$Dove:
- $k_{M}$: costante di Michaelis-Menten
- $C_{0}$: concentrazione di ossigeno alla superficie del tessuto
Questo rapporto descrive il grado di saturazione della cinetica enzimatica rispetto alla disponibilità di ossigeno nel terreno di coltura.
##### Analisi di profili di concentrazione in base a modulo di Thiele
È interessante osservare i profili di concentrazione dell’ossigeno per diversi valori del modulo di Thiele. All’aumentare di ϕ, si verifica una **caduta sempre più marcata della concentrazione** verso il centro del tessuto.
Per approfondire, si può consultare la letteratura scientifica e cercare i **valori tipici di consumo di ossigeno** per differenti tipi cellulari. Ad esempio:
- Nella **cartilagine**, la caduta di concentrazione è modesta, riflettendo un basso tasso di consumo.
- Nel **fegato**, al contrario, la caduta è molto pronunciata, arrivando in alcuni casi a valori prossimi allo zero nel centro del tessuto.
Questi dati sono utili per stimare realisticamente i parametri da inserire nei modelli e valutare l'efficienza del trasporto di ossigeno.