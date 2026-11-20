# Analisi e bilancio della quantità di moto nei sistemi fluidodinamici
## Definizione del volume di controllo e sistemi di riferimento
Per studiare il moto di un fluido in un determinato sistema, è fondamentale definire un _volume di controllo_, ovvero una regione spaziale attraverso cui il fluido può fluire. Una volta scelto il volume di controllo, si deve associare un _sistema di riferimento inerziale_ con un opportuno insieme di assi coordinati.
Dopo aver definito il sistema, si può scrivere la seconda legge della dinamica per il fluido, secondo la formulazione europea. Questo principio afferma che la variazione nel tempo della quantità di moto di un sistema è uguale alla somma delle forze esterne agenti su di esso.
## Scomposizione della quantità di moto e flusso netto
L'analisi della quantità di moto all'interno del volume di controllo può essere suddivisa in due contributi principali:
1. **Derivata Temporale della Quantità di Moto**  
    Questo termine descrive la velocità con cui varia la quantità di moto del fluido all'interno del volume di controllo. Si tratta di una derivata materiale, che tiene conto delle variazioni sia locali che convettive.
2. **Flusso Netto di Quantità di Moto**  
    Il secondo contributo rappresenta il trasporto della quantità di moto attraverso la superficie del volume di controllo. In altre parole, misura quanto della quantità di moto entra ed esce dalla regione considerata.
    Per valutare correttamente il flusso netto, è necessario introdurre una convenzione: a ogni superficie attraverso cui il fluido passa, si associa un _vettore normale unitario_ rivolto verso l'esterno del volume di controllo. Questa scelta permette di determinare con precisione il segno del flusso.
    Se il flusso di quantità di moto attraversa la superficie in uscita dal volume di controllo, il prodotto scalare tra il vettore velocità del fluido e il vettore normale alla superficie assume segno positivo. Viceversa, se il fluido entra nel volume di controllo, l'angolo tra il vettore velocità e la normale supera i $90^\circ$∘, facendo sì che il coseno dell'angolo sia negativo.
## Espressione matematica del bilancio della quantità di moto
Il bilancio della quantità di moto può essere espresso nella forma integrale seguente: $$\frac{d}{dt}\int_{V}\rho \mathbf{v} \, dV + \oint \rho \mathbf{v}(\mathbf{v}\cdot \mathbf{n})dA = \sum \mathbf{F}$$Dove:
- $\rho$ è la densità del fluido
- $\mathbf{v}$ è il vettore velocità.
- $\mathbf{n}$ è il vettore normale alla superficie
- $V$ rappresenta il volume di controllo
- $S$ la superficie di controllo
- $\sum \mathbf{F}$ è la somma delle forze agenti sul sistema
Il primo termine dell’equazione rappresenta la variazione della quantità di moto all'interno del volume di controllo, mentre il secondo rappresenta il flusso netto di quantità di moto attraverso la superficie di controllo.
### Forze agenti sul volume di controllo
Per completare il bilancio della quantità di moto, è necessario identificare le forze che agiscono sul fluido nel volume di controllo. Queste si suddividono in due categorie principali:
1. **Forze di Volume**  
    Sono forze che agiscono su tutto il fluido presente nel volume di controllo e derivano da campi di forza esterni. Esempi tipici sono:
    - la forza gravitazionale, che agisce con accelerazione g,
    - forze di origine elettromagnetica, in presenza di campi elettrici o magnetici,
    - forze inerziali in sistemi non inerziali, come nel caso della forza centrifuga o della forza di Coriolis.
2. **Forze di Superficie**  
    Agiscono direttamente sulla superficie del volume di controllo e derivano dalle interazioni tra porzioni adiacenti di fluido. Le principali sono:
    - la pressione esercitata dal fluido circostante,
    - le forze viscose, dovute agli attriti interni del fluido,
    - eventuali altre forze legate alla presenza di pareti solide o effetti esterni        
