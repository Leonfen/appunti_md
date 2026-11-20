# Agenti e ambiente nel machine learning
Durante l’introduzione, è stato delineato il contesto in cui operano gli **agenti** in un ambiente. Si è spiegato come ogni agente interagisca con l’ambiente attraverso **sensori** (che permettono di ottenere informazioni) e **attuatori** (che consentono di modificare lo stato dell’ambiente).
Sono stati definiti diversi **tipi di ambiente** e **tipologie di agenti**. L’attenzione si è concentrata sugli **agenti propositivi**, ovvero agenti che hanno un obiettivo specifico e prendono decisioni sulle azioni da compiere in funzione di questo obiettivo.
## Esempio guida: viaggio verso Bucarest
![[image-1056.png]]
Per comprendere meglio il concetto, è stato introdotto un esempio che accompagnerà anche le lezioni successive:  
Immaginiamo un agente che si trovi nella città di **Arad** e che debba raggiungere la città di **Bucharest** entro il giorno successivo. Il suo **goal** è dunque arrivare a destinazione entro un certo tempo.
Le azioni disponibili per l’agente consistono nel muoversi tra le città adiacenti, ossia collegate direttamente alla città in cui si trova.
Dallo stato iniziale, **Arad**, si può accedere a tre città, ma nessuna di esse è Bucarest. Se l’agente **non possiede una mappa** dell’ambiente (ossia non ha una rappresentazione interna del mondo), non può anticipare gli effetti delle sue azioni: non potrà osservare direttamente gli stati possibili dell’ambiente prima di agire e quindi agirà **casualmente**.
Al contrario, se l’agente ha **una rappresentazione dello spazio degli stati**, può osservare e pianificare una **strategia** che lo conduca al raggiungimento del suo obiettivo.
### Caratteristiche dell'ambiente e formulazione del problema
L’esempio appena descritto rientra in una specifica categoria di ambiente:
- **Osservabile**
- **Discreto**
- **Noto**
- **Deterministico**
È stata data una definizione formale del **problema della ricerca**, descritto come il processo di **identificazione di una sequenza di azioni** che consenta all’agente di passare da uno stato iniziale a uno stato finale (goal).
#### Insieme degli stati e funzione goal
È stato introdotto il concetto di **insieme degli stati**: $$S = \{ s_{1}, s_{2}, \dots, s_{n} \}$$Questo insieme comprende:
- Lo **stato iniziale**, ovvero la situazione in cui si trova l’agente al momento dell’inizio.
- Uno o più **stati goal**, ossia quelli in cui l’obiettivo dell’agente è soddisfatto.
Per verificare se uno stato è uno stato goal, si utilizza una funzione chiamata **goal test**: $$\text{goal test}(s):S \rightarrow \{ \text{true, false} \}$$Nel nostro esempio, il goal test può essere definito come:
> "Verifica se ti trovi nella città di Bucarest."

