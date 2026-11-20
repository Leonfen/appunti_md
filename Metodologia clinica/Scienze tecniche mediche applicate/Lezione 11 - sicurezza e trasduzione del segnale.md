# Struttura generale dei sistemi di misura in ambito biomedico
In una struttura biotecnologica o di laboratorio clinico, ogni sistema di misura o di acquisizione di segnali biomedici è composto da diverse sezioni fondamentali.  
In primo luogo, è presente **la sorgente**, ovvero il fenomeno biologico o fisico che si desidera analizzare o testare (ad esempio un potenziale elettrico, una variazione di pressione o una risposta luminosa).
Successivamente, interviene **il trasduttore**, un dispositivo in grado di convertire la grandezza fisica di interesse in un **segnale elettrico** corrispondente. Tale segnale elettrico, tuttavia, non è ancora direttamente utilizzabile: deve essere **trattato, amplificato e filtrato** per poter essere interpretato correttamente dagli strumenti di analisi o dai sistemi digitali di acquisizione dati.
## Dalla trasduzione al trattamento del segnale
Dopo la conversione del segnale da parte del trasduttore, il primo componente chiave della catena di acquisizione è **l’amplificatore**.  
Storicamente, gli amplificatori erano basati su transistor discreti (BJT o MOSFET), ma oggi vengono prevalentemente impiegati **amplificatori operazionali integrati** (Op-Amp), grazie alla loro stabilità, precisione e compattezza.
Un amplificatore operazionale ideale è caratterizzato da:
- **guadagno di tensione molto elevato**;
- **impedenza d’ingresso infinita** (nessun assorbimento del segnale in ingresso);
- **impedenza d’uscita nulla** (massima capacità di trasferimento del segnale al successivo stadio del circuito).

Questo significa che l’amplificatore non altera il segnale proveniente dal trasduttore, ma ne aumenta l’ampiezza in modo proporzionale e lineare.
## Amplificatori differenziali nei dispositivi biomedici
Nei dispositivi biomedicali, e in particolare in quelli per la registrazione di biopotenziali (come ECG, EEG, EMG), si utilizzano **amplificatori differenziali**, anche noti come amplificatori per strumentazione.  
Il loro principio di funzionamento è basato sulla **differenza di potenziale** tra due elettrodi: $$V_{\text{out}} = A_{d}(V_{+} - V_{-})$$Dove:
- $V_{+}$: segnale sul canale non invertente
- $V_{-}$: segnale sul canale invertente
- $A_{d}$: **guadagno differenziale** dell'amplificatore

Questo tipo di amplificazione è fondamentale perché consente di **eliminare il rumore comune** che si propaga su entrambi i canali. Tale rumore, essendo uguale in fase e ampiezza sui due ingressi, viene infatti annullato dalla differenza.
L’efficacia di questo processo è espressa dal **rapporto di reiezione in modo comune (CMRR)**, definito come: $$CMRR = 20\log_{10}\left( \frac{A_{d}}{A_{c}} \right)$$Dove $A_{c}$ è il guadagno in modo comune (relativo al rumore)
Un CMRR elevato indica una maggiore capacità di eliminare i disturbi e quindi una migliore qualità del segnale biomedico acquisito.
### Filtraggio del segnale
Dopo l’amplificazione, il segnale deve essere ulteriormente **filtrato** per eliminare componenti indesiderate che non appartengono alla banda di frequenza di interesse.  
A tale scopo si utilizzano **filtri elettronici**, che possono essere di diverso tipo:
#### Filtro passa-basso
Permette il passaggio delle **frequenze basse** e attenua quelle più alte.  
È utile, ad esempio, per eliminare le interferenze ad alta frequenza dovute ad attività muscolare durante una registrazione EEG.
#### Filtro passa-alto
Permette il passaggio delle **frequenze alte** ed elimina quelle troppo basse.  
È utilizzato, ad esempio, per rimuovere variazioni lente del segnale dovute a spostamenti degli elettrodi o a variazioni di potenziale cutaneo.
#### Filtro passa-banda
Combina le due funzioni precedenti, permettendo il passaggio solo di una **specifica banda di frequenze**: $$f_{L} < f < f_{H}$$Dove $f_{L}$ è la frequenza di taglio inferiore e $f_{H}$ quella superiore.
È impiegato, ad esempio, per isolare la banda respiratoria o cardiaca di un segnale biomedico.
#### Filtro notch (o elimina banda)
Elimina selettivamente una stretta banda di frequenze indesiderate, come quelle dovute alla **rete elettrica** (50 Hz o 60 Hz).  
Questo tipo di filtro è essenziale per ridurre le interferenze provenienti dall’alimentazione elettrica degli strumenti di misura.
### Curva di trasferimento dei filtri
La risposta in frequenza di un filtro può essere rappresentata mediante la **curva di trasferimento**, che mostra il guadagno $A(f)$ in funzione della frequenza.
Nel caso di un filtro passa-basso, la curva si mantiene costante fino alla **frequenza di taglio** $f_{c}$, per poi decrescere rapidamente: $$A(f) = \frac{1}{\sqrt{ a + \left( \frac{f}{f_{c}} \right)^{2n} }}$$Dove $n$ rappresenta l'ordine del filtro.
Al contrario, nei filtri passa-alto, la risposta cresce con la frequenza fino a stabilizzarsi oltre $f_{c}$.
Il comportamento combinato di più filtri permette di ottenere una risposta ottimizzata per le specifiche esigenze di analisi biomedica.
### Filtraggio dei segnali biomedici
Durante l’acquisizione di segnali biomedici, come quelli elettroencefalografici (EEG) o elettrocardiografici (ECG), può verificarsi la **sovrapposizione di rumore** o interferenze. Questi disturbi, spesso di origine elettrica o muscolare, alterano la qualità del segnale e devono quindi essere rimossi.
Per ottenere un segnale pulito, si utilizzano **filtri elettronici**, progettati per eliminare specifiche frequenze indesiderate. Ad esempio, nel caso di un segnale EEG contaminato da rumore ad alta frequenza (oltre 40 Hz), si applica un **filtro passa-basso**, che lascia passare solo le frequenze di interesse inferiore a quella soglia.
Questi filtri possono essere impiegati sia **durante la fase di acquisizione analogica** sia in una fase successiva di **post-processing**, quando il segnale è già stato digitalizzato. In quest’ultimo caso, si utilizzano **filtri digitali** per rimuovere componenti spurie o armoniche non significative, mantenendo solo il contenuto utile all’analisi clinica.
#### Elaborazione e filtraggio in post-processing
Nel contesto della **metodologia clinica di laboratorio**, i segnali digitalizzati (come ECG o EEG) vengono elaborati per isolare le componenti significative e migliorare la leggibilità dei tracciati.
Il processo prevede l’applicazione di **filtri numerici** (passa-basso, passa-alto o passa-banda) che eliminano le frequenze non pertinenti.  
In questo modo è possibile ottenere una rappresentazione più fedele del fenomeno fisiologico, riducendo il contributo di artefatti, movimenti o rumori ambientali.
#### Struttura e principio di funzionamento dell'elettrocardiografo
L’**elettrocardiografo (ECG)** è lo strumento che consente di registrare l’attività elettrica del cuore. Il corpo umano, essendo un buon conduttore, permette di rilevare tali variazioni di potenziale elettrico in punti specifici, detti **derivazioni**, tramite elettrodi posti sulla superficie cutanea.
Gli elettrodi vengono solitamente collocati
- sul **braccio destro (RA)**,
- sul **braccio sinistro (LA)**,
- sulla **gamba sinistra (LL)**,  
    mentre la **gamba destra (RL)** funge da riferimento elettrico.

