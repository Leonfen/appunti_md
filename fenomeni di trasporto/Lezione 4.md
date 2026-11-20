# Introduzione alla legge di Newton nei fenomeni di trasporto
Quando si studiano i fenomeni di trasporto nei fluidi, è essenziale comprendere come si sviluppano le forze interne e come queste influenzino il moto del fluido stesso. Una delle proprietà fondamentali che emergono da questi studi è la correlazione tra sforzo e deformazione, concetto che Newton ha formulato sulla base di esperimenti con fluidi a basso peso molecolare.
## Metodo sperimentale di Newton
Newton ha dedotto la sua legge osservando il comportamento di un fluido in presenza di una lastra galleggiante. L’esperimento consisteva nel porre una sottile lastra su un liquido e applicare una forza per metterla in movimento. Misurando la velocità con cui la lastra si spostava e la forza necessaria per mantenerla in moto, Newton ha individuato una relazione diretta tra questi parametri.
In particolare, ha osservato che:
- La forza richiesta aumentava all’aumentare della superficie della lastra.
- La forza era inversamente proporzionale alla distanza tra la lastra e il fondo del recipiente.
- A parità di superficie e distanza, la velocità risultava proporzionale alla forza applicata.
Queste osservazioni hanno portato alla formulazione della relazione fondamentale per la viscosità dei fluidi, che descrive il comportamento dei fluidi newtoniani.
## Relazione tra velocità e sforzo di taglio
Analizzando il movimento della lastra su un fluido contenuto in un canale rettangolare, si può notare che il profilo di velocità all’interno del fluido assume un andamento lineare. Questo significa che la velocità varia in modo proporzionale alla distanza dalla superficie inferiore del canale.
Matematicamente, si può esprimere la variazione della velocità con la profondità attraverso il concetto di gradiente di velocità: $$\frac{dv}{dy}$$Questa quantità rappresenta la variazione della velocità in funzione della distanza $y$ dal fondo del canale. La legge di Newton per la viscosità stabilisce che lo sforzo tangenziale $\tau$ è proporzionale a questo gradiente: $$\tau = \mu \frac {dv}{dy}$$Dove $\mu$ è la viscosità dinamica del fluido.
## Condizioni di stazionarietà e transitori del moto
È importante notare che la legge di Newton non è sempre valida in ogni condizione. Essa si applica in condizioni di regime stazionario, ovvero quando il moto della lastra e del fluido ad essa circostante ha raggiunto un equilibrio e non varia più nel tempo.
Nel caso in cui la lastra venga inizialmente messa in movimento, si osserva un periodo transitorio in cui non tutti gli elementi del fluido risentono immediatamente dell’effetto di trascinamento. All’istante iniziale, il fluido in prossimità del fondo del canale rimane fermo, mentre gli strati superiori vengono gradualmente coinvolti nel moto.
Se il canale è sufficientemente lungo, si raggiunge un punto in cui la velocità della lastra e quella degli strati fluidi si stabilizzano. Da quel momento in poi, la forza applicata rimane costante e il profilo di velocità non varia più nel tempo: si è raggiunto lo stato stazionario.
### Proporzionalità e interpretazione della legge di Newton nei fenomeni di trasporto
Un concetto fondamentale nell'analisi dei fenomeni di trasporto è la corretta interpretazione della proporzionalità all'interno delle equazioni fisiche. Spesso si tende a confondere il significato di “proporzionale” con il concetto più generico di “dipendenza funzionale”. Tuttavia, dire che una grandezza è proporzionale a un'altra significa affermare che tra le due esiste una relazione di tipo lineare, ossia: $$F = C \cdot A \cdot U$$Dove $C$ è una costante di proporzionalità. Questa espressione indica che la relazione tra le variabili segue una legge lineare con pendenza costante. È importante non confondere questo con una dipendenza quadratica o di altro tipo. Se, ad esempio, si volesse esprimere che una forza dipende dal quadrato del gradiente di velocità, la relazione matematica corretta sarebbe: $$F \propto (\nabla v)^2$$Sapere tradurre correttamente le relazioni fisiche in espressioni matematiche è essenziale per comprendere i fenomeni di trasporto e per risolvere problemi pratici con precisione.
## Fenomeni di trasporto e bilanci fisici
Nel contesto dei fenomeni di trasporto, la legge di Newton viene interpretata non solo come un'espressione della forza esercitata su un fluido, ma anche in termini di trasporto di quantità di moto. Infatti, nel caso dell’esperimento con la lastra che scorre su un fluido, possiamo considerare la forza come una quantità trasmessa agli strati di fluido sottostanti.
Quando la lastra si muove, essa trascina con sé il fluido immediatamente adiacente, inducendo un effetto che si propaga verso gli strati inferiori. Questo può essere visto in due modi:
1. **Interpretazione meccanica**: la forza viene trasmessa dalla superficie della lastra verso il basso.
2. **Interpretazione in termini di quantità di moto**: la lastra trasferisce quantità di moto agli strati di fluido sottostanti, permettendo loro di acquisire velocità.
Questo concetto di trasferimento non si limita alla quantità di moto: esso è applicabile anche al trasporto di altre grandezze fisiche, come la materia e il calore. Ad esempio:
- Nel **trasporto di materia**, il meccanismo è descritto da equazioni formali simili a quelle della viscosità.
- Nel **trasporto di calore per conduzione**, si utilizza un'equazione analoga, dove il flusso di calore dipende dal gradiente di temperatura.
### Concetto di flusso e bilanci di trasporto
Per analizzare i fenomeni di trasporto, un concetto chiave è quello di **flusso**. Mentre il termine "portata" è intuitivamente compreso (ad esempio, la portata d’acqua di una pompa si misura come volume per unità di tempo), il flusso è una quantità più generale.
In un sistema di trasporto, per scrivere un’equazione di bilancio, è necessario definire un **volume di controllo**, ovvero una regione dello spazio attraverso la quale il trasporto di materia, quantità di moto o energia può essere analizzato. Il trasporto non avviene all’interno del volume in sé, ma attraverso la sua superficie.
Matematicamente, il flusso di una grandezza $\Phi$ attraverso una superficie $S$ si esprime come: $$J = \frac{\Phi}{A \cdot t}$$In altre parole, il flusso rappresenta la quantità di una grandezza trasmessa attraverso un’unità di superficie per unità di tempo.
#### Concetto di flusso nei fenomeni di trasporto
Per comprendere come si distribuisce la materia in un sistema, è fondamentale quantificare il trasferimento di grandezze fisiche attraverso una superficie nell’unità di tempo. Questo approccio è essenziale per analizzare fenomeni come il trasporto di sostanze chimiche, calore o quantità di moto.
Un esempio pratico può essere il caso dell’esposizione a un veleno disperso nell’aria. Per determinare il rischio di intossicazione, non basta conoscere la quantità totale di veleno assorbita dall’organismo, ma è necessario valutare la **velocità specifica di assorbimento per unità di superficie corporea**. Questo parametro permette di confrontare il rischio tra individui di diverse dimensioni, indipendentemente dalla loro massa corporea.
In generale, il **flusso** è una misura della quantità di una grandezza scambiata dal sistema per unità di tempo e per unità di superficie. Si definisce matematicamente come: $$J = \frac {\Delta \Phi}{\Delta t \cdot A}$$Dove $J$ è il flusso, $\Phi$ è la grandezza trasportata (ad esempio massa, energia o quantità di moto), $\Delta t$ è l'intervallo di tempo e $A$ è la superficie attraverso cui avviene il trasporto.
#### Interpretazione del flusso come trasporto di quantità di moto
Abbiamo già visto che lo **sforzo tangenziale** può essere interpretato come una forza applicata su una superficie. Tuttavia, è utile considerarlo anche come un flusso di quantità di moto.
Vi invito a verificare dimensionalmente questa equivalenza:
- La quantità di moto è data da: $$p = m \cdot v$$
- Lo sforzo, definito come forza per unità di superficie, può essere espresso come un flusso di quantità di moto: $$\tau = \mu \frac {dv}{dy}$$
Osserviamo che questa stessa struttura funzionale può essere utilizzata per descrivere altri fenomeni di trasporto: 
- Il **flusso di materia** è proporzionale al gradiente di concentrazione: $$J_m = -D \frac{dC}{dx}$$
- Il **flusso di calore** è proporzionale al gradiente di temperatura (legge di Fourier): $$q = -k \frac{dT}{dx}$$
In tutti questi casi, il trasporto avviene in risposta a un gradiente spaziale della grandezza in questione (quantità di moto, materia o calore).
#### Concetto di concentrazione e relazione con la quantità di moto
Un altro aspetto cruciale nell’analisi del trasporto è il concetto di **concentrazione**. Per qualsiasi grandezza estensiva, la concentrazione si ottiene rapportandola a un volume o a una massa di riferimento.
Ad esempio, se consideriamo la massa $M$ di una specie chimica all'interno di un volume $V$, possiamo definire la sua concentrazione come: $$C = \frac M V$$Analogamente, la quantità di moto può essere interpretata in termini di concentrazione. Poiché la quantità di moto è data da massa per velocità, possiamo definirne una concentrazione riferita all’unità di massa: $$C_p = \frac p m = v$$Se il sistema è a densità uniforme, possiamo anche esprimerla per unità di volume, moltiplicando o dividendo per la densità $\rho$. Questo porta alla relazione: $$C_p = \rho v$$che conferma che la velocità è, a tutti gli effetti, una **misura della concentrazione della quantità di moto**.
### Interpretazione del segno negativo nella legge di newton per la viscosità
In molte formulazioni della legge di Newton per la viscosità, si trova un **segno negativo** che ha un significato fisico ben preciso. Questa notazione è strettamente correlata all’interpretazione della legge in termini di **trasporto di quantità di moto**.
È essenziale comprendere il significato di un’equazione, non limitandosi a manipolare le sue espressioni matematiche. Non verranno introdotti concetti complessi come i **tensori**, né bilanci differenziali avanzati, poiché ci concentreremo su sistemi a parametri concentrati o unidimensionali. Tuttavia, per evitare errori concettuali, è fondamentale **leggere** e **interpretare** le equazioni correttamente.
#### La viscosità come proprietà del materiale
L’equazione di Newton per la viscosità descrive lo **sforzo tangenziale** $\tau$ come proporzionale al gradiente di velocità $dv/dy$: $$\tau = - \mu \frac{dv}{dy}$$Dove:
- $\mu$ è la **viscosità dinamica**, una proprietà intrinseca del materiale.
- $dv/dy$ rappresenta la variazione della velocità lungo la direzione perpendicolare alla superficie del liquido.
- Il segno negativo indica che lo sforzo è orientato in direzione opposta al gradiente di velocità.
Questo significa che **lo sforzo che il fluido oppone al movimento non è imposto dall’esterno**, ma è una risposta interna del fluido alla sollecitazione. In altre parole, la viscosità rappresenta la **resistenza del fluido alla trasmissione del moto**: maggiore è la viscosità, maggiore sarà la forza necessaria per ottenere un determinato gradiente di velocità.
##### Significato del segno negativo e analogia con la legge di Ohm
Il segno negativo nella legge di Newton non è un dettaglio trascurabile, ma esprime la direzione del trasporto di quantità di moto. Un’analogia utile per comprenderlo è la **legge di Ohm per i circuiti elettrici**, che stabilisce la relazione tra tensione $V$, resistenza $R$ e corrente $I$. $$V = R \cdot I$$In questa equazione: 
- $V$ **è la causa** del moto delle cariche elettriche (la differenza di potenziale)
- $I$ **è l'effetto**, ovvero il flusso di corrente risultante.
La differenza di potenziale è ciò che **spinge** le cariche elettriche a muoversi. Senza una differenza di potenziale, non ci sarebbe corrente.
Analogamente, nella legge di Newton per la viscosità:
- Il **gradiente di velocità** è la causa del trasporto.
- Lo **sforzo tangenziale** è l’effetto risultante.
Il segno negativo indica che il trasporto di quantità di moto avviene **dal punto a velocità maggiore verso quello a velocità minore**. Senza questo segno, l’equazione implicherebbe un trasporto nella direzione opposta, il che è fisicamente errato.
### Flussi in fluidi newtoniani e non newtoniani
Nei fluidi **Newtoniani**, la relazione tra lo sforzo e il gradiente di velocità è lineare e la viscosità $\mu$ è una costante caratteristica del materiale. Tuttavia, non tutti i fluidi seguono questa legge.
Nei **fluidi non Newtoniani**, la viscosità non è più una proprietà costante, ma varia con le condizioni operative, in particolare con il gradiente di velocità. In questi casi, la relazione tra sforzo e gradiente può essere descritta con una legge di potenza: $$\tau = k \bigg(\frac{dv}{dy}\bigg)^n$$Dove:
- $k$ è un coefficiente dipendente dal fluido.
- $n$ è l'esponente che determina il comportamento del fluido.
A seconda del valore di $n$: 
- Se $n > 1$, la viscosità **aumenta** con il gradiente (fluidi dilatanti).
- Se $n < 1$, la viscosità **diminuisce** con il gradiente (fluidi pseudoplastici).
Questo significa che, nei fluidi non Newtoniani, la viscosità non è più una caratteristica intrinseca del materiale, ma **dipende dalle condizioni di flusso**.
#### Flussi nei fluidi non newtoniani e sospensioni
Abbiamo introdotto un nuovo concetto importante per descrivere il comportamento di alcuni fluidi: **lo sforzo di resa**. Questo parametro caratterizza i materiali che non iniziano a fluire immediatamente quando viene applicata una sollecitazione, ma necessitano di superare una soglia minima di sforzo affinché il moto abbia inizio.
Al di sopra di questo valore critico, il fluido può comportarsi in modi diversi:
- Seguire una **legge di Newton**, con una relazione lineare tra sforzo e gradiente di velocità.
- Seguire una **legge di potenza**, tipica dei fluidi non Newtoniani, in cui la viscosità varia con il gradiente di velocità.
##### Il sangue: fluido non newtoniano
Quando analizziamo il comportamento del sangue, dobbiamo considerarlo come un **fluido complesso**, composto da una fase liquida ricca di proteine (albumina, fibrinogeno, ecc.) e da **corpi sospesi solidi**, come globuli rossi, globuli bianchi e piastrine.
Il sangue non si comporta come un fluido Newtoniano per due motivi principali:
1. **Presenza di uno sforzo di resa** → Il sangue richiede una sollecitazione minima per iniziare a fluire.
2. **Composizione eterogenea** → I globuli rossi non si muovono indipendentemente l'uno dall'altro, ma tendono ad aggregarsi formando strutture chiamate **roleaux**. Questo influenza significativamente la dinamica del flusso sanguigno.
##### Concetto di sospensione e viscosità effettiva
Un fluido che contiene particelle sospese viene definito **sospensione**. In generale, possiamo avere:
- **Sospensioni diluite**, in cui le particelle sono disperse in modo indipendente.
- **Sospensioni concentrate**, in cui le particelle interagiscono tra loro, influenzando la dinamica del fluido.
Quando la frazione volumetrica di particelle sospese è **bassa**, è possibile definire una **viscosità apparente**, che rappresenta una proprietà media del fluido. Questa dipende da due fattori:
1. **La viscosità del mezzo fluido**, che può essere Newtoniano o non Newtoniano.
2. **La concentrazione dei corpuscoli sospesi**, che aumenta la resistenza al moto
Tuttavia, nelle sospensioni **concentrate**, la definizione di viscosità apparente diventa meno precisa, poiché il flusso è fortemente influenzato dalle interazioni tra particelle. Nel caso del sangue, ad esempio, l'adesione tra i globuli rossi modifica radicalmente il comportamento reologico, rendendo necessaria una descrizione più dettagliata della **eterogeneità della sospensione**.
# Differenza tra termodinamica e fenomeni di trasporto
Prima di approfondire i fenomeni di trasporto, è utile fare un ripasso conciso della **termodinamica** e della **cinetica**, poiché questi concetti saranno fondamentali nelle nostre analisi.
La **termodinamica** si occupa dello studio dei sistemi all’**equilibrio**. In generale, i sistemi evolvono spontaneamente verso il loro **stato energetico minimo**, e quando raggiungono l’equilibrio, le loro proprietà non variano più nel tempo. Quando analizziamo un sistema in termini termodinamici, assumiamo che esso abbia avuto il tempo sufficiente per raggiungere questa condizione di stabilità.

