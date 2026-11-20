# Statica e cinematica dei fluidi
Lo studio dei fenomeni di trasporto inizia con l'analisi della **statica dei fluidi**, ovvero la disciplina che esamina il comportamento dei fluidi quando sono in condizioni di riposo. In italiano, la statica dei fluidi è spesso denominata _idrostatica_, un termine che deriva dalla sua applicazione ai fluidi incomprimibili, come l'acqua. L'idrostatica è di fondamentale importanza perché permette di comprendere il comportamento dei fluidi in equilibrio, senza la presenza di moto o forze esterne significative.
La seconda branca della meccanica dei fluidi è la **cinematica dei fluidi**, che studia i fluidi in movimento. In particolare, questa disciplina si concentra su grandezze fondamentali come la velocità del fluido, i campi di moto e le pressioni che regolano il movimento. Il suo scopo è quello di descrivere come i fluidi si muovono senza necessariamente considerare le forze che li determinano.
## Fondamenti di cinematica dei fluidi
Lo studio della cinematica dei fluidi ci porterà inizialmente ad affrontare una serie di definizioni e concetti basilari, che possono sembrare noiosi ma sono essenziali per comprendere i fenomeni successivi. Per facilitare l'apprendimento, sono disponibili alcuni video che aiutano a chiarire i concetti più complessi.
Nella seconda parte dell'argomento, introdurremo le **equazioni di bilancio**, che esprimono in forma matematica il principio di conservazione della massa e dell'energia. Un concetto chiave sarà l'**equazione di Bernoulli**, che molti di voi potrebbero aver già incontrato in precedenti studi scientifici. Questa equazione descrive la relazione tra pressione, velocità e altezza di un fluido in movimento e assume un ruolo fondamentale nella fluidodinamica.
L'equazione di Bernoulli viene inizialmente trattata in un contesto ideale, ovvero considerando fluidi senza attrito. Successivamente, vedremo come estenderla a situazioni più realistiche, dove la viscosità non può essere trascurata. Infine, esploreremo le applicazioni pratiche dell'equazione, evidenziando come, pur essendo un modello semplificato, risulti estremamente utile in numerosi contesti ingegneristici.
L'estensione dell'equazione di Bernoulli ai **fluidi reali** ci porterà a considerare gli effetti della viscosità e le limitazioni dell’approccio ideale. In particolare, analizzeremo le condizioni in cui l’equazione può essere applicata e quando è necessario ricorrere a modelli più complessi per descrivere il comportamento del fluido.
### Dinamica dei fluidi: influenza delle forze
Dopo aver compreso i concetti fondamentali della cinematica dei fluidi, passeremo alla **dinamica dei fluidi**, che si occupa del moto dei fluidi considerando le forze in gioco. A differenza della cinematica, che descrive il movimento senza analizzarne le cause, la dinamica dei fluidi introduce il concetto di forza e la sua influenza sul comportamento del fluido.
Le forze che agiscono sui fluidi possono essere di diverso tipo, tra cui:
- **Forze di pressione**, che derivano dalle differenze di pressione all'interno del fluido stesso.
- **Forze viscose**, che si oppongono al moto del fluido e dipendono dalla sua viscosità.
- **Forze esterne**, come la forza di gravità o altre forze applicate dall'ambiente circostante.
Un esempio pratico di applicazione della dinamica dei fluidi si trova nel settore medico, dove la comprensione del flusso sanguigno è essenziale per diagnosticare e trattare malattie cardiovascolari.
### Idrostatica e la misurazione della pressione
![[image-643.png]]
Oggi ci concentreremo principalmente sull'**idrostatica**, cercando di recuperare e approfondire concetti fondamentali. Le leggi fondamentali dell’idrostatica includono:
- **Il principio di Pascal**, che afferma che un incremento di pressione in un fluido incomprimibile si trasmette uniformemente in tutte le direzioni.
- **Il principio di Archimede**, secondo cui un corpo immerso in un fluido riceve una spinta verso l’alto pari al peso del fluido spostato.
Una delle applicazioni pratiche di questi principi è la **misurazione della pressione** mediante strumenti come il **manometro a colonna di liquido**. Questo strumento sfrutta la relazione tra altezza di una colonna di fluido e pressione esercitata, fornendo una misura precisa della pressione all'interno di un sistema.
Matematicamente, la pressione esercitata da una colonna di liquido di altezza $h$ e densità $\rho$ è data dalla formula: $$P = \rho gh$$Dove $g$ rappresenta l'accelerazione gravitazionale. Questa equazione è alla base del funzionamento di numerosi dispositivi di misura della pressione in ambito industriale e medico.
#### Dinamica dei fluidi e forze sui condotti
Nella fluidodinamica applicata, è fondamentale comprendere le forze esercitate da un fluido in movimento sulle pareti dei condotti attraverso cui scorre. Nei sistemi reali, i tubi non sono sempre di sezione costante, e il comportamento del fluido può diventare estremamente complesso.
Per analizzare queste situazioni, introduciamo il concetto di **sforzo di taglio**, che si verifica quando una forza agisce tangenzialmente su una superficie. Se una forza $F$ viene applicata su un'area $A$, lo sforzo $\tau$ è dato da: $$\tau = \frac F A$$Differenziando tra **pressione** e **sforzo di taglio**, possiamo comprendere meglio il comportamento dei fluidi sia in condizioni statiche che dinamiche. La pressione agisce **perpendicolarmente** alle superfici, mentre lo sforzo di taglio agisce **parallelamente**, influenzando in modo significativo la dinamica dei fluidi viscosi.
Questi concetti risultano cruciali per l'analisi di problemi ingegneristici e scientifici, dove il comportamento dei fluidi determina il funzionamento di sistemi complessi, dalla progettazione di condotti industriali al flusso sanguigno nei vasi del corpo umano.
#### Concetto di sforzo e pressione
![[image-644.png]]
Lo **sforzo** è definito come la forza esercitata per unità di superficie. Tuttavia, quando si affronta questo concetto, è necessario prestare particolare attenzione a come viene applicata la forza. Se una forza viene esercitata su una superficie finita, il problema risiede nel fatto che si sta considerando un'azione distribuita su più punti, e non localizzata in un singolo punto della superficie.
Per evitare ambiguità, il concetto di sforzo deve essere riferito a una **superficie infinitesimale**, ovvero un'area così piccola da poter considerare la forza applicata come uniforme. Questo approccio è simile a quello utilizzato nella formulazione delle **equazioni di bilancio**, dove le grandezze sono definite in modo differenziale per garantire precisione nella descrizione del sistema.
#### Scomposizione della forza e tipologie di sforzo
Se consideriamo un elemento di superficie su cui agisce una forza $\text{F}$ questa può essere scomposta in due componenti fondamentali:
- **Componente normale**: perpendicolare alla superficie, spesso denominata **sforzo normale** e indicata come **pressione** quando il fluido è in quiete.
- **Componente tangenziale**: parallela alla superficie, chiamata **sforzo di taglio**.
Quindi, in presenza di un fluido fermo, la componente normale della forza è identificata con la pressione. Tuttavia, se il fluido è in movimento, lo **sforzo normale** non si limita alla sola pressione, ma include anche altri effetti dinamici.
#### Definizione matematica della pressione
![[image-645.png]]
La **pressione** può essere formalmente definita come il **limite** della forza applicata su una superficie quando l’area tende a zero: $$P = \lim_{ \Delta A \to 0 } \frac{\Delta F}{\Delta A}$$Dove:
- $P$ è la pressione
- $\Delta F$ è la forza infinitesimale esercitata
- $\Delta A$ è l'area infinitesimale su cui la forza agisce
Questa definizione assicura che la pressione sia una grandezza scalare ben definita, indipendente dalla forma della superficie su cui è applicata la forza.
#### Dimensioni della pressione e della forza
È importante comprendere la relazione tra forza e pressione in termini di unità di misura e dimensioni fisiche. La pressione si misura come rapporto tra una forza e un’area: $$[P] = \frac{\text{Forza}}{\text{Superficie}} = \text{Massa } \times \frac{\text{Accelerazione}}{\text{Lunghezza}^2}$$Questa distinzione è essenziale per evitare errori nei calcoli e per comprendere come trasformare le unità da una forma all’altra.
#### Forza di superficie e forze di volume
Nel contesto della meccanica dei fluidi, si distinguono due principali categorie di forze:
1. **Forze di superficie**: derivano da interazioni tra il fluido e una superficie solida o tra porzioni di fluido adiacenti. Esempi tipici sono le **forze di pressione** e gli **sforzi tangenziali** (forze viscose).
2. **Forze di volume**: agiscono su tutto il volume del fluido e dipendono dalla presenza di un **campo di forze** (ad esempio, il campo gravitazionale o il campo centrifugo).
Le **forze di volume** includono:
- **Forza gravitazionale**: $F=mg$, dove $g$ è l’accelerazione di gravità.
- **Forza centrifuga**: che agisce su un fluido in rotazione.
- **Forze elettromagnetiche**: che possono influenzare fluidi conduttori come i plasmi.
In generale, le **forze di volume** sono distribuite uniformemente all'interno del fluido, mentre le **forze di superficie** agiscono su interfacce e confini.
#### Sforzo di taglio e notazione tensoriale
Lo **sforzo di taglio** è una componente fondamentale negli studi di meccanica dei fluidi e può essere espresso attraverso una notazione tensoriale. L’identificazione delle componenti dello sforzo di taglio segue una convenzione precisa: $$\tau_{yx}$$Dove:
- L'**ultimo pedice** indica la direzione della **componente della forza**.
- Il **penultimo pedice** indica la direzione **normale alla superficie** su cui la forza agisce.
Ad esempio, $\tau_{yx}$ rappresenta lo sforzo di taglio **che si esercita su una superficie normale a $y$ e che ha una componente lungo $x$**.
Nel caso tridimensionale, il tensore degli sforzi ha **nove componenti**, suddivise in:
- **Tre componenti normali**: $\tau_{\text{xx}}, \tau_{\text{yy}}, \tau_{\text{zz}}$
- **Sei componenti di taglio**: $\tau_{\text{xy}}, \tau_{\text{xz}}, \tau_{\text{yx}}, \tau_{\text{yz}}, \tau_{\text{zx}}, \tau_{\text{zy}}$
Queste componenti sono essenziali per descrivere lo stato di sforzo di un fluido in un sistema tridimensionale e per risolvere problemi complessi in dinamica dei fluidi.
#### Tipologie di pressione e modalità di misurazione
![[image-646.png]]
La **pressione** è una grandezza fisica fondamentale che può essere misurata in modi differenti, a seconda del riferimento scelto. Esistono tre principali tipologie di pressione:
1. **Pressione assoluta**
2. **Pressione relativa (o gauge)**
3. **Pressione a vuoto**
##### Pressione assoluta
La **pressione assoluta** è la pressione misurata rispetto al **vuoto assoluto**. In altre parole, rappresenta la reale pressione esercitata da un fluido in un determinato punto, senza alcun riferimento alla pressione atmosferica. Si misura in **Pascal (Pa)** nel Sistema Internazionale (SI), ma può essere espressa anche in altre unità come bar o mmHg.
##### Pressione Gauge (relativa)
La **pressione gauge** (o **pressione relativa**) rappresenta la differenza tra la **pressione assoluta** e una pressione di riferimento. Solitamente, il valore di riferimento è la **pressione atmosferica locale**, motivo per cui questa misura viene spesso utilizzata per applicazioni pratiche.
Matematicamente: $$P_{\text{gauge}} = P_{\text{Assoluta}} - P_{\text{Atmosferica}}$$Ad esempio, quando si misura la pressione degli pneumatici di un'automobile, il valore riportato dallo strumento è una **pressione gauge**, poiché viene misurata rispetto alla pressione atmosferica e non rispetto al vuoto assoluto.
##### Pressione a vuoto
La **pressione a vuoto** indica quanto la pressione di un sistema sia inferiore alla pressione atmosferica. Si calcola come: $$P_{\text{vuoto}} = P_{\text{atmosferica}} - P_{\text{assoluta}}$$Se un sistema si trova in una condizione di **vuoto parziale**, la sua pressione sarà inferiore a quella atmosferica. Ad esempio, nei dispositivi di aspirazione o nei sistemi di vuoto industriali, si fa spesso riferimento a questa tipologia di pressione.
In alcuni strumenti di misura, è possibile distinguere immediatamente se la pressione misurata è assoluta o gauge attraverso una sigla:
- Se dopo l’unità di misura compare la lettera **"a"** (_absolute_), indica una **pressione assoluta**.
- Se compare la lettera **"g"** (_gauge_), indica una **pressione gauge**.
## Leggi fondamentali dell'idrostatica
L’idrostatica studia la distribuzione della pressione nei fluidi in equilibrio e si basa su due principi fondamentali:
1. **Il Principio di Pascal**
2. **L’Equazione Fondamentale dell’Idrostatica**
### Principio di pascal
![[image-647.png]]
Il **Principio di Pascal** afferma che una variazione di pressione applicata in un punto di un fluido incomprimibile si trasmette **in modo uniforme** a tutti i punti del fluido.
Questo principio è alla base del funzionamento di dispositivi come:
- **Freni idraulici**
- **Presse idrauliche**
- **Siringhe e pompe idrauliche**
Matematicamente, possiamo esprimerlo come: $$P_{1} = P_{2}$$Dove $P_{1}$ e $P_{2}$ rappresentano la pressione in due punti qualsiasi di un fluido in equilibrio. 
### Equazione fondamentale delll'idrostatica
L’**equazione fondamentale dell’idrostatica** descrive la variazione della pressione in un fluido in funzione della profondità. Supponiamo di avere un recipiente pieno di un fluido e consideriamo un sistema di riferimento cartesiano con l'asse $z$ orientato verso l'alto. La variazione di pressione con la profondità è data da: $$\frac{dP}{dz} = - \rho g$$Integrando questa equazione tra due punti a diverse profondità $z_{1}$ e $z_{2}$, otteniamo la relazione: $$P_{2} = P_{1} + \rho g(h_{1} - h_{2})$$Dove:
- $P_{1}$ è la pressione alla profondità $h_{1}$
- $P_{2}$ è la pressione alla profondità $h_{2}$
- $\rho$ la densità del fluido
- $g$ l'accelerazione di gravità
- $h_{1}$ e $h_{2}$ sono le latezze dal fondo del recipiente
Questa equazione spiega perché la pressione aumenta con la profondità: maggiore è la colonna di fluido sovrastante, maggiore sarà il peso del fluido che preme sulla superficie sottostante.
#### Distribuzione della pressione nei fluidi
Un concetto chiave dell’idrostatica è che **la pressione in un fluido a riposo è la stessa a parità di profondità**. Questo significa che, se ci spostiamo orizzontalmente su un piano ad una stessa quota nel fluido, la pressione rimane invariata.
Tuttavia, se ci muoviamo **verticalmente**, la pressione cambia a causa dell'effetto della gravità. Se scendiamo nel fluido, la pressione **aumenta**, mentre se saliamo verso la superficie libera, la pressione **diminuisce**.
Questo fenomeno ha importanti implicazioni pratiche, come ad esempio:
- **Aumento della pressione subacquea**: più si scende in profondità, maggiore è la pressione esercitata dall'acqua.
- **Variazione della pressione atmosferica con l’altitudine**: a maggiore altitudine, la pressione atmosferica diminuisce perché vi è meno massa d’aria sovrastante.
#### Esempi applicativi
Vediamo alcuni esempi pratici che mostrano come questi principi siano utilizzati nella vita quotidiana e in ambito scientifico:
1. **Misurazione della pressione nelle gomme dell’auto**
    - Lo strumento misura la **pressione gauge**, che esprime la differenza tra la pressione interna del pneumatico e la pressione atmosferica.
    - Per ottenere la **pressione assoluta**, si deve sommare la pressione atmosferica locale alla pressione gauge.
