# Modelli interattivi nell'intelligenza artificiale
Nella lezione di oggi iniziamo la seconda parte del nostro percorso di studio sull'intelligenza artificiale. La settimana scorsa abbiamo affrontato il tema del _learning_ e degli stereotipi; ora ci concentreremo sui cosiddetti _modelli interattivi_, che si basano su particolari strutture logiche per il ragionamento automatico.
Nel corso dell’introduzione abbiamo già dato una panoramica generale delle varie definizioni di intelligenza artificiale, e ora ci focalizzeremo su un aspetto specifico: l’attivazione del _pensiero razionale_ nelle macchine. Questo approccio si distingue da quello del _machine learning_, in quanto non si basa sulla semplice generalizzazione dai dati, ma piuttosto su modelli logici e deduttivi.
## Dai sillogismi aristotelici ai sistemi basati sulla conoscenza
![[Pasted image 20250404144330.png]]
L’idea di utilizzare regole logiche per inferire nuova conoscenza risale addirittura ad Aristotele, che con i suoi sillogismi ha definito un metodo meccanico per derivare nuove informazioni a partire da affermazioni già note. Storicamente, i primi sistemi di ragionamento automatico si ispiravano proprio a questi principi, cercando di costruire modelli capaci di effettuare deduzioni rigorose.
L’intelligenza artificiale basata su sistemi di conoscenza differisce dal _machine learning_ perché il modello non viene appreso automaticamente da dati pre-esistenti, ma è progettato direttamente da un programmatore umano. In altre parole, mentre nel _machine learning_ il modello si costruisce da solo attraverso l’addestramento su un dataset, nei sistemi basati su conoscenza l’intera struttura logica viene definita a priori, e il compito dell’algoritmo è applicarla per dedurre nuove informazioni.
## Concetto di base di conoscenza
Uno dei concetti fondamentali di questa tipologia di sistemi è la _base di conoscenza_. Essa rappresenta un insieme di fatti e regole che assumiamo come veri all’interno del modello. Questa base di conoscenza può essere vista come una lista di proposizioni che descrivono ciò che sappiamo su un determinato dominio.
Per il momento, consideriamo le proposizioni in modo informale, ovvero come semplici affermazioni. Tuttavia, a breve introdurremo una definizione matematica più rigorosa di proposizione, che ci permetterà di modellare formalmente il ragionamento logico.
### Dall'inferenza logica alla generazione di nuova conoscenza
![[Pasted image 20250404144420.png]]
L'operazione chiave che consente di passare da una base di conoscenza predefinita alla scoperta di nuove informazioni è l'**inferenza logica**. Questa può essere vista come un processo di deduzione, analogo a quello che in matematica ci permette di derivare nuovi teoremi a partire da assiomi già noti.
Formalmente, l’inferenza logica si occupa di stabilire nuove proposizioni a partire da quelle già presenti nella base di conoscenza. Se nel _machine learning_ il modello viene utilizzato per fare previsioni su nuovi dati, nei sistemi logici il modello serve per eseguire inferenze e ottenere nuove informazioni basate sulle regole definite.
L’obiettivo finale è costruire un modello di ragionamento che permetta alle macchine di derivare automaticamente nuova conoscenza, proprio come farebbe un essere umano applicando la logica deduttiva.
### Inferenza e differenze col Machine learning
L'inferenza è un concetto che, in senso intuitivo, rimane invariato rispetto al contesto del machine learning. Tuttavia, esiste una differenza sostanziale: nei modelli di apprendimento automatico, l'inferenza avviene dopo una fase di addestramento del modello, che si basa su dati empirici ed esperienza. Nel caso che stiamo trattando ora, invece, il modello non è derivato dai dati, ma viene imposto direttamente dall'alto.
Nei prossimi passaggi, analizzeremo due algoritmi fondamentali e, prima di procedere, definiremo un linguaggio formale che ci permetterà di gestire le proposizioni in modo rigoroso. Questo passaggio è necessario perché tale linguaggio formale sarà la base per l'implementazione dell'inferenza nei sistemi intelligenti.
## Base di conoscenza e proposizioni
![[Pasted image 20250404144734.png]]
Una base di conoscenza è un insieme di proposizioni che assumiamo essere vere. Si può pensare a essa come a una rappresentazione strutturata di un universo di informazioni in cui le proposizioni agiscono come regole di deduzione. Il nostro obiettivo è costruire un sistema capace di utilizzare queste proposizioni per derivare nuove conoscenze.
A questo punto, sorge una domanda fondamentale: _una base di conoscenza è vera o falsa?_
La risposta dipende dall'approccio adottato. Esistono due principali paradigmi logici:
1. **Closed World Assumption (CWA) – Assunzione del mondo chiuso**
    - In questo approccio, si assume che qualsiasi proposizione che non è esplicitamente presente nella base di conoscenza sia falsa.
    - È l'approccio che utilizzeremo nel nostro modello.
