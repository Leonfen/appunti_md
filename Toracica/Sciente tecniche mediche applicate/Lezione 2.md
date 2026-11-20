# Fondamenti di Data science in medicina
Il corso si fonda sul concetto di **data science**, intesa come disciplina all’intersezione tra:
- **Informatica e programmazione**
- **Machine learning**
- **Statistica**
- **Analisi e interpretazione dei dati clinici**

Il compito dello specialista è quello di integrare queste competenze per affrontare problemi di natura **medico-scientifica** attraverso strumenti quantitativi.
Il legame tra statistica e intelligenza artificiale è cruciale:
- La **statistica** permette di formulare e verificare ipotesi sui dati.
- L’**intelligenza artificiale**, invece, consente di scoprire **relazioni nascoste** e **pattern non lineari** all’interno dei dati clinici, fornendo nuovi spunti interpretativi.

Matematicamente, la relazione tra una variabile target y e i predittori x1, x2, ..., xn​ può essere rappresentata da una funzione (lineare o non lineare): $$y = f(x_1, x_2, ..., x_n) + \varepsilon$$
dove ε rappresenta l’errore o la variabilità non spiegata dal modello.
## Architettura dei sistemi di intelligenza artificiale
Durante le lezioni vengono analizzati i **principali framework di intelligenza artificiale**, strutturati su più livelli:
1. **Strato infrastrutturale**: i dati costituiscono l’elemento fondamentale del sistema.
2. **Strato percettivo**: i dati vengono acquisiti da sensori o inseriti manualmente da tecnici; in questa fase essi vengono **codificati** e **interpretati**.
3. **Strato decisionale**: i dati elaborati vengono utilizzati per formulare **ipotesi diagnostiche** e **decisioni cliniche**.

L’obiettivo è supportare il medico nella formulazione di una diagnosi più accurata e oggettiva, integrando il giudizio clinico con **parametri matematici e statistici**.
## Intelligenza artificiale e medicina di precisione
L’applicazione dell’intelligenza artificiale in medicina rientra nel paradigma della **medicina di precisione**
Questa disciplina mira a:
- Identificare **biomarcatori specifici** per ogni patologia;
- Adattare le strategie terapeutiche al singolo paziente;
- Migliorare **accuratezza**, **sensibilità** e **specificità** diagnostica.

I modelli di IA consentono di generare parametri quantitativi a supporto della decisione clinica. Ad esempio, un algoritmo può stimare la probabilità di una patologia cardiaca sulla base di dati anagrafici, clinici e strumentali.
## Tipologie di dati e applicazioni pratiche
I dati utilizzati nei progetti di intelligenza artificiale in cardiologia possono essere di diversa natura:
- **Dati di imaging** (es. ecocardiogrammi, risonanze magnetiche);
- **Dati strumentali** (es. ECG, Holter, test da sforzo);
- **Dati da dispositivi indossabili (wearable devices)**;
- **Serie temporali (time series)** provenienti da monitoraggi prolungati;
- **Dati clinici e demografici** (anamnesi, esami di laboratorio, età, sesso, ecc.).

L’obiettivo finale è integrare queste informazioni per costruire un **algoritmo completo di intelligenza artificiale**, capace di assistere il medico nella diagnosi e nel monitoraggio dei pazienti cardiologici.
### Analisi esplorativa dei dati in ambito cardiologico
Il primo passo fondamentale nello studio dei dati clinici in cardiologia è rappresentato dall’**analisi esplorativa dei dati (EDA, Exploratory Data Analysis)**. Quando si lavora con un **dataset clinico**, esso è generalmente costituito da un insieme di **pazienti** (righe) e da una serie di **variabili o colonne** (feature) che descrivono caratteristiche cliniche, fisiologiche o demografiche di ciascun soggetto.
L’obiettivo iniziale è comprendere se e in quale misura il dataset contenga informazioni utili per l’analisi diagnostica o predittiva. Ciò si realizza attraverso un’indagine esplorativa che consente di valutare la **qualità, la distribuzione e la coerenza dei dati** raccolti.
### Scopi e metodologia dell'analisi esplorativa
L’analisi esplorativa non ha lo scopo di confermare ipotesi, ma di **esplorare** le caratteristiche dei dati e di individuare eventuali **anomalie, outlier o pattern ricorrenti**.  
Questa fase può essere condotta mediante:
- **Tecniche statistiche descrittive**, come calcolo di medie, varianze e deviazioni standard;
- **Rappresentazioni grafiche**, come istogrammi, boxplot e scatterplot;
- **Metodi computazionali**, come l’analisi automatizzata delle distribuzioni.

Un aspetto fondamentale è la valutazione della **distribuzione dei dati**. Se una variabile segue una **distribuzione normale**, si potranno applicare test parametrici; al contrario, se la distribuzione è asimmetrica o distorta (_skewed_), occorrerà utilizzare metodi non parametrici.
#### Identificazione di outlier e dati mancanti
Uno dei principali obiettivi dell’analisi esplorativa è l’individuazione di:
- **Outlier**, ossia valori che si discostano in modo significativo dalla media del campione;
- **Dati mancanti (missing data)**, che possono compromettere l’affidabilità del modello.

