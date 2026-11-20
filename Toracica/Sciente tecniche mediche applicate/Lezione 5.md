# Suddivisione dei dati: training e test set
Per la costruzione del modello, il dataset deve essere diviso in due parti principali:
- **Training set**: usato per addestrare il modello.
- **Test set**: usato per valutare le prestazioni del modello su dati che non ha mai visto.

In pratica, il modello viene “allenato” su $D_{\text{train}}$ e poi validato su $D_{\text{test}}$ per verificare la capacità di **generalizzazione** e la robustezza del modello predittivo.
# Algoritmi di classificazione e regressione
A seconda del tipo di dato da prevedere, si può scegliere tra:
- **Modelli di classificazione**, quando il target è una categoria (es. “paziente sano” o “paziente a rischio”).
- **Modelli di regressione**, quando il target è un valore numerico continuo (es. “livello stimato di pressione arteriosa”).

Nel caso della regressione lineare, la relazione tra le variabili può essere descritta come: $$y = mx + q$$Dove:
- $m$ rappresenta il **coefficiente angolare** (peso associato alla variabile indipendente)
- $q$ rappresenta l'**intercetta** o **bias**

Generalizzando per un modello lineare multivariato: $$\hat{y} = w_{1} x_{1} + w_{2} x_{2} + \dots + w_{n}x_{n} + b$$Dove $w_{i}$ sono i **pesi** appresi dal modello durante la fase di addestramento.
## Valutazione delle performance del modello
Le performance del modello vengono valutate utilizzando metriche quantitative, diverse a seconda del tipo di problema.  
Ad esempio:
- **Accuratezza (Accuracy)** per la classificazione;
- **Coefficiente di determinazione $R^2$** o **Errore quadratico medio (MSE)** per la regressione.

Un valore di accuratezza pari a 0.5, ad esempio, indica una **prestazione casuale**, equivalente a una previsione aleatoria (50% di probabilità di classificazione corretta).
### Criticità e ottimizzazione
Alcuni modelli potrebbero non adattarsi adeguatamente ai dati a causa di:
- **Rumore o variabilità biologica** nelle misurazioni di laboratorio;
- **Scarsa correlazione** tra le variabili scelte e il fenomeno clinico;
- **Eccessiva complessità del modello** (overfitting) o, al contrario, **modello troppo semplice** (underfitting).

Per migliorare le performance, è possibile:
- Selezionare nuove variabili più significative;
- Applicare tecniche di normalizzazione o standardizzazione dei dati;
- Sperimentare diversi algoritmi (ad esempio, **Random Forest**, **Support Vector Machine**, **Reti Neurali**).
### Il teorema del "No free Lunch" nei modelli predittivi cardiologici
Nel contesto delle scienze tecniche mediche di laboratorio applicate alla cardiologia, è fondamentale comprendere il principio noto come **teorema del “No Free Lunch” (NFL)**.  
Questo teorema stabilisce che **non esiste un classificatore o algoritmo universale** in grado di garantire le migliori prestazioni per ogni tipo di problema o dataset.
In altre parole, **nessun modello è il migliore in assoluto**: la sua efficacia dipende fortemente dal tipo di dati e dal contesto clinico di applicazione.  
Per questo motivo, nelle pubblicazioni scientifiche è comune osservare che i ricercatori **utilizzano e confrontano diversi modelli di classificazione**, al fine di valutare la stabilità e la generalizzabilità dei risultati.
Se più algoritmi, pur appartenendo a famiglie matematiche differenti, mostrano **prestazioni simili e stabili**, significa che le informazioni estratte dal dataset sono solide e il modello è **riproducibile e generalizzabile**.  
In termini pratici, ciò implica che il modello può essere applicato anche a **popolazioni o contesti diversi** da quello su cui è stato addestrato, mantenendo performance coerenti.
Ad esempio, se un modello sviluppato su dati clinici di pazienti “terrestri” (metaforicamente) fosse in grado di classificare correttamente anche dati provenienti da un gruppo “marziano”, diremmo che il modello è **generalizzato**, cioè capace di adattarsi a contesti nuovi.
### Requisiti fondamentali di un modello cardiologico affidabile
Affinché un modello predittivo sia robusto e affidabile in ambito cardiologico, deve rispettare alcune condizioni metodologiche fondamentali:
1. **Validazione su dati indipendenti:**  
    Il modello deve essere testato su un insieme di dati **mai utilizzato in fase di addestramento**, per verificare la capacità di generalizzazione.
2. **Ottimizzazione degli iperparametri:**  
    Ogni modello possiede **parametri interni** (detti _iperparametri_) che influenzano le sue prestazioni.  
    Questi devono essere **ottimizzati** per massimizzare l’accuratezza del modello, attraverso una procedura sistematica di _ricerca degli iperparametri_ (hyperparameter tuning).
3. **Confronto tra modelli:**  
    I modelli devono essere confrontati tra loro utilizzando **metriche matematiche coerenti**, così da scegliere quello che meglio rappresenta il fenomeno biologico studiato.
