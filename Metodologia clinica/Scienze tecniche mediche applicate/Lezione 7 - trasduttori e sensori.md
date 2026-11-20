# Struttura di un sistema di misura
Un sistema di misura si compone di tre elementi fondamentali:
1. **Sensore**, che rileva il segnale fisico in ingresso.
2. **Condizionamento del segnale**, che elabora il segnale per renderlo adatto alla misurazione o alla registrazione.
3. **Visualizzazione o acquisizione**, che mostra o registra il segnale elaborato.

Il sensore costituisce dunque l’elemento di interfaccia tra il fenomeno fisico e il sistema di acquisizione.
## Differenza tra sensore e trasduttore
È importante distinguere tra **sensore** e **trasduttore**.  
Il **sensore** ha la capacità di leggere un fenomeno fisico e di interpretarlo mantenendo la stessa natura fisica del segnale in ingresso e in uscita.
Se, invece, il segnale fisico viene **convertito in un’altra forma di energia**, in particolare in **segnale elettrico**, il dispositivo prende il nome di **trasduttore**.
In pratica, il trasduttore comprende **al suo interno il sensore**, e si può quindi considerare come un sistema che presenta:
- un’interfaccia di ingresso (il sensore vero e proprio),
- e un’interfaccia di uscita (il segnale convertito).

Nel linguaggio tecnico-clinico, sensori e trasduttori vengono spesso trattati come un’unica categoria funzionale, poiché entrambi permettono la conversione di un fenomeno fisico in un’informazione utile alla misura.
## Classificazione dei sensori e trasduttori
I segnali che i sensori possono rilevare dipendono dalla **natura fisica del fenomeno** da misurare.  
Essi possono essere di tipo:
- **termico** (es. temperatura),
- **magnetico** (es. intensità di campo nella PET o nella risonanza magnetica),
- **ottico o radiante** (es. onde elettromagnetiche),
- **meccanico** (es. pressione, forza, deformazione).

La classificazione può quindi basarsi su:
1. Il **principio fisico di funzionamento**,
2. La **necessità o meno di una sorgente di alimentazione**,
3. Il **sistema fisiologico** di applicazione (nervoso, cardiovascolare, ecc.).
### Trasduttori attivi e passivi
I trasduttori si dividono in due grandi categorie:
- **Trasduttori attivi**: non necessitano di una sorgente di energia esterna.  
    Essi generano autonomamente il segnale elettrico a partire dall’energia del fenomeno fisico che rilevano.  
    Un esempio classico è la **cella solare**, che converte l’energia della radiazione luminosa in energia elettrica.  
    Questo tipo di trasduttore è ampiamente utilizzato anche nella **biorobotica**, ad esempio per la realizzazione di **protesi sensorizzate**, in grado di emulare le proprietà tattili e di pressione della pelle umana.
- **Trasduttori passivi**: richiedono una **sorgente di alimentazione esterna** per funzionare.  
    In questa categoria rientrano i sensori di temperatura, di deformazione, i display a cristalli liquidi e la maggior parte dei sensori impiegati nei dispositivi clinici moderni.
### Classificazione in base al principio fisico: trasduttori resistivi
Tra le tipologie di trasduttori, quelli **resistivi** rappresentano una delle classi più diffuse e versatili.  
Essi sfruttano la variazione di **resistenza elettrica** del materiale in seguito a una variazione geometrica o termica.
La resistenza elettrica $R$ è definita come: $$R = \rho \cdot \frac{L}{A}$$Dove:
- $\rho$ è la **resistività** del materiale
- $L$ è la **lunghezza** del conduttore
- $A$ è l'**area della sezione trasversale**