Un **outlier** è definito come un dato $x_{i}$ tale che: $$|x_{i} - \bar{x}| > k\cdot s$$Dove $\bar{x}$ è la media e $s$ è la deviazione standard del campione, mentre k è una costante di soglia (generalmente compresa tra 2 e 3).
I **dati mancanti**, invece, sono valori non registrati o registrati in modo errato (ad esempio, valori nulli o uguali a zero senza significato clinico). In presenza di numerosi dati mancanti, la variabile corrispondente può essere esclusa dall’analisi, oppure i valori assenti possono essere **imputati** con metodi statistici (media, mediana o modelli di regressione).
#### Riduzione della dimensionalità
Nei dataset clinici di grandi dimensioni, come quelli cardiologici, è frequente la presenza di **molte variabili (feature)** rispetto al numero di pazienti. Ad esempio, si possono avere 2000 variabili per soli 100 pazienti.
In questi casi, il modello rischia di incorrere in un fenomeno noto come **overfitting** (sovrastima delle prestazioni). Per evitare ciò, è necessario **ridurre la dimensionalità** del dataset, selezionando solo le variabili più significative.
Tra le tecniche utilizzate vi sono:
- **Analisi delle componenti principali (PCA)**;
- **Feature selection basata su correlazioni**
- **Riduzione manuale basata su competenza clinica**.
#### Tipologie di analisi statistica
L’analisi dei dati clinici può essere classificata in tre livelli principali:
1. **Analisi univariata**  
    Si concentra su una singola variabile. Consente di descrivere le caratteristiche di una sola feature attraverso **misure di tendenza centrale** (media, mediana, moda) e **misure di dispersione** (varianza, deviazione standard).  
    Ad esempio: $$\text{Varianza} = \sigma^2 = \frac{1}{n} \sum_{i = 1}^n (x_{i} - \bar{x})^2$$
2. **Analisi bivariata**  
    Esamina la relazione tra due variabili, ad esempio tra **frequenza cardiaca** e **pressione arteriosa**.  
    La **correlazione di Pearson**, indicata con $r$, misura la forza della relazione lineare tra due variabili $$r = \frac{\text{Cov}(X, Y)}{\sigma_{X}\sigma_{Y}}$$Strumenti grafici utili sono **scatterplot** e **line plot**, che mostrano visivamente la relazione tra le variabili.
3. **Analisi multivariata**  
    Valuta simultaneamente le relazioni tra più variabili. Questa tipologia di analisi è fondamentale in cardiologia per identificare **pattern complessi** o **relazioni nascoste** tra parametri fisiologici, dati clinici e outcome diagnostici.  
    Tecniche come la **regressione multipla** o il **clustering** permettono di estrarre informazioni cliniche significative e di costruire modelli predittivi avanzati.
##### Rappresentazione grafica dei dati
Le rappresentazioni grafiche svolgono un ruolo centrale nel processo esplorativo, poiché permettono di **visualizzare fenomeni statistici** difficilmente interpretabili attraverso soli numeri.  
Tra gli strumenti più utilizzati troviamo:
- **Boxplot**, per rappresentare mediane, quartili e outlier;
- **Istogrammi**, per osservare la distribuzione dei dati;
- **Scatterplot**, per esplorare relazioni bivariate;
- **Heatmap**, per rappresentare correlazioni tra molteplici variabili.

Queste rappresentazioni consentono di confrontare agevolmente i risultati numerici e di individuare eventuali anomalie o andamenti sistematici.
## Strumenti software per l'analisi dei dati
Per la realizzazione pratica di queste analisi, è possibile utilizzare ambienti di sviluppo integrati come **Anaconda**, che consente di lavorare con linguaggi come **Python** e librerie scientifiche quali:
- **Pandas** per la gestione dei dati tabellari;
- **NumPy** per il calcolo numerico;
- **Matplotlib** e **Seaborn** per la visualizzazione grafica;
- **Scikit-learn** per l’applicazione di tecniche di machine learning.

Questi strumenti rappresentano una base operativa fondamentale per l’analisi dei dati cardiologici, permettendo di integrare conoscenze cliniche e competenze analitiche.
### Analisi esplorativa dei dati
Per comprendere come viene condotta un’**analisi esplorativa dei dati (EDA)**, consideriamo un esempio pratico tratto da un tutorial online.  
In questo caso, viene presentato un **dataset clinico** nel quale alcune variabili o informazioni risultano mancanti o parzialmente eliminate. Lo scopo dell’esercitazione è comprendere come eseguire un’analisi esplorativa per identificare eventuali problemi nei dati e preparare il dataset per successive analisi statistiche o applicazioni di **intelligenza artificiale** in ambito cardiologico.
L’analisi segue un approccio progressivo: si inizia con la **lettura e la comprensione della struttura del dataset**, per poi passare alla **pulizia, all’individuazione dei valori mancanti e alla valutazione della loro gestione**.
#### Struttura del dataset e prime operazioni
Il dataset clinico è costituito da una serie di **righe** (che rappresentano i pazienti) e di **colonne** (che rappresentano le variabili cliniche, come pressione arteriosa, frequenza cardiaca, indice di massa corporea, livelli di colesterolo, ecc.).  
Le prime operazioni da eseguire sono:
1. **Importare le librerie necessarie**, ad esempio:
    - `pandas` per la gestione dei dati;
    - `numpy` per il calcolo numerico;
    - `matplotlib` e `seaborn` per la visualizzazione grafica.