I **fenomeni di trasporto**, invece, riguardano processi che avvengono **lontano dall’equilibrio**. Il nostro obiettivo è comprendere la velocità con cui questi fenomeni si verificano e correlarla a una **forza motrice** e a una **resistenza** offerta dal sistema.
In sintesi:
- **Termodinamica** → Studio dei sistemi all’equilibrio.
- **Fenomeni di trasporto** → Studio dei processi che avvengono lontano dall’equilibrio.
I fenomeni di trasporto sono governati da **principi di conservazione**, che vengono descritti mediante **equazioni di bilancio**.
## Equazioni di bilancio e equazioni costitutive
Per studiare i fenomeni di trasporto, scriveremo **equazioni di bilancio**, che esprimono i principi di conservazione per quantità fondamentali come **massa, energia e quantità di moto**.
A queste equazioni, si associano le **equazioni costitutive**, che descrivono come una grandezza fisica risponda agli stimoli esterni.
### Differenza tra Equazioni di Bilancio ed Equazioni Costitutive
- Le **equazioni di bilancio** derivano da principi fondamentali di conservazione e valgono per tutti i sistemi.
- Le **equazioni costitutive** caratterizzano il comportamento di un sistema specifico e descrivono come esso risponde agli stimoli.
Esempi:
- La **legge di Newton per la viscosità** è un’equazione costitutiva che descrive il comportamento dei fluidi Newtoniani.
- Nei **fluidi non Newtoniani**, l’equazione costitutiva cambia e può essere rappresentata con una **legge di potenza**.
Le equazioni costitutive verranno utilizzate anche nello studio della **cinetica delle reazioni chimiche**, dove saranno applicate in modo diverso rispetto ai fenomeni di trasporto.
### Velocità dei fenomeni e assunzione di equilibrio
Quando analizziamo diversi fenomeni fisici o chimici, dobbiamo confrontare le loro **scale temporali**. Se un fenomeno avviene molto velocemente rispetto agli altri, possiamo **assumere che esso sia sempre all’equilibrio** rispetto agli altri processi.
Ad esempio, se una trasformazione chimica avviene molto rapidamente, possiamo trattarla come **istantanea** rispetto ad altri fenomeni più lenti. Questo approccio è utile per semplificare i modelli matematici.
In altre parole:
- Se un fenomeno è **molto veloce**, possiamo **assumere che sia all’equilibrio**
- Se un fenomeno è **lento**, dobbiamo considerare la sua evoluzione nel tempo.
Questa distinzione sarà importante quando analizzeremo il trasporto di **soluti tra solventi** con caratteristiche chimico-fisiche diverse.
### Distribuzione di un soluto tra due solventi
Un caso pratico di applicazione della termodinamica e dei fenomeni di trasporto è la **ripartizione di un soluto tra due solventi**, come un sistema **acqua-olio**.
Se iniettiamo un piccolo volume di soluto in un recipiente contenente acqua e olio, inizialmente la concentrazione del soluto sarà **molto alta nel punto di iniezione**. Con il tempo, il soluto si distribuirà tra le due fasi, tendendo a raggiungere una **distribuzione di equilibrio**.
Tuttavia, il processo attraverso cui questa distribuzione avviene è un **fenomeno di trasporto**, governato da leggi che correlano la velocità di diffusione del soluto a forze motrici come i **gradienti di concentrazione**.
Nel corso delle prossime lezioni, approfondiremo come modellare questi fenomeni, applicando equazioni di bilancio e principi di conservazione per descrivere il comportamento del sistema nel tempo.
#### Distribuzione di un soluto tra due fasi e il ruolo della termodinamica nei fenomeni di trasporto
Quando una sostanza, come un **ormone**, viene introdotta in un sistema composto da due fasi non miscibili, ad esempio **olio e acqua**, essa tenderà a distribuirsi tra le due fasi in base alle sue proprietà chimico-fisiche.
La **forza motrice** del trasporto di materia è la differenza di concentrazione tra le due fasi. Inizialmente, l’ormone si troverà solo nella fase acquosa, ma con il tempo si distribuirà tra le due fasi fino a raggiungere una **condizione di equilibrio**.
Se rappresentiamo graficamente la **concentrazione dell’ormone nelle immediate vicinanze dell’interfaccia olio-acqua**, osserveremo che essa cresce nel tempo fino a raggiungere un valore massimo. A quel punto, il soluto comincerà a migrare verso la fase oleosa, poiché essendo **idrofobico** avrà maggiore affinità con l’olio.
#### Passaggi del trasporto dell'ormone tra acqua e olio
Il processo di distribuzione dell’ormone avviene in più fasi:
1. **Diffusione nell’acqua** → L’ormone si distribuisce all’interno della fase acquosa.
2. **Attraversamento dell’interfaccia** → L’ormone si accumula vicino all’interfaccia olio-acqua e inizia a trasferirsi nella fase oleosa.
3. **Diffusione nell’olio** → Una volta attraversata l’interfaccia, l’ormone si distribuisce nella fase oleosa fino a raggiungere l’equilibrio.
Ogni passaggio richiede un certo **tempo** e il raggiungimento dell’equilibrio avviene solo quando la concentrazione dell’ormone nelle due fasi non varia più nel tempo e nello spazio.
#### Equilibrio termodinamico e limiti del trasporto
Quando si raggiunge l’**equilibrio termodinamico**, le concentrazioni dell’ormone nelle due fasi sono correlate da una costante di distribuzione. Questo rappresenta il **massimo grado di separazione** che può essere ottenuto nel sistema.
Dal punto di vista dei fenomeni di trasporto, l’equilibrio termodinamico impone un **limite superiore** alla quantità di ormone che può essere trasferita nella fase oleosa. Anche accelerando la velocità di trasporto, non sarà possibile superare questo limite.
Quindi, la **termodinamica** ci fornisce un obiettivo chiaro:
- Possiamo **accelerare** la velocità di trasferimento dell’ormone, ma **non possiamo aumentare la quantità finale** che verrà trasferita.
- Questo concetto è cruciale quando si studiano i fenomeni di trasporto e sarà ripreso in diverse applicazioni pratiche.
#### Equilibrio all'interfaccia e approssimazioni nei modelli di trasporto
Un aspetto importante dei fenomeni di trasporto è la possibilità di fare **approssimazioni** per semplificare i modelli. Se il **tempo necessario all’ormone per attraversare l’interfaccia** è molto più breve rispetto al **tempo richiesto per distribuirsi nelle due fasi**, possiamo **assumere che l’interfaccia sia sempre in equilibrio**.
Questa ipotesi è utile perché permette di modellare il trasferimento dell’ormone senza dover considerare in dettaglio il processo di attraversamento dell’interfaccia. In altre parole, si assume che la concentrazione dell’ormone **nella zona acquosa e nella zona oleosa immediatamente adiacente all’interfaccia** raggiunga rapidamente un valore costante.
Questa **semplificazione** è essenziale in molte applicazioni pratiche dei fenomeni di trasporto, perché riduce la complessità matematica dei modelli senza compromettere la loro accuratezza.
#### Importanza della termodinamica nei fenomeni di trasporto
Lo studio della termodinamica nei fenomeni di trasporto è fondamentale per due motivi principali:
1. **Definisce un limite massimo** → La termodinamica stabilisce il massimo livello di distribuzione di un soluto tra due fasi.
2. **Permette di fare approssimazioni** → In molti casi, possiamo trattare l’interfaccia come **istantaneamente in equilibrio**, semplificando l’analisi del fenomeno.
Comprendere questi concetti è cruciale per sviluppare modelli affidabili e per ottimizzare processi di separazione, trasporto e reazioni chimiche in sistemi multifase.
## Concetto di fase e stato fisico
Nel nostro studio, il termine **fase** si riferisce a una porzione di un sistema caratterizzata da un unico **stato fisico** (solido, liquido o gassoso) e da una composizione chimica uniforme.
Quando parliamo di **fase acquosa e fase oleosa**, ci riferiamo a due fasi **liquide non miscibili** con proprietà chimico-fisiche diverse. Comprendere queste differenze è essenziale per analizzare fenomeni di trasporto che coinvolgono più fasi.
Nel prosieguo del corso, approfondiremo questi concetti applicandoli a diversi contesti e vedremo come il trasporto di materia si combini con reazioni chimiche e altri processi fisici.
### Equilibri di fase e fenomeni di trasporto nei biomateriali
Nello studio dei **biomateriali** e dei fenomeni di trasporto, è fondamentale comprendere gli **equilibri di fase**. Questi ci permettono di determinare **quali fasi coesistono** in un sistema e in quali proporzioni, a seconda di temperatura e pressione.
Ad esempio, nei solidi si possono distinguere diverse **zone cristallografiche**, la cui distribuzione all'equilibrio è rappresentata nei **diagrammi di fase**. Questi diagrammi mostrano come cambia la composizione delle fasi presenti in funzione delle condizioni esterne.
Gli equilibri si distinguono in tre categorie principali:
- **Equilibri di fase** → Descrivono la coesistenza di stati fisici diversi (solido, liquido, gas).
- **Equilibri fisici** → Riguardano le transizioni tra fasi senza trasformazioni chimiche.
- **Equilibri chimici** → Descrivono il bilancio tra reagenti e prodotti in una reazione chimica.
### Tensione di vapore ed equilibrio tra fase liquida e gassosa

