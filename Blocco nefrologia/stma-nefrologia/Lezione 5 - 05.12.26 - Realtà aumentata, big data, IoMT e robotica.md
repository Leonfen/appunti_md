## Ulteriore proposta di progetto: la panoramica dei software

La docente introduce un'altra idea che può essere utilizzata come argomento del progetto. Essa può essere recepita come una variante dell'argomento relativo ai dataset, ma riguarda i **software** che vengono utilizzati per un determinato obiettivo. Nel corso sono stati presentati i software, le metodiche e gli approcci impiegati sia per la ricostruzione tridimensionale di una regione anatomica sia per i modelli computazionali, cioè i modelli **CFD** (_Computational Fluid Dynamics_, fluidodinamica computazionale).

Un possibile approccio per realizzare il progetto consiste quindi nel valutare quali software vengono utilizzati per un determinato obiettivo, ad esempio per la ricostruzione tridimensionale di regioni anatomiche a partire da immagini oppure per la fluidodinamica computazionale. A valle di questa panoramica occorre analizzare quali di questi software siano stati applicati nel contesto clinico nefrologico e quali risultati abbiano ottenuto. I risultati possono essere valutati, ad esempio, in termini di precisione e di accuratezza della ricostruzione delle immagini tridimensionali, oppure in termini di validazione dei risultati per quanto riguarda i modelli CFD.

Anche in questo caso, dunque, è necessario realizzare dapprima una panoramica dei software esistenti che risolvono una problematica clinica; si può poi utilizzare, se è stata pubblicata, una review. La cosa importante è che, dopo la panoramica e la descrizione dei software, si individui se questi siano già stati applicati nel contesto clinico nefrologico.

La docente spiega che l'idea le è venuta in mente ripensando sia al software utilizzato in ambito di ricostruzione di immagini 3D, di cui ha parlato (**3D Slicer**), sia al software che gli ingegneri, almeno il suo gruppo di ingegneria, utilizzano per le simulazioni di fluidodinamica computazionale. Ha quindi pensato che potrebbe essere opportuno analizzare, con un approccio critico, i software che possono essere adottati per la risoluzione di un problema (ad esempio la ricostruzione 3D) e che siano stati già validati, oppure no, nei contesti clinici nefrologici.

## Indicazioni per l'elaborazione del progetto

Nell'elaborazione del progetto si deve tenere a mente il percorso illustrato nella seconda slide, articolato in cinque punti, cioè nelle fasi che possono essere utilizzate per costruire il lavoro.

⭐ Questi cinque punti devono essere assolutamente presenti nel progetto; poi ciascuno può concentrarsi di più su un aspetto piuttosto che su un altro.

1. **Problema clinico**: rappresenta l'obiettivo dello studio. Nell'introduzione dell'articolo scientifico si trova l'esigenza diagnostica o assistenziale che si vuole affrontare e per la quale si vuole trovare una soluzione grazie all'integrazione della tecnologia.
2. **Tecnologia scelta**: deve essere necessariamente una tecnologia innovativa. Può trattarsi di un software, di un dataset o di un approccio di intelligenza artificiale; la docente ha detto «tecnologia e algoritmo di AI», quindi la scelta di una non esclude necessariamente le altre (le quattro possibilità indicate).
3. **Applicazione clinica**: ⭐ è l'aspetto più importante, nel senso che la tecnologia o l'applicazione deve essere calata nel contesto nefrologico. Se non è già stato fatto, cioè se la tecnologia ha entusiasmato lo studente ma non esiste ancora un'applicazione validata in questo contesto, allora deve costruirla lo studente stesso: in base alle proprie conoscenze e competenze cliniche si valuta la possibile applicazione di quella tecnologia, quali ne sarebbero i vantaggi, quali i limiti, e come si vedrebbe l'applicazione di questa tecnologia nel contesto nefrologico[^1].
4. **Risultati**: anche in questo caso, se ci sono, meglio. Presuppone che i risultati siano presi da un articolo scientifico oppure siano stati ottenuti dallo studente nel proprio contesto. Ciò significa che, se si è applicato un algoritmo di intelligenza artificiale su un dataset[^2], si sono forse raggiunti dei risultati. Essi possono provenire da un'analisi statistica tradizionale o da un'analisi più spinta; in ogni caso devono essere risultati che permettano di capire come procedere in un'eventuale prospettiva futura relativa al problema.
5. **Limiti e criticità**: è un aspetto che deve essere considerato, partendo dai limiti per proporre prospettive future, soluzioni e possibilità di miglioramento.

### Fusione di dati provenienti da popolazioni diverse

Un gruppo di studenti ha riferito di aver trovato, nelle ricerche relative al progetto, due dataset distinti e non appartenenti agli stessi pazienti: uno sul fundus retinico e l'altro su problematiche renali. Nelle fonti avevano trovato un modo per realizzare un _fusion layer_ fra i due, ma non sapevano se fosse corretto implementarlo né se fosse accettato, trattandosi di dati di pazienti diversi.

La docente risponde che questo rappresenta un limite, perché si parte da due fonti differenti e si effettua il _merge_ di dati provenienti da due prospettive diverse: è quindi una **forzatura**. Si partirebbe da due popolazioni differenti, la prima appartenente a una categoria o a un aspetto clinico e la seconda a un altro, con età, coorti e categorie cliniche diverse. I risultati verrebbero comunque inficiati da questo bias, già presente in partenza come ipotesi di lavoro; per questo la docente non consiglia di procedere in questo modo. In alternativa si può cercare un dataset simile dal punto di vista clinico, cioè con problematiche analoghe.

Gli studenti propongono di lasciare da parte l'analisi del fundus per estrarre variabili come le alterazioni dei vasi, e di concentrarsi esclusivamente sull'aspetto nefrologico per predire l'evoluzione del rischio renale e di insufficienza renale. La docente approva, e chiede se non si possa applicare una stessa metodologia o uno stesso approccio a due dati differenti. Gli studenti confermano che era una delle opzioni: costruire due _proof of concept_ diversi, uno per le immagini retiniche e uno per i dati renali.

La docente giudica questa soluzione più concreta e più accurata dal punto di vista scientifico, mentre il _merge_ dei dati non è a suo parere un metodo di analisi scientificamente accurato. Si può quindi applicare la stessa metodologia, lo stesso approccio e lo stesso algoritmo a due dati differenti. È possibile scegliere se realizzare un progetto individuale oppure presentare un progetto su entrambi, accomunato dall'algoritmo e dalla metodologia: questa seconda opzione ha più senso. Dai risultati ottenuti applicando la stessa metodologia si possono inoltre trarre valutazioni, ad esempio se un dataset fosse più adatto a quella determinata metodologia, oppure se i risultati siano stati meno performanti su un dataset rispetto all'altro, con tantissime possibili considerazioni. La scelta è personale; per la docente le due soluzioni sono equivalenti: o si realizza un progetto congiunto che propone l'applicazione dello stesso metodo ai due dataset, oppure si realizzano due progetti individuali.

