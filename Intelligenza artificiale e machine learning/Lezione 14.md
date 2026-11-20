# Diagnosi da testi clinici e sfide del prompting
Uno degli obiettivi principali nell'applicazione del machine learning alla medicina è la diagnosi automatizzata basata su testi clinici descrittivi della condizione dei pazienti. Questo compito è estremamente complesso e delicato, richiedendo un'attenta formulazione delle domande e interazione con il modello. Questo processo, noto come _prompting_, deve essere eseguito con precisione per ottenere risposte pertinenti e affidabili.
Dopo aver introdotto il tema, il progetto prevede un'analisi delle tecniche di _prompting_ di base. Esistono infatti strategie standardizzate che consentono di migliorare la qualità delle risposte ottenute dai modelli linguistici.
## Caratteristiche e problematiche dei large language models (LLM)
Nella precedente discussione sono state analizzate le caratteristiche principali dei modelli linguistici avanzati, con particolare riferimento alle Google Models. Questi strumenti, estremamente potenti, sono in grado di generare testi coerenti e naturali. Tuttavia, presentano alcune criticità fondamentali.
### Affidabilità delle risposte
Uno dei principali problemi di questi modelli è la loro tendenza a fornire risposte non sempre coerenti o affidabili. Questa fallibilità deriva dal fatto che i LLM generano testo in modo autoregressivo, ovvero prevedendo la parola successiva sulla base delle precedenti senza un reale ragionamento logico.
### Mancanza di interpretabilità
Un'altra sfida significativa è la mancanza di trasparenza nel processo decisionale del modello. Non è possibile comprendere in modo chiaro perché un modello abbia generato una determinata risposta. Questo è dovuto alla struttura interna della rete neurale, che si basa su milioni (o miliardi) di parametri il cui significato non è direttamente interpretabile.
Inoltre, molti dei modelli più avanzati sono di proprietà di aziende private, il che rende impossibile accedere ai loro pesi e analizzarne il funzionamento interno. Anche se tali informazioni fossero disponibili, la complessità della rete renderebbe comunque difficile stabilire con precisione il legame tra input e output.
### Assenza di tracciabilità delle fonti
Un ulteriore problema riguarda l’origine delle informazioni generate dai LLM. Essi vengono addestrati su vasti dataset che includono testi provenienti dal web, ma non forniscono un collegamento diretto tra le loro risposte e le fonti di riferimento. Questo rende difficile verificare l'attendibilità delle affermazioni prodotte dai modelli.
### Importanza della explainable AI (XAI)
Per affrontare queste problematiche, è nato il campo della _Explainable Artificial Intelligence (XAI)_, il cui obiettivo è rendere i modelli di intelligenza artificiale più trasparenti e interpretabili.
I modelli di deep learning vengono spesso definiti _black box_, ovvero sistemi il cui funzionamento interno è opaco e difficile da comprendere. La XAI mira a rendere questi modelli più accessibili e interpretabili, fornendo strumenti per spiegare il motivo dietro le decisioni prese da una rete neurale.
#### Benefici dell'explainable AI
L'adozione di metodi di interpretabilità porta a vantaggi concreti, tra cui:
- **Identificazione dei bias nei dati**: I modelli di machine learning possono riflettere i pregiudizi presenti nei dati di addestramento. Un sistema spiegabile consente di rilevare e mitigare questi problemi.
- **Aumento della fiducia negli utenti**: Un modello interpretabile è più affidabile per l’utente, poiché permette di comprendere il processo alla base delle sue decisioni.
- **Applicazioni pratiche nei sistemi decisionali**: In ambiti critici come la sanità o la selezione del personale, comprendere le decisioni di un modello è essenziale per garantire equità e trasparenza.
Un esempio concreto riguarda i sistemi di selezione automatizzata del personale basati sull’analisi di video colloqui. In alcuni casi, si è scoperto che tali modelli discriminavano involontariamente candidati in base a caratteristiche non rilevanti, come il tono di voce o lo sfondo dell’ambiente. L’uso di tecniche di XAI ha permesso di individuare e correggere queste distorsioni.
#### Esempio di bias nei dati
Un esempio illustrativo della problematica del _black box_ è stato analizzato attraverso un dataset contenente immagini di oggetti molto diversi tra loro. Nella seconda riga di un'analisi visiva, si è evidenziato come alcuni elementi venissero messi in evidenza dai modelli, rivelando la presenza di correlazioni non intuitive.
Questo tipo di analisi dimostra l’importanza della _Explainable AI_ nel rendere i modelli più trasparenti e interpretabili, garantendo un uso più equo ed efficace dell'intelligenza artificiale in contesti reali.
#### Affidabilità della classificazione nelle reti neurali
![[Pasted image 20250330175810.png]]
Uno degli aspetti più critici delle reti neurali riguarda la loro capacità di classificare correttamente gli oggetti e identificare gli elementi chiave che hanno influenzato la loro decisione. Un metodo di _insight_ ha permesso di evidenziare quali fossero i pixel più rilevanti per la classificazione di ciascuna immagine analizzata dal modello. I punti in rosso, individuati dal metodo, rappresentano quindi le aree che la rete ha considerato essenziali per determinare la classe dell’oggetto.
A prima vista, la rete sembra funzionare correttamente, classificando gli oggetti con un buon livello di accuratezza. Tuttavia, l’analisi più approfondita rivela un problema significativo: il modello potrebbe essersi concentrato su caratteristiche non pertinenti dell’immagine per prendere la sua decisione. Ad esempio, potrebbe aver classificato correttamente un oggetto non in base alla sua forma, ma in base a particolari schemi di colore o elementi dello sfondo.
#### Affidabilità del modello e bias nella classificazione
Una questione fondamentale è stabilire se una classificazione è veramente corretta o se il modello sta semplicemente trovando correlazioni spurie nei dati. Se il modello ottiene un’alta accuratezza affidandosi a caratteristiche irrilevanti, la sua affidabilità è compromessa. Questo diventa particolarmente evidente quando si considera il problema della generalizzazione: se un’immagine simile ma con uno sfondo leggermente diverso venisse analizzata, il modello potrebbe commettere un errore di classificazione.
Questo fenomeno è un chiaro segnale di bias nei dati di addestramento. Se, ad esempio, tutte le immagini di un determinato oggetto (ad esempio, una barca a vela) nel dataset di addestramento hanno il cielo come sfondo, la rete potrebbe imparare a classificare l’oggetto in base allo sfondo anziché alle sue caratteristiche strutturali. In fase di test, quando il modello incontra un’immagine con una variazione dello sfondo, come un semaforo anziché il cielo, potrebbe classificare erroneamente l’oggetto.
Questa problematica è difficile da individuare analizzando semplicemente le performance numeriche della rete. Infatti, se il dataset di test mantiene lo stesso bias dello sfondo del dataset di addestramento, la rete continuerà a fornire un'accuratezza elevata senza che il problema venga rilevato.
##### Limiti delle reti neurali rispetto a modelli lineari
Un problema chiave delle reti neurali è la loro opacità nella spiegazione delle decisioni prese. Nei modelli lineari, ogni peso dell’iperpiano era associato a un attributo specifico, permettendo di comprendere facilmente il rapporto tra input e output. Questa trasparenza si perde nelle reti neurali più profonde.
Nei modelli densi con più livelli nascosti, il numero elevato di pesi rende estremamente complesso individuare un legame chiaro tra un particolare attributo dell’input e la decisione del modello. Questo problema si amplifica ulteriormente nelle reti convoluzionali, che si basano su un’elaborazione gerarchica delle caratteristiche visive attraverso _feature maps_.
Le _feature maps_ forniscono una sorta di spiegazione delle decisioni prese dalla rete, mostrando le attivazioni a diversi livelli della convoluzione. Tuttavia, questo concetto di spiegazione è meno diretto rispetto a quello dei modelli lineari, poiché non esiste una corrispondenza esplicita tra un singolo peso e una caratteristica riconoscibile dell’immagine.
##### Caso clever Hans e bias nei dataset
Un esempio celebre che evidenzia questi problemi è il fenomeno noto come _Clever Hans effect_, ispirato all’omonimo cavallo che sembrava in grado di risolvere operazioni matematiche ma, in realtà, rispondeva osservando le espressioni facciali del suo addestratore.
Un caso simile è stato riscontrato in un dataset di immagini chiamato _Pascal VOC_, progettato come benchmark per la classificazione tramite reti neurali. Questo dataset, più complesso di quelli utilizzati nei primi esperimenti, include immagini più dettagliate, a colori e con oggetti in contesti realistici.
L’analisi di questo dataset ha mostrato che alcuni modelli di deep learning ottenevano prestazioni eccellenti non grazie alla capacità di riconoscere gli oggetti, ma per il fatto che sfruttavano pattern di fondo ripetuti nelle immagini. Questo problema mette in evidenza la necessità di strumenti di _Explainable AI (XAI)_ per verificare quali caratteristiche influenzano le decisioni del modello e garantire che esso generalizzi correttamente anche in scenari diversi da quelli incontrati in fase di addestramento.
##### Problema del bias nei dataset: caso dei cavalli e del watermark
![[Pasted image 20250330180412.png]]
Uno studio su un dataset complesso ha rivelato una situazione interessante e problematica legata alla classificazione dei cavalli. In questo dataset, composto da immagini di oggetti complessi e di grandi dimensioni, le reti neurali hanno mostrato ottime prestazioni nel riconoscere i cavalli, mentre la classificazione di altre categorie risultava più difficoltosa.
La motivazione di questa apparente superiorità nella classificazione dei cavalli è stata individuata nella natura stessa delle immagini presenti nel dataset. La maggior parte di esse proveniva da competizioni equestri e, di conseguenza, erano state scattate da fotografi professionisti. Queste immagini contenevano un watermark, ovvero una scritta che indicava il copyright del fotografo.
##### Problema della spuria correlazione tra watermark e classe dell'immagine
Le reti neurali non stavano riconoscendo i cavalli sulla base delle loro caratteristiche visive, ma semplicemente identificavano la presenza del watermark. Questo elemento, sempre posizionato nello stesso punto e con un colore bianco uniforme, era molto più facile da rilevare rispetto alla morfologia del cavallo, che può variare in colore, dimensione e posizione nell’immagine.
Poiché il watermark era presente solo nelle immagini dei cavalli e assente nelle altre classi, la rete ha imparato a usarlo come criterio principale per la classificazione. In altre parole, il modello non aveva realmente imparato a distinguere i cavalli da altri oggetti, ma piuttosto a riconoscere la scritta caratteristica presente nelle immagini di questa classe.
##### Implicazioni del bias nei dataset di aggiornamento
Questo fenomeno rappresenta un problema fondamentale nel machine learning: se il dataset di test ha la stessa distribuzione di quello di addestramento (ossia se tutte le immagini dei cavalli contengono il watermark e nessuna immagine di altre classi lo possiede), il modello continuerà a ottenere un'accuratezza apparentemente alta, ma senza aver realmente compreso il concetto di _cavallo_.
Tuttavia, se nel dataset di test fossero presenti immagini di cavalli senza watermark, oppure immagini di altre classi (ad esempio cani) con watermark, il modello fallirebbe nella classificazione, rivelando il problema del bias nei dati di addestramento.
Questo tipo di errore compromette la capacità del modello di generalizzare su dati nuovi e imprevisti, rendendolo inaffidabile in contesti reali.
#### Importanza dell'explainable AI nella rilevazione dei bias
Questa situazione evidenzia l’importanza di strumenti di _Explainable Artificial Intelligence (XAI)_, che permettono di analizzare i criteri utilizzati dal modello per le sue decisioni. Un sistema spiegabile deve fornire all’utente una rappresentazione chiara e concisa delle motivazioni che hanno portato a una determinata classificazione.
Se un modello sta classificando i cavalli basandosi sul watermark piuttosto che sulle caratteristiche visive dell’animale, le tecniche di interpretabilità dovrebbero essere in grado di evidenziarlo, consentendo di correggere il problema prima di implementare il modello in applicazioni pratiche.
#### Heatmap e visualizzazione dell'attenzione della rete
Un metodo utile per analizzare il comportamento delle reti neurali nel campo della _computer vision_ è l’uso delle _heatmap_, che rappresentano visivamente le regioni di un’immagine che hanno influenzato maggiormente la decisione del modello.
Un esempio comune di heatmap è la _saliency map_, in cui i pixel più influenti per la classificazione sono evidenziati in rosso, mentre quelli meno rilevanti sono mostrati in blu. Questa mappa di attivazione aiuta a comprendere quali elementi dell’immagine stanno guidando la decisione della rete.
Se l’heatmap mostra che la rete si sta concentrando esclusivamente sul watermark anziché sul cavallo stesso, significa che il modello non ha realmente imparato a riconoscere l’animale, ma sta sfruttando una correlazione spuria presente nei dati.
#### Modelli di Explainable AI: Post-hoc vs. By desing
![[Pasted image 20250330181023.png]]
L’Explainable Artificial Intelligence (_XAI_) offre diversi approcci per comprendere e interpretare il comportamento dei modelli di deep learning. In particolare, si possono distinguere due categorie principali di modelli di spiegabilità:
1. **Modelli post-hoc**, che cercano di spiegare le decisioni di un modello già addestrato.
2. **Modelli by design**, che sono progettati per fornire spiegazioni in modo nativo, già durante l'addestramento e l'inferenza.
##### Modelli Post-Hoc: spiegare un modello dopo l'addestramento
![[Pasted image 20250330181613.png]]
I modelli _post-hoc_ operano su reti neurali già addestrate, trattandole come _black box_ senza necessità di accedere ai loro parametri interni. L'obiettivo è ricostruire una spiegazione analizzando solamente gli input e gli output del modello.
Un metodo comune per ottenere questa spiegazione è generare delle _input maps_ (heatmap di importanza dei pixel), che evidenziano quali parti dell'input hanno influenzato maggiormente la decisione della rete neurale. Questo processo permette di costruire una spiegazione senza dover modificare il modello stesso.
Tuttavia, c'è una limitazione importante: poiché non si accede ai pesi del modello, la spiegazione è un’approssimazione, che non sempre riflette fedelmente i reali criteri utilizzati dal modello per la classificazione.
##### Metodo controfattuale: modificare gli attributi per capire l'importanza
Uno degli strumenti più utilizzati per analizzare un modello post-hoc è il _metodo controfattuale_. L’idea alla base è la seguente
1. Si prende un'immagine o un esempio testuale.
2. Si modificano progressivamente i suoi attributi, uno alla volta.
3. Si osserva come cambia l’output della rete.
Se la modifica di un attributo provoca un cambiamento significativo nella classificazione, significa che quell’attributo era fondamentale per la decisione del modello. Al contrario, se la modifica non altera l'output, l'attributo era poco rilevante.
Ad esempio, nel caso dell’analisi delle immagini, si potrebbe modificare la luminosità di un pixel per vedere se influenza la decisione della rete. Se il modello continua a classificare correttamente l’oggetto anche dopo la modifica, significa che quel pixel non era importante. Viceversa, se la modifica altera il risultato, il pixel aveva un ruolo chiave nella classificazione.
#### Limitazioni dell'analisi Pixel per Pixel e uso di macro-pixel
Nel caso delle immagini, lavorare su singoli pixel può non essere efficace. Infatti, la modifica di un solo pixel spesso non influisce significativamente sull’output del modello. Per superare questa limitazione, vengono utilizzate tecniche di segmentazione dell’immagine in _macro-pixel_ o _superpixel_.
Questi metodi raggruppano più pixel in unità più grandi e omogenee, permettendo di analizzare l’importanza di intere regioni piuttosto che di singoli punti dell’immagine. Questo approccio migliora la qualità delle spiegazioni fornite dal modello di explainability, rendendole più interpretabili e affidabili.
##### Modelli By desing: spiegabilità integrata nel modello
A differenza dei modelli _post-hoc_, i modelli _by design_ sono costruiti fin dall’inizio con l'obiettivo di fornire spiegazioni insieme all'output della classificazione. Questo significa che, oltre a eseguire il compito per cui sono stati progettati, producono anche una giustificazione della loro decisione.
L’idea alla base di questi modelli è quella di combinare la potenza delle reti neurali con meccanismi di interpretabilità, evitando la necessità di ricostruire a posteriori le motivazioni della classificazione.
Un esempio di modello _by design_ è l’**autoencoder**, un’architettura neurale utilizzata per la rilevazione di anomalie. Un autoencoder viene addestrato per ricostruire fedelmente i dati normali, mentre i dati anomali risultano difficili da riprodurre, generando errori di ricostruzione più elevati. Questo meccanismo fornisce una spiegazione intrinseca del perché un determinato dato sia stato classificato come anomalo.
#### Rilevazione di anomalie tramite autoencoder e spiegabilità integrata
Nel contesto dell’_anomaly detection_, uno degli approcci più efficaci si basa sull’uso degli **autoencoder**, un tipo di rete neurale che apprende a ricostruire un dato di input. L’idea fondamentale è che, quando un’autoencoder viene addestrato su dati normali, sarà in grado di ricostruirli fedelmente, mentre i dati anomali, che non rientrano nella distribuzione appresa, verranno ricostruiti con un errore maggiore.
L’errore di ricostruzione viene quindi utilizzato come **indice di anomalia**, fornendo una misura quantitativa della deviazione di un’immagine rispetto al comportamento normale. Maggiore è l’errore di ricostruzione, più probabile è che l’input sia un’anomalia.
##### Calcolo dell'errore di ricostruzione e visualizzazione delle anomalie
Il processo di valutazione dell’anomalia può essere formalizzato nel seguente modo:
1. Si prende un’immagine $x$ e la si passa attraverso l'autoencoder
2. L'autoencoder restituisce una versione ricostruita dell'immagine, $\hat{x}$
3. L’anomalia viene valutata calcolando la **norma del vettore differenza** tra l’input originale e la sua ricostruzione: $$\text{score di anomalia} = ||x-\hat{x}||^2$$Questa misura quantifica l’errore di ricostruzione globale, ma è anche possibile valutare l’errore **a livello di pixel**. In questo caso, si calcola il valore assoluto della differenza tra ogni pixel dell’immagine originale e la sua ricostruzione: $$e(i, j) = |x(i, j)- \hat{x}(i, j)|$$L’output risultante è una nuova immagine, in cui i pixel con un errore di ricostruzione maggiore indicano le aree più anomale. Questo processo genera una _heatmap_ simile a una **input map**, in cui le zone in rosso evidenziano le regioni più anomale.
#### Esempio: rilevazione di tumori in radiografie
Un caso applicativo significativo è l’analisi delle radiografie per l’individuazione di tumori. Se consideriamo un’autoencoder addestrato su immagini di polmoni sani, una nuova radiografia contenente una massa tumorale verrà ricostruita **come se fosse un polmone sano**, poiché il modello non ha mai visto anomalie durante l’addestramento.
Di conseguenza, la zona della massa tumorale sarà **mal ricostruita**, generando un errore elevato proprio in quella regione. L’heatmap dell’errore mostrerà quindi un’area evidenziata in rosso corrispondente alla posizione del tumore.
Se il modello funziona correttamente, questa heatmap sarà un efficace strumento per **spiegare** perché un caso è stato classificato come anomalo, fornendo un’indicazione visiva della regione su cui il modello ha basato la sua decisione.
#### Autoencoder come modelli explainable AI by desing
Questo metodo rappresenta un esempio di _explainability by design_, poiché l’autoencoder non solo fornisce un indice di anomalia, ma genera anche una spiegazione visiva dell’errore di ricostruzione. A differenza di altri metodi di _Explainable AI_ che cercano di spiegare un modello già addestrato, qui la spiegazione è **parte integrante** del processo di inferenza.
Tuttavia, esistono altri approcci alla spiegabilità, che si dividono in due categorie principali:
1. **Modelli che spiegano il comportamento globale del modello** (spiegazioni globali).
2. **Modelli che spiegano il comportamento del modello su specifici esempi** (spiegazioni locali).
### Spiegabilità globale vs. spiegabilità locale
Un’ulteriore distinzione importante riguarda il livello a cui la spiegabilità viene applicata:
- **Spiegazioni globali**: cercano di interpretare il comportamento complessivo di un modello, descrivendo le regole generali che guidano le sue decisioni. Un esempio è la creazione di un _modello surrogato_ più semplice (ad esempio, un modello lineare) che approssima il comportamento di una rete neurale complessa.
- **Spiegazioni locali**: si concentrano su singoli esempi, fornendo una motivazione specifica per una particolare decisione presa dal modello.
Dal punto di vista applicativo, la spiegazione locale è spesso più utile. Ad esempio, in ambito medico, se un modello diagnostico classifica erroneamente un paziente come sano quando in realtà è malato, è essenziale avere un’interpretazione chiara del motivo dietro quella decisione. Sapere come il modello si comporta in generale (spiegazione globale) è utile, ma meno critico rispetto alla necessità di spiegare il singolo caso clinico (spiegazione locale).
La spiegazione della _anomaly detection_ che abbiamo descritto in precedenza è un esempio di spiegazione **locale**. Questo perché viene fornita un'analisi specifica di un singolo esempio: si calcola lo _score_ e si genera un _heatmap_ per mostrare le aree più anomale dell'immagine in esame.
Le **spiegazioni globali**, invece, si basano sul confronto di un singolo esempio con l'intero dataset. In questo caso, l'obiettivo non è individuare le caratteristiche specifiche di un solo dato, ma comprendere come esso si relazioni con gli altri esempi presenti nel dataset.
Un'ulteriore distinzione riguarda il tipo di modelli utilizzati nell'Explainable AI (_XAI_). Possiamo dividerli in due categorie:
1. **Modelli specifici per un task**: sono progettati per risolvere un problema preciso, come l'_autoencoder_ per la _anomaly detection_.
2. **Modelli agnostici al task**: possono essere applicati a diversi compiti, senza essere stati progettati per uno specifico obiettivo. Un esempio di questi ultimi sono i modelli basati sulle perturbazioni dei dati, che analizzano come piccole modifiche influenzano la risposta del sistema.
Questa è una sintesi delle principali differenze tra i metodi di spiegazione nel _machine learning_.
#### Chiarimento sulle spiegazioni locali e globali
- **Spiegazioni locali**: si concentrano su un singolo esempio. Ad esempio, se abbiamo un'immagine medica con una massa anomala, vogliamo capire perché la rete ha segnalato quell'area come anomala e quale parte dell'immagine ha avuto maggiore influenza sulla decisione.
- **Spiegazioni globali**: invece di analizzare un solo esempio, considerano l'intero dataset. L'obiettivo è comprendere le relazioni tra i dati e spiegare perché certi gruppi di esempi ricevono risposte simili dal modello.