In casi più complessi, il goal test può richiedere una logica più articolata, ma ciò che conta è l’esistenza di una funzione che indichi se l’obiettivo è stato raggiunto.
#### Costo delle azioni e transizioni
Si è parlato anche del **costo di una transizione**: $$\text{cost}(s_{i}, a, s_{j})$$Dove.
- $s_{i}$ e $s_{j}$ sono due stati
- $a$ è l'azione che porta da $s_{i}$ a $s_{j}$
- il costo rappresenta l'onere associato a questa transizione (tempo, distanza, risorse, ecc).
#### Rappresentazione a grafo degli stati
Gli **stati** dell’ambiente e le **azioni** possono essere rappresentati tramite un **grafo**:
- **Nodi**: rappresentano gli stati dell’ambiente.
- **Archi**: rappresentano le azioni possibili tra stati.
Se esiste un’azione che collega due stati, allora tra i rispettivi nodi del grafo esiste un **arco diretto**.  
Un **cammino** in questo grafo rappresenta una **sequenza di azioni** che porta l’agente da uno stato iniziale a uno stato finale (goal).
Nel nostro esempio, il grafo rappresenta le **città** come nodi e i **collegamenti stradali** come archi. Un cammino nel grafo corrisponde a un **percorso tra città**, e quindi a una potenziale soluzione del problema.
#### Definizione di soluzione
Con il linguaggio introdotto, una **soluzione** è formalmente definita come un **cammino nel grafo** degli stati: $$\pi = \left \langle a_{1}, a_{2}, \dots, a_{k} \right \rangle$$Tale che: $$s_0 \xrightarrow{a_1} s_1 \xrightarrow{a_2} \cdots \xrightarrow{a_k} s_k$$e dove $s_{0}$ è lo stato iniziale e $s_{k}$ è uno degli stati goal.
#### Soluzione ottima e molteplicità dei cammini
Nel contesto del problema di ricerca, una **soluzione** è definita come una qualunque sequenza di azioni che conduca l'agente dallo **stato iniziale** a uno **stato goal**. Tuttavia, possono esistere **più soluzioni valide**, ossia più cammini distinti che permettono di raggiungere lo scopo desiderato. Tra tutte queste, la **soluzione ottima** è quella con **costo minimo**: $$\text{Soluzione ottima} = \arg \min_{\pi \in \Pi} \text{Costo}(\pi)$$Dove $\Pi$ è l'insieme di tutti i cammini che portano a uno stato goal e $\text{Costo}(\pi)$ rappresenta il costo totale del cammino $\pi$.
Quindi, l'obiettivo dell’agente non è solo raggiungere uno stato finale, ma farlo **minimizzando il costo complessivo**.
#### Concetto di costo: distanza e benefici
Il **costo** associato a un’azione può rappresentare vari elementi, a seconda dell’applicazione. In generale, può essere una misura negativa (es. tempo, distanza, risorse) oppure positiva (es. beneficio o guadagno).
Nel nostro esempio pratico del viaggio tra città, il costo è rappresentato dalla **distanza in chilometri** tra due città. Tuttavia, nulla vieta che tale costo venga **modificato** per includere anche altri fattori, come traffico, rischi o altri parametri ambientali.
#### Rappresentazione tramite grafo: caso delle città
Nella rappresentazione grafica:
- **Nodi (stati)**: rappresentano le città.
- **Archi (azioni)**: rappresentano i collegamenti stradali tra città.
L'agente, attraverso i propri **sensori**, percepisce la città in cui si trova. Dunque, ogni **stato** è definito dalla città attuale, e ogni **transizione** (arco) è definita da uno spostamento verso una città adiacente. Il **costo** associato a ogni arco è la distanza chilometrica tra le due città collegate.
In questo esempio:
- **Stato iniziale**: città di Arad.
- **Stato goal**: città di Bucharest.
Già a una prima analisi della mappa, si può osservare che **esistono più percorsi** che collegano Arad a Bucharest. Per esempio:
- Percorso diretto passando per Sibiu.
- Percorso passando da Timisoara e Lugoj.
- Percorsi più lunghi e meno efficienti che includono giri intermedi tra città collegate.
Naturalmente, i percorsi più lunghi, con deviazioni inutili, avranno un **costo totale maggiore** e quindi non rappresentano soluzioni ottimali.
### Esempio alternativo: l'ambiente dell'aspirapolvere
![[image-1057.png]]
Un secondo esempio utile, anche se meno intuitivamente mappabile su un grafo, è quello dell’**agente aspirapolvere**.
#### Descrizione dell'ambiente
L’ambiente è composto da **due celle** (a sinistra e a destra), ognuna delle quali può essere **pulita** o **sporca**. L'agente può:
- Spostarsi a **sinistra**,
- Spostarsi a **destra**,
- **Pulire** la cella in cui si trova.
#### Regole comportamentali
- Se l'agente si trova nella cella sinistra e tenta di andare a sinistra, **rimane fermo**.
- Analogamente, se si trova nella cella destra e tenta di andare a destra, non cambia posizione.
- Se esegue l’azione di pulizia in una cella già pulita, **non cambia nulla** nello stato dell’ambiente.
#### Struttura degli stati
A differenza dell’esempio precedente, qui lo stato è rappresentato da **tre componenti**:
1. Posizione dell’aspirapolvere (sinistra o destra),
2. Stato della cella sinistra (pulita o sporca),
3. Stato della cella destra (pulita o sporca).
Dato che ogni cella può essere in due stati (pulita/sporca) e l’aspirapolvere può trovarsi in due posizioni (sinistra/destra), il numero totale di stati è: $$2(\text{Posizioni}) \times 2(\text{Stati cella sinistra}) \times 2(\text{Stati cella destra}) = 8$$Quindi, l’ambiente possiede esattamente **otto stati distinti**. Ogni stato può essere rappresentato, ad esempio, come: 
- [Posizione: sinistra, sinistra: Pulito, Destra: Sporco]
- [Posizione, destra, sinistra: Sporco, Destra: Sporco]
e così via, fino a coprire tutte le possibili combinazioni.
### Stati e stati goal nell'ambiente dell'aspirapolvere
![[image-1058.png]]
Gli **stati** dell’ambiente dell’aspirapolvere sono descritti da tre informazioni fondamentali:
1. La **posizione dell’aspirapolvere** (destra o sinistra),
2. Lo stato della **cella sinistra** (pulita o sporca),
3. Lo stato della **cella destra** (pulita o sporca).
Tra questi, gli **stati goal** sono quelli in cui **entrambe le celle sono pulite**, indipendentemente dalla posizione dell’aspirapolvere. Quindi:
- Stato goal 1: pulito-pulito, aspirapolvere a sinistra
- Stato goal 2: pulito-pulito, aspirapolvere a destra
Il nostro obiettivo è **raggiungere uno qualsiasi** di questi due stati.
#### Ipotesi di costo costante
Si assume che **tutte le azioni abbiano lo stesso costo**. Questo semplifica il problema poiché ogni azione ha un impatto identico sul costo totale del cammino. In alternativa, il modello può essere esteso includendo costi diversi per ogni azione, ma tale generalizzazione non è rilevante in questo contesto introduttivo.
#### Rappresentazione del problema come grafo
Il problema è modellato come un **grafo di transizioni**, dove:
- **I nodi** rappresentano gli stati dell’ambiente,
- **Gli archi** rappresentano le azioni (muoversi a sinistra, muoversi a destra, pulire).
Il grafo ha la seguente struttura a tre livelli:
- In alto: **stati sporco-sporco** (due nodi: uno con l’aspirapolvere a sinistra, uno a destra).
- Al centro: **stati misti** (sporco-pulito e pulito-sporco).
- In basso: **stati goal** (pulito-pulito con l’aspirapolvere a sinistra o destra).
Le transizioni tra nodi riflettono le regole di comportamento:
- Le azioni di movimento spostano l’aspirapolvere, ma non modificano lo stato di pulizia.
- L’azione **Clean** (pulizia) ha effetto solo se la cella è sporca; altrimenti non modifica lo stato.
In casi come questi, si verifica un **auto-loop** nel nodo del grafo, ovvero un'azione che lascia invariato lo stato. Questo accade, ad esempio, quando si tenta di pulire una cella già pulita o ci si muove "fuori" dal limite (es. andare a sinistra quando si è già nella cella sinistra).
#### Strategia ottima per la pulizia
Supponiamo che lo **stato iniziale** sia quello in alto a sinistra: aspirapolvere a sinistra, entrambe le celle sporche.
Da ogni nodo del grafo, l’agente può eseguire **tre azioni**:
- Spostarsi a destra,
- Restare nella stessa posizione tentando di muoversi in una direzione impossibile,
- Pulire.
In questo stato iniziale, l’azione ottimale è
1. **Pulire** la cella sinistra (azione `Clean`),
2. **Spostarsi a destra** (azione `Right`),
3. **Pulire** la cella destra (azione `Clean`).
La sequenza Clean - Right - Clean è la **soluzione ottima**, in quanto soddisfa l’obiettivo utilizzando il **minor numero di azioni** e, dato il costo uniforme, comporta il **costo minimo**.
Naturalmente, esistono altre sequenze di azioni che raggiungono uno stato goal, ma sono **meno efficienti** (più lunghe) e quindi **non ottimali**.
#### La complessità del problema in scenari generici
Sebbene in questo esempio sia possibile **disegnare il grafo delle transizioni** e individuare visivamente la soluzione ottima, in scenari più complessi questo approccio diventa rapidamente impraticabile.
Le difficoltà principali sono:
- L’**esplosione combinatoria** degli stati (numero di possibili configurazioni dell’ambiente),
- La **non uniformità dei costi**: in molti casi, non tutte le azioni hanno lo stesso costo.
Pertanto, anche se si riuscisse a trovare il **cammino più breve in termini di numero di azioni**, questo **non garantisce** che il cammino sia il più economico. Un esempio tipico è quello del percorso tra città, dove:
- Un cammino con **meno azioni** (meno città attraversate) può **avere un costo maggiore**,
- Il cammino ottimo può invece includere più passaggi ma con **costi inferiori per ciascuna tratta**.
Ad esempio, il percorso Arad - Fagaras - Bucharest potrebbe essere il più corto in termini di numero di azioni, ma **non il più conveniente** se la distanza complessiva fosse maggiore rispetto ad altri cammini.
#### Soluzione ottima vs soluzione più breve
Un punto fondamentale da tenere presente è che **la soluzione con la sequenza di azioni più breve non è sempre la soluzione ottima**. Questa equivalenza si verifica **solo** nel caso in cui **tutte le azioni abbiano lo stesso costo**. In tali condizioni, ridurre il numero di azioni equivale a ridurre il costo totale; quindi: soluzione ottima = soluzione più corta.
In casi più generali, dove le azioni hanno costi differenti, una sequenza più breve potrebbe risultare **più costosa** rispetto ad altre più lunghe ma con azioni meno onerose. Questo è un aspetto cruciale da comprendere prima di passare agli **algoritmi di risoluzione**.
### Eight puzzle: esempio di spazio di stati complesso
![[image-1059.png]]
Per illustrare la complessità crescente dei problemi, viene introdotto l’**Eight Puzzle** (o più comunemente noto come **8-Puzzle**). Si tratta di un gioco in cui si dispone di una griglia 3x3 contenente **otto numeri (da 1 a 8)** e un **quadratino vuoto**. Le azioni possibili sono:
- Spostare il quadratino vuoto verso **destra**, **sinistra**, **in alto** o **in basso**.
L’obiettivo è ordinare le cifre **per righe**, ottenendo una delle configurazioni finali desiderate. In questo contesto
- **Stato iniziale**: una configurazione qualunque.
- **Stati goal**: tutte le configurazioni ordinate in riga (il quadratino vuoto può trovarsi in varie posizioni, purché i numeri siano in ordine).
#### Numero di stati nel puzzle
Il numero totale di configurazioni possibili, ovvero lo **spazio degli stati**, è dato da tutte le permutazioni possibili dei **nove simboli** (otto numeri e uno spazio vuoto): $$|\mathcal S| = 9! = 362880$$È evidente che **non è praticabile costruire il grafo completo** delle transizioni. Inoltre, **anche tra gli stati goal esistono delle differenze**: alcune configurazioni ordinate sono raggiungibili più facilmente di altre, a seconda della posizione del quadratino vuoto. Non sempre il passaggio tra due stati "simili" è banale, anche se la differenza tra le configurazioni appare minima.
#### Necessità di algoritmi di ricerca
Questo esempio evidenzia la necessità di algoritmi in grado di:
- **Esplorare lo spazio degli stati** in modo sistematico,
- Costruire implicitamente il grafo delle transizioni,
- **Identificare soluzioni ottimali** o almeno soluzioni valide.
È proprio da qui che nasce lo studio degli **algoritmi di ricerca** nel contesto dell'intelligenza artificiale e del machine learning.
#### Problema delle otto regine
![[image-1060.png]]
Un altro esempio classico è quello del problema delle **Otto Regine**. L'obiettivo è posizionare **otto regine** su una **scacchiera 8×8** in modo che nessuna regina **attacchi** un’altra, cioè:
- Nessuna regina nella **stessa riga**,
- Nessuna nella **stessa colonna**,
- Nessuna sulla **stessa diagonale**.
Un esempio di **stato non valido** è una configurazione in cui due regine si trovano sulla stessa diagonale.
#### Formalizzazione del problema
Ci sono due modi comuni per formalizzare questo problema:
1. **Costruzione incrementale**: si aggiunge una regina alla volta, verificando di non violare le regole.
2. **Stato completo**: tutte le regine sono già sulla scacchiera, e si spostano per cercare una configurazione valida.
In entrambi i casi, lo **spazio degli stati** e lo **spazio delle soluzioni** è molto ampio, molto più grande rispetto all’8-Puzzle, rendendo necessaria un’analisi algoritmica ancora più efficiente.
### Espansione: congettura di Nous
Infine, si fa riferimento a un altro problema, descritto come **una formalizzazione della Congettura di Nous**, simile a quella di Govanz. L’idea è partire da uno **stato iniziale costituito da un numero intero**, ad esempio: $$s_{0} = 4$$Da qui, si ipotizza una dinamica (non ancora descritta nel dettaglio) in cui si effettuano trasformazioni sul numero secondo regole specifiche.
L’importanza di questo esempio risiede nel fatto che anche un problema apparentemente semplice, come partire da un numero intero, può generare **spazi di stati ampi e complessi**, con necessità di **strategie di esplorazione e risoluzione sistematiche**.
#### Stati come numeri interi e operazioni possibili
![[image-1061.png]]
In questo esempio, tutti gli **stati** sono rappresentati da **numeri interi**. Si parte dallo stato iniziale definito come il numero intero: $s_{0} = 4$
Da ciascuno stato è possibile applicare **una tra tre operazioni**.
1. **Radice quadrata**: $\sqrt{ n }$
2. **Fattoriale**: $n!$
3. **Floor** (approssimazione per difetto)
   Questa operazione è utile poiché, ad esempio, applicando la radice quadrata si ottiene spesso un numero reale. Per mantenere la coerenza con l’insieme degli interi, si applica il floor.
