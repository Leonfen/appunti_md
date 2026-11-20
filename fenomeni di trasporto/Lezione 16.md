# Perdite di carico nei fluidi
Il movimento dei fluidi è un fenomeno complesso governato da diverse forze, tra cui la pressione, la viscosità e la resistenza aerodinamica. Esistono relazioni matematiche che descrivono come lo sforzo interno di un fluido varia in funzione delle condizioni al contorno. Queste equazioni permettono di analizzare il comportamento del flusso in diverse situazioni, tenendo conto delle variazioni di pressione e velocità.
Un aspetto fondamentale nello studio del trasporto nei fluidi è la perdita di carico, ovvero la riduzione di pressione che si verifica quando un fluido si muove all'interno di un condotto. Tale perdita è essenziale per determinare l’energia necessaria a mantenere il fluido in movimento.
## Relazione tra portata e perdite di carico
La portata di un fluido all'interno di un condotto è strettamente legata alla perdita di carico, ovvero alla differenza di pressione necessaria per far scorrere il fluido. Questo concetto si collega analogicamente alla legge di Ohm per i circuiti elettrici, dove la resistenza elettrica limita il flusso di corrente. In un fluido, una maggiore viscosità comporta una maggiore resistenza al moto e quindi un incremento della perdita di carico.
Il fenomeno può essere descritto matematicamente considerando che la resistenza idraulica è proporzionale alla viscosità del fluido e inversamente proporzionale alla quarta potenza del raggio del condotto. Questo significa che una piccola variazione del diametro del tubo ha un impatto significativo sulla resistenza e sulla portata del fluido.
## Transizione tra moto laminare e turbolento
Un aspetto chiave del trasporto nei fluidi è il passaggio tra il regime laminare e il regime turbolento, che viene descritto dal **numero di Reynolds** $Re$. Questo numero adimensionale determina il tipo di flusso presente all'interno di un condotto:
- Per valori di $Re<2000$, il flusso è laminare: le linee di corrente sono parallele e l’energia dissipata è relativamente bassa.
- Per $Re>4000$, il flusso diventa turbolento: il moto del fluido è caotico e la dissipazione di energia è molto più elevata.
- Per $2000<Re<4000$, il regime è di transizione e il comportamento del flusso può essere instabile.
Nel regime turbolento, la perdita di carico non è più proporzionale alla velocità, ma segue una dipendenza di tipo esponenziale, compresa tra $V^{1.75}$ e $V^2$. Ciò è dovuto al fatto che nel moto turbolento avviene una miscelazione radiale più intensa, che migliora il trasporto di quantità di moto e dissipa più energia.
## Equazioni per il calcolo delle perdite di carico
Per determinare le perdite di carico nei fluidi reali, si utilizza un'estensione dell'equazione di Bernoulli che tiene conto delle resistenze incontrate dal fluido. In particolare, possiamo esprimere la perdita di carico come: $$\Delta P = f\cdot \frac{L}{D} \cdot \frac{\rho v^2}{2}$$
Dove:
- $\Delta P$ è la perdita di pressione
- $f$ è il coefficiente di attrito (dipendente dal regime di flusso)
- $L$ è la lunghezza del condotto
- $D$ è il diametro del condotto
- $\rho$ è la densità del fluido
- $v$ la velocità media del fluido
Nel regime laminare, il coefficiente di attrito è inversamente proporzionale al numero di Reynolds: $$f = \frac{64}{\mathrm{Re}}$$
Mentre nel regime turbolento, il coefficiente di attrito dipende in modo più complesso da $\mathrm{Re}$ e dalla rugosità relativa del tubo
### Analisi grafica delle perdite di carico
Un'analisi sperimentale delle perdite di carico in funzione della velocità mostra che, su una scala logaritmica, esistono due comportamenti distinti:
- Nel regime laminare, le perdite di carico variano linearmente con la velocità.
- Nel regime turbolento, le perdite di carico crescono in modo esponenziale con la velocità.
Questo andamento è spesso rappresentato in diagrammi logaritmici che permettono di identificare facilmente la transizione tra i due regimi.
### Coefficiente di attrito e dissipazione di energia
Il coefficiente di attrito $f$ è un parametro fondamentale per caratterizzare le perdite di carico. Esso può essere ottenuto sperimentalmente o mediante equazioni empiriche come quella di **Colebrook-White**, che esprime $f$ in funzione del numero di Reynolds e della rugosità del condotto: $$\frac{1}{\sqrt{ f }} = -2.0\log_{10}\left( \frac{\epsilon}{3.7D} + \frac{2.51}{\mathrm{Re}\sqrt{ f }} \right)$$Dove $\epsilon$ rappresenta la rugosità della parete del tubo
#### Flusso laminare e applicabilità delle equazioni di trasporto
Quando un fluido scorre in regime laminare, si possono applicare delle equazioni ben definite per descrivere il comportamento del moto. Tuttavia, è importante sottolineare che queste equazioni non sono valide in tutti i contesti. Ad esempio, nel caso di un collettore con geometria particolare, possono emergere delle discrepanze che richiedono un trattamento specifico. La teoria sviluppata da Hagen-Poiseuille trova la sua perfetta corrispondenza nei dati sperimentali raccolti da diversi ricercatori, tra cui Nikuradse, che ha analizzato i profili di velocità e le perdite di carico.
Nel caso di flussi confinati in condotti di sezione diversa da quella circolare, le equazioni devono essere opportunamente adattate. Il parametro chiave per tale adattamento è il **diametro idraulico**, definito come: $$D_{h} = \frac{4A}{P} $$Dove $A$ è l'area della sezione trasversale del condotto e $P$ è il perimetro bagnato. Questo parametro permette di estendere le equazioni del flusso laminare, originariamente formulate per condotti cilindrici, a geometrie più complesse come sezioni rettangolari, ellittiche o triangolari.
### Dinamica del flusso turbolento
Quando il fluido scorre in regime turbolento, la descrizione matematica del moto diventa più complessa. Infatti, mentre nel regime laminare le linee di flusso sono ordinate e ben definite, nel regime turbolento si generano vortici e fluttuazioni di velocità che rendono il moto irregolare. In particolare, il profilo di velocità in un condotto turbolento presenta due zone distinte:
1. **Zona centrale**: il fluido si muove con una velocità media quasi costante.
2. **Strato limite vicino alla parete**: qui il gradiente di velocità è molto elevato e la velocità passa rapidamente dal valore medio a zero sulla parete del condotto.
Esperimenti di visualizzazione del flusso hanno mostrato che anche nella zona centrale, dove il moto appare uniforme, esistono piccole variazioni temporali della velocità. Queste fluttuazioni dipendono dalle condizioni del fluido e dall'energia del sistema.
### Transizione da flusso laminare a turbolento
La transizione tra regime laminare e turbolento avviene quando la velocità del fluido supera una certa soglia critica, che può essere espressa in termini del numero di Reynolds: $$\mathrm{Re} = \frac{\rho vD}{\mu}$$Dove:
- $\rho$ è la densità del fluido
- $v$ è la velocità media del flusso
- $D$ il diametro del condotto
- $\mu$ la viscosità dinamica del fluido
Un valore tipico per la transizione è $\mathrm{Re} \approx 2000$ per un condotto circolare, sebbene questo valore possa variare in funzione della rugosità della superficie del tubo e delle condizioni iniziali del flusso. 
> **NB, se il valore supera un valore $2000 <x<4000$ il flusso passerà da un regime laminare a uno turbolento