Un concetto chiave nell’equilibrio di fase è la **tensione di vapore**. Supponiamo di prendere un **liquido puro** e lasciarlo evaporare in un recipiente chiuso. Dopo un certo tempo, una parte delle molecole passerà dalla fase liquida alla fase gassosa.
Se il sistema viene lasciato a riposo abbastanza a lungo, si raggiunge una **condizione di equilibrio**, in cui la velocità di evaporazione e quella di condensazione si bilanciano. La pressione esercitata dal vapore in queste condizioni è chiamata **tensione di vapore** e dipende da:
- La **temperatura** → Più alta è la temperatura, maggiore è la tensione di vapore.
- Le **forze intermolecolari** → Liquidi con interazioni più deboli evaporano più facilmente.
Se nel sistema è presente **aria o altre specie gassose**, la pressione totale sarà la somma delle pressioni parziali di tutte le componenti, secondo la **legge di Dalton**. In questo caso, la pressione parziale dell’acqua sarà uguale alla sua tensione di vapore solo se l’aria è completamente satura di vapore acqueo.
#### Effetto della solubilità sulla tensione di vapore: la legge di Raoult

Se al liquido puro viene aggiunto un soluto **non volatile**, la tensione di vapore diminuisce. Questo effetto è descritto dalla **legge di Raoult**, che afferma che la pressione parziale di un componente volatile in una soluzione è proporzionale alla sua **frazione molare**: $$P_A = x_A P_A^0$$Dove:
- $P_A$ è la pressione parziale della componente volatile.
- $x_A$ è la sua frazione molare nella soluzione
- $P_A ^ 0$ è la tensione di vapore del liquido puro.
Ciò significa che, **maggiore è la quantità di soluto disciolto, minore sarà la pressione di vapore del solvente**. Questo principio è alla base di fenomeni come l’**innalzamento ebullioscopico** e l’**abbassamento crioscopico**.
## Soluzioni, sospensioni ed emulsioni

