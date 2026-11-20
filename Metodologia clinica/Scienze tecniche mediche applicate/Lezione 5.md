# Strumentazione biomedica e metodologia di misurazione
La lezione odierna affronta i principi fondamentali della **strumentazione biomedica**, con particolare attenzione alla **catena di acquisizione del segnale**, alla **metodologia di misurazione corretta** e alle **modalità di applicazione clinica**.  
L’obiettivo è comprendere come interpretare correttamente i dati tecnici provenienti dai dispositivi medicali che verranno utilizzati nei laboratori o negli ambulatori.
## Sensore e trasduttore: differenze fondamentali
Nella rilevazione di un fenomeno fisico, il primo elemento chiave è il **sensore**, ovvero il dispositivo in grado di **rilevare una grandezza fisica** e **trasformarla in un segnale leggibile**. Tuttavia, spesso il segnale prodotto dal sensore non è ancora adatto per l’elaborazione elettronica.
A questo punto interviene il **trasduttore**, la cui funzione è quella di **convertire il segnale fisico rilevato dal sensore in un segnale elettrico**.  
In altre parole:
- Il **sensore** misura la grandezza fisica (ad esempio, una pressione o un potenziale biologico).
- Il **trasduttore** trasforma tale informazione in **segnale elettrico**, rendendola interpretabile dal sistema di acquisizione.

Un esempio tipico è quello dei **biopotenziali**: un segnale muscolare o cardiaco, che di per sé è un fenomeno fisiologico, viene convertito in un segnale elettrico per essere visualizzato, registrato o analizzato.
### Fasi della catena di acquisizione del segnale
La **catena di acquisizione** comprende diverse fasi:
1. **Rilevazione**: il sensore percepisce il fenomeno fisico.
2. **Trasduzione**: il traduttore converte il segnale in forma elettrica.
3. **Condizionamento del segnale**: il segnale elettrico viene amplificato e filtrato per ridurre il rumore e migliorare la qualità.  
    Gli **amplificatori** e i **filtri** sono componenti fondamentali in questa fase.
4. **Elaborazione**: il segnale può essere ulteriormente trattato tramite circuiti o software per estrarre le informazioni utili.
5. **Visualizzazione**: infine, il segnale viene rappresentato su uno strumento di lettura, come monitor, stampante o display digitale.

Il risultato finale è la **misura**, ovvero il valore numerico o grafico che rappresenta la grandezza osservata.
### Caratteristiche di una misura corretta
La **misura** costituisce l’elemento essenziale di qualsiasi rilevazione clinica o ambientale.  
Essa deve possedere caratteristiche di **accuratezza**, **ripetibilità** e **tracciabilità**, in accordo con le **normative tecniche e metrologiche** di riferimento.
## Classificazione degli strumenti di misura
Una prima distinzione tra gli strumenti riguarda la natura del segnale trattato:
- **Strumento analogico**: elabora segnali **continui nel tempo**.  
    Esempio: la registrazione di un segnale sonoro o biologico, che varia in modo continuo.
- **Strumento digitale**: acquisisce il segnale continuo e lo **trasforma in una sequenza discreta di valori numerici** tramite un processo detto **campionamento**.  
    Questo permette di rappresentare digitalmente un fenomeno continuo.
### Strumenti lineari e non lineari
Un’altra classificazione si basa sulla relazione tra il **segnale di ingresso** (input) e quello di **uscita** (output).
#### Strumenti lineari
Uno strumento è detto **lineare** quando esiste una proporzionalità diretta tra ingresso e uscita, descritta da una funzione lineare: $$U = K \cdot P  + P_{0}$$Dove:
- $U$: segnale di uscita
- $P$: grandezza fisica di ingresso
- $K$: **costante di proporzionalità** (sensibilità)
- $P_{0}$: **offset**, valore costante di spostamento
Ad esempio, in un **trasduttore di pressione**, un aumento lineare della pressione sanguigna ($P$) comporta un aumento proporzionale del segnale elettrico (U).
#### Strumenti non lineari
Uno strumento è **non lineare** quando la relazione tra ingresso e uscita non è rappresentabile con una retta. In questi casi, la funzione può essere **esponenziale**, **logaritmica** o di altra natura.
Ciò avviene, ad esempio, in alcuni dispositivi elettromiografici o gamma-scan, dove il segnale rilevato non cresce proporzionalmente alla grandezza misurata.  
Le cause di non linearità possono includere:
- **Interferenze esterne** (ad esempio, il sudore o artefatti muscolari).
- **Errori di contatto degli elettrodi**.
- **Variazioni ambientali o fisiologiche**.

