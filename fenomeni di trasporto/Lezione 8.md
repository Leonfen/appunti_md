
# Bilancio di trasporto
Per descrivere il fenomeno del trasporto di materia, utilizziamo equazioni di bilancio in una forma generalizzata. Questo approccio consente di comprendere come una proprietà venga trasferita all'interno di un sistema. In particolare, ci concentreremo sul trasporto di materia, sebbene le stesse considerazioni possano essere applicate anche al trasporto di quantità di moto.
Riprendendo quanto discusso precedentemente, l’equazione di bilancio serve a introdurre i termini che descrivono come il sistema scambia una proprietà, la cui concentrazione indichiamo con $\Gamma$. Questa grandezza necessita della definizione di un flusso, che può essere un flusso di materia o di quantità di moto.
## Tipologie di trasporto: convettivo e diffusivo
Quando la proprietà è trasportata insieme alla massa del fluido, si parla di **trasporto convettivo**. Il flusso convettivo viene espresso come il prodotto tra la velocità media ponderale del fluido e la concentrazione della proprietà trasportata.
La velocità media ponderale rappresenta la media delle velocità di tutti gli elementi del fluido, ciascuna pesata per la frazione ponderale, ovvero il rapporto tra la massa della specie considerata e la massa totale del sistema.
Se invece il trasporto avviene attraverso un meccanismo molecolare di natura casuale o stocastica, parliamo di **trasporto diffusivo**. Il flusso diffusivo è proporzionale al gradiente di concentrazione della proprietà trasportata. Una differenza fondamentale tra i due meccanismi è il sistema di riferimento:
- Il **flusso convettivo** è misurato rispetto a un sistema di coordinate fisse.
- Il **flusso diffusivo** viene espresso come una velocità aggiuntiva di trasporto rispetto alla velocità media associata al trasporto netto della massa.
### Esempio: trasporto in un fluido in movimento
Consideriamo il caso di una specie chimica trasportata da un fluido che scorre all'interno di un tubo. In parte, la specie si muoverà per trasporto convettivo con velocità pari alla velocità media ponderale $v$. Tuttavia, esisterà anche un contributo diffusivo legato al gradiente di concentrazione.
Questa differenza di velocità, che può essere positiva o negativa rispetto alla velocità media, rappresenta il trasporto netto dovuto alla diffusione. La legge che descrive questo fenomeno dipenderà dalla proprietà trasportata, assumendo quindi nomi diversi a seconda del contesto.
## Impostazione del bilancio di trasporto
Per scrivere l’equazione di bilancio, adottiamo un modello unidimensionale e consideriamo un sistema cilindrico, come un tubo. Supponiamo che la sezione trasversale sia costante e pari a $A$.
L’idea è di descrivere la variazione della proprietà trasportata lungo la direzione longitudinale del tubo (asse $z$). Definiamo quindi un sistema di riferimento in cui l’asse positivo $z$ è orientato nella direzione del moto del fluido. Se il fluido è in movimento, il trasporto avviene lungo questa direzione; se invece il fluido è stagnante, la proprietà sarà trasportata solo per diffusione.
Per formulare il bilancio, consideriamo un **volume di controllo differenziale**, costituito da un cilindro con:
- Una base situata a $z$
- L'altra base a $z + \Delta z$
- Area trasversale costante $A$
Dal momento che ipotizziamo una distribuzione uniforme della proprietà sulla sezione trasversale, possiamo concentrarci esclusivamente sulla variazione lungo l'asse $z$.
### Condizione necessaria per il trasporto
Affinché avvenga il trasporto della proprietà, è necessario che esista una differenza di concentrazione tra le due estremità del volume di controllo. Se la concentrazione fosse uniforme lungo $z$, la proprietà non si muoverebbe nel sistema.
Da qui si sviluppano le equazioni differenziali che descrivono l’evoluzione della proprietà nel tempo e nello spazio. Queste equazioni, che dipendono sia dal trasporto convettivo che da quello diffusivo, rappresentano la base dell'analisi dei fenomeni di trasporto.
### Forza motrice del trasporto
Affinché il trasporto di una proprietà avvenga, è necessario che esista una differenza di concentrazione tra due punti del sistema. Supponiamo, ad esempio, di avere un tubo con due serbatoi alle sue estremità, dove la concentrazione della specie considerata è uniforme. Se all’uscita la concentrazione è maggiore rispetto a quella all’ingresso, significa che vi è un gradiente di concentrazione costante, che rappresenta la forza motrice del trasporto.
Ora ci chiediamo: come possiamo formulare l'equazione di bilancio per descrivere questo fenomeno
### Struttura dell'equazione di bilancio
L’equazione di bilancio si costruisce sulla base del principio di conservazione della massa e può essere scritta nella sua forma più generale come: $$\text{Velocità di ingresso} + \text{Velocità di generazione} = \text{Velocità di uscita} + \text{Velocità di accumulo}$$Abbiamo già analizzato questi termini in precedenza, ma rivediamoli uno per uno per chiarire meglio il loro significato
#### Termine di ingresso del flusso