Nei sistemi reali, spesso ci troviamo di fronte a **miscele complesse**, che possono essere classificate in base alla loro composizione e al loro comportamento fisico.
### Definizioni fondamentali

- **Soluzione** → Una miscela omogenea in cui il soluto è completamente disperso nel solvente a livello molecolare.
- **Sospensione** → Una miscela eterogenea in cui una fase solida è dispersa in una fase liquida.
- **Emulsione** → Una miscela di due liquidi immiscibili (es. acqua e olio) stabilizzata da un tensioattivo.
- **Aerosol** → Una sospensione di particelle liquide o solide in un gas.
Quando parliamo di **elettroliti**, facciamo riferimento a soluti che si **dissociano in ioni** quando disciolti in acqua, contribuendo alla conducibilità elettrica della soluzione. Alcune specie chimiche si dissociano completamente (**elettroliti forti**), mentre altre solo parzialmente (**elettroliti deboli**).
## Colloidi: fase intermedia tra soluzioni e sospensioni

I **colloidi** rappresentano uno stato della materia **intermedio** tra soluzioni e sospensioni. In una soluzione, le particelle sono completamente disperse, mentre in una sospensione si possono distinguere chiaramente due fasi.
Nei sistemi **colloidali**, invece, le particelle disperse hanno dimensioni comprese tra 1 e 1000 nanometri e rimangono sospese grazie alle forze intermolecolari. Alcuni esempi includono:
- **Gelatina** (fase solida dispersa in una fase liquida).
- **Latte** (emulsione di grassi in acqua).
- **Fumo** (particelle solide sospese in un gas).
I colloidi sono fondamentali in vari ambiti, dalla medicina (dispersioni di farmaci) alla scienza dei materiali.
### Colloidi e solubilità nei sistemi liquidi
I **colloidi** rappresentano uno stato intermedio tra soluzioni e sospensioni. In questi sistemi, il soluto possiede una **struttura molecolare complessa**, che gli impedisce di dissolversi completamente nel solvente, pur rimanendo **finemente disperso**.
Un esempio pratico è la preparazione della **pasta**: quando la farina viene mescolata con acqua, si formano dei **grumi**, poiché gli **amidi** presenti assorbono l’acqua senza sciogliersi completamente. Questo fenomeno è tipico dei colloidi, dove le molecole si aggregano formando **strutture idratate** ma senza creare una vera soluzione omogenea.
Tra i colloidi più comuni troviamo:
- **Soluzioni enzimatiche**, in cui enzimi ad alto peso molecolare rimangono dispersi nel solvente.
- **DNA e proteine**, che presentano una fase dispersa ma vengono trattati spesso come soluzioni.
I colloidi **assorbono grandi quantità di acqua**, formando legami intermolecolari e creando strutture idratate che influenzano le proprietà del sistema.
#### Solubilità e misurazione della concentrazione