Questi fattori introducono distorsioni o variazioni che rendono il segnale non perfettamente proporzionale all’ingresso.
### Strumenti assoluti e relativi
Gli strumenti di misura possono anche essere distinti in **assoluti** e **relativi**.
- **Strumento assoluto**: fornisce direttamente il valore della grandezza misurata senza confronti con altri riferimenti.  
    Esempio classico è la **campana di Bunsen o di Berberi**, in cui la misura si basa su una **legge fisica interna** al dispositivo stesso.  
    Il sistema di misura è quindi **autosufficiente**, poiché contiene al suo interno il proprio riferimento fisico.
- **Strumento relativo**: (menzionato implicitamente) necessita invece di un **confronto con un valore noto** o di **taratura** rispetto a uno standard esterno per fornire una misura attendibile.
### Strumenti tarati e sistema di riferimento
#### La taratura dei dispositivi medicali
A differenza degli strumenti assoluti, la **strumentazione tarata** rappresenta la tipologia più comune di dispositivi medicali.  
In questo caso, ogni strumento possiede un **sistema di riferimento** esterno, definito dal **processo di calibrazione** eseguito dal produttore.
Durante la produzione, infatti, il dispositivo viene **tarato rispetto a uno standard oggettivo**, che garantisce l’accuratezza e la riproducibilità delle misure.  
Ad esempio, i **biosensori** vengono calibrati rispetto a valori di riferimento stabiliti in fase di fabbricazione, e i risultati di tale calibrazione sono riportati nella **scheda tecnica** del dispositivo.
Ogni volta che il dispositivo viene utilizzato in laboratorio o in ambulatorio, è necessario verificare che le sue misurazioni rientrino nei limiti previsti.  
Se si riscontrano **anomalie o deviazioni**, lo strumento deve essere **ritarato**, così da mantenere la conformità alle **specifiche del costruttore**.
#### Funzione di trasferimento e metriche di prestazione
##### Concetto di funzione di trasferimento
Tutte le caratteristiche viste in precedenza — come sensibilità, accuratezza e linearità — vengono descritte matematicamente attraverso la **funzione di trasferimento** dello strumento.  
Essa rappresenta la relazione tra l’**ingresso** e l’**uscita** del sistema: $$y = f(x)$$Dove:
- $x$ è la grandezza di ingresso (ad esempio una pressione o un potenziale)
- $y$ è il valore di uscita (ad esempio il segnale elettrico convertito).
Ogni valore di ingresso $x$ corrisponde a un determinato valore di uscita $y$, e la forma della funzione $f(x)$ descrive il comportamento dello strumento.
##### Parametri statici e dinamici
Le **metriche di prestazione** di uno strumento possono essere suddivise in due categorie principali:
- **Parametri statici**: descrivono il comportamento dello strumento in condizioni stazionarie, ossia quando la grandezza misurata **non varia nel tempo**.  
    Esempio: il **peso corporeo** o la **temperatura** in un breve intervallo temporale restano pressoché costanti.
- **Parametri dinamici**: descrivono la risposta dello strumento quando la grandezza di ingresso **varia nel tempo**.  
    Esempio: durante la registrazione di un **segnale elettrocardiografico (ECG)**, il valore del segnale cambia in ogni istante e lo strumento deve essere in grado di seguirne correttamente le variazioni.

Queste metriche forniscono **descrittori quantitativi oggettivi** che indicano il livello di **prestazione e affidabilità** dello strumento.  
Durante la scelta di un dispositivo per un laboratorio o un ambulatorio, tali caratteristiche rappresentano elementi fondamentali di valutazione.
#### Analisi della linearità e funzione di trasferimento
##### Rappresentazione ingresso uscita
Consideriamo un generico strumento con:
- **ingresso** indicato come x,
- **uscita** indicata come y.

Supponiamo di registrare una serie di valori di ingresso ($5, -4, -3, \ldots$) e i corrispondenti valori di uscita, espressi ad esempio come **tensioni elettriche**.  
Se rappresentiamo questi punti in un **diagramma cartesiano** (ingresso sull’asse delle ascisse e uscita sull’asse delle ordinate), possiamo interpolare i punti sperimentali con una curva che descriva l’andamento del sistema.
Nel caso ideale, l’interpolazione risulta essere una **retta**: ciò indica che **a ogni valore di ingresso corrisponde un’unica uscita proporzionale**, condizione tipica di uno **strumento lineare**.
##### Scarto e accuratezza
Durante le misurazioni reali, i punti sperimentali non coincidono perfettamente con la retta ideale di riferimento.  
La **differenza** tra il valore misurato e il valore teorico viene definita **scarto**
Tali scarti rappresentano piccole deviazioni dovute a **errori di misura**, **disturbi** o **imperfezioni di taratura**.  
Tuttavia, se gli scarti rientrano entro un **intervallo di confidenza accettabile**, lo strumento può essere considerato affidabile e coerente con la funzione di trasferimento prevista.
Nel caso ideale, la **funzione di trasferimento** di uno strumento lineare può essere espressa come: $$y = Kx + y_{0}$$Dove:
- $K$: **costante di sensibilità** 
- $y_{0}$: **offset** o valore di uscita a ingresso nullo. 