## Realtà aumentata, virtuale e mista: difficoltà di applicazione clinica

Riprendendo gli approcci di realtà virtuale, aumentata e mista visti il giorno precedente, la docente chiede agli studenti se abbiano osservazioni: se qualcosa li abbia incuriositi, se vorrebbero applicarlo anche all'ambito nefrologico, se qualcosa appaia più difficile da applicare, se ci sia una tematica da approfondire nel contesto clinico o una invece giudicata troppo difficile da realizzare concretamente per limiti di tempo, di risorse umane o di risorse economiche. Uno studente richiama la formazione ad hoc, oltre ai tempi, ai costi e alla sostenibilità.

La docente osserva che, nonostante il concetto di realtà aumentata, virtuale e mista sia diffuso da moltissimi anni, le tecnologie di realtà **aumentata** e **mista**, che sono le più complesse anche dal punto di vista dell'implementazione algoritmica, faticano ad essere applicate nei contesti clinici. Occupandosi, insieme ad altri gruppi di ingegneri, non solo della ricostruzione tridimensionale di immagini di regioni anatomiche ma anche dell'implementazione di soluzioni richieste dai clinici, la docente si rende conto che, per quanto siano utilissime in determinati contesti, queste tecnologie faticano ancora ad essere applicate.

Le ragioni sono diverse. Innanzitutto esiste un **gap di visione**: i clinici hanno la necessità di avere contezza dell'affidabilità e dell'accuratezza dei risultati e dell'applicazione di una determinata tecnologia, e sono perciò molto rigidi, a buona ragione, su ciò che è certificato, documentato e validato. Dall'altra parte c'è il gruppo dei bioingegneri, cioè degli esperti del settore, che fatica a comunicare con i clinici (la docente si riferisce ai clinici un po' più anziani, perché quelli moderni si prestano molto di più a questa interfaccia e a questo scambio di competenze). C'è dunque un **gap di competenze**: non è una critica, ma una difficoltà ad interfacciarsi con competenze differenti. Quando si parla di applicazione di una tecnologia in ambito clinico e medico ci devono essere garanzie e certificazioni, e queste richiedono costi e tempi molto lunghi per essere acquisite.

Chi voglia approfondire un argomento di questo tipo si accorgerà che tutte le soluzioni create, anche da gruppi di ricerca molto importanti, non hanno ancora ottenuto la certificazione: nonostante gli sforzi della comunità scientifica, questo passaggio necessario per poter applicare la tecnologia in ambito clinico non viene ancora raggiunto. I motivi sono tanti. Per ottenere la validazione, ad esempio per un software di ricostruzione tridimensionale da immagini di risonanza magnetica o da TAC, occorrono risultati su un quantitativo di immagini elevatissimo: occorre consentire la ricostruzione di diverse regioni anatomiche provenienti da dati acquisiti in diverse strutture cliniche e in diversi centri, e ciò presuppone costi e tempi elevati. Spesso, quindi, anche se le soluzioni sono ottimali e performanti, non raggiungono la validità clinica.

Questo è un aspetto che per un ingegnere è frustrante: si arriva al **prototipo** dopo anni di implementazione e di progettazione, ma per essere applicato in ambito clinico il prototipo deve essere validato. Il passaggio tra prototipo e validazione clinica è, per diversi modelli, l'aspetto più difficile, perché rendere clinicamente valida una tecnologia o un software presuppone moltissimi risultati validati, e questi risultati richiedono tempo e risorse umane dedicate.

La docente porta un esempio personale: si è occupata di tecnologia anche in ambito logopedico, affrontando l'uso di algoritmi e di app per il riconoscimento del parlato, ad esempio nei bambini che hanno difficoltà a pronunciare una parola. Anche in quel caso gli ingegneri volevano realizzare un'app per seguire anche da casa questi bambini; se manca la validazione clinica degli strumenti, il logopedista dice che lo strumento è bellissimo e può anche aiutare, ma non presentando la validazione clinica lo considera solo un supporto, e ne vede i risultati sempre con un certo grado di inaffidabilità[^3][^4]. Molte soluzioni che la docente ha fatto testare direttamente erano in questa situazione: erano stati trovati applicativi, alcuni gratuiti e altri con versioni di prova, ma leggendo la documentazione ci si è resi conto che molti, pur essendo stati utilizzati, in realtà non avevano qualità certificata.

⭐ La validazione è dunque un aspetto importante: chi volesse realizzare un progetto sulla panoramica dei software utilizzati se ne renderà conto e potrà usarla come criterio di paragone, evidenziando se queste soluzioni abbiano avuto una certificazione e una validazione clinica oppure no.

## Internet of Medical Things (IoMT)

L'altro pilastro che regge l'approccio della medicina 4.0 è il cosiddetto **Internet of Things**, l'Internet delle cose. La «M» aggiunta indica _Medical_, perché in questo contesto si trattano le applicazioni della tecnologia nel contesto clinico: si utilizza quindi l'acronimo **IoMT** (_Internet of Medical Things_), l'internet delle cose mediche.

> [!info] Definizione L'**Internet of Things** è letteralmente l'internet delle cose, cioè l'insieme dei dispositivi connessi tra di loro. In ambito medico si tratta di dispositivi medici progettati per raccogliere informazioni e dati, che vengono poi trasferiti tramite collegamenti internet alle infrastrutture cliniche, ai centri di ricerca e ai professionisti del settore. I dispositivi sono implementati per produrre, raccogliere, elaborare e condividere dati clinici in tempo reale.

Il termine è diffuso non solo nel contesto clinico ma anche in altri contesti della vita quotidiana. Grazie a questo approccio i dati vengono raccolti dai dispositivi in rete e trasmessi alle strutture di riferimento, in questo caso ai centri di ricerca e alle strutture ospedaliere. La definizione abbraccia molti dispositivi: smart device, letti intelligenti, smartwatch, cartelle cliniche elettroniche digitali, carrozzine intelligenti. È previsto inoltre il riferimento a un **cloud**, cioè a un centro per la raccolta dei dati e per il trasferimento di questi dati ai centri diagnostici e alle strutture sanitarie.

### Esempio di applicazione e discussione con gli studenti