2. **Caricare il dataset** tramite funzioni di lettura dei file (ad esempio `pd.read_csv()`).
3. **Verificare la struttura del dataset**, utilizzando il comando:  `dataset.shape`; questo restituisce il numero di righe (pazienti) e di colonne (variabili)
4. **Visualizzare le prime righe del dataset** (ad esempio con `dataset.head(15)`) per osservare i dati e identificare eventuali anomalie o valori inconsistenti.
##### Individuazione dei valori mancanti (missing data)
Durante la fase esplorativa è essenziale individuare **valori mancanti (NaN)** o **valori anomali**.  
Un valore mancante rappresenta un’informazione clinica non registrata (ad esempio un parametro non misurato in un determinato paziente).
Per verificare la presenza di valori mancanti si possono utilizzare i seguenti comandi:
```python
dataset.isna()
dataset.isna().sum()
```
Il primo comando restituisce un valore booleano (`True` o `False`) per ogni cella del dataset, mentre il secondo fornisce **il numero totale di valori mancanti per ciascuna colonna**.
Ad esempio, in un dataset con 1200 osservazioni, la colonna “conversion_rate” potrebbe contenere soltanto 1078 valori registrati. Ciò significa che 122 valori sono mancanti, e che la colonna presenta un tasso di completezza inferiore al 100%.
##### Valutazione della percentuale di dati mancanti
Per stabilire se una variabile possa essere mantenuta nel dataset, si valuta la **percentuale di valori mancanti** rispetto al totale dei casi.
La percentuale si calcola con la formula: $$P_{\text{missing}} = \frac{N_{\text{missing}}}{N_{\text{totale}}} \times 100$$Dove:
- $N_{\text{missing}}$: numero di valori mancanti nella variabile
- $N_{\text{totale}}$: numero complessivo di osservazione
###### Criteri di decisione
- Se $P_{\text{missing}} > 50$: la variabile non è rappresentativa, e viene quindi **esclusa dal dataset**
- Se $P_{\text{missing}} \leq 30\%$: si può procedere con con una **imputazione dei valori mancanti** (ossia la loro sostituzione con valori stimati).
###### Gestione dei valori mancanti
La scelta del metodo di sostituzione dipende dalla **distribuzione statistica della variabile**:
1. **Distribuzione normale**  
    Se la variabile segue una distribuzione normale, i valori mancanti possono essere sostituiti con la **media** della variabile: $$x_{\text{missing}} = \bar{x} = \frac{1}{n}\sum_{i = 1}^n x_{i}$$
2. **Distribuzione asimmetrica o distorta**  
    Se la distribuzione non è normale, è preferibile sostituire i valori mancanti con la **mediana**, per evitare che valori estremi influenzino eccessivamente la stima: $$x_{\text{missing}} = \bar{x}$$
3. **Distribuzione categoriale**  
    Se la variabile è qualitativa (ad esempio, sesso o classe di rischio), il valore mancante può essere sostituito con la **moda**, cioè il valore più frequente.
#### Visualizzazione della distribuzione dei dati
Per valutare la distribuzione di una variabile — e quindi decidere il metodo di imputazione più appropriato — si possono utilizzare rappresentazioni grafiche come:
- **Istogrammi**, per visualizzare la forma della distribuzione;
- **Boxplot**, per individuare outlier e asimmetrie;
- **Distribuzioni di densità (Kernel Density Estimation)**, per analizzare la concentrazione dei valori.

Nel caso di una variabile che mostra una distribuzione “schiacciata” o asimmetrica (ad esempio un indice biochimico o un valore di laboratorio), il grafico può evidenziare un picco spostato rispetto alla media.  
Ciò indica che non è appropriato utilizzare la media come valore sostitutivo, ma piuttosto la mediana.
### Applicazione pratiche in cardiologia
In ambito cardiologico, queste tecniche assumono un’importanza clinica concreta.  
Ad esempio, se in un dataset contenente i dati di **200 pazienti cardiopatici**, la variabile relativa all’**indice di massa corporea (BMI)** presenta **180 valori mancanti**, essa non risulterebbe utile all’analisi, in quanto non rappresentativa del campione.  
Al contrario, una variabile con un numero limitato di valori mancanti (ad esempio 20 su 200 pazienti) può essere **corretta** con tecniche di imputazione statistica.
Questa fase è essenziale per garantire la **qualità e l’affidabilità dei dati**, prerequisito fondamentale per la costruzione di modelli predittivi di intelligenza artificiale applicati alla cardiologia, come quelli per la **previsione del rischio coronarico** o la **valutazione della funzione ventricolare**.
#### Rappresentazione e interpolazione dei dati clinici
Nel processo di analisi dei dati cardiologici, un aspetto fondamentale è la **rappresentazione grafica e statistica delle variabili**. Quando una variabile mostra un andamento non perfettamente **gaussiano**, ossia non distribuito simmetricamente attorno alla media, si parla di una **distribuzione schiacciata o asimmetrica**.  
In questi casi, i valori tendono a concentrarsi su un lato della distribuzione, indicando che non segue una forma normale. Questo comportamento si osserva spesso in parametri clinici che non si distribuiscono uniformemente, ad esempio **livelli enzimatici cardiaci** o **valori pressori in pazienti patologici**.
Quando sono presenti valori mancanti, occorre **interpolare** o **sostituire** tali dati in modo appropriato per evitare distorsioni nell’analisi. L’interpolazione rappresenta un mezzo per stimare valori plausibili in base all’andamento complessivo della variabile.
#### Tipologie di grafici per l'analisi cardiologica
L’analisi esplorativa dei dati (EDA) utilizza diversi strumenti grafici per interpretare il comportamento delle variabili cliniche. Tra i principali troviamo:
##### Line plot (grafico a linee)
Il **line plot** è uno strumento particolarmente utile per rappresentare **segnali cardiologici continui nel tempo**, come:
- Elettrocardiogramma (ECG);
- Segnale di pressione arteriosa;
- Variazioni di frequenza cardiaca nel tempo.