### Formalizzazione dei modelli
Possiamo descrivere formalmente il problema come segue:
- **Stati**: $\mathbb N$ (numeri interi non negativi)
- **Stato iniziale**: $s_{0} = 4$
- **Stato goal**: un intero specificato dall'utente
- **Azioni**: applicazione di una delle tre operazioni disponibili
- **Costo**: uguale per tutte le azioni, dato che non si intende favorirne una rispetto alle altre. 
#### Espansione dello spazio degli stati
Negli esempi precedenti (aspirapolvere, 8-puzzle, otto regine), lo **spazio degli stati** era ampio ma **finito**:
- Aspirapolvere: 8 stati
- 8-puzzle: $9! = 362880$
- Otto regine: spazio ancora più grande
In questo nuovo esempio, però, lo spazio degli stati è **infinitamente grande**, poiché comprende **tutti gli interi**. Questo rende **impraticabile la rappresentazione esplicita** del grafo delle transizioni. Da qui nasce la necessità di utilizzare **algoritmi di esplorazione** che operano in modo efficiente anche in spazi infiniti.
#### Esempio pratico: pianificazione di viaggi
![[image-1062.png]]
Un’applicazione reale di questi concetti si trova nei sistemi di **travel planning**, come ad esempio _Skyscanner_. In questi strumenti, l’utente inserisce un **aeroporto di partenza** e una **destinazione**, e il sistema restituisce una combinazione di voli ottimale.
##### Stati e transizioni
In questo contesto:
- **Stati** = (Aeroporto, Orario)
- **Azioni** = prendere un volo che parte **dopo** orario corrente da un certo aeroporto
Ogni **azione** trasforma uno stato iniziale in uno stato successivo, dove:
- La **posizione** cambia in base alla destinazione del volo
- L’**orario** corrente viene aggiornato all’orario di **arrivo del volo**
##### Esempio formale
Dato uno stato: $$s = (\text{Milano Malpensa, 10.00})$$e un volo che parte alle 11:00 per Berlino con arrivo alle 13:00, allora la transizione conduce al nuovo stato: $$s' = (\text{Berlino, 13.00})$$
##### Modelli di costo personalizzabili
A differenza degli esempi precedenti, qui il **costo** associato a ogni azione può essere **molto articolato** e dipendere da diverse preferenze dell’utente. Alcuni criteri di ottimizzazione sono:
- **Costo monetario**
- **Tempo totale di volo**
- **Tempo totale di attesa**
- **Numero di scali/cambi**
#### Ottimizzazione per numero di scali
Se l’obiettivo dell’utente è **minimizzare il numero di cambi**, allora si può assegnare **lo stesso costo a ogni volo** (azione). In questo modo, la soluzione ottima sarà quella con il **minor numero di azioni**, e quindi con **meno cambi**.
#### Ottimizzazione multi-criterio
L’utente può anche preferire **una combinazione di fattori**. In questo caso, si può definire una **funzione di costo composita**, ad esempio: $$\text{Costo} = w_{1} \cdot \text{costo monetario} + w_{2} \cdot \text{tempo di volo}$$Dove $w_{1}$ e $w_{2}$ sono **pesi** che riflettono la priorità dell'utente
# Ricerca nel grafo
Nel contesto della ricerca automatica applicata al _machine learning_, può accadere che la rappresentazione completa del grafo di stati del problema risulti impraticabile a causa delle limitazioni computazionali o di memoria. In questi casi, non è possibile costruire l'intera struttura a priori, ed è necessario ricorrere ad approcci più efficienti per esplorare solo le parti del grafo rilevanti alla ricerca della soluzione.
## Algoritmo di ricerca: struttura generale
![[image-1063.png]]
Tutti gli algoritmi di ricerca che verranno analizzati condividono una struttura concettuale simile. In primo luogo, si formula un **algoritmo generico di ricerca**, il quale fornisce uno schema base. Su questo schema si costruiscono poi le diverse varianti che si distinguono principalmente per il modo in cui gestiscono alcune componenti fondamentali, come ad esempio la frontiera.
### Albero di ricerca come struttura operativa
Poiché il grafo completo può risultare troppo grande da rappresentare, viene esplorata una struttura derivata chiamata **albero di ricerca**. L’albero di ricerca non è altro che una rappresentazione parziale e dinamica del grafo, costruita progressivamente man mano che si esplorano nuove porzioni dello spazio degli stati.
Formalmente, un albero di ricerca è una struttura ad albero (quindi un grafo senza cicli e con una gerarchia direzionale ben definita) in cui:
- La **radice** rappresenta lo **stato iniziale** del problema;
- Ogni **ramificazione** corrisponde a una possibile azione che porta da uno stato a uno stato successivo;
- I **nodi figli** rappresentano gli **stati raggiungibili** da quelli genitori.
L’albero di ricerca rappresenta una **visione locale** del grafo originale, centrata sul punto di partenza e in continua espansione.
### Espansione dei nodi e aggiornamento dell'albero
Durante l’esecuzione dell’algoritmo, l’albero si aggiorna dinamicamente. In particolare, **espandere un nodo** significa generare tutti i suoi figli, ossia tutti gli stati che si possono ottenere applicando le azioni disponibili nello stato rappresentato da quel nodo.
Il processo di espansione può essere definito formalmente come: $$\text{Espansione(n)} = \{ n_{1}, n_{2}, \dots, n_{k} \} \quad \text{tali che }n_{i} = \text{Risultato}(n, a_{i})$$Dove $a_{i}$ è un'azione applicabile in $n$ e $\text{Risultato}(n, a_{i})$ è lo stato raggiunto. 
#### Definizione e ruolo della frontiera
Durante la costruzione dell’albero, esistono nodi che ancora non sono stati espansi. Questi sono detti **nodi foglia** e rappresentano gli stati per cui:
- Non sono ancora state applicate le azioni disponibili (quindi non si conoscono ancora i loro figli);
- Oppure le azioni applicate non hanno prodotto nuovi stati (stati terminali).
L'insieme dei nodi foglia ancora da espandere viene chiamato **frontiera**.
Formalmente, la **frontiera** è definita come: $$\text{Frontiera} = \{ n \in \text{Nodi foglia} \; | \; n \text{ non ancora espanso} \}$$Questa struttura è **fondamentale** perché è su di essa che gli algoritmi di ricerca agiscono per decidere quale sarà il prossimo nodo da espandere.
#### Gestione della frontiera
La gestione della frontiera è l’aspetto che più caratterizza i diversi algoritmi di ricerca. Infatti, la **strategia di espansione**, ossia la logica con cui si sceglie il prossimo nodo dalla frontiera, determina il comportamento complessivo dell’algoritmo.
Le tre operazioni fondamentali sulla frontiera sono:
1. **Verifica di vuotezza**:
    - Controllare se la frontiera è vuota per determinare se la ricerca può continuare.
