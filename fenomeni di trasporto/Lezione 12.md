# Cinematica dei fluidi
Lo studio della cinematica dei fluidi si concentra sulla descrizione del movimento del fluido senza considerare le forze che agiscono su di esso. Questo permette di identificare i diversi schemi di flusso con cui un fluido può scorrere rispetto a una superficie solida, sia all'interno che all'esterno di essa. Sebbene le ipotesi alla base di questi concetti siano spesso restrittive, la loro applicazione risulta essenziale per comprendere il comportamento del fluido in movimento.
Un aspetto centrale dello studio della cinematica è la formulazione delle equazioni di bilancio, in particolare l'equazione di bilancio della materia, che esprime il principio di conservazione della massa. Infine, verrà introdotta l'equazione di Bernoulli, che descrive la relazione tra pressione, velocità e altezza in un flusso interno, ossia un fluido che scorre all'interno di un tubo. Dopo aver analizzato le condizioni di validità di questa equazione, sarà possibile estenderne l'applicazione a scenari più ampi e di natura fenomenologica.
## Flusso viscoso e flusso viscido
Un aspetto terminologico importante riguarda la distinzione tra **flusso viscoso** e **flusso inviscido**. Il flusso viscoso è caratterizzato dalla presenza di dissipazione di energia dovuta agli attriti interni del fluido durante il suo movimento. Al contrario, un flusso inviscido si riferisce a un modello ideale in cui non vi è alcuna resistenza tra gli strati fluidi, il che implica l'assenza di dissipazione energetica.
Sebbene i fluidi ideali non esistano in natura, il concetto di flusso inviscido è utile per semplificare l'analisi in determinate condizioni. Un esempio pratico è il confronto tra il comportamento di un fluido reale e il modello teorico di fluido perfetto.
## Classificatore dei flussi: uniforme, stazionario e transitorio
Un altro elemento fondamentale è la distinzione tra diverse tipologie di flusso:
- **Flusso uniforme**: la velocità del fluido non varia nello spazio, ma può cambiare nel tempo.
- **Flusso stazionario**: la velocità in un determinato punto dello spazio rimane costante nel tempo.
- **Flusso transitorio**: la velocità cambia nel tempo, il che implica che le condizioni del flusso non sono costanti nel tempo.
Questa distinzione è particolarmente importante nella formulazione delle equazioni di bilancio, poiché la loro struttura dipende dalla natura del flusso considerato.
### Fluidi comprimibili e incomprimibili
I fluidi possono essere classificati anche in base alla loro comprimibilità:
- **Fluido incomprimibile**: la densità rimane costante sia nel tempo che nello spazio. Questa approssimazione è spesso adottata nello studio dei liquidi, poiché la variazione di densità è trascurabile in molte applicazioni pratiche.
- **Fluido comprimibile**: la densità varia nello spazio e nel tempo, caratteristica tipica dei gas, per i quali la variazione di pressione e temperatura può influenzare significativamente la densità.
L'approssimazione di incomprimibilità semplifica notevolmente la scrittura delle equazioni di bilancio e viene comunemente adottata nello studio dei flussi liquidi.
### fluidi monodimensionali e bidimensionali
Il moto del fluido può essere analizzato in diverse dimensioni:
- **Flusso tridimensionale**: la velocità del fluido varia lungo tutti e tre gli assi coordinati, insieme ad altre grandezze come la pressione e gli sforzi interni.
- **Flusso bidimensionale**: il moto del fluido presenta variazioni significative solo in due direzioni, permettendo una semplificazione del problema.
- **Flusso unidimensionale**: la velocità varia solo lungo un’unica direzione, mentre si assume costante lungo le altre.
Un esempio di flusso unidimensionale è quello di un fluido incomprimibile che scorre all'interno di un tubo a sezione costante. In questa configurazione, la velocità può variare lungo il raggio del tubo, ma non lungo l’asse principale del flusso, se si assume che il regime sia stazionario.
## Descrizione cinematica del flusso
![[image-668.png]]
Per descrivere il moto di un fluido, è utile osservare come gli elementi fluidi si spostano nello spazio. Questo è spesso realizzato attraverso esperimenti pratici di visualizzazione, i quali consentono di identificare schemi specifici di movimento. La cinematica dei fluidi prevede diverse modalità di descrizione del flusso, che saranno fondamentali per la successiva formulazione delle equazioni di bilancio.
### Schemi di descrizione del moto del fluido
Per analizzare il movimento del fluido, si possono utilizzare diversi schemi di descrizione, ognuno dei quali fornisce un punto di vista differente sulla dinamica del fluido. Questi schemi sono fondamentali per comprendere il comportamento del fluido e per formulare equazioni matematiche che ne descrivano il moto.
I quattro principali schemi di descrizione del flusso sono:
1. **Descrizione Lagrangiana**  
    In questo approccio, si segue il movimento di una singola particella fluida nel tempo, tracciandone la posizione e la velocità in funzione del tempo. Questo metodo è utile quando si vuole analizzare la traiettoria di specifiche particelle fluide, ma risulta complesso per lo studio di sistemi di flusso più ampi.
2. **Descrizione Euleriana**  
    In questo caso, si studia il fluido analizzando il comportamento del flusso in punti fissi dello spazio, osservando come la velocità e le altre proprietà variano in funzione della posizione e del tempo. Questo approccio è il più utilizzato nello studio dei fenomeni di trasporto, poiché consente di descrivere il campo di velocità del fluido in modo più pratico.
3. **Linee di corrente**  
    Sono linee tangenti in ogni punto al vettore velocità del fluido. Esse forniscono una rappresentazione istantanea del flusso e mostrano la direzione del moto in ogni punto dello spazio. In condizioni di regime stazionario, le linee di corrente coincidono con le traiettorie seguite dalle particelle fluide.
4. **Linee di traccia e linee di pathline**  
    Le linee di traccia rappresentano il percorso seguito da una particella fluida nel tempo, mentre le pathline (linee di traiettoria) sono le curve descritte da una particella in un determinato periodo di osservazione.
