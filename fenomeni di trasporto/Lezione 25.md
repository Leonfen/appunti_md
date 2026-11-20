# Soluti e colloidi
Quando parliamo di trasporto di _soluti_, intendiamo il movimento di sostanze disciolte. È importante distinguere tra _sostanze realmente disciolte_ e _colloidi_. Ad esempio, le **proteine** sono al limite tra queste due categorie: non sono propriamente disciolte, ma formano **sistemi colloidali**.
Facciamo qualche esempio per chiarire: il **glucosio** è un soluto classico, completamente disciolto, idrofilico e facilmente misurabile, ad esempio nella curva di carico glicemico. Anche **l’ossigeno**, sebbene sia idrofobico, ha una componente disciolta nel plasma, seppur minima.
Al contrario, il **fibrinogeno** è un esempio di colloide: si tratta di una proteina molto grande, con struttura conformazionale complessa (anche **quaternaria**, come nel caso dell’emoglobina), in grado di intrappolare acqua all'interno delle sue anse strutturali. Quest’acqua, pur presente, **non è liberamente disponibile**, e ciò la distingue dalla vera soluzione.
## Esempi Culinaro-Didattici: emulsioni e soluzioni
Un esempio utile per capire queste differenze è quello della **besciamella** o della **maionese**. In questi casi non parliamo di soluzioni, ma di **emulsioni**, in cui coesistono due fasi (ad esempio, acqua e grassi). Non si tratta né di soluti né di colloidi propriamente detti, ma rappresentano un _controesempio utile_.
Diverso è il caso dello **zucchero nel caffè**, che si scioglie completamente. Tuttavia, se al posto dello zucchero usiamo il **miele**, la dissoluzione è meno agevole a causa della maggiore complessità molecolare. Le **molecole più piccole** come il glucosio si sciolgono facilmente perché l’acqua può circondarle rapidamente. Le **molecole più grandi** (ad esempio polisaccaridi) pur essendo idrofile, pongono ostacoli maggiori all’interazione con l’acqua, rendendo più difficile la penetrazione all'interno della loro struttura.
## Disponibilità dell'acqua nei sistemi complessi
Quando si lavora con **enzimi** o altre proteine in soluzione, l’acqua interagisce con la loro superficie e penetra solo parzialmente nelle loro pieghe strutturali. L’acqua che resta **intrappolata nelle anse** della proteina **non è immediatamente disponibile** per le reazioni chimiche o per il trasporto.
Questo è evidente, ad esempio, in un'analisi **calorimetrica** di sistemi porosi: non tutta l’acqua presente nel sistema ha la stessa disponibilità energetica. L’acqua che penetra nei **pori più piccoli** resta bloccata e presenta proprietà diverse da quella che rimane libera nella fase esterna.
# Meccanismi di trasporto: diffusione e convezione
Finora ci siamo concentrati sul trasporto di un singolo soluto disciolto in una fase fluida. Abbiamo identificato due meccanismi fondamentali:
1. **Trasporto per diffusione**, che avviene a causa di un gradiente di concentrazione, secondo la legge di Fick: $J_{\text{diff}} = -D \frac{dC}{dx}$
   Dove $J_{\text{diff}}$ è il flusso diffusivo, $D$ il coefficiente di diffusione, e $\frac{dC}{dx}$ il gradiente di concentrazione
2. **Trasporto per convezione**, che dipende dal movimento del fluido e si esprime come: $$J_{\text{conv}} = v \cdot C$$
   Dove $v$ è la velocità del fluido e $C$ la concentrazione del soluto
