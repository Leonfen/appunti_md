
# Ragionamento sulle proprietà associative e espressioni booleane
![[Pasted image 20231204094855.png]]
La proprietà associativa è un principio fondamentale che può anche essere applicato alle operazioni booleane, e si cercherà di dimostrare attraverso semplici analisi e specifici esempi. 
## Tabella di verità e variabili
![[Pasted image 20231204094906.png]]
Per comprendere la proprietà associativa, è meglio iniziare con una tabella di verità che rappresenta un'equazione boolenaa con tre variabili che definiremo "A", "B", "C". La tabella elenca tutti i possibili valori delle variabili calcolando anche alcune funzioni booleana semplici. Ad esempio, consideriamo la quarta colonna che rappresenta A e B. 
Questa colonna avrà un valore di 1 solo quando entrambe le variabili (A e B) sono 1, ovvero nelle ultime due righe della tabella
![[Pasted image 20231204095529.png]]
### Applicazione della proprietà associativa
Applichiamo adesso la proprietà associativa. 
In un caso calcoleremo A x (B x C), mentre, nell'altro, calcoleremo: (A x B) x C. 
Le parentesi definiscono l'ordine delle operazioni, ma scopriamo che il risultato rimane lo stesso in entrambi i casi. 
Per esempio, quando calcoleremo la prima espressione, si osservi che il risultato sarà 1 solo quando A è 1 e B x C è 1; stesso vale però per la seconda espressione: questo dimostra l'equivalenza delle due espressioni, oltre che la validità della proprietà associativa. 
### Applicazione alla somma logica
Lo stesso ragionamento può essere anche applicato alla somma logica (OR). Si crea prima una tabella di verità per A, B, C e calcoliamo quindi due espressioni: A + (B + C) e  (A + B) + C. 
Ancora una volta, dimostriamo che la proprietà associativa è valida, poichè le due espressioni sono equivalenti. 
### Proprietà di De Morgan e porte logiche
Le proprietà di De Morgan sono fondamentali nell'ambito delle operazioni booleane, in quanto consentono anche di semplificare espressioni complesse
![[Pasted image 20231204095557.png]]
#### Proprietà di De Morgan
![[Pasted image 20231204095046.png]]
La proprietà di De Morgan è una regola chiave che permette di trasformare operazioni logiche OR in operazioni AND, e viceversa, attraverso l'uso di negazioni (NOT). In particolare, se abbiamo due variabili A e B desideriamo ottenere la negazione di A OR B, possiamo anche scriverla come NOT A AND NOT B. 
In modo simile, se vogliamo ottenre la negazione di A AND B, possiamo anche scriverla come NOT A OR NOT B. 
La regola diventa estremamente utile quando si lavora con circuiti logici e si vuole semplificarli o convertire una logica di tipo OR in una logica di tipo AND (o viceversa)
![[Pasted image 20231204095613.png]]
##### Applicazione delle proprietà di Morgan
![[Pasted image 20231204095102.png]]
Le proprietà di De Morgan possono anche essere applicate a più variabili, ad esempio, NOT A AND NOT B AND NOT C è equivalente a NOT A OR NOT B AND NOT C. 
Queste regole consentono quindi di semplificare circuiti logici complessi mantenendo solo porte logiche di tipo AND o OR insieme alle porte NOT. 
## Porte logiche a livello fisico
![[Pasted image 20231204095117.png]]
Le porte logiche rappresentano componenti elettronici reali che eseguono anche operazioni booleane. Le porte più comuni notiamo essere:
- AND
- OR
- NOT
	![[Pasted image 20231204095641.png]]
- XOR
Queste porte vengono quindi utilizzare per creare circuiti logici complessi. 
Inoltre, le porte logiche a livello fisico sono anche rappresentate da simboli specifici quali indicano il loro comportamento. Ad esempio, il simbolo per una porta logica AND è un piccolo cerchio con un punto all'interno, mentre per una porta lgoica OR è un piccolo cerchio con un "+" all'interno. 
Le porte logiche sono ampiamente utihe non si acquistano porte logiche come lizzate nell'elettronica digitale così da eseguire operazioni logiche su segnali binari (0 e 1). Possono essere inoltre collegati fra loro di modo da creare circuiti complessi che seguono uan vasta gamma di funzioni logiche. 
![[Pasted image 20231204095227.png]]
![[Pasted image 20231204095409.png]]
![[Pasted image 20231204095424.png]]
![[Pasted image 20231204095435.png]]
![[Pasted image 20231204095457.png]]
![[Pasted image 20231204095516.png]]