## La regressione logistica
Uno dei modelli più semplici e fondamentali per la classificazione in ambito biomedico è la **regressione logistica**.  
Essa deriva dal concetto di **regressione lineare**, ma applica una trasformazione non lineare per descrivere **la probabilità che un evento si verifichi** — ad esempio, la probabilità che un paziente sia affetto da una patologia cardiaca.
La regressione logistica si basa sulla **funzione logistica** (o **sigmoide**), che assume valori compresi tra 0 e 1.  
Questa funzione esprime la probabilità che un certo evento $Y = 1$ (es "paziente malato") si verifichi in funzione delle variabili esplicative $X_{1}, X_{2}, \dots, X_{n}$
La formula generale è: $$P(Y = 1) = \frac{1}{1 + e^{-(\beta_{0} + \beta_{1}X_{1} + \beta_{2}X_{2} + \dots + \beta_{n}X_{n})}}$$Dove:
- $P(Y = 1)$: probabilità che l'evento si verifichi
- $\beta_{0}$: intercetta
- $\beta_{i}$: coefficienti che rappresentano l'influenza di ciascuna variabile $X_{i}$ sul risultato
#### Concetto di "odds" e log-odds
Per comprendere la regressione logistica, è necessario introdurre il concetto di **odds** (rapporto di probabilità).  
L’_odds_ rappresenta il rapporto tra la probabilità di successo e la probabilità di insuccesso, ovvero: $$\text{odds} = \frac{P(Y = 1)}{1 - P(Y = 1)}$$Il **logaritmo naturale** di questo rapporto è detto **log-odds** o **logit**, e costituisce la base della regressione logistica: $$\text{logit}(P) = \ln \left (\frac{P(Y = 1)}{1 - P(Y = 1)} \right ) = \beta_{0} + \beta_{1}X_{1} + \beta_{2}X_{2} + \dots + \beta_{n}X_{n}$$In termini clinici, ciò significa che la relazione tra le variabili (ad esempio, livelli di troponina, età, pressione arteriosa) e l’esito (malato/sano) è **lineare nei log-odds**, ma **non lineare nelle probabilità reali**.
#### Dalla funzione logit alla curva sigmoide
Applicando l’inverso della funzione logaritmica, otteniamo la **funzione logistica inversa**, che traduce i log-odds in probabilità reali: $$P(Y = 1) = \frac{e^{(\beta_{0} + \beta_{1}X_{1} + \beta_{2}X_{2} + \dots + \beta_{n}X_{n})}}{1 + e^{(\beta_{0} + \beta_{1}X_{1} + \beta_{2}X_{2} + \dots + \beta_{n}X_{n})}}$$
La curva che descrive questa funzione ha una forma caratteristica a “S”, detta **curva sigmoide**.  
Essa mostra come, al crescere della combinazione lineare dei parametri, la probabilità di un evento tenda progressivamente a 1, mentre al diminuire tenda a 0.
Nel contesto cardiologico, questa curva rappresenta in modo intuitivo **la probabilità di una condizione patologica** (come un evento ischemico) in base a una combinazione di indicatori clinici e di laboratorio.
##### Significato applicativo della regressione logistica in cardiologia
La regressione logistica riveste un ruolo essenziale nelle **analisi predittive e diagnostiche cardiologiche**
Essa consente di
- **Stimare la probabilità** che un paziente presenti una malattia cardiaca in base a parametri biochimici e fisiologici.
- **Identificare le variabili più significative** che contribuiscono al rischio cardiovascolare.
- **Creare modelli interpretativi**, facilmente leggibili dai clinici, che associano il peso di ciascun parametro (ad esempio colesterolo LDL, troponina, glicemia) alla probabilità di patologia.

Il valore finale della regressione logistica, quindi, non è solo un indice statistico, ma un **supporto oggettivo alla decisione clinica**, utile nel contesto delle scienze tecniche di laboratorio applicate alla cardiologia.
La **regressione logistica** è un modello statistico fondamentale per l’analisi dei dati biomedici, ampiamente utilizzato nelle **scienze tecniche mediche di laboratorio** applicate alla cardiologia.  
Essa permette di **classificare i pazienti** in due o più categorie (ad esempio “sano” o “malato”) sulla base di un insieme di **biomarcatori** o parametri fisiologici misurati in laboratorio.
Supponiamo di disporre di un ampio dataset contenente migliaia di pazienti, ognuno caratterizzato da circa **10.000 biomarcatori** (come troponina, creatina chinasi, colesterolo LDL, D-dimero, pressione arteriosa, ecc.).  
La regressione logistica analizza questi dati per determinare **quali variabili hanno maggiore peso** nel predire la presenza di una patologia cardiaca.
#### Esempio applicativo: stima del rischio individuale
Supponiamo di aver costruito un modello di regressione logistica in cui la relazione tra un marcatore $X$ e la probabilità di malattia sia definita come: $$z = 2 + 0.8X$$Se un paziente presenta un valore del biomarcatore pari a $X = 5$, allora z = 6.
Sostituendo questo valore nella funzione sigmoide: $$P (Y = 1) = \frac{1}{1 + e^{-6}} \approx 0.88$$Pertanto, la **probabilità che il paziente sia affetto da una patologia cardiaca** è pari all’**88%**.  
Questo semplice esempio mostra come, una volta stimati i pesi ($\beta_i$​), il modello possa essere applicato a nuovi pazienti per calcolare la probabilità di malattia.
#### Determinazione dei pesi del modello: principale di massima verosomiglianza
Un aspetto cruciale della regressione logistica è la **stima dei pesi** (β$_{i}$​), ottenuta attraverso il **metodo della massima verosimiglianza (Maximum Likelihood Estimation, MLE)**.
L’obiettivo è trovare i valori di $\beta_i$​ che **massimizzano la probabilità che il modello riproduca correttamente i dati osservati**.
Se per un paziente il modello predice una probabilità di malattia pari al 90% e il paziente risulta effettivamente malato, il contributo del modello alla verosimiglianza è elevato.  
Al contrario, se il modello assegna una probabilità bassa a un paziente realmente malato, la verosimiglianza diminuisce.
La **funzione di verosimiglianza** (L(β)) può essere espressa come: $$L(\beta) = \prod_{i = 1}^n [P_{i}]^{y_{i}}[ 1 - P_{i}]^{(1 - y_{i})}$$Dove.
- $P_{i}$: probabilità predetta del modello per il paziente $i$
- $y_{i}$: valore reale (1 se malato, 0 se sano)

