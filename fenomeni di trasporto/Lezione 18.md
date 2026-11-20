# Fluidodinamica del sangue
## Modello reologico del sangue
Abbiamo introdotto il concetto di **viscosità apparente**, osservando come il sangue si comporti in maniera non lineare in risposta allo sforzo di taglio. Questo ci ha permesso di avvicinarci alla **reologia del sangue**, ovvero lo studio della relazione tra sforzo di taglio e deformazione.
In particolare, abbiamo discusso come questa relazione sia fondamentale per descrivere il comportamento del sangue come fluido.
## Differenza tra solidi e fluidi
All’inizio del corso abbiamo distinto il comportamento meccanico di un **solido** rispetto a un **fluido**. Nei solidi, lo sforzo applicato è **proporzionale alla deformazione**: $$\tau \propto \epsilon$$Nei fluidi, invece, lo sforzo è **proporzionale alla velocità di deformazione**, che corrisponde a un **gradiente di velocità**: $$\tau \propto \dot{\gamma}$$Dove $\dot{\gamma}$ indica la derivata della velocità rispetto alla coordinata spaziale, ovvero: $$\dot{\gamma} = \frac{du}{dy}$$È importante sottolineare che il simbolo con il punto, come in $\dot{x}$, che a scuola indicava la derivata rispetto al **tempo**, qui si riferisce a una derivata rispetto allo **spazio**.
## Interpretazione del gradiente di velocità
Durante la lezione, abbiamo ricordato come nel contesto della **cinetica** (o meglio, **cinematica**) scolastica, il simbolo $\dot{x}$ rappresentasse la **velocità**: $$\dot{x} = \frac{dx}{dt}$$Nel nostro contesto invece, parliamo di **gradiente di velocità**, quindi la derivata della velocità rispetto allo **spazio**, non al tempo. $$\frac{du}{dy}$$Questo concetto è essenziale per comprendere il comportamento dei fluidi e per sviluppare i modelli reologici, come quello applicabile al sangue.
### Relazione tra sforzo e gradiente nei fluidi
La relazione tra **sforzo** e **gradiente di velocità** varia a seconda del tipo di fluido:
- Per un **fluido newtoniano**, la relazione è **lineare** e passa per l’origine: $$\tau = \mu \dot{\gamma}$$
Dove $\mu$ è la **viscosità dinamica**, costante. 
- Per un **fluido di Bingham**, la relazione è ancora lineare, ma **non passa per l'origine**. Esiste uno **sforzo di soglia** (yield stress) che deve essere superato affinché il fluido inizi a fluire: $$\tau = \tau_{0} + \mu \dot{\gamma} \quad \text{per } \tau > \tau_{0}$$
Dove $\tau_{0}$ è lo **sforzo di soglia**.
### Sistema di riferimento per il moto del fluido
Per analizzare il moto del fluido, supponiamo che esso scorra all'interno di un **tubo cilindrico**. È quindi utile fissare un sistema di riferimento cartesiano, in cui:
- L’**asse x** è orientato lungo la direzione del flusso;
- L’**asse y** è orientato perpendicolarmente alla direzione del flusso (ad esempio, in direzione radiale se siamo in un tubo).
Il profilo di velocità che si ottiene in questo tipo di flusso varia con la posizione lungo l’asse y, ed è proprio tale variazione che dà origine al gradiente di velocità $\frac{du}{dy}$
#### Importanza della pendenza nella curva reologica
Nel diagramma che mette in relazione lo sforzo e il gradiente di velocità, la **pendenza della retta** rappresenta la **viscosità** del fluido. In un fluido newtoniano, tale pendenza è costante, mentre in un fluido non newtoniano, può variare in funzione del gradiente stesso.
### Caratterizzazione dei fluidi: newtoniani, di Bingham e non newtoniani complessi
Quando un fluido presenta un comportamento di tipo **Bingham**, la relazione tra **sforzo di taglio** ($\tau$) e **gradiente di velocità** ($\dot{\gamma}$) è **lineare**, ma **non passa per l'origine**. Questo accade perché è presente un valore soglia, noto come **sforzo di resa** ($\tau_{0}$), al di sotto del quale il fluido non scorre. $$\tau = \tau_{0} + \mu \dot{\gamma}$$Dove:
- $\tau_{0}$ è lo sforzo di resa
- $\mu$ è la viscosità plastica del fluido
Nel caso dei fluidi **non Newtoniani**, invece, la relazione tra $\tau$ e $\dot{\gamma}$ **può non essere lineare**. Uno dei modelli più semplici per descrivere questa dipendenza è quello della **legge di potenza**, che si esprime come: $$\tau = K \dot{\gamma}^n$$Dove:
- $K$ è il coefficiente di consistenza
- $n$ è l'indice di flusso
Questa equazione descrive una famiglia di fluidi il cui comportamento cambia a seconda del valore di $n$: 
- Se $n = 1$, il fluido è Newtoniano
- Se $n < 1$, si ha un fluido **pseudoplastico** (viscosità decrescente con la velocità di deformazione)
- Se $n > 1$, si ha un fluido **dilatante** (viscosità crescente con la velocità di deformazione)
#### Viscosità apparente nei fluidi non newtoniani
Per i fluidi non Newtoniani descritti da una legge di potenza, si può definire una **viscosità apparente** come: $$\mu_{\text{app}} = \frac{\tau}{\dot{\gamma}} = K \dot{\gamma}^{n - 1}$$Questa viscosità non è costante, ma **dipende dalla velocità di deformazione**. È quindi una funzione variabile, che rende complessa la descrizione dei fenomeni di trasporto in questi fluidi.
## Comportamento del sangue: introduzione e curva sperimentale
Un esempio tipico di fluido con comportamento non Newtoniano è il **sangue**. Sperimentando la relazione tra sforzo e gradiente, si osserva una **curva che non parte dall’origine**, segnalando la presenza di uno **sforzo di resa**.
Lo **sforzo di resa** è la soglia minima di sforzo necessaria affinché il sangue inizi a fluire. Se non si supera questo valore, il fluido **resta fermo**.
Inoltre, l’andamento della curva è **non lineare**, quindi il sangue:
- **Non è un fluido newtoniano**, poiché non esiste una proporzionalità costante.
- **Non è neppure un fluido di Bingham**, poiché anche **oltre lo sforzo di resa**, la curva **non è lineare**.
### Comportamento di shear-thinning e comportamento newtoniano a soglia
Osservando la curva sperimentale, si nota un comportamento **curvilineo** fino a un certo valore del gradiente di velocità. Tuttavia, quando il **gradiente di velocità supera i 100–200 s**$^{-1}$, la curva tende a diventare **lineare**.
Questo significa che **oltre una certa soglia**, il sangue si comporta come un **fluido Newtoniano**: $$\tau = \mu \dot{\gamma}$$In questo regime, la viscosità è **costante** e lo sforzo è proporzionale al gradiente di velocità.
### Origine strutturale del comportamento reologico del sangue
Il comportamento del sangue è legato alla sua **struttura microscopica**. Il fluido presenta uno sforzo di resa a causa dell’**interazione tra i globuli rossi**, che possono **aderire tra loro** grazie alla presenza di **fibrinogeno**, una proteina plasmatica.
Questa aggregazione:
- Rende il sangue più viscoso a basse velocità di deformazione
- Impedisce il flusso finché non si raggiunge una forza sufficiente a rompere queste interazioni
Questa caratteristica spiega l’origine del **comportamento non lineare** e della **transizione da pseudoplastico a newtoniano** osservata nei fenomeni di trasporto del sangue.
#### Formazione del Rouleaux e comportamento del sangue a riposo
I **fibrinogeni**, proteine plasmatiche, giocano un ruolo chiave nell’aggregazione dei **globuli rossi**, che sono cellule discoidali. In presenza di fibrinogeno, i globuli rossi tendono ad aderire l’uno all’altro nel punto di contatto lungo la loro circonferenza. Questa adesione dà origine a **strutture dette rouleaux**, che possono aggregarsi ulteriormente formando **super-strutture** più complesse.
Quando il fluido (cioè il sangue) è in uno stato **stagnante**, e sono presenti fibrinogeni, i globuli rossi formano rouleaux che limitano il movimento reciproco tra le cellule. Di conseguenza, il fluido **non riesce a fluire**, a meno che non venga applicato uno **sforzo di taglio** sufficientemente elevato da rompere queste strutture.
#### Effetto dello sforzo di taglio sull'organizzazione cellulare
All’aumentare dello sforzo di taglio, i rouleaux iniziano a **disgregarsi**: le cellule cominciano ad **orientarsi nella direzione del flusso** e progressivamente **scivolano le une sulle altre**, riducendo la resistenza al moto. Questo fenomeno permette al fluido di **iniziare a scorrere**, evidenziando la **diminuzione della viscosità apparente**.
#### Curva della viscosità apparente
Se rappresentassimo graficamente la **viscosità apparente** del sangue in funzione della **velocità di deformazione**, noteremmo una curva decrescente. La viscosità apparente diminuisce con l’aumento del gradiente di velocità fino a raggiungere un **valore minimo e asintotico**, costante per alte velocità. $$\mu_{\text{app}} = \frac{\tau}{\dot{\gamma}}$$Questo comportamento è spiegabile tenendo conto della **struttura e composizione del sangue**, in particolare della presenza di **cellule** e **proteine plasmatiche**.
#### Comportamento del plasma
Per isolare il contributo delle sole **proteine**, è utile studiare il comportamento reologico del **plasma**, ovvero la componente liquida del sangue **priva di cellule**. Studi sperimentali mostrano che il plasma ha un comportamento **newtoniano**, caratterizzato da una viscosità costante: $$\mu_{\text{plasma}} \approx 1.5 \text{ cP}$$A differenza del sangue intero, quindi, il plasma mantiene una viscosità indipendente dal gradiente di velocità.
##### Concetto di viscosità relativa
Per confrontare le proprietà viscosimetriche del sangue rispetto ad altri fluidi, si introduce la **viscosità relativa**, definita come: $$\mu_{\text{rel}} = \frac{\mu_{\text{fluido}}}{\mu_{\text{riferimento}}}$$In genere, il valore di riferimento è la viscosità dell’acqua. Quando parliamo della viscosità apparente del sangue rispetto all’acqua, il valore può essere significativamente maggiore e **dipende dall’ematocrito**, cioè dalla **percentuale volumica di globuli rossi nel sangue**.
#### Comportamento asintotico del sangue
Per ottenere il valore della viscosità apparente del sangue a **velocità di deformazione infinita**, servirebbero idealmente prove a tali condizioni. Tuttavia, si può descrivere questo comportamento con una relazione empirica, in cui la viscosità asintotica è proporzionale alla viscosità del plasma e a un termine legato alla **concentrazione cellulare**: $$\mu_{\infty} = \mu_{\text{plasma}} \cdot f(\phi)$$Dove $\phi$ rappresenta la **frazione volumica di globuli rossi** (ematocrito). Questa relazione permette di distinguere i **due contributi principali** alla reologia del sangue:
1. **La viscosità del plasma**, che dipende dalla **concentrazione e dal tipo di proteine**;
2. **L’ematocrito**, che rappresenta la **quantità di cellule**.
#### Interazione tra proteine e cellule
Sebbene si possa formalmente scorporare l’effetto delle proteine da quello delle cellule, in realtà **questi due contributi sono interconnessi**. Alcune proteine (come il fibrinogeno) **favoriscono la formazione dei rouleaux**, mentre altre possono **inibirla**. Questo legame rende complessa la modellazione del comportamento reologico del sangue e giustifica l'uso di relazioni empiriche con margine di approssimazione.
### Legge costitutiva del sangue: modello di Casson
Una delle equazioni costitutive più utilizzate nei corsi di bioingegneria per descrivere la reologia del sangue è la **legge di Casson**. Questa legge rappresenta il modo in cui il sangue reagisce a una **sollecitazione meccanica** mediante uno **sforzo di taglio**, includendo due contributi principali. L'equazione è espressa come: $$\sqrt{ \tau } = \sqrt{ \tau_{0} } + \sqrt{ \mu_{\infty} \dot{\gamma}}$$Dove:
- $\tau$ è lo **sforzo di taglio**
- $\tau_{0}$ è lo **sforzo di resa**
- $\tau_{\infty}$ è la **viscosità apparente nel sangue** a velocità di deformazione teoricamente infinita
- $\dot{\gamma}$ è il **gradiente di velocità** (velocità di deformazione)
Questa equazione descrive un comportamento **non lineare**, utile per modellare fluidi complessi come il sangue. Tuttavia, non rappresenta una relazione meccanistica diretta con la microstruttura del fluido, ma piuttosto un **modello fenomenologico**.
#### Valori tipici dei parametri nella legge di Casson
I valori medi sperimentali per i parametri principali della legge di Casson sono:
- **Viscosità a sforzo elevato**: $\mu_{\infty} \approx 3 - 3.5$ cP
- **Sforzo di resa**: $\tau_{0} \approx 0.03 - 0.04$ dyn/cm$^2$
Entrambi questi parametri dipendono fortemente da due fattori principali:
1. La **concentrazione proteica**, in particolare del fibrinogeno;
2. L’**ematocrito**, cioè la percentuale di globuli rossi nel sangue.
#### Relazione tra sforzo di resa, ematocrito e fibrinogeno
Lo **sforzo di resa** esiste perché i globuli rossi tendono ad **aggregarsi** in strutture chiamate **rouleaux**, e questa aggregazione è **mediata dal fibrinogeno**. Pertanto, una correlazione tra lo sforzo di resa e la concentrazione di globuli rossi e fibrinogeno è fisiologicamente giustificata. Tuttavia, questa relazione è **valida solo entro un certo intervallo** di concentrazioni, ed è quindi da considerarsi approssimativa.
#### Contributo delle proteine alla viscosità del sangue
L’indagine sperimentale ha cercato di determinare **quali proteine** abbiano il maggior impatto sulla **viscosità totale** del sangue. Sebbene tutte le proteine contribuiscano, i risultati evidenziano differenze significative:
- **Globuline**: sono le proteine che più influenzano la viscosità, contribuendo in modo determinante.
- **Fibrinogeno**: contribuisce indirettamente, **favorendo la formazione dei rouleaux**, pur essendo presente in quantità minore (circa 1/10 rispetto alle globuline). Tuttavia, il suo impatto può arrivare a un **terzo di quello delle globuline**.
- **Albumine**: pur essendo le proteine **più abbondanti**, il loro contributo alla viscosità è **relativamente basso**. Si osserva addirittura un effetto diluente: un aumento della concentrazione di albumine può ridurre la viscosità, specialmente se accompagna una diminuzione delle globuline.
##### Interazione tra proteine e superficie cellulare
Il motivo per cui le **albumine contribuiscono meno** non è legato solo alla quantità, ma alla loro **capacità di interagire con la superficie cellulare**. Questo dipende dalla **struttura tridimensionale** delle proteine, che è determinata dai **domini strutturali** esposti sulla loro superficie.
###### Fattori strutturali rilevanti
- **Conformazione primaria, secondaria e terziaria** della proteina;
- **Domini esposti** in soluzione, che variano in base all’ambiente (acqua, olio, interfacce).
Quando una proteina viene disciolta in acqua, tende ad **esporre i domini idrofili** all’esterno, mentre in ambienti non polari (come olio o aria) tende ad esporre i **domini idrofobici**. Questo influenza profondamente la **capacità di interazione con i globuli rossi**.
#### Fattori che influenzano la struttura delle proteine
Oltre alla concentrazione e al tipo di proteina, esistono **altri due fattori fondamentali** che influenzano la struttura proteica e quindi il comportamento reologico del sangue
1. **Temperatura**: variazioni anche modeste possono modificare la conformazione delle proteine e la loro interazione con altre molecole.
2. **Microambiente chimico**, in particolare:
    - **pH**
    - **Ionicità**
    - **Presenza di legami deboli**