#### Porte logiche e trasmissione di sengali
Le porte logiche, sebbene rapresentate come sinbomli nei diaframmi, non sono oggetti fisici separati che posono essereassemblati individualmente. 
Inoltre, quando si progettano circuiti elettronici digitali, spesso non si acquistano porte logiche come componenti singoli; invece, si utilizano circuiti integrali che incorporano numerose porte logiche. 
Le porte logiche servono a trasformare segnali elettrici che rappresentano valori binari (0 e 1). Questi segnali possono essere interpretati come tensione elttrica, come un valore basso o vicino allo zero rappresenta il valore binario 0 e un valore alto che rappresenta il valore binario 1. 
Tuttavia, nel mondo reale, possono verificarsi variazioni nella tensione elettrica a causa di disturbi o malfunzionamenti. 
### Utilizzo di transistor nelle porte logiche
Le prote logiche sono implementate fisicamente utilzizando anche componenti elettronici noti come transistor. Un transistor può essere anche visto come interruttore che può essere aperto o chiuso per permettere o interromprere il passaggio di un segnale elettrico. 
In un contesto prettamente digitale, il transistor è utilizzato anhce come interruttore per rappresentare operazioni logiche. Ad esempio, un transistor può essere configurato in modo che sia aperto quando rappresenta il valore 0 e chiuso quando rappresenta invece il valore di 1. Questa configurazione consente al transistor di eseguire operazioni AND, OR e NOT, che sono alla base delle porte logiche. 
#### Il simbolo e funzionamento del transistor
Il simbolo del transistor rappresentato è comunemente utilizzato nei diagrammi dei circuiti elettronici. Un transistor ha tre connessioni principali:
- Collettore (C)
- Base (B)
- Emettitore (E)
Le connessioni presentatisi sono essenziali per il giusto funzionamento del transistor. 
- **Alimentazione (Vcc)**: la connessione rappresenta la tensione di alimentazione del transistor. In altre parole, è la tensione d'ingresso fornita al transistor
- **Terra**: simbolo che rappresenta il collegamento a terra o il punto di riferimento comune nel circuito. La tensione a terra è generalmente considerata come riferimento zero. 
- **Vin (tensione in ingresso)**: tensione applicata alla base del transistor. La tensione in ingresso determina anche il comportmaento del transistor
- **Vout (tensione in uscita)**: tensione misurata o prelevata dalla parte emettitore del transistor. Il suo valore dipende dal comportamento del transistor anche in base alla tensione d'ingresso
##### Funzionamento del transistor come interruttore
Il transistor può anche essere utilizzato come interruttore elettronico. Il suo funzionamento principale è basato proprio sulla tensione applicata alla base (Vin):
- **Transistor NPN (tipo comnue)**: in un transistor NPN, quando la tensione in ingresso (Vin) è basso o inferiore di una certa soglia, il transistor si torva in uno stato "spento" o "aperto". In questo stato, il transistor ha una resistenza elevata fra collettore ed emettitore, impedendo il passaggio della corrente. 
- **Transistor PNP (tipo comune)**: in un transistor PNP, il comportamento è inverso. 
  Quando la tensione in ingresso (Vin) è alta, il transistor è in uno stato "spento" o "aperto". In questo caso, il transistor h auna resistenza elevata fra collettore ed emettitore, impedendo quindi il passaggio della corrente. 
- **Transistor come interruttore**: il transistor può anche essere utilizzato come interruttore così da controllare la tensione in ingresso (Vin). 
  Quando Vin è al di sopra della soglia per un transistor NPN o al di sotto della soglia per un transistor PNP, il transistor si ritroverà in uno stato "acceso" o "chiuso". In questo stato, il transistor ha nache una resistenza bassa fra collettore ed emettitore, consentendo anche il passaggio di corrente fra le due diverse connessioni