Le differenze di potenziale tra questi punti vengono misurate da **amplificatori differenziali**, che forniscono le sei derivazioni standard del tracciato ECG.  
Ogni derivazione rappresenta la differenza di potenziale tra due elettrodi, secondo le seguenti combinazioni principali: $$\begin{gather} D_{I} = V_{LA} - V_{RA} \\ D_{II} = V_{LL} - V_{RA} \\ D_{III} = V_{LL} - V_{LA} \end{gather}$$A queste si aggiungono le tre **derivazioni aumentate** (aVR, aVL, aVF), calcolate rispetto al potenziale centrale del cuore, ottenuto come media dei segnali rilevati dalle derivazioni principali.
#### Catena di acquisizione del segnale ECG
La catena di acquisizione di un elettrocardiografo può essere suddivisa in **tre stadi principali**, ciascuno con funzioni specifiche di amplificazione e filtraggio.
##### Primo stadio - amplificazione differenziale
Nel primo stadio, il segnale proveniente dagli elettrodi viene elaborato da un **amplificatore differenziale** (come l’INA 3D1), che calcola la differenza di potenziale tra i due punti di misura: $$V_{\text{out}} = A_{d}(V_{1} - V_{2})$$Dove $A_{d}$ rappresenta il guadagno differenziale.
Questo guadagno è determinato da una **resistenza di riferimento** e da altri componenti del circuito. Ad esempio, per ottenere un guadagno di 5 volte, si imposta un rapporto resistivo tale che: Av = 5.
Inoltre, viene applicata una **tensione di riferimento** pari a 2.5 V per centrare il segnale attorno al valore medio, in modo che l’onda risultante sia sempre positiva (necessario per la successiva digitalizzazione del segnale).
##### Secondo stadio - filtraggio del rumore
Il segnale amplificato contiene ancora componenti indesiderate, dovute a rumori ambientali o a interferenze fisiologiche.  
Per questo motivo, nel secondo stadio si utilizzano **filtri attivi**, generalmente realizzati mediante **amplificatori operazionali configurati come integratori o derivatori**.
Ad esempio, un **filtro passa-basso attivo** ha la funzione di attenuare le frequenze superiori a una determinata soglia $f_{c}$: $$A(f) = \frac{1}{\sqrt{ a + \left( \frac{f}{f_{c}} \right)^{2n} }}$$Il valore $f_{c}$ dipende dai componenti RC del circuito e si calcola con la formula: $$f_{c} = \frac{1}{2\pi RC}$$In questo modo si rimuovono frequenze non pertinenti, come interferenze di rete o rumori muscolari.
##### Terzo stadio - ulteriore amplificazione ed adattamento
Dopo il filtraggio, il segnale viene ulteriormente **amplificato** e **normalizzato** per essere inviato al sistema di conversione analogico-digitale (ADC).  
Questo passaggio consente di adattare l’ampiezza del segnale ai limiti del convertitore, assicurando una rappresentazione digitale accurata e priva di distorsioni.
La tensione di uscita finale può essere espressa come: $$V_{\text{out}} = G \times (V_{\text{ecg}} + V_{\text{ref}})$$Dove:
- $G$ è il guadagno complessivo della catena di acquisizione 
- $V_{\text{ECG}}$ è il segnale elettrocardiografico filtrato
- $V_{ref}$: tensione di riferimento che consente di centrare il segnale

