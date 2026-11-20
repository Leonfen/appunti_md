Lezione 13 - 25.03.2025
##### ARCHITETTURE RETI NEURALI AVANZATE

Per l'anomaly detection useremo delle reti neurali avanzate, più complesse di quelle viste nelle precedenti lezioni. Le anomalie hanno 2 caratteristiche: rare[^1] ed eterogenee. Sono osservazioni che si differenziano così tanto dalle informazioni che si vogliono analizzare da far sospettare della loro presenza nel dataset. 
![[Pasted image 20250401102153.png]]
Ci sono tre tipi di anomalie:
- **puntuali** (valori lontani dalla distribuzione generale dei dati)[^3]
- **di gruppo**, ovvero un sottoinsieme dei dati tutti simili nel tipo di anomalia[^2]
- **contestuale**, in cui l'anomalia è rapportabile solo nel contesto del sottoinsieme di informazioni di appartenenza (il dato è anomalo non in assoluto, ma relativamente al resto del gruppo di dati, esempio una temperatura di 25°C a Gennaio in montagna)
	- **gruppo di anomalia contestuale**, in cui un intero gruppo di dati è anomalo contestualmente al resto dei sottoinsiemi del dataset

Possiamo dividere i dati in normali e anomali in diversi scenari:
1. **Scenario supervisionato**, in cui a partire dal training set S conosciamo già a priori il numero e il tipo delle labels Y
2. **Scenario non supervisionato**, in cui non conosciamo la labels di partenza[^4]
3. **Scenario semisupervisionato**, dove abbiamo informazioni parziali sull'insieme dei dati e sulle labels

Per rilevare precisamente le anomalie nel dataset uno dei modelli più utilizzati è l'**Autoencoder** (**AE**).
![[Pasted image 20250401103106.png]]
Si tratta di una rete neurale formata da un **encoder**, una sottorete neurale densa che produce a partire da una rappresentazione originale va a restituire una rappresentazione nello **spazio latente**, ovvero a più piccola dimensionalmente; e da un **decoder** che a partire dalla forma latente si va a ricostruire l'immagine fino alla dimensione originale.
L’idea di base è che la rete riesca a ricostruire con maggiore precisione i dati più comuni nel dataset dato in ingresso, mentre incontrerà maggiori difficoltà con gli elementi rari o anomali.