- **Tensione in uscita (Vout)**: la tensione in uscita (Vout) dipende dall'applicazione specifica del transistor e dalla tensione di alimentazione (Vcc). Quando il transistor è "acceso", Vout sarà generlamente vicino a Vcc. Quando il transistor è invece "spento" Vout sarà generalmente vicino a 0 (valore terra). 
##### Funzionamento del transistor e la sua polarità (NPN o PNP)
Il funzionamento del transistor è essenzialmente lo stesso, indipendentemente che questo sia un transistor NPN o PNP. La principale differenza fra i due sta nella polarità dei materali utilizzati nella costruzione dei transistor. 
1. **Transistor NPN**:
   - Nel caso di un transistor NPN, è costituito da tre stati di semiconduttori. Gli strati esterni sono di tipo P (positivo), mentre lo strato interno è di tipo N (negativo). Quindi, il simbolo NPN indica una configurazione in cui il materiale N è fra i due materiali P
   - Quando si applica una tensione positiva alla base (Vin), il transistor NPN si attiva consentendo al flsuso di corrente dal colelttore all'emettitore. In altre parole, agisce come un interruttore chiuso quando Vin è al di sopra di una certa soglia. 
2. **Transistor PNP**:
   - Nel caso di un transistor PNP, è costituito da tre strati di semiconduttori con uno strato N (negativo) tra due strati P (positivi). In questo caso, il simbolo PNP indica anche una configurazione in cui il materiale P è tra i due materiali N. 
   - Quando si applica una tensione negativa alla base (Vin), il transistor PNP si attiva, consentendo il flusso di corrente dal collettore all'emettitore. Questo agisce quindi come un interruttore chiuso quando Vin è al di sotto di una certa soglia negativa
