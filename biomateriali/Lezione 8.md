# Usura e caratterizzazione dei biomateriali
Affrontiamo ora il tema dell'usura dei biomateriali, cercando di approfondire gli aspetti fondamentali per completare l’argomento. L'obiettivo è quello di chiudere questa tematica in modo strutturato, così da poter dedicare il fine settimana agli esercizi pratici su tutte le proprietà dei materiali. Tali proprietà includono non solo quelle meccaniche, ma anche quelle legate alla stabilità strutturale e alle interazioni con l’ambiente biologico.
## Impiego e caratterizzazione dei biomateriali
![[image-555.png]]
I biomateriali non sono utilizzati esclusivamente per scopi convenzionali, ma trovano applicazione anche in settori ospedalieri più specifici. Ad esempio, la lama di un bisturi è un biomateriale, in quanto interagisce direttamente con i tessuti umani, seppur per un tempo limitato. La caratterizzazione dei materiali per questi utilizzi è essenziale, poiché deve garantire prestazioni affidabili e compatibilità biologica.
Le tecniche di caratterizzazione delle proprietà meccaniche e della biocompatibilità dei materiali non sono arbitrarie, ma regolamentate da organismi internazionali. Esistono norme specifiche che stabiliscono quali test devono essere eseguiti e come devono essere condotti. Rispettare tali normative è un requisito imprescindibile per la commercializzazione di un nuovo biomateriale: se le prove non vengono eseguite secondo le regole stabilite, le autorità competenti rifiuteranno la sua introduzione sul mercato.
Nel corso delle lezioni affronteremo i requisiti fondamentali per la certificazione dei biomateriali. Tuttavia, tratteremo solo gli aspetti principali, poiché la normativa è complessa e varia a seconda dell'applicazione specifica. Le regolamentazioni cambiano anche da paese a paese: negli Stati Uniti, ad esempio, la **Food and Drug Administration (FDA)** non regola direttamente i materiali, ma piuttosto i dispositivi che li contengono. La normativa sui materiali è invece stabilita dalla **United States Pharmacopeia (USP)**, anche se spesso si fa riferimento agli standard della **ASTM International**. A livello internazionale, è l'**Organizzazione Internazionale per la Standardizzazione (ISO)** a stabilire le normative sia per i biomateriali che per i dispositivi medici.
È fondamentale comprendere l'importanza di queste regolamentazioni. Accettare materiali non conformi può comportare gravi responsabilità legali e sanitarie, con ripercussioni non solo per i medici, ma anche per gli ingegneri e i tecnici coinvolti nella selezione e nell'uso dei materiali. Nel passato, molte pratiche ospedaliere erano più tolleranti riguardo ai diritti dei pazienti, ma oggi le normative sono molto più stringenti, soprattutto quando si introducono dispositivi di nuova concezione.
## Tipologie di sforzo nei biomateriali
![[image-556.png]]
Nella lezione precedente abbiamo iniziato a discutere le diverse tipologie di sforzo a cui un materiale può essere sottoposto. Ricapitoliamo rapidamente questi concetti fondamentali.
Uno sforzo può essere classificato in base al numero di direzioni lungo le quali agisce. Esistono principalmente due categorie:
1. **Sforzi unidirezionali (o uniaxiali)**, che comprendono:
    - **Sforzi di trazione**, che tendono ad allungare il materiale.
    - **Sforzi di compressione**, che invece tendono a schiacciarlo.
2. **Sforzi multiassiali**, che comprendono:
    - **Sforzi di taglio**, in cui forze parallele agiscono su piani adiacenti del materiale, inducendo una deformazione angolare.
    - **Pressioni idrostatiche**, in cui lo sforzo è applicato uniformemente in tutte le direzioni.