I **legami** che determinano la struttura terziaria delle proteine non sono forti, ma **interazioni deboli** come:
- **Legami idrogeno**
- **Interazioni elettrostatiche (ioni)**
- **Forze di Van der Waals**
- **Interazioni idrofobiche**
Queste forze, pur essendo deboli singolarmente, nel loro insieme conferiscono **stabilità tridimensionale** alla proteina. Alterare l’ambiente circostante significa quindi **modificare la struttura**, e, di conseguenza, il comportamento della proteina stessa nel sangue.
#### Legami e stabilità delle proteine
I legami che mantengono stabile la struttura tridimensionale di una proteina sono **interazioni deboli**, ma collettivamente determinanti. Questi legami includono:
- **Forze di Van der Waals**
- **Interazioni dipolo-dipolo**
- **Legami ionici (elettrostatici)**
- **Ponti idrogeno**
- **Interazioni idrofobiche**
Alterare questi legami può modificare significativamente la conformazione della proteina.
##### Punto isoelettrico e separazione proteica
Un parametro chiave per caratterizzare una proteina è il **punto isoelettrico (pI)**, ovvero il valore di pH al quale la proteina ha carica elettrica netta nulla. Il punto isoelettrico dipende dalla **distribuzione delle cariche elettriche** sulla superficie della proteina, la quale a sua volta è influenzata da:
- Il **pH del mezzo**
- La **forza ionica**
- La **composizione della soluzione**
Durante i processi di separazione proteica (come la cromatografia), una tecnica semplice per **desorbire una proteina da una superficie** consiste nell'agire su queste condizioni ambientali, ad esempio:
- Aumentando la **forza ionica** (aggiungendo elettroliti), che **riduce l’interazione elettrostatica** tra proteina e superficie;
- Modificando il **pH**, che cambia la distribuzione delle cariche sulla proteina.
Attenzione: un’eccessiva variazione della forza ionica o del pH può causare **denaturazione**, ovvero lo **srotolamento** della struttura proteica.
##### Contesto fisiologico e vincoli biologici
Nel corpo umano, i parametri ambientali come **pH** e **forza ionica** sono mantenuti strettamente regolati:
- Il pH del sangue si aggira intorno a 7.35–7.45;
- La forza ionica è relativamente costante.
Alterazioni significative di questi parametri (anche solo ±0.2–0.3) possono portare a **condizioni patologiche** come **acidosi** o **alcalosi**. Per questo motivo, tali variabili non sono generalmente incluse nei modelli di base per la reologia del sangue, anche se hanno un impatto sulla struttura delle proteine.
##### Comportamento reologico del sangue: sintesi
Tre caratteristiche fondamentali descrivono il comportamento del sangue sotto sollecitazione:
1. **Presenza di uno sforzo di resa ($\tau_0$​)**  
    È necessario superare una soglia per iniziare il flusso, dovuta alla formazione di strutture come i rouleaux.