Per determinare la velocità con cui la proprietà entra nel volume di controllo, facciamo riferimento al concetto di flusso. Il flusso rappresenta la quantità di proprietà che attraversa una determinata superficie per unità di tempo.
Se indichiamo con $J$ il flusso della proprietà lungo l'asse $z$, allora la velocità di ingresso della proprietà nel volume di controllo è data da: $$\dot{ m = J(z) \cdot A}$$Dove:
- $J(z)$ è il flusso della proprietà alla sezione $z$
- $A$ è l'area della sezione trasversale attraverso cui avviene il trasporto
Nel caso di un tubo a sezione costante, $A$ è un valore fisso. Se invece la sezione varia lungo $z$, dobbiamo esprimerla come $A(z)$.
#### Termine di uscita del flusso
Analogamente, la velocità con cui la proprietà lascia il volume di controllo è determinata dal flusso nella sezione $z + \Delta z$, ovvero: $$\dot{m}_{out} = J(z + \Delta z) \cdot A$$Dove:
- $J(z + \Delta z)$ è il flusso della proprietà valutato in $z + \Delta z$
- $A$ è nuovamente l'area della sezione trasversale
Se $J$ varia lungo $z$, la differenza tra i due flussi rappresenta il contributo al netto dle trasporto nel volume di controllo.
#### Termine di generazione
Se nel sistema è presente un processo che genera o consuma la proprietà (ad esempio, una reazione chimica), dobbiamo includere un termine di generazione. Questo termine esprime la velocità con cui la proprietà viene prodotta o distrutta per unità di volume.
Definiamo $R$ come la velocità di reazione (positiva se la proprietà viene generata, negativa se viene consumata). La quantità totale di proprietà generata nel volume di controllo sarà quindi: $$\dot{m}_{gen} = R \cdot V$$Dove $V$ è il volume del nostro volume di controllo. Nel caso di un cilindro di lunghezza $\Delta z$ e area trasversale $A$, il volume è: $$V = A \cdot \Delta z$$
Pertanto, il termine di generazione si scrive come: $$\dot{ m_{gen}} = R \cdot A \cdot \Delta z$$

#### Termine di accumulo

