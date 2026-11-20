# Fondamenti dell'ecocardiografia
L’**ecocardiografia**, soffermandosi sui **principi fisici degli ultrasuoni** e sui fenomeni di **riflessione** e **rifrazione** che ne permettono la formazione dell’immagine.
Si è evidenziato come l’ecocardiografia abbia attraversato una notevole evoluzione: inizialmente limitata a rappresentazioni **unidimensionali (M-mode)**, ha successivamente integrato tecniche **bidimensionali (2D)** e **tridimensionali (3D)**. Quest’ultima evoluzione consente oggi diagnosi cardiologiche ad alta precisione, grazie a una ricostruzione volumetrica in tempo reale delle camere cardiache e delle valvole.
## Artefatti ecocardiografici: cause e meccanismi
Uno degli aspetti più interessanti trattati è stato quello degli **artefatti ecocardiografici**, ossia delle distorsioni dell’immagine causate da condizioni fisiche o tecniche che interferiscono con la propagazione del segnale ultrasonoro. Comprendere la fisica della metodica è indispensabile per riconoscere e interpretare correttamente tali fenomeni.
### Artefatti da interfaccia
Un artefatto comune è quello dovuto alla **presenza di un’interfaccia** tra il trasduttore ecografico e il tessuto da esaminare. Quando il fascio ultrasonoro incontra un mezzo con **diversa impedenza acustica**, parte dell’energia viene riflessa, producendo distorsioni o zone d’ombra.
Per analogia, si può ricordare l’esperimento con una **bottiglia d’acqua**: l’interfaccia tra aria, acqua e materiale della bottiglia genera una deviazione dei raggi luminosi, producendo un effetto di ingrandimento apparente. Questo fenomeno si spiega attraverso la **rifrazione**, descritta dalla **legge di Snell**: $$n_{1}\sin(\theta_{1}) = n_{2}\sin(\theta_{2})$$Dove $n_{1}$ e $n_{2}$ rappresentano gli indici di rifrazione dei due mezzi, e $\theta_{1}$ e $\theta_{2}$ gli angoli di incidenza e rifrazione.
Allo stesso modo, in ecografia, un’interfaccia d’aria o di grasso può impedire una corretta trasmissione degli ultrasuoni, determinando un’immagine artefattata.
### Importanza del gel conduttore
Il **gel ecografico** ha la funzione di eliminare l’aria tra il trasduttore e la cute, permettendo la corretta propagazione del fascio ultrasonoro.  
Il principio si comprende facilmente se si considera il comportamento del suono in acqua: il suono si propaga meglio nei liquidi che nei gas, grazie alla **maggiore densità molecolare** del mezzo.
La **velocità del suono** in un mezzo è data da: $$v = \sqrt{ \frac{K}{\rho} }$$Dove $K$ è il modulo di elasticità del mezzo e $\rho$ la sua densità.
Poiché l'acqua ha un valore di $\frac{K}{\rho}$ molto più alto dell'aria, la propagazione acustica risulta più efficiente. Questo spiega perché, in acqua, si percepiscano suoni distanti (come il rumore delle barche) in maniera molto più netta che in aria.
### Limitazioni e interferenze anatomiche
Oltre all’aria, anche il **tessuto adiposo** rappresenta un cattivo conduttore di ultrasuoni. Inoltre, la presenza di **polmone interposto** tra trasduttore e cuore può ridurre la qualità dell’immagine, poiché il polmone contiene aria e costituisce quindi una barriera acustica.
In tali casi, la finestra acustica deve essere modificata, cercando posizioni alternative (ad esempio parasternale o apicale) per ottenere un segnale più nitido.
### Aliasing: artefatto dinamico
Infine, è stato introdotto il concetto di **aliasing**, un artefatto molto comune nelle applicazioni Doppler.  
Questo fenomeno si verifica quando la **frequenza di campionamento** è insufficiente rispetto alla **frequenza del segnale** da analizzare. Quando il limite di campionamento, definito dal **teorema di Nyquist**, viene superato, il segnale viene rappresentato in modo errato: $$f_{a} = \frac{f_{s}}{2}$$Dove $f_{a}$ è la frequenza massima analizzabile senza aliasing e $f_{s}$ la frequenza di campionamento.
In ecocardiografia Doppler, ciò si manifesta come un’inversione o distorsione delle velocità misurate, che appaiono oltre il limite dello spettro visibile.
#### Aliasing nei sistemi di imaging cardiologico
Il concetto di **aliasing** rappresenta un fenomeno fondamentale nella diagnostica ecocardiografica e, più in generale, nei sistemi di acquisizione basati su segnali periodici.  
L’aliasing si verifica quando la **frequenza di campionamento** di un segnale è insufficiente rispetto alla frequenza effettiva del fenomeno osservato. In altre parole, l’informazione raccolta non riesce a rappresentare fedelmente l’andamento reale del segnale, determinando una **distorsione o inversione apparente** del movimento o del colore visualizzato.
In termini matematici, il limite oltre il quale si manifesta l’aliasing è definito dal **teorema di Nyquist-Shannon**.
Se un segnale presenta una frequenza superiore a quello di Nyquist, esso viene erroneamente rappresentato come avente una frequenza più bassa o invertita.
### Esempi pratici dell'aliasing
#### Aliasing visivo nei dispositivi elettronici
Un esempio quotidiano di aliasing può essere osservato riprendendo con un cellulare un televisore a bassa frequenza di aggiornamento. In questi casi l’immagine appare **sfarfallante o instabile** perché la frequenza di campionamento della fotocamera è diversa da quella del display.  
Il disallineamento tra le due frequenze genera una rappresentazione errata del segnale luminoso, analoga a quella che si verifica nei sistemi ecografici.
#### Aliasing percettivo: caso delle ruote in movimento
Un altro esempio intuitivo è quello delle **ruote delle automobili** osservate in movimento.  
A basse velocità la ruota appare girare nel corretto verso di rotazione. Tuttavia, con l’aumentare della velocità, l’occhio umano (che ha una frequenza di campionamento limitata) non riesce più a percepire il moto reale. La ruota sembra **fermarsi** e poi **invertire la direzione di rotazione**.  
Questo fenomeno non corrisponde a un’inversione reale del movimento, ma a una **errata percezione dovuta al limite di campionamento visivo**, esattamente come avviene nei sistemi Doppler ecografici quando si supera la frequenza di Nyquist.
### Aliasing in ecocardiografia: fondamenti fisici
In ecocardiografia, il fenomeno di aliasing può manifestarsi sia nelle modalità **B-mode**, sia (più frequentemente) nel **color Doppler**.  
Il sistema ecografico utilizza un **trasduttore piezoelettrico** che, stimolato elettricamente, emette onde ultrasonore. Queste onde si propagano nei tessuti, dove subiscono **riflessione** e **rifrazione** in corrispondenza delle interfacce acustiche.
Le onde riflesse ritornano al trasduttore, che ne misura l’intensità e il tempo di volo per ricostruire l’immagine. Tuttavia, la **profondità del tessuto bersaglio** (ad esempio, il cuore situato a circa 4–10 cm dalla parete toracica) impone limiti fisici alla frequenza di emissione degli impulsi.
Per migliorare la **risoluzione spaziale e temporale**, è necessario aumentare la frequenza degli impulsi ultrasonori, ma oltre una certa soglia il sistema non riesce più a distinguere quale eco rifletta un determinato impulso.  
In tal caso, le onde riflesse possono essere erroneamente attribuite a impulsi precedenti o successivi, generando **immagini distorte, duplicazioni o falsi colori**.
#### Il limite fisico di Nyquist in ecocardiografia doppler
Nel contesto del **Doppler colorimetrico**, l’aliasing si manifesta come un’inversione del flusso: aree che dovrebbero rappresentare un flusso in avvicinamento appaiono come flusso in allontanamento e viceversa.  
Questo errore non è correggibile tramite software, poiché dipende dai **limiti fisici della propagazione e del campionamento del segnale**.
Il fenomeno può essere espresso dalla seguente relazione: $$f_{D} = \frac{2 f_{t}v \cos(\theta)}{c}$$Dove:
- $f_{D}$ è la **frequenza di doppler misurata**
- $f_{t}$ è la **frequenza dell’onda trasmessa**,
- v è la **velocità del flusso sanguigno**,
- θ è l’angolo tra il fascio ultrasonoro e la direzione del flusso,
- c è la **velocità del suono nei tessuti** (circa 1540 m/s)