Poiché il prodotto di molte probabilità può generare numeri molto piccoli, si lavora più spesso con il **logaritmo della verosimiglianza** (log-likelihood): $$\ln L(\beta) = \sum_{i = 1}^n [y_{i} \ln(P_{i}) + (1 - y_{i}) \ln(1 - P_{i})]$$
Il modello cerca quindi i valori dei coefficienti $\beta_{i}$ che **massimizzano** questa funzione logaritmica.
#### Interpretazione dei pesi: contributo dei biomarcatori
I pesi ($β_{i}$​) ottenuti dal processo di massima verosimiglianza rappresentano **l’influenza di ciascun biomarcatore sul rischio cardiologico**.  
Un valore di $\beta_i > 0$ indica che, all’aumentare di quel biomarcatore, **cresce la probabilità di malattia**; viceversa, un valore negativo indica una **correlazione inversa**.
Ad esempio, un coefficiente positivo associato alla **troponina T** potrebbe indicare che livelli elevati di questo enzima aumentano significativamente la probabilità di danno miocardico.
#### Validazione e confronto dei modelli
Una volta ottenuti i pesi ottimali, il modello deve essere **validato** per verificare la sua capacità di distinguere correttamente tra pazienti sani e malati.  
Questa valutazione viene spesso rappresentata graficamente tramite una **curva ROC (Receiver Operating Characteristic)**, che mostra la capacità del modello di separare le due classi.
Il modello è considerato efficace quando la curva si avvicina all’angolo superiore sinistro del grafico (cioè con **alta sensibilità e alta specificità**).
#### Separazione delle classi nella regressione logistica
Nel contesto dell’analisi dei dati biomedici, la **regressione logistica** è utilizzata per separare due classi — ad esempio, **pazienti sani e pazienti cardiopatici** — in base ai loro parametri laboratoristici e clinici.  
Quando il modello è ben calibrato, esso riesce a distinguere in modo netto le due categorie anche con un numero ridotto di variabili predittive.
La **decision boundary**, o **superficie di decisione**, rappresenta la linea (in due dimensioni) o il piano (in spazi a più dimensioni) che **separa i pazienti appartenenti alle due classi**.  
Nel caso cardiologico, questa superficie potrebbe distinguere i soggetti con alto rischio di infarto da quelli con profilo metabolico nella norma, in base a biomarcatori come la troponina, il colesterolo LDL e la proteina C-reattiva.
#### Il compromesso tra bias e varianza
Un elemento essenziale nella costruzione di modelli statistici predittivi, come la regressione logistica, è trovare un **compromesso tra bias e varianza**.
- **Bias**: rappresenta l’errore sistematico, ossia la differenza media tra le predizioni del modello e i valori reali.  
    Un bias elevato indica che il modello **sottostima o sovrastima costantemente** i risultati (ad esempio, sovrastima il rischio cardiaco in tutti i pazienti).
- **Varianza**: misura la **sensibilità del modello ai dati di addestramento**.  
    Una varianza elevata implica che piccole variazioni nei dati portano a grandi differenze nelle predizioni, segno che il modello è **troppo adattato** (overfitting).

L’obiettivo è quindi ottenere un **equilibrio**: un modello con **bias e varianza entrambi contenuti**, capace di generalizzare bene su nuovi pazienti.  
Un modello con bias troppo basso e varianza troppo alta rischia di essere estremamente accurato sui dati noti, ma poco affidabile su dati reali di laboratorio.
#### Regolarizzazione della regressione logistica
Per raggiungere questo equilibrio tra bias e varianza, si ricorre alla **regolarizzazione**, una tecnica che introduce una **penalità** nella funzione di costo del modello, limitando i valori eccessivi dei coefficienti ($\beta_{i}$)
La funzione di costo regolarizzata può essere espressa come: $$J(\beta) = -\frac{1}{n}\sum_{i = 1}^n [y_{i} \ln(P_{i}) + (1 - y_{i}) \ln(1 - P_{i})] + \lambda R(\beta)$$Dove:
- $R(\beta)$: termine di **regolarizzazione**
- $\lambda$: **parametro di penalità** che controlla l'intensità della regolarizzazione

Esistono principalmente due tipi di regolarizzazione:
1. **Regolarizzazione L1 (Lasso)**  
    Penalizza la somma dei valori assoluti dei coefficienti: $$R_{\text{L1}}(\beta) = \sum_{j = 1}^n |\beta_{j}|$$Questa forma di regolarizzazione tende a **eliminare le variabili meno significative**, utile nei dataset con molti biomarcatori ridondanti.
2. **Regolarizzazione L2 (Ridge)**  
    Penalizza la somma dei quadrati dei coefficienti: $$R_{\text{L2}}(\beta) = \sum_{j = 1}^n \beta_{j}^2$$Questa tecnica **riduce i coefficienti troppo grandi**, rendendo il modello più stabile e meno sensibile al rumore.
    