2. **Comportamento non-newtoniano** a basse velocità di deformazione  
    Fino a circa $\dot{\gamma} = 100 \, \text{s}^{-1}$, la relazione tra sforzo e gradiente non è lineare.
3. **Comportamento pseudo-newtoniano** ad alte velocità di deformazione  
    Sopra i $100 \, \text{s}^{-1}$, il fluido mostra una relazione quasi lineare, con viscosità apparente costante.
#### Interazione tra struttura e fluidodinamica nei biomateriali
Nel progettare **biomateriali** o **dispositivi medici** in cui il sangue scorre (es. protesi vascolari, circuiti extracorporei), è fondamentale considerare **l’interazione tra struttura del fluido e geometria del sistema**.
Un elemento cruciale da tenere in conto è l'effetto che la **dimensione del vaso** (o del condotto) ha sul **comportamento del sangue**. Questo porta al concetto di **effetto Fåhræus**.
#### Effetto Fåhræus: variazione dell'ematocrito con il diametro del vaso
Il comportamento del sangue cambia in funzione del **diametro del tubo** in cui scorre. Un esperimento chiave ha misurato l’**ematocrito** (frazione volumica di globuli rossi) all’interno di tubi di diametro variabile.
##### Fenomenologia osservata
- Per **diametri superiori a 100–200 µm**, l’ematocrito si mantiene costante.
- Quando il **diametro scende sotto i 100 µm**, l’ematocrito **inizia a diminuire drasticamente**.
    - Si passa da un valore relativo di circa 1 (cioè 100%) a meno di 0.5 (50%) attorno ai 10–15 µm.