Il termine di accumulo rappresenta la variazione nel tempo della quantità di proprietà presente nel volume di controllo. Se chiamiamo $\gamma$ la concentrazione della proprietà, ricordiamo che essa è definita come: $$\gamma = \frac{\text{Quantità della proprietà}}{\text{Volume}}$$Moltiplicando $\gamma$ per il volume $V$, otteniamo la quantità totale di proprietà nel volume di controllo $$m = \gamma \cdot V$$Derivando rispetto al tempo, otteniamo il tasso di variazione della proprietà nel volume: $$\dot{m}_{acc} = \frac{d}{dt}(\gamma \cdot V)$$Dato che il volume è costante ($V = A \cdot \Delta z$), possiamo scrivere: $$\dot{m_{acc}} = A \cdot \Delta z \cdot \frac{d \gamma}{dt}$$Questo termine indica quanto velocemente la quantità di proprietà sta aumentando o diminuendo nel volume di controllo.
### Equazione finale di bilancio
Ora possiamo combinare tutti i termini ottenuti per scrivere l’equazione di bilancio completa: $$J(z) \cdot A + R \cdot A \cdot \Delta z = J(z + \cdot z) \cdot A + A \cdot \Delta z \cdot \frac{d \gamma}{dt}$$Dividendo tutto per $A \cdot \Delta z$ e prendendo il limite per $\Delta z \rightarrow 0$, otteniamo la forma differenziale dell'equazione di bilancio: $$\frac{\partial J}{\partial z}+R = \frac{\partial \gamma}{\partial t}$$Questa equazione descrive il trasporto della proprietà lungo l'asse $z$, considerando sia il flusso convettivo e diffusivo, sia eventuali effetti di generazione o accumulo.
#### Costruzione dell'equazione generale di bilancio
Dopo aver introdotto i concetti fondamentali del trasporto di proprietà, possiamo ora combinare i vari termini per ottenere un’equazione generale di bilancio.
Ricapitoliamo i termini fondamentali:
- **Termine di ingresso**: il flusso della proprietà lungo la direzione $z$, valutato in $z$, moltiplicato per l'area della sezione trasversale $A$.
- **Termine di generazione:** La quantità di proprietà generata nel volume di controllo è data dal termine di reazione $R$ moltiplicato per il volume differenziale $A \ \Delta z$
- **Termine di uscita:** Il flusso della proprietà valutato in $z + \Delta z$, moltiplicato per l'area della sezione trasversale $A$
- **Termine di accumulo:** Il tasso di variazione della proprietà nel tempo, dato da $\frac{d \gamma}{dt}$  moltiplicato per il volume $A \ \Delta z$
Combinando questi termini otteniamo: $$J(z) A + RA \Delta z = J(z + \Delta z)A + A\Delta z \frac{d\gamma}{dt}$$
#### Passaggio alla forma differenziale
Per ottenere una forma differenziale, dividiamo entrambi i membri per il volume differenziale $A \Delta z$: $$\frac{J(z)-J(z + \Delta z)}{\Delta z} + R = \frac{d\gamma}{dt}$$Osserviamo che il termine a sinistra rappresenta una differenza finita. Nel limite per $\Delta z \to 0$, questa espressione diventa la derivata parziale del flusso lungo $z$: $$-\frac{\partial J}{\partial z} + R = \frac{\partial \gamma}{\partial t}$$Questa equazione descrive il bilancio della proprietà nel volume di controllo, affermando che la variazione temporale della concentrazione dipende sia dal termine di generazione $R$ che dal flusso netto che attraversa il volume.
#### Interpretazione dell'equazione di bilancio
L’equazione ottenuta ci dice che:
1. La variazione nel tempo della quantità di proprietà all’interno del volume di controllo è determinata dalla somma di due contributi:
    - Il termine di generazione o consumo ($R$), che descrive eventuali reazioni chimiche o altre trasformazioni interne
    - La variazione del flusso netto ($-\frac{\partial J}{\partial z}$), che rappresenta il trasporto della proprietà attraverso il volume.