Lo studio di queste forze è fondamentale per comprendere il comportamento del fluido in diversi scenari applicativi, come l'aerodinamica, l'idrodinamica e la dinamica dei fluidi in impianti industriali.
### Classificazione delle forze nel sistema di controllo
Nel contesto dell'analisi dei fenomeni di trasporto, oltre alle forze di volume e di superficie, è necessario considerare le **forze di reazione**. Queste sono forze richieste per modificare la direzione del flusso all'interno del campo di moto, oppure forze esercitate dal fluido sulle pareti, le quali generano una reazione uguale e contraria secondo il principio di azione e reazione.
Queste forze sono fondamentali per mantenere il sistema in equilibrio rispetto a un sistema di riferimento inerziale. Ad esempio, nel caso di una parete vincolata a una struttura, le forze esercitate dal fluido generano reazioni che garantiscono la stabilità del sistema. È importante distinguere tra forze **esterne**, che agiscono sul volume di controllo dall’ambiente circostante, e forze **interne**, che risultano dalla distribuzione delle tensioni all'interno del fluido.
### Applicazioni dell'equazione del moto
L'equazione del moto viene applicata in due casi specifici:
1. **Stima delle forze esercitate dal fluido sulla struttura circostante.**
2. **Utilizzo del bilancio della quantità di moto per determinare la distribuzione tridimensionale di velocità, pressione e sforzi nel fluido.**
Quest’ultimo caso è particolarmente complesso poiché implica la risoluzione delle equazioni di Navier-Stokes, che descrivono il moto dei fluidi in funzione della velocità e delle forze agenti.
#### Proiezione dell'equazione del moto sugli assi coordinati
Poiché l'equazione del moto coinvolge grandezze vettoriali, come la quantità di moto e le forze, la sua formulazione generale può risultare difficile da trattare direttamente. Per questo motivo, si preferisce **proiettare l’equazione sugli assi coordinati**, semplificando il problema:
- In molti casi, non è necessario considerare tutte e tre le componenti del vettore velocità e delle forze.
- Se il sistema presenta simmetrie particolari, può essere sufficiente analizzare la proiezione su uno o due assi.
Questo approccio permette di semplificare i calcoli e focalizzarsi sulle componenti effettivamente rilevanti.
#### Identificazione del sistema di riferimento e del volume di controllo
Affinché l'analisi sia efficace, è fondamentale definire correttamente il volume di controllo e il sistema di riferimento:
1. **Scelta del volume di controllo**: Deve essere selezionato in modo che almeno una delle superfici di ingresso o uscita del fluido sia **ortogonale o parallela a uno degli assi coordinati**.
2. **Definizione del sistema di assi coordinati**: Si sceglie un sistema di riferimento che semplifichi il problema, garantendo che almeno una componente del vettore velocità sia **allineata con un asse**. Questo riduce il numero di equazioni da risolvere e semplifica l’analisi.
### Calcolo della forza totale
Una volta identificato il volume di controllo e il sistema di riferimento, si passa alla scrittura dell'equazione del moto. Il primo passo è calcolare la **forza totale** agente sul sistema, che può essere espressa come: $$\sum \mathbf{F} = \frac{D}{Dt} \int_{V} \rho \mathbf{v} dV + \int_{S} \rho \mathbf{v}(\mathbf{v} \cdot \mathbf{n})dS$$Dove:
- $\sum F$ è la somma delle forze agenti sul volume di controllo
- Il primo termine rappresenta la variazione temporale della quantità di moto all'interno del volume di controllo
- Il secondo termine descrive il flusso netto di quantità di moto attraverso la superficie di controllo. 
Attraverso l’integrazione di questi contributi si può determinare l’effetto complessivo delle forze e la loro distribuzione nel sistema analizzato.
### Determinazione della forza totale e delle sue componenti
Per determinare la **forza totale** che agisce sul nostro sistema, seguiamo un processo ben definito.
1. **Calcolo della Forza Totale**  
    Una volta ottenuta la forza totale che agisce sul fluido, possiamo scomporla nei suoi contributi fondamentali:
    - **Forze di pressione**
    - **Forze di campo**
    - **Altri contributi specifici del problema**
    Sottraendo questi contributi dalla forza totale, si ottiene la **forza di reazione**. Questa forza rappresenta, ad esempio, la spinta che una parete deve esercitare per mantenere il fluido all'interno di un certo dominio o per deviarne il percorso.