### Equazione di continuità e conservazione della massa
![[image-670.png]]
Uno dei principi fondamentali nello studio dei fluidi è il **principio di conservazione della massa**, che afferma che la massa di un fluido in un sistema chiuso rimane costante nel tempo. Questo principio è espresso matematicamente attraverso l’**equazione di continuità**, che descrive la relazione tra la variazione della densità e la velocità del fluido.
Nel caso generale tridimensionale, l’equazione di continuità è espressa come: $$\frac{\partial \rho}{\partial t} + \nabla \cdot(\rho \text{v}) = 0$$Dove:
- $\rho$ è la densità del fluido
- $\text{v}$ è il vettore velocità
- $\nabla \cdot (\rho \text{v})$ rappresenta la divergenza del flusso di massa.
Nel caso di un fluido incomprimibile, dove la densità è costante nel tempo e nello spazio, l’equazione di continuità si semplifica in: $$\nabla \cdot \text{v} = 0$$Questa equazione indica che la divergenza del campo di velocità è nulla, il che significa che il volume di fluido che entra in una regione è uguale al volume che ne esce.
Nel caso di un flusso unidimensionale, come un fluido che scorre in un condotto di sezione variabile, l’equazione di continuità assume la forma: $$A_{1}v_{1} = A_{2}v_{2}$$Dove:
- $A_{1}$ e $A_{2}$ sono le sezioni trasversali del condotto nei punti 1 e 2.
- $v_{1}$ e $v_{2}$ sono le velocità del fluido nei rispettivi punti.
Questa relazione mostra che, in un fluido incomprimibile, una riduzione dell’area della sezione comporta un aumento della velocità e viceversa.
### Equazione di Bernoulli
L’equazione di Bernoulli è una delle più importanti nella dinamica dei fluidi e deriva dal principio di conservazione dell'energia. Essa descrive la relazione tra la pressione, la velocità e l'altezza in un fluido ideale che scorre lungo una linea di corrente.
L’equazione di Bernoulli è espressa come: $$P + \frac{1}{2} \rho v^2 + \rho gh = \text{costante}$$Dove:
- $P$ è la pressione del fluido
- $v$ è la velocità del fluido
- $g$ l'accelerazione gravitazionale
- $h$ l'altezza del fluido rispetto a un riferimento.
Questa equazione mostra che lungo una linea di corrente, la somma della pressione statica, dell’energia cinetica per unità di volume e dell’energia potenziale per unità di volume rimane costante.
L'equazione di Bernoulli trova applicazione in numerosi fenomeni, tra cui:
- La misura della velocità del fluido attraverso un tubo di Pitot,
- Il funzionamento dei venturimetri e dei tubi di flusso,
- L’analisi delle forze aerodinamiche sulle ali degli aerei.
Tuttavia, è importante sottolineare che l’equazione di Bernoulli è valida solo per fluidi ideali, privi di viscosità e in regime stazionario. Nei casi reali, dove sono presenti attriti e perdite di carico, è necessario includere termini correttivi.
### Descrizione del moto del fluido: traiettorie, linee di flusso e tubo di flusso
![[image-669.png]]
#### Traiettorie del fluido
Il moto del fluido può essere descritto attraverso le **traiettorie**, che rappresentano l’insieme dei punti attraversati dagli elementi fluidi durante il loro movimento. Esse forniscono una descrizione reale del percorso seguito dalle particelle fluide sia all’interno di un tubo che all’esterno di una superficie solida.
#### Linee di flusso (streamlines)
Oltre alle traiettorie effettive, si introducono le **linee di flusso** (_streamlines_), che sono linee teoriche immaginarie. La loro principale caratteristica è che, in ogni punto, sono **tangenti al vettore velocità** del fluido in quel particolare istante. A differenza delle traiettorie, che descrivono il cammino effettivo di una particella nel tempo, le linee di flusso rappresentano una fotografia istantanea del campo di velocità.
Un concetto strettamente legato alle linee di flusso è quello di **tubo di flusso**, che è una regione del fluido delimitata da linee di flusso. Poiché le linee di flusso non possono essere attraversate dagli elementi fluidi, il tubo di flusso rappresenta un volume isolato in cui il fluido si muove.
#### Proprietà delle linee di flusso
Le linee di flusso presentano alcune proprietà fondamentali:
1. **Un elemento fluido non può attraversare una linea di flusso.**  
    Poiché la velocità è sempre tangente alla linea di flusso, il fluido scorre lungo di essa senza mai oltrepassarla.
2. **Le linee di flusso non si possono incrociare.**  
    Se due linee di flusso si intersecassero, nel punto di intersezione il fluido avrebbe più direzioni di velocità contemporaneamente, il che è impossibile.
3. **Un elemento fluido segue sempre la stessa linea di flusso.**  
    Se una particella fluida si trova su una determinata linea di flusso, continuerà a muoversi lungo di essa senza deviare.
4. **Vicino a una superficie solida, le linee di flusso seguono la forma della superficie.**  
    Se la superficie è impermeabile, il fluido non può attraversarla, e quindi le linee di flusso si modellano sulla geometria dell'ostacolo. Questo principio è alla base dello studio dell’aerodinamica e della fluidodinamica applicata.
