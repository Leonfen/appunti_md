# Dalla statistica alla scienza dei dati
La scienza dei dati integra tre grandi aree:
1. **Statistica**: si occupa di formulare ipotesi a partire da dati già noti.
2. **Analisi dei dati**: classifica e organizza le informazioni raccolte.
3. **Machine Learning**: permette agli algoritmi di scoprire autonomamente relazioni e regole nascoste nei dati.

La differenza tra statistica e analisi dei dati è relativamente intuitiva, mentre il confronto tra **statistica** e **machine learning** è più complesso.
## La statistica in ambito clinico
La statistica consente di formulare ipotesi sui dati di interesse clinico.  
Ad esempio, immaginiamo una popolazione di pazienti anziani. Possiamo voler valutare se esistono differenze significative tra maschi e femmine in relazione a determinati parametri (ad esempio valori di _heart rate_ o risultati di test prognostici).
L’ipotesi statistica viene verificata utilizzando un livello di significatività predefinito, ad esempio: $p < 0.05$
Se il valore di $p$ ottenuto dall'analisi è inferiore a 0.05, si conclude che la differenza osservata tra i gruppi è statisticamente significativa.
## Ruolo del machine learning
A differenza della statistica, che parte da ipotesi predeterminate e si basa su equazioni già definite, il **Machine Learning** costruisce autonomamente dei pattern a partire dai dati disponibili. Non si limita a confermare o smentire un’ipotesi, ma individua nuove strutture, regole o correlazioni che caratterizzano i dati clinici.
### Applicazioni in ambito medico
Nel contesto ospedaliero, l’intelligenza artificiale è ormai ampiamente utilizzata. Diversi reparti hanno adottato software di machine learning o si avvalgono di competenze specialistiche per analizzare grandi quantità di dati.
In cardiologia, ciò è particolarmente utile perché si dispone di numerose informazioni cliniche che possono essere elaborate per supportare la diagnosi e il trattamento. L’intelligenza artificiale consente di personalizzare la medicina:
- **Adattare la diagnosi al singolo paziente**
- **Definire un trattamento mirato**
- **Migliorare la precisione prognostica**

Questa prospettiva rappresenta un passo avanti verso una **medicina di precisione**, dove l’approccio non è più standardizzato, ma “tagliato e cucito” sulle caratteristiche individuali del paziente.
#### Competenze richieste e utilizzo degli algoritmi
Per poter sfruttare appieno le potenzialità dell’intelligenza artificiale in ambito medico e, nello specifico, nelle scienze tecniche di laboratorio in cardiologia, è necessario che il medico e il tecnico possiedano competenze specialistiche. Queste devono includere la capacità di distinguere tra diversi metodi di classificazione, come ad esempio gli **alberi decisionali** o le **macchine a vettori di supporto (SVM)**. Anche una piccola differenza tra un algoritmo e un altro può infatti influire sulla precisione diagnostica e sulla capacità predittiva.
## Origini dell'intelligenza artificiale
Il primo a interrogarsi sulla possibilità che una macchina potesse pensare come un essere umano fu **Alan Turing**, con il suo famoso test, noto come _Turing Test_. Egli si chiese se una macchina, dotata di precise caratteristiche architetturali, potesse realmente percepire l’ambiente esterno, elaborare le informazioni ricevute e giungere a conclusioni logiche.
Da quel momento è iniziato un percorso di ricerca che ha portato allo sviluppo dell’**intelligenza artificiale (IA)**. Oggi viviamo pienamente in quest’era, caratterizzata da grandi opportunità ma anche da limiti, soprattutto di natura etica.
### Tipi di intelligenza artificiale
Si distinguono due principali categorie di intelligenza artificiale:
1. **Intelligenza Artificiale Generale (AGI)**
    - È l’abilità teorica di una macchina di raggiungere capacità cognitive simili a quelle umane, inclusa la metacognizione, cioè la capacità di “pensare al pensiero”.
    - Un’IA di questo tipo potrebbe adattarsi a contesti differenti e fornire risposte cliniche complesse, ma al momento non esistono dispositivi realmente in grado di raggiungere tale livello.