La registrazione di un segnale biomedico, come l’ECG, richiede una catena di acquisizione accuratamente progettata per:
1. **Rilevare** il segnale biologico tramite elettrodi adeguati.
2. **Amplificarlo** senza distorsioni.
3. **Filtrare** il rumore e le frequenze spurie.
4. **Convertirlo** in formato digitale per l’elaborazione successiva.

Questo processo consente di ottenere tracciati precisi e affidabili, fondamentali per la diagnosi e la valutazione clinica delle funzioni cardiache ed elettriche del corpo umano.
### Catena di acquisizione del segnale in un elettrocardiografo
La catena di acquisizione di un **elettrocardiografo (ECG)** comprende diverse fasi successive. Inizialmente, viene rilevata la **differenza di potenziale** tra punti specifici del corpo tramite elettrodi.  
Successivamente, questo segnale, ancora molto debole, viene **amplificato** e sottoposto a **filtraggio** per rimuovere il rumore e le componenti indesiderate.  
Dopo questa fase analogica, il segnale deve essere **convertito in formato digitale**, così da poter essere elaborato, registrato e visualizzato su dispositivi elettronici.
#### Conversione analogico-digitale (A/D)
Il segnale biomedico acquisito dagli elettrodi è **analogico**, cioè continuo nel tempo e nell’ampiezza. Tuttavia, per poter essere elaborato da un computer o da un sistema digitale, è necessario convertirlo in **forma discreta**.  
La conversione analogico-digitale (A/D) avviene attraverso **due fasi fondamentali**:
1. **Discretizzazione** (o campionamento)
2. **Quantizzazione**
##### Discretizzazione del segnale
La **discretizzazione** consiste nel misurare l’ampiezza del segnale a intervalli di tempo regolari. Questi intervalli sono definiti dalla **frequenza di campionamento** ($f_{s}$), che indica quante volte al secondo il segnale viene "campionato".
Affinché il segnale campionato rappresenti correttamente quello originale, deve essere rispettato il **teorema di Nyquist-Shannon**, secondo cui: $$f_{s} \geq 2f_{\text{max}}$$Dove:
- $f_{s}$ è la frequenza di campionamento
- $f_{\text{max}}$: frequenza massima contenuta nel segnale analogico

Se la frequenza di campionamento è inferiore al doppio della frequenza massima, si verifica il fenomeno dell’**aliasing**, ovvero una distorsione del segnale ricostruito.  
Ad esempio, se un segnale ha una componente massima di 15 Hz, la frequenza di campionamento deve essere almeno di **30 Hz** per garantire una corretta ricostruzione.
Nel caso opposto, se il segnale viene campionato a una frequenza più bassa, le informazioni vengono perse e il segnale digitalizzato risulterà distorto o errato.
##### Quantizzazione
Una volta discretizzato nel tempo, il segnale deve essere **quantizzato** in ampiezza.  
La **quantizzazione** consiste nell’associare a ogni valore continuo del segnale un valore discreto, scelto tra un insieme finito di livelli prefissati.
Ogni livello di quantizzazione corrisponde a un valore binario (bit) che rappresenta digitalmente l’ampiezza del segnale in quell’istante.  
Il numero di bit del convertitore determina la **risoluzione** del sistema di acquisizione. Ad esempio, un convertitore a 8 bit può rappresentare $2^8 = 256$ livelli di ampiezza distinti.
Il processo di quantizzazione introduce un **errore di approssimazione**, chiamato **errore di quantizzazione**, che rappresenta la differenza tra il valore reale del segnale e quello quantizzato: $$E_{q} = V_{\text{reale}} - V_{\text{quantizzato}}$$Tale errore può essere minimizzato aumentando il numero di bit del convertitore.
#### Principio di funzionamento del convertitore A/D
Il convertitore analogico-digitale funziona mediante un circuito di **campionamento e mantenimento (sample and hold)**.  
In questo circuito, un interruttore elettronico preleva la tensione di ingresso $V_{in}$​ in corrispondenza di ciascun periodo di campionamento, mantenendola costante per il tempo necessario alla conversione.
Il funzionamento può essere descritto come segue:
1. L’interruttore si **chiude** per un intervallo di tempo pari al **periodo di campionamento** $T_{s}$​, prelevando il valore della tensione istantanea del segnale.
2. La tensione viene **memorizzata** in un condensatore, che si carica fino a raggiungere il valore di $V_{in}$​.
3. Quando $V_{c} = V_{in}$​, la fase di acquisizione termina e il convertitore genera il corrispondente **valore digitale** proporzionale alla tensione misurata.

Ad esempio, se la tensione d’ingresso è pari a 5 V e il periodo di campionamento è di 10 ms, il condensatore si carica fino a quel valore nel tempo stabilito, e il convertitore assegna un codice digitale proporzionale a quella tensione.
Il risultato è quindi una sequenza di numeri binari che rappresentano, nel dominio digitale, il comportamento temporale del segnale originario.
#### Elaborazione e trattamento del segnale digitale
Una volta convertito in digitale, il segnale può essere elaborato mediante algoritmi di **analisi numerica o statistica**.  
Nel campo delle **scienze tecniche di laboratorio**, questa elaborazione serve a estrarre informazioni clinicamente rilevanti, come caratteristiche morfologiche, frequenziali o temporali dei biopotenziali.
Ad esempio, i segnali digitalizzati (ECG, EEG, EMG, ENG) possono essere elaborati per:
- rimuovere ulteriormente il rumore mediante **filtraggio digitale**;
- calcolare **parametri fisiologici** (frequenza cardiaca, latenza di risposta, ampiezza di potenziale);
- identificare **eventi patologici** attraverso il riconoscimento di pattern.
#### Analisi automatica e apprendimento automatico
L’evoluzione tecnologica ha reso possibile l’uso di **algoritmi di machine learning** per l’analisi automatica dei segnali biomedici.  
Ad esempio, un segnale elettromiografico (EMG) che rappresenta la **contrazione di un muscolo** può essere elaborato per estrarre caratteristiche (feature) specifiche, come:
- ampiezza media;
- potenza del segnale;
- frequenza dominante;
- durata dell’impulso.