Nel campo cardiologico, la regolarizzazione è particolarmente utile quando si dispone di dataset con **un numero elevato di parametri biologici (p.es. oltre 10.000)** ma con **poche osservazioni cliniche**.  
In questi casi, la regolarizzazione consente di **selezionare automaticamente le variabili più rilevanti** per la diagnosi.
#### Problemi di dimensionalità e selezione delle variabili
Quando il numero di variabili (p) è molto maggiore del numero di pazienti (n), il modello rischia di diventare instabile e non generalizzabile.  
Ad esempio, in un dataset con **20.000 biomarcatori** e **100 pazienti**, è difficile costruire un modello predittivo che funzioni su nuovi casi clinici.
Per risolvere questo problema, si applicano strategie di **selezione delle variabili**, eliminando quelle meno informative o ridondanti.  
La regolarizzazione L1 (Lasso) è particolarmente efficace in questo contesto, poiché annulla automaticamente i coefficienti dei predittori irrilevanti.
#### Implementazione pratica della regolarizzazione
Durante l’addestramento del modello, si introduce la **penalità** (L1 o L2) e si definisce il **parametro di regolarizzazione** λ.  
Questo parametro può essere scelto in modo ottimale tramite tecniche di **validazione incrociata (cross-validation)**.
L’obiettivo è massimizzare la capacità predittiva del modello mantenendo una complessità controllata.  
In pratica, un modello troppo “flessibile” si adatta eccessivamente ai dati di laboratorio, mentre uno troppo “rigido” rischia di perdere informazioni diagnostiche importanti.
#### Dalla regressione logistica ai support vector machine (SVM)
Oltre alla regressione logistica, un’altra tecnica ampiamente utilizzata nelle applicazioni mediche è la **Support Vector Machine (SVM)**.  
Questo metodo è particolarmente efficace in cardiologia per la **classificazione automatica di tracciati ECG**, per l’**identificazione di aritmie** o per la **stratificazione del rischio cardiovascolare**.
La SVM funziona cercando la **superficie di separazione ottimale** tra le classi (ad esempio, “sano” vs “malato”), massimizzando la **distanza (margine)** tra i punti più vicini alla linea di confine.  
Questi punti limite sono chiamati **support vectors**.
#### Concetto di margine e i support vectors
Immaginiamo due insiemi di punti:
- i pazienti appartenenti alla **classe 1** (ad esempio, soggetti con ischemia miocardica);
- i pazienti appartenenti alla **classe 0** (ad esempio, soggetti sani).

La SVM cerca la linea (in 2D) o l’iperpiano (in spazi multidimensionali) che **massimizza la distanza** tra i punti più vicini di ciascuna classe e la superficie di separazione.
Questo margine massimo assicura che il modello **generalizzi bene** su nuovi dati.  
I **support vectors** sono proprio quei punti che **definiscono il margine**, ossia i casi clinici più “critici” per la decisione diagnostica.
#### Dati non lineari e kernel
Nel caso in cui i dati non siano **linearmente separabili**, la SVM può utilizzare delle **funzioni kernel** per proiettare i dati in uno spazio di dimensione superiore, dove la separazione diventa possibile.
Alcuni kernel comuni sono:
- **Kernel lineare** (per dati già separabili);
- **Kernel polinomiale** (per relazioni quadratiche o complesse);
- **Kernel gaussiano (RBF)**, particolarmente utile in cardiologia, poiché consente di modellare relazioni non lineari tra biomarcatori (ad esempio tra frequenza cardiaca, troponina e pressione arteriosa).
##### Relazioni non lineari nei dati cardiologici
Nel contesto delle analisi di laboratorio in cardiologia, i dati sperimentali non mostrano sempre relazioni **lineari** tra le variabili.  
Ad esempio, parametri come **altezza**, **peso**, **indice di massa corporea (BMI)** e **pressione arteriosa** possono presentare **correlazioni non lineari** con gli indicatori di rischio cardiovascolare (colesterolo LDL, troponina, glicemia, ecc.).
Per gestire tali relazioni, vengono utilizzati modelli di **Support Vector Machine (SVM)** con **kernel non lineari**, che consentono di rappresentare e analizzare le interazioni complesse tra i parametri ematici e clinici.
##### Ottimizzazione dei parametri del modello (tuning)
Per ottenere la migliore performance predittiva, è necessario un processo di **ottimizzazione dei parametri del modello**, noto come **hyperparameter tuning**.  
L’obiettivo è individuare i valori dei parametri che **massimizzano le performance di classificazione** del modello.
Uno dei parametri fondamentali nella SVM è il **parametro di penalità** C, che controlla l’equilibrio tra la **massimizzazione del margine di separazione** e la **minimizzazione dell’errore di classificazione**.
- Un valore **alto** di C produce un margine **più stretto**, rendendo il modello più sensibile agli errori (rischio di overfitting).
- Un valore **basso** di C consente un margine **più ampio**, ma può ridurre l’accuratezza sui dati di addestramento (rischio di underfitting).