La docente chiede agli studenti dove vedano applicato concretamente il concetto di Internet of Things nella loro pratica clinica quotidiana. Si individua l'esempio dello smartwatch, che raccoglie al polso dati biomeccanici, di frequenza cardiaca e di saturazione. Si discute come tali dati vengano utilizzati, dove vengano trasmessi e a che cosa servano: possono essere usati per monitorare a distanza pazienti con una determinata problematica, trasmettendo i parametri a un centro, dove il medico può controllarli.

La docente riassume l'esempio: si è individuato un dispositivo (uno smartphone, uno smartwatch) per il monitoraggio di parametri di diversa natura (biomeccanici, fisiologici, legati alla frequenza cardiaca o a outcome specifici per quella determinata patologia). I dati vengono trasferiti tramite connessione a strutture sanitarie o di riferimento, che li elaborano e li valutano costantemente per capire se vi sia la possibilità di intervenire: si parla di diagnosi precoce, di modifica del trattamento terapeutico, oppure di pianificazione di un intervento chirurgico.

### L'elemento necessario: la velocità di connessione

Considerata la capacità di raccogliere dati da dispositivi di vario tipo e di trasferirli alle strutture sanitarie, la docente chiede quale sia l'elemento necessario perché l'approccio si completi in modo adeguato: i dispositivi indossabili si possono recuperare, ma quale elemento serve affinché ci sia trasmissione dei dati, monitoraggio costante, recupero e utilizzo delle informazioni per il bisogno clinico finale? Uno studente osserva che tutti i dispositivi devono far parte della stessa rete, e che i dati devono essere archiviati, analizzati e trasmessi; il problema è la velocità di connessione e di trasferimento dei dati.

La docente conferma: il problema fondamentale è la **velocità di connessione**, sia nelle strutture ospedaliere sia nelle strutture domestiche in cui si utilizzano i dispositivi per trasferire ai contesti clinici i dati raccolti. Se si pensa a un anziano che vive in un contesto come quello del paese della docente, dove la connessione a internet è scarsa, in tali contesti l'applicazione di questo approccio richiede velocità di trasmissione che spesso non sono garantite; il suo paese è, come tanti altri dell'entroterra[^5], un luogo in cui queste situazioni sono all'ordine del giorno. L'approccio è dunque molto buono dal punto di vista teorico, ma ci si chiede quanto venga effettivamente utilizzato nei contesti reali: quanto serva per ottenere un monitoraggio temporale in tempo reale dei parametri di un paziente che, ad esempio, è allettato e non può spostarsi; quanto queste informazioni servano per pianificare un trattamento farmacologico; quanto si possa personalizzare la terapia sfruttando questi dati.

Anche questo potrebbe essere un argomento del progetto: una volta capito che cosa sia l'Internet of Things e valutati gli elementi che lo compongono, ci si può chiedere, come per la telenefrologia di cui si è parlato in precedenza, quanto sia recente, quanto sia applicato e se sia effettivamente utile nel proprio contesto. Ad esempio, calandolo nella realtà dell'ospedale di Cosenza: è presente? Si può utilizzare? È praticamente realizzato? La docente precisa di citare Cosenza solo come riferimento, senza voler sollevare alcuna problematica; la stessa cosa vale per altri contesti. L'approccio viene molto trattato dal punto di vista teorico, approfondito e presentato come elemento di innovazione, ma quanto viene concretamente calato nelle realtà sanitarie? A suo parere **pochissimo**. I limiti possono essere di natura diversa, ma ve ne sono di diversa natura che lo rendono poco applicabile nei nostri contesti.

### Esempio nefrologico: la dialisi peritoneale domiciliare connessa

La docente propone un esempio calato nel contesto nefrologico: la **dialisi peritoneale domiciliare connessa**. Il dispositivo connesso è un dispositivo elettromedicale che esegue la dialisi a domicilio e registra i dati del trattamento. Ha chiesto agli studenti se conoscano i dispositivi utilizzati per la dialisi a domicilio e se li abbiano mai visti.

Questa particolare problematica clinica, la dialisi a domicilio[^6], è garantita al domicilio del paziente da un dispositivo elettromedicale che ottiene gli stessi risultati che si otterrebbero nei centri sanitari e ospedalieri, ma può farlo da remoto. Il dispositivo registra i dati del trattamento e li trasferisce su una piattaforma digitale, la quale raccoglie e trasferisce i dati ricavati dal paziente che in quel momento sta effettuando la dialisi[^7]. I dati sono disponibili più o meno in tempo reale e danno un'indicazione su come si sta evolvendo il trattamento. I dati recuperati dal dispositivo biomedicale vengono quindi trasferiti a una piattaforma che li analizza e produce una sorta di reportistica; anche in questo caso, l'istante temporale a cui i dati vengono analizzati dipende da molti fattori. Dalla struttura clinica, cioè sanitaria, il personale (in questo caso il nefrologo) valuta a distanza la condizione e l'evoluzione dei dati e può intervenire se necessario. Se ci si rende conto che l'evoluzione di determinati parametri non è ottimale, si possono effettuare delle modifiche.

Occorre però immaginare che cosa accada se questo approccio viene applicato a un numero elevato di pazienti: si avrebbe una molteplicità di dati da analizzare e un monitoraggio da seguire in modo che non sempre è attivo. Dal punto di vista teorico si tratta senza dubbio di un approccio a supporto della clinica, ma nell'applicazione concreta non è altrettanto semplice[^8].

### Sicurezza dei dati e normativa NIS2

Un altro aspetto molto importante, e nella pratica quotidiana fortemente attenzionato, è quello della **sicurezza informatica**. Esiste una normativa di riferimento obbligatoria, con scadenza fissata a novembre 2026[^9], che obbliga le strutture sanitarie, gli ospedali ma anche le strutture pubbliche non sanitarie e le aziende ad adottare la normativa **NIS2**, che devono necessariamente prendere in considerazione per la protezione dei dati e per il rispetto dei parametri previsti.

La docente non si occupa di sicurezza, ma i colleghi del gruppo di ingegneria con cui collabora si occupano proprio della protezione dei dati. Le strutture sanitarie, in cui sono presenti i dati relativi alle persone, devono per obbligo adeguarsi a questa normativa, perché questo aspetto è importantissimo: i dati trasferiti entrano in una rete di collegamento che va dalla casa del paziente alla struttura sanitaria e alla piattaforma che gestisce il monitoraggio. Esiste quindi un percorso che i dati devono necessariamente compiere, e questo percorso li espone a minacce informatiche. Non avendo trattato questo aspetto, la docente precisa che, se qualcuno vuole approfondirlo, è assolutamente ben accetto.