2. **Estrazione del nodo successivo**:
    - Stabilire un criterio per selezionare il nodo da espandere tra quelli presenti.
3. **Inserimento di nuovi nodi**:
    - Aggiungere i nodi figli generati dall'espansione del nodo corrente.
In formula pseudocodificata:
```python
while not frontier.is_empty():
    n = frontier.extract()
    if goal_test(n):
        return solution
    frontier.insert_all(expand(n))
```
In sintesi, la costruzione e la gestione dell’albero di ricerca, e in particolare della sua frontiera, costituiscono i meccanismi fondamentali alla base di ogni algoritmo di ricerca nel contesto del _machine learning_ e dell’intelligenza artificiale. Le differenze tra le varie strategie (come ricerca in ampiezza, profondità, best-first, A*, ecc.) derivano principalmente da **come si gestisce la frontiera**.
### Operazioni fondamentali sulla frontiera
![[image-1064.png]]
Nel contesto degli algoritmi di ricerca, un elemento centrale è la **frontiera**, ovvero l’insieme dei nodi ancora da esplorare. Le operazioni fondamentali che qualsiasi algoritmo deve essere in grado di eseguire sulla frontiera sono tre:
1. **Verificare se la frontiera è vuota**: questo serve a stabilire se la ricerca può proseguire oppure è terminata.
2. **Estrarre un nodo**: occorre un criterio per selezionare il prossimo nodo da espandere.
3. **Inserire nuovi nodi**: dopo l’espansione, è necessario aggiungere i nodi generati alla frontiera.
L’**ordine con cui i nodi vengono immagazzinati e successivamente estratti** dalla frontiera è ciò che distingue i vari algoritmi di ricerca. A seconda di questa logica (FIFO, LIFO, priorità, euristiche), si ottengono comportamenti completamente diversi.
#### Insieme degli stati esplorati (explored set)
Un ulteriore componente cruciale è l’**insieme degli stati già esplorati**, comunemente chiamato _explored set_. Questo insieme serve a tenere traccia di tutti i nodi già visitati durante l’esplorazione del grafo, per evitare di ritornare su stati già analizzati.
Evitare di esplorare più volte lo stesso stato è essenziale per prevenire **cicli**, ossia cammini che riportano a stati già visitati. Questo è importante perché, nel contesto di problemi con **costi non negativi**, un cammino ciclico non può far parte della soluzione ottima. Infatti, se un cammino contiene un ciclo e ha un certo costo $C$, è sempre possibile eliminarlo per ottenere un cammino più breve e di costo minore.
##### Considerazione sui costi negativi
La garanzia che un ciclo non è presente in una soluzione ottima è valida **solo se tutti i costi sono non negativi**: $$\forall a \in A, \quad \text{costo}(a) \geq 0$$Nel caso in cui esistano **azioni a costo negativo**, questa proprietà non è più valida. Se un ciclo ha un costo negativo, ad esempio -2, allora si può ripetere il ciclo un numero arbitrario di volte, riducendo indefinitamente il costo totale: $$C_{\text{totale}} = C_{\text{iniziale}} + n \cdot -2 \quad \text{con n} \to \infty$$In tale scenario, **non esiste un costo minimo finito**, e il problema diventa indefinito. Tuttavia, nel nostro contesto operativo, assumiamo che tutti i costi siano **non negativi**, quindi ci interessa evitare i cicli semplicemente per efficienza e correttezza computazionale.
#### Esempio: ricerca sulla mappa della romania
![[image-1065.png]]
Consideriamo il classico esempio della mappa della Romania. Supponiamo che lo stato iniziale sia la città di **Arad**. Espandendo questo nodo, si ottengono tre città adiacenti: **Sibiu**, **Timisoara** e **Zerind**. Queste costituiranno i figli del nodo _Arad_ nell’albero di ricerca.
Successivamente, supponiamo di espandere **Sibiu**. Dal grafo si osserva che Sibiu è collegata a quattro città, tra cui nuovamente **Arad**. Se non tenessimo traccia dei nodi già esplorati, Arad verrebbe reinserita nella frontiera, con il rischio di generare un ciclo continuo: Arad → Sibiu → Arad → Sibiu, e così via.
Questo comporterebbe la **costruzione infinita dell’albero**, impedendo la convergenza dell’algoritmo. È quindi fondamentale utilizzare un _explored set_ per evitare di riesplorare i nodi già visitati.
#### Algoritmi con o senza explored set
Non tutti gli algoritmi di ricerca necessitano dell'**insieme degli stati esplorati**. Alcuni, per come sono progettati, **non rischiano** di ricadere nello stesso stato più volte. Altri, invece, senza questa struttura, **incorrerebbero sistematicamente in cicli**.
Pertanto, la presenza o meno di un Explored Set dipende dal tipo di algoritmo utilizzato e dalla **natura del problema**.
### Criteri di valutazione degli algoritmi di ricerca
Per analizzare e confrontare gli algoritmi di ricerca nel contesto del _machine learning_, considereremo tre proprietà fondamentali:
#### Completezza
Un algoritmo è **completo** se è in grado di trovare una soluzione **quando essa esiste**. Questo garantisce che, nel caso in cui esista almeno un cammino verso lo stato obiettivo, l’algoritmo riuscirà prima o poi a trovarlo.
#### Ottimalità
Un algoritmo è **ottimo** se trova **sempre** la soluzione a **costo minimo** tra tutte le soluzioni possibili. In altri termini, la soluzione restituita non è solo valida, ma è anche la migliore secondo una funzione di costo: $$\text{Soluzione ottima} \Rightarrow \min_{p \in \mathcal P} \text{costo}(p)$$Dove $\mathcal P$ è l'insieme di tutti i cammini che portano alla radice al nodo obiettivo. 
#### Complessità
Infine, valuteremo ciascun algoritmo in termini di **efficienza computazionale**, considerando:
- **Tempo di esecuzione**: il numero di operazioni necessarie a trovare la soluzione;
- **Spazio di memoria**: la quantità di memoria necessaria per mantenere la frontiera, gli stati esplorati, e altre strutture dati interne.
### Proprietà degli algoritmi di ricerca
![[image-1066.png]]
Nel contesto della ricerca automatica, ad esempio nella risoluzione di problemi tramite _search-based learning_, ogni algoritmo viene valutato in base a specifiche proprietà.
Le prime due proprietà, **completezza** e **ottimalità**, sono di natura **booleana**:
- Un algoritmo è **completo** se riesce a trovare una soluzione ogni volta che essa esiste.
- Un algoritmo è **ottimo** se riesce a trovare **sempre** la soluzione di **costo minimo**.
Queste proprietà non ammettono mezze misure: o sono soddisfatte o non lo sono.
#### Complessità computazionale: tempo e spazio
La terza proprietà riguarda invece la **quantità di risorse computazionali richieste** per eseguire l’algoritmo. Essa è di tipo **quantitativo** e si misura principalmente secondo due criteri:
1. **Numero di nodi generati ed espansi**: questo valore è indicativo del **tempo di esecuzione**.
2. **Numero massimo di nodi mantenuti nella frontiera**: rappresenta l’**uso della memoria** necessaria durante la ricerca.
Assumendo che ogni operazione di espansione di un nodo richieda tempo costante, allora: $$\text{Tempo totale } \propto \text{ Numero totale di nodi espansi}$$Mentre lo spazio necessario in memoria sarà proporzionale al **massimo numero di nodi nella frontiera** in un dato momento.
#### Parametri strutturali: fattore di ramificazione e profondità
Le prestazioni di un algoritmo dipendono da due parametri fondamentali della struttura del grafo o dello spazio di ricerca:
- **Fattore di ramificazione (branching factor)**: indicato con $B$, rappresenta il **numero medio o massimo di figli** (stati successori) per ogni nodo. In termini pratici, è il numero di azioni applicabili a ogni stato.
- **Profondità della soluzione (depth)**: indicata con $d$, rappresenta la **minima distanza** (in termini di numero di passaggi) dallo stato iniziale a uno stato obiettivo (goal).
### Algoritmo generico di ricerca
Tutti gli algoritmi di ricerca che tratteremo condividono la stessa struttura di base. L’idea generale consiste nel costruire un albero di ricerca a partire dalla radice (lo stato iniziale), esplorando progressivamente i nodi secondo una determinata strategia.
#### Inizializzazione
All’inizio:
- L'**insieme degli stati esplorati** $E$ è vuoto.
- La **frontiera** $F$ contiene un solo nodo: la **radice**, corrispondente allo **stato iniziale**.
#### Ciclo di ricerca
![[image-1067.png]]
L'algoritmo procede in maniera iterativa: 
```python
while not frontier.is_empty():
    n = frontier.extract()
    if goal_test(n):
        return solution(n)
    if n not in explored:
        explored.add(n)
        frontier.insert_all(expand(n))
```
Formalmente:
1. **Controllo della frontiera**:
    - Se $F = \emptyset$ e non è stata trovata una soluzione, significa che **non esiste alcun percorso** dallo stato iniziale a uno stato goal.