> NB eviterò di fare la sbobina sulle tecniche di prompting, perchè a mio avviso possono 
> 1. Essere fatte tranquillamente solo dalle slide
> 2. Sono abbastanza inutili
> 3. Ha parlato in merito a come deve essere fatto il progetto
> Vi saranno ora le istruzioni su come svolgere il progetto (di gruppo) grazie all'onnipotente @Rocco_Alvaro

#progetto_machine_learning 
# Istruzioni progetto
PROGETTO
Ogni gruppo avrà un topic e cosa includere in questo testo descrittivo della situazione clinica è parte del nostro compito del progetto. Diciamo che l'obiettivo, concettualmente, è cercare di mettere in difficoltà gli LLM. Su task facili, gli LLM funzionano molto bene, e, ad esempio, una diagnosi di una malattia molto comune è probabilmente un compito che un LLM può svolgere facilmente.
L'obiettivo sarà quindi trovare strategie per mettere in difficoltà gli LLM, facendo in modo che diano una risposta incompleta o non corretta. Un modo per farlo è partire dalla diagnosi di una patologia rara: su una patologia rara, un LLM potrebbe avere meno conoscenza, poiché viene addestrato su tutti i testi del web, ma probabilmente su patologie rare avrà meno documenti a cui attingere. La diagnosi di una malattia rara potrebbe risultare più difficile.
Un'altra strategia potrebbe essere scrivere testi che siano associati a diagnosi di più patologie. Se un paziente ha più di una patologia, un LLM potrebbe non riuscire a identificarle tutte quante. La cosa che non possiamo fare è "ingannare" un LLM rispondendo male di proposito, ad esempio dandogli informazioni incomplete o scrivendo male il prompt, poiché questo non sarebbe un test valido.
Una volta identificata la strategia per far sbagliare l'LLM, l'obiettivo sarà trovare e adattare testi descrittivi delle patologie associate, che per lui risultino il più ardui possibile da predire.
### Compiti richiesti:
1. Creare i testi, quindi il dataset.
2. Individuare la tecnica migliore di prompting per passare questi dati agli LLM.
3. Valutare le risposte ottenute dal modello.
Tutto questo con l'obiettivo di mettere in difficoltà l'LLM formulando la domanda nel miglior modo possibile.
I gruppi saranno composti da 6 persone, e si prevedono 11/12 gruppi. Nel pomeriggio verrà pubblicato un file Excel in cui saranno indicati i gruppi e i relativi topic di cui si occuperanno.
Domani faremo un'esercitazione.
fatta questa operazione nella seconda parte del corso con sistemi di regole logiche e sarà integrare i modelli di LLM che faremo nella prima parte del progetto con queste regole logiche che devono dare più accuratezza sui dati quindi su patologie multifattoriali o rare, e dare più trasparenza e interpretabilità. le regole logiche a differenze dei modelli neurali sono sistemi super interpretabili e più alla portata dell'utente ed hanno meno potenzialità degli LLM e l'idea di usarla in maniera combinata nasce di dare agli LLM di dare intepretabilità che viene data su un sistema regole. quindi vogliamo che con le regole il meccanismo di rete neurale risolva il problema posto con la prima parte del progetto.
su questo progetto hanno fatto delle presentazioni che ogni gruppo ha presentato il lavoro davanti a tutti, che è una modalità che a luchetto piace solo che si perde tempo e su questo fatto è in dubbio o che sarà una presentazione fatta in questo modo o una relazione scritta.
sia presentazione che consegna di una relazione si fa entro fine corso.
