# Concetti chiave di pianificazione e modelli decisionale
In questo testo, si intende riassumere una serie di concetti fondamentali riguardanti le decisioni, i modelli decisionali e i modelli di organizzazione, alla luce degli esercizi svolti. L'obiettivo è consolidare tali concetti per migliorare anche la comprensione del dominio che stiamo analizzando. Il linguaggio utilizzato sarà leggermente più tecnico e specifico, ma sempre con un approccio semplice e diretto. 
## Problemi decisionali e modelli combinatori
I problemi decisionali che si affronta nel contesto applicativo sono problemi di ottimizzazione, tipicamente di natura combinatoria. Ciò significa che ci troviamo di fronte ad uno spazio finito di alternative fra cui scegliere la configurazione ottimale per il sistema. Lo spazio delle alternative è composto da un insieme finito di opzioni, tutte contabili, sebbene possano essere molto numerose. L'obiettivo è identificare anche la scelta migliore, in base al criterio di ottimizzazione stabilito (ad esempio, minimizzare i costi). 
## Esempi di problemi decisionali
![[Pasted image 20250106010226.png]]
Si considerino alcuni esempi pratici di problemi decisionali. Un esempio, nel caso della scelta del mezzo di trasporto per una merce, le alternative possono includere navi, treni o camion. L'insieme delle alternative, indicato anche come "S", è costituito da queste opzioni finite. Altro esempio riguarda invece la scelta del periodo di produzione: possiamo infatti scegliere fra differenti periodi dell'anno, come gennaio-febbraio, marzo-aprile o luglio agosto. Anche in questo caso, l'insieme delle alternative è finito e ben definito. 
### Percorso ottimale e rappresentazione grafica
Ulteriore esempio è la scelta del percorso più breve da un nodo S a un nodo T in una rete, come una rete di comunicazione o un sistema autostradale. Per risolvere questo tipo di problema, dobbiamo anche considerare tutte le possibili alternative rappresentate da percorsi che collegano i due nodi. Anche in questo caso, l'insieme delle alternative è finito e può essere rappresentato tramtie un grafo, dove ogni nodo rappresenta una possibile tappa del percorso.
### Definizione della regione ammissibile
L'insieme S delle possibili alternative costituisce quella che chiamiamo la "regione ammissibile" del modello di ottimizzazione. Questo insieme rappresenta tutte le soluzioni ammissibili che possiamo anche considerare per risolvere il problema. La regione ammissibile è determinata dai vincoli e caratteristiche del problema. 
### Determinazione delle alternative ammissibili
L'insieme delle possibili alternative ammissibili in un modello è determinato dai vincoli imposti sulle varaibili decisionali. Riprendendo l'ultimo esercizio svolto, sono questi vincoli che detemrinano i confini entro cui le alternative possibili possono esistere. Le variabili decisionali, una volta risolto il modello, ci portano acnhe a trovare la configurazione ottimale. Ad esempio, nell'ultimo esercizio, si trattava di stabilire il numero di ore che gli stabilimenti S1 e S2 dovrebbero lavorare per ottenere l'output ottimale, rispettando anche i vincoli imposti. 
#### Funzioni lineari e rappresentazione delle variabili 
I vincoli vengono rappresentati da diseguaglianze lineari, cioè rette. Nel caso dell'esercizio di ieri, avevano due variabili decisionali, $x_1$ e $x_2$, che rappresentano rispettivamente il numero di ore di lavoro degli stabilimenti S1 e S2. Queste variabili devono soddisfare le diseguaglianze imposte dai vincoli, come ad esempio il fatto che $x_1$ e $x_2$ devono essere maggiori o uguali a zero. Pertanto, possiamo rappresentare graficamente queste variabili nel primo quadrate di un piano cartesiano. 
Ogni vincolo è rappresentato da una retta, e la diseguaglianza specifica se le soluzioni ammissibili si trovano da un lato o dall'altro dalla retta. Supponiamo che le soluzioni ammissibili per $x_1$  e $x_2$ soddisfino il vincolo, formando così una regione che chiamiamo "regione ammissibile". Questa è l'area del paino in cui si trovano tutte le alternative ammissibili. 
#### Regione ammissibile
Le regione ammissibile è il risultato dell'intersizinoe di tutte le diseguaglianze imposte dai vincoli. Nel caso di un problema con due variabili, questa regione può essere rappresentata graficamente in un piano, ma per problemi con molte più variabili, come dieci, sarebbe impossibile disegnarla visivamente. Tuttavia, concettualmente, si tratta sempre dello spazio in cui si trovano tutte le possibili soluzioni che rispettano i vincoli del modello. 
#### Scelta dell'alternativa ottimale
![[Pasted image 20250106010432.png]]
Una volta definita la regione ammissibile, il passo successivo è scegliere l'alternativa ottimale all'interno di essa. Questo si fa attraverso una funzione obiettivo, che in genere è una funzione lineare, e il nostro compito è minimizzarla o massimizzarla a seconda dell'obiettivo. Supponiamo, ad esempio, che si voglia minimizzare il costo di trasporto di una merce: possiamo avere tre alternative, come nave + treno, camion o aereo + treno, con costi rispettivamente di 150k euro, 121k euro e 180k. In questo caso, sceglieremmo il camion, poiché ha il costo più basso. 
#### Selezione dell'alternativa ottimale
![[Pasted image 20250106010445.png]]
Fra tutte le possibili alternative che appartengono alla regione ammissibile, ossia tutte quelle che soddisfano i vincoli imposti, si sceglie quello che minimizza il valore della funzione obiettivo. Le variabili decisionali rappresentano anche ciò che si deve decidere, e la soluzione ottimale è quella che rende minimo il valore dell'obiettivo. Formalmente, per ogni singolo valore $x$ appartenente all'insieme delle alternative $S$, esiste un valore $x^*$, tale che la funzione obiettivo $f(x^*)$ sia minore o uguale a tutti gli altri valori della funzione obiettivo su $S$. 
#### Definizione del valore ottimo
Il valore ottimo è quello corrispondente a $x^*$, ossia la variabile decisionale che ottimizza la funzione obiettivo. In termini matematici $x^*$ è l'argomento della minimizzazione, e la sua valutazione nella funzione obiettivo ci dà anche il punto di minimo. Ad esempio, confrontando i costi di tre diverse opzioni, come nel caso di trasporto con nave + treno, camion o aereo + treno, si sceglierà l'alternativa con costo più basso (quella con costo di 121k euro, il camion). 
#### Enumerazione completa delle alternative
![[Pasted image 20250106010511.png]]
Quando l'insieme S delle alternative è finito e numerabile, possiamo elencare tutte le possibilità e confrontare i valori della funzione obiettivo per ciascuna. Il processo si chiama "enumerazione completa". Si tratta quindi di prendere ciascun elemento di $S$, calcolare il valore della funzione obiettivo, e confrontare questi valori per trovarne il migliore. Nell'esempio, abbiamo calcolato il costo per ogni alternativa (nave + treno: 150k euro, camion: 121k euro, aereo + treno: 180k euro) e, a occhio, si può già definire il valore minimo. 
#### Metodi di risoluzione sofisticati e riflessioni storiche
Anche se l'enumerazione completa può sembrare un metodo relativamente semplice, vi sono situazioni in cui è necessario adottare metodi di risoluzione più sofisticati. Esempio di approccio pioneristico è quello di George Dantzig, uno dei padri fondatori della scienza dlele decisioni, che affrontò problemi deicsionali quando i computer erano abbastanza rudimentali, negli anni '90 e '70. All'epoca, le risorse informatiche erano limitate, e Dantzig lavorava anche con schede perforate per ogni linea di codice. 
#### Esempio storico di problema decisivo
![[Pasted image 20250106010821.png]]
Dantzig prese in considerazione un problema apparentemente semplice ma strutturalmente interessante: assegnare 70 lavoratori a 70 diversi compiti. 
Indicando le persone come $P_1$ fino a $P_{70}$ e i lavori come $L_1$ fino a $L_{70}$, il compito era assegnare ogni persona a un lavoro specifico. Sebbene sembri una situazione semplice, la complessità di gestione di tali assegnazioni dimostrava comunque l'importanza della modellazione matematica anche per problemi di dimensioni limitate. 
### Valutazione delle alternative
Per risolvere problemi decisionali con l'assegnazione di compiti a persone, è necessario valutare le possibili alternative in base a criteri specifici, come il costo, il rendimento o una prestazione particolare. Ogni persona può essere assegnata a uno dei tanti compiti disponibili. Ad esempio, la persona 1 può svolgere il lavoro 1, 2, 3, fino al 70 (così come tutte le altre persone). Da un punto di vista matematico, questo implica considerare tutte le possibili combinazioni, o permutazioni di 70 elementi. 
#### Problema delle permutazioni
Il numero d permutazioni di 70 elementi è enorme: 70 fattoriali ($70!$), che significa $1*2*3*4*5*...*70$. Questo numero è di circa $10^{100}$. Enumerate tutte queste combinazioni richiederebbe un'enorme quantità di tempo e potenza di calcolo, anche coi computer più potenti a nostra disposizione oggi. 
#### Enumerazione completa delle soluzioni
L'insieme delle soluzioni ammissibili per un problema di questo tipo è finito, ma enormemente vasto. Anche se teoricamente possiamo contare su tutte le soluzioni, farlo richiederebbe comunque tempi estremamente lunghi. La soluzione tramite enumerazione completa, ossia valutare una per tutte le possibili combinazioni, è inefficiente e impraticabile, soprattutto dal numero elevato di alternative. Questo è anche il motivo per cui, per problemi complessi come l'assegnazione di 70 lavoratori a 70 lavori, non possiamo fare affidamento su una semplice enumerazione. 
#### Necessità di algoritmi sofisticati
![[Pasted image 20250106011347.png]]
Dato che l'enumerazione completa è impossibile per problemi così grandi, abbiamo bisogno di algoritmi più sofisticati per trovare soluzioni ottimali in modo rapido. Anche problemi apparentemente semplice nella loro struttura, come assegnazione di compiti, possono richiedere strumenti avanzati per essere risolti in tempi ragionevoli. Esistono anche dei software specializzati, come CPLEX, che possono risolvere questi problemi in pochi secondi, mostrando anche l'importanza di strumenti computazionali avanzati nella gestione di problemi decisionali. 
In sintesi, abbiamo chiarito meglio la struttura dei problemi decisionali e dei modelli di ottimizzazione. Tutti i problemi che affronteremo nelle varie applicazioni seguono questo schema, che ci permette di affrontare in modo chiaro ed efficiente la pianificazione, l'organizzazione e il controllo in contesti complessi. Ogni decisione richiede una profonda conoscenza del dominio da parte del decisore, che deve essere in grado di utilizzare al meglio gli strumenti a sua disposizione per risolvere i problemi, guidando e controllando il funzionamento delle macchine.
### Importanza del decisore e della tecnologia
Nonostante l'avanzamento della tecnologia, non saremo sostituiti dalle macchine. Le macchine sono strumenti che eseguono operazioni complesse, ma è il decisore, come un medico nel contesto sanitario, che deve avere la piena comprensione del dominio e guidare l'uso della tecnologia per ottenere anche i migliori risultati. Le macchine non possono lavorare autonomamente: devono infatti essere dirette dagli esperti per funzionare al massimo delle loro possibilità. 
#### Necessità di supporto decisionale
![[Pasted image 20250106011505.png]]
Nel contesto della gestione dei sistemi complessi, come quelli sanitari e clinici, le decisioni possono essere difficili da affrontare senza supporto di strumenti adeguati. Questo è il concetto principale: abbiamo bisogno di un supporto per garantire accuratezza, affidabilità, precisione e, spesso, tempestività.  in molti casi, il supporto fornito da strumenti come software, modelli e algoritmi è essenziale per affrontare le attività di pianificazione, organizzazione, programmazione e controllo. Non si risolve ogni problema con un singolo strumento, ma in molti contesti questi sistemi forniscono nu valido aiuto. 
#### Tassonomia delle attività decisionali
![[Pasted image 20250106011546.png]]
Le attività decisionali all'interno di un'organizzazione sanitaria possono essere classificate in tre livelli principali: strategico, tattico ed operativo. Questi livelli si distinguono in base all'orizzonte temporale delle decisioni che vengono prese:
1. Livello strategico: riguarda la pianificazione strategica a lungo termine. Qui si considerano le decisioni dei "piani alti" dell'organizzazione, come la direzione generale o la direzione sanitaria in un ospedale. A questo livello, si analizza il contesto esterno dell'organizzazione per comprendere, ad esmepio, le esigenze del territorio e sviluppare piani a lungo termine per le specialità cliniche. Le decisioni strategiche guardano oltre l'organizzazione stessa, valutando così lo sviluppo futuro e la domanda sanitaria. 
2. Livello tattico: si concentra sulla programmazione e controllo delle attività interne dell'ospedale in un orizzonte temporale più ridotto. Un esempio di decisione tattica potrebbe anche essere la scelta di aumentare il numero di posti di terapia intensiva di un reparto specifico, come la cardiochirurgia. In questo caso, le decisioni mirano a rispondere a esigenze immediate e a migliorare l'efficienza interna dell'ospedale. 
3. Livello operativo: riguarda le attività esecutive che si svolgono quotidianamente o settimanalmente. Le decisioni operative hanno un orizzonte temperale molto breve e vengono prese in tempo reale per risolvere problemi immediati. Ad esempio, si possono prendere anche decisioni operative sull'organizzazione di turni o l'allocazione delle risorse per affrontare un'emergenza. 
![[Pasted image 20250106011903.png]]
#### Modelli di ottimizzazione e processi decisionali
![[Pasted image 20250106011921.png]]
All'interno del processo decisionale complessivo, i modelli di ottimizzazione rappresentano solo una parte del sistema. Sebbene questi siano strumenti fondamentali per prendere decisioni razionali e ben strutturate, il processo decisionale richiede anche una visione più ampia che induce l'analisi dei dati, la valutazione delle alternative e integrazione di informazioni proveniente da diverse fonti. La classificazione dei livelli decisionali ci aiuta anche a comprendere meglio le varie fasi e a gestire i diversi orizzonti temporali che caratterizzano le decisioni all'interno di un'organizzazione sanitaria. 
#### Applicazione dei processi decisionali in sanità
![[Pasted image 20250106012016.png]]
Nei processi sanitari, come la definizione dei percorsi di cura o gestione di attività cliniche verranno utilizzati modelli e strumenti per supporto alle decisioni. Questi processi richiedono anche un approccio metodico ed organizzato, soprattutto quando si tratta di gestire risorse limitate e garantire anche la qualità dell'assistenza ai pazienti. La scelta dei modelli organizzativi efficaci è essenziale anche per ottimizzare le operazioni sanitarie e migliorarne l'efficienza complessiva del sistema. 
#### Ruolo del decisore umano e delle macchine
![[Pasted image 20250106012047.png]]
Nonostante l'uso sempre più diffuso di macchine e algoritmi nei processi decisionali, il ruolo del decisore umano rimane centrale. Le macchine non sostituiranno mai completamente l'esperienza e il giudizio dell'esperto umano, come un medico. Il compito del decisore è guidare le macchine, utilizzarle al meglio e prendere decisioni basate su una profonda comprensione del contesto e delle esigenze. Anche se le tecnologie possono eseguire calcoli complessi, è l'esperto umano che deve interpretare i risultati e adattarli al contesto specifico.
#### Architetture organizzative e processi ospedalieri
![[Pasted image 20250106012115.png]]
In un'organizzazione sanitaria, l'architettura può essere di tipo gerarchico o funzionale, ma l'approccio più moderno è quello basato sui processi. Questo approccio, considerato innovativo, mira a migliorare anche le prestazioni complessive dell'ospedale. Il direttore sanitario e il direttore generale definiscono i processi principali che caratterizzano l'attività dell'ospedale, e, sulla base di questi processi, viene poi strutturata l'architettura organizzativa. In questa fase, si decidono anche le persone coinvolte, i responsabili e chi eseguirà anche i vari compiti. 
#### Definizione degli obiettivi e del contesto
Quando si parla di obiettivi in questo contesto, non si fa riferimento solo alla minimizzazione dei costi, ma a una gamma più ampia di obiettivi organizzativi. Il contesto riguarda la definizione delle caratteristiche dell'ambiente in cui l'organizzazione opera. Una volta stabiliti gli obiettivi a livello macro e analizzato il contesto, si può anche formulare il problema decisionale. Questo processo include l'identificazione delle alternative possibili, osisa le diverse strade che possiamo seguire di modo da raggiungere gli obiettivi prefissati. 
#### Valutazione delle alternative e implementazione
Dopo aver identificato le possibili alternative (come ad esempio l'uso di aereo più treno, camion o solo treno), si procede con una valutazione delle stesse, in relazione agli obiettivi stabiliti. Successivamente, si attua anche una scelta e la si implementa all'interno dell'organizzazione. L'implementazione della decisione richiede anche un'attenta valutazione dei fattori del contesto e non è sempre semplice. Ad esempio, stabilire il numero dei medici da assegnare a uno specifico turno può sembrare facile, ma, in realtà, richiede considerare anche molti altri fattori. 
#### Monitoraggio e feedback
Una volta implementata una decisione, è importante anche monitorare il suo andamento per poi verificare che funzioni correttamente. Se qualcosa non funziona come previsto, si ritorna indietro per rivedere anche la decisione e apportare le necessarie correzioni. Questo processo di feedback è cruciale per garantire che le prestazioni siano ottimali e che la decisione sia adeguata al contesto in cui è stata applicata.
#### Struttura del processo decisionale
Il processo decisionale generale si suddivide in diverse fasi, quali includono la definizione degli obiettivi, l'analisi di contesto, formulazione del problema, identificazione delle alternative, scelta ed implementazione, seguita inoltre dal monitoraggio e dal feedback. Questo schema decisionale, già visto in precedenza, implica la considerazione degli scenari possibili (stati di natura) e delle conseguenze delle decisioni. 
#### Decisioni strutturate e non strutturate
Nel processo decisionale, è importante distinguere fra le decisioni strutturate e non. Le decisioni strutturate sono ripetittive e riguardano anche le attività operative o tattiche, come la gestione delle liste d'attesa per gli interventi chirurgici. Queste decisioni seguono uno schema predefinito e si ripetono anche periodicamente, ad esempio, settimanalmente o ogni 15 giorni. 
Le decisioni non strutturate, invece, riguardano questioni di livello strategico e sono anche più compelsse, con un impatto a lungo termine. Esempi di decisioni non strutturate includono la pianificazione a lungo termine dello sviluppo di specialità cliniche o delle risorse ospedaliere. Queste decisioni richiedono anche un'analisi più approfondita e coinvolgono orizzonti temporali medi o lunghi. 
#### Complessità delle decisioni strategiche
Le decisioni strategiche sono spesso complesse da definire, determinare ed attuare. Esempio attuale, che riguarda la sanità pubblica, è la decisione su dove costruire il nuovo ospedale di Cosenza. Questa scelta coinvolge molti stakeholder, ognuno dei quali con interessi diversi e talvolta anche contrastanti. Vi sono, inoltre, considerazioni oggettive da prendere in esame, come dati epidemiologici sul territorio da servire. Ad esempio, è necessario comprendere quali siano le caratteristiche sanitarie ed epidemiologiche della popolazione che l'ospedale dovrà assistere, sia che venga costruito a Cosenza, sia che venga posizionato chilometri più lontano. 
#### Decisioni strategiche compelsse: localizzazione dei centri di trapianto
Allargando il discorso, un altro esempio di decisione strategica complessa è la localizzazione dei centri di trapianto a livello nazionale. In questo caso, bisogna considerare una moltitudine di fattori, rendendo il processo decisionale estremamente articolato. Non si tratta di una semplice decisione operativa come quella di assegnare un intervento chirurgico in un determinato giorno, ma di un processo che richiede analisi approfondite e un'ampia considerazione delle implicazioni a lungo termine.
#### Tassonomia del processo decisionale
![[Pasted image 20250106012514.png]]
Nel processo decisionale, psosiamo costruire una tassonomia basata sugli scenari di riferimento in cui agisce anche il processo stesso. Se vi è un solo scenario, siamo in presenza anche di un processo decisionale deterministico, dove sappiamo esattamente come agire, dato che lo scenario è ben definito. Tuttavia, spesso vi troviamo di fronte a processi decisionali di natura aleatoria o random, dove lo scenario futuro è incerto e dobbiamo anche agire in base alla probabilità che certi eventi accadano. 
#### Decisioni aleatorie e gestione delle emergenze
Quando si parla di emergenze, siamo in presenza di un processo decisivo aleatorio. Non possiamo prevedere esattamente cosa accadrà in un determinato momento, come un incidente stradale o un'emergenza sanitaria improvvisa. Non c'è un unico scenario, e dobbiamo essere preparati a gestire l'incertezza. Per affrontare questi problemi, possiamo utilizzare modelli probabilistici che ci permettono di condizionare il rischio in base alla distribuzione delle probabilità.
#### Decisioni su insiemi finito e discreti
![[Pasted image 20250106012713.png]]
Nel contesto dei processi decisionali, spesso consideriamo insieme finiti e discreti di alternative. L'insieme $S$, che rappresenta lo spazio delle decisioni, sarà finito e composto da opzioni discrete. Ad esempio, se le varaibili decisionali $x_1$ e $x_2$ assumono valori interi, possiamo contare le alternative disponibili. Questo tipo di approccio ci permette di identificare chiaramente le opzioni ammissibili, come nel caso di scegliere fra trasporto tramite camion o camion più treno. Se l'insieme $S$ fosse continuo, conterrebbe infiniti punti e rappresenterebbe anche uno spazio denso, ma in questa sede ci si concentrerà solo sull'insieme discreto. 
### Processi dinamici e statici
Infine, possiamo distinguere anche fra processi dinamici e statici. Nei processi dinamici, la variabile tempo gioca un ruolo centrale, mentre nei processi statici il tempo non è considerato. Nei nostri esempi ed applicazioni, ci si concentrerà principalmente su processi statici, dove le decisioni vengono prese in un momento specifico senza considerare il cambiamento nel tempo. 
### Fotografia statica e obiettivi multipli
Quando si parla di una fotografia statica della situazione, intendiamo una rappresentazione momentanea del contesto decisionale, dove ci si concentra su uno o più obiettivi. La maggior parte dei problemi che si affronterà avrà solo un obiettivo, ma vi saranno casi anche a più obiettivi, come nel caso della gestione tattico-operativa delle sale operatorie. In questi contesti, spesso ci si trova a dover bilanciare obiettivi contrastanti, perchè i vari portatori di interesse possono avere anche priorità differenti
#### Presenza di un unico decisore
Nella maggior parte die processi decisionali che si analizzerà si presupporrà la presenza di un solo decisore, cioè la presenza di una singola persona che governa e gestisce il processo decisionale. Tuttavia, esistono motli contesti in cui ci sono più decisori, ciascuno con i propri interessi, il che introduce elementi di teroia dei giochi, in cui i decisori sono spesso in competizione fra loro. Anche se ci si limiterà a trattare processi con un solo decisore, è utile sapere che la teoria dei giochi modella situazioni con più attori, come ad esempio il gioco degli scacchi, dove due giocatori devono decidere le loro mosse in competizione
#### Sistemi di supporto alle decisioni
![[Pasted image 20250106012813.png]]
Un sistema di supporto alle decisioni (DSS - Decision Support System) è un artefatto software che aiuta il decisore nel processo decisionale. Questi sistemi includono vari componenti chiave:
1. Gestione dei dati: un layer che organizza e gestisce i dati necessari al processo decisionale
2. Gestione dei modelli: include il modello di ottimizzazione (il motore) che viene istanziato con i dati per risolvere il problema
3. Base di conoscenza: in alcuni casi, i sistemi includono una componente che formalizza la conoscenza del dominio, integrando modelli e dati. 
#### Conoscenza deduttiva e induttiva
![[Pasted image 20250106013003.png]]
Nel contesto dell'intelligenza artificiale e dei sistemi di supporto, si fa spesso riferimento a due tipi di conoscenza. 
- Conoscenza deduttiva: deriva da un ragionamento logico e viene spesso utilizzata nelle linee guida cliniche, che stabiliscono come diagnosticare e trattare determinate condizioni, come lo scompenso cardiaco. Le linee guida includono anche soglie specifiche per diagnosticare una patologia, offrendo un percorso decisionale logico basato su evidenze consolidate. 
- Conoscenza induttiva: si basa su esperienza concreta, spesso acquisita attraverso tecniche di data mining. Ad esempio, un medico con 10k pazienti trattati avrà un'esperienza superiore rispetto a un medico che ha visto solo 10 pazienti. Questa esperienza rappresenta una casistica retrospettiva che può essere formalizzata per estrarre conoscenza induttiva, migliorando le capacità decisionali in situazioni future. 
![[Pasted image 20250106013024.png]]
#### Importanza della conoscenza esperienziale
L'esperienza pratica di un medico, rappresentata dalla casistica trattata, costituisce una risorsa preziosa. Attraverso l'analisi di scenari passati, possiamo estrarre conoscenza ed applicarla a nuovi casi. Questa capacità di imparare dall'esperienza è ciò che rende un medico più competente. 
### Descrizione del problema di produzione
In questo problema, un'azienda farmaceutica produce due tipi di farmaci, A e B, utilizzando due linee di produzione, L1 e L2. Ogni confezione viene prodotta su una delle due linee, che lavorano in parallelo. Non è inoltre necessario che un farmaco passi da una linea all'altra durante il processo, perchè ogni linea può completare l'intera lavorazione autonomamente. 
Le due linee di produzione hanno capacità operative differenti:
- Linea L1: può operare fino a 1000 ore mensili
- Linea L2: può operare fino a 800 ore mensili
#### Tempi di produzione
I tempi necessari per produrre una confezione di farmaco variano in base al tipo di farmaco e alla linea utilizzata. I tempi vengono indicati in minuti. 
- **Farmaco A**:
    - **Linea L1**: 6 minuti
    - **Linea L2**: 24 minuti
- **Farmaco B**:
    - **Linea L1**: 36 minuti
    - **Linea L2**: 48 minuti
#### Costi di produzione
I costi di produzione includono sia i costi di lavorazione che quelli die componenti di base
- **Costi di lavorazione**:
    - **Linea L1**: 100 euro/ora
    - **Linea L2**: 150 euro/ora
- **Costi delle materie prime**:
    - **Farmaco A**: 40 euro per confezione
    - **Farmaco B**: 60 euro per confezione
#### Vincoli di produzione
Un vincolo importante riguarda la produzione del farmaco A:
- Il numero di confezioni di farmaco A prodotte su L1 deve essere almeno il doppio di quelle prodotte su L2. Questo vincolo può essere sintetizzato matematicamente: la produzione di L1 $\geq$  2 volte la produzione su L2. 
#### Prezzo di vendita
I prezzi di vendita dei farmaci sono i seguenti.
- **Farmaco A**: 90 euro per confezione
- **Farmaco B**: 120 euro per confezione
#### Obiettivo: massimizzazione del profitto
L'obiettivo è quello di formulare un modello di ottimizzazione che permetta di massimizzare il profitto mensile dell'azienda, rispettando così i vincoli imposti. Il profitto viene calcolato come la differenza fra i ricavi (prezzi di vendita) e i costi di produzione (lavorazione e materie prime). 
### Modello matematico
Il modello di ottimizzazione si basa su due componenti principali:
1. **Variabili decisionali**: Quante confezioni di farmaco **A** e **B** produrre su ciascuna linea ogni mese.
2. **Funzione obiettivo**: Massimizzare il profitto totale, che si ottiene sottraendo i costi dai ricavi.
Il piano di produzione mensile richiede la risoluzione di questo modello, che tiene conto delle diverse condizioni e vincoli (come la capacità delle linee e i costi) per determinare la quantità ottimale di farmaci da produrre su ciascuna linea, con l'obiettivo di massimizzare il profitto totale.
### Fasi del modello
- **Definizione delle variabili decisionali**: Quanto produrre di ogni tipo di farmaco su ciascuna linea.
- **Funzione obiettivo**: Maximizzare il profitto mensile.
- **Vincoli**: Rispetto dei limiti di capacità delle linee, dei tempi di produzione e delle relazioni tra le quantità prodotte (come il vincolo sul farmaco A).
#### Definizione del profitto e identificazione dei ricavi e dei costi
Il profitto è dato dalla differenza fra i ricavi e i costi. Per calcolarlo, dobbiamo identificare i ricavi, che dipendono invece dai prezzi di vendita, e i costi, che includono sia il costo delle materie prime che il costo di lavorazione. Quindi, se i ricavi sono 100 e i caosti sono 60, il guadagno sarà 40. Quando si formula un modello matematico per calcolare il profitto, dobbiamo esprimere i ricavi e i costi come funzioni delle decisioni prese riguardo alla produzione dei farmaci. 
#### Vincoli sulla produzione del Farmaco A
C'è un vincolo specifico nel problema: la quantità di farmaco A produtta su L1 deve essere lameno il doppio della quantità prodotta su L2. Questo vincolo può essere sintetizzato matematicamente come:
$x_{A1} \geq 2x_{A2}$ 
Dove:
- $x_{A1}$ è la quantità di farmaco A prodotta su L1
- $x_{A2}$ è la quantità di farmaco A prodotta su L2
#### Quantità di produzione su ogni linea 
Dal momento che le due linee di produzione sono indipendenti e lavorano in parallelo, dobbiamo considerare separatamente quanto produrre ogni mese su ciascuna linea per ogni farmaco:
- $x_{A1}$: quantità di farmaco A prodotta su L1
- $x_{A2}$: quantità di farmaco A prodotta su L2
- $x_{B1}$ quantità di farmaco B prodotta su L1
- $x_{B2}$: quantità di farmaco B prodotta su L2
Queste variabili rappresentano il numero di confezioni prodotte mensilmente su ciascuna linea. 
#### Vincoli sulle capacità delle linee di produzione
Ogni linea di produzione ha un limite massimo di ore mensili di utilizzo:
- La **linea L1** può operare al massimo per **1.000 ore** al mese.
- La **linea L2** può operare al massimo per **800 ore** al mese.
Il tempo necessario per produrre una confezione di farmaco varia a seconda del tipo di farmaco e della linea utilizzata:
- **Farmaco A** su **L1** richiede 6 minuti per confezione, che equivalgono a 0,1 ore.
- **Farmaco B** su **L1** richiede 36 minuti, equivalenti a 0,6 ore.
- **Farmaco A** su **L2** richiede 24 minuti per confezione, pari a 0,4 ore.
- **Farmaco B** su **L2** richiede 48 minuti, pari a 0,8 ore.
I vincoli di capacità sulle linee possono essere espressi come:
- Per L1: $0.1 ⋅ x_{A1} + 0.6 ⋅ x_{B1} \leq 1000$
- Per L2: $0.4 ⋅ x_{A2} + 0.8 ⋅ x_{B2} \leq 800$
#### Modello matematico: funzioni obiettivo e vincoli
La funzione obiettivo è quella di massimizzare il profitto totale. Il profitto si ottiene sottraendo i costi di produzione dai ricavi, che dipendono dalle quantità di farmaco prodotte e vendute
- Ricavi: $Ricavi = 90 ⋅ (x_{A1} + x_{A2}) + 120 ⋅ (x_{B1} + x_{B2})$
- Costi: $Costi = 100 ⋅ (0.1 ⋅ x_{A1} + 0.6 ⋅ x_{B1}) + 150 ⋅ (0.4 ⋅ x_{A2} + 0.8 ⋅ x_{B2}) + 40 ⋅ (x_{A1} + x_{A2}) + 60 ⋅ (x_{B1} + x{B2})$
L'obiettivo è massimizzare: $Profitto = Ricavi - Costi$
#### Vincoli di produzione e capacità
I vincoli includono:
1. Vincolo di capacità delle linee (espresse in ore mensili)
2. Vincolo sulla produzione del farmaco A: $x_{A1} \geq 2⋅x_{A2}$
3. Vincolo di integrità: le variabili decisionali devono essere numeri interi, poichè rappresentano confezioni di farmaco, che non possono essere frazionate. 
### Definizione della funzione obiettivo: ricavi e costi
Il profitto si ottiene dalla differenza fra i ricavi ed i cosit. Il primo passo è calcolare i ricavi, che sono determinati dai prezzi di vendita delle confezioni di farmaco A e B. Il prezzo di vendita per il farmaco A è di 90 euro per ocnfezione, mentre per il farmaco B è di 120 euro per confezione. Le quantità vendute dipendono dalla produzione su ciascuna linea di produzione (L1 e L2). 
Quindi, il calcolo dei ricavi è: 
- Ricavi farmaco A: $90 ⋅ (x_{A1} + x_{A2})$
- Ricavi farmaco B: $120 ⋅ (x_{B1} + x_{B2})$
Dove: 
- $x_{A1}$  e $x_{A2}$ sono la quantità di farmaco A prodotte su L1 e L2
- $x_{B1}$ e $x_{B2}$ sono le quantità di farmaco B prodotte su L1 e L2.
### Costi di produzione 
I costi di produzione includono due componenti principali:
1. Costi di lavorazione per l'utilizzo delle linee di produzione 
2. Costi delle materie prime per la produzione dei farmaci
#### Costi delle materie prime
Per il farmaco A, il costo delle materie prime è 40 euro per confezione, quindi: $40 ⋅ (x_{A1} + x_{A2})$
Per il farmaco B, il costo delle materie prime è 60 euro per confezione, quindi:  $60 ⋅ (x_{A1} + x_{A2})$
#### Costi di lavorazione
I costi di lavorazione sono proporzionali al tempo di produzione e al costo orario delle linee:
- Linea L1: il costo è di 100 euro per ora, ma produce una confezione di farmaco A richiede 6 minuti, che corrispondono a $0.1$ ore, quindi, il costo per produrre una confezione di A su L1 è: $100 ⋅ 0.1 ⋅ x_{A1} = 10 ⋅ x_{A1}$
  Per il farmaco B, su L1, che richiede 36 minuti ($0.6$ ore), il costo sarà: $100 ⋅ 0.6 ⋅ x_{B1} = 60 ⋅ x_{B1}$
- Linea L2: il costo è di 150 euro per ora. Produrre una confezione di A su L2 richiede 24 minuti (0.4 ore), quindi il costo sarà: $150 ⋅ 0.4 ⋅ x_{A2} = 60 ⋅ x_{A2}$
  Produrre una confezione di B su L2 richiede 48 minuti (0.8 ore), quindi il costo sarà: $150 ⋅ 0.8 ⋅ x_{B2} = 120 ⋅ x_{B2}$
### Funzione obiettivo
La funzione obiettivo da massimizzare è il prodotto Z, che si ottiene sottraendo i costi dai ricavi:
![[Pasted image 20241004134155.png]]
#### Vincoli
Oltre alla funzione obiettivo, il problema impone diversi vincoli:
1. Capacità massima delle linee
	1. Per L1: $0.1 ⋅ x_{A1} + 0.6 ⋅ x_{B1} \leq 1000$
	2. Per L2: $0.4 ⋅ x_{A2} + 0.8 ⋅ x_{B2} \leq 800$
2. Vincolo sulla produzione di farmaco A: la quantità A prodotta su L1 deve essere almeno il doppio di quella prodotta su L2: $x_{A1} \geq 2 ⋅ x_{A2}$