## Big Data

Collegato al concetto di Internet of Things e a quello di _wearable_ (dispositivi indossabili) è il concetto di **Big Data**.

> [!info] Big Data Il termine è sentito in altri contesti, ad esempio quello del marketing[^10]. In ambito sanitario indica un quantitativo elevato di informazioni provenienti da dispositivi di diversa natura. Queste informazioni digitali sono caratterizzate dalle cosiddette **3V**: **velocità** (di generazione e di trasmissione dei dati), **varietà** (dati e informazioni multimodali, cioè provenienti da fonti differenti e quindi dati differenti da analizzare) e **volume** (quantitativo elevato di informazioni).

Fino a qualche anno fa il concetto di Big Data non esisteva. Si è diffuso perché sono stati fortemente adottati i dispositivi wearable per il monitoraggio di diversi parametri: questi dispositivi hanno la capacità di raccogliere un quantitativo elevato di informazioni digitali di natura differente, una mole di informazioni elevata, a una velocità di generazione e di trasmissione che prima non si immaginava neppure.

Il forte interesse per i Big Data deriva dal fatto che tutti gli algoritmi di intelligenza artificiale e di machine learning devono basarsi su un quantitativo di dati elevato per poter essere validati. I gruppi di ricerca che devono testare e validare un algoritmo appena implementato si basano sui Big Data, cioè su dati che forniscono un quantitativo elevato di informazioni di natura differente, e li sfruttano per fare validazioni, ossia test, su algoritmi innovativi, di nuova introduzione. Questi dataset sono talmente comuni che si possono trovare associati a pubblicazioni su qualsiasi argomento, comprese le tematiche cliniche che si vanno a cercare.

### Esempio di dataset pubblico sulla dialisi peritoneale

La docente ha cercato in rete se esistesse qualcosa in termini di condivisione di dati nell'ambito della dialisi peritoneale. Ha trovato una pubblicazione, validata dalla comunità scientifica e reperibile su Scopus, uscita su una rivista di riferimento in ambito clinico[^11], che offre anche un **dataset**. Si tratta di un dataset molto semplice, non di Big Data, ma è un esempio in scala ridotta di quanto detto.

Questo gruppo di ricercatori ha pubblicato e messo a disposizione un dataset clinico di outcome provenienti da due approcci, la dialisi territoriale[^12] e l'emodialisi. Nel grafico, uno dei due approcci è rappresentato in un colore[^13] e l'emodialisi in blu. Gli output considerati sono le complicanze a 30 giorni, la batteriemia a 30 giorni e la sopravvivenza a un anno: sono dati semplici, ma messi a disposizione. Sono calcolati su **178 pazienti**, di cui 96 trattati con un approccio e 82 con l'altro. I gruppi che hanno raccolto questi dati li mettono a disposizione della comunità.

Per conoscere la modalità con cui i dati sono stati raccolti si può fare riferimento alla metodologia descritta nell'articolo, ma i dati possono essere utilizzati anche per un'analisi più spinta, di diverso tipo, ad esempio per valutare l'influenza di un parametro piuttosto che di un altro.

### Studio retrospettico e studio monocentrico

Lo studio è definito **retrospettico** perché valuta ciò che è avvenuto nel passato: dall'inizio dello studio si verifica che cosa sia successo nei dati raccolti precedentemente all'inizio dello studio. Quando si trova indicato uno studio retrospettivo monocentrico, ci si rende conto che l'analisi è stata fatta su dati raccolti precedentemente; ed è inoltre **monocentrico**, cioè svolto in un'unica struttura.

> [!warning] Il limite dello studio monocentrico Uno dei limiti all'applicabilità e alla validazione di un algoritmo è proprio il fatto che lo studio sia monocentrico. Affinché un algoritmo possa essere validato deve recuperare informazioni ed essere efficiente anche su dati provenienti da centri differenti, perché esiste un'**eterogeneità** nell'acquisizione.

Ad esempio, se si valida un algoritmo soltanto sulle immagini di risonanza magnetica acquisite dal centro di Germaneto con una certa risoluzione[^14], è molto probabile che, applicandolo e validandolo su risonanze o TAC acquisite a Cosenza, il sistema fallisca: la validazione è stata interna, cioè monocentrica, applicata solo ai dati e alle immagini di quel centro, e manca la **validazione esterna**, cioè il riscontro in termini di validazione sui dati acquisiti in altri centri.

Anche in questo caso è possibile analizzare dati raccolti da gruppi di ricercatori che hanno già condotto un'altra analisi ma li mettono a disposizione. Leggendo il dataset, che si trova come riferimento all'interno dell'articolo, viene richiesto solo ed esclusivamente di utilizzare i dati citando lo studio da cui provengono, cioè l'articolo scientifico.

## Machine learning

La docente procede più rapidamente su questo argomento perché il contesto dell'intelligenza artificiale e del machine learning è sentito costantemente da molti anni. Il **machine learning** è una branca dell'intelligenza artificiale che valuta l'apprendimento dai dati, cioè la capacità di predire pattern all'interno di una grande quantità di dati. L'idea dell'applicazione degli algoritmi di machine learning è quella di conferire un carattere **predittivo**: fino all'introduzione di questi algoritmi si facevano analisi anche molto accurate sui cambiamenti dei dati, ma la capacità di predire e di identificare pattern difficilmente riconoscibili all'interno di una grande quantità di dati si è risolta in maniera adeguata solo con l'introduzione e l'applicazione del machine learning.

### Dati etichettati e addestramento

Si può trasferire il discorso al caso delle immagini. Si fornisce all'algoritmo di machine learning un quantitativo di immagini **etichettate**. La docente chiede agli studenti se abbiano già sentito parlare di dati etichettati: significa che è stata assegnata un'etichetta a una categoria di questi casi. Se si dice all'algoritmo di machine learning che gli si danno in ingresso immagini del cervello appartenenti a due categorie, una di soggetti sani e una di soggetti patologici (ad esempio con malattia di Parkinson), e gli si specifica già che i dati appartengono a due categorie, si ha la tipologia di dati etichettati.

> [!info] Dati etichettati Quando i dati sono già categorizzati e quindi etichettati, l'algoritmo di machine learning si **addestra**: apprende tutte le caratteristiche che distinguono quelle immagini (ad esempio i livelli di grigio nei voxel e tutte le caratteristiche che distinguono i soggetti sani dai pazienti neurologici).