Sull’asse delle **X** si dispone generalmente il **tempo** (o i frame di acquisizione), mentre sull’asse delle **Y** si collocano i **valori di concentrazione** o l’ampiezza del segnale.  
Il grafico a linee consente quindi di osservare l’andamento temporale del segnale e di individuare variazioni o anomalie.
##### Box plot (diagramma a scatola)
Il **box plot** rappresenta la distribuzione statistica di una variabile e ne evidenzia i valori caratteristici:
- **Mediana** (valore centrale);
- **Primo e terzo quartile**;
- **Range interquartile (IQR)**;
- **Outlier**, ossia valori anomali esterni ai limiti di normalità.

Nel contesto cardiologico, il box plot può essere impiegato per analizzare variabili come l’**indice di massa corporea (BMI)**, la **pressione sistolica**, o la **frazione di eiezione ventricolare**.  
Ad esempio, in un dataset di 500 pazienti, i valori del BMI che si discostano notevolmente dalla media saranno rappresentati come **punti isolati**: questi outlier possono derivare da **errori di misurazione**, **variazioni fisiologiche** o **condizioni patologiche reali**.
L’obiettivo è comprendere se l’outlier rappresenta un errore o un segnale clinico significativo. In ambito cardiologico, tale distinzione è cruciale, poiché valori apparentemente anomali possono in realtà riflettere uno stato patologico, come l’obesità severa o una cardiomiopatia.
#### Valutazione e trattamento degli outlier
Per decidere come trattare un outlier, si valuta la **coerenza clinica** del dato
- Se il valore rientra in un **range fisiologico**, può essere mantenuto.
- Se, invece, rappresenta un **errore di misura o di trascrizione**, va eliminato o corretto.

La conoscenza medica e il contesto clinico del paziente guidano questa decisione: ad esempio, una frequenza cardiaca di 180 bpm può essere anomala in un soggetto a riposo, ma fisiologica in un atleta durante sforzo.
#### Count plot e analisi delle variabili categoriali
Per le **variabili categoriali**, come il **genere**, la **classe di rischio**, o la **tipologia di trattamento**, si utilizza il **count plot**, un grafico che mostra la frequenza di ciascuna categoria.  
Sull’asse delle **X** vengono rappresentate le categorie (ad esempio “maschio” e “femmina”), mentre sull’asse delle **Y** si riporta il **conteggio dei casi** o la **proporzione percentuale**.
Questo tipo di rappresentazione permette di confrontare rapidamente le frequenze e individuare squilibri nella distribuzione delle categorie — ad esempio, una prevalenza maggiore di pazienti maschi con sindrome coronarica rispetto alle donne.
#### Gestione dei valori mancanti: approcci statistici
Quando una colonna contiene **valori mancanti**, è necessario sostituirli con stime appropriate, evitando di compromettere la rappresentatività statistica della variabile.
Se, ad esempio, nella colonna contenente i valori della **concentrazione plasmatica di un enzima cardiaco** sono presenti 180 valori mancanti, occorre prima analizzarne la **distribuzione**:
- Se la distribuzione è **asimmetrica verso destra**, si utilizza la **mediana** come valore sostitutivo.
- Se la distribuzione è **normale (gaussiana)**, si utilizza la **media**
- Se la variabile è **categoriale**, i valori mancanti vengono sostituiti con la **moda**, ovvero il valore più frequentemente osservato.

La scelta del metodo dipende quindi sia dal **tipo di variabile** sia dalla **distribuzione dei dati**.
##### Significato clinico della correzione dei dati
Nel contesto delle **scienze tecniche mediche applicate alla cardiologia**, la corretta gestione dei dati mancanti e degli outlier è essenziale per garantire:
- **Affidabilità dei modelli predittivi** (ad esempio, algoritmi per la stima del rischio cardiovascolare);
- **Correttezza delle analisi statistiche**;
- **Riproducibilità dei risultati clinici**.

Un dataset ben strutturato e depurato da errori permette di migliorare l’accuratezza delle analisi di correlazione tra parametri fisiologici e condizioni patologiche, come lo sviluppo di **insufficienza cardiaca** o **aritmie**.
#### Gestione dei valori anomali e mancanti nei dati cardiologici
Nel processo di analisi dei dati clinici cardiologici, è fondamentale individuare e gestire correttamente i **valori mancanti** o **anomali (outlier)**, poiché la loro presenza può compromettere l’affidabilità dell’interpretazione statistica e dei modelli predittivi.  
Può capitare che i valori mancanti non siano rappresentati come “NaN” (Not a Number), ma come simboli o caratteri, ad esempio **“?”** o **“-”**. In questi casi, è necessario individuare tali elementi e contarne la frequenza, così da poter decidere se sostituirli con valori stimati o eliminarli.
Il conteggio dei simboli anomali permette di valutare la consistenza del problema e di scegliere il metodo più adeguato di **trattamento dei dati**:
- Se i valori mancanti o non numerici sono pochi, possono essere **sostituiti (imputati)**.
- Se rappresentano una parte significativa del dataset, è preferibile **escludere la variabile** dall’analisi.
##### Identificazione e interpretazione degli outlier
Gli **outlier** sono valori che si discostano in modo significativo dalla tendenza centrale del campione.  
Nel contesto cardiologico, un outlier può corrispondere a un valore anomalo della **frequenza cardiaca**, della **pressione arteriosa** o della **frazione di eiezione**. Tuttavia, non sempre un valore fuori scala rappresenta un errore: in alcuni casi, può indicare una **condizione patologica reale**.
###### Visualizzazione tramite Box Plot
Gli outlier vengono generalmente identificati e visualizzati attraverso il **box plot**.  
Questo grafico è composto da:
- una **linea centrale**, che rappresenta la **mediana** del campione;
- un **primo quartile (Q1)** e un **terzo quartile (Q3)**, che delimitano rispettivamente il 25° e il 75° percentile dei dati;
- due **limiti (inferiore e superiore)**, calcolati secondo le formule: $$\begin{gather} \text{Limite inferiore = Q1 - 1.5 } \times \text{ IQR} \\ \text{Limite superiore = Q3 + 1.5 } \times \text{ IQR} \end{gather}$$
Dove: $$IQR = Q_{3} - Q_{1}$$è l’intervallo interquartile, ossia la distanza tra i due quartili principali.
I punti che si trovano **al di fuori di questi limiti** sono considerati **outlier**.  
Ad esempio, in un dataset con valori di **troponina cardiaca** o **colesterolemia**, un gruppo di punti che si trova al di sopra del limite superiore potrebbe indicare soggetti con danno miocardico acuto o ipercolesterolemia significativa.
###### Trattamento degli outlier
Una volta identificati gli outlier, si deve decidere se **mantenerli o eliminarli**.  
La scelta dipende dal contesto clinico:
- Se gli outlier derivano da **errori di misura o inserimento**, vanno eliminati.
- Se rappresentano **casi clinici reali** (ad esempio pazienti con aritmie o infarto), vanno mantenuti.