- Al di sotto dei 10 µm, si osserva un **leggero aumento** dell’ematocrito, probabilmente dovuto all’organizzazione dei globuli rossi nel flusso.
Questa variazione dell’ematocrito in funzione del diametro prende il nome di **effetto Fåhræus**. La spiegazione del fenomeno verrà approfondita successivamente, ma già da ora è evidente che la **struttura eterogenea del sangue influenza il suo comportamento reologico**, e che tale influenza **dipende dal contesto geometrico** in cui avviene il flusso.
### Misurazione dell'ematocrito: un valore locale
Spesso si misura l’**ematocrito** (frazione volumica di globuli rossi) prelevando un campione dal **capillare**. Tuttavia, l’ematocrito misurato in questa sede **non corrisponde necessariamente** all’ematocrito globale del paziente. È un valore **locale**, influenzato dalle condizioni di flusso nel microcircolo.
#### Analogia fisica: effetto Magnus nei globuli rossi
Per comprendere il comportamento dei globuli rossi nel flusso ematico, possiamo richiamare l'**effetto Magnus**, noto in ambito sportivo (es. tennis o ping pong). Una pallina in rotazione, soggetta a un flusso, **non segue una traiettoria rettilinea**, ma si curva per effetto dello **spin**.
Nel sangue, il **globulo rosso** non è una sfera rigida ma una **cellula discoidale flessibile** con una parte centrale più sottile. Quando immerso in un flusso laminare (tipico del sangue nei vasi), il globulo rosso è soggetto a un **gradiente di velocità**. Questo induce uno **spin asimmetrico**, ma, a differenza della pallina rigida, la cellula si **deforma**, si **allunga** e si dispone **in posizione non centrale** rispetto alla sezione del tubo.
La posizione finale del globulo rosso dipende da:
- La **forma della cellula**
- La **velocità del fluido**
- La **flessibilità della membrana**
In condizioni patologiche, come l’**anemia falciforme** o patologie che rendono la membrana più rigida, questo comportamento viene alterato.
#### Distribuzione cellulare nel flusso: formazione del "cell-free layer"
Nel flusso ematico reale, i globuli rossi **non occupano uniformemente tutta la sezione** del vaso. A causa delle interazioni tra le cellule e il profilo di velocità parabolico, queste tendono a **distribuirsi attorno a un cilindro interno**, lasciando una **zona periferica priva di cellule**.
Questa zona, vicina alla parete del vaso, è detta **cell-free layer**. È fondamentale perché:
- La **viscosità apparente** in questa zona è **molto bassa**, essendo composta quasi esclusivamente da **plasma**.
- Gli **sforzi viscosi** più intensi si generano proprio in prossimità della parete, dove la velocità si annulla.
#### Implicazioni sulla misura dell'ematocrito
Quando si preleva il sangue con un ago o una cannula, il **campione è prelevato da una zona vicina alla parete**. Questa zona è caratterizzata da una **bassa densità cellulare**, il che comporta una **sottostima dell’ematocrito reale** se si normalizza rispetto al volume dell’intera sezione.
Quindi, l’ematocrito misurato **non riflette pienamente** la concentrazione cellulare globale, ma una media influenzata dalla **distribuzione cellulare disomogenea**.
#### Bilancio di massa e distribuzione della velocità
Il **principio di conservazione della massa** (equazione di continuità) ci impone che: $$\dot{m}_{\text{ingresso}} = \dot{m}_{\text{uscita}}$$Quindi, la **massa cellulare** che entra in un segmento di vaso **deve uscire**. Se una parte della sezione è **priva di cellule**, allora le **cellule presenti nella zona centrale** devono **scorrere più velocemente** per compensare il deficit volumico nella periferia.
Questo contribuisce a creare un **profilo di velocità differenziato**, con cellule che si muovono più rapidamente nella regione centrale del vaso.
#### Effetto Fåhræus
L’**effetto Fåhræus** descrive il fenomeno secondo cui l’ematocrito **diminuisce** all’interno di vasi di **diametro decrescente**. Sperimenti mostrano che:
- Sopra i **100–200 µm** di diametro, l’ematocrito resta costante.
- Sotto i **100 µm**, l’ematocrito **decresce significativamente**, fino a valori inferiori al 50% rispetto a quelli iniziali.
- Sotto i **10 µm**, si osserva un **lieve aumento** dell’ematocrito locale.
#### Effetto Fåhræus-Lindqvist
Un’evoluzione concettuale dell’effetto Fåhræus è l’**effetto Fåhræus–Lindqvist**, che integra una **visione meccanicistica** del fenomeno.
- La formazione del **cell-free layer** riduce la viscosità apparente vicino alle pareti.
- Questo strato consente un **flusso più efficiente**, riducendo la **resistenza idrodinamica**.
- Il **sangue "visto" dalla parete** è meno viscoso di quello nella zona centrale.
La conseguenza è che **la viscosità apparente del sangue diminuisce** con il **diametro del vaso**, fino a un valore minimo, prima di risalire nei capillari più stretti.
#### Distribuzione cellulare e viscosità apparente nei vasi
Quando osserviamo il sangue che scorre in un vaso, dobbiamo considerare che **nelle zone periferiche del lume vascolare**, in particolare nei vasi di **grande diametro**, **non sono presenti globuli rossi**. In queste regioni, il fluido è costituito quasi esclusivamente da **plasma**, e quindi la viscosità locale è la **viscosità del plasma**.
La **distribuzione spaziale delle cellule verso il centro** del vaso ha un effetto importante: **riduce la resistenza al trasporto** e quindi **diminuisce la dissipazione viscosa**. In questi casi, la **viscosità apparente** del sangue è **relativamente bassa**.
Se si riportasse graficamente la viscosità apparente in funzione del diametro del vaso, si osserverebbe che:
- Per diametri **superiori a 200 µm**, il sangue si comporta come un **fluido newtoniano**. In questa fascia, è possibile descrivere il comportamento del sangue con le **equazioni classiche della fluidodinamica**, come quella di Hagen-Poiseuille.
##### Variazione della viscosità nei vasi più piccoli
Quando il **diametro del vaso diminuisce**, si osserva una progressiva **riduzione della viscosità apparente**, fino a raggiungere un **minimo attorno agli 8 µm**, che corrisponde esattamente al **diametro medio di un globulo rosso**.
Questa coincidenza non è casuale: a diametri inferiori o confrontabili con quello della cellula, il **globulo rosso deve deformarsi** per poter attraversare il vaso. La sua **membrana flessibile** si adatta, e la cellula si appoggia direttamente alla parete vascolare, comportandosi come un piccolo **canotto che si stringe per passare**.
Questo richiede una **maggiore forza**, aumentando la **resistenza al trasporto** e la **dissipazione viscosa**.
#### Effetto Fåhræus–Lindqvist
Il comportamento appena descritto rientra nel fenomeno noto come **effetto Fåhræus–Lindqvist**. Esso spiega perché la **viscosità apparente del sangue diminuisce con il diametro del vaso fino a un minimo**, per poi **risalire quando il diametro diventa confrontabile o inferiore a quello del globulo rosso**.
In breve:
- **Diametro > 200 µm** → sangue comporta come fluido newtoniano
- **Diametro ~ 8 µm** → viscosità minima
- **Diametro < 8 µm** → viscosità cresce per effetto della deformazione cellulare e maggiore dissipazione
##### Conseguenze sulle perdite di carico
Quando si scende ai diametri **capillari**, le **perdite di carico** (cioè l’energia dissipata per viscosità durante il flusso) diventano **notevoli**. Il sangue non fluisce più come in un grande vaso (es. l’aorta), ma passa **cellula per cellula**, lentamente, con elevate **resistenze viscose**.
L’**aumento delle perdite di carico** in capillari molto stretti è visibile anche nelle immagini sperimentali: i globuli rossi si **deformano**, si **allungano nella direzione del flusso** e si muovono **uno alla volta**, seguendo il profilo del vaso.
##### Bilancio di massa e flusso capillare
Nonostante l’aumento della resistenza, la **portata massica** (cioè la quantità di massa che attraversa una sezione per unità di tempo) **deve restare costante**, secondo l’equazione di continuità: $$\dot{m}_{in} = \dot{m}_{out}$$Per compensare l’elevata resistenza nei capillari, la **velocità del flusso locale** deve **aumentare**, almeno nelle porzioni centrali del lume, dove si concentrano i globuli rossi.
## Comportamento reologico del sangue e diametro vascolare
Abbiamo osservato come il **comportamento reologico del sangue** vari significativamente in funzione del **diametro dei vasi**. A seconda della scala dimensionale del vaso, cambiano le condizioni di flusso, i gradienti di velocità e, di conseguenza, anche la **viscosità apparente** del sangue.
Nei **vasi di grande diametro**, come l’aorta o le arterie principali, possiamo **approssimare il sangue come un fluido newtoniano**. In queste condizioni, la **viscosità** è paragonabile a quella del **plasma**, poiché il comportamento aggregativo dei globuli rossi è ridotto e la distribuzione cellulare è abbastanza omogenea.
### Comportamento newtoniano nei grandi vasi
I dati sperimentali mostrano che nei vasi di diametro maggiore, quando la **velocità di deformazione** ($\dot{\gamma}$) supera i **100-200**s$^{-1}$, la relazione tra sforzo e velocità diventa **lineare**. 
Questo conferma che il sangue si comporta in modo **newtoniano**.
In particolare, la **viscosità apparente** tende a un valore limite: $$\mu_{\infty} \approx 3-3.5 \mathrm{ cP}$$Questa condizione si verifica tipicamente nei vasi con **diametri sufficientemente grandi**, nei quali la **velocità media di deformazione** è elevata, come mostrato nelle tabelle sperimentali. In questo contesto, è giustificato utilizzare modelli semplificati, come l’equazione di Hagen–Poiseuille, per il calcolo delle **perdite di carico**.
#### Variazioni nei piccoli vasi: effetto Fåhræus–Lindqvist
Nei **vasi più piccoli**, la situazione cambia radicalmente. Quando il **diametro del vaso diventa confrontabile con quello del globulo rosso** (~8 µm), si osservano variazioni significative nella **viscosità apparente**.
Questa, inizialmente, **diminuisce** all'avvicinarsi di tale diametro, ma poi **aumenta rapidamente** man mano che il diametro continua a ridursi. Questo fenomeno è noto come **effetto Fåhræus–Lindqvist**.
#### Distribuzione cellulare e dissipazione viscosa
Quando il sangue scorre in un vaso di piccolo calibro:
- I **globuli rossi si concentrano nella zona centrale** del tubo;
- Si forma uno **strato periferico privo di cellule**;
- La **dissipazione viscosa** avviene principalmente **vicino alla parete**, dove si genera il gradiente di velocità più elevato.
L'energia necessaria a vincere questa resistenza si traduce in **differenza di pressione**, che deve essere **maggiore** nei vasi di piccolo diametro.
#### Applicabilità dell'equazione di Hagen-Poiseuille
In questo scenario, possiamo chiederci: **è ancora valida l’equazione di Hagen–Poiseuille?**  
In parte sì, ma solo se facciamo una distinzione tra le zone del flusso:
- **Zona centrale**: il sangue si comporta come un "pistone" omogeneo, scorrendo a **velocità quasi uniforme**;
- **Zona periferica**: il gradiente di velocità è marcato e la **viscosità locale** è ridotta, essendo costituita quasi esclusivamente da **plasma**.
Questa distinzione giustifica l’uso dell’equazione di Hagen–Poiseuille **localmente**, con le dovute **correzioni** per la **viscosità apparente**.
#### Bilancio di forze nel flusso vascolare
Per comprendere il profilo di velocità nel tubo, abbiamo applicato il **bilancio di forze**, da cui emerge che: $$\tau(r) = \frac{dp}{dz} \cdot \frac{r}{2}$$Dove:
- $\tau(r)$ è lo **sforzo di taglio** a distanza $r$ dal centro
- $\frac{dp}{dz}$ è **il gradiente di pressione** lungo il tubo
Nei fluidi in generale, questo sforzo è:
- **Massimo alla parete** ($r = R$)
- **Nullo al centro** ($r = 0$)
Questo vale **per qualunque fluido**, indipendentemente dalla sua natura reologica.
### Modello di Casson per il sangue
Il comportamento del sangue, come visto in precedenza, può essere descritto efficacemente dalla **legge di Casson**, che tiene conto dello **sforzo di resa** e della **viscosità limite**: $$\sqrt{ \tau } = \sqrt{ \tau_{0} } + \sqrt{ \mu_{\infty} \dot{\gamma}}$$Questa equazione:
- Descrive il **comportamento non-newtoniano** del sangue a **bassi gradienti** di velocità;
- Si **linearizza** a **valori elevati di** $\dot{\gamma}$, tornando a un comportamento quasi newtoniano.
L’**equazione di Casson** rappresenta quindi un modello costitutivo per il sangue e include due componenti fondamentali:
1. Un termine che dipende dalla **velocità di deformazione**;
2. Un termine legato allo **sforzo di resa** $\tau_{0}$, necessario per avviare il flusso.
Dove:
- $\tau$: sforzo di taglio
- $\tau_{0}$: sforzo di resa
- $\mu_{\infty}$: viscosità apparente a velocità di deformazione molto elevata
- $\dot{\gamma}$: gradiente di velocità ($\frac{dv_{z}}{dr}$)
##### Distribuzione dello sforzo di taglio nel tubo
In un tubo, lo sforzo di taglio $\tau$ **varia linearmente** lungo il **raggio**: 
- E' **massimo alla parete** ($r = R$)
- E' **nullo al centro** (r = 0)
Questo andamento è sempre valido, a prescindere dalla natura del fluido, perché deriva da un **bilancio di forze** radiale.
#### Comportamento del sangue nel modello di Casson
Nel sangue, che si comporta come un **fluido di Casson**, succede quanto segue:
- Alla **parete**, dove $\tau > \tau_{0}$, il sangue **fluisce normalmente**
- Spostandosi **verso il centro**, $\tau$ diminuisce fino a diventare **inferiore** a $\tau_{0}$
- In quella zona **non c'è più gradiente di velocità**: il fluido si muove a **pistone**, cioè come un corpo rigido traslato dal movimento periferico
Questa zona centrale può essere descritta come **una regione solida** in cui la velocità è **uniforme**.
#### Identificazione del raggio critico
Possiamo individuare un **raggio critico** $r_{c}$ , definito come la distanza dal centro in cui lo **sforzo di taglio è esattamente uguale** allo **sforzo di resa**: $$\tau(r_{c}) = \tau_{0}$$
- Per $r > r_{c}$ il fluido **scorre** secondo la legge di Casson
- Per $r < r_{c}$, il fluido si **muove a pistone**.
Questa distinzione consente di dividere la sezione del flusso in **due regioni**:
1. **Zona centrale** (pistone);
2. **Zona periferica** (gradiente di velocità secondo Casson).
##### Derivazione del profilo di velocità nel fluido di Casson
Per determinare il profilo di velocità, seguiamo la stessa procedura già vista per un fluido newtoniano:
1. **Bilancio di forze** radiale: $$\frac{d\tau}{dr} = \frac{dp}{dz}$$
2. **Relazione costitutiva**: nel caso newtoniano è: $$\tau = \mu \frac{dv_{z}}{dr}$$Invece, nel caso **di Casson**: $$\sqrt{ \tau } = \sqrt{ \tau_{0} } + \sqrt{ \mu_{\infty} \cdot \frac{dv_{z}}{dr} }$$
3. **Espressione esplicita del gradiente**: $$\frac{dv_{z}}{dr} = (\sqrt{ \tau } -\sqrt{ \tau_{0} })^2 \cdot \frac{1}{\mu_{\infty}}$$
4. **Sostituzione nel bilancio** e integrazione, come già fatto per il fluido newtoniano, consente di ottenere il **profilo completo** della velocità $v_{z}(r)$
##### Vantaggio del modello di Casson
Il modello di Casson, sebbene più complesso, consente:
- Una **descrizione accurata** del comportamento del sangue;
- La **distinzione naturale** tra zona centrale e zona periferica del flusso;
- La possibilità di **stimare con precisione** la portata e le perdite di carico, anche in presenza di comportamenti non newtoniani.
##### Integrazione dell'equazione di Casson: derivazione del profilo di velocità
Per ottenere il **profilo di velocità** del sangue in un tubo, si parte dall’equazione di Casson: $$\sqrt{ \tau } = \sqrt{ \tau_{0} } + \sqrt{ \mu_{\infty} \cdot \frac{dv_{z}}{dr} }$$Questa relazione può essere riscritta per isolare il **gradiente di velocità**: $$\frac{dv_{z}}{dr} = (\sqrt{ \tau } -\sqrt{ \tau_{0} })^2 \cdot \frac{1}{\mu_{\infty}}$$Per ottenere il profilo $v_{z}(r)$, si **integra entrambi i membri dell'equazione**, considerando che tutti i termini (tranne $r$) sono costanti nell'intervallo di integrazione. 
Tuttavia,a  differenza del fluido newtoniano, **l'integrazione non avviene su tutto il raggio**, ma solo **tra il raggio critico $r_{c}$ e il raggio del tubo $R$**, ovvero nella zona **in cui il fluido fluisce**.
###### Zona centrale: moto a pistone
Nel tratto compreso tra il centro del tubo e il raggio critico $r_{c}$, lo **sforzo di taglio è inferiore allo sforzo di resa $\tau_{0}$**. In questa regione: 
- Il fluido **non scorre con gradiente di velocità**;
- Si **muove come un pistone**, con **velocità uniforme**, trascinato dal flusso periferico.
Questo è coerente con l’osservazione sperimentale: i **globuli rossi si concentrano nella zona centrale**, mentre il plasma e le porzioni cellulari marginali scorrono con maggiore deformazione.
#### Determinazione della portata e della perdita di carico
Una volta ottenuto il **profilo di velocità**, si può **integrare su tutta la sezione** del tubo per determinare la **portata volumica** $Q$: $$Q = \int_{0}^R v_{z}(r) \cdot 2\pi r \, dr$$Tuttavia, bisogna distinguere due zone:
- **Zona centrale**: velocità costante;
- **Zona periferica**: profilo determinato dall’integrazione della legge di Casson.
La relazione che si ottiene tra **portata** $Q$ e **perdita di carico** $\Delta P$ è quindi **più complessa** rispetto al caso newtoniano. Inoltre, è una **relazione implicita**, poiché la velocità (e quindi $Q$) **dipende essa stessa da $\Delta P$** attraverso i termini radicati.
##### Metodo di calcolo: approccio iterativo. 
A causa della struttura implicita della relazione tra $Q$ e $\Delta P$, **non è possibile esplicitare facilmente $\Delta P$**. Esistono due strategie operative: 
- Fissare $\Delta P$, calcolare $Q$ e costruire una curva portata-pressione
- Usare un **metodo iterativo** per determinare $\Delta P$ corrispondente a una portata assegnata
#### Conseguenze fisiologiche del flusso ematico
I principi della fluidodinamica applicati ai fluidi newtoniani **valgono ancora**, ma nel caso del sangue occorre considerare:
- **La presenza delle cellule**;
- **Lo sforzo di taglio** applicato alle pareti e alle cellule stesse.
Un eccesso di sforzo può causare:
- **Rottura dei globuli rossi**, con rilascio di **emoglobina libera**, che è **nefrotossica**;
- **Rottura delle piastrine**, che attivano la cascata della **coagulazione**, con possibili effetti trombotici.
#### Rischi in zone di ristagno
Nel sangue, a differenza di un fluido newtoniano:
- In una **zona di ristagno** si ha **sedimentazione cellulare**, perché le cellule hanno **densità maggiore del plasma**;
- Le cellule che si depositano **interagiscono con le superfici**, soprattutto se **artificiali**, attivando:
    - **Processi coagulativi**;
    - **Risposte immunitarie** (umorali e cellulari).