Queste feature possono essere utilizzate per **classificare** i segnali, distinguendo, ad esempio, la contrazione muscolare di un soggetto sano da quella di un paziente con patologia neuromuscolare.  
Il modello di machine learning, addestrato su campioni noti, apprende le caratteristiche distintive dei diversi gruppi, consentendo la **diagnosi automatizzata** o il **monitoraggio clinico personalizzato**.
#### Analisi del segnale biomedico: approcci e caratteristiche fondamentali
L’elaborazione di un **segnale biomedico** può essere affrontata in due modi principali:
- analizzando **direttamente il segnale grezzo**, cioè la forma d’onda completa, oppure
- **estrapolando caratteristiche specifiche** (_features_) da tale segnale, con lo scopo di effettuare un’analisi descrittiva o quantitativa.

A seconda degli obiettivi sperimentali o diagnostici, una metodologia può essere preferita all’altra.  
Vediamo come vengono estratte e analizzate queste caratteristiche.
### Rettificazione e calcolo del valore medio
I **segnali biopotenziali** (come quelli elettromiografici o elettrocardiografici) sono generalmente **bipolari**, cioè presentano un’alternanza di valori positivi e negativi rispetto a un asse di riferimento.  
Se si calcola il **valore medio** di un segnale bipolare, il risultato tende a essere vicino a zero, poiché le componenti positive e negative si annullano tra loro.
Per evitare ciò, il primo passo dell’elaborazione consiste nella **rettificazione del segnale**, ossia nella trasformazione di tutte le componenti negative in positive.  
In questo modo, la forma d’onda risultante è interamente positiva e il valore medio calcolato riflette correttamente l’**intensità complessiva dell’attività elettrica**.
La rettificazione può essere:
- **semionda**, se vengono mantenute solo le parti positive del segnale;
- **onda intera**, se le parti negative vengono riflesse rispetto all’asse temporale.

Dopo la rettificazione, il valore medio risulta proporzionale all’ampiezza del segnale e, di conseguenza, all’attività fisiologica sottostante (ad esempio, la forza di contrazione muscolare).
#### Calcolo dell'integrale del segnale
Un’altra caratteristica descrittiva importante è l’**integrale del segnale**, che rappresenta l’area sottesa alla curva dell’onda rettificata.  
Questo parametro fornisce una misura quantitativa dell’**energia totale** associata al segnale: $$A = \int_{t_{0}}^{t_{1}} |x(t)|dt$$Dove $x(t)$ è l'ampiezza del segnale nel tempo e $[t_{0}, t_{1}]$ è l'intervallo di osservazione.
Nel caso di un segnale elettromiografico, un’area maggiore sotto la curva indica una **contrazione muscolare più intensa**.  
L’integrale fornisce quindi un parametro utile per correlare il segnale elettrico all’attività fisiologica corrispondente.
#### Analisi del picco massimo
Un’altra _feature_ comunemente utilizzata è il **valore di picco** o **ampiezza massima** del segnale.  
Questo valore rappresenta il punto di massima escursione positiva e varia in funzione dell’intensità della contrazione o della risposta elettrica.  
Analizzando i picchi di diverse registrazioni, è possibile confrontare l’attività di più muscoli o monitorare variazioni nel tempo dovute a fatica o patologie neuromuscolari.
#### Analisi nel dominio della frequenza
Oltre all’analisi nel dominio del tempo, è possibile studiare il segnale nel **dominio della frequenza**, tramite **trasformate** e **filtri lineari**.  
L’obiettivo è individuare quali frequenze predominano nel segnale e con quale intensità.
L’analisi spettrale consente di calcolare la **potenza associata a ciascuna frequenza**: $$P(f) = |X(f)|^2$$Dove $X(f)$ è la trasformata di Fourier del segnale $x(t)$.
L’uso di **filtri passa-basso, passa-alto o passa-banda** permette di isolare le componenti di interesse, eliminando quelle indesiderate.  
In ambito clinico, questa analisi è utile, ad esempio, per distinguere le bande di frequenza caratteristiche dei segnali EEG o per valutare la fatica muscolare nei segnali EMG.
Possiamo riassumere le principali fasi di elaborazione dei segnali biopotenziali come segue:
1. **Acquisizione** del segnale tempo-continuo mediante elettrodi.
2. **Rettificazione** per trasformare le componenti negative in positive.
3. **Calcolo di parametri descrittivi** nel dominio del tempo:
    - valore medio,
    - integrale (area sottesa),
    - ampiezza di picco.
4. **Analisi spettrale** nel dominio della frequenza per identificare le componenti dominanti.
5. **Estrazione di feature** significative, utili per successive analisi statistiche o applicazioni di intelligenza artificiale.