Una variazione di talune grandezze comporta una variazione di resistenza, che può essere correlata alla grandezza fisica di interesse (come deformazione o temperatura).
#### Applicazioni: potenziometri ed estensimetri
I **potenziometri** sono tra i dispositivi resistivi più semplici.  
Essi sono costituiti da una resistenza lungo la quale scorre un **contatto mobile**, che può muoversi **per traslazione** o **rotazione**.  
Lo spostamento del contatto modifica la tensione di uscita, rendendola proporzionale al movimento meccanico applicato.
In termini funzionali, il potenziometro traduce una **variazione di posizione** in una **variazione di tensione elettrica**.  
Questo comportamento può essere descritto, in forma semplificata, come: $$V_{\text{out}} \propto x$$Dove $x$ rappresenta lo spostamento del cursore e $V_{\text{out}}$ la tensione di uscita.
Analogamente, gli **estensimetri** sfruttano la variazione di resistenza per misurare **deformazioni meccaniche** di materiali o tessuti, utili in applicazioni biomeccaniche o diagnostiche.
##### Applicazioni biomediche dei potenziometri
I **potenziometri** trovano ampio impiego in ambito biomedico, in particolare nella **registrazione e analisi dei movimenti articolari**.  
Essi vengono posizionati in corrispondenza delle **articolazioni principali** – come il gomito o il polso – per valutare la **flessione, l’estensione** e la **forza muscolare**.
Tali dispositivi vengono utilizzati sia:
- nelle **fasi di riabilitazione ortopedica**,
- sia nel **monitoraggio ergonomico e del rischio lavorativo**, ad esempio da parte di enti di certificazione e prevenzione.

Il potenziometro consente di confrontare i valori angolari o di tensione **prima e dopo** un intervento chirurgico o un’attività lavorativa ripetitiva, permettendo così di valutare l’efficacia della riabilitazione o l’insorgenza di anomalie funzionali.
Il principio di funzionamento si basa sulla proporzionalità tra lo spostamento meccanico del cursore e la variazione della tensione di uscita.
##### Estensimetri: principio di funzionamento e applicazioni
Gli **estensimetri** (o _strain gauge_) sono strumenti in grado di rilevare **piccole variazioni di resistenza elettrica** dovute a **deformazioni meccaniche** del materiale su cui sono applicati.  
Essi sono composti da un **filamento conduttore metallico**, disposto su un sottile **supporto isolante**, spesso in **nitrocellulosa** o materiale plastico, e collegato a un circuito elettrico.
Quando il materiale su cui è applicato l’estensimetro subisce una **forza o deformazione**, si verifica una variazione della lunghezza o della sezione del conduttore, comportando una variazione della resistenza elettrica proporzionale alla deformazione subita: $$\Delta R \propto \epsilon$$Dove $\epsilon$ rappresenta la **deformazione unitaria** del materiale
###### Compensazione termica e ponte di Wheatstone
La misura della deformazione può essere alterata dalle variazioni di temperatura, che modificano la resistività del materiale.  
Per compensare questo effetto, gli estensimetri vengono collegati in un **ponte di Wheatstone**, un circuito che permette di eliminare gli errori termici e ottenere un segnale proporzionale esclusivamente alla deformazione meccanica.
Il principio di funzionamento del ponte di Wheatstone si basa sull’equilibrio tra quattro resistenze, di cui una o più rappresentano gli estensimetri sensibili.  
In condizioni di equilibrio, la differenza di potenziale ai capi del ponte è nulla; una variazione di resistenza dovuta alla deformazione genera invece una tensione di sbilanciamento proporzionale alla grandezza misurata.
##### Proporzionalità e sensibilità dei materiali
La variazione di resistenza di un estensimetro può essere descritta come: $$\frac{\Delta R}{R} = k \cdot\epsilon$$Dove:
- $R$ è la resistenza nominale del sensore
- $\Delta R$: variazione della resistenza
- $k$: **fattore di taratura** determinato dal costruttore
- $\epsilon$: deformazione unitaria

Nei materiali **industriali**, il valore di k e la resistenza di base sono scelti per grandi deformazioni meccaniche.  
In ambito **biomedicale**, invece, gli estensimetri sono progettati per avere **maggiore sensibilità e specificità**, in modo da rilevare variazioni minime, come quelle di tessuti biologici o strutture protesiche.
### Sensori di temperatura RTD
I **sensori RTD (Resistance Temperature Detector)** misurano la temperatura sfruttando la **variazione della resistività** di un materiale in funzione della temperatura.  
A differenza degli estensimetri, la variazione non è dovuta a cambiamenti geometrici (lunghezza o area), ma a modifiche delle proprietà intrinseche del materiale.
La relazione approssimata tra la resistività e la temperatura può essere espressa come: $$\rho(T) = \rho_{0} [1  + \alpha(T - T_{0})]$$Dove:
- $\rho_{0}$ è la resistività a temperatura di riferimento $T_{0}$
- $\alpha$ è il coefficiente di temperatura del materiale.