Questi fenomeni rendono il **trasporto del sangue molto più complesso**, in particolare nei dispositivi medicali (es. pompe extracorporee, stent, protesi vascolari).
#### Osservazione sperimentale: importanza dei flussi locali
Esperimenti e filmati dimostrano chiaramente che:
- Il **comportamento delle cellule** cambia nei tratti con geometria irregolare (es. biforcazioni, curve);
- Le **deformazioni cellulari** e i profili di velocità sono **fondamentali** per comprendere le perdite di carico, i rischi trombotici e la distribuzione di sostanze nel sangue.
## Comportamento dei fluidi biologici
Un cenno è stato fatto ai **fluidi biologici diversi dal sangue**, per sottolineare che **la maggior parte di essi non sono newtoniani**. Questo è dovuto alla presenza di **colloidi** che:
- Costituiscono **strutture sospese**;
- Sono in grado di **formare legami** (anche covalenti) tra le molecole;
- Possono essere stabilizzati ad esempio usando agenti come la **glutaraldeide**, che crea **reticolazioni** tra le molecole, bloccando la dissoluzione di matrici come la gelatina.
Questi sistemi possono transire da una **fase colloidale fluida**, a uno **stato solido**, passando per comportamenti intermedi.
# Trasporto di materia
Lo **studio del trasporto di quantità di moto** non è fine a sé stesso, ma è **propedeutico** alla comprensione di **come la materia (es. soluti, farmaci)** venga trasportata all’interno dell’organismo.
## Interconnessione tra trasporto di quantità di moto e materia
I concetti appresi nel contesto del trasporto di quantità di moto saranno **ancora utilizzati** nello studio del trasporto di materia, poiché:
- I **profili di velocità** del fluido influiscono direttamente sulla modalità con cui le sostanze si distribuiscono nel mezzo.
- Ad esempio, un fluido che scorre più rapidamente vicino a una superficie **trascina più efficacemente** anche le molecole disciolte, influenzando il **flusso di materia**.
## Applicazioni in farmacocinetica e farmacodinamica
Lo studio del **trasporto di materia** è alla base di discipline applicative come:
- **Farmacocinetica**, che studia come un farmaco viene assorbito, distribuito, metabolizzato ed eliminato;
- **Farmacodinamica**, che descrive l'effetto del farmaco sull'organismo.
In questi contesti, i concetti di **trasporto, diffusione, convezione** saranno ripresi e applicati a:
- Modelli di **scambio tra compartimenti corporei**;
- Interpretazione di dati clinici;
- Sviluppo di schemi terapeutici.
### Volumi di distribuzione: interpretazione fisiologica
Un altro obiettivo del trasporto di materia è la **stima dei volumi di distribuzione**, concetto fondamentale in farmacocinetica.
Il **volume di distribuzione ($V_d$)** rappresenta un **volume teorico**, non necessariamente coincidente con un volume anatomico reale, ma utile per:
- Descrivere **come il farmaco si distribuisce** nel corpo;
- Stimare la **risposta del paziente** a un determinato dosaggio;
- **Confrontare** la distribuzione di diversi farmaci tra loro.
Molto spesso i volumi di distribuzione risultano **superiori al volume corporeo reale**, segno che il farmaco si accumula preferenzialmente in alcuni compartimenti (es. tessuti).
### Progettazione di dispositivi medicali
Lo studio del trasporto di materia è anche **fondamentale nella progettazione di dispositivi biomedicali**, come:
- Sistemi di **supporto agli organi** (es. dializzatori, polmoni artificiali);
- **Apparecchi per infusione o somministrazione** controllata di farmaci;
- Tecnologie per la **somministrazione localizzata o mirata**.
In questi casi, conoscere le dinamiche di trasporto consente di **ottimizzare l’efficienza** e **ridurre gli effetti collaterali**.
### Principio fondamentale del trasporto di materia
Così come per il trasporto di quantità di moto, anche per il **trasporto di materia** si parte da un principio fondamentale:
> La **conservazione della materia**.