Per eliminarli, si possono applicare dei **filtri numerici** che selezionano solo i valori compresi tra i limiti inferiori e superiori.  
Dopo la rimozione, è utile rieseguire il box plot: se il processo è corretto, il nuovo grafico mostrerà una distribuzione più compatta, priva di punti anomali.
#### Analisi bivariata: relazione tra due variabili cliniche
L’**analisi bivariata** permette di studiare la relazione tra due variabili e di comprendere in che modo una possa influenzare o variare in funzione dell’altra.  
Nel campo cardiologico, può essere utilizzata, ad esempio, per analizzare:
- la relazione tra **livello di attività fisica** e **frequenza cardiaca**;
- oppure tra **pressione arteriosa** e **indice di massa corporea (BMI)**.

Una delle tecniche più utilizzate è lo **studio della correlazione** tra due variabili.
##### Coefficiente di correlazione di Pearson
Il **coefficiente di correlazione di Pearson** (spesso confuso con altri indici come quello di _Wilson_, ma più correttamente indicato come Pearson) misura l’intensità e la direzione del legame lineare tra due variabili quantitative.
La formula è: $$r = \frac{\sum (x_{i} - \bar{x}) (y_{i} - \bar{y})}{\sqrt{ \sum (x_{i} - \bar{x})^2 \sum (y_{i} - \bar{y})^2 }}$$Dove:
- $x_{i}$  e $y_{i}$ sono i valori delle due variabili
- $\bar{x}$ e $\bar{y}$ rappresentano le rispettive medie.

Il coefficiente $r$ varia fra -1 e +1: 
- $r \approx +1$: forte correlazione positiva (ad esempio, aumento del BMI associato ad aumento della pressione);
- $r \approx - 1$: forte correlazione negativa (ad esempio, maggiore attività fisica associata a minore frequenza cardiaca a riposo);
- $r \approx 0$: assenza di correlazione lineare

È importante sottolineare che **correlazione non implica causalità**: due variabili possono essere associate senza che una causi direttamente l’altra.
###### Rappresentazione grafica delle correlazioni
Le correlazioni possono essere rappresentate tramite **matrici di correlazione** o **heatmap**, nelle quali i colori (dal rosso al blu) indicano la forza e la direzione del legame tra le variabili.  
Ad esempio, in un dataset cardiologico si può visualizzare una correlazione positiva (in rosso) tra colesterolo LDL e pressione arteriosa, o una correlazione negativa (in blu) tra attività fisica e glicemia.
Quando le variabili sono numerose, la matrice di correlazione consente di individuare **pattern multidimensionali** che possono avere significato clinico, come cluster di parametri che si muovono insieme in presenza di sindromi metaboliche o cardiovascolari.
#### Analisi con variabili categoriali
Nel caso di **variabili categoriali** (ad esempio, “fumatore/non fumatore”, “maschio/femmina”, “classe di rischio cardiaco”), l’analisi bivariata può essere condotta tramite **serie di box plot comparativi** o test statistici non parametrici.  
Questi strumenti consentono di confrontare la distribuzione di una variabile quantitativa (ad esempio la pressione sistolica) tra diverse categorie.
È importante che le variabili categoriali siano **codificate correttamente** (ad esempio, con valori numerici o booleani) per poter essere incluse nei modelli di analisi e nelle correlazioni.
##### Codifica delle variabili categoriali nei dati clinici e cardiologici
All’interno dei dataset clinici, specialmente in ambito cardiologico, sono spesso presenti **variabili descrittive** che rappresentano informazioni di tipo **categorico**, come il **sesso** del paziente (maschio o femmina), la presenza o meno di **fumo**, o il tipo di **regime alimentare**.
Quando si desidera utilizzare queste variabili nei modelli di analisi o predizione, è necessario **convertirle in formato numerico**, poiché molti algoritmi di apprendimento automatico non sono in grado di elaborare direttamente dati testuali o categoriali.
Ad esempio, la variabile _“sesso”_ può essere mappata nel modo seguente:
- “Maschio” → 0
- “Femmina” → 1

Questa **codifica numerica** (detta _encoding_) permette di trattare le variabili categoriali come input quantitativi, facilitando la loro elaborazione nei modelli di classificazione, regressione o previsione del rischio cardiovascolare.
#### Suddivisione del dataset: training e test set
Una fase fondamentale dell’**analisi esplorativa dei dati** e della **costruzione di modelli predittivi** in cardiologia consiste nel **suddividere il dataset** in due o più parti, con lo scopo di valutare in modo oggettivo le prestazioni del modello.
Quando si dispone di un dataset di grandi dimensioni, la suddivisione classica prevede tre sottoinsiemi:
- **Training set**: utilizzato per l’addestramento del modello.
- **Validation set**: impiegato per ottimizzare i parametri del modello.
- **Test set**: utilizzato per la valutazione finale delle prestazioni.