Se la proprietà viene trasportata con un meccanismo puramente convettivo, il flusso $J$ può essere espresso come il prodotto tra la velocità media del fluido $v$ e la concentrazione della proprietà $\gamma$: $$J = \gamma v$$Sostituendo questa espressione nell'equazione di bilancio otteniamo: $$-\frac{\partial(v\gamma)}{\partial z} + R = \frac{\partial \gamma}{\partial t}$$Se la sezione del tubo è uniforme e la velocità $v$ è costante, possiamo portare $v$ fuori dalla derivata spaziale: $$-v\frac{\partial \gamma}{\partial z} + R = \frac{\partial \gamma}{\partial t}$$Questa equazione lega la variazione spaziale della concentrazione alla sua variazione temporale.
##### Passaggio alle derivate parziali
Fino a questo punto, abbiamo considerato solo la derivata temporale della concentrazione $\gamma$. Tuttavia, se la concentrazione varia sia nello spazio che nel tempo, la derivata temporale deve essere scritta come derivata parziale: $$\frac{\partial J}{\partial z}$$Pertanto, la forma finale dell'equazione di bilancio diventa: $$-\frac{\partial J}{\partial z} + R = \frac{\partial \gamma}{\partial t}$$Questa è l'equazione generale che descrive il trasporto di una proprietà all'interno di un sistema.
#### Caso di fluido stagnante
Consideriamo ora un caso più complesso: supponiamo che il fluido nel tubo sia stagnante, come nel caso di un idrogel o di un materiale semisolido. In questo scenario, il trasporto convettivo è trascurabile e il fenomeno dominante è la diffusione molecolare.
Se il trasporto avviene solo per diffusione, il flusso $J$ segue la **legge di Fick**: $$J = -\mathcal D \frac{\partial \gamma}{\partial z}$$Dove $\mathcal D$ è il coefficiente di diffusione. Sostituendo questa espressione nell'equazione di bilancio, otteniamo: $$\mathcal D \frac{\partial^2 \gamma}{\partial z^2} + R = \frac{\partial \gamma}{\partial t}$$Questa equazione descrive la diffusione della proprietà nel tempo e nello spazio, ed è la base dell’equazione di diffusione utilizzata in molti ambiti della scienza e dell’ingegneria.
### Trasporto diffusivo in un sistema stazionario
Consideriamo ora il caso in cui una specie si muova attraverso un mezzo fisso, come un **idrogelo**, il quale ha una velocità nulla all'interno del sistema. In queste condizioni, il trasporto della proprietà avviene esclusivamente per **diffusione molecolare**, senza contributi convettivi.
Dal momento che il fluido è fermo, non possiamo più esprimere il flusso come il prodotto tra velocità e concentrazione (che sarebbe valido nel caso di trasporto convettivo). Dobbiamo invece utilizzare un’altra espressione per il flusso, che è fornita dalla **legge di Fick**.
#### Legge di Fick e sostituzione nell'equazione di bilancio
La legge di Fick afferma che il flusso di una specie lungo la direzione $z$ è proporzionale al gradiente di concentrazione: $$J = -\mathcal D \frac{\partial \gamma}{\partial z}$$Dove:
- $\mathcal D$ è il coefficiente di diffusione della specie nel mezzo
- $\frac{\partial \gamma}{\partial z}$ è il gradiente di concentrazione lungo $z$
Ora, sostituiamo questa espressione nell’equazione generale di bilancio: $$-\frac{\partial J}{\partial z} + R = \frac{\partial \gamma}{\partial t}$$Otteniamo: $$-\frac{\partial}{\partial z}(-\mathcal D \frac{\partial \gamma}{\partial z}) + R = \frac{\partial \gamma}{\partial t}$$Poiché il primo termine rappresenta la derivata seconda di $\gamma$ rispetto a $z$, possiamo riscrivere l'equazione come: $$\mathcal D \frac{\partial^2 \gamma}{\partial z^2} + R = \frac{\partial \gamma}{\partial t}$$Questa è l'equazione di diffusione con termine di reazione, valida per un sistema in cui il trasporto avviene solo per diffusione.
#### Caso stazionario: eliminazione del termine di accumulo
Se il sistema è **stazionario**, ovvero la concentrazione non varia nel tempo, il termine di accumulo $\frac{\partial \gamma}{\partial t}$ si annulla. L'equazione di bilancio si riduce a: $$\mathcal D \frac{\partial^2 \gamma}{\partial z^2} + R = 0$$Se, inoltre, non è presente una reazione chimica che generi o consumi la specie ($R = 0$), l'equazion si semplifica ulteriormente: $$\frac{\partial^2 \gamma}{\partial z^2} = 0$$Questa è un’equazione differenziale del secondo ordine che descrive la distribuzione spaziale della concentrazione nel mezzo.
#### Interpretazione matematica e fisica

