# Comportamento del fluido in prossimità delle pareti
Quando un fluido scorre, il suo comportamento cambia notevolmente in prossimità delle pareti rispetto al centro del flusso. Al centro, infatti, la velocità può essere molto elevata, mentre a contatto con la parete essa è nulla. Questo fenomeno è dovuto all'adesione del fluido alla superficie solida, che impone una condizione di non scorrimento (no-slip condition). La presenza di vortici e rimescolamenti può ulteriormente influenzare la distribuzione della velocità, soprattutto in presenza di numeri di Reynolds elevati, che indicano un regime dominato dall’inerzia.
## Dissipazione energetica dovuta al contatto con superfici solide
Quando un fluido scorre intorno a un oggetto solido, parte della sua energia viene dissipata a causa dell’interazione con la superficie dell’oggetto stesso. Questo tipo di dissipazione dipende in modo critico dalla **finitura superficiale**: superfici lisce causano una minore dissipazione, mentre superfici rugose disturbano il campo di moto, generando una maggiore resistenza.
Questo fenomeno è noto come **"dissipazione da attrito"** o, in alcuni casi, **"dissipazione di gomma"**. Il termine indica la forza resistente che il solido esercita sul fluido, impedendogli di scorrere liberamente a causa del forte legame tra i filetti fluidi e la superficie del corpo solido.
## Influenza della forma dell'oggetto sulla dissipazione
La forma dell’oggetto intorno a cui il fluido scorre ha un impatto diretto sulla quantità di energia dissipata. Un oggetto dalla forma affusolata ("rastremata") favorisce un flusso più regolare e quindi una minore dissipazione. Al contrario, un oggetto dalla forma tozza o ingombrante crea un ostacolo più marcato al flusso, generando una maggiore dissipazione energetica.
## Modifica della sezione e legge di conservazione della massa
Quando un fluido si avvicina a un oggetto, la sezione attraverso la quale deve passare può ridursi. Dato che il fluido è incomprimibile e la portata massica deve restare costante, la velocità del fluido deve necessariamente aumentare. Questo è descritto dalla **legge di continuità**: $$Q = A \cdot v = \text{costante}$$Dove:
- $Q$ è la portata volumetrica
- $A$ è la sezione di passaggio
- $v$ è la velocità del fluido
Quindi, se $A$ diminuisce, $v$ deve aumentare.
### Effetti sulla pressione: applicazione dell'equazione di Bernoulli
In assenza di dissipazioni significative e variazioni di quota, un aumento della velocità del fluido comporta una diminuzione della pressione secondo l’equazione di Bernoulli: $$\frac{1}{2} \rho v^2 + p = \text{costante}$$Una volta superato l’ostacolo, il fluido si ritrova di fronte a una sezione maggiore, e quindi la sua velocità diminuisce, mentre la pressione aumenta. Tuttavia, confrontando la pressione nel punto più stretto (detto **collo**) con quella a valle dell’oggetto, si nota che la pressione a valle è inferiore. Questa differenza di pressione, orientata **contro** il flusso principale, può causare un riflusso o separazione del flusso.
### Formazione dei gradienti di velocità nel fluido
Quando un fluido scorre vicino a una superficie solida, si formano gradienti di velocità molto accentuati. In particolare, nella zona immediatamente adiacente alla superficie, la velocità passa da un valore elevato a zero in uno spazio estremamente ridotto. Questo fenomeno genera variazioni spaziali molto intense della velocità, cioè **elevati gradienti di velocità**.
Dal momento che la velocità vicino alla parete è bassa, anche la quantità di moto del fluido è ridotta. In tali condizioni, il fluido fatica a contrastare eventuali differenze di pressione e può trovarsi impossibilitato a mantenere lo scorrimento regolare.
#### Inversione di flusso e formazione dei vortici
A causa della debolezza del flusso nelle immediate vicinanze della parete, può verificarsi un trasporto locale del fluido in direzione opposta a quella principale. Questo porta a un’interazione complessa tra elementi fluidi che si muovono in versi opposti.
Un’analogia utile è quella di una pallina colpita nel gioco del ping pong per generare effetto: una parte si muove rapidamente, mentre l’altra è quasi ferma. La differenza di velocità induce **una rotazione interna**. Nel fluido, un elemento sottoposto a velocità opposte tra alto e basso inizia a ruotare. Questo porta alla formazione dei **vortici**.
Questi vortici emergono perché, da un lato, il fluido tenta di scorrere nella direzione principale, ma dall’altro, la pressione tende a spingerlo all’indietro. Quando la combinazione di questi effetti supera un certo livello critico, il fluido comincia a **ruotare attorno a sé stesso**, generando strutture coerenti rotanti.
#### Vortici di Kàrmàn
Questa tipologia di vortici prende il nome da von Kármán, il quale studiò la **scia di vortici alternati** che si formano dietro un corpo immerso in un fluido in movimento. I vortici sono più numerosi e carichi di energia quanto più il corpo è tozzo e non aerodinamico.
Questi vortici rappresentano una perdita di energia utile, in quanto parte dell’energia cinetica del fluido viene convertita in moto rotatorio locale e non contribuisce al trasporto utile. Questo fenomeno prende il nome di **attrito di forma**.
### Attrito viscoso vs attrito di forma
Quando si analizza la resistenza opposta da un fluido al moto di un corpo immerso, bisogna distinguere due tipi di attrito:
- **Attrito viscoso**, predominante in geometrie semplici e superfici lisce, dove il profilo di velocità del fluido non viene significativamente alterato.
- **Attrito di forma**, che nasce quando la geometria dell’oggetto induce turbolenze o vortici, modificando profondamente il campo di moto.
Ad esempio, un fluido che scorre su una sottile lastra piana sperimenta prevalentemente attrito viscoso. In tal caso, si può trascurare l'effetto di forma perché il fluido “non si accorge” in maniera significativa della lastra.
#### Coefficiente di attrito aerodinamico
Per misurare l’attrito totale (sia viscoso che di forma), si utilizza un **coefficiente di attrito** analogo al **coefficiente aerodinamico** $C_{x}$ utilizzato nell'ingegneria automobilistica. 
Questo coefficiente quantifica l'energia dissipata da un corpo in movimento del fluido. 
Il coefficiente di attrito $C_{f}$ si definisce come il rapporto tra la forza da applicare per promuovere il moto e l’energia cinetica del fluido: $$C_{f} = \frac F {\frac{1}{2}\rho v^2A}$$Dove:
- $F$ è la forza resistente dovuta all'attrito
- $\rho$ è la densità del fluido
- $v$ è la velocità del fluido
- $A$ è l'area di riferimento. 
#### Diagrammi del coefficiente di attrito e numero di Renolds
Così come nel caso del flusso all’interno di un tubo, anche per i corpi immersi esistono **diagrammi semiempirici** che riportano il coefficiente di attrito in funzione del **numero di Reynolds** $\mathrm{Re}$ 
Il numero di Reynolds viene definito in base alla **dimensione caratteristica del corpo sommerso**: $$\mathrm{Re} = \frac{\rho vL}{\mu}$$Dove $L$ può essere il diametro della sfera, la lunghezza dell’oggetto o un'altra dimensione rappresentativa.
Nel regime **laminare**, il coefficiente di attrito è direttamente proporzionale a $\frac{1}{\mathrm{Re}}$ mentre nel regime **turbolento**, si osserva una dipendenza più complessa, spesso del tipo: $$C_{f} \propto \mathrm{Re}^{-n}$$Con $n$ solitamente compreso tra 0.2 e 0.25 a seconda delle condizioni di turbolenza e della geometria dell’oggetto. 
Nel caso in cui il flusso resti laminare, la dissipazione è legata principalmente all'azione viscosa, mentre in presenza di vortici e turbolenza, l’energia persa aumenta a causa dell’attrito di forma. Inoltre, la **lunghezza di contatto** del fluido con l’oggetto influisce direttamente sulla quantità di energia dissipata.
In generale, il comportamento del coefficiente di attrito rispetto a $\mathrm{Re}$ è fortemente influenzato dalla **forma dell’oggetto** e dalla **tipologia di flusso** (laminare o turbolento), rendendo necessarie correlazioni empiriche per ogni specifico caso.
#### Forza di resistenza e superficie di contatto
Nel contesto dei fenomeni di trasporto, la **forza di resistenza** $F$ rappresenta la reazione che un corpo solido oppone al moto di un fluido che lo investe. Tale forza è il risultato dell'integrazione delle sollecitazioni di pressione e di taglio esercitate dal fluido su tutta la superficie del corpo: $$F = \int_{A}\vec{F}_{\text{parete}}dA$$Dove $\vec{F}_{\text{parete}}$ è la forza per unità di area che il fluido esercita localmente sulla superficie del corpo, e l’integrale è esteso su tutta la superficie $A$
#### Attrito viscoso e attrito di forma
Quando si considera solo l’**attrito viscoso**, la resistenza al moto del fluido è prevalentemente legata alla viscosità del fluido stesso e alle interazioni microscopiche tra le sue particelle. Tuttavia, in molti casi si aggiunge anche un contributo dovuto all’**attrito di forma**, che deriva dalla separazione delle linee di flusso e dalla formazione di vortici.
Questi effetti dipendono fortemente dalla **forma dell'oggetto**. Esistono quindi **diagrammi specifici** per configurazioni geometriche diverse, come per il caso di una **sfera liscia** o di un **cilindro circolare**. Particolare attenzione va prestata al cilindro: il comportamento del flusso varia se l’asse del cilindro è **perpendicolare**, **parallelo** oppure **inclinato** rispetto alla direzione principale del flusso. Di conseguenza, anche la dissipazione energetica varia sensibilmente.
#### Misurazione dell'energia dissipata e sezione proiettata
La **misura della dissipazione energetica** associata all’attrito si esprime attraverso un **coefficiente di attrito**, che è definito come il rapporto tra la forza resistente e l’energia cinetica del fluido: $$C_{D} = \frac{F}{\frac{1}{2}\rho v^2A}$$Dove:
- $F$ è la forza di resistenza
- $\rho$ è la densità del fluido
- $v$ è la velocità del flusso
- $A$ è l’**area della sezione proiettata**, ovvero la superficie dell’oggetto vista in proiezione **normale alla direzione del flusso**.
Questo concetto è fondamentale per comprendere, ad esempio, la differenza aerodinamica tra un **treno regionale**, con sezione rettangolare, e un **treno ad alta velocità**, con profilo rastremato. Anche se l’area superficiale può essere simile, la forma del treno ad alta velocità è studiata per ridurre la resistenza all’avanzamento grazie alla migliore gestione dei flussi d’aria.
#### Aerodinamica e adesione al suolo nei veicoli veloci
Un’applicazione evidente di questi concetti è l’aerodinamica dei veicoli ad alte prestazioni, come le **auto di Formula 1**. In questi casi, l’interazione tra il flusso d’aria e il fondo della vettura genera un effetto di **pressione differenziale**. L’aria che passa sotto la vettura accelera perché ha uno spazio ridotto a disposizione. Secondo Bernoulli, questa **aumentata velocità** comporta una **riduzione della pressione**: $$P + \frac{1}{2} \rho v^2 = \text{costante}$$La **pressione inferiore** rispetto alla parte superiore della vettura genera una **forza verso il basso** (downforce) che ne aumenta l’aderenza al suolo. Tuttavia, se la vettura incontra un dosso o una discontinuità e una ruota si solleva, la sezione inferiore si allarga, la velocità del flusso diminuisce, la pressione aumenta, e la macchina può **perdere aderenza** in modo improvviso e pericoloso.
#### Applicazioni biomediche del trasporto fluido
Questi fenomeni non si limitano all’automobilismo, ma sono fondamentali anche in campo **biomedico**. Nei dispositivi come **ossigenatori**, **valvole cardiache artificiali** e **sistemi di supporto ventricolare**, il flusso del sangue può incontrare ostacoli strutturali interni. In tali situazioni, si verificano le **stesse problematiche fluidodinamiche**: separazione del flusso, creazione di zone di bassa pressione e generazione di vortici che alterano l’efficienza del trasporto e possono provocare emolisi o trombosi.
#### Separazione della vena fluida
Un altro fenomeno fondamentale nei flussi confinati (ma non solo) è la **separazione della vena fluida** (in inglese _flow separation_). Questo evento si manifesta quando le linee di flusso si distaccano dalla superficie dell’oggetto, generando una regione di **ricircolo** e **vorticità**. La separazione è causata da un **gradiente di pressione contrario** che il fluido non è in grado di vincere a causa dell’inerzia ridotta.
Anche nel caso del **flusso intubato**, benché più contenuto, tale effetto può comparire, specie in corrispondenza di **ostacoli** o **variazioni geometriche** all’interno del condotto.
#### Effetto della geometria del condotto sul flusso
Quando un fluido attraversa un condotto **convergente** (cioè con sezione trasversale decrescente), la sua velocità aumenta per effetto della conservazione della portata: $$Q = v \cdot A = \text{costante}$$Dove:
- $Q$ è la portata volumetrica
- $v$ la velocità del fluido
- $A$ l'area della sezione trasversale
Aumentando la velocità, si osserva una diminuzione della pressione per effetto del principio di Bernoulli: $$P + \frac{1}{2} \rho v^2 + \rho gh = \text{costante}$$
La riduzione di pressione è particolarmente significativa nei punti di restringimento, e diventa cruciale affinché il fluido resti **aderente alle pareti**. Per evitare la separazione del flusso, è necessario:
- che la velocità non sia eccessivamente elevata,
- che la variazione di sezione non sia troppo brusca (ovvero, che l’angolo di divergenza sia contenuto)
Questo tipo di analisi non è soltanto teorica. Le implicazioni pratiche sono numerose, soprattutto in campo biomedico: negli **ossigenatori**, nelle **valvole cardiache**, nei **dispositivi di supporto ventricolare** — ovunque ci sia un'interazione tra fluido e parete, si possono manifestare questi effetti.
Dunque, comprendere i fenomeni di trasporto e le condizioni che innescano la separazione dell'avena fluida è cruciale per la progettazione di dispositivi che siano efficaci e sicuri, evitando regioni di stagnazione e migliorando l’efficienza complessiva del trasporto di massa e quantità di moto.
#### Bilancio delle forze e inversione del flusso
Quando un fluido attraversa un condotto la cui sezione aumenta progressivamente, si verificano interessanti effetti fluidodinamici. Le particelle fluide prossime alle pareti rallentano, influenzate da forze viscose. Al tempo stesso, queste particelle iniziano a subire un gradiente di pressione orientato in direzione opposta al moto principale. Quando la forza esercitata dalla pressione in opposizione e quella dovuta all’inerzia del fluido si bilanciano, si arriva a una condizione in cui la velocità si annulla localmente.
Se il fluido continua ad avanzare lungo il condotto in espansione, l'effetto della pressione contraria cresce ulteriormente. Poiché la spinta inerziale del fluido rimane costante, a un certo punto la pressione opposta prevale e il fluido in quella regione può invertire la direzione del moto. Questo fenomeno è noto come **flusso retrogrado** o, in inglese, _flow separation_.
#### Separazione della vena fluida e formazione di vortici
Quando si verifica questa inversione di flusso, si parla anche di **separazione della vena fluida**. In condizioni normali, il fluido aderisce alla parete interna del condotto. Tuttavia, oltre una certa soglia, il fluido perde l’aderenza e scorre solo in una zona centrale, separandosi dalle pareti. In questa zona si formano **vortici** visibili come regioni a velocità nulla: i cosiddetti **vortici di von Kármán**.
Questi vortici nascono proprio nei punti in cui la velocità del fluido si annulla, dando luogo a una vera e propria **"strada di vortici"**, che si sviluppa in alternanza di direzione. Questo ha importanti implicazioni nei sistemi biologici e ingegneristici, poiché influenza la distribuzione delle forze sulle pareti e il trasporto di massa o calore.
#### Biforcazioni e distribuzione della portata
Il fenomeno della separazione della vena fluida si manifesta chiaramente anche nelle **biforcazioni**. Quando un fluido in moto si immette in due rami distinti di un condotto, la velocità in ciascun ramo dipenderà dalla relativa **resistenza idraulica**, secondo la legge di Hagen-Poiseuille: $$Q = \frac{\pi R^4}{8\mu L}\Delta P$$Dove:
- $Q$: portata volumetrica
- $R$: raggio del condotto
- $\mu$: viscosità dinamica
- $L$: lunghezza del tubo
- $\Delta P$: differenza di pressione
Se i due rami hanno la stessa sezione, la portata si divide in modo uguale e la velocità risulta dimezzata rispetto a quella del tratto a monte.
Questa diminuzione della velocità comporta un aumento della pressione locale. In corrispondenza della biforcazione, si può osservare che il fluido “scavalca” una zona, mentre in un’altra devia bruscamente, causando formazione di vortici e discontinuità nel profilo di velocità.
#### Effetti del moto curvilineo
Anche nei condotti **curvi**, si presentano fenomeni simili. Qui entrano in gioco **forze centrifughe**, che agiscono radialmente rispetto alla curvatura del tubo. Queste forze tendono a spingere il fluido verso la parete esterna della curva, causando un **distacco della vena fluida** dalla parete interna.
Questo effetto porta a un riarrangiamento delle pressioni e delle velocità nel fluido: la velocità locale si abbassa, mentre la pressione cresce. Di conseguenza, si creano regioni con flusso stagnante o inverso anche in assenza di variazioni della sezione.
#### Transizione del moto e dissipazione energetica
Quando la geometria del condotto o l’intensità del flusso aumentano oltre certi limiti, si assiste a un cambiamento del regime di moto. Le **linee di flusso** non risultano più parallele, e si sviluppano **zone turbolente** in cui l’energia del sistema viene dissipata sotto forma di vortici instabili.
Nel caso specifico dei vortici alternati, questi non seguono una sola direzione: la loro alternanza è dovuta proprio al processo dissipativo che cerca di ristabilire un equilibrio dinamico, creando instabilità periodiche.
#### Implicazioni nei sistemi biologici e ingegneristici
Tutti questi fenomeni sono centrali nella comprensione del trasporto di massa e momento in ambiti che vanno dalla biologia vascolare all’ingegneria meccanica. Ad esempio, la separazione della vena fluida e i vortici in prossimità di biforcazioni possono contribuire a fenomeni patologici come la formazione di placche aterosclerotiche, proprio a causa della bassa velocità e dell’accumulo di particelle.
### Struttura del flusso attorno a un corpo immerso
Quando un fluido scorre intorno a un oggetto immerso, si può suddividere il campo di moto in due regioni distinte:
1. Una zona molto vicina alla superficie dell’oggetto, in cui **gli effetti viscosi predominano**. Questa regione è detta **strato limite**.
2. Una zona più distante, in cui **gli effetti viscosi sono trascurabili** e il moto può essere approssimato come inviscido.
Tra queste due si sviluppa una **zona intermedia**, la cui natura dipende dalla **velocità del fluido** e dalla **forma dell’oggetto**. In quest’area possono formarsi **vortici**, causati dal distacco della vena fluida.
#### Ruolo del numero di Reynolds
Consideriamo un esempio classico: il flusso attorno a un cilindro a sezione circolare. Il comportamento del flusso può essere descritto in funzione del **numero di Reynolds** $\mathrm{Re}$, definito anche come: $$\mathrm{Re} = \frac{\rho vD}{\mu}$$Dove:
- $\rho$ è la densità del fluido
- $v$ è la velocità caratteristica del fluido
- $D$ è il diametro del cilindro
- $\mu$ è la viscosità dinamica del fluido
Se il numero di Reynolds è basso (cioè a basse velocità o con diametri piccoli), il flusso resta **aderente** alla superficie del cilindro e **simmetrico** rispetto al suo asse. Non si verifica alcun distacco della vena fluida. 
Al crescere di $\mathrm{Re}$, tipicamente tra 2 e 60, iniziano a comparire **vortici alternati**, che si staccano **prima da un lato e poi dall'altro** del cilindro. Questo comportamento è dovuto a **effetti inerziali**, legati sia alla velocità del fluido che alla geometria dell'oggetto.
#### Formazione della scia e dei vortici di Karman
Quando il numero di Reynolds diventa ancora più elevato (es. $Re \approx 40 - 50$), si forma una **scia turbolenta** dietro al corpo. In questa regione si alternano vortici che ruotano in direzioni opposte. Questi vortici vengono detti **eddi** (_eddies_) e sono tipici dei moti turbolenti. La sequenza ordinata di questi vortici viene denominata **scia di von Kármán**.
Questa scia è analoga a quella che si osserva dietro alle navi o agli aerei, ed è indicativa della **perdita di simmetria** nel flusso e della **dissipazione energetica** dovuta alla turbolenza.
#### Distacco della vena fluida in dispositivi tecnici
In molti dispositivi ingegneristici, come ad esempio gli **ossigenatori**, il fluido attraversa una serie di ostacoli (spesso cilindrici) disposti in successione. Il flusso, cercando di aggirare ciascun ostacolo, **si distacca e si rimescola** con le regioni fluide provenienti da altre direzioni. Questo fenomeno produce un **intenso rimescolamento** e migliora i **trasporti trasversali**.
In tal modo, si ottiene un vantaggio significativo in applicazioni come lo scambio gassoso: l’ossigeno viene meglio distribuito nel fluido, aumentando **l’efficienza del trasporto di massa**.
### Profilo di concentrazione e lo strato limite di materia
Nelle zone prossime alla parete, dove gli effetti viscosi sono significativi, non si sviluppa solo un profilo di velocità, ma anche un **profilo di concentrazione** per le specie chimiche presenti nel fluido. Questo strato è detto **strato limite di materia** e ha uno spessore simile a quello dello strato limite dinamico.
In termini qualitativi, nella regione in cui la velocità varia rapidamente (cioè nello strato limite), si verifica anche una **variazione significativa della concentrazione** delle specie disciolte, il che influenza i meccanismi di **trasferimento di massa**.
#### Limiti dello strato limite: validità del modello
Lo strato limite è un concetto valido per flussi che avvengono su **superfici piane** o geometrie regolari, in condizioni di flusso laminare. Quando il numero di Reynolds diventa troppo elevato (es. oltre $\mathrm{Re} > 100000$), le **ipotesi del modello non sono più valide**, poiché la turbolenza domina il comportamento del fluido e rende il flusso altamente instabile. 
## Comportamento reologico del sangue: un fluido vivo
### Difficoltà sperimentali nella caratterizzazione del sangue
La caratterizzazione reologica del sangue è estremamente complessa. Il sangue, infatti, è un **fluido vivo** e dinamico, che contiene componenti biochimici attivi e cellulari. Quando lo si espone all’ambiente esterno, e in particolare all’aria, si innescano fenomeni che alterano le sue proprietà originarie.
Come studiato nei materiali con domini **idrofilici** e **idrofobici**, anche nel sangue le **proteine plasmatiche** si comportano similmente: esse tendono a srotolarsi (denaturarsi) quando esposte all’interfaccia con l’aria, presentando le regioni idrofobiche verso l'esterno. Ciò comporta alterazioni nella misurazione delle proprietà reologiche. Per ovviare a questi problemi, si ricorre spesso a tecniche di rivestimento, ad esempio ricoprendo il sangue con uno strato d’olio, in modo da impedire il contatto con l’aria.
### Risposta del sangue allo sforzo di taglio
Gli esperimenti reologici correttamente eseguiti rivelano una correlazione tra **sforzo di taglio** e **gradiente di velocità** che mostra elevata variabilità interindividuale. Tale variabilità dipende da fattori fisiologici come la concentrazione e il tipo di cellule, e dalla storia clinica del soggetto.
Una caratteristica importante riguarda il comportamento dei **globuli rossi**. In presenza di **fibrinogeno**, queste cellule tendono ad aggregarsi formando strutture simili a "pile di monete", in modo ordinato. Tuttavia, queste strutture possono rompersi quando sottoposte a sufficienti sollecitazioni meccaniche, come elevate forze di taglio.
### La soglia di scorrimento del sangue
Nel sangue, non si ha scorrimento in presenza di **gradienti di velocità nulli**: affinché il sangue possa fluire, è necessario applicare uno **sforzo di taglio finito**. Questo comporta che il sangue possiede una **tensione di snervamento**, ovvero un valore minimo di sforzo oltre il quale inizia a fluire: $$\tau_0 > 0 \quad \text{(tensione di snervamento del sangue)}$$
#### Non linearità del comportamento viscoso
Un'altra caratteristica fondamentale è che la relazione tra sforzo di taglio $\tau$ e la velocità di deformazione $\dot{\gamma}$ **non è lineare** per basse sollecitazioni, ma tende a diventare lineare oltre una certa soglia. In condizioni di **elevati gradienti di velocità** (ad esempio, $\dot{\gamma} > 200 -300 s^{-1}$), il sangue si comporta come un fluido newtoniano, con una viscosità approssimativamente pari a: $$\mu \approx 3 - 3.5 \, \text{cP}
$$Queste proprietà dipendono dalla **microstruttura** del sangue, cioè dal modo in cui i globuli rossi si aggregano o si disaggregano. 
#### Viscosità apparente e legge di potenza
Poiché il sangue **non è un fluido newtoniano**, non si può definire una viscosità costante. Si introduce quindi il concetto di **viscosità apparente**, che è funzione del gradiente di velocità: $$\mu_{\text{app}} = \frac{\tau}{\dot{\gamma}}$$Nei modelli matematici, si può adottare una **legge di potenza** per descrivere il comportamento non lineare: $$\tau = \alpha \cdot \dot{\gamma}^{m}$$Dove:
- $\alpha$ è un coefficiente di consistenza
- $m$ è l'esponente che descrive il comportamento pseudoplastico (se $m < 1$) o dilatante (se $m > 1$)
Nel caso del sangue, tale comportamento rispecchia un **fluido shear-thinning**.
#### Dipendenza da parametri biologici e ambientali
Nel sangue, la viscosità apparente non dipende solo dalla velocità di deformazione, ma anche da fattori fisiologici e ambientali:
- **Temperatura**
- **Composizione cellulare e proteica**
- **Esperienza pregressa del fluido (storia del flusso)**
Ad esempio, se il sangue viene fatto scorrere **fuori dal corpo**, può subire modificazioni irreversibili:
- contatto con materiali estranei,
- denaturazione delle proteine,
- formazione di coaguli,
- variazione dell'ematocrito,
- alterazione dell'organizzazione cellulare.
In sintesi, il sangue mostra un comportamento reologico complesso:
1. **Tensione di snervamento**
2. **Relazione non lineare tra sforzo e deformazione**
3. **Viscosità apparente variabile**
4. **Dipendenza da condizioni biologiche e ambientali**
Queste proprietà lo rendono un caso tipico di **fluido non newtoniano**, il cui studio richiede attenzione particolare. Questo bagaglio di conoscenze sarà essenziale nella seconda parte dello studio, dedicata alla **reologia del sangue**, ovvero alla descrizione precisa di come il sangue fluisce nei vari distretti del corpo.
#### Andamento della viscosità del sangue nei fenomeni di trasporto
Per comprendere la complessità del flusso di un fluido strutturato come il sangue, possiamo riferirci a un modello descrittivo che si è dimostrato efficace anche in casi analoghi, come quelli di liquidi complessi. Se si rappresenta la viscosità apparente del sangue in funzione del **gradiente di velocità** (cioè la velocità di deformazione), si osserva un comportamento tipico e significativo.
#### Comportamento della viscosità apparente a bassi gradienti
A bassi valori del gradiente di velocità, la **viscosità apparente** del sangue risulta essere molto elevata. Questo è dovuto alla presenza di uno **sforzo di resa** che impedisce lo scorrimento del fluido fino a che non viene superata una soglia critica. Più ci si avvicina a un gradiente di velocità nullo, maggiore è la resistenza opposta dal sangue al flusso.
Con l’aumento del gradiente di velocità, la viscosità apparente tende a diminuire progressivamente, manifestando un comportamento tipico dei fluidi **non newtoniani** di tipo **shear-thinning** (fluido pseudoplastico). Fino a un certo punto, la relazione tra viscosità apparente e gradiente di velocità può essere descritta da una legge di potenza: $$\mu_{app} = \alpha \cdot \dot{\gamma}^{n - 1}$$Dove:
- $\mu_{\text{app}}$ è la viscosità apparente
- $\dot{\gamma}$ è il gradiente di velocità
- $\alpha$ e $n$ sono parametri empirici
#### Comportamento a elevati gradienti di velocità
Quando il gradiente di velocità supera circa $\mathrm{100s}^{-1}$, la viscosità apparente non dipende più significativamente dal tasso di deformazione. In questa regione, il sangue si comporta **come un fluido newtoniano**, e la viscosità apparente si stabilizza a un valore costante. A questo punto, si può effettivamente parlare di "viscosità", non più di viscosità apparente.
Tuttavia, anche in questo regime, la viscosità dipende ancora dalla **composizione del sangue** (numero di cellule, tipo di proteine, etc.). La variabilità tra individui può causare differenze in questi valori.
#### Definizione della viscosità apparente del sangue
Nel dettaglio, per analisi più fini, si fa riferimento alla **viscosità apparente** definita come il rapporto tra lo **sforzo di taglio alla parete** e il **massimo gradiente di velocità**: $$\mu_{app} = \frac{\tau_w}{\dot{\gamma}_{max}}$$La viscosità apparente dipende da vari fattori che determinano il comportamento strutturale del sangue. Tra questi:
- La presenza e concentrazione dei **globuli rossi**
- L’eventuale presenza di proteine come il **fibrinogeno**, che promuovono l’aggregazione cellulare (rouleaux)
- Le condizioni di taglio (shear stress) e la loro intensità
#### Modello esplicito della viscosità apparente
Un’espressione usata per modellare la viscosità apparente in funzione del gradiente di velocità è: $$\mu_{app} = \mu_{\infty} \left(1 + \frac{K}{\sqrt{\dot{\gamma}}} \right)$$Dove:
- $\mu_{\infty}$ è la viscosità a sforzo di taglio motlo elevato
- $K$ è una costante empirica
- $\dot{\gamma}$ è il gradiente di velocità
Quando $\dot{\gamma} \to \infty$, il termine $\frac{K}{\sqrt{ \dot{\gamma} }} \to 0$, quindi: $$\mu_{app} \to \mu_{\infty}$$
#### Viscosità a sforzo di taglio infinito
La viscosità a sforzo di taglio molto elevato, $\mu_{\infty}$, è determinata principalmente da: 
- La **viscosità del plasma**
- L’**ematocrito**, ovvero la frazione volumetrica di cellule nel sangue
Una relazione empirica che tiene conto di questo è: $$\mu_{\infty} = \mu_{plasma} \cdot (1 + a \cdot H)$$Dove:
- $\mu_{\text{plasma}}$ è la viscosità del plasma
- $H$ è l'ematocrito (espresso come fraziente, ad esempio 0.45 anziché 45%)
- $a$ è un coefficiente empirico che varia in base a dati sperimentali
Questa relazione evidenzia che un aumento dell’ematocrito comporta un incremento della viscosità, rendendo il flusso più difficoltoso.
È essenziale prestare attenzione alle **unità di misura** utilizzate nelle relazioni. In particolare, l’ematocrito deve essere espresso come **frazione decimale** e non in percentuale. Ad esempio, un ematocrito del 45% va convertito in 0.45 per l’utilizzo corretto nelle formule.
#### Equazione costitutiva per lo scorrimento del sangue
Per descrivere il comportamento del sangue come fluido strutturato, esistono diverse equazioni costitutive. Una delle più consolidate, anche se non necessariamente la più avanzata, è l’equazione di **Casson**. Questa equazione stabilisce una relazione funzionale tra lo sforzo di taglio apparente $\tau$ è il gradiente di velocità $\dot{\gamma}$, ed è espressa come segue: $$\sqrt{ \tau } = \sqrt{ \tau_{0} } + \sqrt{ \eta_{\infty} \cdot \dot{\gamma}}$$Dove:
- $\tau_{0}$ è lo **sforzo di resa**
- $\eta_{\infty}$ è la **viscosità a gradiente di velocità molto elevato**, ovvero la viscosità asintotica
Questa relazione implica che la radice quadrata dello sforzo di taglio è linearmente dipendente dalla radice quadrata del gradiente di velocità. L’intercetta della retta rappresenta la radice quadrata dello sforzo di resa, mentre la pendenza è legata alla viscosità a taglio elevato.
I valori tipici per i parametri sono: 
- $\eta_{\infty} \in [3,3.5] \mathrm{cP}$ (centipoise)
- $\tau_{0} \in [0.035, 0.04] \text{dyne/cm}^2$
#### Significato fisico dello sforzo di resa
Lo **sforzo di resa** rappresenta la soglia oltre la quale il sangue comincia a fluire. Fisicamente, questo valore è legato alla forza necessaria per disgregare gli aggregati di globuli rossi (i cosiddetti **rouleaux**) che impediscono lo scorrimento. La sua stima è fondamentale per modellare correttamente i fenomeni di trasporto nel sangue.
Lo sforzo di resa è funzione della **composizione del sangue**, e in particolare: 
- **Ematocrito** $H$ (cioè la frazione volumica di globuli rossi)
- **Concentrazione di fibrinogeno** $C_{f}$ (una proteina plasmatica che promuove l'aggregazione dei globuli rossi)
La relazione empirica proposta per stimare la radice quadrata dello sforzo di resa è: $$\sqrt{ \tau_{0} } \propto H \cdot C_{f}$$
>**Attenzione**:
- **H deve essere espresso come una frazione**
- **$C_{f}$ in g/100 mL (es. 0.3g/100 mL)**
##### Condizioni di validità della relazione
Le relazioni sopra descritte sono valide solo entro determinati intervalli di concentrazione, derivati sperimentalmente. In particolare, l'equazione per lo sforzo di resa può essere applicata se: 
- $C_{f} \in [0.21, 0.46]$ g/100 mL
- $H > 0.1$ (ovvero più del 10% in volume)
Per valori inferiori, ad esempio con **ematocrito troppo basso** o **assenza di fibrinogeno**, **non si formano aggregati** e quindi **non esiste sforzo di resa**: il sangue si comporta come un fluido newtoniano, scorrendo liberamente.
##### Raccomandazioni operative
Per applicare correttamente le equazioni nei problemi pratici e negli esercizi, è utile **costruire una tabella di riferimento** che includa:
- le **formule chiave**,
- i **coefficienti numerici** associati,
- i **range di validità** delle variabili coinvolte.
Questo approccio semplifica la consultazione e riduce il rischio di errori, soprattutto nei casi in cui le relazioni siano sensibili alle **unità di misura**.
##### Effetto della composizione del sangue sulla viscosità
Abbiamo già visto che la viscosità apparente del sangue, a bassi gradienti di velocità, dipende fortemente dalla struttura aggregata dei globuli rossi. Tuttavia, anche a **gradienti elevati** di velocità $\dot{\gamma}$, quando il sangue si comprota più come un fluido newtoniano, viscosità asintotica $\eta_{\infty}$ **non è costante**, ma dipende dalla composizione del sangue.
In particolare, la relazione è: $$\sqrt{ \eta_{\infty} } \propto \sqrt{ \eta_{\text{plasma}}} + \text{funzione(H)}$$Dove:
- $\eta_{\text{plasma}}$ è la viscosità del plasma
- $H$ è l'ematocrito
All’aumentare dell’ematocrito, aumenta anche la difficoltà di scorrimento, e quindi la viscosità complessiva. Questo effetto viene considerato anche a gradiente elevato, pur in assenza di aggregazione.
#### Effetto dell'ematocrito sulla viscosità del sangue
La potenza a cui viene elevato l'ematocrito $H$ è espressa dal termine: $$H^{A(\alpha - 1)}$$Dove il parametro $\alpha$ dipende dalla **composizione proteica specifica del sangue**. Questo valore può essere consultato all’interno di una tabella che riporta la composizione tipica del sangue in esame. È fondamentale riferirsi sempre alla tabella corrispondente alla soluzione studiata.
##### Andamento della viscosità in funzione del gradiente di velocità
L’analisi della variazione della **viscosità apparente del sangue** rispetto al **gradiente di velocità** ha evidenziato un comportamento interessante. Quando si considerano soluzioni contenenti una singola proteina, il comportamento può variare sensibilmente.
Nel caso del **sangue completo**, la situazione è più complessa. Tra le proteine presenti, quelle che influiscono maggiormente sulla viscosità sono le **globuline**. Al contrario, l’**albumina** tende ad avere un effetto **fluidificante**: la sua presenza riduce la viscosità del sangue, rappresentando così una funzione aggiuntiva rispetto al semplice trasporto.
In condizioni in cui le **globuline** prevalgono in concentrazione, si assiste a un aumento della resistenza al flusso. Il **fibrinogeno**, sebbene abbia un’influenza meno marcata, va comunque considerato. Il suo effetto è **circa dieci volte inferiore** rispetto alle altre proteine principali, anche se promuove l’aggregazione dei globuli rossi, influenzando indirettamente la viscosità complessiva.
#### Effetti differenziati delle proteine sulla viscosità
Ogni proteina ha un impatto specifico sulla **viscosità del plasma**. Questo effetto può variare molto, in particolare per le **immunoglobuline**, che mostrano comportamenti distinti rispetto ad altre proteine plasmatiche. Tali effetti devono essere analizzati **entro l'intervallo fisiologico** di concentrazione proteica, poiché fuori da questo campo le relazioni possono perdere validità.
Da quanto analizzato emerge che il sangue non si comporta come un fluido newtoniano. Le sue proprietà reologiche sono complesse e dipendono da diversi fattori:
1. **Presenza di uno sforzo di resa**: il sangue necessita di una certa soglia di sforzo per iniziare a fluire.
2. **Composizione ematica**: la viscosità dipende fortemente dall’**ematocrito** e dalla **concentrazione delle proteine plasmatiche**.
3. **Tipo di proteine presenti**: come evidenziato, le **globuline**, l’**albumina** e il **fibrinogeno** influenzano in modo diverso la viscosità.
### Comportamento della viscosità al variare del gradiente
La **viscosità apparente del sangue** diminuisce con l’aumento del **gradiente di velocità**, fino a raggiungere un valore asintotico per: $$\dot{\gamma} \geq 100 - 200 s^{-1}$$Oltre tale soglia, il sangue mostra un comportamento **quasi newtoniano**, mantenendo una viscosità apparente praticamente costante.