Questo principio afferma che la materia **non si crea né si distrugge**, ma può trasformarsi o essere trasportata da un punto all’altro.
Per descrivere matematicamente questi fenomeni, si costruiscono le cosiddette **equazioni di bilancio di materia**, o **mass balance equations** (M.B.E.), analogamente a quanto si fa per l’energia o per la quantità di moto.
### Scelta dell'approccio: il riferimento euleriano
Nel trattare sistemi fluidi, il metodo più efficace è l'approccio **euleriano**:
- Si osserva ciò che accade **in un volume fisso nello spazio**, detto **volume di controllo**.
- Le variabili (massa, concentrazione, ecc.) sono quindi **funzioni del tempo** e, in generale, anche dello **spazio**.
Questo approccio è preferito rispetto a quello lagrangiano, in cui si seguirebbero le singole particelle di fluido.
#### Importanza della nomenclatura e della struttura concettuale
Per affrontare correttamente il tema, è essenziale:
- Acquisire familiarità con la **nomenclatura**;
- Capire il **tipo di processo** in esame (continuo o discontinuo);
- Definire **cosa si intende per sistema** (come già fatto in termodinamica e nel trasporto di quantità di moto).
#### Bilanci macroscopici su volumi finiti
Nella fase iniziale dell’analisi, non si scriveranno ancora equazioni differenziali.  
Si adotterà invece un approccio **macroscopico**, costruendo bilanci **su volumi di controllo finiti**.
Per esempio, così come si può fare un bilancio dell'acqua nell'organismo (acqua assunta, eliminata, prodotta), si può ragionare analogamente sul bilancio di una **specie chimica** o di **massa totale** in un volume assegnato.
#### Processi continui e discontinui
Come nei primi moduli del corso, si distingue tra:
- **Processi discontinui**: tutte le grandezze variano **solo nel tempo**, non nello spazio.
    - Si assume che le proprietà siano **uniformemente distribuite** all’interno del volume di controllo.
    - Non vi è **scambio di materia** con l’ambiente esterno.