Quando la **frequenza di Doppler** è maggiore a quella di Nyquist, il sistema non riesce più a rappresentare correttamente la direzione del flusso, producendo il tipico **artefatto di aliasing**.
#### Implicazioni cliniche: diagnosi erronee e artefatti
Gli artefatti da aliasing o da riflessione errata possono indurre errori diagnostici rilevanti.  
Ad esempio, in un’immagine ecocardiografica in cui appare una **duplice parete aortica**, si potrebbe erroneamente sospettare una **dissezione dell’aorta**. Tuttavia, un’analisi fisica del segnale rivela spesso che si tratta di un **artefatto di aliasing o di riflessione spuria**.
La corretta interpretazione di tali immagini richiede una conoscenza approfondita della **fisica acustica**, dei **limiti strumentali** e dei **principi di campionamento**.
#### Strumentazione in radiologia e cardiologia interventistica
La lezione ha proseguito affrontando la parte relativa alle **indagini diagnostiche e terapeutiche invasive**, come la **coronarografia** e le procedure di **radiologia interventistica**.  
In questi ambiti, lo strumento fondamentale è il **catetere**, disponibile in molteplici forme e caratteristiche a seconda del volume e del tipo di fluido da iniettare.
Un catetere con **un solo foro apicale** concentra il flusso in un punto ristretto: se il volume iniettato è eccessivo, la **velocità del getto** può danneggiare la parete arteriosa.  
Al contrario, per visualizzare cavità di grandi dimensioni, come l’aorta o il ventricolo sinistro, è necessario iniettare volumi maggiori in tempi brevi — dunque un flusso maggiore.
Per tali scopi si utilizzano **cateteri a flusso distribuito**, come i cosiddetti **flushing catheters**.  
Il più comune è il **pig-tail catheter**, così chiamato per la sua tipica forma a “coda di maiale”.  
Questo catetere presenta **fori laterali** che permettono una distribuzione più uniforme del mezzo di contrasto, riducendo la velocità del flusso terminale e prevenendo danni alle pareti vascolari.
#### Innovazione tecnologica nelle scienze mediche applicate
La storia della **cardiologia interventistica** e delle **scienze tecniche mediche** è profondamente legata allo sviluppo tecnologico.  
Ogni progresso nella qualità delle immagini, nella progettazione dei cateteri o nella gestione dei segnali ecografici deriva da un’evoluzione ingegneristica continua.  
La conoscenza dei limiti fisici, come quelli imposti dalla frequenza di Nyquist o dalle caratteristiche del mezzo acustico, è essenziale per sfruttare in modo consapevole le potenzialità diagnostiche e terapeutiche dell’imaging cardiologico moderno.
### Dall'imaging diagnostico alla terapia interventistica
Uno dei passaggi fondamentali nello sviluppo della cardiologia moderna è stato il momento in cui le metodiche diagnostiche, come l’angiografia, sono evolute fino a consentire **interventi terapeutici diretti**.  
Non ci si limitava più a “guardare” le lesioni vascolari, ma si potevano anche **trattare**, per esempio **dilatando una stenosi coronarica** attraverso un pallone angioplastico.
#### Principio di funzionamento del pallone di angioplastica
Il principio dell’angioplastica con pallone si basa sull’introduzione di un **catetere dotato di un piccolo palloncino** all’estremità, che viene gonfiato in corrispondenza della stenosi per **espandere il lume arterioso**.
Il pallone non viene gonfiato con aria, bensì con **liquidi** (soluzione fisiologica e mezzo di contrasto iodato), per tre motivi principali:
1. **Maggiore generazione di pressione:** i liquidi consentono di ottenere facilmente pressioni elevate, necessarie per dilatare le lesioni calcifiche.
2. **Incompressibilità del fluido:** a differenza dei gas, i liquidi sono quasi incomprimibili, quindi la pressione trasmessa è più uniforme e controllabile.
3. **Sicurezza clinica:** in caso di rottura del pallone, la fuoriuscita di liquido (salina e contrasto) non comporta rischi gravi; al contrario, la presenza di aria determinerebbe **embolia gassosa**, potenzialmente letale.

Dal punto di vista fisico, la pressione esercitata dal pallone è funzione della forza applicata e della superficie del suo involucro.
### Andreas Gruntzig: inventore dell'angioplastica coronaria
L’ideatore della tecnica è **Andreas Grüntzig**, un giovane medico e ricercatore svizzero di origini tedesche, che negli anni Settanta concepì e realizzò **il primo pallone angioplastico**.  
La storia della sua invenzione è emblematica: insieme alla moglie, cucì manualmente i primi prototipi sul tavolo della cucina, utilizzando materiali rudimentali e affidandosi poi alla sterilizzazione ospedaliera per l’uso clinico.
Nonostante la semplicità tecnica, il suo dispositivo funzionò e permise di trattare con successo i **primi dieci pazienti affetti da stenosi coronarica**.  
Questa scoperta segnò l’inizio della **cardiologia interventistica moderna**.
#### Presentazione storica: dalla sopravalutazione alla rivoluzione
Grüntzig presentò i risultati della sua nuova tecnica all’**American Heart Association (AHA)**, inviando la relazione relativa ai primi dieci casi clinici trattati.  
La commissione scientifica, non comprendendo immediatamente la portata dell’innovazione, destinò il suo lavoro alla sezione **poster**, ritenendolo di importanza secondaria.
Tuttavia, il poster attirò curiosità e scetticismo: molti colleghi consideravano l’idea **rischiosa e impraticabile**, sostenendo che l’introduzione di un catetere in un’arteria coronaria potesse provocare un infarto o la morte del paziente.  
Malgrado le critiche, Grüntzig riuscì a dimostrare la **sicurezza e l’efficacia della procedura**, cambiando radicalmente l’approccio terapeutico alle cardiopatie ischemiche.
#### Ascesa internazione e trasferimento negli Stati uniti
Nel giro di pochi anni, Grüntzig divenne una **figura di fama mondiale**.  
Le università e gli ospedali più prestigiosi d’Europa e degli Stati Uniti lo contattarono per offrirgli posizioni accademiche e fondi di ricerca.  
Alla fine, accettò un incarico negli **Stati Uniti**, dove continuò la sua attività scientifica e formativa.
Purtroppo, la sua vita si concluse tragicamente: durante uno dei suoi numerosi spostamenti per congressi e dimostrazioni pratiche, il suo piccolo **aereo privato da turismo** precipitò a causa delle cattive condizioni meteorologiche.  
Morì nel pieno della sua carriera, lasciando un’eredità scientifica che trasformò la cardiologia per sempre.
#### Prima angioplastica coronaria: Zurigo, 1977
La prima angioplastica coronaria al mondo fu eseguita a **Zurigo** nel 1977.  
La notizia si diffuse rapidamente in tutta Europa, suscitando **enorme interesse e incredulità**.  
Molti cardiologi europei si recarono in Svizzera per assistere ai primi interventi, riconoscendo l’impatto potenziale della nuova tecnica.
A **Francoforte**, il professore di cardiologia dell’Università di Medicina, uno dei più autorevoli dell’epoca, comprese subito la rilevanza scientifica della scoperta e invitò Grüntzig a eseguire **la seconda angioplastica della storia**, di fronte a numerosi colleghi.
#### Diffusione della tecnica: dai corsi europei agli stati uniti
Il successo delle prime procedure spinse Grüntzig a organizzare corsi di formazione nella città di **Turingia (Thuringen)**, dove istruiva altri cardiologi all’uso della nuova metodica.  
I corsi durarono circa due anni, prima del suo trasferimento negli Stati Uniti.
Da quel momento, il modello di **angioplastica transluminale percutanea (PTCA)** si diffuse rapidamente: i medici che partecipavano ai corsi tornavano nei propri ospedali e cercavano di replicare la tecnica, spesso con mezzi di fortuna e sotto lo scetticismo delle direzioni ospedaliere e dei colleghi più tradizionalisti.
Molti dirigenti consideravano la procedura **azzardata**, temendo complicanze o insuccessi; tuttavia, i risultati clinici positivi convinsero progressivamente la comunità scientifica dell’enorme potenziale terapeutico della tecnica.
#### Impatto storico e tecnologico dell'angioplastica
L’angioplastica di Grüntzig rappresenta uno dei momenti più rivoluzionari nella storia delle **scienze tecniche mediche applicate in cardiologia**.  
Essa ha inaugurato l’era della **terapia endovascolare**, dove la tecnologia non solo osserva ma **interviene** direttamente sul substrato patologico.
Da quel primo pallone rudimentale, l’evoluzione tecnologica ha portato alla creazione di dispositivi avanzati:
- **Palloni a rilascio di farmaco (drug-eluting balloons)**,
- **Stent coronarici metallici e riassorbibili**,
- **Sistemi di guida ad alta precisione**,
- **Imaging intravascolare (IVUS, OCT)** per la pianificazione e la valutazione post-intervento.