2. **Ipotesi Semplificative**  
    In questa parte dell’analisi, assumiamo un modello in cui possiamo **trascurare le forze legate all'attrito** (viscosità). Questo ci permette di focalizzarci esclusivamente su pressione e forze di campo, facilitando il calcolo della **forza risultante**.
3. **Strategia Risolutiva**  
    Una volta determinata la forza risultante, possiamo risolvere il problema **proiettando tutte le componenti di velocità e forza sugli assi coordinati**. Questo approccio è essenziale per semplificare l'analisi e ottenere risultati chiari.
#### Caso semplificato: fluido in moto unidimensionale
Per chiarire il procedimento, consideriamo un **caso semplificato** in cui il fluido scorre attraverso un condotto con una sezione di ingresso e una di uscita. Supponiamo inoltre che:
- L’area della sezione di ingresso e quella di uscita siano differenti.
- Il sistema sia delimitato da **due sole superfici** attraverso cui avviene lo scambio di quantità di moto e materia.
- Il flusso sia **unidimensionale**, ovvero la velocità con cui il fluido entra è parallela a quella con cui esce.
Questa scelta semplifica l’analisi, riducendola a un problema **lungo un solo asse**. Supponiamo che questo asse sia **l'asse X**, lungo il quale avviene il moto del fluido.
#### Bilancio della quantità di moto
A questo punto possiamo formulare il **bilancio della quantità di moto**, che tiene conto di:
1. **Forze agenti sul sistema**
2. **Flusso netto di quantità di moto attraverso il volume di controllo**
Nel caso specifico, se consideriamo un **sistema in regime stazionario**, il termine di **accumulo** della quantità di moto sarà **nullo**. Questo significa che dobbiamo concentrarci unicamente sul **flusso netto di quantità di moto** che attraversa il dominio di controllo.
Poiché il moto è lungo un solo asse, la quantità di moto avrà **una sola componente significativa**, ovvero quella lungo l’asse X.
#### Equazione di moto e risoluzione
L’equazione del moto, nella sua forma originale, esprime il bilancio tra forze e variazioni della quantità di moto nel sistema. In particolare, possiamo scrivere: $$\sum F = \dot{m} \cdot (V_{\text{uscita}} - V_{\text{ingresso}})$$Dove:
- $\sum F$ è la somma delle forze agenti sul sistema
- $\dot{ m}$ è la portata massica del fluido
- $V_{ingresso}$ e $V_{uscita}$ sono le velocità del fluido nelle sezioni in ingresso e uscita.
Dal punto di vista pratico, la forza totale sarà determinata calcolando il **contributo delle forze di pressione** e delle **forze di campo**, valutando il loro effetto sulla quantità di moto del fluido.
Una volta identificati questi elementi, sarà possibile risolvere il problema e determinare la forza esercitata dal fluido sul sistema o viceversa.
##### Risoluzione dell'equazione di moto
La portata massica con cui il fluido entra nel sistema è data dall’espressione: $$\dot{m_{1}} = \rho_{1}A_{1}v_{1}$$Dove:
- $\rho_{1}$ è la densità del fluido nella sezione in ingresso
- $A_{1}$ è l'area della sezione trasversale di ingresso
- $v_{1}$ è la velocità del fluido nella stessa sezione
Dato che stiamo considerando solo la componente lungo l’asse $x$, la quantità di moto associata alla portata massima in ingresso è semplicemente il prodotto tra la portata massica stessa e la velocità lungo $x$.
Per determinare la quantità di moto trasportata dal fluido all’uscita del volume di controllo, consideriamo la sezione di uscita. Analogamente, la quantità di moto sarà data da: $$\dot{m_{2}}v_{2} = \rho_{2}A_{2}v_{2}v_{2}$$Dove i pedici "2" indicano le grandezze corrispondenti alla sezione di uscita.
A questo punto, il **flusso netto di quantità di moto** attraverso il volume di controllo è dato dalla differenza tra la quantità di moto uscente e quella entrante: $$F_{x} = \dot{m}_{2}v_{2} - \dot{m}_{1}v_{1}$$Se ipotizziamo che il fluido sia incomprimibile, la densità rimane costante in tutto il dominio, quindi: $$\dot{m}_{1} = \dot{m}_{2} = \dot{m}$$La forza risultante lungo l'asse $x$ sarà: $$F_{x} = \dot{m}(v_{2}-v_{1})$$Dove $\dot{m} = \rho Av$ è la portata massica costante per la conservazione di materia
#### Calcolo della forza totale
Dopo aver determinato la componente della forza lungo $x$, possiamo generalizzare il problema includendo una componente lungo $y$ (se presente). 
La **forza totale** sarà quindi data dal modulo del vettore forza: $$F = \sqrt{ F_{x}^2 + F_{y}^2 }$$mentre la **direzione** della forza rispetto all'asse $x$ si ottiene tramite l'angolo $\theta$: $$\theta = \tan^{-1}\left( \frac{F_{y}}{F_{x}} \right)$$Questa direzione rappresenta l'orientamento spaziale della forza risultante.
- Se il modulo della forza risulta positivo, significa che il fluido è accelerato nella direzione prevista.
- Se invece il valore è negativo, significa che la forza agisce in direzione opposta rispetto all’ipotesi iniziale.
Con questa impostazione, possiamo ora applicare queste equazioni a casi concreti e procedere con la risoluzione di problemi pratici.
#### Determinazione della forza di reazione
Dopo aver determinato la forza totale esercitata sul fluido, ci poniamo ora il problema di stimare la **forza di reazione**. Prima di affrontare il caso generale, analizziamo un caso più semplice per comprendere meglio il concetto e confermare che il nostro ragionamento sia corretto.
L'obiettivo è verificare che sia la forza che la quantità di moto siano coerenti con il sistema analizzato. La forza totale può essere espressa attraverso la portata massica e la variazione del vettore velocità tra ingresso e uscita del volume di controllo. In ambito vettoriale, questa relazione si esprime come: $$\mathbf{F} = \dot{m}(\mathbf{v}_{2}-\mathbf{v}_{1})$$Dove:
- $\dot{m}$ è la portata massica
- $\mathbf{v}_{1}$ e $\mathbf{v}_{2}$ sono rispettivamente i vettori velocità in ingresso e uscita.
Tuttavia, il nostro obiettivo è isolare la **forza di reazione**, ossia la forza che il sistema esercita in risposta al fluido. Per farlo, dobbiamo considerare che la forza totale è il risultato di tre contributi principali:
1. **Forze di pressione**
2. **Forze di taglio (attrito viscoso)**
3. **Forza di reazione**
La forza di reazione sarà quindi data dalla differenza tra la forza totale e le altre due componenti: $$\mathbf{F}_{\text{reazione}} = \mathbf{F}_{\text{totale}} - (\mathbf{F}_{\text{pressione}} + \mathbf{F}_{\text{taglio}})$$
#### Analisi di un caso semplificato
Per facilitare il calcolo, consideriamo un caso particolare in cui il volume di controllo sia scelto in modo che:
- La **superficie di ingresso** sia ortogonale a uno degli assi coordinati (ad esempio, l'asse $x$).
- La velocità del fluido in ingresso sia parallela a un altro asse coordinato (ad esempio, l'asse $y$).
Questa scelta semplifica la struttura delle equazioni, consentendoci di ricavare la forza totale più agevolmente.
Definiamo il volume di controllo in modo che il fluido attraversi le superfici in modo ben definito. La velocità di ingresso è quindi diretta lungo un solo asse, riducendo il problema a una sola componente significativa della velocità.
Con questa ipotesi, la forza totale lungo l'asse $x$ è data da: $$F_{x} = \dot{m}(v_{2x}-v_{1x})$$Dove:
- $v_{2x}$ è la componente lungo $x$ della velocità in uscita
- $v_{1x}$ è al componente lungo $x$ della velocità in ingresso
Rispetto al caso generale, qui la velocità di ingresso ha **un’unica componente lungo un asse** (ad esempio, lungo $y$) quindi il calcolo della forza lungo $x$ si semplifica. 
Se consideriamo anche la componente lungo $y$, possiamo esprimere la forza totale come: $$\mathbf{F} = \dot{m}\big((v_{2x}-v_{1x})\hat{i}+(v_{2y}-v_{1y})\hat{j}\big)$$Dove $\hat{i}$ e $\hat{j}$ sono i versori lungo gli assi $x$ e $y$.
A questo punto, dobbiamo calcolare la forza di reazione. Per farlo, partiamo dalla forza totale e sottraiamo le componenti dovute alla pressione e alle forze di campo.
#### Calcolo della forza di pressione
È importante non confondersi nella stima della forza di pressione. La forza di pressione si calcola considerando la differenza tra:
- la forza esercitata dalla pressione sul fluido nella sezione di ingresso (sezione 1),
- la forza esercitata dal fluido esterno sulla sezione di uscita (sezione 2).
La pressione nella sezione 1 agisce sul fluido e lo spinge verso l’interno del volume di controllo, mentre nella sezione 2 il fluido esterno cerca di opporsi al suo movimento verso l’uscita.
Matematicamente, la forza di pressione su una sezione si calcola come il prodotto tra: $$F_{p} = P \cdot A$$Dove $P$ è la pressione sulla sezione e $A$ è l'area della superficie su cui la pressione agisce
##### Componente lungo l'asse X
- La forza di pressione sulla sezione 1 è diretta ortogonalmente alla superficie di ingresso e ha un’unica componente lungo l’asse X.
- La forza di pressione sulla sezione 2 è invece diretta in senso opposto rispetto alla direzione del flusso.
Non bisogna confondere il verso della velocità con il verso della forza di pressione:
- La velocità indica il moto del fluido,
- La forza di pressione indica l’azione della pressione sulla superficie.
Per determinare la componente lungo X della forza di pressione sulla sezione 2, è necessario considerare l'angolo che forma rispetto all’asse X.
##### Forza di campo
Se il fluido è soggetto a una forza di campo, come la gravità, questa può avere una componente lungo X. Tuttavia, nel nostro caso, la forza di gravità agisce ortogonalmente al piano di riferimento e non ha alcuna componente lungo X. Quindi possiamo escluderla dal calcolo.
##### Forza di reazione
Ora possiamo determinare la forza di reazione: $$F_{r} = F_{\text{totale}} - F_{\text{pressione}}-F_{\text{campo}}$$Dove:
- $F_{\text{totale}}$ è la forza già calcolata in precedenza
- $F_{\text{pressione}}$ è la somma delle forze di pressione sulle sezioni 1 e 2
- $F_{\text{campo}}$ è nulla nel nostro caso
Sostituendo i valori numerici, otteniamo: $$F_{r} = \dot{m}(v_{2x} -v_{1x}) - (P_{1}A_{1} - P_{2}A_{2}\cos \theta)$$Dove:
- $\dot{m}$ è la portata massica
- $v_{1x}$ e $v_{2x}$ sono le componenti lungo $X$ della velocità di ingresso e uscita
- $P_{1}$ e $P_{2}$ sono le pressioni nelle sezioni 1 e 2
- $A_{1}$ e $A_{2}$ sono le aree delle sezioni
- $\theta$ è l'angolo tra la superficie e l'asse X
Se necessario, possiamo calcolare il modulo della forza di reazione con la formula: $$|F_{r}| = \sqrt{ F_{r_{x}}^2 + F_{r_{y}}^2 }$$e determinare la derivazione con:$$\theta_{r} = \tan^{-1}\left( \frac{F_{r_{y}}}{F_{r_{x}}} \right)$$Infine, per ottenere la forza esercitata dal fluido sull’ambiente, basta considerare un vettore di pari intensità ma con direzione opposta a $F_{r}$
È importante assicurarsi che tutti abbiano compreso il concetto. Un punto che può generare confusione riguarda il modo in cui si stimano i contributi della quantità di moto nel sistema. In particolare, bisogna distinguere tra:
- **Il contributo del flusso di quantità di moto** tra ingresso e uscita, che si analizza attraverso l’equazione del moto.
- **L’effetto delle forze di pressione** sul fluido che scorre all’interno del sistema.
#### Analisi del moto e delle forze in un fluido viscoso
Abbiamo discusso il comportamento della velocità del fluido in un condotto e come questa si distribuisce radialmente all'interno della sezione. Quando il fluido scorre in modo lineare, le particelle si muovono parallelamente senza mescolarsi. Tuttavia, aumentando la velocità, si innescano fluttuazioni che portano a una maggiore miscelazione trasversale.
A un certo punto, il tracciante si distribuisce uniformemente nella sezione trasversale del condotto, indicando una transizione da un flusso laminare a uno turbolento. Questo fenomeno è strettamente legato al numero di Reynolds, che rappresenta il rapporto tra le forze inerziali e quelle viscose.
#### Equazione del moto e forze agenti
Scriviamo ora l’equazione del moto per il fluido in esame. Immaginiamo di prendere un elemento cilindrico di fluido con asse coincidente con quello del condotto. Le forze agenti su questo elemento sono:
1. **Forza di pressione**: dovuta alla differenza di pressione tra l’ingresso e l’uscita del condotto.
2. **Forza viscosa**: dovuta alla resistenza esercitata dal fluido sulle pareti del condotto.
Se il fluido è viscoso, è necessario applicare una differenza di pressione per mantenere il moto, poiché parte dell'energia viene dissipata a causa della viscosità. L'attrito interno tra le particelle di fluido genera sforzi di taglio, che sono massimi in prossimità della parete e nulli lungo l’asse del condotto.
#### Distribuzione degli sforzi viscosi
Gli sforzi viscosi, indicati con $\tau$, si esercitano principalmente sulla superficie esterna dell’elemento cilindrico di fluido. Il valore massimo di τ si riscontra sulle pareti del condotto, dove il fluido è costretto a fermarsi a causa dell’aderenza alla parete (condizione di non scivolamento).
L'equazione che descrive questo fenomeno mostra che, per vincere la resistenza viscosa, è necessaria un'adeguata differenza di pressione lungo il condotto. Questo concetto è fondamentale nell’analisi dei fluidi in moto, in particolare quando si considera il passaggio da un regime laminare a uno turbolento.
#### Analisi della relazione tra sforzo di taglio e gradiente di velocità
Abbiamo ottenuto un primo risultato applicando l’equazione del moto. Ora procediamo con l’analisi della variazione della velocità nel fluido, considerando la relazione tra sforzo di taglio e gradiente di velocità. Questa relazione è espressa dall’**equazione costitutiva del fluido**, che descrive come lo sforzo di taglio $\tau$ dipende dalla variazione spaziale della velocità. 
#### Esplicitazione della relazione tra sforzo di taglio e gradiente di velocità
Il gradiente di velocità rappresenta la variazione spaziale della velocità e, nel nostro caso, si manifesta solo in funzione di una variabile (la coordinata radiale $r$). Perciò, la derivata è totale.
Dalla legge della viscosità di Newton, sappiamo che lo sforzo di taglio è proporzionale al gradiente di velocità secondo la relazione: $$\tau = -\mu\frac{ dV}{dr}$$Dove $\mu$ è la viscosità dinamica del fluido. Questa equazione stabilisce che il fluido oppone resistenza al moto attraverso una forza viscosa proporzionale alla variazione di velocità nello spazio.
##### Applicazione dell'equazione del moto
Inseriamo questa relazione nell’equazione del moto per un fluido in regime stazionario, ottenendo: $$\frac{d\tau}{dr} = -\rho g$$Dove $\rho$ è la densità del fluido e $g$ è l'accelerazione gravitazionale (se presente). Integrando questa equazione, otteniamo un’espressione generale dello sforzo di taglio.
A questo punto, dobbiamo assegnare **una condizione al contorno** per determinare la distribuzione di velocità.
##### Condizioni al contorno sulla parete
Una delle condizioni fondamentali nei problemi di fluido viscoso è il **vincolo di aderenza alla parete**, secondo cui la velocità del fluido in contatto con una superficie solida è uguale a quella della superficie stessa. Se la parete è ferma, allora la velocità del fluido sulla parete è: $$V_{\text{parete}} = 0$$
Questo significa che il fluido aderisce alla parete e non può scorrere su di essa. Questo principio è alla base della formazione dello strato limite viscoso, una regione in cui la velocità varia rapidamente dalla parete fino alla zona in cui il flusso si stabilizza.

> **NB. La lezione finisce qua, però sono sicuro ci sia molto altro da dire visto i modi di fare di catanegro, quindi c'è bisogno di collegare gli appunti da qualche parte. Probabilmente è dovuto a quel ricchione che ha fatto lezione a distanza, e, dato lo scarso audio, una trascrizione fallace**