2. **Intelligenza Artificiale Ristretta (ANI)**
    - È quella attualmente utilizzata nella pratica clinica.
    - Ha la capacità di svolgere un compito ben definito in modo estremamente accurato, spesso superando le prestazioni umane.
    - Esempi includono il riconoscimento vocale, la traduzione automatica, il riconoscimento delle immagini, fino alla segmentazione di masse tumorali nelle risonanze magnetiche. In alcuni casi, l’IA ha dimostrato performance diagnostiche superiori a quelle del medico umano.
### Struttura dell'intelligenza artificiale
L’intelligenza artificiale può essere descritta attraverso diversi livelli funzionali:
1. **Strato infrastrutturale (verde)**
    - È la base hardware necessaria per l’acquisizione dei dati.
    - Comprende dispositivi come cartelle cliniche elettroniche e _wearable devices_ (braccialetti, orologi intelligenti, sensori) che raccolgono parametri fisiologici come temperatura corporea, sudorazione e attività fisica.
2. **Strato cognitivo (azzurro)**
    - È il livello in cui i dati acquisiti vengono percepiti, elaborati e organizzati.
    - Comprende processi di _data processing_ e di estrazione delle informazioni.
3. **Strato decisionale**
    - È il momento del _decision making_, ovvero quando l’intelligenza artificiale trae una conclusione clinica sulla base dei dati analizzati.
4. **Strato applicativo**
    - È la fase in cui l’IA viene applicata a specifici settori: dal cyberspazio, alle scienze dei dati, fino alle discipline mediche.
    - Nel nostro caso, l’applicazione riguarda la **cardiologia**, dove i dati vengono utilizzati per diagnosi, prognosi e monitoraggio personalizzato dei pazienti.
#### Approccio paziente-centrico
Uno degli sviluppi più significativi dell’IA in medicina è la visione **centrata sul paziente**. Questo approccio è diventato particolarmente rilevante dopo l’avvento della pandemia da **Covid-19**, che ha imposto la necessità di ridurre i contatti diretti con i pazienti.
L’intelligenza artificiale ha permesso di:
- Analizzare i dati clinici a distanza.
- Monitorare i pazienti attraverso dispositivi indossabili.
- Limitare il contatto fisico senza compromettere la qualità dell’assistenza.

Questo modello paziente-centrico è oggi uno degli obiettivi principali nelle scienze tecniche mediche di laboratorio applicate alla cardiologia.
##### Esigenza di raccogliere dati in remoto
Con l’avvento della pandemia e le nuove necessità cliniche, è emersa l’esigenza da parte dei medici di acquisire a distanza quante più informazioni possibili sui pazienti. Questo ha portato alla raccolta di una grande quantità di dati.
Tali dati permettono inizialmente di ottenere informazioni su una popolazione complessiva, ma successivamente possono essere applicati al singolo paziente. Ad esempio, se in un reparto di geriatria vengono studiate determinate patologie, i modelli sviluppati su quella popolazione possono essere applicati successivamente al **paziente X**. Questo passaggio prende il nome di **fase di deployment**.
#### La fase di deployement
La fase di deployment consiste nell’applicazione pratica di un modello di classificazione precedentemente sviluppato. Creare un modello senza metterlo in uso non ha utilità. Una volta esportato e “venduto”, il modello deve essere testato da altri centri clinici su pazienti reali, al fine di verificare se le performance osservate in fase di sviluppo siano realmente riproducibili **in vivo**.
Questa fase rappresenta la transizione dalla **medicina classica** alla **medicina di previsione**, che utilizza biomarcatori per stimare l’andamento clinico. I biomarcatori, nel modello predittivo, corrispondono alle variabili di interesse clinico selezionate sulla base dell’esperienza medica.
#### Settori di applicazione dell'IA in medicina
L’intelligenza artificiale trova applicazione in diversi ambiti:
- **Ricerca di base**: utilizzata per guidare lo sviluppo di nuovi trattamenti.
- **Ricerca clinica**: applicata, ad esempio, al monitoraggio dei trial clinici.
- **Assistenza sanitaria (healthcare)**: include la telemedicina e il monitoraggio a domicilio del paziente.
##### Crescita dei dati durante la pandemia
Dopo il Covid-19, la quantità di dati acquisita in medicina è diventata imponente e molto eterogenea. Possiamo distinguere:
- **Dati demografici** (età, sesso, provenienza).
- **Dati strutturati** (tabelle, dataset organizzati).
- **Report clinici** trasformabili in dati tabellari.
- **Dati di imaging**: informazioni bi- o tridimensionali come immagini TAC, RM o di medicina nucleare, basate su pixel o voxel.
- **Dati psicologici**.
- **Dati genomici**.
- **Registrazioni fisiologiche** (ECG, pressione arteriosa, saturazione, ecc.).