Gli RTD più comuni sono realizzati in **platino (Pt)**, **rame (Cu)** o **nichel (Ni)**, e sono caratterizzati da **alta accuratezza** e **stabilità nel tempo**, anche se presentano una **sensibilità inferiore** rispetto ad altri sensori.
In ambito clinico, gli RTD vengono impiegati in **dispositivi di monitoraggio intracranico**, ad esempio per la rilevazione della **temperatura ventricolare** in pazienti affetti da **idrocefalo** o in post-intervento neurochirurgico, dove sono integrati in cateteri sensorizzati.
#### Termoresistori: NTC e PTC
I **termoresistori** sono sensori di temperatura che, a differenza degli RTD metallici, sono costituiti da **materiali semiconduttori**.  
Essi si distinguono in:
- **NTC (Negative Temperature Coefficient)**: la resistenza diminuisce all’aumentare della temperatura.
- **PTC (Positive Temperature Coefficient)**: la resistenza aumenta all’aumentare della temperatura.

Il comportamento dei termoresistori non è lineare ma segue una legge **esponenziale**, che può essere espressa in forma semplificata come: $$R(T) = R_{0} e^{B(\frac{1}{T} - \frac1{T_{0}})}$$Dove $B$ è una costante caratteristica del materiale
Il loro **intervallo operativo** è generalmente compreso tra **−50°C e +200°C**, quindi più ristretto rispetto agli RTD, ma sufficiente per applicazioni biomediche comuni.
##### Applicazioni cliniche dei termoresistori
I termoresistori vengono impiegati come **patch sensorizzati** o **wearable devices** per il **monitoraggio della temperatura cutanea**.  
Questi dispositivi sono utilizzati, ad esempio:
- nel **controllo termico durante l’attività sportiva**,
- nel **monitoraggio del recupero post-operatorio**,
- o per la **sorveglianza termica di pazienti critici**.

La differenza principale tra RTD e termoresistori risiede quindi nella **natura del materiale**:
- gli **RTD** sono costituiti da **metalli puri** (platino, rame, nichel);
- i **termoresistori** da **materiali semiconduttori**, più sensibili ma meno stabili e lineari.
#### Accuratezza e stabilità dei sensori di temperatura
I sensori di temperatura presentano **diversi intervalli operativi** e differenti livelli di **precisione e stabilità** nel tempo.  
Queste caratteristiche dipendono principalmente dalla **tecnologia costruttiva** e dai **materiali** utilizzati.
Gli **RTD (Resistance Temperature Detectors)** sono noti per l’**alta accuratezza e stabilità** nelle misurazioni, rendendoli ideali per applicazioni cliniche che richiedono misure affidabili e ripetibili.  
Al contrario, i **termoresistori (termistori)** risultano **meno stabili nel tempo**, ma vantano una **maggiore sensibilità** alle variazioni di temperatura, permettendo di rilevare anche piccoli cambiamenti termici con rapidità.
#### Le termocoppie: struttura e principio di funzionamento
Le **termocoppie** appartengono alla categoria dei **sensori attivi**, poiché generano un segnale elettrico proporzionale alla variazione di temperatura **senza bisogno di un’alimentazione esterna**.  
Sono costituite da **due fili metallici di natura diversa**, uniti a una delle estremità (giunto caldo).  
Quando le due giunzioni si trovano a **temperature differenti**, si genera una **differenza di potenziale elettrico** dovuta al cosiddetto **effetto Seebeck**.
Il principio fisico che descrive questo fenomeno è espresso dalla relazione: $$V = \alpha(T_{c} - T_{f})$$Dove:
- $V$ è la differenza di potenziale generata
- $\alpha$ è il coefficiente di Seebeck
- $T_{c}$ è la temperatura del giunto caldo
- $T_{f}$ è la temperatura del giunto freddo

L’intensità del segnale elettrico è quindi **direttamente proporzionale alla differenza di temperatura** tra i due punti.
##### Applicazioni cliniche delle termocoppie
Le termocoppie trovano applicazione nel **monitoraggio del flusso respiratorio** e nella **rilevazione delle apnee notturne**.  
Esse sono impiegate nei **sensori oronasali**, che misurano la variazione di temperatura dell’aria inspirata ed espirata.
Durante la respirazione:
- l’aria **espirata** ha una temperatura più alta,
- l’aria **inspirata** è più fredda.