Queste innovazioni discendono tutte dal principio originario ideato da Grüntzig: **curare meccanicamente l’occlusione vascolare dall’interno del vaso**, in modo mini-invasivo e controllato.
#### L'esplosione di una nuova era: la nascita dell'angioplastica
Negli anni immediatamente successivi all’invenzione dell’angioplastica coronarica, la comunità scientifica viveva un periodo di entusiasmo senza precedenti.  
Si trattava di un vero e proprio **breakthrough**, una “rottura del paradigma” nel campo della cardiologia interventistica.  
Per la prima volta, era possibile **curare** una stenosi coronarica senza ricorrere alla chirurgia a cuore aperto.
Inizialmente, la tecnica era poco conosciuta e i dati clinici erano limitati ai **primi dieci casi** trattati da Andreas Grüntzig.  
Nonostante ciò, l’entusiasmo fu tale da determinare una rapida diffusione della metodica in tutto il mondo, prima in Europa e successivamente negli Stati Uniti.  
Oggi un simile approccio, privo di studi randomizzati o di validazione scientifica ampia, sarebbe impensabile, ma all’epoca rappresentò il motore dell’innovazione.
#### Le prime applicazioni in Italia e le difficoltà iniziali
L’angioplastica cominciò a essere praticata in Italia alla fine degli anni Settanta; a **Napoli**, per esempio, le prime procedure risalgono circa al **1979**, tra le prime in Europa.  
Le metodiche iniziali ricalcavano fedelmente il modello di Grüntzig: si utilizzava **solo il pallone**, senza alcun supporto meccanico aggiuntivo, poiché **gli stent non esistevano ancora**.
Questo comportava diverse problematiche:
1. **Ricoil elastico:** dopo la dilatazione, il vaso tendeva a restringersi nuovamente per effetto dell’elasticità della parete.
2. **Dissezione coronarica:** la dilatazione poteva causare lacerazioni della tonaca intima.  
    Oggi queste dissezioni vengono trattate immediatamente con l’impianto di uno stent, ma all’epoca l’unica strategia era la **terapia anticoagulante** e la speranza che l’arteria non si occludesse, evitando un infarto massivo.

Nei primi anni, le angioplastiche erano riservate alle lesioni **più critiche**, come quelle del **tronco comune** o delle **arterie prossimali**, in alternativa al bypass aortocoronarico.  
Questo comportava un **rischio elevato di complicanze**: un’occlusione del tronco comune comportava infatti la perdita di oltre due terzi dell’apporto di ossigeno al miocardio, con un infarto di dimensioni devastanti.
#### La seconda rivoluzione: introduzione degli Stent
Nonostante le difficoltà, la tecnica angioplastica continuò a evolversi.  
La **seconda grande rivoluzione** fu l’introduzione degli **stent coronarici**, piccole strutture metalliche cilindriche che, una volta espanse, rimanevano in sede per mantenere aperto il lume del vaso.
Lo stent risolse due problemi fondamentali:
- Il **ricoil elastico**, stabilizzando meccanicamente la parete;
- La **dissezione**, creando una “impalcatura” che evitava il collasso o la chiusura del lume.

Tuttavia, anche l’impianto dello stent presentava complicanze, in particolare la **restenosi intrastent**, dovuta alla **proliferazione neointimale** delle cellule muscolari lisce.
##### Gli stent medicati: citostatici e citotossici
Per contrastare la restenosi, furono sviluppati gli **stent medicati** (Drug-Eluting Stents, DES), che rilasciano localmente **farmaci antiproliferativi**.  
Questi principi attivi si dividono in due grandi categorie farmacologiche:
1. **Citostatici:** inibiscono la proliferazione cellulare senza determinare necrosi;
2. **Citotossici:** inducono la morte cellulare.

Tra i principali farmaci utilizzati si riconoscono:
- I **taxoli** (come il **paclitaxel**), appartenenti alla famiglia dei **citotossici**;
- I **limus** (come **sirolimus** e **tacrolimus**), appartenenti alla famiglia dei **citostatici**.

In termini biologici, i farmaci citotossici esercitano un effetto più marcato nel prevenire la restenosi, ma possono anche **ostacolare la proliferazione delle cellule endoteliali**, ritardando la guarigione della parete vascolare.  
Per questo motivo, oggi la maggior parte degli stent medicati utilizza **farmaci citostatici**, che garantiscono un equilibrio ottimale tra efficacia antiproliferativa e sicurezza endoteliale.
##### I palloni medicati: "Tornare alle origini"
Un ulteriore passo tecnologico è rappresentato dai **palloni medicati** (Drug-Coated Balloons, DCB), che richiamano il concetto originale di Grüntzig ma con un’innovazione fondamentale: il pallone rilascia un **farmaco antiproliferativo** direttamente sulla parete vascolare durante la dilatazione.
I vantaggi principali sono:
- Nessun impianto permanente;
- Riduzione della restenosi nei mesi successivi grazie al rilascio del farmaco.

Tuttavia, i palloni medicati **non risolvono** i problemi strutturali:
- Se il vaso presenta **ricoil elastico**, è comunque necessario impiantare uno stent;
- In caso di **dissezione significativa**, l’unica soluzione resta ancora lo stent.

In termini di efficacia farmacologica, i **citotossici** (come il paclitaxel) sembrano mostrare un effetto leggermente superiore nei DCB, poiché garantiscono una maggiore inibizione della proliferazione neointimale in un tempo d’esposizione limitato.
##### Filosofia terapeutica: "Leave nothing behind"
Il principio che guida oggi l’evoluzione della cardiologia interventistica è riassunto dal concetto anglosassone **“leave nothing behind”**, ovvero **non lasciare materiali permanenti nel vaso**.  
Il razionale è che lo stent, essendo una **protesi metallica**, rappresenta un corpo estraneo statico in una struttura **dinamica** come l’arteria, che si dilata e si restringe fisiologicamente.
L’obiettivo attuale è quindi quello di **ripristinare il lume coronarico** nel modo meno invasivo possibile, riducendo al minimo l’impatto meccanico e biologico sul vaso.
### La terapia antiaggregante: protezione e guarigione
Un aspetto cruciale dell’angioplastica è la **terapia antiaggregante**, indispensabile sia dopo impianto di stent sia dopo semplice angioplastica con pallone.  
Il razionale è duplice:
1. **Prevenzione della trombosi da corpo estraneo:**  
    Lo stent, fino a completa **riendotelizzazione**, resta una superficie metallica con cariche elettronegative che attivano le piastrine.  
    Le piastrine aderenti possono aggregarsi e innescare la cascata coagulativa, con rischio di trombosi intrastent.
2. **Prevenzione della trombosi post-angioplastica con pallone:**  
    Anche l’espansione di un pallone provoca una **lesione endoteliale**; l’esposizione del **tessuto subendoteliale** e di fattori come il **tissue factor (TF)** attiva la coagulazione e favorisce l’adesione piastrinica.

La risposta trombotica dipende quindi dall’estensione e dalla durata del danno endoteliale.  
Nel caso dello stent, il processo di guarigione è più lento e richiede una **duplice terapia antiaggregante prolungata (DAPT)**, mentre dopo il solo pallone la durata può essere minore.
#### Studio sulla durata della doppia terapia antiaggregante (DAPT) dopo angioplastica con pallone medicato
Una delle questioni più rilevanti nella cardiologia interventistica moderna riguarda la **durata ottimale della doppia terapia antiaggregante piastrinica (DAPT)** dopo angioplastica, specialmente in caso di utilizzo di **palloni medicati (Drug-Coated Balloons, DCB)** al posto degli stent.
Poiché la guarigione endoteliale in seguito a dilatazione con pallone è più rapida — generalmente nell’arco di **settimane** anziché **mesi o anni** — ci si è chiesti se fosse possibile **ridurre la durata della DAPT** senza aumentare il rischio di complicanze ischemiche (come trombosi o reinfarto).
##### Meta-analisi sui palloncini medicati e durata della DAPT
Un gruppo di ricerca ha raccolto e analizzato **tutti gli studi disponibili** relativi all’uso dei palloni medicati, realizzando una **meta-analisi** volta a rispondere alla seguente domanda:
> “È possibile abbreviare la durata della doppia terapia antiaggregante nei pazienti trattati con pallone medicato, mantenendo la stessa sicurezza e protezione contro eventi ischemici?”

L’obiettivo era verificare se una durata più breve della DAPT fosse sufficiente a **prevenire trombosi e reinfarto**, riducendo al contempo le **complicanze emorragiche** legate al prolungato uso dei farmaci antiaggreganti.
##### Risultati della meta-analisi: durata della terapia e sicurezza clinica
L’analisi ha evidenziato una notevole **eterogeneità** tra gli studi esaminati:  
la durata della DAPT variava da poche settimane fino a **oltre un anno**, con la maggior parte dei protocolli che si attestava intorno ai **tre mesi**, una durata decisamente inferiore rispetto allo standard classico (6–12 mesi dopo impianto di stent medicato).
Nonostante l’assenza di linee guida specifiche, gli operatori hanno dimostrato una certa **fiducia clinica** nel prescrivere durate ridotte, basandosi sull’esperienza e sui dati osservazionali disponibili.
##### Riduzione del rischio emorragico
I dati combinati mostrano che una **riduzione della durata della DAPT** comporta una significativa diminuzione degli eventi emorragici.  
Il tasso di sanguinamento osservato nei pazienti trattati con DCB è stato di circa **2%**, ovvero **quasi la metà** rispetto ai valori tipici osservati in pazienti sottoposti a terapia standard più prolungata.
Graficamente, il risultato può essere rappresentato come una **correlazione inversa** tra durata della terapia e incidenza di sanguinamenti
Ovvero, al diminuire della durata della doppia terapia antiaggregante, diminuisce anche la frequenza delle complicanze emorragiche.
##### Stabilità degli eventi ischemici
Un punto fondamentale dell’analisi riguarda la **sicurezza ischemica**.  
I risultati mostrano che, pur accorciando la DAPT, non si osserva un incremento degli eventi ischemici, quali:
- trombosi coronarica,
- reinfarto,
- necessità di nuova rivascolarizzazione.