La grande varietà di sorgenti richiede metodi di analisi il più possibile oggettivi e poco contestabili.
### Importanza della validità dei modelli
La letteratura scientifica sull’IA in medicina è vastissima, e molti studi riportano modelli con accuratezza vicina al **99,9%**. Tuttavia, spesso tali percentuali derivano da metodologie fallaci o poco generalizzabili.
Per questo motivo, è fondamentale che il medico si avvalga di tecniche strutturate e trasparenti, in modo da ridurre al minimo gli errori. Un modello deve essere:
- **Accurato**
- **Riproducibile**
- **Generalizzabile**
### Approccio classico vs. approccio di machine learning
Nell’**approccio classico**:
- Lo studioso possiede competenze specifiche in un dominio clinico.
- Conosce la malattia e i dati rilevanti da estrarre.
- È in grado di collegare l’output del modello con la realtà clinica, garantendo una classificazione coerente con le conoscenze mediche.
- Ad esempio, un neurologo esperto sa che una determinata malattia è legata a un’alterazione precisa e può validare se il modello stia producendo risultati attendibili.

Nell’**approccio di machine learning**, invece, l’algoritmo apprende autonomamente dai dati, senza la necessità di un expertise clinico diretto nella fase di estrazione delle caratteristiche. Ciò amplia le potenzialità predittive, ma può introdurre rischi di errori se il modello non è correttamente validato.
### Machine learning e conoscenza dai dati
Quando non disponiamo di conoscenze pregresse, queste possono essere ricavate direttamente dai dati. Il **machine learning** ha proprio questo obiettivo: estrarre informazioni dai dati per generare un sistema di intelligenza artificiale il più oggettivo possibile, non manipolato dall’esperto, ma basato sull’elaborazione autonoma delle informazioni.
#### Esempio pratico
Immaginiamo un neolaureato che riceve due compiti:
1. Filtrare le e-mail in base alla dimensione degli allegati.
2. Filtrare i clienti in base alla probabilità che necessitino di un intervento.

Nel primo caso, l’operazione è semplice e quasi automatica: l’individuo conosce già il criterio (dimensione degli allegati) e può applicarlo facilmente. Questo è un **approccio classico**, dove esiste un dominio di conoscenza chiaro.
Nel secondo caso, invece, il compito è molto più complesso, perché non esistono informazioni di partenza evidenti. Qui entra in gioco il machine learning: il soggetto deve leggere il dataset iniziale, comprenderlo, interpretarlo e manipolarlo.
#### Feature e tipi di dati
I dati su cui si basa un modello possono avere diverse forme:
- **Feature numeriche** (es. valori pressori, frequenza cardiaca).
- **Feature categoriche** (es. sesso, presenza/assenza di patologia).
- **Dati clinici** (cartelle sanitarie, anamnesi).
- **Dati economici** o gestionali (es. costi delle terapie, ricoveri).