2. **Open World Assumption (OWA) – Assunzione del mondo aperto**
    - Qui, una proposizione viene considerata vera a meno che non esista una regola nella base di conoscenza che affermi il contrario.
    - Questo approccio è comune nei sistemi di ragionamento giuridico o scientifico.
Un esempio chiaro dell'approccio OWA è il principio della presunzione d’innocenza: si assume che un imputato sia innocente fino a prova contraria. In altre parole, se non abbiamo evidenza della colpevolezza, allora la persona è innocente.
Nel nostro modello, adotteremo invece un approccio più rigido: tutto ciò che non è esplicitamente contenuto nella base di conoscenza sarà considerato falso. Questo ci aiuta a creare un sistema più deterministico e facilmente gestibile in ambiti come la risoluzione di problemi logici.
### Esempio pratico: il sudoku
![[Pasted image 20250404145121.png]]
Per comprendere meglio il concetto di base di conoscenza, possiamo considerare il gioco del **Sudoku**.
#### Struttura della base di conoscenza nel sudoku
La base di conoscenza di un Sudoku è composta da due insiemi di proposizioni:
1. **I Fatti di Partenza**
    - Questi sono i numeri inizialmente presenti nella griglia del Sudoku.
    - Essi rappresentano la conoscenza iniziale del problema.
2. **Le Regole del Gioco**
    - Queste regole stabiliscono che:
        - In ogni riga non possono esserci numeri ripetuti.
        - In ogni colonna non possono esserci numeri ripetuti.
        - In ogni sottogriglia (3×3 nel Sudoku classico) non possono esserci numeri ripetuti.