2. **Estrazione di un nodo**:
    - Si estrae un nodo $n$ dalla frontiera. L'ordine di estrazione definisce la **strategia** di ricerca (e quindi l’algoritmo specifico).
3. **Test obiettivo**:
    - Si applica il **goal test** per verificare se $n$ è uno **stato obiettivo**.
    - Se lo è, la ricerca termina: la **soluzione** è il percorso dalla radice a $n$.
4. **Espansione**:
    - Se il nodo $n$ **non è un goal**, allora:
        - Se $n \in E$, lo si **ignora** per evitare riesplorazioni.
        - Altrimenti:
            - Si inseriscono nella frontiera tutti i **figli** di $n$, ottenuti tramite le azioni applicabili.
            - Si aggiunge $n$ all’insieme $E$, per evitare futuri cicli.
##### Schema in pseudocodice
```pseudocode
function GenericSearch(initial_state):
    F ← {initial_state}
    E ← ∅
    
    while F ≠ ∅:
        n ← Extract(F)
        if GoalTest(n):
            return PathTo(n)
        if n ∉ E:
            E ← E ∪ {n}
            F ← F ∪ Expand(n)
    return failure
```
Il comportamento specifico dell’algoritmo dipende **dalla modalità di estrazione del nodo dalla frontiera**. Questo singolo dettaglio genera molteplici strategie: ricerca in ampiezza (BFS), profondità (DFS), ricerca informata (Best-First, A*, ecc.).
Tutti gli algoritmi si basano su questi elementi fondamentali:
- la **frontiera** come insieme degli stati raggiunti ma non ancora esplorati,
- l’**insieme degli esplorati** per evitare cicli,
- una **funzione di espansione** che genera nuovi stati,
- e un **test obiettivo** per determinare il successo.
### Struttura generica degli algoritmi di ricerca
La struttura di base di un algoritmo di ricerca è concettualmente semplice: si prende un nodo dalla **frontiera** e si verifica se rappresenta uno stato **goal**. Se sì, la ricerca termina con successo. Altrimenti, il nodo viene **espanso**, ossia si generano tutti i suoi **successori**, che vengono inseriti nella frontiera per essere considerati in seguito. Questa idea, sebbene semplice, costituisce il nucleo di numerosi algoritmi di ricerca applicati anche nel contesto del _machine learning_, ad esempio nella _path planning_, nella _decision tree construction_ o nell’apprendimento con esplorazione strutturata.
#### Ricerca in ampiezza (Breath-First Search)
![[image-1068.png]]
Uno dei primi algoritmi che si studiano in questo ambito è la **ricerca in ampiezza** (_Breadth-First Search_, BFS). Probabilmente lo si è già incontrato in altri contesti, anche fuori dal machine learning.
##### Principio fondamentale
Nel BFS, la frontiera viene gestita come una **coda FIFO** (_First-In First-Out_). In termini pratici:
- I nuovi nodi generati vengono **inseriti in fondo** alla coda;
- I nodi più vecchi (cioè inseriti per primi) hanno **priorità di espansione**.
Questa logica è analoga alla fila di un supermercato: chi arriva per primo viene servito per primo.
##### Implementazione dell'algoritmo
L’algoritmo si sviluppa come segue:
1. **Inizializzazione**:
    - La frontiera $F$ contiene solo lo **stato iniziale**.
    - L’insieme degli stati esplorati $E$ è inizialmente vuoto.