Nel caso in cui il dataset sia di dimensioni ridotte – situazione comune in molti studi cardiologici clinici – si preferisce una suddivisione più semplice, generalmente in **due subset**:
- **70%** dei dati nel _training set_
- **30%** dei dati nel _test set_

Formalmente, se indichiamo con $X$ l'insieme delle variabili indipendenti (le feature cliniche) e con $y$ la variabile dipendente (ad esempio, la presenza o assenza di una patologia cardiovascolare), la suddivisione può essere rappresentata come: $$(X_{\text{train}}, X_{\text{test}}, y_{\text{train}}, y_{\text{test}}) = \text{train\_test\_split}(X, y, \text{test\_size} = 0.3)$$
Questa operazione assicura che il modello venga addestrato su un sottoinsieme dei dati e testato su dati mai visti prima, garantendo una stima più realistica della sua capacità di generalizzazione.
##### Stratificazione dei dati: bilanciare le classi cliniche
Durante la suddivisione, è essenziale **mantenere la proporzione tra le classi cliniche**, ad esempio tra pazienti sani e pazienti cardiopatici.  
Questo processo è chiamato **stratificazione** (_stratified splitting_).
Se, per esempio, in un dataset sono presenti 30 pazienti con malattia cardiovascolare e 70 soggetti sani, lo stesso rapporto (30/70) deve essere mantenuto sia nel training set che nel test set.  
Questo garantisce che il modello non venga addestrato o valutato su un campione distorto, riducendo il rischio di bias diagnostico.
#### Standardizzazione e normalizzazione dei dati clinici
Prima di eseguire qualsiasi analisi o costruzione di modello predittivo, è necessario **uniformare le scale delle variabili** mediante due processi distinti ma complementari: **standardizzazione** e **normalizzazione**.
##### Standardizzazione
La **standardizzazione** trasforma ogni variabile in funzione della propria media e deviazione standard, secondo la formula: $$z = \frac{x - \mu}{\sigma}$$Dove:
- $x$ è il valore originale della variabile.
- $\mu$ è la media della variabile
- $\sigma$ è la definizione standard

In questo modo, ogni variabile viene centrata intorno allo zero e riscalata in unità di deviazione standard.  
I valori risultanti possono essere positivi o negativi, indicando quanto ciascun dato si discosta dalla media.  
Questa tecnica è particolarmente utile in cardiologia per confrontare misure cliniche espresse in scale diverse, come pressione arteriosa, colesterolo e glicemia.
##### Normalizzazione
La **normalizzazione** ha invece l’obiettivo di ridimensionare tutti i valori di una variabile in un intervallo compreso tra **0** e **1**, secondo la formula: $$x' = \frac{x - x_{min}}{x_{\text{max}} - x_{min}}$$
Questo approccio è utile quando si lavora con algoritmi sensibili all’ampiezza dei valori numerici, come le reti neurali o le regressioni logistiche utilizzate per stimare la probabilità di eventi cardiovascolari (ad esempio, infarto o ictus).
#### Descrizione del dataset cardiologico
Il dataset di riferimento riguarda l’analisi dei **fattori di rischio comportamentali** in relazione alla **sopravvivenza** in pazienti affetti da **malattie cardiovascolari**.
##### Variabili del dataset
1. **Variabile target (dipendente)**
	- Indica la **sopravvivenza** o il **decesso** del paziente.
	- È una variabile binaria: 0 se il paziente è sopravvissuto, 1 se deceduto
2. **Variabili cliniche principali** 
    - Indice di massa corporea (**BMI**)
    - Presenza di **ictus (stroke)**
    - **Diabete mellito**
    - **Ipertensione arteriosa**
    - **Colesterolo totale e HDL/LDL**
3. **Variabili sullo stile di vita**
    - **Fumo di sigaretta**
    - **Abitudini alimentari** (ad esempio dieta vegetariana o consumo di carne)
    - **Attività fisica regolare**
4. **Accesso ai servizi sanitari**
    - Possesso di **assicurazione sanitaria**
    - Frequenza dei **controlli medici periodici**
5. **Stato di salute percepito**
    - Valutazione soggettiva della propria salute (“ottima”, “buona”, “scarsa”)
    - Numero di giorni nell’ultimo mese in cui il paziente ha percepito uno stato di salute **fisica o mentale cattiva**
6. **Variabili demografiche**
    - **Età**
    - **Gruppo etnico**
    - **Condizioni socio-economiche**