In un dispositivo perfettamente lineare, la retta avrebbe inclinazione di 45° (cioè K=1), ma nella realtà può presentare una piccola deviazione, ad esempio un’inclinazione leggermente inferiore e un offset positivo (es. y0 = 0.2)
#### Proprietà della linearità
Uno strumento si definisce **lineare** se soddisfa due proprietà fondamentali:
1. **Additività**: dove la somma di due ingressi produce la somma corrispondente alle due uscite
2. **Omogeneità**: se l'ingresso viene moltiplicato per una costante, anche l'uscita verrà moltiplicata per la stessa costante.

Queste due proprietà garantiscono che lo strumento risponda **in modo proporzionale e prevedibile** alle variazioni dell’ingresso.
#### Accuratezza della misura
##### Definizione di accuratezza
L’**accuratezza** (o **curatezza**) di uno strumento rappresenta il grado di **prossimità tra il valore misurato e il valore vero** della grandezza.  
Essa si calcola rapportando lo **scarto** tra valore misurato e valore reale al valore vero, espresso in percentuale: $$\text{Accuratezza} = \left( 1 - \frac{|x_{\text{misurato}} - x_{\text{vero}}|}{x_\text{vero}} \right) \times 100$$Oppure, in forma più semplice: $$\text{Errore relativo} = \frac{|x_{\text{misurato}} - x_{\text{vero}}|}{x_\text{vero}}$$
L’accuratezza indica dunque **quanto la misurazione si avvicina alla retta di regressione ideale** fornita dal costruttore.  
Può essere espressa rispetto:
- al **valore vero** (standard di riferimento assoluto),
- oppure al **valore di uscita a piena scala**, secondo quanto indicato nella scheda tecnica dello strumento.

Quando si acquista un dispositivo per il proprio ambulatorio, il primo parametro da considerare è **l’accuratezza** dello strumento.  
L’accuratezza rappresenta la capacità del dispositivo di fornire una misura vicina al valore reale o teorico della grandezza che si desidera analizzare. In altre parole, è un indice di **fedeltà al valore vero**.
Quando si sceglie un apparecchio — ad esempio un sistema di registrazione o un sensore che rileva un segnale in un certo intervallo di misura — è fondamentale verificare che rispetti i **canoni di accuratezza** richiesti per l’applicazione clinica.
##### Ripetibilità delle misure
Un secondo parametro fondamentale è la **ripetibilità**, cioè la capacità del dispositivo di fornire lo stesso risultato quando la misura viene ripetuta nelle medesime condizioni operative.
In pratica, per le stesse condizioni di ingresso, il dispositivo deve essere in grado di generare risultati identici o molto simili.  
Questo parametro misura la **stabilità e la costanza** del sistema di misurazione nel tempo.
##### Differenza tra accuratezza e ripetibilità
Per comprendere la differenza tra accuratezza e ripetibilità, immaginiamo un bersaglio e delle frecce (o "tricette") lanciate verso il centro rosso.
- **Caso A:** le tre frecce colpiscono il centro del bersaglio, molto vicine tra loro.  
    → Lo strumento è **accurato e ripetibile**.
- **Caso B:** le frecce colpiscono punti diversi ma complessivamente centrano il bersaglio rosso.  
    → Lo strumento è **accurato ma poco ripetibile**.
- **Caso C:** le frecce colpiscono tutte la stessa zona, ma lontano dal centro rosso.  
    → Lo strumento è **ripetibile ma non accurato**.
- **Caso D:** le frecce sono sparse e lontane dal centro.  
    → Lo strumento è **né accurato né ripetibile**.

In sintesi:
- **Accuratezza:** capacità di fornire una misura vicina al valore reale.
- **Ripetibilità:** capacità di fornire sempre lo stesso risultato in condizioni identiche.
##### Condizioni ambientali e ripetibilità
La ripetibilità è garantita solo se le **condizioni al contorno** rimangono costanti, come:
- temperatura ambientale,
- luminosità,
- rumore,
- vibrazioni,
- umidità.