Quando poi si fornisce all'algoritmo un dato che non ha mai visto, cioè un'altra immagine che non rientra nell'insieme di dati utilizzati per l'addestramento, l'algoritmo, se è stato addestrato bene, ha acquisito tutte le informazioni e le caratteristiche distintive di una categoria rispetto all'altra. In base a quanto ha imparato dall'analisi dei dati può quindi classificare la nuova immagine come sana oppure patologica, con un livello di accuratezza che deve essere il più alto possibile per ottenere una validazione in ambito clinico.

Avere dati etichettati significa partire avvantaggiati, perché si deve disporre di un dataset di immagini per le quali si hanno già le informazioni sano/patologico. Può però capitare di avere un quantitativo elevatissimo di dati di cui non si conosce la categoria di appartenenza, cioè non si sa se si tratti di soggetti sani o patologici: esistono allora algoritmi che hanno la capacità di identificare pattern da soli, senza che venga fornita loro l'informazione iniziale sulla categoria.

### Perché il machine learning è importante in ambito nefrologico

Il machine learning è importante nel contesto nefrologico innanzitutto perché permette di analizzare i dati in maniera accurata, cioè dati complessi provenienti da diverse fonti, individuando pattern e correlazioni che non sono immediatamente visibili all'occhio umano. Costituisce quindi un supporto per identificare caratteristiche non immediatamente visibili. Per esempio, esistono modelli di machine learning in grado di riconoscere variazioni minime nei parametri di laboratorio che indicano un peggioramento della funzione renale.

⭐ È un aspetto molto importante, già visto la volta precedente: è necessario intervenire precocemente e quindi identificare un eventuale peggioramento. Per evitare una tardiva individuazione del danno si possono applicare modelli di machine learning per individuare la **categoria di rischio**: il modello può indicare che, se i dati proseguono in un certo modo, il peggioramento ha una determinata probabilità. Questo lo possono fare gli algoritmi di machine learning.

Diagnosi precoce, personalizzazione delle cure e monitoraggio dei parametri sono concetti già visti all'inizio del corso; la capacità predittiva, cioè di predire il rischio, è una capacità intrinseca al concetto di machine learning. Si può ad esempio applicare un modello di machine learning:

- al rischio di insufficienza renale acuta (molti studenti lo hanno trattato nei progetti degli anni precedenti);
- alla stima della progressione della malattia renale cronica;
- all'identificazione precoce dei pazienti a rischio, che è un altro importante aspetto di previsione.

Si può costruire una sorta di categorizzazione dei pazienti che possono rispondere in un certo modo, creando quasi una sorta di modello digitale con una percentuale di rischio. Ciò che è stato visto il giorno precedente sulla creazione di modelli digitali si può quindi trasferire anche qui, applicando i modelli di machine learning. Un altro vantaggio è la **personalizzazione della terapia**, che consente di intervenire prima che si instauri un danno irreversibile.

### Supporto alla diagnosi per immagini

Anche in questo caso[^15] la tecnologia e gli algoritmi non devono essere considerati come entità sostitutive della clinica, ma utilizzati come **supporto** all'expertise clinica[^16]. Possono servire a individuare automaticamente lesioni e masse tumorali, a distinguere i tessuti[^17] e a migliorare la precisione e la velocità della diagnosi radiologica.

La docente lavora in un contesto di imaging, in una struttura denominata Centro di ricerca di neuroscienze, dove si applicano metodologie di neuroimaging per valutare patologie, soprattutto i disordini del movimento e in particolar modo il Parkinson. Per questa esperienza si rende conto che l'applicazione degli algoritmi deve essere sempre intesa come supporto all'expertise clinica e non come sostitutivo, perché anche gli algoritmi più performanti hanno sempre bisogno dell'**expertise clinica** che li guida, che li sa utilizzare e che integra quanto vede nelle immagini. ⭐ L'algoritmo va quindi inteso solo ed esclusivamente come supporto e come integrazione della clinica[^18].

### Ottimizzazione dei trattamenti e della gestione clinica

Anche in questo caso si possono monitorare l'efficacia dei trattamenti[^19] dietetici e farmacologici, ottimizzare la gestione dei pazienti in trattamento e suggerire strategie terapeutiche personalizzate: ancora una volta, quindi, la **personalizzazione**.

## Robotica e pianificazione degli interventi chirurgici

L'ultimo pilastro di cui la docente vuole parlare è quello della **robotica** e della tecnologia per la gestione e la pianificazione dei tempi chirurgici. Trattando questo approccio, la docente si è chiesta quale fosse, dal punto di vista tecnologico, la migliore applicazione della tecnologia nel contesto nefro-urologico, e si è soffermata sul **robot da Vinci**, il robot chirurgico utilizzato anche all'ospedale di Cosenza. Esso rappresenta l'integrazione perfetta tra tecnologia, contesto clinico e formazione del personale, cioè la necessità di formare il personale all'uso di questa strumentazione.

Ha chiesto agli studenti se l'avessero visto, ne avessero sentito parlare o lo avessero utilizzato. Gli studenti spiegano che i tirocini si svolgono al termine di ciascun corso (ad esempio, nel semestre in corso, in ortopedia e in nefrologia); alcuni riferiscono di non essere stati autorizzati ad avvicinarsi alla strumentazione, mentre altri hanno avuto l'occasione, in un'attività extra, di assistere a un intervento con questo sistema.

La docente spiega di parlare di norma poco della strumentazione robotica in questo corso, perché quando descrive un sistema associa sempre una parte più tecnica e una pratica. Per intenderci, nel corso di tecnologia per gli studenti di fisioterapia è andata in sede, ha descritto la strumentazione utilizzata per la teleriabilitazione e poi l'ha fatta usare agli studenti, in modo da trasferire insieme l'aspetto teorico e l'aspetto pratico, cioè l'applicazione concreta. In questo caso non è stato possibile; mostrerà quindi un video che ripercorre le caratteristiche tecniche del dispositivo. Al termine chiederà a chi lo ha già visto quale sia l'aspetto più importante rimasto dalla propria esperienza; chi non ha avuto esperienza potrà rendersi conto, guardando il video, se si tratti effettivamente di un'integrazione perfetta di tecnologia applicata al contesto clinico, come la docente lo sta descrivendo, e si discuteranno poi le eventuali prospettive future.

### Robot collaborativo

Il sistema robotizzato rientra nella categoria dei **robot collaborativi**, richiamando le prime slide in cui si è parlato di automazione e di robotica collaborativa. È un robot collaborativo perché necessita della **supervisione umana**: c'è sempre l'intervento dell'équipe sanitaria che utilizza il sistema e interagisce con esso. Non si tratta quindi di un concetto di automazione completa, perché è sempre necessario il supporto di un chirurgo che si posizioni alla console[^20] e interagisca con il sistema robotizzato: la procedura non è effettivamente automatizzata, ma richiede sempre l'intervento umano a contatto.