L’obiettivo è quindi **trovare il valore ottimale di C** che permetta al modello di generalizzare correttamente le relazioni tra i dati cardiologici.
#### Ricerca casuale dei parametri ottimali (Randomized search)
Per individuare i parametri più appropriati, si utilizza una tecnica nota come **Randomized Search**, che esplora in modo casuale un intervallo predefinito di valori.  
Questo metodo consente di determinare il valore di C (e di altri parametri) che **massimizza le prestazioni** del modello sul dataset cardiologico.
Formalmente, il processo cerca di ottimizzare una funzione obiettivo $f(C, \gamma)$, dove: $$\max f(C, \gamma) = \text{Accuratezza} (C, \gamma)$$soggetta ai vincoli: $$C_{\text{min}} \leq C \leq C_{\text{max}}, \quad \gamma_{\text{min}} \leq \gamma \leq \gamma_{\text{max}}$$Questa ottimizzazione è cruciale nei contesti biomedici, dove la precisione del modello influisce direttamente sull’**interpretazione diagnostica** dei risultati di laboratorio.
#### Margine di separazione e decision boundary
La **decision boundary** (confine decisionale) rappresenta la linea o la superficie che separa le due classi di dati, ad esempio “sano” e “malato”.  
In un dataset cardiologico, essa definisce il limite oltre il quale un paziente viene classificato come affetto da patologia cardiovascolare.
Se i dati non sono perfettamente separabili, il modello potrebbe commettere **errori di classificazione**, cioè alcuni punti appartenenti alla classe “sano” possono trovarsi nel margine o nel lato opposto rispetto alla superficie di separazione.  
In tali casi, è possibile che il valore di C scelto non sia ottimale o che i dati presentino **relazioni non lineari**.
#### Uso dei kernel nella SVM: dal lineare al non lineare
Quando la relazione tra le variabili non è lineare, una **SVM lineare** non riesce a separare correttamente le classi.  
Per risolvere questo problema, si utilizza una **SVM con kernel non lineare**, nota anche come **SVM kernelizzata**.
L’idea di base è quella di **trasformare i dati** da uno spazio bidimensionale (originale) a uno **spazio a dimensione superiore**, dove diventa possibile tracciare una separazione lineare.  
Matematicamente, questa trasformazione è rappresentata da una funzione: $$\phi: \mathbb{R}^n \to \mathbb{R}^m, \quad \text{con } m > n$$In questo nuovo spazio, il modello costruisce un **iperpiano di separazione**, che, una volta proiettato nello spazio originale, appare come una **curva non lineare**.  
Questo principio è noto come **kernel trick**.
#### Tipi di kernel e loro utilizzo
I kernel più comunemente impiegati sono:
- **Kernel lineare**: $$K(x_{i}, x_{j}) = x_{i}^{\top}x_{j}$$Utile per dati già linearmente separabili
- **Kernel polinomiale**: $$K(x_{i}, x_{j}) = (x_{i}^{\top}x_{j} + 1)^d$$
    che permette di modellare relazioni più complesse, di grado $d$
- **Kernel gaussiano (RBF)**: $$K(x_{i}, x_{j}) = \exp(-\gamma||x_{i} - x_{j}||^2)$$
    ideale per dati **altamente non lineari**, come quelli relativi alla variabilità dei biomarcatori cardiaci.

Il parametro γ controlla l’ampiezza del kernel: valori troppo grandi rendono il modello sensibile al rumore, mentre valori troppo piccoli riducono la capacità di discriminazione.
#### Esempio pratico di tuning dei parametri del kernel
Durante l’ottimizzazione, vengono testate diverse combinazioni di parametri C e γ.  
Un **γ** troppo elevato produce una curva di separazione estremamente complessa, rischiando di modellare anche il rumore sperimentale; al contrario, un valore troppo basso può rendere la separazione troppo rigida e poco sensibile alle variazioni biologiche dei pazienti.
L’obiettivo è quindi trovare la combinazione (C,γ) che garantisca un’elevata accuratezza diagnostica, mantenendo un modello stabile e generalizzabile.
#### Gli alberi decisionali
Un’altra categoria di modelli ampiamente utilizzata nelle scienze di laboratorio e in cardiologia è quella degli **alberi decisionali (Decision Trees)**.  
A differenza dei modelli di regressione o delle SVM, gli alberi decisionali **non si basano su equazioni matematiche continue**, ma su una sequenza di **regole logiche** che suddividono i dati in base a soglie di variabili.
Ad esempio, un albero decisionale che classifica i pazienti in base al rischio cardiaco potrebbe formulare domande del tipo:
- La **troponina T** è superiore a una soglia critica?
- Il **colesterolo LDL** supera il valore di riferimento?
- Il paziente presenta **tachicardia** o **pressione sistolica > 140 mmHg**?
    