Se queste variabili vengono mantenute fisse, e lo strumento fornisce risultati uguali in più misurazioni successive, allora esso può essere considerato **ripetibile**.
#### Sensibilità del dispositivo
La **sensibilità** è un altro parametro chiave di un sistema di misura. Essa rappresenta il **rapporto tra la variazione del segnale in uscita e la variazione del segnale in ingresso**: $$S = \frac{\Delta y}{\Delta x}$$
Uno strumento può avere **alta sensibilità** (cioè reagisce a piccole variazioni dell’ingresso) oppure **bassa sensibilità** (occorrono grandi variazioni dell’ingresso per modificare l’uscita).
#### Soglia e saturazione
Ogni strumento presenta limiti di funzionamento. Due parametri importanti sono:
##### Soglia
La **soglia** rappresenta il valore minimo o massimo dell’ingresso al di sotto (o al di sopra) del quale lo strumento non è in grado di rilevare variazioni.
##### Saturazione
La **saturazione** si verifica quando, superato un certo valore di ingresso, l’uscita rimane costante.  
Ad esempio, un termometro progettato per misurare fino a 45°C non potrà indicare correttamente 100°C: anche se la temperatura reale aumenta, il dispositivo continuerà a mostrare il valore massimo (45°C).  
In questo caso si dice che lo strumento ha raggiunto la **soglia di saturazione**.
#### Parametri statici del dispositivo
I parametri come:
- **accuratezza**,
- **risoluzione**,
- **ripetibilità**,

sono definiti **parametri statici** del dispositivo, poiché descrivono il comportamento dello strumento in condizioni stazionarie, cioè senza variazioni nel tempo.
Se invece lo strumento **non è lineare**, significa che la relazione tra ingresso e uscita non segue un andamento proporzionale ideale.
#### Zona morta
La **zona morta** è l’intervallo di valori dell’ingresso per i quali l’uscita rimane nulla.  
In altre parole, piccole variazioni del segnale in ingresso non producono alcuna risposta misurabile in uscita.
Matematicamente, si tratta di un tratto iniziale della curva caratteristica del dispositivo in cui: $$x \in [x_{1}, x_{2}] \Rightarrow y = 0$$Oltre questi valori soglia, l’uscita comincia a crescere o decrescere linearmente, dando origine a due rami distinti della curva caratteristica.
#### Isteresi
Un altro fenomeno tipico dei dispositivi di misura è l’**isteresi**.  
Essa si verifica quando la risposta del dispositivo dipende non solo dal valore corrente dell’ingresso, ma anche dal **percorso seguito** per arrivarci.
Ad esempio, se si misura la lunghezza di un oggetto spostando un righello da sinistra verso destra, si otterranno certi valori.  
Ripetendo la misura in direzione opposta (da destra verso sinistra), il dispositivo potrebbe fornire valori leggermente diversi, pur con le stesse condizioni fisiche.
Questo accade perché il sistema presenta **un ritardo o una memoria interna** rispetto alla variazione dell’ingresso.
Graficamente, la curva di isteresi appare come un **anello chiuso**: la traiettoria di salita (ingresso crescente) non coincide con quella di discesa (ingresso decrescente).
Quando un dispositivo di misurazione viene sottoposto a variazioni dell’ingresso nel tempo, la **curva di trasferimento** (cioè la relazione tra ingresso e uscita) può non essere perfettamente lineare.  
In questi casi, l’uscita può variare in modo differente a seconda che l’ingresso aumenti o diminuisca.
Questo fenomeno genera una **curva di isteresi**, caratterizzata da un andamento crescente e decrescente non coincidente: l’uscita per un certo valore di ingresso dipende anche dal percorso seguito (cioè se il valore è stato raggiunto salendo o scendendo).
In pratica, la risposta del dispositivo non è più univoca, ma differente a seconda della direzione della variazione dell’ingresso.  
Ciò introduce **errori sistematici o anomalie** nel funzionamento, che non sempre possono essere completamente corretti, ma possono essere **limitati o compensati** attraverso la taratura e la calibrazione periodica dello strumento.
### Caratteristiche dinamiche degli strumenti biomedici
#### Risposta temporale
Le **caratteristiche dinamiche** di uno strumento descrivono come esso reagisce alle variazioni nel tempo del segnale d’ingresso.  
Ad esempio, un elettromiografo (EMG) registra i **potenziali muscolari**, che variano rapidamente nel tempo.  
Lo strumento deve quindi essere in grado di rispondere a tali variazioni in modo fedele e tempestivo.
L’andamento temporale della risposta può essere rappresentato graficamente ponendo sull’asse delle ascisse il **tempo** e sull’asse delle ordinate l’**uscita del segnale**.
#### Tempo di salita
Uno dei principali parametri dinamici è il **tempo di salita (rise time)**, definito come l’intervallo necessario affinché l’uscita raggiunga il 90% del valore finale a seguito di una variazione dell’ingresso.
Un tempo di salita più breve indica una **costante di tempo** più rapida, e quindi una **maggiore capacità del dispositivo di seguire rapidamente le variazioni del segnale**.  
Più la risposta è veloce, più la misurazione risulta fedele e accurata.
#### Esempio di risposta dinamica
Supponiamo di registrare un’attività muscolare:
- Se il muscolo si contrae e viene registrato **istantaneamente**, il valore può risultare di **5000 µV**.
- Se la stessa contrazione viene registrata con un ritardo di **10 secondi**, il valore potrebbe scendere a **3000 o 2000 µV**, poiché la risposta dello strumento è più lenta.