In entrambi i casi, il transistor può essere utilizzato come un interruttore controllato dalla tensione in ingresso (Vin). Quando la tensione in ingresso supera anche la soglia appropriata, il transistor si attiva e pemrette anche il passaggio della corrente, agendo come un interruttore chiuso. Se la tensione in ingresso è al di sotto di questa soglia, il transistor riamne spento, agendo come interruttore aperto.
#### Evoluzione dei componenti elettronici
Nel campo delle architetture di calcolo, è essenziale comprendere le fondamenta dell'elettronica. Un componente cruciale ricordiamo essere il transistor, che può essere utilizzato anche in una grande varietà di contesti. Non solo si trova impiego nell'ambito digitale, ma anche in quello analigoc (ad esempio come amplificatore di potenze). 
Il transistor ha sostituito infatti le valvole termoioniche, utilizzate fino agli anni '50 nei primi computer. La principale differenza fra i due è la dimensione: i transistor sono significativamente più piccoli e veloci, oltre a consumare meno energia. Inoltre, col passare del tempo, è stato anche possibile integrare milioni o addirittura miliardi di transistor in un singolo circuito (impossibile invece utilizzando valvole)
##### Progresso nei circuiti integrati
L'introduzione dei transistor ha dato un grande impulso all'evoluzione dei computer. Grazie alla miniaturizzazione dei componenti e alla possibilità di creare circuiti integrati, siamo stati anche in grado di rendere i calcolatori più compatti ed efficienti. Questo progresso ha inoltre contribuito all'espansione dell'informatica. 
##### Comprendere le porte logiche
Un concetto fondamentale da comprendere è quello delle porte logiche, in particolare le porte NOT, NAND (AND negato) e NOR (OR negato).
Queste porte sono essenziali per la progettazione di circuiti digitali. La prota NOT è relativamente semplice da comprendere, ma le porte NED e NOR richiedono l'uso di due transistor invece di uno. Quando si collegano quindi due transistor in serie, si ottiene anche una porta NED, mentre il collegamento in parallelo produce una porta NOR. 
![[Pasted image 20231204095652.png]]
###### Funzionamento di porte NAND e NOR
Le porte NAND e NOR sono fondamentali per la progettazione dei circuiti digitali:
- Porta NAND restituisce un risultato "1" solo quando i valori in input sono entrambi "0"
- Porta NOR restituisce risultato "0" solo quando entrambi gli input sono "0".
![[Pasted image 20231204095704.png]]
#### Funzionamento del circuito in serie
Immaginando un circuito presentante due transistor collegati in serie (con porta AND quindi), immaginiamo di avere sia V1 alto, che V2 alto (corrispondente quindi al valore 1 binario). 
In questa situazione, entrambi i transistor sono attivi, il che significa che i loro circuiti interni sono chiusi. E' come se ci fosse un filo diretto dalla terra fino al Vout, il che fa sì che il Vout stesso sia a basso livello di potenziale (uguale alla terra). 
Al contrario, se almeno uno dei due potenziali è basso questo andrà quindi a impedire la connessione del circuito alla terra, permettendo invece il diretto collegamento della Vcc alla Vout; portando quindi la tensione in uscita uguale alla tensione generatrice che, in valore binario, ha valore di 1 (valore alto). 
#### Funzionamento del circuito in parallelo
Collegando i due transistor in parallelo noteremo come si andrà in questo caso ad apppossimare una porta logica NOR, per la quale si avrà un risultato finale 1 solo quando entrambi gli input saranno uguali a 0. 
Questo significa che, avendo una tensione A e una tensione B bassa il transistor permetterà la chiusura del circuito coinvolgendo direttamente un collegamento fra il Vacc e il Vout; andando di questo modo a ricreare una tensione di uscita alta che, in termine binario, verrà definita come 1.
In tutti gli altri casi il circuito sarà invece aperto, andando quindi a far comunicare la Vout con la terra, creando quindi una tensione molto basse, prossima allo 0. 
##### Regola dell'almeno 1
La regola dell'almeno uno la sia usa proprio in questi transistor collegati in parallelo, quale indica che, se almeno uno degli ingressi è lato, si andrà a creare un collegamento fra punto e terra. Questo collegamento avviene quindi quando solo uno o entrambi gli ingressi sono alti, il che porta la vout a essere bassa. 
Questa regola è cricuale nella progettazione di circuiti logici e anche nella gestione delle operazioni di commutazione. 
##### Circuiti integrati
![[Pasted image 20231204095728.png]]
I circuiti integrait sono componenti essenzaili nell'elettronica moderna. Questi componenti sono anche caratterizzati da piedini che si inseriscono in precise schede. Essi possono anche essere di diversi formati, fra cui il formato "DIFF" con due linee di piedini o il formato a matrice, formato appunto da una matrice di piedini. 
Si veda come questi ciruciti integrati semplificano di molto la progettazione dei circuiti complessi, consentendo maggiore efficienza e compattezza
![[Pasted image 20231204095738.png]]
##### Livelli di integrazione
La scala di integrazione rappresenta il numero di porte o componenti presenti in un circuito integrato. Si va quindi a:
- MSI (medium scale integrated), con 10-100 porte
- LSI (large Scale integrated), con oltre 100 porte
- VLSI (very large scale integrated), con oltre 10k porte
Questi livelli riflettono la complessità dei ciruciti integrati e influenzano anche le loro applicazioni, dalla produzione di componenti relativamente semplici a quelli altamente complessi utilizzati in computer e dispositivi avanzati
#### Contenitori e distribuzione del calore
I circuiti integrati sono alloggiati in contenitori che devono essere siolanti, oltre ad essere capaci di distribuire il calore prodotto durante tale funzionamento. L'efficace gestione termica è cruciale per evitare surriscaldamenti e garantire anche un funzionamento affidabile dei componenti. La capacità di gestiore il calore dipende dal numero di componenti all'interno del contenitore, oltre che dalla frequenza con cui questi vengono distribuiti. 
## Rappresentazione analogia e digitale dei segnali
![[Pasted image 20240104231830.png]]
Un **segnale analogico** è caratterizzato da valori continui in un intervallo. In altre parole, i valori utili in un segnale analogico sono infiniti e incommensurabili. Questo perchè i segnali analogici rappresentano quantità reali e continue nel mondo macroscopico. Ad esempio, considerando un intervallo da 0 a 10, i valori possibili sono infiniti, poichè si tratta di numeri reali. 
Un **segnale digitale** è discreto, il che significa che i valori sono rappresentati in modo finito e discretizato. Quesit segnali possono assumere solo un numero specifico di stati o livelli. Per esempio, potremmo avere un sistema digitale con solo due stati: 0 e 1. Tuttavia, esistono già degli schemi digitali che possono avere più di due stati, come 4, 6; a seconda delle esigenze. 
LA scelta di utilizzare solo due livelli nel computer ha diversi vantaggi:
- Semplifica la progettazione dei circuiti
- Riduce gli errori 
- Riduce la creazione di intervalli di tensione, con successivi spazi di sovrapposizione così da prevenire gli errori causati da variazioni di segnale
E' però importante notare che si può raggiungere una quantità elevata di stati discreti anche in un sistema digitale che può essere complesso e richiedere quindi l'uso di tensioni anche molto elevate. Pertanto, la scelta del numero di stati nel sistema digitale deve essere bilanciata anche in base alle esigenze specifiche dell'applicazione. 
### Precisione e rappresentazione dei numeri nei computer
#### Precisione dei numeri
I computer operano con numeri a precisione finita, il che significa possono rappresentare solo un numero limitato di cifre decimali. Ad esempio, se un computer può memorizzare 32 o 64 bit, il numero massimo di cifre significative che può rappresentare è proprio determinato da questo limite. 
Inoltre, il numero di cifre decimali rappresentate sarà inferiore a quello delle cifre decimali, poichè alcune di esse sono riservate per la parte intera del numero. 
Questo aspetto è cruciale per comprendere le limitazioni intrinseche nella rappresentazione numerica dei computer. 
##### Rappresentazione dei numeri
La rappresentazione numerica può variare a seconda della base di numerazione utilizzata. Nei computer, la rappresentazioen binaria (utilizzando solo 0 e 1) è la più comune. Tuttavia, è importante notare che esistono altri sistemi di numerazione, come il sistema decimale (utilzizando cifre da 0 a 9) e il sistema esadecimale (utilzizando cifre da 0 a 9 e le lettere da A-F). 
La scelta della base di numerazione e la quantità di bit disponibili determinano la precisione e l'intervallo di valori che un computer può rappresentare. 
##### Convenzioni di rappresentazione 
Indipendentemente dalla base di numerazione, la rappresentazione dei numeri richiede anche l'uso di convenzioni. Ad esempio, è possibile decidere di rappresentare i numeri in formato decimale con un numero limitato di cifre (ad esempio, rappresentando solo tre cifre significative). Questa decisione definisce quali valori possono essere rappresentati e come questi vengono gestiti per gli errori di approssimazione. 
##### Architetture di calcolo: rappresentazione numerica e limiti
![[Pasted image 20240104232629.png]]
###### Limiti della rappresentazione numerica
Quando si tratta di rappresentare un numero nel pc, occorre affrontare una serie di decisioni specifiche. Ad esempio, si può optare per rappresentare solo numeri positivi, limitando così il range di valori rappresentabili, oppure si può includere anche i numeri negativi, ma ciò richiede l'introduzione di segni, riducendo di conseguenza lo spazio disponibile per l'intervallo dei numeri rappresentabili
###### Variazioni nei requisiti di rappresentazione
I requisiti di rappresentazione possono variare a seconda del contesto. Se ci si limita a rappresentare numeri interi, ad esempio, si può utilizzare un sistema a tre cifre senza segni, permettendo di rappresentare numeri positivi nell'intervallo da 0 a 999. 
Tuttavia, se si desidera rappresentare anche numeri negativi o numeri razionali, la situazione cambia notevolmente. 
Per rappresentare numeri razionali, è necessario anche introdurre numeratori e denominatori, insieme a un segno, aumentadno la complessità della rappresentazione
![[Pasted image 20240104232711.png]]
###### Rappresentazione e limiti di intervallo
Uno dei principali prolemi legati alla rappresentazione numerica nei computer è l'overflow e l'underflow. L'overflow si verifica quando il risultato di un'operazione supera il massimo valore rappresentabile nel sistema, mentre l'underflow si verifica quando il risultato di un'operazione è inferiore al minimo valore rappresentabile. 
Questi problemi sono spesso il risultato di limiti intrinseci nei sistemi di rappresentazione numerica. 
![[Pasted image 20240104232735.png]]
###### Semplificazione della rappresentazione e calcoli
Nonostante le sfide, i sistemi di rappresentazione numerica nei computer sono progettati così da semplificare sia la rappresentazione stessa che i calcoli matematici.
Qeusto perchè sono stati sviluppati per gestire operazioni numeriche in modo efficiente e preciso. 
![[Pasted image 20240104232843.png]]
###### Problemi nella rappresentazione numeri dei calcolatori
Notiamo come vi siano tre caratteristiche principali che influenzano la rappresentazione dei numeri nei calcolatori. Le caratteristiche sono:
- **Overflow**: in alcuni casi, il risultato di un'operazione supera il valore massimo rappresentabile, causando così un "Overflow"
- **Underflow**: in alcune situazioni, il risultato può anche essere inferiore al valore minimo rappresentabile, portando così a un "underflow"
- **Valori non appartenenti all'insieme**: alcuni risultati potrebbero anche non essere rappresentabili a causa delle limitazioni dell'insieme di numeri che il sistema di rappresentazione può gestire. 
Le sfide qui presentate possono anche portare a errori nei calcoli o a risultati non rappresentabili. Ad esempio, operazioni come divisioni con risultati decimali potrebbero anche causare problemi di rappresentazione in alcuni sistemi. 
Altro aspetto improtante da considerare è che le proprietà matematiche come la distribuitività potrebbero non esssere valide nie numeri a precisione infinita, poichè l'ordine delle operazioni potrebbe influenzare il risultato causando così errori. 
![[Pasted image 20240104232901.png]]
#### Sistemi di numerazione posizionali
I sistemi di numerazione posizionali sono fondamentali nell'ambito delle architetture di calcolo. Questi sistemi attribuiscono un valore diverso a ciascuna cifra in base alla sua posizione all'interno del numero. Un esempio comune di sistema posizioanle è il sistema decimale, in cui la posizione delle cifre determina il loro valore. 
Nel sistema decimale, la cifra più a destra rappresenta le unità, mentre quella alla sua sinistra rappresenta le decine, centinaia e così via. Allo stesso tempo, andando a sinsitra del punto decimale, la prima cifra rappresenta i decimali, la successiva i centesimi e così via. 
Aspetto fondamentale di questi sistemi è che una stessa cifra può anhce assumere valori diveris a seconda della sua posizione all'interno del numero. Ad esempio, al cifra "9" nelle unità ha un valore di 9, ma se si trova nelle decine, il suo valore diventa 90 e così via. 
![[Pasted image 20240104232914.png]]
###### Rappresentazione
Il sistema di numeraizone posizionale è un modo per rappresentare i numeri in cui il valore di ciascuna cifra idpende dalla sua posizione di sequenza. 
In questo sistema, la base detemrina il numero di simboli diveris utilizzati così da rappresentare i numeri. 
1. Nel sistema decimale (base 10), abbiamo 10 simboli che vanno da 0 a 9, e ogni cifra ha un valore posizionale. Ad esempio, 123 in base 10 è interpretato come (1 * 100) + (2 * 10) + (3 * 1).
2. Nel sistema binario (base 2), abbiamo solo 2 simboli, 0 e 1. Ogni cifra rappresenta una potenza di 2. Ad esempio, 1101 in base 2 è interpretato come (1 * 2^3) + (1 * 2^2) + (0 * 2^1) + (1 * 2^0) = 13 in base 10.
3. Nel sistema ottale (base 8), abbiamo 8 simboli da 0 a 7. Ogni cifra rappresenta una potenza di 8. Per esempio, 345 in base 8 è interpretato come (3 * 8^2) + (4 * 8^1) + (5 * 8^0) = 229 in base 10.
4. Nel sistema esadecimale (base 16), abbiamo 16 simboli da 0 a 9 e da A a F (rappresentanti 10-15). Ogni cifra rappresenta una potenza di 16. Ad esempio, 1A3 in base 16 è interpretato come (1 * 16^2) + (10 * 16^1) + (3 * 16^0) = 419 in base 10.
Inoltre, nel sistema esadecimale, le cifre aggiuntive oltre la cifra 9 sono rappresentate con le lettere da A a F. Quindi, A rappresenta 10, B rappresenta 11, C rappresenta 12, D rappresenta 13, E rappresenta 14 e F rappresenta 15.
![[Pasted image 20240104232923.png]]
![[Pasted image 20240104232952.png]]