La **solubilità** misura la quantità di una sostanza che può dissolversi in un determinato solvente. Si esprime come **concentrazione** e può essere misurata in diverse unità, tra cui:
- Moli per litro (**mol/L**).
- Grammi di soluto per **100 mL di solvente**.
- Percentuale in peso o volume.
La solubilità dipende dalla **polarità** della sostanza:
- **I soluti polari** si sciolgono bene nei solventi polari (es. zucchero in acqua).
- **I soluti apolari** si sciolgono meglio in solventi apolari (es. oli in benzene).
### Equilibrio tra gas e liquidi: effetto di pressione e temperatura
Un caso particolare di equilibrio di fase è la **solubilità di un gas in un liquido**.
#### Effetto della temperatura sulla solubilità dei gas

La solubilità di un gas in un liquido **diminuisce all’aumentare della temperatura**. Questo avviene perché un aumento della temperatura:
1. Fornisce energia alle molecole di gas, favorendone l’evaporazione.
2. Spinge il gas a trovarsi **preferenzialmente in fase gassosa** piuttosto che dissolto nel liquido.
Esempio: **Ossigeno in acqua**
- A **temperature basse**, l’ossigeno si scioglie più facilmente nell’acqua.
- A **temperature alte**, la solubilità dell’ossigeno diminuisce, portando alla sua fuoriuscita dalla fase liquida.
#### Effetto della pressione sulla solubilità dei gas
A differenza della temperatura, **aumentare la pressione** fa aumentare la solubilità di un gas nel liquido. Maggiore è la pressione, più il gas viene “spinto” a dissolversi nel liquido.
Esempio: **Acqua gassata**
- In una bottiglia sigillata, la **CO₂ è disciolta in acqua** grazie all’alta pressione.
- Quando la bottiglia viene aperta, la pressione diminuisce e il gas esce dalla soluzione sotto forma di bollicine.
### Legge di Henry: relazione tra gas e liquido all'equilibrio