### Evoluzione dei modelli

La docente illustra la cronologia dei modelli fornita dalla casa produttrice del sistema, che è **Intuitive Surgical**[^21], azienda fondata in California nel 1995, che ha introdotto il primo modello nel 1999: non si parla quindi di innovazione recentissima. Il primo modello è il da Vinci Standard del 1999, che negli stessi anni ha ottenuto l'approvazione della **FDA**, cioè una validazione clinica per l'utilizzo in ambito interventistico-chirurgico. Si parla quindi già di sistemi validati, che possono essere utilizzati in ambito clinico.

I dispositivi successivi, commercializzati nel 2006 e nel 2009, sono altri due tipi di dispositivi robotizzati[^22] con caratteristiche migliorative, ad esempio in termini di visualizzazione, con un miglioramento nel modello più recente rispetto al precedente[^23].

Quello che la docente ha analizzato non è neppure l'ultima versione: la versione presentata è quella a quattro bracci del 2014[^24], mentre le ultime pubblicazioni si riferiscono a un dispositivo ancora più innovativo, a **single port**, cioè con un unico accesso che contiene insieme i quattro bracci, che prevedono tre strumenti e una telecamera. La docente si è soffermata sul modello del 2014 perché i risultati validati nelle pubblicazioni riguardano anche questa metodologia.

### Componenti del sistema

Il sistema è strutturato in tre elementi: la **console chirurgica**, il **carrello paziente** (i quattro bracci robotici) e il **carrello di visualizzazione**, che non è propriamente una console ma una piattaforma di visualizzazione.

#### Console chirurgica