La termocoppia rileva queste variazioni termiche, permettendo di **identificare l’interruzione del flusso d’aria**, indicativa di un’**apnea ostruttiva o centrale**.
Questi sensori possono essere utilizzati:
- in **ambiente ospedaliero**, per il monitoraggio continuo del paziente;
- oppure in **telemonitoraggio domiciliare**, grazie a dispositivi portatili dotati di maschere o cannule sensorizzate.
### Confronto tra tecniche di monitoraggio del flusso respiratorio
Nel monitoraggio delle apnee si impiegano **diverse tecnologie sensoriali**, ciascuna con specifiche caratteristiche funzionali:
1. **Termistori oronasali** – rilevano le variazioni di temperatura dell’aria in ingresso e uscita da bocca e naso. Sono i più sensibili nella registrazione delle apnee centrali.
2. **Cannule nasali** – misurano la **variazione di pressione** del flusso d’aria; vengono spesso utilizzate **in combinazione con i termistori** per compensare eventuali mancate rilevazioni.
3. **Pletismografia toracica e addominale** – sensori posti sul **torace** o **addome** che rilevano **variazioni di posizione e volume** durante i movimenti respiratori (inspirazione ed espirazione).
4. **Trasduttori sonori tracheali (Trachea Sound Transducer)** – posizionati sulla trachea, registrano le vibrazioni e gli spostamenti lineari correlati al passaggio dell’aria.

Le evidenze sperimentali mostrano che i **termistori** offrono una **maggiore ampiezza di segnale** nelle apnee centrali e ostruttive, garantendo una **migliore sensibilità diagnostica**.  
Tuttavia, per una valutazione più completa, è consigliato **associarli ad altri sensori di supporto** (es. cannule nasali o pletismografi), in modo da ottenere un **segnale multidimensionale** e ridurre gli errori di rilevazione.
#### Analisi comparativa delle tecnologie di misura delle apnee
Uno studio comparativo ha messo a confronto **quattro diverse tecnologie di rilevazione** del flusso respiratorio:
- termistori oronasali,
- termocoppie,
- cannule nasali,
- pletismografia toracica.

I risultati hanno evidenziato che:
- i **termistori** rappresentano la **prima scelta** clinica per la diagnosi di apnea, grazie alla loro **alta sensibilità termica**;
- i sensori **di supporto** (cannule e pletismografi) svolgono un ruolo **compensativo**, utile nei casi in cui il segnale principale sia debole o alterato;
- la **combinazione di più sensori** permette una **valutazione più accurata e completa** del fenomeno respiratorio.
### Trasduttori capacitivi: principio di funzionamento
I **trasduttori capacitivi** si basano sul principio fisico del **condensatore elettrico**, composto da due armature conduttrici separate da un materiale dielettrico.  
Essi sono in grado di rilevare **variazioni di pressione o deformazione** attraverso la variazione della **capacità elettrica** del sistema.
La capacità di un condensatore è data dalla relazione: $$C = \epsilon \frac{A}{d}$$dove: 
- $C$ è la capacità
- $\epsilon$ è la costante dielettrica del materiale interposto
- $A$ è l'area delle armature
- $d$ è la distanza tra le armature

Quando viene applicata una **pressione esterna**, la distanza $d$ si riduce, determinando un **aumento della capacità**.
La variazione risultante è **direttamente proporzionale** alla forza esercitata o alla deformazione subita dal sistema.
#### Applicazioni cliniche dei trasduttori capacitivi
In ambito biomedico, i trasduttori capacitivi vengono utilizzati per:
- la **misurazione di pressioni fisiologiche** (arteriosa, intracranica, endotoracica),
- la **rilevazione dei movimenti respiratori** e delle **variazioni volumetriche** corporee,
- l’analisi dei **parametri meccanici di protesi e dispositivi medici**.