Queste operazioni costituiscono la base della **biosegnalistica clinica** e consentono di correlare i segnali elettrici corporei con parametri fisiologici o patologici.
## Applicazioni: biomarcatori e intelligenza artificiale
Le caratteristiche estratte dai segnali possono essere utilizzate per scopi differenti.  
Da un lato, servono per calcolare **biomarcatori clinici** attraverso metodi statistici classici; dall’altro, possono essere impiegate in **modelli di machine learning** per la classificazione automatica dei segnali.
Ad esempio, un algoritmo può essere addestrato a riconoscere la contrazione muscolare di un soggetto sano rispetto a quella di un paziente con una patologia neuromuscolare, sfruttando parametri come ampiezza media, energia o frequenza dominante.  
Questo approccio rappresenta un’evoluzione significativa rispetto alle metodiche tradizionali, grazie alla capacità dell’intelligenza artificiale di riconoscere pattern complessi e non lineari.
# Sicurezza elettrica nei dispositivi biomedici
Quando si utilizzano dispositivi per la registrazione o l’elaborazione dei segnali biopotenziali, è fondamentale garantire **elevati standard di sicurezza elettrica**.  
Tale requisito vale sia per gli strumenti diagnostici (come ECG, EMG, EEG) sia per i sistemi impiegati in ambito terapeutico o di imaging (come risonanza magnetica o dispositivi impiantabili).
Ogni dispositivo deve rispettare **normative specifiche** che ne definiscono la **classe di sicurezza**.  
Il costruttore è obbligato a dichiarare la categoria di appartenenza secondo la legislazione vigente, affinché lo strumento possa essere **commercializzato e utilizzato in sicurezza** sia per il paziente che per l’operatore.
## Effetti fisiopatologici della corrente elettrica
Il corpo umano è un buon conduttore, essendo composto in gran parte da **acqua e sali minerali**.  
Quando un individuo entra in contatto con una sorgente di corrente elettrica, questa può attraversare i tessuti e generare effetti fisiologici anche gravi.
Le conseguenze dipendono da diversi parametri:
- **intensità della corrente (I)**,
- **durata del contatto (t)**,
- **frequenza della corrente (f)**,
- **percorso seguito dalla corrente all’interno del corpo**.

A seconda dei valori di tali parametri, possono verificarsi effetti patologici di diversa gravità:
- **tetanizzazione muscolare**,
- **arresto respiratorio**,
- **fibrillazione ventricolare**,
- **ustioni** o **danni tissutali localizzati**.
### Caso clinico: tetanizzazione
Nel caso della **tetanizzazione**, la corrente elettrica provoca una contrazione involontaria e continua delle fibre muscolari.  
Quando una persona entra in contatto con una superficie conduttiva non isolata, la corrente attraversa il corpo, stimolando le fibre nervose e muscolari.  
Questo fenomeno impedisce al soggetto di staccarsi spontaneamente dalla sorgente elettrica, aumentando il rischio di danni gravi o letali.
### Effetti della corrente elettrica sul corpo umano
Quando un individuo entra in contatto con una sorgente di corrente elettrica, la corrente attraversa i tessuti corporei generando un **potenziale d’azione indotto** nelle cellule eccitabili, come le fibre muscolari e nervose.  
Questo potenziale provoca la **depolarizzazione della membrana cellulare**, seguita da una **ripolarizzazione**, cioè una sequenza di scarica e ricarica elettrica che determina la contrazione del muscolo.
Nel caso in cui la corrente sia di **bassa intensità**, la contrazione e il rilassamento avvengono in modo alternato e naturale, permettendo al muscolo di tornare allo stato di riposo dopo la stimolazione. Tuttavia, quando la corrente supera determinati valori, il fenomeno fisiologico si altera profondamente.
### Fenomeno della tetanizzazione muscolare
Se la corrente che attraversa il corpo è sufficientemente intensa, le contrazioni muscolari non riescono più a seguire un ciclo regolare di contrazione e rilassamento.  
Il muscolo resta in uno **stato di contrazione continua**, fenomeno definito **tetanizzazione**.  
In questa condizione, le fibre muscolari restano stimolate senza tregua e il soggetto non è in grado di interrompere volontariamente il contatto con la sorgente elettrica.
Il fenomeno si verifica, in genere, per correnti di intensità pari a:
- **10–15 mA** in **corrente alternata (AC)**,
- **100–300 mA** in **corrente continua (DC)**.

Tali valori rappresentano le **soglie di tetanizzazione** per un individuo adulto di media costituzione.
### Effetti progressivi dell'aumento di corrente
Aumentando ulteriormente l’intensità della corrente che attraversa il corpo, si osservano effetti sempre più gravi.
1. **Coinvolgimento dei muscoli respiratori**  
    Correnti di intensità superiore a circa **20–30 mA** (in AC) possono determinare la contrazione tetanica dei **muscoli respiratori**, impedendo la normale ventilazione e causando **paralisi respiratoria**.
2. **Coinvolgimento del muscolo cardiaco**  
    Quando la corrente raggiunge valori compresi tra **50 e 100 mA**, essa può interferire con l’attività elettrica del cuore, provocando **aritmie**, **fibrillazione ventricolare** o **arresto cardiaco**.  
    In questo caso, la corrente altera la normale propagazione dell’impulso elettrico nel miocardio, impedendo la contrazione sincrona e coordinata delle fibre cardiache.
3. **Effetti termici e ustioni**  
    Correnti ancora più elevate causano **danni tissutali diretti** per effetto Joule, con aumento della temperatura dei tessuti, necrosi e **ustioni interne o superficiali**.  
    In queste condizioni, la pelle e i tessuti sottostanti possono subire gravi lesioni permanenti.