2. **Pressione nei serbatoi d’acqua**
    - L’acqua nei serbatoi in cima agli edifici ha una pressione inferiore rispetto a quella nei tubi vicini al suolo, a causa della variazione della pressione con la profondità.
3. **Immersioni subacquee**
    - I subacquei devono tenere conto dell’aumento della pressione con la profondità per evitare problemi di decompressione.
#### Densità, peso specifico e introduzione alla legge di Pascal
Uno degli aspetti fondamentali nello studio dell’idrostatica è la relazione tra **densità**, **peso specifico** e **pressione**. La densità di un fluido è definita come la massa per unità di volume: $$\rho = \frac{m}{V}$$Dove:
- $\rho$ è la densità
- $m$ la massa
- $V$ è il volume
Il **peso specifico** è invece il prodotto della densità per l’accelerazione di gravità $g$: $$\gamma = \rho g$$Dove:
- $\gamma$ è il peso specifico
- $g$ è l'accelerazione gravitazionale
Questa relazione permette di comprendere come la pressione nei fluidi sia influenzata dalla profondità e dalla densità del fluido stesso.
### Dimostrazione della legge di Pascal
Per giustificare il **Principio di Pascal**, consideriamo un fluido contenuto all'interno di un recipiente. Supponiamo di analizzare un piccolo elemento di fluido situato a una certa profondità rispetto al **pelo libero** della superficie.
Per descrivere il problema, scegliamo un sistema di riferimento cartesiano con assi **X, Y e Z**. Dal momento che sappiamo che la pressione è uniforme in tutte le direzioni a una data profondità, possiamo considerare un piano di riferimento che passa attraverso un punto del fluido e analizzare un **cuneo elementare** all'interno del fluido.
#### Descrizione del cuneo elementare
Un **cuneo elementare** è un piccolo elemento di fluido con dimensioni infinitesimali in $x$ e $y$, descritto da:
- **Altezza** $dy$
- **Larghezza** $dx$
- **Superficie inclinata** di lunghezza $ds$
Se assumiamo che il fluido sia in **quiete**, significa che la somma delle forze agenti su di esso deve essere nulla, in accordo con la **seconda legge della dinamica** di Newton.
#### Forze agenti sul cuneo elementare
![[image-648.png]]
##### Forze di superficie
Le **forze di superficie** derivano dalla pressione esercitata dal fluido circostante sulle facce del cuneo. Consideriamo le forze agenti sulle tre superfici principali:
1. **Superficie verticale (normale all'asse X)**
	1. Su questa superficie agisce la **pressione** $P_{x}$
	2. L'area su cui agisce è $dy \cdot 1$
	3. La forza esercitata sarà: $$F_{x} = P_{x} \cdot (dy \cdot 1)$$
2. **Superficie orizzontale (normale all'asse Y)**: 
	1. Qui agisce la **pressione** $P_{y}$
	2. L'area è $dx \cdot 1$
	3. La forza esercitata sarà: $$F_{y} = P_{y} \cdot (dx \cdot 1)$$
3. Superficie inclinata (normale alla direzione $s$)
	1. La pressione che agisce è indicata come $P_{s}$
	2. L'area della superficie è $ds \cdot 1$
	3. La forza esercitata sarà: $$F_{s} = P_{s} \cdot (ds \cdot 1)$$
##### Forza di volume (gravità)
Oltre alle forze di superficie, dobbiamo considerare anche la **forza peso** dovuta alla gravità.
- La massa del cuneo elementare è: $$m = \rho \cdot V$$
- Il volume del cuneo è dato dall'area del triangolo per lo spessore 1: $$V = \frac{dx \cdot dy}{2} \cdot 1$$
- La forza di gravità agente sul cuneo sarà quindi: $$F_{g} = mg = \rho g \cdot \frac{dx \cdot dy}{2}$$
Questa forza è diretta **verso il basso** lungo l'asse $y$
#### Equilibrio delle forze e derivazione della legge di pascal
Poiché il fluido è in equilibrio statico, la somma vettoriale delle forze deve essere nulla: $$\sum F = 0$$Consideriamo l'equilibrio lungo le diverse direzioni
##### Equilibrio lungo l'asse X
La componente delle forze lungo $x$ porta alla relazione: $$P_{x} \cdot (dy \cdot 1) = P_{s} \cdot (ds \cdot 1) \cdot \cos \theta$$
##### Equilibrio lungo l'asse Y
L'equilibrio lungo $y$ considera le forza di pressione e la forza peso: $$P_{y} \cdot (dx \cdot 1) + \rho g \frac{{dx \cdot dy}}{2} = P_{s} \cdot (ds \cdot 1) \cdot \sin \theta$$Dividendo entrambi i membri per $dx \cdot dy$ e considerando che per piccoli angoli si può approssimare $ds ≈ dx$, si ottiene che la variazione di pressione in un fluido in quiete dipende solo dalla **profondità**: $$\frac{dP}{dy} = -\rho g$$Integrando rispetto alla profondità: $$P = P_{0} + \rho g h$$Dove $P_{0}$ è la pressione alla superficie libera del fluido.
Il **Principio di Pascal** afferma che:  
![[image-649.png]]
_"In un fluido in equilibrio, una variazione di pressione applicata in un punto si trasmette uniformemente in tutte le direzioni."_
Da questa legge derivano numerose applicazioni pratiche:
- **Presse idrauliche**: sfruttano la trasmissione uniforme della pressione per moltiplicare la forza applicata.
- **Freni idraulici**: funzionano trasferendo pressione da un pistone all’altro attraverso un fluido incomprimibile.
- **Strumenti di misurazione della pressione**: come i manometri e i barometri, che si basano sulla variazione della pressione con la profondità.
La relazione tra pressione e profondità spiegata dall’**equazione dell’idrostatica** consente di calcolare le forze esercitate dai fluidi nei serbatoi, nelle condotte e persino nel corpo umano, ad esempio nel sistema circolatorio.
#### Equilibrio delle forze in un fluido: analisi del cuneo elementare
Nella derivazione della **legge di Pascal**, abbiamo introdotto il concetto di **cuneo elementare** di fluido, un piccolo volume infinitesimale su cui analizziamo le forze agenti. Per garantire l'equilibrio statico del fluido, dobbiamo imporre che la somma delle forze in ogni direzione sia nulla.
#### Bilancio delle forze lungo asse X
Per determinare l'equilibrio lungo l'asse $x$, considerando le forze che agiscono sul cuneo elementare e che hanno una componente lungo questa direzione. Le forze in gioco sono:
- **Forza di pressione sulla superficie verticale (normale a $x$)**
- **Forza di pressione sulla superficie inclinata (normale a $s$)**
Poiché la **forza peso** agisce lungo l'asse $y$, non ha componenti lungo $x$ e quindi non influisce nel bilancio delle forze lungo questa direzione.
##### Equazione dell'equilibrio lungo X
Siano:
- $P_{x}$ la pressione che agisce sulla superficie normale a $x$
- $P_{s}$ la pressione sulla superficie inclinata
- $\theta$ l'angolo tra la superficie inclinata e l'asse $x$
- $dS$ la lunghezza della superficie inclinata
- $dx$ e $dy$ le dimensioni infinitesime del cuneo
La forza dovuta alla pressione sulla superficie verticale è: $$F_{x} = P_{x} \cdot (dy \cdot 1)$$Sulla superficie inclinata, la forza è: $$F_{s} = P_{s} \cdot (dS \cdot 1)$$Questa forza ha una componente lungo $x$ data da: $$F_{s}^x = P_{s} \cdot (dS \cdot 1) \cos \theta$$Imponente l'equilibrio lungo asse $x$: $$P_{x} \cdot (dy \cdot 1) = P_{s} \cdot (dS \cdot 1)\cos \theta$$Utilizzando la relazione trigonometrica $dS \cos \theta = dy$, sostituiamo e otteniamo: $$P_{x} = P_{s}$$Questa equazione dimostra che la pressione è **costante lungo l'asse X**, confermando che in un fluido in quiete la pressione si distribuisce uniformemente in tutte le direzioni orizzontali.
#### Bilancio delle forze lungo asse Y
Passiamo ora al bilancio delle forze lungo l’asse $y$. Qui consideriamo: 
- La forza di pressione sulla superficie orizzontale (normale a $y$), indicata come $P_{y}$
- **La forza di pressione sulla superficie inclinata**, che ha una componente lungo $y$
- **La forza peso del fluido contenuto nel cuneo elementare**.
##### Equazione dell'equilibrio lungo Y
La forza sulla superficie normale a $y$ è: $$F_{y} = P_{y} \cdot (dx \cdot 1)$$La componente della forza sulla superficie inclinata lungo $y$ è: $$F_{s}^y = P_{s} \cdot (dS \cdot 1) \sin \theta$$La forza peso è data da: $$F_{g} = \rho g \cdot \left( dx \cdot \frac{dy}{2} \cdot 1 \right)$$Imponendo l'equilibrio lungo l'asse $y$: $$P_{y} \cdot (dx \cdot 1) - \rho g \cdot \left( \frac{{dx \cdot dy}}{2} \cdot 1 \right) = P_{s} \cdot (dS \cdot 1)\sin \theta$$Sostituendo la relazione trigonometrica $dS \sin \theta = dx$, otteniamo: $$P_{y} = P_{s} + \rho g \frac{dy}{2}$$Questa equazione ci mostra che la pressione **aumenta con la profondità** e conferma l’equazione dell’idrostatica: $$\frac{dP}{dy} = -\rho g$$
#### Validazione della legge di Pascal
Attraverso l’analisi delle forze agenti sul cuneo elementare, abbiamo ottenuto due risultati chiave:
1. **La pressione è costante lungo l’asse orizzontale (X e Z).**
2. **La pressione varia lungo la direzione verticale (Y), aumentando con la profondità secondo la relazione** $P = P_{0} + \rho g h$
Questi risultati confermano il **Principio di Pascal**, secondo cui **qualsiasi variazione di pressione in un fluido si trasmette uniformemente in tutte le direzioni**.
### Applicazioni pratiche della legge di Pascal
Il principio di Pascal ha numerose applicazioni pratiche, tra cui:
1. **Presse idrauliche**
    - Un piccolo aumento di pressione in un cilindro si trasmette uniformemente, permettendo di moltiplicare la forza applicata.
    - Formula: $$F_{2} = \frac {A_{2} } {A_{1}} F_{1} $$Dove $A_{1}$ e $A_{2}$ sono le aree dei pistoni, e $F_{1}$ e $F_{2}$ sono le forze corrispondenti
2. **Freni idraulici**
    - Un piccolo pedale aziona un fluido incomprimibile che trasmette uniformemente la pressione ai freni.
3. **Sollevatori idraulici**
    - Utilizzati in meccanica automobilistica per sollevare veicoli con uno sforzo ridotto.
4. **Sistemi di trasporto del sangue nel corpo umano**
    - Il cuore genera una pressione che si trasmette uniformemente attraverso il sistema circolatorio.
#### Principio di Pascal
Abbiamo stabilito che in un fluido in quiete la pressione a una determinata profondità è uniforme in tutte le direzioni. Ora, analizziamo il significato pratico di questo principio e come esso permetta di moltiplicare le forze attraverso dispositivi idraulici.
##### Bilancio delle forze e trascurabilità dei termini infinitesimi
Quando analizziamo le forze che agiscono su un piccolo elemento di fluido, dobbiamo considerare che i termini contenenti prodotti di quantità infinitesime (come $dx \cdot dy$ o $dx \cdot ds$) sono trascurabili rispetto ai termini di ordine inferiore. Questo perché il loro valore diventa estremamente piccolo e non influisce significativamente sull’equilibrio delle forze.
Dunque, semplificando le equazioni, otteniamo che la **pressione è la stessa a una data profondità**, indipendentemente dalla direzione in cui viene considerata. Questo risultato conferma il **Principio di Pascal**, che afferma che **qualsiasi variazione di pressione applicata in un punto di un fluido in equilibrio si trasmette uniformemente in tutte le direzioni**.
#### Applicazione: sollevamento idraulico
Un’applicazione diretta del Principio di Pascal è il **sollevamento idraulico**, che consente di moltiplicare la forza applicata grazie alla trasmissione uniforme della pressione in un fluido.
##### Come funziona il sollevamento idraulico
Supponiamo di avere un sistema composto da **due pistoni collegati** da un fluido incomprimibile. Se il fluido è alla stessa profondità in entrambi i cilindri, la **pressione** in entrambi i punti sarà la stessa: $$P_{1} = P_{2}$$Dato che la pressione è il rapporto tra forza e superficie $$\frac{F_{1}}{A_{1}} = \frac{F_{2}}{A_{2}}$$Dove:
- $F_{1}$ è la forza applicata sul pistone più piccolo
- $A_{1}$ è la superficie del pistone più piccolo
- $F_{2}$ è la forza risultante sul pistone più grande
- $A_{2}$ è la superficie del pistone più grande.
Da questa relazione possiamo ricavare la forza moltiplicata: $$F_{2} = F_{1} \cdot \frac{A_{2}}{A_{1}}$$Se la superficie del pistone grande è **10 volte maggiore** di quella del pistone piccolo, la forza risultante sarà **10 volte maggiore** della forza applicata. Questo spiega perché una persona può **sollevare un'auto** con uno sforzo relativamente piccolo in un sollevatore idraulico.
#### Vantaggio meccanico e limiti del modello ideale
![[image-650.png]]
Il **vantaggio meccanico** di un sistema idraulico è dato dal rapporto tra le superfici dei pistoni. Tuttavia, nella realtà ci sono alcuni fattori che influenzano l'efficienza del sistema:
- **Attrito nei cilindri**
- **Viscosità del fluido**
- **Perdite di carico nei condotti**
Questi effetti riducono l'efficienza reale del sistema rispetto al modello ideale. Tuttavia, il principio di Pascal rimane valido e rappresenta la base per la progettazione di sistemi idraulici.
#### Variazione della pressione con la profondità: legge dell'idrostatica
Abbiamo visto che la pressione è uniforme a una determinata profondità. Ora analizziamo come essa **varia verticalmente** all'interno di un fluido.
##### Consideriamo un volume elementare
![[image-651.png]]
Per determinare la variazione della pressione con la profondità, prendiamo un **elemento di fluido a forma di cilindro** con:
- **Base di area** $A$
- **Altezza infinitesima** $dZ$
Sappiamo che la pressione agisce sulle **due basi** dell'elemento:
- Sulla **base superiore**, la pressione è $P$
- Sulla **base inferiore**, la pressione è $P + dP$, con $dP$ che rappresenta la variazione infinitesima di pressione
Oltre alle forze di pressione, dobbiamo considerare la forza peso dell'elemento fluido: $$F_{g} = \rho g AdZ$$Dove $\rho$ è la densità del fluido e $g$ l'accelerazione di gravità.
Imponendo l'equilibrio delle forze lungo $Z$: $$(P + dP)A - PA - \rho g AdZ = 0$$Dividendo tutto per $A$: $$dP = \rho g dZ$$Integrando questa equazione tra un punto generico $Z$ e la superficie libera $Z_{0}$, otteniamo la **legge fondamentale dell'idrostatica**: $$P = P_{0} + \rho g h$$Dove:
- $P_{0}$ è la pressione atmosferica alla superficie libera
- $h$ è la profondità del fluido
Questa relazione mostra che **la pressione aumenta con la profondità** a causa del peso della colonna di fluido sovrastante.
#### Bilancio delle forze in un fluido e derivazione della legge dell'idrostatica
Abbiamo stabilito che in un fluido in quiete, la pressione varia con la profondità e si distribuisce uniformemente in tutte le direzioni. Ora analizziamo il bilancio delle forze agenti su un **elemento infinitesimale di fluido** per derivare la **legge fondamentale dell’idrostatica**.
##### Equilibrio delle forze lungo l'asse Z
Consideriamo un **elemento di fluido cilindrico infinitesimale** con:
- **Base di area** $dA$
- **Altezza infinitesima** $dZ$
Poiché il fluido è in **quiete**, le forze agenti devono essere in **equilibrio statico**. Analizziamo ora le forze che agiscono su questo volume elementare lungo l'asse verticale $Z$
##### Forze agenti
1. **Pressione sulla superficie superiore**
	1. La pressione alla quota $Z$ agisce dall'alto verso il basso
	2. La forza corrispondente è: $$F_{\text{sup}} = P(Z) \cdot dA$$
2. **Pressione sulla superficie inferiore**
	1. Alla base inferiore, situata a $Z + dZ$, la pressione sarà leggermente diversa a causa della variazione con la profondità
	2. Se la pressione varia con la profondità secondo $\frac{\partial P}{\partial Z}$, allora: $$P(Z + dZ) = P(Z) + \frac{\partial P}{\partial Z}dZ$$La forza corrispondente sarà: $$F_{\text{inf}} = P(Z + dZ) \cdot dA$$
3. **Forza Peso dell’Elemento di Fluido**
	1. La forza peso è data da: $$F_{g} = \rho g V$$
	2. Poiché il volume del cilindro elementare è $dV = dA \cdot dZ$, la forza peso diventa: $$F_{g} = \rho g d A dZ$$
#### Equazione di equilibrio
Poiché il fluido è statico, la somma delle forze lungo $Z$ deve essere nulla: $$F_{\text{inf}} - F_{\text{sup}} - F_{g} = 0$$Sostituendo le espressioni: $$(P(Z) + \frac{\partial P}{\partial Z}dZ)dA - P(Z)dA - \rho g dA dZ = 0$$Semplificando: $$\frac{\partial P}{\partial Z}dZ \cdot dA - \rho g dAdZ = 0$$Dividendo entrambi i termini per $dAdZ$: $$\frac{\partial P}{\partial Z} = -\rho g$$Questa è **l’equazione differenziale fondamentale dell’idrostatica**, che mostra che la pressione varia con la profondità in modo proporzionale alla densità del fluido e alla gravità.
##### Integrazione dell'equazione e derivazione della legge dell'idrostatica
![[image-652.png]]
Integrando entrambi i membri rispetto a $Z$ tra la superficie libera ($Z = 0$) e una profondità generica $Z$: $$\int_{P_{0}}^P dP = -\int_{0}^Z \rho g dZ$$In un fluido a densità costante ($\rho$ indipendente dalla profondità), possiamo portarlo fuori dall'integrale: $$P - P_{0} = -\rho g(Z - 0)$$Da cui otteniamo: $$P = P_{0} + \rho g Z$$Questa è la **legge dell’idrostatica**, che descrive come la pressione cresce con la profondità nel fluido.
![[image-653.png]]
##### Interpretazione della legge dell'idrostatica
La relazione $P = P_{0} +  \rho g Z$ ci dice che: 
1. La pressione **aumenta linearmente** con la profondità.
2. La pressione a una certa quota $Z$ dipende dalla pressione alla superficie $P_{0}$​ (solitamente la pressione atmosferica) e dal peso della colonna di fluido sovrastante.
3. Se il fluido è **incompressibile**, la variazione della pressione è costante con la profondità.
##### Esempi e applicazioni
1. **Pressione nelle profondità marine**
	Nell’acqua di mare, la pressione aumenta con la profondità. Se la pressione atmosferica in superficie è $P_{0} = 1$ atm, a una profondità di **10 m**, la pressione sarà:
	$$P = 1 \text{ atm} + (1000 \text{ kg/m}^3) (9.81 \text{ m/s}^2) (10 \text{ m})$$
	che corrisponde a circa **2 atm** (una pressione doppia rispetto alla superficie).
2. **Barometri e Misurazione della Pressione Atmosferica**
	Il **barometro a mercurio** sfrutta la legge dell’idrostatica per misurare la pressione atmosferica, che sostiene una colonna di mercurio alta circa **76 cm**.
3. **Sistemi Idraulici e Dighe**
	Nelle **dighe**, la pressione dell’acqua aumenta con la profondità, motivo per cui le pareti devono essere più spesse alla base rispetto alla sommità.
##### Variazioni della pressione con la profondità e il peso specifico del fluido
Abbiamo visto che la **pressione in un fluido in quiete aumenta proporzionalmente alla profondità**. Questo significa che a una distanza $z$ dal pelo libero del fluido, la pressione è data dalla formula: $$P = P_{0} + \rho g z$$Dove:
- $P_{0}$ è la pressione alla superficie (generalmente la pressione atmosferica),
- $\rho$ la densità del fluido
- $g$ l'accelerazione di gravità
- $z$ la profondità del fluido
Il coefficiente di proporzionalità $\gamma = \rho g$ è noto come **peso specifico del fluido**, che rappresenta la forza per unità di volume esercitata dalla gravità su quel fluido.
##### Misurare la pressione attraverso un battente di liquido
Una conseguenza importante di questa relazione è che possiamo **misurare la pressione conoscendo l’altezza di una colonna di fluido**, un principio alla base dei **manometri**.
Un esempio tipico è la **misurazione della pressione atmosferica** utilizzando un **barometro a mercurio**. La pressione atmosferica standard è in grado di sostenere una colonna di mercurio alta circa **760 mm**. Questo significa che possiamo calcolare la pressione atmosferica con la relazione: $$P_{\text{atm}} = \rho g h$$Dove $h$ è l'altezza della colonna di liquido
**Esercizio pratico:**  
Se volessimo misurare la pressione con un **manometro ad acqua**, di quale altezza dovrebbe essere la colonna d'acqua per rappresentare una pressione di **1 atm**?
Sapendo che la densità dell'acqua è molto inferiore a quella del mercurio, otteniamo: $$h_{\text{acqua}} = h_{Hg} \cdot \frac{\rho_{Hg}}{\rho_{h_{2}O}}$$Poiché la densità del mercurio è circa **13.6 volte maggiore** di quella dell’acqua, per misurare la stessa pressione atmosferica con un tubo pieno d’acqua, la colonna dovrebbe essere alta **circa 10,3 metri**!
##### Variazione della pressione atmosferica
Abbiamo visto che nei liquidi la densità può essere considerata **costante**, ma quando si parla di **gas**, la situazione è più complessa. L’aria è un gas comprimibile, quindi la sua densità varia con l’altitudine.
Per stimare la pressione a quote elevate, dobbiamo considerare la **legge dei gas perfetti**: $PV = nRT$
Poiché la pressione dipende anche dalla temperatura, un modello più accurato deve includere la variazione della temperatura con l'altitudine. Ad esempio, sulla **vetta dell’Everest (8.848 m)**, la pressione atmosferica è circa **un terzo** di quella al livello del mare.
#### Strumenti per la misurazione della pressione
![[image-654.png]]
Abbiamo visto che la pressione può essere misurata utilizzando il principio del **battente di liquido**. Gli strumenti più comuni per la misurazione della pressione includono:
1. **Manometri a liquido**
    - Basati sulla misura dell’altezza di una colonna di fluido.
    - Un esempio è il **manometro a U**, che confronta la pressione di un gas con la pressione atmosferica.
2. **Manometri meccanici**
    - Utilizzano **elementi elastici** come molle o membrane deformabili per misurare la pressione.
    - Un esempio è il **manometro Bourdon**, che impiega un tubo metallico deformabile.
3. **Barometri**
    - Strumenti per la misurazione della pressione atmosferica.
    - Il **barometro a mercurio** sfrutta l’equilibrio tra la pressione atmosferica e una colonna di mercurio.
##### Esempio pratico: piezometro
![[image-655.png]]
Uno strumento semplice per misurare la pressione in un serbatoio di liquido è il **piezometro**. Funziona secondo il principio del battente di liquido:
- Si collega un tubo verticale a un serbatoio contenente un liquido.
- Il liquido risale nel tubo fino a raggiungere un’altezza **proporzionale alla pressione nel serbatoio**.
- Misurando l’altezza della colonna, possiamo determinare la pressione usando la relazione: $$P = \rho g h$$
Questo principio è alla base di molti strumenti di misura, incluso lo **sfigmomanometro**, utilizzato in medicina per misurare la pressione arteriosa.
#### Misurazione della pressione con il manometro a U
![[image-656.png]]
Abbiamo visto che la **legge dell’idrostatica** consente di calcolare la pressione in un fluido in funzione della profondità. Questo principio è alla base dei **manometri**, strumenti utilizzati per misurare la pressione nei fluidi.
Uno dei tipi più comuni è il **manometro a U**, che sfrutta una colonna di liquido per determinare la differenza di pressione tra due punti di un sistema.
#### Struttura e funzionamento del manometro a U
Un **manometro a U** è costituito da un tubo curvato a forma di **U**, contenente un fluido di misura, spesso **mercurio** o **olio manometrico**. Il tubo ha:
- **Un’estremità collegata a un serbatoio o a un sistema di cui vogliamo misurare la pressione**.
- **Un’altra estremità che può essere aperta all’atmosfera o collegata a un altro serbatoio**.
Quando la pressione nel serbatoio è **maggiore** della pressione atmosferica, il fluido nel manometro si sposta, creando un dislivello tra i due rami del tubo. La differenza di altezza $h$ della colonna di liquido è direttamente proporzionale alla **differenza di pressione** tra i due lati del manometro.
#### Applicazione della legge dell'idrostatica
Per determinare la pressione in un serbatoio con un manometro a U, si applica la **legge dell’idrostatica**, scegliendo un **piano di riferimento**.
Per comodità, si sceglie un piano orizzontale passante per il livello più basso della colonna di fluido nei due rami del manometro. A questa quota, la pressione deve essere **uguale nei due rami**, perché il fluido è statico e alla stessa altezza.
#### Equazione della pressione nel manometro a U
Sia $P_{A}$ la pressione nel primo serbatoio e **$P_B$** la pressione nel secondo serbatoio o la pressione atmosferica, se il tubo è aperto.
Dal lato **sinistro** del manometro, la pressione è data da: $$P_{A} + \rho_{1}gh_{1}$$dove:
- $P_A$​ è la pressione nel serbatoio collegato al ramo sinistro,
- $\rho_1$​ è la densità del fluido contenuto nel serbatoio,
- $h_1$​ è l’altezza della colonna di fluido nel ramo sinistro.
Dal lato **destro**, la pressione è: $$P_{B} + p_{2}gh_{2}$$Dove:
- $P_{B}$ è la pressione nel serbatoio collegato al ramo destro (o pressione atmosferica)
- $\rho_{2}$ è la densità del fluido nel ramo destro
- $h_{2}$ è l'altezza della colonna di fluido nel ramo destro.
Poiché le pressioni devono essere uguali alla quota di riferimento: $$P_{A} + \rho_{1} g h_{1} = P_{B} + \rho_{2}gh_{2}$$Questa equazione consente di determinare la **differenza di pressione tra due punti del sistema**, data dal dislivello della colonna di fluido nel manometro.
#### Caso particolare: misurazione della pressione relativa rispetto l'atmosfera
Se uno dei due rami del manometro è **aperto all’atmosfera**, allora la pressione in quel punto è semplicemente $P_{\text{atm}}$. In questo caso, l'equazione diventa: $$P_{A} = P_{\text{atm}} + \rho g h$$Dove $h$ è l'altezza della colonna di fluido nel tubo.
Se $P_{A}$ è **maggiore** di $P_{\text{atm}}$, il fluido si sposterà nel manometro, indicando una **pressione positiva** rispetto all'atmosfera. Se $P_{A}$ è **minore** di $P_{\text{atm}}$, si osserverà un abbassamento della colonna nel ramo sinistro e una salita nel ramo destro, indicando una **pressione negativa** (o vuoto).
#### Esempio: lo sfigmomanometro
Uno degli esempi più comuni di utilizzo di un manometro a liquido è lo **sfigmomanometro**, lo strumento utilizzato per misurare la **pressione arteriosa**.
- Il **mercurio** viene utilizzato perché ha un’elevata densità, consentendo di misurare alte pressioni con colonne di liquido relativamente basse.
- La pressione arteriosa viene espressa in **mmHg (millimetri di mercurio)**, ad esempio:
    - **120 mmHg** (pressione sistolica)
    - **80 mmHg** (pressione diastolica)
Se lo stesso strumento utilizzasse **acqua** al posto del mercurio, la colonna d’acqua dovrebbe essere **circa 13,6 volte più alta**, rendendo la misurazione poco pratica.
##### Manometro differenziale e sfigmomanometro: misurazione della pressione
Abbiamo visto che i **manometri** sfruttano il principio dell’idrostatica per determinare la pressione di un fluido attraverso la misura dell’altezza di una colonna di liquido. Un caso particolare è il **manometro differenziale**, che consente di misurare la differenza di pressione tra due punti.
#### Manometro differenziale
![[image-659.png]]
Il **manometro differenziale** è uno strumento che fornisce la **differenza di pressione** tra due serbatoi o due punti di un sistema. Conoscendo:
- **Altezza della colonna di liquido** $h$
- **Il peso specifico del fluido di misura** $\gamma$
Possiamo determinare la differenza di pressione tra i due serbatoi applicando la **legge dell’idrostatica**: $$\Delta P = \gamma h$$Se il fluido di misura è **mercurio**, avremo una colonna più corta rispetto all'uso di un fluido più leggero, come l'acqua.
#### Caso dello sfigmomanometro
Lo **sfigmomanometro** è un tipo particolare di manometro che misura la pressione arteriosa. La differenza principale rispetto a un manometro differenziale è che **un’estremità è aperta all’atmosfera**.
Di conseguenza, il **secondo ramo del manometro** misura semplicemente la **pressione atmosferica**, mentre il primo ramo è collegato al sistema circolatorio.
Poiché il fluido utilizzato è il **mercurio**, la pressione arteriosa può essere determinata dalla relazione: $$P_{\text{arteriosa}} = \rho_{Hg}gh$$Dove:
- $\rho_{Hg}$ è la densità del mercurio
- $g$ l'accelerazione gravitazionale
- $h$ l'altezza della colonna di mercurio nel tubo
Lo **sfigmomanometro misura la pressione gauge**, ossia la **differenza di pressione rispetto alla pressione atmosferica**.
##### Perchè si può trascurare il peso specifico dell'aria
Nel caso dello **sfigmomanometro**, il fluido che si trova sopra il mercurio nei due rami è **aria**. Tuttavia, il **peso specifico dell’aria** è estremamente basso rispetto a quello del mercurio.
Infatti, la densità dell’aria è circa **1.2 kg/m³**, mentre quella del mercurio è **13.600 kg/m³**. La differenza è così grande che il peso dell'aria è **trascurabile** rispetto al peso della colonna di mercurio.
Questo è il motivo per cui **nell’equazione del manometro non si tiene conto dell’aria sopra il mercurio**: la sua influenza è insignificante.
##### Come migliorare la precisione della misura
Se si desidera una misura più accurata della pressione **differenziale**, si possono adottare due strategie:
1. **Usare un fluido con peso specifico minore**
    - Se al posto del mercurio si utilizza un fluido con peso specifico inferiore, la colonna sarà più alta per la stessa differenza di pressione, rendendo la misura più sensibile.
    - Ad esempio, **l'acqua richiederebbe una colonna di circa 10,3 metri per misurare 1 atmosfera**, mentre con il mercurio bastano **760 mm**.
2. **Utilizzare un tubo inclinato**
    - Se un ramo del manometro non è **verticale**, ma inclinato con un certo angolo, il liquido di misura deve percorrere una distanza maggiore lungo il tubo.
    - Questo aumenta la **sensibilità della misura**, perché piccoli spostamenti del fluido corrispondono a variazioni più evidenti lungo il tubo inclinato
Questa configurazione è chiamata **manometro inclinato** ed è spesso usata per misurazioni ad alta precisione.
# Definizione di flussi e equazioni di bilancio
![[image-660.png]]
La fluidodinamica si occupa dello studio del moto dei fluidi, descrivendone il comportamento attraverso equazioni matematiche. Uno dei primi passi per formulare un modello quantitativo del moto di un fluido è scrivere l’**equazione di continuità**, che esprime la conservazione della massa.
Successivamente, introdurremo equazioni che correlano **pressione, velocità e quota** in un fluido in movimento. Inizialmente, analizzeremo **casi ideali**, in cui il fluido non perde energia per effetto della viscosità. In seguito, estenderemo il modello per includere **effetti dissipativi** come l’attrito e le perdite di energia viscose.
## Definizione di flusso e tipologie di moto
Per comprendere il comportamento dei fluidi in movimento, dobbiamo introdurre alcuni concetti fondamentali, che useremo per caratterizzare il tipo di moto e le sue proprietà.
### Flusso viscoso e flusso ideale
![[image-661.png]]
- **Flusso viscoso**: è il caso reale di un fluido che, scorrendo, subisce perdite di energia dovute alla **viscosità**. In teoria, ogni fluido reale è viscoso.
- **Flusso ideale (o inviscido)**: è un modello semplificato in cui trascuriamo le perdite di energia per effetto della viscosità. Questo modello è utile in situazioni in cui gli effetti viscosi sono limitati a **strati sottili** vicino alle pareti, mentre nel resto del fluido si può assumere un comportamento ideale.
Un esempio pratico è il moto dell’aria in un **tubo molto grande**: lontano dalle pareti, si possono trascurare gli effetti viscosi, mentre vicino alle pareti si formano strati di fluido influenzati dall'attrito.
### Flusso interno e flusso esterno
- **Flusso interno**: si verifica quando il fluido è completamente confinato da pareti solide, come nel caso di un fluido che scorre in un tubo.
- **Flusso esterno**: riguarda il moto di un fluido attorno a un oggetto solido, come l’aria che scorre attorno all’ala di un aereo.
Un esempio di **flusso esterno** si trova negli **ossigenatori**, dispositivi in cui il **sangue scorre all’esterno di una membrana**, permettendo lo scambio di gas.
### Flusso uniforme e non uniforme
![[image-662.png]]
- **Flusso uniforme**: si ha quando la velocità del fluido è **costante** in ogni punto dello spazio.
- **Flusso non uniforme**: la velocità varia da punto a punto all’interno del fluido.
Se un fluido scorre in un tubo con **diametro costante** e con **profilo di velocità uniforme**, diremo che il flusso è uniforme. Se invece il diametro del tubo cambia lungo il percorso, il flusso sarà **non uniforme** perché la velocità varierà in funzione della posizione.
### Flusso stazionario e transitorio
- **Flusso stazionario**: la velocità e la pressione possono variare nello spazio, ma rimangono **costanti nel tempo**.
- **Flusso transitorio (o non stazionario)**: la velocità e la pressione cambiano **anche nel tempo**.
Un esempio di flusso **stazionario** è il moto dell’acqua in un fiume con portata costante nel tempo. Un esempio di **flusso transitorio** è il moto dell’aria durante un’onda d’urto o il flusso sanguigno durante una pulsazione cardiaca.
### Concetto di campo di moto
Quando parliamo di **campo di moto**, ci riferiamo alla distribuzione della **velocità e della pressione** in ogni punto del fluido.
Se consideriamo un fluido che scorre in un tubo, possiamo descrivere il suo campo di moto indicando:
- **Velocità**: come varia la velocità del fluido nei diversi punti del tubo.
- **Pressione**: come si distribuisce la pressione lungo il tubo.
Questi campi possono variare nello **spazio** (ad esempio, la velocità potrebbe essere più alta al centro del tubo e più bassa vicino alle pareti) e nel **tempo** (se il flusso non è stazionario).
### Caratterizzazione del moto nei fluidi: campi di velocità e pressione
L’analisi del **moto di un fluido** richiede la definizione di parametri che ne descrivano le proprietà in ogni punto dello spazio e del tempo. In particolare, vogliamo determinare la **distribuzione spaziale e temporale** della velocità e della pressione all’interno di un volume di fluido, chiamato **volume di controllo**.
Questa analisi ci permette di descrivere il **campo di moto**, che rappresenta la variazione delle grandezze fisiche fondamentali del fluido in ogni punto.
### Il campo di moto: velocità e pressione
Il **campo di moto** è la rappresentazione spaziale e temporale delle **velocità** e delle **pressioni** all’interno del fluido. Se immaginiamo un fluido che scorre in un tubo, possiamo definire il **campo di velocità** come la distribuzione della velocità nei diversi punti del tubo e il **campo di pressione** come la distribuzione della pressione.
In ambito di analisi fluidodinamica, questo concetto è simile a quello di **Volume of Interest (VOI)** usato in tecniche di imaging: il volume di fluido analizzato è il nostro **volume di controllo**.
#### Condizioni di uniformità e stazionarietà
- **Flusso uniforme** → Il fluido ha la **stessa velocità** in ogni punto di una sezione trasversale.
    - Matematicamente, questo significa che le **derivate spaziali** della velocità sono **nulle**.
    - Se una sezione di un tubo ha **diametro costante**, il flusso al suo interno può essere considerato **uniforme**.
- **Flusso stazionario** → Le grandezze del fluido (velocità, pressione) **non variano nel tempo**.
    - Matematicamente, la **derivata temporale** della velocità e della pressione è **zero**.
    - Un esempio è il moto costante dell’acqua in un fiume senza variazioni di portata.
- **Flusso transitorio (non stazionario)** → Le grandezze del fluido **variano nel tempo**.
    - Un esempio è il moto dell’aria durante un’**onda di pressione**, oppure il **flusso sanguigno pulsante** nelle arterie.
Se il flusso è **non uniforme e transitorio**, allora sia le derivate spaziali che quelle temporali della velocità e della pressione sono diverse da zero.
### Flusso comprimibile e incomprimibile
![[image-663.png]]
Un altro aspetto importante riguarda la **densità del fluido**.
- **Flusso comprimibile** → Se la **densità varia** all’interno del fluido.
    - Questo accade generalmente nei **gas**, dove variazioni di pressione possono causare variazioni significative di densità.
- **Flusso incomprimibile** → Se la densità del fluido è **costante**.
    - Questo è il caso della maggior parte dei **liquidi**, che sono considerati **incomprimibili** in prima approssimazione.
### Flusso unidimensionale, bidimensionale e tridimensionale
La descrizione del moto del fluido dipende dal numero di dimensioni spaziali in cui la velocità varia:
1. **Flusso unidimensionale**
    - La velocità varia solo lungo **una direzione** (ad esempio, l’asse $z$), mentre nelle altre direzioni è costante.
    - Si verifica in **tubi a sezione costante**.
2. **Flusso bidimensionale**
    - La velocità varia in **due direzioni**, ad esempio lungo **$z$ e $r$** in un sistema di coordinate cilindriche.
    - Si verifica in **condotti con sezione variabile**.
3. **Flusso tridimensionale**
    - La velocità varia in **tutte e tre le direzioni dello spazio**.
    - Accade in flussi complessi, come quelli attorno a ostacoli o in tubazioni con **geometrie irregolari**.
Quando il tubo ha una **forma variabile** o delle **asimmetrie**, è necessario utilizzare un sistema di coordinate più adatto, come le **coordinate cilindriche** invece di quelle cartesiane.
### Visualizzazione del moto fluido: linee di corrente e pathlines
Per comprendere il comportamento di un fluido in movimento, possiamo utilizzare diverse rappresentazioni grafiche:
#### Pathlines (traiettorie delle particelle)
Le **pathlines** rappresentano le **traiettorie seguite da una singola particella fluida** in un determinato intervallo di tempo.
Queste linee sono fondamentali per tecniche di visualizzazione come la **Particle Image Velocimetry (PIV)**, utilizzata per studiare il flusso dei fluidi.
#### Esempio: vortici di von Kàrmàn
Un caso interessante di flusso tridimensionale è quello che si verifica attorno a un **cilindro immerso in un fluido in movimento**.
- Quando la velocità del fluido è **sufficientemente alta**, gli effetti **inerziali** predominano su quelli **viscosi**.
- Si verifica il fenomeno del **distacco della vena fluida**, in cui il fluido non riesce a seguire il profilo del cilindro.
- Questo genera una serie di **vortici alternati**, noti come **Vortici di von Kármán**.
Questi vortici si formano con una certa **periodicità** e sono responsabili di fenomeni come il **fischio del vento tra gli edifici** o le **oscillazioni delle strutture investite da un flusso d’aria**.
#### Visualizzazione del moto dei fluidi
L’analisi del moto dei fluidi può essere supportata da tecniche di **visualizzazione del flusso**, che permettono di osservare come le particelle fluide si muovono all'interno di un campo di moto. Queste tecniche si basano su concetti fondamentali come le **linee di flusso**, i **tubi di flusso** e le **linee di corrente**, che ci aiutano a comprendere il comportamento dei fluidi in movimento.
#### Vortici di von Kàrmàn e studio del moto turbolento
All’inizio del Novecento, i vortici di **von Kármán** furono studiati matematicamente e successivamente confermati sperimentalmente. Questi vortici si formano quando un fluido scorre attorno a un oggetto e gli effetti **inerziali superano quelli viscosi**, causando il **distacco della vena fluida** e la formazione di strutture vorticose periodiche.
Questi studi sono stati fondamentali per comprendere i fenomeni di **turbolenza e instabilità nei fluidi**.
#### Linee di flusso (streamlines)
Le **linee di flusso (streamlines)** sono **linee immaginarie** che rappresentano la direzione del moto del fluido in ogni punto. Sono tangenti ai vettori velocità del fluido e possono essere **simulate matematicamente** o **visualizzate sperimentalmente** con tecniche di imaging avanzate.
Ad esempio, nella **risonanza magnetica** applicata alla fluidodinamica, è possibile tracciare il moto del fluido seguendo lo **spin dei nuclei di idrogeno** nelle molecole d’acqua. Questo metodo consente di determinare la velocità e la direzione del flusso all'interno di un organo o di un sistema fluido.
##### Proprietà delle linee di flusso
1. **Il fluido si muove sempre lungo una linea di flusso.**
2. **Un fluido non può attraversare una linea di flusso.**
3. **Le linee di flusso non si intersecano.**
    - Se due linee di flusso si intersecassero, in quel punto il fluido avrebbe **due vettori velocità**, il che è impossibile.
4. **Una particella fluida segue la sua linea di flusso e non la abbandona.**
Se un fluido scorre lungo una **superficie solida**, le linee di flusso adiacenti alla superficie seguiranno il profilo solido, modellando il moto del fluido in funzione della geometria dell’oggetto.
#### Tubi di flusso
Un **tubo di flusso** è una regione di fluido delimitata da un insieme di **linee di flusso**. Si tratta di un concetto utile per analizzare il moto del fluido in **condotti e canali**.
##### Proprietà dei tubi di flusso
- Se la **sezione trasversale del tubo di flusso aumenta**, la velocità del fluido **diminuisce**.
- Se la **sezione trasversale si restringe**, la velocità **aumenta**.
- Questa è una **conseguenza dell’equazione di continuità**, che esamineremo più avanti.
#### Linee di traccia (streaklines)
Le **streaklines** sono un altro metodo per visualizzare il moto del fluido. Esse rappresentano il percorso seguito da particelle di fluido che passano **sequenzialmente** attraverso un punto fisso nello spazio.
Anche se concettualmente simili alle linee di flusso, le **streaklines** forniscono informazioni diverse sulla dinamica del fluido e sono utili per esperimenti di visualizzazione del flusso.
### Applicazione pratica: gallerie del vento e test aerodinamici
Uno degli esempi più comuni di utilizzo delle streaklines è nei test aerodinamici nelle **gallerie del vento**.
#### Tecniche di visualizzazione del flusso nelle gallerie del vento
1. **Fili di lana**: Si attaccano piccole strisce di materiale alla superficie di un veicolo e si osserva come si muovono quando il fluido scorre.
2. **Generatore di fumo**: Si rilascia fumo in una galleria del vento per tracciare il percorso delle particelle d’aria attorno a un veicolo o a un oggetto aerodinamico.
3. **Particelle fluorescenti e laser**: Si utilizzano particelle sospese nel fluido e un laser per illuminarle, permettendo di analizzare il flusso con tecniche avanzate di imaging.
Questi metodi aiutano a **ottimizzare l’aerodinamica dei veicoli**, riducendo la resistenza e migliorando l’efficienza energetica.
#### Misurazione della portata nei fluidi
Un parametro fondamentale nei sistemi fluidodinamici è la **portata**, ossia la quantità di fluido che attraversa una sezione in un dato intervallo di tempo.
La **portata volumetrica** è definita come: $$Q = \frac{V}{t}$$Dove:
- $Q$ è la portata ($\frac{m^3}{s}$)
- $V$ è il volume di fluido trasportato
- $t$ è il tempo impiegato
La **porta massica**, invece, si esprime come: $$\dot{m} = pQ$$Dove:
- $\dot{m}$ è la portata massica (Kg/s)
- $\rho$ è la densità del fluido
##### Misurazione sperimentale della portata
Uno dei metodi più semplici per misurare la portata è il **metodo del secchio**:
1. Si raccoglie il fluido in un recipiente per un certo intervallo di tempo.
2. Si misura il volume di fluido raccolto.
3. Si divide il volume per il tempo di raccolta.
Questo metodo rudimentale è utile per esperimenti pratici, ma nei sistemi industriali e ingegneristici si utilizzano strumenti più precisi, come:
- **Venturimetri**
- **Tubi di Pitot**
- **Misuratori elettromagnetici**
##### Esempio pratico: calcolo della portata con un secchio graduato
Un metodo sperimentale per misurare la portata volumetrica consiste nel raccogliere il fluido in un contenitore graduato e misurare il tempo necessario per riempirlo.
Se, ad esempio, riempiamo un secchio da **10 litri** in **5 secondi**, la portata volumetrica sarà: $$Q = \frac{10}{5} = \frac{2L}{s} = 0.002 \frac{m^3}{s}$$Per ottenere la **portata massica**, moltiplichiamo per la densità dell’acqua ($1000\text{kg/m}^3$: $$\dot{m} = 1000 \times 0.002 = 2\text{kg/s}$$
#### Velocità media del flusso
La **velocità media del fluido** può essere determinata dividendo la portata per l’area della sezione trasversale del condotto: $$v_{\text{media}} = \frac Q A$$Dove:
- $v_{\text{media}}$è la velocità media
- $Q$ è la portata volumetrica
- $A$ è l'area della sezione del tubo
In un condotto circolare di raggio $R$, l'area è: $$A = \pi R^2$$Questa velocità è **un valore medio**: in realtà, all’interno del fluido, la velocità non è distribuita in modo uniforme, e il suo profilo dipende dal regime di moto.
### Tipologie di flusso: laminare e turbolento
Il comportamento del fluido dipende dalla sua velocità e dalla sua viscosità. Esistono **due regimi di flusso** principali:
1. **Flusso laminare**
    - Il fluido si muove in **strati paralleli**, senza mescolamenti trasversali.
    - Il profilo della velocità assume una **forma parabolica**: la velocità è massima al centro e si riduce fino a zero sulle pareti del tubo (a causa dell'adesione del fluido alle pareti solide).
    - Si verifica quando il fluido scorre lentamente e con poca turbolenza.
2. **Flusso turbolento**
    - Il fluido presenta **moti vorticosi e disordinati**.
    - La velocità varia in modo irregolare nello spazio e nel tempo.
    - Si verifica a velocità più elevate, quando l’energia del fluido è sufficiente a generare instabilità nel moto.
#### Esperimenti di visualizzazione del flusso
Un metodo classico per osservare la transizione tra flusso laminare e turbolento consiste nel **rilasciare un colorante** in un fluido che scorre in un tubo:
- Se il colorante segue una linea **ben definita**, il flusso è **laminare**.
- Se il colorante inizia a **mescolarsi in modo caotico**, il flusso diventa **turbolento**.
Quando il flusso diventa **turbolento**, si verifica un **trasporto trasversale di quantità di moto**, cioè il fluido si muove anche in direzioni ortogonali al flusso principale.
#### Numero di Reynolds: criterio per la transizione tra laminare e turbolento
La distinzione tra **flusso laminare e turbolento** è determinata dal **Numero di Reynolds**, un parametro adimensionale che esprime il rapporto tra le forze inerziali e le forze viscose nel fluido: $$\mathrm{Re} = \frac{\rho v D}{\mu}$$Dove:
- $\rho$ è la densità del fluido
- $v$ è la velocità media del fluido
- $D$ è il diametro del tubo
- $\mu$ è la viscosità dinamica ($\mathrm{Pa} \cdot s$)
##### Interpretazione del numero di Reynolds
- Re < 2000: flusso laminare
- 2000 < Re < 4000: zona di transizione
- Re > 4000: flusso turbolento
