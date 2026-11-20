# Definizione della base di conoscenza
A differenza del linguaggio **Prolog**, in questa libreria esperta i **predicati** devono essere definiti esplicitamente. In Prolog, ad esempio, certe strutture complesse vengono automaticamente elaborate, e il loro utilizzo all'interno di una regola è implicito.
Un esempio tipico: in una regola relativa a un contesto come “il corsiere del sistema”, Prolog sarebbe in grado di comprendere e applicare automaticamente la logica. Nella nostra libreria, invece, **tutti i predicati devono essere dichiarati esplicitamente** fin dall'inizio.
## Elementi fondamentali della libreria
La struttura della libreria si basa su elementi fondamentali, definiti attraverso una sintassi specifica. I **predicati** sono rappresentati da **classi con estensioni** che vengono poi arricchite con attributi (campi).
Prendiamo ad esempio la definizione dell'entità `AsForSiede`. In questa libreria, la si definisce attraverso una classe, e poi si specificano i campi con cui essa è composta. Dato che `AsForSiede` rappresenta un’entità ordinaria, essa avrà due campi di tipo stringa. Questi campi rappresentano gli attori coinvolti in una relazione temporale, come:
- L'inizio di un evento
- Il diagramma temporale associato
- Il punto finale della sequenza
## Implementazione della base di conoscenza
Per iniziare a costruire la **base di conoscenza**, si utilizza una **classe che estende `KnowledgeInTime`**, fornita dalla libreria. All'interno di questa classe, si definiscono i **fatti** (facts) tramite un comando apposito.
```python
@def Facts
```
Questo comando serve per specificare i **fatti iniziali**, che saranno registrati all’interno della base. Un esempio potrebbe includere i seguenti quattro fatti:
```python
fatto1
fatto2
fatto3
fatto4
```
L’approccio segue esattamente la stessa sintassi mostrata nelle slide: le **costanti** sono stringhe che rappresentano i nomi simbolici dei valori o delle entità del dominio.
### Definizione delle regole
Dopo aver definito i fatti, è necessario scrivere le **regole** (rules), anch’esse dichiarate all’interno della classe `KnowledgeInTime`. Per la definizione delle regole si utilizza il comando: 
```python
@rule
```
La sintassi delle regole prevede l’indicazione delle **premesse**, racchiuse tra parentesi tonde. Un esempio generico di regola può essere espresso come segue:
```python
@rule(
    match("X", "condizione1"),
    match("Y", "condizione2")
)
```
Qui, la funzione `match()` è fondamentale: essa viene utilizzata dal motore della libreria per attuare il **processo di unificazione**, cioè per verificare se le variabili possono essere sostituite da costanti in modo da soddisfare la regola.
### Esecuzione della regola e implicazioni
Dopo aver elencato le premesse, la **funzione associata** alla regola definisce cosa accade nel caso in cui tutte le condizioni vengano soddisfatte. Tipicamente, questa funzione avrà la forma:
```python
def conseguenza(x):
	addFact("nuovo_fatto", X)
```
Questo significa che, se le premesse sono verificate, verrà aggiunto alla base di conoscenza un nuovo fatto, costruito a partire dalla variabile `X`.
### Variabili e costanti nel motore inferenziale
È importante osservare che, mentre le **variabili** richiedono l’utilizzo di `match()` per essere gestite nel processo di unificazione, le **costanti** possono essere usate direttamente nelle regole senza ulteriori specificazioni.
### Regole nella base di conoscenza
In questa parte affrontiamo il tema della definizione delle **regole logiche** in un sistema di machine learning basato su una libreria ispirata alla logica dichiarativa. Abbiamo a disposizione quattro regole che inizialmente non erano state definite: ci si accorge della loro assenza nel momento in cui si tenta l’interazione con la base di conoscenza.
#### Differenze sintattiche con Prolog
La sintassi di questo sistema è piuttosto semplice, ma va osservata una differenza importante rispetto a **Prolog**. In Prolog è possibile scrivere regole in cui le premesse possono apparire anche dopo la conclusione, grazie alla sua gestione implicita dell'inferenza. Tuttavia, nella nostra libreria, tale libertà sintattica non è presente. Qui la regola dev'essere scritta in modo più **sequenziale**, con le premesse indicate **prima** della conseguenza. Questo approccio rispecchia una logica più rigida, che facilita la gestione esplicita della conoscenza.
#### Il comando `salience`: gestione delle priorità
Un aspetto fondamentale è l’utilizzo del comando `salience`, che definisce la **priorità delle regole** all’interno del motore inferenziale.
- Regole con **valore di salience più basso** hanno **priorità più alta**.    
- Il motore tenta di applicare per prima la regola con salience più bassa durante ciascun ciclo di inferenza.
Ad esempio:
```python
@rule(salience = 1)
```
verrà applicata **prima** rispetto a: 
```python
@rule(salience = 5)
```
Se non viene specificato alcun valore di `salience`, il sistema assegna un valore predefinito (il cui valore può variare a seconda dell'implementazione). Tuttavia, è consigliabile **esplicitare sempre il valore** per evitare ambiguità.
In alternativa, se tutte le regole hanno lo stesso `salience`, l’ordine di definizione nel codice determinerà la loro precedenza. Per questo motivo, se non si vuole specificare `salience`, si consiglia di ordinare le regole in base alla priorità desiderata.
### Attivazione del motore inferenziale
Una volta completata la base di conoscenza, è possibile **attivare il motore inferenziale**. Questo avviene tramite i seguenti comandi:
```python
SM.reset()
SM.run()
```
Il primo comando inizializza il sistema, mentre il secondo avvia il **processo di deduzione automatica**. Durante l’esecuzione, il sistema applica tutte le regole le cui premesse risultano soddisfatte. Tuttavia, queste deduzioni non producono immediatamente un output a schermo.
Per **visualizzare i fatti dedotti**, è necessario richiederli esplicitamente, ad esempio stampando l'intera base di conoscenza o l’elenco dei fatti aggiornati.
#### Osservazioni sull'integrazione con python
Il sistema in questione è implementato in **Python**, il che consente un'estensione notevole delle capacità del motore inferenziale. Oltre alla logica simbolica, è possibile
- Stampare messaggi di debug
- Integrare strutture dati Python
- Aggiungere meccanismi condizionali avanzati
Nonostante ciò, se lo scopo è quello di eseguire **deduzioni logiche**, è preferibile mantenere le **funzioni delle regole quanto più pure possibile**, limitandosi all’aggiunta di nuovi fatti piuttosto che introdurre effetti collaterali non controllabili.
## Esempio: deduzione di percorsi in un grafo
Facciamo ora un esempio concreto per chiarire come funziona la deduzione automatica su una base di conoscenza. Il problema è il seguente: **data una rete di collegamenti tra nodi**, vogliamo dedurre l’esistenza di percorsi indiretti tra di essi.
Supponiamo di avere un grafo con tre nodi: `A`, `B` e `C`. Le relazioni tra i nodi sono espresse tramite un predicato `link(x, y)`, che indica un collegamento diretto tra il nodo `x` e il nodo `y`.
### Base di conoscenza iniziale
```python
link(A, B)
link(B, C)
```
Vogliamo dedurre che esiste un **cammino indiretto** tra `A` e `C`, passando per `B`.
### Scrittura della regola ricorsiva
Per rappresentare l’inferenza del percorso indiretto, possiamo definire un predicato `path(x, z)` che risulta vero se esiste un cammino da `x` a `z`. La regola ricorsiva che rappresenta questa deduzione può essere scritta così:
```python
@rule(
    match("X", "link(X, Y)"),
    match("Y", "path(Y, Z)")
)
def infer_path(X, Z):
    addFact("path(X, Z)")
```
In questo caso, se c'è un **link** da `X` a `Y`, e un **path** da `Y` a `Z`, allora possiamo dedurre l’esistenza di un **path** da `X` a `Z`.
Questa forma è un esempio classico di **regola ricorsiva**, un concetto fondamentale nell’inferenza logica. Un parallelo molto noto è il **fattoriale** in matematica, definito in forma ricorsiva come: $$n! = \begin{cases} \begin{gather}
1  \text{ se n = 0} \\ n\cdot(n-1)! \text{ se n > 0}
\end{gather} \end{cases} $$Analogamente, anche la relazione `path` viene costruita su sé stessa, utilizzando collegamenti intermedi.
#### Concetto di ricorsione e il caso base
Un classico esempio introduttivo per comprendere le regole ricorsive nei sistemi intelligenti è il **fattoriale**. Si parte dal **caso base**, in cui $$\text{fattoriale(1) = 1}$$E poi si definisce la regola ricorsiva $$\text{fattoriale(n)} = n \cdot\text{fattoriale}(n-1)$$Questo approccio ci permette di costruire regole complesse a partire da definizioni semplici. In un sistema logico, tale meccanismo è utile per dedurre conoscenza più articolata da una base di conoscenza elementare.
### Deduzione di cammini in un grafo
Nel contesto del machine learning simbolico e della logica, possiamo modellare un grafo con nodi e archi, rappresentati da un predicato `link(x, y)` per indicare che esiste un collegamento diretto tra `x` e `y`.
#### Caso base per i cammini
La domanda che ci si pone è: **quando esiste un cammino da un nodo `x` a un nodo `y`?**  
La risposta più semplice è: **quando esiste un collegamento diretto**.
```prolog
link(x, y) → path(x, y)
```
Questa regola identifica i **cammini di lunghezza 1**, ovvero gli archi diretti nel grafo
#### Cammini di lunghezza arbitraria: regola ricorsiva
Per dedurre cammini di **lunghezza maggiore**, è necessario introdurre una regola **ricorsiva**. Ovvero, diciamo che **esiste un cammino da `x` a `y` se esiste un nodo intermedio `z` tale che `x` è collegato a `z` e `z` è collegato (direttamente o indirettamente) a `y`**. $$\text{link(x, z)} \land \text{path(z, y)} \Rightarrow \text{path(x, y)}$$Questa è la regola di inferenza ricorsiva che consente di dedurre **cammini di lunghezza arbitraria**.
#### Esecuzione dell'inferenza
Durante l'esecuzione, il sistema applica queste regole con meccanismi di sostituzione e unificazione. Per esempio:
1. **Sostituisce** `x` con `A`, `z` con `B`, e verifica se esiste `link(A, B)`.
2. Successivamente verifica se esiste un `path(B, C)`.
3. Se entrambe le premesse sono vere, allora deduce `path(A, C)`.
Questo processo può continuare iterativamente per identificare tutti i cammini possibili nel grafo.
#### Importanza dell'ordine delle premesse
È importante notare che **l’ordine delle premesse in una regola può influenzare il comportamento del motore inferenziale**.  
Ad esempio, invertendo l’ordine delle condizioni nella regola ricorsiva (`path(z, y)` prima di `link(x, z)`), si potrebbe ottenere lo stesso risultato **oppure no**, a seconda del sistema e delle ottimizzazioni applicate.
In generale, si consiglia di scrivere le premesse in modo che il **controllo logico** segua una sequenza naturale: prima si verifica l’esistenza del collegamento diretto, poi si approfondisce la catena ricorsiva.
#### Esempio pratico: grafo semplice
Consideriamo il seguente grafo: 
```prolog
A → B
B → C
```
Definiamo la base di conoscenza come: 
```python
link(A, B)
link(B, C)
```
Dalla regola base, deduciamo: 
```python
path(A, B)
path(B, C)
```
Poi, applicando la **regola ricorsiva**, otteniamo:
```python
path(A, C)
```
Il sistema riconosce il collegamento da `A` a `C` attraverso il nodo intermedio `B`.
#### Comportamento con cicli del grafo
Un’osservazione importante riguarda i **cicli**. Se nel grafo esiste un **ciclo**, ad esempio:
```prolog
A → B
B → A
```
il sistema potrebbe entrare in **loop ricorsivi infiniti**, se non sono presenti meccanismi di **controllo della ricorsione**, come:
- Limite di profondità
- Marcatura dei nodi visitati
- Caching dei risultati
#### Ultima riflessione: gestione dell'inferenza
Se la base di conoscenza contiene strutture complesse o cicliche, il motore inferenziale deve gestire l'ordine di applicazione delle regole con attenzione. In assenza di strategie di controllo, la deduzione può portare a:
- Ripetizione di deduzioni già effettuate
- Esecuzione infinita
- Risultati duplicati
Un’ottimizzazione possibile è l’utilizzo di **strategie di priorità** (es. `salience`) o di **gestione delle code logiche**, come `agenda` e `working memory`.
#### Riconoscimento di cammini alternativi nel grafo
Nel contesto dell’inferenza su grafi, è possibile che esistano **più cammini tra due nodi**, anche se uno è già stato individuato.
Per esempio, una volta trovato il cammino `A → B → C`, il sistema può cercare **ulteriori percorsi alternativi** che colleghino ancora `A` e `C`. Se il grafo contiene un ciclo, la ricerca può ripassare da nodi già visitati (come `B`) e verificare se un ulteriore passaggio produce un nuovo `path(A, C)`. Questo tipo di ricorsione genera percorsi ridondanti, ma è utile per rappresentare tutti i possibili cammini.
#### Modellare congetture matematiche in un sistema logico
L'esperimento successivo consiste nel **modellare una celebre congettura matematica** all'interno di una base di conoscenza: la **congettura di Collatz**.
Questa congettura afferma che, preso un qualsiasi **numero intero positivo $n$**, si può costruire una **successione** seguendo queste regole: $$\begin{gather} a_{0} = 0 \\ a_{k + 1} = \begin{cases} \frac{a_{k}}{2} \quad \text{se } a_{k} \text{ è pari} \\ 3a_{k} + 1 \quad \text{se } a_{k} \text{ è dispari}\end{cases} \end{gather}$$La congettura sostiene che **per ogni valore iniziale** $n$, **esiste un'iterazione $i$ tale per cui $a_{i} = 1$**. Sebbene non esista una dimostrazione formale della validità generale, è stato verificato che essa vale per tutti i numeri fino a circa $2^{70}$
#### Obiettivo dell'esperimento: raggiungere 1
L'obiettivo del nostro esperimento è **modellare questa successione** all’interno di una base di conoscenza, usando regole logiche. In questo scenario:
- Il **valore iniziale $n$** è inserito come **fatto di partenza**.
- Una **regola produttiva** applica la trasformazione di Collatz per calcolare il valore successivo.
- L'obiettivo finale è verificare se **il valore 1 viene raggiunto** durante l’evoluzione della successione.
#### Formalizzazione logica della successione
Per rappresentare questa evoluzione, si può usare un **predicato ternario**:
```prolog
succ(n, i, l)
```
Che significa "partendo dal valore iniziale $n$, dopo $i$ iterazioni, il valore ottenuto è $l$".
Esempio: 
```prolog
succ(7, 0, 7)
succ(7, 1, 22)
succ(7, 2, 11)
...
```
La **regola logica di transizione** sarà: $$ succ(n, i, a_{i}) \Rightarrow  
\begin{cases} succ\left( n, i + 1, \frac{a_{i}}{2} \right) \quad \text{se } a_{i} \text{ è pari} \\ succ(n, i + 1, 3a_{i}+1) \quad \text{se } a_{i} \text{ è dispari}\end{cases}$$
#### Verifica della congettura
L’obiettivo è controllare se, nella base di conoscenza, **compare un fatto del tipo**:
```prolog
succ(n, i, 1)
```
La presenza di questo fatto implica che partendo da $n$, dopo $i$ iterazioni, si è arrivati a 1. Se tale fatto viene dedotto, la **congettura è verificata per quel valore iniziale**.
#### Estensione del sistema
Un sistema di machine learning simbolico che utilizza inferenza logica può dunque:
1. Inizializzare la successione da un valore arbitrario.
2. Applicare iterativamente la regola produttiva (pari/dispari).
3. Monitorare i risultati fino a verificare l'apparizione del valore 1.
4. Terminare la computazione (opzionalmente) al primo arrivo di 1.
È importante notare che, pur essendo un semplice esempio, questa struttura mostra **come un sistema basato su regole possa simulare il comportamento di una funzione ricorsiva**, e può essere esteso a molti altri problemi nel campo del machine learning simbolico.
#### Obiettivo del modello: verifica della congettura di Collatz
L’obiettivo principale di questo modello inferenziale è rappresentare logicamente la **congettura di Collatz**, e verificarne la validità all’interno di una **base di conoscenza dinamica**. Se la congettura è corretta, il sistema, a partire da un qualsiasi intero positivo $n$, sarà in grado di **dedurre** l’intera sequenza associata fino ad arrivare al valore $1$. In termini logici, questo significa che nella base di conoscenza verrà prodotto un **fatto finale** del tipo:
```prolog
succ(n, i, 1)
```
dove `n` è il numero di partenza, `i` è il numero di iterazioni necessarie, e `1` è il valore finale raggiunto.
#### Struttura della base di conoscenza
```prolog
succ(N, I, V)
```
che indica che partendo dal numero iniziale `N`, al passo `I`, si ottiene il valore `V`.
Nel nostro caso, `N`, `I` e `V` sono **interi**, non stringhe, e ciò ci permette di utilizzare direttamente **operatori numerici** e **controlli logici** nativi di Python, come == , `%`, `>`, evitando conversioni testuali. Il sistema può così ragionare sulla base di **condizioni numeriche reali**, rendendo la logica molto più naturale e potente.
#### Inizializzazione: definire il valore di partenza
Il punto di partenza della successione non è codificato staticamente, ma viene **impostato dinamicamente** dall’utente tramite un’interfaccia o comando, per esempio:
```python
setStart(n)
```
Questa funzione inserisce nella base di conoscenza il **primo fatto**, rappresentante il valore iniziale della sequenza. La struttura sarà: 
```prolog
succ(n, 0, n)
```
Dove '0' indica che ci troviamo **all'iterazione iniziale**. 
#### Le regole operative per generare la successione
La generazione della successione di Collatz avviene mediante **due regole inferenziali**, distinte in base alla **parità** del valore corrente:
##### Caso 1: valore pari
Se all’iterazione `i` il valore è pari ($v \quad mod \, 2 = 0$), allroa il valore successivo sarà: $$v_{i + 1} = \frac{v_{i}}{2}$$La regola logica corrispondente è: 
```prolog
succ(n, i, v), v % 2 == 0, v > 1 ⟹ succ(n, i+1, v // 2)
```
##### Caso 2: valori dispari
Se invece $v$ è dispari, allora: $$v_{i + 1} = 3v_{i} + 1$$La regola corrispondente diventa:
```prolog
succ(n, i, v), v % 2 != 0, v > 1 ⟹ succ(n, i+1, 3*v + 1)
```
##### Controllo di fine inferenza
Entrambe le regole contengono un vincolo aggiuntivo $$v > 1$$Questo serve a **bloccare l’inferenza** una volta raggiunto il valore 1, evitando che il sistema applichi ulteriormente le regole ricorsive.
#### Rilevare il raggiungimento dell'obiettivo
L’ultima regola non genera nuovi fatti, ma **verifica** se il sistema ha effettivamente dedotto un fatto del tipo:
```prolog
succ(n, i, 1)
```
Questa regola serve per **intercettare l’arrivo del valore 1**, e può eventualmente attivare una **funzione di output** o registrazione, ad esempio:
```python
if succ(n, i, 1):
    print(f"Raggiunto 1 in {i} iterazioni a partire da {n}")
```
#### Output del sistema
Dunque, riassumendo:
1. L’utente imposta un valore iniziale `n`.
2. Viene generato il fatto iniziale `succ(n, 0, n)`.
3. Il sistema applica ricorsivamente le due regole (pari e dispari), incrementando l’indice `i`.
4. Una volta dedotto `succ(n, i, 1)`, la regola finale attiva la stampa del risultato.
Ad esempio, se il valore iniziale è $n = 7$, l'output potrebbe essere:
```prolog
succ(7, 0, 7)
succ(7, 1, 22)
succ(7, 2, 11)
succ(7, 3, 34)
...
succ(7, 16, 1)
```
Con un messaggio finale del tipo: 
```text
La successione di Collatz ha raggiunto 1 dopo 16 iterazioni.
```
#### Esempio finale: convergenaz della sequenza di Collatz
Nel caso della **successione di Collatz**, il sistema può impiegare molto tempo per arrivare al valore finale 1. Questo può dipendere da due cause
1. **Il sistema non converge** perché il valore iniziale scelto potrebbe, in teoria, non portare mai a 1 (anche se non è noto alcun caso in cui questo accada).
2. **Il processo di deduzione è lento**: l’interazione in cui si raggiunge 1 può trovarsi molto avanti nella sequenza, e quindi richiedere molte iterazioni, che comportano un tempo computazionale elevato.
In entrambi i casi, il sistema continua a dedurre fatti fino a trovare (o meno) il valore `succ(n, i, 1)`.
#### Transizione verso esercitazione pratica
A partire da quanto visto, si propone ora un **esercizio semplificato** per mettere in pratica l’uso delle regole logiche nel contesto del **ragionamento diagnostico**, applicabile a un sistema di machine learning simbolico.
##### Obiettivo dell'esercizio: diagnosi basata su sintomi
Il compito è costruire una base di conoscenza in cui:
- Ogni fatto iniziale rappresenta un **sintomo osservato**.
- Le **regole** collegano combinazioni di sintomi alla **presenza di una malattia**.
- Un'ultima regola serve per **stampare la diagnosi** in presenza di una certa malattia.
Esempio di fatto iniziale: 
```prolog
sintomo(S1)
sintomo(S2)
sintomo(S3)
```
Esempio di regole:
```prolog
sintomo(S1), sintomo(S2) ⟹ malattia(M1)
sintomo(S1), sintomo(S3) ⟹ malattia(M2)
```
E infinie, una regola terminale di **output**: 
```prolog
malattia(M) ⟹ print("Il paziente presenta la malattia:", M)
```
#### Logica della diagnosi automatica
L’idea è che, a partire da un insieme di sintomi osservati, il sistema possa dedurre una o più malattie attraverso l’applicazione delle regole. Questo tipo di modello simula un **sistema esperto**, in cui la conoscenza medica è formalizzata sotto forma di regole.
Un esempio pratico potrebbe includere:
- **M1**: malattia comune, diagnosticabile con sintomi **S1** e **S2**.
- **M2**: malattia rara, associata ai sintomi **S1** e **S3**.
Se il paziente presenta **tutti e tre i sintomi**, è possibile che il sistema deduca **entrambe le malattie**.
##### Relazione con modelli LLM (Large Language Models)
Nel confronto con modelli neurali (come LLM), si osserva che:
- **LLM** potrebbero estrarre correttamente i sintomi da un testo clinico.
- Tuttavia, potrebbero **non dedurre tutte le malattie** possibili, in particolare quelle meno comuni o ambigue.
- Il sistema basato su **regole logiche**, invece, può utilizzare una base di conoscenza esplicita per arrivare a diagnosi anche meno frequenti, **a condizione che i sintomi siano corretti**.
In questo modo, il modello logico può **integrare e rafforzare** l’affidabilità delle inferenze derivate da modelli LLM.
#### Implementazione dell'esercizio
Per svolgere correttamente l’esercizio:
1. **Definite una base di sintomi** (es. S1, S2, S3) senza legarli a patologie reali.
2. **Scrivete le regole inferenziali** come mostrato sopra.
3. **Utilizzate una libreria logica**, come quella già illustrata nei casi precedenti (es. simile a `KnowledgeInTime`), per implementare la logica.
Non è necessario associare i sintomi a descrizioni cliniche reali: l’obiettivo è strutturare correttamente la **base di conoscenza formale**.
##### Estensione: deduzione all'indietro (backward chaining)
Il sistema può anche essere pensato per rispondere a domande inverse, come:
> “Quali malattie potrebbe avere un certo paziente?”

In questo caso, si tratta di un approccio **backward**, in cui si parte dall’obiettivo (la malattia) e si cercano i fatti noti (i sintomi) che lo giustificano. Esempio:
```prolog
se ha(P, M) ⟹ paziente(P) ha la malattia M
```
Il sistema inferenziale dedurrà **tutte le possibili M** che soddisfano la rete di regole a partire dai sintomi rilevati per il paziente `P`.
L’esercizio fornisce una base per comprendere:
- L’utilità delle **regole logiche** nel machine learning simbolico
- La separazione tra **dati osservati (fatti)** e **conoscenza (regole)**
- Il potenziale di questi sistemi nell’**integrare LLM** per ottenere inferenze affidabili
**Suggerimento finale**: usate simboli generici (`S1`, `S2`, `M1`, `M2`) per evitare ambiguità cliniche. In fasi successive potrete sostituirli con sintomi reali o implementare interfacce automatiche con LLM per l’estrazione iniziale.