A seconda delle risposte (“sì” o “no”), il modello percorre rami differenti fino a raggiungere una **foglia**, cioè una decisione finale (es. “alto rischio” o “basso rischio”).
#### Guadagno informativo e costruzione dell'albero
La costruzione dell’albero decisionale si basa sul concetto di **guadagno informativo (Information Gain)**, che misura **quanto una certa variabile riduce l’incertezza complessiva** del sistema.
Matematicamente, il guadagno informativo associato a una variabile $X$ rispetto la classe $Y$ è dato da $$IG(Y, X) = H(Y) - H(Y | X)$$Dove $H(Y)$ è l'entropia del sistema (cioè il livello di disordine o incertezza), e $H(Y|X)$ rappresenta l'entropia residua dopo aver considerato la variabile $X$.
Il modello sceglie la **domanda (o variabile)** che massimizza il guadagno informativo, cioè quella che riduce di più l’incertezza.  
Il processo continua in modo **iterativo**, suddividendo progressivamente i dati fino a ottenere una classificazione ottimale e priva di ambiguità.
#### Potatura degli alberi decisionali
Durante la costruzione di un **albero decisionale**, può accadere che, anche dopo numerose domande o suddivisioni, il modello non riesca a classificare correttamente alcuni punti o campioni — ad esempio, pazienti con valori ambigui di biomarcatori cardiaci.  
In tali casi, l’albero decisionale risulta **eccessivamente complesso** e tende a rappresentare anche il rumore o le eccezioni presenti nei dati.
Per evitare ciò, si applica una procedura chiamata **potatura dell’albero** (_pruning_).  
La potatura consiste nel **limitare il numero massimo di domande o suddivisioni** che l’albero può eseguire, stabilendo quindi un **livello massimo di profondità**.  
Questa operazione riduce il rischio di **overfitting**, migliorando la capacità del modello di generalizzare su nuovi dati cardiologici.
#### Le misure di impurità: indice di Gini ed errore di classificazione
Per calcolare il grado di impurità, vengono utilizzate diverse metriche.  
Tra le principali:
##### Indice di Gini
L’indice di Gini misura la probabilità che un elemento scelto a caso appartenga a una classe errata.  
Si calcola come: $$G = 1 - \sum_{i = 1}^k p_{i}^2$$dove $p_i$​ è la probabilità che un elemento appartenga alla classe i.
- Se G=0, il nodo è **puro** (tutti i campioni appartengono alla stessa classe).
- Se G=1, il nodo è **massimamente impuro** (le classi sono perfettamente bilanciate).
##### Errore di classificazione
Un’altra misura di impurità è l’errore di classificazione, definito come: $$E = 1 - \max(p_{i})$$Questo rappresenta la probabilità che un campione venga assegnato a una classe sbagliata.  
Un valore basso di $E$ indica che il nodo è ben classificato.
#### Importanza degli alberi decisionali in cardiologia
Gli **alberi decisionali** sono strumenti molto utili nell’ambito delle scienze di laboratorio applicate alla cardiologia, poiché consentono di classificare i pazienti o i campioni biologici sulla base di **serie di domande logiche**.  
Ad esempio, un albero può determinare se un paziente presenta **sindrome coronarica acuta** ponendo domande come:
- La troponina T supera il valore di riferimento?
- Il paziente presenta elevati livelli di CK-MB o NT-proBNP?
- La frequenza cardiaca è superiore a 100 bpm?
- È presente un pattern ischemico all’ECG?

Questi modelli sono particolarmente efficaci quando le relazioni tra i parametri non sono **lineari** e quando i dati presentano **alta variabilità biologica**.
### Random Forest: una foresta di alberi decisionali
Un’estensione avanzata degli alberi decisionali è la **Random Forest**, che migliora la robustezza del modello attraverso l’uso di **più alberi decisionali** costruiti in modo indipendente.
La Random Forest si basa su un principio semplice ma efficace:
- si creano **molti alberi decisionali** a partire da **sottoinsiemi casuali di dati** (campionamento _bootstrap_),
- per ciascun albero si seleziona un sottoinsieme casuale di variabili (feature),
- il risultato finale si ottiene combinando le decisioni dei singoli alberi.

In questo modo, ogni albero esplora **una porzione diversa** del dataset cardiologico, riducendo la probabilità che il modello apprenda rumore o caratteristiche specifiche di un solo campione.
### Struttura e funzionamento della random forest
Ogni albero nella foresta è addestrato su un sottoinsieme di dati scelti **casualmente con reinserimento**, un processo noto come **bagging (bootstrap aggregating)**.  
Inoltre, a ogni nodo decisionale vengono considerate solo alcune delle variabili totali (ad esempio, colesterolo, pressione, troponina, età, BMI, ecc.), scelte in modo casuale.
Il numero di alberi generati, indicato come N, è un parametro del modello:  
valori più alti di M aumentano la stabilità del modello, ma anche il tempo di calcolo.
Durante la fase di classificazione:
- ogni albero fornisce la propria **predizione** (ad esempio: “paziente a rischio” o “paziente sano”);
- la Random Forest seleziona la **classe finale** sulla base della **maggioranza dei voti** (principio di _majority voting_). 
#### Ottimizzazione dell'information gain nella random forest
All’interno della foresta, ogni albero tende a **massimizzare il proprio Information Gain**, cioè a trovare la suddivisione dei dati che fornisce la maggiore riduzione di incertezza.  
Il modello complessivo, tuttavia, **integra** i risultati di tutti gli alberi, producendo una classificazione media o ponderata, a seconda dell’applicazione.
Nel caso di **problemi di classificazione cardiologica**, come la diagnosi automatica di aritmie o la valutazione del rischio ischemico, la Random Forest consente di ridurre gli errori dovuti a:
- **rumore nei dati di laboratorio** (ad esempio valori borderline di troponina);
- **campioni non omogenei**;
- **dati mancanti o incoerenti**.
#### Robustezza e importanza delle variabili
La Random Forest è considerata un modello **robusto** perché combina più predittori indipendenti, riducendo così la probabilità di errore casuale.  
Inoltre, essa fornisce una misura della **feature importance**, ovvero dell’importanza di ciascuna variabile nel processo decisionale.
In ambito cardiologico, questo approccio permette di comprendere **quali parametri ematochimici** o **clinici** (ad esempio, troponina, creatinina, pressione arteriosa) **contribuiscono maggiormente** alla classificazione dei pazienti a rischio cardiovascolare.
### Regressione e media dei risultati
Nel caso della **regressione**, a differenza della classificazione, l’obiettivo non è assegnare un campione a una categoria specifica, ma **stimare un valore numerico continuo**.  
Nelle scienze di laboratorio applicate alla cardiologia, questo approccio può essere impiegato, ad esempio, per **predire il valore della frazione di eiezione ventricolare sinistra**, oppure **stimare il livello di troponina in funzione di altri parametri ematochimici**.
Quando si utilizza un modello come la **Random Forest per regressione**, il risultato finale non viene deciso tramite voto di maggioranza (come nella classificazione), bensì come **media** delle predizioni fornite da tutti gli alberi decisionali che compongono la foresta.
### Regressione logistica e funzioni di attivazione
Nel caso di **modelli lineari o di regressione logistica**, il processo decisionale si basa su **un’equazione matematica** che combina i dati in ingresso (ad esempio parametri clinici e laboratoristici) per stimare la probabilità che un evento cardiologico si verifichi, come un infarto o un’aritmia.
La regressione logistica utilizza la **funzione sigmoide**, che trasforma una combinazione lineare di variabili in un valore compreso tra 0 e 1.
Questa funzione permette di interpretare il risultato come una **probabilità di appartenenza** a una classe (ad esempio, “presenza” o “assenza” di patologia cardiaca).
### Modelli di ensemble e ottimizzazione
Quando i dati risultano complessi o rumorosi, si ricorre a **algoritmi ensemble**, come **Gradient Boosting** o **Extreme Randomized Trees (Extra Trees)**, che combinano più modelli deboli per ottenere una previsione più stabile e accurata.
Questi algoritmi non solo migliorano le **prestazioni predittive**, ma offrono anche strumenti per **analizzare le caratteristiche più rilevanti** (feature importance) che influenzano il risultato, ad esempio:
- quali parametri biochimici contribuiscono maggiormente alla diagnosi di scompenso cardiaco,
- quali variabili ECG sono più determinanti per la classificazione di un’aritmia.
#### Modello dei k-nearest neighbors (k-NN)
Un altro algoritmo semplice ma efficace è il **k-Nearest Neighbors (k-NN)**.  
Questo metodo si basa sul calcolo della **distanza** tra i dati da classificare e quelli già presenti nel dataset.  
Nel contesto cardiologico, può essere impiegato per classificare un paziente in base alla **somiglianza** dei suoi valori di laboratorio rispetto a quelli di altri pazienti con diagnosi note.
Le distanze possono essere calcolate in vari modi
- **Distanza euclidea**.
- **Distanza del coseno**, utile per misurare la similarità direzionale tra due vettori di dati.