Questo esempio mostra come la **costante di tempo** del sistema influisca sulla capacità del dispositivo di riprodurre fedelmente le variazioni fisiologiche reali.
#### Importanza della stabilità dei parametri
Sia le **caratteristiche statiche** (accuratezza, ripetibilità, sensibilità) sia le **caratteristiche dinamiche** (tempo di salita, risposta nel tempo) sono definite dai costruttori dello strumento.  
Tuttavia, con l’uso o il trascorrere del tempo, questi parametri possono variare e introdurre **errori di misurazione**.
È quindi essenziale conoscere i parametri fondamentali per:
- identificare eventuali anomalie,
- correggere o compensare errori,
- mantenere la qualità delle misurazioni cliniche.
### Tipologie di errori di misurazione
Gli errori che possono influenzare una misura si dividono in diverse categorie:
1. **Errori casuali** – dovuti a fluttuazioni imprevedibili o rumore di fondo.
2. **Errori sistematici** – derivanti da tarature errate o malfunzionamento dello strumento.
3. **Errori dell’operatore** – causati da errata lettura, posizionamento o interpretazione del dato.
4. **Errori intrinseci dello strumento** – connessi ai limiti fisici del dispositivo.
#### Definizione di errore e incertezza di misura
L’**errore di misura** rappresenta la differenza tra il valore misurato e il valore reale o di riferimento.  
In pratica, quando riportiamo un dato clinico — ad esempio la concentrazione di glucosio nel sangue — lo esprimiamo come $$\text{Valore misurato} = \bar{x} \pm U$$Dove:
- $\bar{x}$: **valore medio** delle misurazioni
- $U$: **incertezza di misura**.

L’incertezza esprime la **qualità della misurazione**, ovvero il grado di fiducia che possiamo attribuire al valore medio registrato.
#### Intervallo di confidenza
L’intervallo di confidenza rappresenta la **fascia di valori** entro la quale ci si aspetta che cada il valore vero della grandezza misurata, con una certa probabilità (ad esempio il 95%).ù
Ad esempio, se il valore medio di un potenziale muscolare è di **3 µV**, l’intervallo di confidenza al 95% potrebbe essere compreso tra **1.5 µV** e **5.6 µV**.  
Questo significa che, ripetendo la misura più volte, il valore reale si troverà in quell’intervallo nel 95% dei casi.
### Tipologie di misure
Le misurazioni possono essere:
- **Dirette:** ottenute applicando lo strumento direttamente alla grandezza da misurare (es. pesare un campione su una bilancia).
- **Indirette:** ricavate applicando **leggi fisiche o relazioni matematiche** tra grandezze misurabili (ad esempio il calcolo della pressione tramite la legge di Boyle).