### Correlazione tra intensità di corrente e gravità dell'effetto
Gli effetti della corrente elettrica sul corpo umano sono proporzionali all’**intensità della corrente (I)** e al **tempo di esposizione (t)**.
In generale, all'aumentare di $I$ o $t$, aumenta anche la gravità del danno.
Oltre all’intensità e al tempo, anche la **frequenza** e il **percorso della corrente** all’interno del corpo influenzano l’entità del danno.  
Ad esempio, una corrente che attraversa il torace (dal braccio al piede) è più pericolosa rispetto a una che attraversa solo un arto, poiché può coinvolgere cuore e polmoni.
### Effetti a bassa intensità: soglia di percezione
L’essere umano è in grado di percepire il passaggio della corrente elettrica già a valori molto bassi.  
La **soglia di percezione** si colloca intorno a **0,5–1 mA** in corrente alternata.  
A questi livelli si avverte una leggera sensazione di formicolio, ma non si verificano effetti dannosi.
All’aumentare dell’intensità:
- tra **10 e 20 mA**, compare la **tetanizzazione muscolare**;
- intorno a **50 mA**, si manifesta la **paralisi respiratoria**;
- oltre i **100 mA**, possono insorgere **fibrillazione ventricolare** o **arresto cardiaco**.
#### Correnti di microampere e dispositivi impiantabili
Nel caso di pazienti portatori di **dispositivi impiantabili** (come pacemaker o defibrillatori interni), anche **correnti dell’ordine dei microampere (μA)** possono risultare pericolose.  
In questi soggetti, infatti, la corrente può interferire con i circuiti elettronici del dispositivo, alterandone il funzionamento o provocando stimolazioni anomale del miocardio.
Per questo motivo, è fondamentale che gli strumenti elettromedicali siano **isolati e schermati** in conformità con le normative di sicurezza, evitando qualsiasi rischio di dispersione elettrica.
#### Zone di rischio in funzione di corrente e tempo
L’analisi sperimentale mostra che, in **corrente alternata**, gli effetti della stimolazione elettrica si possono suddividere in **tre aree principali** in funzione dell’intensità della corrente e del tempo di contatto:
1. **Zona di sicurezza (fino a 0,5 mA)**  
    Il soggetto percepisce appena il passaggio della corrente, ma non si verificano effetti fisiologici rilevanti.
2. **Zona di pericolo intermedio (0,5–30 mA)**  
    Con l’aumento dell’intensità, possono manifestarsi contrazioni muscolari involontarie e tetaniche.  
    In questa fase, la corrente può impedire al soggetto di staccarsi dalla sorgente.
3. **Zona critica (>30 mA)**  
    Correnti elevate provocano contrazioni dei muscoli respiratori, seguite dalla **fibrillazione ventricolare** e, in casi estremi, dall’arresto cardiaco o dalla morte.

In termini grafici, la relazione tra **intensità di corrente (I)** e **tempo di esposizione (t)** mostra che l’aumento dell’una o dell’altro porta a un rischio crescente, secondo una curva esponenziale di sicurezza definita empiricamente nelle normative internazionali (IEC 60479).
#### Fibrillazione ventricolare: il rischio massimo
La **fibrillazione ventricolare** rappresenta l’effetto più grave del passaggio di corrente attraverso il torace.  
In questa condizione, le fibre muscolari cardiache si contraggono in modo asincrono e disordinato, impedendo al cuore di pompare sangue efficacemente.  
Se non viene interrotta tempestivamente tramite defibrillazione, la fibrillazione ventricolare conduce in pochi secondi all’arresto circolatorio e alla morte.
#### Relazione tra intensità, tempo e frequenza della corrente elettrica
Quando la **corrente elettrica** che attraversa il corpo umano raggiunge **valori elevati**, il **tempo di esposizione** tollerabile diminuisce notevolmente.  
In altre parole, a intensità maggiori corrisponde un tempo critico sempre più breve, oltre il quale si verificano **effetti fisiopatologici gravi**.
Questa relazione può essere rappresentata da una **curva caratteristica** (indicata come _C1_, _C2_, _C3_), che esprime la **probabilità di danno o letalità** in funzione del tempo di contatto e dell’intensità di corrente. 
L’andamento è **curvilineo decrescente**, a indicare che un incremento dell’intensità comporta una riduzione del tempo di sopportazione.
#### Relazione inversa tra frequenza e rischio biologico
La **frequenza** della corrente elettrica è inversamente proporzionale alla sua **pericolosità biologica**.  
Infatti, quando lo stimolo elettrico si ripete a frequenze più elevate, le cellule non hanno il tempo di completare il ciclo di **depolarizzazione e ripolarizzazione** della membrana, e quindi non si genera un **potenziale d’azione efficace**.
Ciò significa che, a parità di intensità, una corrente ad **alta frequenza** tende a produrre effetti meno dannosi rispetto a una a **bassa frequenza**, poiché il tessuto biologico non riesce a rispondere pienamente a stimoli così rapidi.
#### Importanza del percorso della corrente nel corpo umano
Un altro fattore determinante è il **percorso della corrente** all’interno dell’organismo.  
Se il flusso elettrico attraversa regioni critiche come il **torace** — ad esempio nel tragitto **mano sinistra–cuore–piede** — il rischio è massimo, poiché il passaggio coinvolge **il muscolo cardiaco** e può interferire con la sua normale attività elettrica, provocando **aritmie** o **fibrillazione ventricolare**.
Al contrario, percorsi limitati a segmenti periferici (ad esempio **mano–avambraccio**) sono relativamente meno pericolosi, poiché non interessano organi vitali.
## Classificazione dei rischi elettrici: macroshock e microshock
I rischi derivanti dal contatto con la corrente elettrica si distinguono in due principali categorie:
1. **Macroshock**
2. **Microshock**

