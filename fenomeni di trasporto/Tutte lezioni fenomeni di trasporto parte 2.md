
# Lezione 18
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
# Lezione 19
# Formazione del coagulo e risposta del sistema immunitario
In condizioni fisiologiche, l’organismo può formare coaguli come risposta a stimoli meccanici o biologici. Ad esempio, un’eccessiva aggregazione delle piastrine può attivare il sistema immunitario, portando alla formazione di un coagulo. Questo processo, però, non è privo di rischi.
Quando lo **shear stress** (cioè la sollecitazione tangenziale esercitata dal flusso sanguigno) supera certi limiti, le cellule del sangue possono subire sollecitazioni meccaniche tali da causarne la rottura. Questo innesca due eventi fondamentali:
1. L’attivazione del sistema della coagulazione, dovuta al rilascio degli enzimi contenuti nelle piastrine, coinvolti nella cascata coagulativa.
2. Il rilascio di emoglobina dai globuli rossi danneggiati. Finché resta all’interno dei globuli rossi, l’emoglobina lega in maniera reversibile l’ossigeno e l’anidride carbonica, mantenendo l’equilibrio gassoso. Ma quando viene rilasciata liberamente nel plasma, può legarsi al **monossido di carbonio (CO)** e diventare tossica (emoglobina libera = nefrotossica).
## Reologia del sangue: variabilità e patologie
La **reologia del sangue**, ovvero il suo comportamento come fluido, è influenzata dalla presenza di cellule (globuli rossi, bianchi, piastrine) e proteine plasmatiche. Le proprietà reologiche del sangue variano sensibilmente da individuo a individuo, e possono cambiare anche in funzione di condizioni patologiche o genetiche, come ad esempio:
- **Policitemia** (aumento delle cellule ematiche)
- **Anemia** (riduzione delle cellule ematiche)
- **Alterazioni proteiche** dovute a disfunzioni epatiche o renali
Tali modifiche influenzano parametri fondamentali come la **viscosità** del sangue, che dipende dal **gradiente di velocità del flusso**: $$\mu = \frac{\tau}{\dot{\gamma}}$$dove:
- $\mu$ è la viscosità dinamica
- $\tau$ è lo sforzo di taglio
- $\dot{\gamma}$ è il gradiente di velocità
La variazione della viscosità può arrivare fino al **20%** rispetto ai valori medi (che generalmente si aggirano tra **3 e 3.5 cP**), influenzando quindi in modo significativo il comportamento emodinamico del sangue.
### Ricerca storica e correlazioni patologiche
Fin dagli anni Settanta, studiosi come **Dintel** hanno tentato di correlare i parametri reologici del sangue a specifiche condizioni patologiche. Il principio di fondo è che lo stato del sangue riflette le condizioni dell’organismo, in particolare:
- In **patologie renali**
- In **malattie del sistema ematopoietico**
In alcuni casi, sono state riscontrate correlazioni significative. Tuttavia, in altri contesti clinici, queste relazioni si sono rivelate meno evidenti, motivo per cui tali approcci diagnostici oggi non sono ampiamente utilizzati. Nonostante ciò, è importante sapere che le proprietà del sangue possono costituire un indicatore della salute del paziente.
### Emodiluizione e circuiti extracorporei
Le proprietà del sangue possono anche essere modificate da interventi terapeutici. Un esempio rilevante è rappresentato dai circuiti di **circolazione extracorporea**, utilizzati per la:
- **Ossigenazione extracorporea** durante interventi a cuore aperto 
- **Sostituzione respiratoria o cardiaca** nei reparti di terapia intensiva
Questi circuiti possono contenere volumi significativi di liquido (fino a **3 litri**), rispetto al volume totale di sangue di un paziente adulto (circa **5 litri**). Per riempire il circuito prima del collegamento al paziente (**priming**), si possono usare:
- **Sacche di sangue compatibile**
- **Soluzioni colloidali**, contenenti molecole ad alto peso molecolare che aumentano la viscosità del liquido
L’uso di colloidi consente di
- Compensare la perdita di viscosità
- Evitare squilibri osmotici
Tuttavia, questi liquidi **diluendo il sangue**, possono ridurre la concentrazione di cellule e proteine plasmatiche fino al **50%**. Questo fenomeno prende il nome di **emodiluizione** e ha un impatto notevole sulle proprietà reologiche del sangue.
#### Rischi clinici associati all'emodiluizione
In pazienti affetti da **insufficienza epatica fulminante** o **cirrosi avanzata**, la gestione emodinamica diventa critica. Questi pazienti hanno un fegato compromesso, incapace di sintetizzare le proteine necessarie per la coagulazione. Se a ciò si aggiunge un’emodiluizione marcata dovuta alla circolazione extracorporea, il rischio di **emorragia massiva** diventa elevatissimo.
In questi casi, è essenziale
- Monitorare attentamente il paziente in **terapia intensiva**
- **Trasfondere sangue** per ripristinare i livelli cellulari e proteici
- Considerare il bilancio tra efficacia della terapia e **costi** clinici
#### Prevenzione nella trombosi post-operatoria
Dopo un intervento chirurgico, specialmente di tipo ortopedico come l’impianto di una protesi d’anca, è fondamentale prevenire la formazione di coaguli nelle zone periferiche del sistema circolatorio. Per questo motivo, al paziente vengono somministrati farmaci specifici e adottate misure precauzionali, come:
- **Calze elastiche a compressione graduata**, utili per ridurre il ristagno venoso.
- **Eparina**, un anticoagulante che riduce la coagulazione del sangue.
- **Antiaggreganti piastrinici**, come l'aspirina, o la **cardioaspirina** (a basso dosaggio), spesso raccomandata a partire dai 50 anni come profilassi cardiovascolare.
Queste misure non solo modulano la capacità di aggregazione delle cellule ematiche, ma agiscono anche sull'intero **sistema della coagulazione**, riducendone l'attivazione in situazioni non necessarie.
#### Effetti reologici della terapia anticoagulante
Dal punto di vista della **reologia del sangue**, anche la somministrazione di farmaci anticoagulanti può influenzare parametri fondamentali come:
- La formazione dei **rouleaux** (aggregati lineari di globuli rossi)
- Lo **sforzo di resa** (yield stress)
- La **viscosità apparente** del sangue
Questi effetti, sommati a fenomeni come l’**emodiluizione**, possono modificare il comportamento del sangue all’interno del sistema circolatorio. Ciò ha implicazioni cliniche significative, in particolare quando si cerca di evitare complicazioni come la necessità di sostituire un ossigenatore extracorporeo, che comporta ulteriori rischi per il paziente.
#### Differenze nel flusso tra grandi vasi e capillari
Durante la circolazione, il sangue manifesta comportamenti reologici diversi a seconda del tipo di vaso in cui scorre:
- Nei **grandi vasi**, le proprietà del sangue assumono un comportamento più uniforme.
- Nei **capillari**, invece, entrano in gioco effetti di scala e interazioni più complesse con le pareti vascolari.
Queste differenze devono essere tenute in considerazione, poiché eventuali variazioni nei parametri reologici non influenzano solo la coagulazione, ma possono avere **effetti sistemici** sull’intero organismo.
#### Derivazione del profilo di velocità: modello di Casson
Nelle lezioni precedenti è stato introdotto un metodo semplificato per ricavare un **profilo analitico di velocità** per il flusso del sangue in un tubo cilindrico, partendo dal **modello di Casson**. Le ipotesi alla base di questo modello includono:
- Esistenza di uno **sforzo di resa** ($\tau_{0}$), sotto il quale il fluido non scorre
- Variazione **lineare** dello **sforzo di taglio** ($\tau$) dal centro del tubo fino alla parete
- Comportamento non newtoniano, che lega lo sforzo di taglio al **gradiente di velocità** ($\dot{\gamma}$)
Nel caso in cui lo sforzo di taglio sia **inferiore** allo sforzo di resa, i filetti fluidi **non scorrono l’uno rispetto all’altro**, e il sangue si muove come un “**pistone**”.
La relazione reologica tipica del fluido di Casson è: $$\sqrt{ \tau } = \sqrt{ \tau_{0} } + \sqrt{ \eta \dot{\gamma} }$$Dove:
- $\tau$ è lo sforzo di taglio
- $\tau_{0}$ è lo sforzo di resa
- $\eta$ è la viscosità plastica
- $\dot{\gamma}$ è il gradiente di velocità
#### Ipotesi implicite: sangue come fluido continuo
Quando si utilizza il modello di Casson o qualsiasi altra legge costitutiva per descrivere il sangue, si assume implicitamente che esso sia un **fluido continuo**. Tuttavia, il sangue è in realtà una **sospensione eterogenea** di cellule (globuli rossi, bianchi, piastrine) in un mezzo liquido (plasma). Ignorare questa eterogeneità comporta un’approssimazione.
L’**ipotesi di continuità** afferma che è possibile descrivere le proprietà del materiale in ogni punto, purché si considerino volumi sufficientemente piccoli ma comunque **grandi rispetto alla scala microscopica**.
Nel caso dei fluidi:
- La **dimensione caratteristica** nei liquidi è la distanza intermolecolare.
- Nei gas è il **cammino libero medio**, ovvero la distanza media percorsa da una molecola tra due urti, come descritto dalla **teoria cinetica dei gas**.
Nel sangue, questa scala è rappresentata dalla dimensione dei **globuli rossi** (circa 7-8 micron), e questo pone dei limiti all’applicazione diretta delle equazioni di bilancio classiche.
#### Ipotesi di continuità nei modelli reologici del sangue
Per modellare il sangue come un fluido continuo, dobbiamo adottare alcune ipotesi fondamentali. In particolare, quando scriviamo bilanci di massa o di quantità di moto su un volume di controllo, questo deve essere:
- **Sufficientemente piccolo** da considerare la materia continua;
- **Sufficientemente grande** rispetto alle dimensioni caratteristiche dei costituenti del sangue.
Tra questi costituenti, i **globuli bianchi** sono tra i più grandi, con dimensioni che possono arrivare anche a **100 µm**. Di conseguenza, per rispettare il criterio di continuità, il volume di controllo dovrebbe avere dimensioni almeno **10 volte maggiori**, ovvero dell’ordine del **millimetro**. Tuttavia, i **capillari** hanno un diametro di circa **7 µm**, valore inferiore a questa soglia. Qui, quindi, l’ipotesi di continuità non è più valida.
#### Il sangue come fluido pseudo-omogeneo
Quando utilizziamo modelli reologici come l'equazione di **Casson**, assumiamo che il sangue si comporti come un **fluido pseudo-omogeneo**, ovvero che si possano trascurare la sua natura eterogenea e le sue componenti discrete (cellule, proteine, ecc.). Si tratta chiaramente di un’**approssimazione**, e le **conclusioni** derivate da tale modello devono essere interpretate alla luce delle ipotesi fatte.
Tuttavia, la natura composita del sangue **non viene ignorata completamente**, bensì è **incorporata nei parametri** del modello stesso.
##### Dove entra la natura eterogenea del sangue nell'equazione di Casson
Sebbene si lavori con un modello semplificato, la reale costituzione del sangue influenza direttamente il **valore dei parametri** dell’equazione di Casson. Ad esempio:
- Lo **sforzo di resa** ($\tau_{0}$​) dipende dall’**ematocrito** (cioè la percentuale volumetrica di cellule nel sangue) e dalla **concentrazione di fibrinogeno** (una proteina del plasma).
- La **viscosità a velocità di deformazione infinita** ($\mu_{\infty}$​) riflette il contributo del **plasma** e delle **componenti proteiche**
La relazione che lega la viscosità a questi parametri può essere espressa, ad esempio, come: $$\mu_{\infty} = \mu_{\text{plasma}} \cdot f(H, C_{p})$$Dove $H$ è l'ematocrito e $C_{p}$ la concentrazione proteica.
##### Applicazione dell'equazione di Casson per il profilo di velocità
Il vantaggio dell’equazione di Casson è che consente di ottenere una **funzione analitica** per la **velocità** del sangue in funzione della distanza dall’asse del tubo. In questo modello, lo **sforzo di resa** fa sì che nel centro del tubo il sangue **si muova come un pistone**, ovvero in blocco, senza che i filetti fluidi slittino tra loro.
Questo accade perché il **gradiente di velocità** in questa zona non è sufficiente a superare lo sforzo di resa. Ricordando il concetto di **flusso laminare**, nel quale il fluido scorre in strati cilindrici concentrici, se lo sforzo di taglio è troppo basso, questi strati **aderiscono tra loro**, muovendosi come un corpo solido.
##### Identificazione del raggio critico $R_{c}$
Per determinare dove termina questa zona a “pistone” e dove iniziano i gradienti di velocità, si utilizza un **diagramma lineare dello sforzo di taglio**. In questo diagramma, si identifica un **raggio critico** $R_{c}$ in corrispondenza del quale lo sforzo di taglio raggiunge il valore dello **sforzo di resa** $\tau_0$​. All’interno di questo raggio (cioè tra l’asse del tubo e $R_{c}$​), il fluido si comporta come un cilindro solido; oltre $R_{c}$ lo sforzo di taglio è sufficiente per attivare il movimento relativo tra le lamine.
##### Relazione sforzo-deformazione nel modello di Casson
La relazione reologica del modello di Casson è espressa come: $$\sqrt{ \tau } = \sqrt{ \tau_{0} } + \sqrt{ \eta \dot{\gamma} }$$Dove:
- $\tau$ è lo sforzo di taglio
- $\tau_{0}$ è lo sforzo di resa
- $\eta$ è la viscosità plastica
- $\dot{\gamma}$ è il gradiente di velocità (velocità di deformazione)
Per ottenere il **profilo di velocità** $v(r)$, si parte da questa relazione e si risolve l'equazione differenziale: $$\frac{dv}{dr} = f(\tau(r))$$Essendo i termini noti o costanti, è possibile risolvere questa equazione **analiticamente**, anche se il processo può risultare tecnicamente complesso.
##### Integrazione del gradiente di velocità nel modello di Casson
Partendo dalla derivata della velocità rispetto al raggio $r$, possiamo integrare il profilo di velocità del sangue separando i termini. Il primo membro dell'equazione contiene solo la derivata della velocità $dv$, mentre il secondo membro, sebbene complesso, dipende esclusivamente da grandezze costanti e da $r$
Questo consente di **separare le variabili**: $$-dv = f(r) \, dr$$Integro entrambi i membri:
- Il primo membro (a sinistra) tra la **velocità al raggio critico** $v(R_c)$ e la **velocità alla parete del tubo** $v(R)$.
- Il secondo membro (a destra) tra $R_{c}$​ e $R$, dove $R$ è il raggio del tubo.
Alla parete, per la **condizione di aderenza**, la velocità è nulla: $$v(R) = 0$$Chi ha meno familiarità con gli integrali definiti può trattarli come **indefiniti**, ottenendo una funzione della velocità più una costante, che si calcola imponendo una **condizione al contorno**. In questo caso basta una sola condizione, poiché stiamo integrando una prima derivata.
##### Profilo di velocità nel modello di Casson
L’integrazione fornisce il **profilo di velocità** nella zona tra $R_{c}$​ (raggio critico) e $R$ (raggio del tubo). Nella regione centrale, cioè per $r < R_{c}$​, il fluido si muove come un **blocco solido**, ovvero a velocità **costante** pari alla velocità al raggio critico: $$v(r) = v(R_{c}) \quad \text{per} \quad r<R_{c}$$Questo accade perché, in quella zona, lo **sforzo di taglio** è inferiore allo **sforzo di resa**, e quindi non vi è movimento relativo tra le lamine di fluido.
#### Equazione analoga a quella di Hagen-Poiseuille
L’equivalente dell’equazione di **Hagen–Poiseuille** per un **fluido non newtoniano** come il sangue (descritto dal modello di Casson) si ottiene integrando il profilo di velocità su tutta la sezione del tubo per calcolare la portata:
1. **Nella zona centrale $$Q_{1} = v(R_{c}) \cdot \pi R_{c}^2$$
2. **Nella zona periferica (tra $R_{c}$ e $R$)**: $$Q_{2} = 2\pi \int_{R_{c}}^R v(r) \cdot r \, dr$$
3. **La portata totale è data da**: $$Q = Q_{1} + Q_{2}$$
In questa formulazione, l’equazione risultante **non è lineare** come quella di Hagen–Poiseuille. La dipendenza tra **portata** e **perdita di carico** non è esplicita, ma implicita nei termini dell’integrale, che contengono **potenze** e **radici** dei parametri viscosi.
#### Utilizzo pratico della relazione: diagnosi e valutazioni sistemiche
Questa relazione è importante anche se può sembrare distante dalla pratica clinica quotidiana. Serve per **valutare la perdita di carico** necessaria a mantenere una certa portata ematica in presenza di **ostruzioni**, ad esempio:
- **Nei capillari**, dove le dimensioni sono estremamente ridotte.
- In presenza di **ostruzioni arteriose** (come le placche aterosclerotiche).
Se la **resistenza idraulica** aumenta (a causa di restringimento o irrigidimento dei vasi), anche la **perdita di carico** aumenta. Di conseguenza, il **cuore deve lavorare di più**, erogando maggiore energia per mantenere una portata costante: $$\text{Energia cardiaca} \propto \Delta P$$Questa relazione ha importanti **implicazioni cliniche**, ad esempio nella misurazione della **pressione arteriosa**. Una pressione elevata può indicare che da qualche parte nel sistema vascolare è presente un **ostacolo al flusso**.
Quindi, questo tipo di analisi può essere utilizzato per:
- Individuare **stati patologici**;
- Comprendere come variazioni nella **meccanica dei vasi** influenzano il lavoro cardiaco;
- Supportare diagnosi di **ipertensione** e **malattie cardiovascolari**.
#### Influenza delle terapie esterne sui fluidi biologici
Quando si interviene per correggere stati patologici o prevenirne l’insorgenza, le caratteristiche reologiche dei fluidi biologici possono subire modifiche significative. Queste variazioni non sono solo di interesse clinico, ma sono anche rilevanti dal punto di vista dei fenomeni di trasporto. Sebbene non sia il focus principale di questo modulo, vale la pena accennare brevemente ad altri fluidi biologici oltre al sangue.
## Comportamento reologico dei fluidi biologici
Tutti i fluidi biologici possiedono proprietà specifiche. In molti casi, possono essere modellati come **fluidi newtoniani** in condizioni normali. Tuttavia, in situazioni patologiche o particolari, diversi fluidi mostrano un comportamento **non newtoniano**. Tra i principali esempi troviamo:
- Il **muco**, che presenta un comportamento fortemente **viscoelastico**;
- Il **fluido sinoviale**, anch’esso dotato di caratteristiche **viscoelastiche** evidenti.
### Il muco: fluido viscoelastico modulabile farmacologicamente
Il **muco** è un fluido il cui comportamento varia in base allo stato fisiologico o patologico del paziente. Quando si verifica una **sovrapproduzione di muco**, può essere necessario l’impiego di **mucolitici**, che hanno lo scopo di **modulare la reologia del fluido** rendendolo più fluido. Questo intervento può essere:
- **Fisico** (ad esempio, idratazione o aumento della temperatura);
- **Chimico**, mediante l’impiego di farmaci.
I mucolitici riducono lo **sforzo di resa** $\tau_{0}$​, ovvero il valore minimo di sforzo richiesto per avviare il movimento del fluido, rendendo quindi il muco più facilmente trasportabile.
Il comportamento viscoelastico del muco implica la presenza simultanea di:
- una componente **viscosa**, che dissipa energia;
- una componente **elastica**, che immagazzina e restituisce energia.
Nel contesto dei biomateriali, la viscoelasticità può essere utile, ma nel caso del muco diventa un ostacolo alla sua espulsione dal corpo, ad esempio attraverso sternuti o il soffiarsi il naso. Comprendere le sue proprietà reologiche consente di valutare l’efficacia dei farmaci nell’alleggerire i sintomi.
### Fluido sinoviale: viscoelasticità e risposta al carico
Anche il **fluido sinoviale**, presente nelle articolazioni, mostra un comportamento **viscoelastico**. Questo non si limita a un comportamento puramente elastico, ma è **tempo-dipendente**, ovvero la risposta allo sforzo varia nel tempo.
Nel campo dei biomateriali, tale comportamento viene studiato con due prove classiche:
- **Creep test**: si applica un carico costante e si misura l’evoluzione della deformazione nel tempo. $$\sigma = \text{costante} \quad \Rightarrow \quad \epsilon(t)$$
- **Stress relaxation test**: si impone una deformazione costante e si osserva il rilassamento dello sforzo. $$\epsilon = \text{costante} \quad \Rightarrow \quad \sigma(t)$$
Questi effetti sono legati alla **mobilità delle catene molecolari** del fluido. Un esempio pratico di applicazione clinica è l’uso del fluido sinoviale nei pazienti con problemi articolari, come nella preparazione a un impianto di protesi femorale.
#### Terapie a base di acido ialuronico
Quando si osserva una **ridotta funzionalità articolare**, l’ortopedico può decidere di **prelevare e analizzare il fluido sinoviale** per valutare lo stato dell’articolazione. In alternativa all’intervento chirurgico immediato, si può procedere con un’iniezione intra-articolare di **acido ialuronico**.
L’acido ialuronico:
- È un **gel viscoelastico** con proprietà biochimiche;
- Favorisce la **lubrificazione** articolare;
- Migliora la **risposta al carico**.
L’effetto viscoelastico è utile sia per assorbire gli urti (componente elastica) sia per consentire un movimento fluido (componente viscosa). Tuttavia, un eccessivo aumento della viscosità può portare a deformazioni **plastiche** indesiderate. Inoltre, l'acido ialuronico viene progressivamente **riassorbito** dall’organismo, rendendo l’effetto temporaneo.
## Fenomeni di trasporto e farmacocitonetica
Quando si parla di **efficacia sistemica** di un farmaco, è fondamentale considerare l’intero processo che il principio attivo deve attraversare per raggiungere il sito d’azione. Se un farmaco ha solo **azione locale**, può rimanere confinato nella zona di applicazione. Ma se l’obiettivo è ottenere un effetto **sistemico**, il farmaco deve essere **trasportato** attraverso più barriere e compartimenti.
Prendiamo come esempio un **cerotto transdermico**: il principio attivo deve:
1. Essere **rilasciato dal cerotto** alla pelle.
2. **Penetrare la barriera cutanea**.
3. **Attraversare il tessuto sottocutaneo** (strati lipidici e cellulari).
4. **Raggiungere i capillari** e attraversare la loro parete per **entrare nel circolo sanguigno**.
Questa sequenza rappresenta un **problema classico di trasporto di materia**, con meccanismi multipli coinvolti.
### Distribuzione, direzionalità e interazioni del soluto
Durante il trasporto sistemico, il farmaco può:
- **Distribuirsi** in diverse direzioni e compartimenti (non è detto che segua un’unica traiettoria).
- Subire **interazioni fisico-chimiche** con il mezzo biologico, come:
    - **Solubilizzazione parziale**, se la molecola è idrofobica.
    - **Assorbimento su superfici cellulari o proteiche** (processi di **adsorbimento**).
    - **Legami deboli e reversibili** con **proteine plasmatiche**, che ne modulano biodisponibilità e tempo di rilascio.
Esempio:  
La **solubilità dell’ossigeno** in acqua è molto bassa, e lo è ancora di più per molecole più complesse come **ormoni** o farmaci lipofili. In questi casi, il trasporto sistemico avviene **legando il farmaco a proteine trasportatrici**, come l’albumina.
### Degradazione metabolica e assorbimento enterico
Se il farmaco viene somministrato **per via orale**, prima ancora di entrare in circolo deve attraversare lo **stomaco** e l’**intestino**, dove può andare incontro a
- **Reazioni metaboliche**, come:
    - **Idrolisi**
    - **Ossidazione**
    - **Degradazione enzimatica**
Tali reazioni possono **inattivare** il principio attivo o trasformarlo in **metaboliti inattivi**, riducendone l’efficacia. Questi fenomeni devono essere **considerati nel bilancio di massa** del sistema, altrimenti si rischia di sottovalutare l’effettiva quantità di principio attivo biodisponibile.
### Trasporto in mezzi eterogenei: caso del capillare
Un capillare rappresenta un ambiente **eterogeneo**: è costituito da **regioni solide** (cellule, pareti) e **regioni vuote** (pori o interstizi). In questo contesto, il trasporto può avvenire tramite:
- **Diffusione nei pori** (fase fluida interstiziale);
- **Interazione con le pareti solide**, che può attivare meccanismi di adsorbimento o di reazione.
Questo tipo di geometria è analogo a quello osservato nelle **membrane porose**, dove si distinguono due meccanismi:
1. **Trasporto nei pori** (bulk transport);
2. **Interazione di superficie** con la matrice del mezzo.
#### Distribuzione di concentrazione: profili locali
Quando la sostanza entra nel capillare, non si distribuisce immediatamente in modo uniforme. Al contrario, si genera un **profilo di concentrazione** $C(r)$, che evolve radialmente dal punto di ingresso verso l'interno: $$\nabla C(r) \not = 0$$Questa variazione locale è dovuta alla **resistenza diffusive** che il farmaco incontra attraversando il **seno fluido** (bulk) e interagendo con il **confine solido** (pareti del capillare). Tale profilo può essere descritto con equazioni di tipo: $$\frac{\partial C}{\partial t} = D \nabla^2C - R(C)$$Dove:
- $D$ è il coefficiente di diffusione
- $R(C)$ rappresenta eventuali termini di **reazione** (degradazione, assorbimento)
#### Trasferimento verso compartimenti successivi
Una volta che la molecola raggiunge il **centro del lume** del capillare, essa può essere **trasferita ad altri compartimenti sistemici**, come:
- Tessuti bersaglio
- Organi di metabolizzazione
- Organi di eliminazione (es. reni, fegato)
Questo comporta un **continuo processo di trasporto e redistribuzione**, che può essere modellato come una sequenza di **fenomeni accoppiati** tra compartimenti.
Tutti i processi descritti rientrano nel dominio del **trasporto di materia in mezzi biologici complessi**. Questi includono:
- **Diffusione semplice**
- **Trasporto facilitato**
- **Adsorbimento/assorbimento**
- **Reazioni chimiche e metaboliche**
#### Somministrazione endovenosa e trasporto sistemico
Quando un farmaco viene somministrato per **via endovenosa**, ad esempio tramite un **catetere** inserito in un grosso vaso, esso entra direttamente nel **circolo sanguigno**. In questa fase iniziale, il farmaco è trasportato all'interno della **fase fluida centrale** del sangue, ossia nel cosiddetto **seno della fase fluida**, dove la velocità del flusso è massima e gli effetti delle pareti vascolari sono trascurabili.
#### Distribuzione radiale e accesso ai capillari
Man mano che il sangue si distribuisce nei vasi sempre più piccoli, fino a raggiungere i **capillari**, si genera un **gradiente di concentrazione** tra il centro del flusso (più ricco di farmaco) e la parete del vaso. Questo induce un **trasporto trasversale**, ossia radiale, verso la parete del capillare.
Se la **parete capillare** è **permeabile** alla specie chimica considerata, allora questa potrà
- Attraversare la **barriera endoteliale**;
- Entrare nei **compartimenti extravascolari**;
- Diffondersi nei **tessuti circostanti**.
Il percorso del farmaco si può quindi riassumere come:
1. Trasporto nel seno della fase fluida;
2. Trasporto radiale verso la parete;
3. Attraversamento della parete (interfaccia permeabile);
4. Diffusione nei tessuti extravascolari.
##### Reazioni metaboliche e trasformazioni chimiche
Durante questo tragitto, il farmaco può **interagire con enzimi** presenti nel sangue o nei tessuti. Queste interazioni possono indurre **reazioni metaboliche** che modificano chimicamente la molecola:
- Nel sangue: reazioni precoci dovute alla presenza di **enzimi plasmatici**.
- Nei tessuti: trasformazioni metaboliche più profonde.
Le reazioni metaboliche principali includono:
- **Idrolisi**
- **Ossidazione**
- **Coniugazione**
Questi processi possono:
- **Attivare** il principio attivo (nel caso di pro-farmaci),
- **Disattivarlo**, rendendolo inefficace,
- Oppure generare **metaboliti tossici** o inattivi.
Per comprendere e modellare il comportamento del farmaco nel corpo, analizzeremo i fenomeni di trasporto in sequenza:
1. **Distribuzione nel seno della fase fluida**:
    - Quanto tempo impiega il farmaco a distribuirsi uniformemente nel sangue?
    - Qual è la portata massima nel vaso?
2. **Trasporto radiale verso la parete del capillare**:
    - Con che velocità il farmaco migra dal centro del flusso alla parete?
3. **Attraversamento della parete vascolare**:
    - In quanto tempo il principio attivo attraversa l’endotelio?
4. **Diffusione nei tessuti adiacenti**:
    - Qual è la legge di diffusione?
    - Come si combina con le trasformazioni metaboliche locali?
In tutte queste fasi, la sostanza può essere **soggetta a trasformazioni biochimiche**.
### Modellazione dei processi: conservazione della materia
Per descrivere matematicamente questi processi, è fondamentale applicare il **principio di conservazione della materia**, che può essere espresso nella forma generale: $$\frac{\partial C}{\partial t} + \nabla\cdot (\mathbf{v} C) = \nabla\cdot(D \nabla C) - R(C)$$Dove:
- $C$ è la **concentrazione della specie**
- $\mathbf{v}$ è il **vettore velocità del flusso** (trasporto convettivo)
- $D$ è il **coefficiente di diffusione**
- $R(C)$ rappresenta il **termine di reazione** (metabolismo, degradazione, ecc.)
Due principali meccanismi di trasporto sono coinvolti:
1. **Trasporto molecolare (diffusivo)**: movimento causato da un gradiente di concentrazione.
2. **Trasporto convettivo**: trasporto dovuto al movimento del fluido (flusso sanguigno).
Il comportamento farmacocinetico di un principio attivo è il risultato della **combinazione** di:
- Meccanismi di **trasporto** (convettivo, diffusivo);
- **Interazioni chimico-fisiche** (adsorbimento, legami con proteine);
- **Reazioni metaboliche** (degradazione, attivazione).
In questo corso affronteremo **ogni passaggio singolarmente**, modellandolo e analizzandolo per poi **ricomporre il sistema globale**.
#### Scelta del riferimento e volume di controllo
Nell’analisi dei fenomeni di trasporto si può adottare un **approccio euleriano** o **lagrangiano**. In ambito ingegneristico e biofisico, si preferisce generalmente il **modello euleriano**, in cui l’osservatore è solidale con un sistema fisso nello spazio (come la Terra) e osserva ciò che accade all’interno di un **volume di controllo**.
##### Cosa è un volume di controllo
Il volume di controllo è una regione nello spazio, reale o immaginaria, attraverso la quale avviene il trasporto di una o più proprietà fisiche (massa, energia, quantità di moto). Deve possedere le seguenti caratteristiche:
- **Includere le superfici di scambio**, ovvero le zone attraverso cui avviene l’ingresso o l’uscita della proprietà da analizzare;
- Essere **abbastanza grande** da poter trattare le proprietà come **continue**;
- Essere **abbastanza piccolo** da poterne assumere l’uniformità interna, ovvero che i valori delle proprietà siano approssimativamente costanti all’interno.
Il volume di controllo può essere
- **Finito**: usato per analisi macroscopiche.
- **Differenziale**: utile per formulazioni locali e derivazioni di equazioni differenziali.
#### Equazione generale di bilancio per la conservazione di materia
Per descrivere matematicamente come la **materia** viene trasportata attraverso un sistema, si utilizza un’equazione di **bilancio** che tiene conto di quattro contributi principali:
1. **Ingresso**: quantità che entra nel volume di controllo;
2. **Uscita**: quantità che esce;
3. **Accumulo**: variazione nel tempo della proprietà all’interno del volume;
4. **Generazione**: produzione o consumo interno della proprietà (positivo o negativo).
La **forma generale** dell’equazione di bilancio della materia è: $$\frac{d}{dt} \int_{V} \rho \, dV = - \int_{S} \rho \vec{v} \cdot \vec{n} \, dS + \int_{V} \dot{r} \, dV$$Dove:
- $\rho$ è la densità della materia
- $\vec{v}$ è il vettore velocità
- $\vec{n}$ è il versore normale alla superficie $S$
- $\dot{r}$ è il tasso di generazione (o consumo) della specie.
#### Bilancio di massa totale e semplificazioni
Nel caso del **bilancio di massa totale**, sappiamo che **la materia non si crea né si distrugge**, quindi il termine di generazione si annulla: $$\dot{r} = 0$$Se, inoltre, il sistema è in **regime stazionario** (cioè non vi è accumulo nel tempo), allora anche il termine di derivata temporale si annulla: $$\frac{d}{dt} \int_{V} \rho \, dV = 0$$In questa condizione, l'equazione si riduce a: $$\int_{S} \rho \vec{v} \cdot \vec{n} \, dS = 0$$ovvero, la **portata massica in ingresso è uguale a quella in uscita**.
#### Bilancio di materia per una singola specie chimica
Quando si considera una **singola specie chimica**, come una molecola di farmaco, la situazione cambia. La quantità della specie **può variare** perché può:
- Essere **trasformata chimicamente** (es. metabolismo);
- Essere **prodotta** (es. reazione chimica endogena);
- Essere **consumata** (es. interazione con enzimi).
Pertanto, tutti i termini dell’equazione di bilancio **devono essere mantenuti**. In tal caso, la conservazione della materia richiede una formulazione **per ciascuna specie presente**: $$\frac{d}{dt} \int_{V} C_i \, dV = - \int_{S} C_i \vec{v} \cdot \vec{n} \, dS + \int_{V} R_i \, dV$$Dove:
- $C_{i}$ è la concentrazione della specie $i$
- $R_{i}$ rappresenta il tasso di reazione (positivo se la specie viene generata, negativo se consumata)
#### Importanza della descrizione multi-specie
Un fluido biologico come il **sangue** è costituito da **numerose specie chimiche**, tra cui:
- Acqua
- Elettroliti (Na^+, K^+, Cl^-)
- Proteine (albumina, emoglobina, fibrinogeno)
- Componenti cellulari (globuli rossi, globuli bianchi, piastrine)
Supponiamo di sapere che **100 mg di sangue** entrano ed escono da un determinato volume per unità di tempo:  
Se vogliamo ottenere un’informazione **dettagliata** sul comportamento di ciascun componente, dobbiamo scrivere **un’equazione di bilancio per ogni specie**.
##### Esempio: composizione dell'aria inspirata
Allo stesso modo, quando respiriamo, non introduciamo solo **ossigeno**, ma anche:
- Azoto (N₂)
- Anidride carbonica (CO₂)
- Tracce di altri gas
Se vogliamo descrivere esattamente **quante molecole di ciascun gas** entrano nei polmoni, dovremo **scomporre il flusso d’aria totale** in flussi parziali: $$\dot{m}_{\text{tot}} = \sum_i \dot{m}_i$$E per ciascun $\dot{m}_{i}$ (massa per specie $i$), bisognerà considerare:
- Ingresso
- Uscita
- Accumulo
- Trasformazione
###### Modellazione completa dei sistemi biologici
Per descrivere in modo accurato il trasporto nei **sistemi biologici complessi**, è fondamentale:
- Definire correttamente il volume di controllo;
- Specificare le proprietà da tracciare (massa totale, specie chimica, energia, ecc.);
- Applicare le leggi di conservazione per ogni componente rilevante;
- Considerare la possibilità di reazioni chimiche o trasformazioni metaboliche.
Questa impostazione sarà la base per l'analisi quantitativa dei fenomeni di trasporto nel corpo umano, inclusi i processi farmacocinetici, scambi respiratori, filtrazione renale e oltre.
#### Bilanci di materia: specie chimiche e conservazione
Ogni volta che si analizza un fluido composto da **più specie chimiche**, come il sangue o l’aria, è necessario scrivere **una equazione di bilancio di materia per ciascuna specie**. Questo è il solo modo per rappresentare correttamente la distribuzione, l’accumulo, e le trasformazioni delle singole componenti.
Ad esempio:
- L’**azoto** è chimicamente inerte: entra ed esce senza subire trasformazioni. Il suo **termine di generazione** è nullo, anche se può **accumularsi**.
- L’**ossigeno**, invece, **viene trasformato** chimicamente nei tessuti.
- Lo stesso vale per la **CO₂**, che è un prodotto metabolico e può variare in concentrazione nel tempo e nello spazio.
Per un fluido con $n$ specie chimiche, è quindi necessario scrivere $n$ **equazioni di bilancio** una per ogni concentrazione incognita $C_{i}$. Questo perché ogni specie ha un comportamento distinto. 
##### Alternativa: bilancio ridotto con massa totale
In alcuni casi, è possibile **semplificare** il sistema:
- Si possono scrivere $n - 1$ equazioni di bilancio per $n−1$ specie, e **una equazione di bilancio per la massa totale**.
- La concentrazione della n-esima specie può essere ricavata per **differenza**.
Questa procedura è corretta se si assume che:
- **La soluzione è diluita**, ovvero la specie in esame ha una concentrazione molto bassa.
- Le sue variazioni **non alterano** significativamente la massa complessiva del fluido.
Esempio: nel sangue, l’ossigeno disciolto è presente in quantità **estremamente bassa** a causa della sua **bassa solubilità**. Pertanto, possiamo trattarlo come **specie trascurabile in massa**, pur essendo fisiologicamente rilevante.
### Trasporto molecolare e convettivo: due meccanismi fondamentali
I principali **meccanismi di trasporto** di una specie chimica in un fluido sono:
1. **Trasporto molecolare** (diffusione):  
    Dovuto ai **gradienti di concentrazione**.
2. **Trasporto convettivo**:  
    Legato al **movimento del fluido** stesso.
A questi si può aggiungere un terzo meccanismo, che verrà trattato successivamente (ad esempio, **migrazione elettrocinetica** o **dispersione**).
Per scrivere l’equazione di bilancio per una singola specie, è necessario specificare quale di questi meccanismi è dominante nel processo.
#### Definizione di flusso di specie chimica
Per valutare quanto materiale entra o esce da un **volume di controllo**, si utilizza il concetto di **flusso**. Nel caso convettivo, il **flusso di massa per unità di superficie e per unità di tempo** è dato da: $$\vec{J}_{i} = C_{i} \vec{v}$$Dove:
- $\vec{J_{i}}$ è il flusso della specie $i$
- $C_{i}$ è la concentrazione della specie $i$
- $\vec{v}$ è il vettore velocità del fluido
Questo prodotto rappresenta il numero di moli (o la massa) della specie trasportata **con il fluido** attraverso una superficie di controllo.
Se la concentrazione **non è uniforme**, questa relazione vale **puntualmente** per ogni elemento infinitesimo del fluido.
#### Bilancio in un volume di controllo macroscopico
Nel caso di un **volume di controllo finito**, si possono presentare due scenari:
1. **Concentrazione uniforme**:  
    Il volume è sufficientemente piccolo da permettere l’ipotesi di **uniformità interna** della concentrazione della specie chimica. In questo caso, il bilancio può essere scritto in forma semplificata.
2. **Concentrazione variabile**:  
    Se la concentrazione cambia all’interno del volume, sarà necessario integrare le grandezze sul volume e sulla superficie di controllo per descrivere accuratamente i flussi entranti e uscenti.
##### Approccio sistematico alla modellazione
Nel modellare il trasporto di una specie chimica all’interno di un fluido, il procedimento prevede:
1. Definizione del **volume di controllo**.
2. Identificazione delle **superfici di scambio**.
3. Scelta del **meccanismo di trasporto predominante** (molecolare, convettivo, ecc.).
4. Scrittura delle equazioni di bilancio:
    - Una per ogni specie chimica presente.
    - O, in alternativa, n−1 bilanci + 1 bilancio di massa totale.
Il tutto tenendo conto delle condizioni operative (stazionarietà, reazioni chimiche, concentrazioni diluite, ecc.).
#### Componenti del bilancio di materia: ingresso, uscita, accumul e generazione
Dopo aver discusso i **termini di ingresso e uscita** nel bilancio di materia tramite il concetto di **flusso**, è importante completare l’equazione includendo:
- **Accumulazione**: la variazione nel tempo della concentrazione all’interno del volume di controllo;
- **Generazione o consumo**: dovuto a **trasformazioni chimiche o biochimiche**.
Per rappresentare il termine di generazione, è necessario introdurre una **relazione costitutiva**, ovvero una legge che descriva la **velocità di reazione** in funzione della concentrazione delle specie coinvolte. Questo è il ruolo della **cinetica chimica**.
#### Cinetica chimica generale: legge del primo ordine
Nel caso più semplice, per una reazione in cui una **specie A** viene trasformata in un prodotto **B**: $$A \rightarrow B$$La **velocità di scomparsa** di A, indicata con $r_{A}$, può essere scritta come: $$r_{A} = -k C_{A}^n$$Dove:
- $k$ è la costante cinetica
- $C_{A}$ è la concentrazione della specie $A$
- $n$ è l'ordine di reazione
La costante cinetica $k$ può includere la dipendenza da **parametri ambientali**, come:
- **Temperatura** (tramite l’equazione di Arrhenius),
- **pH**, **forza ionica** e **pressione**,
- **Struttura conformazionale** di eventuali **enzimi** coinvolti (per reazioni biochimiche).
##### Dipendenza dalla temperatura: equazione di Arrhenius
La **costante cinetica** $k$ varia con la temperatura secondo la **legge di Arrhenius**: $$k = A e^{- \frac{E_a}{RT}}$$
Dove:
- $A$ è il **fattore pre-esponenziale**
- $E_{a}$ è **l'energia di attivazione**
- $R$ è la **costante universale dei gas**
- $T$ è la **temperatura assoluta** (in Kelvin)
Questa relazione mostra che la velocità della reazione aumenta esponenzialmente con la temperatura, a causa della maggiore energia cinetica disponibile.
##### Cinetica enzimatica: modello di Michaelis-Menten
Nel contesto delle reazioni **biochimiche catalizzate da enzimi**, la cinetica più comune è quella di **Michaelis–Menten**. Per una reazione: $$S + E ⇌ ES → E + P$$Dove:
- $S$ è il substrato (reagente)
- $E$ è l'enzima
- $ES$ è il complesso enzima-substrato
- $P$ è il prodotto
La **velocità di reazione** $v$ è espressa da: $$v = \frac{V_{\text{max}} \, [S]}{K_m + [S]}$$Dove:
- $V_{\text{max}}$ è la **velocità massima** raggiunta quando l'enzima è saturo di substrato
- $K_{m}$ è la **costante di Michaelis**, che rappresenta la concentrazione di substrato a cui la velocità di reazione è pari alla metà di $V_{\text{max}}$
- $[S]$ è la **concentrazione del substrato**
##### Interpretazione della cinetica di Michaelis-Menten
La forma della cinetica Michaelis–Menten si comporta diversamente in funzione di $[S]$:
- Quando $[S] \ll K_{m}$:
  La reazione è di **primo ordine** rispetto a $S$, e la formula si semplifica: $$v \approx \frac{V_{\text{max}}}{K_m} [S]$$Qui, il coefficiente $\frac{V_{\text{max}}}{K_{m}}$ giova il ruolo della **costante cinetica efficace**
- Quando $[S] \gg K_{m}$:
  Si raggiunge un **plateau**, ovvero la **saturazione enzimatica**, e la reazione diventa di **ordine zero** rispetto al substrato: $$v \approx V_{\text{max}}$$
##### Contesto cinetico nella costante efficace
Nel contesto biochimico, $K$ o $\frac{V_{\text{max}}}{K_m}$​​ non rappresentano solo un valore numerico, ma **incorporano**:
- La **struttura e funzionalità dell’enzima**;
- L’effetto di **parametri ambientali** come temperatura, pH, forza ionica;
- L’efficienza del complesso enzima-substrato.
Questo è fondamentale nei **modelli di trasporto con reazione**, perché consente di racchiudere **effetti biologici complessi** in una **costante apparente**.
##### Applicazione ai bilanci di materia
Quando si integra il termine di **generazione/consumo** in un bilancio di materia, bisogna:
- Definire la **cinetica di reazione** appropriata,
- Esplicitare la **dipendenza dalla concentrazione** e, se possibile, da **altri fattori**.
Il termine di reazione $R(C)$ entra così nell'equazione di bilancio per la specie $i$: $$\frac{\partial C_i}{\partial t} + \nabla \cdot (\vec{v} C_i) = \nabla \cdot (D \nabla C_i) - R(C_i)$$Dove $R(C_{i})$ può essere una semplice espressione come $kC_{i}^n$, oppure la forma più complessa della Michaelis-Menten
##### La costante di Michelis-Menten: significato e dipendenze
Nel contesto delle reazioni biochimiche, la **costante di Michaelis-Menten**, indicata con $K_{m}$​, rappresenta la concentrazione del substrato alla quale la velocità di reazione è pari alla metà della velocità massima $V_{\text{max}}$​. Essa dipende da diversi fattori:
- **Concentrazione enzimatica** o **cellulare**, che influenza la quantità di siti catalitici disponibili;
- **Struttura dell’enzima**, modificabile da pH, forza ionica e temperatura;
- Parametri ambientali racchiusi nella **costante cinetica**.
Questi fattori possono alterare la **saturazione degli enzimi**: quando la concentrazione del substrato è molto elevata rispetto a $K_{m}$​, i siti attivi degli enzimi risultano saturi e la velocità di reazione tende a stabilizzarsi, non aumentando ulteriormente. Questo fenomeno viene detto **effetto di saturazione**.
##### Descrizione del termine di generazione in un volume di controllo
Quando si studiano **fenomeni di trasporto con reazione**, il termine di **generazione o consumo** di una specie chimica deve essere definito accuratamente. Esistono due approcci, a seconda che la **concentrazione sia uniforme o meno** nel volume di controllo.
###### Concentrazione uniforme
Se si assume che la **concentrazione della specie sia costante** in ogni punto del volume $V$, allora anche la **velocità di reazione** sarà costante. In tal caso, il termine di generazione totale sarà semplicemente: $$G = R_{i} \cdot V$$Dove:
- $R_{i}$ è la velocità di reazione per unità di volume (mol/s $\cdot$ m$^3$)
- $V$ è il volume di controllo
Questo prodotto rappresenta il numero totale di moli trasformate per unità di tempo.
###### Concentrazione variabile
Se la concentrazione **varia** all’interno del volume, è necessario suddividerlo in **elementi infinitesimi** $\Delta V$ in cui la concentrazione è approssimativamente uniforme. In ogni $\Delta V$ la reazione avviene con una velocità $R_{i}$ locale.
Il termine di generazione complessivo si ottiene come somma/integrale: $$G = \int_V R_i(\vec{x}) \, dV$$Dove $R_{i}(\vec{x})$ indica che la velocità di reazione dipende dalla posizione
##### Descrizione del termine di accumulo. 
Il **termine di accumulo** rappresenta la **variazione nel tempo** della quantità di sostanza presente nel volume di controllo. Se si considera la concentrazione molare $C_{i}$ della specie $i$, il termine di accumulo può assumere due forme: 
###### Concentrazione uniforme
Quando $C_{i}$ è costante all'interno del volume: $$A = \frac{d}{dt}(C_i \cdot V)$$ovvero, la variazione nel tempo del numero totale di moli nel volume. 
###### Concentrazione variabile
Se $C_{i}$ varia nello spazio, bisogna considerare: $$A = \frac{d}{dt} \int_V C_i(\vec{x}, t) \, dV$$Questa è la forma più generale del termine di accumulo e tiene conto delle variazioni spaziali e temporali della concentrazione.
#### Equazione generale di bilancio di materia (in moli)
Nel caso più generale, il **bilancio di materia** per la specie $i$, in un **volume di controllo macroscopico**, si scrive come: $$\frac{d}{dt} \int_V C_i \, dV = - \int_S \vec{J}_i \cdot \vec{n} \, dS + \int_V R_i \, dV$$dove:
- $\vec{J_{i}}$ è il flusso totale della specie $i$ (convettivo e diffusivo)
- $\vec{n}$ è il versore normale alla superficie di controllo $S$
- $R_{i}$ è il tasso di generazione (positivo o negativo)
- Il termine a sinistra è l'accumulo (variazione nel tempo del contenuto di moli)
- Il primo termine a destra rappresenta il **trasporto netto** attraverso la superficie. 
##### Nota sulla formulazione in massa
Sebbene spesso si lavori con le **moli**, le equazioni di bilancio possono essere espresse anche in termini di **massa**. In tal caso si usano:
- $\rho_{i}$: densità di massa della specie $i$
- $m_{i}$: massa totale della specie nel volume
- E si procede in modo analogo, sostituendo le moli con le masse.
In sintesi:
- Il **termine di generazione** è dato dalla velocità di reazione, da integrare sul volume se non è uniforme;
- Il **termine di accumulo** rappresenta il cambiamento nel tempo della quantità di specie all’interno del volume;
- Questi termini, uniti ai contributi di **ingresso e uscita**, costituiscono l’equazione completa del bilancio di materia.
Nel prossimo passo, si applicherà questa struttura a **modelli reali di trasporto con reazione**, come nel caso del rilascio controllato di farmaci o nella metabolizzazione cellulare.
#### Bilancio di materia: forma generale e interpretazione fisica
Nel bilancio di materia, la **velocità di trasformazione di una specie** chimica (a causa di una reazione) per unità di tempo deve essere uguale alla **differenza** tra:
- la **massa che entra** nel volume di controllo,
- la **massa che esce**,
- e la **massa che si accumula** nel volume stesso.
L’equazione generale di bilancio in forma macroscopica, espressa in massa, si costruisce considerando questi contributi.
#### Calcolo della massa in ingresso e uscita
La **massa della specie in ingresso** si calcola come: $$\dot{m}_{i,\text{in}} = \omega_{i,0} \cdot \dot{m}_{\text{tot,in}}$$Dove:
- $\dot{m}_{i, in}$ è la portata massica della specie $i$ in ingresso
- $\omega_{i, 0}$ è la frazione massica della specie $i$ in ingresso
- $\dot{m}_{tot, in}$ è la portata massica totale in ingresso
Analogamente, per l'uscita: $$\dot{m}_{i,\text{out}} = \omega_{i,1} \cdot \dot{m}_{\text{tot,out}}$$con $\omega_{i, 1}$ frazione massica in uscita.
##### Conversione del termine di generazioni da moli a massa
La **velocità di reazione**, calcolata in moli per unità di tempo tramite la **cinetica chimica**, può essere convertita in **massa** moltiplicando per il **peso molecolare** $M_{i}$: $$R_i^{\text{(mass)}} = R_i^{\text{(mol)}} \cdot M_i$$Dove:
- $R_{i}^{(mol)}$ è il tasso di reazione in moli/s
- $M_{i}$ è il peso molecolare della specie $i$ (g/mol)
##### Conversione del termine di accumulo da moli a massa
Anche il termine di **accumulo**, se inizialmente espresso in moli, può essere convertito in massa: $$\frac{d m_i}{dt} = M_i \cdot \frac{d n_i}{dt}$$Dove:
- $m_{i}$ è la massa della specie $i$
- $n_{i}$ è il numero di moli della specie
#### Formula completa del bilancio di massa
Riassumendo, l’equazione di bilancio per la specie $i$, in **forma generale e macroscopica**, si scrive: $$\frac{d m_i}{dt} = \dot{m}_{i,\text{in}} - \dot{m}_{i,\text{out}} + R_i^{\text{(mass)}}$$oppure, in termini di frazioni massiche: $$\frac{d m_i}{dt} = \omega_{i,0} \cdot \dot{m}_{\text{in}} - \omega_{i,1} \cdot \dot{m}_{\text{out}} + R_i^{\text{(mol)}} \cdot M_i$$Questa è la **forma più generale** e può essere ulteriormente semplificata se si assume che:
- La **densità del fluido è costante**;
- Il **sistema è isocoro** (volume costante);
- Le **portate** sono note.
##### Relazione tra portata massica e volumetrica
Nel caso dei liquidi (o gas con densità costante), la portata massica può essere espressa come: $$\dot{m} = \rho \cdot Q$$Dove:
- $\rho$ è la **densità del fluido**
- $Q$ è la portata volumetrica
Questa relazione può essere utilizzata per esprimere tutti i termini del bilancio in funzione di portate volumetriche.
- Il passaggio dalle **moli alla massa** è fondamentale quando si vogliono confrontare grandezze pratiche (come la massa di una specie trasformata o trasportata).
- La struttura del bilancio resta invariata: ingresso, uscita, accumulo e generazione.
- Nella **fase applicativa**, questi bilanci saranno usati per sviluppare modelli di trasporto **con reazione**, per esempio nei tessuti biologici o nei dispositivi di rilascio controllato di farmaci.
# Lezione 20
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
# Lezione 21
# Modellazione nei fenomeni di trasporto
Spesso, nel contesto professionale, possono emergere domande legate alla distribuzione temporale di una sostanza o di una grandezza fisica all'interno di un sistema. È fondamentale saper rispondere a questi quesiti utilizzando metodi appropriati e informazioni corrette. Per esempio, ci si può chiedere **come varia nel tempo una certa quantità all’interno di un sistema** o **quando un rapporto tra grandezze scende sotto una soglia prefissata**. Si tratta di domande tipiche, specialmente per chi lavora con i dati in ambito scientifico o industriale.
## Esempio: distribuzione di sostanze in piastre di coltura
Un esempio classico riguarda lo studio della diffusione di materia nel tempo all’interno di un contenitore come una piastra di coltura (Petri dish). Questo tipo di sistema è ampiamente utilizzato da medici e biologi per osservare fenomeni cellulari, come la crescita o il metabolismo cellulare. L’approccio comune in questi casi è **modellare la distribuzione della materia come uniforme** su tutta la superficie della piastra, anche se questa semplificazione non è sempre corretta.
In particolare, **la distribuzione dell’ossigeno** può essere non uniforme. Quando una piastra viene posta in un incubatore, si stabilisce un equilibrio tra la concentrazione di ossigeno nella fase gassosa e quella nella fase liquida. Questo equilibrio influenza l’evoluzione temporale della concentrazione di altre specie chimiche.
## Applicazione medica: farmacocinetica e tossicità
Un'applicazione rilevante in ambito medico riguarda la somministrazione di un farmaco. Supponiamo che un farmaco venga iniettato nel paziente e si distribuisca attraverso il sistema circolatorio. Il problema può emergere nel momento in cui **il farmaco genera metaboliti potenzialmente tossici**.
Spesso la tossicità non è dovuta al farmaco in sé, ma ai prodotti della sua degradazione. Supponiamo allora che il farmaco sia soggetto a **due reazioni chimiche**:
1. Una reazione di degradazione del farmaco.
2. Una reazione che porta alla formazione del metabolita tossico.
L’obiettivo sarà allora quello di mantenere **la concentrazione del metabolita il più bassa possibile**, e per farlo è necessario **modellare l’intero processo biochimico**.
### Bilancio di massa: principi generali
Per affrontare il problema, bisogna scrivere **le equazioni di bilancio per ciascuna specie chimica coinvolta** nel processo. Se ci sono $N$ specie, saranno necessarie $N$ equazioni. Ogni equazione terrà conto delle velocità di reazione in cui la specie è coinvolta, sia come reagente che come prodotto.
La velocità con cui una specie viene consumata o prodotta dipende dalla **cinetica di reazione**. Nelle equazioni di bilancio, queste velocità devono essere rappresentate con segno positivo se la specie è un prodotto, e con segno negativo se è un reagente.
### Esempio di equazioni di bilancio
Per una generica specie $A$, la cui concentrazione varia nel tempo a causa di una reazione chimica, l'equazione di bilancio può essere scritta come: $$\frac{dC_{A}}{dt} = -k C_{A}$$Dove:
- $C_{A}$ è la concentrazione della specie $A$
- $k$ è la costante cinetica della reazione
#### Strumenti di simulazione
Per risolvere queste equazioni differenziali, si possono usare diversi strumenti. Anche se non è obbligatorio, è possibile utilizzare **Excel** o software come **Polymath** per l’integrazione numerica. È consigliabile affrontare prima l’esercizio manualmente per comprenderne la logica, e solo successivamente utilizzare strumenti di supporto.
## Reattori ideali: il CSTR
Passando ora ai modelli di reattori ideali, consideriamo il **reattore continuo a flusso perfettamente miscelato** (CSTR). Immaginate un reattore nel quale, attraverso una pompa, viene continuamente immessa materia contenente una certa specie chimica alla concentrazione $C_{in}$, e simultaneamente una quantità equivalente di fluido esce adl sistema, con concentrazione $C_{out}$.
L'ipotesi chiave è che la **concentrazione all'interno del reattore sia uniforme in ogni punto**. In tal caso, la concentrazione all’uscita è uguale a quella all’interno del reattore, cioè: $$C_{out} = C$$In un caso generale, l’equazione di bilancio per una specie $A$ in un CSTR può essere scritta come: $$V \frac{dC_{A}}{dt} = F(C_{A, in} - C_{A}) - r_{A}V$$Dove:
- $V$ è il volume del reattore
- $F$ è la portata volumetrica
- $r_{A}$ è il tasso di reazione per $A$
- $C_{A, in}$ è la concentrazione in ingresso
- $C_{A}$ è la concentrazione nel reattore (e quindi anche in uscita).
### Tipi di miscelazione e implicazioni nel bilancio di materia
Come discusso in precedenza, una buona miscelazione all’interno di un reattore può essere ottenuta attraverso diversi strumenti: agitatori orbitali, miscelatori con ancorotto magnetico, eliche meccaniche, oppure tramite effetti fluidodinamici specifici. L’efficienza della miscelazione ha un impatto diretto sulla stesura dell’equazione di bilancio per una specie chimica che viene alimentata e rimossa in modo continuo dal reattore, e che può inoltre subire reazioni biochimiche o metaboliche al suo interno.
#### Scelta del volume di controllo
Nel momento in cui si deve impostare l’equazione di bilancio, è essenziale scegliere un sistema di riferimento, ovvero il **volume di controllo**. In questo contesto, bisogna tenere presente che **la concentrazione della specie può variare sia nel tempo che nello spazio**, poiché la concentrazione all’ingresso è diversa da quella all’uscita del reattore.
Tuttavia, se la miscelazione è sufficientemente efficiente da garantire una **distribuzione uniforme della materia**, è possibile considerare un volume di controllo coincidente con l’intero volume del liquido nel reattore. In questo caso, le equazioni di bilancio si semplificano notevolmente.
#### Semplificazione dell'equazione di bilancio
Quando le concentrazioni sono spazialmente uniformi, è possibile portare fuori dall’integrale i termini relativi alla concentrazione e alla velocità di reazione. L’equazione di bilancio, nel caso semplificato, assume la seguente forma: $$\frac{dN}{dt} = \dot{n}_{in} - \dot{n}_{out} + rV$$Dove:
- $N$ è il numero di moli della specie nel volume di reazione
- $\dot{n}_{in}$ è la portata molare in ingresso
- $\dot{n}_{out}$ è la portata molare in uscita
- $r$ è il tasso di produzione (o consumo) per unità di volume dovuto alla reazione
- $V$ è il volume del reattore
#### Interpretazione dell'equazione
L’equazione mostra che il **numero di moli** della specie nel reattore varia nel tempo secondo tre contributi:
1. La quantità di specie introdotta nel sistema.
2. La quantità rimossa dal sistema.
3. La quantità generata o consumata a causa di reazioni chimiche o biochimiche.
L’equazione può anche essere riscritta in termini di concentrazione, dato che il numero di moli è uguale al prodotto tra concentrazione e volume: $$N = C \cdot V$$Analogamente, le portate molari in ingresso e in uscita si possono esprimere come: $$\dot{n}_{in} = Q \cdot C_{in}, \quad \dot{n}_{out} = Q \cdot C$$Dove:
- $Q$ è la portata volumetrica
- $C_{in}$ è la concentrazione della specie all'ingresso
- $C$ è la concentrazione della specie all’interno del reattore (uguale a quella in uscita, in ipotesi di perfetta miscelazione).
Sostituendo, otteniamo l’equazione in forma di concentrazione: $$V \frac{dC}{dt} = Q(C_{in} - C) + rV$$
##### Considerazioni sulla densità del fluido
Nel caso di fluidi incomprimibili a densità costante (tipico per fasi liquide), è possibile semplificare ulteriormente l’analisi. In tali condizioni, possiamo **assumere che la portata volumetrica in ingresso sia uguale a quella in uscita**, cioè: $$Q_{in} = Q_{out} = Q$$Questo vale solo se la densità del fluido non cambia, perché la **conservazione della massa** garantisce l’uguaglianza tra **portate massiche**, non tra portate volumetriche.
La portata massica è infatti definita come: $$\dot{m} = \rho \cdot Q$$Pertanto, l'uguaglianza tra portate volumetriche implica anche che la densità sia costante. Questa ipotesi è generalmente valida per la maggior parte delle soluzioni liquide usate in ambito biologico o chimico.
##### Forma finale dell'equazione di bilancio
Sotto le ipotesi di:
- volume del reattore costante,
- densità del fluido costante,
- perfetta miscelazione,
l’equazione finale per la concentrazione della specie assume la forma: $$\frac{dC}{dt} = \frac{Q}{V}(C_{in} - C) + r$$Questa equazione è la base per descrivere l’evoluzione temporale della concentrazione in reattori perfettamente miscelati, ed è largamente utilizzata per progettare sistemi biochimici, farmacocinetici e biotecnologici.
### Tempo di permanenza nel reattore
Nel caso in cui il **volume del reattore sia costante**, è possibile semplificare l'equazione del bilancio portando il volume fuori dal segno di derivata. Dividendo entrambi i membri dell’equazione per il volume del reattore $V$, si ottiene il rapporto tra portata volumetrica $Q$ e volume $V$: $$\frac{Q}{V}$$Dal punto di vista dimensionale, questo rapporto rappresenta: $$\frac{\text{volume}}{\text{tempo}} \cdot \frac{1}{\text{volume}} = \frac{1}{\text{tempo}}$$Quindi, ha le dimensioni del reciproco di un tempo. Si definisce **tempo caratteristico del reattore**, anche detto **tempo di permanenza** $\tau$, ed è dato da: $$\tau = \frac{V}{Q}$$Tale parametro rappresenta il tempo medio che una particella fluida trascorre all’interno del reattore.
### Equazione generale del CSTR
L’equazione del bilancio di materia per un reattore perfettamente miscelato (CSTR) alimentato in continuo e con fluido a **densità costante** si può scrivere come: $$\frac{dC}{dt} = \frac{1}{\tau} (C_{in} - C) + r$$Dove:
- $C$ è la concentrazione della specie all'interno del reattore (e anche in uscita)
- $C_{in}$ è la concentrazione in ingresso
- $r$ è la velocità di reazione (positiva se la specie è prodotta, negativa se consumata)
- $\tau$ è il tempo di permanenza
#### Stato stazionario
Nel caso in cui il sistema abbia raggiunto **lo stato stazionario**, ovvero quando le concentrazioni **non variano più nel tempo**, il termine di accumulo scompare: $$\frac{dC}{dt} = 0$$Pertanto, l’equazione di progetto si riduce a una **relazione algebrica**: $$0 = \frac{1}{\tau}(C_{in} - C) + r \Rightarrow C = C_{in} + \tau(-r)$$L’equazione mostra che la concentrazione all’interno del reattore dipende da:
- la concentrazione in ingresso,
- il tempo di permanenza,
- e la velocità con cui la specie viene trasformata (prodotta o consumata) dalla reazione.
#### Dalla forma differenziale a quella algebrica
Nel reattore **discontinuo ideale**, le proprietà variano nel tempo, portando a equazioni differenziali. Nel **CSTR a regime stazionario**, invece, le proprietà non variano più nel tempo, e la distribuzione è spazialmente uniforme: non servono equazioni differenziali, ma **equazioni algebriche**.
Questo passaggio semplifica significativamente l’analisi del sistema e rappresenta un punto fondamentale nella modellazione dei reattori.
#### Concentrazione uniforme e condizione di uscita
In un CSTR ben miscelato, la concentrazione in uscita è la stessa in **ogni punto del reattore**, per definizione. Se ad esempio la specie di interesse entra con una concentrazione $C_{in} = 5$mol/L e in uscita misuro $C = 3$ mol/L, questa stessa concentrazione si riscontra ovunque all'interno del reattore, grazie alla perfetta miscelazione. 
##### Interpretazione della reazione all'ingresso
La variazione della concentrazione all’interno del reattore è istantanea: appena il fluido entra, assume immediatamente la concentrazione finale, distribuita uniformemente. Questo perché si suppone che il mescolamento avvenga istantaneamente.
Tuttavia, l’andamento della concentrazione dipende dal **segno del termine rrr**:
- Se la specie è **consumata** nella reazione, $r < 0$: la concentrazione decresce.
- Se la specie è **prodotta**, $r > 0$: la concentrazione aumenta.
La **somma algebrica di tutte le velocità di reazione** in cui la specie è coinvolta determina se il bilancio sarà positivo o negativo.
### Relazione molare equivalente
L’equazione può anche essere scritta in termini di moli: $$\frac{dN}{dt} = \dot{n}_{in} - \dot{n}_{out} + rV$$Con:
- $N = C \cdot V$
- $\dot{n}_{in} = Q \cdot C_{in}$
- $\dot{n}_{out} = Q \cdot C$
E quindi la versione finale dell'equazione in moli: $$\frac{d(CV)}{dt} = Q(C_{in} - C) + rV$$La forma finale di queste relazioni permette di calcolare la concentrazione all’interno del reattore conoscendo i parametri operativi e le condizioni di ingresso. Nei casi pratici, queste espressioni vengono utilizzate per la **progettazione e l’ottimizzazione dei processi chimici e biochimici**, specialmente nei sistemi a flusso continuo.
### Esercizio guidato: reazione nel CSTR
Affrontiamo ora un esercizio insieme. Non daremo subito la soluzione: l’obiettivo è sviluppare una **capacità qualitativa di previsione** dei fenomeni. L’esercizio propone una reazione irreversibile in cui **una mole di specie A si trasforma in due moli di B**: $$A \xrightarrow{k} 2B$$La reazione avviene in un **CSTR** (Continuous Stirred Tank Reactor), ovvero un reattore completamente miscelato, dove si assume che la **distribuzione della materia sia omogenea in tutto il volume**.
#### Dati del problema
La reazione è:
- **Irreversibile**
- **Di primo ordine** rispetto alla specie A
Vengono forniti:
- la **costante cinetica** $k$
- il **tempo di permanenza** $\tau$
La domanda è determinare la **concentrazione della specie A nell'effluente del reattore a regime stazionario**.
#### Equazione di progetto: concetto chiave
L’equazione di progetto per un CSTR in condizioni stazionarie è: $$0 = \frac{1}{\tau} (C_{in} - C) - kC$$Questa espressione è fondamentale nei processi chimici. Spesso biologi e medici tendono a concentrarsi su singole variabili (portata, volume, concentrazioni), ma qui è importante capire che ciò che conta è il **prodotto tra tempo di permanenza e velocità di reazione**, cioè: $$\tau\cdot R$$In altre parole, non è rilevante quanto grandi siano separatamente portata, volume o velocità: **finché il loro rapporto mantiene lo stesso valore di** $\tau \cdot k$, la variazione di concentrazione all'interno del reattore sarà la stessa.
#### Calcolo della concentrazione a stato stazionario
La reazione è di decomposizione. L'equazione da risolvere è: $$\frac{1}{\tau}(C_{in} - C) = kC$$Riarrangiamo l'equazione per risolverla rispetto a $C$: $$C_{in} = C(1 + k\tau) \Rightarrow C = \frac{C_{in}}{1 + kr}$$Questa è la **concentrazione della specie A nell’effluente del reattore** a regime stazionario.
#### Analisi temporale: variazione della concentrazione nel tempo
Nel secondo quesito si analizza l’**andamento temporale della concentrazione della specie A**. In questo caso, **non siamo più in condizioni stazionarie**, ma analizziamo il transitorio che si verifica dopo un evento iniziale.
Due scenari sono proposti:
1. **Concentrazione iniziale nulla** nel reattore. A è alimentata solo attraverso il flusso in ingresso.
2. **Presenza iniziale di A** nel volume del reattore.
##### Impostazione generale
All’istante iniziale $t=0$ si inizia ad alimentare il reattore con una corrente a portata $Q$ contenente la specie A a concentrazione $C_{\text{in}}$​. Vogliamo sapere **come varia nel tempo la concentrazione in uscita**.
La **concentrazione nel reattore nel tempo** $C(t)$ può essere descritta dall'equazione differenziale: $$\frac{dC}{dt} = \frac{1}{\tau}(C_{in} - C) - kC$$
##### Caso 1: nessuna A inizialmente
Nel primo caso, la concentrazione iniziale è: $$C(0) = 0$$Il fluido entra e inizia ad accumulare A nel reattore. Con il tempo, la concentrazione crescerà fino a raggiungere il valore stazionario: $$C_{\text{staz}} = \frac{C_{in}}{1 + k\tau}$$
###### Aspettativa qualitativa
Il grafico della concentrazione in uscita nel tempo $C(t)$ sarà una curva crescente che tende asintoticamente al valore stazionario. 
##### Caso 2: a presente inizialmente
Nel secondo caso, si parte da una **concentrazione iniziale maggiore di zero**: $$C(0) = C_{0}>0$$Qui la traiettoria temporale della concentrazione dipenderà dal valore iniziale rispetto a $C_\text{staz}$: 
- Se $C_{0}>C_{\text{staz}}$ la curva sarà **decrescente** nel tempo
- Se $C_{0} < C_{\text{staz}}$ sarà **crescente**
In entrambi i casi, $C(t)$ tenderà a $C_{\text{staz}}$ per $t \to \infty$
##### Interpretazione della variazione
Questa variazione non è dovuta a effetti spaziali (come nei reattori a pistone), ma è legata all’accumulo o alla deplezione della specie chimica all’interno di un volume ben miscelato. Il comportamento del sistema è determinato:
- dalla velocità di ingresso della specie A,
- dalla sua reazione di decomposizione,
- dalla sua uscita dal reattore.
La variazione sarà:
- **un incremento** se A è un prodotto di reazione,
- **un decremento** se A è un reagente.
Nel nostro caso, A è un **reagente**, quindi la **concentrazione nel reattore diminuisce** nel tempo a causa della reazione.
#### Evoluzione temporale della concentrazione: primo caso
Iniziamo con l'analisi qualitativa della variazione della **concentrazione della specie A** all'interno di un reattore CSTR, quando **all'inizio non è presente reagente nel recipiente**.
##### Situazione iniziale
Al tempo $t = 0$, il reattore è vuoto di specie A. Subito dopo si comincia ad alimentare il sistema con una corrente che contiene A a concentrazione $C_{in}$.
##### Qual è la concentrazione della corrente in uscita per $t = 0^+$
La concentrazione dell'uscita sarà inizialmente nulla: $$C_{\text{uscita}} (t = 0^+) = 0$$
##### Come evolve nel tempo
Con il passare del tempo, A comincia ad accumularsi nel reattore: parte viene trasformata dalla reazione, parte esce. Quindi, la concentrazione della corrente in uscita comincia ad **aumentare progressivamente nel tempo**.
La crescita **non è a gradini**: è **continua e asintotica** verso un valore limite, che è la concentrazione stazionaria. Non è una variazione spaziale ma **temporale**, che riflette il processo di riempimento del sistema con reagente.
#### Evoluzione temporale della concentrazione: secondo caso
Passiamo ora al caso opposto: supponiamo che **all’istante iniziale sia già presente reagente** nel reattore, ad esempio con concentrazione iniziale pari a 2mol/L
##### Situazione iniziale
Allora avremo: $$C(0) = 2 \frac{mol}{L}$$e, di conseguenza, anche la concentrazione in uscita sarà inizialmente pari a 2mol/L $$C_{\text{uscita}}(0) = 2$$
###### Come evolve
Dato che stiamo alimentando il sistema con una concentrazione diversa da quella presente nel reattore, il sistema reagirà. Se la concentrazione iniziale è **maggiore** di quella stazionaria, questa comincerà a **decrescere** nel tempo, man mano che il sistema si avvicina al nuovo equilibrio.
#### Entrambi i casi: convergenza allo stato stazionario
In entrambi gli scenari, il sistema evolve verso lo **stesso valore di concentrazione stazionaria**, che abbiamo ricavato risolvendo l'equazione di progetto a regime: $$C_{\text{staz}} = \frac{C_{in}}{1 + k\tau}$$Entrambe le curve, sia quella crescente che quella decrescente, **tendono asintoticamente** verso questo valore. Questa è una conseguenza fondamentale della dinamica del sistema in presenza di **cinetiche lineari**.
#### Significato dello stato stazionario
Lo **stato stazionario** si ottiene **annullando il termine di accumulo** nell'equazione del bilancio. Si tratta della condizione operativa che il reattore raggiunge **dopo un tempo sufficientemente lungo**.
Formalmente: $$\frac{dC}{dt} = 0 \Rightarrow \text{Stato stazionario}$$Ma è importante sottolineare che questa è **un’approssimazione** che rappresenta il comportamento del sistema **per** $t \to \infty$, a condizione che la cinetica del sistema sia lineare. 
##### Cinetiche non lineari: attenzione a soluzioni multiple
Il ragionamento cambia nel caso di **cinetiche non lineari**, ad esempio nel caso di **cinetiche autocatalitiche** o **Michaelis-Menten**. In questi casi, il sistema può **ammettere più soluzioni stazionarie**.
Se risolviamo l’equazione in condizioni stazionarie, otteniamo una **soluzione algebrica unica**, che **non tiene conto delle condizioni iniziali**. Al contrario, la **soluzione transitoria**, descritta da un'equazione differenziale del primo ordine, **dipende necessariamente da una condizione iniziale**: $$\frac{dC}{dt} = \frac{1}{\tau}(C_{in} - C) - kC \quad \text{con }C(0) = C_{0}$$La **vera evoluzione del sistema** si ottiene **risolvendo l’equazione differenziale nel dominio del tempo** e osservando come la concentrazione varia. Il valore a cui si tende per $t \to \infty$ **coincide con la soluzione stazionaria** solo nel caso di **cinetiche lineari**.
Nel caso non lineare, lo **stato finale può dipendere dalla condizione iniziale**, e quindi l’equazione algebrica ricavata dallo stato stazionario **potrebbe non rappresentare correttamente il comportamento reale del sistema**.
##### Dipendenza delle soluzioni dalle condizioni iniziali
Quando la **cinetica di reazione non è lineare**, la soluzione del sistema **dipende fortemente dalla condizione iniziale**. È importante tenere a mente questa osservazione, anche se viene spesso trascurata in ambito biologico. Nei corsi avanzati di reattori, si mostra esplicitamente come questa dipendenza possa condurre a **problemi di instabilità**, che in certi contesti applicativi sono cruciali.
##### Verifica di una soluzione transitoria
Si può verificare ciò integrando un’equazione differenziale che descrive il comportamento transitorio del sistema, nel caso di cinetica del primo ordine. Questa equazione deriva da: $$\frac{dC}{dt} = \frac{1}{\tau}(C_{in} - C) - kC$$Integriamo questa equazione con opportune condizioni iniziali. Se la concentrazione iniziale del reagente è **maggiore dello stato stazionario**, essa **decresce** fino a raggiungere il valore stazionario. Se invece si parte da una concentrazione nulla, essa **aumenta** nel tempo fino allo stesso valore stazionario. Questo comportamento rafforza il concetto di **stato stazionario** come il valore di equilibrio raggiunto per $t \to \infty$
##### Perchè studiare questo tipo di dinamica
Queste nozioni sono essenziali per comprendere ciò che si cela dietro i **modelli compartimentali**, ampiamente utilizzati in **farmacocinetica** e **farmacodinamica**. Quando affronterete questi modelli, vi verranno fornite direttamente le **soluzioni**; tuttavia, conoscere l'origine matematica e fisica di tali soluzioni ne favorisce una comprensione più profonda.
#### Cosa sono i modelli compartimentali
I modelli compartimentali rappresentano il corpo umano come un insieme di **compartimenti interconnessi**, ciascuno dei quali rappresenta un gruppo di tessuti con caratteristiche simili in termini di:
- affinità per un farmaco,
- portata di sangue,
- proprietà fisiologiche.
Questo approccio viene utilizzato per:
- studiare la distribuzione dei farmaci,
- valutare la tossicità,
- ottimizzare le **vie di somministrazione** (orale, nasale, dermica, intravenosa...).
Poiché il corpo umano è un sistema **chiuso**, la distribuzione delle sostanze varia nel **tempo**, ma non può protrarsi all’infinito: prima o poi, ogni sostanza introdotta deve essere metabolizzata, espulsa o immagazzinata.
##### Struttura dei modelli
Nei modelli compartimentali:
- il **compartimento centrale** rappresenta zone fortemente irrorate (come cuore, fegato, reni)
- altri compartimenti periferici si connettono a esso.
In modelli più sofisticati (come quelli per la dialisi), si possono avere fino a **9–10 compartimenti**, per rappresentare il corpo in modo più dettagliato
Tutti i fenomeni nei compartimenti sono descritti mediante **cinetiche del primo ordine**:
- le **reazioni metaboliche** sono proporzionali alla concentrazione del farmaco,
- i **trasporti** tra compartimenti sono modellati come: $$\text{Velocità} = k \cdot C$$
dove $k$ è una costante di trasferimento e $C$ la concentrazione nel compartimento di origine. 
#### Analisi quantitativa nei modelli compartimentali
Dopo aver impostato il modello, si esegue un'**analisi statistica** per studiare l'evoluzione della concentrazione nei diversi compartimenti nel tempo. I **parametri principali** stimati sono:
- $C_{\text{max}}$​: la massima concentrazione raggiunta,
- $t_{\text{max}}$​: il tempo in cui tale concentrazione si verifica,
- **Tempo di emivita**: legato alla costante cinetica di eliminazione,
- **Area sotto la curva (AUC)**: rappresenta l'integrale della concentrazione nel tempo: $$\text{AUC} = \int_{0}^\infty C(t) dt$$
Moltiplicando l’AUC per la **portata ematica** si ottiene la **dose effettiva**: $$\text{Dose} = \text{AUC} \cdot Q$$
#### Modelli a un compartimento
Tra i modelli più semplici troviamo quelli a **un solo compartimento**, dove si assume che la sostanza si **distribuisca istantaneamente e uniformemente**. In questo caso:
- non si rappresenta alcun ingresso esplicito,
- il farmaco si considera somministrato **in bolo**, ovvero come una singola dose istantanea.
Questo tipo di modello è utile per descrivere la farmacocinetica in modo semplificato e fornisce una prima approssimazione del comportamento dinamico del farmaco nel corpo.
##### Concentrazione iniziale e somministrazione in bolo
Quando un farmaco viene somministrato in **bolo**, la **dose totale** introdotta nel corpo viene distribuita all’istante in un certo volume (ad esempio il volume di sangue). La **concentrazione iniziale** della specie chimica nel corpo si ottiene quindi dividendo la dose per il volume: $$C_{0} = \frac{\text{Dose}}{V_{\text{sangue}}}$$In questo tipo di modello, si osserva **una sola freccia in uscita**, che rappresenta la **velocità di eliminazione del farmaco**, descritta tramite **cinetica del primo ordine**.
##### Somministrazione a velocità costante: cinetica di ordine zero
Esiste anche la possibilità che il farmaco venga somministrato in modo **continuo**, a velocità costante. Questo è il caso, ad esempio, di un paziente collegato a una **pompa a siringa** (un dispositivo che dosa il farmaco a tempo regolare). In tal caso, la velocità di somministrazione è una **costante** indicata con: $$\text{Velocità di somministrazione} = k_{A}$$L’eliminazione continua a seguire una **cinetica del primo ordine**, ma l’ingresso è **di ordine zero**.
#### Modello a due compartimenti
Un’estensione più realistica del modello a un compartimento è il **modello a due compartimenti**. Uno dei due compartimenti rappresenta, per esempio, il **volume di plasma**, mentre l’altro può rappresentare i **tessuti periferici** come il tessuto adiposo.
- Il **compartimento centrale** riceve il farmaco in bolo.
- Il farmaco può essere **eliminato** secondo una cinetica del primo ordine, con costante $k_{10}$
- Il farmaco può inoltre **migrare** verso un secondo compartimento con una velocità proporzionale a $k_{12}$ e può **ritornare** al compartimento centrale con velocità proporzionale a $k_{21}$
Le equazioni che regolano questi trasferimenti sono: $$\text{Velocità}_{\text{andata}} = k_{12} \cdot C_{1}, \, \text{Velocità}_{\text{ritorno}} = k_{21} \cdot C_{2}$$dove $C_{1}$ è la concentrazione nel compartimento centrale e $C_{2}$ in quello periferico. 
### Analogia con i reattori ideali
Questi modelli compartimentali **sono analoghi ai reattori ideali** studiati nei fenomeni di trasporto:
- Il compartimento centrale può essere assimilato a un **reattore continuo perfettamente miscelato (CSTR)**.
- Il compartimento periferico può essere visto come un **reattore discontinuo** o un altro CSTR.
Le equazioni di progetto sono le stesse che avete già visto e si basano sul principio del bilancio di materia. Nei modelli compartimentali, però, vengono spesso fornite già in forma di **soluzioni analitiche**, ad esempio: $$C(t) = Ae^{-k_{1}t} + Be^{-k_{2}t}$$I coefficienti $A$ e $B$ dipendono dai **parametri del sistema** e dalle **proprietà del farmaco**.
#### Limita e natura fittizia dei parametri
È fondamentale ricordare che molti parametri utilizzati in farmacocinetica (come le costanti $k$ o i volumi di compartimento) **non hanno necessariamente un significato fisico reale**.
- I **coefficienti $k$** rappresentano costanti empiriche derivate da modelli approssimati.
- Il cosiddetto **volume di distribuzione** può risultare superiore al volume totale del plasma corporeo. Ad esempio: $$V_{d} = \frac{\text{Dose}}{C_{0}}$$Se il plasma ha un volume reale di circa 5 litri, è possibile calcolare volumi apparenti di distribuzione anche superiori a 80 litri. Questo non implica che esista fisicamente un compartimento di tale dimensione, ma piuttosto che **il farmaco è altamente distribuito** nei tessuti.
## Terzo tipo di reattore ideale: il reattore a pistone
Dopo aver analizzato
1. il reattore **discontinuo ideale** (batch),
2. il reattore **continuo perfettamente miscelato** (CSTR),
affrontiamo ora il **terzo tipo di reattore ideale continuo**, ovvero il **reattore a pistone** (o **plug flow reactor**, PFR)
In questo tipo di sistema:
- una portata continua di fluido $Q$ contenente una certa concentrazione iniziale di reagente $C_{\text{in}}$​ viene alimentata in modo costante,
- simultaneamente, una portata di uguale entità esce dal reattore.
### Caratteristiche geometriche e fluidodinamiche
Il reattore a pistone viene tipicamente rappresentato come **un tubo lungo e stretto**, molto diverso dal recipiente agitato usato per il CSTR. Questa geometria sottolinea un’**assenza di miscelazione lungo l’asse del tubo**, mentre la materia è **perfettamente miscelata nelle sezioni trasversali**.
In sintesi:
- **Uniformità su sezioni ortogonali** all’asse del tubo,
- **Assenza di miscelazione** lungo la direzione di scorrimento.
### Variazione monodimensionale
Poiché la miscelazione trasversale è perfetta, mentre quella longitudinale è assente, **le variazioni delle proprietà del sistema (come la concentrazione)** avvengono **solo lungo la direzione longitudinale**, che chiamiamo $z$.
Queste rende il reattore un sistema **monodimensionale**: $$C = C(z)$$Non ci sono variazioni lungo gli altri assi.
#### Regime di moto e profili di velocità
Affinché questo modello sia valido, il fluido deve trovarsi in **regime turbolento**. In un **moto laminare**, infatti, il profilo di velocità è **parabolico**: $$v(r) = v_{\text{max}}\left( 1-\left( \frac{r}{R} \right)^2 \right)$$e le specie si muoverebbero a velocità differenti a seconda della loro posizione radiale. In questo caso, non potremmo applicare il modello a pistone.
In regime **turbolento**, invece, i **vortici radiali** mescolano efficacemente il fluido nelle sezioni trasversali, portando a una **distribuzione uniforme** della concentrazione su ogni sezione.
#### Trasporto per convezione
Nel reattore a pistone, il trasporto di materia avviene **esclusivamente per convezione**. Questo significa che ogni "porzione" del fluido (pacchetto fluido) si muove con una certa velocità lungo $z$, trasportando con sé la specie chimica, senza dispersione longitudinale. 
### Scelta del volume di controllo
Per impostare l’equazione di bilancio di materia, si definisce un **volume di controllo finito** che sfrutti la **simmetria del sistema**.
- Poiché le proprietà variano solo lungo $z$, si sceglie un piccolo tratto lungo questa direzione, di lunghezza $\Delta z$
- Il volume di controllo è dunque un **cilindro sottile** compreso tra due sezioni ortogonali $$\text{Volume} = A(z) \cdot \Delta z$$Dove $A(z)$ è **area della sezione trasversale**, che può eventualmente dipendere da $z$.
### Equazione di bilancio di materia
La scrittura del bilancio di materia segue la struttura classica: $$\text{Accumulo = Ingresso - Uscita + Generazione}$$Nel caso del reattore a pistone, l'equazione differenziale per una specie $A$, in condizioni stazionarie e con velocità costante $v$, è: $$v \frac{dC_{A}}{dz} = -r_{A}$$Dove:
- $C_{A}(z)$ è la concentrazione della specie $A$ lungo l'asse $z$
- $r_{A}$ è la velocità di reazione per $A$
- $v$ è la velocità assiale del fluido (costante)
Se $r_{A}$ dipende da $C_{A}$, l'equazione deve essere integrata numericamente o analiticamente per ottenere il profilo di concentrazione lungo il reattore
Il modello del reattore a pistone rappresenta il **caso opposto** rispetto al CSTR:
- nel **CSTR**, la concentrazione è uniforme ovunque,
- nel **PFR**, la concentrazione **cambia lungo l’asse** ma resta costante su ogni sezione trasversale.
È un modello semplice ma estremamente utile per descrivere flussi reali, specialmente in **reattori tubulari industriali** o **vascolarizzazione in sistemi biologici**.
#### Componenti dell'equazione di bilancio di materia
Nel bilancio di materia per una specie chimica all’interno di un volume di controllo, compaiono i seguenti termini fondamentali:
1. **Termine di accumulo**
2. **Termine di ingresso**
3. **Termine di uscita**
4. **Termine di generazione**
Nel nostro caso, si assume che la velocità di reazione $R_{i}$ sia **positiva**, ovvero che la specie venga **generata**
#### Interpretazione dei termini
##### Accumulo
Rappresenta la variazione temporale del numero di moli nel volume di controllo. Se la concentrazione $C_{i}$ della specie è uniforme all'interno del volume, i l numero di moli si esprime come: $$N_{i} = C_{i} \cdot V$$Quindi il termine di accumulo sarà: $$\frac{d(C_{i}\cdot V)}{dt}$$Se $V$ è costante, si semplifica in: $$V\cdot \frac{dC_{i}}{dt}$$
##### Ingresso
È il prodotto tra la portata volumetrica del fluido e la concentrazione della specie all’ingresso: $$Q \cdot C_{i}(z)$$Dove $z$ rappresenta la posizione della sezione in ingresso
##### Uscita
Allo stesso modo, l'uscita è data da: $$Q \cdot C_{i}(z + \Delta z)$$Dove $\Delta z$ è la lunghezza del volume di controllo lungo l'asse longitudinale del reattore (o tubo)
##### Generazione
Se la specie è distribuita uniformemente nel volume di controllo, il termine di generazione si esprime come: $$R_{i} \cdot V$$Dove $R_{i}$ è la velocità di generazione per unità di volume. 
#### Passaggio al modello differenziale
Per ottenere un modello locale (puntuale), dividiamo entrambi i membri dell’equazione per il volume $V = A \cdot \Delta z$, dove $A$ è l’area della sezione trasversale. In questo modo otteniamo una **forma specifica** dell’equazione, utile per lo studio delle variazioni spaziali e temporali della concentrazione.
##### Differenza tra ingresso e uscita: il flusso netto
La differenza tra la portata in ingresso e in uscita può essere espressa come: $$Q \cdot [C_{i}(z) - C_{i}(z +\Delta z)]$$Dividendo per $\Delta z$ e prendendo il limite per $\Delta z \to 0$, otteniamo una **derivata parziale**: $$-Q \cdot \frac{\partial C_{i}}{\partial z}$$Il segno negativo riflette la **convenzione** secondo la quale ciò che entra è positivo, e ciò che esce è negativo.
### Forma finale dell'equazione di bilancio
L’equazione di bilancio di materia in forma differenziale, per un flusso convettivo unidimensionale, è: $$\frac{\partial C_{i}}{\partial t}+ v \frac{\partial C_{i}}{\partial z} = R_{i}$$Dove:
- $\frac{\partial C_{i}}{\partial t}$ rappresenta l'accumulo temporale
- $v \frac{\partial C_{i}}{\partial z}$ è il **flusso netto convettivo**
- $R_{i}$ è il termine di generazione (o consumo)
#### Significato della derivata spaziale
La derivata spaziale del termine di portata (flusso molare) rappresenta il **flusso netto convettivo** della specie chimica nel punto considerato. Essa deriva dal **limite del rapporto incrementale**, ovvero dalla differenza del flusso tra due sezioni molto vicine, divisa per la distanza tra esse: $$\lim_{ \Delta z \to 0 } \frac{Q\cdot[C(z) - C(z + \Delta z)]}{\Delta z} = -Q \cdot \frac{\partial C}{\partial z}$$Questo procedimento è alla base della formalizzazione differenziale delle equazioni di bilancio.
#### Connessione col trasporto per diffusione
Quando si passerà allo studio del **trasporto diffusivo**, la struttura dell’equazione sarà simile. L’unica differenza sarà la sostituzione del flusso netto convettivo con quello **diffusivo**, secondo la **Legge di Fick**.
Nel caso diffusivo, il termine spaziale sarà: $$-D \cdot \frac{\partial^2 C}{\partial z^2}$$dove $D$ è il coefficiente di diffusione
In questo contesto, la derivata ha **un significato fisico ben preciso**: rappresenta la variazione spaziale o temporale della quantità di sostanza, e fornisce il **flusso netto** in entrata e uscita da un volume infinitesimo. Utilizzare il concetto di derivata consente di modellare sistemi reali in modo continuo, coerente e rigoroso.
#### Volume elementare in un condotto: considerazioni geometriche
Nel caso di un tubo a sezione costante, il **volume elementare** può essere calcolato come: $$dV = A \cdot dz$$dove: 
- $A$ è l'area della sezione trasversale
- $dz$ è un incremento infinitesimo lungo l'asse longitudinale $z$
Questa rappresentazione si basa sull’ipotesi che **la concentrazione e la quantità di moto siano distribuite uniformemente su ogni sezione ortogonale** rispetto all’asse del tubo. Pertanto, l’unica variazione significativa si registra lungo la direzione
##### Sezione trasversale variabile
Se invece il tubo non ha sezione costante, ma **convergente o divergente**, l'area della sezione $A$ diventa una frazione della coordinate longitudinale $z$ $$A = A(z)$$Pertanto, anche il volume elementare varia lungo $z$, diventando: $$dV = A(z) \cdot dz$$Questo tipo di rappresentazione è importante nei casi in cui la geometria del sistema influisce sul trasporto di materia o sull’efficienza di reazione, come nei condotti convergenti-divergenti o nei reattori a geometria variabile.
#### Descrizione analitica della variazione di sezione
L’area della sezione trasversale può essere espressa matematicamente in funzione di $z$. Ad esempio, per un tubo a sezione circolare: $$A(z) = \pi R(z)^2$$Dove $R(z)$ rappresenta il raggio, che può variare con $z$ in base a leggi geometriche determinate da considerazioni trigonometriche (es. in funzione delll'angolo di apertura nel caso di un tubo conico).
#### Connessione con l'equazione di bilancio
L’equazione di bilancio di materia, nel caso di **sezione variabile**, mantiene la stessa forma concettuale. Tuttavia, cambia la dipendenza spaziale del flusso: $$\frac{\partial}{\partial z} (A(z) \cdot J(z))$$Dove $J(z)$ è il **flusso molare** o **portata molare per unità di area**. Questo approccio consente di descrivere con precisione il trasporto attraverso sezioni non uniformi.
#### Caso di tubo a sezione costante
Per semplicità, consideriamo ora il caso di un tubo a **sezione trasversale costante**. In questo caso: 
- $A(z) = A =$ costante
- Il volume elementare è semplicemente $A \cdot dz$
La derivata della portata molare rispetto al **volume elementare** si può quindi trasformare nella derivata rispetto a $z$, grazie alla relazione $dV = A \cdot dz$: $$\frac{d\dot{n}}{dV} = \frac{1}{A} \cdot \frac{d\dot{n}}{dz}$$
##### Stato stazionario: semplificazione del bilancio
Quando il sistema è in **condizioni stazionarie**, le proprietà non variano più nel tempo. Quindi il termine di **accumulo** scompare: $$\frac{\partial C}{\partial t} = 0$$L’equazione di bilancio di materia, in forma generale, è: $$\frac{\partial C}{\partial t} + \frac{\partial}{\partial z}(vC) = R$$Semplificandola a **regime stazionario**, otteniamo: $$\frac{d}{dz}(vC) = R$$Se $v$ è costante, la relazione si riduce a: $$v \cdot \frac{dC}{dz} = R$$Questa è la **forma stazionaria dell’equazione di bilancio per un reattore a pistone**, o in generale per sistemi in cui il trasporto avviene prevalentemente per convezione.
Pertanto, nell'equazione rimangono solo le variazioni spaziali e i termini di generazione (o consumo) dovuti alla reazione chimica. 
##### Analisi dimensionale della formula
Avendo questa formula $$v \cdot \frac{dC}{dz} = R$$Sappiamo che il prodotto $v \cdot C_{i}$ rappresenta il **flusso molare convettivo**. Questo ha come unità dimensionali $$\left[ \frac{mol}{m^2\cdot s} \right]$$Ottenute da: $$\left[ \frac{m}{s} \right] \cdot \left[ \frac{mol}{m^3} \right] = \left[ \frac{mol}{m^2\cdot s} \right]$$
##### Tempo di permanenza nel reattore
Per comprendere meglio il significato fisico dell’equazione, introduciamo il **tempo di permanenza**. Considerando un reattore tubolare con **sezione trasversale costante**, possiamo scrivere:
- **Volume** del reattore (lunghezza $Z$): $$V = A \cdot Z$$
- **Portata volumetrica**: $$Q = A \cdot v$$
Quindi, il **tempo di permanenza** $\tau$ del fluido è: $$\tau = \frac{V}{Q} = \frac{A\cdot Z}{A \cdot v} = \frac{Z}{v}$$
#### Equazione di progetto del reattore a pistone
Utilizzando il tempo di permanenza $\tau = \frac{Z}{v}$, possiamo riscrivere l’equazione differenziale di bilancio in termini del tempo di permanenza: $$\frac{dC}{d\tau} = R(C)$$Questa è **formalmente identica** all’equazione che descrive un **reattore discontinuo ideale (batch reactor)** a densità costante. L’unica differenza è che, nel reattore batch, la variabile indipendente è il **tempo reale**, mentre qui è il **tempo di permanenza** legato alla posizione spaziale lungo il tubo.
##### Equivalenza tra PFR e reattore discontinuo
La somiglianza tra le equazioni dimostra che, per un fluido a densità costante, un **PFR (Plug Flow Reactor)** si comporta esattamente come un **reattore batch**.
- Il **PFR** è chiamato anche **reattore a pistone** perché il fluido scorre in modo ordinato, senza retro-miscelazione.
- La distribuzione della concentrazione è uniforme su ogni sezione trasversale.
- Ogni "pacchetto" di fluido si comporta come se fosse in un reattore batch individuale.
### Forma finale della legge di progetto
Se vogliamo ottenere il **profilo di concentrazione** lungo il reattore, possiamo integrare la forma differenziale a stato stazionario: $$\frac{dC}{dz} = \frac{R(C)}{v}$$
oppure, in termini di tempo di permanenza: $$\frac{dC}{d\tau} = R(C)$$Questa è la **forma canonica** dell’equazione di progetto di un PFR.
### Confronto con altri reattori ideali
Se si confronta questa equazione con quella del **reattore completamente miscelato (CSTR)**, si nota che:
- Nel **CSTR**, si assume concentrazione uniforme in tutto il volume,
- Nel **PFR**, la concentrazione **varia lungo $z$**, ma è uniforme nelle sezioni trasversali.
La differenza principale è nella **distribuzione spaziale** della concentrazione, ma le equazioni assumono **struttura simile**, evidenziando l’importanza del tempo di permanenza e della cinetica.
#### Obiettivo: calcolo del volume del reattore a stato stazionario
Una delle domande fondamentali che si pone nella progettazione di un reattore continuo (come nel caso del **CSTR** o del **PFR**) è la seguente:
> _“Qual è il volume di reattore necessario per ottenere una certa differenza di concentrazione tra ingresso e uscita, dato un flusso di alimentazione specifico?”_

Per rispondere, dobbiamo partire dall’equazione di bilancio di materia e **integrarla**, poiché la forma differenziale da sola non consente di determinare il volume.
#### Forma differenziale dell'equazione
A **stato stazionario**, il bilancio di materia per la specie $i$, in termini di **portata molare** $F_{i}$, è: $$\frac{dF_{i}}{dV} = R_{i}$$Dove:
- $F_{i} = v \cdot C_{i} \cdot A$ è la portata molare
- $R_{i}$ è la velocità di reazione per unità di volume
- $V$ è il volume del reattore
#### Metodo di integrazione: separazione delle variabili
Dato che sia $F_{i}$ che $R_{i}$ **dipendono dalla concentrazione** $C_{i}$, possiamo procedere separando le variabili e integrando: $$\int_{F_{i, in}}^{F_{i, out}} \frac{dF_{i}}{R_{i}(C_{i})} = \int_{0}^V dV$$L’integrale a sinistra rappresenta il cambiamento della portata molare all’interno del reattore in funzione della velocità di reazione. L’integrale a destra è semplicemente il **volume totale** del reattore.
##### Passaggio alla concentrazione
Poiché la portata molare $F_{i}$ è il prodotto tra portata volumetrica $v$ e concentrazione $C_{i}$ $$F_{i} = v \cdot C_{i}$$possiamo sostituire nell'integrale e ottenere: $$\int_{C_{in}}^{C_{out}} v\cdot \frac{dC_{i}}{R_{i}(C_{i})} = V$$Questa è la forma integrale **classica** dell’equazione di progetto per un **reattore tubolare (PFR)** a stato stazionario, sezione costante, densità e portata costante.
#### Esercizio: reazione del primo ordine
Supponiamo ora una **reazione del primo ordine**: $$R_{A} = -k\cdot C_{A}$$In questo caso, l'equazione di progetto diventa: $$\int_{C_{A, in}}^{C_{A, out}} \frac{v\cdot dC_{A}}{-k \cdot C_{A}} = V$$che si integra facilmente: $$V = \frac{v}{k}\ln\left( \frac{C_{A, in}}{C_{A, out}} \right)$$Questa espressione fornisce direttamente il **volume necessario** per ottenere una certa riduzione di concentrazione in un PFR con reazione del primo ordine.
##### Connessione con la velocità di produzione
Il secondo membro dell’equazione differenziale, ovvero $R_{A}$, rappresenta la **velocità di consumo o produzione** della specie $A$. In presenza di reazione del primo ordine: $$R_{A} = -k \cdot C_{A}$$Dove $k$ è la costante cinetica. La **negatività** del termine indica che la specie $A$ è un **reagente**, e quindi viene consumata.
### Soluzione transitoria nel reattore discontinuo: la formula esponenziale
Quando si considera un reattore discontinuo (batch), soggetto a una **cinetica del primo ordine**, la legge di decadimento della concentrazione della specie reagente $A$ nel tempo è: $$C_{A}(t) = C_{A, 0} \cdot e^{-kt}$$Dove:
- $C_{A, 0}$ è la concentrazione iniziale
- $k$ è la costante cinetica della reazione
- $t$ è il tempo. 
Poiché il reattore tubolare ideale (**PFR**, _Plug Flow Reactor_) ha la **stessa equazione di bilancio del reattore discontinuo** a densità costante, è possibile **riutilizzare questa stessa soluzione** per il PFR, a patto di sostituire il tempo $t$ con il **tempo di permanenza** $\tau$: $$C_{A}(\tau) = C_{A, 0} \cdot e^{-kt}$$
#### Reattore CSTR vs. Reattore PFR: quale volume serve
Una domanda chiave è:
> _“A parità di condizioni (stessa cinetica, stessi valori iniziali e finali di concentrazione), quale reattore richiede un volume maggiore per raggiungere una data conversione?”_

Per rispondere, è utile riflettere **sulla velocità di reazione media** all’interno del reattore. Se la reazione è **più veloce mediamente**, allora il volume necessario sarà **più piccolo**.
##### Concentrazione media e velocità di reazione
Poiché la velocità di reazione per una cinetica del primo ordine è: $$r = -kC$$la **velocità media di reazione** dipende dalla **concentrazione media** della specie reagente. Quindi:
- **Nel CSTR**, la concentrazione è costante e pari al valore di uscita $C_{A,\text{out}}$, che è **basso**.
- **Nel PFR**, la concentrazione **decresce gradualmente** lungo il reattore, partendo da $C_{A,\text{in}}$​ fino a $C_{A,\text{out}}$​. La concentrazione media è **più alta**.
> Il PFR ha mediamente una velocità di reazione **più alta** ⇒ **richiede meno volume** per la stessa conversione rispetto al CSTR.
#### Approccio fisico alla progettazione
Questa riflessione evidenzia un punto cruciale:
> La **fisica del processo** guida la matematica.

Il comportamento della concentrazione nei due reattori è qualitativamente differente:
- **Nel CSTR**, la concentrazione cambia istantaneamente da $C_{A,\text{in}}$,in​ a $C_{A,\text{out}}$​, senza transizione intermedia.
- **Nel PFR**, la variazione è **graduale** e descritta da un’esponenziale.
Per questo motivo, anche se l’equazione di progetto ha una forma analoga, il **comportamento reale del sistema cambia** radicalmente.
Le equazioni di progetto che si incontrano nei diversi reattori (batch, CSTR, PFR) hanno **strutture simili** ma richiedono approcci diversi per essere applicate. Per esempio:
- **Nel PFR**, si risolve un'equazione differenziale lungo la lunghezza del reattore.
- **Nel CSTR**, si risolve un’equazione algebrica a stato stazionario.
Per facilitare lo studio, nelle diapositive che saranno fornite, sono presenti **tabelle comparative** tra le equazioni di progetto dei vari reattori.
# Lezione 22
# Concetto di trasporto di materia
Quando si studia un sistema, spesso si considera un gruppo o un compartimento nel quale entra e da cui esce materia in modo continuo. Questo approccio rappresenta l’inizio dell’analisi dei cosiddetti _fenomeni di trasporto_. Si tratta di un punto fondamentale per comprendere come descrivere quantitativamente i meccanismi attraverso cui la materia si muove all'interno di un sistema, sia esso biologico, chimico o fisico.
## Dal centro alla periferia: distribuzione della specie
In molti casi, all’interno del sistema non solo la materia entra ed esce, ma subisce anche una distribuzione interna: sostanze prodotte dal centro vengono trasportate verso la periferia, e viceversa. Questa dinamica può avvenire attraverso vari mezzi, come canali, tessuti o fluidi, e serve a mantenere l’equilibrio tra le diverse regioni del sistema. La sfida è comprendere _come_ e _quanto velocemente_ questi trasporti avvengano.
## Importanza di una motivazione consapevole
Una domanda da porsi è: perché studiare questi fenomeni? Lo si fa perché si è realmente interessati o solo perché è richiesto dal corso? Riflettere su questo può rafforzare la motivazione. Inoltre, trattandosi di un corso a scelta, è ancor più importante trovare un senso personale nello studio, piuttosto che seguirlo passivamente.
### Specie trasportate: esempi concreti
Non si tratta solo di concetti astratti. I fenomeni di trasporto riguardano anche le proteine, il sangue, i farmaci e numerose altre sostanze che l'organismo produce e mobilita. Un esempio pratico è il trasporto di farmaci tramite il sangue, o la diffusione di sostanze attive da un sito di deposito a uno di utilizzo.
### Necessità del calcolo quantitativo
Ci sono casi clinici in cui è fondamentale eseguire calcoli precisi. Pensiamo alla capacità di un paziente di eliminare tossine o anidride carbonica: serve una stima numerica accurata, non un’approssimazione qualitativa. È necessario saper calcolare i flussi e la capacità del corpo di gestire questi processi, ad esempio durante trattamenti di detossificazione.
### Bilanci e variazioni critiche nei compartimenti
Un esempio chiave è il bilancio idrico nei compartimenti del corpo. Supponiamo di avere una variazione del 10% nel volume di un compartimento. Quanto è grave? Questo tipo di squilibrio potrebbe essere critico per il paziente. In precedenza abbiamo parlato del bilancio macroscopico dell’acqua nei diversi compartimenti corporei. Ora ci chiediamo: se uno di questi si modifica del 10%, è sostenibile?
### Applicazioni pratiche: plasmaterapia
La plasmaterapia è un trattamento che illustra bene l'importanza della precisione nei calcoli. Serve a eliminare sostanze tossiche dal sangue attraverso dispositivi medici specifici. È un processo complesso che ha vantaggi e svantaggi, e richiede una buona comprensione della meccanica dei fenomeni di trasporto per poter progettare soluzioni efficaci e sicure.
#### Distribuzione e cinetica delle sostanze
Immaginate di usare un cerotto medicato (patch). Questo dispositivo, di forma generalmente quadrata, ha una struttura composta da un materiale adesivo e un gel contenente un farmaco. Il farmaco attraversa la pelle e raggiunge il circolo sanguigno. La velocità con cui viene rilasciata la sostanza determina la sua concentrazione nel plasma nel tempo.
### Analisi retrospettiva del rilascio del farmaco
Per il medico o il ricercatore, è importante saper risalire alla velocità di rilascio del farmaco in base alla sua concentrazione osservata nel plasma. Questo implica l’uso di modelli cinetici per descrivere l’andamento temporale della concentrazione plasmatica. Tali modelli, anche se semplificati, permettono stime ragionevoli senza dover necessariamente ricorrere a strumenti complessi o calcoli computazionali avanzati.
La concentrazione del farmaco nel sangue in funzione del tempo t può essere descritta con modelli come: $$C(t) = C_{0}e^{-kt}$$Oppure, nei casi di rilascio controllato: $$C(t) = \frac{D}{V}(1 - e^{-kt})$$Dove:
- $C(t)$: concentrazione al tempo $t$
- $C_{0}$: concentrazione iniziale
- $k$: costante di eliminazione o assorbimento
- $D$: dose del farmaco
- $V$: volume di distribuzione
#### Importanza della semplicità nei modelli
Anche se le equazioni complesse potrebbero teoricamente fornire risultati più accurati, nella pratica clinica o sperimentale è spesso meglio utilizzare modelli semplici che si riescono a controllare e interpretare, piuttosto che affidarsi a strumenti che richiedono software avanzati o competenze di simulazione numerica non sempre disponibili.
## Traporto di materia nei fluidi
Uno dei primi concetti fondamentali nel trattare i fenomeni di trasporto è comprendere come la materia venga trasferita tra un sistema e l’ambiente esterno. Quando un fluido attraversa un volume – per esempio un cubo – questo processo può avvenire attraverso diverse superfici: quelle principali, attraverso cui si osserva un _trasporto netto di massa_, e quelle laterali, dove possono avvenire fenomeni più locali.
Il trasporto netto di massa implica che una quantità misurabile di materia attraversa una superficie, mentre in altri casi possono muoversi solo componenti specifici del fluido, come i soluti, senza spostare l’intera massa del fluido.
### Differenza tra trasporto di soluti e trasporto netto di massa
È importante distinguere tra il trasporto di singoli soluti e quello della massa complessiva del fluido. Quando si ha il passaggio di soluti attraverso una membrana o una superficie, non è detto che ci sia un vero _trasporto netto di massa_. In altre parole, la composizione può variare (la concentrazione di una specie cambia), ma la massa totale può rimanere invariata.
Questo tipo di fenomeno è tipico in sistemi biologici, come nei capillari. Spesso si assume che il trasporto netto di massa sia trascurabile, ma questa è solo una prima approssimazione. Infatti, studi più accurati – come quelli basati sul principio di Starling – mostrano che nei capillari avvengono effettivamente flussi netti di massa, determinati da pressioni idrostatiche e osmotiche.
### Flusso di Starling e trasporto attraverso mezzi interstiziali
Il lavoro di Starling ha evidenziato che tra il sangue e i tessuti circostanti si verificano effettivamente dei flussi netti di massa. Questi flussi sono regolati da un equilibrio tra pressione idrostatica e pressione osmotica e saranno trattati in dettaglio quando discuteremo il trasporto attraverso mezzi interstiziali.
In prima approssimazione, però, è spesso utile trascurare questo effetto per semplificare i calcoli, senza però dimenticare che in realtà esso può essere significativo. È fondamentale sapere _come stimare_ l'entità del trasporto netto di massa rispetto al trasporto delle singole specie disciolte.
#### Relazione tra fluido dinamica e trasporto 
Il modo in cui un fluido si muove all'interno di un condotto influenza direttamente la distribuzione delle specie chimiche (soluti) trasportate. Le concentrazioni cambiano nel tempo e nello spazio, soprattutto tra le zone centrali del flusso (bulk) e quelle più vicine alle pareti, dove può avvenire il trasferimento attraverso superfici.
### Dispositivi ideali per lo studio del trasporto: CSTR e PFR
Per comprendere meglio il comportamento del trasporto di materia in sistemi dinamici, si utilizzano due modelli ideali: il **CSTR** (_Continuous Stirred Tank Reactor_) e il **PFR** (_Plug Flow Reactor_).
- Il **CSTR** rappresenta un sistema completamente miscelato. In questo modello, ogni punto del reattore ha la stessa concentrazione della corrente in uscita. Supponendo una reazione del primo ordine: $$A \to \text{Prodotti}$$con una velocità di reazione $r = kC$, il bilancio di massa al regime stazionario è: $$Q(C_{\text{in}} - C_{\text{out}}) = VkC_{\text{out}}$$Dove:
	- $Q$ è la portata volumetrica
	- $V$ il volume del reattore
	- $C_{in}$ e $C_{out}$ sono le concentrazioni in ingresso ed uscita
	- $k$ è la costante cinetica
	Risolvendo, otteniamo: $$C_{out} = \frac{C_{in}}{1 + k\tau}$$con $\tau = \frac{V}{Q}$: il tempo di residenza
- Il **PFR** rappresenta un flusso "a pistone", dove ogni elemento fluido mantiene la sua identità lungo il percorso. In questo caso, l'equazione differenziale che descrive la concentrazione lungo la lunghezza $x$ del reattore è: $$\frac{dC}{dx} = - \frac{kC}{v}$$Dove $v$ è la velocità lineare del fluido. La soluzione per una reazione del primo ordine diventa: $$C(x) = C_{0}e^{-kt/v}$$Oppure, usando il tempo di residenza $\tau = \frac{L}{v}$: $$C_{out} = C_{0}e^{-k\tau}$$
### Differenze chiave tra i due modelli
La differenza tra CSTR e PFR non risiede solo nella geometria, ma soprattutto nel modo in cui la materia si distribuisce e si trasforma all’interno. Nel CSTR, grazie alla completa miscelazione, la concentrazione è omogenea, mentre nel PFR si osserva un gradiente di concentrazione lungo il flusso. Questo ha conseguenze significative sul rendimento e sul design dei dispositivi.
Tutti questi modelli, semplificati ma significativi, ci aiutano a comprendere come fluido dinamica e trasporto interagiscono per determinare la distribuzione delle sostanze. Anche se in certi casi si usano approssimazioni (trascurare il trasporto netto di massa, ad esempio), è importante sapere come e quando applicarle correttamente.
#### Due casi limite: completa miscelazione ed assenza di miscelazione
I due modelli teorici estremi sono:
- **CSTR (Continuous Stirred Tank Reactor)**: miscelazione completa in tutto il volume del reattore.
- **PFR (Plug Flow Reactor)**: totale assenza di miscelazione lungo la direzione del flusso.
Nel **PFR**, si assume che il fluido sia completamente miscelato **solo nella sezione trasversale**, perpendicolare alla direzione del flusso. Questo è giustificato dal fatto che il fluido scorre con moto a pistone, ovvero ogni strato avanza con la stessa velocità, mantenendo costante la concentrazione nella sezione.
Nel **CSTR**, la miscelazione è totale **sia nella sezione trasversale che lungo l’asse longitudinale**. In ogni punto del reattore la concentrazione è uniforme e pari a quella della corrente in uscita.
#### Applicazione al sistema biologico: caso del sangue
Nel corpo umano non è presente un miscelatore meccanico. Tuttavia, una miscelazione efficace può derivare da un’elevata portata di sangue rispetto al diametro dei capillari. Questo favorisce un comportamento più simile a un sistema miscelato, specialmente se i tempi di miscelazione sono brevi rispetto ai tempi delle reazioni chimiche.
#### Confronto tra tempi caratteristici
Per confrontare le dinamiche di trasporto e reazione, si utilizzano i **tempi caratteristici**:
- **Tempo di miscelazione**: indicato con $\tau$, definito come: $$\tau = \frac{V}{Q}$$Dove:
	- $V$ è il volume del reattore
	- $Q$ la portata volumetrica
- **Tempo di reazione**: inversamente proporzionale alla costante cinetica $k$ della reazione del primo ordine: $$r_{A} = -kC_{A} \Rightarrow \tau_{reazione} = \frac{1}{k}$$
Se $\tau_{\text{miscelazione}} \ll \tau_{\text{reazione}}$, possiamo assumere che il sistema sia completamente miscelato, come nel CSTR.
#### Significato della costante cinetica $k$
La costante cinetica $k$ rappresenta la rapidità della reazione. Se $k$ è elevata, la reazione avviene più velocemente, il che implica che una certa quantità di soluto verrà trasformata in meno tempo. Dunque, $k$ è una misura indiretta della velocità del processo: $$r_{A} = -kC_{A} \Rightarrow [k] = s^{-1}$$Più grande è $k$, più breve sarà il tempo necessario per completare la trasformazione di una certa quantità di sostanza.
#### Regola pratica per valutare la miscelazione
In mancanza di un’analisi dinamica dettagliata (ad esempio attraverso la distribuzione dei tempi di residenza), si può applicare una regola pratica: **confrontare i tempi caratteristici**. Se il tempo di miscelazione è molto più breve rispetto a quello della reazione, possiamo ragionevolmente approssimare il sistema come completamente miscelato.
#### Velocità del fluido e distribuzione della concentrazione
In alcuni casi, il solo fatto che un fluido scorra ad alta velocità, ovvero con una portata elevata per unità di volume, fornisce già indicazioni importanti sulla distribuzione della concentrazione delle specie al suo interno. Questo è un punto di partenza utile per comprendere e _confrontare_ diversi comportamenti dinamici in base a un parametro temporale.
#### Confronto tra tempo di reazione e tempo di miscelazione
Quando si analizza un sistema, è fondamentale distinguere tra profili a **stato stazionario** e quelli in **regime transitorio**. Nel secondo caso, la variazione temporale della concentrazione all’interno del sistema (cioè il termine di accumulo) è significativa.
Nel caso del **CSTR** (Continuous Stirred Tank Reactor), si è osservato che, partendo da concentrazioni iniziali diverse, il sistema evolve nel tempo fino a raggiungere uno stato stazionario. La concentrazione si stabilizza, indipendentemente dal valore iniziale, dopo un certo tempo caratteristico.
Questo tempo di evoluzione può essere approssimato. Si assume generalmente che per raggiungere lo stato stazionario siano necessari circa **10 volte** il tempo di residenza, che è: $$\tau = \frac{V}{Q}$$Dove:
- $V$ è il volume del reattore
- $Q$ la portata volumetrica
##### Competizione tra trasporto e reazione
Nel sistema, due fenomeni agiscono in competizione:
1. **Trasporto fisico**, che tende a miscelare il sistema e a distribuire uniformemente il soluto;
2. **Reazione chimica o biochimica**, che consuma il soluto.
Se la reazione è **veloce**, il soluto viene trasformato prima che possa distribuirsi uniformemente. Se invece la reazione è **lenta**, la miscelazione può completarsi prima della trasformazione chimica.
#### Importanza della rappresentazione fisica prima di quella matematica
È fondamentale, nell'approccio a questi sistemi, ragionare prima fisicamente e poi matematicamente. La descrizione matematica, per quanto utile, rimane un’approssimazione della realtà. L’intuizione fisica consente di interpretare correttamente i fenomeni prima di rappresentarli con equazioni.
#### Ipotesi di lavoro: solo trasporto convettivo
Fino a questo punto, abbiamo descritto il trasporto all’interno della **fase fluida** assumendo che il passaggio di materia avvenga esclusivamente tramite **trasporto convettivo**, ossia associato al **trasporto netto di massa**.
Abbiamo considerato un tubo ideale in cui la materia entra e esce attraverso le sezioni terminali (ingresso e uscita), trascurando il contributo delle superfici laterali (le **pareti**) al trasporto.
##### Due meccanismi di trasporto: diffusivo e convettivo
Abbiamo identificato **due meccanismi principali di trasporto**:
1. **Diffusivo**, o molecolare – legato ai gradienti di concentrazione.
2. **Convettivo** – associato al movimento macroscopico del fluido e a un trasporto netto di massa.
Nelle equazioni di bilancio che abbiamo utilizzato per descrivere dispositivi come reattori o scambiatori, abbiamo stimato il flusso di materia solo **attraverso le superfici di ingresso e uscita**, escludendo volutamente ogni contributo diffusivo dalle pareti laterali.
##### Quando il trasporto diffusivo diventa rilevante
Tuttavia, sappiamo che il trasporto attraverso le superfici laterali può avvenire anche tramite **diffusione**. Un esempio tipico è il **trasporto capillare nel sangue**, in cui il flusso convettivo del plasma coesiste con un flusso diffusivo di soluti verso i tessuti circostanti.
In generale, anche se il nostro modello ideale rappresenta il sistema come un tubo, esso può essere
- **stretto e lungo**, 
- **largo e corto**.
La **forma geometrica** non è stata finora vincolata. Quello che cambia è il contributo del **trasporto diffusivo attraverso le pareti** (periferia del sistema), che può risultare non trascurabile a seconda del contesto.
Pertanto, sebbene il modello iniziale abbia semplificato il sistema limitandosi al solo trasporto convettivo, è necessario, in applicazioni reali, estenderlo includendo anche **contributi diffusivi**, soprattutto in sistemi biologici o materiali porosi. Il trasporto può avvenire:
- **dall’esterno verso l’interno** (ingresso di nutrienti o farmaci),
- oppure **dall’interno verso l’ambiente esterno** (eliminazione di metaboliti o tossine).
### Trasporto di soluti senza trasporto netto di massa
Un aspetto interessante nei fenomeni di trasporto riguarda la possibilità che un soluto venga trasferito da una zona a un’altra **senza che vi sia un trasporto netto di massa** del fluido. Questo accade, per esempio, quando il fluido è **stagnante**, ossia privo di movimento macroscopico. In tale condizione, l’unico meccanismo che consente il passaggio del soluto è la **diffusione molecolare**.
#### Esempi reali di trasporto diffusivo
Un caso tipico è quello dell’**ossigeno che penetra dalla superficie di un lago**: il fluido (l’acqua) è stagnante, e l’ossigeno si diffonde attraverso lo strato superficiale. Questo processo può essere fortemente limitato e influenzato da fattori ambientali, come l’inquinamento o la stratificazione delle temperature.
Un altro esempio riguarda i **tessuti biologici** con elevato contenuto d’acqua ma privi di circolazione attiva. Pensiamo, ad esempio, a un frammento di tessuto epiteliale oppure alla parete intestinale, dove il movimento del materiale è lento e il trasporto di alcune sostanze avviene principalmente per diffusione.
Nel caso dell’intestino, ad esempio, il **tempo di permanenza dei materiali** non è istantaneo, ma piuttosto prolungato. In questo intervallo, molecole come nutrienti o farmaci possono attraversare passivamente la parete intestinale, contribuendo al processo di assorbimento.
#### Caso del cerotto transdermico (patch)
Un esempio particolarmente chiaro è il **patch farmacologico**: un dispositivo contenente un principio attivo che, per diffusione, attraversa la pelle e raggiunge il flusso sanguigno.
Se la quantità rilasciata nel tempo è molto piccola rispetto a quella presente nel cerotto, la sua **concentrazione può essere considerata costante**, almeno approssimativamente. Questo caso rappresenta una **fonte ideale**: una sorgente da cui il soluto viene ceduto costantemente, senza che la concentrazione interna vari significativamente.
Analogamente, se nel compartimento ricevente (ad esempio il sangue) il soluto viene rapidamente distribuito ed eliminato, possiamo considerare anche quella zona una **sorgente o un pozzo ideale**, con concentrazione pressoché costante.
### Condizione per la diffusione: gradiente di concentrazione
Perché il **trasporto diffusivo** avvenga, deve esistere una **differenza di concentrazione** tra due regioni. È proprio questo gradiente che costituisce la forza motrice del processo diffusivo, descritto in forma semplificata dalla legge di Fick: $$J = -\mathcal D \frac{dC}{dx}$$Dove:
- $J$ è il flusso di materiale per unità di area
- $\mathcal D$: è il coefficiente di diffusione
- $\frac{dC}{dx}$ è il gradiente di concentrazione 
### Approccio sistematico alla descrizione del trasporto diffusivo
Per descrivere quantitativamente il processo di trasporto diffusivo in un sistema, ci interessano due aspetti:
1. **Il profilo di concentrazione**, ossia come varia la concentrazione del soluto tra la zona di ingresso e quella di uscita;
2. **Il flusso di materia**, ovvero la velocità con cui il soluto si sposta attraverso il mezzo.
Per affrontare il problema in modo ordinato, possiamo assumere alcune **ipotesi semplificative**, la prima delle quali è considerare **costante la sezione trasversale** del sistema, indicata con $A$. Questo rende più agevole l'applicazione delle equazioni del bilancio di massa.
#### Fonti e pozzi ideali: validità dell'approssimazione
L’approssimazione di **fonte o pozzo ideale** non è solo un costrutto teorico, ma si verifica in molti casi pratici, come nei sistemi in cui:
- Il rilascio della sostanza è lento rispetto alla quantità contenuta nella sorgente (es. cerotto),
- Il volume ricevente è sufficientemente grande da mantenere la concentrazione invariata (es. sangue).
In queste situazioni, le condizioni al contorno diventano più semplici da trattare e il problema di diffusione può essere risolto con metodi analitici o semi-analitici.
### Seconda ipotesi approssimativa: distribuzione uniforme su sezioni ortogonali
Un’ulteriore ipotesi semplificativa, molto comune nella modellazione dei fenomeni di trasporto, è assumere che **la concentrazione della specie sia distribuita in modo uniforme su ciascuna sezione ortogonale** all’asse principale del sistema (es. l’asse di un tubo o reattore). Questo consente di semplificare il problema e considerare la variazione della concentrazione **solo lungo una direzione**, che indichiamo con $z$.
#### Scelta del sistema di riferimento e definizione del volume di controllo
Per procedere alla scrittura di un’equazione di bilancio di materia, il primo passo è la scelta di un **sistema di riferimento** coerente con la simmetria del problema. In questo caso, utilizziamo un sistema **monodimensionale lungo l’asse** $z$, posizionando l'origine nella sezione di ingresso del nostro sistema.
Successivamente, si definisce il **volume di controllo**, ovvero il volume entro cui analizziamo gli scambi di materia. Poiché la variazione della concentrazione avviene solo lungo $z$, scegliamo un **cilindro infinitesimo** tra le sezioni $z$ e $z + \Delta z$, ciascuna di area $A$.
#### Bilancio generale di materia
L’equazione di bilancio di materia nella sua forma generale afferma che:
> **La velocità con cui la materia entra nel volume di controllo** è uguale a  
> **la velocità con cui essa esce**, più  
> **la velocità con cui essa viene generata (o consumata) all’interno** del volume.

Espressa matematicamente: $$\text{Ingresso - Uscita + Generazione = Accumulo}$$Nel caso stazionario, il termine di **accumulo** è nullo, quindi otteniamo: $$\text{Ingresso - Uscita + Generazione = 0}$$
#### Espressione dei termini di bilancio
##### Flusso entrante
Il flusso di materia che entra attraverso la sezione a $z$, espresso come **flusso molare** $J(z)$ (numero di moli per unità di tempo e superficie), moltiplicato per area $A(z)$, ci daà la portata molare in ingresso: $$\dot{n}_{in} = J(z) \cdot A(z)$$
##### Flusso uscente
Analogamente, il flusso in uscita dalla sezione a $z + \Delta z$ è : $$\dot{n}_{\text{out}} = J(z + \Delta z) \cdot A(z + \Delta z)$$
##### Termine di generazione della specie
All’interno del volume di controllo, la specie può essere **generata o consumata** da reazioni chimiche, processi biologici o fenomeni di assorbimento. Indichiamo la **velocità di generazione molare per unità di volume** con $R_{j}$. Quindi, il termine totale di generazione (o consumo) nel volume di controllo è: $$R_{j} \cdot A(z) \cdot \Delta z$$Se la specie partecipa a più reazioni, allora $R_{j}$ rappresenta **la somma delle velocità di reazione** relative a tute le reazioni in cui essa è coinvolta.
#### Formula finale del bilancio di materia
Mettendo insieme tutti i termini, l’equazione completa di bilancio stazionario diventa: $$J(z) \cdot A(z) - J(z + \Delta z) \cdot A(z + \Delta z) + R_{j} \cdot A(z) \cdot \Delta z = 0$$Dividendo ora per $\Delta z$ e passando al limite per $\Delta z \to 0$, otteniamo l'equazione differenziale del bilancio di materia lungo $z$: $$\frac{d}{dz}[J(z) \cdot A(z)] + R_{j} = 0$$
##### Osservazioni sulla portata molare
Il prodotto di $J(z) \cdot A(z)$ rappresenta la **portata molare** della specie lungo $z$, cioè il numero di moli che attraversano una sezione per unità di tempo. Scrivere l’equazione in questa forma rende evidente il legame tra il flusso e il bilancio di massa.
Con queste ipotesi e definizioni, abbiamo derivato una forma generale del bilancio di materia in un sistema con geometria semplificata e reazioni interne. Questo schema può essere adattato e specificato ulteriormente per includere effetti diffusivi, convettivi o reattivi, a seconda del sistema fisico o biologico considerato.
#### Velocità di generazione e termine di accumulo
Nel bilancio di materia, la **velocità di generazione** $R_{j}$ rappresenta al quantità di materia (espressa in moli) della specie $J$ che viene **prodotta o consumata** per effetto di reazioni chimiche o altri meccanismi, per **unità di volume e di tempo**. $$R_{j} = \text{velocità netta di generazione della specie j} \quad \left[ \frac{\text{mol}}{\text{m}^3 \cdot s} \right]$$Per ottenere la **quantità totale generata** all'interno del volume di controllo, si moltiplica $R_{j}$ per il volume $V$.
Il **termine di accumulo**, invece, tiene conto della variazione temporale della concentrazione nel volume: $$\text{Accumulo} = \frac{\partial C_{j}}{\partial t} \cdot V$$Dove $C_{j}$ è la concentrazione della specie $j$.
#### Espressione del flusso nei diversi meccanismi
Nel **trasporto convettivo**, il flusso molare $J$ (in $\frac{mol}{m^2 \cdot s}$)è dato dal prodotto tra **velocità del fluido** $v$ e la **concentrazione** $C_{j}$: $$J = v \cdot C_{j}$$Nel **trasporto diffusivo**, si applica la **legge di Fick** (analoga alla legge di Fourier per il calore e alla legge di Newton per la quantità di moto): $$J = - \mathcal D_{j} \frac{\partial C_{j}}{\partial z}$$Dove:
- $\mathcal D_{j}$ è il **coefficiente di diffusione** della specie $j$ nel mezzo considerato
- $\frac{\partial C_{j}}{\partial z}$ è il **gradiente di concentrazione** lungo la direzione $z$.
Il segno negativo indica che il flusso si muove **in direzione opposta** al gradiente di concentrazione.
##### Applicazione del bilancio con diffusione
Supponendo che:
1. La sezione trasversale $A$ sia costante
2. Il flusso sia solo diffusivo
Il **bilancio differenziale di materia** può essere quindi scritto come: $$-\frac{\partial}{\partial z}J(z) + R_{j} + \frac{\partial C_{j}}{\partial t} = 0$$Sostituendo a $J(z)$ la **legge di Fick**, quindi: $J(z) = -\mathcal D_{j} \frac{\partial C_{j}}{\partial z}$, otteniamo: $$\frac{\partial}{\partial z}\left( \mathcal D_{j} \frac{\partial C_{j}}{\partial z}\right) + R_{j} + \frac{\partial C_{j}}{\partial t} = 0$$
###### Caso generale: diffusività dipendente dalla concentrazione
In alcuni materiali, come tessuti biologici o mezzi polimerici, il **coefficiente di diffusione** $\mathcal D_{j}$ non è costante, ma **dipende dalla concentrazione** della specie o dalla presenza di altre sostanze. Un esempio è l’utilizzo del **DMSO (dimetilsolfossido)** come veicolo transdermico per farmaci: il DMSO altera la struttura della pelle aumentando la permeabilità e quindi la **mobilità** delle molecole.
In questi casi, la diffusività non è una costante, ma una funzione: $$D_{j} = D_{j}(C_{j})$$L'equazione qui diventa: $$\frac{\partial}{\partial z}\left( \mathcal D_{j}(C_{j}) \frac{\partial C_{j}}{\partial z}\right) + R_{j} + \frac{\partial C_{j}}{\partial t} = 0$$Questo comporta una maggiore complessità analitica o numerica nella risoluzione.
#### Caso semplificato: diffusività costante
Se invece si assume che $D_{j}$ sia costante (ipotesi comune in prima approssimazione), allora si può portare fuori dalla derivata: $$-D_{j} \frac{\partial^2C_{j}}{\partial z^2} + R_{j} + \frac{\partial C_{j}}{\partial t} = 0$$Questa è la **forma classica dell’equazione di diffusione-reazione**, che descrive l’evoluzione della concentrazione nel tempo e nello spazio per una specie soggetta a diffusione e reazione: $$\frac{\partial C_{j}}{\partial t} = D_{j} \frac{\partial^2 C_{j}}{\partial z^2} - R_{j}$$Il passaggio dalla forma generale a quella semplificata dipende dalla natura del mezzo e dalle condizioni operative. In sistemi biologici complessi o dispositivi farmacologici avanzati, come i cerotti transdermici con veicoli chimici (es. DMSO), occorre tenere conto dell'effetto delle concentrazioni sul coefficiente di diffusione per ottenere un modello realistico.
##### Segno del termine di reazione: produzione o consumo
Nel bilancio di materia, il termine $R_{j}$ che rappresenta la **velocità di reazione** può essere interpretato sia come un **termine di produzione** che come un **termine di eliminazione** della specie $J$. Di conseguenza, il **segno con cui compare nell'equazione cambia**:
- Se $R_{j} > 0$, si ha **produzione** della specie
- Se $R_{j} < 0$, si ha **consumo** della specie
L’interpretazione corretta dipende dal fenomeno fisico in esame e dal verso del bilancio.
##### Equazione di bilancio per trasporto diffusivo
Nel caso in cui la materia entri ed esca dal sistema **esclusivamente per diffusione**, l’equazione di bilancio in una dimensione (lungo l’asse $z$) assume la forma: $$\frac{\partial C_{j}}{\partial t} = D_{j} \frac{\partial^2 C_{j}}{\partial z^2} - R_{j}$$Questa equazione è valida sotto l’ipotesi che il **trasporto convettivo sia trascurabile**, e che il **coefficiente di diffusione** $D_{j}$ sia costante.
##### Interpretazione fisica dei termini
Per comprendere davvero questa equazione, è fondamentale **interpretare i termini fisicamente**, non solo matematicamente:
- Il termine $$\frac{\partial^2C_{j}}{\partial z^2}$$rappresenta la **variazione del gradiente di concentrazione**, ovvero la **variazione del flusso diffusivo** lungo $z$. Questo riflette il fatto che il flusso diffusivo non è uniforme: può cambiare da un punto all'altro. 
- Questo **gradiente del flusso** indica se **più materia entra rispetto a quella che esce**, o viceversa. In altre parole, è una misura del **flusso netto** all’interno del volume considerato.
- Il termine $R_{j}$ ci dice **quanta materia è generata o consumata** nel sistema per unità di volume e tempo.
- Infine, $$\frac{\partial C_{j}}{\partial t}$$è il **termine di accumulo**, cioè la variazione della concentrazione nel tempo.
#### Forma generale dell'equazione di bilancio
La forma completa e fisicamente interpretata dell’equazione di bilancio per trasporto puramente diffusivo, con generazione o consumo della specie, è: $$\underbrace{\frac{\partial C_J}{\partial t}}_{\text{Accumulo}} = \underbrace{D_J \frac{\partial^2 C_J}{\partial z^2}}_{\text{Diffusione}} - \underbrace{R_J}_{\substack{\text{Reazione} \\ \text{o consumo}}}$$Questa è la **Mass Balance Equation** (MBE) per sistemi diffusivi. Ci fornisce un modello quantitativo per prevedere **come evolve la concentrazione** di una specie nel tempo e nello spazio, tenendo conto della **diffusione** e delle **trasformazioni chimiche o biologiche**.
#### Applicazioni: analisi dei profili di concentrazione
Il prossimo passo nell’analisi dei fenomeni di trasporto consiste nell’**analizzare i profili di concentrazione** in dispositivi o sistemi reali. A seconda delle condizioni al contorno (concentrazioni fisse, flussi imposti, simmetrie, ecc.), si otterranno **forme specifiche dei profili** che descrivono l’andamento della concentrazione lungo il sistema.
Questa parte del lavoro consisterà quindi nel **risolvere l’equazione di bilancio** in diversi casi, al fine di comprendere meglio la dinamica della specie $J$ in presenza di diffusione e reazione.
#### Caso particolare: assenza di generazione
Analizziamo ora un caso specifico del bilancio di materia: **assenza di generazione**. In tale contesto, il termine di reazione $R_{j}$ scompare dall'equazione. Il **bilancio di materia** si semplifica, e la variazione del flusso netto è interamente bilanciata dal **termine di accumulo**
L'equazione assume la forma: $$\frac{\partial C_{j}}{\partial t} = D_{j} \frac{\partial^2C_{j}}{\partial z^2}$$Questa è nota come la **seconda legge di Fick**. La **prima legge di Fick**, invece, definisce il **flusso** diffusivo: $$J = - \mathcal D_{j} \frac{\partial C_{j}}{\partial z}$$
##### Caso stazionario senza generazione
Se consideriamo anche un **regime stazionario**, cioè $\frac{\partial C_{j}}{\partial t} = 0$, e nessuna generazione (cioè $R_{j} = 0$), otteniamo una forma ulteriormente semplificata: $$\frac{\partial^2C_{j}}{\partial z^2} = 0$$Si tratta di un’equazione differenziale del secondo ordine, la cui **soluzione generale** è una funzione lineare: $$C_{j}(z) = Az + B$$Dove $A$ e $B$ sono costanti da determinare attraverso le **condizioni al contorno**. 
###### Condizioni al contorno: sorgente e scarico ideali
Per determinare i valori delle costanti $a$ e $b$, è necessario specificare due **condizioni al contorno**, in quanto l'equazione è del secondo ordine. In un sistema con
- **Sorgente ideale** all'ingresso $z = 0$, dove $C_{j}(0) = C_{\text{in}}$
- **Scarico ideale** all'uscita $z = L$, dove $C_{j}(L) = C_{out}$
Si ottiene: $$\begin{cases} C_{J}(0) = C_{in} \\ C_{j}(L) = C_{out} \end{cases}$$Sostituendo nella soluzione generale: $$C_{j}(z) = C_{\text{in}} + \left( \frac{C_{out} - C_{in}}{L} \right)z$$Il profilo della concentrazione è **lineare** lungo il dispositivo.
#### Caso con due strati di diffusione
Supponiamo ora un sistema più complesso, costituito da **due materiali sovrapposti**, ciascuno con un proprio coefficiente di diffusione:
- Primo strato: lunghezza $L_{1}$, diffusività $D_{j1}$
- Secondo strato: lunghezza $L_{2}$, diffusività $D_{j_{2}}$
La soluzione per ogni strato è **linearmente decrescente** (data la forma dell’equazione in regime stazionario senza generazione): $$\begin{cases} C_{j}(z) = a_{1}z + b_{1} \quad \text{per } 0 \leq z \leq L_{1} \\ C_{j}(z) = a_{2}z + b_{2} \quad \text{per } L_{1} \leq z \leq L_{1} + L_{2} \end{cases}$$
##### Condizioni di interfaccia tra i due strati
Alla **superficie di contatto** tra i due materiali (in $z = L_{1}$), devono valere due condizioni:
- **Continuità della concentrazione** $$C_{j}^{(1)}(L_{1}) = C_{j}^{(2)}(L_{1})$$
- **Continuità del flusso**: $$-\mathcal D_{j_{1}} \frac{dC_{j}^{(1)}}{dz} \Bigg|_{z = L_{1}} = - \mathcal D_{j_{2}} \frac{dC_{j}^{(2)}}{dz} \Bigg|_{z = L_{1}}$$
Queste due condizioni permettono di collegare i due profili lineari, assicurando che la **concentrazione** e il **flusso** siano compatibili fisicamente attraverso l’interfaccia.
Il **profilo di concentrazione complessivo** sarà quindi **a tratti lineare**, con una **pendenza diversa in ciascun materiale**, proporzionale alla rispettiva diffusività. Se il secondo materiale è meno permeabile (cioè ha un $\mathcal D_{j}$ più basso), il **gradiente di concentrazione sarà più ripido**.
Questo comportamento è comune in strutture stratificate come:
- Membrane a doppio strato
- Tessuti biologici multilivello
- Barriere cutanee con strati epiteliali e sottocutanei
##### Determinazione del flusso diffusivo nei sistemi stratificati
Consideriamo un sistema composto da **due strati materiali in serie**, con differenti **coefficiente di diffusione**. Il soluto attraversa entrambi gli strati con un **flusso stazionario** e **puramente diffusivo**, in assenza di reazione o accumulo.
###### Espressione del flusso nel primo strato
Nel primo strato, di lunghezza $L_{1}$ e diffusività $D_{j_{1}}$, il flusso $J$ può essere espresso tramite la **prima legge di Fick**: $$J = -D_{j_{1}} \frac{C_{2} - C_{1}}{L_{1}}$$Dove:
- $C_{1}$ è la concentrazione all'inizio dello strato
- $C_{2}$ è la concentrazione al termine dello strato.
###### Espressione del flusso nel secondo strato. 
Nel secondo strato, di lunghezza $L_{2}$ e diffusività $D_{j_{2}}$, si ha: $$J = -\mathcal D_{j_{2}} \frac{C_{3} - C_{2}}{L_{2}}$$Dove $C_{3}$ è la concentrazione finale all'uscita del secondo strato. 
##### Condizioni di continuità del flusso all'interfaccia
Poiché l’interfaccia tra i due strati **non ha volume** (quindi non vi è accumulo) e **non avviene reazione chimica**, si impone la condizione di **continuità del flusso**: $$J_{1} = J_{2} = J_{3}$$Questa uguaglianza permette di legare le concentrazioni $C_{1}, C_{2}, C_{3}$, attraverso il medesimo flusso. 
##### Interpretazione del sistema come resistenze in serie
Possiamo riformulare il problema in **analogia elettrica**, interpretando ogni strato come una **resistenza al trasporto diffusivo**:
- Il flusso $J$ è l'equivalente della **corrente elettrica**
- La **differenza di concentrazione** è l'equivalente del **potenziale elettrico**
- Il **reciproco della diffusività** funge da **resistenza specifica**.
Scrivendo il flusso totale: $$J = \frac{C_{3} - C_{1}}{\frac{L_{1}}{D_{j_{1}}}+ \frac{L_{2}}{D_{j_{2}}}}$$Dove:
- $\frac{L_{1}}{D_{j_{1}}}$ è la resistenza del primo strato
- $\frac{L_{2}}{D_{j_{2}}}$ è la resistenza del secondo strato
##### Analogia con la legge di Ohm
Questa relazione è completamente analoga alla **legge di Ohm** per circuiti in corrente continua: $$I = \frac{\Delta V}{R_{1} + R_{2}}$$Dove $I$ è la corrente, $\Delta V$ la differenza di potenziale e $R$ la resistenza. Nell'analogia per il trasporto di materia: 
- $J$ è il flusso
- $C_{3} - C_{1}$ è la differenza di concentrazione
- $\frac{L}{D}$ è la resistenza al trasporto.
##### Importanza delle proprietà dei materiali all'interfaccia
Se i due materiali hanno **diverse proprietà di solubilità**, cioè il soluto si scioglie in modo differente nei due mezzi, bisogna considerare una **discontinuità nella concentrazione** all’interfaccia. Questo fenomeno si osserva, ad esempio, tra mezzi **idrofilici** e **idrofobici**.
In tal caso, non vale più la condizione $C^{(1)} = C^{(2)}$ all'interfaccia, ma entra in gioco il **coefficiente di ripartizione $K$**: $$C^{(2)} = K \cdot C^{(1)} \quad \text{all'interfaccia}$$Dove:
- $C^{(1)}$: concentrazione nella fase 1
- $C^{(2)}$: concentrazione nella fase 2
- $K$: dipende dalla **solubilità relativa** del soluto nei due materiali. 
Abbiamo ottenuto un modello completo per il trasporto diffusivo in **sistemi multistrato**, sia con condizioni di **continuità** che con **discontinuità** all’interfaccia. La comprensione e l’uso dell’**analogia elettrica** sono strumenti potenti per analizzare e semplificare la modellazione dei flussi di materia.
Per approfondire, è possibile esercitarsi assegnando valori numerici a:
- diffusività,
- lunghezze degli strati,
- concentrazioni ai bordi
e calcolare:
- flussi,
- resistenze,
- profili di concentrazione.
# Lezione 23
# Trasporto attraverso dominio di forma variabile
Riprendendo la scorsa lezione, è stato analizzato un esempio in cui si descriveva il trasporto all’interno di un dominio di forma variabile (ad esempio una sezione circolare o quadrata), in contatto da un lato con una **soluzione ideale** e dall’altro con uno **scarico ideale**. Entrambe le sezioni mantengono **concentrazione costante** del soluto, sia nel tempo che nello spazio:
- La **sezione di ingresso** è caratterizzata da una concentrazione omogenea in ogni punto;
- La **sezione di uscita** mantiene lo stesso comportamento ideale.
Un esempio concreto considerato è stato quello di un **pezzo di tessuto** (es. in una biopsia), oppure di un fluido all’interno di un **tubicino in idrogel**, in cui si vuole descrivere il **trasporto di materia** in termini pratici.
## Profilo di concentrazione in un regime stazionario
Nelle precedenti lezioni è stata introdotta l’equazione di bilancio della materia. In particolare, si è osservato che, in **assenza di reazioni chimiche** e in **regime stazionario**, il profilo di concentrazione assume una **forma lineare**. In simboli: $$\frac{d^2C}{dx^2} = 0 \quad \Rightarrow \quad C(x) = C_{0} + (C_{L} - C_{0}) \frac{x}{L}$$Dove:
- $C(x)$ è la concentrazione lungo la direzione $x$
- $C_{0}$ e $C_{L}$ sono concentrazioni all'estremità del dominio
- $L$ è la lunghezza del dominio di trasporto.
Questo risultato è valido **solo** in condizioni stazionarie e in assenza di fonti o pozzi di massa (cioè senza reazioni chimiche). Questo approccio consente di modellare il comportamento della diffusione semplice in strutture ideali e simmetriche.
## Profilo di concentrazione lineare
Inizialmente, si è osservato che la concentrazione del soluto all'interno del sistema si distribuisce in maniera lineare. Questo significa che il gradiente di concentrazione, in un contesto ideale, decresce in modo costante lungo il percorso del soluto attraverso il mezzo considerato.
### Modello semplificato a due strati di tessuto
Per semplificare l'analisi, si è scelto di studiare il trasporto della materia al di sotto di un _patch_, ovvero un sistema a rilascio controllato a contatto con un tessuto biologico. L'obiettivo era osservare come il soluto si muove attraverso due strati distinti di tessuto.
Questi due strati si differenziano per la loro **struttura fisica**, e di conseguenza, per il loro effetto sulla **mobilità del soluto** (indicato con $J$). La differenza strutturale si traduce in una diversa resistenza al trasporto. Ad esempio, un tessuto come la gengiva, generalmente più idratato, oppone una resistenza inferiore rispetto a un tessuto come il derma, che funge da barriera naturale più rigida.
#### Impostazione dell'asse di riferimento e profilo di concentrazione
Si considera un asse di riferimento parallelo al dispositivo di trasporto, con l’origine posta nella sezione di ingresso del soluto. La sezione di uscita si trova a una distanza $L$ dall'ingresso
Nel caso di un mezzo **omogeneo**, la concentrazione varia linearmente lungo la direzione $z$. Si definisce un profilo di concentrazione tale che al concentrazione alla sezione di ingresso ($z = 0$) sia $C_{1}$, e alla sezione di uscita ($z = L$) sia $C_{2}$. Si osserva quindi che: $$C_{1} > C_{2}$$Il gradiente di concentrazione $\frac{dC}{dz}$, cioè la derivata della concentrazione rispetto alla posizione, risulta **costante**: $$\frac{dC}{dz} = \frac{C_{2} - C_{1}}{L}$$Essendo il profilo lineare, questa pendenza rappresenta l'andamento della concentrazione in ogni punto lungo l'asse. 
#### Calcolo del flusso e legge di Fick
Il **flusso di materia** attraverso una sezione del tessuto viene espresso come: $$J = -D \cdot \frac{dC}{dz}$$Dove:
- $J$ è il flusso molare per unità di superficie
- $D$ è il coefficiente di diffusione del soluto
- $\frac{dC}{dz}$ è il gradiente di concentrazione
Il segno negativo indica che il trasporto avviene nella direzione di decrescente concentrazione.
In questo modello, si è anche ipotizzato che l’**area della sezione trasversale** del canale di trasporto sia **costante** lungo l’intero percorso del soluto. Questa semplificazione consente di trattare il problema come un sistema lineare a geometria fissa.
##### Concetto di portata molare
La **portata molare** (quantità di soluto trasportata per unità di tempo) è proporzionale al flusso $J$ e dell'area $A$ della sezione trasversale: $$\dot{n} = J \cdot A = -D \cdot A \cdot \frac{C_{2}-C_{1}}{L}$$Questo tipo di formulazione è del tutto analogo alla legge di Ohm per i circuiti elettrici, dove il flusso di materia corrisponde alla corrente elettrica, il gradiente di concentrazione rappresenta la differenza di potenziale e l’inverso del coefficiente di diffusione rappresenta una **resistenza al trasporto**.
##### Interpretazione in termini di resistenza
Infine, si può identificare il **trasporto del soluto** come un fenomeno guidato da una forza (differenza di concentrazione) ostacolata da una **resistenza** del mezzo: $$J = \frac{\Delta C}{R}$$Dove:
- $\Delta C = C_{1} - C_{2}$
- $R = \frac{L}{D}$ rappresenta la resistenza al trasporto. 
Questo approccio concettuale permette di estendere il modello anche a sistemi più complessi, come quelli multistrato, semplicemente combinando in serie le resistenze dei singoli strati.
##### Estensione al caso a più strati: resistenze in serie
Quando il soluto attraversa **più strati di tessuto**, ognuno con proprietà diverse, è possibile estendere il modello lineare trattando ogni strato come una **resistenza al trasporto**. Questo approccio consente di utilizzare un'analogia elettrica: ogni strato è assimilabile a una **resistenza in serie**.
Ad esempio, supponiamo che il primo strato (come l'epitelio) sia molto più impermeabile rispetto al secondo (come il connettivo). In tal caso, il primo strato opporrà una maggiore resistenza al passaggio del soluto, rallentando il processo complessivo di diffusione.
La **resistenza totale al trasporto** sarà data dalla somma delle resistenze dei singoli strati: $$R_{\text{totale}} = R_{1} + R_{2} = \frac{L_{1}}{D_{1}} + \frac{L_{2}}{D_{2}}$$Dove:
- $L_{i}$ è lo spessore dell'i-esimo strato
- $D_{i}$ è il coefficiente di diffusione nell'i-esimo strato.
Il flusso molare totale attraverso il sistema multistrato è quindi: $$J = \frac{\Delta C}{R_{\text{totale}}} = \frac{C_{1} - C_{3}}{\frac{L_{1}}{D_{1}} + \frac{L_{2}}{D_{2}}}$$Dove $C_{1}$ è la concentrazione alla superficie d'ingresso e $C_{3}$ quella all'uscita dell'intero sistema. 
#### Profilo di concentrazione nei sistemi stratificati
Il profilo di concentrazione non sarà più una retta unica, ma un **segmento spezzato** con due tratti lineari, ciascuno relativo a uno dei due strati. Questo perché all'interno di ogni strato il profilo resta lineare, ma con **pendenze diverse**, determinate da ciascun coefficiente di diffusione.
Nel primo strato (spessore $L_{1}$): $$\frac{dC}{dz} = \frac{C_{2} - C_{1}}{L_{1}}$$Nel secondo strato (spessore $L_{2}$): $$\frac{dC}{dz} = \frac{C_{3} - C_{2}}{L_{2}}$$Quindi, la **discontinuità del gradiente** di concentrazione tra i due strati è una diretta conseguenza della **discontinuità nelle proprietà diffusionali** dei materiali. Tuttavia, affinché il sistema sia in equilibrio, il flusso deve rimanere **costante** in entrambi gli strati: $$J = -D_{1} \cdot \frac{C_{2} - C_{1}}{L_{1}} = -\frac{D_{2}\cdot(C_{3} - C_{2})}{L_{2}}$$
#### Importanza della geometria e delle condizioni al contorno
L'intero modello assume che:
- la **sezione trasversale** sia costante lungo l’asse $z$
- Le **condizioni al contorno** siano ben definite, ovvero $C_{1}, C_{2}, C_{3}$ siano noti o determinabili da misure sperimentali. 
Queste ipotesi permettono una descrizione analitica accurata del sistema e la previsione del comportamento del soluto.
Questo approccio stratificato fornisce un modello teorico utile per analizzare molti sistemi biologici reali, come il trasporto attraverso la pelle, le mucose o i dispositivi di somministrazione transdermica. In sintesi:
- Il flusso $J$ è guidato da una differenza di concentrazione,
- La resistenza totale è la somma delle resistenze parziali,
- Il profilo di concentrazione assume tratti lineari distinti per ciascun strato,
- Il flusso resta costante in regime stazionario.
#### Resistenza al trasporto: definizione e fattori influenti
La **resistenza al trasporto** di una specie chimica attraverso un mezzo aumenta in due condizioni fondamentali:
1. Quando è maggiore la **lunghezza del tratto** che la specie deve attraversare;
2. Quando sono più **bassi i coefficienti di diffusione** (o mobilità) del soluto nel mezzo attraversato.
In altre parole, maggiore è lo spessore della regione (es. tessuto biologico) e minore è la capacità del soluto di muoversi al suo interno, più difficile sarà il passaggio, e quindi più **ripida** sarà la pendenza nel profilo di concentrazione.
Se, ad esempio, un soluto passa prima attraverso la pelle e poi nella gengiva, poiché quest’ultima è più idratata, ci si aspetta che i suoi **coefficienti di diffusione** siano maggiori. Ciò implica che la **resistenza al trasporto** sarà **minore nella gengiva** e quindi anche la pendenza del profilo di concentrazione sarà **meno accentuata**.
#### Continuità del flusso e discontinuità della concentrazione
Durante il trasporto attraverso due fasi differenti, uno degli aspetti fondamentali è la **continuità del flusso**. Questo significa che, anche se il materiale attraversa zone con proprietà diverse, il **flusso molare** (J) deve rimanere costante in condizioni stazionarie.
Tuttavia, la **concentrazione** può subire un **salto all’interfaccia tra due fasi** differenti. Tale discontinuità non è arbitraria, ma dipende da una proprietà termodinamica ben definita: la **solubilità** del soluto nelle due fasi. $$\begin{gather}
J_{1} = J_{2} \quad \text{(continutà del flusso)} \\ C_{1} \neq C_{2} \quad \text{(possibile salto di concentrazione se le solubilità sono diverse)} \end{gather}$$Se il soluto si trova a passare da una zona altamente idratata (idrofila) ad una più **idrofobica** (come la superficie della pelle), la sua **solubilità sarà inferiore** nella fase idrofobica. Questo può generare un **salto di concentrazione** all'interfaccia.
#### Caso di solubilità uniforme
Nel caso in cui il soluto attraversi due fasi **fortemente idratate**, la **solubilità è praticamente la stessa**. Anche se la mobilità (ovvero il coefficiente di diffusione) può variare, non si osservano salti di concentrazione significativi.
Un esempio utile è il confronto tra due idrogel con lo stesso contenuto d'acqua ma diversa **densità di fibre**. Le fibre rallentano il trasporto del soluto poiché ne allungano il **cammino medio**, ostacolando il movimento.
Fisicamente, è come camminare in un **canneteto** invece che in una **prateria**: nel primo caso ci si muove più lentamente perché occorre deviare continuamente il percorso. Analogamente, un soluto in un tessuto con più fibre impiega più tempo ad attraversarlo, pur essendo la **solubilità identica**.
#### Differenza di solubilità tra fasi: quando si manifesta
Una differenza di **solubilità** si manifesta quando si passa tra due fasi **chimicamente differenti**, come nel caso di:
- una fase idrofoba (es. epidermide),
- una fase idrofila (es. mucosa gengivale).
Questa discontinuità chimica comporta un salto di concentrazione all’interfaccia. Il fenomeno è descritto dalla legge di partizione, secondo cui: $$\frac{C_{1}}{C_{2}} = K$$Dove $K$ è il **coefficiente di ripartizione** (o solubilità relativa) fra le due fasi. 
### Modello di trasporto diffusivo a due strati
Nel caso in cui il trasporto sia **puramente diffusivo** e avvenga attraverso **due fasi diverse**, ma con **solubilità equivalente**, possiamo analizzare il sistema trattando ogni strato come una **resistenza** e descrivendo il trasporto con la **legge di Fick** in forma semplificata.
La forza motrice del trasporto è rappresentata dalla **differenza di concentrazione** tra i due estremi. Tale differenza può essere vista come un’**analogia alla tensione elettrica** che "spinge" il flusso. $$J = \frac{\Delta C}{R_{\text{tot}}}$$Dove:
- $J$ è il flusso di massa (mol/m²·s)
- $\Delta C$ è la differenza di concentrazione tra ingresso ed uscita.
- $R_{\text{tot}}$ è la **resistenza totale al trasporto**, data dalla somma delle resistenze parziali: $$R_{\text{tot}} = \frac{L_{1}}{D_{1}} + \frac{L_{2}}{D_{2}}$$
Ogni tratto del profilo di concentrazione sarà lineare **all’interno di ogni fase**, ma la pendenza cambierà a seconda della resistenza locale.
#### Interpretazione fisica della "caduta" di concentrazione
La differenza di concentrazione tra i due lati di un sistema può essere interpretata come una **“caduta di potenziale”** analoga a quella elettrica: rappresenta il **“prezzo”** che il sistema paga per permettere il passaggio del soluto attraverso una resistenza. 
Maggiore è la **resistenza**, maggiore dovrà essere la **differenza di concentrazione** per mantenere lo stesso flusso. Questo principio richiama la formulazione della **legge di Ohm** adattata al trasporto diffusivo: $$J = \frac{\Delta C}{R}$$Dove:
- $J$ è il flusso 
- $\Delta C$ la forza spingente (differenza di concentrazione)
- $R$ la resistenza opposta dal mezzo. 
##### Resistenza totale al trasporto in un sistema a due fasi
Quando un soluto attraversa due fasi differenti, la **resistenza totale al trasporto** che esso incontra è la somma delle resistenze offerte da ciascuna fase. Indichiamo con $R_{J, 1}$ e $R_{J, 2}$ le resistenze associate rispettivamente alla fase 1 e alla fase 2. Allora, la resistenza totale risulta: $$R_{\text{tot}} = R_{j, 1} + R_{j, 2}$$Ogni contributo può essere calcolato come il rapporto tra lo spessore della fase e il coefficiente di diffusione nella stessa: $$R_{j, 1} = \frac{L_{1}}{D_{1}}, \quad R_{j, 2} = \frac{L_{2}}{D_{2}}$$Dove:
- $L_{1}$, $L_{2}$ sono gli spessori delle due fasi
- $D_{1}$, $D_{2}$ sono i rispettivi coefficienti id diffusione per la specie $J$.
### Generalizzazione al caso con salto di concentrazione
Finora si è considerato il caso in cui il soluto si dissolva nelle due fasi in modo analogo, ovvero con **solubilità identica**, per cui la concentrazione è continua all’interfaccia. Tuttavia, oggi si intende affrontare il caso più generale in cui **la concentrazione presenta un salto all’interfaccia** tra fase 1 e fase 2, dovuto a una diversa solubilità della specie $J$  nelle due fasi.
Questa discontinuità rappresenta una situazione più realistica in molti sistemi biologici e industriali.
#### Forma del profilo di concentrazione
Una domanda cruciale è se la presenza di un salto di concentrazione all’interfaccia modifichi la **forma del profilo di concentrazione** all'interno delle singole fasi.
La risposta è **no**: la forma dell’equazione che descrive la variazione della concentrazione in ciascuna fase resta invariata. Questo perché la **legge di bilancio di materia** che governa il comportamento del sistema non cambia.
#### Derivazione dell'equazione del bilancio di materia
Consideriamo un sistema unidimensionale lungo l’asse $z$, che presenta simmetria rispetto alle altre coordinate spaziali. Si analizza la variazione della concentrazione lungo questo asse usando un **volume di controllo differenziale**, compreso tra due sezioni: una a distanza $z$ e l'altra a $z + \Delta z$. 
In condizioni di:
- **Assenza di reazioni chimiche**
- **regime stazionario** (nessuna variazione nel tempo)
i termini di accumulo e generazione sono nulli. Il bilancio di materia allora impone che il flusso entrante nel volume di controllo sia uguale a quello uscente.
In forma matematica, per il flusso diffusivo $J$, si ottiene: $$\frac{d^2C_{J}}{dz^2} = 0$$Questa è l'equazione differenziale del secondo ordine che descrive il comportamento del sistema in ciascuna fase. 
#### Soluzione del profilo di concentrazione
La soluzione generale dell’equazione differenziale precedente è una retta. Dunque, il **profilo di concentrazione è lineare** in ciascuna fase.
Per la fase 1: $$C_{j}^{(1)}(z) = A_{1}z + B_{1}$$Per la fase 2: $$C_{j}^{(2)}(z) = A_{2}z + B_{2}$$Queste espressioni rappresentano la soluzione generale del profilo in assenza di generazione e in regime stazionario.
##### Condizioni al contorno
Poiché stiamo risolvendo due equazioni differenziali del secondo ordine, abbiamo bisogno di **quattro condizioni al contorno** per determinare le costanti $A_{1}, B_{1}, A_{2}, B_{2}$
Le condizioni tipiche sono:
1. Concentrazione nota all’ingresso della fase 1.
2. Concentrazione nota all’uscita della fase 2.
3. Continuità del **flusso diffusivo** all’interfaccia.
4. Discontinuità della **concentrazione** all’interfaccia (dovuta alla diversa solubilità).
In questo contesto, l’unico aspetto che cambia rispetto al caso trattato in precedenza è proprio la **condizione al contorno all’interfaccia**, in quanto ora bisogna tenere conto del **salto di concentrazione** legato al rapporto di solubilità tra le due fasi.
In sintesi:
- Le equazioni e la forma delle soluzioni restano **identiche**.
- Il profilo di concentrazione in ciascuna fase è **lineare**.
- Cambia solo il **valore della concentrazione all’interfaccia**, che deve essere calcolato tenendo conto del rapporto di distribuzione tra le due fasi.
Il salto all’interfaccia è un’informazione **aggiuntiva**, che completa la descrizione del sistema ma **non altera la natura delle equazioni del trasporto**.
Nel contesto dei fenomeni di trasporto, le **condizioni al contorno** descrivono il comportamento del sistema agli estremi del dominio di interesse, ossia all'ingresso e all'uscita. Esse sono fondamentali per definire univocamente le soluzioni delle equazioni di bilancio, come quella del bilancio di materia.
###### Prima condizione: concentrazione all'ingresso
La prima condizione al contorno si riferisce alla **concentrazione del soluto all'ingresso del sistema**. Supponiamo che la coordinata spaziale lungo il sistema sia $z$, e che l'ingresso corrisponda a $z = 0$. La condizione imposta è: $$C_{1}(0) = C_{0}$$Questo valore rappresenta la concentrazione nota all'ingresso del sistema. 
###### Seconda condizione: continuità della concentrazione all'interfaccia
Consideriamo ora un punto interno al sistema dove si ha il contatto tra due sezioni o due zone distinte, per esempio in $z = L_{1}$. La **seconda condizione al contorno** riguarda l'uguaglianza delle concentrazioni nelle due zone a tale punto di interfaccia: $$C_J^{(1)}(L_1) = C_J^{(2)}(L_1)$$Dove $C_{j}^{(1)}$ e $C_{j}^{(2)}$ sono le concentrazioni della specie $J$ nella sezione 1 e nella sezione 2, rispettivamente, valutate nel punto $z = L_{1}$. 
###### Terza condizione: continuità del flusso
Sempre in corrispondenza dell'interfaccia $z = L_{1}$, si impone la **continuità del flusso di massa**. $$J^{(1)}(L_1) = J^{(2)}(L_1)$$Dove $J^{(i)}$ rappresenta il flusso della specie nella sezione $i$. Ciò garantisce che la quantità di materia che lascia una fase sia uguale a quella che entra nell'altra. 
##### Considerazione sulla solubilità tra fasi diverse
Nel caso in cui il soluto sia presente in **due fasi differenti**, si introduce una **nuova complessità**: la solubilità della specie chimica può variare da una fase all’altra. Questo si verifica, ad esempio, quando un soluto disciolto nella saliva entra in contatto con i tessuti della guancia. In questo caso, la **concentrazione del soluto nel tessuto** non è necessariamente uguale a quella nella saliva, proprio a causa della diversa solubilità.
##### Coefficiente di partizione
Per modellare correttamente questo comportamento, si ipotizza che all’interfaccia tra due fasi sussista **l’equilibrio termodinamico**. Questo porta all’introduzione del **coefficiente di partizione** $K$, definito come: $$K = \frac{C_{\text{fase 1}}}{C_{\text{fase 2}}}$$Dove $C_{\text{fase 1}}$ e $C_{\text{fase 2}}$ sono le concentrazioni del soluto nelle due fasi in contatto. Il coefficiente $K$ descrive quanto il soluto preferisce un fase rispetto l'altra. 
Ad esempio, se si assume come fase di riferimento quella in cui si può misurare facilmente la concentrazione (come la saliva), si può scrivere. $$C_{1} = K \cdot C_{\text{rif}}$$Dove $C_{1}$ è la concentrazione del soluto nella fase interna (come il tessuto), e $C_{\text{rif}}$ quella nella fase di riferimento (la saliva).
##### Condizioni al contorno generali
Nel caso più generale, in presenza di due fasi con solubilità diverse, **le condizioni al contorno devono tener conto della discontinuità di concentrazione** all’interfaccia. Si descrivono quindi con l’ausilio del coefficiente di partizione, sia all’ingresso che all’uscita del sistema. Se all’uscita il soluto passa da una fase 2 a una fase di riferimento, si può scrivere: $$C_2 = K' \cdot C_{\text{rif}}$$Dove $K'$ è il coefficiente di partizione nella sezione di uscita. 
Queste relazioni sono fondamentali per modellare correttamente i fenomeni di trasporto in presenza di discontinuità di fase, come nel caso di processi di diffusione tra fase liquida e tessuto, tra membrana e fluido, ecc.
##### Equilibrio di concentrazione tra due fasi
Nel contesto dei fenomeni di trasporto tra due fasi, quando analizziamo l'interfaccia tra la **fase 1** e la **fase 2**, è importante considerare le concentrazioni che si stabiliscono all’equilibrio. La **concentrazione del soluto nella fase 2** in corrispondenza della **sezione** $N$ è espressa come: $$C_{2, N} = K_{N} \cdot C_{\text{riferimento}}$$Tuttavia, non è possibile scrivere direttamente un ciclo di equilibrio 0 a questo punto, perché le concentrazioni che si stabiliscono non corrispondono a quelle interne effettive. In particolare, la concentrazione che si ha in uscita dall’interfaccia non coincide con quella interna, quindi è errato assumere che l’equilibrio coinvolga direttamente le concentrazioni di riferimento senza mediazione.
Possiamo ipotizzare che vi sia un equilibrio **tra le due zone a cavallo dell’interfaccia**, ma non possiamo affermare che le concentrazioni di equilibrio siano semplicemente pari a quelle delle zone di riferimento. Sarebbe un’approssimazione non corretta, in quanto la concentrazione dipende dalle condizioni reali di trasferimento.
##### Terza condizione al contorno
Nel problema analizzato, la **terza condizione al contorno (boundary condition)** assume un ruolo centrale. Considerando la coordinata spaziale $z$, per $z = 0$, la concentrazione nella fase 1, indicata con $C_{1}$, sarà $$C_{1} = K_{1} \cdot C_{0}$$Questa relazione è derivata dalla quarta condizione, che lega la concentrazione in fase 1 a quella in fase 0 mediante il coefficiente di distribuzione $K_{1}$. Allo stesso modo, alla posizione $z = L$, viene fissata una condizione sulla concentrazione nella fase 2: $$C_{2} = K_{2} \cdot C_{L}$$Dove $C_{L}$ rappresenta la concentrazione imposta nella zona di scarico in equilibrio. 
#### Continuità dei flussi attraverso l'interfaccia
Un'altra condizione fondamentale riguarda la **continuità del flusso di massa** attraverso l’interfaccia. Indichiamo con $J_{z, 1}$ e $J_{z, 2}$ i flussi nella direzione $z$ nelle due fasi.
All'interfaccia, posta alla distanza $L_{1}$, si impone la condizione: $$J_{z1}(L_{1}) = J_{z{2}}(L_{1})$$Questa relazione garantisce la conservazione della massa e costituisce la **terza condizione di bilancio** del sistema.
##### Condizione di equilibrio alla frontiera (BC2)
Per quanto riguarda la seconda condizione al contorno, è necessario un approfondimento. Dobbiamo determinare come si equilibrano le concentrazioni realizzate nel punto di interfaccia. Le concentrazioni del soluto nelle due fasi in corrispondenza dell’interfaccia devono trovarsi in equilibrio secondo le **leggi di distribuzione**. In pratica, il rapporto tra le concentrazioni è legato al coefficiente di partizione tra le fasi.
Questo coefficiente riflette la **capacità del soluto di sciogliersi** in una fase rispetto all’altra. Per evitare di entrare nel dettaglio dei meccanismi di solubilizzazione, si assume un approccio semplificato: tutte le concentrazioni vengono riferite a una **fase di riferimento**.
Questa semplificazione consente di trattare le condizioni al contorno in modo uniforme. Se la fase di riferimento coincide con quella presente nel **serbatoio di alimentazione** o nel **serbatoio di scarico**, la condizione al contorno sarà più semplice, perché in quel caso non vi è differenza di solubilità e le concentrazioni risultano uguali: $$C_{\text{fase 1}} = C_{\text{fase 2}}$$
#### Condizione teorica di concentrazione all'interfaccia
Per descrivere con precisione il comportamento del soluto all’interfaccia, si introduce una **concentrazione teorica** $C_{M}$ che rappresenta la concentrazione del soluto qualora si sciogliesse **esattamente nella stessa fase** del serbatoio. Si assume quindi: $$C_{M} = \frac{C_{1}(L_{1})}{K_{1}} = \frac{C_{2}(L_{1})}{K_{2}}$$In queste equazioni:
- $C_{1}(L_{1})$ è la concentrazione nella fase 1 in corrispondenza dell'interfaccia
- $C_{2}(L_{1})$ è la concentrazione nella fase 2 in corrispondenza dell'interfaccia
- $K_{1}$ e $K_{2}$ sono i coefficienti di ripartizione tra soluto e rispettive fasi.
Imponendo l’uguaglianza tra le due espressioni di $C_{M}$, si ottiene la **boundary condition 2** (BC2): $$\frac{C_{1}(L_{1})}{K_{1}} = \frac{C_{2}(L_{2})}{K_{2}}$$Questa equazione consente di determinare una concentrazione incognita conoscendone una e i coefficienti di partizione. È un passaggio chiave nell’analisi dei sistemi bifasici con trasporto di massa.
##### Importanza della condizione di equilibrio interfacciale
Questo passaggio è uno dei più complessi da comprendere, in quanto richiede una piena consapevolezza del significato fisico del coefficiente di partizione. Esso rappresenta la tendenza del soluto a distribuirsi tra le due fasi a contatto all’interfaccia.
Se ci fossero dubbi su questa formulazione o sul suo significato, è opportuno soffermarsi e approfondire il concetto, poiché costituisce una base fondamentale per lo studio dei fenomeni di trasporto interfasici.
##### Determinazione delle costanti nei profili di concentrazione
Una volta definite le **quattro condizioni al contorno**, possiamo procedere con la **risoluzione completa del problema**. Ma perché proprio quattro? Perché dobbiamo determinare **quattro costanti ignote**:
- $A_{1}, B_{1}$: costanti nel profilo di concentrazione nella fase 1
- $A_{2}, B_{2}$: costanti del profilo nella fase 2. 
Le equazioni generali che descrivono l’andamento della concentrazione in ciascuna fase dipendono da queste costanti, e per identificarne i valori abbiamo bisogno di un sistema completo di quattro equazioni — appunto, le quattro condizioni al contorno.
##### Applicazione delle condizioni e risoluzione del sistema
Applicando le condizioni ai profili di concentrazione scritti in forma generica, è possibile risolvere il sistema tramite **sostituzione diretta**. Ciò consente di stimare i valori delle grandezze $A_{1}, B_{1}, A_{2}, B_{2}$, completando così l'analisi matematica del sistema.
Questa formulazione ci permette di **evitare la stima di un ulteriore coefficiente di partizione** tra la fase 1 e la fase 2, che altrimenti aggiungerebbe complessità al modello. Si tratta quindi di una scelta funzionale anche per **semplificare** l’analisi e migliorare la **gestione computazionale del problema**.
#### Profili di concentrazione e condizioni al contorno
Abbiamo osservato che, in molti problemi di trasporto, la **forma dei profili di concentrazione** rimane invariata, anche nel caso in cui si introducano delle riserve o modifiche strutturali. In particolare, ciò che può cambiare sono le **condizioni al contorno**: sebbene il loro numero resti costante, le espressioni possono essere modificate in base al sistema fisico considerato.
Nel contesto dello studio del trasporto tra due fasi, le due **domande chiave** che ci poniamo sono:
1. Qual è l’andamento dei profili di concentrazione?
2. Come si calcolano i flussi del soluto?
##### Determinazione dei flussi senza espressioni analitiche complesse
Per stimare i **flussi di materia** non è sempre necessario ricavare un’espressione analitica completa dei profili di concentrazione. Quando questi profili sono **lineari**, possiamo affermare che la derivata della concentrazione (ossia il **gradiente**) è costante e può essere stimata direttamente conoscendo le **concentrazioni alle estremità** delle fasi.
##### Continuità dei flussi tra due fasi
Alla **interfaccia tra due fasi**, imponiamo la **continuità del flusso** di materia. In regime **stazionario**, il flusso di soluto deve essere lo stesso in entrambe le fasi. Questo principio è analogo a quanto si studia nell’ambito dell’elettricità, quando si analizza il passaggio di corrente in un circuito con **resistenze in serie**: la corrente è identica in ogni tratto, ma cambia la **differenza di potenziale** a seconda della resistenza.
Allo stesso modo, nei fenomeni di trasporto, il **flusso resta costante** ma varia il **gradiente di concentrazione**, che rappresenta la “resistenza” al trasporto.
##### Flusso diffusivo: applicazione della legge di Fick
Nel caso in cui il trasporto avvenga per **diffusione semplice**, il flusso è descritto dalla **prima legge di Fick**: $$J = -D \frac{dC}{dz}$$Dove:
- $J$ è il flusso di massa
- $D$ è il **coefficiente di diffusione** del soluto nella fase considerata
- $\frac{dC}{dz}$ è il **gradiente di concentrazione** lungo la direzione $z$.
Poiché in molte applicazioni il profilo di concentrazione è **lineare**, possiamo stimare il gradiente come rapporto tra la differenza di concentrazione alle estremità della fase e la lunghezza della fase: $$J = -D \cdot \frac{C_{in}-C_{out}}{L}$$Dove:
- $C_{in}$: concentrazione all'ingresso della fase
- $C_{out}$: concentrazione all'uscita.
- $L$: lunghezza della fase
##### Flusso nella fase I: stima tramite condizione ai bordi
Consideriamo ora la fase I. Il flusso nella fase I si scrive come: $$J_{1} = -D_{1}\cdot\frac{(C_{1}(0) - C_{1}(L_{1}))}{L_{1}}$$Per rendere l’espressione più generale e facilmente misurabile, le concentrazioni sono espresse con riferimento alle condizioni nei **serbatoi di ingresso e uscita** (alimentazione e scarico), ovvero nei punti in cui la concentrazione del soluto può essere effettivamente determinata.
In particolare:
- La concentrazione **all'ingresso della fase I**, $C_{1}(0)$, può essere scritta come: $$C_{1}(0) = K_{1} \cdot C_{0}$$Dove $C_{0}$ è la concentrazione del soluto nel serbatoio di alimentazione e $K_{1}$ è il coefficiente di partizione tra il serbatoio e la fase I
- La concentrazione **all'interfaccia tra fase I e fase II**, $C_{1}(L_{1})$, si scrive: $$C_{1}(L_{1}) = K_{1} \cdot C_{N}$$Dove $C_{N}$ è la concentrazione del soluto nel serbatoio d'uscita (dove il soluto è disciolto nel liquido della fase II). 
  Pertanto, il **flusso nella fase I** può essere riscritto come: $$J_{1} = -K_{1}\cdot D_{1}\cdot \frac{C_{0}-C_{N}}{L_{1}}$$
##### Generalizzazione del flusso attraverso le due fasi
Un'espressione analoga si può scrivere per il **flusso nella fase II**, mantenendo il principio che **il flusso deve essere identico** per entrambe le fasi in regime stazionario.
Questa formulazione ci consente di ottenere un’espressione unica del flusso riferita alla **caduta totale di concentrazione** che si verifica tra l’ingresso e l’uscita del sistema, a prescindere dai dettagli interni delle due fasi.
L’intero ragionamento permette di esprimere il flusso in funzione di:
- **Dati misurabili** (concentrazioni nei serbatoi),
- **Proprietà fisiche del sistema** (coefficiente di diffusione e coefficienti di partizione),
- **Geometria del sistema** (lunghezze delle fasi).
Questa semplificazione è cruciale per l’analisi e la progettazione di sistemi in cui il soluto attraversa più fasi, come nei processi di estrazione, assorbimento o scambio ionico.
#### Analogia con legge di Ohm nei fenomeni di trasporto
Per comprendere meglio i fenomeni di trasporto, è utile riscrivere le equazioni che descrivono il flusso in un sistema multistrato facendo un’analogia con la legge di Ohm. In questa visione, la **forza spingente** che promuove un flusso $J_{x}$ o $J_{z}$ (a seconda della direzione considerata) può essere associata a una **differenza di potenziale**, mentre la resistenza al trasporto rappresenta l’opposizione al passaggio della specie.
Si può dunque affermare che la **resistenza totale al trasporto** si comporta come il reciproco di una **conducibilità**. Questo permette di sommare le resistenze parziali come si fa per le resistenze elettriche poste in serie. In simboli: $$J = \frac{\Delta C}{R_{\text{totale}}}$$Dove:
- $\Delta C$ è la differenza di concentrazione (forza spingente)
- $J$ è il flusso
- $R_{\text{totale}}$ è la somma delle resistenze parziali al trasporto
##### Identificazione delle resistenze nelle diverse fasi. 
È fondamentale comprendere che la **resistenza** di ciascuna fase è data dal rapporto tra la lunghezza della fase ($\Delta x$) e il coefficiente di diffusione ($D$) all'interno della stessa: $$R = \frac{\Delta x}{D}$$Nel caso in cui le due fasi coinvolte nel trasporto non abbiano la stessa solubilità per la specie in esame, il coefficiente di diffusione deve essere corretto tenendo conto del **coefficiente di partizione** $K$ della specie tra le due fasi. Pertanto, la resistenza per una fase di modifica in: $$R = \frac{\Delta x}{KD}$$Dove $K$ tiene conto della solubilità differente dlela specie trassportata nella fase di riferimento. 
Conoscendo i valori di $\Delta x, D, K$ per ciascuna fase, si può calcolare la resistenza totale del sistema come: $$R_{\text{totale}} = \sum_{i = 1}^2 \frac{\Delta x_{i}}{K_{i}D_{i}}$$Con questa informazione e conoscendo la differenza di concentrazione, è possibile determinare il flusso. 
##### Costruzione dei profili di concentrazione
Per determinare i profili di concentrazione all’interno delle diverse fasi, si parte dal presupposto che, in regime stazionario e in assenza di reazioni chimiche, la concentrazione varia linearmente lungo ciascuna fase. Il profilo generico può essere espresso nella forma: $$C_{i}(x) = A_{i}x + B_{i}$$dove $C_{i}(x)$ rappresenta al concentrazione della specie nella fase $i$ in funzione della distanza $x_{i}$ e $A_{i}, B_{i}$ sono costanti da determinare. 
Poiché ci sono due fasi, occorrerà determinare quattro costanti: $A_{1}, B_{1}$ per la fase 1 e $A_{2}, B_{2}$ per la fase 2. Queste costanti si determinano risolvendo un sistema di **quattro equazioni in quattro incognite**, ottenuto imponendo le **condizioni al contorno**.
##### Condizioni al contorno: determinazione delle costanti
Le condizioni al contorno specificano il valore della concentrazione alle interfacce del sistema. La **prima condizione al contorno** assegna il valore della concentrazione alla sezione d’ingresso del sistema, ovvero all’interfaccia tra il fluido del serbatoio ideale di alimentazione e la fase 1. Indichiamo la concentrazione nel serbatoio con $C_{0}$, mentre quella nella fase 1 al punto $x = 0$ con $C_{1}(0)$
Supponendo un profilo lineare nella fase 1: $$C_{1}(x) = A_{1}x + B_{1}$$valutando a $x = 0$: $$C_{1}(0) = B_{1} = K_{1}C_{0}$$otteniamo quindi: $$B_{1} = K_{1}C_{0}$$Questa espressione fornisce il valore di una delle quattro costanti. Le altre tre si determinano analogamente, imponendo le ulteriori condizioni al contorno (ad esempio, continuità della concentrazione all'interfaccia tra le fasi e uguaglianza dei flussi).
##### Condizione al contorno 2: concentrazione all'interfaccia
La **seconda condizione al contorno** assegna il **valore della concentrazione all'interfaccia**, ovvero nella sezione terminale della **fase 2**, nel punto di contatto con il **serbatoio di scambio**.
Questa condizione impone che la **concentrazione nella fase 2**, alla distanza $L$ dall'ingresso, sia pari a: $$C_{2}(x = L) = K_{2} \cdot C_{L}$$Dove:
- $C_{L}$ è la concentrazione nel serbatoio di scambio
- $K_{2}$ è il **coefficiente di partizione** relativo alla fase 2. 
Ora, consideriamo l'espressione generale della concentrazione $C_{2}(x)$ lungo la fase 2: $$C_{2}(x) = A_{2}x + B_{2}$$Valutandola al punto $x = L$, otteniamo: $$C_{2}(L) = A_{2}L + B_{2}$$Imponendo la condizione al contorno: $$A_{2}L + B_{2} = K_{2}C_{L}$$Da questa relazione si ottiene **un'equazione utile** per determinare le costanti $A_{2}$ e $B_{2}$ ma non è ancora sufficiente per calcolarle entrmabe: abbiamo bisogno di ulteriori condizioni. 
#### Condizioni al contorno 3 (BC3): continuità delle concentrazioni
La **terza condizione al contorno** impone la **continuità delle concentrazioni** riferite alle fasi acquose. In particolare, afferma che le concentrazioni della specie nelle due fasi all’interfaccia sono uguali, tenendo conto dei rispettivi coefficienti di partizione: $$\frac{C_{1}(L_{1})}{K_{1}} = \frac{C_{2}(L_{1})}{K_{2}}$$Dove:
- $L_{1}$ è la distanza finale dalla fase 1, coincidente con l'inizio della fase 2. 
- $C_{1}(x) = A_{1}x + B_{1}$, concentrazione in fase 1
- $C_{2}(x) = A_{2}x + B_{2}$: concentrazione in fase 2
Sostituendo i valori per $x = L_{1}$: $$\frac{A_{1}L_{1} + B_{1}}{K_{1}} = \frac{A_{2}L_{1} + B_{2}}{K_{2}}$$Questa equazione rappresenta un secondo vincolo utile per la determinazione dei coefficienti $A_{1}, B_{1}, A_{2}, B_{2}$
##### Condizione al contorno 4: continuità del flusso
La **quarta condizione** riguarda l’**eguaglianza dei flussi** tra le due fasi all’interfaccia. Cosa significa?
Il **flusso diffusivo** nella fase 1 in prossimità dell’interfaccia deve essere uguale a quello nella fase 2. Il flusso diffusivo $J$ è descritto dalla **legge di Fick**: $$J = -D \frac{dC}{dx}$$ dove $D$ è il **coefficiente di diffusione** della specie nella fase considerata. 
Nel punto $x = L_{1}$, il flusso nella fase 1 è: $$J_{1} = -D_{1} \frac{dC_{1}}{dx} \Bigg |_{x = L_{1}}$$Poichè $C_{1}(x) = A_{1}x + B_{1}$, la derivata è semplicemente: $$\frac{dC_{1}}{dx} = A_{1} \quad \Rightarrow \quad J_{1} = -D_{1}A_{1}$$Analogamente, per la fase 2: $$J_{2} = -D_{2}A_{2}$$Imponendo l'uguaglianza dei flussi: $$D_{1} A_{1} = D_{2} A_{2}$$Questa rappresenta la **terza equazione** utile a determinare i coefficienti delle concentrazioni nelle due fasi.
#### Determinazione del profilo di concentrazione
Con le tre equazioni ottenute dalle condizioni al contorno (valore finale in fase 2, continuità delle concentrazioni, continuità del flusso), è ora possibile risolvere un **sistema lineare** per determinare $A_{1}, B_{1}, A_{2}, B_{2}$. Questo approccio è del tutto analogo al metodo di **sostituzione** appreso in algebra: si risolvono le equazioni simultaneamente sostituendo un’espressione nell’altra fino a ottenere i valori delle incognite.
#### Calcolo del flusso
Una volta noto il profilo di concentrazione, è possibile determinare il **flusso totale** calcolandolo in **una qualsiasi delle due fasi**, dato che è lo stesso. In generale: $$J = -D_{1} \frac{dC_{1}}{dx} = -D_{1} A_{1}$$oppure: $$J = -D_{2} A_{2}$$Verificare che il flusso ottenuto sia coerente da entrambi i lati è un buon controllo di correttezza.
#### Coefficiente di diffusione
Fino a questo punto, abbiamo trattato il **coefficiente di diffusione** $D$, detto anche **diffusività**, come una **costante di proporzionalità** che lega il flusso alla pendenza della concentrazione secondo la legge di Fick.
Tale coefficiente ha **dimensioni fisiche** fondamentali. Considerando: $$J = -D \frac{dC}{dx}$$Dove:
- $J$ ha dimensioni di quantità per unità di superficie e tempo: $\left[ \frac{mol}{m^2\cdot s} \right]$
- $\frac{dC}{dx}$ ha dimensioni: $\left[ \frac{mol}{m^4} \right]$
Da cui segue che il **coefficiente di diffusione** $D$ ha dimensioni: $$[D] = \left[ \frac{m^2}{s} \right]$$Queste dimensioni indicano che la diffusività misura la **velocità con cui una sostanza si diffonde nello spazio**. È quindi fondamentale nei problemi di trasporto di massa in sistemi bifasici o interfacciali.
#### Flusso di massa e sue dimensioni
Quando ci interroghiamo su cosa sia il **flusso di massa**, è fondamentale comprenderne la natura fisica e le dimensioni. Il flusso rappresenta una **grandezza intensiva**, ovvero una portata riferita a una superficie. Più precisamente, si tratta della quantità di massa (o moli, o volume) che attraversa una data sezione per unità di tempo e superficie.
Per esempio, il **flusso volumetrico** è definito come: $$\text{Flusso volumetrico} = \frac{Q}{A}$$Dove $Q$ è la portata volumica (in $\frac{m^3}{s}$) e $A$ è al superficie. di conseguenza, le sue dimensioni sono $\frac{m}{s}$cioè una **velocità**.
#### Flusso di materia: caso particolare
Il **flusso di materia** (o **flusso molare**) è spesso trattato in maniera analoga. Si definisce come: $$J = \frac{\dot{n}}{A}$$Dove $\dot{n}$ è la **portata molare** (mol/s) e $A$ è sempre la superficie. Le dimensioni sono dunque $$\left[ \frac{mol}{m^2 \cdot s} \right]$$Questa espressione è utile per quantificare quanto materiale in moli attraversa una superficie per unità di tempo. È cruciale nei processi in cui il trasporto non avviene solo per **convezione**, ma anche per **diffusione**.
#### Coefficiente di diffusione e sue dimensioni
Il passaggio da un sistema dominato dalla convezione a uno dove domina la diffusione comporta la comparsa di un nuovo parametro fondamentale: il **coefficiente di diffusione**. Questo coefficiente ha le seguenti dimensioni: $$D \; [=] \; \frac{mol}{m^2 \cdot s} \cdot \frac{m^4}{mol} = \frac{m^2}{s}$$In altre parole, il coefficiente di diffusione misura la **propensione di un soluto a muoversi in un mezzo**.
#### Influenza del mezzo sul coefficiente di diffusione
Il **valore del coefficiente di diffusione** varia drasticamente in funzione del mezzo in cui si realizza il trasporto:
- Nei **gas**, i valori tipici si trovano nell'intervallo: $$D \approx 10^{-6} - 10^{-5} \frac{m^2}{s}$$
- Neli **liquidi**, il coefficiente è molto più basso: $$D \approx 10^{-10} - 10^{-9} \frac{m^2}{s}$$
La differenza può arrivare fino a **quattro ordini di grandezza**, ovvero un fattore di 10.000. Questa variabilità si spiega col fatto che in un liquido le molecole devono "spostare" un numero molto maggiore di altre molecole attorno a sé, rendendo il movimento più difficile.
##### Determinazione sperimentale e teorica del coefficiente
Il **modo più affidabile per ottenere** $D$ è tramite dati sperimentali, i quali si trovano comunemente in letteratura tecnica. Tuttavia, è essenziale assicurarsi che le **condizioni sperimentali** (temperatura, pressione, tipo di solvente) siano compatibili con quelle del sistema in esame.
Se i dati sperimentali non sono disponibili, è possibile ricorrere a **modelli semi-empirici**, come quelli proposti da **Fuller, Chapman-Enskog** o **Stokes-Einstein**, a seconda del caso.
##### Diffusione nei gas: dipendenza da parametri fisici
Per la diffusione in fase gassosa, una delle equazioni più impiegate è la seguente (equazione di Fuller o Chapman-Enskog): $$D \propto \frac{T^{3/2}}{P \cdot \sigma_{12}^2 \cdot \Omega}$$Dove:
- $T$ è la temperatura (in Kelvin)
- $P$ la pressione
- $\sigma_{12}$ diametro di collisione medio tra le molecole del soluto e del solvente
- $\Omega$ è la funzione 
- $\epsilon_{12}$ è l'energia di interazione tra le molecole
- $k_{B}$ è al costante di Boltzmann, usata per normalizzare $\epsilon_{12}$
In particolare: 
- **All'aumentare di** $T$, la **diffusività aumenta** (le molecole sono più mobili). 
- **All'aumentare di $P$**, la **diffusività diminuisce** (le molecole sono più compresse e si ostacolano). 
	I parametri come $\sigma_{12}$ e $\epsilon_{12}$ si trovano tabulati per ciascuna specie chimica. 
#### Diffusione nei liquidi: nessuna teoria generale
A differenza dei gas, **non esiste una teoria univoca per la diffusione nei liquidi**. La diffusività viene pertanto misurata o stimata con metodi empirici. Uno dei più noti è l’equazione di **Stokes-Einstein**, che per una miscela binaria assume la forma: $$D = \frac{k_{B}T}{6\pi \eta r}$$Dove:
- $k_{B}$ è la costante di Boltzmann
- $T$ è la temperatura
- $\eta$ è la viscosità dinamica del liquido
- $r$ è il raggio idrodinamico della particella
Questa equazione permette di stimare $D$, ma ha un margine di errore significativo, soprattutto in sistemi complessi.
Nel campo dei fenomeni di trasporto, comprendere a fondo il significato fisico e le dimensioni delle grandezze coinvolte è essenziale. Il **flusso**, la **portata**, e il **coefficiente di diffusione** sono tutte grandezze cardine che permettono di descrivere il comportamento dei sistemi in cui avvengono trasferimenti di materia. Sebbene i dati sperimentali siano sempre da preferire, gli strumenti teorici rimangono fondamentali per stimare i parametri nei casi in cui i dati non siano disponibili.
#### Effetto della temperatura e della viscosità sul coefficiente di diffusione
Il **coefficiente di diffusione** $D$ cresce al crescere della temperatura. Questo accade perché, aumentando l'energia termica, le molecole si muovono più rapidamente, migliorando la loro mobilità all'interno del mezzo. D'altra parte, $D$ è **inversamente proporzionale** al **raggio idrodinamico di Stokes-Einstein** del soluto, cioè una misura della "grandezza effettiva" della particella in movimento attraverso un fluido.
Inoltre, un’altra variabile fondamentale è la **viscosità** del solvente: quanto più il fluido è viscoso, tanto più difficile sarà il movimento del soluto al suo interno. La viscosità rappresenta infatti una **resistenza interna** al moto del soluto.
#### Influenza della dimensione del soluto
La dipendenza del coefficiente di diffusione dal raggio del soluto ci informa che particelle **più grandi** tendono ad avere una **diffusività minore**. Questo principio è coerente con il fatto che un soluto di grandi dimensioni trova maggiore resistenza a muoversi tra le molecole del solvente.
Solitamente, in laboratorio, non si misura direttamente il raggio di Stokes. Tuttavia, si può collegare tale raggio al **peso molecolare** del soluto, considerando una relazione empirica che lo assimila ad una **sfera** ideale.
#### Relazione tra peso molecolare e raggio di Stokes
Einstein ha derivato una relazione tra il **raggio idrodinamico** e il **peso molecolare** $M$ del soluto, espressa come: $$r \propto \left( \frac{M}{\rho} \right)^{1/3}$$dove $\rho$ rappresenta la **densità del fluido**. Ciò significa che il raggio cresce con il peso molecolare e decresce con l’aumento della densità del mezzo.
#### Uso dei diagrammi log-log
Per stimare parametri sperimentali come il coefficiente di diffusione, si fa spesso uso di **diagrammi logaritmici** (log-log). Se si rappresenta il logaritmo di $D$ contro il logaritmo del peso molecolare o del raggio idrodinamico, si ottiene una **retta**, la cui pendenza riflette l’esponente della relazione. Per esempio: $$\log(D) = -\frac{1}{3}\log(M) + \text{costante}$$Questa è una tecnica utile per **estrapolare** valori del coefficiente di diffusione per specie di cui si conosce solo il peso molecolare.
# Lezione 24
# Concetto di mobilità e diffusione
Nel contesto dei fenomeni di trasporto, abbiamo introdotto una serie di grandezze utili a descrivere come le molecole si muovono all'interno di un mezzo. Tra queste, una in particolare è legata alla **mobilità molecolare**: si tratta di un parametro che quantifica quanto agevolmente una particella si muove in un mezzo, in funzione di forze applicate o gradienti di concentrazione.
Questo parametro è spesso associato alla **viscosità** del mezzo e alla **diffusività**, che rappresenta la capacità di un soluto di diffondersi all’interno di un solvente. Quando si studia la diffusione, si fa riferimento a **coppie soluto-solvente**, poiché il comportamento del soluto è influenzato dalle proprietà fisiche e chimiche del solvente in cui è disperso.
## Stima della diffusività: approccio semplificato
Durante il corso sono state presentate alcune relazioni empiriche per stimare il **coefficiente di diffusione**, sia nel caso in cui il solvente sia un liquido, sia nel caso in cui si tratti di un gas. È importante sottolineare che queste relazioni sono **semplificazioni** di modelli più complessi e vengono applicate solo in particolari condizioni, come quando il sistema è **fortemente diluito**.
In una miscela fortemente diluita, la specie diffondente è presente in quantità molto inferiori rispetto al totale delle molecole presenti. Questo significa che le interazioni tra le diverse specie sono trascurabili, e il flusso netto di materia può essere approssimato con maggiore semplicità.
## Flusso molare e conservazione della massa
Quando più molecole si muovono per diffusione a causa di **gradienti di concentrazione**, il flusso netto tende a spostarsi dalla zona a concentrazione maggiore verso quella a concentrazione minore. Perché il principio di conservazione della massa sia rispettato, è necessario che vi sia un **bilancio molecolare**: un pari numero di moli deve fluire in direzioni opposte o complementari, in modo che non si creino squilibri nelle masse totali.
Nel caso specifico di miscele diluite, si può assumere che soltanto una specie sia in movimento, mentre le altre restino praticamente **stazionarie**. Questo vale, ad esempio, per l’ossigeno nell’aria: esso rappresenta circa il 21% in volume, mentre l’azoto costituisce circa l’80%. In prima approssimazione, si può trattare l’azoto come **invariabile**, mentre si considera solo la diffusione dell’ossigeno.
### Quando l'approssimazione non è valida
Questa semplificazione, tuttavia, non è sempre applicabile. Se ci troviamo di fronte a situazioni in cui **più componenti** sono presenti con gradienti di concentrazione significativi, allora il metodo semplice non è più adeguato. In questi casi, sarebbe necessario utilizzare **modelli più complessi** per descrivere i fenomeni di trasporto. Tali modelli, però, esulano dallo scopo di questo corso, il quale è focalizzato su un’introduzione ai fenomeni di trasporto, non su una trattazione ingegneristica completa.
### Flussi e profili di concentrazione
Nonostante le semplificazioni adottate, è comunque fondamentale acquisire familiarità con il calcolo di **flussi** e **profili di concentrazione**. Per farlo, è necessario stimare il coefficiente di diffusione $D$.
Il primo principio da seguire è:
- Se è disponibile un valore sperimentale di $D$ nella letteratura scientifica, e se le condizioni operative del sistema sono compatibili con quelle in cui il coefficiente è stato misurato, allora **si utilizza quel valore**.
- Se non è disponibile, occorre **stimarlo** mediante modelli empirici.
### Modello per la stima del coefficiente di diffusione
Un modello empirico spesso utilizzato mostra come il **coefficiente di diffusione** di un soluto (in un solvente presente in eccesso) dipenda da diverse variabili. La formula tipica è: $$D \propto \frac{T^n}{P \cdot \sqrt{ M_{1} + M_{2} }}$$Dove:
- $T$ è la **temperatura assoluta** (in Kelvin)
- $P$ è la **pressione**
- $M_{1}$ e $M_{2}$ sono i **pesi molecolari** del soluto e del solvente.
- $n > 1$ è un esponente che esprime una **dipendenza non lineare** dalla temperatura.
In generale:
- Aumentando la **temperatura**, aumenta anche la **mobilità molecolare** e quindi la diffusività.
- Aumentando la **pressione**, diminuisce il **volume specifico**, aumentano la densità e il numero di urti molecolari. Questo porta a una **diminuzione** della diffusività, poiché le molecole che si urtano frequentemente subiscono deviazioni nella direzione del moto.
### Diffusione nei liquidi: approccio semiempirico
Nel caso dei liquidi, le relazioni che descrivono la diffusione non derivano da una teoria rigorosa come nel caso dei gas, dove si fa riferimento alla **teoria cinetica dei gas**. Nei liquidi, invece, le correlazioni sono di tipo **semiempirico**, cioè basate su dati sperimentali combinati con modelli semplificati.
Queste correlazioni dipendono fortemente dalla **dimensione della molecola** che diffonde. Ad esempio, il coefficiente di diffusione dell’ossigeno in un gas ha un ordine di grandezza di: $$D_{\text{gas}} \approx 10^{-5} \frac{m^2}{s}$$Se, invece, l'ossigeno diffonde in un liquido come l'acqua il coefficiente di diffusione scende di circa quattro ordini di grandezza: $$D_{\text{liquido}} \approx 10^{-9} \frac{m^2}{s}$$Questa drastica riduzione è dovuta principalmente alla **densità** molto più elevata dei liquidi rispetto ai gas (di almeno 1000 volte), che rende il movimento delle molecole molto più difficoltoso.
#### Relazione di Stokes-Einstein
Una delle correlazioni più semplici e comunemente usate per stimare la diffusione nei liquidi è l’equazione di **Stokes-Einstein**. Essa mette in relazione il coefficiente di diffusione $D$ con la temperatura, la viscosità del fluido e la dimensione della molecola (espressa secondo **raggio di Stokes**). La formula è: $$D = \frac{k_{B}T}{6\pi \eta R}$$Dove:.
- $k_{B}$ è la costante di Boltzmann
- $T$ è la temperatura assoluta
- $\eta$ è la viscosità dinamica del fluido
- $R$ è il raggio di Stokes della molecola. 
Da questa relazione si deduce che:
- **All’aumentare della temperatura**, la diffusività aumenta, poiché cresce l’energia cinetica delle molecole.
- **All’aumentare della viscosità**, la diffusività diminuisce, perché il fluido oppone maggiore resistenza al moto.
- **All’aumentare della dimensione della molecola**, la diffusività diminuisce, poiché molecole più grandi si muovono più lentamente.
#### Confronto tra acqua e plasma
Supponiamo di voler stimare il coefficiente di diffusione dell’ossigeno in **acqua** e in **plasma**. Quale dei due casi presenterà un valore maggiore?
Riferendoci alla formula di Stokes-Einstein, possiamo notare che il coefficiente di diffusione è **inversamente proporzionale alla viscosità**. Poiché la **viscosità del plasma è maggiore** rispetto a quella dell’acqua, il coefficiente di diffusione dell’ossigeno sarà **più piccolo nel plasma**.
Quindi: $$\eta_{\text{plasma}} > \eta_{\text{acqua}} \Rightarrow D_{\text{plasma}} < D_{\text{acqua}}$$Questo tipo di ragionamento è essenziale per stimare correttamente i valori di diffusione, specialmente quando non si dispone di dati sperimentali diretti. In questi casi, è possibile ricorrere a **tabelle** fornite nella letteratura, oppure usare le **correlazioni empiriche** disponibili.
#### Ruolo della polarità
Un altro fattore che può influenzare la diffusione è la **polarità** del soluto. Tuttavia, questo parametro diventa particolarmente rilevante quando la molecola deve **attraversare una barriera**, come una membrana cellulare. In tali casi, la polarità influenza la permeabilità e la capacità della molecola di attraversare ambienti con diversa composizione chimica. Affronteremo questo argomento più avanti.
#### Stima del raggio di Stokes e considerazioni strutturali
Il **raggio di Stokes** non dipende direttamente dal peso molecolare, ma dalla **dimensione effettiva** della molecola nel mezzo. Questo parametro è particolarmente importante per stimare la diffusione quando si ha a che fare con molecole di cui non si conosce direttamente $D$. 
Nel caso delle **proteine**, come ad esempio **albumine** o **fibrinogeno**, la stima del raggio di Stokes diventa più complicata. Le proteine non sono sferiche e, in certe condizioni (come sotto sforzo di taglio), possono **cambiare forma**. Questo fenomeno rende difficile una rappresentazione accurata della loro dimensione effettiva.
Tuttavia, in **assenza di informazioni più precise**, si può approssimare la proteina come una **sfera equivalente**, sapendo che ciò introduce un certo margine d’errore.
#### Molecole piccole vs molecole grandi
Le correlazioni empiriche come quella di Stokes-Einstein sono più affidabili per molecole **piccole**, che mantengono una struttura definita anche durante il moto. Al contrario, le **molecole grandi**, come le proteine complesse, soffrono di limitazioni dovute alla **flessibilità strutturale** e alla **variabilità della forma**, che possono alterarsi con il flusso e le condizioni esterne.
Pertanto, mentre le molecole piccole possono essere trattate con modelli semplici e stabili, le molecole grandi richiedono **approcci più avanzati** o **dati sperimentali diretti** per ottenere stime affidabili del coefficiente di diffusione.
### Validità della correlazione e interpretazione dei diagrammi logaritmici
Le correlazioni usate per stimare il coefficiente di diffusione sono affidabili solo **entro certi limiti dimensionali**. I dati sperimentali, rappresentati nei diagrammi che trovate nei testi o nelle diapositive, sono validi per molecole con **peso molecolare relativamente basso**.
Un aspetto importante da tenere presente è che questi grafici sono **diagrammi logaritmici-logaritmici**, quindi sia l’asse del logaritmo del coefficiente di diffusione che quello del logaritmo del peso molecolare sono su scala logaritmica. In tali grafici, le decadi (cioè i passaggi da 10ⁿ a 10ⁿ⁺¹) sono **equispaziate**, ma **la variazione è maggiore nei primi intervalli**. Ad esempio, la variazione tra log(1) e log(2) è più significativa, in termini relativi, rispetto a quella tra log(100) e log(200).
Questa attenzione è fondamentale per **non fraintendere i valori** quando si leggono o si estrapolano dati da questi diagrammi.
#### Pendenza della correlazione e stima del coefficiente di diffusione
Quando si rappresenta graficamente il **logaritmo del coefficiente di diffusione** in funzione del **logaritmo del peso molecolare**, i dati seguono un andamento lineare con una **pendenza di circa −** $\frac{1}{3}$. Questo significa che: $$\log(D) \propto -\frac{1}{3} \log(M) \quad \Rightarrow \quad D \propto M^{-1/3}$$Questa relazione può essere sfruttata per stimare $D$ di una molecola di peso molecolare noto, a partire da un’altra molecola per cui si conosce già il coefficiente di diffusione. Si tratta quindi di una **correlazione empirica utile in assenza di dati sperimentali diretti**.
##### Esempio di lettura del diagramma
Un esempio spesso discusso riguarda l'interpretazione di un coefficiente di diffusione letto dal grafico come $0.3 \times 10^5$. Qui il valore effettivo è: $$D = 3 \cdot 10^4$$Ricordate che in scala logaritmica, spostarsi di una decade (ad esempio da $10^5$ a $10^6$) significa **moltiplicare per 10**. Un errore frequente è scambiare il valore "0,3" come coefficiente diretto anziché come moltiplicatore all’interno di una potenza di 10.
#### Costante di Boltzmann e relazioni termodinamiche
Un’altra informazione utile per le relazioni che coinvolgono la diffusione è la **costante di Boltzmann** $k_{B}$, che può essere calcolata come rapporto tra la **costante universale dei gas** $R$ e **numero di Avogadro** $N_{A}$: $$k_{B} = \frac{R}{N_{A}}$$Questi valori sono riportati in quasi tutte le tabelle scientifiche:
- $R \approx 8.314 \frac{J}{\text{mol} \cdot K}$
- $N_{A} \approx 6.022 \times 10^{23} \text{mol}^{-1}$
Ricordare questi valori aiuta a non doverli cercare ogni volta e a comprendere meglio la base delle relazioni fisiche coinvolte.
#### Molecole grandi: proteine e polisaccaridi
Quando si ha a che fare con **molecole di grandi dimensioni**, come **proteine** o **polisaccaridi**, non è più possibile utilizzare la correlazione con esponente $-\frac{1}{3}$. Queste molecole richiedono **modelli differenti**, adatti alle loro caratteristiche strutturali.
##### Per le proteine
Esiste una relazione specifica che mantiene l’andamento **inversamente proporzionale** tra coefficiente di diffusione e peso molecolare, ma con un'espressione modificata. Questi modelli sono validi fino a **peso molecolare dell’ordine di** $10^6$. Le proteine, inoltre, hanno **conformazioni ben definite** che tendono a mantenersi anche in soluzione. 
##### Per i polisaccaridi (es. destrani)
I destrani e altri polisaccaridi assumono invece **forme meno rigide** (a bastoncino), e ciò influisce sulla loro diffusione. In questi casi, la correlazione più adatta ha una **dipendenza più forte dal peso molecolare**: $$D \propto M ^{-0.48}$$Questo significa che, a parità di massa, **i polisaccaridi diffondono più lentamente** delle proteine, in quanto sono più idratati e strutturalmente meno compatti.
#### Dipendenza dalla viscosità a temperatura
Non va mai dimenticata la dipendenza del coefficiente di diffusione anche dalla **viscosità** del fluido, come indicato nella **relazione di Stokes-Einstein**: $$D = \frac{k_{B}T}{6 \pi \eta R}$$In questa relazione, la **temperatura $T$** compare al numeratore, mentre la **viscosità $\eta$** è al denominatore. Tuttavia, poiché anche la viscosità **varia con la temperatura**, l’andamento complessivo non è semplicemente lineare. In particolare:
- Se la temperatura aumenta, la viscosità tende a **diminuire**.
- Quindi, l’effetto complessivo è un **aumento della diffusività** con la temperatura, più marcato di quanto indicherebbe solo il termine $T$.
#### Correzione della diffusività per la variazione di viscosità con la temperatura
Quando si stima la diffusività di una specie in un fluido, è fondamentale tener conto della dipendenza della viscosità dalla temperatura. Tale dipendenza influisce direttamente sulla stima della diffusione, specialmente nei progetti di trasporto di massa.
Un diagramma precedentemente mostrato, rappresentato in scala semi-logaritmica (ovvero con l’asse del coefficiente di diffusione su scala logaritmica rispetto al peso molecolare su scala lineare), mostra che l’andamento non è più lineare come ci si aspetterebbe. Questa deformazione del grafico riflette la complessità del sistema analizzato.
#### Caso dell'ossigeno nei fluidi biologici
L’ossigeno è una delle molecole di riferimento più comuni per l’analisi del trasporto molecolare nei fluidi biologici, soprattutto per applicazioni mediche. Per comprendere quanto rapidamente l'ossigeno si diffonda in un fluido, è utile considerare le tabelle che riportano i valori del coefficiente di diffusione in presenza di diversi soluti.
Quando nel fluido sono presenti elettroliti, essi agiscono da ostacolo alla diffusione dell'ossigeno, aumentandone la resistenza al movimento. All’aumentare della concentrazione di elettroliti, si osserva una riduzione del coefficiente di diffusione, perché le molecole di ossigeno incontrano più ostacoli nel loro percorso.
Aggiungendo proteine al fluido (come avviene nel plasma), si osserva un’ulteriore diminuzione del coefficiente di diffusione. Infine, nel sangue, l'introduzione delle cellule contribuisce a una significativa caduta della diffusività dell'ossigeno, fino a un 25% circa. Questo avviene perché l’ossigeno non solo viene ostacolato dalle cellule, ma può anche penetrare al loro interno, dove la mobilità è molto più ridotta. Tale trattenimento dell’ossigeno all’interno delle cellule si manifesta come un ulteriore rallentamento del trasporto molecolare.
### Equazione del bilancio di materia in condizioni stazionarie
Passiamo ora alla formulazione matematica del fenomeno diffusivo. Consideriamo un soluto che diffonde in condizioni **stazionarie**, in un **mezzo omogeneo**, e in **assenza di generazione o reazione chimica**. Il soluto si muove unicamente per diffusione molecolare.
In queste condizioni, l’equazione di bilancio di materia è: $$D_j \frac{d^2 C_j}{dz^2} = \frac{dC_j}{dt}$$Dove:
- $D_{j}$ è il coefficiente di diffusione del soluto $j$
- $C_{j}$ è la concentrazione del soluto
- $z$ è la coordinata spaziale lungo la direzione di diffusione
- $t$ è il tempo
Fisicamente, questa equazione rappresenta un **bilancio di flusso netto**: la variazione del flusso dovuta alla diffusione (il termine a sinistra) è bilanciata dall'accumulo (o dalla deplezione) del soluto nel volume di controllo (il termine a destra).
#### Tempo di diffusione e distanza percorsa
Una domanda interessante da porsi è: _data una distanza fissa, quanto tempo impiega una molecola a percorrerla esclusivamente per diffusione?_
Alternativamente, possiamo chiederci: _dopo un certo tempo, quanto si sarà spostata mediamente una molecola?_
Queste domande sono fondamentali per stimare **ordini di grandezza** nel trasporto diffusivo. La risposta si può ottenere, in prima approssimazione, usando una relazione semplificata che lega la distanza $L$ percorsa alla diffusività $D$ e al tempo $t$: $$t \approx \frac{L^2}{D}$$Questa relazione fornisce una stima utile del tempo necessario per la diffusione su una distanza $L$.
### Analisi dimensionale dell'equazione di bilancio
Per comprendere meglio l’importanza relativa dei termini presenti nell’equazione di bilancio, possiamo effettuare un'**analisi dimensionale**. Questo consiste nel riscrivere l’equazione utilizzando **grandezze adimensionali**, ottenute dividendo ciascuna variabile per il suo valore caratteristico massimo.
Ad esempio, per la concentrazione $C_{j}$, si può definire una concentrazione adimensionale $\theta$ come: $$\theta = \frac{C_j}{C_{j,\text{max}}}$$Analogamente, si può adimensionalizzare lo spazio e il tempo, ottenendo un’equazione più generale che mette in evidenza il contributo relativo di ciascun termine e permette di fare confronti tra sistemi diversi.
Questa procedura è fondamentale nella modellazione del trasporto nei sistemi biologici e ingegneristici, perché consente di ridurre la complessità del problema e concentrarsi sui parametri chiave che ne determinano il comportamento.
#### Definizione di variabili adimensionali
Per facilitare l’analisi dei fenomeni di trasporto, in particolare della diffusione, si introduce una **concentrazione adimensionale**. Questa è definita come: $$C_{j}^* = \frac{C_{j}}{C_{0}}$$Dove:
- $C_{j}$: è la concentrazione assoluta della specie
- $C_{0}$ è un valore di riferimento, tipicamente scelto come la **massima concentrazione** nel sistema (ad esempio, la concentrazione all'ingresso)
Questa scelta permette di normalizzare la concentrazione: mentre la concentrazione assoluta può assumere qualsiasi valore (molare, millimolare, nanomolare, ecc.), la concentrazione adimensionale varia **tra 0 e 1**. Quindi, il suo ordine di grandezza sarà al massimo 1.
#### Adimensionalizzazione della variabile spaziale
Procediamo in modo analogo con la variabile spaziale $z$, definendo una variabile spaziale adimensionale. $$z^* = \frac{z}{L}$$dove $L$ è una lunghezza caratteristica del sistema, ovvero la massima distanza su cui la specie può diffondere. Mentre $z$ può variare da nanometri a metri, $z^*$ varierà sempre tra 0 e 1.
#### Adimensionalizzazione del tempo
Per quanto riguarda il tempo, introduciamo una **variabile adimensionale del tempo**: $$t^* = \frac{t}{\tau}$$Dove $\tau$ è il **tempo caratteristico della diffusione** della specie nel mezzo, su una distanza $L$. Questo tempo non è ancora noto, ma può essere stimato più avanti in funzione degli altri parametri del sistema. Questa adimensionalizzazione ci permette di confrontare dinamiche senza conoscere esattamente la scala temporale assoluta.
#### Vantaggi dell'analisi dimensionale
Sostituendo tutte le variabili con le loro versioni adimensionali, possiamo riscrivere l’equazione del bilancio di materia in forma più semplice e confrontabile. Supponiamo che la concentrazione adimensionale sia data da: $$C_j = C_0 \cdot C_j^*$$e che, analogamente: $$\begin{align} z = L \cdot z^* \\ t = \tau \cdot t^* \end{align}$$Sostituendo queste relazioni nell'equazione originale di diffusione: $$D_j \frac{\partial^2 C_j}{\partial z^2} = \frac{\partial C_j}{\partial t} $$Diventa: $$D_j \frac{\partial^2 (C_0 C_j^*)}{\partial (L z^*)^2} = \frac{\partial (C_0 C_j^*)}{\partial (\tau t^*)}$$Poiché $C_{0}$ è una costante, la si può portare fuori dalle derivate: $$C_0 D_j \cdot \frac{1}{L^2} \cdot \frac{\partial^2 C_j^*}{\partial z^{*2}} = C_0 \cdot \frac{1}{\tau} \cdot \frac{\partial C_j^*}{\partial t^*}$$Dividendo ambo i lati per $C_{0}$, otteniamo: $$D_j \cdot \frac{1}{L^2} \cdot \frac{\partial^2 C_j^*}{\partial z^{*2}} = \frac{1}{\tau} \cdot \frac{\partial C_j^*}{\partial t^*}$$Infine, riorganizzando: $$\frac{\partial C_j^*}{\partial t^*} = \left( \frac{D_j \tau}{L^2} \right) \cdot \frac{\partial^2 C_j^*}{\partial z^{*2}}$$
### Interpretazione del termine adimensionale
Il termine tra parentesi: $$\frac{D_{j} \tau}{L^2}$$è adimensionale, e rappresenta l’importanza relativa tra il tempo caratteristico $\tau$ e la scala di diffusione fissata dalla lunghezza $L$ e dalla diffusività $D_{j}$. Se vogliamo che il coefficiente davanti alla derivata spaziale sia 1 (per semplificare ulteriormente l'equazione), possiamo scegliere. $$\tau = \frac{L^2}{D_{j}}$$Questo ci fornisce una **stima del tempo caratteristico** necessario affinché la specie diffonda su una distanza $L$.
#### Coerenza nell'adimensionalizzazione
Quando adimensionalizziamo un’equazione (come quella di bilancio di materia), non stiamo commettendo alcun abuso, a patto che le quantità introdotte **non siano nulle**. Questo perché stiamo solo trasformando la forma delle grandezze senza modificare la **relazione funzionale** tra esse.
Per esempio, possiamo moltiplicare e dividere entrambi i membri di un’equazione per una stessa grandezza (come $\bar{T}$, un tempo caratteristico) senza alterarne il significato. Quello che otteniamo è un'equazione formalmente diversa, ma **funzionalmente equivalente**, che ci aiuta a identificare termini significativi e a valutarne l’ordine di grandezza.
#### Gruppo adimensionale
Consideriamo l’equazione di bilancio della materia nella forma adimensionalizzata. Se moltiplichiamo entrambi i lati per $\bar{T}$, otteniamo: $$D_j \cdot \frac{1}{L^2} \cdot \bar{T} \cdot \frac{\partial^2 C_j^*}{\partial z^{*2}} = \frac{\partial C_j^*}{\partial t^*}$$Possiamo ora definire il **gruppo adimensionale**: $$\frac{D_j \bar{T}}{L^2}$$Questo gruppo rappresenta l’**ordine di grandezza del secondo termine** e ci dice quanto pesano i fenomeni diffusivi rispetto alla scala temporale che abbiamo scelto. Se in un futuro aggiungeremo più termini (ad esempio, trasporto convettivo oltre che diffusivo), potremo **valutare l’importanza relativa** di ciascuno e decidere se è lecito trascurarne uno.
#### Condizioni di confronto tra termini
Attenzione: **non possiamo trascurare arbitrariamente un termine**. Per esempio, non possiamo porre uguale a zero l’accumulo se non è giustificato dal problema fisico. L’equazione di bilancio di materia non dice “l’accumulo è nullo”, bensì: $$\text{flusso netto} = \text{accumulo}$$Quindi, anche quando vogliamo semplificare, dobbiamo farlo in modo coerente: possiamo moltiplicare e dividere per una stessa quantità (diversa da zero), ma **mai annullare artificiosamente un termine**, perché significherebbe cambiare il fenomeno che stiamo descrivendo.
#### Interpretazione fisica del tempo caratteristico
Supponiamo ora di voler stimare **quanto tempo impiega una molecola a diffondere** su una distanza $L$. A partire dalla diffusività $D_{j}$, possiamo definire un **tempo caratteristico**: $$\bar{T} = \frac{L^2}{D_{j}}$$Questo rappresenta un **tempo di diffusione**. Al contrario, fissando un tempo $T$, possiamo ricavare la **distanza percorsa** da una molecola per diffusione come: $$L \approx \sqrt{ D_{j} T }$$Per una stima più precisa si può usare: $$L \approx \sqrt{ 2 D_{j}  T} $$
#### Approssimazione sugli ordini di grandezza
Quando si lavora sugli **ordini di grandezza**, non è necessario essere perfettamente precisi. Se usiamo: $$L \approx \sqrt{ D_{j} T }$$anziché $$L \approx \sqrt{ 2 D_{j} T }$$Stiamo introducendo un'**approssimazione del 40%**, poichè $\sqrt{ 2 } \approx 1.41$. Questa differenza può essere trascurabile in molte applicazioni, specialmente quando stiamo solo cercando un valore indicativo. Ad esempio:
- Se il tempo stimato è di 10 secondi,
- con l’approssimazione, otteniamo un errore di circa 4 secondi.
In questo contesto, è una stima accettabile.
#### Confronto tra diffusione e convezione
Nel caso in cui siano presenti **sia diffusione che convezione**, l’equazione del bilancio diventa più complessa: $$\text{velocità diffusiva} + \text{velocità convettiva} = Q_{\text{totale}}$$Qui possiamo confrontare i due contributi. Se uno dei due è di **ordine di grandezza molto minore** rispetto all’altro, può essere trascurato **solo se questo confronto è fondato** e coerente. Tuttavia, **non si può porre un termine a zero** se non c’è una giustificazione fisica. Il confronto tra termini può essere fatto solo se **sono dello stesso ordine di grandezza**: altrimenti, la semplificazione diventa arbitraria e altera il significato dell’equazione.
#### Approssimazioni e ordine di grandezza nel mondo reale
Un'approssimazione del **40%** può sembrare elevata, ma nel contesto degli **ordini di grandezza**, essa è del tutto accettabile. Saper che un certo processo avviene nell’ordine del **secondo** – piuttosto che in minuti o millisecondi – è già una stima significativa.
Nel mondo reale, soprattutto in ambito clinico o biologico, le misure variano naturalmente di un **20–25%** a causa delle differenze fisiologiche tra individui, stili di vita, condizioni corporee. Pertanto, è importante **abituarsi a lavorare con margini di incertezza** e ad accettare che una precisione assoluta spesso non sia necessaria né realistica.
#### Diffusività come rapporto tra area e tempo
Ricordiamo che la **diffusività** ha dimensioni fisiche pari a: $$[D] = \frac{L^2}{T}$$Ovvero, una **superficie (area) per unità di tempo**. Questo significa che, dato un certo tempo, la diffusività indica **l’area entro cui una molecola può diffondersi**. Viceversa, dato uno spazio (lunghezza), si può ricavare un tempo caratteristico.
Questa riflessione permette di legare direttamente le grandezze osservabili alla formulazione dell’equazione di bilancio della materia, dando un significato fisico alle lunghezze caratteristiche dei problemi di diffusione.
#### Scegliere la lunghezza caratteristica
La **lunghezza caratteristica** è un parametro fondamentale per descrivere un processo diffusivo. Se si conosce solo la diffusività (un’area divisa per tempo), ci si può chiedere: _quale lunghezza bisogna usare per caratterizzare il sistema?_
L’analisi attraverso il bilancio di materia aiuta a rispondere a questa domanda. Consideriamo alcuni esempi pratici.
#### Diffusione lungo direzioni diverse
Supponiamo di avere un oggetto, come una **barretta**, in cui la diffusione avviene **lungo una sola direzione** (ad esempio lungo l'asse z). Se alimentiamo la barretta con ossigeno solo da una faccia e chiudiamo tutte le altre superfici, la lunghezza caratteristica della diffusione sarà data dallo **spessore** della barretta nella direzione del flusso.
Ma se l'ossigeno viene somministrato da **entrambe le facce opposte**, esponendo quindi la barretta a concentrazioni uguali di ossigeno su entrambi i lati, la **distanza massima** su cui può avvenire il trasporto sarà: $$\frac{L}{2}$$ovvero la **metà dello spessore**.
#### Simmetria e profilo di concentrazione
Questa dimezzamento della lunghezza è legata alla **simmetria** del sistema. Nel punto centrale della barretta, il **profilo di concentrazione** presenta un **massimo o un minimo**, a seconda della configurazione.
Dal punto di vista matematico, in corrispondenza del punto di simmetria, la derivata prima della concentrazione rispetto alla direzione del flusso (ad esempio $z$) è nulla: $$\left. \frac{dC}{dz} \right|_{z = z_{\text{asse}}} = 0$$Secondo la **prima legge di Fick**, il flusso diffusivo è proporzionale alla derivata della concentrazione: $$J = -D \frac{dC}{dz}$$Quindi, se la derivata è nulla, anche il **flusso è nullo**: $$J = 0$$.
##### Significato di flusso nullo
Un flusso nullo nel punto centrale significa che **la materia non passa oltre quel punto**. Questo avviene perché le due porzioni della barretta (a destra e a sinistra dell’asse) **contribuiscono con flussi opposti**, che si **annullano a vicenda**. Il risultato è che in quel punto il **flusso netto è zero**, confermando l’esistenza di una simmetria nel sistema.
Questo tipo di considerazione, che unisce **fisica e matematica**, è utile per interpretare correttamente i profili di concentrazione e per impostare correttamente le condizioni al contorno nei problemi reali di trasporto.
#### Trasporto convettivo e diffusivo in un mezzo omogeneo
In un **mezzo omogeneo**, un **soluto** può essere trasportato tramite **convezione**: ciò significa che esso si muove **insieme al fluido** che lo contiene, attraverso un **trasporto netto di massa**. Questo accade, ad esempio, quando il fluido scorre in una conduttura e trasporta con sé le specie chimiche disciolte.
Al contrario, se il fluido è **in quiete** (cioè stagnante), il trasporto del soluto avviene unicamente tramite **diffusione molecolare**, senza alcun movimento macroscopico del fluido stesso.
#### Esempio: profilo di concentrazione lungo un tubo
Riflettiamo ora su un esempio classico: la variazione della concentrazione di una specie lungo un **tubo** in cui scorre un fluido contenente un reagente. In una delle prime analisi viste a lezione, è stato osservato come la concentrazione del soluto lungo il tubo decresca nel tempo secondo una **legge del primo ordine**, ovvero in maniera **esponenziale**: $$C(z) = C_{0} e^{-kz}$$Dove 
- $C(z)$ è la concentrazione alla posizione $z$
- $C_{0}$ è la concentrazione all'ingresso del tubo
- $k$ è una costante di decadimento associata a reazione chimica.
#### Sovrapposizione tra convezione e diffusione
Se il fluido che scorre nel tubo contiene una specie chimica che **reagisce**, il profilo di concentrazione lungo il tubo presenterà valori **più alti in prossimità dell’ingresso** e **più bassi verso l’uscita**. Questo indica la presenza di un **gradiente di concentrazione**.
Quando una molecola è caratterizzata da una sufficiente **mobilità** nel fluido, a questo trasporto per convezione si **sovrappone un trasporto per diffusione**. La diffusione avviene **in direzione opposta al gradiente di concentrazione**, e accelera il movimento netto delle molecole.
Quindi, il trasporto effettivo non è più soltanto convettivo, ma include anche un contributo **diffusivo**. In termini pratici, se ci si muove lungo l’asse del tubo (ad esempio in direzione $z$), e si osserva una sezione alla volta, si noterà che la **concentrazione non è uniforme**, proprio a causa di trasporto diffusivo. 
#### Velocità di trasporto: relativa o assoluta?
Nel caso in cui il fluido sia **fermo**, il **trasporto totale** coincide con il trasporto diffusivo. La **velocità del trasporto** è quindi misurata rispetto a un **sistema di riferimento inerziale**, come un osservatore fermo all’esterno.
Quando invece il fluido **si muove**, le molecole del soluto si spostano sia perché sono trascinate dal fluido (convezione), sia perché diffondono a causa del gradiente di concentrazione. In questo caso, la velocità del trasporto diffusivo è **relativa** rispetto alla velocità media del fluido.
In formule: $$\vec{J} = \vec{J}_{\text{conv}} + \vec{J}_{\text{diff}}$$
Dove:
- $\vec{J}$ è il flusso totale di materia
- $\vec{J}_{\text{conv}} = C \vec{v}$ è il contributo convettivo (con $\vec{v}$ velocità del fluido)
- $\vec{J_{\text{diff}}} = -D \nabla C$ è il contributo diffusivo (secondo Fick)
##### Interpretazione tramite riferimento relativo
Questa distinzione tra velocità assoluta e relativa si può comprendere con un’analogia: immaginate un **treno in movimento**. Se un passeggero si muove all’interno del treno, la sua velocità rispetto al treno è **relativa**. Tuttavia, per un osservatore esterno, la sua velocità effettiva è la **somma** della velocità del treno e della velocità relativa nel treno.
Allo stesso modo, le **molecole di soluto** vengono trasportate:
- dal **movimento del fluido** (come il treno),
- e contemporaneamente si **diffondono nel fluido stesso** (come il passeggero che cammina nel treno).
La **velocità assoluta** del trasporto è la somma dei due contributi.
#### Simboli e significato fisico del flusso $\vec{J}$
Quando si imposta il **bilancio di materia**, si usa il simbolo $\vec{J}$ per indicare il **flusso di materia**. Se il mezzo è stagnante, $\vec{J}$ rappresenta **esclusivamente il flusso diffusivo**. In questo caso, la **velocità di trasporto** è netta e riferita a un **sistema di riferimento fisso** (inerziale).
In presenza di **movimento del fluido**, il simbolo $\vec{J}$ rappresenta la **somma** dei due meccanismi: diffusione e convezione. E' importante, quindi, distinguere: 
- $\vec{J}$: flusso totale
- $\vec{J}_{\text{diffusione}}$: diffusione
- $\vec{J}_{\text{conv}}$: convezione.
#### Significato della legge di Fick
La Legge di Fick **non** descrive la velocità assoluta con cui le molecole si spostano rispetto a un sistema di riferimento inerziale. Piuttosto, essa indica la velocità con cui le molecole si muovono a causa del **trasporto molecolare**, cioè per effetto della diffusione promossa da un **gradiente di concentrazione**.
Se, nel frattempo, le molecole vengono anche **trascinate dal fluido**, allora il loro spostamento effettivo sarà la somma di due contributi:
- uno dovuto alla **convezione**, ossia lo spostamento del fluido stesso;
- uno dovuto alla **diffusione**, in risposta al gradiente di concentrazione.
In questo caso, la velocità complessiva con cui le molecole si muovono è la somma di quella dovuta alla convezione e quella dovuta alla diffusione.
##### Definizione dei flussi: N e J
Per descrivere il trasporto totale, si introduce il simbolo $N$, che rappresenta il **flusso di moli per unità di superficie e per unità di tempo**, riferito a un sistema di riferimento **inerziale**.
Al contrario, il simbolo $J$ viene utilizzato per indicare il **flusso molecolare** dovuto **solo alla diffusione**, riferito a un sistema di riferimento **che si muove con il fluido**, ovvero un sistema che osserva solo il contributo diffusivo, trascurando quello convettivo.
Pertanto, la differenza tra $N$ e $J$ è che:
- $N$ include sia il contributo **convettivo** sia quello **diffusivo**;
- $J$ include **solo** il contributo **diffusivo**, rispetto al fluido in movimento.
##### La scelta del sistema di riferimento
Nel formulare le equazioni di bilancio, possiamo scegliere tra due approcci:
- **euleriano**, in cui l'osservatore è fisso nello spazio e osserva il fluido che scorre;
- **lagrangiano**, in cui l'osservatore si muove con il fluido e quindi vede solo il trasporto molecolare.
Nel caso di flussi convettivi, è preferibile l’approccio **euleriano**, poiché ci permette di osservare entrambi i contributi al trasporto.
Perciò, se in alcune formule troviamo scritto $J$ e in altre $N$, non dobbiamo confonderci: in linea di principio si dovrebbe usare sempre $N$, ma talvolta si usa $J$ per evidenziare che il trasporto in questione è **esclusivamente diffusivo** (secondo la Legge di Fick).
#### Bilancio di materia con convezione e diffusione
Quando un soluto è soggetto **simultaneamente** a trasporto per **convezione** e per **diffusione**, il flusso totale sarà la **somma** dei due contributi. Quindi: $$N = c \cdot v + J$$Dove:
- $c$ è la concentrazione del soluto
- $v$ è la velocità del fluido (contributo convettivo)
- $J$ è il flusso diffusivo, dato dalla legge di Fick $$J = -D \frac{dc}{dz}$$
Sommando i due termini, otteniamo l'espressione del flusso totale: $$C \cdot v - D \frac{dc}{dz} = N$$Questa somma non è arbitraria, ma riflette una **reale sovrapposizione di meccanismi di trasporto**. È quindi fondamentale comprendere **perché** li stiamo sommando: perché entrambi i fenomeni si manifestano contemporaneamente.
#### Bilancio di materia nel tubo
Supponiamo ora di voler scrivere l’equazione del bilancio di materia per un fluido che scorre all’interno di un **tubo**, lungo l’asse $z$. La concentrazione del soluto varia solo lungo questa direzione (problema unidimensionale).
Per farlo:
- definiamo un **volume di controllo differenziale** lungo $z$, con sezione trasversale costante $A$ e spessore infinitesimo $\Delta z$;
- supponiamo che, a causa della turbolenza o di un'efficace miscelazione, la **concentrazione sia uniforme** in ogni sezione trasversale.
Il volume del nostro elemento di controllo sarà: $$\Delta V = A \cdot \Delta z$$
#### Equazione differenziale di bilancio
Il bilancio di materia afferma che la variazione di massa all’interno del volume di controllo è uguale alla **differenza tra flusso entrante e uscente**, al netto di eventuali reazioni chimiche.
Dividendo per $A \cdot \Delta z$ e passando al limite per $\Delta z \to 0$, otteniamo: $$\frac{\partial N}{\partial z} + r = \frac{\partial c}{\partial t}$$Dove:
- $N$: flusso totale del soluto (convezione + diffusione)
- $r$ è il termine di **reazione chimica** (negativo se il soluto viene consumato),
- $\frac{\partial c}{\partial t}$ è il termine di **accumulo** (che si annulla in condizioni stazionarie).
In condizioni **stazionarie** e senza reazioni, si ha: $$\frac{\partial N}{\partial z} = 0 \Rightarrow N = \text{costante lungo }z$$Nel caso generale, usando espressione di $N$ trovata prima: $$\frac{\partial}{\partial z}\left( C \cdot v -D \frac{dc}{dz} \right) + r =  \frac{\partial C}{\partial t}$$
#### Caso limite: solo trasporto convettivo
Nel caso in cui il trasporto sia **puramente convettivo**, il termine diffusivo $J$ si annulla, quindi: $$N = C \cdot v$$In questo caso, il profilo di concentrazione varia solo a causa della **convezione**, e la forma dell’equazione di bilancio si semplifica.
#### Espansioni di bilancio di materiale e contributi al trasporto
L'equazione di bilancio di materia rimane formalmente invariata anche quando si considerano contemporaneamente il trasporto convettivo e quello diffusivo. La differenza, rispetto ai casi precedenti, risiede nel modo in cui viene definito il flusso: ora è necessario tenere conto sia del contributo convettivo che di quello diffusivo.
Quando si inseriscono questi due contributi nell'equazione, la derivata spaziale del flusso totale si scompone in due termini distinti, applicando la proprietà distributiva della derivata. Si ottiene quindi: $$\frac{d}{dz}(N) = \frac{d}{dz}(N_{\text{convettivo}}) + \frac{d}{dz}(N_{\text{diffusivo}})$$Assumendo che il coefficiente di diffusione $D$ sia costante lungo la direzione $z$ (quindi indipendente dalla concentrazione), lo si può portare fuori dal segno di derivata. Inoltre, si suppone che il tubo abbia una sezione costante.
#### Ipotesi semplificate e formulazione dell'equazione stazionaria
L’equazione di continuità, in presenza di sezione costante, implica che densità e velocità siano anch'esse costanti e non variino lungo l’asse $z$. In questo caso, si possono portare fuori dalla derivata, ottenendo una forma semplificata dell’equazione di bilancio.
Nel caso in cui si analizzi un processo a **stato stazionario**, il termine di accumulo scompare. Le derivate parziali rispetto al tempo diventano nulle e quelle rispetto allo spazio si riducono a derivate ordinarie. Si ottiene così: $$\frac{d}{dz}(N_{\text{convettivo}} + N_{\text{diffusivo}}) + r = 0$$Dove $r$ rappresenta la velocità di reazione. Se la reazione è assente, ovvero $r = 0$, anche questo termine può essere eliminato.
#### Condizioni per la dominanza di convettivo o diffusivo
Per determinare quale tra i due contributi – convettivo o diffusivo – può essere trascurato, si deve confrontarne l’ordine di grandezza. Come già visto in casi precedenti, è utile riscrivere l’equazione in forma adimensionale.
Definendo variabili adimensionali per concentrazione e lunghezza (ad esempio $C^* = \frac{C}{C_{0}}$ e $z^* = \frac{z}{L}$), le derivate diventano numeri puri, e i coefficienti che le precedono rappresentano **numeri adimensionali**. Questi parametri permettono di stimare quale fenomeno domina.
#### Trasporto puramente convettivo e diffusivo
Nel caso limite di **trasporto puramente convettivo**, la velocità di trasporto convettivo deve essere molto maggiore di quella diffusiva. Si ha: $$v\gg \frac{D}{L}$$In questo scenario, il trasporto è dominato dal movimento netto del fluido. Si possono modellare i sistemi come **reattori ideali a pistone** (PFR), dove il fluido scorre senza mescolamento radiale.
Al contrario, se il **trasporto diffusivo** è significativamente più veloce, ad esempio in presenza di gas o fluidi con alta mobilità molecolare, la diffusione tende a **uniformare le concentrazioni** eliminando i gradienti. In tal caso: $$\frac{D}{L} \gg v$$Questa situazione si verifica, ad esempio, nel trasporto di ossigeno in aria, dove il coefficiente di diffusione è molto elevato rispetto alla velocità del fluido.
#### Interpretazione fisica del trasporto diffusivo dominante
Quando la diffusione è dominante, agisce per ridurre o eliminare i gradienti di concentrazione. In questo contesto, il comportamento del sistema è assimilabile a quello di un **reattore perfettamente miscelato** (CSTR). La diffusione agisce come se fosse presente un miscelatore interno, rendendo le concentrazioni uniformi in tutto il volume.
Fisicamente, si può interpretare questo come una tendenza all'equilibrio, anche se l’equilibrio vero e proprio implica condizioni termodinamiche più specifiche. La diffusione, comunque, agisce in modo tale da "spianare" le variazioni di concentrazione, rendendo il sistema più omogeneo nel tempo.
#### Diffusione e uniformità delle concentrazioni
La diffusione è un meccanismo che tende a rendere **uniformi le concentrazioni** all’interno del volume di reazione. In termini fisici, è come se fosse presente un agitatore che mescola il contenuto del reattore, distribuendo omogeneamente le specie chimiche.
Un sistema con queste caratteristiche viene modellato come un **reattore perfettamente miscelato** (CSTR, Continuous Stirred Tank Reactor). Invece, quando la diffusione è trascurabile rispetto alla convezione, il sistema si comporta come un **reattore a pistone** (PFR, Plug Flow Reactor), dove non avviene mescolamento radiale.
#### Dal CSTR al PFR: ruolo della diffusione
Quando la **velocità di diffusione è molto alta**, il sistema tende al comportamento di un CSTR. Quando invece la **convezione è dominante**, il comportamento si avvicina a quello di un PFR. Nella maggior parte dei casi pratici ci si trova in una **zona intermedia**, dove entrambi i meccanismi contribuiscono al trasporto.
Per stabilire quale modello adottare, è necessario valutare la **velocità relativa** dei fenomeni di trasporto e della reazione chimica. Questo richiede un'analisi dimensionale dell’equazione di bilancio della materia.
##### Non dimensionalizzazione dell'equazione di bilancio
Per effettuare questa analisi, si parte dalla forma **dimensionale** dell’equazione di bilancio di materia, e si definiscono **variabili adimensionali**.
- La **concentrazione adimensionale** $C^*$ viene definita rispetto al valore massimo atteso, solitamente la concentrazione in ingresso $C_{0}$: $$C^* = \frac{C}{C_{0}}$$
- La **variabile spaziale adimensionale** $z^*$ è ottenuta dividendo la coordinata spaziale per la **lunghezza caratteristica del reattore** $L$: $$z^* = \frac{z}{L}$$
Sostituendo queste variabili nell’equazione di bilancio, si ottiene la forma **adimensionale** dell’equazione. Supponendo una portata costante, si può riscrivere: $$v \frac{dC}{dz} = D \frac{d^2C}{dz^2} -r(C)$$In forma adimensionale, diventa: $$\mathrm{Pe}\cdot \frac{dC^*}{dz^*} = \frac{d^2C^*}{dz^{*2}} -\phi(C^*)$$Dove:
- $\mathrm{Pe}$ è il **numero di Peclet**
- $\phi(C^*)$ è la forma adimensionale del termine di reazione. 
###### Numero di Peclet: significato fisico
Il **numero di Peclet** è un parametro adimensionale che quantifica il rapporto tra **trasporto convettivo** e **trasporto diffusivo**: $$\mathrm{Pe} = \frac{vL}{D}$$
- Quando $\mathrm{Pe} \gg 1$, la **convezione** è dominante: il trasporto avviene prevalentemente per moto del fluido, e la diffusione può essere trascurata
- Quando $\mathrm{Pe} \ll 1$, domina la **diffusione**, che tende a uniformare la concentrazione in tutto il reattore
- Quando $Pe \approx 1$, **entrambi i meccanismi devono essere considerati**
La presenza della lunghezza $L$ nel numero di Peclet evidenzia che anche la **scala del sistema** influisce sull'importanza relativa di diffusione e convezione.
#### Scelta del modello di reattore in base al numero di Peclet
Il valore di Pe consente di scegliere il modello di reattore più adatto:
- **CSTR** (reattore perfettamente miscelato): $$Pe \ll 1$$Le specie sono trasportate e mescolate rapidamente per diffusione
- **PFR** (reattore a pistone) $$Pe \gg 1$$Il trasporto è dominato dalla convezione, le concentrazioni variano lungo il reattore ma non radialmente
- **Zona intermedia** $$Pe \approx 1$$Nessuno dei due meccanismi è trascurabile
#### Adimensionalità del parametro $C^*$
La concentrazione adimensionale $C^*$, definita come: $$C^* = \frac{C}{C_{0}}$$è, per costruzione, una **quantità adimensionale**. Di conseguenza, anche ogni gruppo di parametri in cui $C^*$ compare deve essere privo di dimensioni fisiche. Questo vincolo è utile per costruire equazioni e confronti che abbiano senso fisico indipendentemente dall’unità di misura utilizzata.
#### Tempo di residenza: parametro $\tau$
Il simbolo $\tau$ rappresenta il **tempo di residenza** (detto anche _hold-up time_). È un parametro fondamentale nei bilanci di materia, in quanto misura **quanto tempo, in media, un soluto rimane all’interno del reattore**. Si tratta quindi di un **tempo caratteristico del sistema**, legato ai fenomeni di trasporto convettivo e alle proprietà del reattore stesso.
Le sue dimensioni sono quelle del tempo: $$[\tau] = T$$Il tempo di residenza può essere stimato, ad esempio, come: $$\tau = \frac{V}{Q}$$Dove:
- $V$ è il volume del reattore,
- $Q$ è la portata volumetrica del fluido
#### Costante cinetica $k$ e suo significato
Il parametro $k$ è la **costante cinetica** di una reazione chimica del **primo ordine**. Le sue dimensioni sono: $$[k] = T^{-1}$$Ciò significa che $k$ rappresenta una **velocità specifica di reazione**, ovvero il reciproco del tempo caratteristico della reazione.
#### Interpretazione del prodotto $k\tau$
Il prodotto adimensionale: $$k\tau$$rappresenta il **rapporto tra due velocità caratteristiche**:
- la **velocità con cui il fluido si muove** attraverso il reattore (relativa al tempo di permanenza),
- la **velocità con cui la reazione chimica avviene** (relativa alla costante cinetica).
In altre parole, questo parametro confronta **quanto tempo il reagente trascorre nel reattore** con il **tempo necessario affinché la reazione si completi**.
- Se $k\tau \gg 1$: la reazione è molto veloce rispetto al tempo di residenza $\rightarrow$ il sistema avrà conversioni elevate
- Se $k\tau \ll 1$: la reazione è lenta $\rightarrow$  il fluido esce prima che la reazione abbia avuto luogo in modo significativo. 
##### Importanza di $k\tau$ per il comportamento del reattore
Questo parametro sarà **centrale** nell’analisi congiunta di **trasporto fisico e reazione chimica**. A seconda del valore di $k\tau$, cambieranno i **profili di concentrazione** all'interno del reattore, influenzando conversioni, selettività e resa.
In sintesi:
- $\tau$ misura il **tempo disponibile alla reazione**
- $k$ misura la **prontezza della reazione** a consumare i reagenti
- $k \tau$ indica se la reazione riesce a procedere in modo significativo nel tempo disponibile. 
# Lezione 25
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

# Lezione 26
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
# Lezione 27
# Influenza delle condizioni al contorno nei fenomeni di trasporto
Quando si studia un profilo di concentrazione in una data regione, è fondamentale comprendere come esso dipenda dalla velocità con cui la materia viene trasportata all’esterno del sistema. Una volta imposta una **condizione al contorno**, la soluzione del problema cambia radicalmente. Questa condizione, infatti, stabilisce un legame diretto tra ciò che accade in un punto remoto del sistema e ciò che osserviamo localmente.
È un aspetto essenziale nei processi di **trasporto accoppiato a reazione**, come vedremo più avanti. Ad esempio, se si lavora in laboratorio per analizzare sistemi complessi in ambito biologico o chimico, si noterà che la velocità di trasporto può influenzare profondamente la dinamica della reazione.
## Resistenze e velocità di trasporto
In processi biologici come l’adesione delle piastrine su una superficie, la velocità con cui esse affondano o si legano alla piastra dipende dalla resistenza al trasporto nella fase liquida. Se questa resistenza aumenta, anche la velocità richiesta per mantenere il flusso costante deve aumentare.
Questa dinamica si traduce in un incremento della velocità di trasporto della materia, soprattutto nella zona liquida adiacente alla superficie. Ne consegue che
> **Maggiore è la resistenza, maggiore deve essere la velocità di trasporto

Tale relazione evidenzia una problematica comune nei fenomeni di trasporto: **la necessità di adattare il sistema in funzione della resistenza incontrata**.
## Ruolo fisico delle condizioni al contorno
Spesso si considera la **condizione al contorno** come un mero artificio matematico utilizzato per risolvere l'equazione analitica. Tuttavia, essa ha un significato fisico ben preciso e non può essere ignorata. Il suo ruolo è cruciale nella definizione della realtà fisica del sistema. Vorrei che questo concetto fosse assimilato profondamente: **la matematica non è fine a sé stessa, ma riflette la realtà fisica del problema**.
# Meccanismi di trasporto nei sistemi biologici
Nel nostro percorso di studio dei fenomeni di trasporto, abbiamo inizialmente considerato il **trasporto della materia attraverso mezzi omogenei**, come un'unica fase fluida o solida. In particolare, ci siamo concentrati su sistemi in cui il trasporto avviene per **diffusione**, un processo lento ma fondamentale per il bilancio di materia.
Successivamente, abbiamo esteso l’analisi al caso in cui il trasporto avviene **attraverso un’interfaccia tra due fasi diverse**, affrontando meccanismi misti che combinano diffusione e convezione.
## Dal modello ideale alla complessità della realtà biologica
Dopo aver trattato modelli relativamente semplici, passiamo ora a considerare sistemi **più realistici e complessi**, tipici degli ambienti biologici o ingegneristici nei quali potreste trovarvi a lavorare. Parliamo dunque di fasi non più perfettamente omogenee, ma caratterizzate da strutture fisiche complesse, come quelle presenti nei tessuti biologici o nei vasi sanguigni.
Ricordiamo che, in generale, abbiamo imparato a **scrivere equazioni di bilancio della materia** per descrivere come essa venga trasportata all’interno di una fase. Tali equazioni assumono la forma generale: $$\frac{\partial C}{\partial t} + \nabla \cdot (\vec{J}) = R$$Dove:
- $C$ è la concentrazione della specie
- $\vec{J}$ è il flusso della specie
- $R$ rappresenta eventuali termini di reazione o produzione
### Trasporto convettivo, diffusivo e misto
Abbiamo analizzato come, oltre alla diffusione, possano intervenire anche **fenomeni convettivi**, specialmente quando il fluido è in movimento. In questi casi, il trasporto di materia è influenzato dalla velocità del fluido, generando un **mescolamento** che può aumentare o ridurre la resistenza al trasporto.
Questo tipo di trasporto combinato viene talvolta chiamato **trasporto di specie**, ed è caratterizzato da un'interazione complessa tra i gradienti di concentrazione e i moti del fluido. Tuttavia, anche in questi scenari, la fase attraverso la quale avviene il trasporto veniva considerata ancora **omogenea**.
### Strutture biologiche e trasporto multistrato
Quando si passa allo studio di strutture reali come **cellule o tessuti biologici**, la semplicità delle fasi omogenee non è più sufficiente. Ad esempio, nel caso di una cellula, anche adottando il modello a mosaico fluido per la membrana, ci si trova comunque di fronte a una **struttura complessa e dinamica**, regolata da canali selettivi e processi di attivazione.
In ambito fisiologico, il **trasporto attraverso le pareti dei vasi sanguigni** è un esempio paradigmatico. Queste pareti non sono uniformi, ma sono costituite da **strati multipli** con caratteristiche differenti: cellule endoteliali, matrici extracellulari, e vari livelli di permeabilità.
## Tipologie di meccanismi di trasporto nelle pareti vascolari
I **meccanismi di trasporto** che possono verificarsi attraverso le pareti dei vasi sanguigni sono molteplici. Tuttavia, per semplificare l’analisi, ci concentriamo inizialmente su quelli **passivi**, ovvero meccanismi che non richiedono un dispendio energetico da parte della cellula. Questi comprendono:
- **Diffusione semplice**, per gradienti di concentrazione.    
- **Filtrazione** attraverso pori e fenditure intercellulari.
- **Trasporto facilitato passivo**, in presenza di proteine canale (non trattato in dettaglio qui).
Escludiamo per ora:
- Il **trasporto attivo**, in cui proteine trasportatrici utilizzano energia per spostare le sostanze.
- La **endocitosi**, con formazione di vescicole per inglobare molecole di grandi dimensioni.
### Classificazione delle pareti vascolari
Le **pareti vascolari** si distinguono in base alla loro struttura e funzione. Ad esempio:
- **Capillari continui**: costituiti da **un singolo strato di cellule endoteliali** unite da giunzioni strette. Presentano una permeabilità molto limitata.
- **Capillari fenestrati**: hanno **aperture (fenestrature)** che permettono il passaggio di molecole di dimensioni maggiori. Si trovano, ad esempio, nei reni e negli organi endocrini.
- **Capillari sinusoidali (discontinui)**: presentano **ampie fenditure intercellulari**, permettendo il passaggio anche di cellule. Tipici del fegato e del midollo osseo.
Questi ultimi rappresentano i casi in cui il trasporto è più marcato e variegato.
### Applicazioni: trasporto di farmaci e depurazione del sangue
Un esempio pratico e rilevante è il trasporto di farmaci o la **rimozione di tossine dal sangue**. In questo caso, è fondamentale saper descrivere il trasporto attraverso la parete vascolare, che può richiedere la diffusione attraverso più strati di tessuto o l'attraversamento di strutture specializzate.
Tali processi diventano cruciali in applicazioni come:
- **Somministrazione farmacologica controllata**.
- **Dialisi** per la rimozione di sostanze tossiche.
- **Ossigenazione extracorporea**.
#### Trasporto in strutture complesse: estensione dei modelli
Nel laboratorio avete potuto osservare due esempi pratici, dai quali emerge chiaramente la **complessità strutturale** delle matrici coinvolte nel trasporto di materia. Con l’eccezione di casi specifici, come ad esempio certe matrici cellulosiche (ad esempio l’uranio nella base cellulosica), la maggior parte delle strutture biologiche e ingegneristiche si presentano come **fortemente eterogenee**.
Sorge quindi una domanda fondamentale: **possiamo estendere i modelli che abbiamo studiato finora anche a queste strutture?**  
La risposta è **sì**, ma dobbiamo confrontarci con nuovi elementi strutturali e concettuali.
#### Strutture vascolari: eterogeneità e strati concentrici
I vasi sanguigni, come i capillari e le arterie, sono formati da **strati concentrici** rispetto al loro asse. Ciascuno di questi strati presenta caratteristiche differenti, risultanti dalla **presenza combinata di cellule e matrice extracellulare**.
Tali strutture possono essere descritte — come avrete modo di approfondire nello studio dei biomateriali — come **sistemi costituiti da cellule incorporate in una matrice fibrosa**, dove le fibre possono essere costituite da:
- **Collagene**
- **Elastina**
- **Polisaccaridi**
Questi elementi rappresentano **ostacoli strutturali** per il trasporto della materia.
#### Concetto di tortuosità nei mezzi porosi
Immaginate ora una particella — una “pallina” — che deve attraversare questa matrice per giungere da un punto all’altro. La presenza di fibre e ostacoli non le consente di muoversi in linea retta. Essa sarà costretta a **deviare continuamente il percorso**, talvolta urtando gli ostacoli, retrocedendo o bloccandosi temporaneamente. Questo comporta un **cammino più lungo e tortuoso**, rispetto a quello che seguirebbe in un mezzo omogeneo.
Questo fenomeno è noto come **tortuosità**, e influisce direttamente sulla **resistenza al trasporto** e sull’efficienza del processo diffusivo.
#### Dimensioni fisiche delle strutture e resistenze locali
Anche le dimensioni fisiche delle strutture coinvolte giocano un ruolo cruciale. Ad esempio:
- Lo spessore della **parete di un capillare** è dell’ordine di **una frazione di micrometro**.
- La **membrana basale**, che spesso accompagna queste strutture, è ancora più sottile.
Nel considerare il trasporto attraverso questi strati, dobbiamo tenere conto della loro **composizione, spessore e porosità**, per poi estendere i modelli esistenti e costruire un **modello di resistenza equivalente**.
Questo permette di valutare:
- La **velocità massima** di trasporto
- La **velocità minima** o limitante
- L’influenza di **condizioni fisiologiche o patologiche**
#### Patologie e alterazioni del trasporto nei tessuti
Un caso di grande rilevanza clinica è rappresentato dall’**ipertensione arteriosa**, una patologia cronica e progressiva che compromette seriamente le proprietà di trasporto delle pareti dei vasi sanguigni, in particolare dei capillari.
Questa condizione altera non solo la **mobilità dei soluti**, ma anche la **distribuzione dell’ossigeno e dei nutrienti** ai tessuti. Le zone terminali del corpo — cervello, occhi, arti e perfino gli organi genitali — ne risultano particolarmente colpite, portando a conseguenze neurologiche e degenerative.
#### Limiti dei modelli passivi: verso il trasporto attivo
Nei sistemi biologici esistono anche **meccanismi di trasporto attivo**, i quali non rispettano la semplice regola del gradiente di concentrazione. In tali casi, la sostanza può essere trasportata **contro gradiente**, cioè da zone a concentrazione più bassa verso quelle a concentrazione più alta, grazie all’azione di proteine trasportatrici che consumano energia.
Per i modelli passivi, il flusso $\vec{J}$ è dato dalla legge di Fick: $$\vec{J} = - D \nabla C$$Dove:
- $D$ è il coefficiente di diffusione
- $\nabla C$ è il gradiente di concentrazione
Nel caso di **trasporto attivo**, invece, la relazione tra flusso e concentrazione non è più lineare e dipende da **meccanismi biochimici specifici**, come il legame a recettori o l’utilizzo di ATP.
Nonostante la complessità crescente dei sistemi reali, la chiave rimane la stessa: **descrivere correttamente il flusso di materia**. Tutti i modelli, anche i più avanzati, partono dall’equazione di bilancio di materia: $$\frac{\partial C}{\partial t} + \nabla \cdot \vec{J} = R$$A cambiare, nel passaggio da sistemi semplici a sistemi complessi, è solo **la forma del flusso** $\vec{J}$, che dovrà tener conto delle interazioni della specie trasportata con la matrice, con la membrana, o con strutture cellulari attive.
### Classificazione delle forze spingenti nel trasporto di materia
Nel contesto del trasporto attraverso membrane biologiche o sintetiche, è fondamentale identificare e **classificare correttamente la forza spingente** che origina il flusso di materia. Le forze spingenti possono variare notevolmente in base al tipo di meccanismo coinvolto.
Ad esempio, nel caso della **transcitosi**, il trasporto avviene mediante meccanismi cellulari complessi, tra cui:
- **Endocitosi tramite caveole**: invaginazioni della membrana che inglobano il soluto.
- **Canali ionici**: regolati da segnali di membrana, come la differenza di potenziale elettrico.
Tuttavia, è importante sottolineare che questi modelli sono validi **solamente in assenza di effetti elettrostatici o elettromagnetici**. Qualora tali effetti siano presenti, sarà necessario **introdurre una nuova forza spingente**, modificando l’approccio matematico e fisico alla descrizione del sistema.
#### Limiti e applicazione contestuale dei modelli
I modelli studiati fino a questo punto rappresentano una **semplificazione utile**, ma devono essere adattati **caso per caso** in base alla specificità del sistema biologico. Conoscendo bene l’anatomia e la fisiologia, sarà possibile applicare le formule con consapevolezza, ottenendo **stime d’ordine di grandezza** per molte delle grandezze ingegneristiche rilevanti.
#### Permeabilità e resistenza al trasporto
Finora, la **permeabilità** è stata considerata come l’inverso della resistenza al trasporto.  
Tuttavia, per sistemi reali ed eterogenei, **non basta valutare la velocità con cui un soluto attraversa una membrana**: serve anche comprendere **quanto esso si distribuisce tra le fasi**.
In questo contesto, abbiamo introdotto un parametro chiave: il **coefficiente di partizione** $K$, che rappresenta la **propensione del soluto a distribuirsi tra due fasi con differenti proprietà chimico-fisiche**, come nel caso del passaggio tra una fase idrofila e una idrofoba: $$K = \frac{C_{\text{fase 1}}}{C_{\text{fase 2}}}$$Dove $C_{\text{fase}}$ è la concentrazione del soluto nella rispettiva fase, assumendo equilibrio. 
## Concetto di selettività
Quando il trasporto avviene attraverso **strutture eterogenee** — come una membrana composta da più strati, canali o pori — entra in gioco un nuovo concetto: la **selettività**.
La **selettività** esprime la capacità di una struttura di **permettere il passaggio solo ad alcune specie chimiche**, in base a:
- dimensioni molecolari,
- polarità,
- carica elettrica,
- interazioni chimico-fisiche.
A differenza del solo coefficiente di partizione, la selettività agisce anche come **barriera discriminante**, **non solo regolando il flusso**, ma **bloccando completamente** il passaggio di alcune specie.
### Fenditure intercellulari e barriere biologiche
Un esempio emblematico di selettività biologica si trova nelle **fenditure intercellulari** tra cellule endoteliali, presenti nella parete dei capillari. Queste strutture hanno una dimensione tipica di **6–7 nanometri**, sufficiente per il passaggio di piccole molecole e ioni, ma **non di proteine**.
Il motivo è fisiologico: trattenere le proteine nel compartimento sanguigno consente di mantenere **il bilancio osmotico**. Le proteine, infatti, esercitano una **pressione osmotica colloidale** che impedisce all'acqua di diffondere liberamente verso l’esterno, preservando il volume del sangue e prevenendo l’edema: $$\Pi = RTC$$Dove:
- $\Pi$ è la pressione osmotica
- $R$ è la costante dei gas
- $T$ la temperatura assoluta
- $C$ la concentrazione delle proteine plasmatiche. 
#### Accoppiamento tra trasporto di soluti e trasporto di fluidi
Per la prima volta, affrontiamo **il legame diretto tra trasporto di massa e trasporto di fluido**.  
Sebbene possano avvenire separatamente, nei sistemi reali sono spesso **accoppiati**.  
Ci sono casi in cui:
- il fluido trascina con sé i soluti (trasporto convettivo),
- oppure i soluti si muovono per diffusione indipendentemente dal fluido.
Pertanto, nel modellare il comportamento di un sistema, occorrerà considerare:
- **quando questi due fenomeni sono accoppiati**,
- **quando possono essere trattati separatamente**.
Il concetto di **selettività** assume un ruolo centrale nella descrizione del trasporto in strutture eterogenee. 
Essa è determinata da una combinazione di:
- **dimensione dei pori o canali**,
- **interazioni molecolari specifiche**,
- **caratteristiche fisiche e chimiche della parete**.
Questo approccio è particolarmente importante anche per **sistemi sintetici**, come membrane ingegnerizzate, filtri molecolari o dispositivi di rilascio controllato.
### Dal modello omogeneo al sistema eterogeneo
Il nostro obiettivo è studiare come le **pareti biologiche** o **sintetiche** possano svolgere una funzione selettiva, simile a una **membrana diffusiva**, permettendo o limitando il passaggio di soluti. Per farlo, dobbiamo costruire un **modello di riferimento** che parta dai casi semplici di **fasi omogenee**, e che sia estendibile a **sistemi eterogenei**.
Ma cosa intendiamo con _eterogeneo_?  
Un esempio chiaro è il **sangue**: esso è un **sistema bifasico**, formato da:
- una **fase liquida** (plasma),
- una **fase solida** (cellule ematiche come globuli rossi, bianchi e piastrine).
Queste fasi sono **fisicamente distinte** e **non completamente mescolabili**, rendendo il sangue un **sistema eterogeneo complesso**.
### Mobilità e proprietà di trasporto in sistemi eterogenei
Nei sistemi eterogenei, il trasporto di massa avviene sotto l’azione di **differenze di potenziale**, ad esempio una **differenza di pressione** o **di concentrazione**.
In queste condizioni, le **proprietà di trasporto** dipendono non solo da:
- **dimensioni e forma molecolare**,
- **carica elettrica**,
- **mobilità**,
ma anche da:
- **interazioni chimico-fisiche** tra il soluto e la matrice solida o liquida attraversata.
Dobbiamo quindi tener conto di queste interazioni, che modificano il comportamento del sistema rispetto a un mezzo omogeneo.
### Rappresentare l'eterogeneità: frazioni volumetriche
Per modellare un sistema eterogeneo, possiamo quantificare la presenza delle diverse fasi mediante **frazioni volumetriche**. In particolare:
- La **frazione volumetrica dei solidi**: $$\epsilon_{s} = \frac{V_{\text{solidi}}}{V_{\text{totale}}}$$
- La **frazione volumetrica dei fluidi**: $$\epsilon_{f} = \frac{V_{\text{fluido}}}{V_{\text{totale}}}$$
- Nel caso di **strutture porose**, come le fenditure intercellulari: $$\epsilon_{p} = \frac{V_{\text{vuoti}}}{V_{\text{totale}}}$$
Queste grandezze descrivono la **distribuzione spaziale delle fasi** e sono fondamentali per calcolare le proprietà medie di trasporto del sistema.
#### Estensione dell'equazione di Darcy a sistemi porosi
Nel modello di tubo omogeneo, abbiamo descritto il **trasporto netto di massa** attraverso un condotto, ad esempio con l’**equazione di Darcy**. Tuttavia, in un sistema con **struttura eterogenea e porosa**, la situazione è più complessa: abbiamo **molteplici microcanali o pori**, distribuiti nello spazio.
La legge di Darcy si può generalizzare per valutare il flusso medio attraverso una struttura eterogenea: $$Q = -K \cdot A \cdot \frac{\Delta P}{\mu \cdot L}$$Dove:
- $Q$ è il flusso volumetrico netto
- $K$ è la **permeabilità del mezzo poroso**
- $A$ l'area della sezione
- $\Delta P$ è la differenza di pressione
- $\mu$ è la viscosità del fluido
- $L$ è la lunghezza del percorso
La **permeabilità** $K$ misura **quanto la struttura oppone resistenza al passaggio del fluido**, ed è influenzata dalla geometria interna, dai pori, dalla tortuosità e dalla frazione volumetrica.
### Selettività: nuovo fattore nel modello
Oltre alla permeabilità, nei sistemi eterogenei entra in gioco un altro parametro chiave: la **selettività**.
La selettività rappresenta la **capacità di una struttura di discriminare** tra diversi soluti. Anche soluti che condividono lo stesso meccanismo di trasporto (es. diffusione) possono avere:
- **Coefficienti di diffusione differenti**,
- **Ritardi differenti nel passaggio**,
- **Possibilità diverse di essere trattenuti o bloccati**.
Questa selezione dipende da proprietà fisiche e chimiche della **fase ospite** e della **fase ospitata**.
### Diffusione in sistemi eterogenei
Nei sistemi omogenei, la **mobilità del soluto** è descritta da un **coefficiente di diffusione dinamico**: $$D = \frac{\langle x^2 \rangle}{2t}$$Tuttavia, nei sistemi eterogenei, la diffusione è ostacolata da barriere fisiche e interazioni chimiche. Pertanto, è utile introdurre un **coefficiente di diffusione efficace** $D_{\text{eff}}$, che tiene conto anche della struttura: $$D_{\text{eff}} = D \cdot \epsilon_{p} \cdot \tau^{-1}$$Dove:
- $\epsilon_{p}$ è la porosità (frazione volumetrica dei vuoti)
- $\tau$ è la **tortuosità** del mezzo. 
Abbiamo visto che per descrivere correttamente il trasporto in sistemi eterogenei è necessario:
1. Calcolare le **frazioni volumetriche** delle fasi coinvolte.
2. Determinare la **permeabilità** per modellare il flusso netto di fluido.
3. Considerare la **selettività**, come filtro tra specie diverse.
4. Rivedere la definizione di **mobilità** attraverso $D_{\text{eff}}$
Tutti questi concetti servono a costruire un **modello realistico di trasporto**, fondamentale per applicazioni in **biomedicina**, **ingegneria dei materiali** e **scienze ambientali**.
#### Strutture complesse e mobilità del soluto
Nel trattare i fenomeni di trasporto in sistemi reali, spesso ci troviamo di fronte a **strutture complesse**, composte da:
- cellule,
- componenti solidi,
- colloidi.
Queste componenti convivono all'interno di una **fase apparentemente continua**, ma rendono il sistema eterogeneo e più difficile da descrivere. Per rappresentare correttamente il trasporto, dobbiamo quindi **tenere conto di tutte queste fasi e interazioni**.
#### Diffusione effettiva e permeabilità diffusiva
Quando si analizzano sistemi complessi o porosi, come quelli in cui è presente del **gas** o **soluzioni all'interno di materiali**, è utile introdurre un parametro più rappresentativo del comportamento reale: il **coefficiente di diffusione effettivo** $D_{\text{eff}}$, oppure la **permeabilità diffusiva**, un parametro macroscopico che tiene conto della struttura e delle limitazioni geometriche.
### Concetto di Sieving (setaccio molecolare)
Un’altra proprietà fondamentale è la **selettività strutturale**, spesso rappresentata attraverso il concetto di **sieving** (dal verbo inglese _to sieve_, setacciare).  
Una **struttura porosa** o **membrana selettiva** agisce come un **setaccio molecolare**:
- consente il passaggio di alcune specie (in base alla **dimensione**, **forma** o **carica**),
- trattiene altre.
Questo comportamento è alla base della **filtrazione selettiva**: la **membrana** funziona come un filtro che discrimina in base alle proprietà del soluto.
#### Esempio: membrana track-etched
Un esempio rilevante è rappresentato dalla **membrana track-etched**, una membrana sintetica nella quale i **pori** vengono generati mediante **bombardamento elettronico** ad alta energia. Il processo:
1. Danneggia la struttura in corrispondenza dei punti d’impatto degli elettroni.
2. Crea **canali di dimensioni controllate e regolari**.
3. Viene completato tramite **attacco chimico selettivo**, che apre i pori in modo uniforme.
Il risultato è una **membrana con pori omogenei**, utile per testare e calibrare le proprietà di trasporto in condizioni ideali.
#### Applicazione della legge di Fick a sistemi eterogenei
Nonostante la complessità della struttura, si continua ad adottare la **legge di Fick** per descrivere il flusso diffusivo: $$J = -D \frac{dC}{dx}$$In questo contesto, però, il **coefficiente di diffusione** $D$ deve essere **modificato** per tener conto della reale **disponibilità della superficie** e della **struttura interna**.
Nella forma semplificata, la portata diffusiva è: $$\dot{N} = J \cdot A = - D \cdot A \cdot \frac{dC}{dx}$$Tuttavia, nei sistemi porosi **non tutta la superficie A è effettivamente disponibile** al trasporto. Questo porta all’introduzione di **fattori correttivi**, come vedremo nel prossimo paragrafo.
#### Influenza della struttura: frazione di area e tortuosità
Il primo effetto evidente di una **struttura porosa** è che **solo una parte dell’area teorica** è effettivamente attraversabile. Non tutto il materiale è permeabile, perché il soluto può attraversare solo i pori.
Si introduce quindi il **fattore di porosità** ε, che rappresenta la **frazione di area disponibile** al trasporto rispetto all’area totale: $$D_{\text{eff}} = D \cdot \epsilon$$Inoltre, i **pori non sono perfettamente rettilinei**: la geometria reale è **tortuosa**, e le molecole devono percorrere un **cammino più lungo e irregolare**. Questo riduce ulteriormente l’efficacia del trasporto.
Si definisce così: $$D_{\text{eff}} = D \cdot \frac{\epsilon}{\tau}$$Dove:
- $\epsilon$ = porosità (frazione di vuoti)
- $\tau$ = tortuosità (lunghezza reale del percorso / distanza geometrica)
#### Rappresentazione della mobilità in mezzi porosi
Il **coefficiente di diffusione effettivo** è dunque una misura della **mobilità ridotta** della specie all’interno del mezzo poroso. Le limitazioni derivano da:
- **pori non rettilinei**,
- **dimensioni limitate dei canali**,
- **ostruzioni geometriche**.
Questo significa che anche se il soluto ha un alto coefficiente di diffusione in fase libera $D$, in un mezzo eterogeneo la sua mobilità sarà **inferiore**: $$D_{\text{eff}} < D$$Attraverso l’uso di:
- **porosità** ε,
- **tortuosità** τ,
- **concetti di setaccio molecolare (sieving)**,
è possibile estendere le leggi classiche della diffusione a **strutture complesse e realistiche**, mantenendo un approccio rigoroso ma adattabile.
Le **equazioni restano formalmente le stesse**, ma i **parametri fisici** devono essere **rivalutati e modificati** in base alla struttura osservata. Questo è il ponte tra la **teoria dei fenomeni di trasporto** e la **descrizione ingegneristica di sistemi reali**.
#### Percorso effettivo del soluto: effetto della struttura porosa
La presenza di **pori** o **canali irregolari** all'interno di una struttura modifica significativamente il percorso che una particella deve compiere per attraversarla. In un mezzo omogeneo, il **cammino medio** del soluto coincide con la **distanza geometrica minima** tra i due lati del sistema. Tuttavia, nei mezzi eterogenei, il soluto è costretto a seguire percorsi più lunghi e complessi, deviando continuamente a causa degli ostacoli presenti.
Questa **deviazione del percorso** è quantificata attraverso il **coefficiente di tortuosità**, che viene inserito nel denominatore del coefficiente di diffusione effettivo. Se indichiamo con $L$ la distanza geomtrica e con $L_{\text{eff}}$ la lunghezza effettiva del percorso, la **tortuosità** $\tau$ è definita come: $$\tau = \frac{L_{\text{eff}}}{L}$$Pertanto, il **coefficiente di diffusione effettivo** risulta: $$D_{\text{eff}} = \frac{D}{\tau}$$
#### Effetto della geometria irregolare dei pori
Un altro elemento critico è rappresentato dalla **geometria irregolare** dei pori. Essi **non hanno tutti le stesse dimensioni** e presentano:
- **restringimenti**,
- **allargamenti**,
- **percorsi ramificati**.
Quando una molecola entra in un poro, **tende a muoversi in linea retta**, ma la struttura complessa può **indurre deviazioni**, rallentamenti e perfino **inversioni di direzione**. Questo comportamento è simile a un **attrito addizionale** o a un ostacolo dinamico.
#### Effetto sterico: interazione tra soluto e parete del poro
Un ulteriore effetto che rallenta il trasporto è di natura **sterica**, cioè dipende dalle **dimensioni relative** del soluto rispetto a quelle del poro. Per descrivere questo fenomeno, si introduce il **fattore di restrizione sterica** $\omega_{r}$, funzione del rapporto tra: 
- $r_{s}$: il **raggio del soluto**
- $r_{p}$: il **raggio del poro**
All'aumentare del rapporto $\frac{r_{s}}{r_{p}}$ il **movimento del soluto è ostacolato** in misura crescente. Il coefficiente $\omega_{r}$ **è minore di 1** e moltiplica il coefficiente di diffusione effettivo: $$D_{\text{eff}} = D \cdot \omega_{r}$$
#### Esclusione di molecole grandi: fattore di partizione sterico
Oltre al rallentamento del movimento, può avvenire un’effettiva **esclusione** del soluto dai pori. Se il soluto è troppo grande rispetto all’apertura disponibile, **non riesce nemmeno a entrare**. Questo fenomeno è rappresentato da un **coefficiente di esclusione sterico**, detto anche **fattore di partizione geometrico**, indicato con $K_{g}$
Questo parametro è simile, formalmente, al **coefficiente di partizione termodinamico**, ma deriva **da effetti geometrici e non da affinità chimica**: $$K_{g} = \frac{\text{numero di molecole che entrano nei pori}}{\text{numero totale di molecole incidenti}}$$Il coefficiente di diffusione totale è quindi ulteriormente ridotto: $$D_{\text{eff}} = D \cdot \omega_{r} \cdot K_{g}$$
#### Valutazioni sperimentali del coefficiente di diffusione
In molti casi, **stimare analiticamente** i valori di $\omega_{r}$ e $K_{g}$ è complesso. Per questo motivo, spesso si procede in modo **sperimentale**, confrontando:
1. Il **coefficiente di diffusione in acqua** $D_{\text{H}_{2}O}$
2. Il **coefficiente di diffusione in membrana** $D_{m}$
La riduzione viene quindi espressa empiricamente: $$D_{m} = D_{H_{2}O} \cdot \phi$$Dove $\phi < 1$ rappresenta il **fattore correttivo globale**, che può includere:
- tortuosità,
- porosità,
- restrizione sterica,
- esclusione.
#### Difficoltà sperimentali nella stima dei parametri
Non sempre è possibile determinare con precisione i valori di $\tau, \omega_{r}$ o $K_{g}$, a causa della **complessità strutturale delle membrane** e delle **difficoltà sperimentali**. In certi casi, si utilizzano **modelli semplificati**, oppure si ignorano alcuni parametri, accettando un **margine di errore** nella stima di $D_{\text{eff}}$
#### Problemi nei sistemi biologici: caso del sangue e dei tessuti
In sistemi reali come il **sangue** o i **tessuti biologici**, la situazione è ancora più complessa. Le dimensioni dei pori possono variare ampiamente e possono essere **comparabili o addirittura inferiori** a quelle del soluto da trasportare (come proteine o farmaci). Questo introduce forti **effetti di esclusione**, rendendo necessaria una modellazione raffinata del trasporto.
In questi casi, si continua a utilizzare la **legge di Fick** come struttura base, ma tutti i **parametri devono essere adattati** al contesto microscopico e mesoscopico.
In sintesi, nei mezzi porosi e strutturati, il **trasporto di massa per diffusione** deve essere ricalibrato mediante l’introduzione di:
- **tortuosità** $\tau$
- **restrizione sterica** $\omega_{r}$
- **coefficiente di esclusione** $K_{g}$
- **porosità** $\epsilon$
Il modello complessivo del **coefficiente di diffusione effettivo** diventa: $$D_{\text{eff}} = D \cdot \frac{\epsilon}{\tau} \cdot \omega_{r} \cdot K_{g}$$Questo approccio permette di **generalizzare il trasporto diffusivo** dai casi ideali ai sistemi reali, come tessuti, membrane sintetiche o materiali biocompatibili.
#### Struttura dei tessuti biologici: sistema eterogeneo complesso
All’interno di un **tessuto biologico**, non abbiamo a che fare con una fase continua omogenea. I tessuti sono costituiti da:
- **una matrice extracellulare** ricca di fibre (come collagene, elastina o glicoproteine),
- **cellule** immerse nella matrice,
- **fluido interstiziale** che permea lo spazio tra le strutture solide.
Questa composizione rende i tessuti **ambienti porosi e complessi**, nei quali il **trasporto di massa** non avviene in modo semplice o diretto come in una soluzione acquosa.
#### Effetto delle fibre: ostacolo fisico alla diffusione
La **matrice fibrosa** agisce come un **ostacolo fisico** al movimento del soluto. È come camminare in un fitto bosco: le molecole devono continuamente deviare il proprio percorso a causa della presenza delle fibre, rendendo il tragitto più tortuoso e rallentando il trasporto.
Per descrivere questo effetto, si introduce un **fattore correttivo di tipo sterico**, che riduce il coefficiente di diffusione originario. Questo coefficiente può essere pensato come un **coefficiente di partizione sterico** $K_{s}$​, che tiene conto dell’esclusione spaziale esercitata dalla matrice: $$D_{\text{eff}} = D \cdot K_{s}$$Dove:
- $D$ è il coefficiente di diffusione in fase libera (es. in acqua)
- $K_{s} < 1$ riflette impedimento sterico della matrice
#### Presenza del fluido interstiziale
Il **fluido interstiziale**, presente tra le fibre e le cellule, è la **fase liquida continua** del tessuto. Tuttavia, anche questo fluido è condizionato dalla struttura circostante: la **matrice fibrosa** e le **cellule** non solo riducono lo spazio disponibile, ma **modificano anche la viscosità apparente** e la **connettività geometrica**.
Per questo motivo, il coefficiente di diffusione nel fluido interstiziale di un tessuto sarà sempre **inferiore** rispetto a quello della stessa molecola in acqua pura.
#### Effetto delle cellule: ostacolo e membrana
Le **cellule** presenti nel tessuto agiscono in due modi:
1. **Come ostacoli solidi**: impediscono il passaggio libero delle molecole, comportandosi come barriere steriche.
2. **Come membrane permeabili**: per alcune sostanze (come l'ossigeno), le cellule **non rappresentano un blocco**, ma possono essere attraversate grazie alla loro permeabilità.
Questo doppio comportamento rende il sistema ancora più complesso da modellare. Alcuni soluti **passano facilmente attraverso** le cellule, altri **devono aggirarle**.
#### Riduzione complessiva del coefficiente di diffusione
Per tenere conto dell’effetto combinato di **matrice extracellulare e cellule**, si procede spesso con una **stima globale** del coefficiente di diffusione, riducendo quello in acqua di un **fattore empirico**: $$D_{\text{tessuto}} = D_{\text{acqua}} \cdot \phi$$Dove:
- $\phi \in [0.3, 0.7]$, a seconda del tipo di tessuto
Ad esempio, in molti casi, si assume un valore medio attorno al **63%**, ossia: $$D_{\text{tessuto}} \approx 0.63 \cdot D_{acqua}$$Tuttavia, è importante ricordare che questo valore è una **media approssimativa**, e può variare in funzione di:
- **tipo e densità cellulare**,
- **composizione della matrice extracellulare**,
- **dimensioni del soluto**.
Nei tessuti biologici, il trasporto di massa richiede l’integrazione di più fattori:
- **Ostacoli fisici** (fibre e cellule),
- **permeabilità selettiva** delle membrane cellulari,
- **composizione e struttura del fluido interstiziale**.
L'approccio teorico va quindi oltre la semplice applicazione della **legge di Fick**, includendo:
- **Fattori sterici** ($K_{s}$)
- **riduzioni empiriche** ($\phi$)
- **parametri strutturali** (tortuosità, porosità).
Tutti questi contribuiscono a definire il **coefficiente di diffusione effettivo**: $$D_\text{eff} = D \cdot \phi = D \cdot K_{s} \cdot \frac{\epsilon}{\tau}$$Questa rappresentazione ci permette di descrivere con maggiore accuratezza il **trasporto nei sistemi biologici reali**.
## Modello di Kedem-Katchalsky
Il trasporto di massa attraverso **barriere eterogenee**, come le membrane biologiche, è un processo complesso che **non può essere descritto con un solo meccanismo** (es. diffusione o convezione). L’unico approccio generale valido per qualsiasi tipo di membrana o barriera è quello sviluppato a partire dagli anni ’40 da **Kedem e Katchalsky**.
Katchalsky, chimico e scienziato israeliano, ha avuto un ruolo fondamentale nello sviluppo della **termodinamica dei processi irreversibili** applicata al trasporto in sistemi viventi.
### Due equazioni fondamentali per il trasporto attraverso membrane
Il modello di Kedem–Katchalsky introduce **due equazioni fondamentali** che descrivono:
#### Il flusso di solvente $J_{v}$
Il flusso di volume del solvente attraverso una membrana (es. acqua) è proporzionale alla differenza di pressione idrostatica e alla pressione osmotica indotta dai soluti: $$J_{v} = L_{p}(\Delta P - \sigma \Delta \Pi)$$dove:
- $J_v$​: flusso volumetrico di solvente $(\text{m}^3/\text{m}^2\cdot\text{s})$,
- $L_p$​: coefficiente di permeabilità idraulica $(\text{m}/\text{Pa}\cdot\text{s})$,
- $\Delta P$: differenza di pressione idrostatica,
- $\Delta \Pi$: differenza di pressione osmotica,
- σ: **coefficiente di riflessione**
#### Flusso di soluto $J_{s}$
Il flusso di massa del soluto tiene conto sia del **trasporto convettivo** (trascinamento con il solvente), sia della **diffusione** (dovuta a un gradiente di concentrazione): $$J_{s} = (1 - \sigma)C_{m}J_{v} + P_{s} \Delta C$$Dove:
- $C_{m}$: concentrazione media del soluto nella membrana (logaritmica tra i due lati),
- $P_{s}$: permeabilità diffusiva del soluto (m/s)
- $\Delta C$: differenza di concentrazione tra i due lati
#### Significato fisico del coefficiente di riflessione $\sigma$
Il **coefficiente di riflessione** $\sigma$ esprime la **capacità della membrana di respingere il soluto**: 
- Se $\sigma = 1$: la membrana è **perfettamente semipermeabile al soluto**: il soluto **non passa**
- Se $\sigma = 0$: la membrana è **completamente permeabile**: il soluto **passa liberamente**
Questo parametro influisce sia sul **trasporto convettivo del soluto**, sia sulla **pressione osmotica** percepita dal solvente.
#### Pressione osmotica ed effetti osmotici
La pressione oncotica $\Pi$ è generata da soluti **impermeabili alla membrana**. Se il soluto non attraversa la membrana ($\sigma = 1$), esso: 
- **aumenta la pressione osmotica**,
- **trattiene il solvente** sul lato in cui si trova,
- contribuisce al mantenimento dell’equilibrio idrico tra compartimenti.
Se invece $\sigma = 0$, il soluto **diffonde liberamente** e non genera differenza osmotica. 
#### Convenzione e diffusione: interazione tra i due meccanismi
Nel modello di Kedem–Katchalsky, il **trasporto per convezione** e per **diffusione** non sono indipendenti a livello microscopico.  
Infatti:
- La **convezione** modifica i profili di concentrazione,
- La **diffusione** agisce su questi profili modificati,
- Esiste un’interazione reciproca tra i due fenomeni.
Per questo motivo, la modellazione completa richiede di considerare una **concentrazione media**, spesso espressa come **media logaritmica** tra la concentrazione a monte e quella a valle della membrana.
### Riassunto dei parametri del modello
Il modello di Kedem–Katchalsky permette di **descrivere i fenomeni di trasporto in barriere eterogenee** utilizzando **tre soli parametri sperimentalmente accessibili**:
1. $L_{p}$: coefficiente di permeabilità idraulica:
   Misura quanto solvente passa sotto una differenza di pressione
2. $\sigma$: coefficiente di riflessione:
   Esprime quanto la membrana ostacola il passaggio del soluto
3. $P_{s}$: coefficiente di permeabilità diffusiva:
   Quantifica il trasporto di soluto per diffusione pura.
Questi parametri permettono di modellare sistemi **biologici, artificiali o ibridi**, integrando **meccanismi osmotici, convettivi e diffusivi** in un’unica formulazione coerente.
#### Utilità del modello nei fenomeni di trasporto
Il grande vantaggio delle equazioni di Kedem–Katchalsky è che:
- **semplificano la complessità fisica**,
- mantengono **un elevato rigore**,
- sono **applicabili sperimentalmente**.
Esse sono fondamentali per:
- modellare il trasporto nei **capillari biologici**,
- studiare la **dialisi** e altri dispositivi a membrana,
- comprendere fenomeni di **scambio tra compartimenti** cellulari o tessutali.
### Pressione osmotica: fondamenti e definizione
La **pressione osmotica** è una proprietà che deriva dalla presenza di soluti in una soluzione, ed è legata esclusivamente alla **concentrazione molare**, non alla massa o alle dimensioni delle molecole. Quando i soluti sono in concentrazioni **sufficientemente basse**, si può applicare la **legge di van’t Hoff**, che stabilisce: $$\Pi = RTC$$
Dove:
- $\Pi$: pressione osmotica
- $R$: costante universale dei gas
- $T$: temperatura assoluta 
- $C$: concentrazione molare del soluto
#### Interpretazione fisica della pressione osmotica
Immaginiamo di porre due soluzioni a diversa concentrazione salina ai lati di una **membrana semipermeabile**, che lascia passare solo il **solvente** (es. acqua), ma non i **soluti**.
Il sistema cerca di raggiungere un **minimo di energia libera**: ciò che avviene è che **l’acqua migra** dal compartimento a **bassa concentrazione** di soluti verso quello a **maggiore concentrazione**, per cercare di equilibrare le concentrazioni. Questo trasferimento di solvente genera un **dislivello idrostatico**, visibile in un sistema a U, ad esempio. Il dislivello si traduce in una pressione, chiamata **pressione osmotica**.
#### Pressione osmotica ed equilibrio
Nel punto di **equilibrio osmotico**, il flusso netto di acqua si arresta, perché la **pressione idrostatica** che si è creata controbilancia esattamente la spinta osmotica. In questo modo: $$\Delta P = \Pi$$cioè la differenza di pressione idrostatica compensa la pressione osmotica generata dalla differenza di concentrazione dei soluti.
#### Stima sperimentale della pressione osmotica e della permeabilità
Per stimare i parametri del trasporto attraverso una membrana, si procede spesso in modo sperimentale. 
Nel caso del flusso di solvente $J_{v}$, si misura la **portata volumetrica** che attraversa una **membrana semipermeabile** in presenza di una **differenza di pressione idrostatica** ma **in assenza di soluti** che vengano trattenuti. 
Si applica quindi: $$J_{v} = L_{p} \cdot \Delta P$$ottenendo una relazione lineare tra il flusso e la pressione. La **pendenza** della curva ottenuta sperimentalmente è il **coefficiente di permeabilità idraulica** $L_{p}$, espresso in: $$\left[ \frac{m}{Pa \cdot s} \right]$$
### Legge di Darcy e legge di Poiseuille: confronto e applicazioni
Il **flusso di solvente** attraverso una barriera porosa può essere descritto sia dalla **legge di Darcy** che dalla **legge di Poiseuille**, a seconda del livello di dettaglio.
#### Legge di Darcy (macroscopica)
$$J_{v} = \frac{K}{\mu} \cdot \frac{\Delta P}{L}$$Dove:
- $K$: permeabilità intrinseca della membrana
- $\mu$: viscosità del fluido
- $L$: spessore della barriera
#### Legge di Poiseuille (microscopica)
Applicando Poiseuille a ogni **poro cilindrico** della membrana, si ottiene: $$Q = \sum_{i} \frac{\pi r_{i}^4}{8\mu L}\Delta P$$La **permeabilità idraulica complessiva** è quindi **proporzionale al quadrato o alla quarta potenza** del raggio dei pori, e inversamente proporzionale alla viscosità e allo spessore della barriera.
#### Permeabilità diffusiva: misurazione
La **permeabilità diffusiva** $P_{s}$ di una membrana rappresenta la capacità di un soluto di attraversarla **per diffusione** sotto un gradiente di concentrazione: $$J_{s}^\text{diff} = P_{s} \cdot \Delta C$$Per misurarla:
1. Si applica una differenza di **concentrazione di soluto** ai lati della membrana.
2. Si misura il flusso di soluto nel tempo.
3. Si stima $P_{s}$ dal rapporto tra flusso osservata e gradiente applicato
#### Riepilogo dei parametri chiave nel trasporto attraverso membrane
I principali parametri sperimentali utilizzati per modellare il trasporto attraverso membrane selettive sono: 
- $L_{p}$: permeabilità idraulica (da differenza di pressione idrostatica)
- $P_{s}$: permeabilità diffusa (da differenza di concentrazione)
- $\sigma$: coefficiente di riflessione (capacità della membrana di trattare soluti)
Questi parametri consentono di modellare efficacemente il comportamento di membrane biologiche, sintetiche o ibride.
Le leggi di **Van’t Hoff**, **Darcy**, **Poiseuille** e **Kedem–Katchalsky** permettono di descrivere i fenomeni di trasporto nei sistemi reali in modo **complementare**. Esse tengono conto:
- della **struttura fisica della barriera**,
- della **viscosità e dimensione molecolare**,
- della **presenza o meno di soluti trattenuti**.
Questo approccio unificato è fondamentale per applicazioni in **ingegneria biomedica**, **scienza dei materiali**, **dialisi**, **drug delivery**, **filtrazione molecolare**, e molto altro.
#### Trasporto diffusivo in assenza di flusso convettivo
Per misurare esclusivamente il **trasporto diffusivo**, si può progettare un esperimento in cui **non vi sia trasporto netto di massa**, cioè: $$J_{v} = 0$$In questa condizione, si impone una **differenza di concentrazione** tra due lati di una barriera, e si misura la **velocità con cui il soluto attraversa la barriera** stessa, fino a raggiungere uno **stato stazionario**.
Nel caso più semplice, supponiamo che la barriera sia una **lastra piana** e omogenea. L’equazione del flusso diffusivo in regime stazionario, secondo la **legge di Fick**, diventa: $$J_{s} = -D_{\text{eff}} \cdot \frac{\Delta C}{\Delta x}$$Dove:
- $J_{s}$ è il flusso di soluto (mol/m^2 * s)
- $D_{\text{eff}}$: coefficiente di diffusione effettivo nella barriera
- $\Delta C$: la differenza di concentrazione
- $\Delta x$: spessore della barriera
##### Permeabilità diffusiva e area di scambio
In molti casi, l'**area effettiva di scambio** attraverso la quale avviene il trasporto non è nota o è difficile da determinare. In questi casi si preferisce misurare la **portata molare** $\dot{n}$ del soluto: $$\dot{n} = P_{s} \cdot A \cdot \Delta C$$Dove:
- $P_{s} = \frac{D_{\text{eff}}}{\Delta x}$ è il coefficiente di **permeabilità diffusiva**
- $A$ è l'area della barriera
Il prodotto $P_{s} \cdot A$ viene spesso misurato sperimentalmente come **parametro unico**, in particolare nei sistemi in cui l'area reale di trasporto è incerta
##### Coefficiente di riflessione $\sigma$ (Staverman)
Un parametro fondamentale nei sistemi in cui avviene **trasporto convettivo** è il **coefficiente di riflessione osmotica** $\sigma$, introdotto da **Staverman**. Questo coefficiente quantifica **la capacità della membrana di trattenere un soluto** durante il flusso di solvente: 
- Se $\sigma = 1$: soluto **completamente trattenuto**, nessun passaggio
- Se $\sigma = 0$: soluto **completamente permeabile**, passa liberamente
- Se $0 < \sigma < 1$: soluto **parzialmente trattenuto**
##### Coefficiente di Reiezione intrinseco
Il **coefficiente di riflessione** può essere stimato sperimentalmente attraverso il cosiddetto **coefficiente di reiezione intrinseco** $R$, che rappresenta la frazione di soluto che **non attraversa** la membrana: $$R = 1 - \frac{C_{p}}{C_{f}}$$Dove:
- $C_{p}$: concentrazione del soluto nel permeato
- $C_{f}$: concentrazione del soluto nel fluido alimentato
Il **complemento** di $R$ fornisce direttamente il valore di $\sigma$, **a condizione che il trasporto avvenga solo per convezione** (senza diffusione): $$\sigma = R \quad \text{(in condizioni ideali di sola convezione)}$$
#### Condizioni dell'esperimento per calcolare $\sigma$
Per ottenere una misura attendibile di σ:
- si impone un **flusso convettivo controllato**,
- si evitano gradienti di concentrazione significativi,
- si mantengono **condizioni di agitazione uniforme** su entrambi i lati della membrana per annullare la diffusione.
Si ottiene così un **profilo piatto di concentrazione** nella direzione ortogonale alla membrana, e la **misura di σ** riflette solo **le proprietà della membrana**.
#### Dipendenza intrinseca della reiezione
Il **coefficiente di reiezione intrinseco** deve dipendere solo:
- dalle **interazioni chimico-fisiche** tra soluto e membrana,
- dalle **caratteristiche strutturali** della membrana
Non deve dipendere da
- condizioni **fluidodinamiche esterne** (velocità del fluido, agitazione),
- modalità di distribuzione del soluto nella fase fluida.
Tuttavia, un’eccezione si ha se il **flusso di solvente è molto elevato**, e si crea una **polarizzazione di concentrazione** che può alterare le condizioni ideali.
#### Bilancio di materia per il soluto della membrana
Per comprendere la variazione di concentrazione attraverso una membrana, si può scrivere un **bilancio differenziale di materia**. Si considera un **volume di controllo differenziale** ortogonale alla direzione del flusso, e si assume un flusso combinato: $$\frac{d}{dx}(J_{\text{diff}} + J_{\text{conv}}) = 0$$Dove:
- $J_{\text{diff}} = -D_{\text{eff}} \cdot \frac{dC}{dx}$
- $J_{\text{conv}} = C(x) \cdot v(x)$
Questo approccio consente di modellare la **distribuzione della concentrazione** del soluto tra **monte** e **valle** della barriera, includendo sia **resistenza diffusiva**, sia **effetti convettivi**.
#### Equazione di Kedem-Katchalsky in forma differenziale
Il trasporto di soluto attraverso una membrana può essere descritto dalla **relazione di Kedem–Katchalsky**, che combina **trasporto diffusivo e convettivo**. In forma differenziale, l’equazione del flusso di soluto $J_{s}$ è: $$J_{s} = J_{v} \cdot C_{m}(1 - \sigma) + P_{s} \cdot \Delta C$$Dove:
- $J_{s}$ è il flusso di soluto
- $J_{v}$ è il flusso di solvente
- $C_{m}$ è la concentrazione media del soluto
- $\sigma$ è il **coefficiente di riflessione** (Staverman)
- $P_{s}$: permeabilità diffusiva
- $\Delta C$: differenza di concentrazione ai due lati della barriera
In **condizioni stazionarie**, si assume che non vi siano né accumulo né reazioni chimiche all’interno della membrana.
#### Relazione tra flusso e coefficiente di reiezione
Sfruttando la definizione sperimentale del **coefficiente di reiezione apparente** $R'$, si può collegare questo valore alla **concentrazione nel permeato** $C_{p}$ e alla **concentrazione a monte** $C_{f}$: $$R' = 1 - \frac{C_{p}}{C_{f}}$$Questa espressione può essere riorganizzata per esplicitare la **dipendenza di $R'$** dai parametri fisici del sistema e dal flusso: $$R' = \sigma \cdot \left( \frac{1-e^{-P'}}{P'} \right)$$Dove:
- $P' = \frac{J_{s}}{P_{s}}$
- $P'$ è il **numero di Péclet locale**, ovvero il rapporto tra il trasporto convettivo e quello diffusivo
##### Interpretazione del numero di Péclet $P'$
Il parametro $P'$ rappresenta la **relativa dominanza della convenzione rispetto alla diffusione** all'interno della barriera: $$P' = \frac{J_{v} \cdot \Delta x}{D_{\text{eff}}}$$
- Quando $P' \ll 1$, il **trasporto è dominato dalla diffusione**
- Quando $P' \gg 1$, il **trasporto è dominato dalla convenzione**
Nel caso limite in cui $P' \to \infty$, la funzione esponenziale tende a zero, quindi: $$R' \to \sigma$$Ciò significa che, a **flussi di solvente molto elevati**, il coefficiente di reiezione apparente $R'$ tende asintoticamente al valore reale della barriera, cioè $\sigma$
##### Stima sperimentale di $\sigma$ e $R'$
Nel caso opposto, se si desidera stimare $\sigma$ direttamente, si può usare la forma inversa della relazione: $$\sigma = \lim_{ P' \to \infty } R'$$
Per piccoli valor di $P'$, invece $R'$ tende a zero. Questo comportamento può essere rappresentato **graficamente** per confrontare i dati sperimentali e stimare i parametri della membrana
#### Importanza della non uniformità strutturale delle membrane
Nel caso reale, ad esempio in un **capillare biologico**, non tutti i pori o passaggi avranno lo **stesso diametro o permeabilità**. Le membrane biologiche contengono:
- **fenditure intercellulari non uniformi**,
- **pori di diverse dimensioni**,
- **zone con fenestrazioni o discontinuità**.
Pertanto, la **stima di un unico valore di** $\sigma$ può essere **non rappresentativa**. E' più realistico considerare una **distribuzione di valori**  per $\sigma, P_{s}$ o $R'$
#### Diagrammi di reiezione: metodo per caratterizzare le membrane
Per caratterizzare completamente una barriera, è utile testarla con **soluti di peso molecolare differente**, e misurare per ciascuno il **coefficiente di reiezione** $R'$. Si costruisce quindi un **diagramma sperimentale** detto **curva di reiezione molecolare**, in cui:
- sull'asse $x$: peso molecolare del soluto
- sull'asse $y$: coefficiente di reiezione intrinseco $R'$
La curva risultante descrive la **selettività molecolare** della barriera. Il punto in cui $R' \approx 0.5$ indica il **peso molecolare di cut-off**: oltre questo valore, la membrana trattiene in modo significativo i soluti.
#### Spettro di reiezione e selettività della membrana
Se i pori di una membrana fossero distribuiti **in modo uniforme** e con **dimensione costante**, il comportamento sarebbe estremamente selettivo: tutti i soluti con **peso molecolare inferiore** a una certa soglia attraverserebbero la membrana, mentre quelli più grandi verrebbero completamente trattenuti.
In realtà, la curva che descrive il **coefficiente di reiezione** in funzione del **peso molecolare del soluto** ha una forma **sigmoidea**: più la curva è “spanciata”, cioè poco ripida, **meno selettiva** è la membrana. Questa curva viene chiamata
- **Spettro del coefficiente di reiezione**
- oppure **spettro del coefficiente di riflessione (o di Staverman)**.
#### Nominal molecular weight cut-off (MWCO)
Nel caso delle **membrane sintetiche**, anziché riportare l’intera curva di reiezione, si fornisce spesso un solo parametro: il **Nominal Molecular Weight Cut-Off (NMWCO)**.
Questo rappresenta il peso molecolare di un soluto che viene trattenuto per una percentuale prestabilita, ad esempio:
- **90%** nelle applicazioni mediche (es. dialisi),
- **99.99%** in applicazioni industriali (es. filtrazione ultrapura).
#### Spettri tipici nelle membrane per emodialisi
In emodialisi, i **modelli di trasporto** si basano su rappresentazioni in cui il **soluto attraversa pori** di dimensioni predeterminate:
- Le **pareti** della membrana sono considerate **neutre**, prive di carica elettrica,
- Non vi sono **interazioni elettrostatiche** tra soluto e membrana,
- Il trasporto avviene per **convezione** e/o **diffusione** secondo le leggi viste.
Questo approccio permette di ottenere curve sperimentali e teoriche che descrivono la selettività della membrana nei confronti dei vari soluti.
#### Trasporto nei capillari: filtrazione e riassorbimento
Nel sistema capillare, il sangue scorre e incontra una **barriera semipermeabile** costituita dalle **pareti endoteliali**. Qui avvengono due fenomeni di trasporto:
1. **Filtrazione**: passaggio di fluido dal sangue al fluido interstiziale.
2. **Riassorbimento**: ritorno del fluido dal fluido interstiziale al sangue.
Questi fenomeni sono regolati da
- la **pressione idrostatica del sangue** $P_{\text{cap}}$
- La **pressione osmotica** $\Pi$
- E il coefficiente di **riflessione** $\sigma$, che riflette la capacità della parete capillare di trattenere le proteine
#### Stima della pressione osmotica
La pressione osmotica può essere calcolata come: $$\Pi = RT \sum_{i}C_{i}$$Dove:
- $R$ è la costante universale dei gas
- $T$ la temperatura assoluta
- $C_{i}$: la concentrazione molare di ciascun soluto osmoticamente attivo
Nel plasma, la **pressione osmotica** totale è attorno a **20 mmHg**, mentre nel fluido interstiziale è più bassa. Tuttavia, non tutti i soluti contribuiscono alla pressione osmotica effettiva, poiché alcune proteine **non riescono ad attraversare le pareti capillari**.
Per questo motivo si introduce il **coefficiente di riflessione osmotica** σ, che moltiplica la pressione osmotica nella legge del flusso netto.
### Bilancio delle pressioni nel capillare
#### Estremità arteriosa del capillare
- Pressione idrostatica $P_{\text{cap}}$​: 30–35 mmHg
- Pressione osmotica $\sigma \Pi_{\text{cap}}$​: ~20 mmHg (ridotta dal coefficiente σ)
- Pressione interstiziale $P_{\text{int}}$ ​: 0–3 mmHg
Il **flusso netto** del fluido sarà: $$J_{v} \propto (P_{cap} - P_{int}) - \sigma(\Pi_{\text{cap}} - \Pi_{\text{int}})$$Se questo valore è **positivo**, il fluido viene **filtrato** verso l’esterno del capillare.
#### Estremità venosa del capillare
- La pressione idrostatica scende (~10 mmHg),
- La pressione osmotica rimane relativamente stabile.
Qui, il bilancio può diventare **negativo**, e il fluido viene **riassorbito** nel capillare.
#### Importanza clinica: omeostasi dei fluidi
Questo equilibrio tra filtrazione e riassorbimento è essenziale per:
- il **mantenimento del volume plasmatico**,
- la **nutrizione dei tessuti**,
- la **rimozione dei cataboliti**,
- e la prevenzione di **edemi**.
Il meccanismo è strettamente regolato da:
- **proteine plasmatiche** (es. albumina),
- **permeabilità capillare**,
- **pressioni locali** e **composizione del tessuto**.
#### Filtrazione e riassorbimento nei capillari
Nel microcircolo, in particolare nei **capillari**, si verificano due fenomeni fondamentali:
- Alla **estremità arteriosa**: prevale la **filtrazione**, ovvero il passaggio di fluido dal sangue al **fluido interstiziale**.
- Alla **estremità venosa**: prevale il **riassorbimento**, ossia il ritorno del fluido dal comparto interstiziale al sangue.
Questo scambio è regolato dal bilancio tra **pressione idrostatica** e **pressione osmotica**.
Se la **pressione netta** è positiva: $$\Delta P_{\text{netta}} = P_{\text{cap}} - P_{\text{int}} - \sigma(\Pi_{\text{cap}} - \Pi_{\text{int}}) > 0$$allora il flusso sarà diretto **dal sangue verso l’interstizio**.
Se invece la differenza è negativa, il fluido verrà **riassorbito**.
> **Nota**: La portata filtrata non è uguale a quella riassorbita. Una parte del fluido interstiziale residuo verrà drenata dai **vasi linfatici**.
#### Differenze ci comportamento nei capillari specializzati
Diversi tipi di capillari (cerebrali, fenestrati, sinusoidali) hanno **coefficenti di permeabilità idraulica** $L_{p}$ diversi, che determinando la quantità di fluido filtrato o riassorbito. Ad esempio:
- Capillari cerebrali: $L_{p}$ molto basso -> barriera emato-encefalica
- Capillari glomerulari (renali) $L_{p}$ elevato -> alta permeabilità
- Sinusoidi epatici: alta permeabilità e bassa selettività
#### Comportamento dinamico: trasporto con accumulo
Finora si è assunto che la **concentrazione del soluto** nei fluidi a contatto con la membrana fosse costante e omogenea. Tuttavia, questa ipotesi **non vale in presenza di soluti macromolecolari** (es. proteine) **parzialmente trattenuti** dalla membrana.
Immaginiamo ora un esperimento:
##### Scenario
- A tempo $t = 0$, la membrana è pulita
- Si applica una **pressione transmembrana** per forzare il passaggio del fluido.
- Il solvente passa, ma **il soluto (proteina)** è **solo parzialmente permeabile**.
Inizialmente, il soluto si muove **per convezione** assieme al flusso di solvente: $$J_{s}^\text{conv} = J_{v} \cdot C$$Tuttavia, quando le molecole arrivano alla superficie della membrana, **una parte viene trattenuta**. Poiché il flusso continua, si verifica un **accumulo locale** di soluto sulla superficie della membrana.
#### Polarizzazione per concentrazione
Il continuo accumulo di soluto sulla superficie della membrana crea un **gradiente di concentrazione** inverso, che innesca un **flusso diffusivo opposto**: $$J_{s}^\text{diff} = -D \cdot \frac{dC}{dx}$$A questo punto, il **flusso totale di soluto** è dato dalla combinazione di convezione e diffusione: $$J_{s} = J_{s}^\text{conv} + J_{s}^\text{diff}$$Man mano che la **concentrazione aumenta**, il **flusso diffusivo cresce** fino a **bilanciare quello convettivo**. Quando si raggiunge l’equilibrio tra questi due contributi, si è instaurata una condizione **pseudo-stazionaria**. 
Il fenomeno prende il nome di polarizzazione per concentrazione. 
Si definisce qui anche un **modulo di polarizzazione**: $$M = \frac{C_{w}}{C_{b}}$$Dove:
- $C_{w}$: concentrazione del soluto **alla superficie della membrana**
- $C_{b}$: concentrazione del soluto nel **bulk**, ovvero nella massa gluida lontana dalla membrana
#### Effetti della polarizzazione
L’accumulo di soluto vicino alla membrana ha **diverse conseguenze**:
- Riduce la **permeabilità idraulica apparente**, ostacolando il passaggio del fluido.
- Modifica la **selettività effettiva** della membrana, poiché l’interfaccia si comporta come se il soluto fosse più concentrato.
- Può innescare **precipitazioni locali** o **fouling**, cioè occlusione della membrana, in applicazioni industriali.
Questo esempio mostra come il **trasporto convettivo e diffusivo** non siano separati, ma **interagiscano attivamente** nel determinare i flussi reali attraverso una barriera. Il sistema evolve fino a raggiungere un **equilibrio dinamico** che dipende:
- dalla **pressione applicata**,
- dalla **permeabilità selettiva** della membrana,
- dalla **capacità diffusiva del soluto**,
- e dal **tempo di esposizione**.
In molte applicazioni (dialisi, filtrazione, trasporto biologico), conoscere e saper **modellare la polarizzazione per concentrazione** è essenziale per:
- progettare sistemi efficienti,
- minimizzare perdite prestazionali,
- evitare fenomeni di ostruzione e perdita di selettività.
#### Accumulo di soluto e pressione osmotica: quando $\sigma > 0$
Nel caso in cui il **coefficiente di riflessione osmotica** $\sigma$ sia maggiore di zero ma inferiore a uno ($' < \sigma < 1$), significa che il soluto è **parzialmente trattenuto** dalla membrana.
Se in questo scenario si **aumenta la pressione idrostatica**, si incrementa anche il **flusso di solvente** e, con esso, la quantità di soluto che viene **trasportato convettivamente** verso la membrana. Tuttavia, poiché il soluto non passa completamente, si accumula progressivamente **alla superficie della barriera**.
Questo accumulo porta a:
- un **aumento locale della concentrazione** del soluto,
- un conseguente **aumento della pressione osmotica** alla superficie della membrana.
#### Stabilizzazione del sistema: stato stazionario
A un certo punto, la concentrazione del soluto alla superficie raggiunge un valore tale da generare un **flusso diffusivo inverso** che **controbilancia** il trasporto convettivo diretto. Si raggiunge così uno **stato stazionario**, in cui il flusso netto di soluto **non varia più nel tempo**.
Matematicamente, il bilancio si esprime come: $$J_{s}^\text{conv} = J_{s}^\text{diff} \quad \Rightarrow \quad J_{v} \cdot C_{w} = -D \cdot \left( \frac{dC}{dx} \right)$$Dove:
- $C_{w}$: concentrazione del soluto alla parete
- $D$: coefficiente di diffusione
- $\frac{dC}{dx}$: gradiente di concentrazione in direzione opposta
#### Effetto sull'efficienza della membrana
L’accumulo di soluto produce due effetti principali:
1. **Aumento della pressione osmotica locale**, che **si oppone alla pressione idrostatica** e quindi **riduce il flusso netto di solvente**.
2. **Diminuzione della permeabilità apparente** della membrana.
Anche se si continua ad aumentare la **pressione idrostatica**, il flusso totale **non cresce proporzionalmente**, perché l’aumento viene **compensato** dalla maggiore pressione osmotica generata all’interfaccia.
#### Come mitigare la polarizzazione per concentrazione
Una delle strategie per ridurre l’accumulo di soluto è **aumentare la turbolenza o il mescolamento del fluido** a contatto con la membrana. Questo si ottiene:
- aumentando la **velocità tangenziale del fluido**,
- inducendo un **trasporto convettivo parallelo** alla membrana che aiuti a “lavare via” il soluto accumulato
Questo rimescolamento favorisce la **diffusione inversa** e riduce il **gradiente di concentrazione**, abbassando così la **pressione osmotica locale**.
#### Effetto complessivo della permeabilità
In sintesi, la **permeabilità effettiva** della membrana è fortemente influenzata da:
- la **concentrazione del soluto** al contatto con la membrana,
- la **pressione idrostatica applicata**,
- la **velocità di retrotrasporto diffusivo**,
- le **condizioni fluidodinamiche** (agitazione, flusso tangenziale).
Migliorare il **trasporto inverso** del soluto attraverso tecniche di gestione del flusso può **ripristinare una permeabilità più elevata** e migliorare le performance della membrana.
# Lezione 28
# Trasporto attraverso membrane e condizioni operative
Quando si analizzano i fenomeni di trasporto attraverso una **barriera eterogenea** (più semplicemente indicata come _membrana_), è fondamentale considerare la capacità di tale barriera nel lasciar passare sia **il solvente** (tipicamente acqua) sia **i soluti**. Il movimento del solvente, così come nel caso del trasporto della quantità di moto, viene espresso in termini di **flusso**.
Questo approccio è necessario perché nelle **equazioni di bilancio della materia**, i parametri fondamentali sono appunto il **flusso di quantità di moto** e il **flusso di materia**. Questi flussi permettono di descrivere quantitativamente come avvenga il trasporto in un sistema fisico o chimico.
## Equazioni fenomenologiche di Kedem e Katchalsky
Per modellare i processi di trasporto in maniera fenomenologica, vengono utilizzate le equazioni sviluppate da **Kedem e Katchalsky**, che descrivono tre proprietà principali della membrana:
1. **Permeabilità idraulica**: misura la capacità della membrana di far passare il solvente in risposta a un gradiente di pressione.
2. **Coefficiente di riflessione di Staverman** $(\sigma)$: quantifica la **selettività della membrana**, ovvero la sua abilità nel rigettare determinati soluti.
3. **Permeabilità diffusa**: misura la capacità della membrana di lasciar passare i soluti **per diffusione**.
### Permeabilità idraulica
La **permeabilità idraulica** $(L_{p})$ è una proprietà intensiva della membrana, che può variare di diversi **ordini di grandezza** a seconda della sua struttura e del materiale di costruzione. Le sue **dimensioni fisiche** sono: $$[L_p] = \frac{\text{m}}{\text{s} \cdot \text{Pa}}$$Questa proprietà si determina spesso sperimentalmente, riportando il **flusso del solvente** in funzione della **differenza di pressione** tra monte e valle della membrana. La **pendenza** di tale curva rappresenta appunto il valore di $L_{p}$
### Coefficiente di riflessione di Staverman
Il coefficiente di riflessione, indicato con $\sigma$, può avere valori compresi tra 0 e 1: 
- $\sigma = 1$: indica che il soluto è **compeltamente rigettato dalla membrana**
- $\sigma = 0$: il soluto **permea liberamente**, ovvero attraversa la membrana senza ostacoli
Quindi, maggiore è il valore di $\sigma$, maggiore è la **capacità selettiva** della membrana nei confronti di quel particolare soluto
### Permeabilità diffusa
Un altro parametro importante per descrivere il trasporto è la **permeabilità diffusa**, che indica la **facilità con cui i soluti attraversano la membrana per diffusione**. Tale parametro può essere stimato sperimentalmente attraverso **prove di permeazione**, ed è influenzato dalle caratteristiche chimico-fisiche dei soluti.
Un esempio pratico lo si osserva nei processi di **plasmaferesi**, dove si evidenzia come il valore della permeabilità idraulica cambi notevolmente tra le membrane utilizzate, ad esempio, in:
- **Dialisi** (permeabilità molto bassa)
- **Ultrafiltrazione** (permeabilità più alta)
- **Microfiltrazione** (permeabilità ancora più elevata)
### Concetto di modulo a membrana
Le membrane non vengono quasi mai utilizzate singolarmente, bensì **integrate in moduli**. Questi moduli sono progettati per permettere un uso pratico del processo di filtrazione. In tali configurazioni, il fluido da trattare viene **alimentato nel lato a monte**, ovvero nella zona ad alta pressione, e **trascina con sé i soluti**.
La parte di fluido che attraversa la membrana si chiama **corrente di permeato**, e il comparto in cui confluisce prende il nome di **comparto permeato** o **lato a bassa pressione**.
D'altra parte, il comparto in cui restano i soluti che **non attraversano la membrana** è detto **comparto ritentato**, o semplicemente **ritentato**.
### Bilancio di materia e perdita di carico
Quando si esegue una **prova di filtrazione**, è importante tenere conto delle **perdite di carico** lungo il modulo a membrana. A causa dell’attrito e della lunghezza del modulo, la **pressione del fluido in ingresso** non è uguale alla **pressione in uscita** nel lato a monte. Di conseguenza, la **pressione transmembrana effettiva** non corrisponde semplicemente alla differenza tra ingresso e uscita.
Per una valutazione corretta, si utilizza la seguente definizione di **pressione transmembrana media** $(\Delta P_{\text{tm}})$ $$\Delta P_{tm} = \frac{P_{\text{in}} + P_{\text{out}}}{2} - P_{\text{permeato}}$$Dove:
- $P_{in}$: pressione di ingresso del fluido al lato a monte
- $P_{out}$: pressione di uscita al lato a monte
- $P_{\text{permeato}}$: pressione nel comparto di permeato. 
### Bilancio globale di massa
Applicando il **principio di conservazione della massa** a un modulo a membrana, si ottiene che la portata in massa in ingresso è uguale alla **somma della portata del permeato** e quella del ritentato: $$\dot{m}_{\text{in}} = \dot{m}_{\text{permeato}} + \dot{m}_{\text{ritentato}}$$Oppure, se si vuole considerare solo il flusso in uscita: $$\dot{m}_{\text{in}} - \dot{m}_{\text{ritentato}} = \dot{m}_{\text{permeato}}$$Questo rappresenta un **bilancio globale di materia**, basato sulla continuità, e consente di monitorare l'efficienza del processo di separazione realizzato dalla membrana.
### Bilancio di materia a scala macroscopica
Nel contesto dell’analisi dei fenomeni di trasporto attraverso una membrana, si può impostare un **bilancio di materia macroscopico** attorno al volume che contiene il sistema. In condizioni di **regime stazionario**, l’**accumulo di massa** all’interno del sistema è nullo. Questo significa che: $$\text{Accumulo} = 0$$Questa condizione implica che **la massa non viene né creata né distrutta** nel sistema. Tuttavia, se ci trovassimo in condizioni **transitorie**, dovremmo considerare un termine di accumulo nel bilancio complessivo.
È importante sottolineare che il comportamento del fluido può variare in funzione del suo stato: in questo contesto, ci si riferisce a **fluidi liquidi**, in quanto per i gas il comportamento, specialmente rispetto alla compressibilità e alla pressione osmotica, sarebbe diverso.
### Pressione osmotica e permeabilità idraulica
Le prove di permeabilità vengono generalmente condotte **in assenza di soluti osmoticamente attivi**, cioè che non generano differenze significative di **pressione osmotica** tra i due lati della membrana. Questa differenza di pressione, detta **transmembrana**, è fondamentale per descrivere il comportamento del flusso convettivo.
Per correlare la **struttura porosa della membrana** alla sua **permeabilità idraulica**, si parte dalla legge di Darcy. In particolare, è possibile passare da quest’ultima alla permeabilità idraulica, considerando la dipendenza dalla **viscosità del fluido** $(\mu)$ e dallo **spessore della membrana** $(\delta)$: $$L_p = \frac{k}{\mu \delta}$$Dove:
- $L_{p}$: permeabilità idraulica
- $k$: permeabilità di Darcy
- $\mu$: viscosità dinamica del fluido
- $\delta$: spessore effettivo della membrana
#### Permeabilità diffusiva e struttura delle membrane
Per quanto riguarda la **permeabilità diffusiva**, nel caso di membrane **piane**, essa è calcolata come rapporto tra il **coefficiente di diffusione del soluto all'interno della membrana** $D_{m}$ e lo **spessore della membrana** ($\delta$): $$P_{m} = \frac{D_{m}}{\delta}$$Nel caso di **membrane asimmetriche**, lo spessore considerato è quello dello **strato selettivo denso**, chiamato _skin layer_. Le membrane asimmetriche infatti sono costituite da due strati: uno strato denso che determina la selettività e uno **strato di supporto poroso** detto _sponge layer_.
Durante le misurazioni, i valori di $D_m$ e $\delta$ si riferiscono esclusivamente allo **skin layer**, poiché è quello che effettivamente regola il passaggio selettivo del soluto.
#### Dipendenza dalla permeabilità dal peso molecolare
È stato osservato che la **permeabilità diffusiva** dipende anche dal **peso molecolare del soluto**. Questo deriva dalla nota relazione tra il **coefficiente di diffusione** e il peso molecolare $MW$, valida per i soluti in fase liquida: $$D_m \propto MW^{-1/3}$$Pertanto, anche la permeabilità risulta: $$P_m \propto MW^{-1/3}$$Questa relazione è stata rappresentata graficamente tramite una curva dove si evidenzia la decrescita della permeabilità con l’aumentare del peso molecolare del soluto. Tale modello può essere utilizzato anche per **membrane cilindriche asimmetriche**, a condizione che lo **spessore della membrana sia molto più piccolo rispetto al raggio** del tubo: in tal caso, si può **trascurare la curvatura** e trattare lo strato denso come se fosse una membrana piana.
Ad esempio, per una membrana con diametro di 200 µm, raggio di 100 µm e spessore dello skin layer di 0.5 µm, quest’ultimo può essere considerato trascurabile rispetto al raggio, giustificando l'approssimazione piana.
### Coefficiente di riflessione di Staverman
Il **coefficiente di riflessione di Staverman** $(\sigma)$ rappresenta la capacità selettiva della membrana, ma **non è direttamente misurabile**. Ciò che si può stimare sperimentalmente è il cosiddetto **coefficiente di reiezione intrinseco** $(R_i)$, che dipende dalla **struttura della membrana**, dalle **interazioni soluto-membrana** e da una **sola condizione operativa**: il **flusso di solvente** attraverso la membrana.
Il valore apparente di reiezione dipende inoltre dalla **fluidodinamica del modulo a membrana**: ad esempio, cambia se il fluido scorre in un **condotto circolare** in **regime laminare** o **turbulento**, oppure se il flusso avviene **esternamente** alla membrana.
### Coefficienti di Sini e condizioni operative ideali
Il **coefficiente di Sini** è un parametro che descrive la **frazione di solvente che passa** attraverso la membrana rispetto a quella alimentata:
- Coefficiente di Sini: frazione di **solvente che passa**
- Complemento a 1: frazione di **solvente che non passa**
Il **coefficiente di reiezione intrinseco** si riferisce a condizioni ideali, in cui:
- il **trasporto è puramente convettivo**,
- il **fluido a monte e a valle è perfettamente miscelato**,
- non esistono differenze di concentrazione tra il valore all’interfaccia membrana-fluido e quello nel corpo della soluzione.
In tali condizioni ideali, il profilo di concentrazione è **uniforme**.
#### Bilancio di materia nella membrana e trasporto combinato
Il legame tra **coefficiente di reiezione** e **flusso del solvente** viene ricavato scrivendo un **bilancio di materia all'interno della membrana**. Il trasporto può avvenire secondo due meccanismi:
1. **Convezione**
2. **Diffusione**
3. **Combinazione dei due**
L’espressione risultante deriva dalle **equazioni di Kedem–Katchalsky**, che combinano i contributi convettivi e diffusivi, ed esplicitano il legame tra reiezione, permeabilità, flusso e proprietà della membrana.
### Flusso di solvente e bilancio di materia differenziale
Nel considerare il bilancio di materia per il trasporto attraverso una membrana, si può selezionare un **volume di controllo differenziale** lungo la direzione **normale alla superficie della membrana**, cioè quella in cui varia la concentrazione del soluto.
Se il sistema è a **regime stazionario**, non vi è **accumulo di materia** e, in assenza di reazioni o generazione di massa, il bilancio differenziale si scrive semplicemente come: $$\text{Entrata} = \text{Uscita}$$Pertanto, la **velocità con cui la materia entra** nel volume di controllo è **uguale a quella con cui esce**. In queste condizioni, il **flusso di solvente** risulta **costante** e può essere stimato, per semplicità, nella sezione di **uscita** del volume.
Il fluido lascia la membrana **per convezione**, e il **flusso di soluto trasportato** può essere espresso come: $$J_s = J_v \cdot C_p$$
Dove:
- $J_{s}$ è il flusso di soluto
- $J_{v}$: flusso di solvente
- $C_{p}$: concentrazione del soluto nel permeato
#### Integrazione dell'equazione differenziale
L’equazione del bilancio può essere risolta **analiticamente** in modo relativamente semplice, trattandosi di una **derivata prima** rispetto alla direzione $x$. Per risolverla è sufficiente imporre **una sola condizione al contorno**, come ad esempio: $$C(x = 0) = C_{b}$$Dove $C_{b}$ rappresenta la concentrazione del soluto nel bulk del fluido a monte della membrana.
Integrando l’equazione e riscrivendo il flusso in funzione del **coefficiente di reiezione**, si ottiene una relazione in cui il **coefficiente di reiezione intrinseco** $R_{i}$ dipende dal flusso di solvente attraverso un **gruppo adimensionale**, che può essere identificato come il **numero di Péclet**: $$\text{Pe}_m = \frac{J_v \cdot \delta}{D_m}$$Dove:
- $\delta$: spessore della membrana
- $D_{m}$: coefficiente di diffusione nella membrana
#### Incorporazione del coefficiente di riflessione $\sigma$
Per tenere conto della **parziale reiezione** del soluto, si introduce il termine: $$1 - \sigma$$dove σ è il **coefficiente di riflessione di Staverman**, che esprime la **frazione di soluto respinta dalla membrana** durante il trasporto convettivo.
Il termine $1 - \sigma$ si applica solamente al trasporto **convettivo**, in quanto gli effetti strutturali che ostacolano il trasporto **diffusivo** sono già considerati all'interno del **coefficiente di diffusione effettivo** $D_{\text{eff}}$. Questo include parametri come:
- **porosità** $\epsilon$
- **tortuosità** $\tau$
- **coefficiente di partizione sterica**
#### Stima del coefficiente $\sigma$
Il coefficiente di riflessione σ può essere stimato considerando il **limite asintotico del coefficiente di reiezione intrinseco** per valori molto elevati di flusso convettivo: $$\sigma = \lim_{J_v \to \infty} R_i$$In altre parole, σ rappresenta la **massima reiezione teorica** della membrana quando il trasporto è dominato esclusivamente dalla convezione e la diffusione è trascurabile.
#### Spettro del coefficiente di reiezione e dipendenza dal peso molecolare
Poiché le **velocità di trasporto dipendono fortemente dal peso molecolare** del soluto, il **coefficiente di reiezione** cambia con la natura del soluto. Questo coefficiente tiene conto **solamente del trasporto convettivo**, escludendo completamente la componente diffusiva.
Quindi, soluti con diverso **peso molecolare** mostrano differenti capacità di permeare la membrana. Un **grafico dello spettro di reiezione** mostra l'andamento del coefficiente di reiezione in funzione del peso molecolare dei soluti per diversi tipi di membrane e processi.
Per esempio, nella **plasmaferesi**, lo spettro di reiezione della membrana può variare ampiamente, e viene rappresentato da una **curva tipica di Sini**, utilizzata per confrontare i diversi comportamenti selettivi delle membrane.
## Polarizzazione per concentrazione
Infine, è stato introdotto il fenomeno di **polarizzazione per concentrazione**, un effetto tipico dei processi a membrana. Questo fenomeno si verifica quando una parte del soluto viene **parzialmente o totalmente rigettata** dalla membrana e si **accumula alla sua superficie**.
La **definizione corretta** di polarizzazione per concentrazione è:
> **Accumulo di soluto sulla superficie della membrana** dovuto alla sua reiezione parziale o totale.

Il **profilo di concentrazione** risultante è determinato da un **gradiente** tra la concentrazione del soluto nella massa del fluido e quella all’interfaccia con la membrana. Se inizialmente il fluido è **stagnante**, la distribuzione di concentrazione evolve nel tempo proprio a causa del rigetto selettivo.
### Accumulo di soluto e innesco della polarizzazione per concentrazione
Durante un processo di filtrazione, il **trasporto convettivo** del fluido spinge il **soluto verso la membrana**. Se la membrana non è perfettamente permeabile a quel soluto, quest’ultimo viene **parzialmente o totalmente rigettato**, accumulandosi in prossimità della superficie della membrana stessa.
Con il passare del tempo, questo **accumulo genera un gradiente di concentrazione** tra
- la **superficie della membrana** (dove la concentrazione è elevata),
- e la **fase fluida a monte** (bulk), dove la concentrazione è inferiore.
Questo gradiente attiva un **trasporto diffusivo di ritorno**, in direzione opposta a quella convettiva, che tende a riequilibrare la distribuzione del soluto.
Quando la quantità di soluto convettivamente trasportata verso la membrana è **esattamente bilanciata** dalla quantità che torna indietro per diffusione, il sistema raggiunge una **condizione di equilibrio stazionario**, con un **profilo di concentrazione stabile**.
### Modulo di polarizzazione per concentrazione
Per quantificare il fenomeno, si definisce il **modulo di polarizzazione per concentrazione** $M_{p}$, espresso come: $$M_p = \frac{C_w}{C_b}$$Dove:
- $C_{w}$: concentrazione del soluto **alle parete della membrana**
- $C_{b}$: concentrazione del soluto **nella fase bulk** (a monte)
#### Interpretazione
- $M_{p} = 1$: non c'è polarizzazione (le due concentrazioni coincidono)
- $M_{p} > 1$: c'è polarizzazione (il soluto si accumula alla superficie)
- $M_{p} < 1$: non può verificarsi in condizioni normali di rigetto: sarebbe fisicamente incoerente in questo contesto
Poiché il soluto è rigettato, la concentrazione alla parete è maggiore di quella nel bulk, quindi $M_{p} > 1$ è il caso tipico. 
#### Effetto della polarizzazione sulle prestazioni della membrana
Una domanda cruciale è:  
**La polarizzazione per concentrazione migliora o peggiora le prestazioni selettive della membrana?**
Dipende da cosa si intende per "prestazioni":
- Se l’obiettivo è **minimizzare la presenza di soluto nel permeato**, allora **l’apparente efficienza può sembrare migliorare**: poiché più soluto rimane intrappolato a monte, meno ne passa attraverso la membrana.
- Tuttavia, **l’effettiva capacità selettiva della membrana non migliora**, e anzi, può risultare **alterata da effetti secondari**.
Per rispondere in modo rigoroso, occorre valutare **l’impatto osmotico**.
#### Impatto osmotico della polarizzazione
L’accumulo di soluto alla superficie della membrana **aumenta la pressione osmotica** locale. Secondo le equazioni di Kedem–Katchalsky, una differenza di pressione osmotica si **oppone al passaggio del solvente**, anche in presenza di un gradiente di pressione idrostatica. La relazione fondamentale è: $$J_v = L_p \left( \Delta P - \sigma \Delta \Pi \right)$$Dove:
- $J_{v}$: flusso di solvente
- $L_{p}$: permeabilità idraulica della membrana
- $\Delta P$: differenza di pressione idrostatica
- $\Delta \Pi$: differenza di pressione osmotica
- $\sigma$: coefficiente di riflessione
Quando $\Delta \Pi$ aumenta per effetto della polarizzazione, il termine $\sigma \Delta \Pi$ si fa rilevante e **riduce il flusso netto di solvente**. Di conseguenza, nonostante l'apparente miglioramento nella ritenzione del soluto, **le prestazioni globali del processo peggiorano**: si ha **minor efficienza di filtrazione** e **maggiore rischio di fouling**.
##### Comportamento asintotico del flusso di solvente
All’aumentare della differenza di pressione idrostatica, ci si aspetta un aumento del flusso di solvente. Tuttavia, in presenza di **polarizzazione per concentrazione significativa**, si osserva che il flusso cresce inizialmente ma poi **tende ad asintotizzare**, raggiungendo un **valore limite**. Questo perché la **pressione osmotica generata dalla polarizzazione** controbilancia la spinta idrostatica: $$\lim_{\Delta P \to \infty} J_v = L_p \left( \Delta P - \sigma \Delta \Pi_{\text{max}} \right)$$In questa espressione, $\Delta \Pi_{\text{max}}$ rappresenta il valore limite della pressione osmotica alla membrana quando il soluto è fortemente polarizzato
La polarizzazione per concentrazione è un **fenomeno indesiderato** nei processi di filtrazione a membrana. Anche se **può aumentare la reiezione apparente** del soluto, **non migliora realmente la selettività** della membrana, ma piuttosto **compromette le condizioni operative**. Le prestazioni **peggiorano nel lungo termine** per via della diminuzione del flusso, dell’aumento della pressione osmotica e del rischio di incrostazioni.
Per questa ragione, è fondamentale progettare sistemi a membrana che **minimizzino la polarizzazione**, ad esempio:
- ottimizzando il regime di flusso,
- utilizzando configurazioni a turbolenza controllata,
- implementando sistemi di lavaggio o pulizia.
#### Effetto della pressione e retrotrasporto diffusivo
Quando si aumenta la **differenza di pressione** attraverso la membrana in un processo di filtrazione, si intensifica il **trasporto convettivo** del soluto verso la superficie della membrana. Tuttavia, questo porta a un progressivo **accumulo di soluto** nella zona immediatamente adiacente alla membrana.
Arrivati a un certo punto, la **concentrazione all’interfaccia** (cioè tra fluido e membrana) diventa così elevata da attivare un **meccanismo di retrotrasporto diffusivo**, il quale si oppone al trasporto convettivo.
In condizioni stazionarie, si stabilisce un **equilibrio dinamico**: la quantità di soluto trasportata convettivamente verso la membrana è **bilanciata** da quella che ritorna per diffusione.
#### Impatto della pressione osmotica sul flusso
Questa **elevata concentrazione locale di soluto** comparta un incremento della **pressione osmotica** vicino alla membrana. Secondo l'equazione fenomenologica di Kedem-Katchalsky: $$J_v = L_p \left( \Delta P - \sigma \Delta \Pi \right)$$Dove:
- $J_{v}$: flusso di solvente
- $L_{p}$: permeabilità idraulica della membrana
- $\Delta P$: differenza di pressione idrostatica
- $\Delta \Pi$: differenza di pressione osmotica
- $\sigma$: coefficiente di riflessione
L’aumento della **pressione osmotica locale** agisce in senso opposto al flusso del solvente, **attenuando l’effetto positivo** dell’aumento di $\Delta P$. 
Di conseguenza, superata una certa soglia, **un aumento ulteriore di pressione non produce un incremento proporzionale del flusso**.
Inoltre, maggiore è la **concentrazione di soluti**, come ad esempio le proteine, maggiore è la riduzione della **permeabilità idraulica apparente**, ovvero la quantità di solvente che attraversa la membrana per unità di pressione applicata.
#### Come mitigare la polarizzazione per concentrazione
Non potendo agire direttamente sul processo diffusivo (che è di natura molecolare), è possibile intervenire su altri aspetti per **ridurre l’effetto della polarizzazione**:
- **Aumentare la velocità di agitazione** del fluido,
- **Promuovere un migliore mescolamento** negli strati vicini alla superficie della membrana.
Ad esempio, aumentando la **velocità di flusso tangenziale** o impiegando **agitatori meccanici**, si riduce lo spessore dello strato stagnante e si **favorisce il retrotrasporto**.
Questo si traduce in una **maggiore efficienza del sistema**, poiché il flusso di permeato aumenta anche in presenza di una significativa pressione transmembrana.
#### Stima della concentrazione all'interfaccia
Poiché non è possibile misurare direttamente la **concentrazione di soluto all’interfaccia membrana-fluido**, si costruisce un **modello teorico** basato su un bilancio di materia a regime stazionario.
Il modello si applica a una zona di fluido, detta **boundary layer**, aderente alla superficie della membrana. Tale strato ha uno **spessore limitato** e si estende nella direzione **ortogonale alla membrana**. Si assume che all’interno di questa regione il trasporto avvenga **solo lungo questa direzione**.
#### Bilancio di materia nello strato limite
Si considera un **volume di controllo differenziale** nello strato limite con:
- Origine posta alla superficie della membrana,
- Coordinata $x$ orientata ortogonalmente alla superficie.
Nel bilancio si considerano **due meccanismi di trasporto**:
1. **Diffusione** (secondo legge di Fick),
2. **Convezione** (trasporto convettivo del soluto).
Il bilancio di materia a regime stazionario si scrive come: $$J_v C(x) - D \frac{dC}{dx} = J_s$$Dove:
- $J_{v}$: flusso di solvente (costante)
- $D$: coefficiente di diffusione del soluto nel liquido.
- $C(x)$: concentrazione del soluto a distanza $x$
- $J_{s}$: flusso netto del soluto che entra nella membrana
In assenza di reazioni chimiche e in condizioni stazionarie, per conservazione della massa: $$J_{s} = J_{v} \cdot C_{p}$$con $C_{p}$ la concentrazione nel permeato
#### Soluzione del modello e interpretazione
Risolvendo l’equazione differenziale con la condizione al contorno: $$C(x = \delta) = C_{b}$$si ottiene la seguente **relazione esponenziale**: $$\frac{C_w - C_p}{C_b - C_p} = \exp\left( \frac{J_v \delta}{D} \right)$$dove: 
- $C_{w}$: concentrazione del soluto alla parete della membrana
- $C_{b}$: concentrazione nel bulk
- $\delta$: spessore dello strato limite
Questa formula permette di **stimare indirettamente** $C_{w}$ a partire da quantità note e misurabili, ovvero $C_{b}, C_{p}, J_{v}, D$ e $\delta$
#### Interpretazione fisica dello strato limite
Lo strato di spessore δ rappresenta una zona di **liquido stagnante**, dove la **miscelazione è minima**. Tuttavia, se il fluido scorre, questo modello si deve estendere introducendo un **coefficiente globale di trasporto di materia** $k$, che incorpora:
- **Diffusione molecolare**
- **Dispersione**
- **Convezione turbolenta**
In tal caso, il termine $\frac{D}{\delta}$ viene sostituito da $k$, migliorando la rappresentazione del **retrotrasporto del soluto**
#### Stima della concentrazione all'interfaccia e ruolo della polarizzazione
Quando si misura la **concentrazione del soluto nel permeato** e si conosce sia la **concentrazione nel bulk** sia il **coefficiente di trasporto di materia**, è possibile **stimare** la concentrazione del soluto alla **superficie della membrana** $C_{w}$, anche in presenza di **polarizzazione per concentrazione**. Questa stima non è diretta, ma si basa su un modello che collega:
- le **condizioni operative** (flusso, concentrazione, diffusione),
- e le **proprietà della membrana**.
La relazione che si ottiene descrive l’accumulo di soluto sulla membrana
#### Caso limite: soluto totalmente rigettato
Quando il **coefficiente di riflessione** $\sigma = 1$, ovvero il **soluto è completamente rigettato**, la **concentrazione del soluto nel permeato** è nulla, $C_p = 0$. In questo caso, la relazione si semplifica ulteriormente.
Se il soluto è presente in **elevata concentrazione nel bulk**, il suo accumulo porta ad un progressivo aumento di $C_{w}$​, fino a raggiungere una **concentrazione limite**. Ma qual è questa concentrazione massima?
#### Gelificazione del soluto: concentrazione limite
Quando la concentrazione del soluto raggiunge un valore **oltre la solubilità**, si entra nella condizione di **saturazione**. Nei sistemi biologici, dove il soluto spesso è una **proteina**, non si ha precipitazione come nei sali, bensì **formazione di gel** o **aggregati colloidali**.
Questa soglia è detta **concentrazione di gelificazione**. A quel punto:
- La concentrazione non può più aumentare.
- Anche se si continua ad aumentare il flusso, **$C_{w}$** resta costante
La presenza del gel blocca l’accumulo ulteriore, diventando un **limite fisico** alla crescita del profilo di concentrazione.
### Stima della riduzione del flusso per effetto osmotico
Conoscendo $C_{w}$​, si può stimare la **pressione osmotica locale** e quindi valutare la sua influenza sul **flusso di solvente** $J_{w}$​ attraverso la nota relazione: $$J_v = L_p \left( \Delta P - \sigma \Delta \Pi \right)$$Un aumento della concentrazione interfaciale ($C_{w}$) produce un aumento della pressione osmotica $\Delta \Pi$, che **riduce il flusso netto di solvente**, anche in presenza di elevate differenze di pressione idrostatica $\Delta P$
Questo spiega la **tendenza asintotica** del flusso all’aumentare della pressione quando il soluto è **completamente rigettato** e genera pressione osmotica.
#### Flusso limite e concentrazione di gel
Il **flusso limite** $J_{v, lim}$ è il flusso massimo raggiungibile in condizioni operative date, oltre il quale un aumento di $\Delta P$ non produce ulteriore incremento. 
Questo flusso limite dipende da:
- la **concentrazione di gelificazione** $C_{\text{gel}}$
- la **concentrazione del soluto nel bulk** $C_{b}$
- Il **coefficiente di trasporto di materia** $k$
Il modello teorico consente quindi di stimare indirettamente $C_{\text{gel}}$ eseguendo epserimenti a **diverse concentrazioni** di $C_{b}$
##### Metodo sperimentale per stimare $C_{\text{gel}}$
Ecco come si procede:
1. Si eseguono più esperimenti di filtrazione, variando la **concentrazione del soluto nel bulk** $C_{b}$ e la **velocità del fluido** sulla membrana
2. Si misura i valori del **flusso di solvente** $J_{v}$
3. Si riportano i risultati in un **diagramma semilogaritmico**:
	1. Asse $x: \log(C_{b})$
	2. Asse $y: J_{v}$
4. I dati sperimentali si dispongono secondo rette con **pendenza costante** (dipendente da $k$), e convergono verso un punto comune
Questo punto di convergenza rappresenta la **concentrazione di gelificazione**, $C_{gel}$
#### Nota sui logaritmi e linearizzazione
Nel processo di rappresentazione grafica, la formula del flusso può essere riformulata usando il logaritmo di un rapporto, il quale si può riscrivere come differenza tra logaritmi: $$\log\left(\frac{C_{\text{gel}}}{C_b}\right) = \log(C_{\text{gel}}) - \log(C_b)$$Questa trasformazione consente una rappresentazione **lineare** dei dati in scala logaritmica, semplificando l’interpolazione e l’estrapolazione.
#### Determinazione del coefficiente di trasporto di materia
Il **coefficiente di trasporto di materia** $k$ può essere valutato con diverse **correlazioni empiriche** o teoriche, a seconda della geometria e delle condizioni di flusso. Sono disponibili:
- correlazioni **generiche** (valide per diversi sistemi),
- correlazioni **specifiche per membrane**,
- **tabelle di riferimento** presentate durante le lezioni
Questo valore è fondamentale per applicare il modello e stimare i valori di $C_{w}$ e $C_{\text{gel}}$
#### Chiarimento finale: classificazione dei flussi
Visti i numerosi tipi di flusso trattati, è utile fare una rapida **classificazione**:
- $J_{v}$: **flusso di solvente**, ovvero il volume di fluido che attraversa la membrana per unità di tempo e superficie
- $J_{s}$: **flusso di soluto**, legato a $J_{v}$ e alla concentrazione del soluto nel permeato
- $k$: **coefficiente di trasporto di materia**, che rappresenta la capacità del sistema di ristabilire il gradiente di concentrazione per diffusione o convezione
Questi parametri costituiscono la base per l’analisi completa dei **fenomeni di trasporto nei processi a membrana**.
#### Andamento del flusso in funzione della pressione
Nel contesto del trasporto di solvente attraverso una **membrana**, si può costruire un diagramma che mette in relazione il **flusso di solvente** $J_{v}$ con la **differenza di pressione idrostatica** $\Delta P$ applicata ai capi della membrana. 
##### Comportamento tipico
- All’inizio, il flusso cresce **linearmente** con la pressione.
- Superato un certo valore di $\Delta P$, l'aumento del flusso **diventa meno marcato**
- Infine, il flusso tende **asintoticamente** a un valore limite.
Questo comportamento è stato osservato sperimentalmente ed è tipico delle curve utilizzate per determinare il **coefficiente di permeabilità idraulica** $L_{p}$ definito come: $$L_{p} = \frac{J_{v}}{\Delta P}$$valido **nella regione lineare** della curva, dove la membrana non presenta ancora effetti limitanti.
### Descrizione dei flussi coinvolti
Quando si applica una differenza di pressione a un sistema membrana-soluzione, si osservano **tre tipologie principali di flusso**:
#### Flusso a regime stazionario
Dopo che la membrana è stata posta sotto pressione, specialmente se è costituita da un materiale polimerico poroso, si può avere una **compressione iniziale** del materiale a causa della presenza d'aria nei pori. Questa compressione provoca una **temporanea riduzione della permeabilità**, aumentando la **resistenza idraulica**.
Il flusso iniziale può quindi apparire **elevato**, ma con il passare del tempo tende a **stabilizzarsi**, raggiungendo un **valore stazionario**. È questo valore che viene registrato per ogni $\Delta P$ e riportato nel diagramma
#### Flusso critico
Con l’aumento progressivo della pressione, si arriva a un punto in cui **l’incremento del flusso non è più lineare** rispetto alla pressione. Questo punto è definito come **flusso critico** $J_{\text{crit}}$. Esso rappresenta il **limite superiore della risposta lineare** della membrana: $$\left. \frac{dJ_v}{d\Delta P} \right|_{\Delta P = \Delta P_{\text{crit}}} < \text{costante}$$Da questo punto in poi, entra in gioco l’effetto della **polarizzazione per concentrazione** o della **compressione irreversibile** dei pori.
#### Flusso limite
Quando la **differenza di pressione idrostatica** diventa molto elevata, il flusso tende a un **valore massimo asintotico**, detto **flusso limite** $J_{\text{lim}}$. A questo livello. 
- Ulteriori incrementi di $\Delta P$ **non determinano aumenti significativi** di $J_{v}$
- Il sistema è dominato da **resistenze osmotiche**, **formazione di gel** o **saturazione della permeabilità**.

| Tipo di flusso     | Simbolo           | Descrizione                                                     |
| ------------------ | ----------------- | --------------------------------------------------------------- |
| Flusso stazionario | $J_{v}$           | Flusso che si ottiene dopo stabilizzazione a un dato $\Delta P$ |
| Flusso critico     | $J_{\text{crit}}$ | Punto oltre il quale l’aumento del flusso non è più lineare     |
| Flusso limite      | $J_{\text{lim}}$  | Massimo flusso raggiungibile a valori molto alti di $\Delta P$  |
### Differenza tra concentrazione a parete e nel bulk
In condizioni ideali, la **concentrazione di soluto** alla superficie della membrana è **uguale** a quella nella massa fluida (bulk). In questo caso, è possibile stimare il **coefficiente di riflessione di Staverman** $\sigma$ utilizzando il **coefficiente di reiezione intrinseco**, definito come: $$R_{i} = 1 - \frac{C_{p}}{C_{b}}$$Il coefficiente $R_{i}$ dipende da:
- Proprietà del soluto
- Proprietà della membrana
- Interazioni tra soluto e membrana
- Flusso convettivo
#### Effetto della polarizzazione per concentrazione
Quando si verifica **polarizzazione per concentrazione**, la **concentrazione alla superficie della membrana** $C_{w}$ **non coincide** più con quella nel bulk $C_{b}$. In questo caso, il soluto si presenta alla membrana con una **concentrazione apparente** maggiore.
Tuttavia, sperimentalmente si continua a **misurare solo la concentrazione nel bulk**. Ne deriva che il coefficiente di reiezione calcolato con: $$R = 1 - \frac{C_p}{C_b}$$non è più un valore **intrinseco**, bensì un valore **apparente**. Pertanto, in presenza di polarizzazione, la corretta interpretazione richiede di distinguere tra:
- **coefficiente di reiezione intrinseco** $R_{i}$, valido solo se $C_{w} = C_{b}$
- **coefficiente di reiezione apparente** $R_{a}$, quando $C_{w} > C_{b}$
#### Comportamento del coefficiente di reiezione in funzione del flusso
Se si esegue una serie di esperimenti in cui si misura $R_{a}$ in funzione del **flusso di solvente** $J_{v}$​, si osserva che:
- Per **bassi valori di $J_{v}$​**, il coefficiente $R_{a}$​ **aumenta** con il flusso.
- Raggiunto un certo punto, il coefficiente **si stabilizza**.
- Oltre una soglia, può **decrescere**.
Questo comportamento è legato all’accumulo di soluto sulla membrana: all’aumentare di $J_{v}$​, si porta più soluto verso la membrana. Se la membrana lo **rigetta parzialmente**, il soluto si **accumula** e la concentrazione alla parete aumenta. A quel punto, la reiezione apparente peggiora, pur non essendo cambiata la **vera capacità selettiva della membrana**.
#### Valore massimo e decadimento del coefficiente apparente
Quando la curva $R_a(J_v)$ mostra un **massimo**, seguito da una **decrescita**, ciò indica che il sistema è entrato in una fase in cui:
- La **concentrazione a parete** è aumentata oltre il livello in cui si aveva equilibrio tra trasporto convettivo e diffusivo.
- Il **trasporto selettivo** della membrana è ora accompagnato da un effetto osmotico e polarizzante che **modifica l’apparenza** dei risultati sperimentali.
In questo regime, il valore di $R_{a}$ non rappresenta più le vere **proprietà della membrana**, ma è influenzato dalla **differenza tra** $C_{b}$ e $C_{w}$
#### Effetto della polarizzazione sulla stima dei parametri
Supponiamo ora che una membrana abbia un **coefficiente di riflessione intrinseco** $\sigma = \sigma_{1}$. In condizioni senza polarizzazione, tale coefficiente descrive correttamente il comportamento della membrana.
Tuttavia, in presenza di polarizzazione per concentrazione, la **concentrazione a parete** $C_{w}$ è maggiore della concentrazione nel bulk $C_{b}$, quindi anche il **flusso osmotico** $\Delta \Pi$ è alterato, con conseguente **riduzione del flusso di solvente**, secondo: $$J_v = L_p (\Delta P - \sigma \Delta \pi)$$Poiché $C_{w} > C_{b}$, anche la **pressione osmotica locale** è maggiore, e il flusso netto risulta **più basso** del previsto per una data $\Delta P$

#### Definizione rigorosa dei coefficienti
Per chiarire:
- **Reiezione intrinseca**: $$R_{i} = 1 - \frac{C_{p}}{C_{w}}$$
- **Reiezione apparente**: $$R_{a} = 1 - \frac{C_{p}}{C_{b}}$$In assenza di polarizzazione, $C_{w} \approx C_{b}$ e quindi $R_{i} \approx R_{a}$. In presenza di polarizzazione, invece, $C_{w} > C_{b}$, quindi: $$R_{a} < R_{i}$$
Il coefficiente apparente **sottostima** la reale capacità di ritenzione della membrana.
#### Implicazioni operative e interpretative
È essenziale riconoscere che **la polarizzazione non cambia le proprietà intrinseche della membrana**, ma **modifica le condizioni locali** alla sua interfaccia. Di conseguenza:
- I coefficienti misurati devono essere interpretati con cautela.
- È necessario **modellare** o **correggere** i dati sperimentali per tenere conto del **gradiente di concentrazione** tra bulk e parete.
Questo è particolarmente importante nei sistemi biologici, dove il comportamento delle proteine o dei colloidi può portare a **effetti non lineari** difficilmente rilevabili senza un'analisi dettagliata.
#### Concentrazione alla parete e permeato: influenza della polarizzazione
In condizioni ideali, la **concentrazione del soluto alla parete della membrana** $C_{w}$ coincide con quella nel **bulk** $C_{b}$. In tal caso, il **flusso di soluto nel permeato** $C_{p}$ può essere espresso come: $$C_p = S_1 \cdot C_b$$Dove $S_{1}$ è il **coefficiente intrinseco di permeazione** (complemento a uno del coefficiente di reiezione intrinseco).
Tuttavia, quando si verifica **polarizzazione per concentrazione**, la **concentrazione alla parete** $C_{w}$​ diventa **maggiore** di $C_{b}$​, e quindi il flusso di soluto nel permeato sarà: $$C_{p} = S_{1} \cdot C_{w}$$Poiché $C_{w} > C_{b}$, risulta che $C_{p}$ aumenta. Questo incremento viene erroneamente interpretato come un peggioramento della selettività della membrana, mentre in realtà le **proprietà intrinseche della membrana non sono cambiate**.
#### Errore nella stima della reiezione: coefficiente apparente
In pratica, ciò che si misura è sempre $C_{b}$, non $C_{w}$. Questo porta a una **stima errata del coefficiente di reiezione**, calcolata come: $$R_{a} = 1 - \frac{C_{p}}{C_{b}}$$Questo valore è detto **coefficiente di reiezione apparente**, in contrapposizione al **coefficiente intrinseco**: $$R_{i} = 1- \frac{C_{p}}{C_{w}}$$Poiché $C_{w} > C_{b}$, si ha inevitabilmente: $$R_{a} < R_{i}$$Questo spiega perché, **in presenza di polarizzazione**, il valore di $R$ che si osserva in laboratorio **diminuisce**, anche se la membrana è ancora perfettamente funzionante.
#### Comportamento della curva di reiezione col flusso
Se si riportano i valori del coefficiente di reiezione apparente $R_{a}$ in funzione del **flusso di solvente** $J_{v}$, si osserva un andamento caratteristico:
1. **Per bassi valori di $J_{v}$​**: il coefficiente di reiezione aumenta, avvicinandosi al valore intrinseco.
2. **Nella fase intermedia**: si osserva un **massimo** nella curva.
3. **Per alti valori di $J_{v}$​**: $R_a$ diminuisce a causa della **polarizzazione per concentrazione**, che innalza $C_{w}$​ e quindi aumenta $C_{p}$​.
Il risultato è che **il sistema sembra comportarsi peggio**, ma in realtà è solo la **concentrazione alla parete** a deviare dall’ipotesi ideale.
#### Illusione di perdita di selettività
Un operatore inesperto potrebbe pensare che la membrana **si sia danneggiata** (“è bucata”), vedendo che **nel permeato passa più soluto del previsto**. Ma il problema non è la membrana, bensì **la gestione delle condizioni operative**, in particolare:
- il flusso convettivo,
- la capacità di retrotrasporto per diffusione.
#### Correzione del coefficiente apparente
Se si è in grado di **stimare $C_{w}$​** tramite modelli o correlazioni (basate su:
- velocità del fluido,
- proprietà del soluto,
- caratteristiche della membrana), allora è possibile **correggere il valore apparente** e risalire al coefficiente di reiezione reale.
Il coefficiente corretto sarà: $$R_i = 1 - \frac{C_p}{C_w}$$Questo permette di costruire la **curva vera di reiezione**, depurata dagli effetti fluidodinamici. Tale curva mostra un comportamento asintotico verso $R_{i}$, ma **non decresce** come quella apparente.
#### Fluido dinamica e trasporto di materia
Il motivo della discrepanza tra $R_i$​ e $R_a$​ è da attribuirsi al modo in cui il **trasporto di soluto** avviene verso la membrana:
- **Per convezione** (trasporto diretto),
- **Per diffusione** (retrotrasporto dalla parete al bulk).
Se il **retrotrasporto diffusivo** è efficace, la concentrazione si uniforma ($C_{w} \approx C_{b}$) e i due coefficienti coincidono. 
#### Relazione tra reiezione intrinseca e apparente
Unendo le definizioni di **coefficiente di reiezione intrinseco** $R_{i}$​ e **apparente** $R_{a}$​, è possibile ottenere una relazione matematica che li metta in connessione, utile per correggere le misure sperimentali influenzate da fenomeni di polarizzazione.
Se si riporta nel grafico l’espressione: $$\log \left( \frac{R_a}{1 - R_a} \right)$$in funzione del **flusso di solvente** $J_{v}$, si ottiene un **diagramma lineare**. L'intercetta per $J_v = 0$ corrisponde proprio al **coefficiente di reiezione intrinseco** della membrana.
#### Utilità del modello nei sistemi reali
Lo scopo di questo approccio non è puramente teorico: serve per permettere l'analisi quantitativa del comportamento di **barriere eterogenee** come le membrane biologiche o sintetiche. Ad esempio, in un **capillare**, un flusso indotto da un'ostruzione può portare a un'elevata concentrazione locale di proteine alla parete, generando **polarizzazione per concentrazione**.
#### Conseguenze fisiopatologiche: formazione di placche
In caso di polarizzazione severa, la **concentrazione di lipoproteine** può raggiungere il limite di solubilità, causando **precipitazione** e **formazione di una placca**. Questo evento innesca ulteriori problemi:
- **Riduzione del diametro del vaso** (strizione),
- **Alterazione del flusso locale**,
- **Innesco di processi infiammatori o trombotici**.
La conoscenza dei fenomeni di trasporto permette di **modellare matematicamente** tali condizioni e affrontarle quantitativamente.
#### Ulteriori effetti della polarizzazione nei dispositivi a membrana
Oltre alla **gelificazione** e **precipitazione** di proteine, la polarizzazione può attivare un altro fenomeno importante: **l’assorbimento di proteine sulle superfici delle membrane**, specialmente se **idrofobiche** (come poli(sulfone) o polipropilene).
##### Superfici idrofobiche e assorbimento proteico
Le membrane con **poli-idrofobicità** tendono ad attrarre proteine. Nei dispositivi a **membrana simmetrica** con pori ampi, la **superficie di contatto interna** tra fluido e membrana è **molto maggiore** rispetto a quella esterna, aumentando l’opportunità di assorbimento.
### Cinetica di assorbimento proteico
Il fenomeno di assorbimento è dinamico e si sviluppa secondo una curva temporale caratteristica:
- **Crescita iniziale lineare** della quantità assorbita,
- **Picco (overshoot)**,
- **Leggera discesa**,
- **Stabilizzazione asintotica**.
Questo comportamento non è completamente reversibile. Nelle fasi successive, **l’assorbimento residuo modifica la biocompatibilità** della superficie e, se avviene **dentro i pori**, può portare al fenomeno di **fouling (sporcamento)**.
#### Riduzione del diametro dei pori e alterazione selettiva
Quando le proteine si assorbono su più strati, il **raggio effettivo del poro** diminuisce. Questo ha conseguenze dirette sulla selettività della membrana. Infatti, i coefficienti di riflessione e la permeabilità dipendono dal **rapporto tra il raggio del soluto** $r_{s}$ e il **raggio del poro** $r_{p}$.
Una riduzione di $r_{p}$ può portare a
- Aumento del **coefficiente di riflessione** $\sigma$
- Alterazione delle performance di **trasporto selettivo**
- Possibile **blocco del flusso** per soluti di dimensioni comparabili al poro
#### Effetti del ridimensionamento dei pori sulla separazione
Quando il **raggio dei pori** diventa **comparabile al raggio del soluto**, le **proprietà di separazione della membrana** cambiano sensibilmente. Questo effetto si manifesta anche nel **coefficiente di permeabilità idraulica** della membrana.
Ricordiamo che, in un modello semplificato, la permeabilità idraulica $L_{p}$ di una membrana omogenea con pori cilindrici e distribuiti uniformemente può essere correlata al **raggio medio dei pori** $r_{p}$ nel seguente modo: $$L_p \propto \varepsilon \cdot \frac{r_p^2}{\mu \cdot \tau}$$Dove:
- $\epsilon$ è la porosità
- $\mu$ la viscosità del fluido
- $\tau$ la tortuosità della membrana
Ne segue che una **riduzione significativa di $r_{p}$​** porta a una **diminuzione quadratica della permeabilità**. Se il diametro dei pori si riduce per effetto dello **sporcamento**, si può arrivare anche al **blocco totale** del flusso.
#### Polarizzazione e precipitazione proteica
Quando si filtra **plasma** o fluidi ad alta concentrazione proteica, si possono verificare fenomeni di **polarizzazione per concentrazione** che spingono le **proteine ad accumularsi alla parete** della membrana. Se la concentrazione locale supera la **solubilità** del sistema, le proteine **precipitano**.
##### Dove precipita il soluto
- **Sulla superficie**: il sistema può ancora gestirlo.
- **Dentro i pori**: si ha **intasamento strutturale**, con conseguente **incremento della resistenza idraulica** e **blocco progressivo del flusso**.
#### Diagnosi attraverso la variazione del flusso
Il cambiamento delle **proprietà della membrana** si riflette su due parametri principali:
1. **Permeabilità idraulica** $L_{p}$
2. **Selettività**
##### Con polarizzazione (senza fouling)
Il flusso $J_{v}$ cresce con $\Delta P$ e si raggiunge un **valore stazionario**
##### Con fouling:
- Il flusso **non si stabilizza**,
- Diminuisce progressivamente **anche a $\Delta P$ costante**,
- La membrana **diventa sempre meno efficiente** nel tempo.
#### Microfiltrazione vs emofiltrazione
##### Membrane da microfiltrazione
- **Simmetriche**, pori **grandi**,
- **Alta permeabilità iniziale**,
- Forte tendenza allo **sporcamento**,
- **Prestazioni degradano** nel tempo.
##### Membrane da emofiltrazione
- **Asimmetriche**, con **strato selettivo**,
- **Pori piccoli** in superficie, spugna interna non accessibile alle proteine,
- **Permeabilità idraulica iniziale più bassa**, ma **più stabile nel tempo**.
#### Effetti dell'uso a flusso costante
Se il sistema viene alimentato tramite **pompa peristaltica a flusso costante**, la **perdita di permeabilità** per fouling si traduce in: $$\text{Aumento di } \Delta P \propto \text{Resistenza idraulica}$$Ovvero, per **mantenere lo stesso flusso**, sarà necessaria **una maggiore pressione**, con conseguenti sollecitazioni meccaniche e rischi per la membrana.
#### Imprevedibilità nella selettività
La **selettività** può variare in maniera **imprevedibile** in presenza di fouling, poiché:
- Dipende da **dove** e **come** si formano i depositi proteici,
- Se il fouling **forma uno strato superficiale**, può agire come **filtro addizionale**,
- Se invece **ostruisce i pori**, modifica il **raggio di selezione**.
In entrambi i casi, si possono avere:
- **Aumenti della reiezione** (blocco dei soluti),
- O addirittura **passaggi non selettivi** se il flusso forza la permeazione in zone danneggiate.
#### Interconnessione tra polarizzazione e fouling
Il **fouling** è direttamente **favorito dalla polarizzazione per concentrazione**, perché:
- La polarizzazione **aumenta localmente la concentrazione di soluti**,
- Più soluto = maggiore rischio di **assorbimento**, **precipitazione**, **intasamento**.
$$\text{Polarizzazione} \Rightarrow \text{C}_w \uparrow \Rightarrow \text{Fouling} \uparrow \Rightarrow L_p \downarrow$$
# Lezione 29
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