Queste informazioni permettono di studiare la relazione tra **fattori comportamentali, clinici e demografici** e il rischio di sviluppare o non sopravvivere a una patologia cardiovascolare.
##### Applicazioni didattiche e analisi esplorative
Il dataset descritto fa parte di una serie di **dataset pubblici utilizzati nelle competizioni accademiche e di ricerca**, con l’obiettivo di valutare la capacità dei modelli predittivi di identificare i principali **determinanti di rischio cardiovascolare**.
Nel contesto delle **scienze tecniche mediche applicate alla cardiologia**, tali analisi esplorative permettono di:
- valutare la **distribuzione** e la **variabilità** delle variabili cliniche;
- identificare la presenza di **outlier** o anomalie diagnostiche;
- stimare le **correlazioni** tra stile di vita, parametri fisiologici e outcome clinico;
- costruire **modelli predittivi di rischio** che possano supportare le decisioni cliniche personalizzate.
##### Importazione e esplorazione iniziale del dataset
La prima fase consiste nell’**importazione delle librerie principali** necessarie all’analisi (ad esempio _pandas_, _numpy_, _matplotlib_, _seaborn_) e nella **lettura del dataset clinico**.
Durante la fase di esplorazione preliminare, si procede con la visualizzazione della struttura dei dati.  
Il dataset considerato è costituito da **22 colonne** e **253 righe**, che rappresentano rispettivamente le variabili cliniche e i soggetti campionati.
Successivamente, viene eseguito un controllo tramite il comando `.info()` per verificare la presenza di **valori nulli (missing values)**.  
Nel caso specifico, non risultano variabili contenenti valori mancanti, condizione confermata anche dalla somma dei valori nulli, la quale restituisce una serie di zeri.
##### Analisi descrittiva e statistica iniziale
Per una prima analisi esplorativa, è utile ricorrere al comando `.describe()`, che restituisce per ogni variabile:
- la **media** (μ),
- la **deviazione standard** (σ),
- il **valore minimo** ($⁡x_{\min}$​),
- i **percentili** (25°, 50° e 75°).

Queste informazioni sono fondamentali nella **descrizione dei dati clinici**: nei lavori scientifici in ambito cardiologico, le tabelle descrittive riportano sempre la media, la deviazione standard e il numero di soggetti in ciascun gruppo di studio (pazienti con patologia vs controlli sani).  
Tali parametri sono indispensabili per eseguire successivamente **analisi statistiche comparative** e test di significatività tra gruppi (ad esempio _t-test_ o _Mann-Whitney U test_).
##### Analisi della distribuzione del BMI (indice di massa corporea)
Una delle prime variabili analizzate è l’**Indice di Massa Corporea (BMI)**, un importante parametro di rischio cardiovascolare.  
Attraverso la funzione di visualizzazione (ad esempio `sns.histplot()`), si osserva che la distribuzione del BMI non segue una **distribuzione perfettamente normale**, ma tende a essere **leggermente asimmetrica**, con una concentrazione di valori intorno a 30.
Questo andamento indica una prevalenza di soggetti in **condizione di sovrappeso o obesità**, fattori strettamente associati all’aumento del rischio di ipertensione, aterosclerosi e infarto del miocardio.
##### Identificazione degli outlier cardiometabolici
L’analisi del BMI è stata approfondita tramite la costruzione di un **box plot**, utile per individuare la presenza di **outlier** (valori anomali).  
I punti esterni alle linee dei quartili (25° e 75° percentile) indicano valori che si discostano significativamente dalla distribuzione centrale dei dati.
Il box plot mostra una **notevole concentrazione di outlier**, suggerendo la presenza di soggetti con valori di BMI estremamente elevati.  
Per il momento, tali valori vengono mantenuti nel dataset, in quanto possono rappresentare casi clinici reali e di interesse medico (ad esempio, pazienti con obesità grave o sindromi metaboliche).
##### Analisi della completezza dei dati
Un ulteriore controllo può essere eseguito mediante una **heatmap** di _seaborn_ (`sns.heatmap()`), che evidenzia la presenza di eventuali **valori nulli** nel dataset.  
Nel caso in esame, la mappa mostra una completa assenza di dati mancanti, confermando l’integrità del dataset clinico utilizzato per l’analisi.
##### Analisi multivariata tra variabili cliniche
La successiva fase analitica riguarda lo studio delle **correlazioni multivariate** tra le diverse feature del dataset, tramite la **matrice di correlazione di Pearson**.
Una **correlazione positiva elevata** (r>0.5) indica una relazione diretta tra le due variabili, mentre un valore negativo indica una relazione inversa.
##### Interpretazione delle correlazioni osservate
Dalla matrice di correlazione emerge che la **massima correlazione** osservata è pari a r=0.52, e si verifica tra le variabili **“PhysHlth”** e **“GenHlth”**
- _PhysHlth_: numero di giorni in cui il soggetto ha percepito una cattiva salute fisica nell’ultimo mese;
- _GenHlth_: stato generale di salute percepito.

Questa relazione è intuitivamente coerente: i pazienti che dichiarano un maggior numero di giorni di cattiva salute fisica tendono a percepire anche una peggiore condizione generale di salute.  
La correlazione conferma dunque la coerenza interna del dataset e la significatività clinica delle variabili.
##### Implicazioni per la modellizzazione: feature selection
Dal punto di vista dell’**analisi predittiva**, una correlazione elevata tra due feature può indicare **ridondanza informativa**.  
In un modello di classificazione (ad esempio per distinguere soggetti sani e cardiopatici), l’inclusione di entrambe le variabili _PhysHlth_ e _GenHlth_ potrebbe generare un **overfitting**, poiché entrambe rappresentano lo stesso concetto fisiologico di benessere percepito.
In questi casi, è opportuno applicare una procedura di **feature selection**, ovvero la scelta mirata delle variabili più significative per il modello.  
L’obiettivo è **mantenere le informazioni clinicamente rilevanti**, evitando duplicazioni che possano compromettere la generalizzabilità del modello.
Un’analogia utile può essere fatta con due variabili altamente correlate come **altezza** e **peso**: entrambe sono correlate tra loro e con l’indice di massa corporea, ma per costruire un modello efficace è spesso sufficiente includerne una sola.
#### Preparazione del dataset clinico
Nella fase iniziale dell’analisi dei dati clinici cardiologici, può essere necessario **eliminare alcune variabili** dal dataset quando queste non risultano rilevanti o presentano ridondanze informative.  
Ad esempio, se la variabile relativa al livello di istruzione (_Education_) risulta già implicitamente rappresentata da altre variabili socio-demografiche, è possibile rimuoverla con un apposito comando di eliminazione.  
Il dataset così ottenuto risulterà privo della colonna selezionata, consentendo un’analisi più focalizzata sulle variabili cliniche di interesse.
##### Codifica delle variabili categoriali
In ambito clinico, numerose variabili presentano una **natura categorica**, come il **sesso**, la **presenza di diabete**, di **ipertensione**, o di **eventi ischemici pregressi** (ad esempio _stroke_).  
Poiché molti algoritmi di analisi statistica o di machine learning non possono elaborare direttamente dati non numerici, è necessario **mappare tali categorie in valori numerici**.
Questo processo consente di rendere i dati **compatibili con i modelli computazionali** e di effettuare analisi quantitative sulle relazioni tra fattori di rischio e patologie cardiovascolari.
#### Creazione di classi di età
Un’altra operazione importante consiste nel **raggruppare l’età dei pazienti in fasce o intervalli**.  
Tale procedura è utile sia per motivi statistici (riduzione della varianza), sia per la rappresentazione grafica delle distribuzioni.
Un possibile schema di codifica può essere:

|Range di età (anni)|Codice numerico|
|---|---|
|18–24|1|
|25–29|2|
|30–34|3|
|...|...|
|≥65|n|
L’assegnazione di un valore numerico ad ogni intervallo permette di rappresentare graficamente la **distribuzione anagrafica dei soggetti**, ad esempio tramite un **diagramma a barre** o un **grafico a torta**, e di calcolare le frequenze relative per ciascuna classe.
##### Analisi della distribuzione anagrafica
Attraverso la rappresentazione grafica dei dati anagrafici, è possibile osservare la distribuzione dei soggetti in base all’età.  
Nel caso analizzato, la maggior parte dei pazienti appartiene alla fascia **60–69 anni**, che costituisce circa il **94% del campione totale**.  
Questo suggerisce che il dataset è composto prevalentemente da soggetti **anziani**, nei quali le patologie cardiovascolari tendono a manifestarsi con maggiore incidenza.
##### Visualizzazione delle variabili categoriali
Per le variabili categoriali (come sesso, diabete, ipertensione o pregresso infarto), è possibile utilizzare **grafici a barre (bar plot)** o **istogrammi**, che consentono di visualizzare la **frequenza di ciascuna categoria**.
Ad esempio, un istogramma relativo al sesso mostra il **numero di soggetti maschi e femmine** nel campione, mentre un istogramma relativo alla variabile _HeartAttack_ può mostrare quanti soggetti hanno dichiarato un episodio di infarto pregresso rispetto a chi non ne ha mai avuto.
Questo tipo di rappresentazione consente di ottenere un quadro immediato della **composizione clinica e demografica del campione**.
#### Analisi univariata e significatività clinica
L’**analisi univariata** rappresenta il primo livello di approfondimento statistico.  
Essa valuta il comportamento di una **singola variabile clinica** in relazione alla variabile target, cioè la presenza o assenza di una patologia cardiovascolare.
Ad esempio, se si analizza la relazione tra la **condizione di fumatore** (_Smoker_) e la **presenza di cardiopatia ischemica**, si può osservare che la **maggioranza dei soggetti malati** appartiene alla categoria dei fumatori.  
Questo suggerisce che la variabile _Smoker_ può avere un **valore esplicativo rilevante** e debba quindi essere mantenuta nelle successive fasi di modellizzazione.
#### Analisi multivariata e relazioni tra fattori di rischio
Successivamente, è possibile estendere l’indagine mediante un’**analisi multivariata**, che consente di osservare contemporaneamente più variabili cliniche e comportamentali.  
Questo approccio permette di valutare **interazioni complesse tra fattori di rischio**, ad esempio tra:
- ipertensione arteriosa,
- ipercolesterolemia,
- diabete mellito,
- abitudine tabagica,
- sedentarietà.

La rappresentazione grafica (tramite _pair plot_, _heatmap_ o _scatter matrix_) consente di individuare pattern ricorrenti e correlazioni, fornendo una base per l’identificazione di **variabili predittive significative**.
##### Visualizzazione avanzata e interpretazione clinica
Le rappresentazioni grafiche utilizzate, come i **grafici a barre**, i **diagrammi a torta** e gli **istogrammi**, consentono di valutare visivamente la distribuzione e la relazione delle variabili.  
Ogni soggetto del dataset viene conteggiato come unità indipendente, e le frequenze relative vengono calcolate per ciascuna categoria.
Questi grafici rappresentano un **mezzo alternativo di sintesi visiva dei dati**, complementare alle analisi statistiche numeriche.  
Essi permettono al ricercatore o al tecnico cardiologico di cogliere immediatamente **tendenze, anomalie e concentrazioni** di fattori di rischio.
In conclusione, la fase di **analisi univariata e multivariata** costituisce un passaggio cruciale nello studio dei dataset clinici cardiologici.  
Essa consente di:
- comprendere la distribuzione delle variabili (età, sesso, fumo, diabete, ecc.);
- identificare i **fattori di rischio predominanti** nella popolazione analizzata;
- individuare le **variabili esplicative** da mantenere per i successivi modelli di classificazione o predizione.

In ambito cardiologico, queste tecniche rappresentano la base per sviluppare **modelli predittivi di rischio cardiovascolare** affidabili, in grado di supportare il medico o il tecnico nella **prevenzione, diagnosi precoce e gestione clinica del paziente**.