Queste due tipologie si differenziano in base al **modo in cui la corrente attraversa il corpo** e all’**intensità** coinvolta.
### Macroshock
Il **macroshock** si verifica quando il soggetto entra in **contatto diretto o indiretto** con una parte in tensione di un impianto elettrico o di un dispositivo in funzione.
#### Contatto diretto
Avviene quando una persona tocca direttamente una parte conduttrice in tensione.  
Esempio: il paziente o l’operatore tocca la carcassa metallica di un’apparecchiatura difettosa (come una lavatrice o un dispositivo medico non isolato).  
La corrente attraversa il corpo e si disperde verso terra, generando un rischio elevato di **tetanizzazione** o **arresto cardiaco**.
#### Contatto indiretto
Si verifica quando la corrente passa attraverso un **conduttore intermedio**, come una parte metallica in contatto con il circuito guasto o una struttura collegata a terra.  
In questo caso, la presenza di **interruttori differenziali** e di un **impianto di messa a terra efficiente** consente di scaricare la corrente di guasto, riducendo il rischio di lesioni.
Se il sistema di messa a terra è assente o difettoso, la corrente può attraversare direttamente il corpo umano, determinando effetti potenzialmente letali.
### Microshock
Il **microshock** rappresenta una forma di rischio più specifica e insidiosa, tipica dell’ambiente clinico e ospedaliero.  
Si verifica quando **correnti di bassissima intensità**, dell’ordine di pochi **microampere (μA)**, attraversano **zone interne del corpo**, in particolare il **miocardio**, attraverso dispositivi invasivi o impiantabili.
Esempi tipici includono
- Pazienti con **cateteri intracardiaci**;
- Portatori di **pacemaker** o **defibrillatori**;
- Strumenti diagnostici o terapeutici che penetrano nei tessuti.

In tali casi, anche una corrente minima può provocare **aritmie** o **fibrillazione ventricolare**, poiché agisce direttamente sul tessuto elettricamente eccitabile del cuore.
### Correnti pericolose e limiti di sicurezza
La **corrente di soglia per il microshock** può essere di appena **10–50 μA**, sufficiente a indurre disturbi nel ritmo cardiaco.  
In termini generali:
- **Macroshock**: rischio significativo per correnti > 10 mA
- **Microshock**: rischio significativo già per correnti < 100 μA

La protezione da tali fenomeni è fondamentale in tutti gli ambienti sanitari, in particolare nelle **sale operatorie** e nelle **unità di terapia intensiva**, dove sono presenti numerosi dispositivi elettrici collegati direttamente o indirettamente al paziente.
### Sistemi di protezione contro il microshock
Per minimizzare il rischio di microshock, negli ambienti clinici vengono adottati sistemi di sicurezza specifici, tra cui:
1. **Equipotenzialità**  
    Tutti i dispositivi elettrici presenti nella sala operatoria sono collegati a un **sistema equipotenziale** che uniforma il potenziale elettrico tra le apparecchiature, impedendo il passaggio di correnti per differenza di potenziale.
2. **Messa a terra dedicata**  
    Ogni presa e dispositivo è connesso a un impianto di **messa a terra indipendente**, progettato per scaricare le dispersioni direttamente verso il suolo
3. **Isolamento dei circuiti**  
    Le apparecchiature elettromedicali sono isolate dal punto di vista elettrico e progettate per limitare la corrente di dispersione entro valori inferiori alle soglie di pericolo per il paziente.
### Classificazione dei dispositivi elettromedicali
I dispositivi utilizzati in ambito sanitario vengono classificati in base al **grado di rischio elettrico** e alla **modalità di contatto con il paziente**.  
Le principali categorie comprendono:
- **Classe I**: dispositivi con collegamento di messa a terra (ad esempio, strumenti da banco o centrifughe da laboratorio).
- **Classe II**: dispositivi con doppio isolamento, privi di collegamento diretto a terra.
- **Classe III**: dispositivi alimentati a bassissima tensione di sicurezza (SELV).

Inoltre, i dispositivi che vengono a contatto con il paziente si distinguono ulteriormente in:
- **Tipo B**: contatto corporeo non critico.
- **Tipo BF**: contatto con il corpo ma non con il cuore.
- **Tipo CF**: contatto diretto con il cuore o con aree ad alto rischio elettrico.

Questa classificazione è indispensabile per garantire la **sicurezza elettrica del paziente** e la **conformità normativa** nella pratica clinica.
#### Collegamento a terra e sicurezza elettrica dei dispositivi
Nel contesto delle apparecchiature biomediche, la **sicurezza elettrica** è garantita attraverso specifici sistemi di **collegamento a terra** e di **isolamento elettrico**.  
Alcuni dispositivi medici necessitano di un **collegamento diretto alla massa a terra**, che permette di disperdere eventuali correnti di fuga, proteggendo così sia il paziente sia l’operatore.
Altri dispositivi, invece, sono progettati con **doppio isolamento**, il che significa che la protezione elettrica è ottenuta mediante due barriere indipendenti, senza bisogno di un collegamento diretto alla terra.  
Questo tipo di protezione è tipico degli strumenti **portatili** e **autonomi**, come
- Stadiometri elettronici,
- Monitor multiparametrici,
- Elettrocardiografi portatili.