2. **Ciclo di Ricerca**:
    - Finché la frontiera non è vuota:
        - Si estrae il **nodo più vecchio** $n$ dalla coda $F$.
        - Si **espande** $n$, generando i suoi figli $\text{Succ}(n)$.
        - I figli vengono **inseriti in fondo alla frontiera**.
        - Si aggiunge $n$ all’insieme $E$, marcandolo come già esplorato.
        - **Si applica il goal test sui figli**, e non sul nodo $n$ stesso.
Questa è l’unica differenza rispetto all’algoritmo generico, dove il test obiettivo era applicato direttamente sul nodo estratto.
##### Goal test sui figli e non sul nodo
Nel BFS si **effettua il goal test sui figli** al momento della loro generazione, e non quando si espande il nodo corrente. Questo comporta che **ogni nodo inserito nella frontiera è già stato testato** per verificare se è uno stato goal.
Motivo di questa scelta:
- Il BFS garantisce di trovare la **soluzione con il minor numero di passi**, e quindi si desidera fermarsi **non appena** un nodo goal è generato, senza attendere che venga espanso in un ciclo successivo.
Formalmente se il goal test è positivo per il figlio, viene direttamente restituito il cammino che conduce a suddetto nodo. 
#### Esempio di esecuzione del BFS
Supponiamo di avere un albero di ricerca e di voler osservare come BFS esplora i nodi:
1. Si inizia espandendo il nodo **A** (radice), generando ad esempio i figli **B**, **C**, **D**.
2. Questi figli vengono messi in fondo alla coda, nell’ordine in cui sono generati.
3. Si espande **B**, che è il primo ad essere entrato. I suoi figli vengono aggiunti in coda.
4. Si continua con **C**, poi **D**, poi i figli dei figli, e così via.
Questo processo continua **in larghezza**, esplorando prima tutti i nodi al livello 1, poi quelli al livello 2, e così via.
##### Priorità nella coda
Tra due nodi **con lo stesso livello di profondità**, viene espanso per primo quello che è stato **inserito prima** nella frontiera. Ad esempio, se sia **B** che **C** sono figli di **A**, ma **B** è stato generato prima, allora **B** verrà espanso prima di **C**.
#### Comportamento del goal test
Nel BFS, quando un nodo $N$ viene espanso, si generano i suoi figli. Su ciascuno di questi figli si esegue immediatamente il **goal test**. Se uno di essi soddisfa il test, la ricerca termina. Questo comporta che:
- Non è necessario aspettare che il nodo goal arrivi in testa alla coda per essere espanso.
- Si guadagna efficienza: si riconosce subito uno stato obiettivo, anche se lontano nella struttura ad albero.
#### Riflessioni finali
- La **struttura FIFO** della frontiera è ciò che differenzia BFS da altri algoritmi.
- L'applicazione del **goal test ai figli appena generati** è una modifica cruciale che ottimizza la rapidità con cui si riconosce uno stato obiettivo
- BFS garantisce la **completezza** e l'**ottimalità** (in termini di numero minimo di azioni), a patto che i costi di transizione siano tutti uguali.
Nel caso in cui tutti i costi di transizione tra nodi siano uguali (ad esempio 1), BFS è ottimo perché: $$\text{Costo}(n) = \text{Profondità}(n)$$E poiché BFS esplora prima i nodi più superficiali, troverà il goal allo **strato più basso possibile**.
##### Effetto dell'ordine del goal test nella ricerca in ampiezza
![[image-1069.png]]
Consideriamo il comportamento dell’algoritmo di **ricerca in ampiezza** (Breadth-First Search, BFS) quando si decide di effettuare il **goal test** non durante l’espansione di un nodo, ma **al momento della generazione dei suoi figli**. In questo scenario, l'algoritmo analizza un nodo $K$, lo espande e inserisce tutti i suoi figli nella **frontiera**, ma **non applica immediatamente il goal test a** $K$. Procede poi espandendo i nodi successivi, ad esempio $L, P, Q, R$, fino ad arrivare a $G$, che rappresenta uno stato goal. Il test viene quindi applicato a $G$ nel momento in cui esso è espanso. 
La domanda naturale è: **era davvero necessario espandere tutti quei nodi intermedi prima di arrivare a $G$?** In effetti, se avessimo applicato il goal test **sui figli di $K$** al momento della loro generazione, avremmo potuto **identificare $G$ immediatamente** ed evitare espansioni superflue.
##### Vantaggi di eseguire il goal test durante la generazione dei figli
La prima osservazione chiave è che **la ricerca in ampiezza visita i nodi in ordine crescente di profondità**. Vale a dire:
- Prima espande tutti i nodi a distanza 1 dallo stato iniziale.
- Poi quelli a distanza 2.
- Poi quelli a distanza 3, e così via.
Questo comportamento implica che il **primo nodo goal trovato** sarà anche quello con **profondità minima**, ovvero rappresenterà il **cammino più breve** dallo stato iniziale allo stato obiettivo
Supponiamo che un nodo goal $G$ si trovi a profondità $D$. Se si effettua il goal test **durante l'espansione** dei nodi, sarà necessario arrivare a espandere proprio il nodo $G$, e quindi si raggiungerà la profondità $D$. Tuttavia, se si applica il goal test **ai figli** dei nodi durante la loro generazione, si potrà identificare il goal già quando si espande un nodo di profondità $D - 1$. Questo comporta un **risparmio di un livello di esplorazione**.
Matematicamente:
- Se il goal test è applicato su un nodo espanso:  
    → Rilevamento del goal a profondità $D$