La loss dell'autoencoder è :
$$l(x)=\varepsilon(x)=MSE(x,x')=||x-x'||^{2}$$[^5]
che significa che l'input (x, immagine in ingresso) e l'output (x', immagine ricostruita dal decoder) siano il più uguali possibile, ovvero l'immagine in input debba essere ricostruita appieno.
Questo è un caso in cui stiamo usando il MSE per una task che non sembra propriamente la regressione, ma sembra quasi una funzione di predizione. Si usa MSE perché è generale su ogni tipo di dato, in alcuni casi potremmo usare un criterio di loss più specifico, ad esempio: se siamo certi che input e output sono entrambi tra 0 e 1 potremmo usare per stimare il loss la Binary CE e una funzione Sigmoide in output. MSE è generalmente valido (<span style="color:rgb(255, 108, 204)">generalizza bene i dati, con uno sforzo computazionale relativamente basso, equivalente a n dati nel dataset</span>). 

Se noi mappassimo i dati nello spazio latente otterremmo una mappatura a uno spazio inferiore. 

Se in un set non supervisionato ammettiamo che ci siano anomalie, l'idea è addestrare l'autoencoder su un training set regolare, imparando prima a ricostruire i dati normali. Successivamente quando l'autoencoder incontra un'anomalia, che sarà apparsa con bassa frequenza nel training, riuscirà con difficoltà a ricostruirla[^6]. Questa però risulta un task con una problematica: il nostro predittore deve comunque imparare a ricostruire i dati quindi ovviamente sbaglierà a ricostruire anche i dati non anomali, ma solo fuori norma, questo può generare qualche falsa anomalia. Per evitare che le anomalie vizino il processo di addestramento dell'autoencoder le anomalie vengono eliminate e non sono usate per addestrare la rete neurale: l'algoritmo deve rimanere incapace di ricostruire le anomalie e non deve migliorare[^7]. 
##### VARIATIONAL AUTOENCODER
![[Pasted image 20250403154924.png]]
L'idea alla base del **Variational Autoencoder** (**VAE**) è una generalizzazione degli autoencoder che invece di ricostruire nello spazio latente l'immagine originale la ricostruisce come una distribuzione di probabilità. Nello schema in alto consideriamo la funzione di encoding $q_{\phi}(z|x)$ come una funzione che dato x lo rimappa nello spazio latente in $z$ ma non come un immagine a diversa dimensionalità ma come una curva di distribuzione gaussiana considerante una media $\mu$ del valore dei pixel e una loro varianza $\sigma$. Da questa distribuzione tramite la funzione di loss $\mathcal L$ possiamo ricostruire l'immagine x a partire da $z$ con la funzione di decoding $p_{\theta}(x|z)$ (questa formula non è che la <span style="color:rgb(255, 108, 204)">"probabilità condizionata che l'immagine $x$ venga ricostruita a partire dalla sua compressione $z$"</span>).

<span style="color:rgb(0, 176, 240)">La funzione di loss nel VAE non è come quella di un generico autoencoder, ma è più complicata. In particolare la definiremo come</span>:  $$\mathcal L = \mathbb E_{q(Z|D_{in})}[\log p(D_{in}|Z)]-D_{KL}(q(Z|D_{in}))||p(Z))$$<span style="color:rgb(0, 176, 240)">Dove</span>:
- <span style="color:rgb(0, 176, 240)">Il primo termine misura la qualità della ricostruzione dei dati.</span>
- <span style="color:rgb(0, 176, 240)">Il secondo termine (divergenza di Kullback-Leibler) penalizza le deviazioni della distribuzione latente dalla distribuzione desiderata.</span>
<span style="color:rgb(0, 176, 240)">Questa tecnica consente ai modelli generativi di creare dati più realistici e coerenti, migliorando la qualità delle generazioni rispetto agli autoencoder tradizionali.</span>

Lo spazio latente in questo modello sarà quindi costituito da tutta una serie di rappresentazioni intermedie dell'immagine originale. Prendendo l'esempio del database MNIST delle cifre numeriche:
![[Pasted image 20250405170946.png]]
Come vediamo tutte le cifre sono distribuite come una funzione continua di pixel distribuiti nell'immagine: possiamo quindi riconoscere l'area dove il valore medio dei pixel restituisce l'immagine di un 3, o di un 8 o di un 9 etc..
![[Pasted image 20250405171222.png]]
Prendendo delle immagini di volti invece se ci muoviamo all'interno nello spazio latente troveremo volti nuovi generati dal VAE in tutti quanti i punti del dataset. Muovendoci solo su una riga dello spazio latente modificheremo significativamente solo alcune cose dei dati originali. 
Nell'esempio si può identificare un "vettore del sorriso" s che aggiunto alla rappresentazione x di un immagine di partenza genera una nuova immagine con "più sorriso" o "meno" (<span style="color:rgb(0, 176, 240)">e aggiungo in entrambi gli estremi di sorriso o non ottenendo risultati inquietantissimi</span>).
Più formalmente il modello riesce a suddividere lo spazio latente in regioni che corrispondono a diverse categorie. Nell'esempio dei numeri, cifre simili come il 6 e lo 0 sono vicine nello spazio di latente, proprio perché cambia poco la loro distribuzione di valori dei pixel. In pratica, ogni punto dello spazio latente può essere decodificato in un’immagine, e il risultato sarà una versione interpolata tra le immagini reali presenti nel dataset. Considerato questo possiamo andare a modificare solo porzioni che ci interessano dell'immagine muovendoci solo in determinate parti dello spazio latente che ci interessano, ad esempio quelle relative al sorriso nelle immagini di pocanzi.
##### GENERATIVE ADVERSARIAL NETWORKS
![[Pasted image 20250405172537.png]]
La seconda famiglia di modelli generativi chiamati **GAN**: **Generative Adversarial Networks** e sono composti da due modelli: 
1. Il generatore: tramite addestramento ha l'obbiettivo di produrre dati quanto più realistici possibili
2. Il discriminatore deve invece non farsi ingannare e saper discriminare tra dati reali e dati generati.
Queste reti sono molto delicate da addestrare perché la sostanziale differenza rispetto ai modelli visti finora è che adesso ci siamo potuti basare su criteri come la minimizzazione della loss, qui noi invece possiamo avere garanzie sull'ottimizzazione della loss del generatore (che col tempo sarà sempre più bravo a generare) ma non ne abbiamo sul discriminatore, che potrebbe essere "scrauso" nel riconoscere i volti, favorendo il generatore con un risultato però subottimale (perché il generatore non sarà migliorato molto nelle sue rappresentazioni).[^8] 

| **Caratteristica**            | **VAE**                               | **GAN**                                 |
| ----------------------------- | ------------------------------------- | --------------------------------------- |
| **Approccio**                 | Probabilistico                        | Competitivo                             |
| **Obiettivo**                 | Modellare la distribuzione latente    | Generare dati realistici                |
| **Qualità dei Dati Generati** | Buona, ma con tendenza alla sfocatura | Alta, con risultati molto realistici    |
| **Addestramento**             | Stabilità maggiore                    | Più instabile e difficile da bilanciare |
##### RETI NEURALI RICORRENTI
![[Pasted image 20250405173158.png]]
Sia le reti dense che quelle convoluzionali sono reti senza memoria: gli esempi sono forniti in ingresso ad esse in maniera indipendente fra loro. Con reti di questo tipo, al fine di elaborare dati con struttura sequenziale, occorre che il livello di input abbia la stessa dimensione della sequenza. Quando leggiamo una frase, il nostro cervello la elabora parola per parola, tenendo traccia di ciò che si è letto prima. Le **Reti Ricorrenti** (**RNN**) processano una sequenza iterando su ogni suo elemento e mantenendo memoria delle informazioni ottenute con gli elementi precedenti. Questo rende questo tipo di reti ottime nella comprensione del linguaggio e nella formulazione di stategie.

Le reti ricorrenti sono un tipo di rete che tiene conto delle informazioni apprese e acquisite nel passato. Specificamente le ipotesi $h$ saranno contraddistinte da un indice $t$ che le differenzia temporalmente. Ogni $h_{t}$ sarà aggiornata nel peso non solo rispetto al nuovo dato in ingresso $x_{t}$ ma anche rispetto a $h_{t-1}$. In altre parole, ogni vettore $h_{t}$ contiene le anche le informazioni sugli elementi precedenti della sequenza, che saranno aggiornati rispetto a 2 vettori dei pesi $w_{x}$ per i dati i ingresso e $w_{h}$ per i precedenti output della sequenza.<span style="color:rgb(0, 176, 240)"> La funzione di attivazione in queste NN è la tangente iperbolica (tanh) molto simile alla sigmoide</span>[^9]

Supponiamo che l'input sia una sequenza ${x_{t}}$ dove ogni elemento della sequenza è un vettore, allora la rete calcola:
$$
\begin{cases} h_{0}=0  \\
h_{t}=\tanh(w_{h}h_{t-1}+w_{x}x_{t}+b_{t})

\end{cases} 
$$
con $b_{t}$ valore di bias.
(<span style="color:rgb(0, 176, 240)">questa scrittura dell'aggiornamento di h è leggermente diversa da quella riportata nelle slide, ma è ugualmente giusta</span>).
Concettualmente una RNN elabora una sequenza ricevendo in input un elemento per volta. Un layer ricorrente contiene un loop al proprio interno, il cui valore funge da stato interno h. Attraverso lo stato interno, il layer tiene traccia della sequenza osservata fino a quel momento t. Lo stato si azzera quando si passa da una sequenza ad un’altra indipendente dalla prima.

Le RNN possono essere usate per generare dati artificiali ma realistici da un dataset reale.
L'addestramento avviene in maniera autoregressiva, cioè la rete si addestra a predire l'elemento successivo di ogni sequenza con dati generati dalla rete tessa: è quindi un task di regressione dove l'obbiettivo è 
$$
min|f(x_{t-1},x_{t}-x_{t})|^{2}
$$
Un’altra variante della tecnica autoregressiva prevede il **mascheramento di parole casuali** all’interno della sequenza, piuttosto che sempre l’ultima parola.
Questo metodo ha un’importante differenza:
- Se rimuoviamo sempre l’ultima parola, la rete impara a predire esclusivamente il termine finale di una frase.
- Se mascheriamo parole casuali, la rete impara a **ricostruire l’intera sequenza**, sviluppando una comprensione più generale della struttura del testo.
Una volta addestrata la rete sarà in grado di generare nuove sequenze a partire da un seed rappresentabile come $x_{t+1}$ ovvero il dato che ci si aspetta di venir prodotto dopo la sequenza di t dati ricevuti in input e che in questo caso è generato dalla rete stessa prevedendo il prossimo dato della successione.

Sebbene teoricamente le RNN conservino le informazioni viste anche molti istanti prima, nella pratica le istanze più lunghe passano in secondo piano o per meglio dire sono difficili da catturare. I primi elementi della sequenza non trasmettono del tutto le loro informazioni, o per meglio dire il peso delle informazioni acquisite all'inizio della sequenza scema verso la fine della stessa. Ciò significa che la memoria delle RNN è molto a breve termine. Per evitare questo problema si usa un LSTM, per conservare a lungo termine alcune info.
##### LONG-SHORT TIME MEMORY
L’unità LSTM salva informazioni per il futuro, prevenendo la graduale scomparsa delle informazioni più datate Rispetto al modello precedente si aggiunge una variabile $c_{t}$ che ha il compito di trasportare informazioni lungo gli istanti di tempo
Questo è lo schema di un LSTM, ma il prof non vi ci si sofferma:
![[Pasted image 20250405175639.png]]
Ve la descrivo brevemente per puro completismo perché tanto esula dagli argomenti del corso (quindi si tutta sta parte è un approfondimento, non lo coloro in azzurro per problemi di obsidian):
- il blocco $f_{(t)}$ Decide **quanta parte della memoria precedente** $c_{(t-1)}$ va **dimenticata**. Output tra 0 (dimentica tutto) e 1 (mantieni tutto). $f_{(t)}$ e $c_{(t-1)}$ si incontrano nel forget gate e la risultante di un'operazione di moltiplicazione logica andrà avanti insieme all'input dei dati in ingresso
- nell'input vanno 2 blocchi: $g_{(t)}$ che è la **nuova informazione candidata** da aggiungere (è passa come si può vedere da una funzione tanh), e $i_{(t)}$ che è un vettore di peso per la nuova informazione da aggiungere (corrisponde vagamente a $w_{x}$ nelle RNN). La risultante di questi due vettori va all'input gate e da qui si somma col forget gate. Si ottiene una nuova memoria da salvare $c_{(t)}$ che ritorna all'input di $c_{(t-1)}$ nell'iterazione successiva
- vi è un ultimo gate che è quello di output. Una parte dell'informazione $c_{(t)}$ passa attraverso un tanh e si soppesa con $o_{(t)}$ che è un altro vettore dei pesi relativo in questo caso alla classe delle ipotesi (quindi è assimilabile a $w_{h}$). Quello che si ottiene è $h_{(t)}$ che ritorna in input nell'ingresso $h_{(t-1)}$ alla successiva iterazione.
- $y_{(t)}$ è l'uscita dal circuito, quando cioè le iterazioni sono finite dopo n passi, l'output $h_{(t+n)}$ esce da lì.

Le LSTM performano meglio delle RNN su task che richiedono grande capacità di memoria, come riconoscimento vocale, previsioni borsa, analisi movimenti, previsione tendenze climatiche...
##### LARGE LANGUAGE MODELS

Con il termine **LLM** si fa riferimento a modelli basati su enormi architetture neurali ce vengono addestrate su grossi corpus testuali senza uno specifico task. In altre parole il principio è applicare un addestramento "su tutto", generalizzato a quante più task possibile. Si chiamano language perché si tratta di acquisizione di informaizoni a partire da dati per lo più tesutali. L'insieme dei dati su cui vengono addestrati è disponibile sul web. In questo modo il modello riesce a comprendere sfumature sottili del linguaggio, arrivando a distinguere diversi significati per uno stesso termine usato in contesti diversi. 
Gli LLM sono basati su un meccanismo di learning chiamato **attention** che rispetto alle RRN è teoricamente meno preciso ma estremamente più efficiente. <span style="color:rgb(192, 0, 0)">L'attention è un meccanismo che permette al modello di  concentrarsi sulle parti più rilevanti dell'input mentre elabora una sequenza,</span> ovvero <span style="color:rgb(192, 0, 0)">le parti che più influiscono sul contesto della frase</span>

Fra gli LLM possiamo distinguere due famiglie:
- quelli addestrati con **tecniche autoregressive** o **transformer**, come GPT. In cui ogni sequenza è gestita da una RNN in maniera parallela: come se elaborassero contemporaneamente l'elemento al tempo t=5 e l'elemento al tempo t=2. La lunghezza delle sequenze da analizzare in parallelo è fissata[^10]. 
- Quelli addestrati tramite **Masked Language Modeling**, come BERT, nelle quali andiamo a mascherare alcuni elementi della frase che poi dovrà essere ricostruita dalla LLM, la quale a mano a mano comprende meglio il linguaggio umano[^11]
![[Pasted image 20250405184644.png]]
A confronto questi due tipi di LLM operano meglio su task diverse:

|                                       | MLM (come BERT e derivati)                          | Tansformer (come GPT e simili)                |
| ------------------------------------- | --------------------------------------------------- | --------------------------------------------- |
| Tipi di attention                     | Bidirezionale (self-attention su tutto il contesto) | Causale / unidirezionale (solo sul passato)   |
| Obbiettivo                            | Prevede token (parole) nascoste                     | Prevede nuovi input in ingresso               |
| Tipi di task con risoluzione ottimale | Comprensione, classificazione, query                | Generazione, scrittura, traduzione            |
| Training                              | Testi relativamente brevi                           | Più adatto a sequenze lunghe e testo continuo |
Un'altra cosa da tenere a menta è che quello che apprende un LLM segue sostanzialmente una legge di probabilità appresa durante l'addestramento. I modelli non apprendono davvero a comprendere il linguaggio umano, ma acquisendo dei dati testuali, compongono un periodo in base alle parole cha hanno maggiore probabilità di apparire successivamente in quel contesto. Ciò porta a numerosi errori da parte delle LLM, che possono inventarsi informazioni o contraddirsi o anche acquisire pregiudizi in base al dataset che utilizzano. Per ridurre gli errori e migliorare la qualità delle risposte, si possono utilizzare tecniche di **Prompt Engineering**, che vedremo nelle lezioni a seguire.

Gli LLM possono essere specializzati, cioè rafforzare il proprio addestramento in modo da acquisire conoscenze e linguaggio specifico di un determinato settore. Questo viene operato tramite tecniche di **Reinforcement Learning**: il modello riceve ricompensa positiva per ogni risposta corretta su una richiesta molto precisa, aspettandoci che dia una risposta comprovata e precisa. Esempio: immagina di interrogare ChatGPT su un argomento medico, se non va nel dettaglio specifico di ciò che ti ha chiesto la penalizzi. Ovviamente questo **fine-tuning** è dipendente dalla risposta che ci si aspetta: se si chiede una domanda su un argomento di ricerca, scarsamente provato o su cui ci sono poche fonti, il risultato non sarà ottimale ma dipende dal quesito di partenza. 

Un’altra sfida legata ai LLM è il fatto che siano **black box**, ovvero modelli opachi di cui non possiamo conoscere esattamente il funzionamento interno. Questa mancanza di trasparenza è un problema critico, soprattutto in applicazioni sensibili come la medicina e il diritto, dove è importante sapere **perché** il modello ha preso una determinata decisione. Anche se avessimo accesso ai **pesi della rete**, la loro interpretazione sarebbe estremamente difficile, a causa della **complessità e della dimensione del modello**.
Gran parte delle architetture LLM di successo appartengono ad aziende private e non sono rese disponibili. Si tratta di reti enormi e molto complesse in cui è possibile che i dati che forniamo non siano anonimizzati o si "perdano". 
Inoltre addestrare e anche interrogare queste architetture richiede enormi risorse ed ha un forte impatto ambientale: <span style="color:rgb(0, 176, 240)">ad esempio per l'addestramento di GPT3 si stima che l’addestramento abbia richiesto centinaia di petaflop/s-days e generato tra le 300 e 500 tonnellate di CO₂ (fonte: OpenAI, EleutherAI).</span> Ogni risposta richiede **milioni di operazioni** su GPU e se milioni di utenti fanno richieste in tempo reale, serve una **infrastruttura enorme**. Tant'è che rispondere con una domanda tramite chat-gpt 4 consuma 10 volte quanto fare la stessa cosa con Google. Dati del 2023 mostrano che l’**AI ha superato il consumo energetico di molte nazioni**,<span style="color:rgb(0, 176, 240)"> inoltre si stima che GPT-4 abbia consumato mezzo litro d’acqua per ogni 10-20 risposte generate (fonte: U. of California)</span>

(Per continuità tematica ho messo la parte delle explainable AI nella lezione prossima)

[^1]: Se così non fosse sarebbero invece errori derivanti dalla strumentazione o dalla misurazione

[^2]: Questi sono difficili da identificare: potrebbero essere dovuti a una calibrazione sbagliata dello strumento di misurazione.

[^3]: Questi sono molto spesso dovuti a eventi casuali

[^4]: Non si sa quale dato è associato a quale classe: si devono quindi trovare le anomalie non avendo alcuna informazione

[^5]: > **NB: questo è il mean squared error; è la letterale distanza fra il punto reale e quello calcolato dall'encoder**

[^6]: <span style="color:rgb(255, 108, 204)">Questo perchè il valore dell'anomalia avrà una distanza molto più alta rispetto ai punti ricostruiti facilmente: questo viene quindi evidenziato ancora di più dall'elevazione al quadrato, rendendo più semplice la sua rilevazione</span>

[^7]: L'algoritmo, essendo non supervisionato, non distingue le anomalie e per questo cerca di ricostruirle: generando così falsi positivi (punti veri del dataset) e falsi negativi (effettivi valori anomali)

[^8]: Ciò significa che i due modelli devono compensarsi a vicenda, con una loss che deve essere concorde a entrambi.
	1. Una loss troppo bassa del generatore a confronto del discriminatore significherebbe un difetto nel riconoscimento dell'immagine
	2. Una loss troppo bassa del discriminatore a confronto del generatore significherebbe un difetto nella generazione dell'immagine

[^9]: Va in riferimento alle ascisse, non alle ordinate

[^10]: Viene però sempre elaborato l'ultimo elemento allo stesso tempo, senza che i valori intermedi vengano mascherati: questo è utile nella **creazione** di testo o informazioni

[^11]: Questi invece elaborano informazioni, come testi, mascherati nel loro intermezzo; essi sono quindi utili nel completare testi o nella comprensione delle informazioni