#### Streaklines e visualizzazione del flusso
Un altro tipo di rappresentazione spaziale del flusso è costituito dalle **streaklines**, che rappresentano il luogo dei punti attraversati, in sequenza temporale, dagli elementi fluidi che passano attraverso una determinata posizione.
Un esempio pratico di streaklines è ottenuto attraverso **esperimenti di visualizzazione del flusso**, in cui si utilizza un tracciante come il fumo per osservare il comportamento del fluido. Questa tecnica viene comunemente impiegata nell'industria automobilistica e aeronautica per studiare la resistenza aerodinamica dei veicoli.
Ad esempio, per migliorare le prestazioni delle automobili da corsa, come quelle di Formula 1, si generano flussi di fumo attorno al veicolo per osservare come il fluido scorre sulla superficie della carrozzeria. Lo stesso principio viene applicato agli aerei, dove la velocità elevata del flusso d'aria induce un comportamento simile a quello di un fluido liquido, permettendo un’analogia tra l’aerodinamica e l’idrodinamica.
#### Esperimento di Reynolds e transizione da flusso laminare e turbolento
![[image-671.png]]
Un concetto fondamentale nella dinamica dei fluidi è la transizione tra **flusso laminare** e **flusso turbolento**, che può essere studiata attraverso l’**esperimento di Reynolds**.
L’esperimento consiste nel far scorrere un fluido all'interno di un tubo e rilasciare un tracciante colorato per osservare il comportamento del flusso. A basse velocità, il tracciante si muove lungo linee ben definite, indicando un **flusso laminare**, caratterizzato da strati di fluido che scorrono paralleli senza mescolarsi.
All’aumentare della velocità, si verifica un trasporto radiale di quantità di moto che rimescola gli elementi fluidi nella sezione del tubo. Quando la velocità supera una certa soglia critica, il flusso diventa **turbolento**, e il tracciante si disperde caoticamente in tutta la sezione del tubo.
Questo fenomeno può essere descritto attraverso il numero di Reynolds ($\mathrm{Re}$), definito come: $$\mathrm{Re} = \frac{\rho v D}{\mu}$$Dove:
- $\rho$ è la densità del fluido
- $v$ è la velocità media del fluido
- $D$ è il diametro del tubo
- $\mu$ è la viscosità dinamica del fluido
Quando $\mathrm{Re}$ è inferiore a un valore critico ($\approx 2000$), il flusso è **laminare**. Quando $\mathrm{Re}$ supera un valore di circa $4000$, il flusso diventa **turbolento**.
#### Differenze tra flusso laminare e turbolento
- **Flusso laminare:** le particelle fluide si muovono in strati paralleli, senza mescolarsi. Il profilo di velocità mostra una velocità massima al centro del tubo e minima sulle pareti.
- **Flusso turbolento:** le particelle fluide si muovono in modo caotico e si mescolano, generando vortici e irregolarità nella velocità.
#### Profilo di velocità nei diversi tipi di flusso
Nel caso di un flusso laminare all'interno di un tubo, la velocità segue una distribuzione **parabolica**, con valore massimo al centro e minimo vicino alle pareti. Questo comportamento può essere descritto dall'equazione: $$v(r) = v_{\text{max}}\left( 1 - \frac{r^2}{R^2} \right)$$Dove:
- $v(r)$ è la velocità alla distanza $r$ dall'asse centrale
- $v_{\text{max}}$ è la velocità massima al centro
- $R$ è il raggio del tubo
Nel caso di un flusso turbolento, invece, il profilo di velocità tende a essere più uniforme, poiché il trasporto di quantità di moto radiale provoca un rimescolamento della velocità in tutta la sezione del tubo.
#### Profilo di velocità in regimi turbolenti
Quando la velocità di un fluido all'interno di un tubo è molto elevata, il **profilo di velocità** assume una distribuzione quasi uniforme lungo la sezione del tubo. Questo si definisce **profilo piatto**, poiché la maggior parte del fluido si muove con una velocità simile. Tuttavia, in prossimità della parete del tubo, il fluido è soggetto alla **condizione di aderenza**, secondo cui la velocità del fluido a contatto con una superficie solida ferma deve essere zero.
In questa regione molto sottile vicino alla parete si verifica un rapido cambiamento della velocità, generando un **gradiente di velocità** tra la superficie solida e il fluido in movimento. Poiché questa zona di transizione è molto ristretta, si può approssimare la distribuzione della velocità come **uniforme** nella maggior parte della sezione del tubo. Quando ciò avviene, il fluido si dice in **regime turbolento**.
Al contrario, se il fluido si muove in **strati paralleli che non si mescolano**, il flusso viene definito **laminare**. In questo caso, la velocità varia gradualmente dalla parete al centro del tubo, seguendo un **profilo parabolico**.
#### Numero di Reynolds: criterio per la transizione dei regimi di flusso
La distinzione tra flusso laminare e turbolento è determinata da un parametro adimensionale noto come **numero di Reynolds**, che rappresenta il rapporto tra le forze inerziali e le forze viscose all'interno del fluido.
Il numero di Reynolds è definito come: $$\mathrm{Re} = \frac{\rho v D}{\mu}$$
- $\rho$ è la densità del fluido
- $v$ è la velocità media del fluido
- $D$ è il diametro del fluido
- $\mu$ è la viscosità dinamica del fluido
Le soglie indicative per la classificazione del regime di flusso sono:
- **Re<2300** → Flusso **laminare**, caratterizzato da strati di fluido che scorrono paralleli senza mescolarsi.
- **Re>4000** → Flusso **turbolento**, caratterizzato da movimenti caotici e vorticosi che rimescolano il fluido.
- **2300 < Re < 4000** → Flusso **transitorio**, una fase intermedia in cui il flusso laminare sta evolvendo verso il regime turbolento.
### Trasporto nei fluidi: molecolare e convettivo
Quando un fluido è in movimento, esso non solo si sposta nello spazio, ma trasporta con sé materia e proprietà fisiche, come **energia, calore o quantità di moto**. Questo trasporto può avvenire attraverso due meccanismi distinti:
1. **Trasporto molecolare** → Dovuto alla diffusione su scala microscopica, come la diffusione termica o di concentrazione.
2. **Trasporto convettivo** → Avviene quando il fluido, muovendosi macroscopicamente, trasporta le sue proprietà da una regione all'altra.
Il trasporto convettivo è descritto matematicamente dal prodotto tra la velocità del fluido e la concentrazione della proprietà trasportata: $$J_{\text{conv}} = vC$$Dove $J_{\text{conv}}$ è il flusso convettivo della proprietà e $C$ è la sua concentrazione
## Descrizione del trasporto: approccio euleriano e lagrangiano
![[image-672.png]]
Esistono due modi distinti per descrivere il trasporto di una proprietà nei fluidi, che corrispondono a due diversi sistemi di riferimento:
1. **Approccio Euleriano**
    - L'osservatore è **fisso nello spazio** e analizza il fluido che scorre attraverso un determinato volume di controllo.
    - In questo caso, si descrive come una proprietà varia nel tempo e nello spazio osservando il fluido **da un punto di vista esterno**.
    - Questo metodo è ampiamente utilizzato nelle equazioni di bilancio, in quanto permette di studiare le variazioni di grandezze fisiche all’interno di una regione di controllo.
2. **Approccio Lagrangiano**
    - L’osservatore **segue il moto di una particella fluida** nel tempo, come se fosse solidale con essa.
    - Si descrive quindi l’evoluzione delle proprietà del fluido **dal punto di vista della particella stessa**.
    - Questo metodo è utile per tracciare il movimento individuale delle particelle fluide, come nella simulazione delle traiettorie.
### Differenze tra i due approcci
Il cambio di sistema di riferimento non altera i principi fondamentali della fisica, come il **principio di conservazione della materia, della quantità di moto e dell'energia**. Tuttavia, modifica il modo in cui questi principi vengono espressi matematicamente.
Nell’approccio Euleriano, la variazione temporale di una proprietà è osservata **da un punto fisso nello spazio**, mentre nell’approccio Lagrangiano essa è descritta **dal punto di vista della particella in movimento**. Questo porta a differenze nella formulazione delle equazioni di bilancio, pur mantenendo inalterato il principio fisico alla base.
Nello studio del trasporto nei fluidi, esistono due approcci fondamentali:
1. **Approccio Lagrangiano** → Si segue una **massa di fluido** mentre si muove e si deforma nel tempo.
2. **Approccio Euleriano** → Si analizza il fluido all'interno di un **volume di controllo fisso**, osservando le variazioni delle proprietà che entrano ed escono da esso.
Questa distinzione è cruciale per la formulazione delle equazioni di bilancio e influenza la modalità con cui il trasporto di materia, energia e quantità di moto viene descritto matematicamente.
#### Differenza fondamentale tra i due approcci

| **Caratteristica**             | **Approccio Lagrangiano**                                  | **Approccio Euleriano**                                 |
| ------------------------------ | ---------------------------------------------------------- | ------------------------------------------------------- |
| **Sistema di riferimento**     | Si muove con la massa di fluido                            | Fisso nello spazio                                      |
| **Volume di controllo**        | Segue il movimento del fluido e può deformarsi             | Volume fisso nello spazio                               |
| **Osservazione del trasporto** | Il fluido non "entra" né "esce", si muove con il sistema   | Si analizza cosa entra ed esce dal volume di controllo  |
| **Esempio fisico**             | Viaggiare dentro un fluido senza percepirne lo spostamento | Osservare un fiume da riva e misurare l'acqua che passa |