Quando un gas è in equilibrio con un liquido, esiste una relazione tra la **concentrazione del gas disciolto** e la **pressione parziale del gas sopra il liquido**. Questa relazione è descritta dalla **legge di Henry**: $$C = k_H \cdot P$$Dove:
- $C$ è la concentrazione del gas disciolto nel liquido
- $P$ è la pressione parziale del gas sopra il liquido
- $k_H$ è la **costante di Henry**, che dipende dalla natura del gas e dal solvente.
Questa legge stabilisce che la quantità di gas disciolto in un liquido è **direttamente proporzionale** alla pressione esercitata dal gas sulla superficie del liquido.
Esempio: **Ossigeno disciolto in acqua**  
Se la pressione dell’ossigeno sopra l’acqua aumenta, la quantità di ossigeno disciolto aumenta proporzionalmente.
#### Costante di Henry e influenza di temperatura e pressione sulla solubilità dei gas
La **costante di Henry** $K_H$ è un parametro fondamentale che descrive la solubilità di un gas in un liquido in funzione della pressione parziale del gas sulla fase liquida. In altre parole, stabilisce **quanto gas può essere disciolto nel liquido in condizioni di equilibrio**.
##### Variazione della costante di Henry con temperatura e pressione

- **Effetto della Temperatura**  
    Aumentando la temperatura, la solubilità di un gas in un liquido **diminuisce**, il che significa che la costante di Henry **aumenta**. Questo accade perché le molecole di gas acquisiscono maggiore energia cinetica, riducendo la loro tendenza a rimanere disciolte.