La console chirurgica è il cuore del sistema, il centro di controllo del sistema robotizzato. Viene posizionata fuori dal campo sterile[^25], e il clinico, cioè il medico esperto di quell'intervento chirurgico, posiziona gli occhi sulle lenti e utilizza i controller per muovere gli strumenti scelti per l'intervento. È presente anche una **pedaliera** che regola alcuni movimenti. Il sistema deve quindi coordinare tre tipologie di movimenti: i movimenti delle mani del chirurgo, quelli dei piedi (l'interazione con la pedaliera) e la gestione dell'aspetto visivo.

La visione ha una caratteristica **stereoscopica**: viene fornita la tridimensionalità degli oggetti. Un altro aspetto fondamentale è che, tramite i controller, viene ridotto di molto il **tremore fisiologico** delle dita dell'operatore: il sistema replica i movimenti delle dita dell'operatore riducendone il tremore fisiologico. La console è l'elemento chiave, il centro di controllo del sistema.

#### Visualizzazione

L'aspetto di visualizzazione può concentrarsi soltanto sull'immagine principale, oppure può essere impostata una visualizzazione affiancata[^26], che può essere spostata a lato o sotto e consente una modalità di visualizzazione differente. Può avere anche altri ingressi, quindi altre immagini, ad esempio immagini ecografiche o immagini relative al monitoraggio dei parametri. Ciò è molto importante perché, accanto alla visualizzazione tridimensionale di ciò che accade alle pinze utilizzate per l'intervento chirurgico, si possono vedere altre informazioni: si ha quindi un **contesto multimodale**, con informazioni provenienti da immagini di fonti differenti.

#### Carrello paziente e carrello di visualizzazione

Il **carrello paziente** gestisce i quattro bracci mobili: tre rappresentano gli strumenti e uno rappresenta la telecamera. Il **carrello di visualizzazione** è un altro elemento, distinto dalla console dove l'operatore posiziona le dita e utilizza i controlli: riproduce ciò che sta vedendo il chirurgo alla console, ed è utile agli altri operatori, cioè al personale che deve valutare ciò che sta accadendo durante l'intervento.

### Il video descrittivo del sistema

La docente mostra un filmato molto dettagliato che descrive le singole parti dello strumento, e poi si valuteranno vantaggi e svantaggi. Il contenuto del video è il seguente.

La tecnologia è utilizzata per effettuare interventi di chirurgia addominale principalmente in modo mininvasivo ed è strutturata in tre componenti. Il **carrello chirurgico** è la parte operativa collegata al paziente: resta sterile e su di esso è montata la strumentazione che serve a compiere l'atto chirurgico. Il **carrello video** serve all'acquisizione dell'immagine: un sistema con una telecamera tridimensionale acquisisce l'immagine del campo operatorio e la trasmette a un monitor destinato agli assistenti, ai chirurghi e agli specializzandi presenti in sala, e soprattutto crea un'immagine tridimensionale per la console chirurgica dove siede il chirurgo. La **console chirurgica** è la componente di controllo, per così dire il cervello della macchina: serve al chirurgo per effettuare il movimento e trasmetterlo sul paziente in modo più preciso e filtrato.

Lo strumentario ha una tecnologia chiamata **EndoWrist**, che permette al chirurgo di trasmettere e amplificare i movimenti del polso della mano. Gli strumenti hanno **sette gradi di libertà** e riescono quindi a trasmettere, in piccoli spazi all'interno di un addome comunque chiuso, anche movimenti complessi; permettono così al chirurgo di riprodurre la tecnica a cielo aperto, quindi quella tradizionale, in un contesto meno invasivo. Il movimento delle dita del chirurgo viene trasmesso sulla punta dello strumento e consente l'articolazione.

La telecamera ha un'asta rigida. Osservandola da vicino si nota, rispetto alle tecnologie esistenti, che ci sono **due canali visivi**: il doppio canale visivo permette la visione di un'immagine tridimensionale. La tecnologia prevede un chip sulla punta dell'endoscopio, che trasmette l'immagine attraverso il cablaggio sia al carrello video sia alla console. Nel corso degli anni si è cercato di rendere più autonomi sia il chirurgo al tavolo sia il chirurgo alla console.

Il componente operativo è composto da **quattro braccia operative**: ciò significa che il chirurgo può gestire sia la telecamera sia tre strumenti operativi, e questo rende il sistema diverso da qualsiasi altro tipo di chirurgia. Il chirurgo gestisce le braccia principali, cioè gli strumenti operativi che compiono l'atto chirurgico, mentre un'ulteriore braccia di supporto gestisce le trazioni e le esposizioni degli organi. Le braccia sono abbastanza snelle e possono essere posizionate agevolmente sull'addome, e gli strumenti sono abbastanza lunghi: ciò permette di fare chirurgia su qualsiasi tipologia di paziente, anche in caso di obesità.

La console è composta da un **visore stereo** in tre dimensioni: il chirurgo appoggia la testa ed è come se fosse immerso nel campo chirurgico. Inserisce le dita in appositi controlli, definiti _master_, e il movimento delle dita viene trasmesso fedelmente sulla punta dello strumento. Il sistema filtra automaticamente i tremori naturali della mano del chirurgo e scala il movimento fino a un rapporto massimo di **3 a 1**: il chirurgo si muove di 3 e lo strumento di 1, il che permette un incremento della precisione. Prendendo semplicemente le dita, il movimento della mano è trasferito alla punta dello strumento; si può ruotare, aprire, inserire. Tramite un pedale si gestisce la posizione, cioè ci si avvicina al campo operatorio; con il pedale laterale si gestisce invece un altro strumento operativo[^27] che può servire per prendere qualcosa, lasciarlo in una posizione e poi proseguire con il resto dell'intervento.

All'interno dello schermo si possono avere anche immagini ausiliarie del campo, ad esempio un ecografo oppure un esame diagnostico acquisito in precedenza: ciò permette al chirurgo di avere all'interno del campo visivo tutte le informazioni necessarie per compiere l'atto chirurgico. Dal bracciolo si ha accesso a tutte le informazioni relative al montaggio del sistema, agli strumenti utilizzati e alla telecamera, e se ne può controllare l'utilizzo quando si vuole.

Nella parte relativa alla formazione, il video mostra uno degli esercizi utilizzati per formare i chirurghi: si prendono degli anelli e si fanno scorrere su un binario cercando di non trazionarli, sfruttando tutta la libertà di movimento dello strumento. Normalmente gli strumenti utilizzati in chirurgia mininvasiva (laparoscopia tradizionale) non hanno la possibilità di articolare il polso, ma sono strumenti rigidi. Di conseguenza il chirurgo adatta la propria tecnica allo strumento[^28]. Con gli strumenti tradizionali si può solo ruotare, inserire, aprire e chiudere, mentre l'articolazione dello snodo non è possibile: per fare, ad esempio, un nodo, devono riadattare il movimento tramite il filo. Infine il video afferma che la curva di apprendimento su questo sistema è molto più rapida rispetto a quella della tecnologia mininvasiva tradizionale[^29].

### Discussione: vantaggi e applicazioni cliniche

La docente osserva che il video è dettagliato perché evidenzia le componenti e fa capire l'importanza della formazione del personale che utilizza il sistema. Chiede agli studenti quali osservazioni si possano fare, e in particolare dove vedano maggiore applicabilità clinica. Gli studenti indicano la **chirurgia mininvasiva**, e in particolare la chirurgia addominale. La docente chiede se esistano limiti, cioè interventi per i quali la tecnologia non sia applicabile, supponendo che la struttura ospedaliera disponga della strumentazione acquistata e funzionante, e quali siano le indicazioni per le quali sia maggiormente applicabile.

Nel confronto tra l'intervento tradizionale e l'intervento robot-assistito, la docente chiede in quali aspetti la tecnologia venga incontro, oltre alla mininvasività che è facilitata. Gli accessi sono praticamente pari al diametro degli strumenti (si parlava di circa 8 mm); nella laparoscopia tradizionale gli accessi sono più grandi. La docente chiede di quanto siano più grandi, per capire il vantaggio che la strumentazione offre in termini di invasività, confrontando ad esempio 8 mm con 15 o 20 mm; gli studenti ipotizzano un valore intorno ai 15-20.

Emergono i seguenti vantaggi, in base agli studi trovati sull'applicazione di questa tecnologia:

1. **Mininvasività**, con minori problematiche postoperatorie: le complicanze post-intervento sono notevolmente ridotte rispetto alla tecnica tradizionale.
2. **Modalità di intervento**: i movimenti consentiti dalla strumentazione sono molto diversi rispetto a quella tradizionale, con sette gradi di libertà (sette possibilità di movimento) e riduzione del tremore fisiologico.
3. **Visualizzazione**: la possibilità di una visione tridimensionale del campo operatorio, cioè una terza dimensione che nella laparoscopia tradizionale non si ha, e la possibilità di visualizzare contemporaneamente anche il contesto della regione anatomica tridimensionale e altre immagini.
4. **Gestione autonoma da parte del chirurgo**: il fatto che il chirurgo possa gestire sia le braccia operative sia il quarto braccio, quello della telecamera, in autonomia, senza doverlo affidare ad esempio a un assistente, può velocizzare l'intervento in termini di gestione del personale e di coinvolgimento del personale nello stesso intervento.

La docente precisa, aggiungendo un'informazione che gli studenti possono verificare, che gli ultimi articoli scientifici non trattano più il modello mostrato ma un altro modello con singolo accesso, chiamato da Vinci **single port**, in cui gli accessi dei quattro bracci mostrati sono inclusi in un unico accesso. Non ha valutato i limiti e i vantaggi di questa nuova tecnologia rispetto a quella mostrata, ma le valutazioni dei risultati più importanti sono state effettuate sul modello precedente.

### Caratteristiche principali del sistema

La docente riassume le caratteristiche più importanti del sistema robotizzato.

- **Visione tridimensionale con ingrandimento fino a 10 volte**: negli interventi che richiedono una definizione maggiore, la possibilità di ingrandire fino a 10 volte permette di visualizzare strutture o regioni molto piccole, con una qualità dell'immagine e una definizione dei dettagli superiori rispetto alla chirurgia laparoscopica convenzionale.
- **Compensazione del tremore fisiologico**: assicura maggiore stabilità durante l'intervento e compensa anche eventuali movimenti involontari. Per quanto un chirurgo possa essere bravo, è comunque una persona, e possono generarsi movimenti involontari e tremori che la strumentazione annulla; ne derivano maggiore stabilità e maggiore precisione nell'intervento.
- **Quattro bracci robotici intercambiabili**, che conferiscono flessibilità e precisione alle manovre chirurgiche.
- **Compatibilità con le altre principali tecnologie presenti nelle sale operatorie**: come visto, il sistema si può interfacciare con altri sistemi, con l'ecografo e con altri dispositivi che monitorano altri parametri. Questa caratteristica di compatibilità con altri dispositivi presenti nella struttura non è sempre scontata, perché spesso le case produttrici lo fanno apposta: creano il dispositivo e il software e dichiarano che non sono compatibili con determinati altri sistemi, in modo che, per renderli compatibili, si debba acquistare un ulteriore dispositivo di interfaccia. Questa modalità aperta di connessione con gli altri dispositivi è invece una scelta lungimirante, perché presuppone che il sistema si interfacci con altri strumenti e fornisca al chirurgo informazioni molto utili.
- **Bracci robotici/strumenti chirurgici** (quattro strumenti) con diametro compreso tra 8 e 12 mm, di tipologia **EndoWrist**, brevettata dalla casa produttrice, con **7 gradi di libertà**, cioè movimento su 7 assi, contro i **4** della laparoscopia tradizionale. Nell'esempio della sutura mostrato dal tecnico, l'intervento tradizionale poteva compiere solo alcuni movimenti, mentre con il da Vinci c'è la possibilità di una rotazione completa.
- **Intervento multiquadrante**: permette di operare su organi situati in diverse aree anatomiche senza dover riposizionare il paziente[^30].
- **Modularità**: ⭐ è un altro aspetto molto importante; si può prevedere un'ulteriore console operativa che permette a due chirurghi di operare in collaborazione, e ciò consente supervisione e una riduzione della curva di apprendimento.

### Domanda: integrazione con la ricostruzione tridimensionale

Uno studente chiede, richiamando l'esempio della risonanza magnetica discusso il giorno precedente (la visualizzazione dei vasi), se nessuno abbia mai sviluppato un'integrazione con il da Vinci per vedere i vasi presenti nella zona operatoria. La docente risponde che è una bella idea, cioè integrare nel da Vinci la ricostruzione tridimensionale ottenuta dalle risonanze magnetiche, ma che non l'ha ancora vista. Ciò che invece si fa è l'utilizzo di visori in interventi chirurgici, come nel video visto anche il giorno precedente: è una modalità di integrazione della realtà aumentata nei contesti interventistici chirurgici, ma non nella strumentazione robotica da Vinci. Molto probabilmente la visione stereoscopica è già sufficiente per quella categoria di interventi. Vedere anche la vascolarizzazione sottostante sarebbe sicuramente un elemento aggiuntivo, ma con questi interventi la visione stereoscopica fornita dallo strumento è già sufficiente.

### Limite principale: la formazione del personale

La formazione rappresenta, per così dire, uno scoglio. La docente invita a immaginare l'approccio di un clinico a questa strumentazione robotizzata, non solo in termini di età (altrimenti si farebbe un'osservazione banale): l'impostazione di un chirurgo di vecchio stampo, che ha la necessità di operare in un certo modo tradizionale, se si approccia a una strumentazione robotizzata come il da Vinci non trova una semplicità di interfaccia molto elevata.