Essi presentano il vantaggio di essere **altamente sensibili** e **versatili**, pur richiedendo **calibrazione accurata** per garantire stabilità e affidabilità nel tempo.
#### Sensori capacitivi: principio e applicazioni cliniche
I **sensori capacitivi** trovano ampio impiego in ambito biomedico, in particolare nella **pletismografia** e nei **dispositivi indossabili (wearable devices)**.  
Essi vengono utilizzati per rilevare **movimenti corporei**, come gli **spostamenti dell’addome** durante la respirazione.
Questi sensori operano con una **bassa tensione di alimentazione**, caratteristica che li rende ideali per applicazioni portatili o a **basso consumo energetico**, come nei sistemi di monitoraggio continuo o nei dispositivi di riabilitazione.
##### Principio di funzionamento
Il sensore capacitivo è costituito da **due piastre conduttrici** separate da un materiale dielettrico. La capacità del sistema varia in funzione della **distanza** tra le piastre e della **costante dielettrica** del mezzo interposto.  
La relazione fondamentale è: $$C = \frac{\epsilon A}{d}$$Dove:
- $C$ è la capacità del condensatore
- $\epsilon$ è la costante dielettrica del materiale
- $A$ è l'area delle piastre
- $d$ è la distanza che le separa

Quando si verifica uno **spostamento meccanico** (ad esempio dovuto alla respirazione o al movimento di un arto), la distanza $d$ varia, provocando una **modifica della capacità elettrica**. Tale variazione può essere tradotta in un **segnale elettrico proporzionale al movimento o alla pressione** applicata.
##### Applicazioni biomediche
Un’applicazione significativa dei trasduttori capacitivi è la **rilevazione delle variazioni del flusso sanguigno** all’interno dei **capillari**, utile nel monitoraggio microcircolatorio e nei sistemi di valutazione emodinamica.  
Questi sensori vengono inoltre impiegati negli **esoscheletri biomedici** per la **trasduzione dei segnali tattili**, ovvero per rilevare la **pressione o il contatto** esercitato da dita o mani artificiali.
Nel caso di una **mano robotica**, ad esempio, una deformazione o pressione esercitata sulle dita comporta una **variazione proporzionale della carica** accumulata sulle piastre del condensatore.  
Tale comportamento permette di ottenere una **misura diretta della forza applicata**, secondo la relazione: $$Q = C \cdot V$$Dove $Q$ è la carica elettrica e $V$ la differenza di potenziale applicata.
Questa proporzionalità rende i sensori capacitivi **strumenti ideali di “sensing” tattile** sia in robotica biomedica che in dispositivi diagnostici non invasivi.
### Trasduttori induttivi: struttura e funzionamento
I **trasduttori induttivi** sfruttano le variazioni di **campo magnetico** generate dallo spostamento di un nucleo ferromagnetico all’interno di **bobine elettriche**.  
Essi sono costituiti da una **bobina primaria** e una o più **bobine secondarie**; tra esse si muove un **nucleo mobile**. Quando il nucleo si sposta, il **flusso magnetico** che attraversa le bobine varia, inducendo una **differenza di potenziale elettrico**.
La relazione che lega la tensione indotta alla variazione di flusso magnetico è descritta dalla **legge di Faraday**: $$V = -N \cdot \frac{d\Phi}{dt}$$Dove:
- $V$ è la tensione indotta
- $N$ è il numero di spire della bobina
- $\Phi$ è il flusso magnetico

L’ampiezza del segnale elettrico prodotto è **direttamente proporzionale allo spostamento del nucleo mobile**, e di conseguenza al movimento che si desidera misurare.
#### Applicazioni in metodologia clinica
I trasduttori induttivi sono utilizzati per la **registrazione di movimenti articolari** e per il **monitoraggio respiratorio**.  
Grazie alla loro **alta sensibilità**, trovano impiego anche nella **misurazione dei movimenti toraco-addominali nei neonati**, dove sono necessari sensori estremamente sensibili e leggeri, in grado di rilevare **piccolissime variazioni di spostamento** dovute alla respirazione.  
Il segnale in uscita risulta **direttamente proporzionale** allo spostamento del torace o dell’addome durante il ciclo respiratorio.
### Sensori piezoelettrici: effetto diretto ed inverso
I **sensori piezoelettrici** si basano sul **principio della piezoelettricità**, secondo il quale alcuni materiali (come il quarzo, la ceramica PZT o il polimero PVDF) generano una **differenza di potenziale elettrico** quando vengono sottoposti a una **deformazione meccanica**.  
Allo stesso modo, se si applica una **tensione elettrica** al materiale, esso subisce una **deformazione meccanica controllata**.
Questi due fenomeni sono detti:
- **Effetto piezoelettrico diretto** → una deformazione meccanica genera un segnale elettrico;
- **Effetto piezoelettrico inverso** → un campo elettrico induce una deformazione meccanica nel materiale.