La classificazione avviene assegnando il campione alla classe più frequente tra i suoi **k vicini più prossimi**.  
Nel caso della regressione, invece, si calcola la **media dei valori** dei vicini.
Sebbene sia un metodo intuitivo, il k-NN presenta lo svantaggio di essere **computazionalmente lento**, specialmente su grandi quantità di dati, poiché deve calcolare le distanze per ogni nuovo campione da classificare.
#### Valutazione dei modelli: la matrice di confusione
Dopo aver costruito un modello predittivo, è necessario **valutarne le prestazioni**.  
Tutti i modelli di classificazione — dagli alberi decisionali al k-NN — vengono analizzati attraverso la **matrice di confusione**, che riassume il comportamento del modello confrontando le predizioni con i risultati reali.
La matrice di confusione è composta da quattro elementi principali

|                    | Predetto Positivo   | Predetto Negativo   |
| ------------------ | ------------------- | ------------------- |
| **Reale Positivo** | Veri Positivi (TP)  | Falsi Negativi (FN) |
| **Reale Negativo** | Falsi Positivi (FP) | Veri Negativi (TN)  |
#### Metriche di valutazione
Le principali metriche derivate dalla matrice di confusione sono:
- **Accuratezza (Accuracy):** $$\text{Accuratezza} = \frac{\text{TP + TN}}{\text{TP + TN + FP + FN}}$$Indica la proporzione di previsioni corrette rispetto al totale.
- **Sensibilità (Recall o True Positive Rate):** $$\text{Sensibilità} = \frac{\text{TP}}{\text{TP + FN}}$$Misura la capacità del modello di individuare correttamente i soggetti positivi (ad esempio, pazienti con patologia cardiaca)
- **Specificità (True Negative Rate):** $$\text{Specificità} = \frac{TN}{TN + FP}$$Valuta la capacità del modello di riconoscere i casi negativi (pazienti sani).
- **Precisione:** $$\text{Precisione} = \frac{TP}{TP + FP}$$
Rappresenta la proporzione di casi classificati come positivi che sono realmente positivi.
#### Curva ROC e AUC
Per un’analisi più approfondita delle prestazioni, si utilizza la **curva ROC (Receiver Operating Characteristic)**, che rappresenta graficamente la relazione tra la sensibilità e il tasso di falsi positivi:
- Asse delle ordinate (y): **True Positive Rate (Sensibilità)**
- Asse delle ascisse (x): **False Positive Rate**, definito come: $$FPR = \frac{FP}{FP + TN}$$
Tracciando la curva ROC per diversi modelli, è possibile confrontare la loro capacità discriminante.  
L’area sottesa alla curva ROC, detta **AUC (Area Under the Curve)**, quantifica la qualità complessiva del classificatore:
- Se AUC=1 = 1: il modello è perfetto.
- Se AUC=0.5: il modello non ha capacità predittiva.
- Valori intermedi indicano prestazioni proporzionalmente migliori.