La risoluzione del Sudoku consiste nel **dedurre nuove informazioni** a partire dalla conoscenza di base (i numeri iniziali) e utilizzando le regole del gioco per inferire i numeri mancanti.
Se dovessimo rappresentarlo formalmente, potremmo descrivere ogni cella con una proposizione logica: $$\text{cell}(x, y, n)$$Che significa "la cellula nella posizione $(x, y)$ contiene il numero $n$"
Le regole del gioco possono essere espresse come vincoli logici, ad esempio: $$\lnot(\text{cell}(x, y, n) \land \text{cell}(x', y, n)) \quad \text{se} \space x \not = x'$$che significa che nella stessa colonna non possono esserci due numeri uguali. 
#### Obiettivi dell'inferenza logica
Quando si lavora con sistemi basati sulla logica, come nel Sudoku o in altri problemi, possiamo avere due tipi principali di obiettivi:
1. **Verifica di consistenza**
    - Dato un insieme di fatti e regole, vogliamo verificare se una determinata proposizione è coerente con la base di conoscenza.
    - Ad esempio, vogliamo sapere se è possibile inserire un determinato numero in una specifica cella del Sudoku senza violare le regole.
2. **Inferenza di nuova conoscenza**
    - Dati i fatti iniziali e le regole, il sistema deduce nuove informazioni automaticamente.
    - Ad esempio, nel Sudoku, una cella che ha un solo numero possibile può essere automaticamente riempita.
Questi due obiettivi guideranno il nostro studio degli algoritmi di inferenza e la loro applicazione nei sistemi basati sulla conoscenza.
### Inferenza e rappresentazione della conoscenza
Nel contesto dell'intelligenza artificiale e della logica formale, uno degli obiettivi principali è l'inferenza, ovvero il processo di derivazione di nuova conoscenza a partire da una base di conoscenza esistente. Questo può avvenire in due modi principali:
1. **Massimizzazione della conoscenza** – Il sistema cerca di dedurre il maggior numero possibile di nuove proposizioni partendo dai dati iniziali.
2. **Risposta a domande specifiche** – Il sistema si focalizza su quesiti mirati, fornendo risposte precise senza espandere eccessivamente la conoscenza.
Un esempio pratico di questi due approcci è la risoluzione del **Sudoku**, dove:
- Nel primo caso, si cerca di completare l’intera griglia, derivando tutte le informazioni possibili.
- Nel secondo caso, si risponde solo a domande specifiche, come “Qual è il numero che va in alto a destra?”.
Questa distinzione è cruciale per la progettazione degli **algoritmi di inferenza**, che possono avere obiettivi differenti a seconda del contesto applicativo.
#### Logica proposizionale come modello di rappresentazione
Per rappresentare formalmente la conoscenza, abbiamo bisogno di un linguaggio strutturato. Uno dei modelli più semplici ed efficaci è la **logica proposizionale**.
##### Caratteristiche della logica proporsizionale
- **Gestisce proposizioni atomiche**, che possono assumere solo due valori: **vero** (⊤) o **falso** (⊥).
- **Si basa su simboli logici** per costruire proposizioni complesse.
- **Segue regole sintattiche precise** per la formulazione delle espressioni.
Un linguaggio logico ha due componenti principali:
1. **Sintassi** – Definisce le regole per scrivere proposizioni ben formate.
2. **Semantica** – Determina il significato e il valore di verità delle proposizioni.
##### Elementi della logica proporsizionale
La sintassi del nostro linguaggio logico è costituita da:
1. **Costanti logiche** – Indicano i due valori di verità possibili:
    - ⊤ (vero)
    - ⊥ (falso)
2. **Simboli proposizionali** – Rappresentano proposizioni atomiche come:
    - P (es. "Piove")
    - Q (es. "Fa freddo")
3. **Connettivi logici** – Permettono di combinare le proposizioni:
    - **Negazione (¬P)** → "Non piove"
    - **Coniugazione (P ∧ Q)** → "Piove e fa freddo"
    - **Disgiunzione (P ∨ Q)** → "Piove o fa freddo"
    - **Implica (P → Q)** → "Se piove, allora fa freddo"
    - **Doppia implicazione (P ↔ Q)** → "Piove se e solo se fa freddo"
#### Proposizioni valide e non valide
![[Pasted image 20250404150500.png]]
Non tutte le frasi possono essere considerate proposizioni logiche. Una proposizione deve avere un valore di verità ben definito (vero o falso).
Esempi di **proposizioni valide**:  
✔️ "Oggi è lunedì." (Può essere vero o falso)  
✔️ "2 + 2 = 4." (Sempre vero)
Esempi di **proposizioni non valide**:  
❌ "Come ti chiami?" (Non è né vera né falsa, è una domanda)  
❌ "x + 1 = 2" (Non è una proposizione perché il valore dipende da x)
Le proposizioni con variabili non assegnate non rientrano nella logica proposizionale classica, ma verranno considerate in modelli più avanzati (es. **logica del primo ordine**).
#### Perchè usare la logica proposizionale
![[Pasted image 20250404150542.png]]
1. **È semplice e intuitiva** – Si basa su regole formali facili da implementare.
2. **È potente per l’inferenza** – Consente di derivare nuova conoscenza in modo automatico.
3. **Costituisce la base per modelli più avanzati** – Come la logica del primo ordine, che introduce variabili e quantificatori.
Il prossimo passo sarà esplorare modelli più espressivi, in grado di gestire informazioni più complesse e variabili.
## Struttura della logica proposizionale
![[Pasted image 20250404150641.png]]
Nella logica proposizionale, utilizziamo simboli per rappresentare proposizioni e connettivi logici per costruire espressioni più articolate. Vediamo in dettaglio i principali elementi di questa logica.
### Simboli proposizionali
Ogni simbolo proposizionale rappresenta una proposizione, ovvero un'affermazione che può assumere un valore di verità: **vero (1)** o **falso (0)**. Le proposizioni semplici possono essere combinate tra loro attraverso **connettivi logici**, generando così espressioni più complesse.
### Connettivi logici
I connettivi logici sono operatori che collegano più proposizioni per formare enunciati più articolati. Ecco i principali connettivi utilizzati nella logica proposizionale:
- **AND (∧)** – La congiunzione: un enunciato composto è **vero** solo se entrambe le proposizioni che lo compongono sono **vere**.
- **OR (∨)** – La disgiunzione: un enunciato composto è **vero** se almeno una delle due proposizioni è **vera**.
- **NOT (¬)** – La negazione: inverte il valore di verità di una proposizione.
- **IMPLICA (→)** – L'implicazione: l'enunciato **P → Q** è falso solo quando **P è vero** e **Q è falso**; in tutti gli altri casi è vero.
- **EQUIVALENZA (↔)**[^1] – Due proposizioni collegate da questo connettivo sono vere se e solo se hanno lo stesso valore di verità.
Le **parentesi** sono utilizzate per stabilire la priorità nelle operazioni, evitando ambiguità nel calcolo del valore di verità delle espressioni.
### Formule ben formate
Una formula ben formata segue le regole sintattiche della logica proposizionale. Ecco alcune regole fondamentali:
- Ogni simbolo proposizionale è una formula ben formata.
- Se **P** e **Q** sono formule ben formate, allora lo sono anche **(P ∧ Q), (P ∨ Q), (¬P), (P → Q), (P ↔ Q)**.
- Gli operatori binari (∧, ∨, →, ↔) devono sempre connettere due proposizioni.
- L'operatore **NOT (¬)** deve sempre precedere una singola proposizione.
Ad esempio:
- **(P ∧ Q)** è una formula ben formata.
- **¬(P ∨ Q)** è una formula ben formata.
- **(P → (Q ∨ R))** è una formula ben formata.
- **(¬ ∧ P)** non è una formula ben formata perché **¬** non può connettere due proposizioni.
### Semantica e tabelle di verità
![[Pasted image 20250404151020.png]]
La **semantica** della logica proposizionale determina il valore di verità delle espressioni in base ai valori di verità delle proposizioni di base. Questo è definito attraverso le **tabelle di verità**.
Esempi di tabelle di verità per alcuni connettivi:

| P   | Q   | P ∧ Q | P ∨ Q | ¬P  | P → Q | P ↔ Q |
| --- | --- | ----- | ----- | --- | ----- | ----- |
| V   | V   | V     | V     | F   | V     | V     |
| V   | F   | F     | V     | F   | F     | F     |
| F   | V   | F     | V     | V   | V     | F     |
| F   | F   | F     | F     | V   | V     | V     |

L'**implicazione logica (P → Q)** è particolarmente interessante perché è **falsa solo nel caso in cui P sia vera e Q sia falsa**. In tutti gli altri casi è vera.
### Regole per la costruzione di formule
Oltre alle tabelle di verità, per verificare la correttezza delle espressioni logiche possiamo utilizzare alcune regole:
- I **connettivi binari** (∧, ∨, →, ↔) devono sempre essere posti tra due proposizioni.
- Il **NOT (¬)** deve sempre precedere una singola proposizione e non un altro connettivo.
- Se un'espressione non rispetta queste regole, non è considerata una formula ben formata.
Ad esempio:
- **¬(P → Q)** è una formula ben formata.
- **(P ∧ (Q → R))** è una formula ben formata.
- **(¬ → P)** non è una formula ben formata, perché **¬** non può precedere un connettivo.
#### Strutturazione della base di conoscenza
La **base di conoscenza** è suddivisa in due parti fondamentali:
- **Fatti** → Affermazioni che rappresentano verità atomiche nel sistema.
- **Regole** → Espressioni che definiscono relazioni tra i fatti e permettono inferenze.
Un fatto viene indicato con **Q(X, Y)**, dove:
- $X$ e $Y$ sono variabili che rappresentano oggetti o concetti
- $Q(X, Y)$ significa che esiste una relazione tra $X$ e $Y$
L'errore menzionato nel testo riguarda un problema di rappresentazione: se una proposizione afferma **Q(1,2)**, ma il sistema non la considera corretta, allora bisogna rivedere la sintassi usata o il modo in cui si inferiscono le regole.
#### Inferenza e applicazione delle regole
Dopo aver definito i fatti e le regole, il passo successivo è capire **come generare nuova conoscenza** a partire da essi. L'inferenza avviene utilizzando regole logiche per dedurre nuove proposizioni.
Esempio di inferenza:  
Se abbiamo:
1. $P \Rightarrow Q$ (Se P è vero, allora Q è vero)
2. $P$ è vero, quindi, possiamo dedurre che $Q$ sia vero.
Questa è la base del **modus ponens**, un principio fondamentale della logica proposizionale.
#### Concetto di tautologia e contraddizione
![[Pasted image 20250404161449.png]]
- **Tautologia** → Una proposizione sempre vera indipendentemente dai valori di verità degli elementi che la compongono. Esempio: $$P \lor \lnot P$$Questa proposizione è sempre vera, perché, qualunque sia il valore di $P$, o è vero $P$ o è vero $\lnot P$
- **Contraddizione**: una proposizione sempre falsa. Esempio: $$P \land \lnot P$$Questa è sempre falsa perchè non può essere vero sia $P$ che $\lnot P$ contemporaneamente
- **Soddisfacibilità** → Una proposizione è soddisfacibile se **esiste almeno un'assegnazione di valori di verità** che la rende vera.
#### Tabelle di verità
Le tabelle di verità vengono utilizzate per calcolare il valore di verità di una proposizione complessa in base ai valori delle sue componenti.
Esempio:

| P   | Q   | $P \vee Q$ |
| --- | --- | ---------- |
| V   | V   | V          |
| V   | F   | V          |
| F   | V   | V          |
| F   | F   | F          |

Qui vediamo la tabella di verità per la disgiunzione ($\vee$): è falsa solo se entrambi gli operandi sono falsi.
##### Equivalenza logica
![[Pasted image 20250404161505.png]]
Due proposizioni sono **equivalenti** se hanno la stessa tabella di verità. Se $P$ e $Q$ sono equivalenti ($P \equiv Q$), allora possono essere usate in modo intercambiabile all'interno di una formula senza alterarne il significato logico, ad esempio: $$P \Rightarrow Q \equiv \lnot P \lor Q$$Questa equivalenza permette di riscrivere una implicazione come una disgiunzione.
### Implicazione logica e sua definizione
L'implicazione logica $P \Rightarrow Q$ (leggibile come "se $P, \text{allora } Q$") è vera in tutti i casi **tranne uno**: quando P è vero e Q è falso. In termini di tavole di verità, ciò significa:

| P     | Q     | $P \Rightarrow Q$ |
| ----- | ----- | ----------------- |
| Vero  | Vero  | Vero              |
| Vero  | Falso | **Falso**         |
| Falso | Vero  | Vero              |
| Falso | Falso | Vero              |

L'osservazione fondamentale qui è che l'implicazione può essere espressa in un altro modo, utilizzando la disgiunzione (OR): $$P \Rightarrow Q \equiv \lnot P \lor Q$$Ciò significa che "se $P$ allora $Q$" è equivalente a "o $P$ è falso, o $Q$ è vero".
#### Equivalenza logica tra due proposizioni
Due proposizioni logiche $P$ e $Q$ sono equivalenti, se, indipendentemente dai valori di verità di $P$ e $Q$, producono sempre lo stesso valore nella loro tavola di verità
L'equivalenza è scritta come: $$P \equiv Q$$e significa che le due espressioni possono sostituirsi reciprocamente senza alterare il risutlato logico di un enunciato più grande in cui compaiono
#### Proprietà dell'implicazione e legge del "Modus Ponens"
Una proprietà chiave della logica proposizionale è il **Modus Ponens**, che afferma:
- Se $P \Rightarrow Q$ è vero
- e $P$ è vero
- allora $Q$ è necessariamente vero.
Questa regola è alla base della deduzione logica ed è utilizzata nei sistemi di inferenza automatica e nei dimostratori di teoremi.
#### Connettivi logici e ridondanza
![[Pasted image 20250404161520.png]]
I connettivi logici fondamentali sono:
- **Negazione (NOT, ¬)**: inverte il valore di verità di un enunciato.
- **Coniugazione (AND, ∧)**: è vero solo se entrambi gli operandi sono veri.
- **Disgiunzione (OR, ∨)**: è falso solo se entrambi gli operandi sono falsi.
- **Implicazione ($\Rightarrow$)**: già spiegata sopra.
- **Doppia Implicazione ($\Leftrightarrow$)**: indica equivalenza logica.
L'idea chiave qui è che alcuni connettivi possono essere derivati dagli altri. Ad esempio, l’implicazione può essere espressa in termini di NOT e OR: $$P \Rightarrow Q \equiv \neg P \land Q$$Questo significa che non è necessario avere tutti i connettivi separati: un sottoinsieme minimo di essi è sufficiente per esprimere qualsiasi proposizione logica.
##### Monus ponens e deducibilità logica
Il testo introduce una proprietà chiamata **Monus ponens**, che riguarda la validità delle deduzioni logiche. L'idea è che, se un'implicazione $P \Rightarrow Q$ è vera e se $P$ è vera, allora $Q$ deve essere vero. 
Questo concetto è centrale nei sistemi di inferenza logica e nelle prove formali. 
#### Struttura e ridondanza dei connettivi logici
Nella logica proposizionale, le affermazioni sono composte utilizzando **fatti** e **regole**. I fatti sono elementi di conoscenza già noti, mentre le regole permettono di dedurre nuove informazioni. Un esempio classico è l'implicazione $P \Rightarrow Q$: 
- $P$ rappresenta un fatto noto
- $P \Rightarrow Q$ è una regola che collega il fatto $P$ con la conclusione $Q$
- Se $P$ è vero, possiamo dedurre che anche $Q$ deve essere vero.
Questo concetto è alla base del ragionamento logico e viene applicato nei sistemi di inferenza automatizzata.
##### Ridondanza nei connettivi logici
La logica proposizionale utilizza diversi connettivi logici come **AND (∧)**, **OR (∨)**, **NOT (¬)**, **IMPLICA (→)** e **EQUIVALENZA (↔)**. Tuttavia, non tutti questi connettivi sono strettamente necessari.
È possibile ridurre il numero di connettivi, esprimendo alcuni di essi in termini di altri. Per esempio:
- L'implicazione può essere riscritta come: $$P \Rightarrow Q \equiv \neg P \lor Q$$Ciò significa che non serve introdurre un operatore specifico per l'implicazione, perché può essere definito con **NOT (¬)** e **OR (∨)**.
- L'equivalenza logica può essere scritta come: $$P \Leftrightarrow Q \equiv (P \Rightarrow Q) \land (Q \Rightarrow P)$$
Poiché abbiamo dimostrato che **l'implicazione può essere scritta in termini di OR e NOT**, allora anche l'equivalenza può essere espressa con una combinazione di **AND, OR e NOT**.
##### Connettivi funzionalmente completi
![[Pasted image 20250404161532.png]]
Un **insieme funzionalmente completo** è un insieme minimo di connettivi che può essere usato per esprimere qualsiasi formula logica.
Esempi di insiemi funzionalmente completi:
1. **{AND, NOT}** – Con questi due operatori possiamo ricostruire tutti gli altri connettivi. Ad esempio: $$P \lor Q \equiv \lnot(\lnot P \land \lnot Q)$$(Legge di De Morgan)
2. **{OR, NOT}** – Anche questo insieme è completo. Possiamo ricostruire AND usando: $$P \land Q \equiv \lnot(\lnot P \lor \lnot Q)$$
3. **{NAND}** – L'operatore NAND (negazione della congiunzione) è da solo sufficiente a esprimere qualsiasi espressione logica: $$P \ \text{NAND} \ P = \lnot P$$$$(P \text{ NAND } Q) \text{ NAND } (P \text{ NAND } Q) = P \land Q$$
4. **{NOR}** – Anche l'operatore NOR (negazione della disgiunzione) è da solo sufficiente per rappresentare tutti gli altri connettivi.
L’esistenza di connettivi funzionalmente completi è importante perché **semplifica la progettazione dei circuiti logici** e ottimizza la rappresentazione formale della conoscenza nei sistemi di intelligenza artificiale.
##### Equilibrio tra espressività e complessità
![[Pasted image 20250404161551.png]]
Anche se possiamo ridurre il numero di connettivi, un sistema con troppi pochi operatori può diventare inefficiente.
- **Un sistema con troppi connettivi** è ridondante, con più simboli del necessario.
- **Un sistema con pochissimi connettivi** può essere inefficiente, poiché alcune espressioni potrebbero diventare molto lunghe e difficili da comprendere.
Ad esempio, se usassimo solo NAND per tutto, scrivere formule logiche diventerebbe molto più complesso rispetto all’uso combinato di AND, OR e NOT.
Per questo motivo, nei linguaggi formali e nei sistemi di inferenza si cerca un **bilanciamento tra espressività e semplicità**. L'obiettivo è avere un insieme di connettivi sufficientemente piccolo da evitare ridondanze, ma abbastanza espressivo da non rendere eccessivamente complessa la scrittura delle proposizioni.
![[Pasted image 20250404161600.png]]
#### Forma normale congiuntiva (CNF) e forma normale disgiuntiva
![[Pasted image 20250404161639.png]]
Quando trattiamo formule logiche, esistono diverse rappresentazioni che possono semplificarne la gestione. Due delle forme fondamentali in cui possiamo esprimere le proposizioni logiche sono
1. **Forma Normale Conjuntiva (CNF - Conjunctive Normal Form)**
    - Una formula è in CNF se è scritta come una congiunzione di disgiunzioni di simboli atomici.
    - I simboli atomici possono essere **positivi** (senza negazione) o **negativi** (con negazione).
    - Ogni gruppo di simboli all'interno della formula è legato tramite **OR**, mentre i diversi gruppi sono legati tramite **AND**.
    **Esempio:** $$(P \lor Q) \land (R \lor \lnot S) \land (T \lor U)$$Qui vediamo tre termini uniti da **OR**, con ciascun termine formato da variabili unite da **AND**
#### Importanza delle forme normali
L'uso di CNF e DNF è importante per semplificare il lavoro con formule logiche e per facilitare algoritmi di inferenza automatizzata, come quelli impiegati nei sistemi di intelligenza artificiale e nei risolutori di problemi logici.
- La **CNF** è particolarmente utile per i **sat solver** (risolutori della soddisfacibilità booleana) e per i processi di **risoluzione logica**.
- La **DNF** può essere usata per rappresentare funzioni booleane in modo che sia facile determinarne la verità.
#### Algoritmi di inferenza logica
Dopo aver introdotto queste forme normali, possiamo utilizzare regole di inferenza per **dedurre nuova conoscenza a partire da una base di conoscenza esistente**. Un concetto chiave è quello dell’**implicazione logica**, espresso come: $$P \Rightarrow Q$$Se sappiamo che $P$ è vero, allora possiamo dedurre che anche $Q$ è vero.
Uno degli strumenti fondamentali per l'inferenza logica è la **risoluzione**, una regola che permette di combinare clausole in CNF per eliminare variabili e giungere a nuove conclusioni.

[^1]: > NB, nel professore questa è vista col simbolo: $\equiv$