- **Effetto della Pressione**  
    La costante di Henry dipende principalmente dalla **temperatura** e non è influenzata dalla pressione. Tuttavia, aumentando la pressione totale del sistema, si aumenta la **pressione parziale del gas**, favorendone la dissoluzione nel liquido secondo la legge di Henry: $$C = K_H \cdot P$$Dove:
    - $C$ è la **concentrazione** del gas disciolto nel liquido (molarità)
    - $P$ è la **pressione parziale** del gas sopra il liquido
    - $K_H$ è la **costante di Henry**, che varia con la temperatura.
    **In sintesi:**
    - **Se la temperatura aumenta**, la solubilità diminuisce → $K_H$​ aumenta.
    - **Se la pressione aumenta**, la solubilità aumenta → $K_H$​ rimane costante, ma il gas disciolto cresce proporzionalmente alla pressione.
#### Dimensioni della costante di Henry e differenti formulazioni
La costante di Henry può essere espressa in modi diversi a seconda del tipo di relazione utilizzata:
1. **Concentrazione in funzione della pressione:** $$K_H = \frac C P$$
   - **Unità di misura**: $\text {mol} \cdot \text L ^{-1} \cdot \text {atm}^{-1}$
   - Mostra quanto gas si scioglie in un liquido per unità di pressione.