La relazione generale che lega carica e deformazione è espressa come: $$Q = d \cdot F$$Dove:
- $Q$ è la carica elettrica generata
- $d$ è il coefficiente piezoelettrico
- $F$ è la forza applicata.
#### Proprietà fisiche e orientamento cristallino
I materiali piezoelettrici non si deformano lungo un’unica direzione, ma presentano **componenti di deformazione multiple**, sia **assiali** che **normali** rispetto al sistema di riferimento.  
Questo comporta che la risposta del sensore dipenda fortemente dall’**orientamento cristallino** e dal **tipo di sollecitazione applicata**.  
Per tale motivo, i sensori vengono **progettati in modo specifico** a seconda dell’applicazione biomedica o biomeccanica richiesta.
#### Esempi applicativi: strutture a coclea e materiali polimerici
Un’applicazione avanzata dei sensori piezoelettrici è la loro **realizzazione in forma spiraliforme o cocleare**, simile alla **coclea uditiva** dell’orecchio umano.  
In questo tipo di struttura, ogni punto della spirale (es. punti A, F, G, ecc.) presenta un **angolo di orientamento diverso**, per cui la deformazione locale genera **differenze di potenziale variabili** lungo la spirale.
I sensori realizzati in **PVDF (polivinilidenfluoruro)**, un materiale polimerico flessibile e piezoelettrico, sono stati utilizzati in esperimenti neuroscientifici per **stimolare la corteccia sensoriale dei ratti**, replicando i meccanismi di **eco-localizzazione** tipici dei pipistrelli.  
In questo contesto, la struttura cocleare consente al dispositivo di **emettere e ricevere ultrasuoni** in diversi punti della spirale, simulando l’orientamento spaziale e la percezione direzionale del suono.
Il sistema produce quindi un **segnale elettrico rappresentativo della deformazione locale**, utile per lo sviluppo di **dispositivi neurosensoriali artificiali** e **sistemi di percezione biomimetici**.
#### Dispositivi piezoelettrici e materiale sensibile e funzionamento
I sensori piezoelettrici sono dispositivi capaci di **convertire deformazioni meccaniche in segnali elettrici**. Essi sono costituiti da materiali sensibili che, una volta sottoposti a una **stimolazione meccanica** (pressione, deformazione o vibrazione), generano una **variazione di potenziale elettrico** proporzionale all’intensità dello stimolo.
In questo tipo di dispositivo, il **punto di deformazione** o di contatto funge da zona di stimolazione meccanica. La deformazione indotta viene quindi trasformata in un **segnale elettrico di uscita**, che può successivamente essere utilizzato per **stimolare tessuti biologici** o per **registrare l’attività fisiologica**.
Un’applicazione sperimentale è stata la **stimolazione della corteccia somatosensoriale animale**, dove il segnale elettrico generato da un sensore piezoelettrico viene indirizzato verso specifiche aree corticali, producendo risposte differenziate a seconda della zona stimolata.  
Tali studi hanno permesso di comprendere come l’attività elettrica indotta possa essere utilizzata per **ricreare sensazioni tattili artificiali** e sviluppare interfacce neurali più sofisticate.
#### Limiti applicativi e integrazione tecnologica
Nonostante la loro precisione, questi sensori piezoelettrici — nella loro forma sperimentale — non sono ancora direttamente utilizzabili in ambito clinico, poiché la **produzione di segnale** è limitata e la **durabilità meccanica** del materiale può risultare ridotta.  
Per questo motivo, la ricerca si sta orientando verso l’integrazione di tali elementi all’interno di **sensori più grandi e complessi**, capaci di unire più funzioni (rilevamento, stimolazione e trasduzione), finalizzati all’assistenza di **pazienti con deficit sensoriali o motori**.
### La tecnologia dei semiconduttori
Una delle tecnologie di maggiore interesse per la diagnostica e per i dispositivi biomedicali è quella basata sui **materiali semiconduttori**.  
Il **silicio (Si)** rappresenta il materiale più utilizzato in questo campo, poiché possiede una **conducibilità elettrica intermedia** tra quella dei conduttori e quella degli isolanti, caratteristica che lo rende estremamente versatile per la **realizzazione di sensori e rivelatori**.
#### Struttura dei semiconduttori
I semiconduttori possono essere **drogati**, ovvero trattati con impurità specifiche per modificarne le proprietà elettriche.  
Si distinguono due tipi principali:
- **Tipo P (positivo)**: contiene impurità che creano **lacune elettroniche**, cioè mancanze di elettroni, che si comportano come cariche positive mobili.
- **Tipo N (negativo)**: contiene impurità che aggiungono **elettroni liberi**, che si muovono come cariche negative.