Dall’elaborazione dei dati si ottiene un **output**:
- Se si utilizza un algoritmo di regressione, l’output sarà un **valore numerico**.
- Se si utilizza un algoritmo di classificazione, l’output sarà una **classe predittiva** o una metrica di performance (es. sensibilità, specificità).
##### Complessità del dataset
Il dataset è l’elemento più complesso da costruire e spesso richiede molto lavoro manuale. Nella pratica clinica, i dati sono ancora spesso conservati in **cartelle cartacee**. Questo implica che un operatore, spesso il medico stesso, debba trascrivere manualmente le informazioni in formato digitale, con il rischio di introdurre errori.
Affinché un algoritmo funzioni correttamente, i dati devono essere:
- **Numericamente consistenti**
- **Sufficientemente numerosi**
- **Il più possibile completi**
###### Il problema della numerosità
Un dataset troppo piccolo non è generalizzabile né riconoscibile. Questo è un problema particolarmente rilevante in medicina, dove alcune patologie, come le **malattie rare**, producono dataset con pochi casi disponibili.
Ad esempio, una malattia rara può avere solo 50–60 pazienti documentati in decenni di ricerca, contro dataset non medici (come quelli di e-mail o immagini digitali) che contengono milioni di esempi.
###### Problema del dominio
Un altro limite è legato al **dominio di interesse**. Se costruiamo un modello su una popolazione di pazienti anziani e poi cerchiamo di applicarlo a un paziente giovane, il modello non sarà adattabile.
In questi casi è necessario definire **condizioni limite**:
- Il modello è stato testato solo su una classe di riferimento (es. popolazione geriatrica).
- Pazienti che non rientrano nei limiti iniziali (es. pazienti giovani) devono essere esclusi dall’applicazione del modello.
#### Obiettivo della raccolta dati
L’obiettivo ideale della raccolta dati è disporre di un dataset che comprenda valori distribuiti in modo ampio e che seguano una **curva normale**. $$f(x) = \frac{1}{\sqrt{ 2\pi \sigma^2 }}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$$Dove:
- $\mu$: media della distribuzione
- $\sigma$: deviazione standard
Nel caso dell’età, l’ideale sarebbe avere un dataset che vada dai 18 ai 90 anni, in modo da rappresentare l’intera popolazione. Tuttavia, questo obiettivo è quasi impossibile da raggiungere nella pratica clinica.
##### Tecniche di regressione e dati reali
Per sopperire alla scarsità di dati, si applicano **tecniche di regressione** e di generalizzazione.  
Un esempio è quello dei pazienti sani: nella maggior parte dei casi, i soggetti sani reclutati sono giovani, perché più disponibili alla sperimentazione (ad esempio studenti universitari). Tuttavia, ciò genera un dataset sbilanciato che deve essere corretto tramite metodi statistici e algoritmici.
##### Validazione degli algoritmi in medicina
Un aspetto cruciale nell’applicazione dell’intelligenza artificiale in cardiologia è la **validazione degli algoritmi**. Immaginiamo un modello che distingue tra soggetti sani e malati, ma che è stato testato solo su pazienti anziani. In questo caso, il modello potrebbe introdurre un bias legato all’età.
Per ridurre questo problema, si applicano **tecniche di normalizzazione** e successivamente di **regressione**, volte ad eliminare la componente età dal dataset.
###### Eliminazione della componente età: esempio
Supponiamo di avere una patologia caratterizzata da una feature x con valore pari a 10, presente esclusivamente negli anziani. Ora introduciamo nel dataset un soggetto giovane (20 anni) che presenta la stessa patologia con valore della feature pari a 2.
Per confrontare correttamente i due soggetti ed evitare che l’età condizioni il risultato, eliminiamo dal dataset la componente età tramite regressione, ottenendo i cosiddetti **residui**.
###### Domain shift
Questo procedimento rientra nelle tecniche di correzione del **domain shift**, ossia la capacità di escludere i fattori che potrebbero introdurre errori o bias nel modello.  
Le tecniche di preprocessing possono riguardare:
- **Variabili numeriche** (es. valori pressori, frequenza cardiaca).
- **Variabili categoriche** (es. sesso, classe NYHA, presenza di fattori di rischio).