Le complicanze ischemiche globali registrate erano pari a circa **6,3%**, ma la correlazione con la durata della DAPT era **statisticamente nulla**, come mostrato dalla **retta di regressione orizzontale**, dove $y$ rappresenta il tasso di complicanze ischemiche e $\beta_{1}$ la pendenza della retta.
Ciò indica che **accorciare la DAPT non peggiora gli esiti clinici ischemici**, mentre riduce sensibilmente il rischio emorragico.
##### Implicazioni cliniche
La conclusione è che, nei pazienti trattati con **palloni medicati**, la **riduzione della durata della DAPT** rappresenta una strategia **vantaggiosa**, in quanto consente di:
- diminuire le complicanze emorragiche,
- mantenere inalterata la protezione ischemica.

È tuttavia necessario attendere la conferma definitiva da **studi randomizzati controllati** (RCT) appositamente progettati, sebbene i dati della meta-analisi (che include circa **50 studi** con un numero complessivo molto elevato di pazienti) siano già altamente indicativi.
#### Struttura e funzionalità dei cateteri in cardiologia interventistica
Parallelamente agli sviluppi farmacologici, anche le **tecniche mediche applicate** e i **dispositivi** utilizzati in cardiologia interventistica hanno subito un’evoluzione sostanziale.  
La **struttura del catetere** è un elemento tecnico determinante per la buona riuscita di un intervento.
Un catetere standard presenta un lume centrale ridotto, sufficiente solo per l’infusione di liquidi o il passaggio di guide sottili.  
Tuttavia, per procedure complesse come l’angioplastica coronarica, è necessario disporre di un **lume maggiore**, capace di consentire il passaggio di guide, palloni e altri strumenti.
Cateteri di questo tipo sono costruiti con **strutture multilumen** e materiali più complessi, che aumentano i costi ma migliorano notevolmente la funzionalità.  
La **conformazione del catetere** (curvatura, rigidità, angolazione) viene scelta in base alla **sede anatomica della coronaria** da trattare e al **punto di accesso** (radiale o femorale), rendendo la selezione del catetere **una parte fondamentale della tecnica interventistica**.
#### Tecniche diagnostiche per la valutazione del calcio coronario
Un altro aspetto tecnico cruciale è la **valutazione del contenuto calcico** delle arterie coronarie, che condiziona sia la strategia terapeutica sia la scelta degli strumenti.  
Le metodiche diagnostiche più utilizzate sono:
1. **Angiografia coronarica:**  
    In alcuni casi, già prima dell’iniezione del mezzo di contrasto è possibile notare un’ombra persistente lungo il decorso arterioso, indicativa di **calcificazione parietale estesa**.
2. **Ecografia intravascolare (IVUS):**  
    Tecnica invasiva basata su **ultrasuoni**.  
    La calcificazione appare come una **zona iperecogena** con un caratteristico **cono d’ombra posteriore**, poiché gli ultrasuoni non riescono a oltrepassare il deposito di calcio.  
    La presenza del cono d’ombra è quindi indice diretto di una **calcificazione marcata**.
3. **Tomografia a coerenza ottica (OCT):**  
    Utilizza **onde elettromagnetiche (luce)** invece di ultrasuoni.  
    A parità di dimensioni, le onde elettromagnetiche hanno una **frequenza e una velocità molto superiori** a quelle degli ultrasuoni.
    L’OCT fornisce immagini **molto più nitide e dettagliate**, ma con **minore profondità di penetrazione**, mentre l’IVUS, al contrario, consente una **maggiore penetrazione** a scapito della risoluzione.
##### Diagnostica intravascolare: differenze tra ecografia e ottica
Le tecniche di imaging intravascolare, fondamentali nella cardiologia interventistica, consentono di visualizzare con grande precisione la **struttura della parete arteriosa** e la presenza di eventuali **lesioni calcifiche**.  
Osservando una stessa arteria con due metodiche diverse — **ecografia intravascolare (IVUS)** e **tomografia a coerenza ottica (OCT)** — è possibile notare differenze sostanziali nella profondità e nella qualità dell’immagine.
L’IVUS, basata sugli **ultrasuoni**, permette di osservare gran parte dello spessore parietale, mentre l’OCT, che utilizza la **luce**, mostra solo gli strati più superficiali.  
Ciò dipende da un principio fisico fondamentale: 
> **Maggiore è la frequenza dell'onda, minore è il potere di penetrazione**

Pertanto:
- L’OCT, che impiega **onde elettromagnetiche ad alta frequenza**, offre immagini **più nitide ma meno profonde**.
- L’IVUS, che sfrutta **onde ultrasonore**, consente una **maggiore penetrazione** ma con **risoluzione inferiore**.

In pratica, per la visualizzazione di **trombi intraluminali** o dell’interfaccia endoteliale, è preferibile la **OCT**; per studiare invece l’estensione complessiva della parete e del calcio arterioso, risulta più utile la **IVUS**.
##### Rilevazione e quantificazione delle calcificazioni coronarie
Un esempio tipico riguarda la **coronaria destra**, dove la presenza di calcificazioni estese rende visibile la struttura vascolare anche **prima della somministrazione del mezzo di contrasto**, conferendo all’arteria un aspetto “scheletrico”.  
Attraverso le metodiche intravascolari è possibile **misurare l’estensione e lo spessore** delle calcificazioni:
- **Estensione angolare:** l’arco della parete coronarica interessato dal deposito calcico, espresso in gradi (ad esempio 120°−130°);
- **Spessore:** la profondità del calcio nella parete;
- **Lunghezza:** ottenuta ricostruendo le sezioni trasversali lungo l’asse longitudinale del vaso.