Tali strumenti, essendo **isolati internamente**, non necessitano di un collegamento esterno di messa a terra, garantendo comunque un elevato livello di sicurezza.
#### Apparecchiature con alimentaizone interna
Una categoria distinta è rappresentata dalle **apparecchiature con alimentazione interna**, cioè dotate di **batterie ricaricabili** o sistemi di alimentazione autonomi.  
Questi dispositivi offrono un vantaggio in termini di mobilità, ma presentano anche un **rischio potenziale**:  
un’eventuale anomalia nel sistema di ricarica o nel circuito interno potrebbe determinare dispersioni di corrente e quindi compromettere la sicurezza elettrica.
Per tale motivo, le apparecchiature con alimentazione interna devono rispettare rigorosi **standard di isolamento** e sono soggette a **verifiche periodiche di sicurezza**.
### Classificazione dei dispositivi elettromedicali in base alla sicurezza elettrica
Le apparecchiature elettromedicali vengono classificate in base:
1. Al **tipo di protezione elettrica** adottata,
2. Al **grado di contatto** con il paziente.

Queste classificazioni determinano il livello di rischio ammesso e le misure di sicurezza richieste.
#### Dispositivi di tipo B
I dispositivi **di tipo B** (_Body_) sono quelli che **entrano in contatto con il corpo umano**, ma non direttamente con il cuore o con zone altamente sensibili.  
Essi offrono una **protezione di base** e presentano un rischio elettrico relativamente basso.  
Esempi tipici:
- Bilance mediche,
- Termometri digitali,
- Monitor di pressione arteriosa.
#### Dispositivi di tipo BF
I dispositivi **di tipo BF** (_Body Floating_) sono progettati per entrare in contatto con il corpo, ma con **un isolamento supplementare** rispetto ai dispositivi di tipo B.  
Essi vengono utilizzati, ad esempio, per:
- Elettrocardiografi,
- Ecografi,
- Strumenti diagnostici a contatto prolungato con la cute.

La **corrente di dispersione ammessa** per questi dispositivi è inferiore rispetto ai dispositivi di tipo B, aumentando così la sicurezza per il paziente.
#### Dispositivi di tipo CF
I dispositivi **di tipo CF** (_Cardiac Floating_) sono destinati al contatto diretto con il **cuore** o con **aree interne altamente sensibili**, come le cavità toraciche.  
Essi richiedono il **massimo livello di sicurezza elettrica**, poiché anche minime correnti di dispersione possono provocare **aritmie o fibrillazioni ventricolari**.
I dispositivi CF includono
- Cateteri intracardiaci,
- Elettrodi per pacemaker,
- Sistemi di monitoraggio emodinamico invasivo.

In questi strumenti, la corrente di dispersione ammessa è estremamente bassa, dell’ordine di pochi microampere.
### Classificazione regolatoria e verifica ministeriale
Tutte le apparecchiature elettromedicali devono essere **classificate e registrate** presso il **Ministero della Salute** prima della loro immissione in commercio.  
Il produttore è tenuto a:
- Indicare la **classe di appartenenza** del dispositivo (B, BF o CF),
- Garantire la **conformità alle normative europee** (Direttiva 93/42/CEE e Regolamento UE 2017/745),
- Effettuare e documentare **test di sicurezza elettrica periodici**.

La classificazione influisce anche sulla **frequenza delle verifiche tecniche** obbligatorie, che devono essere eseguite da personale qualificato o da ditte certificate.
#### Verifiche di sicurezza periodiche
Le verifiche di sicurezza elettrica rappresentano un elemento fondamentale della **metodologia clinica di laboratorio** e della gestione delle apparecchiature biomediche.  
Esse comprendono:
- Controllo della **resistenza di isolamento**,
- Misura della **corrente di dispersione**,
- Verifica dell’efficienza del **collegamento a terra**.

La periodicità delle verifiche varia in base alla classe del dispositivo:
- **Dispositivi ad alto rischio (classe CF)**: ogni **6 mesi**;
- **Dispositivi a rischio intermedio o basso (B e BF)**: almeno **una volta l’anno**.

Ogni controllo deve essere registrato in un **registro di sicurezza elettrica**, con indicazione della data, del tecnico responsabile e dell’esito del test.
#### Gestione delle anomalie e manutenzione
Nel caso in cui un dispositivo presenti **anomalie o guasti elettrici**, esso deve essere **immediatamente dismesso** dall’uso clinico e **rimosso dal reparto o dal laboratorio**.  
Il dispositivo viene quindi inviato alla **manutenzione autorizzata** o direttamente alla **casa produttrice** per la revisione.
Il tecnico responsabile della sicurezza (RSVP o RSPP) deve garantire che:
1. Ogni intervento sia documentato;
2. I dispositivi non conformi non vengano rimessi in funzione prima della verifica di sicurezza finale;
3. I cicli di manutenzione preventiva siano rispettati.
#### Registro di sicurezza e responsabilità
Ogni struttura sanitaria o laboratorio deve mantenere un **registro aggiornato dei dispositivi elettromedicali**, nel quale siano riportati:
- Numero di inventario,
- Classe di sicurezza (B, BF, CF),
- Ultima verifica effettuata,
- Scadenza della prossima manutenzione.    

La gestione di questo registro è compito del **responsabile della sicurezza elettrica** o del **tecnico di laboratorio biomedico incaricato**, figura fondamentale per garantire la conformità alle normative di sicurezza e la tutela del paziente.