L’obiettivo è ridurre la distorsione del modello e mantenere coerenza tra i dati utilizzati per l’addestramento e quelli reali dei pazienti.
### Tecniche di pre-processing dei dati
Il preprocessing rappresenta la fase iniziale di una pipeline di machine learning o di regressione applicata ai dati clinici. Comprende:
- **Normalizzazione**: uniformare le scale delle variabili.
- **Imputazione**: sostituire i dati mancanti con valori stimati.
- **Rimozione degli outlier**: eliminare valori che non appartengono alla classe di riferimento (se poco numerosi).
- **Feature engineering**: creazione di nuove variabili a partire da quelle esistenti. Ad esempio, dall’indirizzo del paziente è possibile estrarre il CAP come nuova feature.

Queste operazioni preparano i dati affinché l’algoritmo di intelligenza artificiale possa funzionare in modo efficace.
#### Algoritmi e valutazione delle performance
Una volta completata la fase di preprocessing, il modello viene sottoposto a un algoritmo di machine learning o di regressione. Al termine, le **metriche di performance** permettono di valutare l’accuratezza del modello e di determinare se gli errori commessi siano accettabili o meno.
#### Machine learning e deep learning
La differenza sostanziale tra **machine learning** e **deep learning** riguarda la tipologia di dati trattati e la struttura degli algoritmi:
- Il **machine learning** lavora soprattutto con dati tabellari o strutturati e si suddivide in diverse modalità di apprendimento.
- Il **deep learning** utilizza reti neurali profonde, particolarmente adatte per l’elaborazione di immagini (ecocardiografie, risonanze magnetiche, TAC) e segnali (ECG, segnali emodinamici).
##### Tipologie di apprendimento nel machine learning
Le principali categorie di apprendimento sono:
1. **Supervisionato**:
    - Esiste una variabile target di riferimento.
    - L’algoritmo impara dai dati etichettati.
    - Esempio: classificazione tra pazienti con cardiopatia ischemica e pazienti sani.
2. **Non supervisionato**:
    - Non esiste una variabile target.
    - L’algoritmo identifica autonomamente pattern e cluster all’interno dei dati.
    - Esempio: raggruppamento dei pazienti in base a tracciati ECG simili.
3. **Reinforcement learning**:
    - Utilizzato soprattutto in robotica e sistemi di controllo.
    - Il modello apprende tramite feedback: commette un errore, riceve una correzione e migliora progressivamente.
    - Esempio: algoritmi di controllo per dispositivi medici automatici (es. pompe di infusione intelligenti).