Queste valutazioni tridimensionali permettono una **mappatura precisa** della lesione, fondamentale per pianificare la strategia terapeutica.
##### Limiti dell'angiografia e vantaggi dell'imaging circumferenziale
L’angiografia tradizionale fornisce immagini **bidimensionali** e dipendenti dall’angolazione.  
Una stessa calcificazione può apparire minima o estesa a seconda della prospettiva, portando a errori di **sottostima o sovrastima**.  
Immaginando il vaso come una struttura circolare, osservare solo una sezione comporta una perdita d’informazione.  
Con metodiche come IVUS e OCT, invece, si analizza **l’intera circonferenza del vaso**, evitando artefatti e permettendo di stimare in modo accurato:
- lo **spessore medio** della placca,
- la **distribuzione angolare del calcio**, e
- la **lunghezza complessiva** della lesione.
### Tecniche di trattamento delle lesioni calcifiche
La presenza di **calcificazioni estese** può limitare l’efficacia della dilatazione con pallone, poiché la parete arteriosa risulta **rigida e non distensibile**.  
In questi casi si ricorre a strumenti specifici e progressivamente più avanzati.
#### Palloni non complianti (NC)
I **palloni non compliant** sono realizzati con materiali plastici rigidi, che permettono di raggiungere **pressioni di gonfiaggio molto elevate** (fino a 18–24 atmosfere) senza espandersi oltre il diametro nominale.
Nonostante ciò, in alcune lesioni il calcio è così duro da resistere anche a queste pressioni, richiedendo strumenti più potenti.
#### Palloni OPN e cutting baloon
Quando il pallone non compliant non basta, si possono utilizzare i **palloni OPN** (Over Pressure Non-compliant), capaci di raggiungere **30–40 atmosfere**.  
Tuttavia, anche questi possono risultare inefficaci contro calcificazioni particolarmente spesse.  
Per questo sono stati introdotti i **cutting balloon** e gli **scoring balloon**, dispositivi che concentrano la forza su **piccole linee di pressione**.
Lungo la superficie del pallone vengono inserite **microguide metalliche** (non taglienti ma sporgenti), che frammentano meccanicamente la placca calcifica durante la dilatazione.
Riducendo la superficie di contatto, la pressione esercitata localmente aumenta, favorendo la **frattura del calcio**.
Un modello avanzato, come **AngioSculpt**, utilizza microguide disposte **a spirale (elicoidale)**, che distribuiscono la forza lungo la lesione e ne migliorano la frammentazione.
### Tecniche di ablazione del calcio coronario
Quando anche i palloni speciali risultano inefficaci, è necessario ricorrere a **tecniche di ablazione meccanica o fisica** per rimuovere direttamente il calcio dalla parete vascolare.
#### Rotablazione
È la tecnica più antica e consolidata.  
Si basa su una **fresa rotante ogivale**, parzialmente rivestita da **microcristalli di diamante** sulla superficie anteriore.  
Il diamante, materiale estremamente duro e resistente al calore, consente di **levigare il calcio** senza danneggiare il resto della parete arteriosa.  
Il dispositivo ruota ad altissima velocità ed è continuamente **raffreddato da irrigazione salina**, per evitare surriscaldamenti e aderenze al tessuto.
#### Orbital Atherectomy
Tecnica più recente che utilizza un **anello metallico flessibile** rotante.  
Questo anello, oscillando all’interno della coronaria, “leviga” progressivamente la placca calcifica, permettendo una dilatazione successiva più efficace.  
Tuttavia, deve essere impiegato con cautela: in segmenti non calcifici può infatti **lesionare la parete vascolare**.
#### Ablazione laser
Il **laser coronarico** rappresenta un approccio di ultima generazione.  
L’energia luminosa ad alta intensità **vaporizza i tessuti** trasformandoli in **acqua (H₂O)** e **anidride carbonica (CO₂)**.
Questo processo evita la formazione di frammenti solidi che potrebbero embolizzare nel microcircolo.  
Inoltre, il laser **non necessita di una guida metallica**: l’operatore può appoggiare il catetere direttamente sul punto da trattare, erogare un impulso, avanzare e ripetere l’operazione progressivamente.  
Il limite principale di questa tecnologia è il **costo elevato** rispetto alle metodiche meccaniche.
#### Litotrissia intravascolare: evoluzione più recente
L’ultima innovazione nel trattamento delle calcificazioni è rappresentata dalla **litotrissia intracoronarica**, una tecnica derivata dalla litotrissia renale per i calcoli.  
In questo caso, l’energia non è laser ma **ultrasonora**.
All’interno del **pallone dedicato** vengono generate **onde d’urto** che, trasmesse attraverso il mezzo liquido di gonfiaggio, producono **microfratture nel calcio**.  
Successivamente, una normale dilatazione con pallone risulta molto più agevole.
La condizione necessaria è che il pallone sia riempito con un **mezzo liquido**, poiché le onde ultrasonore non si propagano efficacemente nei gas.  
Questa tecnica consente di **frammentare selettivamente il calcio** preservando le strutture non calcificate.
# Ecocardiografia: proiezioni e principi di acquisizone dell'immagine
L’ecocardiografia rappresenta una delle principali metodiche di indagine non invasiva utilizzate in cardiologia per la **valutazione morfo-funzionale del cuore**.  
La qualità dell’immagine ecocardiografica dipende non solo dalla tecnologia della sonda, ma anche dal **corretto posizionamento e orientamento** di quest’ultima sul torace del paziente.  
Le differenti **proiezioni ecocardiografiche** permettono di osservare le camere cardiache e le grandi arterie da prospettive specifiche, consentendo così una diagnosi accurata di alterazioni strutturali e funzionali.
## Principali proiezioni parasternali
Le proiezioni parasternali rappresentano uno dei punti di partenza fondamentali per l’esame ecocardiografico.  
Esse vengono ottenute posizionando la sonda in diverse aree del torace, generalmente lungo il **margine sinistro dello sterno**, tra il **terzo e il quinto spazio intercostale**.  
Le principali proiezioni parasternali sono:
1. **Parasternale asse lungo**
2. **Parasternale asse corto**
3. **Proiezione apicale**
4. **Proiezione sottocostale**

Queste viste consentono di visualizzare in modo dettagliato le strutture cardiache e di eseguire misurazioni morfometriche di notevole importanza clinica.
### Proiezione parasternale in asse lungo
La **proiezione parasternale in asse lungo** si ottiene posizionando la sonda nel **quarto spazio intercostale sinistro**, adiacente al margine sternale, con il paziente in **decubito laterale sinistro**.
In questa posizione, il fascio ultrasonoro attraversa il cuore lungo un **asse longitudinale**, permettendo di visualizzare:
- **Ventricolo sinistro**
- **Setto interventricolare**
- **Parete posteriore del ventricolo sinistro**
- **Ventricolo destro (porzione d’ingresso)**
- **Aorta ascendente** e **radice aortica**
- **Valvola aortica** e **valvola mitrale**
- **Atrio sinistro**

In tale proiezione, è possibile riconoscere le **cuspidi valvolari aortiche**, generalmente due visibili (una coronarica e una non coronarica), che si aprono e chiudono durante il ciclo cardiaco.  
L’immagine consente inoltre di **valutare il diametro dell’aorta ascendente**, che in condizioni fisiologiche non supera i **4–5 cm**.
Questa misura può essere utilizzata per stimare l’eventuale presenza di dilatazione o aneurisma aortico, ad esempio, se supera i 5cm, si può avere una **possibile dilatazione patologica**.
### Valutazione della valvola mitrale e dell'insufficienza mitralica
Attraverso la stessa proiezione parasternale in asse lungo, è possibile valutare la **valvola mitrale**, la sua **mobilità** e l’eventuale **rigurgito valvolare**.  
In presenza di un’insufficienza mitralica, l’ecocolordoppler consente di visualizzare un **getto di reflusso** che dal ventricolo sinistro risale nell’atrio sinistro durante la sistole.  
Questo segnale appare come una turbolenza colorata nel flusso sanguigno e permette di **quantificare la gravità** dell’insufficienza.
#### Movimento di sonda e visualizzazione del tratto di efflusso del ventricolo destro
Piccoli **movimenti di rotazione e inclinazione** della sonda consentono di modificare il piano di scansione, permettendo di osservare ulteriori strutture, tra cui:
- Il **tratto di efflusso del ventricolo destro (RVOT)**;
- Il **fascio moderatore** (una trabecola muscolare tipica del ventricolo destro);
- Eventuali **strutture embrionali residue**, come la **rete di Chiari**, che rappresenta un reticolo sottile localizzato nella regione atriale destra, residuo di strutture fetali.

Queste varianti anatomiche sono fisiologiche e non patologiche, ma devono essere riconosciute per evitare interpretazioni errate.
### Proiezione parasternale in asse corto
Ruotando la sonda in senso **orario di circa 90°**, a partire dalla proiezione parasternale in asse lungo, si ottiene la **proiezione in asse corto**.  
In questa vista, il fascio ultrasonoro seziona il cuore **trasversalmente**, permettendo di visualizzare il cuore come se fosse “tagliato a fette” lungo vari piani.
A seconda della profondità e dell’inclinazione della sonda, è possibile osservare diversi livelli anatomici:
1. **A livello delle grandi arterie** – si visualizzano l’aorta, la valvola aortica e la valvola polmonare.
2. **A livello dei ventricoli** – si osservano la disposizione circolare del ventricolo sinistro e la forma a mezzaluna del ventricolo destro.
3. **A livello dei muscoli papillari** – utile per valutare la contrattilità del ventricolo sinistro e la simmetria della sua funzione.

In questa proiezione è evidente la **valvola aortica tricuspide**, con le sue tre cuspidi (destra, sinistra e posteriore), che appaiono simmetriche nei soggetti sani.
#### Proiezione dei grossi vasi
Nella porzione più superiore del piano parasternale in asse corto, è possibile visualizzare le **grandi arterie** (aorta e arteria polmonare).  
In questa sezione si riconoscono:
- La **valvola aortica** e il suo radice;
- Il **tratto di efflusso del ventricolo destro**;
- La **valvola polmonare** e il suo tronco;
- Le **ramificazioni dell’arteria polmonare** destra e sinistra.

Questa proiezione è essenziale per valutare la presenza di **stenosi o insufficienze valvolari** a carico della valvola polmonare e per stimare eventuali alterazioni emodinamiche.
#### Proiezione apicale
Spostando la sonda in prossimità dell’**apice cardiaco**, si ottiene la **proiezione apicale**, che consente una visione completa delle **quattro camere cardiache** (quattro camere view).  
Da questa finestra acustica si valutano:
- Le dimensioni relative di atri e ventricoli;
- I rapporti tra le cavità;
- Le direzioni dei flussi sanguigni attraverso le valvole mitrale e tricuspide.

È in questa proiezione che si può osservare con chiarezza il **fascio moderatore del ventricolo destro**, oltre alle strutture endocardiche più sottili.
#### Proiezione sottocostale
Infine, la **proiezione sottocostale** (o subxifoidea) si ottiene posizionando la sonda appena sotto il processo xifoideo, con il paziente in inspirazione profonda.  
Questa proiezione è particolarmente utile nei pazienti in cui le finestre parasternali o apicali risultano difficili da ottenere (ad esempio in presenza di obesità o patologie polmonari).  
Permette una buona visualizzazione:
- Dell’**atrio destro** e della **vena cava inferiore**;
- Del **setto interatriale**, utile per la diagnosi di **difetti interatriali (DIA)** o **forame ovale pervio (FOP)**.
### Morfologia della valvola mitrale: lembi e scallop
La **valvola mitrale** è costituita da **due lembi principali**:
- un **lembo anteriore**, più ampio e rigido,
- e un **lembo posteriore**, più corto ma suddiviso in tre segmenti detti _scallop_.

