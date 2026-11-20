# Trasporto di specie chimiche attraverso una parete permeabile
Nel caso in cui si abbia un'interfaccia tra una fase fluida e una parete solida permeabile alla materia, il fenomeno di trasporto assume caratteristiche peculiari. Un esempio tipico è quello in cui cellule aderiscono alla parete solida e producono una specie chimica che viene secreta lentamente nella fase fluida adiacente.
In tale configurazione, il trasporto avviene ortogonalmente alla superficie, cioè nella direzione perpendicolare alla parete su cui sono ancorate le cellule. Tuttavia, il problema è del tutto analogo se si considera il caso inverso, in cui la specie chimica proviene dalla fase fluida e viene assorbita alla superficie, ad esempio da cellule che consumano tale sostanza. In entrambi i casi, è necessaria la presenza di una _fonte_ (produzione) o di un _pozzo_ (consumo) per rendere possibile e sostenere il trasporto.
## Condizione necessaria al trasporto: gradiente di concentrazione
Cosa determina la possibilità che il trasporto di materia abbia luogo? La risposta è una **differenza di concentrazione** tra due regioni del sistema. In termini più generali, si tratta di una **differenza di potenziale chimico**, che nei sistemi semplici si manifesta proprio come una variazione della concentrazione.
Questo gradiente è ciò che consente di superare le _resistenze al trasporto_. Analogamente alla legge di Ohm per i circuiti elettrici, possiamo interpretare il trasporto come: $$\Delta V = R \cdot I$$Dove:
- $\Delta V$: è la differenza di potenziale (in questo caso, chimico)
- $R$ è la resistenza al trasporto
- $I$ è la corrente, cioè la densità di flusso di materia
Traslando questo concetto al contesto dei fenomeni di trasporto, possiamo scrivere un'analogia: $$\Delta C = R_{\text{eff}} \cdot J$$Dove:
- $\Delta C$ è la differenza di concentrazione
- $R_{\text{eff}}$ è la resistenza efficace al trasporto
- $J$ è il flusso di materia
Maggiore è la resistenza, maggiore sarà la differenza di concentrazione necessaria per mantenere un flusso costante. Viceversa, per un dato gradiente, il flusso sarà tanto più basso quanto più alta è la resistenza.
### Ruolo della sorgente o del pozzo di materia
Affinché si possa mantenere una differenza di concentrazione nel tempo (e quindi un flusso stazionario), è necessario che vi sia un meccanismo che continuamente **fornisca** o **rimuova** materia dal sistema. Questo si traduce nella presenza di cellule produttrici o consumatrici, o in un'alimentazione esterna del sistema.
Immaginiamo ora una situazione in cui si alimenta il sistema solo dalla fase fluida, senza cellule assorbenti sulla parete. O, viceversa, che la parete sia la sorgente e la fase fluida inizialmente sia priva di soluto. Il principio rimane lo stesso: senza una continua alimentazione o consumo, il trasporto tende naturalmente a esaurirsi.
## Esempio di diffusione di zucchero da una superficie solida
Supponiamo di avere una superficie solida sulla quale è stato depositato uno strato di zucchero. Facciamo poi fluire un liquido (ad esempio acqua pura) lungo questa superficie.
### Caso 1: grande quantità di zucchero iniziale
Se la quantità di zucchero è abbondante, essa può saturare tutta la fase fluida. In questo caso, osserviamo inizialmente una fase transitoria in cui la concentrazione nello strato fluido aumenta, fino ad arrivare a un plateau. A questo punto, il sistema raggiunge una **quasi saturazione**, e il trasporto rallenta fino a cessare. Non si instaura un vero **stato stazionario**, ma un equilibrio dinamico che si spegne con il tempo.
### Caso 2: quantità limitata di zucchero
Se invece la quantità iniziale di zucchero è ridotta, il comportamento è differente. Si forma un **profilo di concentrazione** che varia:
- **Ortogonalmente** alla superficie (verso il centro del fluido),
- **Assialmente** lungo la direzione del flusso.
In questo scenario, la concentrazione di zucchero aumenta nelle prime sezioni del tubo, per poi diminuire man mano che si procede lungo il flusso, fino a esaurirsi. Si tratta quindi di un sistema in **transito**, non stazionario, caratterizzato da distribuzioni spazialmente variabili.
### Massimo gradiente di concentrazione iniziale
Se all'ingresso del tubo il fluido è privo di zucchero (acqua pura) e incontra una parete ricca di zucchero, la differenza di concentrazione sarà massima: $$\Delta C = C_{0} - 0 = C_{0}$$Dove:
- $C_{0}$ è la concentrazione iniziale di zucchero sulla parete
- Il fluido ha concentrazione nulla
Questa condizione promuove un flusso iniziale molto elevato. Tuttavia, una volta che una porzione del fluido ha già assorbito zucchero e si muove lungo il tubo, la concentrazione nella fase fluida aumenta, riducendo il gradiente e quindi rallentando il flusso.
### Evoluzione del gradiente di concentrazione lungo il tubo
All'inizio del sistema, la differenza di concentrazione tra la parete solida (dove è presente la specie da trasportare, come ad esempio lo zucchero) e il fluido in ingresso (inizialmente privo di soluto) è massima. Questa differenza promuove un flusso di materia molto elevato. Tuttavia, man mano che il fluido si arricchisce di soluto, il gradiente di concentrazione si riduce.
Di conseguenza, la **forza motrice laterale** (cioè la spinta diffusiva dal solido al fluido) diminuisce: $$\Delta C = C_{\text{parete}} - C_{\text{fluido}}$$Con il progredire del fluido nel tubo, la concentrazione media aumenta, e il sistema tende a uniformarsi. Il trasporto continua, ma a velocità progressivamente ridotta.
#### Zone di esaurimento della sorgente e comportamento transitorio
Se la quantità iniziale di zucchero depositata sulla parete è limitata, si pone la questione: _quali sono le regioni in cui lo zucchero si esaurisce per prime?_ Naturalmente, le prime a esaurirsi saranno le zone di ingresso, poiché è lì che il gradiente iniziale è più elevato e quindi il trasporto è massimo.
Con il tempo, le zone iniziali si impoveriscono, e questo effetto si propaga lungo il tubo. Il sistema può quindi evolvere in due modi:
- **Saturazione**: se la quantità di soluto è sufficiente, il fluido può raggiungere una concentrazione uniforme.
- **Transitorio**: se il soluto è scarso, si osserva un aumento temporaneo della concentrazione seguito da una diminuzione, senza mai raggiungere uno stato stazionario.
#### Condizioni per lo stato stazionario
Affinché si possa instaurare uno stato stazionario, è **necessario** che la quantità di materia che viene **generata** (o fornita) alla parete sia uguale a quella che viene **trasportata** attraverso il tubo. Questo equilibrio garantisce che il gradiente di concentrazione si mantenga costante nel tempo.
Se non esiste una generazione continua, è molto difficile, se non impossibile, che il sistema raggiunga una condizione stazionaria: $$\text{Flusso uscente} = \text{Flusso generato alla parete}$$
### Ipotesi semplificative: sorgenti e pozzi ideali
Nel modellare questi fenomeni, si introducono spesso **ipotesi semplificative**. Una delle più comuni è quella della **sorgente ideale** o dello **scarico ideale**, ovvero si assume che la concentrazione alla parete sia **costante nel tempo**.
Tuttavia, questa è un’astrazione: nella realtà, la velocità di produzione o di consumo dovrebbe essere specificata. Imporre direttamente una concentrazione equivale a fissare una **condizione al contorno** teorica, che non si verifica mai perfettamente ma che può semplificare l’analisi.
## Leggi del trasporto: analogia fenomenologica
Per descrivere il trasporto, si ricorre spesso a **leggi empiriche** che condividono una struttura simile. È il caso delle leggi di:
- **Fourier** (trasporto di calore),
- **Newton** (trasporto di quantità di moto),
- **Fick** (trasporto di materia).
Tutte queste leggi condividono un principio: **il flusso è proporzionale al gradiente del potenziale** associato. Sebbene i meccanismi fisici siano differenti, l’analogia matematica permette di usare un modello comune.
Nel nostro caso, il trasporto di materia attraverso una parete è descritto, in prima approssimazione, dalla **prima legge di Fick**: $$J = -D \cdot \frac{dC}{dx}$$Dove:
- $J$ è il flusso molare
- $D$ è il coefficiente di diffusione
- $\frac{dC}{dx}$ è il gradiente di concentrazione.
### Evidenze sperimentali: velocità e concentrazione
Due osservazioni fondamentali, confermate sperimentalmente:
1. **All’aumentare della differenza di concentrazione** tra la parete e il fluido, aumenta il flusso di materia.
2. **All’aumentare della velocità del fluido**, aumenta la velocità con cui il soluto è trasportato.
Queste due evidenze sono combinate in modelli empirici come: $$J = k \cdot (C_{\text{parete}} - C_{\text{fluido}})$$dove $k$ è un coefficiente che tiene conto sia del coefficiente di diffusione sia della velocità di scorrimento del fluido. 
#### Superfice di controllo e interfacce di trasporto
Nel bilancio di materia, è importante identificare le superfici su cui avviene il trasporto. In particolare, distinguiamo:
- **Superfici di ingresso e uscita**: dove avviene il trasporto netto lungo il tubo.
- **Superfici laterali**: che rappresentano l’interfaccia tra la parete solida e la fase fluida.
In questo tipo di problemi, è sulle **superfici laterali** che si applicano le equazioni di trasporto. È lì che avviene lo scambio effettivo di materia tra solido e fluido.
Anche se comunemente associata alla meccanica dei fluidi, la **legge di Newton** può essere adattata per descrivere il trasporto di materia, nell’ambito di modelli analogici. In questo contesto, la legge afferma che: $$J \propto \Delta C = C_{\text{parete}} - C_{\text{fluido}}$$cioè, **il flusso di materia è proporzionale alla differenza di concentrazione tra la superficie solida e la fase fluida**.
Tale legge, come quella di Fick, è **empirica**, cioè non deriva da principi primi ma da osservazioni sperimentali.
#### Coefficiente di proporzionalità e trasporto convettivo
Nel contesto del trasporto di materia, il **coefficiente di proporzionalità** rappresenta l’elemento in cui si concentra la dipendenza del flusso dalla **velocità con cui il fluido si muove** all'interno di un condotto o di un recipiente. Questo coefficiente tiene conto delle condizioni geometriche e dinamiche del sistema.
Nel seno della fase fluida, il trasporto avviene attraverso due meccanismi principali:
- **Diffusione**: legata al gradiente di concentrazione.
- **Convezione**: dovuta allo spostamento del fluido stesso.
Il flusso totale può essere descritto, su scala infinitesimale, come la **somma** dei due contributi: $$\vec{J}_{\text{tot}} = \vec{J}_{\text{diff}} + \vec{J}_{\text{conv}}$$Dove:
- $\vec{J}_{\text{conv}} = \vec{v}\cdot C$, con $\vec{v}$ la velocità del fluido e $C$ la concentrazione
- $\vec{J}_{\text{diff}} = -D \cdot \nabla C$, secondo la legge di Fick
#### Interazione tra diffusione e convezione
A livello **microscopico**, questi due meccanismi possono essere considerati indipendenti. Tuttavia, su scala **macroscopica**, essi **interagiscono**. In particolare, un aumento della componente convettiva può **alterare il gradiente di concentrazione**, influenzando indirettamente anche il flusso diffusivo.
Infatti, il trasporto convettivo modifica la distribuzione spaziale della concentrazione, modificando così anche il gradiente: $$\nabla C = \frac{\Delta C}{\Delta z}$$In regime non infinitesimale, se il volume di controllo non è sufficientemente piccolo, **non è più lecito sommare i due flussi** come se fossero indipendenti. I due meccanismi sono allora **correlati** e vanno trattati in modo **sinergico**.
### Coefficiente di trasporto di materia
Per tenere conto di questa complessità, si introduce un **coefficiente di trasporto di materia**, generalmente indicato con $k_{C}$​, che rappresenta un parametro empirico capace di riassumere l'effetto **combinato** della diffusione e della convezione. Questo coefficiente dipende:
- dalle **proprietà del fluido** (densità, viscosità, diffusività),
- dalla **geometria del sistema** (diametro idraulico, forma del condotto),
- dalla **velocità del flusso**.
Le sue **dimensioni fisiche** corrispondono a quelle di una **velocità** (lunghezza su tempo), e per questo motivo viene talvolta definito una **velocità specifica di trasporto**.
### Interpretazione fisica del coefficiente $k_{C}$
Possiamo interpretare $k_{C}$​ come il **flusso specifico** di materia che si avrebbe in corrispondenza di un **gradiente unitario di concentrazione** tra parete e fluido: $$J = k_{C} \cdot \Delta C$$Ponendo $\Delta C = 1$, si ottiene: $$J = k_{C}$$Questo significa che il valore numerico del coefficiente coincide con il flusso molare per unità di superficie e tempo, in condizioni standardizzate
#### Correlazioni semi empiriche e numeri adimensionali
Il coefficiente $k_{C}$​ non viene calcolato direttamente da principi primi, ma tramite **correlazioni semi-empiriche**, spesso espresse in forma **adimensionale**. Questo approccio è stato giustificato, ad esempio, durante l'introduzione del **numero di Peclet**: $$\mathrm{Pe} = v\cdot \frac{L}{D}$$Le correlazioni adimensionali permettono di esprimere $k_{C}$​ in termini di un **numero limitato** di parametri sintetici, riducendo drasticamente la quantità di esperimenti necessari. Infatti, invece di determinare sperimentalmente l'influenza separata di variabili come:
- diametro idraulico $d_{h}$​,
- coefficiente di diffusione $D$,
- viscosità μ,
- densità ρ,
- velocità del fluido $v$,
si usano **gruppi adimensionali** combinati, come:
- **Numero di Reynolds**: $$\mathrm{Re} = \rho v \frac{D_{h}}{\mu}$$
- **Numero di Schmidt**: $$\mathrm{Sc} = \frac{\mu}{\rho D}$$
- **Numero di Sherwood** (correlato a $k_{C}$): $$\mathrm{Sh} = \frac{k_{C}D_{h}}{D}$$
Una volta ottenuta la correlazione nella forma: $$\mathrm{Sh} = f(\mathrm{\mathrm{Re}, Sc})$$è possibile determinare $k_{C}$, con una sola equazione, evitando di dover svolgere un numero eccessivo di esperimenti. 
### Vantaggi dell'adimensionalizzazione
Questo approccio ha numerosi vantaggi:
- **Riduzione della complessità sperimentale**: da 5 variabili indipendenti si passa a 2-3 parametri sintetici.
- **Generalizzabilità**: le correlazioni adimensionali possono essere applicate a una varietà di condizioni operative e sistemi.
- **Efficienza**: bastano pochi esperimenti ben progettati per ottenere correlazioni affidabili.
Ad esempio, variando i parametri geometrici e fluidodinamici, se i numeri di Reynolds, Schmidt e Sherwood rimangono costanti, allora **anche il valore di $k_{C}$** sarà costante.
### Dipendenza del coefficiente di trasporto dal sistema fisico
Quando si calcola il **coefficiente di trasporto di materia** $k_{C}$ occorre tener conto non solo delle proprietà del fluido, ma anche del **tipo di geometria del sistema** in cui il fluido scorre. Questa dipendenza si riflette nei valori dei parametri empirici $A, B, C, D$ presenti nelle **correlazioni adimensionali**, le quali variano in base al regime di flusso e alla configurazione geometrica.
Ad esempio, per il **flusos turbolento all'interno di un tubo circolare**, si può usare una correlazione del tipo: $$\mathrm{Sh} = A \cdot \mathrm{Re}^B \cdot Sc^C$$Dove:
- $\mathrm{Sh}$ è il numero di Sherwood: $$\mathrm{Sh} = \frac{k_{C}D_{h}}{D}$$
- $\mathrm{Re}$ è il numero di Reynolds: $$\mathrm{Re} = \rho\cdot v\cdot \frac{D_{h}}{\mu}$$
- $\mathrm{Sc}$ è il numero di Schmidt: $$\mathrm{Sc} = \frac{\mu}{\rho D}$$
Le **tabelle di riferimento** che si consultano riportano i valori dei coefficienti $A, B, C$ in funzione della geometrica (tubo, letto di capillari, sfera, piano) e del regime di moto (laminare, turbolento, transitorio).
#### Applicazioni a geometrie diverse: capillari e letti porosi
Un esempio pratico è il caso del **flusso attorno a oggetti sommersi**, come nel caso di un fluido che scorre attorno a **capillari paralleli**. Se i capillari sono allineati lungo la direzione del flusso (come negli ossigenatori), si può applicare una specifica correlazione adatta a tale configurazione.
Nel caso in cui il fluido scorra **ortogonalmente ai capillari** (ad esempio in alcuni scambiatori a letto fisso o ossigenatori trasversali), si utilizzerà invece una correlazione differente, che tiene conto del diverso pattern di moto e resistenza al trasporto.
#### Dal modello teorico all'applicazione pratica
L'obiettivo dell'applicazione di queste correlazioni è quello di **quantificare il coefficiente di trasporto** in un sistema reale, bilanciando la teoria con i dati sperimentali. Questo approccio si colloca "a cavallo tra teoria ed esperienza" ed è indispensabile per ottenere stime affidabili anche quando non è possibile calcolare i parametri da equazioni fondamentali.
In questa fase, è importante anche svolgere **esercizi pratici**, per comprendere a fondo le implicazioni geometriche e fluidodinamiche sul fenomeno di trasporto.
### Trasporto attraverso barriere permeabili: caso studio
Consideriamo ora un sistema semplificato ma didatticamente significativo: **un cilindro cavo riempito con un gel** contenente una **specie chimica attiva**, come un farmaco. Questo sistema è immerso in un tessuto biologico, ad esempio **inserito nella vena porta**, dove scorre sangue.
In questo caso si hanno due fasi distinte di trasporto:
1. **Diffusione attraverso il gel**: il soluto si muove per gradiente di concentrazione dall’interno del cilindro verso la parete esterna.
2. **Trasporto dalla parete verso il fluido esterno**: una volta raggiunta la superficie esterna del cilindro, il soluto viene **trascinato via** dal flusso sanguigno, che agisce come fluido convettivo.
La configurazione descritta è un esempio di **trasporto con barriera permeabile**, in cui:
- Non c’è un **trasporto netto di massa** attraverso la barriera stessa (nessuna perdita strutturale di materiale),
- Ma la **specie disciolta** può diffondere attraverso la parete e interagire con il fluido esterno.
## Modellazione del sistema cilindrico permeabile
### Geometria del problema:
- Un **cilindro cavo** di raggio interno $r_{i}$ e raggio esterno $r_{o}$
- Riempito con **gel** contenente concentrazione iniziale $C_{0}$
- Immerso in un flusso di sangue con velocità $v$
### Meccanismo di trasporto: 
- Diffusione radiale all'interno del gel, con legge di Fick: $$J_{\text{diff}} = -D \cdot \frac{dC}{dr}$$
- Convezione esterna che rimuove la specie dalla superficie: $$J_{\text{conv}} = k_{C} \cdot(C_{\text{parete}} - C_{\infty})$$
Dove:
- $C_{\text{parete}}$ è la concentrazione alla superficie esterna del cilindro
- $C_{\infty}$ è al concentrazione del fluido in bulk (sangue)
- $k_{C}$ è il coefficiente di trasporto di materia nel flusso esterno.
Questo tipo di problema unisce diffusione e convezione in un’unica descrizione integrata del fenomeno. Cambiare la **geometria del sistema** — da parete piana a cilindro — **modifica le condizioni al contorno** e rende più interessante l’analisi.
L’obiettivo è imparare a **modellare casi diversi**, mantenendo la capacità di:
- Identificare le superfici e le direzioni di trasporto,
- Applicare correttamente le equazioni di bilancio,
- Utilizzare correlazioni empiriche per stimare i parametri chiave,
- Valutare l’influenza della geometria sul comportamento del sistema.
Questo esercizio ha quindi valore sia teorico che applicativo, ed è utile per prepararsi a problemi reali nel campo dell’ingegneria chimica, biotecnologica e biomedica.
### Obiettivo del rilascio farmacologico: uniformità e rapidità
L’obiettivo è garantire una **distribuzione rapida e il più uniforme possibile** del farmaco nel sistema biologico. Si tratta di un’ipotesi realistica, coerente con molte applicazioni pratiche in campo biomedico.
Per modellare il sistema, facciamo alcune **ipotesi semplificative**, utili per ridurre la complessità matematica ma mantenere la coerenza fisica.
### Prima ipotesi: concentrazione costante al confine interno del gel
Si assume che il **gel contenuto nel cilindro** sia **caricato con una quantità tale di principio attivo** che la concentrazione del soluto, all’interfaccia tra il gel e la superficie interna del cilindro, rimanga **costante nel tempo**.
Anche se la specie diffonde verso l’esterno, la quantità presente è tale da **non esaurirsi** o **non diminuire sensibilmente** nel tempo d'osservazione. Tale parete, pur essendo **solida**, è **permeabile alla diffusione**, e ciò consente il passaggio del soluto senza un flusso netto di massa del supporto.
#### Profilo atteso di concentrazione
Nel sistema descritto, la concentrazione varierà secondo uno schema coerente con la **diffusione radiale**:
1. **All'interfaccia gel-superficie interna del cilindro**: concentrazione costante $C_{0}$​;
2. **All'interno della parete del cilindro**: concentrazione decrescente verso l’esterno;
3. **All'interfaccia parete-fluido esterno**: concentrazione intermedia $C_{s}$​;
4. **Nel fluido esterno**: concentrazione che decresce ulteriormente verso il bulk fluido $C_\infty$​.
### Meccanismi di trasporto coinvolti
Il trasporto avviene in **tre fasi principali**:
- **Diffusione nel gel**: assume concentrazione uniforme (ipotesi iniziale);
- **Diffusione attraverso la parete del cilindro**: meccanismo principale nel corpo del materiale;
- **Diffusione e/o convezione nel fluido esterno**: dipende dal movimento del fluido.
Se il fluido esterno è **stagnante**, il trasporto sarà puramente **diffusivo**.  
Se il fluido **scorre**, il trasporto diventa **misto**, ossia **diffusivo e convettivo**, e l’interazione tra i due meccanismi deve essere considerata.
### Obiettivi della modellazione
I due obiettivi principali della modellazione sono:
1. **Determinare il flusso totale di materia** $J$, che consenta di quantificare le **resistenze al trasporto**;
2. **Ricavare il profilo di concentrazione** attraverso i diversi strati.
### Sistema di riferimento e simmetria del problema
Nel definire il sistema di riferimento, si osserva che:
- Il sistema presenta **simmetria cilindrica**;
- Non vi sono **variazioni lungo l’asse z** (cioè lungo la lunghezza del cilindro);
- Non vi sono variazioni angolari (simmetria radiale completa);
- Le **variazioni di concentrazione avvengono unicamente lungo il raggio** r:
Pertanto, si adotta un **sistema di coordinate cilindriche** ($r, \theta, z$), e si assume: 
- Nessuna dipendenza da $\theta$
- Nessuna dipendenza da $z$
- Solo variazione radiale: $C = C(r)$
### Volume di controllo: criteri di scelta
La **scelta del volume di controllo** è un passaggio cruciale per scrivere il bilancio di materia. I criteri sono:
- Deve essere **esteso** nelle direzioni in cui **non ci sono variazioni** (in questo caso: $z$ e $\theta$) 
- Deve essere **infinitesimo** nella direzione in cui **le proprietà variano** (in questo caso il raggio)
Inoltre:
- Il volume deve essere **sufficientemente grande** rispetto alla scala molecolare, per permettere l'applicazione della **teoria del continuo**;
- Deve essere **sufficientemente piccolo** per **trascurare le variazioni interne**, ossia la **concentrazione può essere assunta uniforme** all’interno del volume infinitesimo.
### Bilancio di materia per il sistema radiale
Nel contesto descritto, il bilancio di materia si applicherà lungo il raggio r, considerando diffusione stazionaria in coordinate cilindriche. La **forma differenziale** dell’equazione di Fick in coordinate cilindriche (senza dipendenza angolare e assiale) è: $$\frac{1}{r} \cdot \frac{d}{dr}\left( r\cdot D\cdot \frac{dC}{dr} \right) = 0$$Dove:
- $D$ è il coefficiente di diffusione (assunto costante)
- $C(r)$ è la concentrazione in funzione del raggio
L'integrazione di questa equazione, con le **condizioni al contorno**: 
- $C(r_{i}) = C_{0}$ (al confine interno del cilindro)
- $C(r_{o}) = C_{s}$ (alla parete esterna, a contatto con il fluido)
permette di determinare il **profilo radiale** della concentrazione.
### Scelta del volume di controllo nel sistema cilindrico
Nel modello di rilascio controllato attraverso una parete cilindrica permeabile, il primo passo è scegliere correttamente il **volume di controllo**.
Poiché il sistema presenta **simmetria assiale e angolare**, consideriamo un **cilindro cavo sottile** con:
- Lunghezza finita pari a $L$
- Raggio interno pari a $r$
- Raggio esterno pari a $r + \Delta r$, con $\Delta r$ infinitesimo
- Angolo $\theta$ che varia da 0 a $2\pi$, quindi consideriamo l'intera circonferenza.
#### Volume infinitesimo
Il volume differenziale $\Delta V$ del cilindro sottile può essere espresso come: $$\Delta V = 2\pi r \cdot \Delta r \cdot L$$In questa espressione:
- $2\pi r$ rappresenta la **circonferenza** alla distanza $r$
- $\Delta r$ è lo **spessore infinitesimo** in direzione radiale
- $L$ è la **lunghezza** del cilindro
### Bilancio di materia in stato stazionario
Il sistema è considerato in **regime stazionario**, quindi il termine di **accumulo** nel bilancio è nullo. Inoltre, poiché la parete è **inerte**, non vi è né **generazione** né **consumo** di materia all’interno della parete stessa.
Il **bilancio di materia** si riduce quindi a: $$\text{Flusso entrante = Flusso uscente}$$oppure, in termini molari: $$\dot{n}_{in} = \dot{n}_{out}$$Dove $\dot{n}$ è la **portata molare** attraverso le superfici nel volume di controllo. 
#### Meccanismo di trasporto: diffusione radiale
Il trasporto all’interno della parete avviene **esclusivamente per diffusione**, quindi il flusso molare è descritto dalla **prima legge di Fick** in coordinate cilindriche: $$J(r) = -D \cdot \frac{dC}{dr}$$Dove:
- $J(r)$ è il flusso molare per unità di superficie al raggio $r$
- $D$ è il coefficiente di diffusione (assunto costante)
- $\frac{dC}{dr}$ è il gradiente di concentrazione nella direzione radiale
### Superfici di scambio e calcolo della portata
#### Flusso entrante
Il flusso entra nel volume di controllo attraverso la superficie cilindrica di raggio $R$, quindi: $$\dot{n}_{in} = J(R) \cdot A_{in} = J(R) \cdot 2\pi R \cdot L$$
#### Flusso uscente
Il flusso esce attraverso la superficie cilindrica a raggio $R + \Delta R$, quindi: $$\dot{n}_{\text{out}} = J(R + \Delta R) \cdot 2\pi (R + \Delta R) \cdot L$$
Applicando il bilancio: $$J(R) \cdot 2\pi R \cdot L = J(R + \Delta R) \cdot 2\pi(R + \Delta R) \cdot L$$Semplificando $2\pi L$ da entrambi i membri, si ottiene: $$R \cdot J(R) = (R + \Delta R) \cdot J(R + \Delta R)$$
#### Espressione del flusso e derivata radiale
Per passare dalla forma differenziale al modello continuo, si espande il secondo membro in **serie di Taylor** e si passa al limite per $\Delta R \to 0$: $$\frac{d}{dr} (r \cdot J(r)) = 0$$Sostituendo l'espressione del flusso diffusivo: $$J(r) = -D \cdot \frac{dC}{dr}$$si ottiene l'equazione di diffusione stazionaria in coordinate cilindriche: $$\frac{d}{dr} \left( -D \cdot r\cdot \frac{dC}{dr} \right) = 0$$Oppure: $$\frac{d}{dr}\left( r\cdot \frac{dC}{dr} \right) = 0$$Questa equazione, insieme alle condizioni al contorno: 
- $C(R_{i}) = C_{0}$ (interfaccia interna col gel)
- $C(R_{o}) = C_{s}$ (interfaccia esterna col fluido)
Permette di determinare il **profilo di concentrazione radiale** $C(r)$
#### Equazione del flusso diffusivo e bilancio di materia
Nel sistema cilindrico in esame, il trasporto è puramente **diffusivo** attraverso una parete permeabile. Il flusso molare è descritto dalla **prima legge di Fick**, che in forma radiale si scrive: $$J(r) = -D_{i} \cdot \frac{dC_{i}}{dr}$$Dove:
- $J(r)$ è il **flusso molare** della specie $i$ al raggio $r$.
- $D_{i}$ è il **coefficiente di diffusione** della specie $i$ nel gel
- $C_{i}$ è la **concentrazione** della specie $i$
- $r$ è la **coordinata radiale**
> Nota, il coefficiente di diffusione $D_{i}$ è sempre riferito alla **coppia soluto-mezzo** e, nel nostro caso, è considerato **costante** e **indipendente dalla concentrazione**.
#### Bilancio di materia in regime stazionario
Applicando il **bilancio di materia** al volume di controllo cilindrico infinitesimo tra $r$ e $r + \Delta r$, in **condizioni stazionarie** (nessun accumulo e nessuna generazione), otteniamo: $$\dot{n}_{in} = \dot{n}_{out}$$Le moli entranti ed uscenti si esprimono come prodotto tra flusso e superficie:
##### Flusso entrante:
$$\dot{n}_{in} = J(r) \cdot 2\pi r \cdot L$$
##### Flusso uscente
$$\dot{n}_{out} = J(r + \Delta r) \cdot 2\pi(r + \Delta r) \cdot L$$Uguagliando e passando al limite per $\Delta r \to 0$, otteniamo: $$\frac{d}{dr} (r \cdot J(r)) = 0$$Sostituendo $J(r)$ da Fick: $$\frac{d}{dr}\left( -D_{i} \cdot r \cdot \frac{dC_{i}}{dr} \right) = 0$$Semplificando: $$\frac{d}{dr}\left( r\cdot \frac{dC}{dr} \right) = 0$$Questa è l’**equazione differenziale del profilo di concentrazione** in coordinate cilindriche per trasporto puramente diffusivo.
#### Interpretazione fisica: flusso non costante, ma flusso $\times$ R costante
A differenza della geometria piana, dove il flusso $J$ resta costante, nel caso cilindrico è il **prodotto tra il flusso e il raggio $r \cdot J(r)$** ad essere costante.
Questo accade perché la **superficie di scambio aumenta con il raggio**: $$A(r) = 2\pi r\cdot L$$Affinché la **portata molare totale** rimanga invariata lungo il percorso radiale, il flusso $J(r)$ deve **diminuire** al crescere di $r$. In particolare: $$J(r) \propto \frac{1}{r}$$
##### Risoluzione dell'equazione differenziale
Riprendiamo l'equazione: $$\frac{d}{dr}\left( r\cdot \frac{dC}{dr} \right) = 0$$Integrando una prima volta: $$r \cdot \frac{dC_{i}}{dr} = B$$Dove $B$ è una **costante di integrazione**.
Ora possiamo isolare la derivata: $$\frac{dC_{i}}{dr} = \frac{B}{r}$$
##### Integrazione per ottenere il profilo di concentrazione
Integrando nuovamente: $$C_{i}(r) = B \cdot \ln r + A$$Dove $A$ è un'altra costante di integrazione. Le due costanti $A$ e $B$ si determinano usando le **condizioni al contorno**: 
- $C_{i}(r_{i}) = C_{i}^*$: concentrazione al raggio interno
- $C_{i}(r_{0}) = C_{i, 0}$: concentrazione all'interfaccia esterna
Applicando: $$\begin{gather}
C_{i}^* = B \ln r_{i} + A \\ C_{i,0} = B \cdot \ln r_{0} + A
\end{gather}$$
Sottraendo le due equazioni: $$C_{i, 0} - C_{i}^* = B \cdot (\ln r_{0} - \ln r_{i}) = B \cdot \ln\left( \frac{r_{0}}{r_{i}} \right)$$Ricaviamo $B$: $$B = \frac{C_{i, 0} - C_{i}^*}{\ln\left( \frac{r_{0}}{r_{i}} \right)}$$
##### Espressione del flusso diffusivo totale
Sostituendo $B$ nella relazione per il flusso: $$J(r) = -D_{i} \cdot \frac{dC_{i}}{dr} = -D_{i} \cdot \frac{B}{r}$$Poiché il **flusso molare totale** attraverso l’intera parete cilindrica è costante (dato che $J(r) \cdot r = \text{costante}$, possiamo calcolare il flusso totale a qualsiasi raggio, ad esempio a $r = r_{0}$: $$J = -D_{i} \cdot \frac{C_{i, 0} - C_{i}^*}{\ln\left( \frac{r_{0}}{r_{i}} \right)} \cdot \frac{1}{r_{0}}$$o, più comunemente, si scrive il **flusso totale per unità di area** come: $$J = - \frac{D_{i} \cdot (C_{i, 0} - C_{i}^*)}{\ln\left( \frac{r_{0}}{r_{i}} \right)}$$
Nel sistema cilindrico con trasporto puramente diffusivo:
- Il **profilo di concentrazione** ha un andamento **logaritmico**,
- Il **flusso molare** decresce con l’aumentare del raggio per compensare l’aumento della superficie,
- È il **prodotto tra flusso e raggio** che resta **costante**.
Questo è un risultato fondamentale nella modellazione del trasporto attraverso pareti cilindriche (ad esempio capsule farmaceutiche o membrane tubolari), e differisce nettamente dal comportamento nei sistemi planari.
#### Determinazione del flusso diffusivo nella geometria cilindrica
Una volta definita l’equazione del bilancio di materia e applicato il profilo di flusso stazionario in coordinate cilindriche, il flusso molare $J(r)$ si esprime mediante la **prima legge di Fick**: $J(r)$ si esprime mediante la **prima legge di Fick**: $$J(r) = -D_{i} \cdot \frac{dC_{i}}{dr}$$Dove:
- $D_{i}$ è il **coefficiente di diffusione** della specie $i$ nel gel
- $C_{i}$(r) è la concentrazione in funzione del raggio
Abbiamo già ricavato che, in regime stazionario, la seguente quantità è costante: $$r \cdot J(r) = B$$con $B$ costante. Questa relazione deriva dal bilancio locale: $$\frac{d}{dr}(r \cdot J(r)) = 0$$Sostituendo la legge di Fick otteniamo: $$\frac{d}{dr}\left( -D_{i} \cdot r \cdot \frac{dC_{i}}{dr} \right) = 0$$
##### Valore e significato della costante $B$
La costante B rappresenta il **prodotto tra il flusso diffusivo $J(r)$ e il raggio $r$** in una qualsiasi posizione all’interno della parete. Dal momento che $r \cdot J(r) = \text{costante}$, possiamo calcolare $B$ in qualsiasi punto. Ad esempio, se si considera la **superficie interna del cilindro** (a raggio $r_i$​), allora: $$B = r_{i} \cdot J(r_{i})$$Questo principio è utile per dedurre l'espressione del flusso diffusivo in qualsiasi sezione radiale, sapendo che il **prodotto $J \cdot r$ non cambia**
#### Integrazione dell'equazione differenziale
Abbiamo già integrato l'equazione differenziale una prima volta: $$\frac{dC_{i}}{dr} = \frac{B}{D_{i}\cdot r}$$Ora possiamo procedere alla **seconda integrazione**, per ottenere l'espressione di $C_{i}(r)$. Si integra entrambi i membri: $$\int_{C_{i}^*}^{C_{i, 0}} dC_{i} = \int_{r_{i}}^{r_{0}} \frac{B}{D_{i} \cdot r} dr$$L'integrale del primo membro risulta: $$C_{i, 0} - C_{i}^*$$Il secondo membro si integra come: $$\frac{B}{D_{i}} \cdot \int_{r_{i}}^{r_{0}} \frac{1}{r}dr = \frac{B}{D_{i}}\ln\left( \frac{r_{0}}{r_{i}} \right)$$Ciò fa ottenere: $$C_{i, 0} - C_{i}^* = \frac{B}{D_{i}} \cdot (\ln r_{0} - \ln r_{i}) = \frac{B}{D_{i}} \cdot \ln\left( \frac{r_{0}}{r_{i}} \right)$$Da cui otteniamo anche la costante $B$: $$B = \frac{C_{i, 0} - C_{i}^*}{\ln\left( \frac{r_{0}}{r_{i}} \right)} \cdot D_{i}$$
##### Espressione del flusso totale di materia
Sostituendo $B$ nell'espressione originale per $J(r)$, ad esempio calcolata a $r = r_{0}$, otteniamo: $$\frac{J}{r_{0}} = -D_{i} \cdot \frac{1}{r_{0}} \cdot \frac{C_{i, 0} - C_{i}^*}{\ln\left( \frac{r_{0}}{r_{i}} \right)}$$Moltiplicando il flusso per l'area della superficie cilindrica esterna $A = 2\pi r_{0} \cdot L$, si ottiene la **portata molare totale** $\dot{n}$: $$\dot{n} = J(r_{0}) \cdot A = -2\pi LD_{i}\cdot \frac{C_{i, 0} - C_{i}^*}{\ln\left( \frac{r_{0}}{r_{i}} \right)}$$
##### Interpretazione fisica: superficie variabile e flusso decrescente
Nel caso della **diffusione attraverso lastre piane**, la superficie di trasferimento è costante, e quindi anche il flusso $J$ risulta costante.
Nel caso cilindrico, invece, la superficie **dipende da** $r$: $$A(r) = 2\pi r \cdot L$$Di conseguenza, **affinché la portata molare resti costante**, il flusso deve **decrescere con l’aumentare di r** in modo che: $$J(r) \propto \frac{1}{r}$$In questo modo, il prodotto $J(r) \cdot r$ rimane costante lungo l'intero spessore della parete.
#### Concentrazione e derivazione logaritmica
Come abbiamo visto, la concentrazione segue un **profilo logaritmico**: $$C_{i}(r) = B \cdot \ln r + A$$che implica che il gradiente di concentrazione **non è lineare**, ma decresce in modo logaritmico.
Questo differenzia profondamente il comportamento radiale dal caso planare, sottolineando l’importanza della **geometria del sistema** nei fenomeni di trasporto.
#### Riflessione sulla geometria limite: dal cilindro alla lastra piana
Se si considera una **sezione molto sottile** del cilindro (cioè quando $\Delta r \to 0$), oppure se si osserva il comportamento in prossimità di un piccolo intervallo di $r$, allora:
- La **curvatura** può essere trascurata,
- Il sistema si comporta, **in prima approssimazione**, **come una lastra piana**,
- Il profilo di concentrazione tende ad essere **lineare**, come nei casi classici in geometria cartesiana.
In altre parole, man mano che il raggio del cilindro cresce, o la parete diventa sempre più sottile, la geometria si **avvicina** a quella **planare**, e il comportamento del sistema si può assimilare a quello delle **lastre piane**.
#### Analogia con sistemi realistici e applicazioni biomediche
Questa osservazione ha **importanti implicazioni pratiche**:
- Nei dispositivi cilindrici come **cateteri porosi**, **capsule per rilascio di farmaci**, o **membrane tubolari**, il comportamento del trasporto può essere modellato come **planare** se lo spessore è piccolo rispetto al raggio.
- Il principio è utile anche nella valutazione di **protesi vascolari** o **dispositivi di rilascio controllato**, dove l’equilibrio tra superficie e flusso determina la **distribuzione spaziale** della specie attiva (es. farmaco, gas, nutrienti)
L’**obiettivo del modello** è mostrare come una corretta descrizione del profilo di concentrazione e del flusso possa spiegare il comportamento dei sistemi reali e guidare la progettazione di dispositivi più efficaci, evitando i limiti delle generazioni precedenti di protesi o dispositivi biomedicali.
#### Relazione tra forza spingente e flusso nel trasporto di materia
Nel processo di trasporto di materia attraverso una parete, abbiamo già visto come correlare la **forza spingente** (la differenza di concentrazione) al **flusso molare** usando relazioni come la legge di Fick o la legge di Newton, a seconda del meccanismo dominante.
Abbiamo ricavato la seguente espressione per il flusso diffusivo nella parete: $$J = -D \cdot \frac{dC}{dr}$$E per il flusso convettivo (trasporto dalla superficie verso il fluido in movimento), si utilizza: $$J = k_{C} \cdot (C_{s} - C_{\infty})$$Tuttavia, per applicare correttamente queste relazioni, manca ancora un elemento fondamentale: **la concentrazione interfaciale** $C_{s}$.
##### Chi determina la concentrazione interfacciale
Nel nostro modello, si assume spesso che la concentrazione alla superficie esterna del cilindro $C_s = C_{i,0}$​ sia nota. Ma **chi fissa questa concentrazione**?
Non siamo noi a stabilirla arbitrariamente. In realtà, questa concentrazione **dipende dal bilancio di materia** all’interfaccia tra il gel e il fluido esterno. Ciò significa che $C_{i,0}$​ **non è un dato di ingresso**, ma un valore che **risulta dall’equilibrio dei flussi** attraverso l’interfaccia.
La concentrazione che possiamo realmente fissare è quella nel seno della fase fluida, ovvero: $$C_{\infty} = \text{concentrazione in bulk}$$
#### Interpretazione dell'interfaccia come volume di controllo
Possiamo analizzare l’interfaccia tra gel e fluido come un **volume di controllo** infinitesimo. Questo volume ha alcune caratteristiche importanti:
- La **superficie di ingresso** (dal gel),
- La **superficie di uscita** (verso il fluido),
- **Volume nullo** (essendo un’interfaccia ideale).
Dato che il volume è nullo, anche i **termini di accumulo** e **generazione** sono nulli. Quindi, il **bilancio di materia** si riduce a: $$\dot{n}_{in} = \dot{n}_{out}$$Dove:
- $\dot{n}_{in}$ è la portata molare che proviene dal gel (per diffusione)
- $\dot{n}_{out}$ è la portata molare che va verso il fluido (per diffusione + convezione)
#### Calcolo del flusso entrante e uscente
##### Flusso entrante dal gel (diffusivo)
Il flusso in ingresso attraverso la parete esterna del cilindro (raggio $r_{0}$) è dato da: $$\dot{n}_{in} = J_{\text{gel}} \cdot A = \left( -D \cdot \frac{dC}{dr} \right |_{r = r_{0}}\bigg) \cdot (2\pi r_{0}L)$$Tuttavia, abbiamo già ricavato che il prodotto $J(r) \cdot r$ è costante nel gel, quindi possiamo calcolare il flusso **in qualsiasi punto** e il risultato sarà equivalente.
##### Flusso uscente nel fluido (convettivo + diffusivo)
La portata molare che esce verso la fase fluida è espressa mediante la **legge di Newton per il trasporto di materia**: $$\dot{n}_{out} = k_{c} \cdot (C_{i, 0} - C_{\infty}) \cdot (2\pi r_{0}L)$$
#### Equazione di bilacnio all'interfaccia
Eguagliando le due portate: $$\frac{C_{i, 0} - C_{i}^*}{\ln\left( \frac{r_{0}}{r_{i}} \right)} \cdot D = k_{c} \cdot (C_{i, 0} - C_{\infty})$$Questa equazione lega direttamente:
- la concentrazione all’interfaccia interna del gel $C_i^*$​,
- la concentrazione all’interfaccia esterna $C_{i,0}$​,
- la concentrazione in bulk $C_\infty$,
- e i parametri di trasporto $D$ e $k_c$​.
#### Somma delle resistenze al trasporto
Il concetto di **resistenza al trasporto** può ora essere introdotto. Scriviamo il flusso come: $$J = \frac{C_{i}^*-C_{\infty}}{R_{tot}}$$Dove $R_{tot}$ è la **resistenza totale**, data dalla somma delle due resistenze in serie:
- **Resistenza alla diffusione nel gel**: $$R_{\text{gel}} = \frac{\ln\left( \frac{r_{0}}{r_{i}} \right)}{D}$$
- **Resistenza al trasferimento convettivo nel fluido**: $$R_{\text{fluido}} = \frac{1}{k_{c}}$$
Quindi: $$R_{\text{tot}} = R_{\text{gel}} + R_{\text{fluido}} = \frac{\ln\left( \frac{r_{0}}{r_{i}} \right)}{D} + \frac{1}{k_{c}}$$
#### Espressione della portata molare totale
Abbiamo visto che il prodotto tra il raggio e il flusso diffusivo è costante all’interno del gel: $$r \cdot J(r) = \text{costante}$$Se valutiamo questo prodotto al raggio interno $r_{i}$, e moltiplichiamo per l’area della superficie interna del cilindro, otteniamo la **portata molare totale**: $$\dot{n} = 2\pi r_{i} L \cdot J(r_{i})$$Questa relazione è utile perché ci consente di esprimere il flusso totale in termini di un’unica valutazione del flusso, da cui derivare successivamente il comportamento complessivo del sistema.
#### Legge di Ohm per il trasporto di materia
Possiamo ora riorganizzare le relazioni ricavate per ottenere un'espressione **analoga alla legge di Ohm**. Infatti, nel caso elettrico: $$I = \frac{\Delta V}{R}$$Nel caso di trasporto di materia, possiamo scrivere in modo analogo: $$\dot{n} = \frac{\Delta C}{R_{\text{tot}}}$$
#### Conducibilità e coefficiente globale di trasporto
Nel contesto dei fenomeni di trasporto, il **reciproco della resistenza** viene definito come **conducibilità**. In ambito molecolare, questo concetto corrisponde al:
##### Coefficiente globale di trasporto di materia $k_{G}$
che rappresenta l’efficienza con cui la materia è trasferita tra due fasi attraverso tutte le barriere resistive: $$\dot{n} = k_{G} \cdot A \cdot \Delta C$$Dove $A$ è l'area della superficie di scambio
Quindi: $$k_{G} = \frac{1}{R_{\text{tot}}}$$Se si sommano più resistenze in serie, il coefficiente globale si ottiene come reciproco della **somma delle singole resistenze**.
#### Espressione delle resistenze nel sistema cilindrico
La resistenza totale al trasporto nel caso di un cilindro cavo permeabile è la somma di due contributi:
1. **Resistenza interna (nel gel):** $$R_{\text{gel}} = \frac{\ln\left( \frac{r_{0}}{r_{i}} \right)}{2\pi D_{i}L}$$
2. **Resistenza esterna (in fluido)**: $$R_{\text{fluido}} = \frac{1}{2\pi r_{0}Lk_{C}}$$Quindi: $$R_{\text{tot}} = R_{gel} + R_{\text{fluido}}$$e $$k_{G} = \left(  \frac{\ln\left( \frac{r_{0}}{r_{i}} \right)}{2\pi D_{i}L} + \frac{1}{2\pi r_{0}Lk_{C}}   \right)^{-1}$$
#### Analogia col caso piatto
Nel caso di **lastre piane**, la resistenza alla diffusione è più semplice, in quanto la geometria non introduce il termine logaritmico. La resistenza per diffusione attraverso una lastra di spessore $L$ è data da: $$R = \frac{L}{AD}$$Nel caso cilindrico, il termine logaritmico compare a causa della **curvatura**. Tuttavia, se $r_{0} \approx r_{i}$, ovvero se la parete è molto sottile, il termine: $$\ln\left( \frac{r_{0}}{r_{i}} \right)$$può essere approssimato con: $$\frac{r_{0}-r_{1}}{r_{i}}$$e la geometria si comporta come una **lastra piana**.
##### Importanza del coefficiente globale di trasporto
Nella pratica ingegneristica, soprattutto nella **progettazione di dispositivi di scambio** o nei **bioreattori**, è comune utilizzare il **coefficiente globale di trasporto di materia** piuttosto che la resistenza esplicita. Questo semplifica notevolmente i calcoli ed è utile nella modellazione empirica.
In sintesi: $$\dot{n} = k_{G} \cdot A \cdot (C^* - C_{\infty})$$Dove $C^*$ è la concentrazione alla superficie interna del gel e $C_{\infty}$ è quella nel bulk fluido. 
#### Estensione all'esercizio con geometria planare
Per esercizio, si suggerisce di applicare lo stesso approccio al caso di una **lastra di gel piana**, che separa due compartimenti:
- da un lato un fluido in scorrimento,
- dall’altro un gel a concentrazione costante.
La semplificazione dovuta all’assenza della curvatura permetterà di osservare più chiaramente la linearità del profilo di concentrazione.
Per completare il modello, bisogna tornare all’**equazione generale del bilancio di materia**, già ricavata in precedenza, e includere ora l’esplicitazione del **flusso molare** nelle due fasi. Attenzione: se l’equazione iniziale omette il termine di flusso, bisogna correggerla.
L’equazione di bilancio, in assenza di generazione e accumulo, deve sempre considerare i flussi in ingresso e uscita per garantire la conservazione della massa.
Per completare il modello, bisogna tornare all’**equazione generale del bilancio di materia**, già ricavata in precedenza, e includere ora l’esplicitazione del **flusso molare** nelle due fasi. Attenzione: se l’equazione iniziale omette il termine di flusso, bisogna correggerla.
L’equazione di bilancio, in assenza di generazione e accumulo, deve sempre considerare i flussi in ingresso e uscita per garantire la conservazione della massa.
#### Bilancio di materia e profilo radiale di concentrazione
Nel caso del trasporto diffusivo radiale in un cilindro cavo, abbiamo visto che il **bilancio di materia stazionario** porta alla seguente equazione differenziale: $$\frac{d}{dr}(r \cdot J(r)) = 0$$Questo implica che: $$r\cdot J(r) = \text{costante}$$Sostituendo la legge di Fick per il flusso diffusivo: $$J(r) = -D \cdot \frac{dC_{i}}{dr}$$Otteniamo: $$r\cdot\left( -D \cdot \frac{dC_{i}}{dr} \right) = \text{costante}$$Riordinando: $$\frac{dC_{i}}{dr} = -\frac{B}{D\cdot r}$$
##### Integrazione per il profilo di concentrazione
Integrando l'equazione precedente: 
###### Prima integrazione: 
$$\frac{dC_{i}}{dr} = \frac{B}{D\cdot r}$$Si integra rispetto a $r$: $$C_{i}(r) = A_{1}\cdot \ln r + A_{2}$$Quindi il **profilo di concentrazione** nel gel è **lineare rispetto al logaritmo del raggio**.
##### Determinazione delle costanti tramite condizioni al contorno
Per determinare i coefficienti $A_1$ e $A_{2}$, dobbiamo imporre due **condizioni al contorno**.
###### Prima condizione (interno del cilindro):
Nel punto $r = r_{i}$, conosciamo la concentrazione iniziale: $$C_{i}(r_{i}) = C_{i, i}$$Questa è una condizione diretta che può essere imposta subito nell’equazione del profilo.
###### Seconda condizione (interfaccia esterna, $r = r_{0}$)
Qui possiamo formulare una condizione **di bilancio di flussi** o come **condizione al contorno**. In regime stazionario, la **portata molare** che attraversa l’interfaccia deve essere la stessa in entrata e in uscita: $$\dot{n}_{\text{gel}} = \dot{n}_{\text{fluido}}$$
**Lato gel (diffusione)**: $$\dot{n}_{\text{gel}} = -D \cdot  \left. \frac{dC_{i}}{dr} \right |_{r = r_{0}} \cdot 2\pi r_{0}L $$
**Lato fluido (trasferimento convettivo)**: $$\dot{n}_{\text{fluido}} = k_{c} \cdot (C_{i}(r_{0}) - C_{\infty}) \cdot 2\pi r_{0}L$$Eguagliando: $$-D \cdot \left. \frac{dC_{i}}{dr} \right |_{r = r_{0}} = k_{c} \cdot (C_{i}(r_{0}) - C_{\infty})$$Riarragiando: $$\left. \frac{dC_{i}}{dr} \right |_{r = r_{0}} = -\frac{k_{c}}{D} \cdot (C_{i}(r_{0}) - C_{\infty})$$Questa è la **seconda condizione al contorno** da imporre sul profilo di concentrazione.
#### Applicazione delle condizioni per stimare $A_{1}$ e $A_{2}$
##### Prima condizione
Inserendo $r = r_{i}$ nell'equazione del profilo: $$C_{i, i} = A_{1} \cdot \ln r_{i} + A_{2}$$
##### Seconda condizione
Calcolando la derivata del profilo: $$\frac{dC_{i}}{dr} = \frac{A_{1}}{r}$$Quindi, in $r = r_{0}$ $$\frac{A_{1}}{r_{0}} = -\frac{k_{c}}{D}\cdot(A_{1} \cdot \ln r_{0} + A_{2} -C_{\infty})$$Ora abbiamo **due equazioni** in due incognite ($A_{1}, A_{2}$). Possiamo risolverle con sostituzione o sistema lineare per ricavare l'espressione completa del profilo $C_{i}(r)$.  
##### Derivazione della condizione al contorno esterno
Per ottenere il **profilo di concentrazione** della specie $C_{i}(r)$ nel gel cilindrico, siamo partiti da una soluzione generale del tipo: $$C_{i}(r) = A_{1} \cdot \ln r + A_{2}$$Derivando rispetto a $r$, otteniamo: $$\frac{dC_{i}}{dr} = A_{1} \cdot \frac{1}{r}$$Questa derivata va **valutata nel punto** $r = r_{0}$, cioè al raggio esterno del cilindro, perché si applica la **seconda condizione al contorno**. Quindi: $$\left. \frac{dC_{i}}{dr} \right|_{r=r_{0}} = \frac{A_{1}}{r_{0}}$$
##### Equazione del bilancio al raggio esterno
Dalla **condizione di equilibrio del flusso** all’interfaccia tra gel e fluido, si ottiene: $$-D \cdot \left. \frac{dC_{i}}{dr} \right |_{r = r_{0}} = k_{c} \cdot (C_{i}(r_{0}) - C_{\infty})$$Sostituendo le espressioni:
- $\frac{dC_{i}}{dr} = \frac{A_{1}}{r_{0}}$
- $C_{i}(r_{0}) = A_{1} \cdot \ln r_{0} + A_{2}$
L'equazione diventa: $$-D \cdot \frac{A_{1}}{r_{0}} = k_{c} \cdot (A_{1} \cdot \ln r_{0} + A_{2} - C_{\infty})$$Questa è la **seconda equazione** necessaria per determinare i coefficienti $A_{1}$ e $A_{2}$
##### Condizione al contorno interno
Alla superficie interna del cilindro, $r = r_{i}$, la concentrazione è nota e pari a $C_{i}(r_{i}) = C_{i, i}$. Usando l'espressione del profilo di concentrazione: $$C_{i, i} = A_{1} \cdot \ln r_{i} + A_{2}$$Questo rappresenta la **prima equazione**.
#### Sistema di equazioni da risolvere
Ricapitolando, abbiamo: 
1. $C_{i, i} = A_{1} \cdot \ln r_{i} + A_{2}$
2. $-D \cdot \frac{A_{1}}{r_{0}} = k_{c} \cdot (A_{1} \cdot \ln r_{0} + A_{2} - C_{\infty})$
Le **incognite** sono $A_{1}$ e $A_{2}$, mentre tutti gli altri parametri sono **noti**: 
- $C_{i, i}$: concentrazione all'interfaccia interna
- $r_{i}, r_{0}$: raggi del cilindro
- $D$: coefficiente di diffusione nel gel
- $k_{c}$: coefficiente di trasferimento di materia all'esterno
- $C_{\infty}$: concentrazione nella fase fluida esterna
Questo sistema può essere risolto per determinare il **profilo completo della concentrazione**
#### Effetto della geometria sulla forma del profilo
È importante notare che il **profilo di concentrazione logaritmico** nasce dalla **geometria cilindrica**. Se il trasporto avvenisse in una **geometria piana**, come in una lastra, il profilo sarebbe **lineare**.
Infatti, nella geometria piana, l'equazione differenziale sarebbe: $$\frac{d^2C}{dz^2} = 0$$con soluzione: $$C(z) = A \cdot z + B$$La **presenza del logaritmo** è quindi una conseguenza diretta della **curvatura** introdotta dalla geometria cilindrica.
Il metodo illustrato ci ha permesso di determinare il profilo $C_i(r)$ nel gel, utilizzando due condizioni al contorno fisicamente motivate:
- Continuità del flusso alla superficie esterna,
- Concentrazione nota alla superficie interna.
Questo approccio sarà utile anche quando estenderemo la trattazione alla **teoria del film**, che introduce un ulteriore strato di resistenza esterna, spesso modellato come uno strato limite stazionario.
Nel prossimo incontro saranno proposti **esercizi applicativi** e introdotta la **teoria del film stazionario**, con un confronto tra le diverse geometrie (cilindrica e planare).