- Se il goal test è applicato ai figli generati:  
    → Rilevamento del goal a profondità $D - 1$
Anche se questo vantaggio è **costante** in termini asintotici, nella pratica può **ridurre leggermente il numero di nodi espansi**, migliorando l'efficienza.
#### Proprietà chiave della ricerca in ampiezza
##### Ordine di espansione
Come già osservato, BFS esplora lo spazio degli stati seguendo una **progressione per livelli**. La frontiera viene gestita come una **coda FIFO**, per cui ogni nodo viene espanso in base al suo ordine di arrivo.
##### Generazione del cammino più breve
Per ogni nodo $n$ raggiunto dall’algoritmo, il **cammino generato** fino a $n$ è **il più breve possibile** (in termini di numero di azioni) dallo stato iniziale: $$Depth(n) = \min \{ \text{lunghezza}(p) \; | \; p \text{ è un cammino valido da }s_{0} \text{ a } n \}$$
##### Completezza dell'algoritmo
La **completezza** di BFS è garantita **a condizione che**:
- Il **fattore di ramificazione** $B$ sia **finito**;
- La **profondità** del nodo goal sia **finita**.
In questo caso, BFS **troverà sempre una soluzione**, se esiste.
##### Limiti della ricerca in ampiezza con spazio infinito
![[image-1070.png]]
Immaginiamo ora una situazione in cui dallo **stato iniziale** esistono **infiniti rami**. Supponiamo che:
- A profondità 1 ci siano **infiniti stati** non goal;
- A profondità 2 esista uno stato goal $G$.
BFS tenterà di espandere **tutti i nodi a profondità 1** prima di passare al livello successivo. Ma dato che ce ne sono infiniti, l’algoritmo **non arriverà mai alla profondità 2**, e quindi **non troverà mai la soluzione**, nonostante essa **esista**.
Questa situazione si verifica, ad esempio, se da uno stato sss si possono generare infiniti successori: $$\text{Succ}(s) = \{ s_{1}, s_{2}, s_{3}, \dots \}$$In questo caso, BFS **non è più completo**, perché rimane bloccato all’infinito al primo livello di profondità.
##### Profondità e limiti della ricerca in ampiezza
La **ricerca in ampiezza** (Breadth-First Search, BFS) elabora i nodi seguendo un ordine di **profondità crescente**. Questo significa che:
- Prima vengono esaminati tutti i nodi a distanza 1 dallo stato iniziale,
- Poi quelli a distanza 2,
- Poi quelli a distanza 3, e così via.
In presenza di **infiniti nodi a profondità 1**, BFS **non raggiungerà mai** la profondità 2. Di conseguenza, anche se una soluzione esiste a livello più profondo, l’algoritmo **non sarà in grado di trovarla**. Questo evidenzia un limite importante in spazi di ricerca infiniti o con elevata ramificazione.
Tuttavia, se per **ogni livello di profondità** il numero di nodi è **finito**, allora BFS riuscirà, prima o poi, a trovare una soluzione.
##### Ottimalità della soluzione trovata
Una domanda centrale è: _la soluzione trovata dalla ricerca in ampiezza è anche una soluzione ottima?_
La risposta dipende dalle **caratteristiche dei costi delle azioni**.
###### Se il costo di ogni azione è costante
In questo caso, trovare un cammino con il **minor numero di azioni** corrisponde anche a trovare il **cammino di costo minimo**. Dunque, la BFS sarà sia **completa** sia **ottima**.
Formalmente, se: $$\forall a \in A, \quad \text{costo}(a) = c>0$$Allora la profondità di un cammino è proporzionale al suo costo, e quindi BFS trova: $$\min \{ \text{profondità}(n) \} \Rightarrow \min \{ \text{costo}(n) \}$$
###### Se i costi non sono costanti
In questo caso, la **profondità minima** non corrisponde necessariamente al **costo minimo**. La BFS potrebbe quindi trovare una soluzione **non ottima**, anche se **valida**.
#### Generalizzazione: costi crescenti con la profondità
Esiste una proprietà più generale che garantisce l’ottimalità della BFS anche quando i costi non sono costanti. Se si assume che il **costo di un cammino** sia una **funzione non decrescente** della profondità, allora l’algoritmo continuerà a trovare soluzioni ottime.
Formalmente: $$Se \text{ costo}(p_{1}) \leq \text{costo}(p_{2}) \quad \text{per ogni profondità}(p_{1}) \leq \text{profondità}(p_{2})$$allora la BFS è **ancora ottima**
Questa condizione è più flessibile del costo costante, ma richiede che **aggiungere passi al cammino non riduca mai il costo totale**. Sebbene più astratta, questa proprietà è importante in molti contesti applicativi, dove i costi non sono uniformi ma **aumentano progressivamente con la profondità**.
- **BFS è completa** se il fattore di ramificazione è finito e i nodi sono finiti a ogni livello;
- **BFS è ottima**:
    - Se i costi sono costanti per tutte le azioni;
    - Oppure, più in generale, se i costi sono funzione **non decrescente** della profondità;
- BFS potrebbe **non trovare una soluzione** in ambienti con **infinità a profondità fissa**.