### Definizione matematica dello sforzo
![[image-558.png]]
Per definire correttamente lo sforzo, possiamo esprimerlo come: $$\sigma = \frac F A$$Dove:
- $\sigma$ è lo sforzo (stress)
- $F$ è la forza applicata
- $A$ è l'area sulla quale la forza agisce
Secondo il terzo principio della dinamica di Newton ("a ogni azione corrisponde una reazione uguale e contraria"), il termine "sforzo" può riferirsi sia alla forza applicata sia alla reazione del materiale.
![[image-559.png]]
### Segno convenzionale degli sforzi
In ingegneria dei materiali esistono convenzioni precise per il segno degli sforzi:
- Gli **sforzi di trazione** sono considerati **positivi**, poiché tendono ad allungare il materiale.
- Gli **sforzi di compressione** sono considerati **negativi**, poiché tendono a ridurre il volume del materiale.
- La **pressione** è considerata **positiva** quando agisce uniformemente su un corpo e lo comprime.
### Importanza del segno associato agli sforzi
![[image-557.png]]
È fondamentale prestare attenzione al segno che viene associato agli sforzi, poiché esso fornisce informazioni essenziali sulla natura dello sforzo applicato. Abbiamo già definito il concetto di sforzo e sottolineato l'importanza di considerarlo come un vettore. Questo significa che, quando analizziamo un sistema, assumiamo implicitamente che lo sforzo agisca in una direzione nota, semplificando così i bilanci delle forze.
Se una forza viene applicata lungo una determinata direzione, lo spostamento o la deformazione risultante avverrà anch’essa lungo la stessa direzione. In altre parole, sforzo e deformazione sono direttamente correlati e si manifestano nella stessa direzione dell'azione della forza.
### Concetto di deformazione
Abbiamo già definito lo sforzo, ma è essenziale chiarire anche il concetto di deformazione. Questa dipende non solo dalla forza applicata, ma anche dal modo in cui essa viene esercitata sul materiale.
Quando un materiale è sottoposto a **sforzo uniassiale**, la forza agisce in un’unica direzione, inducendo una variazione di lunghezza del campione:
- Se la lunghezza aumenta, siamo di fronte a una **deformazione per trazione**.
- Se la lunghezza diminuisce, si tratta di una **deformazione per compressione**.
La deformazione non si misura semplicemente come variazione assoluta della lunghezza, ma in relazione alla lunghezza iniziale del campione. Questo ci permette di confrontare deformazioni in materiali di dimensioni diverse.
### Deformazione ingegneristica e deformazione nominale
![[image-560.png]]
Per caratterizzare la risposta di un materiale a uno sforzo, si utilizza il concetto di **deformazione ingegneristica (o nominale)**. Questo parametro si definisce come: $$\epsilon = \frac{\Delta L}{L_{0}} = \frac {L_{f} - L_{0}}{L_{0}}$$dove:
- $\epsilon$ è la deformazione ingegneristica,
- $L_{0}$​ è la lunghezza iniziale del campione,
- $L_{f}$ è la lunghezza finale dopo l'applicazione dello sforzo,
- $\Delta L$ rappresenta la variazione di lunghezza.
Di norma, la deformazione non viene espressa in percentuale, ma in valore frazionario (ad esempio, 0.2 anziché 0.2%). Tuttavia, in alcuni grafici e diagrammi, è possibile trovare la deformazione espressa in percentuale, quindi è importante prestare attenzione all'unità di misura utilizzata.
#### Comportamento dei materiali sotto sforzo
Materiali diversi reagiscono agli sforzi in maniera differente. Ad esempio, gli **elastomeri** possono subire deformazioni molto elevate senza rompersi, mentre i **metalli** mostrano un comportamento più rigido. Se si tira un elastico, è facile osservarne l’allungamento, mentre un cavo metallico difficilmente mostrerà una deformazione significativa prima della rottura.
Questa distinzione è cruciale quando si analizza il comportamento dei materiali sotto carico. I materiali elastici possono sopportare grandi variazioni di lunghezza, mentre i metalli hanno una capacità di deformazione più limitata prima della frattura.
#### Riduzione della sezione trasversale
Un altro aspetto importante da considerare è che, quando un campione viene sottoposto a trazione, la sua sezione trasversale tende a ridursi. Questo fenomeno è una conseguenza della necessità di mantenere la continuità della materia: il volume totale del materiale non può cambiare drasticamente, quindi, allungandosi in una direzione, il campione si restringe nelle altre direzioni.
Il grado di riduzione della sezione dipende dalle proprietà del materiale. Alcuni materiali si comportano in modo uniforme in tutte le direzioni e sono detti **isotropi**. Altri, invece, reagiscono in modo diverso a seconda della direzione dello sforzo applicato: questi materiali sono definiti **anisotropi**.
La differenza tra materiali isotropi e anisotropi è fondamentale in molte applicazioni ingegneristiche e biomediche, poiché influenza la scelta del materiale per specifici dispositivi o impianti.
#### Esempi di materiali anisotropi nel corpo umano
Per comprendere meglio il concetto di **anisotropia**, possiamo fare riferimento a diversi tessuti biologici presenti nel nostro corpo. Un tessuto anisotropo è un materiale che presenta proprietà meccaniche diverse a seconda della direzione lungo cui viene sollecitato.
Uno degli esempi più evidenti di materiale anisotropo nel corpo umano è l'**osso**. Quando studieremo i materiali naturali, analizzeremo più nel dettaglio la struttura dell’osso e il suo comportamento meccanico. La parte centrale dell’osso, chiamata **trabecola**, può essere considerata relativamente isotropa, poiché le sue trabecole tendono ad avere una distribuzione omogenea. Tuttavia, nella zona periferica troviamo l’**osso corticale**, che presenta una struttura laminare organizzata in strati sovrapposti.
Questa organizzazione influisce sulla risposta meccanica del materiale:
- Se l’osso viene sottoposto a **compressione** lungo l’asse principale, si comporta come un materiale molto resistente e compatto.
- Se viene sottoposto a **trazione laterale**, le lamine possono separarsi più facilmente, rendendo il materiale meno resistente rispetto alla compressione.
Un altro esempio di materiale anisotropo è la **pelle**. Sebbene l’anisotropia della pelle sia meno evidente rispetto a quella dell’osso, essa deriva dalla presenza di **strati di fibre organizzate in modo differente**. La pelle risponde in modo diverso a seconda della direzione dello sforzo: se la sollecitiamo con un’**elongazione biassiale**, si deforma in un modo, mentre se viene sollecitata **ortogonalmente**, il suo comportamento cambia.
#### Misura dell'anisotropia: il coefficiente di Poisson
Per quantificare la diversa risposta meccanica di un materiale a seconda della direzione della sollecitazione, si utilizza un parametro chiamato **coefficiente di Poisson**. Questo coefficiente viene applicato sia ai materiali sintetici che a quelli naturali e si definisce come: $$\nu = \bigg| \frac{\epsilon_{\perp}}{\epsilon_{\parallel}} \bigg|$$Dove:
- $\nu$ è il coefficiente di Poisson
- $\epsilon_{\perp}$ è la deformazione laterale (perpendicolare alla direzione dello sforzo)
- $\epsilon_{\parallel}$ è la deformazione longitudinale (nella direzione dello sforzo
In altre parole, questo parametro misura quanto un materiale tende a restringersi lateralmente quando viene allungato longitudinalmente. Materiali diversi presentano valori diversi di $\nu$, in base alla loro struttura interna e alla disposizione delle loro componenti microscopiche.
Nei **metalli**, il coefficiente di Poisson è relativamente costante, poiché la loro struttura cristallina è omogenea. Tuttavia, se un materiale metallico viene sottoposto a trattamenti termici o lavorazioni particolari, la sua **struttura cristallografica** può essere alterata, dando origine a comportamenti anisotropi. In questi casi, la risposta meccanica del materiale cambia a seconda della direzione dello sforzo applicato.
#### Sforzo di taglio e deformazione da shear
Quando un materiale è sottoposto a un **sforzo di taglio (shear stress)**, si deforma in modo differente rispetto alla trazione o alla compressione. Il termine "shear" si riferisce alla tendenza di un corpo a subire una **deformazione angolare** sotto l’azione di forze parallele applicate in direzioni opposte.
##### Definizione della deformazione da taglio
![[image-561.png]]
Se consideriamo un campione solido a forma di **cubo** e fissiamo la sua base, applicando una forza tangenziale sulla superficie superiore, il cubo si deformerà inclinando le sue superfici laterali. 
La deformazione da taglio $\gamma$ è definita come: $$\gamma = \frac{\Delta x}h$$Dove:
- $\gamma$ è la deformazione da taglio
- $\Delta x$ è lo spostamento laterale della parte superiore del cubo
- $h$ è l'altezza del cubo.
Questa misura ci permette di quantificare il grado di inclinazione della struttura a seguito dello sforzo applicato.
##### Effetti della struttura cristallina sulla deformazione da taglio
La risposta di un materiale a uno sforzo di taglio dipende dalla sua struttura interna. Nei materiali **isotropi**, la deformazione sarà uniforme in tutte le direzioni, mentre nei materiali **anisotropi**, la risposta varierà in base alla direzione della sollecitazione.
##### Definizione della deformazione nei materiali sottoposti a taglio
Quando un materiale è sottoposto a una **forza di taglio**, i punti presenti sulla superficie del campione si spostano rispetto alla loro posizione iniziale. Ad esempio, se consideriamo un punto $E$ sulla superficie di un provino, questo potrebbe spostarsi in una nuova posizione $E'$, e allo stesso modo un punto $F$potrebbe muoversi in $F'$
Un problema nell’usare questa definizione è che il valore della deformazione dipende dalla **distanza del punto dalla base** del campione. Questo significa che non stiamo caratterizzando solo il materiale, ma anche la posizione specifica dei punti che stiamo analizzando.
Per superare questo problema, possiamo introdurre un parametro che caratterizza la deformazione in maniera **indipendente dalla posizione del punto**.
#### Angolo di deformazione come parametro
![[image-562.png]]
Applicando concetti di trigonometria, possiamo dire che la vera grandezza che caratterizza univocamente la deformazione è **l’angolo di inclinazione $\gamma$ (angolo di taglio)**. Questo angolo sarà lo stesso per tutti i punti inizialmente presenti sulla superficie del provino.
Se indichiamo con:
- $B$ l'altezza del provino
- $A$ la massima deformazione subita da un punto sulla faccia laterale
Possiamo correlare questi valori alla deformazione utilizzando la relazione: $$\tan(\gamma) = \frac A B$$Dove:
- $A$ è lo spostamento laterale massimo
- $B$ l'altezza iniziale del provino
- $\gamma$ l'angolo di taglio
Questa relazione ci permette di misurare la deformazione in maniera **indipendente dalla posizione del punto considerato**.
##### Caso di angoli piccoli
Se l'angolo $\gamma$ è molto piccolo, possiamo approssimare la tangente con il valore dell'angolo stesso in radianti: $$\tan(\gamma) \approx \gamma$$Questo semplifica ulteriormente i calcoli e permette di definire la deformazione da taglio semplicemente come il rapporto tra lo spostamento laterale e l’altezza iniziale del provino.
### Deformazione in presenza di una pressione uniforme
Oltre agli sforzi uniassiali e agli sforzi di taglio, esiste un’altra situazione da considerare: la **deformazione sotto pressione uniforme**.
Un esempio pratico è quello di un **palloncino immerso in acqua**. Se un palloncino pieno d’aria viene portato a **10 metri di profondità**, subisce un aumento di pressione pari a **un'atmosfera**. Di conseguenza, il palloncino si restringe, perché il volume d'aria all'interno diminuisce sotto l’effetto della pressione esterna.
In questo caso, la deformazione può essere misurata attraverso la variazione di volume: $$\epsilon_{v} = \frac{\Delta V}{V_{0}}$$Dove:
- $\epsilon_{v}$ è la deformazione volumetrica
- $\Delta V$ è la variazione di volume ($V_{f} - V_{0}$)
- $V_{0}$ è il volume iniziale del campione
Questa relazione ci permette di quantificare la deformazione subita da un corpo in seguito a una pressione uniforme applicata su tutte le sue superfici.
#### Utilizzo delle informazioni sulla deformazione
Abbiamo ora definito i concetti di:
- **Sforzo** (forza applicata su un'unità di superficie),
- **Deformazione** (variazione dimensionale del campione in risposta allo sforzo),
- **Angolo di taglio** (deformazione nei materiali sottoposti a forze tangenziali),
- **Deformazione volumetrica** (variazione di volume sotto pressione uniforme).
Il prossimo passo sarà capire **come queste informazioni vengono utilizzate per caratterizzare i materiali** e prevederne il comportamento sotto diversi tipi di carico. Attraverso queste misure, possiamo determinare proprietà fondamentali dei materiali, come il **modulo di elasticità, il modulo di taglio e il coefficiente di Poisson**, che descrivono la loro risposta meccanica alle sollecitazioni.
#### Introduzione ai test meccanici
![[image-563.png]]
L’unico modo per comprendere il comportamento meccanico di un materiale è eseguire test sperimentali che ne misurino la risposta ai diversi tipi di sollecitazioni. Questi test vengono generalmente condotti utilizzando una **sollecitazione uniassiale**, che può essere:
- **A trazione**, il metodo più comune.
- **A compressione**, utilizzato principalmente per materiali che lavorano meglio sotto compressione, come i **cementi** o i **materiali ossei**.
L’osso, ad esempio, è un materiale che risponde in modo più complesso rispetto a un materiale omogeneo, poiché le sollecitazioni a cui è sottoposto nella realtà non sono puramente uniassiali, ma spesso combinate in più direzioni.
#### Le macchine per i test di sollecitazione: il sistema instron
Per caratterizzare la risposta dei materiali agli sforzi meccanici, si utilizzano **macchine di prova universali**. Spesso queste macchine vengono chiamate **Instron**, dal nome dell’azienda americana che per prima ha sviluppato un dispositivo per questo tipo di test. Oggi esistono diversi produttori, ma il termine "Instron" viene ancora utilizzato come riferimento.
##### Come funziona una macchina Instron
Il principio di funzionamento è il seguente:
1. Si prende un **provino** del materiale da testare (vedremo più avanti la sua forma standard).
2. Il provino viene posizionato tra **due morsetti**, che hanno la funzione di bloccare il campione senza introdurre sforzi aggiuntivi.
3. I morsetti sono collegati a **due pistoni**, che applicano lo sforzo in modo controllato.
4. La macchina è dotata di una **cella di carico**, ovvero un trasduttore che misura la forza massima applicata al campione.
La scelta della cella di carico dipende dal tipo di materiale:
- Se stiamo testando un materiale **molto resistente** (es. metalli), sarà necessaria una cella con un intervallo di carico elevato.
- Se invece testiamo un materiale **morbido e poco resistente** (es. tessuti biologici o pelle), sarà necessario usare una cella più sensibile, in grado di applicare forze più basse con alta precisione.
#### Modalità di test
Una volta bloccato il campione, la macchina può essere impostata per funzionare in due modi:
1. **Forza costante**: si applica una forza definita e si misura la deformazione risultante.
2. **Deformazione costante**: il campione viene allungato a velocità controllata e si misura la forza necessaria per mantenerlo in deformazione.
Nelle prove che analizzeremo, useremo il primo metodo: si applica una forza crescente e si misura la deformazione risultante.
#### Forma standard del provino
Il provino utilizzato nei test meccanici segue una forma **standardizzata**, simile a quella di un "osso di cane".
##### Perchè la forma
- Le **estremità allargate** permettono ai morsetti di afferrare il campione senza introdurre sforzi parassiti.
- La **zona centrale rastremata** assicura che la deformazione si concentri in un’area ben definita, dove gli sforzi sono più uniformi.
- La **lunghezza iniziale del campione** viene misurata in questa zona centrale, poiché è l’unica parte in cui le sollecitazioni sono distribuite in modo omogeneo.
L’obiettivo di questa geometria è garantire risultati affidabili e riproducibili durante i test.
#### Normative di riferimento
La sezione trasversale del provino e le modalità di test sono regolamentate da norme internazionali, tra cui:
- **ISO (International Organization for Standardization)**, che fornisce standard per biomateriali e materiali tecnologici.
- **ASTM (American Society for Testing and Materials)**, che definisce norme principalmente per metalli e materiali industriali.
Tuttavia, molti standard sono stati sviluppati per materiali metallici e industriali, quindi quando si applicano ai **tessuti biologici** è necessario adattarli con attenzione.
### Cosa misura la prova di trazione
![[image-564.png]]
Durante una prova di trazione, la macchina applica una forza crescente al campione e misura la sua deformazione. Questo processo permette di ottenere informazioni fondamentali sul comportamento meccanico del materiale.
La macchina legge la lunghezza del campione in tempo reale e genera un **diagramma forza-lunghezza**. Tuttavia, per ottenere una rappresentazione più significativa, è necessario trasformare questa curva in un **diagramma sforzo-deformazione**, in cui:
- Lo **sforzo** è la forza applicata divisa per l'area iniziale della sezione trasversale del provino.
- La **deformazione ingegneristica** è il rapporto tra la variazione di lunghezza e la lunghezza iniziale del campione.
Questa trasformazione permette di confrontare materiali diversi indipendentemente dalle loro dimensioni iniziali.
#### Comportamento del materiale durante la prova di trazione
![[image-565.png]]
Quando un provino viene sottoposto a trazione, il suo comportamento può essere suddiviso in tre fasi principali: **campo elastico, campo plastico e rottura**.
##### Campo elastico
In questa fase iniziale:
- Il materiale si deforma in modo **proporzionale alla forza applicata**.
- Se la forza viene rimossa, il provino **torna alla sua lunghezza originale** senza subire alterazioni permanenti.
- Questo comportamento è governato dalla **legge di Hooke**, che descrive una relazione lineare tra sforzo e deformazione: $$\sigma = E \cdot \epsilon$$
Dove:
- $\sigma$ è lo sforzo
- $E$ è il modulo di Young (o modulo di elasticità)
- $\epsilon$ è la deformazione
Nel diagramma sforzo-deformazione, questa fase è rappresentata da una **retta** che parte dall'origine.
##### Snervamento e campo plastico
Se la forza applicata supera un certo limite, il materiale entra nel **campo plastico**:
- Inizialmente, si verifica lo **snervamento**, cioè il punto in cui il materiale cede e inizia a deformarsi permanentemente.
- A partire da questo punto, il materiale continua ad allungarsi anche senza un aumento significativo della forza applicata.
- Se la forza viene rimossa, il materiale **non torna più alla sua lunghezza iniziale**, ma rimane allungato.
Un esempio comune di comportamento plastico è quello della **pellicola trasparente per alimenti**:
- Se si tira leggermente, il materiale torna alla forma originale (comportamento elastico).
- Se invece si tira troppo, il materiale rimane allungato anche dopo il rilascio (comportamento plastico).
##### Riduzione di sezione e rottura
Se si continua ad allungare il provino, si osservano due fenomeni:
1. **Riduzione della sezione trasversale**: in un certo punto del campione si verifica un restringimento evidente, noto come **strizione**.
2. **Frattura**: a un certo punto, la sezione ridotta non è più in grado di sopportare lo sforzo e il provino si spezza.
Nel diagramma sforzo-deformazione, questa fase è caratterizzata da:
- Una diminuzione dello sforzo registrato, perché il materiale non è più in grado di resistere efficacemente alla forza applicata.
- Una deformazione crescente fino alla rottura.
#### Interpretazione della curva sforzo-deformazione
![[image-566.png]]
Analizzando la curva ottenuta dalla prova di trazione, possiamo identificare i parametri chiave del materiale:
1. **Modulo di Young $E \rightarrow$**: pendenza della fase elastica
2. **Tensione di snervamento $\sigma_{y} \rightarrow$** Punto in cui il materiale entra in campo plastico
3. **Resistenza massima ($\sigma_{\max} \rightarrow$)** Valore massimo di sforzo prima della rottura
4. **Deformazione a rottura ($\epsilon_{f}$) $\rightarrow$** Deformazione totale alla frattura del campione.
Metalli e polimeri rispondono in modo diverso:
- Nei **metalli**, lo snervamento è ben definito e si osserva una netta riduzione dello sforzo dopo questo punto.
- Nei **polimeri**, il passaggio dalla fase elastica a quella plastica è più graduale e meno evidente.
![[image-570.png]]
#### Comportamento dei polimeri durante la deformazione
Nei **polimeri**, la deformazione plastica è legata allo **scivolamento delle catene polimeriche** le une rispetto alle altre. Quando il materiale viene sottoposto a una forza crescente, inizialmente le catene polimeriche possono recuperare la loro configurazione originale. Tuttavia, superata una certa soglia, le catene si disallineano in modo irreversibile e **non riescono più a tornare alla loro organizzazione spaziale originaria**.
A questo punto si osserva la formazione del **collo**:
- La **sezione trasversale** del provino si riduce in modo significativo.
- Se la forza continua ad aumentare, la deformazione continua a crescere, mentre lo **sforzo apparente sembra diminuire**.
##### Perchè lo sforzo sembra diminuire
![[image-567.png]]
Questo effetto è solo **un'apparenza**, legata al modo in cui viene rappresentato il diagramma **sforzo-deformazione**.
- Nel diagramma tradizionale, lo sforzo è calcolato dividendo la forza per **l'area iniziale della sezione trasversale** del provino.
- Tuttavia, durante la deformazione plastica, la sezione trasversale si riduce. Se invece lo **sforzo venisse calcolato sulla sezione reale istantanea**, si vedrebbe che **lo sforzo effettivo continua ad aumentare** fino alla rottura.
Se la forza applicata continua ad aumentare, il materiale alla fine **si frattura**.
##### Analisi della curva sforzo deformazione
![[image-568.png]]
Il **diagramma sforzo-deformazione** fornisce informazioni chiave sul comportamento del materiale in funzione dello sforzo applicato.
Esso è caratterizzato da **quattro fasi principali**:
1. **Risposta elastica** → Il materiale si deforma in modo reversibile e restituisce tutta l'energia accumulata quando lo sforzo viene rimosso.
2. **Cedimento** → Il materiale raggiunge il **limite di snervamento** e inizia a deformarsi plasticamente.
3. **Deformazione plastica** → Il materiale continua ad allungarsi senza recuperare la forma originale.
4. **Rottura** → Il materiale raggiunge il carico massimo sopportabile e si frattura.
##### Quali informazioni possiamo ottenere dal diagramma
Un diagramma sforzo-deformazione ci permette di ricavare i parametri chiave che caratterizzano la resistenza e la duttilità di un materiale.
I principali parametri sono:
1. **Modulo di elasticità ($E$)** → Indica la rigidità del materiale nella fase elastica.
2. **Tensione di snervamento ($\sigma_y$​)** → È il punto in cui il materiale passa dal comportamento elastico a quello plastico.
3. **Carico massimo sopportabile ($\sigma_{max}$​)** → Il valore massimo di sforzo che il materiale può sopportare prima di cedere.
4. **Deformazione a rottura ($\varepsilon_f$​)** → Indica quanto il materiale si è deformato prima di fratturarsi.
Questi parametri ci aiutano a capire **quando il materiale smette di contrastare lo sforzo applicato e cede definitivamente**.
##### Comportamento elastico vs plastico
Un materiale può **restituire** o meno l'energia accumulata durante la deformazione:
- **In campo elastico**, il materiale recupera completamente la sua forma originale quando lo sforzo viene rimosso.
- **In campo plastico**, il materiale subisce una deformazione permanente e non torna più alla forma iniziale.
Nei materiali duttili (come i metalli), una parte dell'energia viene restituita, mentre un'altra parte viene dissipata nella deformazione permanente.
### Concetti fondamentali: cedimento e snervamento
![[image-571.png]]
Durante una prova di trazione, il materiale può raggiungere un punto critico in cui **cede** e non è più in grado di contrastare la forza applicata. Questo fenomeno è noto con diversi termini:
- **Cedimento**
- **Resa**
- **Snervamento** (termine tecnico usato in ingegneria)
Tutti questi termini indicano lo stesso concetto: il **punto di resa del materiale**, ovvero il momento in cui il materiale passa dal comportamento elastico a quello plastico.
Altri parametri importanti da considerare nella prova di trazione sono:
- **Carico massimo sopportabile** → Il massimo sforzo che il materiale può sostenere prima di subire una deformazione permanente.
- **Necking** (strozzatura) → Il punto in cui la sezione trasversale del provino si restringe drasticamente prima della frattura.
- **Tenacità** → La capacità del materiale di assorbire energia prima della rottura, sia attraverso deformazioni elastiche che plastiche.
#### Modulo di Young e risposta elastica del materiale
Quando un materiale viene sollecitato con una **piccola deformazione**, lo **sforzo applicato** è proporzionale alla deformazione. Il **coefficiente di proporzionalità** tra sforzo e deformazione è chiamato **modulo di Young** $E$, che rappresenta la rigidità del materiale
La relazione tra sforzo $\sigma$ e deformazione $\epsilon$, è data dalla **legge di Hooke**: $$\sigma = E \cdot \epsilon$$Dove:
- $E$ è il **modulo di Young**
- $\sigma$ è lo **sforzo**
- $\epsilon$ è la **deformazione**
##### Significato del modulo di Young
- Un materiale con un **modulo di Young elevato** si deforma **poco** sotto sforzo ed è considerato **rigido** (es. metalli).
- Un materiale con un **modulo di Young basso** si deforma **molto** ed è considerato **flessibile** (es. elastomeri e polimeri).
Questo parametro è fondamentale per la progettazione di strutture e dispositivi che devono resistere a sollecitazioni senza deformarsi in modo significativo.
#### Altri moduli elastici: taglio e volume
Oltre al modulo di Young, esistono altri due parametri fondamentali che descrivono la risposta elastica di un materiale sotto diversi tipi di sollecitazioni:
##### Modulo di taglio $G$
- Indica la **resistenza del materiale alla deformazione per taglio**.
- Si applica quando il materiale è soggetto a **forze parallele opposte** che tendono a far scorrere un piano rispetto a un altro.
- È legato al modulo di Young attraverso la relazione: $$G = \frac{E}{2(1+\nu)}$$Dove $\nu$ è il **coefficiente di Poisson**
##### Modulo di Bulk (complessibilità) $K$
- Descrive la **risposta del materiale a una pressione uniforme** (ad esempio, la compressione di un gas o un liquido).
- Si definisce come il rapporto tra la variazione di pressione e la variazione relativa di volume: $$K = - \frac{\Delta P}{\frac{\Delta V}{V_{0}}}$$
Dove:
- $\Delta P$ è la variazione di pressione:
- $\Delta V / V_{0}$ è la variazione relativa del volume
Questi tre moduli elastici $E, G \space e \space K$ sono fondamentali per descrivere come **un materiale reagisce alle diverse sollecitazioni**.
#### Differenze nei moduli elasticità tra materiali
I materiali hanno **moduli di elasticità molto diversi** tra loro. Ad esempio:
- **Metalli** → Modulo di Young molto elevato (~200 GPa per l’acciaio), si deformano poco.
- **Polimeri ed elastomeri** → Modulo di Young molto basso (~1 MPa per alcuni elastomeri), si allungano fino al 400-500%.
Nei materiali più elastici, la deformazione può essere **molto ampia** prima della rottura, mentre nei materiali rigidi l’allungamento massimo è molto più contenuto.
#### Unità di misura e ordini di grandezza
Il modulo di Young, così come gli altri moduli elastici, ha le **stesse unità di misura della pressione**.
Alcuni valori tipici:
- Acciaio → **200 GPa**
- Polimeri → **1-10 MPa**
- Elastomeri → **0.01-1 MPa**
Conoscere questi valori aiuta a comprendere quali materiali siano più adatti a specifiche applicazioni strutturali o biomediche. 

### Materiali fragili vs materiali duttile (polimerici)
Un **materiale fragile** è un materiale che si deforma poco prima di rompersi. Questi materiali sono spesso **molto duri**, ma hanno una **deformazione a rottura ridotta**. Un esempio classico è la ceramica o il vetro.
All'opposto, i **materiali polimerici** (come gli elastomeri o alcune plastiche) sono caratterizzati da:
- **Ampie deformazioni** prima della rottura;
- **Carichi di rottura** inferiori rispetto ai materiali fragili;
- **Risposta meccanica più duttile**, che permette di assorbire energia deformandosi molto prima di rompersi.
Man mano che analizzeremo la curva sforzo-deformazione, vedremo come questi comportamenti si riflettono nei **parametri meccanici** ricavabili dalla curva stessa.
#### Modulo di Young: definizione formale
Il **modulo di Young** ($E$) è la **pendenza** della parte lineare iniziale della curva sforzo-deformazione. È importante ricordare la sua definizione rigorosa: $$E = \lim_{ \epsilon \to 0 } \frac{\sigma}{\epsilon}$$Questa definizione indica che il modulo di Young rappresenta il rapporto tra sforzo e deformazione **nel limite di deformazioni infinitesimali**, cioè quando la deformazione tende a zero.
- Se la curva presenta una **chiara zona lineare** (tipico dei metalli), il modulo di Young coincide con la **pendenza della retta** iniziale.
- Se il materiale ha un comportamento più complesso (tipico dei materiali naturali o polimerici), il modulo di Young va **stimato solo nella prima parte della curva**, dove l’andamento è ancora quasi lineare.
> Nota: a volte il modulo di Young viene indicato con la sigla $E_{y}$​ o semplicemente $E$.
#### Identificare il punto di cedimento
Il **punto di cedimento** o **snervamento** ($\sigma_{y}$) è la tensione oltre la quale il materiale **non risponde più elasticamente**, ma entra in campo plastico.
- Nei **metalli**, questo punto è spesso ben definito: la curva mostra un chiaro picco (chiamato anche **punto di resa superiore**) seguito da un tratto orizzontale (snervamento).
- Nei **polimeri**, la curva presenta un passaggio più sfumato: la linea smette di essere lineare e tende a incurvarsi, assumendo un andamento **sublineare** (curva che si "appiattisce").
#### Metodo convenzionale per identificare il cedimento nei polimeri
Quando non è chiaro dove la curva smetta di essere lineare, si applica una **regola convenzionale**:
1. Si traccia una retta parallela alla parte iniziale lineare della curva, traslandola di una deformazione predefinita (solitamente dello **0,2%** o **0.002** in valori frazionari).
2. Il punto di intersezione tra questa retta traslata e la curva reale rappresenta il **punto di snervamento convenzionale** del materiale.
$$\text{Snervamento a 0,2\% = Intersezione tra reta traslata + curva sperimentale}$$Questa tecnica viene ampiamente usata per i materiali che **non presentano uno snervamento netto**, come nei polimeri
### Caso dei metalli: cedimento ben definito
Nei metalli, l’individuazione del punto di snervamento è più semplice:
- Dopo la fase lineare, si osserva un **picco netto** seguito da un tratto quasi **orizzontale** lungo l’asse delle deformazioni, mentre lo sforzo resta costante.
- In questa zona, il materiale **cede** pur mantenendo uno sforzo costante, che indica lo snervamento effettivo.
### Caso dei polimeri: cedimento sfocato
Nei polimeri il comportamento è più "morbido":
- La curva si inclina dolcemente, senza un vero e proprio "salto" netto.
- Per questo si parla di **andamento curvilineo**, più difficile da interpretare rispetto ai metalli.
Per determinare il cedimento in questo caso, si può anche **analizzare il cambiamento di tendenza** della curva, valutando quando la derivata (pendenza) della curva stessa diminuisce sensibilmente rispetto alla parte iniziale.
#### Metodo convenzionale ASTM per lo snervamento
Nel campo dell’ingegneria dei materiali, la norma ASTM (American Society for Testing and Materials) fornisce linee guida specifiche per la determinazione del punto di snervamento dei materiali.  
Nel caso in cui la curva sforzo-deformazione **non presenti un chiaro punto di cedimento**, si adotta la seguente convenzione:
- Si traccia una retta parallela alla parte lineare iniziale della curva, traslandola orizzontalmente di uno **0,2% di deformazione** (cioè $\epsilon = 0.002$).
- Il punto di intersezione tra questa retta traslata e la curva sperimentale rappresenta lo **sforzo di snervamento convenzionale**.
> Questo procedimento è fondamentale soprattutto per materiali come i **polimeri**, dove la transizione tra la zona elastica e quella plastica non è netta come nei metalli.
#### Cedimento e deformazione residua
Quando un materiale **cede**, non è più in grado di recuperare completamente la deformazione al rilascio della forza.
- Prima del cedimento → **comportamento elastico**: il materiale recupera integralmente la deformazione.
- Dopo il cedimento → **comportamento plastico**: rimane una **deformazione permanente** anche dopo la rimozione dello sforzo.
#### Sforzo di trazione vs sforzo di rottura
Attenzione a **non confondere** due parametri distinti:
- **Sforzo di trazione massimo**: è lo **sforzo massimo di esercizio**, ovvero il limite che il progettista considera per garantire la sicurezza del componente o dispositivo. È lo sforzo massimo che il materiale può sopportare in condizioni operative senza fratturarsi.
- **Sforzo di rottura**: è il valore effettivo dello sforzo al quale il materiale **si rompe** durante la prova.
> In pratica:
- Lo sforzo massimo di trazione è quello usato in fase di progettazione per evitare la rottura.
- Lo sforzo di rottura è il valore reale in cui il materiale **fallisce meccanicamente**.
#### Sollecitazioni ripetute e fatica
Un altro aspetto importante riguarda la **sollecitazione ciclica**:
- Nella pratica reale, i biomateriali e i componenti strutturali sono spesso soggetti a **carichi ripetuti**.
- Anche a sforzi **inferiori sia al massimo sforzo di progetto sia allo sforzo di rottura**, il materiale può comunque rompersi a causa della **fatica**.
Vedremo successivamente come caratterizzare questo comportamento, analizzando le **curve S-N** (sforzo vs numero di cicli) per prevedere la durata utile di un materiale sotto carichi ciclici.
##### Differenze metallo vs polimero
- Nei **metalli**, il progettista imposta i criteri di sicurezza basandosi sullo **sforzo di snervamento**.
- Nei **polimeri**, invece, l’approccio può essere diverso, poiché questi materiali sono in grado di **assorbire una maggiore quantità di energia** prima della rottura, mostrando una **maggiore duttilità**.
> **Metalli**: resistenti ma fragili, si deformano poco e si rompono rapidamente oltre il punto di snervamento.  
> **Polimeri**: meno resistenti a sforzi elevati, ma più capaci di assorbire energia grazie alla deformazione plastica.
### Duttilità: parametro chiave
![[image-573.png]]
Un altro parametro fondamentale è la **duttilità**, che misura la capacità di un materiale di **subire deformazioni plastiche senza rompersi**.
- **Materiali fragili**:
    - Hanno un **modulo di Young elevato**;
    - Si rompono con **basse deformazioni**.
    - Esempi: ceramiche, vetri, alcuni metalli ad alta durezza.
- **Materiali duttili**:
    - Possono deformarsi **in modo significativo** prima della rottura;
    - Possono essere sia alcuni **metalli tenaci** (es. rame, acciaio dolce) che i **polimeri**.
    - Sono in grado di assorbire energia deformandosi **plasticamente**.
In generale, la duttilità è associata alla capacità di **dissipare energia** senza frattura improvvisa, ed è un vantaggio nelle applicazioni ingegneristiche che richiedono materiali capaci di resistere a urti o deformazioni ripetute.
#### Come si misura la duttilità
La **duttilità** di un materiale rappresenta la sua capacità di deformarsi plasticamente prima di rompersi. Viene comunemente quantificata in due modi:
- **In termini di allungamento percentuale**: è il rapporto tra l’allungamento finale del campione al momento della rottura rispetto alla lunghezza iniziale, espresso in percentuale.
- **In termini di riduzione dell’area della sezione trasversale**: si calcola il rapporto tra la diminuzione dell’area della sezione trasversale al punto di rottura e l’area iniziale, anch’esso espresso in percentuale.
##### Perchè due misure
- In alcuni casi, è più semplice misurare la **lunghezza** finale del provino.
- In altri casi, si preferisce misurare la **riduzione della sezione trasversale**, soprattutto quando il campione presenta una strozzatura evidente (necking) prima della frattura.
In generale, entrambe le misure forniscono un’indicazione della capacità del materiale di **deformarsi plasticamente** prima della rottura.
#### Duttilità vs modulo di Young
- **Un materiale duttile** ha la capacità di subire deformazioni plastiche significative senza rompersi.
- **Un materiale fragile** ha un **modulo di Young elevato** (è molto rigido) e si rompe a basse deformazioni.
> Un polimero, ad esempio, è tipicamente duttile ma meno "forte" rispetto a un metallo.  
> Un metallo duro può essere forte ma fragile, mentre un polimero può assorbire più energia prima della rottura.
### Resilienza e tenacità
![[image-574.png]]
Per caratterizzare ulteriormente la capacità di un materiale di **assorbire energia senza rompersi**, si introducono due nuovi concetti:
- **Resilienza**
- **Tenacità**
#### Resilienza
La **resilienza** misura la capacità del materiale di **assorbire energia in campo elastico**, ossia senza deformarsi plasticamente. Un esempio classico è un materiale che può assorbire energia e poi **restituirla integralmente** una volta rimosso il carico.
> Pensate a un casco: deve assorbire energia d’urto e tornare alla forma originale senza fratturarsi.
#### Tenacità
La **tenacità** invece misura la **quantità totale di energia** che un materiale può assorbire fino alla rottura, incluse sia la parte elastica che quella plastica della deformazione.
### Energia come lavoro: definizione fisica
L’energia assorbita da un materiale può essere espressa come **lavoro**: $$W = F \cdot \Delta L$$Dove:
- $F$ è la forza applicata
- $\Delta L$ è l'allungamento del provino
Essendo forza e spostamento nella stessa direzione, il prodotto scalare diventa un semplice **prodotto algebrico**.
#### Resilienza come integrale della curva sforzo-deformazione
La resilienza può essere formalmente espressa come l’**area sotto la curva sforzo-deformazione** nella zona elastica: $$U = \int_{0}^{\epsilon_{y}}\sigma \space d\epsilon$$Dove:
- $U$ è l'energia elastica assorbita per unità di volume (J/$m^3$)
- $\epsilon_{y}$ è la deformazione al punto di snervamento
- $\sigma$ è lo sforzo ingegneristico
Se moltiplichiamo questa quantità per il **volume iniziale** del campione otteniamo l’energia totale assorbita: $$W = V_{0} \cdot U$$Dove $V_{0}$ è il volume iniziale del provino.
##### Importanza pratica
- Un **materiale resiliente** assorbe energia e torna alla configurazione originale senza danni (es. gomme, molle).
- Un **materiale tenace** assorbe energia anche deformandosi plasticamente, senza rompersi subito (es. polimeri duttile, acciaio dolce).
### Resilienza vs tenacità
Quando si parla della capacità di un materiale di assorbire energia, è importante distinguere tra **resilienza** e **tenacità**.
#### Resilienza
La resilienza misura **l'energia assorbita dal materiale in campo elastico**.
- Si riferisce all’energia che il materiale riesce ad assorbire **prima dello snervamento**, cioè finché rimane in campo elastico e può **recuperare integralmente la deformazione** quando la forza viene rimossa.
- Graficamente, la resilienza corrisponde all’**area sotto la curva sforzo-deformazione** limitata al tratto elastico.
#### Tenacità (Toughness)
![[image-575.png]]
La **tenacità** misura **l’energia totale** che un materiale può assorbire fino alla rottura.
- Comprende sia l’energia elastica che quella assorbita durante la **deformazione plastica**.
- Si calcola come l’**area sotto l’intera curva sforzo-deformazione**, dalla deformazione nulla fino alla deformazione a rottura: $$\text{Tenacità = } \int_{0}^{\epsilon_{f}} \sigma \ d_{\epsilon}$$Questa quantità esprime **l'energia assorbita per unità di volume** ed è misurata in **Joule per metro cubo** (J/m³).
> **In sintesi**:
- La resilienza si riferisce solo alla zona elastica.
- La tenacità include **tutta l’energia assorbita**, anche in campo plastico, fino alla rottura.
### Metodi di calcolo
![[image-576.png]]
Per calcolare la resilienza o la tenacità in modo pratico, spesso si approssima l'integrale usando **istogrammi** (cioè suddividendo l’area sottostante la curva in piccoli rettangoli) e sommando le singole aree.
> Nota: nelle esercitazioni future verranno proposti esempi pratici di calcolo di resilienza e tenacità utilizzando questo metodo.

#### Test di impatto
Un altro metodo per valutare l’energia che un materiale può assorbire è il **test di impatto** (impact test).
- Un esempio pratico è il test su un **casco**, dove una massa (o punta) viene fatta cadere rapidamente sul materiale e si misura **quanto la punta penetra** nel campione.
- Questo tipo di test fornisce un’indicazione su **come il materiale risponde ad urti rapidi**, ma è meno preciso rispetto all'analisi delle curve sforzo-deformazione in laboratorio.
#### Velocità di deformazione e risposta dei materiali
Non tutti i materiali rispondono allo stesso modo in funzione della **velocità con cui viene applicato lo sforzo**. Alcuni materiali presentano una risposta che varia in funzione di quanto rapidamente vengono sollecitati.
- Quando la velocità della sollecitazione è **bassa**, il materiale ha il tempo di "adattarsi" deformandosi gradualmente.
- Quando la velocità è **alta**, il materiale può comportarsi come se fosse più rigido o addirittura fragile.
##### Il numero di Deborah
Per quantificare questa dipendenza, si utilizza un parametro adimensionale chiamato **numero di Deborah (De)**: $$De = \frac{t_{r}}{t_{s}}$$Dove:
- $t_{r}$ è il **tempo caratteristico di risposta** del materiale (cioè quanto velocemente il materiale può adattarsi)
- $t_{s}$ è il **tempo caratteristico della sollecitazione** (ovvero la velocità dell’impatto o della deformazione).
- Se $De \ll 1 \rightarrow$ il materiale si comporta come un fluido (ha tempo di adattarsi)
- Se $De \gg 1 \rightarrow$ il materiale si comporta come un solido rigido.
#### Esempio pratico: impatto in acqua
Un esempio efficace riguarda **l’impatto sull’acqua**:
- Se ci si tuffa **lentamente**, l’acqua ha il tempo di allontanare le molecole e "fare spazio", riducendo l’impatto.
- Se ci si tuffa a **velocità molto elevata** (es. cadendo da un’imbarcazione in movimento a 70 km/h), l’acqua non ha tempo di adattarsi e si comporta come una superficie rigida, causando un impatto violento, simile a quello contro un solido.
#### Influenza di temperatura e velocità
![[image-577.png]]
Anche una sollecitazione semplice, come una forza uniassiale (ad esempio una trazione), dipende da due fattori fondamentali:
- **La temperatura**: influisce sulla capacità delle molecole del materiale di adattarsi alla deformazione.
- **La velocità di applicazione della sollecitazione**: più rapidamente viene applicato lo sforzo, più il materiale tenderà a rispondere in modo "rigido".
##### Cosa succede durante un test meccanico
Quando una macchina, come l’Instron, applica una forza al materiale e ne misura la deformazione, l'operatore può **controllare la velocità di applicazione della forza**. Cambiando questo parametro o variando la temperatura a cui si esegue il test, si osservano differenze significative nelle proprietà meccaniche del materiale.
#### Variazione del modulo di Young con la temperatura
Guardando il grafico del **modulo di Young** $E$ in funzione della temperatura:
- All’aumentare della **temperatura**, il modulo di Young **diminuisce**.
- Questo accade perché le molecole del materiale acquistano **energia cinetica** e diventano più mobili, riuscendo ad adattarsi meglio alla sollecitazione meccanica.
- Di conseguenza, il materiale risponde come se fosse **meno rigido**.
Quindi, a temperatura alta il materiale è più morbido e meno rigido, mentre, a temperatura bassa, il materiale diventa più rigido e resistente alla deformazione
#### Effetto della velocità di sollecitazione
Se consideriamo ora la **velocità di deformazione** a temperatura costante:
- Aumentando la **velocità di applicazione dello sforzo**, il materiale risponde come se fosse più rigido, perché le molecole **non hanno il tempo di riassestarsi** per adattarsi alla sollecitazione.
In pratica:
- **Alta velocità di deformazione** → aumento di:
    - **Modulo di Young**
    - **Sforzo massimo di trazione**
    - **Sforzo a rottura**
- **Bassa velocità di deformazione** → il materiale ha più tempo per deformarsi, risultando **più duttile e meno resistente**.
#### Interazione tra temperatura e velocità
Questi due fattori non agiscono indipendentemente:
- A **temperature elevate**, l’effetto della velocità di sollecitazione si fa ancora più marcato.
- Infatti, la **pendenza delle curve** (ad esempio la variazione dello sforzo massimo o del modulo di Young con la velocità di deformazione) **aumenta** all’aumentare della temperatura.
##### Cosa significa
- **A temperatura alta**: le proprietà meccaniche del materiale **variano più rapidamente** con la velocità di sollecitazione.
- **A temperatura bassa**: la variazione dei parametri meccanici con la velocità è meno accentuata.
#### Spiegazione molecolare
![[image-578.png]]
Dal punto di vista molecolare:
- A **temperature più alte**, le molecole sono più mobili e riescono a **riorganizzarsi** meglio durante la deformazione.
- Se la **velocità di sollecitazione** è molto alta, le molecole non hanno tempo di muoversi, e il materiale risponde come un **solido rigido**.
- Se la velocità è **bassa**, le molecole riescono a "seguire" la sollecitazione adattandosi, rendendo il materiale **più duttile**.
##### Applicazione ai polimeri
Questo comportamento è particolarmente evidente nei **polimeri**, dove:
- Aumento della **velocità di deformazione** → aumento del modulo di Young, dello sforzo massimo e dello sforzo di rottura.
- Aumento della **temperatura** → diminuzione generale dei parametri meccanici, ma **aumento della deformazione massima** (il materiale si allunga di più prima di rompersi).
Nel caso dei polimeri, a temperature più alte le **catene polimeriche scorrono meglio le une rispetto alle altre**, favorendo una maggiore deformazione prima della rottura.
In sintesi:
- **Alta temperatura** + **bassa velocità di deformazione** → materiale più duttile e meno rigido.
- **Bassa temperatura** + **alta velocità di deformazione** → materiale più rigido e fragile.
## Curva sforzo-deformazione: sforzo ingegneristico e sforzo reale
Quando si analizza la curva di risposta di un materiale sottoposto a una **sollecitazione meccanica uniassiale**, si osserva che il materiale passa attraverso un punto di massimo sforzo, che abbiamo chiamato **sforzo di trazione massimo**.  
Questa curva, comunemente rappresentata come **concava verso il basso** dopo il massimo, è ciò che viene tracciato nei diagrammi di **sforzo e deformazione ingegneristica**.
### Cosa significa ingegneristico
- **Sforzo ingegneristico**: il rapporto tra la forza applicata e l’area iniziale della sezione trasversale del provino.
- **Deformazione ingegneristica**: il rapporto tra l’allungamento e la lunghezza iniziale del campione.
### Limite del metodo ingegneristico
Questo tipo di rappresentazione presenta un **artefatto**:
- Quando si raggiunge il massimo sforzo ingegneristico (sforzo di trazione), il materiale inizia a **strozzarsi** (si forma il collo).
- La **sezione trasversale reale** del provino diminuisce sensibilmente, ma nei calcoli ingegneristici si continua a riferirsi all’area iniziale.
#### Cosa accade in realtà
Se si **calcolasse lo sforzo reale** rapportando la forza all’**area istantanea** della sezione trasversale (che diminuisce durante il collo), la curva **non avrebbe un massimo**, ma continuerebbe a crescere fino alla rottura del materiale.
In altre parole:
- La **curva sforzo reale vs deformazione reale** mostra un andamento **monotono crescente**.
- Il massimo nella curva ingegneristica è solo un **effetto della convenzione di calcolo**.
### Come determinare lo sforzo reale
Per calcolare lo **sforzo reale** bisogna:
- Misurare l’**area reale** della sezione trasversale del campione durante il test (es. subito prima della rottura, quando il provino si spezza).
- Rapportare la forza istantanea a quest’area attuale. $$\sigma_{reale} = \frac F {A_{\text{corrente}}}$$
### Deformazione reale e relazioni logaritmiche
Anche la **deformazione reale** differisce da quella ingegneristica:
- La deformazione reale si calcola come **logaritmo** del rapporto tra la lunghezza istantanea e la lunghezza iniziale del campione: $$\epsilon_{reale} = \ln(\frac{L_{\text{corrente}}}{L_{0}})$$
- Per **deformazioni inferiori al 20%**, la deformazione reale e quella ingegneristica sono praticamente **sovrapponibili**.
- Per deformazioni più grandi, occorre adottare la **formula logaritmica** per una stima più precisa.
#### Relazione tra lunghezza e area della sezione
Nel processo di deformazione, anche se la **sezione trasversale diminuisce**, la **quantità di materiale rimane costante**.  
Di conseguenza: $$A_{\text{corrente}} \cdot L_{\text{corrente}} = A_{0} \cdot L_{0}$$cioè, il **volume del campione** rimane invariato (ipotesi di incomprimibilità nei materiali metallici e polimerici).
Da questa relazione si può dedurre:
- Conoscendo l’**area corrente** si può ricavare la **lunghezza reale** del campione o viceversa.
##### Verso un'analisi più completa
A questo punto abbiamo visto come:
- **Sforzo reale e deformazione reale** siano più precisi e utili per rappresentare accuratamente la risposta del materiale, soprattutto oltre lo snervamento.
- L'approccio ingegneristico sia comunque pratico e largamente utilizzato nelle fasi iniziali della deformazione.
##### Considerazioni applicative: caso delle protesi
Nella pratica, un materiale (es. una protesi) **non subisce un solo ciclo di carico**, ma viene sottoposto a **sollecitazioni cicliche** (carichi ripetuti):
- Anche sforzi **inferiori al limite di rottura** possono, se applicati ciclicamente, portare il materiale alla **fatica** e quindi alla rottura prematura.
### Rottura a sforzi inferiori: la fatica
Un materiale può rompersi anche sotto **valori di sforzo inferiori** rispetto a quelli individuati dalla curva sforzo-deformazione ricavata da un test statico. Questo accade quando il materiale è sottoposto a **sollecitazioni cicliche**.
Per studiare questo fenomeno si utilizzano i cosiddetti **diagrammi sforzo-N (fatica)**:
- Viene tracciato lo **sforzo massimo sopportabile** dal campione in funzione del **numero di cicli** a cui è sottoposto.
- Si osserva che, all’aumentare del numero di cicli, lo sforzo necessario per causare la rottura **diminuisce progressivamente**.
> In sintesi: più un materiale è sollecitato ciclicamente, più si indebolisce, rompendosi a sforzi più bassi rispetto a quelli di rottura istantanea.
### Normalizzazione dei test
Questi test vengono eseguiti secondo **standard internazionali**, per evitare variazioni dovute a procedure diverse.
- Anche il **pretrattamento del campione** (es. lavorazioni o trattamenti termici) influenza la risposta alla fatica, soprattutto nei **metalli**.
La **"storia" del materiale** influisce quindi sulle sue proprietà meccaniche:
- Come è stato lavorato;
- Se è stato sottoposto a fluidi o a specifiche condizioni ambientali;
- Se ha subito carichi residui o lavorazioni precedenti.
### Rottura statica e difetti
Un altro fenomeno critico è la **rottura statica** localizzata, che si verifica in presenza di **imperfezioni** o **difetti** nel materiale:
- Le imperfezioni creano delle **concentrazioni di sforzo** localizzate;
- Anche se lo sforzo medio globale è inferiore al limite di rottura, localmente può superare la soglia critica e innescare una **cricca**;
- La cricca si può poi propagare causando la **frattura macroscopica** del componente.
#### Test di impatto: energia assorbita e duretta
Per valutare l’**energia assorbita** da un materiale senza fratturarsi si utilizza il **test di impatto**:
- Si crea una **tacca controllata** sul campione;
- Si applica un carico tramite un **pendolo o peso standardizzato**, che colpisce il campione con una velocità nota;
- Si misura l’energia necessaria a fratturare o deformare il materiale.
##### Applicazioni pratica
- Nei **caschi**, ad esempio, si utilizza una punta conica fatta cadere da una certa altezza per verificare:
    - **L’energia assorbita** dal materiale prima della rottura;
    - **La profondità della penetrazione** della punta (relativa alla durezza).
#### La durezza: diverse scale e definizioni
La **durezza** misura la capacità del materiale di resistere alla **penetrazione** di un corpo più duro. Tuttavia, non esiste un’unica definizione standard:
- Esistono **diverse scale di durezza** (Brinell, Rockwell, Vickers, Shore, ecc.).
- Ogni scala impiega **diversi metodi** (forma del penetratore, carico applicato, geometria della punta, ecc.).
##### Nota importante
- Le conversioni tra una scala e l’altra sono **approssimative**, poiché la metodologia di misura influisce sul risultato.
- È quindi preferibile **mantenere la stessa scala di riferimento** quando si confrontano valori di durezza tra materiali diversi.