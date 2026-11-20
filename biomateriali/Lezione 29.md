# Contesto del problema: interazione ospite-biomateriale
Il punto di partenza nella comprensione delle interazioni tra l’organismo ospite e un biomateriale o un impianto è definire con chiarezza l’obiettivo.
Idealmente, si cerca di fornire criteri oggettivi e univoci per la selezione dei biomateriali. Tuttavia, nella pratica, chi si occupa degli aspetti applicativi — come voi futuri professionisti — si concentra soprattutto sugli **effetti collaterali** derivanti da tali interazioni.
Questo accade perché l’inserimento di un biomateriale nell’organismo è assimilabile a una ferita o un trauma. L’organismo riconosce l’impianto come un elemento estraneo. In una ferita tradizionale, rimosso l’agente lesivo (come un'arma), si attivano i normali processi di guarigione. Ma nel caso di un impianto, **il “danno” resta permanente**, poiché il biomateriale non viene rimosso.
Questa permanenza introduce reazioni biologiche **peculiari**, che non si verificano nel normale processo di guarigione.
## Riconoscimento da parte del sistema immunitario
Perché si verificano questi effetti collaterali? Se un biomateriale mantenesse inalterate le sue proprietà superficiali e funzionali, **non verrebbe riconosciuto come un pericolo** dal sistema immunitario.
Il nostro organismo, infatti, è addestrato a identificare come minacce solo entità (come virus e batteri) che espongono sulla loro superficie determinati **gruppi funzionali**. Questi segnali vengono intercettati e aggrediti dai componenti cellulari e umorali del sistema di difesa.
Al contrario, **i biomateriali non presentano tali segnali**. Tuttavia, ciò non li rende invisibili. Il primo passo che innesca la risposta immunitaria è l’**adsorbimento proteico**, un processo che trasforma la superficie del biomateriale in qualcosa di biologicamente attivo.
### Adsorbimento delle proteine: innesco della risposta biologica
Il processo di **adsorbimento delle proteine** è fondamentale per comprendere la biocompatibilità. È stato affrontato in dettaglio in una precedente lezione. A differenza delle piccole molecole, una proteina **non rimane invariata** dopo essere stata adsorbita: cambia struttura e funzione.
Il primo evento chiave è determinato da un **gradiente di concentrazione**. Le proteine presenti nei fluidi corporei (come il sangue) sono spinte verso la superficie del biomateriale attraverso un meccanismo **diffusivo**.
Matematicamente, la quantità di proteina adsorbita nel tempo può essere rappresentata con una curva che cresce inizialmente in modo approssimativamente lineare: $$Q(t) \propto \sqrt{ t }$$Dove $Q(t)$ è la quantità adsorbita al tempo t, seguendo una diffusione semplice.
Con il tempo, la concentrazione alla superficie **raggiunge un picco e poi diminuisce**. Questo fenomeno è dovuto a due fattori:
1. Le proteine hanno comportamenti strutturali e funzionali diversi;
2. Nei fluidi biologici **non è presente una sola proteina**, ma un insieme eterogeneo, ognuna con affinità differente per la superficie.
### Competizione proteica: l'effetto Vroman
La sostituzione progressiva delle proteine adsorbite è conosciuta come **effetto Vroman**. Le prime proteine ad arrivare sulla superficie del biomateriale sono quelle a **maggiore concentrazione** e **mobilità** (come l’albumina), ma con **minor affinità** per il substrato. Queste vengono poi sostituite da proteine a **maggiore affinità** ma **minore mobilità** (come la fibronectina o la fibrinogena).
In altre parole, si ha una **competizione dinamica**: $$P_{1}^{\text{iniziale}} \rightarrow P_{2}^{\text{più affine}}$$Dove:
- $P_{1}$: proteine a bassa affinità ma alta mobilità
- $P_{2}$: proteine a maggiore affinità ma bassa mobilità
Questo meccanismo è cruciale, perché sono **le proteine finali** adsorbite che determinano l’attivazione di cellule come i macrofagi, innescando una reazione infiammatoria o una risposta di tipo fibrotico.
Comprendere l’adsorbimento delle proteine e l’effetto Vroman è essenziale per progettare biomateriali più efficaci e realmente biocompatibili. Questo tipo di conoscenza permette di prevedere le reazioni dell’organismo, ridurre gli effetti collaterali, e **ottimizzare la performance dei dispositivi impiantabili**.
Scegliere il biomateriale adatto, dunque, non è una questione puramente meccanica o strutturale, ma richiede una **valutazione molecolare profonda** del contesto in cui verrà utilizzato.
### Diversità strutturale delle proteine: premessa fondamentale
Le proteine che incontriamo nei sistemi biologici sono estremamente varie, come già osservato nelle numerose tabelle che avete studiato. Esse differiscono significativamente in termini di **peso molecolare**, che può variare da circa 10^4 (ovvero 10k Dalton) fino a valori prossimi al milione. Questa ampia gamma indica una notevole variabilità strutturale e funzionale.
Un’altra proprietà importante che differenzia le proteine è il **punto isoelettrico** (pI). Questo rappresenta il valore di pH al quale la proteina ha **carica netta nulla**. A valori di pH differenti rispetto al pI, la proteina acquisisce una **carica netta positiva o negativa**, a seconda della natura dei gruppi ionizzabili esposti. Questo aspetto è cruciale perché la **carica netta** influenza fortemente la capacità della proteina di interagire con una superficie.
### Conformazione e struttura: chiavi della funzione
Le proteine si distinguono anche per **forma e struttura tridimensionale**. Alcune si presentano in forma allungata o fusiforme, altre invece hanno configurazioni globulari, più compatte e sferiche. Questo aspetto è collegato alla **conformazione** della proteina, la quale si articola su tre livelli:
1. **Struttura primaria**: è la **sequenza lineare di amminoacidi**. Cambiando questa sequenza, si alterano anche i **gruppi funzionali** presenti lungo la catena polipeptidica, influenzando così le interazioni con l’ambiente.
2. **Struttura secondaria**: comprende elementi regolari come **alfa-eliche** e **foglietti beta**. Il numero e la disposizione di queste strutture influiscono sulla forma complessiva della molecola.
3. **Struttura terziaria**: rappresenta l'organizzazione tridimensionale complessiva, determinata dall’interazione tra le catene laterali degli amminoacidi. Qui entrano in gioco forze e legami come:
    - **Ponti a idrogeno**
    - **Forze di Van der Waals**
    - **Interazioni dipolo-dipolo**
    - **Interazioni idrofobiche**
    - **Forze elettrostatiche**
I **legami covalenti** rimangono invece confinati allo scheletro della catena principale. Variando il numero e la forza di questi legami deboli si modifica la **stabilità conformazionale** della proteina, ovvero la sua capacità di mantenere la forma funzionale anche in condizioni ambientali variabili.
#### Adsorbimento proteico: prime fasi dell'interazione con la superficie
Quando una soluzione contenente diverse proteine viene posta a contatto con una superficie, queste iniziano a migrare verso quest’ultima per effetto del **gradiente di concentrazione**. Il trasporto avviene per **diffusione**, e le prime proteine a raggiungere la superficie sono generalmente:
- Quelle con **concentrazione iniziale più elevata**
- Quelle con **peso molecolare minore**, poiché il loro **coefficiente di diffusione** è maggiore
Una volta raggiunta la superficie, queste proteine iniziano a **interagire debolmente** con il materiale, stabilendo legami non covalenti. La **forza complessiva di adsorbimento** dipende da: $$F_{\text{legame}} \propto N_{\text{legami deboli}} \propto M_{w}$$Dove $M_{w}$ è il peso molecolare della proteina, che condiziona la superficie disponibile per il legami. 
#### Ricerca di minima energia: adattamento conformazionale
Una volta adsorbite, le proteine non rimangono passive. Se la superficie è libera (non occupata da altre proteine), esse tendono a **riposizionarsi** per **massimizzare i legami** con il substrato. Questo comporta un **rimodellamento conformazionale**, con fenomeni di **srotolamento** e **distensione**. La proteina si “spancia”, cioè si adagia sulla superficie nella configurazione che le permette di instaurare **il massimo numero di interazioni deboli**, raggiungendo così una **condizione di energia minima**.
Questa riorganizzazione può modificare radicalmente la conformazione terziaria originaria della proteina, rendendola più o meno riconoscibile da parte del sistema immunitario. È proprio questo cambiamento che spesso trasforma una proteina innocua in un **segnale biologico attivo**, in grado di attivare una risposta immunitaria.
In sintesi, la capacità di una proteina di interagire con un biomateriale dipende da un insieme di fattori strettamente interconnessi:
- Peso molecolare
- Carica netta (dipendente dal pH e dal punto isoelettrico)
- Conformazione tridimensionale
- Presenza e natura dei legami deboli con la superficie
Tutti questi elementi devono essere considerati attentamente nella progettazione di **materiali biocompatibili**, perché condizionano il tipo e l’intensità della risposta biologica. Comprendere questi meccanismi molecolari rappresenta un passo essenziale per migliorare la qualità e la sicurezza degli impianti e dispositivi medici.
#### Adsorbimento in superficie parzialmente occupata: adattamento delle proteine
Quando una proteina raggiunge una superficie **già parzialmente ricoperta** da altre proteine adsorbite, essa **non può semplicemente adagiarsi liberamente**. In questi casi, si verifica un **ri-orientamento conformazionale**: la proteina ruota e si adatta alla geometria e allo spazio disponibile, cercando comunque di instaurare il maggior numero possibile di legami con la superficie.
Ad esempio, una proteina dalla forma allungata tenderà a posizionare la **parte più stretta** verso la superficie, in modo da ridurre l’energia libera del sistema e **ottimizzare l’interazione**.
#### Sostituzione delle proteine adsorbite: meccanismi competitivi
Le proteine che arrivano successivamente possono anche **sostituire** quelle già presenti sulla superficie. La possibilità che ciò avvenga dipende da **tre fattori principali**:
1. **Tempistica cinetica**: le proteine già adsorbite potrebbero trovarsi in una fase iniziale di interazione, durante la quale sono ancora in via di **rilassamento conformazionale**. In questo lasso di tempo, una nuova proteina può inserirsi e **sostituire** la precedente.
2. **Affinità di legame**: una proteina con **maggiore affinità** per la superficie ha una maggiore probabilità di sostituire quelle a minore affinità. Questa affinità dipende dalla **complementarità chimico-fisica** tra i domini funzionali della proteina e la superficie del materiale.
3. **Flessibilità conformazionale**: la capacità di una proteina di modificare la propria struttura (fenomeno di **unfolding**) influisce notevolmente sulla sua **propensione ad aderire**. Una proteina **più instabile** dal punto di vista conformazionale sarà più propensa a srotolarsi per esporre i propri **domini idrofobici** o carichi, ottimizzando così l’interazione con la superficie.
#### Affinità superficie proteina: fattori determinanti
L’**affinità** tra proteina e superficie non è una proprietà univoca ma piuttosto un insieme di caratteristiche strutturali e chimiche. Essa dipende dalla **presenza di domini funzionali** compatibili:
- Se la proteina presenta **cariche positive**, cercherà superfici con **cariche negative**.
- Se possiede **domini idrofobici**, sarà attratta da superfici a loro volta **idrofobiche**.
In ambiente acquoso, una **proteina globulare** tenderà a esporre esternamente i **domini idrofilici** e a nascondere quelli **idrofobici**. Tuttavia, se questa proteina entra in contatto con una superficie idrofobica, sarà costretta a **rimodellarsi** per **esporre i suoi domini idrofobici** verso l’interfaccia, compromettendo la sua struttura terziaria originaria.
La facilità con cui ciò avviene dipende dalla **stabilità conformazionale**, che a sua volta è legata al numero e alla forza dei legami interni (idrogeno, Van der Waals, elettrostatici). Maggiore è la stabilità, **minore sarà la tendenza a srotolarsi**.
#### Competizione e variazione della funzionalità
Il comportamento competitivo tra proteine è influenzato da:
- **Proprietà della superficie** del biomateriale
- **Proprietà strutturali e chimiche** delle proteine
- **Concentrazione relativa** delle proteine in soluzione
Durante l’adsorbimento, una proteina può **perdere la propria funzionalità originaria**, semplicemente perché la sua conformazione è cambiata. Ma in alcuni casi, questa **perdita non è neutra**: la proteina può **acquisire una nuova attività** biologica.
Un esempio significativo è il **fattore XII** del sistema del complemento. In condizioni normali è presente in forma inattiva; tuttavia, se adsorbito su una superficie **carica negativamente**, esso può **cambiare conformazione** e attivarsi in **fattore XIIA**, innescando la cascata della **coagulazione**.
Questo fenomeno dimostra che le variazioni conformazionali non sono semplicemente teoriche, ma possono avere **importanti conseguenze funzionali e patologiche**.
## Interazioni cellula biomateriale: ruolo dello strato proteico
Oltre agli effetti sul funzionamento delle proteine, è importante considerare che **lo strato proteico adsorbito** rappresenta la **prima interfaccia** tra il biomateriale e l’organismo.
Questo strato viene **riconosciuto** dalle cellule del sistema immunitario e può **modulare le loro funzioni**. Le proprietà dello strato adsorbito (a loro volta influenzate dalle proprietà del biomateriale) possono alterare
- **Sopravvivenza cellulare**
- **Vitalità**
- **Migrazione**
- **Proliferazione**
- **Differenziamento**
- In casi estremi: **necrosi** o **apoptosi**
### Complessità dell'interazione biomateriale-organismo
Una volta esposto a fluidi biologici contenenti proteine, il biomateriale inizia a **interagire sia con le proteine che con le cellule**. Tuttavia, questa interazione **non è uniforme**, ma **dipende dalla specificità** delle cellule e delle proteine coinvolte.
Le **risposte immunitarie attivate** possono essere **multiple e simultanee**, e **interagire tra loro** in maniera complessa e sinergica. Questo rende molto difficile interpretare in modo univoco ciò che accade sulla superficie del biomateriale.
### Tre fattori chiave degli effetti collaterali
Alla luce di quanto discusso, gli **effetti collaterali associati all’impianto di biomateriali** possono essere ricondotti a **tre meccanismi principali**:
1. **Adsorbimento proteico**: la base di tutte le successive interazioni biologiche.
2. **Interazioni con le cellule**: mediate dallo strato proteico.
3. **Attivazione e modulazione dei sistemi di difesa**: immunitario, infiammatorio, coagulativo.
Questa sintesi — che rappresenta l’insieme dei concetti trattati fino a questo punto — è essenziale per comprendere la complessità dell’interazione tra biomateriali e organismo.
#### Fattori che influenzano l'adsorbimento delle proteine
L’adsorbimento delle proteine su una superficie di biomateriale dipende principalmente da due classi di fattori:
1. **Proprietà della proteina**
2. **Proprietà della superficie**
##### Proprietà della proteina
Le caratteristiche principali delle proteine che influenzano il processo di adsorbimento includono:
- **Dimensioni molecolari**
- **Peso molecolare ($M_{w}$​)**
- **Carica netta**, che dipende dal pH rispetto al punto isoelettrico
- **Stabilità conformazionale**
- **Capacità di srotolarsi (unfolding)**
- **Conformazione terziaria**, che determina l’organizzazione tridimensionale dei domini funzionali
##### Proprietà della superficie
Le superfici dei biomateriali si distinguono per:
- **Durezza o morbidezza**
- **Distribuzione e tipo di domini funzionali (cariche, gruppi idrofobici)**
- **Potenziale di superficie**
- **Idrofobicità o idrofilicità**
Questi elementi determinano quanto e come le proteine si adsorbono, con quali legami deboli (elettrostatici, idrofobici, Van der Waals) e quanto stabile sarà l’interazione.
#### Adesione cellule e ruolo dell'idrofobicità
Uno dei temi centrali trattati nel contesto dell'interazione tra biomateriale e organismo è il **ruolo dell'idrofobicità** della superficie.
In generale:
- Le **superfici idrofobiche** tendono ad assorbire **maggiori quantità di proteine** e a **stabilizzarne** la conformazione.
- Tuttavia, questo non implica automaticamente una minore attivazione del sistema immunitario.
È stato osservato, infatti, che superfici **idrofiliche**, pur adsorbendo quantità minori di proteine, possono causare **importanti modificazioni conformazionali** in alcune proteine chiave, attivando in modo selettivo il **sistema immunitario**.
##### Caso dell'albumina: adsorbimento protettivo
Un esempio particolarmente interessante riguarda l’**albumina**, che, quando pre-adsorbita su alcune superfici, può **schermare il biomateriale** dall’attivazione del sistema di difesa. In questo caso, il legame stabile tra superficie e albumina impedisce l’adsorbimento di altre proteine potenzialmente immunogeniche, **riducendo la risposta infiammatoria**.
#### Biocompatibilità e inerzia del materiale: concetto contestuale
Storicamente, un materiale biocompatibile veniva considerato tale se era **inerte**, cioè se non induceva alcuna interazione con cellule o proteine. Questo concetto è ancora valido in alcuni casi:
- **Materiali a contatto col sangue**, dove l’obiettivo è **impedire l’attivazione piastrinica**.  
    Le piastrine, una volta attivate, possono scatenare la cascata della **coagulazione**.
Questo può portare a **trombosi** e, nei casi più gravi, **mettere a rischio la vita del paziente**. In tali scenari, è preferibile un materiale **totalmente inerte**, magari **rivestito** con sostanze che impediscano l’adesione proteica o cellulare.
##### Biomateriali in medicina rigenerativa: paradigma opposto
In ambiti come la **medicina rigenerativa**, si cerca l’effetto opposto. L’obiettivo è promuovere:
- **Adsorbimento selettivo** di proteine che favoriscano l’adesione cellulare
- **Conformazioni funzionali** che guidino:
    - L’organizzazione cellulare
    - Il **differenziamento**
    - La **sintesi di componenti extracellulari**
Tutto questo mira a replicare un **ambiente tessutale fisiologico**, in cui le cellule trovano segnali guida per ricostruire il tessuto danneggiato.
#### Interazioni tra i sistemi di difesa dell'organismo
Le **interazioni tra proteine, cellule e sistema immunitario** sono complesse. Un esempio classico è il **sistema del complemento**, che può essere attivato da superfici artificiali, anche solo in presenza di cariche elettriche.
Un caso specifico riguarda l’attivazione del **fattore XII**, che in forma inattiva (XII) può diventare attivo (XIIA) al contatto con una superficie negativamente carica, innescando la **cascata della coagulazione**.
#### Risposta infiammatoria e cellule coinvolte
Dopo l’esposizione a un biomateriale, le **prime cellule** ad attivarsi nella risposta immunitaria sono:
- **Monociti**
- **Neutrofili**
- **Macrofagi**
Questi leucociti sono coinvolti nella **fase acuta dell'infiammazione**, durante la quale il corpo tenta di isolare, distruggere o adattarsi alla presenza del biomateriale. A seconda del tipo di risposta (pro-infiammatoria o rigenerativa), il destino del dispositivo impiantato può cambiare radicalmente.
### Tre meccanismi chiave degli effetti collaterali
Riassumendo, i principali meccanismi alla base degli effetti collaterali dei biomateriali sono:
1. **Adsorbimento delle proteine**: modificazioni conformazionali e funzionali
2. **Interazioni con le cellule**: adesione, proliferazione, migrazione, differenziamento
3. **Interazione tra sistemi di difesa**: infiammazione, coagulazione, attivazione del complemento
Comprendere queste dinamiche è fondamentale per progettare biomateriali efficaci, sicuri e funzionali nel contesto clinico desiderato.
#### Attivazione dei sistemi di difesa innata: ruolo dei macrofagi
I **macrofagi**, oltre a svolgere una funzione fagocitaria, rappresentano una componente chiave del sistema immunitario **innato**. Queste cellule rilasciano **citochine** e **mediatori umorali** che:
- Stimolano il sistema del complemento
- Attivano a loro volta altre risposte immunitarie e infiammatorie
La relazione tra **macrofagi** e **complemento** è **bidirezionale**: ciascuno può attivare l’altro, amplificando la risposta dell’organismo. Questa interazione complessa mostra la stretta connessione tra il **sistema immunitario innato** e le **altre difese molecolari**, come i sistemi della **coagulazione** e dell’**infiammazione**.
### Interconnessione tra sistema immunitario e coagulazione
Le **citochine** rilasciate durante le prime fasi della risposta immunitaria possono influenzare direttamente il sistema coagulativo. In particolare, esse possono:
- Indurre la produzione di **tissue factor (TF)**, o **fattore tessutale**
- Attivare la **via estrinseca della coagulazione**
Questo significa che l’infiammazione locale generata da un biomateriale può indurre una **cascata coagulativa**, il che rappresenta un rischio importante nei dispositivi impiantati, soprattutto in contatto diretto con il sangue.
### Complessità delle interazioni cellule-biomateriali
Una delle difficoltà fondamentali nello studio dell’interazione tra biomateriali e organismi viventi risiede nella **complessità dei fenomeni coinvolti**. Non esiste una **regola generale** che possa prevedere con certezza il comportamento di una superficie, perché:
- Non conosciamo in dettaglio la struttura delle superfici a **livello molecolare o nanometrico**
- Non possiamo prevedere con precisione come **una proteina si srotolerà** sulla superficie
- La **conformazione dinamica** della proteina varia da una situazione all’altra
La medicina moderna, che si basa su **evidenze sperimentali**, spesso si trova costretta a **dedurre generalizzazioni da comportamenti locali** e altamente variabili.
#### Limiti delle evidenze: idrofilicità e risposta 
Un’ipotesi comunemente accettata è che le **superfici idrofiliche favoriscano una maggiore adesione cellulare**. Tuttavia, questo è solo parzialmente vero: la **risposta cellulare** dipende da una moltitudine di fattori, tra cui:
- **Tipo cellulare** coinvolto
- **Composizione chimica** della superficie
- **Distribuzione delle cariche**
- **Eterogeneità superficiale** a livello nanometrico
Le cellule non rispondono a parametri macro o microstrutturali, ma a **dettagli su scala nanometrica**, che spesso sfuggono alla nostra capacità di misurazione e caratterizzazione.
#### Complessità dello stato proteico adsorbito
Anche lo **strato proteico adsorbito**, che funge da **interfaccia tra biomateriale e cellule**, è altamente variabile. La **stessa proteina** può indurre **risposte diverse** a seconda del tipo cellulare e della conformazione assunta a seguito dell’adsorbimento.
Questo significa che:
- Una **stessa superficie** può influenzare in modo differente il **differenziamento cellulare**
- Le **cariche negative** sulla superficie possono giocare un ruolo chiave nell’**attivazione del sistema coagulativo**
Questi effetti sono il risultato di processi **non lineari** e **multifattoriali**, e rappresentano una sfida per la previsione del comportamento del materiale nel corpo umano.
#### Effetti collaterali: fenomeno integrale spazio-temporale
Quando parliamo di **effetti collaterali** associati all’impianto di biomateriali, ci riferiamo all’**insieme di fenomeni che si manifestano nel tempo e nello spazio**. Tuttavia, non tutti i fattori che influenzano questi fenomeni ci sono noti.
Questo rende necessaria una valutazione **integrata e sperimentale**, basata sull’osservazione diretta del comportamento del biomateriale nell’organismo.
#### Proprietà critiche dei biomateriali: superfici estraibili
Nella lezione precedente, si è discusso delle proprietà dei biomateriali che influenzano la risposta dell’organismo. Tali proprietà sono principalmente **superficiali**, a meno che il materiale non rilasci **sostanze solubili** nel tempo, note come:
- **Esponenti** o **estraibili** (in inglese: _elutable_ o _leachable_)
Queste sostanze possono influenzare fortemente la **biocompatibilità**, in particolare se rilasciano agenti tossici, infiammatori o immunogenici.
## Tipologie di danni indotti: classificazione
Il danno provocato da un biomateriale può essere classificato in almeno **sette categorie**, ognuna delle quali rappresenta un **effetto integrato** nel tempo e nello spazio. Tali effetti possono coinvolgere:
1. Infiammazione locale
2. Attivazione sistemica
3. Reazione immunitaria
4. Trombosi o coagulazione
5. Tossicità cellulare
6. Alterazioni del metabolismo tissutale
7. Interferenza con la rigenerazione tissutale
### Risposte sistemiche e locali: extravascolari
Nel caso di **impianti extravascolari**, abbiamo analizzato le risposte che si possono suddividere in:
- **Risposta locale**: limitata al sito di impianto, include infiammazione, necrosi, fibrosi, ecc.
- **Risposta sistemica**: coinvolge l’intero organismo, come febbre, attivazione immunitaria generale o complicazioni coagulative
I testi di riferimento — come i manuali specifici per classi di biomateriali — offrono dettagli più approfonditi su queste risposte e permettono una **valutazione personalizzata** in base al tipo di materiale impiantato.
#### Effetti dell'impianto intravascolare: attivazione del sistema coagulativo
Riprendendo il discorso, ci eravamo concentrati sugli effetti dell’impianto **intravascolare** sull’organismo ospite. In questo contesto, abbiamo analizzato **gli eventi che possono innescare la coagulazione** sanguigna e collegato tali meccanismi a ciò che si osserva clinicamente.
Due sono le vie principali di attivazione del sistema coagulativo:
1. **Via intrinseca** (o da contatto)
2. **Via estrinseca** (mediata da trauma tissutale)
Entrambe le vie convergono verso un **cammino comune** che conduce all’attivazione della **protrombina** in **trombina**, un enzima chiave che catalizza la conversione del **fibrinogeno** in **fibrina**.
La sequenza può essere sintetizzata così: $$\begin{align}
\text{Protrombina} \xrightarrow{\text{attivazione}} \text{Trombina}
\end{align}$$$$\text{Trombina  + Fibrinogeno } \rightarrow \text{Fibrina (monomeri)} \xrightarrow{\text{polimerizzazione}}\text{Reticolo di fibrina}$$Inizialmente, i **monomeri di fibrina** formano un reticolo instabile, mantenuto da legami deboli che trattengono le **piastrine**. Questa struttura è detta **coagulo primario** o _platelet plug_. Successivamente, la trombina catalizza la **polimerizzazione** definitiva dei monomeri in una **rete tridimensionale stabile**, bloccando il sanguinamento.
#### Coagulazione inappropriata indotta da biomateriale
Il problema nasce quando questo meccanismo fisiologico di difesa viene **indotto artificialmente** da un biomateriale impiantato, con l’intenzione di ottenere un effetto terapeutico. In questi casi, il sistema può essere **attivato in modo anomalo**, producendo effetti **controproducenti**:
- **Formazione di trombi locali** a contatto con il biomateriale
- **Rilascio di coaguli nel flusso sanguigno**, con possibile **occlusione di capillari**, soprattutto in **organi vitali** come il cervello
#### Proprietà superficiali del biomateriale e coagulazione
Determinati **parametri della superficie** del biomateriale influenzano fortemente l’attivazione del sistema della coagulazione. Tra questi:
##### Rugosità superficiale
La regola empirica è:
> **Maggiore rugosità = maggiore attivazione coagulativa**

Superfici più lisce riducono il rischio di attivazione coagulativa. Per i **metalli**, esistono tecniche di **finitura meccanica** o **trattamenti post-processo** che permettono di ottenere superfici molto lisce. Per i **polimeri**, invece, i trattamenti post-produzione sono più complessi, a causa delle loro **proprietà meccaniche e termiche**.
##### Bagnabilità e angolo di contatto
La **bagnabilità** è un altro fattore critico. Nel corso, essa è stata caratterizzata principalmente tramite l’**angolo di contatto**. Una superficie idrofila ha un **angolo di contatto minore**, mentre una idrofoba presenta un **angolo maggiore**. In realtà, si può caratterizzare la superficie anche tramite:
- **Potenziale Zeta (ζ)**
- **Energia superficiale**
- **Tensione superficiale**
#### Repellenza cellulare e cariche superficiali
Una strategia apparentemente semplice per **evitare l’adesione cellulare** è quella di dotare il biomateriale di **carica negativa**, poiché la maggior parte delle cellule dell’organismo possiede una **carica netta negativa**. L’effetto di repulsione elettrostatica potrebbe teoricamente impedire l’adesione.
Tuttavia, **la realtà è più complessa**. L'efficacia di questa strategia dipende
- Dal **materiale di partenza**
- Dalla **metodologia di misurazione dell’idrofilicità**
- Dalla **composizione del fluido biologico**
#### Biocompatibilità: concetto olistico
Quando si parla di **biocompatibilità in senso ampio**, non ci si riferisce soltanto all’interazione tra superficie e cellule. Essa include anche:
- La risposta immunitaria sistemica
- Il rilascio di sostanze (es. **estraibili**, _leachables_)
- L’interazione tra proteine adsorbite e sistemi biologici
- L’attivazione secondaria di processi patologici
Tutti questi elementi concorrono a determinare se un biomateriale può essere considerato sicuro ed efficace in un determinato **contesto clinico**.
##### Fluidodinamica come fattore determinante nei materiali a contatto col sangue
Un parametro spesso trascurato, ma cruciale per i **biomateriali che entrano in contatto con il sangue**, è la **fluidodinamica**, ovvero il **pattern di flusso del sangue** all’interno di un condotto o dispositivo.
Questo schema di moto determina
- **Forze meccaniche** esercitate sulle cellule sospese nel sangue
- Condizioni locali di **taglio** e **pressione**, che in certi casi possono danneggiare le membrane cellulari
Quando le membrane cellulari vengono **lacerate**, cellule come le **piastrine** rilasciano il loro contenuto (granuli, mediatori), innescando risposte multiple
- **Attivazione del sistema immunitario**
- **Sistema del complemento**
- **Sistema coagulativo**
Tuttavia, **l'effetto acuto più pericoloso** è la **rottura dei globuli rossi**, con conseguente rilascio di **emoglobina libera**. In questa forma, l’emoglobina:
- Non svolge più la funzione di trasporto di ossigeno e anidride carbonica
- Diventa **nefrotossica**, ossia dannosa per i reni
Questo effetto tossico è di particolare rilevanza nella progettazione di dispositivi ematici.
### Verso una visione della biocompatibilità: non solo materiale, ma dispositivo
Fino ad ora abbiamo discusso la **biocompatibilità** come proprietà **intrinseca del materiale**. Tuttavia, l’approccio moderno, promosso anche dalla **FDA (Food and Drug Administration)**, suggerisce una visione più sistemica.
#### Biocompatibilità va valutata considerando:
- Il **biomateriale specifico**
- Il **dispositivo** in cui viene utilizzato
- La **funzione** che deve svolgere
- Le **condizioni operative** a cui sarà sottoposto
Questo approccio restringe il campo d’analisi, ma consente di ottenere una valutazione **più realistica e applicabile**.
#### Dimensione della valutazione: spazio e tempo
Per comprendere realmente la biocompatibilità di un biomateriale, è necessario considerare **due dimensioni fondamentali**:
1. **Spaziale**:
    - **Locale**: effetti al sito di impianto
    - **Sistemico**: effetti sull’intero organismo
2. **Temporale**
    - **Breve termine**: effetti immediati o acuti
    - **Lungo termine**: effetti cronici o tardivi
Questa distinzione è essenziale, ad esempio, nel caso dell’**attivazione del sistema coagulativo** da parte di un dispositivo a contatto con il sangue.
### Dispositivi a contatto ematico: breve vs lungo termine
#### Dispositivi a contatto ematico di breve durata
Storicamente, i dispositivi a breve termine includevano:
- **Cuore-polmone artificiale** (per bypass cardio-polmonari)
- **Dialisi extracorporea**
- **Cateteri e cannule**
Questi dispositivi erano concepiti per un uso **temporaneo**. Tuttavia, negli ultimi 15 anni si è osservato un **cambio di paradigma**: alcuni dispositivi temporanei sono diventati **soluzioni permanenti**, ad esempio:
- **Pazienti in dialisi permanente**
- **Portatori di VAD (Ventricular Assist Device)** a lungo termine
#### Dispositivi a contatto ematico di lungo termine
In questa categoria rientrano:
- **Protesi valvolari**
- **Graft vascolari**
- **Pacemaker**
- **Cuore artificiale totale**
- **Dispositivi per ossigenazione extracorporea cronica**
- **Sistemi di dialisi permanente**
Molti di questi dispositivi sono oggi utilizzati **per anni**, richiedendo una valutazione della biocompatibilità **sostenuta nel tempo**.
In sintesi, l’**effetto di un biomateriale sull’ospite** non può essere compreso pienamente se si guarda solo alle **proprietà intrinseche del materiale**. È necessario integrare:
- **Condizioni operative** (es. tempo di utilizzo, tipo di fluido biologico)
- **Aspetti meccanici e fluidodinamici**
- **Risposte sistemiche dell’organismo**
- **Ruolo del dispositivo nel contesto clinico**
Per progettare dispositivi sicuri ed efficaci, la biocompatibilità deve essere intesa come **una proprietà dinamica**, dipendente dal **tempo, dallo spazio e dall’interazione con il sistema biologico**.
### Attivazione del sistema del complemento: meccanismo comune
Indipendentemente dal tipo di via attraverso cui viene attivato, il **sistema del complemento** segue un **meccanismo convergente**. Esistono tre principali vie di attivazione:
1. **Via classica**
2. **Via alternativa**
3. **Via della lectina (o via della rettiva)**
Tutte e tre convergono su un punto cruciale: **l’attivazione della proteina C3**, attraverso la formazione della **C3 convertasi**, che scinde la molecola C3 in due frammenti: C3a e C3b
- **C3a** rimane in soluzione, agendo come mediatore infiammatorio.
- **C3b** si lega alla **superficie del materiale o dell'agente patogeno**, marcandolo per l’attacco immunitario.
#### Prosecuzione della cascata: attivaizone di C5
Una volta che **C3b** è depositato sulla superficie, esso funge da base per la formazione della **C5 convertasi**, che a sua volta catalizza la scissione di C5:
- **C5a** è rilasciato in circolo e agisce come potente **chemiotattico** e attivatore infiammatorio.
- **C5b** si lega alla superficie e dà inizio alla formazione del **Complesso di Attacco alla Membrana (MAC)**, responsabile della **lisi cellulare**.
### Superfici biomateriali e attivazione del complemento
Quali sono le caratteristiche di un **biomateriale** che possono attivare il sistema del complemento?
I materiali possono simulare, per composizione chimica e proprietà superficiali, **strutture patogene**, come:
- **Capsule batteriche**
- **Pareti cellulari**
- **Peptidoglicani**
Questi componenti presentano **gruppi funzionali** (proteici e zuccherini), spesso riconosciuti come "non-self" dal sistema immunitario.
#### Riconoscimento molecolare
Molte di queste strutture esprimono **gruppi ossidrilici (-OH)** e **gruppi amminici (-NH₂)**, tipici di:
- Zuccheri semplici come il **glucosio**
- Proteine con catene laterali **nucleofile**, che attraggono l’**attacco da parte delle proteine del complemento**
Il gruppo -OH, in particolare, presenta **elettroni non condivisi** sull’ossigeno, rendendo la molecola **nucleofila**, cioè capace di interagire con **centri elettrofili** presenti nelle proteine del complemento.
#### Attivazione cronica del complemento indotta da biomateriali
Il problema maggiore legato ai biomateriali non è tanto **l'attivazione episodica** del complemento, quanto la sua **attivazione costante e prolungata**.
Questa attivazione persistente
- Genera **continui segnali di allarme** (C3a, C5a) → attivazione infiammazione
- Stimola ripetutamente altri **sistemi di difesa** (immunitario, coagulativo, etc.)
- Può indurre **infiammazione cronica** e **danno ai tessuti circostanti**
Il biomateriale, anche se impiantato per correggere una disfunzione, viene **riconosciuto costantemente come una minaccia**, generando un **loop infiammatorio perpetuo**.
#### Complesso di attacco alla membrana: fase finale della cascata
Uno degli effetti più dannosi dell’attivazione del complemento è la **formazione del Complesso di Attacco alla Membrana (MAC)**. Questo complesso si forma attraverso l’assemblaggio sequenziale di proteine (C5b, C6, C7, C8, C9), che creano **pori nella membrana** delle cellule bersaglio:
Il MAC è in grado di **perforare le membrane cellulari**, causando:
- **Lisi cellulare**
- **Distruzione tissutale**
- **Risposta immunitaria amplificata**
Nel caso dei biomateriali, il rischio è che queste reazioni si verifichino **senza una reale minaccia patogena**, ma semplicemente in risposta a **superfici artificiali** che il sistema immunitario interpreta come potenzialmente pericolose.
#### Danno cronico da attacco al complemento
Anche se **un biomateriale non subisce un danno immediato evidente**, come una perforazione diretta da parte del **Complesso di Attacco alla Membrana (MAC)**, può comunque andare incontro a un **logoramento progressivo**.
I **enzimi del complemento**, nel tentativo di distruggere quella che percepiscono come una minaccia, interagiscono con la superficie del materiale, cercando di:
- **Rompere legami chimici**
- **Degradare strutture superficiali**
- **Interferire con l'integrità del materiale** nel lungo periodo
Queste azioni possono, nel tempo, **compromettere la funzionalità del dispositivo**, anche se esso è costituito da materiali apparentemente resistenti come il polietilene.
#### Strategie di mitigazione: rivestimenti funzionali
Una delle strategie proposte per **ridurre l'attivazione del complemento** è l'uso di **rivestimenti superficiali**, ad esempio a base di **fibrinogeno**, che potrebbero:
- Mascherare la superficie del materiale
- Modulare l'interazione con le proteine plasmatiche
Tuttavia, non esistono evidenze scientifiche conclusive sull'efficacia clinica di questi approcci. La ricerca in questo campo è ancora aperta, e mancano **dati statisticamente significativi** a sostegno di un’efficacia terapeutica.
#### Studi clinici: caso delle membrane da dialisi
La comprensione degli effetti del complemento è emersa storicamente da osservazioni cliniche nei **pazienti in dialisi**. In questi pazienti:
- Si riscontrava un **accumulo di C3a e C5a nel sangue**, indicatori di attivazione del complemento.
- Le differenze si evidenziavano **tra membrane di dialisi di diverso tipo**.
##### Confronto tra materiali
- **Membrane in cellulosa rigenerata** (con molti gruppi -OH): inducevano **forte attivazione del complemento**
- **Membrane modificate** (es. sostituzione parziale dei gruppi -OH con acetati o gruppi più idrofobici come D-etil-aminoetil-R): mostravano **minore attivazione**
##### Conseguenze biologiche: leucopenia e infiammazione
L’attivazione acuta del complemento si traduceva in:
- **Leucopenia transitoria** (riduzione dei leucociti nel sangue)
- Intrappolamento temporaneo dei leucociti nella **circolazione polmonare**
- Successivo rilascio nel flusso sistemico
Benché il fenomeno sia reversibile, **l’impatto clinico reale resta incerto**, anche se si ipotizza un contributo all'insorgenza di stati infiammatori cronici.
#### Cachessia e TNF-$\alpha$: implicazioni infiammatorie
Alcuni pazienti in dialisi prolungata sviluppavano **cachesia**, ovvero perdita cronica di peso e debolezza sistemica. Questo stato è stato **associato a livelli elevati di TNF-α (Tumor Necrosis Factor alpha)**, un importante mediatore infiammatorio.
Sebbene non ci siano **correlazioni statistiche definitive** tra il tipo di membrana e lo stato di cachesia, è ragionevole ipotizzare che l’attivazione cronica del sistema immunitario e del complemento contribuisca a uno **stato infiammatorio sistemico persistente**.
#### Dismissione delle membrane cellulosiche
Le membrane cellulosiche responsabili di maggiore attivazione del complemento **sono state rimosse dal commercio**. Tuttavia, tale rimozione è avvenuta **per motivi commerciali**, non esclusivamente scientifici.
Attualmente, le membrane per dialisi sono realizzate prevalentemente in:
- **Polisulfone**
- **Polisulfoni modificati**
- **Altri polimeri tecnici a bassa reattività biologica**
#### Reazioni di ipersensibilità ai biomateriali
Un’altra importante problematica è rappresentata dalle **reazioni di ipersensibilità**, sebbene:
- Gli studi siano ancora **limitati**
- Le evidenze siano **soprattutto sui metalli**
- Mancano dati significativi per materiali **ceramici** e **polimerici**
Un esempio è dato dai **riempitivi in silicone** per protesi mammarie: una volta **rilasciate** nell’organismo, le **polveri di silicone** erano altamente sensibilizzanti e potevano indurre **forti reazioni immunitarie**.
#### Ipotesi molecolari: conformazione proteica e autoimmunità
Un’ipotesi (non ancora confermata) suggerisce che:
- Un biomateriale potrebbe indurre una **modifica conformazionale** in una proteina adsorbita
- Questa nuova conformazione potrebbe **esporre epitopi normalmente nascosti**
- Il sistema immunitario riconoscerebbe queste porzioni come **non-self**, innescando una **risposta autoimmune**
Tuttavia, questa ipotesi non ha ancora trovato **validazione sperimentale** solida.
L’**attivazione del complemento** e le **reazioni immunitarie** legate all’uso di biomateriali sono **meccanismi complessi e multifattoriali**, che possono generare effetti a breve e a lungo termine sull’organismo ospite. Elementi chiave da considerare:
- Il **tipo di superficie** e la sua **chimica funzionale**
- La **durata del contatto** con i fluidi corporei
- L’**eventuale rilascio di sostanze sensibilizzanti**
- La possibile **attivazione cronica di segnali immunitari** e pro-infiammatori
Per questo, nella progettazione e scelta di materiali da impiegare in dispositivi medici, è necessario un approccio **basato su evidenze sperimentali**, ma anche una **visione sistemica del contesto clinico**.
#### Valutazione clinico-patologica nei pazienti in dialisi: interazione tra trattamento e risposta immunitaria
Quando si analizzano le reazioni patologiche nei **pazienti sottoposti a dialisi**, emergono **risposte complesse e multifattoriali**. L’attivazione simultanea dei sistemi di difesa non è sempre riconducibile in modo univoco a una **singola proprietà del materiale**, ma piuttosto al **trattamento nel suo complesso**, incluso il flusso ematico attraverso il circuito extracorporeo.
Un paziente in dialisi cronica si comporta, da un punto di vista immunologico, come un **paziente trapiantato in terapia immunosoppressiva**: manifesta una **ridotta risposta immunitaria**, in particolare nella produzione di anticorpi.
#### Coinvolgimento dei sistemi di difesa: analisi dei parametri
Nel tentativo di correlarne gli effetti con dati oggettivi, si è osservato che i **materiali per dialisi**, come le **membrane in cellulosa rigenerata**, **stimolano tutti i principali sistemi di difesa**, ma con **diversa intensità**
Ad esempio
- L’aumento di **IL-1 (interleuchina-1)** è indicativo di una **stimolazione del sistema immunitario cellulare**
- Questo risultato contraddice le osservazioni precedenti secondo cui materiali ricchi di **gruppi -OH** (idrofili) attivavano principalmente il **complemento**, mentre i materiali tecnici **idrofobici** lo facevano in misura minore.
In questa nuova evidenza, si verifica il contrario: **i materiali idrofobici stimolano di più il sistema immunitario cellulare**, mentre quelli idrofili lo fanno meno.
#### Attivazione piastrinica e trombossano B
La valutazione dell’**attivazione piastrinica** viene effettuata misurando i livelli di **trombossano B**, un metabolita prodotto dalle piastrine attivate.
In questo contesto, i materiali che si collocavano come **più reattivi** o **meno reattivi** negli altri sistemi, si posizionano **in modo intermedio**. Questo suggerisce che **ogni sistema di difesa risponde in modo diverso alla stessa superficie**, evidenziando l’impossibilità di definire un materiale "ottimale" valido per tutti i parametri.
#### Superficie di membrana e risposta infiammatoria
Un altro dato importante è la relazione tra **superficie della membrana dialitica** e **risposta immunitaria**:
> **Maggiore superficie → Maggiore attivazione dei sistemi di difesa**

Questo principio è compatibile con i concetti di **fenomeni di trasporto**: a parità di efficienza nel rimuovere una tossina, un **dispositivo più efficiente** permette di ottenere il risultato desiderato con **una superficie di scambio più piccola**, riducendo l'attivazione immunitaria.
Da queste osservazioni si giunge a una conclusione fondamentale:
> **Non esiste il biomateriale perfetto.**

Ogni proprietà superficiale (idrofobicità, carica, composizione chimica) può stimolare un **sistema di difesa diverso**. Pertanto, un trattamento realmente biocompatibile deve **compromettere tra le proprietà fisico-chimiche** del materiale e **la minima attivazione possibile dei sistemi di difesa**.
Una proposta emersa da osservazioni non ancora pubblicate è la seguente:
> **Una superficie con domini alternati idrofili e idrofobici, di circa 400 nm, sembra ridurre la reattività del sistema immunitario.**

#### Forma, volume e risposta dell'ospite
L’estensione della superficie non è l’unico parametro da considerare: anche **la forma e la distribuzione del materiale** influenzano la risposta immunitaria.
Ad esempio:
- Un **monoblocco** di materiale genera una risposta diversa rispetto a un **insieme di microstrutture** (es. particelle o sfere).
- A parità di volume, un materiale con **superficie specifica maggiore** (es. particolato) può generare **una risposta più intensa**.
Questo ha implicazioni cliniche significative, perché
- La **mobilità del materiale** nel corpo condiziona la capacità dell’organismo di **espellerlo o isolarlo**.
- Elementi più piccoli e dispersi, come nel caso di **riempitivi polimerici**, sono più facilmente riconosciuti e **attaccati o inglobati**.
Un classico esempio patologico è la **scheggia di legno**: se è piccola, il corpo riesce a espellerla; se è grande, la ingloba o la isola attraverso una reazione granulomatosa.
#### Forma e risposta dell'ospite: ruolo della geometria del biomateriale
A parità di parametri prestazionali come **superficie** e **volume**, la **forma del biomateriale** può avere un impatto significativo sull’interazione con l’organismo. Da un punto di vista patologico, su **scala temporale lunga**, è possibile osservare due scenari:
- **Infiammazione acuta** che si risolve spontaneamente
- Evoluzione verso uno **stato infiammatorio cronico**
Pertanto, la **forma e geometria del dispositivo** devono essere considerate parametri cruciali nel processo di progettazione di un impianto.
#### Effetti dell'ospite sul biomateriale: alterazioni strutturali e funzionali
Le **reazioni dell’organismo** non si limitano all’integrazione o rigetto, ma possono influenzare direttamente:
- Le **proprietà meccaniche** (es. rigidità, elasticità)
- Le **proprietà di trasporto** (es. permeabilità)
- Le **proprietà biologiche** (es. biocompatibilità nel tempo)
Tali modifiche sono spesso il risultato dell’**azione prolungata dei sistemi di difesa**, che, nel tentativo di neutralizzare il corpo estraneo, finiscono per comprometterne le funzionalità.
Un esempio classico è il **fallimento estetico** delle **protesi mammarie**, dove si verifica una **perdita di forma e integrità strutturale**, rendendo il dispositivo non più conforme agli obiettivi clinici per cui era stato impiantato.
##### Rilascio di sostanze tossiche: degradazione e mutagenesi
Le **sostanze rilasciate dal biomateriale**, siano esse frutto di **degradazione** o **frammentazione**, possono generare **effetti tossici** e, in alcuni casi, **mutageni**. Alcuni esempi includono:
- **Monomeri non trasformati**
- **Fotocatalizzatori residui**
- **Catalizzatori metallici**
- **Composti aromatici da resine fenoliche o urea-formaldeide**
La presenza di queste sostanze nel corpo può indurre **risposte tossiche sistemiche** e, nei casi peggiori, **effetti carcinogeni**.
##### Attivazione immunitaria e fallimento funzionale
Uno degli esempi più rappresentativi dell’effetto dell’ospite sull’impianto è osservabile nei **dializzatori**. L’organismo, nel riconoscere il dispositivo come “non-self”, può attivare:
- Il **sistema del complemento**
- Il **sistema coagulativo**
Questo può portare alla formazione di **coaguli**, con conseguente **intasamento delle membrane dialitiche**, compromettendo l’intera funzionalità del dispositivo. Un caso simile si verifica negli **ossigenatori extracorporei**, anche quelli considerati ad alta biocompatibilità. In alcune situazioni, si osserva la formazione di **coaguli massivi** che ne bloccano completamente l’attività.
##### Coaguli circolanti: rischio sistemico
Oltre all’occlusione locale, un problema ancora più insidioso è la **formazione di microcoaguli che sfuggono al controllo** e entrano in **circolo sistemico**. Per contrastare questo rischio, i dispositivi di circolazione extracorporea sono dotati di:
- **Trappole per coaguli**
- **Filtri di sicurezza**
Tuttavia, l’efficacia di questi dispositivi non è sempre garantita, e l’ingresso di coaguli nel sistema vascolare del paziente può causare **embolie** potenzialmente letali.
##### Calcificazione dei biomateriali: blocco irreversibile
Un altro effetto tipico dell’ospite sui dispositivi è la **calcificazione**, particolarmente evidente in:
- **Valvole cardiache impiantate** (es. valvola tricuspide)
In questo caso, la formazione di uno **strato di calcio** rende la valvola **rigida**, impedendone l’apertura e chiusura fisiologica. La disfunzione risultante obbliga all’intervento chirurgico per **rimozione e sostituzione**.
##### Degrado meccanico: caso del polietilene
Uno degli esempi più noti riguarda l’**inserto in polietilene ad altissimo peso molecolare**. Questo materiale, noto per la sua **inertizzazione chimica e resistenza meccanica**, può comunque andare incontro a:
- **Frattura macroscopica**
- **Frammentazione progressiva**
In alcuni casi documentati, già **dopo un anno dall’impianto**, il materiale risultava **visibilmente degradato**, perdendo la sua **integrità funzionale**.
Il rapporto tra **biomateriale e ospite** non è statico, ma dinamico. Mentre l’organismo cerca di difendersi, può:
- **Modificare** la struttura e le proprietà del materiale
- **Comprometterne** la funzionalità clinica
- **Impedirne** l’integrazione tissutale
- **Indurne** la sostituzione precoce
Questi effetti devono essere considerati **sin dalle prime fasi della progettazione del dispositivo**, con attenzione alla **chimica superficiale**, alla **forma**, alla **resistenza alla degradazione** e alla **durata prevista del contatto con il corpo umano**.
#### Danni invisibili ma reali: il caso delle protesi e delle mesh in polietilene
Uno dei rischi meno evidenti ma clinicamente rilevanti legati ai biomateriali polimerici è che, essendo **trasparenti ai raggi X**, eventuali **danni strutturali o degradazioni** non sono rilevabili attraverso le comuni tecniche radiologiche. L’unico indizio può essere rappresentato **dai sintomi clinici del paziente** o da tecniche avanzate di imaging, come la **risonanza magnetica nucleare (RMN)**.
Un esempio è dato dalle **reti in polietilene** utilizzate per la **riparazione dell’ernia addominale**. Sebbene progettate per essere biocompatibili e resistenti, in alcuni casi clinici si è osservato un loro **cedimento strutturale** o uno **spostamento post-operatorio** non immediatamente rilevabile.
#### Polarizzazione per concentrazione nei dispositivi dialitici
Nel trattamento dialitico, un fenomeno critico è la **polarizzazione per concentrazione**, che si verifica quando, durante il passaggio del sangue attraverso un **mezzo selettivo**, le **proteine plasmatiche si accumulano sulla superficie della membrana**.
Questo è ben illustrato da una **scintigrafia** di un **emofiltro** durante il trattamento: il sangue entra da un'estremità, e si osserva che **solo la parte iniziale della membrana risulta funzionale**, mentre l'altra metà risulta **“accecata”** dal deposito proteico.
##### Effetto osmotico contrastante
L’accumulo di proteine induce una **pressione osmotica** in direzione opposta alla pressione idrostatica imposta, riducendo drasticamente l’efficienza del filtraggio: $$\Delta P_{\text{eff}} = \Delta P_{\text{idrostatica}} - \Delta \Pi_\text{osmotica}$$
##### Perdita di prestazione per intasamento proteico
Il **fenomeno dell’intasamento** delle membrane, causato dall’**adsorbimento proteico**, si osserva in dispositivi come:
- **Plasmatofilter**
- **Membrane da microfiltrazione**
- **Emofilter da dialisi**
In questi casi, all’aumentare della quantità di **proteine adsorbite**, si osserva una **riduzione netta del flusso transmembrana**. Questo è un effetto ben documentato, anche attraverso curve che correlano l’assorbimento proteico con la portata:

> **Maggiore adsorbimento → minore flusso**

#### Cambiamento delle proprietà di separazione delle membrane
Un altro effetto significativo è la **modifica delle proprietà di separazione della membrana** in presenza di plasma.
Nel caso di una membrana in **polisulfone**:
- Se il test è condotto in **soluzione salina**, si osserva uno spettro di reiezione coerente con il valore di cutoff molecolare (es. 10.000 Da)
- Se invece si utilizza **plasma**, l'accumulo proteico riduce l’efficienza della membrana, portando il cutoff effettivo anche a valori dimezzati (es. 5.000 Da)
##### Rappresentazione semplificata
$$R = f(MW) \quad \text{(in funzione del peso molecolare)}$$Dove $R$ è il coefficiente di reiezione e $MW$ il peso molecolare. In scala logaritmica, si osserva un **abbassamento dell’efficienza di separazione**, anche per specie a basso peso molecolare.