Gli _scallop_ vengono distinti in:
1. **Scallop mediale (A1–P1)**
2. **Scallop centrale (A2–P2)**
3. **Scallop laterale (A3–P3)**

Questa suddivisione è essenziale per identificare il **meccanismo dell’insufficienza mitralica**, poiché ogni tipo di prolasso o retrazione può coinvolgere un _scallop_ specifico.  
Il riconoscimento del segmento patologico guida il cardiologo e il cardiochirurgo nella pianificazione di eventuali procedure di **riparazione valvolare**.
## Analisi ecocardiografica della valvola mitrale
### Struttura e funzione della valvola mitrale
La valvola mitrale è costituita da due lembi principali, anteriore e posteriore, ancorati ai **muscoli papillari** tramite un sistema di **corde tendinee**.  
Queste ultime svolgono un ruolo cruciale nel garantire la corretta coaptazione dei lembi durante la sistole e nel prevenire il rigurgito di sangue nell’atrio sinistro.
Le **corde tendinee** si distinguono in tre categorie principali
1. **Corde tendinee primarie** – si inseriscono direttamente sul margine libero dei lembi valvolari. Sono le più importanti dal punto di vista funzionale, in quanto assicurano la chiusura completa della valvola.
2. **Corde tendinee secondarie** – si inseriscono sulla superficie ventricolare dei lembi e forniscono un supporto strutturale aggiuntivo, limitando l’eccessiva escursione dei lembi.
3. **Corde tendinee terziarie** – si collegano prevalentemente alla base dei lembi, soprattutto al lembo posteriore, e contribuiscono alla stabilità dell’apparato valvolare.
### Patologie dell'apparato mitralico
Tra le principali alterazioni patologiche della valvola mitrale troviamo il **prolasso mitralico** e il **flail** (o lembo fluttuante).  
Entrambe le condizioni possono determinare un’**insufficienza mitralica severa**, caratterizzata dal reflusso di sangue dal ventricolo sinistro verso l’atrio sinistro durante la sistole.
Nella maggior parte dei casi, la causa principale è la **rottura di una corda tendinea primaria**, che compromette il normale meccanismo di chiusura valvolare.  
La rottura delle corde secondarie o terziarie, invece, produce effetti meno gravi, poiché queste hanno una funzione di sostegno e non direttamente di coaptazione.
L’ecocardiografia permette di identificare tali lesioni e di valutarne la gravità, consentendo di distinguere un semplice prolasso da un flail vero e proprio.
### Movimenti della sonda e proiezioni ecocardiografiche
#### Dalla proiezione dei grossi vasi a ventricolo sinistro
Nell’acquisizione ecocardiografica, il movimento della sonda influenza in modo determinante la porzione del cuore che viene visualizzata.  
Per la **proiezione dei grossi vasi**, la coda della sonda viene inclinata verso il basso, permettendo di osservare le strutture superiori del cuore (aorta, arteria polmonare, atri).
Alzando progressivamente la coda della sonda, si passa al **piano della valvola mitrale** e, successivamente, al **ventricolo sinistro propriamente detto**, dove diventano visibili i **muscoli papillari**:
- **Muscolo papillare anterolaterale**
- **Muscolo papillare posteromediale**

Da questi muscoli originano le corde tendinee che si inseriscono sui lembi valvolari.  
Con un’ulteriore rotazione o inclinazione, si raggiunge l’**apice cardiaco**, completando così la visualizzazione longitudinale del ventricolo sinistro.
### Correlazione tra ecocardiografia e elettrocardiogramma
#### Diagnosi integrata nel paziente con infarto miocardico
L’**ecocardiogramma** rappresenta uno strumento diagnostico complementare all’**elettrocardiogramma (ECG)** nella valutazione del paziente con sospetto infarto miocardico.
Quando un paziente arriva con un quadro clinico compatibile con ischemia o infarto, l’ECG fornisce le prime informazioni orientative, mentre l’ecocardiografia consente di **identificare le aree di ipocinesia o acinesia** del ventricolo sinistro, ossia le zone che si contraggono in modo ridotto o nullo.
Questa analisi permette di correlare ciascuna alterazione di cinetica con la **coronaria potenzialmente coinvolta**.  
In pratica, l’esame ecocardiografico offre un’informazione morfofunzionale diretta che conferma o integra il sospetto derivato dall’ECG.
#### Anatomia segmentaria del ventricolo sinistro
Il ventricolo sinistro viene suddiviso in segmenti, ciascuno dei quali corrisponde a una determinata parete e a un territorio coronarico specifico.  
Le principali porzioni riconosciute all’ecocardiografia sono:
- **Parete anteriore**
- **Parete anterolaterale**
- **Parete inferolaterale**
- **Parete inferiore**
- **Setto anteriore**
- **Setto inferiore**

Questa suddivisione segmentaria è fondamentale per localizzare con precisione la sede di un’eventuale ischemia o necrosi miocardica.
#### Vascolarizzazione coronaria e aree di competenza
Ciascun segmento del ventricolo sinistro riceve il proprio apporto ematico da una o più arterie coronarie principali.  
Le tre arterie coronarie principali sono
1. **Arteria interventricolare anteriore (IVA)**
2. **Arteria circonflessa (Cx)**
3. **Arteria coronaria destra (CD)**

Le corrispondenze principali sono:

| Segmento ventricolare              | Vascolarizzazione principale                                         | Possibili varianti                                  |
| ---------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------- |
| Parete anteriore e setto anteriore | Arteria IVA                                                          | —                                                   |
| Parete anterolaterale              | IVA (tramite ramo diagonale) o circonflessa (tramite ramo marginale) | In alcuni casi ramo intermedio                      |
| Parete inferolaterale              | Circonflessa o coronaria destra                                      | In base al tipo di dominanza coronarica             |
| Parete inferiore e setto inferiore | Coronaria destra                                                     | Talvolta ramo interventricolare posteriore della Cx |
La **dominanza coronarica** è determinata dal vaso che dà origine al **ramo interventricolare posteriore (RIP)**:
- se deriva dalla coronaria destra → **cuore a dominanza destra**,
- se deriva dalla circonflessa → **cuore a dominanza sinistra**,
- se entrambi contribuiscono → **dominanza bilaterale**.
#### Interpretazione clinica delle alterazioni di cinetica
Durante l’esame ecocardiografico, la presenza di **alterazioni della cinetica segmentaria** permette di identificare il territorio ischemico.  
Esempi tipici:
- Ipocinesia o acinesia della **parete anteriore** → possibile coinvolgimento dell’**arteria IVA**
- Alterazioni della **parete inferiore** → suggeriscono un interessamento della **coronaria destra**
- Ipocinesia della **parete laterale o inferolaterale** → può indicare una patologia a carico della **circonflessa**

Formalmente, se si rappresenta la velocità di contrazione regionale come $v_{r}$ e quella media del ventricolo come $v_{m}$, una **ipocinesia** si definisce quando: $$v_{r} < 0.5 v_{m}$$mentre una **acinesia** si verifica se: $$v_{r} \approx 0$$
#### Applicazioni cliniche avanzate: ecostress e coronarografia
Durante un **ecostress**, il tecnico valuta la risposta contrattile delle pareti cardiache sotto stimolo farmacologico o da sforzo.  
Un’alterazione della cinetica in una specifica parete, ad esempio quella **laterale** o **inferiore**, suggerisce la presenza di **ischemia inducibile** nel territorio coronarico corrispondente.
Successivamente, la **coronarografia** eseguita dall’emodinamista consente di confermare la diagnosi, identificando i rami coinvolti, come:
- il **marginale ottuso**,
- il **ramo posterolaterale**,
- oppure l’**IVA distale**

Questo approccio integrato consente di stabilire una **correlazione diretta tra l’immagine ecocardiografica e l’anatomia coronarica reale**, garantendo una gestione terapeutica mirata e tempestiva del paziente.
### Correlazione tra ecocardiografia ed emodinamica
Durante la valutazione ecocardiografica, è fondamentale correlare i reperti ottenuti con quelli forniti dall’emodinamista.  
In alcuni casi, infatti, l’ecocardiogramma può suggerire una specifica coronaria dominante o un’anomalia di perfusione, ma solo il riscontro angiografico può confermare la reale anatomia coronarica.
Ad esempio, può accadere che la **coronaria destra** risulti di calibro ridotto, mentre la **circonflessa** si presenti dominante, fornendo i rami che normalmente deriverebbero dalla destra.  
In tali casi, la perfusione delle pareti inferiori e inferolaterali del ventricolo sinistro è garantita proprio dalla circonflessa, e non dalla coronaria destra.
Queste informazioni sono essenziali per una corretta interpretazione delle alterazioni di cinetica segmentaria riscontrate all’ecocardiografia.
### Proiezioni ecocardiografiche apicali
#### Proiezioni a quattro, due e tre camere
Oltre alle proiezioni parasternali e all’asse corto, l’ecocardiografia utilizza le **proiezioni apicali**, fondamentali per una visione globale delle camere cardiache e per la valutazione della funzione sisto-diastolica.  
Le principali sono:
- **Proiezione apicale quattro camere (A4C)**
- **Proiezione apicale due camere (A2C)**
- **Proiezione apicale tre camere (A3C)**