##### Varianti di apprendimento
Oltre ai tre principali approcci, esistono anche modalità ibride:
- **Semi-supervisionato**: solo una parte dei dati è etichettata, mentre l’altra è priva di target. Questi dati vengono spesso usati per testare la robustezza dell’algoritmo.
- **Active learning**: l’algoritmo richiede attivamente un feedback per migliorare le proprie capacità, ad esempio nel riconoscimento automatico delle immagini.
- **Self-supervised learning**: il modello crea da solo le etichette a partire dai dati disponibili, migliorando l’apprendimento in contesti con poche informazioni annotate.
###### Self supervised learning
Il **self-supervised learning** rappresenta un approccio particolare, basato sulla capacità di effettuare predizioni senza avere etichette predefinite. Un esempio classico è quello della **sentiment analysis** o, più in generale, della predizione della parola mancante in una frase.
Ad esempio:  
_“Il gatto si trova sul  \_\_\_”_  
L’algoritmo deve predire la parola mancante (“tetto”), valutando diverse possibilità e associando un livello di affidabilità alla previsione.
Anche in questo caso si tratta sempre di **classificazione**, poiché l’obiettivo rimane distinguere tra più alternative possibili.
##### Obiettivo degli algoritmi: ridurre errori e overfitting
L’obiettivo principale dei modelli di intelligenza artificiale è **non commettere errori** e, soprattutto, **evitare l’overfitting**. Un modello troppo “addestrato” sul dataset di partenza può risultare altamente performante su quei dati, ma fallire quando viene applicato a un dataset di test o a dati clinici reali.
Quando questo accade, si parla di **conflitto del modello**, di **trend sbagliato** o di **errore strutturale**.
###### Esempio pratico: il progetto COMPAS
Un caso emblematico di bias algoritmico è rappresentato dal progetto **COMPAS**, utilizzato negli Stati Uniti per stimare la probabilità di recidiva dei detenuti.
Il sistema assegnava uno **score di rischio** a ciascun individuo sulla base di alcune caratteristiche. Tuttavia, emersero gravi distorsioni: ad esempio, un detenuto con reati minori riceveva un punteggio di rischio molto alto, mentre altri con una lunga serie di rapine venivano classificati come a basso rischio.
Questo dimostra come un modello possa **funzionare apparentemente bene** in un contesto ristretto, ma risultare inaffidabile se non considera correttamente tutte le variabili (in quel caso, la storia criminale).
#### Caratteristiche fondamentali di un modello affidabile
Un modello di apprendimento automatico non deve solo essere accurato, ma deve possedere alcune caratteristiche fondamentali:
1. **Valutazione delle performance**: fornisce indicazioni sull’accuratezza e sul rischio di overfitting o bias.
2. **Interpretabilità**: è importante capire _quali feature_ hanno maggior peso nella classificazione. Ad esempio, se un modello distingue tra pazienti sani e malati con l’80% di accuratezza, bisogna sapere quali variabili hanno determinato quella percentuale.
3. **Explainability (spiegabilità)**: tramite strumenti come **SHAP** e **LIME** è possibile individuare quali feature sono più rilevanti per una predizione. Questo consente di superare il problema della _black box_, tipico degli algoritmi più complessi.
4. **Robustezza**: un buon modello deve mantenere prestazioni elevate anche quando applicato a dati leggermente diversi da quelli di addestramento.
5. **Costo computazionale**: è necessario considerare il tempo e le risorse richieste dal modello. Un algoritmo che impiega ore per produrre un output potrebbe non essere pratico in ambito clinico.
### Deployment dei modelli
La fase di **deployment** consiste nell’esportazione e nell’utilizzo del modello sviluppato. Può avvenire in due modalità principali:
- **Commerciale**, con la vendita di soluzioni da parte delle aziende.
- **Open source**, con la pubblicazione di algoritmi liberamente testabili e migliorabili da parte della comunità scientifica.

Il deployment è fondamentale perché consente di verificare se un algoritmo funzioni realmente al di fuori del contesto di sviluppo.
#### Applicazioni in cardiologia
Nell’ambito delle scienze tecniche mediche applicate alla cardiologia, i dati di maggiore interesse sono molteplici e comprendono:
- **Dati continui**: valori pressori, frequenza cardiaca, saturazione di ossigeno.
- **Dati di imaging**: ecocardiografie, TAC cardiaca, risonanza magnetica, PET.
- **Biomarcatori di laboratorio**: troponine, BNP, markers di stress ossidativo o infiammazione.
- **Segnali da dispositivi indossabili**: monitoraggio ECG, frequenza cardiaca, variabilità della frequenza cardiaca (HRV).