Nelle misure indirette, gli errori si **propagano** attraverso le relazioni matematiche utilizzate.
#### Misura diretta e misura indiretta
Nelle scienze tecniche mediche applicate alla metodologia clinica, le misure possono essere **dirette** o **indirette**.  
Una **misura diretta** si effettua quando lo strumento viene applicato direttamente al fenomeno da misurare. Ad esempio, se misuriamo la lunghezza di un tavolo, possiamo ottenere un valore medio pari a **6 cm**, con un valore massimo di **8 cm** e un minimo di **2 cm**.  
In questo caso, è possibile determinare **l’errore** associato alla misurazione, insieme all’**incertezza**, e rappresentarlo come valore medio accompagnato dall’errore assoluto, relativo o percentuale.
Nella **misura indiretta**, invece, il valore desiderato viene calcolato attraverso una **relazione matematica** che coinvolge altre grandezze misurate. In tal caso, l’errore complessivo si ottiene come **somma degli errori assoluti** o come **somma degli errori relativi** di ciascun componente della formula.  
In entrambi i casi — diretti o indiretti — ciò che viene effettivamente espresso è la **qualità della misura**, cioè la sua **riproducibilità**.
#### Differenza tra errore e incertezza
Per comprendere la qualità di una misura, è necessario distinguere tra **errore** e **incertezza**.
Immaginiamo di effettuare una misurazione con un dispositivo che restituisce un valore indicato da un **pallino verde**: questo rappresenta il **valore misurato**. Il **valore vero** invece è il valore reale della grandezza, che però **non è mai conosciuto con certezza**, poiché rappresenta un valore ideale.
L’**errore** è quindi la differenza tra il valore misurato e il valore vero: $$E = X_{\text{misurato}} - X_{\text{vero}}$$Tuttavia, poiché il valore vero non è noto, l’errore effettivo non può essere calcolato direttamente.  
Per questo motivo si introduce il concetto di **incertezza**, che rappresenta la **variabilità** o **dispersione** dei valori misurati attorno a un valore medio.
Ad esempio, nella misurazione della **pressione arteriosa**, si effettuano più letture (solitamente tre), e il valore riportato sarà la **media** delle misurazioni, accompagnata dall’intervallo di **incertezza**.  
Un **errore minore** implica una **maggiore accuratezza** della misura e, di conseguenza, un intervallo di incertezza più ristretto.  
Quindi, tanto più piccolo è l’intervallo di valori possibili, tanto più **affidabile** sarà la misurazione.
#### Incertezza come grandezza statistica
L’incertezza è una grandezza di natura **statistica e probabilistica**, poiché esprime la **probabilità** che una misura sia vicina al valore vero. Essa segue una **distribuzione di probabilità**: più stretta è la distribuzione, maggiore è la precisione dello strumento.
L’errore, quindi, può essere considerato come **la causa** dell’incertezza, poiché rappresenta la discrepanza tra il valore reale e quello misurato.  
Mentre l’incertezza può essere stimata e limitata, **l’errore non può mai essere completamente eliminato**, ma solo **ridotto** attraverso procedure di controllo e calibrazione.
#### Tipologie di errore
Gli errori possono essere classificati in base alla loro origine e natura:
1. **Errori accidentali o casuali**
2. **Errori sistematici**
3. **Errori dovuti all’operatore, allo strumento o alle condizioni ambientali**
##### Errori accidentali
Gli **errori accidentali** (o casuali) derivano da fattori non controllabili che influenzano in modo imprevedibile la misurazione.  
Essi possono dipendere:
- dall’**inesperienza o incapacità dell’operatore**,
- dalla **tipologia dello strumento**,
- oppure da una **inadeguatezza dello strumento** rispetto al tipo di misura da eseguire.

Un esempio tipico è l’**errore di parallasse**, che si verifica quando l’operatore osserva la scala di misura con un’inclinazione diversa, ottenendo valori alterati.
Nel contesto medico, un errore di parallasse può manifestarsi, ad esempio, durante la **risonanza magnetica (RM)**.  
Nel caso di misurazioni manuali del **volume ventricolare cerebrale**, la precisione dipende dalla capacità del tecnico di tracciare correttamente i margini del ventricolo.  
Se l’operatore applica il segmento di misura in modo errato, può ottenere un valore alterato del volume ventricolare, falsando potenzialmente l’interpretazione clinica.  
Questo tipo di errore, accidentale e dovuto alla variabilità umana, può compromettere la validità del risultato diagnostico.
##### Errori di isteresi
Un’altra forma di errore è l’**errore di isteresi**, che si manifesta quando i valori di uscita dello strumento **differiscono** per ingressi crescenti o decrescenti della stessa grandezza fisica.  
In altre parole, lo strumento fornisce valori diversi a seconda della direzione di variazione del segnale in ingresso.
Questo fenomeno può essere dovuto a **condizioni al contorno** che modificano la risposta dello strumento, come:
- variazioni di **temperatura**,
- **campi elettromagnetici** esterni,
- o **condizioni ambientali** differenti.