Attraverso queste viste è possibile analizzare contemporaneamente le camere cardiache, le valvole atrioventricolari e la morfologia dei setti interatriale e interventricolare.
#### Posizionamento della sonda e finestra acustica
La proiezione apicale si ottiene posizionando la sonda a livello dell’apice cardiaco, generalmente nel **quinto spazio intercostale sinistro**, lungo la **linea emiclaveare** o talvolta più lateralmente, in base alla costituzione del paziente:
- Nei soggetti **longilinei**, la finestra acustica tende ad essere **più mediale e bassa**.
- Nei pazienti **ipostenici o obesi**, la finestra è invece **più alta e laterale**.

Una corretta finestra acustica è essenziale per ottenere immagini nitide e per visualizzare in modo completo le quattro camere cardiache.
#### Proiezione apicale quattro camere (A4C)
##### Strutture visualizzate
Nella proiezione apicale quattro camere, si osservano simultaneamente:
- **Ventricolo sinistro (VS)**
- **Atrio sinistro (AS)**
- **Ventricolo destro (VD)**
- **Atrio destro (AD)**

Sono inoltre visibili il **setto interventricolare**, il **setto interatriale**, le **valvole mitrale e tricuspide**, e il **fascio moderatore** nel ventricolo destro.  
Talvolta si può anche intravedere l’**auricola sinistra** e, in prossimità dell’atrio sinistro, gli sbocchi delle **vene polmonari**.
##### Analisi delle pareti cardiache
In questa proiezione è possibile distinguere:
- La **parete anterolaterale** del ventricolo sinistro.
- Il **setto inferiore**.
- Le pareti del ventricolo destro.

La sezione passa attraverso un piano inferiore, che consente di osservare la contrazione sincrona delle camere e individuare eventuali alterazioni della **cinetica segmentaria**.
#### Proiezione apicale cinque camere (A5C)
Effettuando una lieve **anteriorizzazione della sonda**, cioè abbassando la coda del trasduttore, si ottiene la **proiezione apicale cinque camere**.  
In questa vista, oltre alle quattro camere cardiache, compare anche il **tratto di efflusso del ventricolo sinistro** e l’**aorta ascendente**, da cui deriva il nome “cinque camere”.
Questa proiezione è fondamentale per la **valutazione della valvola aortica** e del **flusso aortico**, permettendo di quantificare eventuali **stenosi** o **insufficienze aortiche** tramite Doppler continuo.
#### Proiezione posteriore e visualizzazione del seno coronarico
Se, al contrario, si effettua una **posteriorizzazione della sonda**, diventa visibile il **seno coronarico**, situato nel solco atrioventricolare posteriore destro.  
L’ingrandimento del seno coronarico è frequentemente associato alla **persistenza della vena cava superiore sinistra**, una variante anatomica relativamente comune.
## Valutazione del cuore destro
### Importanza clinica
La proiezione apicale quattro camere è particolarmente utile per la valutazione del **cuore destro**, la cui funzionalità è strettamente legata al **circolo polmonare**.  
Il ventricolo destro (VD), infatti, fornisce importanti informazioni sullo stato emodinamico del sistema cardio-polmonare.
Le principali valutazioni comprendono:
- **Dimensioni del ventricolo destro e dell’atrio destro**
- **Funzione sistolica del ventricolo destro**
- **Velocità del rigurgito tricuspidalico (TRV)**
- **Presenza di segni indiretti di ipertensione polmonare**
### Stima della pressione arteriosa polmonare
Tramite il **Doppler continuo** posizionato sul **getto di rigurgito tricuspidalico**, è possibile stimare il **gradiente pressorio** tra ventricolo destro e atrio destro utilizzando l’equazione di Bernoulli semplificata.
A partire da questo valore, la **pressione arteriosa polmonare sistolica (PAPs)** si stima sommando alla differenza di pressione il valore della **pressione atriale destra (PAD)**, ottenuta in base al diametro e alla collassabilità della vena cava inferiore.
La **PAD** viene generalmente stimata tra **5 e 20 mmHg**.  
Un valore di **PAPs elevato** è indicativo di **ipertensione polmonare**, condizione spesso correlata a broncopatie croniche (come BPCO), valvulopatie o disfunzioni ventricolari sinistre.
### Valutazione del ventricolo sinistro e delle valvole
#### Analisi morfofunzionale
Dopo aver analizzato il cuore destro, si procede alla valutazione del **ventricolo sinistro (VS)** e dell’**atrio sinistro (AS)**.  
Si esaminano:
- **Le dimensioni globali** delle camere sinistre.
- **La funzione sistolica globale e segmentaria** (valutabile anche con metodo di Simpson o MAPSE).
- **La funzionalità valvolare**, in particolare mitralica e aortica.

Tramite il **Doppler a colori**, si evidenziano i **getti di rigurgito** e la direzione dei flussi.
#### Esempio: insufficienza mitralica
In presenza di un **getto di rigurgito mitralico**, il flusso registrato al **Doppler continuo** mostra una componente in **allontanamento** dal trasduttore, indicata convenzionalmente verso il basso nel tracciato spettrale.  
La forma e l’intensità del getto consentono di **quantificare la severità dell’insufficienza mitralica**, distinguendo tra forme lievi, moderate o severe.
### Principi del doppler continuo
Il **Doppler continuo (CW)** consente di misurare le **alte velocità di flusso** senza limitazioni dovute alla profondità del campionamento, a differenza del **Doppler pulsato (PW)**.  
Tuttavia, non permette di identificare con precisione la profondità del flusso analizzato.
Nel CW, il fascio ultrasonoro campiona costantemente le velocità lungo la sua traiettoria; la macchina ecografica calcola la componente di velocità lungo la linea del fascio.  
Lo strumento utilizzato è lo **scanning detector**, che si posiziona accuratamente lungo la direzione del flusso da studiare.
Il Doppler continuo è particolarmente utile per:
- Valutare **stenosi e insufficienze valvolari**.
- Misurare **gradienti pressori** transvalvolari.
- Calcolare **portate e velocità massime** del sangue.
#### Posizionamento e interpretazione del segnale
Una volta posizionata correttamente la sonda nella direzione del flusso, il **Doppler continuo (CW)** consente di visualizzare l’onda di velocità del sangue.  
Il tracciato che appare rappresenta il **getto di rigurgito** o il flusso che si muove in direzione opposta al fascio ultrasonoro; per questo motivo, nel grafico, esso è collocato **al di sotto della linea di base**.
Questa modalità consente di campionare l’intera gamma delle velocità presenti lungo la traiettoria del fascio, a differenza del **Doppler pulsato (PW)** che misura solo un punto preciso.  
Grazie al CW è quindi possibile **quantificare i getti di rigurgito valvolare** e stimare la severità delle insufficienze, integrando l’osservazione qualitativa con parametri **semiquantitativi** e **quantitativi**.
#### Valutazione della funzione ventricolare destra e presenza di device cardiaci
Durante l’esame ecocardiografico, è frequente osservare dispositivi intracardiaci, come ad esempio il **catetere di un defibrillatore impiantabile (ICD)**.  
Questo si presenta ecograficamente come una struttura lineare iperecogena che decorre all’interno del **ventricolo destro** e dell’**atrio destro**.
Il riconoscimento di tali dispositivi è importante per evitare interpretazioni errate, poiché possono verificarsi casi di **dislocazione** o **malposizionamento del catetere**, che alterano la funzionalità del sistema.  
Talvolta possono verificarsi anche **rigurgiti valvolari associati al catetere** o artefatti di imaging che simulano patologie.
In presenza di un defibrillatore, il paziente generalmente presenta una **frazione di eiezione ventricolare sinistra ridotta**, in quanto il dispositivo è spesso impiantato come **prevenzione primaria** della morte cardiaca improvvisa nei soggetti con disfunzione sistolica significativa.
#### Calcolo della frazione di eiezione (DE)
La **frazione di eiezione (FE)** rappresenta la percentuale di sangue espulsa dal ventricolo sinistro in ogni ciclo cardiaco rispetto al suo volume di riempimento diastolico.  
Si calcola a partire dai volumi telediastolico ($V_{\text{TD}}$) e telediastolico ($V_{\text{TS}}$) mediante la seguente formula: $$FE = \frac{V_{\text{TD}} - V_{\text{TS}}}{V_{\text{TD}}} \times 100$$
- $V_{\text{TD}}$: volume ventricolare telediastolico
- $V_{\text{TS}}$: volume ventricolare telesistolico