Se il numero di Reynolds è basso, il moto rimane laminare; se è alto, il flusso diventa turbolento. Fattori che favoriscono la transizione al regime turbolento includono
- Aumento della velocità del fluido.
- Aumento del diametro del tubo.
- Diminuzione della viscosità del fluido.
- Presenza di ostacoli nel flusso, che generano turbolenza localizzata.
Un fluido che scorre all'interno di un condotto può trovarsi in uno dei due regimi principali: laminare o turbolento. La transizione tra questi regimi dipende da diversi fattori, tra cui velocità del fluido, viscosità e caratteristiche geometriche del condotto. Uno dei modi per promuovere il passaggio da un regime laminare a uno turbolento consiste nell'introdurre ostacoli lungo il percorso del fluido.
Questi ostacoli possono avere diverse forme, come cilindri, sbarre o strutture chiamate _battenti_, progettate per deviare il fluido che scorre parallelamente alle pareti del condotto verso il centro. Un altro metodo per generare turbolenza è l'aggiunta di energia al sistema, ad esempio attraverso agitatori o dispositivi che imprimono movimenti irregolari al fluido. In entrambi i casi, il risultato è un rimescolamento più intenso che porta a numeri di Reynolds elevati, favorendo il regime turbolento.
### Dissipazione di energia nel regime turbolento
Nonostante nella zona centrale del condotto il gradiente di velocità sia ridotto, il regime turbolento dissipa molta più energia rispetto al regime laminare. Questo fenomeno si verifica perché nella turbolenza avviene un intenso rimescolamento radiale: la quantità di moto viene continuamente trasportata dal centro del condotto verso le pareti e viceversa.
La resistenza principale al moto del fluido si trova nelle immediate vicinanze delle pareti del tubo. Confrontando il profilo di velocità radiale tra un flusso laminare e un flusso turbolento, si osserva che il gradiente di velocità in prossimità della parete è molto più elevato nel caso turbolento. Poiché lo sforzo di taglio viscoso è proporzionale al gradiente di velocità, questo implica che le forze resistive sono molto maggiori.
Matematicamente, lo sforzo di taglio $\tau$ è dato da: $$\tau = \mu \frac{dv}{dr}$$Dove $\frac{dv}{dr}$ rappresenta il gradiente di velocità rispetto la direzione radiale $dr$.
Nel regime turbolento, questo gradiente è particolarmente elevato vicino alla parete, il che si traduce in una maggiore resistenza al moto e, quindi, in una maggiore dissipazione di energia.
#### Confronto tra regime laminare e turbolento
Nel regime turbolento, il gradiente di velocità nelle immediate vicinanze della parete del tubo è significativamente più ripido rispetto al caso laminare. Questo implica che l’energia dissipata in questo regime è molto maggiore. Ma perché accade questo? Per comprenderlo, dobbiamo analizzare la distribuzione degli sforzi nel fluido.
Quando il fluido scorre in un tubo, gli sforzi opposti al moto possono essere scomposti in due contributi distinti
1. **Sforzi viscosi**, predominanti nelle regioni adiacenti alla parete del tubo.
2. **Sforzi turbolenti**, generati dal rimescolamento del fluido nelle zone centrali.
Nel regime laminare, gli sforzi dipendono esclusivamente dalla viscosità del fluido e variano linearmente con la distanza dall'asse del tubo. Tuttavia, nel regime turbolento, il contributo degli sforzi turbolenti diventa rilevante, portando a una dissipazione di energia molto più elevata.
#### Equazione degli sforzi nel fluido
L'equazione del moto per un fluido che scorre in un tubo è sempre valida, indipendentemente dal regime di flusso. Tuttavia, mentre nel regime laminare gli sforzi sono dovuti unicamente alla viscosità, nel regime turbolento la situazione si complica. Lo sforzo totale nel fluido può essere espresso come somma di due termini: $$\tau_{\text{totale}} = \tau_{\text{viscoso}} + \tau_{\text{turbolento}}$$Dove:
- $\tau_{\text{viscoso}}$ rappresenta lo sforzo legato alla viscosità del fluido
- $\tau_{\text{turbolento}}$ è il contributo derivante dal rimescolamento turbolento, che aumenta significativamente la dissipazione di energia
#### Maggiore dissipazione di energia in campo turbolento
Una delle caratteristiche principali del regime turbolento è che la dissipazione di energia non è più semplicemente proporzionale alla velocità del fluido, ma cresce con il **quadrato della velocità**: $$P_{\text{dissipata}} \propto v^2$$Ciò significa che all'aumentare della velocità, la perdita di energia diventa rapidamente più significativa rispetto al caso laminare.
### Equazioni fondamentali e importanza delle ipotesi
Nel corso dell’analisi fluidodinamica, abbiamo visto che le equazioni che descrivono il campo degli sforzi sono valide indipendentemente dalla natura del fluido, sia esso **newtoniano** o **non newtoniano**. Tuttavia, per determinare il profilo di velocità, è necessario definire l’equazione costitutiva del fluido, ovvero la relazione tra lo sforzo tangenziale e il gradiente di velocità.
Un punto chiave da considerare è che le equazioni semplificate usate per la descrizione del moto dei fluidi sono spesso derivate sotto ipotesi specifiche. Ad esempio, in molte applicazioni si assume che il profilo di velocità sia uniforme lungo la sezione trasversale del tubo. Questa ipotesi è accettabile nel regime turbolento, dove la velocità è relativamente costante nella zona centrale, mentre non è valida nel caso laminare.
### Profilo di velocità in moto turbolento
Nel regime turbolento, il profilo di velocità è caratterizzato da:
- Una **zona centrale** in cui la velocità è pressoché uniforme.
- Una **zona adiacente alla parete**, dove il gradiente di velocità è molto elevato.
In questa zona adiacente alla parete, la velocità varia rapidamente, contribuendo in maniera significativa alla dissipazione energetica. Tuttavia, nei diagrammi standard, questa regione è spesso amplificata graficamente per rendere più evidente il fenomeno.
### Applicazioni dell'equazione di Bernoulli ai flussi laminari e turbolenti
#### Differenze tra moto laminare e turbolento
Quando si analizza un fluido in movimento, è essenziale distinguere tra il regime **laminare** e il regime **turbolento**. Questa distinzione è fondamentale anche nell’applicazione dell’**equazione di Bernoulli**.
In un regime **laminare**, il fluido scorre in strati paralleli, con una distribuzione della velocità ben definita. In un regime **turbolento**, invece, il moto è caratterizzato da vortici e fluttuazioni caotiche, con una distribuzione della velocità molto meno uniforme.
Se consideriamo l’applicazione dell’equazione di Bernoulli, ci troviamo di fronte a una questione cruciale: è più corretto applicarla a un fluido che scorre in **regime laminare** o a un fluido che scorre in **regime turbolento**?
Nel caso di un fluido **in regime turbolento**, la velocità media in una parte del tubo può essere significativa, ma non si può assumere che in ogni punto del fluido la velocità coincida con quella media. Questa considerazione ha conseguenze dirette sull’uso dell’equazione di Bernoulli.
#### Correzione nell'equazione di Bernoulli per il moto laminare
Se volessimo applicare l’equazione di Bernoulli a un fluido che scorre in **regime laminare**, dovremmo tenere conto di una differenza sostanziale nella distribuzione della velocità. Questa differenza si manifesta nel **secondo termine della derivata sostanziale** dell’equazione del moto.
Quando si analizza il trasporto di quantità di moto attraverso una sezione, il termine che rappresenta la quantità di moto in ingresso e in uscita non può essere semplicemente il prodotto della portata massica per la velocità media, come avviene in condizioni di moto turbolento. Questo perché, nel regime laminare, la velocità varia significativamente in ogni punto della sezione del tubo.
#### Coefficiente di correzione
Per compensare questa discrepanza, si introduce un **coefficiente di correzione**, detto anche **fattore di correzione del flusso di quantità di moto**. Questo coefficiente serve a rendere più accurata l’equazione di Bernoulli nel caso di flussi laminari.
Le caratteristiche di questo coefficiente si possono determinare imponendo che il flusso netto della quantità di moto, calcolato tenendo conto del profilo reale della velocità, sia uguale al prodotto tra la portata massica e la velocità media, corretto per un fattore $\beta$ In termini matematici, il flusso netto della quantità di moto attraverso una sezione circolare si esprime come: $$\dot{m}V_{medio}\beta$$Dove:
- $\dot{m}$ è la portata massica del fluido
- $V_{\text{medio}}$ è la velocità media del fluido
- $\beta$ è il coefficiente di correzione
Questo coefficiente permette di correggere la discrepanza tra il valore della quantità di moto ottenuto ipotizzando una velocità uniforme e quello reale, ottenuto considerando la variazione del profilo di velocità.
#### Determinazione del fattore di correzione
Per determinare il valore di $\beta$, dobbiamo calcolare il flusso effettivo della quantità di moto integrando la velocità su tutta la sezione del tubo. Se indichiamo con $r$ il raggio di un elemento infinitesimo della sezione e con $R$ il raggio del tubo, il flusso attraverso un'area elementare $dA$ è dato da: $$dA = 2\pi r dr$$Il flusso totale della quantità di moto si ottiene quindi integrando: $$\int_{0}^R \rho v^2\cdot{2}\pi r \ dr$$Dove:
- $\rho$ è la densità del fluido
- $v$ è la velocità del fluido in funzione della distanza $r$ dall'asse del tubo
- $R$ è il raggio del tubo
Questa integrazione fornisce la quantità totale di moto che attraversa la sezione del tubo. Confrontando il risultato con la definizione di $\beta$, si ottiene la correzione necessaria affinché l'equazione di Bernoulli sia applicabile ai flussi laminari.
#### Calcolo della velocità media
Per semplificare l'analisi del moto di un fluido, invece di dover calcolare la distribuzione completa della velocità in ogni punto della sezione, si introduce il concetto di **velocità media**. La velocità media è definita come il rapporto tra la **portata volumetrica** e l'**area della sezione trasversale** del condotto attraverso cui il fluido scorre: $$v_{m} = \frac{Q}{A}$$Dove:
- $Q$ è la portata volumetrica del fluido
- $A$ è l'area della sezione trasversale del condotto
Questa definizione permette di descrivere il moto del fluido in modo più semplice senza dover considerare le variazioni locali della velocità in ogni punto della sezione.
##### Fattore di correzione
L'uso della velocità media nelle equazioni di bilancio della quantità di moto può portare a delle imprecisioni, poiché il valore della velocità in ogni punto della sezione **non coincide necessariamente** con la velocità media. Infatti, se si utilizzasse direttamente il prodotto tra la portata massica e la velocità media per stimare il flusso di quantità di moto, si otterrebbe un valore **errato**, poiché non si tiene conto della reale distribuzione della velocità nella sezione.
Per correggere questo errore, si introduce un **fattore di correzione**, denotato con $\beta$, che modifica la stima del flusso di quantità di moto. Questo coefficiente è definito in modo tale che, moltiplicando il prodotto tra la portata massica e la velocità media, si ottenga il valore corretto del flusso di quantità di moto attraverso la sezione: $$\beta \dot{m}v_{m} = \int_{A}\rho v^2dA$$Dove:
- $\dot{m} = \rho Q$ è la portata massica
- $v$ è la velocità locale
- $\rho$ è la densità del fluido
- $A$ è la sezione trasversale
Il valore di $\beta$ dipende dal **profilo di velocità** del fluido nella sezione. Se la velocità fosse uniforme in tutta la sezione, allora il coefficiente di correzione sarebbe semplicemente pari a **1**. Tuttavia, nei casi reali, il profilo di velocità varia a seconda del regime di moto.
##### Valori di $\beta$ nei diversi regimi di moto
Per stimare analiticamente il valore del coefficiente di correzione $\beta$, si deve risolvere l'integrale precedente considerando il profilo di velocità appropriato.
- **Flusso con velocità uniforme**: Se il fluido scorre con velocità costante in tutta la sezione (come in un flusso ideale), il valore di $\beta$ risulta **pari a 1**.
- **Flusso laminare in un tubo**: Nel caso di un flusso laminare, la velocità segue un **profilo parabolico**, tipico del moto descritto dalla soluzione delle equazioni di Navier-Stokes. In questo caso, il valore del fattore di correzione è: $$\beta = \frac{4}{3}$$
- Questo significa che il flusso effettivo di quantità di moto è **maggiore del valore stimato** utilizzando solo la velocità media.  
L'introduzione di questo coefficiente consente di **correggere** le equazioni di bilancio della quantità di moto, mantenendo comunque un approccio semplificato che evita il calcolo diretto di integrali complessi.
###### Caso particolare: fluido con densità uniforme e velocità uniforme
Se si considera un caso in cui:
- il fluido ha densità uniforme;
- la velocità è parallela all'asse del tubo ed è costante in tutta la sezione;
- la superficie di controllo è ortogonale alla direzione del moto,
allora il calcolo del flusso di quantità di moto si semplifica notevolmente. In questo caso, il prodotto scalare tra la velocità e l'elemento di superficie della sezione diventa un semplice prodotto scalare tra moduli: $$\int_{A}\rho v^2 dA = \rho v_{m}^2 A$$Questo porta a una formulazione più semplice e immediata, che è più facile da gestire anche dal punto di vista analitico.
#### Valore dell'integrale e necessità della correzione
Analizzando l'integrale che descrive il flusso di quantità di moto, si osserva che il suo valore è **sempre maggiore o uguale a uno**.
Ma cosa significa concretamente questo risultato?
Significa che, quando stimiamo il flusso di quantità di moto che attraversa una sezione di controllo utilizzando la **velocità media** e la **portata massica**, tendiamo a **sottostimare** il reale valore della quantità di moto in entrata o in uscita dal volume di controllo.
Di conseguenza, è necessario **correggere questa stima** introducendo un fattore moltiplicativo maggiore di uno, in modo da ottenere un valore che sia coerente con l'integrale effettivo.
#### Interpretazione del coefficiente di correzione
Il coefficiente di correzione, indicato generalmente con $\beta$, serve proprio a compensare questa discrepanza. In particolare, il suo valore è pari a **1** solo in condizioni particolari, ovvero quando il profilo di velocità è uniforme. In tutti gli altri casi, e in particolare nei moti laminari o turbolenti, il valore di $\beta$ risulta maggiore di uno $$\beta = \frac{\int_{A}\rho v^2dA}{\rho v_{m}^2A}$$Dove:
- $\rho$ è la densità del fluido
- $v$ è la velocità locale
- $v_{m}$ è la velocità media
- $A$ è l'area della sezione trasversale del condotto
Questo fattore corregge il calcolo del flusso di quantità di moto, rendendo l'approssimazione basata sulla velocità media più accurata.
### Conservazione della quantità di moto nel flusso
Quando un fluido attraversa un condotto, la sua velocità si adatta alla geometria della sezione, passando da un'area più ampia a una più stretta. Questo fenomeno si verifica affinché la **portata massica** rimanga costante lungo il tubo.
Se analizziamo il comportamento del fluido in una condizione reale, possiamo notare che all'ingresso del condotto il profilo di velocità non è uniforme. Infatti, nelle regioni più vicine alle pareti, si creano **gradini di velocità** molto accentuati. Questo accade perché il fluido in prossimità della parete percepisce progressivamente la sua presenza, a causa dell'**effetto di viscosità**.
#### Effetto della viscosità e adattamento del profilo di velocità
Man mano che il fluido si sviluppa all'interno del condotto, la viscosità provoca un progressivo adattamento del profilo di velocità. Inizialmente, il fluido nelle zone centrali si muove con una velocità maggiore rispetto a quello vicino alle pareti, che risente dell’aderenza superficiale. Questo fenomeno è noto come **effetto di strisciamento** o **effetto di aderenza**.
Col passare del tempo, la distribuzione della velocità tende a uniformarsi, fino a raggiungere una condizione di **profilo completamente sviluppato**. In questo stato, il gradiente di velocità diventa meno accentuato e il flusso si stabilizza.
#### Lunghezza della regione di ingresso
La distanza necessaria affinché il profilo di velocità si sviluppi completamente viene chiamata **lunghezza della regione di ingresso**, indicata spesso con $L_{e}$ Oltre questa distanza, il profilo di velocità rimane costante lungo la direzione del flusso.
In generale, la lunghezza della regione di ingresso dipende dal **numero di Reynolds** $\mathrm{Re}$ e dal **diametro del condotto** $D$. Una correlazione comunemente utilizzata per stimare questa lunghezza in condizioni di flusso laminare è: $$L_{e} \approx 0.06\mathrm{Re}D$$Dove:
- $\mathrm{Re}$ è il numero di Reynolds, definito come: $$\mathrm{Re} = \frac{\rho v_{m}D}{\mu}$$
- $\rho$ è la densità del fluido
- $v_{m}$ è la velocità media del flusso
- $\mu$ è la viscosità dinamica del fluido.
Nel caso di flusso turbolento, la lunghezza della regione di ingresso è minore rispetto al caso laminare, poiché la turbolenza facilita la miscelazione e il trasporto della quantità di moto, accelerando l'uniformazione del profilo di velocità.
#### Dissipazione di energia nella regione di ingresso
Dal punto di vista energetico, la zona di ingresso gioca un ruolo fondamentale nella dissipazione dell'energia meccanica. Infatti, l'energia dissipata nella regione di ingresso è maggiore rispetto a quella dissipata in un tratto di condotto della stessa lunghezza, ma con profilo di velocità già sviluppato.
La dissipazione di energia è proporzionale al **gradiente di velocità**, ovvero alla variazione della velocità in funzione della distanza dalla parete. Questo gradiente è massimo nella regione di ingresso, poiché il fluido deve adattarsi rapidamente alla geometria del condotto.
In termini matematici, la dissipazione di energia è proporzionale allo **sforzo tangenziale** $\tau$, dato dalla relazione: $$\tau = \mu\frac{dv}{dy}$$Dove:
- $\mu$ è la viscosità dinamica
- $\frac{dv}{dy}$ è il gradiente di velocità in direzione perpendicolare alla parete
Poiché nella regione di ingresso il gradiente di velocità è molto elevato, la dissipazione di energia è particolarmente intensa. Una volta che il profilo di velocità si è completamente sviluppato, la dissipazione si riduce e si mantiene costante lungo il tubo.
#### Perdita di energia e implicazioni nei sistemi fluidi
Nel contesto dei fenomeni di trasporto, la perdita di energia è un aspetto cruciale, in particolare quando si considera il moto dei fluidi in sistemi chiusi e aperti. Se immaginiamo un sistema in cui il raggio di un condotto si riduce, le perdite di carico aumentano in maniera significativa, poiché la relazione tra la velocità del fluido e la resistenza opposta dal sistema è legata a una dipendenza di tipo esponenziale. Questo effetto ha conseguenze importanti, ad esempio nel sistema cardiovascolare umano, dove un restringimento delle arterie porta a un aumento di pressione che può avere implicazioni patologiche.à
#### Cause della dissipazione di energia nei fluidi
Quando un fluido si muove all’interno di un condotto o intorno a un ostacolo, si verificano due principali meccanismi di dissipazione energetica:
1. **Attrito viscoso** – Il fluido, muovendosi lungo una superficie solida, sperimenta una resistenza dovuta alla viscosità. Questo fenomeno è regolato dallo **sforzo tangenziale** esercitato dal fluido sulla parete del condotto o sull’oggetto in movimento.
2. **Resistenza aerodinamica (drag)** – Nei flussi esterni, oltre alla dissipazione per attrito, si aggiunge una componente dovuta alla **pressione differenziale** tra la parte anteriore e posteriore dell’oggetto investito dal fluido. Questo fenomeno genera **turbolenze e vortici**, che contribuiscono a dissipare ulteriore energia.
L’attrito viscoso è direttamente influenzato dalla **rugosità della superficie**: superfici più lisce offrono minore resistenza, mentre superfici ruvide aumentano la dissipazione energetica.
##### Flusso attorno a un ostacolo: effetti sulla velocità e pressione
Consideriamo il caso di un fluido che scorre attorno a un ostacolo, come il profilo alare di un aereo o un corpo immerso in un fluido. Secondo il **principio di Bernoulli**, la velocità del fluido aumenta nelle zone in cui la sezione disponibile si riduce, per garantire la continuità della portata: $$Q = vA$$Dove:
- $Q$ è la portata volumetrica
- $v$ è la velocità del fluido
- $A$ è l'area della sezione
Se la sezione si restringe, la velocità $v$ aumenta, mentre la pressione diminuisce
Tuttavia, subito dopo aver superato l’ostacolo, il fluido rallenta per effetto dell’interazione con la superficie solida e della turbolenza generata. In questa fase si verifica un **gradiente di pressione inverso**, che può dare origine a **vortici e separazione dello strato limite**.
##### Effetti della separazione del flusso e generazione di turbolenza
Quando il fluido incontra una zona in cui la pressione cresce nuovamente, si crea una regione di **ricircolo**, caratterizzata dalla formazione di vortici. Questa turbolenza rappresenta una forma di dissipazione energetica che **non contribuisce al trasporto efficace della massa**, ma si manifesta come perdita di energia meccanica sotto forma di calore.
L’intensità della dissipazione dipende da
- **Coefficiente di attrito** del sistema,
- **Numero di Reynolds**, che indica il regime di moto (laminare o turbolento),
- **Rugosità della superficie**, che può esacerbare la separazione del flusso.
Le perdite di energia nei flussi fluidi hanno applicazioni dirette in numerosi settori, dalla progettazione aerodinamica all’ingegneria biomedica. Nei condotti idraulici, nelle arterie del corpo umano e nei veicoli in movimento, minimizzare la dissipazione energetica è fondamentale per ottimizzare l’efficienza del sistema e ridurre il consumo energetico.
#### Formula del coefficiente di resistenza
Il coefficiente di resistenza $C_{d}$ è definito dalla seguente equazione: $$F_{d} = \frac{1}{2}C_{d}\rho v^2A$$Dove:
- $F_{d}$ è la forza di resistenza aerodinamica.
- $\rho$ è la densità del fluido
- $v$ è la velocità relativa del fluido rispetto l'oggetto
- $A$ è l'area della sezione trasversale dell'oggetto nella direzione del moto. 
- $C_{d}$ è il coefficiente di resistenza
Questo coefficiente varia in base alla forma e alla rugosità dell'oggetto, oltre che al regime di moto del fluido (laminare o turbolento). 
#### Dipendenza dal numero di Reynolds
Il coefficiente di resistenza $C_{d}$ dipende fortemente dal **numero di Reynolds** ($\mathrm{Re}$) che è un numero adimensionale che caratterizza il tipo di flusso: $$\mathrm{Re} = \frac{\rho v L}{\mu}$$Dove:
- $L$ è una lunghezza caratteristica dell'oggetto (ad esempio, il diametro di una sfera o di un cilindro),
- $\mu$ è la viscosità dinamica del fluido.
Quando il numero di Reynolds è basso ($\mathrm{Re} < 2000$), il flusso è **laminare**, mentre per valori elevati ($\mathrm{Re} > 4000$), il flusso diventa **turbolento**, influenzando significativamente il valore di $C_{d}$
##### Influenza della forma dell'oggetto
La forma dell'oggetto immerso nel fluido ha un ruolo determinante nella resistenza aerodinamica. Alcuni esempi comuni includono:
- **Oggetti affusolati (ad esempio, profili alari)** → hanno un **basso coefficiente di resistenza**, riducendo la dissipazione di energia.
- **Superfici ruvide o corpi non aerodinamici (ad esempio, sfere e cilindri)** → generano **maggiori vortici e turbolenze**, aumentando la resistenza.
In generale, per stimare il coefficiente di resistenza di oggetti con forme complesse si utilizzano **tabelle sperimentali** o **diagrammi empirici**, che riportano il valore di $C_{d}$​ in funzione del numero di Reynolds.
##### Applicazioni nei fenomeni di trasporto
I principi discussi trovano applicazione in diversi ambiti ingegneristici e biologici, tra cui:
- **Aerodinamica e veicoli**: la progettazione delle automobili e degli aeroplani mira a ridurre il valore di $C_{d}$ per migliorare l'efficienza energetica.
- **Biomeccanica e trasporto di fluidi nel corpo umano**: il flusso sanguigno intorno a dispositivi medici come **ossigenatori e pompe centrifughe** è influenzato dalle stesse leggi della dinamica dei fluidi.
- **Impianti industriali**: nelle condotte e nei sistemi di ventilazione, la resistenza del fluido ha un impatto diretto sulla dissipazione di energia e sulle perdite di carico.