- **Processi continui** (o a flusso continuo): vi è **scambio di materia** attraverso le superfici di controllo.
    - Le grandezze possono variare **nel tempo e nello spazio**.
    - Il sistema comunica **costantemente** con l’ambiente esterno (ingresso/uscita di massa o specie).
#### Cosa si intende per "materia"?
Nel parlare di bilanci di materia, ci si può riferire a due entità differenti:
1. **Massa totale**: la massa complessiva del sistema;
2. **Massa di una singola specie** (es. zucchero, ossigeno, CO₂...).
Questa distinzione è fondamentale:
- Per la **massa totale**, vale un **principio di conservazione assoluto**: $$\text{Massa in ingresso} - \text{Massa in uscita} = \text{Variazione nel volume}$$
- Per la **massa di una singola specie**, tale principio **non vale sempre**, perché:
    - Possono avvenire **trasformazioni chimiche** (es. reazioni);
    - La specie può essere **prodotta o consumata**.
Quindi, mentre per la massa totale si può scrivere un’equazione di conservazione, per le singole specie è necessario **aggiungere un termine di produzione o consumo**.
#### Equazione di bilancio e principio di conservazione
Nel contesto dei fenomeni di trasporto, è fondamentale comprendere **come il principio di conservazione** venga tradotto **in forma matematica**. Così come per il trasporto di quantità di moto, anche per il **trasporto di materia** si parte dalla stessa logica strutturale.
Quando si analizza un **processo continuo**, nella maggior parte dei casi lo si assume anche **stazionario**, ovvero:
- Ciò che **entra**, **esce**, o viene **trasformato**, resta costante nel tempo;
- Nel caso del trasporto di **una singola specie**, si può avere anche **trasformazione chimica**, ma non variazione della massa totale se non vi è accumulo.
#### Processi discontinui, semicontinui e continui
##### Processo discontinuo
Un processo è **discontinuo** quando:
- Il sistema **non scambia massa** con l'ambiente circostante;
- Le proprietà variano **solo nel tempo**, non nello spazio;
- Esempio: **una pentola a pressione chiusa**. Nessuna massa entra o esce, ma le proprietà del sistema cambiano per effetto del calore.
##### Processo semicontinuo
Un processo è **semicontinuo** quando:
- Vi è **solo ingresso** o **solo uscita** di materia;
- Le proprietà variano nel tempo, ma **con parziale interazione col sistema esterno**;
- Esempio: **una pentola aperta** da cui esce vapore ma in cui non entra nulla.
##### Processo continuo
Un processo è **continuo** quando:
- C'è **scambio costante di materia** attraverso le superfici di controllo;
- La portata in ingresso può essere **uguale o diversa** da quella in uscita;
- Esempio: **un sistema in cui acqua entra e vapore esce in modo bilanciato**.
#### Stato stazionario vs stato transitorio
- **Stato stazionario**: nessuna variabile dipende dal tempo; le condizioni del sistema sono costanti.
- **Stato transitorio**: le grandezze variano **nel tempo**, ma possono essere anche **funzioni dello spazio** se si considera un approccio distribuito.
#### Forma dell'equazione di bilancio di materia
La struttura dell’equazione di bilancio della materia **non cambia concettualmente** rispetto a quella per la quantità di moto. Entrambe derivano da un **principio di conservazione**. La forma generale è: $$\text{Accumulazione = Ingresso - Uscita + Generazione}$$
##### Massa totale
- La **massa totale** è soggetta a un **principio di conservazione assoluto**.
- Il termine di **generazione** è sempre nullo: $$G_{\text{massa totale}} = 0$$
##### Massa di una singola specie
- Può variare per **reazioni chimiche**.
- Il termine di generazione può essere **positivo o negativo**: $$G_{i} \not = 0$$
- Se il sistema è **stazionario**, anche il termine di accumulo è nullo: $$\frac{dM}{dt} = 0$$
##### Preparazione alla modellazione differenziale
Domani si inizierà a descrivere matematicamente i **meccanismi di trasporto della materia**, introducendo concetti già visti all’inizio del corso:
- **Flussi di materia** in entrata e uscita dal volume di controllo;
- **Superfici di controllo** attraverso cui avviene il trasporto;
- Modalità di trasporto nel **seno della fase fluida** e **all’interfaccia fluido-solido**.
#### Tipologie di trasporto che saranno affrontate
##### Convenzione
- Trasporto di una specie **all'interno di un fluido in movimento**.
- Dipende dal **profilo di velocità** del fluido stesso.
##### Diffusione molecolare
- Trasporto di materia **dovuto a un gradiente di concentrazione**.
- Avviene anche in **assenza di movimento macroscopico** del fluido.
##### Trasporto all'interfaccia
- Quando il fluido è a contatto con una parete **non impermeabile**, alcune specie possono **attraversarla**.
- Questo tipo di trasporto è centrale in:
    - **Scambi polmonari**;
    - **Dialisi**;
    - **Drug delivery**.