L’apparente semplicità di questa distinzione ha in realtà un impatto significativo sulla formulazione matematica delle equazioni del trasporto. La scelta dell’approccio influisce **sulla descrizione della variazione temporale di una proprietà** e sulla modalità con cui si scrivono le equazioni di bilancio.
### Esempio pratico: trasporto di un contaminante in un fiume
#### Approccio Lagrangiano
![[image-673.png]]
Se adottiamo un approccio Lagrangiano per analizzare il trasporto di un contaminante in un fiume:
- Seguiamo una **massa di fluido specifica** nel suo movimento lungo il fiume.
- L’equazione di bilancio descrive **quanto contaminante è presente nella massa seguita**.
- Non percepiamo lo spostamento del fluido, ma solo le variazioni della quantità di contaminante all'interno della massa fluida.
Poiché la massa di fluido si sposta con la corrente, essa si troverà in zone diverse del fiume nel tempo, esposta a diverse concentrazioni di contaminante. Tuttavia, l’osservatore **immerso nel fluido** non si accorge del movimento, ma solo delle variazioni della concentrazione del contaminante nel tempo.
Un'analogia comune è il viaggio in un treno ad alta velocità: **se si è all'interno del treno, non si percepisce il movimento**, poiché ci si sposta con esso.
#### Approccio Euleriano
Se adottiamo invece un approccio Euleriano:
- Consideriamo un **volume fisso del fiume** e analizziamo il **flusso di contaminante che entra ed esce** da esso.
- La variazione della quantità di contaminante è determinata dalla **differenza tra ingresso e uscita** di sostanza nel volume considerato.
- Questo metodo permette di monitorare il trasporto e la diffusione del contaminante in una regione specifica del fiume.
Un’analogia con l’esperienza quotidiana è osservare il fiume **da riva**, misurando quanta acqua passa attraverso un determinato punto in un certo intervallo di tempo.
### Teoria del trasporto di Reynolds
L’essenza della teoria del trasporto, nota come **Reynolds Transport Theorem (RTT)**, risiede proprio in questa distinzione tra i due approcci.
#### Concetto base
- **Nel volume di controllo Euleriano**, la quantità di "materia" (massa, energia, quantità di moto) cambia a causa del flusso di ingresso e uscita.
- **Nella massa di controllo Lagrangiana**, la quantità totale di materia rimane costante, ma la sua distribuzione può variare nel tempo.
L’RTT stabilisce una relazione tra queste due prospettive, permettendo di trasformare un'equazione formulata nel riferimento Lagrangiano in un'equazione formulata nel riferimento Euleriano e viceversa.
#### Effetti sulla conservazione delle proprietà fisiche
Le quantità di **massa, energia e quantità di moto** possono variare in base al tipo di trasporto considerato:
- **Per la massa**, il volume di controllo Euleriano considera il bilancio tra entrate e uscite.
- **Per l'energia**, bisogna considerare contributi di conduzione o sorgenti termiche.
- **Per la quantità di moto**, si devono includere le forze esterne che agiscono sul fluido.
#### Analogia per comprendere l'approccio Lagrangiano e Euleriano
Per comprendere meglio la differenza tra il punto di vista **Lagrangiano** ed **Euleriano**, immaginiamo di essere su un treno:
- **Se siete sul treno**, per voi esso appare fermo. Per percepire il movimento, dovete affacciarvi dal finestrino e osservare l'ambiente esterno. Questo rappresenta il **punto di vista Lagrangiano**, in cui ci si muove insieme al fluido e si analizzano le variazioni interne della proprietà studiata, senza percepire il trasporto da una zona all’altra.
- **Se siete fermi in stazione**, vedete chiaramente il treno che passa davanti a voi e potete misurare la sua velocità. Questo è l’**approccio Euleriano**, in cui si osserva un volume fisso nello spazio e si analizza il flusso di materia che entra ed esce.
Questa distinzione è cruciale quando si descrive matematicamente il **trasporto di una proprietà**, come la concentrazione di un contaminante in un fluido.
### Bilancio di massa nel riferimento lagrangiano ed euleriano
#### Descrizione del bilancio nel riferimento Lagrangiano
Se analizziamo la concentrazione di un contaminante nel fluido adottando un approccio **Lagrangiano**, seguiamo una massa fluida nel suo movimento:
- La concentrazione cambia **solo nel tempo** a causa di processi interni, come reazioni chimiche o diffusione.
- Non percepiamo direttamente il flusso di ingresso o uscita della materia, poiché ci muoviamo con essa.
- Matematicamente, la variazione temporale della concentrazione è espressa come **derivata totale**: $$\frac{dC}{dt}$$
Dove $C$ è la concentrazione del contaminante e la derivata totale rappresenta la variazione nel tempo **seguendo la massa fluida**.
#### Descrizione del bilancio nel riferimento Euleriano
![[image-674.png]]
Se invece analizziamo il trasporto del contaminante in un **volume fisso di controllo**, dobbiamo considerare:
1. **Accumulo interno di materia nel volume**.
2. **Flusso netto del contaminante che entra ed esce dal volume di controllo**.
3. **Generazione o consumo del contaminante** dovuto a reazioni chimiche o altri fenomeni.
In questo caso, la variazione della concentrazione è descritta da una **derivata parziale**, che tiene conto sia delle variazioni nel tempo sia di quelle nello spazio: $$\frac{\partial C}{\partial t} + \nabla \cdot (\text{v}C) = G$$Dove:
- $\frac{\partial C}{\partial t}$ rappresenta la variazione temporale della concentrazione nel volume di controllo
- $\nabla \cdot (\text{vC})$ è il termine contenitivo che tiene conto del trasporto spaziale del contaminante.
- $G$ rappresenta l'eventuale generazione o consumo del contaminante dovuto a reazioni chimiche.
#### Differenze chiave tra i due approcci
| **Caratteristica**             | **Approccio Lagrangiano**                                 | **Approccio Euleriano**                                              |
| ------------------------------ | --------------------------------------------------------- | -------------------------------------------------------------------- |
| **Sistema di riferimento**     | Si muove con la massa fluida                              | Fisso nello spazio                                                   |
| **Osservazione del trasporto** | La massa si sposta, la concentrazione cambia internamente | Si misura l’ingresso e l’uscita di materia dal volume di controllo   |
| **Descrizione matematica**     | Derivata totale ($\frac{d}{dt}$)                          | Derivata parziale $\frac{\partial}{\partial t}$+ variazioni spaziali |
| **Esempio**                    | Viaggiare su un treno senza percepirne la velocità        | Osservare il treno passare da una stazione                           |