La fase di formazione, quella mostrata nel video, nella quale si fanno compiere percorsi che simulano le manovre adottate negli interventi chirurgici, è necessaria e indispensabile, ma rappresenta anche, tra virgolette, un **limite**: comporta un costo di formazione del personale e un addestramento all'utilizzo della tecnica che, pur necessario, è un dispendio in termini di tempo e di costi[^31].

## Conclusione della lezione

La docente conclude la lezione avendo esaurito gli argomenti ipotizzati. Avrebbe fatto piacere estendere ad altri concetti, ad esempio altri sistemi robotizzati utilizzati in chirurgia[^32]. Se gli studenti hanno una particolare attenzione per un argomento da approfondire, la docente è a disposizione; molti degli argomenti trattati possono essere utilizzati per un percorso di tesi o per un approfondimento in termini di pubblicazione scientifica.

[^1]: ⏱ 0:6:31 – ultime parole sul contesto di applicazione poco chiare.

[^2]: ⏱ 0:7:3 – termine sul tipo di dataset/test non comprensibile.

[^3]: ⏱ 0:18:24 – frase poco chiara sul giudizio del logopedista.

[^4]: ⏱ 0:18:34 – parole finali confuse sull'affidabilità dei risultati.

[^5]: ⏱ 0:25:52 – termine geografico non chiaro ("dell'interlato positivo").

[^6]: ⏱ 0:29:9 – termini non chiari ("al dolicidio… per solo per la famigliazione").

[^7]: ⏱ 0:29:50 – frase interrotta sulla patologia e sui dati in tempo reale.

[^8]: ⏱ 0:31:44 – parola finale incerta ("non è così difficile").

[^9]: ⏱ 0:32:9 – data della scadenza detta in modo incerto (30 novembre / 3 novembre 2026).

[^10]: ⏱ 0:34:16 – parola incomprensibile prima di "marketing".

[^11]: ⏱ 0:37:8 – nome della rivista non chiaro ("Cross One").

[^12]: ⏱ 0:38:16 – termine "territoriale" riferito alla dialisi non chiaro.

[^13]: ⏱ 0:38:24 – nome del colore non comprensibile ("in Borgogna").

[^14]: ⏱ 0:40:47 – valore/aggettivo sulla risoluzione non chiaro ("risoluzione tolta").

[^15]: ⏱ 0:49:52 – inizio frase non comprensibile ("Supporto alla diagnosi per i matini").

[^16]: ⏱ 0:50:12 – frase confusa ("come un supporto come un dell clinica").

[^17]: ⏱ 0:50:12 – parole non chiare ("distinguere i tessuti per i nomadini").

[^18]: ⏱ 0:51:24 – frase finale non comprensibile ("ritenuto sull'arbitare").

[^19]: ⏱ 0:51:38 – termini non chiari ("trattamenti di eritici e parcavologici").

[^20]: ⏱ 0:57:22 – parole non chiare sulla console ("console di installamento").

[^21]: ⏱ 0:57:49 – nome dell'azienda trascritto male ("Alvin, Incident Sargica Luce").

[^22]: ⏱ 0:58:44 – nomi dei due dispositivi non chiari ("PCS-HT e PCSI").

[^23]: ⏱ 0:59:2 – nome del modello non chiaro ("VG6").

[^24]: ⏱ 0:59:16 – denominazione del modello del 2014 non chiara ("dottor del 2014").

[^25]: ⏱ 1:0:41 – parola sulla posizione rispetto al campo sterile non chiara ("unifuolo").

[^26]: ⏱ 1:2:45 – termine non comprensibile ("in value pro").

[^27]: ⏱ 1:9:23 – parole non chiare ("testo dancio operativo").

[^28]: ⏱ 1:11:12 – frase confusa sull'adattamento ("riadatta un elemento chirurgico allo strumento").

[^29]: ⏱ 1:11:55 – frase interrotta, motivazione non detta.

[^30]: ⏱ 1:22:58 – parole finali non chiare ("senza dover posizionare nel paziente e nel corpo").

[^31]: ⏱ 1:24:47 – ultime parole non chiare ("dati di comunicazione").

[^32]: ⏱ 1:25:31 – parola finale non comprensibile ("per linguaggi").