Ad esempio, nella misura dello **sforzo muscolare** di un lavoratore, se la registrazione avviene all’interno di una **serra**, la **temperatura elevata** può alterare la risposta del dispositivo rispetto a una misura effettuata all’aperto.  
La temperatura, quindi, costituisce una **condizione al contorno** che deve essere controllata, poiché può introdurre errori sistematici nella registrazione dei dati.
##### Relazione tra errore e qualità della misura
In conclusione, l’**errore** rappresenta la **causa** dell’incertezza, mentre l’**incertezza** è la **conseguenza** dell’errore.  
Una misura di qualità è quella che presenta un’incertezza ridotta e un errore limitato, ottenuti tramite strumenti calibrati, operatori formati e condizioni di misura controllate.  
La consapevolezza e la gestione di questi fattori sono fondamentali nelle **scienze tecniche mediche**, dove la **precisione diagnostica** dipende strettamente dalla **qualità delle misurazioni** effettuate.
#### Tipologie di errore nella misurazione
Nel processo di misurazione, gli errori possono essere classificati in due categorie principali: **errori aleatori (o casuali)** ed **errori sistematici**.  
Gli **errori aleatori** si verificano in modo **stocastico**, cioè casuale e imprevedibile. Sono generati da fattori non controllabili che variano nel tempo o nelle condizioni di misura, e non seguono un andamento regolare.
Gli **errori sistematici**, invece, si ripetono **sempre nello stesso modo**. Essi sono generalmente **più facili da individuare e correggere**, poiché si presentano con **un andamento costante** o con un **offset fisso** sul dispositivo di misura. In altre parole, la deviazione introdotta dallo strumento è sempre nello stesso senso (positiva o negativa).
#### Errori sistematici e loro correzione
Un tipico errore sistematico è l’**errore di deriva**, che si manifesta quando la curva di risposta dello strumento (ad esempio, la curva di calibrazione o “bisettrice”) risulta **traslata** verso valori positivi o negativi rispetto al riferimento.  
In questo caso, è sufficiente **ricalibrare** o **resettare** il dispositivo per riportarlo alle condizioni ottimali di misura.
Un altro esempio di errore sistematico si verifica quando lo strumento perde la **linearità**: a un singolo valore di ingresso possono corrispondere **più valori di uscita**. Anche questo tipo di errore può essere corretto inviando il dispositivo al costruttore per una **revisione interna**.
Tali errori possono derivare anche da **condizioni ambientali variabili**, come la **temperatura**, l’**umidità** o la **presenza di campi elettromagnetici**.  
Ad esempio, se si misura lo sforzo muscolare di un lavoratore all’interno di una **serra**, la **temperatura elevata** può alterare i risultati, analogamente a come una variazione termica può modificare l’oscillazione di un pendolo.  
Conoscendo però la causa dell’errore, è possibile **minimizzarlo o correggerlo** applicando un **segnale opposto e di uguale intensità** che compensi la perturbazione, secondo il principio della **retroazione negativa**.
Se indichiamo il segnale misurato come $S_{m}$ e la perturbazione come $S_{p}$, allora la correzione può essere espressa come: $$S_{c} = S_{m} - S_{p}$$Dove $S_{c}$ rappresenta il segnale corretto.
##### Effetto degli errori su accuratezza e precisione
Sia gli errori **accidentali** sia quelli **sistematici** influenzano la **qualità complessiva** della misurazione, ma in modi differenti:
- Gli **errori sistematici** agiscono sull’**accuratezza**, cioè sulla capacità della misura di avvicinarsi al valore vero.
- Gli **errori aleatori** influenzano la **precisione**, ovvero la **ripetibilità** dei risultati nelle stesse condizioni sperimentali.