2. **Pressione in funzione della concentrazione:** $$H = \frac P C$$
   - **Unità di misura**: $\text {mol} \cdot \text L ^{-1} \cdot \text {atm}^{-1}$
   - Indica la pressione necessaria per mantenere una certa concentrazione di gas nel liquido.
**Attenzione:** Quando si leggono le tabelle, è fondamentale verificare **quale forma della legge di Henry viene utilizzata**, poiché le unità di misura e l’interpretazione possono cambiare.
#### Solubilità dei solidi nei liquidi e influenza della temperatura

La solubilità di un **solido in un liquido** dipende fortemente dalla **temperatura** e dal **tipo di interazione tra le molecole**.
- **Processi endotermici** ($\Delta H > 0$)
	- L’aumento della temperatura **favorisce la dissoluzione** del solido.
	- Esempio: **zucchero in acqua** → Maggiore temperatura = Maggiore solubilità.
- **Processi esotermici** ($\Delta H < 0$)
	- L’aumento della temperatura **sfavorisce la dissoluzione**, poiché il sistema tende a compensare l’aumento di calore riducendo la dissoluzione.
    - Esempio: **solfati di alcuni metalli in acqua**.
In generale, **la solubilità di un solido dipende non solo dalla temperatura, ma anche dalla sua natura chimica**:
- **I composti polari** si dissolvono bene nei **solventi polari** (es. sale in acqua).
- **I composti apolari** si dissolvono meglio nei **solventi apolari** (es. oli in benzene).
### Solubilità dei gas nei liquidi e implicazioni biologiche
La solubilità di un gas in un liquido dipende dalla **natura del gas**, dalla **temperatura** e dalla **pressione**. Ad esempio, l’**azoto (N₂)** è un gas **apolare** e si dissolve solo in piccole quantità nei liquidi come il sangue. Tuttavia, la sua solubilità aumenta con l’aumento della **pressione**.
Un fenomeno noto è quello che si verifica nelle immersioni subacquee:
- Quando un subacqueo si trova ad **alte pressioni** (profondità elevate), la quantità di azoto disciolta nel sangue aumenta.
- Se risale troppo velocemente, la **pressione diminuisce rapidamente**, ma l’azoto disciolto non ha il tempo necessario per essere eliminato attraverso il respiro.
- Questo porta alla **formazione di bolle di gas nel sangue**, che possono causare la pericolosa **malattia da decompressione**.
#### Diossido di carbonio (CO$_2$) e il suo ruolo nei sistemi biologici
A differenza dell’azoto, il **biossido di carbonio (CO₂)** è un gas **polare** e si scioglie molto più facilmente nei liquidi. Quando la CO₂ si dissolve nell’acqua o nel sangue, essa reagisce formando:
1. **Acido carbonico (H₂CO₃)**
2. **Bicarbonato (HCO₃⁻)**
3. **Carbonato (CO₃²⁻)**
Queste tre forme coesistono in **equilibrio dinamico**, determinando il comportamento della CO₂ nei sistemi biologici.
La dissoluzione della CO₂ ha un impatto significativo sul **pH del sangue**, poiché porta alla formazione di **ioni idrogeno (H⁺)**. Un aumento della CO₂ nel sangue porta a una diminuzione del pH (**acidosi**), mentre una diminuzione della CO₂ porta a un aumento del pH (**alcalosi**).
Questa relazione è alla base della regolazione del pH nei sistemi biologici e spiega l’importanza dell’eliminazione della CO₂ attraverso la respirazione.
#### Influenza della presenza di altri ioni sugli equilibri chimici
Gli equilibri di dissoluzione sono spesso influenzati dalla **presenza di altri ioni** nel liquido. Questo effetto è noto come **effetto dello ione comune**, e può alterare la solubilità di una sostanza in soluzione.
Esempi pratici:
- Nelle **soluzioni fisiologiche** utilizzate in medicina, la composizione ionica viene regolata per garantire una corretta solubilità e stabilità dei farmaci.
- Nei sistemi biologici, la presenza di elettroliti nel sangue influenza la dissoluzione di gas come O₂ e CO₂.
#### Importanza della solubilità e della temperatura nelle soluzioni biologiche
Quando si analizza la solubilità di gas o solidi in un liquido, è fondamentale considerare **fattori come la temperatura e la densità della soluzione**.
- **Temperatura** → L’aumento della temperatura generalmente **diminuisce la solubilità dei gas**, mentre può **aumentare o diminuire la solubilità dei solidi**, a seconda della loro natura.
- **Densità della soluzione** → Una maggiore concentrazione di ioni o soluti può **influenzare la solubilità** di altre sostanze disciolte, modificando le proprietà chimico-fisiche della soluzione.


