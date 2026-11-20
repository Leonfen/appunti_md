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