Questi dati vengono utilizzati per:
- **Monitoraggio remoto** dei pazienti cardiologici.
- **Stratificazione del rischio** in malattie cardiovascolari.
- **Prevenzione primaria e secondaria** degli eventi cardiaci.
- **Supporto alla diagnosi** tramite analisi integrata di segnali e immagini.
#### Estensione alle malattie respiratorie
In maniera analoga, le stesse metodiche trovano applicazione anche nelle patologie respiratorie. In questo caso, le fonti di dati comprendono:
- **Segnali acustici** (analisi del respiro e della tosse).
- **Monitoraggio del sonno** (ad esempio nella diagnosi di apnee notturne).
- **Ossimetria** e altri parametri fisiologici rilevati in continuo.
#### Origine dei dati delle malattie cardiache e respiratorie
Sia nelle malattie respiratorie sia in quelle cardiache, i dati possono provenire da molteplici fonti. Tra queste rientrano:
- **Dispositivi indossabili** come smartwatch e fasce toraciche.
- **Segnali elettrocardiografici (ECG)** registrati mediante elettrodi applicati sul corpo.
- **Dispositivi di uso comune**, come quelli disponibili in farmacia, che consentono la registrazione di parametri fisiologici utili.

Tutti questi segnali possono essere integrati in **sistemi di telemonitoraggio** o in **applicazioni dedicate**, che permettono un’interazione continua tra paziente e medico.
#### Elaborazione e modellizzazione dei dati
I dati raccolti vengono prima processati e successivamente analizzati tramite modelli matematici e statistici. I modelli più frequentemente utilizzati in ambito cardiologico includono:
- **Modelli ad alberi decisionali**, come le **Random Forest** o gli algoritmi **XGBoost**.
- **Metodi di clustering**, utili per identificare pattern nascosti.
- **Modelli di regressione**, applicabili per stimare valori continui associati a parametri fisiologici.
##### Esempi di applicazioni pubblicate
Numerose pubblicazioni scientifiche hanno descritto applicazioni di algoritmi considerati altamente performanti.
Un esempio riguarda lo studio dell’**associazione tra variabilità della frequenza cardiaca e stress**. Gli autori hanno riportato ottimi risultati, sebbene il dataset fosse molto ridotto (circa 33 soggetti). In questi casi, il limite principale è la **scarsa riproducibilità del modello**, poiché campioni così piccoli non consentono una validazione robusta. Generalmente, già con 60-70 pazienti si ottiene un’affidabilità molto maggiore.
##### Importanza della cross-validation
Un altro caso pubblicato riguarda lo studio di dati estratti dalla **polisonnografia**. In questo studio sono state ricavate **35 feature** analizzate sia nel dominio del tempo sia in quello della frequenza.
Nonostante il dataset fosse limitato, i ricercatori hanno ottenuto un modello **più attendibile e generalizzabile** grazie all’utilizzo della **cross-validation**.
Questa tecnica consiste nel suddividere il dataset iniziale in più sottoinsiemi:
1. Il modello viene addestrato su una parte del dataset.
2. Viene poi testato su un sottoinsieme non utilizzato per l’addestramento.
3. Il processo si ripete più volte con diverse combinazioni.
4. Alla fine si calcola la **media delle performance** dei vari test.

In questo modo, anche con un numero ridotto di dati, è possibile ottenere una valutazione più solida delle capacità predittive del modello.
##### Qualità dei dati e limiti etici
L’applicazione dell’intelligenza artificiale in medicina dipende fortemente da due fattori:
- **Quantità e qualità dei dati** raccolti.
- **Problematiche etiche e legali**, in particolare riguardanti la gestione dei dati sensibili dei pazienti.

Per garantire l’affidabilità e la sicurezza, l’utilizzo di algoritmi deve essere regolamentato e approvato da un **comitato etico**, che ne valuta la correttezza metodologica e la conformità normativa.
##### Prospettive future e limiti attuali
Un interrogativo ricorrente è se, in futuro, l’intelligenza artificiale potrà sostituire il medico. Attualmente questo non è possibile:
- È sempre necessaria la **supervisione clinica**.
- La competenza medica e quella ingegneristica devono integrarsi, soprattutto nella progettazione dei dispositivi e dei sistemi di analisi.

Rimangono tuttavia molte limitazioni e discussioni aperte, anche a livello legislativo europeo, su come regolamentare in modo appropriato l’uso dell’intelligenza artificiale in ambito medico, al fine di evitare applicazioni inappropriate o dannose.