Quando un semiconduttore di tipo P viene accoppiato con uno di tipo N, si forma una **giunzione P-N**. Nella zona di contatto tra i due materiali, gli elettroni e le lacune si **ricombinano**, generando una **regione di svuotamento** priva di portatori di carica mobili e creando così un **campo elettrico interno**.
##### Funzionamento elettrico della giunzione P-N
In condizioni di equilibrio, la giunzione P-N presenta una **barriera di potenziale** che impedisce il libero movimento delle cariche.  
Se viene applicata una **polarizzazione esterna** (una tensione elettrica), le cariche possono attraversare la barriera, dando origine a una **corrente di spostamento**.  
La corrente generata è direttamente influenzata dalle caratteristiche del materiale e dalle condizioni di polarizzazione.
Quando il semiconduttore viene colpito da una **radiazione elettromagnetica** (ad esempio raggi gamma o raggi X), l’energia assorbita provoca la **liberazione di coppie elettrone-lacuna**, incrementando la corrente elettrica prodotta.  
Pertanto, la **corrente di uscita** risulta **direttamente proporzionale** flusso della radiazione incidente 
Questo principio è alla base del funzionamento dei **rivelatori a semiconduttore**, ampiamente utilizzati nella **diagnostica per immagini** e nella **dosimetria delle radiazioni ionizzanti**.
##### Applicazioni cliniche dei rivelatori a semiconduttore
I rivelatori a semiconduttore sono impiegati in numerosi dispositivi diagnostici, tra cui **sensori ottici, fotodiodi e scintillatori**.  
Essi consentono di convertire la radiazione incidente in un segnale elettrico misurabile, fornendo dati quantitativi sull’intensità o sulla posizione della sorgente di radiazione.
Un esempio applicativo è rappresentato dai **sensori microelettronici per la valutazione del flusso ematico**, capaci di rilevare le **variazioni di movimento dei globuli rossi** all’interno dei capillari. In questi sistemi, la radiazione luminosa incidente viene **modulata dal movimento del sangue** e il segnale elettrico risultante rappresenta la misura indiretta della perfusione tissutale.
### Biosensori: principio di funzionamento
I **biosensori** rappresentano una classe di dispositivi che combinano elementi biologici con trasduttori fisici o chimici, permettendo di **convertire una reazione biochimica in un segnale elettrico**.  
Essi si basano su un **biocatalizzatore**, solitamente un **enzima**, che reagisce selettivamente con una determinata **analita**. Il prodotto di questa reazione viene successivamente tradotto in un segnale elettrico proporzionale alla concentrazione dell’analita.
#### Meccanismo di azione
Il principio generale è che l'analita e l'enzima, genera il prodotto generando così il segnale elettrico.
Nel caso del **monitoraggio del glucosio**, ad esempio, l’enzima **glucosio ossidasi (GOx)** catalizza l’ossidazione del glucosio, producendo **perossido di idrogeno (H₂O₂)**.  
La quantità di H₂O₂ formata è **direttamente proporzionale** alla concentrazione di glucosio e può essere misurata elettrochimicamente. 
Il trasduttore converte quindi il segnale chimico (variazione di concentrazione di H₂O₂) in un **segnale elettrico proporzionale**.
#### Applicazioni cliniche dei biosensori
I biosensori trovano applicazione in numerosi ambiti della **metodologia clinica**, come:
- **Monitoraggio glicemico** continuo o puntuale;
- **Rilevazione di metaboliti** o marker biologici in fluidi corporei (sangue, sudore, saliva, lacrime);
- **Dispositivi indossabili intelligenti**, che integrano microbiosensori su cerotti o lenti a contatto;
- **Analisi enzimatiche rapide**, utilizzate in laboratorio per il controllo di parametri biochimici.

In particolare, i **biosensori basati su sudore o lacrime** rappresentano la frontiera della diagnostica non invasiva, consentendo il **monitoraggio continuo di parametri fisiologici** senza la necessità di prelievi ematici.