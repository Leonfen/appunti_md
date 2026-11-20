# Utilizzo dell'albero decisionale J48
Il J48 rappresenta un metodo per generare alberi decisionali basati su regole di classificazione. Queste regole sono fondamentali per la suddivisione dei dati in classi predefinite, come abbiamo visto nelle lezioni precedenti. Il J48 costruisce un albero decisionale partendo da un set di dati e crea una struttura che aiuta a fare previsioni su nuovi dati.
## Costruzione di una random forest
Un'alternativa alla creazione di un albero decisionale singolo è la costruzione di una **Random Forest**, un insieme di alberi decisionali che, lavorando insieme, migliorano l'accuratezza delle previsioni. La Random Forest utilizza più alberi per classificare i dati, prendendo decisioni finali basate sul consenso di tutti gli alberi.
## Selezione del training set
Dopo aver scelto il modello di classificazione, è necessario selezionare un **training set**. Il training set è un sottoinsieme di dati utilizzato per addestrare il modello. Se abbiamo un dataset separato, possiamo usarlo come training set, oppure possiamo generarlo casualmente dal nostro dataset principale.
### Lancio del sistema e risultati
Quando lanciamo il sistema, vengono generati una serie di risultati e informazioni relative al dataset utilizzato. Questi risultati includono dettagli sugli **attributi considerati**, la **tipologia di dati**, e altre informazioni utili. In particolare, il sistema fornisce informazioni sull'affidabilità del modello, come il numero di istanze classificate correttamente, la **percentuale di correttezza**, e l'**errore medio**.
Un altro risultato importante è la **matrice di confusione**, che rappresenta graficamente la distribuzione degli errori tra le classi. Sebbene la visualizzazione testuale di questi risultati non sia sempre ottimale, possiamo accedere anche a visualizzazioni più grafiche, come l'albero decisionale prodotto dal modello.
#### Visualizzazione dei risultati
Esiste la possibilità di visualizzare i risultati in modo più intuitivo. Per esempio, possiamo visualizzare graficamente l'albero decisionale generato dal J48 o i risultati del modello. Questo aiuta a comprendere meglio il funzionamento e le prestazioni del modello, soprattutto in contesti didattici.
#### Data set di Irvine
Un esempio classico di dataset di riferimento è quello del repository di Irvine, ampiamente utilizzato nella ricerca. Questi dataset sono accompagnati da descrizioni dettagliate e link diretti per accedervi. Sono strumenti essenziali per testare modelli di machine learning in ambienti controllati.
#### Utilizzo di Weka
Un altro strumento didattico molto utilizzato è **Weka**, una piattaforma di machine learning che offre un'interfaccia grafica per eseguire operazioni di classificazione, pre-processing, e analisi dei dati. Weka consente di applicare algoritmi di classificazione ai dataset e di visualizzare i risultati, rendendo il processo di apprendimento più interattivo.
### Pre-processing dei dati
Prima di applicare algoritmi di classificazione, spesso è necessario eseguire operazioni di **pre-processing** sui dati. Questo include operazioni come la **discretizzazione** (suddivisione dei dati continui in categorie), la **binarizzazione** (trasformazione dei dati in valori binari), e la **selezione delle feature**. Questi passaggi permettono di migliorare l'efficienza degli algoritmi e la qualità delle previsioni.
### Discretizzazione e selezione delle feature
La **discretizzazione** è un processo chiave nel pre-processing, in cui i dati continui vengono trasformati in categorie discrete per semplificare la classificazione. Un altro aspetto fondamentale è la **selezione delle feature**, che permette di ridurre la dimensionalità del dataset eliminando attributi irrilevanti, migliorando così le prestazioni del modello.
### Divisione del data set in training e test set
Una volta terminato il pre-processing, possiamo dividere il dataset in **training set** e **test set**. Un metodo comune è quello di dividere casualmente il dataset, per esempio assegnando il 70% dei dati al training set e il 30% al test set. Questo processo può essere ripetuto più volte con diverse suddivisioni per migliorare l'affidabilità del modello.
In alternativa, si può usare il metodo della **validazione incrociata**, in cui il dataset viene suddiviso in diverse parti e il modello viene addestrato su una parte e testato sulle altre, ripetendo il processo più volte per ottenere una stima più precisa delle sue prestazioni.
#### Concetto di fiducia nell'automazione
Quando si lavora con strumenti automatici come i modelli di machine learning, è importante capire che non possiamo affidarci ciecamente a loro. Ad esempio, non posso semplicemente scrivere a un sistema come ChatGPT e dirgli "fai tu" senza avere un controllo sul processo. Questo concetto è legato alla nozione di **esprimibilità**, che abbiamo discusso in precedenza: non possiamo delegare completamente senza verificare la correttezza e l'affidabilità delle operazioni svolte dal sistema.
### Generazione di codice Python per la classificazione
Tuttavia, possiamo chiedere al sistema di generare del codice, come ad esempio un codice **Python** che esegua operazioni di classificazione su un dataset. Utilizzando pacchetti Python come `cpy`, possiamo caricare file e strumenti, come la libreria `scikit-learn`, per eseguire operazioni di classificazione. Un esempio potrebbe essere un codice che carica un file e utilizza un algoritmo di classificazione, come la **Support Vector Machine (SVM)**, per elaborare i dati.
```
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.svm import SVC
from sklearn.metrics import accuracy_score

# Caricamento del dataset
data = pd.read_csv("percorso_al_file.csv")

# Pre-elaborazione dei dati
X = data.drop('classe', axis=1)
y = data['classe']

# Suddivisione in training e test set
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

# Addestramento del modello SVM
model = SVC()
model.fit(X_train, y_train)

# Valutazione del modello
y_pred = model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)

print(f"Accuratezza: {accuracy}")
```
Questo codice esegue una serie di passi fondamentali per la classificazione: carica il dataset, lo divide in **training** e **test set**, addestra un modello SVM e poi ne valuta l'accuratezza.
#### Modifica dell'algoritmo di classificazione
Nel nostro esempio, invece di utilizzare la **Support Vector Machine (SVM)**, potremmo pensare di applicare un **albero decisionale**. Anche in questo caso, il processo rimane simile: caricamento del dataset, pre-elaborazione dei dati, suddivisione, addestramento e valutazione del modello.
#### Dettagli sull'implementazione
Per implementare tutto ciò, bisogna prima caricare le librerie necessarie in Python. Successivamente, il dataset viene caricato dal percorso specificato sul proprio computer. Dopo il caricamento, è importante eseguire la **pre-elaborazione** dei dati, che implica la rimozione delle variabili inutili o il trattamento di dati mancanti. Dopodiché, il dataset viene diviso in due parti: il **training set** (utilizzato per addestrare il modello) e il **test set** (utilizzato per valutarne la performance).
#### Utilizzo del modulo SVM e valutazione
In questo esempio, il modulo SVM di `scikit-learn` viene utilizzato per eseguire la classificazione. Una volta completato l'addestramento, il modello viene valutato tramite metriche come l'**accuratezza**, che misura quante istanze sono state classificate correttamente.
### Dataset di breast cancer e classificazione
Un esempio concreto di dataset che può essere utilizzato per questi esperimenti è il dataset relativo al **breast cancer**. Questo dataset è pubblico e contiene informazioni utili per classificare se una paziente ha una recidiva o meno, basandosi su attributi come l'età, la dimensione del tumore, e la presenza di nodi linfatici coinvolti. I riferimenti principali includono il numero di istanze, il numero di attributi e la **tipologia della classe**, che in questo caso è binaria (recidiva o non recidiva).
#### Utilizzo di dati personali e conversione in formato ALFF
Se abbiamo dei dati personali che vogliamo utilizzare, è importante convertirli in un formato leggibile per strumenti come **Weka**. Questo può essere fatto trasformando i dati in un file `.arff`, che è il formato standard di Weka. Per farlo, è necessario scrivere un file `.txt` che descriva la tabella, i suoi attributi e i valori associati. Ad esempio, nel caso del dataset di breast cancer, definiamo gli attributi come "age", "menopausa", e così via, e assegniamo i valori corrispondenti alle diverse istanze del dataset.
#### Creazione del file .arff
Per convertire un dataset in formato `.arff`, dobbiamo creare un file testuale con la seguente struttura:
```
@relation breast_cancer

@attribute age {40-49, 50-59, 60-69}
@attribute menopause {premeno, ge40, lt40}
@attribute tumor-size {0-4, 5-9, 10-14}
...
@attribute class {recidiva, non-recidiva}

@data
40-49, premeno, 0-4, recidiva
50-59, ge40, 10-14, non-recidiva
...
```
Questo file descrive la struttura del dataset, inclusi i nomi degli attributi e le loro possibili variabili, seguiti dai dati veri e propri.
#### Assimilazione dei processi
L'obiettivo di questi passaggi è far assimilare i processi di classificazione e pre-elaborazione dei dati, fondamentali per lavorare con i modelli di machine learning. È importante capire come gestire i dataset, preparare i dati per l'analisi, e utilizzare strumenti come **Weka** o librerie Python per creare modelli di classificazione affidabili. Anche se procediamo lentamente, l'importante è comprendere bene ogni passaggio, specialmente riguardo alla selezione e utilizzo degli attributi.
#### Ridefinizione degli attributi e utilizzo di tool di classificazione
Quando ridefiniamo un attributo, stiamo essenzialmente cambiando il nome o il formato di tale attributo per renderlo leggibile e interpretabile dal tool di classificazione che stiamo utilizzando. L'obiettivo non è semplicemente installare il tool per dimostrare la nostra capacità di usarlo, ma capire come funziona e come possiamo interagire con i file attraverso l'interfaccia del tool stesso. Questo significa che, quando apriamo un file con il nostro tool, dobbiamo sapere come è strutturato e cosa aspettarci.
Il processo di installazione di un tool come **Weka** o di utilizzo di librerie Python come **PyTorch** o **Jupyter** non deve basarsi sulla memorizzazione di passaggi, ma piuttosto sulla comprensione della procedura. Se utilizziamo del codice generato automaticamente, come nel caso di un assistente AI che ci fornisce un esempio di codice Python, è importante esaminarlo attentamente e correggerlo quando necessario. Questo passaggio ci permette di sviluppare un'abilità pratica e un controllo maggiore sui risultati.
##### Affidabilità dei modelli di classificazione
Per esempio, se utilizziamo **Weka** come strumento di base e otteniamo un'affidabilità del 70%, ma il nostro codice Python, utilizzando lo stesso dataset, ci dà un'affidabilità del 60%, è evidente che ci sono problemi che richiedono un intervento. Al contrario, se il codice Python ci dà un'affidabilità del 90%, potremmo trovarci di fronte a un altro tipo di problema: forse il dataset è troppo omogeneo o troppo semplice, oppure vi è un **overfitting**, cioè il modello si adatta troppo ai dati di training perdendo capacità di generalizzare.
##### Progetto e anonimizzazione dei dati
Durante le riunioni, come quella con il professore Polimeni, stiamo lavorando su progetti che coinvolgono dati anonimizzati per analizzare alcune tipologie di patologie. Se chiediamo al sistema di fornire una predizione con un'affidabilità del 99%, dovremmo porci delle domande: un'accuratezza così alta può essere il risultato di un dataset che non presenta variazioni sufficienti. Questo ci porta a riflettere sull'importanza della qualità dei dati utilizzati e sull'effetto che possono avere sulle predizioni.
##### Filosofia dell'analisi e della progettazione
Al di là degli aspetti tecnici, è fondamentale sviluppare una **filosofia di analisi e progettazione**. Questo significa andare oltre la mera implementazione tecnica e capire a fondo le implicazioni del modello che stiamo utilizzando. Ad esempio, sapere che un **Random Forest** è un insieme di alberi decisionali che combinano diverse classificazioni attraverso meccanismi di mescolamento dei dati ci aiuta a comprendere meglio come funziona l'algoritmo e quando può essere utile applicarlo.
### Tecniche di classificazione e regole decisionali
Durante il processo di classificazione, ci sono diverse tecniche che possiamo utilizzare. Le **reti bayesiane**, le **reti neurali artificiali** e le **Support Vector Machines (SVM)** sono tutte metodologie che offrono soluzioni diverse a problemi simili, ognuna con i propri punti di forza. Approfondiremo brevemente ciascuna di queste tecniche per capire quando e come applicarle.
## Introduzione alle reti neurali artificiali
Le **reti neurali artificiali (ANN)** sono spesso considerate come una "black box" a causa della loro complessità interna. Funzionano in modo simile al cervello umano, processando segnali in ingresso per attivare determinati comportamenti. Questi segnali possono essere di natura interna o esterna: ad esempio, la percezione di un dolore fisico può indurci a reagire, mentre segnali esterni come la temperatura possono influenzare il nostro comportamento.
### Percezione e reattività
La percezione dei segnali è fondamentale per il funzionamento delle reti neurali, così come lo è per il cervello umano. I segnali che percepiamo, come il dolore, la temperatura o la vista, influenzano il nostro modo di reagire all'ambiente circostante. Ad esempio, il dolore è un segnale molto forte che ci spinge ad agire immediatamente. Allo stesso modo, una rete neurale artificiale utilizza i segnali in ingresso per determinare il comportamento di output.
### Importanza della vista e degli altri sensi
Tra tutti i sensi, la **vista** è probabilmente quello su cui ci affidiamo di più per navigare nel mondo. Tuttavia, altri sensi come l'olfatto e il tatto giocano ruoli importanti in specifiche situazioni. Ad esempio, alcuni animali utilizzano fortemente l'olfatto durante l'accoppiamento. Anche se nell'essere umano l'olfatto è meno sviluppato, ha ancora un ruolo nella memoria: l'odore della tequila, per esempio, può richiamare alla mente esperienze passate.
#### Influenza dei segnali e reazione comportamentale
Quando percepiamo un segnale, come un odore o un suono, la nostra reazione è immediata e dipende dalla velocità e dal peso con cui questi segnali ci arrivano. Per esempio, potremmo non sopportare un odore forte come quello del formaggio in frigo, al punto che ci impedisce di fare azioni semplici come prendere l'acqua. I segnali che riceviamo non sono solo sensoriali, ma anche combinati tra loro, influenzando e attivando un comportamento specifico.
### Velocità di percezione e azione
Un esempio comune di velocità di percezione riguarda il modo in cui vediamo prima un lampo e solo successivamente sentiamo il tuono, a causa della differente velocità di propagazione della luce rispetto al suono. Questa differenza può anche essere utilizzata per calcolare la distanza di un temporale, misurando il tempo tra il lampo e il tuono. Questo concetto di velocità di percezione si collega direttamente alla nostra capacità di reazione, che può essere allenata, come nel caso dei piloti di Formula 1, la cui reattività è notevolmente più veloce rispetto a quella di una persona comune.
#### Collegamento con le reti neurali artificiali
Le **reti neurali artificiali** (Artificial Neural Networks, ANN) cercano di simulare questo comportamento umano, dove i segnali in ingresso attivano un certo comportamento. Ogni input, rappresentato da valori come $x_1, x_2, x_3$, può attivare o meno un neurone della rete. Questi neuroni agiscono come percettori che ricevono segnali e decidono se trasmetterli o bloccarli. Questa trasmissione o non trasmissione di informazioni è, a sua volta, una forma di informazione.
#### Combinazione dei segnali e output
Immaginiamo la rete neurale come una **black box** composta da nodi o "interruttori" che, combinandosi tra loro, generano un output. I segnali in ingresso vengono processati e, in base a come i neuroni si attivano, producono un determinato risultato. In questa fase, stiamo di fatto addestrando la rete neurale: raccogliamo i segnali in ingresso, osserviamo l'output prodotto e lo utilizziamo per migliorare il modello. Questo processo di addestramento è essenziale per far sì che la rete apprenda dai dati e migliori nel tempo.
#### Feedback e reti feed-forward
Le **reti neurali con feedback** o **feed-forward network** funzionano prendendo l'output generato e reintroducendolo come input nel sistema. In questo modo, la rete apprende continuamente dai risultati precedenti. Questo processo permette alla rete di migliorare le proprie previsioni e di adattarsi a nuovi dati. La combinazione dei segnali ricevuti, elaborati e trasmessi all'interno della rete si traduce in una **sommatoria** di informazioni, che viene poi utilizzata per ottenere un comportamento finale o una decisione.
#### Machine learning e simulazione del comportamento
L'obiettivo dei **computer scientist** è quello di simulare questi comportamenti naturali attraverso algoritmi di machine learning. Si cerca di creare codici in grado di imitare il processo di percezione e reazione, come avviene nelle reti neurali. Una volta scritto il codice, lo si utilizza per addestrare la rete con un insieme di dati in ingresso, affinché possa apprendere come rispondere ai segnali in modo più accurato. Questo processo di **addestramento** è fondamentale per lo sviluppo di modelli di machine learning efficienti.
#### Comprendere la rete neurale: sistema di moduli interconnessi
Non bisogna vedere le reti neurali come delle "black box" misteriose, ma piuttosto come una serie di piccoli moduli che ricevono segnali e si attivano in base a essi. Ogni modulo (neurone) risponde a un determinato tipo di segnale, come la vista che reagisce alla luce o l'udito che risponde al suono. Successivamente, c'è un sistema di elaborazione centrale che combina le reazioni di vari sensi, generando un comportamento complesso e differenziato in base alla combinazione di input ricevuti.
#### Testare e addestrare la rete neurale
Una volta che comprendiamo questo meccanismo, possiamo creare modelli di machine learning che simulano questo comportamento. Addestriamo la rete neurale fornendole segnali di ingresso, osservando le risposte in uscita e migliorando continuamente il modello in base ai risultati ottenuti. Il processo di addestramento e feedback porta alla creazione di una **rete neurale feed-forward**, dove gli input vengono processati e l'output viene continuamente raffinato.
#### Evoluzione delle reti neurali e intelligenza artificiale
Il concetto di **neural network** non è affatto recente. Similmente, l'idea di **intelligenza artificiale** (IA) non è qualcosa nata nel 2008. In realtà, le basi dell'IA si trovano già nelle opere di pionieri come **Alan Turing**, che nel secolo scorso ha esplorato le possibilità di macchine intelligenti. Quindi, perché oggi vediamo un'accelerazione così rapida nello sviluppo dell'IA? La risposta risiede in due fattori chiave: la crescente **capacità computazionale** e la **quantità di dati** disponibili.
##### Capacità computazionale e dai
Le moderne IA sono alimentate da computer con una potenza di calcolo senza precedenti, permettendo l'elaborazione di enormi quantità di dati. Questa maggiore disponibilità di dati, unita alla capacità di elaborazione più veloce, consente di eseguire analisi e predizioni in tempi sempre più ridotti. Ad esempio, servizi come **Google Gmail** raccolgono dati dal 2000, e la nostra crescente interazione con queste piattaforme genera informazioni preziose sulle nostre abitudini, i nostri movimenti e i nostri comportamenti. L'analisi di questi dati su uno spettro temporale più ampio permette di individuare tendenze e tracce comportamentali con maggiore precisione.
##### Analisi delle abitudini e potenza di calcolo
Quando osserviamo le nostre abitudini su una finestra temporale più ampia, riusciamo a vedere schemi comportamentali che altrimenti non sarebbero evidenti. L'enorme quantità di dati generati quotidianamente viene memorizzata e analizzata, consentendo alle IA di fare previsioni con una velocità e una precisione impensabili fino a pochi anni fa. La disponibilità di strumenti come **Twitter** o **Instagram** rende l'accesso alle informazioni immediato, una differenza sostanziale rispetto ai tempi in cui si utilizzavano strumenti più lenti come **Netscape** su vecchi sistemi Linux.
##### Applicazioni rapidi e modelli biologici
La combinazione di una maggiore capacità di calcolo e la disponibilità immediata di dati permette di applicare rapidamente modelli avanzati di IA a vari campi, incluse applicazioni biomediche. In questo contesto, si cerca spesso di simulare il comportamento di sistemi biologici, come i neuroni. Un neurone ha due principali funzioni: **percezione** e **trasmissione** delle informazioni. Quando un neurone percepisce un segnale, attiva un processo chimico che consente la trasmissione di quel segnale ad altri neuroni. Questa trasmissione è il cuore del funzionamento di una rete neurale.
##### Simulazione del comportamento neurale
L'obiettivo di molti ricercatori è riuscire a simulare questo comportamento naturale dei neuroni nelle reti neurali artificiali. Per farlo, è necessario comprendere come avvengono i **tempi di comunicazione** all'interno di una rete neurale e come i segnali vengono trasmessi tra i nodi. Ogni nodo della rete riceve informazioni da diversi livelli, e questi segnali devono essere elaborati con **tempi di reazione** simili affinché il sistema funzioni in modo coerente.
##### Tempistiche e reti neurali artificiali
Un aspetto cruciale nella progettazione di reti neurali è la **tempistica di risposta**. Ogni segnale percepito dalla rete deve essere elaborato in tempi simili per garantire una corretta sommatoria delle informazioni. Se i tempi di reazione tra i vari segnali differiscono troppo, il nodo responsabile della sommatoria potrebbe non riuscire a elaborare correttamente le informazioni, compromettendo l'efficacia della rete stessa.
#### Gestione dei ritardi e peso dei segnali
In una **rete neurale artificiale**, i segnali arrivano spesso con un leggero ritardo. Quando un nodo riceve un segnale in ritardo rispetto agli altri, ci sono due possibili soluzioni: possiamo o aggiungere dei ritardi artificiali agli altri segnali per compensare, oppure considerare questo segnale come un'informazione da moltiplicare o ponderare diversamente. Le fasi da simulare includono l'attivazione e l'inibizione dei segnali: quando un segnale arriva, può attivare un nodo o impedirne l'attivazione. Questo comportamento è simile a quello dell'**elettromagnetismo**, dove la combinazione di forze e energia genera oscillazioni o vibrazioni che trasmettono informazioni.
### Oscillazione e simulazione dei segnali
Un esempio chiaro è il comportamento dei dispositivi piezoelettrici. Questi dispositivi, quando sottoposti a tensione, generano oscillazioni meccaniche. Pensiamo, ad esempio, all'orologio al **quarzo**, che utilizza una piccola vibrazione per mantenere il tempo preciso. Allo stesso modo, in una rete neurale, i segnali attivano i nodi e vengono combinati per produrre un output, proprio come i dispositivi piezoelettrici generano oscillazioni.
### Funzionamento meccanico dei nodi in una rete neurale
Un **nodo** in una rete neurale può essere paragonato al funzionamento meccanico di una **cassaforte a combinazione**. Solo quando i bilancieri interni sono nella giusta posizione, la cassaforte si apre. Allo stesso modo, i nodi in una rete neurale si attivano solo quando ricevono una combinazione corretta di segnali in ingresso. Questi segnali non sono elettrici ma dati che, combinati insieme, portano all'attivazione del nodo e all'elaborazione di un'informazione successiva.
#### Calcolatrici meccaniche: analogia con le reti neurali
Le prime **calcolatrici meccaniche** funzionavano in modo simile. Quando inserivi due numeri, per esempio 2 + 3, venivano attivati meccanismi interni che fisicamente sollevavano lamelle corrispondenti ai numeri inseriti. Una volta premuto "uguale", i meccanismi si combinavano per fornire il risultato. Le **reti neurali** moderne funzionano in modo analogo, combinando segnali in ingresso per produrre un'uscita: questi segnali attivano nodi interni, che possono poi trasmettere informazioni a livelli successivi.
### Apprendimento nelle reti neurali
Il cuore di una rete neurale è la sua capacità di apprendere dalle **combinazioni di segnali** che riceve in ingresso. Non è importante conoscere il significato semantico dei dati, quanto piuttosto l'abilità della rete di apprendere le relazioni tra i segnali per produrre un'uscita accurata. Più una rete è in grado di apprendere queste combinazioni, più sarà efficace nel suo compito di classificazione o previsione.
### Applicazioni mediche delle reti neurali
Nel campo medico, quando si utilizza un **classificatore basato su reti neurali** per diagnosticare o predire malattie, è fondamentale capire cosa succede nel processo di classificazione. I medici hanno il diritto di conoscere il funzionamento interno della rete e di interpretare i risultati. La rete neurale prende decisioni sulla base dei dati di input e, attraverso l'apprendimento, cerca di avvicinarsi il più possibile alla realtà. Tuttavia, come con qualsiasi strumento diagnostico, è essenziale un controllo umano per garantire che la rete stia funzionando correttamente e che le sue decisioni siano affidabili.
#### Meccanismi di risoluzione dei nodi di una rete neurale
Un esempio semplice di funzionamento dei nodi in una **rete neurale** potrebbe essere associato a un meccanismo di **risoluzione** che somma le informazioni in ingresso. Da questa somma, il nodo può produrre un'uscita a **gradino**. Questa uscita rappresenta una funzione che, in base a una soglia, restituisce un valore binario, come "sì" o "no" (vero o falso). Se il nodo genera una risposta come "sano-malato", possiamo prendere questa uscita e passarla come ingresso a un ulteriore livello della rete neurale. Questo processo è noto come **cascata**, dove le informazioni viaggiano tra più livelli.
#### Propagazione a cascata nelle reti neurali
Nel meccanismo a cascata, l'uscita di un nodo in un livello viene passata come input a un nodo del livello successivo. Maggiore è il numero di livelli, più la rete neurale riesce a rappresentare pattern complessi, aumentando così la sua **performance**. Tuttavia, esiste un punto critico in cui l'aggiunta di ulteriori livelli non apporta benefici significativi in termini di miglioramento delle prestazioni.
#### Strato intermedio e funzionamento nascosto
Uno degli aspetti più interessanti delle reti neurali è il funzionamento dello **strato intermedio** o **strato nascosto**. Questo livello non è visibile direttamente, ma è dove avviene la vera elaborazione delle informazioni. I risultati dei nodi degli strati precedenti vengono combinati e passati a quelli successivi. Per esempio, l'input $x_1$ attiva una funzione in un nodo e l'uscita di quel nodo alimenta altri tre successivi. 
Lo stesso vale per $x_2$, che alimenta tre nodi al livello successivo. 
Questo processo di **combinazione delle uscite** permette alla rete di creare rappresentazioni sempre più complesse e utili per risolvere problemi di classificazione o predizione. 
#### Modelli dei nodi e funzione di attivazione
Quando modelliamo i nodi in una rete neurale, possiamo utilizzare funzioni semplici o complesse per determinare l'uscita del nodo. Ad esempio, un nodo $x_1$ può essere rappresentato da una funzione gradino semplice
La funzione gradino può essere definita come:

$$
f(x) = 
\begin{cases} 
1 & \text{se } x > 0 \\
-1 & \text{se } x \leq 0
\end{cases}
$$Questa funzione fornisce un'informazione binaria che dipende dal segnale di ingresso. Tuttavia, in alcune situazioni, una funzione non lineare potrebbe essere più adatta. L'idea è di utilizzare nodi che implementino **funzioni semplici**, ma che, combinati, possano risolvere problemi più complessi.
##### Complessità dei nodi e funzioni non lineari
La difficoltà maggiore nella progettazione delle reti neurali risiede nel modo in cui modelliamo i singoli nodi, soprattutto quando si tratta di usare funzioni più complesse rispetto a semplici funzioni lineari. Ad esempio, possiamo usare funzioni **non lineari** per risolvere problemi più intricati e ottenere migliori prestazioni complessive. L'obiettivo rimane quello di mantenere i nodi e le loro funzioni di attivazione il più semplice possibile, garantendo al contempo che la rete nel suo complesso possa apprendere dalle combinazioni di dati in ingresso.