## Rappresentazione dei sistemi di trasporto
Nel descrivere questi fenomeni, abbiamo usato **simboli e modelli** diversi per rappresentare il comportamento del sistema. È importante comprendere che la **forma del contenitore fisico** (ad esempio un tubo) resta invariata; ciò che cambia è il comportamento del flusso al suo interno.
Ad esempio, un tubo può essere modellato:
- come un **dispositivo a flusso a pistone**, se il fluido si muove ordinatamente;
- oppure come un **CSTR (Continuous Stirred Tank Reactor)**, se il contenuto è completamente miscelato.
### Casi limite e implicazioni operative
Per capire meglio queste configurazioni, analizziamo i **casi limite**. Un sistema si comporta come un dispositivo a **flusso a pistone** quando la distribuzione della materia lungo il tubo è ordinata. Questo può avvenire **sia in presenza sia in assenza di reazioni chimiche**. L’eventuale reazione serve soltanto a mettere in evidenza **le modalità di distribuzione del soluto**, non a modificarle.
Nel caso del **CSTR**, invece, si assume che il soluto sia **perfettamente miscelato** nel volume disponibile. La scelta del modello influisce profondamente sulla descrizione matematica e sulla previsione dei tempi di permanenza, concentrazioni e conversioni nel sistema.
### Dinamica del trasporto e modelli di stato
Quando si analizzano i fenomeni di trasporto, una delle prime distinzioni da fare riguarda il tipo di modello da utilizzare: **stazionario** o **transitorio**. L’adozione di un modello transitorio implica una trattazione matematica più complessa, che spesso viene evitata quando si può approssimare il sistema come stazionario. In ogni caso, i problemi che si affrontano sono fondamentalmente gli stessi: come avviene il trasporto della materia all'interno di un sistema?
### Flusso a pistone: condizioni e significato
Un sistema si comporta come un **dispositivo a flusso a pistone** quando il fluido si muove **in modo ordinato e uniforme** all'interno di un condotto. In altre parole, la velocità del fluido lungo la direzione principale del tubo deve essere **costante** in tutta la sezione.
Per ottenere ciò, è necessario che il **profilo di velocità sia uniforme**, condizione tipicamente associata a un **regime turbolento**, non laminare. Nel regime turbolento, la **miscelazione trasversale**, cioè su sezioni ortogonali all'asse del tubo, è elevata, il che consente al fluido di assumere un profilo piatto, essenziale per un flusso a pistone ideale.
#### Tecniche per ottenere un flusso uniforme
Due sono le strategie principali per ottenere una buona uniformità del profilo di velocità:
1. **Aumentare la velocità del fluido**, incrementando il numero di Reynolds per indurre turbolenza;
2. **Utilizzare dispositivi di miscelazione passiva**, come **promotori di turbolenza** o **miscelatori statici**.
Un esempio pratico è l'inserimento di **reti o maglie metalliche** all'interno del tubo. Quando il fluido incontra questi ostacoli, non può attraversarli direttamente, ma deve **deviare** attorno agli elementi della rete. Questo comporta una **perturbazione delle traiettorie** e quindi un **rimescolamento** degli elementi fluidi.
#### Meccanismo di miscelazione attraverso ostacoli
Consideriamo il caso in cui il fluido attraversa una **rete fitta** posta perpendicolarmente alla direzione di moto. Gli **elementi fluidi**, quando impattano contro i **cilindretti** della rete (che costituiscono le sue maglie), sono costretti a deviare. Se le maglie sono sufficientemente piccole, queste deviazioni fanno sì che gli elementi fluidi si **incrocino e si mescolino** tra loro.
Questo processo genera un **rimescolamento su sezioni ortogonali** all’asse del tubo, migliorando l’uniformità del profilo di concentrazione e di velocità. Questo effetto è stato osservato sperimentalmente anche tramite traccianti visivi, e dipende da due fattori:
- La **velocità del fluido**;
- La **distanza tra gli elementi solidi** della rete.
#### Miscelatori statici: principio di funzionamento
I **miscelatori statici** sono dispositivi passivi che permettono di ottenere una **miscelazione trasversale** senza l’uso di energia meccanica esterna. L’idea è che lungo il cammino del fluido, le **interazioni tra flusso e ostacoli** (come le maglie della rete) forzino una **redistribuzione del fluido stesso**.
Se queste strutture sono disposte in modo adeguato, si può ottenere una **miscelazione efficace** su ogni sezione trasversale del tubo, e quindi avvicinarsi al comportamento ideale del flusso a pistone.
#### Geometria del tubo e comportamento medio
Un altro fattore importante che influisce sul comportamento del flusso è la **geometria del tubo**. In particolare, quando il **rapporto tra la lunghezza del tubo** $L$ **e il suo diametro** $D$ è molto grande (cioè $\frac{L}{D} \gg 1$), il sistema tende a comportarsi come un **flusso a pistone** su scala media. Questo significa che lungo la direzione principale del tubo, la distribuzione del soluto segue un avanzamento coerente e ordinato.
##### Condizione per un sistema completamente miscelato
All’estremo opposto del flusso a pistone troviamo il **CSTR (Continuous Stirred Tank Reactor)**, in cui il contenuto è **completamente miscelato**. In un CSTR ideale, la miscelazione avviene **non solo su sezioni trasversali**, ma anche **lungo l’asse del tubo**, rendendo la concentrazione **uniforme in tutto il volume**.
Per ottenere una tale miscelazione completa, è necessario che il flusso entri nel sistema in modo da **distribuirsi immediatamente e uniformemente**, cosa che non sempre accade in un semplice tubo.
#### Esempio pratico: distribuzione del flusso domestico
Un’analogia utile è quella dell’acqua che scorre dal rubinetto nel lavandino. Se l’acqua cade direttamente sopra lo scarico, viene evacuata subito senza miscelarsi con il resto del fluido presente. Se invece la si versa in un altro punto, può distribuirsi più uniformemente. Usando un **tracciante colorato**, come un colorante alimentare, è possibile visualizzare questo comportamento: a seconda di dove viene introdotto il fluido, si osservano **diversi percorsi e diversi gradi di miscelazione**.
### Distribuzione del flusso in recipiente: esempio del lavandino
Immaginiamo un lavandino con il rubinetto posizionato in modo fisso sopra lo scarico. In questo caso, l'acqua che fuoriesce segue un percorso diretto verso lo scarico, senza mescolarsi con il fluido presente nel resto del lavabo. Tuttavia, se il rubinetto è dotato di un tubo flessibile, possiamo indirizzare il getto in zone diverse del lavabo. In tal modo, si genera un flusso che coinvolge una porzione più ampia del fluido già presente, inducendo **un rimescolamento di natura fluidodinamica**.
Questo esempio suggerisce che la **geometria del recipiente**, la **posizione dell’ingresso del fluido** e la **portata del flusso** sono tutti fattori determinanti nella **configurazione del moto** e nella **miscelazione** del contenuto.
#### Sistema chiuso e condizioni impermeabili
In tutti i casi che stiamo considerando, il trasporto avviene **interamente nel seno della fase fluida**. Le pareti del recipiente, infatti, sono **impermeabili alla materia**. Questo significa che non c'è scambio di massa con l’ambiente esterno attraverso le superfici solide, e quindi l’intero fenomeno è confinato all’interno del fluido.
#### Casi limite nei meccanismi di trasporto
Nelle lezioni precedenti, abbiamo trattato i due **casi limite** dei meccanismi di trasporto:
1. **Flusso a pistone** (o PFR, Plug Flow Reactor): dove il fluido si muove ordinatamente, senza miscelazione assiale.
2. **Sistema completamente miscelato** (o CSTR, Continuous Stirred Tank Reactor): dove la concentrazione del soluto è uniforme in tutto il volume.
Tuttavia, nella realtà, i sistemi raramente si comportano in modo perfettamente conforme a uno di questi due modelli. Nella maggior parte dei casi ci troviamo in **situazioni intermedie**, dove il trasporto avviene sia per **convezione** sia per **diffusione**.
### Flusso totale: somma di convezione e diffusione
In una situazione intermedia, il flusso netto di una specie chimica in un tubo è descritto dalla **somma di due contributi**:
- Il **flusso convettivo**, legato al movimento netto della massa;
- Il **flusso diffusivo**, dovuto alla presenza di un **gradiente di concentrazione**.
La **formula complessiva del flusso** $J$ lungo la direzione assiale (per esempio lungo l'asse z) sarà: $$J(z) = v \cdot C(z) - D \cdot \frac{dC(z)}{dz}$$Dove:
- $v$ è la velocità del fluido
- $C(z)$ è la concentrazione del soluto lungo l'asse z
- $D$ è coefficiente di diffusione
Il primo termine rappresenta il **trasporto convettivo**, il secondo il **trasporto diffusivo**.
### Esempio: reattore PFR con reazione del primo ordine
Supponiamo ora che il fluido scorra in un tubo dove avviene una **reazione chimica del primo ordine**. In condizioni stazionarie, la **concentrazione del reagente** $C(z)$ lungo l'asse del tubo **diminuisce esponenzialmente**: $$C(z) = C_{0} \cdot e^{-kz/v}$$Dove:
- $C_{0}$ è la concentrazione all'ingresso
- $k$ è la costante cinetica della reazione
- $v$ la velocità del fluido
Nel modello PFR classico, **non si tiene conto** della diffusione lungo l’asse. Tuttavia, la presenza di un **gradiente assiale di concentrazione** rende verosimile l’insorgenza di **un flusso diffusivo**, anche se il modello idealizzato lo trascura.
### Direzione dei flussi convettivo e diffusivo
Nel sistema che stiamo considerando, entrambi i meccanismi di trasporto (convezione e diffusione) **agiscono nella stessa direzione**, ossia **dall'ingresso verso l'uscita del reattore**, che convenzionalmente corrisponde al **verso positivo dell'asse z**.
- Il **flusso convettivo** porta la materia dal punto di ingresso a quello di uscita.
- Il **flusso diffusivo**, indotto da un **gradiente di concentrazione decrescente**, agisce anch’esso nella direzione di z, ossia da zone a **concentrazione maggiore** verso zone a **concentrazione minore**.
Quindi, **entrambi i contributi si sommano**, determinando un **flusso complessivo superiore** rispetto al solo flusso convettivo: $$J_{\text{tot}} = J_{\text{conv}} + J_{\text{diff}}$$In conclusione, nei sistemi reali è fondamentale considerare **l’interazione tra diffusione e convezione**. La presenza di un **gradiente assiale di concentrazione**, unita a un **flusso convettivo significativo**, implica che il trasporto della materia avvenga attraverso **una combinazione dinamica** di entrambi i meccanismi.
Questa comprensione è essenziale per modellare con precisione i fenomeni di trasporto in reattori, organi biologici o dispositivi ingegneristici, e per prevedere correttamente le **distribuzioni di concentrazione** e le **prestazioni del sistema**.
#### Trasporto di una specie prodotta: inversione del gradiente
Consideriamo ora il caso opposto rispetto a un soluto reagente: una **specie prodotta** nel corso della reazione. Se essa **entra a concentrazione bassa e aumenta** man mano che ci si sposta lungo il reattore, il **gradiente di concentrazione** ha segno positivo. In questo caso, il **flusso diffusivo** si oppone al **flusso convettivo**. Il risultato è che il contributo netto del trasporto di materia sarà **inferiore** rispetto a quanto si avrebbe nel solo caso convettivo.
#### Negligenza del termine diffusivo nel modello PFR
Nel **modello PFR (Plug Flow Reactor)**, è comune **trascurare il contributo diffusivo** anche se esiste un gradiente di concentrazione lungo l’asse del tubo. Tuttavia, questo solleva una domanda importante: **quando è legittimo trascurare la diffusione e quando no?**
La risposta richiede un’analisi quantitativa: dobbiamo confrontare **l’entità della velocità di trasporto per diffusione** con **quella per convezione**, e capire se uno dei due termini ha un impatto trascurabile rispetto all’altro.
### Equazione generale di bilancio di materia
Per fare ciò, partiamo dalla **forma generale dell’equazione di bilancio della materia** per una specie chimica, che può essere un reagente o un prodotto, trasportata sia per **diffusione** sia per **convezione**, ed eventualmente coinvolta in una **reazione chimica**.
In forma completa e dimensionale, l’equazione è: $$\frac{\partial C}{\partial t} = -\nabla \cdot \vec{J} + R(C)$$Dove:
- $\frac{\partial C}{\partial t}$ è il **termine di accumulo** della specie nel volume di controllo
- $\vec{J}$ è il **flusso totale di massa**, somma dei contributi diffusivo e convettivo
- $R(C)$ è il **termine di reazione**, positivo se la specie è prodotta, negativo se consumata
#### Espressione del flusso totale: diffusione + convezione
Il flusso totale può essere scritto come: $$\vec{J} = - D \nabla C + \vec{v}C$$Dove:
- $-D\nabla C$ è il **flusso diffusivo** (legge di Fick)
- $\vec{v}C$ è il **flusso convettivo**
Sostituendo nella precedente equazione di bilancio, otteniamo: $$\frac{\partial C}{\partial t} = D \nabla^2 C - \vec{v} \cdot \nabla C + R(C)$$
- Il **termine di accumulo** $\frac{\partial C}{\partial t}$ rappresenta la variazione della quantità di materia all'interno del sistema: **quanta materia si accumula nel tempo**
- Il **termine di reazione** $R(C)$ rappresenta la quantità di materia che viene **consumata o prodotta** dalla reazione
- I termini legati a $\vec{J}$ rappresentano la **differenza tra quanto entra ed esce** dal sistema attraverso i meccanismi di trasporto
Per comprendere meglio, immaginiamo il **portafoglio** di una persona:
- L'accumulo è la variazione del saldo.
- Il flusso convettivo è come qualcuno che **mette o toglie soldi manualmente**.
- Il flusso diffusivo è come **perdere soldi senza accorgersene**, lentamente, in funzione della quantità presente: più ne hai, più ne perdi.
#### Decomposizione del flusso netto
Il **flusso netto** attraverso il sistema può essere visto come la **somma dei contributi convettivo e diffusivo**. All'interno di un volume di controllo, l'equazione diventa: $$\text{Accumulo = Flusso netto per diffusione + Flusso netto per convezione + Reazione}$$In simboli: $$\frac{\partial C}{\partial t} = D \nabla^2 C - \vec{v} \cdot \nabla C + R(C)$$In regime **stazionario**, il termine di accumulo scompare: $$0 = D \nabla^2 C - \vec{v} \cdot \nabla C + R(C)$$
#### Confronto tra convezione e diffusione
Arrivati a questo punto, ci poniamo la domanda cruciale: **quando possiamo trascurare la diffusione?** Per rispondere, è necessario **confrontare** l'entità relativa dei due termini:
- Trasporto per diffusione: $D \nabla^2 C$
- Trasporto per convezione: $\vec{v}\cdot \nabla C$
Se il **termine convettivo è molto più grande** di quello diffusivo, allora è **lecito trascurare** la diffusione.
#### Come confrontare i termini: forma adimensionale
Per rendere il confronto più semplice e quantitativo, si introduce una **forma adimensionale** dell’equazione di bilancio. In particolare, si definisce il **numero di Péclet**: $$Pe = \frac{vL}{D}$$Dove:
- $v$ è la velocità caratteristica del flusso
- $L$ la lunghezza caratteristica del sistema
- $D$ il coefficiente di diffusione
Se $Pe \gg 1$, il trasporto convettivo domina e la diffusione può essere trascurata. Se $Pe \approx 1$ o minore, allora il **contributo diffusivo è significativo** e va tenuto in considerazione. 
#### Verifica della dominanza di un meccanismo di trasporto
Quando siamo in grado di scrivere correttamente un bilancio di materia, abbiamo già raggiunto un buon livello di comprensione. Ma per capire se in un sistema reale si può **trascurare uno dei due meccanismi di trasporto** — diffusione o convezione — dobbiamo **confrontare l'entità** relativa di ciascuno.
Se lavorassimo **in forma dimensionale**, questo confronto risulterebbe distorto a causa dell’influenza delle **unità di misura** e dei **valori assoluti** delle variabili. Per esempio, se le concentrazioni in gioco sono estremamente basse (nell’ordine di nanomoli), esse potrebbero **falsare** l’apparente peso del termine diffusivo rispetto a quello convettivo, facendo sembrare trascurabile un contributo che, in realtà, non lo è.
#### Problema del confronto dimensionale: effetto delle variabili
Un altro elemento che può influenzare il confronto è la lunghezza del sistema, ad esempio la coordinata spaziale z. Se essa compare **al quadrato** in uno dei termini, anche una **piccola variazione** può avere un **grande impatto** sull’ordine di grandezza del termine. Ciò rende poco affidabile un confronto diretto tra termini dimensionali.
#### Soluzione: scrittura in forma dimensionale
La soluzione a questo problema è **riscrivere l’equazione in forma adimensionale**. Questo processo, chiamato **adimensionalizzazione**, consiste nel **dividere ogni variabile** per una grandezza di riferimento del **suo stesso ordine di grandezza**, in modo che tutte le grandezze risultino comprese **tra 0 e 1**.
In questo modo
- Si eliminano le unità di misura,
- Si eliminano effetti artificiali dovuti a scale numeriche molto diverse,
- Si **evidenziano i parametri chiave** che governano il fenomeno.
#### Come scegliere le grandezze di riferimento
Per una corretta adimensionalizzazione, bisogna scegliere con attenzione i **valori di riferimento**. Ecco come:
- La **concentrazione** viene normalizzata rispetto al **valore massimo** che può assumere. Se si tratta di un reagente, il valore massimo è quello **all’ingresso**, indicato con $C_{0}$: $$C^* = \frac{C}{C_{0}}$$
- La **coordinata spaziale** $z$ viene normalizzata rispetto alla **lunghezza totale del reattore**, $L$: $$z^* = \frac{z}{L}$$
Sostituendo queste variabili nell’equazione originaria, otteniamo un’equazione **senza dimensioni**.
#### Forma adimensionale dell'equazione di bilancio
Supponiamo di partire dalla forma completa e dimensionale dell’equazione bilancio in regime stazionario, includendo convezione, diffusione e reazione del primo ordine: $$v \frac{dC}{dz} = D \frac{d^2C}{dz^2} -kC$$Dove:
- $v$ è la velocità del fluido
- $D$ il coefficiente di diffusione
- $k$ la costante cinetica
Sostituendo ora le variabili adimensionali: $$C = C_{0}C^*, \quad z = Lz^*$$e derivando rispetto a $z$, si ottiene: $$\frac{dC}{dz} = \frac{C_{0}}{L} \frac{dC^*}{dz^*}, \quad \frac{d^2C}{dz^2} = \frac{C_{0}}{L} \frac{d^2C^*}{dz^{*2}}$$
Sostituendo nella forma originale e semplificando $C_{0}$ (che è costante), otteniamo: $$v \cdot \frac{1}{L} \frac{dC^*}{dz^*} = D \cdot \frac{1}{L^2} \frac{d^2C^*}{dz^{*2}} - kC^*$$
#### Riorganizzazione in forma standard
Dividendo ogni termine per $\frac{v}{L}$, otteniamo una forma adimensionale con **gruppi numerici significativi**: $$\frac{dC^*}{dz^*} = \frac{D}{vL} \frac{d^2C^*}{dz^{*2}} -\frac{kL}{v}C^*$$Qui emergono due **numeri adimensionali chiave**:
- Il **reciproco del numero di Péclet**: $$\frac{D}{vL} = \frac{1}{\mathrm{Pe}}$$
- Il **numero di Damköhler**: $$\mathrm{Da} = \frac{kL}{v}$$
La versione finale diventa: $$\frac{dC^*}{dz^*} = \frac{1}{\mathrm{Pe}} \frac{d^2C^*}{dz^{*2}} -\mathrm{Da}\cdot C^*$$
#### Interpretazione dei gruppi adimensionali
Questa forma mostra chiaramente il **peso relativo** dei meccanismi di trasporto e reazione:
- $\text{Pe}$ confronta **convezione e diffusione**;
- $\text{Da}$ confronta **reazione e convezione**.
Una variazione della **velocità** $v$, ad esempio, **può essere compensata** da una variazione simultanea della **lunghezza** $L$, in modo che il prodotto $vL$ rimanga costante. In tal caso, il valore del numero di Péclet non cambia, e il comportamento del sistema resta **invariato**.
#### Importanza sperimentale dei gruppi adimensionali
Questo concetto ha **enorme rilevanza sperimentale**: le prestazioni di un reattore o di un dispositivo **non dipendono dai singoli parametri isolati**, ma **dai gruppi adimensionali** che ne risultano. Per esempio, in un'applicazione clinica come l’ECMO (Ossigenazione Extracorporea), un articolo potrebbe riportare che il sangue scorre a una certa velocità. Tuttavia, **raddoppiare la velocità** non garantisce automaticamente un miglioramento dell'efficienza, se **la lunghezza del dispositivo viene modificata in proporzione**.
L'adimensionalizzazione consente di:
- **Rendere universale l’equazione**, indipendentemente dal sistema specifico;
- **Confrontare il contributo relativo** dei vari meccanismi (diffusione, convezione, reazione);
- **Predire correttamente** il comportamento del sistema in scenari scalati o modificati.
In sintesi, la riscrittura in forma adimensionale **scarica sulle costanti adimensionali** il “peso” relativo dei fenomeni, permettendo di valutare **quando** un termine può essere trascurato e **quale meccanismo domina** nel trasporto della materia.
#### Confronto tra convezione e diffusione: ordini di grandezza
Nel passaggio alla **forma adimensionale** dell’equazione di bilancio, il **termine convettivo** (cioè il contributo legato al trasporto per movimento netto del fluido) risulta avere **ordine di grandezza 1**. Analogamente, anche la **derivata seconda della concentrazione** rispetto alla variabile spaziale, che rappresenta il **flusso netto diffusivo**, ha ordine di grandezza 1.
Tuttavia, il contributo effettivo del termine diffusivo viene **moltiplicato per un coefficiente adimensionale** che, nella maggior parte dei casi pratici, è **molto minore di 1**. Questo significa che, anche se la derivata ha un valore unitario, l’intero termine può risultare trascurabile rispetto al contributo convettivo.
#### Criterio di trascurabilità: numero di Péclet
Il parametro adimensionale che **quantifica questo confronto** è il **numero di Péclet**, definito come: $$\mathrm{Pe} = \frac{vL}{D}$$Dove:
- $v$ è la velocità media del fluido
- $L$ è la lunghezza caratteristica del sistema (es. tubo)
- $D$ è il coefficiente di diffusione molecolare
##### Interpretazione
- Se Pe $\ll 1$, la **diffusione domina** sul trasporto convettivo
- Se Pe $\gg 1$, la **convezione domina**, e la **diffusione può essere trascurata**.
Conoscendo Pe, è quindi possibile decidere **se descrivere il sistema come un PFR (Plug Flow Reactor)**, dove prevale la convezione, **o come un CSTR (Continuous Stirred Tank Reactor)**, in cui domina la miscelazione e la diffusione.
#### Tempo di Permanenza e numero di Damköhler
Durante la trattazione si introduce un altro parametro fondamentale: il **tempo di permanenza** o **hold-up time**, indicato con $\tau$, definito come: $$\tau = \frac{L}{v}$$Questo è il tempo medio che una particella di fluido impiega ad attraversare il sistema.
Si introduce poi il **numero di Damköhler**, indicato con $\text{Da}$, che confronta la velocità di reazione con quella di trasporto convettivo: $$Da = \frac{kL}{v} = k\tau$$Dove $k$ è la costante cinetica di una reazione del primo ordine

#### Diffusione molecolare: natura e origine
Finora abbiamo considerato due meccanismi di trasporto:
- **Convezione**, trasporto orientato legato al movimento macroscopico del fluido;
- **Diffusione**, trasporto **molecolare** legato alla mobilità intrinseca delle molecole.
##### Cosa significa trasporto molecolare
Nel caso della diffusione, il movimento delle molecole **non è orientato**. Ogni molecola ha la **stessa probabilità di muoversi in tutte le direzioni**. Tuttavia, a livello macroscopico, il trasporto avviene dalle **zone ad alta concentrazione verso quelle a bassa concentrazione**. Questo accade perché **nelle zone ad alta concentrazione ci sono più molecole**, e quindi la probabilità statistica che esse si spostino verso regioni meno affollate è maggiore.
### Diffusione promossa da campo di moto: non solo molecolare
Non tutti i tipi di diffusione sono **esclusivamente molecolari**. Esistono **meccanismi aggiuntivi** che generano trasporto anche in assenza di trasporto netto di massa, ma che **non dipendono** dalla mobilità molecolare.
#### Esempio: reti interposte nel flusso
Quando si interpongono **reti o ostacoli statici** lungo il percorso del fluido, si genera un **rimescolamento trasversale** degli elementi fluidi. Questo rimescolamento causa il trascinamento dei soluti da parte del fluido stesso, producendo un **trasporto trasversale** che, pur essendo formalmente simile alla diffusione, **non è di tipo molecolare**.
#### Diffusione indotta da profilo di moto: caso laminare
In un **flusso laminare**, il fluido si muove con un profilo **parabolico**: le particelle al centro del tubo si muovono più velocemente rispetto a quelle vicino alle pareti. Se il **profilo di concentrazione del soluto** segue anch'esso una distribuzione non uniforme (ad esempio parabolica), allora si può generare un **trasporto trasversale indotto dal campo di moto**.
Questa forma di trasporto non dipende dal moto casuale delle molecole, ma dalla loro **distribuzione iniziale** e dalla **geometria del campo di velocità**. Anche in questo caso, si tratta di un **effetto di diffusione apparente**, non molecolare, che può essere comunque modellato con un’equazione del tipo: $$J = -D_{\text{eff}} \frac{dC}{dz}$$Dove $D_{\text{eff}}$ è un **coefficiente di diffusione efficace**, che **include effetti fluidodinamici** e non può essere stimato solo dalla teoria cinetica.
La legge di Fick può ancora essere **formalmente valida**, ma il **coefficiente di diffusione** non sarà più esclusivamente molecolare. In questi casi, il valore di D deve tener conto di:
- **Diffusione molecolare pura**;
- **Rimescolamenti fluidodinamici**;
- **Effetti geometrici del campo di moto**.
Pertanto, nella descrizione del trasporto in un fluido reale, occorre **valutare l’origine del fenomeno**: è diffusione molecolare, è trasporto indotto da miscelazione, o è un effetto misto? Solo così si può **scegliere il modello più adeguato** per descrivere il sistema.
## Dalla diffusione alla dispersione
Quando analizziamo fenomeni di trasporto in presenza di **rimescolamenti fluidodinamici** indotti dal campo di moto, non è più sufficiente applicare la **legge di Fick classica**, basata sul **coefficiente di diffusione molecolare**. In questi casi, il comportamento del sistema richiede l’introduzione di un nuovo concetto: la **dispersione**.
La **dispersione** tiene conto sia:
- della **diffusione molecolare**, che continua ad agire in presenza di un gradiente di concentrazione;
- sia del **trascinamento trasversale** delle molecole dovuto al **campo di moto del fluido** (come vortici, moti secondari, spirali).
Pertanto, si utilizza un **coefficiente di dispersione** che ingloba entrambi gli effetti.
### Origine della dispersione: geometria e campo di moto
Numerose configurazioni fluide inducono dispersione:
- Flussi con **gomiti o curve** nel tubo, che generano **moti rotazionali**;
- Ingresso periferico del fluido, che causa **moto elicoidale o spirale**;
- Presenza di **ostacoli interni** o **reti statiche** che creano **rimescolamento trasversale**.
In questi casi, il coefficiente di dispersione **dipende dal campo di moto**, e **dalla geometria del sistema**. Non può essere calcolato in modo analitico, ma deve essere **stimato sperimentalmente**, ad esempio tramite **curve di risposta** a impulsi o traccianti.
### Modello intermedio tra PFR e CSTR
Supponiamo ora di avere un reattore in cui, calcolando il **numero di Péclet**, si osserva che esso **non è né molto alto né molto basso**, ovvero ci si trova in una **zona intermedia** tra il comportamento ideale di un PFR e quello di un CSTR.
In questo caso:
- Il **modello a flusso a pistone (PFR)** non riesce a descrivere accuratamente la distribuzione della materia;
- Il **modello completamente miscelato (CSTR)** è altrettanto inadatto.
Occorre allora adottare un **modello intermedio**, che includa:
- **Convezione** lungo la direzione principale;
- **Dispersione** al posto della sola diffusione.
Il flusso netto in questo modello sarà descritto come: $$J = -D_{\text{disp}} \frac{dC}{dz} + vC$$Dove $D_{\text{disp}}$ è il coefficiente di dispersione effettivo, da **stimare sperimentalmente**.
#### Stima sperimentale del coefficiente di dispersione
Il procedimento è il seguente:
1. Si misura sperimentalmente **come si distribuisce la concentrazione** del soluto lungo il reattore.
2. Si adotta il **modello convettivo-dispersivo**.
3. Si **simula la distribuzione** teorica variando il valore di $D_{\text{disp}}$​.
4. Si confrontano i risultati teorici con quelli sperimentali.
5. Si **sceglie il valore di $D_{\text{disp}}$​** per cui i due profili coincidono.
A questo punto, il **modello è caratterizzato**, e può essere usato per:
- **progettare dispositivi** di trasporto e reazione;
- **interpretare il comportamento fisiologico** di organi biologici.
# Trasporto in fasi fluide: pareti impermeabili vs permeabili
Finora ci siamo occupati del trasporto all’interno di una **fase fluida** delimitata da **pareti impermeabili alla materia**. Questo è, ad esempio, il caso di un fluido che scorre all’interno di un tubo chiuso, dove la parete consente il passaggio del **calore** ma non quello della **materia**.
Ora ci spostiamo su un caso più generale e fisiologicamente rilevante: **le pareti permeabili alla materia**.
## Caso fisiologico: trasporto attraverso pareti biologiche
Questo scenario è frequente in **biologia e medicina**, dove il **trasporto di soluti** (nutrienti o metaboliti) avviene **attraverso pareti vascolari** o membrane artificiali. Ad esempio:
- Nei **capillari**, le molecole vengono trasferite dal **sangue** ai **tessuti** o viceversa;
- Nella **plasmaferesi**, nell’**emodialisi** o nell’**ossigenazione extracorporea**, i **soluti passano** attraverso membrane selettive che separano il sangue da altri compartimenti
Queste situazioni rappresentano **fenomeni di trasporto accoppiato**, in cui la parete:
- Può essere un semplice **filtro passivo** (membrana semipermeabile);
- Oppure un **interfaccia biologica attiva**, come un **epitelio o endotelio**, capace anche di **secrezione o assorbimento attivo**.
## Secrezione di soluti da parte delle cellule
Un caso interessante si verifica quando delle **cellule aderenti alla parete** rilasciano sostanze nel fluido. Ad esempio, cellule endoteliali possono **secretere una molecola** che entra poi in circolo. Il problema da affrontare è:
- **Con quale velocità la specie secreta si diffonde nel fluido?**
- **In che modo il flusso influenzato dalla parete condiziona la distribuzione della sostanza nel fluido?**
## Obiettivo: descrivere il flusso di materia dall'interfaccia al fluido
L’analisi deve essere condotta in due fasi:
1. **Determinare la velocità** con cui la sostanza è trasportata dalla superficie (parete) al seno del fluido;
2. **Descrivere come questa introduzione** modifica la distribuzione di concentrazione lungo il tubo o il dispositivo.
### Principi osservati sperimentalmente
Sebbene non esista una teoria universale per descrivere questo tipo di trasporto, **l'evidenza sperimentale** ha evidenziato due principi fondamentali:
1. **Differenza di concentrazione come motore del trasporto**  
    Più è grande il gradiente di concentrazione tra **interfaccia (parete)** e **fluido**, maggiore sarà la velocità con cui la sostanza viene trasportata: $$J \propto \Delta C = C_{\text{inferfaccia}} - C_{\text{fluido}}$$
2. **Influenza del flusso del fluido**  
   Maggiore è la **velocità del fluido** che scorre vicino alla parete, maggiore sarà anche la **velocità con cui la sostanza viene allontanata** dall’interfaccia, riducendo lo spessore del film di diffusione e facilitando il trasporto.
### Definizione del flusso di materia
Così come nei casi precedenti, anche in questo contesto è necessario definire un **flusso di materia** attraverso una superficie. Si intende per flusso:
> La **quantità di materia (in moli)** che attraversa **unità di superficie** per **unità di tempo** in direzione **perpendicolare** alla parete.

Quindi, se il flusso è $J$, l'unità sarà: $$[J] = \frac{\text{mol}}{m^2\cdot s}$$L’**aumento della superficie di scambio** (ad esempio aumentando l’area della membrana o della parete) porta **proporzionalmente all’aumento della portata molare**.
Questo tipo di problema rientra nei **fenomeni di trasporto attraverso interfaccia**. Gli **eventi volumetrici** (come l'accumulo o la reazione chimica nel fluido) si modellano separatamente, ma il trasporto attraverso la superficie **costituisce il principale meccanismo di comunicazione tra compartimenti**.
Nelle prossime fasi, sarà necessario:
- Integrare questi concetti con la **dinamica del flusso fluido**;
- Valutare l’effetto del trasporto dalla parete su tutta la distribuzione di concentrazione nel fluido;
- Considerare le **condizioni al contorno** che permettono il bilancio della massa.
#### Flusso vs portata molare: chiarimento concettuale
È importante distinguere tra **portata molare** e **flusso di materia**.  
La portata molare è la quantità totale di moli che attraversano una sezione in un intervallo di tempo, mentre il **flusso** è una **portata molare specifica per unità di superficie**, ovvero rappresenta la quantità di moli trasportate attraverso **unità di superficie per unità di tempo**.
### Legge di Newton per il trasporto di materia
Il **flusso di materia dall’interfaccia verso il seno della fase fluida** è descritto da una legge **fenomenologica**, non derivata da principi primi, ma ottenuta per via sperimentale. Si tratta di un’equazione analoga alla legge di Newton per la conduzione del calore o per la viscosità.
La legge assume la forma: $$J_i = k_{C,i} (C_{s,i} - C_{f,i})$$
Dove:
- $J_{i}$ è il **flusso molare specifico** della specie $i$ ($mol/m^2 s$)
- $k_{C, i}$ è il **coefficiente di trasporto di materia** (m/s)
- $C_{s, i}$: **concentrazione della specie $i$ alla superficie** (interfaccia)
- $C_{f, i}$ è la concentrazione della specie $i$ nel **seno della fase fluida**, ossia una distanza sufficientemente lontana alla parete.
#### Significato fisico del coefficiente $k_{C, i}$
Il coefficiente $k_{C,i}$i​ rappresenta **la velocità con cui la materia viene trasportata** dall’interfaccia verso il fluido. Ha le dimensioni di **lunghezza su tempo** $(\text{m}/\text{s})$, come una velocità effettiva di trasferimento.
Attenzione alla **terminologia**:
- Si parla di **coefficiente di trasporto di materia** quando il fenomeno avviene **all’interno di una sola fase** (es. trasporto in fluido dalla parete al seno della fase).
- Si parla invece di **coefficiente di trasferimento di materia** quando il trasporto avviene **attraverso più fasi**, ad esempio: sangue → membrana → dializzato.
#### Analogia col trasporto diffusivo
L’equazione appena vista è analoga alla forma finita della **legge di Fick** per il trasporto diffusivo in un mezzo stagnante: $$J = -D \frac{\Delta C}{\Delta x}$$
In questo contesto:
- $\Delta C$ è la differenza di concentrazione tra la parete e il centro del tubo
- $\Delta x$ è la distanza tra questi due punti (ad esempio il **raggio** del tubo o la **metà** dello spessore della lastra piana.)
### Applicazioni geometriche: tubo cilindrico e lastra piana
#### Caso 1: tubo cilindrico
Se il fluido scorre all’interno di un tubo, e supponiamo che il flusso avvenga **radialmente** dal centro alla parete, allora: $$\Delta x = \frac{R}{2}$$Dove $R$ è il **raggio del tubo**. In questo caso, la concentrazione alla parete è $C_{s}$, e nel centro del tubo è $C_{f}$, quindi: $$J = k_{C} (C_{s} - C_{f})$$
##### Caso 2: lastra piana
Se invece consideriamo una **lastra piana** con una parete impermeabile da un lato, e una parete attiva (es. con cellule) dall’altro, la distanza del trasporto è tutta la distanza tra le due superfici: $$\Delta x = L$$
Dove $L$ è lo **spessore della lastra**
### Comportamento del coefficiente in fluido stagnante
Cosa succede se il fluido è **stagnante**, ovvero **non scorre**?
In tal caso, la diffusione è l’unico meccanismo di trasporto disponibile. Il **coefficiente di trasporto di materia** $k_C$​ si riduce a una forma che dipende solo dal coefficiente di diffusione:
$$K_{c} = \frac{D}{\Delta x}$$
Dove $D$ è il coefficiente di diffusione e $\Delta x$ è la **distanza di diffusione**
Nel limite di **assenza di moto del fluido**, il valore di $k_{C}$​ è **molto più basso** rispetto al caso in cui il fluido scorra. La presenza di moto, infatti, **riduce lo spessore del film di diffusione** e **aumenta** il trasporto.
Abbiamo quindi generalizzato il concetto di flusso di materia dalla parete verso il fluido attraverso una relazione di tipo: $$J_i = k_{C,i} (C_{s,i} - C_{f,i})$$che rappresenta un modello fondamentale per descrivere:
- La **secrezione** da cellule aderenti a pareti;
- Il **trasferimento** tra compartimenti interfacciati da membrane;
- L’**assorbimento** o la **rimozione** di soluti in trattamenti extracorporei come dialisi, plasmaferesi o scambiatori a membrana.
Nel prossimo passo si analizzerà come questo flusso **modifica la distribuzione spaziale** della concentrazione all’interno del dispositivo, completando così il bilancio di massa.
#### Trasporto di materia in una geometria a lastre piane
Consideriamo il caso in cui un fluido scorra tra **due lastre piane parallele**, che costituiscono le **pareti del sistema**. Il trasporto di materia avviene in direzione **perpendicolare alle superfici**, dalla parete verso il fluido (o viceversa), attraverso lo **spessore dell’intercapedine**.
Per analizzare il problema, si seleziona un **volume di controllo infinitesimo** lungo la direzione normale alla lastra, cioè lungo z, che è la direzione in cui si sviluppa il **gradiente di concentrazione**.
#### Bilancio di materia in regime stazionario
Supponiamo che:
- non vi sia **accumulo** di materia nel volume di controllo;
- non vi sia **reazione chimica**;
- ci si trovi in **regime stazionario**.
In questo caso, il bilancio di materia si semplifica: ciò che entra nel volume di controllo deve essere uguale a ciò che ne esce.
Nel caso di **trasporto diffusivo puro**, il flusso è costante lungo $z$, quindi: $$\frac{dJ}{dz} = 0 \quad \Rightarrow \quad J = \text{costante}$$Dalla **legge di Fick**, il flusso diffusivo è espresso come: $$J = -D \frac{dC}{dz}$$Se il flusso è costante e $D$ è costante, allora anche $\frac{dC}{dz}$ è costante, e quindi il **profilo di concentrazione** $C(z)$ è **lineare** lungo la direzione $z$.
#### Determinazione del flusso diffusivo
Nel caso di due lastre separate da una distanza $2L$, consideriamo solo metà intercapedine, cioè $L$, come spessore utile. Se le concentrazioni alle pareti sono rispettivamente $C_{1}$ e $C_{2}$, la pendenza del profilo è: $$\frac{\Delta C}{\Delta z} = \frac{C_2 - C_1}{L}$$E il flusso diffusivo sarà: $$J = -D \frac{C_2 - C_1}{L}$$
#### Caso stagnante vs fluido in movimento
Se il fluido è **stagnante**, il trasporto avviene **solo per diffusione** e la legge sopra riportata è completamente valida.
Quando invece il fluido **scorre**, entrano in gioco altri meccanismi:
- **Trasporto convettivo** (dipendente dalla velocità del fluido)
- **Dispersione** (causata dalla geometria e dal profilo di velocità)
In questo caso è difficile separare i contributi di diffusione, convezione e dispersione. Per questa ragione, si utilizzano **modelli semi-empirici**.
#### Numero di Sherwood: trasporto adimensionale
Per stimare il **coefficiente di trasporto complessivo** in presenza di flusso, si introduce il **numero di Sherwood**: $$Sh = k_{C} \cdot \frac{d_{h}}{D}$$Dove:
- $Sh$: numero di Sherwood (adimensionale)
- $k_{C}$: coefficiente di trasporto di materia
- $d_{h}$: diametro idraulico del condotto
- $D$: coefficiente di diffusione
Il numero di Sherwood rappresenta il **rapporto tra la velocità effettiva di trasporto (in presenza di convezione)** e la **velocità di trasporto per diffusione pura**.
In forma equivalente: $$Sh = \frac{\text{conducibilità convettiva}}{\text{conducibilità diffusiva}}$$
- Il profilo di concentrazione è **lineare** solo in condizioni di trasporto diffusivo puro e in geometrie semplici come tra due lastre.
- Il **coefficiente $k_{C}$​** rappresenta la "conduttività" del sistema al trasporto di materia, ed è **l’inverso di una resistenza**.
- In condizioni più complesse (es. flusso laminare, turbolento, geometrie complesse), si utilizzano correlazioni empiriche che impiegano il **numero di Sherwood**.
- Questo approccio consente di trattare problemi reali dove coesistono **diffusione, convezione e dispersione**, e di ottenere stime affidabili per il **progetto di dispositivi** (scambiatori, membrane, bioreattori).
### Conducibilità del trasporto e numero di Sherwood
Nel contesto del trasporto di materia, un parametro fondamentale è il **coefficiente di trasferimento di materia** $k_{C}$, che rappresenta una **velocità specifica** con cui la specie viene trasportata per tutti i possibili meccanismi presenti: **diffusione molecolare**, **dispersione**, e **convezione**.
Per valutare quanto il trasporto in presenza di flusso sia superiore rispetto al semplice trasporto diffusivo, si introduce il **numero adimensionale di Sherwood**: $$Sh = \frac{k_{C}\cdot L}{D}$$Dove:
- Sh è il numero di Sherwood;
- $k_{C}$ è il coefficiente di trasferimento di materia (m/s);
- L è una lunghezza caratteristica del sistema (ad es. il diametro idraulico);
- D è il coefficiente di diffusione molecolare.
Il numero di Sherwood rappresenta dunque il **rapporto tra il trasporto complessivo** (influenzato dal moto del fluido) e il **trasporto per sola diffusione**.
#### Correlazione adimensionali: Reynolds e Schmidt
Il numero di Sherwood non si valuta direttamente, ma viene calcolato mediante **correlazioni empiriche** che lo mettono in relazione con altri **numeri adimensionali**: $$Sh = A \cdot Re^B \cdot Sc^C \cdot \left(\frac{L}{d}\right)^D$$I termini in questa correlazione sono:
- Re (**numero di Reynolds**) = misura del **regime di moto** (laminare o turbolento);
- Sc (**numero di Schmidt**) = rapporto tra la **diffusività di quantità di moto** e la **diffusività di materia**: $$Sc = \frac{\nu}{D} = \frac{\mu / \rho}{D}$$Dove:
	- $\mu$: viscosità dinamica del fluido
	- $\rho$: densità
	- $\nu$: viscosità cinematica
I coefficienti A, B, D, C, sono **determinati sperimentalmente** e variano in base alla geometria e tipo di flusso.
#### Significato dei parametri empirici
Non è necessario cercare una giustificazione teorica per i valori dei coefficienti $A,B,C,D$. Questi sono ricavati **per via sperimentale** e adattati alle condizioni specifiche di flusso, geometria e proprietà fisiche del sistema.
Ad esempio:
- In **regime laminare**, $B \approx 0.33$
- In **regime turbolento**, $B \approx 0.8$
- Il numero di Schmidt viene spesso elevato alla potenza $C = 0.33$
Queste correlazioni sono **riportate in letteratura tecnica** e **manuali di ingegneria chimica**. Non devono essere modificate arbitrariamente: vanno **utilizzate nella forma adatta al caso studiato**.
#### Applicazione delle correlazioni
Le correlazioni adimensionali consentono di calcolare $k_{C}$ in modo semplice e affidabile, senza affrontare la complessità di un'analisi dettagliata della fluidodinamica e del profilo di concentrazione.
Una volta individuata la correlazione adatta:
1. Si calcolano $Re, Sc, L/d$
2. Si ricava $Sh$
3. Si ottiene infine $k_C$​:
$$k_{C} = sh\cdot \frac{D}{L}$$


