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