L’equazione ottenuta indica che, in condizioni stazionarie e in assenza di reazioni chimiche, la concentrazione della specie varia linearmente lungo $z$. La soluzione generale dell'equazione è: $$\gamma(z) = C_{1}z + C_{2}$$Dove $C_{1}$ e $C_{2}$ sono costanti da determinare mediante le condizioni al contorno.
Se ad esempio imponiamo che la concentrazione sia fissata agli estremi del tubo, ovvero: 
- $\gamma(0) = \gamma_{0}$ all'ingresso
- $\gamma(L) = \gamma_{L}$ all'uscita
Le costanti possono essere determinate risolvendo il sistema: $$\gamma_{0} = C_{1}(0) + C_{2} \Rightarrow C_{2} = \gamma_{0}$$$$\gamma_{L} = C_{1}(L) + \gamma_{0}$$Da cui: $$C_{1} = \frac{\gamma_{L}- \gamma_{0}}{L}$$Sostituendo, otteniamo il profilo di concentrazione: $$\gamma(z) = \gamma_{0} + \frac{\gamma_{L}-\gamma_{0}}{L}z$$Questa espressione mostra che la concentrazione della specie varia linearmente lungo il tubo in condizioni stazionarie.
#### Estensione al caso del trasporto di materia
Finora abbiamo trattato una proprietà generica, ma possiamo ora considerare il caso specifico del **trasporto di materia**.
Se la proprietà in esame è la **concentrazione di una specie chimica**, dobbiamo scegliere se il bilancio viene scritto in termini di una proprietà totale o parziale.
Supponiamo di scrivere l’equazione di bilancio per una specie chimica $i$ disciolta in un idrogelo. La concentrazione di questa specie nel mezzo sarà $\gamma_{i}$, e possiamo applicare le stesse equazioni ottenute precedentemente.
Se inoltre la specie $i$ non subisce reazioni chimiche nel mezzo e il sistema è stazionario, la distribuzione della concentrazione segue la stessa equazione differenziale vista prima: $$\frac{\partial^2\gamma_{i}}{\partial z^2} = 0$$con soluzione: $$\gamma_{i}(z) = \gamma_{i, 0} + \frac{\gamma_{i,L}-\gamma_{i, 0}}{L}z$$Questa relazione descrive come varia la concentrazione della specie lungo il tubo contenente l’idrogelo.
#### Determinazione del profilo di concentrazione nel trasporto diffusivo
Abbiamo visto che nel caso di trasporto diffusivo, il flusso di materia segue la **legge di Fick**, che esprime il flusso $J$ come: $$J = - \mathcal D \frac{\partial C}{\partial z}$$Dove:
- $\mathcal D$ è il coefficiente di diffusione della specie nel mezzo
- $C$ è la concentrazione della specie
- $\frac{\partial C}{\partial z}$ è il gradiente di concentrazione lungo $z$
Ora, inseriamo questa espressione nell’**equazione di bilancio**, che nella sua forma semplificata per un sistema stazionario senza reazioni chimiche è: $$\frac{\partial^2C}{\partial z^2} = 0$$Questa equazione differenziale ci permette di determinare come varia la concentrazione lungo lo spazio all’interno del tubo.
##### Condizioni al contorno
L'equazione differenziale di ordine due necessita di **due condizioni al contorno** per essere risolta univocamente.
Supponiamo che la concentrazione della specie sia fissata agli estremi del tubo: 
- $C(0) = C_{1}$ all'ingresso ($z = 0$)
- $C(L) = C_{2}$ all'uscita ($z = L$)
Dove $C_{1}$ e $C_{2}$ possono essere tali che $C_{1} > C_{2}$, in modo da determinare un trasporto lungo l'asse $z$ positivo.
##### Soluzione dell'equazione differenziale
L'equazione da risolvere è: $$\frac{\partial^2C}{\partial z^2} = 0$$Integriamo una prima volta rispetto a $z$: $$\frac{\partial C}{\partial z} = A$$Dove $A$ è una costante di integrazione
Integriamo una seconda volta: $$C(z) = Az + B$$Dove $B$ è una seconda costante di integrazione.
###### Determinazione delle costanti di integrazione
Imponiamo le condizioni al contorno:
1. **Prima condizione al contorno:** $$C(0) = C_{1} \Rightarrow C_{1} = A(0) + B \Rightarrow B = C_{1}$$
2. **Seconda condizione al contorno**: $$C(L) = C_{2} \Rightarrow C_{2} = A(L) + C_{1}$$Risolvendo per $A$: $$A = \frac{C_{2} - C_{1}}{L}$$
Ora sostituiamo $A$ e $B$ nella soluzione generale: $$C(z) = \frac{C_{2}-C_{1}}{L}z + C_{1}$$
##### Interpretazione fisica della soluzione
La soluzione ottenuta mostra che la concentrazione varia **linearmente** lungo il tubo. La **pendenza** del profilo di concentrazione è data dal rapporto: $$\frac{C_{2} - C_{1}}{L}$$Se $C_{1} > C_{2}$, il trasporto avviene in direzione positiva all'asse $z$, coerente col sistema di riferimento.
### Interpretazione della relazione funzionale nel trasporto diffusivo
Abbiamo derivato un’espressione per il flusso diffusivo basata sulla **legge di Fick** e sulla variazione della concentrazione lungo il tubo. Ora vediamo come interpretare questa relazione e confrontarla con altre leggi fisiche.
Sappiamo che il flusso di materia è dato da: $$J = -\mathcal D \frac{\partial C}{\partial z}$$Sostituendo la soluzione ottenuta per $C(z)$, che varia linearmente lungo il tubo, possiamo esprimere il flusso come: $$J = -\mathcal D \frac{C_{2} - C_{1}}{L}$$Dove:
- $L$ è la lunghezza del tubo
- $C_{1}$ e $C_{2}$ sono le concentrazioni della specie chimica agli estremi del tubo.
Riscrivendo in termini di quantità totali otteniamo: $$J = \mathcal D \frac{C_{1} - C_{2}}{L}$$Questa relazione mostra che il flusso è direttamente proporzionale alla differenza di concentrazione e inversamente proporzionale alla lunghezza del tubo.
### Analogia con la legge di Ohm
Questa equazione ha una forma analoga alla **legge di Ohm** per il trasporto elettrico: $$I = \frac{\Delta V}{R}$$Dove:
- $I$ è la corrente elettrica
- $\Delta V$ è la differenza di potenziale
- $R$ è la resistenza elettrica.
Nel nostro caso, possiamo interpretare: 
- Il **flusso diffusivo** $J$ come l'analogo della corrente $I$
- La differenza di concentrazione $C_{1} - C_{2}$ come l'analogo della differenza di potenziale $\Delta V$
- L'**opposizione al trasporto** dovuta alla diffusione come una resistenza diffusiva $R_{D}$, definita come: $$R_{D} = \frac L D$$Quindi, possiamo riscrivere l'equazione del flusso come: $$J = \frac{C_{1} - C_{2}}{R_{D}}$$
Questa interpretazione ci permette di visualizzare il trasporto di massa come un processo analogo al trasporto elettrico:
- La **differenza di concentrazione** è la forza motrice (come la differenza di potenziale in elettricità).
- Il **coefficiente di diffusione** $\mathcal D$ gioca il ruolo della **conducibilità elettrica** (maggiore è $\mathcal D$, minore è la resistenza al trasporto)
- La **lunghezza $L$** agisce come un ostacolo alla diffusione, aumentando la resistenza.
#### Caso di mezzi a strati multipli
Ora supponiamo di avere due materiali diversi attraverso cui la specie chimica deve diffondere. In questo caso, dobbiamo considerare due resistenze diffuse in **serie**.
Se il primo mezzo ha lunghezza $L_{1}$​ e coefficiente di diffusione $D_{1}$​, e il secondo mezzo ha lunghezza $L_{2}$​ e coefficiente di diffusione $D_{2}$, allora le **resistenze diffusionali** dei due mezzi sono: $$R_{1} = \frac{L_{1}}{D_{1}}, \quad R_2 = \frac{L_{2}}{D_{2}}$$Poichè le resistenze si sommano in serie, la **resistenza totale** al trasporto della specie sarà: $$R_{totale} = R_{1} + R_{2}  = \frac{L_{1}}{D_{1}} + \frac{L_{2}}{D_{2}}$$Di conseguenza, il flusso attraverso entrambi i materiali sarà: $$J = \frac{C_{1} - C_{2}}{R_{totale}} = \frac{C_{1} - C_{2}}{\frac{L_{1}}{D_{1}} + \frac{L_{2}}{D_{2}}}$$Questa relazione mostra che il trasporto totale di materia è limitato dall’**effetto combinato delle due resistenze**.

NB. qui finisce la lezione di capano: si è poi iniziato a fare esercizi con la bevisborra