Questi valori vengono ricavati dal tracciato ecocardiografico, individuando il punto di **massima dilatazione** (telediastole) e quello di **massima contrazione** (telesistole) del ventricolo sinistro.
##### Valori di riferimento
I valori normali della frazione di eiezione variano in base al sesso:
- **Uomo:** ≥ 52%
- **Donna:** ≥ 54%

Quando i valori scendono al di sotto del 51%, si parla di **riduzione della funzione sistolica**.  
La gravità viene classificata in base al seguente schema:
- **Lieve riduzione:** 40–50%
- **Moderata riduzione:** 30–40%
- **Grave riduzione:** < 30%
##### Considerazioni cliniche
La **funzione sistolica** è il primo parametro a essere compromesso nelle cardiopatie che interessano la contrattilità miocardica.  
Tuttavia, in alcune condizioni può risultare **preservata la frazione di eiezione**, mentre risulta alterata la **funzione diastolica**, cioè la capacità del ventricolo di riempirsi correttamente.
La **disfunzione diastolica** si manifesta come un’alterazione del **riempimento rapido ventricolare** o della **compliance** del miocardio, e può precedere la comparsa della disfunzione sistolica.  
In pratica, la progressione fisiopatologica può essere così schematizzata:
1. Alterazione del riempimento diastolico (fase precoce)
2. Successivo deterioramento della funzione sistolica
#### Proiezione apicale due camere (A2C)
##### Descrizione anatomica
La proiezione **apicale due camere** consente di visualizzare il **ventricolo sinistro** e l’**atrio sinistro**, escludendo completamente le camere destre.  
In questa vista si osservano due pareti principali:
- **Parete anteriore del ventricolo sinistro**
- **Parete inferiore del ventricolo sinistro**

Le strutture visibili includono:
- La **valvola mitrale**
- L’**atrio sinistro**
- I **muscoli papillari**, la cui corretta visualizzazione indica un buon piano di sezione.

Una proiezione A2C ottimale è quella in cui sono visibili **entrambi i muscoli papillari**, poiché una loro parziale esclusione può indicare una rotazione errata della sonda, con conseguente immagine “obliqua” simile a una quattro camere distorta.
##### Correlazioni vascolari
Le pareti osservate nella proiezione due camere sono irrorate da differenti arterie coronarie:
- **Parete inferiore:** vascolarizzata prevalentemente dalla **coronaria destra (RCA)**, o dal **ramo interventricolare posteriore** se la coronaria destra è dominante.
- **Parete anteriore:** vascolarizzata dall’**arteria discendente anteriore (IVA)**, che può estendersi fino alla regione apicale.

Nel caso in cui il **circonflesso** sia dominante, può contribuire anche all’irrorazione della parete inferiore o inferolaterale.
##### Rotazione della sonda e ottenimento delle diverse proiezioni
La transizione tra le proiezioni ecocardiografiche si ottiene mediante **rotazioni della sonda**:
- Partendo dalla **proiezione quattro camere (A4C)**, la sonda è orientata verso la linea ascellare sinistra.
- Ruotandola **in senso antiorario**, si ottiene la **proiezione due camere (A2C)**.
- Continuando la rotazione di circa **60° in senso antiorario**, si raggiunge la **proiezione tre camere (A3C)**, che consente di visualizzare la valvola aortica e il tratto di efflusso ventricolare sinistro.
#### Significato clinico delle proiezioni apicali
Le proiezioni apicali (4C, 2C, 3C) sono indispensabili per la **valutazione morfofunzionale del ventricolo sinistro**, permettendo di:
- Analizzare la **cinetica segmentaria** in base ai territori coronarici.
- Calcolare la **frazione di eiezione** con metodo di Simpson biplano.
- Valutare la **funzione diastolica** mediante flusso transmitralico e movimento dell’anello mitralico (E/A ratio, E/e’).
- Identificare **device intracardiaci**, trombi o anomalie strutturali.
##### Proiezione parasternale e orientamento dell'immagine
Nella proiezione qui descritta, l’immagine risulta **invertita** rispetto alla classica proiezione a cinque camere.  
In questa visualizzazione si identificano chiaramente il **ventricolo sinistro**, l’**atrio sinistro**, e — nella parte opposta — le camere destre (ventricolo e atrio destro).
Abbassando leggermente il trasduttore, attraverso movimenti di **traslazione e inclinazione**, è possibile “aprire la volta” aortica, modificando così il piano di sezione e ottenendo una visione invertita rispetto alla proiezione precedente.
Tuttavia, in questa configurazione si osservano **pareti ventricolari differenti**: mentre nella proiezione precedente si analizzava il **setto inferiore**, qui vengono evidenziati il **setto anteriore** e la **parete posteriore** del ventricolo sinistro.
##### Proiezione sottocostale (subcostale)
###### Indicazioni e tecnica di esecuzione
La **proiezione sottocostale** è particolarmente utile nei pazienti **pediatrici**, poiché consente di visualizzare in modo chiaro l’intero **setto interventricolare** e le eventuali **comunicazioni interatriali o interventricolari**.
Negli **adulti**, invece, questa proiezione è impiegata principalmente per:
- Valutare la presenza di **versamento pericardico**;
- Analizzare il **setto interatriale**, verificando eventuali difetti (PFO, DIA);
- Studiare la **vena cava inferiore** e la sua variazione con gli atti respiratori.

Per l’esame, il **paziente** viene posizionato **supino**, con le **gambe flesse** e il trasduttore orientato **verso la spalla sinistra**.
###### Elementi anatomici rilevabili
In questa proiezione si distinguono chiaramente:
- **Ventricolo sinistro (VS)**
- **Atrio sinistro (AS)**
- **Ventricolo destro (VD)**
- **Atrio destro (AD)**

In alcuni casi si può riscontrare la presenza di **versamento pericardico**, qui indicato come “versa destro”.  
Il versamento può variare in entità e organizzazione:
- **Versamento non tamponante:** non determina compromissione emodinamica significativa;
- **Versamento con inizio di organizzazione:** il fluido pericardico presenta aree più dense, indice di possibile cronicizzazione o fibrina in formazione.
#### Studio della vena cava inferiore e delle vene sovrastanti
Ruotando il trasduttore in senso appropriato, è possibile visualizzare la **vena cava inferiore (VCI)**, che confluisce nell’atrio destro.  
Dalla VCI si possono osservare anche le **vene epatiche**, che si immettono nel suo tratto terminale.
L’analisi della vena cava inferiore è utile per la valutazione **indiretta della pressione atriale destra**:  
una VCI dilatata e poco collassabile durante l’inspirazione suggerisce un incremento della pressione venosa centrale.
#### Proiezione sovrasternale
La **proiezione sovrasternale** consente di esplorare i **grossi vasi toracici**.  
In particolare, è possibile identificare:
- **L’arco aortico**
- Le sue principali diramazioni: **tronco brachiocefalico**, **carotide comune sinistra**, e **succlavia sinistra**.

Questa proiezione è utile per evidenziare **anomalie congenite dell’aorta**, **coartazioni**, o **dilatazioni aneurismatiche**.
#### Analisi della cinesi segmentaria
##### Principi di valutazione
L’esame ecocardiografico consente di studiare la **cinesi segmentaria del ventricolo sinistro**, ovvero la capacità dei vari segmenti miocardici di contrarsi in modo sincrono e coordinato.
Le proiezioni fondamentali utilizzate a questo scopo sono:
- **Quattro camere (A4C)**
- **Due camere (A2C)**
- **Tre camere (A3C)**

In ciascuna vista vengono analizzate le pareti ventricolari per identificare eventuali **ipocinesie**, **acinesie** o **discinesie** indicative di danno miocardico ischemico o cicatriziale.
##### Identificazione delle aree ipo/acinetiche
Nel caso analizzato, si osserva un’alterazione nella **parete inferiore** e nella **parete inferolaterale**, con una **contrazione ridotta** rispetto al resto del ventricolo.  
Al contrario, la **parete anteriore** presenta un movimento più efficace e un maggiore **ispessimento sistolico**.
Per valutare correttamente la cinesi, non basta un’unica proiezione:  
è necessario confrontare i segmenti in tutte le viste apicali per definire l’estensione e la gravità della disfunzione.
##### Scala di valutazione della cinesi
La contrazione segmentaria può essere classificata mediante un punteggio numerico:
- **1** → Cinesi normale
- **2** → Ipocinesia (contrazione ridotta)
- **3** → Acinesia (assenza di contrazione)
- **4** → Discinesia (movimento paradosso, rigonfiamento in sistole)

Il **punteggio globale della cinesi** (WMSI, _Wall Motion Score Index_) si ottiene come media dei punteggi dei vari segmenti analizzati.
dove $S_i$​ rappresenta il punteggio del segmento i-esimo, e n il numero totale di segmenti valutati.
Un valore di WMSI > 1 indica una funzione ventricolare compromessa.