Poiché gli errori sistematici si manifestano in maniera regolare, essi sono **più facilmente correggibili**, mentre quelli casuali, per la loro natura imprevedibile, possono solo essere **ridotti** attraverso un numero elevato di misurazioni e l’uso di medie statistiche.
##### Importanza della conoscenza della grandezza misurata
La qualità della misurazione dipende anche dalla **conoscenza preliminare** della **natura** e dell’**intensità** della grandezza da rilevare.  
Ad esempio, se si registra un **segnale muscolare**, è noto che la sua intensità tipica è dell’ordine dei **millivolt (mV)**.  
Se il sistema registra improvvisamente un segnale di **ordine dei volt (V)**, è evidente che esiste un **errore di misura** o un **malfunzionamento strumentale**.
La conoscenza dell’ordine di grandezza atteso è quindi essenziale per **riconoscere anomalie** e garantire la **coerenza** dei dati acquisiti.
##### Campionamento spaziale e temporale
Un altro aspetto fondamentale nella misurazione in ambito clinico è la **frequenza di campionamento**, cioè la frequenza con cui vengono registrati i dati nel tempo e nello spazio.  
Non è infatti sufficiente registrare un singolo valore, ma è necessario acquisire **una sequenza di misure** con un’adeguata **frequenza temporale**, in modo da poter **ricostruire fedelmente l’andamento del segnale** fisiologico (ad esempio, la contrazione muscolare o la pressione arteriosa).
Una frequenza di campionamento troppo bassa può portare a una **sottostima** o **distorsione** del segnale reale. Questo concetto è alla base della **teoria del campionamento**, secondo cui la frequenza di acquisizione deve essere **almeno doppia** rispetto alla frequenza massima del segnale da misurare, come espresso dal **teorema di Nyquist**.
##### Esempio illustrativo del campionamento
Per comprendere l’importanza di un corretto campionamento, immaginiamo di dover registrare un fenomeno periodico, come un **terremoto** in un determinato distretto geografico.  
Se i punti di misura (campioni) sono troppo **distanti tra loro**, i dati ottenuti risulteranno **incompleti**: la curva interpolata tra i punti misurati (rappresentata, ad esempio, in rosso) apparirà **più bassa** rispetto alla curva reale del fenomeno (in verde).  
Ciò implica che alcuni **valori intermedi importanti** non vengono registrati, compromettendo la corretta rappresentazione dell’evento.
Lo stesso principio si applica alle misurazioni **biomediche**: una frequenza di acquisizione inadeguata può portare a perdere informazioni fondamentali sul segnale fisiologico del paziente, rendendo la diagnosi meno affidabile.
#### Valutazione del sistema di misura
Un parametro fondamentale nella progettazione e nella valutazione della risposta di un sistema di misura è rappresentato dalla **qualità complessiva del dispositivo**. È essenziale, infatti, verificare che il sistema utilizzato rispetti adeguati livelli di **accuratezza**, **sensibilità** e **soglia di rilevazione**, oltre a tutte le altre proprietà metrologiche descritte in precedenza.
Le **caratteristiche metrologiche** di un dispositivo (come la linearità, la ripetibilità e la stabilità) devono essere conformi ai requisiti richiesti per il tipo di misurazione che si intende effettuare. Un sistema non adeguatamente calibrato o privo delle necessarie specifiche può compromettere la qualità dei risultati.
#### Ruolo dell'operatore e fattori di influenza
Oltre alle proprietà del dispositivo, la **competenza dell’operatore** gioca un ruolo determinante. L’abilità e l’esperienza di chi effettua la misura influenzano in modo diretto la precisione e l’affidabilità del dato raccolto.
Se l’operatore non è adeguatamente formato o commette errori procedurali, tali **fattori accidentali** possono introdurre deviazioni significative nella misura. Per questo motivo è importante che i professionisti conoscano bene i limiti del sistema e le corrette modalità d’uso.
#### Esempio: misurazione della saturazione di ossigeno
Un esempio emblematico è quello del **pulsossimetro**, dispositivo che misura la **saturazione di ossigeno nel sangue (SpO₂)**.
L’operatore conosce il **fenomeno fisico** alla base della misurazione: il dispositivo utilizza un sistema ottico con sorgenti luminose (LED) e sensori fotosensibili che rilevano la quantità di luce assorbita dall’emoglobina ossigenata e ridotta.
Il range fisiologico di saturazione si estende, in condizioni normali, tra il **95% e il 100%**.  
Se lo strumento fornisce valori anomali in un soggetto sano, è probabile che si sia verificato un **errore sistematico** o un **errore di posizionamento del sensore**.
#### Influenza della tecnologia e dei componenti
La **qualità della misura** dipende non solo dal principio fisico, ma anche da diversi elementi tecnologici che compongono il sistema:
- **Sensore ottico:** la qualità e la stabilità del sensore influenzano la fedeltà della misura;
- **Tipo di LED utilizzato:** differenti lunghezze d’onda possono migliorare o ridurre la sensibilità del sistema;
- **Algoritmo di elaborazione:** il software di interpretazione del segnale gioca un ruolo cruciale nel calcolo della saturazione;
- **Stabilità dell’elettrodo o del trasduttore:** movimenti o contatti instabili possono generare variazioni spurie nel segnale.

La scelta di un dispositivo piuttosto che un altro deve quindi basarsi anche su questi aspetti tecnologici.
#### Influenza dei fattori ambientali
È inoltre indispensabile **limitare i fattori di influenza esterni**, che possono alterare il segnale acquisito. Tra i principali:
- **Luce ambientale intensa**, che può interferire con i sensori ottici;
- **Variazioni di temperatura**, che influenzano la risposta dei materiali e la stabilità elettronica;
- **Umidità e condizioni fisiche locali**, che possono modificare la conduttività o introdurre rumore di fondo.

Un corretto controllo ambientale contribuisce in modo significativo alla **riproducibilità della misura**.
#### Qualità della misura e incertezza
La **qualità di una misura** si esprime attraverso l’analisi della sua **incertezza** e la valutazione degli **errori associati**.
Ogni volta che si effettua una registrazione o una trascrizione di dati, è necessario riportare:
- **L’incertezza di misura**, cioè l’intervallo entro il quale si stima che il valore reale si trovi;
- **L’errore sistematico** e **l’errore casuale**, per distinguere le cause note da quelle stocastiche;
- **La deviazione standard** e **l’intervallo di confidenza**, che quantificano la dispersione dei dati.

In contesti clinici, riportare questi parametri consente di valutare **l’affidabilità diagnostica** dello strumento e di garantire **la tracciabilità metrologica** del risultato.