Questa distinzione ha **un impatto cruciale** sulla formulazione delle equazioni di bilancio, poiché nell’approccio Euleriano bisogna esplicitamente considerare il **trasporto convettivo** del fluido, mentre nell’approccio Lagrangiano la concentrazione cambia solo per processi interni alla massa fluida.
#### Interpretazione della variazione temporale nelle equazioni di bilancio
Quando si scrive l’equazione di bilancio per una proprietà trasportata da un fluido, la forma della derivata temporale cambia a seconda del sistema di riferimento adottato:
- **Nel riferimento Lagrangiano**, la variazione della proprietà avviene **solo nel tempo**, perché l’osservatore si muove con la massa di fluido.
- **Nel riferimento Euleriano**, la variazione della proprietà include sia il contributo temporale sia quello spaziale, poiché si analizza un volume fisso.
Matematicamente, la relazione tra le due descrizioni è espressa attraverso l’operatore **derivata materiale**: $$\frac{dC}{dt} = \frac{\partial C}{\partial x} + \text{v} \cdot \nabla C$$Dove:
- $\frac{\partial C}{\partial t}$ rappresenta la variazione temporale osservata in un punto fisso
- $\text{v} \cdot \nabla C$ rappresenta il contributo del trasporto spaziale della proprietà dovuto al movimento del fluido.
Questa espressione evidenzia come il termine aggiuntivo ($\text{v} \cdot \nabla C$) sia presente solo nella descrizione **Euleriana**, poiché è necessario considerare le variazioni spaziali del trasporto.
#### Esempio applicativo: flusso in un tubo a sezione variabile
![[image-675.png]]
Consideriamo un fluido che scorre attraverso un tubo con una sezione che si restringe progressivamente:
- Nel **tratto a sezione costante**, il flusso è uniforme e la velocità rimane invariata.
- Nel **tratto convergente**, la sezione diminuisce, quindi la velocità del fluido aumenta.
Se analizziamo la variazione della velocità lungo il tubo:
- **Dal punto di vista Euleriano**, la velocità cambia nello spazio, quindi la sua accelerazione contiene un termine spaziale.
- **Dal punto di vista Lagrangiano**, un elemento fluido percepisce solo la sua accelerazione nel tempo, senza considerare direttamente la variazione spaziale.
Matematicamente, l’accelerazione totale è data da: $$\frac{D\text{v}}{Dt} = \frac{\partial\text{v}}{\partial x} + (\text{v} \cdot \nabla)\text{v}$$Dove:
- $\frac{\partial\text{v}}{\partial t}$ è l'accelerazione locale nel tempo
- $(\text{v} \cdot \nabla)\text{v}$ è il contributo dell'accelerazione convettiva dovuta alle variazioni spaziali della velocità.
Questa equazione dimostra come **un’analisi in riferimento fisso (Euleriano) includa contributi spaziali alla variazione della velocità**, mentre un’analisi in riferimento mobile (Lagrangiano) descriva solo la variazione temporale percepita dall’elemento fluido.
#### Derivata sostanziale e ruolo delle variazioni temporali e spaziali
Nella descrizione del trasporto nei fluidi, invece di distinguere tra **derivata totale** e **derivata parziale** della concentrazione rispetto al tempo, si introduce un'unica derivata, chiamata **derivata sostanziale** o **derivata materiale**.
Questa derivata combina due contributi distinti:
1. **La variazione temporale locale**, ossia il cambiamento della proprietà in un punto fisso dello spazio.
2. **La variazione spaziale dovuta al movimento del fluido**, che tiene conto del fatto che una particella fluida, spostandosi, può attraversare regioni con proprietà diverse.
Matematicamente, la derivata sostanziale è definita come: $$\frac{D\phi}{Dt} = \frac{\partial \phi}{\partial t} + (\text{v} \cdot \nabla )\phi$$Dove:
- $\frac{D\phi}{Dt}$ è la derivata sostanziale della proprietà $\phi$
- $\frac{\partial \phi}{\partial t}$ è la derivata parziale rispetto al tempo (variazione temporale locale)
- $(\text{v} \cdot \nabla )\phi$ rappresenta la variazione spaziale della proprietà dovuta al movimento del fluido (trasporto convettivo).
Questa derivata unifica la descrizione lagrangiana e quella euleriana, permettendo di esprimere in un’unica equazione il cambiamento complessivo della proprietà.
#### Flusso stazionario e uniforme: differenze concettuali
Un altro concetto chiave nella dinamica dei fluidi riguarda la distinzione tra **flusso stazionario** e **flusso uniforme**
- **Un flusso è stazionario** se la velocità in ogni punto non varia nel tempo. Tuttavia, la velocità può variare da un punto all'altro nello spazio.
- **Un flusso è uniforme** se la velocità rimane costante **in ogni punto** dello spazio.
Per comprendere meglio, immaginiamo un fluido che scorre attraverso un **tubo con sezione variabile**:
- Nella sezione cilindrica del tubo, dove il diametro è costante, la velocità media in sezione è costante → **flusso uniforme**.
- Nella sezione convergente, dove il diametro si restringe progressivamente, la velocità aumenta lungo la direzione del flusso → **flusso non uniforme**.
- Se la portata rimane costante nel tempo, il flusso è **stazionario** perché la velocità in ogni punto non cambia nel tempo.
Questa distinzione è importante per comprendere come varia la velocità e, di conseguenza, l’accelerazione del fluido.
#### Concetto di accelerazione nei fluidi
L’accelerazione di un elemento fluido è determinata da due componenti principali:
1. **Accelerazione locale** → Dovuta a variazioni della velocità nel tempo.
2. **Accelerazione convettiva** → Dovuta a variazioni della velocità nello spazio.
Matematicamente, l'accelerazione totale di un fluido è espressa come: $$\frac{D\text{v}}{Dt} = \frac{\partial\text{v}}{\partial t} + (\text{v} \cdot \nabla)\text{v}$$Dove:
- $\frac{\partial\text{v}}{\partial t}$ è l'accelerazione locale (zero per un flusso stazionario)
- $(\text{v} \cdot \nabla)\text{v}$ è l'accelerazione convettiva, che esiste anche in un flusso stazionario se la velocità cambia nello spazio.
Ad esempio, in un **ugello convergente**, la velocità aumenta lungo la direzione del flusso, quindi anche se il flusso è stazionario, esiste un’accelerazione dovuta alla variazione spaziale della velocità.
##### Caso particolare: accelerazione in sezione cilindrica
Se il fluido scorre in un tratto a **sezione costante** del tubo e il flusso è stazionario e uniforme:
- La velocità non varia nel tempo → **accelerazione locale nulla**.
- La velocità non varia nello spazio → **accelerazione convettiva nulla**.
Quindi, in questo caso, l’accelerazione totale è **zero**.
### Ruolo della derivata sostanziale nelle equazioni di bilancio
La derivata sostanziale è fondamentale nella formulazione delle **equazioni di bilancio** per il trasporto di massa, energia e quantità di moto.
Quando si analizza un sistema in riferimento **Euleriano**, la variazione temporale della proprietà deve includere sia il contributo locale che quello spaziale.  
Nell’approccio **Lagrangiano**, invece, la proprietà varia solo in funzione del tempo seguendo una particella fluida.
#### Applicazione alla quantità di moto
La velocità è legata alla quantità di moto attraverso la relazione: $$\text{p} = m\text{v}$$Dove $\text{p}$ è la quantità di moto, $m$ la massa di fluido.
Se il fluido è soggetto a forze esterne, la sua quantità di moto cambia secondo la seconda legge di Newton: $$\frac{D\text{p}}{Dt}= \sum\text{F}$$Dove $\sum\text{F}$ rappresenta la somma delle forze applicate.
Se il fluido è in un regime stazionario ma la velocità varia nello spazio (ad esempio in un ugello), la quantità di moto cambia **per effetto dell’accelerazione convettiva**.
## Equazione di bilancio della massa: sistemi chiusi e aperti
Un sistema può essere analizzato in termini di **conservazione della massa**, principio fondamentale che afferma che la quantità totale di materia all’interno di un sistema non può variare se non per effetto di flussi entranti e uscenti o per fenomeni di generazione o consumo.
A seconda della natura del sistema considerato, la formulazione matematica dell’equazione di bilancio può variare. Possiamo distinguere due casi principali:
1. **Sistema chiuso** (o isolato), in cui non vi è scambio di materia con l’ambiente esterno.
2. **Sistema aperto**, in cui la materia può fluire attraverso i confini del sistema.
### Caso 1: sistema chiuso (massa costante nel tempo)
![[image-676.png]]
Se il sistema è **chiuso**, ovvero non avviene alcun ingresso o uscita di materia, il principio di conservazione della massa implica che la quantità totale di massa all'interno del sistema rimane costante nel tempo: $$\frac{dm}{dt} = 0$$Dove $m$ rappresenta la massa contenuta nel sistema.
Questa formulazione indica che la velocità di variazione della massa è nulla, poiché non vi è scambio di materia con l’esterno. In altre parole, un sistema chiuso è caratterizzato dall'assenza di ingresso e uscita di massa, quindi l’equazione di bilancio è particolarmente semplice.
### Caso 2: sistema aperto (volume di controllo con scambio di massa)
![[image-679.png]]
Nel caso di un **sistema aperto**, la materia può entrare ed uscire dal volume di controllo attraverso superfici di ingresso e di uscita. Un tipico esempio è un condotto o un tubo in cui il fluido scorre, entrando da una sezione e uscendo da un’altra.
Immaginiamo un volume di controllo delimitato da **superfici di ingresso e uscita**, attraverso le quali la materia viene scambiata con l’ambiente esterno. In questo caso, l’equazione di conservazione della massa assume la forma di un **bilancio netto**:
Dove:
- $\dot{m}_{in}$ è la portata massica entrante
- $\dot{m}_{out}$ è la portata massica uscente.
- $\frac{dm}{dt}$ è la variazione della massa contenuta all'interno del volume di controllo.
Se il sistema è in **regime stazionario**, la massa contenuta nel volume di controllo non cambia nel tempo, quindi: $$\dot{m}_{in} = \dot{m}_{out}$$In questo caso, la massa che entra è esattamente uguale alla massa che esce, il che significa che il flusso di materia è costante.
#### Formulazione differenziale della conservazione della massa
![[image-680.png]]
Per generalizzare l’equazione di bilancio della massa in un sistema aperto, dobbiamo considerare la distribuzione spaziale della densità e della velocità del fluido.
##### Densità variabile e volume di controllo
Se la densità del fluido **non è costante**, ad esempio nel caso dell'aria, la variazione di densità deve essere inclusa nell’equazione di bilancio. La massa contenuta nel volume di controllo è data dall’integrale della densità sul volume: $$m = \int_{V}\rho dV$$Dove $\rho$ è la densità del fluido e $dV$ è un elemento infinitesimo di volume. 
La variazione della massa nel tempo è quindi: $$\frac{d}{dt}\int_{V} \rho dV$$Se la densità varia sia nel tempo che nello spazio, allora dobbiamo considerare un approccio più generale basato sulla **forma integrale dell’equazione di continuità**.
#### Forma integrale dell'equazione di bilancio della massa 
Nel caso di un **volume di controllo fisso** (approccio Euleriano), l’equazione di bilancio della massa si esprime come: $$\frac{d}{dt} \int_{V} \rho dV + \int_{S} \rho\text{v} \cdot d\text{A} = 0$$Dove:
- Il primo termine rappresenta l’accumulo di massa all’interno del volume di controllo.
- Il secondo termine rappresenta il flusso netto di massa attraverso la superficie di controllo $S$, con $d\text{A}$ che indica un elemento di area orientato verso l'esterno.
Se il sistema è in **regime stazionario**, l'accumulo di massa è nullo e l'equazione si semplifica in: $$\int_{S} \rho \text{v} \cdot d\text{A} = 0$$Questa espressione afferma che il flusso di massa entrante è uguale a quello uscente, condizione tipica di un fluido incomprimibile in regime stazionario.
#### Applicazione all'analisi di un flusso in un condotto
Consideriamo ora il caso di un fluido che scorre attraverso un tubo con sezione variabile.
Se il fluido è incomprimibile ($\rho$ costante), l'equazione di continuità si semplifica in: $$A_{1}v_{1} = A_{2}v_{2}$$Dove:
- $A_{1}$ e $A_{2}$ sono le aree delle sezioni di ingresso e uscita.
- $v_{1}$ e $v_{2}$ sono le velocità medie nelle due sezioni.
Questa relazione mostra che **se la sezione del tubo si restringe, la velocità aumenta** per mantenere costante la portata volumetrica.
Se invece il fluido è comprimibile, l’equazione generale della conservazione della massa deve includere la variazione della densità: $$\rho_{1}A_{1}v_{1} = \rho_{2}A_{2}v_{2}$$Dove la variazione di densità è influenzata dalla pressione e dalla temperatura del fluido.
#### Bilancio di quantità di moto e portata massica nei sistemi aperti
##### Concetto di portata massica e volumetrica 
La **portata massica** è una grandezza fondamentale nei problemi di trasporto dei fluidi e rappresenta la quantità di massa che attraversa una sezione di un condotto per unità di tempo. È espressa dalla relazione: $$\dot{ m} = \rho Q = \rho Av$$Dove:
- $\dot{m}$ è la portata massica $[\text{Kg/s}]$
- $\rho$ è la densità del fluido
- $Q$ la portata volumetrica $\left[ \frac{m^3}{s} \right]$
- $A$ è l'area della sezione attraversata dal fluido
- $v$ è la velocità media del fluido nella sezione
La **portata volumetrica** è invece definita come il prodotto tra l’area della sezione attraversata dal fluido e la velocità media: $Q = Av$
Questa relazione mostra che la portata volumetrica rimane costante lungo un condotto a sezione variabile se il fluido è incomprimibile: se la sezione $A$ si riduce, la velocità $v$ deve aumentare e viceversa.
### Conservazione della massa e quantità di moto in un volume di controllo
#### Caso semplice: flusso unidimensionale
Se consideriamo un sistema **monodimensionale**, in cui la velocità di ingresso e uscita del fluido è allineata lungo un asse e la densità è costante, possiamo scrivere il bilancio della massa come: $$\dot{m_{}}_{in} - \dot{m}_{out} = \frac{dm}{dt}$$Se il regime è **stazionario**, la massa contenuta nel volume di controllo non varia nel tempo ($\frac{dm}{dt} = 0$), quindi: $$\dot{m}_{in} = \dot{m}_{out}$$Questo significa che la quantità di massa che entra deve essere uguale a quella che esce.
#### Caso generale: volume di controllo generico
Se il fluido attraversa superfici di ingresso e uscita non necessariamente allineate lungo un’unica direzione, bisogna generalizzare l’equazione di bilancio della massa utilizzando il concetto di **flusso attraverso una superficie**.
Il flusso netto di massa attraverso una superficie di controllo è espresso come:$$\int_{S}\rho \text{v}\cdot d\text{A}=0$$
Dove:
* $d\text{A}$ è un elemento infinitesimo della superficie di controllo, con direzione normale alla superficie,
* $\text{v}\cdot d\text{A}$  rappresenta il flusso di materia attraverso la superficie.
Se la velocità è uniforme su una sezione ben definita, l'integrale si riduce alla forma discreta:$$\dot{m}=\rho Av$$Se la superficie di controllo è complessa e il fluido può entrare ed uscire in direzioni diverse, è necessario integrare su tutte le superfici del volume di controllo
#### Portata massica in un sistema con sezioni variabili
Se consideriamo un fluido che attraversa un condotto con una sezione di ingresso $A_{1}$ e una sezione di uscita $A_{2}$, la portata volumetrica è data da: $$Q_{1} = A_{1}v_{1}, \quad Q_{2} = A_{2}v_{2}$$Se il fluido è incomprimibile, allora la portata volumetrica deve essere costante: $$A_{1}v_{1} = A_{2}v_{2}$$Se il fluido è comprimibile, invece, dobbiamo includere la variazione della densità: $$\rho_{1}A_{1}v_{1} = \rho_{2}A_{2}v_{2}$$Questa relazione mostra che, se la densità del fluido varia (ad esempio, nel caso dell'aria o di gas in espansione), la portata massica rimane costante, ma la velocità può variare in modo più complesso.
#### Orientazione dei vettori velocità e superficie
![[image-681.png]]
In un volume di controllo più complesso, la velocità del fluido può avere diverse direzioni rispetto alle superfici di ingresso e uscita.
Per descrivere il flusso attraverso una superficie arbitraria, si considera il **prodotto scalare tra il vettore velocità e il vettore normale alla superficie**: $$\dot{m} = \int_{S} \rho(\text{v} \cdot \text{n})dA$$Dove $\text{n}$ è il **vettore normale alla superficie**
- Se $\text{v} \cdot \text{n} > 0$, la portata è uscente
- Se $\text{v} \cdot \text{n} < 0$, la portata è entrante
- Se $\text{v} \cdot \text{n} = 0$, il flusso è tangente alla superficie e non contribuisce al bilancio. 
Per convenzione, il **vettore normale alla superficie è orientato verso l'esterno**. Questo significa che:
- **La materia che esce dal volume di controllo è considerata positiva**.
- **La materia che entra è considerata negativa**.
Questa convenzione è utile nella formulazione delle equazioni di bilancio della massa e della quantità di moto.
Il **prodotto scalare** tra il vettore velocità $\text{v}$ e il vettore normale alla superficie $\text{n}$ determina il flusso netto di massa attraverso la superficie stessa: $$\text{v}\cdot\text{n} = |\text{v}||\text{n}|\cos \theta$$Dove $\theta$ è l'angolo tra il vettore velocità e la normale alla superficie.
#### Interpretazione del prodotto scalare nella portata massica
- Se $\theta < 90°$, il coseno è positivo $\rightarrow$ **flusso uscente** dal volume di controllo
- Se $\theta > 90°$, il coseno è negativo $\rightarrow$ **flusso entrante** dal volume di controllo
- Se $\theta = 90°$, il coseno è zero $\rightarrow$ **nessun flusso attraverso la superficie**
Questa proprietà consente di distinguere **automaticamente** tra materia che entra e materia che esce, senza la necessità di specificare separatamente le due situazioni.
#### Bilancio della massa in un volume di controllo
![[image-682.png]]
L’equazione generale del bilancio della massa in un sistema aperto si esprime come: $$\frac{d}{dt}\int_{V}\rho dV +\int_{S}\rho(\text{v} \cdot \text{n})dA = 0$$Dove:

- Il **primo termine** rappresenta l’accumulo di massa nel volume di controllo.
- Il **secondo termine** rappresenta il flusso netto di materia attraverso la superficie di controllo.
Se il flusso è **stazionario**, la massa contenuta nel volume di controllo non cambia nel tempo, e quindi il termine di accumulo è nullo: $$\int_{S} \rho(\text{v} \cdot \text{n})dA = 0$$Questa equazione afferma che **la massa che entra deve essere uguale alla massa che esce**, garantendo la conservazione della materia.
#### Caso semplice: flusso attraverso sezioni finite
Se il flusso attraversa solo alcune superfici ben definite (ad esempio, un tubo con una sezione di ingresso e una di uscita), possiamo scrivere la **somma discreta** della portata massica: $$\sum_{\text{ingressi}}\rho Av - \sum_{\text{uscite}}\rho Av = 0$$Se consideriamo un sistema con **una sola sezione di ingresso e una sola di uscita**, l’equazione si semplifica in: $$\rho_{1}A_{1}v_{1} = \rho_{2}A_{2}v_{2}$$Se il fluido è incomprimibile ($\rho_{1} = \rho_{2}$), otteniamo l'equazione classica di continuità: $$A_{1}v_{1} = A_{2}v_{2}$$Questa relazione dimostra che se la sezione diminuisce, la velocità aumenta, e viceversa. 
#### Caso generale: flusso attraverso una superficie complessa
![[image-683.png]]
Se il volume di controllo è più complesso e la materia può entrare ed uscire attraverso più superfici con direzioni diverse, dobbiamo integrare su tutta la superficie di controllo:
$$\dot{m} = \int_{S} \rho(\text{v} \cdot \text{n})dA$$Dove
- Se $\text{v} \cdot \text{n} > 0$, il fluido **esce** dal volume di controllo
- Se $\text{v} \cdot \text{n} < 0$, il fluido **entra** nel volume di controllo
Per convenzione, il **vettore normale alla superficie è orientato verso l’esterno**, quindi un flusso entrante avrà segno negativo, mentre un flusso uscente avrà segno positivo.
Se il fluido entra o esce attraverso più superfici discrete, possiamo esprimere il bilancio come una **somma finita**: $$\sum_{i}\dot{m}_{i} = \sum_{j}\dot{m}_{j}$$Dove gli indici $i$ rappresentano le superfici di ingresso e gli **indici $j$** rappresentano le superfici di uscita.
Se invece il fluido può scambiare materia **su tutta la superficie di controllo**, la somma diventa un **integrale**: $$\dot{m}=\int_{S}\rho(\text{v}\cdot\text{n})dA$$
#### Passaggio dalla forma discreta alla forma integrale
![[image-684.png]]
Il passaggio dalla **somma discreta** alla **forma integrale** è un concetto fondamentale in fluidodinamica.
##### Differenza tra sommatoria e integrale
- Se la materia entra o esce attraverso **superfici ben definite**, possiamo sommare le portate associate a ciascuna sezione.
- Se la superficie di controllo è **continua e interagisce con l’ambiente circostante**, è necessario usare l’integrazione per tenere conto di tutte le variazioni locali.
In termini matematici: $$\sum_{\text{sezioni discrete}}\dot{m} \quad \rightarrow \quad \int_{S}\rho(\text{v} \cdot \text{n})dA$$Questo passaggio permette di generalizzare l’equazione di bilancio e applicarla a casi più complessi, come il trasporto di materia in fluidi atmosferici o nei sistemi di ventilazione.
#### Bilancio di massa nei sistemi con più sezioni di ingresso e uscita
Quando un fluido entra ed esce da un **volume di controllo** attraverso più superfici, il bilancio della massa diventa più articolato rispetto al caso semplice con un’unica sezione di ingresso e una di uscita.
Se la materia entra ed esce solo attraverso superfici ben definite, possiamo identificare sezioni distinte e scrivere il bilancio della massa come somma dei flussi entranti e uscenti.
##### Equazione generale del bilancio di massa
Se consideriamo un sistema con più superfici di ingresso e uscita, l’equazione generale di bilancio della massa si scrive come: $$\sum_{\text{ingressi}}\dot{m}_{in} - \sum_{\text{uscite}}\dot{m}_{out} = \frac{d}{dt}\int_{V}\rho dV$$Dove:
- $\dot{m}_{in}$ è la portata massica entrante
- $\dot{m}_{out}$ è la portata massica uscente. 
- Il termine a destra rappresenta l'accumulo di massa all'interno del volume di controllo. 
Se il sistema è **stazionario**, l’accumulo di massa è nullo e l’equazione si riduce a: $$\sum_{\text{ingressi}}\dot{m}_{in} = \sum_{\text{uscite}}\dot{m}_{out}$$Questa relazione afferma che la massa totale che entra deve essere uguale alla massa totale che esce, garantendo la conservazione della materia.
##### Caso con più superfici in ingresso e uscita
![[image-685.png]]
Immaginiamo un volume di controllo con quattro superfici attraverso cui il fluido può entrare o uscire: 
- Il fluido entra attraverso $A_{1}$ e $A_{2}$
- Il fluisco esce attraverso $A_{3}$ e $A_{4}$
L’equazione del bilancio della massa diventa: $$\dot{m}_{A_{1}} + \dot{m}_{A_{2}}-\dot{m}_{A_{3}} - \dot{m}_{A_{4}}$$Dove:
- $\dot{m} = \rho A v$ è la portata massica attraverso ciascuna sezione.
Questa equazione permette di analizzare sistemi più complessi, dove il flusso non è confinato a un’unica direzione.
#### Espressione integrale della portata massica
Se il fluido attraversa più superfici con geometrie complesse, il bilancio della massa si esprime tramite l’integrale sulla superficie di controllo: $$\sum_{i}\dot{m}_{i} = \int _{S}\rho(\text{v}\cdot\text{n})dA$$Dove:
- La somma è estesa a tutte le superfici di ingresso e uscita.
- L’integrazione permette di descrivere il flusso anche su superfici complesse.
Questa formulazione è fondamentale per la modellazione di sistemi fluidodinamici reali, come condotti aerodinamici, ventilazione e scambiatori di calore.
#### Caso stazionario con densità variabile
Se il sistema è **stazionario** ma la densità varia nello spazio, il bilancio della massa si riduce a: $$\int _{S}\rho(\text{v}\cdot\text{n})dA$$Se, inoltre, il fluido è **incomprimibile** e la densità può essere considerata costante, possiamo semplificare ulteriormente l’equazione di bilancio: $$\sum_{\text{ingressi}}Q_{in} = \sum_{\text{uscite}}Q_{out}$$Dove $Q = Av$ è la portata volumetrica.
#### Relazione tra velocità e sezione di flussi stazionari
![[image-686.png]]
Quando un fluido scorre all’interno di un tubo o di un sistema di condotti, la sua **velocità** dipende direttamente dall’**area della sezione trasversale**. Se il sistema è **stazionario** e il fluido è **incomprimibile**, la portata volumetrica deve rimanere costante lungo il flusso.
Questo porta alla **legge di continuità**, che afferma: $$A_{1}v_{1} = A_{2}v_{2}$$Dove:
- $A_{1}, A_{2}$ sono le aree delle sezioni di ingresso e uscita
- $v_{1}, v_{2}$ sono le velocità del fluido in quelle sezioni.
Da questa relazione si osserva che **la velocità è inversamente proporzionale all’area**
- **Se la sezione aumenta, la velocità diminuisce.**
- **Se la sezione diminuisce, la velocità aumenta.**
Questa è una conseguenza diretta del principio di conservazione della massa nei fluidi incomprimibili.
#### Generalizzazione della relazione tra velocità e sezione
![[image-687.png]]
Nella trattazione precedente, abbiamo ipotizzato che la velocità sia **uniforme** nelle sezioni di ingresso e uscita, ma nella realtà la velocità può variare in modo non uniforme all’interno della sezione.
In tal caso, la velocità media è ottenuta integrando la velocità locale su tutta la superficie della sezione: $$\bar{v} = \frac{1}{A} \int_A v \, dA$$Questa formula permette di calcolare una **velocità media** che tiene conto della distribuzione del flusso attraverso la sezione.
L’equazione della continuità si può quindi esprimere anche in forma integrale: $$\int_{A_{1}}v_{1}\,dA = \int_{A_{2}}v_{2}\,dA$$
### Applicazioni: esempi nei sistemi biologici
#### Flusso d'aria nei polmoni
![[image-688.png]]
Un esempio pratico di questa relazione si trova nel sistema respiratorio umano. L’aria entra attraverso la **trachea** e si distribuisce progressivamente nei **bronchi** e nei **polmoni**, dove i condotti si ramificano in canali sempre più piccoli.
- Ogni diramazione porta a una **riduzione del diametro dei condotti**, ma il numero totale di canali aumenta.
- Di conseguenza, **l’area totale delle sezioni trasversali aumenta**, e la velocità dell’aria diminuisce.
Questo effetto è importante perché permette all’aria di rallentare, favorendo **gli scambi gassosi negli alveoli**.
![[image-689.png]]
#### Flusso sanguigno nei capillari
![[image-690.png]]
Lo stesso principio si applica al **sistema circolatorio**. Il sangue, che scorre nei **grossi vasi sanguigni** come arterie e vene, si distribuisce in una rete di **capillari** molto più sottili.
- Sebbene i capillari abbiano un **diametro molto piccolo**, il loro numero è enorme, quindi l’**area totale della sezione trasversale del sistema capillare è molto grande**.
- Di conseguenza, la velocità del sangue nei capillari è **molto più bassa** rispetto a quella nelle arterie.
Questa riduzione della velocità è fondamentale:
- Permette al sangue di **permanere più a lungo nei capillari**, favorendo **lo scambio di ossigeno e nutrienti** con i tessuti.
- Il tempo che il sangue impiega a passare attraverso i capillari è **confrontabile con il tempo necessario per il trasferimento di ossigeno e anidride carbonica tra sangue e tessuti**.
Questa è una condizione essenziale affinché gli scambi gassosi avvengano in modo efficiente.
#### Effetto della velocità sulla modalità di trasporto
Un’altra conseguenza importante della riduzione della velocità nei capillari (o negli alveoli polmonari) è che il **trasporto molecolare** può diventare dominante.
- Quando la velocità del fluido è alta, il trasporto avviene principalmente per **convezione** (movimento del fluido stesso).
- Quando la velocità è molto bassa, il trasporto è governato dalla **diffusione molecolare**.
Nei capillari e negli alveoli polmonari, la velocità è così bassa che il **trasporto molecolare dell’ossigeno diventa superiore al trasporto per convezione**.
Questa condizione è ideale per il trasferimento di gas tra sangue e tessuti o tra aria e sangue nei polmoni.