Più la curva ROC si avvicina all’angolo in alto a sinistra del grafico, **migliore è la capacità del modello di classificare correttamente**.
Nel contesto cardiologico, un’AUC prossima a 1 indica che il modello è in grado di **riconoscere correttamente i pazienti affetti da una determinata condizione**, ad esempio elevati livelli di troponina I/T o alterazioni elettrocardiografiche indicative di ischemia.
#### Interpretazione e confronto dei modelli cardiologici
Rappresentando sul grafico ROC le curve di diversi modelli (ad esempio, regressione logistica, Random Forest, k-NN), si può identificare **quale modello offre le migliori prestazioni** nel discriminare tra pazienti sani e pazienti affetti da patologie cardiache.
Un modello con elevata **sensibilità** e **specificità** sarà più affidabile per applicazioni diagnostiche, come:
- la **valutazione automatizzata di troponina I/T**,
- la **classificazione del rischio ischemico**,
- o il **monitoraggio dell’insufficienza cardiaca cronica**.

Per comprendere il funzionamento dei modelli predittivi, consideriamo un dataset cardiologico ipotetico contenente vari parametri ematochimici e clinici, come:
- livelli di **troponina**,
- valori di **colesterolo LDL/HDL**,
- **pressione arteriosa**,
- **frequenza cardiaca**,
- **età del paziente**.

L’obiettivo è **classificare i soggetti in due categorie**:
- **Classe 0**: pazienti sani,
- **Classe 1**: pazienti con sospetta cardiopatia ischemica.
#### Applicazione del modello di regressione logistica
Come primo modello, si utilizza la **regressione logistica**, che prevede la probabilità di appartenenza alla classe patologica (1) in base ai parametri analizzati.
Dopo l’addestramento del modello sui dati di laboratorio, si procede con la **predizione** e la **valutazione delle performance**.  
Il risultato viene rappresentato graficamente: i punti appartenenti a classi diverse (ad esempio in blu e rosso) vengono separati da una **linea di decisione (decision boundary)**.  
Se i punti di una classe si trovano al di là del confine, il modello ha effettuato correttamente la classificazione. Tuttavia, nel caso reale, **possono esistere errori di classificazione**, ossia campioni che si collocano nel gruppo sbagliato.
#### Applicazione del modello SVM (support vector machine)
Un altro modello comunemente impiegato in ambito cardiologico per l’analisi dei dati non lineari è la **Support Vector Machine (SVM)**.  
L’SVM cerca di individuare un **iperpiano di separazione ottimale** tra le classi, massimizzando il margine tra i dati di gruppi differenti.
Nel caso in cui le relazioni tra le variabili non siano lineari (ad esempio, quando l’associazione tra colesterolo e rischio cardiaco non segue una relazione diretta), l’SVM utilizza una **funzione kernel**, come il kernel radiale (RBF), per proiettare i dati in uno spazio a più dimensioni dove la separazione diventa possibile.
Nonostante l’elevata efficacia, anche l’SVM può commettere **errori di classificazione**, soprattutto se il dataset è di dimensioni ridotte o presenta rumore.
#### Applicazione della random forest
Il passo successivo consiste nell’utilizzare un modello di tipo **Random Forest**, un algoritmo basato su un insieme di **alberi decisionali**.  
Nel nostro caso, supponiamo di costruire **100 alberi decisionali** (estimatori), ciascuno addestrato su un sottoinsieme casuale dei dati e delle variabili.
Ogni albero genera una propria classificazione; il risultato finale viene determinato attraverso un **voto di maggioranza** (nel caso di classificazione) o una **media** (nel caso di regressione).
La Random Forest è particolarmente adatta in contesto cardiologico per analizzare **grandi moli di dati clinici** e gestire **relazioni non lineari** tra i parametri fisiologici, ottenendo così un’accuratezza predittiva elevata.
#### Applicazione del modello k-NN (k-Nearest Neighbors)
Infine, si applica il modello dei **k-Nearest Neighbors (k-NN)**, un algoritmo che classifica un nuovo campione in base ai **k punti più vicini** nel dataset, misurando la distanza tra i punti.  
La distanza più comunemente utilizzata è quella **euclidea**.
Nel contesto della cardiologia di laboratorio, questo approccio può essere utile per confrontare un nuovo paziente con altri aventi caratteristiche simili, ad esempio in termini di **biomarcatori plasmatici** o **parametri ecocardiografici**.
Il k-NN è efficace quando i dati sono omogenei e ben distribuiti, ma può risultare **lento e meno efficiente** su dataset di grandi dimensioni o in presenza di variabili molto numerose.
#### Analisi comparativa dei modelli
Dopo aver applicato i diversi modelli (regressione logistica, SVM, Random Forest e k-NN), si procede al **confronto delle performance** tramite le metriche descritte in precedenza (accuratezza, sensibilità, specificità e AUC).
Nel caso esemplificativo discusso:
- La **Random Forest** raggiunge un’AUC prossima a **1**, con un’accuratezza e una sensibilità del **100%**.  
    Ciò significa che il modello ha classificato correttamente tutti i casi del dataset.
- La **regressione logistica** e l’**SVM** hanno mostrato un’accuratezza leggermente inferiore, a causa di alcuni errori di classificazione.
- Il modello **k-NN**, pur essendo semplice, si comporta bene in presenza di relazioni non lineari, ma è più lento e meno robusto.

È importante sottolineare che **valori di accuratezza del 100% sono irrealistici nella pratica clinica**, e indicano spesso **overfitting**, cioè una sovraadattazione del modello ai dati di addestramento.  
Nelle applicazioni reali, si preferisce un modello **generalizzabile**, anche se leggermente meno preciso.